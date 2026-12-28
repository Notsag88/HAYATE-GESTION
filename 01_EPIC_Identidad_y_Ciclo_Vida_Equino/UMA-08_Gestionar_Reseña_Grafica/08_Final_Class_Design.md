# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, Legal Counsel, Compliance Officers, DPOs y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva), este UC introduce **nuevas capas de complejidad** específicas del proceso de gestión multimedia:

- **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
- **Validación multi-formato** con verificación de integridad y autenticidad
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** para visualización eficiente
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual
- **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para gestión multimedia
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
12. **Modelar procesamiento multimedia** con multi-formato, cifrado, metadata, miniaturas
13. **Modelar integración bidireccional** con UMA-15 y UMA-16

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Foto (con gestión multimedia)
- ✅ **6 Entities**: FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada, Foto
- ✅ **11 Value Objects**: ArchivoFoto, FormatoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry
- ✅ **8 Enumerations**: FormatoFotoEnum, VisibilidadFotoEnum, EstadoFotoEnum, TipoEtiquetaEnum, TamañoMiniaturaEnum, TipoConsentimientoEnum, EstadoConsentimientoEnum, EstadoEliminacionEnum
- ✅ **6 Domain Events**: FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida
- ✅ **2 Repository Interfaces**: FotoRepository, ConsentimientoRepository
- ✅ **28 Application Services**: Coordinators, Validators, Managers, Services
- ✅ **2 Factories**: FotoFactory, ConsentimientoFactory
- ✅ **3 Specifications**: FotoValida, MetadataSanitizada, VisibilidadAplicable
- ✅ **6 DTOs**: SubirFotoCommand, CambiarVisibilidadCommand, VersionarFotoCommand, FotoResponse, FotoListResponse, AuditTrailResponse
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, RegulatoryException, EthicsException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase clave con validaciones, invariantes y manejo de errores
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing, Strategy, Circuit Breaker, Optimistic Locking, Append-Only, Fallback, Bidirectional Integration, CDN Integration, S3 WORM, Hash Perceptual, Encryption, Sandbox, Soft Delete + Cuarentena)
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
| `04_Initial_Domain_Model.md` (UMA-08) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-08) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-08) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-08) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-08) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC08 |
|--------|-------------------|
| **Aggregate Root** | Foto (controla proceso de gestión multimedia) |
| **Entity** | FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada |
| **Value Object** | ArchivoFoto, FormatoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry |
| **Domain Event** | FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida |
| **Repository** | FotoRepository, ConsentimientoRepository (interfaces) |
| **Factory** | FotoFactory, ConsentimientoFactory |
| **Service (Domain)** | FotoService, MetadataService, HashService |
| **Service (Application)** | FotoCoordinator, FileValidator, MetadataExtractor, ThumbnailGenerator, DuplicateDetector, VisibilityManager, VersionManager, DeletionManager, etc. |
| **Specification** | FotoValida, MetadataSanitizada, VisibilidadAplicable |
| **Strategy** | Parsers específicos por formato (JPEG, PNG, HEIC, WebP, TIFF) |
| **Circuit Breaker** | S3Integration, CDNIntegration, KIZUSHIIntegration |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | ConsentimientoGeolocalizacion con triggers de prevención |
| **Fallback** | FallbackManager para S3 directo, queue local |
| **Bidirectional Integration** | UMA15Integration, UMA16Integration |
| **Soft Delete + Cuarentena** | DeletionManager con bucket de cuarentena |
| **CDN Integration** | CDNManager con invalidación rápida |
| **Hash Perceptual** | HashCalculator con pHash/dHash |
| **Encryption** | PhotoEncryptor, GPSEncryptor con AES-256-GCM |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Foto, FotoVersion, VOs, Events |
| **Application** | Casos de uso, orquestación | FotoCoordinator, FileValidator, ThumbnailGenerator |
| **Infrastructure** | Persistencia, integración, criptografía | PostgreSQLRepository, S3Client, CDNClient, KIZUSHIClient |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (FileValidator solo valida archivos, ThumbnailGenerator solo genera miniaturas) |
| **Open/Closed** | Extensible por herencia (FileParser con estrategias por formato), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los parsers implementan IFileParser) |
| **Interface Segregation** | Interfaces pequeñas y específicas (IFotoRepository, IFileParser) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | Foto conoce sus estados y transiciones |
| **Creator** | FotoFactory crea Foto |
| **Controller** | FotoCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | FotoFactory.create(), ConsentimientoFactory.create() |
| **Repository** | FotoRepository, ConsentimientoRepository |
| **Specification** | FotoValida, MetadataSanitizada, VisibilidadAplicable |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Parsers específicos por formato |
| **Builder** | FotoBuilder, ReporteBuilder |
| **Adapter** | Infrastructure adapters (S3Client, CDNClient) |
| **Chain of Responsibility** | Validation chain (Format → Size → Metadata → Consent) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | S3Integration, CDNIntegration |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | ConsentimientoGeolocalizacion con triggers de prevención |
| **Fallback** | FallbackManager para 3 tipos de fallback |
| **Soft Delete + Cuarentena** | DeletionManager con bucket de cuarentena |
| **CDN Integration** | CDNManager con invalidación rápida |
| **Hash Perceptual** | HashCalculator con pHash/dHash |
| **Encryption** | PhotoEncryptor, GPSEncryptor con AES-256-GCM |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 22 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `ArchivoFoto.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en Foto |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **Multimedia-Aware** | Procesos multimedia integrados | FileParser, MetadataExtractor, ThumbnailGenerator |
| **CD14** | **Bulk-Operation-Aware** | Operaciones masivas optimizadas | Batch processing, parallel generation |
| **CD15** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs | ThumbnailGenerator async |
| **CD16** | **Versioning-Aware** | Versionado de fotos con preservación | FotoVersion, VersioningManager |
| **CD17** | **Regulatory-Aware** | Cumplimiento con ISO 11784/11785, UELN, SENASA, Ley 14.346 | Validators específicos |
| **CD18** | **Privacy-Aware** | Protección de fotos y GPS | PhotoEncryptor, GPSEncryptor |
| **CD19** | **Consent-Aware** | Consentimiento explícito para geolocalización | ConsentValidator, ConsentimientoGeolocalizacion |
| **CD20** | **Graceful Fallback** | Resiliencia ante fallos externos | FallbackManager con 3 fallbacks |
| **CD21** | **CDN-Aware** | Distribución de contenido con invalidación | CDNManager, invalidación rápida |
| **CD22** | **Encryption-Aware** | Cifrado de fotos y GPS con AES-256-GCM | PhotoEncryptor, GPSEncryptor |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Foto` |
| **Entity** | Sustantivo singular | `FotoVersion`, `FotoMiniatura` |
| **Value Object** | Sustantivo singular | `ArchivoFoto`, `MetadataEXIF` |
| **Domain Event** | Sustantivo + verbo en pasado | `FotoSubida` |
| **Repository** | Entidad + "Repository" | `FotoRepository` |
| **Factory** | Entidad + "Factory" | `FotoFactory` |
| **Service (App)** | Responsabilidad + "Service/Coordinator/Manager" | `ThumbnailGenerator`, `CDNManager` |
| **Service (Domain)** | Entidad + "Service/Validator" | `FotoService`, `MetadataService` |
| **Specification** | Concepto + "Specification" | `FotoValidaSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `SubirFotoCommand` |
| **Exception** | Concepto + "Exception" | `ArchivoInvalidoException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```plantuml
@startuml UC08_Layered_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura por Capas - UC08

package "Interface Layer" as InterfaceLayer {
    rectangle "REST Controller\n(CRUD fotos)" as Controller
    rectangle "WebForm Galeria Adapter" as WebAdapter
}

package "Application Layer" as AppLayer {
    rectangle "Foto\nCoordinator" as Coord
    rectangle "FileValidator" as FileVal
    rectangle "MetadataValidator" as MetaVal
    rectangle "SizeValidator" as SizeVal
    rectangle "ChecksumCalculator" as CheckCalc
    rectangle "EXIFExtractor" as EXIFExt
    rectangle "MetadataSanitizer" as MetaSan
    rectangle "PhotoEncryptor" as PhotoEnc
    rectangle "GPSEncryptor" as GPSEnc
    rectangle "ConsentValidator" as ConsVal
    rectangle "ThumbnailGenerator" as ThumbGen
    rectangle "HashCalculator" as HashCalc
    rectangle "DuplicateDetector" as DupDet
    rectangle "PhotoAssociator" as PhotoAssoc
    rectangle "VisibilityApplier" as VisApp
    rectangle "PersistenceManager" as PersistMgr
    rectangle "AuditTrailManager" as AuditMgr
    rectangle "EventPublisher" as EventPub
    rectangle "SealingManager" as SealMgr
    rectangle "CDNManager" as CDNMgr
    rectangle "S3Manager" as S3Mgr
    rectangle "NotificationService" as NotifSvc
    rectangle "UMA15Integration" as UMA15Int
    rectangle "UMA16Integration" as UMA16Int
    rectangle "VersioningManager" as VerMgr
    rectangle "DeletionManager" as DelMgr
    rectangle "FallbackManager" as FallbackMgr
    rectangle "StatisticsCalculator" as StatsCalc
}

package "Domain Layer" as DomainLayer {
    rectangle "Foto (Aggregate Root)" as Foto
    rectangle "FotoVersion" as FotoVer
    rectangle "FotoMiniatura" as FotoMin
    rectangle "FotoTag" as FotoTag
    rectangle "ConsentimientoGeolocalizacion" as Consent
    rectangle "FotoEliminada" as FotoElim
    rectangle "Value Objects\n(11 VOs)" as VOs
    rectangle "Domain Events\n(6 Events)" as Events
    rectangle "Repository Ports\n(2 ports)" as RepoPorts
}

package "Infrastructure Layer" as InfraLayer {
    rectangle "PostgreSQLRepository\n(Adapter)" as PgRepo
    rectangle "KafkaPublisher\n(Adapter)" as KafkaPub
    rectangle "KIZUSHIClient\n(Adapter)" as KizushiClient
    rectangle "SHUGOClient\n(Adapter)" as ShugoClient
    rectangle "HITOClient\n(Adapter)" as HitoClient
    rectangle "NOTIFYClient\n(Adapter)" as NotifyClient
    rectangle "S3Client\n(Adapter)" as S3Client
    rectangle "CDNClient\n(Adapter)" as CDNClient
    rectangle "UMA15Client\n(Adapter)" as UMA15Client
    rectangle "UMA16Client\n(Adapter)" as UMA16Client
    rectangle "EXIFParser\n(Adapter)" as EXIFParser
    rectangle "HashPerceptualService\n(Adapter)" as HashPService
}

Controller --> Coord : "uses"
WebAdapter --> Coord : "uses"

Coord --> FileVal : "uses"
Coord --> MetaVal : "uses"
Coord --> SizeVal : "uses"
Coord --> CheckCalc : "uses"
Coord --> EXIFExt : "uses"
Coord --> MetaSan : "uses"
Coord --> PhotoEnc : "uses"
Coord --> GPSEnc : "uses"
Coord --> ConsVal : "uses"
Coord --> ThumbGen : "uses"
Coord --> HashCalc : "uses"
Coord --> DupDet : "uses"
Coord --> PhotoAssoc : "uses"
Coord --> VisApp : "uses"
Coord --> PersistMgr : "uses"
Coord --> AuditMgr : "uses"
Coord --> EventPub : "uses"
Coord --> SealMgr : "uses"
Coord --> CDNMgr : "uses"
Coord --> S3Mgr : "uses"
Coord --> NotifSvc : "uses"
Coord --> UMA15Int : "uses"
Coord --> UMA16Int : "uses"
Coord --> VerMgr : "uses"
Coord --> DelMgr : "uses"
Coord --> FallbackMgr : "uses"
Coord --> StatsCalc : "uses"

FileVal --> EXIFParser : "uses"
EXIFExt --> EXIFParser : "uses"
ThumbGen --> HashPService : "uses"
HashCalc --> HashPService : "uses"
DupDet --> HashPService : "uses"
CDNMgr --> CDNClient : "uses"
S3Mgr --> S3Client : "uses"
NotifSvc --> NotifyClient : "uses"
UMA15Int --> UMA15Client : "uses"
UMA16Int --> UMA16Client : "uses"
AuditMgr --> KizushiClient : "uses"
SealMgr --> KizushiClient : "uses"
PersistMgr --> RepoPorts : "uses (port)"
EventPub --> KafkaPub : "uses"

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
@startuml UC08_Final_Class_Design
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam classAttributeIconSize 0

title Diseno Final de Clases - UC08: Resena Grafica

package "Domain Layer" {

    class Foto <<Aggregate Root>> {
        - id: UUID
        - equinoId: UUID
        - archivo: ArchivoFoto
        - metadata: MetadataEXIF
        - ubicacion: UbicacionGPS?
        - hashPerceptual: HashPerceptual
        - checksum: ChecksumFoto
        - visibilidad: VisibilidadFoto
        - estado: EstadoFotoEnum
        - tenantId: UUID
        - version: number
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - versiones: FotoVersion[]
        - miniaturas: FotoMiniatura[]
        - tags: FotoTag[]
        - consentimiento: ConsentimientoGeolocalizacion?
        - eliminada: FotoEliminada?
        - domainEvents: DomainEvent[]
        + {static} load(id: UUID, repo: FotoRepository): Promise<Result<Foto, Error>>
        + subirFoto(archivo: ArchivoFoto): Result<void, Error>
        + cambiarVisibilidad(visibilidad: VisibilidadFoto): Result<void, Error>
        + versionar(nuevaFoto: ArchivoFoto): Result<void, Error>
        + eliminar(): Result<void, Error>
        + agregarTag(etiqueta: Etiqueta): Result<void, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }

    class FotoVersion <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - numeroVersion: number
        - archivo: ArchivoFoto
        - checksum: ChecksumFoto
        - metadata: MetadataEXIF?
        - fechaVersion: DateTime
        - tenantId: UUID
        + {static} crear(fotoId: UUID, numero: number, archivo: ArchivoFoto): Result<FotoVersion, Error>
        + restaurar(): Result<void, Error>
    }

    class FotoMiniatura <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - tamano: TamanoMiniaturaEnum
        - ancho: number
        - alto: number
        - cdnUrl: string
        - s3Key: string
        - tenantId: UUID
        + {static} crear(fotoId: UUID, tamano: TamanoMiniaturaEnum, ancho: number, alto: number): Result<FotoMiniatura, Error>
        + invalidarCache(): Result<void, Error>
        + eliminarDeCDN(): Result<void, Error>
    }

    class FotoTag <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - etiqueta: Etiqueta
        - tipo: TipoEtiquetaEnum
        - tenantId: UUID
        + {static} crear(fotoId: UUID, etiqueta: Etiqueta, tipo: TipoEtiquetaEnum): Result<FotoTag, Error>
        + eliminar(): Result<void, Error>
    }

    class ConsentimientoGeolocalizacion <<Entity>> {
        - id: UUID
        - actorDID: DID
        - fotoId: UUID
        - tipoConsentimiento: TipoConsentimientoEnum
        - version: number
        - estado: EstadoConsentimientoEnum
        - fechaOtorgamiento: DateTime
        - fechaRevocacion: DateTime?
        - firmaDigital: JSONB
        - tenantId: UUID
        + {static} crear(actorDID: DID, fotoId: UUID, tipo: TipoConsentimientoEnum): Result<ConsentimientoGeolocalizacion, Error>
        + revocar(): Result<void, Error>
        + esVigente(): boolean
    }

    class FotoEliminada <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - fechaEliminacion: DateTime
        - fechaEliminacionDefinitiva: DateTime
        - estado: EstadoEliminacionEnum
        - s3Key: string
        - tenantId: UUID
        + {static} crear(fotoId: UUID): Result<FotoEliminada, Error>
        + restaurar(): Result<void, Error>
        + eliminarDefinitivamente(): Result<void, Error>
    }

    class ArchivoFoto <<Value Object>> {
        - nombre: string
        - formato: FormatoFotoEnum
        - tamano: number
        - ancho: number
        - alto: number
        - checksum: string
        - fechaSubida: DateTime
        - cifrado: boolean
        + {static} crear(nombre: string, formato: FormatoFotoEnum, tamano: number, ancho: number, alto: number, checksum: string): Result<ArchivoFoto, Error>
        + validar(): boolean
        + esCifrado(): boolean
    }

    class FormatoFoto <<Value Object>> {
        - tipo: FormatoFotoEnum
        - mime: string
        - extension: string
        + {static} crear(tipo: FormatoFotoEnum): Result<FormatoFoto, Error>
        + validar(): boolean
    }

    class MetadataEXIF <<Value Object>> {
        - camaraMarca: string
        - camaraModelo: string
        - fechaToma: DateTime
        - autor: string
        - sanitizada: boolean
        + {static} crear(camaraMarca: string, camaraModelo: string, fechaToma: DateTime, autor: string): Result<MetadataEXIF, Error>
        + sanitizar(): Result<MetadataEXIF, Error>
        + tieneGPS(): boolean
    }

    class UbicacionGPS <<Value Object>> {
        - latitud: number
        - longitud: number
        - precision: number
        - cifrado: boolean
        + {static} crear(latitud: number, longitud: number, precision: number): Result<UbicacionGPS, Error>
        + validar(): boolean
        + esCifrado(): boolean
    }

    class HashPerceptual <<Value Object>> {
        - valor: string
        - algoritmo: string
        + {static} crear(valor: string, algoritmo: string): Result<HashPerceptual, Error>
        + comparar(otro: HashPerceptual): number
        + esSimilar(otro: HashPerceptual, umbral: number): boolean
    }

    class VisibilidadFoto <<Value Object>> {
        - tipo: VisibilidadFotoEnum
        - rolesPermitidos: string[]
        + {static} crear(tipo: VisibilidadFotoEnum): Result<VisibilidadFoto, Error>
        + esPublica(): boolean
        + esPrivada(): boolean
        + esRestringida(): boolean
    }

    class DimensionesFoto <<Value Object>> {
        - ancho: number
        - alto: number
        + {static} crear(ancho: number, alto: number): Result<DimensionesFoto, Error>
        + validar(): boolean
        + aspectRatio(): number
    }

    class ChecksumFoto <<Value Object>> {
        - valor: string
        - algoritmo: string
        + {static} crear(valor: string, algoritmo: string): Result<ChecksumFoto, Error>
        + validar(): boolean
    }

    class MiniaturaConfig <<Value Object>> {
        - tamano: TamanoMiniaturaEnum
        - ancho: number
        - alto: number
        + {static} crear(tamano: TamanoMiniaturaEnum, ancho: number, alto: number): Result<MiniaturaConfig, Error>
        + validar(): boolean
    }

    class Etiqueta <<Value Object>> {
        - nombre: string
        - color: string
        + {static} crear(nombre: string, color: string): Result<Etiqueta, Error>
        + validar(): boolean
    }

    class AuditEntry <<Value Object>> {
        - actorDID: DID
        - accion: string
        - recurso: string
        - fecha: DateTime
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        + {static} crear(actorDID: DID, accion: string, recurso: string): Result<AuditEntry, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
    }

    class FirmaHibrida <<Value Object>> {
        - clasica: string
        - pqc: string
        - timestamp: DateTime
        - ltvArchiveRef: string
        + {static} crear(clasica: string, pqc: string, timestamp: DateTime, ltvRef: string): Result<FirmaHibrida, Error>
        + valida(): boolean
    }

    class FotoSubida <<Domain Event>> {
        + fotoId: UUID
        + equinoId: UUID
        + archivo: ArchivoFoto
        + timestamp: DateTime
    }

    class FotoEliminadaEvent <<Domain Event>> {
        + fotoId: UUID
        + fechaEliminacion: DateTime
        + fechaEliminacionDefinitiva: DateTime
        + timestamp: DateTime
    }

    class VisibilidadCambiada <<Domain Event>> {
        + fotoId: UUID
        + visibilidadAnterior: VisibilidadFoto
        + visibilidadNueva: VisibilidadFoto
        + timestamp: DateTime
    }

    class FotoVersionada <<Domain Event>> {
        + fotoId: UUID
        + versionAnteriorId: UUID
        + versionNuevaId: UUID
        + timestamp: DateTime
    }

    class DuplicadaDetectada <<Domain Event>> {
        + fotoId: UUID
        + fotoSimilarId: UUID
        + similitud: number
        + timestamp: DateTime
    }

    class GeolocalizacionConsentida <<Domain Event>> {
        + fotoId: UUID
        + consentimientoId: UUID
        + ubicacion: UbicacionGPS
        + timestamp: DateTime
    }

    interface FotoRepository <<Port>> {
        + save(foto: Foto): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Foto, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<Foto[], Error>>
        + findByChecksum(checksum: string): Promise<Result<Foto, Error>>
        + findByHashPerceptual(hash: HashPerceptual, umbral: number): Promise<Result<Foto[], Error>>
    }

    interface ConsentimientoRepository <<Port>> {
        + save(consentimiento: ConsentimientoGeolocalizacion): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>
        + findByFotoId(fotoId: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>
        + findVigentes(): Promise<Result<ConsentimientoGeolocalizacion[], Error>>
    }
}

package "Application Layer" {

    class FotoCoordinator {
        - fotoRepo: FotoRepository
        - consentRepo: ConsentimientoRepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - fileVal: FileValidator
        - metaVal: MetadataValidator
        - sizeVal: SizeValidator
        - checkCalc: ChecksumCalculator
        - exifExt: EXIFExtractor
        - metaSan: MetadataSanitizer
        - photoEnc: PhotoEncryptor
        - gpsEnc: GPSEncryptor
        - consVal: ConsentValidator
        - thumbGen: ThumbnailGenerator
        - hashCalc: HashCalculator
        - dupDet: DuplicateDetector
        - photoAssoc: PhotoAssociator
        - visApp: VisibilityApplier
        - persistMgr: PersistenceManager
        - auditMgr: AuditTrailManager
        - eventPub: EventPublisher
        - sealMgr: SealingManager
        - cdnMgr: CDNManager
        - s3Mgr: S3Manager
        - notifSvc: NotificationService
        - uma15Int: UMA15Integration
        - uma16Int: UMA16Integration
        - verMgr: VersioningManager
        - delMgr: DeletionManager
        - fallbackMgr: FallbackManager
        - statsCalc: StatisticsCalculator
        - uow: UnitOfWork
        + subirFoto(command: SubirFotoCommand, actor: ActorContext): Promise<Result<FotoResponse, Error>>
        + consultarFoto(fotoId: UUID, actor: ActorContext): Promise<Result<FotoResponse, Error>>
        + listarFotos(equinoId: UUID, filtros: FotoFiltros, actor: ActorContext): Promise<Result<FotoListResponse, Error>>
        + cambiarVisibilidad(fotoId: UUID, visibilidad: VisibilidadFoto, actor: ActorContext): Promise<Result<void, Error>>
        + eliminarFoto(fotoId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + versionarFoto(fotoId: UUID, nuevaFoto: ArchivoFoto, actor: ActorContext): Promise<Result<void, Error>>
        + agregarTag(fotoId: UUID, etiqueta: Etiqueta, actor: ActorContext): Promise<Result<void, Error>>
        + ordenarFotos(equinoId: UUID, orden: UUID[], actor: ActorContext): Promise<Result<void, Error>>
        + consultarAuditTrail(fotoId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>
        + subirFotosMasivo(archivos: ArchivoFoto[], equinoId: UUID, actor: ActorContext): Promise<Result<FotoListResponse, Error>>
    }

    class FileValidator {
        - fileParser: FileParser
        + validateFile(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>>
        + validateFormato(archivo: ArchivoFoto): Result<boolean, Error>
        + validateTamano(archivo: ArchivoFoto): Result<boolean, Error>
        + calcularChecksum(archivo: ArchivoFoto): Result<string, Error>
    }

    class MetadataValidator {
        + validateMetadata(metadata: MetadataEXIF): Promise<Result<boolean, Error>>
        + validateEstructura(metadata: MetadataEXIF): Result<boolean, Error>
        + validateTipos(metadata: MetadataEXIF): Result<boolean, Error>
        + validateRangos(metadata: MetadataEXIF): Result<boolean, Error>
    }

    class SizeValidator {
        + validateTamano(tamano: number): Result<boolean, Error>
    }

    class ChecksumCalculator {
        + calcularChecksum(archivo: ArchivoFoto): Promise<Result<string, Error>>
    }

    class EXIFExtractor {
        - exifParser: EXIFParser
        + extractMetadata(archivo: ArchivoFoto): Promise<Result<MetadataEXIF, Error>>
    }

    class MetadataSanitizer {
        + sanitizeMetadata(metadata: MetadataEXIF): Result<MetadataEXIF, Error>
        + removeGPS(metadata: MetadataEXIF): Result<MetadataEXIF, Error>
    }

    class PhotoEncryptor {
        + encryptPhoto(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>>
        + decryptPhoto(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>>
        + validateEncryption(archivo: ArchivoFoto): Result<boolean, Error>
    }

    class GPSEncryptor {
        + encryptGPS(ubicacion: UbicacionGPS): Promise<Result<UbicacionGPS, Error>>
        + decryptGPS(ubicacion: UbicacionGPS): Promise<Result<UbicacionGPS, Error>>
    }

    class ConsentValidator {
        - consentRepo: ConsentimientoRepository
        + validateConsent(actorDID: DID, fotoId: UUID): Promise<Result<boolean, Error>>
        + otorgarConsentimiento(actorDID: DID, fotoId: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>
        + revocarConsentimiento(consentimientoId: UUID): Promise<Result<void, Error>>
    }

    class ThumbnailGenerator {
        + generateThumbnails(archivo: ArchivoFoto): Promise<Result<FotoMiniatura[], Error>>
        + generateSmall(archivo: ArchivoFoto): Promise<Result<FotoMiniatura, Error>>
        + generateMedium(archivo: ArchivoFoto): Promise<Result<FotoMiniatura, Error>>
        + generateLarge(archivo: ArchivoFoto): Promise<Result<FotoMiniatura, Error>>
    }

    class HashCalculator {
        - hashService: HashPerceptualService
        + calculateHash(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>>
        + compareHashes(hash1: HashPerceptual, hash2: HashPerceptual): Promise<Result<number, Error>>
        + isSimilar(hash1: HashPerceptual, hash2: HashPerceptual, umbral: number): Promise<Result<boolean, Error>>
    }

    class DuplicateDetector {
        - hashCalc: HashCalculator
        - fallbackMgr: FallbackManager
        + detectDuplicates(hash: HashPerceptual): Promise<Result<Foto[], Error>>
        + detectDuplicatesBulk(hashes: HashPerceptual[]): Promise<Result<Foto[][], Error>>
    }

    class PhotoAssociator {
        - hitoClient: HITOClient
        + associatePhoto(foto: Foto, equinoId: UUID): Promise<Result<void, Error>>
        + validateRelation(actorDID: DID, equinoId: UUID): Promise<Result<boolean, Error>>
    }

    class VisibilityApplier {
        + applyVisibility(foto: Foto, visibilidad: VisibilidadFoto): Result<void, Error>
        + validateVisibility(visibilidad: VisibilidadFoto): Result<boolean, Error>
    }

    class PersistenceManager {
        - fotoRepo: FotoRepository
        - fotoVerRepo: FotoVersionRepository
        - fotoMinRepo: FotoMiniaturaRepository
        - fotoTagRepo: FotoTagRepository
        - consentRepo: ConsentimientoRepository
        - fotoElimRepo: FotoEliminadaRepository
        - uow: UnitOfWork
        + persistData(foto: Foto): Promise<Result<void, Error>>
        + persistVersion(version: FotoVersion): Promise<Result<void, Error>>
        + persistMiniatura(miniatura: FotoMiniatura): Promise<Result<void, Error>>
        + persistTag(tag: FotoTag): Promise<Result<void, Error>>
        + persistConsent(consent: ConsentimientoGeolocalizacion): Promise<Result<void, Error>>
        + persistEliminada(eliminada: FotoEliminada): Promise<Result<void, Error>>
    }

    class AuditTrailManager {
        - auditRepo: AuditEntryRepository
        - kizushiClient: KIZUSHIClient
        + logAuditEntry(actorDID: DID, accion: string, recurso: string): Promise<Result<AuditEntry, Error>>
        + queryAuditTrail(filtros: AuditFiltros): Promise<Result<AuditEntry[], Error>>
        + exportAuditTrail(formato: string): Promise<Result<ExportedAudit, Error>>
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

    class CDNManager {
        - cdnClient: CDNClient
        - fallbackMgr: FallbackManager
        + storeThumbnails(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>>
        + invalidateCache(fotoId: UUID): Promise<Result<void, Error>>
        + deleteThumbnails(fotoId: UUID): Promise<Result<void, Error>>
        + getThumbnailURL(fotoId: UUID, tamano: TamanoMiniaturaEnum): Promise<Result<string, Error>>
    }

    class S3Manager {
        - s3Client: S3Client
        - fallbackMgr: FallbackManager
        + storePhoto(archivo: ArchivoFoto): Promise<Result<void, Error>>
        + deletePhoto(fotoId: UUID): Promise<Result<void, Error>>
        + moveToQuarantine(fotoId: UUID): Promise<Result<void, Error>>
        + getPhotoURL(fotoId: UUID): Promise<Result<string, Error>>
    }

    class NotificationService {
        - notifyClient: NOTIFYClient
        + notifyActor(foto: Foto): Promise<Result<void, Error>>
        + notifyUMA15(foto: Foto): Promise<Result<void, Error>>
        + notifyUMA16(foto: Foto): Promise<Result<void, Error>>
        + notifyStakeholders(foto: Foto): Promise<Result<void, Error>>
    }

    class UMA15Integration {
        - uma15Client: UMA15Client
        + updateProfile(foto: Foto): Promise<Result<void, Error>>
        + notifyFotoSubida(foto: Foto): Promise<Result<void, Error>>
        + notifyFotoEliminada(fotoId: UUID): Promise<Result<void, Error>>
    }

    class UMA16Integration {
        - uma16Client: UMA16Client
        + applyVisibilityPolicies(foto: Foto): Promise<Result<void, Error>>
        + notifyVisibilidadCambiada(foto: Foto): Promise<Result<void, Error>>
    }

    class VersioningManager {
        - fotoVerRepo: FotoVersionRepository
        - persistMgr: PersistenceManager
        + createVersion(foto: Foto, nuevaFoto: ArchivoFoto): Promise<Result<FotoVersion, Error>>
        + restoreVersion(fotoId: UUID, versionId: UUID): Promise<Result<void, Error>>
        + listVersions(fotoId: UUID): Promise<Result<FotoVersion[], Error>>
        + deleteVersion(versionId: UUID): Promise<Result<void, Error>>
    }

    class DeletionManager {
        - fotoElimRepo: FotoEliminadaRepository
        - cdnMgr: CDNManager
        - s3Mgr: S3Manager
        + deletePhoto(fotoId: UUID): Promise<Result<void, Error>>
        + restorePhoto(fotoId: UUID): Promise<Result<void, Error>>
        + deletePermanently(fotoId: UUID): Promise<Result<void, Error>>
        + listDeletedPhotos(): Promise<Result<FotoEliminada[], Error>>
    }

    class FallbackManager {
        - s3Mgr: S3Manager
        - cdnMgr: CDNManager
        - hashCalc: HashCalculator
        + handleCDNFallback(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>>
        + handleS3Fallback(foto: Foto): Promise<Result<void, Error>>
        + handleHashFallback(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>>
        + scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>
    }

    class StatisticsCalculator {
        + calculateStatistics(foto: Foto): Promise<Result<EstadisticasFoto, Error>>
        + calculateBatchStatistics(fotos: Foto[]): Promise<Result<JSONB, Error>>
    }

    class FotoFactory {
        + {static} create(archivo: ArchivoFoto, metadata: MetadataEXIF, equinoId: UUID, visibilidad: VisibilidadFoto): Result<Foto, Error>
    }

    class ConsentimientoFactory {
        + {static} create(actorDID: DID, fotoId: UUID, tipo: TipoConsentimientoEnum): Result<ConsentimientoGeolocalizacion, Error>
    }

    class FotoValidaSpecification {
        + isSatisfiedBy(foto: Foto): boolean
    }

    class MetadataSanitizadaSpecification {
        + isSatisfiedBy(metadata: MetadataEXIF): boolean
    }

    class VisibilidadAplicableSpecification {
        + isSatisfiedBy(visibilidad: VisibilidadFoto, actor: ActorContext): boolean
    }

    class SubirFotoCommand <<DTO>> {
        + archivo: File
        + equinoId: UUID
        + visibilidad: VisibilidadFotoDTO
        + tags: EtiquetaDTO[]
        + consentimientoGPS: boolean
    }

    class CambiarVisibilidadCommand <<DTO>> {
        + fotoId: UUID
        + visibilidad: VisibilidadFotoDTO
    }

    class VersionarFotoCommand <<DTO>> {
        + fotoId: UUID
        + nuevaFoto: File
    }

    class FotoResponse <<DTO>> {
        + id: UUID
        + equinoId: UUID
        + archivo: ArchivoFotoDTO
        + metadata: MetadataEXIFDTO
        + ubicacion: UbicacionGPSDTO?
        + hashPerceptual: string
        + checksum: string
        + visibilidad: VisibilidadFotoDTO
        + estado: EstadoFotoEnum
        + versiones: FotoVersionDTO[]
        + miniaturas: FotoMiniaturaDTO[]
        + tags: EtiquetaDTO[]
        + urls: FotoUrlsDTO
        + audit_trail_ref: string
    }

    class FotoUrlsDTO <<DTO>> {
        + original: string
        + small: string
        + medium: string
        + large: string
    }

    class FotoListResponse <<DTO>> {
        + fotos: FotoResponse[]
        + total: number
        + pagination: PaginationDTO
    }

    class AuditTrailResponse <<DTO>> {
        + entries: AuditEntryDTO[]
        + total: number
        + pagination: PaginationDTO
    }
}

package "Interface Layer" {

    class FotoController {
        - coordinator: FotoCoordinator
        + post(body: SubirFotoDTO, headers: RequestHeaders): Promise<Response>
        + get(id: UUID, headers: RequestHeaders): Promise<Response>
        + list(queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + patchVisibilidad(id: UUID, body: CambiarVisibilidadDTO, headers: RequestHeaders): Promise<Response>
        + delete(id: UUID, headers: RequestHeaders): Promise<Response>
        + postVersionar(id: UUID, body: VersionarFotoDTO, headers: RequestHeaders): Promise<Response>
        + postTag(id: UUID, body: EtiquetaDTO, headers: RequestHeaders): Promise<Response>
        + postOrden(equinoId: UUID, body: OrdenDTO, headers: RequestHeaders): Promise<Response>
        + getAuditTrail(id: UUID, queryParams: QueryParams, headers: RequestHeaders): Promise<Response>
        + postBulk(body: SubirFotoBulkDTO, headers: RequestHeaders): Promise<Response>
    }

    class SubirFotoDTO {
        + archivo_id: string
        + equino_id: string
        + visibilidad: object
        + tags: object[]
        + consentimiento_gps: boolean
    }

    class CambiarVisibilidadDTO {
        + tipo: string
        + roles_permitidos: string[]
    }

    class VersionarFotoDTO {
        + archivo_id: string
    }
}

package "Infrastructure Layer" {

    class PostgreSQLFotoRepository {
        - connection: Pool
        + save(foto: Foto): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Foto, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<Foto[], Error>>
        + findByChecksum(checksum: string): Promise<Result<Foto, Error>>
        + findByHashPerceptual(hash: HashPerceptual, umbral: number): Promise<Result<Foto[], Error>>
    }

    class PostgreSQLConsentimientoRepository {
        - connection: Pool
        + save(consentimiento: ConsentimientoGeolocalizacion): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>
        + findByFotoId(fotoId: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>
        + findVigentes(): Promise<Result<ConsentimientoGeolocalizacion[], Error>>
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

    class S3Client {
        - httpClient: HttpClient
        + upload(archivo: ArchivoFoto): Promise<Result<string, Error>>
        + delete(fotoId: UUID): Promise<Result<void, Error>>
        + moveToQuarantine(fotoId: UUID): Promise<Result<void, Error>>
        + getURL(fotoId: UUID): Promise<Result<string, Error>>
    }

    class CDNClient {
        - httpClient: HttpClient
        + upload(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>>
        + invalidate(fotoId: UUID): Promise<Result<void, Error>>
        + delete(fotoId: UUID): Promise<Result<void, Error>>
        + getURL(fotoId: UUID, tamano: TamanoMiniaturaEnum): Promise<Result<string, Error>>
    }

    class UMA15Client {
        - httpClient: HttpClient
        + updateProfile(foto: Foto): Promise<Result<void, Error>>
    }

    class UMA16Client {
        - httpClient: HttpClient
        + applyVisibilityPolicies(foto: Foto): Promise<Result<void, Error>>
    }

    class EXIFParser {
        + parse(archivo: ArchivoFoto): Promise<Result<MetadataEXIF, Error>>
        + detectFormat(archivo: ArchivoFoto): Promise<Result<FormatoFotoEnum, Error>>
        + extractGPS(metadata: MetadataEXIF): Result<UbicacionGPS?, Error>
    }

    class HashPerceptualService {
        + calculatePHash(archivo: ArchivoFoto): Promise<Result<string, Error>>
        + calculateDHash(archivo: ArchivoFoto): Promise<Result<string, Error>>
        + compare(hash1: string, hash2: string): Promise<Result<number, Error>>
    }
}

' Relaciones de dominio
Foto "1" *-- "0..*" FotoVersion : "tiene versiones"
Foto "1" *-- "0..*" FotoMiniatura : "tiene miniaturas"
Foto "1" *-- "0..*" FotoTag : "tiene etiquetas"
Foto "1" -- "0..1" ConsentimientoGeolocalizacion : "tiene consentimiento"
Foto "1" -- "0..1" FotoEliminada : "historial de eliminaciones"

Foto "1" -- "1" ArchivoFoto : "archivo"
Foto "1" -- "1" MetadataEXIF : "metadata"
Foto "0..1" -- "0..1" UbicacionGPS : "ubicacion"
Foto "1" -- "1" HashPerceptual : "hash perceptual"
Foto "1" -- "1" ChecksumFoto : "checksum"
Foto "1" -- "1" VisibilidadFoto : "visibilidad"

FotoVersion "1" -- "1" ArchivoFoto : "archivo"
FotoVersion "1" -- "1" ChecksumFoto : "checksum"
FotoVersion "0..1" -- "0..1" MetadataEXIF : "metadata"

FotoMiniatura "1" -- "1" TamanoMiniaturaEnum : "tamano"
FotoMiniatura "1" -- "1" DimensionesFoto : "dimensiones"

FotoTag "1" -- "1" Etiqueta : "etiqueta"
FotoTag "1" -- "1" TipoEtiquetaEnum : "tipo"

ConsentimientoGeolocalizacion "1" -- "1" TipoConsentimientoEnum : "tipo"
ConsentimientoGeolocalizacion "1" -- "1" EstadoConsentimientoEnum : "estado"

FotoEliminada "1" -- "1" EstadoEliminacionEnum : "estado"

ArchivoFoto "1" -- "1" FormatoFotoEnum : "formato"

VisibilidadFoto "1" -- "1" VisibilidadFotoEnum : "tipo"

MetadataEXIF "0..1" -- "0..1" UbicacionGPS : "GPS si presente"

AuditEntry "1" -- "1" FirmaHibrida : "firmado con"

Foto ..> FotoSubida : "emite"
Foto ..> FotoEliminadaEvent : "emite"
Foto ..> VisibilidadCambiada : "emite"
Foto ..> FotoVersionada : "emite"
Foto ..> DuplicadaDetectada : "emite"
Foto ..> GeolocalizacionConsentida : "emite"

' Relaciones de aplicacion
FotoCoordinator --> FileValidator
FotoCoordinator --> MetadataValidator
FotoCoordinator --> SizeValidator
FotoCoordinator --> ChecksumCalculator
FotoCoordinator --> EXIFExtractor
FotoCoordinator --> MetadataSanitizer
FotoCoordinator --> PhotoEncryptor
FotoCoordinator --> GPSEncryptor
FotoCoordinator --> ConsentValidator
FotoCoordinator --> ThumbnailGenerator
FotoCoordinator --> HashCalculator
FotoCoordinator --> DuplicateDetector
FotoCoordinator --> PhotoAssociator
FotoCoordinator --> VisibilityApplier
FotoCoordinator --> PersistenceManager
FotoCoordinator --> AuditTrailManager
FotoCoordinator --> EventPublisher
FotoCoordinator --> SealingManager
FotoCoordinator --> CDNManager
FotoCoordinator --> S3Manager
FotoCoordinator --> NotificationService
FotoCoordinator --> UMA15Integration
FotoCoordinator --> UMA16Integration
FotoCoordinator --> VersioningManager
FotoCoordinator --> DeletionManager
FotoCoordinator --> FallbackManager
FotoCoordinator --> StatisticsCalculator

FileValidator --> EXIFParser
EXIFExtractor --> EXIFParser
ThumbnailGenerator --> HashPerceptualService
HashCalculator --> HashPerceptualService
DuplicateDetector --> HashCalculator
DuplicateDetector --> FallbackManager
PhotoAssociator --> HITOClient
CDNManager --> CDNClient
CDNManager --> FallbackManager
S3Manager --> S3Client
S3Manager --> FallbackManager
NotificationService --> NOTIFYClient
UMA15Integration --> UMA15Client
UMA16Integration --> UMA16Client
AuditTrailManager --> KIZUSHIClient
SealingManager --> KIZUSHIClient
PersistenceManager --> FotoRepository
PersistenceManager --> ConsentimientoRepository
EventPublisher --> KafkaEventPublisher

' Relaciones de interfaz
FotoController --> FotoCoordinator
FotoController --> SubirFotoDTO
FotoController --> CambiarVisibilidadDTO
FotoController --> VersionarFotoDTO

' Relaciones de infraestructura
PostgreSQLFotoRepository ..|> FotoRepository
PostgreSQLConsentimientoRepository ..|> ConsentimientoRepository
KafkaEventPublisher ..|> EventPublisher

note right of Foto
  **Aggregate Root:**
  - Controla gestion multimedia
  - Valida formato y tamano
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-15/16
  - Maneja versionado
  - Procesa asincronamente
end note

note right of FotoCoordinator
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de gestion de fotos
  con cifrado y audit trail
end note

note right of PhotoEncryptor
  **Cifrado de Fotos:**
  - AES-256-GCM
  - Cifrado en reposo
  - Integridad verificada
end note

note right of GPSEncryptor
  **Cifrado de GPS:**
  - AES-256-GCM
  - Solo con consentimiento
  - GDPR Art. 25 compliant
end note

note right of ThumbnailGenerator
  **Generador de Miniaturas:**
  - 3 tamanos (small, medium, large)
  - Procesamiento asincrono
  - Almacenamiento en CDN
end note

note right of HashCalculator
  **Calculador de Hash:**
  - pHash o dHash
  - Deteccion de duplicadas
  - Threshold configurable
end note

note right of CDNManager
  **Gestor de CDN:**
  - Almacenamiento de miniaturas
  - Invalidacion rapida
  - Fallback a S3 directo
end note

note right of S3Manager
  **Gestor de S3:**
  - Almacenamiento de fotos cifradas
  - WORM storage
  - Retention 20+ anos
  - Fallback a queue local
end note

note right of VersioningManager
  **Gestor de Versionado:**
  - Snapshot de version anterior
  - Preservacion de historial
  - Restauracion posible
end note

note right of DeletionManager
  **Gestor de Eliminacion:**
  - Soft delete
  - Cuarentena 30 dias
  - Restauracion posible
end note

note right of FallbackManager
  **Gestor de Fallbacks:**
  - S3 directo si CDN falla
  - Queue local si S3 falla
  - Validacion manual si hash falla
end note

@enduml

```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Foto |
| **Domain** | Entity | 6 | Foto, FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada |
| **Domain** | Value Object | 11 | ArchivoFoto, FormatoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry |
| **Domain** | Domain Event | 6 | FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida |
| **Domain** | Repository Port | 2 | FotoRepository, ConsentimientoRepository |
| **Application** | Coordinator | 1 | FotoCoordinator |
| **Application** | Validators | 5 | FileValidator, MetadataValidator, SizeValidator, ConsentValidator, VisibilityApplier |
| **Application** | Extractors/Calculators | 4 | EXIFExtractor, ChecksumCalculator, HashCalculator, StatisticsCalculator |
| **Application** | Encryptors | 2 | PhotoEncryptor, GPSEncryptor |
| **Application** | Generators | 2 | ThumbnailGenerator, MetadataSanitizer |
| **Application** | Detectors/Associators | 2 | DuplicateDetector, PhotoAssociator |
| **Application** | Managers | 10 | PersistenceManager, AuditTrailManager, SealingManager, CDNManager, S3Manager, VersioningManager, DeletionManager, FallbackManager, NotificationService, EventPublisher |
| **Application** | Integrations | 2 | UMA15Integration, UMA16Integration |
| **Application** | Factories | 2 | FotoFactory, ConsentimientoFactory |
| **Application** | Specifications | 3 | FotoValida, MetadataSanitizada, VisibilidadAplicable |
| **Application** | DTOs | 6 | SubirFotoCommand, CambiarVisibilidadCommand, VersionarFotoCommand, FotoResponse, FotoListResponse, AuditTrailResponse |
| **Interface** | Controller | 1 | FotoController |
| **Interface** | DTOs | 3 | SubirFotoDTO, CambiarVisibilidadDTO, VersionarFotoDTO |
| **Infrastructure** | Repository Adapters | 2 | PostgreSQLFotoRepository, PostgreSQLConsentimientoRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 10 | S3Client, CDNClient, UMA15Client, UMA16Client, KIZUSHIClient, SHUGOClient, HITOClient, NOTIFYClient, EXIFParser, HashPerceptualService |
| **TOTAL** | — | **~90** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Foto (con gestión multimedia)

