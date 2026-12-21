# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, ML Engineers, Ethics Board, QA Leads, Legal Counsel y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-05: Detectar y Resolver Duplicados**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs anteriores (UMA-01, UMA-02, UMA-03, UMA-04), este UC introduce **nuevas capas de complejidad** específicas del proceso de detección y resolución de duplicados:

- **ML Model como entidad propia** con versionado, métricas y feedback loop
- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** con ajuste automático
- **Circuit breakers** para ML Model y GPU Cluster
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para detección y resolución de duplicados
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface)
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service, Specification)
4. **Aplicar principios SOLID** (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion)
5. **Aplicar patrones GRASP** (Information Expert, Creator, Controller, Low Coupling, High Cohesion)
6. **Documentar relaciones** entre clases (asociación, agregación, composición, dependencia, herencia)
7. **Especificar invariantes** y reglas de negocio en código
8. **Servir como blueprint** para la implementación
9. **Facilitar trazabilidad** desde requisitos hasta código
10. **Permitir testing** unitario y de integración
11. **Garantizar compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22, IEEE 7010, NIST AI RMF, Ley 14.346)
12. **Modelar ML lifecycle** (detección, inference, feedback, ajuste)
13. **Modelar supervisión ética** (auditoría, aprobación, transparencia)
14. **Modelar integración bidireccional** con otros UCs

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con detección y resolución de duplicados)
- ✅ **8 Entities**: DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric, Equino
- ✅ **12 Value Objects**: ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue, ScoreConfianza, FeedbackRevisor, AuditEntry, MLEvent, FirmaHibrida, TipoDeteccion
- ✅ **7 Domain Events**: DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado
- ✅ **4 Repository Interfaces**: DeteccionDuplicadoRepository, MLModelRepository, ColaRevisionRepository, RevisionManualRepository
- ✅ **28 Application Services**: Coordinators, Validators, Managers, Services
- ✅ **3 Factories**: DeteccionFactory, MergeFactory, MLModelFactory
- ✅ **5 Specifications**: DuplicadoExacto, DuplicadoProbable, MergePosible, EthicsCompliant, MLAccuracyValido
- ✅ **4 DTOs**: DetectarDuplicadosCommand, ResolverDuplicadoCommand, MergeConfig, DeteccionResponse
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, EthicsException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase clave con validaciones, invariantes y manejo de errores
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing, Strategy, Circuit Breaker, Optimistic Locking, Append-Only, Feedback Loop, Fallback)
- ✅ **10 ADRs** de diseño
- ✅ **10 riesgos** específicos

### 1.4. No Alcance

- ❌ Implementación completa de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Deploy y operaciones (→ `Disaster_Recovery_Plan.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-05) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-05) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-05) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-05) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-05) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_AI_Ethics_Standards.md` (EPIC) | **Rige**: ética en IA |
| `10_UC_Specific_Data_Model.md` (UMA-05) | **Complementa**: modelo de datos |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC05 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla detección y resolución de duplicados) |
| **Entity** | DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric |
| **Value Object** | ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue |
| **Domain Event** | DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado |
| **Repository** | DeteccionDuplicadoRepository, MLModelRepository, ColaRevisionRepository, RevisionManualRepository (interfaces) |
| **Factory** | DeteccionFactory, MergeFactory, MLModelFactory |
| **Service (Domain)** | SimilarityService, EthicsAuditService, FeedbackService |
| **Service (Application)** | DuplicateDetectionCoordinator, MLInferenceService, RevisionCoordinator, MergeCoordinator, etc. |
| **Specification** | DuplicadoExacto, DuplicadoProbable, MergePosible, EthicsCompliant, MLAccuracyValido |
| **Strategy** | Validadores específicos por tipo de identificador |
| **Circuit Breaker** | MLInferenceService, GPUClient |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Fallback** | HeuristicRulesService cuando ML falla |
| **Feedback Loop** | FeedbackProcessor + MLTrainingService |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Equino, DeteccionDuplicado, MLModel, VOs, Events |
| **Application** | Casos de uso, orquestación | DuplicateDetectionCoordinator, MLInferenceService, RevisionCoordinator |
| **Infrastructure** | Persistencia, integración, ML | PostgreSQLRepository, MLModelServiceClient, GPUClient, EthicsBoardClient |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (MLInferenceService solo hace inference, EthicsAuditor solo audita) |
| **Open/Closed** | Extensible por herencia (SimilarityService con estrategias por tipo), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los validators implementan IValidator) |
| **Interface Segregation** | Interfaces pequeñas y específicas (IMLInferenceService, IEthicsAuditService, IFeedbackProcessor) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | DeteccionDuplicado conoce sus estados y transiciones |
| **Creator** | DeteccionFactory crea DeteccionDuplicado |
| **Controller** | DuplicateDetectionCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | DeteccionFactory.create(), MergeFactory.create(), MLModelFactory.create() |
| **Repository** | DeteccionDuplicadoRepository, MLModelRepository |
| **Specification** | DuplicadoExacto, DuplicadoProbable, MergePosible |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validadores específicos por tipo de identificador |
| **Builder** | DeteccionBuilder, MergeBuilder |
| **Adapter** | Infrastructure adapters (MLModelServiceClient, GPUClient, EthicsBoardClient) |
| **Chain of Responsibility** | Validation chain (Format → Uniqueness → Regulatory) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | MLInferenceService, GPUClient |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | AuditEntry con triggers de prevención |
| **Fallback** | HeuristicRulesService cuando ML falla |
| **Feedback Loop** | FeedbackProcessor + MLTrainingService |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 17 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `ScoreSimilitud.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en DeteccionDuplicado |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **ML-Aware** | ML Model como entidad con ciclo de vida | MLModel entity con versionado |
| **CD14** | **Ethics-Aware** | Ética integrada en el diseño | EthicsAuditor, ML fairness checks |
| **CD15** | **Human-in-the-Loop** | Revisión humana obligatoria | RevisionManual entity con KYC |
| **CD16** | **Feedback Loop** | Aprendizaje continuo | FeedbackProcessor + MLTrainingService |
| **CD17** | **Graceful Fallback** | Resiliencia ante fallos | HeuristicRulesService, Circuit Breakers |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Equino` |
| **Entity** | Sustantivo singular | `DeteccionDuplicado`, `MLModel` |
| **Value Object** | Sustantivo singular | `ScoreSimilitud`, `Features` |
| **Domain Event** | Sustantivo + verbo en pasado | `DuplicadoDetectado` |
| **Repository** | Entidad + "Repository" | `DeteccionDuplicadoRepository` |
| **Factory** | Entidad + "Factory" | `DeteccionFactory` |
| **Service (App)** | Responsabilidad + "Service/Coordinator/Manager" | `MLInferenceService`, `MergeCoordinator` |
| **Service (Domain)** | Entidad + "Service/Validator" | `SimilarityService`, `EthicsAuditService` |
| **Specification** | Concepto + "Specification" | `DuplicadoExactoSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `DetectarDuplicadosCommand` |
| **Exception** | Concepto + "Exception" | `MLModelUnavailableException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC05_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura por Capas - UC05

package "🖥️ Interface Layer" as InterfaceLayer {
    rectangle "REST Controller\n(CRUD duplicados)" as Controller
    rectangle "WebForm Revision Adapter" as WebAdapter
    rectangle "Ethics Board Adapter" as EthicsAdapter
}

package "📦 Application Layer" as AppLayer {
    rectangle "Duplicate\nDetection\nCoordinator" as Coord
    rectangle "AuthenticationValidator" as AuthVal
    rectangle "AuthorizationValidator" as AuthzVal
    rectangle "OwnerValidator" as OwnerVal
    rectangle "EquinoValidator" as EquinoVal
    rectangle "MLInferenceService" as MLInf
    rectangle "FeatureExtractor" as FeatExt
    rectangle "SimilarityCalculator" as SimCalc
    rectangle "MLDecisionMaker" as MLDec
    rectangle "ConfidenceCalculator" as ConfCalc
    rectangle "ThresholdManager" as ThreshMgr
    rectangle "HeuristicRulesService" as HeurSvc
    rectangle "CircuitBreakerML" as CBML
    rectangle "RevisionQueueManager" as RevQM
    rectangle "RevisionCoordinator" as RevCoord
    rectangle "KYCValidator" as KYCVal
    rectangle "MergeCoordinator" as MergeCoord
    rectangle "DesambiguacionCoordinator" as DesCoord
    rectangle "FeedbackProcessor" as FeedProc
    rectangle "MLTrainingService" as MLTrain
    rectangle "MLMetricsMonitor" as MLMetricsMon
    rectangle "EthicsAuditor" as EthicsAud
    rectangle "AuditTrailManager" as AuditMgr
    rectangle "PersistenceManager" as PersistMgr
    rectangle "EventPublisher" as EventPub
    rectangle "SealingManager" as SealMgr
    rectangle "StakeholderNotifier" as StakeNotif
    rectangle "ResolutionService" as ResolSvc
}

package "🎯 Domain Layer" as DomainLayer {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "DeteccionDuplicado" as Deteccion
    rectangle "ColaRevisionDuplicados" as Cola
    rectangle "RevisionManual" as Revision
    rectangle "MergeIdentidades" as Merge
    rectangle "Desambiguacion" as Desamb
    rectangle "MLModel" as MLModel
    rectangle "MLMetric" as MLMetric
    rectangle "ScoreSimilitud, Features\nDecisionML, DecisionHumana\nThreshold, MLMetricValue\nFeedbackRevisor, AuditEntry\nMLEvent, FirmaHibrida" as VOs
    rectangle "DuplicadoDetectado, DuplicadoProbableDetectado\nDuplicadoResuelto, IdentidadesFusionadas\nDesambiguacionCompletada\nMLModelDesactivado, ThresholdAjustado" as Events
    rectangle "DeteccionDuplicadoRepository\nMLModelRepository\nColaRevisionRepository\nRevisionManualRepository\nIMLInferenceService\nIEthicsAuditService\n(Ports)" as RepoPorts
}

package "⚙️ Infrastructure Layer" as InfraLayer {
    rectangle "PostgreSQLRepository\n(Adapter)" as PgRepo
    rectangle "KafkaPublisher\n(Adapter)" as KafkaPub
    rectangle "KIZUSHIClient\n(Adapter)" as KizushiClient
    rectangle "SHUGOClient\n(Adapter)" as ShugoClient
    rectangle "HITOClient\n(Adapter)" as HitoClient
    rectangle "NOTIFYClient\n(Adapter)" as NotifyClient
    rectangle "MLModelServiceClient\n(Adapter)" as MLModelClient
    rectangle "GPUClient\n(Adapter)" as GPUClient
    rectangle "EthicsBoardClient\n(Adapter)" as EthicsClient
    rectangle "SENASAClient\n(Adapter)" as SenasaClient
    rectangle "StudBookClient\n(Adapter)" as StudBookClient
    rectangle "FEIClient\n(Adapter)" as FeiClient
    rectangle "UMA01_04Client\n(Adapter)" as UMA0104Client
}

Controller --> Coord : "uses"
WebAdapter --> Coord : "uses"
EthicsAdapter --> EthicsAud : "uses"

Coord --> AuthVal : "uses"
Coord --> AuthzVal : "uses"
Coord --> OwnerVal : "uses"
Coord --> EquinoVal : "uses"
Coord --> FeatExt : "uses"
Coord --> MLInf : "uses"
Coord --> SimCalc : "uses"
Coord --> MLDec : "uses"
Coord --> ThreshMgr : "uses"
Coord --> RevQM : "uses"
Coord --> RevCoord : "uses"
Coord --> MergeCoord : "uses"
Coord --> DesCoord : "uses"
Coord --> FeedProc : "uses"
Coord --> AuditMgr : "uses"
Coord --> PersistMgr : "uses"
Coord --> EventPub : "uses"
Coord --> SealMgr : "uses"
Coord --> StakeNotif : "uses"

MLInf --> CBML : "uses"
MLInf --> HeurSvc : "fallback"
RevCoord --> KYCVal : "uses"
MergeCoord --> PersistMgr : "uses"
DesCoord --> FeedProc : "uses"
FeedProc --> MLTrain : "uses"
MLMetricsMon --> ThreshMgr : "uses"
EthicsAud --> MLModel : "audits"

PersistMgr --> RepoPorts : "uses (port)"
EventPub --> Events : "publishes"
SealMgr --> KizushiClient : "uses"

RepoPorts <|.. PgRepo : "implements"
EventPub <|.. KafkaPub : "implements"
MLInf --> MLModelClient : "uses"
MLInf --> GPUClient : "uses"
EthicsAud --> EthicsClient : "uses"
FeatExt --> SenasaClient : "uses"
FeatExt --> StudBookClient : "uses"
FeatExt --> FeiClient : "uses"
StakeNotif --> UMA0104Client : "uses"

note right of DomainLayer
  **Sin dependencias**
  hacia otras capas
  (Domain Purity)
end note

note right of InfraLayer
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
@startuml UC05_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam classAttributeIconSize 0

title Diseño Final de Clases — UC05: Detectar y Resolver Duplicados (疾風)

