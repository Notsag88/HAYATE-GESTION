# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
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
- [16. Consideraciones Offline-First (KIDŌ)](#16-consideraciones-offline-first-kidō)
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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-02: Registrar Equino No Identificado (NN)**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**. Este diseño incorpora las particularidades únicas del UC02: **foto obligatoria con EXIF sanitization**, **ubicación generalizada**, **DID provisional**, **código de caso NN**, **deadline de regularización con alertas escalonadas**, **offline-first con KIDŌ**, y **vinculación opcional con denuncias**.

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para el registro NN
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface)
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service)
4. **Aplicar principios SOLID** (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion)
5. **Aplicar patrones GRASP** (Information Expert, Creator, Controller, Low Coupling, High Cohesion)
6. **Documentar relaciones** entre clases (asociación, agregación, composición, dependencia, herencia)
7. **Especificar invariantes** y reglas de negocio en código
8. **Servir como blueprint** para la implementación
9. **Facilitar trazabilidad** desde requisitos hasta código
10. **Permitir testing** unitario y de integración
11. **Soportar offline-first** con KIDŌ, CRDTs y SQLCipher
12. **Garantizar privacy by design** con EXIF sanitization y location generalization

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: EquinoNN (extensión de Equino con estado NN)
- ✅ **6 Entities**: FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada, Identificador (heredada), Propietario (heredada)
- ✅ **10 Value Objects**: DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, SenasParticulares, DeadlineRegularizacion, AlertaRegularizacion, CoordenadasGPS, DescripcionFisica, FirmaHibrida
- ✅ **5 Domain Events**: EquinoNNCreado, FotoReseñaAdjuntada, DenunciaVinculada, AlertaRegularizacionProgramada, SyncCompletado
- ✅ **1 Repository Interface**: EquinoNNRepository
- ✅ **18 Application Services**: RegistrationCoordinator, AuthenticationValidator, AuthorizationValidator, PhotoValidator, EXIFSanitizer, LocationGeneralizer, DescripcionValidator, EquipoValidator, CondicionValidator, DIDGenerator, CodigoCasoGenerator, DeadlineCalculator, AlertScheduler, PersistenceManager, EventPublisher, SealingManager, SyncManager, DenunciaLinker
- ✅ **2 Factories**: EquinoNNFactory, FotoReseñaFactory
- ✅ **5 Specifications**: UnicidadDIDProvisional, UnicidadCodigoCaso, FotoObligatoria, DeadlineValido, UbicacionGeneralizada
- ✅ **4 DTOs**: CrearEquinoNNCommand, EquinoNNResponse, FotoReseñaDTO, UbicacionGeneralizadaDTO
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, DuplicateException, OfflineException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing, CRDT)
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
| `04_Initial_Domain_Model.md` | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` | **Implementa**: reglas de negocio |
| `10_UC_Specific_Data_Model.md` | **Complementa**: modelo de datos |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC02 |
|--------|-------------------|
| **Aggregate Root** | EquinoNN (controla transacciones) |
| **Entity** | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada |
| **Value Object** | DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, etc. |
| **Domain Event** | EquinoNNCreado, FotoReseñaAdjuntada, DenunciaVinculada |
| **Repository** | EquinoNNRepository (interface) |
| **Factory** | EquinoNNFactory, FotoReseñaFactory |
| **Service (Domain)** | DeadlineCalculatorService (lógica de dominio) |
| **Service (Application)** | RegistrationCoordinator (orquestación) |
| **Specification** | UnicidadCodigoNN, FotoObligatoria, DeadlineValido |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | EquinoNN, FotoReseña, VOs, Events |
| **Application** | Casos de uso, orquestación | RegistrationCoordinator, Validators |
| **Infrastructure** | Persistencia, integración | PostgreSQLRepository, KafkaPublisher, KIDŌ |
| **Interface** | API, UI, CLI | REST Controller, MobileApp Adapter |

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
| **Information Expert** | EquinoNN conoce sus fotos y ubicación |
| **Creator** | EquinoNNFactory crea EquinoNN |
| **Controller** | RegistrationCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | EquinoNNFactory.create(), FotoReseñaFactory.create() |
| **Repository** | EquinoNNRepository |
| **Specification** | UnicidadCodigoNN, FotoObligatoria |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validation strategies, Sync strategies |
| **Builder** | EquinoNNBuilder |
| **Adapter** | Infrastructure adapters (KIDŌ, SQLCipher) |
| **Chain of Responsibility** | Validation chain (Photo → EXIF → Location → Description) |
| **Template Method** | Abstract sync process with concrete implementations |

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
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en EquinoNN |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `EquinoNN` |
| **Entity** | Sustantivo singular | `FotoReseña` |
| **Value Object** | Sustantivo singular | `DIDProvisional` |
| **Domain Event** | Sustantivo + verbo en pasado | `EquinoNNCreado` |
| **Repository** | Entidad + "Repository" | `EquinoNNRepository` |
| **Factory** | Entidad + "Factory" | `EquinoNNFactory` |
| **Service (App)** | Responsabilidad + "Service" | `RegistrationCoordinatorService` |
| **Service (Domain)** | Entidad + "Service" | `DeadlineCalculatorService` |
| **Specification** | Concepto + "Specification" | `UnicidadCodigoNNSpecification` |
| **DTO** | Operación + "DTO" | `CrearEquinoNNDTO` |
| **Command** | Operación + "Command" | `CrearEquinoNNCommand` |
| **Exception** | Concepto + "Exception" | `FotoObligatoriaException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC02_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam shadowing false

title Arquitectura por Capas — UC02 (疾風)

package "Interface Layer" as InterfaceLayer {
    rectangle "REST Controller\n(POST /v1/equinos/nn)" as Controller
    rectangle "MobileApp Adapter\n(KIDŌ)" as MobileAdapter
    rectangle "WebForm Adapter" as WebAdapter
}

package "Application Layer" as ApplicationLayer {
    rectangle "RegistrationCoordinator\nService" as Coord
    rectangle "AuthenticationValidator" as AuthVal
    rectangle "AuthorizationValidator" as AuthzVal
    rectangle "PhotoValidator" as PhotoVal
    rectangle "EXIFSanitizer" as EXIFSan
    rectangle "LocationGeneralizer" as LocGen
    rectangle "DescripcionValidator" as DescVal
    rectangle "EquipoValidator" as EquipoVal
    rectangle "CondicionValidator" as CondVal
    rectangle "DIDGenerator" as DIDGen
    rectangle "CodigoCasoGenerator" as CodigoGen
    rectangle "DeadlineCalculator" as DeadlineCalc
    rectangle "AlertScheduler" as AlertSched
    rectangle "PersistenceManager" as PersistMgr
    rectangle "EventPublisher" as EventPub
    rectangle "SealingManager" as SealMgr
    rectangle "SyncManager (KIDŌ)" as SyncMgr
    rectangle "DenunciaLinker" as DenunciaLink
}

package "Domain Layer" as DomainLayer {
    rectangle "EquinoNN (Aggregate Root)" as EquinoNN
    rectangle "FotoReseña (Entity)" as Foto
    rectangle "UbicacionGeneralizada (Entity)" as Ubicacion
    rectangle "EquipoRescate (Entity)" as Equipo
    rectangle "DenunciaAsociada (Entity)" as Denuncia
    rectangle "Identificador (Entity)" as Identif
    rectangle "Propietario (Entity)" as Propiet
    rectangle "DIDProvisional, CodigoCasoNN\nCondicionEquino, EdadAproximada\nSenasParticulares, DeadlineRegularizacion\nAlertaRegularizacion, CoordenadasGPS\nDescripcionFisica, FirmaHibrida" as VOs
    rectangle "EquinoNNCreado, FotoReseñaAdjuntada\nDenunciaVinculada, AlertaProgramada\nSyncCompletado" as Events
    rectangle "EquinoNNRepository\n(Port)" as RepoPort
}

package "Infrastructure Layer" as InfrastructureLayer {
    rectangle "PostgreSQLRepository\n(Adapter)" as PgRepo
    rectangle "KafkaPublisher\n(Adapter)" as KafkaPub
    rectangle "KIZUSHIClient\n(Adapter)" as KizushiClient
    rectangle "SHUGOClient\n(Adapter)" as ShugoClient
    rectangle "HITOClient\n(Adapter)" as HitoClient
    rectangle "NOTIFYClient\n(Adapter)" as NotifyClient
    rectangle "HOUSHIClient\n(Adapter)" as HoushiClient
    rectangle "RESCUEClient\n(Adapter)" as RescueClient
    rectangle "KIDŌEngine\n(Adapter)" as KidoEngine
    rectangle "SQLCipher\n(Adapter)" as SQLCipher
    rectangle "CRDTs (Yjs/Automerge)\n(Adapter)" as CRDTs
}

Controller --> Coord : "uses"
MobileAdapter --> Coord : "uses"
WebAdapter --> Coord : "uses"

Coord --> AuthVal : "uses"
Coord --> AuthzVal : "uses"
Coord --> PhotoVal : "uses"
Coord --> EXIFSan : "uses"
Coord --> LocGen : "uses"
Coord --> DescVal : "uses"
Coord --> EquipoVal : "uses"
Coord --> CondVal : "uses"
Coord --> DIDGen : "uses"
Coord --> CodigoGen : "uses"
Coord --> DeadlineCalc : "uses"
Coord --> AlertSched : "uses"
Coord --> PersistMgr : "uses"
Coord --> EventPub : "uses"
Coord --> SealMgr : "uses"
Coord --> SyncMgr : "uses"
Coord --> DenunciaLink : "uses"

Coord --> EquinoNN : "creates"
PersistMgr --> RepoPort : "uses (port)"
EventPub --> Events : "publishes"
SyncMgr --> KidoEngine : "uses"

RepoPort <|.. PgRepo : "implements"
EventPub <|.. KafkaPub : "implements"
PhotoVal --> SQLCipher : "uses (offline)"
LocGen --> CRDTs : "uses (sync)"
DenunciaLink --> HoushiClient : "uses"
CondVal --> RescueClient : "uses (if critical)"

note right of DomainLayer
  **Sin dependencias**
  hacia otras capas
  (Domain Purity)
end note

note right of InfrastructureLayer
  **Implementa ports**
  definidos en Domain
end note

note right of KidoEngine
  **Offline-First:**
  - SQLCipher encryption
  - CRDTs conflict resolution
  - Sync queue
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
@startuml UC02_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam classAttributeIconSize 0

title Diseño Final de Clases — UC02: Registrar Equino NN (疾風)

