# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Business Analysts, QA Leads, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (flowchart con subgraphs)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Robustez](#3-principios-de-diseño-del-diagrama-de-robustez)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Diagrama de Robustez Principal (BCE Completo)](#5-diagrama-de-robustez-principal-bce-completo)
- [6. Componentes Boundary (Interfaces)](#6-componentes-boundary-interfaces)
- [7. Componentes Control (Coordinadores)](#7-componentes-control-coordinadores)
- [8. Componentes Entity (Entidades de Dominio)](#8-componentes-entity-entidades-de-dominio)
- [9. Actores Externos](#9-actores-externos)
- [10. Reglas de Conexión BCE](#10-reglas-de-conexión-bce)
- [11. Matriz de Componentes vs. Requisitos](#11-matriz-de-componentes-vs-requisitos)
- [12. Matriz de Componentes vs. Actividades](#12-matriz-de-componentes-vs-actividades)
- [13. Matriz de Componentes vs. Estados](#13-matriz-de-componentes-vs-estados)
- [14. Flujos de Interacción Principales](#14-flujos-de-interacción-principales)
- [15. Consideraciones de Seguridad y Privacidad](#15-consideraciones-de-seguridad-y-privacidad)
- [16. Consideraciones de Performance](#16-consideraciones-de-performance)
- [17. Consideraciones Regulatorias, de Compliance y Éticas](#17-consideraciones-regulatorias-de-compliance-y-éticas)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Diagrama](#19-adrs-del-diagrama)
- [20. Riesgos Específicos](#20-riesgos-específicos)
- [21. Evolución hacia el Diagrama de Secuencia](#21-evolución-hacia-el-diagrama-de-secuencia)
- [22. Referencias Cruzadas](#22-referencias-cruzadas)
- [23. Historial de Cambios](#23-historial-de-cambios)
- [24. Anexos](#24-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-09: Gestionar Nombres y Alias**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos.
- **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO).
- **Verificación externa** de unicidad con APIs de Stud Books.
- **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres, cifrada con AES-256-GCM).
- **Autenticación fuerte** con MFA para cambios críticos.
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI.
- **Fallback asíncrono** cuando APIs externas no responden.
- **Integración bidireccional** con Stud Books oficiales.
- **Prevención de fraude** mediante auditoría criptográfica.
- **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16.

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design.
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras.
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos.
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación.
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados.
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases.
7. **Documentar responsabilidades**: De cada componente del sistema.
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson.
9. **Modelar validación multi-nivel**: Componentes específicos para reglas de nomenclatura.
10. **Modelar sincronización asíncrona**: Componentes para integración con Stud Books.
11. **Modelar prevención de fraude**: Componentes para MFA, justificación y auditoría.
12. **Modelar protección especial**: De datos sensibles (justificaciones, datos personales).

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE.
- ✅ **12 componentes Boundary** (interfaces de usuario, API, sistemas de validación, APIs externas).
- ✅ **18 componentes Control** (coordinadores de lógica de negocio).
- ✅ **6 componentes Entity** (aggregate root, entidades, VOs relacionados).
- ✅ **10 componentes Value Object** (tipos, estados, identificadores).
- ✅ **5 actores** (2 primarios, 3 secundarios).
- ✅ **Reglas de conexión BCE** validadas.
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados).
- ✅ **4 flujos de interacción** principales (uno por cada operación clave).
- ✅ **Consideraciones de seguridad, privacidad, performance y éticas**.
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos del diagrama.
- ✅ **15 riesgos** específicos.
- ✅ **Evolución** hacia el diagrama de secuencia.

### 1.4. No Alcance

- ❌ Diagrama de secuencia detallado (→ `07_Sequence_Diagram.md`).
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`).
- ❌ Implementación de código (→ repositorio).
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-09) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-09) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-09) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-09) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07/08) | **Integración bidireccional**: validación de equinos, Stud Books |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 5 y 16) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC09 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Propietario, Coordinador |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebFormGestion, APIEndpoint, ValidadorNombres |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | NombreCoordinator, GestorListaNegra |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Nombre, Alias, HistorialNombre |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC09 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Propietario → WebFormGestion |
| **R2** | Boundary → Control | ✅ WebFormGestion → NombreCoordinator |
| **R3** | Control → Entity | ✅ NombreCoordinator → Nombre |
| **R4** | Control → Control | ✅ NombreCoordinator → GestorListaNegra |
| **R5** | Entity → Entity | ✅ Nombre → Alias |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC09 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC09 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC09 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC09 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC09 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC09 |

### 2.3. Proceso ICONIX

**Fases aplicadas:**

1. **Domain Modeling** → `04_Initial_Domain_Model.md` ✅
2. **Use Case Modeling** → `02_Use_Case_Diagram.md` ✅
3. **Robustness Analysis** → **Este documento** 🎯
4. **Sequence Diagrams** → `07_Sequence_Diagram.md` ⏳
5. **Class Design** → `08_Final_Class_Design.md` ⏳

### 2.4. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **RD1** | **Single Responsibility** | Cada componente tiene una responsabilidad clara |
| **RD2** | **High Cohesion** | Componentes relacionados están juntos |
| **RD3** | **Low Coupling** | Dependencias mínimas entre componentes |
| **RD4** | **BCE Compliance** | Todas las conexiones siguen reglas de Jacobson |
| **RD5** | **Traceability** | Cada componente trazable a requisitos |
| **RD6** | **Testability** | Componentes diseñados para ser testeables |
| **RD7** | **Reusability** | Controls reutilizables entre UCs |
| **RD8** | **Completeness** | Todos los flujos cubiertos por componentes |
| **RD9** | **Consistency** | Notación UML estándar en todo el diagrama |
| **RD10** | **Readability** | Diagrama legible y bien organizado |
| **RD11** | **Identity-Aware** | Procesos de identidad modelados explícitamente |
| **RD12** | **Validation-Aware** | Validaciones multi-nivel modeladas |
| **RD13** | **Async-Processing-Aware** | Procesamiento asíncrono con sincronización Stud Book |
| **RD14** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **RD15** | **Regulatory-Aware** | Cumplimiento con WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **RD16** | **Privacy-Aware** | Protección de justificaciones (GDPR Art. 5 y 16) |
| **RD17** | **MFA-Aware** | Autenticación fuerte para cambios críticos |
| **RD18** | **Graceful Fallback** | Fallbacks graceful modelados |
| **RD19** | **Bidirectional Integration** | Integración con Stud Books |
| **RD20** | **Blacklist-Aware** | Lista negra de palabras prohibidas |
| **RD21** | **Encryption-Aware** | Cifrado de justificaciones con AES-256-GCM |
| **RD22** | **History-Preservation** | Preservación de historial inmutable |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Propietario`, `Coordinador` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormGestion`, `APIEndpoint`, `ValidadorNombres` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `NombreCoordinator`, `GestorListaNegra` |
| **Entity** | Sustantivo de dominio | `Nombre`, `Alias`, `HistorialNombre` |
| **Value Object** | Sustantivo de dominio | `TextoNombre`, `Justificacion`, `ValidacionResultado` |
| **Message** | verbo + sustantivo (camelCase) | `solicitarCambio()`, `validarNombre()` |
| **Parameter** | nombre: Tipo | `texto: TextoNombre`, `justificacion: string` |
| **Return** | `return Result<Tipo>` | `return Result<Nombre>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (Stud Book API, KIZUSHI) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: WAHO/ISO/SENASA] [ETH: GDPR Art. 5/16]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Robustness Diagram en el Flujo de Diseño

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Analisis["Analisis"]
        Req["Requirements\nSpecification"]
        UC["Use Case\nDiagram"]
        Act["Activity\nDiagram"]
    end

    subgraph Diseno["Diseno"]
        DM["Domain Model\n(Initial)"]
        SM["State Machine\nDiagram"]
        RD["Robustness\nDiagram"]
        SD["Sequence\nDiagram"]
        CD["Final Class\nDesign"]
    end

    subgraph Implementacion["Implementacion"]
        Code["Codigo\nTypeScript"]
        Tests["Tests\nUnit/Int/E2E"]
    end

    Req --> UC
    UC --> Act
    Act --> DM
    DM --> SM
    SM --> RD
    RD --> SD
    SD --> CD
    CD --> Code
    Code --> Tests

    classDef analysis fill:#3498db,stroke:#2980b9,color:#fff
    classDef design fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef impl fill:#e67e22,stroke:#d35400,color:#fff

    class Req,UC,Act analysis
    class DM,SM,RD,SD,CD design
    class Code,Tests impl
```

### 4.2. Evolución desde el Modelo de Dominio Inicial

| Elemento en `04_Initial_Domain_Model.md` | Evolución en Robustness Diagram |
|------------------------------------------|--------------------------------|
| **Aggregate Root: Nombre** | → Entity `Nombre` + Control `NombreCoordinator` |
| **Entity: Alias** | → Entity `Alias` + Control `GestorAlias` |
| **Entity: HistorialNombre** | → Entity `HistorialNombre` + Control `AuditTrailManager` |
| **Entity: SolicitudCambioNombre** | → Entity `SolicitudCambioNombre` + Control `GestorSolicitudes` |
| **VO: TextoNombre** | → VO `TextoNombre` + Control `ValidadorNombres` |
| **VO: Justificacion** | → VO `Justificacion` + Control `GestorJustificaciones` |
| **VO: ValidacionResultado** | → VO `ValidacionResultado` + Control `ValidadorNombres` |
| **VO: ListaNegra** | → VO `ListaNegra` + Control `GestorListaNegra` |
| **VO: PrefijoCriadero** | → VO `PrefijoCriadero` + Control `ValidadorNombres` |
| **VO: ReglasNomenclatura** | → VO `ReglasNomenclatura` + Control `ValidadorNombres` |
| **VO: AnioNacimiento** | → VO `AnioNacimiento` + Control `ValidadorNombres` |
| **VO: StudBookRef** | → VO `StudBookRef` + Control `SincronizadorStudBook` |
| **VO: AuditEntry** | → VO `AuditEntry` + Control `AuditTrailManager` |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-07 | UMA-08 | UMA-09 |
|---------|--------|--------|--------|
| **Boundaries** | 14 | 14 | **12** (+ WebFormGestion, APIEndpoint, ValidadorNombres, StudBookAPI, KIZUSHIInterface, SHUGOInterface, HITOInterface, ListaNegraUI, JustificacionUI, HistorialUI, MFAUI, StudBookSyncUI) |
| **Controls** | 28 | 28 | **18** (+ NombreCoordinator, ValidadorNombres, GestorListaNegra, GestorJustificaciones, GestorSolicitudes, GestorHistorial, GestorAlias, SincronizadorStudBook, AuditTrailManager, EventPublisher, SealingManager, MFAValidator, PermissionValidator, FallbackManager, JobSchedulerService, NotificationService, StudBookIntegration, ReconciliationService) |
| **Entities** | 9 | 9 | **6** (+ Nombre, Alias, HistorialNombre, SolicitudCambioNombre, TextoNombre, Justificacion) |
| **Value Objects** | 14 | 14 | **10** (+ ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida, TextoNombre, Justificacion) |
| **Actors** | 13 | 13 | **5** (+ Propietario, Coordinador, ValidadorAutomático, APIStudBook, KIZUSHI) |
| **Validation Components** | 0 | 0 | **3** (ValidadorNombres, GestorListaNegra, MFAValidator) |
| **Async Components** | 0 | 0 | **2** (SincronizadorStudBook, JobSchedulerService) |
| **Security Components** | 0 | 0 | **4** (MFAValidator, GestorJustificaciones, SealingManager, AuditTrailManager) |
| **Audit Components** | 0 | 0 | **2** (AuditTrailManager, GestorHistorial) |
| **Fallback Components** | 0 | 0 | **1** (FallbackManager con Stud Book fallback) |
| **Bidirectional Integration** | Sí | Sí | **Sí** (Stud Book API) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
flowchart TB
    %% ===== ACTORES PRIMARIOS =====
    Propietario(("Propietario"))
    Coordinador(("Coordinador"))

    %% ===== ACTORES SECUNDARIOS =====
    ValidadorAuto[["Validador\nAutomatico"]]
    StudBookAPI[["API de\nStud Book"]]
    KIZUSHI[["KIZUSHI\n(Audit + PQC)"]]
    SHUGO[["SHUGO IAM"]]
    HITO[["HITO\n(Actores)"]]

    %% ===== BOUNDARIES =====
    subgraph Boundaries["Boundaries (Interfaces)"]
        WebForm["WebForm\nGestion"]
        API["API Endpoint\n/v1/nombres/*"]
        ValidadorNombres["Validador\nNombres"]
        ListaNegraUI["Lista Negra\nUI"]
        JustificacionUI["Justificacion\nUI"]
        HistorialUI["Historial\nUI"]
        MFAUI["MFA\nUI"]
        StudBookSyncUI["Stud Book\nSync UI"]
        KIZUSHI_IF["KIZUSHI\nInterface"]
        SHUGO_IF["SHUGO\nInterface"]
        HITO_IF["HITO\nInterface"]
        StudBook_IF["Stud Book\nInterface"]
    end

    %% ===== CONTROLS =====
    subgraph Controls["Controls (Coordinadores)"]
        NombreCoord["Nombre\nCoordinator"]
        ValNombres["Validador\nNombres"]
        GestorListaNegra["Gestor\nLista Negra"]
        GestorJustificaciones["Gestor\nJustificaciones"]
        GestorSolicitudes["Gestor\nSolicitudes"]
        GestorHistorial["Gestor\nHistorial"]
        GestorAlias["Gestor\nAlias"]
        Sincronizador["Sincronizador\nStud Book"]
        AuditMgr["Audit Trail\nManager"]
        EventPub["Event\nPublisher"]
        SealMgr["Sealing\nManager"]
        MFAVal["MFA\nValidator"]
        PermVal["Permission\nValidator"]
        FallbackMgr["Fallback\nManager"]
        JobScheduler["Job\nScheduler"]
        NotifSvc["Notification\nService"]
        StudBookInt["Stud Book\nIntegration"]
        Reconciliation["Reconciliation\nService"]
    end

    %% ===== ENTITIES =====
    subgraph Entities["Entities (Dominio)"]
        Nombre["Nombre\n(Aggregate Root)"]
        Alias["Alias"]
        Historial["HistorialNombre"]
        Solicitud["SolicitudCambio\nNombre"]
        Texto["TextoNombre"]
        Justificacion["Justificacion"]
    end

    %% ===== VALUE OBJECTS =====
    subgraph ValueObjects["Value Objects"]
        ValidacionRes["Validacion\nResultado"]
        ListaNegra["ListaNegra"]
        Prefijo["PrefijoCriadero"]
        Reglas["ReglasNomenclatura"]
        AnioNac["AnioNacimiento"]
        StudBookRef["StudBookRef"]
        AuditEntry["AuditEntry"]
        FirmaHib["FirmaHibrida"]
    end

    %% ===== RELACIONES ACTOR -> BOUNDARY =====
    Propietario --> WebForm
    Propietario --> API
    Coordinador --> WebForm
    Coordinador --> API
    ValidadorAuto --> ValidadorNombres
    ValidadorAuto --> ListaNegraUI
    StudBookAPI --> StudBookSyncUI
    KIZUSHI --> KIZUSHI_IF

    %% ===== RELACIONES BOUNDARY -> CONTROL =====
    WebForm --> NombreCoord
    API --> NombreCoord
    ValidadorNombres --> ValNombres
    ListaNegraUI --> GestorListaNegra
    JustificacionUI --> GestorJustificaciones
    HistorialUI --> GestorHistorial
    MFAUI --> MFAVal
    StudBookSyncUI --> Sincronizador
    KIZUSHI_IF --> AuditMgr
    KIZUSHI_IF --> SealMgr
    SHUGO_IF --> MFAVal
    SHUGO_IF --> PermVal
    HITO_IF --> NombreCoord
    StudBook_IF --> StudBookInt

    %% ===== RELACIONES CONTROL -> CONTROL =====
    NombreCoord --> ValNombres
    NombreCoord --> GestorListaNegra
    NombreCoord --> GestorJustificaciones
    NombreCoord --> GestorSolicitudes
    NombreCoord --> GestorHistorial
    NombreCoord --> GestorAlias
    NombreCoord --> Sincronizador
    NombreCoord --> AuditMgr
    NombreCoord --> EventPub
    NombreCoord --> SealMgr
    NombreCoord --> MFAVal
    NombreCoord --> PermVal
    NombreCoord --> FallbackMgr
    NombreCoord --> StudBookInt
    Sincronizador --> JobScheduler
    Sincronizador --> StudBookInt
    FallbackMgr --> JobScheduler
    GestorSolicitudes --> Sincronizador
    GestorHistorial --> AuditMgr
    StudBookInt --> Reconciliation

    %% ===== RELACIONES CONTROL -> ENTITY =====
    NombreCoord --> Nombre
    GestorAlias --> Alias
    GestorHistorial --> Historial
    GestorSolicitudes --> Solicitud
    ValNombres --> Texto
    GestorJustificaciones --> Justificacion

    %% ===== RELACIONES ENTITY -> ENTITY =====
    Nombre --> Alias
    Nombre --> Historial
    Nombre --> Solicitud
    Nombre --> Texto
    Solicitud --> Justificacion

    %% ===== RELACIONES ENTITY -> VALUE OBJECT =====
    Nombre --> ValidacionRes
    Nombre --> Prefijo
    Texto --> ListaNegra
    Texto --> Reglas
    Solicitud --> AnioNac
    Solicitud --> StudBookRef
    Historial --> AuditEntry
    AuditEntry --> FirmaHib

    %% ===== RELACIONES CONTROL -> ACTOR (sistemas) =====
    MFAVal --> SHUGO
    PermVal --> SHUGO
    NombreCoord --> HITO
    GestorListaNegra --> ValidadorAuto
    ValNombres --> ValidadorAuto
    Sincronizador --> StudBookAPI
    StudBookInt --> StudBookAPI
    AuditMgr --> KIZUSHI
    SealMgr --> KIZUSHI
    NotifSvc --> KIZUSHI

    %% ===== ESTILOS =====
    classDef actorPrimary fill:#3498db,stroke:#2980b9,color:#fff
    classDef actorSecondary fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef boundary fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef control fill:#e67e22,stroke:#d35400,color:#fff
    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef valueObject fill:#f39c12,stroke:#d35400,color:#fff

    class Propietario,Coordinador actorPrimary
    class ValidadorAuto,StudBookAPI,KIZUSHI,SHUGO,HITO actorSecondary
    class WebForm,API,ValidadorNombres,ListaNegraUI,JustificacionUI,HistorialUI,MFAUI,StudBookSyncUI,KIZUSHI_IF,SHUGO_IF,HITO_IF,StudBook_IF boundary
    class NombreCoord,ValNombres,GestorListaNegra,GestorJustificaciones,GestorSolicitudes,GestorHistorial,GestorAlias,Sincronizador,AuditMgr,EventPub,SealMgr,MFAVal,PermVal,FallbackMgr,JobScheduler,NotifSvc,StudBookInt,Reconciliation control
    class Nombre,Alias,Historial,Solicitud,Texto,Justificacion entity
    class ValidacionRes,ListaNegra,Prefijo,Reglas,AnioNac,StudBookRef,AuditEntry,FirmaHib valueObject
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 2 | Propietario, Coordinador |
| **Actores Secundarios** | 5 | Validador Automático, API Stud Book, KIZUSHI, SHUGO, HITO |
| **Boundaries** | 12 | WebForm, API, Validador, ListaNegraUI, JustificacionUI, HistorialUI, MFAUI, StudBookSyncUI, KIZUSHI_IF, SHUGO_IF, HITO_IF, StudBook_IF |
| **Controls** | 18 | NombreCoordinator, ValidadorNombres, GestorListaNegra, GestorJustificaciones, GestorSolicitudes, GestorHistorial, GestorAlias, SincronizadorStudBook, AuditTrailManager, EventPublisher, SealingManager, MFAValidator, PermissionValidator, FallbackManager, JobScheduler, NotificationService, StudBookIntegration, ReconciliationService |
| **Entities** | 6 | Nombre, Alias, HistorialNombre, SolicitudCambioNombre, TextoNombre, Justificacion |
| **Value Objects** | 10 | ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida |
| **TOTAL** | **53** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory/Ethics |
|----|----------|------|-----------------|-----------|-----|-------------------|
| **B-001** | WebForm Gestion | UI Web | Propietario/Coordinador | HTTPS + WebSocket | < 200ms render | GDPR Art. 5 |
| **B-002** | API Endpoint /v1/nombres/* | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-003** | Validador Nombres | Validator | Sistema | Internal | < 200ms | WAHO |
| **B-004** | Lista Negra UI | UI Component | Sistema | Internal | < 100ms | — |
| **B-005** | Justificacion UI | UI Component | Sistema | Internal | < 100ms | GDPR Art. 16 |
| **B-006** | Historial UI | UI Component | Sistema | Internal | < 300ms | — |
| **B-007** | MFA UI | UI Component | Sistema | Internal | < 500ms | — |
| **B-008** | Stud Book Sync UI | UI Component | Sistema | Internal | < 200ms | — |
| **B-009** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | RFC 3126, RFC 3161 |
| **B-010** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | — |
| **B-011** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | — |
| **B-012** | Stud Book Interface | REST | Sistema | HTTPS + JWT | < 2000ms | WAHO |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Gestion**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para gestión de nombres y alias |
| **Actor Principal** | Propietario, Coordinador |
| **Flujo** | Registro de nombres + alias + solicitudes de cambio + consulta historial |
| **Características** | Validación en tiempo real, contador de caracteres, preview de historial, MFA prompt |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para validación externa) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-006, RF-013, RF-015 |
| **RNFs Relacionados** | RNF-007, RNF-008 |
| **Ética** | GDPR Art. 5 (minimización de datos) |

**Interacciones:**

```
Propietario → WebForm: solicitarCambioNombre(nuevo, justificacion)
WebForm → NombreCoordinator: submit(command)
NombreCoordinator → WebForm: return Result<Response>
WebForm → Propietario: mostrarConfirmacion("Solicitud enviada")
```

---

#### **B-003: Validador Nombres**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Component |
| **Responsabilidad** | Validar reglas de nomenclatura en tiempo real |
| **Actor Principal** | Sistema (invocado por WebForm/API) |
| **Flujo** | Detectar formato → Validar longitud → Validar caracteres → Validar lista negra → Validar prefijo → Retornar resultado |
| **Características** | Validación multi-nivel, feedback inmediato, integración con WAHO rules |
| **Protocolo** | Internal |
| **SLA** | < 200ms |
| **Fallback** | Error si validación falla |
| **RFs Relacionados** | RF-007, RF-008, RF-009, RF-012 |
| **RNFs Relacionados** | RNF-001, RNF-005 |
| **Regulatory** | WAHO Naming Rules |

**Interacciones:**

```
WebForm → ValidadorNombres: validar(texto)
ValidadorNombres → ListaNegra: consultarPalabras()
ListaNegra → ValidadorNombres: return palabras
ValidadorNombres → ReglasNomenclatura: consultarReglas()
ReglasNomenclatura → ValidadorNombres: return reglas
ValidadorNombres → WebForm: return ResultadoValidacion
```

---

#### **B-008: Stud Book Sync UI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Component |
| **Responsabilidad** | Mostrar estado de sincronización con Stud Book |
| **Actor Principal** | Sistema (invocado por Propietario/Coordinador) |
| **Flujo** | Mostrar estado → Mostrar progreso → Mostrar resultado → Permitir reintento manual |
| **Características** | Indicador visual de estado, botón de reintento, notificación de fallback |
| **Protocolo** | Internal |
| **SLA** | < 200ms |
| **Fallback** | Mostrar estado "Pendiente" si Stud Book no disponible |
| **RFs Relacionados** | RF-016, RF-017, RF-018 |
| **RNFs Relacionados** | RNF-002, RNF-008 |
| **Regulatory** | WAHO, SENASA |

---

### 6.3. Boundaries Específicos de UC09

| Boundary | Especificidad UC09 | Descripción |
|----------|-------------------|-------------|
| **Validador Nombres** | Única | Validador multi-nivel específico para reglas de nomenclatura |
| **Lista Negra UI** | Única | Componente UI para gestión de lista negra |
| **Justificacion UI** | Única | Componente UI para entrada de justificación con contador |
| **Historial UI** | Única | Componente UI para visualización de historial inmutable |
| **MFA UI** | Única | Componente UI para autenticación fuerte |
| **Stud Book Sync UI** | Única | Componente UI para sincronización con Stud Book |

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory/Ethics |
|----|---------|-----------------|-----|------------------|-------------------|
| **C-001** | NombreCoordinator | Coordina todas las operaciones de gestión de nombres | < 2000ms total | RF-001 a RF-018 | WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **C-002** | ValidadorNombres | Valida reglas de nomenclatura | < 200ms | RF-007 a RF-009, RF-012 | WAHO |
| **C-003** | GestorListaNegra | Gestiona lista negra de palabras | < 100ms | RF-009 | — |
| **C-004** | GestorJustificaciones | Gestiona justificaciones cifradas | < 200ms | RF-014 | GDPR Art. 5, 16 |
| **C-005** | GestorSolicitudes | Gestiona solicitudes de cambio | < 500ms | RF-004, RF-016 | — |
| **C-006** | GestorHistorial | Gestiona historial inmutable | < 300ms | RF-013, RF-015 | Ley 14.346 |
| **C-007** | GestorAlias | Gestiona alias internos | < 200ms | RF-002, RF-005 | — |
| **C-008** | SincronizadorStudBook | Sincroniza con Stud Book | < 2000ms | RF-016, RF-017 | WAHO, SENASA |
| **C-009** | AuditTrailManager | Gestiona audit trail inmutable | < 500ms | RF-013 | ISO 27001 A.12 |
| **C-010** | EventPublisher | Publica eventos de dominio | < 20ms | RF-013 | — |
| **C-011** | SealingManager | Sella eventos con PQC + LTV | < 500ms | RF-013 | RFC 3126, RFC 3161 |
| **C-012** | MFAValidator | Valida autenticación MFA | < 500ms | RF-004 | SOC 2 |
| **C-013** | PermissionValidator | Valida permisos RBAC/ABAC | < 50ms | RF-004 | — |
| **C-014** | FallbackManager | Gestiona fallbacks graceful | < 100ms | RF-018 | — |
| **C-015** | JobScheduler | Programa jobs de reintento | < 100ms | RF-018 | — |
| **C-016** | NotificationService | Gestiona notificaciones | < 500ms | RF-017 | — |
| **C-017** | StudBookIntegration | Integra con Stud Book API | < 2000ms | RF-016, RF-017 | WAHO, SENASA |
| **C-018** | ReconciliationService | Reconcilia datos locales vs Stud Book | < 5000ms | RF-016 | — |

### 7.2. Descripción Detallada de Controls

#### **C-001: NombreCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones de gestión de nombres |
| **Dependencias** | C-002 a C-018, B-001 a B-012 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-009 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-018 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-010 (todos) |
| **Regulatory** | WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346 |

**Métodos públicos:**

```typescript
class NombreCoordinator {
  async registrarNombre(texto: TextoNombre, tipo: TipoNombreEnum, equinoId: UUID, actor: ActorContext): Promise<Result<NombreResponse, Error>>;
  async solicitarCambio(command: SolicitudCambioCommand, actor: ActorContext): Promise<Result<SolicitudResponse, Error>>;
  async consultarHistorial(nombreId: UUID, actor: ActorContext): Promise<Result<HistorialResponse, Error>>;
  async agregarAlias(texto: TextoNombre, nombreId: UUID, actor: ActorContext): Promise<Result<AliasResponse, Error>>;
  async desactivarAlias(aliasId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async establecerPrincipal(nombreId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async desactivarNombre(nombreId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async reactivarNombre(nombreId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateName(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>>;
  private async validateBlacklist(texto: TextoNombre): Promise<Result<boolean, Error>>;
  private async validatePrefix(texto: TextoNombre, equinoId: UUID): Promise<Result<boolean, Error>>;
  private async validateJustification(justificacion: string): Promise<Result<boolean, Error>>;
  private async encryptJustification(justificacion: string): Promise<Result<Justificacion, Error>>;
  private async verifyUniquenessLocal(texto: TextoNombre, tenantId: UUID): Promise<Result<boolean, Error>>;
  private async verifyUniquenessGlobal(texto: TextoNombre, anio: AnioNacimiento): Promise<Result<boolean, Error>>;
  private async createSolicitud(texto: TextoNombre, justificacion: Justificacion, actor: ActorContext): Promise<Result<SolicitudCambioNombre, Error>>;
  private async persistData(nombre: Nombre): Promise<Result<void, Error>>;
  private async logAuditEntry(actorDID: DID, action: string, resource: string): Promise<Result<void, Error>>;
  private async publishEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async notifyStakeholders(nombre: Nombre): Promise<Result<void, Error>>;
  private async syncWithStudBook(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateName() → ValidadorNombres
4. validateBlacklist() → GestorListaNegra
5. validatePrefix() → ValidadorNombres
6. validateJustification() → GestorJustificaciones
7. encryptJustification() → GestorJustificaciones
8. verifyUniquenessLocal() → ValidadorNombres
9. verifyUniquenessGlobal() → SincronizadorStudBook
10. createSolicitud() → GestorSolicitudes
11. persistData() → GestorHistorial (ACID transaction)
12. logAuditEntry() → AuditTrailManager
13. publishEvents() → EventPublisher (Kafka)
14. sealEvents() → SealingManager (KIZUSHI)
15. notifyStakeholders() → NotificationService
16. syncWithStudBook() → StudBookIntegration
```

---

#### **C-002: ValidadorNombres**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar reglas de nomenclatura (WAHO, ISO 11784/11785, UELN) |
| **Dependencias** | GestorListaNegra, ReglasNomenclatura |
| **Patrón** | Chain of Responsibility |
| **RFs Relacionados** | RF-007, RF-008, RF-009, RF-012 |
| **RNFs Relacionados** | RNF-001, RNF-005 |
| **Regulatory** | WAHO, ISO 11784/11785, UELN |

**Métodos públicos:**

```typescript
class ValidadorNombres {
  async validar(texto: TextoNombre): Promise<Result<ValidacionResultado, Error>>;
  async validarFormato(texto: TextoNombre): Result<boolean, Error>;
  async validarLongitud(texto: TextoNombre): Result<boolean, Error>;
  async validarCaracteres(texto: TextoNombre): Result<boolean, Error>;
  async validarNoNumeroPuro(texto: TextoNombre): Result<boolean, Error>;
  async validarListaNegra(texto: TextoNombre): Promise<Result<boolean, Error>>;
  async validarPrefijo(texto: TextoNombre, equinoId: UUID): Promise<Result<boolean, Error>>;
  async validarUnicidadLocal(texto: TextoNombre, tenantId: UUID): Promise<Result<boolean, Error>>;
}
```

---

#### **C-004: GestorJustificaciones**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar justificaciones cifradas (GDPR Art. 5, 16) |
| **Dependencias** | KMS, AuditTrailManager |
| **Patrón** | Manager + Encryptor |
| **RFs Relacionados** | RF-014 |
| **RNFs Relacionados** | RNF-006 |
| **Regulatory** | GDPR Art. 5, 16 |

**Métodos públicos:**

```typescript
class GestorJustificaciones {
  async validateJustification(justificacion: string): Promise<Result<boolean, Error>>;
  async encryptJustification(justificacion: string): Promise<Result<Justificacion, Error>>;
  async decryptJustification(justificacion: Justificacion): Promise<Result<string, Error>>;
  async sanitizeJustification(justificacion: string): Result<string, Error>;
}
```

---

#### **C-008: SincronizadorStudBook**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Synchronizer Control |
| **Responsabilidad** | Sincronizar con Stud Book API con fallback asíncrono |
| **Dependencias** | StudBookIntegration, FallbackManager, JobScheduler |
| **Patrón** | Synchronizer + Circuit Breaker + Fallback |
| **RFs Relacionados** | RF-016, RF-017, RF-018 |
| **RNFs Relacionados** | RNF-002, RNF-019 |
| **Regulatory** | WAHO, SENASA |

**Métodos públicos:**

```typescript
class SincronizadorStudBook {
  async verificarDisponibilidad(texto: TextoNombre, anio: AnioNacimiento): Promise<Result<boolean, Error>>;
  async sincronizarCambio(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>>;
  async handleFallback(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>>;
  async scheduleRetryJob(solicitud: SolicitudCambioNombre, delay: number): Promise<Result<void, Error>>;
}
```

---

#### **C-014: FallbackManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar fallbacks graceful ante fallos de Stud Book |
| **Dependencias** | StudBookIntegration, JobScheduler |
| **Patrón** | Manager + Circuit Breaker + Retry |
| **RFs Relacionados** | RF-018 |
| **RNFs Relacionados** | RNF-002, RNF-019 |

**Métodos públicos:**

```typescript
class FallbackManager {
  async handleStudBookFallback(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>>;
  async scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>;
  
  private async storeInQueueLocal(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>>;
  private async notifyFallbackActivation(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
  private async logFallbackInAuditTrail(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
}
```

---

#### **C-017: StudBookIntegration**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integration Control |
| **Responsabilidad** | Integrar con Stud Book API |
| **Dependencias** | StudBookAPI, Circuit Breaker |
| **Patrón** | Integration + Circuit Breaker |
| **RFs Relacionados** | RF-016, RF-017 |
| **RNFs Relacionados** | RNF-002 |
| **Regulatory** | WAHO, SENASA |

**Métodos públicos:**

```typescript
class StudBookIntegration {
  async verificarDisponibilidad(texto: TextoNombre, anio: AnioNacimiento): Promise<Result<boolean, Error>>;
  async sincronizarCambio(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>>;
  async consultarEstado(solicitudId: UUID): Promise<Result<EstadoSincronizacion, Error>>;
}
```

---

#### **C-018: ReconciliationService**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Service Control |
| **Responsabilidad** | Reconciliar datos locales vs Stud Book |
| **Dependencias** | StudBookIntegration, NombreRepository |
| **Patrón** | Service + Scheduler |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-002 |

**Métodos públicos:**

```typescript
class ReconciliationService {
  async reconciliarDatos(): Promise<Result<ReporteReconciliacion, Error>>;
  async detectarInconsistencias(): Promise<Result<Inconsistencia[], Error>>;
  async resolverInconsistencia(inconsistencia: Inconsistencia): Promise<Result<void, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory/Ethics |
|----|--------|------|----------------|------------------|-------------------|
| **E-001** | Nombre | Aggregate Root | ✅ Sí | RF-001 a RF-018 | WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **E-002** | Alias | Entity | ❌ No | RF-002, RF-005 | — |
| **E-003** | HistorialNombre | Entity (Append-Only) | ❌ No | RF-013, RF-014, RF-015 | Ley 14.346, ISO 27001 |
| **E-004** | SolicitudCambioNombre | Entity | ❌ No | RF-004, RF-016 | GDPR Art. 5, 16 |
| **E-005** | TextoNombre | Value Object | ❌ No | RF-007 a RF-009 | WAHO |
| **E-006** | Justificacion | Value Object | ❌ No | RF-014 | GDPR Art. 5, 16 |

### 8.2. Descripción Detallada de Entities

#### **E-001: Nombre (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones de gestión de nombres |
| **Invariantes** | INV-UC09-001 a INV-UC09-015 |
| **Relaciones** | 0..* Alias, 0..* HistorialNombre, 0..* SolicitudCambioNombre, 1 TextoNombre, 0..1 Justificacion, 0..1 PrefijoCriadero, 1 ValidacionResultado, 0..1 StudBookRef |
| **RFs Relacionados** | RF-001 a RF-018 |
| **RNFs Relacionados** | RNF-001 a RNF-010 |
| **Regulatory** | WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346 |

**Métodos públicos:**

```typescript
class Nombre extends AggregateRoot {
  static load(id: UUID, repo: NombreRepository): Promise<Result<Nombre, Error>>;
  registrarNombre(texto: TextoNombre, tipo: TipoNombreEnum): Result<void, Error>;
  solicitarCambio(nuevoTexto: TextoNombre, justificacion: Justificacion): Result<SolicitudCambioNombre, Error>;
  aprobarCambio(solicitudId: UUID): Result<void, Error>;
  rechazarCambio(solicitudId: UUID, motivo: string): Result<void, Error>;
  agregarAlias(texto: TextoNombre): Result<void, Error>;
  desactivarAlias(aliasId: UUID): Result<void, Error>;
  establecerPrincipal(): Result<void, Error>;
  desactivar(): Result<void, Error>;
  reactivar(): Result<void, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-003: HistorialNombre (Append-Only)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity (Append-Only) |
| **Responsabilidad** | Representar un registro histórico inmutable de un cambio de nombre |
| **Invariantes** | INV-HIST-001 a INV-HIST-005 |
| **Relaciones** | Pertenece a 1 Nombre; tiene 1 AuditEntry |
| **RFs Relacionados** | RF-013, RF-014, RF-015 |
| **RNFs Relacionados** | RNF-004 |
| **Regulatory** | Ley 14.346, ISO 27001 |

**Métodos públicos:**

```typescript
class HistorialNombre extends Entity {
  static crear(nombreId: UUID, auditEntryId: UUID, tipoCambio: TipoCambioEnum, nombreAnterior: string | null, nombreNuevo: string, actorDID: DID): Result<HistorialNombre, Error>;
}
```

**Nota:** Esta entidad es append-only. Los triggers de BD previenen UPDATE y DELETE.

---

#### **E-004: SolicitudCambioNombre**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una solicitud de cambio de nombre oficial |
| **Invariantes** | INV-SOL-001 a INV-SOL-007 |
| **Relaciones** | Pertenece a 1 Nombre; tiene 1 Justificacion, 1 ValidacionResultado, 0..1 StudBookRef |
| **RFs Relacionados** | RF-004, RF-016 |
| **RNFs Relacionados** | RNF-002, RNF-004, RNF-006 |
| **Regulatory** | GDPR Art. 5, 16 |

**Métodos públicos:**

```typescript
class SolicitudCambioNombre extends Entity {
  static crear(nombreId: UUID, justificacionId: UUID, validacionResultadoId: UUID, nombreSolicitado: string, actorDID: DID): Result<SolicitudCambioNombre, Error>;
  aprobar(): Result<void, Error>;
  rechazar(motivo: string): Result<void, Error>;
  marcarPendienteValidacionExterna(): Result<void, Error>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory/Ethics |
|----|-------|------|------------|------------|-------------------|
| **A-001** | Propietario | Primario (Humano) | Media (semanal) | 🟠 Alta | — |
| **A-002** | Coordinador | Primario (Humano) | Alta (diaria) | 🔴 Crítica | — |
| **A-003** | Validador Automático | Secundario (Sistema) | Alta (por solicitud) | 🟠 Alta | WAHO |
| **A-004** | API de Stud Book | Secundario (Sistema) | Media (por cambio) | 🟠 Alta | WAHO, SENASA |
| **A-005** | KIZUSHI | Secundario (Sistema) | Alta (por cambio) | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-006** | SHUGO IAM | Secundario (Sistema) | Alta (por request) | 🔴 Crítica | — |
| **A-007** | HITO | Secundario (Sistema) | Media (por validación) | 🟠 Alta | — |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 3 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC09 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Propietario → WebFormGestion |
| **R2** | Boundary → Control | ✅ Cumplida | WebFormGestion → NombreCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | NombreCoordinator → Nombre |
| **R4** | Control → Control | ✅ Cumplida | NombreCoordinator → ValidadorNombres |
| **R5** | Entity → Entity | ✅ Cumplida | Nombre → Alias |
| **R6** | Actor → Control (prohibido) | ✅ No violada | — |
| **R7** | Actor → Entity (prohibido) | ✅ No violada | — |
| **R8** | Boundary → Boundary (prohibido) | ✅ No violada | — |
| **R9** | Boundary → Entity (prohibido) | ✅ No violada | — |
| **R10** | Entity → Control (prohibido) | ✅ No violada | — |
| **R11** | Entity → Boundary (prohibido) | ✅ No violada | — |

### 10.2. Matriz de Conexiones

| From \ To | Actor | Boundary | Control | Entity | VO |
|-----------|:-----:|:--------:|:-------:|:------:|:--:|
| **Actor** | — | ✅ | ❌ | ❌ | ❌ |
| **Boundary** | ✅ | ❌ | ✅ | ❌ | ❌ |
| **Control** | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Entity** | ❌ | ❌ | ❌ | ✅ | ✅ |
| **VO** | ❌ | ❌ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Conexión permitida, ❌ = Conexión prohibida, — = No aplica

### 10.3. Diagrama de Validación de Reglas

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph ReglasCumplidas["Reglas Cumplidas"]
        R1["R1: Actor → Boundary\n(Propietario → WebForm)"]
        R2["R2: Boundary → Control\n(WebForm → NombreCoordinator)"]
        R3["R3: Control → Entity\n(NombreCoordinator → Nombre)"]
        R4["R4: Control → Control\n(NombreCoordinator → ValidadorNombres)"]
        R5["R5: Entity → Entity\n(Nombre → Alias)"]
    end

    subgraph ReglasNoVioladas["Reglas No Violadas"]
        R6["R6: Actor → Control (prohibido)"]
        R7["R7: Actor → Entity (prohibido)"]
        R8["R8: Boundary → Boundary (prohibido)"]
        R9["R9: Boundary → Entity (prohibido)"]
        R10["R10: Entity → Control (prohibido)"]
        R11["R11: Entity → Boundary (prohibido)"]
    end

    classDef ok fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef noViolation fill:#3498db,stroke:#2980b9,color:#fff

    class R1,R2,R3,R4,R5 ok
    class R6,R7,R8,R9,R10,R11 noViolation
```

---

## 11. Matriz de Componentes vs. Requisitos

### 11.1. Cobertura de Requisitos Funcionales

| Componente | RFs Cubiertos | % Cobertura |
|------------|---------------|-------------|
| **WebForm (B-001)** | RF-001 a RF-006, RF-013, RF-015 | 44.4% |
| **API Endpoint (B-002)** | RF-001 a RF-018 | 100% |
| **Validador Nombres (B-003)** | RF-007 a RF-009, RF-012 | 22.2% |
| **Lista Negra UI (B-004)** | RF-009 | 5.6% |
| **Justificacion UI (B-005)** | RF-014 | 5.6% |
| **Historial UI (B-006)** | RF-013, RF-015 | 11.1% |
| **MFA UI (B-007)** | RF-004 | 5.6% |
| **Stud Book Sync UI (B-008)** | RF-016, RF-017, RF-018 | 16.7% |
| **KIZUSHI Interface (B-009)** | RF-013 | 5.6% |
| **SHUGO Interface (B-010)** | RF-004 | 5.6% |
| **HITO Interface (B-011)** | RF-001 | 5.6% |
| **Stud Book Interface (B-012)** | RF-016, RF-017 | 11.1% |
| **NombreCoordinator (C-001)** | RF-001 a RF-018 | 100% |
| **ValidadorNombres (C-002)** | RF-007 a RF-009, RF-012 | 22.2% |
| **GestorListaNegra (C-003)** | RF-009 | 5.6% |
| **GestorJustificaciones (C-004)** | RF-014 | 5.6% |
| **GestorSolicitudes (C-005)** | RF-004, RF-016 | 11.1% |
| **GestorHistorial (C-006)** | RF-013, RF-015 | 11.1% |
| **GestorAlias (C-007)** | RF-002, RF-005 | 11.1% |
| **SincronizadorStudBook (C-008)** | RF-016, RF-017, RF-018 | 16.7% |
| **AuditTrailManager (C-009)** | RF-013 | 5.6% |
| **EventPublisher (C-010)** | RF-013 | 5.6% |
| **SealingManager (C-011)** | RF-013 | 5.6% |
| **MFAValidator (C-012)** | RF-004 | 5.6% |
| **PermissionValidator (C-013)** | RF-004 | 5.6% |
| **FallbackManager (C-014)** | RF-018 | 5.6% |
| **JobScheduler (C-015)** | RF-018 | 5.6% |
| **NotificationService (C-016)** | RF-017 | 5.6% |
| **StudBookIntegration (C-017)** | RF-016, RF-017 | 11.1% |
| **ReconciliationService (C-018)** | RF-016 | 5.6% |
| **Nombre (E-001)** | RF-001 a RF-018 | 100% |
| **Alias (E-002)** | RF-002, RF-005 | 11.1% |
| **HistorialNombre (E-003)** | RF-013, RF-014, RF-015 | 16.7% |
| **SolicitudCambioNombre (E-004)** | RF-004, RF-016 | 11.1% |
| **TextoNombre (E-005)** | RF-007 a RF-009 | 16.7% |
| **Justificacion (E-006)** | RF-014 | 5.6% |

### 11.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-003 | 100% |
| **Seguridad** | RNF-004 a RNF-006 | 100% |
| **Usabilidad** | RNF-007 a RNF-008 | 100% |
| **Compliance** | RNF-009 a RNF-010 | 100% |
| **TOTAL** | **10 RNFs** | **100%** |

### 11.3. Cobertura de Requisitos de Ética en IA

| Categoría RE | REs Cubiertos | % Cobertura |
|--------------|---------------|-------------|
| **Privacy (Justificaciones)** | RE-003 | 25% |
| **Transparency** | RE-001 | 25% |
| **Accountability** | RE-003, RE-004 | 50% |
| **Data Minimization** | RE-003 | 25% |
| **No Repudio** | RE-004 | 25% |
| **TOTAL** | **4 REs aplicables** | **100%** |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory/Ethics |
|--------------------------------|----------------|------|-------------------|
| **Iniciar proceso** | WebForm, API | Boundary | — |
| **Seleccionar equino** | WebForm | Boundary | — |
| **Ingresar nombre y justificación** | WebForm, JustificacionUI | Boundary | GDPR Art. 5 |
| **Confirmar con MFA** | MFAUI, MFAValidator | Boundary + Control | SOC 2 |
| **Validar autenticación** | MFAValidator, SHUGO Interface | Control + Boundary | — |
| **Validar permisos** | PermissionValidator, SHUGO Interface | Control + Boundary | — |
| **Validar formato** | ValidadorNombres | Control | WAHO |
| **Validar lista negra** | GestorListaNegra | Control | — |
| **Validar prefijo** | ValidadorNombres | Control | WAHO |
| **Validar justificación** | GestorJustificaciones | Control | GDPR Art. 5 |
| **Cifrar justificación** | GestorJustificaciones | Control | GDPR Art. 5, 16 |
| **Crear solicitud** | GestorSolicitudes | Control | — |
| **Registrar en audit trail** | AuditTrailManager, KIZUSHI Interface | Control + Boundary | ISO 27001 |
| **Emitir eventos** | EventPublisher | Control | — |
| **Sellar eventos** | SealingManager, KIZUSHI Interface | Control + Boundary | RFC 3126, RFC 3161 |
| **Verificar disponibilidad Stud Book** | SincronizadorStudBook, StudBook Interface | Control + Boundary | WAHO, SENASA |
| **Programar job de sincronización** | JobScheduler | Control | — |
| **Ejecutar job de sincronización** | StudBookIntegration, StudBookAPI | Control + Actor | WAHO, SENASA |
| **Actualizar estado de solicitud** | GestorSolicitudes | Control | — |
| **Notificar stakeholders** | NotificationService | Control | — |
| **Reconciliar datos** | ReconciliationService | Control | — |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 12 | 29.3% |
| **Control** | 25 | 60.9% |
| **Entity** | 4 | 9.8% |
| **TOTAL** | **41** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 8 | 19.5% |
| **Cifrado/Seguridad** | 4 | 9.8% |
| **Registro/Audit** | 5 | 12.2% |
| **Sincronización** | 4 | 9.8% |
| **Gestión de estado** | 6 | 14.6% |
| **Eventos** | 3 | 7.3% |
| **Notificación** | 2 | 4.9% |
| **Reconciliación** | 1 | 2.4% |
| **Otras** | 8 | 19.5% |
| **TOTAL** | **41** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Activo** | NombreCoordinator, Nombre, ValidadorNombres, AuditTrailManager |
| **PendienteValidacion** | NombreCoordinator, GestorSolicitudes, SincronizadorStudBook, StudBookIntegration |
| **Desactivado** | NombreCoordinator, Nombre, AuditTrailManager |
| **Pendiente (Solicitud)** | GestorSolicitudes, GestorJustificaciones, SincronizadorStudBook |
| **PendienteValidacionExterna (Solicitud)** | SincronizadorStudBook, FallbackManager, JobScheduler |
| **Aprobado (Solicitud)** | GestorSolicitudes, Nombre, AuditTrailManager, EventPublisher |
| **Rechazado (Solicitud)** | GestorSolicitudes, AuditTrailManager, NotificationService |
| **Activo (Alias)** | GestorAlias, Alias, AuditTrailManager |
| **Desactivado (Alias)** | GestorAlias, AuditTrailManager |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 3 (Nombre) + 4 (Solicitud) + 2 (Alias) = 9 |
| **Estados cubiertos por componentes** | 9 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 3 (PendienteValidacion, PendienteValidacionExterna, Aprobado) |
| **Estados éticos** | 2 (Pendiente con justificación, Rechazado con motivo) |
| **Estados de fallback** | 1 (PendienteValidacionExterna) |
| **Estados de integración** | 2 (PendienteValidacion, Aprobado con Stud Book) |
| **Estados con múltiples componentes** | 7 |
| **Estados con un solo componente** | 2 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Solicitud Completa de Cambio de Nombre con Validación Exitosa

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    actor Prop as Propietario
    participant Web as WebForm
    participant API as API Endpoint
    participant Coord as NombreCoordinator
    participant MFA as MFAValidator
    participant Perm as PermissionValidator
    participant Val as ValidadorNombres
    participant LN as GestorListaNegra
    participant Just as GestorJustificaciones
    participant Sol as GestorSolicitudes
    participant Sync as SincronizadorStudBook
    participant SBInt as StudBookIntegration
    participant SB as StudBook API
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Seal as SealingManager
    participant Event as EventPublisher
    participant Kafka as Kafka
    participant Notif as NotificationService
    participant NOTIFY as NOTIFY

    Prop ->> Web: MSG-001: solicitarCambioNombre(nuevo, justificacion)\n[< 100ms]
    activate Web
    Web ->> API: MSG-002: POST /v1/nombres/{id}/cambiar\n{body: SolicitudCambioCommand}\n[< 500ms]
    activate API
    API ->> Coord: MSG-003: solicitarCambio(command, actor)\n[< 2000ms total]
    activate Coord

    Note over Coord,MFA: == Autenticacion y Autorizacion ==
    Coord ->> MFA: MSG-004: validateMFA(token) [SLA: <500ms]
    activate MFA
    MFA ->> MFA: MSG-005: validateMFAChallenge()
    MFA --> Coord: MSG-006: return Result<boolean>
    deactivate MFA

    Coord ->> Perm: MSG-007: checkPermission(claims, "uma:nombre:update") [SLA: <50ms]
    activate Perm
    Perm ->> Perm: MSG-008: evaluatePolicies()
    Perm --> Coord: MSG-009: return Result<boolean>
    deactivate Perm

    Note over Coord,Just: == Validaciones ==
    Coord ->> Val: MSG-010: validarFormato(texto) [SLA: <100ms]
    activate Val
    Val --> Coord: MSG-011: return Result<boolean>
    deactivate Val

    Coord ->> LN: MSG-012: validarListaNegra(texto) [SLA: <50ms]
    activate LN
    LN --> Coord: MSG-013: return Result<boolean>
    deactivate LN

    Coord ->> Just: MSG-014: validarJustificacion(justificacion) [SLA: <50ms]
    activate Just
    Just --> Coord: MSG-015: return Result<boolean>
    deactivate Just

    Coord ->> Just: MSG-016: cifrarJustificacion(justificacion) [SLA: <100ms]
    activate Just
    Just --> Coord: MSG-017: return Result<Justificacion>
    deactivate Just

    Note over Coord,SB: == Sincronizacion con Stud Book ==
    Coord ->> Sync: MSG-018: verificarDisponibilidad(texto, anio) [SLA: <2000ms]
    activate Sync
    Sync ->> SBInt: MSG-019: verificarDisponibilidad(texto, anio)
    activate SBInt
    SBInt ->> SB: MSG-020: GET /v1/nombres/disponibilidad\n{timeout: 2000ms}
    activate SB

    alt [Stud Book disponible]
        SB --> SBInt: MSG-021: return {disponible: true}
        deactivate SB
        SBInt --> Sync: MSG-022: return Result<boolean>
        deactivate SBInt
    else [Stud Book no disponible]
        SB --> SBInt: MSG-023: return Error {timeout}
        deactivate SB
        SBInt ->> SBInt: MSG-024: activateCircuitBreaker()
        SBInt --> Sync: MSG-025: return Error
        deactivate SBInt
        Sync ->> Sync: MSG-026: handleFallback()
    end

    Sync --> Coord: MSG-027: return Result<boolean>
    deactivate Sync

    Note over Coord,Sol: == Creacion de Solicitud ==
    Coord ->> Sol: MSG-028: crearSolicitud(texto, justificacion) [SLA: <200ms]
    activate Sol
    Sol --> Coord: MSG-029: return Result<SolicitudCambioNombre>
    deactivate Sol

    Note over Coord,Audit: == Persistencia y Auditoria ==
    Coord ->> Audit: MSG-030: logAuditEntry(actor, "SolicitudCambioCreada", solicitudId) [SLA: <200ms]
    activate Audit
    Audit ->> KIZ: MSG-031: logAudit(entry)
    activate KIZ
    KIZ --> Audit: MSG-032: return confirmation
    deactivate KIZ
    Audit --> Coord: MSG-033: return Result<void>
    deactivate Audit

    Coord ->> Event: MSG-034: publishEvents(events) [SLA: <20ms async]
    activate Event
    Event ->> Kafka: MSG-035: publish(topic: "uma.nombre.solicitud.creada", key, value)
    activate Kafka
    Kafka --> Event: MSG-036: return ack
    deactivate Kafka
    Event --> Coord: MSG-037: return Result<void>
    deactivate Event

    Coord ->> Seal: MSG-038: sealEvents(events) [SLA: <500ms]
    activate Seal
    Seal ->> KIZ: MSG-039: sealEvent(event)
    activate KIZ
    KIZ --> Seal: MSG-040: return LTVArchive
    deactivate KIZ
    Seal --> Coord: MSG-041: return Result<LTVArchive>
    deactivate Seal

    Note over Coord,NOTIFY: == Notificaciones ==
    Coord ->> Notif: MSG-042: notifyStakeholders(solicitud) [SLA: <500ms]
    activate Notif
    Notif ->> NOTIFY: MSG-043: notifyActor()
    activate NOTIFY
    NOTIFY --> Notif: MSG-044: return ack
    deactivate NOTIFY
    Notif --> Coord: MSG-045: return Result<void>
    deactivate Notif

    Note over Coord,Prop: == Respuesta al Cliente ==
    Coord --> API: MSG-046: return SolicitudResponse\n{HTTP 202 Accepted}
    deactivate Coord
    API --> Web: MSG-047: return 202 + solicitud details
    deactivate API
    Web --> Prop: MSG-048: showConfirmation("Solicitud enviada")
    deactivate Web

    Note over Coord: **Orchestrator Principal:**\nCoordina todas las operaciones
    Note over Just: **Cifrado de Justificacion:**\nAES-256-GCM\nGDPR Art. 5, 16 compliant
    Note over Seal: **Sellado Criptografico:**\nSHA-512 + Ed25519 + ML-DSA-65\nRFC 3161 + RFC 3126
    Note over Sync: **Sincronizador Stud Book:**\nCircuit breaker + fallback\nasincrono con reintentos
```

**Duración total estimada:** ~1500ms (p50), ~2500ms (p95)

---

### 14.2. Flujo 2: Fallback a Validación Local cuando Stud Book no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    participant Coord as NombreCoordinator
    participant Sync as SincronizadorStudBook
    participant SBInt as StudBookIntegration
    participant SB as StudBook API
    participant FB as FallbackManager
    participant Job as JobScheduler

    Coord ->> Sync: MSG-FB-001: verificarDisponibilidad(texto, anio) [SLA: <2000ms]
    activate Sync
    Sync ->> SBInt: MSG-FB-002: verificarDisponibilidad(texto, anio)
    activate SBInt
    SBInt ->> SB: MSG-FB-003: GET /v1/nombres/disponibilidad\n[timeout 2000ms]
    activate SB

    SB --> SBInt: MSG-FB-004: return Error {timeout OR connection refused}
    deactivate SB

    SBInt ->> SBInt: MSG-FB-005: activateCircuitBreaker()
    Note right of SBInt: RNF-UMA-09-002:\nCircuit breaker se abre\ntras 5 fallos consecutivos

    SBInt --> Sync: MSG-FB-006: return Error
    deactivate SBInt

    Sync ->> FB: MSG-FB-007: handleStudBookFallback(solicitud) [SLA: <100ms]
    activate FB

    FB ->> FB: MSG-FB-008: storeInQueueLocal(solicitud)
    FB ->> Job: MSG-FB-009: scheduleRetryJob(solicitud, delay: 60s)
    activate Job
    Job --> FB: MSG-FB-010: return Result<void>
    deactivate Job

    FB --> Sync: MSG-FB-011: return Result<void> {solicitud en queue local}
    deactivate FB

    Sync --> Coord: MSG-FB-012: return Result<void> {solicitud en queue local}
    deactivate Sync

    Note over FB: **RF-UMA-09-010:**\n**UC09.2 (Fallback)**\nMarcado como "Pendiente de\nValidacion Externa"
```

**Duración total estimada:** ~2100ms (p50), ~2500ms (p95)

---

### 14.3. Flujo 3: Aprobación de Solicitud de Cambio

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    participant Job as JobScheduler
    participant SBInt as StudBookIntegration
    participant SB as StudBook API
    participant Sol as GestorSolicitudes
    participant Coord as NombreCoordinator
    participant Nombre as Nombre
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Event as EventPublisher
    participant Kafka as Kafka

    Job ->> SBInt: MSG-AP-001: ejecutarSincronizacion(solicitudId) [SLA: <2000ms]
    activate SBInt
    SBInt ->> SB: MSG-AP-002: POST /v1/nombres/cambiar\n{timeout: 2000ms}
    activate SB

    alt [Stud Book disponible y aprueba]
        SB --> SBInt: MSG-AP-003: return {aprobado: true, referencia: "SB-123"}
        deactivate SB

        SBInt ->> Sol: MSG-AP-004: aprobarSolicitud(solicitudId, referencia) [SLA: <200ms]
        activate Sol
        Sol ->> Coord: MSG-AP-005: aprobarCambio(solicitudId)
        activate Coord
        Coord ->> Nombre: MSG-AP-006: aplicarCambio(nuevoTexto)
        activate Nombre
        Nombre --> Coord: MSG-AP-007: return Result<void>
        deactivate Nombre

        Coord ->> Audit: MSG-AP-008: logAuditEntry("SolicitudAprobada", solicitudId)
        activate Audit
        Audit ->> KIZ: MSG-AP-009: logAudit(entry)
        activate KIZ
        KIZ --> Audit: MSG-AP-010: return confirmation
        deactivate KIZ
        Audit --> Coord: MSG-AP-011: return Result<void>
        deactivate Audit

        Coord ->> Event: MSG-AP-012: publishEvents(events)
        activate Event
        Event ->> Kafka: MSG-AP-013: publish("uma.nombre.solicitud.aprobada")
        activate Kafka
        Kafka --> Event: MSG-AP-014: return ack
        deactivate Kafka
        Event --> Coord: MSG-AP-015: return Result<void>
        deactivate Event

        Coord --> Sol: MSG-AP-016: return Result<void>
        deactivate Coord
        Sol --> SBInt: MSG-AP-017: return Result<void>
        deactivate Sol
        SBInt --> Job: MSG-AP-018: return Result<void>
        deactivate SBInt
    else [Stud Book rechaza]
        SB --> SBInt: MSG-AP-019: return {aprobado: false, motivo: "Nombre ya registrado"}
        deactivate SB

        SBInt ->> Sol: MSG-AP-020: rechazarSolicitud(solicitudId, motivo)
        activate Sol
        Sol --> SBInt: MSG-AP-021: return Result<void>
        deactivate Sol
        SBInt --> Job: MSG-AP-022: return Result<void>
        deactivate SBInt
    end
```

**Duración total estimada:** ~2000ms (p50), ~2500ms (p95)

---

### 14.4. Flujo 4: Consulta de Historial Inmutable

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    actor Prop as Propietario
    participant Web as WebForm
    participant API as API Endpoint
    participant Coord as NombreCoordinator
    participant Hist as GestorHistorial
    participant Nombre as Nombre
    participant KIZ as KIZUSHI

    Prop ->> Web: MSG-HI-001: consultarHistorial(nombreId)\n[< 100ms]
    activate Web
    Web ->> API: MSG-HI-002: GET /v1/nombres/{id}/historial\n[< 300ms]
    activate API
    API ->> Coord: MSG-HI-003: consultarHistorial(nombreId, actor)
    activate Coord

    Coord ->> Hist: MSG-HI-004: obtenerHistorial(nombreId) [SLA: <300ms]
    activate Hist
    Hist ->> Nombre: MSG-HI-005: getHistorial()
    activate Nombre
    Nombre --> Hist: MSG-HI-006: return HistorialNombre[]
    deactivate Nombre

    loop Para cada entrada del historial
        Hist ->> KIZ: MSG-HI-007: verificarFirma(entry)
        activate KIZ
        KIZ --> Hist: MSG-HI-008: return {valida: true, ltv_ref: "..."}
        deactivate KIZ
    end

    Hist --> Coord: MSG-HI-009: return Result<HistorialResponse>
    deactivate Hist

    Coord --> API: MSG-HI-010: return HistorialResponse\n{HTTP 200 OK}
    deactivate Coord
    API --> Web: MSG-HI-011: return 200 + historial details
    deactivate API
    Web --> Prop: MSG-HI-012: mostrarHistorialCompleto()
    deactivate Web

    Note over Hist: **RF-UMA-09-013:**\nHistorial inmutable\ncon firmas PQC + LTV
    Note over KIZ: **RFC 3126 + RFC 3161:**\nLong-Term Validation\ncon validez 20+ anos
```

**Duración total estimada:** ~300ms (p50), ~500ms (p95)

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

## 16. Consideraciones de Performance

### 16.1. Performance por Componente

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

### 16.2. Optimizaciones de Performance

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

### 16.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Validación Stud Book** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Validación lista negra** | Búsqueda en lista grande | Indexación + cache | Data Architect |
| **Audit trail** | Múltiples escrituras | Batch writes | DBA Lead |
| **Reconciliación** | Comparación masiva | Batch processing + indexing | Data Architect |

---

## 17. Consideraciones Regulatorias, de Compliance y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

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

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Justificaciones)** | Cifrado AES-256-GCM | GestorJustificaciones |
| **Consent** | MFA + justificación obligatoria | MFAValidator + GestorJustificaciones |
| **Transparency** | Historial visible | GestorHistorial |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo justificación necesaria | GestorJustificaciones |
| **Purpose Limitation** | Solo para identificación equina | Todos los componentes |
| **No Repudio** | Firma PQC + LTV | SealingManager |

### 17.3. Compliance Checklist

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

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Componente BCE | Origen |
|----------------|--------|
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

| Componente BCE | Destino |
|----------------|---------|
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

## 19. ADRs del Diagrama

### 19.1. ADR-RD-09-001: Orchestrator Pattern con NombreCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de nombres tiene múltiples operaciones (registro, validación, solicitud de cambio, sincronización con Stud Book, auditoría, sellado) con dependencias complejas, incluyendo integración con Stud Book.
- **Decisión**: Usar NombreCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-09-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación (formato, lista negra, prefijo, justificación) son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión**: Separar en múltiples Validators independientes (ValidadorNombres, GestorListaNegra, GestorJustificaciones, MFAValidator, PermissionValidator) en lugar de un solo Validator.
- **Consecuencias**:
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-09-003: Managers Separados para Cada Operación de Resolución

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de resolución (gestión de solicitudes, historial, alias, sincronización con Stud Book) tienen responsabilidades y validaciones distintas.
- **Decisión**: Modelar cada operación de resolución como un Manager separado (GestorSolicitudes, GestorHistorial, GestorAlias, SincronizadorStudBook).
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 19.4. ADR-RD-09-004: ValidadorNombres y GestorListaNegra como Boundaries Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La validación de nombres y la gestión de lista negra son procesos complejos con requisitos específicos.
- **Decisión**: Modelar ValidadorNombres y GestorListaNegra como boundaries separados con responsabilidad exclusiva.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Fácil evolución independiente
  - ✅ Reutilización de validadores
  - ⚠️ Dos boundaries que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita manejo de reglas específicas

### 19.5. ADR-RD-09-005: FallbackManager como Control Dedicado para Fallbacks Graceful

- **Estado**: ✅ Accepted
- **Contexto:** UC09 tiene 1 fallback específico: Stud Book (sincronización asíncrona).
- **Decisión**: Modelar FallbackManager como control separado con responsabilidad exclusiva de gestionar el fallback.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento de resiliencia
  - ✅ Continuidad del servicio
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Complejidad de manejo de fallback
  - ⚠️ Necesita monitoring de uso de fallback

### 19.6. ADR-RD-09-006: GestorJustificaciones como Control Dedicado para Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen datos personales que requieren protección especial (GDPR Art. 5 y 16).
- **Decisión**: Modelar GestorJustificaciones como control separado con responsabilidad exclusiva de cifrado AES-256-GCM.
- **Consecuencias**:
  - ✅ Seguridad de justificaciones
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere expertise en criptografía

### 19.7. ADR-RD-09-007: StudBookIntegration como Control Dedicado para Integración

- **Estado**: ✅ Accepted
- **Contexto:** UC09 debe integrarse bidireccionalmente con Stud Books.
- **Decisión**: Modelar StudBookIntegration como control separado con responsabilidad exclusiva de integración bidireccional.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Integración bidireccional clara
  - ✅ Fácil evolución independiente
  - ⚠️ Control que mantener
  - ⚠️ Requiere coordinación con SincronizadorStudBook
  - ⚠️ Necesita manejo de fallbacks

### 19.8. ADR-RD-09-008: SincronizadorStudBook como Control Dedicado para Sincronización Asíncrona

- **Estado**: ✅ Accepted
- **Contexto:** La sincronización con Stud Book puede ser lenta o fallar, requiriendo procesamiento asíncrono.
- **Decisión**: Modelar SincronizadorStudBook como control separado con responsabilidad exclusiva de sincronización asíncrona.
- **Consecuencias**:
  - ✅ Control de uso de recursos
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Complejidad de manejo de sincronización
  - ⚠️ Necesita monitoring de sincronización

### 19.9. ADR-RD-09-009: GestorHistorial como Control Dedicado para Historial Inmutable

- **Estado**: ✅ Accepted
- **Contexto:** El historial de nombres debe ser inmutable para compliance legal.
- **Decisión**: Modelar GestorHistorial como control separado con responsabilidad exclusiva de gestión de historial inmutable.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda

### 19.10. ADR-RD-09-010: ReconciliationService como Control Dedicado para Reconciliación

- **Estado**: ✅ Accepted
- **Contexto:** Los datos locales pueden divergir de los datos en Stud Book, requiriendo reconciliación periódica.
- **Decisión**: Modelar ReconciliationService como control separado con responsabilidad exclusiva de reconciliación.
- **Consecuencias**:
  - ✅ Consistencia entre sistemas
  - ✅ Detección temprana de inconsistencias
  - ✅ Cumplimiento regulatorio
  - ⚠️ Overhead de reconciliación
  - ⚠️ Requiere scheduling periódico
  - ⚠️ Necesita monitoring de reconciliación

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-09-001** | NombreCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-09-002** | Stud Book API no disponible | 3 | 4 | 12 | Circuit breaker + fallback asíncrono | Integration Lead |
| **RISK-RD-09-003** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-RD-09-004** | Lista negra desactualizada | 3 | 3 | 9 | Proceso de actualización semestral | Legal Counsel |
| **RISK-RD-09-005** | Intento de fraude con cambio de nombre | 2 | 5 | 10 | MFA obligatorio + audit inmutable + justificación | Security Lead |
| **RISK-RD-09-006** | Race condition en solicitudes concurrentes | 3 | 3 | 9 | Optimistic locking + testing | Architect |
| **RISK-RD-09-007** | Timeout de validación Stud Book | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-RD-09-008** | Pérdida de justificación en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-RD-09-009** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-RD-09-010** | Inconsistencia entre nombre local y Stud Book | 3 | 4 | 12 | ReconciliationService periódico | Integration Lead |
| **RISK-RD-09-011** | Bypass de MFA | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-RD-09-012** | Justificación insuficiente aceptada | 2 | 3 | 6 | Validación estricta de longitud | QA Lead |
| **RISK-RD-09-013** | Alias duplicado en tenant | 3 | 3 | 9 | Database constraint UNIQUE | DBA Lead |
| **RISK-RD-09-014** | Cambio de nombre principal no autorizado | 2 | 4 | 8 | RBAC estricto + audit trail | Security Lead |
| **RISK-RD-09-015** | Exposición de datos personales en justificación | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Propietario** | `:Propietario` | Actor lifeline |
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API** | `:API` | Boundary lifeline |
| **ValidadorNombres** | `:ValidadorNombres` | Boundary lifeline |
| **ListaNegraUI** | `:ListaNegraUI` | Boundary lifeline |
| **JustificacionUI** | `:JustificacionUI` | Boundary lifeline |
| **HistorialUI** | `:HistorialUI` | Boundary lifeline |
| **MFAUI** | `:MFAUI` | Boundary lifeline |
| **StudBookSyncUI** | `:StudBookSyncUI` | Boundary lifeline |
| **KIZUSHI_IF** | `:KIZUSHI_IF` | Boundary lifeline |
| **SHUGO_IF** | `:SHUGO_IF` | Boundary lifeline |
| **HITO_IF** | `:HITO_IF` | Boundary lifeline |
| **StudBook_IF** | `:StudBook_IF` | Boundary lifeline |
| **NombreCoordinator** | `:NombreCoordinator` | Control lifeline |
| **ValidadorNombres** | `:ValidadorNombres` | Control lifeline |
| **GestorListaNegra** | `:GestorListaNegra` | Control lifeline |
| **GestorJustificaciones** | `:GestorJustificaciones` | Control lifeline |
| **GestorSolicitudes** | `:GestorSolicitudes` | Control lifeline |
| **GestorHistorial** | `:GestorHistorial` | Control lifeline |
| **GestorAlias** | `:GestorAlias` | Control lifeline |
| **SincronizadorStudBook** | `:SincronizadorStudBook` | Control lifeline |
| **AuditTrailManager** | `:AuditTrailManager` | Control lifeline |
| **EventPublisher** | `:EventPublisher` | Control lifeline |
| **SealingManager** | `:SealingManager` | Control lifeline |
| **MFAValidator** | `:MFAValidator` | Control lifeline |
| **PermissionValidator** | `:PermissionValidator` | Control lifeline |
| **FallbackManager** | `:FallbackManager` | Control lifeline |
| **JobScheduler** | `:JobScheduler` | Control lifeline |
| **NotificationService** | `:NotificationService` | Control lifeline |
| **StudBookIntegration** | `:StudBookIntegration` | Control lifeline |
| **ReconciliationService** | `:ReconciliationService` | Control lifeline |
| **Nombre** | `:Nombre` | Entity lifeline |
| **Alias** | `:Alias` | Entity lifeline |
| **Historial** | `:Historial` | Entity lifeline |
| **Solicitud** | `:Solicitud` | Entity lifeline |
| **Texto** | `:Texto` | Entity lifeline |
| **Justificacion** | `:Justificacion` | Entity lifeline |
| **SHUGO** | `:SHUGO` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **StudBook** | `:StudBook` | System lifeline |
| **Kafka** | `:Kafka` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Propietario | WebForm | `solicitarCambioNombre(nuevo, justificacion)` | Sync |
| WebForm | API | `POST /v1/nombres/{id}/cambiar` | Sync |
| API | NombreCoordinator | `solicitarCambio(command, actor)` | Sync |
| NombreCoordinator | MFAValidator | `validateMFA(token)` | Sync |
| MFAValidator | SHUGO | `introspectToken(token)` | Sync |
| SHUGO | MFAValidator | `return Claims` | Reply |
| MFAValidator | NombreCoordinator | `return Result<boolean>` | Reply |
| NombreCoordinator | PermissionValidator | `checkPermission(claims, action)` | Sync |
| PermissionValidator | SHUGO | `evaluatePolicies(claims)` | Sync |
| SHUGO | PermissionValidator | `return Decision` | Reply |
| PermissionValidator | NombreCoordinator | `return Result<boolean>` | Reply |
| NombreCoordinator | ValidadorNombres | `validarFormato(texto)` | Sync |
| ValidadorNombres | NombreCoordinator | `return Result<boolean>` | Reply |
| NombreCoordinator | GestorListaNegra | `validarListaNegra(texto)` | Sync |
| GestorListaNegra | NombreCoordinator | `return Result<boolean>` | Reply |
| NombreCoordinator | GestorJustificaciones | `validarJustificacion(justificacion)` | Sync |
| GestorJustificaciones | NombreCoordinator | `return Result<boolean>` | Reply |
| NombreCoordinator | GestorJustificaciones | `cifrarJustificacion(justificacion)` | Sync |
| GestorJustificaciones | NombreCoordinator | `return Result<Justificacion>` | Reply |
| NombreCoordinator | SincronizadorStudBook | `verificarDisponibilidad(texto, anio)` | Sync |
| SincronizadorStudBook | StudBookIntegration | `verificarDisponibilidad(texto, anio)` | Sync |
| StudBookIntegration | StudBook | `GET /v1/nombres/disponibilidad` | Sync |
| StudBook | StudBookIntegration | `return {disponible: true}` | Reply |
| StudBookIntegration | SincronizadorStudBook | `return Result<boolean>` | Reply |
| SincronizadorStudBook | NombreCoordinator | `return Result<boolean>` | Reply |
| NombreCoordinator | GestorSolicitudes | `crearSolicitud(texto, justificacion)` | Sync |
| GestorSolicitudes | NombreCoordinator | `return Result<SolicitudCambioNombre>` | Reply |
| NombreCoordinator | AuditTrailManager | `logAuditEntry(actor, "SolicitudCambioCreada", solicitudId)` | Sync |
| AuditTrailManager | KIZUSHI | `logAudit(entry)` | Sync |
| KIZUSHI | AuditTrailManager | `return confirmation` | Reply |
| AuditTrailManager | NombreCoordinator | `return Result<void>` | Reply |
| NombreCoordinator | EventPublisher | `publishEvents(events)` | Sync |
| EventPublisher | Kafka | `publish(topic, key, value)` | Async |
| Kafka | EventPublisher | `return ack` | Async |
| EventPublisher | NombreCoordinator | `return Result<void>` | Reply |
| NombreCoordinator | SealingManager | `sealEvents(events)` | Sync |
| SealingManager | KIZUSHI | `sealEvent(event)` | Sync |
| KIZUSHI | SealingManager | `return LTVArchive` | Reply |
| SealingManager | NombreCoordinator | `return Result<LTVArchive>` | Reply |
| NombreCoordinator | NotificationService | `notifyStakeholders(solicitud)` | Sync |
| NotificationService | NOTIFY | `notifyActor()` | Async |
| NOTIFY | NotificationService | `return ack` | Async |
| NotificationService | NombreCoordinator | `return Result<void>` | Reply |
| NombreCoordinator | API | `return SolicitudResponse` | Sync |
| API | WebForm | `return 202 + solicitud details` | Sync |
| WebForm | Propietario | `showConfirmation("Solicitud enviada")` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **F-001** | alt | Stud Book disponible / no disponible | SincronizadorStudBook, StudBookIntegration, FallbackManager |
| **F-002** | alt | Permisos válidos / inválidos | PermissionValidator |
| **F-003** | alt | MFA válido / inválido | MFAValidator |
| **F-004** | alt | Formato válido / inválido | ValidadorNombres |
| **F-005** | alt | Lista negra válida / inválida | GestorListaNegra |
| **F-006** | alt | Justificación válida / inválida | GestorJustificaciones |
| **F-007** | alt | Disponibilidad confirmada / rechazada | StudBookIntegration |
| **F-008** | loop | Para cada entrada del historial | GestorHistorial, KIZUSHI |
| **F-009** | break | Error de BD | AuditTrailManager |
| **F-010** | break | Error de autenticación | MFAValidator |
| **F-011** | break | Error de autorización | PermissionValidator |
| **F-012** | break | Error de validación | ValidadorNombres, GestorListaNegra, GestorJustificaciones |
| **F-013** | critical | Transacción ACID | AuditTrailManager |
| **F-014** | opt | Sincronización con Stud Book | SincronizadorStudBook, StudBookIntegration |
| **F-015** | opt | Notificación a stakeholders | NotificationService, NOTIFY |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-09) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-09) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-09) | Estados gestionados |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07/08) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en justificaciones |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 22.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | Mermaid, PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Architecture Validation** | ArchUnit, jqassistant | Validación de reglas BCE |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest, WireMock | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Robustness Diagram con 12 Boundaries, 18 Controls, 6 Entities, 10 Value Objects, 5 actores, reglas BCE validadas, 3 matrices de trazabilidad, 4 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 24. Anexos

- **Anexo A:** Diagrama de Robustez en Mermaid (source code)
- **Anexo B:** Matriz de Componentes vs. Requisitos (CSV)
- **Anexo C:** Matriz de Componentes vs. Actividades (CSV)
- **Anexo D:** Matriz de Componentes vs. Estados (CSV)
- **Anexo E:** Reglas BCE Validation Script (ArchUnit)
- **Anexo F:** Component Catalog (JSON)
- **Anexo G:** Jacobson's BCE Original Paper
- **Anexo H:** ICONIX Process Documentation
- **Anexo I:** GRASP Patterns Reference
- **Anexo J:** SOLID Principles Reference
- **Anexo K:** UML 2.5 Specification
- **Anexo L:** Domain-Driven Design Reference
- **Anexo M:** WAHO Naming Rules
- **Anexo N:** ISO 11784/11785 Standard
- **Anexo O:** UELN Standard (WAHO)
- **Anexo P:** SENASA Resolución 211/2019
- **Anexo Q:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo R:** GDPR Art. 5 - Principios de Tratamiento
- **Anexo S:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo T:** GDPR - Protección de Datos
- **Anexo U:** ISO 27001 - Gestión de Seguridad
- **Anexo V:** SOC 2 Type II - Controles de Seguridad
- **Anexo W:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo X:** Reglas de Nomenclatura de Stud Books
- **Anexo Y:** Configuración de MFA
- **Anexo Z:** Plantilla de Justificación para Cambio de Nombre
- **Anexo AA:** Procedimiento de Fallback Asíncrono
- **Anexo AB:** Procedimiento de Reconciliación con Stud Book
- **Anexo AC:** Procedimiento de Recuperación ante Fallos
- **Anexo AD:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño de la gestión de nombres y alias en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-09. Acceso obligatorio para Domain Architects, Tech Leads, Business Analysts, QA Leads, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>