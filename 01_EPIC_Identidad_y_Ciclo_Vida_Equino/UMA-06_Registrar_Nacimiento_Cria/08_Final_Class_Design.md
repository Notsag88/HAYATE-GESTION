# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, Legal Counsel, Compliance Officers, DPOs y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-06: Registrar Nacimiento**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados), este UC introduce **nuevas capas de complejidad** específicas del proceso de registro genealógico de nacimientos:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
- **Fallback graceful** a validación manual cuando stud books fallan
- **Certificado temporal** cuando emisión permanente falla
- **Notificación diferida** cuando SENASA no responde
- **Protección especial** para datos DNA (GDPR Art. 9) con ZKP
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para registro de nacimientos
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface)
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service, Specification)
4. **Aplicar principios SOLID** (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion)
5. **Aplicar patrones GRASP** (Information Expert, Creator, Controller, Low Coupling, High Cohesion)
6. **Documentar relaciones** entre clases (asociación, agregación, composición, dependencia, herencia)
7. **Especificar invariantes** y reglas de negocio en código
8. **Servir como blueprint** para la implementación
9. **Facilitar trazabilidad** desde requisitos hasta código
10. **Permitir testing** unitario y de integración
11. **Garantizar compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9)
12. **Modelar genealogía** como eje central del registro
13. **Modelar certificación** con validez legal
14. **Modelar integración bidireccional** con UMA-05 y UMA-11

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con registro de nacimiento)
- ✅ **6 Entities**: Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia, Equino
- ✅ **10 Value Objects**: UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA
- ✅ **6 Domain Events**: NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido
- ✅ **4 Repository Interfaces**: NacimientoRepository, CertificadoRepository, ValidacionGenealogicaRepository, VerificacionDNARepository
- ✅ **26 Application Services**: Coordinators, Validators, Managers, Services
- ✅ **2 Factories**: NacimientoFactory, CertificadoFactory
- ✅ **4 Specifications**: NacimientoValido, PadresCompatibles, GenealogiaConsistente, DNACertificado
- ✅ **4 DTOs**: RegistrarNacimientoCommand, EmitirCertificadoCommand, VerificarDNACommand, NacimientoResponse
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, RegulatoryException, EthicsException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase clave con validaciones, invariantes y manejo de errores
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing, Strategy, Circuit Breaker, Optimistic Locking, Append-Only, Fallback, Bidirectional Integration)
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
| `04_Initial_Domain_Model.md` (UMA-06) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-06) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-06) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-06) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-06) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 9) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC06 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla registro de nacimiento) |
| **Entity** | Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia |
| **Value Object** | UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa |
| **Domain Event** | NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado |
| **Repository** | NacimientoRepository, CertificadoRepository, ValidacionGenealogicaRepository, VerificacionDNARepository (interfaces) |
| **Factory** | NacimientoFactory, CertificadoFactory |
| **Service (Domain)** | GenealogiaService, DNAAuditService, StudBookValidationService |
| **Service (Application)** | NacimientoRegistrationCoordinator, CertificateIssuer, StudBookValidator, etc. |
| **Specification** | NacimientoValido, PadresCompatibles, GenealogiaConsistente, DNACertificado |
| **Strategy** | Validadores específicos por tipo de stud book |
| **Circuit Breaker** | StudBookValidator, SENASANotifier |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Fallback** | FallbackManager para validación manual, notificación diferida, certificado temporal |
| **Bidirectional Integration** | UMA05Integration, UMA11Integration |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Equino, Nacimiento, CertificadoNacimiento, VOs, Events |
| **Application** | Casos de uso, orquestación | NacimientoRegistrationCoordinator, CertificateIssuer, StudBookValidator |
| **Infrastructure** | Persistencia, integración, criptografía | PostgreSQLRepository, StudBookClient, DNALabClient, KIZUSHIClient |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (StudBookValidator solo valida genealogía, CertificateIssuer solo emite certificados) |
| **Open/Closed** | Extensible por herencia (SimilarityService con estrategias por tipo de stud book), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los validators implementan IValidator) |
| **Interface Segregation** | Interfaces pequeñas y específicas (IStudBookValidator, IDNAVerificationService, ICertificateIssuer) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | Nacimiento conoce sus estados y transiciones |
| **Creator** | NacimientoFactory crea Nacimiento |
| **Controller** | NacimientoRegistrationCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | NacimientoFactory.create(), CertificadoFactory.create() |
| **Repository** | NacimientoRepository, CertificadoRepository |
| **Specification** | NacimientoValido, PadresCompatibles, GenealogiaConsistente |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validadores específicos por tipo de stud book |
| **Builder** | NacimientoBuilder, CertificadoBuilder |
| **Adapter** | Infrastructure adapters (StudBookClient, DNALabClient, SENASAClient) |
| **Chain of Responsibility** | Validation chain (Format → Parents → Compatibility → Duplicates) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | StudBookValidator, SENASANotifier |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | AuditEntry con triggers de prevención |
| **Fallback** | FallbackManager para validación manual, notificación diferida, certificado temporal |
| **Bidirectional Integration** | UMA05Integration, UMA11Integration |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 17 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `UELNProvisional.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en Nacimiento |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **Genealogy-Aware** | Gestión genealógica integrada | Genealogia entity + StudBookValidator |
| **CD14** | **Certification-Aware** | Certificación con validez legal | CertificadoNacimiento con PQC + LTV |
| **CD15** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books | StudBookClient, SENASAClient |
| **CD16** | **Privacy-Aware** | Protección de datos DNA | DNADataEncryption + ZKPGenerator |
| **CD17** | **Graceful Fallback** | Resiliencia ante fallos externos | FallbackManager con 3 fallbacks |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Equino` |
| **Entity** | Sustantivo singular | `Nacimiento`, `CertificadoNacimiento` |
| **Value Object** | Sustantivo singular | `UELNProvisional`, `CodigoCaso` |
| **Domain Event** | Sustantivo + verbo en pasado | `NacimientoRegistrado` |
| **Repository** | Entidad + "Repository" | `NacimientoRepository` |
| **Factory** | Entidad + "Factory" | `NacimientoFactory` |
| **Service (App)** | Responsabilidad + "Service/Coordinator/Manager" | `StudBookValidator`, `CertificateIssuer` |
| **Service (Domain)** | Entidad + "Service/Validator" | `GenealogiaService`, `DNAAuditService` |
| **Specification** | Concepto + "Specification" | `NacimientoValidoSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `RegistrarNacimientoCommand` |
| **Exception** | Concepto + "Exception" | `StudBookUnavailableException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC06_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura por Capas - UC06

package "🖥️ Interface Layer" as InterfaceLayer {
    rectangle "REST Controller\n(CRUD nacimientos)" as Controller
    rectangle "WebForm Registro Adapter" as WebAdapter
}

package "📦 Application Layer" as AppLayer {
    rectangle "Nacimiento\nRegistration\nCoordinator" as Coord
    rectangle "AuthenticationValidator" as AuthVal
    rectangle "AuthorizationValidator" as AuthzVal
    rectangle "ParentValidator" as ParentVal
    rectangle "CompatibilityValidator" as CompatVal
    rectangle "UELNGenerator" as UELNGen
    rectangle "CodigoCasoGenerator" as CodigoGen
    rectangle "StudBookValidator" as StudBookVal
    rectangle "DNAVerificationService" as DNAVerif
    rectangle "DNAResultValidator" as DNAResultVal
    rectangle "CertificateIssuer" as CertIssuer
    rectangle "GenealogyService" as GenealogySvc
    rectangle "UMA05Integration" as UMA05Int
    rectangle "UMA11Integration" as UMA11Int
    rectangle "FallbackManager" as FallbackMgr
    rectangle "NotificationService" as NotifSvc
    rectangle "AuditTrailManager" as AuditMgr
    rectangle "PersistenceManager" as PersistMgr
    rectangle "EventPublisher" as EventPub
    rectangle "SealingManager" as SealMgr
    rectangle "StakeholderNotifier" as StakeNotif
    rectangle "PhotoEncryptionService" as PhotoEnc
    rectangle "DNADataEncryption" as DNAEnc
    rectangle "JobSchedulerService" as JobSvc
    rectangle "ConsentValidator" as ConsentVal
    rectangle "ZKPGenerator" as ZKPGen
}

package "🎯 Domain Layer" as DomainLayer {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Nacimiento" as Nacimiento
    rectangle "CertificadoNacimiento" as Certificado
    rectangle "ValidacionGenealogica" as ValGen
    rectangle "VerificacionDNA" as VerifDNA
    rectangle "Genealogia" as Genealogia
    rectangle "UELNProvisional, CodigoCaso\nFechaNacimiento, LugarNacimiento\nSexo, Raza, ColorCapa\nCaracteristicasDistintivas, Foto\nResultadoDNA, AuditEntry\nFirmaHibrida (Value Objects)" as VOs
    rectangle "NacimientoRegistrado, CertificadoEmitido\nGenealogiaValidada, DNAVerificado\nValidacionManualRequerida\nCertificadoTemporalEmitido (Events)" as Events
    rectangle "NacimientoRepository\nCertificadoRepository\nValidacionGenealogicaRepository\nVerificacionDNARepository\nIStudBookValidator\nIDNAVerificationService\n(Ports)" as RepoPorts
}

package "⚙️ Infrastructure Layer" as InfraLayer {
    rectangle "PostgreSQLRepository\n(Adapter)" as PgRepo
    rectangle "KafkaPublisher\n(Adapter)" as KafkaPub
    rectangle "KIZUSHIClient\n(Adapter)" as KizushiClient
    rectangle "SHUGOClient\n(Adapter)" as ShugoClient
    rectangle "HITOClient\n(Adapter)" as HitoClient
    rectangle "NOTIFYClient\n(Adapter)" as NotifyClient
    rectangle "StudBookClient\n(Adapter)" as StudBookClient
    rectangle "SENASAClient\n(Adapter)" as SenasaClient
    rectangle "DNALabClient\n(Adapter)" as DNALabClient
    rectangle "UMA05Client\n(Adapter)" as UMA05Client
    rectangle "UMA11Client\n(Adapter)" as UMA11Client
}

Controller --> Coord : "uses"
WebAdapter --> Coord : "uses"

Coord --> AuthVal : "uses"
Coord --> AuthzVal : "uses"
Coord --> ParentVal : "uses"
Coord --> CompatVal : "uses"
Coord --> UELNGen : "uses"
Coord --> CodigoGen : "uses"
Coord --> StudBookVal : "uses"
Coord --> DNAVerif : "uses"
Coord --> CertIssuer : "uses"
Coord --> GenealogySvc : "uses"
Coord --> UMA05Int : "uses"
Coord --> UMA11Int : "uses"
Coord --> FallbackMgr : "uses"
Coord --> AuditMgr : "uses"
Coord --> PersistMgr : "uses"
Coord --> EventPub : "uses"
Coord --> SealMgr : "uses"
Coord --> StakeNotif : "uses"

StudBookVal --> StudBookClient : "uses"
DNAVerif --> DNALabClient : "uses"
DNAVerif --> DNAEnc : "uses"
DNAVerif --> ZKPGen : "uses"
CertIssuer --> KizushiClient : "uses"
GenealogySvc --> UMA11Client : "uses"
UMA05Int --> UMA05Client : "uses"
UMA11Int --> UMA11Client : "uses"
FallbackMgr --> JobSvc : "uses"
NotifSvc --> SenasaClient : "uses"
NotifSvc --> StudBookClient : "uses"
StakeNotif --> NotifyClient : "uses"
PersistMgr --> RepoPorts : "uses (port)"
EventPub --> Events : "publishes"
SealMgr --> KizushiClient : "uses"

RepoPorts <|.. PgRepo : "implements"
EventPub <|.. KafkaPub : "implements"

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
@startuml UC06_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam classAttributeIconSize 0

title Diseño Final de Clases — UC06: Registrar Nacimiento (疾風)