```typescript
// domain/entities/foto.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { ArchivoFoto } from '../value-objects/archivo-foto.vo';
import { MetadataEXIF } from '../value-objects/metadata-exif.vo';
import { UbicacionGPS } from '../value-objects/ubicacion-gps.vo';
import { HashPerceptual } from '../value-objects/hash-perceptual.vo';
import { ChecksumFoto } from '../value-objects/checksum-foto.vo';
import { VisibilidadFoto } from '../value-objects/visibilidad-foto.vo';
import { EstadoFotoEnum } from '../value-objects/estado-foto.enum';
import { FotoVersion } from './foto-version.entity';
import { FotoMiniatura } from './foto-miniatura.entity';
import { FotoTag } from './foto-tag.entity';
import { ConsentimientoGeolocalizacion } from './consentimiento-geolocalizacion.entity';
import { FotoEliminada } from './foto-eliminada.entity';
import { FotoSubida } from '../events/foto-subida.event';
import { FotoEliminadaEvent } from '../events/foto-eliminada.event';
import { VisibilidadCambiada } from '../events/visibilidad-cambiada.event';
import { FotoVersionada } from '../events/foto-versionada.event';
import { DuplicadaDetectada } from '../events/duplicada-detectada.event';
import { GeolocalizacionConsentida } from '../events/geolocalizacion-consentida.event';

export class Foto extends AggregateRoot {
  private constructor(props: FotoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: FotoRepository): Promise<Result<Foto, Error>> {
    const fotoResult = await repo.findById(id);
    if (fotoResult.isFailure) return Result.fail(fotoResult.error);
    
    const foto = fotoResult.value;
    
    // INV-UC08-012: Tenant isolation
    // (Se valida a nivel de aplicación)
    
    return Result.ok(foto);
  }
  
  public subirFoto(archivo: ArchivoFoto): Result<void, Error> {
    // INV-UC08-001: Archivo válido
    if (!archivo.validar()) {
      return Result.fail(new ArchivoInvalidoError(archivo.nombre));
    }
    
    // INV-UC08-008: Foto cifrada
    if (!archivo.esCifrado()) {
      return Result.fail(new FotoNoCifradaError());
    }
    
    // Cambiar estado
    this.estado = EstadoFotoEnum.Activa;
    this.version += 1;
    this.updatedAt = new Date();
    
    // Emitir evento
    this.addEvent(new FotoSubida({
      fotoId: this.id,
      equinoId: this.equinoId,
      archivo: this.archivo,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public cambiarVisibilidad(visibilidad: VisibilidadFoto): Result<void, Error> {
    if (this.estado !== EstadoFotoEnum.Activa && this.estado !== EstadoFotoEnum.Versionada) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'Activa/Versionada'));
    }
    
    // INV-UC08-005: Visibilidad consistente
    if (!visibilidad.esAplicable()) {
      return Result.fail(new VisibilidadInvalidaError());
    }
    
    const visibilidadAnterior = this.visibilidad;
    this.visibilidad = visibilidad;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new VisibilidadCambiada({
      fotoId: this.id,
      visibilidadAnterior,
      visibilidadNueva: visibilidad,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public versionar(nuevaFoto: ArchivoFoto): Result<void, Error> {
    if (this.estado !== EstadoFotoEnum.Activa) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoFotoEnum.Activa));
    }
    
    // Crear versión anterior
    const versionAnterior = FotoVersion.crear(
      this.id,
      this.versiones.length + 1,
      this.archivo
    );
    if (versionAnterior.isFailure) return Result.fail(versionAnterior.error);
    
    this.versiones.push(versionAnterior.value);
    this.archivo = nuevaFoto;
    this.estado = EstadoFotoEnum.Versionada;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new FotoVersionada({
      fotoId: this.id,
      versionAnteriorId: versionAnterior.value.id,
      versionNuevaId: this.id,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public eliminar(): Result<void, Error> {
    if (this.estado === EstadoFotoEnum.Eliminada || this.estado === EstadoFotoEnum.EnCuarentena) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'no Eliminada/EnCuarentena'));
    }
    
    // INV-UC08-015: Eliminación segura
    const eliminada = FotoEliminada.crear(this.id);
    if (eliminada.isFailure) return Result.fail(eliminada.error);
    
    this.eliminada = eliminada.value;
    this.estado = EstadoFotoEnum.EnCuarentena;
    this.deletedAt = new Date();
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new FotoEliminadaEvent({
      fotoId: this.id,
      fechaEliminacion: this.deletedAt,
      fechaEliminacionDefinitiva: new Date(this.deletedAt.getTime() + 30 * 24 * 60 * 60 * 1000),
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public agregarTag(etiqueta: Etiqueta): Result<void, Error> {
    if (this.estado !== EstadoFotoEnum.Activa && this.estado !== EstadoFotoEnum.Versionada) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'Activa/Versionada'));
    }
    
    // INV-UC08-016: Tags únicos
    if (this.tags.some(t => t.etiqueta.nombre === etiqueta.nombre)) {
      return Result.fail(new EtiquetaDuplicadaError(etiqueta.nombre));
    }
    
    const tag = FotoTag.crear(this.id, etiqueta, TipoEtiquetaEnum.Otro);
    if (tag.isFailure) return Result.fail(tag.error);
    
    this.tags.push(tag.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-UC08-001: Archivo válido
    if (!this.archivo.validar()) {
      throw new InvarianteVioladoError(`Archivo invalido: ${this.archivo.nombre}`);
    }
    
    // INV-UC08-002: Metadata sanitizada
    if (!this.metadata.sanitizada) {
      throw new InvarianteVioladoError('Metadata debe estar sanitizada');
    }
    
    // INV-UC08-003: Checksum único
    if (!this.checksum.validar()) {
      throw new InvarianteVioladoError('Checksum invalido');
    }
    
    // INV-UC08-004: Hash perceptual calculado
    if (!this.hashPerceptual) {
      throw new InvarianteVioladoError('Hash perceptual debe estar calculado');
    }
    
    // INV-UC08-008: Foto cifrada
    if (!this.archivo.esCifrado()) {
      throw new InvarianteVioladoError('Foto debe estar cifrada');
    }
    
    // INV-UC08-009: GPS cifrado si presente
    if (this.ubicacion && !this.ubicacion.esCifrado()) {
      throw new InvarianteVioladoError('GPS debe estar cifrado si presente');
    }
    
    // INV-UC08-010: Consentimiento vigente si GPS presente
    if (this.ubicacion && (!this.consentimiento || !this.consentimiento.esVigente())) {
      throw new InvarianteVioladoError('Consentimiento vigente requerido para GPS');
    }
    
    // INV-UC08-011: Miniaturas generadas
    if (this.miniaturas.length !== 3) {
      throw new InvarianteVioladoError('Deben existir 3 miniaturas (small, medium, large)');
    }
    
    // INV-UC08-012: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
    
    // INV-UC08-013: Equino válido
    if (!this.equinoId) {
      throw new InvarianteVioladoError(`equinoId es obligatorio`);
    }
    
    // INV-UC08-014: Versiones preservadas
    if (this.versiones.some(v => !v.archivo)) {
      throw new InvarianteVioladoError('Todas las versiones deben tener archivo preservado');
    }
    
    // INV-UC08-015: Eliminación segura
    if (this.deletedAt && this.estado !== EstadoFotoEnum.EnCuarentena && this.estado !== EstadoFotoEnum.Eliminada) {
      throw new InvarianteVioladoError('Foto con deletedAt debe estar en estado EnCuarentena o Eliminada');
    }
    
    // INV-UC08-016: Tags únicos
    const nombres = this.tags.map(t => t.etiqueta.nombre);
    if (new Set(nombres).size !== nombres.length) {
      throw new InvarianteVioladoError('Las etiquetas deben ser unicas por foto');
    }
    
    // INV-UC08-017: Visibilidad por defecto privada
    if (this.createdAt.getTime() === this.updatedAt.getTime() && this.visibilidad.tipo !== VisibilidadFotoEnum.Privada) {
      throw new InvarianteVioladoError('Visibilidad por defecto debe ser privada al crear');
    }
    
    // INV-UC08-018: Soft delete reversible
    if (this.estado === EstadoFotoEnum.EnCuarentena && !this.deletedAt) {
      throw new InvarianteVioladoError('Foto en cuarentena debe tener deletedAt');
    }
  }
}
```

