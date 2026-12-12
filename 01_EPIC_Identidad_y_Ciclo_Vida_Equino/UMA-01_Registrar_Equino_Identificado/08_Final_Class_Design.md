# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, QA Leads y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode  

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
- [16. Consideraciones de Performance](#16-consideraciones-de-performance)
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs del Diseño](#18-adrs-del-diseño)
- [19. Riesgos Específicos](#19-riesgos-específicos)
- [20. Evolución hacia Implementación](#20-evolución-hacia-implementación)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-01: Registrar Equino Identificado**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface)
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service)
4. **Aplicar principios SOLID** (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion)
5. **Aplicar patrones GRASP** (Information Expert, Creator, Controller, Low Coupling, High Cohesion)
6. **Documentar relaciones** entre clases (asociación, agregación, composición, dependencia, herencia)
7. **Especificar invariantes** y reglas de negocio en código
8. **Servir como blueprint** para la implementación
9. **Facilitar trazabilidad** desde requisitos hasta código
10. **Permitir testing** unitario y de integración

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino
- ✅ **4 Entities**: Identificador, Propietario, Genealogia, DocumentoEquino
- ✅ **8 Value Objects**: DID, Microchip, UELN, EstadoVital, Visibilidad, FirmaHibrida, AtributoVersionado, CoordenadasGPS
- ✅ **5 Domain Events**: EquinoRegistrado, IdentificadorVinculado, PropietarioAsignado, GenealogiaRegistrada, DocumentoAdjuntado
- ✅ **1 Repository Interface**: EquinoRepository
- ✅ **10 Application Services**: RegistrationCoordinator, AuthenticationValidator, AuthorizationValidator, InputValidator, UniquenessChecker, DuplicateDetector, DIDGenerator, PersistenceManager, EventPublisher, SealingManager
- ✅ **2 Factories**: EquinoFactory, IdentificadorFactory
- ✅ **3 Specifications**: UniquenessSpecification, ConsanguinitySpecification, FormatSpecification
- ✅ **4 DTOs**: CrearEquinoCommand, EquinoResponse, IdentificadorDTO, PropietarioDTO
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, DuplicateException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing)
- ✅ **10 ADRs** de diseño
- ✅ **5 riesgos** específicos

### 1.4. No Alcance

- ❌ Implementación completa de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Deploy y operaciones (→ `Disaster_Recovery_Plan.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` | **Implementa**: requisitos en código |
| `02_Equine_Lifecycle_State_Model.md` | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` | **Implementa**: reglas de negocio |
| `05_Data_Dictionary.md` | **Implementa**: estructura de datos |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC01 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla transacciones) |
| **Entity** | Identificador, Propietario, Genealogia, DocumentoEquino |
| **Value Object** | DID, Microchip, UELN, EstadoVital, Visibilidad, FirmaHibrida |
| **Domain Event** | EquinoRegistrado, IdentificadorVinculado, etc. |
| **Repository** | EquinoRepository (interface) |
| **Factory** | EquinoFactory, IdentificadorFactory |
| **Service (Domain)** | GenealogiaService (lógica de dominio) |
| **Service (Application)** | RegistrationCoordinator (orquestación) |
| **Specification** | UniquenessSpecification, ConsanguinitySpecification |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Equino, Identificador, VOs, Events |
| **Application** | Casos de uso, orquestación | RegistrationCoordinator, Validators |
| **Infrastructure** | Persistencia, integración | PostgreSQLRepository, KafkaPublisher |
| **Interface** | API, UI, CLI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad |
| **Open/Closed** | Extensible por herencia, cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos |
| **Interface Segregation** | Interfaces pequeñas y específicas |
| **Dependency Inversion** | Depender de abstracciones, no concreciones |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | Equino conoce sus identificadores |
| **Creator** | EquinoFactory crea Equino |
| **Controller** | RegistrationCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | EquinoFactory.create() |
| **Repository** | EquinoRepository |
| **Specification** | UniquenessSpecification |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validation strategies |
| **Builder** | EquinoBuilder |
| **Adapter** | Infrastructure adapters |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 12 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `Microchip.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en Equino |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Equino` |
| **Entity** | Sustantivo singular | `Identificador` |
| **Value Object** | Sustantivo singular | `Microchip` |
| **Domain Event** | Sustantivo + verbo en pasado | `EquinoRegistrado` |
| **Repository** | Entidad + "Repository" | `EquinoRepository` |
| **Factory** | Entidad + "Factory" | `EquinoFactory` |
| **Service (App)** | Responsabilidad + "Service" | `RegistrationCoordinatorService` |
| **Service (Domain)** | Entidad + "Service" | `GenealogiaService` |
| **Specification** | Concepto + "Specification" | `UniquenessSpecification` |
| **DTO** | Operación + "DTO" | `CrearEquinoDTO` |
| **Command** | Operación + "Command" | `CrearEquinoCommand` |
| **Exception** | Concepto + "Exception" | `DuplicateEquinoException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC01_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam shadowing false

title Arquitectura por Capas — UC01 (疾風)

package "Interface Layer" as InterfaceLayer {
    rectangle "REST Controller\n(POST /v1/equinos)" as Controller
    rectangle "WebForm Adapter" as WebAdapter
    rectangle "MobileApp Adapter" as MobileAdapter
}

package "Application Layer" as ApplicationLayer {
    rectangle "RegistrationCoordinator\nService" as Coord
    rectangle "AuthenticationValidator" as AuthVal
    rectangle "AuthorizationValidator" as AuthzVal
    rectangle "InputValidator" as InputVal
    rectangle "UniquenessChecker" as UniqCheck
    rectangle "DuplicateDetector" as DupDetect
    rectangle "DIDGenerator" as DIDGen
    rectangle "PersistenceManager" as PersistMgr
    rectangle "EventPublisher" as EventPub
    rectangle "SealingManager" as SealMgr
}

package "Domain Layer" as DomainLayer {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Identificador (Entity)" as Identif
    rectangle "Propietario (Entity)" as Propiet
    rectangle "Genealogia (Entity)" as Geneal
    rectangle "DocumentoEquino (Entity)" as DocEq
    rectangle "DID, Microchip, UELN\n(Value Objects)" as VOs
    rectangle "EquinoRegistrado\n(Domain Event)" as Event
    rectangle "EquinoRepository\n(Port)" as RepoPort
}

package "Infrastructure Layer" as InfrastructureLayer {
    rectangle "PostgreSQLRepository\n(Adapter)" as PgRepo
    rectangle "KafkaPublisher\n(Adapter)" as KafkaPub
    rectangle "KIZUSHIClient\n(Adapter)" as KizushiClient
    rectangle "SHUGOClient\n(Adapter)" as ShugoClient
    rectangle "SENASAClient\n(Adapter)" as SenasaClient
}

Controller --> Coord : "uses"
WebAdapter --> Coord : "uses"
MobileAdapter --> Coord : "uses"

Coord --> AuthVal : "uses"
Coord --> AuthzVal : "uses"
Coord --> InputVal : "uses"
Coord --> UniqCheck : "uses"
Coord --> DupDetect : "uses"
Coord --> DIDGen : "uses"
Coord --> PersistMgr : "uses"
Coord --> EventPub : "uses"
Coord --> SealMgr : "uses"

Coord --> Equino : "creates"
PersistMgr --> RepoPort : "uses (port)"
EventPub --> Event : "publishes"

RepoPort <|.. PgRepo : "implements"
EventPub <|.. KafkaPub : "implements"
UniqCheck --> SenasaClient : "uses"
AuthVal --> ShugoClient : "uses"
SealMgr --> KizushiClient : "uses"

note right of DomainLayer
  **Sin dependencias**
  hacia otras capas
  (Domain Purity)
end note

note right of InfrastructureLayer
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
@startuml UC01_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam classAttributeIconSize 0

title Diseño Final de Clases — UC01: Registrar Equino Identificado (疾風)

package "🎯 Domain Layer" {
    
    class Equino <<Aggregate Root>> {
        - id: UUID
        - did: DID
        - nombre: string
        - raza: Raza?
        - sexo: Sexo
        - fechaNacimiento: Date?
        - capa: Capa?
        - estadoVital: EstadoVital
        - tenantId: TenantId
        - version: number
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - identificadores: Identificador[]
        - propietarios: Propietario[]
        - genealogia: Genealogia?
        - documentos: DocumentoEquino[]
        - domainEvents: DomainEvent[]
        + static create(command: CrearEquinoCommand): Result<Equino, Error>
        + agregarIdentificador(id: Identificador): Result<void, Error>
        + asignarPropietario(prop: Propietario): Result<void, Error>
        + agregarGenealogia(gen: Genealogia): Result<void, Error>
        + agregarDocumento(doc: DocumentoEquino): Result<void, Error>
        + cambiarEstadoVital(nuevo: EstadoVital, razon: string): Result<void, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
    
    class Identificador <<Entity>> {
        - id: UUID
        - tipo: TipoIdentificador
        - valor: string
        - verificado: boolean
        - fechaVinculacion: DateTime
        - organismoCertificador: string?
        - fechaVerificacion: DateTime?
        - activo: boolean
        + verificar(organismo: string): Result<void, Error>
        + desvincular(): Result<void, Error>
    }
    
    class Propietario <<Entity>> {
        - id: UUID
        - actorDID: DID
        - tipo: TipoPropietario
        - fechaAdquisicion: DateTime
        - fechaTransferencia: DateTime?
        - activo: boolean
        - documentoTransferenciaId: UUID?
        + transferir(nuevo: Propietario, doc: DocumentoEquino): Result<void, Error>
    }
    
    class Genealogia <<Entity>> {
        - id: UUID
        - padreDID: DID?
        - madreDID: DID?
        - abueloPaternoDID: DID?
        - abuelaPaternaDID: DID?
        - abueloMaternoDID: DID?
        - abuelaMaternaDID: DID?
        - certificadoDNAId: UUID?
        - studBook: string?
        - numeroRegistro: string?
        - coeficienteConsanguinidad: number?
        + validarConsanguinidad(): Result<boolean, Error>
    }
    
    class DocumentoEquino <<Entity>> {
        - id: UUID
        - tipo: TipoDocumento
        - url: URI
        - hashSHA512: string
        - firmaPQC: FirmaHibrida
        - fechaEmision: DateTime
        - organismoEmisor: string?
        - ltvArchiveRef: string?
        - tamanoBytes: number?
        - mimeType: string?
        + verificarIntegridad(): Result<boolean, Error>
    }
    
    class DID <<Value Object>> {
        - method: string
        - identifier: string
        + static create(): Result<DID, Error>
        + static parse(didString: string): Result<DID, Error>
        + toString(): string
        + equals(other: DID): boolean
        + validar(): boolean
    }
    
    class Microchip <<Value Object>> {
        - numero: string
        + static create(numero: string): Result<Microchip, Error>
        + validar(): boolean
        + getCodigoPais(): string
        + getCodigoFabricante(): string
        + getNumeroSerial(): string
    }
    
    class UELN <<Value Object>> {
        - codigo: string
        + static create(codigo: string): Result<UELN, Error>
        + validar(): boolean
        + getCodigoPais(): string
        + getCodigoRaza(): string
        + getNumeroSerial(): string
    }
    
    class EstadoVital <<Value Object>> {
        - valor: EstadoVitalEnum
        + static crear(valor: EstadoVitalEnum): Result<EstadoVital, Error>
        + transicionesPermitidas(): EstadoVitalEnum[]
        + esTransicionValida(nuevo: EstadoVital): boolean
    }
    
    class Visibilidad <<Value Object>> {
        - nivel: NivelVisibilidadEnum
        - camposOcultos: string[]
        - zkpProof: string?
    }
    
    class FirmaHibrida <<Value Object>> {
        - clasica: string
        - pqc: string
        - timestamp: DateTime
        - ltvArchiveRef: string
        + validar(): boolean
    }
    
    class EquinoRegistrado <<Domain Event>> {
        + equinoId: UUID
        + did: DID
        + nombre: string
        + microchip: Microchip?
        + ueln: UELN?
        + estadoVital: EstadoVital
        + tenantId: TenantId
        + actorDID: DID
        + timestamp: DateTime
    }
    
    interface EquinoRepository <<Port>> {
        + save(equino: Equino): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Equino, Error>>
        + findByDID(did: DID): Promise<Result<Equino, Error>>
        + findByMicrochip(microchip: Microchip): Promise<Result<Equino, Error>>
        + findByUELN(ueln: UELN): Promise<Result<Equino, Error>>
        + existsByMicrochip(microchip: Microchip): Promise<boolean>
        + existsByUELN(ueln: UELN): Promise<boolean>
    }
}

package "📦 Application Layer" {
    
    class RegistrationCoordinatorService {
        - authValidator: AuthenticationValidator
        - authzValidator: AuthorizationValidator
        - inputValidator: InputValidator
        - uniquenessChecker: UniquenessChecker
        - duplicateDetector: DuplicateDetector
        - didGenerator: DIDGenerator
        - persistenceManager: PersistenceManager
        - eventPublisher: EventPublisher
        - sealingManager: SealingManager
        + registerEquino(command: CrearEquinoCommand, actor: ActorContext): Promise<Result<EquinoResponse, Error>>
    }
    
    class AuthenticationValidator {
        - shugoClient: SHUGOClient
        + validateToken(token: string): Promise<Result<Claims, Error>>
    }
    
    class AuthorizationValidator {
        - shugoClient: SHUGOClient
        + checkPermission(claims: Claims, action: string, resource: Resource): Promise<Result<boolean, Error>>
    }
    
    class InputValidator {
        + validate(command: CrearEquinoCommand): Result<void, ValidationError[]>
    }
    
    class UniquenessChecker {
        - repository: EquinoRepository
        - senasaClient: SENASAClient
        - studBookClient: StudBookClient
        + checkUniqueness(identifiers: IdentificadorDTO[]): Promise<Result<void, Error>>
    }
    
    class DuplicateDetector {
        - mlClient: MLServiceClient
        + detectDuplicates(data: EquinoData): Promise<Result<DuplicateDetection, Error>>
    }
    
    class DIDGenerator {
        - kizushiClient: KIZUSHIClient
        + generateDID(): Promise<Result<DID, Error>>
        + createDIDDocument(did: DID, keys: KeyPair): Promise<Result<DIDDocument, Error>>
        + publishDIDDocument(did: DID, document: DIDDocument): Promise<Result<void, Error>>
    }
    
    class PersistenceManager {
        - repository: EquinoRepository
        + persistEquino(equino: Equino): Promise<Result<void, Error>>
    }
    
    class EventPublisher {
        - kafkaProducer: KafkaProducer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
    }
    
    class SealingManager {
        - kizushiClient: KIZUSHIClient
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
    }
}

package "🖥️ Interface Layer" {
    
    class EquinoController {
        - coordinator: RegistrationCoordinatorService
        + post(body: CrearEquinoDTO, headers: RequestHeaders): Promise<Response>
    }
    
    class CrearEquinoDTO {
        + nombre: string
        + sexo: string
        + raza?: string
        + fecha_nacimiento?: string
        + capa?: string
        + microchip?: string
        + ueln?: string
        + tenant_id: string
    }
    
    class EquinoResponseDTO {
        + id: string
        + did: string
        + nombre: string
        + estado_vital: string
        + identificadores: IdentificadorDTO[]
        + propietario_activo?: PropietarioDTO
    }
}

package "⚙️ Infrastructure Layer" {
    
    class PostgreSQLEquinoRepository {
        - connection: Pool
        + save(equino: Equino): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Equino, Error>>
    }
    
    class KafkaEventPublisher {
        - producer: Producer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
    }
    
    class KIZUSHIClient {
        - grpcChannel: Channel
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
    }
    
    class SHUGOClient {
        - httpClient: HttpClient
        + introspectToken(token: string): Promise<Result<TokenInfo, Error>>
        + evaluatePolicies(claims: Claims): Promise<Result<Decision, Error>>
    }
    
    class SENASAClient {
        - httpClient: HttpClient
        + verifyMicrochip(microchip: string): Promise<Result<SENASAResponse, Error>>
    }
}

' Relaciones de dominio
Equino "1" *-- "1..*" Identificador
Equino "1" *-- "0..*" Propietario
Equino "1" *-- "0..1" Genealogia
Equino "1" *-- "0..*" DocumentoEquino
Equino "1" -- "1" DID
Equino "1" -- "1" EstadoVital
Equino "1" -- "1" Visibilidad

Identificador "0..*" -- "0..1" Microchip
Identificador "0..*" -- "0..1" UELN

DocumentoEquino "1" -- "1" FirmaHibrida

Equino ..> EquinoRegistrado : "emits"

' Relaciones de aplicación
RegistrationCoordinatorService --> AuthenticationValidator
RegistrationCoordinatorService --> AuthorizationValidator
RegistrationCoordinatorService --> InputValidator
RegistrationCoordinatorService --> UniquenessChecker
RegistrationCoordinatorService --> DuplicateDetector
RegistrationCoordinatorService --> DIDGenerator
RegistrationCoordinatorService --> PersistenceManager
RegistrationCoordinatorService --> EventPublisher
RegistrationCoordinatorService --> SealingManager

PersistenceManager --> EquinoRepository
EventPublisher --> EquinoRegistrado
SealingManager --> KIZUSHIClient

' Relaciones de interfaz
EquinoController --> RegistrationCoordinatorService
EquinoController --> CrearEquinoDTO
EquinoController --> EquinoResponseDTO

' Relaciones de infraestructura
PostgreSQLEquinoRepository ..|> EquinoRepository
KafkaEventPublisher ..|> EventPublisher

@enduml
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Equino |
| **Domain** | Entity | 4 | Identificador, Propietario, Genealogia, DocumentoEquino |
| **Domain** | Value Object | 8 | DID, Microchip, UELN, EstadoVital, Visibilidad, FirmaHibrida, AtributoVersionado, CoordenadasGPS |
| **Domain** | Domain Event | 5 | EquinoRegistrado, IdentificadorVinculado, PropietarioAsignado, GenealogiaRegistrada, DocumentoAdjuntado |
| **Domain** | Repository Port | 1 | EquinoRepository |
| **Application** | Service | 10 | RegistrationCoordinator, Validators, Managers |
| **Application** | Factory | 2 | EquinoFactory, IdentificadorFactory |
| **Application** | Specification | 3 | UniquenessSpecification, ConsanguinitySpecification, FormatSpecification |
| **Application** | DTO | 4 | CrearEquinoCommand, EquinoResponse, IdentificadorDTO, PropietarioDTO |
| **Application** | Exception | 8 | ValidationException, DuplicateException, etc. |
| **Interface** | Controller | 1 | EquinoController |
| **Interface** | Adapter | 3 | WebFormAdapter, MobileAppAdapter, APIAdapter |
| **Infrastructure** | Repository Adapter | 1 | PostgreSQLEquinoRepository |
| **Infrastructure** | Publisher Adapter | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 4 | KIZUSHIClient, SHUGOClient, SENASAClient, StudBookClient |
| **TOTAL** | — | **55** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Equino

```typescript
// domain/entities/equino.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { DID } from '../value-objects/did.vo';
import { EstadoVital } from '../value-objects/estado-vital.vo';
import { Visibilidad } from '../value-objects/visibilidad.vo';
import { Identificador } from './identificador.entity';
import { Propietario } from './propietario.entity';
import { Genealogia } from './genealogia.entity';
import { DocumentoEquino } from './documento-equino.entity';
import { EquinoRegistrado } from '../events/equino-registrado.event';
import { CrearEquinoCommand } from '../../application/dtos/crear-equino.command';

export class Equino extends AggregateRoot {
  private constructor(props: EquinoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static create(command: CrearEquinoCommand): Result<Equino, Error> {
    // Validar command
    const didResult = DID.create();
    if (didResult.isFailure) return Result.fail(didResult.error);
    
    const estadoVitalResult = EstadoVital.crear(EstadoVitalEnum.Activo);
    if (estadoVitalResult.isFailure) return Result.fail(estadoVitalResult.error);
    
    const visibilidad = Visibilidad.crearPrivado();
    
    const equino = new Equino({
      id: uuidv4(),
      did: didResult.value,
      nombre: command.nombre,
      raza: command.raza ? Raza.crear(command.raza).value : null,
      sexo: command.sexo,
      fechaNacimiento: command.fechaNacimiento,
      capa: command.capa ? Capa.crear(command.capa).value : null,
      estadoVital: estadoVitalResult.value,
      tenantId: TenantId.crear(command.tenantId).value,
      version: 1,
      createdAt: new Date(),
      updatedAt: new Date(),
      deletedAt: null,
      identificadores: [],
      propietarios: [],
      genealogia: null,
      documentos: [],
      visibilidad,
    });
    
    // Emitir evento de dominio
    equino.addEvent(new EquinoRegistrado({
      equinoId: equino.id,
      did: equino.did,
      nombre: equino.nombre,
      estadoVital: equino.estadoVital,
      tenantId: equino.tenantId,
      actorDID: command.actorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(equino);
  }
  
  public agregarIdentificador(identificador: Identificador): Result<void, Error> {
    // Invariante: al menos un identificador
    if (this.identificadores.length >= 10) {
      return Result.fail(new MaxIdentificadoresError(this.id));
    }
    
    // Invariante: no duplicados por tipo
    const existe = this.identificadores.find(i => i.tipo === identificador.tipo);
    if (existe) {
      return Result.fail(new IdentificadorDuplicadoError(this.id, identificador.tipo));
    }
    
    this.identificadores.push(identificador);
    this.updatedAt = new Date();
    this.version += 1;
    
    this.addEvent(new IdentificadorVinculado({
      equinoId: this.id,
      identificador,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public asignarPropietario(propietario: Propietario): Result<void, Error> {
    // Invariante: un solo propietario activo
    const activos = this.propietarios.filter(p => p.activo);
    if (activos.length > 0) {
      return Result.fail(new PropietarioActivoExistenteError(this.id));
    }
    
    this.propietarios.push(propietario);
    this.updatedAt = new Date();
    this.version += 1;
    
    this.addEvent(new PropietarioAsignado({
      equinoId: this.id,
      propietario,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public agregarGenealogia(genealogia: Genealogia): Result<void, Error> {
    if (this.genealogia) {
      return Result.fail(new GenealogiaYaExisteError(this.id));
    }
    
    // Validar consanguinidad
    const validacion = genealogia.validarConsanguinidad();
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    this.genealogia = genealogia;
    this.updatedAt = new Date();
    this.version += 1;
    
    this.addEvent(new GenealogiaRegistrada({
      equinoId: this.id,
      genealogia,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public agregarDocumento(documento: DocumentoEquino): Result<void, Error> {
    // Validar integridad del documento
    const validacion = documento.verificarIntegridad();
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    this.documentos.push(documento);
    this.updatedAt = new Date();
    this.version += 1;
    
    this.addEvent(new DocumentoAdjuntado({
      equinoId: this.id,
      documento,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public cambiarEstadoVital(nuevoEstado: EstadoVital, razon: string): Result<void, Error> {
    // Validar transición
    if (!this.estadoVital.esTransicionValida(nuevoEstado)) {
      return Result.fail(new TransicionInvalidaError(this.estadoVital, nuevoEstado));
    }
    
    const estadoAnterior = this.estadoVital;
    this.estadoVital = nuevoEstado;
    this.updatedAt = new Date();
    this.version += 1;
    
    this.addEvent(new EstadoVitalCambiado({
      equinoId: this.id,
      estadoAnterior,
      estadoNuevo: nuevoEstado,
      razon,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-UC01-001: DID único (validado en repository)
    // INV-UC01-002: Al menos un identificador
    if (this.identificadores.length === 0 && this.isNew) {
      throw new InvarianteVioladoError('Equino debe tener al menos un identificador');
    }
    
    // INV-UC01-003: Un solo propietario activo
    const activos = this.propietarios.filter(p => p.activo);
    if (activos.length > 1) {
      throw new InvarianteVioladoError('Solo puede haber un propietario activo');
    }
    
    // INV-UC01-004: Estado vital válido
    if (!this.estadoVital.esValido()) {
      throw new InvarianteVioladoError(`Estado vital inválido: ${this.estadoVital}`);
    }
    
    // INV-UC01-005: Versionado positivo
    if (this.version < 0) {
      throw new InvarianteVioladoError(`Versión debe ser >= 0, recibido: ${this.version}`);
    }
    
    // INV-UC01-006: Timestamps consistentes
    if (this.createdAt > this.updatedAt) {
      throw new InvarianteVioladoError('createdAt debe ser <= updatedAt');
    }
    
    // INV-UC01-007: Nombre no vacío
    if (this.nombre.length < 1 || this.nombre.length > 100) {
      throw new InvarianteVioladoError('Nombre debe tener entre 1 y 100 caracteres');
    }
    
    // INV-UC01-008: Sexo válido
    if (!Object.values(Sexo).includes(this.sexo)) {
      throw new InvarianteVioladoError(`Sexo inválido: ${this.sexo}`);
    }
  }
}

interface EquinoProps {
  id: UUID;
  did: DID;
  nombre: string;
  raza: Raza | null;
  sexo: Sexo;
  fechaNacimiento: Date | null;
  capa: Capa | null;
  estadoVital: EstadoVital;
  tenantId: TenantId;
  version: number;
  createdAt: DateTime;
  updatedAt: DateTime;
  deletedAt: DateTime | null;
  identificadores: Identificador[];
  propietarios: Propietario[];
  genealogia: Genealogia | null;
  documentos: DocumentoEquino[];
  visibilidad: Visibilidad;
}
```

### 6.2. Entities

#### **Identificador**

```typescript
// domain/entities/identificador.entity.ts
export class Identificador extends Entity<IdentificadorProps> {
  public static crear(props: CrearIdentificadorProps): Result<Identificador, Error> {
    // Validar formato según tipo
    const validacion = this.validarFormato(props.tipo, props.valor);
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    return Result.ok(new Identificador({
      id: uuidv4(),
      tipo: props.tipo,
      valor: props.valor,
      verificado: false,
      fechaVinculacion: new Date(),
      organismoCertificador: props.organismoCertificador || null,
      fechaVerificacion: null,
      activo: true,
    }));
  }
  
  public verificar(organismo: string): Result<void, Error> {
    if (this.props.verificado) {
      return Result.fail(new YaVerificadoError(this.props.id));
    }
    
    this.props.verificado = true;
    this.props.organismoCertificador = organismo;
    this.props.fechaVerificacion = new Date();
    
    return Result.ok(undefined);
  }
  
  public desvincular(): Result<void, Error> {
    // No se puede desvincular el DID principal
    if (this.props.tipo === TipoIdentificador.DID) {
      return Result.fail(new NoSePuedeDesvincularDIDError());
    }
    
    this.props.activo = false;
    return Result.ok(undefined);
  }
  
  private static validarFormato(tipo: TipoIdentificador, valor: string): Result<void, Error> {
    switch (tipo) {
      case TipoIdentificador.Microchip:
        return Microchip.validar(valor);
      case TipoIdentificador.UELN:
        return UELN.validar(valor);
      case TipoIdentificador.DID:
        return DID.validar(valor);
      default:
        return Result.ok(undefined);
    }
  }
}
```

#### **Propietario**

```typescript
// domain/entities/propietario.entity.ts
export class Propietario extends Entity<PropietarioProps> {
  public transferir(nuevo: Propietario, documento: DocumentoEquino): Result<void, Error> {
    if (!this.props.activo) {
      return Result.fail(new PropietarioNoActivoError(this.props.id));
    }
    
    if (!documento.firmaPQCValida()) {
      return Result.fail(new DocumentoNoFirmadoError(documento.id));
    }
    
    this.props.activo = false;
    this.props.fechaTransferencia = new Date();
    
    nuevo.props.activo = true;
    nuevo.props.fechaAdquisicion = new Date();
    
    return Result.ok(undefined);
  }
}
```

#### **Genealogia**

```typescript
// domain/entities/genealogia.entity.ts
export class Genealogia extends Entity<GenealogiaProps> {
  public validarConsanguinidad(): Result<boolean, Error> {
    if (!this.props.padreDID || !this.props.madreDID) {
      return Result.ok(true); // No se puede validar sin datos
    }
    
    if (this.props.padreDID.equals(this.props.madreDID)) {
      return Result.fail(new AutoReferenciaError());
    }
    
    const coeficiente = this.calcularCoeficiente();
    if (coeficiente > 0.25) {
      return Result.fail(new ConsanguinidadAltaError(coeficiente));
    }
    
    return Result.ok(true);
  }
  
  private calcularCoeficiente(): number {
    // Algoritmo de Wright para coeficiente de consanguinidad
    // Implementación simplificada
    return this.props.coeficienteConsanguinidad || 0.0;
  }
}
```

#### **DocumentoEquino**

```typescript
// domain/entities/documento-equino.entity.ts
export class DocumentoEquino extends Entity<DocumentoEquinoProps> {
  public verificarIntegridad(): Result<boolean, Error> {
    // Verificar hash SHA-512
    const hashEsperado = this.props.hashSHA512;
    if (!hashEsperado || hashEsperado.length !== 128) {
      return Result.fail(new HashInvalidoError(this.props.id));
    }
    
    // Verificar firma PQC
    if (!this.props.firmaPQC.validar()) {
      return Result.fail(new FirmaInvalidaError(this.props.id));
    }
    
    return Result.ok(true);
  }
}
```

### 6.3. Value Objects

#### **DID**

```typescript
// domain/value-objects/did.vo.ts
export class DID extends ValueObject<DIDProps> {
  private static readonly METHOD = 'hayate';
  private static readonly DID_REGEX = /^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
  
  public static create(): Result<DID, Error> {
    const identifier = uuidv4();
    return Result.ok(new DID({ method: DID.METHOD, identifier }));
  }
  
  public static parse(didString: string): Result<DID, Error> {
    if (!DID.DID_REGEX.test(didString)) {
      return Result.fail(new DIDInvalidoError(didString));
    }
    
    const [, identifier] = didString.split(':');
    return Result.ok(new DID({ method: DID.METHOD, identifier }));
  }
  
  public toString(): string {
    return `did:${this.props.method}:${this.props.identifier}`;
  }
  
  public equals(other: DID): boolean {
    return this.props.identifier === other.props.identifier;
  }
  
  public validar(): boolean {
    return DID.DID_REGEX.test(this.toString());
  }
  
  public async resolver(): Promise<DIDDocument> {
    // Implementación de DID resolution
    throw new Error('Not implemented');
  }
}
```

#### **Microchip**

```typescript
// domain/value-objects/microchip.vo.ts
export class Microchip extends ValueObject<MicrochipProps> {
  private static readonly MICROCHIP_REGEX = /^[0-9]{15}$/;
  
  public static create(numero: string): Result<Microchip, Error> {
    if (!Microchip.MICROCHIP_REGEX.test(numero)) {
      return Result.fail(new MicrochipInvalidoError(numero));
    }
    
    if (!Microchip.validarChecksumLuhn(numero)) {
      return Result.fail(new MicrochipChecksumInvalidoError(numero));
    }
    
    return Result.ok(new Microchip({ numero }));
  }
  
  public validar(): boolean {
    return Microchip.MICROCHIP_REGEX.test(this.props.numero) &&
           Microchip.validarChecksumLuhn(this.props.numero);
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
  
  public toString(): string {
    return this.props.numero;
  }
  
  private static validarChecksumLuhn(numero: string): boolean {
    let sum = 0;
    let isEven = false;
    
    for (let i = numero.length - 1; i >= 0; i--) {
      let digit = parseInt(numero[i], 10);
      
      if (isEven) {
        digit *= 2;
        if (digit > 9) digit -= 9;
      }
      
      sum += digit;
      isEven = !isEven;
    }
    
    return sum % 10 === 0;
  }
}
```

#### **UELN**

```typescript
// domain/value-objects/ueln.vo.ts
export class UELN extends ValueObject<UELNProps> {
  private static readonly UELN_REGEX = /^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/;
  private static readonly COUNTRY_CODES = ['ARG', 'BRA', 'CHL', 'URY', 'USA', 'GBR'];
  
  public static create(codigo: string): Result<UELN, Error> {
    if (!UELN.UELN_REGEX.test(codigo)) {
      return Result.fail(new UELNInvalidoError(codigo));
    }
    
    const countryCode = codigo.substring(0, 3);
    if (!UELN.COUNTRY_CODES.includes(countryCode)) {
      return Result.fail(new UELNPaisInvalidoError(countryCode));
    }
    
    return Result.ok(new UELN({ codigo }));
  }
  
  public validar(): boolean {
    return UELN.UELN_REGEX.test(this.props.codigo);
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
  
  public toString(): string {
    return this.props.codigo;
  }
}
```

#### **EstadoVital**

```typescript
// domain/value-objects/estado-vital.vo.ts
export enum EstadoVitalEnum {
  NN = 'NN',
  Activo = 'Activo',
  En_Rescate = 'En_Rescate',
  En_Rehabilitacion = 'En_Rehabilitacion',
  Adoptado = 'Adoptado',
  Retirado = 'Retirado',
  Fallecido = 'Fallecido',
}

export class EstadoVital extends ValueObject<EstadoVitalProps> {
  private static readonly TRANSICIONES_VALIDAS: Record<EstadoVitalEnum, EstadoVitalEnum[]> = {
    [EstadoVitalEnum.NN]: [EstadoVitalEnum.Activo, EstadoVitalEnum.Fallecido],
    [EstadoVitalEnum.Activo]: [EstadoVitalEnum.En_Rescate, EstadoVitalEnum.Retirado, EstadoVitalEnum.Fallecido],
    [EstadoVitalEnum.En_Rescate]: [EstadoVitalEnum.En_Rehabilitacion, EstadoVitalEnum.Fallecido],
    [EstadoVitalEnum.En_Rehabilitacion]: [EstadoVitalEnum.Activo, EstadoVitalEnum.Adoptado, EstadoVitalEnum.Retirado, EstadoVitalEnum.Fallecido],
    [EstadoVitalEnum.Adoptado]: [EstadoVitalEnum.Activo, EstadoVitalEnum.Fallecido],
    [EstadoVitalEnum.Retirado]: [EstadoVitalEnum.Fallecido],
    [EstadoVitalEnum.Fallecido]: [], // Estado final
  };
  
  public static crear(valor: EstadoVitalEnum): Result<EstadoVital, Error> {
    if (!Object.values(EstadoVitalEnum).includes(valor)) {
      return Result.fail(new EstadoVitalInvalidoError(valor));
    }
    
    return Result.ok(new EstadoVital({ valor }));
  }
  
  public esValido(): boolean {
    return Object.values(EstadoVitalEnum).includes(this.props.valor);
  }
  
  public transicionesPermitidas(): EstadoVitalEnum[] {
    return EstadoVital.TRANSICIONES_VALIDAS[this.props.valor] || [];
  }
  
  public esTransicionValida(nuevo: EstadoVital): boolean {
    return this.transicionesPermitidas().includes(nuevo.props.valor);
  }
  
  public toString(): string {
    return this.props.valor;
  }
}
```

#### **Visibilidad**

```typescript
// domain/value-objects/visibilidad.vo.ts
export enum NivelVisibilidadEnum {
  Publico = 'Publico',
  Restringido = 'Restringido',
  Privado = 'Privado',
  Anonimo = 'Anonimo',
}

export class Visibilidad extends ValueObject<VisibilidadProps> {
  public static crearPrivado(): Visibilidad {
    return new Visibilidad({
      nivel: NivelVisibilidadEnum.Privado,
      camposOcultos: [],
      zkpProof: null,
    });
  }
  
  public static crearPublico(camposOcultos: string[] = []): Visibilidad {
    return new Visibilidad({
      nivel: NivelVisibilidadEnum.Publico,
      camposOcultos,
      zkpProof: null,
    });
  }
  
  public esPublico(): boolean {
    return this.props.nivel === NivelVisibilidadEnum.Publico;
  }
  
  public campoOculto(campo: string): boolean {
    return this.props.camposOcultos.includes(campo);
  }
}
```

#### **FirmaHibrida**

```typescript
// domain/value-objects/firma-hibrida.vo.ts
export class FirmaHibrida extends ValueObject<FirmaHibridaProps> {
  public validar(): boolean {
    // Validar firma clásica Ed25519
    if (!this.props.clasica || this.props.clasica.length === 0) {
      return false;
    }
    
    // Validar firma PQC ML-DSA-65
    if (!this.props.pqc || this.props.pqc.length === 0) {
      return false;
    }
    
    // Validar timestamp
    if (!this.props.timestamp) {
      return false;
    }
    
    // Validar LTV archive ref
    if (!this.props.ltvArchiveRef) {
      return false;
    }
    
    return true;
  }
}
```

### 6.4. Domain Events

#### **EquinoRegistrado**

```typescript
// domain/events/equino-registrado.event.ts
export class EquinoRegistrado extends DomainEvent {
  constructor(props: EquinoRegistradoProps) {
    super({
      eventId: uuidv4(),
      type: 'com.hayate.uma.equino.registrado',
      timestamp: props.timestamp,
      aggregateId: props.equinoId,
      aggregateType: 'Equino',
    });
    
    this.equinoId = props.equinoId;
    this.did = props.did;
    this.nombre = props.nombre;
    this.microchip = props.microchip;
    this.ueln = props.ueln;
    this.estadoVital = props.estadoVital;
    this.tenantId = props.tenantId;
    this.actorDID = props.actorDID;
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: this.type,
      source: `/tenants/${this.tenantId}/equinos/${this.equinoId}`,
      id: this.eventId,
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        equinoId: this.equinoId,
        did: this.did.toString(),
        nombre: this.nombre,
        microchip: this.microchip?.toString(),
        ueln: this.ueln?.toString(),
        estadoVital: this.estadoVital.toString(),
        tenantId: this.tenantId,
        actorDID: this.actorDID.toString(),
      },
    };
  }
}
```

### 6.5. Repository Port

```typescript
// domain/ports/equino-repository.port.ts
export interface EquinoRepository {
  save(equino: Equino): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Equino, Error>>;
  findByDID(did: DID): Promise<Result<Equino, Error>>;
  findByMicrochip(microchip: Microchip): Promise<Result<Equino, Error>>;
  findByUELN(ueln: UELN): Promise<Result<Equino, Error>>;
  existsByMicrochip(microchip: Microchip): Promise<boolean>;
  existsByUELN(ueln: UELN): Promise<boolean>;
  findByTenant(tenantId: TenantId, page: number, pageSize: number): Promise<Result<Equino[], Error>>;
  countByTenant(tenantId: TenantId): Promise<number>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. RegistrationCoordinatorService

```typescript
// application/services/registration-coordinator.service.ts
export class RegistrationCoordinatorService {
  constructor(
    private authValidator: AuthenticationValidator,
    private authzValidator: AuthorizationValidator,
    private inputValidator: InputValidator,
    private uniquenessChecker: UniquenessChecker,
    private duplicateDetector: DuplicateDetector,
    private didGenerator: DIDGenerator,
    private persistenceManager: PersistenceManager,
    private eventPublisher: EventPublisher,
    private sealingManager: SealingManager,
  ) {}
  
  public async registerEquino(
    command: CrearEquinoCommand,
    actor: ActorContext,
  ): Promise<Result<EquinoResponse, Error>> {
    try {
      // 1. Validar autenticación
      const authResult = await this.authValidator.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzValidator.checkPermission(
        authResult.value,
        'uma:equino:create',
        { type: 'equino', tenantId: command.tenantId },
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Validar input
      const inputResult = this.inputValidator.validate(command);
      if (inputResult.isFailure) return Result.fail(inputResult.error);
      
      // 4. Verificar unicidad
      const uniqResult = await this.uniquenessChecker.checkUniqueness(command.identifiers);
      if (uniqResult.isFailure) return Result.fail(uniqResult.error);
      
      // 5. Detectar duplicados ML
      const dupResult = await this.duplicateDetector.detectDuplicates(command);
      if (dupResult.isFailure) return Result.fail(dupResult.error);
      if (dupResult.value.esDuplicado && dupResult.value.confianza > 0.95) {
        return Result.fail(new DuplicadoExactoError(dupResult.value.equinoExistente));
      }
      
      // 6. Generar DID
      const didResult = await this.didGenerator.generateDID();
      if (didResult.isFailure) return Result.fail(didResult.error);
      
      // 7. Crear aggregate
      const equinoResult = Equino.create({
        ...command,
        did: didResult.value,
        actorDID: authResult.value.sub,
      });
      if (equinoResult.isFailure) return Result.fail(equinoResult.error);
      
      const equino = equinoResult.value;
      
      // 8. Agregar identificadores
      for (const id of command.identifiers) {
        const identificadorResult = Identificador.crear(id);
        if (identificadorResult.isFailure) return Result.fail(identificadorResult.error);
        
        const addResult = equino.agregarIdentificador(identificadorResult.value);
        if (addResult.isFailure) return Result.fail(addResult.error);
      }
      
      // 9. Asignar propietario
      const propietarioResult = Propietario.crear({
        actorDID: authResult.value.sub,
        tipo: command.tipoPropietario,
        fechaAdquisicion: new Date(),
        activo: true,
      });
      if (propietarioResult.isFailure) return Result.fail(propietarioResult.error);
      
      const assignResult = equino.asignarPropietario(propietarioResult.value);
      if (assignResult.isFailure) return Result.fail(assignResult.error);
      
      // 10. Persistir
      const persistResult = await this.persistenceManager.persistEquino(equino);
      if (persistResult.isFailure) return Result.fail(persistResult.error);
      
      // 11. Emitir eventos
      for (const event of equino.getEvents()) {
        const pubResult = await this.eventPublisher.publishEvent(event);
        if (pubResult.isFailure) {
          // Log but don't fail (async)
          console.error('Event publication failed', pubResult.error);
        }
      }
      
      // 12. Sellar eventos
      for (const event of equino.getEvents()) {
        const sealResult = await this.sealingManager.sealEvent(event);
        if (sealResult.isFailure) {
          // Buffer for retry
          console.error('Event sealing failed', sealResult.error);
        }
      }
      
      // 13. Construir response
      const response: EquinoResponse = {
        id: equino.id,
        did: equino.did.toString(),
        nombre: equino.nombre,
        estadoVital: equino.estadoVital.toString(),
        identificadores: equino.identificadores.map(i => i.toDTO()),
        propietarioActivo: equino.propietarios.find(p => p.activo)?.toDTO(),
      };
      
      return Result.ok(response);
      
    } catch (error) {
      return Result.fail(new UnexpectedError(error));
    }
  }
}
```

### 7.2. Validators

#### **AuthenticationValidator**

```typescript
// application/services/authentication-validator.service.ts
export class AuthenticationValidator {
  constructor(private shugoClient: SHUGOClient) {}
  
  public async validateToken(token: string): Promise<Result<Claims, Error>> {
    try {
      const tokenInfo = await this.shugoClient.introspectToken(token);
      if (tokenInfo.isFailure) return Result.fail(tokenInfo.error);
      
      if (tokenInfo.value.active === false) {
        return Result.fail(new TokenExpiradoError());
      }
      
      const claims: Claims = {
        sub: tokenInfo.value.sub,
        roles: tokenInfo.value.roles,
        tenantId: tokenInfo.value.tenant_id,
        mfaVerified: tokenInfo.value.mfa_verified,
      };
      
      return Result.ok(claims);
    } catch (error) {
      return Result.fail(new SHUGOUnavailableError(error));
    }
  }
}
```

#### **AuthorizationValidator**

```typescript
// application/services/authorization-validator.service.ts
export class AuthorizationValidator {
  constructor(private shugoClient: SHUGOClient) {}
  
  public async checkPermission(
    claims: Claims,
    action: string,
    resource: Resource,
  ): Promise<Result<boolean, Error>> {
    try {
      const decision = await this.shugoClient.evaluatePolicies({
        actor: {
          did: claims.sub,
          roles: claims.roles,
          tenantId: claims.tenantId,
          mfaVerified: claims.mfaVerified,
        },
        resource,
        action,
        context: {
          hour: new Date().getHours(),
          ip: claims.ip,
        },
      });
      
      if (decision.isFailure) return Result.fail(decision.error);
      
      return Result.ok(decision.value.allow);
    } catch (error) {
      return Result.fail(new SHUGOUnavailableError(error));
    }
  }
}
```

#### **InputValidator**

```typescript
// application/services/input-validator.service.ts
export class InputValidator {
  public validate(command: CrearEquinoCommand): Result<void, ValidationError[]> {
    const errors: ValidationError[] = [];
    
    // Validar nombre
    if (!command.nombre || command.nombre.length < 1 || command.nombre.length > 100) {
      errors.push(new ValidationError('nombre', 'Nombre debe tener entre 1 y 100 caracteres'));
    }
    
    // Validar sexo
    if (!Object.values(Sexo).includes(command.sexo)) {
      errors.push(new ValidationError('sexo', `Sexo inválido: ${command.sexo}`));
    }
    
    // Validar microchip (si presente)
    if (command.microchip) {
      const microchipResult = Microchip.create(command.microchip);
      if (microchipResult.isFailure) {
        errors.push(new ValidationError('microchip', microchipResult.error.message));
      }
    }
    
    // Validar UELN (si presente)
    if (command.ueln) {
      const uelnResult = UELN.create(command.ueln);
      if (uelnResult.isFailure) {
        errors.push(new ValidationError('ueln', uelnResult.error.message));
      }
    }
    
    // Validar tenant_id
    if (!command.tenantId) {
      errors.push(new ValidationError('tenant_id', 'tenant_id es obligatorio'));
    }
    
    // Validar que al menos un identificador esté presente
    if (!command.microchip && !command.ueln) {
      errors.push(new ValidationError('identifiers', 'Al menos un identificador es obligatorio'));
    }
    
    if (errors.length > 0) {
      return Result.fail(errors);
    }
    
    return Result.ok(undefined);
  }
}
```

### 7.3. Factories

#### **EquinoFactory**

```typescript
// application/factories/equino.factory.ts
export class EquinoFactory {
  public static crearEquinoIdentificado(command: CrearEquinoIdentificadoCommand): Result<Equino, Error> {
    // Validar que tenga al menos un identificador
    if (!command.microchip && !command.ueln) {
      return Result.fail(new IdentificadorRequeridoError());
    }
    
    return Equino.create({
      ...command,
      estadoVital: EstadoVitalEnum.Activo,
    });
  }
  
  public static crearEquinoNN(command: CrearEquinoNNCommand): Result<Equino, Error> {
    return Equino.create({
      ...command,
      estadoVital: EstadoVitalEnum.NN,
    });
  }
}
```

### 7.4. Specifications

#### **UniquenessSpecification**

```typescript
// application/specifications/uniqueness.specification.ts
export class UniquenessSpecification {
  constructor(private repository: EquinoRepository) {}
  
  public async isSatisfiedBy(identifier: IdentificadorDTO): Promise<boolean> {
    if (identifier.tipo === TipoIdentificador.Microchip) {
      const microchip = Microchip.create(identifier.valor);
      if (microchip.isFailure) return true; // Invalid format, will fail elsewhere
      
      return !(await this.repository.existsByMicrochip(microchip.value));
    }
    
    if (identifier.tipo === TipoIdentificador.UELN) {
      const ueln = UELN.create(identifier.valor);
      if (ueln.isFailure) return true;
      
      return !(await this.repository.existsByUELN(ueln.value));
    }
    
    return true;
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. PostgreSQLEquinoRepository

```typescript
// infrastructure/repositories/postgresql-equino.repository.ts
export class PostgreSQLEquinoRepository implements EquinoRepository {
  constructor(private connection: Pool) {}
  
  public async save(equino: Equino): Promise<Result<void, Error>> {
    const client = await this.connection.connect();
    
    try {
      await client.query('BEGIN');
      
      // Insertar equino
      await client.query(
        `INSERT INTO uma.equinos (id, did, nombre, raza, sexo, fecha_nacimiento, capa, estado_vital, tenant_id, version, created_at, updated_at)
         VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12)
         ON CONFLICT (did) DO NOTHING`,
        [
          equino.id,
          equino.did.toString(),
          equino.nombre,
          equino.raza?.toString(),
          equino.sexo,
          equino.fechaNacimiento,
          equino.capa?.toString(),
          equino.estadoVital.toString(),
          equino.tenantId.toString(),
          equino.version,
          equino.createdAt,
          equino.updatedAt,
        ],
      );
      
      // Insertar identificadores
      for (const identificador of equino.identificadores) {
        await client.query(
          `INSERT INTO uma.identificadores (id, equino_id, tipo, valor, verificado, fecha_vinculacion, organismo_certificador, activo)
           VALUES ($1, $2, $3, $4, $5, $6, $7, $8)`,
          [
            identificador.id,
            equino.id,
            identificador.tipo,
            identificador.valor,
            identificador.verificado,
            identificador.fechaVinculacion,
            identificador.organismoCertificador,
            identificador.activo,
          ],
        );
      }
      
      // Insertar propietario
      for (const propietario of equino.propietarios) {
        await client.query(
          `INSERT INTO una.propietarios (id, equino_id, actor_did, tipo, fecha_adquisicion, activo)
           VALUES ($1, $2, $3, $4, $5, $6)`,
          [
            propietario.id,
            equino.id,
            propietario.actorDID.toString(),
            propietario.tipo,
            propietario.fechaAdquisicion,
            propietario.activo,
          ],
        );
      }
      
      await client.query('COMMIT');
      return Result.ok(undefined);
      
    } catch (error) {
      await client.query('ROLLBACK');
      return Result.fail(new DatabaseError(error));
    } finally {
      client.release();
    }
  }
  
  public async findByDID(did: DID): Promise<Result<Equino, Error>> {
    try {
      const result = await this.connection.query(
        `SELECT * FROM uma.equinos WHERE did = $1 AND deleted_at IS NULL`,
        [did.toString()],
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new EquinoNoEncontradoError(did.toString()));
      }
      
      const equino = this.mapToEquino(result.rows[0]);
      return Result.ok(equino);
    } catch (error) {
      return Result.fail(new DatabaseError(error));
    }
  }
  
  public async existsByMicrochip(microchip: Microchip): Promise<boolean> {
    const result = await this.connection.query(
      `SELECT 1 FROM uma.identificadores WHERE tipo = 'Microchip' AND valor = $1 AND activo = true`,
      [microchip.toString()],
    );
    
    return result.rows.length > 0;
  }
  
  public async existsByUELN(ueln: UELN): Promise<boolean> {
    const result = await this.connection.query(
      `SELECT 1 FROM uma.identificadores WHERE tipo = 'UELN' AND valor = $1 AND activo = true`,
      [ueln.toString()],
    );
    
    return result.rows.length > 0;
  }
  
  private mapToEquino(row: any): Equino {
    // Mapeo de row a Equino
    // Implementación detallada omitida por brevedad
    throw new Error('Not implemented');
  }
}
```

### 8.2. KafkaEventPublisher

```typescript
// infrastructure/publishers/kafka-event.publisher.ts
export class KafkaEventPublisher implements EventPublisher {
  constructor(private producer: Producer) {}
  
  public async publishEvent(event: DomainEvent): Promise<Result<void, Error>> {
    try {
      await this.producer.connect();
      
      const cloudEvent = event.toCloudEvent();
      const topic = this.getTopicForEvent(event.type);
      
      await this.producer.send({
        topic,
        messages: [{
          key: event.aggregateId,
          value: JSON.stringify(cloudEvent),
          headers: {
            'idempotency_key': event.eventId,
            'correlation_id': event.correlationId || event.eventId,
            'event_type': event.type,
            'aggregate_type': event.aggregateType,
            'aggregate_id': event.aggregateId,
          },
        }],
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new KafkaPublishError(error));
    } finally {
      await this.producer.disconnect();
    }
  }
  
  private getTopicForEvent(eventType: string): string {
    const topicMap: Record<string, string> = {
      'com.hayate.uma.equino.registrado': 'uma.equinos',
      'com.hayate.uma.identificador.vinculado': 'uma.identificadores',
      'com.hayate.uma.propietario.asignado': 'uma.propietarios',
    };
    
    return topicMap[eventType] || 'uma.events';
  }
}
```

### 8.3. External Clients

#### **SHUGOClient**

```typescript
// infrastructure/clients/shugo.client.ts
export class SHUGOClient {
  constructor(
    private httpClient: HttpClient,
    private baseUrl: string,
    private apiKey: string,
  ) {}
  
  public async introspectToken(token: string): Promise<Result<TokenInfo, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/oauth2/introspect`,
        { token },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
        },
      );
      
      if (!response.ok) {
        return Result.fail(new SHUGOAPIError(response.status));
      }
      
      const data = await response.json();
      return Result.ok(data);
    } catch (error) {
      return Result.fail(new SHUGOUnavailableError(error));
    }
  }
  
  public async evaluatePolicies(input: PolicyInput): Promise<Result<PolicyDecision, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/data/hayate/uma/authz`,
        { input },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
        },
      );
      
      if (!response.ok) {
        return Result.fail(new SHUGOAPIError(response.status));
      }
      
      const data = await response.json();
      return Result.ok(data.result);
    } catch (error) {
      return Result.fail(new SHUGOUnavailableError(error));
    }
  }
}
```

#### **KIZUSHIClient**

```typescript
// infrastructure/clients/kizushi.client.ts
export class KIZUSHIClient {
  constructor(private grpcChannel: Channel) {}
  
  public async sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>> {
    try {
      const client = new KizushiServiceClient(this.grpcChannel);
      
      const request = new SealEventRequest();
      request.setEvent(JSON.stringify(event.toCloudEvent()));
      request.setEventType(event.type);
      request.setAggregateId(event.aggregateId);
      
      const response = await new Promise<SealEventResponse>((resolve, reject) => {
        client.sealEvent(request, (err, response) => {
          if (err) reject(err);
          else resolve(response);
        });
      });
      
      const ltvArchive: LTVArchive = {
        id: response.getLtvArchiveRef(),
        documentHash: response.getHash(),
        signature: {
          classical: response.getEd25519Signature(),
          pqc: response.getMlDsa65Signature(),
          timestamp: response.getTimestamp(),
        },
        ltvArchiveRef: response.getLtvArchiveRef(),
      };
      
      return Result.ok(ltvArchive);
    } catch (error) {
      return Result.fail(new KIZUSHIUnavailableError(error));
    }
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. EquinoController (REST)

```typescript
// interface/controllers/equino.controller.ts
@Controller('/v1/equinos')
export class EquinoController {
  constructor(private coordinator: RegistrationCoordinatorService) {}
  
  @Post()
  @HttpCode(201)
  @ApiOperation({ summary: 'Registrar equino identificado' })
  public async post(
    @Body() body: CrearEquinoDTO,
    @Headers() headers: RequestHeaders,
    @Req() req: Request,
  ): Promise<Response> {
    // 1. Extraer contexto del actor
    const actor: ActorContext = {
      token: headers.authorization?.replace('Bearer ', ''),
      tenantId: headers['x-hayate-tenant-id'],
      ip: req.ip,
      userAgent: req.headers['user-agent'],
    };
    
    // 2. Mapear DTO a Command
    const command: CrearEquinoCommand = {
      nombre: body.nombre,
      sexo: body.sexo as Sexo,
      raza: body.raza,
      fechaNacimiento: body.fecha_nacimiento ? new Date(body.fecha_nacimiento) : null,
      capa: body.capa,
      microchip: body.microchip,
      ueln: body.ueln,
      tenantId: body.tenant_id,
      identifiers: [
        ...(body.microchip ? [{ tipo: TipoIdentificador.Microchip, valor: body.microchip }] : []),
        ...(body.ueln ? [{ tipo: TipoIdentificador.UELN, valor: body.ueln }] : []),
      ],
      actorDID: actor.token, // Se extrae del token
    };
    
    // 3. Ejecutar caso de uso
    const result = await this.coordinator.registerEquino(command, actor);
    
    // 4. Mapear resultado a response
    if (result.isFailure) {
      return this.mapErrorToResponse(result.error);
    }
    
    const response: EquinoResponseDTO = {
      id: result.value.id,
      did: result.value.did,
      nombre: result.value.nombre,
      estado_vital: result.value.estadoVital,
      identificadores: result.value.identificadores,
      propietario_activo: result.value.propietarioActivo,
    };
    
    return {
      status: 201,
      headers: {
        'Location': `/v1/equinos/${response.id}`,
        'X-Request-Id': req.id,
        'X-Hayate-Signature': result.value.signature?.clasica,
        'X-Hayate-PQC-Signature': result.value.signature?.pqc,
      },
      body: response,
    };
  }
  
  private mapErrorToResponse(error: Error): Response {
    if (error instanceof ValidationError) {
      return { status: 400, body: { error: { code: 'VALIDATION_ERROR', message: error.message } } };
    }
    if (error instanceof DuplicateEquinoError) {
      return { status: 409, body: { error: { code: 'DUPLICATE_RESOURCE', message: error.message } } };
    }
    if (error instanceof AuthenticationError) {
      return { status: 401, body: { error: { code: 'AUTHENTICATION_REQUIRED', message: error.message } } };
    }
    if (error instanceof AuthorizationError) {
      return { status: 403, body: { error: { code: 'INSUFFICIENT_PERMISSIONS', message: error.message } } };
    }
    if (error instanceof BusinessRuleViolationError) {
      return { status: 422, body: { error: { code: 'BUSINESS_RULE_VIOLATION', message: error.message } } };
    }
    
    return { status: 500, body: { error: { code: 'INTERNAL_ERROR', message: 'Error interno' } } };
  }
}
```

---

## 10. Patrones de Diseño Aplicados

### 10.1. Catálogo de Patrones

| Patrón | Tipo | Aplicación en UC01 | Beneficio |
|--------|------|-------------------|-----------|
| **Aggregate Root** | DDD | Equino | Consistencia transaccional |
| **Entity** | DDD | Identificador, Propietario, Genealogia, DocumentoEquino | Identidad única |
| **Value Object** | DDD | DID, Microchip, UELN, EstadoVital | Inmutabilidad, equality by value |
| **Domain Event** | DDD | EquinoRegistrado, etc. | Desacoplamiento, audit trail |
| **Repository** | DDD | EquinoRepository | Abstracción de persistencia |
| **Factory** | GoF | EquinoFactory, IdentificadorFactory | Creación compleja |
| **Specification** | DDD | UniquenessSpecification | Validación reutilizable |
| **Result/Either** | Functional | Result<T, E> | Sin excepciones para control flow |
| **Observer** | GoF | Domain Events | Pub/sub de eventos |
| **Strategy** | GoF | Validation strategies | Intercambiabilidad |
| **Builder** | GoF | EquinoBuilder | Construcción compleja |
| **Adapter** | GoF | Infrastructure adapters | Integración con externos |
| **Port** | Hexagonal | EquinoRepository | Inversión de dependencias |
| **Controller** | MVC | EquinoController | Interface layer |
| **Service** | Layered | RegistrationCoordinatorService | Orquestación |

### 10.2. Justificación de Patrones

| Patrón | Por qué se eligió | Alternativas consideradas |
|--------|-------------------|--------------------------|
| **Aggregate Root** | Consistencia transaccional crítica | Entity plano (rechazado: sin invariantes) |
| **Value Object** | Inmutabilidad de identificadores | Primitive obsession (rechazado: sin validación) |
| **Domain Event** | Audit trail + integración | Callbacks (rechazado: acoplamiento) |
| **Repository** | Abstracción de persistencia | DAO (rechazado: muy bajo nivel) |
| **Result Pattern** | Error handling explícito | Exceptions (rechazado: control flow) |
| **Factory** | Creación compleja con invariantes | Constructor directo (rechazado: lógica compleja) |
| **Specification** | Validaciones reutilizables | Métodos en Entity (rechazado: SRP) |

---

## 11. Relaciones entre Clases

### 11.1. Tipos de Relaciones

| Relación | Notación UML | Ejemplo en UC01 | Cardinalidad |
|----------|--------------|-----------------|--------------|
| **Composición** | ◇— | Equino → Identificador | 1..* (parte de todo, ciclo de vida ligado) |
| **Agregación** | ◇— | Equino → Propietario | 0..* (historial, puede existir independiente) |
| **Asociación** | — | Equino → Genealogia | 0..1 (referencia) |
| **Dependencia** | ⇢ | RegistrationCoordinator → Equino | Usa temporalmente |
| **Implementación** | ..\|> | PostgreSQLEquinoRepository ..\|> EquinoRepository | Contrato |
| **Herencia** | —△ | ValidationException —△ DomainException | Especialización |

### 11.2. Diagrama de Relaciones

```plantuml
@startuml UC01_Class_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre Clases — UC01 (疾風)

class Equino <<Aggregate Root>>
class Identificador <<Entity>>
class Propietario <<Entity>>
class Genealogia <<Entity>>
class DocumentoEquino <<Entity>>

class DID <<VO>>
class Microchip <<VO>>
class UELN <<VO>>
class EstadoVital <<VO>>
class Visibilidad <<VO>>
class FirmaHibrida <<VO>>

Equino "1" *-- "1..*" Identificador : composición
Equino "1" *-- "0..*" Propietario : agregación
Equino "1" *-- "0..1" Genealogia : composición
Equino "1" *-- "0..*" DocumentoEquino : agregación

Equino "1" -- "1" DID : asociación
Equino "1" -- "1" EstadoVital : asociación
Equino "1" -- "1" Visibilidad : composición

Identificador "0..*" -- "0..1" Microchip : puede ser
Identificador "0..*" -- "0..1" UELN : puede ser

DocumentoEquino "1" -- "1" FirmaHibrida : composición

note right of Equino
  **Aggregate Root:**
  Controla todas las
  transacciones
end note

note right of DID
  **Value Object:**
  Inmutable, equality
  by value
end note

@enduml
```

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Implementación de Invariantes

```typescript
// domain/invariants/equino.invariants.ts
export class EquinoInvariants {
  public static asegurarUnicidadDID(did: DID, repository: EquinoRepository): void {
    // Esta invariante se valida a nivel de BD (UNIQUE constraint)
    // y a nivel de aplicación antes de persistir
  }
  
  public static asegurarAlMenosUnIdentificador(equino: Equino): void {
    if (equino.identificadores.length === 0) {
      throw new InvarianteVioladoError('Equino debe tener al menos un identificador');
    }
  }
  
  public static asegurarUnSoloPropietarioActivo(equino: Equino): void {
    const activos = equino.propietarios.filter(p => p.activo);
    if (activos.length > 1) {
      throw new InvarianteVioladoError('Solo puede haber un propietario activo');
    }
  }
  
  public static asegurarEstadoVitalValido(estado: EstadoVital): void {
    if (!estado.esValido()) {
      throw new InvarianteVioladoError(`Estado vital inválido: ${estado}`);
    }
  }
  
  public static asegurarVersionPositiva(version: number): void {
    if (version < 0) {
      throw new InvarianteVioladoError(`Versión debe ser >= 0, recibido: ${version}`);
    }
  }
  
  public static asegurarTimestampsConsistentes(createdAt: Date, updatedAt: Date): void {
    if (createdAt > updatedAt) {
      throw new InvarianteVioladoError('createdAt debe ser <= updatedAt');
    }
  }
  
  public static asegurarNombreValido(nombre: string): void {
    if (nombre.length < 1 || nombre.length > 100) {
      throw new InvarianteVioladoError('Nombre debe tener entre 1 y 100 caracteres');
    }
  }
  
  public static asegurarSexoValido(sexo: Sexo): void {
    if (!Object.values(Sexo).includes(sexo)) {
      throw new InvarianteVioladoError(`Sexo inválido: ${sexo}`);
    }
  }
}
```

### 12.2. Reglas de Negocio Implementadas

```typescript
// domain/rules/business-rules.ts
export class BusinessRules {
  // BR-UMA-001: Formato de microchip ISO 11784/11785
  public static validarMicrochip(microchip: string): Result<void, Error> {
    return Microchip.create(microchip);
  }
  
  // BR-UMA-002: Unicidad de microchip
  public static async verificarUnicidadMicrochip(
    microchip: Microchip,
    repository: EquinoRepository,
  ): Promise<Result<void, Error>> {
    const existe = await repository.existsByMicrochip(microchip);
    if (existe) {
      return Result.fail(new MicrochipDuplicadoError(microchip.toString()));
    }
    return Result.ok(undefined);
  }
  
  // BR-UMA-003: Formato de DID W3C
  public static validarDID(did: string): Result<void, Error> {
    return DID.parse(did).map(() => undefined);
  }
  
  // BR-UMA-004: Formato de UELN
  public static validarUELN(ueln: string): Result<void, Error> {
    return UELN.create(ueln).map(() => undefined);
  }
  
  // BR-UMA-011: Transiciones de estado válidas
  public static validarTransicion(
    estadoActual: EstadoVital,
    nuevoEstado: EstadoVital,
  ): Result<void, Error> {
    if (!estadoActual.esTransicionValida(nuevoEstado)) {
      return Result.fail(new TransicionInvalidaError(estadoActual, nuevoEstado));
    }
    return Result.ok(undefined);
  }
  
  // BR-UMA-022: Coeficiente de consanguinidad máximo
  public static validarConsanguinidad(coeficiente: number): Result<void, Error> {
    if (coeficiente > 0.25) {
      return Result.fail(new ConsanguinidadAltaError(coeficiente));
    }
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Registro Completo

```typescript
// examples/registro-completo.ts
import { RegistrationCoordinatorService } from '../application/services/registration-coordinator.service';
import { CrearEquinoCommand } from '../application/dtos/crear-equino.command';
import { ActorContext } from '../application/dtos/actor-context';

async function ejemploRegistroCompleto() {
  // 1. Inicializar dependencias
  const coordinator = new RegistrationCoordinatorService(
    new AuthenticationValidator(new SHUGOClient(httpClient, baseUrl, apiKey)),
    new AuthorizationValidator(new SHUGOClient(httpClient, baseUrl, apiKey)),
    new InputValidator(),
    new UniquenessChecker(repository, senasaClient, studBookClient),
    new DuplicateDetector(mlClient),
    new DIDGenerator(kizushiClient),
    new PersistenceManager(repository),
    new EventPublisher(kafkaProducer),
    new SealingManager(kizushiClient),
  );
  
  // 2. Preparar command
  const command: CrearEquinoCommand = {
    nombre: 'Relámpago',
    sexo: Sexo.Macho,
    raza: 'Criollo',
    fechaNacimiento: new Date('2020-05-15'),
    capa: 'Tordillo',
    microchip: '032123456789012',
    ueln: 'ARG001234567890',
    tenantId: 'tenant-123-uuid',
    identifiers: [
      { tipo: TipoIdentificador.Microchip, valor: '032123456789012' },
      { tipo: TipoIdentificador.UELN, valor: 'ARG001234567890' },
    ],
    actorDID: 'did:hayate:user-123',
  };
  
  // 3. Preparar contexto del actor
  const actor: ActorContext = {
    token: 'jwt-token-here',
    tenantId: 'tenant-123-uuid',
    ip: '192.168.1.1',
    userAgent: 'Mozilla/5.0',
  };
  
  // 4. Ejecutar caso de uso
  const result = await coordinator.registerEquino(command, actor);
  
  // 5. Manejar resultado
  if (result.isFailure) {
    console.error('Error:', result.error.message);
    return;
  }
  
  console.log('Equino registrado:', result.value);
  console.log('DID:', result.value.did);
  console.log('Identificadores:', result.value.identificadores);
}
```

### 13.2. Ejemplo 2: Validación de Input

```typescript
// examples/validacion-input.ts
import { InputValidator } from '../application/services/input-validator.service';
import { CrearEquinoCommand } from '../application/dtos/crear-equino.command';

const validator = new InputValidator();

const command: CrearEquinoCommand = {
  nombre: 'Relámpago',
  sexo: 'Macho',
  microchip: '032123456789012',
  tenantId: 'tenant-123',
};

const result = validator.validate(command);

if (result.isFailure) {
  console.log('Errores de validación:', result.value);
  // [
  //   ValidationError { field: 'nombre', message: '...' },
  //   ...
  // ]
} else {
  console.log('Validación exitosa');
}
```

### 13.3. Ejemplo 3: Uso de Value Objects

```typescript
// examples/value-objects.ts
import { Microchip } from '../domain/value-objects/microchip.vo';
import { UELN } from '../domain/value-objects/ueln.vo';
import { DID } from '../domain/value-objects/did.vo';

// Crear Microchip
const microchipResult = Microchip.create('032123456789012');
if (microchipResult.isSuccess) {
  const microchip = microchipResult.value;
  console.log('País:', microchip.getCodigoPais()); // "032"
  console.log('Fabricante:', microchip.getCodigoFabricante()); // "1234"
  console.log('Serial:', microchip.getNumeroSerial()); // "56789012"
}

// Crear UELN
const uelnResult = UELN.create('ARG001234567890');
if (uelnResult.isSuccess) {
  const ueln = uelnResult.value;
  console.log('País:', ueln.getCodigoPais()); // "ARG"
  console.log('Raza:', ueln.getCodigoRaza()); // "001"
  console.log('Serial:', ueln.getNumeroSerial()); // "234567890"
}

// Crear DID
const didResult = DID.create();
if (didResult.isSuccess) {
  const did = didResult.value;
  console.log('DID:', did.toString()); // "did:hayate:550e8400-..."
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

| Aspecto | Estrategia | Justificación |
|---------|-----------|---------------|
| **Aggregate Root** | Event Sourcing + Snapshots | Audit trail + time travel |
| **Entities** | Stored in same table as Aggregate | Consistencia transaccional |
| **Value Objects** | Embedded en tabla del Aggregate | Inmutabilidad, no identidad propia |
| **Domain Events** | Event Store (KIZUSHI WORM) | Inmutabilidad + PQC + LTV |
| **Read Models** | Separate tables (CQRS) | Performance de queries |
| **Indexes** | Strategic (DID, microchip, UELN, tenant) | Performance de búsqueda |

### 14.2. Mapeo Objeto-Relacional

| Clase | Tabla | Estrategia |
|-------|-------|------------|
| **Equino** | `uma.equinos` | Aggregate root table |
| **Identificador** | `uma.identificadores` | Child table con FK |
| **Propietario** | `uma.propietarios` | Child table con FK |
| **Genealogia** | `uma.genealogias` | 1:1 relationship |
| **DocumentoEquino** | `uma.documentos` | Child table con FK |
| **DID** | Embedded en `equinos.did` | Value object column |
| **Microchip** | Embedded en `identificadores.valor` | Value object column |
| **EstadoVital** | Embedded en `equinos.estado_vital` | Enum column |
| **Visibilidad** | Embedded en `equinos.visibilidad` | JSONB column |
| **FirmaHibrida** | Embedded en `documentos.firma_pqc` | JSONB column |

### 14.3. Optimizaciones de Persistencia

| Optimización | Implementación | Impacto |
|--------------|----------------|---------|
| **Batch inserts** | Múltiples identificadores en una query | -30% latencia |
| **Connection pooling** | 20 conexiones máx | -50% overhead |
| **Prepared statements** | Queries parametrizadas | -20% latencia + security |
| **Indexing strategy** | Índices en DID, microchip, UELN | -80% query time |
| **Partitioning** | Por tenant_id | Escalabilidad horizontal |
| **Read replicas** | Para queries de lectura | -90% latencia de lectura |

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Capa

| Capa | Controles de Seguridad |
|------|----------------------|
| **Domain** | Invariantes, validación de VOs, encapsulación |
| **Application** | Autenticación, autorización, validación de input |
| **Infrastructure** | Cifrado en reposo, mTLS, secret management |
| **Interface** | Rate limiting, WAF, input sanitization |

### 15.2. Privacidad por Capa

| Capa | Controles de Privacidad |
|------|----------------------|
| **Domain** | Visibilidad VO, PII encryption |
| **Application** | Consent validation, data minimization |
| **Infrastructure** | PII masking en logs, encryption at rest |
| **Interface** | Publication Firewall, ZKP proofs |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-512 | DocumentoEquino.hashSHA512 |
| **Cifrado en reposo** | AES-256-GCM | PostgreSQL TDE |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | KIZUSHIClient |
| **ZKP** | zk-STARKs | Visibilidad.zkpProof |

---

## 16. Consideraciones de Performance

### 16.1. Performance por Capa

| Capa | Latencia p95 Target | Optimizaciones |
|------|---------------------|----------------|
| **Interface** | < 50ms | Caching, CDN |
| **Application** | < 200ms | Async operations, caching |
| **Domain** | < 10ms | Pure functions, in-memory |
| **Infrastructure** | < 500ms | Connection pooling, batching |

### 16.2. Optimizaciones Clave

| Optimización | Clase Afectada | Impacto |
|--------------|----------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Verificación en paralelo** | UniquenessChecker | -50% latencia |
| **Generación en paralelo** | DIDGenerator | -30% latencia |
| **Persistencia en paralelo** | PersistenceManager | -20% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |

### 16.3. Bottlenecks y Mitigaciones

| Bottleneck | Clase | Mitigación |
|------------|-------|------------|
| **PQC signing** | SealingManager | Async + buffer |
| **ML duplicate detection** | DuplicateDetector | Caching + async |
| **SENASA/Stud Book APIs** | UniquenessChecker | Circuit breaker + fallback |
| **KIZUSHI WORM storage** | SealingManager | Buffer + batch writes |
| **Database writes** | PersistenceManager | Batch insert + connection pooling |

---

## 17. Trazabilidad

### 17.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Equino** | `04_Initial_Domain_Model.md` Sección 6 |
| **Identificador** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **Propietario** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **Genealogia** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **DocumentoEquino** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **DID** | `04_Identifier_Standards.md` Sección 3 |
| **Microchip** | `04_Identifier_Standards.md` Sección 4 |
| **UELN** | `04_Identifier_Standards.md` Sección 5 |
| **EstadoVital** | `02_Equine_Lifecycle_State_Model.md` Sección 4 |
| **Visibilidad** | `10_Privacy_Retention_LegalHold.md` Sección 8 |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` Sección 3 |
| **RegistrationCoordinatorService** | `06_Robustness_Diagram.md` C-001 |
| **AuthenticationValidator** | `06_Robustness_Diagram.md` C-002 |
| **AuthorizationValidator** | `06_Robustness_Diagram.md` C-003 |
| **InputValidator** | `06_Robustness_Diagram.md` C-004 |
| **UniquenessChecker** | `06_Robustness_Diagram.md` C-005 |
| **DuplicateDetector** | `06_Robustness_Diagram.md` C-006 |
| **DIDGenerator** | `06_Robustness_Diagram.md` C-007 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-008 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-009 |
| **SealingManager** | `06_Robustness_Diagram.md` C-010 |

### 17.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Equino** | `10_UC_Specific_Data_Model.md` (tabla `uma.equinos`) |
| **Identificador** | `10_UC_Specific_Data_Model.md` (tabla `uma.identificadores`) |
| **Propietario** | `10_UC_Specific_Data_Model.md` (tabla `uma.propietarios`) |
| **Genealogia** | `10_UC_Specific_Data_Model.md` (tabla `uma.genealogias`) |
| **DocumentoEquino** | `10_UC_Specific_Data_Model.md` (tabla `uma.documentos`) |
| **RegistrationCoordinatorService** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **EquinoController** | `06_API_Contract_OpenAPI.md` (endpoint POST /v1/equinos) |
| **EquinoRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 17.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Equino** | RF-001 a RF-078 | RNF-001 a RNF-064 | BR-UMA-001 a BR-UMA-035 | POST /v1/equinos | EquinoRegistrado | UMA-01-T-* |
| **Identificador** | RF-011 a RF-017 | RNF-027 a RNF-037 | BR-UMA-001 a BR-UMA-007 | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado | UMA-01-T-I-* |
| **Propietario** | RF-026 a RF-030 | RNF-029 a RNF-030 | BR-UMA-026 a BR-UMA-030 | POST /v1/equinos/{id}/propietarios | PropietarioAsignado | UMA-01-T-I-* |
| **Genealogia** | RF-021 a RF-025 | RNF-027 a RNF-037 | BR-UMA-021 a BR-UMA-025 | PUT /v1/equinos/{id}/genealogia | GenealogiaRegistrada | UMA-01-T-I-* |
| **DocumentoEquino** | RF-031 a RF-035 | RNF-027 a RNF-037 | BR-UMA-031 a BR-UMA-035 | POST /v1/equinos/{id}/documentos | DocumentoAdjuntado | UMA-01-T-I-* |
| **RegistrationCoordinatorService** | RF-001 a RF-078 | RNF-001 a RNF-064 | BR-UMA-001 a BR-UMA-035 | POST /v1/equinos | EquinoRegistrado | UMA-01-T-I-01 |
| **AuthenticationValidator** | RF-056 | RNF-029 | — | SHUGO KAGI | — | UMA-01-T-S-01 |
| **AuthorizationValidator** | RF-057 | RNF-030 | — | SHUGO TORII | — | UMA-01-T-S-02 |
| **InputValidator** | RF-001 a RF-010 | RNF-031 | BR-UMA-001 a BR-UMA-010 | POST /v1/equinos | — | UMA-01-T-U-01 a 10 |
| **UniquenessChecker** | RF-011, RF-012, RF-015 | RNF-017 | BR-UMA-002, BR-UMA-007 | SENASA, StudBook | — | UMA-01-T-I-03, 04 |
| **DuplicateDetector** | RF-014, RF-016 | RNF-018 | — | ML Service | — | UMA-01-T-I-11 |
| **DIDGenerator** | RF-018 a RF-022 | RNF-021 | — | DID Resolver | — | UMA-01-T-U-08 |
| **PersistenceManager** | RF-023 a RF-032 | RNF-014, RNF-032 | BR-UMA-026 | — | — | UMA-01-T-I-01, 02 |
| **EventPublisher** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegistrado | UMA-01-T-I-08 |
| **SealingManager** | RF-041 a RF-047 | RNF-062 | — | KIZUSHI | EventSealed | UMA-01-T-I-10 |

---

## 18. ADRs del Diseño

### 18.1. ADR-CD-001: Arquitectura Hexagonal (Ports & Adapters)

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de mantener el dominio puro y testeable, independiente de infraestructura.
- **Decisión:** Usar arquitectura hexagonal con Domain Layer sin dependencias externas.
- **Consecuencias:**
  - ✅ Domain purity garantizada
  - ✅ Testing unitario sin infraestructura
  - ✅ Fácil reemplazo de adapters
  - ⚠️ Más capas que navegar
  - ⚠️ Overhead de interfaces/ports
  - ⚠️ Requiere disciplina de equipo

### 18.2. ADR-CD-002: Result Pattern sobre Excepciones

- **Estado**: ✅ Accepted
- **Contexto:** Las excepciones para control flow son anti-pattern y dificultan testing.
- **Decisión:** Usar `Result<T, E>` pattern para todos los retornos de métodos de dominio.
- **Consecuencias:**
  - ✅ Error handling explícito
  - ✅ Type safety en errores
  - ✅ Fácil testing
  - ⚠️ Código más verboso
  - ⚠️ Requiere disciplina de manejo de Result
  - ⚠️ Curva de aprendizaje para equipo

### 18.3. ADR-CD-003: Aggregate Root con Event Sourcing

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de audit trail completo y time travel para equinos.
- **Decisión:** Equino como Aggregate Root con event sourcing, emitiendo Domain Events en cada cambio.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Time travel y replay
  - ✅ Consistencia eventual natural
  - ⚠️ Complejidad de implementación
  - ⚠️ Storage adicional para eventos
  - ⚠️ Requiere snapshot strategy para performance

### 18.4. ADR-CD-004: Value Objects para Identificadores

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores (DID, Microchip, UELN) tienen validaciones complejas y comportamientos específicos.
- **Decisión:** Modelar como Value Objects inmutables en lugar de primitivos (strings).
- **Consecuencias:**
  - ✅ Validación encapsulada
  - ✅ Type safety
  - ✅ Comportamientos específicos (getCodigoPais, etc.)
  - ⚠️ Overhead de creación de objetos
  - ⚠️ Requiere conversión desde/to strings en APIs
  - ⚠️ Curva de aprendizaje

### 18.5. ADR-CD-005: Repository Pattern con Interface Segregation

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de abstraer persistencia y permitir múltiples implementaciones (PostgreSQL, MongoDB, etc.).
- **Decisión:** Repository interface en Domain Layer, implementación en Infrastructure Layer.
- **Consecuencias:**
  - ✅ Domain independence de infraestructura
  - ✅ Testing con mocks fácil
  - ✅ Fácil cambio de persistencia
  - ⚠️ Overhead de interface
  - ⚠️ Requiere implementación concreta
  - ⚠️ Posible over-engineering para proyectos pequeños

### 18.6. ADR-CD-006: Specification Pattern para Validaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Validaciones como unicidad y consanguinidad son complejas y reutilizables.
- **Decisión:** Usar Specification pattern para encapsular reglas de validación.
- **Consecuencias:**
  - ✅ Validaciones reutilizables
  - ✅ Composición de especificaciones
  - ✅ Testing independiente
  - ⚠️ Overhead de clases adicionales
  - ⚠️ Puede ser overkill para validaciones simples
  - ⚠️ Requiere entendimiento del pattern

### 18.7. ADR-CD-007: Factory Pattern para Creación de Aggregates

- **Estado**: ✅ Accepted
- **Contexto:** La creación de Equino tiene lógica compleja (generar DID, validar invariantes, emitir eventos).
- **Decisión:** Usar Factory pattern (EquinoFactory) para encapsular creación.
- **Consecuencias:**
  - ✅ Creación consistente
  - ✅ Invariantes garantizadas
  - ✅ Testing de creación fácil
  - ⚠️ Overhead de clase adicional
  - ⚠️ Puede ocultar complejidad
  - ⚠️ Requiere documentación clara

### 18.8. ADR-CD-008: CQRS para Read/Write Separation

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de lectura (consultas) y escritura (registro) tienen diferentes requisitos de performance.
- **Decisión:** Separar read models de write models (CQRS light, sin event sourcing completo inicialmente).
- **Consecuencias:**
  - ✅ Performance optimizado para lectura
  - ✅ Escalabilidad independiente
  - ✅ Modelos simplificados
  - ⚠️ Complejidad de sincronización
  - ⚠️ Eventual consistency
  - ⚠️ Requiere infraestructura adicional

### 18.9. ADR-CD-009: Dependency Injection con Constructor Injection

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de testing unitario y flexibilidad de implementación.
- **Decisión:** Usar constructor injection para todas las dependencias.
- **Consecuencias:**
  - ✅ Testing con mocks fácil
  - ✅ Dependencias explícitas
  - ✅ Inmutabilidad de dependencias
  - ⚠️ Constructores largos
  - ⚠️ Requiere DI container
  - ⚠️ Overhead de configuración

### 18.10. ADR-CD-010: TypeScript Strict Mode

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de type safety y prevención de bugs en tiempo de compilación.
- **Decisión:** Usar TypeScript con strict mode habilitado.
- **Consecuencias:**
  - ✅ Type safety completo
  - ✅ Prevención de null/undefined bugs
  - ✅ Mejor DX con IDE
  - ⚠️ Código más verboso
  - ⚠️ Curva de aprendizaje
  - ⚠️ Requiere disciplina de tipos

---

## 19. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-001** | Over-engineering con tantos patrones | 4 | 3 | 12 | YAGNI principle, review arquitectónico | Architect |
| **RISK-CD-002** | Performance overhead de capas | 3 | 3 | 9 | Benchmarking continuo, profiling | SRE Lead |
| **RISK-CD-003** | Complejidad de event sourcing | 3 | 4 | 12 | Snapshots + documentación | Tech Lead |
| **RISK-CD-004** | Dificultad de testing de aggregates | 2 | 3 | 6 | Test helpers + fixtures | QA Lead |
| **RISK-CD-005** | Resistencia del equipo a DDD | 3 | 3 | 9 | Training + pair programming | Engineering Manager |

---

## 20. Evolución hacia Implementación

### 20.1. Roadmap de Implementación

| Fase | Duración | Entregable | Criterio de Éxito |
|------|----------|------------|-------------------|
| **Fase 1: Domain Layer** | 2 semanas | Entities, VOs, Events, Repository port | 100% unit tests passing |
| **Fase 2: Application Layer** | 2 semanas | Services, DTOs, Validators | Integration tests passing |
| **Fase 3: Infrastructure Layer** | 2 semanas | Repository impl, Publishers, Clients | E2E tests passing |
| **Fase 4: Interface Layer** | 1 semana | Controllers, Adapters | API contract tests passing |
| **Fase 5: Integration & Testing** | 1 semana | Full integration, load tests | Performance targets met |
| **TOTAL** | **8 semanas** | UC01 listo para producción | All quality gates passed |

### 20.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] Performance targets cumplidos (p95 < 1000ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
- [ ] Accessibility audit pasado (WCAG 2.1 AA)
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Code review aprobado por 2+ reviewers
- [ ] UAT con 10 santuarios beta completado

### 20.3. Métricas de Calidad de Código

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

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos implementados |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `03_Activity_Diagram.md` | Flujos implementados |
| `04_Initial_Domain_Model.md` | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` | Estados implementados |
| `06_Robustness_Diagram.md` | Componentes BCE refinados |
| `07_Sequence_Diagram.md` | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` | C4, event storming |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de clases |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en FirmaHibrida |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en Visibilidad |
| `Coding_Standards.md` (E) | Estándares de código |
| `API_Design_Standards.md` (E) | Estándares de APIs |

### 21.3. Estándares Externos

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

### 21.4. Herramientas Recomendadas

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

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Final Class Design con 55 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 10 patrones de diseño aplicados, 10 ADRs, 5 riesgos, roadmap de implementación y referencias cruzadas completas |

---

## 23. Anexos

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

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-01. Acceso obligatorio para Domain Architects, Tech Leads y Senior Developers.</i>
</div>