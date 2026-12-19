# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, QA Leads, Legal Counsel, Compliance Officers y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, GDPR Art. 25  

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
- [16. Consideraciones Regulatorias](#16-consideraciones-regulatorias)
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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs de creación (UMA-01, UMA-02) y regularización (UMA-03), este UC se centra en una **operación CRUD completa** sobre identificadores ya existentes, con particularidades críticas:

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular, re-verificar, consultar)
- **Validación regulatoria multi-organismo** (SENASA, Stud Book, FEI) con fallback graceful
- **Re-verificación periódica** automática cada 12 meses con job scheduler
- **Desvinculación segura** con restricciones estrictas y justificación obligatoria
- **Historial inmutable** (append-only) de todos los cambios
- **Optimistic locking** con campo `version` para prevenir race conditions
- **Integración con UMA-05** para detección de duplicados fuzzy
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para la gestión CRUD de identificadores
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface)
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service, Specification)
4. **Aplicar principios SOLID** (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion)
5. **Aplicar patrones GRASP** (Information Expert, Creator, Controller, Low Coupling, High Cohesion)
6. **Documentar relaciones** entre clases (asociación, agregación, composición, dependencia, herencia)
7. **Especificar invariantes** y reglas de negocio en código
8. **Servir como blueprint** para la implementación
9. **Facilitar trazabilidad** desde requisitos hasta código
10. **Permitir testing** unitario y de integración
11. **Garantizar compliance regulatorio** (ISO 11784/11785, UELN, SENASA, FEI, GDPR)
12. **Modelar CRUD completo** con managers específicos por operación

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con gestión CRUD de identificadores)
- ✅ **6 Entities**: Identificador, HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion, Equino
- ✅ **10 Value Objects**: TipoIdentificador, EstadoVerificacion, Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, JustificacionDesvinculacion, FirmaHibrida, AtributoVersionado
- ✅ **5 Domain Events**: IdentificadorVinculado, IdentificadorVerificado, IdentificadorActualizado, IdentificadorDesvinculado, IdentificadorReVerificado
- ✅ **2 Repository Interfaces**: IdentificadorRepository, HistorialRepository
- ✅ **26 Application Services**: IdentifierManagementCoordinator, Validators, Managers, etc.
- ✅ **3 Factories**: IdentificadorFactory, HistorialFactory, OrganismoFactory
- ✅ **4 Specifications**: FormatoValido, UnicidadGlobal, DesvinculacionSegura, JustificacionSuficiente
- ✅ **4 DTOs**: VincularIdentificadorCommand, ActualizarIdentificadorCommand, IdentificadorResponse, HistorialResponse
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, RegulatoryException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase clave con validaciones, invariantes y manejo de errores
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing, Strategy, Circuit Breaker, Optimistic Locking, Append-Only)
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
| `04_Initial_Domain_Model.md` (UMA-04) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-04) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-04) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-04) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-04) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_UC_Specific_Data_Model.md` (UMA-04) | **Complementa**: modelo de datos |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC04 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla CRUD de identificadores) |
| **Entity** | Identificador, HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion |
| **Value Object** | TipoIdentificador, EstadoVerificacion, Microchip, UELN, etc. |
| **Domain Event** | IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado |
| **Repository** | IdentificadorRepository, HistorialRepository (interfaces) |
| **Factory** | IdentificadorFactory, HistorialFactory, OrganismoFactory |
| **Service (Domain)** | FormatValidator, JustificationValidator (lógica de dominio) |
| **Service (Application)** | IdentifierManagementCoordinator, LinkingManager, VerifyingManager, etc. |
| **Specification** | FormatoValido, UnicidadGlobal, DesvinculacionSegura, JustificacionSuficiente |
| **Strategy** | Validadores específicos por tipo de identificador |
| **Circuit Breaker** | SENASAValidator, StudBookValidator, FEIValidator |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Equino, Identificador, VOs, Events |
| **Application** | Casos de uso, orquestación | IdentifierManagementCoordinator, Managers, Validators |
| **Infrastructure** | Persistencia, integración | PostgreSQLRepository, SENASAClient, KIZUSHIClient |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (LinkingManager solo vincula, UnlinkingManager solo desvincula) |
| **Open/Closed** | Extensible por herencia (FormatValidator con estrategias por tipo), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los validators implementan IValidator) |
| **Interface Segregation** | Interfaces pequeñas y específicas (IRegulatoryValidator, ILegalHoldResolver) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | Identificador conoce sus estados y transiciones |
| **Creator** | IdentificadorFactory crea Identificadores |
| **Controller** | IdentifierManagementCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | IdentificadorFactory.create(), HistorialFactory.create() |
| **Repository** | IdentificadorRepository, HistorialRepository |
| **Specification** | FormatoValido, UnicidadGlobal, DesvinculacionSegura |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validadores específicos por tipo de identificador |
| **Builder** | IdentificadorBuilder |
| **Adapter** | Infrastructure adapters (SENASAClient, StudBookClient) |
| **Chain of Responsibility** | Validation chain (Format → Uniqueness → Regulatory) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | SENASAValidator, StudBookValidator, FEIValidator |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | HistorialIdentificadores con triggers de prevención |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 14 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `Microchip.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en Identificador |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **CRUD Separation** | Managers separados por operación CRUD | LinkingManager, VerifyingManager, etc. |
| **CD14** | **Regulatory Compliance** | Validaciones regulatorias encapsuladas | SENASAValidator, StudBookValidator, FEIValidator |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Equino` |
| **Entity** | Sustantivo singular | `Identificador`, `HistorialIdentificadores` |
| **Value Object** | Sustantivo singular | `TipoIdentificador`, `EstadoVerificacion` |
| **Domain Event** | Sustantivo + verbo en pasado | `IdentificadorVinculado` |
| **Repository** | Entidad + "Repository" | `IdentificadorRepository` |
| **Factory** | Entidad + "Factory" | `IdentificadorFactory` |
| **Service (App)** | Responsabilidad + "Service/Manager" | `LinkingManager`, `VerifyingManager` |
| **Service (Domain)** | Entidad + "Service/Validator" | `FormatValidator`, `JustificationValidator` |
| **Specification** | Concepto + "Specification" | `FormatoValidoSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `VincularIdentificadorCommand` |
| **Exception** | Concepto + "Exception" | `FormatoInvalidoException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC04_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura por Capas — UC04 (疾風)

package "🖥️ Interface Layer" as InterfaceLayer {
    rectangle "REST Controller\n(CRUD identificadores)" as Controller
    rectangle "WebForm Adapter" as WebAdapter
    rectangle "Job Scheduler Adapter" as SchedulerAdapter
}

package "📦 Application Layer" as AppLayer {
    rectangle "IdentifierManagement\nCoordinator" as Coord
    rectangle "AuthenticationValidator" as AuthVal
    rectangle "AuthorizationValidator" as AuthzVal
    rectangle "OwnerValidator" as OwnerVal
    rectangle "EquinoValidator" as EquinoVal
    rectangle "LegalHoldValidator" as LegalHoldVal
    rectangle "FormatValidator" as FormatVal
    rectangle "MicrochipValidator" as MicrochipVal
    rectangle "UELNValidator" as UELNVal
    rectangle "SENASAValidator" as SENASAVal
    rectangle "StudBookValidator" as StudBookVal
    rectangle "FEIValidator" as FEIVal
    rectangle "UniquenessChecker" as UniqCheck
    rectangle "DuplicateDetector" as DupDetect
    rectangle "LinkingManager" as LinkMgr
    rectangle "VerifyingManager" as VerifyMgr
    rectangle "UpdatingManager" as UpdateMgr
    rectangle "UnlinkingManager" as UnlinkMgr
    rectangle "ReVerifyingManager" as ReVerifyMgr
    rectangle "HistoryManager" as HistMgr
    rectangle "PersistenceManager" as PersistMgr
    rectangle "EventPublisher" as EventPub
    rectangle "SealingManager" as SealMgr
    rectangle "StakeholderNotifier" as StakeholderNotif
    rectangle "JustificationValidator" as JustifVal
    rectangle "VersionManager" as VersionMgr
}

package "🎯 Domain Layer" as DomainLayer {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Identificador" as Identif
    rectangle "HistorialIdentificadores" as Historial
    rectangle "OrganismoCertificador" as Organismo
    rectangle "AlertaReVerificacion" as Alerta
    rectangle "SolicitudReVerificacion" as Solicitud
    rectangle "TipoIdentificador, EstadoVerificacion\nMicrochip, UELN, RegistroSENASA\nRegistroFEI, RegistroStudBook\nJustificacionDesvinculacion, FirmaHibrida\nAtributoVersionado" as VOs
    rectangle "IdentificadorVinculado, Verificado\nActualizado, Desvinculado\nReVerificado" as Events
    rectangle "IdentificadorRepository\nHistorialRepository\n(Ports)" as RepoPorts
}

package "⚙️ Infrastructure Layer" as InfraLayer {
    rectangle "PostgreSQLRepository\n(Adapter)" as PgRepo
    rectangle "KafkaPublisher\n(Adapter)" as KafkaPub
    rectangle "KIZUSHIClient\n(Adapter)" as KizushiClient
    rectangle "SHUGOClient\n(Adapter)" as ShugoClient
    rectangle "HITOClient\n(Adapter)" as HitoClient
    rectangle "NOTIFYClient\n(Adapter)" as NotifyClient
    rectangle "OMOTEClient\n(Adapter)" as OmoteClient
    rectangle "SENASAClient\n(Adapter)" as SenasaClient
    rectangle "StudBookClient\n(Adapter)" as StudBookClient
    rectangle "FEIClient\n(Adapter)" as FeiClient
    rectangle "UMA05Client\n(Adapter)" as Uma05Client
    rectangle "JobScheduler\n(Adapter)" as JobScheduler
}

Controller --> Coord : "uses"
WebAdapter --> Coord : "uses"
SchedulerAdapter --> ReVerifyMgr : "uses"

Coord --> AuthVal : "uses"
Coord --> AuthzVal : "uses"
Coord --> OwnerVal : "uses"
Coord --> EquinoVal : "uses"
Coord --> LegalHoldVal : "uses"
Coord --> FormatVal : "uses"
Coord --> UniqCheck : "uses"
Coord --> DupDetect : "uses"
Coord --> LinkMgr : "uses"
Coord --> VerifyMgr : "uses"
Coord --> UpdateMgr : "uses"
Coord --> UnlinkMgr : "uses"
Coord --> ReVerifyMgr : "uses"
Coord --> HistMgr : "uses"
Coord --> PersistMgr : "uses"
Coord --> EventPub : "uses"
Coord --> SealMgr : "uses"
Coord --> StakeholderNotif : "uses"

FormatVal --> MicrochipVal : "uses"
FormatVal --> UELNVal : "uses"
VerifyMgr --> SENASAVal : "uses"
VerifyMgr --> StudBookVal : "uses"
VerifyMgr --> FEIVal : "uses"
ReVerifyMgr --> SENASAVal : "uses"
ReVerifyMgr --> StudBookVal : "uses"
ReVerifyMgr --> FEIVal : "uses"
UnlinkMgr --> JustifVal : "uses"
LinkMgr --> VersionMgr : "uses"
UpdateMgr --> VersionMgr : "uses"
UnlinkMgr --> VersionMgr : "uses"

PersistMgr --> RepoPorts : "uses (port)"
EventPub --> Events : "publishes"
SealMgr --> KizushiClient : "uses"

RepoPorts <|.. PgRepo : "implements"
EventPub <|.. KafkaPub : "implements"
SENASAVal --> SenasaClient : "uses"
StudBookVal --> StudBookClient : "uses"
FEIVal --> FeiClient : "uses"
DupDetect --> Uma05Client : "uses"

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
@startuml UC04_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam classAttributeIconSize 0

title Diseño Final de Clases — UC04: Gestionar Identificadores (疾風)

package "🎯 Domain Layer" {
    
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - nombre: string
        - estadoVital: EstadoVital
        - tenantId: UUID
        - version: number
        - identificadores: Identificador[]
        - historialIdentificadores: HistorialIdentificadores[]
        - organismosCertificadores: OrganismoCertificador[]
        - alertasReVerificacion: AlertaReVerificacion[]
        - solicitudesReVerificacion: SolicitudReVerificacion[]
        + static load(id: UUID, repo: EquinoRepository): Result<Equino, Error>
        + vincularIdentificador(command: VincularIdentificadorCommand): Result<Identificador, Error>
        + verificarIdentificador(id: UUID, organismo: Organismo): Result<void, Error>
        + actualizarIdentificador(id: UUID, command: ActualizarIdentificadorCommand): Result<void, Error>
        + desvincularIdentificador(id: UUID, justificacion: JustificacionDesvinculacion): Result<void, Error>
        + solicitarReVerificacion(id: UUID, tipo: TipoSolicitud): Result<SolicitudReVerificacion, Error>
        + procesarReVerificacion(id: UUID, resultado: ResultadoReVerificacion): Result<void, Error>
        + consultarHistorial(filtros: FiltrosHistorial): Result<HistorialIdentificadores[], Error>
        + getEventos(): DomainEvent[]
        + clearEventos(): void
    }
    
    class Identificador <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - tipo: TipoIdentificador
        - valor: string
        - estadoVerificacion: EstadoVerificacion
        - organismoCertificador: OrganismoCertificador?
        - fechaVinculacion: DateTime
        - fechaVerificacion: DateTime?
        - fechaProximaReVerificacion: DateTime?
        - esPrincipal: boolean
        - metadata: JSONB?
        - version: number
        - activo: boolean
        - deletedAt: DateTime?
        + static crear(command: VincularIdentificadorCommand): Result<Identificador, Error>
        + verificar(organismo: Organismo): Result<void, Error>
        + actualizar(command: ActualizarIdentificadorCommand): Result<void, Error>
        + desvincular(justificacion: JustificacionDesvinculacion): Result<void, Error>
        + esVerificado(): boolean
        + estaPendiente(): boolean
        + haFallado(): boolean
        + requiereReVerificacion(): boolean
    }
    
    class HistorialIdentificadores <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - identificadorId: UUID
        - tipoCambio: TipoCambioHistorialEnum
        - datosAnteriores: JSONB?
        - datosNuevos: JSONB
        - justificacion: string?
        - actorDID: DID
        - fechaCambio: DateTime
        - firmaPQC: FirmaHibrida
        + static crear(tipoCambio: TipoCambio, datosAnteriores, datosNuevos, justificacion): Result<HistorialIdentificadores, Error>
        + esInmutable(): boolean
    }
    
    class OrganismoCertificador <<Entity>> {
        - id: UUID
        - nombre: string
        - tipo: OrganismoCertificadorEnum
        - pais: string
        - apiEndpoint: string?
        - apiVersion: string?
        - activo: boolean
        - fechaUltimaVerificacion: DateTime?
        + static crear(nombre: string, tipo: OrganismoCertificadorEnum): Result<OrganismoCertificador, Error>
        + verificarIdentificador(valor: string): Promise<Result<VerificacionResponse, Error>>
        + estaDisponible(): boolean
    }
    
    class AlertaReVerificacion <<Entity>> {
        - id: UUID
        - identificadorId: UUID
        - equinoId: UUID
        - fechaProgramada: DateTime
        - fechaEjecucion: DateTime?
        - estado: EstadoAlertaEnum
        - resultado: ResultadoReVerificacionEnum?
        - reintentos: number
        + static crear(identificadorId: UUID, fechaProgramada: DateTime): Result<AlertaReVerificacion, Error>
        + ejecutar(): Result<void, Error>
        + reprogramar(nuevaFecha: DateTime): Result<void, Error>
        + cancelar(): Result<void, Error>
    }
    
    class SolicitudReVerificacion <<Entity>> {
        - id: UUID
        - identificadorId: UUID
        - equinoId: UUID
        - tipo: TipoSolicitudReVerificacionEnum
        - actorDID: DID
        - fechaSolicitud: DateTime
        - fechaProcesamiento: DateTime?
        - estado: EstadoSolicitudEnum
        - resultado: ResultadoReVerificacionEnum?
        + static crear(identificadorId: UUID, tipo: TipoSolicitud, actorDID: DID): Result<SolicitudReVerificacion, Error>
        + procesar(resultado: ResultadoReVerificacion): Result<void, Error>
    }
    
    class TipoIdentificador <<Value Object>> {
        - valor: TipoIdentificadorEnum
        + static crear(valor: TipoIdentificadorEnum): Result<TipoIdentificador, Error>
        + validar(): boolean
        + getFormatoRegex(): string
        + getValidadorEspecifico(): Validator
    }
    
    class EstadoVerificacion <<Value Object>> {
        - valor: EstadoVerificacionEnum
        - fechaCambio: DateTime
        - razon: string?
        + static crear(valor: EstadoVerificacionEnum): Result<EstadoVerificacion, Error>
        + esVerificado(): boolean
        + esPendiente(): boolean
        + haFallado(): boolean
        + transicionesPermitidas(): EstadoVerificacionEnum[]
        + esTransicionValida(nuevo: EstadoVerificacion): boolean
    }
    
    class Microchip <<Value Object>> {
        - numero: string
        + static crear(numero: string): Result<Microchip, Error>
        + validar(): boolean
        + validarChecksumLuhn(): boolean
        + getCodigoPais(): string
        + getCodigoFabricante(): string
        + getNumeroSerial(): string
    }
    
    class UELN <<Value Object>> {
        - codigo: string
        + static crear(codigo: string): Result<UELN, Error>
        + validar(): boolean
        + getCodigoPais(): string
        + getCodigoRaza(): string
        + getNumeroSerial(): string
    }
    
    class RegistroSENASA <<Value Object>> {
        - numero: string
        + static crear(numero: string): Result<RegistroSENASA, Error>
        + validar(): boolean
    }
    
    class RegistroFEI <<Value Object>> {
        - numero: string
        + static crear(numero: string): Result<RegistroFEI, Error>
        + validar(): boolean
    }
    
    class RegistroStudBook <<Value Object>> {
        - numero: string
        - studBook: string
        + static crear(numero: string, studBook: string): Result<RegistroStudBook, Error>
        + validar(): boolean
    }
    
    class JustificacionDesvinculacion <<Value Object>> {
        - texto: string
        - actorDID: DID
        - fecha: DateTime
        + static crear(texto: string, actorDID: DID): Result<JustificacionDesvinculacion, Error>
        + validar(): boolean
        + tieneLongitudMinima(): boolean
    }
    
    class FirmaHibrida <<Value Object>> {
        - clasica: string
        - pqc: string
        - timestamp: DateTime
        - ltvArchiveRef: string
        + validar(): boolean
    }
    
    class AtributoVersionado <<Value Object>> {
        - nombre: string
        - valor: any
        - version: number
        - fechaCambio: DateTime
        - actorDID: DID
        - justificacion: string
    }
    
    class IdentificadorVinculado <<Domain Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoIdentificador
        + valor: string
        + organismoCertificador: OrganismoCertificador?
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorVerificado <<Domain Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + organismo: OrganismoCertificador
        + fechaVerificacion: DateTime
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorActualizado <<Domain Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + camposActualizados: string[]
        + datosAnteriores: JSONB
        + datosNuevos: JSONB
        + justificacion: string
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorDesvinculado <<Domain Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoIdentificador
        + valor: string
        + justificacion: JustificacionDesvinculacion
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorReVerificado <<Domain Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoSolicitud
        + resultado: ResultadoReVerificacion
        + fechaReVerificacion: DateTime
        + actorDID: DID
        + timestamp: DateTime
    }
    
    interface IdentificadorRepository <<Port>> {
        + save(identificador: Identificador): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Identificador, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<Identificador[], Error>>
        + findByTipoYValor(tipo: TipoIdentificador, valor: string): Promise<Result<Identificador?, Error>>
        + findAllConReVerificacionVencida(): Promise<Result<Identificador[], Error>>
        + softDelete(id: UUID): Promise<Result<void, Error>>
    }
    
    interface HistorialRepository <<Port>> {
        + save(historial: HistorialIdentificadores): Promise<Result<void, Error>>
        + findByEquinoId(equinoId: UUID, filtros: FiltrosHistorial): Promise<Result<HistorialIdentificadores[], Error>>
        + findByIdentificadorId(identificadorId: UUID): Promise<Result<HistorialIdentificadores[], Error>>
    }
    
    interface IRegulatoryValidator <<Port>> {
        + validateMicrochip(microchip: Microchip): Promise<Result<VerificacionResponse, Error>>
        + validateUELN(ueln: UELN): Promise<Result<VerificacionResponse, Error>>
        + validateRegistroFEI(registro: RegistroFEI): Promise<Result<VerificacionResponse, Error>>
    }
    
    interface ILegalHoldResolver <<Port>> {
        + isDenunciaArchived(denunciaId: UUID): Promise<Result<boolean, Error>>
        + deactivateLegalHold(equinoId: UUID): Promise<Result<void, Error>>
    }
}

package "📦 Application Layer" {
    
    class IdentifierManagementCoordinator {
        - equinoRepo: EquinoRepository
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - ownerVal: OwnerValidator
        - equinoVal: EquinoValidator
        - legalHoldVal: LegalHoldValidator
        - formatVal: FormatValidator
        - uniqCheck: UniquenessChecker
        - dupDetect: DuplicateDetector
        - linkMgr: LinkingManager
        - verifyMgr: VerifyingManager
        - updateMgr: UpdatingManager
        - unlinkMgr: UnlinkingManager
        - reVerifyMgr: ReVerifyingManager
        - histMgr: HistoryManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealMgr: SealingManager
        - stakeholderNotif: StakeholderNotifier
        - uow: UnitOfWork
        + vincularIdentificador(equinoId: UUID, command: VincularIdentificadorCommand, actor: ActorContext): Promise<Result<IdentificadorResponse, Error>>
        + verificarIdentificador(equinoId: UUID, identificadorId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + actualizarIdentificador(equinoId: UUID, identificadorId: UUID, command: ActualizarIdentificadorCommand, actor: ActorContext): Promise<Result<void, Error>>
        + desvincularIdentificador(equinoId: UUID, identificadorId: UUID, justificacion: string, actor: ActorContext): Promise<Result<void, Error>>
        + solicitarReVerificacion(equinoId: UUID, identificadorId: UUID, tipo: TipoSolicitud, actor: ActorContext): Promise<Result<SolicitudReVerificacion, Error>>
        + consultarHistorial(equinoId: UUID, filtros: FiltrosHistorial, actor: ActorContext): Promise<Result<HistorialResponse, Error>>
    }
    
    class AuthenticationValidator {
        - shugoClient: SHUGOClient
        + validateToken(token: string): Promise<Result<Claims, Error>>
    }
    
    class AuthorizationValidator {
        - shugoClient: SHUGOClient
        + checkPermission(claims: Claims, action: string, resource: Resource): Promise<Result<boolean, Error>>
    }
    
    class OwnerValidator {
        - hitoClient: HITOClient
        + validateOwner(actorDID: DID, equinoId: UUID): Promise<Result<void, Error>>
    }
    
    class EquinoValidator {
        - equinoRepo: EquinoRepository
        + validateEquino(equinoId: UUID): Promise<Result<Equino, Error>>
        + validateEstadoActivo(equino: Equino): Result<void, Error>
    }
    
    class LegalHoldValidator {
        - hitoClient: HITOClient
        - legalHoldResolver: ILegalHoldResolver
        + validateLegalHold(equino: Equino): Promise<Result<void, Error>>
    }
    
    class FormatValidator {
        - microchipVal: MicrochipValidator
        - uelnVal: UELNValidator
        - senasaVal: SENASAFormatValidator
        - feiVal: FEIFormatValidator
        - studBookVal: StudBookFormatValidator
        + validate(tipo: TipoIdentificador, valor: string): Result<void, Error>
    }
    
    class MicrochipValidator {
        + validate(microchip: string): Result<void, Error>
        + validateFormat(valor: string): boolean
        + validateChecksumLuhn(valor: string): boolean
    }
    
    class UELNValidator {
        + validate(ueln: string): Result<void, Error>
        + validateFormat(valor: string): boolean
        + validateStructure(valor: string): boolean
    }
    
    class SENASAValidator {
        - senasaClient: SENASAClient
        - circuitBreaker: CircuitBreaker
        + validateMicrochip(microchip: Microchip): Promise<Result<VerificacionResponse, Error>>
    }
    
    class StudBookValidator {
        - studBookClient: StudBookClient
        - circuitBreaker: CircuitBreaker
        + validateUELN(ueln: UELN): Promise<Result<VerificacionResponse, Error>>
    }
    
    class FEIValidator {
        - feiClient: FEIClient
        - circuitBreaker: CircuitBreaker
        + validateRegistroFEI(registro: RegistroFEI): Promise<Result<VerificacionResponse, Error>>
    }
    
    class UniquenessChecker {
        - identificadorRepo: IdentificadorRepository
        + checkUniqueness(tipo: TipoIdentificador, valor: string): Promise<Result<void, Error>>
    }
    
    class DuplicateDetector {
        - uma05Client: UMA05Client
        + detectDuplicates(tipo: TipoIdentificador, valor: string): Promise<Result<DeteccionDuplicadosResponse, Error>>
    }
    
    class LinkingManager {
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - versionMgr: VersionManager
        + linkIdentifier(equino: Equino, command: VincularIdentificadorCommand): Result<Identificador, Error>
    }
    
    class VerifyingManager {
        - senasaVal: SENASAValidator
        - studBookVal: StudBookValidator
        - feiVal: FEIValidator
        + verifyIdentifier(identificador: Identificador, organismo: Organismo): Promise<Result<VerificacionResponse, Error>>
    }
    
    class UpdatingManager {
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - versionMgr: VersionManager
        + updateIdentifier(identificador: Identificador, command: ActualizarIdentificadorCommand): Result<void, Error>
    }
    
    class UnlinkingManager {
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - versionMgr: VersionManager
        - justVal: JustificationValidator
        + unlinkIdentifier(equino: Equino, identificador: Identificador, justificacion: JustificacionDesvinculacion): Result<void, Error>
        - validateSafeUnlink(equino: Equino, identificador: Identificador): Result<void, Error>
    }
    
    class ReVerifyingManager {
        - identificadorRepo: IdentificadorRepository
        - senasaVal: SENASAValidator
        - studBookVal: StudBookValidator
        - feiVal: FEIValidator
        - jobScheduler: JobSchedulerClient
        + schedulePeriodicReVerification(): Promise<Result<void, Error>>
        + executePeriodicReVerification(): Promise<Result<void, Error>>
        + requestOnDemandReVerification(equinoId: UUID, identificadorId: UUID, actorDID: DID): Promise<Result<SolicitudReVerificacion, Error>>
        + processReVerificationResult(identificadorId: UUID, resultado: ResultadoReVerificacion): Promise<Result<void, Error>>
    }
    
    class HistoryManager {
        - historialRepo: HistorialRepository
        - sealMgr: SealingManager
        + recordChange(equinoId: UUID, identificadorId: UUID, tipoCambio: TipoCambio, datosAnteriores: JSONB, datosNuevos: JSONB, justificacion: string, actorDID: DID): Promise<Result<HistorialIdentificadores, Error>>
        + queryHistory(equinoId: UUID, filtros: FiltrosHistorial): Promise<Result<HistorialIdentificadores[], Error>>
        + exportHistory(equinoId: UUID, formato: 'JSON' | 'PDF'): Promise<Result<ExportedHistory, Error>>
    }
    
    class PersistenceManager {
        - equinoRepo: EquinoRepository
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - uow: UnitOfWork
        + persistData(equino: Equino, identificador: Identificador, historial: HistorialIdentificadores): Promise<Result<void, Error>>
    }
    
    class EventPublisher {
        - kafkaProducer: KafkaProducer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
    }
    
    class SealingManager {
        - kizushiClient: KIZUSHIClient
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
    }
    
    class StakeholderNotifier {
        - notifyClient: NOTIFYClient
        - senasaClient: SENASAClient
        - studBookClient: StudBookClient
        - feiClient: FEIClient
        - omoteClient: OMOTEClient
        + notifyStakeholders(identificador: Identificador): Promise<Result<void, Error>>
    }
    
    class JustificationValidator {
        + validate(justificacion: JustificacionDesvinculacion): Result<void, Error>
        + validateLength(texto: string): Result<void, Error>
        + validateContent(texto: string): Result<void, Error>
    }
    
    class VersionManager {
        + incrementVersion(entity: Entity): Result<void, Error>
        + checkVersion(entity: Entity, dbVersion: number): Result<void, Error>
    }
    
    class IdentificadorFactory {
        + static create(command: VincularIdentificadorCommand): Result<Identificador, Error>
    }
    
    class HistorialFactory {
        + static create(tipoCambio: TipoCambio, datosAnteriores: JSONB, datosNuevos: JSONB, justificacion: string, actorDID: DID): Result<HistorialIdentificadores, Error>
    }
    
    class OrganismoFactory {
        + static create(nombre: string, tipo: OrganismoCertificadorEnum): Result<OrganismoCertificador, Error>
    }
    
    class FormatoValidoSpecification {
        + isSatisfiedBy(tipo: TipoIdentificador, valor: string): boolean
    }
    
    class UnicidadGlobalSpecification {
        + isSatisfiedBy(tipo: TipoIdentificador, valor: string): Promise<boolean>
    }
    
    class DesvinculacionSeguraSpecification {
        + isSatisfiedBy(equino: Equino, identificador: Identificador): boolean
    }
    
    class JustificacionSuficienteSpecification {
        + isSatisfiedBy(justificacion: JustificacionDesvinculacion): boolean
    }
    
    class VincularIdentificadorCommand <<DTO>> {
        + tipo: TipoIdentificadorEnum
        + valor: string
        + organismoCertificador: string?
        + metadata: JSONB?
    }
    
    class ActualizarIdentificadorCommand <<DTO>> {
        + organismoCertificador: string?
        + metadata: JSONB?
        + esPrincipal: boolean?
        + justificacion: string
    }
    
    class IdentificadorResponse <<DTO>> {
        + id: UUID
        + tipo: TipoIdentificadorEnum
        + valor: string
        + estadoVerificacion: EstadoVerificacionEnum
        + organismoCertificador: string?
        + fechaVinculacion: DateTime
        + fechaVerificacion: DateTime?
        + fechaProximaReVerificacion: DateTime?
        + esPrincipal: boolean
        + version: number
    }
    
    class HistorialResponse <<DTO>> {
        + entries: HistorialEntry[]
        + total: number
    }
}

package "🖥️ Interface Layer" {
    
    class IdentificadorController {
        - coordinator: IdentifierManagementCoordinator
        + post(body: VincularIdentificadorDTO, headers: RequestHeaders): Promise<Response>
        + get(equinoId: UUID, headers: RequestHeaders): Promise<Response>
        + getById(equinoId: UUID, id: UUID, headers: RequestHeaders): Promise<Response>
        + patch(equinoId: UUID, id: UUID, body: ActualizarIdentificadorDTO, headers: RequestHeaders): Promise<Response>
        + delete(equinoId: UUID, id: UUID, body: DesvincularDTO, headers: RequestHeaders): Promise<Response>
        + postReverify(equinoId: UUID, id: UUID, headers: RequestHeaders): Promise<Response>
        + getHistorial(equinoId: UUID, queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
    }
    
    class VincularIdentificadorDTO {
        + tipo: string
        + valor: string
        + organismo_certificador?: string
        + metadata?: object
    }
    
    class ActualizarIdentificadorDTO {
        + organismo_certificador?: string
        + metadata?: object
        + es_principal?: boolean
        + justificacion: string
    }
    
    class DesvincularDTO {
        + justificacion: string
    }
}

package "⚙️ Infrastructure Layer" {
    
    class PostgreSQLEquinoRepository {
        - connection: Pool
        + save(equino: Equino): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Equino, Error>>
    }
    
    class PostgreSQLIdentificadorRepository {
        - connection: Pool
        + save(identificador: Identificador): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Identificador, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<Identificador[], Error>>
        + findByTipoYValor(tipo: TipoIdentificador, valor: string): Promise<Result<Identificador?, Error>>
        + findAllConReVerificacionVencida(): Promise<Result<Identificador[], Error>>
        + softDelete(id: UUID): Promise<Result<void, Error>>
    }
    
    class PostgreSQLHistorialRepository {
        - connection: Pool
        + save(historial: HistorialIdentificadores): Promise<Result<void, Error>>
        + findByEquinoId(equinoId: UUID, filtros: FiltrosHistorial): Promise<Result<HistorialIdentificadores[], Error>>
    }
    
    class KafkaEventPublisher {
        - producer: Producer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
    }
    
    class KIZUSHIClient {
        - grpcChannel: Channel
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
        + publishDIDDocument(did: DIDDefinitivo, document: DIDDocument): Promise<Result<void, Error>>
    }
    
    class SHUGOClient {
        - httpClient: HttpClient
        + introspectToken(token: string): Promise<Result<TokenInfo, Error>>
        + evaluatePolicies(claims: Claims): Promise<Result<Decision, Error>>
    }
    
    class HITOClient {
        - httpClient: HttpClient
        + validateOwner(actorDID: DID, equinoId: UUID): Promise<Result<OwnerInfo, Error>>
        + validateLegalHold(equinoId: UUID): Promise<Result<LegalHoldStatus, Error>>
    }
    
    class NOTIFYClient {
        - httpClient: HttpClient
        + sendNotification(notification: Notification): Promise<Result<void, Error>>
    }
    
    class OMOTEClient {
        - httpClient: HttpClient
        + updatePublicProfile(equinoId: UUID): Promise<Result<void, Error>>
    }
    
    class SENASAClient {
        - httpClient: HttpClient
        + validateMicrochip(microchip: string): Promise<Result<SENASAResponse, Error>>
        + notifyVinculacion(identificadorId: UUID, microchip: string): Promise<Result<void, Error>>
    }
    
    class StudBookClient {
        - httpClient: HttpClient
        + validateUELN(ueln: string): Promise<Result<StudBookResponse, Error>>
        + notifyVinculacion(identificadorId: UUID, ueln: string): Promise<Result<void, Error>>
    }
    
    class FEIClient {
        - httpClient: HttpClient
        + validateRegistroFEI(registro: string): Promise<Result<FEIResponse, Error>>
        + notifyVinculacion(identificadorId: UUID, registro: string): Promise<Result<void, Error>>
    }
    
    class UMA05Client {
        - httpClient: HttpClient
        + detectDuplicates(tipo: string, valor: string): Promise<Result<DeteccionDuplicadosResponse, Error>>
    }
    
    class JobSchedulerClient {
        - httpClient: HttpClient
        + scheduleJob(job: Job): Promise<Result<void, Error>>
        + cancelJob(jobId: UUID): Promise<Result<void, Error>>
    }
}

' Relaciones de dominio
Equino "1" *-- "0..*" Identificador : "tiene"
Equino "1" *-- "0..*" HistorialIdentificadores : "registra"
Equino "1" *-- "0..*" OrganismoCertificador : "certificado por"
Equino "1" *-- "0..*" AlertaReVerificacion : "programa"
Equino "1" *-- "0..*" SolicitudReVerificacion : "solicita"

Identificador "1" -- "1" TipoIdentificador : "tiene tipo"
Identificador "1" -- "1" EstadoVerificacion : "tiene estado"
Identificador "0..1" -- "0..1" Microchip : "puede ser"
Identificador "0..1" -- "0..1" UELN : "puede ser"
Identificador "0..1" -- "0..1" RegistroSENASA : "puede ser"
Identificador "0..1" -- "0..1" RegistroFEI : "puede ser"
Identificador "0..1" -- "0..1" RegistroStudBook : "puede ser"
Identificador "0..1" -- "0..1" OrganismoCertificador : "certificado por"
Identificador "0..1" -- "0..*" HistorialIdentificadores : "historial"
Identificador "0..1" -- "0..*" AlertaReVerificacion : "alertas"
Identificador "0..1" -- "0..*" SolicitudReVerificacion : "solicitudes"
Identificador "0..1" -- "0..1" JustificacionDesvinculacion : "desvinculado con"
Identificador "1" -- "0..*" AtributoVersionado : "versiones"

HistorialIdentificadores "1" -- "1" FirmaHibrida : "firmado con"

Equino ..> IdentificadorVinculado : "emite"
Equino ..> IdentificadorVerificado : "emite"
Equino ..> IdentificadorActualizado : "emite"
Equino ..> IdentificadorDesvinculado : "emite"
Equino ..> IdentificadorReVerificado : "emite"

' Relaciones de aplicación
IdentifierManagementCoordinator --> AuthenticationValidator
IdentifierManagementCoordinator --> AuthorizationValidator
IdentifierManagementCoordinator --> OwnerValidator
IdentifierManagementCoordinator --> EquinoValidator
IdentifierManagementCoordinator --> LegalHoldValidator
IdentifierManagementCoordinator --> FormatValidator
IdentifierManagementCoordinator --> UniquenessChecker
IdentifierManagementCoordinator --> DuplicateDetector
IdentifierManagementCoordinator --> LinkingManager
IdentifierManagementCoordinator --> VerifyingManager
IdentifierManagementCoordinator --> UpdatingManager
IdentifierManagementCoordinator --> UnlinkingManager
IdentifierManagementCoordinator --> ReVerifyingManager
IdentifierManagementCoordinator --> HistoryManager
IdentifierManagementCoordinator --> PersistenceManager
IdentifierManagementCoordinator --> EventPublisher
IdentifierManagementCoordinator --> SealingManager
IdentifierManagementCoordinator --> StakeholderNotifier

FormatValidator --> MicrochipValidator
FormatValidator --> UELNValidator
VerifyingManager --> SENASAValidator
VerifyingManager --> StudBookValidator
VerifyingManager --> FEIValidator
ReVerifyingManager --> SENASAValidator
ReVerifyingManager --> StudBookValidator
ReVerifyingManager --> FEIValidator
UnlinkingManager --> JustificationValidator
LinkingManager --> VersionManager
UpdatingManager --> VersionManager
UnlinkingManager --> VersionManager

PersistenceManager --> IdentificadorRepository
PersistenceManager --> HistorialRepository
EventPublisher --> IdentificadorVinculado
SealingManager --> KIZUSHIClient
StakeholderNotifier --> NOTIFYClient
StakeholderNotifier --> SENASAClient
StakeholderNotifier --> StudBookClient
StakeholderNotifier --> FEIClient
StakeholderNotifier --> OMOTEClient
DuplicateDetector --> UMA05Client
ReVerifyingManager --> JobSchedulerClient

' Relaciones de interfaz
IdentificadorController --> IdentifierManagementCoordinator
IdentificadorController --> VincularIdentificadorDTO
IdentificadorController --> ActualizarIdentificadorDTO
IdentificadorController --> DesvincularDTO

' Relaciones de infraestructura
PostgreSQLIdentificadorRepository ..|> IdentificadorRepository
PostgreSQLHistorialRepository ..|> HistorialRepository
KafkaEventPublisher ..|> EventPublisher
SENASAValidator --> SENASAClient
StudBookValidator --> StudBookClient
FEIValidator --> FEIClient

note right of Equino
  **Aggregate Root:**
  - Controla CRUD de identificadores
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado con optimistic locking
  - Estado vital: Activo
end note

note right of Identificador
  **Entity Principal:**
  - CRUD completo
  - 6 estados de verificación
  - Soft delete
  - Versionado
  - Optimistic locking
end note

note right of HistorialIdentificadores
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Compliance ISO 27001
  - Audit trail completo
end note

note right of IdentifierManagementCoordinator
  **Orchestrator:**
  Coordina todas las operaciones
  CRUD sobre identificadores
  desde vinculación hasta
  desvinculación
end note

@enduml
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Equino |
| **Domain** | Entity | 6 | Identificador, HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion, Equino |
| **Domain** | Value Object | 10 | TipoIdentificador, EstadoVerificacion, Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, JustificacionDesvinculacion, FirmaHibrida, AtributoVersionado |
| **Domain** | Domain Event | 5 | IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado |
| **Domain** | Repository Port | 2 | IdentificadorRepository, HistorialRepository |
| **Domain** | Other Ports | 2 | IRegulatoryValidator, ILegalHoldResolver |
| **Application** | Coordinator | 1 | IdentifierManagementCoordinator |
| **Application** | Validators | 11 | AuthenticationValidator, AuthorizationValidator, OwnerValidator, EquinoValidator, LegalHoldValidator, FormatValidator, MicrochipValidator, UELNValidator, SENASAValidator, StudBookValidator, FEIValidator |
| **Application** | Managers | 8 | LinkingManager, VerifyingManager, UpdatingManager, UnlinkingManager, ReVerifyingManager, HistoryManager, PersistenceManager, VersionManager |
| **Application** | Other Services | 4 | UniquenessChecker, DuplicateDetector, EventPublisher, SealingManager, StakeholderNotifier, JustificationValidator |
| **Application** | Factories | 3 | IdentificadorFactory, HistorialFactory, OrganismoFactory |
| **Application** | Specifications | 4 | FormatoValido, UnicidadGlobal, DesvinculacionSegura, JustificacionSuficiente |
| **Application** | DTOs | 4 | VincularIdentificadorCommand, ActualizarIdentificadorCommand, IdentificadorResponse, HistorialResponse |
| **Interface** | Controller | 1 | IdentificadorController |
| **Interface** | DTOs | 3 | VincularIdentificadorDTO, ActualizarIdentificadorDTO, DesvincularDTO |
| **Infrastructure** | Repository Adapters | 3 | PostgreSQLIdentificadorRepository, PostgreSQLHistorialRepository, PostgreSQLEquinoRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 11 | KIZUSHI, SHUGO, HITO, NOTIFY, OMOTE, SENASA, StudBook, FEI, UMA05, JobScheduler |
| **TOTAL** | — | **~90** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Equino (con gestión CRUD de identificadores)

```typescript
// domain/entities/equino.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { DIDDefinitivo } from '../value-objects/did-definitivo.vo';
import { EstadoVital } from '../value-objects/estado-vital.vo';
import { Identificador } from './identificador.entity';
import { HistorialIdentificadores } from './historial-identificadores.entity';
import { OrganismoCertificador } from './organismo-certificador.entity';
import { AlertaReVerificacion } from './alerta-reverificacion.entity';
import { SolicitudReVerificacion } from './solicitud-reverificacion.entity';
import { VincularIdentificadorCommand } from '../../application/dtos/vincular-identificador.command';
import { ActualizarIdentificadorCommand } from '../../application/dtos/actualizar-identificador.command';
import { JustificacionDesvinculacion } from '../value-objects/justificacion-desvinculacion.vo';
import { IdentificadorVinculado } from '../events/identificador-vinculado.event';
import { IdentificadorVerificado } from '../events/identificador-verificado.event';
import { IdentificadorActualizado } from '../events/identificador-actualizado.event';
import { IdentificadorDesvinculado } from '../events/identificador-desvinculado.event';
import { IdentificadorReVerificado } from '../events/identificador-reverificado.event';