package "🎯 Domain Layer" {
    
    class EquinoNN <<Aggregate Root>> {
        - id: UUID
        - didProvisional: DIDProvisional
        - codigoCaso: CodigoCasoNN
        - nombre: string?
        - descripcionFisica: DescripcionFisica
        - condicion: CondicionEquino
        - estadoVital: EstadoVital
        - tenantId: UUID
        - equipoRescate: EquipoRescate
        - deadlineRegularizacion: DeadlineRegularizacion
        - version: number
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - fotosReseña: FotoReseña[]
        - ubicacionGeneralizada: UbicacionGeneralizada
        - denunciaAsociada: DenunciaAsociada?
        - legalHoldActivo: boolean
        - offlineSyncStatus: OfflineSyncStatus
        + static create(command: CrearEquinoNNCommand): Result<EquinoNN, Error>
        + agregarFotoReseña(foto: FotoReseña): Result<void, Error>
        + asignarUbicacion(ubicacion: UbicacionGeneralizada): Result<void, Error>
        + asignarEquipoRescate(equipo: EquipoRescate): Result<void, Error>
        + vincularDenuncia(denuncia: DenunciaAsociada): Result<void, Error>
        + activarLegalHold(): Result<void, Error>
        + desactivarLegalHold(): Result<void, Error>
        + regularizar(did: DID, identificadores: Identificador[]): Result<void, Error>
        + calcularDiasRestantes(): number
        + estaVencido(): boolean
        + requiereAtencionInmediata(): boolean
        + marcarSyncPendiente(): void
        + marcarSyncCompletado(): void
    }
    
    class FotoReseña <<Entity>> {
        - id: UUID
        - equinoNNId: UUID
        - url: URI
        - hashSHA512: string
        - firmaPQC: FirmaHibrida
        - fechaCaptura: DateTime
        - dispositivo: string?
        - exifSanitizado: boolean
        - esPrincipal: boolean
        + static crear(url: URI, hash: string, firma: FirmaHibrida): Result<FotoReseña, Error>
        + verificarIntegridad(): Result<boolean, Error>
        + sanitizarEXIF(): Result<void, Error>
    }
    
    class UbicacionGeneralizada <<Entity>> {
        - id: UUID
        - equinoNNId: UUID
        - ciudad: string
        - region: string
        - pais: string
        - descripcionTextual: string?
        - fechaRegistro: DateTime
        - generalizadaDesde: CoordenadasGPS?
        + static crear(ciudad: string, region: string, pais: string): Result<UbicacionGeneralizada, Error>
        + static generalizarDeCoordenadas(coords: CoordenadasGPS): Result<UbicacionGeneralizada, Error>
        + validar(): Result<boolean, Error>
        + tieneCoordenadasExactas(): boolean
    }
    
    class EquipoRescate <<Entity>> {
        - id: UUID
        - nombre: string
        - tenantId: UUID
        - activo: boolean
        - miembros: MiembroEquipo[]
        - vehiculo: string?
        + validar(): Result<boolean, Error>
        + agregarMiembro(miembro: MiembroEquipo): Result<void, Error>
        + removerMiembro(actorDID: DID): Result<void, Error>
    }
    
    class DenunciaAsociada <<Entity>> {
        - id: UUID
        - equinoNNId: UUID
        - numeroDenuncia: string
        - organismo: string
        - fechaDenuncia: DateTime
        - denuncianteDID: DID?
        - zkpProof: string?
        - legalHoldActivado: boolean
        + static crear(numero: string, organismo: string): Result<DenunciaAsociada, Error>
        + activarLegalHold(): Result<void, Error>
        + protegerIdentidadDenunciante(): Result<void, Error>
        + validarConHOUSHI(): Promise<boolean>
    }
    
    class MiembroEquipo <<Value Object>> {
        - actorDID: DID
        - nombre: string
        - rol: string
    }
    
    class DIDProvisional <<Value Object>> {
        - method: string
        - prefix: string
        - identifier: string
        + static crear(): Result<DIDProvisional, Error>
        + validar(): boolean
        + toString(): string
        + convertirADIDDefinitivo(): DID
    }
    
    class CodigoCasoNN <<Value Object>> {
        - prefijo: string
        - anio: integer
        - numeroSecuencial: integer
        + static generar(anio: integer, secuencia: integer): Result<CodigoCasoNN, Error>
        + validar(): boolean
        + toString(): string
        + resetAnual(): void
    }
    
    class CondicionEquino <<Value Object>> {
        - valor: CondicionEquinoEnum
        + static crear(valor: CondicionEquinoEnum): Result<CondicionEquino, Error>
        + esCritica(): boolean
        + requiereAtencionInmediata(): boolean
        + validar(): boolean
    }
    
    class EdadAproximada <<Value Object>> {
        - rango: EdadAproximadaEnum
        + static crear(rango: EdadAproximadaEnum): Result<EdadAproximada, Error>
        + validar(): boolean
        + toString(): string
    }
    
    class SenasParticulares <<Value Object>> {
        - descripcion: string
        + static crear(descripcion: string): Result<SenasParticulares, Error>
        + validar(): boolean
        + toString(): string
    }
    
    class DeadlineRegularizacion <<Value Object>> {
        - fechaRegistro: DateTime
        - diasPlazo: integer
        - fechaDeadline: DateTime
        - alertasProgramadas: AlertaRegularizacion[]
        + static crear(fechaRegistro: DateTime, diasPlazo: integer): Result<DeadlineRegularizacion, Error>
        + estaVencido(): boolean
        + diasRestantes(): integer
        + calcularAlertas(): Result<AlertaRegularizacion[], Error>
        + validar(): boolean
    }
    
    class AlertaRegularizacion <<Value Object>> {
        - tipo: TipoAlertaEnum
        - fechaProgramada: DateTime
        - destinatarios: DID[]
        - enviada: boolean
        + validar(): boolean
    }
    
    class CoordenadasGPS <<Value Object>> {
        - latitud: decimal
        - longitud: decimal
        - precision: decimal?
        - fechaCaptura: DateTime
        + validar(): boolean
        + generalizar(): Result<UbicacionGeneralizada, Error>
    }
    
    class DescripcionFisica <<Value Object>> {
        - sexo: Sexo
        - edadAproximada: EdadAproximada
        - capa: string?
        - senasParticulares: SenasParticulares?
        + static crear(sexo: Sexo, edad: EdadAproximada, capa?: string): Result<DescripcionFisica, Error>
        + validar(): boolean
        + esCompleta(): boolean
    }
    
    class FirmaHibrida <<Value Object>> {
        - clasica: string
        - pqc: string
        - timestamp: DateTime
        - ltvArchiveRef: string
        + validar(): boolean
    }
    
    class OfflineSyncStatus <<Value Object>> {
        - status: SyncStatusEnum
        - lastSyncAt: DateTime?
        - pendingChanges: integer
        + static crear(): OfflineSyncStatus
        + marcarPendiente(): void
        + marcarSincronizado(): void
    }
    
    class EquinoNNCreado <<Domain Event>> {
        + equinoNNId: UUID
        + didProvisional: DIDProvisional
        + codigoCaso: CodigoCasoNN
        + descripcionFisica: DescripcionFisica
        + condicion: CondicionEquino
        + ubicacion: UbicacionGeneralizada
        + equipoRescate: EquipoRescate
        + deadlineRegularizacion: DeadlineRegularizacion
        + tenantId: UUID
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class FotoReseñaAdjuntada <<Domain Event>> {
        + equinoNNId: UUID
        + fotoId: UUID
        + hashSHA512: string
        + timestamp: DateTime
    }
    
    class DenunciaVinculada <<Domain Event>> {
        + equinoNNId: UUID
        + denunciaId: UUID
        + numeroDenuncia: string
        + legalHoldActivado: boolean
        + timestamp: DateTime
    }
    
    class AlertaRegularizacionProgramada <<Domain Event>> {
        + equinoNNId: UUID
        + tipoAlerta: TipoAlertaEnum
        + fechaProgramada: DateTime
        + destinatarios: DID[]
        + timestamp: DateTime
    }
    
    class SyncCompletado <<Domain Event>> {
        + equinoNNId: UUID
        + syncTimestamp: DateTime
        + datosSincronizados: string[]
        + timestamp: DateTime
    }
    
    interface EquinoNNRepository <<Port>> {
        + save(equinoNN: EquinoNN): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<EquinoNN, Error>>
        + findByDIDProvisional(did: DIDProvisional): Promise<Result<EquinoNN, Error>>
        + findByCodigoCaso(codigo: CodigoCasoNN): Promise<Result<EquinoNN, Error>>
        + findByTenant(tenantId: UUID, page: number, pageSize: number): Promise<Result<EquinoNN[], Error>>
        + countByTenant(tenantId: UUID): Promise<number>
        + findPendingSync(tenantId: UUID): Promise<Result<EquinoNN[], Error>>
    }
}

package "📦 Application Layer" {
    
    class RegistrationCoordinatorService {
        - authValidator: AuthenticationValidator
        - authzValidator: AuthorizationValidator
        - photoValidator: PhotoValidator
        - exifSanitizer: EXIFSanitizer
        - locationGeneralizer: LocationGeneralizer
        - descValidator: DescripcionValidator
        - equipoValidator: EquipoValidator
        - condicionValidator: CondicionValidator
        - didGenerator: DIDGenerator
        - codigoGenerator: CodigoCasoGenerator
        - deadlineCalculator: DeadlineCalculator
        - alertScheduler: AlertScheduler
        - persistenceManager: PersistenceManager
        - eventPublisher: EventPublisher
        - sealingManager: SealingManager
        - syncManager: SyncManager
        - denunciaLinker: DenunciaLinker
        + registerEquinoNN(command: CrearEquinoNNCommand, actor: ActorContext): Promise<Result<EquinoNNResponse, Error>>
    }
    
    class AuthenticationValidator {
        - shugoClient: SHUGOClient
        + validateToken(token: string): Promise<Result<Claims, Error>>
    }
    
    class AuthorizationValidator {
        - shugoClient: SHUGOClient
        + checkPermission(claims: Claims, action: string, resource: Resource): Promise<Result<boolean, Error>>
    }
    
    class PhotoValidator {
        + validate(photo: ImageFile): Result<void, ValidationError[]>
        + validateFormat(photo: ImageFile): Result<void, Error>
        + validateSize(photo: ImageFile): Result<void, Error>
    }
    
    class EXIFSanitizer {
        + sanitize(photo: ImageFile): Result<ImageFile, Error>
        + removeGPSData(photo: ImageFile): ImageFile
        + removeDeviceData(photo: ImageFile): ImageFile
        + removeDateTime(photo: ImageFile): ImageFile
    }
    
    class LocationGeneralizer {
        + generalize(coords: CoordenadasGPS): Result<UbicacionGeneralizada, Error>
        + generalizeFromManualInput(input: ManualLocationInput): Result<UbicacionGeneralizada, Error>
    }
    
    class DescripcionValidator {
        + validate(desc: DescripcionFisica): Result<void, ValidationError[]>
    }
    
    class EquipoValidator {
        - hitoClient: HITOClient
        + validate(equipoId: UUID): Promise<Result<void, Error>>
    }
    
    class CondicionValidator {
        + validate(condicion: CondicionEquino): Result<void, Error>
    }
    
    class DIDGenerator {
        - kizushiClient: KIZUSHIClient
        + generateDIDProvisional(): Promise<Result<DIDProvisional, Error>>
        + createDIDDocument(did: DIDProvisional, keys: KeyPair): Promise<Result<DIDDocument, Error>>
        + publishDIDDocument(did: DIDProvisional, document: DIDDocument): Promise<Result<void, Error>>
    }
    
    class CodigoCasoGenerator {
        - repository: EquinoNNRepository
        + generateCodigo(anio: number): Promise<Result<CodigoCasoNN, Error>>
        + generateCodigoOffline(): Result<CodigoCasoNN, Error>
    }
    
    class DeadlineCalculator {
        + calculateDeadline(fechaRegistro: Date, diasPlazo: number): Result<DeadlineRegularizacion, Error>
        + calculateAlertas(deadline: DeadlineRegularizacion): Result<AlertaRegularizacion[], Error>
    }
    
    class AlertScheduler {
        - notifyClient: NOTIFYClient
        + scheduleAlerts(alertas: AlertaRegularizacion[]): Promise<Result<void, Error>>
        + cancelAlerts(equinoNNId: UUID): Promise<Result<void, Error>>
        + resendAlerts(equinoNNId: UUID): Promise<Result<void, Error>>
    }
    
    class PersistenceManager {
        - repository: EquinoNNRepository
        + persistEquinoNN(equinoNN: EquinoNN): Promise<Result<void, Error>>
    }
    
    class EventPublisher {
        - kafkaProducer: KafkaProducer
        + publishEvent(event: DomainEvent): Promise<Result<void, Error>>
    }
    
    class SealingManager {
        - kizushiClient: KIZUSHIClient
        + sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
    }
    
    class SyncManager {
        - kidoEngine: KIDŌEngine
        - crdts: CRDTs
        + syncPendingData(): Promise<Result<void, Error>>
        + enqueueForSync(data: EquinoNNData): Promise<Result<void, Error>>
        + resolveConflicts(local: EquinoNNData, remote: EquinoNNData): Result<EquinoNNData, Error>
    }
    
    class DenunciaLinker {
        - houshiClient: HOUSHIClient
        + linkDenuncia(equinoNN: EquinoNN, denuncia: DenunciaAsociada): Promise<Result<void, Error>>
        + unlinkDenuncia(equinoNN: EquinoNN): Promise<Result<void, Error>>
        + activateLegalHold(equinoNN: EquinoNN): Promise<Result<void, Error>>
    }
}

package "🖥️ Interface Layer" {
    
    class EquinoNNController {
        - coordinator: RegistrationCoordinatorService
        + post(body: CrearEquinoNNDTO, headers: RequestHeaders): Promise<Response>
    }
    
    class CrearEquinoNNDTO {
        + descripcion_fisica: DescripcionFisicaDTO
        + condicion: string
        + ubicacion: UbicacionGeneralizadaDTO
        + equipo_rescate_id: string
        + foto: File
        + fotos_adicionales?: File[]
        + denuncia_asociada?: DenunciaDTO
        + tenant_id: string
    }
    
    class EquinoNNResponseDTO {
        + id: string
        + did_provisional: string
        + codigo_caso: string
        + nombre?: string
        + descripcion_fisica: DescripcionFisicaDTO
        + condicion: string
        + estado_vital: string
        + ubicacion: UbicacionGeneralizadaDTO
        + equipo_rescate: EquipoRescateDTO
        + deadline_regularizacion: string
        + alertas_programadas: AlertaDTO[]
        + fotos: FotoReseñaDTO[]
        + denuncia_asociada?: DenunciaDTO
        + legal_hold_activo: boolean
    }
}

package "⚙️ Infrastructure Layer" {
    
    class PostgreSQLEquinoNNRepository {
        - connection: Pool
        + save(equinoNN: EquinoNN): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<EquinoNN, Error>>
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
    }
    
    class HITOClient {
        - httpClient: HttpClient
        + validateEquipo(equipoId: UUID): Promise<Result<EquipoInfo, Error>>
    }
    
    class NOTIFYClient {
        - httpClient: HttpClient
        + sendAlert(alert: AlertaRegularizacion): Promise<Result<void, Error>>
    }
    
    class HOUSHIClient {
        - httpClient: HttpClient
        + validateDenuncia(numero: string): Promise<Result<DenunciaInfo, Error>>
    }
    
    class RESCUEClient {
        - httpClient: HttpClient
        + createEmergencyTicket(equinoNNId: UUID): Promise<Result<void, Error>>
    }
    
    class KIDŌEngine {
        - sqlCipher: SQLCipher
        - crdts: CRDTs
        + saveLocal(data: EquinoNNData): Promise<Result<void, Error>>
        + syncWithServer(): Promise<Result<void, Error>>
        + resolveConflicts(local: EquinoNNData, remote: EquinoNNData): Result<EquinoNNData, Error>
    }
}

' Relaciones de dominio
EquinoNN "1" *-- "1..*" FotoReseña
EquinoNN "1" *-- "1" UbicacionGeneralizada
EquinoNN "1" *-- "1" EquipoRescate
EquinoNN "1" *-- "0..1" DenunciaAsociada
EquinoNN "1" -- "1" DIDProvisional
EquinoNN "1" -- "1" CodigoCasoNN
EquinoNN "1" -- "1" DescripcionFisica
EquinoNN "1" -- "1" CondicionEquino
EquinoNN "1" -- "1" DeadlineRegularizacion
EquinoNN "1" -- "1" OfflineSyncStatus

DescripcionFisica "1" -- "1" EdadAproximada
DescripcionFisica "1" -- "0..1" SenasParticulares

UbicacionGeneralizada "0..1" -- "0..1" CoordenadasGPS
FotoReseña "1" -- "1" FirmaHibrida
EquipoRescate "1" *-- "1..*" MiembroEquipo
DeadlineRegularizacion "1" *-- "4" AlertaRegularizacion

EquinoNN ..> EquinoNNCreado : "emits"
EquinoNN ..> FotoReseñaAdjuntada : "emits"
EquinoNN ..> DenunciaVinculada : "emits"
EquinoNN ..> AlertaRegularizacionProgramada : "emits"
EquinoNN ..> SyncCompletado : "emits"

' Relaciones de aplicación
RegistrationCoordinatorService --> AuthenticationValidator
RegistrationCoordinatorService --> AuthorizationValidator
RegistrationCoordinatorService --> PhotoValidator
RegistrationCoordinatorService --> EXIFSanitizer
RegistrationCoordinatorService --> LocationGeneralizer
RegistrationCoordinatorService --> DescripcionValidator
RegistrationCoordinatorService --> EquipoValidator
RegistrationCoordinatorService --> CondicionValidator
RegistrationCoordinatorService --> DIDGenerator
RegistrationCoordinatorService --> CodigoCasoGenerator
RegistrationCoordinatorService --> DeadlineCalculator
RegistrationCoordinatorService --> AlertScheduler
RegistrationCoordinatorService --> PersistenceManager
RegistrationCoordinatorService --> EventPublisher
RegistrationCoordinatorService --> SealingManager
RegistrationCoordinatorService --> SyncManager
RegistrationCoordinatorService --> DenunciaLinker

PersistenceManager --> EquinoNNRepository
EventPublisher --> EquinoNNCreado
SealingManager --> KIZUSHIClient
SyncManager --> KIDŌEngine
DenunciaLinker --> HOUSHIClient

' Relaciones de interfaz
EquinoNNController --> RegistrationCoordinatorService
EquinoNNController --> CrearEquinoNNDTO
EquinoNNController --> EquinoNNResponseDTO

' Relaciones de infraestructura
PostgreSQLEquinoNNRepository ..|> EquinoNNRepository
KafkaEventPublisher ..|> EventPublisher

@enduml
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | EquinoNN |
| **Domain** | Entity | 6 | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada, Identificador, Propietario |
| **Domain** | Value Object | 11 | DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, SenasParticulares, DeadlineRegularizacion, AlertaRegularizacion, CoordenadasGPS, DescripcionFisica, FirmaHibrida, OfflineSyncStatus, MiembroEquipo |
| **Domain** | Domain Event | 5 | EquinoNNCreado, FotoReseñaAdjuntada, DenunciaVinculada, AlertaRegularizacionProgramada, SyncCompletado |
| **Domain** | Repository Port | 1 | EquinoNNRepository |
| **Application** | Service | 18 | RegistrationCoordinator, Validators, Generators, Managers |
| **Application** | Factory | 2 | EquinoNNFactory, FotoReseñaFactory |
| **Application** | Specification | 5 | UnicidadDIDProvisional, UnicidadCodigoCaso, FotoObligatoria, DeadlineValido, UbicacionGeneralizada |
| **Application** | DTO | 4 | CrearEquinoNNCommand, EquinoNNResponse, FotoReseñaDTO, UbicacionGeneralizadaDTO |
| **Application** | Exception | 12 | FotoObligatoriaException, EXIFSanitizationException, LocationExactaException, etc. |
| **Interface** | Controller | 1 | EquinoNNController |
| **Interface** | Adapter | 3 | MobileAppAdapter, WebFormAdapter, APIAdapter |
| **Infrastructure** | Repository Adapter | 1 | PostgreSQLEquinoNNRepository |
| **Infrastructure** | Publisher Adapter | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 8 | KIZUSHI, SHUGO, HITO, NOTIFY, HOUSHI, RESCUE, KIDŌ, SQLCipher |
| **TOTAL** | — | **73** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: EquinoNN

```typescript
// domain/entities/equino-nn.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { DIDProvisional } from '../value-objects/did-provisional.vo';
import { CodigoCasoNN } from '../value-objects/codigo-caso-nn.vo';
import { CondicionEquino } from '../value-objects/condicion-equino.vo';
import { DescripcionFisica } from '../value-objects/descripcion-fisica.vo';
import { DeadlineRegularizacion } from '../value-objects/deadline-regularizacion.vo';
import { OfflineSyncStatus } from '../value-objects/offline-sync-status.vo';
import { FotoReseña } from './foto-reseña.entity';
import { UbicacionGeneralizada } from './ubicacion-generalizada.entity';
import { EquipoRescate } from './equipo-rescate.entity';
import { DenunciaAsociada } from './denuncia-asociada.entity';
import { EquinoNNCreado } from '../events/equino-nn-creado.event';
import { CrearEquinoNNCommand } from '../../application/dtos/crear-equino-nn.command';

export class EquinoNN extends AggregateRoot {
  private constructor(props: EquinoNNProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static create(command: CrearEquinoNNCommand): Result<EquinoNN, Error> {
    // Validar command
    const didProvisionalResult = DIDProvisional.crear();
    if (didProvisionalResult.isFailure) return Result.fail(didProvisionalResult.error);
    
    const codigoCasoResult = CodigoCasoNN.generar(command.anio, command.secuencia);
    if (codigoCasoResult.isFailure) return Result.fail(codigoCasoResult.error);
    
    const condicionResult = CondicionEquino.crear(command.condicion);
    if (condicionResult.isFailure) return Result.fail(condicionResult.error);
    
    const descripcionResult = DescripcionFisica.crear(command.descripcionFisica);
    if (descripcionResult.isFailure) return Result.fail(descripcionResult.error);
    
    const deadlineResult = DeadlineRegularizacion.crear(new Date(), 90);
    if (deadlineResult.isFailure) return Result.fail(deadlineResult.error);
    
    const offlineSyncStatus = OfflineSyncStatus.crear();
    
    const equinoNN = new EquinoNN({
      id: uuidv4(),
      didProvisional: didProvisionalResult.value,
      codigoCaso: codigoCasoResult.value,
      nombre: command.nombre || null,
      descripcionFisica: descripcionResult.value,
      condicion: condicionResult.value,
      estadoVital: EstadoVital.NN,
      tenantId: TenantId.crear(command.tenantId).value,
      equipoRescate: command.equipoRescate,
      deadlineRegularizacion: deadlineResult.value,
      offlineSyncStatus,
      version: 1,
      createdAt: new Date(),
      updatedAt: new Date(),
      deletedAt: null,
      fotosReseña: [],
      ubicacionGeneralizada: null,
      denunciaAsociada: null,
      legalHoldActivo: false,
    });
    
    // Emitir evento de dominio
    equinoNN.addEvent(new EquinoNNCreado({
      equinoNNId: equinoNN.id,
      didProvisional: equinoNN.didProvisional,
      codigoCaso: equinoNN.codigoCaso,
      descripcionFisica: equinoNN.descripcionFisica,
      condicion: equinoNN.condicion,
      ubicacion: equinoNN.ubicacionGeneralizada,
      equipoRescate: equinoNN.equipoRescate,
      deadlineRegularizacion: equinoNN.deadlineRegularizacion,
      tenantId: equinoNN.tenantId,
      actorDID: command.actorDID,
      timestamp: new Date(),
    }));
    
    return Result.ok(equinoNN);
  }
  
  public agregarFotoReseña(foto: FotoReseña): Result<void, Error> {
    // Invariante: al menos una foto obligatoria
    if (foto.esPrincipal && this.fotosReseña.some(f => f.esPrincipal)) {
      return Result.fail(new FotoPrincipalDuplicadaError(this.id));
    }
    
    // Invariante: máximo 5 fotos
    if (this.fotosReseña.length >= 5) {
      return Result.fail(new MaxFotosExceededException(this.id));
    }
    
    // Validar EXIF sanitizado
    if (!foto.exifSanitizado) {
      return Result.fail(new EXIFNoSanitizadoError(foto.id));
    }
    
    this.fotosReseña.push(foto);
    this.updatedAt = new Date();
    this.version += 1;
    
    this.addEvent(new FotoReseñaAdjuntada({
      equinoNNId: this.id,
      fotoId: foto.id,
      hashSHA512: foto.hashSHA512,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public asignarUbicacion(ubicacion: UbicacionGeneralizada): Result<void, Error> {
    // Invariante: nunca coordenadas exactas
    if (ubicacion.tieneCoordenadasExactas()) {
      return Result.fail(new UbicacionConCoordenadasExactasError(this.id));
    }
    
    this.ubicacionGeneralizada = ubicacion;
    this.updatedAt = new Date();
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public asignarEquipoRescate(equipo: EquipoRescate): Result<void, Error> {
    // Invariante: equipo debe existir y estar activo
    if (!equipo.activo) {
      return Result.fail(new EquipoInactivoError(equipo.id));
    }
    
    this.equipoRescate = equipo;
    this.updatedAt = new Date();
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public vincularDenuncia(denuncia: DenunciaAsociada): Result<void, Error> {
    if (this.denunciaAsociada) {
      return Result.fail(new DenunciaYaVinculadaError(this.id));
    }
    
    this.denunciaAsociada = denuncia;
    this.updatedAt = new Date();
    this.version += 1;
    
    // Activar Legal Hold automáticamente
    this.activarLegalHold();
    
    this.addEvent(new DenunciaVinculada({
      equinoNNId: this.id,
      denunciaId: denuncia.id,
      numeroDenuncia: denuncia.numeroDenuncia,
      legalHoldActivado: true,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public activarLegalHold(): Result<void, Error> {
    if (!this.denunciaAsociada) {
      return Result.fail(new LegalHoldSinDenunciaError(this.id));
    }
    
    this.legalHoldActivo = true;
    this.updatedAt = new Date();
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public desactivarLegalHold(): Result<void, Error> {
    if (!this.legalHoldActivo) {
      return Result.fail(new LegalHoldNoActivoError(this.id));
    }
    
    this.legalHoldActivo = false;
    this.updatedAt = new Date();
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public regularizar(did: DID, identificadores: Identificador[]): Result<void, Error> {
    // Invariante: solo equinos en estado NN pueden regularizarse
    if (this.estadoVital !== EstadoVital.NN) {
      return Result.fail(new EquinoNoNNError(this.id));
    }
    
    // Invariante: deadline no vencido
    if (this.deadlineRegularizacion.estaVencido()) {
      return Result.fail(new DeadlineVencidoError(this.id));
    }
    
    // Invariante: al menos un identificador
    if (identificadores.length === 0) {
      return Result.fail(new SinIdentificadoresError(this.id));
    }
    
    this.estadoVital = EstadoVital.Activo;
    this.updatedAt = new Date();
    this.version += 1;
    
    // Migrar DID provisional a definitivo
    this.didProvisional = did;
    
    return Result.ok(undefined);
  }
  
  public calcularDiasRestantes(): number {
    return this.deadlineRegularizacion.diasRestantes();
  }
  
  public estaVencido(): boolean {
    return this.deadlineRegularizacion.estaVencido();
  }
  
  public requiereAtencionInmediata(): boolean {
    return this.condicion.esCritica() || this.condicion.requiereAtencionInmediata();
  }
  
  public marcarSyncPendiente(): void {
    this.offlineSyncStatus.marcarPendiente();
    this.updatedAt = new Date();
  }
  
  public marcarSyncCompletado(): void {
    this.offlineSyncStatus.marcarSincronizado();
    this.updatedAt = new Date();
    
    this.addEvent(new SyncCompletado({
      equinoNNId: this.id,
      syncTimestamp: new Date(),
      datosSincronizados: ['equinoNN', 'fotos', 'ubicacion', 'equipo'],
      timestamp: new Date(),
    }));
  }
  
  private validateInvariants(): void {
    // INV-UC02-001: DID provisional único
    if (!this.didProvisional.validar()) {
      throw new InvarianteVioladoError(`DID provisional inválido: ${this.didProvisional}`);
    }
    
    // INV-UC02-002: Código de caso único
    if (!this.codigoCaso.validar()) {
      throw new InvarianteVioladoError(`Código de caso inválido: ${this.codigoCaso}`);
    }
    
    // INV-UC02-003: Foto obligatoria
    if (this.fotosReseña.length === 0 && this.isNew) {
      throw new InvarianteVioladoError('Equino NN debe tener al menos 1 foto de reseña');
    }
    
    // INV-UC02-004: Ubicación generalizada
    if (this.ubicacionGeneralizada && this.ubicacionGeneralizada.tieneCoordenadasExactas()) {
      throw new InvarianteVioladoError('Ubicación no debe tener coordenadas exactas');
    }
    
    // INV-UC02-005: Estado vital NN
    if (this.estadoVital !== EstadoVital.NN) {
      throw new InvarianteVioladoError(`Estado vital debe ser NN, recibido: ${this.estadoVital}`);
    }
    
    // INV-UC02-006: Deadline calculado
    const diasDiferencia = this.deadlineRegularizacion.fechaDeadline.diff(this.createdAt, 'days');
    if (diasDiferencia !== 90) {
      throw new InvarianteVioladoError(`Deadline debe ser 90 días, recibido: ${diasDiferencia}`);
    }
    
    // INV-UC02-007: Equipo de rescate obligatorio
    if (!this.equipoRescate) {
      throw new InvarianteVioladoError('Equino NN debe tener equipo de rescate asignado');
    }
    
    // INV-UC02-008: Condición válida
    if (!this.condicion.validar()) {
      throw new InvarianteVioladoError(`Condición inválida: ${this.condicion.valor}`);
    }
    
    // INV-UC02-009: Descripción física completa
    if (!this.descripcionFisica.esCompleta()) {
      throw new InvarianteVioladoError('Descripción física debe estar completa (sexo, edad, capa)');
    }
    
    // INV-UC02-010: Versionado positivo
    if (this.version < 0) {
      throw new InvarianteVioladoError(`Versión debe ser >= 0, recibido: ${this.version}`);
    }
    
    // INV-UC02-011: Timestamps consistentes
    if (this.createdAt > this.updatedAt) {
      throw new InvarianteVioladoError('createdAt debe ser <= updatedAt');
    }
    
    // INV-UC02-012: Legal Hold solo con denuncia
    if (this.legalHoldActivo && !this.denunciaAsociada) {
      throw new InvarianteVioladoError('Legal Hold solo puede activarse si hay denuncia vinculada');
    }
    
    // INV-UC02-013: EXIF sanitizado en fotos
    const fotosSinSanitizar = this.fotosReseña.filter(f => !f.exifSanitizado);
    if (fotosSinSanitizar.length > 0) {
      throw new InvarianteVioladoError('Todas las fotos deben tener EXIF sanitizado');
    }
    
    // INV-UC02-014: Firma PQC en fotos
    const fotosSinFirma = this.fotosReseña.filter(f => !f.firmaPQC.validar());
    if (fotosSinFirma.length > 0) {
      throw new InvarianteVioladoError('Todas las fotos deben tener firma PQC válida');
    }
    
    // INV-UC02-015: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError('Equino NN debe pertenecer a un tenant');
    }
    
    // INV-UC02-016: Código de caso formato válido
    if (!/NN-\d{4}-\d{5}/.test(this.codigoCaso.toString())) {
      throw new InvarianteVioladoError(`Código de caso formato inválido: ${this.codigoCaso}`);
    }
    
    // INV-UC02-017: DID provisional formato válido
    if (!/^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/.test(this.didProvisional.toString())) {
      throw new InvarianteVioladoError(`DID provisional formato inválido: ${this.didProvisional}`);
    }
    
    // INV-UC02-018: Alertas programadas
    if (this.deadlineRegularizacion.alertasProgramadas.length !== 4) {
      throw new InvarianteVioladoError('Deben programarse 4 alertas (30d, 7d, 0d, +7d)');
    }
  }
}

interface EquinoNNProps {
  id: UUID;
  didProvisional: DIDProvisional;
  codigoCaso: CodigoCasoNN;
  nombre: string | null;
  descripcionFisica: DescripcionFisica;
  condicion: CondicionEquino;
  estadoVital: EstadoVital;
  tenantId: TenantId;
  equipoRescate: EquipoRescate;
  deadlineRegularizacion: DeadlineRegularizacion;
  offlineSyncStatus: OfflineSyncStatus;
  version: number;
  createdAt: DateTime;
  updatedAt: DateTime;
  deletedAt: DateTime | null;
  fotosReseña: FotoReseña[];
  ubicacionGeneralizada: UbicacionGeneralizada | null;
  denunciaAsociada: DenunciaAsociada | null;
  legalHoldActivo: boolean;
}
```

### 6.2. Entities

#### **FotoReseña**

```typescript
// domain/entities/foto-reseña.entity.ts
export class FotoReseña extends Entity<FotoReseñaProps> {
  public static crear(url: URI, hash: string, firma: FirmaHibrida, esPrincipal: boolean): Result<FotoReseña, Error> {
    // Validar hash SHA-512
    if (!/^[a-f0-9]{128}$/.test(hash)) {
      return Result.fail(new HashInvalidoError(hash));
    }
    
    // Validar firma PQC
    if (!firma.validar()) {
      return Result.fail(new FirmaPQCInvalidaError());
    }
    
    return Result.ok(new FotoReseña({
      id: uuidv4(),
      url,
      hashSHA512: hash,
      firmaPQC: firma,
      fechaCaptura: new Date(),
      dispositivo: null,
      exifSanitizado: true,
      esPrincipal,
    }));
  }
  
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
  
  public sanitizarEXIF(): Result<void, Error> {
    // Eliminar metadatos EXIF sensibles
    this.props.exifSanitizado = true;
    return Result.ok(undefined);
  }
}
```

#### **UbicacionGeneralizada**

```typescript
// domain/entities/ubicacion-generalizada.entity.ts
export class UbicacionGeneralizada extends Entity<UbicacionGeneralizadaProps> {
  public static crear(ciudad: string, region: string, pais: string): Result<UbicacionGeneralizada, Error> {
    // Validar que no haya coordenadas exactas
    if (ciudad.includes(',') || region.includes(',')) {
      return Result.fail(new CoordenadasExactasDetectadasError());
    }
    
    return Result.ok(new UbicacionGeneralizada({
      id: uuidv4(),
      ciudad,
      region,
      pais,
      descripcionTextual: null,
      fechaRegistro: new Date(),
      generalizadaDesde: null,
    }));
  }
  
  public static generalizarDeCoordenadas(coords: CoordenadasGPS): Result<UbicacionGeneralizada, Error> {
    // Validar coordenadas
    if (!coords.validar()) {
      return Result.fail(new CoordenadasInvalidasError());
    }
    
    // Generalizar a ciudad/región
    const ciudad = coords.generalizarACiudad();
    const region = coords.generalizarARegion();
    const pais = coords.generalizarAPais();
    
    return Result.ok(new UbicacionGeneralizada({
      id: uuidv4(),
      ciudad,
      region,
      pais,
      descripcionTextual: null,
      fechaRegistro: new Date(),
      generalizadaDesde: coords,
    }));
  }
  
  public validar(): Result<boolean, Error> {
    if (!this.props.ciudad || !this.props.region || !this.props.pais) {
      return Result.fail(new UbicacionIncompletaError());
    }
    
    return Result.ok(true);
  }
  
  public tieneCoordenadasExactas(): boolean {
    return this.props.generalizadaDesde !== null;
  }
}
```

#### **EquipoRescate**

```typescript
// domain/entities/equipo-rescate.entity.ts
export class EquipoRescate extends Entity<EquipoRescateProps> {
  public validar(): Result<boolean, Error> {
    if (!this.props.activo) {
      return Result.fail(new EquipoInactivoError(this.props.id));
    }
    
    if (this.props.miembros.length === 0) {
      return Result.fail(new EquipoSinMiembrosError(this.props.id));
    }
    
    return Result.ok(true);
  }
  
  public agregarMiembro(miembro: MiembroEquipo): Result<void, Error> {
    if (this.props.miembros.length >= 10) {
      return Result.fail(new MaxMiembrosExcedidoError(this.props.id));
    }
    
    this.props.miembros.push(miembro);
    return Result.ok(undefined);
  }
  
  public removerMiembro(actorDID: DID): Result<void, Error> {
    const index = this.props.miembros.findIndex(m => m.actorDID.equals(actorDID));
    if (index === -1) {
      return Result.fail(new MiembroNoEncontradoError(actorDID));
    }
    
    this.props.miembros.splice(index, 1);
    return Result.ok(undefined);
  }
}
```

#### **DenunciaAsociada**

```typescript
// domain/entities/denuncia-asociada.entity.ts
export class DenunciaAsociada extends Entity<DenunciaAsociadaProps> {
  public static crear(numero: string, organismo: string): Result<DenunciaAsociada, Error> {
    // Validar número de denuncia
    if (!numero || numero.length < 5) {
      return Result.fail(new NumeroDenunciaInvalidoError(numero));
    }
    
    return Result.ok(new DenunciaAsociada({
      id: uuidv4(),
      numeroDenuncia: numero,
      organismo,
      fechaDenuncia: new Date(),
      denuncianteDID: null,
      zkpProof: null,
      legalHoldActivado: false,
    }));
  }
  
  public activarLegalHold(): Result<void, Error> {
    this.props.legalHoldActivado = true;
    return Result.ok(undefined);
  }
  
  public protegerIdentidadDenunciante(): Result<void, Error> {
    // Generar ZKP proof para anonimato
    const zkpProof = generateZKP({
      statement: 'Soy denunciante válido',
      privateInput: this.props.denuncianteDID,
      publicInput: hash(this.props.denuncianteDID),
    });
    
    this.props.zkpProof = zkpProof;
    this.props.denuncianteDID = null; // No almacenar DID del denunciante
    
    return Result.ok(undefined);
  }
  
  public async validarConHOUSHI(): Promise<boolean> {
    // Validar con HOUSHI API
    const response = await houshiClient.validateDenuncia(this.props.numeroDenuncia);
    return response.isValid;
  }
}
```

### 6.3. Value Objects

#### **DIDProvisional**

```typescript
// domain/value-objects/did-provisional.vo.ts
export class DIDProvisional extends ValueObject<DIDProvisionalProps> {
  private static readonly METHOD = 'hayate';
  private static readonly PREFIX = 'nn';
  private static readonly DID_REGEX = /^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
  
  public static crear(): Result<DIDProvisional, Error> {
    const identifier = uuidv4();
    return Result.ok(new DIDProvisional({ 
      method: DIDProvisional.METHOD, 
      prefix: DIDProvisional.PREFIX,
      identifier 
    }));
  }
  
  public static parse(didString: string): Result<DIDProvisional, Error> {
    if (!DIDProvisional.DID_REGEX.test(didString)) {
      return Result.fail(new DIDProvisionalInvalidoError(didString));
    }
    
    const [, , identifier] = didString.split(':');
    return Result.ok(new DIDProvisional({ 
      method: DIDProvisional.METHOD, 
      prefix: DIDProvisional.PREFIX,
      identifier 
    }));
  }
  
  public toString(): string {
    return `did:${this.props.method}:${this.props.prefix}:${this.props.identifier}`;
  }
  
  public equals(other: DIDProvisional): boolean {
    return this.props.identifier === other.props.identifier;
  }
  
  public validar(): boolean {
    return DIDProvisional.DID_REGEX.test(this.toString());
  }
  
  public convertirADIDDefinitivo(): DID {
    return DID.crear(this.props.identifier);
  }
  
  public async resolver(): Promise<DIDDocument> {
    // Implementación de DID resolution
    throw new Error('Not implemented');
  }
}
```

#### **CodigoCasoNN**

```typescript
// domain/value-objects/codigo-caso-nn.vo.ts
export class CodigoCasoNN extends ValueObject<CodigoCasoNNProps> {
  private static readonly PREFIX = 'NN';
  private static readonly CODIGO_REGEX = /^NN-\d{4}-\d{5}$/;
  
  public static generar(anio: number, secuencia: number): Result<CodigoCasoNN, Error> {
    if (anio < 2020 || anio > 2100) {
      return Result.fail(new AnioInvalidoError(anio));
    }
    
    if (secuencia < 1 || secuencia > 99999) {
      return Result.fail(new SecuenciaInvalidaError(secuencia));
    }
    
    const codigo = `${CodigoCasoNN.PREFIX}-${anio}-${secuencia.toString().padStart(5, '0')}`;
    
    if (!CodigoCasoNN.CODIGO_REGEX.test(codigo)) {
      return Result.fail(new CodigoCasoNNInvalidoError(codigo));
    }
    
    return Result.ok(new CodigoCasoNN({
      prefijo: CodigoCasoNN.PREFIX,
      anio,
      numeroSecuencial: secuencia,
    }));
  }
  
  public validar(): boolean {
    return CodigoCasoNN.CODIGO_REGEX.test(this.toString());
  }
  
  public toString(): string {
    return `${this.props.prefijo}-${this.props.anio}-${this.props.numeroSecuencial.toString().padStart(5, '0')}`;
  }
  
  public resetAnual(): void {
    this.props.numeroSecuencial = 1;
  }
}
```

#### **CondicionEquino**

```typescript
// domain/value-objects/condicion-equino.vo.ts
export enum CondicionEquinoEnum {
  Buena = 'Buena',
  Regular = 'Regular',
  Mala = 'Mala',
  Critica = 'Critica',
}

export class CondicionEquino extends ValueObject<CondicionEquinoProps> {
  public static crear(valor: CondicionEquinoEnum): Result<CondicionEquino, Error> {
    if (!Object.values(CondicionEquinoEnum).includes(valor)) {
      return Result.fail(new CondicionEquinoInvalidaError(valor));
    }
    
    return Result.ok(new CondicionEquino({ valor }));
  }
  
  public esCritica(): boolean {
    return this.props.valor === CondicionEquinoEnum.Critica;
  }
  
  public requiereAtencionInmediata(): boolean {
    return this.props.valor === CondicionEquinoEnum.Critica || 
           this.props.valor === CondicionEquinoEnum.Mala;
  }
  
  public validar(): boolean {
    return Object.values(CondicionEquinoEnum).includes(this.props.valor);
  }
  
  public toString(): string {
    return this.props.valor;
  }
}
```

#### **EdadAproximada**

```typescript
// domain/value-objects/edad-aproximada.vo.ts
export enum EdadAproximadaEnum {
  Rango_0_2 = 'Rango_0_2',
  Rango_3_5 = 'Rango_3_5',
  Rango_6_10 = 'Rango_6_10',
  Rango_11_15 = 'Rango_11_15',
  Rango_16_20 = 'Rango_16_20',
  Rango_20_mas = 'Rango_20_mas',
  Desconocido = 'Desconocido',
}

export class EdadAproximada extends ValueObject<EdadAproximadaProps> {
  public static crear(rango: EdadAproximadaEnum): Result<EdadAproximada, Error> {
    if (!Object.values(EdadAproximadaEnum).includes(rango)) {
      return Result.fail(new EdadAproximadaInvalidaError(rango));
    }
    
    return Result.ok(new EdadAproximada({ rango }));
  }
  
  public validar(): boolean {
    return Object.values(EdadAproximadaEnum).includes(this.props.rango);
  }
  
  public toString(): string {
    return this.props.rango;
  }
}
```

#### **SenasParticulares**

```typescript
// domain/value-objects/senas-particulares.vo.ts
export class SenasParticulares extends ValueObject<SenasParticularesProps> {
  public static crear(descripcion: string): Result<SenasParticulares, Error> {
    if (!descripcion || descripcion.length < 1 || descripcion.length > 500) {
      return Result.fail(new SenasParticularesInvalidasError(descripcion));
    }
    
    return Result.ok(new SenasParticulares({ descripcion }));
  }
  
  public validar(): boolean {
    return this.props.descripcion.length >= 1 && this.props.descripcion.length <= 500;
  }
  
  public toString(): string {
    return this.props.descripcion;
  }
}
```

#### **DeadlineRegularizacion**

```typescript
// domain/value-objects/deadline-regularizacion.vo.ts
export class DeadlineRegularizacion extends ValueObject<DeadlineRegularizacionProps> {
  public static crear(fechaRegistro: Date, diasPlazo: number): Result<DeadlineRegularizacion, Error> {
    if (diasPlazo !== 90) {
      return Result.fail(new DiasPlazoInvalidoError(diasPlazo));
    }
    
    const fechaDeadline = new Date(fechaRegistro);
    fechaDeadline.setDate(fechaDeadline.getDate() + diasPlazo);
    
    const alertas = this.calcularAlertas(fechaDeadline);
    
    return Result.ok(new DeadlineRegularizacion({
      fechaRegistro,
      diasPlazo,
      fechaDeadline,
      alertasProgramadas: alertas,
    }));
  }
  
  public estaVencido(): boolean {
    return this.props.fechaDeadline < new Date();
  }
  
  public diasRestantes(): number {
    const hoy = new Date();
    const diffTime = this.props.fechaDeadline.getTime() - hoy.getTime();
    const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
    return diffDays;
  }
  
  public calcularAlertas(): AlertaRegularizacion[] {
    const alertas: AlertaRegularizacion[] = [];
    
    // Alerta 30 días antes
    const alerta30Dias = new Date(this.props.fechaDeadline);
    alerta30Dias.setDate(alerta30Dias.getDate() - 30);
    alertas.push(AlertaRegularizacion.crear(TipoAlertaEnum.A_30_DIAS, alerta30Dias));
    
    // Alerta 7 días antes
    const alerta7Dias = new Date(this.props.fechaDeadline);
    alerta7Dias.setDate(alerta7Dias.getDate() - 7);
    alertas.push(AlertaRegularizacion.crear(TipoAlertaEnum.A_7_DIAS, alerta7Dias));
    
    // Alerta en deadline
    alertas.push(AlertaRegularizacion.crear(TipoAlertaEnum.EN_DEADLINE, this.props.fechaDeadline));
    
    // Alerta 7 días después
    const alertaPostDeadline = new Date(this.props.fechaDeadline);
    alertaPostDeadline.setDate(alertaPostDeadline.getDate() + 7);
    alertas.push(AlertaRegularizacion.crear(TipoAlertaEnum.POST_DEADLINE_7_DIAS, alertaPostDeadline));
    
    return alertas;
  }
  
  public validar(): boolean {
    return this.props.fechaDeadline > this.props.fechaRegistro &&
           this.props.diasPlazo === 90 &&
           this.props.alertasProgramadas.length === 4;
  }
}
```

#### **AlertaRegularizacion**

```typescript
// domain/value-objects/alerta-regularizacion.vo.ts
export enum TipoAlertaEnum {
  A_30_DIAS = 'A_30_DIAS',
  A_7_DIAS = 'A_7_DIAS',
  EN_DEADLINE = 'EN_DEADLINE',
  POST_DEADLINE_7_DIAS = 'POST_DEADLINE_7_DIAS',
  ESCALAMIENTO_SENASA = 'ESCALAMIENTO_SENASA',
}

export class AlertaRegularizacion extends ValueObject<AlertaRegularizacionProps> {
  public static crear(tipo: TipoAlertaEnum, fechaProgramada: Date): AlertaRegularizacion {
    return new AlertaRegularizacion({
      tipo,
      fechaProgramada,
      destinatarios: [],
      enviada: false,
    });
  }
  
  public marcarEnviada(): void {
    this.props.enviada = true;
  }
  
  public validar(): boolean {
    return Object.values(TipoAlertaEnum).includes(this.props.tipo) &&
           this.props.fechaProgramada > new Date();
  }
}
```

#### **CoordenadasGPS**

```typescript
// domain/value-objects/coordenadas-gps.vo.ts
export class CoordenadasGPS extends ValueObject<CoordenadasGPSProps> {
  public validar(): boolean {
    return this.props.latitud >= -90 && this.props.latitud <= 90 &&
           this.props.longitud >= -180 && this.props.longitud <= 180;
  }
  
  public generalizar(): Result<UbicacionGeneralizada, Error> {
    // Algoritmo de generalización
    const ciudad = this.generalizarACiudad();
    const region = this.generalizarARegion();
    const pais = this.generalizarAPais();
    
    return UbicacionGeneralizada.crear(ciudad, region, pais);
  }
  
  private generalizarACiudad(): string {
    // Implementación de geocoding inverso
    return 'Ciudad Desconocida';
  }
  
  private generalizarARegion(): string {
    // Implementación de geocoding inverso
    return 'Región Desconocida';
  }
  
  private generalizarAPais(): string {
    // Implementación de geocoding inverso
    return 'País Desconocido';
  }
}
```

#### **DescripcionFisica**

```typescript
// domain/value-objects/descripcion-fisica.vo.ts
export class DescripcionFisica extends ValueObject<DescripcionFisicaProps> {
  public static crear(sexo: Sexo, edad: EdadAproximada, capa?: string, senas?: SenasParticulares): Result<DescripcionFisica, Error> {
    if (!Object.values(Sexo).includes(sexo)) {
      return Result.fail(new SexoInvalidoError(sexo));
    }
    
    if (!edad.validar()) {
      return Result.fail(new EdadAproximadaInvalidaError(edad));
    }
    
    return Result.ok(new DescripcionFisica({
      sexo,
      edadAproximada: edad,
      capa: capa || null,
      senasParticulares: senas || null,
    }));
  }
  
  public validar(): boolean {
    return Object.values(Sexo).includes(this.props.sexo) &&
           this.props.edadAproximada.validar();
  }
  
  public esCompleta(): boolean {
    return this.props.sexo !== null && 
           this.props.edadAproximada !== null && 
           this.props.capa !== null;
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

#### **OfflineSyncStatus**

```typescript
// domain/value-objects/offline-sync-status.vo.ts
export enum SyncStatusEnum {
  Pending = 'Pending',
  Syncing = 'Syncing',
  Completed = 'Completed',
  Failed = 'Failed',
}

export class OfflineSyncStatus extends ValueObject<OfflineSyncStatusProps> {
  public static crear(): OfflineSyncStatus {
    return new OfflineSyncStatus({
      status: SyncStatusEnum.Pending,
      lastSyncAt: null,
      pendingChanges: 0,
    });
  }
  
  public marcarPendiente(): void {
    this.props.status = SyncStatusEnum.Pending;
    this.props.pendingChanges += 1;
  }
  
  public marcarSincronizado(): void {
    this.props.status = SyncStatusEnum.Completed;
    this.props.lastSyncAt = new Date();
    this.props.pendingChanges = 0;
  }
  
  public marcarFallido(): void {
    this.props.status = SyncStatusEnum.Failed;
  }
  
  public estaPendiente(): boolean {
    return this.props.status === SyncStatusEnum.Pending;
  }
  
  public estaSincronizado(): boolean {
    return this.props.status === SyncStatusEnum.Completed;
  }
}
```

### 6.4. Domain Events

#### **EquinoNNCreado**

```typescript
// domain/events/equino-nn-creado.event.ts
export class EquinoNNCreado extends DomainEvent {
  constructor(props: EquinoNNCreadoProps) {
    super({
      eventId: uuidv4(),
      type: 'com.hayate.uma.equino.nn.creado',
      timestamp: props.timestamp,
      aggregateId: props.equinoNNId,
      aggregateType: 'EquinoNN',
    });
    
    this.equinoNNId = props.equinoNNId;
    this.didProvisional = props.didProvisional;
    this.codigoCaso = props.codigoCaso;
    this.descripcionFisica = props.descripcionFisica;
    this.condicion = props.condicion;
    this.ubicacion = props.ubicacion;
    this.equipoRescate = props.equipoRescate;
    this.deadlineRegularizacion = props.deadlineRegularizacion;
    this.tenantId = props.tenantId;
    this.actorDID = props.actorDID;
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: this.type,
      source: `/tenants/${this.tenantId}/equinos-nn/${this.equinoNNId}`,
      id: this.eventId,
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        equinoNNId: this.equinoNNId,
        didProvisional: this.didProvisional.toString(),
        codigoCaso: this.codigoCaso.toString(),
        descripcionFisica: this.descripcionFisica,
        condicion: this.condicion.toString(),
        ubicacion: this.ubicacion,
        equipoRescate: this.equipoRescate,
        deadlineRegularizacion: this.deadlineRegularizacion.fechaDeadline.toISOString(),
        tenantId: this.tenantId,
        actorDID: this.actorDID.toString(),
      },
    };
  }
}
```

#### **FotoReseñaAdjuntada**

```typescript
// domain/events/foto-reseña-adjuntada.event.ts
export class FotoReseñaAdjuntada extends DomainEvent {
  constructor(props: FotoReseñaAdjuntadaProps) {
    super({
      eventId: uuidv4(),
      type: 'com.hayate.uma.foto-reseña.adjuntada',
      timestamp: props.timestamp,
      aggregateId: props.equinoNNId,
      aggregateType: 'EquinoNN',
    });
    
    this.equinoNNId = props.equinoNNId;
    this.fotoId = props.fotoId;
    this.hashSHA512 = props.hashSHA512;
  }
}
```

#### **DenunciaVinculada**

```typescript
// domain/events/denuncia-vinculada.event.ts
export class DenunciaVinculada extends DomainEvent {
  constructor(props: DenunciaVinculadaProps) {
    super({
      eventId: uuidv4(),
      type: 'com.hayate.uma.denuncia.vinculada',
      timestamp: props.timestamp,
      aggregateId: props.equinoNNId,
      aggregateType: 'EquinoNN',
    });
    
    this.equinoNNId = props.equinoNNId;
    this.denunciaId = props.denunciaId;
    this.numeroDenuncia = props.numeroDenuncia;
    this.legalHoldActivado = props.legalHoldActivado;
  }
}
```

#### **AlertaRegularizacionProgramada**

```typescript
// domain/events/alerta-regularizacion-programada.event.ts
export class AlertaRegularizacionProgramada extends DomainEvent {
  constructor(props: AlertaRegularizacionProgramadaProps) {
    super({
      eventId: uuidv4(),
      type: 'com.hayate.uma.alerta.regularizacion.programada',
      timestamp: props.timestamp,
      aggregateId: props.equinoNNId,
      aggregateType: 'EquinoNN',
    });
    
    this.equinoNNId = props.equinoNNId;
    this.tipoAlerta = props.tipoAlerta;
    this.fechaProgramada = props.fechaProgramada;
    this.destinatarios = props.destinatarios;
  }
}
```

#### **SyncCompletado**

```typescript
// domain/events/sync-completado.event.ts
export class SyncCompletado extends DomainEvent {
  constructor(props: SyncCompletadoProps) {
    super({
      eventId: uuidv4(),
      type: 'com.hayate.uma.sync.completado',
      timestamp: props.timestamp,
      aggregateId: props.equinoNNId,
      aggregateType: 'EquinoNN',
    });
    
    this.equinoNNId = props.equinoNNId;
    this.syncTimestamp = props.syncTimestamp;
    this.datosSincronizados = props.datosSincronizados;
  }
}
```

### 6.5. Repository Port

```typescript
// domain/ports/equino-nn-repository.port.ts
export interface EquinoNNRepository {
  save(equinoNN: EquinoNN): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<EquinoNN, Error>>;
  findByDIDProvisional(did: DIDProvisional): Promise<Result<EquinoNN, Error>>;
  findByCodigoCaso(codigo: CodigoCasoNN): Promise<Result<EquinoNN, Error>>;
  findByTenant(tenantId: UUID, page: number, pageSize: number): Promise<Result<EquinoNN[], Error>>;
  countByTenant(tenantId: UUID): Promise<number>;
  findPendingSync(tenantId: UUID): Promise<Result<EquinoNN[], Error>>;
  existsByDIDProvisional(did: DIDProvisional): Promise<boolean>;
  existsByCodigoCaso(codigo: CodigoCasoNN): Promise<boolean>;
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
    private photoValidator: PhotoValidator,
    private exifSanitizer: EXIFSanitizer,
    private locationGeneralizer: LocationGeneralizer,
    private descValidator: DescripcionValidator,
    private equipoValidator: EquipoValidator,
    private condicionValidator: CondicionValidator,
    private didGenerator: DIDGenerator,
    private codigoGenerator: CodigoCasoGenerator,
    private deadlineCalculator: DeadlineCalculator,
    private alertScheduler: AlertScheduler,
    private persistenceManager: PersistenceManager,
    private eventPublisher: EventPublisher,
    private sealingManager: SealingManager,
    private syncManager: SyncManager,
    private denunciaLinker: DenunciaLinker,
  ) {}
  
  public async registerEquinoNN(
    command: CrearEquinoNNCommand,
    actor: ActorContext,
  ): Promise<Result<EquinoNNResponse, Error>> {
    try {
      // 1. Validar autenticación
      const authResult = await this.authValidator.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzValidator.checkPermission(
        authResult.value,
        'uma:equino:create',
        { type: 'equinoNN', tenantId: command.tenantId, scope: 'rescue' },
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Validar foto
      const photoResult = this.photoValidator.validate(command.foto);
      if (photoResult.isFailure) return Result.fail(photoResult.error);
      
      // 4. Sanitizar EXIF
      const sanitizedPhoto = await this.exifSanitizer.sanitize(command.foto);
      if (sanitizedPhoto.isFailure) return Result.fail(sanitizedPhoto.error);
      
      // 5. Generalizar ubicación
      const ubicacionResult = await this.locationGeneralizer.generalize(command.ubicacion);
      if (ubicacionResult.isFailure) return Result.fail(ubicacionResult.error);
      
      // 6. Validar descripción
      const descResult = this.descValidator.validate(command.descripcionFisica);
      if (descResult.isFailure) return Result.fail(descResult.error);
      
      // 7. Validar equipo
      const equipoResult = await this.equipoValidator.validate(command.equipoRescateId);
      if (equipoResult.isFailure) return Result.fail(equipoResult.error);
      
      // 8. Validar condición
      const condicionResult = this.condicionValidator.validate(command.condicion);
      if (condicionResult.isFailure) return Result.fail(condicionResult.error);
      
      // 9. Generar DID provisional
      const didResult = await this.didGenerator.generateDIDProvisional();
      if (didResult.isFailure) return Result.fail(didResult.error);
      
      // 10. Generar código de caso
      const codigoResult = await this.codigoGenerator.generateCodigo(new Date().getFullYear());
      if (codigoResult.isFailure) return Result.fail(codigoResult.error);
      
      // 11. Crear aggregate
      const equinoNNResult = EquinoNN.create({
        ...command,
        didProvisional: didResult.value,
        codigoCaso: codigoResult.value,
        actorDID: authResult.value.sub,
      });
      if (equinoNNResult.isFailure) return Result.fail(equinoNNResult.error);
      
      const equinoNN = equinoNNResult.value;
      
      // 12. Agregar foto
      const fotoResult = FotoReseña.crear(
        sanitizedPhoto.value.url,
        sanitizedPhoto.value.hash,
        sanitizedPhoto.value.firmaPQC,
        true,
      );
      if (fotoResult.isFailure) return Result.fail(fotoResult.error);
      
      const addFotoResult = equinoNN.agregarFotoReseña(fotoResult.value);
      if (addFotoResult.isFailure) return Result.fail(addFotoResult.error);
      
      // 13. Asignar ubicación
      const assignUbicacionResult = equinoNN.asignarUbicacion(ubicacionResult.value);
      if (assignUbicacionResult.isFailure) return Result.fail(assignUbicacionResult.error);
      
      // 14. Asignar equipo
      const assignEquipoResult = equinoNN.asignarEquipoRescate(equipoResult.value);
      if (assignEquipoResult.isFailure) return Result.fail(assignEquipoResult.error);
      
      // 15. Vincular denuncia (opcional)
      if (command.denunciaAsociada) {
        const denunciaResult = DenunciaAsociada.crear(
          command.denunciaAsociada.numero,
          command.denunciaAsociada.organismo,
        );
        if (denunciaResult.isFailure) return Result.fail(denunciaResult.error);
        
        const linkResult = await this.denunciaLinker.linkDenuncia(equinoNN, denunciaResult.value);
        if (linkResult.isFailure) return Result.fail(linkResult.error);
      }
      
      // 16. Calcular deadline
      const deadlineResult = this.deadlineCalculator.calculateDeadline(new Date(), 90);
      if (deadlineResult.isFailure) return Result.fail(deadlineResult.error);
      
      // 17. Programar alertas
      const alertasResult = this.deadlineCalculator.calculateAlertas(deadlineResult.value);
      if (alertasResult.isFailure) return Result.fail(alertasResult.error);
      
      const scheduleResult = await this.alertScheduler.scheduleAlerts(alertasResult.value);
      if (scheduleResult.isFailure) return Result.fail(scheduleResult.error);
      
      // 18. Persistir
      const persistResult = await this.persistenceManager.persistEquinoNN(equinoNN);
      if (persistResult.isFailure) return Result.fail(persistResult.error);
      
      // 19. Emitir eventos
      for (const event of equinoNN.getEvents()) {
        const pubResult = await this.eventPublisher.publishEvent(event);
        if (pubResult.isFailure) {
          console.error('Event publication failed', pubResult.error);
        }
      }
      
      // 20. Sellar eventos
      for (const event of equinoNN.getEvents()) {
        const sealResult = await this.sealingManager.sealEvent(event);
        if (sealResult.isFailure) {
          console.error('Event sealing failed', sealResult.error);
        }
      }
      
      // 21. Si condición es crítica, crear ticket de emergencia
      if (equinoNN.condicion.esCritica()) {
        await this.rescueClient.createEmergencyTicket(equinoNN.id);
        await this.notifyClient.sendCriticalAlert(equinoNN.equipoRescate.miembros);
      }
      
      // 22. Construir response
      const response: EquinoNNResponse = {
        id: equinoNN.id,
        didProvisional: equinoNN.didProvisional.toString(),
        codigoCaso: equinoNN.codigoCaso.toString(),
        nombre: equinoNN.nombre,
        descripcionFisica: equinoNN.descripcionFisica.toDTO(),
        condicion: equinoNN.condicion.toString(),
        estadoVital: equinoNN.estadoVital.toString(),
        ubicacion: equinoNN.ubicacionGeneralizada.toDTO(),
        equipoRescate: equinoNN.equipoRescate.toDTO(),
        deadlineRegularizacion: equinoNN.deadlineRegularizacion.fechaDeadline.toISOString(),
        alertasProgramadas: equinoNN.deadlineRegularizacion.alertasProgramadas.map(a => a.toDTO()),
        fotos: equinoNN.fotosReseña.map(f => f.toDTO()),
        denunciaAsociada: equinoNN.denunciaAsociada?.toDTO(),
        legalHoldActivo: equinoNN.legalHoldActivo,
      };
      
      return Result.ok(response);
      
    } catch (error) {
      return Result.fail(new UnexpectedError(error));
    }
  }
}
```

### 7.2. Validators

#### **PhotoValidator**

```typescript
// application/services/photo-validator.service.ts
export class PhotoValidator {
  private static readonly ALLOWED_FORMATS = ['image/jpeg', 'image/png'];
  private static readonly MAX_SIZE = 10 * 1024 * 1024; // 10MB
  
