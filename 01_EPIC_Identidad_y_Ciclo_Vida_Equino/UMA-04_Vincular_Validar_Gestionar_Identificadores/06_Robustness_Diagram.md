# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019  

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
- [17. Consideraciones Regulatorias y de Compliance](#17-consideraciones-regulatorias-y-de-compliance)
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

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular, consultar)
- **Validación regulatoria** con SENASA, Stud Book y FEI (con fallback graceful)
- **Re-verificación periódica** automática cada 12 meses
- **Desvinculación segura** con restricciones estrictas y justificación obligatoria
- **Historial inmutable** (append-only) de todos los cambios
- **Optimistic locking** con campo `version` para prevenir race conditions
- **Integración con UMA-05** para detección de duplicados fuzzy
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson
9. **Modelar CRUD completo**: Componentes específicos para cada operación
10. **Modelar re-verificación periódica**: Componentes para job scheduler
11. **Modelar desvinculación segura**: Componentes con validaciones estrictas
12. **Modelar historial inmutable**: Componentes append-only

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **12 componentes Boundary** (interfaces de usuario, API, sistemas externos, job scheduler)
- ✅ **26 componentes Control** (coordinadores de lógica de negocio)
- ✅ **6 componentes Entity** (aggregate root, entidades, historial)
- ✅ **10 componentes Value Object** (tipos, estados, formatos)
- ✅ **11 actores** (3 primarios, 6 secundarios internos, 3 secundarios externos)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **6 flujos de interacción** principales (uno por cada operación CRUD)
- ✅ **Consideraciones de seguridad, privacidad, performance y regulatorias**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos
- ✅ **Evolución** hacia el diagrama de secuencia

### 1.4. No Alcance

- ❌ Diagrama de secuencia detallado (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Implementación de código (→ repositorio de código)
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-04) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-04) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-04) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-04) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-03) | **Predecesor**: equino debe estar en estado Activo |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC04 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Coordinador, SENASA, Job Scheduler |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebForm, APIEndpoint, SENASA_IF |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | IdentifierManagementCoordinator, FormatValidator |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Identificador, HistorialIdentificadores |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC04 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Coordinador → WebForm |
| **R2** | Boundary → Control | ✅ WebForm → IdentifierManagementCoordinator |
| **R3** | Control → Entity | ✅ IdentifierManagementCoordinator → Identificador |
| **R4** | Control → Control | ✅ IdentifierManagementCoordinator → FormatValidator |
| **R5** | Entity → Entity | ✅ Identificador → HistorialIdentificadores |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC04 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC04 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC04 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC04 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC04 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC04 |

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
| **RD11** | **CRUD Lifecycle** | Componentes específicos para cada operación CRUD |
| **RD12** | **Append-Only Integrity** | Componentes para historial inmutable |
| **RD13** | **Safe Unlinking** | Componentes con validaciones estrictas |
| **RD14** | **Graceful Fallback** | Componentes para fallback regulatorio |
| **RD15** | **Regulatory Compliance** | Componentes para validación con SENASA/Stud Book/FEI |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Coordinador`, `SENASA` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormGestion`, `APIEndpoint`, `SENASA_IF` |
| **Control** | Sustantivo + "Coordinator/Validator/Manager" | `IdentifierManagementCoordinator`, `FormatValidator` |
| **Entity** | Sustantivo de dominio | `Identificador`, `HistorialIdentificadores` |
| **Value Object** | Sustantivo de dominio | `TipoIdentificador`, `EstadoVerificacion` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Boundary | Interfaces de usuario y API |
| **🟢 Verde** | Control | Lógica de coordinación |
| **🟠 Naranja** | Entity | Entidades de dominio |
| **🟣 Morado** | Value Object | Objetos de valor inmutables |
| **⚫ Negro** | Actor | Actores humanos y sistemas |
| **🔴 Rojo** | External System | Sistemas externos |
| **🟡 Amarillo** | Regulatory Component | Componentes regulatorios |
| **🟤 Marrón** | Scheduler Component | Componentes de scheduling |

### 3.3. Anotaciones de Componentes

Cada componente incluye:

```
[Nombre]
<<stereotype>>
- atributos clave
+ métodos públicos
[SLA: <target]
[RFs: RF-XXX]
[REG: ISO/UELN/SENASA]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Robustness Diagram en el Flujo de Diseño

```plantuml
@startuml Design_Process_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Diseño — Posición del Robustness Diagram (疾風)

rectangle "📋 Análisis" {
    rectangle "Requirements\nSpecification" as Req
    rectangle "Use Case\nDiagram" as UC
    rectangle "Activity\nDiagram" as Act
}

rectangle "🏗️ Diseño" {
    rectangle "Domain Model\n(Initial)" as DM
    rectangle "State Machine\nDiagram" as SM
    rectangle "Robustness\nDiagram" as RD
    rectangle "Sequence\nDiagram" as SD
    rectangle "Final Class\nDesign" as CD
}

rectangle "⚙️ Implementación" {
    rectangle "Código\nTypeScript" as Code
    rectangle "Tests\nUnit/Int/E2E" as Tests
}

Req --> UC : "Refina"
UC --> Act : "Detalla flujos"
Act --> DM : "Identifica entidades"
DM --> SM : "Modela estados"
SM --> RD : "Asigna responsabilidades"
RD --> SD : "Define interacciones"
SD --> CD : "Diseña clases"
CD --> Code : "Implementa"
Code --> Tests : "Valida"

note right of RD
  **ESTE DOCUMENTO:**
  Puente entre análisis
  estático y diseño
  dinámico
end note