package "🎯 Domain Layer" {
    
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - nombre: string
        - raza: Raza
        - sexo: Sexo
        - fechaNacimiento: FechaNacimiento?
        - capa: ColorCapa?
        - estadoVital: EstadoVital
        - tenantId: UUID
        - version: number
        - identificadores: Identificador[]
        - nacimientos: Nacimiento[]
        - certificados: CertificadoNacimiento[]
        - validacionesGenealogicas: ValidacionGenealogica[]
        - verificacionesDNA: VerificacionDNA[]
        - genealogias: Genealogia[]
        - domainEvents: DomainEvent[]
        + static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>
        + registrarNacimiento(datos: DatosNacimiento): Result<Nacimiento, Error>
        + emitirCertificado(nacimientoId: UUID): Result<CertificadoNacimiento, Error>
        + validarGenealogia(nacimientoId: UUID): Result<ValidacionGenealogica, Error>
        + verificarDNA(nacimientoId: UUID, resultado: ResultadoDNA): Result<VerificacionDNA, Error>
        + registrarGenealogia(nacimientoId: UUID): Result<Genealogia, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
    
    class Nacimiento <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - madreId: UUID
        - padreId: UUID
        - fechaNacimiento: FechaNacimiento
        - lugarNacimiento: LugarNacimiento
        - sexo: Sexo
        - raza: Raza
        - colorCapa: ColorCapa?
        - caracteristicasDistintivas: CaracteristicasDistintivas?
        - fotos: Foto[]
        - uelnProvisional: UELNProvisional
        - codigoCaso: CodigoCaso
        - estado: EstadoNacimiento
        - tenantId: UUID
        - version: number
        + static crear(equinoId: UUID, madreId: UUID, padreId: UUID, datos: DatosNacimiento): Result<Nacimiento, Error>
        + actualizarEstado(nuevoEstado: EstadoNacimiento): Result<void, Error>
        + esValido(): boolean
        + tienePadresVerificados(): boolean
    }
    
    class CertificadoNacimiento <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - equinoId: UUID
        - tipo: EstadoCertificado
        - fechaEmision: DateTime
        - fechaExpiracion: DateTime?
        - contenido: JSONB
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        - tenantId: UUID
        + static crear(nacimientoId: UUID, equinoId: UUID, tipo: EstadoCertificado): Result<CertificadoNacimiento, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
        + esTemporal(): boolean
        + esPermanente(): boolean
        + estaVigente(): boolean
    }
    
    class ValidacionGenealogica <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - studBookId: UUID?
        - tipoValidacion: TipoValidacionGenealogica
        - estado: EstadoValidacionGenealogica
        - purezaRaza: boolean?
        - lineasSangre: JSONB?
        - ticketValidacionManual: UUID?
        - fechaValidacion: DateTime?
        - auditEntry: AuditEntry
        - tenantId: UUID
        + static crear(nacimientoId: UUID, studBookId: UUID?): Result<ValidacionGenealogica, Error>
        + validarConStudBook(studBook: StudBook): Result<void, Error>
        + marcarPendienteManual(): Result<void, Error>
        + completarValidacion(pureza: boolean, lineas: JSONB): Result<void, Error>
        + esValida(): boolean
    }
    
    class VerificacionDNA <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - laboratorioId: UUID
        - veterinarioDID: DID
        - estado: EstadoDNA
        - resultadoDNA: ResultadoDNA?
        - fechaSolicitud: DateTime
        - fechaResultado: DateTime?
        - datosCifrados: JSONB
        - zkpProof: JSONB?
        - auditEntry: AuditEntry
        - tenantId: UUID
        + static crear(nacimientoId: UUID, laboratorioId: UUID, veterinarioDID: DID): Result<VerificacionDNA, Error>
        + registrarResultado(resultado: ResultadoDNA): Result<void, Error>
        + esVerificado(): boolean
        + esInconsistente(): boolean
    }
    
    class Genealogia <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - equinoId: UUID
        - madreId: UUID
        - padreId: UUID
        - generacion: number
        - purezaRaza: boolean?
        - lineasSangre: JSONB?
        - validadaPorUMA11: boolean
        - tenantId: UUID
        + static crear(nacimientoId: UUID, equinoId: UUID, madreId: UUID, padreId: UUID): Result<Genealogia, Error>
        + registrarEnUMA11(): Result<void, Error>
        + esCompleta(): boolean
    }
    
    class UELNProvisional <<Value Object>> {
        - codigo: string
        - pais: string
        - anio: number
        - secuencia: number
        + static crear(pais: string, anio: number, secuencia: number): Result<UELNProvisional, Error>
        + validar(): boolean
        + convertirADefinitivo(studBook: StudBook): Result<UELN, Error>
    }
    
    class CodigoCaso <<Value Object>> {
        - codigo: string
        + static crear(anio: number, secuencia: number): Result<CodigoCaso, Error>
        + validar(): boolean
    }
    
    class FechaNacimiento <<Value Object>> {
        - fecha: Date
        + static crear(fecha: Date): Result<FechaNacimiento, Error>
        + validar(): boolean
        + esFutura(): boolean
        + esAntigua(): boolean
    }
    
    class LugarNacimiento <<Value Object>> {
        - descripcion: string
        - coordenadas: Coordenadas?
        + static crear(descripcion: string, coordenadas: Coordenadas?): Result<LugarNacimiento, Error>
        + validar(): boolean
    }
    
    class Sexo <<Value Object>> {
        - valor: SexoEnum
        + static crear(valor: SexoEnum): Result<Sexo, Error>
        + validar(): boolean
    }
    
    class Raza <<Value Object>> {
        - nombre: string
        - codigo: string
        + static crear(nombre: string, codigo: string): Result<Raza, Error>
        + validar(): boolean
        + esCompatibleCon(otraRaza: Raza): boolean
    }
    
    class ColorCapa <<Value Object>> {
        - nombre: string
        - codigo: string
        + static crear(nombre: string, codigo: string): Result<ColorCapa, Error>
        + validar(): boolean
    }
    
    class CaracteristicasDistintivas <<Value Object>> {
        - descripcion: string
        + static crear(descripcion: string): Result<CaracteristicasDistintivas, Error>
        + validar(): boolean
    }
    
    class Foto <<Value Object>> {
        - url: string
        - hash: string
        - fecha: DateTime
        - cifrada: boolean
        + static crear(url: string, hash: string, fecha: DateTime): Result<Foto, Error>
        + validar(): boolean
    }
    
    class ResultadoDNA <<Value Object>> {
        - probabilidadParentesco: number
        - madreCompatible: boolean
        - padreCompatible: boolean
        - laboratorioCertificado: boolean
        - fechaResultado: DateTime
        + static crear(prob: number, madre: boolean, padre: boolean, lab: boolean): Result<ResultadoDNA, Error>
        + validar(): boolean
        + esVerificado(): boolean
        + esInconsistente(): boolean
    }
    
    class NacimientoRegistrado <<Domain Event>> {
        + nacimientoId: UUID
        + equinoId: UUID
        + madreId: UUID
        + padreId: UUID
        + uelnProvisional: UELNProvisional
        + codigoCaso: CodigoCaso
        + timestamp: DateTime
    }
    
    class CertificadoEmitido <<Domain Event>> {
        + certificadoId: UUID
        + nacimientoId: UUID
        + tipo: EstadoCertificado
        + fechaEmision: DateTime
        + timestamp: DateTime
    }
    
    class GenealogiaValidada <<Domain Event>> {
        + validacionId: UUID
        + nacimientoId: UUID
        + studBookId: UUID?
        + purezaRaza: boolean
        + timestamp: DateTime
    }
    
    class DNAVerificado <<Domain Event>> {
        + verificacionId: UUID
        + nacimientoId: UUID
        + resultado: ResultadoDNA
        + timestamp: DateTime
    }
    
    class ValidacionManualRequerida <<Domain Event>> {
        + validacionId: UUID
        + nacimientoId: UUID
        + ticketId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class CertificadoTemporalEmitido <<Domain Event>> {
        + certificadoId: UUID
        + nacimientoId: UUID
        + fechaExpiracion: DateTime
        + timestamp: DateTime
    }
    
    interface NacimientoRepository <<Port>> {
        + save(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Nacimiento, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<Nacimiento[], Error>>
        + findByUeln(ueln: UELNProvisional): Promise<Result<Nacimiento, Error>>
        + findByCodigoCaso(codigo: CodigoCaso): Promise<Result<Nacimiento, Error>>
    }
    
    interface CertificadoRepository <<Port>> {
        + save(certificado: CertificadoNacimiento): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<CertificadoNacimiento, Error>>
        + findByNacimientoId(nacimientoId: UUID): Promise<Result<CertificadoNacimiento[], Error>>
    }
    
    interface ValidacionGenealogicaRepository <<Port>> {
        + save(validacion: ValidacionGenealogica): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<ValidacionGenealogica, Error>>
        + findByNacimientoId(nacimientoId: UUID): Promise<Result<ValidacionGenealogica, Error>>
    }
    
    interface VerificacionDNARepository <<Port>> {
        + save(verificacion: VerificacionDNA): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<VerificacionDNA, Error>>
        + findByNacimientoId(nacimientoId: UUID): Promise<Result<VerificacionDNA, Error>>
    }
    
    interface IStudBookValidator <<Port>> {
        + validarGenealogia(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>
        + checkPurezaRaza(madre: Equino, padre: Equino, potro: Equino): Promise<Result<boolean, Error>>
        + checkLineasSangre(madre: Equino, padre: Equino): Promise<Result<JSONB, Error>>
    }
    
    interface IDNAVerificationService <<Port>> {
        + requestVerification(nacimiento: Nacimiento, veterinarioDID: DID, consentimiento: Consentimiento): Promise<Result<VerificacionDNA, Error>>
        + processResult(verificacionId: UUID, resultado: ResultadoDNA): Promise<Result<void, Error>>
    }
}

package "📦 Application Layer" {
    
    class NacimientoRegistrationCoordinator {
        - equinoRepo: EquinoRepository
        - nacimientoRepo: NacimientoRepository
        - certificadoRepo: CertificadoRepository
        - validacionRepo: ValidacionGenealogicaRepository
        - verificacionDNARepo: VerificacionDNARepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - parentVal: ParentValidator
        - compatVal: CompatibilityValidator
        - uelnGen: UELNGenerator
        - codigoGen: CodigoCasoGenerator
        - studBookVal: StudBookValidator
        - dnaVerif: DNAVerificationService
        - certIssuer: CertificateIssuer
        - genealogySvc: GenealogyService
        - uma05Int: UMA05Integration
        - uma11Int: UMA11Integration
        - fallbackMgr: FallbackManager
        - auditMgr: AuditTrailManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealMgr: SealingManager
        - stakeholderNotif: StakeholderNotifier
        - uow: UnitOfWork
        + registrarNacimiento(command: RegistrarNacimientoCommand, actor: ActorContext): Promise<Result<NacimientoResponse, Error>>
        + emitirCertificado(nacimientoId: UUID, actor: ActorContext): Promise<Result<CertificadoResponse, Error>>
        + validarGenealogia(nacimientoId: UUID, actor: ActorContext): Promise<Result<ValidacionResponse, Error>>
        + verificarDNA(nacimientoId: UUID, command: VerificarDNACommand, actor: ActorContext): Promise<Result<VerificacionResponse, Error>>
        + consultarNacimiento(nacimientoId: UUID, actor: ActorContext): Promise<Result<NacimientoResponse, Error>>
        + listarNacimientos(filtros: FiltrosNacimiento, actor: ActorContext): Promise<Result<Nacimiento[], Error>>
        + consultarAuditTrail(nacimientoId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>
    }
    
    class StudBookValidator {
        - studBookClient: StudBookClient
        - circuitBreaker: CircuitBreaker
        - fallbackMgr: FallbackManager
        + validarGenealogia(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>
        + checkPurezaRaza(madre: Equino, padre: Equino, potro: Equino): Promise<Result<boolean, Error>>
        + checkLineasSangre(madre: Equino, padre: Equino): Promise<Result<JSONB, Error>>
        + createManualValidationTicket(nacimiento: Nacimiento, reason: string): Promise<Result<UUID, Error>>
        - callStudBookAPI(nacimiento: Nacimiento): Promise<Result<StudBookResponse, Error>>
        - handleFallback(nacimiento: Nacimiento, error: Error): Promise<Result<ValidacionGenealogica, Error>>
    }
    
    class DNAVerificationService {
        - dnaLabClient: DNALabClient
        - dnaEnc: DNADataEncryption
        - zkpGen: ZKPGenerator
        - consentVal: ConsentValidator
        - dnaResultVal: DNAResultValidator
        + requestVerification(nacimiento: Nacimiento, veterinarioDID: DID, consentimiento: Consentimiento): Promise<Result<VerificacionDNA, Error>>
        + processResult(verificacionId: UUID, resultado: ResultadoDNA): Promise<Result<void, Error>>
        + encryptDNAData(data: JSONB): Promise<Result<JSONB, Error>>
        + generateZKPProof(data: JSONB): Promise<Result<JSONB, Error>>
        + validateConsent(consentimiento: Consentimiento): Promise<Result<boolean, Error>>
        - sendToLab(nacimiento: Nacimiento, muestras: MuestrasDNA): Promise<Result<void, Error>>
        - receiveResultFromLab(labId: UUID): Promise<Result<ResultadoDNA, Error>>
    }
    
    class CertificateIssuer {
        - sealMgr: SealingManager
        - fallbackMgr: FallbackManager
        + issueCertificate(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>
        + issueTemporaryCertificate(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>
        + sealCertificate(certificado: CertificadoNacimiento): Promise<Result<LTVArchive, Error>>
        + storeInWORM(archive: LTVArchive): Promise<Result<string, Error>>
        + scheduleRetryJob(certificadoId: UUID): Promise<Result<void, Error>>
        - generateCertificateContent(nacimiento: Nacimiento): Promise<Result<JSONB, Error>>
        - signWithPQC(content: JSONB): Promise<Result<FirmaHibrida, Error>>
    }
    
    class GenealogyService {
        - uma11Client: UMA11Client
        + registerGenealogy(nacimiento: Nacimiento): Promise<Result<Genealogia, Error>>
        + validateWithUMA11(genealogia: Genealogia): Promise<Result<void, Error>>
    }
    
    class UMA05Integration {
        - uma05Client: UMA05Client
        + detectDuplicates(nacimiento: Nacimiento): Promise<Result<boolean, Error>>
        + notifyUMA05(nacimiento: Nacimiento): Promise<Result<void, Error>>
    }
    
    class UMA11Integration {
        - uma11Client: UMA11Client
        + registerInUMA11(genealogia: Genealogia): Promise<Result<void, Error>>
        + notifyUMA11(nacimiento: Nacimiento): Promise<Result<void, Error>>
    }
    
    class FallbackManager {
        - jobSvc: JobSchedulerService
        - studBookVal: StudBookValidator
        - notifSvc: NotificationService
        - certIssuer: CertificateIssuer
        + handleStudBookFallback(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>
        + handleSENASAFallback(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + handleKIZUSHIFallback(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>
        + scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>
        + createManualValidationTicket(nacimiento: Nacimiento, reason: string): Promise<Result<UUID, Error>>
        - notifyFallbackActivation(fallbackType: string, data: JSONB): Promise<Result<void, Error>>
        - logFallbackInAuditTrail(fallbackType: string, data: JSONB): Promise<Result<void, Error>>
    }
    
    class NotificationService {
        - senasaClient: SENASAClient
        - studBookClient: StudBookClient
        + notifySENASA(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + notifyStudBooks(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + scheduleDeferredNotification(nacimiento: Nacimiento): Promise<Result<void, Error>>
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
        - nacimientoRepo: NacimientoRepository
        - certificadoRepo: CertificadoRepository
        - validacionRepo: ValidacionGenealogicaRepository
        - verificacionDNARepo: VerificacionDNARepository
        - genealogiaRepo: GenealogiaRepository
        - uow: UnitOfWork
        + persistData(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + persistCertificado(certificado: CertificadoNacimiento): Promise<Result<void, Error>>
        + persistValidacion(validacion: ValidacionGenealogica): Promise<Result<void, Error>>
        + persistVerificacionDNA(verificacion: VerificacionDNA): Promise<Result<void, Error>>
        + persistGenealogia(genealogia: Genealogia): Promise<Result<void, Error>>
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
        + notifyStakeholders(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + notifySENASA(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + notifyStudBooks(nacimiento: Nacimiento): Promise<Result<void, Error>>
    }
    
    class PhotoEncryptionService {
        - encryptionKey: string
        + encryptPhoto(foto: Foto): Promise<Result<Foto, Error>>
        + decryptPhoto(foto: Foto): Promise<Result<Foto, Error>>
    }
    
    class DNADataEncryption {
        - encryptionKey: string
        + encryptDNAData(data: JSONB): Promise<Result<JSONB, Error>>
        + decryptDNAData(data: JSONB): Promise<Result<JSONB, Error>>
    }
    
    class JobSchedulerService {
        - scheduler: BullScheduler
        + scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>
        + scheduleRecurringJob(jobType: string, cron: string, data: JSONB): Promise<Result<void, Error>>
        + cancelJob(jobId: string): Promise<Result<void, Error>>
    }
    
    class ConsentValidator {
        - consentRepo: ConsentRepository
        + validateConsent(consentimiento: Consentimiento): Promise<Result<boolean, Error>>
        + recordConsent(actorDID: DID, tipo: string): Promise<Result<void, Error>>
    }
    
    class ZKPGenerator {
        - circomCompiler: CircomCompiler
        - snarkjs: SnarkJS
        + generateZKPProof(data: JSONB): Promise<Result<JSONB, Error>>
        + verifyZKPProof(proof: JSONB): Promise<Result<boolean, Error>>
    }
    
    class NacimientoFactory {
        + static create(equinoId: UUID, madreId: UUID, padreId: UUID, datos: DatosNacimiento): Result<Nacimiento, Error>
    }
    
    class CertificadoFactory {
        + static create(nacimientoId: UUID, equinoId: UUID, tipo: EstadoCertificado): Result<CertificadoNacimiento, Error>
    }
    
    class NacimientoValidoSpecification {
        + isSatisfiedBy(nacimiento: Nacimiento): boolean
    }
    
    class PadresCompatiblesSpecification {
        + isSatisfiedBy(madre: Equino, padre: Equino): boolean
    }
    
    class GenealogiaConsistenteSpecification {
        + isSatisfiedBy(genealogia: Genealogia): boolean
    }
    
    class DNACertificadoSpecification {
        + isSatisfiedBy(verificacion: VerificacionDNA): boolean
    }
    
    class RegistrarNacimientoCommand <<DTO>> {
        + equinoId: UUID
        + madreId: UUID
        + padreId: UUID
        + fechaNacimiento: Date
        + lugarNacimiento: string
        + sexo: SexoEnum
        + raza: string
        + colorCapa?: string
        + caracteristicasDistintivas?: string
        + fotos?: Foto[]
    }
    
    class EmitirCertificadoCommand <<DTO>> {
        + nacimientoId: UUID
        + tipo: EstadoCertificado
    }
    
    class VerificarDNACommand <<DTO>> {
        + nacimientoId: UUID
        + laboratorioId: UUID
        + veterinarioDID: DID
        + consentimiento: Consentimiento
    }
    
    class NacimientoResponse <<DTO>> {
        + id: UUID
        + equinoId: UUID
        + madreId: UUID
        + padreId: UUID
        + fechaNacimiento: Date
        + lugarNacimiento: string
        + sexo: SexoEnum
        + raza: string
        + uelnProvisional: string
        + codigoCaso: string
        + estado: EstadoNacimiento
        + certificado?: CertificadoResponse
        + validacionGenealogica?: ValidacionResponse
        + verificacionDNA?: VerificacionResponse
    }
}

package "🖥️ Interface Layer" {
    
    class NacimientoController {
        - coordinator: NacimientoRegistrationCoordinator
        + post(body: RegistrarNacimientoDTO, headers: RequestHeaders): Promise<Response>
        + get(id: UUID, headers: RequestHeaders): Promise<Response>
        + list(queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + postCertificado(id: UUID, body: EmitirCertificadoDTO, headers: RequestHeaders): Promise<Response>
        + postDNA(id: UUID, body: VerificarDNADTO, headers: RequestHeaders): Promise<Response>
        + postValidarGenealogia(id: UUID, headers: RequestHeaders): Promise<Response>
        + getAuditTrail(id: UUID, queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
    }
    
    class RegistrarNacimientoDTO {
        + equino_id: string
        + madre_id: string
        + padre_id: string
        + fecha_nacimiento: string
        + lugar_nacimiento: string
        + sexo: string
        + raza: string
        + color_capa?: string
        + caracteristicas_distintivas?: string
        + fotos?: object[]
    }
    
    class EmitirCertificadoDTO {
        + tipo: string
    }
    
    class VerificarDNADTO {
        + laboratorio_id: string
        + veterinario_did: string
        + consentimiento: object
    }
}

package "⚙️ Infrastructure Layer" {
    
    class PostgreSQLNacimientoRepository {
        - connection: Pool
        + save(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Nacimiento, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<Nacimiento[], Error>>
        + findByUeln(ueln: UELNProvisional): Promise<Result<Nacimiento, Error>>
        + findByCodigoCaso(codigo: CodigoCaso): Promise<Result<Nacimiento, Error>>
    }
    
    class PostgreSQLCertificadoRepository {
        - connection: Pool
        + save(certificado: CertificadoNacimiento): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<CertificadoNacimiento, Error>>
        + findByNacimientoId(nacimientoId: UUID): Promise<Result<CertificadoNacimiento[], Error>>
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
    
    class StudBookClient {
        - httpClient: HttpClient
        + validarGenealogia(nacimiento: Nacimiento): Promise<Result<StudBookResponse, Error>>
        + notifyRegistro(nacimiento: Nacimiento): Promise<Result<void, Error>>
    }
    
    class SENASAClient {
        - httpClient: HttpClient
        + notifyNacimiento(nacimiento: Nacimiento): Promise<Result<void, Error>>
    }
    
    class DNALabClient {
        - httpClient: HttpClient
        + processSamples(muestras: MuestrasDNA): Promise<Result<JobId, Error>>
        + receiveResult(jobId: JobId): Promise<Result<ResultadoDNA, Error>>
    }
    
    class UMA05Client {
        - httpClient: HttpClient
        + detectarDuplicados(nacimiento: Nacimiento): Promise<Result<DeteccionResponse, Error>>
    }
    
    class UMA11Client {
        - httpClient: HttpClient
        + registrarGenealogia(genealogia: Genealogia): Promise<Result<void, Error>>
    }
}

' Relaciones de dominio
Equino "1" *-- "0..*" Nacimiento : "registra"
Equino "1" *-- "0..*" CertificadoNacimiento : "emite"
Equino "1" *-- "0..*" ValidacionGenealogica : "valida"
Equino "1" *-- "0..*" VerificacionDNA : "verifica"
Equino "1" *-- "0..*" Genealogia : "registra genealogía"

Nacimiento "1" -- "1" UELNProvisional : "tiene"
Nacimiento "1" -- "1" CodigoCaso : "tiene"
Nacimiento "1" -- "1" FechaNacimiento : "tiene"
Nacimiento "1" -- "1" LugarNacimiento : "tiene"
Nacimiento "1" -- "1" Sexo : "tiene"
Nacimiento "1" -- "1" Raza : "tiene"
Nacimiento "0..1" -- "0..1" ColorCapa : "tiene"
Nacimiento "0..1" -- "0..*" Foto : "tiene"

CertificadoNacimiento "1" -- "1" FirmaHibrida : "firmado con"

ValidacionGenealogica "1" -- "1" AuditEntry : "firmado con"

VerificacionDNA "0..1" -- "0..1" ResultadoDNA : "tiene"
VerificacionDNA "1" -- "1" AuditEntry : "firmado con"

Genealogia "1" -- "1" Equino : "hijo"
Genealogia "1" -- "1" Equino : "madre"
Genealogia "1" -- "1" Equino : "padre"

Equino ..> NacimientoRegistrado : "emite"
Equino ..> CertificadoEmitido : "emite"
Equino ..> GenealogiaValidada : "emite"
Equino ..> DNAVerificado : "emite"
Equino ..> ValidacionManualRequerida : "emite"
Equino ..> CertificadoTemporalEmitido : "emite"

' Relaciones de aplicación
NacimientoRegistrationCoordinator --> AuthenticationValidator
NacimientoRegistrationCoordinator --> AuthorizationValidator
NacimientoRegistrationCoordinator --> ParentValidator
NacimientoRegistrationCoordinator --> CompatibilityValidator
NacimientoRegistrationCoordinator --> UELNGenerator
NacimientoRegistrationCoordinator --> CodigoCasoGenerator
NacimientoRegistrationCoordinator --> StudBookValidator
NacimientoRegistrationCoordinator --> DNAVerificationService
NacimientoRegistrationCoordinator --> CertificateIssuer
NacimientoRegistrationCoordinator --> GenealogyService
NacimientoRegistrationCoordinator --> UMA05Integration
NacimientoRegistrationCoordinator --> UMA11Integration
NacimientoRegistrationCoordinator --> FallbackManager
NacimientoRegistrationCoordinator --> AuditTrailManager
NacimientoRegistrationCoordinator --> PersistenceManager
NacimientoRegistrationCoordinator --> EventPublisher
NacimientoRegistrationCoordinator --> SealingManager
NacimientoRegistrationCoordinator --> StakeholderNotifier

StudBookValidator --> FallbackManager
DNAVerificationService --> DNADataEncryption
DNAVerificationService --> ZKPGenerator
DNAVerificationService --> ConsentValidator
CertificateIssuer --> FallbackManager
GenealogyService --> UMA11Integration
UMA05Integration --> UMA05Client
UMA11Integration --> UMA11Client
FallbackManager --> JobSchedulerService
NotificationService --> SENASAClient
NotificationService --> StudBookClient

' Relaciones de interfaz
NacimientoController --> NacimientoRegistrationCoordinator
NacimientoController --> RegistrarNacimientoDTO
NacimientoController --> EmitirCertificadoDTO
NacimientoController --> VerificarDNADTO

' Relaciones de infraestructura
PostgreSQLNacimientoRepository ..|> NacimientoRepository
PostgreSQLCertificadoRepository ..|> CertificadoRepository
KafkaEventPublisher ..|> EventPublisher
StudBookValidator --> StudBookClient
DNAVerificationService --> DNALabClient
CertificateIssuer --> KIZUSHIClient
NotificationService --> SENASAClient
NotificationService --> StudBookClient
StakeholderNotifier --> NOTIFYClient

note right of Equino
  **Aggregate Root:**
  - Controla registro
  - Valida padres
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-05/11
end note

note right of Nacimiento
  **Entidad Principal:**
  - Información básica
  - Vinculación padres
  - UELN provisional
  - Código de caso
end note

note right of CertificadoNacimiento
  **Certificado Legal:**
  - Validez legal
  - Firma PQC + LTV
  - Información genealógica
  - Almacenado en WORM
end note

note right of VerificacionDNA
  **Verificación DNA:**
  - Opcional
  - GDPR Art. 9 compliance
  - Cifrado AES-256-GCM
  - ZKP proof
end note

note right of NacimientoRegistrationCoordinator
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de registro de nacimiento
  con información genealógica
end note

note right of StudBookValidator
  **Validación Genealógica:**
  - Consulta stud books oficiales
  - Verifica pureza de raza
  - Valida líneas de sangre
  - Fallback a validación manual
end note

note right of DNAVerificationService
  **Verificación DNA:**
  - Opcional pero recomendada
  - Confirma parentesco biológico
  - GDPR Art. 9 compliance
  - Cifrado + ZKP
end note

note right of CertificateIssuer
  **Emisión de Certificado:**
  - Validez legal
  - Firma PQC + LTV
  - Almacenado en KIZUSHI WORM
  - Fallback a temporal
end note

note right of FallbackManager
  **Gestor de Fallbacks:**
  - Validación manual (stud books)
  - Notificación diferida (SENASA)
  - Certificado temporal (KIZUSHI)
end note

@enduml
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Equino |
| **Domain** | Entity | 6 | Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia, Equino |
| **Domain** | Value Object | 10 | UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA |
| **Domain** | Domain Event | 6 | NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido |
| **Domain** | Repository Port | 4 | NacimientoRepository, CertificadoRepository, ValidacionGenealogicaRepository, VerificacionDNARepository |
| **Domain** | Other Ports | 2 | IStudBookValidator, IDNAVerificationService |
| **Application** | Coordinator | 1 | NacimientoRegistrationCoordinator |
| **Application** | Validators | 5 | AuthenticationValidator, AuthorizationValidator, ParentValidator, CompatibilityValidator, ConsentValidator |
| **Application** | Generators | 3 | UELNGenerator, CodigoCasoGenerator, ZKPGenerator |
| **Application** | Services | 10 | StudBookValidator, DNAVerificationService, DNAResultValidator, CertificateIssuer, GenealogyService, UMA05Integration, UMA11Integration, FallbackManager, NotificationService, PhotoEncryptionService, DNADataEncryption, JobSchedulerService |
| **Application** | Managers | 3 | AuditTrailManager, PersistenceManager, SealingManager |
| **Application** | Publishers | 2 | EventPublisher, StakeholderNotifier |
| **Application** | Factories | 2 | NacimientoFactory, CertificadoFactory |
| **Application** | Specifications | 4 | NacimientoValido, PadresCompatibles, GenealogiaConsistente, DNACertificado |
| **Application** | DTOs | 4 | RegistrarNacimientoCommand, EmitirCertificadoCommand, VerificarDNACommand, NacimientoResponse |
| **Interface** | Controller | 1 | NacimientoController |
| **Interface** | DTOs | 3 | RegistrarNacimientoDTO, EmitirCertificadoDTO, VerificarDNADTO |
| **Infrastructure** | Repository Adapters | 2 | PostgreSQLNacimientoRepository, PostgreSQLCertificadoRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 8 | StudBookClient, SENASAClient, DNALabClient, UMA05Client, UMA11Client, KIZUSHIClient, SHUGOClient, HITOClient, NOTIFYClient |
| **TOTAL** | — | **~90** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Equino (con registro de nacimiento)

```typescript
// domain/entities/equino.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { DIDDefinitivo } from '../value-objects/did-definitivo.vo';
import { EstadoVital } from '../value-objects/estado-vital.vo';
import { Identificador } from './identificador.entity';
import { Nacimiento } from './nacimiento.entity';
import { CertificadoNacimiento } from './certificado-nacimiento.entity';
import { ValidacionGenealogica } from './validacion-genealogica.entity';
import { VerificacionDNA } from './verificacion-dna.entity';
import { Genealogia } from './genealogia.entity';
import { DatosNacimiento } from '../dtos/datos-nacimiento.dto';
import { ResultadoDNA } from '../value-objects/resultado-dna.vo';
import { NacimientoRegistrado } from '../events/nacimiento-registrado.event';
import { CertificadoEmitido } from '../events/certificado-emitido.event';
import { GenealogiaValidada } from '../events/genealogia-validada.event';
import { DNAVerificado } from '../events/dna-verificado.event';
import { ValidacionManualRequerida } from '../events/validacion-manual-requerida.event';
import { CertificadoTemporalEmitido } from '../events/certificado-temporal-emitido.event';

export class Equino extends AggregateRoot {
  private constructor(props: EquinoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>> {
    const equinoResult = await repo.findById(id);
    if (equinoResult.isFailure) return Result.fail(equinoResult.error);
    
    const equino = equinoResult.value;
    
    // INV-UC06-012: Tenant isolation
    // (Se valida a nivel de aplicación)
    
    return Result.ok(equino);
  }
  
  public registrarNacimiento(datos: DatosNacimiento): Result<Nacimiento, Error> {
    // INV-UC06-001: Fecha de nacimiento válida
    if (!datos.fechaNacimiento.validar()) {
      return Result.fail(new FechaNacimientoInvalidaError(datos.fechaNacimiento.fecha));
    }
    
    // Crear nacimiento
    const nacimientoResult = Nacimiento.crear(this.id, datos.madreId, datos.padreId, datos);
    if (nacimientoResult.isFailure) return Result.fail(nacimientoResult.error);
    
    const nacimiento = nacimientoResult.value;
    
    // Agregar a la lista de nacimientos
    this.nacimientos.push(nacimiento);
    this.version += 1;
    this.updatedAt = new Date();
    
    // Emitir evento
    this.addEvent(new NacimientoRegistrado({
      nacimientoId: nacimiento.id,
      equinoId: this.id,
      madreId: datos.madreId,
      padreId: datos.padreId,
      uelnProvisional: nacimiento.uelnProvisional,
      codigoCaso: nacimiento.codigoCaso,
      timestamp: new Date(),
    }));
    
    return Result.ok(nacimiento);
  }
  
  public emitirCertificado(nacimientoId: UUID): Result<CertificadoNacimiento, Error> {
    const nacimiento = this.nacimientos.find(n => n.id === nacimientoId);
    if (!nacimiento) {
      return Result.fail(new NacimientoNoEncontradoError(nacimientoId));
    }
    
    // INV-UC06-017: Validación genealógica completa
    if (!nacimiento.validacionGenealogica) {
      return Result.fail(new ValidacionGenealogicaRequeridaError(nacimientoId));
    }
    
    const certificadoResult = CertificadoNacimiento.crear(nacimientoId, this.id, EstadoCertificado.Permanente);
    if (certificadoResult.isFailure) return Result.fail(certificadoResult.error);
    
    this.certificados.push(certificadoResult.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new CertificadoEmitido({
      certificadoId: certificadoResult.value.id,
      nacimientoId: nacimientoId,
      tipo: certificadoResult.value.tipo,
      fechaEmision: certificadoResult.value.fechaEmision,
      timestamp: new Date(),
    }));
    
    return Result.ok(certificadoResult.value);
  }
  
  public validarGenealogia(nacimientoId: UUID): Result<ValidacionGenealogica, Error> {
    const nacimiento = this.nacimientos.find(n => n.id === nacimientoId);
    if (!nacimiento) {
      return Result.fail(new NacimientoNoEncontradoError(nacimientoId));
    }
    
    const validacionResult = ValidacionGenealogica.crear(nacimientoId, null);
    if (validacionResult.isFailure) return Result.fail(validacionResult.error);
    
    this.validacionesGenealogicas.push(validacionResult.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(validacionResult.value);
  }
  
  public verificarDNA(nacimientoId: UUID, resultado: ResultadoDNA): Result<VerificacionDNA, Error> {
    const nacimiento = this.nacimientos.find(n => n.id === nacimientoId);
    if (!nacimiento) {
      return Result.fail(new NacimientoNoEncontradoError(nacimientoId));
    }
    
    // INV-UC06-009: DNA results cifrados
    if (!resultado.validar()) {
      return Result.fail(new ResultadoDNAInvalidoError());
    }
    
    const verificacionResult = VerificacionDNA.crear(nacimientoId, resultado.laboratorioId, resultado.veterinarioDID);
    if (verificacionResult.isFailure) return Result.fail(verificacionResult.error);
    
    verificacionResult.value.registrarResultado(resultado);
    
    this.verificacionesDNA.push(verificacionResult.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new DNAVerificado({
      verificacionId: verificacionResult.value.id,
      nacimientoId: nacimientoId,
      resultado: resultado,
      timestamp: new Date(),
    }));
    
    return Result.ok(verificacionResult.value);
  }
  
  public registrarGenealogia(nacimientoId: UUID): Result<Genealogia, Error> {
    const nacimiento = this.nacimientos.find(n => n.id === nacimientoId);
    if (!nacimiento) {
      return Result.fail(new NacimientoNoEncontradoError(nacimientoId));
    }
    
    const genealogiaResult = Genealogia.crear(nacimientoId, this.id, nacimiento.madreId, nacimiento.padreId);
    if (genealogiaResult.isFailure) return Result.fail(genealogiaResult.error);
    
    this.genealogias.push(genealogiaResult.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new GenealogiaValidada({
      validacionId: genealogiaResult.value.id,
      nacimientoId: nacimientoId,
      studBookId: null,
      purezaRaza: true,
      timestamp: new Date(),
    }));
    
    return Result.ok(genealogiaResult.value);
  }
  
  private validateInvariants(): void {
    // INV-UC06-007: Audit trail completo
    // Se valida a nivel de aplicación
    
    // INV-UC06-008: Eventos sellados
    // Se valida a nivel de aplicación
    
    // INV-UC06-012: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
  }
}
```

### 6.2. Entity: Nacimiento

```typescript
// domain/entities/nacimiento.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { UELNProvisional } from '../value-objects/ueln-provisional.vo';
import { CodigoCaso } from '../value-objects/codigo-caso.vo';
import { FechaNacimiento } from '../value-objects/fecha-nacimiento.vo';
import { LugarNacimiento } from '../value-objects/lugar-nacimiento.vo';
import { Sexo } from '../value-objects/sexo.vo';
import { Raza } from '../value-objects/raza.vo';
import { ColorCapa } from '../value-objects/color-capa.vo';
import { CaracteristicasDistintivas } from '../value-objects/caracteristicas-distintivas.vo';
import { Foto } from '../value-objects/foto.vo';
import { EstadoNacimiento } from '../value-objects/estado-nacimiento.enum';

export class Nacimiento extends Entity {
  private constructor(props: NacimientoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    equinoId: UUID,
    madreId: UUID,
    padreId: UUID,
    datos: DatosNacimiento
  ): Result<Nacimiento, Error> {
    // INV-NAC-001: Equinos diferentes
    if (equinoId === madreId || equinoId === padreId || madreId === padreId) {
      return Result.fail(new EquinosIgualesError());
    }
    
    // INV-NAC-003: Fecha válida
    if (!datos.fechaNacimiento.validar()) {
      return Result.fail(new FechaNacimientoInvalidaError(datos.fechaNacimiento.fecha));
    }
    
    // Generar UELN provisional
    const uelnResult = UELNProvisional.crear(datos.pais, datos.anio, datos.secuencia);
    if (uelnResult.isFailure) return Result.fail(uelnResult.error);
    
    // Generar código de caso
    const codigoResult = CodigoCaso.crear(datos.anio, datos.secuenciaCaso);
    if (codigoResult.isFailure) return Result.fail(codigoResult.error);
    
    const nacimiento = new Nacimiento({
      id: uuidv4(),
      equinoId,
      madreId,
      padreId,
      fechaNacimiento: datos.fechaNacimiento,
      lugarNacimiento: datos.lugarNacimiento,
      sexo: datos.sexo,
      raza: datos.raza,
      colorCapa: datos.colorCapa || null,
      caracteristicasDistintivas: datos.caracteristicasDistintivas || null,
      fotos: datos.fotos || [],
      uelnProvisional: uelnResult.value,
      codigoCaso: codigoResult.value,
      estado: EstadoNacimiento.Registrado,
      tenantId: datos.tenantId,
      version: 1,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(nacimiento);
  }
  
  public actualizarEstado(nuevoEstado: EstadoNacimiento): Result<void, Error> {
    // Validar transición de estado
    if (!this.esTransicionValida(nuevoEstado)) {
      return Result.fail(new TransicionEstadoInvalidaError(this.estado, nuevoEstado));
    }
    
    this.estado = nuevoEstado;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esValido(): boolean {
    return this.fechaNacimiento.validar() &&
           this.uelnProvisional.validar() &&
           this.codigoCaso.validar() &&
           this.sexo.validar() &&
           this.raza.validar();
  }
  
  public tienePadresVerificados(): boolean {
    // Se valida a nivel de aplicación
    return true;
  }
  
  private esTransicionValida(nuevoEstado: EstadoNacimiento): boolean {
    const transicionesValidas: Record<EstadoNacimiento, EstadoNacimiento[]> = {
      [EstadoNacimiento.Registrado]: [EstadoNacimiento.PendienteValidacion, EstadoNacimiento.DuplicadoDetectado],
      [EstadoNacimiento.PendienteValidacion]: [EstadoNacimiento.Validado, EstadoNacimiento.PendienteManual],
      [EstadoNacimiento.PendienteManual]: [EstadoNacimiento.Validado, EstadoNacimiento.Rechazado],
      [EstadoNacimiento.Validado]: [EstadoNacimiento.ConDNA, EstadoNacimiento.SinDNA],
      [EstadoNacimiento.ConDNA]: [EstadoNacimiento.Cancelado],
      [EstadoNacimiento.SinDNA]: [EstadoNacimiento.Cancelado],
      [EstadoNacimiento.DuplicadoDetectado]: [EstadoNacimiento.Cancelado],
      [EstadoNacimiento.Rechazado]: [EstadoNacimiento.Cancelado],
      [EstadoNacimiento.Cancelado]: [],
    };
    
    return transicionesValidas[this.estado]?.includes(nuevoEstado) || false;
  }
  
  private validateInvariants(): void {
    // INV-NAC-001: Equinos diferentes
    if (this.equinoId === this.madreId || this.equinoId === this.padreId || this.madreId === this.padreId) {
      throw new InvarianteVioladoError(`Equinos deben ser diferentes`);
    }
    
    // INV-NAC-003: Fecha válida
    if (!this.fechaNacimiento.validar()) {
      throw new InvarianteVioladoError(`Fecha de nacimiento inválida: ${this.fechaNacimiento.fecha}`);
    }
    
    // INV-NAC-004: UELN único
    // Se valida a nivel de aplicación
    
    // INV-NAC-005: Código único
    // Se valida a nivel de aplicación
    
    // INV-NAC-006: Razas compatibles
    // Se valida a nivel de aplicación
  }
}
```

### 6.3. Entity: CertificadoNacimiento

```typescript
// domain/entities/certificado-nacimiento.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { FirmaHibrida } from '../value-objects/firma-hibrida.vo';
import { EstadoCertificado } from '../value-objects/estado-certificado.enum';

export class CertificadoNacimiento extends Entity {
  private constructor(props: CertificadoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nacimientoId: UUID,
    equinoId: UUID,
    tipo: EstadoCertificado
  ): Result<CertificadoNacimiento, Error> {
    const certificado = new CertificadoNacimiento({
      id: uuidv4(),
      nacimientoId,
      equinoId,
      tipo,
      fechaEmision: new Date(),
      fechaExpiracion: tipo === EstadoCertificado.Temporal ? new Date(Date.now() + 30 * 24 * 60 * 60 * 1000) : null,
      contenido: {},
      firmaPQC: null,
      ltvArchiveRef: null,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(certificado);
  }
  
  public sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error> {
    // INV-CERT-001: Firma PQC válida
    if (!firma.valida()) {
      return Result.fail(new FirmaPQCInvalidaError());
    }
    
    this.firmaPQC = firma;
    this.ltvArchiveRef = ltvRef;
    
    if (this.tipo === EstadoCertificado.Temporal) {
      this.tipo = EstadoCertificado.Permanente;
      this.fechaExpiracion = null;
    }
    
    return Result.ok(undefined);
  }
  
  public esTemporal(): boolean {
    return this.tipo === EstadoCertificado.Temporal;
  }
  
  public esPermanente(): boolean {
    return this.tipo === EstadoCertificado.Permanente;
  }
  
  public estaVigente(): boolean {
    if (this.esPermanente()) return true;
    if (this.esTemporal()) {
      return this.fechaExpiracion && this.fechaExpiracion > new Date();
    }
    return false;
  }
  
  private validateInvariants(): void {
    // INV-CERT-003: Temporal con expiración
    if (this.tipo === EstadoCertificado.Temporal && !this.fechaExpiracion) {
      throw new InvarianteVioladoError(`Certificado temporal debe tener fecha de expiración`);
    }
    
    // INV-CERT-004: Temporal <= 30 días
    if (this.esTemporal() && this.fechaExpiracion) {
      const diasValidez = (this.fechaExpiracion.getTime() - this.fechaEmision.getTime()) / (1000 * 60 * 60 * 24);
      if (diasValidez > 30) {
        throw new InvarianteVioladoError(`Certificado temporal no puede tener validez > 30 días, recibido: ${diasValidez}`);
      }
    }
    
    // INV-CERT-005: Permanente sin expiración
    if (this.esPermanente() && this.fechaExpiracion) {
      throw new InvarianteVioladoError(`Certificado permanente no debe tener fecha de expiración`);
    }
  }
}
```

### 6.4. Entity: ValidacionGenealogica

```typescript
// domain/entities/validacion-genealogica.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { AuditEntry } from '../value-objects/audit-entry.vo';
import { EstadoValidacionGenealogica } from '../value-objects/estado-validacion-genealogica.enum';
import { TipoValidacionGenealogica } from '../value-objects/tipo-validacion-genealogica.enum';

export class ValidacionGenealogica extends Entity {
  private constructor(props: ValidacionProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nacimientoId: UUID,
    studBookId: UUID | null
  ): Result<ValidacionGenealogica, Error> {
    const validacion = new ValidacionGenealogica({
      id: uuidv4(),
      nacimientoId,
      studBookId,
      tipoValidacion: studBookId ? TipoValidacionGenealogica.Automatica : TipoValidacionGenealogica.Manual,
      estado: EstadoValidacionGenealogica.Pendiente,
      purezaRaza: null,
      lineasSangre: null,
      ticketValidacionManual: null,
      fechaValidacion: null,
      auditEntry: null,
      tenantId: uuidv4(),
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(validacion);
  }
  
  public validarConStudBook(studBook: StudBook): Result<void, Error> {
    if (this.estado !== EstadoValidacionGenealogica.Pendiente) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoValidacionGenealogica.Pendiente));
    }
    
    this.estado = EstadoValidacionGenealogica.EnProceso;
    this.studBookId = studBook.id;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public marcarPendienteManual(): Result<void, Error> {
    this.estado = EstadoValidacionGenealogica.PendienteManual;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public completarValidacion(pureza: boolean, lineas: JSONB): Result<void, Error> {
    if (this.estado !== EstadoValidacionGenealogica.EnProceso && 
        this.estado !== EstadoValidacionGenealogica.PendienteManual) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoValidacionGenealogica.Validada));
    }
    
    this.purezaRaza = pureza;
    this.lineasSangre = lineas;
    this.fechaValidacion = new Date();
    this.estado = pureza ? EstadoValidacionGenealogica.Validada : EstadoValidacionGenealogica.Rechazada;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esValida(): boolean {
    return this.estado === EstadoValidacionGenealogica.Validada && this.purezaRaza === true;
  }
  
  private validateInvariants(): void {
    // INV-VAL-001: Ticket si pendiente manual
    if (this.estado === EstadoValidacionGenealogica.PendienteManual && !this.ticketValidacionManual) {
      throw new InvarianteVioladoError(`Validación pendiente manual debe tener ticket`);
    }
    
    // INV-VAL-002: Fecha si validada
    if (this.estado === EstadoValidacionGenealogica.Validada && !this.fechaValidacion) {
      throw new InvarianteVioladoError(`Validación validada debe tener fecha`);
    }
    
    // INV-VAL-003: Pureza si validada
    if (this.estado === EstadoValidacionGenealogica.Validada && this.purezaRaza === null) {
      throw new InvarianteVioladoError(`Validación validada debe tener pureza definida`);
    }
    
    // INV-VAL-004: Audit trail firmado
    // Se valida a nivel de aplicación
  }
}
```

### 6.5. Entity: VerificacionDNA

```typescript
// domain/entities/verificacion-dna.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { ResultadoDNA } from '../value-objects/resultado-dna.vo';
import { AuditEntry } from '../value-objects/audit-entry.vo';
import { EstadoDNA } from '../value-objects/estado-dna.enum';

export class VerificacionDNA extends Entity {
  private constructor(props: VerificacionProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nacimientoId: UUID,
    laboratorioId: UUID,
    veterinarioDID: DID
  ): Result<VerificacionDNA, Error> {
    // INV-DNA-005: Veterinario con DID
    if (!veterinarioDID) {
      return Result.fail(new VeterinarioSinDIDError());
    }
    
    // INV-DNA-006: Laboratorio certificado
    // Se valida a nivel de aplicación
    
    const verificacion = new VerificacionDNA({
      id: uuidv4(),
      nacimientoId,
      laboratorioId,
      veterinarioDID,
      estado: EstadoDNA.NoSolicitado,
      resultadoDNA: null,
      fechaSolicitud: new Date(),
      fechaResultado: null,
      datosCifrados: {},
      zkpProof: null,
      auditEntry: null,
      tenantId: uuidv4(),
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(verificacion);
  }
  
  public registrarResultado(resultado: ResultadoDNA): Result<void, Error> {
    // INV-DNA-002: Resultado si verificado
    if (!resultado.validar()) {
      return Result.fail(new ResultadoDNAInvalidoError());
    }
    
    this.resultadoDNA = resultado;
    this.fechaResultado = new Date();
    
    if (resultado.esVerificado()) {
      this.estado = EstadoDNA.Verificado;
    } else if (resultado.esInconsistente()) {
      this.estado = EstadoDNA.Inconsistente;
    } else {
      this.estado = EstadoDNA.Fallido;
    }
    
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esVerificado(): boolean {
    return this.estado === EstadoDNA.Verificado && this.resultadoDNA?.esVerificado() === true;
  }
  
  public esInconsistente(): boolean {
    return this.estado === EstadoDNA.Inconsistente || this.resultadoDNA?.esInconsistente() === true;
  }
  
  private validateInvariants(): void {
    // INV-DNA-001: Datos cifrados
    // Se valida a nivel de aplicación
    
    // INV-DNA-002: Resultado si verificado
    if (this.estado === EstadoDNA.Verificado && !this.resultadoDNA) {
      throw new InvarianteVioladoError(`Verificación DNA verificada debe tener resultado`);
    }
    
    // INV-DNA-003: Fecha resultado si verificado
    if (this.estado === EstadoDNA.Verificado && !this.fechaResultado) {
      throw new InvarianteVioladoError(`Verificación DNA verificada debe tener fecha de resultado`);
    }
    
    // INV-DNA-004: Audit trail firmado
    // Se valida a nivel de aplicación
    
    // INV-DNA-005: Veterinario con DID
    if (!this.veterinarioDID) {
      throw new InvarianteVioladoError(`Veterinario debe tener DID`);
    }
    
    // INV-DNA-006: Laboratorio certificado
    // Se valida a nivel de aplicación
  }
}
```

### 6.6. Entity: Genealogia

```typescript
// domain/entities/genealogia.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';

export class Genealogia extends Entity {
  private constructor(props: GenealogiaProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nacimientoId: UUID,
    equinoId: UUID,
    madreId: UUID,
    padreId: UUID
  ): Result<Genealogia, Error> {
    // INV-GEN-001: Equinos diferentes
    if (equinoId === madreId || equinoId === padreId || madreId === padreId) {
      return Result.fail(new EquinosIgualesError());
    }
    
    const genealogia = new Genealogia({
      id: uuidv4(),
      nacimientoId,
      equinoId,
      madreId,
      padreId,
      generacion: 0,
      purezaRaza: null,
      lineasSangre: null,
      validadaPorUMA11: false,
      tenantId: uuidv4(),
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    return Result.ok(genealogia);
  }
  
  public registrarEnUMA11(): Result<void, Error> {
    // INV-GEN-003: Integración UMA-11
    this.validadaPorUMA11 = true;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public esCompleta(): boolean {
    return this.validadaPorUMA11 && this.purezaRaza !== null;
  }
  
  private validateInvariants(): void {
    // INV-GEN-001: Equinos diferentes
    if (this.equinoId === this.madreId || this.equinoId === this.padreId || this.madreId === this.padreId) {
      throw new InvarianteVioladoError(`Equinos deben ser diferentes`);
    }
    
    // INV-GEN-002: Generación válida
    if (this.generacion < 0) {
      throw new InvarianteVioladoError(`Generación debe ser >= 0, recibido: ${this.generacion}`);
    }
    
    // INV-GEN-003: Integración UMA-11
    // Se valida a nivel de aplicación
  }
}
```

### 6.7. Value Objects Clave

#### **UELNProvisional**

```typescript
// domain/value-objects/ueln-provisional.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class UELNProvisional extends ValueObject<UELNProvisionalProps> {
  private constructor(props: UELNProvisionalProps) {
    super(props);
  }
  
  public static crear(pais: string, anio: number, secuencia: number): Result<UELNProvisional, Error> {
    // Validar formato
    if (!pais || pais.length !== 3) {
      return Result.fail(new PaisInvalidoError(pais));
    }
    
    if (anio < 1950 || anio > new Date().getFullYear()) {
      return Result.fail(new AnioInvalidoError(anio));
    }
    
    if (secuencia <= 0) {
      return Result.fail(new SecuenciaInvalidaError(secuencia));
    }
    
    const codigo = `${pais}-${anio}-${secuencia.toString().padStart(6, '0')}`;
    
    return Result.ok(new UELNProvisional({ codigo, pais, anio, secuencia }));
  }
  
  public validar(): boolean {
    const regex = /^[A-Z]{3}-\d{4}-\d{6}$/;
    return regex.test(this.props.codigo);
  }
  
  public convertirADefinitivo(studBook: StudBook): Result<UELN, Error> {
    // Lógica de conversión a UELN definitivo
    return studBook.convertirUELN(this);
  }
  
  public equals(other: UELNProvisional): boolean {
    return this.props.codigo === other.props.codigo;
  }
}
```

#### **CodigoCaso**

```typescript
// domain/value-objects/codigo-caso.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class CodigoCaso extends ValueObject<CodigoCasoProps> {
  private constructor(props: CodigoCasoProps) {
    super(props);
  }
  
  public static crear(anio: number, secuencia: number): Result<CodigoCaso, Error> {
    if (anio < 1950 || anio > new Date().getFullYear()) {
      return Result.fail(new AnioInvalidoError(anio));
    }
    
    if (secuencia <= 0) {
      return Result.fail(new SecuenciaInvalidaError(secuencia));
    }
    
    const codigo = `NAC-${anio}-${secuencia.toString().padStart(6, '0')}`;
    
    return Result.ok(new CodigoCaso({ codigo }));
  }
  
  public validar(): boolean {
    const regex = /^NAC-\d{4}-\d{6}$/;
    return regex.test(this.props.codigo);
  }
  
  public equals(other: CodigoCaso): boolean {
    return this.props.codigo === other.props.codigo;
  }
}
```

#### **FechaNacimiento**

```typescript
// domain/value-objects/fecha-nacimiento.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class FechaNacimiento extends ValueObject<FechaNacimientoProps> {
  private constructor(props: FechaNacimientoProps) {
    super(props);
  }
  
  public static crear(fecha: Date): Result<FechaNacimiento, Error> {
    return Result.ok(new FechaNacimiento({ fecha }));
  }
  
  public validar(): boolean {
    return !this.esFutura() && !this.esAntigua();
  }
  
  public esFutura(): boolean {
    return this.props.fecha > new Date();
  }
  
  public esAntigua(): boolean {
    return this.props.fecha < new Date('1950-01-01');
  }
  
  public equals(other: FechaNacimiento): boolean {
    return this.props.fecha.getTime() === other.props.fecha.getTime();
  }
}
```

#### **Raza**

```typescript
// domain/value-objects/raza.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class Raza extends ValueObject<RazaProps> {
  private static readonly COMPATIBILIDADES: Record<string, string[]> = {
    'Criollo': ['Criollo'],
    'CuartoDeMilla': ['CuartoDeMilla', 'Paint', 'Appaloosa'],
    'PuraSangre': ['PuraSangre'],
    'Araba': ['Araba'],
    'Appaloosa': ['Appaloosa', 'CuartoDeMilla', 'Paint'],
    'Paint': ['Paint', 'CuartoDeMilla', 'Appaloosa'],
    'Otra': ['Otra'],
  };
  
  private constructor(props: RazaProps) {
    super(props);
  }
  
  public static crear(nombre: string, codigo: string): Result<Raza, Error> {
    if (!nombre || nombre.length === 0) {
      return Result.fail(new NombreRazaInvalidoError());
    }
    
    if (!codigo || codigo.length === 0) {
      return Result.fail(new CodigoRazaInvalidoError());
    }
    
    return Result.ok(new Raza({ nombre, codigo }));
  }
  
  public validar(): boolean {
    return this.props.nombre.length > 0 && this.props.codigo.length > 0;
  }
  
  public esCompatibleCon(otraRaza: Raza): boolean {
    const compatibles = Raza.COMPATIBILIDADES[this.props.codigo] || [];
    return compatibles.includes(otraRaza.props.codigo);
  }
  
  public equals(other: Raza): boolean {
    return this.props.codigo === other.props.codigo;
  }
}
```

#### **ResultadoDNA**

```typescript
// domain/value-objects/resultado-dna.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class ResultadoDNA extends ValueObject<ResultadoDNAProps> {
  private constructor(props: ResultadoDNAProps) {
    super(props);
  }
  
  public static crear(
    probabilidadParentesco: number,
    madreCompatible: boolean,
    padreCompatible: boolean,
    laboratorioCertificado: boolean,
    fechaResultado: DateTime
  ): Result<ResultadoDNA, Error> {
    // Validar probabilidad
    if (probabilidadParentesco < 0 || probabilidadParentesco > 1) {
      return Result.fail(new ProbabilidadDNAInvalidaError(probabilidadParentesco));
    }
    
    // Validar laboratorio certificado
    if (!laboratorioCertificado) {
      return Result.fail(new LaboratorioNoCertificadoError());
    }
    
    return Result.ok(new ResultadoDNA({
      probabilidadParentesco,
      madreCompatible,
      padreCompatible,
      laboratorioCertificado,
      fechaResultado,
    }));
  }
  
  public validar(): boolean {
    return this.props.probabilidadParentesco >= 0 &&
           this.props.probabilidadParentesco <= 1 &&
           this.props.laboratorioCertificado;
  }
  
  public esVerificado(): boolean {
    return this.props.probabilidadParentesco > 0.99 &&
           this.props.madreCompatible &&
           this.props.padreCompatible;
  }
  
  public esInconsistente(): boolean {
    return !this.props.madreCompatible || !this.props.padreCompatible;
  }
  
  public equals(other: ResultadoDNA): boolean {
    return this.props.probabilidadParentesco === other.props.probabilidadParentesco &&
           this.props.madreCompatible === other.props.madreCompatible &&
           this.props.padreCompatible === other.props.padreCompatible;
  }
}
```

### 6.8. Domain Events

```typescript
// domain/events/nacimiento-registrado.event.ts
import { DomainEvent } from '../base/domain-event';

export class NacimientoRegistrado extends DomainEvent {
  constructor(
    public readonly nacimientoId: UUID,
    public readonly equinoId: UUID,
    public readonly madreId: UUID,
    public readonly padreId: UUID,
    public readonly uelnProvisional: UELNProvisional,
    public readonly codigoCaso: CodigoCaso,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nacimiento.registrado',
      source: `/uma/nacimientos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        nacimientoId: this.nacimientoId,
        equinoId: this.equinoId,
        madreId: this.madreId,
        padreId: this.padreId,
        uelnProvisional: this.uelnProvisional.codigo,
        codigoCaso: this.codigoCaso.codigo,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/certificado-emitido.event.ts
export class CertificadoEmitido extends DomainEvent {
  constructor(
    public readonly certificadoId: UUID,
    public readonly nacimientoId: UUID,
    public readonly tipo: EstadoCertificado,
    public readonly fechaEmision: DateTime,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nacimiento.certificado.emitido',
      source: `/uma/nacimientos/certificados`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        certificadoId: this.certificadoId,
        nacimientoId: this.nacimientoId,
        tipo: this.tipo,
        fechaEmision: this.fechaEmision.toISOString(),
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/genealogia-validada.event.ts
export class GenealogiaValidada extends DomainEvent {
  constructor(
    public readonly validacionId: UUID,
    public readonly nacimientoId: UUID,
    public readonly studBookId: UUID | null,
    public readonly purezaRaza: boolean,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nacimiento.genealogia.validada',
      source: `/uma/nacimientos/genealogias`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        validacionId: this.validacionId,
        nacimientoId: this.nacimientoId,
        studBookId: this.studBookId,
        purezaRaza: this.purezaRaza,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/dna-verificado.event.ts
export class DNAVerificado extends DomainEvent {
  constructor(
    public readonly verificacionId: UUID,
    public readonly nacimientoId: UUID,
    public readonly resultado: ResultadoDNA,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nacimiento.dna.verificado',
      source: `/uma/nacimientos/dna`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        verificacionId: this.verificacionId,
        nacimientoId: this.nacimientoId,
        resultado: {
          probabilidadParentesco: this.resultado.probabilidadParentesco,
          madreCompatible: this.resultado.madreCompatible,
          padreCompatible: this.resultado.padreCompatible,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/validacion-manual-requerida.event.ts
export class ValidacionManualRequerida extends DomainEvent {
  constructor(
    public readonly validacionId: UUID,
    public readonly nacimientoId: UUID,
    public readonly ticketId: UUID,
    public readonly razon: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nacimiento.validacion.manual.requerida',
      source: `/uma/nacimientos/validaciones`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        validacionId: this.validacionId,
        nacimientoId: this.nacimientoId,
        ticketId: this.ticketId,
        razon: this.razon,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/certificado-temporal-emitido.event.ts
export class CertificadoTemporalEmitido extends DomainEvent {
  constructor(
    public readonly certificadoId: UUID,
    public readonly nacimientoId: UUID,
    public readonly fechaExpiracion: DateTime,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nacimiento.certificado.temporal.emitido',
      source: `/uma/nacimientos/certificados/temporales`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        certificadoId: this.certificadoId,
        nacimientoId: this.nacimientoId,
        fechaExpiracion: this.fechaExpiracion.toISOString(),
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.9. Repository Ports

```typescript
// domain/ports/nacimiento-repository.port.ts
export interface NacimientoRepository {
  save(nacimiento: Nacimiento): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Nacimiento, Error>>;
  findByEquinoId(equinoId: UUID): Promise<Result<Nacimiento[], Error>>;
  findByUeln(ueln: UELNProvisional): Promise<Result<Nacimiento, Error>>;
  findByCodigoCaso(codigo: CodigoCaso): Promise<Result<Nacimiento, Error>>;
  findByMadreId(madreId: UUID): Promise<Result<Nacimiento[], Error>>;
  findByPadreId(padreId: UUID): Promise<Result<Nacimiento[], Error>>;
}

// domain/ports/certificado-repository.port.ts
export interface CertificadoRepository {
  save(certificado: CertificadoNacimiento): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<CertificadoNacimiento, Error>>;
  findByNacimientoId(nacimientoId: UUID): Promise<Result<CertificadoNacimiento[], Error>>;
  findTemporalesExpirados(): Promise<Result<CertificadoNacimiento[], Error>>;
}

// domain/ports/validacion-genealogica-repository.port.ts
export interface ValidacionGenealogicaRepository {
  save(validacion: ValidacionGenealogica): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<ValidacionGenealogica, Error>>;
  findByNacimientoId(nacimientoId: UUID): Promise<Result<ValidacionGenealogica, Error>>;
  findPendientesManual(): Promise<Result<ValidacionGenealogica[], Error>>;
}

// domain/ports/verificacion-dna-repository.port.ts
export interface VerificacionDNARepository {
  save(verificacion: VerificacionDNA): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<VerificacionDNA, Error>>;
  findByNacimientoId(nacimientoId: UUID): Promise<Result<VerificacionDNA, Error>>;
  findByEstado(estado: EstadoDNA): Promise<Result<VerificacionDNA[], Error>>;
}

// domain/ports/stud-book-validator.port.ts
export interface IStudBookValidator {
  validarGenealogia(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>;
  checkPurezaRaza(madre: Equino, padre: Equino, potro: Equino): Promise<Result<boolean, Error>>;
  checkLineasSangre(madre: Equino, padre: Equino): Promise<Result<JSONB, Error>>;
}

// domain/ports/dna-verification-service.port.ts
export interface IDNAVerificationService {
  requestVerification(nacimiento: Nacimiento, veterinarioDID: DID, consentimiento: Consentimiento): Promise<Result<VerificacionDNA, Error>>;
  processResult(verificacionId: UUID, resultado: ResultadoDNA): Promise<Result<void, Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. NacimientoRegistrationCoordinator (Orchestrator)

```typescript
// application/services/nacimiento-registration-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { Equino } from '../../domain/entities/equino.entity';
import { Nacimiento } from '../../domain/entities/nacimiento.entity';
import { CertificadoNacimiento } from '../../domain/entities/certificado-nacimiento.entity';
import { ValidacionGenealogica } from '../../domain/entities/validacion-genealogica.entity';
import { VerificacionDNA } from '../../domain/entities/verificacion-dna.entity';
import { Genealogia } from '../../domain/entities/genealogia.entity';
import { RegistrarNacimientoCommand } from '../dtos/registrar-nacimiento.command';
import { EmitirCertificadoCommand } from '../dtos/emitir-certificado.command';
import { VerificarDNACommand } from '../dtos/verificar-dna.command';
import { NacimientoResponse } from '../dtos/nacimiento-response.dto';
import { DatosNacimiento } from '../dtos/datos-nacimiento.dto';

export class NacimientoRegistrationCoordinator {
  constructor(
    private readonly equinoRepo: EquinoRepository,
    private readonly nacimientoRepo: NacimientoRepository,
    private readonly certificadoRepo: CertificadoRepository,
    private readonly validacionRepo: ValidacionGenealogicaRepository,
    private readonly verificacionDNARepo: VerificacionDNARepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly parentVal: ParentValidator,
    private readonly compatVal: CompatibilityValidator,
    private readonly uelnGen: UELNGenerator,
    private readonly codigoGen: CodigoCasoGenerator,
    private readonly studBookVal: StudBookValidator,
    private readonly dnaVerif: DNAVerificationService,
    private readonly certIssuer: CertificateIssuer,
    private readonly genealogySvc: GenealogyService,
    private readonly uma05Int: UMA05Integration,
    private readonly uma11Int: UMA11Integration,
    private readonly fallbackMgr: FallbackManager,
    private readonly auditMgr: AuditTrailManager,
    private readonly persistMgr: PersistenceManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly stakeholderNotif: StakeholderNotifier,
    private readonly uow: UnitOfWork
  ) {}
  
  public async registrarNacimiento(
    command: RegistrarNacimientoCommand,
    actor: ActorContext
  ): Promise<Result<NacimientoResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:nacimiento:register'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Validar padres
      const parentResult = await this.parentVal.validateParents(
        command.madreId,
        command.padreId
      );
      if (parentResult.isFailure) return Result.fail(parentResult.error);
      
      const { madre, padre } = parentResult.value;
      
      // 4. Validar compatibilidad de razas
      const compatResult = this.compatVal.validateCompatibility(madre, padre);
      if (compatResult.isFailure) return Result.fail(compatResult.error);
      
      // 5. Detectar duplicados con UMA-05
      const datosNacimiento: DatosNacimiento = {
        fechaNacimiento: command.fechaNacimiento,
        lugarNacimiento: command.lugarNacimiento,
        sexo: command.sexo,
        raza: command.raza,
        colorCapa: command.colorCapa,
        caracteristicasDistintivas: command.caracteristicasDistintivas,
        fotos: command.fotos,
        pais: command.pais,
        anio: command.anio,
        secuencia: command.secuencia,
        secuenciaCaso: command.secuenciaCaso,
        tenantId: actor.tenantId,
      };
      
      const duplicadoResult = await this.uma05Int.detectDuplicates(datosNacimiento);
      if (duplicadoResult.isFailure) return Result.fail(duplicadoResult.error);
      if (duplicadoResult.value) {
        return Result.fail(new DuplicadoDetectadoError());
      }
      
      // 6. Generar UELN provisional
      const uelnResult = this.uelnGen.generateUELN(command.pais, command.anio, command.secuencia);
      if (uelnResult.isFailure) return Result.fail(uelnResult.error);
      
      // 7. Generar código de caso
      const codigoResult = this.codigoGen.generateCodigoCaso(command.anio, command.secuenciaCaso);
      if (codigoResult.isFailure) return Result.fail(codigoResult.error);
      
      // 8. Crear equino nacido
      const equinoResult = Equino.crear({
        nombre: command.nombre,
        raza: command.raza,
        sexo: command.sexo,
        fechaNacimiento: command.fechaNacimiento,
        capa: command.colorCapa,
        estadoVital: EstadoVital.NN,
        tenantId: actor.tenantId,
      });
      if (equinoResult.isFailure) return Result.fail(equinoResult.error);
      const equino = equinoResult.value;
      
      // 9. Registrar nacimiento
      const nacimientoResult = equino.registrarNacimiento(datosNacimiento);
      if (nacimientoResult.isFailure) return Result.fail(nacimientoResult.error);
      const nacimiento = nacimientoResult.value;
      
      // 10. Persistir datos
      await this.persistMgr.persistData(nacimiento, tx);
      await this.equinoRepo.save(equino, tx);
      
      // 11. Registrar genealogía en UMA-11
      const genealogiaResult = await this.genealogySvc.registerGenealogy(nacimiento);
      if (genealogiaResult.isFailure) {
        // Bufferizar para reintento
        await this.fallbackMgr.bufferGenealogía(nacimiento);
      }
      
      // 12. Validar con stud book
      const validacionResult = await this.studBookVal.validarGenealogia(nacimiento);
      if (validacionResult.isFailure) {
        // Fallback a validación manual
        const fallbackResult = await this.fallbackMgr.handleStudBookFallback(nacimiento);
        if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
      }
      
      // 13. Emitir certificado
      const certificadoResult = await this.certIssuer.issueCertificate(nacimiento);
      if (certificadoResult.isFailure) {
        // Fallback a certificado temporal
        const fallbackResult = await this.fallbackMgr.handleKIZUSHIFallback(nacimiento);
        if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
      }
      
      // 14. Emitir eventos
      const eventos = equino.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 15. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 16. Notificar a stakeholders
      await this.stakeholderNotif.notifyStakeholders(nacimiento);
      
      // 17. Notificar a SENASA
      const senasaResult = await this.stakeholderNotif.notifySENASA(nacimiento);
      if (senasaResult.isFailure) {
        // Fallback a notificación diferida
        await this.fallbackMgr.handleSENASAFallback(nacimiento);
      }
      
      // 18. Notificar a stud books
      await this.stakeholderNotif.notifyStudBooks(nacimiento);
      
      // 19. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'NacimientoRegistrado',
        nacimiento.id
      );
      
      // 20. Construir respuesta
      const response: NacimientoResponse = {
        id: nacimiento.id,
        equinoId: equino.id,
        madreId: nacimiento.madreId,
        padreId: nacimiento.padreId,
        fechaNacimiento: nacimiento.fechaNacimiento.fecha,
        lugarNacimiento: nacimiento.lugarNacimiento.descripcion,
        sexo: nacimiento.sexo.valor,
        raza: nacimiento.raza.nombre,
        uelnProvisional: nacimiento.uelnProvisional.codigo,
        codigoCaso: nacimiento.codigoCaso.codigo,
        estado: nacimiento.estado,
        certificado: certificadoResult.value ? {
          id: certificadoResult.value.id,
          tipo: certificadoResult.value.tipo,
          fechaEmision: certificadoResult.value.fechaEmision,
        } : undefined,
        validacionGenealogica: validacionResult.value ? {
          id: validacionResult.value.id,
          estado: validacionResult.value.estado,
        } : undefined,
      };
      
      return Result.ok(response);
    });
  }
  
  public async emitirCertificado(
    nacimientoId: UUID,
    command: EmitirCertificadoCommand,
    actor: ActorContext
  ): Promise<Result<CertificadoResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:nacimiento:emitir_certificado'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar nacimiento
      const nacimientoResult = await this.nacimientoRepo.findById(nacimientoId);
      if (nacimientoResult.isFailure) return Result.fail(nacimientoResult.error);
      const nacimiento = nacimientoResult.value;
      
      // 3. Cargar equino
      const equinoResult = await this.equinoRepo.findById(nacimiento.equinoId);
      if (equinoResult.isFailure) return Result.fail(equinoResult.error);
      const equino = equinoResult.value;
      
      // 4. Emitir certificado
      const certificadoResult = equino.emitirCertificado(nacimientoId);
      if (certificadoResult.isFailure) return Result.fail(certificadoResult.error);
      
      // 5. Persistir certificado
      await this.persistMgr.persistCertificado(certificadoResult.value, tx);
      
      // 6. Emitir evento
      equino.addEvent(new CertificadoEmitido({
        certificadoId: certificadoResult.value.id,
        nacimientoId: nacimientoId,
        tipo: certificadoResult.value.tipo,
        fechaEmision: certificadoResult.value.fechaEmision,
        timestamp: new Date(),
      }));
      
      await this.eventPub.publishEvents(equino.getEvents());
      await this.sealMgr.sealEvents(equino.getEvents());
      
      // 7. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'CertificadoEmitido',
        certificadoResult.value.id
      );
      
      return Result.ok({
        id: certificadoResult.value.id,
        tipo: certificadoResult.value.tipo,
        fechaEmision: certificadoResult.value.fechaEmision,
      });
    });
  }
  
  public async validarGenealogia(
    nacimientoId: UUID,
    actor: ActorContext
  ): Promise<Result<ValidacionResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:nacimiento:validar_genealogia'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar nacimiento
      const nacimientoResult = await this.nacimientoRepo.findById(nacimientoId);
      if (nacimientoResult.isFailure) return Result.fail(nacimientoResult.error);
      const nacimiento = nacimientoResult.value;
      
      // 3. Cargar equino
      const equinoResult = await this.equinoRepo.findById(nacimiento.equinoId);
      if (equinoResult.isFailure) return Result.fail(equinoResult.error);
      const equino = equinoResult.value;
      
      // 4. Validar genealogía
      const validacionResult = equino.validarGenealogia(nacimientoId);
      if (validacionResult.isFailure) return Result.fail(validacionResult.error);
      
      // 5. Validar con stud book
      const studBookResult = await this.studBookVal.validarGenealogia(nacimiento);
      if (studBookResult.isFailure) {
        // Fallback a validación manual
        const fallbackResult = await this.fallbackMgr.handleStudBookFallback(nacimiento);
        if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
        
        return Result.ok({
          id: fallbackResult.value.id,
          estado: fallbackResult.value.estado,
        });
      }
      
      // 6. Persistir validación
      await this.persistMgr.persistValidacion(studBookResult.value, tx);
      
      // 7. Emitir evento
      equino.addEvent(new GenealogiaValidada({
        validacionId: studBookResult.value.id,
        nacimientoId: nacimientoId,
        studBookId: studBookResult.value.studBookId,
        purezaRaza: studBookResult.value.purezaRaza || false,
        timestamp: new Date(),
      }));
      
      await this.eventPub.publishEvents(equino.getEvents());
      await this.sealMgr.sealEvents(equino.getEvents());
      
      // 8. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'GenealogiaValidada',
        studBookResult.value.id
      );
      
      return Result.ok({
        id: studBookResult.value.id,
        estado: studBookResult.value.estado,
      });
    });
  }
  
  public async verificarDNA(
    nacimientoId: UUID,
    command: VerificarDNACommand,
    actor: ActorContext
  ): Promise<Result<VerificacionResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:nacimiento:verificar_dna'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Validar consentimiento (GDPR Art. 9)
      const consentResult = await this.dnaVerif.validateConsent(command.consentimiento);
      if (consentResult.isFailure) return Result.fail(consentResult.error);
      
      // 3. Cargar nacimiento
      const nacimientoResult = await this.nacimientoRepo.findById(nacimientoId);
      if (nacimientoResult.isFailure) return Result.fail(nacimientoResult.error);
      const nacimiento = nacimientoResult.value;
      
      // 4. Cargar equino
      const equinoResult = await this.equinoRepo.findById(nacimiento.equinoId);
      if (equinoResult.isFailure) return Result.fail(equinoResult.error);
      const equino = equinoResult.value;
      
      // 5. Solicitar verificación DNA
      const verificacionResult = equino.verificarDNA(
        nacimientoId,
        command.resultado
      );
      if (verificacionResult.isFailure) return Result.fail(verificacionResult.error);
      
      // 6. Cifrar datos DNA
      const encryptedData = await this.dnaVerif.encryptDNAData(verificacionResult.value.datosCifrados);
      if (encryptedData.isFailure) return Result.fail(encryptedData.error);
      
      // 7. Generar ZKP proof
      const zkpProof = await this.dnaVerif.generateZKPProof(encryptedData.value);
      if (zkpProof.isFailure) return Result.fail(zkpProof.error);
      
      // 8. Persistir verificación
      await this.persistMgr.persistVerificacionDNA(verificacionResult.value, tx);
      
      // 9. Emitir evento
      equino.addEvent(new DNAVerificado({
        verificacionId: verificacionResult.value.id,
        nacimientoId: nacimientoId,
        resultado: command.resultado,
        timestamp: new Date(),
      }));
      
      await this.eventPub.publishEvents(equino.getEvents());
      await this.sealMgr.sealEvents(equino.getEvents());
      
      // 10. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'DNAVerificado',
        verificacionResult.value.id
      );
      
      return Result.ok({
        id: verificacionResult.value.id,
        estado: verificacionResult.value.estado,
      });
    });
  }
}
```

### 7.2. StudBookValidator (con Circuit Breaker y Fallback)

```typescript
// application/services/stud-book-validator.service.ts
import { CircuitBreaker } from 'cockatiel';
import { IStudBookValidator } from '../../domain/ports/stud-book-validator.port';

export class StudBookValidator implements IStudBookValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly studBookClient: StudBookClient,
    private readonly redisClient: RedisClient,
    private readonly fallbackMgr: FallbackManager,
    private readonly auditLogger: AuditLogger
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }
  
  public async validarGenealogia(
    nacimiento: Nacimiento
  ): Promise<Result<ValidacionGenealogica, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:StudBook`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackMgr.handleStudBookFallback(nacimiento);
    }
    
    try {
      // 2. Intentar validación con stud book
      const response = await this.circuitBreaker.execute(() =>
        this.studBookClient.validarGenealogia(nacimiento, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(nacimiento),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );
      
      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero validación falló
        await this.redisClient.set(`circuit_breaker:StudBook`, 'CLOSED', 'EX', 60);
        return Result.fail(new StudBookValidationError(response.status));
      }
      
      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:StudBook`, 'CLOSED', 'EX', 60);
      
      // 3. Crear validación genealógica
      const validacion = ValidacionGenealogica.crear(nacimiento.id, response.data.studBookId);
      if (validacion.isFailure) return Result.fail(validacion.error);
      
      // 4. Completar validación
      validacion.value.completarValidacion(
        response.data.purezaRaza,
        response.data.lineasSangre
      );
      
      return Result.ok(validacion.value);
      
    } catch (error) {
      // 5. Fallback graceful
      return this.fallbackMgr.handleStudBookFallback(nacimiento);
    }
  }
  
  public async checkPurezaRaza(
    madre: Equino,
    padre: Equino,
    potro: Equino
  ): Promise<Result<boolean, Error>> {
    const response = await this.studBookClient.checkPurezaRaza(madre, padre, potro);
    if (response.isFailure) return Result.fail(response.error);
    
    return Result.ok(response.value.pureza);
  }
  
  public async checkLineasSangre(
    madre: Equino,
    padre: Equino
  ): Promise<Result<JSONB, Error>> {
    const response = await this.studBookClient.checkLineasSangre(madre, padre);
    if (response.isFailure) return Result.fail(response.error);
    
    return Result.ok(response.value.lineas);
  }
  
  public async createManualValidationTicket(
    nacimiento: Nacimiento,
    reason: string
  ): Promise<Result<UUID, Error>> {
    const ticket = await this.ticketService.create({
      tipo: 'ValidacionGenealogicaManual',
      nacimientoId: nacimiento.id,
      razon: reason,
      prioridad: 'Alta',
    });
    
    if (ticket.isFailure) return Result.fail(ticket.error);
    
    return Result.ok(ticket.value.id);
  }
}
```

### 7.3. DNAVerificationService (con GDPR Art. 9 Compliance)

```typescript
// application/services/dna-verification.service.ts
import { IDNAVerificationService } from '../../domain/ports/dna-verification-service.port';

export class DNAVerificationService implements IDNAVerificationService {
  constructor(
    private readonly dnaLabClient: DNALabClient,
    private readonly dnaEnc: DNADataEncryption,
    private readonly zkpGen: ZKPGenerator,
    private readonly consentVal: ConsentValidator,
    private readonly dnaResultVal: DNAResultValidator,
    private readonly verificacionDNARepo: VerificacionDNARepository,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async requestVerification(
    nacimiento: Nacimiento,
    veterinarioDID: DID,
    consentimiento: Consentimiento
  ): Promise<Result<VerificacionDNA, Error>> {
    // 1. Validar consentimiento (GDPR Art. 9)
    const consentResult = await this.consentVal.validateConsent(consentimiento);
    if (consentResult.isFailure) return Result.fail(consentResult.error);
    
    // 2. Crear verificación DNA
    const verificacionResult = VerificacionDNA.crear(
      nacimiento.id,
      consentimiento.laboratorioId,
      veterinarioDID
    );
    if (verificacionResult.isFailure) return Result.fail(verificacionResult.error);
    
    const verificacion = verificacionResult.value;
    
    // 3. Cifrar datos DNA
    const encryptedData = await this.dnaEnc.encryptDNAData(verificacion.datosCifrados);
    if (encryptedData.isFailure) return Result.fail(encryptedData.error);
    verificacion.datosCifrados = encryptedData.value;
    
    // 4. Generar ZKP proof
    const zkpProof = await this.zkpGen.generateZKPProof(encryptedData.value);
    if (zkpProof.isFailure) return Result.fail(zkpProof.error);
    verificacion.zkpProof = zkpProof.value;
    
    // 5. Guardar verificación
    await this.verificacionDNARepo.save(verificacion);
    
    // 6. Enviar muestras a laboratorio
    const muestras = await this.prepararMuestras(nacimiento);
    const sendResult = await this.dnaLabClient.processSamples(muestras);
    if (sendResult.isFailure) return Result.fail(sendResult.error);
    
    // 7. Loggear en audit trail
    await this.auditLogger.log({
      type: 'DNAVerificationRequested',
      verificacionId: verificacion.id,
      nacimientoId: nacimiento.id,
      veterinarioDID,
      timestamp: new Date(),
    });
    
    return Result.ok(verificacion);
  }
  
  public async processResult(
    verificacionId: UUID,
    resultado: ResultadoDNA
  ): Promise<Result<void, Error>> {
    // 1. Cargar verificación
    const verificacionResult = await this.verificacionDNARepo.findById(verificacionId);
    if (verificacionResult.isFailure) return Result.fail(verificacionResult.error);
    const verificacion = verificacionResult.value;
    
    // 2. Validar resultado
    const validResult = this.dnaResultVal.validateResult(resultado);
    if (validResult.isFailure) return Result.fail(validResult.error);
    
    // 3. Registrar resultado
    verificacion.registrarResultado(resultado);
    
    // 4. Guardar verificación actualizada
    await this.verificacionDNARepo.save(verificacion);
    
    // 5. Loggear en audit trail
    await this.auditLogger.log({
      type: 'DNAVerificationCompleted',
      verificacionId: verificacion.id,
      resultado: {
        probabilidadParentesco: resultado.probabilidadParentesco,
        madreCompatible: resultado.madreCompatible,
        padreCompatible: resultado.padreCompatible,
      },
      timestamp: new Date(),
    });
    
    return Result.ok(undefined);
  }
  
  public async encryptDNAData(data: JSONB): Promise<Result<JSONB, Error>> {
    return this.dnaEnc.encryptDNAData(data);
  }
  
  public async generateZKPProof(data: JSONB): Promise<Result<JSONB, Error>> {
    return this.zkpGen.generateZKPProof(data);
  }
  
  public async validateConsent(consentimiento: Consentimiento): Promise<Result<boolean, Error>> {
    return this.consentVal.validateConsent(consentimiento);
  }
  
  private async prepararMuestras(nacimiento: Nacimiento): Promise<MuestrasDNA> {
    // Preparar muestras de DNA para envío al laboratorio
    return {
      potro: {
        equinoId: nacimiento.equinoId,
        tipo: 'Sangre',
        cantidad: '5ml',
      },
      madre: {
        equinoId: nacimiento.madreId,
        tipo: 'Sangre',
        cantidad: '5ml',
      },
      padre: {
        equinoId: nacimiento.padreId,
        tipo: 'Sangre',
        cantidad: '5ml',
      },
    };
  }
}
```

### 7.4. CertificateIssuer (con Fallback a Temporal)

```typescript
// application/services/certificate-issuer.service.ts
export class CertificateIssuer {
  constructor(
    private readonly sealMgr: SealingManager,
    private readonly fallbackMgr: FallbackManager,
    private readonly certificadoRepo: CertificadoRepository,
    private readonly jobSvc: JobSchedulerService,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async issueCertificate(
    nacimiento: Nacimiento
  ): Promise<Result<CertificadoNacimiento, Error>> {
    // 1. Crear certificado
    const certificadoResult = CertificadoNacimiento.crear(
      nacimiento.id,
      nacimiento.equinoId,
      EstadoCertificado.Permanente
    );
    if (certificadoResult.isFailure) return Result.fail(certificadoResult.error);
    
    const certificado = certificadoResult.value;
    
    // 2. Generar contenido del certificado
    const contentResult = await this.generateCertificateContent(nacimiento);
    if (contentResult.isFailure) return Result.fail(contentResult.error);
    certificado.contenido = contentResult.value;
    
    // 3. Intentar sellar con PQC + LTV
    try {
      const firma = await this.signWithPQC(certificado.contenido);
      const ltvRef = await this.sealMgr.storeInWORM(firma.value);
      
      certificado.sellar(firma.value, ltvRef);
      
      await this.certificadoRepo.save(certificado);
      
      // Loggear en audit trail
      await this.auditLogger.log({
        type: 'CertificadoPermanenteEmitido',
        certificadoId: certificado.id,
        nacimientoId: nacimiento.id,
        timestamp: new Date(),
      });
      
      return Result.ok(certificado);
      
    } catch (error) {
      // 4. Fallback a certificado temporal
      return this.issueTemporaryCertificate(nacimiento);
    }
  }
  
  public async issueTemporaryCertificate(
    nacimiento: Nacimiento
  ): Promise<Result<CertificadoNacimiento, Error>> {
    // 1. Crear certificado temporal
    const certificadoResult = CertificadoNacimiento.crear(
      nacimiento.id,
      nacimiento.equinoId,
      EstadoCertificado.Temporal
    );
    if (certificadoResult.isFailure) return Result.fail(certificadoResult.error);
    
    const certificado = certificadoResult.value;
    
    // 2. Establecer fecha de expiración (30 días)
    certificado.fechaExpiracion = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000);
    
    // 3. Generar contenido del certificado
    const contentResult = await this.generateCertificateContent(nacimiento);
    if (contentResult.isFailure) return Result.fail(contentResult.error);
    certificado.contenido = contentResult.value;
    
    // 4. Guardar certificado temporal
    await this.certificadoRepo.save(certificado);
    
    // 5. Programar job de reintento
    await this.jobSvc.scheduleRetryJob(
      `reintentar-certificado-${certificado.id}`,
      { certificadoId: certificado.id, nacimientoId: nacimiento.id },
      60 * 60 * 1000 // 1 hora
    );
    
    // Loggear en audit trail
    await this.auditLogger.log({
      type: 'CertificadoTemporalEmitido',
      certificadoId: certificado.id,
      nacimientoId: nacimiento.id,
      fechaExpiracion: certificado.fechaExpiracion,
      timestamp: new Date(),
    });
    
    return Result.ok(certificado);
  }
  
  public async sealCertificate(
    certificado: CertificadoNacimiento
  ): Promise<Result<LTVArchive, Error>> {
    return this.sealMgr.sealEvent(certificado);
  }
  
  public async storeInWORM(
    archive: LTVArchive
  ): Promise<Result<string, Error>> {
    return this.sealMgr.storeInWORM(archive);
  }
  
  public async scheduleRetryJob(
    certificadoId: UUID
  ): Promise<Result<void, Error>> {
    return this.jobSvc.scheduleRetryJob(
      `reintentar-certificado-${certificadoId}`,
      { certificadoId },
      60 * 60 * 1000 // 1 hora
    );
  }
  
  private async generateCertificateContent(
    nacimiento: Nacimiento
  ): Promise<Result<JSONB, Error>> {
    const content = {
      tipo: 'Certificado de Nacimiento',
      equino: {
        id: nacimiento.equinoId,
        nombre: nacimiento.equino.nombre,
        raza: nacimiento.raza.nombre,
        sexo: nacimiento.sexo.valor,
        fechaNacimiento: nacimiento.fechaNacimiento.fecha.toISOString(),
        lugarNacimiento: nacimiento.lugarNacimiento.descripcion,
        colorCapa: nacimiento.colorCapa?.nombre,
        caracteristicasDistintivas: nacimiento.caracteristicasDistintivas?.descripcion,
      },
      genealogia: {
        madre: {
          id: nacimiento.madreId,
          nombre: nacimiento.madre.nombre,
          raza: nacimiento.madre.raza.nombre,
        },
        padre: {
          id: nacimiento.padreId,
          nombre: nacimiento.padre.nombre,
          raza: nacimiento.padre.raza.nombre,
        },
      },
      identificadores: {
        uelnProvisional: nacimiento.uelnProvisional.codigo,
        codigoCaso: nacimiento.codigoCaso.codigo,
      },
      fechaEmision: new Date().toISOString(),
      emisor: {
        nombre: 'HAYATE - Sistema de Gestión Equina',
        did: 'did:hayate:system',
      },
    };
    
    return Result.ok(content);
  }
  
  private async signWithPQC(
    content: JSONB
  ): Promise<Result<FirmaHibrida, Error>> {
    // 1. Calcular hash SHA-512
    const hash = crypto.createHash('sha512').update(JSON.stringify(content)).digest('hex');
    
    // 2. Firmar con Ed25519 (firma clásica)
    const ed25519Signature = crypto.sign(null, Buffer.from(hash), ed25519PrivateKey);
    
    // 3. Firmar con ML-DSA-65 (firma PQC)
    const mldsa65Signature = await this.sealMgr.signWithMLDSA65(hash);
    
    // 4. Obtener timestamp RFC 3161
    const timestamp = await this.sealMgr.getTimestamp(hash);
    
    // 5. Crear firma híbrida
    const firma = FirmaHibrida.crear(
      ed25519Signature.toString('hex'),
      mldsa65Signature,
      timestamp,
      hash
    );
    
    return Result.ok(firma);
  }
}
```

### 7.5. FallbackManager (3 Fallbacks)

```typescript
// application/services/fallback-manager.service.ts
export class FallbackManager {
  constructor(
    private readonly jobSvc: JobSchedulerService,
    private readonly studBookVal: StudBookValidator,
    private readonly notifSvc: NotificationService,
    private readonly certIssuer: CertificateIssuer,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async handleStudBookFallback(
    nacimiento: Nacimiento
  ): Promise<Result<ValidacionGenealogica, Error>> {
    // 1. Crear ticket de validación manual
    const ticketResult = await this.studBookVal.createManualValidationTicket(
      nacimiento,
      'Stud book no disponible'
    );
    if (ticketResult.isFailure) return Result.fail(ticketResult.error);
    
    // 2. Crear validación genealógica pendiente manual
    const validacionResult = ValidacionGenealogica.crear(nacimiento.id, null);
    if (validacionResult.isFailure) return Result.fail(validacionResult.error);
    
    validacionResult.value.marcarPendienteManual();
    validacionResult.value.ticketValidacionManual = ticketResult.value;
    
    // 3. Loggear en audit trail
    await this.auditLogger.log({
      type: 'StudBookFallbackActivated',
      nacimientoId: nacimiento.id,
      ticketId: ticketResult.value,
      timestamp: new Date(),
    });
    
    // 4. Notificar a coordinador
    await this.notifSvc.notifyCoordinador({
      tipo: 'ValidacionManualRequerida',
      nacimientoId: nacimiento.id,
      ticketId: ticketResult.value,
    });
    
    return Result.ok(validacionResult.value);
  }
  
  public async handleSENASAFallback(
    nacimiento: Nacimiento
  ): Promise<Result<void, Error>> {
    // 1. Programar reintentos con exponential backoff
    const reintentos = [
      { delay: 60 * 1000, intento: 1 }, // 1 minuto
      { delay: 5 * 60 * 1000, intento: 2 }, // 5 minutos
      { delay: 15 * 60 * 1000, intento: 3 }, // 15 minutos
      { delay: 60 * 60 * 1000, intento: 4 }, // 1 hora
      { delay: 6 * 60 * 60 * 1000, intento: 5 }, // 6 horas
    ];
    
    for (const reintento of reintentos) {
      await this.jobSvc.scheduleRetryJob(
        `reintentar-notificacion-senasa-${nacimiento.id}-${reintento.intento}`,
        { nacimientoId: nacimiento.id, intento: reintento.intento },
        reintento.delay
      );
    }
    
    // 2. Loggear en audit trail
    await this.auditLogger.log({
      type: 'SENASAFallbackActivated',
      nacimientoId: nacimiento.id,
      reintentos: reintentos.length,
      timestamp: new Date(),
    });
    
    // 3. Notificar a coordinador
    await this.notifSvc.notifyCoordinador({
      tipo: 'NotificacionSENASAPendiente',
      nacimientoId: nacimiento.id,
      reintentos: reintentos.length,
    });
    
    return Result.ok(undefined);
  }
  
  public async handleKIZUSHIFallback(
    nacimiento: Nacimiento
  ): Promise<Result<CertificadoNacimiento, Error>> {
    // 1. Emitir certificado temporal
    const certificadoResult = await this.certIssuer.issueTemporaryCertificate(nacimiento);
    if (certificadoResult.isFailure) return Result.fail(certificadoResult.error);
    
    // 2. Programar job de reintento
    await this.jobSvc.scheduleRetryJob(
      `reintentar-certificado-${certificadoResult.value.id}`,
      { certificadoId: certificadoResult.value.id },
      60 * 60 * 1000 // 1 hora
    );
    
    // 3. Loggear en audit trail
    await this.auditLogger.log({
      type: 'KIZUSHIFallbackActivated',
      nacimientoId: nacimiento.id,
      certificadoId: certificadoResult.value.id,
      timestamp: new Date(),
    });
    
    return Result.ok(certificadoResult.value);
  }
  
  public async scheduleRetryJob(
    jobType: string,
    data: JSONB,
    delay: number
  ): Promise<Result<void, Error>> {
    return this.jobSvc.scheduleRetryJob(jobType, data, delay);
  }
  
  public async createManualValidationTicket(
    nacimiento: Nacimiento,
    reason: string
  ): Promise<Result<UUID, Error>> {
    return this.studBookVal.createManualValidationTicket(nacimiento, reason);
  }
  
  public async bufferGenealogía(
    nacimiento: Nacimiento
  ): Promise<Result<void, Error>> {
    // Bufferizar genealogía para reintento posterior
    await this.jobSvc.scheduleRetryJob(
      `reintentar-registro-genealogia-${nacimiento.id}`,
      { nacimientoId: nacimiento.id },
      60 * 60 * 1000 // 1 hora
    );
    
    return Result.ok(undefined);
  }
}
```

### 7.6. Specifications

```typescript
// application/specifications/nacimiento-valido.specification.ts
export class NacimientoValidoSpecification {
  public isSatisfiedBy(nacimiento: Nacimiento): boolean {
    return nacimiento.esValido() && nacimiento.tienePadresVerificados();
  }
}

// application/specifications/padres-compatibles.specification.ts
export class PadresCompatiblesSpecification {
  public isSatisfiedBy(madre: Equino, padre: Equino): boolean {
    return madre.raza.esCompatibleCon(padre.raza);
  }
}

// application/specifications/genealogia-consistente.specification.ts
export class GenealogiaConsistenteSpecification {
  public isSatisfiedBy(genealogia: Genealogia): boolean {
    return genealogia.esCompleta();
  }
}

// application/specifications/dna-certificado.specification.ts
export class DNACertificadoSpecification {
  public isSatisfiedBy(verificacion: VerificacionDNA): boolean {
    return verificacion.esVerificado();
  }
}
```

### 7.7. DTOs

```typescript
// application/dtos/registrar-nacimiento.command.ts
export class RegistrarNacimientoCommand {
  constructor(
    public readonly equinoId: UUID,
    public readonly madreId: UUID,
    public readonly padreId: UUID,
    public readonly fechaNacimiento: Date,
    public readonly lugarNacimiento: string,
    public readonly sexo: SexoEnum,
    public readonly raza: string,
    public readonly colorCapa?: string,
    public readonly caracteristicasDistintivas?: string,
    public readonly fotos?: Foto[],
    public readonly pais: string = 'ARG',
    public readonly anio: number = new Date().getFullYear(),
    public readonly secuencia: number = 0,
    public readonly secuenciaCaso: number = 0,
    public readonly actorDID: DID = '',
    public readonly tenantId: UUID = ''
  ) {}
  
  public static fromDTO(dto: RegistrarNacimientoDTO, actor: ActorContext): RegistrarNacimientoCommand {
    return new RegistrarNacimientoCommand(
      dto.equino_id,
      dto.madre_id,
      dto.padre_id,
      new Date(dto.fecha_nacimiento),
      dto.lugar_nacimiento,
      dto.sexo as SexoEnum,
      dto.raza,
      dto.color_capa,
      dto.caracteristicas_distintivas,
      dto.fotos?.map(f => Foto.fromDTO(f)),
      dto.pais || 'ARG',
      dto.anio || new Date().getFullYear(),
      dto.secuencia || 0,
      dto.secuencia_caso || 0,
      actor.did,
      actor.tenantId
    );
  }
}

// application/dtos/emitir-certificado.command.ts
export class EmitirCertificadoCommand {
  constructor(
    public readonly nacimientoId: UUID,
    public readonly tipo: EstadoCertificado
  ) {}
  
  public static fromDTO(dto: EmitirCertificadoDTO): EmitirCertificadoCommand {
    return new EmitirCertificadoCommand(
      dto.nacimiento_id,
      dto.tipo as EstadoCertificado
    );
  }
}

// application/dtos/verificar-dna.command.ts
export class VerificarDNACommand {
  constructor(
    public readonly nacimientoId: UUID,
    public readonly laboratorioId: UUID,
    public readonly veterinarioDID: DID,
    public readonly consentimiento: Consentimiento,
    public readonly resultado: ResultadoDNA
  ) {}
  
  public static fromDTO(dto: VerificarDNADTO, actor: ActorContext): VerificarDNACommand {
    return new VerificarDNACommand(
      dto.nacimiento_id,
      dto.laboratorio_id,
      dto.veterinario_did,
      Consentimiento.fromDTO(dto.consentimiento),
      ResultadoDNA.fromDTO(dto.resultado)
    );
  }
}

// application/dtos/nacimiento-response.dto.ts
export class NacimientoResponse {
  constructor(
    public readonly id: UUID,
    public readonly equinoId: UUID,
    public readonly madreId: UUID,
    public readonly padreId: UUID,
    public readonly fechaNacimiento: Date,
    public readonly lugarNacimiento: string,
    public readonly sexo: SexoEnum,
    public readonly raza: string,
    public readonly uelnProvisional: string,
    public readonly codigoCaso: string,
    public readonly estado: EstadoNacimiento,
    public readonly certificado?: CertificadoResponse,
    public readonly validacionGenealogica?: ValidacionResponse,
    public readonly verificacionDNA?: VerificacionResponse
  ) {}
  
  public static fromEntity(nacimiento: Nacimiento): NacimientoResponse {
    return new NacimientoResponse(
      nacimiento.id,
      nacimiento.equinoId,
      nacimiento.madreId,
      nacimiento.padreId,
      nacimiento.fechaNacimiento.fecha,
      nacimiento.lugarNacimiento.descripcion,
      nacimiento.sexo.valor,
      nacimiento.raza.nombre,
      nacimiento.uelnProvisional.codigo,
      nacimiento.codigoCaso.codigo,
      nacimiento.estado
    );
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-nacimiento.repository.ts
import { NacimientoRepository } from '../../domain/ports/nacimiento-repository.port';
import { Nacimiento } from '../../domain/entities/nacimiento.entity';
import { Pool } from 'pg';

export class PostgreSQLNacimientoRepository implements NacimientoRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(nacimiento: Nacimiento): Promise<Result<void, Error>> {
    const client = await this.pool.connect();
    
    try {
      await client.query('BEGIN');
      
      const query = `
        INSERT INTO uma.nacimientos (
          id, equino_id, madre_id, padre_id,
          fecha_nacimiento, lugar_nacimiento, sexo, raza,
          color_capa, caracteristicas_distintivas,
          ueln_provisional, codigo_caso, estado,
          notificado_senasa, notificado_stud_books,
          notificacion_senasa_pendiente, tenant_id, version
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10,
          $11, $12, $13, $14, $15, $16, $17, $18
        )
        ON CONFLICT (id) DO UPDATE SET
          estado = EXCLUDED.estado,
          notificado_senasa = EXCLUDED.notificado_senasa,
          notificado_stud_books = EXCLUDED.notificado_stud_books,
          notificacion_senasa_pendiente = EXCLUDED.notificacion_senasa_pendiente,
          version = EXCLUDED.version,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        nacimiento.id,
        nacimiento.equinoId,
        nacimiento.madreId,
        nacimiento.padreId,
        nacimiento.fechaNacimiento.fecha,
        nacimiento.lugarNacimiento.descripcion,
        nacimiento.sexo.valor,
        nacimiento.raza.codigo,
        nacimiento.colorCapa?.codigo || null,
        nacimiento.caracteristicasDistintivas?.descripcion || null,
        nacimiento.uelnProvisional.codigo,
        nacimiento.codigoCaso.codigo,
        nacimiento.estado,
        nacimiento.notificadoSENASA || false,
        nacimiento.notificadoStudBooks || false,
        nacimiento.notificacionSENASAPendiente || false,
        nacimiento.tenantId,
        nacimiento.version,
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
  
  public async findById(id: UUID): Promise<Result<Nacimiento, Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.nacimientos WHERE id = $1',
      [id]
    );
    
    if (result.rows.length === 0) {
      return Result.fail(new NacimientoNoEncontradoError(id));
    }
    
    return Result.ok(this.mapRowToEntity(result.rows[0]));
  }
  
  public async findByEquinoId(equinoId: UUID): Promise<Result<Nacimiento[], Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.nacimientos WHERE equino_id = $1 ORDER BY fecha_nacimiento DESC',
      [equinoId]
    );
    
    return Result.ok(result.rows.map(row => this.mapRowToEntity(row)));
  }
  
  public async findByUeln(ueln: UELNProvisional): Promise<Result<Nacimiento, Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.nacimientos WHERE ueln_provisional = $1',
      [ueln.codigo]
    );
    
    if (result.rows.length === 0) {
      return Result.fail(new NacimientoNoEncontradoError(ueln.codigo));
    }
    
    return Result.ok(this.mapRowToEntity(result.rows[0]));
  }
  
  public async findByCodigoCaso(codigo: CodigoCaso): Promise<Result<Nacimiento, Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.nacimientos WHERE codigo_caso = $1',
      [codigo.codigo]
    );
    
    if (result.rows.length === 0) {
      return Result.fail(new NacimientoNoEncontradoError(codigo.codigo));
    }
    
    return Result.ok(this.mapRowToEntity(result.rows[0]));
  }
  
  public async findByMadreId(madreId: UUID): Promise<Result<Nacimiento[], Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.nacimientos WHERE madre_id = $1 ORDER BY fecha_nacimiento DESC',
      [madreId]
    );
    
    return Result.ok(result.rows.map(row => this.mapRowToEntity(row)));
  }
  
  public async findByPadreId(padreId: UUID): Promise<Result<Nacimiento[], Error>> {
    const result = await this.pool.query(
      'SELECT * FROM uma.nacimientos WHERE padre_id = $1 ORDER BY fecha_nacimiento DESC',
      [padreId]
    );
    
    return Result.ok(result.rows.map(row => this.mapRowToEntity(row)));
  }
  
  private mapRowToEntity(row: any): Nacimiento {
    return Nacimiento.fromPersistence(row);
  }
}
```

### 8.2. Client Adapters

#### **StudBookClient**

```typescript
// infrastructure/clients/stud-book.client.ts
export class StudBookClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async validarGenealogia(
    nacimiento: Nacimiento,
    options: RequestOptions = {}
  ): Promise<Result<StudBookResponse, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/studbook/validate`,
        {
          nacimientoId: nacimiento.id,
          equinoId: nacimiento.equinoId,
          madreId: nacimiento.madreId,
          padreId: nacimiento.padreId,
          raza: nacimiento.raza.codigo,
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': options.requestId || uuidv4(),
            'X-Payload-Signature': this.signPayload(nacimiento),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json',
          },
          timeout: options.timeout || 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new StudBookValidationError(response.status));
      }
      
      return Result.ok(StudBookResponse.fromPersistence(response.data));
    } catch (error) {
      return Result.fail(new StudBookClientError(error));
    }
  }
  
  public async notifyRegistro(
    nacimiento: Nacimiento
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/studbook/notify`,
        {
          nacimientoId: nacimiento.id,
          equinoId: nacimiento.equinoId,
          uelnProvisional: nacimiento.uelnProvisional.codigo,
          codigoCaso: nacimiento.codigoCaso.codigo,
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
  
  private signPayload(nacimiento: Nacimiento): string {
    const payload = JSON.stringify({
      nacimientoId: nacimiento.id,
      equinoId: nacimiento.equinoId,
      timestamp: new Date().toISOString(),
    });
    
    return crypto.createHmac('sha256', this.apiKey).update(payload).digest('hex');
  }
}
```

#### **DNALabClient**

```typescript
// infrastructure/clients/dna-lab.client.ts
export class DNALabClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async processSamples(
    muestras: MuestrasDNA,
    options: RequestOptions = {}
  ): Promise<Result<JobId, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/dna/process`,
        muestras,
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
          timeout: options.timeout || 5000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new DNALabProcessError(response.status));
      }
      
      return Result.ok(response.data.jobId);
    } catch (error) {
      return Result.fail(new DNALabClientError(error));
    }
  }
  
  public async receiveResult(
    jobId: JobId
  ): Promise<Result<ResultadoDNA, Error>> {
    try {
      const response = await this.httpClient.get(
        `${this.baseUrl}/v1/dna/result/${jobId}`,
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
          },
          timeout: 5000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new DNALabResultError(response.status));
      }
      
      return Result.ok(ResultadoDNA.fromPersistence(response.data));
    } catch (error) {
      return Result.fail(new DNALabClientError(error));
    }
  }
}
```

#### **SENASAClient**

```typescript
// infrastructure/clients/senasa.client.ts
export class SENASAClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async notifyNacimiento(
    nacimiento: Nacimiento
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/senasa/nacimientos`,
        {
          nacimientoId: nacimiento.id,
          equinoId: nacimiento.equinoId,
          uelnProvisional: nacimiento.uelnProvisional.codigo,
          codigoCaso: nacimiento.codigoCaso.codigo,
          fechaNacimiento: nacimiento.fechaNacimiento.fecha.toISOString(),
          lugarNacimiento: nacimiento.lugarNacimiento.descripcion,
          sexo: nacimiento.sexo.valor,
          raza: nacimiento.raza.codigo,
          madreId: nacimiento.madreId,
          padreId: nacimiento.padreId,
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
    if (event instanceof NacimientoRegistrado) {
      return 'uma.nacimientos.registrados';
    } else if (event instanceof CertificadoEmitido) {
      return 'uma.nacimientos.certificados';
    } else if (event instanceof GenealogiaValidada) {
      return 'uma.nacimientos.genealogias';
    } else if (event instanceof DNAVerificado) {
      return 'uma.nacimientos.dna';
    } else if (event instanceof ValidacionManualRequerida) {
      return 'uma.nacimientos.validaciones.manuales';
    } else if (event instanceof CertificadoTemporalEmitido) {
      return 'uma.nacimientos.certificados.temporales';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/nacimiento.controller.ts
import { Controller, Post, Get, Param, Body, Headers, Query } from '@nestjs/common';
import { NacimientoRegistrationCoordinator } from '../../application/services/nacimiento-registration-coordinator.service';
import { RegistrarNacimientoDTO } from '../dtos/registrar-nacimiento.dto';
import { EmitirCertificadoDTO } from '../dtos/emitir-certificado.dto';
import { VerificarDNADTO } from '../dtos/verificar-dna.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/nacimientos')
export class NacimientoController {
  constructor(
    private readonly coordinator: NacimientoRegistrationCoordinator
  ) {}
  
  @Post('registrar')
  async registrar(
    @Body() dto: RegistrarNacimientoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = RegistrarNacimientoCommand.fromDTO(
      dto,
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.registrarNacimiento(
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
    const result = await this.coordinator.consultarNacimiento(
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
    const filtros = FiltrosNacimiento.fromQueryParams(queryParams);
    
    const result = await this.coordinator.listarNacimientos(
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
  
  @Post(':id/certificado')
  async emitirCertificado(
    @Param('id') id: string,
    @Body() dto: EmitirCertificadoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = EmitirCertificadoCommand.fromDTO({
      ...dto,
      nacimiento_id: id,
    });
    
    const result = await this.coordinator.emitirCertificado(
      id,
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
  
  @Post(':id/dna')
  async verificarDNA(
    @Param('id') id: string,
    @Body() dto: VerificarDNADTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = VerificarDNACommand.fromDTO(
      { ...dto, nacimiento_id: id },
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.verificarDNA(
      id,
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
  
  @Post(':id/validar-genealogia')
  async validarGenealogia(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.validarGenealogia(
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
  
  @Get(':id/audit-trail')
  async consultarAuditTrail(
    @Param('id') id: string,
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const filtros = AuditFiltros.fromQueryParams(queryParams);
    
    const result = await this.coordinator.consultarAuditTrail(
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
  
  private mapError(error: Error): Response {
    if (error instanceof NacimientoNoEncontradoError) {
      return { status: 404, body: { code: 'NACIMIENTO_NO_ENCONTRADO', message: error.message } };
    } else if (error instanceof DuplicadoDetectadoError) {
      return { status: 409, body: { code: 'DUPLICADO_DETECTADO', message: error.message } };
    } else if (error instanceof FechaNacimientoInvalidaError) {
      return { status: 400, body: { code: 'FECHA_NACIMIENTO_INVALIDA', message: error.message } };
    } else if (error instanceof EquinosIgualesError) {
      return { status: 400, body: { code: 'EQUINOS_IGUALES', message: error.message } };
    } else if (error instanceof RazasIncompatiblesError) {
      return { status: 400, body: { code: 'RAZAS_INCOMPATIBLES', message: error.message } };
    } else if (error instanceof ValidacionGenealogicaRequeridaError) {
      return { status: 400, body: { code: 'VALIDACION_GENEALOGICA_REQUERIDA', message: error.message } };
    } else if (error instanceof ResultadoDNAInvalidoError) {
      return { status: 400, body: { code: 'RESULTADO_DNA_INVALIDO', message: error.message } };
    } else if (error instanceof LaboratorioNoCertificadoError) {
      return { status: 400, body: { code: 'LABORATORIO_NO_CERTIFICADO', message: error.message } };
    } else if (error instanceof VeterinarioSinDIDError) {
      return { status: 400, body: { code: 'VETERINARIO_SIN_DID', message: error.message } };
    } else if (error instanceof ConsentimientoInvalidoError) {
      return { status: 400, body: { code: 'CONSENTIMIENTO_INVALIDO', message: error.message } };
    } else if (error instanceof StudBookValidationError) {
      return { status: 502, body: { code: 'STUD_BOOK_VALIDATION_ERROR', message: error.message } };
    } else if (error instanceof SENASANotifyError) {
      return { status: 502, body: { code: 'SENASA_NOTIFY_ERROR', message: error.message } };
   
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

| Patrón | Aplicación en UC06 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | Equino controla registro de nacimiento | Consistencia transaccional |
| **Entity** | Nacimiento, CertificadoNacimiento, etc. | Identidad única y ciclo de vida |
| **Value Object** | UELNProvisional, CodigoCaso, etc. | Inmutabilidad y validación encapsulada |
| **Domain Event** | NacimientoRegistrado, CertificadoEmitido, etc. | Desacoplamiento y audit trail |
| **Repository** | NacimientoRepository, CertificadoRepository | Abstracción de persistencia |
| **Factory** | NacimientoFactory, CertificadoFactory | Creación compleja encapsulada |
| **Service (Domain)** | GenealogiaService, DNAAuditService | Lógica de dominio reutilizable |
| **Service (Application)** | NacimientoRegistrationCoordinator, CertificateIssuer | Orquestación de casos de uso |
| **Specification** | NacimientoValido, PadresCompatibles, etc. | Validaciones reutilizables |
| **Strategy** | Validadores específicos por tipo de stud book | Extensibilidad sin modificación |
| **Circuit Breaker** | StudBookValidator, SENASANotifier | Resiliencia ante fallos externos |
| **Unit of Work** | PersistenceManager para transacciones ACID | Atomicidad |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | AuditEntry con triggers de prevención | Inmutabilidad y audit trail |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Builder** | NacimientoBuilder, CertificadoBuilder | Construcción compleja |
| **Adapter** | StudBookClient, SENASAClient, DNALabClient | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Format → Parents → Compatibility → Duplicates) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Fallback** | FallbackManager con 3 fallbacks | Resiliencia |
| **Bidirectional Integration** | UMA05Integration, UMA11Integration | Integración con otros UCs |

### 10.2. Patrones Específicos de UC06

#### **CRUD Managers Pattern**

```typescript
// Patrón específico para separar responsabilidades CRUD
abstract class CRUDManager {
  constructor(
    protected readonly nacimientoRepo: NacimientoRepository,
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

class CertificateIssuer extends CRUDManager {
  public async execute(
    nacimiento: Nacimiento
  ): Promise<Result<CertificadoNacimiento, Error>> {
    // Lógica específica de emisión de certificado
  }
}

class StudBookValidator extends CRUDManager {
  public async execute(
    nacimiento: Nacimiento
  ): Promise<Result<ValidacionGenealogica, Error>> {
    // Lógica específica de validación con stud book
  }
}

class DNAVerificationService extends CRUDManager {
  public async execute(
    nacimiento: Nacimiento,
    resultado: ResultadoDNA
  ): Promise<Result<VerificacionDNA, Error>> {
    // Lógica específica de verificación DNA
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
    private readonly studBookVal: StudBookValidator,
    private readonly notifSvc: NotificationService,
    private readonly certIssuer: CertificateIssuer
  ) {}
  
  public async handleStudBookFallback(
    nacimiento: Nacimiento
  ): Promise<Result<ValidacionGenealogica, Error>> {
    // Fallback a validación manual
    const ticket = await this.studBookVal.createManualValidationTicket(
      nacimiento,
      'Stud book no disponible'
    );
    
    if (ticket.isFailure) return Result.fail(ticket.error);
    
    const validacion = ValidacionGenealogica.crear(nacimiento.id, null);
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    validacion.value.marcarPendienteManual();
    validacion.value.ticketValidacionManual = ticket.value;
    
    return Result.ok(validacion.value);
  }
  
  public async handleSENASAFallback(
    nacimiento: Nacimiento
  ): Promise<Result<void, Error>> {
    // Fallback a notificación diferida
    const reintentos = [
      { delay: 60 * 1000, intento: 1 },
      { delay: 5 * 60 * 1000, intento: 2 },
      { delay: 15 * 60 * 1000, intento: 3 },
      { delay: 60 * 60 * 1000, intento: 4 },
      { delay: 6 * 60 * 60 * 1000, intento: 5 },
    ];
    
    for (const reintento of reintentos) {
      await this.jobSvc.scheduleRetryJob(
        `reintentar-notificacion-senasa-${nacimiento.id}-${reintento.intento}`,
        { nacimientoId: nacimiento.id, intento: reintento.intento },
        reintento.delay
      );
    }
    
    return Result.ok(undefined);
  }
  
  public async handleKIZUSHIFallback(
    nacimiento: Nacimiento
  ): Promise<Result<CertificadoNacimiento, Error>> {
    // Fallback a certificado temporal
    const certificado = await this.certIssuer.issueTemporaryCertificate(nacimiento);
    if (certificado.isFailure) return Result.fail(certificado.error);
    
    await this.jobSvc.scheduleRetryJob(
      `reintentar-certificado-${certificado.value.id}`,
      { certificadoId: certificado.value.id },
      60 * 60 * 1000 // 1 hora
    );
    
    return Result.ok(certificado.value);
  }
}
```

#### **Bidirectional Integration Pattern**

```typescript
// Integración bidireccional con UMA-05 y UMA-11
class UMA05Integration {
  constructor(
    private readonly uma05Client: UMA05Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async detectDuplicates(
    nacimiento: Nacimiento
  ): Promise<Result<boolean, Error>> {
    try {
      const result = await this.uma05Client.detectarDuplicados(nacimiento);
      
      if (result.isFailure) {
        // Fallback a detección local
        return this.detectDuplicatesLocal(nacimiento);
      }
      
      return Result.ok(result.value.duplicadoDetectado);
    } catch (error) {
      // Fallback a detección local
      return this.detectDuplicatesLocal(nacimiento);
    }
  }
  
  private async detectDuplicatesLocal(
    nacimiento: Nacimiento
  ): Promise<Result<boolean, Error>> {
    // Detección local básica
    const existentes = await this.nacimientoRepo.findByUeln(nacimiento.uelnProvisional);
    
    if (existentes.isFailure) return Result.fail(existentes.error);
    
    return Result.ok(existentes.value.length > 0);
  }
}

class UMA11Integration {
  constructor(
    private readonly uma11Client: UMA11Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async registerInUMA11(
    genealogia: Genealogia
  ): Promise<Result<void, Error>> {
    try {
      const result = await this.uma11Client.registrarGenealogia(genealogia);
      
      if (result.isFailure) {
        // Bufferizar para reintento
        await this.fallbackMgr.bufferGenealogía(genealogia);
        return Result.fail(result.error);
      }
      
      genealogia.registrarEnUMA11();
      
      return Result.ok(undefined);
    } catch (error) {
      // Bufferizar para reintento
      await this.fallbackMgr.bufferGenealogía(genealogia);
      return Result.fail(error);
    }
  }
}
```

---

## 11. Relaciones entre Clases

### 11.1. Diagrama de Relaciones

```plantuml
@startuml UC06_Class_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre Clases — UC06 (疾風)

Equino "1" *-- "0..*" Nacimiento : "registra"
Equino "1" *-- "0..*" CertificadoNacimiento : "emite"
Equino "1" *-- "0..*" ValidacionGenealogica : "valida"
Equino "1" *-- "0..*" VerificacionDNA : "verifica"
Equino "1" *-- "0..*" Genealogia : "registra genealogía"

Nacimiento "1" -- "1" UELNProvisional : "tiene"
Nacimiento "1" -- "1" CodigoCaso : "tiene"
Nacimiento "1" -- "1" FechaNacimiento : "tiene"
Nacimiento "1" -- "1" LugarNacimiento : "tiene"
Nacimiento "1" -- "1" Sexo : "tiene"
Nacimiento "1" -- "1" Raza : "tiene"
Nacimiento "0..1" -- "0..1" ColorCapa : "tiene"
Nacimiento "0..1" -- "0..*" Foto : "tiene"

CertificadoNacimiento "1" -- "1" FirmaHibrida : "firmado con"

ValidacionGenealogica "1" -- "1" AuditEntry : "firmado con"

VerificacionDNA "0..1" -- "0..1" ResultadoDNA : "tiene"
VerificacionDNA "1" -- "1" AuditEntry : "firmado con"

Genealogia "1" -- "1" Equino : "hijo"
Genealogia "1" -- "1" Equino : "madre"
Genealogia "1" -- "1" Equino : "padre"

NacimientoRegistrationCoordinator --> AuthenticationValidator
NacimientoRegistrationCoordinator --> AuthorizationValidator
NacimientoRegistrationCoordinator --> ParentValidator
NacimientoRegistrationCoordinator --> CompatibilityValidator
NacimientoRegistrationCoordinator --> UELNGenerator
NacimientoRegistrationCoordinator --> CodigoCasoGenerator
NacimientoRegistrationCoordinator --> StudBookValidator
NacimientoRegistrationCoordinator --> DNAVerificationService
NacimientoRegistrationCoordinator --> CertificateIssuer
NacimientoRegistrationCoordinator --> GenealogyService
NacimientoRegistrationCoordinator --> UMA05Integration
NacimientoRegistrationCoordinator --> UMA11Integration
NacimientoRegistrationCoordinator --> FallbackManager
NacimientoRegistrationCoordinator --> AuditTrailManager
NacimientoRegistrationCoordinator --> PersistenceManager
NacimientoRegistrationCoordinator --> EventPublisher
NacimientoRegistrationCoordinator --> SealingManager
NacimientoRegistrationCoordinator --> StakeholderNotifier

StudBookValidator --> FallbackManager
DNAVerificationService --> DNADataEncryption
DNAVerificationService --> ZKPGenerator
DNAVerificationService --> ConsentValidator
CertificateIssuer --> FallbackManager
GenealogyService --> UMA11Integration
UMA05Integration --> UMA05Client
UMA11Integration --> UMA11Client
FallbackManager --> JobSchedulerService
NotificationService --> SENASAClient
NotificationService --> StudBookClient
StakeholderNotifier --> NOTIFYClient
StakeholderNotifier --> SENASAClient
StakeholderNotifier --> StudBookClient

PersistenceManager --> NacimientoRepository
PersistenceManager --> CertificadoRepository
PersistenceManager --> ValidacionGenealogicaRepository
PersistenceManager --> VerificacionDNARepository
PersistenceManager --> GenealogiaRepository
EventPublisher ..|> KafkaEventPublisher
SealingManager --> KIZUSHIClient
AuditTrailManager --> KIZUSHIClient

@enduml
```

### 11.2. Tipos de Relaciones

| Relación | Tipo | Cardinalidad | Descripción |
|----------|------|--------------|-------------|
| **Equino → Nacimiento** | Composición | 0..* | Un equino tiene múltiples nacimientos |
| **Equino → CertificadoNacimiento** | Composición | 0..* | Un equino tiene múltiples certificados |
| **Equino → ValidacionGenealogica** | Composición | 0..* | Un equino tiene múltiples validaciones |
| **Equino → VerificacionDNA** | Composición | 0..* | Un equino tiene múltiples verificaciones DNA |
| **Equino → Genealogia** | Composición | 0..* | Un equino tiene múltiples genealogías |
| **Nacimiento → UELNProvisional** | Asociación | 1..1 | Un nacimiento tiene un UELN provisional |
| **Nacimiento → CodigoCaso** | Asociación | 1..1 | Un nacimiento tiene un código de caso |
| **Nacimiento → FechaNacimiento** | Asociación | 1..1 | Un nacimiento tiene una fecha |
| **Nacimiento → LugarNacimiento** | Asociación | 1..1 | Un nacimiento tiene un lugar |
| **Nacimiento → Sexo** | Asociación | 1..1 | Un nacimiento tiene un sexo |
| **Nacimiento → Raza** | Asociación | 1..1 | Un nacimiento tiene una raza |
| **Nacimiento → ColorCapa** | Asociación | 0..1 | Un nacimiento puede tener un color |
| **Nacimiento → Foto** | Asociación | 0..* | Un nacimiento puede tener múltiples fotos |
| **CertificadoNacimiento → FirmaHibrida** | Asociación | 1..1 | Un certificado tiene una firma PQC |
| **ValidacionGenealogica → AuditEntry** | Asociación | 1..1 | Una validación tiene un audit entry |
| **VerificacionDNA → ResultadoDNA** | Asociación | 0..1 | Una verificación puede tener un resultado |
| **VerificacionDNA → AuditEntry** | Asociación | 1..1 | Una verificación tiene un audit entry |
| **Genealogia → Equino (hijo)** | Asociación | 1..1 | Una genealogía tiene un hijo |
| **Genealogia → Equino (madre)** | Asociación | 1..1 | Una genealogía tiene una madre |
| **Genealogia → Equino (padre)** | Asociación | 1..1 | Una genealogía tiene un padre |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc06-invariants.ts
export class InvarianteUC06 {
  // INV-UC06-001: Fecha de nacimiento válida
  public static asegurarFechaNacimientoValida(fecha: FechaNacimiento): void {
    if (!fecha.validar()) {
      throw new InvarianteVioladoError(`Fecha de nacimiento inválida: ${fecha.fecha}`);
    }
  }
  
  // INV-UC06-002: Padres activos
  public static asegurarPadresActivos(madre: Equino, padre: Equino): void {
    if (madre.estadoVital.valor !== 'Activo') {
      throw new InvarianteVioladoError(`Madre debe estar en estado Activo, recibido: ${madre.estadoVital}`);
    }
    if (padre.estadoVital.valor !== 'Activo') {
      throw new InvarianteVioladoError(`Padre debe estar en estado Activo, recibido: ${padre.estadoVital}`);
    }
  }
  
  // INV-UC06-003: Padres con identificadores
  public static asegurarPadresConIdentificadores(madre: Equino, padre: Equino): void {
    if (madre.identificadores.filter(i => i.estadoVerificacion.esVerificado()).length === 0) {
      throw new InvarianteVioladoError('Madre debe tener identificadores verificados');
    }
    if (padre.identificadores.filter(i => i.estadoVerificacion.esVerificado()).length === 0) {
      throw new InvarianteVioladoError('Padre debe tener identificadores verificados');
    }
  }
  
  // INV-UC06-004: UELN provisional único
  public static async asegurarUELNUnico(ueln: UELNProvisional, repo: NacimientoRepository): Promise<void> {
    const existente = await repo.findByUeln(ueln);
    if (existente.isFailure) return;
    if (existente.value) {
      throw new InvarianteVioladoError(`UELN provisional ya existe: ${ueln.codigo}`);
    }
  }
  
  // INV-UC06-005: Código de caso único
  public static async asegurarCodigoCasoUnico(codigo: CodigoCaso, repo: NacimientoRepository): Promise<void> {
    const existente = await repo.findByCodigoCaso(codigo);
    if (existente.isFailure) return;
    if (existente.value) {
      throw new InvarianteVioladoError(`Código de caso ya existe: ${codigo.codigo}`);
    }
  }
  
  // INV-UC06-006: Compatibilidad de razas
  public static asegurarCompatibilidadRazas(madre: Equino, padre: Equino): void {
    if (!madre.raza.esCompatibleCon(padre.raza)) {
      throw new InvarianteVioladoError(`Razas incompatibles: ${madre.raza.nombre} y ${padre.raza.nombre}`);
    }
  }
  
  // INV-UC06-007: Audit trail completo
  public static asegurarAuditTrailCompleto(auditEntries: AuditEntry[], operacionesRealizadas: number): void {
    if (auditEntries.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC06-008: Eventos sellados
  public static asegurarEventosSellados(eventos: DomainEvent[]): void {
    const sinFirmar = eventos.filter(e => !e.firmaPQC || !e.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }
  
  // INV-UC06-009: DNA results cifrados
  public static asegurarDNACifrado(verificacion: VerificacionDNA): void {
    if (!verificacion.datosCifrados.encrypted) {
      throw new InvarianteVioladoError('Datos DNA deben estar cifrados');
    }
  }
  
  // INV-UC06-010: Fotos cifradas
  public static asegurarFotosCifradas(fotos: Foto[]): void {
    const sinCifrar = fotos.filter(f => !f.cifrada);
    if (sinCifrar.length > 0) {
      throw new InvarianteVioladoError('Todas las fotos deben estar cifradas');
    }
  }
  
  // INV-UC06-011: Certificado con firma PQC
  public static asegurarCertificadoFirmado(certificado: CertificadoNacimiento): void {
    if (!certificado.firmaPQC || !certificado.firmaPQC.valida()) {
      throw new InvarianteVioladoError('Certificado debe tener firma PQC válida');
    }
  }
  
  // INV-UC06-012: Tenant isolation
  public static asegurarTenantIsolation(nacimiento: Nacimiento, equino: Equino): void {
    if (nacimiento.tenantId !== equino.tenantId) {
      throw new InvarianteVioladoError('Nacimiento debe pertenecer al mismo tenant que el equino');
    }
  }
  
  // INV-UC06-013: Detección de duplicados
  public static asegurarDeteccionDuplicados(nacimiento: Nacimiento, uma05: UMA05Integration): void {
    // Se valida a nivel de aplicación
  }
  
  // INV-UC06-014: Registro en UMA-11
  public static asegurarRegistroUMA11(genealogia: Genealogia): void {
    if (!genealogia.validadaPorUMA11) {
      throw new InvarianteVioladoError('Genealogía debe estar registrada en UMA-11');
    }
  }
  
  // INV-UC06-015: Consentimiento DNA
  public static asegurarConsentimientoDNA(verificacion: VerificacionDNA): void {
    if (!verificacion.consentimientoValido) {
      throw new InvarianteVioladoError('Verificación DNA requiere consentimiento explícito');
    }
  }
  
  // INV-UC06-016: Certificado temporal limitado
  public static asegurarCertificadoTemporalLimitado(certificado: CertificadoNacimiento): void {
    if (certificado.esTemporal()) {
      const diasValidez = (certificado.fechaExpiracion.getTime() - certificado.fechaEmision.getTime()) / (1000 * 60 * 60 * 24);
      if (diasValidez > 30) {
        throw new InvarianteVioladoError(`Certificado temporal no puede tener validez > 30 días, recibido: ${diasValidez}`);
      }
    }
  }
  
  // INV-UC06-017: Validación genealógica completa
  public static asegurarValidacionGenealogicaCompleta(nacimiento: Nacimiento): void {
    if (!nacimiento.validacionGenealogica) {
      throw new InvarianteVioladoError('Nacimiento debe tener validación genealógica');
    }
  }
  
  // INV-UC06-018: Notificación a SENASA
  public static asegurarNotificacionSENASA(nacimiento: Nacimiento): void {
    if (!nacimiento.notificadoSENASA) {
      throw new InvarianteVioladoError('Nacimiento debe ser notificado a SENASA');
    }
  }
  
  // INV-UC06-019: Notificación a stud books
  public static asegurarNotificacionStudBooks(nacimiento: Nacimiento): void {
    if (!nacimiento.notificadoStudBooks) {
      throw new InvarianteVioladoError('Nacimiento debe ser notificado a stud books');
    }
  }
  
  // INV-UC06-020: Job de reintento para certificados temporales
  public static asegurarJobReintentoCertificado(certificado: CertificadoNacimiento): void {
    if (certificado.esTemporal() && !certificado.jobReintento) {
      throw new InvarianteVioladoError('Certificado temporal debe tener job de reintento');
    }
  }
  
  // INV-UC06-021: Job de reintento para notificaciones SENASA
  public static asegurarJobReintentoSENASA(nacimiento: Nacimiento): void {
    if (nacimiento.notificacionSENASAPendiente && !nacimiento.jobReintento) {
      throw new InvarianteVioladoError('Notificación SENASA pendiente debe tener job de reintento');
    }
  }
  
  // INV-UC06-022: Ticket de validación manual
  public static asegurarTicketValidacionManual(validacion: ValidacionGenealogica): void {
    if (validacion.estado === EstadoValidacionGenealogica.PendienteManual && !validacion.ticketValidacionManual) {
      throw new InvarianteVioladoError('Validación pendiente manual debe tener ticket');
    }
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc06-business-rules.ts
export class ReglasNegocioUC06 {
  // BR-UC06-001: Registro completo de nacimiento
  public static async registrarNacimientoCompleto(
    equino: Equino,
    madre: Equino,
    padre: Equino,
    datos: DatosNacimiento,
    nacimientoRepository: NacimientoRepository
  ): Promise<Result<Nacimiento, Error>> {
    // Validar invariantes
    InvarianteUC06.asegurarFechaNacimientoValida(datos.fechaNacimiento);
    InvarianteUC06.asegurarPadresActivos(madre, padre);
    InvarianteUC06.asegurarPadresConIdentificadores(madre, padre);
    InvarianteUC06.asegurarCompatibilidadRazas(madre, padre);
    
    // Crear nacimiento
    const nacimiento = Nacimiento.crear(equino.id, madre.id, padre.id, datos);
    if (nacimiento.isFailure) return Result.fail(nacimiento.error);
    
    await nacimientoRepository.save(nacimiento.value);
    
    return Result.ok(nacimiento.value);
  }
  
  // BR-UC06-004: Validación con stud books
  public static async validarConStudBooks(
    nacimiento: Nacimiento,
    studBookService: StudBookService,
    validacionRepository: ValidacionGenealogicaRepository
  ): Promise<Result<ValidacionGenealogica, Error>> {
    const validacion = ValidacionGenealogica.crear(nacimiento.id, null);
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    try {
      const resultado = await studBookService.validarGenealogia(nacimiento);
      
      if (resultado.isFailure) {
        // Fallback a validación manual
        await validacion.value.marcarPendienteManual();
        await validacionRepository.save(validacion.value);
        return Result.ok(validacion.value);
      }
      
      await validacion.value.completarValidacion(
        resultado.value.purezaRaza,
        resultado.value.lineasSangre
      );
      
      await validacionRepository.save(validacion.value);
      
      return Result.ok(validacion.value);
    } catch (error) {
      // Stud book no disponible
      await validacion.value.marcarPendienteManual();
      await validacionRepository.save(validacion.value);
      return Result.ok(validacion.value);
    }
  }
  
  // BR-UC06-005: Verificación DNA opcional
  public static async verificarDNA(
    nacimiento: Nacimiento,
    laboratorioId: UUID,
    veterinarioDID: DID,
    consentimiento: Consentimiento,
    verificacionRepository: VerificacionDNARepository
  ): Promise<Result<VerificacionDNA, Error>> {
    // Validar consentimiento (GDPR Art. 9)
    if (!consentimiento.valido) {
      return Result.fail(new ConsentimientoInvalidoError());
    }
    
    const verificacion = VerificacionDNA.crear(nacimiento.id, laboratorioId, veterinarioDID);
    if (verificacion.isFailure) return Result.fail(verificacion.error);
    
    await verificacionRepository.save(verificacion.value);
    
    return Result.ok(verificacion.value);
  }
  
  // BR-UC06-006: Emisión de certificado con validez legal
  public static async emitirCertificado(
    nacimiento: Nacimiento,
    kizushiClient: KIZUSHIClient,
    certificadoRepository: CertificadoRepository
  ): Promise<Result<CertificadoNacimiento, Error>> {
    const certificado = CertificadoNacimiento.crear(nacimiento.id, nacimiento.equinoId, EstadoCertificado.Permanente);
    if (certificado.isFailure) return Result.fail(certificado.error);
    
    try {
      // Intentar sellar con PQC + LTV
      const firma = await kizushiClient.sealWithPQC(certificado.value.contenido);
      const ltvRef = await kizushiClient.storeInWORM(firma.value);
      
      await certificado.value.sellar(firma.value, ltvRef);
      await certificadoRepository.save(certificado.value);
      
      return Result.ok(certificado.value);
    } catch (error) {
      // Fallback a certificado temporal
      const certificadoTemporal = CertificadoNacimiento.crear(nacimiento.id, nacimiento.equinoId, EstadoCertificado.Temporal);
      if (certificadoTemporal.isFailure) return Result.fail(certificadoTemporal.error);
      
      certificadoTemporal.value.fechaExpiracion = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000); // 30 días
      
      await certificadoRepository.save(certificadoTemporal.value);
      
      // Crear job de reintento
      await jobScheduler.schedule({
        name: `reintentar-certificado-${certificadoTemporal.value.id}`,
        executeAt: new Date(Date.now() + 60 * 60 * 1000), // 1 hora
        handler: async () => {
          // Reintentar emisión permanente
        },
      });
      
      return Result.ok(certificadoTemporal.value);
    }
  }
  
  // BR-UC06-008: Integración con UMA-05
  public static async detectarDuplicados(
    nacimiento: Nacimiento,
    uma05Client: UMA05Client
  ): Promise<Result<boolean, Error>> {
    const resultado = await uma05Client.detectarDuplicados(nacimiento);
    
    if (resultado.isFailure) {
      // Fallback a detección local
      return Result.ok(false);
    }
    
    if (resultado.value.duplicadoDetectado) {
      nacimiento.estado = EstadoNacimiento.DuplicadoDetectado;
      return Result.ok(true);
    }
    
    return Result.ok(false);
  }
  
  // BR-UC06-009: Integración con UMA-11
  public static async registrarEnUMA11(
    genealogia: Genealogia,
    uma11Client: UMA11Client
  ): Promise<Result<void, Error>> {
    const resultado = await uma11Client.registrarGenealogia(genealogia);
    
    if (resultado.isFailure) {
      // Bufferizar para reintento
      await bufferService.buffer(genealogia);
      return Result.fail(resultado.error);
    }
    
    genealogia.validadaPorUMA11 = true;
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Registro Completo de Nacimiento

```typescript
// examples/registrar-nacimiento-completo.ts
import { Equino } from '../domain/entities/equino.entity';
import { Nacimiento } from '../domain/entities/nacimiento.entity';
import { NacimientoRegistrationCoordinator } from '../application/services/nacimiento-registration-coordinator.service';
import { RegistrarNacimientoCommand } from '../application/dtos/registrar-nacimiento.command';

async function ejemploRegistroCompleto() {
  // 1. Cargar equinos padres
  const madre = await Equino.load('madre-uuid', equinoRepository);
  const padre = await Equino.load('padre-uuid', equinoRepository);
  
  // 2. Crear equino nacido
  const equinoNacido = Equino.crear({
    nombre: 'Esperanza',
    raza: Raza.crear('Criollo', 'CRI').value,
    sexo: Sexo.crear(SexoEnum.Hembra).value,
    fechaNacimiento: FechaNacimiento.crear(new Date('2026-03-15')).value,
    capa: ColorCapa.crear('Colorado', 'COL').value,
    estadoVital: EstadoVital.crear('NN').value,
    tenantId: 'tenant-123-uuid',
  });
  
  // 3. Crear command
  const command = new RegistrarNacimientoCommand(
    equinoNacido.id,
    madre.id,
    padre.id,
    new Date('2026-03-15'),
    'Refugio Los Aromos, Buenos Aires',
    SexoEnum.Hembra,
    'Criollo',
    'Colorado',
    'Mancha blanca en frente',
    [],
    'ARG',
    2026,
    123,
    456,
    'did:hayate:coordinador-789',
    'tenant-123-uuid'
  );
  
  // 4. Registrar nacimiento
  const coordinator = container.get<NacimientoRegistrationCoordinator>('NacimientoRegistrationCoordinator');
  const actor = new ActorContext('did:hayate:coordinador-789', 'tenant-123-uuid', 'token');
  
  const resultado = await coordinator.registrarNacimiento(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  const nacimiento = resultado.value;
  
  console.log('Nacimiento registrado exitosamente:', nacimiento.id);
  console.log('UELN provisional:', nacimiento.uelnProvisional);
  console.log('Código de caso:', nacimiento.codigoCaso);
  console.log('Certificado:', nacimiento.certificado?.id);
}
```

### 13.2. Ejemplo 2: Verificación DNA Opcional

```typescript
// examples/verificar-dna.ts
import { Nacimiento } from '../domain/entities/nacimiento.entity';
import { ResultadoDNA } from '../domain/value-objects/resultado-dna.vo';
import { DNAVerificationService } from '../application/services/dna-verification.service';

async function ejemploVerificarDNA() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Crear resultado DNA
  const resultado = ResultadoDNA.crear(
    0.99, // 99% de probabilidad de parentesco
    true, // Madre compatible
    true, // Padre compatible
    true, // Laboratorio certificado
    new Date()
  );
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  // 3. Verificar DNA
  const dnaService = container.get<DNAVerificationService>('DNAVerificationService');
  const actor = new ActorContext('did:hayate:veterinario-456', 'tenant-123-uuid', 'token');
  
  const command = new VerificarDNACommand(
    nacimiento.id,
    'laboratorio-uuid',
    'did:hayate:veterinario-456',
    { valido: true, version: '1.0' },
    resultado.value
  );
  
  const verificacionResult = await dnaService.requestVerification(
    nacimiento,
    command.veterinarioDID,
    command.consentimiento
  );
  
  if (verificacionResult.isFailure) {
    console.error('Error:', verificacionResult.error.message);
    return;
  }
  
  // 4. Procesar resultado
  const processResult = await dnaService.processResult(
    verificacionResult.value.id,
    resultado.value
  );
  
  if (processResult.isFailure) {
    console.error('Error:', processResult.error.message);
    return;
  }
  
  console.log('DNA verificado exitosamente:', verificacionResult.value.id);
  console.log('Probabilidad de parentesco:', resultado.value.probabilidadParentesco);
}
```

### 13.3. Ejemplo 3: Fallback a Validación Manual cuando Stud Book no está Disponible

```typescript
// examples/fallback-validacion-manual.ts
import { Nacimiento } from '../domain/entities/nacimiento.entity';
import { StudBookValidator } from '../application/services/stud-book-validator.service';

async function ejemploFallbackValidacionManual() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Intentar validar con stud book
  const studBookVal = container.get<StudBookValidator>('StudBookValidator');
  
  const resultado = await studBookVal.validarGenealogia(nacimiento);
  
  if (resultado.isFailure) {
    console.warn('Stud book no disponible, activando fallback');
    
    // 3. Fallback a validación manual
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const fallbackResult = await fallbackMgr.handleStudBookFallback(nacimiento);
    
    if (fallbackResult.isFailure) {
      console.error('Error en fallback:', fallbackResult.error.message);
      return;
    }
    
    console.log('Validación manual creada:', fallbackResult.value.id);
    console.log('Ticket creado:', fallbackResult.value.ticketValidacionManual);
  } else {
    console.log('Validación con stud book exitosa:', resultado.value.id);
  }
}
```

### 13.4. Ejemplo 4: Certificado Temporal cuando KIZUSHI no está Disponible

```typescript
// examples/certificado-temporal.ts
import { Nacimiento } from '../domain/entities/nacimiento.entity';
import { CertificateIssuer } from '../application/services/certificate-issuer.service';

async function ejemploCertificadoTemporal() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Intentar emitir certificado permanente
  const certIssuer = container.get<CertificateIssuer>('CertificateIssuer');
  
  const resultado = await certIssuer.issueCertificate(nacimiento);
  
  if (resultado.isFailure) {
    console.warn('KIZUSHI no disponible, emitiendo certificado temporal');
    
    // 3. Emitir certificado temporal
    const temporalResult = await certIssuer.issueTemporaryCertificate(nacimiento);
    
    if (temporalResult.isFailure) {
      console.error('Error emitiendo certificado temporal:', temporalResult.error.message);
      return;
    }
    
    console.log('Certificado temporal emitido:', temporalResult.value.id);
    console.log('Válido hasta:', temporalResult.value.fechaExpiracion);
  } else {
    console.log('Certificado permanente emitido:', resultado.value.id);
  }
}
```

### 13.5. Ejemplo 5: Integración Bidireccional con UMA-05

```typescript
// examples/integracion-uma05.ts
import { Nacimiento } from '../domain/entities/nacimiento.entity';
import { UMA05Integration } from '../application/services/uma05-integration.service';

async function ejemploIntegracionUMA05() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Solicitar detección de duplicados a UMA-05
  const uma05Int = container.get<UMA05Integration>('UMA05Integration');
  
  const resultado = await uma05Int.detectDuplicates(nacimiento);
  
  if (resultado.isFailure) {
    console.error('Error en integración con UMA-05:', resultado.error.message);
    return;
  }
  
  if (resultado.value) {
    console.log('Duplicado detectado por UMA-05');
    nacimiento.estado = EstadoNacimiento.DuplicadoDetectado;
    await nacimientoRepository.save(nacimiento);
  } else {
    console.log('Sin duplicados detectados, continuando con registro');
  }
}
```

### 13.6. Ejemplo 6: Integración Bidireccional con UMA-11

```typescript
// examples/integracion-uma11.ts
import { Genealogia } from '../domain/entities/genealogia.entity';
import { UMA11Integration } from '../application/services/uma11-integration.service';

async function ejemploIntegracionUMA11() {
  // 1. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  
  // 2. Registrar en UMA-11
  const uma11Int = container.get<UMA11Integration>('UMA11Integration');
  
  const resultado = await uma11Int.registerInUMA11(genealogia);
  
  if (resultado.isFailure) {
    console.warn('UMA-11 no disponible, bufferizando genealogía');
    
    // 3. Bufferizar para reintento
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    await fallbackMgr.bufferGenealogía(genealogia);
    
    console.log('Genealogía bufferizada para reintento posterior');
  } else {
    genealogia.validadaPorUMA11 = true;
    await genealogiaRepository.save(genealogia);
    
    console.log('Genealogía registrada en UMA-11:', genealogia.id);
  }
}
```

### 13.7. Ejemplo 7: Notificación Diferida cuando SENASA no está Disponible

```typescript
// examples/notificacion-diferida-senasa.ts
import { Nacimiento } from '../domain/entities/nacimiento.entity';
import { NotificationService } from '../application/services/notification.service';

async function ejemploNotificacionDiferida() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Intentar notificar a SENASA
  const notifSvc = container.get<NotificationService>('NotificationService');
  
  const resultado = await notifSvc.notifySENASA(nacimiento);
  
  if (resultado.isFailure) {
    console.warn('SENASA no disponible, activando notificación diferida');
    
    // 3. Notificación diferida
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    await fallbackMgr.handleSENASAFallback(nacimiento);
    
    nacimiento.notificacionSENASAPendiente = true;
    await nacimientoRepository.save(nacimiento);
    
    console.log('Notificación diferida programada para SENASA');
  } else {
    nacimiento.notificadoSENASA = true;
    await nacimientoRepository.save(nacimiento);
    
    console.log('SENASA notificado exitosamente');
  }
}
```

### 13.8. Ejemplo 8: Protección Especial de Datos DNA (GDPR Art. 9)

```typescript
// examples/proteccion-datos-dna.ts
import { VerificacionDNA } from '../domain/entities/verificacion-dna.entity';
import { DNADataEncryption } from '../application/services/dna-data-encryption.service';
import { ZKPGenerator } from '../application/services/zkp-generator.service';

async function ejemploProteccionDatosDNA() {
  // 1. Cargar verificación DNA
  const verificacion = await VerificacionDNA.load('verificacion-uuid', verificacionRepository);
  
  // 2. Validar consentimiento (GDPR Art. 9)
  if (!verificacion.consentimientoValido) {
    console.error('Consentimiento DNA no válido');
    return;
  }
  
  // 3. Cifrar datos DNA con AES-256-GCM
  const dnaEnc = container.get<DNADataEncryption>('DNADataEncryption');
  const encryptedData = await dnaEnc.encryptDNAData(verificacion.datosCifrados);
  
  if (encryptedData.isFailure) {
    console.error('Error cifrando datos DNA:', encryptedData.error.message);
    return;
  }
  
  verificacion.datosCifrados = encryptedData.value;
  
  // 4. Generar ZKP proof
  const zkpGen = container.get<ZKPGenerator>('ZKPGenerator');
  const zkpProof = await zkpGen.generateZKPProof(encryptedData.value);
  
  if (zkpProof.isFailure) {
    console.error('Error generando ZKP proof:', zkpProof.error.message);
    return;
  }
  
  verificacion.zkpProof = zkpProof.value;
  
  // 5. Guardar verificación cifrada
  await verificacionRepository.save(verificacion);
  
  // 6. Crear audit entry específico para datos DNA
  const auditEntry = AuditEntry.crear(
    verificacion.veterinarioDID,
    'DNADataProtected',
    verificacion.id
  );
  
  if (auditEntry.isFailure) {
    console.error('Error creando audit entry:', auditEntry.error.message);
    return;
  }
  
  // 7. Firmar audit entry con PQC
  auditEntry.value.firmaPQC = await kizushiClient.signWithPQC(auditEntry.value);
  
  // 8. Guardar audit entry
  await auditRepository.save(auditEntry.value);
  
  console.log('Datos DNA protegidos:', verificacion.id);
  console.log('Cifrado: AES-256-GCM');
  console.log('ZKP proof generado');
  console.log('Audit entry firmado con PQC');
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
| **Nacimiento** | `uma.nacimientos` | Entity table |
| **CertificadoNacimiento** | `uma.certificados_nacimiento` | Entity table |
| **ValidacionGenealogica** | `uma.validaciones_genealogicas` | Entity table |
| **VerificacionDNA** | `uma.verificaciones_dna` | Entity table |
| **Genealogia** | `uma.genealogias` | Entity table |
| **UELNProvisional** | Embedded en `nacimientos.ueln_provisional` | Value object column |
| **CodigoCaso** | Embedded en `nacimientos.codigo_caso` | Value object column |
| **FechaNacimiento** | Embedded en `nacimientos.fecha_nacimiento` | Value object column |
| **LugarNacimiento** | Embedded en `nacimientos.lugar_nacimiento` | Value object column |
| **Sexo** | Embedded en `nacimientos.sexo` | Value object column |
| **Raza** | Embedded en `nacimientos.raza` | Value object column |
| **ColorCapa** | Embedded en `nacimientos.color_capa` | Value object column |
| **CaracteristicasDistintivas** | Embedded en `nacimientos.caracteristicas` | Value object column |
| **Foto** | `uma.fotos_nacimiento` (separada por cifrado) | Value object table |
| **ResultadoDNA** | Embedded en `verificaciones_dna.resultado` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table |
| **FirmaHibrida** | Embedded en `certificados.firma_pqc` | Value object column |

### 14.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en equino_id, madre_id, padre_id |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deleted_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 14.4. Schema de Base de Datos

```sql
-- Schema completo para UC06
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.nacimientos (con optimistic locking)
-- - uma.certificados_nacimiento
-- - uma.validaciones_genealogicas
-- - uma.verificaciones_dna (con cifrado DNA)
-- - uma.genealogias
-- - uma.audit_entries (append-only)

-- Índices críticos:
CREATE UNIQUE INDEX idx_nacimientos_madre_padre_fecha 
    ON uma.nacimientos(madre_id, padre_id, fecha_nacimiento) 
    WHERE deleted_at IS NULL;
CREATE INDEX idx_nacimientos_equino ON uma.nacimientos(equino_id);
CREATE INDEX idx_nacimientos_estado ON uma.nacimientos(estado);
CREATE INDEX idx_certificados_nacimiento ON uma.certificados_nacimiento(nacimiento_id);
CREATE INDEX idx_validaciones_nacimiento ON uma.validaciones_genealogicas(nacimiento_id);
CREATE INDEX idx_verificaciones_nacimiento ON uma.verificaciones_dna(nacimiento_id);
CREATE INDEX idx_genealogias_nacimiento ON uma.genealogias(nacimiento_id);

-- Triggers append-only:
CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

-- Triggers de cifrado DNA:
CREATE TRIGGER verificaciones_dna_encrypt
    BEFORE INSERT OR UPDATE ON uma.verificaciones_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.encrypt_dna_data();

-- Row Level Security:
ALTER TABLE uma.nacimientos ENABLE ROW LEVEL SECURITY;
CREATE POLICY nacimientos_tenant_isolation ON uma.nacimientos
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
| **Domain** | ResultadoDNA con PII, Publication Firewall |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para datos DNA |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-512 | AuditEntry.hashSHA512 |
| **Cifrado en reposo** | AES-256-GCM | PostgreSQL TDE |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | KIZUSHIClient |
| **Timestamp** | RFC 3161 | KIZUSHIClient |
| **ZKP para datos DNA** | Zero-Knowledge Proofs | VerificacionDNA.zkpProof |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Mass assignment prevention** | DTOs estrictos + @JsonIgnore | Inyección de campos no permitidos |
| **BOLA prevention** | RLS + tenant validation | Acceso a nacimientos de otro tenant |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Append-only enforcement** | Triggers en BD | Modificación de audit trail |
| **Justificación obligatoria** | Validación de longitud | Decisiones sin justificación |
| **KYC para veterinarios** | HITO integration | Veterinarios no identificados |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Audit trail** | KIZUSHI WORM | Repudiación |
| **DNA data protection** | AES-256-GCM + ZKP | Fuga de datos DNA |
| **Consent tracking** | Granular + versioning | Uso sin consentimiento |
| **Ethics oversight** | Auditoría periódica | Decisiones no éticas |

---

## 16. Consideraciones Regulatorias y Éticas

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en Código |
|----------|-----------|--------------------------|
| **ISO 11784/11785** | Formato de microchip (15 dígitos + checksum Luhn) | `UELNProvisional.validar()` |
| **UELN Standard** | Formato de UELN (15 caracteres) | `UELNProvisional.validar()` |
| **SENASA Res. 211/2019** | Notificación oficial de nacimientos | `SENASAClient.notifyNacimiento()` |
| **Stud Book Standards** | Validación genealógica oficial | `StudBookClient.validarGenealogia()` |
| **W3C DID Core** | Identidad descentralizada | `DIDDefinitivo` VO |
| **RFC 3126** | Long-Term Validation | `FirmaHibrida` con LTV Archive |
| **RFC 3161** | Timestamp | `FirmaHibrida.timestamp` |
| **GDPR Art. 9** | Special categories of data (DNA) | `VerificacionDNA` con cifrado + consentimiento |
| **GDPR Art. 25** | Privacy by design | ZKP para datos DNA, Publication Firewall |
| **Ley 14.346** | Registro de nacimientos | `Nacimiento` entity |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado |
| **ISO 27001 A.12** | Audit trail inmutable | `AuditEntry` con triggers |
| **SOC 2 Type II** | Controles de seguridad | Optimistic locking, append-only |

### 16.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (DNA)** | Cifrado AES-256-GCM + ZKP | `VerificacionDNA` con `DNADataEncryption` |
| **Consent** | Consentimiento explícito para DNA | `ConsentValidator` |
| **Transparency** | Certificado con información completa | `CertificadoNacimiento` |
| **Accountability** | Audit trail inmutable | `AuditEntry` con firmas PQC |
| **Data Minimization** | Solo datos necesarios | Todos los VOs |
| **Purpose Limitation** | Solo para registro de nacimiento | Todos los componentes |

### 16.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **ISO 11784/11785: Formato de microchip** | UELNProvisional | Unit test |
| **UELN Standard: Formato de UELN** | UELNProvisional | Unit test |
| **SENASA Res. 211/2019: Notificación** | SENASAClient | Integration test |
| **Stud Book Standards: Validación** | StudBookClient | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **GDPR Art. 9: DNA protegido** | VerificacionDNA con cifrado | Privacy audit |
| **GDPR Art. 25: Privacy by design** | DNADataEncryption + ZKPGenerator | Privacy audit |
| **GDPR Art. 30: ROPA** | AuditEntry, SealingManager | Compliance audit |
| **GDPR Art. 32: Seguridad** | FirmaHibrida, PersistenceManager | Security audit |
| **Ley 14.346: Registro de nacimientos** | Nacimiento | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **NacimientoRegistrationCoordinator** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **StudBookValidator** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DNAVerificationService** | 500ms | 900ms | 1000ms | < 1000ms |
| **CertificateIssuer** | 500ms | 900ms | 1000ms | < 1000ms |
| **GenealogyService** | 250ms | 450ms | 500ms | < 500ms |
| **UMA05Integration** | 500ms | 900ms | 1000ms | < 1000ms |
| **UMA11Integration** | 250ms | 450ms | 500ms | < 500ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |
| **NotificationService** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 100ms | 180ms | 200ms | < 200ms |
| **PersistenceManager** | 60ms | 75ms | 80ms | < 80ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 300ms | 450ms | 500ms | < 500ms |
| **StakeholderNotifier** | 300ms | 450ms | 500ms | < 500ms |
| **PhotoEncryptionService** | 50ms | 90ms | 100ms | < 100ms |
| **DNADataEncryption** | 100ms | 180ms | 200ms | < 200ms |
| **JobSchedulerService** | 50ms | 90ms | 100ms | < 100ms |
| **ConsentValidator** | 25ms | 45ms | 50ms | < 50ms |
| **ZKPGenerator** | 250ms | 450ms | 500ms | < 500ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Cache de padres** | ParentValidator | -90% latencia |
| **Validación padres en paralelo** | ParentValidator | -50% latencia |
| **Cache de stud books** | StudBookValidator | -80% latencia |
| **Batch processing para notificaciones** | NotificationService | -60% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Notificaciones asíncronas** | StakeholderNotifier | No bloquea |
| **Circuit breakers** | StudBookValidator, SENASANotifier | Previene cascading failures |
| **Fallback a validación manual** | FallbackManager | No bloquea |
| **Fallback a certificado temporal** | FallbackManager | No bloquea |
| **Fallback a notificación diferida** | FallbackManager | No bloquea |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Validación con stud book** | API externa lenta | Cache + circuit breaker | Integration Lead |
| **Verificación DNA** | Proceso externo (días/semanas) | Opcional + async | Integration Lead |
| **Emisión de certificado** | PQC signing lento | Async sealing + buffer | Crypto Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | Múltiples destinos | Batch notifications | Integration Lead |
| **ZKP generation** | Cómputo intensivo | Caching + async | Crypto Lead |
| **DNA data encryption** | Cifrado de datos grandes | Compression + streaming | Security Lead |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Equino** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **Nacimiento** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **CertificadoNacimiento** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **ValidacionGenealogica** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **VerificacionDNA** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **Genealogia** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **UELNProvisional** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **CodigoCaso** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **FechaNacimiento** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **LugarNacimiento** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **Sexo** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **Raza** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **ColorCapa** | `04_Initial_Domain_Model.md` Sección 8.7 |
| **CaracteristicasDistintivas** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **Foto** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **ResultadoDNA** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **NacimientoRegistrationCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **StudBookValidator** | `06_Robustness_Diagram.md` C-008 |
| **DNAVerificationService** | `06_Robustness_Diagram.md` C-009 |
| **CertificateIssuer** | `06_Robustness_Diagram.md` C-011 |
| **GenealogyService** | `06_Robustness_Diagram.md` C-012 |
| **UMA05Integration** | `06_Robustness_Diagram.md` C-013 |
| **UMA11Integration** | `06_Robustness_Diagram.md` C-014 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-015 |
| **NotificationService** | `06_Robustness_Diagram.md` C-016 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-017 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-018 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-019 |
| **SealingManager** | `06_Robustness_Diagram.md` C-020 |
| **StakeholderNotifier** | `06_Robustness_Diagram.md` C-021 |
| **PhotoEncryptionService** | `06_Robustness_Diagram.md` C-022 |
| **DNADataEncryption** | `06_Robustness_Diagram.md` C-023 |
| **JobSchedulerService** | `06_Robustness_Diagram.md` C-024 |
| **ConsentValidator** | `06_Robustness_Diagram.md` C-025 |
| **ZKPGenerator** | `06_Robustness_Diagram.md` C-026 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Equino** | `10_UC_Specific_Data_Model.md` (tabla `uma.equinos`) |
| **Nacimiento** | `10_UC_Specific_Data_Model.md` (tabla `uma.nacimientos`) |
| **CertificadoNacimiento** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_nacimiento`) |
| **ValidacionGenealogica** | `10_UC_Specific_Data_Model.md` (tabla `uma.validaciones_genealogicas`) |
| **VerificacionDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.verificaciones_dna`) |
| **Genealogia** | `10_UC_Specific_Data_Model.md` (tabla `uma.genealogias`) |
| **UELNProvisional** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **CodigoCaso** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **FechaNacimiento** | `08_Final_Class_Design.md` (implementación) |
| **LugarNacimiento** | `08_Final_Class_Design.md` (implementación) |
| **Sexo** | `08_Final_Class_Design.md` (implementación) |
| **Raza** | `08_Final_Class_Design.md` (implementación) |
| **ColorCapa** | `08_Final_Class_Design.md` (implementación) |
| **CaracteristicasDistintivas** | `08_Final_Class_Design.md` (implementación) |
| **Foto** | `09_Cryptographic_Standards.md` (cifrado) |
| **ResultadoDNA** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 9) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **NacimientoRegistrationCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **NacimientoController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **NacimientoRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **CertificadoEmitido** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **GenealogiaValidada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DNAVerificado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ValidacionManualRequerida** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **CertificadoTemporalEmitido** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Equino** | RF-001 a RF-070 | RNF-001 a RNF-065 | BR-UMA-101 a BR-UMA-153 | POST/GET /v1/nacimientos/* | Todos | UMA-06-T-* |
| **Nacimiento** | RF-001 a RF-020, RF-049 a RF-053 | RNF-001 a RNF-012, RNF-041 | BR-UMA-101 a BR-UMA-120, BR-149 a BR-153 | POST /v1/nacimientos/registrar | NacimientoRegistrado | UMA-06-T-I-01 |
| **CertificadoNacimiento** | RF-031 a RF-038 | RNF-006, RNF-062, RNF-063 | BR-UMA-131 a BR-UMA-138 | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido, CertificadoTemporalEmitido | UMA-06-T-I-02 |
| **ValidacionGenealogica** | RF-021 a RF-025 | RNF-004, RNF-018 | BR-UMA-121 a BR-UMA-125 | POST /v1/nacimientos/{id}/validar-genealogia | GenealogiaValidada, ValidacionManualRequerida | UMA-06-T-I-03 |
| **VerificacionDNA** | RF-026 a RF-030 | RNF-004, RNF-036 | BR-UMA-126 a BR-UMA-130 | POST /v1/nacimientos/{id}/dna | DNAVerificado | UMA-06-T-I-04 |
| **Genealogia** | RF-047, RF-048 | RNF-008 | BR-UMA-147, BR-UMA-148 | — | GenealogiaValidada | UMA-06-T-I-05 |
| **UELNProvisional** | RF-017, RF-019 | RNF-004 | BR-UMA-117, BR-UMA-119 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-01 |
| **CodigoCaso** | RF-018, RF-020 | RNF-004 | BR-UMA-118, BR-UMA-120 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-02 |
| **FechaNacimiento** | RF-001, RF-002 | RNF-031 | BR-UMA-101, BR-UMA-102 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-03 |
| **LugarNacimiento** | RF-003 | RNF-031 | BR-UMA-103 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-04 |
| **Sexo** | RF-004 | RNF-031 | BR-UMA-104 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-05 |
| **Raza** | RF-005 | RNF-031 | BR-UMA-105 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-06 |
| **ColorCapa** | RF-006 | RNF-031 | BR-UMA-106 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-07 |
| **CaracteristicasDistintivas** | RF-007 | RNF-031 | BR-UMA-107 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-08 |
| **Foto** | RF-008 | RNF-036 | BR-UMA-108 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-09 |
| **ResultadoDNA** | RF-028 | RNF-004, RNF-036 | BR-UMA-128 | POST /v1/nacimientos/{id}/dna | DNAVerificado | UMA-06-T-U-10 |
| **AuditEntry** | RF-049 a RF-053 | RNF-041, RNF-062 | BR-UMA-149 a BR-UMA-153 | GET /v1/nacimientos/{id}/audit-trail | — | UMA-06-T-I-06 |
| **FirmaHibrida** | RF-035, RF-042 | RNF-062, RNF-063 | BR-UMA-135 | POST /v1/nacimientos/{id}/certificado | EventSealed | UMA-06-T-I-07 |
| **NacimientoRegistrationCoordinator** | RF-001 a RF-070 | RNF-001 a RNF-065 | BR-UMA-101 a BR-UMA-153 | POST/GET /v1/nacimientos/* | Todos | UMA-06-T-I-01 |
| **StudBookValidator** | RF-021 a RF-025 | RNF-004, RNF-018 | BR-UMA-121 a BR-UMA-125 | Stud Book API | GenealogiaValidada, ValidacionManualRequerida | UMA-06-T-I-03 |
| **DNAVerificationService** | RF-026 a RF-030 | RNF-004, RNF-036 | BR-UMA-126 a BR-UMA-130 | DNA Lab API | DNAVerificado | UMA-06-T-I-04 |
| **CertificateIssuer** | RF-031 a RF-038 | RNF-006, RNF-062, RNF-063 | BR-UMA-131 a BR-UMA-138 | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido, CertificadoTemporalEmitido | UMA-06-T-I-02 |
| **GenealogyService** | RF-047, RF-048 | RNF-008 | BR-UMA-147, BR-UMA-148 | UMA-11 | GenealogiaValidada | UMA-06-T-I-05 |
| **UMA05Integration** | RF-045, RF-046 | RNF-010 | BR-UMA-145, BR-UMA-146 | UMA-05 | DuplicadoDetectado | UMA-06-T-I-08 |
| **UMA11Integration** | RF-047, RF-048 | RNF-008 | BR-UMA-147, BR-UMA-148 | UMA-11 | GenealogiaValidada | UMA-06-T-I-05 |
| **FallbackManager** | RF-024, RF-025, RF-037, RF-038, RF-043 | RNF-017, RNF-018, RNF-019 | BR-UMA-124, BR-UMA-125, BR-UMA-137, BR-UMA-138, BR-UMA-143 | — | ValidacionManualRequerida, CertificadoTemporalEmitido | UMA-06-T-I-09 |
| **NotificationService** | RF-039, RF-040, RF-043 | RNF-019 | BR-UMA-139, BR-UMA-140, BR-UMA-143 | SENASA API, Stud Book API | — | UMA-06-T-I-10 |
| **AuditTrailManager** | RF-049 a RF-053 | RNF-041, RNF-062 | BR-UMA-149 a BR-UMA-153 | GET /v1/nacimientos/{id}/audit-trail | — | UMA-06-T-I-06 |
| **PersistenceManager** | RF-032 | RNF-008 | — | — | — | UMA-06-T-I-11 |
| **EventPublisher** | RF-054 a RF-062 | RNF-051 | — | Kafka | Todos | UMA-06-T-I-12 |
| **SealingManager** | RF-035, RF-036, RF-042 | RNF-062, RNF-063 | BR-UMA-135, BR-UMA-136 | KIZUSHI | EventSealed | UMA-06-T-I-07 |
| **StakeholderNotifier** | RF-041, RF-042, RF-044 | RNF-019 | BR-UMA-141, BR-UMA-142, BR-UMA-144 | NOTIFY, SENASA, Stud Books | — | UMA-06-T-I-13 |
| **PhotoEncryptionService** | RF-008 | RNF-036 | BR-UMA-108 | — | — | UMA-06-T-U-09 |
| **DNADataEncryption** | RF-026 a RF-030 | RNF-036 | BR-UMA-126 a BR-UMA-130 | — | — | UMA-06-T-I-04 |
| **JobSchedulerService** | RF-037, RF-038, RF-043 | RNF-019 | BR-UMA-137, BR-UMA-138, BR-UMA-143 | — | — | UMA-06-T-I-09 |
| **ConsentValidator** | RF-026 | RNF-036 | BR-UMA-126 | — | — | UMA-06-T-S-03 |
| **ZKPGenerator** | RF-026 a RF-030 | RNF-036 | BR-UMA-126 a BR-UMA-130 | — | — | UMA-06-T-I-04 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-UC06-001: Nacimiento como Entity Principal con Información Genealógica Completa

- **Estado**: ✅ Accepted
- **Contexto:** UC06 requiere registro de nacimientos con información genealógica completa, incluyendo vinculación con padres verificados.
- **Decisión**: Modelar Nacimiento como entity con atributos completos de información básica, vinculación con padres, UELN provisional y código de caso.
- **Consecuencias**:
  - ✅ Información genealógica completa
  - ✅ Vinculación clara con padres
  - ✅ Identificación única desde el nacimiento
  - ⚠️ Requiere validación exhaustiva de padres
  - ⚠️ Necesita coordinación con stud books
  - ⚠️ Posible complejidad en validación de razas

### 19.2. ADR-CD-UC06-002: CertificadoNacimiento como Entity con Validez Legal

- **Estado**: ✅ Accepted
- **Contexto:** El certificado de nacimiento debe tener validez legal para trámites oficiales.
- **Decisión**: Modelar CertificadoNacimiento como entity con firma PQC + LTV, almacenado en KIZUSHI WORM con validez de 20+ años.
- **Consecuencias**:
  - ✅ Validez legal del certificado
  - ✅ Inmutabilidad del certificado
  - ✅ Validez a largo plazo (20+ años)
  - ⚠️ Complejidad de PQC + LTV
  - ⚠️ Costo de storage WORM
  - ⚠️ Requiere TSA confiable

### 19.3. ADR-CD-UC06-003: ValidacionGenealogica como Entity Separada

- **Estado**: ✅ Accepted
- **Contexto:** La validación genealógica con stud books es un proceso complejo que puede fallar o requerir validación manual.
- **Decisión**: Modelar ValidacionGenealogica como entity separada con estados para validación automática, manual y pendiente.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de validación
  - ✅ Audit trail separado para cada validación
  - ⚠️ Requiere coordinación con stud books
  - ⚠️ Necesita proceso de validación manual
  - ⚠️ Posible latencia en validación

### 19.4. ADR-CD-UC06-004: VerificacionDNA como Entity con Protección Especial

- **Estado**: ✅ Accepted
- **Contexto:** La verificación DNA es opcional pero recomendada, y los datos DNA son altamente sensibles (GDPR Art. 9).
- **Decisión**: Modelar VerificacionDNA como entity con cifrado AES-256-GCM, ZKP proof y audit trail específico.
- **Consecuencias**:
  - ✅ Verificación científica de parentesco
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 19.5. ADR-CD-UC06-005: Genealogia como Entity Integrada con UMA-11

- **Estado**: ✅ Accepted
- **Contexto:** La gestión de genealogía debe integrarse con UMA-11 para consultas genealógicas completas.
- **Decisión**: Modelar Genealogia como entity con integración bidireccional con UMA-11.
- **Consecuencias**:
  - ✅ Gestión centralizada de genealogía
  - ✅ Consultas genealógicas completas
  - ✅ Integridad de información genealógica
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 19.6. ADR-CD-UC06-006: UELNProvisional con Conversión a Definitivo

- **Estado**: ✅ Accepted
- **Contexto:** Los nacimientos requieren un identificador único antes de que el stud book asigne UELN definitivo.
- **Decisión**: Modelar UELNProvisional como VO con formato estándar (PAÍS-AÑO-SECUENCIA) y método para conversión a definitivo.
- **Consecuencias**:
  - ✅ Identificación única desde el nacimiento
  - ✅ Compatible con estándar UELN
  - ✅ Fácil conversión a definitivo
  - ⚠️ Requiere coordinación con stud books
  - ⚠️ Posible conflicto si stud book asigna diferente UELN
  - ⚠️ Necesita proceso de conversión

### 19.7. ADR-CD-UC06-007: CodigoCaso como VO Único

- **Estado**: ✅ Accepted
- **Contexto:** Cada nacimiento requiere un código de caso único para trazabilidad.
- **Decisión**: Modelar CodigoCaso como VO con formato estándar (NAC-AÑO-SECUENCIA) y unicidad global.
- **Consecuencias**:
  - ✅ Código único para cada nacimiento
  - ✅ Fácil trazabilidad
  - ✅ Compatible con estándares internos
  - ⚠️ Requiere generación de secuencia única
  - ⚠️ Posible conflicto en alta concurrencia
  - ⚠️ Necesita validación de unicidad

### 19.8. ADR-CD-UC06-008: ResultadoDNA como VO con Validación Estricta

- **Estado**: ✅ Accepted
- **Contexto:** Los resultados DNA son críticos para la verificación de parentesco.
- **Decisión**: Modelar ResultadoDNA como VO con validación estricta de probabilidad de parentesco, compatibilidad de padres y certificación de laboratorio.
- **Consecuencias**:
  - ✅ Validación estricta de resultados
  - ✅ Compatibilidad de padres verificada
  - ✅ Laboratorio certificado
  - ⚠️ Requiere validación compleja
  - ⚠️ Posible overhead de validación
  - ⚠️ Necesita documentación clara de criterios

### 19.9. ADR-CD-UC06-009: AuditEntry como VO Inmutable con PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las operaciones de registro deben ser auditables e inmutables.
- **Decisión**: Modelar AuditEntry como VO inmutable con firma PQC + LTV en KIZUSHI WORM.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 19.10. ADR-CD-UC06-010: Foto como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos del potro son datos sensibles que requieren protección.
- **Decisión**: Modelar Foto como VO con cifrado AES-256-GCM y hash SHA-512 para integridad.
- **Consecuencias**:
  - ✅ Protección de fotos
  - ✅ Integridad verificada
  - ✅ Cumplimiento de privacidad
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de hash

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-UC06-001** | Stud book API no disponible | 3 | 4 | 12 | Circuit breaker + fallback a validación manual | Integration Lead |
| **RISK-CD-UC06-002** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-CD-UC06-003** | Laboratorio DNA no certificado | 2 | 3 | 6 | Verificación de certificaciones | Legal Counsel |
| **RISK-CD-UC06-004** | KIZUSHI no disponible | 2 | 5 | 10 | Certificado temporal + job de reintento | SRE Lead |
| **RISK-CD-UC06-005** | UMA-05 no detecta duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-CD-UC06-006** | UMA-11 no registra genealogía | 2 | 4 | 8 | Testing exhaustivo + retry | QA Lead |
| **RISK-CD-UC06-007** | Padres no están correctamente registrados | 3 | 4 | 12 | Validación exhaustiva de padres | QA Lead |
| **RISK-CD-UC06-008** | Razas incompatibles no detectadas | 2 | 4 | 8 | Catálogo de compatibilidad de razas | Domain Expert |
| **RISK-CD-UC06-009** | Certificado temporal no se convierte en permanente | 2 | 3 | 6 | Job de reintento + alertas | SRE Lead |
| **RISK-CD-UC06-010** | Datos DNA se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |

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
| **TOTAL** | **10 semanas** | UC06 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD operations validadas (registrar, emitir certificado, validar genealogía, verificar DNA)
- [ ] Validación regulatoria validada (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- [ ] Fallback graceful validado (3 fallbacks: manual, diferido, temporal)
- [ ] Revisión manual validada (ticket + validador humano)
- [ ] Merge atómico validado
- [ ] Verificación DNA validada (opcional con GDPR Art. 9)
- [ ] Emisión de certificado validada (PQC + LTV)
- [ ] Circuit breakers validados
- [ ] Audit trail append-only validado
- [ ] Optimistic locking validado
- [ ] Performance targets cumplidos (p95 < 3500ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
- [ ] Regulatory audit pasado (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- [ ] Ethics audit pasado (GDPR Art. 9)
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
| `01_Requirements_Specification.md` (UMA-06) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-06) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-06) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-06) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-06) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-06) | C4, event storming |
| `10_UC_Specific_Data_Model.md` (UMA-06) | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` (UMA-06) | Tests de clases |
| `14_Traceability_Matrix.md` (UMA-06) | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en FirmaHibrida |
| `10_Privacy_Framework.md` | Privacidad en DNA (GDPR Art. 9) |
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
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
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

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial del Final Class Design con ~90 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 20+ patrones de diseño aplicados, 10 ADRs, 10 riesgos, roadmap de implementación y referencias cruzadas completas |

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
- **Anexo V:** GDPR Art. 9 - Special Categories of Data
- **Anexo W:** GDPR - Protección de Datos
- **Anexo X:** ISO 27001 - Gestión de Seguridad
- **Anexo Y:** SOC 2 Type II - Controles de Seguridad
- **Anexo Z:** Lista de Stud Books Oficiales
- **Anexo AA:** Lista de Laboratorios DNA Certificados
- **Anexo AB:** Catálogo de Razas Equinas
- **Anexo AC:** Catálogo de Compatibilidad de Razas
- **Anexo AD:** Catálogo de Colores/Capas
- **Anexo AE:** Formato de UELN Provisional
- **Anexo AF:** Formato de Código de Caso
- **Anexo AG:** Template de Certificado de Nacimiento
- **Anexo AH:** Proceso de Validación Manual de Stud Books
- **Anexo AI:** Proceso de Notificación Diferida a SENASA
- **Anexo AJ:** Proceso de Reintento de Certificado Permanente

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación del registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-06. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers, DPOs y Senior Developers.</i>
</div>