  public validate(photo: ImageFile): Result<void, ValidationError[]> {
    const errors: ValidationError[] = [];
    
    if (!photo) {
      errors.push(new ValidationError('foto', 'La foto de reseña gráfica es obligatoria'));
    } else {
      if (!PhotoValidator.ALLOWED_FORMATS.includes(photo.mimeType)) {
        errors.push(new ValidationError('foto', `Formato inválido. Debe ser ${PhotoValidator.ALLOWED_FORMATS.join(' o ')}`));
      }
      
      if (photo.size > PhotoValidator.MAX_SIZE) {
        errors.push(new ValidationError('foto', `Tamaño excede el máximo de ${PhotoValidator.MAX_SIZE / 1024 / 1024}MB`));
      }
    }
    
    if (errors.length > 0) {
      return Result.fail(errors);
    }
    
    return Result.ok(undefined);
  }
}
```

#### **EXIFSanitizer**

```typescript
// application/services/exif-sanitizer.service.ts
import { exifr } from 'exifr';

export class EXIFSanitizer {
  public async sanitize(photo: ImageFile): Promise<Result<SanitizedPhoto, Error>> {
    try {
      // Leer metadatos EXIF
      const exifData = await exifr.parse(photo.buffer);
      
      // Verificar si hay datos sensibles
      const hasSensitiveData = exifData?.GPSLatitude || 
                               exifData?.GPSLongitude || 
                               exifData?.Make || 
                               exifData?.Model || 
                               exifData?.DateTime;
      
      if (hasSensitiveData) {
        // Eliminar metadatos EXIF
        const sanitizedBuffer = await this.removeEXIF(photo.buffer);
        const hash = await this.calculateSHA512(sanitizedBuffer);
        
        return Result.ok({
          url: photo.url,
          buffer: sanitizedBuffer,
          hash,
          exifSanitizado: true,
        });
      }
      
      // Si no hay datos sensibles, solo calcular hash
      const hash = await this.calculateSHA512(photo.buffer);
      
      return Result.ok({
        url: photo.url,
        buffer: photo.buffer,
        hash,
        exifSanitizado: true,
      });
    } catch (error) {
      return Result.fail(new EXIFSanitizationError(error));
    }
  }
  
