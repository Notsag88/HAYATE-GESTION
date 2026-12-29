# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Domain Architects, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, Mermaid 11.x, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (flowchart, classDiagram, stateDiagram-v2, erDiagram nativos)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC09](#8-event-storming-del-uc09)
- [9. User Journey Map](#9-user-journey-map)
- [10. Domain Storytelling](#10-domain-storytelling)
- [11. Example Mapping](#11-example-mapping)
- [12. Impact Mapping](#12-impact-mapping)
- [13. Data Flow Diagram](#13-data-flow-diagram)
- [14. Matriz de Artefactos vs. Requisitos](#14-matriz-de-artefactos-vs-requisitos)
- [15. Trazabilidad](#15-trazabilidad)
- [16. ADRs de Artefactos Modernos](#16-adrs-de-artefactos-modernos)
- [17. Riesgos Específicos](#17-riesgos-específicos)
- [18. Referencias Cruzadas](#18-referencias-cruzadas)
- [19. Historial de Cambios](#19-historial-de-cambios)
- [20. Anexos](#20-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento **Modern Artifacts** complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-09: Gestionar Nombres y Alias**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos
- **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO)
- **Verificación externa** de unicidad con APIs de Stud Books
- **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres, cifrada con AES-256-GCM)
- **Autenticación fuerte** con MFA para cambios críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Fallback asíncrono** cuando APIs externas no responden
- **Integración bidireccional** con Stud Books oficiales
- **Prevención de fraude** mediante auditoría criptográfica
- **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model)
2. **Descubrir eventos de dominio** y flujos de negocio (Event Storming)
3. **Mapear experiencia de usuario** para 2 personas (Propietario, Coordinador)
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling)
5. **Ejemplificar reglas de negocio** con casos concretos (Example Mapping)
6. **Alinear objetivos de negocio** con entregables (Impact Mapping)
7. **Documentar flujo de datos** con clasificación de sensibilidad (Data Flow)
8. **Facilitar comunicación** entre negocio, desarrollo, legal, compliance y ética
9. **Servir como herramienta** de descubrimiento y validación
10. **Complementar diagramas UML** tradicionales con perspectivas modernas
11. **Garantizar compliance regulatorio y ético** (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 5 y 16)
12. **Modelar validación multi-nivel** como eje central de la gestión de nombres

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios
- ✅ **User Journey Map** con 2 personas (Propietario, Coordinador)
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC09
- ✅ **Example Mapping** con 10 reglas de negocio regulatorias y de privacidad
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo protección de justificaciones
- ✅ **Matriz de artefactos** vs. requisitos
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos de artefactos modernos
- ✅ **15 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagramas UML tradicionales (→ documentos 02-08)
- ❌ Implementación de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | **Fuente**: requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-09) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-09) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-09) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-09) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-09) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-09) | **Complementa**: diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | **Complementa**: flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | **Complementa**: tests basados en ejemplos |
| `14_Traceability_Matrix.md` | **Complementa**: trazabilidad |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema y actores externos regulatorios |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios de validación y jobs) |
| **Level 3** | Component | Desarrolladores | Componentes internos del UMA Engine y CRUD Managers |
| **Level 4** | Code | Desarrolladores | Código fuente (opcional) |

### 2.2. Event Storming (Alberto Brandolini)

**Elementos:**

| Elemento | Color | Descripción |
|----------|-------|-------------|
| **Command** | Azul | Acción iniciada por usuario/sistema |
| **Domain Event** | Naranja | Algo que ocurrió en el dominio |
| **Aggregate** | Amarillo | Grupo de entidades relacionadas |
| **Policy** | Lila | Regla de negocio que responde a eventos |
| **Read Model** | Verde | Vista de datos para tomar decisiones |
| **External System** | Rosa | Sistema externo (Stud Book, KIZUSHI) |
| **Hotspot** | Rojo | Problema o pregunta abierta |
| **Actor** | Stick figure | Quien ejecuta el command |

### 2.3. User Journey Mapping

**Fases:**

1. **Awareness**: Usuario toma conciencia de la necesidad de cambiar nombre
2. **Consideration**: Usuario evalúa opciones y reúne documentación
3. **Decision**: Usuario decide usar HAYATE para gestión de nombres
4. **Action**: Usuario ejecuta la acción (solicitar cambio, registrar alias)
5. **Post-Action**: Usuario recibe confirmación y next steps

### 2.4. Domain Storytelling

**Elementos:**

| Elemento | Símbolo | Descripción |
|----------|---------|-------------|
| **Actor** | Stick figure | Participante en la historia |
| **Activity** | Flecha con verbo | Acción realizada |
| **Work Object** | Rectángulo | Objeto manipulado |
| **System** | Rectángulo con borde grueso | Sistema involucrado |

### 2.5. Example Mapping

**Estructura:**

| Elemento | Color | Descripción |
|----------|-------|-------------|
| **Rule** | Azul | Regla de negocio |
| **Example** | Verde | Ejemplo concreto |
| **Question** | Rojo | Pregunta abierta |
| **Task** | Amarillo | Tarea de implementación |

### 2.6. Impact Mapping

**Niveles:**

1. **Why**: Objetivo de negocio y compliance
2. **Who**: Actores que pueden ayudar/obstaculizar
3. **How**: Impactos en comportamiento de actores
4. **What**: Entregables que generan esos impactos

### 2.7. Data Flow Diagram (DFD)

**Elementos:**

| Elemento | Símbolo | Descripción |
|----------|---------|-------------|
| **Process** | Círculo | Transformación de datos |
| **Data Store** | Rectángulo abierto | Almacenamiento de datos |
| **External Entity** | Rectángulo | Fuente/destino externo (Stud Book) |
| **Data Flow** | Flecha | Movimiento de datos |

---

## 3. Principios de Artefactos Modernos

### 3.1. Los 15 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **MA1** | **Multiple Perspectives** | Diferentes artefactos para diferentes audiencias | C4 levels, Journey maps |
| **MA2** | **Progressive Disclosure** | De lo general a lo específico | C4 Level 1 → 4 |
| **MA3** | **Ubiquitous Language** | Mismo lenguaje en todos los artefactos | Domain Storytelling |
| **MA4** | **Collaborative Discovery** | Artefactos creados con stakeholders | Event Storming workshops |
| **MA5** | **Living Documentation** | Artefactos actualizados con el código | Code-level C4 diagrams |
| **MA6** | **Visual First** | Diagramas sobre texto cuando es posible | Todos los artefactos visuales |
| **MA7** | **Traceability** | Cada artefacto trazable a requisitos | Matrices de trazabilidad |
| **MA8** | **Testability** | Artefactos verificables con tests | Example Mapping → BDD tests |
| **MA9** | **Business Alignment** | Artefactos alineados con objetivos de negocio | Impact Mapping |
| **MA10** | **User-Centric** | Artefactos centrados en el usuario | User Journey Maps |
| **MA11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado desde el diseño | C4, Event Storming, Data Flow |
| **MA12** | **Identity-Aware** | Procesos de identidad modelados explícitamente | Event Storming, Domain Storytelling |
| **MA13** | **Validation-Aware** | Validaciones multi-nivel modeladas | C4 Components, Data Flow |
| **MA14** | **Async-Processing-Aware** | Procesamiento asíncrono con sincronización Stud Book | C4 Containers, User Journey |
| **MA15** | **Privacy-Aware** | Protección de justificaciones (GDPR Art. 5 y 16) | Data Flow, Example Mapping |

### 3.2. Comparación: UML Tradicional vs. Artefactos Modernos

| Aspecto | UML Tradicional | Artefactos Modernos |
|---------|----------------|---------------------|
| **Audiencia** | Desarrolladores | Todos los stakeholders (incluyendo Legal, Compliance) |
| **Nivel de abstracción** | Fijo (clases, secuencia) | Múltiple (C4 4 levels) |
| **Descubrimiento** | Análisis previo | Colaborativo (Event Storming) |
| **Lenguaje** | Técnico | Ubicuo (Domain Storytelling) |
| **Ejemplos** | Casos de uso abstractos | Ejemplos concretos (Example Mapping) |
| **Negocio** | Implícito | Explícito (Impact Mapping) |
| **Usuario** | Actor genérico | Journey completo (User Journey) |
| **Datos** | Modelo relacional | Flujo de datos (DFD) |
| **Mantenimiento** | Manual | Living documentation |
| **Colaboración** | Individual | Workshop grupal |
| **Regulatory** | No considerado explícitamente | Compliance by Design explícito |
| **Privacy** | No considerado | GDPR Art. 5 y 16 explícito |
| **Identity** | No modelada | Identity como eje central |
| **Validation** | No modelada | Multi-nivel modelada |
| **Async Processing** | No modelado | Jobs + sincronización modelados |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Personas["Personas"]
        Prop["Propietario<br/>Solicita cambios<br/>de nombre"]
        Coord["Coordinador<br/>Gestiona alias<br/>internos"]
    end

    subgraph ExternalSystems["Sistemas Externos"]
        StudBook["Stud Book API<br/>Validacion externa"]
        WAHO["WAHO<br/>Reglas de nomenclatura"]
        SENASA["SENASA<br/>Registro oficial"]
        UMA01["UMA-01<br/>Creacion ID"]
        UMA02["UMA-02<br/>Creacion NN"]
        UMA03["UMA-03<br/>Regularizacion"]
        UMA04["UMA-04<br/>Gestion IDs"]
    end

    HAYATE["HAYATE<br/>Sistema de Gestion<br/>Equina Premium<br/>Incluye motor UMA<br/>+ Validation Services<br/>+ Sync Services"]

    Prop --> HAYATE
    Coord --> HAYATE

    HAYATE --> StudBook
    HAYATE --> WAHO
    HAYATE --> SENASA
    HAYATE --> UMA01
    HAYATE --> UMA02
    HAYATE --> UMA03
    HAYATE --> UMA04

    classDef person fill:#3498db,stroke:#2980b9,color:#fff
    classDef system fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff

    class Prop,Coord person
    class HAYATE system
    class StudBook,WAHO,SENASA,UMA01,UMA02,UMA03,UMA04 external
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Propietario** | Person | Usuario primario que solicita cambios de nombre | Solicitar cambios oficiales, proporcionar justificación, autenticarse con MFA |
| **Coordinador** | Person | Usuario primario que gestiona alias internos | Gestionar nombres de establo, alias operativos, validar nombres |
| **Stud Book API** | External System | API externa de registro oficial | Validar disponibilidad global de nombres, registrar cambios oficiales |
| **WAHO** | External System | World Arabian Horse Organization | Proveer reglas de nomenclatura internacionales |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Recibir notificación de cambios oficiales |
| **UMA-01** | External System | UC de creación de equino identificado | Proveer modelo de equino para asociación de nombres |
| **UMA-02** | External System | UC de creación de equino NN | Proveer modelo de equino NN para asociación de nombres |
| **UMA-03** | External System | UC de regularización | Recibir cambios de nombre para regularización |
| **UMA-04** | External System | UC de gestión de IDs | Recibir cambios de nombre para actualización de IDs |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + servicios de validación | Gestionar nombres y alias con integridad, trazabilidad y compliance |

### 4.3. Límites del Sistema

**Incluido en HAYATE (Motor UMA + Servicios de Validación):**
- Gestión dinámica de nombres oficiales y alias
- Validación multi-nivel (formato, lista negra, unicidad)
- Verificación externa con Stud Book API
- Justificación cifrada con AES-256-GCM
- Autenticación fuerte con MFA
- Registro histórico inmutable con firmas PQC + LTV
- Fallback asíncrono cuando Stud Book no responde
- Integración bidireccional con Stud Books
- Prevención de fraude mediante auditoría criptográfica

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino identificado (→ **UMA-01**)
- Creación de equino NN (→ **UMA-02**)
- Regularización de identidad (→ **UMA-03**)
- Gestión de identificadores (→ **UMA-04**)
- Detección de duplicados (→ **UMA-05**)
- Registro de nacimiento (→ **UMA-06**)
- Importación masiva (→ **UMA-07**)
- Gestión multimedia (→ **UMA-08**)
- Gestión de genealogía completa (→ **UMA-11**)
- Perfil integral (→ **UMA-15**)
- Visibilidad (→ **UMA-16**)
- Pasaporte de Vida (→ **UMA-17**)
- Transiciones de estado vital (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Personas["Personas"]
        Prop["Propietario"]
        Coord["Coordinador"]
    end

    subgraph HAYATE["Sistema HAYATE"]
        WebApp["Web Application<br/>React + TypeScript<br/>Interfaz web para gestion de nombres"]
        API["API Gateway<br/>NestJS + TypeScript<br/>REST API para gestion de nombres"]
        UMA["UMA Engine<br/>Node.js + TypeScript<br/>Motor de gestion de identidad nominal"]
        Validation["Validation Services<br/>Node.js + TypeScript<br/>Validacion multi-nivel"]
        Jobs["Job Services<br/>Node.js + Bull<br/>Procesamiento asincrono"]
        Reconciliation["Reconciliation Service<br/>Node.js + Cron<br/>Reconciliacion con Stud Book"]
        SHUGO["SHUGO IAM<br/>Go + OAuth 2.0<br/>Autenticacion y autorizacion"]
        KIZUSHI["KIZUSHI<br/>Rust + gRPC<br/>Audit trail con PQC + LTV"]
        HITO["HITO<br/>Node.js + TypeScript<br/>Gestion de actores humanos"]
        NOTIFY["NOTIFY<br/>Node.js + TypeScript<br/>Notificaciones y alertas"]
        
        subgraph DataLayer["Capa de Datos"]
            PG["PostgreSQL<br/>PostgreSQL 15+<br/>BD principal con RLS + append-only"]
            Redis["Redis<br/>Redis 7+<br/>Cache + Circuit Breakers + Locks"]
            Kafka["Apache Kafka<br/>Kafka 3.5+<br/>Event streaming"]
            S3["S3 WORM<br/>AWS S3<br/>Almacenamiento inmutable"]
        end
    end

    subgraph External["Servicios Externos"]
        StudBook["Stud Book API"]
        WAHO["WAHO Rules"]
        SENASA["SENASA API"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA03["UMA-03"]
        UMA04["UMA-04"]
    end

    Prop --> WebApp
    Coord --> WebApp
    WebApp --> API
    API --> UMA
    UMA --> Validation
    UMA --> Jobs
    UMA --> Reconciliation
    UMA --> SHUGO
    UMA --> KIZUSHI
    UMA --> HITO
    UMA --> NOTIFY
    Validation --> WAHO
    Jobs --> Redis
    Reconciliation --> StudBook
    UMA --> StudBook
    UMA --> SENASA
    UMA --> UMA01
    UMA --> UMA02
    UMA --> UMA03
    UMA --> UMA04
    UMA --> PG
    UMA --> Redis
    UMA --> Kafka
    UMA --> S3

    classDef person fill:#3498db,stroke:#2980b9,color:#fff
    classDef container fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef database fill:#f39c12,stroke:#d35400,color:#fff
    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff

    class Prop,Coord person
    class WebApp,API,UMA,Validation,Jobs,Reconciliation,SHUGO,KIZUSHI,HITO,NOTIFY container
    class PG,Redis,Kafka,S3 database
    class StudBook,WAHO,SENASA,UMA01,UMA02,UMA03,UMA04 external
```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA |
|------------|-----------|-----------------|-----|
| **Web Application** | React, TypeScript, Next.js | Interfaz web para gestión de nombres | 99.9% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API para gestión de nombres | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de gestión de identidad nominal | 99.99% uptime |
| **Validation Services** | Node.js, TypeScript | Validación multi-nivel (formato, lista negra, unicidad) | 99.9% uptime |
| **Job Services** | Node.js, Bull | Procesamiento asíncrono con jobs | 99.9% uptime |
| **Reconciliation Service** | Node.js, Cron | Reconciliación periódica con Stud Book | 99.9% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas | 99.5% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS + append-only | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, circuit breakers, distributed locks | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de justificaciones cifradas | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | Validation Services | gRPC | Por nombre | Protobuf |
| **UMA Engine** | Job Services | REST | Por solicitud | JSON |
| **UMA Engine** | Reconciliation Service | REST | Cada 24h | JSON |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **Validation Services** | WAHO Rules | HTTPS | Por validación | JSON |
| **Job Services** | Redis | Redis Protocol | Por job | Binary |
| **Reconciliation Service** | Stud Book API | HTTPS | Cada 24h | JSON |
| **UMA Engine** | Stud Book API | HTTPS | Por solicitud | JSON |
| **UMA Engine** | SENASA | HTTPS | Por cambio | JSON |
| **UMA Engine** | UMA-01/02/03/04 | Event-driven | Por evento | CloudEvents |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por justificación | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine + Validation Services + Job Services

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph UMAEngine["UMA Engine"]
        NombreCoord["NombreCoordinator<br/>Orquesta todas las operaciones<br/>de gestion de nombres"]
        ValNombres["ValidadorNombres<br/>Valida reglas de nomenclatura"]
        GestorLN["GestorListaNegra<br/>Gestiona lista de palabras prohibidas"]
        GestorJust["GestorJustificaciones<br/>Gestiona justificaciones cifradas"]
        GestorSol["GestorSolicitudes<br/>Gestiona solicitudes de cambio"]
        GestorHist["GestorHistorial<br/>Gestiona historial inmutable"]
        GestorAlias["GestorAlias<br/>Gestiona alias internos"]
        SyncSB["SincronizadorStudBook<br/>Sincroniza con Stud Book"]
        AuditMgr["AuditTrailManager<br/>Gestiona audit trail"]
        EventPub["EventPublisher<br/>Publica eventos Kafka"]
        SealMgr["SealingManager<br/>Sella con PQC + LTV"]
        MFAVal["MFAValidator<br/>Valida MFA"]
        PermVal["PermissionValidator<br/>Valida permisos"]
        FallbackMgr["FallbackManager<br/>Gestiona fallbacks"]
        JobSched["JobScheduler<br/>Programa jobs"]
        NotifSvc["NotificationService<br/>Notifica stakeholders"]
        SBInt["StudBookIntegration<br/>Integra con Stud Book"]
        Reconciliation["ReconciliationService<br/>Reconcilia con Stud Book"]
    end

    subgraph DomainEntities["Entidades de Dominio"]
        Nombre["Nombre<br/>Aggregate Root"]
        Alias["Alias"]
        Historial["HistorialNombre"]
        Solicitud["SolicitudCambioNombre"]
    end

    NombreCoord --> ValNombres
    NombreCoord --> GestorLN
    NombreCoord --> GestorJust
    NombreCoord --> GestorSol
    NombreCoord --> GestorHist
    NombreCoord --> GestorAlias
    NombreCoord --> SyncSB
    NombreCoord --> AuditMgr
    NombreCoord --> EventPub
    NombreCoord --> SealMgr
    NombreCoord --> MFAVal
    NombreCoord --> PermVal
    NombreCoord --> FallbackMgr
    NombreCoord --> JobSched
    NombreCoord --> NotifSvc
    NombreCoord --> SBInt
    NombreCoord --> Reconciliation

    GestorAlias --> Nombre
    GestorHist --> Historial
    GestorSol --> Solicitud
    SyncSB --> SBInt
    FallbackMgr --> JobSched
    Reconciliation --> SBInt

    Nombre --> Alias
    Nombre --> Historial
    Nombre --> Solicitud

    classDef coordinator fill:#e67e22,stroke:#d35400,color:#fff
    classDef validator fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef manager fill:#3498db,stroke:#2980b9,color:#fff
    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef aggregate fill:#e74c3c,stroke:#c0392b,color:#fff

    class NombreCoord coordinator
    class ValNombres,GestorLN,GestorJust,MFAVal,PermVal validator
    class GestorSol,GestorHist,GestorAlias,SyncSB,AuditMgr,EventPub,SealMgr,FallbackMgr,JobSched,NotifSvc,SBInt,Reconciliation manager
    class Alias,Historial,Solicitud entity
    class Nombre aggregate
```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **NombreCoordinator** | Orquestar todas las operaciones de gestión de nombres | Todos los demás componentes | < 2000ms total |
| **ValidadorNombres** | Validar reglas de nomenclatura (WAHO, ISO 11784/11785, UELN) | GestorListaNegra, ReglasNomenclatura | < 200ms |
| **GestorListaNegra** | Gestionar lista negra de palabras prohibidas | ListaNegraRepository | < 100ms |
| **GestorJustificaciones** | Gestionar justificaciones cifradas con AES-256-GCM | KMS | < 200ms |
| **GestorSolicitudes** | Gestionar solicitudes de cambio de nombre | SolicitudCambioRepository | < 200ms |
| **GestorHistorial** | Gestionar historial inmutable de cambios | HistorialNombreRepository, KIZUSHI | < 300ms |
| **GestorAlias** | Gestionar alias internos | AliasRepository | < 200ms |
| **SincronizadorStudBook** | Sincronizar con Stud Book API con fallback asíncrono | StudBookIntegration, FallbackManager | < 2000ms |
| **AuditTrailManager** | Gestionar audit trail inmutable | KIZUSHI | < 500ms |
| **EventPublisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **SealingManager** | Sellar eventos con PQC + LTV en KIZUSHI | KIZUSHI, S3 | < 500ms |
| **MFAValidator** | Validar autenticación MFA | SHUGO IAM | < 500ms |
| **PermissionValidator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **FallbackManager** | Gestionar fallbacks graceful | JobSchedulerService, StudBookIntegration | < 100ms |
| **JobScheduler** | Programar jobs de reintento | Redis | < 100ms |
| **NotificationService** | Gestionar notificaciones a stakeholders | NOTIFY, Stud Book | < 500ms |
| **StudBookIntegration** | Integrar con Stud Book API | Stud Book API | < 2000ms |
| **ReconciliationService** | Reconciliar datos locales vs Stud Book | StudBookIntegration, NombreRepository | < 5000ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Nombre** | Aggregate Root | Controlar todas las operaciones de gestión de nombres | 15 invariantes |
| **Alias** | Entity | Representar un alias interno de un nombre | 4 invariantes |
| **HistorialNombre** | Entity | Representar un registro histórico inmutable de un cambio | 5 invariantes |
| **SolicitudCambioNombre** | Entity | Representar una solicitud de cambio de nombre oficial | 7 invariantes |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del NombreCoordinator

```mermaid
%%{init: {'theme': 'dark'}}%%
classDiagram
    class NombreCoordinatorService {
        -nombreRepo: NombreRepository
        -solicitudRepo: SolicitudCambioRepository
        -authVal: AuthenticationValidator
        -authzVal: AuthorizationValidator
        -valNombres: ValidadorNombres
        -gestorLN: GestorListaNegra
        -gestorJust: GestorJustificaciones
        -gestorSol: GestorSolicitudes
        -gestorHist: GestorHistorial
        -gestorAlias: GestorAlias
        -syncSB: SincronizadorStudBook
        -auditMgr: AuditTrailManager
        -eventPub: EventPublisher
        -sealMgr: SealingManager
        -mfaVal: MFAValidator
        -permVal: PermissionValidator
        -fallbackMgr: FallbackManager
        -jobSched: JobScheduler
        -notifSvc: NotificationService
        -sbInt: StudBookIntegration
        -reconciliation: ReconciliationService
        -uow: UnitOfWork
        +registrarNombre(command, actor) Promise~Result~
        +solicitarCambio(command, actor) Promise~Result~
        +consultarHistorial(nombreId, actor) Promise~Result~
        +agregarAlias(command, actor) Promise~Result~
        +desactivarAlias(aliasId, actor) Promise~Result~
        +establecerPrincipal(nombreId, actor) Promise~Result~
        +desactivarNombre(nombreId, actor) Promise~Result~
        +reactivarNombre(nombreId, actor) Promise~Result~
    }

    class Nombre {
        -id: UUID
        -equinoId: UUID
        -textoNombre: TextoNombre
        -prefijoCriadero: PrefijoCriadero
        -validacionResultado: ValidacionResultado
        -tipoNombre: TipoNombreEnum
        -estado: EstadoNombreEnum
        -esPrincipal: boolean
        -tenantId: UUID
        -version: integer
        -alias: Alias[]
        -historial: HistorialNombre[]
        -solicitudes: SolicitudCambioNombre[]
        -domainEvents: DomainEvent[]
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
        -id: UUID
        -nombreId: UUID
        -textoNombre: TextoNombre
        -estado: EstadoNombreEnum
        -tenantId: UUID
        +crear(nombreId, texto) Result~Alias~
        +desactivar() Result~void~
    }

    class TextoNombre {
        -texto: string
        -longitud: integer
        -checksum: string
        -esOficial: boolean
        +crear(texto, esOficial) Result~TextoNombre~
        +validar() boolean
        +contienePalabraProhibida(listaNegra) boolean
        +esNumeroPuro() boolean
        +soloCaracteresPermitidos() boolean
    }

    class Justificacion {
        -textoCifrado: string
        -longitud: integer
        -checksum: string
        +crear(texto) Promise~Result~
        +validarLongitud() boolean
        +descifrar(clave) Promise~Result~
    }

    class NombreRegistrado {
        +nombreId: UUID
        +equinoId: UUID
        +texto: TextoNombre
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class SolicitudCambioCreada {
        +solicitudId: UUID
        +nombreId: UUID
        +nombreSolicitado: string
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class SolicitudAprobada {
        +solicitudId: UUID
        +nombreId: UUID
        +nombreNuevo: string
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    NombreCoordinatorService --> Nombre : loads/updates
    NombreCoordinatorService --> Alias : creates
    Nombre --> Alias : has 0..*
    Nombre --> TextoNombre : has
    Nombre --> Justificacion : has 0..1
    Nombre --> NombreRegistrado : emits
    Nombre --> SolicitudCambioCreada : emits
    Nombre --> SolicitudAprobada : emits
    Alias --> TextoNombre : has
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── nombre.entity.ts
│   │   ├── alias.entity.ts
│   │   ├── historial-nombre.entity.ts
│   │   └── solicitud-cambio-nombre.entity.ts
│   ├── value-objects/
│   │   ├── texto-nombre.vo.ts
│   │   ├── justificacion.vo.ts
│   │   ├── validacion-resultado.vo.ts
│   │   ├── lista-negra.vo.ts
│   │   ├── prefijo-criadero.vo.ts
│   │   ├── reglas-nomenclatura.vo.ts
│   │   ├── anio-nacimiento.vo.ts
│   │   ├── stud-book-ref.vo.ts
│   │   ├── audit-entry.vo.ts
│   │   └── firma-hibrida.vo.ts
│   ├── events/
│   │   ├── nombre-registrado.event.ts
│   │   ├── alias-registrado.event.ts
│   │   ├── solicitud-cambio-creada.event.ts
│   │   ├── solicitud-aprobada.event.ts
│   │   ├── solicitud-rechazada.event.ts
│   │   └── nombre-principal-cambiado.event.ts
│   ├── ports/
│   │   ├── nombre-repository.port.ts
│   │   └── solicitud-cambio-repository.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── nombre-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── validador-nombres.service.ts
│   │   ├── gestor-lista-negra.service.ts
│   │   ├── gestor-justificaciones.service.ts
│   │   ├── gestor-solicitudes.service.ts
│   │   ├── gestor-historial.service.ts
│   │   ├── gestor-alias.service.ts
│   │   ├── sincronizador-stud-book.service.ts
│   │   ├── audit-trail-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── mfa-validator.service.ts
│   │   ├── permission-validator.service.ts
│   │   ├── fallback-manager.service.ts
│   │   ├── job-scheduler.service.ts
│   │   ├── notification-service.service.ts
│   │   ├── stud-book-integration.service.ts
│   │   └── reconciliation.service.ts
│   ├── dtos/
│   │   ├── solicitud-cambio.command.ts
│   │   ├── nombre-response.dto.ts
│   │   ├── historial-response.dto.ts
│   │   ├── alias-response.dto.ts
│   │   ├── solicitud-response.dto.ts
│   │   └── audit-trail-response.dto.ts
│   ├── factories/
│   │   ├── nombre-factory.ts
│   │   └── solicitud-cambio-factory.ts
│   └── specifications/
│       ├── nombre-valido.specification.ts
│       ├── justificacion-suficiente.specification.ts
│       └── unicidad-global.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   ├── postgresql-nombre.repository.ts
│   │   └── postgresql-solicitud-cambio.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── stud-book-regulatory.adapter.ts
│   │   ├── waho-rules.adapter.ts
│   │   ├── senasa-regulatory.adapter.ts
│   │   └── kizushi-sealing.manager.ts
│   ├── clients/
│   │   ├── stud-book.client.ts
│   │   ├── waho.client.ts
│   │   ├── senasa.client.ts
│   │   ├── uma01.client.ts
│   │   ├── uma02.client.ts
│   │   ├── uma03.client.ts
│   │   └── uma04.client.ts
│   ├── validators/
│   │   ├── formato-validator.ts
│   │   ├── lista-negra-validator.ts
│   │   ├── prefijo-validator.ts
│   │   └── justificacion-validator.ts
│   ├── encryptors/
│   │   └── justificacion-encryptor.ts
│   └── reconcilers/
│       └── stud-book-reconciler.ts
└── interface/
    ├── controllers/
    │   └── nombre.controller.ts
    └── adapters/
        └── webform-gestion.adapter.ts
```

---

## 8. Event Storming del UC09

### 8.1. Diagrama de Event Storming

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Commands["Comandos (Azul)"]
        C1["Registrar Nombre"]
        C2["Solicitar Cambio de Nombre"]
        C3["Consultar Historial"]
        C4["Agregar Alias"]
        C5["Desactivar Alias"]
        C6["Establecer Nombre Principal"]
        C7["Desactivar Nombre"]
        C8["Reactivar Nombre"]
    end

    subgraph Events["Eventos de Dominio (Naranja)"]
        E1["NombreRegistrado"]
        E2["AliasRegistrado"]
        E3["SolicitudCambioCreada"]
        E4["SolicitudAprobada"]
        E5["SolicitudRechazada"]
        E6["NombrePrincipalCambiado"]
        E7["AliasDesactivado"]
        E8["NombreDesactivado"]
        E9["NombreReactivado"]
        E10["ReconciliacionCompletada"]
    end

    subgraph Aggregates["Agregados (Amarillo)"]
        A1["Nombre"]
        A2["Alias"]
        A3["HistorialNombre"]
        A4["SolicitudCambioNombre"]
    end

    subgraph Policies["Politicas (Lila)"]
        P1["Validar Formato"]
        P2["Validar Lista Negra"]
        P3["Validar Prefijo"]
        P4["Validar Justificacion"]
        P5["Cifrar Justificacion"]
        P6["Verificar Unicidad Local"]
        P7["Verificar Unicidad Global"]
        P8["Sincronizar con Stud Book"]
        P9["Registrar en Historial"]
        P10["Notificar a Stud Book"]
        P11["Reconciliar Periodicamente"]
    end

    subgraph ReadModels["Read Models (Verde)"]
        R1["Lista de Nombres Activos"]
        R2["Lista de Nombres Desactivados"]
        R3["Historial Completo"]
        R4["Estadisticas de Cambios"]
        R5["Lista de Alias Activos"]
        R6["Lista de Solicitudes Pendientes"]
        R7["Reporte de Reconciliacion"]
        R8["Lista de Nombres Principales"]
        R9["Audit Trail Completo"]
        R10["Reporte de Validaciones"]
    end

    subgraph ExternalSystems["Sistemas Externos (Rosa)"]
        X1["WAHO Rules"]
        X2["Stud Book API"]
        X3["SENASA API"]
        X4["UMA-01"]
        X5["UMA-02"]
        X6["UMA-03"]
        X7["UMA-04"]
        X8["KIZUSHI"]
    end

    subgraph Hotspots["Hotspots (Rojo)"]
        H1["Que pasa si Stud Book API no responde?"]
        H2["Como garantizar integridad de justificacion?"]
        H3["Como manejar rollback de cambio de nombre?"]
        H4["Como validar prefijo de criadero?"]
        H5["Como gestionar reintentos de sincronizacion?"]
        H6["Como reconciliar datos locales con Stud Book?"]
        H7["Como detectar nombres ofensivos?"]
        H8["Como prevenir fraude con cambio de nombre?"]
    end

    C1 --> A1
    C2 --> A4
    C3 --> R3
    C4 --> A2
    C5 --> A2
    C6 --> A1
    C7 --> A1
    C8 --> A1

    A1 --> E1
    A1 --> E6
    A1 --> E8
    A1 --> E9
    A2 --> E2
    A2 --> E7
    A4 --> E3
    A4 --> E4
    A4 --> E5
    A3 --> E10

    E1 --> P1
    E1 --> P2
    E1 --> P3
    E1 --> P6
    E1 --> P9
    E2 --> P1
    E2 --> P2
    E2 --> P6
    E2 --> P9
    E3 --> P1
    E3 --> P2
    E3 --> P3
    E3 --> P4
    E3 --> P5
    E3 --> P6
    E3 --> P7
    E3 --> P8
    E4 --> P9
    E4 --> P10
    E5 --> P9

    E1 --> R1
    E1 --> R4
    E2 --> R5
    E3 --> R6
    E4 --> R1
    E5 --> R6
    E6 --> R8
    E7 --> R5
    E8 --> R2
    E9 --> R1
    E10 --> R7
    E1 --> R9

    P1 --> X1
    P7 --> X2
    P8 --> X2
    P10 --> X2
    P10 --> X3
    P9 --> X8

    classDef command fill:#3498db,stroke:#2980b9,color:#fff
    classDef event fill:#e67e22,stroke:#d35400,color:#fff
    classDef aggregate fill:#f1c40f,stroke:#f39c12,color:#000
    classDef policy fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef readmodel fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef hotspot fill:#c0392b,stroke:#922b21,color:#fff

    class C1,C2,C3,C4,C5,C6,C7,C8 command
    class E1,E2,E3,E4,E5,E6,E7,E8,E9,E10 event
    class A1,A2,A3,A4 aggregate
    class P1,P2,P3,P4,P5,P6,P7,P8,P9,P10,P11 policy
    class R1,R2,R3,R4,R5,R6,R7,R8,R9,R10 readmodel
    class X1,X2,X3,X4,X5,X6,X7,X8 external
    class H1,H2,H3,H4,H5,H6,H7,H8 hotspot
```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **NombreRegistrado** | Nombre | Registrar Nombre | KIZUSHI, NOTIFY, Stud Book, UMA-01/02/03/04 |
| **AliasRegistrado** | Nombre | Agregar Alias | KIZUSHI |
| **SolicitudCambioCreada** | SolicitudCambioNombre | Solicitar Cambio de Nombre | KIZUSHI, Stud Book |
| **SolicitudAprobada** | SolicitudCambioNombre | Aprobar Solicitud | KIZUSHI, Stud Book, UMA-03/04 |
| **SolicitudRechazada** | SolicitudCambioNombre | Rechazar Solicitud | KIZUSHI, NOTIFY |
| **NombrePrincipalCambiado** | Nombre | Establecer Nombre Principal | KIZUSHI, NOTIFY |
| **AliasDesactivado** | Alias | Desactivar Alias | KIZUSHI |
| **NombreDesactivado** | Nombre | Desactivar Nombre | KIZUSHI, NOTIFY |
| **NombreReactivado** | Nombre | Reactivar Nombre | KIZUSHI, NOTIFY |
| **ReconciliacionCompletada** | HistorialNombre | Reconciliar Periodicamente | KIZUSHI, NOTIFY |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Hot1: Stud Book API no responde** | API de Stud Book puede ser lenta o estar inactiva | Fallback asíncrono con job de reintento |
| **Hot2: Integridad de justificación** | Justificaciones contienen datos personales sensibles | Cifrado AES-256-GCM + audit trail específico |
| **Hot3: Rollback de cambio de nombre** | Rollback de cambio de nombre requiere transacción ACID | Unit of Work pattern + savepoints |
| **Hot4: Validación de prefijo** | Validación de prefijo de criadero debe ser configurable | ReglasNomenclatura VO con configuración externa |
| **Hot5: Gestión de reintentos** | Gestión de reintentos con exponential backoff | Job Scheduler Service + distributed locks |
| **Hot6: Reconciliación con Stud Book** | Reconciliación periódica para detectar inconsistencias | ReconciliationService con job cada 24h |
| **Hot7: Nombres ofensivos** | Detección de nombres ofensivos o inapropiados | ListaNegra VO con actualización periódica |
| **Hot8: Prevención de fraude** | Prevención de fraude con cambio de nombre | MFA obligatorio + audit inmutable + justificación |

---

## 9. User Journey Map

### 9.1. Journey del Propietario

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Awareness["Fase 1: Awareness"]
        A1["Recibe notificacion de cambio requerido"]
        A2["Identifica necesidad de cambio de nombre"]
    end

    subgraph Consideration["Fase 2: Consideration"]
        C1["Evalua reglas de nomenclatura"]
        C2["Prepara justificacion"]
        C3["Verifica disponibilidad con Stud Book"]
    end

    subgraph Decision["Fase 3: Decision"]
        D1["Decide usar HAYATE para cambio"]
    end

    subgraph Action["Fase 4: Action"]
        AC1["Solicita cambio de nombre"]
        AC2["Proporciona justificacion"]
        AC3["Confirma con MFA"]
        AC4["Monitorea estado de solicitud"]
    end

    subgraph PostAction["Fase 5: Post-Action"]
        PA1["Recibe confirmacion"]
        PA2["Consulta historial"]
        PA3["Verifica sincronizacion con Stud Book"]
    end

    A1 --> A2 --> C1 --> C2 --> C3 --> D1 --> AC1 --> AC2 --> AC3 --> AC4 --> PA1 --> PA2 --> PA3

    classDef phase fill:#3498db,stroke:#2980b9,color:#fff
    class Awareness,Consideration,Decision,Action,PostAction phase
```

**Tabla de Journey del Propietario:**

| Fase | Actividades | Pensamientos | Emociones | Pain Points | Oportunidades | Touchpoints | Duración |
|------|-------------|--------------|-----------|-------------|---------------|-------------|----------|
| **Awareness** | Recibe notificación, identifica necesidad | "Necesito cambiar el nombre del equino" | 😊 Motivado | Necesita entender reglas | Documentación guiada | Email/Documentación | Inmediato |
| **Consideration** | Evalúa reglas, prepara justificación, verifica disponibilidad | "¿El nombre está disponible? ¿La justificación es suficiente?" | 🤔 Pensativo | Reglas complejas, justificación larga | Templates de justificación, validador en tiempo real | WebForm | 30-60 minutos |
| **Decision** | Decide usar HAYATE | "Voy a usar HAYATE para el cambio" | ✅ Decidido | Necesita validar antes de ejecutar | Modo dry-run para validación | WebForm | 1 minuto |
| **Action** | Solicita cambio, proporciona justificación, confirma con MFA, monitorea | "¿El sistema procesará correctamente? ¿Habrá errores?" | 😰 Tenso | MFA puede ser molesto, espera de validación | Dashboard de progreso en tiempo real | WebForm | Minutos a horas |
| **Post-Action** | Recibe confirmación, consulta historial, verifica sincronización | "¡Cambio completado! Historial disponible" | 😊 Satisfecho | Necesita saber estado final | Historial completo con firmas PQC | Email/Dashboard | Inmediato |

### 9.2. Journey del Coordinador

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Awareness["Fase 1: Awareness"]
        A1["Recibe solicitud de propietario"]
        A2["Identifica necesidad de alias interno"]
    end

    subgraph Consideration["Fase 2: Consideration"]
        C1["Evalua reglas de nomenclatura"]
        C2["Verifica unicidad en tenant"]
        C3["Consulta lista negra"]
    end

    subgraph Decision["Fase 3: Decision"]
        D1["Decide usar HAYATE para gestion"]
    end

    subgraph Action["Fase 4: Action"]
        AC1["Registra alias interno"]
        AC2["Gestiona solicitudes de propietarios"]
        AC3["Establece nombre principal"]
        AC4["Monitorea progreso"]
    end

    subgraph PostAction["Fase 5: Post-Action"]
        PA1["Recibe confirmacion"]
        PA2["Consulta historial"]
        PA3["Exporta resultados"]
    end

    A1 --> A2 --> C1 --> C2 --> C3 --> D1 --> AC1 --> AC2 --> AC3 --> AC4 --> PA1 --> PA2 --> PA3

    classDef phase fill:#2ecc71,stroke:#27ae60,color:#fff
    class Awareness,Consideration,Decision,Action,PostAction phase
```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Solicitud Completa de Cambio de Nombre con Validación Exitosa

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor1["Propietario"] --> Act1["Inicia proceso de<br/>solicitud de cambio<br/>de nombre oficial"]
    Act1 --> System["HAYATE System"]
    System --> Act2["Valida autenticacion<br/>con MFA"]
    Act2 --> Actor1
    Actor1 --> Act3["Proporciona nuevo<br/>nombre y justificacion"]
    Act3 --> System
    System --> Act4["Valida formato<br/>(longitud, caracteres)"]
    Act4 --> System
    System --> Act5["Valida contra lista negra"]
    Act5 --> System
    System --> Act6["Valida prefijo de criadero"]
    Act6 --> System
    System --> Act7["Cifra justificacion<br/>con AES-256-GCM"]
    Act7 --> System
    System --> Act8["Verifica unicidad local"]
    Act8 --> System
    System --> Act9["Verifica disponibilidad<br/>en Stud Book"]
    Act9 --> System2["Stud Book API"]
    System2 --> Act10["Confirma disponibilidad"]
    Act10 --> System
    System --> Act11["Crea solicitud de cambio"]
    Act11 --> System
    System --> Act12["Registra en audit trail<br/>con PQC + LTV"]
    Act12 --> System3["KIZUSHI"]
    System3 --> Act13["Sella con firma PQC"]
    Act13 --> System
    System --> Act14["Emite eventos de dominio"]
    Act14 --> System
    System --> Act15["Sincroniza con Stud Book"]
    Act15 --> System2
    System2 --> Act16["Confirma sincronizacion"]
    Act16 --> System
    System --> Act17["Notifica a stakeholders"]
    Act17 --> Actor1
    Actor1 --> Act18["Recibe confirmacion"]

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor1 actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10,Act11,Act12,Act13,Act14,Act15,Act16,Act17,Act18 activity
    class System,System2,System3 system
```

**Narrativa:**
1. Propietario inicia proceso de solicitud de cambio de nombre oficial
2. HAYATE valida autenticación con MFA
3. Propietario proporciona nuevo nombre y justificación
4. HAYATE valida formato (longitud, caracteres)
5. HAYATE valida contra lista negra
6. HAYATE valida prefijo de criadero
7. HAYATE cifra justificación con AES-256-GCM
8. HAYATE verifica unicidad local
9. HAYATE verifica disponibilidad en Stud Book
10. Stud Book API confirma disponibilidad
11. HAYATE crea solicitud de cambio
12. HAYATE registra en audit trail con PQC + LTV
13. KIZUSHI sella con firma PQC
14. HAYATE emite eventos de dominio
15. HAYATE sincroniza con Stud Book
16. Stud Book API confirma sincronización
17. HAYATE notifica a stakeholders
18. Propietario recibe confirmación

### 10.2. Historia 2: Fallback a Validación Local cuando Stud Book no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    System1["HAYATE System"] --> Act1["Solicita verificacion<br/>de disponibilidad a Stud Book"]
    Act1 --> System2["Stud Book API"]
    System2 --> Act2["No responde"]
    Act2 --> System1
    System1 --> Act3["Detecta que Stud Book no esta disponible"]
    Act3 --> System1
    System1 --> Act4["Activa fallback a validacion local"]
    Act4 --> System1
    System1 --> Act5["Marca solicitud como Pendiente<br/>de Validacion Externa"]
    Act5 --> System1
    System1 --> Act6["Programa job de reintento<br/>con backoff exponencial"]
    Act6 --> System1
    System1 --> Act7["Notifica al Propietario"]
    Act7 --> Actor["Propietario"]
    Actor --> Act8["Recibe notificacion"]

    classDef system fill:#f39c12,stroke:#d35400,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef actor fill:#3498db,stroke:#2980b9,color:#fff

    class System1,System2 system
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8 activity
    class Actor actor
```

### 10.3. Historia 3: Reconciliación Periódica con Stud Book

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Cron["CronScheduler<br/>(cada 24h)"] --> Act1["Inicia reconciliacion"]
    Act1 --> System1["ReconciliationService"]
    System1 --> Act2["Obtiene nombres pendientes"]
    Act2 --> System1
    System1 --> Act3["Detecta inconsistencias"]
    Act3 --> System1
    System1 --> Act4["Verifica estado con Stud Book"]
    Act4 --> System2["Stud Book API"]
    System2 --> Act5["Retorna estado"]
    Act5 --> System1
    System1 --> Act6["Resuelve inconsistencias"]
    Act6 --> System1
    System1 --> Act7["Registra en audit trail"]
    Act7 --> System3["KIZUSHI"]
    System3 --> Act8["Sella con PQC + LTV"]
    Act8 --> System1
    System1 --> Act9["Notifica al Administrador"]
    Act9 --> Actor["Administrador"]
    Actor --> Act10["Recibe reporte"]

    classDef system fill:#f39c12,stroke:#d35400,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef actor fill:#3498db,stroke:#2980b9,color:#fff

    class Cron,System1,System2,System3 system
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10 activity
    class Actor actor
```

### 10.4. Historia 4: Gestión de Alias Interno

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Coordinador"] --> Act1["Selecciona equino<br/>y solicita Agregar Alias"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Valida formato del alias"]
    Act2 --> System1
    System1 --> Act3["Valida contra lista negra"]
    Act3 --> System1
    System1 --> Act4["Valida unicidad en tenant"]
    Act4 --> System1
    System1 --> Act5["Valida limite de 5 alias activos"]
    Act5 --> System1
    System1 --> Act6["Registra alias como activo"]
    Act6 --> System1
    System1 --> Act7["Registra en audit trail"]
    Act7 --> System2["KIZUSHI"]
    System2 --> Act8["Sella con PQC + LTV"]
    Act8 --> System1
    System1 --> Act9["Notifica al Coordinador"]
    Act9 --> Actor
    Actor --> Act10["Recibe confirmacion"]

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10 activity
    class System1,System2 system
```

### 10.5. Historia 5: Consulta de Historial Inmutable

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Propietario"] --> Act1["Selecciona equino"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Solicita Ver Historial<br/>de Nombres"]
    Act2 --> System1
    System1 --> Act3["Valida permisos de lectura"]
    Act3 --> System1
    System1 --> Act4["Recupera historial desde BD"]
    Act4 --> System1
    System1 --> Act5["Verifica firmas PQC de cada entrada"]
    Act5 --> System2["KIZUSHI"]
    System2 --> Act6["Confirma validez de firmas"]
    Act6 --> System1
    System1 --> Act7["Muestra historial completo"]
    Act7 --> Actor
    Actor --> Act8["Visualiza timeline de cambios"]

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8 activity
    class System1,System2 system
```

### 10.6. Historia 6: Integración Bidireccional con Stud Book

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Propietario"] --> Act1["Solicita cambio de nombre"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Solicita verificacion<br/>de disponibilidad a Stud Book"]
    Act2 --> System2["Stud Book API"]
    System2 --> Act3["Verifica disponibilidad"]
    Act3 --> System1
    System1 --> Act4["Crea solicitud de cambio"]
    Act4 --> System1
    System1 --> Act5["Sincroniza cambio con Stud Book"]
    Act5 --> System2
    System2 --> Act6["Registra cambio oficialmente"]
    Act6 --> System1
    System1 --> Act7["Emite eventos de dominio"]
    Act7 --> System1
    System1 --> Act8["Stud Book consume eventos"]
    Act8 --> System2
    System1 --> Act9["Retorna confirmacion"]
    Act9 --> Actor

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9 activity
    class System1,System2 system
```

---

## 11. Example Mapping

### 11.1. Regla: Longitud del Nombre

**Regla:** El nombre debe tener entre 2 y 50 caracteres.

| Ejemplo | Longitud | Resultado |
|---------|----------|-----------|
| **Válido** | 2 caracteres | ✅ Aceptado |
| **Válido** | 25 caracteres | ✅ Aceptado |
| **Válido** | 50 caracteres | ✅ Aceptado (límite) |
| **Inválido** | 1 carácter | ❌ Rechazado: "Longitud mínima es 2 caracteres" |
| **Inválido** | 51 caracteres | ❌ Rechazado: "Longitud máxima es 50 caracteres" |

**Preguntas abiertas:**
- ¿Qué pasa si el nombre tiene espacios al inicio o final? → Trim automático
- ¿Se pueden usar caracteres Unicode? → Solo ASCII (A-Z, a-z, 0-9, espacio, guion)

---

### 11.2. Regla: Caracteres Permitidos

**Regla:** Solo se permiten letras (A-Z, a-z), números (0-9), espacios y guiones (-).

| Ejemplo | Caracteres | Resultado |
|---------|-----------|-----------|
| **Válido** | "HF Esperanza" | ✅ Aceptado |
| **Válido** | "El-Rapido" | ✅ Aceptado |
| **Válido** | "Estrella 2020" | ✅ Aceptado |
| **Inválido** | "Esperanza@2020" | ❌ Rechazado: "Caracter @ no permitido" |
| **Inválido** | "El_Rápido" | ❌ Rechazado: "Caracteres especiales no permitidos" |

**Preguntas abiertas:**
- ¿Se pueden usar acentos? → No, solo ASCII
- ¿Se permiten guiones bajos? → No, solo guiones

---

### 11.3. Regla: Lista Negra de Palabras

**Regla:** El nombre no puede contener palabras de la lista negra (reservadas, ofensivas, marcas).

| Ejemplo | Palabra | Categoría | Resultado |
|---------|---------|-----------|-----------|
| **Válido** | "HF Esperanza" | — | ✅ Aceptado |
| **Inválido** | "SOLD TEST" | Reservada | ❌ Rechazado: "Palabra reservada: SOLD" |
| **Inválido** | "UNKNOWN NAME" | Reservada | ❌ Rechazado: "Palabra reservada: UNKNOWN" |
| **Inválido** | "ADIDAS HORSE" | Marca | ❌ Rechazado: "Palabra prohibida: ADIDAS" |
| **Inválido** | "HORSE OFFENSIVE" | Ofensiva | ❌ Rechazado: "Palabra ofensiva detectada" |

**Preguntas abiertas:**
- ¿Quién mantiene la lista negra? → Domain Expert + Legal
- ¿Se puede actualizar la lista negra? → Sí, con versionado

---

### 11.4. Regla: Unicidad en Año de Nacimiento

**Regla:** Un nombre oficial no puede estar registrado previamente para otro equino nacido en el mismo año en el mismo Stud Book.

| Ejemplo | Nombre | Año | Stud Book | Resultado |
|---------|--------|-----|-----------|-----------|
| **Válido** | "HF Esperanza" | 2020 | WAHO | ✅ Aceptado |
| **Válido** | "HF Esperanza" | 2021 | WAHO | ✅ Aceptado (diferente año) |
| **Inválido** | "HF Esperanza" | 2020 | WAHO | ❌ Rechazado: "Nombre ya registrado en 2020" |
| **Válido** | "HF Esperanza" | 2020 | JockeyClub | ✅ Aceptado (diferente Stud Book) |

**Preguntas abiertas:**
- ¿Qué pasa si Stud Book no responde? → Fallback a "Pendiente de Validación Externa"
- ¿Cuánto tiempo tarda la verificación? → < 2000ms (timeout)

---

### 11.5. Regla: Prefijo de Criadero

**Regla:** Si el equino tiene un criadero registrado, el nombre debe comenzar con el prefijo del criadero seguido de un espacio.

| Ejemplo | Criadero | Prefijo | Nombre | Resultado |
|---------|----------|---------|--------|-----------|
| **Válido** | Haras F | HF | "HF Esperanza" | ✅ Aceptado |
| **Inválido** | Haras F | HF | "Esperanza" | ❌ Rechazado: "Falta prefijo HF" |
| **Inválido** | Haras F | HF | "HFEsperanza" | ❌ Rechazado: "Falta espacio después del prefijo" |
| **Válido** | Sin criadero | — | "Esperanza" | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Se pueden tener múltiples prefijos? → No, solo uno
- ¿El prefijo es obligatorio? → Solo si el equino tiene criadero registrado

---

### 11.6. Regla: Justificación Obligatoria

**Regla:** Cualquier cambio de nombre oficial requiere una justificación escrita de al menos 50 caracteres.

| Ejemplo | Longitud | Resultado |
|---------|----------|-----------|
| **Válido** | 50 caracteres | ✅ Aceptado (límite) |
| **Válido** | 500 caracteres | ✅ Aceptado |
| **Válido** | 1000 caracteres | ✅ Aceptado (límite) |
| **Inválido** | 49 caracteres | ❌ Rechazado: "Justificación debe tener al menos 50 caracteres" |
| **Inválido** | 1001 caracteres | ❌ Rechazado: "Justificación no puede exceder 1000 caracteres" |

**Preguntas abstractas:**
- ¿Qué pasa si la justificación es muy larga? → Limitar a 1000 caracteres
- ¿Cómo se protege la justificación? → Cifrado AES-256-GCM

---

### 11.7. Regla: Límite de Alias

**Regla:** Un equino puede tener un máximo de 5 alias activos simultáneamente.

| Ejemplo | Alias Activos | Resultado |
|---------|---------------|-----------|
| **Válido** | 0 alias | ✅ Aceptado |
| **Válido** | 4 alias | ✅ Aceptado |
| **Válido** | 5 alias | ✅ Aceptado (límite) |
| **Inválido** | 6 alias | ❌ Rechazado: "Máximo 5 alias activos permitidos" |

**Preguntas abiertas:**
- ¿Qué pasa si se desactiva un alias? → Se puede agregar uno nuevo
- ¿Los alias desactivados cuentan para el límite? → No

---

### 11.8. Regla: Unicidad de Alias Interno

**Regla:** Un alias no puede estar activo para más de un equino dentro del mismo tenant/santuario al mismo tiempo.

| Ejemplo | Alias | Tenant | Otro Equino | Resultado |
|---------|-------|--------|-------------|-----------|
| **Válido** | "Esperanza" | tenant-123 | — | ✅ Aceptado |
| **Inválido** | "Esperanza" | tenant-123 | Equino 456 (activo) | ❌ Rechazado: "Alias ya en uso" |
| **Válido** | "Esperanza" | tenant-123 | Equino 456 (desactivado) | ✅ Aceptado |
| **Válido** | "Esperanza" | tenant-456 | Equino 789 (activo en otro tenant) | ✅ Aceptado |

**Preguntas abstractas:**
- ¿Qué pasa si el alias se desactiva? → Se puede reutilizar
- ¿La unicidad es por tenant o global? → Por tenant

---

### 11.9. Regla: Protección de Justificaciones (GDPR Art. 5 y 16)

**Regla:** Las justificaciones deben protegerse con cifrado AES-256-GCM y audit trail específico.

| Ejemplo | Protección | Resultado |
|---------|-----------|-----------|
| **Válido** | Justificación cifrada con AES-256-GCM | ✅ Protegida |
| **Válido** | Audit trail específico | ✅ Trazabilidad completa |
| **Inválido** | Justificación en texto plano | ❌ Violación GDPR Art. 5 |
| **Inválido** | Audit trail incompleto | ❌ Violación GDPR Art. 16 |

**Preguntas abstractas:**
- ¿Quién tiene acceso a las claves de cifrado? → Solo sistemas autorizados
- ¿Cómo se maneja la rotación de claves? → KMS + HSM

---

### 11.10. Regla: Historial Inmutable con Preservación de Versiones

**Regla:** El historial de nombres debe preservarse de forma inmutable con todas las versiones anteriores.

| Ejemplo | Historial | Resultado |
|---------|-----------|-----------|
| **Válido** | Versión anterior preservada | ✅ Historial completo |
| **Válido** | Snapshot de versión | ✅ Restauración posible |
| **Inválido** | Versión anterior eliminada | ❌ Rechazado: "Historial debe preservarse" |
| **Inválido** | Sin snapshot | ❌ Rechazado: "Snapshot obligatorio" |

**Preguntas abstractas:**
- ¿Cuántas versiones se preservan? → Todas (ilimitado)
- ¿Se pueden restaurar versiones anteriores? → Sí, con permisos adecuados

---

## 12. Impact Mapping

### 12.1. Impact Map del UC09

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Why["Objetivo de Negocio"]
        Goal["Gestionar nombres y alias<br/>de equinos con integridad,<br/>trazabilidad y compliance<br/>regulatorio"]
    end

    subgraph Who["Actores"]
        Prop["Propietarios"]
        Coord["Coordinadores"]
        WAHO["WAHO<br/>(regulador)"]
        SENASA["SENASA<br/>(regulador)"]
        StudBook["Stud Books<br/>(regulador)"]
        Auditor["Auditores<br/>(compliance)"]
    end

    subgraph How["Impactos en Comportamiento"]
        H1["Solicitar cambios de nombre"]
        H2["Gestionar alias internos"]
        H3["Validar nombres con reglas"]
        H4["Verificar unicidad con Stud Book"]
        H5["Proporcionar justificacion"]
        H6["Autenticarse con MFA"]
        H7["Consultar historial"]
        H8["Recibir notificaciones"]
        H9["Generar reportes"]
        H10["Proteger justificaciones<br/>(GDPR Art. 5 y 16)"]
    end

    subgraph What["Entregables"]
        UC09["UC09: Gestion de Nombres"]
        NombreCoord["NombreCoordinator"]
        ValNombres["ValidadorNombres"]
        GestorLN["GestorListaNegra"]
        GestorJust["GestorJustificaciones"]
        GestorSol["GestorSolicitudes"]
        GestorHist["GestorHistorial"]
        GestorAlias["GestorAlias"]
        SyncSB["SincronizadorStudBook"]
        AuditMgr["AuditTrailManager"]
        MFAVal["MFAValidator"]
        SBInt["StudBookIntegration"]
        Reconciliation["ReconciliationService"]
    end

    Goal --> Prop
    Goal --> Coord
    Goal --> WAHO
    Goal --> SENASA
    Goal --> StudBook
    Goal --> Auditor

    Prop --> H1
    Prop --> H5
    Prop --> H6
    Prop --> H7
    Coord --> H2
    Coord --> H3
    Coord --> H8
    WAHO --> H3
    SENASA --> H8
    StudBook --> H4
    Auditor --> H9
    Auditor --> H10

    H1 --> UC09
    H2 --> UC09
    H3 --> UC09
    H4 --> UC09
    H5 --> UC09
    H6 --> UC09
    H7 --> UC09
    H8 --> UC09
    H9 --> UC09
    H10 --> UC09

    UC09 --> NombreCoord
    UC09 --> ValNombres
    UC09 --> GestorLN
    UC09 --> GestorJust
    UC09 --> GestorSol
    UC09 --> GestorHist
    UC09 --> GestorAlias
    UC09 --> SyncSB
    UC09 --> AuditMgr
    UC09 --> MFAVal
    UC09 --> SBInt
    UC09 --> Reconciliation

    classDef goal fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef who fill:#3498db,stroke:#2980b9,color:#fff
    classDef how fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef what fill:#f39c12,stroke:#d35400,color:#fff

    class Goal goal
    class Prop,Coord,WAHO,SENASA,StudBook,Auditor who
    class H1,H2,H3,H4,H5,H6,H7,H8,H9,H10 how
    class UC09,NombreCoord,ValNombres,GestorLN,GestorJust,GestorSol,GestorHist,GestorAlias,SyncSB,AuditMgr,MFAVal,SBInt,Reconciliation what
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Gestionar nombres** | Propietario | Solicitar cambios de nombre | NombreCoordinator, GestorSolicitudes | 100% de cambios gestionados |
| **Gestionar alias** | Coordinador | Gestionar alias internos | GestorAlias | 100% de alias gestionados |
| **Validar nombres** | Coordinador, WAHO | Validar nombres con reglas | ValidadorNombres, GestorListaNegra | 100% de nombres validados |
| **Verificar unicidad** | Stud Book | Verificar unicidad con Stud Book | SincronizadorStudBook, StudBookIntegration | 95% de unicidad verificada |
| **Justificar cambios** | Propietario | Proporcionar justificación | GestorJustificaciones | 100% de justificaciones proporcionadas |
| **Autenticar cambios** | Propietario | Autenticarse con MFA | MFAValidator | 100% de autenticaciones con MFA |
| **Consultar historial** | Propietario, Coordinador | Consultar historial | GestorHistorial | 100% de historiales consultables |
| **Notificar cambios** | Propietario, Coordinador | Recibir notificaciones | NotificationService | 100% de notificaciones enviadas |
| **Generar reportes** | Auditor | Generar reportes | AuditTrailManager | 100% de reportes generados |
| **Proteger justificaciones** | Auditor | Proteger justificaciones (GDPR) | GestorJustificaciones | 100% de justificaciones protegidas |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph External["Entidades Externas"]
        Prop["Propietario"]
        Coord["Coordinador"]
        Auditor["Auditor"]
        WAHO["WAHO"]
        SENASA["SENASA"]
        StudBook["Stud Book"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA03["UMA-03"]
        UMA04["UMA-04"]
    end

    subgraph HAYATE["HAYATE<br/>UMA + Validation Services + Job Services + Reconciliation"]
        Process["Proceso de Gestion<br/>de Nombres y Alias"]
    end

    Prop -->|"Datos de gestion<br/>Solicitudes de cambio<br/>Justificaciones"| Process
    Coord -->|"Datos de gestion<br/>Solicitudes de alias<br/>Validaciones"| Process
    Auditor -->|"Solicitudes de reportes<br/>Consultas de audit"| Process
    WAHO -->|"Reglas de nomenclatura"| Process
    StudBook -->|"Confirmaciones de disponibilidad<br/>Confirmaciones de sincronizacion"| Process

    Process -->|"Confirmaciones de gestion<br/>Reportes<br/>Notificaciones"| Prop
    Process -->|"Confirmaciones de gestion<br/>Reportes<br/>Audit trail"| Coord
    Process -->|"Reportes de auditoria<br/>Audit trail"| Auditor

    Process -->|"Consultas de reglas"| WAHO
    WAHO -->|"Reglas actualizadas"| Process

    Process -->|"Notificaciones de cambio"| SENASA
    SENASA -->|"Confirmaciones de notificacion"| Process

    Process -->|"Solicitudes de verificacion<br/>Solicitudes de sincronizacion"| StudBook
    StudBook -->|"Resultados de verificacion<br/>Confirmaciones de sincronizacion"| Process

    Process -->|"Solicitudes de actualizacion"| UMA01
    UMA01 -->|"Confirmaciones de actualizacion"| Process

    Process -->|"Solicitudes de actualizacion"| UMA02
    UMA02 -->|"Confirmaciones de actualizacion"| Process

    Process -->|"Solicitudes de regularizacion"| UMA03
    UMA03 -->|"Confirmaciones de regularizacion"| Process

    Process -->|"Solicitudes de actualizacion de IDs"| UMA04
    UMA04 -->|"Confirmaciones de actualizacion"| Process

    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff

    class Prop,Coord,Auditor,WAHO,SENASA,StudBook,UMA01,UMA02,UMA03,UMA04 external
    class Process process
```

### 13.2. DFD Level 1 (Detailed)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph External["Entidades Externas"]
        Prop["Propietario"]
        Coord["Coordinador"]
        Auditor["Auditor"]
        WAHO["WAHO"]
        SENASA["SENASA"]
        StudBook["Stud Book"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA03["UMA-03"]
        UMA04["UMA-04"]
    end

    subgraph Processes["Procesos"]
        P1["1.0<br/>Validar Autenticacion"]
        P2["2.0<br/>Validar Permisos"]
        P3["3.0<br/>Validar Nombre"]
        P4["4.0<br/>Validar Lista Negra"]
        P5["5.0<br/>Validar Prefijo"]
        P6["6.0<br/>Validar Justificacion"]
        P7["7.0<br/>Cifrar Justificacion"]
        P8["8.0<br/>Verificar Unicidad Local"]
        P9["9.0<br/>Verificar Unicidad Global"]
        P10["10.0<br/>Crear Solicitud"]
        P11["11.0<br/>Registrar en Historial"]
        P12["12.0<br/>Sellar con PQC + LTV"]
        P13["13.0<br/>Emitir Eventos"]
        P14["14.0<br/>Sincronizar con Stud Book"]
        P15["15.0<br/>Notificar Stakeholders"]
        P16["16.0<br/>Notificar SENASA"]
        P17["17.0<br/>Actualizar UMA-01/02/03/04"]
        P18["18.0<br/>Generar Reporte"]
        P19["19.0<br/>Reconciliar con Stud Book"]
        P20["20.0<br/>Gestionar Alias"]
    end

    subgraph DataStores["Almacenes de Datos"]
        D1[("D1:<br/>PostgreSQL")]
        D2[("D2:<br/>Redis Cache")]
        D3[("D3:<br/>Kafka")]
        D4[("D4:<br/>S3 WORM")]
        D5[("D5:<br/>KIZUSHI")]
        D6[("D6:<br/>Lista Negra")]
    end

    Prop -->|"Token JWT"| P1
    Coord -->|"Token JWT"| P1
    Auditor -->|"Token JWT"| P1

    P1 --> D2
    D2 --> P1
    P1 --> P2

    P2 --> P3
    P3 --> WAHO
    WAHO --> P3
    P3 --> P4

    P4 --> D6
    D6 --> P4
    P4 --> P5

    P5 --> P6
    P6 --> P7

    P7 --> P8
    P8 --> D1
    D1 --> P8

    P8 --> P9
    P9 --> StudBook
    StudBook --> P9

    P9 --> P10
    P10 --> P11

    P11 --> D1
    D1 --> P11

    P11 --> P12
    P12 --> D5
    D5 --> P12
    P12 --> D4
    D4 --> P12

    P12 --> P13
    P13 --> D3
    D3 --> P13

    P13 --> P14
    P14 --> StudBook
    StudBook --> P14

    P14 --> P15
    P15 --> Prop
    P15 --> Coord
    P15 --> Auditor

    P15 --> P16
    P16 --> SENASA
    SENASA --> P16

    P16 --> P17
    P17 --> UMA01
    UMA01 --> P17
    P17 --> UMA02
    UMA02 --> P17
    P17 --> UMA03
    UMA03 --> P17
    P17 --> UMA04
    UMA04 --> P17

    P17 --> P18
    P18 --> Auditor

    P18 --> P19
    P19 --> StudBook
    StudBook --> P19

    P19 --> P20
    P20 --> Coord

    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef datastore fill:#f39c12,stroke:#d35400,color:#fff

    class Prop,Coord,Auditor,WAHO,SENASA,StudBook,UMA01,UMA02,UMA03,UMA04 external
    class P1,P2,P3,P4,P5,P6,P7,P8,P9,P10,P11,P12,P13,P14,P15,P16,P17,P18,P19,P20 process
    class D1,D2,D3,D4,D5,D6 datastore
```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | Propietario/Coordinador/Auditor | HAYATE | Datos de gestión, solicitudes de cambio, justificaciones | Por solicitud | ~1KB | 🔴 Crítico |
| **F02** | HAYATE | SENASA | Notificaciones de cambio | Por cambio | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | Stud Book | Solicitudes de verificación, solicitudes de sincronización | Por cambio | ~1KB | 🟢 Público |
| **F04** | HAYATE | UMA-01/02/03/04 | Solicitudes de actualización | Por cambio | ~500B | 🟠 Restringido |
| **F05** | HAYATE | PostgreSQL | Nombres, alias, historial, solicitudes, justificaciones | Por gestión | ~10KB | 🟠 Restringido |
| **F06** | HAYATE | Kafka | Eventos de dominio | Por gestión | ~3KB | 🟠 Restringido |
| **F07** | HAYATE | KIZUSHI | Sellado de eventos | Por gestión | ~10KB | 🔴 Crítico |
| **F08** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por gestión | ~50KB | 🔴 Crítico |
| **F09** | WAHO | HAYATE | Reglas de nomenclatura | Periódico | ~5KB | 🟢 Público |
| **F10** | Stud Book | HAYATE | Confirmaciones de disponibilidad, confirmaciones de sincronización | Por cambio | ~1KB | 🟢 Público |
| **F11** | HAYATE | Redis | Cache, circuit breakers, locks | Por gestión | ~1KB | 🟡 Confidencial |
| **F12** | HAYATE | Lista Negra | Lista de palabras prohibidas | Por validación | ~10KB | 🟡 Confidencial |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Datos del Propietario/Coordinador/Auditor | 🔴 Crítico | Encryption in transit, access control |
| **F02** | Datos de cambio | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | Datos de cambio | 🟢 Público | Public data, no special controls |
| **F04** | Datos de actualización | 🟠 Restringido | Encryption, minimal disclosure |
| **F05** | Todos los datos de gestión | 🟠 Restringido | Encryption at rest, RLS, access control |
| **F06** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **F07** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **F08** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **F09** | Reglas de nomenclatura | 🟢 Público | Public data, no special controls |
| **F10** | Confirmaciones | 🟢 Público | Public data, no special controls |
| **F11** | Cache data | 🟡 Confidencial | Encryption, access control |
| **F12** | Lista negra | 🟡 Confidencial | Access control |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-018 | RNF-001 a RNF-003 | 100% |
| **C4 Containers** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |
| **C4 Components** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |
| **C4 Code** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |
| **Event Storming** | RF-001 a RF-018 | RNF-004, RNF-009, RNF-010 | 100% |
| **User Journey (Propietario)** | RF-001, RF-004, RF-014, RF-016, RF-017 | RNF-006, RNF-007, RNF-008 | 28% |
| **User Journey (Coordinador)** | RF-002, RF-003, RF-005, RF-006 | RNF-007, RNF-008 | 22% |
| **Domain Storytelling** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |
| **Example Mapping** | RF-007 a RF-014, RF-016 | RNF-001, RNF-005, RNF-006, RNF-009 | 67% |
| **Impact Mapping** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |
| **Data Flow** | RF-001 a RF-018 | RNF-004 a RNF-006 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ⚠️ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Propietario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Coordinador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **Domain Storytelling** | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| **Example Mapping** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ |
| **Impact Mapping** | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Principal audiencia, ⚠️ = Audiencia secundaria, ❌ = No relevante

---

## 15. Trazabilidad

### 15.1. Trazabilidad hacia Atrás

| Artefacto | Origen |
|-----------|--------|
| **C4 Context** | `02_Use_Case_Diagram.md` (actores y sistemas) |
| **C4 Containers** | `06_Robustness_Diagram.md` (componentes BCE) |
| **C4 Components** | `08_Final_Class_Design.md` (clases) |
| **C4 Code** | `08_Final_Class_Design.md` (código TypeScript) |
| **Event Storming** | `03_Activity_Diagram.md` (flujos) + `07_Domain_Events_Contract.md` (eventos) |
| **User Journey** | `12_UX_Flows_and_Wireframes.md` (flujos UX) |
| **Domain Storytelling** | `01_Requirements_Specification.md` (requisitos) |
| **Example Mapping** | `03_Business_Rules_Catalog.md` (reglas de negocio) |
| **Impact Mapping** | `Product_Vision.md` (visión de producto) |
| **Data Flow** | `05_Data_Dictionary.md` (estructura de datos) + `10_Privacy_Retention_LegalHold.md` (privacidad) |

### 15.2. Trazabilidad hacia Adelante

| Artefacto | Destino |
|-----------|---------|
| **C4 Context** | `Integration_Guide.md` (integraciones externas) |
| **C4 Containers** | `Disaster_Recovery_Plan.md` (infraestructura) |
| **C4 Components** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **C4 Code** | Repositorio de código (implementación) |
| **Event Storming** | `07_Domain_Events_Contract.md` (contratos de eventos) |
| **User Journey** | `12_UX_Flows_and_Wireframes.md` (diseño UX) |
| **Domain Storytelling** | `01_Requirements_Specification.md` (validación de requisitos) |
| **Example Mapping** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Impact Mapping** | `08_MVP_Roadmap_and_Release_Plan.md` (roadmap) |
| **Data Flow** | `10_Privacy_Retention_LegalHold.md` (privacidad de datos) + `11_UC_Specific_Security_Threats.md` (amenazas) |

### 15.3. Matriz de Trazabilidad Completa

| Artefacto | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-----------|-----|------|--------|------|---------|-------|
| **C4 Context** | RF-001 a RF-018 | RNF-001 a RNF-003 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-018 | RNF-001 a RNF-010 | — | — | — | — |
| **C4 Components** | RF-001 a RF-018 | RNF-001 a RNF-010 | — | — | — | — |
| **C4 Code** | RF-001 a RF-018 | RNF-001 a RNF-010 | — | — | — | — |
| **Event Storming** | RF-001 a RF-018 | RNF-004, RNF-009, RNF-010 | BR-UMA-09-001 a BR-UMA-09-010 | — | 10 eventos | UMA-09-T-I-* |
| **User Journey (Propietario)** | RF-001, RF-004, RF-014, RF-016, RF-017 | RNF-006, RNF-007, RNF-008 | BR-UMA-09-007 | POST /v1/nombres/{id}/cambiar | — | UMA-09-T-E-02 |
| **User Journey (Coordinador)** | RF-002, RF-003, RF-005, RF-006 | RNF-007, RNF-008 | BR-UMA-09-008, BR-UMA-09-009 | POST /v1/alias | — | UMA-09-T-E-03 |
| **Domain Storytelling** | RF-001 a RF-018 | RNF-001 a RNF-010 | BR-UMA-09-001 a BR-UMA-09-010 | POST/GET/PATCH/DELETE /v1/nombres/* | Todos | UMA-09-T-* |
| **Example Mapping** | RF-007 a RF-014, RF-016 | RNF-001, RNF-005, RNF-006, RNF-009 | BR-UMA-09-001 a BR-UMA-09-007 | POST/GET/PATCH/DELETE /v1/nombres/* | — | UMA-09-T-U-* |
| **Impact Mapping** | RF-001 a RF-018 | RNF-001 a RNF-010 | — | POST/GET/PATCH/DELETE /v1/nombres/* | Todos | — |
| **Data Flow** | RF-001 a RF-018 | RNF-004 a RNF-006 | — | POST/GET/PATCH/DELETE /v1/nombres/* | Todos | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-09-001: C4 Model con Validation Services y Job Services como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los Validation Services y Job Services son componentes críticos que merecen visibilidad propia en la arquitectura.
- **Decisión**: Modelar Validation Services y Job Services como contenedores separados en C4 Level 2, con sus propios componentes específicos.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de validación y procesamiento asíncrono
  - ✅ Fácil evolución independiente de cada servicio
  - ✅ Mejor comunicación con stakeholders
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces de validación y jobs

### 16.2. ADR-MA-09-002: Event Storming con Focus en Validación Multi-Nivel y Sincronización Asíncrona

- **Estado**: ✅ Accepted
- **Contexto:** UC09 implica un proceso completo de gestión de nombres con validación multi-nivel, verificación externa con Stud Book, justificación obligatoria, MFA y sincronización asíncrona.
- **Decisión**: Incluir eventos de validación y sincronización asíncrona (NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado, AliasDesactivado, NombreDesactivado, NombreReactivado, ReconciliacionCompletada) como parte central del Event Storming.
- **Consecuencias**:
  - ✅ Visibilidad completa del proceso de gestión de nombres
  - ✅ Identificación temprana de puntos de fallo regulatorio
  - ✅ Mejor diseño de fallbacks
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en validación y sincronización
  - ⚠️ Necesita validación con Legal y Compliance

### 16.3. ADR-MA-09-003: User Journey Maps con 2 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Propietario y Coordinador tienen necesidades y contextos muy diferentes para gestionar nombres de equinos.
- **Decisión**: Crear 2 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias**:
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 2x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-09-004: Domain Storytelling con Focus en Validación y Sincronización

- **Estado**: ✅ Accepted
- **Contexto:** UC09 maneja procesos complejos de validación multi-nivel y sincronización con Stud Book.
- **Decisión**: Incluir consideraciones de validación y sincronización explícitas en cada historia de dominio, con énfasis en validación con WAHO, verificación con Stud Book y emisión de certificados.
- **Consecuencias**:
  - ✅ Validación y sincronización integradas desde el diseño
  - ✅ Cumplimiento de WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346
  - ✅ Mejor comunicación con Legal y Compliance
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en validación y sincronización
  - ⚠️ Necesita validación con Legal y Compliance

### 16.5. ADR-MA-09-005: Example Mapping con Reglas de Validación y Sincronización Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC09 tiene reglas de negocio únicas (longitud, caracteres, lista negra, unicidad, prefijo, justificación, límite de alias, unicidad de alias) que no existen en otros UCs.
- **Decisión**: Crear examples específicos para cada regla de validación y sincronización única de UC09, con énfasis en edge cases de compliance.
- **Consecuencias**:
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC09
  - ✅ Detección temprana de ambigüedades regulatorias
  - ⚠️ Requiere tiempo de workshop con Legal y Compliance
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios

### 16.6. ADR-MA-09-006: Impact Mapping con Métricas de Validación y Sincronización

- **Estado**: ✅ Accepted
- **Contexto:** UC09 tiene objetivos de validación y sincronización explícitos (100% nombres gestionados, 95% validación con WAHO, 100% notificaciones a SENASA y Stud Books, 100% audit trail inmutable, 100% protección de justificaciones) que deben medirse.
- **Decisión**: Incluir métricas de validación y sincronización en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias**:
  - ✅ Alineación clara con objetivos de validación y sincronización
  - ✅ Métricas de éxito de validación y sincronización definidas
  - ✅ Priorización basada en impacto regulatorio
  - ⚠️ Requiere participación de Legal y Compliance
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-09-007: Data Flow Diagram con Clasificación de Sensibilidad de Justificaciones

- **Estado**: ✅ Accepted
- **Contexto:** UC09 maneja datos con diferentes niveles de sensibilidad (justificaciones = 🔴 Crítico, nombres = 🟡 Confidencial, eventos sellados = 🔴 Crítico, LTV Archives = 🔴 Crítico).
- **Decisión**: Incluir clasificación de sensibilidad de justificaciones en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias**:
  - ✅ Visibilidad de flujos de datos de justificaciones
  - ✅ Identificación de puntos de control de compliance de justificaciones
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con Legal y DPO

### 16.8. ADR-MA-09-008: Circuit Breakers Explícitos en C4 Components

- **Estado**: ✅ Accepted
- **Contexto:** Los Stud Book APIs, SENASA API, WAHO API y UMA-01/02/03/04 pueden fallar o tener latencia alta, requiriendo circuit breakers.
- **Decisión**: Modelar circuit breakers explícitos en StudBookIntegration, SENASANotifier, WAHORules y UMAIntegration en C4 Level 3, con fallback a validación local, notificación diferida y reconciliación periódica respectivamente.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad adicional de implementación
  - ⚠️ Requiere monitoring de circuit breakers
  - ⚠️ Necesita job de reconciliación

### 16.9. ADR-MA-09-009: Fallback Manager como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** UC09 tiene 1 fallback específico: Stud Book asíncrono.
- **Decisión**: Modelar FallbackManager como componente dedicado con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de fallback
  - ✅ Fácil evolución independiente del fallback
  - ✅ Mejor monitoring de uso de fallback
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con otros componentes
  - ⚠️ Necesita alertas para fallos de fallback

### 16.10. ADR-MA-09-010: Reconciliation Service como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** UC09 requiere reconciliación periódica con Stud Book para detectar inconsistencias.
- **Decisión**: Modelar ReconciliationService como componente dedicado con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de reconciliación
  - ✅ Fácil evolución independiente de la reconciliación
  - ✅ Mejor monitoring de reconciliación
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con Stud Book
  - ⚠️ Necesita alertas para inconsistencias

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-09-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-09-002** | Event Storming sin participación de Legal y Compliance | 3 | 4 | 12 | Workshop obligatorio con Legal + Compliance + domain experts | Product Owner |
| **RISK-MA-09-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con Propietario/Coordinador + usability testing | UX Designer |
| **RISK-MA-09-004** | Example Mapping genera demasiados examples para reglas de validación y sincronización | 3 | 2 | 6 | Priorización de examples críticos + review con Legal y Compliance | QA Lead |
| **RISK-MA-09-005** | Impact Mapping no incluye métricas de validación y sincronización | 2 | 4 | 8 | Incluir Legal y Compliance en workshop de Impact Mapping | Product Owner |
| **RISK-MA-09-006** | Data Flow no considera flujos de justificaciones | 3 | 4 | 12 | Incluir Validation Services en DFD + validación con Legal y DPO | Security Engineer |
| **RISK-MA-09-007** | C4 Model no refleja complejidad de Validation Services y Job Services | 2 | 3 | 6 | Documentar Validation Services y Job Services en C4 Components + validation con architects | Architect |
| **RISK-MA-09-008** | Domain Storytelling no cubre casos de fallback y reconciliación | 2 | 4 | 8 | Incluir historias específicas de fallback y reconciliación + validation con Legal y Compliance | Business Analyst |
| **RISK-MA-09-009** | Stud Book APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | Integration Lead |
| **RISK-MA-09-010** | WAHO requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Legal Counsel |
| **RISK-MA-09-011** | Volumen de nombres mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-MA-09-012** | Nombres inconsistentes | 4 | 3 | 12 | Validación exhaustiva + reconciliación periódica | QA Lead |
| **RISK-MA-09-013** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-MA-09-014** | Pérdida de progreso en gestión | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-MA-09-015** | Justificaciones con datos personales expuestas | 2 | 5 | 10 | Cifrado AES-256-GCM + control de acceso + audit trail | DPO + Security Lead |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-09) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-09) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-09) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-09) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-09) | Interacciones |
| `08_Final_Class_Design.md` (UMA-09) | Diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Tests basados en ejemplos |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` | Objetivos de negocio para Impact Mapping |
| `Stakeholder_Map.md` | Actores para User Journey |
| `09_Cryptographic_Standards.md` | PQC + LTV en Event Storming |
| `10_Privacy_Framework.md` | Privacidad en Data Flow (GDPR Art. 5 y 16) |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 18.3. Estándares y Frameworks Externos

| Estándar/Framework | Autor/Organización | URL | Aplicación |
|--------------------|-------------------|-----|------------|
| **C4 Model** | Simon Brown | https://c4model.com/ | Arquitectura a múltiples niveles |
| **Event Storming** | Alberto Brandolini | https://www.eventstorming.com/ | Descubrimiento de eventos de dominio |
| **User Journey Mapping** | Various | https://www.nngroup.com/articles/customer-journey-mapping/ | Experiencia de usuario |
| **Domain Storytelling** | Henning Schwentner | https://domainstorytelling.org/ | Lenguaje ubicuo |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Reglas de negocio con ejemplos |
| **Impact Mapping** | Gojko Adzic | https://impactmapping.org/ | Alineación con negocio |
| **Data Flow Diagrams** | Yourdon & Coad | https://en.wikipedia.org/wiki/Data-flow_diagram | Flujos de datos |
| **Mermaid** | Mermaid.js | https://mermaid.js.org/ | Diagramas modernos |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |

### 18.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **C4 Model** | Structurizr, Mermaid, draw.io | Diagramas de arquitectura |
| **Event Storming** | Miro, Mural, sticky notes | Workshops colaborativos |
| **User Journey** | Figma, Miro, UXPressia | Mapas de experiencia |
| **Domain Storytelling** | Egon.io, draw.io | Historias de dominio |
| **Example Mapping** | Cucumber, Jira | Gestión de ejemplos |
| **Impact Mapping** | Miro, Impact Mapping tool | Mapas de impacto |
| **Data Flow** | draw.io, Lucidchart | Diagramas de flujo de datos |
| **Documentation** | Markdown, Git | Versionado de artefactos |
| **Legal Review** | Custom tools, Legal counsel | Validación regulatoria |
| **Compliance Auditing** | Custom tools, Compliance officers | Validación de compliance |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 2 User Journey Maps (Propietario, Coordinador), 6 Domain Stories, 10 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 10 ADRs y 15 riesgos |

---

## 20. Anexos

- **Anexo A:** C4 Model Diagrams en Mermaid (source code)
- **Anexo B:** Event Storming Board en Miro (link)
- **Anexo C:** User Journey Maps en Figma (link)
- **Anexo D:** Domain Storytelling Diagrams en draw.io (source)
- **Anexo E:** Example Mapping Cards (PDF)
- **Anexo F:** Impact Mapping en Miro (link)
- **Anexo G:** Data Flow Diagrams en Mermaid (source code)
- **Anexo H:** C4 Model Specification (https://c4model.com/)
- **Anexo I:** Event Storming Guide (https://www.eventstorming.com/)
- **Anexo J:** User Journey Mapping Guide (https://www.nngroup.com/articles/customer-journey-mapping/)
- **Anexo K:** Domain Storytelling Book (https://domainstorytelling.org/)
- **Anexo L:** Example Mapping Guide (https://cucumber.io/docs/communication/example-mapping/)
- **Anexo M:** Impact Mapping Book (https://impactmapping.org/)
- **Anexo N:** Data Flow Diagrams Guide (https://en.wikipedia.org/wiki/Data-flow_diagram)
- **Anexo O:** WAHO Naming Rules
- **Anexo P:** ISO 11784/11785 - Vinculación nombre-microchip
- **Anexo Q:** UELN Standard (WAHO)
- **Anexo R:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo S:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo T:** GDPR Art. 5 - Minimización de Datos
- **Anexo U:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo V:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo W:** Reglas de Nomenclatura de Stud Books
- **Anexo X:** Configuración de MFA
- **Anexo Y:** Plantilla de Justificación para Cambio de Nombre
- **Anexo Z:** Procedimiento de Fallback Asíncrono
- **Anexo AA:** Procedimiento de Reconciliación con Stud Book
- **Anexo AB:** Procedimiento de Recuperación ante Fallos
- **Anexo AC:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, legal, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-09. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>