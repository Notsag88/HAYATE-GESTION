# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-10: Actualizar Atributos con Versionado**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs anteriores, este UC introduce **nuevas capas de complejidad** específicas del proceso de versionado temporal de atributos clínicos y operativos:

- **Versionado temporal explícito** con `valid_from` y `valid_to`.
- **Almacenamiento Snapshot + Delta** para optimización de storage.
- **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos).
- **Firma digital obligatoria** para atributos clínicos críticos.
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI.
- **Sincronización eventual** con UMA-15, UMA-17 y SENASA.
- **Detección de anomalías y tendencias** mediante ML.
- **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation).
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20.

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para el versionado de atributos.
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface).
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service, Specification).
4. **Aplicar principios SOLID** y **patrones GRASP**.
5. **Documentar relaciones** entre clases.
6. **Especificar invariantes** y reglas de negocio en código.
7. **Servir como blueprint** para la implementación.
8. **Facilitar trazabilidad** desde requisitos hasta código.
9. **Permitir testing** unitario y de integración.
10. **Garantizar compliance regulatorio y ético**.

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: AtributoVersionado.
- ✅ **5 Entities**: Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia.
- ✅ **12 Value Objects**: ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat.
- ✅ **8 Enumerations**: TipoAtributoEnum, EstadoVersionEnum, TipoAlertaEnum, SeveridadAlertaEnum, UnidadMedidaEnum, FormatoExportacionEnum, TipoSincronizacionEnum, EstadoSincronizacionEnum.
- ✅ **6 Domain Events**: AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado.
- ✅ **3 Repository Interfaces**: AtributoVersionadoRepository, VersionRepository, AlertaRepository.
- ✅ **21 Application Services**: Coordinators, Validators, Managers, Services.
- ✅ **3 Factories**: AtributoVersionadoFactory, VersionFactory, AlertaFactory.
- ✅ **4 Specifications**: ValorEnRango, UnidadCompatible, CoherenciaTemporal, CoherenciaEntreAtributos.
- ✅ **6 DTOs**: CrearVersionCommand, VersionResponse, HistorialResponse, ComparacionResponse, ExportFile, ActualizacionMasivaCommand.
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, RegulatoryException, EthicsException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo.
- ✅ **Código TypeScript** de ejemplo para cada clase clave.
- ✅ **Patrones de diseño** aplicados.
- ✅ **10 ADRs** de diseño.
- ✅ **15 riesgos** específicos.

### 1.4. No Alcance

- ❌ Implementación completa de código (→ repositorio).
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`).
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`).
- ❌ Deploy y operaciones (→ `Disaster_Recovery_Plan.md`).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-10) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-10) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-10) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-10) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-10) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 5, 7, 16, 20) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC10 |
|--------|-------------------|
| **Aggregate Root** | AtributoVersionado (controla proceso de versionado temporal) |
| **Entity** | Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia |
| **Value Object** | ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat |
| **Domain Event** | AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado |
| **Repository** | AtributoVersionadoRepository, VersionRepository, AlertaRepository (interfaces) |
| **Factory** | AtributoVersionadoFactory, VersionFactory, AlertaFactory |
| **Service (Domain)** | AtributoService, ValidacionService, AlertaService, ExportService |
| **Service (Application)** | AtributoCoordinator, ValidadorAtributos, GestorVersiones, GestorSnapshots, GestorDeltas, GestorAlertas, DetectorAnomalias, DetectorTendencias, SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorHistorial, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter, GestorJustificaciones |
| **Specification** | ValorEnRango, UnidadCompatible, CoherenciaTemporal, CoherenciaEntreAtributos |
| **Strategy** | Validadores específicos por tipo de atributo |
| **Circuit Breaker** | UMA15Integration, UMA17Integration, SENASANotifier |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | Version, AlertaAnomalia, AlertaTendencia con triggers de prevención |
| **Fallback** | FallbackManager para sincronización con UMA-15/17/SENASA |
| **Bidirectional Integration** | UMA15Integration, UMA17Integration, SENASANotifier |
| **ML Detection** | DetectorAnomalias, DetectorTendencias |
| **Export** | ExportadorHistorial con formatos PDF, JSON, HL7 FHIR |
| **Encryption** | GestorJustificaciones con AES-256-GCM |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | AtributoVersionado, Version, VOs, Events |
| **Application** | Casos de uso, orquestación | AtributoCoordinator, ValidadorAtributos, GestorVersiones |
| **Infrastructure** | Persistencia, integración, criptografía, ML | PostgreSQLRepository, UMA15Client, SENASAClient, MLModel |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (ValidadorAtributos solo valida, GestorVersiones solo gestiona versiones) |
| **Open/Closed** | Extensible por herencia (ValidadorAtributos con estrategias por tipo de atributo), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los detectores implementan IDetector) |
| **Interface Segregation** | Interfaces pequeñas y específicas (IAtributoRepository, IVersionRepository) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | AtributoVersionado conoce sus estados y transiciones |
| **Creator** | AtributoVersionadoFactory crea AtributoVersionado |
| **Controller** | AtributoCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | AtributoVersionadoFactory.create(), VersionFactory.create() |
| **Repository** | AtributoVersionadoRepository, VersionRepository |
| **Specification** | ValorEnRango, UnidadCompatible, CoherenciaTemporal |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validadores específicos por tipo de atributo |
| **Builder** | AtributoBuilder, VersionBuilder |
| **Adapter** | Infrastructure adapters (UMA15Client, SENASAClient, FHIRConverter) |
| **Chain of Responsibility** | Validation chain (Rango → Unidad → Coherencia Temporal → Coherencia Atributos) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | UMA15Integration, UMA17Integration, SENASANotifier |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | Version, AlertaAnomalia, AlertaTendencia con triggers de prevención |
| **Fallback** | FallbackManager para sincronización |
| **Reconciliation** | ReconciliationService para reconciliación periódica |
| **Encryption** | GestorJustificaciones con AES-256-GCM |
| **ML Detection** | DetectorAnomalias, DetectorTendencias |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 24 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `ValorAtributo.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en AtributoVersionado |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **Clinical-Aware** | Procesos clínicos integrados | AtributoVersionado, Version, Alerta |
| **CD14** | **Temporal-Aware** | Versionado y consultas "as of date" | PeriodoVigencia, Version |
| **CD15** | **Validation-Aware** | Validaciones multi-nivel integradas | ValidadorAtributos, RangoValido |
| **CD16** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs | SincronizadorUMA15, JobScheduler |
| **CD17** | **Audit-Aware** | Auditoría inmutable integrada | AuditTrailManager con KIZUSHI |
| **CD18** | **Signature-Aware** | Firma digital para atributos críticos | FirmaDigital VO, FirmaDigitalValidator |
| **CD19** | **ML-Aware** | Detección de anomalías y tendencias | DetectorAnomalias, DetectorTendencias |
| **CD20** | **Export-Aware** | Exportación en HL7 FHIR R4 | ExportadorHistorial, FHIRConverter |
| **CD21** | **Regulatory-Aware** | Cumplimiento con HL7 FHIR, UCUM, SENASA, Ley 14.346 | Validators específicos |
| **CD22** | **Privacy-Aware** | Protección de datos clínicos | GestorJustificaciones con cifrado |
| **CD23** | **Graceful Fallback** | Resiliencia ante fallos externos | FallbackManager con UMA-15/17/SENASA fallback |
| **CD24** | **Snapshot-Delta-Aware** | Optimización de storage | Snapshot, Delta entities |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `AtributoVersionado` |
| **Entity** | Sustantivo singular | `Version`, `Snapshot` |
| **Value Object** | Sustantivo singular | `ValorAtributo`, `UnidadMedida` |
| **Domain Event** | Sustantivo + verbo en pasado | `AtributoVersionado`, `VersionRestaurada` |
| **Repository** | Entidad + "Repository" | `AtributoVersionadoRepository` |
| **Factory** | Entidad + "Factory" | `AtributoVersionadoFactory` |
| **Service (App)** | Responsabilidad + "Service/Coordinator/Manager" | `GestorVersiones`, `DetectorAnomalias` |
| **Service (Domain)** | Entidad + "Service/Validator" | `AtributoService`, `ValidacionService` |
| **Specification** | Concepto + "Specification" | `ValorEnRangoSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `CrearVersionCommand` |
| **Exception** | Concepto + "Exception" | `ValorFueraDeRangoException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph InterfaceLayer["Interface Layer"]
        Controller["REST Controller\n(CRUD atributos)"]
        WebAdapter["WebForm Atributos Adapter"]
    end

    subgraph ApplicationLayer["Application Layer"]
        Coord["Atributo\nCoordinator"]
        ValAtrib["Validador\nAtributos"]
        GestorVer["Gestor\nVersiones"]
        GestorSnap["Gestor\nSnapshots"]
        GestorDelta["Gestor\nDeltas"]
        GestorAlert["Gestor\nAlertas"]
        DetAnom["Detector\nAnomalias"]
        DetTend["Detector\nTendencias"]
        Sync15["Sincronizador\nUMA-15"]
        Sync17["Sincronizador\nUMA-17"]
        NotifSEN["Notificador\nSENASA"]
        AuditMgr["Audit Trail\nManager"]
        EventPub["Event\nPublisher"]
        SealMgr["Sealing\nManager"]
        FirmaVal["Firma Digital\nValidator"]
        ExportHist["Exportador\nHistorial"]
        FallbackMgr["Fallback\nManager"]
        JobSched["Job\nScheduler"]
        Reconcil["Reconciliation\nService"]
        FHIRConv["FHIR\nConverter"]
        GestorJust["Gestor\nJustificaciones"]
    end

    subgraph DomainLayer["Domain Layer"]
        Atributo["AtributoVersionado\n(Aggregate Root)"]
        Version["Version"]
        Snapshot["Snapshot"]
        Delta["Delta"]
        AlertaAnom["AlertaAnomalia"]
        AlertaTend["AlertaTendencia"]
        VOs["Value Objects\n(12 VOs)"]
        Events["Domain Events\n(6 Events)"]
        RepoPorts["Repository Ports\n(3 ports)"]
    end

    subgraph InfrastructureLayer["Infrastructure Layer"]
        PgRepo["PostgreSQLRepository\n(Adapter)"]
        KafkaPub["KafkaPublisher\n(Adapter)"]
        KizushiClient["KIZUSHIClient\n(Adapter)"]
        SHUGOClient["SHUGOClient\n(Adapter)"]
        UMA15Client["UMA15Client\n(Adapter)"]
        UMA17Client["UMA17Client\n(Adapter)"]
        SENASAClient["SENASAClient\n(Adapter)"]
        HL7Client["HL7Client\n(Adapter)"]
        MLClient["MLClient\n(Adapter)"]
    end

    Controller --> Coord
    WebAdapter --> Coord

    Coord --> ValAtrib
    Coord --> GestorVer
    Coord --> GestorSnap
    Coord --> GestorDelta
    Coord --> GestorAlert
    Coord --> DetAnom
    Coord --> DetTend
    Coord --> Sync15
    Coord --> Sync17
    Coord --> NotifSEN
    Coord --> AuditMgr
    Coord --> EventPub
    Coord --> SealMgr
    Coord --> FirmaVal
    Coord --> ExportHist
    Coord --> FallbackMgr
    Coord --> JobSched
    Coord --> Reconcil
    Coord --> FHIRConv
    Coord --> GestorJust

    ValAtrib --> VOs
    GestorVer --> Version
    GestorSnap --> Snapshot
    GestorDelta --> Delta
    GestorAlert --> AlertaAnom
    GestorAlert --> AlertaTend
    DetAnom --> MLClient
    DetTend --> MLClient
    Sync15 --> UMA15Client
    Sync17 --> UMA17Client
    NotifSEN --> SENASAClient
    AuditMgr --> KizushiClient
    SealMgr --> KizushiClient
    FirmaVal --> SHUGOClient
    ExportHist --> FHIRConv
    FHIRConv --> HL7Client
    Coord --> RepoPorts

    RepoPorts <|.. PgRepo
    EventPub <|.. KafkaPub

    classDef interface fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef application fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef domain fill:#B2945B,stroke:#7A653D,color:#fff
    classDef infrastructure fill:#B25B68,stroke:#7A3D45,color:#fff

    class Controller,WebAdapter interface
    class Coord,ValAtrib,GestorVer,GestorSnap,GestorDelta,GestorAlert,DetAnom,DetTend,Sync15,Sync17,NotifSEN,AuditMgr,EventPub,SealMgr,FirmaVal,ExportHist,FallbackMgr,JobSched,Reconcil,FHIRConv,GestorJust application
    class Atributo,Version,Snapshot,Delta,AlertaAnom,AlertaTend,VOs,Events,RepoPorts domain
    class PgRepo,KafkaPub,KizushiClient,SHUGOClient,UMA15Client,UMA17Client,SENASAClient,HL7Client,MLClient infrastructure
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
    class AtributoVersionado {
        <<Aggregate Root>>
        -UUID id
        -UUID equinoId
        -TipoAtributoEnum tipoAtributo
        -string nombreAtributo
        -ValorAtributo valorActual
        -UnidadMedida unidadMedida
        -RangoValido rangoValido
        -PeriodoVigencia periodoVigencia
        -EstadoAtributoEnum estado
        -UUID tenantId
        -integer version
        -DateTime createdAt
        -DateTime updatedAt
        -Version[] versiones
        -AlertaAnomalia[] alertasAnomalias
        -AlertaTendencia[] alertasTendencias
        -DomainEvent[] domainEvents
        +load(id, repo) Promise~Result~
        +crearVersion(valor, unidad, validFrom, actor, firma, justificacion) Result~Version~
        +restaurarVersion(versionId, actor, firma, justificacion) Result~Version~
        +consultarVersion(fecha) Result~Version~
        +consultarHistorial() Result~Version[]~
        +compararVersiones(versionId1, versionId2) Result~Comparacion~
        +generarAlertaAnomalia(valor, umbrales) Result~AlertaAnomalia~
        +generarAlertaTendencia(historial, patron) Result~AlertaTendencia~
        +exportarHistorial(formato, rangoFechas) Result~ExportFile~
        +sincronizarConUMA15() Result~void~
        +sincronizarConUMA17() Result~void~
        +notificarSENASA() Result~void~
        +getEvents() DomainEvent[]
        +clearEvents() void
    }

    class Version {
        <<Entity>>
        -UUID id
        -UUID atributoId
        -integer numeroVersion
        -Snapshot? snapshot
        -Delta? delta
        -FirmaDigital? firmaDigital
        -Justificacion? justificacion
        -AuditEntry auditEntry
        -DateTime validFrom
        -DateTime? validTo
        -EstadoVersionEnum estado
        -DID actorDID
        -UUID tenantId
        +crear(atributoId, numero, snapshot, delta, firma, justificacion, validFrom, actorDID) Result~Version~
        +cerrar(validTo) Result~void~
        +esVigente() boolean
        +obtenerValor() Result~ValorAtributo~
    }

    class Snapshot {
        <<Entity>>
        -UUID id
        -JSONB valorCompleto
        -UnidadMedida unidadMedida
        -DateTime fechaSnapshot
        -UUID tenantId
        +crear(valorCompleto, unidadMedida, fechaSnapshot) Result~Snapshot~
    }

    class Delta {
        <<Entity>>
        -UUID id
        -JSONB cambios
        -TipoCambioEnum tipoCambio
        -DateTime fechaDelta
        -UUID tenantId
        +crear(cambios, tipoCambio, fechaDelta) Result~Delta~
        +aplicarA(snapshot) Result~ValorAtributo~
    }

    class AlertaAnomalia {
        <<Entity>>
        -UUID id
        -UUID atributoId
        -UUID configuracionUmbralesId
        -TipoAlertaEnum tipoAlerta
        -SeveridadAlertaEnum severidad
        -string descripcion
        -DateTime fechaDeteccion
        -boolean resuelta
        -UUID tenantId
        +crear(atributoId, configuracionId, tipo, severidad, descripcion, fecha) Result~AlertaAnomalia~
        +resolver() Result~void~
    }

    class AlertaTendencia {
        <<Entity>>
        -UUID id
        -UUID atributoId
        -UUID patronTendenciaId
        -TipoAlertaEnum tipoAlerta
        -SeveridadAlertaEnum severidad
        -string descripcion
        -DateTime fechaDeteccion
        -boolean resuelta
        -UUID tenantId
        +crear(atributoId, patronId, tipo, severidad, descripcion, fecha) Result~AlertaTendencia~
        +resolver() Result~void~
    }

    class ValorAtributo {
        <<Value Object>>
        -JSONB valor
        -TipoDatoEnum tipoDato
        +crear(valor, tipoDato) Result~ValorAtributo~
        +estaEnRango(rango) boolean
        +convertirA(unidad) Result~ValorAtributo~
    }

    class UnidadMedida {
        <<Value Object>>
        -string codigoUCUM
        -string nombre
        -string simbolo
        +crear(codigoUCUM, nombre, simbolo) Result~UnidadMedida~
        +esCompatible(tipoAtributo) boolean
        +convertirDeA(valor, unidadDestino) Result~ValorAtributo~
    }

    class RangoValido {
        <<Value Object>>
        -JSONB rangoMinimo
        -JSONB rangoMaximo
        -string especie
        -string raza
        -integer edadMinima
        -integer edadMaxima
        +crear(rangoMin, rangoMax, especie, raza, edadMin, edadMax) Result~RangoValido~
        +contiene(valor) boolean
    }

    class PeriodoVigencia {
        <<Value Object>>
        -DateTime validFrom
        -DateTime? validTo
        -boolean esVigente
        +crear(validFrom, validTo) Result~PeriodoVigencia~
        +esVigenteEn(fecha) boolean
        +seSuperponeCon(otro) boolean
    }

    class FirmaDigital {
        <<Value Object>>
        -string algoritmo
        -string valorFirma
        -string certificado
        -DateTime fechaFirma
        -DID actorDID
        +crear(algoritmo, valor, certificado, fecha, actorDID) Result~FirmaDigital~
        +esValida() boolean
        +verificar(datos) boolean
    }

    class Justificacion {
        <<Value Object>>
        -string textoCifrado
        -integer longitud
        -string checksum
        +crear(texto) Promise~Result~
        +validarLongitud() boolean
        +descifrar(clave) Promise~Result~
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

    class ConfiguracionUmbrales {
        <<Value Object>>
        -TipoAtributoEnum tipoAtributo
        -JSONB umbrales
        -boolean activa
        +crear(tipoAtributo, umbrales, activa) Result~ConfiguracionUmbrales~
        +excedeUmbral(valor, historial) boolean
    }

    class PatronTendencia {
        <<Value Object>>
        -TipoPatronEnum tipoPatron
        -JSONB parametros
        -integer ventanaDias
        -boolean activo
        +crear(tipoPatron, parametros, ventanaDias, activo) Result~PatronTendencia~
        +detectar(historial) Result~AlertaTendencia~
    }

    class FHIRBundle {
        <<Value Object>>
        -string tipoRecurso
        -JSONB contenidoFHIR
        -DateTime fechaGeneracion
        +crear(tipoRecurso, contenidoFHIR, fechaGeneracion) Result~FHIRBundle~
        +validarSchema() boolean
    }

    class ExportFormat {
        <<Value Object>>
        -FormatoExportacionEnum formato
        -string extension
        -boolean soportado
        +crear(formato, extension, soportado) Result~ExportFormat~
        +esSoportado() boolean
    }

    class AtributoVersionadoEvent {
        <<Domain Event>>
        +UUID atributoId
        +UUID equinoId
        +ValorAtributo valor
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class VersionRestauradaEvent {
        <<Domain Event>>
        +UUID versionId
        +UUID atributoId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class AlertaAnomalaGeneradaEvent {
        <<Domain Event>>
        +UUID alertaId
        +UUID atributoId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class AlertaTendenciaGeneradaEvent {
        <<Domain Event>>
        +UUID alertaId
        +UUID atributoId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class SincronizacionCompletadaEvent {
        <<Domain Event>>
        +UUID atributoId
        +TipoSincronizacionEnum tipo
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class HistorialExportadoEvent {
        <<Domain Event>>
        +UUID atributoId
        +FormatoExportacionEnum formato
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class AtributoVersionadoRepository {
        <<Port>>
        +save(atributo) Promise~Result~
        +findById(id) Promise~Result~
        +findByEquinoId(equinoId) Promise~Result~
        +findActivosByEquinoId(equinoId) Promise~Result~
    }

    class VersionRepository {
        <<Port>>
        +save(version) Promise~Result~
        +findById(id) Promise~Result~
        +findByAtributoId(atributoId) Promise~Result~
        +findVigenteByAtributoId(atributoId) Promise~Result~
        +findAsOfDate(atributoId, fecha) Promise~Result~
    }

    class AlertaRepository {
        <<Port>>
        +save(alerta) Promise~Result~
        +findById(id) Promise~Result~
        +findByAtributoId(atributoId) Promise~Result~
        +findPendientes() Promise~Result~
    }

    AtributoVersionado "1" *-- "0..*" Version
    AtributoVersionado "1" *-- "0..*" AlertaAnomalia
    AtributoVersionado "1" *-- "0..*" AlertaTendencia
    AtributoVersionado "1" -- "1" ValorAtributo
    AtributoVersionado "1" -- "1" UnidadMedida
    AtributoVersionado "1" -- "1" RangoValido
    AtributoVersionado "1" -- "1" PeriodoVigencia
    Version "1" -- "0..1" Snapshot
    Version "1" -- "0..1" Delta
    Version "1" -- "0..1" FirmaDigital
    Version "1" -- "0..1" Justificacion
    Version "1" -- "1" AuditEntry
    AuditEntry "1" -- "1" FirmaHibrida
    AlertaAnomalia "1" -- "1" ConfiguracionUmbrales
    AlertaTendencia "1" -- "1" PatronTendencia
    ExportFormat "1" -- "1" FHIRBundle

    AtributoVersionado ..> AtributoVersionadoEvent
    AtributoVersionado ..> VersionRestauradaEvent
    AtributoVersionado ..> AlertaAnomalaGeneradaEvent
    AtributoVersionado ..> AlertaTendenciaGeneradaEvent
    AtributoVersionado ..> SincronizacionCompletadaEvent
    AtributoVersionado ..> HistorialExportadoEvent

    note for AtributoVersionado "Aggregate Root:\n- Controla gestion de atributos versionados\n- Valida rangos, unidades, coherencia\n- Emite eventos\n- Firma con PQC + LTV\n- Integra con UMA-15/17/SENASA\n- Maneja versionado temporal\n- Procesa asincronamente\n- Exporta en HL7 FHIR"
    note for Version "Version:\n- Snapshot para primera version\n- Delta para versiones posteriores\n- Firma digital para criticos\n- Justificacion cifrada\n- Estados: Borrador, Vigente, Cerrada, Restaurada, Invalidada"
    note for AlertaAnomalia "Alerta Anomalia:\n- Detectada por ML\n- Notificacion automatica\n- Revision veterinaria"
    note for AlertaTendencia "Alerta Tendencia:\n- Detectada por ML\n- Proactiva\n- Revision veterinaria"
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | AtributoVersionado |
| **Domain** | Entity | 5 | Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia |
| **Domain** | Value Object | 12 | ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat |
| **Domain** | Domain Event | 6 | AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado |
| **Domain** | Repository Port | 3 | AtributoVersionadoRepository, VersionRepository, AlertaRepository |
| **Application** | Coordinator | 1 | AtributoCoordinator |
| **Application** | Validators | 4 | ValidadorAtributos, FirmaDigitalValidator, GestorJustificaciones, ValidadorRangos |
| **Application** | Managers | 8 | GestorVersiones, GestorSnapshots, GestorDeltas, GestorAlertas, AuditTrailManager, SealingManager, FallbackManager, JobScheduler |
| **Application** | Services | 8 | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, EventPublisher, NotificationService, ReconciliationService, ExportadorHistorial, FHIRConverter |
| **Application** | ML Detectors | 2 | DetectorAnomalias, DetectorTendencias |
| **Application** | Factories | 3 | AtributoVersionadoFactory, VersionFactory, AlertaFactory |
| **Application** | Specifications | 4 | ValorEnRango, UnidadCompatible, CoherenciaTemporal, CoherenciaEntreAtributos |
| **Application** | DTOs | 6 | CrearVersionCommand, VersionResponse, HistorialResponse, ComparacionResponse, ExportFile, ActualizacionMasivaCommand |
| **Interface** | Controller | 1 | AtributoController |
| **Interface** | DTOs | 3 | CrearVersionDTO, RestaurarVersionDTO, ExportCommand |
| **Infrastructure** | Repository Adapters | 3 | PostgreSQLAtributoRepository, PostgreSQLVersionRepository, PostgreSQLAlertaRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 9 | UMA15Client, UMA17Client, SENASAClient, KIZUSHIClient, SHUGOClient, HITOClient, HL7Client, MLClient, JobSchedulerAdapter |
| **TOTAL** | — | **~80** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: AtributoVersionado

```typescript
// domain/entities/atributo-versionado.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { ValorAtributo } from '../value-objects/valor-atributo.vo';
import { UnidadMedida } from '../value-objects/unidad-medida.vo';
import { RangoValido } from '../value-objects/rango-valido.vo';
import { PeriodoVigencia } from '../value-objects/periodo-vigencia.vo';
import { FirmaDigital } from '../value-objects/firma-digital.vo';
import { Justificacion } from '../value-objects/justificacion.vo';
import { Version } from './version.entity';
import { AlertaAnomalia } from './alerta-anomalia.entity';
import { AlertaTendencia } from './alerta-tendencia.entity';
import { AtributoVersionadoEvent } from '../events/atributo-versionado.event';
import { VersionRestauradaEvent } from '../events/version-restaurada.event';
import { AlertaAnomalaGeneradaEvent } from '../events/alerta-anomala-generada.event';
import { AlertaTendenciaGeneradaEvent } from '../events/alerta-tendencia-generada.event';
import { SincronizacionCompletadaEvent } from '../events/sincronizacion-completada.event';
import { HistorialExportadoEvent } from '../events/historial-exportado.event';