  private async removeEXIF(buffer: Buffer): Promise<Buffer> {
    // Implementación de eliminación de EXIF
    // Usar librería como sharp o exifr
    throw new Error('Not implemented');
  }
  
  private async calculateSHA512(buffer: Buffer): Promise<string> {
    const hash = crypto.createHash('sha512');
    hash.update(buffer);
    return hash.digest('hex');
  }
}
```

#### **LocationGeneralizer**

```typescript
// application/services/location-generalizer.service.ts
export class LocationGeneralizer {
  public async generalize(coords: CoordenadasGPS): Promise<Result<UbicacionGeneralizada, Error>> {
    // Validar coordenadas
    if (!coords.validar()) {
      return Result.fail(new CoordenadasInvalidasError());
    }
    
    // Generalizar a ciudad/región
    const ciudad = await this.geocodeToCity(coords);
    const region = await this.geocodeToRegion(coords);
    const pais = await this.geocodeToCountry(coords);
    
    return UbicacionGeneralizada.crear(ciudad, region, pais);
  }
  
  public async generalizeFromManualInput(input: ManualLocationInput): Promise<Result<UbicacionGeneralizada, Error>> {
    // Validar input manual
    if (!input.ciudad || !input.region || !input.pais) {
      return Result.fail(new UbicacionIncompletaError());
    }
    
    return UbicacionGeneralizada.crear(input.ciudad, input.region, input.pais);
  }
  