package "🎯 Domain Layer" {
    
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - nombre: string
        - estadoVital: EstadoVital
        - tenantId: UUID
        - version: number
        - identificadores: Identificador[]
        - deteccionesDuplicados: DeteccionDuplicado[]
        - revisionesManuales: RevisionManual[]
        - merges: MergeIdentidades[]
        - desambiguaciones: Desambiguacion[]
        - domainEvents: DomainEvent[]
        + static load(id: UUID, repo: EquinoRepository): Result<Equino, Error>
        + detectarDuplicados(nuevoIdentificador: Identificador): Result<DeteccionDuplicado, Error>
        + resolverDuplicado(deteccionId: UUID, decision: DecisionHumana): Result<void, Error>
        + ejecutarMerge(equinoSecundarioId: UUID, config: MergeConfig): Result<MergeIdentidades, Error>
        + ejecutarDesambiguacion(deteccionId: UUID, justificacion: string): Result<Desambiguacion, Error>
        + enviarFeedbackML(deteccionId: UUID, feedback: FeedbackRevisor): Result<void, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
    
    class DeteccionDuplicado <<Entity>> {
        - id: UUID
        - equinoOrigenId: UUID
        - equinoComparadoId: UUID
        - identificadorOrigen: Identificador
        - identificadorComparado: Identificador
        - tipoDeteccion: TipoDeteccionEnum
        - scoreSimilitud: ScoreSimilitud
        - featuresExtraidas: Features
        - decisionML: DecisionML
        - decisionHumana: DecisionHumana?
        - estado: EstadoRevisionEnum
        - revisorAsignadoDID: DID?
        - fechaAsignacion: DateTime?
        - fechaRevision: DateTime?
        - tenantId: UUID
        + static crear(equinoOrigen: Equino, equinoComparado: Equino, score: ScoreSimilitud, decision: DecisionML): Result<DeteccionDuplicado, Error>
        + asignarRevisor(revisorDID: DID): Result<void, Error>
        + resolver(decision: DecisionHumana): Result<void, Error>
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
        + requiereRevisionManual(): boolean
    }
    
    class ColaRevisionDuplicados <<Entity>> {
        - id: UUID
        - deteccionId: UUID
        - revisorDID: DID
        - prioridad: number
        - fechaAsignacion: DateTime
        - fechaLimiteRevision: DateTime
        - estado: EstadoRevisionEnum
        - reasignaciones: number
        + static crear(deteccionId: UUID, revisorDID: DID, prioridad: number): Result<ColaRevisionDuplicados, Error>
        + reasignar(nuevoRevisorDID: DID): Result<void, Error>
        + escalarASupervisor(): Result<void, Error>
        + estaVencida(): boolean
    }
    
    class RevisionManual <<Entity>> {
        - id: UUID
        - deteccionId: UUID
        - revisorDID: DID
        - decision: DecisionHumana
        - justificacion: string
        - kycValidado: boolean
        - fechaRevision: DateTime
        - auditEntry: AuditEntry
        + static crear(deteccionId: UUID, revisorDID: DID, decision: DecisionHumana, justificacion: string): Result<RevisionManual, Error>
        + validarKYC(): Result<void, Error>
        + esValida(): boolean
    }
    
    class MergeIdentidades <<Entity>> {
        - id: UUID
        - equinoPrimarioId: UUID
        - equinoSecundarioId: UUID
        - deteccionId: UUID
        - tipoMerge: TipoMergeEnum
        - camposFusionados: string[]
        - camposPreservados: string[]
        - didDefinitivoPreservado: DIDDefinitivo
        - historialPreservado: boolean
        - referenciasActualizadas: number
        - fechaMerge: DateTime
        - auditEntry: AuditEntry
        + static crear(equinoPrimario: Equino, equinoSecundario: Equino, deteccionId: UUID, config: MergeConfig): Result<MergeIdentidades, Error>
        + ejecutar(): Result<void, Error>
        + rollback(): Result<void, Error>
        + esAtomico(): boolean
    }
    
    class Desambiguacion <<Entity>> {
        - id: UUID
        - deteccionId: UUID
        - equinoOrigenId: UUID
        - equinoComparadoId: UUID
        - revisorDID: DID
        - justificacion: string
        - feedbackML: FeedbackRevisor
        - fechaDesambiguacion: DateTime
        - auditEntry: AuditEntry
        + static crear(deteccionId: UUID, equinoOrigen: Equino, equinoComparado: Equino, revisorDID: DID, justificacion: string): Result<Desambiguacion, Error>
        + enviarFeedbackML(): Result<void, Error>
        + esValida(): boolean
    }
    
    class MLModel <<Entity>> {
        - id: UUID
        - nombre: string
        - version: string
        - tipo: TipoMLModelEnum
        - estado: EstadoMLModelEnum
        - accuracy: number
        - precision: number
        - recall: number
        - f1Score: number
        - fairnessScore: number
        - fechaEntrenamiento: DateTime
        - fechaActivacion: DateTime
        - fechaDesactivacion: DateTime?
        - hashIntegridad: string
        - ethicsBoardApproved: boolean
        - datasetEntrenamientoId: UUID
        - tenantId: UUID
        - metadata: JSONB
        + static crear(nombre: string, version: string, tipo: TipoMLModelEnum): Result<MLModel, Error>
        + activar(): Result<void, Error>
        + desactivar(razon: string): Result<void, Error>
        + actualizarMetricas(metricas: MLMetricValue): Result<void, Error>
        + solicitarAprobacionEthics(): Result<void, Error>
        + esActivo(): boolean
        + esAccuracyValido(): boolean
        + esFairnessValido(): boolean
    }
    
    class MLMetric <<Entity>> {
        - id: UUID
        - mlModelId: UUID
        - accuracy: number
        - precision: number
        - recall: number
        - f1Score: number
        - falsePositiveRate: number
        - falseNegativeRate: number
        - fairnessScore: number
        - fechaMedicion: DateTime
        - datasetId: UUID
        + static crear(mlModelId: UUID, metricas: MLMetricValue): Result<MLMetric, Error>
        + esAccuracyValido(): boolean
        + esFairnessValido(): boolean
    }
    
    class ScoreSimilitud <<Value Object>> {
        - valor: number
        - tipoSimilitud: TipoSimilitudEnum
        + static crear(valor: number, tipo: TipoSimilitudEnum): Result<ScoreSimilitud, Error>
        + validar(): boolean
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
        + esNoDuplicado(): boolean
    }
    
    class Features <<Value Object>> {
        - microchipFeatures: JSONB?
        - uelnFeatures: JSONB?
        - nombreFeatures: JSONB?
        - fotoFeatures: JSONB?
        - caracteristicasFeatures: JSONB?
        - fechaExtraccion: DateTime
        + static crear(equino: Equino): Result<Features, Error>
        + validar(): boolean
    }
    
    class DecisionML <<Value Object>> {
        - tipoDeteccion: TipoDeteccionEnum
        - scoreConfianza: ScoreConfianza
        - featuresUsadas: string[]
        - modeloVersion: string
        - fechaDecision: DateTime
        - explicabilidad: string
        + static crear(tipo: TipoDeteccionEnum, score: ScoreConfianza, modelo: string): Result<DecisionML, Error>
        + validar(): boolean
        + esExplicable(): boolean
    }
    
    class DecisionHumana <<Value Object>> {
        - tipoResolucion: TipoResolucionEnum
        - revisorDID: DID
        - justificacion: string
        - fechaDecision: DateTime
        - kycValidado: boolean
        + static crear(tipo: TipoResolucionEnum, revisorDID: DID, justificacion: string): Result<DecisionHumana, Error>
        + validar(): boolean
        + tieneJustificacionSuficiente(): boolean
    }
    
    class Threshold <<Value Object>> {
        - tipoIdentificador: TipoIdentificadorEnum
        - limiteExacto: number
        - limiteProbable: number
        - fechaActualizacion: DateTime
        - actualizadoPor: DID
        + static crear(tipo: TipoIdentificadorEnum, exacto: number, probable: number): Result<Threshold, Error>
        + validar(): boolean
        + clasificar(score: ScoreSimilitud): TipoDeteccionEnum
    }
    
    class MLMetricValue <<Value Object>> {
        - accuracy: number
        - precision: number
        - recall: number
        - f1Score: number
        - falsePositiveRate: number
        - falseNegativeRate: number
        - fairnessScore: number
        - fechaMedicion: DateTime
        + static crear(accuracy: number, precision: number, recall: number, f1: number): Result<MLMetricValue, Error>
        + validar(): boolean
        + esAccuracyValido(): boolean
        + esFairnessValido(): boolean
    }
    
    class FeedbackRevisor <<Value Object>> {
        - deteccionId: UUID
        - decisionCorrecta: boolean
        - tipoFeedback: TipoFeedbackEnum
        - comentarios: string
        - revisorDID: DID
        - fechaFeedback: DateTime
        + static crear(deteccionId: UUID, decisionCorrecta: boolean, tipo: TipoFeedbackEnum, comentarios: string): Result<FeedbackRevisor, Error>
        + validar(): boolean
    }
    
    class AuditEntry <<Value Object>> {
        - actorDID: DID
        - accion: string
        - recurso: string
        - fecha: DateTime
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        + static crear(actorDID: DID, accion: string, recurso: string): Result<AuditEntry, Error>
        + validar(): boolean
        + esInmutable(): boolean
    }
    
    class DuplicadoDetectado <<Domain Event>> {
        + deteccionId: UUID
        + equinoOrigenId: UUID
        + equinoComparadoId: UUID
        + tipoDeteccion: TipoDeteccionEnum
        + scoreSimilitud: ScoreSimilitud
        + timestamp: DateTime
    }
    
    class DuplicadoProbableDetectado <<Domain Event>> {
        + deteccionId: UUID
        + equinoOrigenId: UUID
        + equinoComparadoId: UUID
        + scoreSimilitud: ScoreSimilitud
        + revisorAsignadoDID: DID
        + timestamp: DateTime
    }
    
    class DuplicadoResuelto <<Domain Event>> {
        + deteccionId: UUID
        + tipoResolucion: TipoResolucionEnum
        + revisorDID: DID
        + timestamp: DateTime
    }
    
    class IdentidadesFusionadas <<Domain Event>> {
        + mergeId: UUID
        + equinoPrimarioId: UUID
        + equinoSecundarioId: UUID
        + tipoMerge: TipoMergeEnum
        + camposFusionados: string[]
        + timestamp: DateTime
    }
    
    class DesambiguacionCompletada <<Domain Event>> {
        + desambiguacionId: UUID
        + equinoOrigenId: UUID
        + equinoComparadoId: UUID
        + revisorDID: DID
        + feedbackEnviado: boolean
        + timestamp: DateTime
    }
    
    class MLModelDesactivado <<Domain Event>> {
        + mlModelId: UUID
        + razon: string
        + accuracyAnterior: number
        + timestamp: DateTime
    }
    
    class ThresholdAjustado <<Domain Event>> {
        + thresholdId: UUID
        + tipoIdentificador: TipoIdentificadorEnum
        + limiteExactoAnterior: number
        + limiteExactoNuevo: number
        + limiteProbableAnterior: number
        + limiteProbableNuevo: number
        + timestamp: DateTime
    }
    
    interface DeteccionDuplicadoRepository <<Port>> {
        + save(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<DeteccionDuplicado, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<DeteccionDuplicado[], Error>>
        + findPendingReview(): Promise<Result<DeteccionDuplicado[], Error>>
    }
    
    interface MLModelRepository <<Port>> {
        + save(model: MLModel): Promise<Result<void, Error>>
        + findActivo(): Promise<Result<MLModel, Error>>
        + findById(id: UUID): Promise<Result<MLModel, Error>>
    }
    
    interface ColaRevisionRepository <<Port>> {
        + save(cola: ColaRevisionDuplicados): Promise<Result<void, Error>>
        + findVencidas(): Promise<Result<ColaRevisionDuplicados[], Error>>
        + findByRevisor(revisorDID: DID): Promise<Result<ColaRevisionDuplicados[], Error>>
    }
    
    interface IMLInferenceService <<Port>> {
        + calculateSimilarity(features1: Features, features2: Features, mlModelId: UUID): Promise<Result<ScoreSimilitud, Error>>
        + checkCircuitBreaker(): Promise<Result<boolean, Error>>
    }
    
    interface IEthicsAuditService <<Port>> {
        + auditMLModel(mlModelId: UUID): Promise<Result<AuditReport, Error>>
        + requestApproval(mlModelId: UUID): Promise<Result<void, Error>>
    }
}

package "📦 Application Layer" {
    
    class DuplicateDetectionCoordinator {
        - equinoRepo: EquinoRepository
        - deteccionRepo: DeteccionDuplicadoRepository
        - mlModelRepo: MLModelRepository
        - colaRepo: ColaRevisionRepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - ownerVal: OwnerValidator
        - equinoVal: EquinoValidator
        - featureExt: FeatureExtractor
        - mlInference: MLInferenceService
        - simCalc: SimilarityCalculator
        - mlDecision: MLDecisionMaker
        - threshMgr: ThresholdManager
        - cbml: CircuitBreakerML
        - revQueueMgr: RevisionQueueManager
        - revCoord: RevisionCoordinator
        - mergeCoord: MergeCoordinator
        - desambCoord: DesambiguacionCoordinator
        - feedProc: FeedbackProcessor
        - auditMgr: AuditTrailManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealMgr: SealingManager
        - stakeholderNotif: StakeholderNotifier
        - uow: UnitOfWork
        + detectarDuplicados(equinoId: UUID, nuevoIdentificador: Identificador, actor: ActorContext): Promise<Result<DeteccionResponse, Error>>
        + resolverDuplicado(deteccionId: UUID, decision: DecisionHumana, actor: ActorContext): Promise<Result<void, Error>>
        + ejecutarMerge(equinoPrimarioId: UUID, equinoSecundarioId: UUID, deteccionId: UUID, config: MergeConfig, actor: ActorContext): Promise<Result<MergeIdentidades, Error>>
        + ejecutarDesambiguacion(deteccionId: UUID, justificacion: string, actor: ActorContext): Promise<Result<Desambiguacion, Error>>
        + enviarFeedbackML(deteccionId: UUID, feedback: FeedbackRevisor, actor: ActorContext): Promise<Result<void, Error>>
        + ajustarThresholds(tipo: TipoIdentificador, limiteExacto: number, limiteProbable: number, actor: ActorContext): Promise<Result<void, Error>>
        + auditarDecisionesML(mlModelId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>
    }
    
    class MLInferenceService {
        - mlModelClient: MLModelServiceClient
        - gpuClient: GPUClient
        - circuitBreaker: CircuitBreaker
        - heuristicSvc: HeuristicRulesService
        + calculateSimilarity(features1: Features, features2: Features, mlModelId: UUID): Promise<Result<ScoreSimilitud, Error>>
        + loadMLModel(mlModelId: UUID): Promise<Result<MLModel, Error>>
        + checkCircuitBreaker(): Promise<Result<boolean, Error>>
        + fallbackToHeuristics(features1: Features, features2: Features): Promise<Result<ScoreSimilitud, Error>>
    }
    
    class FeatureExtractor {
        - senasaClient: SENASAClient
        - studBookClient: StudBookClient
        - feiClient: FEIClient
        + extractFeatures(identificador: Identificador): Promise<Result<Features, Error>>
        - extractMicrochipFeatures(microchip: string): Promise<Result<JSONB, Error>>
        - extractUELNFeatures(ueln: string): Promise<Result<JSONB, Error>>
        - extractNombreFeatures(nombre: string): Promise<Result<JSONB, Error>>
        - extractFotoFeatures(fotoUrl: string): Promise<Result<JSONB, Error>>
    }
    
    class SimilarityCalculator {
        + calculateScore(features1: Features, features2: Features): Result<ScoreSimilitud, Error>
        - applyPonderation(scores: Map<TipoSimilitudEnum, number>): number
    }
    
    class MLDecisionMaker {
        - threshMgr: ThresholdManager
        + makeDecision(score: ScoreSimilitud, threshold: Threshold): Result<DecisionML, Error>
        - compareWithThresholds(score: number, threshold: Threshold): TipoDeteccionEnum
    }
    
    class ThresholdManager {
        - thresholdRepo: ThresholdRepository
        + loadThresholds(tipo: TipoIdentificador): Promise<Result<Threshold, Error>>
        + adjustThresholds(metrics: MLMetricValue): Promise<Result<void, Error>>
        + saveThreshold(threshold: Threshold): Promise<Result<void, Error>>
    }
    
    class HeuristicRulesService {
        + fallbackToHeuristics(features1: Features, features2: Features): Result<ScoreSimilitud, Error>
        - applyExactMatch(features1: Features, features2: Features): number
        - applySubstringMatch(features1: Features, features2: Features): number
        - applyLevenshteinDistance(s1: string, s2: string): number
    }
    
    class CircuitBreakerML {
        - state: 'CLOSED' | 'OPEN' | 'HALF_OPEN'
        - failureCount: number
        - lastFailureTime: DateTime
        - threshold: number
        - timeout: number
        - resetTimeout: number
        + execute<T>(fn: () => Promise<T>): Promise<T>
        + getState(): string
        + reset(): void
    }
    
    class RevisionQueueManager {
        - colaRepo: ColaRevisionRepository
        - hitoClient: HITOClient
        - kycVal: KYCValidator
        + assignReviewer(deteccion: DeteccionDuplicado): Promise<Result<ColaRevisionDuplicados, Error>>
        + reassignReviewer(colaId: UUID): Promise<Result<void, Error>>
        + escalateToSupervisor(colaId: UUID): Promise<Result<void, Error>>
        + checkTimeout(colaId: UUID): Promise<Result<boolean, Error>>
        - findAvailableReviewer(): Promise<Result<Revisor, Error>>
        - applyRoundRobinStrategy(): Promise<Result<Revisor, Error>>
    }
    
    class RevisionCoordinator {
        - revisionRepo: RevisionManualRepository
        - kycVal: KYCValidator
        + coordinateReview(deteccionId: UUID, decision: DecisionHumana, actor: ActorContext): Promise<Result<RevisionManual, Error>>
        - validateReviewer(revisorDID: DID): Promise<Result<void, Error>>
    }
    
    class KYCValidator {
        - hitoClient: HITOClient
        + validateKYC(revisorDID: DID): Promise<Result<void, Error>>
    }
    
    class MergeCoordinator {
        - mergeRepo: MergeIdentidadesRepository
        - persistMgr: PersistenceManager
        + executeMerge(equinoPrimario: Equino, equinoSecundario: Equino, deteccionId: UUID, config: MergeConfig): Promise<Result<MergeIdentidades, Error>>
        + validateMergePossible(equinoPrimario: Equino, equinoSecundario: Equino): Result<void, Error>
        - executeAtomicMerge(equinoPrimario: Equino, equinoSecundario: Equino, config: MergeConfig): Promise<Result<MergeIdentidades, Error>>
        - validateConsistency(equinoPrimario: Equino, equinoSecundario: Equino): Result<boolean, Error>
    }
    
    class DesambiguacionCoordinator {
        - desambRepo: DesambiguacionRepository
        - feedProc: FeedbackProcessor
        + executeDesambiguacion(deteccion: DeteccionDuplicado, justificacion: string, actor: ActorContext): Promise<Result<Desambiguacion, Error>>
    }
    
    class FeedbackProcessor {
        - feedbackRepo: FeedbackRevisorRepository
        - mlTraining: MLTrainingService
        + processFeedback(deteccionId: UUID, feedback: FeedbackRevisor, actor: ActorContext): Promise<Result<void, Error>>
        + updateTrainingDataset(feedback: FeedbackRevisor): Promise<Result<void, Error>>
        + validateFeedback(feedback: FeedbackRevisor): Result<boolean, Error>
        + triggerRetraining(): Promise<Result<void, Error>>
    }
    
    class MLTrainingService {
        - mlModelRepo: MLModelRepository
        + updateTrainingDataset(feedback: FeedbackRevisor): Promise<Result<void, Error>>
        + iniciarReentrenamiento(): Promise<Result<void, Error>>
        + checkRetrainingNeeded(metrics: MLMetricValue): boolean
    }
    
    class MLMetricsMonitor {
        - mlMetricRepo: MLMetricRepository
        - threshMgr: ThresholdManager
        + monitorMetrics(): Promise<Result<void, Error>>
        + checkAccuracy(mlModel: MLModel): Result<boolean, Error>
        + checkFairness(mlModel: MLModel): Result<boolean, Error>
    }
    
    class EthicsAuditor {
        - ethicsClient: EthicsBoardClient
        - mlModelRepo: MLModelRepository
        - mlMetricRepo: MLMetricRepository
        + auditMLModel(mlModelId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>
        + auditMLDecisions(deteccionId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>
        + verifyFairness(mlModelId: UUID): Promise<Result<FairnessReport, Error>>
        + verifyTransparency(mlModelId: UUID): Promise<Result<TransparencyReport, Error>>
        + verifyAccountability(mlModelId: UUID): Promise<Result<AccountabilityReport, Error>>
        + requestEthicsBoardApproval(mlModelId: UUID): Promise<Result<void, Error>>
    }
    
    class AuditTrailManager {
        - auditRepo: AuditEntryRepository
        - kizushiClient: KIZUSHIClient
        + logAuditEntry(actorDID: DID, accion: string, recurso: string): Promise<Result<AuditEntry, Error>>
        + queryAuditTrail(filtros: AuditFiltros): Promise<Result<AuditEntry[], Error>>
        + exportAuditTrail(formato: 'JSON' | 'PDF'): Promise<Result<ExportedAudit, Error>>
    }
    
    class PersistenceManager {
        - equinoRepo: EquinoRepository
        - deteccionRepo: DeteccionDuplicadoRepository
        - colaRepo: ColaRevisionRepository
        - revisionRepo: RevisionManualRepository
        - mergeRepo: MergeIdentidadesRepository
        - desambRepo: DesambiguacionRepository
        - mlModelRepo: MLModelRepository
        - uow: UnitOfWork
        + persistData(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>
        + persistMerge(merge: MergeIdentidades): Promise<Result<void, Error>>
        + persistDesambiguacion(desamb: Desambiguacion): Promise<Result<void, Error>>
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
    
    class StakeholderNotifier {
        - notifyClient: NOTIFYClient
        - senasaClient: SENASAClient
        - studBookClient: StudBookClient
        - feiClient: FEIClient
        - uma0104Client: UMA0104Client
        + notifyStakeholders(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>
        + notifyMLEngineer(message: string): Promise<Result<void, Error>>
        + notifyEthicsBoard(message: string): Promise<Result<void, Error>>
    }
    
    class DeteccionFactory {
        + static create(equinoOrigen: Equino, equinoComparado: Equino, score: ScoreSimilitud, decision: DecisionML): Result<DeteccionDuplicado, Error>
    }
    
    class MergeFactory {
        + static create(equinoPrimario: Equino, equinoSecundario: Equino, deteccionId: UUID, config: MergeConfig): Result<MergeIdentidades, Error>
    }
    
    class MLModelFactory {
        + static create(nombre: string, version: string, tipo: TipoMLModelEnum): Result<MLModel, Error>
    }
    
    class DuplicadoExactoSpecification {
        + isSatisfiedBy(score: ScoreSimilitud): boolean
    }
    
    class DuplicadoProbableSpecification {
        + isSatisfiedBy(score: ScoreSimilitud): boolean
    }
    
    class MergePosibleSpecification {
        + isSatisfiedBy(equinoPrimario: Equino, equinoSecundario: Equino): boolean
    }
    
    class EthicsCompliantSpecification {
        + isSatisfiedBy(mlModel: MLModel): boolean
    }
    
    class MLAccuracyValidoSpecification {
        + isSatisfiedBy(mlModel: MLModel): boolean
    }
    
    class DetectarDuplicadosCommand <<DTO>> {
        + equinoId: UUID
        + nuevoIdentificador: Identificador
    }
    
    class ResolverDuplicadoCommand <<DTO>> {
        + deteccionId: UUID
        + decision: DecisionHumana
        + justificacion: string
    }
    
    class MergeConfig <<DTO>> {
        + tipoMerge: TipoMergeEnum
        + camposFusionados: string[]
        + camposPreservados: string[]
        + equinoPrimarioId: UUID
        + equinoSecundarioId: UUID
    }
    
    class DeteccionResponse <<DTO>> {
        + id: UUID
        + tipoDeteccion: TipoDeteccionEnum
        + scoreSimilitud: number
        + equinoOrigenId: UUID
        + equinoComparadoId: UUID
        + decisionML: DecisionML
        + estado: EstadoRevisionEnum
        + warning?: string
    }
}

package "🖥️ Interface Layer" {
    
    class DuplicadoController {
        - coordinator: DuplicateDetectionCoordinator
        + post(body: DetectarDuplicadosDTO, headers: RequestHeaders): Promise<Response>
        + getColaRevision(headers: RequestHeaders): Promise<Response>
        + getDeteccion(id: UUID, headers: RequestHeaders): Promise<Response>
        + postResolver(id: UUID, body: ResolverDuplicadoDTO, headers: RequestHeaders): Promise<Response>
        + postMerge(body: MergeDTO, headers: RequestHeaders): Promise<Response>
        + postDesambiguar(id: UUID, body: DesambiguacionDTO, headers: RequestHeaders): Promise<Response>
        + postFeedback(id: UUID, body: FeedbackDTO, headers: RequestHeaders): Promise<Response>
        + getAuditTrail(queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + putThresholds(body: ThresholdDTO, headers: RequestHeaders): Promise<Response>
        + getMetricsML(headers: RequestHeaders): Promise<Response>
        + postEthicsAudit(id: UUID, headers: RequestHeaders): Promise<Response>
    }
    
    class DetectarDuplicadosDTO {
        + equino_id: string
        + nuevo_identificador: object
    }
    
    class ResolverDuplicadoDTO {
        + decision: string
        + justificacion: string
    }
    
    class MergeDTO {
        + equino_primario_id: string
        + equino_secundario_id: string
        + deteccion_id: string
        + tipo_merge: string
        + campos_fusionados: string[]
    }
    
    class DesambiguacionDTO {
        + justificacion: string
    }
    
    class FeedbackDTO {
        + decision_correcta: boolean
        + tipo_feedback: string
        + comentarios: string
    }
    
    class ThresholdDTO {
        + tipo_identificador: string
        + limite_exacto: number
        + limite_probable: number
    }
}

package "⚙️ Infrastructure Layer" {
    
    class PostgreSQLDeteccionRepository {
        - connection: Pool
        + save(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<DeteccionDuplicado, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<DeteccionDuplicado[], Error>>
        + findPendingReview(): Promise<Result<DeteccionDuplicado[], Error>>
    }
    
    class PostgreSQLMLModelRepository {
        - connection: Pool
        + save(model: MLModel): Promise<Result<void, Error>>
        + findActivo(): Promise<Result<MLModel, Error>>
        + findById(id: UUID): Promise<Result<MLModel, Error>>
    }
    
    class KafkaEventPublisher {
        - producer: Producer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
    }
    
    class KIZUSHIClient {
        - grpcChannel: Channel
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
        + logAudit(entry: AuditEntry): Promise<Result<void, Error>>
    }
    
    class MLModelServiceClient {
        - grpcChannel: Channel
        + inference(features1: Features, features2: Features, modelId: UUID): Promise<Result<ScoreSimilitud, Error>>
    }
    
    class GPUClient {
        - grpcChannel: Channel
        + compute(features1: Features, features2: Features, modelId: UUID): Promise<Result<number, Error>>
    }
    
    class EthicsBoardClient {
        - httpClient: HttpClient
        + audit(mlModelId: UUID): Promise<Result<AuditReport, Error>>
        + requestApproval(mlModelId: UUID): Promise<Result<void, Error>>
    }
    
    class SENASAClient {
        - httpClient: HttpClient
        + validateMicrochip(microchip: string): Promise<Result<SENASAResponse, Error>>
    }
    
    class StudBookClient {
        - httpClient: HttpClient
        + validateUELN(ueln: string): Promise<Result<StudBookResponse, Error>>
    }
    
    class FEIClient {
        - httpClient: HttpClient
        + validateRegistroFEI(registro: string): Promise<Result<FEIResponse, Error>>
    }
    
    class UMA0104Client {
        - httpClient: HttpClient
        + notifyBlocking(equinoId: UUID): Promise<Result<void, Error>>
        + notifyFlagging(equinoId: UUID): Promise<Result<void, Error>>
        + notifyMerge(equinoPrimarioId: UUID, equinoSecundarioId: UUID): Promise<Result<void, Error>>
    }
}

' Relaciones de dominio
Equino "1" *-- "0..*" DeteccionDuplicado : "registra"
Equino "1" *-- "0..*" RevisionManual : "ejecuta"
Equino "1" *-- "0..*" MergeIdentidades : "fusiona"
Equino "1" *-- "0..*" Desambiguacion : "desambigua"
Equino "1" *-- "0..*" Identificador : "tiene"

DeteccionDuplicado "1" -- "1" ScoreSimilitud : "tiene score"
DeteccionDuplicado "1" -- "1" Features : "tiene features"
DeteccionDuplicado "1" -- "1" DecisionML : "tiene decisión ML"
DeteccionDuplicado "0..1" -- "0..1" DecisionHumana : "tiene decisión humana"
DeteccionDuplicado "1" -- "0..1" ColaRevisionDuplicados : "asignado a"

RevisionManual "1" -- "1" DecisionHumana : "contiene"
RevisionManual "1" -- "1" AuditEntry : "firmado con"

MergeIdentidades "1" -- "1" AuditEntry : "firmado con"
MergeIdentidades "1" -- "1" DIDDefinitivo : "preserva"

Desambiguacion "1" -- "1" FeedbackRevisor : "envía feedback"
Desambiguacion "1" -- "1" AuditEntry : "firmado con"

MLModel "1" *-- "0..*" MLMetric : "monitorea"
MLModel "1" -- "0..*" MLEvent : "emite"

Equino ..> DuplicadoDetectado : "emite"
Equino ..> DuplicadoProbableDetectado : "emite"
Equino ..> DuplicadoResuelto : "emite"
Equino ..> IdentidadesFusionadas : "emite"
Equino ..> DesambiguacionCompletada : "emite"
MLModel ..> MLModelDesactivado : "emite"
ThresholdManager ..> ThresholdAjustado : "emite"

' Relaciones de aplicación
DuplicateDetectionCoordinator --> AuthenticationValidator
DuplicateDetectionCoordinator --> AuthorizationValidator
DuplicateDetectionCoordinator --> OwnerValidator
DuplicateDetectionCoordinator --> EquinoValidator
DuplicateDetectionCoordinator --> FeatureExtractor
DuplicateDetectionCoordinator --> MLInferenceService
DuplicateDetectionCoordinator --> SimilarityCalculator
DuplicateDetectionCoordinator --> MLDecisionMaker
DuplicateDetectionCoordinator --> ThresholdManager
DuplicateDetectionCoordinator --> CircuitBreakerML
DuplicateDetectionCoordinator --> RevisionQueueManager
DuplicateDetectionCoordinator --> RevisionCoordinator
DuplicateDetectionCoordinator --> MergeCoordinator
DuplicateDetectionCoordinator --> DesambiguacionCoordinator
DuplicateDetectionCoordinator --> FeedbackProcessor
DuplicateDetectionCoordinator --> AuditTrailManager
DuplicateDetectionCoordinator --> PersistenceManager
DuplicateDetectionCoordinator --> EventPublisher
DuplicateDetectionCoordinator --> SealingManager
DuplicateDetectionCoordinator --> StakeholderNotifier

MLInferenceService --> CircuitBreakerML
MLInferenceService --> HeuristicRulesService
RevisionCoordinator --> KYCValidator
MergeCoordinator --> PersistenceManager
DesambiguacionCoordinator --> FeedbackProcessor
FeedbackProcessor --> MLTrainingService
MLMetricsMonitor --> ThresholdManager
EthicsAuditor --> MLModel
EthicsAuditor --> MLMetric

' Relaciones de interfaz
DuplicadoController --> DuplicateDetectionCoordinator
DuplicadoController --> DetectarDuplicadosDTO
DuplicadoController --> ResolverDuplicadoDTO
DuplicadoController --> MergeDTO
DuplicadoController --> DesambiguacionDTO
DuplicadoController --> FeedbackDTO
DuplicadoController --> ThresholdDTO

' Relaciones de infraestructura
PostgreSQLDeteccionRepository ..|> DeteccionDuplicadoRepository
PostgreSQLMLModelRepository ..|> MLModelRepository
KafkaEventPublisher ..|> EventPublisher
MLInferenceService --> MLModelServiceClient
MLInferenceService --> GPUClient
EthicsAuditor --> EthicsBoardClient
FeatureExtractor --> SENASAClient
FeatureExtractor --> StudBookClient
FeatureExtractor --> FEIClient
StakeholderNotifier --> UMA0104Client

note right of Equino
  **Aggregate Root:**
  - Controla detección
  - Controla resolución
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con ML Model
end note

note right of DeteccionDuplicado
  **Entity Principal:**
  - Dos niveles (exacto/probable)
  - Score de similitud
  - Features extraídas
  - Decisiones ML + humana
end note

note right of MLModel
  **ML Model:**
  - Versionado semver
  - Métricas accuracy
  - Feedback loop
  - Ethics Board approval
  - Circuit breaker
end note

note right of DuplicateDetectionCoordinator
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de detección y resolución
  de duplicados
end note

note right of EthicsAuditor
  **Ethics Oversight:**
  - Audita decisiones ML
  - Verifica fairness
  - Aprueba modelos
  - IEEE 7010 compliance
end note

@enduml
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Equino |
| **Domain** | Entity | 8 | DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric, Equino |
| **Domain** | Value Object | 12 | ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue, ScoreConfianza, FeedbackRevisor, AuditEntry, MLEvent, FirmaHibrida, TipoDeteccion |
| **Domain** | Domain Event | 7 | DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado |
| **Domain** | Repository Port | 4 | DeteccionDuplicadoRepository, MLModelRepository, ColaRevisionRepository, RevisionManualRepository |
| **Domain** | Other Ports | 2 | IMLInferenceService, IEthicsAuditService |
| **Application** | Coordinator | 1 | DuplicateDetectionCoordinator |
| **Application** | ML Services | 6 | MLInferenceService, FeatureExtractor, SimilarityCalculator, MLDecisionMaker, ConfidenceCalculator, MLTrainingService |
| **Application** | Managers | 8 | ThresholdManager, RevisionQueueManager, RevisionCoordinator, MergeCoordinator, DesambiguacionCoordinator, FeedbackProcessor, MLMetricsMonitor, AuditTrailManager |
| **Application** | Validators | 4 | AuthenticationValidator, AuthorizationValidator, OwnerValidator, EquinoValidator, KYCValidator |
| **Application** | Other Services | 6 | HeuristicRulesService, CircuitBreakerML, EthicsAuditor, PersistenceManager, EventPublisher, SealingManager, StakeholderNotifier, ResolutionService |
| **Application** | Factories | 3 | DeteccionFactory, MergeFactory, MLModelFactory |
| **Application** | Specifications | 5 | DuplicadoExacto, DuplicadoProbable, MergePosible, EthicsCompliant, MLAccuracyValido |
| **Application** | DTOs | 4 | DetectarDuplicadosCommand, ResolverDuplicadoCommand, MergeConfig, DeteccionResponse |
| **Interface** | Controller | 1 | DuplicadoController |
| **Interface** | DTOs | 6 | DetectarDuplicadosDTO, ResolverDuplicadoDTO, MergeDTO, DesambiguacionDTO, FeedbackDTO, ThresholdDTO |
| **Infrastructure** | Repository Adapters | 3 | PostgreSQLDeteccionRepository, PostgreSQLMLModelRepository, PostgreSQLColaRevisionRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 11 | MLModelServiceClient, GPUClient, EthicsBoardClient, KIZUSHIClient, SENASAClient, StudBookClient, FEIClient, UMA0104Client, SHUGOClient, HITOClient, NOTIFYClient |
| **TOTAL** | — | **~100** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Equino (con detección y resolución de duplicados)

```typescript
// domain/entities/equino.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { DIDDefinitivo } from '../value-objects/did-definitivo.vo';
import { EstadoVital } from '../value-objects/estado-vital.vo';
import { Identificador } from './identificador.entity';
import { DeteccionDuplicado } from './deteccion-duplicado.entity';
import { ColaRevisionDuplicados } from './cola-revision-duplicados.entity';
import { RevisionManual } from './revision-manual.entity';
import { MergeIdentidades } from './merge-identidades.entity';
import { Desambiguacion } from './desambiguacion.entity';
import { DecisionHumana } from '../value-objects/decision-humana.vo';
import { FeedbackRevisor } from '../value-objects/feedback-revisor.vo';
import { MergeConfig } from '../../application/dtos/merge-config.dto';
import { DuplicadoDetectado } from '../events/duplicado-detectado.event';
import { DuplicadoProbableDetectado } from '../events/duplicado-probable-detectado.event';
import { DuplicadoResuelto } from '../events/duplicado-resuelto.event';
import { IdentidadesFusionadas } from '../events/identidades-fusionadas.event';
import { DesambiguacionCompletada } from '../events/desambiguacion-completada.event';

export class Equino extends AggregateRoot {
  private constructor(props: EquinoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>> {
    const equinoResult = await repo.findById(id);
    if (equinoResult.isFailure) return Result.fail(equinoResult.error);
    
    const equino = equinoResult.value;
    
    // INV-UC05-023: Tenant isolation
    // (Se valida a nivel de aplicación)
    
    return Result.ok(equino);
  }
  
  public detectarDuplicados(nuevoIdentificador: Identificador): Result<DeteccionDuplicado[], Error> {
    // INV-UC05-022: Integración bidireccional
    // Este método es llamado desde DuplicateDetectionCoordinator
    // que ya ha validado autenticación, autorización, propietario, etc.
    
    const detecciones: DeteccionDuplicado[] = [];
    
    // Comparar con todos los identificadores existentes
    for (const identificadorExistente of this.identificadores) {
      // La detección real se hace en MLInferenceService
      // Aquí solo preparamos los candidatos
      detecciones.push({
        equinoOrigen: this,
        equinoComparado: this, // Se actualiza en el coordinator
        identificadorOrigen: nuevoIdentificador,
        identificadorComparado: identificadorExistente,
      } as Partial<DeteccionDuplicado> as DeteccionDuplicado);
    }
    
    return Result.ok(detecciones);
  }
  
  public resolverDuplicado(deteccionId: UUID, decision: DecisionHumana): Result<void, Error> {
    const deteccion = this.deteccionesDuplicados.find(d => d.id === deteccionId);
    if (!deteccion) {
      return Result.fail(new DeteccionNoEncontradaError(deteccionId));
    }
    
    // INV-UC05-004: Justificación obligatoria
    if (!decision.tieneJustificacionSuficiente()) {
      return Result.fail(new JustificacionInsuficienteError(decision.justificacion.length));
    }
    
    // INV-UC05-003: Revisión con KYC
    if (!decision.kycValidado) {
      return Result.fail(new KYCNoValidadoError(decision.revisorDID));
    }
    
    deteccion.resolver(decision);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new DuplicadoResuelto({
      deteccionId: deteccion.id,
      tipoResolucion: decision.tipoResolucion,
      revisorDID: decision.revisorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public ejecutarMerge(equinoSecundarioId: UUID, config: MergeConfig): Result<MergeIdentidades, Error> {
    // INV-UC05-005: Merge atómico
    // La atomicidad se garantiza en MergeCoordinator
    
    const merge = MergeIdentidades.crear(this, equinoSecundarioId, config);
    if (merge.isFailure) return Result.fail(merge.error);
    
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new IdentidadesFusionadas({
      mergeId: merge.value.id,
      equinoPrimarioId: this.id,
      equinoSecundarioId: equinoSecundarioId,
      tipoMerge: config.tipoMerge,
      camposFusionados: config.camposFusionados,
      timestamp: new Date(),
    }));
    
    return Result.ok(merge.value);
  }
  
  public ejecutarDesambiguacion(deteccionId: UUID, justificacion: string, revisorDID: DID): Result<Desambiguacion, Error> {
    const deteccion = this.deteccionesDuplicados.find(d => d.id === deteccionId);
    if (!deteccion) {
      return Result.fail(new DeteccionNoEncontradaError(deteccionId));
    }
    
    const desambiguacion = Desambiguacion.crear(deteccion, justificacion, revisorDID);
    if (desambiguacion.isFailure) return Result.fail(desambiguacion.error);
    
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new DesambiguacionCompletada({
      desambiguacionId: desambiguacion.value.id,
      equinoOrigenId: this.id,
      equinoComparadoId: deteccion.equinoComparadoId,
      revisorDID: revisorDID,
      feedbackEnviado: true,
      timestamp: new Date(),
    }));
    
    return Result.ok(desambiguacion.value);
  }
  
  public enviarFeedbackML(deteccionId: UUID, feedback: FeedbackRevisor): Result<void, Error> {
    const deteccion = this.deteccionesDuplicados.find(d => d.id === deteccionId);
    if (!deteccion) {
      return Result.fail(new DeteccionNoEncontradaError(deteccionId));
    }
    
    // INV-UC05-014: Feedback loop completo
    // El feedback se preserva para reentrenamiento
    
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-UC05-008: Audit trail completo
    // Se valida a nivel de aplicación
    
    // INV-UC05-009: Eventos sellados
    // Se valida a nivel de aplicación
    
    // INV-UC05-023: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
    
    // INV-UC05-025: Consentimiento para ML
    // Se valida a nivel de aplicación
  }
}
```

### 6.2. Entity: DeteccionDuplicado

```typescript
// domain/entities/deteccion-duplicado.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { ScoreSimilitud } from '../value-objects/score-similitud.vo';
import { Features } from '../value-objects/features.vo';
import { DecisionML } from '../value-objects/decision-ml.vo';
import { DecisionHumana } from '../value-objects/decision-humana.vo';
import { TipoDeteccionEnum } from '../value-objects/tipo-deteccion.enum';
import { EstadoRevisionEnum } from '../value-objects/estado-revision.enum';

export class DeteccionDuplicado extends Entity {
  private constructor(props: DeteccionDuplicadoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    equinoOrigenId: UUID,
    equinoComparadoId: UUID,
    score: ScoreSimilitud,
    decision: DecisionML,
    tenantId: UUID
  ): Result<DeteccionDuplicado, Error> {
    // INV-DET-002: Equinos diferentes
    if (equinoOrigenId === equinoComparadoId) {
      return Result.fail(new EquinosIgualesError(equinoOrigenId));
    }
    
    // INV-DET-001: Score válido
    if (!score.validar()) {
      return Result.fail(new ScoreInvalidoError(score.valor));
    }
    
    // INV-DET-004: Decisión ML presente
    if (!decision.validar()) {
      return Result.fail(new DecisionMLInvalidaError());
    }
    
    const deteccion = new DeteccionDuplicado({
      id: uuidv4(),
      equinoOrigenId,
      equinoComparadoId,
      scoreSimilitud: score,
      decisionML: decision,
      tipoDeteccion: decision.tipoDeteccion,
      featuresExtraidas: null, // Se asigna después
      decisionHumana: null,
      estado: EstadoRevisionEnum.Pendiente,
      revisorAsignadoDID: null,
      fechaAsignacion: null,
      fechaRevision: null,
      tenantId,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(deteccion);
  }
  
  public asignarRevisor(revisorDID: DID): Result<void, Error> {
    // INV-DET-005: Revisión humana para probables
    if (!this.esDuplicadoProbable()) {
      return Result.fail(new NoEsDuplicadoProbableError(this.id));
    }
    
    this.revisorAsignadoDID = revisorDID;
    this.fechaAsignacion = new Date();
    this.estado = EstadoRevisionEnum.Asignado;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public resolver(decision: DecisionHumana): Result<void, Error> {
    // INV-DET-005: Revisión humana obligatoria
    if (!decision.validar()) {
      return Result.fail(new DecisionHumanaInvalidaError());
    }
    
    this.decisionHumana = decision;
    this.fechaRevision = new Date();
    this.estado = EstadoRevisionEnum.Resuelto;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esDuplicadoExacto(): boolean {
    return this.scoreSimilitud.esDuplicadoExacto();
  }
  
  public esDuplicadoProbable(): boolean {
    return this.scoreSimilitud.esDuplicadoProbable();
  }
  
  public requiereRevisionManual(): boolean {
    // INV-UC05-018: Revisión humana obligatoria para probables
    return this.esDuplicadoProbable();
  }
  
  private validateInvariants(): void {
    // INV-DET-001: Score válido
    if (!this.scoreSimilitud.validar()) {
      throw new InvarianteVioladoError(`Score debe estar entre 0.0 y 1.0, recibido: ${this.scoreSimilitud.valor}`);
    }
    
    // INV-DET-002: Equinos diferentes
    if (this.equinoOrigenId === this.equinoComparadoId) {
      throw new InvarianteVioladoError(`equinoOrigenId debe ser diferente de equinoComparadoId`);
    }
    
    // INV-DET-003: Inmutabilidad
    // Una vez creada, solo se puede agregar datos (no modificar)
    
    // INV-DET-004: Decisión ML presente
    if (!this.decisionML) {
      throw new InvarianteVioladoError(`Toda detección debe tener decisión ML`);
    }
    
    // INV-DET-005: Revisión humana para probables
    if (this.esDuplicadoProbable() && this.estado === EstadoRevisionEnum.Resuelto && !this.decisionHumana) {
      throw new InvarianteVioladoError(`Duplicados probables deben tener revisión humana`);
    }
    
    // INV-DET-006: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
  }
}
```

### 6.3. Entity: MLModel

```typescript
// domain/entities/ml-model.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { MLMetricValue } from '../value-objects/ml-metric-value.vo';
import { EstadoMLModelEnum } from '../value-objects/estado-ml-model.enum';
import { TipoMLModelEnum } from '../value-objects/tipo-ml-model.enum';
import { MLModelDesactivado } from '../events/ml-model-desactivado.event';

export class MLModel extends Entity {
  private circuitBreaker: CircuitBreaker;
  
  private constructor(props: MLModelProps) {
    super(props);
    this.circuitBreaker = new CircuitBreaker({
      threshold: 5,
      timeout: 30000,
      resetTimeout: 60000,
    });
    this.validateInvariants();
  }
  
  public static crear(nombre: string, version: string, tipo: TipoMLModelEnum): Result<MLModel, Error> {
    // INV-ML-005: Versionado semver
    if (!this.validarSemver(version)) {
      return Result.fail(new VersionInvalidaError(version));
    }
    
    const mlModel = new MLModel({
      id: uuidv4(),
      nombre,
      version,
      tipo,
      estado: EstadoMLModelEnum.Entrenando,
      accuracy: 0,
      precision: 0,
      recall: 0,
      f1Score: 0,
      fairnessScore: 0,
      fechaEntrenamiento: new Date(),
      fechaActivacion: null,
      fechaDesactivacion: null,
      hashIntegridad: '',
      ethicsBoardApproved: false,
      datasetEntrenamientoId: uuidv4(),
      tenantId: uuidv4(),
      metadata: {},
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(mlModel);
  }
  
  public activar(): Result<void, Error> {
    // INV-ML-001: Accuracy mínimo
    if (!this.esAccuracyValido()) {
      return Result.fail(new AccuracyInsuficienteError(this.accuracy));
    }
    
    // INV-ML-002: Fairness mínimo
    if (!this.esFairnessValido()) {
      return Result.fail(new FairnessInsuficienteError(this.fairnessScore));
    }
    
    // INV-ML-003: Ethics Board approval
    if (!this.ethicsBoardApproved) {
      return Result.fail(new EthicsBoardNoAproboError());
    }
    
    this.estado = EstadoMLModelEnum.Activo;
    this.fechaActivacion = new Date();
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public desactivar(razon: string): Result<void, Error> {
    this.estado = EstadoMLModelEnum.Desactivado;
    this.fechaDesactivacion = new Date();
    this.updatedAt = new Date();
    
    this.addEvent(new MLModelDesactivado({
      mlModelId: this.id,
      razon,
      accuracyAnterior: this.accuracy,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public actualizarMetricas(metricas: MLMetricValue): Result<void, Error> {
    // INV-ML-010: Métricas actualizadas
    if (!metricas.validar()) {
      return Result.fail(new MetricasInvalidasError());
    }
    
    this.accuracy = metricas.accuracy;
    this.precision = metricas.precision;
    this.recall = metricas.recall;
    this.f1Score = metricas.f1Score;
    this.fairnessScore = metricas.fairnessScore;
    this.updatedAt = new Date();
    
    // INV-UC05-010: ML accuracy > 0.95
    // Si accuracy cae por debajo de 0.80, desactivar automáticamente
    if (this.accuracy < 0.80 && this.estado === EstadoMLModelEnum.Activo) {
      return this.desactivar(`Accuracy cayó a ${this.accuracy} (< 0.80)`);
    }
    
    return Result.ok(undefined);
  }
  
  public solicitarAprobacionEthics(): Result<void, Error> {
    this.estado = EstadoMLModelEnum.PendienteAprobacionEthics;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esActivo(): boolean {
    return this.estado === EstadoMLModelEnum.Activo;
  }
  
  public esAccuracyValido(): boolean {
    return this.accuracy > 0.95;
  }
  
  public esFairnessValido(): boolean {
    return this.fairnessScore > 0.90;
  }
  
  private static validarSemver(version: string): boolean {
    const semverRegex = /^\d+\.\d+\.\d+$/;
    return semverRegex.test(version);
  }
  
  private validateInvariants(): void {
    // INV-ML-001: Accuracy mínimo
    if (this.estado === EstadoMLModelEnum.Activo && this.accuracy <= 0.95) {
      throw new InvarianteVioladoError(`ML Model activo debe tener accuracy > 0.95, recibido: ${this.accuracy}`);
    }
    
    // INV-ML-002: Fairness mínimo
    if (this.estado === EstadoMLModelEnum.Activo && this.fairnessScore <= 0.90) {
      throw new InvarianteVioladoError(`ML Model activo debe tener fairness > 0.90, recibido: ${this.fairnessScore}`);
    }
    
    // INV-ML-003: Ethics Board approval
    if (this.estado === EstadoMLModelEnum.Activo && !this.ethicsBoardApproved) {
      throw new InvarianteVioladoError(`ML Model activo debe tener aprobación del Ethics Board`);
    }
    
    // INV-ML-005: Versionado semver
    if (!MLModel.validarSemver(this.version)) {
      throw new InvarianteVioladoError(`Versión debe cumplir semver, recibido: ${this.version}`);
    }
    
    // INV-ML-007: Fechas consistentes
    if (this.fechaEntrenamiento > new Date()) {
      throw new InvarianteVioladoError(`fechaEntrenamiento no puede ser futura`);
    }
    if (this.fechaActivacion && this.fechaEntrenamiento > this.fechaActivacion) {
      throw new InvarianteVioladoError(`fechaEntrenamiento debe ser <= fechaActivacion`);
    }
    if (this.fechaDesactivacion && (!this.fechaActivacion || this.fechaActivacion > this.fechaDesactivacion)) {
      throw new InvarianteVioladoError(`fechaActivacion debe ser <= fechaDesactivacion`);
    }
  }
}
```

### 6.4. Value Objects Clave

#### **ScoreSimilitud**

```typescript
// domain/value-objects/score-similitud.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { TipoSimilitudEnum } from './tipo-similitud.enum';

export class ScoreSimilitud extends ValueObject<ScoreSimilitudProps> {
  private constructor(props: ScoreSimilitudProps) {
    super(props);
  }
  
  public static crear(valor: number, tipo: TipoSimilitudEnum): Result<ScoreSimilitud, Error> {
    // INV: Score entre 0.0 y 1.0
    if (valor < 0.0 || valor > 1.0) {
      return Result.fail(new ScoreFueraDeRangoError(valor));
    }
    
    return Result.ok(new ScoreSimilitud({ valor, tipoSimilitud: tipo }));
  }
  
  public validar(): boolean {
    return this.props.valor >= 0.0 && this.props.valor <= 1.0;
  }
  
  public esDuplicadoExacto(): boolean {
    return this.props.valor > 0.95;
  }
  
  public esDuplicadoProbable(): boolean {
    return this.props.valor >= 0.80 && this.props.valor <= 0.95;
  }
  
  public esNoDuplicado(): boolean {
    return this.props.valor < 0.80;
  }
  
  public equals(other: ScoreSimilitud): boolean {
    return this.props.valor === other.props.valor && 
           this.props.tipoSimilitud === other.props.tipoSimilitud;
  }
}
```

#### **DecisionML**

```typescript
// domain/value-objects/decision-ml.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { TipoDeteccionEnum } from './tipo-deteccion.enum';
import { ScoreConfianza } from './score-confianza.vo';

export class DecisionML extends ValueObject<DecisionMLProps> {
  private constructor(props: DecisionMLProps) {
    super(props);
  }
  
  public static crear(
    tipo: TipoDeteccionEnum,
    score: ScoreConfianza,
    featuresUsadas: string[],
    modeloVersion: string,
    explicabilidad: string
  ): Result<DecisionML, Error> {
    // INV: Explicabilidad obligatoria
    if (!explicabilidad || explicabilidad.length === 0) {
      return Result.fail(new ExplicabilidadObligatoriaError());
    }
    
    // INV: Features usadas no vacío
    if (!featuresUsadas || featuresUsadas.length === 0) {
      return Result.fail(new FeaturesUsadasVaciasError());
    }
    
    return Result.ok(new DecisionML({
      tipoDeteccion: tipo,
      scoreConfianza: score,
      featuresUsadas,
      modeloVersion,
      fechaDecision: new Date(),
      explicabilidad,
    }));
  }
  
  public validar(): boolean {
    return this.esExplicable() && 
           this.props.featuresUsadas.length > 0 &&
           this.props.scoreConfianza.validar();
  }
  
  public esExplicable(): boolean {
    return this.props.explicabilidad && this.props.explicabilidad.length > 0;
  }
  
  public equals(other: DecisionML): boolean {
    return this.props.tipoDeteccion === other.props.tipoDeteccion &&
           this.props.modeloVersion === other.props.modeloVersion &&
           this.props.explicabilidad === other.props.explicabilidad;
  }
}
```

#### **DecisionHumana**

```typescript
// domain/value-objects/decision-humana.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { TipoResolucionEnum } from './tipo-resolucion.enum';

export class DecisionHumana extends ValueObject<DecisionHumanaProps> {
  private constructor(props: DecisionHumanaProps) {
    super(props);
  }
  
  public static crear(
    tipo: TipoResolucionEnum,
    revisorDID: DID,
    justificacion: string,
    kycValidado: boolean
  ): Result<DecisionHumana, Error> {
    // INV-UC05-004: Justificación obligatoria (mín 50 chars)
    if (!justificacion || justificacion.length < 50) {
      return Result.fail(new JustificacionInsuficienteError(justificacion?.length || 0));
    }
    
    // INV-UC05-003: Revisión con KYC
    if (!kycValidado) {
      return Result.fail(new KYCNoValidadoError(revisorDID));
    }
    
    return Result.ok(new DecisionHumana({
      tipoResolucion: tipo,
      revisorDID,
      justificacion,
      fechaDecision: new Date(),
      kycValidado,
    }));
  }
  
  public validar(): boolean {
    return this.tieneJustificacionSuficiente() && this.props.kycValidado;
  }
  
  public tieneJustificacionSuficiente(): boolean {
    return this.props.justificacion && this.props.justificacion.length >= 50;
  }
  
  public equals(other: DecisionHumana): boolean {
    return this.props.tipoResolucion === other.props.tipoResolucion &&
           this.props.revisorDID === other.props.revisorDID &&
           this.props.justificacion === other.props.justificacion;
  }
}
```

#### **Threshold**

```typescript
// domain/value-objects/threshold.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { TipoIdentificadorEnum } from './tipo-identificador.enum';
import { ScoreSimilitud } from './score-similitud.vo';
import { TipoDeteccionEnum } from './tipo-deteccion.enum';

export class Threshold extends ValueObject<ThresholdProps> {
  private constructor(props: ThresholdProps) {
    super(props);
  }
  
  public static crear(
    tipo: TipoIdentificadorEnum,
    limiteExacto: number,
    limiteProbable: number,
    actualizadoPor: DID
  ): Result<Threshold, Error> {
    // INV: limiteExacto > limiteProbable
    if (limiteExacto <= limiteProbable) {
      return Result.fail(new LimiteExactoMenorQueProbableError(limiteExacto, limiteProbable));
    }
    
    // INV: limiteProbable > 0.0
    if (limiteProbable <= 0.0) {
      return Result.fail(new LimiteProbableInvalidoError(limiteProbable));
    }
    
    return Result.ok(new Threshold({
      tipoIdentificador: tipo,
      limiteExacto,
      limiteProbable,
      fechaActualizacion: new Date(),
      actualizadoPor,
    }));
  }
  
  public validar(): boolean {
    return this.props.limiteExacto > this.props.limiteProbable &&
           this.props.limiteProbable > 0.0;
  }
  
  public clasificar(score: ScoreSimilitud): TipoDeteccionEnum {
    if (score.valor > this.props.limiteExacto) {
      return TipoDeteccionEnum.Exacto;
    } else if (score.valor >= this.props.limiteProbable) {
      return TipoDeteccionEnum.Probable;
    } else {
      return TipoDeteccionEnum.NoDuplicado;
    }
  }
  
  public equals(other: Threshold): boolean {
    return this.props.tipoIdentificador === other.props.tipoIdentificador &&
           this.props.limiteExacto === other.props.limiteExacto &&
           this.props.limiteProbable === other.props.limiteProbable;
  }
}
```

#### **AuditEntry**

```typescript
// domain/value-objects/audit-entry.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { FirmaHibrida } from './firma-hibrida.vo';

export class AuditEntry extends ValueObject<AuditEntryProps> {
  private constructor(props: AuditEntryProps) {
    super(props);
  }
  
  public static crear(
    actorDID: DID,
    accion: string,
    recurso: string,
    firmaPQC: FirmaHibrida
  ): Result<AuditEntry, Error> {
    // INV: Actor identificado
    if (!actorDID) {
      return Result.fail(new ActorNoIdentificadoError());
    }
    
    // INV: Acción no vacía
    if (!accion || accion.length === 0) {
      return Result.fail(new AccionVaciaError());
    }
    
    // INV: Recurso no vacío
    if (!recurso || recurso.length === 0) {
      return Result.fail(new RecursoVacioError());
    }
    
    // INV: Firma PQC válida
    if (!firmaPQC.validar()) {
      return Result.fail(new FirmaPQCInvalidaError());
    }
    
    return Result.ok(new AuditEntry({
      actorDID,
      accion,
      recurso,
      fecha: new Date(),
      firmaPQC,
    }));
  }
  
  public validar(): boolean {
    return !!this.props.actorDID &&
           !!this.props.accion &&
           !!this.props.recurso &&
           this.props.firmaPQC.validar();
  }
  
  public esInmutable(): boolean {
    // INV-UC05-002: Detección inmutable
    // Una vez creada, no puede modificarse
    return true;
  }
  
  public equals(other: AuditEntry): boolean {
    return this.props.actorDID === other.props.actorDID &&
           this.props.accion === other.props.accion &&
           this.props.recurso === other.props.recurso &&
           this.props.fecha.getTime() === other.props.fecha.getTime();
  }
}
```

### 6.5. Domain Events

```typescript
// domain/events/duplicado-detectado.event.ts
import { DomainEvent } from '../base/domain-event';

export class DuplicadoDetectado extends DomainEvent {
  constructor(
    public readonly deteccionId: UUID,
    public readonly equinoOrigenId: UUID,
    public readonly equinoComparadoId: UUID,
    public readonly tipoDeteccion: TipoDeteccionEnum,
    public readonly scoreSimilitud: ScoreSimilitud,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.duplicado.detectado',
      source: `/uma/duplicados/detecciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        deteccionId: this.deteccionId,
        equinoOrigenId: this.equinoOrigenId,
        equinoComparadoId: this.equinoComparadoId,
        tipoDeteccion: this.tipoDeteccion,
        scoreSimilitud: this.scoreSimilitud.valor,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/duplicado-probable-detectado.event.ts
export class DuplicadoProbableDetectado extends DomainEvent {
  constructor(
    public readonly deteccionId: UUID,
    public readonly equinoOrigenId: UUID,
    public readonly equinoComparadoId: UUID,
    public readonly scoreSimilitud: ScoreSimilitud,
    public readonly revisorAsignadoDID: DID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.duplicado.probable.detectado',
      source: `/uma/duplicados/detecciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        deteccionId: this.deteccionId,
        equinoOrigenId: this.equinoOrigenId,
        equinoComparadoId: this.equinoComparadoId,
        scoreSimilitud: this.scoreSimilitud.valor,
        revisorAsignadoDID: this.revisorAsignadoDID,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/identidades-fusionadas.event.ts
export class IdentidadesFusionadas extends DomainEvent {
  constructor(
    public readonly mergeId: UUID,
    public readonly equinoPrimarioId: UUID,
    public readonly equinoSecundarioId: UUID,
    public readonly tipoMerge: TipoMergeEnum,
    public readonly camposFusionados: string[],
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.identidades.fusionadas',
      source: `/uma/duplicados/merges`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        mergeId: this.mergeId,
        equinoPrimarioId: this.equinoPrimarioId,
        equinoSecundarioId: this.equinoSecundarioId,
        tipoMerge: this.tipoMerge,
        camposFusionados: this.camposFusionados,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/desambiguacion-completada.event.ts
export class DesambiguacionCompletada extends DomainEvent {
  constructor(
    public readonly desambiguacionId: UUID,
    public readonly equinoOrigenId: UUID,
    public readonly equinoComparadoId: UUID,
    public readonly revisorDID: DID,
    public readonly feedbackEnviado: boolean,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.desambiguacion.completada',
      source: `/uma/duplicados/desambiguaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        desambiguacionId: this.desambiguacionId,
        equinoOrigenId: this.equinoOrigenId,
        equinoComparadoId: this.equinoComparadoId,
        revisorDID: this.revisorDID,
        feedbackEnviado: this.feedbackEnviado,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/ml-model-desactivado.event.ts
export class MLModelDesactivado extends DomainEvent {
  constructor(
    public readonly mlModelId: UUID,
    public readonly razon: string,
    public readonly accuracyAnterior: number,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.ml.model.desactivado',
      source: `/uma/ml/models`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        mlModelId: this.mlModelId,
        razon: this.razon,
        accuracyAnterior: this.accuracyAnterior,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/threshold-ajustado.event.ts
export class ThresholdAjustado extends DomainEvent {
  constructor(
    public readonly thresholdId: UUID,
    public readonly tipoIdentificador: TipoIdentificadorEnum,
    public readonly limiteExactoAnterior: number,
    public readonly limiteExactoNuevo: number,
    public readonly limiteProbableAnterior: number,
    public readonly limiteProbableNuevo: number,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.threshold.ajustado',
      source: `/uma/duplicados/thresholds`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        thresholdId: this.thresholdId,
        tipoIdentificador: this.tipoIdentificador,
        limiteExactoAnterior: this.limiteExactoAnterior,
        limiteExactoNuevo: this.limiteExactoNuevo,
        limiteProbableAnterior: this.limiteProbableAnterior,
        limiteProbableNuevo: this.limiteProbableNuevo,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.6. Repository Ports

```typescript
// domain/ports/deteccion-duplicado-repository.port.ts
export interface DeteccionDuplicadoRepository {
  save(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<DeteccionDuplicado, Error>>;
  findByEquinoId(equinoId: UUID): Promise<Result<DeteccionDuplicado[], Error>>;
  findPendingReview(): Promise<Result<DeteccionDuplicado[], Error>>;
  findByScoreRange(minScore: number, maxScore: number): Promise<Result<DeteccionDuplicado[], Error>>;
}

// domain/ports/ml-model-repository.port.ts
export interface MLModelRepository {
  save(model: MLModel): Promise<Result<void, Error>>;
  findActivo(): Promise<Result<MLModel, Error>>;
  findById(id: UUID): Promise<Result<MLModel, Error>>;
  findByVersion(version: string): Promise<Result<MLModel, Error>>;
  findAll(): Promise<Result<MLModel[], Error>>;
}

// domain/ports/cola-revision-repository.port.ts
export interface ColaRevisionRepository {
  save(cola: ColaRevisionDuplicados): Promise<Result<void, Error>>;
  findVencidas(): Promise<Result<ColaRevisionDuplicados[], Error>>;
  findByRevisor(revisorDID: DID): Promise<Result<ColaRevisionDuplicados[], Error>>;
  findByEstado(estado: EstadoRevisionEnum): Promise<Result<ColaRevisionDuplicados[], Error>>;
}

// domain/ports/ml-inference-service.port.ts
export interface IMLInferenceService {
  calculateSimilarity(features1: Features, features2: Features, mlModelId: UUID): Promise<Result<ScoreSimilitud, Error>>;
  checkCircuitBreaker(): Promise<Result<boolean, Error>>;
  fallbackToHeuristics(features1: Features, features2: Features): Promise<Result<ScoreSimilitud, Error>>;
}

// domain/ports/ethics-audit-service.port.ts
export interface IEthicsAuditService {
  auditMLModel(mlModelId: UUID): Promise<Result<AuditReport, Error>>;
  requestApproval(mlModelId: UUID): Promise<Result<void, Error>>;
  verifyFairness(mlModelId: UUID): Promise<Result<FairnessReport, Error>>;
  verifyTransparency(mlModelId: UUID): Promise<Result<TransparencyReport, Error>>;
  verifyAccountability(mlModelId: UUID): Promise<Result<AccountabilityReport, Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. DuplicateDetectionCoordinator (Orchestrator)

```typescript
// application/services/duplicate-detection-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { Equino } from '../../domain/entities/equino.entity';
import { DeteccionDuplicado } from '../../domain/entities/deteccion-duplicado.entity';
import { DetectarDuplicadosCommand } from '../dtos/detectar-duplicados.command';
import { ResolverDuplicadoCommand } from '../dtos/resolver-duplicado.command';
import { MergeConfig } from '../dtos/merge-config.dto';
import { DeteccionResponse } from '../dtos/deteccion-response.dto';
import { DecisionHumana } from '../../domain/value-objects/decision-humana.vo';
import { FeedbackRevisor } from '../../domain/value-objects/feedback-revisor.vo';

export class DuplicateDetectionCoordinator {
  constructor(
    private readonly equinoRepo: EquinoRepository,
    private readonly deteccionRepo: DeteccionDuplicadoRepository,
    private readonly mlModelRepo: MLModelRepository,
    private readonly colaRepo: ColaRevisionRepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly ownerVal: OwnerValidator,
    private readonly equinoVal: EquinoValidator,
    private readonly featureExt: FeatureExtractor,
    private readonly mlInference: MLInferenceService,
    private readonly simCalc: SimilarityCalculator,
    private readonly mlDecision: MLDecisionMaker,
    private readonly threshMgr: ThresholdManager,
    private readonly cbml: CircuitBreakerML,
    private readonly revQueueMgr: RevisionQueueManager,
    private readonly revCoord: RevisionCoordinator,
    private readonly mergeCoord: MergeCoordinator,
    private readonly desambCoord: DesambiguacionCoordinator,
    private readonly feedProc: FeedbackProcessor,
    private readonly auditMgr: AuditTrailManager,
    private readonly persistMgr: PersistenceManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly stakeholderNotif: StakeholderNotifier,
    private readonly uow: UnitOfWork
  ) {}
  
  public async detectarDuplicados(
    equinoId: UUID,
    command: DetectarDuplicadosCommand,
    actor: ActorContext
  ): Promise<Result<DeteccionResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:duplicado:detect'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Validar propietario
      const ownerResult = await this.ownerVal.validateOwner(
        authResult.value.sub,
        equinoId
      );
      if (ownerResult.isFailure) return Result.fail(ownerResult.error);
      
      // 4. Cargar equino
      const equinoResult = await this.equinoVal.validateEquino(equinoId);
      if (equinoResult.isFailure) return Result.fail(equinoResult.error);
      const equino = equinoResult.value;
      
      // 5. Verificar circuit breaker
      const cbResult = await this.cbml.checkCircuitBreaker();
      if (cbResult.isFailure) {
        // Fallback a reglas heurísticas
        return this.detectarConFallback(equino, command, actor);
      }
      
      // 6. Extraer features
      const featuresResult = await this.featureExt.extractFeatures(command.nuevoIdentificador);
      if (featuresResult.isFailure) return Result.fail(featuresResult.error);
      const features = featuresResult.value;
      
      // 7. Calcular similitud con ML
      const mlModelResult = await this.mlModelRepo.findActivo();
      if (mlModelResult.isFailure) return Result.fail(mlModelResult.error);
      const mlModel = mlModelResult.value;
      
      const similarityResult = await this.mlInference.calculateSimilarity(
        features,
        features, // Se compara con features existentes
        mlModel.id
      );
      if (similarityResult.isFailure) {
        // Fallback a reglas heurísticas
        return this.detectarConFallback(equino, command, actor);
      }
      const score = similarityResult.value;
      
      // 8. Calcular score consolidado
      const scoreResult = this.simCalc.calculateScore(features, features);
      if (scoreResult.isFailure) return Result.fail(scoreResult.error);
      
      // 9. Calcular confianza
      const confianzaResult = this.confCalc.calculateConfidence(score);
      if (confianzaResult.isFailure) return Result.fail(confianzaResult.error);
      
      // 10. Cargar thresholds
      const thresholdResult = await this.threshMgr.loadThresholds(command.nuevoIdentificador.tipo);
      if (thresholdResult.isFailure) return Result.fail(thresholdResult.error);
      const threshold = thresholdResult.value;
      
      // 11. Tomar decisión ML
      const decisionResult = this.mlDecision.makeDecision(score, threshold);
      if (decisionResult.isFailure) return Result.fail(decisionResult.error);
      const decision = decisionResult.value;
      
      // 12. Crear detección
      const deteccionResult = DeteccionDuplicado.crear(
        equino.id,
        equino.id, // Se actualiza con el equino comparado
        score,
        decision,
        equino.tenantId
      );
      if (deteccionResult.isFailure) return Result.fail(deteccionResult.error);
      const deteccion = deteccionResult.value;
      
      // 13. Clasificar según score
      if (deteccion.esDuplicadoExacto()) {
        // Bloquear vinculación
        return this.bloquearVinculacion(equino, deteccion, actor, tx);
      } else if (deteccion.esDuplicadoProbable()) {
        // Flaggear para revisión manual
        return this.flaggearParaRevision(equino, deteccion, actor, tx);
      } else {
        // No es duplicado, continuar con flujo normal
        return this.continuarFlujoNormal(equino, deteccion, actor, tx);
      }
    });
  }
  
  public async resolverDuplicado(
    deteccionId: UUID,
    command: ResolverDuplicadoCommand,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:duplicado:resolve'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar detección
      const deteccionResult = await this.deteccionRepo.findById(deteccionId);
      if (deteccionResult.isFailure) return Result.fail(deteccionResult.error);
      const deteccion = deteccionResult.value;
      
      // 3. Crear decisión humana
      const decisionResult = DecisionHumana.crear(
        command.decision.tipoResolucion,
        actor.did,
        command.justificacion,
        true // KYC validado
      );
      if (decisionResult.isFailure) return Result.fail(decisionResult.error);
      
      // 4. Resolver detección
      const resolverResult = deteccion.resolver(decisionResult.value);
      if (resolverResult.isFailure) return Result.fail(resolverResult.error);
      
      // 5. Ejecutar según tipo de resolución
      if (decisionResult.value.tipoResolucion === TipoResolucionEnum.Merge) {
        // Ejecutar merge
        const mergeResult = await this.mergeCoord.executeMerge(
          deteccion.equinoOrigenId,
          deteccion.equinoComparadoId,
          deteccion.id,
          command.mergeConfig!,
          actor
        );
        if (mergeResult.isFailure) return Result.fail(mergeResult.error);
      } else if (decisionResult.value.tipoResolucion === TipoResolucionEnum.Desambiguacion) {
        // Ejecutar desambiguación
        const desambResult = await this.desambCoord.executeDesambiguacion(
          deteccion,
          command.justificacion,
          actor
        );
        if (desambResult.isFailure) return Result.fail(desambResult.error);
      }
      
      // 6. Persistir cambios
      await this.persistMgr.persistData(deteccion, tx);
      
      // 7. Emitir eventos
      const eventos = deteccion.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 8. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 9. Notificar stakeholders
      await this.stakeholderNotif.notifyStakeholders(deteccion);
      
      // 10. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'ResolverDuplicado',
        deteccion.id
      );
      
      return Result.ok(undefined);
    });
  }
  
  private async detectarConFallback(
    equino: Equino,
    command: DetectarDuplicadosCommand,
    actor: ActorContext
  ): Promise<Result<DeteccionResponse, Error>> {
    // Fallback a reglas heurísticas cuando ML no está disponible
    const featuresResult = await this.featureExt.extractFeatures(command.nuevoIdentificador);
    if (featuresResult.isFailure) return Result.fail(featuresResult.error);
    
    const scoreResult = await this.mlInference.fallbackToHeuristics(
      featuresResult.value,
      featuresResult.value
    );
    if (scoreResult.isFailure) return Result.fail(scoreResult.error);
    
    // Loggear uso de fallback
    await this.auditMgr.logAuditEntry(
      actor.did,
      'FallbackHeuristico',
      equino.id
    );
    
    // Notificar a ML Engineer
    await this.stakeholderNotif.notifyMLEngineer('MLModelNoDisponible');
    
    return Result.ok({
      id: uuidv4(),
      tipoDeteccion: TipoDeteccionEnum.Probable,
      scoreSimilitud: scoreResult.value.valor,
      equinoOrigenId: equino.id,
      equinoComparadoId: equino.id,
      decisionML: {
        tipoDeteccion: TipoDeteccionEnum.Probable,
        scoreConfianza: 0.5,
        featuresUsadas: [],
        modeloVersion: 'fallback-heuristico',
        fechaDecision: new Date(),
        explicabilidad: 'Fallback a reglas heurísticas',
      },
      estado: EstadoRevisionEnum.Pendiente,
      warning: 'Detección con fallback heurístico',
    });
  }
  
  private async bloquearVinculacion(
    equino: Equino,
    deteccion: DeteccionDuplicado,
    actor: ActorContext,
    tx: Transaction
  ): Promise<Result<DeteccionResponse, Error>> {
    // Persistir detección
    await this.persistMgr.persistData(deteccion, tx);
    
    // Emitir evento
    equino.addEvent(new DuplicadoDetectado({
      deteccionId: deteccion.id,
      equinoOrigenId: deteccion.equinoOrigenId,
      equinoComparadoId: deteccion.equinoComparadoId,
      tipoDeteccion: deteccion.tipoDeteccion,
      scoreSimilitud: deteccion.scoreSimilitud,
      timestamp: new Date(),
    }));
    
    await this.eventPub.publishEvents(equino.getEvents());
    await this.sealMgr.sealEvents(equino.getEvents());
    
    // Notificar stakeholders
    await this.stakeholderNotif.notifyStakeholders(deteccion);
    
    // Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      actor.did,
      'DuplicadoExactoDetectado',
      deteccion.id
    );
    
    return Result.fail(new DuplicadoExactoError(deteccion.equinoComparadoId));
  }
  
  private async flaggearParaRevision(
    equino: Equino,
    deteccion: DeteccionDuplicado,
    actor: ActorContext,
    tx: Transaction
  ): Promise<Result<DeteccionResponse, Error>> {
    // Persistir detección
    await this.persistMgr.persistData(deteccion, tx);
    
    // Asignar revisor
    const asignarResult = await this.revQueueMgr.assignReviewer(deteccion);
    if (asignarResult.isFailure) return Result.fail(asignarResult.error);
    
    // Emitir evento
    equino.addEvent(new DuplicadoProbableDetectado({
      deteccionId: deteccion.id,
      equinoOrigenId: deteccion.equinoOrigenId,
      equinoComparadoId: deteccion.equinoComparadoId,
      scoreSimilitud: deteccion.scoreSimilitud,
      revisorAsignadoDID: asignarResult.value.revisorDID,
      timestamp: new Date(),
    }));
    
    await this.eventPub.publishEvents(equino.getEvents());
    await this.sealMgr.sealEvents(equino.getEvents());
    
    // Notificar stakeholders
    await this.stakeholderNotif.notifyStakeholders(deteccion);
    
    // Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      actor.did,
      'DuplicadoProbableDetectado',
      deteccion.id
    );
    
    return Result.ok({
      id: deteccion.id,
      tipoDeteccion: deteccion.tipoDeteccion,
      scoreSimilitud: deteccion.scoreSimilitud.valor,
      equinoOrigenId: deteccion.equinoOrigenId,
      equinoComparadoId: deteccion.equinoComparadoId,
      decisionML: deteccion.decisionML,
      estado: deteccion.estado,
      warning: 'Duplicado probable detectado, requiere revisión manual',
    });
  }
  
  private async continuarFlujoNormal(
    equino: Equino,
    deteccion: DeteccionDuplicado,
    actor: ActorContext,
    tx: Transaction
  ): Promise<Result<DeteccionResponse, Error>> {
    // No es duplicado, continuar con flujo normal
    await this.persistMgr.persistData(deteccion, tx);
    
    await this.auditMgr.logAuditEntry(
      actor.did,
      'NoEsDuplicado',
      deteccion.id
    );
    
    return Result.ok({
      id: deteccion.id,
      tipoDeteccion: deteccion.tipoDeteccion,
      scoreSimilitud: deteccion.scoreSimilitud.valor,
      equinoOrigenId: deteccion.equinoOrigenId,
      equinoComparadoId: deteccion.equinoComparadoId,
      decisionML: deteccion.decisionML,
      estado: deteccion.estado,
    });
  }
}
```

### 7.2. MLInferenceService (con Circuit Breaker)

```typescript
// application/services/ml-inference.service.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';
import { IMLInferenceService } from '../../domain/ports/ml-inference-service.port';

export class MLInferenceService implements IMLInferenceService {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly mlModelClient: MLModelServiceClient,
    private readonly gpuClient: GPUClient,
    private readonly heuristicSvc: HeuristicRulesService,
    private readonly redisClient: RedisClient
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }
  
  public async calculateSimilarity(
    features1: Features,
    features2: Features,
    mlModelId: UUID
  ): Promise<Result<ScoreSimilitud, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:MLModel`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackToHeuristics(features1, features2);
    }
    
    try {
      // 2. Intentar inference con ML Model
      const response = await this.circuitBreaker.execute(() =>
        this.mlModelClient.inference(features1, features2, mlModelId, {
          timeout: 300,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Request-Id': uuidv4(),
            'Content-Type': 'application/json',
          },
        })
      );
      
      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero inference falló
        await this.redisClient.set(`circuit_breaker:MLModel`, 'CLOSED', 'EX', 60);
        return Result.fail(new MLInferenceError(response.status));
      }
      
      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:MLModel`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 3. Fallback graceful
      return this.fallbackToHeuristics(features1, features2);
    }
  }
  
  public async checkCircuitBreaker(): Promise<Result<boolean, Error>> {
    const cbState = await this.redisClient.get(`circuit_breaker:MLModel`);
    return Result.ok(cbState !== 'OPEN');
  }
  
  public async fallbackToHeuristics(
    features1: Features,
    features2: Features
  ): Promise<Result<ScoreSimilitud, Error>> {
    // Loggear el fallback para auditoría
    await this.auditLogger.log({
      type: 'MLModelFallback',
      features1: features1.hash(),
      features2: features2.hash(),
      timestamp: new Date(),
    });
    
    return this.heuristicSvc.fallbackToHeuristics(features1, features2);
  }
}
```

### 7.3. MergeCoordinator (Transacción Atómica)

```typescript
// application/services/merge-coordinator.service.ts
export class MergeCoordinator {
  constructor(
    private readonly mergeRepo: MergeIdentidadesRepository,
    private readonly persistMgr: PersistenceManager,
    private readonly uow: UnitOfWork
  ) {}
  
  public async executeMerge(
    equinoPrimario: Equino,
    equinoSecundario: Equino,
    deteccionId: UUID,
    config: MergeConfig,
    actor: ActorContext
  ): Promise<Result<MergeIdentidades, Error>> {
    // 1. Validar que merge es posible
    const validResult = this.validateMergePossible(equinoPrimario, equinoSecundario);
    if (validResult.isFailure) return Result.fail(validResult.error);
    
    // 2. Crear merge
    const mergeResult = MergeIdentidades.crear(
      equinoPrimario,
      equinoSecundario,
      deteccionId,
      config
    );
    if (mergeResult.isFailure) return Result.fail(mergeResult.error);
    const merge = mergeResult.value;
    
    // 3. Ejecutar merge atómico en transacción ACID
    return this.uow.execute(async (tx) => {
      try {
        // 3.1. Ejecutar merge
        const executeResult = await merge.ejecutar();
        if (executeResult.isFailure) {
          await merge.rollback();
          return Result.fail(executeResult.error);
        }
        
        // 3.2. Preservar historial
        await this.preserveHistory(equinoPrimario, equinoSecundario, tx);
        
        // 3.3. Mantener DID definitivo
        await this.maintainDIDDefinitivo(equinoPrimario, tx);
        
        // 3.4. Actualizar referencias
        await this.updateReferences(equinoPrimario, equinoSecundario, tx);
        
        // 3.5. Persistir merge
        await this.mergeRepo.save(merge, tx);
        
        // 3.6. Soft delete del equino secundario
        equinoSecundario.softDelete();
        await this.persistMgr.persistData(equinoSecundario, tx);
        
        return Result.ok(merge);
      } catch (error) {
        // Rollback automático en caso de error
        await merge.rollback();
        return Result.fail(error);
      }
    });
  }
  
  public validateMergePossible(
    equinoPrimario: Equino,
    equinoSecundario: Equino
  ): Result<void, Error> {
    // Validar consistencia entre equinos
    const consistencyResult = this.validateConsistency(equinoPrimario, equinoSecundario);
    if (consistencyResult.isFailure) return Result.fail(consistencyResult.error);
    
    return Result.ok(undefined);
  }
  
  private async preserveHistory(
    equinoPrimario: Equino,
    equinoSecundario: Equino,
    tx: Transaction
  ): Promise<void> {
    // Copiar historial del equino secundario al primario
    const historialSecundario = await this.historialRepo.findByEquinoId(equinoSecundario.id);
    if (historialSecundario.isFailure) throw historialSecundario.error;
    
    for (const entrada of historialSecundario.value) {
      entrada.equinoId = equinoPrimario.id;
      await this.historialRepo.save(entrada, tx);
    }
  }
  
  private async maintainDIDDefinitivo(
    equinoPrimario: Equino,
    tx: Transaction
  ): Promise<void> {
    // El DID definitivo del equino primario se mantiene
    // No se hace nada aquí, solo se valida
    if (!equinoPrimario.didDefinitivo) {
      throw new DIDDefinitivoNoEncontradoError(equinoPrimario.id);
    }
  }
  
  private async updateReferences(
    equinoPrimario: Equino,
    equinoSecundario: Equino,
    tx: Transaction
  ): Promise<void> {
    // Actualizar todas las referencias al equino secundario para que apunten al primario
    await this.identificadorRepo.updateEquinoId(equinoSecundario.id, equinoPrimario.id, tx);
    await this.genealogiaRepo.updateEquinoId(equinoSecundario.id, equinoPrimario.id, tx);
    await this.documentoRepo.updateEquinoId(equinoSecundario.id, equinoPrimario.id, tx);
    // ... otras referencias
  }
  
  private validateConsistency(
    equinoPrimario: Equino,
    equinoSecundario: Equino
  ): Result<void, Error> {
    // Validar que no haya inconsistencias críticas
    // Ej: diferentes fechas de nacimiento, diferentes propietarios, etc.
    
    if (equinoPrimario.fechaNacimiento && equinoSecundario.fechaNacimiento) {
      const diff = Math.abs(
        equinoPrimario.fechaNacimiento.getTime() - 
        equinoSecundario.fechaNacimiento.getTime()
      );
      if (diff > 30 * 24 * 60 * 60 * 1000) { // Más de 30 días de diferencia
        return Result.fail(new InconsistenciaFechasError());
      }
    }
    
    return Result.ok(undefined);
  }
}
```

### 7.4. EthicsAuditor (Supervisión Ética)

```typescript
// application/services/ethics-auditor.service.ts
export class EthicsAuditor {
  constructor(
    private readonly ethicsClient: EthicsBoardClient,
    private readonly mlModelRepo: MLModelRepository,
    private readonly mlMetricRepo: MLMetricRepository,
    private readonly auditMgr: AuditTrailManager
  ) {}
  
  public async auditMLModel(
    mlModelId: UUID,
    actor: ActorContext
  ): Promise<Result<AuditReport, Error>> {
    // 1. Cargar ML Model
    const mlModelResult = await this.mlModelRepo.findById(mlModelId);
    if (mlModelResult.isFailure) return Result.fail(mlModelResult.error);
    const mlModel = mlModelResult.value;
    
    // 2. Verificar fairness
    const fairnessResult = await this.verifyFairness(mlModelId);
    if (fairnessResult.isFailure) return Result.fail(fairnessResult.error);
    
    // 3. Verificar transparencia
    const transparencyResult = await this.verifyTransparency(mlModelId);
    if (transparencyResult.isFailure) return Result.fail(transparencyResult.error);
    
    // 4. Verificar accountability
    const accountabilityResult = await this.verifyAccountability(mlModelId);
    if (accountabilityResult.isFailure) return Result.fail(accountabilityResult.error);
    
    // 5. Generar reporte de auditoría
    const report = {
      mlModelId,
      fairness: fairnessResult.value,
      transparency: transparencyResult.value,
      accountability: accountabilityResult.value,
      timestamp: new Date(),
      auditorDID: actor.did,
    };
    
    // 6. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      actor.did,
      'AuditoriaEtica',
      mlModelId
    );
    
    // 7. Enviar a Ethics Board API
    const approvalResult = await this.ethicsClient.submitAuditReport(report);
    if (approvalResult.isFailure) return Result.fail(approvalResult.error);
    
    return Result.ok(report);
  }
  
  public async verifyFairness(mlModelId: UUID): Promise<Result<FairnessReport, Error>> {
    // Verificar que el ML Model no tenga bias por raza, edad, ubicación, etc.
    const metrics = await this.mlMetricRepo.findByMLModelId(mlModelId);
    if (metrics.isFailure) return Result.fail(metrics.error);
    
    const recentMetrics = metrics.value.slice(-10); // Últimas 10 mediciones
    const avgFairness = recentMetrics.reduce((sum, m) => sum + m.fairnessScore, 0) / recentMetrics.length;
    
    if (avgFairness < 0.90) {
      return Result.fail(new FairnessInsuficienteError(avgFairness));
    }
    
    return Result.ok({
      mlModelId,
      fairnessScore: avgFairness,
      biasDetected: false,
      timestamp: new Date(),
    });
  }
  
  public async verifyTransparency(mlModelId: UUID): Promise<Result<TransparencyReport, Error>> {
    // Verificar que todas las decisiones ML son explicables
    const mlModel = await this.mlModelRepo.findById(mlModelId);
    if (mlModel.isFailure) return Result.fail(mlModel.error);
    
    // Verificar que el modelo tiene documentación completa
    if (!mlModel.value.metadata.documentacion) {
      return Result.fail(new DocumentacionFaltanteError());
    }
    
    return Result.ok({
      mlModelId,
      transparencyScore: 1.0,
      documentationComplete: true,
      timestamp: new Date(),
    });
  }
  
  public async verifyAccountability(mlModelId: UUID): Promise<Result<AccountabilityReport, Error>> {
    // Verificar que hay un responsable humano identificado
    const mlModel = await this.mlModelRepo.findById(mlModelId);
    if (mlModel.isFailure) return Result.fail(mlModel.error);
    
    if (!mlModel.value.metadata.responsable) {
      return Result.fail(new ResponsableNoIdentificadoError());
    }
    
    return Result.ok({
      mlModelId,
      accountabilityScore: 1.0,
      responsableIdentificado: true,
      timestamp: new Date(),
    });
  }
}
```

### 7.5. FeedbackProcessor (Feedback Loop)

```typescript
// application/services/feedback-processor.service.ts
export class FeedbackProcessor {
  constructor(
    private readonly feedbackRepo: FeedbackRevisorRepository,
    private readonly mlTraining: MLTrainingService,
    private readonly auditMgr: AuditTrailManager
  ) {}
  
  public async processFeedback(
    deteccionId: UUID,
    feedback: FeedbackRevisor,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    // 1. Validar feedback
    const validResult = this.validateFeedback(feedback);
    if (validResult.isFailure) return Result.fail(validResult.error);
    
    // 2. Guardar feedback
    await this.feedbackRepo.save(feedback);
    
    // 3. Actualizar dataset de entrenamiento
    await this.mlTraining.updateTrainingDataset(feedback);
    
    // 4. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      actor.did,
      'FeedbackProcesado',
      deteccionId
    );
    
    // 5. Verificar si es necesario reentrenar
    const retrainResult = await this.mlTraining.checkRetrainingNeeded();
    if (retrainResult.isFailure) return Result.fail(retrainResult.error);
    
    if (retrainResult.value) {
      // Iniciar reentrenamiento
      await this.mlTraining.iniciarReentrenamiento();
      
      // Notificar a ML Engineer
      await this.stakeholderNotif.notifyMLEngineer('ReentrenamientoIniciado');
    }
    
    return Result.ok(undefined);
  }
  
  public async updateTrainingDataset(feedback: FeedbackRevisor): Promise<Result<void, Error>> {
    // Agregar feedback al dataset de entrenamiento
    const datasetEntry = {
      deteccionId: feedback.deteccionId,
      decisionCorrecta: feedback.decisionCorrecta,
      tipoFeedback: feedback.tipoFeedback,
      comentarios: feedback.comentarios,
      timestamp: feedback.fechaFeedback,
    };
    
    await this.trainingDatasetRepo.addEntry(datasetEntry);
    
    return Result.ok(undefined);
  }
  
  public validateFeedback(feedback: FeedbackRevisor): Result<void, Error> {
    if (!feedback.validar()) {
      return Result.fail(new FeedbackInvalidoError());
    }
    
    return Result.ok(undefined);
  }
}
```

### 7.6. CircuitBreakerML (Resiliencia)

```typescript
// application/services/circuit-breaker-ml.service.ts
import { CircuitBreaker } from 'cockatiel';

export class CircuitBreakerML {
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  private failureCount = 0;
  private lastFailureTime = 0;
  
  constructor(
    private readonly threshold: number = 5,
    private readonly timeout: number = 30000,
    private readonly resetTimeout: number = 60000,
    private readonly redisClient: RedisClient
  ) {}
  
  public async execute<T>(fn: () => Promise<T>): Promise<T> {
    // 1. Verificar estado en Redis
    const state = await this.redisClient.get(`circuit_breaker:MLModel`);
    if (state === 'OPEN') {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'HALF_OPEN';
      } else {
        throw new CircuitBreakerOpenError();
      }
    }
    
    try {
      // 2. Ejecutar función
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  public async getState(): Promise<string> {
    const state = await this.redisClient.get(`circuit_breaker:MLModel`);
    return state || 'CLOSED';
  }
  
  public async reset(): Promise<void> {
    this.state = 'CLOSED';
    this.failureCount = 0;
    await this.redisClient.set(`circuit_breaker:MLModel`, 'CLOSED', 'EX', 60);
  }
  
  private async onSuccess(): Promise<void> {
    this.failureCount = 0;
    this.state = 'CLOSED';
    await this.redisClient.set(`circuit_breaker:MLModel`, 'CLOSED', 'EX', 60);
  }
  
  private async onFailure(): Promise<void> {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= this.threshold) {
      this.state = 'OPEN';
      await this.redisClient.set(`circuit_breaker:MLModel`, 'OPEN', 'EX', 60);
    }
  }
}
```

### 7.7. HeuristicRulesService (Fallback)

```typescript
// application/services/heuristic-rules.service.ts
export class HeuristicRulesService {
  public fallbackToHeuristics(
    features1: Features,
    features2: Features
  ): Result<ScoreSimilitud, Error> {
    let score = 0.0;
    
    // 1. Exact match de microchip
    if (features1.microchipFeatures && features2.microchipFeatures) {
      if (features1.microchipFeatures === features2.microchipFeatures) {
        score = 1.0;
      }
    }
    
    // 2. Substring match de nombre
    if (features1.nombreFeatures && features2.nombreFeatures) {
      const nombre1 = features1.nombreFeatures.toLowerCase();
      const nombre2 = features2.nombreFeatures.toLowerCase();
      
      if (nombre1.includes(nombre2) || nombre2.includes(nombre1)) {
        score = Math.max(score, 0.8);
      }
    }
    
    // 3. Levenshtein distance de nombre
    if (features1.nombreFeatures && features2.nombreFeatures) {
      const distancia = this.levenshteinDistance(
        features1.nombreFeatures,
        features2.nombreFeatures
      );
      const maxLen = Math.max(
        features1.nombreFeatures.length,
        features2.nombreFeatures.length
      );
      const similitudNombre = 1 - (distancia / maxLen);
      score = Math.max(score, similitudNombre * 0.6);
    }
    
    // 4. Similitud de características físicas
    if (features1.caracteristicasFeatures && features2.caracteristicasFeatures) {
      const similitudCaract = this.calculateCaracteristicasSimilarity(
        features1.caracteristicasFeatures,
        features2.caracteristicasFeatures
      );
      score = Math.max(score, similitudCaract * 0.4);
    }
    
    return Result.ok(ScoreSimilitud.crear(score, TipoSimilitudEnum.Compuesta));
  }
  
  private levenshteinDistance(s1: string, s2: string): number {
    const m = s1.length;
    const n = s2.length;
    const dp: number[][] = Array(m + 1).fill(null).map(() => Array(n + 1).fill(0));
    
    for (let i = 0; i <= m; i++) dp[i][0] = i;
    for (let j = 0; j <= n; j++) dp[0][j] = j;
    
    for (let i = 1; i <= m; i++) {
      for (let j = 1; j <= n; j++) {
        if (s1[i - 1] === s2[j - 1]) {
          dp[i][j] = dp[i - 1][j - 1];
        } else {
          dp[i][j] = 1 + Math.min(
            dp[i - 1][j],     // deletion
            dp[i][j - 1],     // insertion
            dp[i - 1][j - 1]  // substitution
          );
        }
      }
    }
    
    return dp[m][n];
  }
  
  private calculateCaracteristicasSimilarity(
    caract1: JSONB,
    caract2: JSONB
  ): number {
    // Calcular similitud de características físicas
    // (color, tamaño, marcas, etc.)
    let similarity = 0.0;
    let count = 0;
    
    for (const key in caract1) {
      if (caract2[key] !== undefined) {
        if (caract1[key] === caract2[key]) {
          similarity += 1.0;
        }
        count++;
      }
    }
    
    return count > 0 ? similarity / count : 0.0;
  }
}
```

### 7.8. Specifications

```typescript
// application/specifications/duplicado-exacto.specification.ts
export class DuplicadoExactoSpecification {
  public isSatisfiedBy(score: ScoreSimilitud): boolean {
    return score.esDuplicadoExacto();
  }
}

// application/specifications/duplicado-probable.specification.ts
export class DuplicadoProbableSpecification {
  public isSatisfiedBy(score: ScoreSimilitud): boolean {
    return score.esDuplicadoProbable();
  }
}

// application/specifications/merge-posible.specification.ts
export class MergePosibleSpecification {
  public isSatisfiedBy(equinoPrimario: Equino, equinoSecundario: Equino): boolean {
    // Validar que no haya inconsistencias críticas
    if (equinoPrimario.fechaNacimiento && equinoSecundario.fechaNacimiento) {
      const diff = Math.abs(
        equinoPrimario.fechaNacimiento.getTime() - 
        equinoSecundario.fechaNacimiento.getTime()
      );
      if (diff > 30 * 24 * 60 * 60 * 1000) {
        return false;
      }
    }
    
    return true;
  }
}

// application/specifications/ethics-compliant.specification.ts
export class EthicsCompliantSpecification {
  public isSatisfiedBy(mlModel: MLModel): boolean {
    return mlModel.esAccuracyValido() &&
           mlModel.esFairnessValido() &&
           mlModel.ethicsBoardApproved;
  }
}

// application/specifications/ml-accuracy-valido.specification.ts
export class MLAccuracyValidoSpecification {
  public isSatisfiedBy(mlModel: MLModel): boolean {
    return mlModel.accuracy > 0.95;
  }
}
```

### 7.9. DTOs

```typescript
// application/dtos/detectar-duplicados.command.ts
export class DetectarDuplicadosCommand {
  constructor(
    public readonly equinoId: UUID,
    public readonly nuevoIdentificador: Identificador,
    public readonly actorDID: DID,
    public readonly tenantId: UUID
  ) {}
  
  public static fromDTO(dto: DetectarDuplicadosDTO, actor: ActorContext): DetectarDuplicadosCommand {
    return new DetectarDuplicadosCommand(
      dto.equino_id,
      Identificador.fromDTO(dto.nuevo_identificador),
      actor.did,
      actor.tenantId
    );
  }
}

// application/dtos/resolver-duplicado.command.ts
export class ResolverDuplicadoCommand {
  constructor(
    public readonly deteccionId: UUID,
    public readonly decision: DecisionHumana,
    public readonly justificacion: string,
    public readonly mergeConfig?: MergeConfig
  ) {}
  
  public static fromDTO(dto: ResolverDuplicadoDTO, actor: ActorContext): ResolverDuplicadoCommand {
    return new ResolverDuplicadoCommand(
      dto.deteccion_id,
      DecisionHumana.fromDTO(dto.decision, actor),
      dto.justificacion,
      dto.merge_config ? MergeConfig.fromDTO(dto.merge_config) : undefined
    );
  }
}

// application/dtos/merge-config.dto.ts
export class MergeConfig {
  constructor(
    public readonly tipoMerge: TipoMergeEnum,
    public readonly camposFusionados: string[],
    public readonly camposPreservados: string[],
    public readonly equinoPrimarioId: UUID,
    public readonly equinoSecundarioId: UUID
  ) {}
  
  public static fromDTO(dto: MergeDTO): MergeConfig {
    return new MergeConfig(
      dto.tipo_merge as TipoMergeEnum,
      dto.campos_fusionados,
      dto.campos_preservados || [],
      dto.equino_primario_id,
      dto.equino_secundario_id
    );
  }
}

// application/dtos/deteccion-response.dto.ts
export class DeteccionResponse {
  constructor(
    public readonly id: UUID,
    public readonly tipoDeteccion: TipoDeteccionEnum,
    public readonly scoreSimilitud: number,
    public readonly equinoOrigenId: UUID,
    public readonly equinoComparadoId: UUID,
    public readonly decisionML: DecisionML,
    public readonly estado: EstadoRevisionEnum,
    public readonly warning?: string
  ) {}
  
  public static fromEntity(deteccion: DeteccionDuplicado): DeteccionResponse {
    return new DeteccionResponse(
      deteccion.id,
      deteccion.tipoDeteccion,
      deteccion.scoreSimilitud.valor,
      deteccion.equinoOrigenId,
      deteccion.equinoComparadoId,
      deteccion.decisionML,
      deteccion.estado,
      deteccion.warning
    );
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-deteccion.repository.ts
import { DeteccionDuplicadoRepository } from '../../domain/ports/deteccion-duplicado-repository.port';
import { DeteccionDuplicado } from '../../domain/entities/deteccion-duplicado.entity';
import { Pool } from 'pg';

export class PostgreSQLDeteccionRepository implements DeteccionDuplicadoRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(deteccion: DeteccionDuplicado): Promise<Result<void, Error>> {
    const client = await this.pool.connect();
    
    try {
      await client.query('BEGIN');
      
      const query = `
        INSERT INTO uma.detecciones_duplicados (
          id, equino_origen_id, equino_comparado_id,
          identificador_origen_id, identificador_comparado_id,
          tipo_deteccion, score_similitud, tipo_similitud,
          features_extraidas_id, decision_ml, decision_humana,
          estado, revisor_asignado_did, fecha_asignacion,
          fecha_revision, tenant_id
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11,
          $12, $13, $14, $15, $16
        )
        ON CONFLICT (id) DO UPDATE SET
          decision_humana = EXCLUDED.decision_humana,
          estado = EXCLUDED.estado,
          revisor_asignado_did = EXCLUDED.revisor_asignado_did,
          fecha_asignacion = EXCLUDED.fecha_asignacion,
          fecha_revision = EXCLUDED.fecha_revision,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        deteccion.id,
        deteccion.equinoOrigenId,
        deteccion.equinoComparadoId,
        deteccion.identificadorOrigen.id,
        deteccion.identificadorComparado.id,
        deteccion.tipoDeteccion,
        deteccion.scoreSimilitud.valor,
        deteccion.scoreSimilitud.tipoSimilitud,
        deteccion.featuresExtraidas?.id || null,
        JSON.stringify(deteccion.decisionML),
        deteccion.decisionHumana ? JSON.stringify(deteccion.decisionHumana) : null,
        deteccion.estado,
        deteccion.revisorAsignadoDID || null,
        deteccion.fechaAsignacion || null,
        deteccion.fechaRevision || null,
        deteccion.tenantId,
      ]);
      
      await client.query('COMMIT');
      
      return Result.ok(undefined);
    } catch (error) {
      await client.query('ROLLBACK');
      return Result.fail(new DatabaseError(error));
    } finally {
      client.release();
    }
  }
  
  public async findById(id: UUID): Promise<Result<DeteccionDuplicado, Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.detecciones_duplicados WHERE id = $1',
      [id]
    );
    
    if (result.rows.length === 0) {
      return Result.fail(new DeteccionNoEncontradaError(id));
    }
    
    return Result.ok(this.mapRowToEntity(result.rows[0]));
  }
  
  public async findByEquinoId(equinoId: UUID): Promise<Result<DeteccionDuplicado[], Error>> {
    const result = await this.pool.query(
      `SELECT * FROM uma.detecciones_duplicados 
       WHERE equino_origen_id = $1 OR equino_comparado_id = $1
       ORDER BY created_at DESC`,
      [equinoId]
    );
    
    return Result.ok(result.rows.map(row => this.mapRowToEntity(row)));
  }
  
  public async findPendingReview(): Promise<Result<DeteccionDuplicado[], Error>> {
    const result = await this.pool.query(
      `SELECT * FROM uma.detecciones_duplicados 
       WHERE estado = 'Pendiente' AND tipo_deteccion = 'Probable'
       ORDER BY created_at ASC`
    );
    
    return Result.ok(result.rows.map(row => this.mapRowToEntity(row)));
  }
  
  private mapRowToEntity(row: any): DeteccionDuplicado {
    return DeteccionDuplicado.fromPersistence(row);
  }
}
```

### 8.2. Client Adapters

#### **MLModelServiceClient**

```typescript
// infrastructure/clients/ml-model-service.client.ts
export class MLModelServiceClient {
  constructor(
    private readonly grpcChannel: Channel,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async inference(
    features1: Features,
    features2: Features,
    modelId: UUID,
    options: RequestOptions = {}
  ): Promise<Result<ScoreSimilitud, Error>> {
    try {
      const response = await this.grpcChannel.request(
        `${this.baseUrl}/v1/ml/inference`,
        {
          features1: features1.toJSON(),
          features2: features2.toJSON(),
          modelId,
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': options.requestId || uuidv4(),
            'Content-Type': 'application/json',
          },
          timeout: options.timeout || 300,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new MLInferenceError(response.status));
      }
      
      return Result.ok(ScoreSimilitud.fromPersistence(response.data));
    } catch (error) {
      return Result.fail(new MLInferenceError(error));
    }
  }
}
```

#### **EthicsBoardClient**

```typescript
// infrastructure/clients/ethics-board.client.ts
export class EthicsBoardClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async audit(mlModelId: UUID): Promise<Result<AuditReport, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/ethics/audit`,
        { mlModelId },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new EthicsAuditError(response.status));
      }
      
      return Result.ok(AuditReport.fromPersistence(response.data));
    } catch (error) {
      return Result.fail(new EthicsAuditError(error));
    }
  }
  
  public async requestApproval(mlModelId: UUID): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/ethics/approval`,
        { mlModelId },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new EthicsApprovalError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new EthicsApprovalError(error));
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
    if (event instanceof DuplicadoDetectado) {
      return 'uma.duplicados.detectados';
    } else if (event instanceof DuplicadoProbableDetectado) {
      return 'uma.duplicados.probables';
    } else if (event instanceof DuplicadoResuelto) {
      return 'uma.duplicados.resueltos';
    } else if (event instanceof IdentidadesFusionadas) {
      return 'uma.duplicados.fusionadas';
    } else if (event instanceof DesambiguacionCompletada) {
      return 'uma.duplicados.desambiguadas';
    } else if (event instanceof MLModelDesactivado) {
      return 'uma.ml.model.desactivado';
    } else if (event instanceof ThresholdAjustado) {
      return 'uma.threshold.ajustado';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/duplicado.controller.ts
import { Controller, Post, Get, Patch, Put, Delete, Param, Body, Headers, Query } from '@nestjs/common';
import { DuplicateDetectionCoordinator } from '../../application/services/duplicate-detection-coordinator.service';
import { DetectarDuplicadosDTO } from '../dtos/detectar-duplicados.dto';
import { ResolverDuplicadoDTO } from '../dtos/resolver-duplicado.dto';
import { MergeDTO } from '../dtos/merge.dto';
import { DesambiguacionDTO } from '../dtos/desambiguacion.dto';
import { FeedbackDTO } from '../dtos/feedback.dto';
import { ThresholdDTO } from '../dtos/threshold.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/duplicados')
export class DuplicadoController {
  constructor(
    private readonly coordinator: DuplicateDetectionCoordinator
  ) {}
  
  @Post('detectar')
  async detectar(
    @Body() dto: DetectarDuplicadosDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = DetectarDuplicadosCommand.fromDTO(
      dto,
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.detectarDuplicados(
      command.equinoId,
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: result.value.tipoDeteccion === 'Exacto' ? 409 : 201,
      body: result.value,
      headers: {
        'X-Hayate-Signature': result.value.signature,
        'X-Hayate-PQC-Signature': result.value.pqcSignature,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Get('cola-revision')
  async consultarColaRevision(
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarColaRevision(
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
  
  @Get('detecciones/:id')
  async obtenerDeteccion(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.obtenerDeteccion(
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
  
  @Post('detecciones/:id/resolver')
  async resolver(
    @Param('id') id: string,
    @Body() dto: ResolverDuplicadoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = ResolverDuplicadoCommand.fromDTO(
      { ...dto, deteccionId: id },
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.resolverDuplicado(
      id,
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { message: 'Duplicado resuelto exitosamente' },
    };
  }
  
  @Post('merge')
  async merge(
    @Body() dto: MergeDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const config = MergeConfig.fromDTO(dto);
    
    const result = await this.coordinator.ejecutarMerge(
      config.equinoPrimarioId,
      config.equinoSecundarioId,
      config.deteccionId,
      config,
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
  
  @Post('detecciones/:id/desambiguar')
  async desambiguar(
    @Param('id') id: string,
    @Body() dto: DesambiguacionDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.ejecutarDesambiguacion(
      id,
      dto.justificacion,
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
  
  @Post('detecciones/:id/feedback')
  async feedback(
    @Param('id') id: string,
    @Body() dto: FeedbackDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const feedback = FeedbackRevisor.fromDTO(dto, id, ActorContext.fromHeaders(headers));
    
    const result = await this.coordinator.enviarFeedbackML(
      id,
      feedback,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { message: 'Feedback enviado exitosamente' },
    };
  }
  
  @Get('audit-trail')
  async consultarAuditTrail(
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const filtros = AuditFiltros.fromQueryParams(queryParams);
    
    const result = await this.coordinator.consultarAuditTrail(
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
  
  @Put('config/thresholds')
  async ajustarThresholds(
    @Body() dto: ThresholdDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.ajustarThresholds(
      dto.tipo_identificador as TipoIdentificadorEnum,
      dto.limite_exacto,
      dto.limite_probable,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { message: 'Thresholds ajustados exitosamente' },
    };
  }
  
  @Get('metrics/ml')
  async consultarMetricsML(
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarMetricsML(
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
  
  @Post('ethics/audit/:id')
  async auditarML(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.auditarDecisionesML(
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
  
  private mapError(error: Error): Response {
    if (error instanceof DuplicadoExactoError) {
      return { status: 409, body: { code: 'DUPLICATE_EXACTO', message: error.message } };
    } else if (error instanceof ScoreInvalidoError) {
      return { status: 400, body: { code: 'SCORE_INVALIDO', message: error.message } };
    } else if (error instanceof JustificacionInsuficienteError) {
      return { status: 400, body: { code: 'JUSTIFICACION_INSUFICIENTE', message: error.message } };
    } else if (error instanceof KYCNoValidadoError) {
      return { status: 403, body: { code: 'KYC_NO_VALIDADO', message: error.message } };
    } else if (error instanceof MLModelUnavailableError) {
      return { status: 503, body: { code: 'ML_MODEL_UNAVAILABLE', message: error.message } };
    } else if (error instanceof EthicsBoardNoAproboError) {
      return { status: 403, body: { code: 'ETHICS_BOARD_NO_APROBO', message: error.message } };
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

| Patrón | Aplicación en UC05 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | Equino controla detección y resolución de duplicados | Consistencia transaccional |
| **Entity** | DeteccionDuplicado, MLModel, etc. | Identidad única y ciclo de vida |
| **Value Object** | ScoreSimilitud, Features, DecisionML, etc. | Inmutabilidad y validación encapsulada |
| **Domain Event** | DuplicadoDetectado, IdentidadesFusionadas, etc. | Desacoplamiento y audit trail |
| **Repository** | DeteccionDuplicadoRepository, MLModelRepository | Abstracción de persistencia |
| **Factory** | DeteccionFactory, MergeFactory, MLModelFactory | Creación compleja encapsulada |
| **Service (Domain)** | SimilarityService, EthicsAuditService | Lógica de dominio reutilizable |
| **Service (Application)** | DuplicateDetectionCoordinator, MLInferenceService | Orquestación de casos de uso |
| **Specification** | DuplicadoExacto, DuplicadoProbable, MergePosible | Validaciones reutilizables |
| **Strategy** | Validadores específicos por tipo de identificador | Extensibilidad sin modificación |
| **Circuit Breaker** | MLInferenceService, GPUClient | Resiliencia ante fallos externos |
| **Unit of Work** | PersistenceManager para transacciones ACID | Atomicidad |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | AuditEntry con triggers de prevención | Inmutabilidad y audit trail |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Builder** | DeteccionBuilder, MergeBuilder | Construcción compleja |
| **Adapter** | MLModelServiceClient, EthicsBoardClient | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Format → Uniqueness → Regulatory) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Fallback** | HeuristicRulesService cuando ML falla | Resiliencia |
| **Feedback Loop** | FeedbackProcessor + MLTrainingService | Aprendizaje continuo |

### 10.2. Patrones Específicos de UC05

#### **CRUD Managers Pattern**

```typescript
// Patrón específico para separar responsabilidades CRUD
abstract class CRUDManager {
  constructor(
    protected readonly deteccionRepo: DeteccionDuplicadoRepository,
    protected readonly auditMgr: AuditTrailManager,
    protected readonly versionMgr: VersionManager
  ) {}
  
  abstract execute(...args: any[]): Promise<Result<any, Error>>;
  
  protected createAuditEntry(
    actorDID: DID,
    accion: string,
    recurso: string
  ): Result<AuditEntry, Error> {
    return AuditEntry.crear(actorDID, accion, recurso);
  }
  
  protected incrementVersion(entity: Entity): Result<void, Error> {
    return this.versionMgr.incrementVersion(entity);
  }
}

class MergeCoordinator extends CRUDManager {
  public async execute(
    equinoPrimario: Equino,
    equinoSecundario: Equino,
    deteccionId: UUID,
    config: MergeConfig
  ): Promise<Result<MergeIdentidades, Error>> {
    // Lógica específica de merge
  }
}

class DesambiguacionCoordinator extends CRUDManager {
  public async execute(
    deteccion: DeteccionDuplicado,
    justificacion: string,
    actor: ActorContext
  ): Promise<Result<Desambiguacion, Error>> {
    // Lógica específica de desambiguación
  }
}

class FeedbackProcessor extends CRUDManager {
  public async execute(
    deteccionId: UUID,
    feedback: FeedbackRevisor
  ): Promise<Result<void, Error>> {
    // Lógica específica de feedback
  }
}
```

#### **Circuit Breaker Pattern**

```typescript
// Circuit Breaker para APIs de ML
class CircuitBreakerML {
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

#### **Feedback Loop Pattern**

```typescript
// Feedback Loop para mejora continua del ML Model
class FeedbackLoop {
  constructor(
    private readonly feedbackProcessor: FeedbackProcessor,
    private readonly mlTraining: MLTrainingService,
    private readonly mlMetricsMon: MLMetricsMonitor
  ) {}
  
  public async processFeedback(feedback: FeedbackRevisor): Promise<void> {
    // 1. Procesar feedback
    await this.feedbackProcessor.processFeedback(feedback);
    
    // 2. Actualizar dataset de entrenamiento
    await this.mlTraining.updateTrainingDataset(feedback);
    
    // 3. Verificar si es necesario reentrenar
    const metrics = await this.mlMetricsMon.getRecentMetrics();
    if (this.mlTraining.checkRetrainingNeeded(metrics)) {
      await this.mlTraining.iniciarReentrenamiento();
    }
  }
}
```

#### **Ethics Oversight Pattern**

```typescript
// Ethics Oversight para supervisión ética
class EthicsOversight {
  constructor(
    private readonly ethicsAuditor: EthicsAuditor,
    private readonly ethicsBoard: EthicsBoardClient,
    private readonly auditMgr: AuditTrailManager
  ) {}
  
  public async auditMLModel(mlModelId: UUID, actor: ActorContext): Promise<AuditReport> {
    // 1. Auditoría ética
    const report = await this.ethicsAuditor.auditMLModel(mlModelId, actor);
    
    // 2. Enviar a Ethics Board
    await this.ethicsBoard.submitAuditReport(report);
    
    // 3. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      actor.did,
      'AuditoriaEtica',
      mlModelId
    );
    
    return report;
  }
}
```

---

## 11. Relaciones entre Clases

### 11.1. Diagrama de Relaciones

```plantuml
@startuml UC05_Class_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre Clases — UC05 (疾風)

Equino "1" *-- "0..*" DeteccionDuplicado : "registra"
Equino "1" *-- "0..*" RevisionManual : "ejecuta"
Equino "1" *-- "0..*" MergeIdentidades : "fusiona"
Equino "1" *-- "0..*" Desambiguacion : "desambigua"
Equino "1" *-- "0..*" Identificador : "tiene"

DeteccionDuplicado "1" -- "1" ScoreSimilitud : "tiene score"
DeteccionDuplicado "1" -- "1" Features : "tiene features"
DeteccionDuplicado "1" -- "1" DecisionML : "tiene decisión ML"
DeteccionDuplicado "0..1" -- "0..1" DecisionHumana : "tiene decisión humana"
DeteccionDuplicado "1" -- "0..1" ColaRevisionDuplicados : "asignado a"

RevisionManual "1" -- "1" DecisionHumana : "contiene"
RevisionManual "1" -- "1" AuditEntry : "firmado con"

MergeIdentidades "1" -- "1" AuditEntry : "firmado con"
MergeIdentidades "1" -- "1" DIDDefinitivo : "preserva"

Desambiguacion "1" -- "1" FeedbackRevisor : "envía feedback"
Desambiguacion "1" -- "1" AuditEntry : "firmado con"

MLModel "1" *-- "0..*" MLMetric : "monitorea"
MLModel "1" -- "0..*" MLEvent : "emite"

DuplicateDetectionCoordinator --> AuthenticationValidator
DuplicateDetectionCoordinator --> AuthorizationValidator
DuplicateDetectionCoordinator --> OwnerValidator
DuplicateDetectionCoordinator --> EquinoValidator
DuplicateDetectionCoordinator --> FeatureExtractor
DuplicateDetectionCoordinator --> MLInferenceService
DuplicateDetectionCoordinator --> SimilarityCalculator
DuplicateDetectionCoordinator --> MLDecisionMaker
DuplicateDetectionCoordinator --> ThresholdManager
DuplicateDetectionCoordinator --> CircuitBreakerML
DuplicateDetectionCoordinator --> RevisionQueueManager
DuplicateDetectionCoordinator --> RevisionCoordinator
DuplicateDetectionCoordinator --> MergeCoordinator
DuplicateDetectionCoordinator --> DesambiguacionCoordinator
DuplicateDetectionCoordinator --> FeedbackProcessor
DuplicateDetectionCoordinator --> AuditTrailManager
DuplicateDetectionCoordinator --> PersistenceManager
DuplicateDetectionCoordinator --> EventPublisher
DuplicateDetectionCoordinator --> SealingManager
DuplicateDetectionCoordinator --> StakeholderNotifier

MLInferenceService --> CircuitBreakerML
MLInferenceService --> HeuristicRulesService
RevisionCoordinator --> KYCValidator
MergeCoordinator --> PersistenceManager
DesambiguacionCoordinator --> FeedbackProcessor
FeedbackProcessor --> MLTrainingService
MLMetricsMonitor --> ThresholdManager
EthicsAuditor --> MLModel
EthicsAuditor --> MLMetric

SENASAValidator --> SENASAClient
StudBookValidator --> StudBookClient
FEIValidator --> FEIClient
DuplicateDetector --> UMA05Client
ReVerifyingManager --> JobSchedulerClient

PersistenceManager --> DeteccionDuplicadoRepository
PersistenceManager --> MLModelRepository
EventPublisher ..|> KafkaEventPublisher
SealingManager --> KIZUSHIClient
StakeholderNotifier --> NOTIFYClient
StakeholderNotifier --> SENASAClient
StakeholderNotifier --> StudBookClient
StakeholderNotifier --> FEIClient
StakeholderNotifier --> OMOTEClient

@enduml
```

### 11.2. Tipos de Relaciones

| Relación | Tipo | Cardinalidad | Descripción |
|----------|------|--------------|-------------|
| **Equino → DeteccionDuplicado** | Composición | 0..* | Un equino tiene múltiples detecciones |
| **Equino → RevisionManual** | Composición | 0..* | Un equino tiene múltiples revisiones |
| **Equino → MergeIdentidades** | Composición | 0..* | Un equino tiene múltiples merges |
| **Equino → Desambiguacion** | Composición | 0..* | Un equino tiene múltiples desambiguaciones |
| **Equino → Identificador** | Composición | 1..* | Un equino tiene al menos un identificador |
| **DeteccionDuplicado → ColaRevisionDuplicados** | Composición | 0..1 | Una detección puede estar en cola |
| **DeteccionDuplicado → RevisionManual** | Composición | 0..1 | Una detección puede tener revisión |
| **DeteccionDuplicado → MergeIdentidades** | Composición | 0..1 | Una detección puede resultar en merge |
| **DeteccionDuplicado → Desambiguacion** | Composición | 0..1 | Una detección puede resultar en desambiguación |
| **DeteccionDuplicado → ScoreSimilitud** | Asociación | 1..1 | Una detección tiene un score |
| **DeteccionDuplicado → Features** | Asociación | 1..1 | Una detección tiene features |
| **DeteccionDuplicado → DecisionML** | Asociación | 1..1 | Una detección tiene decisión ML |
| **DeteccionDuplicado → DecisionHumana** | Asociación | 0..1 | Una detección puede tener decisión humana |
| **RevisionManual → DecisionHumana** | Composición | 1..1 | Una revisión tiene una decisión |
| **RevisionManual → AuditEntry** | Composición | 1..1 | Una revisión tiene audit entry |
| **MergeIdentidades → AuditEntry** | Composición | 1..1 | Un merge tiene audit entry |
| **MergeIdentidades → DIDDefinitivo** | Asociación | 1..1 | Un merge preserva un DID |
| **Desambiguacion → FeedbackRevisor** | Composición | 1..1 | Una desambiguación tiene feedback |
| **Desambiguacion → AuditEntry** | Composición | 1..1 | Una desambiguación tiene audit entry |
| **MLModel → MLMetric** | Composición | 0..* | Un ML Model tiene múltiples métricas |
| **MLModel → MLEvent** | Composición | 0..* | Un ML Model emite múltiples eventos |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc05-invariants.ts
export class InvarianteUC05 {
  // INV-UC05-001: Score entre 0.0 y 1.0
  public static asegurarScoreValido(score: ScoreSimilitud): void {
    if (score.valor < 0.0 || score.valor > 1.0) {
      throw new InvarianteVioladoError(`Score debe estar entre 0.0 y 1.0, recibido: ${score.valor}`);
    }
  }
  
  // INV-UC05-002: Detección inmutable
  public static asegurarDeteccionInmutable(deteccion: DeteccionDuplicado): void {
    if (deteccion.isModified()) {
      throw new InvarianteVioladoError(`Detección no puede modificarse después de creada`);
    }
  }
  
  // INV-UC05-003: Revisión con KYC
  public static asegurarRevisionConKYC(revision: RevisionManual): void {
    if (!revision.kycValidado) {
      throw new InvarianteVioladoError('Revisor debe tener KYC validado');
    }
  }
  
  // INV-UC05-004: Justificación obligatoria
  public static asegurarJustificacionSuficiente(justificacion: string): void {
    if (justificacion.length < 50) {
      throw new InvarianteVioladoError(`Justificación debe tener al menos 50 caracteres, recibido: ${justificacion.length}`);
    }
  }
  
  // INV-UC05-005: Merge atómico
  public static asegurarMergeAtomico(merge: MergeIdentidades): void {
    if (!merge.esAtomico()) {
      throw new InvarianteVioladoError('Merge debe ser atómico');
    }
  }
  
  // INV-UC05-006: Historial preservado en merge
  public static asegurarHistorialPreservado(merge: MergeIdentidades): void {
    if (!merge.historialPreservado) {
      throw new InvarianteVioladoError('Merge debe preservar historial completo');
    }
  }
  
  // INV-UC05-007: DID definitivo preservado
  public static asegurarDIDPreservado(merge: MergeIdentidades): void {
    if (!merge.didDefinitivoPreservado) {
      throw new InvarianteVioladoError('Merge debe mantener DID definitivo del primario');
    }
  }
  
  // INV-UC05-008: Audit trail completo
  public static asegurarAuditTrailCompleto(auditEntries: AuditEntry[], decisionesRealizadas: number): void {
    if (auditEntries.length < decisionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC05-009: Eventos sellados
  public static asegurarEventosSellados(eventos: DomainEvent[]): void {
    const sinFirmar = eventos.filter(e => !e.firmaPQC || !e.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }
  
  // INV-UC05-010: ML accuracy > 0.95
  public static asegurarMLAccuracyValido(mlModel: MLModel): void {
    if (mlModel.accuracy <= 0.95) {
      throw new InvarianteVioladoError(`ML Model accuracy debe ser > 0.95, recibido: ${mlModel.accuracy}`);
    }
  }
  
  // INV-UC05-011: ML fairness válido
  public static asegurarMLFairnessValido(mlModel: MLModel): void {
    if (mlModel.fairnessScore <= 0.90) {
      throw new InvarianteVioladoError(`ML Model fairness debe ser > 0.90, recibido: ${mlModel.fairnessScore}`);
    }
  }
  
  // INV-UC05-012: Ethics Board approval
  public static asegurarEthicsApproval(mlModel: MLModel): void {
    if (!mlModel.ethicsBoardApproved) {
      throw new InvarianteVioladoError('ML Model debe tener aprobación del Ethics Board');
    }
  }
  
  // INV-UC05-013: Thresholds configurables
  public static asegurarThresholdsConfigurables(thresholds: Threshold[]): void {
    const invalidos = thresholds.filter(t => !t.validar());
    if (invalidos.length > 0) {
      throw new InvarianteVioladoError(`Thresholds inválidos: ${invalidos.map(t => t.tipoIdentificador).join(', ')}`);
    }
  }
  
  // INV-UC05-014: Feedback loop completo
  public static asegurarFeedbackLoopCompleto(feedbacks: FeedbackRevisor[], revisionesCompletadas: number): void {
    if (feedbacks.length < revisionesCompletadas) {
      throw new InvarianteVioladoError('Feedback loop incompleto');
    }
  }
  
  // INV-UC05-015: Versionado de ML Models
  public static asegurarVersionadoMLModels(mlModel: MLModel): void {
    const semverRegex = /^\d+\.\d+\.\d+$/;
    if (!semverRegex.test(mlModel.version)) {
      throw new InvarianteVioladoError(`ML Model versión debe cumplir semver, recibido: ${mlModel.version}`);
    }
  }
  
  // INV-UC05-016: Circuit breaker ML
  public static asegurarCircuitBreakerML(mlModel: MLModel): void {
    if (!mlModel.circuitBreaker.configurado) {
      throw new InvarianteVioladoError('ML Model debe tener circuit breaker configurado');
    }
  }
  
  // INV-UC05-017: Fallback a reglas
  public static asegurarFallbackReglas(fallbackReglas: HeuristicRulesService): void {
    if (!fallbackReglas.configurado) {
      throw new InvarianteVioladoError('Fallback a reglas heurísticas debe estar configurado');
    }
  }
  
  // INV-UC05-018: Revisión humana obligatoria
  public static asegurarRevisionHumanaObligatoria(deteccionesProbables: DeteccionDuplicado[]): void {
    const sinRevision = deteccionesProbables.filter(d => !d.revisionManual);
    if (sinRevision.length > 0) {
      throw new InvarianteVioladoError('Duplicados probables requieren revisión humana');
    }
  }
  
  // INV-UC05-019: Explicabilidad ML
  public static asegurarExplicabilidadML(decisionesML: DecisionML[]): void {
    const sinExplicar = decisionesML.filter(d => !d.esExplicable());
    if (sinExplicar.length > 0) {
      throw new InvarianteVioladoError('Decisiones ML deben ser explicables');
    }
  }
  
  // INV-UC05-020: Transparencia thresholds
  public static asegurarTransparenciaThresholds(thresholds: Threshold[]): void {
    const noPublicados = thresholds.filter(t => !t.publicado);
    if (noPublicados.length > 0) {
      throw new InvarianteVioladoError('Thresholds deben ser públicos');
    }
  }
  
  // INV-UC05-021: Right to appeal
  public static asegurarRightToAppeal(mecanismoApelacion: MecanismoApelacion): void {
    if (!mecanismoApelacion.configurado) {
      throw new InvarianteVioladoError('Mecanismo de apelación debe estar configurado');
    }
  }
  
  // INV-UC05-022: Integración bidireccional
  public static asegurarIntegracionBidireccional(integracionesUCs: Set<string>): void {
    const ucsRequeridos = ['UMA-01', 'UMA-02', 'UMA-03', 'UMA-04'];
    const faltantes = ucsRequeridos.filter(uc => !integracionesUCs.has(uc));
    if (faltantes.length > 0) {
      throw new InvarianteVioladoError(`Integración bidireccional faltante con: ${faltantes.join(', ')}`);
    }
  }
  
  // INV-UC05-023: Tenant isolation
  public static asegurarTenantIsolation(deteccion: DeteccionDuplicado, equino: Equino): void {
    if (deteccion.tenantId !== equino.tenantId) {
      throw new InvarianteVioladoError('Detección debe pertenecer al mismo tenant que el equino');
    }
  }
  
  // INV-UC05-024: PII encryption
  public static asegurarPIIEncryption(features: Features): void {
    if (!features.encrypted) {
      throw new InvarianteVioladoError('Features ML deben estar cifradas');
    }
  }
  
  // INV-UC05-025: Consentimiento para ML
  public static asegurarConsentimientoML(actor: ActorContext, equino: Equino): void {
    if (!actor.consent.has('ml_detection')) {
      throw new InvarianteVioladoError('Actor debe tener consentimiento para ML');
    }
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc05-business-rules.ts
export class ReglasNegocioUC05 {
  // BR-UC05-001: Detección en dos niveles (exacto/probable)
  public static clasificarDuplicado(score: ScoreSimilitud, threshold: Threshold): TipoDeteccionEnum {
    return threshold.clasificar(score);
  }
  
  // BR-UC05-002: Bloqueo automático de duplicados exactos
  public static async bloquearSiDuplicadoExacto(
    equino: Equino,
    nuevoIdentificador: Identificador,
    deteccionRepository: DeteccionDuplicadoRepository
  ): Promise<Result<void, Error>> {
    const detecciones = await equino.detectarDuplicados(nuevoIdentificador);
    
    for (const deteccion of detecciones.value) {
      if (deteccion.esDuplicadoExacto()) {
        return Result.fail(new DuplicadoExactoError(deteccion.equinoComparadoId));
      }
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC05-003: Revisión manual obligatoria para probables
  public static async flaggearParaRevision(
    equino: Equino,
    deteccion: DeteccionDuplicado,
    colaRepository: ColaRevisionDuplicadosRepository
  ): Promise<Result<ColaRevisionDuplicados, Error>> {
    if (!deteccion.esDuplicadoProbable()) {
      return Result.fail(new NoEsDuplicadoProbableError());
    }
    
    const revisor = await colaRepository.asignarRevisorRoundRobin();
    const cola = ColaRevisionDuplicados.crear(deteccion.id, revisor.did, revisor.prioridad);
    
    if (cola.isFailure) return Result.fail(cola.error);
    
    await colaRepository.save(cola.value);
    
    return Result.ok(cola.value);
  }
  
  // BR-UC05-004: Merge atómico con preservación de historial
  public static async ejecutarMergeAtomico(
    equinoPrimario: Equino,
    equinoSecundario: Equino,
    deteccionId: UUID,
    config: MergeConfig,
    mergeRepository: MergeIdentidadesRepository
  ): Promise<Result<MergeIdentidades, Error>> {
    const merge = MergeIdentidades.crear(equinoPrimario, equinoSecundario, deteccionId, config);
    
    if (merge.isFailure) return Result.fail(merge.error);
    
    // Transacción atómica
    return mergeRepository.executeInTransaction(async (tx) => {
      const resultado = await merge.value.ejecutar();
      
      if (resultado.isFailure) {
        await merge.value.rollback();
        return Result.fail(resultado.error);
      }
      
      await mergeRepository.save(merge.value, tx);
      
      return Result.ok(merge.value);
    });
  }
  
  // BR-UC05-005: Desambiguación con feedback al ML
  public static async ejecutarDesambiguacion(
    deteccion: DeteccionDuplicado,
    revisorDID: DID,
    justificacion: string,
    desambiguacionRepository: DesambiguacionRepository
  ): Promise<Result<Desambiguacion, Error>> {
    const desambiguacion = Desambiguacion.crear(
      deteccion.id,
      deteccion.equinoOrigenId,
      deteccion.equinoComparadoId,
      revisorDID,
      justificacion
    );
    
    if (desambiguacion.isFailure) return Result.fail(desambiguacion.error);
    
    // Enviar feedback al ML Model
    await desambiguacion.value.enviarFeedbackML();
    
    await desambiguacionRepository.save(desambiguacion.value);
    
    return Result.ok(desambiguacion.value);
  }
  
  // BR-UC05-006: Feedback loop para mejora continua
  public static async procesarFeedback(
    feedback: FeedbackRevisor,
    mlModel: MLModel,
    feedbackRepository: FeedbackRevisorRepository
  ): Promise<Result<void, Error>> {
    await feedbackRepository.save(feedback);
    
    // Actualizar dataset de entrenamiento
    await mlModel.actualizarDatasetEntrenamiento(feedback);
    
    return Result.ok(undefined);
  }
  
  // BR-UC05-009: Circuit breaker para ML Model
  public static async ejecutarConCircuitBreaker<T>(
    mlModel: MLModel,
    operacion: () => Promise<T>
  ): Promise<Result<T, Error>> {
    if (!mlModel.circuitBreaker.estaCerrado()) {
      // Fallback a reglas heurísticas
      return Result.fail(new MLModelNoDisponibleError());
    }
    
    try {
      const resultado = await operacion();
      mlModel.circuitBreaker.registrarExito();
      return Result.ok(resultado);
    } catch (error) {
      mlModel.circuitBreaker.registrarFallo();
      return Result.fail(error);
    }
  }
  
  // BR-UC05-010: Fallback a reglas heurísticas
  public static async fallbackAReglasHeuristicas(
    equinoOrigen: Equino,
    equinoComparado: Equino
  ): Promise<Result<ScoreSimilitud, Error>> {
    // Reglas heurísticas simples
    let score = 0.0;
    
    // Exact match de microchip
    if (equinoOrigen.microchip === equinoComparado.microchip) {
      score = 1.0;
    }
    
    // Substring match de nombre
    if (equinoOrigen.nombre.includes(equinoComparado.nombre) || 
        equinoComparado.nombre.includes(equinoOrigen.nombre)) {
      score = Math.max(score, 0.8);
    }
    
    // Levenshtein distance de nombre
    const distancia = levenshtein(equinoOrigen.nombre, equinoComparado.nombre);
    const similitudNombre = 1 - (distancia / Math.max(equinoOrigen.nombre.length, equinoComparado.nombre.length));
    score = Math.max(score, similitudNombre * 0.6);
    
    return Result.ok(ScoreSimilitud.crear(score, TipoSimilitudEnum.Compuesta));
  }
  
  // BR-UC05-013: Approval del Ethics Board
  public static async solicitarAprobacionEthics(
    mlModel: MLModel,
    ethicsRepository: EthicsRepository
  ): Promise<Result<void, Error>> {
    const solicitud = await ethicsRepository.crearSolicitud(mlModel);
    
    if (solicitud.isFailure) return Result.fail(solicitud.error);
    
    // Esperar aprobación
    const aprobacion = await ethicsRepository.esperarAprobacion(solicitud.value.id);
    
    if (aprobacion.isFailure) return Result.fail(aprobacion.error);
    
    if (!aprobacion.value.aprobado) {
      return Result.fail(new EthicsBoardNoAproboError(aprobacion.value.razones));
    }
    
    mlModel.ethicsBoardApproved = true;
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Detección de Duplicado Exacto

```typescript
// examples/detectar-duplicado-exacto.ts
import { Equino } from '../domain/entities/equino.entity';
import { Identificador } from '../domain/entities/identificador.entity';
import { DuplicateDetectionCoordinator } from '../application/services/duplicate-detection-coordinator.service';
import { DetectarDuplicadosCommand } from '../application/dtos/detectar-duplicados.command';

async function ejemploDetectarDuplicadoExacto() {
  // 1. Cargar equinos
  const equinoOrigen = await Equino.load('equino-123-uuid', equinoRepository);
  const equinoComparado = await Equino.load('equino-456-uuid', equinoRepository);
  
  // 2. Crear nuevo identificador
  const nuevoIdentificador = new Identificador({
    tipo: TipoIdentificadorEnum.Microchip,
    valor: '032123456789012',
    organismoCertificador: 'SENASA',
  });
  
  // 3. Crear command
  const command = new DetectarDuplicadosCommand(
    equinoOrigen.id,
    nuevoIdentificador,
    'did:hayate:coordinador-456',
    'tenant-123-uuid'
  );
  
  // 4. Detectar duplicados
  const coordinator = container.get<DuplicateDetectionCoordinator>('DuplicateDetectionCoordinator');
  const actor = new ActorContext('did:hayate:coordinador-456', 'tenant-123-uuid', 'token');
  
  const resultado = await coordinator.detectarDuplicados(equinoOrigen.id, command, actor);
  
  if (resultado.isFailure) {
    if (resultado.error instanceof DuplicadoExactoError) {
      console.error('Duplicado exacto detectado:', resultado.error.equinoComparadoId);
      console.error('Vinculación bloqueada');
    } else {
      console.error('Error:', resultado.error.message);
    }
    return;
  }
  
  const deteccion = resultado.value;
  
  console.log('Detección completada:', deteccion.id);
  console.log('Tipo:', deteccion.tipoDeteccion);
  console.log('Score:', deteccion.scoreSimilitud);
}
```

### 13.2. Ejemplo 2: Revisión Manual con Merge

```typescript
// examples/review-manual-merge.ts
import { DeteccionDuplicado } from '../domain/entities/deteccion-duplicado.entity';
import { DecisionHumana } from '../domain/value-objects/decision-humana.vo';
import { MergeConfig } from '../application/dtos/merge-config.dto';
import { DuplicateDetectionCoordinator } from '../application/services/duplicate-detection-coordinator.service';

async function ejemploRevisionManualMerge() {
  // 1. Cargar detección de la cola
  const deteccion = await DeteccionDuplicado.load('deteccion-123-uuid', deteccionRepository);
  
  // 2. Cargar revisor con KYC validado
  const revisor = await Revisor.load('revisor-456-uuid', revisorRepository);
  
  if (!revisor.kycValidado) {
    console.error('Revisor no tiene KYC validado');
    return;
  }
  
  // 3. Revisor analiza detección
  console.log('Score:', deteccion.scoreSimilitud.valor);
  console.log('Features:', deteccion.featuresExtraidas);
  console.log('Decisión ML:', deteccion.decisionML.explicabilidad);
  
  // 4. Revisor decide que es duplicado
  const decisionHumana = DecisionHumana.crear(
    TipoResolucionEnum.Merge,
    revisor.did,
    'Después de analizar las features y el score de 0.97, confirmo que son el mismo equino con microchip duplicado. El equino origen tiene el microchip original implantado en 2020, y el equino comparado tiene un microchip duplicado implantado erróneamente en 2023.',
    true
  );
  
  if (decisionHumana.isFailure) {
    console.error('Error:', decisionHumana.error.message);
    return;
  }
  
  // 5. Crear config de merge
  const config = new MergeConfig(
    TipoMergeEnum.Completo,
    ['identificadores', 'historialEstados', 'documentos'],
    ['didDefinitivo', 'nombre', 'fechaNacimiento'],
    deteccion.equinoOrigenId,
    deteccion.equinoComparadoId
  );
  
  // 6. Resolver duplicado
  const coordinator = container.get<DuplicateDetectionCoordinator>('DuplicateDetectionCoordinator');
  const actor = new ActorContext(revisor.did, 'tenant-123-uuid', 'token');
  
  const command = new ResolverDuplicadoCommand(
    deteccion.id,
    decisionHumana.value,
    decisionHumana.value.justificacion,
    config
  );
  
  const resultado = await coordinator.resolverDuplicado(deteccion.id, command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Merge completado exitosamente');
}
```

### 13.3. Ejemplo 3: Desambiguación con Feedback al ML

```typescript
// examples/desambiguacion-feedback.ts
import { DeteccionDuplicado } from '../domain/entities/deteccion-duplicado.entity';
import { FeedbackRevisor } from '../domain/value-objects/feedback-revisor.vo';
import { DuplicateDetectionCoordinator } from '../application/services/duplicate-detection-coordinator.service';

async function ejemploDesambiguacionFeedback() {
  // 1. Cargar detección de la cola
  const deteccion = await DeteccionDuplicado.load('deteccion-789-uuid', deteccionRepository);
  
  // 2. Cargar revisor con KYC validado
  const revisor = await Revisor.load('revisor-012-uuid', revisorRepository);
  
  // 3. Revisor analiza detección
  console.log('Score:', deteccion.scoreSimilitud.valor);
  console.log('Features:', deteccion.featuresExtraidas);
  
  // 4. Revisor decide que NO es duplicado (falso positivo)
  const justificacion = 'Después de analizar las features y el score de 0.87, determino que NO son el mismo equino. El equino origen es un Criollo argentino de 5 años, mientras que el equino comparado es un Cuarto de Milla estadounidense de 3 años. Las similitudes en el nombre son coincidencias.';
  
  // 5. Crear feedback para ML Model
  const feedback = FeedbackRevisor.crear(
    deteccion.id,
    false, // La decisión ML fue incorrecta
    TipoFeedbackEnum.Negativo,
    'Falso positivo: los equinos tienen diferentes razas, edades y países de origen. El modelo debe ajustar los pesos de las features de nombre para reducir similitudes coincidentes.',
    revisor.did
  );
  
  if (feedback.isFailure) {
    console.error('Error:', feedback.error.message);
    return;
  }
  
  // 6. Ejecutar desambiguación
  const coordinator = container.get<DuplicateDetectionCoordinator>('DuplicateDetectionCoordinator');
  const actor = new ActorContext(revisor.did, 'tenant-123-uuid', 'token');
  
  const resultado = await coordinator.ejecutarDesambiguacion(
    deteccion.id,
    justificacion,
    actor
  );
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  // 7. Enviar feedback al ML Model
  const feedbackResult = await coordinator.enviarFeedbackML(
    deteccion.id,
    feedback.value,
    actor
  );
  
  if (feedbackResult.isFailure) {
    console.error('Error enviando feedback:', feedbackResult.error.message);
    return;
  }
  
  console.log('Desambiguación completada exitosamente');
  console.log('Feedback enviado al ML Model');
}
```

### 13.4. Ejemplo 4: Fallback a Reglas Heurísticas cuando ML está Caído

```typescript
// examples/fallback-reglas-heuristicas.ts
import { MLModel } from '../domain/entities/ml-model.entity';
import { ReglasNegocioUC05 } from '../application/business-rules/uc05-business-rules';

async function ejemploFallbackReglas() {
  // 1. Intentar cargar ML Model
  const mlModelResult = await MLModel.loadActivo(mlModelRepository);
  
  if (mlModelResult.isFailure) {
    console.warn('ML Model no disponible, activando fallback a reglas heurísticas');
    
    // 2. Ejecutar fallback
    const score = await ReglasNegocioUC05.fallbackAReglasHeuristicas(
      equinoOrigen,
      equinoComparado
    );
    
    if (score.isFailure) {
      console.error('Error en fallback:', score.error.message);
      return;
    }
    
    console.log('Score calculado con reglas heurísticas:', score.value.valor);
    
    // 3. Crear detección con fallback
    const deteccion = DeteccionDuplicado.crear(
      equinoOrigen,
      equinoComparado,
      score.value,
      DecisionML.crear(
        score.value.esDuplicadoExacto() ? TipoDeteccionEnum.Exacto : 
        score.value.esDuplicadoProbable() ? TipoDeteccionEnum.Probable : 
        TipoDeteccionEnum.NoDuplicado,
        ScoreConfianza.crear(0.5), // Confianza baja para fallback
        'fallback-heuristico'
      ).value
    );
    
    // 4. Guardar detección
    await deteccionRepository.save(deteccion.value);
    
    // 5. Alertar a ML Engineer
    await notifyService.alertarMLEngineer({
      tipo: 'MLModelNoDisponible',
      mlModelId: null,
      timestamp: new Date(),
      fallbackActivado: true,
    });
    
    // 6. Loguear en audit trail
    await kizushiClient.logFallback({
      tipo: 'MLModelNoDisponible',
      equinoOrigenId: equinoOrigen.id,
      equinoComparadoId: equinoComparado.id,
      score: score.value.valor,
      timestamp: new Date(),
    });
    
    console.log('Fallback activado, detección creada con reglas heurísticas');
  } else {
    // ML Model disponible, continuar con flujo normal
    const mlModel = mlModelResult.value;
    console.log('ML Model disponible:', mlModel.nombre, mlModel.version);
  }
}
```

### 13.5. Ejemplo 5: Ajuste Automático de Thresholds por Accuracy Bajo

```typescript
// examples/ajuste-automatico-thresholds.ts
import { MLModel } from '../domain/entities/ml-model.entity';
import { Threshold } from '../domain/value-objects/threshold.vo';
import { MLMetricsMonitor } from '../application/services/ml-metrics-monitor.service';

async function ejemploAjusteThresholds() {
  // 1. Cargar ML Model
  const mlModel = await MLModel.loadActivo(mlModelRepository);
  
  // 2. Cargar métricas recientes
  const metricas = await mlModel.cargarMetricasRecientes(mlMetricRepository);
  
  // 3. Verificar accuracy
  const monitor = container.get<MLMetricsMonitor>('MLMetricsMonitor');
  
  if (!mlModel.esAccuracyValido()) {
    console.warn('ML Model accuracy bajo:', mlModel.accuracy);
    
    // 4. Si accuracy < 0.80, desactivar ML
    if (mlModel.accuracy < 0.80) {
      console.error('ML Model accuracy crítico, desactivando');
      
      await mlModel.desactivar('Accuracy < 0.80');
      
      // 5. Notificar a ML Engineer
      await notifyService.alertarMLEngineer({
        tipo: 'MLModelDesactivado',
        mlModelId: mlModel.id,
        accuracy: mlModel.accuracy,
        timestamp: new Date(),
      });
      
      // 6. Notificar a Ethics Board
      await notifyService.alertarEthicsBoard({
        tipo: 'MLModelDesactivado',
        mlModelId: mlModel.id,
        accuracy: mlModel.accuracy,
        timestamp: new Date(),
      });
      
      // 7. Emitir evento MLModelDesactivado
      mlModel.addEvent(new MLModelDesactivado({
        mlModelId: mlModel.id,
        razon: 'Accuracy < 0.80',
        accuracyAnterior: mlModel.accuracy,
        timestamp: new Date(),
      }));
      
      return;
    }
    
    // 8. Si accuracy entre 0.80 y 0.95, ajustar thresholds
    console.log('Ajustando thresholds automáticamente');
    
    const thresholdsActuales = await thresholdRepository.loadAll();
    
    for (const threshold of thresholdsActuales.value) {
      // Ajustar límites según accuracy
      const nuevoLimiteExacto = threshold.limiteExacto + 0.02; // Aumentar para ser más estricto
      const nuevoLimiteProbable = threshold.limiteProbable + 0.02;
      
      const nuevoThreshold = Threshold.crear(
        threshold.tipoIdentificador,
        nuevoLimiteExacto,
        nuevoLimiteProbable,
        'did:hayate:system'
      );
      
      if (nuevoThreshold.isFailure) {
        console.error('Error ajustando threshold:', nuevoThreshold.error.message);
        continue;
      }
      
      await thresholdRepository.save(nuevoThreshold.value);
      
      // 9. Emitir evento ThresholdAjustado
      mlModel.addEvent(new ThresholdAjustado({
        thresholdId: threshold.id,
        tipoIdentificador: threshold.tipoIdentificador,
        limiteExactoAnterior: threshold.limiteExacto,
        limiteExactoNuevo: nuevoLimiteExacto,
        limiteProbableAnterior: threshold.limiteProbable,
        limiteProbableNuevo: nuevoLimiteProbable,
        timestamp: new Date(),
      }));
    }
    
    // 10. Notificar a ML Engineer
    await notifyService.alertarMLEngineer({
      tipo: 'ThresholdsAjustados',
      mlModelId: mlModel.id,
      accuracy: mlModel.accuracy,
      timestamp: new Date(),
    });
    
    console.log('Thresholds ajustados automáticamente');
  } else {
    console.log('ML Model accuracy válido:', mlModel.accuracy);
  }
}
```

### 13.6. Ejemplo 6: Reasignación Automática por Timeout

```typescript
// examples/reasignacion-timeout.ts
import { ColaRevisionDuplicados } from '../domain/entities/cola-revision-duplicados.entity';
import { RevisionQueueManager } from '../application/services/revision-queue-manager.service';

// Job programado cada hora
jobScheduler.schedule('reasignarDuplicadosVencidos', '0 * * * *', async () => {
  console.log('Ejecutando job de reasignación de duplicados vencidos');
  
  const revQueueMgr = container.get<RevisionQueueManager>('RevisionQueueManager');
  
  // 1. Cargar cola de revisión vencida
  const colasVencidas = await colaRepository.findVencidas();
  
  for (const cola of colasVencidas.value) {
    console.log(`Duplicado ${cola.deteccionId} vencido, reasignando`);
    
    // 2. Verificar número de reasignaciones
    if (cola.reasignaciones >= 3) {
      // 3. Escalar a supervisor
      console.log(`Duplicado ${cola.deteccionId} escalado a supervisor`);
      
      await cola.escalarASupervisor();
      
      // 4. Notificar a supervisor
      await notifyService.notificarSupervisor({
        tipo: 'DuplicadoEscalado',
        deteccionId: cola.deteccionId,
        reasignaciones: cola.reasignaciones,
        timestamp: new Date(),
      });
    } else {
      // 5. Reasignar a otro revisor
      const nuevoRevisor = await colaRepository.asignarRevisorRoundRobin();
      
      await cola.reasignar(nuevoRevisor.did);
      
      // 6. Notificar al nuevo revisor
      await notifyService.notificarRevisor({
        tipo: 'DuplicadoReasignado',
        deteccionId: cola.deteccionId,
        revisorDID: nuevoRevisor.did,
        timestamp: new Date(),
      });
      
      console.log(`Duplicado ${cola.deteccionId} reasignado a ${nuevoRevisor.did}`);
    }
    
    // 7. Guardar cambios
    await colaRepository.save(cola);
  }
  
  console.log(`Job completado, ${colasVencidas.value.length} duplicados procesados`);
});
```

### 13.7. Ejemplo 7: Auditoría Ética del ML Model

```typescript
// examples/auditoria-etica.ts
import { MLModel } from '../domain/entities/ml-model.entity';
import { EthicsAuditor } from '../application/services/ethics-auditor.service';

async function ejemploAuditoriaEtica() {
  // 1. Cargar ML Model
  const mlModel = await MLModel.loadActivo(mlModelRepository);
  
  // 2. Cargar Ethics Auditor
  const ethicsAuditor = container.get<EthicsAuditor>('EthicsAuditor');
  
  // 3. Iniciar auditoría ética
  console.log('Iniciando auditoría ética del ML Model');
  
  const auditoria = await ethicsAuditor.auditMLModel(mlModel.id, actor);
  
  if (auditoria.isFailure) {
    console.error('Error en auditoría:', auditoria.error.message);
    return;
  }
  
  const reporte = auditoria.value;
  
  // 4. Verificar resultados
  console.log('Fairness:', reporte.fairness.fairnessScore);
  console.log('Transparency:', reporte.transparency.transparencyScore);
  console.log('Accountability:', reporte.accountability.accountabilityScore);
  
  // 5. Aprobar o rechazar modelo
  if (reporte.cumpleEstándares()) {
    await mlModel.solicitarAprobacionEthics();
    console.log('ML Model aprobado por Ethics Board');
  } else {
    await mlModel.desactivar('No cumple estándares éticos');
    console.log('ML Model desactivado por Ethics Board');
    
    // Notificar a ML Engineer
    await notifyService.alertarMLEngineer({
      tipo: 'MLModelRechazado',
      mlModelId: mlModel.id,
      razones: reporte.razonesRechazo,
      timestamp: new Date(),
    });
  }
  
  // 6. Publicar reporte de transparencia
  await ethicsAuditor.publicarReporteTransparencia(reporte);
  
  console.log('Reporte de transparencia publicado');
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Equino aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 14.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Equino** | `uma.equinos` | Aggregate root table |
| **DeteccionDuplicado** | `uma.detecciones_duplicados` | Entity table |
| **ColaRevisionDuplicados** | `uma.cola_revision_duplicados` | Entity table |
| **RevisionManual** | `uma.revisiones_manuales` | Entity table |
| **MergeIdentidades** | `uma.merges_identidades` | Entity table |
| **Desambiguacion** | `uma.desambiguaciones` | Entity table |
| **MLModel** | `uma.ml_models` | Entity table |
| **MLMetric** | `uma.ml_metrics` | Entity table |
| **ScoreSimilitud** | Embedded en `detecciones_duplicados.score` | Value object column |
| **Features** | `uma.features_ml` (separada por PII) | Value object table |
| **DecisionML** | Embedded en `detecciones_duplicados.decision_ml` | Value object column |
| **DecisionHumana** | Embedded en `revisiones_manuales.decision` | Value object column |
| **Threshold** | `uma.thresholds` | Value object table |
| **MLMetricValue** | Embedded en `ml_metrics.metricas` | Value object column |
| **FeedbackRevisor** | Embedded en `desambiguaciones.feedback` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table |
| **MLEvent** | `uma.ml_events` | Value object table |

### 14.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en tipo+valor, equino_id, estado_verificacion |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deleted_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 14.4. Schema de Base de Datos

```sql
-- Schema completo para UC05
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.detecciones_duplicados (con optimistic locking)
-- - uma.cola_revision_duplicados
-- - uma.revisiones_manuales
-- - uma.merges_identidades
-- - uma.desambiguaciones
-- - uma.ml_models
-- - uma.ml_metrics
-- - uma.thresholds
-- - uma.audit_entries (append-only)

-- Índices críticos:
CREATE UNIQUE INDEX idx_detecciones_equino_origen_comparado 
    ON uma.detecciones_duplicados(equino_origen_id, equino_comparado_id, tipo_identificador) 
    WHERE deleted_at IS NULL;
CREATE INDEX idx_detecciones_estado ON uma.detecciones_duplicados(estado);
CREATE INDEX idx_detecciones_score ON uma.detecciones_duplicados(score_similitud);
CREATE INDEX idx_cola_revision_fecha_limite ON uma.cola_revision_duplicados(fecha_limite_revision);
CREATE INDEX idx_ml_models_estado ON uma.ml_models(estado);
CREATE INDEX idx_ml_models_accuracy ON uma.ml_models(accuracy DESC);
CREATE INDEX idx_ml_metrics_fecha ON uma.ml_metrics(fecha_medicion DESC);

-- Triggers append-only:
CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

-- Row Level Security:
ALTER TABLE uma.detecciones_duplicados ENABLE ROW LEVEL SECURITY;
CREATE POLICY detecciones_tenant_isolation ON uma.detecciones_duplicados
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
| **Domain** | FeedbackRevisor con PII, Publication Firewall |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para features ML |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-512 | AuditEntry.hashSHA512 |
| **Cifrado en reposo** | AES-256-GCM | PostgreSQL TDE |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | KIZUSHIClient |
| **Timestamp** | RFC 3161 | KIZUSHIClient |
| **ZKP para features ML** | Zero-Knowledge Proofs | Features VO |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Mass assignment prevention** | DTOs estrictos + @JsonIgnore | Inyección de campos no permitidos |
| **BOLA prevention** | RLS + tenant validation | Acceso a detecciones de otro tenant |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Append-only enforcement** | Triggers en BD | Modificación de audit trail |
| **Justificación obligatoria** | Validación de longitud | Decisiones sin justificación |
| **KYC para revisores** | HITO integration | Revisores no identificados |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection, ML poisoning |
| **Audit trail** | KIZUSHI WORM | Repudiación |
| **ML Model integrity** | Hash verification | ML poisoning |
| **Ethics Board oversight** | Auditoría periódica | Decisiones no éticas |

---

## 16. Consideraciones Regulatorias y Éticas

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en Código |
|----------|-----------|--------------------------|
| **ISO 11784/11785** | Formato de microchip (15 dígitos + checksum Luhn) | `FeatureExtractor.validateMicrochip()` |
| **UELN Standard** | Formato de UELN (15 caracteres) | `FeatureExtractor.validateUELN()` |
| **SENASA Res. 211/2019** | Validación oficial de microchips | `SENASAClient.validateMicrochip()` |
| **FEI Regulations** | Validación de registros FEI | `FEIClient.validateRegistroFEI()` |
| **W3C DID Core** | Identidad descentralizada | `DIDDefinitivo` VO |
| **RFC 3126** | Long-Term Validation | `FirmaHibrida` con LTV Archive |
| **RFC 3161** | Timestamp | `FirmaHibrida.timestamp` |
| **GDPR Art. 22** | Automated decisions with human oversight | `RevisionManual` obligatoria |
| **GDPR Art. 25** | Privacy by design | ZKP para features ML, Publication Firewall |
| **Ley 14.346** | Trazabilidad completa | `AuditEntry` append-only |
| **ISO 27001 A.12** | Audit trail inmutable | `AuditEntry` con triggers |
| **SOC 2 Type II** | Controles de seguridad | Optimistic locking, append-only |
| **IEEE 7010** | Well-being metrics for AI | 8 principios éticos implementados |
| **NIST AI RMF** | AI risk management | Fallback, circuit breakers, monitoring |

### 16.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Transparencia** | Explicación de score de similitud | `DecisionML.explicabilidad` |
| **Fairness** | Testing de bias por raza, edad, ubicación | `MLMetric.fairnessScore` |
| **Accountability** | Revisor humano como responsable final | `RevisionManual.revisorDID` |
| **Privacy** | ZKP para features ML, PII encryption | `Features` VO con ZKP |
| **Safety** | Fallback a reglas heurísticas si ML falla | `HeuristicRulesService` |
| **Security** | Adversarial testing, input validation | `MLInferenceService` con circuit breaker |
| **Inclusiveness** | Revisión humana obligatoria para casos críticos | `RevisionManual` obligatoria |
| **Reliability** | Métricas de accuracy monitoreadas continuamente | `MLMetricsMonitor` |

### 16.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **ISO 11784/11785: Microchip válido** | FeatureExtractor | Unit test |
| **UELN Standard: UELN válido** | FeatureExtractor | Unit test |
| **SENASA Res. 211/2019: Validación oficial** | SENASAClient | Integration test |
| **FEI Regulations: Validación oficial** | FEIClient | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **GDPR Art. 22: Supervisión humana** | RevisionManual | Ethics audit |
| **GDPR Art. 25: Privacy by design** | Features VO con ZKP | Privacy audit |
| **GDPR Art. 30: ROPA** | AuditEntry, SealingManager | Compliance audit |
| **GDPR Art. 32: Seguridad** | FirmaHibrida, PersistenceManager | Security audit |
| **IEEE 7010: Well-being metrics** | EthicsAuditor | Ethics audit |
| **NIST AI RMF: Risk management** | CircuitBreakerML, HeuristicRulesService | Ethics audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |
| **Ley 14.346: Bienestar animal** | AuditEntry | Legal audit |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **DuplicateDetectionCoordinator** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **FeatureExtractor** | 25ms | 45ms | 50ms | < 50ms |
| **SimilarityCalculator** | 250ms | 450ms | 500ms | < 500ms |
| **MLInferenceService** | 250ms | 450ms | 500ms | < 500ms |
| **MLDecisionMaker** | 50ms | 90ms | 100ms | < 100ms |
| **ThresholdManager** | 50ms | 90ms | 100ms | < 100ms |
| **HeuristicRulesService** | 50ms | 90ms | 100ms | < 100ms |
| **CircuitBreakerML** | 5ms | 8ms | 10ms | < 10ms |
| **RevisionQueueManager** | 100ms | 180ms | 200ms | < 200ms |
| **RevisionCoordinator** | 50ms | 90ms | 100ms | < 100ms |
| **MergeCoordinator** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DesambiguacionCoordinator** | 500ms | 900ms | 1000ms | < 1000ms |
| **FeedbackProcessor** | 250ms | 450ms | 500ms | < 500ms |
| **MLTrainingService** | Variable | Variable | Variable | Variable |
| **MLMetricsMonitor** | 50ms | 90ms | 100ms | < 100ms |
| **EthicsAuditor** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 100ms | 180ms | 200ms | < 200ms |
| **PersistenceManager** | 60ms | 75ms | 80ms | < 80ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 300ms | 450ms | 500ms | < 500ms |
| **StakeholderNotifier** | 300ms | 450ms | 500ms | < 500ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Cache de ML Model** | MLInferenceService | -50% latencia |
| **Cache de features** | FeatureExtractor | -80% latencia |
| **Cálculo de similitud en paralelo** | SimilarityCalculator | -50% latencia |
| **GPU inference** | MLInferenceService | -90% latencia |
| **Batch processing para detección** | DuplicateDetectionCoordinator | -60% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Notificaciones asíncronas** | StakeholderNotifier | No bloquea |
| **Circuit breakers** | MLInferenceService | Previene cascading failures |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **ML Model inference** | Cómputo intensivo | GPU Cluster + caching | ML Engineer |
| **Búsqueda de similares** | Query compleja en BD | Índices optimizados + caching | DBA Lead |
| **Merge atómico** | Transacción compleja | Optimistic locking + retry | Architect |
| **Sellado PQC** | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones múltiples** | Múltiples destinos | Batch notifications | Integration Lead |
| **Feedback loop** | Actualización de dataset | Async + queue | ML Engineer |
| **Auditoría ética** | Proceso humano | Workflow optimizado | Ethics Lead |
| **Revisión manual** | Proceso humano | UI optimizada + capacitación | UX Designer |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Equino** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **DeteccionDuplicado** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **ColaRevisionDuplicados** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **RevisionManual** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **MergeIdentidades** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **Desambiguacion** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **MLModel** | `04_Initial_Domain_Model.md` Sección 7.6 |
| **MLMetric** | `04_Initial_Domain_Model.md` Sección 7.7 |
| **ScoreSimilitud** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **Features** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **DecisionML** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **DecisionHumana** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **Threshold** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **MLMetricValue** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **FeedbackRevisor** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **MLEvent** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **DuplicateDetectionCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **MLInferenceService** | `06_Robustness_Diagram.md` C-006 |
| **FeatureExtractor** | `06_Robustness_Diagram.md` C-007 |
| **SimilarityCalculator** | `06_Robustness_Diagram.md` C-008 |
| **MLDecisionMaker** | `06_Robustness_Diagram.md` C-009 |
| **ConfidenceCalculator** | `06_Robustness_Diagram.md` C-010 |
| **ThresholdManager** | `06_Robustness_Diagram.md` C-011 |
| **HeuristicRulesService** | `06_Robustness_Diagram.md` C-012 |
| **CircuitBreakerML** | `06_Robustness_Diagram.md` C-013 |
| **RevisionQueueManager** | `06_Robustness_Diagram.md` C-014 |
| **RevisionCoordinator** | `06_Robustness_Diagram.md` C-015 |
| **KYCValidator** | `06_Robustness_Diagram.md` C-016 |
| **MergeCoordinator** | `06_Robustness_Diagram.md` C-017 |
| **DesambiguacionCoordinator** | `06_Robustness_Diagram.md` C-018 |
| **FeedbackProcessor** | `06_Robustness_Diagram.md` C-019 |
| **MLTrainingService** | `06_Robustness_Diagram.md` C-020 |
| **MLMetricsMonitor** | `06_Robustness_Diagram.md` C-021 |
| **EthicsAuditor** | `06_Robustness_Diagram.md` C-022 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-023 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-024 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-025 |
| **SealingManager** | `06_Robustness_Diagram.md` C-026 |
| **StakeholderNotifier** | `06_Robustness_Diagram.md` C-027 |
| **ResolutionService** | `06_Robustness_Diagram.md` C-028 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Equino** | `10_UC_Specific_Data_Model.md` (tabla `uma.equinos`) |
| **DeteccionDuplicado** | `10_UC_Specific_Data_Model.md` (tabla `uma.detecciones_duplicados`) |
| **ColaRevisionDuplicados** | `10_UC_Specific_Data_Model.md` (tabla `uma.cola_revision_duplicados`) |
| **RevisionManual** | `10_UC_Specific_Data_Model.md` (tabla `uma.revisiones_manuales`) |
| **MergeIdentidades** | `10_UC_Specific_Data_Model.md` (tabla `uma.merges_identidades`) |
| **Desambiguacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.desambiguaciones`) |
| **MLModel** | `10_UC_Specific_Data_Model.md` (tabla `uma.ml_models`) |
| **MLMetric** | `10_UC_Specific_Data_Model.md` (tabla `uma.ml_metrics`) |
| **ScoreSimilitud** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **Features** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **DecisionML** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **DecisionHumana** | `08_Final_Class_Design.md` (implementación) |
| **Threshold** | `08_Final_Class_Design.md` (implementación) |
| **MLMetricValue** | `08_Final_Class_Design.md` (implementación) |
| **FeedbackRevisor** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (implementación) |
| **MLEvent** | `07_Domain_Events_Contract.md` (eventos) |
| **DuplicateDetectionCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **DuplicadoController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **DuplicadoDetectado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DuplicadoProbableDetectado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DuplicadoResuelto** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **IdentidadesFusionadas** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DesambiguacionCompletada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **MLModelDesactivado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ThresholdAjustado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|-----|--------|------|---------|-------|
| **Equino** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | UMA-05-T-* |
| **DeteccionDuplicado** | RF-001 a RF-006, RF-036 a RF-042 | RNF-001 a RNF-012, RNF-041 | — | BR-UMA-053 a BR-056, BR-083 a BR-088 | POST /v1/duplicados/detectar | DuplicadoDetectado, DuplicadoProbableDetectado | UMA-05-T-I-01 |
| **ColaRevisionDuplicados** | RF-019 a RF-023 | RNF-019 | RE-006 | BR-UMA-066 a BR-UMA-070 | GET /v1/duplicados/cola-revision | — | UMA-05-T-I-02 |
| **RevisionManual** | RF-024 a RF-026 | RNF-041, RNF-046, RNF-057 a RNF-059 | RE-006, RE-007 | BR-UMA-071 a BR-UMA-073 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto | UMA-05-T-I-03 |
| **MergeIdentidades** | RF-027 a RF-032 | RNF-008 | RE-003, RE-009 | BR-UMA-074 a BR-UMA-079 | POST /v1/duplicados/merge | IdentidadesFusionadas | UMA-05-T-I-04 |
| **Desambiguacion** | RF-033 a RF-035 | RNF-008, RNF-027 | RE-005, RE-007 | BR-UMA-080 a BR-UMA-082 | POST /v1/duplicados/desambiguar | DesambiguacionCompletada | UMA-05-T-I-05 |
| **MLModel** | RF-011 a RF-018 | RNF-021 a RNF-028, RNF-045 | RE-001 a RE-020 | BR-UMA-058 a BR-UMA-065 | PUT /v1/duplicados/config/thresholds | MLModelDesactivado, ThresholdAjustado | UMA-05-T-ML-* |
| **MLMetric** | RF-018 | RNF-021 a RNF-028 | RE-004, RE-020 | BR-UMA-065 | GET /v1/duplicados/metrics/ml | — | UMA-05-T-ML-02 |
| **ScoreSimilitud** | RF-003 | RNF-001, RNF-004 | RE-001 | BR-UMA-055 | POST /v1/duplicados/detectar | — | UMA-05-T-U-01 |
| **Features** | RF-003 | RNF-004, RNF-036 | RE-004 | BR-UMA-058 | POST /v1/duplicados/detectar | — | UMA-05-T-ML-02 |
| **DecisionML** | RF-003 | RNF-001, RNF-047 | RE-001, RE-019 | BR-UMA-058 | POST /v1/duplicados/detectar | — | UMA-05-T-ML-03 |
| **DecisionHumana** | RF-024 a RF-026 | RNF-041, RNF-046 | RE-003, RE-006, RE-007 | BR-UMA-071 a BR-UMA-073 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto | UMA-05-T-I-03 |
| **Threshold** | RF-010, RF-013, RF-014 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | PUT /v1/duplicados/config/thresholds | ThresholdAjustado | UMA-05-T-AD-01 |
| **MLMetricValue** | RF-018 | RNF-021 a RNF-028 | RE-001 a RE-020 | BR-UMA-065 | GET /v1/duplicados/metrics/ml | — | UMA-05-T-ML-02 |
| **FeedbackRevisor** | RF-015, RF-035 | RNF-027 | RE-005, RE-008 | BR-UMA-062, BR-082 | POST /v1/duplicados/feedback | — | UMA-05-T-ML-04 |
| **AuditEntry** | RF-036 a RF-042 | RNF-041, RNF-081, RNF-082 | RE-003, RE-009 | BR-UMA-083 a BR-UMA-088 | GET /v1/duplicados/audit-trail | — | UMA-05-T-I-06 |
| **MLEvent** | RF-016 | RNF-021 | RE-013 | BR-UMA-063 | — | Todos los eventos ML | UMA-05-T-ML-05 |
| **DuplicateDetectionCoordinator** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | UMA-05-T-I-01 |
| **MLInferenceService** | RF-003, RF-004, RF-011 | RNF-004, RNF-005, RNF-018 | RE-001, RE-019 | BR-UMA-058 | ML Model Service gRPC | — | UMA-05-T-ML-03 |
| **FeatureExtractor** | RF-003 | RNF-004 | RE-004 | BR-UMA-058 | SENASA, Stud Book, FEI | — | UMA-05-T-ML-04 |
| **SimilarityCalculator** | RF-004 | RNF-004 | RE-001 | BR-UMA-055 | ML Model Service gRPC | — | UMA-05-T-U-02 |
| **MLDecisionMaker** | RF-003 | RNF-001 | RE-001, RE-019 | BR-UMA-055 | — | — | UMA-05-T-ML-05 |
| **ConfidenceCalculator** | RF-003 | RNF-001 | RE-001 | BR-UMA-055 | — | — | UMA-05-T-U-03 |
| **ThresholdManager** | RF-010, RF-013, RF-014 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | PUT /v1/duplicados/config/thresholds | ThresholdAjustado | UMA-05-T-AD-01 |
| **HeuristicRulesService** | RF-017 | RNF-017 | — | BR-UMA-064 | — | — | UMA-05-T-ML-06 |
| **CircuitBreakerML** | RF-018 | RNF-018 | — | BR-UMA-065 | — | — | UMA-05-T-ML-07 |
| **RevisionQueueManager** | RF-019, RF-020, RF-021, RF-022, RF-023 | RNF-019 | RE-006 | BR-UMA-066 a BR-UMA-070 | GET /v1/duplicados/cola-revision | — | UMA-05-T-I-03 |
| **RevisionCoordinator** | RF-024, RF-025, RF-026 | RNF-057, RNF-058, RNF-059 | RE-006, RE-007 | BR-UMA-071 a BR-UMA-073 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto | UMA-05-T-I-04 |
| **KYCValidator** | RF-020 | RNF-046 | RE-006 | BR-UMA-067 | HITO | — | UMA-05-T-S-03 |
| **MergeCoordinator** | RF-027 a RF-032 | RNF-008 | RE-003, RE-009 | BR-UMA-074 a BR-079 | POST /v1/duplicados/merge | IdentidadesFusionadas | UMA-05-T-I-05 |
| **DesambiguacionCoordinator** | RF-033 a RF-035 | RNF-008, RNF-027 | RE-005, RE-007 | BR-UMA-080 a BR-082 | POST /v1/duplicados/desambiguar | DesambiguacionCompletada | UMA-05-T-I-06 |
| **FeedbackProcessor** | RF-015, RF-035 | RNF-027 | RE-005, RE-008 | BR-UMA-062, BR-082 | POST /v1/duplicados/feedback | — | UMA-05-T-ML-08 |
| **MLTrainingService** | RF-016 | RNF-021 a RNF-028 | RE-005, RE-014, RE-015 | BR-UMA-063 | — | — | UMA-05-T-ML-09 |
| **MLMetricsMonitor** | RF-018 | RNF-021 a RNF-028 | RE-004, RE-020 | BR-UMA-065 | GET /v1/duplicados/metrics/ml | — | UMA-05-T-ML-10 |
| **EthicsAuditor** | RF-016 | RNF-047 a RNF-056 | RE-002, RE-003, RE-009, RE-011, RE-012, RE-013 | BR-UMA-100 | Ethics Board API | — | UMA-05-T-ETH-02 |
| **AuditTrailManager** | RF-036 a RF-042 | RNF-041, RNF-081, RNF-082 | RE-003, RE-009 | BR-UMA-083 a BR-088 | GET /v1/duplicados/audit-trail | — | UMA-05-T-I-07 |
| **PersistenceManager** | RF-032 | RNF-008 | — | — | — | — | UMA-05-T-I-08 |
| **EventPublisher** | RF-043 a RF-053 | RNF-051 | — | — | Kafka | Todos | UMA-05-T-I-11 |
| **SealingManager** | RF-042 | RNF-081, RNF-082 | — | BR-UMA-088 | KIZUSHI | EventSealed | UMA-05-T-I-12 |
| **StakeholderNotifier** | RF-054 a RF-059 | RNF-019 | RE-010 | BR-UMA-089 a BR-093 | NOTIFY, SENASA, Stud Book, FEI, UMA-01/02/03/04 | — | UMA-05-T-I-13 |
| **ResolutionService** | RF-027 a RF-035 | RNF-008 | RE-003, RE-005, RE-007, RE-009 | BR-UMA-074 a BR-082 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada | UMA-05-T-I-12 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-UC05-001: DeteccionDuplicado como Entity Principal con Dos Niveles

- **Estado**: ✅ Accepted
- **Contexto:** UC05 requiere detección de duplicados en dos niveles: exacto (score > 0.95) con bloqueo automático, y probable (score 0.80-0.95) con revisión manual.
- **Decisión:** Modelar DeteccionDuplicado como entity con métodos para clasificar en dos niveles.
- **Consecuencias:**
  - ✅ Bloqueo automático de duplicados ciertos
  - ✅ Revisión humana de casos ambiguos
  - ✅ Audit trail completo
  - ⚠️ Complejidad de validaciones de seguridad
  - ⚠️ Requiere justificación para operaciones críticas
  - ⚠️ Necesita proceso formal de revisión

### 19.2. ADR-CD-UC05-002: MLModel como Entity Propia con Versionado

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model es un componente crítico que requiere versionado, métricas y feedback loop.
- **Decisión:** Modelar MLModel como entity separada con versionado semver, métricas de accuracy y aprobación del Ethics Board.
- **Consecuencias:**
  - ✅ Versionado explícito de modelos
  - ✅ Métricas de accuracy monitoreadas
  - ✅ Feedback loop para mejora continua
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Requiere approval del Ethics Board
  - ⚠️ Necesita monitoreo continuo

### 19.3. ADR-CD-UC05-003: Managers Separados para Cada Operación de Resolución

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de resolución (merge, desambiguación, feedback) tienen responsabilidades y validaciones distintas.
- **Decisión:** Modelar cada operación de resolución como un Manager separado (MergeCoordinator, DesambiguacionCoordinator, FeedbackProcessor).
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 19.4. ADR-CD-UC05-004: RevisionQueueManager y RevisionCoordinator Separados

- **Estado**: ✅ Accepted
- **Contexto:** La revisión manual tiene dos fases: asignación en cola y ejecución de la revisión.
- **Decisión:** Modelar RevisionQueueManager (asignación) y RevisionCoordinator (ejecución) como services separados.
- **Consecuencias:**
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de revisión
  - ✅ Audit trail separado para cada fase
  - ⚠️ Dos services que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita timeout handling

### 19.5. ADR-CD-UC05-005: EthicsAuditor como Service Dedicado para Supervisión Ética

- **Estado**: ✅ Accepted
- **Contexto:** El uso de ML para detección de duplicados requiere supervisión ética con auditoría periódica.
- **Decisión:** Modelar EthicsAuditor como service separado con responsabilidad exclusiva de auditoría ética.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento ético garantizado
  - ✅ Transparencia y accountability
  - ⚠️ Requiere Ethics Board activo
  - ⚠️ Tiempo de aprobación
  - ⚠️ Costo de supervisión

### 19.6. ADR-CD-UC05-006: Circuit Breaker con Estado en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de ML Model y GPU Cluster pueden fallar repetidamente, causando cascading failures.
- **Decisión:** Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para ML Model y GPU Cluster.
- **Consecuencias:**
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 19.7. ADR-CD-UC05-007: HeuristicRulesService como Fallback Graceful

- **Estado**: ✅ Accepted
- **Contexto:** Cuando ML Model falla, el sistema debe continuar con reglas heurísticas sin bloquear la detección.
- **Decisión:** Implementar HeuristicRulesService como fallback graceful cuando ML Model no está disponible.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando ML disponible
  - ✅ Resiliencia ante fallos de ML
  - ✅ Detección no bloqueada
  - ⚠️ Menor accuracy que ML
  - ⚠️ Requiere mantenimiento de reglas heurísticas
  - ⚠️ Necesita monitoreo de uso de fallback

### 19.8. ADR-CD-UC05-008: FeedbackProcessor con MLTrainingService para Feedback Loop

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model necesita mejorar continuamente con feedback de revisores humanos.
- **Decisión:** Modelar FeedbackProcessor y MLTrainingService como services separados con responsabilidad exclusiva de feedback loop.
- **Consecuencias:**
  - ✅ ML Model mejora continuamente
  - ✅ Reducción de falsos positivos/negativos
  - ✅ Adaptación a casos específicos
  - ⚠️ Requiere versionado de modelos
  - ⚠️ Necesita validación de feedback
  - ⚠️ Riesgo de overfitting

### 19.9. ADR-CD-UC05-009: AuditTrailManager como Service Dedicado para Audit Trail Inmutable

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser trazables e inmutables para compliance regulatorio y ético.
- **Decisión:** Modelar AuditTrailManager como service separado con responsabilidad exclusiva de gestión de audit trail inmutable.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2, IEEE 7010
  - ✅ Trazabilidad legal y ética
  - ⚠️ Storage adicional para audit trail
  - ⚠️ Complejidad de queries de audit trail
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 19.10. ADR-CD-UC05-010: Unit of Work Pattern para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La detección y resolución de duplicados requiere actualizar múltiples tablas (detecciones, cola, revisiones, merges, desambiguaciones, ML metrics) de forma atómica.
- **Decisión:** Implementar Unit of Work pattern con transacción ACID que agrupe todas las operaciones.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático si falla
  - ✅ Sin estados intermedios inválidos
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-UC05-001** | ML Model tiene accuracy < 0.95 | 3 | 5 | 15 | Testing exhaustivo + fallback a reglas | ML Engineer |
| **RISK-CD-UC05-002** | ML Model tiene bias | 2 | 5 | 10 | Fairness testing + Ethics Board review | ML Engineer + Ethics |
| **RISK-CD-UC05-003** | ML poisoning attack | 2 | 5 | 10 | Adversarial testing + input validation | Security Lead |
| **RISK-CD-UC05-004** | Falsos positivos altos | 3 | 4 | 12 | Ajuste de thresholds + revisión humana | ML Engineer |
| **RISK-CD-UC05-005** | Falsos negativos altos | 3 | 4 | 12 | Ajuste de thresholds + detección secundaria | ML Engineer |
| **RISK-CD-UC05-006** | ML Model no disponible | 3 | 4 | 12 | Fallback a reglas heurísticas | SRE Lead |
| **RISK-CD-UC05-007** | Revisores humanos no disponibles | 3 | 3 | 9 | Reasignación automática + escalado | Operations Lead |
| **RISK-CD-UC05-008** | Merge falla por inconsistencia | 2 | 5 | 10 | Validación previa + rollback automático | Architect |
| **RISK-CD-UC05-009** | Audit trail se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-CD-UC05-010** | Ethics Board no aprueba modelo | 2 | 5 | 10 | Revisión temprana + documentación completa | Ethics Lead |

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
| **TOTAL** | **10 semanas** | UC05 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD operations validadas (detectar, resolver, merge, desambiguar, feedback)
- [ ] Validación regulatoria validada (ISO 11784/11785, UELN, SENASA, FEI)
- [ ] Fallback graceful validado
- [ ] Revisión manual validada (GDPR Art. 22)
- [ ] Merge atómico validado
- [ ] Desambiguación validada
- [ ] Feedback loop validado
- [ ] Circuit breakers validados
- [ ] Audit trail append-only validado
- [ ] Optimistic locking validado
- [ ] Performance targets cumplidos (p95 < 2500ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
- [ ] Regulatory audit pasado (ISO 11784/11785, UELN, SENASA, FEI, GDPR, Ley 14.346)
- [ ] **Ethics audit pasado (IEEE 7010, NIST AI RMF, GDPR Art. 22)**
- [ ] Accessibility audit pasado (WCAG 2.1 AA)
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Code review aprobado por 2+ reviewers
- [ ] UAT con 10 santuarios beta completado
- [ ] **UAT con Ethics Board completado**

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
| `01_Requirements_Specification.md` (UMA-05) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-05) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-05) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-05) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-05) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-05) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-05) | C4, event storming |
| `10_UC_Specific_Data_Model.md` (UMA-05) | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` (UMA-05) | Tests de clases |
| `14_Traceability_Matrix.md` (UMA-05) | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en FirmaHibrida |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad en FeedbackRevisor |
| `Coding_Standards.md` (E) | Estándares de código |
| `API_Design_Standards.md` (E) | Estándares de APIs |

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
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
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
| **ML Frameworks** | TensorFlow, PyTorch | ML Model implementation |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Final Class Design con ~100 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 20+ patrones de diseño aplicados, 10 ADRs, 10 riesgos, roadmap de implementación y referencias cruzadas completas |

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
- **Anexo R:** IEEE 7010 Standard (Well-being Metrics for AI)
- **Anexo S:** NIST AI RMF (AI Risk Management Framework)
- **Anexo T:** GDPR Art. 22 - Automated Decision-Making
- **Anexo U:** ISO 11784/11785 - Microchips de Animales
- **Anexo V:** UELN Standard (WAHO)
- **Anexo W:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo X:** FEI Regulations
- **Anexo Y:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Z:** GDPR - Protección de Datos
- **Anexo AA:** ISO 27001 - Gestión de Seguridad
- **Anexo AB:** SOC 2 Type II - Controles de Seguridad
- **Anexo AC:** ML Model Card Template
- **Anexo AD:** Fairness Testing Protocol
- **Anexo AE:** Ethics Board Review Checklist
- **Anexo AF:** Feedback Loop Design
- **Anexo AG:** Circuit Breaker Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-05. Acceso obligatorio para Domain Architects, Tech Leads, ML Engineers, Ethics Board, Legal Counsel y Senior Developers.</i>
</div>