export class AtributoVersionado extends AggregateRoot {
  private constructor(props: AtributoVersionadoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: AtributoVersionadoRepository): Promise<Result<AtributoVersionado, Error>> {
    const atributoResult = await repo.findById(id);
    if (atributoResult.isFailure) return Result.fail(atributoResult.error);
    
    return Result.ok(atributoResult.value);
  }
  
  public crearVersion(
    valor: ValorAtributo,
    unidad: UnidadMedida,
    validFrom: DateTime,
    actor: ActorContext,
    firmaDigital: FirmaDigital | null,
    justificacion: Justificacion | null
  ): Result<Version, Error> {
    // INV-UC10-001: Valor en rango
    if (!valor.estaEnRango(this.rangoValido)) {
      return Result.fail(new ValorFueraDeRangoError(valor, this.rangoValido));
    }
    
    // INV-UC10-002: Unidad compatible
    if (!unidad.esCompatible(this.tipoAtributo)) {
      return Result.fail(new UnidadIncompatibleError(unidad, this.tipoAtributo));
    }
    
    // INV-UC10-004: Firma digital válida para críticos
    if (this.esCritico() && (!firmaDigital || !firmaDigital.esValida())) {
      return Result.fail(new FirmaDigitalInvalidaError());
    }
    
    // INV-UC10-005: Justificación obligatoria para críticos
    if (this.esCritico() && (!justificacion || justificacion.longitud < 30)) {
      return Result.fail(new JustificacionInsuficienteError());
    }
    
    // Crear versión
    const version = Version.crear(
      this.id,
      this.versiones.length + 1,
      this.versiones.length === 0 ? Snapshot.crear(valor) : null,
      this.versiones.length > 0 ? Delta.crear(this.versiones[this.versiones.length - 1].obtenerValor(), valor) : null,
      firmaDigital,
      justificacion,
      validFrom,
      actor.did
    );
    if (version.isFailure) return Result.fail(version.error);
    
    // Cerrar versión anterior
    if (this.versiones.length > 0) {
      const versionAnterior = this.versiones[this.versiones.length - 1];
      versionAnterior.cerrar(validFrom);
    }
    
    this.versiones.push(version.value);
    this.valorActual = valor;
    this.periodoVigencia = PeriodoVigencia.crear(validFrom, null);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new AtributoVersionadoEvent({
      atributoId: this.id,
      equinoId: this.equinoId,
      valor: valor,
      timestamp: new Date(),
    }));
    
    return Result.ok(version.value);
  }
  
  public restaurarVersion(
    versionId: UUID,
    actor: ActorContext,
    firmaDigital: FirmaDigital,
    justificacion: Justificacion
  ): Result<Version, Error> {
    const versionARestaurar = this.versiones.find(v => v.id === versionId);
    if (!versionARestaurar) {
      return Result.fail(new VersionNoEncontradaError(versionId));
    }
    
    // INV-UC10-004: Firma digital válida
    if (!firmaDigital.esValida()) {
      return Result.fail(new FirmaDigitalInvalidaError());
    }
    
    // INV-UC10-005: Justificación obligatoria
    if (justificacion.longitud < 30) {
      return Result.fail(new JustificacionInsuficienteError());
    }
    
    // Crear nueva versión con datos históricos
    const nuevaVersion = Version.crear(
      this.id,
      this.versiones.length + 1,
      versionARestaurar.snapshot,
      null, // Delta no aplica para restauración directa
      firmaDigital,
      justificacion,
      new Date(),
      actor.did
    );
    if (nuevaVersion.isFailure) return Result.fail(nuevaVersion.error);
    
    // Cerrar versión actual
    if (this.versiones.length > 0) {
      const versionActual = this.versiones[this.versiones.length - 1];
      versionActual.cerrar(new Date());
    }
    
    this.versiones.push(nuevaVersion.value);
    this.valorActual = versionARestaurar.obtenerValor();
    this.periodoVigencia = PeriodoVigencia.crear(new Date(), null);
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new VersionRestauradaEvent({
      versionId: nuevaVersion.value.id,
      atributoId: this.id,
      timestamp: new Date(),
    }));
    
    return Result.ok(nuevaVersion.value);
  }
  
  public consultarVersion(fecha: DateTime): Result<Version, Error> {
    const version = this.versiones.find(v => 
      v.validFrom <= fecha && (v.validTo === null || v.validTo > fecha)
    );
    
    if (!version) {
      return Result.fail(new VersionNoEncontradaEnFechaError(fecha));
    }
    
    return Result.ok(version);
  }
  
  public consultarHistorial(): Result<Version[], Error> {
    return Result.ok(this.versiones);
  }
  
  public compararVersiones(versionId1: UUID, versionId2: UUID): Result<ComparacionVersiones, Error> {
    const version1 = this.versiones.find(v => v.id === versionId1);
    const version2 = this.versiones.find(v => v.id === versionId2);
    
    if (!version1 || !version2) {
      return Result.fail(new VersionNoEncontradaError(versionId1 || versionId2));
    }
    
    const comparacion = ComparacionVersiones.crear(version1, version2);
    return Result.ok(comparacion);
  }
  
  public generarAlertaAnomalia(valor: ValorAtributo, umbrales: ConfiguracionUmbrales): Result<AlertaAnomalia, Error> {
    if (!umbrales.excedeUmbral(valor, this.versiones)) {
      return Result.fail(new NoAnomaliaDetectadaError());
    }
    
    const alerta = AlertaAnomalia.crear(
      this.id,
      umbrales.id,
      TipoAlertaEnum.CambioAnomalo,
      SeveridadAlertaEnum.Alta,
      `Cambio anómalo detectado: ${valor.valor}`,
      new Date()
    );
    if (alerta.isFailure) return Result.fail(alerta.error);
    
    this.alertasAnomalias.push(alerta.value);
    
    this.addEvent(new AlertaAnomalaGeneradaEvent({
      alertaId: alerta.value.id,
      atributoId: this.id,
      timestamp: new Date(),
    }));
    
    return Result.ok(alerta.value);
  }
  
  public generarAlertaTendencia(historial: Version[], patron: PatronTendencia): Result<AlertaTendencia, Error> {
    const alerta = patron.detectar(historial);
    if (alerta.isFailure) return Result.fail(alerta.error);
    
    this.alertasTendencias.push(alerta.value);
    
    this.addEvent(new AlertaTendenciaGeneradaEvent({
      alertaId: alerta.value.id,
      atributoId: this.id,
      timestamp: new Date(),
    }));
    
    return Result.ok(alerta.value);
  }
  
  public exportarHistorial(formato: FormatoExportacionEnum, rangoFechas: PeriodoVigencia): Result<ExportFile, Error> {
    // Implementación de exportación
    return Result.ok(new ExportFile(formato, rangoFechas));
  }
  
  public esCritico(): boolean {
    return [TipoAtributoEnum.Peso, TipoAtributoEnum.CondicionCorporal, TipoAtributoEnum.TratamientoActivo].includes(this.tipoAtributo);
  }
  
  private validateInvariants(): void {
    // INV-UC10-001: Valor en rango
    if (!this.valorActual.estaEnRango(this.rangoValido)) {
      throw new InvarianteVioladoError(`Valor fuera de rango: ${this.valorActual.valor}`);
    }
    
    // INV-UC10-002: Unidad compatible
    if (!this.unidadMedida.esCompatible(this.tipoAtributo)) {
      throw new InvarianteVioladoError(`Unidad incompatible: ${this.unidadMedida.codigoUCUM}`);
    }
    
    // INV-UC10-003: Coherencia temporal
    if (!this.periodoVigencia.esValido()) {
      throw new InvarianteVioladoError('Período de vigencia inválido');
    }
    
    // INV-UC10-010: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
    
    // INV-UC10-011: Equino válido
    if (!this.equinoId) {
      throw new InvarianteVioladoError(`equinoId es obligatorio`);
    }
    
    // INV-UC10-012: No superposición de versiones
    if (this.versiones.haySuperposicion()) {
      throw new InvarianteVioladoError('Superposición de períodos de vigencia');
    }
    
    // INV-UC10-013: Versión vigente única
    const vigentes = this.versiones.filter(v => v.validTo === null);
    if (vigentes.length > 1) {
      throw new InvarianteVioladoError('Solo una versión puede estar vigente');
    }
  }
}
```

### 6.2. Entity: Version

```typescript
// domain/entities/version.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { Snapshot } from './snapshot.entity';
import { Delta } from './delta.entity';
import { FirmaDigital } from '../value-objects/firma-digital.vo';
import { Justificacion } from '../value-objects/justificacion.vo';
import { AuditEntry } from '../value-objects/audit-entry.vo';
import { ValorAtributo } from '../value-objects/valor-atributo.vo';
import { EstadoVersionEnum } from '../value-objects/estado-version.enum';