  private async geocodeToCity(coords: CoordenadasGPS): Promise<string> {
    // Implementación de geocoding inverso
    throw new Error('Not implemented');
  }
  
  private async geocodeToRegion(coords: CoordenadasGPS): Promise<string> {
    // Implementación de geocoding inverso
    throw new Error('Not implemented');
  }
  
  private async geocodeToCountry(coords: CoordenadasGPS): Promise<string> {
    // Implementación de geocoding inverso
    throw new Error('Not implemented');
  }
}
```

### 7.3. Factories

#### **EquinoNNFactory**

```typescript
// application/factories/equino-nn.factory.ts
export class EquinoNNFactory {
  public static crearEquinoNN(command: CrearEquinoNNCommand): Result<EquinoNN, Error> {
    // Validar que tenga foto
    if (!command.foto) {
      return Result.fail(new FotoObligatoriaError());
    }
    
    // Validar que tenga descripción física
    if (!command.descripcionFisica) {
      return Result.fail(new DescripcionFisicaObligatoriaError());
    }
    
    // Validar que tenga equipo de rescate
    if (!command.equipoRescateId) {
      return Result.fail(new EquipoRescateObligatorioError());
    }
    
    return EquinoNN.create(command);
  }
  
  public static crearEquinoNNOffline(command: CrearEquinoNNCommand): Result<EquinoNN, Error> {
    // Crear con estado offline
    const equinoNN = this.crearEquinoNN(command);
    if (equinoNN.isFailure) return equinoNN;
    
    equinoNN.value.marcarSyncPendiente();
    
    return equinoNN;
  }
}
```

### 7.4. Specifications

#### **UnicidadDIDProvisionalSpecification**

```typescript
// application/specifications/unicidad-did-provisional.specification.ts
export class UnicidadDIDProvisionalSpecification {
  constructor(private repository: EquinoNNRepository) {}
  
  public async isSatisfiedBy(did: DIDProvisional): Promise<boolean> {
    return !(await this.repository.existsByDIDProvisional(did));
  }
}
```

#### **UnicidadCodigoCasoSpecification**

```typescript
// application/specifications/unicidad-codigo-caso.specification.ts
export class UnicidadCodigoCasoSpecification {
  constructor(private repository: EquinoNNRepository) {}
  
  public async isSatisfiedBy(codigo: CodigoCasoNN): Promise<boolean> {
    return !(await this.repository.existsByCodigoCaso(codigo));
  }
}
```

#### **FotoObligatoriaSpecification**

```typescript
// application/specifications/foto-obligatoria.specification.ts
export class FotoObligatoriaSpecification {
  public isSatisfiedBy(equinoNN: EquinoNN): boolean {
    return equinoNN.fotosReseña.length >= 1;
  }
}
```

#### **DeadlineValidoSpecification**

```typescript
// application/specifications/deadline-valido.specification.ts
export class DeadlineValidoSpecification {
  public isSatisfiedBy(deadline: DeadlineRegularizacion): boolean {
    return deadline.fechaDeadline > deadline.fechaRegistro &&
           deadline.diasPlazo === 90 &&
           deadline.alertasProgramadas.length === 4;
  }
}
```

#### **UbicacionGeneralizadaSpecification**

```typescript
// application/specifications/ubicacion-generalizada.specification.ts
export class UbicacionGeneralizadaSpecification {
  public isSatisfiedBy(ubicacion: UbicacionGeneralizada): boolean {
    return !ubicacion.tieneCoordenadasExactas() &&
           ubicacion.ciudad !== null &&
           ubicacion.region !== null &&
           ubicacion.pais !== null;
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. PostgreSQLEquinoNNRepository

```typescript
// infrastructure/repositories/postgresql-equino-nn.repository.ts
export class PostgreSQLEquinoNNRepository implements EquinoNNRepository {
  constructor(private connection: Pool) {}
  
  public async save(equinoNN: EquinoNN): Promise<Result<void, Error>> {
    const client = await this.connection.connect();
    
    try {
      await client.query('BEGIN');
      
      // Insertar EquinoNN
      await client.query(
        `INSERT INTO uma.equinos_nn (id, did_provisional, codigo_caso, nombre, descripcion_fisica, condicion, estado_vital, tenant_id, equipo_rescate_id, deadline_regularizacion, legal_hold_activo, version, created_at, updated_at)
         VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14)
         ON CONFLICT (did_provisional) DO NOTHING`,
        [
          equinoNN.id,
          equinoNN.didProvisional.toString(),
          equinoNN.codigoCaso.toString(),
          equinoNN.nombre,
          JSON.stringify(equinoNN.descripcionFisica),
          equinoNN.condicion.toString(),
          equinoNN.estadoVital.toString(),
          equinoNN.tenantId.toString(),
          equinoNN.equipoRescate.id,
          JSON.stringify(equinoNN.deadlineRegularizacion),
          equinoNN.legalHoldActivo,
          equinoNN.version,
          equinoNN.createdAt,
          equinoNN.updatedAt,
        ],
      );
      
      // Insertar fotos
      for (const foto of equinoNN.fotosReseña) {
        await client.query(
          `INSERT INTO uma.fotos_reseña (id, equino_nn_id, url, hash_sha512, firma_pqc, fecha_captura, dispositivo, exif_sanitizado, es_principal)
           VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)`,
          [
            foto.id,
            equinoNN.id,
            foto.url.toString(),
            foto.hashSHA512,
            JSON.stringify(foto.firmaPQC),
            foto.fechaCaptura,
            foto.dispositivo,
            foto.exifSanitizado,
            foto.esPrincipal,
          ],
        );
      }
      
      // Insertar ubicación
      if (equinoNN.ubicacionGeneralizada) {
        await client.query(
          `INSERT INTO uma.ubicaciones_nn (id, equino_nn_id, ciudad, region, pais, descripcion_textual, fecha_registro)
           VALUES ($1, $2, $3, $4, $5, $6, $7)`,
          [
            equinoNN.ubicacionGeneralizada.id,
            equinoNN.id,
            equinoNN.ubicacionGeneralizada.ciudad,
            equinoNN.ubicacionGeneralizada.region,
            equinoNN.ubicacionGeneralizada.pais,
            equinoNN.ubicacionGeneralizada.descripcionTextual,
            equinoNN.ubicacionGeneralizada.fechaRegistro,
          ],
        );
      }
      
      // Insertar equipo
      await client.query(
        `INSERT INTO uma.equipos_rescate (id, nombre, tenant_id, activo, vehiculo)
         VALUES ($1, $2, $3, $4, $5)
         ON CONFLICT (id) DO NOTHING`,
        [
          equinoNN.equipoRescate.id,
          equinoNN.equipoRescate.nombre,
          equinoNN.equipoRescate.tenantId,
          equinoNN.equipoRescate.activo,
          equinoNN.equipoRescate.vehiculo,
        ],
      );
      
      // Insertar denuncia (si existe)
      if (equinoNN.denunciaAsociada) {
        await client.query(
          `INSERT INTO uma.denuncias_asociadas (id, equino_nn_id, numero_denuncia, organismo, fecha_denuncia, denunciante_did, zkp_proof, legal_hold_activado)
           VALUES ($1, $2, $3, $4, $5, $6, $7, $8)`,
          [
            equinoNN.denunciaAsociada.id,
            equinoNN.id,
            equinoNN.denunciaAsociada.numeroDenuncia,
            equinoNN.denunciaAsociada.organismo,
            equinoNN.denunciaAsociada.fechaDenuncia,
            equinoNN.denunciaAsociada.denuncianteDID?.toString(),
            equinoNN.denunciaAsociada.zkpProof,
            equinoNN.denunciaAsociada.legalHoldActivado,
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
  
  public async findByDIDProvisional(did: DIDProvisional): Promise<Result<EquinoNN, Error>> {
    try {
      const result = await this.connection.query(
        `SELECT * FROM uma.equinos_nn WHERE did_provisional = $1 AND deleted_at IS NULL`,
        [did.toString()],
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new EquinoNNNoEncontradoError(did.toString()));
      }
      
      const equinoNN = this.mapToEquinoNN(result.rows[0]);
      return Result.ok(equinoNN);
    } catch (error) {
      return Result.fail(new DatabaseError(error));
    }
  }
  
  public async existsByDIDProvisional(did: DIDProvisional): Promise<boolean> {
    const result = await this.connection.query(
      `SELECT 1 FROM uma.equinos_nn WHERE did_provisional = $1 AND deleted_at IS NULL`,
      [did.toString()],
    );
    
    return result.rows.length > 0;
  }
  
  public async existsByCodigoCaso(codigo: CodigoCasoNN): Promise<boolean> {
    const result = await this.connection.query(
      `SELECT 1 FROM uma.equinos_nn WHERE codigo_caso = $1 AND deleted_at IS NULL`,
      [codigo.toString()],
    );
    
    return result.rows.length > 0;
  }
  
  public async findPendingSync(tenantId: UUID): Promise<Result<EquinoNN[], Error>> {
    try {
      const result = await this.connection.query(
        `SELECT * FROM uma.equinos_nn WHERE tenant_id = $1 AND offline_sync_status = 'Pending' AND deleted_at IS NULL`,
        [tenantId.toString()],
      );
      
      const equinosNN = result.rows.map(row => this.mapToEquinoNN(row));
      return Result.ok(equinosNN);
    } catch (error) {
      return Result.fail(new DatabaseError(error));
    }
  }
  
  private mapToEquinoNN(row: any): EquinoNN {
    // Mapeo de row a EquinoNN
    // Implementación detallada omitida por brevedad
    throw new Error('Not implemented');
  }
}
```

### 8.2. KIDŌEngine

```typescript
// infrastructure/engines/kido.engine.ts
import { SQLCipher } from './sql-cipher';
import { CRDTs } from './crdts';

export class KIDŌEngine {
  private sqlCipher: SQLCipher;
  private crdts: CRDTs;
  private syncQueue: SyncQueue;
  
  constructor() {
    this.sqlCipher = new SQLCipher();
    this.crdts = new CRDTs();
    this.syncQueue = new SyncQueue();
  }
  
  public async saveLocal(data: EquinoNNData): Promise<Result<void, Error>> {
    try {
      // Encriptar datos con SQLCipher
      const encryptedData = await this.sqlCipher.encrypt(data);
      
      // Guardar en storage local
      await this.sqlCipher.save(encryptedData);
      
      // Encolar para sync
      await this.syncQueue.enqueue(data);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new KIDŌStorageError(error));
    }
  }
  
  public async syncWithServer(): Promise<Result<void, Error>> {
    try {
      // Obtener datos pendientes de sync
      const pendingData = await this.syncQueue.getPending();
      
      for (const data of pendingData) {
        // Resolver conflictos con CRDTs
        const remoteData = await this.fetchRemoteData(data.id);
        const resolvedData = this.crdts.merge(data, remoteData);
        
        // Enviar al servidor
        await this.sendToServer(resolvedData);
        
        // Marcar como sincronizado
        await this.syncQueue.markAsSynced(data.id);
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new KIDŌSyncError(error));
    }
  }
  
  public async resolveConflicts(local: EquinoNNData, remote: EquinoNNData): Result<EquinoNNData, Error> {
    // Implementación de resolución de conflictos con CRDTs
    const resolved = this.crdts.merge(local, remote);
    return Result.ok(resolved);
  }
  
  private async fetchRemoteData(id: UUID): Promise<EquinoNNData> {
    // Fetch from server
    throw new Error('Not implemented');
  }
  
  private async sendToServer(data: EquinoNNData): Promise<void> {
    // Send to server
    throw new Error('Not implemented');
  }
}
```

### 8.3. SQLCipher

```typescript
// infrastructure/encryption/sql-cipher.ts
import { createCipheriv, createDecipheriv } from 'crypto';

export class SQLCipher {
  private algorithm = 'aes-256-gcm';
  private key: Buffer;
  
  constructor(key: Buffer) {
    this.key = key;
  }
  
  public async encrypt(data: EquinoNNData): Promise<EncryptedData> {
    const iv = crypto.randomBytes(16);
    const cipher = createCipheriv(this.algorithm, this.key, iv);
    
    const encrypted = Buffer.concat([
      cipher.update(JSON.stringify(data), 'utf8'),
      cipher.final(),
    ]);
    
    const authTag = cipher.getAuthTag();
    
    return {
      iv: iv.toString('hex'),
      encrypted: encrypted.toString('hex'),
      authTag: authTag.toString('hex'),
    };
  }
  
  public async decrypt(encryptedData: EncryptedData): Promise<EquinoNNData> {
    const iv = Buffer.from(encryptedData.iv, 'hex');
    const encrypted = Buffer.from(encryptedData.encrypted, 'hex');
    const authTag = Buffer.from(encryptedData.authTag, 'hex');
    
    const decipher = createDecipheriv(this.algorithm, this.key, iv);
    decipher.setAuthTag(authTag);
    
    const decrypted = Buffer.concat([
      decipher.update(encrypted),
      decipher.final(),
    ]);
    
    return JSON.parse(decrypted.toString('utf8'));
  }
  
  public async save(data: EncryptedData): Promise<void> {
    // Save to local storage
    throw new Error('Not implemented');
  }
}
```

### 8.4. CRDTs

