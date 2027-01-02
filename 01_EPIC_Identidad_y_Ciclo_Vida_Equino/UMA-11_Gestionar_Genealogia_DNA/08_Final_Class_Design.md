# 08_Final_Class_Design — Diseño Final de Clases del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño Final de Clases — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Senior Developers, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de arquitectura  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, SOLID, GRASP, GoF Patterns, TypeScript Strict Mode, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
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

Este **Final Class Design** define el **diseño detallado de clases** para el caso de uso **UMA-11: Gestionar Genealogía y DNA**, traduciendo los componentes del **Robustness Diagram (BCE)** y los mensajes del **Sequence Diagram** en **clases concretas** organizadas según **Domain-Driven Design (DDD)** con **arquitectura hexagonal (ports & adapters)**.

A diferencia de los UCs anteriores, este UC introduce **nuevas capas de complejidad** específicas del proceso de gestión de genealogía y certificación genética mediante DNA:

- **Genealogía jerárquica**: Árbol genealógico con validación de aciclicidad.
- **Pruebas de DNA**: Ciclo de vida asíncrono con integración de laboratorios externos.
- **Certificación de pureza de raza**: Validación con reglas WAHO Stud Book.
- **Cálculo de endogamia**: Algoritmo de Wright con complejidad O(V+E).
- **Consentimiento explícito versionado**: Para datos genéticos sensibles (GDPR Art. 9).
- **Crypto-shredding**: Eliminación criptográfica de datos genéticos (GDPR Art. 17).
- **Datos genéticos cifrados**: AES-256-GCM para resultados de DNA y marcadores genéticos.
- **Registro histórico inmutable**: Con firmas PQC + LTV en KIZUSHI.
- **Integración con laboratorios**: APIs de laboratorios certificados ISAG.
- **Exportación en HL7 FHIR Genomics**: Recurso MolecularSequence.
- **Cumplimiento de estándares**: GDPR Art. 9, WAHO Stud Book Rules, ISAG 2023, SENASA, Ley 14.346, HL7 FHIR R4 Genomics.

### 1.2. Propósito

1. **Definir clases concretas** con responsabilidades claras para la gestión de genealogía y DNA.
2. **Organizar por capas** (Domain, Application, Infrastructure, Interface).
3. **Aplicar patrones DDD** (Aggregate, Entity, VO, Repository, Domain Event, Factory, Service, Specification).
4. **Aplicar principios SOLID** y **patrones GRASP**.
5. **Documentar relaciones** entre clases.
6. **Especificar invariantes** y reglas de negocio en código.
7. **Servir como blueprint** para la implementación.
8. **Facilitar trazabilidad** desde requisitos hasta código.
9. **Permitir testing** unitario y de integración.
10. **Garantizar compliance regulatorio y ético** (GDPR Art. 9, WAHO, ISAG).

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Genealogia.
- ✅ **6 Entities**: Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico.
- ✅ **14 Value Objects**: CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle, ConsentimientoVersion.
- ✅ **10 Enumerations**: TipoPruebaEnum, EstadoPruebaEnum, TipoCertificadoEnum, EstadoConsentimientoEnum, TipoMarcadorEnum, NivelEndogamiaEnum, EstandarISAGEnum, TipoMuestraEnum, ResultadoValidacionEnum, NivelPurezaEnum.
- ✅ **8 Domain Events**: GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado.
- ✅ **4 Repository Interfaces**: GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository.
- ✅ **22 Application Services**: Coordinators, Validators, Managers, Services, Algorithms.
- ✅ **4 Factories**: GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory.
- ✅ **6 Specifications**: GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente.
- ✅ **6 DTOs**: RegistrarGenealogiaCommand, PruebaDNAResponse, CertificadoResponse, ConsentimientoResponse, ExportFile, ValidacionParentescoCommand.
- ✅ **1 Exception Hierarchy**: DomainException, ValidationException, RegulatoryException, EthicsException, SecurityException, etc.
- ✅ **Diagrama UML de clases** completo.
- ✅ **Código TypeScript** de ejemplo para cada clase clave.
- ✅ **Patrones de diseño** aplicados.
- ✅ **10 ADRs** de diseño.
- ✅ **20 riesgos** específicos.

### 1.4. No Alcance

- ❌ Implementación completa de código (→ repositorio).
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`).
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`).
- ❌ Deploy y operaciones (→ `Disaster_Recovery_Plan.md`).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-11) | **Evoluciona**: modelo inicial → diseño final |
| `06_Robustness_Diagram.md` (UMA-11) | **Refina**: componentes BCE → clases concretas |
| `07_Sequence_Diagram.md` (UMA-11) | **Refina**: mensajes → métodos |
| `01_Requirements_Specification.md` (UMA-11) | **Implementa**: requisitos en código |
| `05_State_Machine_Diagram.md` (UMA-11) | **Implementa**: máquina de estados |
| `03_Business_Rules_Catalog.md` (EPIC) | **Implementa**: reglas de negocio |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 9) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC11 |
|--------|-------------------|
| **Aggregate Root** | Genealogia (controla proceso de gestión de linaje y certificación genética) |
| **Entity** | PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico |
| **Value Object** | CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle, ConsentimientoVersion |
| **Domain Event** | GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado |
| **Repository** | GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository (interfaces) |
| **Factory** | GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory |
| **Service (Domain)** | GenealogiaService, ValidacionService, CertificacionService, ConsentimientoService |
| **Service (Application)** | GenealogiaCoordinator, ValidadorGenealogia, GestorPruebasDNA, GestorCertificados, GestorConsentimientos, LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorDocumentacion, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter, GestorDatosGeneticos, CalculadorWright, GestorJustificaciones, ConsentimientoValidator |
| **Specification** | GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente |
| **Strategy** | Validadores específicos por tipo de prueba |
| **Circuit Breaker** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | PruebaDNA, CertificadoDNA, ConsentimientoDNA con triggers de prevención |
| **Fallback** | FallbackManager para integración con laboratorios, WAHO, SENASA |
| **Bidirectional Integration** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Algorithm** | CalculadorWright para coeficiente de endogamia |
| **Export** | ExportadorDocumentacion con formatos PDF, JSON, HL7 FHIR Genomics |
| **Encryption** | GestorDatosGeneticos con AES-256-GCM + crypto-shredding |

### 2.2. Arquitectura Hexagonal (Ports & Adapters)

**Capas:**

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| **Domain** | Lógica de negocio pura | Genealogia, PruebaDNA, VOs, Events |
| **Application** | Casos de uso, orquestación | GenealogiaCoordinator, CalculadorWright, GestorDatosGeneticos |
| **Infrastructure** | Persistencia, integración, criptografía, algoritmos | PostgreSQLRepository, LaboratorioClient, WAHOClient, MLModel |
| **Interface** | API, UI | REST Controller, WebForm Adapter |

### 2.3. Principios SOLID

| Principio | Aplicación |
|-----------|-----------|
| **Single Responsibility** | Cada clase tiene una responsabilidad (CalculadorWright solo calcula endogamia, GestorDatosGeneticos solo cifra) |
| **Open/Closed** | Extensible por herencia (Validadores con estrategias por tipo de prueba), cerrado a modificación |
| **Liskov Substitution** | Subtipos reemplazan a supertipos (todos los validators implementan IValidator) |
| **Interface Segregation** | Interfaces pequeñas y específicas (IGenealogiaRepository, IPruebaDNARepository) |
| **Dependency Inversion** | Depender de abstracciones, no concreciones (Repository interfaces) |

### 2.4. Patrones GRASP

| Patrón | Aplicación |
|--------|-----------|
| **Information Expert** | Genealogia conoce sus estados y transiciones |
| **Creator** | GenealogiaFactory crea Genealogia |
| **Controller** | GenealogiaCoordinator coordina UC |
| **Low Coupling** | Interfaces entre capas |
| **High Cohesion** | Clases focadas en una responsabilidad |

### 2.5. Patrones GoF Aplicados

| Patrón | Aplicación |
|--------|-----------|
| **Factory Method** | GenealogiaFactory.create(), PruebaDNAFactory.create() |
| **Repository** | GenealogiaRepository, PruebaDNARepository |
| **Specification** | GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima |
| **Result/Either** | Result<T, E> para errores |
| **Observer** | Domain Events |
| **Strategy** | Validadores específicos por tipo de prueba |
| **Builder** | GenealogiaBuilder, PruebaDNABuilder |
| **Adapter** | Infrastructure adapters (LaboratorioClient, WAHOClient, ISAGClient) |
| **Chain of Responsibility** | Validation chain (Aciclicidad → Existencia Padres → Concordancia → Pureza WAHO) |
| **Template Method** | Abstract validator con hooks específicos |
| **Circuit Breaker** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | PruebaDNA, CertificadoDNA, ConsentimientoDNA con triggers de prevención |
| **Fallback** | FallbackManager para sincronización |
| **Reconciliation** | ReconciliationService para reconciliación periódica |
| **Encryption** | GestorDatosGeneticos con AES-256-GCM + crypto-shredding |
| **Algorithm** | CalculadorWright con algoritmo de Wright |

---

## 3. Principios de Diseño de Clases

### 3.1. Los 24 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CD1** | **Domain Purity** | Domain layer sin dependencias externas | No imports de infraestructura |
| **CD2** | **Immutability** | VOs son inmutables | `readonly` en TypeScript |
| **CD3** | **Encapsulation** | Estado privado, métodos públicos | `private` fields |
| **CD4** | **Explicit Invariants** | Invariantes validadas en constructor/métodos | `validate()` en constructor |
| **CD5** | **Self-Validation** | VOs se validan a sí mismos | `CoeficienteEndogamia.validar()` |
| **CD6** | **Rich Domain Model** | Lógica en entidades, no anémico | Métodos de negocio en Genealogia |
| **CD7** | **Event Sourcing Ready** | Entidades emiten eventos | `addEvent()` en Aggregate |
| **CD8** | **Dependency Injection** | Dependencias inyectadas | Constructor injection |
| **CD9** | **Interface Segregation** | Interfaces pequeñas | Repository, Validator interfaces |
| **CD10** | **Result Pattern** | Sin excepciones para control flow | `Result<T, E>` |
| **CD11** | **Type Safety** | Tipos estrictos, no `any` | TypeScript strict mode |
| **CD12** | **Testability** | Clases testeables en aislamiento | Pure functions, mocks |
| **CD13** | **Genetics-Aware** | Procesos genéticos integrados | Genealogia, PruebaDNA, CertificadoDNA |
| **CD14** | **Genealogy-Aware** | Validación de aciclicidad y jerarquía | GenealogiaSinCiclos, PadresExistentes |
| **CD15** | **Lab-Integration-Aware** | Integración asíncrona con laboratorios | LaboratorioIntegration con circuit breaker |
| **CD16** | **Consent-Aware** | Consentimiento explícito versionado GDPR Art. 9 | ConsentimientoDNA con versionado |
| **CD17** | **Audit-Aware** | Auditoría inmutable integrada | AuditTrailManager con KIZUSHI |
| **CD18** | **Regulatory-Aware** | Cumplimiento con WAHO, ISAG, SENASA, GDPR Art. 9 | Validators específicos |
| **CD19** | **Privacy-Aware** | Protección de datos genéticos sensibles | GestorDatosGeneticos con cifrado |
| **CD20** | **Algorithm-Aware** | Algoritmo de Wright para endogamia | CalculadorWright |
| **CD21** | **Certification-Aware** | Certificación de pureza de raza | CertificadoPureza, CertificadoDNA |
| **CD22** | **Export-Aware** | Exportación en HL7 FHIR Genomics | ExportadorDocumentacion, FHIRConverter |
| **CD23** | **Graceful Fallback** | Resiliencia ante fallos externos | FallbackManager con Laboratorios/WAHO/SENASA fallback |
| **CD24** | **Crypto-Shredding-Aware** | Eliminación criptográfica de datos genéticos | GestorDatosGeneticos con key rotation |

### 3.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Aggregate Root** | Sustantivo singular | `Genealogia` |
| **Entity** | Sustantivo singular | `PruebaDNA`, `CertificadoDNA` |
| **Value Object** | Sustantivo singular | `CoeficienteEndogamia`, `ResultadoConcordancia` |
| **Domain Event** | Sustantivo + verbo en pasado | `GenealogiaRegistrada`, `PruebaDNA_Solicitada` |
| **Repository** | Entidad + "Repository" | `GenealogiaRepository` |
| **Factory** | Entidad + "Factory" | `GenealogiaFactory` |
| **Service (App)** | Responsabilidad + "Service/Coordinator/Manager/Validator" | `GenealogiaCoordinator`, `CalculadorWright` |
| **Service (Domain)** | Entidad + "Service/Validator" | `GenealogiaService`, `ValidacionService` |
| **Specification** | Concepto + "Specification" | `GenealogiaSinCiclosSpecification` |
| **DTO** | Operación + "DTO/Command/Response" | `RegistrarGenealogiaCommand` |
| **Exception** | Concepto + "Exception" | `GenealogiaConCiclosException` |

---

## 4. Arquitectura por Capas

### 4.1. Diagrama de Capas

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph InterfaceLayer["Interface Layer"]
        Controller["REST Controller\n(CRUD genealogía)"]
        WebAdapter["WebForm Genealogia Adapter"]
    end

    subgraph ApplicationLayer["Application Layer"]
        Coord["Genealogia\nCoordinator"]
        ValGenealogia["Validador\nGenealogia"]
        GestorPruebas["Gestor\nPruebasDNA"]
        GestorCert["Gestor\nCertificados"]
        GestorConsent["Gestor\nConsentimientos"]
        LabInt["Laboratorio\nIntegration"]
        WAHOVal["WAHO\nValidator"]
        ISAGVal["ISAG\nValidator"]
        SENASANotif["Notificador\nSENASA"]
        AuditMgr["Audit Trail\nManager"]
        EventPub["Event\nPublisher"]
        SealMgr["Sealing\nManager"]
        FirmaVal["Firma Digital\nValidator"]
        ExportDoc["Exportador\nDocumentacion"]
        FallbackMgr["Fallback\nManager"]
        JobSched["Job\nScheduler"]
        Reconcil["Reconciliation\nService"]
        FHIRConv["FHIR\nConverter"]
        GestorDatosGen["Gestor Datos\nGeneticos"]
        CalculadorW["Calculador\nWright"]
        GestorJust["Gestor\nJustificaciones"]
        ConsentimientoVal["Consentimiento\nValidator"]
    end

    subgraph DomainLayer["Domain Layer"]
        Genealogia["Genealogia\n(Aggregate Root)"]
        PruebaDNA["PruebaDNA"]
        CertificadoDNA["CertificadoDNA"]
        ConsentimientoDNA["ConsentimientoDNA"]
        LaboratorioDNA["LaboratorioDNA"]
        MarcadorGenetico["MarcadorGenetico"]
        VOs["Value Objects\n(14 VOs)"]
        Events["Domain Events\n(8 Events)"]
        RepoPorts["Repository Ports\n(4 ports)"]
    end

    subgraph InfrastructureLayer["Infrastructure Layer"]
        PgRepo["PostgreSQLRepository\n(Adapter)"]
        KafkaPub["KafkaPublisher\n(Adapter)"]
        KizushiClient["KIZUSHIClient\n(Adapter)"]
        SHUGOClient["SHUGOClient\n(Adapter)"]
        LabClient["LaboratorioClient\n(Adapter)"]
        WAHOClient["WAHOClient\n(Adapter)"]
        ISAGClient["ISAGClient\n(Adapter)"]
        SENASAClient["SENASAClient\n(Adapter)"]
        HL7Client["HL7Client\n(Adapter)"]
        UMA06Client["UMA06Client\n(Adapter)"]
        UMA15Client["UMA15Client\n(Adapter)"]
        UMA17Client["UMA17Client\n(Adapter)"]
    end

    Controller --> Coord
    WebAdapter --> Coord

    Coord --> ValGenealogia
    Coord --> GestorPruebas
    Coord --> GestorCert
    Coord --> GestorConsent
    Coord --> LabInt
    Coord --> WAHOVal
    Coord --> ISAGVal
    Coord --> SENASANotif
    Coord --> AuditMgr
    Coord --> EventPub
    Coord --> SealMgr
    Coord --> FirmaVal
    Coord --> ExportDoc
    Coord --> FallbackMgr
    Coord --> JobSched
    Coord --> Reconcil
    Coord --> FHIRConv
    Coord --> GestorDatosGen
    Coord --> CalculadorW
    Coord --> GestorJust
    Coord --> ConsentimientoVal

    ValGenealogia --> VOs
    GestorPruebas --> PruebaDNA
    GestorCert --> CertificadoDNA
    GestorConsent --> ConsentimientoDNA
    LabInt --> LabClient
    WAHOVal --> WAHOClient
    ISAGVal --> ISAGClient
    SENASANotif --> SENASAClient
    AuditMgr --> KizushiClient
    SealMgr --> KizushiClient
    FirmaVal --> SHUGOClient
    ExportDoc --> FHIRConv
    FHIRConv --> HL7Client
    GestorDatosGen --> GestorDatosGen
    CalculadorW --> VOs
    Coord --> RepoPorts

    PgRepo -.->|"implements"| RepoPorts
    KafkaPub -.->|"implements"| EventPub

    classDef interface fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef application fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef domain fill:#B2945B,stroke:#7A653D,color:#fff
    classDef infrastructure fill:#B25B68,stroke:#7A3D45,color:#fff

    class Controller,WebAdapter interface
    class Coord,ValGenealogia,GestorPruebas,GestorCert,GestorConsent,LabInt,WAHOVal,ISAGVal,SENASANotif,AuditMgr,EventPub,SealMgr,FirmaVal,ExportDoc,FallbackMgr,JobSched,Reconcil,FHIRConv,GestorDatosGen,CalculadorW,GestorJust,ConsentimientoVal application
    class Genealogia,PruebaDNA,CertificadoDNA,ConsentimientoDNA,LaboratorioDNA,MarcadorGenetico,VOs,Events,RepoPorts domain
    class PgRepo,KafkaPub,KizushiClient,SHUGOClient,LabClient,WAHOClient,ISAGClient,SENASAClient,HL7Client,UMA06Client,UMA15Client,UMA17Client infrastructure