export class Version extends Entity {
  private constructor(props: VersionProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    atributoId: UUID,
    numeroVersion: integer,
    snapshot: Snapshot | null,
    delta: Delta | null,
    firmaDigital: FirmaDigital | null,
    justificacion: Justificacion | null,
    validFrom: DateTime,
    actorDID: DID
  ): Result<Version, Error> {
    // INV-VER-002: Snapshot para primera versión
    if (numeroVersion === 1 && snapshot === null) {
      return Result.fail(new SnapshotObligatorioParaPrimeraVersionError());
    }
    
    // INV-VER-003: Delta para versiones posteriores
    if (numeroVersion > 1 && delta === null) {
      return Result.fail(new DeltaObligatorioParaVersionesPosterioresError());
    }
    
    const version = new Version({
      id: uuidv4(),
      atributoId,
      numeroVersion,
      snapshot,
      delta,
      firmaDigital,
      justificacion,
      auditEntry: AuditEntry.crear(actorDID, 'VersionCreada', atributoId),
      validFrom,
      validTo: null,
      estado: EstadoVersionEnum.Vigente,
      actorDID,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(version);
  }
  
  public cerrar(validTo: DateTime): Result<void, Error> {
    if (this.estado !== EstadoVersionEnum.Vigente) {
      return Result.fail(new EstadoVersionInvalidoError(this.estado));
    }
    
    this.estado = EstadoVersionEnum.Cerrada;
    this.validTo = validTo;
    
    return Result.ok(undefined);
  }
  
  public esVigente(): boolean {
    return this.estado === EstadoVersionEnum.Vigente && this.validTo === null;
  }
  
  public obtenerValor(): Result<ValorAtributo, Error> {
    if (this.snapshot) {
      return Result.ok(this.snapshot.valorCompleto);
    }
    
    if (this.delta && this.snapshot) {
      return this.delta.aplicarA(this.snapshot);
    }
    
    return Result.fail(new ValorNoDisponibleError());
  }
  
  private validateInvariants(): void {
    // INV-VER-001: Número de versión secuencial
    if (this.numeroVersion < 1) {
      throw new InvarianteVioladoError('Número de versión debe ser >= 1');
    }
    
    // INV-VER-004: Período de vigencia válido
    if (this.validTo && this.validTo < this.validFrom) {
      throw new InvarianteVioladoError('valid_to debe ser >= valid_from');
    }
    
    // INV-VER-006: Firma digital para atributos críticos
    // (Se valida a nivel de Aggregate Root)
    
    // INV-VER-007: Justificación para atributos críticos
    // (Se valida a nivel de Aggregate Root)
  }
}
```

### 6.3. Entity: Snapshot

```typescript
// domain/entities/snapshot.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { ValorAtributo } from '../value-objects/valor-atributo.vo';
import { UnidadMedida } from '../value-objects/unidad-medida.vo';

export class Snapshot extends Entity {
  private constructor(props: SnapshotProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    valorCompleto: ValorAtributo,
    unidadMedida: UnidadMedida,
    fechaSnapshot: DateTime
  ): Result<Snapshot, Error> {
    const snapshot = new Snapshot({
      id: uuidv4(),
      valorCompleto,
      unidadMedida,
      fechaSnapshot,
      tenantId: uuidv4(),
    });
    
    return Result.ok(snapshot);
  }
  
  private validateInvariants(): void {
    // INV-SNAP-001: Valor completo no vacío
    if (!this.valorCompleto) {
      throw new InvarianteVioladoError('Valor completo es obligatorio');
    }
    
    // INV-SNAP-002: Unidad de medida válida
    if (!this.unidadMedida.esValida()) {
      throw new InvarianteVioladoError('Unidad de medida inválida');
    }
  }
}
```

### 6.4. Entity: Delta

```typescript
// domain/entities/delta.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { ValorAtributo } from '../value-objects/valor-atributo.vo';
import { Snapshot } from './snapshot.entity';
import { TipoCambioEnum } from '../value-objects/tipo-cambio.enum';

export class Delta extends Entity {
  private constructor(props: DeltaProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    valorAnterior: ValorAtributo,
    valorNuevo: ValorAtributo,
    tipoCambio: TipoCambioEnum,
    fechaDelta: DateTime
  ): Result<Delta, Error> {
    const cambios = {
      anterior: valorAnterior.valor,
      nuevo: valorNuevo.valor,
      diferencia: valorNuevo.valor - valorAnterior.valor,
      porcentaje: ((valorNuevo.valor - valorAnterior.valor) / valorAnterior.valor) * 100,
    };
    
    const delta = new Delta({
      id: uuidv4(),
      cambios,
      tipoCambio,
      fechaDelta,
      tenantId: uuidv4(),
    });
    
    return Result.ok(delta);
  }
  
  public aplicarA(snapshot: Snapshot): Result<ValorAtributo, Error> {
    // Lógica para aplicar delta al snapshot y reconstruir el valor
    const valorReconstruido = {
      ...snapshot.valorCompleto.valor,
      ...this.cambios.nuevo,
    };
    
    return Result.ok(ValorAtributo.crear(valorReconstruido, snapshot.valorCompleto.tipoDato));
  }
  
  private validateInvariants(): void {
    // INV-DELTA-001: Cambios no vacíos
    if (!this.cambios) {
      throw new InvarianteVioladoError('Cambios son obligatorios');
    }
    
    // INV-DELTA-002: Tipo de cambio válido
    if (!Object.values(TipoCambioEnum).includes(this.tipoCambio)) {
      throw new InvarianteVioladoError(`Tipo de cambio inválido: ${this.tipoCambio}`);
    }
  }
}
```

### 6.5. Entity: AlertaAnomalia

```typescript
// domain/entities/alerta-anomalia.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoAlertaEnum } from '../value-objects/tipo-alerta.enum';
import { SeveridadAlertaEnum } from '../value-objects/severidad-alerta.enum';

export class AlertaAnomalia extends Entity {
  private constructor(props: AlertaAnomaliaProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    atributoId: UUID,
    configuracionUmbralesId: UUID,
    tipoAlerta: TipoAlertaEnum,
    severidad: SeveridadAlertaEnum,
    descripcion: string,
    fechaDeteccion: DateTime
  ): Result<AlertaAnomalia, Error> {
    // INV-ALERT-ANOM-001: Configuración de umbrales obligatoria
    if (!configuracionUmbralesId) {
      return Result.fail(new ConfiguracionUmbralesObligatoriaError());
    }
    
    // INV-ALERT-ANOM-002: Descripción no vacía
    if (!descripcion || descripcion.length === 0) {
      return Result.fail(new DescripcionVaciaError());
    }
    
    const alerta = new AlertaAnomalia({
      id: uuidv4(),
      atributoId,
      configuracionUmbralesId,
      tipoAlerta,
      severidad,
      descripcion,
      fechaDeteccion,
      resuelta: false,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(alerta);
  }
  
  public resolver(): Result<void, Error> {
    if (this.resuelta) {
      return Result.fail(new AlertaYaResueltaError());
    }
    
    this.resuelta = true;
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-ALERT-ANOM-003: Fecha de detección válida
    if (this.fechaDeteccion > new Date()) {
      throw new InvarianteVioladoError('Fecha de detección no puede ser futura');
    }
  }
}
```

### 6.6. Entity: AlertaTendencia

```typescript
// domain/entities/alerta-tendencia.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoAlertaEnum } from '../value-objects/tipo-alerta.enum';
import { SeveridadAlertaEnum } from '../value-objects/severidad-alerta.enum';

export class AlertaTendencia extends Entity {
  private constructor(props: AlertaTendenciaProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    atributoId: UUID,
    patronTendenciaId: UUID,
    tipoAlerta: TipoAlertaEnum,
    severidad: SeveridadAlertaEnum,
    descripcion: string,
    fechaDeteccion: DateTime
  ): Result<AlertaTendencia, Error> {
    // INV-ALERT-TEND-001: Patrón de tendencia obligatorio
    if (!patronTendenciaId) {
      return Result.fail(new PatronTendenciaObligatorioError());
    }
    
    // INV-ALERT-TEND-002: Descripción no vacía
    if (!descripcion || descripcion.length === 0) {
      return Result.fail(new DescripcionVaciaError());
    }
    
    const alerta = new AlertaTendencia({
      id: uuidv4(),
      atributoId,
      patronTendenciaId,
      tipoAlerta,
      severidad,
      descripcion,
      fechaDeteccion,
      resuelta: false,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(alerta);
  }
  
  public resolver(): Result<void, Error> {
    if (this.resuelta) {
      return Result.fail(new AlertaYaResueltaError());
    }
    
    this.resuelta = true;
    
    return Result.ok(undefined);
  }
  
  private validateInvariants(): void {
    // INV-ALERT-TEND-003: Fecha de detección válida
    if (this.fechaDeteccion > new Date()) {
      throw new InvarianteVioladoError('Fecha de detección no puede ser futura');
    }
  }
}
```

### 6.7. Value Objects Clave

#### **ValorAtributo**

```typescript
// domain/value-objects/valor-atributo.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { RangoValido } from './rango-valido.vo';
import { UnidadMedida } from './unidad-medida.vo';
import { TipoDatoEnum } from './tipo-dato.enum';

export class ValorAtributo extends ValueObject<ValorAtributoProps> {
  private constructor(props: ValorAtributoProps) {
    super(props);
  }
  
  public static crear(
    valor: any,
    tipoDato: TipoDatoEnum
  ): Result<ValorAtributo, Error> {
    // Validar tipo de dato
    if (!Object.values(TipoDatoEnum).includes(tipoDato)) {
      return Result.fail(new TipoDatoInvalidoError(tipoDato));
    }
    
    return Result.ok(new ValorAtributo({
      valor,
      tipoDato,
    }));
  }
  
  public estaEnRango(rango: RangoValido): boolean {
    if (this.props.tipoDato !== TipoDatoEnum.Numerico) {
      return true; // Solo validar rangos para numéricos
    }
    
    const valorNum = Number(this.props.valor);
    const min = Number(rango.rangoMinimo);
    const max = Number(rango.rangoMaximo);
    
    return valorNum >= min && valorNum <= max;
  }
  
  public convertirA(unidadDestino: UnidadMedida): Result<ValorAtributo, Error> {
    // Lógica de conversión UCUM
    const factorConversion = unidadDestino.obtenerFactorConversion(this.props.unidadMedida);
    const valorConvertido = this.props.valor * factorConversion;
    
    return Result.ok(new ValorAtributo({
      valor: valorConvertido,
      tipoDato: this.props.tipoDato,
      unidadMedida: unidadDestino,
    }));
  }
  
  public equals(other: ValorAtributo): boolean {
    return this.props.valor === other.props.valor &&
           this.props.tipoDato === other.props.tipoDato &&
           this.props.unidadMedida.equals(other.props.unidadMedida);
  }
}
```

#### **PeriodoVigencia**

```typescript
// domain/value-objects/periodo-vigencia.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class PeriodoVigencia extends ValueObject<PeriodoVigenciaProps> {
  private constructor(props: PeriodoVigenciaProps) {
    super(props);
  }
  
  public static crear(
    validFrom: DateTime,
    validTo: DateTime | null
  ): Result<PeriodoVigencia, Error> {
    // Validar coherencia temporal
    if (validTo && validTo < validFrom) {
      return Result.fail(new PeriodoVigenciaInvalidoError(validFrom, validTo));
    }
    
    return Result.ok(new PeriodoVigencia({
      validFrom,
      validTo,
      esVigente: validTo === null || validTo > new Date(),
    }));
  }
  
  public esVigenteEn(fecha: DateTime): boolean {
    return this.props.validFrom <= fecha && 
           (this.props.validTo === null || this.props.validTo > fecha);
  }
  
  public seSuperponeCon(otro: PeriodoVigencia): boolean {
    return !(this.props.validTo < otro.props.validFrom || 
             this.props.validFrom > otro.props.validTo);
  }
  
  public esValido(): boolean {
    return this.props.validFrom < (this.props.validTo || new Date());
  }
  
  public equals(other: PeriodoVigencia): boolean {
    return this.props.validFrom.getTime() === other.props.validFrom.getTime() &&
           (this.props.validTo?.getTime() || null) === (other.props.validTo?.getTime() || null);
  }
}
```

#### **FirmaDigital**

```typescript
// domain/value-objects/firma-digital.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';

export class FirmaDigital extends ValueObject<FirmaDigitalProps> {
  private constructor(props: FirmaDigitalProps) {
    super(props);
  }
  
  public static crear(
    algoritmo: string,
    valorFirma: string,
    certificado: string,
    fechaFirma: DateTime,
    actorDID: DID
  ): Result<FirmaDigital, Error> {
    // Validar algoritmo
    if (!['Ed25519', 'ML-DSA-65'].includes(algoritmo)) {
      return Result.fail(new AlgoritmoFirmaInvalidoError(algoritmo));
    }
    
    // Validar certificado (no expirado, no revocado)
    // ... lógica de validación de certificado ...
    
    return Result.ok(new FirmaDigital({
      algoritmo,
      valorFirma,
      certificado,
      fechaFirma,
      actorDID,
    }));
  }
  
  public esValida(): boolean {
    // Validar que el certificado no esté expirado ni revocado
    return this.props.fechaFirma <= new Date() && 
           this.validarCertificado();
  }
  
  public verificar(datos: any): boolean {
    // Verificar firma contra datos
    return crypto.verify(
      this.props.algoritmo,
      Buffer.from(JSON.stringify(datos)),
      this.props.certificado,
      Buffer.from(this.props.valorFirma, 'hex')
    );
  }
  
  private validarCertificado(): boolean {
    // Lógica de validación de certificado X.509
    return true; // Simplificado para el ejemplo
  }
  
  public equals(other: FirmaDigital): boolean {
    return this.props.valorFirma === other.props.valorFirma &&
           this.props.certificado === other.props.certificado;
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
    if (texto.length < 30) {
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
    return this.props.longitud >= 30 && this.props.longitud <= 1000;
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

### 6.8. Domain Events

```typescript
// domain/events/atributo-versionado.event.ts
import { DomainEvent } from '../base/domain-event';
import { ValorAtributo } from '../value-objects/valor-atributo.vo';

export class AtributoVersionadoEvent extends DomainEvent {
  constructor(
    public readonly atributoId: UUID,
    public readonly equinoId: UUID,
    public readonly valor: ValorAtributo,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.atributo.versionado',
      source: `/uma/atributos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        atributoId: this.atributoId,
        equinoId: this.equinoId,
        valor: {
          valor: this.valor.valor,
          tipoDato: this.valor.tipoDato,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/version-restaurada.event.ts
export class VersionRestauradaEvent extends DomainEvent {
  constructor(
    public readonly versionId: UUID,
    public readonly atributoId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.version.restaurada',
      source: `/uma/atributos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        versionId: this.versionId,
        atributoId: this.atributoId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/alerta-anomala-generada.event.ts
export class AlertaAnomalaGeneradaEvent extends DomainEvent {
  constructor(
    public readonly alertaId: UUID,
    public readonly atributoId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.alerta.anomala.generada',
      source: `/uma/atributos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        alertaId: this.alertaId,
        atributoId: this.atributoId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/alerta-tendencia-generada.event.ts
export class AlertaTendenciaGeneradaEvent extends DomainEvent {
  constructor(
    public readonly alertaId: UUID,
    public readonly atributoId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.alerta.tendencia.generada',
      source: `/uma/atributos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        alertaId: this.alertaId,
        atributoId: this.atributoId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/sincronizacion-completada.event.ts
export class SincronizacionCompletadaEvent extends DomainEvent {
  constructor(
    public readonly atributoId: UUID,
    public readonly tipo: TipoSincronizacionEnum,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.sincronizacion.completada',
      source: `/uma/atributos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        atributoId: this.atributoId,
        tipo: this.tipo,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/historial-exportado.event.ts
export class HistorialExportadoEvent extends DomainEvent {
  constructor(
    public readonly atributoId: UUID,
    public readonly formato: FormatoExportacionEnum,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.historial.exportado',
      source: `/uma/atributos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        atributoId: this.atributoId,
        formato: this.formato,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.9. Repository Ports

```typescript
// domain/ports/atributo-versionado-repository.port.ts
export interface AtributoVersionadoRepository {
  save(atributo: AtributoVersionado, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<AtributoVersionado, Error>>;
  findByEquinoId(equinoId: UUID): Promise<Result<AtributoVersionado[], Error>>;
  findActivosByEquinoId(equinoId: UUID): Promise<Result<AtributoVersionado[], Error>>;
  getVersion(id: UUID): Promise<Result<number, Error>>;
}

// domain/ports/version-repository.port.ts
export interface VersionRepository {
  save(version: Version, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Version, Error>>;
  findByAtributoId(atributoId: UUID): Promise<Result<Version[], Error>>;
  findVigenteByAtributoId(atributoId: UUID): Promise<Result<Version, Error>>;
  findAsOfDate(atributoId: UUID, fecha: DateTime): Promise<Result<Version, Error>>;
}

// domain/ports/alerta-repository.port.ts
export interface AlertaRepository {
  save(alerta: AlertaAnomalia | AlertaTendencia, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<AlertaAnomalia | AlertaTendencia, Error>>;
  findByAtributoId(atributoId: UUID): Promise<Result<(AlertaAnomalia | AlertaTendencia)[], Error>>;
  findPendientes(): Promise<Result<(AlertaAnomalia | AlertaTendencia)[], Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. AtributoCoordinator (Orchestrator)

```typescript
// application/services/atributo-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';
import { Version } from '../../domain/entities/version.entity';
import { AlertaAnomalia } from '../../domain/entities/alerta-anomalia.entity';
import { AlertaTendencia } from '../../domain/entities/alerta-tendencia.entity';
import { ValorAtributo } from '../../domain/value-objects/valor-atributo.vo';
import { UnidadMedida } from '../../domain/value-objects/unidad-medida.vo';
import { FirmaDigital } from '../../domain/value-objects/firma-digital.vo';
import { Justificacion } from '../../domain/value-objects/justificacion.vo';
import { CrearVersionCommand } from '../dtos/crear-version.command';
import { VersionResponse } from '../dtos/version-response.dto';
import { HistorialResponse } from '../dtos/historial-response.dto';
import { ComparacionResponse } from '../dtos/comparacion-response.dto';
import { ExportFile } from '../dtos/export-file.dto';
import { ActualizacionMasivaCommand } from '../dtos/actualizacion-masiva.command';

export class AtributoCoordinator {
  constructor(
    private readonly atributoRepo: AtributoVersionadoRepository,
    private readonly versionRepo: VersionRepository,
    private readonly alertaRepo: AlertaRepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly valAtributos: ValidadorAtributos,
    private readonly gestorVersiones: GestorVersiones,
    private readonly gestorSnapshots: GestorSnapshots,
    private readonly gestorDeltas: GestorDeltas,
    private readonly gestorAlertas: GestorAlertas,
    private readonly detectorAnomalias: DetectorAnomalias,
    private readonly detectorTendencias: DetectorTendencias,
    private readonly syncUMA15: SincronizadorUMA15,
    private readonly syncUMA17: SincronizadorUMA17,
    private readonly notifSENASA: NotificadorSENASA,
    private readonly auditMgr: AuditTrailManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly firmaVal: FirmaDigitalValidator,
    private readonly exportador: ExportadorHistorial,
    private readonly fallbackMgr: FallbackManager,
    private readonly jobSched: JobScheduler,
    private readonly reconciliation: ReconciliationService,
    private readonly fhirConv: FHIRConverter,
    private readonly gestorJust: GestorJustificaciones,
    private readonly uow: UnitOfWork
  ) {}
  
  public async crearVersion(
    command: CrearVersionCommand,
    actor: ActorContext
  ): Promise<Result<VersionResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:atributo:create'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Cargar atributo
      const atributoResult = await this.atributoRepo.findById(command.atributoId);
      if (atributoResult.isFailure) return Result.fail(atributoResult.error);
      const atributo = atributoResult.value;
      
      // 4. Crear valor y unidad
      const valorResult = ValorAtributo.crear(command.valor, command.tipoDato);
      if (valorResult.isFailure) return Result.fail(valorResult.error);
      const valor = valorResult.value;
      
      const unidadResult = UnidadMedida.crear(command.unidadCodigo, command.unidadNombre, command.unidadSimbolo);
      if (unidadResult.isFailure) return Result.fail(unidadResult.error);
      const unidad = unidadResult.value;
      
      // 5. Validar firma digital (si es crítico)
      if (atributo.esCritico()) {
        const firmaResult = await this.firmaVal.validateFirmaDigital(command.firmaDigital);
        if (firmaResult.isFailure) return Result.fail(firmaResult.error);
      }
      
      // 6. Validar justificación (si es crítico)
      let justificacion: Justificacion | null = null;
      if (atributo.esCritico()) {
        const justificacionResult = await this.gestorJust.validarJustificacion(command.justificacion);
        if (justificacionResult.isFailure) return Result.fail(justificacionResult.error);
        
        const cifrarResult = await this.gestorJust.cifrarJustificacion(command.justificacion);
        if (cifrarResult.isFailure) return Result.fail(cifrarResult.error);
        justificacion = cifrarResult.value;
      }
      
      // 7. Validar rangos y unidades
      const rangoResult = await this.valAtributos.validarRango(valor, atributo.rangoValido);
      if (rangoResult.isFailure) return Result.fail(rangoResult.error);
      
      const unidadResult2 = await this.valAtributos.validarUnidad(unidad, atributo.tipoAtributo);
      if (unidadResult2.isFailure) return Result.fail(unidadResult2.error);
      
      // 8. Validar coherencia temporal
      const periodoResult = PeriodoVigencia.crear(command.validFrom, null);
      if (periodoResult.isFailure) return Result.fail(periodoResult.error);
      
      const coherenciaTemporalResult = await this.valAtributos.validarCoherenciaTemporal(
        periodoResult.value,
        atributo.versiones
      );
      if (coherenciaTemporalResult.isFailure) return Result.fail(coherenciaTemporalResult.error);
      
      // 9. Validar coherencia entre atributos
      const atributosRelacionados = await this.atributoRepo.findByEquinoId(atributo.equinoId);
      const coherenciaAtributosResult = await this.valAtributos.validarCoherenciaEntreAtributos(
        [...atributosRelacionados.value, atributo]
      );
      if (coherenciaAtributosResult.isFailure) return Result.fail(coherenciaAtributosResult.error);
      
      // 10. Crear versión
      const versionResult = atributo.crearVersion(
        valor,
        unidad,
        command.validFrom,
        actor,
        command.firmaDigital ? FirmaDigital.crear(...) : null,
        justificacion
      );
      if (versionResult.isFailure) return Result.fail(versionResult.error);
      const version = versionResult.value;
      
      // 11. Persistir versión
      await this.versionRepo.save(version, tx);
      await this.atributoRepo.save(atributo, tx);
      
      // 12. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'AtributoVersionado',
        atributo.id
      );
      
      // 13. Emitir eventos
      const eventos = atributo.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 14. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 15. Sincronizar con UMA-15
      await this.syncUMA15.sincronizarAtributo(atributo);
      
      // 16. Sincronizar con UMA-17 (si es crítico)
      if (atributo.esCritico()) {
        await this.syncUMA17.sincronizarAtributo(atributo);
      }
      
      // 17. Notificar a SENASA (si es crítico)
      if (atributo.esCritico()) {
        await this.notifSENASA.notificarCambio(atributo);
      }
      
      // 18. Detectar anomalías
      const anomaliaResult = await this.detectorAnomalias.detectarAnomalia(atributo, valor);
      if (anomaliaResult.isSuccess) {
        atributo.alertasAnomalias.push(anomaliaResult.value);
        await this.alertaRepo.save(anomaliaResult.value, tx);
      }
      
      // 19. Detectar tendencias
      const tendenciaResult = await this.detectorTendencias.detectarTendencia(atributo);
      if (tendenciaResult.isSuccess) {
        atributo.alertasTendencias.push(tendenciaResult.value);
        await this.alertaRepo.save(tendenciaResult.value, tx);
      }
      
      // 20. Construir respuesta
      const response: VersionResponse = {
        id: version.id,
        atributoId: atributo.id,
        equinoId: atributo.equinoId,
        numeroVersion: version.numeroVersion,
        valor: {
          valor: version.obtenerValor().valor,
          unidad: version.unidadMedida.codigoUCUM,
        },
        periodoVigencia: {
          validFrom: version.validFrom,
          validTo: version.validTo,
        },
        actorDID: version.actorDID,
        audit_trail_ref: version.auditEntry.firmaPQC.ltvArchiveRef,
      };
      
      return Result.ok(response);
    });
  }
  
  // ... otros métodos (consultarVersion, consultarHistorial, restaurarVersion, exportarHistorial, actualizarMasivo) ...
}
```

### 7.2. ValidadorAtributos

```typescript
// application/services/validador-atributos.service.ts
import { Result } from '../../domain/base/result';
import { ValorAtributo } from '../../domain/value-objects/valor-atributo.vo';
import { UnidadMedida } from '../../domain/value-objects/unidad-medida.vo';
import { RangoValido } from '../../domain/value-objects/rango-valido.vo';
import { PeriodoVigencia } from '../../domain/value-objects/periodo-vigencia.vo';
import { Version } from '../../domain/entities/version.entity';
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';

export class ValidadorAtributos {
  constructor(
    private readonly rangoRepo: RangoValidoRepository,
    private readonly unidadRepo: UnidadMedidaRepository,
    private readonly auditLogger: AuditLogger
  ) {}

  public async validarRango(valor: ValorAtributo, rango: RangoValido): Promise<Result<boolean, Error>> {
    if (!valor.estaEnRango(rango)) {
      return Result.fail(new ValorFueraDeRangoError(valor, rango));
    }
    
    await this.auditLogger.log({
      type: 'RangoValidado',
      valor: valor.valor,
      rango: rango,
      timestamp: new Date(),
    });
    
    return Result.ok(true);
  }
  
  public async validarUnidad(unidad: UnidadMedida, tipoAtributo: TipoAtributoEnum): Promise<Result<boolean, Error>> {
    if (!unidad.esCompatible(tipoAtributo)) {
      return Result.fail(new UnidadIncompatibleError(unidad, tipoAtributo));
    }
    
    await this.auditLogger.log({
      type: 'UnidadValidada',
      unidad: unidad.codigoUCUM,
      tipoAtributo,
      timestamp: new Date(),
    });
    
    return Result.ok(true);
  }
  
  public async validarCoherenciaTemporal(periodo: PeriodoVigencia, versionesExistentes: Version[]): Promise<Result<boolean, Error>> {
    for (const version of versionesExistentes) {
      if (periodo.seSuperponeCon(version.periodoVigencia)) {
        return Result.fail(new SuperposicionTemporalError(periodo, version.periodoVigencia));
      }
    }
    
    await this.auditLogger.log({
      type: 'CoherenciaTemporalValidada',
      periodo: periodo,
      timestamp: new Date(),
    });
    
    return Result.ok(true);
  }
  
  public async validarCoherenciaEntreAtributos(atributos: AtributoVersionado[]): Promise<Result<boolean, Error>> {
    // Lógica de validación de coherencia entre atributos relacionados
    // Ej: Peso bajo + Condición corporal alta = advertencia
    
    const peso = atributos.find(a => a.tipoAtributo === TipoAtributoEnum.Peso);
    const condicionCorporal = atributos.find(a => a.tipoAtributo === TipoAtributoEnum.CondicionCorporal);
    
    if (peso && condicionCorporal) {
      const valorPeso = Number(peso.valorActual.valor);
      const valorCondicion = Number(condicionCorporal.valorActual.valor);
      
      if (valorPeso < 300 && valorCondicion > 7) {
        // Advertencia: Peso bajo pero condición corporal alta
        await this.auditLogger.log({
          type: 'IncoherenciaEntreAtributos',
          peso: valorPeso,
          condicionCorporal: valorCondicion,
          timestamp: new Date(),
        });
        
        return Result.fail(new IncoherenciaEntreAtributosError('Peso bajo con condición corporal alta'));
      }
    }
    
    return Result.ok(true);
  }
}
```

### 7.3. GestorVersiones

```typescript
// application/services/gestor-versiones.service.ts
import { Result } from '../../domain/base/result';
import { Version } from '../../domain/entities/version.entity';
import { Snapshot } from '../../domain/entities/snapshot.entity';
import { Delta } from '../../domain/entities/delta.entity';
import { ValorAtributo } from '../../domain/value-objects/valor-atributo.vo';
import { UnidadMedida } from '../../domain/value-objects/unidad-medida.vo';
import { FirmaDigital } from '../../domain/value-objects/firma-digital.vo';
import { Justificacion } from '../../domain/value-objects/justificacion.vo';
import { VersionRepository } from '../../domain/ports/version-repository.port';

export class GestorVersiones {
  constructor(
    private readonly versionRepo: VersionRepository,
    private readonly gestorSnapshots: GestorSnapshots,
    private readonly gestorDeltas: GestorDeltas,
    private readonly auditLogger: AuditLogger
  ) {}

  public async crearNuevaVersion(
    atributoId: UUID,
    numeroVersion: integer,
    valor: ValorAtributo,
    unidad: UnidadMedida,
    validFrom: DateTime,
    actorDID: DID,
    firmaDigital: FirmaDigital | null,
    justificacion: Justificacion | null,
    versionesExistentes: Version[]
  ): Promise<Result<Version, Error>> {
    // Crear snapshot o delta
    let snapshot: Snapshot | null = null;
    let delta: Delta | null = null;
    
    if (numeroVersion === 1) {
      const snapshotResult = await this.gestorSnapshots.crearSnapshot(valor, unidad, validFrom);
      if (snapshotResult.isFailure) return Result.fail(snapshotResult.error);
      snapshot = snapshotResult.value;
    } else {
      const versionAnterior = versionesExistentes[versionesExistentes.length - 1];
      const valorAnterior = versionAnterior.obtenerValor();
      if (valorAnterior.isFailure) return Result.fail(valorAnterior.error);
      
      const deltaResult = await this.gestorDeltas.crearDelta(valorAnterior.value, valor, TipoCambioEnum.Modificacion, validFrom);
      if (deltaResult.isFailure) return Result.fail(deltaResult.error);
      delta = deltaResult.value;
    }
    
    // Crear versión
    const versionResult = Version.crear(
      atributoId,
      numeroVersion,
      snapshot,
      delta,
      firmaDigital,
      justificacion,
      validFrom,
      actorDID
    );
    if (versionResult.isFailure) return Result.fail(versionResult.error);
    
    // Persistir
    await this.versionRepo.save(versionResult.value);
    
    await this.auditLogger.log({
      type: 'VersionCreada',
      atributoId,
      numeroVersion,
      timestamp: new Date(),
    });
    
    return Result.ok(versionResult.value);
  }
  
  public async cerrarVersion(version: Version, validTo: DateTime): Promise<Result<void, Error>> {
    const cerrarResult = version.cerrar(validTo);
    if (cerrarResult.isFailure) return Result.fail(cerrarResult.error);
    
    await this.versionRepo.save(version);
    
    await this.auditLogger.log({
      type: 'VersionCerrada',
      versionId: version.id,
      validTo,
      timestamp: new Date(),
    });
    
    return Result.ok(undefined);
  }
  
  public async restaurarVersion(
    atributo: AtributoVersionado,
    versionId: UUID,
    actor: ActorContext,
    firmaDigital: FirmaDigital,
    justificacion: Justificacion
  ): Promise<Result<Version, Error>> {
    const versionARestaurar = atributo.versiones.find(v => v.id === versionId);
    if (!versionARestaurar) {
      return Result.fail(new VersionNoEncontradaError(versionId));
    }
    
    const valorHistorico = versionARestaurar.obtenerValor();
    if (valorHistorico.isFailure) return Result.fail(valorHistorico.error);
    
    // Crear nueva versión con datos históricos
    const nuevaVersionResult = await this.crearNuevaVersion(
      atributo.id,
      atributo.versiones.length + 1,
      valorHistorico.value,
      atributo.unidadMedida,
      new Date(),
      actor.did,
      firmaDigital,
      justificacion,
      atributo.versiones
    );
    if (nuevaVersionResult.isFailure) return Result.fail(nuevaVersionResult.error);
    
    // Cerrar versión actual
    const versionActual = atributo.versiones[atributo.versiones.length - 1];
    await this.cerrarVersion(versionActual, new Date());
    
    await this.auditLogger.log({
      type: 'VersionRestaurada',
      atributoId: atributo.id,
      versionIdRestaurada: versionId,
      nuevaVersionId: nuevaVersionResult.value.id,
      timestamp: new Date(),
    });
    
    return Result.ok(nuevaVersionResult.value);
  }
  
  public async consultarVersionActual(atributoId: UUID): Promise<Result<Version, Error>> {
    return this.versionRepo.findVigenteByAtributoId(atributoId);
  }
  
  public async consultarHistorial(atributoId: UUID): Promise<Result<Version[], Error>> {
    return this.versionRepo.findByAtributoId(atributoId);
  }
  
  public async consultarAsOfDate(atributoId: UUID, fecha: DateTime): Promise<Result<Version, Error>> {
    return this.versionRepo.findAsOfDate(atributoId, fecha);
  }
  
  public async compararVersiones(versionId1: UUID, versionId2: UUID): Promise<Result<ComparacionVersiones, Error>> {
    const version1Result = await this.versionRepo.findById(versionId1);
    if (version1Result.isFailure) return Result.fail(version1Result.error);
    
    const version2Result = await this.versionRepo.findById(versionId2);
    if (version2Result.isFailure) return Result.fail(version2Result.error);
    
    const comparacion = ComparacionVersiones.crear(version1Result.value, version2Result.value);
    return Result.ok(comparacion);
  }
}
```

### 7.4. DetectorAnomalias

```typescript
// application/services/detector-anomalias.service.ts
import { Result } from '../../domain/base/result';
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';
import { ValorAtributo } from '../../domain/value-objects/valor-atributo.vo';
import { ConfiguracionUmbrales } from '../../domain/value-objects/configuracion-umbrales.vo';
import { AlertaAnomalia } from '../../domain/entities/alerta-anomalia.entity';
import { MLClient } from '../../infrastructure/clients/ml.client';

export class DetectorAnomalias {
  constructor(
    private readonly mlClient: MLClient,
    private readonly alertaRepo: AlertaRepository,
    private readonly auditLogger: AuditLogger
  ) {}

  public async detectarAnomalia(
    atributo: AtributoVersionado,
    valor: ValorAtributo,
    configuracion: ConfiguracionUmbrales
  ): Promise<Result<AlertaAnomalia, Error>> {
    // Evaluar con modelo ML
    const resultadoML = await this.mlClient.evaluateAnomalyModel(valor, atributo.versiones);
    if (resultadoML.isFailure) return Result.fail(resultadoML.error);
    
    if (!resultadoML.value.esAnomalo) {
      return Result.fail(new NoAnomaliaDetectadaError());
    }
    
    // Generar alerta
    const alertaResult = AlertaAnomalia.crear(
      atributo.id,
      configuracion.id,
      TipoAlertaEnum.CambioAnomalo,
      resultadoML.value.severidad,
      resultadoML.value.descripcion,
      new Date()
    );
    if (alertaResult.isFailure) return Result.fail(alertaResult.error);
    
    // Persistir alerta
    await this.alertaRepo.save(alertaResult.value);
    
    await this.auditLogger.log({
      type: 'AnomaliaDetectada',
      atributoId: atributo.id,
      valor: valor.valor,
      severidad: resultadoML.value.severidad,
      timestamp: new Date(),
    });
    
    return Result.ok(alertaResult.value);
  }
}
```

### 7.5. ExportadorHistorial

```typescript
// application/services/exportador-historial.service.ts
import { Result } from '../../domain/base/result';
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';
import { Version } from '../../domain/entities/version.entity';
import { PeriodoVigencia } from '../../domain/value-objects/periodo-vigencia.vo';
import { FormatoExportacionEnum } from '../../domain/value-objects/formato-exportacion.enum';
import { ExportFile } from '../../application/dtos/export-file.dto';
import { FHIRConverter } from './fhir-converter.service';
import { VersionRepository } from '../../domain/ports/version-repository.port';

export class ExportadorHistorial {
  constructor(
    private readonly versionRepo: VersionRepository,
    private readonly fhirConverter: FHIRConverter,
    private readonly auditLogger: AuditLogger
  ) {}

  public async exportarPDF(
    atributo: AtributoVersionado,
    rangoFechas: PeriodoVigencia
  ): Promise<Result<ExportFile, Error>> {
    const versionesResult = await this.versionRepo.findByAtributoId(atributo.id);
    if (versionesResult.isFailure) return Result.fail(versionesResult.error);
    
    const versionesFiltradas = versionesResult.value.filter(v => 
      rangoFechas.esVigenteEn(v.validFrom) || rangoFechas.esVigenteEn(v.validTo || new Date())
    );
    
    // Generar PDF con timeline visual, tablas y firmas PQC visibles
    const pdfBuffer = await this.generatePDF(atributo, versionesFiltradas);
    
    const exportFile = ExportFile.crear('historial.pdf', 'application/pdf', pdfBuffer);
    
    await this.auditLogger.log({
      type: 'HistorialExportado',
      atributoId: atributo.id,
      formato: 'PDF',
      timestamp: new Date(),
    });
    
    return Result.ok(exportFile);
  }
  
  public async exportarJSON(
    atributo: AtributoVersionado,
    rangoFechas: PeriodoVigencia
  ): Promise<Result<ExportFile, Error>> {
    const versionesResult = await this.versionRepo.findByAtributoId(atributo.id);
    if (versionesResult.isFailure) return Result.fail(versionesResult.error);
    
    const versionesFiltradas = versionesResult.value.filter(v => 
      rangoFechas.esVigenteEn(v.validFrom) || rangoFechas.esVigenteEn(v.validTo || new Date())
    );
    
    const jsonData = {
      atributoId: atributo.id,
      equinoId: atributo.equinoId,
      tipoAtributo: atributo.tipoAtributo,
      nombreAtributo: atributo.nombreAtributo,
      versiones: versionesFiltradas.map(v => ({
        id: v.id,
        numeroVersion: v.numeroVersion,
        valor: v.obtenerValor(),
        periodoVigencia: {
          validFrom: v.validFrom,
          validTo: v.validTo,
        },
        actorDID: v.actorDID,
        firmaPQC: v.auditEntry.firmaPQC,
      })),
    };
    
    const jsonBuffer = Buffer.from(JSON.stringify(jsonData, null, 2));
    const exportFile = ExportFile.crear('historial.json', 'application/json', jsonBuffer);
    
    await this.auditLogger.log({
      type: 'HistorialExportado',
      atributoId: atributo.id,
      formato: 'JSON',
      timestamp: new Date(),
    });
    
    return Result.ok(exportFile);
  }
  
  public async exportarFHIR(
    atributo: AtributoVersionado,
    rangoFechas: PeriodoVigencia
  ): Promise<Result<ExportFile, Error>> {
    const versionesResult = await this.versionRepo.findByAtributoId(atributo.id);
    if (versionesResult.isFailure) return Result.fail(versionesResult.error);
    
    const versionesFiltradas = versionesResult.value.filter(v => 
      rangoFechas.esVigenteEn(v.validFrom) || rangoFechas.esVigenteEn(v.validTo || new Date())
    );
    
    const fhirBundleResult = await this.fhirConverter.convertirAFHIR(atributo, versionesFiltradas);
    if (fhirBundleResult.isFailure) return Result.fail(fhirBundleResult.error);
    
    const jsonBuffer = Buffer.from(JSON.stringify(fhirBundleResult.value.contenidoFHIR));
    const exportFile = ExportFile.crear('historial_fhir.json', 'application/fhir+json', jsonBuffer);
    
    await this.auditLogger.log({
      type: 'HistorialExportado',
      atributoId: atributo.id,
      formato: 'HL7_FHIR',
      timestamp: new Date(),
    });
    
    return Result.ok(exportFile);
  }
  
  private async generatePDF(atributo: AtributoVersionado, versiones: Version[]): Promise<Buffer> {
    // Implementación de generación de PDF
    return Buffer.from('PDF content');
  }
}
```

### 7.6. FHIRConverter

```typescript
// application/services/fhir-converter.service.ts
import { Result } from '../../domain/base/result';
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';
import { Version } from '../../domain/entities/version.entity';
import { FHIRBundle } from '../../domain/value-objects/fhir-bundle.vo';

export class FHIRConverter {
  public async convertirAFHIR(
    atributo: AtributoVersionado,
    versiones: Version[]
  ): Promise<Result<FHIRBundle, Error>> {
    const observations = versiones.map(v => this.createObservationResource(atributo, v));
    
    const bundle = {
      resourceType: 'Bundle',
      type: 'collection',
      entry: observations.map(obs => ({
        resource: obs,
      })),
    };
    
    const fhirBundleResult = FHIRBundle.crear('Bundle', bundle, new Date());
    if (fhirBundleResult.isFailure) return Result.fail(fhirBundleResult.error);
    
    // Validar schema FHIR
    if (!fhirBundleResult.value.validarSchema()) {
      return Result.fail(new FHIRSchemaInvalidoError());
    }
    
    return Result.ok(fhirBundleResult.value);
  }
  
  private createObservationResource(atributo: AtributoVersionado, version: Version): any {
    const valor = version.obtenerValor();
    
    return {
      resourceType: 'Observation',
      id: version.id,
      status: 'final',
      category: [
        {
          coding: [
            {
              system: 'http://terminology.hl7.org/CodeSystem/observation-category',
              code: 'vital-signs',
              display: 'Vital Signs',
            },
          ],
        },
      ],
      code: {
        coding: [
          {
            system: 'http://loinc.org',
            code: this.getLOINCCode(atributo.tipoAtributo),
            display: atributo.nombreAtributo,
          },
        ],
      },
      subject: {
        reference: `Equino/${atributo.equinoId}`,
      },
      effectiveDateTime: version.validFrom.toISOString(),
      valueQuantity: {
        value: valor.valor,
        unit: version.unidadMedida.nombre,
        system: 'http://unitsofmeasure.org',
        code: version.unidadMedida.codigoUCUM,
      },
      performer: [
        {
          reference: `Practitioner/${version.actorDID}`,
        },
      ],
    };
  }
  
  private getLOINCCode(tipoAtributo: TipoAtributoEnum): string {
    const codigos: Record<TipoAtributoEnum, string> = {
      [TipoAtributoEnum.Peso]: '29463-7',
      [TipoAtributoEnum.AlturaCruz]: '8302-2',
      [TipoAtributoEnum.CondicionCorporal]: '89271-1',
      [TipoAtributoEnum.TemperaturaCorporal]: '8310-5',
      [TipoAtributoEnum.FrecuenciaCardiaca]: '8867-4',
      [TipoAtributoEnum.FrecuenciaRespiratoria]: '9279-1',
    };
    
    return codigos[tipoAtributo] || '00000-0';
  }
}
```

### 7.7. Specifications

```typescript
// application/specifications/valor-en-rango.specification.ts
export class ValorEnRangoSpecification {
  public isSatisfiedBy(valor: ValorAtributo, rango: RangoValido): boolean {
    return valor.estaEnRango(rango);
  }
}

// application/specifications/unidad-compatible.specification.ts
export class UnidadCompatibleSpecification {
  public isSatisfiedBy(unidad: UnidadMedida, tipoAtributo: TipoAtributoEnum): boolean {
    return unidad.esCompatible(tipoAtributo);
  }
}

// application/specifications/coherencia-temporal.specification.ts
export class CoherenciaTemporalSpecification {
  public isSatisfiedBy(periodo: PeriodoVigencia, versionesExistentes: Version[]): boolean {
    return !versionesExistentes.some(v => periodo.seSuperponeCon(v.periodoVigencia));
  }
}

// application/specifications/coherencia-entre-atributos.specification.ts
export class CoherenciaEntreAtributosSpecification {
  public isSatisfiedBy(atributos: AtributoVersionado[]): boolean {
    const peso = atributos.find(a => a.tipoAtributo === TipoAtributoEnum.Peso);
    const condicionCorporal = atributos.find(a => a.tipoAtributo === TipoAtributoEnum.CondicionCorporal);
    
    if (peso && condicionCorporal) {
      const valorPeso = Number(peso.valorActual.valor);
      const valorCondicion = Number(condicionCorporal.valorActual.valor);
      
      if (valorPeso < 300 && valorCondicion > 7) {
        return false;
      }
    }
    
    return true;
  }
}
```

### 7.8. DTOs

```typescript
// application/dtos/crear-version.command.ts
export class CrearVersionCommand {
  constructor(
    public readonly atributoId: UUID,
    public readonly valor: any,
    public readonly tipoDato: TipoDatoEnum,
    public readonly unidadCodigo: string,
    public readonly unidadNombre: string,
    public readonly unidadSimbolo: string,
    public readonly validFrom: DateTime,
    public readonly firmaDigital: FirmaDigitalDTO | null,
    public readonly justificacion: string | null
  ) {}
  
  public static fromDTO(dto: CrearVersionDTO): CrearVersionCommand {
    return new CrearVersionCommand(
      dto.atributo_id,
      dto.valor,
      dto.tipo_dato,
      dto.unidad_codigo,
      dto.unidad_nombre,
      dto.unidad_simbolo,
      dto.valid_from,
      dto.firma_digital ? FirmaDigitalDTO.fromDTO(dto.firma_digital) : null,
      dto.justificacion
    );
  }
}

// application/dtos/version-response.dto.ts
export class VersionResponse {
  constructor(
    public readonly id: UUID,
    public readonly atributoId: UUID,
    public readonly equinoId: UUID,
    public readonly numeroVersion: integer,
    public readonly valor: {
      valor: any;
      unidad: string;
    },
    public readonly periodoVigencia: {
      validFrom: DateTime;
      validTo: DateTime | null;
    },
    public readonly actorDID: DID,
    public readonly audit_trail_ref: string
  ) {}
  
  public static fromEntity(version: Version): VersionResponse {
    return new VersionResponse(
      version.id,
      version.atributoId,
      version.equinoId,
      version.numeroVersion,
      {
        valor: version.obtenerValor().valor,
        unidad: version.unidadMedida.codigoUCUM,
      },
      {
        validFrom: version.validFrom,
        validTo: version.validTo,
      },
      version.actorDID,
      version.auditEntry.firmaPQC.ltvArchiveRef
    );
  }
}

// application/dtos/historial-response.dto.ts
export class HistorialResponse {
  constructor(
    public readonly atributoId: UUID,
    public readonly historial: Array<{
      id: UUID;
      numeroVersion: integer;
      valor: any;
      unidad: string;
      periodoVigencia: {
        validFrom: DateTime;
        validTo: DateTime | null;
      };
      actorDID: DID;
      firmaPQC: FirmaHibrida;
    }>,
    public readonly total: number
  ) {}
}

// application/dtos/comparacion-response.dto.ts
export class ComparacionResponse {
  constructor(
    public readonly version1: VersionResponse,
    public readonly version2: VersionResponse,
    public readonly delta: {
      valor: any;
      porcentaje: number;
      tiempoTranscurrido: number;
    }
  ) {}
}

// application/dtos/export-file.dto.ts
export class ExportFile {
  constructor(
    public readonly nombre: string,
    public readonly contentType: string,
    public readonly buffer: Buffer
  ) {}
  
  public static crear(nombre: string, contentType: string, buffer: Buffer): ExportFile {
    return new ExportFile(nombre, contentType, buffer);
  }
}

// application/dtos/actualizacion-masiva.command.ts
export class ActualizacionMasivaCommand {
  constructor(
    public readonly equinoId: UUID,
    public readonly atributos: Array<{
      atributoId: UUID;
      valor: any;
      tipoDato: TipoDatoEnum;
      unidadCodigo: string;
      unidadNombre: string;
      unidadSimbolo: string;
      validFrom: DateTime;
    }>
  ) {}
  
  public static fromDTO(dto: ActualizacionMasivaDTO): ActualizacionMasivaCommand {
    return new ActualizacionMasivaCommand(
      dto.equino_id,
      dto.atributos.map(a => ({
        atributoId: a.atributo_id,
        valor: a.valor,
        tipoDato: a.tipo_dato,
        unidadCodigo: a.unidad_codigo,
        unidadNombre: a.unidad_nombre,
        unidadSimbolo: a.unidad_simbolo,
        validFrom: a.valid_from,
      }))
    );
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-atributo-versionado.repository.ts
import { AtributoVersionadoRepository } from '../../domain/ports/atributo-versionado-repository.port';
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';
import { Pool } from 'pg';

export class PostgreSQLAtributoVersionadoRepository implements AtributoVersionadoRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(atributo: AtributoVersionado, tx?: Transaction): Promise<Result<void, Error>> {
    const client = tx || await this.pool.connect();
    
    try {
      const query = `
        INSERT INTO uma.atributos_versionados (
          id, equino_id, tipo_atributo, nombre_atributo, valor_actual_id,
          unidad_medida_id, rango_valido_id, periodo_vigencia_id, estado,
          tenant_id, version, created_at, updated_at
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13
        )
        ON CONFLICT (id) DO UPDATE SET
          valor_actual_id = EXCLUDED.valor_actual_id,
          unidad_medida_id = EXCLUDED.unidad_medida_id,
          rango_valido_id = EXCLUDED.rango_valido_id,
          periodo_vigencia_id = EXCLUDED.periodo_vigencia_id,
          estado = EXCLUDED.estado,
          version = EXCLUDED.version,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        atributo.id,
        atributo.equinoId,
        atributo.tipoAtributo,
        atributo.nombreAtributo,
        atributo.valorActual.id,
        atributo.unidadMedida.id,
        atributo.rangoValido.id,
        atributo.periodoVigencia.id,
        atributo.estado,
        atributo.tenantId,
        atributo.version,
        atributo.createdAt,
        atributo.updatedAt,
      ]);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    } finally {
      if (!tx) client.release();
    }
  }
  
  public async findById(id: UUID): Promise<Result<AtributoVersionado, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.atributos_versionados WHERE id = $1',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new AtributoNoEncontradoError(id));
      }
      
      return Result.ok(AtributoVersionado.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByEquinoId(equinoId: UUID): Promise<Result<AtributoVersionado[], Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.atributos_versionados WHERE equino_id = $1',
        [equinoId]
      );
      
      return Result.ok(result.rows.map(row => AtributoVersionado.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findActivosByEquinoId(equinoId: UUID): Promise<Result<AtributoVersionado[], Error>> {
    try {
      const result = await this.pool.query(
        `SELECT * FROM uma.atributos_versionados 
         WHERE equino_id = $1 AND estado = 'Activo'`,
        [equinoId]
      );
      
      return Result.ok(result.rows.map(row => AtributoVersionado.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async getVersion(id: UUID): Promise<Result<number, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT version FROM uma.atributos_versionados WHERE id = $1',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new AtributoNoEncontradoError(id));
      }
      
      return Result.ok(result.rows[0].version);
    } catch (error) {
      return Result.fail(error);
    }
  }
}
```

### 8.2. Client Adapters

#### **UMA15Client**

```typescript
// infrastructure/clients/uma15.client.ts
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';

export class UMA15Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async sincronizarAtributo(
    atributo: AtributoVersionado
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/uma15/perfiles/${atributo.equinoId}/atributos`,
        {
          atributo_id: atributo.id,
          tipo_atributo: atributo.tipoAtributo,
          valor: atributo.valorActual.valor,
          unidad: atributo.unidadMedida.codigoUCUM,
          periodo_vigencia: {
            valid_from: atributo.periodoVigencia.validFrom,
            valid_to: atributo.periodoVigencia.validTo,
          },
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
          },
          timeout: 500,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new UMA15Error(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new UMA15ClientError(error));
    }
  }
}
```

#### **SENASAClient**

```typescript
// infrastructure/clients/senasa.client.ts
import { AtributoVersionado } from '../../domain/entities/atributo-versionado.entity';

export class SENASAClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async notificarCambio(
    atributo: AtributoVersionado
  ): Promise<Result<void, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/senasa/notificaciones/atributos`,
        {
          atributo_id: atributo.id,
          equino_id: atributo.equinoId,
          tipo_atributo: atributo.tipoAtributo,
          valor: atributo.valorActual.valor,
          unidad: atributo.unidadMedida.codigoUCUM,
          cambio: {
            anterior: atributo.versiones[atributo.versiones.length - 2]?.obtenerValor(),
            nuevo: atributo.valorActual,
          },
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
        return Result.fail(new SENASAError(response.status));
      }
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new SENASAClientError(error));
    }
  }
}
```

#### **MLClient**

```typescript
// infrastructure/clients/ml.client.ts
import { ValorAtributo } from '../../domain/value-objects/valor-atributo.vo';
import { Version } from '../../domain/entities/version.entity';

export class MLClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async evaluateAnomalyModel(
    valor: ValorAtributo,
    historial: Version[]
  ): Promise<Result<{esAnomalo: boolean, severidad: SeveridadAlertaEnum, descripcion: string}, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/ml/anomaly-detection`,
        {
          valor: valor.valor,
          tipo_dato: valor.tipoDato,
          historial: historial.map(v => ({
            valor: v.obtenerValor().valor,
            fecha: v.validFrom,
          })),
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
          },
          timeout: 500,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new MLError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new MLClientError(error));
    }
  }
  
  public async evaluateTrendModel(
    historial: Version[]
  ): Promise<Result<{esTendencia: boolean, tipo: TipoPatronEnum, severidad: SeveridadAlertaEnum, descripcion: string}, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/ml/trend-detection`,
        {
          historial: historial.map(v => ({
            valor: v.obtenerValor().valor,
            fecha: v.validFrom,
          })),
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
          },
          timeout: 500,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new MLError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new MLClientError(error));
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
            key: event.atributoId,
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
    if (event instanceof AtributoVersionadoEvent) {
      return 'uma.atributo.versionado';
    } else if (event instanceof VersionRestauradaEvent) {
      return 'uma.version.restaurada';
    } else if (event instanceof AlertaAnomalaGeneradaEvent) {
      return 'uma.alerta.anomala.generada';
    } else if (event instanceof AlertaTendenciaGeneradaEvent) {
      return 'uma.alerta.tendencia.generada';
    } else if (event instanceof SincronizacionCompletadaEvent) {
      return 'uma.sincronizacion.completada';
    } else if (event instanceof HistorialExportadoEvent) {
      return 'uma.historial.exportado';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/atributo.controller.ts
import { Controller, Post, Get, Patch, Delete, Param, Body, Headers, Query } from '@nestjs/common';
import { AtributoCoordinator } from '../../application/services/atributo-coordinator.service';
import { CrearVersionDTO } from '../dtos/crear-version.dto';
import { RestaurarVersionDTO } from '../dtos/restaurar-version.dto';
import { ExportCommandDTO } from '../dtos/export-command.dto';
import { ActualizacionMasivaDTO } from '../dtos/actualizacion-masiva.dto';
import { VersionResponse } from '../../application/dtos/version-response.dto';
import { HistorialResponse } from '../../application/dtos/historial-response.dto';
import { ComparacionResponse } from '../../application/dtos/comparacion-response.dto';
import { ExportFile } from '../../application/dtos/export-file.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/atributos')
export class AtributoController {
  constructor(
    private readonly coordinator: AtributoCoordinator
  ) {}
  
  @Post(':id/versiones')
  async postVersion(
    @Param('id') id: string,
    @Body() dto: CrearVersionDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = CrearVersionCommand.fromDTO({
      atributo_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.crearVersion(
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
        'X-Hayate-Signature': result.value.firmaPQC,
        'X-Hayate-PQC-Signature': result.value.firmaPQC.pqc,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Get(':id/versiones')
  async getVersiones(
    @Param('id') id: string,
    @Query('fecha') fecha?: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    if (fecha) {
      const result = await this.coordinator.consultarAsOfDate(
        id,
        new Date(fecha),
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
  
  @Post(':id/versiones/:versionId/restaurar')
  async postRestaurarVersion(
    @Param('id') id: string,
    @Param('versionId') versionId: string,
    @Body() dto: RestaurarVersionDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = RestaurarVersionCommand.fromDTO({
      atributo_id: id,
      version_id: versionId,
      ...dto,
    });
    
    const result = await this.coordinator.restaurarVersion(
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
        'X-Hayate-Signature': result.value.firmaPQC,
        'X-Hayate-PQC-Signature': result.value.firmaPQC.pqc,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Get(':id/versiones/comparar')
  async getCompararVersiones(
    @Param('id') id: string,
    @Query('version1') version1: string,
    @Query('version2') version2: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.compararVersiones(
      id,
      version1,
      version2,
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
  
  @Post(':id/export')
  async postExport(
    @Param('id') id: string,
    @Body() dto: ExportCommandDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = ExportCommand.fromDTO({
      atributo_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.exportarHistorial(
      command,
      ActorContext.fromHeaders(headers)
    );
    
    if (result.isFailure) {
      return this.mapError(result.error);
    }
    
    return {
      status: 200,
      body: result.value.buffer,
      headers: {
        'Content-Type': result.value.contentType,
        'Content-Disposition': `attachment; filename="${result.value.nombre}"`,
      },
    };
  }
  
  @Post('masiva')
  async postActualizacionMasiva(
    @Body() dto: ActualizacionMasivaDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = ActualizacionMasivaCommand.fromDTO(dto);
    
    const result = await this.coordinator.actualizarMasivo(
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
  
  private mapError(error: Error): Response {
    if (error instanceof AtributoNoEncontradoError) {
      return { status: 404, body: { code: 'ATRIBUTO_NO_ENCONTRADO', message: error.message } };
    } else if (error instanceof ValorFueraDeRangoError) {
      return { status: 400, body: { code: 'VALOR_FUERA_RANGO', message: error.message } };
    } else if (error instanceof UnidadIncompatibleError) {
      return { status: 400, body: { code: 'UNIDAD_INCOMPATIBLE', message: error.message } };
    } else if (error instanceof SuperposicionTemporalError) {
      return { status: 400, body: { code: 'SUPERPOSICION_TEMPORAL', message: error.message } };
    } else if (error instanceof FirmaDigitalInvalidaError) {
      return { status: 401, body: { code: 'FIRMA_DIGITAL_INVALIDA', message: error.message } };
    } else if (error instanceof JustificacionInsuficienteError) {
      return { status: 400, body: { code: 'JUSTIFICACION_INSUFICIENTE', message: error.message } };
    } else if (error instanceof VersionNoEncontradaError) {
      return { status: 404, body: { code: 'VERSION_NO_ENCONTRADA', message: error.message } };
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

| Patrón | Aplicación en UC10 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | AtributoVersionado controla proceso de versionado temporal | Consistencia transaccional |
| **Entity** | Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia | Identidad única y ciclo de vida |
| **Value Object** | ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat | Inmutabilidad y validación encapsulada |
| **Domain Event** | AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado | Desacoplamiento y audit trail |
| **Repository** | AtributoVersionadoRepository, VersionRepository, AlertaRepository | Abstracción de persistencia |
| **Factory** | AtributoVersionadoFactory, VersionFactory, AlertaFactory | Creación compleja encapsulada |
| **Service (Domain)** | AtributoService, ValidacionService, AlertaService, ExportService | Lógica de dominio reutilizable |
| **Service (Application)** | AtributoCoordinator, ValidadorAtributos, GestorVersiones, GestorSnapshots, GestorDeltas, GestorAlertas, DetectorAnomalias, DetectorTendencias, SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorHistorial, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter, GestorJustificaciones | Orquestación de casos de uso |
| **Specification** | ValorEnRango, UnidadCompatible, CoherenciaTemporal, CoherenciaEntreAtributos | Validaciones reutilizables |
| **Strategy** | Validadores específicos por tipo de atributo | Extensibilidad sin modificación |
| **Circuit Breaker** | UMA15Integration, UMA17Integration, SENASANotifier | Resiliencia ante fallos externos |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Unit of Work** | PersistenceManager para transacciones ACID | Atomicidad |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | Version, AlertaAnomalia, AlertaTendencia con triggers de prevención | Inmutabilidad y audit trail |
| **Builder** | AtributoBuilder, VersionBuilder | Construcción compleja |
| **Adapter** | Infrastructure adapters (UMA15Client, SENASAClient, FHIRConverter) | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Rango → Unidad → Coherencia Temporal → Coherencia Atributos) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Fallback** | FallbackManager para sincronización con UMA-15/17/SENASA | Resiliencia |
| **Bidirectional Integration** | UMA15Integration, UMA17Integration, SENASANotifier | Integración con sistemas externos |
| **Reconciliation** | ReconciliationService para reconciliación periódica | Consistencia eventual |
| **ML Detection** | DetectorAnomalias, DetectorTendencias | Detección inteligente de problemas |
| **Export** | ExportadorHistorial con formatos PDF, JSON, HL7 FHIR | Interoperabilidad clínica |
| **Encryption** | GestorJustificaciones con AES-256-GCM | Protección de datos sensibles |

### 10.2. Patrones Específicos de UC10

#### **Validation Chain Pattern**

```typescript
// Patrón específico para validación multi-nivel en cascada
abstract class ValidationChain {
  protected next: ValidationChain | null = null;
  
  public setNext(chain: ValidationChain): ValidationChain {
    this.next = chain;
    return chain;
  }
  
  public async validate(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, periodo: PeriodoVigencia): Promise<Result<ValidacionResultado, Error>> {
    const result = await this.doValidate(atributo, valor, unidad, periodo);
    if (result.isFailure) return result;
    
    if (this.next) {
      return this.next.validate(atributo, valor, unidad, periodo);
    }
    
    return result;
  }
  
  protected abstract doValidate(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, periodo: PeriodoVigencia): Promise<Result<ValidacionResultado, Error>>;
}

class RangoValidator extends ValidationChain {
  protected async doValidate(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, periodo: PeriodoVigencia): Promise<Result<ValidacionResultado, Error>> {
    if (!valor.estaEnRango(atributo.rangoValido)) {
      return Result.fail(new ValorFueraDeRangoError(valor, atributo.rangoValido));
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Rango,
      FuenteValidacionEnum.Local,
      { valor: valor.valor, rango: atributo.rangoValido }
    ));
  }
}

class UnidadValidator extends ValidationChain {
  protected async doValidate(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, periodo: PeriodoVigencia): Promise<Result<ValidacionResultado, Error>> {
    if (!unidad.esCompatible(atributo.tipoAtributo)) {
      return Result.fail(new UnidadIncompatibleError(unidad, atributo.tipoAtributo));
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Unidad,
      FuenteValidacionEnum.Local,
      { unidad: unidad.codigoUCUM, tipoAtributo: atributo.tipoAtributo }
    ));
  }
}

class CoherenciaTemporalValidator extends ValidationChain {
  protected async doValidate(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, periodo: PeriodoVigencia): Promise<Result<ValidacionResultado, Error>> {
    if (!periodo.esValido() || periodo.seSuperponeCon(atributo.periodoVigencia)) {
      return Result.fail(new SuperposicionTemporalError(periodo, atributo.periodoVigencia));
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.CoherenciaTemporal,
      FuenteValidacionEnum.Local,
      { periodo: periodo }
    ));
  }
}

class CoherenciaAtributosValidator extends ValidationChain {
  constructor(private readonly atributosRelacionados: AtributoVersionado[]) {
    super();
  }
  
  protected async doValidate(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, periodo: PeriodoVigencia): Promise<Result<ValidacionResultado, Error>> {
    const especificacion = new CoherenciaEntreAtributosSpecification();
    if (!especificacion.isSatisfiedBy([...this.atributosRelacionados, atributo])) {
      return Result.fail(new IncoherenciaEntreAtributosError());
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.CoherenciaAtributos,
      FuenteValidacionEnum.Local,
      { atributos: this.atributosRelacionados.map(a => a.id) }
    ));
  }
}

// Uso
const chain = new RangoValidator();
chain.setNext(new UnidadValidator())
     .setNext(new CoherenciaTemporalValidator())
     .setNext(new CoherenciaAtributosValidator(atributosRelacionados));

const result = await chain.validate(atributo, valor, unidad, periodo);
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
    private readonly uma15Client: UMA15Client,
    private readonly uma17Client: UMA17Client,
    private readonly senasaClient: SENASAClient,
    private readonly jobScheduler: JobScheduler
  ) {}
  
  public async handleUMA15Fallback(atributo: AtributoVersionado): Promise<Result<void, Error>> {
    return this.queueLocal(atributo, 'uma15');
  }
  
  public async handleUMA17Fallback(atributo: AtributoVersionado): Promise<Result<void, Error>> {
    return this.queueLocal(atributo, 'uma17');
  }
  
  public async handleSENASAFallback(atributo: AtributoVersionado): Promise<Result<void, Error>> {
    return this.queueLocal(atributo, 'senasa');
  }
  
  private async queueLocal(atributo: AtributoVersionado, sistema: string): Promise<Result<void, Error>> {
    await this.jobScheduler.scheduleRetryJob(
      `sincronizar-${sistema}`,
      { atributoId: atributo.id, sistema },
      60000 // 1 minuto
    );
    
    return Result.ok(undefined);
  }
}
```

#### **Bidirectional Integration Pattern**

```typescript
// Integración bidireccional con UMA-15, UMA-17, SENASA
class UMA15Integration {
  constructor(
    private readonly uma15Client: UMA15Client,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async sincronizarAtributo(atributo: AtributoVersionado): Promise<Result<void, Error>> {
    try {
      const result = await this.uma15Client.sincronizarAtributo(atributo);
      
      if (result.isFailure) {
        return this.fallbackMgr.handleUMA15Fallback(atributo);
      }
      
      return result;
    } catch (error) {
      return this.fallbackMgr.handleUMA15Fallback(atributo);
    }
  }
}

class SENASANotifier {
  constructor(
    private readonly senasaClient: SENASAClient,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async notificarCambio(atributo: AtributoVersionado): Promise<Result<void, Error>> {
    try {
      const result = await this.senasaClient.notificarCambio(atributo);
      
      if (result.isFailure) {
        return this.fallbackMgr.handleSENASAFallback(atributo);
      }
      
      return result;
    } catch (error) {
      return this.fallbackMgr.handleSENASAFallback(atributo);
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
    Atributo["1"] *-- "0..*" Version : "tiene"
    Version["1"] -- "0..1" Snapshot : "contiene"
    Version["1"] -- "0..1" Delta : "contiene"
    Atributo["1"] *-- "0..*" AlertaAnomalia : "genera"
    Atributo["1"] *-- "0..*" AlertaTendencia : "genera"
    Atributo["1"] -- "1" ValorAtributo : "contiene"
    Atributo["1"] -- "1" UnidadMedida : "contiene"
    Atributo["1"] -- "1" RangoValido : "aplica"
    Atributo["1"] -- "1" PeriodoVigencia : "tiene"
    Version["1"] -- "0..1" FirmaDigital : "firmado por"
    Version["1"] -- "0..1" Justificacion : "contiene"
    Version["1"] -- "1" AuditEntry : "registrado en"
    AuditEntry["1"] -- "1" FirmaHibrida : "firmado con"
    AlertaAnomalia["1"] -- "1" ConfiguracionUmbrales : "configurado con"
    AlertaTendencia["1"] -- "1" PatronTendencia : "detectado con"
    ExportFormat["1"] -- "1" FHIRBundle : "exporta como"

    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef valueObject fill:#f39c12,stroke:#d35400,color:#fff

    class Atributo,Version,Snapshot,Delta,AlertaAnomalia,AlertaTendencia entity
    class ValorAtributo,UnidadMedida,RangoValido,PeriodoVigencia,FirmaDigital,Justificacion,AuditEntry,FirmaHibrida,ConfiguracionUmbrales,PatronTendencia,FHIRBundle,ExportFormat valueObject
```

### 11.2. Tipos de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **AtributoVersionado → Version** | Composición | 0..* | Un atributo tiene múltiples versiones | Audit trail |
| **Version → Snapshot** | Asociación | 0..1 | Una versión puede tener snapshot (primera versión) | Solo primera versión |
| **Version → Delta** | Asociación | 0..1 | Una versión puede tener delta (versiones posteriores) | Solo versiones posteriores |
| **AtributoVersionado → AlertaAnomalia** | Composición | 0..* | Un atributo puede generar múltiples alertas de anomalía | Audit trail |
| **AtributoVersionado → AlertaTendencia** | Composición | 0..* | Un atributo puede generar múltiples alertas de tendencia | Audit trail |
| **AtributoVersionado → ValorAtributo** | Asociación | 1..1 | Un atributo tiene un valor actual | Siempre |
| **AtributoVersionado → UnidadMedida** | Asociación | 1..1 | Un atributo tiene una unidad de medida | Siempre |
| **AtributoVersionado → RangoValido** | Asociación | 1..1 | Un atributo tiene un rango válido | Siempre |
| **AtributoVersionado → PeriodoVigencia** | Asociación | 1..1 | Un atributo tiene un período de vigencia | Siempre |
| **Version → FirmaDigital** | Asociación | 0..1 | Una versión puede tener firma digital (atributos críticos) | Si atributo crítico |
| **Version → Justificacion** | Asociación | 0..1 | Una versión puede tener justificación (atributos críticos) | Si atributo crítico |
| **Version → AuditEntry** | Asociación | 1..1 | Una versión tiene entrada de audit | Siempre |
| **AuditEntry → FirmaHibrida** | Asociación | 1..1 | Un audit entry tiene firma | Siempre |
| **AlertaAnomalia → ConfiguracionUmbrales** | Asociación | 1..1 | Una alerta de anomalía tiene configuración de umbrales | Siempre |
| **AlertaTendencia → PatronTendencia** | Asociación | 1..1 | Una alerta de tendencia tiene patrón | Siempre |
| **ExportFormat → FHIRBundle** | Asociación | 0..1 | Un formato de exportación puede generar bundle FHIR | Si es HL7_FHIR |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc10-invariants.ts
export class InvarianteUC10 {
  // INV-UC10-001: Valor en rango
  public static asegurarValorEnRango(valor: ValorAtributo, rango: RangoValido): void {
    if (!valor.estaEnRango(rango)) {
      throw new InvarianteVioladoError(`Valor fuera de rango: ${valor.valor}`);
    }
  }
  
  // INV-UC10-002: Unidad compatible
  public static asegurarUnidadCompatible(unidad: UnidadMedida, tipoAtributo: TipoAtributoEnum): void {
    if (!unidad.esCompatible(tipoAtributo)) {
      throw new InvarianteVioladoError(`Unidad incompatible: ${unidad.codigoUCUM}`);
    }
  }
  
  // INV-UC10-003: Coherencia temporal
  public static asegurarCoherenciaTemporal(periodo: PeriodoVigencia): void {
    if (!periodo.esValido()) {
      throw new InvarianteVioladoError('Período de vigencia inválido');
    }
  }
  
  // INV-UC10-004: Firma digital válida
  public static asegurarFirmaDigitalValida(firma: FirmaDigital | null, esCritico: boolean): void {
    if (esCritico && (!firma || !firma.esValida())) {
      throw new InvarianteVioladoError('Firma digital inválida para atributo crítico');
    }
  }
  
  // INV-UC10-005: Justificación obligatoria
  public static asegurarJustificacionObligatoria(justificacion: Justificacion | null, esCritico: boolean): void {
    if (esCritico && (!justificacion || justificacion.longitud < 30)) {
      throw new InvarianteVioladoError('Justificación obligatoria para atributo crítico (mín. 30 caracteres)');
    }
  }
  
  // INV-UC10-006: Snapshot para primera versión
  public static asegurarSnapshotPrimeraVersion(versiones: Version[]): void {
    if (versiones.length > 0 && versiones[0].snapshotId == null) {
      throw new InvarianteVioladoError('La primera versión debe tener snapshot');
    }
  }
  
  // INV-UC10-007: Delta para versiones posteriores
  public static asegurarDeltaVersionesPosteriores(versiones: Version[]): void {
    for (let i = 1; i < versiones.length; i++) {
      if (versiones[i].deltaId == null) {
        throw new InvarianteVioladoError(`La versión ${i + 1} debe tener delta`);
      }
    }
  }
  
  // INV-UC10-008: Audit trail completo
  public static asegurarAuditTrailCompleto(auditEntries: AuditEntry[], operacionesRealizadas: number): void {
    if (auditEntries.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC10-009: Eventos sellados
  public static asegurarEventosSellados(auditEntries: AuditEntry[]): void {
    const sinFirmar = auditEntries.filter(a => !a.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }
  
  // INV-UC10-010: Tenant isolation
  public static asegurarTenantIsolation(atributo: AtributoVersionado, tenantId: UUID): void {
    if (atributo.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Atributo debe pertenecer al mismo tenant');
    }
  }
  
  // INV-UC10-011: Equino válido
  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }
  
  // INV-UC10-012: No superposición de versiones
  public static asegurarNoSuperposicion(versiones: Version[]): void {
    for (let i = 0; i < versiones.length; i++) {
      for (let j = i + 1; j < versiones.length; j++) {
        if (versiones[i].periodoVigencia.seSuperponeCon(versiones[j].periodoVigencia)) {
          throw new InvarianteVioladoError('Superposición de períodos de vigencia');
        }
      }
    }
  }
  
  // INV-UC10-013: Versión vigente única
  public static asegurarVersionVigenteUnica(versiones: Version[]): void {
    const vigentes = versiones.filter(v => v.validTo == null);
    if (vigentes.length > 1) {
      throw new InvarianteVioladoError('Solo una versión puede estar vigente');
    }
  }
  
  // INV-UC10-014: Alertas con umbrales configurados
  public static asegurarAlertasConUmbrales(alertas: AlertaAnomalia[]): void {
    const sinUmbrales = alertas.filter(a => a.configuracionUmbralesId == null);
    if (sinUmbrales.length > 0) {
      throw new InvarianteVioladoError('Alertas de anomalía requieren configuración de umbrales');
    }
  }
  
  // INV-UC10-015: Alertas con patrón de tendencia
  public static asegurarAlertasConPatron(alertas: AlertaTendencia[]): void {
    const sinPatron = alertas.filter(a => a.patronTendenciaId == null);
    if (sinPatron.length > 0) {
      throw new InvarianteVioladoError('Alertas de tendencia requieren patrón configurado');
    }
  }
  
  // INV-UC10-016: Exportación en formatos soportados
  public static asegurarFormatosSoportados(formato: FormatoExportacionEnum): void {
    const formatosSoportados = [FormatoExportacionEnum.PDF, FormatoExportacionEnum.JSON, FormatoExportacionEnum.HL7_FHIR];
    if (!formatosSoportados.includes(formato)) {
      throw new InvarianteVioladoError(`Formato no soportado: ${formato}`);
    }
  }
  
  // INV-UC10-017: Sincronización eventual
  public static asegurarSincronizacionEventual(duracion: number): void {
    if (duracion >= 5000) {
      throw new InvarianteVioladoError('Sincronización debe completarse en < 5 segundos');
    }
  }
  
  // INV-UC10-018: Retención mínima de historial
  public static asegurarRetencionMinima(historial: Version[]): void {
    if (historial.length > 0) {
      const antiguedad = Date.now() - historial[0].createdAt.getTime();
      const diezAniosEnMs = 10 * 365 * 24 * 60 * 60 * 1000;
      if (antiguedad < diezAniosEnMs) {
        throw new InvarianteVioladoError('Historial debe conservarse por al menos 10 años');
      }
    }
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc10-business-rules.ts
export class ReglasNegocioUC10 {
  // BR-UC10-001: Gestión de versionado temporal
  public static async crearVersion(
    atributo: AtributoVersionado,
    valor: ValorAtributo,
    unidad: UnidadMedida,
    validFrom: DateTime,
    actor: ActorContext,
    firmaDigital: FirmaDigital | null,
    justificacion: Justificacion | null,
    atributoVersionadoRepository: AtributoVersionadoRepository
  ): Promise<Result<Version, Error>> {
    // Validar invariantes
    InvarianteUC10.asegurarValorEnRango(valor, atributo.rangoValido);
    InvarianteUC10.asegurarUnidadCompatible(unidad, atributo.tipoAtributo);
    InvarianteUC10.asegurarFirmaDigitalValida(firmaDigital, atributo.esCritico());
    InvarianteUC10.asegurarJustificacionObligatoria(justificacion, atributo.esCritico());
    InvarianteUC10.asegurarEquinoValido(atributo.equinoId, await equinoRepository.findEquinoById(atributo.equinoId));
    
    // Crear versión
    const version = atributo.crearVersion(valor, unidad, validFrom, actor, firmaDigital, justificacion);
    if (version.isFailure) return Result.fail(version.error);
    
    await atributoVersionadoRepository.save(atributo);
    
    return Result.ok(version.value);
  }
  
  // BR-UC10-011: Alerta de cambio anómalo
  public static async detectarAnomalia(
    atributo: AtributoVersionado,
    valor: ValorAtributo,
    configuracionUmbrales: ConfiguracionUmbrales,
    alertaRepository: AlertaRepository
  ): Promise<Result<AlertaAnomalia, Error>> {
    if (configuracionUmbrales.excedeUmbral(valor, atributo.versiones)) {
      const alerta = AlertaAnomalia.crear(
        atributo.id,
        configuracionUmbrales.id,
        TipoAlertaEnum.CambioAnomalo,
        SeveridadAlertaEnum.Alta,
        `Cambio anómalo detectado: ${valor.valor}`,
        new Date()
      );
      if (alerta.isFailure) return Result.fail(alerta.error);
      
      await alertaRepository.save(alerta.value);
      
      return Result.ok(alerta.value);
    }
    
    return Result.fail(new NoAnomaliaDetectadaError());
  }
  
  // BR-UC10-015: Detección de tendencias
  public static async detectarTendencia(
    atributo: AtributoVersionado,
    patronTendencia: PatronTendencia,
    alertaRepository: AlertaRepository
  ): Promise<Result<AlertaTendencia, Error>> {
    const alerta = patronTendencia.detectar(atributo.versiones);
    if (alerta.isFailure) return Result.fail(alerta.error);
    
    await alertaRepository.save(alerta.value);
    
    return Result.ok(alerta.value);
  }
  
  // BR-UC10-010: Sincronización eventual con UMA-15/17
  public static async sincronizarConUMA15(
    atributo: AtributoVersionado,
    uma15Integration: UMA15Integration
  ): Promise<Result<void, Error>> {
    try {
      await uma15Integration.sincronizarAtributo(atributo);
    } catch (error) {
      // Fallback asíncrono
      return Result.fail(error);
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC10-015: Fallback de sincronización
  public static async handleFallbackSincronizacion(
    atributo: AtributoVersionado,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    await fallbackManager.handleUMA15Fallback(atributo);
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Creación Completa de Atributo Versionado con Validación Exitosa

```typescript
// examples/creacion-completa.ts
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';
import { ValorAtributo } from '../domain/value-objects/valor-atributo.vo';
import { UnidadMedida } from '../domain/value-objects/unidad-medida.vo';
import { RangoValido } from '../domain/value-objects/rango-valido.vo';
import { TipoAtributoEnum } from '../domain/value-objects/tipo-atributo.enum';
import { AtributoCoordinator } from '../application/services/atributo-coordinator.service';

async function ejemploCreacionCompleta() {
  // 1. Crear valor del atributo
  const valor = ValorAtributo.crear(450, 'Numerico');
  if (valor.isFailure) {
    console.error('Error:', valor.error.message);
    return;
  }
  
  // 2. Crear unidad de medida
  const unidad = UnidadMedida.crear('kg', 'Kilogramo', 'kg');
  if (unidad.isFailure) {
    console.error('Error:', unidad.error.message);
    return;
  }
  
  // 3. Crear rango válido
  const rango = RangoValido.crear(200, 1200, 'Equino', 'Purasangre', 0, 30);
  if (rango.isFailure) {
    console.error('Error:', rango.error.message);
    return;
  }
  
  // 4. Crear comando
  const command = new CrearVersionCommand(
    'atributo-uuid-123',
    valor.value,
    TipoDatoEnum.Numerico,
    unidad.value.codigoUCUM,
    unidad.value.nombre,
    unidad.value.simbolo,
    new Date(),
    null, // No firma digital (atributo no crítico)
    null  // No justificación (atributo no crítico)
  );
  
  // 5. Crear actor
  const actor = new ActorContext(
    'did:hayate:vet-789',
    'tenant-123-uuid',
    'token',
    true // MFA verified
  );
  
  // 6. Registrar atributo
  const coordinator = container.get<AtributoCoordinator>('AtributoCoordinator');
  const resultado = await coordinator.crearVersion(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Atributo versionado creado exitosamente:', resultado.value.id);
  console.log('Estado:', resultado.value.estado);
  console.log('Tipo:', resultado.value.tipoAtributo);
}
```

### 13.2. Ejemplo 2: Creación de Versión con Firma Digital

```typescript
// examples/version-con-firma.ts
import { FirmaDigital } from '../domain/value-objects/firma-digital.vo';
import { Justificacion } from '../domain/value-objects/justificacion.vo';
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';
import { AtributoCoordinator } from '../application/services/atributo-coordinator.service';

async function ejemploVersionConFirma() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;
  
  // 2. Crear nuevo valor
  const nuevoValor = ValorAtributo.crear(460, 'Numerico');
  if (nuevoValor.isFailure) return;
  
  // 3. Crear firma digital
  const firma = await FirmaDigital.crear(
    'Ed25519',
    'firma-valor',
    'certificado-valor',
    new Date(),
    actor.did
  );
  if (firma.isFailure) return;
  
  // 4. Crear justificación
  const justificacionTexto = 'Control rutinario mensual. El equino muestra buena condición física.';
  const justificacion = await Justificacion.crear(justificacionTexto);
  if (justificacion.isFailure) return;
  
  // 5. Crear comando
  const command = new CrearVersionCommand(
    atributo.value.id,
    nuevoValor.value,
    TipoDatoEnum.Numerico,
    'kg',
    'Kilogramo',
    'kg',
    new Date(),
    firma.value,
    justificacionTexto
  );
  
  // 6. Crear actor con MFA
  const actor = new ActorContext(
    'did:hayate:vet-789',
    'tenant-123-uuid',
    'token',
    true, // MFA verified
    'mfa-code'
  );
  
  // 7. Crear versión
  const coordinator = container.get<AtributoCoordinator>('AtributoCoordinator');
  const resultado = await coordinator.crearVersion(command, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Versión creada exitosamente:', resultado.value.id);
  console.log('Estado:', resultado.value.estado);
}
```

### 13.3. Ejemplo 3: Fallback a Sincronización Local cuando UMA-15 no está Disponible

```typescript
// examples/fallback-uma15.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackUMA15() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;
  
  // 2. Intentar sincronizar con UMA-15
  try {
    await uma15Client.sincronizarAtributo(atributo.value);
  } catch (error) {
    console.warn('UMA-15 no disponible, activando fallback');
    
    // 3. Fallback a buffer local
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleUMA15Fallback(atributo.value);
    
    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }
    
    console.log('Atributo bufferizado para sincronización posterior');
  }
}
```

### 13.4. Ejemplo 4: Consulta "As Of Date"

```typescript
// examples/consulta-as-of-date.ts
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';
import { AtributoCoordinator } from '../application/services/atributo-coordinator.service';

async function ejemploConsultaAsOfDate() {
  // 1. Crear actor
  const actor = new ActorContext(
    'did:hayate:vet-789',
    'tenant-123-uuid',
    'token'
  );
  
  // 2. Consultar versión en fecha específica
  const coordinator = container.get<AtributoCoordinator>('AtributoCoordinator');
  const fechaConsulta = new Date('2026-06-15T10:00:00Z');
  const resultado = await coordinator.consultarAsOfDate('atributo-uuid', fechaConsulta, actor);
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Versión vigente en', fechaConsulta, ':', resultado.value);
  console.log('Valor:', resultado.value.valor);
  console.log('Período de vigencia:', resultado.value.periodoVigencia);
}
```

### 13.5. Ejemplo 5: Detección de Anomalía

```typescript
// examples/deteccion-anomalia.ts
import { DetectorAnomalias } from '../application/services/detector-anomalias.service';
import { ConfiguracionUmbrales } from '../domain/value-objects/configuracion-umbrales.vo';

async function ejemploDeteccionAnomalia() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;
  
  // 2. Cargar configuración de umbrales
  const configuracion = await configuracionUmbralesRepository.findByTipoAtributo(atributo.value.tipoAtributo);
  if (configuracion.isFailure) return;
  
  // 3. Detectar anomalía
  const nuevoValor = ValorAtributo.crear(380, 'Numerico'); // Pérdida de 70kg en 7 días
  if (nuevoValor.isFailure) return;
  
  const detector = container.get<DetectorAnomalias>('DetectorAnomalias');
  const alerta = await detector.detectarAnomalia(atributo.value, nuevoValor.value, configuracion.value);
  
  if (alerta.isSuccess) {
    console.log('Anomalía detectada:', alerta.value.descripcion);
    // Generar alerta al veterinario y propietario
  }
}
```

### 13.6. Ejemplo 6: Restauración de Versión Anterior

```typescript
// examples/restauracion-version.ts
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';
import { FirmaDigital } from '../domain/value-objects/firma-digital.vo';
import { Justificacion } from '../domain/value-objects/justificacion.vo';
import { AtributoCoordinator } from '../application/services/atributo-coordinator.service';

async function ejemploRestauracionVersion() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;
  
  // 2. Seleccionar versión a restaurar
  const versionARestaurar = atributo.value.versiones.find(v => v.id === 'version-uuid');
  if (!versionARestaurar) {
    console.error('Versión no encontrada');
    return;
  }
  
  // 3. Crear firma digital
  const firma = await FirmaDigital.crear(
    'Ed25519',
    'firma-valor',
    'certificado-valor',
    new Date(),
    actor.did
  );
  if (firma.isFailure) return;
  
  // 4. Crear justificación
  const justificacionTexto = 'Restauración de versión anterior por error en registro.';
  const justificacion = await Justificacion.crear(justificacionTexto);
  if (justificacion.isFailure) return;
  
  // 5. Crear actor
  const actor = new ActorContext(
    'did:hayate:vet-789',
    'tenant-123-uuid',
    'token'
  );
  
  // 6. Restaurar versión
  const coordinator = container.get<AtributoCoordinator>('AtributoCoordinator');
  const resultado = await coordinator.restaurarVersion(
    atributo.value.id,
    versionARestaurar.id,
    actor,
    firma.value,
    justificacion.value
  );
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Versión restaurada exitosamente:', resultado.value.id);
}
```

### 13.7. Ejemplo 7: Exportación de Historial en HL7 FHIR

```typescript
// examples/exportacion-fhir.ts
import { ExportadorHistorial } from '../application/services/exportador-historial.service';
import { FormatoExportacionEnum } from '../domain/value-objects/formato-exportacion.enum';
import { PeriodoVigencia } from '../domain/value-objects/periodo-vigencia.vo';

async function ejemploExportacionFHIR() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;
  
  // 2. Crear rango de fechas
  const rangoFechas = PeriodoVigencia.crear(new Date('2026-01-01'), new Date('2026-12-31'));
  if (rangoFechas.isFailure) return;
  
  // 3. Exportar historial
  const exportador = container.get<ExportadorHistorial>('ExportadorHistorial');
  const resultado = await exportador.exportarFHIR(
    atributo.value,
    rangoFechas.value
  );
  
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Historial exportado exitosamente en formato HL7 FHIR');
  console.log('Bundle FHIR:', resultado.value.contenidoFHIR);
}
```

### 13.8. Ejemplo 8: Integración Bidireccional con UMA-15, UMA-17 y SENASA

```typescript
// examples/integracion-uma15-uma17-senasa.ts
import { UMA15Integration } from '../application/services/uma15-integration.service';
import { UMA17Integration } from '../application/services/uma17-integration.service';
import { SENASANotifier } from '../application/services/senasa-notifier.service';

async function ejemploIntegracionUMA15UMA17SENASA() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;
  
  // 2. Integración con UMA-15
  const uma15Int = container.get<UMA15Integration>('UMA15Integration');
  await uma15Int.sincronizarAtributo(atributo.value);
  
  // 3. Integración con UMA-17 (solo si es atributo crítico)
  if (atributo.value.esCritico()) {
    const uma17Int = container.get<UMA17Integration>('UMA17Integration');
    await uma17Int.sincronizarAtributo(atributo.value);
  }
  
  // 4. Notificación a SENASA (solo si es atributo crítico)
  if (atributo.value.esCritico()) {
    const senasaNotif = container.get<SENASANotifier>('SENASANotifier');
    await senasaNotif.notificarCambio(atributo.value);
  }
  
  // 5. Emitir eventos
  atributo.value.addEvent(new AtributoVersionadoEvent({
    atributoId: atributo.value.id,
    equinoId: atributo.value.equinoId,
    valor: atributo.value.valorActual,
    timestamp: new Date(),
  }));
  
  await atributoRepository.save(atributo.value);
  
  console.log('Integración con UMA-15, UMA-17 y SENASA completada');
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: AtributoVersionado aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 14.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **AtributoVersionado** | `uma.atributos_versionados` | Aggregate root table |
| **Version** | `uma.versiones` | Entity table |
| **Snapshot** | `uma.snapshots` | Entity table |
| **Delta** | `uma.deltas` | Entity table |
| **AlertaAnomalia** | `uma.alertas_anomalias` | Entity table |
| **AlertaTendencia** | `uma.alertas_tendencias` | Entity table |
| **ValorAtributo** | `uma.valores_atributo` | Value object table |
| **UnidadMedida** | `uma.unidades_medida` | Value object table |
| **RangoValido** | `uma.rangos_validos` | Value object table |
| **PeriodoVigencia** | `uma.periodos_vigencia` | Value object table |
| **FirmaDigital** | `uma.firmas_digitales` | Value object table |
| **Justificacion** | `uma.justificaciones` | Value object table (cifrado) |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |
| **ConfiguracionUmbrales** | `uma.configuraciones_umbrales` | Value object table |
| **PatronTendencia** | `uma.patrones_tendencia` | Value object table |
| **FHIRBundle** | `uma.fhir_bundles` | Value object table |
| **ExportFormat** | `uma.export_formats` | Value object table |

### 14.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en atributo_id, equino_id, valid_from, valid_to |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Temporal queries** | -60% query time | Índices en valid_from y valid_to |
| **Snapshot/Delta storage** | -70% storage | Snapshot para primera versión, deltas para posteriores |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |
| **Partitioning by fecha** | -40% query time | Particionado por año para versiones |

### 14.4. Schema Inicial

```sql
-- Schema completo para UC10
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.atributos_versionados (con optimistic locking)
-- - uma.versiones (con append-only)
-- - uma.snapshots
-- - uma.deltas
-- - uma.alertas_anomalias (con append-only)
-- - uma.alertas_tendencias (con append-only)
-- - uma.valores_atributo
-- - uma.unidades_medida
-- - uma.rangos_validos
-- - uma.periodos_vigencia
-- - uma.firmas_digitales
-- - uma.justificaciones (cifrado)
-- - uma.audit_entries (append-only)
-- - uma.configuraciones_umbrales
-- - uma.patrones_tendencia
-- - uma.fhir_bundles
-- - uma.export_formats

-- Índices críticos:
CREATE UNIQUE INDEX idx_atributos_equino_tipo ON uma.atributos_versionados(equino_id, tipo_atributo) WHERE estado = 'Activo';
CREATE INDEX idx_atributos_equino ON uma.atributos_versionados(equino_id);
CREATE INDEX idx_atributos_tenant ON uma.atributos_versionados(tenant_id);
CREATE INDEX idx_atributos_estado ON uma.atributos_versionados(estado);
CREATE INDEX idx_atributos_fecha ON uma.atributos_versionados(created_at DESC);
CREATE INDEX idx_versiones_atributo ON uma.versiones(atributo_id);
CREATE INDEX idx_versiones_valid_from ON uma.versiones(valid_from);
CREATE INDEX idx_versiones_valid_to ON uma.versiones(valid_to);
CREATE INDEX idx_versiones_estado ON uma.versiones(estado);
CREATE INDEX idx_alertas_anomalias_atributo ON uma.alertas_anomalias(atributo_id);
CREATE INDEX idx_alertas_anomalias_severidad ON uma.alertas_anomalias(severidad);
CREATE INDEX idx_alertas_anomalias_resuelta ON uma.alertas_anomalias(resuelta) WHERE resuelta = FALSE;
CREATE INDEX idx_alertas_tendencias_atributo ON uma.alertas_tendencias(atributo_id);
CREATE INDEX idx_alertas_tendencias_severidad ON uma.alertas_tendencias(severidad);
CREATE INDEX idx_alertas_tendencias_resuelta ON uma.alertas_tendencias(resuelta) WHERE resuelta = FALSE;
CREATE INDEX idx_valores_atributo_tipo ON uma.valores_atributo(tipo_dato);
CREATE INDEX idx_unidades_medida_codigo ON uma.unidades_medida(codigo_ucum);
CREATE INDEX idx_rangos_validos_especie ON uma.rangos_validos(especie);
CREATE INDEX idx_rangos_validos_raza ON uma.rangos_validos(raza);
CREATE INDEX idx_periodos_vigencia_valid_from ON uma.periodos_vigencia(valid_from);
CREATE INDEX idx_periodos_vigencia_valid_to ON uma.periodos_vigencia(valid_to);
CREATE INDEX idx_firmas_digitales_actor ON uma.firmas_digitales(actor_did);
CREATE INDEX idx_audit_atributo ON uma.audit_entries(recurso);

-- Triggers append-only:
CREATE TRIGGER versiones_no_update
    BEFORE UPDATE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_versiones_update();

CREATE TRIGGER versiones_no_delete
    BEFORE DELETE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_versiones_update();

CREATE TRIGGER alertas_anomalias_no_update
    BEFORE UPDATE ON uma.alertas_anomalias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_anomalias_no_delete
    BEFORE DELETE ON uma.alertas_anomalias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_tendencias_no_update
    BEFORE UPDATE ON uma.alertas_tendencias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_tendencias_no_delete
    BEFORE DELETE ON uma.alertas_tendencias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_update();

-- Triggers de cifrado:
CREATE TRIGGER justificaciones_cifrar
    BEFORE INSERT OR UPDATE OF texto_cifrado ON uma.justificaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_justificacion();

-- Triggers de validación temporal:
CREATE TRIGGER versiones_validar_no_superposicion
    BEFORE INSERT OR UPDATE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_no_superposicion();

-- Row Level Security:
ALTER TABLE uma.atributos_versionados ENABLE ROW LEVEL SECURITY;
CREATE POLICY atributos_tenant_isolation ON uma.atributos_versionados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.snapshots ENABLE ROW LEVEL SECURITY;
CREATE POLICY snapshots_tenant_isolation ON uma.snapshots
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.deltas ENABLE ROW LEVEL SECURITY;
CREATE POLICY deltas_tenant_isolation ON uma.deltas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.alertas_anomalias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_anomalias_tenant_isolation ON uma.alertas_anomalias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.alertas_tendencias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_tendencias_tenant_isolation ON uma.alertas_tendencias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.valores_atributo ENABLE ROW LEVEL SECURITY;
CREATE POLICY valores_tenant_isolation ON uma.valores_atributo
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.unidades_medida ENABLE ROW LEVEL SECURITY;
CREATE POLICY unidades_tenant_isolation ON uma.unidades_medida
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.rangos_validos ENABLE ROW LEVEL SECURITY;
CREATE POLICY rangos_tenant_isolation ON uma.rangos_validos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.periodos_vigencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY periodos_tenant_isolation ON uma.periodos_vigencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.firmas_digitales ENABLE ROW LEVEL SECURITY;
CREATE POLICY firmas_tenant_isolation ON uma.firmas_digitales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.justificaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY justificaciones_tenant_isolation ON uma.justificaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.configuraciones_umbrales ENABLE ROW LEVEL SECURITY;
CREATE POLICY configuraciones_tenant_isolation ON uma.configuraciones_umbrales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.patrones_tendencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY patrones_tenant_isolation ON uma.patrones_tendencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.fhir_bundles ENABLE ROW LEVEL SECURITY;
CREATE POLICY fhir_bundles_tenant_isolation ON uma.fhir_bundles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.export_formats ENABLE ROW LEVEL SECURITY;
CREATE POLICY export_formats_tenant_isolation ON uma.export_formats
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants:
GRANT SELECT, INSERT, UPDATE ON uma.atributos_versionados TO uma_app_role;
REVOKE DELETE ON uma.atributos_versionados FROM uma_app_role; -- Solo soft delete

GRANT SELECT, INSERT, UPDATE ON uma.versiones TO uma_app_role;
REVOKE DELETE ON uma.versiones FROM uma_app_role;

GRANT SELECT, INSERT ON uma.snapshots TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.snapshots FROM uma_app_role;

GRANT SELECT, INSERT ON uma.deltas TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.deltas FROM uma_app_role;

REVOKE UPDATE, DELETE ON uma.alertas_anomalias FROM PUBLIC;
GRANT INSERT, SELECT ON uma.alertas_anomalias TO uma_app_role;
GRANT SELECT ON uma.alertas_anomalias TO uma_audit_role;

REVOKE UPDATE, DELETE ON uma.alertas_tendencias FROM PUBLIC;
GRANT INSERT, SELECT ON uma.alertas_tendencias TO uma_app_role;
GRANT SELECT ON uma.alertas_tendencias TO uma_audit_role;

GRANT SELECT, INSERT ON uma.valores_atributo TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.valores_atributo FROM uma_app_role;

GRANT SELECT, INSERT ON uma.unidades_medida TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.unidades_medida FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.rangos_validos TO uma_app_role;
REVOKE DELETE ON uma.rangos_validos FROM uma_app_role;

GRANT SELECT, INSERT ON uma.periodos_vigencia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.periodos_vigencia FROM uma_app_role;

GRANT SELECT, INSERT ON uma.firmas_digitales TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.firmas_digitales FROM uma_app_role;

REVOKE UPDATE, DELETE ON uma.justificaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.justificaciones TO uma_app_role;
GRANT SELECT ON uma.justificaciones TO uma_dpo_role;

REVOKE UPDATE, DELETE ON uma.audit_entries FROM PUBLIC;
GRANT INSERT, SELECT ON uma.audit_entries TO uma_app_role;
GRANT SELECT ON uma.audit_entries TO uma_audit_role;

GRANT SELECT, INSERT, UPDATE ON uma.configuraciones_umbrales TO uma_app_role;
REVOKE DELETE ON uma.configuraciones_umbrales FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.patrones_tendencia TO uma_app_role;
REVOKE DELETE ON uma.patrones_tendencia FROM uma_app_role;

GRANT SELECT, INSERT ON uma.fhir_bundles TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.fhir_bundles FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.export_formats TO uma_app_role;
REVOKE DELETE ON uma.export_formats FROM uma_app_role;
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
| **Hash de integridad** | SHA-256 | Checksum en ValorAtributo, Justificacion |
| **Cifrado en reposo** | AES-256-GCM | Justificacion, Snapshot, Delta |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | AuditEntry |
| **Timestamp** | RFC 3161 | AuditEntry.timestamp |
| **Firma Digital** | Certificado X.509 + biometría | FirmaDigital VO |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Firma digital del veterinario** | FirmaDigitalValidator | Suplantación de identidad |
| **Justificación cifrada** | GestorJustificaciones | Fuga de datos personales |
| **Audit trail inmutable** | AuditTrailManager + KIZUSHI | Repudiación |
| **Historial append-only** | Version + triggers | Modificación de historial |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Fallback asíncrono** | FallbackManager | Bloqueo por UMA-15/17/SENASA caídos |
| **Reconciliation** | ReconciliationService | Inconsistencias con sistemas externos |
| **ML detection** | DetectorAnomalias, DetectorTendencias | Cambios anómalos no detectados |

---

## 16. Consideraciones Regulatorias y Éticas

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC10 |
|----------|-----------|------------------------|
| **HL7 FHIR R4** | Intercambio de datos clínicos | FHIRConverter, ExportadorHistorial |
| **UCUM** | Unidades de medida estándar | UnidadMedida VO, ValidadorAtributos |
| **Escala de Henneke** | Condición corporal equina | RangoValido VO |
| **SENASA Res. 211/2019** | Notificación de atributos críticos | NotificadorSENASA |
| **Ley 14.346** | Trazabilidad histórica | AuditEntry con PQC + LTV |
| **GDPR Art. 5** | Minimización de datos | Solo atributos necesarios |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito |
| **GDPR Art. 16** | Derecho de rectificación | GestorVersiones (restauración) |
| **GDPR Art. 20** | Derecho a la portabilidad | ExportadorHistorial |
| **ISO 11784/11785** | Vinculación atributos-microchip | AtributoVersionado |
| **UELN Standard** | Formato de UELN | AtributoVersionado |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers |
| **SOC 2 Type II** | Controles de seguridad | FirmaDigitalValidator, AuditTrailManager |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC |

### 16.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Justificaciones)** | Cifrado AES-256-GCM | GestorJustificaciones |
| **Consent** | Consentimiento explícito para atributos clínicos | Consentimiento tracking |
| **Transparency** | Historial visible | HistorialUI |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo atributos necesarios | Catálogo cerrado de atributos |
| **Purpose Limitation** | Solo para cuidado del equino | Todos los componentes |
| **No Repudio** | Firma PQC + LTV + Firma Digital | SealingManager, FirmaDigitalValidator |
| **Right to Rectification** | Restauración de versiones | GestorVersiones |
| **Right to Portability** | Exportación en HL7 FHIR | ExportadorHistorial, FHIRConverter |

### 16.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **HL7 FHIR R4: Intercambio clínico** | FHIRConverter, ExportadorHistorial | Integration test |
| **UCUM: Unidades estándar** | UnidadMedida, ValidadorAtributos | Unit test |
| **Escala de Henneke: Condición corporal** | RangoValido | Unit test |
| **SENASA Res. 211/2019: Notificación** | NotificadorSENASA | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **GDPR Art. 5: Minimización** | Catálogo de atributos | Privacy audit |
| **GDPR Art. 7: Consentimiento** | Consentimiento tracking | Legal audit |
| **GDPR Art. 16: Rectificación** | GestorVersiones (restauración) | Legal audit |
| **GDPR Art. 20: Portabilidad** | ExportadorHistorial | Legal audit |
| **Ley 14.346: Trazabilidad histórica** | Version, AuditEntry | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | FirmaDigitalValidator, AuditTrailManager | External audit |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **AtributoCoordinator** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **ValidadorAtributos** | 100ms | 180ms | 200ms | < 200ms |
| **GestorVersiones** | 200ms | 350ms | 400ms | < 400ms |
| **GestorSnapshots** | 50ms | 90ms | 100ms | < 100ms |
| **GestorDeltas** | 50ms | 90ms | 100ms | < 100ms |
| **GestorAlertas** | 100ms | 180ms | 200ms | < 200ms |
| **DetectorAnomalias** | 200ms | 450ms | 500ms | < 500ms |
| **DetectorTendencias** | 200ms | 450ms | 500ms | < 500ms |
| **SincronizadorUMA15** | 250ms | 450ms | 500ms | < 500ms |
| **SincronizadorUMA17** | 250ms | 450ms | 500ms | < 500ms |
| **NotificadorSENASA** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 250ms | 450ms | 500ms | < 500ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 250ms | 450ms | 500ms | < 500ms |
| **FirmaDigitalValidator** | 100ms | 180ms | 200ms | < 200ms |
| **ExportadorHistorial** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |
| **JobScheduler** | 50ms | 90ms | 100ms | < 100ms |
| **ReconciliationService** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **FHIRConverter** | 200ms | 450ms | 500ms | < 500ms |
| **GestorJustificaciones** | 100ms | 180ms | 200ms | < 200ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de rangos** | ValidadorAtributos | -50% latencia |
| **Cache de unidades** | ValidadorAtributos | -40% latencia |
| **Validaciones en paralelo** | ValidadorAtributos | -30% latencia |
| **Snapshot/Delta optimization** | GestorSnapshots, GestorDeltas | -70% storage |
| **Audit asíncrono** | AuditTrailManager | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Sincronización asíncrona** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA | No bloquea |
| **Detección ML asíncrona** | DetectorAnomalias, DetectorTendencias | No bloquea |
| **Circuit breakers** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA | Previene cascading failures |
| **Fallback a buffer local** | FallbackManager | No bloquea |
| **Batch processing** | GestorAlertas | -40% latencia |
| **FHIR batch conversion** | FHIRConverter | -50% latencia |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Notificación SENASA** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Detección ML** | Modelo ML complejo | GPU acceleration | Data Scientist |
| **Sincronización UMA-15/17** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Exportación FHIR** | Conversión compleja | Batch processing | Integration Lead |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **AtributoVersionado** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **Version** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **Snapshot** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **Delta** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **AlertaAnomalia** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **AlertaTendencia** | `04_Initial_Domain_Model.md` Sección 7.6 |
| **ValorAtributo** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **UnidadMedida** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **RangoValido** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **PeriodoVigencia** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **FirmaDigital** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **Justificacion** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.7 |
| **FirmaHibrida** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **ConfiguracionUmbrales** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **PatronTendencia** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **FHIRBundle** | `04_Initial_Domain_Model.md` Sección 8.11 |
| **ExportFormat** | `04_Initial_Domain_Model.md` Sección 8.12 |
| **AtributoCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **ValidadorAtributos** | `06_Robustness_Diagram.md` C-002 |
| **GestorVersiones** | `06_Robustness_Diagram.md` C-003 |
| **GestorSnapshots** | `06_Robustness_Diagram.md` C-004 |
| **GestorDeltas** | `06_Robustness_Diagram.md` C-005 |
| **GestorAlertas** | `06_Robustness_Diagram.md` C-006 |
| **DetectorAnomalias** | `06_Robustness_Diagram.md` C-007 |
| **DetectorTendencias** | `06_Robustness_Diagram.md` C-008 |
| **SincronizadorUMA15** | `06_Robustness_Diagram.md` C-009 |
| **SincronizadorUMA17** | `06_Robustness_Diagram.md` C-010 |
| **NotificadorSENASA** | `06_Robustness_Diagram.md` C-011 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-012 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-013 |
| **SealingManager** | `06_Robustness_Diagram.md` C-014 |
| **FirmaDigitalValidator** | `06_Robustness_Diagram.md` C-015 |
| **ExportadorHistorial** | `06_Robustness_Diagram.md` C-016 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-017 |
| **JobScheduler** | `06_Robustness_Diagram.md` C-018 |
| **ReconciliationService** | `06_Robustness_Diagram.md` C-019 |
| **FHIRConverter** | `06_Robustness_Diagram.md` C-020 |
| **GestorJustificaciones** | `06_Robustness_Diagram.md` C-021 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **AtributoVersionado** | `10_UC_Specific_Data_Model.md` (tabla `uma.atributos_versionados`) |
| **Version** | `10_UC_Specific_Data_Model.md` (tabla `uma.versiones`) |
| **Snapshot** | `10_UC_Specific_Data_Model.md` (tabla `uma.snapshots`) |
| **Delta** | `10_UC_Specific_Data_Model.md` (tabla `uma.deltas`) |
| **AlertaAnomalia** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_anomalias`) |
| **AlertaTendencia** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_tendencias`) |
| **ValorAtributo** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **UnidadMedida** | `08_Final_Class_Design.md` (implementación) |
| **RangoValido** | `08_Final_Class_Design.md` (implementación) |
| **PeriodoVigencia** | `08_Final_Class_Design.md` (implementación) |
| **FirmaDigital** | `09_Cryptographic_Standards.md` (cifrado) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ConfiguracionUmbrales** | `08_Final_Class_Design.md` (implementación) |
| **PatronTendencia** | `08_Final_Class_Design.md` (implementación) |
| **FHIRBundle** | `08_Final_Class_Design.md` (implementación) |
| **ExportFormat** | `08_Final_Class_Design.md` (implementación) |
| **AtributoCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **AtributoController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **AtributoVersionadoEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **VersionRestauradaEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AlertaAnomalaGeneradaEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AlertaTendenciaGeneradaEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SincronizacionCompletadaEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **HistorialExportadoEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **AtributoVersionado** | RF-001 a RF-026 | RNF-001 a RNF-015 | BR-UMA-10-001 a BR-UMA-10-015 | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | UMA-10-T-* |
| **Version** | RF-001, RF-006 | RNF-001, RNF-005 | BR-UMA-10-001, BR-UMA-10-002, BR-UMA-10-003 | POST /v1/atributos/{id}/versiones | AtributoVersionado, VersionRestaurada | UMA-10-T-I-01 |
| **Snapshot** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-02 |
| **Delta** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-03 |
| **AlertaAnomalia** | RF-019 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas/anomalias | AlertaAnomalaGenerada | UMA-10-T-I-04 |
| **AlertaTendencia** | RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas/tendencias | AlertaTendenciaGenerada | UMA-10-T-I-05 |
| **ValorAtributo** | RF-001 | RNF-005 | BR-UMA-10-004 | POST /v1/atributos | — | UMA-10-T-U-01 |
| **UnidadMedida** | RF-010 | RNF-005 | BR-UMA-10-005 | POST /v1/atributos | — | UMA-10-T-U-02 |
| **RangoValido** | RF-009 | RNF-005 | BR-UMA-10-004 | POST /v1/atributos | — | UMA-10-T-U-03 |
| **PeriodoVigencia** | RF-002 | RNF-001 | BR-UMA-10-002, BR-UMA-10-003 | POST /v1/atributos | — | UMA-10-T-U-04 |
| **FirmaDigital** | RF-014 | RNF-009 | BR-UMA-10-006 | POST /v1/atributos | — | UMA-10-T-U-05 |
| **Justificacion** | RF-016 | RNF-007 | BR-UMA-10-007 | POST /v1/atributos | — | UMA-10-T-U-06 |
| **AuditEntry** | RF-015, RF-017 | RNF-010 | BR-UMA-10-008 | GET /v1/audit | — | UMA-10-T-I-06 |
| **FirmaHibrida** | RF-015 | RNF-010 | BR-UMA-10-008 | POST /v1/audit | — | UMA-10-T-I-07 |
| **ConfiguracionUmbrales** | RF-019 | RNF-009 | BR-UMA-10-011 | POST /v1/configuraciones/umbrales | — | UMA-10-T-U-07 |
| **PatronTendencia** | RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/configuraciones/tendencias | — | UMA-10-T-U-08 |
| **FHIRBundle** | RF-025 | RNF-013 | BR-UMA-10-014 | POST /v1/export/fhir | — | UMA-10-T-I-08 |
| **ExportFormat** | RF-007 | RNF-013 | BR-UMA-10-014 | POST /v1/export | — | UMA-10-T-I-09 |
| **AtributoCoordinator** | RF-001 a RF-026 | RNF-001 a RNF-015 | BR-UMA-10-001 a BR-UMA-10-015 | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | UMA-10-T-I-01 |
| **ValidadorAtributos** | RF-009 a RF-013 | RNF-005 | BR-UMA-10-004, BR-UMA-10-005, BR-UMA-10-009 | POST /v1/atributos | — | UMA-10-T-U-03 |
| **GestorVersiones** | RF-001, RF-006 | RNF-001, RNF-005 | BR-UMA-10-001, BR-UMA-10-002, BR-UMA-10-003, BR-UMA-10-013 | POST /v1/atributos/{id}/versiones | AtributoVersionado, VersionRestaurada | UMA-10-T-I-01 |
| **GestorSnapshots** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-02 |
| **GestorDeltas** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-03 |
| **GestorAlertas** | RF-019, RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas | AlertaAnomalaGenerada, AlertaTendenciaGenerada | UMA-10-T-I-04 |
| **DetectorAnomalias** | RF-019 | RNF-009 | BR-UMA-10-011 | Detector ML | AlertaAnomalaGenerada | UMA-10-T-I-09 |
| **DetectorTendencias** | RF-020 | RNF-009 | BR-UMA-10-011 | Detector ML | AlertaTendenciaGenerada | UMA-10-T-I-10 |
| **SincronizadorUMA15** | RF-023 | RNF-001 | BR-UMA-10-010, BR-UMA-10-015 | UMA-15 API | SincronizacionCompletada | UMA-10-T-I-06 |
| **SincronizadorUMA17** | RF-024 | RNF-001 | BR-UMA-10-010, BR-UMA-10-015 | UMA-17 API | SincronizacionCompletada | UMA-10-T-I-07 |
| **NotificadorSENASA** | RF-021 | RNF-011 | SENASA Res. 211/2019 | SENASA API | — | UMA-10-T-I-08 |
| **AuditTrailManager** | RF-015, RF-017 | RNF-010 | BR-UMA-10-008 | GET /v1/audit | — | UMA-10-T-I-06 |
| **EventPublisher** | RF-015 | RNF-004 | — | Kafka | Todos | UMA-10-T-I-05 |
| **SealingManager** | RF-015 | RNF-010 | BR-UMA-10-008 | KIZUSHI | — | UMA-10-T-I-07 |
| **FirmaDigitalValidator** | RF-014 | RNF-009 | BR-UMA-10-006 | POST /v1/atributos | — | UMA-10-T-U-05 |
| **ExportadorHistorial** | RF-007, RF-025 | RNF-013 | BR-UMA-10-014 | POST /v1/export | HistorialExportado | UMA-10-T-I-09 |
| **FallbackManager** | RF-026 | RNF-001 | BR-UMA-10-015 | — | — | UMA-10-T-I-10 |
| **JobScheduler** | RF-026 | RNF-001 | BR-UMA-10-015 | — | — | UMA-10-T-I-11 |
| **ReconciliationService** | RF-026 | RNF-001 | BR-UMA-10-015 | UMA-15, UMA-17, SENASA API | — | UMA-10-T-I-12 |
| **FHIRConverter** | RF-025 | RNF-013 | BR-UMA-10-014 | HL7 FHIR R4 | — | UMA-10-T-I-08 |
| **GestorJustificaciones** | RF-016 | RNF-007 | BR-UMA-10-007 | POST /v1/atributos | — | UMA-10-T-U-06 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-10-001: AtributoVersionado como Aggregate Root con Gestión de Evolución Temporal

- **Estado**: ✅ Accepted
- **Contexto:** UC10 requiere gestión completa de atributos con versionado temporal, validación multi-nivel, sincronización con UMA-15/17/SENASA, detección de anomalías y tendencias, y exportación en formatos estándar.
- **Decisión**: Modelar AtributoVersionado como aggregate root con todas las operaciones de gestión de evolución temporal.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de atributos
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-CD-10-002: Version como Entity Separada para Preservación de Historial

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden necesitar consultar el estado de un atributo en fechas históricas específicas.
- **Decisión**: Modelar Version como entity separada con período de vigencia explícito (valid_from, valid_to).
- **Consecuencias**:
  - ✅ Consultas "as of date" eficientes
  - ✅ Preservación completa de historial
  - ✅ Audit trail específico
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI clara para visualización temporal

### 19.3. ADR-CD-10-003: Snapshot + Delta para Optimización de Storage

- **Estado**: ✅ Accepted
- **Contexto:** El historial de versiones puede crecer rápidamente, requiriendo optimización de storage.
- **Decisión**: Almacenar snapshot completo para la primera versión y deltas para versiones posteriores.
- **Consecuencias**:
  - ✅ Reducción de ~70% en storage
  - ✅ Reconstrucción eficiente de versiones históricas
  - ✅ Compliance con retención mínima de 10 años
  - ⚠️ Complejidad de lógica de reconstrucción
  - ⚠️ Requiere validación de integridad de deltas
  - ⚠️ Necesita backup de snapshots

### 19.4. ADR-CD-10-004: AlertaAnomalia y AlertaTendencia como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Las alertas de anomalías y tendencias son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar AlertaAnomalia y AlertaTendencia como entities separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de alertas
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 19.5. ADR-CD-10-005: ValorAtributo como VO con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** Los valores de atributos deben cumplir reglas estrictas de rangos y unidades.
- **Decisión**: Modelar ValorAtributo como VO con validaciones de rango y tipo de dato.
- **Consecuencias**:
  - ✅ Cumplimiento regulatorio
  - ✅ Prevención de entradas inválidas
  - ✅ Integridad de datos
  - ⚠️ Overhead de validación
  - ⚠️ Requiere mantenimiento de rangos
  - ⚠️ Necesita actualización de rangos por raza/edad

### 19.6. ADR-CD-10-006: UnidadMedida como VO con Estándar UCUM

- **Estado**: ✅ Accepted
- **Contexto:** Las unidades de medida deben seguir el estándar UCUM para interoperabilidad clínica.
- **Decisión**: Modelar UnidadMedida como VO con código UCUM, nombre y símbolo.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Cumplimiento de estándar UCUM
  - ✅ Conversión automática entre unidades
  - ⚠️ Complejidad de conversión
  - ⚠️ Requiere librería de conversión validada
  - ⚠️ Necesita mantenimiento de tabla de conversiones

### 19.7. ADR-CD-10-007: FirmaDigital como VO con Certificado X.509

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios en atributos clínicos críticos requieren firma digital válida del veterinario.
- **Decisión**: Modelar FirmaDigital como VO con algoritmo, valor de firma, certificado y fecha.
- **Consecuencias**:
  - ✅ No repudio criptográfico
  - ✅ Autenticación fuerte
  - ✅ Compliance regulatorio
  - ⚠️ Complejidad de gestión de certificados
  - ⚠️ Requiere infraestructura de PKI
  - ⚠️ Necesita proceso de renovación de certificados

### 19.8. ADR-CD-10-008: ConfiguracionUmbrales como VO Configurable

- **Estado**: ✅ Accepted
- **Contexto:** Los umbrales para detección de anomalías varían por tipo de atributo y requieren configuración.
- **Decisión**: Modelar ConfiguracionUmbrales como VO configurable con umbrales por tipo de atributo.
- **Consecuencias**:
  - ✅ Flexibilidad para configurar umbrales
  - ✅ Soporte para múltiples tipos de atributos
  - ✅ Detección precisa de anomalías
  - ⚠️ Requiere proceso de configuración
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita ajuste de umbrales por raza/edad

### 19.9. ADR-CD-10-009: PatronTendencia como VO con ML Adaptativo

- **Estado**: ✅ Accepted
- **Contexto:** Los patrones de tendencia requieren detección inteligente con ML adaptativo.
- **Decisión**: Modelar PatronTendencia como VO con tipo de patrón, parámetros y ventana de días.
- **Consecuencias**:
  - ✅ Detección proactiva de problemas
  - ✅ ML adaptativo mejora con el tiempo
  - ✅ Alertas tempranas al veterinario
  - ⚠️ Requiere datos históricos para entrenamiento
  - ⚠️ Posibles falsos positivos iniciales
  - ⚠️ Necesita monitoreo de precisión del modelo

### 19.10. ADR-CD-10-010: FHIRBundle como VO para Interoperabilidad Clínica

- **Estado**: ✅ Accepted
- **Contexto:** El historial de atributos debe exportarse en formato HL7 FHIR para interoperabilidad con sistemas clínicos externos.
- **Decisión**: Modelar FHIRBundle como VO con tipo de recurso y contenido FHIR.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Cumplimiento de estándar HL7 FHIR R4
  - ✅ Portabilidad de datos (GDPR Art. 20)
  - ⚠️ Complejidad de implementación de FHIR
  - ⚠️ Requiere certificación HL7
  - ⚠️ Necesita mantenimiento de schemas FHIR

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-10-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-CD-10-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-CD-10-003** | Race condition en versionado concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-CD-10-004** | UMA-15/17/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-CD-10-005** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CD-10-006** | Rangos no configurados para raza/edad | 3 | 3 | 9 | Proceso de configuración inicial + alertas | Data Architect |
| **RISK-CD-10-007** | Intento de fraude con manipulación de historial | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-CD-10-008** | Justificación con datos personales expuesta | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-CD-10-009** | Volumen de versiones mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + snapshot/delta optimization | SRE Lead |
| **RISK-CD-10-010** | Costos de storage exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-CD-10-011** | Conversión incorrecta de unidades | 2 | 4 | 8 | Librería UCUM validada + tests exhaustivos | QA Lead |
| **RISK-CD-10-012** | Falsos positivos en detección de anomalías | 3 | 3 | 9 | Umbrales configurables + validación veterinaria + ML adaptativo | Data Scientist |
| **RISK-CD-10-013** | Performance degradada con historial largo | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-CD-10-014** | Incompatibilidad con HL7 FHIR | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-CD-10-015** | Firma digital del Veterinario no válida | 1 | 5 | 5 | Validación de certificado + revocación + renovación automática | Security Lead |
| **RISK-CD-10-016** | Superposición temporal de versiones | 2 | 4 | 8 | Validación estricta de valid_from/valid_to + constraint UNIQUE | DBA Lead |
| **RISK-CD-10-017** | Versión vigente múltiple | 1 | 5 | 5 | Constraint UNIQUE en BD + validación en aplicación | DBA Lead |
| **RISK-CD-10-018** | Alertas sin configuración de umbrales/patrón | 2 | 3 | 6 | Validación estricta en aplicación | QA Lead |
| **RISK-CD-10-019** | Exportación en formato no soportado | 2 | 3 | 6 | Validación de formato en aplicación | QA Lead |
| **RISK-CD-10-020** | Sincronización no completada en < 5s | 3 | 3 | 9 | Monitoring de latencia + alertas | Integration Lead |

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
| **TOTAL** | **10 semanas** | UC10 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD+Version+Track+Alert operations validadas (crear versión, consultar historial, restaurar versión, exportar historial)
- [ ] Validación regulatoria validada (HL7 FHIR, UCUM, SENASA, Ley 14.346)
- [ ] Fallback graceful validado (3 fallbacks: UMA-15, UMA-17, SENASA)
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
- [ ] Regulatory audit pasado (HL7 FHIR, UCUM, SENASA, Ley 14.346)
- [ ] Ethics audit pasado (GDPR Art. 5, 7, 16, 20)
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
| `01_Requirements_Specification.md` (UMA-10) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-10) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-10) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-10) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-10) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-10) | C4, event storming |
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
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Final Class Design con ~80 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 25+ patrones de diseño aplicados, 10 ADRs, 20 riesgos, roadmap de implementación y referencias cruzadas completas |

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
- **Anexo R:** HL7 FHIR R4 Specification
- **Anexo S:** UCUM Specification
- **Anexo T:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo U:** ISO 11784/11785 Standard
- **Anexo V:** UELN Standard (WAHO)
- **Anexo W:** SENASA Resolución 211/2019
- **Anexo X:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Y:** GDPR Art. 5, 7, 16, 20
- **Anexo Z:** ISO 27001 - Security Management
- **Anexo AA:** SOC 2 Type II - Security Controls
- **Anexo AB:** Catálogo de Atributos Versionables con Rangos por Raza y Edad
- **Anexo AC:** Especificación de Conversión de Unidades (UCUM)
- **Anexo AD:** Configuración de Firma Digital para Veterinarios
- **Anexo AE:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo AF:** Procedimiento de Exportación de Historial Clínico
- **Anexo AG:** Procedimiento de Sincronización con UMA-15/17
- **Anexo AH:** Procedimiento de Notificación a SENASA
- **Anexo AI:** Procedimiento de Fallback y Reconciliación
- **Anexo AJ:** Procedimiento de Recuperación ante Fallos
- **Anexo AK:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación de la gestión versionada de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-10. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y Senior Developers.</i>
</div>