### 6.2. Entity: FotoVersion

```typescript
// domain/entities/foto-version.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { ArchivoFoto } from '../value-objects/archivo-foto.vo';
import { ChecksumFoto } from '../value-objects/checksum-foto.vo';
import { MetadataEXIF } from '../value-objects/metadata-exif.vo';

export class FotoVersion extends Entity {
  private constructor(props: FotoVersionProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    fotoId: UUID,
    numeroVersion: number,
    archivo: ArchivoFoto
  ): Result<FotoVersion, Error> {
    // INV-VERSION-001: Número versión válido
    if (numeroVersion <= 0) {
      return Result.fail(new NumeroVersionInvalidoError(numeroVersion));
    }
    
    // INV-VERSION-002: Archivo presente
    if (!archivo) {
      return Result.fail(new ArchivoNoPresenteError());
    }
    
    const checksum = ChecksumFoto.crear(archivo.checksum, 'SHA-256');
    if (checksum.isFailure) return Result.fail(checksum.error);
    
    const version = new FotoVersion({
      id: uuidv4(),
      fotoId,
      numeroVersion,
      archivo,
      checksum: checksum.value,
      metadata: null,
      fechaVersion: new Date(),
      tenantId: uuidv4(),
    });
    
    return Result.ok(version);
  }
  
  public restaurar(): Result<void, Error> {
    // Lógica de restauración
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-VERSION-001: Número versión válido
    if (this.numeroVersion <= 0) {
      throw new InvarianteVioladoError(`Numero de version invalido: ${this.numeroVersion}`);
    }
    
    // INV-VERSION-002: Archivo presente
    if (!this.archivo) {
      throw new InvarianteVioladoError('Archivo es obligatorio');
    }
    
    // INV-VERSION-003: Checksum presente
    if (!this.checksum) {
      throw new InvarianteVioladoError('Checksum es obligatorio');
    }
    
    // INV-VERSION-004: Fecha versión válida
    if (this.fechaVersion > new Date()) {
      throw new InvarianteVioladoError('Fecha de version no puede ser futura');
    }
  }
}
```

### 6.3. Entity: FotoMiniatura

```typescript
// domain/entities/foto-miniatura.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TamañoMiniaturaEnum } from '../value-objects/tamano-miniatura.enum';
import { DimensionesFoto } from '../value-objects/dimensiones-foto.vo';

export class FotoMiniatura extends Entity {
  private constructor(props: FotoMiniaturaProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    fotoId: UUID,
    tamano: TamañoMiniaturaEnum,
    ancho: number,
    alto: number
  ): Result<FotoMiniatura, Error> {
    // INV-MINIATURA-001: Dimensiones válidas
    if (ancho <= 0 || alto <= 0) {
      return Result.fail(new DimensionesInvalidasError(ancho, alto));
    }
    
    const dimensiones = DimensionesFoto.crear(ancho, alto);
    if (dimensiones.isFailure) return Result.fail(dimensiones.error);
    
    const miniatura = new FotoMiniatura({
      id: uuidv4(),
      fotoId,
      tamano,
      dimensiones: dimensiones.value,
      cdnUrl: '',
      s3Key: '',
      tenantId: uuidv4(),
    });
    
    return Result.ok(miniatura);
  }
  
  public invalidarCache(): Result<void, Error> {
    // Lógica de invalidación de cache
    return Result.ok(undefined);
  }
  
  public eliminarDeCDN(): Result<void, Error> {
    // Lógica de eliminación de CDN
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-MINIATURA-001: Dimensiones válidas
    if (this.dimensiones.ancho <= 0 || this.dimensiones.alto <= 0) {
      throw new InvarianteVioladoError(`Dimensiones invalidas: ${this.dimensiones.ancho}x${this.dimensiones.alto}`);
    }
    
    // INV-MINIATURA-002: CDN URL presente
    if (!this.cdnUrl) {
      throw new InvarianteVioladoError('CDN URL es obligatorio');
    }
    
    // INV-MINIATURA-003: S3 Key presente
    if (!this.s3Key) {
      throw new InvarianteVioladoError('S3 Key es obligatorio');
    }
    
    // INV-MINIATURA-004: Tamaño único por foto
    // (Se valida a nivel de repositorio)
  }
}
```

### 6.4. Entity: ConsentimientoGeolocalizacion (Append-Only)

```typescript
// domain/entities/consentimiento-geolocalizacion.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoConsentimientoEnum } from '../value-objects/tipo-consentimiento.enum';
import { EstadoConsentimientoEnum } from '../value-objects/estado-consentimiento.enum';

export class ConsentimientoGeolocalizacion extends Entity {
  private constructor(props: ConsentimientoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    actorDID: DID,
    fotoId: UUID,
    tipo: TipoConsentimientoEnum
  ): Result<ConsentimientoGeolocalizacion, Error> {
    // INV-CONSENT-001: Actor DID válido
    if (!actorDID.startsWith('did:hayate:')) {
      return Result.fail(new ActorDIDInvalidoError(actorDID));
    }
    
    const consentimiento = new ConsentimientoGeolocalizacion({
      id: uuidv4(),
      actorDID,
      fotoId,
      tipoConsentimiento: tipo,
      version: 1,
      estado: EstadoConsentimientoEnum.Otorgado,
      fechaOtorgamiento: new Date(),
      fechaRevocacion: null,
      firmaDigital: {},
      tenantId: uuidv4(),
    });
    
    return Result.ok(consentimiento);
  }
  
  public revocar(): Result<void, Error> {
    // INV-CONSENT-006: Estado revocado implica fecha
    this.estado = EstadoConsentimientoEnum.Revocado;
    this.fechaRevocacion = new Date();
    
    return Result.ok(undefined);
  }
  
  public esVigente(): boolean {
    if (this.estado !== EstadoConsentimientoEnum.Otorgado) {
      return false;
    }
    
    const unAnioEnMs = 365 * 24 * 60 * 60 * 1000;
    const fechaExpiracion = new Date(this.fechaOtorgamiento.getTime() + unAnioEnMs);
    
    return new Date() < fechaExpiracion;
  }
  
  private validateInvariants(): void {
    // INV-CONSENT-001: Actor DID válido
    if (!this.actorDID.startsWith('did:hayate:')) {
      throw new InvarianteVioladoError(`Actor DID invalido: ${this.actorDID}`);
    }
    
    // INV-CONSENT-002: Tipo consentimiento válido
    if (!Object.values(TipoConsentimientoEnum).includes(this.tipoConsentimiento)) {
      throw new InvarianteVioladoError(`Tipo de consentimiento invalido: ${this.tipoConsentimiento}`);
    }
    
    // INV-CONSENT-003: Versión >= 1
    if (this.version < 1) {
      throw new InvarianteVioladoError(`Version debe ser >= 1: ${this.version}`);
    }
    
    // INV-CONSENT-004: Fecha otorgamiento válida
    if (this.fechaOtorgamiento > new Date()) {
      throw new InvarianteVioladoError('Fecha de otorgamiento no puede ser futura');
    }
    
    // INV-CONSENT-005: Fecha revocación consistente
    if (this.fechaRevocacion && this.fechaRevocacion < this.fechaOtorgamiento) {
      throw new InvarianteVioladoError('Fecha de revocacion debe ser >= fecha de otorgamiento');
    }
    
    // INV-CONSENT-006: Estado revocado implica fecha
    if (this.estado === EstadoConsentimientoEnum.Revocado && !this.fechaRevocacion) {
      throw new InvarianteVioladoError('Consentimiento revocado debe tener fecha de revocacion');
    }
    
    // INV-CONSENT-007: Firma digital válida
    if (!this.firmaDigital || typeof this.firmaDigital !== 'object') {
      throw new InvarianteVioladoError('Firma digital debe ser un objeto JSON valido');
    }
  }
}

// Nota: Esta entidad es append-only. Los triggers de BD previenen UPDATE y DELETE.
```

### 6.5. Entity: FotoEliminada

```typescript
// domain/entities/foto-eliminada.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { EstadoEliminacionEnum } from '../value-objects/estado-eliminacion.enum';

export class FotoEliminada extends Entity {
  private constructor(props: FotoEliminadaProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(fotoId: UUID): Result<FotoEliminada, Error> {
    const fechaEliminacion = new Date();
    const fechaEliminacionDefinitiva = new Date(fechaEliminacion.getTime() + 30 * 24 * 60 * 60 * 1000);
    
    const eliminada = new FotoEliminada({
      id: uuidv4(),
      fotoId,
      fechaEliminacion,
      fechaEliminacionDefinitiva,
      estado: EstadoEliminacionEnum.EnCuarentena,
      s3Key: '',
      tenantId: uuidv4(),
    });
    
    return Result.ok(eliminada);
  }
  
  public restaurar(): Result<void, Error> {
    // INV-ELIM-001: Fecha eliminación válida
    if (new Date() > this.fechaEliminacionDefinitiva) {
      return Result.fail(new FotoYaEliminadaDefinitivamenteError());
    }
    
    this.estado = EstadoEliminacionEnum.Restaurado;
    
    return Result.ok(undefined);
  }
  
  public eliminarDefinitivamente(): Result<void, Error> {
    this.estado = EstadoEliminacionEnum.Eliminado;
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-ELIM-001: Fecha eliminación válida
    if (this.fechaEliminacion > new Date()) {
      throw new InvarianteVioladoError('Fecha de eliminacion no puede ser futura');
    }
    
    // INV-ELIM-002: Fecha eliminación definitiva consistente
    const diasDiferencia = (this.fechaEliminacionDefinitiva.getTime() - this.fechaEliminacion.getTime()) / (1000 * 60 * 60 * 24);
    if (Math.abs(diasDiferencia - 30) > 1) {
      throw new InvarianteVioladoError('Fecha de eliminacion definitiva debe ser fecha de eliminacion + 30 dias');
    }
    
    // INV-ELIM-003: S3 Key presente
    if (!this.s3Key) {
      throw new InvarianteVioladoError('S3 Key es obligatorio');
    }
    
    // INV-ELIM-004: Estado válido
    if (!Object.values(EstadoEliminacionEnum).includes(this.estado)) {
      throw new InvarianteVioladoError(`Estado invalido: ${this.estado}`);
    }
  }
}
```

### 6.6. Value Objects Clave

#### **ArchivoFoto**

```typescript
// domain/value-objects/archivo-foto.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { FormatoFotoEnum } from './formato-foto.enum';

export class ArchivoFoto extends ValueObject<ArchivoFotoProps> {
  private constructor(props: ArchivoFotoProps) {
    super(props);
  }
  
  public static crear(
    nombre: string,
    formato: FormatoFotoEnum,
    tamano: number,
    ancho: number,
    alto: number,
    checksum: string
  ): Result<ArchivoFoto, Error> {
    // Validar nombre
    if (nombre.length === 0 || nombre.length > 255) {
      return Result.fail(new NombreArchivoInvalidoError(nombre));
    }
    
    // Validar tamaño
    if (tamano <= 0 || tamano > 50 * 1024 * 1024) { // 50MB
      return Result.fail(new TamanoArchivoInvalidoError(tamano));
    }
    
    // Validar dimensiones
    if (ancho < 100 || ancho > 10000 || alto < 100 || alto > 10000) {
      return Result.fail(new DimensionesArchivoInvalidasError(ancho, alto));
    }
    
    // Validar checksum
    if (checksum.length !== 64) { // SHA-256
      return Result.fail(new ChecksumInvalidoError(checksum));
    }
    
    return Result.ok(new ArchivoFoto({
      nombre,
      formato,
      tamano,
      ancho,
      alto,
      checksum,
      fechaSubida: new Date(),
      cifrado: false,
    }));
  }
  
  public validar(): boolean {
    return this.props.nombre.length > 0 &&
           this.props.nombre.length <= 255 &&
           this.props.tamano > 0 &&
           this.props.tamano <= 50 * 1024 * 1024 &&
           this.props.ancho >= 100 &&
           this.props.ancho <= 10000 &&
           this.props.alto >= 100 &&
           this.props.alto <= 10000 &&
           this.props.checksum.length === 64;
  }
  
  public esCifrado(): boolean {
    return this.props.cifrado;
  }
  
  public equals(other: ArchivoFoto): boolean {
    return this.props.checksum === other.props.checksum;
  }
}
```

#### **MetadataEXIF**

```typescript
// domain/value-objects/metadata-exif.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class MetadataEXIF extends ValueObject<MetadataEXIFProps> {
  private constructor(props: MetadataEXIFProps) {
    super(props);
  }
  
  public static crear(
    camaraMarca: string,
    camaraModelo: string,
    fechaToma: DateTime,
    autor: string
  ): Result<MetadataEXIF, Error> {
    return Result.ok(new MetadataEXIF({
      camaraMarca,
      camaraModelo,
      fechaToma,
      autor,
      sanitizada: false,
    }));
  }
  
  public sanitizar(): Result<MetadataEXIF, Error> {
    // Eliminar datos sensibles
    const metadataSanitizada = new MetadataEXIF({
      ...this.props,
      sanitizada: true,
    });
    
    return Result.ok(metadataSanitizada);
  }
  
  public tieneGPS(): boolean {
    // Verificar si hay GPS en metadata
    return false; // Implementación específica
  }
  
  public equals(other: MetadataEXIF): boolean {
    return this.props.camaraMarca === other.props.camaraMarca &&
           this.props.camaraModelo === other.props.camaraModelo &&
           this.props.fechaToma.getTime() === other.props.fechaToma.getTime() &&
           this.props.autor === other.props.autor;
  }
}
```

#### **UbicacionGPS**

```typescript
// domain/value-objects/ubicacion-gps.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class UbicacionGPS extends ValueObject<UbicacionGPSProps> {
  private constructor(props: UbicacionGPSProps) {
    super(props);
  }
  
  public static crear(
    latitud: number,
    longitud: number,
    precision: number
  ): Result<UbicacionGPS, Error> {
    // Validar coordenadas
    if (latitud < -90 || latitud > 90) {
      return Result.fail(new LatitudInvalidaError(latitud));
    }
    
    if (longitud < -180 || longitud > 180) {
      return Result.fail(new LongitudInvalidaError(longitud));
    }
    
    if (precision <= 0) {
      return Result.fail(new PrecisionInvalidaError(precision));
    }
    
    return Result.ok(new UbicacionGPS({
      latitud,
      longitud,
      precision,
      cifrado: false,
    }));
  }
  
  public validar(): boolean {
    return this.props.latitud >= -90 &&
           this.props.latitud <= 90 &&
           this.props.longitud >= -180 &&
           this.props.longitud <= 180 &&
           this.props.precision > 0;
  }
  
  public esCifrado(): boolean {
    return this.props.cifrado;
  }
  
  public equals(other: UbicacionGPS): boolean {
    return this.props.latitud === other.props.latitud &&
           this.props.longitud === other.props.longitud &&
           this.props.precision === other.props.precision;
  }
}
```

#### **HashPerceptual**

```typescript
// domain/value-objects/hash-perceptual.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class HashPerceptual extends ValueObject<HashPerceptualProps> {
  private constructor(props: HashPerceptualProps) {
    super(props);
  }
  
  public static crear(
    valor: string,
    algoritmo: string
  ): Result<HashPerceptual, Error> {
    if (!valor || valor.length === 0) {
      return Result.fail(new HashValorInvalidoError());
    }
    
    if (!['pHash', 'dHash'].includes(algoritmo)) {
      return Result.fail(new HashAlgoritmoInvalidoError(algoritmo));
    }
    
    return Result.ok(new HashPerceptual({
      valor,
      algoritmo,
    }));
  }
  
  public comparar(otro: HashPerceptual): number {
    // Implementación de comparación de hashes
    // Retorna similitud entre 0 y 1
    return 0.0; // Placeholder
  }
  
  public esSimilar(otro: HashPerceptual, umbral: number): boolean {
    const similitud = this.comparar(otro);
    return similitud >= umbral;
  }
  
  public equals(other: HashPerceptual): boolean {
    return this.props.valor === other.props.valor &&
           this.props.algoritmo === other.props.algoritmo;
  }
}
```

#### **VisibilidadFoto**

```typescript
// domain/value-objects/visibilidad-foto.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { VisibilidadFotoEnum } from './visibilidad-foto.enum';

export class VisibilidadFoto extends ValueObject<VisibilidadFotoProps> {
  private constructor(props: VisibilidadFotoProps) {
    super(props);
  }
  
  public static crear(tipo: VisibilidadFotoEnum): Result<VisibilidadFoto, Error> {
    return Result.ok(new VisibilidadFoto({
      tipo,
      rolesPermitidos: [],
    }));
  }
  
  public esPublica(): boolean {
    return this.props.tipo === VisibilidadFotoEnum.Publica;
  }
  
  public esPrivada(): boolean {
    return this.props.tipo === VisibilidadFotoEnum.Privada;
  }
  
  public esRestringida(): boolean {
    return this.props.tipo === VisibilidadFotoEnum.Restringida;
  }
  
  public esAplicable(actor?: ActorContext): boolean {
    if (!actor) return true;
    
    if (this.esPublica()) return true;
    if (this.esPrivada()) return actor.tenantId === this.props.tenantId;
    if (this.esRestringida()) return this.props.rolesPermitidos.includes(actor.rol);
    
    return false;
  }
  
  public equals(other: VisibilidadFoto): boolean {
    return this.props.tipo === other.props.tipo &&
           JSON.stringify(this.props.rolesPermitidos) === JSON.stringify(other.props.rolesPermitidos);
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
    recurso: string
  ): Result<AuditEntry, Error> {
    // Validar actor DID
    if (!actorDID.startsWith('did:hayate:')) {
      return Result.fail(new ActorDIDInvalidoError(actorDID));
    }
    
    // Validar acción
    const accionesValidas = [
      'FotoSubida',
      'FotoEliminada',
      'VisibilidadCambiada',
      'FotoVersionada',
      'DuplicadaDetectada',
      'GeolocalizacionConsentida',
      'ConsentimientoOtorgado',
      'ConsentimientoRevocado',
    ];
    
    if (!accionesValidas.includes(accion)) {
      return Result.fail(new AccionInvalidaError(accion));
    }
    
    return Result.ok(new AuditEntry({
      actorDID,
      accion,
      recurso,
      fecha: new Date(),
      firmaPQC: null,
      ltvArchiveRef: null,
    }));
  }
  
  public sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error> {
    // INV: Firma PQC válida
    if (!firma.valida()) {
      return Result.fail(new FirmaPQCInvalidaError());
    }
    
    this.props.firmaPQC = firma;
    this.props.ltvArchiveRef = ltvRef;
    
    return Result.ok(undefined);
  }
  
  public equals(other: AuditEntry): boolean {
    return this.props.actorDID === other.props.actorDID &&
           this.props.accion === other.props.accion &&
           this.props.recurso === other.props.recurso &&
           this.props.fecha.getTime() === other.props.fecha.getTime();
  }
}
```

### 6.7. Domain Events