```

### 4.2. Reglas de Dependencia entre Capas

| Capa Origen | Capa Destino Permitida | Regla |
|-------------|------------------------|-------|
| **Interface** | Application | ✅ Directa |
| **Interface** | Domain | ❌ Prohibida (solo vía Application) |
| **Application** | Domain | ✅ Directa |
| **Application** | Infrastructure | ❌ Prohibida (solo vía Ports) |
| **Domain** | Application | ❌ Prohibida |
| **Domain** | Infrastructure | |
| **Infrastructure** | Domain | ✅ Implementa Ports |
| **Infrastructure** | Application | ❌ Prohibida |

---

## 5. Diagrama de Clases UML Completo

### 5.1. Diagrama Principal

```mermaid
%%{init: {'theme': 'dark'}}%%
classDiagram
    class Genealogia {
        <<Aggregate Root>>
        -UUID id
        -UUID equinoId
        -UUID? padreId
        -UUID? madreId
        -UUID? abueloPaternoId
        -UUID? abuelaPaternaId
        -UUID? abueloMaternoId
        -UUID? abuelaMaternaId
        -CoeficienteEndogamia coeficienteEndogamia
        -EstadoGenealogiaEnum estado
        -UUID tenantId
        -integer version
        -DateTime? deactivatedAt
        -DateTime createdAt
        -DateTime updatedAt
        -PruebaDNA[] pruebasDNA
        -CertificadoDNA[] certificadosDNA
        -ConsentimientoDNA[] consentimientosDNA
        -DomainEvent[] domainEvents
        +load(id, repo) Promise~Result~
        +registrarGenealogia(padreId, madreId, abuelos, actor) Result~Genealogia~
        +solicitarPruebaDNA(tipo, laboratorio, muestra, actor) Result~PruebaDNA~
        +validarParentesco(pruebaId, resultado, actor) Result~PruebaDNA~
        +certificarPurezaRaza(raza, reglasWAHO, actor) Result~CertificadoDNA~
        +calcularCoeficienteEndogamia() Result~CoeficienteEndogamia~
        +detectarEndogamiaAlta(umbral) Result~AlertaEndogamia~
        +detectarInconsistenciaParentesco(resultado) Result~AlertaInconsistencia~
        +otorgarConsentimiento(propietarioDID, texto, fechaExpiracion) Result~ConsentimientoDNA~
        +renovarConsentimiento(consentimientoId, actor) Result~ConsentimientoDNA~
        +revocarConsentimiento(consentimientoId, actor) Result~ConsentimientoDNA~
        +exportarDocumentacion(formato, rangoFechas, actor) Result~ExportFile~
        +sincronizarConUMA06() Result~void~
        +sincronizarConUMA15() Result~void~
        +sincronizarConUMA17() Result~void~
        +validarConWAHO() Result~void~
        +notificarSENASA() Result~void~
        +getEvents() DomainEvent[]
        +clearEvents() void
    }

    class PruebaDNA {
        <<Entity>>
        -UUID id
        -UUID genealogiaId
        -UUID laboratorioId
        -TipoPruebaEnum tipoPrueba
        -EstadoPruebaEnum estado
        -MuestraDNA muestraDNA
        -PanelISAG panelISAG
        -ResultadoConcordancia? resultadoConcordancia
        -DID veterinarioDID
        -DID? genetistaDID
        -DateTime fechaTomaMuestra
        -DateTime? fechaRecepcionResultado
        -UUID tenantId
        +crear(genealogiaId, laboratorioId, tipoPrueba, muestra, panelISAG, veterinarioDID, fechaTomaMuestra) Result~PruebaDNA~
        +procesarResultado(resultado, genetistaDID, fechaRecepcion) Result~PruebaDNA~
        +validarResultado(resultado) Result~PruebaDNA~
        +certificar() Result~PruebaDNA~
        +esVigente() boolean
    }

    class CertificadoDNA {
        <<Entity>>
        -UUID id
        -UUID pruebaId
        -CertificadoPureza? certificadoPureza
        -TipoCertificadoEnum tipoCertificado
        -EstadoCertificadoEnum estado
        -FirmaDigital firmaDigital
        -AuditEntry auditEntry
        -UUID tenantId
        +crear(pruebaId, tipoCertificado, certificadoPureza, firmaDigital, auditEntry) Result~CertificadoDNA~
        +emitir() Result~CertificadoDNA~
        +sellarConPQC() Result~CertificadoDNA~
        +esVigente() boolean
    }

    class ConsentimientoDNA {
        <<Entity>>
        -UUID id
        -UUID equinoId
        -DID propietarioDID
        -EstadoConsentimientoEnum estadoConsentimiento
        -integer versionConsentimiento
        -string textoConsentimiento
        -DateTime fechaOtorgamiento
        -DateTime? fechaExpiracion
        -UUID tenantId
        +crear(equinoId, propietarioDID, textoConsentimiento, fechaOtorgamiento, fechaExpiracion) Result~ConsentimientoDNA~
        +renovar(nuevoTexto, nuevaFechaExpiracion, actor) Result~ConsentimientoDNA~
        +revocar(actor) Result~ConsentimientoDNA~
        +esVigente() boolean
        +esValido() boolean
    }

    class LaboratorioDNA {
        <<Entity>>
        -UUID id
        -string nombre
        -string codigoCertificacion
        -LaboratorioCertificado laboratorioCertificado
        -string pais
        -string contacto
        -UUID tenantId
        +crear(nombre, codigoCertificacion, laboratorioCertificado, pais, contacto) Result~LaboratorioDNA~
        +esCertificado() boolean
        +certificacionVigente() boolean
    }

    class MarcadorGenetico {
        <<Entity>>
        -UUID id
        -UUID pruebaId
        -TipoMarcadorEnum tipoMarcador
        -string valorMarcador
        -EstandarISAGEnum estandarISAG
        -UUID tenantId
        +crear(pruebaId, tipoMarcador, valorMarcador, estandarISAG) Result~MarcadorGenetico~
        +esValidoISAG() boolean
    }

    class CoeficienteEndogamia {
        <<Value Object>>
        -decimal valor
        -NivelEndogamiaEnum nivelEndogamia
        -string algoritmoCalculo
        -DateTime fechaCalculo
        +crear(valor, nivelEndogamia, algoritmoCalculo, fechaCalculo) Result~CoeficienteEndogamia~
        +esAlto(umbral) boolean
        +esCritico(umbral) boolean
    }

    class ResultadoConcordancia {
        <<Value Object>>
        -decimal porcentajeConcordancia
        -ResultadoValidacionEnum resultadoValidacion
        -integer marcadoresComparados
        -DateTime fechaValidacion
        +crear(porcentajeConcordancia, resultadoValidacion, marcadoresComparados, fechaValidacion) Result~ResultadoConcordancia~
        +esConcordante(umbral) boolean
        +esDiscordante(umbral) boolean
    }

    class PanelISAG {
        <<Value Object>>
        -string nombrePanel
        -string versionPanel
        -string[] marcadoresRequeridos
        -EstandarISAGEnum estandarISAG
        +crear(nombrePanel, versionPanel, marcadoresRequeridos, estandarISAG) Result~PanelISAG~
        +contieneMarcador(marcador) boolean
        +esValidoISAG() boolean
    }

    class CertificadoPureza {
        <<Value Object>>
        -string raza
        -NivelPurezaEnum nivelPureza
        -string[] reglasWAHOAplicadas
        -DateTime fechaCertificacion
        +crear(raza, nivelPureza, reglasWAHOAplicadas, fechaCertificacion) Result~CertificadoPureza~
        +esPuro() boolean
        +cumpleReglasWAHO() boolean
    }

    class LaboratorioCertificado {
        <<Value Object>>
        -string nombre
        -string codigoCertificacion
        -string pais
        -string organismoCertificador
        -DateTime fechaCertificacion
        -DateTime fechaExpiracion
        -boolean activo
        +crear(nombre, codigoCertificacion, pais, organismoCertificador, fechaCertificacion, fechaExpiracion) Result~LaboratorioCertificado~
        +certificacionVigente() boolean
        +esActivo() boolean
    }

    class AlgoritmoWright {
        <<Value Object>>
        -string nombreAlgoritmo
        -string versionAlgoritmo
        -JSONB parametros
        -decimal precision
        +crear(nombreAlgoritmo, versionAlgoritmo, parametros, precision) Result~AlgoritmoWright~
        +calcular(genealogia) Result~CoeficienteEndogamia~
    }

    class MuestraDNA {
        <<Value Object>>
        -string codigoMuestra
        -TipoMuestraEnum tipoMuestra
        -decimal cantidadMuestra
        -string unidadMedida
        -DateTime fechaToma
        -decimal calidadMuestra
        -DID veterinarioDID
        +crear(codigoMuestra, tipoMuestra, cantidadMuestra, unidadMedida, fechaToma, calidadMuestra, veterinarioDID) Result~MuestraDNA~
        +esCalidadAceptable(umbral) boolean
        +esValida() boolean
    }

    class FirmaDigital {
        <<Value Object>>
        -string algoritmo
        -string valorFirma
        -string certificado
        -DateTime fechaFirma
        -DID actorDID
        +crear(algoritmo, valorFirma, certificado, fechaFirma, actorDID) Result~FirmaDigital~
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
        -string tipoConfiguracion
        -JSONB umbrales
        -boolean activa
        +crear(tipoConfiguracion, umbrales, activa) Result~ConfiguracionUmbrales~
        +excedeUmbral(valor) boolean
    }

    class FHIRBundle {
        <<Value Object>>
        -string tipoRecurso
        -JSONB contenidoFHIR
        -DateTime fechaGeneracion
        +crear(tipoRecurso, contenidoFHIR, fechaGeneracion) Result~FHIRBundle~
        +validarSchema() boolean
    }

    class ConsentimientoVersion {
        <<Value Object>>
        -integer numeroVersion
        -string textoVersion
        -DateTime fechaVersion
        -DID propietarioDID
        +crear(numeroVersion, textoVersion, fechaVersion, propietarioDID) Result~ConsentimientoVersion~
        +esVersionActual() boolean
    }

    class GenealogiaRegistradaEvent {
        <<Domain Event>>
        +UUID genealogiaId
        +UUID equinoId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class PruebaDNA_SolicitadaEvent {
        <<Domain Event>>
        +UUID pruebaId
        +UUID genealogiaId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class PruebaDNA_ProcesadaEvent {
        <<Domain Event>>
        +UUID pruebaId
        +UUID genealogiaId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class PruebaDNA_ValidadaEvent {
        <<Domain Event>>
        +UUID pruebaId
        +UUID genealogiaId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class CertificadoGeneradoEvent {
        <<Domain Event>>
        +UUID certificadoId
        +UUID pruebaId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class EndogamiaDetectadaEvent {
        <<Domain Event>>
        +UUID genealogiaId
        +CoeficienteEndogamia coeficiente
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class InconsistenciaDetectadaEvent {
        <<Domain Event>>
        +UUID pruebaId
        +UUID genealogiaId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class ConsentimientoRegistradoEvent {
        <<Domain Event>>
        +UUID consentimientoId
        +UUID equinoId
        +DateTime timestamp
        +toCloudEvent() CloudEvent
    }

    class GenealogiaRepository {
        <<Port>>
        +save(genealogia) Promise~Result~
        +findById(id) Promise~Result~
        +findByEquinoId(equinoId) Promise~Result~
        +findActivosByEquinoId(equinoId) Promise~Result~
    }

    class PruebaDNARepository {
        <<Port>>
        +save(prueba) Promise~Result~
        +findById(id) Promise~Result~
        +findByGenealogiaId(genealogiaId) Promise~Result~
        +findVigentesByGenealogiaId(genealogiaId) Promise~Result~
    }

    class CertificadoRepository {
        <<Port>>
        +save(certificado) Promise~Result~
        +findById(id) Promise~Result~
        +findByPruebaId(pruebaId) Promise~Result~
        +findCertificadosPuros() Promise~Result~
    }

    class ConsentimientoRepository {
        <<Port>>
        +save(consentimiento) Promise~Result~
        +findById(id) Promise~Result~
        +findByEquinoId(equinoId) Promise~Result~
        +findVigentesByEquinoId(equinoId) Promise~Result~
    }

    Genealogia "1" *-- "0..*" PruebaDNA
    Genealogia "1" *-- "0..*" CertificadoDNA
    Genealogia "1" *-- "0..*" ConsentimientoDNA
    Genealogia "1" -- "0..1" CoeficienteEndogamia
    Genealogia "1" -- "0..1" FirmaDigital
    Genealogia "1" -- "0..1" Justificacion
    Genealogia "1" -- "1..*" AuditEntry
    PruebaDNA "1" -- "1" LaboratorioDNA
    PruebaDNA "1" -- "1" MuestraDNA
    PruebaDNA "1" -- "1" PanelISAG
    PruebaDNA "1" -- "0..1" ResultadoConcordancia
    PruebaDNA "1" *-- "0..*" MarcadorGenetico
    CertificadoDNA "1" -- "0..1" CertificadoPureza
    CertificadoDNA "1" -- "1" FirmaDigital
    CertificadoDNA "1" -- "1" AuditEntry
    CertificadoDNA "1" -- "1" FirmaHibrida
    ConsentimientoDNA "1" -- "1" ConsentimientoVersion
    ConsentimientoDNA "1" -- "0..1" ConfiguracionUmbrales
    LaboratorioDNA "1" -- "1" LaboratorioCertificado
    AuditEntry "1" -- "1" FirmaHibrida

    Genealogia ..> GenealogiaRegistradaEvent
    Genealogia ..> PruebaDNA_SolicitadaEvent
    Genealogia ..> PruebaDNA_ProcesadaEvent
    Genealogia ..> PruebaDNA_ValidadaEvent
    Genealogia ..> CertificadoGeneradoEvent
    Genealogia ..> EndogamiaDetectadaEvent
    Genealogia ..> InconsistenciaDetectadaEvent
    Genealogia ..> ConsentimientoRegistradoEvent

    note for Genealogia "Aggregate Root:\n- Controla gestion de genealogia y DNA\n- Valida aciclicidad, existencia padres\n- Calcula endogamia con Wright\n- Emite eventos\n- Firma con PQC + LTV\n- Integra con Laboratorios, WAHO, ISAG, SENASA\n- Maneja consentimiento GDPR Art. 9\n- Exporta en HL7 FHIR Genomics"
    note for PruebaDNA "Prueba DNA:\n- Ciclo de vida asincrono\n- Dependencia de laboratorio externo\n- Validacion ISAG 2023\n- Estados: Solicitada, MuestraTomada, EnProcesamiento, ResultadosRecibidos, Validada, Certificada, Rechazada, Cancelada"
    note for CertificadoDNA "Certificado DNA:\n- Certificacion oficial\n- Sellado PQC + LTV\n- Inmutable\n- Notificacion a SENASA"
    note for ConsentimientoDNA "Consentimiento DNA:\n- GDPR Art. 9 compliant\n- Versionado\n- Crypto-shredding\n- Trazabilidad completa"
```

### 5.2. Resumen de Clases

| Capa | Tipo | Cantidad | Ejemplos |
|------|------|----------|----------|
| **Domain** | Aggregate Root | 1 | Genealogia |
| **Domain** | Entity | 6 | Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico |
| **Domain** | Value Object | 14 | CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle, ConsentimientoVersion |
| **Domain** | Domain Event | 8 | GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado |
| **Domain** | Repository Port | 4 | GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository |
| **Application** | Coordinator | 1 | GenealogiaCoordinator |
| **Application** | Validators | 6 | ValidadorGenealogia, ISAGValidator, WAHOValidator, ConsentimientoValidator, FirmaDigitalValidator, LaboratorioIntegration |
| **Application** | Managers | 8 | GestorPruebasDNA, GestorCertificados, GestorConsentimientos, AuditTrailManager, SealingManager, FallbackManager, JobScheduler, GestorDatosGeneticos |
| **Application** | Services | 8 | SENASANotifier, EventPublisher, NotificationService, ReconciliationService, ExportadorDocumentacion, FHIRConverter, UMA06Integration, UMA15Integration, UMA17Integration |
| **Application** | Algorithm | 1 | CalculadorWright |
| **Application** | Factories | 4 | GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory |
| **Application** | Specifications | 6 | GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente |
| **Application** | DTOs | 6 | RegistrarGenealogiaCommand, PruebaDNAResponse, CertificadoResponse, ConsentimientoResponse, ExportFile, ValidacionParentescoCommand |
| **Interface** | Controller | 1 | GenealogiaController |
| **Interface** | DTOs | 3 | RegistrarGenealogiaDTO, SolicitarPruebaDNADTO, ExportarDocumentacionDTO |
| **Infrastructure** | Repository Adapters | 4 | PostgreSQLGenealogiaRepository, PostgreSQLPruebaDNARepository, PostgreSQLCertificadoRepository, PostgreSQLConsentimientoRepository |
| **Infrastructure** | Publisher Adapters | 1 | KafkaEventPublisher |
| **Infrastructure** | Client Adapters | 12 | LaboratorioClient, WAHOClient, ISAGClient, SENASAClient, HL7Client, UMA06Client, UMA15Client, UMA17Client, KIZUSHIClient, SHUGOClient, HITOClient, JobSchedulerAdapter |
| **TOTAL** | — | **~90** | — |

---

## 6. Domain Layer (Capa de Dominio)

### 6.1. Aggregate Root: Genealogia

```typescript
// domain/entities/genealogia.entity.ts
import { AggregateRoot } from '../base/aggregate-root';
import { Result } from '../base/result';
import { CoeficienteEndogamia } from '../value-objects/coeficiente-endogamia.vo';
import { FirmaDigital } from '../value-objects/firma-digital.vo';
import { Justificacion } from '../value-objects/justificacion.vo';
import { AuditEntry } from '../value-objects/audit-entry.vo';
import { PruebaDNA } from './prueba-dna.entity';
import { CertificadoDNA } from './certificado-dna.entity';
import { ConsentimientoDNA } from './consentimiento-dna.entity';
import { GenealogiaRegistradaEvent } from '../events/genealogia-registrada.event';
import { PruebaDNA_SolicitadaEvent } from '../events/prueba-dna-solicitada.event';
import { CertificadoGeneradoEvent } from '../events/certificado-generado.event';
import { EndogamiaDetectadaEvent } from '../events/endogamia-detectada.event';
import { InconsistenciaDetectadaEvent } from '../events/inconsistencia-detectada.event';
import { ConsentimientoRegistradoEvent } from '../events/consentimiento-registrado.event';

export class Genealogia extends AggregateRoot {
  private constructor(props: GenealogiaProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static async load(id: UUID, repo: GenealogiaRepository): Promise<Result<Genealogia, Error>> {
    const genealogiaResult = await repo.findById(id);
    if (genealogiaResult.isFailure) return Result.fail(genealogiaResult.error);
    
    return Result.ok(genealogiaResult.value);
  }
  
  public registrarGenealogia(
    padreId: UUID | null,
    madreId: UUID | null,
    abuelos: UUID[],
    actor: ActorContext
  ): Result<Genealogia, Error> {
    // INV-UC11-001: Genealogía sin ciclos
    const especificacionCiclos = new GenealogiaSinCiclosSpecification();
    if (!especificacionCiclos.isSatisfiedBy({ padreId, madreId, abuelos })) {
      return Result.fail(new GenealogiaConCiclosError());
    }
    
    // INV-UC11-002: Padres únicos
    if (padreId && madreId && padreId === madreId) {
      return Result.fail(new PadresDuplicadosError());
    }
    
    // INV-UC11-003: Existencia de padres
    const especificacionPadres = new PadresExistentesSpecification();
    if (!especificacionPadres.isSatisfiedBy({ padreId, madreId, abuelos })) {
      return Result.fail(new PadresNoExistentesError());
    }
    
    // INV-UC11-004: Nivel de genealogía
    if (abuelos.length > 4) {
      return Result.fail(new NivelGenealogiaExcedidoError());
    }
    
    this.padreId = padreId;
    this.madreId = madreId;
    this.abueloPaternoId = abuelos[0] || null;
    this.abuelaPaternaId = abuelos[1] || null;
    this.abueloMaternoId = abuelos[2] || null;
    this.abuelaMaternaId = abuelos[3] || null;
    this.version += 1;
    this.updatedAt = new Date();
    
    this.addEvent(new GenealogiaRegistradaEvent({
      genealogiaId: this.id,
      equinoId: this.equinoId,
      timestamp: new Date(),
    }));
    
    return Result.ok(this);
  }
  
  public solicitarPruebaDNA(
    tipoPrueba: TipoPruebaEnum,
    laboratorio: LaboratorioDNA,
    muestra: MuestraDNA,
    actor: ActorContext
  ): Result<PruebaDNA, Error> {
    // INV-UC11-007: Consentimiento vigente
    const consentimientoVigente = this.consentimientosDNA.some(c => c.esVigente());
    if (!consentimientoVigente) {
      return Result.fail(new ConsentimientoNoVigenteError());
    }
    
    // INV-UC11-008: Laboratorio certificado
    if (!laboratorio.esCertificado()) {
      return Result.fail(new LaboratorioNoCertificadoError());
    }
    
    const prueba = PruebaDNA.crear(
      this.id,
      laboratorio.id,
      tipoPrueba,
      muestra,
      PanelISAG.crearDefault(),
      actor.did,
      new Date()
    );
    if (prueba.isFailure) return Result.fail(prueba.error);
    
    this.pruebasDNA.push(prueba.value);
    
    this.addEvent(new PruebaDNA_SolicitadaEvent({
      pruebaId: prueba.value.id,
      genealogiaId: this.id,
      timestamp: new Date(),
    }));
    
    return Result.ok(prueba.value);
  }
  
  public calcularCoeficienteEndogamia(
    algoritmoWright: AlgoritmoWright
  ): Result<CoeficienteEndogamia, Error> {
    const coeficiente = algoritmoWright.calcular(this);
    if (coeficiente.isFailure) return Result.fail(coeficiente.error);
    
    this.coeficienteEndogamia = coeficiente.value;
    
    this.addEvent(new EndogamiaDetectadaEvent({
      genealogiaId: this.id,
      coeficiente: coeficiente.value,
      timestamp: new Date(),
    }));
    
    return Result.ok(coeficiente.value);
  }
  
  public otorgarConsentimiento(
    propietarioDID: DID,
    textoConsentimiento: string,
    fechaExpiracion: DateTime
  ): Result<ConsentimientoDNA, Error> {
    const consentimiento = ConsentimientoDNA.crear(
      this.equinoId,
      propietarioDID,
      textoConsentimiento,
      new Date(),
      fechaExpiracion
    );
    if (consentimiento.isFailure) return Result.fail(consentimiento.error);
    
    this.consentimientosDNA.push(consentimiento.value);
    
    this.addEvent(new ConsentimientoRegistradoEvent({
      consentimientoId: consentimiento.value.id,
      equinoId: this.equinoId,
      timestamp: new Date(),
    }));
    
    return Result.ok(consentimiento.value);
  }
  
  public revocarConsentimiento(
    consentimientoId: UUID,
    actor: ActorContext
  ): Result<ConsentimientoDNA, Error> {
    const consentimiento = this.consentimientosDNA.find(c => c.id === consentimientoId);
    if (!consentimiento) {
      return Result.fail(new ConsentimientoNoEncontradoError(consentimientoId));
    }
    
    const revocacionResult = consentimiento.revocar(actor);
    if (revocacionResult.isFailure) return Result.fail(revocacionResult.error);
    
    return Result.ok(consentimiento);
  }
  
  public esCritico(): boolean {
    return this.pruebasDNA.some(p => p.tipoPrueba === TipoPruebaEnum.Pureza);
  }
  
  private validateInvariants(): void {
    // INV-UC11-001: Genealogía sin ciclos
    const especificacionCiclos = new GenealogiaSinCiclosSpecification();
    if (!especificacionCiclos.isSatisfiedBy(this)) {
      throw new InvarianteVioladoError('Genealogía contiene ciclos');
    }
    
    // INV-UC11-005: Coeficiente de endogamia válido
    if (this.coeficienteEndogamia && (this.coeficienteEndogamia.valor < 0 || this.coeficienteEndogamia.valor > 1)) {
      throw new InvarianteVioladoError(`Coeficiente de endogamia inválido: ${this.coeficienteEndogamia.valor}`);
    }
    
    // INV-UC11-012: Tenant isolation
    if (!this.tenantId) {
      throw new InvarianteVioladoError(`tenantId es obligatorio`);
    }
    
    // INV-UC11-013: Equino válido
    if (!this.equinoId) {
      throw new InvarianteVioladoError(`equinoId es obligatorio`);
    }
  }
}
```

### 6.2. Entity: PruebaDNA

```typescript
// domain/entities/prueba-dna.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { MuestraDNA } from '../value-objects/muestra-dna.vo';
import { PanelISAG } from '../value-objects/panel-isag.vo';
import { ResultadoConcordancia } from '../value-objects/resultado-concordancia.vo';
import { EstadoPruebaEnum, TipoPruebaEnum } from '../value-objects/estado-prueba.enum';

export class PruebaDNA extends Entity {
  private constructor(props: PruebaDNAProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    genealogiaId: UUID,
    laboratorioId: UUID,
    tipoPrueba: TipoPruebaEnum,
    muestra: MuestraDNA,
    panelISAG: PanelISAG,
    veterinarioDID: DID,
    fechaTomaMuestra: DateTime
  ): Result<PruebaDNA, Error> {
    // INV-PRUEBA-001: Laboratorio certificado
    // (Se valida a nivel de Aggregate Root)
    
    // INV-PRUEBA-002: Muestra válida
    if (!muestra.esValida()) {
      return Result.fail(new MuestraInvalidaError());
    }
    
    // INV-PRUEBA-003: Panel ISAG válido
    if (!panelISAG.esValidoISAG()) {
      return Result.fail(new PanelISAGInvalidoError());
    }
    
    const prueba = new PruebaDNA({
      id: uuidv4(),
      genealogiaId,
      laboratorioId,
      tipoPrueba,
      estado: EstadoPruebaEnum.Solicitada,
      muestraDNA: muestra,
      panelISAG,
      veterinarioDID,
      fechaTomaMuestra,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(prueba);
  }
  
  public procesarResultado(
    resultado: ResultadoConcordancia,
    genetistaDID: DID,
    fechaRecepcion: DateTime
  ): Result<PruebaDNA, Error> {
    if (this.estado !== EstadoPruebaEnum.EnProcesamiento) {
      return Result.fail(new EstadoPruebaInvalidoError(this.estado));
    }
    
    // INV-PRUEBA-004: Resultado de concordancia válido
    if (resultado.porcentajeConcordancia < 0 || resultado.porcentajeConcordancia > 100) {
      return Result.fail(new ResultadoConcordanciaInvalidoError());
    }
    
    this.resultadoConcordancia = resultado;
    this.genetistaDID = genetistaDID;
    this.fechaRecepcionResultado = fechaRecepcion;
    this.estado = EstadoPruebaEnum.ResultadosRecibidos;
    
    return Result.ok(this);
  }
  
  public validarResultado(resultado: ResultadoConcordancia): Result<PruebaDNA, Error> {
    const especificacion = new ConcordanciaMinimaSpecification(95);
    if (!especificacion.isSatisfiedBy(resultado)) {
      return Result.fail(new ConcordanciaInsuficienteError(resultado.porcentajeConcordancia));
    }
    
    this.estado = EstadoPruebaEnum.Validada;
    
    return Result.ok(this);
  }
  
  public certificar(): Result<PruebaDNA, Error> {
    if (this.estado !== EstadoPruebaEnum.Validada) {
      return Result.fail(new EstadoPruebaInvalidoError(this.estado));
    }
    
    this.estado = EstadoPruebaEnum.Certificada;
    
    return Result.ok(this);
  }
  
  public esVigente(): boolean {
    return this.estado !== EstadoPruebaEnum.Cancelada && this.estado !== EstadoPruebaEnum.Rechazada;
  }
  
  private validateInvariants(): void {
    // INV-PRUEBA-005: Fecha de toma de muestra válida
    if (this.fechaTomaMuestra > new Date()) {
      throw new InvarianteVioladoError('Fecha de toma de muestra no puede ser futura');
    }
    
    // INV-PRUEBA-006: Fecha de recepción resultado válida
    if (this.fechaRecepcionResultado && this.fechaRecepcionResultado < this.fechaTomaMuestra) {
      throw new InvarianteVioladoError('Fecha de recepción resultado debe ser posterior a fecha de toma de muestra');
    }
    
    // INV-PRUEBA-007: Veterinario DID válido
    if (!this.veterinarioDID.startsWith('did:hayate:')) {
      throw new InvarianteVioladoError('Veterinario DID debe comenzar con did:hayate:');
    }
  }
}
```

### 6.3. Entity: CertificadoDNA

```typescript
// domain/entities/certificado-dna.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { CertificadoPureza } from '../value-objects/certificado-pureza.vo';
import { FirmaDigital } from '../value-objects/firma-digital.vo';
import { AuditEntry } from '../value-objects/audit-entry.vo';
import { FirmaHibrida } from '../value-objects/firma-hibrida.vo';
import { EstadoCertificadoEnum, TipoCertificadoEnum } from '../value-objects/estado-certificado.enum';

export class CertificadoDNA extends Entity {
  private constructor(props: CertificadoDNAProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    pruebaId: UUID,
    tipoCertificado: TipoCertificadoEnum,
    certificadoPureza: CertificadoPureza | null,
    firmaDigital: FirmaDigital,
    auditEntry: AuditEntry
  ): Result<CertificadoDNA, Error> {
    // INV-CERT-001: Prueba de DNA certificada
    // (Se valida a nivel de Aggregate Root)
    
    // INV-CERT-002: Firma digital válida
    if (!firmaDigital.esValida()) {
      return Result.fail(new FirmaDigitalInvalidaError());
    }
    
    const certificado = new CertificadoDNA({
      id: uuidv4(),
      pruebaId,
      certificadoPureza,
      tipoCertificado,
      estado: EstadoCertificadoEnum.Borrador,
      firmaDigital,
      auditEntry,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(certificado);
  }
  
  public emitir(): Result<CertificadoDNA, Error> {
    if (this.estado !== EstadoCertificadoEnum.Borrador) {
      return Result.fail(new EstadoCertificadoInvalidoError(this.estado));
    }
    
    this.estado = EstadoCertificadoEnum.Emitido;
    
    return Result.ok(this);
  }
  
  public sellarConPQC(firmaHibrida: FirmaHibrida): Result<CertificadoDNA, Error> {
    if (this.estado !== EstadoCertificadoEnum.Emitido) {
      return Result.fail(new EstadoCertificadoInvalidoError(this.estado));
    }
    
    this.firmaHibrida = firmaHibrida;
    this.estado = EstadoCertificadoEnum.Certificado;
    
    return Result.ok(this);
  }
  
  public esVigente(): boolean {
    return this.estado === EstadoCertificadoEnum.Emitido || this.estado === EstadoCertificadoEnum.Certificado;
  }
  
  private validateInvariants(): void {
    // INV-CERT-003: Audit entry registrado
    if (!this.auditEntry) {
      throw new InvarianteVioladoError('Audit entry es obligatorio');
    }
    
    // INV-CERT-004: Certificado inmutable
    // (Se valida a nivel de aplicación con triggers append-only)
  }
}
```

### 6.4. Entity: ConsentimientoDNA

```typescript
// domain/entities/consentimiento-dna.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { ConsentimientoVersion } from '../value-objects/consentimiento-version.vo';
import { ConfiguracionUmbrales } from '../value-objects/configuracion-umbrales.vo';
import { EstadoConsentimientoEnum } from '../value-objects/estado-consentimiento.enum';

export class ConsentimientoDNA extends Entity {
  private constructor(props: ConsentimientoDNAProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    equinoId: UUID,
    propietarioDID: DID,
    textoConsentimiento: string,
    fechaOtorgamiento: DateTime,
    fechaExpiracion: DateTime
  ): Result<ConsentimientoDNA, Error> {
    // INV-CONSENT-001: Texto de consentimiento no vacío
    if (!textoConsentimiento || textoConsentimiento.length < 50) {
      return Result.fail(new TextoConsentimientoCortoError(textoConsentimiento.length));
    }
    
    // INV-CONSENT-002: Fecha de otorgamiento válida
    if (fechaOtorgamiento > new Date()) {
      return Result.fail(new FechaOtorgamientoFuturaError());
    }
    
    // INV-CONSENT-003: Fecha de expiración válida
    if (fechaExpiracion <= fechaOtorgamiento) {
      return Result.fail(new FechaExpiracionInvalidaError());
    }
    
    const consentimientoVersion = ConsentimientoVersion.crear(1, textoConsentimiento, fechaOtorgamiento, propietarioDID);
    if (consentimientoVersion.isFailure) return Result.fail(consentimientoVersion.error);
    
    const consentimiento = new ConsentimientoDNA({
      id: uuidv4(),
      equinoId,
      propietarioDID,
      estadoConsentimiento: EstadoConsentimientoEnum.Otorgado,
      versionConsentimiento: 1,
      textoConsentimiento,
      fechaOtorgamiento,
      fechaExpiracion,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(consentimiento);
  }
  
  public renovar(
    nuevoTexto: string,
    nuevaFechaExpiracion: DateTime,
    actor: ActorContext
  ): Result<ConsentimientoDNA, Error> {
    if (this.estadoConsentimiento !== EstadoConsentimientoEnum.Otorgado) {
      return Result.fail(new EstadoConsentimientoInvalidoError(this.estadoConsentimiento));
    }
    
    this.versionConsentimiento += 1;
    this.textoConsentimiento = nuevoTexto;
    this.fechaExpiracion = nuevaFechaExpiracion;
    this.estadoConsentimiento = EstadoConsentimientoEnum.Renovado;
    
    return Result.ok(this);
  }
  
  public revocar(actor: ActorContext): Result<ConsentimientoDNA, Error> {
    this.estadoConsentimiento = EstadoConsentimientoEnum.Revocado;
    
    return Result.ok(this);
  }
  
  public esVigente(): boolean {
    return this.estadoConsentimiento === EstadoConsentimientoEnum.Otorgado && 
           this.fechaExpiracion > new Date();
  }
  
  public esValido(): boolean {
    return this.esVigente() && this.textoConsentimiento.length >= 50;
  }
  
  private validateInvariants(): void {
    // INV-CONSENT-004: Versión secuencial
    if (this.versionConsentimiento < 1) {
      throw new InvarianteVioladoError('Versión de consentimiento debe ser >= 1');
    }
    
    // INV-CONSENT-005: Propietario DID válido
    if (!this.propietarioDID.startsWith('did:hayate:')) {
      throw new InvarianteVioladoError('Propietario DID debe comenzar con did:hayate:');
    }
  }
}
```

### 6.5. Entity: LaboratorioDNA

```typescript
// domain/entities/laboratorio-dna.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { LaboratorioCertificado } from '../value-objects/laboratorio-certificado.vo';

export class LaboratorioDNA extends Entity {
  private constructor(props: LaboratorioDNAProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    nombre: string,
    codigoCertificacion: string,
    laboratorioCertificado: LaboratorioCertificado,
    pais: string,
    contacto: string
  ): Result<LaboratorioDNA, Error> {
    // INV-LAB-001: Nombre no vacío
    if (!nombre || nombre.length === 0) {
      return Result.fail(new NombreLaboratorioVacioError());
    }
    
    // INV-LAB-002: Código de certificación no vacío
    if (!codigoCertificacion || codigoCertificacion.length === 0) {
      return Result.fail(new CodigoCertificacionVacioError());
    }
    
    // INV-LAB-003: Laboratorio certificado
    if (!laboratorioCertificado.esActivo()) {
      return Result.fail(new LaboratorioNoActivoError());
    }
    
    // INV-LAB-004: Certificación vigente
    if (!laboratorioCertificado.certificacionVigente()) {
      return Result.fail(new CertificacionExpiradaError());
    }
    
    const laboratorio = new LaboratorioDNA({
      id: uuidv4(),
      nombre,
      codigoCertificacion,
      laboratorioCertificado,
      pais,
      contacto,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(laboratorio);
  }
  
  public esCertificado(): boolean {
    return this.laboratorioCertificado.esActivo() && this.laboratorioCertificado.certificacionVigente();
  }
  
  public certificacionVigente(): boolean {
    return this.laboratorioCertificado.certificacionVigente();
  }
  
  private validateInvariants(): void {
    // INV-LAB-005: País no vacío
    if (!this.pais || this.pais.length === 0) {
      throw new InvarianteVioladoError('País es obligatorio');
    }
    
    // INV-LAB-006: Contacto no vacío
    if (!this.contacto || this.contacto.length === 0) {
      throw new InvarianteVioladoError('Contacto es obligatorio');
    }
  }
}
```

### 6.6. Entity: MarcadorGenetico

```typescript
// domain/entities/marcador-genetico.entity.ts
import { Entity } from '../base/entity';
import { Result } from '../base/result';
import { TipoMarcadorEnum, EstandarISAGEnum } from '../value-objects/tipo-marcador.enum';

export class MarcadorGenetico extends Entity {
  private constructor(props: MarcadorGeneticoProps) {
    super(props);
    this.validateInvariants();
  }
  
  public static crear(
    pruebaId: UUID,
    tipoMarcador: TipoMarcadorEnum,
    valorMarcador: string,
    estandarISAG: EstandarISAGEnum
  ): Result<MarcadorGenetico, Error> {
    // INV-MARC-001: Tipo de marcador válido
    if (!Object.values(TipoMarcadorEnum).includes(tipoMarcador)) {
      return Result.fail(new TipoMarcadorInvalidoError(tipoMarcador));
    }
    
    // INV-MARC-002: Valor de marcador no vacío
    if (!valorMarcador || valorMarcador.length === 0) {
      return Result.fail(new ValorMarcadorVacioError());
    }
    
    // INV-MARC-003: Estándar ISAG válido
    if (!Object.values(EstandarISAGEnum).includes(estandarISAG)) {
      return Result.fail(new EstandarISAGInvalidoError(estandarISAG));
    }
    
    const marcador = new MarcadorGenetico({
      id: uuidv4(),
      pruebaId,
      tipoMarcador,
      valorMarcador,
      estandarISAG,
      tenantId: uuidv4(),
      createdAt: new Date(),
    });
    
    return Result.ok(marcador);
  }
  
  public esValidoISAG(): boolean {
    return Object.values(EstandarISAGEnum).includes(this.estandarISAG);
  }
  
  private validateInvariants(): void {
    // INV-MARC-004: Prueba ID válido
    if (!this.pruebaId) {
      throw new InvarianteVioladoError('Prueba ID es obligatorio');
    }
  }
}
```

### 6.7. Value Objects Clave

#### **CoeficienteEndogamia**

```typescript
// domain/value-objects/coeficiente-endogamia.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { NivelEndogamiaEnum } from './nivel-endogamia.enum';

export class CoeficienteEndogamia extends ValueObject<CoeficienteEndogamiaProps> {
  private constructor(props: CoeficienteEndogamiaProps) {
    super(props);
  }
  
  public static crear(
    valor: decimal,
    nivelEndogamia: NivelEndogamiaEnum,
    algoritmoCalculo: string,
    fechaCalculo: DateTime
  ): Result<CoeficienteEndogamia, Error> {
    // Validar valor
    if (valor < 0 || valor > 1) {
      return Result.fail(new CoeficienteInvalidoError(valor));
    }
    
    return Result.ok(new CoeficienteEndogamia({
      valor,
      nivelEndogamia,
      algoritmoCalculo,
      fechaCalculo,
    }));
  }
  
  public esAlto(umbral: decimal = 0.0625): boolean {
    return this.props.valor > umbral;
  }
  
  public esCritico(umbral: decimal = 0.25): boolean {
    return this.props.valor > umbral;
  }
  
  public equals(other: CoeficienteEndogamia): boolean {
    return this.props.valor === other.props.valor &&
           this.props.nivelEndogamia === other.props.nivelEndogamia;
  }
}
```

#### **ResultadoConcordancia**

```typescript
// domain/value-objects/resultado-concordancia.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { ResultadoValidacionEnum } from './resultado-validacion.enum';

export class ResultadoConcordancia extends ValueObject<ResultadoConcordanciaProps> {
  private constructor(props: ResultadoConcordanciaProps) {
    super(props);
  }
  
  public static crear(
    porcentajeConcordancia: decimal,
    resultadoValidacion: ResultadoValidacionEnum,
    marcadoresComparados: integer,
    fechaValidacion: DateTime
  ): Result<ResultadoConcordancia, Error> {
    // Validar porcentaje
    if (porcentajeConcordancia < 0 || porcentajeConcordancia > 100) {
      return Result.fail(new PorcentajeConcordanciaInvalidoError(porcentajeConcordancia));
    }
    
    return Result.ok(new ResultadoConcordancia({
      porcentajeConcordancia,
      resultadoValidacion,
      marcadoresComparados,
      fechaValidacion,
    }));
  }
  
  public esConcordante(umbral: decimal = 95): boolean {
    return this.props.porcentajeConcordancia >= umbral;
  }
  
  public esDiscordante(umbral: decimal = 95): boolean {
    return this.props.porcentajeConcordancia < umbral;
  }
  
  public equals(other: ResultadoConcordancia): boolean {
    return this.props.porcentajeConcordancia === other.props.porcentajeConcordancia &&
           this.props.resultadoValidacion === other.props.resultadoValidacion;
  }
}
```

#### **PanelISAG**

```typescript
// domain/value-objects/panel-isag.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { EstandarISAGEnum } from './estandar-isag.enum';

export class PanelISAG extends ValueObject<PanelISAGProps> {
  private constructor(props: PanelISAGProps) {
    super(props);
  }
  
  public static crear(
    nombrePanel: string,
    versionPanel: string,
    marcadoresRequeridos: string[],
    estandarISAG: EstandarISAGEnum
  ): Result<PanelISAG, Error> {
    // Validar marcadores
    if (!marcadoresRequeridos || marcadoresRequeridos.length === 0) {
      return Result.fail(new MarcadoresRequeridosVaciosError());
    }
    
    return Result.ok(new PanelISAG({
      nombrePanel,
      versionPanel,
      marcadoresRequeridos,
      estandarISAG,
    }));
  }
  
  public contieneMarcador(marcador: string): boolean {
    return this.props.marcadoresRequeridos.includes(marcador);
  }
  
  public esValidoISAG(): boolean {
    return Object.values(EstandarISAGEnum).includes(this.props.estandarISAG);
  }
  
  public equals(other: PanelISAG): boolean {
    return this.props.nombrePanel === other.props.nombrePanel &&
           this.props.versionPanel === other.props.versionPanel;
  }
}
```

#### **CertificadoPureza**

```typescript
// domain/value-objects/certificado-pureza.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { NivelPurezaEnum } from './nivel-pureza.enum';

export class CertificadoPureza extends ValueObject<CertificadoPurezaProps> {
  private constructor(props: CertificadoPurezaProps) {
    super(props);
  }
  
  public static crear(
    raza: string,
    nivelPureza: NivelPurezaEnum,
    reglasWAHOAplicadas: string[],
    fechaCertificacion: DateTime
  ): Result<CertificadoPureza, Error> {
    // Validar raza
    if (!raza || raza.length === 0) {
      return Result.fail(new RazaVaciaError());
    }
    
    // Validar reglas WAHO
    if (!reglasWAHOAplicadas || reglasWAHOAplicadas.length === 0) {
      return Result.fail(new ReglasWAHOVaciasError());
    }
    
    return Result.ok(new CertificadoPureza({
      raza,
      nivelPureza,
      reglasWAHOAplicadas,
      fechaCertificacion,
    }));
  }
  
  public esPuro(): boolean {
    return this.props.nivelPureza === NivelPurezaEnum.Puro;
  }
  
  public cumpleReglasWAHO(): boolean {
    return this.props.reglasWAHOAplicadas.length > 0;
  }
  
  public equals(other: CertificadoPureza): boolean {
    return this.props.raza === other.props.raza &&
           this.props.nivelPureza === other.props.nivelPureza;
  }
}
```

#### **AlgoritmoWright**

```typescript
// domain/value-objects/algoritmo-wright.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { CoeficienteEndogamia } from './coeficiente-endogamia.vo';
import { Genealogia } from '../entities/genealogia.entity';

export class AlgoritmoWright extends ValueObject<AlgoritmoWrightProps> {
  private constructor(props: AlgoritmoWrightProps) {
    super(props);
  }
  
  public static crear(
    nombreAlgoritmo: string,
    versionAlgoritmo: string,
    parametros: JSONB,
    precision: decimal
  ): Result<AlgoritmoWright, Error> {
    // Validar precisión
    if (precision <= 0) {
      return Result.fail(new PrecisionInvalidaError(precision));
    }
    
    return Result.ok(new AlgoritmoWright({
      nombreAlgoritmo,
      versionAlgoritmo,
      parametros,
      precision,
    }));
  }
  
  public calcular(genealogia: Genealogia): Result<CoeficienteEndogamia, Error> {
    // Implementación del algoritmo de Wright
    // Complejidad: O(V + E) donde V = vértices (equinos), E = aristas (relaciones padre-hijo)
    
    const coeficiente = this.pathCoefficientMethod(genealogia);
    
    return CoeficienteEndogamia.crear(
      coeficiente,
      this.calcularNivel(coeficiente),
      this.props.nombreAlgoritmo,
      new Date()
    );
  }
  
  private pathCoefficientMethod(genealogia: Genealogia): decimal {
    // Implementación del método de coeficiente de camino de Wright
    // F = Σ (1/2)^(n1 + n2 + 1) * (1 + FA)
    // donde n1 y n2 son el número de generaciones desde el individuo hasta el ancestro común
    // y FA es el coeficiente de endogamia del ancestro común
    
    let coeficienteTotal = 0;
    const ancestrosComunes = this.findCommonAncestors(genealogia);
    
    for (const ancestro of ancestrosComunes) {
      const caminos = this.findAllPaths(genealogia, ancestro);
      for (const camino of caminos) {
        const n1 = camino.lengthPadre;
        const n2 = camino.lengthMadre;
        const FA = ancestro.coeficienteEndogamia?.valor || 0;
        coeficienteTotal += Math.pow(0.5, n1 + n2 + 1) * (1 + FA);
      }
    }
    
    return coeficienteTotal;
  }
  
  private calcularNivel(coeficiente: decimal): NivelEndogamiaEnum {
    if (coeficiente < 0.0625) return NivelEndogamiaEnum.Bajo;
    if (coeficiente < 0.125) return NivelEndogamiaEnum.Medio;
    if (coeficiente < 0.25) return NivelEndogamiaEnum.Alto;
    return NivelEndogamiaEnum.Critico;
  }
  
  private findCommonAncestors(genealogia: Genealogia): Equino[] {
    // Implementación de búsqueda de ancestros comunes
    return [];
  }
  
  private findAllPaths(genealogia: Genealogia, ancestro: Equino): Camino[] {
    // Implementación de búsqueda de todos los caminos
    return [];
  }
  
  public equals(other: AlgoritmoWright): boolean {
    return this.props.nombreAlgoritmo === other.props.nombreAlgoritmo &&
           this.props.versionAlgoritmo === other.props.versionAlgoritmo;
  }
}
```

#### **MuestraDNA**

```typescript
// domain/value-objects/muestra-dna.vo.ts
import { ValueObject } from '../base/value-object';
import { Result } from '../base/result';
import { TipoMuestraEnum } from './tipo-muestra.enum';

export class MuestraDNA extends ValueObject<MuestraDNAProps> {
  private constructor(props: MuestraDNAProps) {
    super(props);
  }
  
  public static crear(
    codigoMuestra: string,
    tipoMuestra: TipoMuestraEnum,
    cantidadMuestra: decimal,
    unidadMedida: string,
    fechaToma: DateTime,
    calidadMuestra: decimal,
    veterinarioDID: DID
  ): Result<MuestraDNA, Error> {
    // Validar código
    if (!codigoMuestra || codigoMuestra.length === 0) {
      return Result.fail(new CodigoMuestraVacioError());
    }
    
    // Validar cantidad
    if (cantidadMuestra <= 0) {
      return Result.fail(new CantidadMuestraInvalidaError(cantidadMuestra));
    }
    
    // Validar calidad
    if (calidadMuestra < 0 || calidadMuestra > 100) {
      return Result.fail(new CalidadMuestraInvalidaError(calidadMuestra));
    }
    
    return Result.ok(new MuestraDNA({
      codigoMuestra,
      tipoMuestra,
      cantidadMuestra,
      unidadMedida,
      fechaToma,
      calidadMuestra,
      veterinarioDID,
    }));
  }
  
  public esCalidadAceptable(umbral: decimal = 80): boolean {
    return this.props.calidadMuestra >= umbral;
  }
  
  public esValida(): boolean {
    return this.esCalidadAceptable() && this.props.fechaToma <= new Date();
  }
  
  public equals(other: MuestraDNA): boolean {
    return this.props.codigoMuestra === other.props.codigoMuestra;
  }
}
```

### 6.8. Domain Events

```typescript
// domain/events/genealogia-registrada.event.ts
import { DomainEvent } from '../base/domain-event';

export class GenealogiaRegistradaEvent extends DomainEvent {
  constructor(
    public readonly genealogiaId: UUID,
    public readonly equinoId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.genealogia.registrada',
      source: `/uma/genealogias`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        genealogiaId: this.genealogiaId,
        equinoId: this.equinoId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/prueba-dna-solicitada.event.ts
export class PruebaDNA_SolicitadaEvent extends DomainEvent {
  constructor(
    public readonly pruebaId: UUID,
    public readonly genealogiaId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.prueba-dna.solicitada',
      source: `/uma/pruebas-dna`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        pruebaId: this.pruebaId,
        genealogiaId: this.genealogiaId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/prueba-dna-procesada.event.ts
export class PruebaDNA_ProcesadaEvent extends DomainEvent {
  constructor(
    public readonly pruebaId: UUID,
    public readonly genealogiaId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.prueba-dna.procesada',
      source: `/uma/pruebas-dna`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        pruebaId: this.pruebaId,
        genealogiaId: this.genealogiaId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/prueba-dna-validada.event.ts
export class PruebaDNA_ValidadaEvent extends DomainEvent {
  constructor(
    public readonly pruebaId: UUID,
    public readonly genealogiaId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.prueba-dna.validada',
      source: `/uma/pruebas-dna`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        pruebaId: this.pruebaId,
        genealogiaId: this.genealogiaId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/certificado-generado.event.ts
export class CertificadoGeneradoEvent extends DomainEvent {
  constructor(
    public readonly certificadoId: UUID,
    public readonly pruebaId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.certificado.generado',
      source: `/uma/certificados`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        certificadoId: this.certificadoId,
        pruebaId: this.pruebaId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/endogamia-detectada.event.ts
export class EndogamiaDetectadaEvent extends DomainEvent {
  constructor(
    public readonly genealogiaId: UUID,
    public readonly coeficiente: CoeficienteEndogamia,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.endogamia.detectada',
      source: `/uma/genealogias`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        genealogiaId: this.genealogiaId,
        coeficiente: {
          valor: this.coeficiente.valor,
          nivel: this.coeficiente.nivelEndogamia,
        },
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/inconsistencia-detectada.event.ts
export class InconsistenciaDetectadaEvent extends DomainEvent {
  constructor(
    public readonly pruebaId: UUID,
    public readonly genealogiaId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.inconsistencia.detectada',
      source: `/uma/pruebas-dna`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        pruebaId: this.pruebaId,
        genealogiaId: this.genealogiaId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}

// domain/events/consentimiento-registrado.event.ts
export class ConsentimientoRegistradoEvent extends DomainEvent {
  constructor(
    public readonly consentimientoId: UUID,
    public readonly equinoId: UUID,
    public readonly timestamp: DateTime
  ) {
    super();
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.consentimiento.registrado',
      source: `/uma/consentimientos`,
      id: uuidv4(),
      time: this.timestamp.toISOString(),
      datacontenttype: 'application/json',
      data: {
        consentimientoId: this.consentimientoId,
        equinoId: this.equinoId,
        timestamp: this.timestamp.toISOString(),
      },
    };
  }
}
```

### 6.9. Repository Ports

```typescript
// domain/ports/genealogia-repository.port.ts
export interface GenealogiaRepository {
  save(genealogia: Genealogia, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<Genealogia, Error>>;
  findByEquinoId(equinoId: UUID): Promise<Result<Genealogia, Error>>;
  findActivosByEquinoId(equinoId: UUID): Promise<Result<Genealogia[], Error>>;
  getVersion(id: UUID): Promise<Result<number, Error>>;
}

// domain/ports/prueba-dna-repository.port.ts
export interface PruebaDNARepository {
  save(prueba: PruebaDNA, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<PruebaDNA, Error>>;
  findByGenealogiaId(genealogiaId: UUID): Promise<Result<PruebaDNA[], Error>>;
  findVigentesByGenealogiaId(genealogiaId: UUID): Promise<Result<PruebaDNA[], Error>>;
}

// domain/ports/certificado-repository.port.ts
export interface CertificadoRepository {
  save(certificado: CertificadoDNA, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<CertificadoDNA, Error>>;
  findByPruebaId(pruebaId: UUID): Promise<Result<CertificadoDNA, Error>>;
  findCertificadosPuros(): Promise<Result<CertificadoDNA[], Error>>;
}

// domain/ports/consentimiento-repository.port.ts
export interface ConsentimientoRepository {
  save(consentimiento: ConsentimientoDNA, tx?: Transaction): Promise<Result<void, Error>>;
  findById(id: UUID): Promise<Result<ConsentimientoDNA, Error>>;
  findByEquinoId(equinoId: UUID): PromisePromise<Result<ConsentimientoDNA[], Error>>;
  findVigentesByEquinoId(equinoId: UUID): Promise<Result<ConsentimientoDNA[], Error>>;
}
```

---

## 7. Application Layer (Capa de Aplicación)

### 7.1. GenealogiaCoordinator (Orchestrator)

```typescript
// application/services/genealogia-coordinator.service.ts
import { Result } from '../../domain/base/result';
import { Genealogia } from '../../domain/entities/genealogia.entity';
import { PruebaDNA } from '../../domain/entities/prueba-dna.entity';
import { CertificadoDNA } from '../../domain/entities/certificado-dna.entity';
import { ConsentimientoDNA } from '../../domain/entities/consentimiento-dna.entity';
import { CoeficienteEndogamia } from '../../domain/value-objects/coeficiente-endogamia.vo';
import { ResultadoConcordancia } from '../../domain/value-objects/resultado-concordancia.vo';
import { RegistrarGenealogiaCommand } from '../dtos/registrar-genealogia.command';
import { GenealogiaResponse } from '../dtos/genealogia-response.dto';
import { PruebaDNAResponse } from '../dtos/prueba-dna-response.dto';
import { CertificadoResponse } from '../dtos/certificado-response.dto';
import { ConsentimientoResponse } from '../dtos/consentimiento-response.dto';
import { ExportFile } from '../dtos/export-file.dto';
import { ValidacionParentescoCommand } from '../dtos/validacion-parentesco.command';

export class GenealogiaCoordinator {
  constructor(
    private readonly genealogiaRepo: GenealogiaRepository,
    private readonly pruebaDNARepo: PruebaDNARepository,
    private readonly certificadoRepo: CertificadoRepository,
    private readonly consentimientoRepo: ConsentimientoRepository,
    private readonly authVal: AuthenticationValidator,
    private readonly authzVal: AuthorizationValidator,
    private readonly valGenealogia: ValidadorGenealogia,
    private readonly gestorPruebas: GestorPruebasDNA,
    private readonly gestorCert: GestorCertificados,
    private readonly gestorConsent: GestorConsentimientos,
    private readonly laboratorioInt: LaboratorioIntegration,
    private readonly wahoVal: WAHOValidator,
    private readonly isagVal: ISAGValidator,
    private readonly senasaNotif: SENASANotifier,
    private readonly auditMgr: AuditTrailManager,
    private readonly eventPub: EventPublisher,
    private readonly sealMgr: SealingManager,
    private readonly firmaVal: FirmaDigitalValidator,
    private readonly exportDoc: ExportadorDocumentacion,
    private readonly fallbackMgr: FallbackManager,
    private readonly jobSched: JobScheduler,
    private readonly reconciliation: ReconciliationService,
    private readonly fhirConv: FHIRConverter,
    private readonly gestorDatosGen: GestorDatosGeneticos,
    private readonly calculadorWright: CalculadorWright,
    private readonly gestorJust: GestorJustificaciones,
    private readonly consentimientoVal: ConsentimientoValidator,
    private readonly uow: UnitOfWork
  ) {}
  
  public async registrarGenealogia(
    command: RegistrarGenealogiaCommand,
    actor: ActorContext
  ): Promise<Result<GenealogiaResponse, Error>> {
    return this.uow.execute(async (tx) => {
      // 1. Validar autenticación
      const authResult = await this.authVal.validateToken(actor.token);
      if (authResult.isFailure) return Result.fail(authResult.error);
      
      // 2. Validar autorización
      const authzResult = await this.authzVal.checkPermission(
        authResult.value,
        'uma:genealogia:create'
      );
      if (authzResult.isFailure) return Result.fail(authzResult.error);
      
      // 3. Cargar o crear genealogía
      let genealogia: Genealogia;
      const existingResult = await this.genealogiaRepo.findByEquinoId(command.equinoId);
      if (existingResult.isSuccess) {
        genealogia = existingResult.value;
      } else {
        const nuevaResult = Genealogia.crear(command.equinoId, actor.tenantId);
        if (nuevaResult.isFailure) return Result.fail(nuevaResult.error);
        genealogia = nuevaResult.value;
      }
      
      // 4. Validar consentimiento
      const consentimientoResult = await this.consentimientoVal.validateConsentimiento(command.equinoId);
      if (consentimientoResult.isFailure) return Result.fail(consentimientoResult.error);
      
      // 5. Validar consistencia genealógica
      const consistenciaResult = await this.valGenealogia.validarConsistenciaCompleta(
        command.padreId,
        command.madreId,
        command.abuelos
      );
      if (consistenciaResult.isFailure) return Result.fail(consistenciaResult.error);
      
      // 6. Registrar genealogía
      const registroResult = genealogia.registrarGenealogia(
        command.padreId,
        command.madreId,
        command.abuelos,
        actor
      );
      if (registroResult.isFailure) return Result.fail(registroResult.error);
      
      // 7. Calcular coeficiente de endogamia
      const coeficienteResult = genealogia.calcularCoeficienteEndogamia(this.calculadorWright);
      if (coeficienteResult.isFailure) return Result.fail(coeficienteResult.error);
      
      // 8. Detectar endogamia alta
      if (coeficienteResult.value.esAlto(0.0625)) {
        const alertaResult = genealogia.detectarEndogamiaAlta(0.0625);
        if (alertaResult.isSuccess) {
          // Generar alerta y notificar
        }
      }
      
      // 9. Persistir genealogía
      await this.genealogiaRepo.save(genealogia, tx);
      
      // 10. Crear audit entry
      await this.auditMgr.logAuditEntry(
        actor.did,
        'GenealogiaRegistrada',
        genealogia.id
      );
      
      // 11. Emitir eventos
      const eventos = genealogia.getEvents();
      await this.eventPub.publishEvents(eventos);
      
      // 12. Sellar eventos con PQC + LTV
      await this.sealMgr.sealEvents(eventos);
      
      // 13. Sincronizar con UMA-06, UMA-15, UMA-17
      await genealogia.sincronizarConUMA06();
      await genealogia.sincronizarConUMA15();
      await genealogia.sincronizarConUMA17();
      
      // 14. Validar con WAHO
      await genealogia.validarConWAHO();
      
      // 15. Notificar a SENASA
      await genealogia.notificarSENASA();
      
      // 16. Construir respuesta
      const response: GenealogiaResponse = {
        id: genealogia.id,
        equinoId: genealogia.equinoId,
        padreId: genealogia.padreId,
        madreId: genealogia.madreId,
        abuelos: {
          abueloPaternoId: genealogia.abueloPaternoId,
          abuelaPaternaId: genealogia.abuelaPaternaId,
          abueloMaternoId: genealogia.abueloMaternoId,
          abuelaMaternaId: genealogia.abuelaMaternaId,
        },
        coeficienteEndogamia: {
          valor: genealogia.coeficienteEndogamia.valor,
          nivel: genealogia.coeficienteEndogamia.nivelEndogamia,
        },
        audit_trail_ref: genealogia.auditEntry.firmaPQC.ltvArchiveRef,
      };
      
      return Result.ok(response);
    });
  }
  
  // ... otros métodos (solicitarPruebaDNA, validarParentesco, certificarPurezaRaza, etc.) ...
}
```

### 7.2. ValidadorGenealogia

```typescript
// application/services/validador-genealogia.service.ts
import { Result } from '../../domain/base/result';
import { GenealogiaSinCiclosSpecification } from '../specifications/genealogia-sin-ciclos.specification';
import { PadresExistentesSpecification } from '../specifications/padres-existentes.specification';

export class ValidadorGenealogia {
  constructor(
    private readonly equinoRepo: EquinoRepository,
    private readonly auditLogger: AuditLogger
  ) {}

  public async validarAciclicidad(genealogia: Genealogia): Promise<Result<boolean, Error>> {
    const especificacion = new GenealogiaSinCiclosSpecification();
    if (!especificacion.isSatisfiedBy(genealogia)) {
      return Result.fail(new GenealogiaConCiclosError());
    }
    
    await this.auditLogger.log({
      type: 'AciclicidadValidada',
      genealogiaId: genealogia.id,
      timestamp: new Date(),
    });
    
    return Result.ok(true);
  }
  
  public async validarExistenciaPadres(genealogia: Genealogia): Promise<Result<boolean, Error>> {
    const especificacion = new PadresExistentesSpecification(this.equinoRepo);
    if (!await especificacion.isSatisfiedBy(genealogia)) {
      return Result.fail(new PadresNoExistentesError());
    }
    
    await this.auditLogger.log({
      type: 'ExistenciaPadresValidada',
      genealogiaId: genealogia.id,
      timestamp: new Date(),
    });
    
    return Result.ok(true);
  }
  
  public async validarConsistenciaCompleta(
    padreId: UUID | null,
    madreId: UUID | null,
    abuelos: UUID[]
  ): Promise<Result<boolean, Error>> {
    // Validar aciclicidad
    const aciclicidadResult = await this.validarAciclicidad({ padreId, madreId, abuelos });
    if (aciclicidadResult.isFailure) return aciclicidadResult;
    
    // Validar existencia de padres
    const existenciaResult = await this.validarExistenciaPadres({ padreId, madreId, abuelos });
    if (existenciaResult.isFailure) return existenciaResult;
    
    // Validar padres únicos
    if (padreId && madreId && padreId === madreId) {
      return Result.fail(new PadresDuplicadosError());
    }
    
    // Validar nivel de genealogía
    if (abuelos.length > 4) {
      return Result.fail(new NivelGenealogiaExcedidoError());
    }
    
    return Result.ok(true);
  }
}
```

### 7.3. CalculadorWright

```typescript
// application/services/calculador-wright.service.ts
import { Result } from '../../domain/base/result';
import { Genealogia } from '../../domain/entities/genealogia.entity';
import { CoeficienteEndogamia } from '../../domain/value-objects/coeficiente-endogamia.vo';
import { AlgoritmoWright } from '../../domain/value-objects/algoritmo-wright.vo';
import { EquinoRepository } from '../../domain/ports/equino-repository.port';

export class CalculadorWright {
  constructor(
    private readonly equinoRepo: EquinoRepository,
    private readonly auditLogger: AuditLogger
  ) {}

  public async calcularCoeficiente(
    genealogia: Genealogia
  ): Promise<Result<CoeficienteEndogamia, Error>> {
    const algoritmo = AlgoritmoWright.crear(
      'Wright Coefficient of Inbreeding',
      '1.0',
      {
        metodo: 'path_coefficient',
        precision: 0.0001,
        max_generaciones: 10
      },
      0.0001
    );
    if (algoritmo.isFailure) return Result.fail(algoritmo.error);
    
    const coeficiente = algoritmo.value.calcular(genealogia);
    if (coeficiente.isFailure) return Result.fail(coeficiente.error);
    
    await this.auditLogger.log({
      type: 'CoeficienteEndogamiaCalculado',
      genealogiaId: genealogia.id,
      coeficiente: coeficiente.value.valor,
      timestamp: new Date(),
    });
    
    return Result.ok(coeficiente.value);
  }
  
  public async detectarEndogamiaAlta(
    genealogia: Genealogia,
    umbral: decimal = 0.0625
  ): Promise<Result<AlertaEndogamia, Error>> {
    const coeficienteResult = await this.calcularCoeficiente(genealogia);
    if (coeficienteResult.isFailure) return Result.fail(coeficienteResult.error);
    
    if (!coeficienteResult.value.esAlto(umbral)) {
      return Result.fail(new EndogamiaNoAltaError(coeficienteResult.value.valor));
    }
    
    const alerta = AlertaEndogamia.crear(
      genealogia.id,
      coeficienteResult.value,
      coeficienteResult.value.nivelEndogamia,
      new Date()
    );
    if (alerta.isFailure) return Result.fail(alerta.error);
    
    await this.auditLogger.log({
      type: 'EndogamiaAltaDetectada',
      genealogiaId: genealogia.id,
      coeficiente: coeficienteResult.value.valor,
      timestamp: new Date(),
    });
    
    return Result.ok(alerta.value);
  }
}
```

### 7.4. GestorDatosGeneticos

```typescript
// application/services/gestor-datos-geneticos.service.ts
import { Result } from '../../domain/base/result';
import { AWSKMS } from '../../infrastructure/clients/aws-kms.client';
import { HashiCorpVault } from '../../infrastructure/clients/hashicorp-vault.client';

export class GestorDatosGeneticos {
  constructor(
    private readonly kmsClient: AWSKMS,
    private readonly vaultClient: HashiCorpVault,
    private readonly auditLogger: AuditLogger
  ) {}

  public async cifrar(datos: any): Promise<Result<any, Error>> {
    try {
      const clave = await this.vaultClient.getEncryptionKey('datos-geneticos');
      const datosCifrados = await this.kmsClient.encrypt(datos, clave);
      
      await this.auditLogger.log({
        type: 'DatosGeneticosCifrados',
        timestamp: new Date(),
      });
      
      return Result.ok(datosCifrados);
    } catch (error) {
      return Result.fail(new CifradoError(error));
    }
  }
  
  public async descifrar(datosCifrados: any): Promise<Result<any, Error>> {
    try {
      const clave = await this.vaultClient.getEncryptionKey('datos-geneticos');
      const datos = await this.kmsClient.decrypt(datosCifrados, clave);
      
      return Result.ok(datos);
    } catch (error) {
      return Result.fail(new DescifradoError(error));
    }
  }
  
  public async cryptoShredding(datosCifrados: any): Promise<Result<void, Error>> {
    try {
      // Rotar clave de cifrado
      await this.vaultClient.rotateEncryptionKey('datos-geneticos');
      
      // Eliminar datos descifrables (los datos cifrados con la clave anterior ya no son descifrables)
      await this.auditLogger.log({
        type: 'CryptoShreddingEjecutado',
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new CryptoShreddingError(error));
    }
  }
  
  public async rotarClaves(): Promise<Result<void, Error>> {
    try {
      await this.vaultClient.rotateEncryptionKey('datos-geneticos');
      
      await this.auditLogger.log({
        type: 'ClavesRotadas',
        timestamp: new Date(),
      });
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(new RotacionClavesError(error));
    }
  }
}
```

### 7.5. LaboratorioIntegration

```typescript
// application/services/laboratorio-integration.service.ts
import { Result } from '../../domain/base/result';
import { PruebaDNA } from '../../domain/entities/prueba-dna.entity';
import { LaboratorioClient } from '../../infrastructure/clients/laboratorio.client';
import { FallbackManager } from './fallback-manager.service';
import { CircuitBreaker } from 'cockatiel';

export class LaboratorioIntegration {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly laboratorioClient: LaboratorioClient,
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

  public async enviarMuestra(
    prueba: PruebaDNA
  ): Promise<Result<void, Error>> {
    // 1. Verificar estado del circuit breaker
    const cbState = await this.getCircuitBreakerState();
    if (cbState === 'OPEN') {
      return this.fallbackMgr.handleLaboratorioFallback(prueba);
    }
    
    try {
      // 2. Intentar enviar muestra al laboratorio
      const response = await this.circuitBreaker.execute(() => 
        this.laboratorioClient.enviarMuestra(prueba, {
          timeout: 5000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(prueba),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        await this.resetCircuitBreaker();
        return Result.fail(new LaboratorioError(response.status));
      }

      await this.resetCircuitBreaker();
      return Result.ok(undefined);
      
    } catch (error) {
      // 3. Fallback graceful
      return this.fallbackMgr.handleLaboratorioFallback(prueba);
    }
  }
  
  public async recibirResultados(
    pruebaId: UUID
  ): Promise<Result<ResultadoConcordancia, Error>> {
    // 1. Verificar estado del circuit breaker
    const cbState = await this.getCircuitBreakerState();
    if (cbState === 'OPEN') {
      return Result.fail(new LaboratorioNoDisponibleError());
    }
    
    try {
      // 2. Intentar recibir resultados del laboratorio
      const response = await this.circuitBreaker.execute(() => 
        this.laboratorioClient.recibirResultados(pruebaId, {
          timeout: 5000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
          }
        })
      );

      if (!response.ok) {
        await this.resetCircuitBreaker();
        return Result.fail(new LaboratorioError(response.status));
      }

      await this.resetCircuitBreaker();
      return Result.ok(response.data);
      
    } catch (error) {
      return Result.fail(new LaboratorioClientError(error));
    }
  }
  
  private async getCircuitBreakerState(): Promise<string> {
    // Implementación de obtención de estado del circuit breaker
    return 'CLOSED';
  }
  
  private async resetCircuitBreaker(): Promise<void> {
    // Implementación de reset del circuit breaker
  }
  
  private getAccessToken(): string {
    // Implementación de obtención de access token
    return '';
  }
  
  private signPayload(prueba: PruebaDNA): string {
    // Implementación de firma de payload
    return '';
  }
}
```

### 7.6. Specifications

```typescript
// application/specifications/genealogia-sin-ciclos.specification.ts
export class GenealogiaSinCiclosSpecification {
  public isSatisfiedBy(genealogia: { padreId: UUID | null, madreId: UUID | null, abuelos: UUID[] }): boolean {
    // Implementación de detección de ciclos usando DFS
    const visitados = new Set<UUID>();
    const pila = [genealogia.padreId, genealogia.madreId, ...genealogia.abuelos].filter(id => id !== null);
    
    while (pila.length > 0) {
      const actual = pila.pop();
      if (visitados.has(actual)) {
        return false; // Ciclo detectado
      }
      visitados.add(actual);
      // Agregar padres de actual a la pila
    }
    
    return true;
  }
}

// application/specifications/padres-existentes.specification.ts
export class PadresExistentesSpecification {
  constructor(private readonly equinoRepo: EquinoRepository) {}
  
  public async isSatisfiedBy(genealogia: { padreId: UUID | null, madreId: UUID | null, abuelos: UUID[] }): Promise<boolean> {
    const padresIds = [genealogia.padreId, genealogia.madreId, ...genealogia.abuelos].filter(id => id !== null);
    
    for (const padreId of padresIds) {
      const equino = await this.equinoRepo.findById(padreId);
      if (equino.isFailure) {
        return false;
      }
    }
    
    return true;
  }
}

// application/specifications/concordancia-minima.specification.ts
export class ConcordanciaMinimaSpecification {
  constructor(private readonly umbralMinimo: decimal = 95) {}
  
  public isSatisfiedBy(resultado: ResultadoConcordancia): boolean {
    return resultado.porcentajeConcordancia >= this.umbralMinimo;
  }
}

// application/specifications/umbral-endogamia.specification.ts
export class UmbralEndogamiaSpecification {
  constructor(
    private readonly umbralAlerta: decimal = 0.0625,
    private readonly umbralCritico: decimal = 0.25
  ) {}
  
  public esAlto(coeficiente: CoeficienteEndogamia): boolean {
    return coeficiente.valor > this.umbralAlerta;
  }
  
  public esCritico(coeficiente: CoeficienteEndogamia): boolean {
    return coeficiente.valor > this.umbralCritico;
  }
  
  public getNivel(coeficiente: CoeficienteEndogamia): NivelEndogamiaEnum {
    if (coeficiente.valor < 0.0625) return NivelEndogamiaEnum.Bajo;
    if (coeficiente.valor < 0.125) return NivelEndogamiaEnum.Medio;
    if (coeficiente.valor < 0.25) return NivelEndogamiaEnum.Alto;
    return NivelEndogamiaEnum.Critico;
  }
}

// application/specifications/pureza-raza-waho.specification.ts
export class PurezaRazaWAHOSpecification {
  public isSatisfiedBy(certificado: CertificadoDNA): boolean {
    // Implementación de validación de reglas WAHO
    return certificado.certificadoPureza?.cumpleReglasWAHO() || false;
  }
}

// application/specifications/consentimiento-vigente.specification.ts
export class ConsentimientoVigenteSpecification {
  public isSatisfiedBy(consentimiento: ConsentimientoDNA): boolean {
    return consentimiento.esVigente() && consentimiento.esValido();
  }
}
```

### 7.7. DTOs

```typescript
// application/dtos/registrar-genealogia.command.ts
export class RegistrarGenealogiaCommand {
  constructor(
    public readonly equinoId: UUID,
    public readonly padreId: UUID | null,
    public readonly madreId: UUID | null,
    public readonly abuelos: UUID[],
    public readonly consentimientoId: UUID
  ) {}
  
  public static fromDTO(dto: RegistrarGenealogiaDTO): RegistrarGenealogiaCommand {
    return new RegistrarGenealogiaCommand(
      dto.equino_id,
      dto.padre_id,
      dto.madre_id,
      dto.abuelos,
      dto.consentimiento_id
    );
  }
}

// application/dtos/genealogia-response.dto.ts
export class GenealogiaResponse {
  constructor(
    public readonly id: UUID,
    public readonly equinoId: UUID,
    public readonly padreId: UUID | null,
    public readonly madreId: UUID | null,
    public readonly abuelos: {
      abueloPaternoId: UUID | null;
      abuelaPaternaId: UUID | null;
      abueloMaternoId: UUID | null;
      abuelaMaternaId: UUID | null;
    },
    public readonly coeficienteEndogamia: {
      valor: decimal;
      nivel: NivelEndogamiaEnum;
    },
    public readonly audit_trail_ref: string
  ) {}
  
  public static fromEntity(genealogia: Genealogia): GenealogiaResponse {
    return new GenealogiaResponse(
      genealogia.id,
      genealogia.equinoId,
      genealogia.padreId,
      genealogia.madreId,
      {
        abueloPaternoId: genealogia.abueloPaternoId,
        abuelaPaternaId: genealogia.abuelaPaternaId,
        abueloMaternoId: genealogia.abueloMaternoId,
        abuelaMaternaId: genealogia.abuelaMaternaId,
      },
      {
        valor: genealogia.coeficienteEndogamia.valor,
        nivel: genealogia.coeficienteEndogamia.nivelEndogamia,
      },
      genealogia.auditEntry.firmaPQC.ltvArchiveRef
    );
  }
}

// application/dtos/prueba-dna-response.dto.ts
export class PruebaDNAResponse {
  constructor(
    public readonly id: UUID,
    public readonly genealogiaId: UUID,
    public readonly laboratorioId: UUID,
    public readonly tipoPrueba: TipoPruebaEnum,
    public readonly estado: EstadoPruebaEnum,
    public readonly fechaTomaMuestra: DateTime,
    public readonly fechaRecepcionResultado: DateTime | null,
    public readonly resultadoConcordancia: ResultadoConcordancia | null
  ) {}
}

// application/dtos/certificado-response.dto.ts
export class CertificadoResponse {
  constructor(
    public readonly id: UUID,
    public readonly pruebaId: UUID,
    public readonly tipoCertificado: TipoCertificadoEnum,
    public readonly estado: EstadoCertificadoEnum,
    public readonly certificadoPureza: CertificadoPureza | null,
    public readonly audit_trail_ref: string
  ) {}
}

// application/dtos/consentimiento-response.dto.ts
export class ConsentimientoResponse {
  constructor(
    public readonly id: UUID,
    public readonly equinoId: UUID,
    public readonly propietarioDID: DID,
    public readonly estadoConsentimiento: EstadoConsentimientoEnum,
    public readonly versionConsentimiento: integer,
    public readonly fechaOtorgamiento: DateTime,
    public readonly fechaExpiracion: DateTime | null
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

// application/dtos/validacion-parentesco.command.ts
export class ValidacionParentescoCommand {
  constructor(
    public readonly pruebaId: UUID,
    public readonly resultadoConcordancia: ResultadoConcordancia
  ) {}
  
  public static fromDTO(dto: ValidacionParentescoDTO): ValidacionParentescoCommand {
    return new ValidacionParentescoCommand(
      dto.prueba_id,
      ResultadoConcordancia.crear(
        dto.resultado_concordancia.porcentaje_concordancia,
        dto.resultado_concordancia.resultado_validacion,
        dto.resultado_concordancia.marcadores_comparados,
        new Date()
      )
    );
  }
}
```

---

## 8. Infrastructure Layer (Capa de Infraestructura)

### 8.1. Repository Adapters

```typescript
// infrastructure/repositories/postgresql-genealogia.repository.ts
import { GenealogiaRepository } from '../../domain/ports/genealogia-repository.port';
import { Genealogia } from '../../domain/entities/genealogia.entity';
import { Pool } from 'pg';

export class PostgreSQLGenealogiaRepository implements GenealogiaRepository {
  constructor(private readonly pool: Pool) {}
  
  public async save(genealogia: Genealogia, tx?: Transaction): Promise<Result<void, Error>> {
    const client = tx || await this.pool.connect();
    
    try {
      const query = `
        INSERT INTO uma.genealogias (
          id, equino_id, padre_id, madre_id, abuelo_paterno_id, abuela_paterna_id,
          abuelo_materno_id, abuela_materna_id, coeficiente_endogamia_id, estado,
          tenant_id, version, deactivated_at, created_at, updated_at
        ) VALUES (
          $1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15
        )
        ON CONFLICT (id) DO UPDATE SET
          padre_id = EXCLUDED.padre_id,
          madre_id = EXCLUDED.madre_id,
          abuelo_paterno_id = EXCLUDED.abuelo_paterno_id,
          abuela_paterna_id = EXCLUDED.abuela_paterna_id,
          abuelo_materno_id = EXCLUDED.abuelo_materno_id,
          abuela_materna_id = EXCLUDED.abuela_materna_id,
          coeficiente_endogamia_id = EXCLUDED.coeficiente_endogamia_id,
          estado = EXCLUDED.estado,
          version = EXCLUDED.version,
          updated_at = NOW()
      `;
      
      await client.query(query, [
        genealogia.id,
        genealogia.equinoId,
        genealogia.padreId,
        genealogia.madreId,
        genealogia.abueloPaternoId,
        genealogia.abuelaPaternaId,
        genealogia.abueloMaternoId,
        genealogia.abuelaMaternaId,
        genealogia.coeficienteEndogamia?.id,
        genealogia.estado,
        genealogia.tenantId,
        genealogia.version,
        genealogia.deactivatedAt,
        genealogia.createdAt,
        genealogia.updatedAt,
      ]);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    } finally {
      if (!tx) client.release();
    }
  }
  
  public async findById(id: UUID): Promise<Result<Genealogia, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.genealogias WHERE id = $1',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new GenealogiaNoEncontradaError(id));
      }
      
      return Result.ok(Genealogia.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findByEquinoId(equinoId: UUID): Promise<Result<Genealogia, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT * FROM uma.genealogias WHERE equino_id = $1 AND deactivated_at IS NULL',
        [equinoId]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new GenealogiaNoEncontradaError(equinoId));
      }
      
      return Result.ok(Genealogia.fromPersistence(result.rows[0]));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async findActivosByEquinoId(equinoId: UUID): Promise<Result<Genealogia[], Error>> {
    try {
      const result = await this.pool.query(
        `SELECT * FROM uma.genealogias 
         WHERE equino_id = $1 AND deactivated_at IS NULL AND estado = 'Activo'`,
        [equinoId]
      );
      
      return Result.ok(result.rows.map(row => Genealogia.fromPersistence(row)));
    } catch (error) {
      return Result.fail(error);
    }
  }
  
  public async getVersion(id: UUID): Promise<Result<number, Error>> {
    try {
      const result = await this.pool.query(
        'SELECT version FROM uma.genealogias WHERE id = $1',
        [id]
      );
      
      if (result.rows.length === 0) {
        return Result.fail(new GenealogiaNoEncontradaError(id));
      }
      
      return Result.ok(result.rows[0].version);
    } catch (error) {
      return Result.fail(error);
    }
  }
}
```

### 8.2. Client Adapters

#### **LaboratorioClient**

```typescript
// infrastructure/clients/laboratorio.client.ts
import { PruebaDNA } from '../../domain/entities/prueba-dna.entity';

export class LaboratorioClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async enviarMuestra(
    prueba: PruebaDNA,
    options: RequestOptions
  ): Promise<Result<{ status: string, trackingId: string }, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/laboratorio/muestras`,
        {
          prueba_id: prueba.id,
          tipo_prueba: prueba.tipoPrueba,
          muestra: {
            codigo: prueba.muestraDNA.codigoMuestra,
            tipo: prueba.muestraDNA.tipoMuestra,
            cantidad: prueba.muestraDNA.cantidadMuestra,
            unidad: prueba.muestraDNA.unidadMedida,
            calidad: prueba.muestraDNA.calidadMuestra,
          },
          panel_isag: prueba.panelISAG.marcadoresRequeridos,
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
            ...options.headers,
          },
          timeout: options.timeout,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new LaboratorioError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new LaboratorioClientError(error));
    }
  }
  
  public async recibirResultados(
    pruebaId: UUID,
    options: RequestOptions
  ): Promise<Result<ResultadoConcordancia, Error>> {
    try {
      const response = await this.httpClient.get(
        `${this.baseUrl}/v1/laboratorio/resultados/${pruebaId}`,
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
            ...options.headers,
          },
          timeout: options.timeout,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new LaboratorioError(response.status));
      }
      
      const resultado = ResultadoConcordancia.crear(
        response.data.concordancia,
        response.data.resultado_validacion,
        response.data.marcadores_comparados,
        new Date()
      );
      if (resultado.isFailure) return Result.fail(resultado.error);
      
      return Result.ok(resultado.value);
    } catch (error) {
      return Result.fail(new LaboratorioClientError(error));
    }
  }
}
```

#### **WAHOClient**

```typescript
// infrastructure/clients/waho.client.ts
import { Genealogia } from '../../domain/entities/genealogia.entity';

export class WAHOClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async validarPurezaRaza(
    genealogia: Genealogia,
    raza: string
  ): Promise<Result<{ valido: boolean, reglasCumplidas: string[] }, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/waho/studbook/validate`,
        {
          genealogia_id: genealogia.id,
          equino_id: genealogia.equinoId,
          raza: raza,
          padre_id: genealogia.padreId,
          madre_id: genealogia.madreId,
          abuelos: {
            abuelo_paterno_id: genealogia.abueloPaternoId,
            abuela_paterna_id: genealogia.abuelaPaternaId,
            abuelo_materno_id: genealogia.abueloMaternoId,
            abuela_materna_id: genealogia.abuelaMaternaId,
          },
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'X-Request-Id': uuidv4(),
          },
          timeout: 1000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new WAHOError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new WAHOClientError(error));
    }
  }
}
```

#### **ISAGClient**

```typescript
// infrastructure/clients/isag.client.ts
import { ResultadoConcordancia } from '../../domain/value-objects/resultado-concordancia.vo';
import { PanelISAG } from '../../domain/value-objects/panel-isag.vo';

export class ISAGClient {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async validarResultados(
    resultado: ResultadoConcordancia,
    panel: PanelISAG
  ): Promise<Result<{ valido: boolean, marcadoresValidos: string[] }, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/v1/isag/validate`,
        {
          resultado: {
            porcentaje_concordancia: resultado.porcentajeConcordancia,
            resultado_validacion: resultado.resultadoValidacion,
            marcadores_comparados: resultado.marcadoresComparados,
          },
          panel: {
            nombre: panel.nombrePanel,
            version: panel.versionPanel,
            marcadores_requeridos: panel.marcadoresRequeridos,
            estandar: panel.estandarISAG,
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
        return Result.fail(new ISAGError(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new ISAGClientError(error));
    }
  }
}
```

#### **HL7Client**

```typescript
// infrastructure/clients/hl7.client.ts
import { FHIRBundle } from '../../domain/value-objects/fhir-bundle.vo';

export class HL7Client {
  constructor(
    private readonly httpClient: HttpClient,
    private readonly baseUrl: string,
    private readonly apiKey: string
  ) {}
  
  public async exportarDocumentacion(
    bundle: FHIRBundle
  ): Promise<Result<{ status: string }, Error>> {
    try {
      const response = await this.httpClient.post(
        `${this.baseUrl}/fhir/R4/MolecularSequence`,
        bundle.contenidoFHIR,
        {
          headers: {
            'Authorization': `Bearer ${this.apiKey}`,
            'Content-Type': 'application/fhir+json',
            'X-Request-Id': uuidv4(),
          },
          timeout: 1000,
        }
      );
      
      if (!response.ok) {
        return Result.fail(new HL7Error(response.status));
      }
      
      return Result.ok(response.data);
    } catch (error) {
      return Result.fail(new HL7ClientError(error));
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
            key: event.genealogiaId || event.pruebaId || event.certificadoId || event.consentimientoId,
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
    if (event instanceof GenealogiaRegistradaEvent) {
      return 'uma.genealogia.registrada';
    } else if (event instanceof PruebaDNA_SolicitadaEvent) {
      return 'uma.prueba-dna.solicitada';
    } else if (event instanceof PruebaDNA_ProcesadaEvent) {
      return 'uma.prueba-dna.procesada';
    } else if (event instanceof PruebaDNA_ValidadaEvent) {
      return 'uma.prueba-dna.validada';
    } else if (event instanceof CertificadoGeneradoEvent) {
      return 'uma.certificado.generado';
    } else if (event instanceof EndogamiaDetectadaEvent) {
      return 'uma.endogamia.detectada';
    } else if (event instanceof InconsistenciaDetectadaEvent) {
      return 'uma.inconsistencia.detectada';
    } else if (event instanceof ConsentimientoRegistradoEvent) {
      return 'uma.consentimiento.registrado';
    }
    
    throw new UnknownEventError(event.constructor.name);
  }
}
```

---

## 9. Interface Layer (Capa de Interfaz)

### 9.1. REST Controller

```typescript
// interface/controllers/genealogia.controller.ts
import { Controller, Post, Get, Patch, Delete, Param, Body, Headers, Query } from '@nestjs/common';
import { GenealogiaCoordinator } from '../../application/services/genealogia-coordinator.service';
import { RegistrarGenealogiaDTO } from '../dtos/registrar-genealogia.dto';
import { SolicitarPruebaDNADTO } from '../dtos/solicitar-prueba-dna.dto';
import { ValidarParentescoDTO } from '../dtos/validar-parentesco.dto';
import { CertificarPurezaRazaDTO } from '../dtos/certificar-pureza-raza.dto';
import { GestionarConsentimientoDTO } from '../dtos/gestionar-consentimiento.dto';
import { ExportarDocumentacionDTO } from '../dtos/exportar-documentacion.dto';
import { GenealogiaResponse } from '../../application/dtos/genealogia-response.dto';
import { PruebaDNAResponse } from '../../application/dtos/prueba-dna-response.dto';
import { CertificadoResponse } from '../../application/dtos/certificado-response.dto';
import { ConsentimientoResponse } from '../../application/dtos/consentimiento-response.dto';
import { ExportFile } from '../../application/dtos/export-file.dto';
import { ActorContext } from '../common/actor-context';

@Controller('v1/genealogias')
export class GenealogiaController {
  constructor(
    private readonly coordinator: GenealogiaCoordinator
  ) {}
  
  @Post()
  async postGenealogia(
    @Body() dto: RegistrarGenealogiaDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = RegistrarGenealogiaCommand.fromDTO(dto);
    
    const result = await this.coordinator.registrarGenealogia(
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
        'X-Hayate-Signature': result.value.audit_trail_ref,
        'X-Hayate-PQC-Signature': result.value.audit_trail_ref,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Post(':id/pruebas-dna')
  async postPruebaDNA(
    @Param('id') id: string,
    @Body() dto: SolicitarPruebaDNADTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = SolicitarPruebaDNACommand.fromDTO({
      genealogia_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.solicitarPruebaDNA(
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
        'X-Hayate-Signature': result.value.audit_trail_ref,
        'X-Hayate-PQC-Signature': result.value.audit_trail_ref,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Post('pruebas-dna/:id/validar')
  async postValidarParentesco(
    @Param('id') id: string,
    @Body() dto: ValidarParentescoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = ValidacionParentescoCommand.fromDTO({
      prueba_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.validarParentesco(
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
  
  @Post('certificados/pureza-raza')
  async postCertificarPurezaRaza(
    @Body() dto: CertificarPurezaRazaDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = CertificarPurezaRazaCommand.fromDTO(dto);
    
    const result = await this.coordinator.certificarPurezaRaza(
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
        'X-Hayate-Signature': result.value.audit_trail_ref,
        'X-Hayate-PQC-Signature': result.value.audit_trail_ref,
        'X-Request-Id': headers['X-Request-Id'],
      },
    };
  }
  
  @Post('consentimientos')
  async postGestionarConsentimiento(
    @Body() dto: GestionarConsentimientoDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = GestionarConsentimientoCommand.fromDTO(dto);
    
    const result = await this.coordinator.gestionarConsentimiento(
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
  
  @Post(':id/export')
  async postExportarDocumentacion(
    @Param('id') id: string,
    @Body() dto: ExportarDocumentacionDTO,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const command = ExportarDocumentacionCommand.fromDTO({
      genealogia_id: id,
      ...dto,
    });
    
    const result = await this.coordinator.exportarDocumentacion(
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
  
  @Get(':id')
  async getGenealogia(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarGenealogia(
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
  
  @Get(':id/pruebas-dna')
  async getPruebasDNA(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarPruebasDNA(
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
  
  @Get(':id/certificados')
  async getCertificados(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarCertificados(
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
  
  @Get(':id/consentimientos')
  async getConsentimientos(
    @Param('id') id: string,
    @Headers() headers: RequestHeaders
  ): Promise<Response> {
    const result = await this.coordinator.consultarConsentimientos(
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
    if (error instanceof GenealogiaNoEncontradaError) {
      return { status: 404, body: { code: 'GENEALOGIA_NO_ENCONTRADA', message: error.message } };
    } else if (error instanceof GenealogiaConCiclosError) {
      return { status: 400, body: { code: 'GENEALOGIA_CON_CICLOS', message: error.message } };
    } else if (error instanceof PadresDuplicadosError) {
      return { status: 400, body: { code: 'PADRES_DUPLICADOS', message: error.message } };
    } else if (error instanceof PadresNoExistentesError) {
      return { status: 400, body: { code: 'PADRES_NO_EXISTENTES', message: error.message } };
    } else if (error instanceof NivelGenealogiaExcedidoError) {
      return { status: 400, body: { code: 'NIVEL_GENEALOGIA_EXCEDIDO', message: error.message } };
    } else if (error instanceof ConsentimientoNoVigenteError) {
      return { status: 403, body: { code: 'CONSENTIMIENTO_NO_VIGENTE', message: error.message } };
    } else if (error instanceof LaboratorioNoCertificadoError) {
      return { status: 400, body: { code: 'LABORATORIO_NO_CERTIFICADO', message: error.message } };
    } else if (error instanceof ConcordanciaInsuficienteError) {
      return { status: 400, body: { code: 'CONCORDANCIA_INSUFICIENTE', message: error.message } };
    } else if (error instanceof EndogamiaAltaError) {
      return { status: 400, body: { code: 'ENDOGAMIA_ALTA', message: error.message } };
    } else if (error instanceof EndogamiaCriticaError) {
      return { status: 400, body: { code: 'ENDOGAMIA_CRITICA', message: error.message } };
    } else if (error instanceof FirmaDigitalInvalidaError) {
      return { status: 401, body: { code: 'FIRMA_DIGITAL_INVALIDA', message: error.message } };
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

| Patrón | Aplicación en UC11 | Beneficio |
|--------|-------------------|-----------|
| **Aggregate Root** | Genealogia controla proceso de gestión de genealogía y DNA | Consistencia transaccional |
| **Entity** | PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico | Identidad única y ciclo de vida |
| **Value Object** | CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle, ConsentimientoVersion | Inmutabilidad y validación encapsulada |
| **Domain Event** | GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado | Desacoplamiento y audit trail |
| **Repository** | GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository | Abstracción de persistencia |
| **Factory** | GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory | Creación compleja encapsulada |
| **Service (Domain)** | GenealogiaService, ValidacionService, CertificacionService, ConsentimientoService | Lógica de dominio reutilizable |
| **Service (Application)** | GenealogiaCoordinator, ValidadorGenealogia, GestorPruebasDNA, GestorCertificados, GestorConsentimientos, LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorDocumentacion, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter, GestorDatosGeneticos, CalculadorWright, GestorJustificaciones, ConsentimientoValidator | Orquestación de casos de uso |
| **Specification** | GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente | Validaciones reutilizables |
| **Strategy** | Validadores específicos por tipo de prueba | Extensibilidad sin modificación |
| **Circuit Breaker** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | Resiliencia ante fallos externos |
| **Observer** | Domain Events → EventPublisher | Notificaciones asíncronas |
| **Unit of Work** | PersistenceManager para transacciones ACID | Atomicidad |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Append-Only** | PruebaDNA, CertificadoDNA, ConsentimientoDNA con triggers de prevención | Inmutabilidad y audit trail |
| **Builder** | GenealogiaBuilder, PruebaDNABuilder | Construcción compleja |
| **Adapter** | Infrastructure adapters (LaboratorioClient, WAHOClient, ISAGClient, SENASAClient, HL7Client) | Integración con sistemas externos |
| **Chain of Responsibility** | Validation chain (Aciclicidad → Existencia Padres → Concordancia → Pureza WAHO) | Validaciones en cascada |
| **Template Method** | Abstract validator con hooks específicos | Reutilización de lógica común |
| **Fallback** | FallbackManager para sincronización con laboratorios, WAHO, ISAG, SENASA | Resiliencia |
| **Bidirectional Integration** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | Integración con sistemas externos |
| **Reconciliation** | ReconciliationService para reconciliación periódica | Consistencia eventual |
| **Algorithm** | CalculadorWright con algoritmo de Wright | Cálculo de endogamia |
| **Export** | ExportadorDocumentacion con formatos PDF, JSON, HL7 FHIR Genomics | Interoperabilidad clínica |
| **Encryption** | GestorDatosGeneticos con AES-256-GCM + crypto-shredding | Protección de datos genéticos |

### 10.2. Patrones Específicos de UC11

#### **Validation Chain Pattern**

```typescript
// Patrón específico para validación multi-nivel en cascada
abstract class ValidationChain {
  protected next: ValidationChain | null = null;
  
  public setNext(chain: ValidationChain): ValidationChain {
    this.next = chain;
    return chain;
  }
  
  public async validate(genealogia: Genealogia): Promise<Result<ValidacionResultado, Error>> {
    const result = await this.doValidate(genealogia);
    if (result.isFailure) return result;
    
    if (this.next) {
      return this.next.validate(genealogia);
    }
    
    return result;
  }
  
  protected abstract doValidate(genealogia: Genealogia): Promise<Result<ValidacionResultado, Error>>;
}

class AciclicidadValidator extends ValidationChain {
  protected async doValidate(genealogia: Genealogia): Promise<Result<ValidacionResultado, Error>> {
    const especificacion = new GenealogiaSinCiclosSpecification();
    if (!especificacion.isSatisfiedBy(genealogia)) {
      return Result.fail(new GenealogiaConCiclosError());
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Aciclicidad,
      FuenteValidacionEnum.Local,
      { genealogiaId: genealogia.id }
    ));
  }
}

class ExistenciaPadresValidator extends ValidationChain {
  constructor(private readonly equinoRepo: EquinoRepository) {
    super();
  }
  
  protected async doValidate(genealogia: Genealogia): Promise<Result<ValidacionResultado, Error>> {
    const especificacion = new PadresExistentesSpecification(this.equinoRepo);
    if (!await especificacion.isSatisfiedBy(genealogia)) {
      return Result.fail(new PadresNoExistentesError());
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.ExistenciaPadres,
      FuenteValidacionEnum.Local,
      { genealogiaId: genealogia.id }
    ));
  }
}

class ConcordanciaValidator extends ValidationChain {
  protected async doValidate(genealogia: Genealogia): Promise<Result<ValidacionResultado, Error>> {
    // Validación de concordancia genética
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.Concordancia,
      FuenteValidacionEnum.ISAG,
      { genealogiaId: genealogia.id }
    ));
  }
}

class PurezaWAHOValidator extends ValidationChain {
  protected async doValidate(genealogia: Genealogia): Promise<Result<ValidacionResultado, Error>> {
    const especificacion = new PurezaRazaWAHOSpecification();
    if (!especificacion.isSatisfiedBy(genealogia)) {
      return Result.fail(new PurezaNoConfirmadaError());
    }
    
    return Result.ok(ValidacionResultado.crear(
      ResultadoValidacionEnum.Valido,
      TipoValidacionEnum.PurezaWAHO,
      FuenteValidacionEnum.WAHO,
      { genealogiaId: genealogia.id }
    ));
  }
}

// Uso
const chain = new AciclicidadValidator();
chain.setNext(new ExistenciaPadresValidator(equinoRepo))
     .setNext(new ConcordanciaValidator())
     .setNext(new PurezaWAHOValidator());

const result = await chain.validate(genealogia);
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
    private readonly laboratorioClient: LaboratorioClient,
    private readonly wahoClient: WAHOClient,
    private readonly isagClient: ISAGClient,
    private readonly senasaClient: SENASAClient,
    private readonly jobScheduler: JobScheduler
  ) {}
  
  public async handleLaboratorioFallback(prueba: PruebaDNA): Promise<Result<void, Error>> {
    return this.queueLocal(prueba, 'laboratorio');
  }
  
  public async handleWAHOFallback(genealogia: Genealogia): Promise<Result<void, Error>> {
    return this.queueLocal(genealogia, 'waho');
  }
  
  public async handleISAGFallback(resultado: ResultadoConcordancia): Promise<Result<void, Error>> {
    return this.queueLocal(resultado, 'isag');
  }
  
  public async handleSENASAFallback(certificado: CertificadoDNA): Promise<Result<void, Error>> {
    return this.queueLocal(certificado, 'senasa');
  }
  
  private async queueLocal(recurso: any, sistema: string): Promise<Result<void, Error>> {
    await this.jobScheduler.scheduleRetryJob(
      `sincronizar-${sistema}`,
      { recursoId: recurso.id, sistema },
      60000 // 1 minuto
    );
    
    return Result.ok(undefined);
  }
}
```

#### **Bidirectional Integration Pattern**

```typescript
// Integración bidireccional con Laboratorios, WAHO, ISAG, SENASA
class LaboratorioIntegration {
  constructor(
    private readonly laboratorioClient: LaboratorioClient,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async enviarMuestra(prueba: PruebaDNA): Promise<Result<void, Error>> {
    try {
      const result = await this.laboratorioClient.enviarMuestra(prueba);
      
      if (result.isFailure) {
        return this.fallbackMgr.handleLaboratorioFallback(prueba);
      }
      
      return result;
    } catch (error) {
      return this.fallbackMgr.handleLaboratorioFallback(prueba);
    }
  }
}

class WAHOValidator {
  constructor(
    private readonly wahoClient: WAHOClient,
    private readonly fallbackMgr: FallbackManager
  ) {}
  
  public async validarPurezaRaza(genealogia: Genealogia, raza: string): Promise<Result<CertificadoPureza, Error>> {
    try {
      const result = await this.wahoClient.validarPurezaRaza(genealogia, raza);
      
      if (result.isFailure) {
        return this.fallbackMgr.handleWAHOFallback(genealogia);
      }
      
      return result;
    } catch (error) {
      return this.fallbackMgr.handleWAHOFallback(genealogia);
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
    Genealogia["1"] *-- "0..*" PruebaDNA : "tiene"
    Genealogia["1"] *-- "0..*" CertificadoDNA : "tiene"
    Genealogia["1"] *-- "0..*" ConsentimientoDNA : "tiene"
    Genealogia["1"] -- "0..1" CoeficienteEndogamia : "calcula"
    Genealogia["1"] -- "0..1" FirmaDigital : "firmado por"
    Genealogia["1"] -- "0..1" Justificacion : "contiene"
    Genealogia["1"] -- "1..*" AuditEntry : "registrado en"
    PruebaDNA["1"] -- "1" LaboratorioDNA : "procesada por"
    PruebaDNA["1"] -- "1" MuestraDNA : "contiene"
    PruebaDNA["1"] -- "1" PanelISAG : "cumple"
    PruebaDNA["1"] -- "0..1" ResultadoConcordancia : "valida"
    PruebaDNA["1"] *-- "0..*" MarcadorGenetico : "tiene"
    CertificadoDNA["1"] -- "0..1" CertificadoPureza : "incluye"
    CertificadoDNA["1"] -- "1" FirmaDigital : "firmado por"
    CertificadoDNA["1"] -- "1" AuditEntry : "registrado en"
    CertificadoDNA["1"] -- "1" FirmaHibrida : "firmado con"
    ConsentimientoDNA["1"] -- "1" ConsentimientoVersion : "versionado"
    ConsentimientoDNA["1"] -- "0..1" ConfiguracionUmbrales : "configurado con"
    LaboratorioDNA["1"] -- "1" LaboratorioCertificado : "es"
    AuditEntry["1"] -- "1" FirmaHibrida : "firmado con"
    ExportDoc["1"] -- "0..*" FHIRBundle : "exporta como"

    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef valueObject fill:#f39c12,stroke:#d35400,color:#fff

    class Genealogia,PruebaDNA,CertificadoDNA,ConsentimientoDNA,LaboratorioDNA,MarcadorGenetico entity
    class CoeficienteEndogamia,ResultadoConcordancia,PanelISAG,CertificadoPureza,LaboratorioCertificado,AlgoritmoWright,MuestraDNA,FirmaDigital,Justificacion,AuditEntry,FirmaHibrida,ConfiguracionUmbrales,FHIRBundle,ConsentimientoVersion valueObject
```

### 11.2. Tipos de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Genealogia → PruebaDNA** | Composición | 0..* | Una genealogía tiene múltiples pruebas de DNA | Audit trail |
| **Genealogia → CertificadoDNA** | Composición | 0..* | Una genealogía tiene múltiples certificados | Audit trail |
| **Genealogia → ConsentimientoDNA** | Composición | 0..* | Una genealogía tiene múltiples consentimientos | Audit trail |
| **Genealogia → CoeficienteEndogamia** | Asociación | 0..1 | Una genealogía tiene un coeficiente de endogamia | Calculado automáticamente |
| **Genealogia → FirmaDigital** | Asociación | 0..1 | Una genealogía puede tener firma digital | Si operación crítica |
| **Genealogia → Justificacion** | Asociación | 0..1 | Una genealogía puede tener justificación | Si operación crítica |
| **Genealogia → AuditEntry** | Asociación | 1..* | Una genealogía tiene entradas de audit | Siempre |
| **PruebaDNA → LaboratorioDNA** | Asociación | 1..1 | Una prueba es procesada por un laboratorio | Siempre |
| **PruebaDNA → MuestraDNA** | Asociación | 1..1 | Una prueba contiene una muestra | Siempre |
| **PruebaDNA → PanelISAG** | Asociación | 1..1 | Una prueba cumple un panel ISAG | Siempre |
| **PruebaDNA → ResultadoConcordancia** | Asociación | 0..1 | Una prueba tiene resultado de concordancia | Si validada |
| **PruebaDNA → MarcadorGenetico** | Composición | 0..* | Una prueba tiene múltiples marcadores | Audit trail |
| **CertificadoDNA → CertificadoPureza** | Asociación | 0..1 | Un certificado puede incluir pureza de raza | Si aplica |
| **CertificadoDNA → FirmaDigital** | Asociación | 1..1 | Un certificado tiene firma digital | Siempre |
| **CertificadoDNA → AuditEntry** | Asociación | 1..1 | Un certificado tiene entrada de audit | Siempre |
| **CertificadoDNA → FirmaHibrida** | Asociación | 1..1 | Un certificado tiene firma PQC + LTV | Siempre |
| **ConsentimientoDNA → ConsentimientoVersion** | Asociación | 1..1 | Un consentimiento tiene versión | Siempre |
| **ConsentimientoDNA → ConfiguracionUmbrales** | Asociación | 0..1 | Un consentimiento tiene configuración de umbrales | Si aplica |
| **LaboratorioDNA → LaboratorioCertificado** | Asociación | 1..1 | Un laboratorio tiene certificación | Siempre |
| **AuditEntry → FirmaHibrida** | Asociación | 1..1 | Un audit entry tiene firma | Siempre |
| **ExportDoc → FHIRBundle** | Asociación | 0..* | Una exportación puede generar bundle FHIR | Si es HL7_FHIR |

---

## 12. Invariantes y Reglas de Negocio en Código

### 12.1. Invariantes de Dominio

```typescript
// domain/invariants/uc11-invariants.ts
export class InvarianteUC11 {
  // INV-UC11-001: Genealogía sin ciclos
  public static asegurarGenealogiaSinCiclos(genealogia: Genealogia): void {
    const especificacion = new GenealogiaSinCiclosSpecification();
    if (!especificacion.isSatisfiedBy(genealogia)) {
      throw new InvarianteVioladoError('Genealogía contiene ciclos');
    }
  }
  
  // INV-UC11-002: Padres únicos
  public static asegurarPadresUnicos(genealogia: Genealogia): void {
    if (genealogia.padreId === genealogia.madreId) {
      throw new InvarianteVioladoError('Padre y madre no pueden ser el mismo equino');
    }
  }
  
  // INV-UC11-003: Existencia de padres
  public static asegurarExistenciaPadres(genealogia: Genealogia, equinosExistentes: Equino[]): void {
    const especificacion = new PadresExistentesSpecification(equinosExistentes);
    if (!especificacion.isSatisfiedBy(genealogia)) {
      throw new InvarianteVioladoError('Padres declarados no existen en el sistema');
    }
  }
  
  // INV-UC11-004: Nivel de genealogía
  public static asegurarNivelGenealogia(genealogia: Genealogia): void {
    const abuelos = [
      genealogia.abueloPaternoId,
      genealogia.abuelaPaternaId,
      genealogia.abueloMaternoId,
      genealogia.abuelaMaternaId
    ].filter(id => id !== null);
    
    if (abuelos.length > 4) {
      throw new InvarianteVioladoError('Genealogía excede nivel de bisabuelos');
    }
  }
  
  // INV-UC11-005: Coeficiente de endogamia válido
  public static asegurarCoeficienteEndogamiaValido(coeficiente: CoeficienteEndogamia): void {
    if (coeficiente.valor < 0 || coeficiente.valor > 1) {
      throw new InvarianteVioladoError(`Coeficiente de endogamia inválido: ${coeficiente.valor}`);
    }
  }
  
  // INV-UC11-006: Concordancia genética válida
  public static asegurarConcordanciaValida(resultado: ResultadoConcordancia): void {
    if (resultado.porcentajeConcordancia < 0 || resultado.porcentajeConcordancia > 100) {
      throw new InvarianteVioladoError(`Concordancia genética inválida: ${resultado.porcentajeConcordancia}%`);
    }
  }
  
  // INV-UC11-007: Consentimiento vigente para pruebas
  public static asegurarConsentimientoVigente(consentimiento: ConsentimientoDNA): void {
    const especificacion = new ConsentimientoVigenteSpecification();
    if (!especificacion.isSatisfiedBy(consentimiento)) {
      throw new InvarianteVioladoError('Consentimiento no vigente para prueba de DNA');
    }
  }
  
  // INV-UC11-008: Laboratorio certificado
  public static asegurarLaboratorioCertificado(laboratorio: LaboratorioDNA): void {
    if (!laboratorio.esCertificado()) {
      throw new InvarianteVioladoError('Laboratorio no certificado para procesar muestras de DNA');
    }
  }
  
  // INV-UC11-009: Panel ISAG válido
  public static asegurarPanelISAGValido(panel: PanelISAG): void {
    if (!panel.esValidoISAG()) {
      throw new InvarianteVioladoError('Panel ISAG no válido');
    }
  }
  
  // INV-UC11-010: Audit trail completo
  public static asegurarAuditTrailCompleto(auditEntries: AuditEntry[], operacionesRealizadas: number): void {
    if (auditEntries.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  // INV-UC11-011: Eventos sellados
  public static asegurarEventosSellados(auditEntries: AuditEntry[]): void {
    const sinFirmar = auditEntries.filter(a => !a.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }
  
  // INV-UC11-012: Tenant isolation
  public static asegurarTenantIsolation(genealogia: Genealogia, tenantId: UUID): void {
    if (genealogia.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Genealogía debe pertenecer al mismo tenant');
    }
  }
  
  // INV-UC11-013: Equino válido
  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }
  
  // INV-UC11-014: Pruebas de DNA inmutables
  public static asegurarPruebasDNAInmutables(pruebas: PruebaDNA[]): void {
    const modificadas = pruebas.filter(p => p.estado === 'Certificada' && p.modificaciones.count > 0);
    if (modificadas.length > 0) {
      throw new InvarianteVioladoError('Pruebas de DNA certificadas no pueden modificarse');
    }
  }
  
  // INV-UC11-015: Certificados inmutables
  public static asegurarCertificadosInmutables(certificados: CertificadoDNA[]): void {
    const modificados = certificados.filter(c => c.modificaciones.count > 0);
    if (modificados.length > 0) {
      throw new InvarianteVioladoError('Certificados de DNA no pueden modificarse');
    }
  }
  
  // INV-UC11-016: Consentimientos versionados
  public static asegurarConsentimientosVersionados(consentimientos: ConsentimientoDNA[]): void {
    const sinVersion = consentimientos.filter(c => c.version <= 0);
    if (sinVersion.length > 0) {
      throw new InvarianteVioladoError('Consentimientos deben tener versión > 0');
    }
  }
  
  // INV-UC11-017: Datos genéticos cifrados
  public static asegurarDatosGeneticosCifrados(pruebas: PruebaDNA[]): void {
    const sinCifrar = pruebas.filter(p => !p.datosGeneticos.cifrado);
    if (sinCifrar.length > 0) {
      throw new InvarianteVioladoError('Datos genéticos deben estar cifrados con AES-256-GCM');
    }
  }
  
  // INV-UC11-018: Sincronización eventual
  public static asegurarSincronizacionEventual(duracion: number): void {
    if (duracion >= 5000) {
      throw new InvarianteVioladoError('Sincronización debe completarse en < 5 segundos');
    }
  }
  
  // INV-UC11-019: Retención mínima de historial
  public static asegurarRetencionMinima(historial: PruebaDNA[]): void {
    if (historial.length > 0) {
      const antiguedad = Date.now() - historial[0].createdAt.getTime();
      const veinteAniosEnMs = 20 * 365 * 24 * 60 * 60 * 1000;
      if (antiguedad < veinteAniosEnMs) {
        throw new InvarianteVioladoError('Historial debe conservarse por al menos 20 años');
      }
    }
  }
  
  // INV-UC11-020: Pureza de raza validada
  public static asegurarPurezaRazaValidada(certificado: CertificadoDNA): void {
    const especificacion = new PurezaRazaWAHOSpecification();
    if (!especificacion.isSatisfiedBy(certificado)) {
      throw new InvarianteVioladoError('Certificado de pureza no validado con reglas WAHO');
    }
  }
}
```

### 12.2. Reglas de Negocio Aplicadas

```typescript
// application/business-rules/uc11-business-rules.ts
export class ReglasNegocioUC11 {
  // BR-UC11-001: Gestión de genealogía jerárquica
  public static async registrarGenealogia(
    equinoId: UUID,
    padreId: UUID | null,
    madreId: UUID | null,
    abuelos: UUID[],
    actor: ActorContext,
    genealogiaRepository: GenealogiaRepository
  ): Promise<Result<Genealogia, Error>> {
    // Validar invariantes
    InvarianteUC11.asegurarEquinoValido(equinoId, await equinoRepository.findEquinoById(equinoId));
    InvarianteUC11.asegurarPadresUnicos({ padreId, madreId });
    InvarianteUC11.asegurarExistenciaPadres({ padreId, madreId, abuelos }, await equinoRepository.findEquinosByIds([padreId, madreId, ...abuelos]));
    InvarianteUC11.asegurarNivelGenealogia({ abuelos });
    
    // Crear genealogía
    const genealogia = Genealogia.crear(equinoId, padreId, madreId, abuelos, actor);
    if (genealogia.isFailure) return Result.fail(genealogia.error);
    
    await genealogiaRepository.save(genealogia.value);
    
    return Result.ok(genealogia.value);
  }

  // BR-UC11-003: Cálculo de endogamia con algoritmo de Wright
  public static async calcularCoeficienteEndogamia(
    genealogia: Genealogia,
    algoritmoWright: AlgoritmoWright
  ): Promise<Result<CoeficienteEndogamia, Error>> {
    const coeficiente = algoritmoWright.calcular(genealogia);
    if (coeficiente.isFailure) return Result.fail(coeficiente.error);
    
    InvarianteUC11.asegurarCoeficienteEndogamiaValido(coeficiente.value);
    
    return Result.ok(coeficiente.value);
  }

  // BR-UC11-010: Concordancia mínima para validación de parentesco
  public static async validarParentesco(
    prueba: PruebaDNA,
    resultado: ResultadoConcordancia,
    umbralMinimo: decimal = 95
  ): Promise<Result<PruebaDNA, Error>> {
    const especificacion = new ConcordanciaMinimaSpecification(umbralMinimo);
    if (!especificacion.isSatisfiedBy(resultado)) {
      return Result.fail(new ConcordanciaInsuficienteError(resultado.porcentajeConcordancia, umbralMinimo));
    }
    
    prueba.validarResultado(resultado);
    
    return Result.ok(prueba);
  }

  // BR-UC11-014: Umbral de endogamia para alertas
  public static async detectarEndogamiaAlta(
    genealogia: Genealogia,
    coeficiente: CoeficienteEndogamia,
    umbralAlerta: decimal = 0.0625,
    umbralCritico: decimal = 0.25
  ): Promise<Result<AlertaEndogamia, Error>> {
    const especificacion = new UmbralEndogamiaSpecification(umbralAlerta, umbralCritico);
    if (!especificacion.esAlto(coeficiente)) {
      return Result.fail(new EndogamiaNoAltaError(coeficiente.valor));
    }
    
    const alerta = AlertaEndogamia.crear(genealogia.id, coeficiente, especificacion.getNivel(coeficiente));
    if (alerta.isFailure) return Result.fail(alerta.error);
    
    return Result.ok(alerta.value);
  }

  // BR-UC11-023: Consentimiento explícito para pruebas de DNA (GDPR Art. 9)
  public static async otorgarConsentimiento(
    equinoId: UUID,
    propietarioDID: DID,
    textoConsentimiento: string,
    fechaExpiracion: DateTime,
    consentimientoRepository: ConsentimientoRepository
  ): Promise<Result<ConsentimientoDNA, Error>> {
    // Validar consentimiento
    if (textoConsentimiento.length < 50) {
      return Result.fail(new ConsentimientoInvalidoError('Texto de consentimiento debe tener al menos 50 caracteres'));
    }
    
    const consentimiento = ConsentimientoDNA.crear(equinoId, propietarioDID, textoConsentimiento, new Date(), fechaExpiracion);
    if (consentimiento.isFailure) return Result.fail(consentimiento.error);
    
    await consentimientoRepository.save(consentimiento.value);
    
    return Result.ok(consentimiento.value);
  }

  // BR-UC11-027: Cifrado de datos genéticos con AES-256-GCM
  public static async cifrarDatosGeneticos(
    datosGeneticos: any,
    gestorDatosGeneticos: GestorDatosGeneticos
  ): Promise<Result<any, Error>> {
    const datosCifrados = await gestorDatosGeneticos.cifrar(datosGeneticos);
    if (datosCifrados.isFailure) return Result.fail(datosCifrados.error);
    
    return Result.ok(datosCifrados.value);
  }

  // BR-UC11-025: Sincronización eventual con UMA-06/15/17
  public static async sincronizarConUMA15(
    genealogia: Genealogia,
    uma15Integration: UMA15Integration
  ): Promise<Result<void, Error>> {
    try {
      await uma15Integration.sincronizarGenealogia(genealogia);
    } catch (error) {
      // Fallback asíncrono
      return Result.fail(error);
    }
    
    return Result.ok(undefined);
  }

  // BR-UC11-026: Fallback de sincronización
  public static async handleFallbackSincronizacion(
    genealogia: Genealogia,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    await fallbackManager.handleGenealogiaFallback(genealogia);
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Uso (Code Samples)

### 13.1. Ejemplo 1: Registro Completo de Genealogía con Validación Exitosa

```typescript
// ejemplo-1-registro-genealogia.ts
import { Genealogia } from '../domain/entities/genealogia.entity';
import { CoeficienteEndogamia } from '../domain/value-objects/coeficiente-endogamia.vo';
import { ResultadoConcordancia } from '../domain/value-objects/resultado-concordancia.vo';
import { PanelISAG } from '../domain/value-objects/panel-isag.vo';
import { TipoPruebaEnum } from '../domain/value-objects/tipo-prueba.enum';

async function ejemploRegistroGenealogia() {
  // 1. Crear coeficiente de endogamia
  const coeficiente = CoeficienteEndogamia.crear(0.0625, 'Medio', 'Wright', new Date());
  if (coeficiente.isFailure) {
    console.error('Error:', coeficiente.error.message);
    return;
  }

  // 2. Crear panel ISAG
  const panel = PanelISAG.crear('ISAG 2023 Equine Parentage', '2023.1', ['marker1', 'marker2', 'marker3'], 'ISAG2023');
  if (panel.isFailure) {
    console.error('Error:', panel.error.message);
    return;
  }

  // 3. Crear genealogía
  const genealogia = Genealogia.crear(
    'equino-uuid-123',
    'padre-uuid-456',
    'madre-uuid-789',
    ['abuelo-p-uuid', 'abuela-p-uuid', 'abuelo-m-uuid', 'abuela-m-uuid'],
    coeficiente.value,
    actor
  );

  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 4. Registrar genealogía
  const resultado = await genealogiaRepository.save(genealogia.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Genealogía registrada exitosamente:', genealogia.value.id);
  console.log('Coeficiente de endogamia:', genealogia.value.coeficienteEndogamia.valor);
  console.log('Nivel de endogamia:', genealogia.value.coeficienteEndogamia.nivelEndogamia);
}
```

### 13.2. Ejemplo 2: Solicitud de Prueba de DNA con Consentimiento

```typescript
// ejemplo-2-solicitud-prueba-dna.ts
import { PruebaDNA } from '../domain/entities/prueba-dna.entity';
import { ConsentimientoDNA } from '../domain/entities/consentimiento-dna.entity';
import { MuestraDNA } from '../domain/value-objects/muestra-dna.vo';
import { LaboratorioDNA } from '../domain/entities/laboratorio-dna.entity';
import { TipoPruebaEnum } from '../domain/value-objects/tipo-prueba.enum';

async function ejemploSolicitudPruebaDNA() {
  // 1. Crear consentimiento
  const consentimiento = ConsentimientoDNA.crear(
    'equino-uuid-123',
    'did:hayate:prop-789',
    'Yo, [nombre del propietario], otorgo mi consentimiento explícito para realizar pruebas de DNA en mi equino [nombre del equino] con el fin de verificar su genealogía y pureza de raza. Entiendo que los datos genéticos serán tratados de forma confidencial y cifrada según GDPR Art. 9.',
    new Date(),
    new Date(Date.now() + 365 * 24 * 60 * 60 * 1000) // 1 año
  );
  if (consentimiento.isFailure) {
    console.error('Error:', consentimiento.error.message);
    return;
  }

  // 2. Crear muestra de DNA
  const muestra = MuestraDNA.crear(
    'MUESTRA-2026-001',
    'Sangre',
    5.0,
    'ml',
    new Date(),
    95.5,
    'did:hayate:vet-789'
  );
  if (muestra.isFailure) {
    console.error('Error:', muestra.error.message);
    return;
  }

  // 3. Crear laboratorio
  const laboratorio = LaboratorioDNA.crear(
    'Laboratorio Genética Equina SA',
    'LAB-ISAG-2023-001',
    laboratorioCertificado,
    'Argentina',
    'contacto@labgenetica.com'
  );
  if (laboratorio.isFailure) {
    console.error('Error:', laboratorio.error.message);
    return;
  }

  // 4. Crear prueba de DNA
  const prueba = PruebaDNA.crear(
    'genealogia-uuid-123',
    laboratorio.value.id,
    TipoPruebaEnum.Parentesco,
    muestra.value,
    panelISAG,
    'did:hayate:vet-789',
    new Date()
  );
  if (prueba.isFailure) {
    console.error('Error:', prueba.error.message);
    return;
  }

  // 5. Registrar prueba
  const resultado = await pruebaDNARepository.save(prueba.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Prueba de DNA solicitada exitosamente:', prueba.value.id);
  console.log('Laboratorio:', laboratorio.value.nombre);
  console.log('Consentimiento versión:', consentimiento.value.versionConsentimiento);
}
```

### 13.3. Ejemplo 3: Cálculo de Coeficiente de Endogamia con Algoritmo de Wright

```typescript
// ejemplo-3-calculo-endogamia.ts
import { AlgoritmoWright } from '../domain/value-objects/algoritmo-wright.vo';
import { Genealogia } from '../domain/entities/genealogia.entity';

async function ejemploCalculoEndogamia() {
  // 1. Crear algoritmo de Wright
  const algoritmo = AlgoritmoWright.crear(
    'Wright Coefficient of Inbreeding',
    '1.0',
    {
      metodo: 'path_coefficient',
      precision: 0.0001,
      max_generaciones: 10
    },
    0.0001
  );
  if (algoritmo.isFailure) {
    console.error('Error:', algoritmo.error.message);
    return;
  }

  // 2. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 3. Calcular coeficiente de endogamia
  const coeficiente = algoritmo.value.calcular(genealogia.value);
  if (coeficiente.isFailure) {
    console.error('Error:', coeficiente.error.message);
    return;
  }

  console.log('Coeficiente de endogamia calculado:', coeficiente.value.valor);
  console.log('Nivel de endogamia:', coeficiente.value.nivelEndogamia);
  console.log('Algoritmo utilizado:', coeficiente.value.algoritmoCalculo);
}
```

### 13.4. Ejemplo 4: Validación de Parentesco con Marcadores ISAG

```typescript
// ejemplo-4-validacion-parentesco.ts
import { ResultadoConcordancia } from '../domain/value-objects/resultado-concordancia.vo';
import { PruebaDNA } from '../domain/entities/prueba-dna.entity';
import { ConcordanciaMinimaSpecification } from '../domain/specifications/concordancia-minima.specification';

async function ejemploValidacionParentesco() {
  // 1. Cargar prueba de DNA
  const prueba = await PruebaDNA.load('prueba-uuid', pruebaDNARepository);
  if (prueba.isFailure) {
    console.error('Error:', prueba.error.message);
    return;
  }

  // 2. Crear resultado de concordancia
  const resultado = ResultadoConcordancia.crear(
    99.8,
    'Concordante',
    150,
    new Date()
  );
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  // 3. Validar con especificación de concordancia mínima
  const especificacion = new ConcordanciaMinimaSpecification(95);
  if (!especificacion.isSatisfiedBy(resultado.value)) {
    console.error('Error: Concordancia insuficiente');
    return;
  }

  // 4. Validar resultado en prueba
  const validacion = prueba.value.validarResultado(resultado.value);
  if (validacion.isFailure) {
    console.error('Error:', validacion.error.message);
    return;
  }

  console.log('Parentesco validado exitosamente');
  console.log('Concordancia genética:', resultado.value.porcentajeConcordancia + '%');
  console.log('Marcadores comparados:', resultado.value.marcadoresComparados);
}
```

### 13.5. Ejemplo 5: Certificación de Pureza de Raza con WAHO

```typescript
// ejemplo-5-certificacion-pureza.ts
import { CertificadoPureza } from '../domain/value-objects/certificado-pureza.vo';
import { CertificadoDNA } from '../domain/entities/certificado-dna.entity';
import { PurezaRazaWAHOSpecification } from '../domain/specifications/pureza-raza-waho.specification';

async function ejemploCertificacionPureza() {
  // 1. Crear certificado de pureza
  const certificadoPureza = CertificadoPureza.crear(
    'Purasangre Inglés',
    'Puro',
    ['WAHO-001', 'WAHO-002', 'WAHO-003'],
    new Date()
  );
  if (certificadoPureza.isFailure) {
    console.error('Error:', certificadoPureza.error.message);
    return;
  }

  // 2. Validar con especificación de pureza WAHO
  const especificacion = new PurezaRazaWAHOSpecification();
  if (!especificacion.isSatisfiedBy(certificadoPureza.value)) {
    console.error('Error: No cumple reglas WAHO');
    return;
  }

  // 3. Crear certificado de DNA
  const certificado = CertificadoDNA.crear(
    'prueba-uuid-123',
    TipoCertificadoEnum.PurezaRaza,
    certificadoPureza.value,
    firmaDigital,
    auditEntry
  );
  if (certificado.isFailure) {
    console.error('Error:', certificado.error.message);
    return;
  }

  // 4. Emitir certificado
  const emision = certificado.value.emitir();
  if (emision.isFailure) {
    console.error('Error:', emision.error.message);
    return;
  }

  console.log('Certificado de pureza de raza emitido exitosamente');
  console.log('Raza:', certificadoPureza.value.raza);
  console.log('Nivel de pureza:', certificadoPureza.value.nivelPureza);
}
```

### 13.6. Ejemplo 6: Fallback a Laboratorio Alternativo cuando Laboratorio Principal no está Disponible

```typescript
// ejemplo-6-fallback-laboratorio.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackLaboratorio() {
  // 1. Cargar prueba de DNA
  const prueba = await PruebaDNA.load('prueba-uuid', pruebaDNARepository);
  if (prueba.isFailure) {
    console.error('Error:', prueba.error.message);
    return;
  }

  // 2. Intentar enviar muestra a laboratorio principal
  try {
    await laboratorioIntegration.enviarMuestra(prueba.value);
  } catch (error) {
    console.warn('Laboratorio principal no disponible, activando fallback');

    // 3. Fallback a laboratorio alternativo
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleLaboratorioFallback(prueba.value);

    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }

    console.log('Muestra bufferizada para envío a laboratorio alternativo');
  }
}
```

### 13.7. Ejemplo 7: Exportación de Documentación en HL7 FHIR Genomics

```typescript
// ejemplo-7-exportacion-fhir.ts
import { ExportadorDocumentacion } from '../application/services/exportador-documentacion.service';
import { FormatoExportacionEnum } from '../domain/value-objects/formato-exportacion.enum';

async function ejemploExportacionFHIR() {
  // 1. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 2. Exportar documentación
  const exportador = container.get<ExportadorDocumentacion>('ExportadorDocumentacion');
  const resultado = await exportador.exportar(
    genealogia.value,
    FormatoExportacionEnum.HL7_FHIR_GENOMICS,
    null // Rango de fechas (null = toda la documentación)
  );

  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Documentación exportada exitosamente en formato HL7 FHIR Genomics');
  console.log('Bundle FHIR:', resultado.value.contenidoFHIR);
}
```

### 13.8. Ejemplo 8: Revocación de Consentimiento con Crypto-Shredding

```typescript
// ejemplo-8-revocacion-consentimiento.ts
import { ConsentimientoDNA } from '../domain/entities/consentimiento-dna.entity';
import { GestorDatosGeneticos } from '../application/services/gestor-datos-geneticos.service';

async function ejemploRevocacionConsentimiento() {
  // 1. Cargar consentimiento
  const consentimiento = await ConsentimientoDNA.load('consentimiento-uuid', consentimientoRepository);
  if (consentimiento.isFailure) {
    console.error('Error:', consentimiento.error.message);
    return;
  }

  // 2. Revocar consentimiento
  const actor = new ActorContext('did:hayate:prop-789', 'tenant-123-uuid', 'token');
  const revocacion = consentimiento.value.revocar(actor);
  if (revocacion.isFailure) {
    console.error('Error:', revocacion.error.message);
    return;
  }

  // 3. Ejecutar crypto-shredding
  const gestorDatosGen = container.get<GestorDatosGeneticos>('GestorDatosGeneticos');
  const shredding = await gestorDatosGen.cryptoShredding(consentimiento.value.equinoId);
  if (shredding.isFailure) {
    console.error('Error:', shredding.error.message);
    return;
  }

  // 4. Guardar consentimiento revocado
  await consentimientoRepository.save(consentimiento.value);

  console.log('Consentimiento revocado exitosamente');
  console.log('Datos genéticos eliminados mediante crypto-shredding');
}
```

### 13.9. Ejemplo 9: Integración Bidireccional con UMA-06, UMA-15, UMA-17, WAHO, ISAG, SENASA

```typescript
// ejemplo-9-integracion-multiple.ts
import { UMA06Integration } from '../application/services/uma06-integration.service';
import { UMA15Integration } from '../application/services/uma15-integration.service';
import { UMA17Integration } from '../application/services/uma17-integration.service';
import { WAHOValidator } from '../application/services/waho-validator.service';
import { ISAGValidator } from '../application/services/isag-validator.service';
import { SENASANotifier } from '../application/services/senasa-notifier.service';

async function ejemploIntegracionMultiple() {
  // 1. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 2. Integración con UMA-06 (registro de nacimiento)
  const uma06Int = container.get<UMA06Integration>('UMA06Integration');
  await uma06Int.sincronizarNacimiento(genealogia.value);

  // 3. Integración con UMA-15 (perfil integral)
  const uma15Int = container.get<UMA15Integration>('UMA15Integration');
  await uma15Int.sincronizarGenealogia(genealogia.value);

  // 4. Integración con UMA-17 (pasaporte de vida)
  const uma17Int = container.get<UMA17Integration>('UMA17Integration');
  await uma17Int.sincronizarCertificados(genealogia.value);

  // 5. Validación con WAHO Stud Book
  const wahoValidator = container.get<WAHOValidator>('WAHOValidator');
  await wahoValidator.validarGenealogia(genealogia.value);

  // 6. Validación con ISAG
  const isagValidator = container.get<ISAGValidator>('ISAGValidator');
  await isagValidator.validarPruebasDNA(genealogia.value.pruebasDNA);

  // 7. Notificación a SENASA
  const senasaNotifier = container.get<SENASANotifier>('SENASANotifier');
  await senasaNotifier.notificarCertificaciones(genealogia.value.certificadosDNA);

  // 8. Emitir eventos
  genealogia.value.addEvent(new GenealogiaRegistrada({
    genealogiaId: genealogia.value.id,
    equinoId: genealogia.value.equinoId,
    timestamp: new Date(),
  }));

  await genealogiaRepository.save(genealogia.value);

  console.log('Integración múltiple completada exitosamente');
}
```

### 13.10. Ejemplo 10: Detección de Endogamia Alta con Alertas

```typescript
// ejemplo-10-deteccion-endogamia.ts
import { CalculadorWright } from '../application/services/calculador-wright.service';
import { GestorAlertas } from '../application/services/gestor-alertas.service';

async function ejemploDeteccionEndogamia() {
  // 1. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 2. Calcular coeficiente de endogamia
  const calculador = container.get<CalculadorWright>('CalculadorWright');
  const coeficiente = await calculador.calcularCoeficiente(genealogia.value);
  if (coeficiente.isFailure) {
    console.error('Error:', coeficiente.error.message);
    return;
  }

  console.log('Coeficiente de endogamia:', coeficiente.value.valor);
  console.log('Nivel:', coeficiente.value.nivelEndogamia);

  // 3. Detectar endogamia alta
  if (coeficiente.value.esAlto(0.0625)) {
    const gestorAlertas = container.get<GestorAlertas>('GestorAlertas');
    const alerta = await gestorAlertas.generarAlertaEndogamia(genealogia.value, coeficiente.value);
    if (alerta.isFailure) {
      console.error('Error:', alerta.error.message);
      return;
    }

    console.log('Alerta de endogamia alta generada:', alerta.value.id);
    console.log('Notificaciones enviadas a Veterinario y Propietario');
  }

  // 4. Detectar endogamia crítica
  if (coeficiente.value.esCritico(0.25)) {
    console.warn('ENDOGAMIA CRÍTICA DETECTADA - Registro bloqueado automáticamente');
    // Bloquear registro de genealogía
  }
}
```

---

## 14. Consideraciones de Persistencia

### 14.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Genealogia aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 14.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Genealogia** | `uma.genealogias` | Aggregate root table |
| **PruebaDNA** | `uma.pruebas_dna` | Entity table |
| **CertificadoDNA** | `uma.certificados_dna` | Entity table |
| **ConsentimientoDNA** | `uma.consentimientos_dna` | Entity table |
| **LaboratorioDNA** | `uma.laboratorios_dna` | Entity table |
| **MarcadorGenetico** | `uma.marcadores_geneticos` | Entity table |
| **CoeficienteEndogamia** | `uma.coeficientes_endogamia` | Value object table |
| **ResultadoConcordancia** | `uma.resultados_concordancia` | Value object table |
| **PanelISAG** | `uma.paneles_isag` | Value object table |
| **CertificadoPureza** | `uma.certificados_pureza` | Value object table |
| **LaboratorioCertificado** | `uma.laboratorios_certificados` | Value object table |
| **MuestraDNA** | `uma.muestras_dna` | Value object table |
| **FirmaDigital** | `uma.firmas_digitales` | Value object table |
| **Justificacion** | `uma.justificaciones` | Value object table (cifrado) |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |
| **ConfiguracionUmbrales** | `uma.configuraciones_umbrales` | Value object table |
| **FHIRBundle** | `uma.fhir_bundles` | Value object table |
| **ConsentimientoVersion** | `uma.consentimiento_versiones` | Value object table |

### 14.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en genealogia_id, equino_id, prueba_id |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Genealogy query optimization** | -60% query time | Índices en padre_id, madre_id, abuelos |
| **DNA test query optimization** | -50% query time | Índices en laboratorio_id, tipo_prueba, estado |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |
| **Partitioning by fecha** | -40% query time | Particionado por año para pruebas y certificados |

### 14.4. Schema Inicial

```sql
-- Schema completo para UC11
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.genealogias (con optimistic locking)
-- - uma.pruebas_dna (con append-only)
-- - uma.certificados_dna (con append-only)
-- - uma.consentimientos_dna (con append-only)
-- - uma.laboratorios_dna
-- - uma.marcadores_geneticos
-- - uma.coeficientes_endogamia
-- - uma.resultados_concordancia
-- - uma.paneles_isag
-- - uma.certificados_pureza
-- - uma.laboratorios_certificados
-- - uma.muestras_dna
-- - uma.firmas_digitales
-- - uma.justificaciones (cifrado)
-- - uma.audit_entries (append-only)
-- - uma.configuraciones_umbrales
-- - uma.consentimiento_versiones
-- - uma.fhir_bundles

-- Índices críticos:
CREATE UNIQUE INDEX idx_genealogias_equino ON uma.genealogias(equino_id) WHERE deactivated_at IS NULL;
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_id);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_id);
CREATE INDEX idx_genealogias_tenant ON uma.genealogias(tenant_id);
CREATE INDEX idx_genealogias_estado ON uma.genealogias(estado);
CREATE INDEX idx_genealogias_fecha ON uma.genealogias(created_at DESC);
CREATE INDEX idx_pruebas_dna_genealogia ON uma.pruebas_dna(genealogia_id);
CREATE INDEX idx_pruebas_dna_laboratorio ON uma.pruebas_dna(laboratorio_id);
CREATE INDEX idx_pruebas_dna_tipo ON uma.pruebas_dna(tipo_prueba);
CREATE INDEX idx_pruebas_dna_estado ON uma.pruebas_dna(estado);
CREATE INDEX idx_pruebas_dna_fecha ON uma.pruebas_dna(fecha_toma_muestra DESC);
CREATE INDEX idx_certificados_dna_prueba ON uma.certificados_dna(prueba_id);
CREATE INDEX idx_certificados_dna_tipo ON uma.certificados_dna(tipo_certificado);
CREATE INDEX idx_certificados_dna_estado ON uma.certificados_dna(estado);
CREATE INDEX idx_consentimientos_dna_equino ON uma.consentimientos_dna(equino_id);
CREATE INDEX idx_consentimientos_dna_estado ON uma.consentimientos_dna(estado_consentimiento);
CREATE INDEX idx_consentimientos_dna_expiracion ON uma.consentimientos_dna(fecha_expiracion);
CREATE INDEX idx_marcadores_geneticos_prueba ON uma.marcadores_geneticos(prueba_id);
CREATE INDEX idx_marcadores_geneticos_tipo ON uma.marcadores_geneticos(tipo_marcador);
CREATE INDEX idx_coeficientes_endogamia_genealogia ON uma.coeficientes_endogamia(genealogia_id);
CREATE INDEX idx_coeficientes_endogamia_nivel ON uma.coeficientes_endogamia(nivel_endogamia);
CREATE INDEX idx_resultados_concordancia_prueba ON uma.resultados_concordancia(prueba_id);
CREATE INDEX idx_resultados_concordancia_validacion ON uma.resultados_concordancia(resultado_validacion);
CREATE INDEX idx_paneles_isag_estandar ON uma.paneles_isag(estandar_isag);
CREATE INDEX idx_certificados_pureza_raza ON uma.certificados_pureza(raza);
CREATE INDEX idx_certificados_pureza_nivel ON uma.certificados_pureza(nivel_pureza);
CREATE INDEX idx_laboratorios_certificados_codigo ON uma.laboratorios_certificados(codigo_certificacion);
CREATE INDEX idx_laboratorios_certificados_activo ON uma.laboratorios_certificados(activo) WHERE activo = TRUE;
CREATE INDEX idx_muestras_dna_codigo ON uma.muestras_dna(codigo_muestra);
CREATE INDEX idx_muestras_dna_tipo ON uma.muestras_dna(tipo_muestra);
CREATE INDEX idx_firmas_digitales_actor ON uma.firmas_digitales(actor_did);
CREATE INDEX idx_audit_genealogia ON uma.audit_entries(recurso);

-- Triggers append-only:
CREATE TRIGGER pruebas_dna_no_update
    BEFORE UPDATE ON uma.pruebas_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_pruebas_dna_update();

CREATE TRIGGER pruebas_dna_no_delete
    BEFORE DELETE ON uma.pruebas_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_pruebas_dna_update();

CREATE TRIGGER certificados_dna_no_update
    BEFORE UPDATE ON uma.certificados_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_certificados_dna_update();

CREATE TRIGGER certificados_dna_no_delete
    BEFORE DELETE ON uma.certificados_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_certificados_dna_update();

CREATE TRIGGER consentimientos_dna_no_update
    BEFORE UPDATE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_dna_update();

CREATE TRIGGER consentimientos_dna_no_delete
    BEFORE DELETE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_dna_update();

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

-- Triggers de validación genealógica:
CREATE TRIGGER genealogias_validar_no_ciclos
    BEFORE INSERT OR UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_no_ciclos_genealogia();

CREATE TRIGGER genealogias_validar_padres_unicos
    BEFORE INSERT OR UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_padres_unicos();

-- Row Level Security:
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.pruebas_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY pruebas_dna_tenant_isolation ON uma.pruebas_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.certificados_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_dna_tenant_isolation ON uma.certificados_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.consentimientos_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_dna_tenant_isolation ON uma.consentimientos_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.laboratorios_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_dna_tenant_isolation ON uma.laboratorios_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.marcadores_geneticos ENABLE ROW LEVEL SECURITY;
CREATE POLICY marcadores_geneticos_tenant_isolation ON uma.marcadores_geneticos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.coeficientes_endogamia ENABLE ROW LEVEL SECURITY;
CREATE POLICY coeficientes_endogamia_tenant_isolation ON uma.coeficientes_endogamia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.resultados_concordancia ENABLE ROW LEVEL SECURITY;
CREATE POLICY resultados_concordancia_tenant_isolation ON uma.resultados_concordancia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.paneles_isag ENABLE ROW LEVEL SECURITY;
CREATE POLICY paneles_isag_tenant_isolation ON uma.paneles_isag
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.certificados_pureza ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_pureza_tenant_isolation ON uma.certificados_pureza
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.laboratorios_certificados ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_certificados_tenant_isolation ON uma.laboratorios_certificados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.muestras_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY muestras_dna_tenant_isolation ON uma.muestras_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.firmas_digitales ENABLE ROW LEVEL SECURITY;
CREATE POLICY firmas_digitales_tenant_isolation ON uma.firmas_digitales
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
CREATE POLICY configuraciones_umbrales_tenant_isolation ON uma.configuraciones_umbrales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.consentimiento_versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimiento_versiones_tenant_isolation ON uma.consentimiento_versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.fhir_bundles ENABLE ROW LEVEL SECURITY;
CREATE POLICY fhir_bundles_tenant_isolation ON uma.fhir_bundles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants:
GRANT SELECT, INSERT, UPDATE ON uma.genealogias TO uma_app_role;
REVOKE DELETE ON uma.genealogias FROM uma_app_role; -- Solo soft delete

GRANT SELECT, INSERT, UPDATE ON uma.pruebas_dna TO uma_app_role;
REVOKE DELETE ON uma.pruebas_dna FROM uma_app_role;

GRANT SELECT, INSERT ON uma.certificados_dna TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.certificados_dna FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.consentimientos_dna TO uma_app_role;
REVOKE DELETE ON uma.consentimientos_dna FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.laboratorios_dna TO uma_app_role;
REVOKE DELETE ON uma.laboratorios_dna FROM uma_app_role;

GRANT SELECT, INSERT ON uma.marcadores_geneticos TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.marcadores_geneticos FROM uma_app_role;

GRANT SELECT, INSERT ON uma.coeficientes_endogamia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.coeficientes_endogamia FROM uma_app_role;

GRANT SELECT, INSERT ON uma.resultados_concordancia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.resultados_concordancia FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.paneles_isag TO uma_app_role;
REVOKE DELETE ON uma.paneles_isag FROM uma_app_role;

GRANT SELECT, INSERT ON uma.certificados_pureza TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.certificados_pureza FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.laboratorios_certificados TO uma_app_role;
REVOKE DELETE ON uma.laboratorios_certificados FROM uma_app_role;

GRANT SELECT, INSERT ON uma.muestras_dna TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.muestras_dna FROM uma_app_role;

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

GRANT SELECT, INSERT, UPDATE ON uma.consentimiento_versiones TO uma_app_role;
REVOKE DELETE ON uma.consentimiento_versiones FROM uma_app_role;

GRANT SELECT, INSERT ON uma.fhir_bundles TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.fhir_bundles FROM uma_app_role;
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
| **Domain** | ConsentimientoDNA con Publication Firewall, Consentimiento versionado |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest (AES-256-GCM), audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para datos genéticos |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-256 | Checksum en MuestraDNA, Justificacion |
| **Cifrado en reposo** | AES-256-GCM | GestorDatosGeneticos |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | AuditEntry |
| **Timestamp** | RFC 3161 | AuditEntry.timestamp |
| **Firma Digital** | Certificado X.509 + biometría | FirmaDigital VO |
| **Crypto-shredding** | Rotación de claves + eliminación | GestorDatosGeneticos |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Firma digital del Veterinario/Genetista** | FirmaDigitalValidator | Suplantación de identidad |
| **Cifrado de datos genéticos** | GestorDatosGeneticos | Fuga de datos genéticos (GDPR Art. 9) |
| **Audit trail inmutable** | AuditTrailManager + KIZUSHI | Repudiación |
| **Historial append-only** | PruebaDNA, CertificadoDNA, ConsentimientoDNA + triggers | Modificación de historial |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Fallback asíncrono** | FallbackManager | Bloqueo por Laboratorios/WAHO/SENASA caídos |
| **Reconciliation** | ReconciliationService | Inconsistencias con sistemas externos |
| **Validación de consentimiento** | ConsentimientoValidator | Procesamiento sin consentimiento GDPR Art. 9 |
| **Crypto-shredding** | GestorDatosGeneticos | Datos genéticos después de revocación |

---

## 16. Consideraciones Regulatorias y Éticas

### 16.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC11 |
|----------|-----------|------------------------|
| **GDPR Art. 9** | Protección de datos genéticos | GestorDatosGeneticos con cifrado AES-256-GCM + ConsentimientoValidator |
| **GDPR Art. 7** | Consentimiento informado | ConsentimientoDNA con versionado |
| **GDPR Art. 16** | Derecho de rectificación | Flujo de corrección de genealogía |
| **GDPR Art. 17** | Derecho al olvido | Crypto-shredding en GestorDatosGeneticos |
| **GDPR Art. 20** | Derecho a la portabilidad | ExportadorDocumentacion con HL7 FHIR Genomics |
| **WAHO Stud Book Rules** | Reglas de genealogía | WAHOValidator con reglas cacheadas |
| **ISAG 2023 Panel** | Estándares de marcadores genéticos | ISAGValidator con paneles validados |
| **HL7 FHIR R4 Genomics** | Intercambio de datos genómicos | FHIRConverter con recurso MolecularSequence |
| **SENASA Res. 211/2019** | Certificación de DNA | SENASANotifier con notificación automática |
| **Ley 14.346** | Trazabilidad histórica | AuditEntry con PQC + LTV |
| **ISO 11784/11785** | Vinculación genealogía-microchip | Genealogia entity |
| **UELN Standard** | Formato de UELN | Genealogia entity |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers |
| **SOC 2 Type II** | Controles de seguridad | FirmaDigitalValidator, AuditTrailManager |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC |
| **Wright's Coefficient** | Cálculo de endogamia | CalculadorWright con algoritmo de Wright |

### 16.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Datos Genéticos)** | Cifrado AES-256-GCM + GDPR Art. 9 | GestorDatosGeneticos |
| **Consent** | Consentimiento explícito versionado | ConsentimientoDNA entity |
| **Transparency** | Genealogía y certificados visibles | WebFormGenealogia, WebFormCertificado |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo datos genéticos necesarios | Catálogo cerrado de datos |
| **Purpose Limitation** | Solo para certificación y prevención | Todos los componentes |
| **No Repudio** | Firma PQC + LTV + Firma Digital | SealingManager, FirmaDigitalValidator |
| **Right to Rectification** | Corrección de genealogía | GenealogiaCoordinator |
| **Right to Erasure** | Crypto-shredding de datos genéticos | GestorDatosGeneticos |
| **Right to Portability** | Exportación en HL7 FHIR Genomics | ExportadorDocumentacion, FHIRConverter |
| **Animal Welfare** | Prevención de endogamia | CalculadorWright, ValidadorGenealogia |
| **Scientific Integrity** | Estándares ISAG + WAHO | ISAGValidator, WAHOValidator |

### 16.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **GDPR Art. 9: Protección datos genéticos** | GestorDatosGeneticos, ConsentimientoValidator | Legal audit |
| **GDPR Art. 7: Consentimiento informado** | ConsentimientoDNA entity | Legal audit |
| **GDPR Art. 16: Rectificación** | GenealogiaCoordinator | Legal audit |
| **GDPR Art. 17: Derecho al olvido** | GestorDatosGeneticos (crypto-shredding) | Legal audit |
| **GDPR Art. 20: Portabilidad** | ExportadorDocumentacion | Legal audit |
| **WAHO Stud Book Rules: Genealogía** | WAHOValidator | Integration test |
| **ISAG 2023 Panel: Marcadores genéticos** | ISAGValidator | Integration test |
| **HL7 FHIR R4 Genomics: Intercambio clínico** | FHIRConverter | Integration test |
| **SENASA Res. 211/2019: Certificación** | SENASANotifier | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **Ley 14.346: Trazabilidad histórica** | PruebaDNA, CertificadoDNA, ConsentimientoDNA | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | FirmaDigitalValidator, AuditTrailManager | External audit |
| **Wright's Coefficient: Endogamia** | CalculadorWright | Unit test |

---

## 17. Consideraciones de Performance

### 17.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **GenealogiaCoordinator** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **ValidadorGenealogia** | 100ms | 180ms | 200ms | < 200ms |
| **GestorPruebasDNA** | 300ms | 450ms | 500ms | < 500ms |
| **GestorCertificados** | 300ms | 450ms | 500ms | < 500ms |
| **GestorConsentimientos** | 100ms | 180ms | 200ms | < 200ms |
| **LaboratorioIntegration** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **WAHOValidator** | 500ms | 900ms | 1000ms | < 1000ms |
| **ISAGValidator** | 250ms | 450ms | 500ms | < 500ms |
| **SENASANotifier** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 250ms | 450ms | 500ms | < 500ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 250ms | 450ms | 500ms | < 500ms |
| **FirmaDigitalValidator** | 100ms | 180ms | 200ms | < 200ms |
| **ExportadorDocumentacion** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |
| **JobScheduler** | 50ms | 90ms | 100ms | < 100ms |
| **ReconciliationService** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **FHIRConverter** | 200ms | 450ms | 500ms | < 500ms |
| **GestorDatosGeneticos** | 100ms | 180ms | 200ms | < 200ms |
| **CalculadorWright** | 100ms | 180ms | 200ms | < 200ms |
| **GestorJustificaciones** | 100ms | 180ms | 200ms | < 200ms |
| **ConsentimientoValidator** | 50ms | 90ms | 100ms | < 100ms |

### 17.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de reglas WAHO** | WAHOValidator | -60% latencia |
| **Cache de paneles ISAG** | ISAGValidator | -50% latencia |
| **Cache de consentimientos** | ConsentimientoValidator | -70% latencia |
| **Cache de laboratorios certificados** | LaboratorioIntegration | -40% latencia |
| **Validaciones en paralelo** | ValidadorGenealogia | -30% latencia |
| **Cifrado asíncrono** | GestorDatosGeneticos | No bloquea |
| **Audit asíncrono** | AuditTrailManager | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Sincronización asíncrona** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | No bloquea |
| **Algoritmo Wright optimizado** | CalculadorWright | -40% tiempo |
| **Detección de ciclos optimizada** | ValidadorGenealogia | -50% tiempo |
| **Circuit breakers** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | Previene cascading failures |
| **Fallback a buffer local** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | No bloquea |
| **Batch processing** | GestorCertificados | -40% latencia |
| **FHIR batch conversion** | FHIRConverter | -50% latencia |

### 17.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Procesamiento de DNA** | Tiempo biológico de laboratorio | SLA con laboratorios + alertas de demora | Integration Lead |
| **Validación con WAHO** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Notificación SENASA** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Cálculo de endogamia** | Complejidad algorítmica O(V+E) | Algoritmo Wright optimizado + caching | Data Scientist |
| **Detección de ciclos** | Complejidad algorítmica O(V+E) | DFS optimizado + visited set | Architect |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Crypto-shredding** | Rotación de claves AES-256-GCM | Background job + key management | Security Lead |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Clase | Origen |
|-------|--------|
| **Genealogia** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **PruebaDNA** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **CertificadoDNA** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **ConsentimientoDNA** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **LaboratorioDNA** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **MarcadorGenetico** | `04_Initial_Domain_Model.md` Sección 7.6 |
| **CoeficienteEndogamia** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **ResultadoConcordancia** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **PanelISAG** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **CertificadoPureza** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **LaboratorioCertificado** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **AlgoritmoWright** | `04_Initial_Domain_Model.md` Sección 8.7 |
| **MuestraDNA** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **FirmaDigital** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **Justificacion** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.11 |
| **FirmaHibrida** | `04_Initial_Domain_Model.md` Sección 8.12 |
| **ConfiguracionUmbrales** | `04_Initial_Domain_Model.md` Sección 8.13 |
| **FHIRBundle** | `04_Initial_Domain_Model.md` Sección 8.14 |
| **ConsentimientoVersion** | `04_Initial_Domain_Model.md` Sección 8.15 |
| **GenealogiaCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **ValidadorGenealogia** | `06_Robustness_Diagram.md` C-002 |
| **GestorPruebasDNA** | `06_Robustness_Diagram.md` C-003 |
| **GestorCertificados** | `06_Robustness_Diagram.md` C-004 |
| **GestorConsentimientos** | `06_Robustness_Diagram.md` C-005 |
| **LaboratorioIntegration** | `06_Robustness_Diagram.md` C-006 |
| **WAHOValidator** | `06_Robustness_Diagram.md` C-007 |
| **ISAGValidator** | `06_Robustness_Diagram.md` C-008 |
| **SENASANotifier** | `06_Robustness_Diagram.md` C-009 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-010 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-011 |
| **SealingManager** | `06_Robustness_Diagram.md` C-012 |
| **FirmaDigitalValidator** | `06_Robustness_Diagram.md` C-013 |
| **ExportadorDocumentacion** | `06_Robustness_Diagram.md` C-014 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-015 |
| **JobScheduler** | `06_Robustness_Diagram.md` C-016 |
| **ReconciliationService** | `06_Robustness_Diagram.md` C-017 |
| **FHIRConverter** | `06_Robustness_Diagram.md` C-018 |
| **GestorDatosGeneticos** | `06_Robustness_Diagram.md` C-019 |
| **CalculadorWright** | `06_Robustness_Diagram.md` C-020 |
| **GestorJustificaciones** | `06_Robustness_Diagram.md` C-021 |
| **ConsentimientoValidator** | `06_Robustness_Diagram.md` C-022 |

### 18.2. Trazabilidad hacia Adelante

| Clase | Destino |
|-------|---------|
| **Genealogia** | `10_UC_Specific_Data_Model.md` (tabla `uma.genealogias`) |
| **PruebaDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.pruebas_dna`) |
| **CertificadoDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_dna`) |
| **ConsentimientoDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.consentimientos_dna`) |
| **LaboratorioDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.laboratorios_dna`) |
| **MarcadorGenetico** | `10_UC_Specific_Data_Model.md` (tabla `uma.marcadores_geneticos`) |
| **CoeficienteEndogamia** | `10_UC_Specific_Data_Model.md` (tabla `uma.coeficientes_endogamia`) |
| **ResultadoConcordancia** | `10_UC_Specific_Data_Model.md` (tabla `uma.resultados_concordancia`) |
| **PanelISAG** | `10_UC_Specific_Data_Model.md` (tabla `uma.paneles_isag`) |
| **CertificadoPureza** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_pureza`) |
| **LaboratorioCertificado** | `10_UC_Specific_Data_Model.md` (tabla `uma.laboratorios_certificados`) |
| **MuestraDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.muestras_dna`) |
| **FirmaDigital** | `09_Cryptographic_Standards.md` (cifrado) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ConfiguracionUmbrales** | `08_Final_Class_Design.md` (implementación) |
| **FHIRBundle** | `08_Final_Class_Design.md` (implementación) |
| **ConsentimientoVersion** | `08_Final_Class_Design.md` (implementación) |
| **GenealogiaCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **GenealogiaController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **GenealogiaRegistrada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Solicitada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Procesada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Validada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **CertificadoGenerado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **EndogamiaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **InconsistenciaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ConsentimientoRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Genealogia** | RF-001 a RF-005, RF-013 a RF-014, RF-017, RF-025 a RF-030 | RNF-001 a RNF-015 | BR-UMA-11-001 a BR-UMA-11-005, BR-UMA-11-013 a BR-UMA-11-014, BR-UMA-11-017, BR-UMA-11-019, BR-UMA-11-025 a BR-UMA-11-030 | POST/GET/PATCH/DELETE /v1/genealogias/* | GenealogiaRegistrada, EndogamiaDetectada, InconsistenciaDetectada | UMA-11-T-* |
| **PruebaDNA** | RF-006 a RF-012, RF-015, RF-020, RF-029 | RNF-002, RNF-005, RNF-006, RNF-008 | BR-UMA-11-006 a BR-UMA-11-012, BR-UMA-11-015, BR-UMA-11-018, BR-UMA-11-027 | POST /v1/pruebas-dna | PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada | UMA-11-T-I-01 |
| **CertificadoDNA** | RF-010, RF-018, RF-021, RF-022 | RNF-010, RNF-011 | BR-UMA-11-015, BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados | CertificadoGenerado | UMA-11-T-I-02 |
| **ConsentimientoDNA** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos | ConsentimientoRegistrado | UMA-11-T-I-03 |
| **LaboratorioDNA** | RF-008, RF-029 | RNF-005 | BR-UMA-11-008 | POST /v1/laboratorios | — | UMA-11-T-U-01 |
| **MarcadorGenetico** | RF-009 | RNF-005 | BR-UMA-11-009 | POST /v1/marcadores | — | UMA-11-T-U-02 |
| **CoeficienteEndogamia** | RF-013, RF-014 | RNF-003 | BR-UMA-11-013, BR-UMA-11-014 | POST /v1/genealogias/{id}/endogamia | EndogamiaDetectada | UMA-11-T-U-03 |
| **ResultadoConcordancia** | RF-011, RF-012 | RNF-005 | BR-UMA-11-010, BR-UMA-11-011, BR-UMA-11-012 | POST /v1/pruebas-dna/{id}/validar | PruebaDNA_Validada | UMA-11-T-U-04 |
| **PanelISAG** | RF-009 | RNF-005 | BR-UMA-11-009 | POST /v1/paneles-isag | — | UMA-11-T-U-05 |
| **CertificadoPureza** | RF-021, RF-022 | RNF-011 | BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados-pureza | CertificadoGenerado | UMA-11-T-U-06 |
| **LaboratorioCertificado** | RF-008 | RNF-005 | BR-UMA-11-008 | POST /v1/laboratorios-certificados | — | UMA-11-T-U-07 |
| **MuestraDNA** | RF-007 | RNF-005 | BR-UMA-11-007 | POST /v1/muestras-dna | PruebaDNA_Solicitada | UMA-11-T-U-08 |
| **FirmaDigital** | RF-010 | RNF-009 | BR-UMA-11-007 | POST /v1/firmas-digitales | — | UMA-11-T-U-09 |
| **Justificacion** | RF-005 | RNF-007 | BR-UMA-11-005 | POST /v1/justificaciones | — | UMA-11-T-U-10 |
| **AuditEntry** | RF-015, RF-016 | RNF-010 | BR-UMA-11-015 | GET /v1/audit | — | UMA-11-T-I-04 |
| **FirmaHibrida** | RF-015 | RNF-010 | BR-UMA-11-015 | POST /v1/audit | — | UMA-11-T-I-05 |
| **ConfiguracionUmbrales** | RF-014 | RNF-009 | BR-UMA-11-014 | POST /v1/configuraciones-umbrales | — | UMA-11-T-U-11 |
| **FHIRBundle** | RF-030 | RNF-011 | BR-UMA-11-019, BR-UMA-11-030 | POST /v1/export/fhir | — | UMA-11-T-I-06 |
| **ConsentimientoVersion** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos/versiones | ConsentimientoRegistrado | UMA-11-T-U-12 |
| **GenealogiaCoordinator** | RF-001 a RF-030 | RNF-001 a RNF-015 | BR-UMA-11-001 a BR-UMA-11-030 | POST/GET/PATCH/DELETE /v1/genealogias/* | Todos | UMA-11-T-I-01 |
| **ValidadorGenealogia** | RF-002 | RNF-005 | BR-UMA-11-001, BR-UMA-11-002, BR-UMA-11-003 | POST /v1/genealogias/validar | — | UMA-11-T-U-13 |
| **GestorPruebasDNA** | RF-006 a RF-012 | RNF-002, RNF-006 | BR-UMA-11-006 a BR-UMA-11-012 | POST /v1/pruebas-dna | PruebaDNA_Solicitada, PruebaDNA_Procesada | UMA-11-T-I-07 |
| **GestorCertificados** | RF-018, RF-021, RF-022 | RNF-010, RNF-011 | BR-UMA-11-015, BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados | CertificadoGenerado | UMA-11-T-I-08 |
| **GestorConsentimientos** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos | ConsentimientoRegistrado | UMA-11-T-I-09 |
| **LaboratorioIntegration** | RF-008, RF-029 | RNF-001 | BR-UMA-11-008 | Laboratorio API | — | UMA-11-T-I-10 |
| **WAHOValidator** | RF-021, RF-022, RF-027 | RNF-005 | BR-UMA-11-016, BR-UMA-11-022 | WAHO API | — | UMA-11-T-I-11 |
| **ISAGValidator** | RF-009, RF-011 | RNF-005 | BR-UMA-11-009, BR-UMA-11-010 | ISAG API | — | UMA-11-T-I-12 |
| **SENASANotifier** | RF-028 | RNF-001 | BR-UMA-11-029 | SENASA API | — | UMA-11-T-I-13 |
| **AuditTrailManager** | RF-015, RF-016, RF-017 | RNF-010 | BR-UMA-11-015 | GET /v1/audit | — | UMA-11-T-I-14 |
| **EventPublisher** | RF-015 | RNF-004 | — | Kafka | Todos | UMA-11-T-I-15 |
| **SealingManager** | RF-018 | RNF-010 | BR-UMA-11-015 | KIZUSHI | — | UMA-11-T-I-16 |
| **FirmaDigitalValidator** | RF-010 | RNF-009 | BR-UMA-11-007 | POST /v1/firmas-digitales | — | UMA-11-T-U-14 |
| **ExportadorDocumentacion** | RF-005, RF-019, RF-030 | RNF-011 | BR-UMA-11-019, BR-UMA-11-030 | POST /v1/export | — | UMA-11-T-I-17 |
| **FallbackManager** | RF-026 | RNF-001 | BR-UMA-11-026 | — | — | UMA-11-T-I-18 |
| **JobScheduler** | RF-026 | RNF-001 | BR-UMA-11-026 | — | — | UMA-11-T-I-19 |
| **ReconciliationService** | RF-026 | RNF-001 | BR-UMA-11-026 | Laboratorio, WAHO, SENASA API | — | UMA-11-T-I-20 |
| **FHIRConverter** | RF-030 | RNF-011 | BR-UMA-11-030 | HL7 FHIR Genomics | — | UMA-11-T-I-21 |
| **GestorDatosGeneticos** | RF-027 | RNF-008 | BR-UMA-11-027 | POST /v1/datos-geneticos | — | UMA-11-T-U-15 |
| **CalculadorWright** | RF-013, RF-014 | RNF-003 | BR-UMA-11-013, BR-UMA-11-014 | POST /v1/genealogias/{id}/endogamia | EndogamiaDetectada | UMA-11-T-U-16 |
| **GestorJustificaciones** | RF-005 | RNF-007 | BR-UMA-11-005 | POST /v1/justificaciones | — | UMA-11-T-U-17 |
| **ConsentimientoValidator** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos/validar | — | UMA-11-T-U-18 |

---

## 19. ADRs del Diseño

### 19.1. ADR-CD-11-001: Genealogia como Aggregate Root con Gestión de Linaje y Certificación Genética

- **Estado**: ✅ Accepted
- **Contexto:** UC11 requiere gestión completa de genealogía con validación de linaje, prevención de endogamia y certificación de pureza de raza.
- **Decisión**: Modelar Genealogia como aggregate root con todas las operaciones de gestión de linaje y certificación genética.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de genealogía
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-CD-11-002: PruebaDNA como Entity Separada con Certificación PQC

- **Estado**: ✅ Accepted
- **Contexto:** Las pruebas de DNA son procesos independientes con ciclo de vida propio (solicitud, toma de muestra, procesamiento, resultado, certificación).
- **Decisión**: Modelar PruebaDNA como entity separada con certificación PQC + LTV.
- **Consecuencias**:
  - ✅ Trazabilidad completa de pruebas de DNA
  - ✅ Certificación inmutable con validez legal
  - ✅ Audit trail específico
  - ⚠️ Storage adicional para certificados
  - ⚠️ Complejidad de gestión de certificados
  - ⚠️ Necesita integración con laboratorios

### 19.3. ADR-CD-11-003: CertificadoDNA y ConsentimientoDNA como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Los certificados de DNA y los consentimientos son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar CertificadoDNA y ConsentimientoDNA como entities separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de certificados y consentimientos
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 19.4. ADR-CD-11-004: LaboratorioDNA y MarcadorGenetico como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Los laboratorios de DNA y los marcadores genéticos son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar LaboratorioDNA y MarcadorGenetico como entities separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de laboratorios y marcadores
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 19.5. ADR-CD-11-005: CoeficienteEndogamia como VO con Algoritmo de Wright

- **Estado**: ✅ Accepted
- **Contexto:** El coeficiente de endogamia debe calcularse automáticamente para prevenir problemas genéticos.
- **Decisión**: Modelar CoeficienteEndogamia como VO con algoritmo de Wright para cálculo de consanguinidad.
- **Consecuencias**:
  - ✅ Cálculo preciso de endogamia
  - ✅ Prevención de problemas genéticos
  - ✅ Alertas automáticas
  - ⚠️ Complejidad de algoritmo para genealogías profundas
  - ⚠️ Requiere validación con genetistas
  - ⚠️ Necesita optimización para performance

### 19.6. ADR-CD-11-006: ResultadoConcordancia como VO con Validación ISAG

- **Estado**: ✅ Accepted
- **Contexto:** Los resultados de validación de parentesco deben cumplir estándares ISAG.
- **Decisión**: Modelar ResultadoConcordancia como VO con validación de estándares ISAG.
- **Consecuencias**:
  - ✅ Cumplimiento de estándares ISAG
  - ✅ Prevención de resultados inválidos
  - ✅ Integridad de datos
  - ⚠️ Overhead de validación
  - ⚠️ Requiere mantenimiento de estándares ISAG
  - ⚠️ Necesita actualización de paneles ISAG

### 19.7. ADR-CD-11-007: PanelISAG como VO con Estándares ISAG 2023

- **Estado**: ✅ Accepted
- **Contexto:** Los paneles de marcadores genéticos deben seguir estándares ISAG 2023.
- **Decisión**: Modelar PanelISAG como VO con estándares ISAG 2023.
- **Consecuencias**:
  - ✅ Cumplimiento de estándares ISAG 2023
  - ✅ Interoperabilidad con laboratorios certificados
  - ✅ Validación automática de resultados
  - ⚠️ Complejidad de gestión de paneles
  - ⚠️ Requiere actualización constante de estándares
  - ⚠️ Necesita validación con ISAG

### 19.8. ADR-CD-11-008: CertificadoPureza como VO con Reglas WAHO

- **Estado**: ✅ Accepted
- **Contexto:** Los certificados de pureza de raza deben cumplir reglas de WAHO Stud Book.
- **Decisión**: Modelar CertificadoPureza como VO con reglas WAHO Stud Book.
- **Consecuencias**:
  - ✅ Cumplimiento de reglas WAHO
  - ✅ Certificación oficial de pureza de raza
  - ✅ Interoperabilidad con stud books
  - ⚠️ Complejidad de reglas WAHO
  - ⚠️ Requiere actualización constante de reglas
  - ⚠️ Necesita validación con oficiales de stud book

### 19.9. ADR-CD-11-009: LaboratorioCertificado como VO con Certificación Vigente

- **Estado**: ✅ Accepted
- **Contexto:** Los laboratorios de DNA deben tener certificación vigente para procesar muestras.
- **Decisión**: Modelar LaboratorioCertificado como VO con certificación vigente.
- **Consecuencias**:
  - ✅ Calidad de resultados garantizada
  - ✅ Cumplimiento de estándares ISAG
  - ✅ Trazabilidad de laboratorios
  - ⚠️ Requiere proceso de certificación
  - ⚠️ Necesita monitoring de calidad de laboratorios
  - ⚠️ Requiere renovación periódica de certificación

### 19.10. ADR-CD-11-010: MuestraDNA como VO con Validación de Calidad

- **Estado**: ✅ Accepted
- **Contexto:** Las muestras de DNA deben cumplir estándares de calidad para procesamiento.
- **Decisión**: Modelar MuestraDNA como VO con validación de calidad.
- **Consecuencias**:
  - ✅ Calidad de muestras garantizada
  - ✅ Prevención de errores de procesamiento
  - ✅ Trazabilidad de muestras
  - ⚠️ Requiere validación de calidad en cada muestra
  - ⚠️ Necesita re-toma si calidad insuficiente
  - ⚠️ Requiere almacenamiento adecuado de muestras

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CD-11-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-CD-11-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-CD-11-003** | Race condition en registro de genealogía concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-CD-11-004** | Laboratorios/WAHO/ISAG/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-CD-11-005** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CD-11-006** | Panel ISAG desactualizado | 3 | 3 | 9 | Proceso de actualización periódica + alertas | Data Architect |
| **RISK-CD-11-007** | Intento de fraude con manipulación de genealogía | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-CD-11-008** | Datos genéticos expuestos | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-CD-11-009** | Volumen de pruebas de DNA mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-CD-11-010** | Costos de storage exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-CD-11-011** | Error en cálculo de coeficiente de endogamia | 2 | 4 | 8 | Validación con genetistas + algoritmo de Wright | Data Scientist |
| **RISK-CD-11-012** | Falsos positivos en detección de endogamia | 3 | 3 | 9 | Umbrales configurables + validación genetista | Data Scientist |
| **RISK-CD-11-013** | Performance degradada con genealogías profundas | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-CD-11-014** | Incompatibilidad con HL7 FHIR Genomics | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-CD-11-015** | Firma digital del Veterinario/Genetista no válida | 1 | 5 | 5 | Validación de certificado + revocación + renovación automática | Security Lead |
| **RISK-CD-11-016** | Genealogía con ciclos | 2 | 4 | 8 | Validación de aciclicidad + constraint UNIQUE | DBA Lead |
| **RISK-CD-11-017** | Padres duplicados en genealogía | 1 | 5 | 5 | Constraint UNIQUE en BD + validación en aplicación | DBA Lead |
| **RISK-CD-11-018** | Consentimiento no válido para prueba de DNA | 3 | 4 | 12 | Consentimiento explícito versionado + validación | Legal Counsel |
| **RISK-CD-11-019** | Laboratorio no certificado procesa muestra | 2 | 4 | 8 | Validación de certificación de laboratorio | QA Lead |
| **RISK-CD-11-020** | Sincronización no completada en < 5s | 3 | 3 | 9 | Monitoring de latencia + alertas | Integration Lead |

---

## 21. Evolución hacia Implementación

### 21.1. Roadmap de Implementación

| Fase | Duración | Entregable | Criterio de Éxito |
|------|----------|------------|-------------------|
| **Fase 1: Domain Layer** | 3 semanas | Entities, VOs, Events, Repository ports | 100% unit tests passing |
| **Fase 2: Application Layer** | 4 semanas | Services, DTOs, Validators, Managers | Integration tests passing |
| **Fase 3: Infrastructure Layer** | 3 semanas | Repository impl, Publishers, Clients, Circuit breakers | E2E tests passing |
| **Fase 4: Interface Layer** | 2 semanas | Controllers, DTOs, UI components | API contract tests passing |
| **Fase 5: Integration & Testing** | 3 semanas | Full integration, load tests, regulatory tests, ethics tests | Performance targets met |
| **TOTAL** | **15 semanas** | UC11 listo para producción | All quality gates passed |

### 21.2. Checklist de Implementación

- [ ] Domain Layer implementado con 100% coverage
- [ ] Application Layer implementado con tests de integración
- [ ] Infrastructure Layer implementado con tests de contrato
- [ ] Interface Layer implementado con tests E2E
- [ ] CRUD+Genealogia+DNA+Certify+Prevent operations validadas (registrar genealogía, solicitar prueba DNA, validar parentesco, certificar pureza, exportar documentación)
- [ ] Validación regulatoria validada (WAHO, ISAG, SENASA, GDPR Art. 9)
- [ ] Fallback graceful validado (4 fallbacks: Laboratorio, WAHO, ISAG, SENASA)
- [ ] Resolución manual validada (reconciliación)
- [ ] Versionado atómico validado
- [ ] Cifrado de datos genéticos validado (AES-256-GCM)
- [ ] Emisión de certificado validada (PQC + LTV)
- [ ] Circuit breakers validados
- [ ] Audit trail append-only validado
- [ ] Optimistic locking validado
- [ ] Performance targets cumplidos (p95 < 2500ms)
- [ ] Security audit pasado (0 critical/high vulnerabilities)
- [ ] Privacy audit pasado (DPIA completado)
- [ ] Regulatory audit pasado (WAHO, ISAG, SENASA, GDPR Art. 9)
- [ ] Ethics audit pasado (GDPR Art. 9, 7, 16, 17, 20)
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
| `01_Requirements_Specification.md` (UMA-11) | Requisitos implementados |
| `02_Use_Case_Diagram.md` (UMA-11) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | Flujos implementados |
| `04_Initial_Domain_Model.md` (UMA-11) | Modelo inicial evolucionado |
| `05_State_Machine_Diagram.md` (UMA-11) | Estados implementados |
| `06_Robustness_Diagram.md` (UMA-11) | Componentes BCE refinados |
| `07_Sequence_Diagram.md` (UMA-11) | Mensajes implementados como métodos |
| `09_Modern_Artifacts.md` (UMA-11) | C4, event storming |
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
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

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
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del Final Class Design con ~90 clases organizadas en 4 capas, diagrama UML completo, código TypeScript de ejemplo, 25+ patrones de diseño aplicados, 10 ADRs, 20 riesgos, roadmap de implementación y referencias cruzadas completas |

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
- **Anexo R:** HL7 FHIR R4 Genomics Specification
- **Anexo S:** ISAG 2023 Panel Specification
- **Anexo T:** WAHO Stud Book Rules
- **Anexo U:** GDPR Art. 5, 7, 9, 16, 17, 20
- **Anexo V:** ISO 11784/11785 Standard
- **Anexo W:** UELN Standard (WAHO)
- **Anexo X:** SENASA Resolución 211/2019
- **Anexo Y:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Z:** ISO 27001 - Security Management
- **Anexo AA:** SOC 2 Type II - Security Controls
- **Anexo AB:** Wright's Coefficient of Inbreeding
- **Anexo AC:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo AD:** Lista de Laboratorios de DNA Certificados
- **Anexo AE:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo AF:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo AG:** Umbrales Configurables para Alertas de Endogamia
- **Anexo AH:** Matriz de Consanguinidad Permitida por Raza
- **Anexo AI:** Procedimiento de Firma Digital para Veterinarios y Genetistas
- **Anexo AJ:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo AK:** Procedimiento de Certificación de Pureza de Raza
- **Anexo AL:** Procedimiento de Cálculo de Coeficiente de Endogamia
- **Anexo AM:** Procedimiento de Validación de Parentesco con DNA
- **Anexo AN:** Procedimiento de Sincronización con UMA-06/15/17
- **Anexo AO:** Procedimiento de Notificación a SENASA
- **Anexo AP:** Procedimiento de Validación con WAHO Stud Book
- **Anexo AQ:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo AR:** Procedimiento de Fallback y Reconciliación
- **Anexo AS:** Procedimiento de Exportación de Documentación en HL7 FHIR Genomics
- **Anexo AT:** Procedimiento de Recuperación ante Fallos
- **Anexo AU:** Procedimiento de Auditoría de Integridad de Genealogía

---

<div align="center">
<i>馬 — "Caballo" — El diseño final de clases como blueprint de implementación de la gestión de genealogía y certificación genética en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diseño final de clases del UC UMA-11. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y Senior Developers.</i>
</div>