export class Equino extends AggregateRoot {
  private constructor(props: EquinoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>> {
    const equinoResult = await repo.findById(id);
    if (equinoResult.isFailure) return Result.fail(equinoResult.error);
    
    const equino = equinoResult.value;
    
    // INV-UC04-001: Estado vital Activo
    if (equino.estadoVital.valor !== 'Activo') {
      return Result.fail(new EstadoInvalidoError(equino.estadoVital));
    }
    
    return Result.ok(equino);
  }
  
  public vincularIdentificador(command: VincularIdentificadorCommand): Result<Identificador, Error> {
    // INV-UC04-011: Sin Legal Hold activo
    if (this.legalHoldActivo) {
      return Result.fail(new LegalHoldActivoError(this.id));
    }
    
    // Crear identificador
    const identificadorResult = Identificador.crear(command);
    if (identificadorResult.isFailure) return Result.fail(identificadorResult.error);
    
    const identificador = identificadorResult.value;
    
    // INV-UC04-002: Al menos un identificador verificado (si ya existen)
    // (No aplica en vinculación inicial)
    
    // INV-UC04-003: Unicidad global
    const duplicado = this.identificadores.find(i => 
      i.tipo.valor === identificador.tipo.valor && 
      i.valor === identificador.valor &&
      i.activo
    );
    if (duplicado) {
      return Result.fail(new DuplicadoError(identificador.tipo, identificador.valor));
    }
    
    this.identificadores.push(identificador);
    this.version += 1;
    this.updatedAt = new Date();
    
    // Emitir evento
    this.addEvent(new IdentificadorVinculado({
      equinoId: this.id,
      identificadorId: identificador.id,
      tipo: identificador.tipo,
      valor: identificador.valor,
      organismoCertificador: identificador.organismoCertificador,
      actorDID: command.actorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(identificador);
  }
  
  public verificarIdentificador(id: UUID, organismo: OrganismoCertificador): Result<void, Error> {
    const identificador = this.identificadores.find(i => i.id === id);
    if (!identificador) {
      return Result.fail(new IdentificadorNoEncontradoError(id));
    }
    
    const resultado = identificador.verificar(organismo);
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new IdentificadorVerificado({
      equinoId: this.id,
      identificadorId: identificador.id,
      organismo: organismo,
      fechaVerificacion: new Date(),
      actorDID: organismo.actorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public actualizarIdentificador(id: UUID, command: ActualizarIdentificadorCommand): Result<void, Error> {
    const identificador = this.identificadores.find(i => i.id === id);
    if (!identificador) {
      return Result.fail(new IdentificadorNoEncontradoError(id));
    }
    
    const resultado = identificador.actualizar(command);
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new IdentificadorActualizado({
      equinoId: this.id,
      identificadorId: identificador.id,
      camposActualizados: command.camposActualizados,
      datosAnteriores: command.datosAnteriores,
      datosNuevos: command.datosNuevos,
      justificacion: command.justificacion,
      actorDID: command.actorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public desvincularIdentificador(id: UUID, justificacion: JustificacionDesvinculacion): Result<void, Error> {
    const identificador = this.identificadores.find(i => i.id === id);
    if (!identificador) {
      return Result.fail(new IdentificadorNoEncontradoError(id));
    }
    
    // INV-UC04-006: Desvinculación segura
    const verificados = this.identificadores.filter(i => 
      i.estadoVerificacion.esVerificado() && i.id !== id
    );
    if (verificados.length === 0 && identificador.estadoVerificacion.esVerificado()) {
      return Result.fail(new UnsafeUnlinkError(id));
    }
    
    // INV-UC04-007: Justificación obligatoria
    if (!justificacion.tieneLongitudMinima()) {
      return Result.fail(new JustificacionInsuficienteError(justificacion.texto.length));
    }
    
    const resultado = identificador.desvincular(justificacion);
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new IdentificadorDesvinculado({
      equinoId: this.id,
      identificadorId: identificador.id,
      tipo: identificador.tipo,
      valor: identificador.valor,
      justificacion: justificacion,
      actorDID: justificacion.actorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public solicitarReVerificacion(id: UUID, tipo: TipoSolicitud): Result<SolicitudReVerificacion, Error> {
    const identificador = this.identificadores.find(i => i.id === id);
    if (!identificador) {
      return Result.fail(new IdentificadorNoEncontradoError(id));
    }
    
    if (!identificador.esVerificado()) {
      return Result.fail(new IdentificadorNoVerificadoError(id));
    }
    
    const solicitud = SolicitudReVerificacion.crear(id, tipo, identificador.equinoId);
    if (solicitud.isFailure) return Result.fail(solicitud.error);
    
    this.solicitudesReVerificacion.push(solicitud.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(solicitud.value);
  }
  
  public procesarReVerificacion(id: UUID, resultado: ResultadoReVerificacion): Result<void, Error> {
    const identificador = this.identificadores.find(i => i.id === id);
    if (!identificador) {
      return Result.fail(new IdentificadorNoEncontradoError(id));
    }
    
    // Actualizar estado según resultado
    if (resultado.esExitoso()) {
      identificador.fechaVerificacion = new Date();
      identificador.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
      identificador.estadoVerificacion = EstadoVerificacion.crear('Verificado');
    } else {
      identificador.estadoVerificacion = EstadoVerificacion.crear('ReVerificacionFallida');
    }
    
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new IdentificadorReVerificado({
      equinoId: this.id,
      identificadorId: identificador.id,
      tipo: resultado.tipo,
      resultado: resultado,
      fechaReVerificacion: new Date(),
      actorDID: resultado.actorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public consultarHistorial(filtros: FiltrosHistorial): Result<HistorialIdentificadores[], Error> {
    // INV-UC04-005: Historial inmutable
    return Result.ok(this.historialIdentificadores.filter(h => 
      (!filtros.tipoCambio || h.tipoCambio === filtros.tipoCambio) &&
      (!filtros.fechaDesde || h.fechaCambio >= filtros.fechaDesde) &&
      (!filtros.fechaHasta || h.fechaCambio <= filtros.fechaHasta) &&
      (!filtros.actorDID || h.actorDID === filtros.actorDID)
    ));
  }
  
  private validateInvariants(): void {
    // INV-UC04-001: Estado vital Activo
    if (this.estadoVital.valor !== 'Activo') {
      throw new InvarianteVioladoError(`Equino debe estar en estado Activo, recibido: ${this.estadoVital}`);
    }
    
    // INV-UC04-008: Versionado positivo
    if (this.version < 0) {
      throw new InvarianteVioladoError(`Versión debe ser >= 0, recibido: ${this.version}`);
    }
    
    // INV-UC04-009: Timestamps consistentes
    if (this.createdAt > this.updatedAt) {
      throw new InvarianteVioladoError(`createdAt debe ser <= updatedAt`);
    }
    
    // INV-UC04-010: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
  }
}
```

### 6.2. Entity: Identificador

```typescript
// domain/entities/identificador.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoIdentificador } from '../value-objects/tipo-identificador.vo';
import { EstadoVerificacion } from '../value-objects/estado-verificacion.vo';
import { OrganismoCertificador } from './organismo-certificador.entity';
import { VincularIdentificadorCommand } from '../../application/dtos/vincular-identificador.command';
import { ActualizarIdentificadorCommand } from '../../application/dtos/actualizar-identificador.command';
import { JustificacionDesvinculacion } from '../value-objects/justificacion-desvinculacion.vo';

export class Identificador extends Entity {
  private constructor(props: IdentificadorProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(command: VincularIdentificadorCommand): Result<Identificador, Error> {
    const tipoResult = TipoIdentificador.crear(command.tipo);
    if (tipoResult.isFailure) return Result.fail(tipoResult.error);
    
    // INV-ID-002: Formato válido
    if (!tipoResult.value.validar(command.valor)) {
      return Result.fail(new FormatoInvalidoError(tipoResult.value, command.valor));
    }
    
    const identificador = new Identificador({
      id: uuidv4(),
      equinoId: command.equinoId,
      tipo: tipoResult.value,
      valor: command.valor,
      estadoVerificacion: EstadoVerificacion.crear('Pendiente'),
      organismoCertificador: command.organismoCertificador || null,
      fechaVinculacion: new Date(),
      fechaVerificacion: null,
      fechaProximaReVerificacion: null,
      esPrincipal: command.esPrincipal || false,
      metadata: command.metadata || null,
      version: 1,
      activo: true,
      deletedAt: null,
    });
    
    return Result.ok(identificador);
  }
  
  public verificar(organismo: OrganismoCertificador): Result<void, Error> {
    // INV-ID-005: Organismo válido
    if (!organismo) {
      return Result.fail(new OrganismoNoValidoError());
    }
    
    this.organismoCertificador = organismo;
    this.estadoVerificacion = EstadoVerificacion.crear('Verificado');
    this.fechaVerificacion = new Date();
    // INV-ID-008: Re-verificación programada
    this.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public actualizar(command: ActualizarIdentificadorCommand): Result<void, Error> {
    // INV-ID-002: Campos actualizables permitidos
    const camposPermitidos = ['organismoCertificador', 'metadata', 'esPrincipal'];
    const camposInvalidos = Object.keys(command).filter(k => !camposPermitidos.includes(k));
    
    if (camposInvalidos.length > 0) {
      return Result.fail(new CamposNoPermitidosError(camposInvalidos));
    }
    
    if (command.organismoCertificador !== undefined) {
      this.organismoCertificador = command.organismoCertificador;
    }
    if (command.metadata !== undefined) {
      this.metadata = command.metadata;
    }
    if (command.esPrincipal !== undefined) {
      this.esPrincipal = command.esPrincipal;
    }
    
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public desvincular(justificacion: JustificacionDesvinculacion): Result<void, Error> {
    // INV-ID-007: Soft delete preservado
    this.deletedAt = new Date();
    this.activo = false;
    this.estadoVerificacion = EstadoVerificacion.crear('Desvinculado');
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public esVerificado(): boolean {
    return this.estadoVerificacion.esVerificado();
  }
  
  public estaPendiente(): boolean {
    return this.estadoVerificacion.esPendiente();
  }
  
  public haFallado(): boolean {
    return this.estadoVerificacion.haFallado();
  }
  
  public requiereReVerificacion(): boolean {
    if (!this.fechaProximaReVerificacion) return false;
    return new Date() >= this.fechaProximaReVerificacion;
  }
  
  private validateInvariants(): void {
    // INV-ID-001: Unicidad por tipo y valor (se valida a nivel de BD)
    // INV-ID-003: Fecha consistente
    if (this.fechaVinculacion > new Date()) {
      throw new InvarianteVioladoError(`fechaVinculacion no puede ser futura`);
    }
    if (this.fechaVerificacion && this.fechaVinculacion > this.fechaVerificacion) {
      throw new InvarianteVioladoError(`fechaVinculacion debe ser <= fechaVerificacion`);
    }
    
    // INV-ID-004: Estado válido
    if (!this.estadoVerificacion.esValido()) {
      throw new InvarianteVioladoError(`Estado de verificación inválido: ${this.estadoVerificacion}`);
    }
    
    // INV-ID-006: Versión positiva
    if (this.version < 0) {
      throw new InvarianteVioladoError(`Versión debe ser >= 0, recibido: ${this.version}`);
    }
    
    // INV-ID-007: Soft delete preservado
    if (this.deletedAt && this.activo) {
      throw new InvarianteVioladoError(`Si deletedAt != null, activo debe ser false`);
    }
  }
}
```

### 6.3. Entity: HistorialIdentificadores (Append-Only)

```typescript
// domain/entities/historial-identificadores.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoCambioHistorialEnum } from '../value-objects/tipo-cambio-historial.enum';
import { FirmaHibrida } from '../value-objects/firma-hibrida.vo';

export class HistorialIdentificadores extends Entity {
  private constructor(props: HistorialIdentificadoresProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    tipoCambio: TipoCambioHistorialEnum,
    datosAnteriores: JSONB | null,
    datosNuevos: JSONB,
    justificacion: string | null,
    actorDID: DID,
    equinoId: UUID,
    identificadorId: UUID
  ): Result<HistorialIdentificadores, Error> {
    // INV-HIST-005: Justificación para desvinculación
    if (tipoCambio === 'Desvinculacion' && (!justificacion || justificacion.length < 50)) {
      return Result.fail(new JustificacionInsuficienteError(justificacion?.length || 0));
    }
    
    const historial = new HistorialIdentificadores({
      id: uuidv4(),
      equinoId,
      identificadorId,
      tipoCambio,
      datosAnteriores,
      datosNuevos,
      justificacion,
      actorDID,
      fechaCambio: new Date(),
      firmaPQC: null, // Se asigna después del sellado
    });
    
    return Result.ok(historial);
  }
  
  public asignarFirma(firma: FirmaHibrida): void {
    this.firmaPQC = firma;
  }
  
  public esInmutable(): boolean {
    // INV-HIST-001: Append-only (no se puede modificar)
    return true;
  }
  
  private validateInvariants(): void {
    // INV-HIST-002: Firma PQC (se asigna después)
    // No se valida aquí porque se asigna en el flujo de sellado
    
    // INV-HIST-003: Actor identificado
    if (!this.actorDID) {
      throw new InvarianteVioladoError(`actorDID es obligatorio`);
    }
    
    // INV-HIST-004: Fecha consistente
    if (this.fechaCambio > new Date()) {
      throw new InvarianteVioladoError(`fechaCambio no puede ser futura`);
    }
  }
}
```

### 6.4. Value Objects Clave

#### **Microchip (ISO 11784/11785)**

```typescript
// domain/value-objects/microchip.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class Microchip extends ValueObject<MicrochipProps> {
  private constructor(props: MicrochipProps) {
    super(props);
  }
  
  public static crear(numero: string): Result<Microchip, Error> {
    // INV: 15 dígitos numéricos
    if (!/^[0-9]{15}$/.test(numero)) {
      return Result.fail(new FormatoInvalidoError('Microchip debe tener 15 dígitos numéricos'));
    }
    
    const microchip = new Microchip({ numero });
    
    // INV: Checksum Luhn
    if (!microchip.validarChecksumLuhn()) {
      return Result.fail(new ChecksumInvalidoError('Checksum Luhn inválido'));
    }
    
    return Result.ok(microchip);
  }
  
  public validar(): boolean {
    return /^[0-9]{15}$/.test(this.props.numero) && this.validarChecksumLuhn();
  }
  
  public validarChecksumLuhn(): boolean {
    const numero = this.props.numero;
    let sum = 0;
    let isEven = false;
    
    for (let i = numero.length - 1; i >= 0; i--) {
      let digit = parseInt(numero[i], 10);
      
      if (isEven) {
        digit *= 2;
        if (digit > 9) {
          digit -= 9;
        }
      }
      
      sum += digit;
      isEven = !isEven;
    }
    
    return sum % 10 === 0;
  }
  
  public getCodigoPais(): string {
    return this.props.numero.substring(0, 3);
  }
  
  public getCodigoFabricante(): string {
    return this.props.numero.substring(3, 7);
  }
  
  public getNumeroSerial(): string {
    return this.props.numero.substring(7, 15);
  }
  
  public equals(other: Microchip): boolean {
    return this.props.numero === other.props.numero;
  }
}
```

#### **UELN (WAHO Standard)**

```typescript
// domain/value-objects/ueln.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class UELN extends ValueObject<UELNProps> {
  private constructor(props: UELNProps) {
    super(props);
  }
  
  public static crear(codigo: string): Result<UELN, Error> {
    // INV: 15 caracteres alfanuméricos
    if (!/^[A-Z0-9]{15}$/.test(codigo)) {
      return Result.fail(new FormatoInvalidoError('UELN debe tener 15 caracteres alfanuméricos'));
    }
    
    const ueln = new UELN({ codigo });
    
    // INV: Estructura [País 3][Raza 3][Serial 9]
    if (!ueln.validarEstructura()) {
      return Result.fail(new EstructuraInvalidaError('UELN debe tener estructura [País 3][Raza 3][Serial 9]'));
    }
    
    return Result.ok(ueln);
  }
  
  public validar(): boolean {
    return /^[A-Z0-9]{15}$/.test(this.props.codigo) && this.validarEstructura();
  }
  
  public validarEstructura(): boolean {
    const codigo = this.props.codigo;
    const pais = codigo.substring(0, 3);
    const raza = codigo.substring(3, 6);
    const serial = codigo.substring(6, 15);
    
    // País: 3 letras
    if (!/^[A-Z]{3}$/.test(pais)) return false;
    
    // Raza: 3 alfanuméricos
    if (!/^[A-Z0-9]{3}$/.test(raza)) return false;
    
    // Serial: 9 dígitos
    if (!/^[0-9]{9}$/.test(serial)) return false;
    
    return true;
  }
  
  public getCodigoPais(): string {
    return this.props.codigo.substring(0, 3);
  }
  
  public getCodigoRaza(): string {
    return this.props.codigo.substring(3, 6);
  }
  
  public getNumeroSerial(): string {
    return this.props.codigo.substring(6, 15);
  }
  
  public equals(other: UELN): boolean {
    return this.props.codigo === other.props.codigo;
  }
}
```

#### **EstadoVerificacion (Máquina de Estados)**

```typescript
// domain/value-objects/estado-verificacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { EstadoVerificacionEnum } from './estado-verificacion.enum';

export class EstadoVerificacion extends ValueObject<EstadoVerificacionProps> {
  private static readonly TRANSICIONES_VALIDAS: Record<EstadoVerificacionEnum, EstadoVerificacionEnum[]> = {
    'Pendiente': ['Verificado', 'VerificacionFallida'],
    'Verificado': ['PendienteReVerificacion', 'Desvinculado'],
    'VerificacionFallida': ['Pendiente'],
    'PendienteReVerificacion': ['Verificado', 'ReVerificacionFallida'],
    'ReVerificacionFallida': ['PendienteReVerificacion'],
    'Desvinculado': [], // Estado final
  };
  
  private constructor(props: EstadoVerificacionProps) {
    super(props);
  }
  
  public static crear(valor: EstadoVerificacionEnum, fechaCambio?: DateTime, razon?: string): Result<EstadoVerificacion, Error> {
    if (!Object.values(EstadoVerificacionEnum).includes(valor)) {
      return Result.fail(new EstadoInvalidoError(valor));
    }
    
    return Result.ok(new EstadoVerificacion({
      valor,
      fechaCambio: fechaCambio || new Date(),
      razon: razon || null,
    }));
  }
  
  public esVerificado(): boolean {
    return this.props.valor === 'Verificado';
  }
  
  public esPendiente(): boolean {
    return this.props.valor === 'Pendiente' || this.props.valor === 'PendienteReVerificacion';
  }
  
  public haFallado(): boolean {
    return this.props.valor === 'VerificacionFallida' || this.props.valor === 'ReVerificacionFallida';
  }
  
  public esDesvinculado(): boolean {
    return this.props.valor === 'Desvinculado';
  }
  
  public transicionesPermitidas(): EstadoVerificacionEnum[] {
    return EstadoVerificacion.TRANSICIONES_VALIDAS[this.props.valor];
  }
  
  public esTransicionValida(nuevo: EstadoVerificacion): boolean {
    return this.transicionesPermitidas().includes(nuevo.props.valor);
  }
  
  public esValido(): boolean {
    return Object.values(EstadoVerificacionEnum).includes(this.props.valor);
  }
  
  public equals(other: EstadoVerificacion): boolean {
    return this.props.valor === other.props.valor;
  }
}
```

#### **JustificacionDesvinculacion**

```typescript
// domain/value-objects/justificacion-desvinculacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class JustificacionDesvinculacion extends ValueObject<JustificacionDesvinculacionProps> {
  private constructor(props: JustificacionDesvinculacionProps) {
    super(props);
  }
  
  public static crear(texto: string, actorDID: DID): Result<JustificacionDesvinculacion, Error> {
    // INV: Mínimo 50 caracteres
    if (texto.length < 50) {
      return Result.fail(new JustificacionInsuficienteError(texto.length));
    }
    
    // INV: Actor identificado
    if (!actorDID) {
      return Result.fail(new ActorNoIdentificadoError());
    }
    
    return Result.ok(new JustificacionDesvinculacion({
      texto,
      actorDID,
      fecha: new Date(),
    }));
  }
  
  public validar(): boolean {
    return this.tieneLongitudMinima() && !!this.props.actorDID;
  }
  
  public tieneLongitudMinima(): boolean {
    return this.props.texto.length >= 50;
  }
  
  public equals(other: JustificacionDesvinculacion): boolean {
    return this.props.texto === other.props.texto && 
           this.props.actorDID === other.props.actorDID;
  }
}
```

### 6.5. Domain Events

```typescript
// domain/events/identificador-vinculado.event.ts
import { DomainEvent } from '../base/domain-event';

export class IdentificadorVinculado extends DomainEvent {
  constructor(
    public readonly equinoId: UUID,
    public readonly identificadorId: UUID,
    public readonly tipo: TipoIdentificador,
    public readonly valor: string,
    public readonly organismoCertificador: OrganismoCertificador | null,
    public readonly actorDID: DID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.identificador.vinculado',
      source: `/uma/equinos/${this.equinoId}/identificadores`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        equinoId: this.equinoId,
        identificadorId: this.identificadorId,
        tipo: this.tipo.valor,
        valor: this.valor,
        organismoCertificador: this.organismoCertificador?.nombre || null,
        actorDID: this.actorDID,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/identificador-verificado.event.ts
export class IdentificadorVerificado extends DomainEvent {
  constructor(
    public readonly equinoId: UUID,
    public readonly identificadorId: UUID,
    public readonly organismo: OrganismoCertificador,
    public readonly fechaVerificacion: DateTime,
    public readonly actorDID: DID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.identificador.verificado',
      source: `/uma/equinos/${this.equinoId}/identificadores/${this.identificadorId}`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        equinoId: this.equinoId,
        identificadorId: this.identificadorId,
        organismo: this.organismo.nombre,
        fechaVerificacion: this.fechaVerificacion.toISOString(),
        actorDID: this.actorDID,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/identificador-actualizado.event.ts
export class IdentificadorActualizado extends DomainEvent {
  constructor(
    public readonly equinoId: UUID,
    public readonly identificadorId: UUID,
    public readonly camposActualizados: string[],
    public readonly datosAnteriores: JSONB,
    public readonly datosNuevos: JSONB,
    public readonly justificacion: string,
    public readonly actorDID: DID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.identificador.actualizado',
      source: `/uma/equinos/${this.equinoId}/identificadores/${this.identificadorId}`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        equinoId: this.equinoId,
        identificadorId: this.identificadorId,
        camposActualizados: this.camposActualizados,
        datosAnteriores: this.datosAnteriores,
        datosNuevos: this.datosNuevos,
        justificacion: this.justificacion,
        actorDID: this.actorDID,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/identificador-desvinculado.event.ts
export class IdentificadorDesvinculado extends DomainEvent {
  constructor(
    public readonly equinoId: UUID,
    public readonly identificadorId: UUID,
    public readonly tipo: TipoIdentificador,
    public readonly valor: string,
    public readonly justificacion: JustificacionDesvinculacion,
    public readonly actorDID: DID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.identificador.desvinculado',
      source: `/uma/equinos/${this.equinoId}/identificadores/${this.identificadorId}`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        equinoId: this.equinoId,
        identificadorId: this.identificadorId,
        tipo: this.tipo.valor,
        valor: this.valor,
        justificacion: this.justificacion.texto,
        actorDID: this.actorDID,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/identificador-reverificado.event.ts
export class IdentificadorReVerificado extends DomainEvent {
  constructor(
    public readonly equinoId: UUID,
    public readonly identificadorId: UUID,
    public readonly tipo: TipoSolicitud,
    public readonly resultado: ResultadoReVerificacion,
    public readonly fechaReVerificacion: DateTime,
    public readonly actorDID: DID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.identificador.reverificado',
      source: `/uma/equinos/${this.equinoId}/identificadores/${this.identificadorId}`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        equinoId: this.equinoId,
        identificadorId: this.identificadorId,
        tipo: this.tipo,
        resultado: this.resultado,
        fechaReVerificacion: this.fechaReVerificacion.toISOString(),
        actorDID: this.actorDID,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.6. Repository Ports

```typescript
// domain/ports/identificador-repository.port.ts
export interface IdentificadorRepository {
  save(identificador: Identificador): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Identificador, Error>>;
  findByEquinoId(equinoId: UUID): Promise<Result<Identificador[], Error>>;
  findByTipoYValor(tipo: TipoIdentificador, valor: string): Promise<Result<Identificador | null, Error>>;
  findAllConReVerificacionVencida(): Promise<Result<Identificador[], Error>>;
  softDelete(id: UUID): Promise<Result<void, Error>>;
}

// domain/ports/historial-repository.port.ts
export interface HistorialRepository {
  save(historial: HistorialIdentificadores): Promise<Result<void, Error>>;
  findByEquinoId(equinoId: UUID, filtros: FiltrosHistorial): Promise<Result<HistorialIdentificadores[], Error>>;
  findByIdentificadorId(identificadorId: UUID): Promise<Result<HistorialIdentificadores[], Error>>;
}

// domain/ports/regulatory-validator.port.ts
export interface IRegulatoryValidator {
  validateMicrochip(microchip: Microchip): Promise<Result<VerificacionResponse, Error>>;
  validateUELN(ueln: UELN): Promise<Result<VerificacionResponse, Error>>;
  validateRegistroFEI(registro: RegistroFEI): Promise<Result<VerificacionResponse, Error>>;
}

// domain/ports/legal-hold-resolver.port.ts
export interface ILegalHoldResolver {
  isDenunciaArchived(denunciaId: UUID): Promise<Result<boolean, Error>>;
  deactivateLegalHold(equinoId: UUID): Promise<Result<void, Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. IdentifierManagementCoordinator (Orchestrator)

```typescript
// application/services/identifier-management-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { Equino } from '../../domain/entities/equino.entity';
import { Identificador } from '../../domain/entities/identificador.entity';
import { VincularIdentificadorCommand } from '../dtos/vincular-identificador.command';
import { ActualizarIdentificadorCommand } from '../dtos/actualizar-identificador.command';
import { JustificacionDesvinculacion } from '../../domain/value-objects/justificacion-desvinculacion.vo';
import { IdentificadorResponse } from '../dtos/identificador-response.dto';
import { HistorialResponse } from '../dtos/historial-response.dto';

export class IdentifierManagementCoordinator {
  constructor(
    private readonly equinoRepo: EquinoRepository,
    private readonly identificadorRepo: IdentificadorRepository,
    private readonly historialRepo: HistorialRepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly ownerVal: OwnerValidator,
    private readonly equinoVal: EquinoValidator,
    private readonly legalHoldVal: LegalHoldValidator,
    private readonly formatVal: FormatValidator,
    private readonly uniqCheck: UniquenessChecker,
    private readonly dupDetect: DuplicateDetector,
    private readonly linkMgr: LinkingManager,
    private readonly verifyMgr: VerifyingManager,
    private readonly updateMgr: UpdatingManager,
    private readonly unlinkMgr: UnlinkingManager,
    private readonly reVerifyMgr: ReVerifyingManager,
    private readonly histMgr: HistoryManager,
    private readonly persistMgr: PersistenceManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly stakeholderNotif: StakeholderNotifier,
    private readonly uow: UnitOfWork
  ) {}
  
  public async vincularIdentificador(
    equinoId: UUID,
    command: VincularIdentificadorCommand,
    actor: ActorContext
  ): Promise<Result<IdentificadorResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value, 
        'uma:identificador:manage'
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
      
      // 5. Validar Legal Hold
      const legalHoldResult = await this.legalHoldVal.validateLegalHold(equino);
      if (legalHoldResult.isFailure) return Result.fail(legalHoldResult.error);
      
      // 6. Validar formato
      const formatResult = this.formatVal.validate(command.tipo, command.valor);
      if (formatResult.isFailure) return Result.fail(formatResult.error);
      
      // 7. Verificar unicidad
      const uniqResult = await this.uniqCheck.checkUniqueness(command.tipo, command.valor);
      if (uniqResult.isFailure) return Result.fail(uniqResult.error);
      
      // 8. Detectar duplicados fuzzy (UMA-05)
      const dupResult = await this.dupDetect.detectDuplicates(command.tipo, command.valor);
      if (dupResult.isFailure) return Result.fail(dupResult.error);
      if (dupResult.value.duplicadoProbable && dupResult.value.score > 0.95) {
        return Result.fail(new DuplicadoExactoError(dupResult.value.equinoIdExistente));
      }
      
      // 9. Verificación regulatoria (paralelo)
      const regResult = await this.verifyWithRegulatoryOrganisms(command);
      if (regResult.isFailure) {
        // Fallback graceful: continuar con flag pending_verification
        command.estadoVerificacion = 'Pendiente';
        command.flag = 'pending_verification';
      }
      
      // 10. Vincular identificador
      const linkResult = this.linkMgr.linkIdentifier(equino, command);
      if (linkResult.isFailure) return Result.fail(linkResult.error);
      const identificador = linkResult.value;
      
      // 11. Persistir datos
      const persistResult = await this.persistMgr.persistData(equino, identificador, tx);
      if (persistResult.isFailure) return Result.fail(persistResult.error);
      
      // 12. Publicar eventos
      const eventos = equino.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 13. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 14. Notificar stakeholders
      await this.stakeholderNotif.notifyStakeholders(identificador);
      
      // 15. Construir respuesta
      return Result.ok(this.buildResponse(identificador));
    });
  }
  
  public async desvincularIdentificador(
    equinoId: UUID,
    identificadorId: UUID,
    justificacionTexto: string,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1-5. Validaciones (igual que vincular)
      // ...
      
      // 6. Crear justificación
      const justificacionResult = JustificacionDesvinculacion.crear(
        justificacionTexto,
        actor.did
      );
      if (justificacionResult.isFailure) return Result.fail(justificacionResult.error);
      
      // 7. Desvincular identificador
      const unlinkResult = this.unlinkMgr.unlinkIdentifier(
        equino,
        identificador,
        justificacionResult.value
      );
      if (unlinkResult.isFailure) return Result.fail(unlinkResult.error);
      
      // 8-14. Persistir, eventos, sellado, notificaciones
      // ...
      
      return Result.ok(undefined);
    });
  }
  
  private async verifyWithRegulatoryOrganisms(
    command: VincularIdentificadorCommand
  ): Promise<Result<void, Error>> {
    const validations = [];
    
    if (command.tipo === 'Microchip') {
      validations.push(this.verifyMgr.verifyWithSENASA(command.valor));
    } else if (command.tipo === 'UELN') {
      validations.push(this.verifyMgr.verifyWithStudBook(command.valor));
    } else if (command.tipo === 'RegistroFEI') {
      validations.push(this.verifyMgr.verifyWithFEI(command.valor));
    }
    
    const results = await Promise.all(validations);
    const failed = results.find(r => r.isFailure);
    if (failed) return Result.fail(failed.error);
    
    return Result.ok(undefined);
  }
  
  private buildResponse(identificador: Identificador): IdentificadorResponse {
    return {
      id: identificador.id,
      tipo: identificador.tipo.valor,
      valor: identificador.valor,
      estadoVerificacion: identificador.estadoVerificacion.valor,
      organismoCertificador: identificador.organismoCertificador?.nombre || null,
      fechaVinculacion: identificador.fechaVinculacion,
      fechaVerificacion: identificador.fechaVerificacion,
      fechaProximaReVerificacion: identificador.fechaProximaReVerificacion,
      esPrincipal: identificador.esPrincipal,
      version: identificador.version,
    };
  }
}
```

### 7.2. Managers CRUD

#### **LinkingManager**

```typescript
// application/services/linking-manager.service.ts
export class LinkingManager {
  constructor(
    private readonly identificadorRepo: IdentificadorRepository,
    private readonly historialRepo: HistorialRepository,
    private readonly versionMgr: VersionManager
  ) {}
  
  public linkIdentifier(
    equino: Equino,
    command: VincularIdentificadorCommand
  ): Result<Identificador, Error> {
    // Crear identificador
    const identificadorResult = Identificador.crear({
      ...command,
      equinoId: equino.id,
    });
    if (identificadorResult.isFailure) return Result.fail(identificadorResult.error);
    
    const identificador = identificadorResult.value;
    
    // Crear entrada en historial
    const historialResult = HistorialIdentificadores.crear(
      'Vinculacion',
      null,
      identificador.toJSON(),
      null,
      command.actorDID,
      equino.id,
      identificador.id
    );
    if (historialResult.isFailure) return Result.fail(historialResult.error);
    
    // Incrementar versión del equino
    const versionResult = this.versionMgr.incrementVersion(equino);
    if (versionResult.isFailure) return Result.fail(versionResult.error);
    
    // Agregar identificador al equino
    equino.identificadores.push(identificador);
    equino.historialIdentificadores.push(historialResult.value);
    
    return Result.ok(identificador);
  }
}
```

#### **UnlinkingManager**

```typescript
// application/services/unlinking-manager.service.ts
export class UnlinkingManager {
  constructor(
    private readonly identificadorRepo: IdentificadorRepository,
    private readonly historialRepo: HistorialRepository,
    private readonly versionMgr: VersionManager,
    private readonly justVal: JustificationValidator
  ) {}
  
  public unlinkIdentifier(
    equino: Equino,
    identificador: Identificador,
    justificacion: JustificacionDesvinculacion
  ): Result<void, Error> {
    // 1. Validar seguridad de desvinculación
    const safeResult = this.validateSafeUnlink(equino, identificador);
    if (safeResult.isFailure) return Result.fail(safeResult.error);
    
    // 2. Validar justificación
    const justResult = this.justVal.validate(justificacion);
    if (justResult.isFailure) return Result.fail(justResult.error);
    
    // 3. Preservar datos anteriores
    const datosAnteriores = identificador.toJSON();
    
    // 4. Ejecutar soft delete
    const unlinkResult = identificador.desvincular(justificacion);
    if (unlinkResult.isFailure) return Result.fail(unlinkResult.error);
    
    // 5. Crear entrada en historial
    const historialResult = HistorialIdentificadores.crear(
      'Desvinculacion',
      datosAnteriores,
      identificador.toJSON(),
      justificacion.texto,
      justificacion.actorDID,
      equino.id,
      identificador.id
    );
    if (historialResult.isFailure) return Result.fail(historialResult.error);
    
    // 6. Incrementar versión del equino
    const versionResult = this.versionMgr.incrementVersion(equino);
    if (versionResult.isFailure) return Result.fail(versionResult.error);
    
    return Result.ok(undefined);
  }
  
  private validateSafeUnlink(
    equino: Equino,
    identificador: Identificador
  ): Result<void, Error> {
    // INV-UC04-006: No desvincular el único identificador verificado
    const verificados = equino.identificadores.filter(i => 
      i.estadoVerificacion.esVerificado() && i.id !== identificador.id
    );
    
    if (verificados.length === 0 && identificador.estadoVerificacion.esVerificado()) {
      return Result.fail(new UnsafeUnlinkError(identificador.id));
    }
    
    return Result.ok(undefined);
  }
}
```

#### **ReVerifyingManager**

```typescript
// application/services/re-verifying-manager.service.ts
export class ReVerifyingManager {
  constructor(
    private readonly identificadorRepo: IdentificadorRepository,
    private readonly senasaVal: SENASAValidator,
    private readonly studBookVal: StudBookValidator,
    private readonly feiVal: FEIValidator,
    private readonly jobScheduler: JobSchedulerClient
  ) {}
  
  public async schedulePeriodicReVerification(): Promise<Result<void, Error>> {
    // Programar job cada 12 meses
    const jobResult = await this.jobScheduler.scheduleJob({
      name: 'reVerificacionIdentificadores',
      cron: '0 0 1 */12 *', // Cada 12 meses
      handler: this.executePeriodicReVerification.bind(this),
    });
    
    if (jobResult.isFailure) return Result.fail(jobResult.error);
    return Result.ok(undefined);
  }
  
  public async executePeriodicReVerification(): Promise<Result<void, Error>> {
    // Obtener identificadores con re-verificación vencida
    const identificadoresResult = await this.identificadorRepo.findAllConReVerificacionVencida();
    if (identificadoresResult.isFailure) return Result.fail(identificadoresResult.error);
    
    const identificadores = identificadoresResult.value;
    const resultados = { exitosos: 0, fallidos: 0, pendientes: 0 };
    
    for (const identificador of identificadores) {
      try {
        const resultado = await this.reVerifyIdentifier(identificador);
        
        if (resultado.esExitoso()) {
          identificador.fechaVerificacion = new Date();
          identificador.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
          identificador.estadoVerificacion = EstadoVerificacion.crear('Verificado');
          resultados.exitosos++;
        } else {
          identificador.estadoVerificacion = EstadoVerificacion.crear('ReVerificacionFallida');
          resultados.fallidos++;
        }
        
        await this.identificadorRepo.save(identificador);
      } catch (error) {
        identificador.estadoVerificacion = EstadoVerificacion.crear('PendienteReVerificacion');
        resultados.pendientes++;
        await this.identificadorRepo.save(identificador);
      }
    }
    
    console.log(`Re-verificación completada: ${resultados.exitosos} exitosos, ${resultados.fallidos} fallidos, ${resultados.pendientes} pendientes`);
    
    return Result.ok(undefined);
  }
  
  public async requestOnDemandReVerification(
    equinoId: UUID,
    identificadorId: UUID,
    actorDID: DID
  ): Promise<Result<SolicitudReVerificacion, Error>> {
    const identificadorResult = await this.identificadorRepo.findById(identificadorId);
    if (identificadorResult.isFailure) return Result.fail(identificadorResult.error);
    
    const identificador = identificadorResult.value;
    
    if (!identificador.esVerificado()) {
      return Result.fail(new IdentificadorNoVerificadoError(identificadorId));
    }
    
    const solicitud = SolicitudReVerificacion.crear(
      identificadorId,
      'Manual',
      actorDID,
      equinoId
    );
    if (solicitud.isFailure) return Result.fail(solicitud.error);
    
    // Ejecutar re-verificación inmediatamente
    const resultado = await this.reVerifyIdentifier(identificador);
    await solicitud.value.procesar(resultado);
    
    return Result.ok(solicitud.value);
  }
  
  private async reVerifyIdentifier(
    identificador: Identificador
  ): Promise<ResultadoReVerificacion> {
    if (identificador.tipo.valor === 'Microchip') {
      const result = await this.senasaVal.validateMicrochip(identificador.valor);
      return result.isFailure 
        ? ResultadoReVerificacion.Fallido 
        : ResultadoReVerificacion.Exitoso;
    } else if (identificador.tipo.valor === 'UELN') {
      const result = await this.studBookVal.validateUELN(identificador.valor);
      return result.isFailure 
        ? ResultadoReVerificacion.Fallido 
        : ResultadoReVerificacion.Exitoso;
    } else if (identificador.tipo.valor === 'RegistroFEI') {
      const result = await this.feiVal.validateRegistroFEI(identificador.valor);
      return result.isFailure 
        ? ResultadoReVerificacion.Fallido 
        : ResultadoReVerificacion.Exitoso;
    }
    
    return ResultadoReVerificacion.ErrorTecnico;
  }
}
```

### 7.3. Validators

#### **FormatValidator (Strategy Pattern)**

```typescript
// application/services/format-validator.service.ts
export class FormatValidator {
  constructor(
    private readonly microchipVal: MicrochipValidator,
    private readonly uelnVal: UELNValidator,
    private readonly senasaFormatVal: SENASAFormatValidator,
    private readonly feiFormatVal: FEIFormatValidator,
    private readonly studBookFormatVal: StudBookFormatValidator,
    private readonly nombreRegistradoVal: NombreRegistradoValidator,
    private readonly tattooVal: TattooValidator
  ) {}
  
  public validate(tipo: TipoIdentificador, valor: string): Result<void, Error> {
    // Strategy Pattern: seleccionar validador específico por tipo
    const validator = this.getValidator(tipo);
    return validator.validate(valor);
  }
  
  private getValidator(tipo: TipoIdentificador): Validator {
    switch (tipo.valor) {
      case 'Microchip':
        return this.microchipVal;
      case 'UELN':
        return this.uelnVal;
      case 'RegistroSENASA':
        return this.senasaFormatVal;
      case 'RegistroFEI':
        return this.feiFormatVal;
      case 'RegistroStudBook':
        return this.studBookFormatVal;
      case 'NombreRegistrado':
        return this.nombreRegistradoVal;
      case 'Tattoo':
        return this.tattooVal;
      default:
        return new GenericValidator();
    }
  }
}

// application/validators/microchip-validator.service.ts
export class MicrochipValidator implements Validator {
  public validate(valor: string): Result<void, Error> {
    // INV: 15 dígitos numéricos
    if (!/^[0-9]{15}$/.test(valor)) {
      return Result.fail(new FormatoInvalidoError('Microchip debe tener 15 dígitos numéricos'));
    }
    
    // INV: Checksum Luhn
    if (!this.validarChecksumLuhn(valor)) {
      return Result.fail(new ChecksumInvalidoError('Checksum Luhn inválido'));
    }
    
    return Result.ok(undefined);
  }
  
  private validarChecksumLuhn(numero: string): boolean {
    let sum = 0;
    let isEven = false;
    
    for (let i = numero.length - 1; i >= 0; i--) {
      let digit = parseInt(numero[i], 10);
      
      if (isEven) {
        digit *= 2;
        if (digit > 9) {
          digit -= 9;
        }
      }
      
      sum += digit;
      isEven = !isEven;
    }
    
    return sum % 10 === 0;
  }
}

// application/validators/ueln-validator.service.ts
export class UELNValidator implements Validator {
  public validate(valor: string): Result<void, Error> {
    // INV: 15 caracteres alfanuméricos
    if (!/^[A-Z0-9]{15}$/.test(valor)) {
      return Result.fail(new FormatoInvalidoError('UELN debe tener 15 caracteres alfanuméricos'));
    }
    
    // INV: Estructura [País 3][Raza 3][Serial 9]
    const pais = valor.substring(0, 3);
    const raza = valor.substring(3, 6);
    const serial = valor.substring(6, 15);
    
    if (!/^[A-Z]{3}$/.test(pais)) {
      return Result.fail(new EstructuraInvalidaError('Código de país debe ser 3 letras'));
    }
    
    if (!/^[A-Z0-9]{3}$/.test(raza)) {
      return Result.fail(new EstructuraInvalidaError('Código de raza debe ser 3 alfanuméricos'));
    }
    
    if (!/^[0-9]{9}$/.test(serial)) {
      return Result.fail(new EstructuraInvalidaError('Número serial debe ser 9 dígitos'));
    }
    
    return Result.ok(undefined);
  }
}
```

#### **SENASAValidator (Circuit Breaker)**

```typescript
// application/services/senasa-validator.service.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class SENASAValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly senasaClient: SENASAClient
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5, // 50% fallos
        samplingDuration: 10000 // 10 segundos de muestreo
      });
  }
  
  public async validateMicrochip(microchip: string): Promise<Result<VerificacionResponse, Error>> {
    try {
      const response = await this.circuitBreaker.execute(() =>
        this.senasaClient.validateMicrochip(microchip)
      );
      
      if (!response.valido) {
        return Result.fail(new MicrochipInvalidoError(microchip));
      }
      
      return Result.ok(response);
    } catch (error) {
      // Fallback graceful: marcar como pendiente de verificación
      return Result.ok({
        valido: true,
        verificado: false,
        pendiente: true,
        motivo: 'SENASA no disponible',
      });
    }
  }
}
```

### 7.4. Specifications

```typescript
// application/specifications/formato-valido.specification.ts
export class FormatoValidoSpecification {
  constructor(private readonly formatVal: FormatValidator) {}
  
  public isSatisfiedBy(tipo: TipoIdentificador, valor: string): boolean {
    const result = this.formatVal.validate(tipo, valor);
    return result.isSuccess;
  }
}

// application/specifications/unicidad-global.specification.ts
export class UnicidadGlobalSpecification {
  constructor(private readonly uniqCheck: UniquenessChecker) {}
  
  public async isSatisfiedBy(tipo: TipoIdentificador, valor: string): Promise<boolean> {
    const result = await this.uniqCheck.checkUniqueness(tipo, valor);
    return result.isSuccess;
  }
}

// application/specifications/desvinculacion-segura.specification.ts
export class DesvinculacionSeguraSpecification {
  public isSatisfiedBy(equino: Equino, identificador: Identificador): boolean {
    const verificados = equino.identificadores.filter(i => 
      i.estadoVerificacion.esVerificado() && i.id !== identificador.id
    );
    
    // No se puede desvincular si es el único verificado
    if (verificados.length === 0 && identificador.estadoVerificacion.esVerificado()) {
      return false;
    }
    
    return true;
  }
}

// application/specifications/justificacion-suficiente.specification.ts
export class JustificacionSuficienteSpecification {
  public isSatisfiedBy(justificacion: JustificacionDesvinculacion): boolean {
    return justificacion.tieneLongitudMinima();
  }
}
```

### 7.5. DTOs

```typescript
// application/dtos/vincular-identificador.command.ts
export class VincularIdentificadorCommand {
  constructor(
    public readonly equinoId: UUID,
    public readonly tipo: TipoIdentificadorEnum,
    public readonly valor: string,
    public readonly organismoCertificador?: string,
    public readonly metadata?: JSONB,
    public readonly esPrincipal?: boolean,
    public readonly actorDID: DID,
    public readonly tenantId: UUID
  ) {}
  
  public static fromDTO(dto: VincularIdentificadorDTO, actor: ActorContext): VincularIdentificadorCommand {
    return new VincularIdentificadorCommand(
      dto.equinoId,
      dto.tipo as TipoIdentificadorEnum,
      dto.valor,
      dto.organismo_certificador,
      dto.metadata,
      dto.es_principal,
      actor.did,
      actor.tenantId
    );
  }
}

// application/dtos/actualizar-identificador.command.ts
export class ActualizarIdentificadorCommand {
  constructor(
    public readonly equinoId: UUID,
    public readonly identificadorId: UUID,
    public readonly organismoCertificador?: string,
    public readonly metadata?: JSONB,
    public readonly esPrincipal?: boolean,
    public readonly justificacion: string,
    public readonly actorDID: DID
  ) {}
  
  public get camposActualizados(): string[] {
    const campos: string[] = [];
    if (this.organismoCertificador !== undefined) campos.push('organismoCertificador');
    if (this.metadata !== undefined) campos.push('metadata');
    if (this.esPrincipal !== undefined) campos.push('esPrincipal');
    return campos;
  }
  
  public get datosAnteriores(): JSONB {
    // Se obtiene de la BD antes de actualizar
    return {};
  }
  
  public get datosNuevos(): JSONB {
    return {
      organismoCertificador: this.organismoCertificador,
      metadata: this.metadata,
      esPrincipal: this.esPrincipal,
    };
  }
}

// application/dtos/identificador-response.dto.ts
export class IdentificadorResponse {
  constructor(
    public readonly id: UUID,
    public readonly tipo: TipoIdentificadorEnum,
    public readonly valor: string,
    public readonly estadoVerificacion: EstadoVerificacionEnum,
    public readonly organismoCertificador: string | null,
    public readonly fechaVinculacion: DateTime,
    public readonly fechaVerificacion: DateTime | null,
    public readonly fechaProximaReVerificacion: DateTime | null,
    public readonly esPrincipal: boolean,
    public readonly version: number
  ) {}
  
  public static fromEntity(identificador: Identificador): IdentificadorResponse {
    return new IdentificadorResponse(
      identificador.id,
      identificador.tipo.valor,
      identificador.valor,
      identificador.estadoVerificacion.valor,
      identificador.organismoCertificador?.nombre || null,
      identificador.fechaVinculacion,
      identificador.fechaVerificacion,
      identificador.fechaProximaReVerificacion,
      identificador.esPrincipal,
      identificador.version
    );
  }
}

// application/dtos/historial-response.dto.ts
export class HistorialResponse {
  constructor(
    public readonly entries: HistorialEntry[],
    public readonly total: number
  ) {}
}

export class HistorialEntry {
  constructor(
    public readonly id: UUID,
    public readonly identificadorId: UUID,
    public readonly tipoCambio: TipoCambioHistorialEnum,
    public readonly datosAnteriores: JSONB | null,
    public readonly datosNuevos: JSONB,
    public readonly justificacion: string | null,
    public readonly actorDID: DID,
    public readonly fechaCambio: DateTime,
    public readonly firmaPQC: FirmaHibrida
  ) {}
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-identificador.repository.ts
import { IdentificadorRepository } from '../../domain/ports/identificador-repository.port';
import { Identificador } from '../../domain/entities/identificador.entity';
import { Pool } from 'pg';

export class PostgreSQLIdentificadorRepository implements IdentificadorRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(identificador: Identificador): Promise<Result<void, Error>> {
    const client = await this.pool.connect();
    
    try {
      await client.query('BEGIN');
      
      const query = `
        INSERT INTO uma.identificadores (
          id, equino_id, tipo, valor, estado_verificacion,
          organismo_certificador_id, fecha_vinculacion, fecha_verificacion,
          fecha_proxima_reverificacion, es_principal, metadata, version,
          activo, deleted_at
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14
        )
        ON CONFLICT (id) DO UPDATE SET
          estado_verificacion = EXCLUDED.estado_verificacion,
          organismo_certificador_id = EXCLUDED.organismo_certificador_id,
          fecha_verificacion = EXCLUDED.fecha_verificacion,
          fecha_proxima_reverificacion = EXCLUDED.fecha_proxima_reverificacion,
          es_principal = EXCLUDED.es_principal,
          metadata = EXCLUDED.metadata,
          version = EXCLUDED.version,
          activo = EXCLUDED.activo,
          deleted_at = EXCLUDED.deleted_at,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        identificador.id,
        identificador.equinoId,
        identificador.tipo.valor,
        identificador.valor,
        identificador.estadoVerificacion.valor,
        identificador.organismoCertificador?.id || null,
        identificador.fechaVinculacion,
        identificador.fechaVerificacion,
        identificador.fechaProximaReVerificacion,
        identificador.esPrincipal,
        JSON.stringify(identificador.metadata),
        identificador.version,
        identificador.activo,
        identificador.deletedAt,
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
  
  public async findById(id: UUID): Promise<Result<Identificador, Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.identificadores WHERE id = $1 AND deleted_at IS NULL',
      [id]
    );
    
    if (result.rows.length === 0) {
      return Result.fail(new IdentificadorNoEncontradoError(id));
    }
    
    return Result.ok(this.mapRowToEntity(result.rows[0]));
  }
  
  public async findByTipoYValor(
    tipo: TipoIdentificador,
    valor: string
  ): Promise<Result<Identificador | null, Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.identificadores WHERE tipo = $1 AND valor = $2 AND deleted_at IS NULL',
      [tipo.valor, valor]
    );
    
    if (result.rows.length === 0) {
      return Result.ok(null);
    }
    
    return Result.ok(this.mapRowToEntity(result.rows[0]));
  }
  
  public async findAllConReVerificacionVencida(): Promise<Result<Identificador[], Error>> {
    const result = await this.pool.query(
      `SELECT * FROM uma.identificadores 
       WHERE estado_verificacion = 'Verificado' 
       AND fecha_proxima_reverificacion < NOW()
       AND deleted_at IS NULL`
    );
    
    return Result.ok(result.rows.map(row => this.mapRowToEntity(row)));
  }
  
  public async softDelete(id: UUID): Promise<Result<void, Error>> {
    await this.pool.query(
      `UPDATE uma.identificadores 
       SET deleted_at = NOW(), activo = false, updated_at = NOW()
       WHERE id = $1`,
      [id]
    );
    
    return Result.ok(undefined);
  }
  
  private mapRowToEntity(row: any): Identificador {
    return Identificador.fromPersistence(row);
  }
}
```

### 8.2. Client Adapters

#### **SENASAClient**

```typescript
// infrastructure/clients/senasa.client.ts
export class SENASAClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async validateMicrochip(microchip: string): Promise<Result<SENASAResponse, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/microchips/verificar`,
        { microchip },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Payload-Signature': this.signPayload(microchip),
            'X-Request-Nonce': crypto.randomUUID(),
            'Content-Type': 'application/json',
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new SENASAValidationError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new SENASAConnectionError(error));
    }
  }
  
  public async notifyVinculacion(
    identificadorId: UUID,
    microchip: string
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/regularizaciones/notificar`,
        { identificadorId, microchip },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new SENASANotificationError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new SENASAConnectionError(error));
    }
  }
  
  private signPayload(payload: string): string {
    const hmac = crypto.createHmac('sha256', this.apiKey);
    hmac.update(payload);
    return hmac.digest('hex');
  }
}
```

#### **UMA05Client (Duplicate Detection)**

```typescript
// infrastructure/clients/uma05.client.ts
export class UMA05Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string
  ) {}
  
  public async detectDuplicates(
    tipo: string,
    valor: string
  ): Promise<Result<DeteccionDuplicadosResponse, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/duplicados/detectar`,
        { tipo, valor },
        {
          timeout: 500,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA05Error(response.status));
      }
      
      return Result.ok({
        score: response.data.score,
        duplicadoProbable: response.data.score > 0.80,
        duplicadoExacto: response.data.score > 0.95,
        equinoIdExistente: response.data.equinoId,
        requiereRevisionManual: response.data.score > 0.80 && response.data.score <= 0.95,
      });
    } catch (error) {
      // Fallback a detección local de duplicados exactos
      return Result.ok({
        score: 0,
        duplicadoProbable: false,
        duplicadoExacto: false,
        equinoIdExistente: null,
        requiereRevisionManual: false,
      });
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
    if (event instanceof IdentificadorVinculado) {
      return 'uma.identificadores.vinculados';
    } else if (event instanceof IdentificadorVerificado) {
      return 'uma.identificadores.verificados';
    } else if (event instanceof IdentificadorActualizado) {
      return 'uma.identificadores.actualizados';
    } else if (event instanceof IdentificadorDesvinculado) {
      return 'uma.identificadores.desvinculados';
    } else if (event instanceof IdentificadorReVerificado) {
      return 'uma.identificadores.reverificados';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/identificador.controller.ts
import { Controller, Post, Get, Patch, Delete, Param, Body, Headers, Query } from '@nestjs/common';
import { IdentifierManagementCoordinator } from '../../application/services/identifier-management-coordinator.service';
import { VincularIdentificadorDTO } from '../dtos/vincular-identificador.dto';
import { ActualizarIdentificadorDTO } from '../dtos/actualizar-identificador.dto';
import { DesvincularDTO } from '../dtos/desvincular.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/equinos/:equinoId/identificadores')
export class IdentificadorController {
  constructor(
    private readonly coordinator: IdentifierManagementCoordinator
  ) {}
  
  @Post()
  async vincular(
    @Param('equinoId') equinoId: string,
    @Body() dto: VincularIdentificadorDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = VincularIdentificadorCommand.fromDTO(
      { ...dto, equinoId },
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.vincularIdentificador(
      equinoId,
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 201,
      body: result.value,
      headers: {
        'Location': `/v1/equinos/${equinoId}/identificadores/${result.value.id}`,
        'X-Hayate-Signature': result.value.signature,
        'X-Hayate-PQC-Signature': result.value.pqcSignature,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Get()
  async listar(
    @Param('equinoId') equinoId: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.listarIdentificadores(
      equinoId,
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
  
  @Get(':id')
  async obtener(
    @Param('equinoId') equinoId: string,
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.obtenerIdentificador(
      equinoId,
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
  
  @Patch(':id')
  async actualizar(
    @Param('equinoId') equinoId: string,
    @Param('id') id: string,
    @Body() dto: ActualizarIdentificadorDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = ActualizarIdentificadorCommand.fromDTO(
      { ...dto, equinoId, identificadorId: id },
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.actualizarIdentificador(
      equinoId,
      id,
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { message: 'Identificador actualizado exitosamente' },
    };
  }
  
  @Delete(':id')
  async desvincular(
    @Param('equinoId') equinoId: string,
    @Param('id') id: string,
    @Body() dto: DesvincularDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.desvincularIdentificador(
      equinoId,
      id,
      dto.justificacion,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { message: 'Identificador desvinculado exitosamente' },
    };
  }
  
  @Post(':id/reverify')
  async reVerificar(
    @Param('equinoId') equinoId: string,
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.solicitarReVerificacion(
      equinoId,
      id,
      'Manual',
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { message: 'Re-verificación solicitada exitosamente' },
    };
  }
  
  @Get('historial')
  async consultarHistorial(
    @Param('equinoId') equinoId: string,
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const filtros = FiltrosHistorial.fromQueryParams(queryParams);
    
    const result = await this.coordinator.consultarHistorial(
      equinoId,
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
  
  private mapError(error: Error): Response {
    if (error instanceof FormatoInvalidoError) {
      return { status: 400, body: { code: 'VALIDATION_ERROR', message: error.message } };
    } else if (error instanceof DuplicadoError) {
      return { status: 409, body: { code: 'DUPLICATE_RESOURCE', message: error.message } };
    } else if (error instanceof IdentificadorNoEncontradoError) {
      return { status: 404, body: { code: 'IDENTIFICADOR_NOT_FOUND', message: error.message } };
    } else if (error instanceof EquinoNoEncontradoError) {
      return { status: 404, body: { code: 'EQUINO_NOT_FOUND', message: error.message } };
    } else if (error instanceof EstadoInvalidoError) {
      return { status: 409, body: { code: 'INVALID_STATE', message: error.message } };
    } else if (error instanceof LegalHoldActivoError) {
      return { status: 403, body: { code: 'LEGAL_HOLD_ACTIVE', message: error.message } };
    } else if (error instanceof UnsafeUnlinkError) {
      return { status: 422, body: { code: 'UNSAFE_UNLINK', message: error.message } };
    } else if (error instanceof JustificacionInsuficienteError) {
      return { status: 400, body: { code: 'JUSTIFICACION_INSUFICIENTE', message: error.message } };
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

| Patrón | Aplicación en UC04 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | Equino controla CRUD de identificadores | Consistencia transaccional |
| **Entity** | Identificador, HistorialIdentificadores, etc. | Identidad única y ciclo de vida |
| **Value Object** | TipoIdentificador, EstadoVerificacion, Microchip, etc. | Inmutabilidad y validación encapsulada |
| **Domain Event** | IdentificadorVinculado, Verificado, etc. | Desacoplamiento y audit trail |
| **Repository** | IdentificadorRepository, HistorialRepository | Abstracción de persistencia |
| **Factory** | IdentificadorFactory, HistorialFactory | Creación compleja encapsulada |
| **Service (Domain)** | FormatValidator, JustificationValidator | Lógica de dominio reutilizable |
| **Service (Application)** | IdentifierManagementCoordinator | Orquestación de casos de uso |
| **Specification** | FormatoValido, UnicidadGlobal, etc. | Validaciones reutilizables |
| **Strategy** | FormatValidator con validadores por tipo | Extensibilidad sin modificación |
| **Circuit Breaker** | SENASAValidator, StudBookValidator, FEIValidator | Resiliencia ante fallos externos |
| **Unit of Work** | PersistenceManager | Transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | HistorialIdentificadores con triggers | Inmutabilidad y audit trail |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Builder** | IdentificadorBuilder | Construcción compleja |
| **Adapter** | SENASAClient, StudBookClient, FEIClient | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Format → Uniqueness → Regulatory) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Result/Either** | Result<T, E> para errores | Manejo explícito de errores |

### 10.2. Patrones Específicos de UC04

#### **CRUD Managers Pattern**

```typescript
// Patrón específico para separar responsabilidades CRUD
abstract class CRUDManager {
  constructor(
    protected readonly identificadorRepo: IdentificadorRepository,
    protected readonly historialRepo: HistorialRepository,
    protected readonly versionMgr: VersionManager
  ) {}
  
  abstract execute(equino: Equino, ...args: any[]): Result<any, Error>;
  
  protected createHistorialEntry(
    tipoCambio: TipoCambioHistorialEnum,
    datosAnteriores: JSONB | null,
    datosNuevos: JSONB,
    justificacion: string | null,
    actorDID: DID,
    equinoId: UUID,
    identificadorId: UUID
  ): Result<HistorialIdentificadores, Error> {
    return HistorialIdentificadores.crear(
      tipoCambio,
      datosAnteriores,
      datosNuevos,
      justificacion,
      actorDID,
      equinoId,
      identificadorId
    );
  }
  
  protected incrementVersion(equino: Equino): Result<void, Error> {
    return this.versionMgr.incrementVersion(equino);
  }
}

class LinkingManager extends CRUDManager {
  public execute(equino: Equino, command: VincularIdentificadorCommand): Result<Identificador, Error> {
    // Lógica específica de vinculación
  }
}

class VerifyingManager extends CRUDManager {
  public execute(equino: Equino, identificadorId: UUID, organismo: Organismo): Result<void, Error> {
    // Lógica específica de verificación
  }
}

class UpdatingManager extends CRUDManager {
  public execute(equino: Equino, identificadorId: UUID, command: ActualizarIdentificadorCommand): Result<void, Error> {
    // Lógica específica de actualización
  }
}

class UnlinkingManager extends CRUDManager {
  public execute(equino: Equino, identificadorId: UUID, justificacion: JustificacionDesvinculacion): Result<void, Error> {
    // Lógica específica de desvinculación
  }
}

class ReVerifyingManager extends CRUDManager {
  public execute(equino: Equino, identificadorId: UUID): Result<void, Error> {
    // Lógica específica de re-verificación
  }
}
```

#### **Circuit Breaker Pattern**

```typescript
// Circuit Breaker para APIs regulatorias externas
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

#### **Optimistic Locking Pattern**

```typescript
// Optimistic Locking para prevenir race conditions
class VersionManager {
  public async incrementVersion(entity: Entity): Promise<Result<void, Error>> {
    entity.version += 1;
    return Result.ok(undefined);
  }
  
  public async checkVersion(entity: Entity, dbVersion: number): Promise<Result<void, Error>> {
    if (entity.version !== dbVersion) {
      return Result.fail(new OptimisticLockingError(entity.version, dbVersion));
    }
    return Result.ok(undefined);
  }
}

// Uso en Repository
class PostgreSQLIdentificadorRepository {
  public async save(identificador: Identificador): Promise<Result<void, Error>> {
    const result = await this.pool.query(
      `UPDATE uma.identificadores 
       SET ... , version = $2
       WHERE id = $1 AND version = $2 - 1`,
      [identificador.id, identificador.version]
    );
    
    if (result.rowCount === 0) {
      return Result.fail(new OptimisticLockingError());
    }
    
    return Result.ok(undefined);
  }
}
```

#### **Append-Only Pattern**

```typescript
// Append-Only para historial inmutable
class HistorialIdentificadores extends Entity {
  public esInmutable(): boolean {
    return true;
  }
}

// Trigger en PostgreSQL para prevenir modificaciones
CREATE OR REPLACE FUNCTION uma.prevent_historial_update()
RETURNS TRIGGER AS $$
BEGIN
  RAISE EXCEPTION 'No se permite modificar historial_identificadores. Tabla es append-only.';
  RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER historial_identificadores_no_update
  BEFORE UPDATE ON uma.historial_identificadores
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_identificadores_no_delete
  BEFORE DELETE ON uma.historial_identificadores
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();
```

---

## 11. Relaciones entre Clases

### 11.1. Diagrama de Relaciones

```plantuml
@startuml UC04_Class_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre Clases — UC04 (疾風)

Equino "1" *-- "0..*" Identificador : "tiene"
Equino "1" *-- "0..*" HistorialIdentificadores : "registra"
Equino "1" *-- "0..*" OrganismoCertificador : "certificado por"
Equino "1" *-- "0..*" AlertaReVerificacion : "programa"
Equino "1" *-- "0..*" SolicitudReVerificacion : "solicita"

Identificador "1" -- "1" TipoIdentificador : "tiene tipo"
Identificador "1" -- "1" EstadoVerificacion : "tiene estado"
Identificador "0..1" -- "0..1" Microchip : "puede ser"
Identificador "0..1" -- "0..1" UELN : "puede ser"
Identificador "0..1" -- "0..1" RegistroSENASA : "puede ser"
Identificador "0..1" -- "0..1" RegistroFEI : "puede ser"
Identificador "0..1" -- "0..1" RegistroStudBook : "puede ser"
Identificador "0..1" -- "0..1" OrganismoCertificador : "certificado por"
Identificador "0..1" -- "0..*" HistorialIdentificadores : "historial"
Identificador "0..1" -- "0..*" AlertaReVerificacion : "alertas"
Identificador "0..1" -- "0..*" SolicitudReVerificacion : "solicitudes"
Identificador "0..1" -- "0..1" JustificacionDesvinculacion : "desvinculado con"
Identificador "1" -- "0..*" AtributoVersionado : "versiones"

HistorialIdentificadores "1" -- "1" FirmaHibrida : "firmado con"

IdentifierManagementCoordinator --> AuthenticationValidator
IdentifierManagementCoordinator --> AuthorizationValidator
IdentifierManagementCoordinator --> OwnerValidator
IdentifierManagementCoordinator --> EquinoValidator
IdentifierManagementCoordinator --> LegalHoldValidator
IdentifierManagementCoordinator --> FormatValidator
IdentifierManagementCoordinator --> UniquenessChecker
IdentifierManagementCoordinator --> DuplicateDetector
IdentifierManagementCoordinator --> LinkingManager
IdentifierManagementCoordinator --> VerifyingManager
IdentifierManagementCoordinator --> UpdatingManager
IdentifierManagementCoordinator --> UnlinkingManager
IdentifierManagementCoordinator --> ReVerifyingManager
IdentifierManagementCoordinator --> HistoryManager
IdentifierManagementCoordinator --> PersistenceManager
IdentifierManagementCoordinator --> EventPublisher
IdentifierManagementCoordinator --> SealingManager
IdentifierManagementCoordinator --> StakeholderNotifier

FormatValidator --> MicrochipValidator
FormatValidator --> UELNValidator
FormatValidator --> SENASAFormatValidator
FormatValidator --> FEIFormatValidator
FormatValidator --> StudBookFormatValidator

VerifyingManager --> SENASAValidator
VerifyingManager --> StudBookValidator
VerifyingManager --> FEIValidator

ReVerifyingManager --> SENASAValidator
ReVerifyingManager --> StudBookValidator
ReVerifyingManager --> FEIValidator

UnlinkingManager --> JustificationValidator
LinkingManager --> VersionManager
UpdatingManager --> VersionManager
UnlinkingManager --> VersionManager

SENASAValidator --> SENASAClient
StudBookValidator --> StudBookClient
FEIValidator --> FEIClient
DuplicateDetector --> UMA05Client
ReVerifyingManager --> JobSchedulerClient

PersistenceManager --> IdentificadorRepository
PersistenceManager --> HistorialRepository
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
| **Equino → Identificador** | Composición | 0..* | Un equino tiene múltiples identificadores |
| **Equino → HistorialIdentificadores** | Composición | 0..* | Un equino tiene historial de cambios |
| **Equino → OrganismoCertificador** | Asociación | 0..* | Un equino puede ser certificado por múltiples organismos |
| **Equino → AlertaReVerificacion** | Composición | 0..* | Un equino tiene múltiples alertas programadas |
| **Equino → SolicitudReVerificacion** | Composición | 0..* | Un equino tiene múltiples solicitudes |
| **Identificador → TipoIdentificador** | Asociación | 1..1 | Un identificador tiene un tipo |
| **Identificador → EstadoVerificacion** | Asociación | 1..1 | Un identificador tiene un estado |
| **Identificador → Microchip/UELN/etc.** | Asociación | 0..1 | Puede ser un tipo específico |
| **Identificador → OrganismoCertificador** | Asociación | 0..1 | Certificado por un organismo |
| **Identificador → HistorialIdentificadores** | Composición | 0..* | Historial de cambios |
| **Identificador → AlertaReVerificacion** | Composición | 0..* | Alertas de re-verificación |
| **Identificador → SolicitudReVerificacion** | Composición | 0..* | Solicitudes de re-verificación |
| **Identificador → JustificacionDesvinculacion** | Asociación | 0..1 | Justificación de desvinculación |
| **Identificador → AtributoVersionado** | Composición | 0..* | Versiones del identificador |
| **HistorialIdentificadores → FirmaHibrida** | Composición | 1..1 | Firmado con PQC |
| **IdentifierManagementCoordinator → Validators/Managers** | Dependencia | 1..* | Usa múltiples servicios |
| **FormatValidator → SpecificValidators** | Dependencia | 1..* | Strategy pattern |
| **VerifyingManager → RegulatoryValidators** | Dependencia | 1..3 | Usa validators regulatorios |
| **ReVerifyingManager → RegulatoryValidators** | Dependencia | 1..3 | Usa validators regulatorios |
| **UnlinkingManager → JustificationValidator** | Dependencia | 1..1 | Valida justificación |
| **LinkingManager/UpdatingManager/UnlinkingManager → VersionManager** | Dependencia | 1..1 | Gestiona versionado |
| **SENASAValidator → SENASAClient** | Dependencia | 1..1 | Cliente HTTP |
| **StudBookValidator → StudBookClient** | Dependencia | 1..1 | Cliente HTTP |
| **FEIValidator → FEIClient** | Dependencia | 1..1 | Cliente HTTP |
| **DuplicateDetector → UMA05Client** | Dependencia | 1..1 | Cliente HTTP |
| **ReVerifyingManager → JobSchedulerClient** | Dependencia | 1..1 | Cliente de scheduling |
| **PersistenceManager → Repositories** | Dependencia | 1..* | Usa repositorios |
| **EventPublisher → KafkaEventPublisher** | Implementación | 1..1 | Implementa port |
| **SealingManager → KIZUSHIClient** | Dependencia | 1..1 | Cliente gRPC |
| **StakeholderNotifier → Clients** | Dependencia | 1..5 | Usa múltiples clientes |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc04-invariants.ts
export class InvarianteUC04 {
  // INV-UC04-001: Estado vital Activo
  public static asegurarEstadoActivo(equino: Equino): void {
    if (equino.estadoVital.valor !== 'Activo') {
      throw new InvarianteVioladoError(`Equino debe estar en estado Activo, recibido: ${equino.estadoVital}`);
    }
  }
  
  // INV-UC04-002: Al menos un identificador verificado
  public static asegurarAlMenosUnIdentificadorVerificado(equino: Equino): void {
    const verificados = equino.identificadores.filter(i => i.estadoVerificacion.esVerificado());
    if (verificados.length < 1) {
      throw new InvarianteVioladoError('Equino debe tener al menos un identificador verificado');
    }
  }
  
  // INV-UC04-003: Unicidad global de identificadores
  public static async asegurarUnicidadGlobal(
    identificador: Identificador,
    repository: IdentificadorRepository
  ): Promise<void> {
    const existente = await repository.findByTipoYValor(identificador.tipo, identificador.valor);
    if (existente && existente.value && existente.value.equinoId !== identificador.equinoId) {
      throw new InvarianteVioladoError(`Identificador ${identificador.tipo}:${identificador.valor} ya existe en otro equino`);
    }
  }
  
  // INV-UC04-004: Formato válido por tipo
  public static asegurarFormatoValido(identificador: Identificador): void {
    if (!identificador.tipo.validar(identificador.valor)) {
      throw new InvarianteVioladoError(`Formato inválido para tipo ${identificador.tipo}: ${identificador.valor}`);
    }
  }
  
  // INV-UC04-005: Historial inmutable
  public static asegurarHistorialInmutable(historial: HistorialIdentificadores[]): void {
    const fechasFuturas = historial.filter(h => h.fechaCambio > new Date());
    if (fechasFuturas.length > 0) {
      throw new InvarianteVioladoError('Historial no puede tener fechas futuras');
    }
  }
  
  // INV-UC04-006: Desvinculación segura
  public static asegurarDesvinculacionSegura(equino: Equino, identificador: Identificador): void {
    const verificados = equino.identificadores.filter(i => 
      i.estadoVerificacion.esVerificado() && i.id !== identificador.id
    );
    if (verificados.length === 0 && identificador.estadoVerificacion.esVerificado()) {
      throw new InvarianteVioladoError('No se puede desvincular el único identificador verificado');
    }
  }
  
  // INV-UC04-007: Justificación obligatoria
  public static asegurarJustificacionSuficiente(justificacion: JustificacionDesvinculacion): void {
    if (!justificacion.tieneLongitudMinima()) {
      throw new InvarianteVioladoError('Justificación debe tener al menos 50 caracteres');
    }
  }
  
  // INV-UC04-008: Versionado positivo
  public static asegurarVersionadoPositivo(entity: Entity): void {
    if (entity.version < 0) {
      throw new InvarianteVioladoError(`Versión debe ser >= 0, recibido: ${entity.version}`);
    }
  }
  
  // INV-UC04-009: Timestamps consistentes
  public static asegurarTimestampsConsistentes(entity: Entity): void {
    if (entity.createdAt > entity.updatedAt) {
      throw new InvarianteVioladoError(`createdAt debe ser <= updatedAt`);
    }
  }
  
  // INV-UC04-010: Tenant isolation
  public static asegurarTenantIsolation(equino: Equino, actor: ActorContext): void {
    if (equino.tenantId !== actor.tenantId) {
      throw new InvarianteVioladoError(`Equino pertenece a otro tenant`);
    }
  }
  
  // INV-UC04-011: Sin Legal Hold activo
  public static asegurarSinLegalHold(equino: Equino): void {
    if (equino.legalHoldActivo) {
      throw new InvarianteVioladoError('No se puede gestionar identificadores con Legal Hold activo');
    }
  }
  
  // INV-UC04-012: Re-verificación programada
  public static asegurarReVerificacionProgramada(equino: Equino): void {
    const verificados = equino.identificadores.filter(i => i.estadoVerificacion.esVerificado());
    const sinProgramar = verificados.filter(i => i.fechaProximaReVerificacion === null);
    if (sinProgramar.length > 0) {
      throw new InvarianteVioladoError('Todos los identificadores verificados deben tener próxima re-verificación programada');
    }
  }
  
  // INV-UC04-013: Organismos válidos
  public static asegurarOrganismosValidos(organismos: OrganismoCertificador[]): void {
    const invalidos = organismos.filter(o => !Object.values(OrganismoCertificadorEnum).includes(o.tipo));
    if (invalidos.length > 0) {
      throw new InvarianteVioladoError(`Organismos inválidos: ${invalidos.map(o => o.tipo).join(', ')}`);
    }
  }
  
  // INV-UC04-014: Soft delete preservado
  public static asegurarSoftDeletePreservado(identificador: Identificador): void {
    if (identificador.deletedAt && identificador.activo) {
      throw new InvarianteVioladoError(`Si deletedAt != null, activo debe ser false`);
    }
  }
  
  // INV-UC04-015: Eventos sellados
  public static asegurarEventosSellados(eventos: DomainEvent[]): void {
    const sinFirmar = eventos.filter(e => !e.firmaPQC || !e.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }
  
  // INV-UC04-016: Audit trail completo
  public static asegurarAuditTrailCompleto(equino: Equino, cambiosRealizados: number): void {
    if (equino.historialIdentificadores.length < cambiosRealizados) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC04-017: Optimistic locking
  public static asegurarOptimisticLocking(entity: Entity, dbVersion: number): void {
    if (entity.version !== dbVersion) {
      throw new InvarianteVioladoError(`Optimistic locking failed: expected ${dbVersion}, got ${entity.version}`);
    }
  }
  
  // INV-UC04-018: Integración UMA-05
  public static async asegurarIntegracionUMA05(
    identificador: Identificador,
    uma05Client: UMA05Client
  ): Promise<void> {
    const duplicados = await uma05Client.detectDuplicates(identificador.tipo.valor, identificador.valor);
    if (duplicados.duplicadoExacto) {
      throw new InvarianteVioladoError(`Duplicado exacto detectado con equino ${duplicados.equinoIdExistente}`);
    }
  }
  
  // INV-UC04-019: Fallback regulatorio
  public static asegurarFallbackRegulatorio(identificadores: Identificador[]): void {
    const pendientes = identificadores.filter(i => i.estadoVerificacion.esPendiente());
    pendientes.forEach(i => {
      if (!i.metadata?.flag || i.metadata.flag !== 'pending_verification') {
        throw new InvarianteVioladoError(`Identificador pendiente debe tener flag pending_verification`);
      }
    });
  }
  
  // INV-UC04-020: PII encryption
  public static asegurarPIIEncryption(entity: Entity): void {
    // Verificación a nivel de infraestructura (PostgreSQL TDE)
  }
  
  // INV-UC04-021: Publication firewall
  public static asegurarPublicationFirewall(entity: Entity): void {
    // Verificación a nivel de vista SQL
  }
  
  // INV-UC04-022: Consentimiento vigente
  public static asegurarConsentimientoVigente(actor: ActorContext, equino: Equino): void {
    // Verificación a nivel de HITO
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc04-business-rules.ts
export class ReglasNegocioUC04 {
  // BR-UC04-001: Vinculación con validación de formato
  public static validarFormatoIdentificador(
    tipo: TipoIdentificador,
    valor: string
  ): Result<void, Error> {
    if (!tipo.validar(valor)) {
      return Result.fail(new FormatoInvalidoError(tipo, valor));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC04-002: Vinculación con verificación de unicidad
  public static async verificarUnicidadGlobal(
    tipo: TipoIdentificador,
    valor: string,
    repository: IdentificadorRepository
  ): Promise<Result<void, Error>> {
    const existente = await repository.findByTipoYValor(tipo, valor);
    if (existente && existente.value) {
      return Result.fail(new DuplicadoError(tipo, valor, existente.value.equinoId));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC04-003: Vinculación con verificación regulatoria
  public static async verificarConOrganismo(
    identificador: Identificador,
    organismo: OrganismoCertificador
  ): Promise<Result<VerificacionResponse, Error>> {
    try {
      const response = await organismo.verificarIdentificador(identificador.valor);
      return Result.ok(response);
    } catch (error) {
      // BR-UC04-004: Fallback graceful
      return Result.ok({
        valido: true,
        verificado: false,
        pendiente: true,
        motivo: 'Organismo no disponible',
      });
    }
  }
  
  // BR-UC04-005: Re-verificación periódica automática
  public static async ejecutarReVerificacionPeriodica(
    jobScheduler: JobScheduler,
    repository: IdentificadorRepository
  ): Promise<Result<void, Error>> {
    const identificadores = await repository.findAllConReVerificacionVencida();
    
    for (const identificador of identificadores.value) {
      const resultado = await ReglasNegocioUC04.verificarConOrganismo(
        identificador,
        identificador.organismoCertificador
      );
      
      if (resultado.isSuccess && resultado.value.verificado) {
        identificador.estadoVerificacion = EstadoVerificacion.crear('Verificado');
        identificador.fechaVerificacion = new Date();
        identificador.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
      } else {
        identificador.estadoVerificacion = EstadoVerificacion.crear('ReVerificacionFallida');
      }
      
      await repository.save(identificador);
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC04-009: Desvinculación con justificación obligatoria
  public static validarJustificacionDesvinculacion(
    justificacion: JustificacionDesvinculacion
  ): Result<void, Error> {
    if (!justificacion.tieneLongitudMinima()) {
      return Result.fail(new JustificacionInsuficienteError(justificacion.texto.length));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC04-010: Desvinculación con validación de seguridad
  public static validarDesvinculacionSegura(
    equino: Equino,
    identificador: Identificador
  ): Result<void, Error> {
    const verificados = equino.identificadores.filter(i => 
      i.estadoVerificacion.esVerificado() && i.id !== identificador.id
    );
    
    if (verificados.length === 0 && identificador.estadoVerificacion.esVerificado()) {
      return Result.fail(new UnsafeUnlinkError(identificador.id));
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC04-011: Desvinculación con soft delete
  public static desvincularConSoftDelete(
    identificador: Identificador,
    justificacion: JustificacionDesvinculacion
  ): Result<void, Error> {
    identificador.deletedAt = new Date();
    identificador.activo = false;
    identificador.estadoVerificacion = EstadoVerificacion.crear('Desvinculado');
    
    return Result.ok(undefined);
  }
  
  // BR-UC04-019: Integración con UMA-05
  public static async detectarDuplicadosFuzzy(
    identificador: Identificador,
    uma05Client: UMA05Client
  ): Promise<Result<DeteccionDuplicadosResponse, Error>> {
    const response = await uma05Client.detectarDuplicados(identificador.tipo, identificador.valor);
    
    if (response.score > 0.95) {
      return Result.fail(new DuplicadoExactoError(response.equinoIdExistente));
    }
    
    if (response.score > 0.80) {
      return Result.ok({
        duplicadoProbable: true,
        score: response.score,
        equinoIdExistente: response.equinoIdExistente,
        requiereRevisionManual: true,
      });
    }
    
    return Result.ok({
      duplicadoProbable: false,
      score: response.score,
      requiereRevisionManual: false,
    });
  }
  
  // BR-UC04-020: Optimistic locking
  public static async actualizarConOptimisticLocking(
    identificador: Identificador,
    repository: IdentificadorRepository
  ): Promise<Result<void, Error>> {
    const dbVersion = await repository.getVersion(identificador.id);
    
    if (identificador.version !== dbVersion) {
      return Result.fail(new OptimisticLockingError(identificador.version, dbVersion));
    }
    
    identificador.version += 1;
    await repository.save(identificador);
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Vinculación de Microchip con Verificación SENASA

```typescript
// examples/vincular-microchip.ts
import { Equino } from '../domain/entities/equino.entity';
import { VincularIdentificadorCommand } from '../application/dtos/vincular-identificador.command';
import { TipoIdentificadorEnum } from '../domain/value-objects/tipo-identificador.enum';
import { Microchip } from '../domain/value-objects/microchip.vo';
import { IdentifierManagementCoordinator } from '../application/services/identifier-management-coordinator.service';

async function ejemploVincularMicrochip() {
  // 1. Cargar equino identificado
  const equino = await Equino.load('equino-123-uuid', equinoRepository);
  
  // 2. Crear microchip
  const microchip = Microchip.crear('032123456789012');
  if (microchip.isFailure) {
    console.error('Error:', microchip.error.message);
    return;
  }
  
  // 3. Crear command
  const command = new VincularIdentificadorCommand(
    equino.id,
    TipoIdentificadorEnum.Microchip,
    microchip.value.numero,
    'SENASA',
    null,
    false,
    'did:hayate:coordinador-456',
    'tenant-123-uuid'
  );
  
  // 4. Vincular identificador
  const coordinator = container.get<IdentifierManagementCoordinator>('IdentifierManagementCoordinator');
  const actor = new ActorContext('did:hayate:coordinador-456', 'tenant-123-uuid', 'token');
  
  const resultado = await coordinator.vincularIdentificador(equino.id, command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  const identificador = resultado.value;
  
  console.log('Microchip vinculado exitosamente:', identificador.id);
  console.log('Estado de verificación:', identificador.estadoVerificacion);
  console.log('Próxima re-verificación:', identificador.fechaProximaReVerificacion);
}
```

### 13.2. Ejemplo 2: Desvinculación Segura con Justificación

```typescript
// examples/desvincular-identificador.ts
import { Equino } from '../domain/entities/equino.entity';
import { JustificacionDesvinculacion } from '../domain/value-objects/justificacion-desvinculacion.vo';
import { IdentifierManagementCoordinator } from '../application/services/identifier-management-coordinator.service';

async function ejemploDesvincular() {
  const equino = await Equino.load('equino-456-uuid', equinoRepository);
  const identificador = equino.identificadores.find(i => i.id === 'identificador-789-uuid');
  
  if (!identificador) {
    console.error('Identificador no encontrado');
    return;
  }
  
  const justificacion = JustificacionDesvinculacion.crear(
    'El microchip original fue reemplazado debido a migración del dispositivo. El nuevo microchip fue implantado por el veterinario certificado el día de hoy y ya se encuentra vinculado al equino.',
    'did:hayate:coordinador-456'
  );
  
  if (justificacion.isFailure) {
    console.error('Error:', justificacion.error.message);
    return;
  }
  
  const coordinator = container.get<IdentifierManagementCoordinator>('IdentifierManagementCoordinator');
  const actor = new ActorContext('did:hayate:coordinador-456', 'tenant-123-uuid', 'token');
  
  const resultado = await coordinator.desvincularIdentificador(
    equino.id,
    identificador.id,
    justificacion.value.texto,
    actor
  );
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Identificador desvinculado exitosamente');
  console.log('Justificación:', justificacion.value.texto);
}
```

### 13.3. Ejemplo 3: Re-verificación Periódica Automática

```typescript
// examples/reverificacion-periodica.ts
import { ReVerifyingManager } from '../application/services/re-verifying-manager.service';
import { JobScheduler } from '../infrastructure/schedulers/job-scheduler';

async function ejemploReVerificacionPeriodica() {
  const reVerifyMgr = container.get<ReVerifyingManager>('ReVerifyingManager');
  const jobScheduler = container.get<JobScheduler>('JobScheduler');
  
  // Programar job cada 12 meses
  await reVerifyMgr.schedulePeriodicReVerification();
  
  // Ejecutar manualmente (para testing)
  const resultado = await reVerifyMgr.executePeriodicReVerification();
  
  if (resultado.isFailure) {
    console.error('Error en re-verificación periódica:', resultado.error.message);
    return;
  }
  
  console.log('Re-verificación periódica completada exitosamente');
}
```

### 13.4. Ejemplo 4: Consulta de Historial con Filtros

```typescript
// examples/consultar-historial.ts
import { Equino } from '../domain/entities/equino.entity';
import { FiltrosHistorial } from '../application/dtos/filtros-historial.dto';
import { IdentifierManagementCoordinator } from '../application/services/identifier-management-coordinator.service';

async function ejemploConsultarHistorial() {
  const equino = await Equino.load('equino-789-uuid', equinoRepository);
  
  const filtros = new FiltrosHistorial(
    'Vinculacion',
    new Date('2026-01-01'),
    new Date('2026-12-31'),
    'did:hayate:coordinador-456'
  );
  
  const coordinator = container.get<IdentifierManagementCoordinator>('IdentifierManagementCoordinator');
  const actor = new ActorContext('did:hayate:coordinador-456', 'tenant-123-uuid', 'token');
  
  const resultado = await coordinator.consultarHistorial(equino.id, filtros, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  const historial = resultado.value;
  console.log(`Se encontraron ${historial.total} entradas de historial`);
  
  for (const entrada of historial.entries) {
    console.log(`- ${entrada.tipoCambio}: ${entrada.fechaCambio.toISOString()}`);
    console.log(`  Actor: ${entrada.actorDID}`);
    console.log(`  Datos anteriores: ${JSON.stringify(entrada.datosAnteriores)}`);
    console.log(`  Datos nuevos: ${JSON.stringify(entrada.datosNuevos)}`);
  }
}
```

### 13.5. Ejemplo 5: Detección de Duplicados Fuzzy con UMA-05

```typescript
// examples/detectar-duplicados-fuzzy.ts
import { Identificador } from '../domain/entities/identificador.entity';
import { TipoIdentificador } from '../domain/value-objects/tipo-identificador.vo';
import { DuplicateDetector } from '../application/services/duplicate-detector.service';
import { UMA05Client } from '../infrastructure/clients/uma05.client';

async function ejemploDetectarDuplicados() {
  const tipo = TipoIdentificador.crear('Microchip');
  const identificador = Identificador.crear({
    equinoId: 'equino-123-uuid',
    tipo: tipo.value,
    valor: '032123456789012',
    actorDID: 'did:hayate:coordinador-456',
  });
  
  if (identificador.isFailure) {
    console.error('Error:', identificador.error.message);
    return;
  }
  
  const dupDetect = container.get<DuplicateDetector>('DuplicateDetector');
  const uma05Client = container.get<UMA05Client>('UMA05Client');
  
  const resultado = await dupDetect.detectDuplicates(
    identificador.value.tipo,
    identificador.value.valor
  );
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  const response = resultado.value;
  
  if (response.duplicadoProbable) {
    console.warn(`Duplicado probable detectado con score ${response.score}`);
    console.warn(`Equino existente: ${response.equinoIdExistente}`);
    
    if (response.requiereRevisionManual) {
      console.warn('Requiere revisión manual');
      // Flaggear para revisión manual
      await reviewService.flagForReview(identificador.value.id, response);
    }
  } else {
    console.log('No se detectaron duplicados');
    // Continuar con vinculación
  }
}
```

### 13.6. Ejemplo 6: Fallback Graceful para SENASA Caído

```typescript
// examples/fallback-senasa.ts
import { SENASAValidator } from '../application/services/senasa-validator.service';
import { SENASAClient } from '../infrastructure/clients/senasa.client';

async function ejemploFallbackSENASA() {
  const senasaClient = container.get<SENASAClient>('SENASAClient');
  const senasaVal = new SENASAValidator(senasaClient);
  
  const microchip = '032123456789012';
  
  const resultado = await senasaVal.validateMicrochip(microchip);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  const response = resultado.value;
  
  if (response.pendiente) {
    console.warn('SENASA no disponible, marcando como pendiente de verificación');
    console.warn('Motivo:', response.motivo);
    
    // Continuar con vinculación, pero con flag pending_verification
    const command = new VincularIdentificadorCommand(
      'equino-123-uuid',
      TipoIdentificadorEnum.Microchip,
      microchip,
      'SENASA',
      { flag: 'pending_verification' },
      false,
      'did:hayate:coordinador-456',
      'tenant-123-uuid'
    );
    
    // Programar re-verificación automática en 24h
    const jobScheduler = container.get<JobScheduler>('JobScheduler');
    await jobScheduler.scheduleJob({
      name: `reverificar-${microchip}`,
      executeAt: new Date(Date.now() + 24 * 60 * 60 * 1000),
      handler: async () => {
        const resultado = await senasaVal.validateMicrochip(microchip);
        if (resultado.isSuccess && resultado.value.verificado) {
          // Actualizar estado del identificador
          await identificadorRepository.updateEstadoVerificacion(microchip, 'Verificado');
        }
      },
    });
  } else {
    console.log('Microchip verificado exitosamente por SENASA');
  }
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
| **Identificador** | `uma.identificadores` | Child table con FK |
| **HistorialIdentificadores** | `uma.historial_identificadores` | Append-only table |
| **OrganismoCertificador** | `uma.organismos_certificadores` | Reference table |
| **AlertaReVerificacion** | `uma.alertas_reverificacion` | Child table con FK |
| **SolicitudReVerificacion** | `uma.solicitudes_reverificacion` | Child table con FK |
| **TipoIdentificador** | Embedded en `identificadores.tipo` | Enum column |
| **EstadoVerificacion** | Embedded en `identificadores.estado_verificacion` | Enum column |
| **Microchip** | Embedded en `identificadores.valor` | Value object column |
| **UELN** | Embedded en `identificadores.valor` | Value object column |
| **JustificacionDesvinculacion** | Embedded en `historial_identificadores.justificacion` | Text column |
| **FirmaHibrida** | Embedded en `historial_identificadores.firma_pqc` | JSONB column |
| **AtributoVersionado** | Embedded en `identificadores.version` | Integer column |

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
-- Schema completo para UC04
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.identificadores (con optimistic locking)
-- - uma.historial_identificadores (append-only)
-- - uma.organismos_certificadores
-- - uma.alertas_reverificacion
-- - uma.solicitudes_reverificacion

-- Índices críticos:
CREATE UNIQUE INDEX idx_identificadores_tipo_valor ON uma.identificadores(tipo, valor) WHERE deleted_at IS NULL;
CREATE INDEX idx_identificadores_equino_id ON uma.identificadores(equino_id);
CREATE INDEX idx_identificadores_estado_verificacion ON uma.identificadores(estado_verificacion);
CREATE INDEX idx_identificadores_fecha_proxima_reverificacion ON uma.identificadores(fecha_proxima_reverificacion) WHERE estado_verificacion = 'Verificado';

-- Triggers append-only:
CREATE TRIGGER historial_identificadores_no_update
  BEFORE UPDATE ON uma.historial_identificadores
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_identificadores_no_delete
  BEFORE DELETE ON uma.historial_identificadores
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

-- Row Level Security:
ALTER TABLE uma.identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY identificadores_tenant_isolation ON uma.identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));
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
| **Domain** | JustificacionDesvinculacion con PII, Publication Firewall |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para denunciantes |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-512 | HistorialIdentificadores.hashSHA512 |
| **Cifrado en reposo** | AES-256-GCM | PostgreSQL TDE |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | KIZUSHIClient |
| **Timestamp** | RFC 3161 | KIZUSHIClient |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Mass assignment prevention** | DTOs estrictos + @JsonIgnore | Inyección de campos no permitidos |
| **BOLA prevention** | RLS + tenant validation | Acceso a identificadores de otro tenant |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Append-only enforcement** | Triggers en BD | Modificación de historial |
| **Justificación obligatoria** | Validación de longitud | Desvinculaciones accidentales |
| **Safe unlinking** | Validación de único ID verificado | Pérdida de identidad |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Audit trail** | KIZUSHI WORM | Repudiación |

---

## 16. Consideraciones Regulatorias

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en Código |
|----------|-----------|--------------------------|
| **ISO 11784/11785** | Formato de microchip (15 dígitos + checksum Luhn) | `MicrochipValidator.validate()` |
| **UELN Standard** | Formato de UELN (15 caracteres) | `UELNValidator.validate()` |
| **SENASA Res. 211/2019** | Validación oficial de microchips | `SENASAValidator.validateMicrochip()` |
| **FEI Regulations** | Validación de registros FEI | `FEIValidator.validateRegistroFEI()` |
| **W3C DID Core** | Identidad descentralizada | `DIDDefinitivo` VO |
| **RFC 3126** | Long-Term Validation | `FirmaHibrida` con LTV Archive |
| **RFC 3161** | Timestamp | `FirmaHibrida.timestamp` |
| **GDPR Art. 25** | Privacy by design | Publication Firewall, PII encryption |
| **Ley 14.346** | Trazabilidad completa | `HistorialIdentificadores` append-only |
| **ISO 27001 A.12** | Audit trail inmutable | `HistorialIdentificadores` con triggers |
| **SOC 2 Type II** | Controles de seguridad | Optimistic locking, append-only |

### 16.2. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **ISO 11784/11785: Microchip válido** | MicrochipValidator | Unit test |
| **UELN Standard: UELN válido** | UELNValidator | Unit test |
| **SENASA Res. 211/2019: Validación oficial** | SENASAValidator | Integration test |
| **FEI Regulations: Validación oficial** | FEIValidator | Integration test |
| **Trazabilidad completa** | HistoryManager | Compliance audit |
| **GDPR Art. 25: Privacy by design** | Publication Firewall | Privacy audit |
| **GDPR Art. 30: ROPA** | HistorialIdentificadores, SealingManager | Compliance audit |
| **GDPR Art. 32: Seguridad** | FirmaHibrida, PersistenceManager | Security audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |
| **Ley 14.346: Bienestar animal** | HistorialIdentificadores | Legal audit |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **IdentifierManagementCoordinator** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **FormatValidator** | 5ms | 8ms | 10ms | < 10ms |
| **UniquenessChecker** | 10ms | 18ms | 20ms | < 20ms |
| **DuplicateDetector** | 250ms | 450ms | 500ms | < 500ms |
| **SENASAValidator** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **StudBookValidator** | 1200ms | 1800ms | 2000ms | < 2000ms |
| **FEIValidator** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **LinkingManager** | 50ms | 90ms | 100ms | < 100ms |
| **UnlinkingManager** | 150ms | 180ms | 200ms | < 200ms |
| **ReVerifyingManager** | 1500ms | 1800ms | 2000ms | < 2000ms |
| **HistoryManager** | 50ms | 90ms | 100ms | < 100ms |
| **PersistenceManager** | 60ms | 75ms | 80ms | < 80ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 300ms | 450ms | 500ms | < 500ms |
| **StakeholderNotifier** | 300ms | 450ms | 500ms | < 500ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Cache de propietario** | OwnerValidator | -90% latencia |
| **Validaciones regulatorias en paralelo** | SENASAValidator, StudBookValidator, FEIValidator | -50% latencia |
| **Cache de validación regulatoria** | SENASAValidator, StudBookValidator, FEIValidator | -80% latencia |
| **Batch inserts** | PersistenceManager | -40% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Notificaciones asíncronas** | StakeholderNotifier | No bloquea |
| **Circuit breakers** | SENASAValidator, StudBookValidator, FEIValidator | Previene cascading failures |
| **Re-verificación en batch** | ReVerifyingManager | -60% latencia |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Validación SENASA/Stud Book/FEI** | APIs externas lentas | Circuit breaker + fallback local | Integration Lead |
| **Detección de duplicados fuzzy** | ML processing | Async + caching | ML Engineer |
| **Sellado PQC** | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | APIs externas lentas | Async + retry | Integration Lead |
| **Transacción ACID compleja** | Múltiples operaciones | Batch inserts + optimistic locking | DBA Lead |
| **Re-verificación periódica** | Job scheduler | Distributed scheduler | SRE Lead |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Equino** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **Identificador** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **HistorialIdentificadores** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **OrganismoCertificador** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **AlertaReVerificacion** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **SolicitudReVerificacion** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **TipoIdentificador** | `04_Identifier_Standards.md` Sección 3 (extendido) |
| **EstadoVerificacion** | `01_Requirements_Specification.md` (UMA-04) RF-006 |
| **Microchip** | `04_Identifier_Standards.md` Sección 4 |
| **UELN** | `04_Identifier_Standards.md` Sección 5 |
| **RegistroSENASA** | `01_Requirements_Specification.md` (UMA-04) RF-011 |
| **RegistroFEI** | `01_Requirements_Specification.md` (UMA-04) RF-012 |
| **RegistroStudBook** | `01_Requirements_Specification.md` (UMA-04) RF-013 |
| **JustificacionDesvinculacion** | `01_Requirements_Specification.md` (UMA-04) RF-027 |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` Sección 3 |
| **AtributoVersionado** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **IdentifierManagementCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **AuthenticationValidator** | `06_Robustness_Diagram.md` C-002 |
| **AuthorizationValidator** | `06_Robustness_Diagram.md` C-003 |
| **OwnerValidator** | `06_Robustness_Diagram.md` C-004 |
| **EquinoValidator** | `06_Robustness_Diagram.md` C-005 |
| **LegalHoldValidator** | `06_Robustness_Diagram.md` C-006 |
| **FormatValidator** | `06_Robustness_Diagram.md` C-007 |
| **MicrochipValidator** | `06_Robustness_Diagram.md` C-008 |
| **UELNValidator** | `06_Robustness_Diagram.md` C-009 |
| **SENASAValidator** | `06_Robustness_Diagram.md` C-010 |
| **StudBookValidator** | `06_Robustness_Diagram.md` C-011 |
| **FEIValidator** | `06_Robustness_Diagram.md` C-012 |
| **UniquenessChecker** | `06_Robustness_Diagram.md` C-013 |
| **DuplicateDetector** | `06_Robustness_Diagram.md` C-014 |
| **LinkingManager** | `06_Robustness_Diagram.md` C-015 |
| **VerifyingManager** | `06_Robustness_Diagram.md` C-016 |
| **UpdatingManager** | `06_Robustness_Diagram.md` C-017 |
| **UnlinkingManager** | `06_Robustness_Diagram.md` C-018 |
| **ReVerifyingManager** | `06_Robustness_Diagram.md` C-019 |
| **HistoryManager** | `06_Robustness_Diagram.md` C-020 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-021 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-022 |
| **SealingManager** | `06_Robustness_Diagram.md` C-023 |
| **StakeholderNotifier** | `06_Robustness_Diagram.md` C-024 |
| **JustificationValidator** | `06_Robustness_Diagram.md` C-025 |
| **VersionManager** | `06_Robustness_Diagram.md` C-026 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Equino** | `10_UC_Specific_Data_Model.md` (tabla `uma.equinos`) |
| **Identificador** | `10_UC_Specific_Data_Model.md` (tabla `uma.identificadores`) |
| **HistorialIdentificadores** | `10_UC_Specific_Data_Model.md` (tabla `uma.historial_identificadores`) |
| **OrganismoCertificador** | `10_UC_Specific_Data_Model.md` (tabla `uma.organismos_certificadores`) |
| **AlertaReVerificacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_reverificacion`) |
| **SolicitudReVerificacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.solicitudes_reverificacion`) |
| **IdentifierManagementCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **IdentificadorController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **IdentificadorVinculado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **IdentificadorVerificado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **IdentificadorActualizado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **IdentificadorDesvinculado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **IdentificadorReVerificado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Equino** | RF-001 a RF-073 | RNF-001 a RNF-071 | BR-UMA-019 a BR-055 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | UMA-04-T-* |
| **Identificador** | RF-001 a RF-030 | RNF-027 a RNF-041 | BR-UMA-019 a BR-042 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Vinculado, Verificado, Actualizado, Desvinculado | UMA-04-T-I-* |
| **HistorialIdentificadores** | RF-031 a RF-034 | RNF-034, RNF-068 | BR-UMA-043 a BR-046 | GET /v1/equinos/{id}/identificadores/historial | — | UMA-04-T-I-* |
| **OrganismoCertificador** | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 | SENASA Res. 211/2019, UELN, FEI | SENASA, Stud Book, FEI APIs | Verificado | UMA-04-T-I-* |
| **AlertaReVerificacion** | RF-016, RF-018 | RNF-018, RNF-020 | BR-UMA-028, BR-030 | — | ReVerificado | UMA-04-T-I-* |
| **SolicitudReVerificacion** | RF-017 | RNF-018 | BR-UMA-029 | — | ReVerificado | UMA-04-T-I-* |
| **TipoIdentificador** | RF-009 a RF-015 | RNF-031 | BR-UMA-020, BR-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **EstadoVerificacion** | RF-006 | RNF-031 | BR-UMA-024 | — | Verificado | UMA-04-T-U-* |
| **Microchip** | RF-009 | RNF-031 | BR-UMA-021, ISO 11784/11785 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **UELN** | RF-010 | RNF-031 | BR-UMA-021, UELN Standard | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **RegistroSENASA** | RF-011 | RNF-031 | BR-UMA-021, SENASA Res. 211/2019 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **RegistroFEI** | RF-012 | RNF-031 | BR-UMA-021, FEI Regulations | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **RegistroStudBook** | RF-013 | RNF-031 | BR-UMA-021, Stud Book Standards | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **JustificacionDesvinculacion** | RF-027 | RNF-041 | BR-UMA-039 | DELETE /v1/equinos/{id}/identificadores/{id} | Desvinculado | UMA-04-T-U-* |
| **FirmaHibrida** | RF-045 a RF-051 | RNF-067 | BR-UMA-031, BR-032 | KIZUSHI API | — | UMA-04-T-I-* |
| **AtributoVersionado** | RF-004 | RNF-040 | BR-UMA-022 | — | — | UMA-04-T-U-* |
| **IdentifierManagementCoordinator** | RF-001 a RF-073 | RNF-001 a RNF-071 | BR-UMA-019 a BR-055 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | UMA-04-T-I-01 |
| **AuthenticationValidator** | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-04-T-S-01 |
| **AuthorizationValidator** | RF-004 | RNF-030 | — | SHUGO TORII | — | UMA-04-T-S-02 |
| **OwnerValidator** | RF-005 | RNF-030 | — | HITO | — | UMA-04-T-I-01 |
| **EquinoValidator** | RF-003 | RNF-031 | BR-UMA-019 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | — | UMA-04-T-U-01 |
| **LegalHoldValidator** | RF-009 | RNF-034 | BR-UMA-040 | HITO/HOUSHI | — | UMA-04-T-S-03 |
| **FormatValidator** | RF-009 a RF-015 | RNF-031 | BR-UMA-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **MicrochipValidator** | RF-009 | RNF-031 | BR-UMA-021, ISO 11784/11785 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **UELNValidator** | RF-010 | RNF-031 | BR-UMA-021, UELN Standard | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **SENASAValidator** | RF-005, RF-016 | RNF-017, RNF-018 | SENASA Res. 211/2019 | SENASA API | — | UMA-04-T-I-04 |
| **StudBookValidator** | RF-005, RF-016 | RNF-017, RNF-018 | UELN Standard | Stud Book API | — | UMA-04-T-I-05 |
| **FEIValidator** | RF-005, RF-016 | RNF-017, RNF-018 | FEI Regulations | FEI API | — | UMA-04-T-I-06 |
| **UniquenessChecker** | RF-004 | RNF-017 | BR-UMA-022 | — | — | UMA-04-T-I-02 |
| **DuplicateDetector** | RF-071 a RF-073 | RNF-017 | BR-UMA-053 a BR-055 | UMA-05 | — | UMA-04-T-I-03 |
| **LinkingManager** | RF-001 | RNF-032 | BR-UMA-019 | — | Vinculado | UMA-04-T-I-05 |
| **VerifyingManager** | RF-005, RF-016 | RNF-017, RNF-018 | BR-UMA-023 | SENASA, Stud Book, FEI | Verificado | UMA-04-T-I-06 |
| **UpdatingManager** | RF-020 a RF-024 | RNF-032, RNF-040 | BR-UMA-032 a BR-036 | — | Actualizado | UMA-04-T-I-08 |
| **UnlinkingManager** | RF-025 a RF-030 | RNF-032, RNF-040, RNF-041 | BR-UMA-037 a BR-042 | — | Desvinculado | UMA-04-T-I-09 |
| **ReVerifyingManager** | RF-016 a RF-019 | RNF-017, RNF-018 | BR-UMA-028, BR-029 | SENASA, Stud Book, FEI, Job Scheduler | ReVerificado | UMA-04-T-I-10 |
| **HistoryManager** | RF-031 a RF-034 | RNF-034, RNF-068 | BR-UMA-043 a BR-046 | — | — | UMA-04-T-I-12 |
| **PersistenceManager** | RF-032 | RNF-032 | — | — | — | UMA-04-T-I-02 |
| **EventPublisher** | RF-035 a RF-044 | RNF-018 | — | Kafka | Todos | UMA-04-T-I-13 |
| **SealingManager** | RF-045 a RF-051 | RNF-067 | — | KIZUSHI | EventSealed | UMA-04-T-I-14 |
| **StakeholderNotifier** | RF-052 a RF-057 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, Stud Book, FEI, OMOTE | — | UMA-04-T-I-15 |
| **JustificationValidator** | RF-027 | RNF-041 | BR-UMA-039 | — | — | UMA-04-T-U-03 |
| **VersionManager** | RF-004 | RNF-040 | BR-UMA-022 | — | — | UMA-04-T-I-09 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-UC04-001: Identificador como Entity Principal con CRUD Completo

- **Estado**: ✅ Accepted
- **Contexto:** UC04 requiere gestión CRUD completa de identificadores post-regularización.
- **Decisión:** Modelar Identificador como entity con métodos para vincular, verificar, actualizar y desvincular.
- **Consecuencias:**
  - ✅ Flexibilidad de gestión post-regularización
  - ✅ Ciclo de vida completo documentado
  - ✅ Audit trail completo
  - ⚠️ Complejidad de validaciones de seguridad
  - ⚠️ Requiere justificación para operaciones críticas
  - ⚠️ Necesita proceso formal de enmienda para correcciones

### 19.2. ADR-CD-UC04-002: HistorialIdentificadores como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Todos los cambios de identificadores deben ser trazables e inmutables para compliance.
- **Decisión:** Modelar HistorialIdentificadores como entity separada con triggers de prevención de UPDATE y DELETE.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Trazabilidad legal
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 19.3. ADR-CD-UC04-003: Managers Separados para Cada Operación CRUD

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

### 19.4. ADR-CD-UC04-004: FormatValidator con Strategy Pattern

- **Estado**: ✅ Accepted
- **Contexto:** Cada tipo de identificador tiene un formato específico (ISO 11784/11785 para microchip, UELN standard, etc.).
- **Decisión:** Implementar FormatValidator con Strategy Pattern, delegando a validadores específicos por tipo.
- **Consecuencias:**
  - ✅ Validación precisa por tipo
  - ✅ Fácil extensión a nuevos tipos
  - ✅ Compliance con estándares internacionales
  - ⚠️ Más código que mantener
  - ⚠️ Requiere actualización cuando cambian estándares
  - ⚠️ Necesita tests exhaustivos por tipo

### 19.5. ADR-CD-UC04-005: Circuit Breaker para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI pueden fallar o tener latencia alta.
- **Decisión:** Implementar Circuit Breaker en SENASAValidator, StudBookValidator y FEIValidator para prevenir cascading failures.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Vinculación no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Posible vinculación sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita fallback graceful con flag

### 19.6. ADR-CD-UC04-006: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en Identificador y Equino.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 19.7. ADR-CD-UC04-007: Soft Delete para Desvinculación

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores desvinculados no deben eliminarse físicamente para mantener audit trail.
- **Decisión:** Implementar soft delete con campos `deletedAt` y `activo = false`.
- **Consecuencias:**
  - ✅ Audit trail completo preservado
  - ✅ Posibilidad de restaurar identificadores desvinculados
  - ✅ Compliance con regulaciones de retención
  - ⚠️ Storage adicional para identificadores desvinculados
  - ⚠️ Queries deben filtrar por `activo = true`
  - ⚠️ Necesita proceso de purga periódica

### 19.8. ADR-CD-UC04-008: ReVerifyingManager con Job Scheduler Integration

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores verificados deben re-verificarse periódicamente cada 12 meses, con opción de re-verificación on-demand.
- **Decisión:** Modelar ReVerifyingManager con integración a Job Scheduler para re-verificación automática + método para re-verificación on-demand.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Re-verificación automática confiable
  - ✅ Re-verificación on-demand flexible
  - ⚠️ Dependencia de Job Scheduler
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita alertas para fallos de re-verificación

### 19.9. ADR-CD-UC04-009: DuplicateDetector con Integración UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación de nuevos identificadores debe verificar que no existan duplicados fuzzy.
- **Decisión:** Integrar con UMA-05 para detectar duplicados exactos y probables, con threshold configurable.
- **Consecuencias:**
  - ✅ Prevención de duplicados de identidad
  - ✅ Integridad de datos mejorada
  - ✅ Compliance regulatorio
  - ⚠️ Dependencia de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 19.10. ADR-CD-UC04-010: Unit of Work Pattern para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La gestión de identificadores requiere actualizar múltiples tablas (identificadores, historial, alertas, solicitudes) de forma atómica.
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
| **RISK-CD-UC04-001** | SENASA/Stud Book/FEI APIs caen durante verificación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-CD-UC04-002** | Detección de duplicados fuzzy genera falsos positivos | 3 | 3 | 9 | Threshold configurable + manual review | ML Engineer |
| **RISK-CD-UC04-003** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-CD-UC04-004** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-CD-UC04-005** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-CD-UC04-006** | Race condition en gestión concurrente | 2 | 4 | 8 | Optimistic locking + unique constraints | Architect |
| **RISK-CD-UC04-007** | Justificación de desvinculación insuficiente | 3 | 3 | 9 | UI adecuada + validación estricta | UX Designer |
| **RISK-CD-UC04-008** | Notificaciones regulatorias fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-CD-UC04-009** | Job Scheduler no ejecuta re-verificación periódica | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-CD-UC04-010** | IdentifierManagementCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |

---

## 21. Evolución hacia Implementación

### 21.1. Roadmap de Implementación

| Fase | Duración | Entregable | Criterio de Éxito |
|------|----------|------------|-------------------|
| **Fase 1: Domain Layer** | 2 semanas | Entities, VOs, Events, Repository ports | 100% unit tests passing |
| **Fase 2: Application Layer** | 3 semanas | Services, DTOs, Validators, Managers | Integration tests passing |
| **Fase 3: Infrastructure Layer** | 2 semanas | Repository impl, Publishers, Clients, Circuit breakers | E2E tests passing |
| **Fase 4: Interface Layer** | 1 semana | Controllers, DTOs | API contract tests passing |
| **Fase 5: Integration & Testing** | 2 semanas | Full integration, load tests, regulatory tests | Performance targets met |
| **TOTAL** | **10 semanas** | UC04 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD operations validadas (Linking, Verifying, Updating, Unlinking, ReVerifying)
- [ ] Validación regulatoria validada (SENASA, Stud Book, FEI)
- [ ] Fallback graceful validado
- [ ] Re-verificación periódica validada
- [ ] Desvinculación segura validada
- [ ] Historial append-only validado
- [ ] Optimistic locking validado
- [ ] Performance targets cumplidos (p95 < 2500ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
- [ ] Regulatory audit pasado (ISO 11784/11785, UELN, SENASA, FEI)
- [ ] Accessibility audit pasado (WCAG 2.1 AA)
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Code review aprobado por 2+ reviewers
- [ ] UAT con 10 santuarios beta completado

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
| `01_Requirements_Specification.md` (UMA-04) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-04) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-04) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-04) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-04) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-04) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-04) | C4, event storming |
| `10_UC_Specific_Data_Model.md` (UMA-04) | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` (UMA-04) | Tests de clases |
| `14_Traceability_Matrix.md` (UMA-04) | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en FirmaHibrida |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en JustificacionDesvinculacion |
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
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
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
| **Job Scheduler** | Bull, Agenda | Periodic tasks |
| **Event Streaming** | KafkaJS | Event publishing |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Final Class Design con ~90 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 20+ patrones de diseño aplicados, 10 ADRs, 10 riesgos, roadmap de implementación y referencias cruzadas completas |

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
- **Anexo R:** ISO 11784/11785 Standard
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019
- **Anexo U:** FEI Regulations
- **Anexo V:** GDPR Documentation
- **Anexo W:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo X:** ISO 27001 Documentation
- **Anexo Y:** SOC 2 Type II Documentation

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-04. Acceso obligatorio para Domain Architects, Tech Leads y Senior Developers.</i>
</div>