```typescript
// domain/events/foto-subida.event.ts
import { DomainEvent } from '../base/domain-event';
import { ArchivoFoto } from '../value-objects/archivo-foto.vo';

export class FotoSubida extends DomainEvent {
  constructor(
    public readonly fotoId: UUID,
    public readonly equinoId: UUID,
    public readonly archivo: ArchivoFoto,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.foto.subida',
      source: `/uma/fotos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        fotoId: this.fotoId,
        equinoId: this.equinoId,
        archivo: {
          nombre: this.archivo.nombre,
          formato: this.archivo.formato,
          tamano: this.archivo.tamano,
          checksum: this.archivo.checksum,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/foto-eliminada.event.ts
export class FotoEliminadaEvent extends DomainEvent {
  constructor(
    public readonly fotoId: UUID,
    public readonly fechaEliminacion: DateTime,
    public readonly fechaEliminacionDefinitiva: DateTime,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.foto.eliminada',
      source: `/uma/fotos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        fotoId: this.fotoId,
        fechaEliminacion: this.fechaEliminacion.toISOString(),
        fechaEliminacionDefinitiva: this.fechaEliminacionDefinitiva.toISOString(),
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/visibilidad-cambiada.event.ts
export class VisibilidadCambiada extends DomainEvent {
  constructor(
    public readonly fotoId: UUID,
    public readonly visibilidadAnterior: VisibilidadFoto,
    public readonly visibilidadNueva: VisibilidadFoto,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.foto.visibilidad.cambiada',
      source: `/uma/fotos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        fotoId: this.fotoId,
        visibilidadAnterior: this.visibilidadAnterior.tipo,
        visibilidadNueva: this.visibilidadNueva.tipo,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/foto-versionada.event.ts
export class FotoVersionada extends DomainEvent {
  constructor(
    public readonly fotoId: UUID,
    public readonly versionAnteriorId: UUID,
    public readonly versionNuevaId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.foto.versionada',
      source: `/uma/fotos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        fotoId: this.fotoId,
        versionAnteriorId: this.versionAnteriorId,
        versionNuevaId: this.versionNuevaId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/duplicada-detectada.event.ts
export class DuplicadaDetectada extends DomainEvent {
  constructor(
    public readonly fotoId: UUID,
    public readonly fotoSimilarId: UUID,
    public readonly similitud: number,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.foto.duplicada.detectada',
      source: `/uma/fotos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        fotoId: this.fotoId,
        fotoSimilarId: this.fotoSimilarId,
        similitud: this.similitud,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/geolocalizacion-consentida.event.ts
export class GeolocalizacionConsentida extends DomainEvent {
  constructor(
    public readonly fotoId: UUID,
    public readonly consentimientoId: UUID,
    public readonly ubicacion: UbicacionGPS,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.foto.geolocalizacion.consentida',
      source: `/uma/fotos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        fotoId: this.fotoId,
        consentimientoId: this.consentimientoId,
        ubicacion: {
          latitud: this.ubicacion.latitud,
          longitud: this.ubicacion.longitud,
          precision: this.ubicacion.precision,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.8. Repository Ports

```typescript
// domain/ports/foto-repository.port.ts
export interface FotoRepository {
  save(foto: Foto, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Foto, Error>>;
  findByEquinoId(equinoId: UUID): Promise<Result<Foto[], Error>>;
  findByChecksum(checksum: string): Promise<Result<Foto, Error>>;
  findByHashPerceptual(hash: HashPerceptual, umbral: number): Promise<Result<Foto[], Error>>;
  getVersion(id: UUID): Promise<Result<number, Error>>;
}

// domain/ports/consentimiento-repository.port.ts
export interface ConsentimientoRepository {
  save(consentimiento: ConsentimientoGeolocalizacion, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>;
  findByFotoId(fotoId: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>;
  findVigentes(): Promise<Result<ConsentimientoGeolocalizacion[], Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. FotoCoordinator (Orchestrator)

```typescript
// application/services/foto-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { Foto } from '../../domain/entities/foto.entity';
import { FotoVersion } from '../../domain/entities/foto-version.entity';
import { FotoMiniatura } from '../../domain/entities/foto-miniatura.entity';
import { FotoTag } from '../../domain/entities/foto-tag.entity';
import { ConsentimientoGeolocalizacion } from '../../domain/entities/consentimiento-geolocalizacion.entity';
import { FotoEliminada } from '../../domain/entities/foto-eliminada.entity';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { MetadataEXIF } from '../../domain/value-objects/metadata-exif.vo';
import { UbicacionGPS } from '../../domain/value-objects/ubicacion-gps.vo';
import { HashPerceptual } from '../../domain/value-objects/hash-perceptual.vo';
import { VisibilidadFoto } from '../../domain/value-objects/visibilidad-foto.vo';
import { Etiqueta } from '../../domain/value-objects/etiqueta.vo';
import { SubirFotoCommand } from '../dtos/subir-foto.command';
import { CambiarVisibilidadCommand } from '../dtos/cambiar-visibilidad.command';
import { VersionarFotoCommand } from '../dtos/versionar-foto.command';
import { FotoResponse } from '../dtos/foto-response.dto';
import { FotoListResponse } from '../dtos/foto-list-response.dto';
import { AuditTrailResponse } from '../dtos/audit-trail-response.dto';

export class FotoCoordinator {
  constructor(
    private readonly fotoRepo: FotoRepository,
    private readonly consentRepo: ConsentimientoRepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly fileVal: FileValidator,
    private readonly metaVal: MetadataValidator,
    private readonly sizeVal: SizeValidator,
    private readonly checkCalc: ChecksumCalculator,
    private readonly exifExt: EXIFExtractor,
    private readonly metaSan: MetadataSanitizer,
    private readonly photoEnc: PhotoEncryptor,
    private readonly gpsEnc: GPSEncryptor,
    private readonly consVal: ConsentValidator,
    private readonly thumbGen: ThumbnailGenerator,
    private readonly hashCalc: HashCalculator,
    private readonly dupDet: DuplicateDetector,
    private readonly photoAssoc: PhotoAssociator,
    private readonly visApp: VisibilityApplier,
    private readonly persistMgr: PersistenceManager,
    private readonly auditMgr: AuditTrailManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly cdnMgr: CDNManager,
    private readonly s3Mgr: S3Manager,
    private readonly notifSvc: NotificationService,
    private readonly uma15Int: UMA15Integration,
    private readonly uma16Int: UMA16Integration,
    private readonly verMgr: VersioningManager,
    private readonly delMgr: DeletionManager,
    private readonly fallbackMgr: FallbackManager,
    private readonly statsCalc: StatisticsCalculator,
    private readonly uow: UnitOfWork
  ) {}
  
  public async subirFoto(
    command: SubirFotoCommand,
    actor: ActorContext
  ): Promise<Result<FotoResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:foto:create'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Validar relación actor-equino
      const relationResult = await this.photoAssoc.validateRelation(
        actor.did,
        command.equinoId
      );
      if (relationResult.isFailure) return Result.fail(relationResult.error);
      
      // 4. Validar archivo
      const archivoResult = await this.fileVal.validateFile(command.archivo);
      if (archivoResult.isFailure) return Result.fail(archivoResult.error);
      const archivo = archivoResult.value;
      
      // 5. Calcular checksum
      const checksumResult = await this.checkCalc.calcularChecksum(archivo);
      if (checksumResult.isFailure) return Result.fail(checksumResult.error);
      
      // 6. Verificar que no existe foto con mismo checksum
      const existenteResult = await this.fotoRepo.findByChecksum(checksumResult.value);
      if (existenteResult.isSuccess) {
        return Result.fail(new FotoDuplicadaError(existenteResult.value.id));
      }
      
      // 7. Extraer metadata EXIF
      const metadataResult = await this.exifExt.extractMetadata(archivo);
      if (metadataResult.isFailure) return Result.fail(metadataResult.error);
      let metadata = metadataResult.value;
      
      // 8. Sanitizar metadata
      const sanitizarResult = this.metaSan.sanitizeMetadata(metadata);
      if (sanitizarResult.isFailure) return Result.fail(sanitizarResult.error);
      metadata = sanitizarResult.value;
      
      // 9. Validar metadata
      const metaValResult = await this.metaVal.validateMetadata(metadata);
      if (metaValResult.isFailure) return Result.fail(metaValResult.error);
      
      // 10. Validar y cifrar GPS (si presente y consentimiento otorgado)
      let ubicacion: UbicacionGPS | null = null;
      let consentimiento: ConsentimientoGeolocalizacion | null = null;
      
      if (metadata.tieneGPS()) {
        const consentResult = await this.consVal.validateConsent(actor.did, command.fotoId);
        
        if (command.consentimientoGPS && consentResult.isSuccess && consentResult.value) {
          // Cifrar GPS
          const gpsResult = await this.gpsEnc.encryptGPS(metadata.ubicacion);
          if (gpsResult.isFailure) return Result.fail(gpsResult.error);
          ubicacion = gpsResult.value;
          
          // Crear consentimiento
          const consentimientoResult = await this.consVal.otorgarConsentimiento(
            actor.did,
            command.fotoId
          );
          if (consentimientoResult.isFailure) return Result.fail(consentimientoResult.error);
          consentimiento = consentimientoResult.value;
        } else {
          // Eliminar GPS de metadata
          const sinGPSResult = this.metaSan.removeGPS(metadata);
          if (sinGPSResult.isFailure) return Result.fail(sinGPSResult.error);
          metadata = sinGPSResult.value;
        }
      }
      
      // 11. Cifrar foto
      const cifrarResult = await this.photoEnc.encryptPhoto(archivo);
      if (cifrarResult.isFailure) return Result.fail(cifrarResult.error);
      const archivoCifrado = cifrarResult.value;
      
      // 12. Almacenar foto en S3
      const s3Result = await this.s3Mgr.storePhoto(archivoCifrado);
      if (s3Result.isFailure) {
        // Fallback a queue local
        const fallbackResult = await this.fallbackMgr.handleS3Fallback(archivoCifrado);
        if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
      }
      
      // 13. Generar miniaturas
      const miniaturasResult = await this.thumbGen.generateThumbnails(archivo);
      if (miniaturasResult.isFailure) return Result.fail(miniaturasResult.error);
      const miniaturas = miniaturasResult.value;
      
      // 14. Almacenar miniaturas en CDN
      const cdnResult = await this.cdnMgr.storeThumbnails(miniaturas);
      if (cdnResult.isFailure) {
        // Fallback a S3 directo
        const fallbackResult = await this.fallbackMgr.handleCDNFallback(miniaturas);
        if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
      }
      
      // 15. Calcular hash perceptual
      const hashResult = await this.hashCalc.calculateHash(archivo);
      if (hashResult.isFailure) return Result.fail(hashResult.error);
      const hash = hashResult.value;
      
      // 16. Detectar duplicadas
      const duplicadasResult = await this.dupDet.detectDuplicates(hash);
      if (duplicadasResult.isFailure) return Result.fail(duplicadasResult.error);
      const duplicadas = duplicadasResult.value;
      
      if (duplicadas.length > 0) {
        // Notificar al actor sobre duplicadas
        await this.notifSvc.notifyDuplicates(duplicadas);
        
        // Esperar decisión del actor (reemplazar/subir nueva/cancelar)
        // (Este paso se realiza en un endpoint separado)
      }
      
      // 17. Asociar foto con equino
      const asociarResult = await this.photoAssoc.associatePhoto(archivo, command.equinoId);
      if (asociarResult.isFailure) return Result.fail(asociarResult.error);
      
      // 18. Aplicar visibilidad por defecto (privada)
      const visibilidad = VisibilidadFoto.crear(VisibilidadFotoEnum.Privada);
      if (visibilidad.isFailure) return Result.fail(visibilidad.error);
      
      // 19. Crear foto
      const fotoResult = Foto.crear(
        archivoCifrado,
        metadata,
        command.equinoId,
        visibilidad.value
      );
      if (fotoResult.isFailure) return Result.fail(fotoResult.error);
      const foto = fotoResult.value;
      
      // 20. Agregar tags
      for (const etiqueta of command.tags) {
        const tagResult = foto.agregarTag(etiqueta);
        if (tagResult.isFailure) return Result.fail(tagResult.error);
      }
      
      // 21. Agregar miniaturas
      foto.miniaturas = miniaturas;
      
      // 22. Agregar hash perceptual
      foto.hashPerceptual = hash;
      
      // 23. Agregar checksum
      foto.checksum = ChecksumFoto.crear(checksumResult.value, 'SHA-256').value;
      
      // 24. Agregar ubicación (si consentimiento)
      if (ubicacion) {
        foto.ubicacion = ubicacion;
      }
      
      // 25. Agregar consentimiento (si otorgado)
      if (consentimiento) {
        foto.consentimiento = consentimiento;
      }
      
      // 26. Persistir foto
      await this.persistMgr.persistData(foto, tx);
      
      // 27. Persistir miniaturas
      for (const miniatura of miniaturas) {
        await this.persistMgr.persistMiniatura(miniatura, tx);
      }
      
      // 28. Persistir tags
      for (const tag of foto.tags) {
        await this.persistMgr.persistTag(tag, tx);
      }
      
      // 29. Persistir consentimiento (si existe)
      if (consentimiento) {
        await this.persistMgr.persistConsent(consentimiento, tx);
      }
      
      // 30. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'FotoSubida',
        foto.id
      );
      
      // 31. Emitir eventos
      const eventos = foto.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 32. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 33. Notificar a UMA-15
      await this.uma15Int.notifyFotoSubida(foto);
      
      // 34. Notificar a UMA-16
      await this.uma16Int.notifyVisibilidadCambiada(foto);
      
      // 35. Notificar al actor
      await this.notifSvc.notifyActor(foto);
      
      // 36. Construir respuesta
      const response: FotoResponse = {
        id: foto.id,
        equinoId: foto.equinoId,
        archivo: {
          nombre: foto.archivo.nombre,
          formato: foto.archivo.formato,
          tamano: foto.archivo.tamano,
          checksum: foto.archivo.checksum,
        },
        metadata: {
          camaraMarca: foto.metadata.camaraMarca,
          camaraModelo: foto.metadata.camaraModelo,
          fechaToma: foto.metadata.fechaToma,
          autor: foto.metadata.autor,
        },
        ubicacion: foto.ubicacion ? {
          latitud: foto.ubicacion.latitud,
          longitud: foto.ubicacion.longitud,
          precision: foto.ubicacion.precision,
        } : undefined,
        hashPerceptual: foto.hashPerceptual.valor,
        checksum: foto.checksum.valor,
        visibilidad: {
          tipo: foto.visibilidad.tipo,
          rolesPermitidos: foto.visibilidad.rolesPermitidos,
        },
        estado: foto.estado,
        versiones: foto.versiones.map(v => ({
          id: v.id,
          numeroVersion: v.numeroVersion,
          archivo: v.archivo.nombre,
        })),
        miniaturas: foto.miniaturas.map(m => ({
          id: m.id,
          tamano: m.tamano,
          cdnUrl: m.cdnUrl,
        })),
        tags: foto.tags.map(t => ({
          id: t.id,
          nombre: t.etiqueta.nombre,
          tipo: t.tipo,
        })),
        urls: {
          original: await this.s3Mgr.getPhotoURL(foto.id),
          small: await this.cdnMgr.getThumbnailURL(foto.id, TamañoMiniaturaEnum.Small),
          medium: await this.cdnMgr.getThumbnailURL(foto.id, TamañoMiniaturaEnum.Medium),
          large: await this.cdnMgr.getThumbnailURL(foto.id, TamañoMiniaturaEnum.Large),
        },
        audit_trail_ref: foto.auditEntry.firmaPQC.ltvArchiveRef,
      };
      
      return Result.ok(response);
    });
  }
  
  public async cambiarVisibilidad(
    command: CambiarVisibilidadCommand,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:foto:update'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar foto
      const fotoResult = await this.fotoRepo.findById(command.fotoId);
      if (fotoResult.isFailure) return Result.fail(fotoResult.error);
      const foto = fotoResult.value;
      
      // 3. Validar visibilidad
      const visibilidadResult = VisibilidadFoto.crear(command.visibilidad.tipo);
      if (visibilidadResult.isFailure) return Result.fail(visibilidadResult.error);
      
      // 4. Cambiar visibilidad
      const cambiarResult = foto.cambiarVisibilidad(visibilidadResult.value);
      if (cambiarResult.isFailure) return Result.fail(cambiarResult.error);
      
      // 5. Persistir cambios
      await this.persistMgr.persistData(foto, tx);
      
      // 6. Invalidar cache de CDN (si visibilidad cambió a privada)
      if (visibilidadResult.value.esPrivada()) {
        await this.cdnMgr.invalidateCache(foto.id);
      }
      
      // 7. Emitir evento
      const eventos = foto.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 8. Sellar eventos
      await this.sealMgr.sealEvents(eventos);
      
      // 9. Notificar a UMA-16
      await this.uma16Int.notifyVisibilidadCambiada(foto);
      
      // 10. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'VisibilidadCambiada',
        foto.id
      );
      
      return Result.ok(undefined);
    });
  }
  
  public async eliminarFoto(
    fotoId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:foto:delete'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar foto
      const fotoResult = await this.fotoRepo.findById(fotoId);
      if (fotoResult.isFailure) return Result.fail(fotoResult.error);
      const foto = fotoResult.value;
      
      // 3. Eliminar foto (soft delete)
      const eliminarResult = foto.eliminar();
      if (eliminarResult.isFailure) return Result.fail(eliminarResult.error);
      
      // 4. Mover a cuarentena
      await this.delMgr.deletePhoto(fotoId);
      
      // 5. Eliminar miniaturas de CDN
      await this.cdnMgr.deleteThumbnails(fotoId);
      
      // 6. Mover foto a bucket de cuarentena
      await this.s3Mgr.moveToQuarantine(fotoId);
      
      // 7. Persistir cambios
      await this.persistMgr.persistData(foto, tx);
      
      // 8. Emitir evento
      const eventos = foto.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 9. Sellar eventos
      await this.sealMgr.sealEvents(eventos);
      
      // 10. Notificar a UMA-15 y UMA-16
      await this.uma15Int.notifyFotoEliminada(fotoId);
      await this.uma16Int.notifyVisibilidadCambiada(foto);
      
      // 11. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'FotoEliminada',
        fotoId
      );
      
      // 12. Programar eliminación definitiva en 30 días
      await this.delMgr.schedulePermanentDeletion(fotoId, 30);
      
      return Result.ok(undefined);
    });
  }
  
  public async versionarFoto(
    command: VersionarFotoCommand,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación y permisos
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:foto:update'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 2. Cargar foto
      const fotoResult = await this.fotoRepo.findById(command.fotoId);
      if (fotoResult.isFailure) return Result.fail(fotoResult.error);
      const foto = fotoResult.value;
      
      // 3. Validar nueva foto
      const archivoResult = await this.fileVal.validateFile(command.nuevaFoto);
      if (archivoResult.isFailure) return Result.fail(archivoResult.error);
      
      // 4. Versionar foto
      const versionarResult = foto.versionar(archivoResult.value);
      if (versionarResult.isFailure) return Result.fail(versionarResult.error);
      
      // 5. Persistir cambios
      await this.persistMgr.persistData(foto, tx);
      
      // 6. Emitir evento
      const eventos = foto.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 7. Sellar eventos
      await this.sealMgr.sealEvents(eventos);
      
      // 8. Notificar a UMA-15
      await this.uma15Int.notifyFotoSubida(foto);
      
      // 9. Loggear en audit trail
      await this.auditMgr.logAuditEntry(
        actor.did,
        'FotoVersionada',
        foto.id
      );
      
      return Result.ok(undefined);
    });
  }
  
  public async consultarFoto(
    fotoId: UUID,
    actor: ActorContext
  ): Promise<Result<FotoResponse, Error>> {
    // 1. Validar autenticación y permisos
    const authResult = await this.authVal.validateToken(actor.token);
    if (authResult.isFailure) return Result.fail(authResult.error);
    
    const authzResult = await this.authzVal.checkPermission(
      authResult.value,
      'uma:foto:read'
    );
    if (authzResult.isFailure) return Result.fail(authzResult.error);
    
    // 2. Cargar foto
    const fotoResult = await this.fotoRepo.findById(fotoId);
    if (fotoResult.isFailure) return Result.fail(fotoResult.error);
    const foto = fotoResult.value;
    
    // 3. Validar visibilidad
    if (!foto.visibilidad.esAplicable(actor)) {
      return Result.fail(new VisibilidadNoAplicableError());
    }
    
    // 4. Construir respuesta
    const response: FotoResponse = {
      id: foto.id,
      equinoId: foto.equinoId,
      archivo: {
        nombre: foto.archivo.nombre,
        formato: foto.archivo.formato,
        tamano: foto.archivo.tamano,
        checksum: foto.archivo.checksum,
      },
      metadata: {
        camaraMarca: foto.metadata.camaraMarca,
        camaraModelo: foto.metadata.camaraModelo,
        fechaToma: foto.metadata.fechaToma,
        autor: foto.metadata.autor,
      },
      ubicacion: foto.ubicacion ? {
        latitud: foto.ubicacion.latitud,
        longitud: foto.ubicacion.longitud,
        precision: foto.ubicacion.precision,
      } : undefined,
      hashPerceptual: foto.hashPerceptual.valor,
      checksum: foto.checksum.valor,
      visibilidad: {
        tipo: foto.visibilidad.tipo,
        rolesPermitidos: foto.visibilidad.rolesPermitidos,
      },
      estado: foto.estado,
      versiones: foto.versiones.map(v => ({
        id: v.id,
        numeroVersion: v.numeroVersion,
        archivo: v.archivo.nombre,
      })),
      miniaturas: foto.miniaturas.map(m => ({
        id: m.id,
        tamano: m.tamano,
        cdnUrl: m.cdnUrl,
      })),
      tags: foto.tags.map(t => ({
        id: t.id,
        nombre: t.etiqueta.nombre,
        tipo: t.tipo,
      })),
      urls: {
        original: await this.s3Mgr.getPhotoURL(foto.id),
        small: await this.cdnMgr.getThumbnailURL(foto.id, TamañoMiniaturaEnum.Small),
        medium: await this.cdnMgr.getThumbnailURL(foto.id, TamañoMiniaturaEnum.Medium),
        large: await this.cdnMgr.getThumbnailURL(foto.id, TamañoMiniaturaEnum.Large),
      },
      audit_trail_ref: foto.auditEntry.firmaPQC.ltvArchiveRef,
    };
    
    return Result.ok(response);
  }
  
  public async listarFotos(
    equinoId: UUID,
    filtros: FotoFiltros,
    actor: ActorContext
  ): Promise<Result<FotoListResponse, Error>> {
    // 1. Validar autenticación y permisos
    const authResult = await this.authVal.validateToken(actor.token);
    if (authResult.isFailure) return Result.fail(authResult.error);
    
    const authzResult = await this.authzVal.checkPermission(
      authResult.value,
      'uma:foto:read'
    );
    if (authzResult.isFailure) return Result.fail(authzResult.error);
    
    // 2. Cargar fotos
    const fotosResult = await this.fotoRepo.findByEquinoId(equinoId);
    if (fotosResult.isFailure) return Result.fail(fotosResult.error);
    const fotos = fotosResult.value;
    
    // 3. Filtrar por visibilidad
    const fotosFiltradas = fotos.filter(f => f.visibilidad.esAplicable(actor));
    
    // 4. Aplicar filtros adicionales
    let fotosFiltradasFinal = fotosFiltradas;
    
    if (filtros.fechaDesde) {
      fotosFiltradasFinal = fotosFiltradasFinal.filter(f => 
        f.metadata.fechaToma >= filtros.fechaDesde
      );
    }
    
    if (filtros.fechaHasta) {
      fotosFiltradasFinal = fotosFiltradasFinal.filter(f => 
        f.metadata.fechaToma <= filtros.fechaHasta
      );
    }
    
    if (filtros.tags && filtros.tags.length > 0) {
      fotosFiltradasFinal = fotosFiltradasFinal.filter(f => 
        filtros.tags.some(tag => f.tags.some(t => t.etiqueta.nombre === tag))
      );
    }
    
    // 5. Ordenar
    if (filtros.orden === 'fecha_asc') {
      fotosFiltradasFinal.sort((a, b) => 
        a.metadata.fechaToma.getTime() - b.metadata.fechaToma.getTime()
      );
    } else if (filtros.orden === 'fecha_desc') {
      fotosFiltradasFinal.sort((a, b) => 
        b.metadata.fechaToma.getTime() - a.metadata.fechaToma.getTime()
      );
    }
    
    // 6. Paginar
    const paginacion = {
      page: filtros.page || 1,
      pageSize: filtros.pageSize || 20,
    };
    
    const inicio = (paginacion.page - 1) * paginacion.pageSize;
    const fin = inicio + paginacion.pageSize;
    const fotosPaginadas = fotosFiltradasFinal.slice(inicio, fin);
    
    // 7. Construir respuesta
    const response: FotoListResponse = {
      fotos: await Promise.all(fotosPaginadas.map(async f => ({
        id: f.id,
        equinoId: f.equinoId,
        archivo: {
          nombre: f.archivo.nombre,
          formato: f.archivo.formato,
          tamano: f.archivo.tamano,
          checksum: f.archivo.checksum,
        },
        metadata: {
          camaraMarca: f.metadata.camaraMarca,
          camaraModelo: f.metadata.camaraModelo,
          fechaToma: f.metadata.fechaToma,
          autor: f.metadata.autor,
        },
        visibilidad: {
          tipo: f.visibilidad.tipo,
          rolesPermitidos: f.visibilidad.rolesPermitidos,
        },
        estado: f.estado,
        urls: {
          original: await this.s3Mgr.getPhotoURL(f.id),
          small: await this.cdnMgr.getThumbnailURL(f.id, TamañoMiniaturaEnum.Small),
          medium: await this.cdnMgr.getThumbnailURL(f.id, TamañoMiniaturaEnum.Medium),
          large: await this.cdnMgr.getThumbnailURL(f.id, TamañoMiniaturaEnum.Large),
        },
      }))),
      total: fotosFiltradasFinal.length,
      pagination: {
        page: paginacion.page,
        pageSize: paginacion.pageSize,
        totalPages: Math.ceil(fotosFiltradasFinal.length / paginacion.pageSize),
      },
    };
    
    return Result.ok(response);
  }
  
  public async consultarAuditTrail(
    fotoId: UUID,
    actor: ActorContext
  ): Promise<Result<AuditTrailResponse, Error>> {
    // 1. Validar autenticación y permisos
    const authResult = await this.authVal.validateToken(actor.token);
    if (authResult.isFailure) return Result.fail(authResult.error);
    
    const authzResult = await this.authzVal.checkPermission(
      authResult.value,
      'uma:foto:audit'
    );
    if (authzResult.isFailure) return Result.fail(authzResult.error);
    
    // 2. Consultar audit trail
    const filtros: AuditFiltros = {
      recurso: fotoId,
    };
    
    const auditResult = await this.auditMgr.queryAuditTrail(filtros);
    if (auditResult.isFailure) return Result.fail(auditResult.error);
    const entries = auditResult.value;
    
    // 3. Construir respuesta
    const response: AuditTrailResponse = {
      entries: entries.map(e => ({
        id: e.id,
        actorDID: e.actorDID,
        accion: e.accion,
        recurso: e.recurso,
        fecha: e.fecha,
        firmaPQC: {
          clasica: e.firmaPQC.clasica,
          pqc: e.firmaPQC.pqc,
          timestamp: e.firmaPQC.timestamp,
          ltvArchiveRef: e.firmaPQC.ltvArchiveRef,
        },
      })),
      total: entries.length,
      pagination: {
        page: 1,
        pageSize: entries.length,
        totalPages: 1,
      },
    };
    
    return Result.ok(response);
  }
}
```

### 7.2. FileValidator

```typescript
// application/services/file-validator.service.ts
import { Result } from '../../domain/base/result';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { FormatoFotoEnum } from '../../domain/value-objects/formato-foto.enum';

export class FileValidator {
  private readonly MAX_SIZE = 50 * 1024 * 1024; // 50MB
  private readonly SUPPORTED_FORMATS = ['JPEG', 'PNG', 'HEIC', 'WebP', 'TIFF'];
  
  constructor(
    private readonly fileParser: FileParser,
    private readonly auditLogger: AuditLogger
  ) {}

  public async validateFile(archivo: File): Promise<Result<ArchivoFoto, Error>> {
    // 1. Validar formato
    const formatoResult = this.validateFormato(archivo);
    if (formatoResult.isFailure) return Result.fail(formatoResult.error);
    
    // 2. Validar tamaño
    const tamañoResult = this.validateTamano(archivo);
    if (tamañoResult.isFailure) return Result.fail(tamañoResult.error);
    
    // 3. Validar dimensiones
    const dimensionesResult = this.validateDimensiones(archivo);
    if (dimensionesResult.isFailure) return Result.fail(dimensionesResult.error);
    
    // 4. Calcular checksum
    const checksumResult = await this.calcularChecksum(archivo);
    if (checksumResult.isFailure) return Result.fail(checksumResult.error);
    
    // 5. Crear ArchivoFoto
    const archivoResult = ArchivoFoto.crear(
      archivo.name,
      formatoResult.value,
      archivo.size,
      dimensionesResult.value.ancho,
      dimensionesResult.value.alto,
      checksumResult.value
    );
    if (archivoResult.isFailure) return Result.fail(archivoResult.error);
    
    // 6. Loggear en audit trail
    await this.auditLogger.log({
      type: 'ArchivoValidado',
      archivo: archivo.name,
      checksum: checksumResult.value,
      timestamp: new Date(),
    });
    
    return Result.ok(archivoResult.value);
  }
  
  public validateFormato(archivo: File): Result<FormatoFotoEnum, Error> {
    const extension = archivo.name.split('.').pop()?.toLowerCase();
    
    if (!extension || !this.SUPPORTED_FORMATS.includes(extension.toUpperCase())) {
      return Result.fail(new FormatoNoSoportadoError(extension));
    }
    
    switch (extension) {
      case 'jpeg':
      case 'jpg':
        return Result.ok(FormatoFotoEnum.JPEG);
      case 'png':
        return Result.ok(FormatoFotoEnum.PNG);
      case 'heic':
        return Result.ok(FormatoFotoEnum.HEIC);
      case 'webp':
        return Result.ok(FormatoFotoEnum.WebP);
      case 'tiff':
      case 'tif':
        return Result.ok(FormatoFotoEnum.TIFF);
      default:
        return Result.ok(FormatoFotoEnum.JPEG);
    }
  }
  
  public validateTamano(archivo: File): Result<boolean, Error> {
    if (archivo.size > this.MAX_SIZE) {
      return Result.fail(new TamañoExcedidoError(archivo.size, this.MAX_SIZE));
    }
    
    return Result.ok(true);
  }
  
  public validateDimensiones(archivo: File): Result<{ancho: number, alto: number}, Error> {
    // Implementación específica para obtener dimensiones
    return Result.ok({ ancho: 0, alto: 0 });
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

### 7.3. PhotoEncryptor

```typescript
// application/services/photo-encryptor.service.ts
import { Result } from '../../domain/base/result';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';

export class PhotoEncryptor {
  constructor(
    private readonly kmsClient: KMSClient,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async encryptPhoto(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>> {
    try {
      // 1. Obtener clave de cifrado
      const keyResult = await this.kmsClient.getEncryptionKey();
      if (keyResult.isFailure) return Result.fail(keyResult.error);
      const key = keyResult.value;
      
      // 2. Cifrar datos con AES-256-GCM
      const encryptedData = await this.encryptWithAES256GCM(archivo.datos, key);
      if (encryptedData.isFailure) return Result.fail(encryptedData.error);
      
      // 3. Crear nuevo ArchivoFoto con datos cifrados
      const archivoCifrado = ArchivoFoto.crear(
        archivo.nombre,
        archivo.formato,
        archivo.tamano,
        archivo.ancho,
        archivo.alto,
        archivo.checksum
      );
      if (archivoCifrado.isFailure) return Result.fail(archivoCifrado.error);
      
      archivoCifrado.value.datos = encryptedData.value;
      archivoCifrado.value.cifrado = true;
      
      // 4. Loggear en audit trail
      await this.auditLogger.log({
        type: 'FotoCifrada',
        archivoId: archivo.id,
        timestamp: new Date(),
      });
      
      return Result.ok(archivoCifrado.value);
    } catch (error) {
      return Result.fail(new EncryptionError(error));
    }
  }
  
  public async decryptPhoto(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>> {
    try {
      // 1. Obtener clave de descifrado
      const keyResult = await this.kmsClient.getDecryptionKey();
      if (keyResult.isFailure) return Result.fail(keyResult.error);
      const key = keyResult.value;
      
      // 2. Descifrar datos con AES-256-GCM
      const decryptedData = await this.decryptWithAES256GCM(archivo.datos, key);
      if (decryptedData.isFailure) return Result.fail(decryptedData.error);
      
      // 3. Crear nuevo ArchivoFoto con datos descifrados
      const archivoDescifrado = ArchivoFoto.crear(
        archivo.nombre,
        archivo.formato,
        archivo.tamano,
        archivo.ancho,
        archivo.alto,
        archivo.checksum
      );
      if (archivoDescifrado.isFailure) return Result.fail(archivoDescifrado.error);
      
      archivoDescifrado.value.datos = decryptedData.value;
      archivoDescifrado.value.cifrado = false;
      
      return Result.ok(archivoDescifrado.value);
    } catch (error) {
      return Result.fail(new DecryptionError(error));
    }
  }
  
  public validateEncryption(archivo: ArchivoFoto): Result<boolean, Error> {
    if (!archivo.cifrado) {
      return Result.fail(new FotoNoCifradaError());
    }
    
    return Result.ok(true);
  }
  
  private async encryptWithAES256GCM(data: Buffer, key: string): Promise<Result<Buffer, Error>> {
    // Implementación de cifrado AES-256-GCM
    return Result.ok(data);
  }
  
  private async decryptWithAES256GCM(data: Buffer, key: string): Promise<Result<Buffer, Error>> {
    // Implementación de descifrado AES-256-GCM
    return Result.ok(data);
  }
}
```

### 7.4. ThumbnailGenerator

```typescript
// application/services/thumbnail-generator.service.ts
import { Result } from '../../domain/base/result';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { FotoMiniatura } from '../../domain/entities/foto-miniatura.entity';
import { TamañoMiniaturaEnum } from '../../domain/value-objects/tamano-miniatura.enum';

export class ThumbnailGenerator {
  private readonly SIZES = {
    [TamañoMiniaturaEnum.Small]: { ancho: 150, alto: 150 },
    [TamañoMiniaturaEnum.Medium]: { ancho: 500, alto: 500 },
    [TamañoMiniaturaEnum.Large]: { ancho: 1000, alto: 1000 },
  };
  
  constructor(
    private readonly imageProcessor: ImageProcessor,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async generateThumbnails(archivo: ArchivoFoto): Promise<Result<FotoMiniatura[], Error>> {
    const miniaturas: FotoMiniatura[] = [];
    
    // Generar miniaturas en paralelo
    const results = await Promise.all([
      this.generateSmall(archivo),
      this.generateMedium(archivo),
      this.generateLarge(archivo),
    ]);
    
    for (const result of results) {
      if (result.isFailure) return Result.fail(result.error);
      miniaturas.push(result.value);
    }
    
    // Loggear en audit trail
    await this.auditLogger.log({
      type: 'MiniaturasGeneradas',
      archivoId: archivo.id,
      total: miniaturas.length,
      timestamp: new Date(),
    });
    
    return Result.ok(miniaturas);
  }
  
  public async generateSmall(archivo: ArchivoFoto): Promise<Result<FotoMiniatura, Error>> {
    return this.generateThumbnail(archivo, TamañoMiniaturaEnum.Small);
  }
  
  public async generateMedium(archivo: ArchivoFoto): Promise<Result<FotoMiniatura, Error>> {
    return this.generateThumbnail(archivo, TamañoMiniaturaEnum.Medium);
  }
  
  public async generateLarge(archivo: ArchivoFoto): Promise<Result<FotoMiniatura, Error>> {
    return this.generateThumbnail(archivo, TamañoMiniaturaEnum.Large);
  }
  
  private async generateThumbnail(
    archivo: ArchivoFoto,
    tamano: TamañoMiniaturaEnum
  ): Promise<Result<FotoMiniatura, Error>> {
    const size = this.SIZES[tamano];
    
    // 1. Redimensionar imagen
    const resizedResult = await this.imageProcessor.resize(archivo.datos, size.ancho, size.alto);
    if (resizedResult.isFailure) return Result.fail(resizedResult.error);
    
    // 2. Crear miniatura
    const miniaturaResult = FotoMiniatura.crear(
      archivo.id,
      tamano,
      size.ancho,
      size.alto
    );
    if (miniaturaResult.isFailure) return Result.fail(miniaturaResult.error);
    
    miniaturaResult.value.datos = resizedResult.value;
    
    return Result.ok(miniaturaResult.value);
  }
}
```

### 7.5. HashCalculator

```typescript
// application/services/hash-calculator.service.ts
import { Result } from '../../domain/base/result';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { HashPerceptual } from '../../domain/value-objects/hash-perceptual.vo';

export class HashCalculator {
  constructor(
    private readonly hashService: HashPerceptualService,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async calculateHash(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>> {
    // 1. Calcular pHash
    const phashResult = await this.hashService.calculatePHash(archivo.datos);
    if (phashResult.isFailure) return Result.fail(phashResult.error);
    
    // 2. Crear HashPerceptual
    const hashResult = HashPerceptual.crear(phashResult.value, 'pHash');
    if (hashResult.isFailure) return Result.fail(hashResult.error);
    
    // 3. Loggear en audit trail
    await this.auditLogger.log({
      type: 'HashCalculado',
      archivoId: archivo.id,
      algoritmo: 'pHash',
      timestamp: new Date(),
    });
    
    return Result.ok(hashResult.value);
  }
  
  public async compareHashes(
    hash1: HashPerceptual,
    hash2: HashPerceptual
  ): Promise<Result<number, Error>> {
    return Result.ok(hash1.comparar(hash2));
  }
  
  public async isSimilar(
    hash1: HashPerceptual,
    hash2: HashPerceptual,
    umbral: number
  ): Promise<Result<boolean, Error>> {
    return Result.ok(hash1.esSimilar(hash2, umbral));
  }
}
```

### 7.6. CDNManager

```typescript
// application/services/cdn-manager.service.ts
import { Result } from '../../domain/base/result';
import { FotoMiniatura } from '../../domain/entities/foto-miniatura.entity';
import { CDNClient } from '../../infrastructure/clients/cdn.client';
import { FallbackManager } from './fallback-manager.service';

export class CDNManager {
  constructor(
    private readonly cdnClient: CDNClient,
    private readonly fallbackMgr: FallbackManager,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async storeThumbnails(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>> {
    try {
      // 1. Intentar almacenar en CDN
      const result = await this.cdnClient.upload(miniaturas);
      
      if (result.isFailure) {
        // 2. Fallback a S3 directo
        return this.fallbackMgr.handleCDNFallback(miniaturas);
      }
      
      // 3. Loggear en audit trail
      await this.auditLogger.log({
        type: 'MiniaturasAlmacenadasCDN',
        total: miniaturas.length,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      // 4. Fallback a S3 directo
      return this.fallbackMgr.handleCDNFallback(miniaturas);
    }
  }
  
  public async invalidateCache(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      // 1. Invalidar cache de CDN
      const result = await this.cdnClient.invalidate(fotoId);
      
      if (result.isFailure) {
        return Result.fail(result.error);
      }
      
      // 2. Loggear en audit trail
      await this.auditLogger.log({
        type: 'CacheCDNInvalidado',
        fotoId,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new CDNInvalidateError(error));
    }
  }
  
  public async deleteThumbnails(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      // 1. Eliminar miniaturas de CDN
      const result = await this.cdnClient.delete(fotoId);
      
      if (result.isFailure) {
        return Result.fail(result.error);
      }
      
      // 2. Loggear en audit trail
      await this.auditLogger.log({
        type: 'MiniaturasEliminadasCDN',
        fotoId,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new CDNDeleteError(error));
    }
  }
  
  public async getThumbnailURL(
    fotoId: UUID,
    tamano: TamañoMiniaturaEnum
  ): Promise<Result<string, Error>> {
    try {
      // 1. Obtener URL de CDN
      const result = await this.cdnClient.getURL(fotoId, tamano);
      
      if (result.isFailure) {
        return Result.fail(result.error);
      }
      
      return Result.ok(result.value);
    } catch (error) {
      return Result.fail(new CDNGetURLError(error));
    }
  }
}
```

### 7.7. S3Manager

```typescript
// application/services/s3-manager.service.ts
import { Result } from '../../domain/base/result';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { S3Client } from '../../infrastructure/clients/s3.client';
import { FallbackManager } from './fallback-manager.service';

export class S3Manager {
  constructor(
    private readonly s3Client: S3Client,
    private readonly fallbackMgr: FallbackManager,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async storePhoto(archivo: ArchivoFoto): Promise<Result<void, Error>> {
    try {
      // 1. Intentar almacenar en S3
      const result = await this.s3Client.upload(archivo);
      
      if (result.isFailure) {
        // 2. Fallback a queue local
        return this.fallbackMgr.handleS3Fallback(archivo);
      }
      
      // 3. Loggear en audit trail
      await this.auditLogger.log({
        type: 'FotoAlmacenadaS3',
        archivoId: archivo.id,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      // 4. Fallback a queue local
      return this.fallbackMgr.handleS3Fallback(archivo);
    }
  }
  
  public async deletePhoto(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      // 1. Eliminar foto de S3
      const result = await this.s3Client.delete(fotoId);
      
      if (result.isFailure) {
        return Result.fail(result.error);
      }
      
      // 2. Loggear en audit trail
      await this.auditLogger.log({
        type: 'FotoEliminadaS3',
        fotoId,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new S3DeleteError(error));
    }
  }
  
  public async moveToQuarantine(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      // 1. Mover foto a bucket de cuarentena
      const result = await this.s3Client.moveToQuarantine(fotoId);
      
      if (result.isFailure) {
        return Result.fail(result.error);
      }
      
      // 2. Loggear en audit trail
      await this.auditLogger.log({
        type: 'FotoMovidaCuarentena',
        fotoId,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new S3MoveToQuarantineError(error));
    }
  }
  
  public async getPhotoURL(fotoId: UUID): Promise<Result<string, Error>> {
    try {
      // 1. Obtener URL de S3
      const result = await this.s3Client.getURL(fotoId);
      
      if (result.isFailure) {
        return Result.fail(result.error);
      }
      
      return Result.ok(result.value);
    } catch (error) {
      return Result.fail(new S3GetURLError(error));
    }
  }
}
```

### 7.8. VersioningManager

```typescript
// application/services/versioning-manager.service.ts
import { Result } from '../../domain/base/result';
import { Foto } from '../../domain/entities/foto.entity';
import { FotoVersion } from '../../domain/entities/foto-version.entity';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { FotoVersionRepository } from '../../domain/ports/foto-version-repository.port';
import { PersistenceManager } from './persistence-manager.service';
import { AuditTrailManager } from './audit-trail-manager.service';

export class VersioningManager {
  constructor(
    private readonly fotoVerRepo: FotoVersionRepository,
    private readonly persistMgr: PersistenceManager,
    private readonly auditMgr: AuditTrailManager
  ) {}
  
  public async createVersion(
    foto: Foto,
    nuevaFoto: ArchivoFoto
  ): Promise<Result<FotoVersion, Error>> {
    // 1. Crear snapshot de versión anterior
    const snapshotResult = await this.createSnapshot(foto);
    if (snapshotResult.isFailure) return Result.fail(snapshotResult.error);
    const snapshot = snapshotResult.value;
    
    // 2. Preservar versión anterior en histórico
    await this.preserveHistorical(snapshot);
    
    // 3. Actualizar foto con nueva versión
    foto.archivo = nuevaFoto;
    foto.version += 1;
    foto.updatedAt = new Date();
    
    // 4. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'FotoVersionada',
      foto.id
    );
    
    return Result.ok(snapshot);
  }
  
  public async restoreVersion(
    fotoId: UUID,
    versionId: UUID
  ): Promise<Result<void, Error>> {
    // 1. Cargar versión
    const versionResult = await this.fotoVerRepo.findById(versionId);
    if (versionResult.isFailure) return Result.fail(versionResult.error);
    const version = versionResult.value;
    
    // 2. Cargar foto
    const fotoResult = await this.fotoRepo.findById(fotoId);
    if (fotoResult.isFailure) return Result.fail(fotoResult.error);
    const foto = fotoResult.value;
    
    // 3. Restaurar versión
    foto.archivo = version.archivo;
    foto.metadata = version.metadata;
    foto.version += 1;
    foto.updatedAt = new Date();
    
    // 4. Persistir cambios
    await this.persistMgr.persistData(foto);
    
    // 5. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'VersionRestaurada',
      fotoId
    );
    
    return Result.ok(undefined);
  }
  
  public async listVersions(fotoId: UUID): Promise<Result<FotoVersion[], Error>> {
    return this.fotoVerRepo.findByFotoId(fotoId);
  }
  
  public async deleteVersion(versionId: UUID): Promise<Result<void, Error>> {
    // 1. Cargar versión
    const versionResult = await this.fotoVerRepo.findById(versionId);
    if (versionResult.isFailure) return Result.fail(versionResult.error);
    const version = versionResult.value;
    
    // 2. Eliminar versión (soft delete)
    version.deletedAt = new Date();
    
    // 3. Persistir cambios
    await this.persistMgr.persistVersion(version);
    
    // 4. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'VersionEliminada',
      versionId
    );
    
    return Result.ok(undefined);
  }
  
  private async createSnapshot(foto: Foto): Promise<Result<FotoVersion, Error>> {
    const snapshotResult = FotoVersion.crear(
      foto.id,
      foto.versiones.length + 1,
      foto.archivo
    );
    
    if (snapshotResult.isFailure) return Result.fail(snapshotResult.error);
    
    const snapshot = snapshotResult.value;
    snapshot.metadata = foto.metadata;
    
    return Result.ok(snapshot);
  }
  
  private async preserveHistorical(version: FotoVersion): Promise<Result<void, Error>> {
    return this.persistMgr.persistVersion(version);
  }
}
```

### 7.9. DeletionManager

```typescript
// application/services/deletion-manager.service.ts
import { Result } from '../../domain/base/result';
import { FotoEliminada } from '../../domain/entities/foto-eliminada.entity';
import { FotoEliminadaRepository } from '../../domain/ports/foto-eliminada-repository.port';
import { CDNManager } from './cdn-manager.service';
import { S3Manager } from './s3-manager.service';
import { AuditTrailManager } from './audit-trail-manager.service';

export class DeletionManager {
  constructor(
    private readonly fotoElimRepo: FotoEliminadaRepository,
    private readonly cdnMgr: CDNManager,
    private readonly s3Mgr: S3Manager,
    private readonly auditMgr: AuditTrailManager
  ) {}
  
  public async deletePhoto(fotoId: UUID): Promise<Result<void, Error>> {
    // 1. Crear registro de foto eliminada
    const eliminadaResult = FotoEliminada.crear(fotoId);
    if (eliminadaResult.isFailure) return Result.fail(eliminadaResult.error);
    const eliminada = eliminadaResult.value;
    
    // 2. Marcar foto como eliminada (soft delete)
    eliminada.estado = EstadoEliminacionEnum.EnCuarentena;
    
    // 3. Eliminar miniaturas de CDN
    await this.cdnMgr.deleteThumbnails(fotoId);
    
    // 4. Mover foto a bucket de cuarentena
    await this.s3Mgr.moveToQuarantine(fotoId);
    
    // 5. Persistir registro
    await this.persistMgr.persistEliminada(eliminada);
    
    // 6. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'FotoEliminada',
      fotoId
    );
    
    // 7. Programar eliminación definitiva en 30 días
    await this.schedulePermanentDeletion(fotoId, 30);
    
    return Result.ok(undefined);
  }
  
  public async restorePhoto(fotoId: UUID): Promise<Result<void, Error>> {
    // 1. Cargar registro de foto eliminada
    const eliminadaResult = await this.fotoElimRepo.findByFotoId(fotoId);
    if (eliminadaResult.isFailure) return Result.fail(eliminadaResult.error);
    const eliminada = eliminadaResult.value;
    
    // 2. Validar que está en cuarentena
    if (eliminada.estado !== EstadoEliminacionEnum.EnCuarentena) {
      return Result.fail(new FotoNoEnCuarentenaError());
    }
    
    // 3. Restaurar foto
    eliminada.estado = EstadoEliminacionEnum.Restaurado;
    
    // 4. Regenerar miniaturas
    // (Este paso se realiza en un job separado)
    
    // 5. Mover foto de vuelta a bucket principal
    await this.s3Mgr.restoreFromQuarantine(fotoId);
    
    // 6. Persistir cambios
    await this.persistMgr.persistEliminada(eliminada);
    
    // 7. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'FotoRestaurada',
      fotoId
    );
    
    return Result.ok(undefined);
  }
  
  public async deletePermanently(fotoId: UUID): Promise<Result<void, Error>> {
    // 1. Cargar registro de foto eliminada
    const eliminadaResult = await this.fotoElimRepo.findByFotoId(fotoId);
    if (eliminadaResult.isFailure) return Result.fail(eliminadaResult.error);
    const eliminada = eliminadaResult.value;
    
    // 2. Validar que pasó el período de cuarentena
    if (new Date() < eliminada.fechaEliminacionDefinitiva) {
      return Result.fail(new FotoAunEnCuarentenaError());
    }
    
    // 3. Eliminar foto definitivamente
    eliminada.estado = EstadoEliminacionEnum.Eliminado;
    
    // 4. Eliminar foto de S3
    await this.s3Mgr.deletePhoto(fotoId);
    
    // 5. Persistir cambios
    await this.persistMgr.persistEliminada(eliminada);
    
    // 6. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'FotoEliminadaDefinitivamente',
      fotoId
    );
    
    return Result.ok(undefined);
  }
  
  public async listDeletedPhotos(): Promise<Result<FotoEliminada[], Error>> {
    return this.fotoElimRepo.findAll();
  }
  
  private async schedulePermanentDeletion(
    fotoId: UUID,
    dias: number
  ): Promise<Result<void, Error>> {
    // Programar job de eliminación definitiva
    const jobResult = await this.jobScheduler.scheduleJob(
      'eliminar-foto-definitivamente',
      { fotoId },
      dias * 24 * 60 * 60 * 1000 // Convertir días a milisegundos
    );
    
    if (jobResult.isFailure) return Result.fail(jobResult.error);
    
    return Result.ok(undefined);
  }
}
```

### 7.10. FallbackManager

```typescript
// application/services/fallback-manager.service.ts
import { Result } from '../../domain/base/result';
import { FotoMiniatura } from '../../domain/entities/foto-miniatura.entity';
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { HashPerceptual } from '../../domain/value-objects/hash-perceptual.vo';
import { S3Manager } from './s3-manager.service';
import { JobSchedulerService } from './job-scheduler.service';
import { AuditTrailManager } from './audit-trail-manager.service';

export class FallbackManager {
  constructor(
    private readonly s3Mgr: S3Manager,
    private readonly jobSvc: JobSchedulerService,
    private readonly auditMgr: AuditTrailManager
  ) {}
  
  public async handleCDNFallback(
    miniaturas: FotoMiniatura[]
  ): Promise<Result<void, Error>> {
    // 1. Almacenar miniaturas en S3 directo
    for (const miniatura of miniaturas) {
      const result = await this.s3Mgr.storeThumbnail(miniatura);
      if (result.isFailure) return Result.fail(result.error);
    }
    
    // 2. Programar job de sincronización con CDN
    await this.jobSvc.scheduleRetryJob(
      'sincronizar-miniaturas-cdn',
      { miniaturas: miniaturas.map(m => m.id) },
      60000 // 1 minuto
    );
    
    // 3. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'FallbackCDNActivado',
      miniaturas[0].fotoId
    );
    
    return Result.ok(undefined);
  }
  
  public async handleS3Fallback(
    archivo: ArchivoFoto
  ): Promise<Result<void, Error>> {
    // 1. Almacenar foto en queue local
    await this.queueLocal.store(archivo);
    
    // 2. Programar job de reintento
    await this.jobSvc.scheduleRetryJob(
      'reintentar-almacenamiento-s3',
      { archivoId: archivo.id },
      60000 // 1 minuto
    );
    
    // 3. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'FallbackS3Activado',
      archivo.id
    );
    
    return Result.ok(undefined);
  }
  
  public async handleHashFallback(
    archivo: ArchivoFoto
  ): Promise<Result<HashPerceptual, Error>> {
    // 1. Calcular hash local (sin servicio externo)
    const hashLocal = await this.calculateHashLocal(archivo);
    if (hashLocal.isFailure) return Result.fail(hashLocal.error);
    
    // 2. Loggear en audit trail
    await this.auditMgr.logAuditEntry(
      'did:hayate:system',
      'FallbackHashActivado',
      archivo.id
    );
    
    return Result.ok(hashLocal.value);
  }
  
  public async scheduleRetryJob(
    jobType: string,
    data: JSONB,
    delay: number
  ): Promise<Result<void, Error>> {
    return this.jobSvc.scheduleRetryJob(jobType, data, delay);
  }
  
  private async calculateHashLocal(
    archivo: ArchivoFoto
  ): Promise<Result<HashPerceptual, Error>> {
    // Implementación local de cálculo de hash
    return Result.ok(new HashPerceptual());
  }
}
```

### 7.11. Specifications

```typescript
// application/specifications/foto-valida.specification.ts
export class FotoValidaSpecification {
  public isSatisfiedBy(foto: Foto): boolean {
    return foto.archivo.validar() &&
           foto.metadata.sanitizada &&
           foto.checksum.validar() &&
           foto.hashPerceptual !== null &&
           foto.visibilidad.esAplicable() &&
           foto.miniaturas.length === 3 &&
           foto.tenantId !== null &&
           foto.equinoId !== null;
  }
}

// application/specifications/metadata-sanitizada.specification.ts
export class MetadataSanitizadaSpecification {
  public isSatisfiedBy(metadata: MetadataEXIF): boolean {
    return metadata.sanitizada &&
           metadata.camaraMarca !== null &&
           metadata.camaraModelo !== null &&
           metadata.fechaToma !== null;
  }
}

// application/specifications/visibilidad-aplicable.specification.ts
export class VisibilidadAplicableSpecification {
  public isSatisfiedBy(visibilidad: VisibilidadFoto, actor?: ActorContext): boolean {
    return visibilidad.esAplicable(actor);
  }
}
```

### 7.12. DTOs

```typescript
// application/dtos/subir-foto.command.ts
export class SubirFotoCommand {
  constructor(
    public readonly archivo: File,
    public readonly equinoId: UUID,
    public readonly visibilidad: VisibilidadFotoDTO = new VisibilidadFotoDTO(),
    public readonly tags: EtiquetaDTO[] = [],
    public readonly consentimientoGPS: boolean = false
  ) {}
  
  public static fromDTO(dto: SubirFotoDTO, actor: ActorContext): SubirFotoCommand {
    return new SubirFotoCommand(
      dto.archivo,
      dto.equino_id,
      VisibilidadFotoDTO.fromDTO(dto.visibilidad),
      dto.tags.map(t => EtiquetaDTO.fromDTO(t)),
      dto.consentimiento_gps
    );
  }
}

// application/dtos/cambiar-visibilidad.command.ts
export class CambiarVisibilidadCommand {
  constructor(
    public readonly fotoId: UUID,
    public readonly visibilidad: VisibilidadFotoDTO
  ) {}
  
  public static fromDTO(dto: CambiarVisibilidadDTO): CambiarVisibilidadCommand {
    return new CambiarVisibilidadCommand(
      dto.foto_id,
      VisibilidadFotoDTO.fromDTO(dto.visibilidad)
    );
  }
}

// application/dtos/versionar-foto.command.ts
export class VersionarFotoCommand {
  constructor(
    public readonly fotoId: UUID,
    public readonly nuevaFoto: File
  ) {}
  
  public static fromDTO(dto: VersionarFotoDTO): VersionarFotoCommand {
    return new VersionarFotoCommand(
      dto.foto_id,
      dto.nueva_foto
    );
  }
}

// application/dtos/foto-response.dto.ts
export class FotoResponse {
  constructor(
    public readonly id: UUID,
    public readonly equinoId: UUID,
    public readonly archivo: ArchivoFotoDTO,
    public readonly metadata: MetadataEXIFDTO,
    public readonly ubicacion: UbicacionGPSDTO | undefined,
    public readonly hashPerceptual: string,
    public readonly checksum: string,
    public readonly visibilidad: VisibilidadFotoDTO,
    public readonly estado: EstadoFotoEnum,
    public readonly versiones: FotoVersionDTO[],
    public readonly miniaturas: FotoMiniaturaDTO[],
    public readonly tags: EtiquetaDTO[],
    public readonly urls: {
      original: string;
      small: string;
      medium: string;
      large: string;
    },
    public readonly audit_trail_ref: string
  ) {}
  
  public static fromEntity(foto: Foto): FotoResponse {
    return new FotoResponse(
      foto.id,
      foto.equinoId,
      ArchivoFotoDTO.fromVO(foto.archivo),
      MetadataEXIFDTO.fromVO(foto.metadata),
      foto.ubicacion ? UbicacionGPSDTO.fromVO(foto.ubicacion) : undefined,
      foto.hashPerceptual.valor,
      foto.checksum.valor,
      VisibilidadFotoDTO.fromVO(foto.visibilidad),
      foto.estado,
      foto.versiones.map(v => FotoVersionDTO.fromEntity(v)),
      foto.miniaturas.map(m => FotoMiniaturaDTO.fromEntity(m)),
      foto.tags.map(t => EtiquetaDTO.fromEntity(t)),
      {
        original: foto.urls.original,
        small: foto.urls.small,
        medium: foto.urls.medium,
        large: foto.urls.large,
      },
      foto.auditEntry.firmaPQC.ltvArchiveRef
    );
  }
}

// application/dtos/foto-list-response.dto.ts
export class FotoListResponse {
  constructor(
    public readonly fotos: FotoResponse[],
    public readonly total: number,
    public readonly pagination: PaginationDTO
  ) {}
}

// application/dtos/audit-trail-response.dto.ts
export class AuditTrailResponse {
  constructor(
    public readonly entries: AuditEntryDTO[],
    public readonly total: number,
    public readonly pagination: PaginationDTO
  ) {}
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-foto.repository.ts
import { FotoRepository } from '../../domain/ports/foto-repository.port';
import { Foto } from '../../domain/entities/foto.entity';
import { Pool } from 'pg';

export class PostgreSQLFotoRepository implements FotoRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(foto: Foto, tx?: Transaction): Promise<Result<void, Error>> {
    const client = tx || await this.pool.connect();
    
    try {
      const query = `
        INSERT INTO uma.fotos (
          id, equino_id, archivo, metadata, ubicacion, hash_perceptual,
          checksum, visibilidad, estado, tenant_id, version,
          deleted_at, created_at, updated_at
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14
        )
        ON CONFLICT (id) DO UPDATE SET
          archivo = EXCLUDED.archivo,
          metadata = EXCLUDED.metadata,
          ubicacion = EXCLUDED.ubicacion,
          hash_perceptual = EXCLUDED.hash_perceptual,
          checksum = EXCLUDED.checksum,
          visibilidad = EXCLUDED.visibilidad,
          estado = EXCLUDED.estado,
          version = EXCLUDED.version,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        foto.id,
        foto.equinoId,
        JSON.stringify(foto.archivo),
        JSON.stringify(foto.metadata),
        foto.ubicacion ? JSON.stringify(foto.ubicacion) : null,
        JSON.stringify(foto.hashPerceptual),
        JSON.stringify(foto.checksum),
        JSON.stringify(foto.visibilidad),
        foto.estado,
        foto.tenantId,
        foto.version,
        foto.deletedAt,
        foto.createdAt,
        foto.updatedAt,
      ]);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    } finally {
      if (!tx) client.release();
    }
  }
  
  public async findById(id: UUID): Promise<Result<Foto, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.fotos WHERE id = $1 AND deleted_at IS NULL',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new FotoNoEncontradaError(id));
      }
      
      return Result.ok(Foto.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByEquinoId(equinoId: UUID): Promise<Result<Foto[], Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.fotos WHERE equino_id = $1 AND deleted_at IS NULL',
        [equinoId]
      );
      
      return Result.ok(result.rows.map(row => Foto.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByChecksum(checksum: string): Promise<Result<Foto, Error>> {
    try {
      const result = await this.pool.query(
        "SELECT * FROM uma.fotos WHERE checksum->>'valor' = $1 AND deleted_at IS NULL",
        [checksum]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new FotoNoEncontradaError(checksum));
      }
      
      return Result.ok(Foto.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByHashPerceptual(
    hash: HashPerceptual,
    umbral: number
  ): Promise<Result<Foto[], Error>> {
    try {
      const result = await this.pool.query(
        `SELECT * FROM uma.fotos 
         WHERE hash_perceptual->>'valor' = $1 
         AND deleted_at IS NULL`,
        [hash.valor]
      );
      
      return Result.ok(result.rows.map(row => Foto.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async getVersion(id: UUID): Promise<Result<number, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT version FROM uma.fotos WHERE id = $1',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new FotoNoEncontradaError(id));
      }
      
      return Result.ok(result.rows[0].version);
    } catch (error) {
      return Result.fail(error);
    }
  }
}
```

### 8.2. Client Adapters

#### **S3Client**

```typescript
// infrastructure/clients/s3.client.ts
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { FotoMiniatura } from '../../domain/entities/foto-miniatura.entity';

export class S3Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly bucketName: string,
    private readonly region: string
  ) {}
  
  public async upload(archivo: ArchivoFoto): Promise<Result<string, Error>> {
    try {
      const key = `${archivo.tenantId}/fotos/${archivo.id}/${archivo.nombre}`;
      
      const response = await this.httpClient.put(
        `https://${this.bucketName}.s3.${this.region}.amazonaws.com/${key}`,
        archivo.datos,
        {
          headers: {
            'Content-Type': archivo.formato.mime,
            'x-amz-server-side-encryption': 'AES256',
            'x-amz-object-lock-mode': 'COMPLIANCE',
            'x-amz-object-lock-retain-until-date': '2046-12-31T23:59:59Z',
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new S3UploadError(response.status));
      }
      
      return Result.ok(key);
    } catch (error) {
      return Result.fail(new S3ClientError(error));
    }
  }
  
  public async delete(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.delete(
        `https://${this.bucketName}.s3.${this.region}.amazonaws.com/${fotoId}`
      );
      
      if (!response.ok) {
        return Result.fail(new S3DeleteError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new S3ClientError(error));
    }
  }
  
  public async moveToQuarantine(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `https://${this.bucketName}.s3.${this.region}.amazonaws.com/${fotoId}/quarantine`
      );
      
      if (!response.ok) {
        return Result.fail(new S3MoveToQuarantineError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new S3ClientError(error));
    }
  }
  
  public async getURL(fotoId: UUID): Promise<Result<string, Error>> {
    try {
      const response = await this.httpClient.get(
        `https://${this.bucketName}.s3.${this.region}.amazonaws.com/${fotoId}?X-Amz-Expires=3600`
      );
      
      if (!response.ok) {
        return Result.fail(new S3GetURLError(response.status));
      }
      
      return Result.ok(response.data.url);
    } catch (error) {
      return Result.fail(new S3ClientError(error));
    }
  }
}
```

#### **CDNClient**

```typescript
// infrastructure/clients/cdn.client.ts
import { FotoMiniatura } from '../../domain/entities/foto-miniatura.entity';
import { TamañoMiniaturaEnum } from '../../domain/value-objects/tamano-miniatura.enum';

export class CDNClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly cdnUrl: string
  ) {}
  
  public async upload(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.cdnUrl}/upload`,
        { miniaturas },
        { timeout: 500 }
      );
      
      if (!response.ok) {
        return Result.fail(new CDNUploadError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new CDNClientError(error));
    }
  }
  
  public async invalidate(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.cdnUrl}/invalidate`,
        { fotoId },
        { timeout: 100 }
      );
      
      if (!response.ok) {
        return Result.fail(new CDNInvalidateError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new CDNClientError(error));
    }
  }
  
  public async delete(fotoId: UUID): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.delete(
        `${this.cdnUrl}/fotos/${fotoId}`
      );
      
      if (!response.ok) {
        return Result.fail(new CDNDeleteError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new CDNClientError(error));
    }
  }
  
  public async getURL(
    fotoId: UUID,
    tamano: TamañoMiniaturaEnum
  ): Promise<Result<string, Error>> {
    try {
      const response = await this.httpClient.get(
        `${this.cdnUrl}/fotos/${fotoId}/${tamano}`
      );
      
      if (!response.ok) {
        return Result.fail(new CDNGetURLError(response.status));
      }
      
      return Result.ok(response.data.url);
    } catch (error) {
      return Result.fail(new CDNClientError(error));
    }
  }
}
```

#### **KIZUSHIClient**

```typescript
// infrastructure/clients/kizushi.client.ts
import { DomainEvent } from '../../domain/base/domain-event';
import { AuditEntry } from '../../domain/value-objects/audit-entry.vo';

export class KIZUSHIClient {
  constructor(
    private readonly grpcChannel: Channel,
    private readonly wormBucket: string
  ) {}
  
  public async sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>> {
    try {
      const cloudEvent = event.toCloudEvent();
      
      const response = await this.grpcChannel.request(
        'sealEvent',
        {
          event: cloudEvent,
          algorithm: 'ML-DSA-65',
          timestampAuthority: 'RFC3161',
        }
      );
      
      if (!response.ok) {
        return Result.fail(new KIZUSHISealError(response.status));
      }
      
      const ltvArchive = new LTVArchive(
        response.data.ltv_archive_ref,
        response.data.signature,
        response.data.timestamp
      );
      
      return Result.ok(ltvArchive);
    } catch (error) {
      return Result.fail(new KIZUSHIClientError(error));
    }
  }
  
  public async logAudit(entry: AuditEntry): Promise<Result<void, Error>> {
    try {
      const response = await this.grpcChannel.request(
        'logAudit',
        {
          entry: {
            actor_did: entry.actorDID,
            accion: entry.accion,
            recurso: entry.recurso,
            fecha: entry.fecha,
            firma_pqc: entry.firmaPQC,
          },
        }
      );
      
      if (!response.ok) {
        return Result.fail(new KIZUSHILogError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new KIZUSHIClientError(error));
    }
  }
}
```

#### **UMA15Client**

```typescript
// infrastructure/clients/uma15.client.ts
import { Foto } from '../../domain/entities/foto.entity';

export class UMA15Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string
  ) {}
  
  public async updateProfile(foto: Foto): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/uma15/profiles/${foto.equinoId}/fotos`,
        {
          fotoId: foto.id,
          archivo: foto.archivo,
          metadata: foto.metadata,
          visibilidad: foto.visibilidad,
        },
        { timeout: 500 }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA15UpdateError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new UMA15ClientError(error));
    }
  }
}
```

#### **UMA16Client**

```typescript
// infrastructure/clients/uma16.client.ts
import { Foto } from '../../domain/entities/foto.entity';

export class UMA16Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string
  ) {}
  
  public async applyVisibilityPolicies(foto: Foto): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/uma16/visibilidad`,
        {
          fotoId: foto.id,
          visibilidad: foto.visibilidad,
        },
        { timeout: 500 }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA16ApplyError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new UMA16ClientError(error));
    }
  }
}
```

#### **EXIFParser**

```typescript
// infrastructure/parsers/exif.parser.ts
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';
import { MetadataEXIF } from '../../domain/value-objects/metadata-exif.vo';
import { UbicacionGPS } from '../../domain/value-objects/ubicacion-gps.vo';

export class EXIFParser {
  public async parse(archivo: ArchivoFoto): Promise<Result<MetadataEXIF, Error>> {
    try {
      // 1. Parsear metadata EXIF
      const exifData = await this.extractEXIF(archivo.datos);
      
      // 2. Crear MetadataEXIF
      const metadataResult = MetadataEXIF.crear(
        exifData.camaraMarca || 'Desconocida',
        exifData.camaraModelo || 'Desconocido',
        exifData.fechaToma || new Date(),
        exifData.autor || 'Desconocido'
      );
      
      if (metadataResult.isFailure) return Result.fail(metadataResult.error);
      
      return Result.ok(metadataResult.value);
    } catch (error) {
      return Result.fail(new EXIFParseError(error));
    }
  }
  
  public async detectFormat(archivo: ArchivoFoto): Promise<Result<FormatoFotoEnum, Error>> {
    try {
      // 1. Detectar formato por magic bytes
      const magicBytes = archivo.datos.slice(0, 4);
      
      if (magicBytes.equals(Buffer.from([0xFF, 0xD8, 0xFF, 0xE0]))) {
        return Result.ok(FormatoFotoEnum.JPEG);
      } else if (magicBytes.equals(Buffer.from([0x89, 0x50, 0x4E, 0x47]))) {
        return Result.ok(FormatoFotoEnum.PNG);
      } else if (magicBytes.equals(Buffer.from([0x00, 0x00, 0x00, 0x20]))) {
        return Result.ok(FormatoFotoEnum.HEIC);
      } else if (magicBytes.equals(Buffer.from([0x52, 0x49, 0x46, 0x46]))) {
        return Result.ok(FormatoFotoEnum.WebP);
      } else if (magicBytes.equals(Buffer.from([0x49, 0x49, 0x2A, 0x00]))) {
        return Result.ok(FormatoFotoEnum.TIFF);
      }
      
      return Result.fail(new FormatoNoDetectadoError());
    } catch (error) {
      return Result.fail(new EXIFParseError(error));
    }
  }
  
  public extractGPS(metadata: MetadataEXIF): Result<UbicacionGPS | null, Error> {
    try {
      // 1. Extraer GPS de metadata
      if (!metadata.tieneGPS()) {
        return Result.ok(null);
      }
      
      const gpsData = metadata.gps;
      
      // 2. Crear UbicacionGPS
      const ubicacionResult = UbicacionGPS.crear(
        gpsData.latitud,
        gpsData.longitud,
        gpsData.precision
      );
      
      if (ubicacionResult.isFailure) return Result.fail(ubicacionResult.error);
      
      return Result.ok(ubicacionResult.value);
    } catch (error) {
      return Result.fail(new EXIFParseError(error));
    }
  }
  
  private async extractEXIF(data: Buffer): Promise<any> {
    // Implementación de extracción de EXIF
    return {};
  }
}
```

#### **HashPerceptualService**

```typescript
// infrastructure/services/hash-perceptual.service.ts
import { ArchivoFoto } from '../../domain/value-objects/archivo-foto.vo';

export class HashPerceptualService {
  public async calculatePHash(data: Buffer): Promise<Result<string, Error>> {
    try {
      // 1. Redimensionar imagen a 32x32
      const resized = await this.resize(data, 32, 32);
      
      // 2. Convertir a escala de grises
      const grayscale = await this.toGrayscale(resized);
      
      // 3. Aplicar DCT (Discrete Cosine Transform)
      const dct = await this.applyDCT(grayscale);
      
      // 4. Calcular hash perceptual
      const hash = this.calculateHash(dct);
      
      return Result.ok(hash);
    } catch (error) {
      return Result.fail(new HashCalculationError(error));
    }
  }
  
  public async calculateDHash(data: Buffer): Promise<Result<string, Error>> {
    try {
      // 1. Redimensionar imagen a 9x8
      const resized = await this.resize(data, 9, 8);
      
      // 2. Convertir a escala de grises
      const grayscale = await this.toGrayscale(resized);
      
      // 3. Calcular diferencias horizontales
      const differences = this.calculateDifferences(grayscale);
      
      // 4. Calcular hash perceptual
      const hash = this.calculateHash(differences);
      
      return Result.ok(hash);
    } catch (error) {
      return Result.fail(new HashCalculationError(error));
    }
  }
  
  public async compare(hash1: string, hash2: string): Promise<Result<number, Error>> {
    try {
      // 1. Calcular distancia de Hamming
      const distance = this.hammingDistance(hash1, hash2);
      
      // 2. Calcular similitud (0 a 1)
      const similarity = 1 - (distance / (hash1.length * 4));
      
      return Result.ok(similarity);
    } catch (error) {
      return Result.fail(new HashComparisonError(error));
    }
  }
  
  private async resize(data: Buffer, width: number, height: number): Promise<Buffer> {
    // Implementación de redimensionamiento
    return data;
  }
  
  private async toGrayscale(data: Buffer): Promise<Buffer> {
    // Implementación de conversión a escala de grises
    return data;
  }
  
  private async applyDCT(data: Buffer): Promise<Buffer> {
    // Implementación de DCT
    return data;
  }
  
  private calculateHash(data: Buffer): string {
    // Implementación de cálculo de hash
    return '';
  }
  
  private calculateDifferences(data: Buffer): Buffer {
    // Implementación de cálculo de diferencias
    return data;
  }
  
  private hammingDistance(hash1: string, hash2: string): number {
    let distance = 0;
    
    for (let i = 0; i < hash1.length; i++) {
      const xor = parseInt(hash1[i], 16) ^ parseInt(hash2[i], 16);
      distance += this.countBits(xor);
    }
    
    return distance;
  }
  
  private countBits(n: number): number {
    let count = 0;
    
    while (n) {
      count += n & 1;
      n >>= 1;
    }
    
    return count;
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
            key: event.fotoId,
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
    if (event instanceof FotoSubida) {
      return 'uma.fotos.subida';
    } else if (event instanceof FotoEliminadaEvent) {
      return 'uma.fotos.eliminada';
    } else if (event instanceof VisibilidadCambiada) {
      return 'uma.fotos.visibilidad';
    } else if (event instanceof FotoVersionada) {
      return 'uma.fotos.versionada';
    } else if (event instanceof DuplicadaDetectada) {
      return 'uma.fotos.duplicada';
    } else if (event instanceof GeolocalizacionConsentida) {
      return 'uma.fotos.geolocalizacion';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/foto.controller.ts
import { Controller, Post, Get, Patch, Delete, Param, Body, Headers, Query } from '@nestjs/common';
import { FotoCoordinator } from '../../application/services/foto-coordinator.service';
import { SubirFotoDTO } from '../dtos/subir-foto.dto';
import { CambiarVisibilidadDTO } from '../dtos/cambiar-visibilidad.dto';
import { VersionarFotoDTO } from '../dtos/versionar-foto.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/fotos')
export class FotoController {
  constructor(
    private readonly coordinator: FotoCoordinator
  ) {}
  
  @Post()
  async post(
    @Body() dto: SubirFotoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = SubirFotoCommand.fromDTO(
      dto,
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.subirFoto(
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
  async get(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarFoto(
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
  async list(
    @Query() queryParams: QueryParams,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const filtros = FotoFiltros.fromQueryParams(queryParams);
    
    const result = await this.coordinator.listarFotos(
      queryParams.equinoId,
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
  
  @Patch(':id/visibilidad')
  async patchVisibilidad(
    @Param('id') id: string,
    @Body() dto: CambiarVisibilidadDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = CambiarVisibilidadCommand.fromDTO({
      foto_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.cambiarVisibilidad(
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'updated' },
    };
  }
  
  @Delete(':id')
  async delete(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.eliminarFoto(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'deleted' },
    };
  }
  
  @Post(':id/versionar')
  async postVersionar(
    @Param('id') id: string,
    @Body() dto: VersionarFotoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = VersionarFotoCommand.fromDTO({
      foto_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.versionarFoto(
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 201,
      body: { status: 'versioned' },
    };
  }
  
  @Post(':id/tags')
  async postTag(
    @Param('id') id: string,
    @Body() dto: EtiquetaDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const etiqueta = Etiqueta.fromDTO(dto);
    
    const result = await this.coordinator.agregarTag(
      id,
      etiqueta,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 201,
      body: { status: 'tag_added' },
    };
  }
  
  @Post(':equinoId/orden')
  async postOrden(
    @Param('equinoId') equinoId: string,
    @Body() dto: OrdenDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.ordenarFotos(
      equinoId,
      dto.orden,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'ordered' },
    };
  }
  
  @Get(':id/audit-trail')
  async getAuditTrail(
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
  
  @Post('bulk')
  async postBulk(
    @Body() dto: SubirFotoBulkDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const archivos = dto.archivos.map(a => ArchivoFoto.fromDTO(a));
    
    const result = await this.coordinator.subirFotosMasivo(
      archivos,
      dto.equino_id,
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
  
  private mapError(error: Error): Response {
    if (error instanceof FotoNoEncontradaError) {
      return { status: 404, body: { code: 'FOTO_NO_ENCONTRADA', message: error.message } };
    } else if (error instanceof ArchivoInvalidoError) {
      return { status: 400, body: { code: 'ARCHIVO_INVALIDO', message: error.message } };
    } else if (error instanceof VisibilidadInvalidaError) {
      return { status: 400, body: { code: 'VISIBILIDAD_INVALIDA', message: error.message } };
    } else if (error instanceof FotoDuplicadaError) {
      return { status: 409, body: { code: 'FOTO_DUPLICADA', message: error.message } };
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

| Patrón | Aplicación en UC08 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | Foto controla proceso de gestión multimedia | Consistencia transaccional |
| **Entity** | FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada | Identidad única y ciclo de vida |
| **Value Object** | ArchivoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, etc. | Inmutabilidad y validación encapsulada |
| **Domain Event** | FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida | Desacoplamiento y audit trail |
| **Repository** | FotoRepository, ConsentimientoRepository | Abstracción de persistencia |
| **Factory** | FotoFactory, ConsentimientoFactory | Creación compleja encapsulada |
| **Service (Domain)** | FotoService, MetadataService, HashService | Lógica de dominio reutilizable |
| **Service (Application)** | FotoCoordinator, FileValidator, ThumbnailGenerator, etc. | Orquestación de casos de uso |
| **Specification** | FotoValida, MetadataSanitizada, VisibilidadAplicable | Validaciones reutilizables |
| **Strategy** | Parsers específicos por formato (JPEG, PNG, HEIC, WebP, TIFF) | Extensibilidad sin modificación |
| **Circuit Breaker** | S3Integration, CDNIntegration, KIZUSHIIntegration | Resiliencia ante fallos externos |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Unit of Work** | PersistenceManager para transacciones ACID | Atomicidad |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | ConsentimientoGeolocalizacion con triggers de prevención | Inmutabilidad y audit trail |
| **Builder** | FotoBuilder, ReporteBuilder | Construcción compleja |
| **Adapter** | Infrastructure adapters (S3Client, CDNClient) | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Format → Size → Metadata → Consent) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Fallback** | FallbackManager para 3 tipos de fallback | Resiliencia |
| **Soft Delete + Cuarentena** | DeletionManager con bucket de cuarentena | Recuperabilidad |
| **CDN Integration** | CDNManager con invalidación rápida | Performance global |
| **Hash Perceptual** | HashCalculator con pHash/dHash | Detección de duplicadas |
| **Encryption** | PhotoEncryptor, GPSEncryptor con AES-256-GCM | Protección de datos sensibles |

### 10.2. Patrones Específicos de UC08

#### **CRUD Managers Pattern**

```typescript
// Patrón específico para separar responsabilidades CRUD
abstract class CRUDManager {
  constructor(
    protected readonly fotoRepo: FotoRepository,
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

class FileValidator extends CRUDManager {
  public async execute(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>> {
    // Lógica específica de validación de archivo
  }
}

class MetadataValidator extends CRUDManager {
  public async execute(metadata: MetadataEXIF): Promise<Result<boolean, Error>> {
    // Lógica específica de validación de metadata
  }
}

class ThumbnailGenerator extends CRUDManager {
  public async execute(archivo: ArchivoFoto): Promise<Result<FotoMiniatura[], Error>> {
    // Lógica específica de generación de miniaturas
  }
}
```

#### **Multimedia Processing Pattern**

```typescript
// Patrón específico para procesamiento multimedia
abstract class MultimediaProcessor {
  constructor(
    protected readonly fileParser: FileParser,
    protected readonly metadataExtractor: MetadataExtractor,
    protected readonly hashCalculator: HashCalculator
  ) {}
  
  abstract process(archivo: ArchivoFoto): Promise<Result<any, Error>>;
  
  protected async parseFile(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>> {
    return this.fileParser.parse(archivo);
  }
  
  protected async extractMetadata(archivo: ArchivoFoto): Promise<Result<MetadataEXIF, Error>> {
    return this.metadataExtractor.extract(archivo);
  }
  
  protected async calculateHash(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>> {
    return this.hashCalculator.calculate(archivo);
  }
}

class PhotoProcessor extends MultimediaProcessor {
  public async process(archivo: ArchivoFoto): Promise<Result<Foto, Error>> {
    // 1. Parsear archivo
    const parseResult = await this.parseFile(archivo);
    if (parseResult.isFailure) return Result.fail(parseResult.error);
    
    // 2. Extraer metadata
    const metadataResult = await this.extractMetadata(parseResult.value);
    if (metadataResult.isFailure) return Result.fail(metadataResult.error);
    
    // 3. Calcular hash perceptual
    const hashResult = await this.calculateHash(parseResult.value);
    if (hashResult.isFailure) return Result.fail(hashResult.error);
    
    // 4. Crear foto
    const fotoResult = Foto.crear(parseResult.value, metadataResult.value, hashResult.value);
    if (fotoResult.isFailure) return Result.fail(fotoResult.error);
    
    return Result.ok(fotoResult.value);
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
    private readonly s3Mgr: S3Manager,
    private readonly cdnMgr: CDNManager,
    private readonly hashCalc: HashCalculator
  ) {}
  
  public async handleCDNFallback(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>> {
    // Fallback a S3 directo
    return this.s3Mgr.storeThumbnails(miniaturas);
  }
  
  public async handleS3Fallback(archivo: ArchivoFoto): Promise<Result<void, Error>> {
    // Fallback a queue local
    return this.queueLocal.store(archivo);
  }
  
  public async handleHashFallback(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>> {
    // Fallback a cálculo local
    return this.hashCalc.calculateLocal(archivo);
  }
}
```

#### **Bidirectional Integration Pattern**

```typescript
// Integración bidireccional con UMA-15 y UMA-16
class UMA15Integration {
  constructor(
    private readonly uma15Client: UMA15Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async updateProfile(foto: Foto): Promise<Result<void, Error>> {
    try {
      const result = await this.uma15Client.updateProfile(foto);
      
      if (result.isFailure) {
        // Fallback a buffer + retry
        return this.fallbackMgr.bufferUMA15Update(foto);
      }
      
      return result;
    } catch (error) {
      // Fallback a buffer + retry
      return this.fallbackMgr.bufferUMA15Update(foto);
    }
  }
}

class UMA16Integration {
  constructor(
    private readonly uma16Client: UMA16Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async applyVisibilityPolicies(foto: Foto): Promise<Result<void, Error>> {
    try {
      const result = await this.uma16Client.applyVisibilityPolicies(foto);
      
      if (result.isFailure) {
        // Fallback a buffer + retry
        return this.fallbackMgr.bufferUMA16Update(foto);
      }
      
      return result;
    } catch (error) {
      // Fallback a buffer + retry
      return this.fallbackMgr.bufferUMA16Update(foto);
    }
  }
}
```

---

## 11. Relaciones entre Clases

### 11.1. Diagrama de Relaciones

```plantuml
@startuml UC08_Class_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre Clases - UC08 (疾風)

Foto "1" *-- "0..*" FotoVersion : "tiene versiones"
Foto "1" *-- "0..*" FotoMiniatura : "tiene miniaturas"
Foto "1" *-- "0..*" FotoTag : "tiene etiquetas"
Foto "1" -- "0..1" ConsentimientoGeolocalizacion : "tiene consentimiento"
Foto "1" -- "0..1" FotoEliminada : "historial de eliminaciones"

Foto "1" -- "1" ArchivoFoto : "archivo"
Foto "1" -- "1" MetadataEXIF : "metadata"
Foto "0..1" -- "0..1" UbicacionGPS : "ubicacion"
Foto "1" -- "1" HashPerceptual : "hash perceptual"
Foto "1" -- "1" ChecksumFoto : "checksum"
Foto "1" -- "1" VisibilidadFoto : "visibilidad"

FotoVersion "1" -- "1" ArchivoFoto : "archivo"
FotoVersion "1" -- "1" ChecksumFoto : "checksum"
FotoVersion "0..1" -- "0..1" MetadataEXIF : "metadata"

FotoMiniatura "1" -- "1" TamañoMiniaturaEnum : "tamano"
FotoMiniatura "1" -- "1" DimensionesFoto : "dimensiones"

FotoTag "1" -- "1" Etiqueta : "etiqueta"
FotoTag "1" -- "1" TipoEtiquetaEnum : "tipo"

ConsentimientoGeolocalizacion "1" -- "1" TipoConsentimientoEnum : "tipo"
ConsentimientoGeolocalizacion "1" -- "1" EstadoConsentimientoEnum : "estado"

FotoEliminada "1" -- "1" EstadoEliminacionEnum : "estado"

ArchivoFoto "1" -- "1" FormatoFotoEnum : "formato"

VisibilidadFoto "1" -- "1" VisibilidadFotoEnum : "tipo"

MetadataEXIF "0..1" -- "0..1" UbicacionGPS : "GPS si presente"

AuditEntry "1" -- "1" FirmaHibrida : "firmado con"

FotoCoordinator --> FileValidator
FotoCoordinator --> MetadataValidator
FotoCoordinator --> SizeValidator
FotoCoordinator --> ChecksumCalculator
FotoCoordinator --> EXIFExtractor
FotoCoordinator --> MetadataSanitizer
FotoCoordinator --> PhotoEncryptor
FotoCoordinator --> GPSEncryptor
FotoCoordinator --> ConsentValidator
FotoCoordinator --> ThumbnailGenerator
FotoCoordinator --> HashCalculator
FotoCoordinator --> DuplicateDetector
FotoCoordinator --> PhotoAssociator
FotoCoordinator --> VisibilityApplier
FotoCoordinator --> PersistenceManager
FotoCoordinator --> AuditTrailManager
FotoCoordinator --> EventPublisher
FotoCoordinator --> SealingManager
FotoCoordinator --> CDNManager
FotoCoordinator --> S3Manager
FotoCoordinator --> NotificationService
FotoCoordinator --> UMA15Integration
FotoCoordinator --> UMA16Integration
FotoCoordinator --> VersioningManager
FotoCoordinator --> DeletionManager
FotoCoordinator --> FallbackManager
FotoCoordinator --> StatisticsCalculator

FileValidator --> FileParser
EXIFExtractor --> EXIFParser
ThumbnailGenerator --> HashPerceptualService
HashCalculator --> HashPerceptualService
DuplicateDetector --> HashCalculator
DuplicateDetector --> FallbackManager
PhotoAssociator --> HITOClient
CDNManager --> CDNClient
CDNManager --> FallbackManager
S3Manager --> S3Client
S3Manager --> FallbackManager
NotificationService --> NOTIFYClient
UMA15Integration --> UMA15Client
UMA16Integration --> UMA16Client
AuditTrailManager --> KIZUSHIClient
SealingManager --> KIZUSHIClient
PersistenceManager --> FotoRepository
PersistenceManager --> ConsentimientoRepository
EventPublisher --> KafkaEventPublisher

FotoController --> FotoCoordinator

PostgreSQLFotoRepository ..|> FotoRepository
PostgreSQLConsentimientoRepository ..|> ConsentimientoRepository
KafkaEventPublisher ..|> EventPublisher

note right of Foto
  **Aggregate Root:**
  - Controla gestion multimedia
  - Valida formato y tamano
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-15/16
  - Maneja versionado
  - Procesa asincronamente
end note

note right of FotoCoordinator
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de gestion de fotos
  con cifrado y audit trail
end note

note right of PhotoEncryptor
  **Cifrado de Fotos:**
  - AES-256-GCM
  - Cifrado en reposo
  - Integridad verificada
end note

note right of GPSEncryptor
  **Cifrado de GPS:**
  - AES-256-GCM
  - Solo con consentimiento
  - GDPR Art. 25 compliant
end note

note right of ThumbnailGenerator
  **Generador de Miniaturas:**
  - 3 tamanos (small, medium, large)
  - Procesamiento asincrono
  - Almacenamiento en CDN
end note

note right of HashCalculator
  **Calculador de Hash:**
  - pHash o dHash
  - Deteccion de duplicadas
  - Threshold configurable
end note

note right of CDNManager
  **Gestor de CDN:**
  - Almacenamiento de miniaturas
  - Invalidacion rapida
  - Fallback a S3 directo
end note

note right of S3Manager
  **Gestor de S3:**
  - Almacenamiento de fotos cifradas
  - WORM storage
  - Retention 20+ anos
  - Fallback a queue local
end note

note right of VersioningManager
  **Gestor de Versionado:**
  - Snapshot de version anterior
  - Preservacion de historial
  - Restauracion posible
end note

note right of DeletionManager
  **Gestor de Eliminacion:**
  - Soft delete
  - Cuarentena 30 dias
  - Restauracion posible
end note

note right of FallbackManager
  **Gestor de Fallbacks:**
  - S3 directo si CDN falla
  - Queue local si S3 falla
  - Validacion manual si hash falla
end note

@enduml
```

### 11.2. Tipos de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Foto → FotoVersion** | Composición | 0..* | Una foto tiene múltiples versiones | Audit trail |
| **Foto → FotoMiniatura** | Composición | 0..* | Una foto tiene múltiples miniaturas | 3 tamaños |
| **Foto → FotoTag** | Composición | 0..* | Una foto tiene múltiples etiquetas | Audit trail |
| **Foto → ConsentimientoGeolocalizacion** | Asociación | 0..1 | Una foto puede tener consentimiento GPS | Si GPS presente |
| **Foto → FotoEliminada** | Asociación | 0..1 | Una foto puede tener historial de eliminación | Si eliminada |
| **Foto → ArchivoFoto** | Asociación | 1..1 | Una foto tiene un archivo | Siempre |
| **Foto → MetadataEXIF** | Asociación | 1..1 | Una foto tiene metadata | Siempre |
| **Foto → UbicacionGPS** | Asociación | 0..1 | Una foto puede tener ubicación GPS | Si consentimiento |
| **Foto → HashPerceptual** | Asociación | 1..1 | Una foto tiene hash perceptual | Siempre |
| **Foto → ChecksumFoto** | Asociación | 1..1 | Una foto tiene checksum | Siempre |
| **Foto → VisibilidadFoto** | Asociación | 1..1 | Una foto tiene visibilidad | Siempre |
| **FotoVersion → ArchivoFoto** | Asociación | 1..1 | Una versión tiene un archivo | Siempre |
| **FotoVersion → ChecksumFoto** | Asociación | 1..1 | Una versión tiene un checksum | Siempre |
| **FotoMiniatura → TamañoMiniaturaEnum** | Asociación | 1..1 | Una miniatura tiene un tamaño | Siempre |
| **FotoMiniatura → DimensionesFoto** | Asociación | 1..1 | Una miniatura tiene dimensiones | Siempre |
| **FotoTag → Etiqueta** | Asociación | 1..1 | Un tag tiene una etiqueta | Siempre |
| **FotoTag → TipoEtiquetaEnum** | Asociación | 1..1 | Un tag tiene un tipo | Siempre |
| **ConsentimientoGeolocalizacion → TipoConsentimientoEnum** | Asociación | 1..1 | Un consentimiento tiene un tipo | Siempre |
| **ConsentimientoGeolocalizacion → EstadoConsentimientoEnum** | Asociación | 1..1 | Un consentimiento tiene un estado | Siempre |
| **FotoEliminada → EstadoEliminacionEnum** | Asociación | 1..1 | Una eliminación tiene un estado | Siempre |
| **AuditEntry → FirmaHibrida** | Asociación | 1..1 | Un audit entry tiene una firma PQC | Siempre |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc08-invariants.ts
export class InvarianteUC08 {
  // INV-UC08-001: Archivo válido
  public static asegurarArchivoValido(archivo: ArchivoFoto): void {
    if (!archivo.validar()) {
      throw new InvarianteVioladoError(`Archivo invalido: ${archivo.nombre}`);
    }
  }
  
  // INV-UC08-002: Metadata sanitizada
  public static asegurarMetadataSanitizada(metadata: MetadataEXIF): void {
    if (!metadata.sanitizada) {
      throw new InvarianteVioladoError('Metadata debe estar sanitizada');
    }
  }
  
  // INV-UC08-003: Checksum único
  public static asegurarChecksumUnico(checksum: ChecksumFoto): void {
    if (!checksum.validar()) {
      throw new InvarianteVioladoError('Checksum invalido');
    }
  }
  
  // INV-UC08-004: Hash perceptual calculado
  public static asegurarHashPerceptualCalculado(hash: HashPerceptual): void {
    if (!hash) {
      throw new InvarianteVioladoError('Hash perceptual debe estar calculado');
    }
  }
  
  // INV-UC08-005: Visibilidad consistente
  public static asegurarVisibilidadConsistente(visibilidad: VisibilidadFoto, actor: ActorContext): void {
    if (!visibilidad.esAplicable(actor)) {
      throw new InvarianteVioladoError('Visibilidad no aplicable al actor');
    }
  }
  
  // INV-UC08-006: Audit trail completo
  public static asegurarAuditTrailCompleto(logs: AuditEntry[], operacionesRealizadas: number): void {
    if (logs.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC08-007: Eventos sellados
  public static asegurarEventosSellados(logs: AuditEntry[]): void {
    const sinFirmar = logs.filter(l => !l.firmaPQC || !l.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los logs deben estar sellados con PQC');
    }
  }
  
  // INV-UC08-008: Foto cifrada
  public static asegurarFotoCifrada(archivo: ArchivoFoto): void {
    if (!archivo.esCifrado()) {
      throw new InvarianteVioladoError('Foto debe estar cifrada');
    }
  }
  
  // INV-UC08-009: GPS cifrado si presente
  public static asegurarGPSCifradoSiPresente(ubicacion: UbicacionGPS | null): void {
    if (ubicacion && !ubicacion.esCifrado()) {
      throw new InvarianteVioladoError('GPS debe estar cifrado si presente');
    }
  }
  
  // INV-UC08-010: Consentimiento vigente si GPS
  public static asegurarConsentimientoVigenteSiGPS(ubicacion: UbicacionGPS | null, consentimiento: ConsentimientoGeolocalizacion | null): void {
    if (ubicacion && (!consentimiento || !consentimiento.esVigente())) {
      throw new InvarianteVioladoError('Consentimiento vigente requerido para GPS');
    }
  }
  
  // INV-UC08-011: Miniaturas generadas
  public static asegurarMiniaturasGeneradas(miniaturas: FotoMiniatura[]): void {
    const tamanos = miniaturas.map(m => m.tamano);
    if (!tamanos.includes(TamañoMiniaturaEnum.Small) ||
        !tamanos.includes(TamañoMiniaturaEnum.Medium) ||
        !tamanos.includes(TamañoMiniaturaEnum.Large)) {
      throw new InvarianteVioladoError('Deben existir 3 miniaturas (small, medium, large)');
    }
  }
  
  // INV-UC08-012: Tenant isolation
  public static asegurarTenantIsolation(foto: Foto, tenantId: UUID): void {
    if (foto.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Foto debe pertenecer al mismo tenant');
    }
  }
  
  // INV-UC08-013: Equino válido
  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }
  
  // INV-UC08-014: Versiones preservadas
  public static asegurarVersionesPreservadas(versiones: FotoVersion[]): void {
    const sinArchivo = versiones.filter(v => !v.archivo);
    if (sinArchivo.length > 0) {
      throw new InvarianteVioladoError('Todas las versiones deben tener archivo preservado');
    }
  }
  
  // INV-UC08-015: Eliminación segura
  public static asegurarEliminacionSegura(foto: Foto): void {
    if (foto.deletedAt) {
      const diasEnCuarentena = (Date.now() - foto.deletedAt.getTime()) / (1000 * 60 * 60 * 24);
      if (diasEnCuarentena < 30) {
        throw new InvarianteVioladoError('Foto debe estar en cuarentena 30 dias antes de eliminacion definitiva');
      }
    }
  }
  
  // INV-UC08-016: Tags únicos
  public static asegurarTagsUnicos(tags: FotoTag[]): void {
    const nombres = tags.map(t => t.etiqueta.nombre);
    const unicos = new Set(nombres);
    if (unicos.size !== nombres.length) {
      throw new InvarianteVioladoError('Las etiquetas deben ser unicas por foto');
    }
  }
  
  // INV-UC08-017: Visibilidad por defecto privada
  public static asegurarVisibilidadPorDefectoPrivada(visibilidad: VisibilidadFoto, esCreacion: boolean): void {
    if (esCreacion && visibilidad.tipo !== VisibilidadFotoEnum.Privada) {
      throw new InvarianteVioladoError('Visibilidad por defecto debe ser privada al crear');
    }
  }
  
  // INV-UC08-018: Soft delete reversible
  public static asegurarSoftDeleteReversible(foto: Foto): void {
    if (foto.estado === EstadoFotoEnum.EnCuarentena && !foto.deletedAt) {
      throw new InvarianteVioladoError('Foto en cuarentena debe tener deletedAt');
    }
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc08-business-rules.ts
export class ReglasNegocioUC08 {
  // BR-UC08-001: Gestión multimedia de fotos
  public static async subirFoto(
    archivo: ArchivoFoto,
    metadata: MetadataEXIF,
    equinoId: UUID,
    actor: ActorContext,
    fotoRepository: FotoRepository
  ): Promise<Result<Foto, Error>> {
    // Validar invariantes
    InvarianteUC08.asegurarArchivoValido(archivo);
    InvarianteUC08.asegurarMetadataSanitizada(metadata);
    InvarianteUC08.asegurarEquinoValido(equinoId, await equinoRepository.findById(equinoId));
    
    // Crear foto
    const foto = Foto.crear(archivo, metadata, equinoId, actor);
    if (foto.isFailure) return Result.fail(foto.error);
    
    await fotoRepository.save(foto.value);
    
    return Result.ok(foto.value);
  }
  
  // BR-UC08-006: Detección de duplicadas en bulk
  public static async detectarDuplicadasBulk(
    fotos: Foto[],
    hashService: HashService
  ): Promise<Result<DuplicadaDetectada[], Error>> {
    const duplicadas: DuplicadaDetectada[] = [];
    
    for (const foto of fotos) {
      const similares = await hashService.buscarSimilares(foto.hashPerceptual, 0.9);
      
      if (similares.length > 0) {
        for (const similar of similares) {
          const duplicada = DuplicadaDetectada.crear(
            foto.id,
            similar.id,
            foto.hashPerceptual.comparar(similar.hashPerceptual)
          );
          if (duplicada.isFailure) continue;
          
          duplicadas.push(duplicada.value);
        }
      }
    }
    
    return Result.ok(duplicadas);
  }
  
  // BR-UC08-008: Fallback graceful
  public static async handleFallbacks(
    foto: Foto,
    s3Client: S3Client,
    cdnClient: CDNClient,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    // Fallback a S3 directo si CDN falla
    try {
      await cdnClient.storeMiniatures(foto.miniaturas);
    } catch (error) {
      await fallbackManager.handleCDNFallback(foto);
    }
    
    // Fallback a queue local si S3 falla
    try {
      await s3Client.storeFoto(foto);
    } catch (error) {
      await fallbackManager.handleS3Fallback(foto);
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC08-016: Rollback transaccional completo
  public static async ejecutarRollback(
    foto: Foto,
    fotoRepository: FotoRepository
  ): Promise<Result<void, Error>> {
    return fotoRepository.executeTransaction(async (tx) => {
      // Rollback de miniaturas
      for (const miniatura of foto.miniaturas) {
        await miniaturaRepository.delete(miniatura.id, tx);
      }
      
      // Rollback de versiones
      for (const version of foto.versiones) {
        await versionRepository.delete(version.id, tx);
      }
      
      // Rollback de tags
      for (const tag of foto.tags) {
        await tagRepository.delete(tag.id, tx);
      }
      
      // Rollback de consentimiento
      if (foto.consentimiento) {
        await consentimientoRepository.delete(foto.consentimiento.id, tx);
      }
      
      // Rollback de foto
      foto.eliminar();
      await fotoRepository.save(foto, tx);
      
      // Log rollback
      const log = AuditEntry.crear(
        'did:hayate:system',
        'RollbackEjecutado',
        foto.id
      );
      if (log.isFailure) return Result.fail(log.error);
      
      await auditRepository.save(log.value, tx);
      
      return Result.ok(undefined);
    });
  }
  
  // BR-UC08-026: Cumplimiento de GDPR Art. 25
  public static async protegerDatosSensibles(
    foto: Foto,
    encryptionService: EncryptionService
  ): Promise<Result<void, Error>> {
    // Cifrar foto con AES-256-GCM
    const encryptedFoto = await encryptionService.encrypt(foto.archivo);
    if (encryptedFoto.isFailure) return Result.fail(encryptedFoto.error);
    
    foto.archivo = encryptedFoto.value;
    
    // Cifrar GPS si presente
    if (foto.ubicacion) {
      const encryptedGPS = await encryptionService.encrypt(foto.ubicacion);
      if (encryptedGPS.isFailure) return Result.fail(encryptedGPS.error);
      
      foto.ubicacion = encryptedGPS.value;
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Subida Completa de Foto con Validación Exitosa

```typescript
// examples/subida-completa.ts
import { Foto } from '../domain/entities/foto.entity';
import { ArchivoFoto } from '../domain/value-objects/archivo-foto.vo';
import { MetadataEXIF } from '../domain/value-objects/metadata-exif.vo';
import { VisibilidadFoto } from '../domain/value-objects/visibilidad-foto.vo';
import { FotoCoordinator } from '../application/services/foto-coordinator.service';

async function ejemploSubidaCompleta() {
  // 1. Crear archivo foto
  const archivo = ArchivoFoto.crear(
    'equino001.jpg',
    FormatoFotoEnum.JPEG,
    5242880, // 5MB
    4000,
    3000,
    'abc123def456...'
  );
  
  if (archivo.isFailure) {
    console.error('Error:', archivo.error.message);
    return;
  }
  
  // 2. Crear metadata EXIF
  const metadata = MetadataEXIF.crear(
    'Canon',
    'EOS R5',
    new Date('2026-03-15T10:00:00Z'),
    'did:hayate:vet-456'
  );
  
  if (metadata.isFailure) {
    console.error('Error:', metadata.error.message);
    return;
  }
  
  // 3. Sanitizar metadata
  const metadataSanitizada = metadata.value.sanitizar();
  if (metadataSanitizada.isFailure) {
    console.error('Error:', metadataSanitizada.error.message);
    return;
  }
  
  // 4. Crear visibilidad por defecto (privada)
  const visibilidad = VisibilidadFoto.crear(VisibilidadFotoEnum.Privada);
  if (visibilidad.isFailure) {
    console.error('Error:', visibilidad.error.message);
    return;
  }
  
  // 5. Crear foto
  const foto = Foto.crear(
    archivo.value,
    metadataSanitizada.value,
    'equino-uuid-123',
    visibilidad.value
  );
  
  if (foto.isFailure) {
    console.error('Error:', foto.error.message);
    return;
  }
  
  // 6. Subir foto
  const coordinator = container.get<FotoCoordinator>('FotoCoordinator');
  const actor = new ActorContext('did:hayate:coord-789', 'tenant-123-uuid', 'token');
  
  const command = new SubirFotoCommand(
    archivo.value,
    'equino-uuid-123',
    visibilidad.value,
    [],
    false
  );
  
  const resultado = await coordinator.subirFoto(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', result.error.message);
    return;
  }
  
  console.log('Foto subida exitosamente:', resultado.value.id);
  console.log('Estado:', resultado.value.estado);
  console.log('Visibilidad:', resultado.value.visibilidad.tipo);
  console.log('Metadata sanitizada:', resultado.value.metadata.sanitizada);
}
```

### 13.2. Ejemplo 2: Subida con Geolocalización Consentida

```typescript
// examples/subida-con-gps.ts
import { ConsentimientoGeolocalizacion } from '../domain/entities/consentimiento-geolocalizacion.entity';
import { UbicacionGPS } from '../domain/value-objects/ubicacion-gps.vo';
import { FotoCoordinator } from '../application/services/foto-coordinator.service';

async function ejemploSubidaConGPS() {
  // 1. Crear foto
  const foto = Foto.crear(archivo.value, metadata.value, equinoId, visibilidad.value);
  if (foto.isFailure) return;
  
  // 2. Detectar GPS en metadata
  if (foto.value.metadata.tieneGPS()) {
    // 3. Solicitar consentimiento
    const consentimiento = ConsentimientoGeolocalizacion.crear(
      'did:hayate:prop-789',
      foto.value.id,
      TipoConsentimientoEnum.Geolocalizacion
    );
    
    if (consentimiento.isFailure) return;
    
    // 4. Actor otorga consentimiento
    await consentimiento.value.otorgar();
    
    // 5. Cifrar GPS
    const ubicacion = UbicacionGPS.crear(-34.6037, -58.3816, 10.0);
    if (ubicacion.isFailure) return;
    
    const ubicacionCifrada = await encryptionService.encrypt(ubicacion.value);
    if (ubicacionCifrada.isFailure) return;
    
    foto.value.ubicacion = ubicacionCifrada.value;
    foto.value.consentimiento = consentimiento.value;
    
    // 6. Emitir evento
    foto.value.addEvent(new GeolocalizacionConsentida({
      fotoId: foto.value.id,
      consentimientoId: consentimiento.value.id,
      ubicacion: foto.value.ubicacion,
      timestamp: new Date(),
    }));
  }
  
  await fotoRepository.save(foto.value);
  console.log('Foto con GPS subida exitosamente');
}
```

### 13.3. Ejemplo 3: Fallback a S3 Directo cuando CDN no está Disponible

```typescript
// examples/fallback-cdn.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackCDN() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);
  
  // 2. Intentar almacenar miniaturas en CDN
  try {
    await cdnClient.storeMiniatures(foto.value.miniaturas);
  } catch (error) {
    console.warn('CDN no disponible, activando fallback');
    
    // 3. Fallback a S3 directo
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleCDNFallback(foto.value);
    
    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }
    
    console.log('Miniaturas almacenadas en S3 directamente');
  }
}
```

### 13.4. Ejemplo 4: Rollback Completo cuando BD Falla

```typescript
// examples/rollback-completo.ts
import { Foto } from '../domain/entities/foto.entity';
import { RollbackManager } from '../application/services/rollback-manager.service';

async function ejemploRollbackCompleto() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);
  
  // 2. Detectar error crítico
  try {
    await fotoRepository.save(foto.value);
  } catch (error) {
    console.warn('Error crítico detectado, ejecutando rollback');
    
    // 3. Ejecutar rollback
    const rollbackMgr = container.get<RollbackManager>('RollbackManager');
    const resultado = await rollbackMgr.executeRollback(foto.value.id);
    
    if (resultado.isFailure) {
      console.error('Error en rollback:', resultado.error.message);
      return;
    }
    
    console.log('Rollback completado exitosamente');
    console.log('Foto en estado:', foto.value.estado);
  }
}
```

### 13.5. Ejemplo 5: Modo Dry-Run (Prueba sin Persistir)

```typescript
// examples/dry-run.ts
import { FotoCoordinator } from '../application/services/foto-coordinator.service';

async function ejemploDryRun() {
  // 1. Crear foto en modo dry-run
  const foto = Foto.crear(archivo.value, metadata.value, equinoId, visibilidad.value);
  if (foto.isFailure) return;
  
  // 2. Ejecutar toda la lógica sin persistir
  await foto.value.subirFoto(archivo.value);
  await foto.value.validarFormato();
  await foto.value.extraerMetadata();
  await foto.value.calcularHashPerceptual();
  await foto.value.detectarDuplicadas();
  
  // 3. Generar reporte de simulación
  const reporte = {
    totalFotos: 1,
    fotosValidas: 1,
    fotosInvalidas: 0,
    duplicadasDetectadas: 0,
    errores: [],
    advertencias: [],
  };
  
  console.log('Dry-run completado');
  console.log('Reporte:', reporte);
  
  // 4. NO persistir cambios
  // foto NO se guarda en BD
}
```

### 13.6. Ejemplo 6: Versionado de Foto

```typescript
// examples/versionado.ts
import { Foto } from '../domain/entities/foto.entity';
import { ArchivoFoto } from '../domain/value-objects/archivo-foto.vo';

async function ejemploVersionado() {
  // 1. Cargar foto existente
  const foto = await Foto.load('foto-uuid', fotoRepository);
  if (foto.isFailure) return;
  
  // 2. Crear nueva versión
  const nuevaFoto = ArchivoFoto.crear(
    'equino001_v2.jpg',
    FormatoFotoEnum.JPEG,
    6291456, // 6MB
    4500,
    3500,
    'def456ghi789...'
  );
  
  if (nuevaFoto.isFailure) return;
  
  // 3. Versionar foto
  const resultado = await foto.value.versionar(nuevaFoto.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  // 4. Emitir evento
  foto.value.addEvent(new FotoVersionada({
    fotoId: foto.value.id,
    versionAnteriorId: foto.value.versiones[foto.value.versiones.length - 2].id,
    versionNuevaId: foto.value.versiones[foto.value.versiones.length - 1].id,
    timestamp: new Date(),
  }));
  
  await fotoRepository.save(foto.value);
  
  console.log('Foto versionada exitosamente');
  console.log('Versiones:', foto.value.versiones.length);
}
```

### 13.7. Ejemplo 7: Eliminación Segura con Cuarentena

```typescript
// examples/eliminacion-segura.ts
import { Foto } from '../domain/entities/foto.entity';
import { FotoEliminada } from '../domain/entities/foto-eliminada.entity';

async function ejemploEliminacionSegura() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);
  if (foto.isFailure) return;
  
  // 2. Eliminar foto (soft delete)
  const resultado = await foto.value.eliminar();
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  // 3. Mover a cuarentena
  const fotoEliminada = FotoEliminada.crear(foto.value.id);
  if (fotoEliminada.isFailure) return;
  
  await fotoEliminadaRepository.save(fotoEliminada.value);
  
  // 4. Eliminar miniaturas de CDN
  for (const miniatura of foto.value.miniaturas) {
    await miniatura.eliminarDeCDN();
  }
  
  // 5. Emitir evento
  foto.value.addEvent(new FotoEliminadaEvent({
    fotoId: foto.value.id,
    fechaEliminacion: new Date(),
    fechaEliminacionDefinitiva: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000),
    timestamp: new Date(),
  }));
  
  await fotoRepository.save(foto.value);
  
  console.log('Foto eliminada (en cuarentena 30 dias)');
  console.log('Fecha eliminación definitiva:', fotoEliminada.value.fechaEliminacionDefinitiva);
}
```

### 13.8. Ejemplo 8: Integración Bidireccional con UMA-15 y UMA-16

```typescript
// examples/integracion-bidireccional.ts
import { UMA15Integration } from '../application/services/uma15-integration.service';
import { UMA16Integration } from '../application/services/uma16-integration.service';

async function ejemploIntegracionBidireccional() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);
  if (foto.isFailure) return;
  
  // 2. Integración con UMA-15 (perfil integral)
  const uma15Int = container.get<UMA15Integration>('UMA15Integration');
  await uma15Int.notifyFotoSubida(foto.value);
  
  // 3. Integración con UMA-16 (visibilidad)
  const uma16Int = container.get<UMA16Integration>('UMA16Integration');
  await uma16Int.notifyVisibilidadCambiada(foto.value);
  
  // 4. Emitir eventos
  foto.value.addEvent(new FotoSubida({
    fotoId: foto.value.id,
    equinoId: foto.value.equinoId,
    archivo: foto.value.archivo,
    timestamp: new Date(),
  }));
  
  foto.value.addEvent(new VisibilidadCambiada({
    fotoId: foto.value.id,
    visibilidadAnterior: null,
    visibilidadNueva: foto.value.visibilidad,
    timestamp: new Date(),
  }));
  
  await fotoRepository.save(foto.value);
  
  console.log('Integración bidireccional completada');
  console.log('UMA-15 notificado');
  console.log('UMA-16 notificado');
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Foto aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 14.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Foto** | `uma.fotos` | Aggregate root table |
| **FotoVersion** | `uma.foto_versiones` | Entity table |
| **FotoMiniatura** | `uma.foto_miniaturas` | Entity table |
| **FotoTag** | `uma.foto_tags` | Entity table |
| **ConsentimientoGeolocalizacion** | `uma.consentimientos_geolocalizacion` | Entity table (append-only) |
| **FotoEliminada** | `uma.fotos_eliminadas` | Entity table |
| **ArchivoFoto** | Embedded en `fotos.archivo` | Value object column |
| **MetadataEXIF** | Embedded en `fotos.metadata` | Value object column |
| **UbicacionGPS** | Embedded en `fotos.ubicacion` | Value object column (cifrado) |
| **HashPerceptual** | Embedded en `fotos.hash_perceptual` | Value object column |
| **VisibilidadFoto** | Embedded en `fotos.visibilidad` | Value object column |
| **ChecksumFoto** | Embedded en `fotos.checksum` | Value object column |
| **MiniaturaConfig** | Embedded en `foto_miniaturas.config` | Value object column |
| **Etiqueta** | Embedded en `foto_tags.etiqueta` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |

### 14.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en foto_id, equino_id, checksum, hash_perceptual |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deleted_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 14.4. Schema Inicial

```sql
-- Schema completo para UC08
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.fotos (con optimistic locking)
-- - uma.foto_versiones
-- - uma.foto_miniaturas
-- - uma.foto_tags
-- - uma.consentimientos_geolocalizacion (append-only)
-- - uma.fotos_eliminadas
-- - uma.audit_entries (append-only)

-- Índices críticos:
CREATE UNIQUE INDEX idx_fotos_checksum ON uma.fotos(checksum->>'valor') WHERE deleted_at IS NULL;
CREATE INDEX idx_fotos_equino ON uma.fotos(equino_id);
CREATE INDEX idx_fotos_tenant ON uma.fotos(tenant_id);
CREATE INDEX idx_fotos_estado ON uma.fotos(estado);
CREATE INDEX idx_fotos_fecha ON uma.fotos(metadata->>'fechaToma' DESC);
CREATE INDEX idx_versiones_foto ON uma.foto_versiones(foto_id);
CREATE INDEX idx_miniaturas_foto ON uma.foto_miniaturas(foto_id);
CREATE INDEX idx_tags_foto ON uma.foto_tags(foto_id);
CREATE INDEX idx_consentimientos_foto ON uma.consentimientos_geolocalizacion(foto_id);
CREATE INDEX idx_eliminadas_foto ON uma.fotos_eliminadas(foto_id);
CREATE INDEX idx_audit_foto ON uma.audit_entries(recurso);

-- Triggers append-only:
CREATE TRIGGER consentimientos_no_update
    BEFORE UPDATE ON uma.consentimientos_geolocalizacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER consentimientos_no_delete
    BEFORE DELETE ON uma.consentimientos_geolocalizacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- Triggers de cifrado:
CREATE TRIGGER fotos_cifrar_ubicacion
    BEFORE INSERT OR UPDATE OF ubicacion ON uma.fotos
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_ubicacion();

-- Row Level Security:
ALTER TABLE uma.fotos ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_tenant_isolation ON uma.fotos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.foto_versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.foto_versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.foto_miniaturas ENABLE ROW LEVEL SECURITY;
CREATE POLICY miniaturas_tenant_isolation ON uma.foto_miniaturas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.foto_tags ENABLE ROW LEVEL SECURITY;
CREATE POLICY tags_tenant_isolation ON uma.foto_tags
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.consentimientos_geolocalizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_tenant_isolation ON uma.consentimientos_geolocalizacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.fotos_eliminadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY eliminadas_tenant_isolation ON uma.fotos_eliminadas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants:
GRANT SELECT, INSERT, UPDATE ON uma.fotos TO uma_app_role;
REVOKE DELETE ON uma.fotos FROM uma_app_role; -- Solo soft delete

GRANT SELECT, INSERT, UPDATE ON uma.foto_versiones TO uma_app_role;
REVOKE DELETE ON uma.foto_versiones FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE, DELETE ON uma.foto_miniaturas TO uma_app_role;

GRANT SELECT, INSERT, UPDATE, DELETE ON uma.foto_tags TO uma_app_role;

REVOKE UPDATE, DELETE ON uma.consentimientos_geolocalizacion FROM PUBLIC;
GRANT INSERT, SELECT ON uma.consentimientos_geolocalizacion TO uma_app_role;
GRANT SELECT ON uma.consentimientos_geolocalizacion TO uma_dpo_role;
GRANT SELECT ON uma.consentimientos_geolocalizacion TO uma_audit_role;

GRANT SELECT, INSERT, UPDATE ON uma.fotos_eliminadas TO uma_app_role;
REVOKE DELETE ON uma.fotos_eliminadas FROM uma_app_role;

REVOKE UPDATE, DELETE ON uma.audit_entries FROM PUBLIC;
GRANT INSERT, SELECT ON uma.audit_entries TO uma_app_role;
GRANT SELECT ON uma.audit_entries TO uma_audit_role;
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
| **Domain** | VisibilidadFoto con Publication Firewall, ConsentimientoGeolocalizacion |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para fotos y GPS |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-256 | ChecksumFoto VO |
| **Cifrado en reposo** | AES-256-GCM | ArchivoFoto, UbicacionGPS |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | AuditEntry |
| **Timestamp** | RFC 3161 | AuditEntry.timestamp |
| **ZKP para fotos** | Zero-Knowledge Proofs | ArchivoFoto.zkpProof |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Mass assignment prevention** | DTOs estrictos + @JsonIgnore | Inyección de campos no permitidos |
| **BOLA prevention** | RLS + tenant validation | Acceso a fotos de otro tenant |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Append-only enforcement** | Triggers en BD | Modificación de audit trail |
| **Consent validation** | ConsentValidator | Uso sin consentimiento |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Audit trail** | KIZUSHI WORM | Repudiación |
| **Photo encryption** | AES-256-GCM | Fuga de fotos |
| **GPS encryption** | AES-256-GCM | Fuga de ubicación |
| **Metadata sanitization** | MetadataSanitizer | Fuga de metadata sensible |
| **Consent tracking** | Granular + versioning | Uso sin consentimiento |
| **Ethics oversight** | Auditoría periódica | Decisiones no éticas |

---

## 16. Consideraciones Regulatorias y Éticas

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC08 |
|----------|-----------|------------------------|
| **ISO 11784/11785** | Formato de microchip | Validación en fotos con microchip visible |
| **UELN Standard** | Formato de UELN | Validación en fotos con UELN visible |
| **SENASA Res. 211/2019** | Documentación visual | Fotos como evidencia |
| **Stud Book Standards** | Documentación visual | Fotos como evidencia |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC |
| **GDPR Art. 25** | Special categories of data (fotos, GPS) | Cifrado + consentimiento + audit trail |
| **GDPR Art. 30** | Privacy by design | ZKP para fotos y GPS, Publication Firewall |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers |
| **SOC 2 Type II** | Controles de seguridad | Optimistic locking, append-only |
| **EXIF 3.0** | Metadata de imágenes | Extracción y sanitización |

### 16.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Photos)** | Cifrado AES-256-GCM | PhotoEncryptor |
| **Privacy (GPS)** | Cifrado + consentimiento | GPSEncryptor + ConsentValidator |
| **Consent** | Consentimiento explícito para GPS | ConsentValidator |
| **Transparency** | Metadata visible al actor | MetadataEXIF |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo metadata necesaria | MetadataSanitizer |
| **Purpose Limitation** | Solo para documentación equina | Todos los componentes |

### 16.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **ISO 11784/11785: Formato de microchip** | FileValidator | Unit test |
| **UELN Standard: Formato de UELN** | FileValidator | Unit test |
| **SENASA Res. 211/2019: Documentación visual** | UMA15Integration | Integration test |
| **Stud Book Standards: Documentación visual** | UMA15Integration | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **GDPR Art. 25: Fotos protegidas** | PhotoEncryptor | Privacy audit |
| **GDPR Art. 25: GPS protegido** | GPSEncryptor | Privacy audit |
| **GDPR Art. 30: Privacy by design** | MetadataSanitizer + ConsentValidator | Privacy audit |
| **GDPR Art. 30: ROPA** | AuditTrailManager, SealingManager | Compliance audit |
| **GDPR Art. 32: Seguridad** | FirmaHibrida, PersistenceManager | Security audit |
| **Ley 14.346: Trazabilidad histórica** | Foto | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |
| **EXIF 3.0: Metadata de imágenes** | MetadataExtractor | Unit test |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **FotoCoordinator** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **FileValidator** | 50ms | 90ms | 100ms | < 100ms |
| **MetadataExtractor** | 50ms | 90ms | 100ms | < 100ms |
| **PhotoEncryptor** | 50ms | 90ms | 100ms | < 100ms/10MB |
| **GPSEncryptor** | 50ms | 90ms | 100ms | < 100ms |
| **ThumbnailGenerator** | 250ms | 450ms | 500ms | < 500ms |
| **HashCalculator** | 150ms | 270ms | 300ms | < 300ms |
| **DuplicateDetector** | 250ms | 450ms | 500ms | < 500ms |
| **CDNManager** | 250ms | 450ms | 500ms | < 500ms |
| **S3Manager** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **PersistenceManager** | 40ms | 70ms | 80ms | < 80ms |
| **AuditTrailManager** | 100ms | 180ms | 200ms | < 200ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 250ms | 450ms | 500ms | < 500ms |
| **NotificationService** | 250ms | 450ms | 500ms | < 500ms |
| **UMA15Integration** | 250ms | 450ms | 500ms | < 500ms |
| **UMA16Integration** | 250ms | 450ms | 500ms | < 500ms |
| **VersioningManager** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DeletionManager** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Cache de permisos** | AuthorizationValidator | -80% latencia |
| **Cache de validaciones** | FileValidator, MetadataValidator | -50% latencia |
| **Batch processing** | ThumbnailGenerator | -60% latencia |
| **Parallel processing** | CDNManager, S3Manager | -40% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Notificaciones asíncronas** | NotificationService | No bloquea |
| **Circuit breakers** | CDNManager, S3Manager, UMA15Integration, UMA16Integration | Previene cascading failures |
| **Fallback a S3 directo** | FallbackManager | No bloquea |
| **Fallback a queue local** | FallbackManager | No bloquea |
| **Checkpointing** | VersioningManager, DeletionManager | Recovery rápido |
| **Parallel batch processing** | ThumbnailGenerator | -80% latencia |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Cifrado de fotos grandes** | CPU intensivo | Parallel encryption + GPU acceleration | Crypto Lead |
| **Cálculo hash perceptual** | Algoritmo complejo | GPU + caching | ML Engineer |
| **Almacenamiento S3** | Network I/O | Streaming upload + multipart | SRE Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | Múltiples destinos | Batch notifications | Integration Lead |
| **Generación miniaturas** | Image processing | Parallel generation | Data Architect |
| **Extracción EXIF** | Parsing complejo | Lazy extraction | Data Architect |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Foto** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **FotoVersion** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **FotoMiniatura** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **FotoTag** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **ConsentimientoGeolocalizacion** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **FotoEliminada** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **ArchivoFoto** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **MetadataEXIF** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **UbicacionGPS** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **HashPerceptual** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **VisibilidadFoto** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **ChecksumFoto** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **MiniaturaConfig** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **Etiqueta** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.11 |
| **FotoCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **FileValidator** | `06_Robustness_Diagram.md` C-004 |
| **MetadataValidator** | `06_Robustness_Diagram.md` C-005 |
| **SizeValidator** | `06_Robustness_Diagram.md` C-006 |
| **ChecksumCalculator** | `06_Robustness_Diagram.md` C-007 |
| **EXIFExtractor** | `06_Robustness_Diagram.md` C-008 |
| **MetadataSanitizer** | `06_Robustness_Diagram.md` C-009 |
| **PhotoEncryptor** | `06_Robustness_Diagram.md` C-010 |
| **GPSEncryptor** | `06_Robustness_Diagram.md` C-011 |
| **ConsentValidator** | `06_Robustness_Diagram.md` C-012 |
| **ThumbnailGenerator** | `06_Robustness_Diagram.md` C-013 |
| **HashCalculator** | `06_Robustness_Diagram.md` C-014 |
| **DuplicateDetector** | `06_Robustness_Diagram.md` C-015 |
| **PhotoAssociator** | `06_Robustness_Diagram.md` C-016 |
| **VisibilityApplier** | `06_Robustness_Diagram.md` C-017 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-018 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-019 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-020 |
| **SealingManager** | `06_Robustness_Diagram.md` C-021 |
| **CDNManager** | `06_Robustness_Diagram.md` C-022 |
| **S3Manager** | `06_Robustness_Diagram.md` C-023 |
| **NotificationService** | `06_Robustness_Diagram.md` C-024 |
| **UMA15Integration** | `06_Robustness_Diagram.md` C-025 |
| **UMA16Integration** | `06_Robustness_Diagram.md` C-026 |
| **VersioningManager** | `06_Robustness_Diagram.md` C-027 |
| **DeletionManager** | `06_Robustness_Diagram.md` C-028 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-029 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Foto** | `10_UC_Specific_Data_Model.md` (tabla `uma.fotos`) |
| **FotoVersion** | `10_UC_Specific_Data_Model.md` (tabla `uma.foto_versiones`) |
| **FotoMiniatura** | `10_UC_Specific_Data_Model.md` (tabla `uma.foto_miniaturas`) |
| **FotoTag** | `10_UC_Specific_Data_Model.md` (tabla `uma.foto_tags`) |
| **ConsentimientoGeolocalizacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.consentimientos_geolocalizacion`) |
| **FotoEliminada** | `10_UC_Specific_Data_Model.md` (tabla `uma.fotos_eliminadas`) |
| **ArchivoFoto** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **MetadataEXIF** | `08_Final_Class_Design.md` (implementación) |
| **UbicacionGPS** | `09_Cryptographic_Standards.md` (cifrado) |
| **HashPerceptual** | `08_Final_Class_Design.md` (implementación) |
| **VisibilidadFoto** | `08_Final_Class_Design.md` (implementación) |
| **ChecksumFoto** | `08_Final_Class_Design.md` (implementación) |
| **MiniaturaConfig** | `08_Final_Class_Design.md` (implementación) |
| **Etiqueta** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **FotoCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **FotoController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **FotoSubida** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **FotoEliminada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **VisibilidadCambiada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **FotoVersionada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DuplicadaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **GeolocalizacionConsentida** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Foto** | RF-001 a RF-077 | RNF-001 a RNF-068 | BR-UMA-226 a BR-UMA-281 | POST/GET/PATCH/DELETE /v1/fotos/* | Todos | UMA-08-T-* |
| **FotoVersion** | RF-043, RF-044 | RNF-014 | BR-UMA-268, BR-UMA-269 | POST /v1/fotos/{id}/versionar | FotoVersionada | UMA-08-T-I-01 |
| **FotoMiniatura** | RF-018, RF-019 | RNF-006, RNF-015 | BR-UMA-243, BR-UMA-244 | GET /v1/fotos/{id}/miniaturas | — | UMA-08-T-I-02 |
| **FotoTag** | RF-026, RF-027 | RNF-031 | BR-UMA-251, BR-UMA-252 | POST/DELETE /v1/fotos/{id}/tags | — | UMA-08-T-I-03 |
| **ConsentimientoGeolocalizacion** | RF-035, RF-036, RF-038 | RNF-029, RNF-068 | BR-UMA-260, BR-UMA-261, BR-UMA-263 | POST /v1/fotos/{id}/consentimiento | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **FotoEliminada** | RF-040, RF-041, RF-042 | RNF-014 | BR-UMA-265, BR-UMA-266, BR-UMA-267 | DELETE /v1/fotos/{id} | FotoEliminada | UMA-08-T-I-04 |
| **ArchivoFoto** | RF-001 a RF-008 | RNF-029, RNF-032 | BR-UMA-226 a BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-01 |
| **MetadataEXIF** | RF-010 a RF-015 | RNF-029, RNF-032 | BR-UMA-235 a BR-UMA-240 | POST /v1/fotos | — | UMA-08-T-U-02 |
| **UbicacionGPS** | RF-035, RF-036 | RNF-029 | BR-UMA-260, BR-UMA-261 | POST /v1/fotos | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **HashPerceptual** | RF-020, RF-021 | RNF-008 | BR-UMA-245, BR-UMA-246 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-05 |
| **VisibilidadFoto** | RF-029 a RF-034 | RNF-031 | BR-UMA-254 a BR-UMA-259 | PATCH /v1/fotos/{id}/visibilidad | VisibilidadCambiada | UMA-08-T-I-06 |
| **ChecksumFoto** | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-03 |
| **MiniaturaConfig** | RF-018 | RNF-006 | BR-UMA-243 | GET /v1/fotos/{id}/miniaturas | — | UMA-08-T-I-02 |
| **Etiqueta** | RF-026, RF-027 | RNF-031 | BR-UMA-251, BR-UMA-252 | POST/DELETE /v1/fotos/{id}/tags | — | UMA-08-T-I-03 |
| **AuditEntry** | RF-051 a RF-056 | RNF-065 | BR-UMA-276 a BR-UMA-281 | GET /v1/fotos/{id}/audit-trail | — | UMA-08-T-I-07 |
| **FirmaHibrida** | RF-054 | RNF-065, RNF-066 | BR-UMA-279 | POST /v1/fotos/{id}/seal | EventSealed | UMA-08-T-I-08 |
| **FotoCoordinator** | RF-001 a RF-077 | RNF-001 a RNF-068 | BR-UMA-226 a BR-UMA-281 | POST/GET/PATCH/DELETE /v1/fotos/* | Todos | UMA-08-T-I-01 |
| **FileValidator** | RF-006, RF-007, RF-008 | RNF-032 | BR-UMA-231 a BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-01 |
| **MetadataValidator** | RF-010 a RF-014 | RNF-032 | BR-UMA-235 a BR-UMA-239 | POST /v1/fotos | — | UMA-08-T-U-02 |
| **SizeValidator** | RF-007 | RNF-032 | BR-UMA-232 | POST /v1/fotos | — | UMA-08-T-U-03 |
| **ChecksumCalculator** | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-04 |
| **EXIFExtractor** | RF-010 a RF-014 | RNF-032 | BR-UMA-235 a BR-UMA-239 | POST /v1/fotos | — | UMA-08-T-I-01 |
| **MetadataSanitizer** | RF-015 | RNF-029 | BR-UMA-240 | POST /v1/fotos | — | UMA-08-T-S-01 |
| **PhotoEncryptor** | RF-016 | RNF-029 | BR-UMA-241 | POST /v1/fotos | — | UMA-08-T-S-02 |
| **GPSEncryptor** | RF-036 | RNF-029 | BR-UMA-261 | POST /v1/fotos | — | UMA-08-T-S-03 |
| **ConsentValidator** | RF-035 | RNF-068 | BR-UMA-260 | POST /v1/fotos/{id}/consentimiento | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **ThumbnailGenerator** | RF-018 | RNF-006 | BR-UMA-243 | GET /v1/fotos/{id}/miniaturas | — | UMA-08-T-I-02 |
| **HashCalculator** | RF-020 | RNF-008 | BR-UMA-245 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-05 |
| **DuplicateDetector** | RF-021 | RNF-008 | BR-UMA-246 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-05 |
| **PhotoAssociator** | RF-022 | RNF-031 | BR-UMA-247 | POST /v1/fotos | — | UMA-08-T-I-03 |
| **VisibilityApplier** | RF-029 a RF-034 | RNF-031 | BR-UMA-254 a BR-UMA-259 | PATCH /v1/fotos/{id}/visibilidad | VisibilidadCambiada | UMA-08-T-I-06 |
| **PersistenceManager** | RF-040 | RNF-014 | BR-UMA-265 | POST /v1/fotos | — | UMA-08-T-I-04 |
| **AuditTrailManager** | RF-051 a RF-056 | RNF-065 | BR-UMA-276 a BR-UMA-281 | GET /v1/fotos/{id}/audit-trail | — | UMA-08-T-I-07 |
| **EventPublisher** | RF-057 a RF-067 | RNF-051 | — | Kafka | Todos | UMA-08-T-I-09 |
| **SealingManager** | RF-054 | RNF-065, RNF-066 | BR-UMA-279 | KIZUSHI | EventSealed | UMA-08-T-I-08 |
| **CDNManager** | RF-019, RF-033 | RNF-015, RNF-019 | BR-UMA-244, BR-UMA-258 | CDN | — | UMA-08-T-I-02 |
| **S3Manager** | RF-017, RF-042 | RNF-014, RNF-018 | BR-UMA-242, BR-UMA-267 | S3 | — | UMA-08-T-I-04 |
| **NotificationService** | RF-028, RF-046 a RF-050 | RNF-019 | BR-UMA-253, BR-UMA-271 a BR-UMA-275 | NOTIFY, UMA-15, UMA-16 | — | UMA-08-T-I-10 |
| **UMA15Integration** | RF-046, RF-047 | RNF-008 | BR-UMA-271, BR-UMA-272 | UMA-15 | FotoSubida, FotoEliminada | UMA-08-T-I-11 |
| **UMA16Integration** | RF-049, RF-050 | RNF-008 | BR-UMA-274, BR-UMA-275 | UMA-16 | VisibilidadCambiada | UMA-08-T-I-12 |
| **VersioningManager** | RF-043, RF-044 | RNF-014 | BR-UMA-268, BR-UMA-269 | POST /v1/fotos/{id}/versionar | FotoVersionada | UMA-08-T-I-01 |
| **DeletionManager** | RF-040, RF-041, RF-042 | RNF-014 | BR-UMA-265, BR-UMA-266, BR-UMA-267 | DELETE /v1/fotos/{id} | FotoEliminada | UMA-08-T-I-04 |
| **FallbackManager** | RF-017, RF-019 | RNF-017, RNF-018, RNF-019 | BR-UMA-242, BR-UMA-244 | — | — | UMA-08-T-I-13 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-UC08-001: Foto como Aggregate Root con Gestión Multimedia

- **Estado**: ✅ Accepted
- **Contexto:** UC08 requiere gestión completa de fotos con cifrado, metadata, miniaturas, detección de duplicadas, visibilidad, versionado y eliminación.
- **Decisión**: Modelar Foto como aggregate root con todas las operaciones de gestión multimedia.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de fotos
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-CD-UC08-002: FotoVersion como Entity Separada para Preservación de Historial

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden querer reemplazar fotos manteniendo historial completo.
- **Decisión**: Modelar FotoVersion como entity separada con preservación de archivo y metadata.
- **Consecuencias**:
  - ✅ Historial completo de cambios
  - ✅ Posibilidad de restaurar versiones
  - ✅ Audit trail de cambios
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI para visualizar historial

### 19.3. ADR-CD-UC08-003: FotoMiniatura como Entity con CDN Integration

- **Estado**: ✅ Accepted
- **Contexto:** Las galerías de fotos necesitan cargar rápidamente múltiples imágenes.
- **Decisión**: Modelar FotoMiniatura como entity con integración CDN y generación automática de 3 tamaños.
- **Consecuencias**:
  - ✅ Carga rápida de galerías
  - ✅ Mejor experiencia de usuario
  - ✅ Menor uso de bandwidth
  - ⚠️ Overhead de procesamiento en subida
  - ⚠️ Storage adicional para miniaturas
  - ⚠️ Sincronización entre miniaturas y foto original

### 19.4. ADR-CD-UC08-004: ConsentimientoGeolocalizacion como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de GPS deben ser inmutables para compliance legal.
- **Decisión**: Modelar ConsentimientoGeolocalizacion como entity append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con GDPR Art. 25
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda

### 19.5. ADR-CD-UC08-005: FotoEliminada como Entity con Cuarentena

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos eliminadas pueden necesitar ser recuperadas o auditadas.
- **Decisión**: Modelar FotoEliminada como entity con cuarentena de 30 días antes de eliminación definitiva.
- **Consecuencias**:
  - ✅ Posibilidad de recuperación
  - ✅ Audit trail completo
  - ✅ Cumplimiento de requisitos legales
  - ⚠️ Storage adicional durante cuarentena
  - ⚠️ Complejidad de gestión de cuarentena
  - ⚠️ Necesita job de limpieza automática

### 19.6. ADR-CD-UC08-006: ArchivoFoto como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener información sensible que requiere protección especial.
- **Decisión**: Modelar ArchivoFoto como VO con cifrado AES-256-GCM y checksum SHA-256 para integridad.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Integridad verificada
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

### 19.7. ADR-CD-UC08-007: MetadataEXIF como VO Sanitizado

- **Estado**: ✅ Accepted
- **Contexto:** La metadata EXIF puede contener información sensible que debe sanitizarse.
- **Decisión**: Modelar MetadataEXIF como VO con flag de sanitización y método para eliminar datos sensibles.
- **Consecuencias**:
  - ✅ Protección de privacidad
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Reducción de storage
  - ⚠️ Pérdida de información potencialmente útil
  - ⚠️ Complejidad de sanitización
  - ⚠️ Necesita configuración de qué sanitizar

### 19.8. ADR-CD-UC08-008: HashPerceptual como VO para Detección de Duplicadas

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden subir accidentalmente fotos duplicadas o muy similares.
- **Decisión**: Modelar HashPerceptual como VO con métodos para comparación y detección de similitud.
- **Consecuencias**:
  - ✅ Detección de duplicadas incluso con pequeñas variaciones
  - ✅ Reducción de storage
  - ✅ Mejor experiencia de usuario
  - ⚠️ Overhead de cálculo de hash
  - ⚠️ Posibles falsos positivos/negativos
  - ⚠️ Requiere threshold configurable

### 19.9. ADR-CD-UC08-009: VisibilidadFoto como VO con Roles Permitidos

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden tener diferentes niveles de visibilidad (pública, privada, restringida).
- **Decisión**: Modelar VisibilidadFoto como VO con tipo y lista de roles permitidos.
- **Consecuencias**:
  - ✅ Control granular de visibilidad
  - ✅ Cumplimiento de GDPR Art. 25 (Privacy by Default)
  - ✅ Flexibilidad para diferentes escenarios
  - ⚠️ Complejidad de gestión de roles
  - ⚠️ Requiere validación de roles
  - ⚠️ Necesita UI clara para cambio de visibilidad

### 19.10. ADR-CD-UC08-010: AuditEntry como VO con Firma PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las operaciones deben ser auditables con validez legal de 20+ años.
- **Decisión**: Modelar AuditEntry como VO con firma PQC (Ed25519 + ML-DSA-65) y LTV Archive.
- **Consecuencias**:
  - ✅ Validez legal de 20+ años
  - ✅ Inmutabilidad garantizada
  - ✅ Cumplimiento de ISO 27001, SOC 2
  - ⚠️ Complejidad de PQC
  - ⚠️ Overhead de performance
  - ⚠️ Requiere TSA confiable

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-UC08-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-CD-UC08-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-CD-UC08-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-CD-UC08-004** | CDN no disponible durante generación de miniaturas | 3 | 4 | 12 | Circuit breaker + fallback a S3 directo | Integration Lead |
| **RISK-CD-UC08-005** | S3 no disponible durante almacenamiento | 2 | 5 | 10 | Circuit breaker + fallback a queue local | SRE Lead |
| **RISK-CD-UC08-006** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CD-UC08-007** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-CD-UC08-008** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-CD-UC08-009** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-CD-UC08-010** | Costos de storage/CDN exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-CD-UC08-011** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-CD-UC08-012** | Fotos de personas sin consentimiento | 3 | 4 | 12 | Face detection + aviso + consentimiento | DPO + UX Designer |
| **RISK-CD-UC08-013** | Cache stale en CDN | 3 | 3 | 9 | Invalidación rápida + monitoring | SRE Lead |
| **RISK-CD-UC08-014** | Versión anterior de foto no accesible | 2 | 3 | 6 | Testing de versionado + monitoring | QA Lead |
| **RISK-CD-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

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
| **TOTAL** | **10 semanas** | UC08 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD+Migration+Async+Rollback operations validadas (subir, consultar, listar, cambiar visibilidad, eliminar, versionar, agregar tag, ordenar)
- [ ] Validación regulatoria validada (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- [ ] Fallback graceful validado (3 fallbacks: S3 directo, queue local, validación manual)
- [ ] Resolución manual validada (duplicadas, inconsistencias)
- [ ] Versionado atómico validado
- [ ] Cifrado de fotos y GPS validado (AES-256-GCM)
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
| `01_Requirements_Specification.md` (UMA-08) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-08) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-08) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-08) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-08) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-08) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-08) | C4, event storming |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de clases |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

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
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Special categories of data (fotos, GPS) |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

### 22.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **IDE** | VS Code, WebStorm | Desarrollo |
| **Linter** | ESLint, Prettier | Code quality |
| **Testing** | Jest, Supertest, Playwright | Unit, integration, E2E |
| **Coverage** | Istanbul, Stryker | Coverage, mutation testing |
| **Static Analysis** | SonarQube, TypeScript compiler | Code quality |
| **DI Container** | InversifyJS, TSyringe | Dependency injection |
| **ORM** | Prisma, TypeORM, Sequelize | Object-relational mapping |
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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Final Class Design con ~90 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 20+ patrones de diseño aplicados, 10 ADRs, 15 riesgos, roadmap de implementación y referencias cruzadas completas |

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
- **Anexo Z:** EXIF 3.0 Specification
- **Anexo AA:** Lista de Formatos de Foto Soportados
- **Anexo AB:** Ejemplos de Metadata EXIF
- **Anexo AC:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo AD:** Configuración de CDN
- **Anexo AE:** Procedimiento de Sanitización de Metadata
- **Anexo AF:** Procedimiento de Versionado de Fotos
- **Anexo AG:** Procedimiento de Eliminación Segura
- **Anexo AH:** Procedimiento de Cambio de Visibilidad
- **Anexo AI:** Procedimiento de Consentimiento de Geolocalización
- **Anexo AJ:** Procedimiento de Detección de Duplicadas

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación de la gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-08. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y Senior Developers.</i>
</div>