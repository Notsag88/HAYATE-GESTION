# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, Legal Counsel, Compliance Officers, DPOs y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (`classDiagram` nativo)  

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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-09: Gestionar Nombres y Alias**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia), este UC introduce **nuevas capas de complejidad** específicas del proceso de gestión de identidad nominal:

- **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos
- **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO)
- **Verificación externa** de unicidad con APIs de Stud Books
- **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres, cifrada)
- **Autenticación fuerte** con MFA para cambios críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Fallback asíncrono** cuando APIs externas no responden
- **Integración bidireccional** con Stud Books oficiales
- **Prevención de fraude** mediante auditoría criptográfica
- **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para gestión de nombres y alias
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface)
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service, Specification)
4. **Aplicar principios SOLID** (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion)
5. **Aplicar patrones GRASP** (Information Expert, Creator, Controller, Low Coupling, High Cohesion)
6. **Documentar relaciones** entre clases (asociación, agregación, composición, dependencia, herencia)
7. **Especificar invariantes** y reglas de negocio en código
8. **Servir como blueprint** para la implementación
9. **Facilitar trazabilidad** desde requisitos hasta código
10. **Permitir testing** unitario y de integración
11. **Garantizar compliance regulatorio y ético** (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 5 y 16)
12. **Modelar validación multi-nivel** con reglas de nomenclatura
13. **Modelar sincronización asíncrona** con Stud Books
14. **Modelar prevención de fraude** con auditoría criptográfica

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Nombre (con gestión de identidad nominal)
- ✅ **4 Entities**: Nombre, Alias, HistorialNombre, SolicitudCambioNombre
- ✅ **10 Value Objects**: TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida
- ✅ **7 Enumerations**: TipoNombreEnum, EstadoNombreEnum, EstadoSolicitudEnum, TipoValidacionEnum, ResultadoValidacionEnum, TipoCambioEnum, FuenteValidacionEnum
- ✅ **6 Domain Events**: NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado
- ✅ **2 Repository Interfaces**: NombreRepository, SolicitudCambioRepository
- ✅ **18 Application Services**: Coordinators, Validators, Managers, Services
- ✅ **2 Factories**: NombreFactory, SolicitudCambioFactory
- ✅ **3 Specifications**: NombreValido, JustificacionSuficiente, UnicidadGlobal
- ✅ **6 DTOs**: SolicitudCambioCommand, NombreResponse, HistorialResponse, AliasResponse, SolicitudResponse, AuditTrailResponse
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, RegulatoryException, EthicsException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo
- ✅ **Código TypeScript** de ejemplo para cada clase clave con validaciones, invariantes y manejo de errores
- ✅ **Patrones de diseño** aplicados (Factory, Repository, Specification, Result, Event Sourcing, Strategy, Circuit Breaker, Optimistic Locking, Append-Only, Fallback, Bidirectional Integration, Reconciliation, Encryption, Blacklist Validation)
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
| `04_Initial_Domain_Model.md` (UMA-09) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-09) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-09) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-09) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-09) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 5 y 16) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC09 |
|--------|-------------------|
| **Aggregate Root** | Nombre (controla proceso de gestión de identidad nominal) |
| **Entity** | Alias, HistorialNombre, SolicitudCambioNombre |
| **Value Object** | TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida |
| **Domain Event** | NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado |
| **Repository** | NombreRepository, SolicitudCambioRepository (interfaces) |
| **Factory** | NombreFactory, SolicitudCambioFactory |
| **Service (Domain)** | NombreService, ValidacionService, HistorialService |
| **Service (Application)** | NombreCoordinator, ValidadorNombres, GestorListaNegra, GestorJustificaciones, GestorSolicitudes, GestorHistorial, GestorAlias, SincronizadorStudBook, AuditTrailManager, EventPublisher, SealingManager, MFAValidator, PermissionValidator, FallbackManager, JobScheduler, NotificationService, StudBookIntegration, ReconciliationService |
| **Specification** | NombreValido, JustificacionSuficiente, UnicidadGlobal |
| **Strategy** | Validadores específicos por Stud Book |
| **Circuit Breaker** | StudBookIntegration |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | HistorialNombre con triggers de prevención |
| **Fallback** | FallbackManager para sincronización con Stud Book |
| **Bidirectional Integration** | StudBookIntegration |
| **Reconciliation** | ReconciliationService para reconciliación periódica |
| **Encryption** | GestorJustificaciones con AES-256-GCM |
| **Blacklist Validation** | GestorListaNegra con lista configurable |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Nombre, Alias, VOs, Events |
| **Application** | Casos de uso, orquestación | NombreCoordinator, ValidadorNombres, GestorJustificaciones |
| **Infrastructure** | Persistencia, integración, criptografía | PostgreSQLRepository, StudBookClient, KIZUSHIClient |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (ValidadorNombres solo valida nombres, GestorListaNegra solo gestiona lista negra) |
| **Open/Closed** | Extensible por herencia (ValidadorNombres con estrategias por Stud Book), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los parsers implementan IValidador) |
| **Interface Segregation** | Interfaces pequeñas y específicas (INombreRepository, IValidadorNombres) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | Nombre conoce sus estados y transiciones |
| **Creator** | NombreFactory crea Nombre |
| **Controller** | NombreCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | NombreFactory.create(), SolicitudCambioFactory.create() |
| **Repository** | NombreRepository, SolicitudCambioRepository |
| **Specification** | NombreValido, JustificacionSuficiente, UnicidadGlobal |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validadores específicos por Stud Book |
| **Builder** | NombreBuilder, SolicitudBuilder |
| **Adapter** | Infrastructure adapters (StudBookClient, KIZUSHIClient) |
| **Chain of Responsibility** | Validation chain (Formato → ListaNegra → Prefijo → Justificación) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | StudBookIntegration |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | HistorialNombre con triggers de prevención |
| **Fallback** | FallbackManager para sincronización con Stud Book |
| **Reconciliation** | ReconciliationService para reconciliación periódica |
| **Encryption** | GestorJustificaciones con AES-256-GCM |
| **Blacklist Validation** | GestorListaNegra con lista configurable |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 22 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `TextoNombre.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en Nombre |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **Identity-Aware** | Procesos de identidad integrados | Nombre, Alias, HistorialNombre |
| **CD14** | **Validation-Aware** | Validaciones multi-nivel integradas | ValidadorNombres, GestorListaNegra |
| **CD15** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs | SincronizadorStudBook async |
| **CD16** | **Audit-Aware** | Auditoría inmutable integrada | AuditTrailManager con KIZUSHI |
| **CD17** | **Regulatory-Aware** | Cumplimiento con WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 | Validators específicos |
| **CD18** | **Privacy-Aware** | Protección de justificaciones | GestorJustificaciones con cifrado |
| **CD19** | **MFA-Aware** | Autenticación fuerte para cambios críticos | MFAValidator |
| **CD20** | **Graceful Fallback** | Resiliencia ante fallos externos | FallbackManager con Stud Book fallback |
| **CD21** | **Bidirectional Integration** | Integración con Stud Books | StudBookIntegration |
| **CD22** | **Reconciliation-Aware** | Reconciliación periódica | ReconciliationService |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Nombre` |
| **Entity** | Sustantivo singular | `Alias`, `HistorialNombre` |
| **Value Object** | Sustantivo singular | `TextoNombre`, `Justificacion` |
| **Domain Event** | Sustantivo + verbo en pasado | `NombreRegistrado` |
| **Repository** | Entidad + "Repository" | `NombreRepository` |
| **Factory** | Entidad + "Factory" | `NombreFactory` |
| **Service (App)** | Responsabilidad + "Service/Coordinator/Manager" | `GestorListaNegra`, `SincronizadorStudBook` |
| **Service (Domain)** | Entidad + "Service/Validator" | `NombreService`, `ValidacionService` |
| **Specification** | Concepto + "Specification" | `NombreValidoSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `SolicitudCambioCommand` |
| **Exception** | Concepto + "Exception" | `NombreInvalidoException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph InterfaceLayer["Interface Layer"]
        Controller["REST Controller\n(CRUD nombres)"]
        WebAdapter["WebForm Galeria Adapter"]
    end

    subgraph ApplicationLayer["Application Layer"]
        Coord["Nombre\nCoordinator"]
        ValNombres["Validador\nNombres"]
        GestorLN["Gestor\nLista Negra"]
        GestorJust["Gestor\nJustificaciones"]
        GestorSol["Gestor\nSolicitudes"]
        GestorHist["Gestor\nHistorial"]
        GestorAlias["Gestor\nAlias"]
        SyncSB["Sincronizador\nStud Book"]
        AuditMgr["Audit Trail\nManager"]
        EventPub["Event\nPublisher"]
        SealMgr["Sealing\nManager"]
        MFAVal["MFA\nValidator"]
        PermVal["Permission\nValidator"]
        FallbackMgr["Fallback\nManager"]
        JobSched["Job\nScheduler"]
        NotifSvc["Notification\nService"]
        SBInt["Stud Book\nIntegration"]
        Reconciliation["Reconciliation\nService"]
    end

    subgraph DomainLayer["Domain Layer"]
        Nombre["Nombre\n(Aggregate Root)"]
        Alias["Alias"]
        Historial["HistorialNombre"]
        Solicitud["SolicitudCambioNombre"]
        VOs["Value Objects\n(10 VOs)"]
        Events["Domain Events\n(6 Events)"]
        RepoPorts["Repository Ports\n(2 ports)"]
    end

    subgraph InfrastructureLayer["Infrastructure Layer"]
        PgRepo["PostgreSQLRepository\n(Adapter)"]
        KafkaPub["KafkaPublisher\n(Adapter)"]
        KizushiClient["KIZUSHIClient\n(Adapter)"]
        SHUGOClient["SHUGOClient\n(Adapter)"]
        HITOClient["HITOClient\n(Adapter)"]
        StudBookClient["StudBookClient\n(Adapter)"]
        ListaNegraAdapter["ListaNegraAdapter\n(Adapter)"]
    end

    Controller --> Coord
    WebAdapter --> Coord

    Coord --> ValNombres
    Coord --> GestorLN
    Coord --> GestorJust
    Coord --> GestorSol
    Coord --> GestorHist
    Coord --> GestorAlias
    Coord --> SyncSB
    Coord --> AuditMgr
    Coord --> EventPub
    Coord --> SealMgr
    Coord --> MFAVal
    Coord --> PermVal
    Coord --> FallbackMgr
    Coord --> JobSched
    Coord --> NotifSvc
    Coord --> SBInt
    Coord --> Reconciliation

    ValNombres --> ListaNegraAdapter
    GestorLN --> ListaNegraAdapter
    GestorJust --> KizushiClient
    SyncSB --> StudBookClient
    SBInt --> StudBookClient
    AuditMgr --> KizushiClient
    SealMgr --> KizushiClient
    MFAVal --> SHUGOClient
    PermVal --> SHUGOClient
    EventPub --> KafkaPub
    Coord --> RepoPorts

    PgRepo -.->|"implements"| RepoPorts
    KafkaPub -.->|"implements"| EventPub

    classDef interface fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef application fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef domain fill:#B2945B,stroke:#7A653D,color:#fff
    classDef infrastructure fill:#B25B68,stroke:#7A3D45,color:#fff

    class Controller,WebAdapter interface
    class Coord,ValNombres,GestorLN,GestorJust,GestorSol,GestorHist,GestorAlias,SyncSB,AuditMgr,EventPub,SealMgr,MFAVal,PermVal,FallbackMgr,JobSched,NotifSvc,SBInt,Reconciliation application
    class Nombre,Alias,Historial,Solicitud,VOs,Events,RepoPorts domain
    class PgRepo,KafkaPub,KizushiClient,SHUGOClient,HITOClient,StudBookClient,ListaNegraAdapter infrastructure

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

```mermaid
%%{init: {'theme': 'dark'}}%%
classDiagram
    class Nombre {
        <<Aggregate Root>>
        -UUID id
        -UUID equinoId
        -TextoNombre textoNombre
        -PrefijoCriadero? prefijoCriadero
        -ValidacionResultado validacionResultado
        -TipoNombreEnum tipoNombre
        -EstadoNombreEnum estado
        -boolean esPrincipal
        -UUID tenantId
        -integer version
        -DateTime createdAt
        -DateTime updatedAt
        -DateTime? deactivatedAt
        -Alias[] alias
        -HistorialNombre[] historial
        -SolicitudCambioNombre[] solicitudes
        -DomainEvent[] domainEvents
        +load(id, repo) Promise~Result~
        +registrarNombre(texto, tipo) Result~void~
        +solicitarCambio(nuevoTexto, justificacion) Result~SolicitudCambioNombre~
        +aprobarCambio(solicitudId) Result~void~
        +rechazarCambio(solicitudId, motivo) Result~void~
        +agregarAlias(texto) Result~void~
        +desactivarAlias(aliasId) Result~void~
        +establecerPrincipal() Result~void~
        +desactivar() Result~void~
        +reactivar() Result~void~
        +getEvents() DomainEvent[]
        +clearEvents() void
    }

    class Alias {
        <<Entity>>
        -UUID id
        -UUID nombreId
        -TextoNombre textoNombre
        -EstadoNombreEnum estado
        -UUID tenantId
        -DateTime createdAt
        -DateTime? deactivatedAt
        +crear(nombreId, texto) Result~Alias~
        +desactivar() Result~void~
    }

    class HistorialNombre {
        <<Entity>>
        -UUID id
        -UUID nombreId
        -UUID auditEntryId
        -TipoCambioEnum tipoCambio
        -string? nombreAnterior
        -string nombreNuevo
        -DateTime fechaCambio
        -DID actorDID
        -UUID tenantId
        +crear(nombreId, auditEntryId, tipoCambio, nombreAnterior, nombreNuevo, actorDID) Result~HistorialNombre~
    }

    class SolicitudCambioNombre {
        <<Entity>>
        -UUID id
        -UUID nombreId
        -UUID justificacionId
        -UUID validacionResultadoId
        -UUID? studBookRefId
        -EstadoSolicitudEnum estado
        -string nombreSolicitado
        -DateTime fechaSolicitud
        -DateTime? fechaResolucion
        -DID actorDID
        -UUID tenantId
        -integer version
        +crear(nombreId, justificacionId, validacionResultadoId, nombreSolicitado, actorDID) Result~SolicitudCambioNombre~
        +aprobar() Result~void~
        +rechazar(motivo) Result~void~
        +marcarPendienteValidacionExterna() Result~void~
    }

    class TextoNombre {
        <<Value Object>>
        -string texto
        -integer longitud
        -string checksum
        -boolean esOficial
        +crear(texto, esOficial) Result~TextoNombre~
        +validar() boolean
        +contienePalabraProhibida(listaNegra) boolean
        +esNumeroPuro() boolean
        +soloCaracteresPermitidos() boolean
    }

    class Justificacion {
        <<Value Object>>
        -string textoCifrado
        -integer longitud
        -string checksum
        +crear(texto) Result~Justificacion~
        +validarLongitud() boolean
        +descifrar(clave) Result~string~
    }

    class ValidacionResultado {
        <<Value Object>>
        -ResultadoValidacionEnum resultado
        -TipoValidacionEnum tipoValidacion
        -FuenteValidacionEnum fuenteValidacion
        -JSONB detalles
        +crear(resultado, tipo, fuente, detalles) Result~ValidacionResultado~
        +esValido() boolean
        +esPendiente() boolean
    }

    class ListaNegra {
        <<Value Object>>
        -string palabra
        -string categoria
        -boolean activa
        -DateTime fechaActualizacion
        +crear(palabra, categoria) Result~ListaNegra~
        +desactivar() Result~void~
    }

    class PrefijoCriadero {
        <<Value Object>>
        -string prefijo
        -string criaderoNombre
        -UUID criaderoId
        +crear(prefijo, criaderoNombre, criaderoId) Result~PrefijoCriadero~
        +validar() boolean
    }

    class ReglasNomenclatura {
        <<Value Object>>
        -string studBook
        -integer longitudMinima
        -integer longitudMaxima
        -string caracteresPermitidos
        -JSONB palabrasReservadas
        +crear(studBook, longitudMinima, longitudMaxima, caracteresPermitidos, palabrasReservadas) Result~ReglasNomenclatura~
        +validar(texto) Result~ValidacionResultado~
    }

    class AnioNacimiento {
        <<Value Object>>
        -integer anio
        +crear(anio) Result~AnioNacimiento~
        +validar() boolean
    }

    class StudBookRef {
        <<Value Object>>
        -string studBookId
        -string referenciaExterna
        -string estadoSincronizacion
        -DateTime? fechaSincronizacion
        +crear(studBookId, referenciaExterna) Result~StudBookRef~
        +marcarSincronizado() Result~void~
        +marcarPendiente() Result~void~
        +marcarFallido() Result~void~
    }

    class AuditEntry {
        <<Value Object>>
        -DID actorDID
        -string accion
        -string recurso
        -DateTime fecha
        -FirmaHibrida firmaPQC
        -string ltvArchiveRef
        +crear(actorDID, accion, recurso) Result~AuditEntry~
        +sellar(firma, ltvRef) Result~void~
    }

    class FirmaHibrida {
        <<Value Object>>
        -string clasica
        -string pqc
        -DateTime timestamp
        -string ltvArchiveRef
        +crear(clasica, pqc, timestamp, ltvRef) Result~FirmaHibrida~
        +valida() boolean
    }

    class NombreRegistrado {
        <<Domain Event>>
        +UUID nombreId
        +UUID equinoId
        +TextoNombre texto
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class AliasRegistrado {
        <<Domain Event>>
        +UUID aliasId
        +UUID nombreId
        +TextoNombre texto
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class SolicitudCambioCreada {
        <<Domain Event>>
        +UUID solicitudId
        +UUID nombreId
        +string nombreSolicitado
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class SolicitudAprobada {
        <<Domain Event>>
        +UUID solicitudId
        +UUID nombreId
        +string nombreNuevo
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class SolicitudRechazada {
        <<Domain Event>>
        +UUID solicitudId
        +UUID nombreId
        +string motivo
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class NombrePrincipalCambiado {
        <<Domain Event>>
        +UUID nombreId
        +UUID equinoId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class NombreRepository {
        <<Port>>
        +save(nombre) Promise~Result~
        +findById(id) Promise~Result~
        +findByEquinoId(equinoId) Promise~Result~
        +findByTexto(texto, tenantId) Promise~Result~
        +findActivosByEquinoId(equinoId) Promise~Result~
    }

    class SolicitudCambioRepository {
        <<Port>>
        +save(solicitud) Promise~Result~
        +findById(id) Promise~Result~
        +findByNombreId(nombreId) Promise~Result~
        +findPendientes() Promise~Result~
        +findPendientesValidacionExterna() Promise~Result~
    }

    Nombre "1" *-- "0..*" Alias
    Nombre "1" *-- "0..*" HistorialNombre
    Nombre "1" *-- "0..*" SolicitudCambioNombre
    Nombre "1" -- "1" TextoNombre
    Nombre "0..1" -- "0..1" PrefijoCriadero
    Nombre "1" -- "1" ValidacionResultado
    Alias "1" -- "1" TextoNombre
    HistorialNombre "1" -- "1" AuditEntry
    SolicitudCambioNombre "1" -- "1" Justificacion
    SolicitudCambioNombre "1" -- "1" ValidacionResultado
    SolicitudCambioNombre "0..1" -- "0..1" StudBookRef
    AuditEntry "1" -- "1" FirmaHibrida
    TextoNombre "0..*" -- "0..*" ListaNegra
    ValidacionResultado "0..*" -- "0..*" ReglasNomenclatura

    Nombre ..> NombreRegistrado
    Nombre ..> AliasRegistrado
    Nombre ..> SolicitudCambioCreada
    Nombre ..> SolicitudAprobada
    Nombre ..> SolicitudRechazada
    Nombre ..> NombrePrincipalCambiado

    note for Nombre "Aggregate Root:\n- Controla gestion de identidad nominal\n- Valida formato y lista negra\n- Emite eventos\n- Firma con PQC + LTV\n- Integra con Stud Books\n- Maneja versionado\n- Procesa asincronamente"
    note for SolicitudCambioNombre "Solicitud de Cambio:\n- Justificacion cifrada\n- Validacion multi-nivel\n- Sincronizacion con Stud Book\n- Estados: Pendiente, Aprobado, Rechazado, PendienteValidacionExterna"
    note for HistorialNombre "Historial Inmutable:\n- Append-only\n- Audit trail completo\n- Firmas PQC + LTV\n- Validez legal 20+ anos"
    note for GestorJustificaciones "Cifrado AES-256-GCM\nGDPR Art. 5 y 16 compliant"
    note for GestorListaNegra "Lista configurable\nActualizacion periodica"
    note for SincronizadorStudBook "Circuit breaker\nFallback asincrono\nReconciliacion periodica"
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Nombre |
| **Domain** | Entity | 4 | Nombre, Alias, HistorialNombre, SolicitudCambioNombre |
| **Domain** | Value Object | 10 | TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida |
| **Domain** | Domain Event | 6 | NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado |
| **Domain** | Repository Port | 2 | NombreRepository, SolicitudCambioRepository |
| **Application** | Coordinator | 1 | NombreCoordinator |
| **Application** | Validators | 4 | ValidadorNombres, GestorListaNegra, GestorJustificaciones, MFAValidator |
| **Application** | Managers | 8 | GestorSolicitudes, GestorHistorial, GestorAlias, AuditTrailManager, SealingManager, FallbackManager, JobScheduler, StudBookIntegration |
| **Application** | Services | 4 | SincronizadorStudBook, EventPublisher, NotificationService, ReconciliationService |
| **Application** | Permission | 1 | PermissionValidator |
| **Application** | Factories | 2 | NombreFactory, SolicitudCambioFactory |
| **Application** | Specifications | 3 | NombreValido, JustificacionSuficiente, UnicidadGlobal |
| **Application** | DTOs | 6 | SolicitudCambioCommand, NombreResponse, HistorialResponse, AliasResponse, SolicitudResponse, AuditTrailResponse |
| **Interface** | Controller | 1 | NombreController |
| **Interface** | DTOs | 3 | SolicitudCambioDTO, CambiarNombreDTO, AliasDTO |
| **Infrastructure** | Repository Adapters | 2 | PostgreSQLNombreRepository, PostgreSQLSolicitudCambioRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 7 | StudBookClient, KIZUSHIClient, SHUGOClient, HITOClient, ListaNegraAdapter, JobSchedulerAdapter, NotificationAdapter |
| **TOTAL** | — | **~70** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Nombre (con gestión de identidad nominal)

```typescript
// domain/entities/nombre.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { TextoNombre } from '../value-objects/texto-nombre.vo';
import { Justificacion } from '../value-objects/justificacion.vo';
import { ValidacionResultado } from '../value-objects/validacion-resultado.vo';
import { PrefijoCriadero } from '../value-objects/prefijo-criadero.vo';
import { TipoNombreEnum } from '../value-objects/tipo-nombre.enum';
import { EstadoNombreEnum } from '../value-objects/estado-nombre.enum';
import { Alias } from './alias.entity';
import { HistorialNombre } from './historial-nombre.entity';
import { SolicitudCambioNombre } from './solicitud-cambio-nombre.entity';
import { NombreRegistrado } from '../events/nombre-registrado.event';
import { AliasRegistrado } from '../events/alias-registrado.event';
import { SolicitudCambioCreada } from '../events/solicitud-cambio-creada.event';
import { SolicitudAprobada } from '../events/solicitud-aprobada.event';
import { SolicitudRechazada } from '../events/solicitud-rechazada.event';
import { NombrePrincipalCambiado } from '../events/nombre-principal-cambiado.event';