```typescript
// infrastructure/sync/crdts.ts
import { YDoc } from 'yjs';

export class CRDTs {
  public merge(local: EquinoNNData, remote: EquinoNNData): EquinoNNData {
    // Implementación de merge con CRDTs
    // Usar Yjs/Automerge para resolución de conflictos
    
    const merged: EquinoNNData = {
      ...local,
      ...remote,
      // Conflict resolution strategies
      fotosReseña: this.mergeFotos(local.fotosReseña, remote.fotosReseña),
      ubicacion: this.mergeUbicacion(local.ubicacion, remote.ubicacion),
      equipoRescate: this.mergeEquipo(local.equipoRescate, remote.equipoRescate),
    };
    
    return merged;
  }
  
  private mergeFotos(local: FotoReseña[], remote: FotoReseña[]): FotoReseña[] {
    // Local wins si no existe en remote
    const merged = [...remote];
    
    for (const localFoto of local) {
      const existsInRemote = remote.some(f => f.id === localFoto.id);
      if (!existsInRemote) {
        merged.push(localFoto);
      }
    }
    
    return merged;
  }
  
  private mergeUbicacion(local: UbicacionGeneralizada, remote: UbicacionGeneralizada): UbicacionGeneralizada {
    // Server wins
    return remote;
  }
  
  private mergeEquipo(local: EquipoRescate, remote: EquipoRescate): EquipoRescate {
    // Server wins
    return remote;
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. EquinoNNController (REST)

```typescript
// interface/controllers/equino-nn.controller.ts
@Controller('/v1/equinos/nn')
export class EquinoNNController {
  constructor(private coordinator: RegistrationCoordinatorService) {}
  
  @Post()
  @HttpCode(201)
  @ApiOperation({ summary: 'Registrar equino no identificado (NN)' })
  public async post(
    @Body() body: CrearEquinoNNDTO,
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
    const command: CrearEquinoNNCommand = {
      descripcionFisica: {
        sexo: body.descripcion_fisica.sexo,
        edadAproximada: body.descripcion_fisica.edad_aproximada,
        capa: body.descripcion_fisica.capa,
        senasParticulares: body.descripcion_fisica.senas_particulares,
      },
      condicion: body.condicion,
      ubicacion: {
        ciudad: body.ubicacion.ciudad,
        region: body.ubicacion.region,
        pais: body.ubicacion.pais,
        descripcionTextual: body.ubicacion.descripcion_textual,
      },
      equipoRescateId: body.equipo_rescate_id,
      foto: body.foto,
      fotosAdicionales: body.fotos_adicionales,
      denunciaAsociada: body.denuncia_asociada ? {
        numero: body.denuncia_asociada.numero,
        organismo: body.denuncia_asociada.organismo,
      } : undefined,
      tenantId: body.tenant_id,
      actorDID: actor.token,
    };
    
    // 3. Ejecutar caso de uso
    const result = await this.coordinator.registerEquinoNN(command, actor);
    
    // 4. Mapear resultado a response
    if (result.isFailure) {
      return this.mapErrorToResponse(result.error);
    }
    
    const response: EquinoNNResponseDTO = {
      id: result.value.id,
      did_provisional: result.value.didProvisional,
      codigo_caso: result.value.codigoCaso,
      nombre: result.value.nombre,
      descripcion_fisica: result.value.descripcionFisica,
      condicion: result.value.condicion,
      estado_vital: result.value.estadoVital,
      ubicacion: result.value.ubicacion,
      equipo_rescate: result.value.equipoRescate,
      deadline_regularizacion: result.value.deadlineRegularizacion,
      alertas_programadas: result.value.alertasProgramadas,
      fotos: result.value.fotos,
      denuncia_asociada: result.value.denunciaAsociada,
      legal_hold_activo: result.value.legalHoldActivo,
    };
    
    return {
      status: 201,
      headers: {
        'Location': `/v1/equinos/nn/${response.id}`,
        'X-Request-Id': req.id,
        'X-Hayate-Signature': result.value.signature?.clasica,
        'X-Hayate-PQC-Signature': result.value.signature?.pqc,
      },
      body: response,
    };
  }
  