@enduml
```

### 4.2. Evolución desde el Modelo de Dominio Inicial

| Elemento en `04_Initial_Domain_Model.md` | Evolución en Robustness Diagram |
|------------------------------------------|--------------------------------|
| **Aggregate Root: Equino** | → Entity `Equino` + Control `IdentifierManagementCoordinator` |
| **Entity: Identificador** | → Entity `Identificador` + Controls `LinkingManager`, `VerifyingManager`, `UpdatingManager`, `UnlinkingManager` |
| **Entity: HistorialIdentificadores** | → Entity `HistorialIdentificadores` + Control `HistoryManager` |
| **Entity: OrganismoCertificador** | → Entity `OrganismoCertificador` + Controls `SENASAValidator`, `StudBookValidator`, `FEIValidator` |
| **Entity: AlertaReVerificacion** | → Entity `AlertaReVerificacion` + Control `ReVerifyingManager` |
| **Entity: SolicitudReVerificacion** | → Entity `SolicitudReVerificacion` + Control `ReVerifyingManager` |
| **VO: TipoIdentificador** | → VO `TipoIdentificador` + Control `FormatValidator` |
| **VO: EstadoVerificacion** | → VO `EstadoVerificacion` (referenciado por Identificador) |
| **VO: Microchip** | → VO `Microchip` + Control `MicrochipValidator` |
| **VO: UELN** | → VO `UELN` + Control `UELNValidator` |
| **VO: RegistroSENASA** | → VO `RegistroSENASA` + Control `SENASAValidator` |
| **VO: RegistroFEI** | → VO `RegistroFEI` + Control `FEIValidator` |
| **VO: RegistroStudBook** | → VO `RegistroStudBook` + Control `StudBookValidator` |
| **VO: JustificacionDesvinculacion** | → VO `JustificacionDesvinculacion` + Control `JustificationValidator` |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |
| **VO: AtributoVersionado** | → VO `AtributoVersionado` + Control `VersionManager` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 |
|---------|--------|--------|--------|--------|
| **Boundaries** | 9 | 13 | 12 | **12** (+ Job Scheduler, UMA-05) |
| **Controls** | 10 | 18 | 20 | **26** (+ FormatValidator, MicrochipValidator, UELNValidator, SENASAValidator, StudBookValidator, FEIValidator, UniquenessChecker, DuplicateDetector, LinkingManager, VerifyingManager, UpdatingManager, UnlinkingManager, ReVerifyingManager, HistoryManager, JustificationValidator, VersionManager) |
| **Entities** | 5 | 7 | 9 | **6** (+ OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion) |
| **Value Objects** | 8 | 11 | 12 | **10** (+ TipoIdentificador, EstadoVerificacion, RegistroSENASA, RegistroFEI, RegistroStudBook, JustificacionDesvinculacion) |
| **Actors** | 11 | 13 | 11 | **11** (+ UMA-05, Job Scheduler) |
| **CRUD Components** | Create only | Create only | Update + Migrate | **Full CRUD** |
| **Regulatory Components** | 0 | 0 | 3 | **3** (SENASA, StudBook, FEI Validators) |
| **ReVerifying Components** | 0 | 0 | 0 | **2** (ReVerifyingManager, Job Scheduler) |
| **Unlinking Components** | 0 | 0 | 0 | **2** (UnlinkingManager, JustificationValidator) |
| **History Components** | 0 | 0 | 1 | **2** (HistoryManager + append-only triggers) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC04_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) — UC04: Gestionar Identificadores (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario" as Vet #1976D2
actor "Propietario" as Prop #1976D2

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM" as SHUGO #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "OMOTE\n(Portal Público)" as OMOTE #757575
actor "UMA-05\n(Duplicados)" as UMA05 #757575
actor "Job Scheduler\n(Re-verificación)" as Scheduler #757575

' ===== ACTORES SECUNDARIOS EXTERNOS =====
actor "SENASA\n(Validación Microchip)" as SENASA #424242
actor "Stud Books\n(Validación UELN)" as StudBook #424242
actor "FEI\n(Validación Registro)" as FEI #424242

' ===== BOUNDARIES =====
package "🔵 Boundaries (Interfaces)" {
    boundary "WebForm\nGestión Identificadores" as WebForm #1976D2
    boundary "API Endpoint\n/v1/equinos/{id}/identificadores" as API #1976D2
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
    boundary "OMOTE Interface\n(REST)" as OMOTE_IF #1976D2
    boundary "UMA-05 Interface\n(Event-driven)" as UMA05_IF #1976D2
    boundary "SENASA Interface\n(REST)" as SENASA_IF #1976D2
    boundary "StudBook Interface\n(REST)" as StudBook_IF #1976D2
    boundary "FEI Interface\n(REST)" as FEI_IF #1976D2
    boundary "Job Scheduler\nInterface" as Scheduler_IF #1976D2
}

' ===== CONTROLS =====
package "🟢 Controls (Coordinadores)" {
    control "Identifier\nManagement\nCoordinator" as IdMgrCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "Owner\nValidator" as OwnerVal #388E3C
    control "Equino\nValidator" as EquinoVal #388E3C
    control "Legal Hold\nValidator" as LegalHoldVal #388E3C
    control "Format\nValidator" as FormatVal #388E3C
    control "Microchip\nValidator" as MicrochipVal #388E3C
    control "UELN\nValidator" as UELNVal #388E3C
    control "SENASA\nValidator" as SENASAVal #388E3C
    control "Stud Book\nValidator" as StudBookVal #388E3C
    control "FEI\nValidator" as FEIVal #388E3C
    control "Uniqueness\nChecker" as UniqCheck #388E3C
    control "Duplicate\nDetector" as DupDetect #388E3C
    control "Linking\nManager" as LinkMgr #388E3C
    control "Verifying\nManager" as VerifyMgr #388E3C
    control "Updating\nManager" as UpdateMgr #388E3C
    control "Unlinking\nManager" as UnlinkMgr #388E3C
    control "ReVerifying\nManager" as ReVerifyMgr #388E3C
    control "History\nManager" as HistMgr #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
    control "Stakeholder\nNotifier" as StakeholderNotif #388E3C
    control "Justification\nValidator" as JustifVal #388E3C
    control "Version\nManager" as VersionMgr #388E3C
}

' ===== ENTITIES =====
package "🟠 Entities (Dominio)" {
    entity "Equino\n(Aggregate Root)" as Equino #F57C00
    entity "Identificador" as Identif #F57C00
    entity "HistorialIdentificadores" as Historial #F57C00
    entity "OrganismoCertificador" as Organismo #F57C00
    entity "AlertaReVerificacion" as Alerta #F57C00
    entity "SolicitudReVerificacion" as Solicitud #F57C00
}

' ===== VALUE OBJECTS =====
package "🟣 Value Objects" {
    entity "TipoIdentificador" as TipoId #7B1FA2
    entity "EstadoVerificacion" as EstadoVerif #7B1FA2
    entity "Microchip" as Micro #7B1FA2
    entity "UELN" as UELN #7B1FA2
    entity "RegistroSENASA" as RegSEN #7B1FA2
    entity "RegistroFEI" as RegFEI #7B1FA2
    entity "RegistroStudBook" as RegSB #7B1FA2
    entity "JustificacionDesvinculacion" as Justif #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
    entity "AtributoVersionado" as AtribVer #7B1FA2
}

' ===== RELACIONES ACTOR → BOUNDARY =====
Coord --> WebForm : "Gestiona identificadores"
Coord --> API : "CRUD identificadores"
Vet --> API : "CRUD identificadores"
Prop --> API : "Actualiza datos propios"
Scheduler --> Scheduler_IF : "Trigger re-verificación"

' ===== RELACIONES BOUNDARY → CONTROL =====
WebForm --> IdMgrCoord : "Submit gestión"
API --> IdMgrCoord : "Forward request"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
HITO_IF --> OwnerVal : "Validate owner"
KIZUSHI_IF --> SealMgr : "Seal event"
NOTIFY_IF --> StakeholderNotif : "Send notifications"
OMOTE_IF --> StakeholderNotif : "Update public profile"
UMA05_IF --> DupDetect : "Detect duplicates"
SENASA_IF --> SENASAVal : "Validate microchip"
StudBook_IF --> StudBookVal : "Validate UELN"
FEI_IF --> FEIVal : "Validate FEI registry"
Scheduler_IF --> ReVerifyMgr : "Trigger re-verification"

' ===== RELACIONES CONTROL → CONTROL =====
IdMgrCoord --> AuthVal : "Validate auth"
IdMgrCoord --> AuthzVal : "Validate perms"
IdMgrCoord --> OwnerVal : "Validate owner"
IdMgrCoord --> EquinoVal : "Validate equino"
IdMgrCoord --> LegalHoldVal : "Validate legal hold"
IdMgrCoord --> FormatVal : "Validate format"
FormatVal --> MicrochipVal : "Validate microchip"
FormatVal --> UELNVal : "Validate UELN"
IdMgrCoord --> UniqCheck : "Check uniqueness"
IdMgrCoord --> DupDetect : "Detect duplicates"
DupDetect --> UMA05_IF : "Query UMA-05"
IdMgrCoord --> LinkMgr : "Link identifier"
IdMgrCoord --> VerifyMgr : "Verify identifier"
IdMgrCoord --> UpdateMgr : "Update identifier"
IdMgrCoord --> UnlinkMgr : "Unlink identifier"
IdMgrCoord --> ReVerifyMgr : "Re-verify identifier"
IdMgrCoord --> HistMgr : "Manage history"
IdMgrCoord --> PersistMgr : "Persist data"
IdMgrCoord --> EventPub : "Publish events"
IdMgrCoord --> SealMgr : "Seal events"
IdMgrCoord --> StakeholderNotif : "Notify stakeholders"
UnlinkMgr --> JustifVal : "Validate justification"
LinkMgr --> VersionMgr : "Increment version"
UpdateMgr --> VersionMgr : "Increment version"
UnlinkMgr --> VersionMgr : "Increment version"
VerifyMgr --> SENASAVal : "Verify with SENASA"
VerifyMgr --> StudBookVal : "Verify with Stud Book"
VerifyMgr --> FEIVal : "Verify with FEI"
ReVerifyMgr --> SENASAVal : "Re-verify with SENASA"
ReVerifyMgr --> StudBookVal : "Re-verify with Stud Book"
ReVerifyMgr --> FEIVal : "Re-verify with FEI"

' ===== RELACIONES CONTROL → ENTITY =====
PersistMgr --> Equino : "Load/Update"
PersistMgr --> Identif : "Create/Update/Delete"
PersistMgr --> Historial : "Create (append-only)"
PersistMgr --> Organismo : "Load"
PersistMgr --> Alerta : "Create/Update"
PersistMgr --> Solicitud : "Create/Update"
LinkMgr --> Identif : "Create"
VerifyMgr --> Identif : "Update estado"
UpdateMgr --> Identif : "Update datos"
UnlinkMgr --> Identif : "Soft delete"
ReVerifyMgr --> Identif : "Update estado"
ReVerifyMgr --> Alerta : "Create"
ReVerifyMgr --> Solicitud : "Create"
HistMgr --> Historial : "Create"
VersionMgr --> Identif : "Increment version"
JustifVal --> Justif : "Validate"
FormatVal --> TipoId : "Validate"
MicrochipVal --> Micro : "Validate"
UELNVal --> UELN : "Validate"
SENASAVal --> RegSEN : "Validate"
FEIVal --> RegFEI : "Validate"
StudBookVal --> RegSB : "Validate"
SealMgr --> Firma : "Create signature"
EventPub --> Identif : "Read state"

' ===== RELACIONES ENTITY → ENTITY =====
Equino --> Identif : "has 0..*"
Equino --> Historial : "has 0..*"
Equino --> Organismo : "certified by 0..*"
Equino --> Alerta : "has 0..*"
Equino --> Solicitud : "has 0..*"
Identif --> TipoId : "has type"
Identif --> EstadoVerif : "has state"
Identif --> Micro : "can be"
Identif --> UELN : "can be"
Identif --> RegSEN : "can be"
Identif --> RegFEI : "can be"
Identif --> RegSB : "can be"
Identif --> Organismo : "certified by 0..1"
Identif --> Historial : "has 0..*"
Identif --> Alerta : "has 0..*"
Identif --> Solicitud : "has 0..*"
Identif --> Justif : "unlinked with"
Identif --> AtribVer : "has"
Historial --> Firma : "signed with"
Alerta --> Solicitud : "triggers"

' ===== RELACIONES CONTROL → ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
OwnerVal --> HITO : "Validate owner"
LegalHoldVal --> HITO : "Validate legal hold"
SENASAVal --> SENASA : "Validate microchip"
StudBookVal --> StudBook : "Validate UELN"
FEIVal --> FEI : "Validate FEI registry"
DupDetect --> UMA05 : "Detect duplicates"
SealMgr --> KIZUSHI : "Seal with PQC"
StakeholderNotif --> NOTIFY : "Send notifications"
StakeholderNotif --> OMOTE : "Update profile"
ReVerifyMgr --> Scheduler : "Schedule re-verification"

note right of IdMgrCoord
  **Control Principal:**
  Coordina todas las operaciones
  CRUD sobre identificadores
  desde vinculación hasta
  desvinculación
end note

note right of Equino
  **Aggregate Root:**
  - Controla CRUD de identificadores
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado con optimistic locking
  - Estado vital: Activo
end note

note right of Identif
  **Entity Principal:**
  - CRUD completo
  - 6 estados de verificación
  - Soft delete
  - Versionado
  - Optimistic locking
end note

note right of Historial
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Compliance ISO 27001
  - Audit trail completo
end note

note right of SENASAVal
  **Validación Regulatoria:**
  - SENASA (microchip)
  - Stud Book (UELN)
  - FEI (registro)
  - Fallback graceful
end note

note right of ReVerifyMgr
  **Re-verificación:**
  - Automática cada 12 meses
  - On-demand por usuario
  - Job scheduler integration
end note

note right of UnlinkMgr
  **Desvinculación Segura:**
  - Validación único ID verificado
  - Justificación obligatoria
  - Soft delete (no hard delete)
  - Audit trail completo
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 3 | Coordinador, Veterinario, Propietario |
| **Actores Secundarios Internos** | 7 | KIZUSHI, SHUGO, HITO, NOTIFY, OMOTE, UMA-05, Job Scheduler |
| **Actores Secundarios Externos** | 3 | SENASA, Stud Books, FEI |
| **Boundaries** | 12 | WebForm, API, 10 interfaces de sistemas |
| **Controls** | 26 | IdentifierManagementCoordinator, Validators, Managers |
| **Entities** | 6 | Equino, Identificador, HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion |
| **Value Objects** | 10 | TipoIdentificador, EstadoVerificacion, Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, JustificacionDesvinculacion, FirmaHibrida, AtributoVersionado |
| **TOTAL** | **67** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory |
|----|----------|------|-----------------|-----------|-----|------------|
| **B-001** | WebForm Gestión Identificadores | UI Web | Coordinador | HTTPS + WebSocket | < 200ms render | — |
| **B-002** | API Endpoint /v1/equinos/{id}/identificadores | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-003** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | — |
| **B-004** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | — |
| **B-005** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | — |
| **B-006** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | — |
| **B-007** | OMOTE Interface | REST | Sistema | HTTPS + JWT | < 500ms | — |
| **B-008** | UMA-05 Interface | Event-driven | Sistema | Kafka + REST | < 500ms | — |
| **B-009** | SENASA Interface | REST | Sistema | HTTPS + API Key | < 2000ms | SENASA Res. 211/2019 |
| **B-010** | StudBook Interface | REST | Sistema | HTTPS + API Key | < 2000ms | UELN Standard |
| **B-011** | FEI Interface | REST | Sistema | HTTPS + API Key | < 2000ms | FEI Regulations |
| **B-012** | Job Scheduler Interface | REST | Sistema | HTTPS + JWT | < 200ms | — |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Gestión Identificadores**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para gestión CRUD de identificadores |
| **Actor Principal** | Coordinador de Santuario |
| **Flujo** | Lista de identificadores + formularios CRUD + historial |
| **Características** | Progressive disclosure, real-time validation, skeleton screens, export historial |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para validación regulatoria) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-073 |
| **RNFs Relacionados** | RNF-042 a RNF-051 (UX/Accessibility) |

**Interacciones:**

```
Coordinador → WebForm: Selecciona equino identificado
WebForm → IdentifierManagementCoordinator: Submit gestión (CRUD)
IdentifierManagementCoordinator → WebForm: Retorna resultado (201/200/400/403/409/422)
WebForm → Coordinador: Muestra confirmación o error
```

---

#### **B-002: API Endpoint /v1/equinos/{id}/identificadores**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API (NestJS/Express) |
| **Responsabilidad** | Endpoints CRUD para gestión de identificadores |
| **Actor Principal** | Todos los actores primarios |
| **Flujo** | Request → Validation → Processing → Response |
| **Características** | OpenAPI 3.0, rate limiting, idempotency, PQC signatures |
| **Protocolo** | HTTPS + JSON |
| **Versionado** | URL versioning (/v1/, /v2/) |
| **RFs Relacionados** | RF-001 a RF-073 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-071 (todos) |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019 |

**Endpoints:**

```
POST   /v1/equinos/{id}/identificadores           → Vincular
GET    /v1/equinos/{id}/identificadores           → Listar
GET    /v1/equinos/{id}/identificadores/{id}      → Consultar
PATCH  /v1/equinos/{id}/identificadores/{id}      → Actualizar
DELETE /v1/equinos/{id}/identificadores/{id}      → Desvincular
POST   /v1/equinos/{id}/identificadores/{id}/reverify → Re-verificar
GET    /v1/equinos/{id}/identificadores/historial → Consultar historial
```

---

#### **B-009: SENASA Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación oficial de microchips |
| **Actor Principal** | Sistema (IdentifierManagementCoordinator → SENASAValidator) |
| **Flujo** | Validar microchip → Retornar resultado |
| **Características** | API Key authentication, rate limiting, circuit breaker |
| **Protocolo** | HTTPS + JSON |
| **SLA** | < 2000ms |
| **Fallback** | Local validation + flag `pending_verification` |
| **RFs Relacionados** | RF-005, RF-016 |
| **RNFs Relacionados** | RNF-017, RNF-018 |
| **Regulatory** | SENASA Res. 211/2019 |

**Interacciones:**

```
SENASAValidator → SENASA_IF: POST /v1/microchips/verificar {microchip}
SENASA_IF → SENASA: REST call
SENASA → SENASA_IF: Válido/Inválido/No encontrado
SENASA_IF → SENASAValidator: Resultado
```

---

#### **B-010: StudBook Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación de UELN |
| **Actor Principal** | Sistema (IdentifierManagementCoordinator → StudBookValidator) |
| **Flujo** | Validar UELN → Retornar resultado |
| **Características** | API Key authentication, rate limiting, circuit breaker |
| **Protocolo** | HTTPS + JSON |
| **SLA** | < 2000ms |
| **Fallback** | Local validation + flag `pending_verification` |
| **RFs Relacionados** | RF-005, RF-016 |
| **RNFs Relacionados** | RNF-017, RNF-018 |
| **Regulatory** | UELN Standard |

---

#### **B-011: FEI Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación de registros FEI |
| **Actor Principal** | Sistema (IdentifierManagementCoordinator → FEIValidator) |
| **Flujo** | Validar registro FEI → Retornar resultado |
| **Características** | API Key authentication, rate limiting, circuit breaker |
| **Protocolo** | HTTPS + JSON |
| **SLA** | < 2000ms |
| **Fallback** | Local validation + flag `pending_verification` |
| **RFs Relacionados** | RF-005, RF-016 |
| **RNFs Relacionados** | RNF-017, RNF-018 |
| **Regulatory** | FEI Regulations |

---

#### **B-012: Job Scheduler Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Trigger de re-verificación periódica automática |
| **Actor Principal** | Sistema (Job Scheduler → ReVerifyingManager) |
| **Flujo** | Trigger → Re-verificar identificadores → Programar próxima |
| **Características** | Scheduled jobs, retry logic, alerting |
| **Protocolo** | HTTPS + JWT |
| **SLA** | < 200ms |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-018 |

**Interacciones:**

```
Scheduler → Scheduler_IF: Trigger re-verificación (cada 12 meses)
Scheduler_IF → ReVerifyMgr: Re-verificar identificadores
ReVerifyMgr → SENASAVal/StudBookVal/FEIVal: Verificar con organismos
ReVerifyMgr → Scheduler_IF: Programar próxima re-verificación
```

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory |
|----|---------|-----------------|-----|------------------|------------|
| **C-001** | IdentifierManagementCoordinator | Coordina todas las operaciones CRUD | < 2500ms total | RF-001 a RF-073 | ISO 11784/11785, UELN, SENASA |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-029 | — |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-004 | — |
| **C-004** | OwnerValidator | Valida propiedad del equino con HITO | < 100ms | RF-005 | — |
| **C-005** | EquinoValidator | Valida existencia y estado Activo del equino | < 30ms | RF-003 | — |
| **C-006** | LegalHoldValidator | Valida Legal Hold con HITO/HOUSHI | < 100ms | RF-009 | Ley 14.346 Art. 5 |
| **C-007** | FormatValidator | Valida formato de identificadores por tipo | < 10ms | RF-009 a RF-015 | ISO 11784/11785, UELN |
| **C-008** | MicrochipValidator | Valida formato de microchip específicamente | < 5ms | RF-009 | ISO 11784/11785 |
| **C-009** | UELNValidator | Valida formato de UELN específicamente | < 5ms | RF-010 | UELN Standard |
| **C-010** | SENASAValidator | Valida con SENASA API | < 2000ms | RF-005 | SENASA Res. 211/2019 |
| **C-011** | StudBookValidator | Valida con Stud Book API | < 2000ms | RF-005 | UELN Standard |
| **C-012** | FEIValidator | Valida con FEI API | < 2000ms | RF-005 | FEI Regulations |
| **C-013** | UniquenessChecker | Verifica unicidad de identificadores | < 20ms | RF-004 | — |
| **C-014** | DuplicateDetector | Detecta duplicados fuzzy con UMA-05 | < 500ms | RF-071 a RF-073 | — |
| **C-015** | LinkingManager | Gestiona vinculación de identificadores | < 100ms | RF-001 | — |
| **C-016** | VerifyingManager | Gestiona verificación con organismos | < 2000ms | RF-005 | SENASA, UELN, FEI |
| **C-017** | UpdatingManager | Gestiona actualización de datos | < 100ms | RF-020 a RF-024 | — |
| **C-018** | UnlinkingManager | Gestiona desvinculación segura | < 200ms | RF-025 a RF-030 | — |
| **C-019** | ReVerifyingManager | Gestiona re-verificación periódica | < 2000ms | RF-016 a RF-019 | SENASA, UELN, FEI |
| **C-020** | HistoryManager | Gestiona historial inmutable | < 50ms | RF-031 a RF-034 | ISO 27001 A.12 |
| **C-021** | PersistenceManager | Persiste datos en BD con ACID | < 80ms | RF-032 | — |
| **C-022** | EventPublisher | Emite eventos de dominio en Kafka | < 20ms | RF-035 a RF-044 | — |
| **C-023** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-045 a RF-051 | RFC 3126, RFC 3161 |
| **C-024** | StakeholderNotifier | Notifica a stakeholders | < 500ms | RF-052 a RF-057 | SENASA Res. 211/2019 |
| **C-025** | JustificationValidator | Valida justificación de desvinculación | < 10ms | RF-027 | — |
| **C-026** | VersionManager | Gestiona optimistic locking | < 10ms | RF-004 | — |

### 7.2. Descripción Detallada de Controls

#### **C-001: IdentifierManagementCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones CRUD sobre identificadores |
| **Dependencias** | C-002 a C-026, B-003 a B-012 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-021 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-073 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-071 (todos) |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations |

**Métodos públicos:**

```typescript
class IdentifierManagementCoordinator {
  async vincularIdentificador(equinoId: UUID, command: VincularIdentificadorCommand, actor: ActorContext): Promise<Result<IdentificadorResponse, Error>>;
  async verificarIdentificador(equinoId: UUID, identificadorId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async actualizarIdentificador(equinoId: UUID, identificadorId: UUID, command: ActualizarIdentificadorCommand, actor: ActorContext): Promise<Result<void, Error>>;
  async desvincularIdentificador(equinoId: UUID, identificadorId: UUID, justificacion: JustificacionDesvinculacion, actor: ActorContext): Promise<Result<void, Error>>;
  async solicitarReVerificacion(equinoId: UUID, identificadorId: UUID, tipo: TipoSolicitud, actor: ActorContext): Promise<Result<SolicitudReVerificacion, Error>>;
  async consultarHistorial(equinoId: UUID, filtros: FiltrosHistorial, actor: ActorContext): Promise<Result<HistorialIdentificadores[], Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateOwner(actorDID: DID, equinoId: UUID): Promise<Result<void, Error>>;
  private async validateEquino(equinoId: UUID): Promise<Result<Equino, Error>>;
  private async validateLegalHold(equino: Equino): Promise<Result<void, Error>>;
  private async validateFormat(tipo: TipoIdentificador, valor: string): Promise<Result<void, Error>>;
  private async checkUniqueness(tipo: TipoIdentificador, valor: string): Promise<Result<void, Error>>;
  private async detectDuplicates(tipo: TipoIdentificador, valor: string): Promise<Result<DeteccionDuplicadosResponse, Error>>;
  private async verifyWithOrganismos(identificador: Identificador): Promise<Result<void, Error>>;
  private async persistData(identificador: Identificador): Promise<Result<void, Error>>;
  private async publishEvents(identificador: Identificador): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async notifyStakeholders(identificador: Identificador): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateOwner() → HITO
4. validateEquino() → Database
5. validateLegalHold() → HITO/HOUSHI
6. validateFormat() → FormatValidator
7. checkUniqueness() → UniquenessChecker
8. detectDuplicates() → DuplicateDetector + UMA-05
9. verifyWithOrganismos() → SENASA/Stud Book/FEI
10. persistData() → PersistenceManager (ACID transaction)
11. publishEvents() → EventPublisher (Kafka)
12. sealEvents() → SealingManager (KIZUSHI)
13. notifyStakeholders() → StakeholderNotifier + NOTIFY + SENASA + Stud Book + FEI + OMOTE
```

---

#### **C-007: FormatValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar formato de identificadores según su tipo |
| **Dependencias** | MicrochipValidator, UELNValidator, SENASAValidator, StudBookValidator, FEIValidator |
| **Patrón** | Strategy Pattern |
| **RFs Relacionados** | RF-009 a RF-015 |
| **RNFs Relacionados** | RNF-031 |
| **Regulatory** | ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, FEI Regulations |

**Métodos públicos:**

```typescript
class FormatValidator {
  async validate(tipo: TipoIdentificador, valor: string): Promise<Result<void, Error>>;
  private async validateMicrochip(valor: string): Promise<Result<void, Error>>;
  private async validateUELN(valor: string): Promise<Result<void, Error>>;
  private async validateRegistroSENASA(valor: string): Promise<Result<void, Error>>;
  private async validateRegistroFEI(valor: string): Promise<Result<void, Error>>;
  private async validateRegistroStudBook(valor: string): Promise<Result<void, Error>>;
  private async validateNombreRegistrado(valor: string): Promise<Result<void, Error>>;
  private async validateTattoo(valor: string): Promise<Result<void, Error>>;
}
```

---

#### **C-014: DuplicateDetector**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Detector Control |
| **Responsabilidad** | Detectar duplicados fuzzy con integración UMA-05 |
| **Dependencias** | UMA-05 Interface, ML Service |
| **Patrón** | Integration + ML |
| **RFs Relacionados** | RF-071 a RF-073 |
| **RNFs Relacionados** | RNF-017 |

**Métodos públicos:**

```typescript
class DuplicateDetector {
  async detect(tipo: TipoIdentificador, valor: string): Promise<Result<DeteccionDuplicadosResponse, Error>>;
  private async queryUMA05(tipo: TipoIdentificador, valor: string): Promise<Result<UMA05Response, Error>>;
  private async calculateSimilarityScore(valor1: string, valor2: string): Promise<number>;
  private async flagForReview(identificador: Identificador, score: number): Promise<void>;
}
```

---

#### **C-018: UnlinkingManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar desvinculación segura con restricciones estrictas |
| **Dependencias** | JustificationValidator, VersionManager, HistoryManager, PersistenceManager |
| **Patrón** | Safe Unlinking Pattern |
| **RFs Relacionados** | RF-025 a RF-030 |
| **RNFs Relacionados** | RNF-032, RNF-040, RNF-041 |

**Métodos públicos:**

```typescript
class UnlinkingManager {
  async unlink(equino: Equino, identificadorId: UUID, justificacion: JustificacionDesvinculacion): Promise<Result<void, Error>>;
  private async validateSafeUnlink(equino: Equino, identificador: Identificador): Promise<Result<void, Error>>;
  private async validateJustification(justificacion: JustificacionDesvinculacion): Promise<Result<void, Error>>;
  private async performSoftDelete(identificador: Identificador): Promise<Result<void, Error>>;
  private async recordUnlinking(identificador: Identificador, justificacion: JustificacionDesvinculacion): Promise<Result<HistorialIdentificadores, Error>>;
}
```

---

#### **C-019: ReVerifyingManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar re-verificación periódica y on-demand |
| **Dependencias** | SENASAValidator, StudBookValidator, FEIValidator, Job Scheduler Interface |
| **Patrón** | Scheduler + Retry Pattern |
| **RFs Relacionados** | RF-016 a RF-019 |
| **RNFs Relacionados** | RNF-017, RNF-018 |
| **Regulatory** | SENASA Res. 211/2019, UELN Standard, FEI Regulations |

**Métodos públicos:**

```typescript
class ReVerifyingManager {
  async schedulePeriodicReVerification(): Promise<Result<void, Error>>;
  async executePeriodicReVerification(): Promise<Result<void, Error>>;
  async requestOnDemandReVerification(equinoId: UUID, identificadorId: UUID, actorDID: DID): Promise<Result<SolicitudReVerificacion, Error>>;
  async processReVerificationResult(identificadorId: UUID, resultado: ResultadoReVerificacion): Promise<Result<void, Error>>;
  private async verifyWithOrganismos(identificador: Identificador): Promise<Result<VerificacionResponse, Error>>;
  private async updateVerificationDate(identificador: Identificador): Promise<Result<void, Error>>;
  private async scheduleNextReVerification(identificador: Identificador): Promise<Result<AlertaReVerificacion, Error>>;
  private async handleFailure(identificador: Identificador, error: Error): Promise<Result<void, Error>>;
}
```

---

#### **C-020: HistoryManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar historial inmutable de cambios |
| **Dependencias** | PersistenceManager, KIZUSHI |
| **Patrón** | Append-Only Pattern |
| **RFs Relacionados** | RF-031 a RF-034 |
| **RNFs Relacionados** | RNF-034, RNF-068 |
| **Regulatory** | ISO 27001 A.12, SOC 2 Type II |

**Métodos públicos:**

```typescript
class HistoryManager {
  async recordChange(equinoId: UUID, identificadorId: UUID, tipoCambio: TipoCambioHistorial, datosAnteriores: JSONB, datosNuevos: JSONB, justificacion: string, actorDID: DID): Promise<Result<HistorialIdentificadores, Error>>;
  async queryHistory(equinoId: UUID, filtros: FiltrosHistorial): Promise<Result<HistorialIdentificadores[], Error>>;
  async exportHistory(equinoId: UUID, formato: 'JSON' | 'PDF'): Promise<Result<ExportedHistory, Error>>;
  private async ensureImmutability(historial: HistorialIdentificadores): Promise<Result<void, Error>>;
  private async signWithPQC(historial: HistorialIdentificadores): Promise<Result<FirmaHibrida, Error>>;
}
```

---

#### **C-025: JustificationValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar justificación de desvinculación (mín 50 caracteres) |
| **Dependencias** | — |
| **Patrón** | Validation Pattern |
| **RFs Relacionados** | RF-027 |
| **RNFs Relacionados** | RNF-041 |

**Métodos públicos:**

```typescript
class JustificationValidator {
  async validate(justificacion: JustificacionDesvinculacion): Promise<Result<void, Error>>;
  private validateLength(texto: string): Result<void, Error>;
  private validateContent(texto: string): Result<void, Error>;
  private validateActor(actorDID: DID): Result<void, Error>;
}
```

---

#### **C-026: VersionManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar optimistic locking con campo version |
| **Dependencias** | PersistenceManager |
| **Patrón** | Optimistic Locking Pattern |
| **RFs Relacionados** | RF-004 |
| **RNFs Relacionados** | RNF-040 |

**Métodos públicos:**

```typescript
class VersionManager {
  async incrementVersion(entity: Entity): Promise<Result<void, Error>>;
  async checkVersion(entity: Entity, dbVersion: number): Promise<Result<void, Error>>;
  private async handleConflict(entity: Entity, dbVersion: number): Promise<Result<void, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory |
|----|--------|------|----------------|------------------|------------|
| **E-001** | Equino | Aggregate Root | ✅ Sí | RF-001 a RF-073 | ISO 11784/11785, UELN, SENASA |
| **E-002** | Identificador | Entity | ❌ No | RF-001 a RF-030 | ISO 11784/11785, UELN |
| **E-003** | HistorialIdentificadores | Entity | ❌ No | RF-031 a RF-034 | ISO 27001 A.12, SOC 2 |
| **E-004** | OrganismoCertificador | Entity | ❌ No | RF-005, RF-016 a RF-019 | SENASA Res. 211/2019, UELN, FEI |
| **E-005** | AlertaReVerificacion | Entity | ❌ No | RF-016, RF-018 | — |
| **E-006** | SolicitudReVerificacion | Entity | ❌ No | RF-017 | — |

### 8.2. Descripción Detallada de Entities

#### **E-001: Equino (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones CRUD sobre identificadores |
| **Invariantes** | INV-UC04-001 a INV-UC04-022 |
| **Relaciones** | 0..* Identificador, 0..* HistorialIdentificadores, 0..* OrganismoCertificador, 0..* AlertaReVerificacion, 0..* SolicitudReVerificacion |
| **RFs Relacionados** | RF-001 a RF-073 |
| **RNFs Relacionados** | RNF-001 a RNF-071 |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 25 |

**Métodos públicos:**

```typescript
class Equino extends AggregateRoot<EquinoProps> {
  static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>;
  vincularIdentificador(command: VincularIdentificadorCommand): Result<Identificador, Error>;
  verificarIdentificador(id: UUID, organismo: Organismo): Result<void, Error>;
  actualizarIdentificador(id: UUID, command: ActualizarIdentificadorCommand): Result<void, Error>;
  desvincularIdentificador(id: UUID, justificacion: JustificacionDesvinculacion): Result<void, Error>;
  solicitarReVerificacion(id: UUID, tipo: TipoSolicitud): Result<SolicitudReVerificacion, Error>;
  procesarReVerificacion(id: UUID, resultado: ResultadoReVerificacion): Result<void, Error>;
  consultarHistorial(filtros: FiltrosHistorial): Result<HistorialIdentificadores[], Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-002: Identificador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un identificador único vinculado a un equino identificado |
| **Invariantes** | INV-ID-001 a INV-ID-008 |
| **Relaciones** | Pertenece a 1 Equino, tiene 1 TipoIdentificador, tiene 1 EstadoVerificacion, puede ser Microchip/UELN/RegistroSENASA/RegistroFEI/RegistroStudBook, certificado por 0..1 OrganismoCertificador, tiene 0..* HistorialIdentificadores, tiene 0..* AlertaReVerificacion, tiene 0..* SolicitudReVerificacion |
| **RFs Relacionados** | RF-001 a RF-030 |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019 |

**Métodos públicos:**

```typescript
class Identificador extends Entity<IdentificadorProps> {
  static crear(command: VincularIdentificadorCommand): Result<Identificador, Error>;
  verificar(organismo: Organismo): Result<void, Error>;
  actualizar(command: ActualizarIdentificadorCommand): Result<void, Error>;
  desvincular(justificacion: JustificacionDesvinculacion): Result<void, Error>;
  esVerificado(): boolean;
  estaPendiente(): boolean;
  haFallado(): boolean;
  requiereReVerificacion(): boolean;
}
```

---

#### **E-003: HistorialIdentificadores**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar el historial inmutable de todos los cambios de identificadores |
| **Invariantes** | INV-HIST-001 a INV-HIST-005 |
| **Relaciones** | Pertenece a 1 Equino, pertenece a 1 Identificador, firmado con 1 FirmaHibrida |
| **RFs Relacionados** | RF-031 a RF-034 |
| **Regulatory** | ISO 27001 A.12, SOC 2 Type II |

**Métodos públicos:**

```typescript
class HistorialIdentificadores extends Entity<HistorialIdentificadoresProps> {
  static crear(tipoCambio: TipoCambioHistorial, datosAnteriores: JSONB, datosNuevos: JSONB, justificacion: string, actorDID: DID): Result<HistorialIdentificadores, Error>;
  esInmutable(): boolean;
}
```

---

#### **E-004: OrganismoCertificador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un organismo externo que certifica identificadores |
| **Invariantes** | INV-ORG-001 a INV-ORG-004 |
| **Relaciones** | Certifica 0..* Identificadores |
| **RFs Relacionados** | RF-005, RF-016 a RF-019 |
| **Regulatory** | SENASA Res. 211/2019, UELN Standard, FEI Regulations |

**Métodos públicos:**

```typescript
class OrganismoCertificador extends Entity<OrganismoCertificadorProps> {
  static crear(nombre: string, tipo: OrganismoCertificadorEnum): Result<OrganismoCertificador, Error>;
  verificarIdentificador(valor: string): Promise<Result<VerificacionResponse, Error>>;
  estaDisponible(): boolean;
}
```

---

#### **E-005: AlertaReVerificacion**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una alerta programada para re-verificación automática |
| **Invariantes** | INV-ALERT-001 a INV-ALERT-004 |
| **Relaciones** | Pertenece a 1 Identificador, pertenece a 1 Equino |
| **RFs Relacionados** | RF-016, RF-018 |

**Métodos públicos:**

```typescript
class AlertaReVerificacion extends Entity<AlertaReVerificacionProps> {
  static crear(identificadorId: UUID, fechaProgramada: DateTime): Result<AlertaReVerificacion, Error>;
  ejecutar(): Result<void, Error>;
  reprogramar(nuevaFecha: DateTime): Result<void, Error>;
  cancelar(): Result<void, Error>;
}
```

---

#### **E-006: SolicitudReVerificacion**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una solicitud de re-verificación manual |
| **Invariantes** | INV-SOL-001 a INV-SOL-004 |
| **Relaciones** | Pertenece a 1 Identificador, pertenece a 1 Equino |
| **RFs Relacionados** | RF-017 |

**Métodos públicos:**

```typescript
class SolicitudReVerificacion extends Entity<SolicitudReVerificacionProps> {
  static crear(identificadorId: UUID, tipo: TipoSolicitudReVerificacionEnum, actorDID: DID): Result<SolicitudReVerificacion, Error>;
  procesar(resultado: ResultadoReVerificacion): Result<void, Error>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory |
|----|-------|------|------------|------------|------------|
| **A-001** | Coordinador de Santuario | Primario (Humano) | Alta (diaria) | 🔴 Crítica | — |
| **A-002** | Veterinario | Primario (Humano) | Media (semanal) | 🟠 Alta | — |
| **A-003** | Propietario Verificado | Primario (Humano) | Baja (eventual) | 🟡 Media | — |
| **A-004** | KIZUSHI | Secundario (Sistema) | Alta (por cambio) | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-005** | SHUGO IAM | Secundario (Sistema) | Alta (por request) | 🔴 Crítica | — |
| **A-006** | HITO | Secundario (Sistema) | Media (por validación) | 🟠 Alta | — |
| **A-007** | NOTIFY | Secundario (Sistema) | Media (por cambio) | 🟠 Alta | — |
| **A-008** | OMOTE | Secundario (Sistema) | Media (por cambio) | 🟡 Media | — |
| **A-009** | UMA-05 | Secundario (Sistema) | Alta (por vinculación) | 🟠 Alta | — |
| **A-010** | Job Scheduler | Secundario (Sistema) | Media (cada 12 meses) | 🟠 Alta | — |
| **A-011** | SENASA | Secundario (Sistema Externo) | Alta (por verificación) | 🔴 Crítica | SENASA Res. 211/2019 |
| **A-012** | Stud Books | Secundario (Sistema Externo) | Alta (por verificación) | 🟠 Alta | UELN Standard |
| **A-013** | FEI | Secundario (Sistema Externo) | Baja (por verificación) | 🟡 Media | FEI Regulations |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC04 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Coordinador → WebForm |
| **R2** | Boundary → Control | ✅ Cumplida | WebForm → IdentifierManagementCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | IdentifierManagementCoordinator → Identificador |
| **R4** | Control → Control | ✅ Cumplida | IdentifierManagementCoordinator → FormatValidator |
| **R5** | Entity → Entity | ✅ Cumplida | Identificador → HistorialIdentificadores |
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

```plantuml
@startuml BCE_Rules_Validation
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Validación de Reglas BCE — UC04 (疾風)

rectangle "✅ Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(Coordinador → WebForm)" as R1
    rectangle "R2: Boundary → Control\n(WebForm → IdentifierManagementCoordinator)" as R2
    rectangle "R3: Control → Entity\n(IdentifierManagementCoordinator → Identificador)" as R3
    rectangle "R4: Control → Control\n(IdentifierManagementCoordinator → FormatValidator)" as R4
    rectangle "R5: Entity → Entity\n(Identificador → HistorialIdentificadores)" as R5
}

rectangle "✅ Reglas No Violadas" as NO_VIOLATION {
    rectangle "R6: Actor → Control (prohibido)" as R6
    rectangle "R7: Actor → Entity (prohibido)" as R7
    rectangle "R8: Boundary → Boundary (prohibido)" as R8
    rectangle "R9: Boundary → Entity (prohibido)" as R9
    rectangle "R10: Entity → Control (prohibido)" as R10
    rectangle "R11: Entity → Boundary (prohibido)" as R11
}

note right of OK
  **5 reglas cumplidas:**
  Todas las conexiones
  permitidas están presentes
end note

note right of NO_VIOLATION
  **6 reglas no violadas:**
  Ninguna conexión prohibida
  existe en el diagrama
end note

@enduml
```

---

## 11. Matriz de Componentes vs. Requisitos

### 11.1. Cobertura de Requisitos Funcionales

| Componente | RFs Cubiertos | % Cobertura |
|------------|---------------|-------------|
| **WebForm (B-001)** | RF-001 a RF-073 | 100% |
| **API Endpoint (B-002)** | RF-001 a RF-073 | 100% |
| **IdentifierManagementCoordinator (C-001)** | RF-001 a RF-073 | 100% |
| **AuthenticationValidator (C-002)** | RF-029 | 1.4% |
| **AuthorizationValidator (C-003)** | RF-004 | 1.4% |
| **OwnerValidator (C-004)** | RF-005 | 1.4% |
| **EquinoValidator (C-005)** | RF-003 | 1.4% |
| **LegalHoldValidator (C-006)** | RF-009 | 1.4% |
| **FormatValidator (C-007)** | RF-009 a RF-015 | 9.6% |
| **MicrochipValidator (C-008)** | RF-009 | 1.4% |
| **UELNValidator (C-009)** | RF-010 | 1.4% |
| **SENASAValidator (C-010)** | RF-005, RF-016 | 2.7% |
| **StudBookValidator (C-011)** | RF-005, RF-016 | 2.7% |
| **FEIValidator (C-012)** | RF-005, RF-016 | 2.7% |
| **UniquenessChecker (C-013)** | RF-004 | 1.4% |
| **DuplicateDetector (C-014)** | RF-071 a RF-073 | 4.1% |
| **LinkingManager (C-015)** | RF-001 | 1.4% |
| **VerifyingManager (C-016)** | RF-005, RF-016 | 2.7% |
| **UpdatingManager (C-017)** | RF-020 a RF-024 | 6.8% |
| **UnlinkingManager (C-018)** | RF-025 a RF-030 | 8.2% |
| **ReVerifyingManager (C-019)** | RF-016 a RF-019 | 5.5% |
| **HistoryManager (C-020)** | RF-031 a RF-034 | 5.5% |
| **PersistenceManager (C-021)** | RF-032 | 1.4% |
| **EventPublisher (C-022)** | RF-035 a RF-044 | 13.7% |
| **SealingManager (C-023)** | RF-045 a RF-051 | 9.6% |
| **StakeholderNotifier (C-024)** | RF-052 a RF-057 | 8.2% |
| **JustificationValidator (C-025)** | RF-027 | 1.4% |
| **VersionManager (C-026)** | RF-004 | 1.4% |
| **Equino (E-001)** | RF-001 a RF-073 | 100% |
| **Identificador (E-002)** | RF-001 a RF-030 | 41.1% |
| **HistorialIdentificadores (E-003)** | RF-031 a RF-034 | 5.5% |
| **OrganismoCertificador (E-004)** | RF-005, RF-016 a RF-019 | 6.8% |
| **AlertaReVerificacion (E-005)** | RF-016, RF-018 | 2.7% |
| **SolicitudReVerificacion (E-006)** | RF-017 | 1.4% |

### 11.2. Cobertura de Requisitos No Funcionales

| Componente | RNFs Cubiertos | % Cobertura |
|------------|----------------|-------------|
| **WebForm (B-001)** | RNF-042 a RNF-051 | 14.1% |
| **API Endpoint (B-002)** | RNF-001 a RNF-029 | 40.8% |
| **IdentifierManagementCoordinator (C-001)** | RNF-001 a RNF-071 | 100% |
| **AuthenticationValidator (C-002)** | RNF-029 | 1.4% |
| **AuthorizationValidator (C-003)** | RNF-030 | 1.4% |
| **FormatValidator (C-007)** | RNF-031 | 1.4% |
| **SENASAValidator (C-010)** | RNF-017, RNF-018 | 2.8% |
| **DuplicateDetector (C-014)** | RNF-017 | 1.4% |
| **UnlinkingManager (C-018)** | RNF-032, RNF-040, RNF-041 | 4.2% |
| **ReVerifyingManager (C-019)** | RNF-017, RNF-018 | 2.8% |
| **HistoryManager (C-020)** | RNF-034, RNF-068 | 2.8% |
| **PersistenceManager (C-021)** | RNF-032 | 1.4% |
| **EventPublisher (C-022)** | RNF-018 | 1.4% |
| **SealingManager (C-023)** | RNF-067 | 1.4% |
| **StakeholderNotifier (C-024)** | RNF-019 | 1.4% |
| **JustificationValidator (C-025)** | RNF-041 | 1.4% |
| **VersionManager (C-026)** | RNF-040 | 1.4% |
| **Equino (E-001)** | RNF-001 a RNF-071 | 100% |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory |
|---------------------------------|----------------|------|------------|
| **Seleccionar equino identificado** | WebForm, API | Boundary | — |
| **Validar autenticación** | AuthenticationValidator | Control | — |
| **Validar permisos** | AuthorizationValidator | Control | — |
| **Validar propietario** | OwnerValidator | Control | — |
| **Validar equino existe y está Activo** | EquinoValidator | Control | — |
| **Validar Legal Hold resuelto** | LegalHoldValidator | Control | Ley 14.346 Art. 5 |
| **Seleccionar tipo de identificador** | WebForm | Boundary | — |
| **Ingresar valor del identificador** | WebForm | Boundary | — |
| **Validar formato según tipo** | FormatValidator, MicrochipValidator, UELNValidator | Control | ISO 11784/11785, UELN |
| **Verificar unicidad global** | UniquenessChecker | Control | — |
| **Detectar duplicados fuzzy** | DuplicateDetector | Control | — |
| **Verificar con SENASA** | SENASAValidator | Control | SENASA Res. 211/2019 |
| **Verificar con Stud Book** | StudBookValidator | Control | UELN Standard |
| **Verificar con FEI** | FEIValidator | Control | FEI Regulations |
| **Vincular identificador** | LinkingManager | Control | — |
| **Verificar identificador** | VerifyingManager | Control | SENASA, UELN, FEI |
| **Actualizar datos** | UpdatingManager | Control | — |
| **Desvincular identificador** | UnlinkingManager | Control | — |
| **Validar justificación** | JustificationValidator | Control | — |
| **Solicitar re-verificación** | ReVerifyingManager | Control | SENASA, UELN, FEI |
| **Ejecutar re-verificación periódica** | ReVerifyingManager + Job Scheduler | Control | SENASA, UELN, FEI |
| **Consultar historial** | HistoryManager | Control | ISO 27001 A.12 |
| **Persistir en BD** | PersistenceManager | Control | — |
| **Emitir eventos** | EventPublisher | Control | — |
| **Sellar con PQC + LTV** | SealingManager | Control | RFC 3126, RFC 3161 |
| **Notificar a stakeholders** | StakeholderNotifier | Control | SENASA Res. 211/2019 |
| **Actualizar perfil público** | StakeholderNotifier → OMOTE | Control + Boundary | — |
| **Incrementar versión** | VersionManager | Control | — |
| **Crear entrada en historial** | HistoryManager | Control | ISO 27001 A.12 |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 12 | 21.8% |
| **Control** | 35 | 63.6% |
| **Entity** | 8 | 14.5% |
| **TOTAL** | **55** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 12 | 21.8% |
| **CRUD (Create/Read/Update/Delete)** | 15 | 27.3% |
| **Persistencia** | 8 | 14.5% |
| **Notificación** | 6 | 10.9% |
| **Regulatoria** | 6 | 10.9% |
| **Criptográfica** | 3 | 5.5% |
| **Re-verificación** | 3 | 5.5% |
| **Versionado** | 2 | 3.6% |
| **Otras** | 0 | 0% |
| **TOTAL** | **55** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | WebForm, API |
| **ValidatingEquino** | EquinoValidator, Equino entity |
| **SelectingOperation** | WebForm, API |
| **ValidatingFormat** | FormatValidator, MicrochipValidator, UELNValidator, TipoIdentificador VO |
| **VerifyingUniqueness** | UniquenessChecker, Identificador entity |
| **FlaggedForReview** | DuplicateDetector, UMA-05 Interface |
| **VerifyingRegulatorily** | SENASAValidator, StudBookValidator, FEIValidator, SENASA/Stud Book/FEI Interfaces |
| **Linking** | LinkingManager, Identificador entity, HistorialIdentificadores entity, VersionManager |
| **Verifying** | VerifyingManager, Identificador entity, EstadoVerificacion VO |
| **VerificacionFallida** | VerifyingManager, Identificador entity, NOTIFY Interface |
| **Updating** | UpdatingManager, Identificador entity, HistorialIdentificadores entity, VersionManager |
| **Unlinking** | UnlinkingManager, JustificationValidator, Identificador entity, HistorialIdentificadores entity, VersionManager |
| **ReVerifying** | ReVerifyingManager, Identificador entity, AlertaReVerificacion entity, SolicitudReVerificacion entity |
| **ReVerificacionFallida** | ReVerifyingManager, Identificador entity, NOTIFY Interface |
| **QueryingHistory** | HistoryManager, HistorialIdentificadores entity |
| **EmittingEvents** | EventPublisher, Kafka, IdentificadorVinculado/Verificado/Actualizado/Desvinculado/ReVerificado events |
| **Sealing** | SealingManager, KIZUSHI Interface, FirmaHibrida VO |
| **Notifying** | StakeholderNotifier, NOTIFY Interface, SENASA Interface, StudBook Interface, FEI Interface, OMOTE Interface |
| **Completed** | API, NOTIFY Interface, KIZUSHI Interface |
| **Failed** | API, KIZUSHI Interface |
| **EventPending** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 18 (proceso) + 6 (identificador) = 24 |
| **Estados cubiertos por componentes** | 24 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 3 (VerifyingRegulatorily, SENASAValidator, StudBookValidator, FEIValidator) |
| **Estados de re-verificación** | 2 (ReVerifying, ReVerificacionFallida) |
| **Estados CRUD** | 4 (Linking, Updating, Unlinking, QueryingHistory) |
| **Estados con múltiples componentes** | 15 |
| **Estados con un solo componente** | 3 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Vinculación Exitosa con Microchip y UELN

```
Coordinador → WebForm: Selecciona equino identificado
WebForm → API: POST /v1/equinos/{id}/identificadores
API → IdentifierManagementCoordinator: vincularIdentificador(command)

IdentifierManagementCoordinator → AuthenticationValidator: validateToken(token)
AuthenticationValidator → SHUGO Interface: introspectToken(token)
SHUGO Interface → SHUGO IAM: OIDC introspection
SHUGO IAM → AuthenticationValidator: Claims válidos
AuthenticationValidator → IdentifierManagementCoordinator: Token válido

IdentifierManagementCoordinator → AuthorizationValidator: checkPermission(claims)
AuthorizationValidator → SHUGO Interface: evaluatePolicies(claims)
SHUGO Interface → SHUGO IAM: OPA/Rego evaluation
SHUGO IAM → AuthorizationValidator: Allow decision
AuthorizationValidator → IdentifierManagementCoordinator: Permisos OK

IdentifierManagementCoordinator → OwnerValidator: validateOwner(actorDID, equinoId)
OwnerValidator → HITO Interface: validateOwner(actorDID)
HITO Interface → HITO: REST call
HITO → OwnerValidator: Owner válido
OwnerValidator → IdentifierManagementCoordinator: Propietario OK

IdentifierManagementCoordinator → EquinoValidator: validateEquino(equinoId)
EquinoValidator → Equino: findById(equinoId)
Equino → EquinoValidator: Equino encontrado
EquinoValidator → Equino: validateEstadoVital(Activo)
Equino → EquinoValidator: Estado es Activo
EquinoValidator → IdentifierManagementCoordinator: Equino válido

IdentifierManagementCoordinator → LegalHoldValidator: validateLegalHold(equino)
LegalHoldValidator → HITO Interface: validateLegalHold(equinoId)
HITO Interface → HITO: REST call
HITO → LegalHoldValidator: Legal Hold resuelto
LegalHoldValidator → IdentifierManagementCoordinator: Legal Hold OK

IdentifierManagementCoordinator → FormatValidator: validateFormat(tipo, valor)
FormatValidator → MicrochipValidator: validate(microchip)
MicrochipValidator → MicrochipValidator: validateFormat(ISO 11784/11785)
MicrochipValidator → MicrochipValidator: validateChecksumLuhn()
MicrochipValidator → FormatValidator: Microchip válido
FormatValidator → UELNValidator: validate(ueln)
UELNValidator → UELNValidator: validateFormat(15 chars)
UELNValidator → FormatValidator: UELN válido
FormatValidator → IdentifierManagementCoordinator: Formato OK

IdentifierManagementCoordinator → UniquenessChecker: checkUniqueness(tipo, valor)
UniquenessChecker → Identificador: findByTipoYValor(tipo, valor)
Identificador → UniquenessChecker: Sin duplicados
UniquenessChecker → IdentifierManagementCoordinator: Sin duplicados

IdentifierManagementCoordinator → DuplicateDetector: detectDuplicates(tipo, valor)
DuplicateDetector → UMA-05 Interface: queryUMA05(tipo, valor)
UMA-05 Interface → UMA-05: Event call
UMA-05 → DuplicateDetector: Sin duplicados fuzzy
DuplicateDetector → IdentifierManagementCoordinator: Sin duplicados

IdentifierManagementCoordinator → SENASAValidator: validateMicrochip(microchip)
SENASAValidator → SENASA Interface: POST /v1/microchips/verificar
SENASA Interface → SENASA: REST call
SENASA → SENASAValidator: Microchip válido

IdentifierManagementCoordinator → StudBookValidator: validateUELN(ueln)
StudBookValidator → StudBook Interface: GET /v1/ueln/{ueln}
StudBook Interface → StudBook: REST call
StudBook → StudBookValidator: UELN válido

IdentifierManagementCoordinator → LinkingManager: linkIdentifier(equino, command)
LinkingManager → Identificador: crear(command)
Identificador → LinkingManager: Identificador creado
LinkingManager → HistorialIdentificadores: crear(Vinculacion, null, datosNuevos, null)
HistorialIdentificadores → LinkingManager: Historial creado
LinkingManager → VersionManager: incrementVersion(equino)
VersionManager → Equino: version += 1
Equino → VersionManager: Versión incrementada
LinkingManager → IdentifierManagementCoordinator: Identificador vinculado

IdentifierManagementCoordinator → PersistenceManager: persistData(equino, identificador)
PersistenceManager → Equino: update()
Equino → PersistenceManager: Equino actualizado
PersistenceManager → Identificador: create()
Identificador → PersistenceManager: Identificador creado
PersistenceManager → HistorialIdentificadores: create()
HistorialIdentificadores → PersistenceManager: Historial creado
PersistenceManager → IdentifierManagementCoordinator: Datos persistidos

IdentifierManagementCoordinator → EventPublisher: publishEvents(identificador)
EventPublisher → Kafka: publish(IdentificadorVinculado)
Kafka → EventPublisher: Ack
EventPublisher → Kafka: publish(IdentificadorVerificado)
Kafka → EventPublisher: Ack
EventPublisher → IdentifierManagementCoordinator: Eventos publicados

IdentifierManagementCoordinator → SealingManager: sealEvents(events)
SealingManager → SealingManager: calculateSHA512(event)
SealingManager → SealingManager: signWithEd25519(hash)
SealingManager → SealingManager: signWithMLDSA65(hash)
SealingManager → KIZUSHI Interface: getTimestamp(hash)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → SealingManager: Timestamp
SealingManager → SealingManager: createLTVAarchive(hash, signatures, timestamp)
SealingManager → KIZUSHI Interface: storeInWORM(archive)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → SealingManager: ltv_archive_ref
SealingManager → IdentifierManagementCoordinator: Eventos sellados

IdentifierManagementCoordinator → StakeholderNotifier: notifyStakeholders(identificador)
StakeholderNotifier → NOTIFY Interface: notifyOwner(identificador)
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → StakeholderNotifier: Ack
StakeholderNotifier → NOTIFY Interface: notifyCoordinator(identificador)
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → StakeholderNotifier: Ack
StakeholderNotifier → SENASA Interface: notifyVinculacion(identificador, microchip)
SENASA Interface → SENASA: REST call
SENASA → StakeholderNotifier: Confirmación
StakeholderNotifier → StudBook Interface: notifyVinculacion(identificador, ueln)
StudBook Interface → StudBook: REST call
StudBook → StakeholderNotifier: Confirmación
StakeholderNotifier → OMOTE Interface: updatePublicProfile(identificador)
OMOTE Interface → OMOTE: REST call
OMOTE → StakeholderNotifier: Perfil actualizado
StakeholderNotifier → IdentifierManagementCoordinator: Stakeholders notificados

IdentifierManagementCoordinator → API: return IdentificadorResponse
API → WebForm: HTTP 201 Created + response
WebForm → Coordinador: Muestra confirmación con identificador vinculado
```

**Duración total estimada:** ~1500ms (p50), ~2500ms (p95)

---

### 14.2. Flujo 2: Re-verificación Periódica Automática

```
Job Scheduler → Scheduler Interface: Trigger re-verificación (cada 12 meses)
Scheduler Interface → ReVerifyingManager: executePeriodicReVerification()

ReVerifyingManager → Identificador: findAllConReVerificacionVencida()
Identificador → ReVerifyingManager: 50 identificadores encontrados

loop Para cada identificador (1..50)
    ReVerifyingManager → SENASAValidator: validateMicrochip(microchip)
    SENASAValidator → SENASA Interface: POST /v1/microchips/verificar
    SENASA Interface → SENASA: REST call
    
    alt [SENASA disponible]
        SENASA → SENASAValidator: Microchip válido
        ReVerifyingManager → Identificador: updateFechaVerificacion()
        Identificador → ReVerifyingManager: Fecha actualizada
        ReVerifyingManager → Identificador: updateFechaProximaReVerificacion(+12 meses)
        Identificador → ReVerifyingManager: Próxima re-verificación programada
        ReVerifyingManager → EventPublisher: publish(IdentificadorReVerificado)
        EventPublisher → Kafka: publish event
    else [SENASA no disponible]
        SENASA → SENASAValidator: Timeout
        ReVerifyingManager → Identificador: markAsPendingReVerification()
        Identificador → ReVerifyingManager: Estado actualizado
        ReVerifyingManager → AlertaReVerificacion: create(fechaProgramada: +24h)
        AlertaReVerificacion → ReVerifyingManager: Alerta creada
        ReVerifyingManager → NOTIFY Interface: notifyCoordinator(identificador)
        NOTIFY Interface → NOTIFY: Kafka message
    end
end

ReVerifyingManager → IdentifierManagementCoordinator: Re-verificación completada
```

**Duración total estimada:** ~5000ms (p50), ~10000ms (p95)

---

### 14.3. Flujo 3: Desvinculación Segura

```
Coordinador → WebForm: Solicita desvinculación de identificador
WebForm → API: DELETE /v1/equinos/{id}/identificadores/{id}
API → IdentifierManagementCoordinator: desvincularIdentificador(equinoId, identificadorId, justificacion)

IdentifierManagementCoordinator → AuthenticationValidator: validateToken(token)
IdentifierManagementCoordinator → AuthorizationValidator: checkPermission(claims)
IdentifierManagementCoordinator → OwnerValidator: validateOwner(actorDID, equinoId)
IdentifierManagementCoordinator → EquinoValidator: validateEquino(equinoId)
IdentifierManagementCoordinator → LegalHoldValidator: validateLegalHold(equino)

IdentifierManagementCoordinator → UnlinkingManager: unlink(equino, identificadorId, justificacion)
UnlinkingManager → Identificador: findById(identificadorId)
Identificador → UnlinkingManager: Identificador encontrado

UnlinkingManager → UnlinkingManager: validateSafeUnlink(equino, identificador)
alt [Es el único ID verificado]
    UnlinkingManager → IdentifierManagementCoordinator: UnsafeUnlinkError
    IdentifierManagementCoordinator → API: return HTTP 422 UNSAFE_UNLINK
    API → WebForm: HTTP 422 + error details
    WebForm → Coordinador: Muestra error "No se puede desvincular el único identificador verificado"
else [No es el único ID verificado]
    UnlinkingManager → JustificationValidator: validate(justificacion)
    alt [Justificación < 50 chars]
        JustificationValidator → UnlinkingManager: JustificacionInsuficienteError
        UnlinkingManager → IdentifierManagementCoordinator: JustificacionInsuficienteError
        IdentifierManagementCoordinator → API: return HTTP 400 JUSTIFICACION_INSUFICIENTE
        API → WebForm: HTTP 400 + error details
        WebForm → Coordinador: Muestra error "La justificación debe tener al menos 50 caracteres"
    else [Justificación OK]
        UnlinkingManager → Identificador: desvincular(justificacion)
        Identificador → Identificador: deletedAt = NOW(), activo = false, estadoVerificacion = Desvinculado
        Identificador → UnlinkingManager: Identificador desvinculado
        
        UnlinkingManager → HistorialIdentificadores: crear(Desvinculacion, datosAnteriores, datosNuevos, justificacion)
        HistorialIdentificadores → UnlinkingManager: Historial creado
        
        UnlinkingManager → VersionManager: incrementVersion(equino)
        VersionManager → Equino: version += 1
        Equino → VersionManager: Versión incrementada
        
        UnlinkingManager → IdentifierManagementCoordinator: Identificador desvinculado
    end
end

IdentifierManagementCoordinator → PersistenceManager: persistData(equino, identificador)
PersistenceManager → Equino: update()
PersistenceManager → Identificador: softDelete()
PersistenceManager → HistorialIdentificadores: create()
PersistenceManager → IdentifierManagementCoordinator: Datos persistidos

IdentifierManagementCoordinator → EventPublisher: publishEvents(identificador)
EventPublisher → Kafka: publish(IdentificadorDesvinculado)

IdentifierManagementCoordinator → SealingManager: sealEvents(events)
SealingManager → KIZUSHI Interface: sealWithPQC(event)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → SealingManager: ltv_archive_ref

IdentifierManagementCoordinator → StakeholderNotifier: notifyStakeholders(identificador)
StakeholderNotifier → SENASA Interface: notifyDesvinculacion(identificador)
StakeholderNotifier → StudBook Interface: notifyDesvinculacion(identificador)
StakeholderNotifier → OMOTE Interface: updatePublicProfile(identificador)

IdentifierManagementCoordinator → API: return HTTP 200 OK
API → WebForm: HTTP 200 + response
WebForm → Coordinador: Muestra confirmación con identificador desvinculado
```

**Duración total estimada:** ~1600ms (p50), ~2600ms (p95)

---

### 14.4. Flujo 4: Fallback Regulatorio Graceful (SENASA Caído)

```
Coordinador → WebForm: Vincula nuevo microchip
WebForm → API: POST /v1/equinos/{id}/identificadores
API → IdentifierManagementCoordinator: vincularIdentificador(command)

... (validaciones previas exitosas) ...

IdentifierManagementCoordinator → SENASAValidator: validateMicrochip(microchip)
SENASAValidator → SENASA Interface: POST /v1/microchips/verificar
SENASA Interface → SENASA: REST call
SENASA → SENASA Interface: Timeout > 2000ms
SENASA Interface → SENASAValidator: SENASA no disponible

SENASAValidator → SENASAValidator: activateCircuitBreaker(SENASA)
SENASAValidator → SENASAValidator: handleFallback(microchip)
SENASAValidator → IdentifierManagementCoordinator: Result.ok({ valido: true, verificado: false, pendiente: true })

IdentifierManagementCoordinator → LinkingManager: linkIdentifier(equino, command)
LinkingManager → Identificador: crear(command)
Identificador → Identificador: estadoVerificacion = Pendiente
Identificador → LinkingManager: Identificador creado con flag pending_verification

LinkingManager → AlertaReVerificacion: create(fechaProgramada: +24h)
AlertaReVerificacion → LinkingManager: Alerta creada para re-verificación automática

... (continúa flujo normal con flag pending_verification) ...

IdentifierManagementCoordinator → API: return HTTP 201 Created
API → WebForm: HTTP 201 + response (con advertencia de verificación pendiente)
WebForm → Coordinador: Muestra confirmación con identificador vinculado + advertencia
```

**Duración total estimada:** ~2200ms (p50), ~3700ms (p95)

---

### 14.5. Flujo 5: Actualización de Datos con Versionado

```
Propietario → WebForm: Solicita actualización de datos de identificador
WebForm → API: PATCH /v1/equinos/{id}/identificadores/{id}
API → IdentifierManagementCoordinator: actualizarIdentificador(equinoId, identificadorId, command)

IdentifierManagementCoordinator → AuthenticationValidator: validateToken(token)
IdentifierManagementCoordinator → AuthorizationValidator: checkPermission(claims)
IdentifierManagementCoordinator → OwnerValidator: validateOwner(actorDID, equinoId)
IdentifierManagementCoordinator → EquinoValidator: validateEquino(equinoId)
IdentifierManagementCoordinator → LegalHoldValidator: validateLegalHold(equino)

IdentifierManagementCoordinator → UpdatingManager: update(equino, identificadorId, command)
UpdatingManager → Identificador: findById(identificadorId)
Identificador → UpdatingManager: Identificador encontrado

UpdatingManager → UpdatingManager: validateCamposPermitidos(command)
alt [Campos no permitidos]
    UpdatingManager → IdentifierManagementCoordinator: CamposNoPermitidosError
    IdentifierManagementCoordinator → API: return HTTP 400 CAMPOS_NO_PERMITIDOS
    API → WebForm: HTTP 400 + error details
    WebForm → Propietario: Muestra error "Campos no permitidos para actualización"
else [Campos permitidos]
    UpdatingManager → UpdatingManager: solicitarJustificacion()
    UpdatingManager → JustificationValidator: validate(justificacion)
    alt [Justificación < 50 chars]
        JustificationValidator → UpdatingManager: JustificacionInsuficienteError
        UpdatingManager → IdentifierManagementCoordinator: JustificacionInsuficienteError
        IdentifierManagementCoordinator → API: return HTTP 400 JUSTIFICACION_INSUFICIENTE
        API → WebForm: HTTP 400 + error details
        WebForm → Propietario: Muestra error "La justificación debe tener al menos 50 caracteres"
    else [Justificación OK]
        UpdatingManager → Identificador: actualizar(command)
        Identificador → UpdatingManager: Identificador actualizado
        
        UpdatingManager → HistorialIdentificadores: crear(Actualizacion, datosAnteriores, datosNuevos, justificacion)
        HistorialIdentificadores → UpdatingManager: Historial creado
        
        UpdatingManager → VersionManager: incrementVersion(identificador)
        VersionManager → Identificador: version += 1
        Identificador → VersionManager: Versión incrementada
        
        UpdatingManager → IdentifierManagementCoordinator: Identificador actualizado
    end
end

IdentifierManagementCoordinator → PersistenceManager: persistData(equino, identificador)
PersistenceManager → Equino: update()
PersistenceManager → Identificador: update()
PersistenceManager → HistorialIdentificadores: create()
PersistenceManager → IdentifierManagementCoordinator: Datos persistidos

IdentifierManagementCoordinator → EventPublisher: publishEvents(identificador)
EventPublisher → Kafka: publish(IdentificadorActualizado)

IdentifierManagementCoordinator → SealingManager: sealEvents(events)
SealingManager → KIZUSHI Interface: sealWithPQC(event)

IdentifierManagementCoordinator → StakeholderNotifier: notifyStakeholders(identificador)
StakeholderNotifier → OMOTE Interface: updatePublicProfile(identificador)

IdentifierManagementCoordinator → API: return HTTP 200 OK
API → WebForm: HTTP 200 + response
WebForm → Propietario: Muestra confirmación con identificador actualizado
```

**Duración total estimada:** ~1400ms (p50), ~2400ms (p95)

---

### 14.6. Flujo 6: Consulta de Historial con Filtros

```
Coordinador → WebForm: Solicita consulta de historial
WebForm → API: GET /v1/equinos/{id}/identificadores/historial?filtros=...
API → IdentifierManagementCoordinator: consultarHistorial(equinoId, filtros)

IdentifierManagementCoordinator → AuthenticationValidator: validateToken(token)
IdentifierManagementCoordinator → AuthorizationValidator: checkPermission(claims)
IdentifierManagementCoordinator → OwnerValidator: validateOwner(actorDID, equinoId)
IdentifierManagementCoordinator → EquinoValidator: validateEquino(equinoId)

IdentifierManagementCoordinator → HistoryManager: queryHistory(equinoId, filtros)
HistoryManager → HistorialIdentificadores: findByEquinoIdAndFilters(equinoId, filtros)
HistorialIdentificadores → HistoryManager: Historial encontrado

alt [Formato = JSON]
    HistoryManager → HistoryManager: formatAsJSON(historial)
    HistoryManager → IdentifierManagementCoordinator: Historial formateado en JSON
else [Formato = PDF]
    HistoryManager → HistoryManager: formatAsPDF(historial)
    HistoryManager → IdentifierManagementCoordinator: Historial formateado en PDF
end

IdentifierManagementCoordinator → API: return HistorialResponse
API → WebForm: HTTP 200 OK + response
WebForm → Coordinador: Muestra historial de cambios
```

**Duración total estimada:** ~500ms (p50), ~1000ms (p95)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Componente

| Componente | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|------------|----------------------|----------------------------|
| **WebForm (B-001)** | Input validation, CSRF tokens, HTTPS | XSS, CSRF |
| **API Endpoint (B-002)** | Rate limiting, WAF, JWT validation, PQC signatures | DoS, spoofing, tampering |
| **AuthenticationValidator (C-002)** | Token validation, MFA check | Spoofing |
| **AuthorizationValidator (C-003)** | RBAC + ABAC + ReBAC, SoD check | Elevation of privilege |
| **FormatValidator (C-007)** | Input sanitization, format validation | Injection, tampering |
| **UniquenessChecker (C-013)** | Database constraints | Tampering |
| **DuplicateDetector (C-014)** | ML validation, threshold check | Tampering |
| **SENASAValidator (C-010)** | Circuit breakers, mTLS, payload signing | Spoofing, DoS |
| **StudBookValidator (C-011)** | Circuit breakers, mTLS, payload signing | Spoofing, DoS |
| **FEIValidator (C-012)** | Circuit breakers, mTLS, payload signing | Spoofing, DoS |
| **UnlinkingManager (C-018)** | Safe unlinking validation, justification check | Tampering, repudiation |
| **JustificationValidator (C-025)** | Length validation, content validation | Tampering |
| **VersionManager (C-026)** | Optimistic locking, version check | Tampering |
| **HistoryManager (C-020)** | Append-only enforcement, PQC signatures | Tampering, repudiation |
| **PersistenceManager (C-021)** | ACID transactions, encryption at rest | Tampering |
| **EventPublisher (C-022)** | Idempotency keys, at-least-once delivery | Repudiation |
| **SealingManager (C-023)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **StakeholderNotifier (C-024)** | Notification encryption, access control | Information disclosure |
| **Equino (E-001)** | Invariantes de dominio, versionado | Tampering |
| **Identificador (E-002)** | Invariantes de dominio, soft delete | Tampering |
| **HistorialIdentificadores (E-003)** | Append-only triggers, PQC signatures | Tampering, repudiation |

### 15.2. Privacidad por Componente

| Componente | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|------------|------------------|----------------------|------------------------|
| **WebForm (B-001)** | Datos del identificador, actor | 🟡 Confidencial | Input validation, encryption in transit |
| **API Endpoint (B-002)** | Todos los datos del request | 🟠 Restringido | PII masking in logs, encryption |
| **FormatValidator (C-007)** | Valor del identificador | 🟠 Restringido | Hash in logs, minimal disclosure |
| **SENASAValidator (C-010)** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **StudBookValidator (C-011)** | UELN | 🟢 Público | Public data, no special controls |
| **FEIValidator (C-012)** | Registro FEI | 🟢 Público | Public data, no special controls |
| **UnlinkingManager (C-018)** | Justificación de desvinculación | 🔴 Crítico | PII encryption, access control |
| **JustificationValidator (C-025)** | Justificación de desvinculación | 🔴 Crítico | PII encryption, access control |
| **HistoryManager (C-020)** | Historial de cambios | 🟡 Confidencial | Access control, audit trail |
| **PersistenceManager (C-021)** | Todos los datos del identificador | 🟠 Restringido | Encryption at rest, access control |
| **EventPublisher (C-022)** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **SealingManager (C-023)** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **StakeholderNotifier (C-024)** | Notificaciones | 🟡 Confidencial | Encryption, minimal disclosure |
| **Identificador (E-002)** | Todos los datos del identificador | 🟠 Restringido | Encryption at rest, access control |
| **HistorialIdentificadores (E-003)** | Historial de cambios | 🟡 Confidencial | Access control, audit trail |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Componentes Afectados |
|---------|----------------|----------------------|
| **Autenticación** | OAuth 2.0 + MFA | B-001, B-002, C-002 |
| **Autorización** | RBAC + ABAC + ReBAC | C-003 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | E-001 a E-006 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | C-023, E-003 |
| **Audit trail** | KIZUSHI WORM | C-023, B-004 |
| **Rate limiting** | Per tenant + endpoint | B-002 |
| **Input validation** | JSON Schema + custom | C-007 |
| **Output sanitization** | PII masking | C-024, B-007 |
| **Secret management** | KMS + HSM | C-023 |
| **Mass assignment prevention** | DTOs estrictos | B-002 |
| **BOLA prevention** | RLS + tenant validation | E-001 a E-006 |
| **Optimistic locking** | Version field | C-026, E-002 |
| **Append-only enforcement** | Triggers en BD | C-020, E-003 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA | C-008, C-009, C-010, C-011, C-012 |

---

## 16. Consideraciones de Performance

### 16.1. Latencia por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **WebForm (B-001)** | 100ms | 200ms | 300ms | < 200ms render |
| **API Endpoint (B-002)** | 50ms | 100ms | 200ms | < 200ms |
| **SHUGO Interface (B-003)** | 5ms | 10ms | 20ms | < 50ms |
| **KIZUSHI Interface (B-004)** | 100ms | 180ms | 200ms | < 200ms |
| **HITO Interface (B-005)** | 50ms | 90ms | 100ms | < 100ms |
| **NOTIFY Interface (B-006)** | 200ms | 400ms | 500ms | < 500ms async |
| **OMOTE Interface (B-007)** | 200ms | 400ms | 500ms | < 500ms |
| **UMA-05 Interface (B-008)** | 250ms | 450ms | 500ms | < 500ms |
| **SENASA Interface (B-009)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **StudBook Interface (B-010)** | 1200ms | 1800ms | 2000ms | < 2000ms |
| **FEI Interface (B-011)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **Job Scheduler Interface (B-012)** | 100ms | 180ms | 200ms | < 200ms |
| **IdentifierManagementCoordinator (C-001)** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **AuthenticationValidator (C-002)** | 5ms | 10ms | 20ms | < 50ms |
| **AuthorizationValidator (C-003)** | 20ms | 40ms | 50ms | < 50ms |
| **OwnerValidator (C-004)** | 50ms | 90ms | 100ms | < 100ms |
| **EquinoValidator (C-005)** | 20ms | 25ms | 30ms | < 30ms |
| **LegalHoldValidator (C-006)** | 50ms | 90ms | 100ms | < 100ms |
| **FormatValidator (C-007)** | 5ms | 8ms | 10ms | < 10ms |
| **MicrochipValidator (C-008)** | 2ms | 4ms | 5ms | < 5ms |
| **UELNValidator (C-009)** | 2ms | 4ms | 5ms | < 5ms |
| **SENASAValidator (C-010)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **StudBookValidator (C-011)** | 1200ms | 1800ms | 2000ms | < 2000ms |
| **FEIValidator (C-012)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **UniquenessChecker (C-013)** | 10ms | 18ms | 20ms | < 20ms |
| **DuplicateDetector (C-014)** | 250ms | 450ms | 500ms | < 500ms |
| **LinkingManager (C-015)** | 50ms | 90ms | 100ms | < 100ms |
| **VerifyingManager (C-016)** | 1500ms | 1800ms | 2000ms | < 2000ms |
| **UpdatingManager (C-017)** | 50ms | 90ms | 100ms | < 100ms |
| **UnlinkingManager (C-018)** | 150ms | 180ms | 200ms | < 200ms |
| **ReVerifyingManager (C-019)** | 1500ms | 1800ms | 2000ms | < 2000ms |
| **HistoryManager (C-020)** | 50ms | 90ms | 100ms | < 100ms |
| **PersistenceManager (C-021)** | 60ms | 75ms | 80ms | < 80ms |
| **EventPublisher (C-022)** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager (C-023)** | 300ms | 450ms | 500ms | < 500ms |
| **StakeholderNotifier (C-024)** | 300ms | 450ms | 500ms | < 500ms |
| **JustificationValidator (C-025)** | 5ms | 8ms | 10ms | < 10ms |
| **VersionManager (C-026)** | 5ms | 8ms | 10ms | < 10ms |

### 16.2. Bottlenecks Identificados

| Bottleneck | Componente | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Validación SENASA** | C-010 | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Validación Stud Book** | C-011 | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Validación FEI** | C-012 | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Detección de duplicados fuzzy** | C-014 | ML processing | Async + caching | ML Engineer |
| **Sellado PQC** | C-023 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | C-024 | APIs externas lentas | Async + retry | Integration Lead |
| **Transacción ACID compleja** | C-021 | Múltiples operaciones | Batch inserts + optimistic locking | DBA Lead |
| **Re-verificación periódica** | C-019 | Job scheduler | Distributed scheduler | SRE Lead |

### 16.3. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de autenticación** | C-002 | -80% latencia | SHUGO token cache |
| **Cache de propietario** | C-004 | -90% latencia | HITO cache |
| **Validaciones regulatorias en paralelo** | C-010, C-011, C-012 | -50% latencia | Fork SENASA + Stud Book + FEI |
| **Cache de validación regulatoria** | C-010, C-011, C-012 | -80% latencia | Redis cache (24h TTL) |
| **Batch inserts** | C-021 | -40% latencia | Múltiples INSERTs en una query |
| **Emisión asíncrona** | C-022 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | C-023 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | C-024 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | C-010, C-011, C-012 | Previene cascading failures | Resilience4j |
| **Re-verificación en batch** | C-019 | -60% latencia | Process multiple identifiers in batch |

---

## 17. Consideraciones Regulatorias y de Compliance

### 17.1. Componentes Regulatorios

| Componente | Regulación | Requisito | Implementación |
|------------|-----------|-----------|----------------|
| **FormatValidator (C-007)** | ISO 11784/11785, UELN Standard | Formato de identificadores | Validadores específicos por tipo |
| **MicrochipValidator (C-008)** | ISO 11784/11785 | Formato de microchip | 15 dígitos + checksum Luhn |
| **UELNValidator (C-009)** | UELN Standard | Formato de UELN | 15 chars [País 3][Raza 3][Serial 9] |
| **SENASAValidator (C-010)** | SENASA Res. 211/2019 | Validación oficial de microchip | SENASA API integration |
| **StudBookValidator (C-011)** | UELN Standard | Validación oficial de UELN | Stud Book API integration |
| **FEIValidator (C-012)** | FEI Regulations | Validación oficial de registro FEI | FEI API integration |
| **HistoryManager (C-020)** | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers |
| **SealingManager (C-023)** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |
| **StakeholderNotifier (C-024)** | SENASA Res. 211/2019 | Notificación de cambios | SENASA/Stud Book/FEI API calls |

### 17.2. Compliance Checklist

| Requisito | Componente | Verificación |
|-----------|-----------|--------------|
| **ISO 11784/11785: Microchip válido** | MicrochipValidator (C-008) | Unit test |
| **UELN Standard: UELN válido** | UELNValidator (C-009) | Unit test |
| **SENASA Res. 211/2019: Validación oficial** | SENASAValidator (C-010) | Integration test |
| **FEI Regulations: Validación oficial** | FEIValidator (C-012) | Integration test |
| **Trazabilidad completa** | HistoryManager (C-020) | Audit trail verification |
| **GDPR Art. 25: Privacy by design** | Todos los componentes | Privacy audit |
| **GDPR Art. 30: ROPA** | HistoryManager (C-020), SealingManager (C-023) | Compliance audit |
| **GDPR Art. 32: Seguridad** | SealingManager (C-023), PersistenceManager (C-021) | Security audit |
| **RFC 3126: Long-Term Validation** | SealingManager (C-023) | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager (C-023) | Crypto audit |
| **W3C DID Core: Identidad descentralizada** | EventPublisher (C-022) | W3C compliance |
| **ISO 27001: Gestión de seguridad** | Todos los componentes | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos los componentes | External audit |
| **Ley 14.346: Bienestar animal** | HistoryManager (C-020) | Legal audit |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Componente BCE | Origen |
|----------------|--------|
| **Boundaries** | `02_Use_Case_Diagram.md` (actores), `06_API_Contract_OpenAPI.md` (endpoints) |
| **Controls** | `03_Activity_Diagram.md` (actividades), `01_Requirements_Specification.md` (requisitos) |
| **Entities** | `04_Initial_Domain_Model.md` (entidades y VOs) |
| **Actors** | `02_Use_Case_Diagram.md` (catálogo de actores) |

### 18.2. Trazabilidad hacia Adelante

| Componente BCE | Destino |
|----------------|---------|
| **Boundaries** | `07_Sequence_Diagram.md` (interacciones), `12_UX_Flows_and_Wireframes.md` (UI) |
| **Controls** | `07_Sequence_Diagram.md` (lógica), `08_Final_Class_Design.md` (implementación) |
| **Entities** | `08_Final_Class_Design.md` (clases), `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Actors** | `08_SHUGO_Authorization_Matrix.md` (permisos) |

### 18.3. Matriz de Trazabilidad Completa

| Componente | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|------------|-----|------|--------|------|---------|-------|
| **WebForm (B-001)** | RF-001 a RF-073 | RNF-042 a RNF-051 | BR-UMA-019 a BR-055 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | — | UMA-04-T-E-01 |
| **API Endpoint (B-002)** | RF-001 a RF-073 | RNF-001 a RNF-029 | BR-UMA-019 a BR-055 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | UMA-04-T-I-01 |
| **IdentifierManagementCoordinator (C-001)** | RF-001 a RF-073 | RNF-001 a RNF-071 | BR-UMA-019 a BR-055 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | UMA-04-T-I-01 |
| **AuthenticationValidator (C-002)** | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-04-T-S-01 |
| **AuthorizationValidator (C-003)** | RF-004 | RNF-030 | — | SHUGO TORII | — | UMA-04-T-S-02 |
| **OwnerValidator (C-004)** | RF-005 | RNF-030 | — | HITO | — | UMA-04-T-I-01 |
| **EquinoValidator (C-005)** | RF-003 | RNF-031 | BR-UMA-019 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | — | UMA-04-T-U-01 |
| **LegalHoldValidator (C-006)** | RF-009 | RNF-034 | BR-UMA-040 | HITO/HOUSHI | — | UMA-04-T-S-03 |
| **FormatValidator (C-007)** | RF-009 a RF-015 | RNF-031 | BR-UMA-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **MicrochipValidator (C-008)** | RF-009 | RNF-031 | BR-UMA-021, ISO 11784/11785 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **UELNValidator (C-009)** | RF-010 | RNF-031 | BR-UMA-021, UELN Standard | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **SENASAValidator (C-010)** | RF-005, RF-016 | RNF-017, RNF-018 | SENASA Res. 211/2019 | SENASA API | — | UMA-04-T-I-04 |
| **StudBookValidator (C-011)** | RF-005, RF-016 | RNF-017, RNF-018 | UELN Standard | Stud Book API | — | UMA-04-T-I-05 |
| **FEIValidator (C-012)** | RF-005, RF-016 | RNF-017, RNF-018 | FEI Regulations | FEI API | — | UMA-04-T-I-06 |
| **UniquenessChecker (C-013)** | RF-004 | RNF-017 | BR-UMA-022 | — | — | UMA-04-T-I-02 |
| **DuplicateDetector (C-014)** | RF-071 a RF-073 | RNF-017 | BR-UMA-053 a BR-055 | UMA-05 | — | UMA-04-T-I-03 |
| **LinkingManager (C-015)** | RF-001 | RNF-032 | BR-UMA-019 | — | IdentificadorVinculado | UMA-04-T-I-05 |
| **VerifyingManager (C-016)** | RF-005, RF-016 | RNF-017, RNF-018 | BR-UMA-023 | SENASA, Stud Book, FEI | IdentificadorVerificado | UMA-04-T-I-06 |
| **UpdatingManager (C-017)** | RF-020 a RF-024 | RNF-032, RNF-040 | BR-UMA-032 a BR-036 | — | IdentificadorActualizado | UMA-04-T-I-08 |
| **UnlinkingManager (C-018)** | RF-025 a RF-030 | RNF-032, RNF-040, RNF-041 | BR-UMA-037 a BR-042 | — | IdentificadorDesvinculado | UMA-04-T-I-09 |
| **ReVerifyingManager (C-019)** | RF-016 a RF-019 | RNF-017, RNF-018 | BR-UMA-028, BR-029 | SENASA, Stud Book, FEI, Job Scheduler | IdentificadorReVerificado | UMA-04-T-I-10 |
| **HistoryManager (C-020)** | RF-031 a RF-034 | RNF-034, RNF-068 | BR-UMA-043 a BR-046 | — | — | UMA-04-T-I-12 |
| **PersistenceManager (C-021)** | RF-032 | RNF-032 | — | — | — | UMA-04-T-I-02 |
| **EventPublisher (C-022)** | RF-035 a RF-044 | RNF-018 | — | Kafka | Todos | UMA-04-T-I-13 |
| **SealingManager (C-023)** | RF-045 a RF-051 | RNF-067 | — | KIZUSHI | EventSealed | UMA-04-T-I-14 |
| **StakeholderNotifier (C-024)** | RF-052 a RF-057 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, Stud Book, FEI, OMOTE | — | UMA-04-T-I-15 |
| **JustificationValidator (C-025)** | RF-027 | RNF-041 | BR-UMA-039 | — | — | UMA-04-T-U-03 |
| **VersionManager (C-026)** | RF-004 | RNF-040 | BR-UMA-022 | — | — | UMA-04-T-I-09 |
| **Equino (E-001)** | RF-001 a RF-073 | RNF-001 a RNF-071 | BR-UMA-019 a BR-055 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | UMA-04-T-* |
| **Identificador (E-002)** | RF-001 a RF-030 | RNF-027 a RNF-041 | BR-UMA-019 a BR-042 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | UMA-04-T-I-* |
| **HistorialIdentificadores (E-003)** | RF-031 a RF-034 | RNF-034, RNF-068 | BR-UMA-043 a BR-046 | GET /v1/equinos/{id}/identificadores/historial | — | UMA-04-T-I-* |
| **OrganismoCertificador (E-004)** | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 | SENASA Res. 211/2019, UELN, FEI | SENASA, Stud Book, FEI APIs | IdentificadorVerificado | UMA-04-T-I-* |
| **AlertaReVerificacion (E-005)** | RF-016, RF-018 | RNF-018, RNF-020 | BR-UMA-028, BR-030 | — | IdentificadorReVerificado | UMA-04-T-I-* |
| **SolicitudReVerificacion (E-006)** | RF-017 | RNF-018 | BR-UMA-029 | — | IdentificadorReVerificado | UMA-04-T-I-* |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-UC04-001: Orchestrator Pattern con IdentifierManagementCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de identificadores tiene múltiples operaciones CRUD con dependencias complejas, incluyendo validaciones regulatorias, re-verificaciones y desvinculaciones seguras.
- **Decisión:** Usar IdentifierManagementCoordinator como orchestrator central que coordina todas las operaciones CRUD.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-UC04-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de formato, unicidad, regulatorias y de justificación son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión:** Separar en múltiples Validators independientes (FormatValidator, MicrochipValidator, UELNValidator, SENASAValidator, StudBookValidator, FEIValidator, UniquenessChecker, JustificationValidator) en lugar de un solo Validator.
- **Consecuencias:**
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-UC04-003: Managers Separados para Cada Operación CRUD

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

### 19.4. ADR-RD-UC04-004: HistoryManager como Control Dedicado para Historial Inmutable

- **Estado**: ✅ Accepted
- **Contexto:** El historial de cambios de identificadores debe ser inmutable para compliance regulatorio (ISO 27001, SOC 2).
- **Decisión:** Modelar HistoryManager como control separado con responsabilidad exclusiva de gestión de historial inmutable.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Inmutabilidad garantizada
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 19.5. ADR-RD-UC04-005: ReVerifyingManager con Job Scheduler Integration

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores verificados deben re-verificarse periódicamente cada 12 meses, con opción de re-verificación on-demand.
- **Decisión:** Modelar ReVerifyingManager como control separado con integración a Job Scheduler para re-verificación automática + método para re-verificación on-demand.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Re-verificación automática confiable
  - ✅ Re-verificación on-demand flexible
  - ⚠️ Dependencia de Job Scheduler
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita alertas para fallos de re-verificación

### 19.6. ADR-RD-UC04-006: UnlinkingManager con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación de identificadores es una operación crítica que puede afectar la identidad del equino.
- **Decisión:** Modelar UnlinkingManager como control separado con validaciones estrictas: no único ID verificado, justificación obligatoria, soft delete.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Validaciones estrictas garantizadas
  - ✅ Audit trail completo
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere validación compleja
  - ⚠️ Necesita proceso de apelación

### 19.7. ADR-RD-UC04-007: DuplicateDetector con Integración UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación de nuevos identificadores debe verificar que no existan duplicados fuzzy.
- **Decisión:** Modelar DuplicateDetector como control separado con integración a UMA-05 para detección de duplicados exactos y probables.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Detección de duplicados precisa
  - ✅ Integridad de datos mejorada
  - ⚠️ Dependencia de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 19.8. ADR-RD-UC04-008: VersionManager para Optimistic Locking

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión:** Modelar VersionManager como control separado con responsabilidad exclusiva de optimistic locking.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 19.9. ADR-RD-UC04-009: JustificationValidator como Control Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación y actualización de identificadores requieren justificación obligatoria con validación estricta.
- **Decisión:** Modelar JustificationValidator como control separado con responsabilidad exclusiva de validación de justificaciones.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Validación estricta garantizada
  - ✅ Audit trail de justificaciones
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere UI adecuada para capturar justificación
  - ⚠️ Necesita proceso de apelación

### 19.10. ADR-RD-UC04-010: StakeholderNotifier con Fan-out de Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios en identificadores requieren notificaciones a múltiples stakeholders (propietario, coordinador, SENASA, Stud Book, FEI, OMOTE).
- **Decisión:** Modelar StakeholderNotifier como control con fan-out de notificaciones en paralelo.
- **Consecuencias:**
  - ✅ Notificaciones rápidas y eficientes
  - ✅ Manejo independiente de fallos por stakeholder
  - ✅ Trazabilidad de notificaciones enviadas
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Requiere idempotency para retries
  - ⚠️ Necesita logging de cada notificación

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-UC04-001** | IdentifierManagementCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-UC04-002** | SENASA/Stud Book/FEI APIs caen durante verificación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-RD-UC04-003** | Detección de duplicados fuzzy genera falsos positivos | 3 | 3 | 9 | Threshold configurable + manual review | ML Engineer |
| **RISK-RD-UC04-004** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-RD-UC04-005** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-RD-UC04-006** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-RD-UC04-007** | Race condition en gestión concurrente | 2 | 4 | 8 | Optimistic locking + unique constraints | Architect |
| **RISK-RD-UC04-008** | Justificación de desvinculación insuficiente | 3 | 3 | 9 | UI adecuada + validación estricta | UX Designer |
| **RISK-RD-UC04-009** | Notificaciones regulatorias fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-RD-UC04-010** | Job Scheduler no ejecuta re-verificación periódica | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **Veterinario** | `:Veterinario` | Actor lifeline |
| **Propietario** | `:Propietario` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API Endpoint** | `:API_Endpoint` | Boundary lifeline |
| **IdentifierManagementCoordinator** | `:IdentifierManagementCoordinator` | Control lifeline |
| **AuthenticationValidator** | `:AuthenticationValidator` | Control lifeline |
| **AuthorizationValidator** | `:AuthorizationValidator` | Control lifeline |
| **OwnerValidator** | `:OwnerValidator` | Control lifeline |
| **EquinoValidator** | `:EquinoValidator` | Control lifeline |
| **LegalHoldValidator** | `:LegalHoldValidator` | Control lifeline |
| **FormatValidator** | `:FormatValidator` | Control lifeline |
| **MicrochipValidator** | `:MicrochipValidator` | Control lifeline |
| **UELNValidator** | `:UELNValidator` | Control lifeline |
| **SENASAValidator** | `:SENASAValidator` | Control lifeline |
| **StudBookValidator** | `:StudBookValidator` | Control lifeline |
| **FEIValidator** | `:FEIValidator` | Control lifeline |
| **UniquenessChecker** | `:UniquenessChecker` | Control lifeline |
| **DuplicateDetector** | `:DuplicateDetector` | Control lifeline |
| **LinkingManager** | `:LinkingManager` | Control lifeline |
| **VerifyingManager** | `:VerifyingManager` | Control lifeline |
| **UpdatingManager** | `:UpdatingManager` | Control lifeline |
| **UnlinkingManager** | `:UnlinkingManager` | Control lifeline |
| **ReVerifyingManager** | `:ReVerifyingManager` | Control lifeline |
| **HistoryManager** | `:HistoryManager` | Control lifeline |
| **PersistenceManager** | `:PersistenceManager` | Control lifeline |
| **EventPublisher** | `:EventPublisher` | Control lifeline |
| **SealingManager** | `:SealingManager` | Control lifeline |
| **StakeholderNotifier** | `:StakeholderNotifier` | Control lifeline |
| **JustificationValidator** | `:JustificationValidator` | Control lifeline |
| **VersionManager** | `:VersionManager` | Control lifeline |
| **Equino** | `:Equino` | Entity lifeline |
| **Identificador** | `:Identificador` | Entity lifeline |
| **HistorialIdentificadores** | `:HistorialIdentificadores` | Entity lifeline |
| **OrganismoCertificador** | `:OrganismoCertificador` | Entity lifeline |
| **AlertaReVerificacion** | `:AlertaReVerificacion` | Entity lifeline |
| **SolicitudReVerificacion** | `:SolicitudReVerificacion` | Entity lifeline |
| **SHUGO IAM** | `:SHUGO_IAM` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |
| **OMOTE** | `:OMOTE` | System lifeline |
| **UMA-05** | `:UMA05` | System lifeline |
| **Job Scheduler** | `:JobScheduler` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **StudBook** | `:StudBook` | System lifeline |
| **FEI** | `:FEI` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Coordinador | WebForm | `seleccionarEquinoIdentificado()` | Sync |
| WebForm | API | `POST /v1/equinos/{id}/identificadores` | Sync |
| API | IdentifierManagementCoordinator | `vincularIdentificador(command)` | Sync |
| IdentifierManagementCoordinator | AuthenticationValidator | `validateToken(token)` | Sync |
| AuthenticationValidator | SHUGO_IAM | `introspectToken(token)` | Sync |
| SHUGO_IAM | AuthenticationValidator | `claims` | Sync |
| IdentifierManagementCoordinator | AuthorizationValidator | `checkPermission(claims)` | Sync |
| AuthorizationValidator | SHUGO_IAM | `evaluatePolicies(claims)` | Sync |
| SHUGO_IAM | AuthorizationValidator | `decision` | Sync |
| IdentifierManagementCoordinator | OwnerValidator | `validateOwner(actorDID, equinoId)` | Sync |
| OwnerValidator | HITO | `validateOwner(actorDID)` | Sync |
| HITO | OwnerValidator | `ownerValido` | Sync |
| IdentifierManagementCoordinator | EquinoValidator | `validateEquino(equinoId)` | Sync |
| EquinoValidator | Equino | `findById(equinoId)` | Sync |
| Equino | EquinoValidator | `equino` | Sync |
| EquinoValidator | Equino | `validateEstadoVital(Activo)` | Sync |
| Equino | EquinoValidator | `estadoValido` | Sync |
| IdentifierManagementCoordinator | LegalHoldValidator | `validateLegalHold(equino)` | Sync |
| LegalHoldValidator | HITO | `validateLegalHold(equinoId)` | Sync |
| HITO | LegalHoldValidator | `legalHoldResuelto` | Sync |
| IdentifierManagementCoordinator | FormatValidator | `validateFormat(tipo, valor)` | Sync |
| FormatValidator | MicrochipValidator | `validate(microchip)` | Sync |
| MicrochipValidator | FormatValidator | `microchipValido` | Sync |
| FormatValidator | UELNValidator | `validate(ueln)` | Sync |
| UELNValidator | FormatValidator | `uelnValido` | Sync |
| FormatValidator | IdentifierManagementCoordinator | `formatoValido` | Sync |
| IdentifierManagementCoordinator | UniquenessChecker | `checkUniqueness(tipo, valor)` | Sync |
| UniquenessChecker | Identificador | `findByTipoYValor(tipo, valor)` | Sync |
| Identificador | UniquenessChecker | `sinDuplicados` | Sync |
| UniquenessChecker | IdentifierManagementCoordinator | `sinDuplicados` | Sync |
| IdentifierManagementCoordinator | DuplicateDetector | `detectDuplicates(tipo, valor)` | Sync |
| DuplicateDetector | UMA05 | `queryUMA05(tipo, valor)` | Sync |
| UMA05 | DuplicateDetector | `sinDuplicadosFuzzy` | Sync |
| DuplicateDetector | IdentifierManagementCoordinator | `sinDuplicados` | Sync |
| IdentifierManagementCoordinator | SENASAValidator | `validateMicrochip(microchip)` | Sync |
| SENASAValidator | SENASA | `POST /v1/microchips/verificar` | Sync |
| SENASA | SENASAValidator | `microchipValido` | Sync |
| IdentifierManagementCoordinator | StudBookValidator | `validateUELN(ueln)` | Sync |
| StudBookValidator | StudBook | `GET /v1/ueln/{ueln}` | Sync |
| StudBook | StudBookValidator | `uelnValido` | Sync |
| IdentifierManagementCoordinator | LinkingManager | `linkIdentifier(equino, command)` | Sync |
| LinkingManager | Identificador | `crear(command)` | Sync |
| Identificador | LinkingManager | `identificadorCreado` | Sync |
| LinkingManager | HistorialIdentificadores | `crear(Vinculacion, null, datosNuevos, null)` | Sync |
| HistorialIdentificadores | LinkingManager | `historialCreado` | Sync |
| LinkingManager | VersionManager | `incrementVersion(equino)` | Sync |
| VersionManager | Equino | `version += 1` | Sync |
| Equino | VersionManager | `versionIncrementada` | Sync |
| LinkingManager | IdentifierManagementCoordinator | `identificadorVinculado` | Sync |
| IdentifierManagementCoordinator | PersistenceManager | `persistData(equino, identificador)` | Sync |
| PersistenceManager | Equino | `update()` | Sync |
| Equino | PersistenceManager | `equinoActualizado` | Sync |
| PersistenceManager | Identificador | `create()` | Sync |
| Identificador | PersistenceManager | `identificadorCreado` | Sync |
| PersistenceManager | HistorialIdentificadores | `create()` | Sync |
| HistorialIdentificadores | PersistenceManager | `historialCreado` | Sync |
| PersistenceManager | IdentifierManagementCoordinator | `datosPersistidos` | Sync |
| IdentifierManagementCoordinator | EventPublisher | `publishEvents(identificador)` | Sync |
| EventPublisher | Kafka | `publish(IdentificadorVinculado)` | Async |
| Kafka | EventPublisher | `ack` | Async |
| EventPublisher | Kafka | `publish(IdentificadorVerificado)` | Async |
| Kafka | EventPublisher | `ack` | Async |
| EventPublisher | IdentifierManagementCoordinator | `eventosPublicados` | Sync |
| IdentifierManagementCoordinator | SealingManager | `sealEvents(events)` | Sync |
| SealingManager | SealingManager | `calculateSHA512(event)` | Sync |
| SealingManager | SealingManager | `signWithEd25519(hash)` | Sync |
| SealingManager | SealingManager | `signWithMLDSA65(hash)` | Sync |
| SealingManager | KIZUSHI | `getTimestamp(hash)` | Sync |
| KIZUSHI | SealingManager | `timestamp` | Sync |
| SealingManager | SealingManager | `createLTVAarchive(hash, signatures, timestamp)` | Sync |
| SealingManager | KIZUSHI | `storeInWORM(archive)` | Sync |
| KIZUSHI | SealingManager | `ltvArchiveRef` | Sync |
| SealingManager | IdentifierManagementCoordinator | `eventosSellados` | Sync |
| IdentifierManagementCoordinator | StakeholderNotifier | `notifyStakeholders(identificador)` | Sync |
| StakeholderNotifier | NOTIFY | `notifyOwner(identificador)` | Async |
| NOTIFY | StakeholderNotifier | `ack` | Async |
| StakeholderNotifier | NOTIFY | `notifyCoordinator(identificador)` | Async |
| NOTIFY | StakeholderNotifier | `ack` | Async |
| StakeholderNotifier | SENASA | `notifyVinculacion(identificador, microchip)` | Sync |
| SENASA | StakeholderNotifier | `confirmacion` | Sync |
| StakeholderNotifier | StudBook | `notifyVinculacion(identificador, ueln)` | Sync |
| StudBook | StakeholderNotifier | `confirmacion` | Sync |
| StakeholderNotifier | OMOTE | `updatePublicProfile(identificador)` | Sync |
| OMOTE | StakeholderNotifier | `perfilActualizado` | Sync |
| StakeholderNotifier | IdentifierManagementCoordinator | `stakeholdersNotificados` | Sync |
| IdentifierManagementCoordinator | API | `IdentificadorResponse` | Sync |
| API | WebForm | `201 Created + response` | Sync |
| WebForm | Coordinador | `mostrarConfirmacion()` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **alt** | Alternativa | Token válido/inválido | AuthenticationValidator, SHUGO_IAM |
| **alt** | Alternativa | Permisos OK/denegados | AuthorizationValidator, SHUGO_IAM |
| **alt** | Alternativa | Owner válido/inválido | OwnerValidator, HITO |
| **alt** | Alternativa | Equino existe/no existe | EquinoValidator, Equino |
| **alt** | Alternativa | Estado Activo/otro | EquinoValidator, Equino |
| **alt** | Alternativa | Legal Hold resuelto/activo | LegalHoldValidator, HITO |
| **alt** | Alternativa | Formato válido/inválido | FormatValidator, MicrochipValidator, UELNValidator |
| **alt** | Alternativa | Sin duplicados/duplicado | UniquenessChecker, Identificador |
| **alt** | Alternativa | Sin duplicados fuzzy/duplicado probable | DuplicateDetector, UMA05 |
| **alt** | Alternativa | Verificación regulatoria OK/falla | SENASAValidator, StudBookValidator, FEIValidator |
| **alt** | Alternativa | Vinculación OK/falla | LinkingManager, Identificador |
| **alt** | Alternativa | Verificación OK/falla | VerifyingManager, Identificador |
| **alt** | Alternativa | Actualización OK/falla | UpdatingManager, Identificador |
| **alt** | Alternativa | Desvinculación OK/insegura | UnlinkingManager, JustificationValidator |
| **alt** | Alternativa | Re-verificación OK/falla | ReVerifyingManager, Identificador |
| **alt** | Alternativa | Consulta historial OK/falla | HistoryManager, HistorialIdentificadores |
| **alt** | Alternativa | Persistencia OK/falla | PersistenceManager, Equino, Identificador |
| **alt** | Alternativa | Eventos publicados/falla | EventPublisher, Kafka |
| **alt** | Alternativa | Sellado OK/falla | SealingManager, KIZUSHI |
| **alt** | Alternativa | Notificaciones enviadas/fallan | StakeholderNotifier, NOTIFY, SENASA, StudBook, FEI, OMOTE |
| **loop** | Bucle | Re-verificación periódica (cada 12 meses) | ReVerifyingManager, Identificador, SENASAValidator, StudBookValidator, FEIValidator |
| **loop** | Bucle | Para cada identificador en batch | ReVerifyingManager, Identificador |
| **par** | Paralelo | Validaciones regulatorias en paralelo | SENASAValidator, StudBookValidator, FEIValidator |
| **par** | Paralelo | Notificaciones en paralelo | StakeholderNotifier, NOTIFY, SENASA, StudBook, FEI, OMOTE |
| **par** | Paralelo | Persistencia en paralelo | PersistenceManager, Equino, Identificador, HistorialIdentificadores |
| **break** | Excepción | Error de BD | PersistenceManager |
| **critical** | Región crítica | Transacción ACID | PersistenceManager |
| **opt** | Opcional | Notificación a SENASA | StakeholderNotifier, SENASA |
| **opt** | Opcional | Notificación a Stud Book | StakeholderNotifier, StudBook |
| **opt** | Opcional | Notificación a FEI | StakeholderNotifier, FEI |
| **opt** | Opcional | Justificación para desvinculación | UnlinkingManager, JustificationValidator |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-04) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | Actividades mapeadas a componentes |
| `04_Initial_Domain_Model.md` (UMA-04) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-04) | Estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-03) | Predecesor: equino debe estar en estado Activo |
| `07_Sequence_Diagram.md` | Evoluciona a interacciones dinámicas |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en componentes |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 22.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Architecture Validation** | ArchUnit, jqassistant | Validación de reglas BCE |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Robustness Diagram con 12 Boundaries, 26 Controls, 6 Entities, 10 Value Objects, 13 actores, reglas BCE validadas, 3 matrices de trazabilidad, 6 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias, 10 ADRs y 10 riesgos |

---

## 24. Anexos

- **Anexo A:** Diagrama de Robustez en PlantUML (source code)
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
- **Anexo M:** ISO 11784/11785 Standard
- **Anexo N:** UELN Standard (WAHO)
- **Anexo O:** SENASA Resolución 211/2019
- **Anexo P:** FEI Regulations
- **Anexo Q:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo R:** GDPR - Protección de Datos
- **Anexo S:** ISO 27001 - Gestión de Seguridad
- **Anexo T:** SOC 2 Type II - Controles de Seguridad

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-04. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers y desarrolladores.</i>
</div>