export class Nombre extends AggregateRoot {
  private constructor(props: NombreProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: NombreRepository): Promise<Result<Nombre, Error>> {
    const nombreResult = await repo.findById(id);
    if (nombreResult.isFailure) return Result.fail(nombreResult.error);
    
    const nombre = nombreResult.value;
    
    // INV-UC09-011: Tenant isolation
    // (Se valida a nivel de aplicación)
    
    return Result.ok(nombre);
  }
  
  public registrarNombre(texto: TextoNombre, tipo: TipoNombreEnum): Result<void, Error> {
    // INV-UC09-001: Texto válido
    if (!texto.validar()) {
      return Result.fail(new TextoInvalidoError(texto.texto));
    }
    
    // INV-UC09-002: Longitud correcta
    if (texto.longitud < 2 || texto.longitud > 50) {
      return Result.fail(new LongitudInvalidaError(texto.longitud));
    }
    
    // INV-UC09-003: Caracteres permitidos
    if (!texto.soloCaracteresPermitidos()) {
      return Result.fail(new CaracteresInvalidosError());
    }
    
    // INV-UC09-004: No es número puro
    if (texto.esNumeroPuro()) {
      return Result.fail(new NumeroPuroError());
    }
    
    // Cambiar estado
    this.estado = EstadoNombreEnum.Activo;
    this.version += 1;
    this.updatedAt = new Date();
    
    // Emitir evento
    this.addEvent(new NombreRegistrado({
      nombreId: this.id,
      equinoId: this.equinoId,
      texto: this.textoNombre,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public solicitarCambio(nuevoTexto: TextoNombre, justificacion: Justificacion): Result<SolicitudCambioNombre, Error> {
    if (this.estado !== EstadoNombreEnum.Activo) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoNombreEnum.Activo));
    }
    
    // INV-UC09-005: No contiene palabra prohibida
    if (nuevoTexto.contienePalabraProhibida(this.listaNegra)) {
      return Result.fail(new PalabraProhibidaError());
    }
    
    // INV-UC09-006: Prefijo válido
    if (this.prefijoCriadero && !this.prefijoCriadero.validar()) {
      return Result.fail(new PrefijoInvalidoError());
    }
    
    // Crear solicitud
    const solicitud = SolicitudCambioNombre.crear(
      this.id,
      justificacion.id,
      this.validacionResultado.id,
      nuevoTexto.texto,
      this.actorDID
    );
    if (solicitud.isFailure) return Result.fail(solicitud.error);
    
    this.solicitudes.push(solicitud.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new SolicitudCambioCreada({
      solicitudId: solicitud.value.id,
      nombreId: this.id,
      nombreSolicitado: nuevoTexto.texto,
      timestamp: new Date(),
    }));
    
    return Result.ok(solicitud.value);
  }
  
  public aprobarCambio(solicitudId: UUID): Result<void, Error> {
    const solicitud = this.solicitudes.find(s => s.id === solicitudId);
    if (!solicitud) {
      return Result.fail(new SolicitudNoEncontradaError(solicitudId));
    }
    
    if (solicitud.estado !== EstadoSolicitudEnum.Pendiente) {
      return Result.fail(new EstadoSolicitudInvalidoError(solicitud.estado));
    }
    
    solicitud.aprobar();
    this.textoNombre = new TextoNombre(solicitud.nombreSolicitado, this.textoNombre.esOficial);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new SolicitudAprobada({
      solicitudId: solicitud.id,
      nombreId: this.id,
      nombreNuevo: solicitud.nombreSolicitado,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public rechazarCambio(solicitudId: UUID, motivo: string): Result<void, Error> {
    const solicitud = this.solicitudes.find(s => s.id === solicitudId);
    if (!solicitud) {
      return Result.fail(new SolicitudNoEncontradaError(solicitudId));
    }
    
    if (solicitud.estado !== EstadoSolicitudEnum.Pendiente) {
      return Result.fail(new EstadoSolicitudInvalidoError(solicitud.estado));
    }
    
    solicitud.rechazar(motivo);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new SolicitudRechazada({
      solicitudId: solicitud.id,
      nombreId: this.id,
      motivo,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public agregarAlias(texto: TextoNombre): Result<void, Error> {
    if (this.estado !== EstadoNombreEnum.Activo) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoNombreEnum.Activo));
    }
    
    // INV-UC09-013: Alias límite
    const aliasActivos = this.alias.filter(a => a.estado === EstadoNombreEnum.Activo);
    if (aliasActivos.length >= 5) {
      return Result.fail(new LimiteAliasExcedidoError());
    }
    
    // INV-UC09-014: Alias únicos
    if (this.alias.some(a => a.textoNombre.texto === texto.texto)) {
      return Result.fail(new AliasDuplicadoError(texto.texto));
    }
    
    const alias = Alias.crear(this.id, texto);
    if (alias.isFailure) return Result.fail(alias.error);
    
    this.alias.push(alias.value);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new AliasRegistrado({
      aliasId: alias.value.id,
      nombreId: this.id,
      texto: texto,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public desactivarAlias(aliasId: UUID): Result<void, Error> {
    const alias = this.alias.find(a => a.id === aliasId);
    if (!alias) {
      return Result.fail(new AliasNoEncontradoError(aliasId));
    }
    
    if (alias.estado !== EstadoNombreEnum.Activo) {
      return Result.fail(new EstadoAliasInvalidoError(alias.estado));
    }
    
    alias.desactivar();
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public establecerPrincipal(): Result<void, Error> {
    if (this.estado !== EstadoNombreEnum.Activo) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoNombreEnum.Activo));
    }
    
    // INV-UC09-015: Nombre principal único
    // (Se valida a nivel de repositorio con constraint UNIQUE)
    
    this.esPrincipal = true;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new NombrePrincipalCambiado({
      nombreId: this.id,
      equinoId: this.equinoId,
      timestamp: new Date(),
    }));
    
    return Result.ok(undefined);
  }
  
  public desactivar(): Result<void, Error> {
    if (this.estado === EstadoNombreEnum.Desactivado) {
      return Result.fail(new EstadoInvalidoError(this.estado, 'no Desactivado'));
    }
    
    this.estado = EstadoNombreEnum.Desactivado;
    this.deactivatedAt = new Date();
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  public reactivar(): Result<void, Error> {
    if (this.estado !== EstadoNombreEnum.Desactivado) {
      return Result.fail(new EstadoInvalidoError(this.estado, EstadoNombreEnum.Desactivado));
    }
    
    this.estado = EstadoNombreEnum.Activo;
    this.deactivatedAt = null;
    this.version += 1;
    this.updatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-UC09-001: Texto válido
    if (!this.textoNombre.validar()) {
      throw new InvarianteVioladoError(`Texto invalido: ${this.textoNombre.texto}`);
    }
    
    // INV-UC09-002: Longitud correcta
    if (this.textoNombre.longitud < 2 || this.textoNombre.longitud > 50) {
      throw new InvarianteVioladoError(`Longitud fuera de rango: ${this.textoNombre.longitud}`);
    }
    
    // INV-UC09-003: Caracteres permitidos
    if (!this.textoNombre.soloCaracteresPermitidos()) {
      throw new InvarianteVioladoError('Caracteres no permitidos en el nombre');
    }
    
    // INV-UC09-004: No es número puro
    if (this.textoNombre.esNumeroPuro()) {
      throw new InvarianteVioladoError('El nombre no puede ser solo números');
    }
    
    // INV-UC09-006: Prefijo válido
    if (this.prefijoCriadero && !this.prefijoCriadero.validar()) {
      throw new InvarianteVioladoError('Prefijo de criadero inválido');
    }
    
    // INV-UC09-011: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
    
    // INV-UC09-012: Equino válido
    if (!this.equinoId) {
      throw new InvarianteVioladoError(`equinoId es obligatorio`);
    }
    
    // INV-UC09-013: Alias límite
    const aliasActivos = this.alias.filter(a => a.estado === EstadoNombreEnum.Activo);
    if (aliasActivos.length > 5) {
      throw new InvarianteVioladoError('Máximo 5 alias activos permitidos');
    }
    
    // INV-UC09-014: Alias únicos
    const textos = this.alias.map(a => a.textoNombre.texto);
    const unicos = new Set(textos);
    if (unicos.size !== textos.length) {
      throw new InvarianteVioladoError('Los alias deben ser únicos por tenant');
    }
    
    // INV-UC09-015: Nombre principal único
    // (Se valida a nivel de repositorio con constraint UNIQUE)
  }
}
```

### 6.2. Entity: Alias

```typescript
// domain/entities/alias.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TextoNombre } from '../value-objects/texto-nombre.vo';
import { EstadoNombreEnum } from '../value-objects/estado-nombre.enum';

export class Alias extends Entity {
  private constructor(props: AliasProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nombreId: UUID,
    texto: TextoNombre
  ): Result<Alias, Error> {
    // INV-ALIAS-001: Texto válido
    if (!texto.validar()) {
      return Result.fail(new TextoInvalidoError(texto.texto));
    }
    
    // INV-ALIAS-002: Longitud correcta
    if (texto.longitud < 2 || texto.longitud > 50) {
      return Result.fail(new LongitudInvalidaError(texto.longitud));
    }
    
    const alias = new Alias({
      id: uuidv4(),
      nombreId,
      textoNombre: texto,
      estado: EstadoNombreEnum.Activo,
      tenantId: uuidv4(),
      createdAt: new Date(),
      deactivatedAt: null,
    });
    
    return Result.ok(alias);
  }
  
  public desactivar(): Result<void, Error> {
    // INV-ALIAS-004: Fecha desactivación consistente
    if (this.estado !== EstadoNombreEnum.Activo) {
      return Result.fail(new EstadoAliasInvalidoError(this.estado));
    }
    
    this.estado = EstadoNombreEnum.Desactivado;
    this.deactivatedAt = new Date();
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-ALIAS-001: Texto válido
    if (!this.textoNombre.validar()) {
      throw new InvarianteVioladoError(`Texto invalido: ${this.textoNombre.texto}`);
    }
    
    // INV-ALIAS-002: Longitud correcta
    if (this.textoNombre.longitud < 2 || this.textoNombre.longitud > 50) {
      throw new InvarianteVioladoError(`Longitud fuera de rango: ${this.textoNombre.longitud}`);
    }
    
    // INV-ALIAS-003: Unicidad en tenant
    // (Se valida a nivel de repositorio)
    
    // INV-ALIAS-004: Fecha desactivación consistente
    if (this.deactivatedAt && this.deactivatedAt < this.createdAt) {
      throw new InvarianteVioladoError('Fecha de desactivación debe ser >= fecha de creación');
    }
  }
}
```

### 6.3. Entity: HistorialNombre (Append-Only)

```typescript
// domain/entities/historial-nombre.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoCambioEnum } from '../value-objects/tipo-cambio.enum';

export class HistorialNombre extends Entity {
  private constructor(props: HistorialNombreProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nombreId: UUID,
    auditEntryId: UUID,
    tipoCambio: TipoCambioEnum,
    nombreAnterior: string | null,
    nombreNuevo: string,
    actorDID: DID
  ): Result<HistorialNombre, Error> {
    // INV-HIST-002: Nombre nuevo no vacío
    if (!nombreNuevo || nombreNuevo.length === 0) {
      return Result.fail(new NombreNuevoVacioError());
    }
    
    // INV-HIST-004: Actor DID válido
    if (!actorDID.startsWith('did:hayate:')) {
      return Result.fail(new ActorDIDInvalidoError(actorDID));
    }
    
    const historial = new HistorialNombre({
      id: uuidv4(),
      nombreId,
      auditEntryId,
      tipoCambio,
      nombreAnterior,
      nombreNuevo,
      fechaCambio: new Date(),
      actorDID,
      tenantId: uuidv4(),
    });
    
    return Result.ok(historial);
  }
  
  private validateInvariants(): void {
    // INV-HIST-001: Append-only
    // (Se valida a nivel de base de datos con triggers)
    
    // INV-HIST-002: Nombre nuevo no vacío
    if (!this.nombreNuevo || this.nombreNuevo.length === 0) {
      throw new InvarianteVioladoError('Nombre nuevo es obligatorio');
    }
    
    // INV-HIST-003: Fecha válida
    if (this.fechaCambio > new Date()) {
      throw new InvarianteVioladoError('Fecha de cambio no puede ser futura');
    }
    
    // INV-HIST-004: Actor DID válido
    if (!this.actorDID.startsWith('did:hayate:')) {
      throw new InvarianteVioladoError(`Actor DID invalido: ${this.actorDID}`);
    }
    
    // INV-HIST-005: Audit entry vinculado
    if (!this.auditEntryId) {
      throw new InvarianteVioladoError('Audit entry es obligatorio');
    }
  }
}

// Nota: Esta entidad es append-only. Los triggers de BD previenen UPDATE y DELETE.
```

### 6.4. Entity: SolicitudCambioNombre

```typescript
// domain/entities/solicitud-cambio-nombre.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { EstadoSolicitudEnum } from '../value-objects/estado-solicitud.enum';

export class SolicitudCambioNombre extends Entity {
  private constructor(props: SolicitudCambioNombreProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nombreId: UUID,
    justificacionId: UUID,
    validacionResultadoId: UUID,
    nombreSolicitado: string,
    actorDID: DID
  ): Result<SolicitudCambioNombre, Error> {
    // INV-SOL-001: Justificación obligatoria
    if (!justificacionId) {
      return Result.fail(new JustificacionObligatoriaError());
    }
    
    // INV-SOL-002: Nombre solicitado no vacío
    if (!nombreSolicitado || nombreSolicitado.length === 0) {
      return Result.fail(new NombreSolicitadoVacioError());
    }
    
    // INV-SOL-007: Actor DID válido
    if (!actorDID.startsWith('did:hayate:')) {
      return Result.fail(new ActorDIDInvalidoError(actorDID));
    }
    
    const solicitud = new SolicitudCambioNombre({
      id: uuidv4(),
      nombreId,
      justificacionId,
      validacionResultadoId,
      studBookRefId: null,
      estado: EstadoSolicitudEnum.Pendiente,
      nombreSolicitado,
      fechaSolicitud: new Date(),
      fechaResolucion: null,
      actorDID,
      tenantId: uuidv4(),
      version: 1,
    });
    
    return Result.ok(solicitud);
  }
  
  public aprobar(): Result<void, Error> {
    // INV-SOL-005: Estado aprobado implica fecha
    if (this.estado !== EstadoSolicitudEnum.Pendiente) {
      return Result.fail(new EstadoSolicitudInvalidoError(this.estado));
    }
    
    this.estado = EstadoSolicitudEnum.Aprobado;
    this.fechaResolucion = new Date();
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public rechazar(motivo: string): Result<void, Error> {
    // INV-SOL-006: Estado rechazado implica fecha
    if (this.estado !== EstadoSolicitudEnum.Pendiente) {
      return Result.fail(new EstadoSolicitudInvalidoError(this.estado));
    }
    
    if (!motivo || motivo.length === 0) {
      return Result.fail(new MotivoRechazoObligatorioError());
    }
    
    this.estado = EstadoSolicitudEnum.Rechazado;
    this.fechaResolucion = new Date();
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  public marcarPendienteValidacionExterna(): Result<void, Error> {
    if (this.estado !== EstadoSolicitudEnum.Pendiente) {
      return Result.fail(new EstadoSolicitudInvalidoError(this.estado));
    }
    
    this.estado = EstadoSolicitudEnum.PendienteValidacionExterna;
    this.version += 1;
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-SOL-001: Justificación obligatoria
    if (!this.justificacionId) {
      throw new InvarianteVioladoError('Justificación es obligatoria');
    }
    
    // INV-SOL-002: Nombre solicitado no vacío
    if (!this.nombreSolicitado || this.nombreSolicitado.length === 0) {
      throw new InvarianteVioladoError('Nombre solicitado es obligatorio');
    }
    
    // INV-SOL-003: Fecha solicitud válida
    if (this.fechaSolicitud > new Date()) {
      throw new InvarianteVioladoError('Fecha de solicitud no puede ser futura');
    }
    
    // INV-SOL-004: Fecha resolución consistente
    if (this.fechaResolucion && this.fechaResolucion < this.fechaSolicitud) {
      throw new InvarianteVioladoError('Fecha de resolución debe ser >= fecha de solicitud');
    }
    
    // INV-SOL-005: Estado aprobado implica fecha
    if (this.estado === EstadoSolicitudEnum.Aprobado && !this.fechaResolucion) {
      throw new InvarianteVioladoError('Solicitud aprobada debe tener fecha de resolución');
    }
    
    // INV-SOL-006: Estado rechazado implica fecha
    if (this.estado === EstadoSolicitudEnum.Rechazado && !this.fechaResolucion) {
      throw new InvarianteVioladoError('Solicitud rechazada debe tener fecha de resolución');
    }
    
    // INV-SOL-007: Actor DID válido
    if (!this.actorDID.startsWith('did:hayate:')) {
      throw new InvarianteVioladoError(`Actor DID invalido: ${this.actorDID}`);
    }
  }
}
```

### 6.5. Value Objects Clave

#### **TextoNombre**

```typescript
// domain/value-objects/texto-nombre.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { ListaNegra } from './lista-negra.vo';

export class TextoNombre extends ValueObject<TextoNombreProps> {
  private constructor(props: TextoNombreProps) {
    super(props);
  }
  
  public static crear(
    texto: string,
    esOficial: boolean
  ): Result<TextoNombre, Error> {
    // Validar texto
    if (!texto || texto.length === 0) {
      return Result.fail(new TextoVacioError());
    }
    
    if (texto.length > 50) {
      return Result.fail(new TextoMuyLargoError(texto.length));
    }
    
    if (texto.length < 2) {
      return Result.fail(new TextoMuyCortoError(texto.length));
    }
    
    // Calcular checksum
    const checksum = crypto.createHash('sha256').update(texto).digest('hex');
    
    return Result.ok(new TextoNombre({
      texto,
      longitud: texto.length,
      checksum,
      esOficial,
    }));
  }
  
  public validar(): boolean {
    return this.props.texto.length > 0 &&
           this.props.texto.length <= 50 &&
           this.props.texto.length >= 2 &&
           this.props.checksum.length === 64;
  }
  
  public contienePalabraProhibida(listaNegra: ListaNegra[]): boolean {
    const textoLower = this.props.texto.toLowerCase();
    return listaNegra.some(p => 
      p.activa && textoLower.includes(p.palabra.toLowerCase())
    );
  }
  
  public esNumeroPuro(): boolean {
    return /^\d+$/.test(this.props.texto);
  }
  
  public soloCaracteresPermitidos(): boolean {
    return /^[A-Za-z0-9\s-]+$/.test(this.props.texto);
  }
  
  public equals(other: TextoNombre): boolean {
    return this.props.checksum === other.props.checksum;
  }
}
```

#### **Justificacion**

```typescript
// domain/value-objects/justificacion.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class Justificacion extends ValueObject<JustificacionProps> {
  private constructor(props: JustificacionProps) {
    super(props);
  }
  
  public static async crear(
    texto: string
  ): Promise<Result<Justificacion, Error>> {
    // Validar longitud
    if (texto.length < 50) {
      return Result.fail(new JustificacionCortaError(texto.length));
    }
    
    if (texto.length > 1000) {
      return Result.fail(new JustificacionMuyLargaError(texto.length));
    }
    
    // Calcular checksum
    const checksum = crypto.createHash('sha256').update(texto).digest('hex');
    
    // Cifrar texto con AES-256-GCM
    const textoCifrado = await encryptWithAES256GCM(
      texto,
      process.env.JUSTIFICACION_ENCRYPTION_KEY
    );
    
    return Result.ok(new Justificacion({
      textoCifrado,
      longitud: texto.length,
      checksum,
    }));
  }
  
  public validarLongitud(): boolean {
    return this.props.longitud >= 50 && this.props.longitud <= 1000;
  }
  
  public async descifrar(clave: string): Promise<Result<string, Error>> {
    try {
      const texto = await decryptWithAES256GCM(this.props.textoCifrado, clave);
      return Result.ok(texto);
    } catch (error) {
      return Result.fail(new DescifradoError(error));
    }
  }
  
  public equals(other: Justificacion): boolean {
    return this.props.checksum === other.props.checksum;
  }
}
```

#### **ValidacionResultado**

```typescript
// domain/value-objects/validacion-resultado.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { ResultadoValidacionEnum } from './resultado-validacion.enum';
import { TipoValidacionEnum } from './tipo-validacion.enum';
import { FuenteValidacionEnum } from './fuente-validacion.enum';

export class ValidacionResultado extends ValueObject<ValidacionResultadoProps> {
  private constructor(props: ValidacionResultadoProps) {
    super(props);
  }
  
  public static crear(
    resultado: ResultadoValidacionEnum,
    tipoValidacion: TipoValidacionEnum,
    fuenteValidacion: FuenteValidacionEnum,
    detalles: JSONB
  ): Result<ValidacionResultado, Error> {
    return Result.ok(new ValidacionResultado({
      resultado,
      tipoValidacion,
      fuenteValidacion,
      detalles,
    }));
  }
  
  public esValido(): boolean {
    return this.props.resultado === ResultadoValidacionEnum.Valido;
  }
  
  public esPendiente(): boolean {
    return this.props.resultado === ResultadoValidacionEnum.Pendiente;
  }
  
  public equals(other: ValidacionResultado): boolean {
    return this.props.resultado === other.props.resultado &&
           this.props.tipoValidacion === other.props.tipoValidacion &&
           this.props.fuenteValidacion === other.props.fuenteValidacion &&
           JSON.stringify(this.props.detalles) === JSON.stringify(other.props.detalles);
  }
}
```

#### **ListaNegra**

```typescript
// domain/value-objects/lista-negra.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class ListaNegra extends ValueObject<ListaNegraProps> {
  private constructor(props: ListaNegraProps) {
    super(props);
  }
  
  public static crear(
    palabra: string,
    categoria: string
  ): Result<ListaNegra, Error> {
    if (!palabra || palabra.length === 0) {
      return Result.fail(new PalabraVaciaError());
    }
    
    if (!categoria || categoria.length === 0) {
      return Result.fail(new CategoriaVaciaError());
    }
    
    return Result.ok(new ListaNegra({
      palabra,
      categoria,
      activa: true,
      fechaActualizacion: new Date(),
    }));
  }
  
  public desactivar(): Result<void, Error> {
    this.props.activa = false;
    this.props.fechaActualizacion = new Date();
    
    return Result.ok(undefined);
  }
  
  public equals(other: ListaNegra): boolean {
    return this.props.palabra === other.props.palabra &&
           this.props.categoria === other.props.categoria;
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
      'NombreRegistrado',
      'AliasRegistrado',
      'SolicitudCambioCreada',
      'SolicitudAprobada',
      'SolicitudRechazada',
      'NombrePrincipalCambiado',
      'AliasDesactivado',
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

### 6.6. Domain Events

```typescript
// domain/events/nombre-registrado.event.ts
import { DomainEvent } from '../base/domain-event';
import { TextoNombre } from '../value-objects/texto-nombre.vo';

export class NombreRegistrado extends DomainEvent {
  constructor(
    public readonly nombreId: UUID,
    public readonly equinoId: UUID,
    public readonly texto: TextoNombre,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nombre.registrado',
      source: `/uma/nombres`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        nombreId: this.nombreId,
        equinoId: this.equinoId,
        texto: {
          texto: this.texto.texto,
          longitud: this.texto.longitud,
          checksum: this.texto.checksum,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/solicitud-cambio-creada.event.ts
export class SolicitudCambioCreada extends DomainEvent {
  constructor(
    public readonly solicitudId: UUID,
    public readonly nombreId: UUID,
    public readonly nombreSolicitado: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.solicitud.cambio.creada',
      source: `/uma/nombres`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        solicitudId: this.solicitudId,
        nombreId: this.nombreId,
        nombreSolicitado: this.nombreSolicitado,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/solicitud-aprobada.event.ts
export class SolicitudAprobada extends DomainEvent {
  constructor(
    public readonly solicitudId: UUID,
    public readonly nombreId: UUID,
    public readonly nombreNuevo: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.solicitud.aprobada',
      source: `/uma/nombres`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        solicitudId: this.solicitudId,
        nombreId: this.nombreId,
        nombreNuevo: this.nombreNuevo,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/solicitud-rechazada.event.ts
export class SolicitudRechazada extends DomainEvent {
  constructor(
    public readonly solicitudId: UUID,
    public readonly nombreId: UUID,
    public readonly motivo: string,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.solicitud.rechazada',
      source: `/uma/nombres`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        solicitudId: this.solicitudId,
        nombreId: this.nombreId,
        motivo: this.motivo,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/alias-registrado.event.ts
export class AliasRegistrado extends DomainEvent {
  constructor(
    public readonly aliasId: UUID,
    public readonly nombreId: UUID,
    public readonly texto: TextoNombre,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.alias.registrado',
      source: `/uma/nombres`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        aliasId: this.aliasId,
        nombreId: this.nombreId,
        texto: {
          texto: this.texto.texto,
          longitud: this.texto.longitud,
          checksum: this.texto.checksum,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/nombre-principal-cambiado.event.ts
export class NombrePrincipalCambiado extends DomainEvent {
  constructor(
    public readonly nombreId: UUID,
    public readonly equinoId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.nombre.principal.cambiado',
      source: `/uma/nombres`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        nombreId: this.nombreId,
        equinoId: this.equinoId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.7. Repository Ports

```typescript
// domain/ports/nombre-repository.port.ts
export interface NombreRepository {
  save(nombre: Nombre, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Nombre, Error>>;
  findByEquinoId(equinoId: UUID): Promise<Result<Nombre[], Error>>;
  findByTexto(texto: string, tenantId: UUID): Promise<Result<Nombre, Error>>;
  findActivosByEquinoId(equinoId: UUID): Promise<Result<Nombre[], Error>>;
  getVersion(id: UUID): Promise<Result<number, Error>>;
}

// domain/ports/solicitud-cambio-repository.port.ts
export interface SolicitudCambioRepository {
  save(solicitud: SolicitudCambioNombre, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<SolicitudCambioNombre, Error>>;
  findByNombreId(nombreId: UUID): Promise<Result<SolicitudCambioNombre[], Error>>;
  findPendientes(): Promise<Result<SolicitudCambioNombre[], Error>>;
  findPendientesValidacionExterna(): Promise<Result<SolicitudCambioNombre[], Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. NombreCoordinator (Orchestrator)

```typescript
// application/services/nombre-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { Nombre } from '../../domain/entities/nombre.entity';
import { Alias } from '../../domain/entities/alias.entity';
import { HistorialNombre } from '../../domain/entities/historial-nombre.entity';
import { SolicitudCambioNombre } from '../../domain/entities/solicitud-cambio-nombre.entity';
import { TextoNombre } from '../../domain/value-objects/texto-nombre.vo';
import { Justificacion } from '../../domain/value-objects/justificacion.vo';
import { ValidacionResultado } from '../../domain/value-objects/validacion-resultado.vo';
import { SolicitudCambioCommand } from '../dtos/solicitud-cambio.command';
import { NombreResponse } from '../dtos/nombre-response.dto';
import { HistorialResponse } from '../dtos/historial-response.dto';
import { AliasResponse } from '../dtos/alias-response.dto';
import { SolicitudResponse } from '../dtos/solicitud-response.dto';

export class NombreCoordinator {
  constructor(
    private readonly nombreRepo: NombreRepository,
    private readonly solicitudRepo: SolicitudCambioRepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly valNombres: ValidadorNombres,
    private readonly gestorLN: GestorListaNegra,
    private readonly gestorJust: GestorJustificaciones,
    private readonly gestorSol: GestorSolicitudes,
    private readonly gestorHist: GestorHistorial,
    private readonly gestorAlias: GestorAlias,
    private readonly sincronizador: SincronizadorStudBook,
    private readonly auditMgr: AuditTrailManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly mfaVal: MFAValidator,
    private readonly permVal: PermissionValidator,
    private readonly fallbackMgr: FallbackManager,
    private readonly jobSched: JobScheduler,
    private readonly notifSvc: NotificationService,
    private readonly sbInt: StudBookIntegration,
    private readonly reconciliation: ReconciliationService,
    private readonly uow: UnitOfWork
  ) {}
  
  public async registrarNombre(
    command: RegistrarNombreCommand,
    actor: ActorContext
  ): Promise<Result<NombreResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:nombre:create'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Validar relación actor-equino
      const relationResult = await this.gestorAlias.validateRelation(
        actor.did,
        command.equinoId
      );
      if (relationResult.isFailure) return Result.fail(relationResult.error);
      
      // 4. Crear texto del nombre
      const textoResult = TextoNombre.crear(command.texto, command.esOficial);
      if (textoResult.isFailure) return Result.fail(textoResult.error);
      const texto = textoResult.value;
      
      // 5. Validar formato
      const formatoResult = await this.valNombres.validarFormato(texto);
      if (formatoResult.isFailure) return Result.fail(formatoResult.error);
      
      // 6. Validar lista negra
      const listaNegraResult = await this.gestorLN.obtenerListaNegra();
      if (listaNegraResult.isFailure) return Result.fail(listaNegraResult.error);
      
      const blacklistResult = this.valNombres.validarListaNegra(texto, listaNegraResult.value);
      if (blacklistResult.isFailure) return Result.fail(blacklistResult.error);
      
      // 7. Validar prefijo (si aplica)
      if (command.prefijoCriadero) {
        const prefijoResult = this.valNombres.validarPrefijo(texto, command.prefijoCriadero);
        if (prefijoResult.isFailure) return Result.fail(prefijoResult.error);
      }
      
      // 8. Validar unicidad local
      const unicidadLocalResult = await this.valNombres.validarUnicidadLocal(texto, actor.tenantId);
      if (unicidadLocalResult.isFailure) return Result.fail(unicidadLocalResult.error);
      
      // 9. Validar unicidad global (si es oficial)
      let validacionGlobal: ValidacionResultado | null = null;
      if (command.esOficial) {
        const anioResult = AnioNacimiento.crear(command.anioNacimiento);
        if (anioResult.isFailure) return Result.fail(anioResult.error);
        
        const unicidadGlobalResult = await this.sincronizador.verificarDisponibilidad(texto, anioResult.value);
        if (unicidadGlobalResult.isFailure) return Result.fail(unicidadGlobalResult.error);
        validacionGlobal = unicidadGlobalResult.value;
      }
      
      // 10. Crear nombre
      const nombreResult = Nombre.crear(
        texto,
        command.tipo,
        command.equinoId,
        actor
      );
      if (nombreResult.isFailure) return Result.fail(nombreResult.error);
      const nombre = nombreResult.value;
      
      // 11. Registrar nombre
      const registrarResult = nombre.registrarNombre(texto, command.tipo);
      if (registrarResult.isFailure) return Result.fail(registrarResult.error);
      
      // 12. Persistir nombre
      await this.nombreRepo.save(nombre, tx);
      
      // 13. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'NombreRegistrado',
        nombre.id
      );
      
      // 14. Emitir eventos
      const eventos = nombre.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 15. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 16. Notificar a Stud Book (si es oficial)
      if (command.esOficial) {
        await this.sbInt.notifyNombreRegistrado(nombre);
      }
      
      // 17. Notificar al actor
      await this.notifSvc.notifyActor(nombre);
      
      // 18. Construir respuesta
      const response: NombreResponse = {
        id: nombre.id,
        equinoId: nombre.equinoId,
        texto: {
          texto: nombre.textoNombre.texto,
          longitud: nombre.textoNombre.longitud,
          checksum: nombre.textoNombre.checksum,
        },
        tipo: nombre.tipoNombre,
        estado: nombre.estado,
        esPrincipal: nombre.esPrincipal,
        audit_trail_ref: nombre.auditEntry.firmaPQC.ltvArchiveRef,
      };
      
      return Result.ok(response);
    });
  }
  
  public async solicitarCambio(
    command: SolicitudCambioCommand,
    actor: ActorContext
  ): Promise<Result<SolicitudResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación con MFA
      const mfaResult = await this.mfaVal.validateMFA(actor.token, actor.mfaCode);
      if (mfaResult.isFailure) return Result.fail(mfaResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        mfaResult.value,
        'uma:nombre:update'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Cargar nombre
      const nombreResult = await this.nombreRepo.findById(command.nombreId);
      if (nombreResult.isFailure) return Result.fail(nombreResult.error);
      const nombre = nombreResult.value;
      
      // 4. Crear nuevo texto
      const textoResult = TextoNombre.crear(command.nuevoTexto, true);
      if (textoResult.isFailure) return Result.fail(textoResult.error);
      const texto = textoResult.value;
      
      // 5. Validar formato
      const formatoResult = await this.valNombres.validarFormato(texto);
      if (formatoResult.isFailure) return Result.fail(formatoResult.error);
      
      // 6. Validar lista negra
      const listaNegraResult = await this.gestorLN.obtenerListaNegra();
      if (listaNegraResult.isFailure) return Result.fail(listaNegraResult.error);
      
      const blacklistResult = this.valNombres.validarListaNegra(texto, listaNegraResult.value);
      if (blacklistResult.isFailure) return Result.fail(blacklistResult.error);
      
      // 7. Validar justificación
      const justificacionResult = await this.gestorJust.validarJustificacion(command.justificacion);
      if (justificacionResult.isFailure) return Result.fail(justificacionResult.error);
      
      // 8. Cifrar justificación
      const cifrarResult = await this.gestorJust.cifrarJustificacion(command.justificacion);
      if (cifrarResult.isFailure) return Result.fail(cifrarResult.error);
      const justificacion = cifrarResult.value;
      
      // 9. Validar unicidad local
      const unicacidadLocalResult = await this.valNombres.validarUnicidadLocal(texto, actor.tenantId);
      if (unicacidadLocalResult.isFailure) return Result.fail(unicacidadLocalResult.error);
      
      // 10. Verificar disponibilidad en Stud Book
      const anioResult = AnioNacimiento.crear(command.anioNacimiento);
      if (anioResult.isFailure) return Result.fail(anioResult.error);
      
      const disponibilidadResult = await this.sincronizador.verificarDisponibilidad(texto, anioResult.value);
      if (disponibilidadResult.isFailure) {
        // Fallback asíncrono
        const fallbackResult = await this.fallbackMgr.handleStudBookFallback(command);
        if (fallbackResult.isFailure) return Result.fail(fallbackResult.error);
      }
      
      // 11. Solicitar cambio
      const solicitudResult = nombre.solicitarCambio(texto, justificacion);
      if (solicitudResult.isFailure) return Result.fail(solicitudResult.error);
      const solicitud = solicitudResult.value;
      
      // 12. Persistir solicitud
      await this.solicitudRepo.save(solicitud, tx);
      
      // 13. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'SolicitudCambioCreada',
        solicitud.id
      );
      
      // 14. Emitir eventos
      const eventos = nombre.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 15. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 16. Sincronizar con Stud Book
      await this.sbInt.sincronizarCambio(solicitud);
      
      // 17. Notificar al actor
      await this.notifSvc.notifyActor(solicitud);
      
      // 18. Construir respuesta
      const response: SolicitudResponse = {
        id: solicitud.id,
        nombreId: solicitud.nombreId,
        estado: solicitud.estado,
        nombreSolicitado: solicitud.nombreSolicitado,
        fechaSolicitud: solicitud.fechaSolicitud,
        audit_trail_ref: solicitud.auditEntry.firmaPQC.ltvArchiveRef,
      };
      
      return Result.ok(response);
    });
  }
  
  public async consultarHistorial(
    nombreId: UUID,
    actor: ActorContext
  ): Promise<Result<HistorialResponse, Error>> {
    // 1. Validar autenticación
    const authResult = await this.authVal.validateToken(actor.token);
    if (authResult.isFailure) return Result.fail(authResult.error);
    
    // 2. Validar autorización
    const authzResult = await this.authzVal.checkPermission(
      authResult.value,
      'uma:nombre:read'
    );
    if (authzResult.isFailure) return Result.fail(authzResult.error);
    
    // 3. Cargar nombre
    const nombreResult = await this.nombreRepo.findById(nombreId);
    if (nombreResult.isFailure) return Result.fail(nombreResult.error);
    const nombre = nombreResult.value;
    
    // 4. Obtener historial
    const historial = nombre.historial;
    
    // 5. Verificar firmas PQC
    for (const entry of historial) {
      const firmaResult = await this.sealMgr.verificarFirma(entry.auditEntry.firmaPQC);
      if (firmaResult.isFailure) return Result.fail(firmaResult.error);
    }
    
    // 6. Construir respuesta
    const response: HistorialResponse = {
      nombreId: nombre.id,
      historial: historial.map(h => ({
        id: h.id,
        tipoCambio: h.tipoCambio,
        nombreAnterior: h.nombreAnterior,
        nombreNuevo: h.nombreNuevo,
        fechaCambio: h.fechaCambio,
        actorDID: h.actorDID,
        firmaPQC: h.auditEntry.firmaPQC,
      })),
      total: historial.length,
    };
    
    return Result.ok(response);
  }
  
  public async agregarAlias(
    command: AliasCommand,
    actor: ActorContext
  ): Promise<Result<AliasResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:alias:create'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Cargar nombre
      const nombreResult = await this.nombreRepo.findById(command.nombreId);
      if (nombreResult.isFailure) return Result.fail(nombreResult.error);
      const nombre = nombreResult.value;
      
      // 4. Crear texto del alias
      const textoResult = TextoNombre.crear(command.texto, false);
      if (textoResult.isFailure) return Result.fail(textoResult.error);
      const texto = textoResult.value;
      
      // 5. Validar formato
      const formatoResult = await this.valNombres.validarFormato(texto);
      if (formatoResult.isFailure) return Result.fail(formatoResult.error);
      
      // 6. Validar lista negra
      const listaNegraResult = await this.gestorLN.obtenerListaNegra();
      if (listaNegraResult.isFailure) return Result.fail(listaNegraResult.error);
      
      const blacklistResult = this.valNombres.validarListaNegra(texto, listaNegraResult.value);
      if (blacklistResult.isFailure) return Result.fail(blacklistResult.error);
      
      // 7. Validar unicidad local
      const unicacidadLocalResult = await this.valNombres.validarUnicidadLocal(texto, actor.tenantId);
      if (unicacidadLocalResult.isFailure) return Result.fail(unicacidadLocalResult.error);
      
      // 8. Agregar alias
      const agregarResult = nombre.agregarAlias(texto);
      if (agregarResult.isFailure) return Result.fail(agregarResult.error);
      
      // 9. Persistir cambios
      await this.nombreRepo.save(nombre, tx);
      
      // 10. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'AliasRegistrado',
        nombre.alias[nombre.alias.length - 1].id
      );
      
      // 11. Emitir eventos
      const eventos = nombre.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 12. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 13. Construir respuesta
      const alias = nombre.alias[nombre.alias.length - 1];
      const response: AliasResponse = {
        id: alias.id,
        nombreId: alias.nombreId,
        texto: {
          texto: alias.textoNombre.texto,
          longitud: alias.textoNombre.longitud,
          checksum: alias.textoNombre.checksum,
        },
        estado: alias.estado,
      };
      
      return Result.ok(response);
    });
  }
  
  public async desactivarAlias(
    aliasId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:alias:deactivate'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Cargar alias
      const aliasResult = await this.gestorAlias.findById(aliasId);
      if (aliasResult.isFailure) return Result.fail(aliasResult.error);
      const alias = aliasResult.value;
      
      // 4. Cargar nombre
      const nombreResult = await this.nombreRepo.findById(alias.nombreId);
      if (nombreResult.isFailure) return Result.fail(nombreResult.error);
      const nombre = nombreResult.value;
      
      // 5. Desactivar alias
      const desactivarResult = nombre.desactivarAlias(aliasId);
      if (desactivarResult.isFailure) return Result.fail(desactivarResult.error);
      
      // 6. Persistir cambios
      await this.nombreRepo.save(nombre, tx);
      
      // 7. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'AliasDesactivado',
        aliasId
      );
      
      // 8. Emitir eventos
      const eventos = nombre.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 9. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      return Result.ok(undefined);
    });
  }
  
  public async establecerPrincipal(
    nombreId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:nombre:setPrincipal'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Cargar nombre
      const nombreResult = await this.nombreRepo.findById(nombreId);
      if (nombreResult.isFailure) return Result.fail(nombreResult.error);
      const nombre = nombreResult.value;
      
      // 4. Establecer como principal
      const establecerResult = nombre.establecerPrincipal();
      if (establecerResult.isFailure) return Result.fail(establecerResult.error);
      
      // 5. Desactivar otros nombres principales del equino
      const otrosNombres = await this.nombreRepo.findActivosByEquinoId(nombre.equinoId);
      if (otrosNombres.isFailure) return Result.fail(otrosNombres.error);
      
      for (const otro of otrosNombres.value) {
        if (otro.id !== nombre.id && otro.esPrincipal) {
          otro.esPrincipal = false;
          await this.nombreRepo.save(otro, tx);
        }
      }
      
      // 6. Persistir cambios
      await this.nombreRepo.save(nombre, tx);
      
      // 7. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'NombrePrincipalCambiado',
        nombreId
      );
      
      // 8. Emitir eventos
      const eventos = nombre.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 9. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      return Result.ok(undefined);
    });
  }
}
```

### 7.2. ValidadorNombres

```typescript
// application/services/validador-nombres.service.ts
import { Result } from '../../domain/base/result';
import { TextoNombre } from '../../domain/value-objects/texto-nombre.vo';
import { ValidacionResultado } from '../../domain/value-objects/validacion-resultado.vo';
import { ListaNegra } from '../../domain/value-objects/lista-negra.vo';
import { ReglasNomenclatura } from '../../domain/value-objects/reglas-nomenclatura.vo';
import { ResultadoValidacionEnum } from '../../domain/value-objects/resultado-validacion.enum';
import { TipoValidacionEnum } from '../../domain/value-objects/tipo-validacion.enum';
import { FuenteValidacionEnum } from '../../domain/value-objects/fuente-validacion.enum';

export class ValidadorNombres {
  constructor(
    private readonly nombreRepo: NombreRepository,
    private readonly reglasRepo: ReglasNomenclaturaRepository,
    private readonly auditLogger: AuditLogger
  ) {}

  public async validarFormato(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>> {
    // 1. Validar longitud
    if (texto.longitud < 2 || texto.longitud > 50) {
      return Result.fail(new LongitudInvalidaError(texto.longitud));
    }
    
    // 2. Validar caracteres
    if (!texto.soloCaracteresPermitidos()) {
      return Result.fail(new CaracteresInvalidosError());
    }
    
    // 3. Validar no número puro
    if (texto.esNumeroPuro()) {
      return Result.fail(new NumeroPuroError());
    }
    
    // 4. Crear resultado de validación
    const resultado = ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Formato,
      FuenteValidacionEnum.Local,
      { texto: texto.texto }
    );
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    // 5. Loggear en audit trail
    await this.auditLogger.log({
      type: 'FormatoValidado',
      texto: texto.texto,
      timestamp: new Date(),
    });
    
    return Result.ok(resultado.value);
  }
  
  public validarListaNegra(texto: TextoNombre, listaNegra: ListaNegra[]): Result<ValidacionResultado, Error> {
    // 1. Validar contra lista negra
    if (texto.contienePalabraProhibida(listaNegra)) {
      return Result.fail(new PalabraProhibidaError());
    }
    
    // 2. Crear resultado de validación
    const resultado = ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.ListaNegra,
      FuenteValidacionEnum.Local,
      { texto: texto.texto }
    );
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    return Result.ok(resultado.value);
  }
  
  public async validarPrefijo(texto: TextoNombre, prefijo: string): Promise<Result<ValidacionResultado, Error>> {
    // 1. Obtener reglas de nomenclatura
    const reglasResult = await this.reglasRepo.findByStudBook('WAHO');
    if (reglasResult.isFailure) return Result.fail(reglasResult.error);
    const reglas = reglasResult.value;
    
    // 2. Validar prefijo
    const prefijoValido = texto.texto.startsWith(prefijo + ' ');
    if (!prefijoValido) {
      return Result.fail(new PrefijoInvalidoError(prefijo));
    }
    
    // 3. Crear resultado de validación
    const resultado = ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Prefijo,
      FuenteValidacionEnum.Local,
      { texto: texto.texto, prefijo }
    );
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    return Result.ok(resultado.value);
  }
  
  public async validarUnicidadLocal(texto: TextoNombre, tenantId: UUID): Promise<Result<ValidacionResultado, Error>> {
    // 1. Buscar nombre existente
    const existenteResult = await this.nombreRepo.findByTexto(texto.texto, tenantId);
    
    if (existenteResult.isSuccess) {
      return Result.fail(new NombreDuplicadoError(texto.texto));
    }
    
    // 2. Crear resultado de validación
    const resultado = ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.UnicidadLocal,
      FuenteValidacionEnum.Local,
      { texto: texto.texto, tenantId }
    );
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    return Result.ok(resultado.value);
  }
}
```

### 7.3. GestorListaNegra

```typescript
// application/services/gestor-lista-negra.service.ts
import { Result } from '../../domain/base/result';
import { ListaNegra } from '../../domain/value-objects/lista-negra.vo';

export class GestorListaNegra {
  private listaNegraCache: ListaNegra[] = [];
  private cacheTTL: number = 3600000; // 1 hora
  private lastUpdate: number = 0;
  
  constructor(
    private readonly listaNegraRepo: ListaNegraRepository,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async obtenerListaNegra(): Promise<Result<ListaNegra[], Error>> {
    // 1. Verificar cache
    if (this.listaNegraCache.length > 0 && Date.now() - this.lastUpdate < this.cacheTTL) {
      return Result.ok(this.listaNegraCache);
    }
    
    // 2. Cargar desde repositorio
    const listaResult = await this.listaNegraRepo.findAllActivas();
    if (listaResult.isFailure) return Result.fail(listaResult.error);
    
    // 3. Actualizar cache
    this.listaNegraCache = listaResult.value;
    this.lastUpdate = Date.now();
    
    return Result.ok(this.listaNegraCache);
  }
  
  public async agregarPalabra(palabra: string, categoria: string): Promise<Result<ListaNegra, Error>> {
    // 1. Crear palabra
    const palabraResult = ListaNegra.crear(palabra, categoria);
    if (palabraResult.isFailure) return Result.fail(palabraResult.error);
    
    // 2. Guardar en repositorio
    await this.listaNegraRepo.save(palabraResult.value);
    
    // 3. Invalidar cache
    this.listaNegraCache = [];
    
    // 4. Loggear en audit trail
    await this.auditLogger.log({
      type: 'PalabraAgregada',
      palabra,
      categoria,
      timestamp: new Date(),
    });
    
    return Result.ok(palabraResult.value);
  }
  
  public async desactivarPalabra(palabraId: UUID): Promise<Result<void, Error>> {
    // 1. Cargar palabra
    const palabraResult = await this.listaNegraRepo.findById(palabraId);
    if (palabraResult.isFailure) return Result.fail(palabraResult.error);
    
    // 2. Desactivar
    const desactivarResult = palabraResult.value.desactivar();
    if (desactivarResult.isFailure) return Result.fail(desactivarResult.error);
    
    // 3. Guardar cambios
    await this.listaNegraRepo.save(palabraResult.value);
    
    // 4. Invalidar cache
    this.listaNegraCache = [];
    
    // 5. Loggear en audit trail
    await this.auditLogger.log({
      type: '
      type: 'PalabraDes
      type: 'PalabraDesactivada',
      palabraId,
      timestamp: new Date(),
    });
    
    return Result.ok(undefined);
  }
}
```

### 7.4. GestorJustificaciones

```typescript
// application/services/gestor-justificaciones.service.ts
import { Result } from '../../domain/base/result';
import { Justificacion } from '../../domain/value-objects/justificacion.vo';

export class GestorJustificaciones {
  constructor(
    private readonly kmsClient: KMSClient,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async validarJustificacion(texto: string): Promise<Result<boolean, Error>> {
    // 1. Validar longitud
    if (texto.length < 50) {
      return Result.fail(new JustificacionCortaError(texto.length));
    }
    
    if (texto.length > 1000) {
      return Result.fail(new JustificacionMuyLargaError(texto.length));
    }
    
    // 2. Validar contenido (no solo espacios)
    if (texto.trim().length === 0) {
      return Result.fail(new JustificacionVaciaError());
    }
    
    return Result.ok(true);
  }
  
  public async cifrarJustificacion(texto: string): Promise<Result<Justificacion, Error>> {
    try {
      // 1. Obtener clave de cifrado
      const keyResult = await this.kmsClient.getEncryptionKey();
      if (keyResult.isFailure) return Result.fail(keyResult.error);
      const key = keyResult.value;
      
      // 2. Crear justificación (cifra automáticamente)
      const justificacionResult = await Justificacion.crear(texto);
      if (justificacionResult.isFailure) return Result.fail(justificacionResult.error);
      
      // 3. Loggear en audit trail
      await this.auditLogger.log({
        type: 'JustificacionCifrada',
        longitud: texto.length,
        timestamp: new Date(),
      });
      
      return Result.ok(justificacionResult.value);
    } catch (error) {
      return Result.fail(new CifradoError(error));
    }
  }
  
  public async descifrarJustificacion(justificacion: Justificacion): Promise<Result<string, Error>> {
    try {
      // 1. Obtener clave de descifrado
      const keyResult = await this.kmsClient.getDecryptionKey();
      if (keyResult.isFailure) return Result.fail(keyResult.error);
      const key = keyResult.value;
      
      // 2. Descifrar justificación
      const textoResult = await justificacion.descifrar(key);
      if (textoResult.isFailure) return Result.fail(textoResult.error);
      
      return Result.ok(textoResult.value);
    } catch (error) {
      return Result.fail(new DescifradoError(error));
    }
  }
}
```

### 7.5. SincronizadorStudBook

```typescript
// application/services/sincronizador-stud-book.service.ts
import { Result } from '../../domain/base/result';
import { TextoNombre } from '../../domain/value-objects/texto-nombre.vo';
import { AnioNacimiento } from '../../domain/value-objects/anio-nacimiento.vo';
import { ValidacionResultado } from '../../domain/value-objects/validacion-resultado.vo';
import { SolicitudCambioNombre } from '../../domain/entities/solicitud-cambio-nombre.entity';
import { StudBookClient } from '../../infrastructure/clients/stud-book.client';
import { FallbackManager } from './fallback-manager.service';
import { JobScheduler } from './job-scheduler.service';

export class SincronizadorStudBook {
  constructor(
    private readonly studBookClient: StudBookClient,
    private readonly fallbackMgr: FallbackManager,
    private readonly jobSched: JobScheduler,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async verificarDisponibilidad(
    texto: TextoNombre,
    anio: AnioNacimiento
  ): Promise<Result<ValidacionResultado, Error>> {
    try {
      // 1. Intentar verificar con Stud Book
      const result = await this.studBookClient.verificarDisponibilidad(texto.texto, anio.anio);
      
      if (result.isFailure) {
        // 2. Fallback asíncrono
        return this.fallbackMgr.handleStudBookFallback(texto, anio);
      }
      
      // 3. Crear resultado de validación
      const validacionResult = ValidacionResultado.crear(
        result.value.disponible ? ResultadoValidacionEnum.Valido : ResultadoValidacionEnum.Invalido,
        TipoValidacionEnum.UnicidadGlobal,
        FuenteValidacionEnum.StudBook,
        { texto: texto.texto, anio: anio.anio, disponible: result.value.disponible }
      );
      if (validacionResult.isFailure) return Result.fail(validacionResult.error);
      
      // 4. Loggear en audit trail
      await this.auditLogger.log({
        type: 'DisponibilidadVerificada',
        texto: texto.texto,
        anio: anio.anio,
        disponible: result.value.disponible,
        timestamp: new Date(),
      });
      
      return Result.ok(validacionResult.value);
    } catch (error) {
      // 5. Fallback asíncrono
      return this.fallbackMgr.handleStudBookFallback(texto, anio);
    }
  }
  
  public async sincronizarCambio(
    solicitud: SolicitudCambioNombre
  ): Promise<Result<void, Error>> {
    try {
      // 1. Intentar sincronizar con Stud Book
      const result = await this.studBookClient.sincronizarCambio(solicitud);
      
      if (result.isFailure) {
        // 2. Fallback asíncrono
        return this.fallbackMgr.handleStudBookFallback(solicitud);
      }
      
      // 3. Marcar como sincronizado
      solicitud.studBookRef.marcarSincronizado();
      
      // 4. Loggear en audit trail
      await this.auditLogger.log({
        type: 'CambioSincronizado',
        solicitudId: solicitud.id,
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      // 5. Fallback asíncrono
      return this.fallbackMgr.handleStudBookFallback(solicitud);
    }
  }
}
```

### 7.6. FallbackManager

```typescript
// application/services/fallback-manager.service.ts
import { Result } from '../../domain/base/result';
import { TextoNombre } from '../../domain/value-objects/texto-nombre.vo';
import { AnioNacimiento } from '../../domain/value-objects/anio-nacimiento.vo';
import { ValidacionResultado } from '../../domain/value-objects/validacion-resultado.vo';
import { SolicitudCambioNombre } from '../../domain/entities/solicitud-cambio-nombre.entity';
import { JobScheduler } from './job-scheduler.service';
import { AuditLogger } from './audit-logger.service';

export class FallbackManager {
  constructor(
    private readonly jobSched: JobScheduler,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async handleStudBookFallback(
    texto: TextoNombre,
    anio: AnioNacimiento
  ): Promise<Result<ValidacionResultado, Error>> {
    // 1. Marcar como pendiente de validación externa
    const validacionResult = ValidacionResultado.crear(
      ResultadoValidacionEnum.Pendiente,
      TipoValidacionEnum.UnicidadGlobal,
      FuenteValidacionEnum.StudBook,
      { texto: texto.texto, anio: anio.anio, pendiente: true }
    );
    if (validacionResult.isFailure) return Result.fail(validacionResult.error);
    
    // 2. Programar job de reintento
    await this.jobSched.scheduleRetryJob(
      'verificar-disponibilidad-stud-book',
      { texto: texto.texto, anio: anio.anio },
      60000 // 1 minuto
    );
    
    // 3. Loggear en audit trail
    await this.auditLogger.log({
      type: 'FallbackStudBookActivado',
      texto: texto.texto,
      anio: anio.anio,
      timestamp: new Date(),
    });
    
    return Result.ok(validacionResult.value);
  }
  
  public async handleStudBookFallback(
    solicitud: SolicitudCambioNombre
  ): Promise<Result<void, Error>> {
    // 1. Marcar solicitud como pendiente de validación externa
    const marcarResult = solicitud.marcarPendienteValidacionExterna();
    if (marcarResult.isFailure) return Result.fail(marcarResult.error);
    
    // 2. Programar job de reintento
    await this.jobSched.scheduleRetryJob(
      'sincronizar-cambio-stud-book',
      { solicitudId: solicitud.id },
      60000 // 1 minuto
    );
    
    // 3. Loggear en audit trail
    await this.auditLogger.log({
      type: 'FallbackStudBookActivado',
      solicitudId: solicitud.id,
      timestamp: new Date(),
    });
    
    return Result.ok(undefined);
  }
}
```

### 7.7. Specifications

```typescript
// application/specifications/nombre-valido.specification.ts
export class NombreValidoSpecification {
  public isSatisfiedBy(nombre: Nombre): boolean {
    return nombre.textoNombre.validar() &&
           nombre.textoNombre.longitud >= 2 &&
           nombre.textoNombre.longitud <= 50 &&
           nombre.textoNombre.soloCaracteresPermitidos() &&
           !nombre.textoNombre.esNumeroPuro() &&
           nombre.tenantId !== null &&
           nombre.equinoId !== null;
  }
}

// application/specifications/justificacion-suficiente.specification.ts
export class JustificacionSuficienteSpecification {
  public isSatisfiedBy(justificacion: Justificacion): boolean {
    return justificacion.validarLongitud() &&
           justificacion.longitud >= 50 &&
           justificacion.longitud <= 1000;
  }
}

// application/specifications/unicidad-global.specification.ts
export class UnicidadGlobalSpecification {
  public isSatisfiedBy(texto: TextoNombre, anio: AnioNacimiento, studBookRef: StudBookRef): boolean {
    return studBookRef.estadoSincronizacion === 'Sincronizado' &&
           studBookRef.referenciaExterna !== null;
  }
}
```

### 7.8. DTOs

```typescript
// application/dtos/solicitud-cambio.command.ts
export class SolicitudCambioCommand {
  constructor(
    public readonly nombreId: UUID,
    public readonly nuevoTexto: string,
    public readonly justificacion: string,
    public readonly anioNacimiento: number
  ) {}
  
  public static fromDTO(dto: SolicitudCambioDTO): SolicitudCambioCommand {
    return new SolicitudCambioCommand(
      dto.nombre_id,
      dto.nuevo_texto,
      dto.justificacion,
      dto.anio_nacimiento
    );
  }
}

// application/dtos/nombre-response.dto.ts
export class NombreResponse {
  constructor(
    public readonly id: UUID,
    public readonly equinoId: UUID,
    public readonly texto: {
      texto: string;
      longitud: number;
      checksum: string;
    },
    public readonly tipo: TipoNombreEnum,
    public readonly estado: EstadoNombreEnum,
    public readonly esPrincipal: boolean,
    public readonly audit_trail_ref: string
  ) {}
  
  public static fromEntity(nombre: Nombre): NombreResponse {
    return new NombreResponse(
      nombre.id,
      nombre.equinoId,
      {
        texto: nombre.textoNombre.texto,
        longitud: nombre.textoNombre.longitud,
        checksum: nombre.textoNombre.checksum,
      },
      nombre.tipoNombre,
      nombre.estado,
      nombre.esPrincipal,
      nombre.auditEntry.firmaPQC.ltvArchiveRef
    );
  }
}

// application/dtos/historial-response.dto.ts
export class HistorialResponse {
  constructor(
    public readonly nombreId: UUID,
    public readonly historial: Array<{
      id: UUID;
      tipoCambio: TipoCambioEnum;
      nombreAnterior: string | null;
      nombreNuevo: string;
      fechaCambio: DateTime;
      actorDID: DID;
      firmaPQC: FirmaHibrida;
    }>,
    public readonly total: number
  ) {}
}

// application/dtos/alias-response.dto.ts
export class AliasResponse {
  constructor(
    public readonly id: UUID,
    public readonly nombreId: UUID,
    public readonly texto: {
      texto: string;
      longitud: number;
      checksum: string;
    },
    public readonly estado: EstadoNombreEnum
  ) {}
  
  public static fromEntity(alias: Alias): AliasResponse {
    return new AliasResponse(
      alias.id,
      alias.nombreId,
      {
        texto: alias.textoNombre.texto,
        longitud: alias.textoNombre.longitud,
        checksum: alias.textoNombre.checksum,
      },
      alias.estado
    );
  }
}

// application/dtos/solicitud-response.dto.ts
export class SolicitudResponse {
  constructor(
    public readonly id: UUID,
    public readonly nombreId: UUID,
    public readonly estado: EstadoSolicitudEnum,
    public readonly nombreSolicitado: string,
    public readonly fechaSolicitud: DateTime,
    public readonly audit_trail_ref: string
  ) {}
  
  public static fromEntity(solicitud: SolicitudCambioNombre): SolicitudResponse {
    return new SolicitudResponse(
      solicitud.id,
      solicitud.nombreId,
      solicitud.estado,
      solicitud.nombreSolicitado,
      solicitud.fechaSolicitud,
      solicitud.auditEntry.firmaPQC.ltvArchiveRef
    );
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-nombre.repository.ts
import { NombreRepository } from '../../domain/ports/nombre-repository.port';
import { Nombre } from '../../domain/entities/nombre.entity';
import { Pool } from 'pg';

export class PostgreSQLNombreRepository implements NombreRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(nombre: Nombre, tx?: Transaction): Promise<Result<void, Error>> {
    const client = tx || await this.pool.connect();
    
    try {
      const query = `
        INSERT INTO uma.nombres (
          id, equino_id, texto_nombre_id, prefijo_criadero_id,
          validacion_resultado_id, tipo_nombre, estado, es_principal,
          tenant_id, version, deactivated_at, created_at, updated_at
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13
        )
        ON CONFLICT (id) DO UPDATE SET
          texto_nombre_id = EXCLUDED.texto_nombre_id,
          prefijo_criadero_id = EXCLUDED.prefijo_criadero_id,
          validacion_resultado_id = EXCLUDED.validacion_resultado_id,
          tipo_nombre = EXCLUDED.tipo_nombre,
          estado = EXCLUDED.estado,
          es_principal = EXCLUDED.es_principal,
          version = EXCLUDED.version,
          deactivated_at = EXCLUDED.deactivated_at,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        nombre.id,
        nombre.equinoId,
        nombre.textoNombre.id,
        nombre.prefijoCriadero?.id || null,
        nombre.validacionResultado.id,
        nombre.tipoNombre,
        nombre.estado,
        nombre.esPrincipal,
        nombre.tenantId,
        nombre.version,
        nombre.deactivatedAt,
        nombre.createdAt,
        nombre.updatedAt,
      ]);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    } finally {
      if (!tx) client.release();
    }
  }
  
  public async findById(id: UUID): Promise<Result<Nombre, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.nombres WHERE id = $1 AND deactivated_at IS NULL',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new NombreNoEncontradoError(id));
      }
      
      return Result.ok(Nombre.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByEquinoId(equinoId: UUID): Promise<Result<Nombre[], Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.nombres WHERE equino_id = $1 AND deactivated_at IS NULL',
        [equinoId]
      );
      
      return Result.ok(result.rows.map(row => Nombre.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByTexto(texto: string, tenantId: UUID): Promise<Result<Nombre, Error>> {
    try {
      const result = await this.pool.query(
        `SELECT n.* FROM uma.nombres n
         JOIN uma.textos_nombre t ON n.texto_nombre_id = t.id
         WHERE t.texto = $1 AND n.tenant_id = $2 AND n.deactivated_at IS NULL`,
        [texto, tenantId]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new NombreNoEncontradoError(texto));
      }
      
      return Result.ok(Nombre.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findActivosByEquinoId(equinoId: UUID): Promise<Result<Nombre[], Error>> {
    try {
      const result = await this.pool.query(
        `SELECT * FROM uma.nombres 
         WHERE equino_id = $1 AND estado = 'Activo' AND deactivated_at IS NULL`,
        [equinoId]
      );
      
      return Result.ok(result.rows.map(row => Nombre.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async getVersion(id: UUID): Promise<Result<number, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT version FROM uma.nombres WHERE id = $1',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new NombreNoEncontradoError(id));
      }
      
      return Result.ok(result.rows[0].version);
    } catch (error) {
      return Result.fail(error);
    }
  }
}
```

### 8.2. Client Adapters

#### **StudBookClient**

```typescript
// infrastructure/clients/stud-book.client.ts
import { TextoNombre } from '../../domain/value-objects/texto-nombre.vo';
import { SolicitudCambioNombre } from '../../domain/entities/solicitud-cambio-nombre.entity';

export class StudBookClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async verificarDisponibilidad(
    texto: string,
    anio: number
  ): Promise<Result<{ disponible: boolean }, Error>> {
    try {
      const response = await this.httpClient.get(
        `${this.baseUrl}/v1/nombres/disponibilidad`,
        {
          params: { texto, anio },
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new StudBookError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new StudBookClientError(error));
    }
  }
  
  public async sincronizarCambio(
    solicitud: SolicitudCambioNombre
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/nombres/cambiar`,
        {
          solicitud_id: solicitud.id,
          nombre_id: solicitud.nombreId,
          nombre_solicitado: solicitud.nombreSolicitado,
          justificacion: solicitud.justificacion,
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new StudBookError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new StudBookClientError(error));
    }
  }
  
  public async consultarEstado(
    solicitudId: UUID
  ): Promise<Result<{ estado: string }, Error>> {
    try {
      const response = await this.httpClient.get(
        `${this.baseUrl}/v1/solicitudes/${solicitudId}/estado`,
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
          },
          timeout: 2000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new StudBookError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new StudBookClientError(error));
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
            key: event.nombreId,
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
    if (event instanceof NombreRegistrado) {
      return 'uma.nombre.registrado';
    } else if (event instanceof AliasRegistrado) {
      return 'uma.alias.registrado';
    } else if (event instanceof SolicitudCambioCreada) {
      return 'uma.solicitud.cambio.creada';
    } else if (event instanceof SolicitudAprobada) {
      return 'uma.solicitud.aprobada';
    } else if (event instanceof SolicitudRechazada) {
      return 'uma.solicitud.rechazada';
    } else if (event instanceof NombrePrincipalCambiado) {
      return 'uma.nombre.principal.cambiado';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/nombre.controller.ts
import { Controller, Post, Get, Patch, Delete, Param, Body, Headers, Query } from '@nestjs/common';
import { NombreCoordinator } from '../../application/services/nombre-coordinator.service';
import { SolicitudCambioDTO } from '../dtos/solicitud-cambio.dto';
import { NombreResponse } from '../../application/dtos/nombre-response.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/nombres')
export class NombreController {
  constructor(
    private readonly coordinator: NombreCoordinator
  ) {}
  
  @Post()
  async post(
    @Body() dto: RegistrarNombreDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = RegistrarNombreCommand.fromDTO(
      dto,
      ActorContext.fromHeaders(headers)
    );
    
    const result = await this.coordinator.registrarNombre(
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
  
  @Post(':id/cambiar')
  async postCambiar(
    @Param('id') id: string,
    @Body() dto: SolicitudCambioDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = SolicitudCambioCommand.fromDTO({
      nombre_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.solicitarCambio(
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
  
  @Get(':id/historial')
  async getHistorial(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarHistorial(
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
  
  @Post(':id/alias')
  async postAlias(
    @Param('id') id: string,
    @Body() dto: AliasDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = AliasCommand.fromDTO({
      nombre_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.agregarAlias(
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
  
  @Delete('alias/:id')
  async deleteAlias(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.desactivarAlias(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'desactivado' },
    };
  }
  
  @Patch(':id/principal')
  async patchPrincipal(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.establecerPrincipal(
      id,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: { status: 'actualizado' },
    };
  }
  
  private mapError(error: Error): Response {
    if (error instanceof NombreNoEncontradoError) {
      return { status: 404, body: { code: 'NOMBRE_NO_ENCONTRADO', message: error.message } };
    } else if (error instanceof TextoInvalidoError) {
      return { status: 400, body: { code: 'TEXTO_INVALIDO', message: error.message } };
    } else if (error instanceof LongitudInvalidaError) {
      return { status: 400, body: { code: 'LONGITUD_INVALIDA', message: error.message } };
    } else if (error instanceof CaracteresInvalidosError) {
      return { status: 400, body: { code: 'CARACTERES_INVALIDOS', message: error.message } };
    } else if (error instanceof NumeroPuroError) {
      return { status: 400, body: { code: 'NUMERO_PURO', message: error.message } };
    } else if (error instanceof PalabraProhibidaError) {
      return { status: 400, body: { code: 'PALABRA_PROHIBIDA', message: error.message } };
    } else if (error instanceof PrefijoInvalidoError) {
      return { status: 400, body: { code: 'PREFIJO_INVALIDO', message: error.message } };
    } else if (error instanceof JustificacionCortaError) {
      return { status: 400, body: { code: 'JUSTIFICACION_CORTA', message: error.message } };
    } else if (error instanceof NombreDuplicadoError) {
      return { status: 409, body: { code: 'NOMBRE_DUPLICADO', message: error.message } };
    } else if (error instanceof AliasDuplicadoError) {
      return { status: 409, body: { code: 'ALIAS_DUPLICADO', message: error.message } };
    } else if (error instanceof LimiteAliasExcedidoError) {
      return { status: 400, body: { code: 'LIMITE_ALIAS_EXCEDIDO', message: error.message } };
    } else if (error instanceof EstadoInvalidoError) {
      return { status: 400, body: { code: 'ESTADO_INVALIDO', message: error.message } };
    } else if (error instanceof AuthenticationError) {
      return { status: 401, body: { code: 'AUTHENTICATION_REQUIRED', message: error.message } };
    } else if (error instanceof AuthorizationError) {
      return { status: 403, body: { code: 'INSUFFICIENT_PERMISSIONS', message: error.message } };
    } else if (error instanceof MFAError) {
      return { status: 401, body: { code: 'MFA_REQUIRED', message: error.message } };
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

| Patrón | Aplicación en UC09 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | Nombre controla proceso de gestión de identidad nominal | Consistencia transaccional |
| **Entity** | Alias, HistorialNombre, SolicitudCambioNombre | Identidad única y ciclo de vida |
| **Value Object** | TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida | Inmutabilidad y validación encapsulada |
| **Domain Event** | NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado | Desacoplamiento y audit trail |
| **Repository** | NombreRepository, SolicitudCambioRepository | Abstracción de persistencia |
| **Factory** | NombreFactory, SolicitudCambioFactory | Creación compleja encapsulada |
| **Service (Domain)** | NombreService, ValidacionService, HistorialService | Lógica de dominio reutilizable |
| **Service (Application)** | NombreCoordinator, ValidadorNombres, GestorListaNegra, GestorJustificaciones, GestorSolicitudes, GestorHistorial, GestorAlias, SincronizadorStudBook, AuditTrailManager, EventPublisher, SealingManager, MFAValidator, PermissionValidator, FallbackManager, JobScheduler, NotificationService, StudBookIntegration, ReconciliationService | Orquestación de casos de uso |
| **Specification** | NombreValido, JustificacionSuficiente, UnicidadGlobal | Validaciones reutilizables |
| **Strategy** | Validadores específicos por Stud Book | Extensibilidad sin modificación |
| **Circuit Breaker** | StudBookIntegration | Resiliencia ante fallos externos |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Unit of Work** | PersistenceManager para transacciones ACID | Atomicidad |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | HistorialNombre con triggers de prevención | Inmutabilidad y audit trail |
| **Builder** | NombreBuilder, SolicitudBuilder | Construcción compleja |
| **Adapter** | Infrastructure adapters (StudBookClient, KIZUSHIClient) | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Formato → ListaNegra → Prefijo → Justificación) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Fallback** | FallbackManager para sincronización con Stud Book | Resiliencia |
| **Bidirectional Integration** | StudBookIntegration | Integración con Stud Books |
| **Reconciliation** | ReconciliationService para reconciliación periódica | Consistencia eventual |
| **Encryption** | GestorJustificaciones con AES-256-GCM | Protección de datos sensibles |
| **Blacklist Validation** | GestorListaNegra con lista configurable | Prevención de nombres ofensivos |

### 10.2. Patrones Específicos de UC09

#### **Validation Chain Pattern**

```typescript
// Patrón específico para validación multi-nivel en cascada
abstract class ValidationChain {
  protected next: ValidationChain | null = null;
  
  public setNext(chain: ValidationChain): ValidationChain {
    this.next = chain;
    return chain;
  }
  
  public async validate(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>> {
    const result = await this.doValidate(texto);
    if (result.isFailure) return result;
    
    if (this.next) {
      return this.next.validate(texto);
    }
    
    return result;
  }
  
  protected abstract doValidate(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>>;
}

class FormatoValidator extends ValidationChain {
  protected async doValidate(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>> {
    // Validar formato
    if (!texto.validar()) {
      return Result.fail(new FormatoInvalidoError());
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Formato,
      FuenteValidacionEnum.Local,
      { texto: texto.texto }
    ));
  }
}

class ListaNegraValidator extends ValidationChain {
  constructor(private readonly listaNegra: ListaNegra[]) {
    super();
  }
  
  protected async doValidate(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>> {
    // Validar contra lista negra
    if (texto.contienePalabraProhibida(this.listaNegra)) {
      return Result.fail(new PalabraProhibidaError());
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.ListaNegra,
      FuenteValidacionEnum.Local,
      { texto: texto.texto }
    ));
  }
}

class PrefijoValidator extends ValidationChain {
  constructor(private readonly prefijo: string) {
    super();
  }
  
  protected async doValidate(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>> {
    // Validar prefijo
    if (!texto.texto.startsWith(this.prefijo + ' ')) {
      return Result.fail(new PrefijoInvalidoError(this.prefijo));
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Prefijo,
      FuenteValidacionEnum.Local,
      { texto: texto.texto, prefijo: this.prefijo }
    ));
  }
}

class JustificacionValidator extends ValidationChain {
  constructor(private readonly justificacion: string) {
    super();
  }
  
  protected async doValidate(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>> {
    // Validar justificación
    if (this.justificacion.length < 50) {
      return Result.fail(new JustificacionCortaError(this.justificacion.length));
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Justificacion,
      FuenteValidacionEnum.Local,
      { justificacion: this.justificacion }
    ));
  }
}

// Uso
const chain = new FormatoValidator();
chain.setNext(new ListaNegraValidator(listaNegra))
     .setNext(new PrefijoValidator(prefijo))
     .setNext(new JustificacionValidator(justificacion));

const result = await chain.validate(texto);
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
    private readonly studBookClient: StudBookClient,
    private readonly jobScheduler: JobScheduler
  ) {}
  
  public async handleStudBookFallback(
    texto: TextoNombre,
    anio: AnioNacimiento
  ): Promise<Result<ValidacionResultado, Error>> {
    // Fallback a validación local
    return this.validateLocal(texto, anio);
  }
  
  public async handleStudBookFallback(
    solicitud: SolicitudCambioNombre
  ): Promise<Result<void, Error>> {
    // Fallback a queue local
    return this.queueLocal.store(solicitud);
  }
  
  private async validateLocal(
    texto: TextoNombre,
    anio: AnioNacimiento
  ): Promise<Result<ValidacionResultado, Error>> {
    // Validación local sin Stud Book
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Pendiente,
      TipoValidacionEnum.UnicidadGlobal,
      FuenteValidacionEnum.Local,
      { texto: texto.texto, anio: anio.anio, pendiente: true }
    ));
  }
}
```

#### **Bidirectional Integration Pattern**

```typescript
// Integración bidireccional con Stud Books
class StudBookIntegration {
  constructor(
    private readonly studBookClient: StudBookClient,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async notifyNombreRegistrado(nombre: Nombre): Promise<Result<void, Error>> {
    try {
      const result = await this.studBookClient.notifyNombreRegistrado(nombre);
      
      if (result.isFailure) {
        // Fallback a buffer + retry
        return this.fallbackMgr.bufferStudBookUpdate(nombre);
      }
      
      return result;
    } catch (error) {
      // Fallback a buffer + retry
      return this.fallbackMgr.bufferStudBookUpdate(nombre);
    }
  }
  
  public async sincronizarCambio(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>> {
    try {
      const result = await this.studBookClient.sincronizarCambio(solicitud);
      
      if (result.isFailure) {
        // Fallback a buffer + retry
        return this.fallbackMgr.bufferStudBookUpdate(solicitud);
      }
      
      return result;
    } catch (error) {
      // Fallback a buffer + retry
      return this.fallbackMgr.bufferStudBookUpdate(solicitud);
    }
  }
}
```

---

## 11. Relaciones entre Clases

### 11.1. Diagrama de Relaciones

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    Nombre["1"] *-- "0..*" Alias : "tiene"
    Nombre["1"] *-- "0..*" HistorialNombre : "registra"
    Nombre["1"] *-- "0..*" SolicitudCambioNombre : "genera"
    Nombre["1"] -- "1" TextoNombre : "contiene"
    Nombre["0..1"] -- "0..1" PrefijoCriadero : "puede tener"
    Nombre["1"] -- "1" ValidacionResultado : "sometido a"
    Alias["1"] -- "1" TextoNombre : "contiene"
    HistorialNombre["1"] -- "1" AuditEntry : "registrado en"
    SolicitudCambioNombre["1"] -- "1" Justificacion : "contiene"
    SolicitudCambioNombre["1"] -- "1" ValidacionResultado : "sometido a"
    SolicitudCambioNombre["0..1"] -- "0..1" StudBookRef : "sincroniza con"
    AuditEntry["1"] -- "1" FirmaHibrida : "firmado con"
    ValidacionResultado["0..*"] -- "0..*" ListaNegra : "valida contra"
    ValidacionResultado["1"] -- "1" ReglasNomenclatura : "aplica"

    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef valueObject fill:#f39c12,stroke:#d35400,color:#fff

    class Nombre,Alias,HistorialNombre,SolicitudCambioNombre entity
    class TextoNombre,PrefijoCriadero,ValidacionResultado,Justificacion,ListaNegra,ReglasNomenclatura,AnioNacimiento,StudBookRef,AuditEntry,FirmaHibrida valueObject
```

### 11.2. Tipos de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Nombre → Alias** | Composición | 0..* | Un nombre tiene múltiples alias | Audit trail |
| **Nombre → HistorialNombre** | Composición | 0..* | Un nombre tiene historial de cambios | Audit trail |
| **Nombre → SolicitudCambioNombre** | Composición | 0..* | Un nombre tiene solicitudes de cambio | Audit trail |
| **Nombre → TextoNombre** | Asociación | 1..1 | Un nombre tiene un texto | Siempre |
| **Nombre → PrefijoCriadero** | Asociación | 0..1 | Un nombre puede tener prefijo | Si criadero |
| **Nombre → ValidacionResultado** | Asociación | 1..1 | Un nombre tiene resultado de validación | Siempre |
| **Alias → TextoNombre** | Asociación | 1..1 | Un alias tiene un texto | Siempre |
| **HistorialNombre → AuditEntry** | Asociación | 1..1 | Un historial tiene audit entry | Siempre |
| **SolicitudCambioNombre → Justificacion** | Asociación | 1..1 | Una solicitud tiene justificación | Siempre |
| **SolicitudCambioNombre → ValidacionResultado** | Asociación | 1..1 | Una solicitud tiene resultado | Siempre |
| **SolicitudCambioNombre → StudBookRef** | Asociación | 0..1 | Una solicitud puede tener ref Stud Book | Si sincronizada |
| **AuditEntry → FirmaHibrida** | Asociación | 1..1 | Un audit entry tiene firma | Siempre |
| **ValidacionResultado → ListaNegra** | Asociación | 0..* | Una validación consulta lista negra | Si aplica |
| **ValidacionResultado → ReglasNomenclatura** | Asociación | 1..1 | Una validación aplica reglas | Siempre |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc09-invariants.ts
export class InvarianteUC09 {
  // INV-UC09-001: Texto válido
  public static asegurarTextoValido(texto: TextoNombre): void {
    if (!texto.validar()) {
      throw new InvarianteVioladoError(`Texto invalido: ${texto.texto}`);
    }
  }
  
  // INV-UC09-002: Longitud correcta
  public static asegurarLongitudCorrecta(texto: TextoNombre): void {
    if (texto.longitud < 2 || texto.longitud > 50) {
      throw new InvarianteVioladoError(`Longitud fuera de rango: ${texto.longitud}`);
    }
  }
  
  // INV-UC09-003: Caracteres permitidos
  public static asegurarCaracteresPermitidos(texto: TextoNombre): void {
    if (!texto.soloCaracteresPermitidos()) {
      throw new InvarianteVioladoError('Caracteres no permitidos en el nombre');
    }
  }
  
  // INV-UC09-004: No es número puro
  public static asegurarNoNumeroPuro(texto: TextoNombre): void {
    if (texto.esNumeroPuro()) {
      throw new InvarianteVioladoError('El nombre no puede ser solo números');
    }
  }
  
  // INV-UC09-005: No contiene palabra prohibida
  public static asegurarSinPalabraProhibida(texto: TextoNombre, listaNegra: ListaNegra[]): void {
    if (texto.contienePalabraProhibida(listaNegra)) {
      throw new InvarianteVioladoError('El nombre contiene una palabra prohibida');
    }
  }
  
  // INV-UC09-006: Prefijo válido
  public static asegurarPrefijoValido(prefijo: PrefijoCriadero | null): void {
    if (prefijo && !prefijo.validar()) {
      throw new InvarianteVioladoError('Prefijo de criadero inválido');
    }
  }
  
  // INV-UC09-007: Unicidad local
  public static asegurarUnicidadLocal(nombre: Nombre, nombres: Nombre[]): void {
    const duplicado = nombres.find(n => 
      n.textoNombre.texto === nombre.textoNombre.texto && 
      n.tenantId === nombre.tenantId && 
      n.id !== nombre.id
    );
    if (duplicado) {
      throw new InvarianteVioladoError('Nombre duplicado en el tenant');
    }
  }
  
  // INV-UC09-008: Unicidad global
  public static asegurarUnicidadGlobal(nombre: Nombre, studBook: StudBookAPI): void {
    if (!studBook.verificarUnicidad(nombre.textoNombre.texto, nombre.anioNacimiento)) {
      throw new InvarianteVioladoError('Nombre duplicado en el Stud Book');
    }
  }
  
  // INV-UC09-009: Audit trail completo
  public static asegurarAuditTrailCompleto(historial: HistorialNombre[], operacionesRealizadas: number): void {
    if (historial.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC09-010: Eventos sellados
  public static asegurarEventosSellados(historial: HistorialNombre[]): void {
    const sinFirmar = historial.filter(h => !h.auditEntry.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }
  
  // INV-UC09-011: Tenant isolation
  public static asegurarTenantIsolation(nombre: Nombre, tenantId: UUID): void {
    if (nombre.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Nombre debe pertenecer al mismo tenant');
    }
  }
  
  // INV-UC09-012: Equino válido
  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }
  
  // INV-UC09-013: Alias límite
  public static asegurarLimiteAlias(alias: Alias[]): void {
    const activos = alias.filter(a => a.estado === EstadoNombreEnum.Activo);
    if (activos.length > 5) {
      throw new InvarianteVioladoError('Máximo 5 alias activos permitidos');
    }
  }
  
  // INV-UC09-014: Alias únicos
  public static asegurarAliasUnicos(alias: Alias[]): void {
    const textos = alias.map(a => a.textoNombre.texto);
    const unicos = new Set(textos);
    if (unicos.size !== textos.length) {
      throw new InvarianteVioladoError('Los alias deben ser únicos por tenant');
    }
  }
  
  // INV-UC09-015: Nombre principal único
  public static asegurarNombrePrincipalUnico(nombres: Nombre[]): void {
    const principales = nombres.filter(n => n.esPrincipal);
    if (principales.length > 1) {
      throw new InvarianteVioladoError('Solo un nombre principal por equino');
    }
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc09-business-rules.ts
export class ReglasNegocioUC09 {
  // BR-UC09-001: Gestión de identidad nominal
  public static async registrarNombre(
    texto: TextoNombre,
    tipo: TipoNombreEnum,
    equinoId: UUID,
    actor: ActorContext,
    nombreRepository: NombreRepository
  ): Promise<Result<Nombre, Error>> {
    // Validar invariantes
    InvarianteUC09.asegurarTextoValido(texto);
    InvarianteUC09.asegurarLongitudCorrecta(texto);
    InvarianteUC09.asegurarCaracteresPermitidos(texto);
    InvarianteUC09.asegurarNoNumeroPuro(texto);
    InvarianteUC09.asegurarEquinoValido(equinoId, await equinoRepository.findEquinoById(equinoId));
    
    // Crear nombre
    const nombre = Nombre.crear(texto, tipo, equinoId, actor);
    if (nombre.isFailure) return Result.fail(nombre.error);
    
    await nombreRepository.save(nombre.value);
    
    return Result.ok(nombre.value);
  }
  
  // BR-UC09-005: Verificación externa con Stud Book
  public static async verificarDisponibilidadStudBook(
    texto: TextoNombre,
    anioNacimiento: AnioNacimiento,
    studBookAPI: StudBookAPI
  ): Promise<Result<ValidacionResultado, Error>> {
    try {
      const disponible = await studBookAPI.verificarUnicidad(texto.texto, anioNacimiento.anio);
      
      if (disponible) {
        return Result.ok(ValidacionResultado.crear(
          ResultadoValidacionEnum.Valido,
          TipoValidacionEnum.UnicidadGlobal,
          FuenteValidacionEnum.StudBook,
          { disponible: true }
        ));
      } else {
        return Result.ok(ValidacionResultado.crear(
          ResultadoValidacionEnum.Invalido,
          TipoValidacionEnum.UnicidadGlobal,
          FuenteValidacionEnum.StudBook,
          { disponible: false, motivo: 'Nombre ya registrado' }
        ));
      }
    } catch (error) {
      // Fallback a pendiente de validación externa
      return Result.ok(ValidacionResultado.crear(
        ResultadoValidacionEnum.Pendiente,
        TipoValidacionEnum.UnicidadGlobal,
        FuenteValidacionEnum.StudBook,
        { error: error.message }
      ));
    }
  }
  
  // BR-UC09-007: Justificación obligatoria
  public static async solicitarCambioNombre(
    nombre: Nombre,
    nuevoTexto: TextoNombre,
    justificacionTexto: string,
    actor: ActorContext
  ): Promise<Result<SolicitudCambioNombre, Error>> {
    // Validar justificación
    if (justificacionTexto.length < 50) {
      return Result.fail(new JustificacionInsuficienteError(justificacionTexto.length));
    }
    
    // Cifrar justificación
    const justificacion = await Justificacion.crear(justificacionTexto);
    if (justificacion.isFailure) return Result.fail(justificacion.error);
    
    // Crear solicitud
    const solicitud = SolicitudCambioNombre.crear(
      nombre.id,
      justificacion.value.id,
      nuevoTexto.texto,
      actor.did
    );
    if (solicitud.isFailure) return Result.fail(solicitud.error);
    
    return Result.ok(solicitud.value);
  }
  
  // BR-UC09-010: Fallback asíncrono
  public static async handleFallbackStudBook(
    solicitud: SolicitudCambioNombre,
    studBookAPI: StudBookAPI,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    try {
      await studBookAPI.sincronizar(solicitud);
    } catch (error) {
      await fallbackManager.handleStudBookFallback(solicitud);
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC09-012: Prevención de fraude
  public static async prevenirFraude(
    nombre: Nombre,
    actor: ActorContext,
    auditTrailManager: AuditTrailManager
  ): Promise<Result<void, Error>> {
    // Registrar en audit trail
    await auditTrailManager.logAuditEntry(
      actor.did,
      'CambioNombreSolicitado',
      nombre.id
    );
    
    // Verificar MFA
    if (!actor.mfaVerified) {
      return Result.fail(new MFARequeridoError());
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Registro Completo de Nombre con Validación Exitosa

```typescript
// examples/registro-completo.ts
import { Nombre } from '../domain/entities/nombre.entity';
import { TextoNombre } from '../domain/value-objects/texto-nombre.vo';
import { TipoNombreEnum } from '../domain/value-objects/tipo-nombre.enum';
import { NombreCoordinator } from '../application/services/nombre-coordinator.service';

async function ejemploRegistroCompleto() {
  // 1. Crear texto del nombre
  const texto = TextoNombre.crear('HF Esperanza', true);
  if (texto.isFailure) {
    console.error('Error:', texto.error.message);
    return;
  }
  
  // 2. Crear comando
  const command = new RegistrarNombreCommand(
    texto.value,
    TipoNombreEnum.Oficial,
    'equino-uuid-123',
    2020,
    'HF'
  );
  
  // 3. Crear actor
  const actor = new ActorContext(
    'did:hayate:prop-789',
    'tenant-123-uuid',
    'token',
    true // MFA verified
  );
  
  // 4. Registrar nombre
  const coordinator = container.get<NombreCoordinator>('NombreCoordinator');
  const resultado = await coordinator.registrarNombre(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Nombre registrado exitosamente:', resultado.value.id);
  console.log('Estado:', resultado.value.estado);
  console.log('Tipo:', resultado.value.tipo);
}
```

### 13.2. Ejemplo 2: Solicitud de Cambio con Justificación

```typescript
// examples/solicitud-cambio.ts
import { Justificacion } from '../domain/value-objects/justificacion.vo';
import { SolicitudCambioNombre } from '../domain/entities/solicitud-cambio-nombre.entity';
import { NombreCoordinator } from '../application/services/nombre-coordinator.service';

async function ejemploSolicitudCambio() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;
  
  // 2. Crear nuevo texto
  const nuevoTexto = TextoNombre.crear('HF Nueva Esperanza', true);
  if (nuevoTexto.isFailure) return;
  
  // 3. Crear justificación
  const justificacionTexto = 'El cambio se debe a que el nombre anterior contenía un error tipográfico en el registro original del criadero, y se requiere corregir para mantener la consistencia con los documentos oficiales del Stud Book.';
  
  const justificacion = await Justificacion.crear(justificacionTexto);
  if (justificacion.isFailure) return;
  
  // 4. Crear comando
  const command = new SolicitudCambioCommand(
    nombre.value.id,
    nuevoTexto.value.texto,
    justificacionTexto,
    2020
  );
  
  // 5. Crear actor con MFA
  const actor = new ActorContext(
    'did:hayate:prop-789',
    'tenant-123-uuid',
    'token',
    true, // MFA verified
    'mfa-code'
  );
  
  // 6. Solicitar cambio
  const coordinator = container.get<NombreCoordinator>('NombreCoordinator');
  const resultado = await coordinator.solicitarCambio(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Solicitud de cambio creada:', resultado.value.id);
  console.log('Estado:', resultado.value.estado);
}
```

### 13.3. Ejemplo 3: Fallback a Validación Local cuando Stud Book no está Disponible

```typescript
// examples/fallback-studbook.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackStudBook() {
  // 1. Cargar solicitud
  const solicitud = await SolicitudCambioNombre.load('solicitud-uuid', solicitudRepository);
  if (solicitud.isFailure) return;
  
  // 2. Intentar sincronizar con Stud Book
  try {
    await studBookClient.sincronizar(solicitud.value);
  } catch (error) {
    console.warn('Stud Book no disponible, activando fallback');
    
    // 3. Fallback a validación local
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleStudBookFallback(solicitud.value);
    
    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }
    
    console.log('Solicitud marcada como pendiente de validación externa');
  }
}
```

### 13.4. Ejemplo 4: Consulta de Historial Inmutable

```typescript
// examples/consulta-historial.ts
import { NombreCoordinator } from '../application/services/nombre-coordinator.service';

async function ejemploConsultaHistorial() {
  // 1. Crear actor
  const actor = new ActorContext(
    'did:hayate:prop-789',
    'tenant-123-uuid',
    'token'
  );
  
  // 2. Consultar historial
  const coordinator = container.get<NombreCoordinator>('NombreCoordinator');
  const resultado = await coordinator.consultarHistorial('nombre-uuid', actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Historial completo:');
  resultado.value.historial.forEach(entry => {
    console.log(`- ${entry.fechaCambio}: ${entry.tipoCambio}`);
    console.log(`  De: ${entry.nombreAnterior || '(ninguno)'}`);
    console.log(`  A: ${entry.nombreNuevo}`);
    console.log(`  Por: ${entry.actorDID}`);
    console.log(`  Firma PQC: ${entry.firmaPQC.clasica.substring(0, 20)}...`);
  });
}
```

### 13.5. Ejemplo 5: Agregado de Alias con Límite

```typescript
// examples/agregar-alias.ts
import { NombreCoordinator } from '../application/services/nombre-coordinator.service';

async function ejemploAgregarAlias() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;
  
  // 2. Verificar límite de alias
  if (nombre.value.alias.length >= 5) {
    console.error('Límite de alias alcanzado');
    return;
  }
  
  // 3. Crear texto del alias
  const textoAlias = TextoNombre.crear('Esperanza', false);
  if (textoAlias.isFailure) return;
  
  // 4. Crear comando
  const command = new AliasCommand(
    nombre.value.id,
    textoAlias.value.texto
  );
  
  // 5. Crear actor
  const actor = new ActorContext(
    'did:hayate:coord-789',
    'tenant-123-uuid',
    'token'
  );
  
  // 6. Agregar alias
  const coordinator = container.get<NombreCoordinator>('NombreCoordinator');
  const resultado = await coordinator.agregarAlias(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Alias agregado exitosamente:', resultado.value.id);
}
```

### 13.6. Ejemplo 6: Desactivación de Alias

```typescript
// examples/desactivar-alias.ts
import { NombreCoordinator } from '../application/services/nombre-coordinator.service';

async function ejemploDesactivarAlias() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;
  
  // 2. Buscar alias
  const alias = nombre.value.alias.find(a => a.id === 'alias-uuid');
  if (!alias) {
    console.error('Alias no encontrado');
    return;
  }
  
  // 3. Crear actor
  const actor = new ActorContext(
    'did:hayate:coord-789',
    'tenant-123-uuid',
    'token'
  );
  
  // 4. Desactivar alias
  const coordinator = container.get<NombreCoordinator>('NombreCoordinator');
  const resultado = await coordinator.desactivarAlias(alias.id, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Alias desactivado exitosamente');
}
```

### 13.7. Ejemplo 7: Establecer Nombre Principal

```typescript
// examples/establecer-principal.ts
import { NombreCoordinator } from '../application/services/nombre-coordinator.service';

async function ejemploEstablecerPrincipal() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;
  
  // 2. Crear actor
  const actor = new ActorContext(
    'did:hayate:prop-789',
    'tenant-123-uuid',
    'token'
  );
  
  // 3. Establecer como principal
  const coordinator = container.get<NombreCoordinator>('NombreCoordinator');
  const resultado = await coordinator.establecerPrincipal(nombre.value.id, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Nombre principal establecido exitosamente');
}
```

### 13.8. Ejemplo 8: Integración Bidireccional con Stud Book

```typescript
// examples/integracion-studbook.ts
import { StudBookIntegration } from '../application/services/stud-book-integration.service';

async function ejemploIntegracionStudBook() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;
  
  // 2. Integración con Stud Book
  const sbInt = container.get<StudBookIntegration>('StudBookIntegration');
  await sbInt.notifyNombreRegistrado(nombre.value);
  
  // 3. Emitir eventos
  nombre.value.addEvent(new NombreRegistrado({
    nombreId: nombre.value.id,
    equinoId: nombre.value.equinoId,
    texto: nombre.value.textoNombre,
    timestamp: new Date(),
  }));
  
  await nombreRepository.save(nombre.value);
  
  console.log('Integración con Stud Book completada');
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Nombre aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 14.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Nombre** | `uma.nombres` | Aggregate root table |
| **Alias** | `uma.alias` | Entity table |
| **HistorialNombre** | `uma.historial_nombres` | Entity table (append-only) |
| **SolicitudCambioNombre** | `uma.solicitudes_cambio` | Entity table |
| **TextoNombre** | `uma.textos_nombre` | Value object table |
| **Justificacion** | `uma.justificaciones` | Value object table (cifrado) |
| **PrefijoCriadero** | `uma.prefijos_criadero` | Value object table |
| **ValidacionResultado** | `uma.validaciones_resultado` | Value object table |
| **ListaNegra** | `uma.lista_negra` | Value object table |
| **ReglasNomenclatura** | `uma.reglas_nomenclatura` | Value object table |
| **AnioNacimiento** | `uma.anios_nacimiento` | Value object table |
| **StudBookRef** | `uma.stud_book_refs` | Value object table |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |

### 14.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en nombre_id, equino_id, checksum |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deactivated_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 14.4. Schema Inicial

```sql
-- Schema completo para UC09
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.nombres (con optimistic locking)
-- - uma.alias
-- - uma.historial_nombres (append-only)
-- - uma.solicitudes_cambio (con optimistic locking)
-- - uma.textos_nombre
-- - uma.justificaciones (cifrado)
-- - uma.prefijos_criadero
-- - uma.validaciones_resultado
-- - uma.lista_negra
-- - uma.reglas_nomenclatura
-- - uma.anios_nacimiento
-- - uma.stud_book_refs
-- - uma.audit_entries (append-only)

-- Índices críticos:
CREATE UNIQUE INDEX idx_nombres_texto_tenant ON uma.nombres USING GIN (texto_nombre_id, tenant_id) WHERE deactivated_at IS NULL;
CREATE INDEX idx_nombres_equino ON uma.nombres(equino_id);
CREATE INDEX idx_nombres_tenant ON uma.nombres(tenant_id);
CREATE INDEX idx_nombres_estado ON uma.nombres(estado);
CREATE INDEX idx_nombres_fecha ON uma.nombres(created_at DESC);
CREATE INDEX idx_alias_nombre ON uma.alias(nombre_id);
CREATE INDEX idx_alias_tenant ON uma.alias(tenant_id);
CREATE INDEX idx_historial_nombre ON uma.historial_nombres(nombre_id);
CREATE INDEX idx_solicitudes_nombre ON uma.solicitudes_cambio(nombre_id);
CREATE INDEX idx_solicitudes_estado ON uma.solicitudes_cambio(estado);
CREATE INDEX idx_textos_checksum ON uma.textos_nombre(checksum);
CREATE INDEX idx_lista_negra_palabra ON uma.lista_negra(palabra);
CREATE INDEX idx_audit_nombre ON uma.audit_entries(recurso);

-- Triggers append-only:
CREATE TRIGGER historial_no_update
    BEFORE UPDATE ON uma.historial_nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_no_delete
    BEFORE DELETE ON uma.historial_nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER audit_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER audit_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

-- Triggers de cifrado:
CREATE TRIGGER justificaciones_cifrar
    BEFORE INSERT OR UPDATE OF texto_cifrado ON uma.justificaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_justificacion();

-- Row Level Security:
ALTER TABLE uma.nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY nombres_tenant_isolation ON uma.nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.alias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alias_tenant_isolation ON uma.alias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.historial_nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_tenant_isolation ON uma.historial_nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.solicitudes_cambio ENABLE ROW LEVEL SECURITY;
CREATE POLICY solicitudes_tenant_isolation ON uma.solicitudes_cambio
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants:
GRANT SELECT, INSERT, UPDATE ON uma.nombres TO uma_app_role;
REVOKE DELETE ON uma.nombres FROM uma_app_role; -- Solo soft delete

GRANT SELECT, INSERT, UPDATE ON uma.alias TO uma_app_role;
REVOKE DELETE ON uma.alias FROM uma_app_role;

REVOKE UPDATE, DELETE ON uma.historial_nombres FROM PUBLIC;
GRANT INSERT, SELECT ON uma.historial_nombres TO uma_app_role;
GRANT SELECT ON uma.historial_nombres TO uma_audit_role;

GRANT SELECT, INSERT, UPDATE ON uma.solicitudes_cambio TO uma_app_role;
REVOKE DELETE ON uma.solicitudes_cambio FROM uma_app_role;

REVOKE UPDATE, DELETE ON uma.justificaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.justificaciones TO uma_app_role;
GRANT SELECT ON uma.justificaciones TO uma_dpo_role;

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
| **Domain** | Justificacion con Publication Firewall, Consentimiento |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para justificaciones |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-256 | Checksum en TextoNombre, Justificacion |
| **Cifrado en reposo** | AES-256-GCM | Justificacion |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | AuditEntry |
| **Timestamp** | RFC 3161 | AuditEntry.timestamp |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **MFA obligatorio** | MFAValidator | Suplantación de identidad |
| **Justificación cifrada** | GestorJustificaciones | Fuga de datos personales |
| **Lista negra** | GestorListaNegra | Nombres ofensivos/reservados |
| **Audit trail inmutable** | AuditTrailManager + KIZUSHI | Repudiación |
| **Historial append-only** | HistorialNombre + triggers | Modificación de historial |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Fallback asíncrono** | FallbackManager | Bloqueo por Stud Book caído |
| **Reconciliation** | ReconciliationService | Inconsistencias con Stud Book |

---

## 16. Consideraciones Regulatorias y Éticas

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC09 |
|----------|-----------|------------------------|
| **WAHO Naming Rules** | Reglas de nomenclatura | Validación en ValidadorNombres |
| **ISO 11784/11785** | Vinculación nombre-microchip | Validación en Nombre |
| **UELN Standard** | Formato de UELN | Validación en TextoNombre |
| **SENASA Res. 211/2019** | Documentación oficial | Sincronización con Stud Book |
| **Stud Book Standards** | Documentación oficial | Sincronización con Stud Book |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC |
| **GDPR Art. 5** | Minimización de datos | Solo justificación necesaria |
| **GDPR Art. 16** | Derecho de rectificación | SolicitudCambioNombre |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo |
| **Ley 25.326** | Protección de datos | Cifrado + consentimiento |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers |
| **SOC 2 Type II** | Controles de seguridad | MFA + append-only |

### 16.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Justificaciones)** | Cifrado AES-256-GCM | GestorJustificaciones |
| **Consent** | MFA + justificación obligatoria | MFAValidator + GestorJustificaciones |
| **Transparency** | Historial visible | GestorHistorial |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo justificación necesaria | GestorJustificaciones |
| **Purpose Limitation** | Solo para identificación equina | Todos los componentes |
| **No Repudio** | Firma PQC + LTV | SealingManager |

### 16.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **WAHO: Reglas de nomenclatura** | ValidadorNombres | Unit test |
| **ISO 11784/11785: Vinculación nombre-microchip** | Nombre | Integration test |
| **UELN Standard: Formato de UELN** | TextoNombre | Unit test |
| **SENASA Res. 211/2019: Documentación oficial** | StudBookIntegration | Integration test |
| **Stud Book Standards: Documentación oficial** | StudBookIntegration | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **GDPR Art. 5: Minimización** | GestorJustificaciones | Privacy audit |
| **GDPR Art. 16: Rectificación** | SolicitudCambioNombre | Legal audit |
| **Ley 14.346: Trazabilidad histórica** | HistorialNombre | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | MFAValidator, AuditTrailManager | External audit |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **NombreCoordinator** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **ValidadorNombres** | 100ms | 180ms | 200ms | < 200ms |
| **GestorListaNegra** | 25ms | 45ms | 50ms | < 50ms |
| **GestorJustificaciones** | 100ms | 180ms | 200ms | < 200ms |
| **GestorSolicitudes** | 100ms | 180ms | 200ms | < 200ms |
| **GestorHistorial** | 150ms | 270ms | 300ms | < 300ms |
| **GestorAlias** | 100ms | 180ms | 200ms | < 200ms |
| **SincronizadorStudBook** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 250ms | 450ms | 500ms | < 500ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 250ms | 450ms | 500ms | < 500ms |
| **MFAValidator** | 250ms | 450ms | 500ms | < 500ms |
| **PermissionValidator** | 25ms | 45ms | 50ms | < 50ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |
| **JobScheduler** | 50ms | 90ms | 100ms | < 100ms |
| **NotificationService** | 250ms | 450ms | 500ms | < 500ms |
| **StudBookIntegration** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **ReconciliationService** | 2500ms | 4500ms | 5000ms | < 5000ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de autenticación** | MFAValidator | -80% latencia |
| **Cache de permisos** | PermissionValidator | -80% latencia |
| **Cache de validaciones** | ValidadorNombres | -50% latencia |
| **Cache de lista negra** | GestorListaNegra | -50% latencia |
| **Batch processing** | GestorHistorial | -40% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Notificaciones asíncronas** | NotificationService | No bloquea |
| **Circuit breakers** | StudBookIntegration | Previene cascading failures |
| **Fallback a validación local** | FallbackManager | No bloquea |
| **Checkpointing** | SincronizadorStudBook | Recovery rápido |
| **Parallel batch processing** | ReconciliationService | -80% latencia |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Validación Stud Book** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Validación lista negra** | Búsqueda en lista grande | Indexación + cache | Data Architect |
| **Audit trail** | Múltiples escrituras | Batch writes | DBA Lead |
| **Reconciliación** | Comparación masiva | Batch processing + indexing | Data Architect |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Nombre** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **Alias** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **HistorialNombre** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **SolicitudCambioNombre** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **TextoNombre** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **Justificacion** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **ValidacionResultado** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **ListaNegra** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **PrefijoCriadero** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **ReglasNomenclatura** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **AnioNacimiento** | `04_Initial_Domain_Model.md` Sección 8.7 |
| **StudBookRef** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **FirmaHibrida** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **NombreCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **ValidadorNombres** | `06_Robustness_Diagram.md` C-002 |
| **GestorListaNegra** | `06_Robustness_Diagram.md` C-003 |
| **GestorJustificaciones** | `06_Robustness_Diagram.md` C-004 |
| **GestorSolicitudes** | `06_Robustness_Diagram.md` C-005 |
| **GestorHistorial** | `06_Robustness_Diagram.md` C-006 |
| **GestorAlias** | `06_Robustness_Diagram.md` C-007 |
| **SincronizadorStudBook** | `06_Robustness_Diagram.md` C-008 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-009 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-010 |
| **SealingManager** | `06_Robustness_Diagram.md` C-011 |
| **MFAValidator** | `06_Robustness_Diagram.md` C-012 |
| **PermissionValidator** | `06_Robustness_Diagram.md` C-013 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-014 |
| **JobScheduler** | `06_Robustness_Diagram.md` C-015 |
| **NotificationService** | `06_Robustness_Diagram.md` C-016 |
| **StudBookIntegration** | `06_Robustness_Diagram.md` C-017 |
| **ReconciliationService** | `06_Robustness_Diagram.md` C-018 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Nombre** | `10_UC_Specific_Data_Model.md` (tabla `uma.nombres`) |
| **Alias** | `10_UC_Specific_Data_Model.md` (tabla `uma.alias`) |
| **HistorialNombre** | `10_UC_Specific_Data_Model.md` (tabla `uma.historial_nombres`) |
| **SolicitudCambioNombre** | `10_UC_Specific_Data_Model.md` (tabla `uma.solicitudes_cambio`) |
| **TextoNombre** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **ValidacionResultado** | `08_Final_Class_Design.md` (implementación) |
| **ListaNegra** | `08_Final_Class_Design.md` (implementación) |
| **PrefijoCriadero** | `08_Final_Class_Design.md` (implementación) |
| **ReglasNomenclatura** | `08_Final_Class_Design.md` (implementación) |
| **AnioNacimiento** | `08_Final_Class_Design.md` (implementación) |
| **StudBookRef** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **NombreCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **NombreController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **NombreRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AliasRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SolicitudCambioCreada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SolicitudAprobada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SolicitudRechazada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **NombrePrincipalCambiado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Nombre** | RF-001 a RF-018 | RNF-001 a RNF-010 | BR-UMA-09-001 a BR-UMA-09-010 | POST/GET/PATCH/DELETE /v1/nombres/* | Todos | UMA-09-T-* |
| **Alias** | RF-002, RF-005 | RNF-004 | BR-UMA-09-008, BR-UMA-09-009 | POST/DELETE /v1/alias/* | AliasRegistrado, AliasDesactivado | UMA-09-T-I-01 |
| **HistorialNombre** | RF-013, RF-014, RF-015 | RNF-004 | BR-UMA-09-007 | GET /v1/nombres/{id}/historial | — | UMA-09-T-I-02 |
| **SolicitudCambioNombre** | RF-004, RF-016 | RNF-002, RNF-004, RNF-006 | BR-UMA-09-007, BR-UMA-09-010 | POST /v1/solicitudes | SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada | UMA-09-T-I-03 |
| **TextoNombre** | RF-001, RF-007 a RF-009 | RNF-001, RNF-005 | BR-UMA-09-001 a BR-UMA-09-004 | POST /v1/nombres | — | UMA-09-T-U-01 |
| **Justificacion** | RF-014 | RNF-006 | BR-UMA-09-007 | POST /v1/solicitudes | — | UMA-09-T-U-02 |
| **ValidacionResultado** | RF-007 a RF-012 | RNF-001, RNF-002 | BR-UMA-09-001 a BR-UMA-09-006 | POST /v1/nombres | — | UMA-09-T-U-03 |
| **ListaNegra** | RF-009 | RNF-005, RNF-010 | BR-UMA-09-004 | POST /v1/lista-negra | — | UMA-09-T-U-04 |
| **PrefijoCriadero** | RF-012 | RNF-001 | BR-UMA-09-006 | POST /v1/nombres | — | UMA-09-T-U-05 |
| **ReglasNomenclatura** | RF-007 a RF-009 | RNF-001, RNF-009 | BR-UMA-09-001 a BR-UMA-09-004 | POST /v1/reglas | — | UMA-09-T-U-06 |
| **AnioNacimiento** | RF-010 | RNF-002 | BR-UMA-09-005 | POST /v1/nombres | — | UMA-09-T-U-07 |
| **StudBookRef** | RF-016, RF-017, RF-018 | RNF-002 | BR-UMA-09-010 | POST /v1/solicitudes | SolicitudAprobada, SolicitudRechazada | UMA-09-T-I-04 |
| **AuditEntry** | RF-013, RF-014, RF-015 | RNF-004 | BR-UMA-09-007 | GET /v1/audit | — | UMA-09-T-I-05 |
| **FirmaHibrida** | RF-013 | RNF-004 | BR-UMA-09-007 | POST /v1/audit | — | UMA-09-T-I-06 |
| **NombreCoordinator** | RF-001 a RF-018 | RNF-001 a RNF-010 | BR-UMA-09-001 a BR-UMA-09-010 | POST/GET/PATCH/DELETE /v1/nombres/* | Todos | UMA-09-T-I-01 |
| **ValidadorNombres** | RF-007 a RF-009, RF-012 | RNF-001, RNF-005 | BR-UMA-09-001 a BR-UMA-09-004 | POST /v1/nombres | — | UMA-09-T-U-01 |
| **GestorListaNegra** | RF-009 | RNF-005, RNF-010 | BR-UMA-09-004 | POST /v1/lista-negra | — | UMA-09-T-U-04 |
| **GestorJustificaciones** | RF-014 | RNF-006 | BR-UMA-09-007 | POST /v1/solicitudes | — | UMA-09-T-U-02 |
| **GestorSolicitudes** | RF-004, RF-016 | RNF-002, RNF-004, RNF-006 | BR-UMA-09-007, BR-UMA-09-010 | POST /v1/solicitudes | SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada | UMA-09-T-I-03 |
| **GestorHistorial** | RF-013, RF-015 | RNF-004 | BR-UMA-09-007 | GET /v1/nombres/{id}/historial | — | UMA-09-T-I-02 |
| **GestorAlias** | RF-002, RF-005 | RNF-004 | BR-UMA-09-008, BR-UMA-09-009 | POST/DELETE /v1/alias/* | AliasRegistrado, AliasDesactivado | UMA-09-T-I-01 |
| **SincronizadorStudBook** | RF-016, RF-017, RF-018 | RNF-002, RNF-019 | BR-UMA-09-010 | Stud Book API | — | UMA-09-T-I-04 |
| **AuditTrailManager** | RF-013, RF-014, RF-015 | RNF-004 | BR-UMA-09-007 | GET /v1/audit | — | UMA-09-T-I-05 |
| **EventPublisher** | RF-013 | RNF-004 | — | Kafka | Todos | UMA-09-T-I-07 |
| **SealingManager** | RF-013 | RNF-004 | BR-UMA-09-007 | KIZUSHI | — | UMA-09-T-I-06 |
| **MFAValidator** | RF-004 | RNF-006 | — | SHUGO | — | UMA-09-T-S-01 |
| **PermissionValidator** | RF-004 | RNF-006 | — | SHUGO | — | UMA-09-T-S-02 |
| **FallbackManager** | RF-018 | RNF-002, RNF-019 | BR-UMA-09-010 | — | — | UMA-09-T-I-08 |
| **JobScheduler** | RF-018 | RNF-019 | BR-UMA-09-010 | — | — | UMA-09-T-I-09 |
| **NotificationService** | RF-017 | RNF-008 | — | NOTIFY | — | UMA-09-T-I-10 |
| **StudBookIntegration** | RF-016, RF-017 | RNF-002 | BR-UMA-09-010 | Stud Book API | SolicitudAprobada, SolicitudRechazada | UMA-09-T-I-04 |
| **ReconciliationService** | RF-016 | RNF-002 | BR-UMA-09-010 | Stud Book API | — | UMA-09-T-I-11 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-09-001: Nombre como Aggregate Root con Gestión de Identidad Nominal

- **Estado**: ✅ Accepted
- **Contexto:** UC09 requiere gestión completa de nombres con validación multi-nivel, sincronización con Stud Book, auditoría y preservación de historial.
- **Decisión**: Modelar Nombre como aggregate root con todas las operaciones de gestión de identidad nominal.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de nombres
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-CD-09-002: Alias como Entity Separada para Identificación Operativa

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden necesitar múltiples alias para identificación operativa sin afectar el nombre oficial.
- **Decisión**: Modelar Alias como entity separada con límite de 5 alias activos.
- **Consecuencias**:
  - ✅ Flexibilidad operativa
  - ✅ Preservación de nombre oficial
  - ✅ Audit trail específico
  - ⚠️ Storage adicional para alias
  - ⚠️ Complejidad de gestión de alias
  - ⚠️ Necesita UI clara para diferenciar

### 19.3. ADR-CD-09-003: HistorialNombre como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios de nombre deben ser inmutables para compliance legal y prevención de fraude.
- **Decisión**: Modelar HistorialNombre como entity append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda (insertar nueva fila correctiva)

### 19.4. ADR-CD-09-004: SolicitudCambioNombre como Entity con Justificación Obligatoria

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios de nombre oficial requieren justificación escrita para trazabilidad y prevención de fraude.
- **Decisión**: Modelar SolicitudCambioNombre como entity con justificación obligatoria (mínimo 50 caracteres) cifrada con AES-256-GCM.
- **Consecuencias**:
  - ✅ Trazabilidad completa de motivos
  - ✅ Prevención de cambios frívolos
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ⚠️ Fricción adicional para el usuario
  - ⚠️ Requiere UI con contador de caracteres
  - ⚠️ Necesita validación de longitud

### 19.5. ADR-CD-09-005: TextoNombre como VO con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** Los nombres deben cumplir reglas estrictas de nomenclatura (WAHO, ISO 11784/11785, UELN, SENASA).
- **Decisión**: Modelar TextoNombre como VO con validaciones de formato, longitud, caracteres y lista negra.
- **Consecuencias**:
  - ✅ Cumplimiento regulatorio
  - ✅ Prevención de entradas inválidas
  - ✅ Integridad de datos
  - ⚠️ Overhead de validación
  - ⚠️ Requiere mantenimiento de reglas
  - ⚠️ Necesita actualización de lista negra

### 19.6. ADR-CD-09-006: Justificacion como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen datos personales que requieren protección especial (GDPR Art. 5 y 16).
- **Decisión**: Modelar Justificacion como VO con cifrado AES-256-GCM y checksum SHA-256 para integridad.
- **Consecuencias**:
  - ✅ Protección de datos personales
  - ✅ Integridad verificada
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

### 19.7. ADR-CD-09-007: ListaNegra como VO Configurable

- **Estado**: ✅ Accepted
- **Contexto:** La lista de palabras prohibidas cambia con el tiempo y varía por Stud Book.
- **Decisión**: Modelar ListaNegra como VO configurable con categorías (Reservada, Ofensiva, Marca, etc.).
- **Consecuencias**:
  - ✅ Flexibilidad para actualizar lista
  - ✅ Soporte para múltiples listas por Stud Book
  - ✅ Categorización de palabras
  - ⚠️ Requiere proceso de actualización
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita mantenimiento periódico

### 19.8. ADR-CD-09-008: StudBookRef como VO para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto:** Las solicitudes de cambio deben sincronizarse con Stud Books externos.
- **Decisión**: Modelar StudBookRef como VO con estado de sincronización (Sincronizado, Pendiente, Fallido).
- **Consecuencias**:
  - ✅ Trazabilidad de sincronización
  - ✅ Manejo de estados intermedios
  - ✅ Reintentos automáticos
  - ⚠️ Complejidad de manejo de estados
  - ⚠️ Requiere monitoring de sincronización
  - ⚠️ Necesita reconciliación periódica

### 19.9. ADR-CD-09-009: AuditEntry como VO con Firma PQC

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

### 19.10. ADR-CD-09-010: ValidacionResultado como VO con Múltiples Fuentes

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones pueden venir de fuentes locales o externas (Stud Book).
- **Decisión**: Modelar ValidacionResultado como VO con tipo de validación y fuente.
- **Consecuencias**:
  - ✅ Trazabilidad de fuente de validación
  - ✅ Manejo de múltiples tipos de validación
  - ✅ Fallback a validación local
  - ⚠️ Complejidad de manejo de fuentes
  - ⚠️ Requiere reconciliación entre fuentes
  - ⚠️ Necesita monitoring de consistencia

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-09-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-CD-09-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-CD-09-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-CD-09-004** | Stud Book API cae durante sincronización | 3 | 4 | 12 | Circuit breaker + fallback asíncrono + job de reintento | Integration Lead |
| **RISK-CD-09-005** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CD-09-006** | Lista negra desactualizada | 3 | 3 | 9 | Proceso de actualización semestral + alertas | Legal Counsel |
| **RISK-CD-09-007** | Intento de fraude con cambio de nombre | 2 | 5 | 10 | MFA obligatorio + audit inmutable + justificación | Security Lead |
| **RISK-CD-09-008** | Justificación con datos personales expuesta | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-CD-09-009** | Volumen de nombres mayor al esperado | 3 | 3 | 9 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-CD-09-010** | Costos de storage exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-CD-09-011** | Colisión de nombres no detectada | 3 | 4 | 12 | Validación dual (local + Stud Book) | QA Lead |
| **RISK-CD-09-012** | Alias duplicado en tenant | 3 | 3 | 9 | Database constraint UNIQUE | DBA Lead |
| **RISK-CD-09-013** | Exceso de alias activos (>5) | 3 | 2 | 6 | Validación estricta en backend | QA Lead |
| **RISK-CD-09-014** | Cambio de nombre principal no autorizado | 2 | 4 | 8 | RBAC estricto + audit trail | Security Lead |
| **RISK-CD-09-015** | Exposición de datos personales en justificación | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |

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
| **TOTAL** | **10 semanas** | UC09 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD+Multimedia+Async+Rollback operations validadas (registrar, consultar, solicitar cambio, agregar alias, desactivar alias, establecer principal)
- [ ] Validación regulatoria validada (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)
- [ ] Fallback graceful validado (1 fallback: Stud Book asíncrono)
- [ ] Resolución manual validada (reconciliación)
- [ ] Versionado atómico validado
- [ ] Cifrado de justificaciones validado (AES-256-GCM)
- [ ] Emisión de certificado validada (PQC + LTV)
- [ ] Circuit breakers validados
- [ ] Audit trail append-only validado
- [ ] Optimistic locking validado
- [ ] Performance targets cumplidos (p95 < 2000ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
- [ ] Regulatory audit pasado (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)
- [ ] Ethics audit pasado (GDPR Art. 5 y 16)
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
| `01_Requirements_Specification.md` (UMA-09) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-09) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-09) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-09) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-09) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-09) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-09) | C4, event storming |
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
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Final Class Design con ~70 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 20+ patrones de diseño aplicados, 10 ADRs, 15 riesgos, roadmap de implementación y referencias cruzadas completas |

---

## 24. Anexos

- **Anexo A:** Diagrama de Clases UML en Mermaid (source code)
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
- **Anexo R:** WAHO Naming Rules
- **Anexo S:** ISO 11784/11785 - Vinculación nombre-microchip
- **Anexo T:** UELN Standard (WAHO)
- **Anexo U:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo V:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo W:** GDPR Art. 5 - Minimización de Datos
- **Anexo X:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo Y:** ISO 27001 - Gestión de Seguridad
- **Anexo Z:** SOC 2 Type II - Controles de Seguridad
- **Anexo AA:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo AB:** Reglas de Nomenclatura de Stud Books
- **Anexo AC:** Configuración de MFA
- **Anexo AD:** Procedimiento de Justificación de Cambio
- **Anexo AE:** Procedimiento de Fallback Asíncrono
- **Anexo AF:** Procedimiento de Reconciliación con Stud Book
- **Anexo AG:** Procedimiento de Recuperación ante Fallos
- **Anexo AH:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación de la gestión de nombres y alias en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-09. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y Senior Developers.</i>
</div>