  private mapErrorToResponse(error: Error): Response {
    if (error instanceof FotoObligatoriaError) {
      return { status: 400, body: { error: { code: 'FOTO_OBLIGATORIA', message: error.message } } };
    }
    if (error instanceof EXIFSanitizationError) {
      return { status: 400, body: { error: { code: 'EXIF_SANITIZATION_FAILED', message: error.message } } };
    }
    if (error instanceof UbicacionConCoordenadasExactasError) {
      return { status: 400, body: { error: { code: 'UBICACION_EXACTA_NO_PERMITIDA', message: error.message } } };
    }
    if (error instanceof ValidationError) {
      return { status: 400, body: { error: { code: 'VALIDATION_ERROR', message: error.message } } };
    }
    if (error instanceof DuplicateEquinoNNError) {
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

| Patrón | Tipo | Aplicación en UC02 | Beneficio |
|--------|------|-------------------|-----------|
| **Aggregate Root** | DDD | EquinoNN | Consistencia transaccional |
| **Entity** | DDD | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada | Identidad única |
| **Value Object** | DDD | DIDProvisional, CodigoCasoNN, CondicionEquino, etc. | Inmutabilidad, equality by value |
| **Domain Event** | DDD | EquinoNNCreado, FotoReseñaAdjuntada, etc. | Desacoplamiento, audit trail |
| **Repository** | DDD | EquinoNNRepository | Abstracción de persistencia |
| **Factory** | GoF | EquinoNNFactory, FotoReseñaFactory | Creación compleja |
| **Specification** | DDD | UnicidadDIDProvisional, FotoObligatoria | Validación reutilizable |
| **Result/Either** | Functional | Result<T, E> | Sin excepciones para control flow |
| **Observer** | GoF | Domain Events | Pub/sub de eventos |
| **Strategy** | GoF | Validation strategies, Sync strategies | Intercambiabilidad |
| **Builder** | GoF | EquinoNNBuilder | Construcción compleja |
| **Adapter** | GoF | Infrastructure adapters | Integración con externos |
| **Port** | Hexagonal | EquinoNNRepository | Inversión de dependencias |
| **Controller** | MVC | EquinoNNController | Interface layer |
| **Service** | Layered | RegistrationCoordinatorService | Orquestación |
| **Chain of Responsibility** | GoF | Validation chain | Validación secuencial |
| **Template Method** | GoF | Abstract sync process | Reutilización de código |
| **CRDT** | Distributed | Conflict resolution | Offline-first sync |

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
| **CRDT** | Offline-first sync | Last-write-wins (rechazado: pérdida de datos) |
| **Chain of Responsibility** | Validación secuencial | Single validator (rechazado: SRP) |

---

## 11. Relaciones entre Clases

### 11.1. Tipos de Relaciones

| Relación | Notación UML | Ejemplo en UC02 | Cardinalidad |
|----------|--------------|-----------------|--------------|
| **Composición** | ◇— | EquinoNN → FotoReseña | 1..* (parte de todo, ciclo de vida ligado) |
| **Agregación** | ◇— | EquinoNN → UbicacionGeneralizada | 1..1 (puede existir independiente) |
| **Asociación** | — | EquinoNN → EquipoRescate | 1..1 (referencia) |
| **Dependencia** | ⇢ | RegistrationCoordinator → EquinoNN | Usa temporalmente |
| **Implementación** | ..\|> | PostgreSQLEquinoNNRepository ..\|> EquinoNNRepository | Contrato |
| **Herencia** | —△ | EquinoNN —△ Equino | Especialización |

### 11.2. Diagrama de Relaciones

```plantuml
@startuml UC02_Class_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre Clases — UC02 (疾風)

class EquinoNN <<Aggregate Root>>
class FotoReseña <<Entity>>
class UbicacionGeneralizada <<Entity>>
class EquipoRescate <<Entity>>
class DenunciaAsociada <<Entity>>

class DIDProvisional <<VO>>
class CodigoCasoNN <<VO>>
class CondicionEquino <<VO>>
class EdadAproximada <<VO>>
class SenasParticulares <<VO>>
class DeadlineRegularizacion <<VO>>
class AlertaRegularizacion <<VO>>
class CoordenadasGPS <<VO>>
class DescripcionFisica <<VO>>
class FirmaHibrida <<VO>>
class OfflineSyncStatus <<VO>>
class MiembroEquipo <<VO>>

EquinoNN "1" *-- "1..*" FotoReseña : composición
EquinoNN "1" *-- "1" UbicacionGeneralizada : composición
EquinoNN "1" *-- "1" EquipoRescate : composición
EquinoNN "1" *-- "0..1" DenunciaAsociada : agregación
EquinoNN "1" -- "1" DIDProvisional : asociación
EquinoNN "1" -- "1" CodigoCasoNN : asociación
EquinoNN "1" -- "1" DescripcionFisica : composición
EquinoNN "1" -- "1" CondicionEquino : asociación
EquinoNN "1" -- "1" DeadlineRegularizacion : composición
EquinoNN "1" -- "1" OfflineSyncStatus : composición

DescripcionFisica "1" -- "1" EdadAproximada : composición
DescripcionFisica "1" -- "0..1" SenasParticulares : composición

UbicacionGeneralizada "0..1" -- "0..1" CoordenadasGPS : generalizada desde
FotoReseña "1" -- "1" FirmaHibrida : composición
DeadlineRegularizacion "1" *-- "4" AlertaRegularizacion : composición
EquipoRescate "1" *-- "1..*" MiembroEquipo : composición

note right of EquinoNN
  **Aggregate Root:**
  - Estado vital: NN
  - DID provisional
  - Código caso NN
  - Deadline 90 días
  - Foto obligatoria
end note

note right of DIDProvisional
  **DID Provisional:**
  - Formato: did:hayate:nn:{uuid}
  - Se convierte en DID definitivo
  - al regularizar (UMA-03)
end note

note right of UbicacionGeneralizada
  **Privacy by Design:**
  - Nunca coordenadas exactas
  - Solo ciudad/región/país
end note

note right of FotoReseña
  **Foto Obligatoria:**
  - EXIF sanitizado
  - Hash SHA-512
  - Firma PQC + LTV
end note

@enduml
```

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Implementación de Invariantes

```typescript
// domain/invariants/equino-nn.invariants.ts
export class EquinoNNInvariants {
  public static asegurarUnicidadDIDProvisional(did: DIDProvisional, repository: EquinoNNRepository): void {
    // Esta invariante se valida a nivel de BD (UNIQUE constraint)
    // y a nivel de aplicación antes de persistir
  }
  
  public static asegurarUnicidadCodigoCaso(codigo: CodigoCasoNN, repository: EquinoNNRepository): void {
    // Esta invariante se valida a nivel de BD (UNIQUE constraint)
    // y a nivel de aplicación antes de persistir
  }
  
  public static asegurarFotoObligatoria(equinoNN: EquinoNN): void {
    if (equinoNN.fotosReseña.length === 0) {
      throw new InvarianteVioladoError('Equino NN debe tener al menos 1 foto de reseña');
    }
  }
  
  public static asegurarUbicacionGeneralizada(equinoNN: EquinoNN): void {
    if (equinoNN.ubicacionGeneralizada && equinoNN.ubicacionGeneralizada.tieneCoordenadasExactas()) {
      throw new InvarianteVioladoError('Ubicación no debe tener coordenadas exactas');
    }
  }
  
  public static asegurarEstadoNN(equinoNN: EquinoNN): void {
    if (equinoNN.estadoVital !== EstadoVital.NN) {
      throw new InvarianteVioladoError(`Estado vital debe ser NN, recibido: ${equinoNN.estadoVital}`);
    }
  }
  
  public static asegurarDeadlineCalculado(equinoNN: EquinoNN): void {
    const diasDiferencia = equinoNN.deadlineRegularizacion.fechaDeadline.diff(equinoNN.createdAt, 'days');
    if (diasDiferencia !== 90) {
      throw new InvarianteVioladoError(`Deadline debe ser 90 días, recibido: ${diasDiferencia}`);
    }
  }
  
  public static asegurarEquipoRescateObligatorio(equinoNN: EquinoNN): void {
    if (!equinoNN.equipoRescate) {
      throw new InvarianteVioladoError('Equino NN debe tener equipo de rescate asignado');
    }
  }
  
  public static asegurarCondicionValida(equinoNN: EquinoNN): void {
    if (!equinoNN.condicion.validar()) {
      throw new InvarianteVioladoError(`Condición inválida: ${equinoNN.condicion.valor}`);
    }
  }
  
  public static asegurarDescripcionFisicaCompleta(equinoNN: EquinoNN): void {
    if (!equinoNN.descripcionFisica.esCompleta()) {
      throw new InvarianteVioladoError('Descripción física debe estar completa (sexo, edad, capa)');
    }
  }
  
  public static asegurarLegalHoldSoloConDenuncia(equinoNN: EquinoNN): void {
    if (equinoNN.legalHoldActivo && !equinoNN.denunciaAsociada) {
      throw new InvarianteVioladoError('Legal Hold solo puede activarse si hay denuncia vinculada');
    }
  }
  
  public static asegurarEXIFSanitizado(equinoNN: EquinoNN): void {
    const fotosSinSanitizar = equinoNN.fotosReseña.filter(f => !f.exifSanitizado);
    if (fotosSinSanitizar.length > 0) {
      throw new InvarianteVioladoError('Todas las fotos deben tener EXIF sanitizado');
    }
  }
  
  public static asegurarFirmaPQCEnFotos(equinoNN: EquinoNN): void {
    const fotosSinFirma = equinoNN.fotosReseña.filter(f => !f.firmaPQC.validar());
    if (fotosSinFirma.length > 0) {
      throw new InvarianteVioladoError('Todas las fotos deben tener firma PQC válida');
    }
  }
  
  public static asegurarAlertasProgramadas(equinoNN: EquinoNN): void {
    const alertasEsperadas = 4; // 30d, 7d, 0d, +7d
    if (equinoNN.deadlineRegularizacion.alertasProgramadas.length !== alertasEsperadas) {
      throw new InvarianteVioladoError(`Deben programarse ${alertasEsperadas} alertas`);
    }
  }
}
```

### 12.2. Reglas de Negocio Implementadas

```typescript
// domain/rules/business-rules.ts
export class BusinessRules {
  // BR-UC02-001: Foto de reseña obligatoria
  public static validarFotoObligatoria(equinoNN: EquinoNN): Result<void, Error> {
    if (equinoNN.fotosReseña.length === 0) {
      return Result.fail(new FotoObligatoriaError());
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-002: Ubicación nunca con coordenadas exactas
  public static validarUbicacionGeneralizada(ubicacion: UbicacionGeneralizada): Result<void, Error> {
    if (ubicacion.tieneCoordenadasExactas()) {
      return Result.fail(new UbicacionConCoordenadasExactasError());
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-003: Deadline de regularización de 90 días
  public static calcularDeadline(fechaRegistro: Date): Result<DeadlineRegularizacion, Error> {
    return DeadlineRegularizacion.crear(fechaRegistro, 90);
  }
  
  // BR-UC02-004: Alertas escalonadas programadas
  public static calcularAlertas(deadline: DeadlineRegularizacion): Result<AlertaRegularizacion[], Error> {
    return deadline.calcularAlertas();
  }
  
  // BR-UC02-005: Equipo de rescate obligatorio
  public static validarEquipoRescate(equipo: EquipoRescate): Result<void, Error> {
    if (!equipo || !equipo.activo) {
      return Result.fail(new EquipoRescateObligatorioError());
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-006: Condición del equino obligatoria
  public static validarCondicion(condicion: CondicionEquino): Result<void, Error> {
    if (!condicion.validar()) {
      return Result.fail(new CondicionInvalidaError());
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-007: Código de caso único por año
  public static async generarCodigoCaso(anio: number, repository: EquinoNNRepository): Promise<Result<CodigoCasoNN, Error>> {
    const secuencia = await repository.getNextSequence(anio);
    return CodigoCasoNN.generar(anio, secuencia);
  }
  
  // BR-UC02-008: DID provisional con prefijo "nn"
  public static generarDIDProvisional(): Result<DIDProvisional, Error> {
    return DIDProvisional.crear();
  }
  
  // BR-UC02-009: Legal Hold automático si hay denuncia
  public static activarLegalHoldSiHayDenuncia(equinoNN: EquinoNN): Result<void, Error> {
    if (equinoNN.denunciaAsociada) {
      return equinoNN.activarLegalHold();
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-010: EXIF sanitizado en todas las fotos
  public static sanitizarEXIFEnFotos(equinoNN: EquinoNN): Result<void, Error> {
    equinoNN.fotosReseña.forEach(foto => foto.sanitizarEXIF());
    return Result.ok(undefined);
  }
  
  // BR-UC02-011: Firma PQC en todas las fotos
  public static async firmarFotosConPQC(equinoNN: EquinoNN): Promise<Result<void, Error>> {
    await Promise.all(
      equinoNN.fotosReseña.map(foto => foto.firmarConPQC())
    );
    return Result.ok(undefined);
  }
  
  // BR-UC02-012: Estado vital inicial siempre NN
  public static asegurarEstadoNN(equinoNN: EquinoNN): Result<void, Error> {
    if (equinoNN.estadoVital !== EstadoVital.NN) {
      return Result.fail(new EstadoVitalInvalidoError(equinoNN.estadoVital));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-013: Descripción física mínima obligatoria
  public static validarDescripcionFisicaMinima(desc: DescripcionFisica): Result<void, Error> {
    if (!desc.sexo || !desc.edadAproximada) {
      return Result.fail(new DescripcionFisicaIncompletaError());
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-014: Escalamiento a SENASA si no regulariza
  public static async escalarASENASA(equinoNN: EquinoNN): Promise<Result<void, Error>> {
    if (equinoNN.deadlineRegularizacion.estaVencido()) {
      await senasaAPI.notificarEquinoNNNoRegularizado(equinoNN.codigoCaso);
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-015: Identidad de denunciante protegida con ZKP
  public static protegerIdentidadDenunciante(denuncia: DenunciaAsociada): Result<void, Error> {
    return denuncia.protegerIdentidadDenunciante();
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Registro Completo Online

```typescript
// examples/registro-completo-online.ts
import { RegistrationCoordinatorService } from '../application/services/registration-coordinator.service';
import { CrearEquinoNNCommand } from '../application/dtos/crear-equino-nn.command';
import { ActorContext } from '../application/dtos/actor-context';

async function ejemploRegistroCompletoOnline() {
  // 1. Inicializar dependencias
  const coordinator = new RegistrationCoordinatorService(
    new AuthenticationValidator(new SHUGOClient(httpClient, baseUrl, apiKey)),
    new AuthorizationValidator(new SHUGOClient(httpClient, baseUrl, apiKey)),
    new PhotoValidator(),
    new EXIFSanitizer(),
    new LocationGeneralizer(),
    new DescripcionValidator(),
    new EquipoValidator(new HITOClient(httpClient, baseUrl, apiKey)),
    new CondicionValidator(),
    new DIDGenerator(new KIZUSHIClient(grpcChannel)),
    new CodigoCasoGenerator(repository),
    new DeadlineCalculator(),
    new AlertScheduler(new NOTIFYClient(httpClient, baseUrl, apiKey)),
    new PersistenceManager(repository),
    new EventPublisher(kafkaProducer),
    new SealingManager(new KIZUSHIClient(grpcChannel)),
    new SyncManager(new KIDŌEngine(), new CRDTs()),
    new DenunciaLinker(new HOUSHIClient(httpClient, baseUrl, apiKey)),
  );
  
  // 2. Preparar command
  const command: CrearEquinoNNCommand = {
    descripcionFisica: {
      sexo: Sexo.Desconocido,
      edadAproximada: EdadAproximadaEnum.Rango_3_5,
      capa: 'Tordillo',
      senasParticulares: 'Cicatriz en pata delantera izquierda',
    },
    condicion: CondicionEquinoEnum.Regular,
    ubicacion: {
      ciudad: 'Buenos Aires',
      region: 'Buenos Aires',
      pais: 'Argentina',
      descripcionTextual: 'Zona rural, cerca de ruta 5',
    },
    equipoRescateId: 'team-123-uuid',
    foto: {
      url: 's3://hayate-worm/fotos/foto-123.jpg',
      buffer: Buffer.from('...'),
      mimeType: 'image/jpeg',
      size: 2048576,
    },
    tenantId: 'tenant-123-uuid',
    actorDID: 'did:hayate:rescatista-456',
  };
  
  // 3. Preparar contexto del actor
  const actor: ActorContext = {
    token: 'jwt-token-here',
    tenantId: 'tenant-123-uuid',
    ip: '192.168.1.1',
    userAgent: 'Mozilla/5.0',
  };
  
  // 4. Ejecutar caso de uso
  const result = await coordinator.registerEquinoNN(command, actor);
  
  // 5. Manejar resultado
  if (result.isFailure) {
    console.error('Error:', result.error.message);
    return;
  }
  
  console.log('Equino NN registrado:', result.value);
  console.log('DID provisional:', result.value.didProvisional);
  console.log('Código caso:', result.value.codigoCaso);
  console.log('Deadline:', result.value.deadlineRegularizacion);
}
```

### 13.2. Ejemplo 2: Registro Offline (KIDŌ)

```typescript
// examples/registro-offline.ts
import { EquinoNNFactory } from '../application/factories/equino-nn.factory';
import { KIDŌEngine } from '../infrastructure/engines/kido.engine';

async function ejemploRegistroOffline() {
  // 1. Verificar conectividad
  const connectivity = await KIDŌEngine.checkConnectivity();
  
  if (!connectivity.isOnline) {
    console.log('Modo offline activado');
    
    // 2. Preparar command
    const command: CrearEquinoNNCommand = {
      descripcionFisica: {
        sexo: Sexo.Hembra,
        edadAproximada: EdadAproximadaEnum.Rango_6_10,
        capa: 'Alazán',
      },
      condicion: CondicionEquinoEnum.Mala,
      ubicacion: {
        ciudad: 'Córdoba',
        region: 'Córdoba',
        pais: 'Argentina',
      },
      equipoRescateId: 'team-456-uuid',
      foto: {
        url: 'local://fotos/foto-456.jpg',
        buffer: Buffer.from('...'),
        mimeType: 'image/jpeg',
        size: 1024576,
      },
      tenantId: 'tenant-123-uuid',
      actorDID: 'did:hayate:rescatista-789',
    };
    
    // 3. Crear EquinoNN offline
    const equinoNNResult = EquinoNNFactory.crearEquinoNNOffline(command);
    
    if (equinoNNResult.isFailure) {
      console.error('Error:', equinoNNResult.error.message);
      return;
    }
    
    const equinoNN = equinoNNResult.value;
    
    // 4. Guardar localmente con SQLCipher
    await KIDŌEngine.saveLocal(equinoNN);
    
    // 5. Confirmación local
    console.log('Equino NN registrado offline');
    console.log('DID provisional:', equinoNN.didProvisional.toString());
    console.log('Código caso:', equinoNN.codigoCaso.toString());
    
    // 6. Cuando haya conectividad, sincronizar
    KIDŌEngine.onConnectivityRestored(async () => {
      await KIDŌEngine.syncWithServer();
      console.log('Sync completado');
    });
  } else {
    // Modo online - flujo normal
    console.log('Modo online - usar registro normal');
  }
}
```

### 13.3. Ejemplo 3: Validación de Foto con EXIF

```typescript
// examples/validacion-foto-exif.ts
import { PhotoValidator } from '../application/services/photo-validator.service';
import { EXIFSanitizer } from '../application/services/exif-sanitizer.service';

const photoValidator = new PhotoValidator();
const exifSanitizer = new EXIFSanitizer();

const photo: ImageFile = {
  url: 's3://hayate-worm/fotos/foto-123.jpg',
  buffer: Buffer.from('...'),
  mimeType: 'image/jpeg',
  size: 2048576,
};

// 1. Validar foto
const validationResult = photoValidator.validate(photo);

if (validationResult.isFailure) {
  console.log('Errores de validación:', validationResult.value);
  return;
}

// 2. Sanitizar EXIF
const sanitizedResult = await exifSanitizer.sanitize(photo);

if (sanitizedResult.isFailure) {
  console.log('Error de sanitización:', sanitizedResult.error.message);
  return;
}

console.log('Foto sanitizada:', sanitizedResult.value);
console.log('Hash SHA-512:', sanitizedResult.value.hash);
console.log('EXIF sanitizado:', sanitizedResult.value.exifSanitizado);
```

### 13.4. Ejemplo 4: Generalización de Ubicación

```typescript
// examples/generalizacion-ubicacion.ts
import { LocationGeneralizer } from '../application/services/location-generalizer.service';
import { CoordenadasGPS } from '../domain/value-objects/coordenadas-gps.vo';

const locationGeneralizer = new LocationGeneralizer();

// Con coordenadas exactas
const coords = new CoordenadasGPS({
  latitud: -34.603722,
  longitud: -58.381592,
  precision: 10,
  fechaCaptura: new Date(),
});

const result = await locationGeneralizer.generalize(coords);

if (result.isFailure) {
  console.log('Error de generalización:', result.error.message);
  return;
}

console.log('Ubicación generalizada:', result.value);
console.log('Ciudad:', result.value.ciudad);
console.log('Región:', result.value.region);
console.log('País:', result.value.pais);
console.log('¿Tiene coordenadas exactas?', result.value.tieneCoordenadasExactas());
// false - nunca almacenar coordenadas exactas
```

### 13.5. Ejemplo 5: Cálculo de Deadline y Alertas

```typescript
// examples/calculo-deadline-alertas.ts
import { DeadlineCalculator } from '../application/services/deadline-calculator.service';

const deadlineCalculator = new DeadlineCalculator();

const fechaRegistro = new Date('2026-12-10');
const diasPlazo = 90;

const deadlineResult = deadlineCalculator.calculateDeadline(fechaRegistro, diasPlazo);

if (deadlineResult.isFailure) {
  console.log('Error de cálculo:', deadlineResult.error.message);
  return;
}

const deadline = deadlineResult.value;

console.log('Fecha de registro:', deadline.fechaRegistro);
console.log('Fecha de deadline:', deadline.fechaDeadline);
console.log('¿Está vencido?', deadline.estaVencido());
console.log('Días restantes:', deadline.diasRestantes());

const alertasResult = deadlineCalculator.calculateAlertas(deadline);

if (alertasResult.isFailure) {
  console.log('Error de cálculo de alertas:', alertasResult.error.message);
  return;
}

const alertas = alertasResult.value;

console.log('Alertas programadas:');
alertas.forEach(alerta => {
  console.log(`- ${alerta.tipo}: ${alerta.fechaProgramada}`);
});
// - A_30_DIAS: 2027-02-08
// - A_7_DIAS: 2027-03-03
// - EN_DEADLINE: 2027-03-10
// - POST_DEADLINE_7_DIAS: 2027-03-17
```

### 13.6. Ejemplo 6: Vinculación con Denuncia y Legal Hold

```typescript
// examples/vinculacion-denuncia-legal-hold.ts
import { DenunciaLinker } from '../application/services/denuncia-linker.service';
import { EquinoNN } from '../domain/entities/equino-nn.entity';
import { DenunciaAsociada } from '../domain/entities/denuncia-asociada.entity';

const denunciaLinker = new DenunciaLinker(new HOUSHIClient(httpClient, baseUrl, apiKey));

// 1. Crear denuncia asociada
const denunciaResult = DenunciaAsociada.crear('HOUSHI-2026-00789', 'Fiscalía de Maltrato Animal');

if (denunciaResult.isFailure) {
  console.log('Error de creación:', denunciaResult.error.message);
  return;
}

const denuncia = denunciaResult.value;

// 2. Proteger identidad del denunciante con ZKP
const protectResult = denuncia.protegerIdentidadDenunciante();

if (protectResult.isFailure) {
  console.log('Error de protección:', protectResult.error.message);
  return;
}

// 3. Vincular denuncia al equino NN
const linkResult = await denunciaLinker.linkDenuncia(equinoNN, denuncia);

if (linkResult.isFailure) {
  console.log('Error de vinculación:', linkResult.error.message);
  return;
}

// 4. Verificar Legal Hold activado
console.log('Legal Hold activo:', equinoNN.legalHoldActivo);
// true

// 5. Verificar denuncia vinculada
console.log('Denuncia vinculada:', equinoNN.denunciaAsociada?.numeroDenuncia);
// HOUSHI-2026-00789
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
| **Indexes** | Strategic (DID, codigoCaso, tenant) | Performance de búsqueda |
| **Offline Data** | SQLCipher local | Encriptación en dispositivo |
| **Sync Queue** | FIFO con CRDTs | Resolución de conflictos |

### 14.2. Mapeo Objeto-Relacional

| Clase | Tabla | Estrategia |
|-------|-------|------------|
| **EquinoNN** | `uma.equinos_nn` | Aggregate root table |
| **FotoReseña** | `uma.fotos_reseña` | Child table con FK |
| **UbicacionGeneralizada** | `uma.ubicaciones_nn` | 1:1 relationship |
| **EquipoRescate** | `uma.equipos_rescate` | Reference table |
| **DenunciaAsociada** | `uma.denuncias_asociadas` | 1:1 optional relationship |
| **Identificador** | `uma.identificadores` | Child table con FK |
| **Propietario** | `uma.propietarios` | Child table con FK |
| **DIDProvisional** | Embedded en `equinos_nn.did_provisional` | Value object column |
| **CodigoCasoNN** | Embedded en `equinos_nn.codigo_caso` | Value object column |
| **CondicionEquino** | Embedded en `equinos_nn.condicion` | Enum column |
| **EdadAproximada** | Embedded en `equinos_nn.descripcion_fisica` | JSONB column |
| **SenasParticulares** | Embedded en `equinos_nn.descripcion_fisica` | JSONB column |
| **DeadlineRegularizacion** | Embedded en `equinos_nn.deadline_regularizacion` | JSONB column |
| **AlertaRegularizacion** | `uma.alertas_regularizacion` | Child table con FK |
| **CoordenadasGPS** | No almacenado | Solo para proceso de generalización |
| **DescripcionFisica** | Embedded en `equinos_nn.descripcion_fisica` | JSONB column |
| **FirmaHibrida** | Embedded en `fotos_reseña.firma_pqc` | JSONB column |
| **OfflineSyncStatus** | Embedded en `equinos_nn.offline_sync_status` | JSONB column |
| **MiembroEquipo** | `uma.miembros_equipo` | Child table con FK |

### 14.3. Optimizaciones de Persistencia

| Optimización | Implementación | Impacto |
|--------------|----------------|---------|
| **Batch inserts** | Múltiples fotos en una query | -30% latencia |
| **Connection pooling** | 20 conexiones máx | -50% overhead |
| **Prepared statements** | Queries parametrizadas | -20% latencia + security |
| **Indexing strategy** | Índices en DID, codigoCaso, tenant | -80% query time |
| **Partitioning** | Por tenant_id | Escalabilidad horizontal |
| **Read replicas** | Para queries de lectura | -90% latencia de lectura |
| **SQLCipher encryption** | AES-256 para datos locales | Seguridad offline |
| **CRDTs merge** | Yjs/Automerge para sync | Resolución de conflictos |

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Capa

| Capa | Controles de Seguridad |
|------|----------------------|
| **Domain** | Invariantes, validación de VOs, encapsulación |
| **Application** | Autenticación, autorización, validación de input, EXIF sanitization, location generalization |
| **Infrastructure** | Cifrado en reposo, mTLS, secret management, SQLCipher |
| **Interface** | Rate limiting, WAF, input sanitization |

### 15.2. Privacidad por Capa

| Capa | Controles de Privacidad |
|------|----------------------|
| **Domain** | UbicacionGeneralizada (nunca coords exactas), EXIF sanitization, ZKP para denunciantes |
| **Application** | Consent validation, data minimization, location generalization |
| **Infrastructure** | PII masking en logs, encryption at rest, SQLCipher |
| **Interface** | Publication Firewall, ZKP proofs |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-512 | FotoReseña.hashSHA512 |
| **Cifrado en reposo** | AES-256-GCM | PostgreSQL TDE |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **Cifrado local** | SQLCipher (AES-256) | KIDŌ Engine |
| **LTV Archive** | RFC 3126 | KIZUSHIClient |
| **ZKP** | zk-STARKs | DenunciaAsociada.zkpProof |

---

## 16. Consideraciones Offline-First (KIDŌ)

### 16.1. Arquitectura Offline-First

```plantuml
@startuml UC02_Offline_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura Offline-First — UC02 (疾風)

package "📱 Dispositivo Móvil" {
    rectangle "MobileApp" as App
    rectangle "KIDŌ Engine" as KIDO
    rectangle "SQLCipher" as SQL
    rectangle "CRDTs" as CRDT
    rectangle "Sync Queue" as Queue
}

package "☁️ Servidor" {
    rectangle "API Gateway" as Gateway
    rectangle "UMA Engine" as UMA
    rectangle "PostgreSQL" as DB
    rectangle "KIZUSHI" as KIZUSHI
}

App --> KIDO : "1. Detectar conectividad"
KIDO --> SQL : "2. Guardar datos locales"
SQL --> Queue : "3. Encolar para sync"
Queue --> KIDO : "4. Monitorear conectividad"
KIDO --> CRDT : "5. Resolver conflictos"
CRDT --> Gateway : "6. Sync cuando online"
Gateway --> UMA : "7. Procesar sync"
UMA --> DB : "8. Persistir"
UMA --> KIZUSHI : "9. Sellar evento"
KIZUSHI --> UMA : "10. Confirmación"
UMA --> Gateway : "11. Response"
Gateway --> KIDO : "12. Sync completado"
KIDO --> App : "13. Notificar usuario"

note right of SQL
  **SQLCipher:**
  - AES-256 encryption
  - Local storage
  - Max 500MB
end note

note right of CRDT
  **CRDTs:**
  - Yjs/Automerge
  - Conflict resolution
  - Automatic merge
end note

note right of Queue
  **Sync Queue:**
  - FIFO order
  - Max 1000 events
  - Retry with backoff
end note

@enduml
```

### 16.2. Estrategia de Sync con CRDTs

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

### 16.3. Consideraciones de Seguridad Offline

| Control | Implementación | Clase Afectada |
|---------|----------------|----------------|
| **SQLCipher encryption** | AES-256 para datos locales | KIDŌEngine |
| **Device certificate** | mTLS para sync | SyncManager |
| **Token cache** | JWT con TTL corto (1h) | AuthenticationValidator |
| **Biometric auth** | FaceID/TouchID para app | MobileApp |
| **Remote wipe** | Capacidad de borrar datos remotos | KIDŌEngine |
| **Jailbreak detection** | Detección de dispositivo comprometido | MobileApp |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Capa

| Capa | Latencia p95 Target | Optimizaciones |
|------|---------------------|----------------|
| **Interface** | < 50ms | Caching, CDN |
| **Application** | < 300ms | Async operations, caching, validation chain |
| **Domain** | < 10ms | Pure functions, in-memory |
| **Infrastructure** | < 500ms | Connection pooling, batching, CRDTs |

### 17.2. Optimizaciones Clave

| Optimización | Clase Afectada | Impacto |
|--------------|----------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Cache de equipos** | EquipoValidator | -90% latencia |
| **EXIF sanitization async** | EXIFSanitizer | No bloquea |
| **Location caching** | LocationGeneralizer | -50% latencia |
| **Generación en paralelo** | DIDGenerator, CodigoCasoGenerator | -30% latencia |
| **Persistencia en paralelo** | PersistenceManager | -20% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Alertas en batch** | AlertScheduler | -40% latencia |
| **Foto upload async** | PersistenceManager | No bloquea |
| **Offline-first** | SyncManager | UX inmediata |

### 17.3. Bottlenecks y Mitigaciones

| Bottleneck | Clase | Mitigación |
|------------|-------|------------|
| **Captura de foto** | PhotoValidator | Fallback a galería, compression |
| **EXIF sanitization** | EXIFSanitizer | Web Worker, async processing |
| **Location generalization** | LocationGeneralizer | Cache de geocoding |
| **PQC signing** | SealingManager | Async + buffer |
| **KIZUSHI WORM storage** | SealingManager | Buffer + batch writes |
| **Database writes** | PersistenceManager | Batch insert + connection pooling |
| **CRDTs merge** | SyncManager | Incremental sync |
| **SQLCipher encryption** | KIDŌEngine | Hardware acceleration |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **EquinoNN** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **FotoReseña** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **UbicacionGeneralizada** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **EquipoRescate** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **DenunciaAsociada** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **DIDProvisional** | `04_Identifier_Standards.md` Sección 3 (extendido) |
| **CodigoCasoNN** | `01_Requirements_Specification.md` RF-026, RF-027 |
| **CondicionEquino** | `01_Requirements_Specification.md` RF-013 |
| **EdadAproximada** | `01_Requirements_Specification.md` RF-010 |
| **SenasParticulares** | `01_Requirements_Specification.md` RF-012 |
| **DeadlineRegularizacion** | `01_Requirements_Specification.md` RF-032 |
| **AlertaRegularizacion** | `01_Requirements_Specification.md` RF-057 a RF-063 |
| **CoordenadasGPS** | `01_Requirements_Specification.md` RF-017 |
| **DescripcionFisica** | `01_Requirements_Specification.md` RF-009 a RF-015 |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` Sección 3 |
| **OfflineSyncStatus** | `11_Import_Migration_Strategy.md` Sección 4 |
| **RegistrationCoordinatorService** | `06_Robustness_Diagram.md` C-001 |
| **PhotoValidator** | `06_Robustness_Diagram.md` C-004 |
| **EXIFSanitizer** | `06_Robustness_Diagram.md` C-005 |
| **LocationGeneralizer** | `06_Robustness_Diagram.md` C-006 |
| **DescripcionValidator** | `06_Robustness_Diagram.md` C-007 |
| **EquipoValidator** | `06_Robustness_Diagram.md` C-008 |
| **CondicionValidator** | `06_Robustness_Diagram.md` C-009 |
| **DIDGenerator** | `06_Robustness_Diagram.md` C-010 |
| **CodigoCasoGenerator** | `06_Robustness_Diagram.md` C-011 |
| **DeadlineCalculator** | `06_Robustness_Diagram.md` C-012 |
| **AlertScheduler** | `06_Robustness_Diagram.md` C-013 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-014 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-015 |
| **SealingManager** | `06_Robustness_Diagram.md` C-016 |
| **SyncManager** | `06_Robustness_Diagram.md` C-017 |
| **DenunciaLinker** | `06_Robustness_Diagram.md` C-018 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **EquinoNN** | `10_UC_Specific_Data_Model.md` (tabla `uma.equinos_nn`) |
| **FotoReseña** | `10_UC_Specific_Data_Model.md` (tabla `uma.fotos_reseña`) |
| **UbicacionGeneralizada** | `10_UC_Specific_Data_Model.md` (tabla `uma.ubicaciones_nn`) |
| **EquipoRescate** | `10_UC_Specific_Data_Model.md` (tabla `uma.equipos_rescate`) |
| **DenunciaAsociada** | `10_UC_Specific_Data_Model.md` (tabla `uma.denuncias_asociadas`) |
| **RegistrationCoordinatorService** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **EquinoNNController** | `06_API_Contract_OpenAPI.md` (endpoint POST /v1/equinos/nn) |
| **EquinoNNCreado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **EquinoNN** | RF-001 a RF-080 | RNF-001 a RNF-071 | BR-UC02-001 a BR-015 | POST /v1/equinos/nn | EquinoNNCreado | UMA-02-T-* |
| **FotoReseña** | RF-001 a RF-008 | RNF-040 | BR-UMA-033, BR-034, BR-035 | POST /v1/equinos/nn/fotos | FotoReseñaAdjuntada | UMA-02-T-I-* |
| **UbicacionGeneralizada** | RF-016, RF-017 | RNF-041 | BR-UMA-036 | POST /v1/equinos/nn | — | UMA-02-T-S-* |
| **EquipoRescate** | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-* |
| **DenunciaAsociada** | RF-076 a RF-080 | RNF-034 | BR-UMA-040 | HOUSHI API | DenunciaVinculada | UMA-02-T-I-* |
| **DIDProvisional** | RF-025, RF-028, RF-029 | RNF-021 | — | DID Resolver | — | UMA-02-T-U-* |
| **CodigoCasoNN** | RF-026, RF-027 | RNF-021 | BR-UC02-007 | — | — | UMA-02-T-U-* |
| **CondicionEquino** | RF-013 | RNF-031 | BR-UC02-006 | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **EdadAproximada** | RF-010 | RNF-031 | — | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **SenasParticulares** | RF-012 | RNF-031 | — | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **DeadlineRegularizacion** | RF-032 | RNF-020 | BR-UC02-003 | — | AlertaRegularizacionProgramada | UMA-02-T-U-* |
| **AlertaRegularizacion** | RF-057 a RF-063 | RNF-020 | BR-UC02-004 | NOTIFY API | AlertaRegularizacionProgramada | UMA-02-T-I-* |
| **CoordenadasGPS** | RF-017 | RNF-041 | BR-UC02-002 | — | — | UMA-02-T-S-* |
| **DescripcionFisica** | RF-009 a RF-015 | RNF-031 | BR-UC02-013 | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **FirmaHibrida** | RF-008 | RNF-068 | BR-UMA-031, BR-032 | KIZUSHI API | — | UMA-02-T-I-* |
| **OfflineSyncStatus** | RF-011, RF-012 | RNF-021, RNF-022 | — | KIDŌ API | SyncCompletado | UMA-02-T-I-* |
| **RegistrationCoordinatorService** | RF-001 a RF-080 | RNF-001 a RNF-071 | BR-UC02-001 a BR-015 | POST /v1/equinos/nn | EquinoNNCreado | UMA-02-T-I-01 |
| **PhotoValidator** | RF-001 a RF-003 | RNF-040 | BR-UMA-008 | POST /v1/equinos/nn | — | UMA-02-T-U-01 |
| **EXIFSanitizer** | RF-004 | RNF-040 | BR-UMA-034 | — | — | UMA-02-T-S-03 |
| **LocationGeneralizer** | RF-016, RF-017 | RNF-041 | BR-UMA-036 | GPS API | — | UMA-02-T-S-04 |
| **DescripcionValidator** | RF-009 a RF-015 | RNF-031 | BR-UMA-008 a BR-013 | POST /v1/equinos/nn | — | UMA-02-T-U-02 a 10 |
| **EquipoValidator** | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-01 |
| **CondicionValidator** | RF-013 | RNF-031 | BR-UC02-006 | POST /v1/equinos/nn | — | UMA-02-T-U-03 |
| **DIDGenerator** | RF-025 a RF-029 | RNF-021 | — | DID Resolver | — | UMA-02-T-U-04 |
| **CodigoCasoGenerator** | RF-026, RF-027 | RNF-021 | BR-UC02-007 | — | — | UMA-02-T-U-05 |
| **DeadlineCalculator** | RF-032 | RNF-020 | BR-UC02-003 | — | — | UMA-02-T-U-06 |
| **AlertScheduler** | RF-057 a RF-063 | RNF-020 | BR-UC02-004 | NOTIFY API | AlertaRegularizacionProgramada | UMA-02-T-I-06 |
| **PersistenceManager** | RF-034 a RF-041 | RNF-014, RNF-041 | — | — | — | UMA-02-T-I-02 |
| **EventPublisher** | RF-042 a RF-049 | RNF-018 | — | Kafka | EquinoNNCreado | UMA-02-T-I-04 |
| **SealingManager** | RF-050 a RF-056 | RNF-068 | — | KIZUSHI | EventSealed | UMA-02-T-I-05 |
| **SyncManager** | RF-011, RF-012 | RNF-021, RNF-022 | — | KIDŌ API | SyncCompletado | UMA-02-T-I-07 |
| **DenunciaLinker** | RF-076 a RF-080 | RNF-034 | BR-UC02-009, BR-010, BR-015 | HOUSHI API | DenunciaVinculada | UMA-02-T-I-08 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-UC02-001: EquinoNN como Extensión de Equino

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN comparten la mayoría de atributos con equinos identificados, pero tienen diferencias clave (DID provisional, foto obligatoria, ubicación generalizada, deadline).
- **Decisión:** Modelar EquinoNN como extensión de Equino (herencia) en lugar de entidad separada.
- **Consecuencias:**
  - ✅ Reutilización de código y lógica
  - ✅ Consistencia con modelo del EPIC
  - ✅ Fácil migración de NN a identificado (UMA-03)
  - ⚠️ Complejidad de herencia en DDD
  - ⚠️ Requiere discriminador de tipo en BD
  - ⚠️ Posible over-engineering si diferencias son muchas

### 19.2. ADR-CD-UC02-002: FotoReseña como Entidad Separada

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos de reseña son críticas para identificación visual de equinos NN y requieren tratamiento especial (EXIF sanitization, firma PQC, almacenamiento en S3 WORM).
- **Decisión:** Modelar FotoReseña como entidad separada con relación 1..* a EquinoNN.
- **Consecuencias:**
  - ✅ Tratamiento especializado de fotos
  - ✅ Múltiples fotos por equino NN
  - ✅ Almacenamiento eficiente en S3
  - ⚠️ Complejidad de gestión de múltiples fotos
  - ⚠️ Requiere validación de formato y tamaño
  - ⚠️ Necesita proceso de sanitización EXIF

### 19.3. ADR-CD-UC02-003: UbicacionGeneralizada sin Coordenadas Exactas

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Modelar UbicacionGeneralizada como entidad separada que NUNCA almacena coordenadas exactas. Solo ciudad/región/país.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización
  - ⚠️ Posible frustración de rescatistas

### 19.4. ADR-CD-UC02-004: DeadlineRegularizacion con Alertas Escalonadas

- **Estado**: ✅ Accepted
- **Contexto:** La Ley 14.346 y SENASA requieren identificación de equinos; los NN deben regularizarse en plazo razonable.
- **Decisión:** Modelar DeadlineRegularizacion como VO con 4 alertas programadas (30d, 7d, 0d, +7d) y escalamiento a autoridades.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Posible sobrecarga de alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Escalamiento a autoridades puede ser sensible

### 19.5. ADR-CD-UC02-005: DenunciaAsociada con Legal Hold Automático

- **Estado**: ✅ Accepted
- **Contexto:** Algunos equinos NN vienen de operativos de rescate con denuncias de maltrato asociadas.
- **Decisión:** Modelar DenunciaAsociada como entidad opcional que activa Legal Hold automáticamente cuando se vincula.
- **Consecuencias:**
  - ✅ Trazabilidad legal completa
  - ✅ Protección de evidencia
  - ✅ Integración con HOUSHI
  - ⚠️ Complejidad de integración
  - ⚠️ Legal Hold puede bloquear operaciones
  - ⚠️ Requiere coordinación con HOUSHI

### 19.6. ADR-CD-UC02-006: OfflineSyncStatus para KIDŌ

- **Estado**: ✅ Accepted
- **Contexto:** Los rescatistas operan en zonas sin conectividad; necesitan registrar equinos NN offline.
- **Decisión:** Modelar OfflineSyncStatus como VO para trackear estado de sync con KIDŌ.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente (SQLCipher)
  - ✅ Sync automático cuando hay conexión
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere KIDŌ engine

### 19.7. ADR-CD-UC02-007: CondicionEquino como Value Object

- **Estado**: ✅ Accepted
- **Contexto:** La condición del equino NN es crítica para determinar prioridad de atención y posibles acciones (eutanasia ética, tratamiento urgente).
- **Decisión:** Modelar CondicionEquino como VO con 4 valores (Buena/Regular/Mala/Crítica) y métodos `esCritica()` y `requiereAtencionInmediata()`.
- **Consecuencias:**
  - ✅ Validación encapsulada
  - ✅ Comportamientos específicos
  - ✅ Fácil extensión (ej: agregar "Muy Crítica")
  - ⚠️ Requiere definición clara de criterios
  - ⚠️ Posible subjetividad en evaluación
  - ⚠️ Necesita validación veterinaria para "Crítica"

### 19.8. ADR-CD-UC02-008: EdadAproximada con Rangos Predefinidos

- **Estado**: ✅ Accepted
- **Contexto:** Para equinos NN, la edad exacta suele ser desconocida; se estima en rangos.
- **Decisión:** Modelar EdadAproximada como VO con 7 rangos predefinidos (0-2, 3-5, 6-10, 11-15, 16-20, 20+, Desconocido).
- **Consecuencias:**
  - ✅ Estandarización de estimaciones
  - ✅ Fácil comparación y filtrado
  - ✅ Compatible con sistemas legacy
  - ⚠️ Menor precisión que edad exacta
  - ⚠️ Requiere criterio de estimación
  - ⚠️ Posible confusión en rangos límite

### 19.9. ADR-CD-UC02-009: EquipoRescate como Entidad con Referencia a HITO

- **Estado**: ✅ Accepted
- **Contexto:** Los equipos de rescate son gestionados por HITO (motor de actores humanos), pero necesitan ser referenciados en EquinoNN.
- **Decisión:** Modelar EquipoRescate como entidad con referencia a HITO para validación de miembros.
- **Consecuencias:**
  - ✅ Integración con HITO
  - ✅ Validación de miembros activa
  - ✅ Trazabilidad de responsabilidades
  - ⚠️ Dependencia de HITO
  - ⚠️ Requiere sync de datos
  - ⚠️ Posible latencia en validación

### 19.10. ADR-CD-UC02-010: CoordenadasGPS como VO de Proceso (No Almacenado)

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas GPS son necesarias para el proceso de generalización, pero NUNCA deben almacenarse por privacidad.
- **Decisión:** Modelar CoordenadasGPS como VO de proceso que se usa solo para generalización y luego se descarta.
- **Consecuencias:**
  - ✅ Privacidad máxima
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ No hay riesgo de fuga de ubicación exacta
  - ⚠️ Requiere proceso de generalización robusto
  - ⚠️ No se puede recuperar ubicación exacta después
  - ⚠️ Necesita validación de generalización

### 19.11. ADR-CD-UC02-011: CodigoCasoGenerator con Secuencia Distribuida

- **Estado**: ✅ Accepted
- **Contexto:** Los códigos de caso NN deben ser únicos incluso en modo offline.
- **Decisión:** Modelar CodigoCasoGenerator con secuencia local para offline y sync para online.
- **Consecuencias:**
  - ✅ Unicidad garantizada offline
  - ✅ Fácil seguimiento manual
  - ✅ Compatible con sistemas legacy
  - ⚠️ Requiere sync de secuencias
  - ⚠️ Posibles colisiones en multi-region
  - ⚠️ Necesita reset anual

### 19.12. ADR-CD-UC02-012: EXIFSanitizer como Control Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** Los metadatos EXIF de las fotos pueden contener ubicación exacta y otros datos sensibles.
- **Decisión:** Modelar EXIFSanitizer como control obligatorio que se ejecuta siempre antes de almacenar fotos.
- **Consecuencias:**
  - ✅ Privacidad máxima
  - ✅ Prevención de Information Disclosure
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Overhead de procesamiento (~100ms)
  - ⚠️ Requiere librería de EXIF processing
  - ⚠️ Posible pérdida de información útil (fecha exacta)

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-UC02-001** | Over-engineering con tantos patrones | 4 | 3 | 12 | YAGNI principle, review arquitectónico | Architect |
| **RISK-CD-UC02-002** | Performance overhead de capas | 3 | 3 | 9 | Benchmarking continuo, profiling | SRE Lead |
| **RISK-CD-UC02-003** | Complejidad de event sourcing | 3 | 4 | 12 | Snapshots + documentación | Tech Lead |
| **RISK-CD-UC02-004** | Dificultad de testing de aggregates | 2 | 3 | 6 | Test helpers + fixtures | QA Lead |
| **RISK-CD-UC02-005** | Resistencia del equipo a DDD | 3 | 3 | 9 | Training + pair programming | Engineering Manager |
| **RISK-CD-UC02-006** | EXIF sanitization no elimina todos los metadatos | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-CD-UC02-007** | Location generalization demasiado agresiva | 3 | 3 | 9 | Algoritmo configurable + review manual | Product Owner |
| **RISK-CD-UC02-008** | CRDTs no resuelven conflictos correctamente | 3 | 4 | 12 | Testing exhaustivo + fallback a manual | KIDŌ Lead |
| **RISK-CD-UC02-009** | SQLCipher encryption lenta en dispositivos antiguos | 3 | 3 | 9 | Hardware acceleration + fallback | Mobile Lead |
| **RISK-CD-UC02-010** | Sync offline pierde datos | 2 | 5 | 10 | Local backup + retry logic + monitoring | KIDŌ Lead |

---

## 21. Evolución hacia Implementación

### 21.1. Roadmap de Implementación

| Fase | Duración | Entregable | Criterio de Éxito |
|------|----------|------------|-------------------|
| **Fase 1: Domain Layer** | 2 semanas | Entities, VOs, Events, Repository port | 100% unit tests passing |
| **Fase 2: Application Layer** | 3 semanas | Services, DTOs, Validators, Offline | Integration tests passing |
| **Fase 3: Infrastructure Layer** | 2 semanas | Repository impl, Publishers, Clients, KIDŌ | E2E tests passing |
| **Fase 4: Interface Layer** | 1 semana | Controllers, Adapters | API contract tests passing |
| **Fase 5: Integration & Testing** | 2 semanas | Full integration, load tests, offline tests | Performance targets met |
| **TOTAL** | **10 semanas** | UC02 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] Offline-first validado con KIDŌ
- [ ] EXIF sanitization validado
- [ ] Location generalization validado
- [ ] Performance targets cumplidos (p95 < 1500ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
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

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en FirmaHibrida |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en UbicacionGeneralizada |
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
| **SQLCipher** | Zetetic | https://www.zetetic.net/sqlcipher/ | Encriptación local |
| **CRDTs** | Various | https://crdt.tech/ | Conflict resolution |
| **Yjs** | Yjs | https://yjs.dev/ | CRDTs implementation |
| **Automerge** | Automerge | https://automerge.org/ | CRDTs implementation |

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
| **Offline Storage** | SQLCipher, IndexedDB | Local encrypted storage |
| **CRDTs** | Yjs, Automerge | Conflict resolution |
| **EXIF Processing** | exifr, sharp | Metadata stripping |
| **Geocoding** | Google Maps API, OpenStreetMap | Location generalization |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Final Class Design con 73 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 18 patrones de diseño aplicados, 12 ADRs, 10 riesgos, roadmap de implementación y referencias cruzadas completas |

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
- **Anexo P:** SQLCipher Documentation
- **Anexo Q:** CRDTs Documentation (Yjs, Automerge)
- **Anexo R:** EXIF Processing Libraries (exifr, sharp)
- **Anexo S:** Geocoding APIs (Google Maps, OpenStreetMap)

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-02. Acceso obligatorio para Domain Architects, Tech Leads y Senior Developers.</i>
</div>