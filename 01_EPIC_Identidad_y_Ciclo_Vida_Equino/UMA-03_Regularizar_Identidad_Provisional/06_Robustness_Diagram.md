# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, UX Designers, QA Leads, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, Ley 14.346, SENASA Res. 211/2019  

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

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-03: Regularizar Identidad Provisional**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **Migración de DID** provisional (`did:hayate:nn:{uuid}`) a definitivo (`did:hayate:{uuid}`)
- **Validación regulatoria obligatoria** con SENASA (microchip) y Stud Book (UELN)
- **Resolución de Legal Hold** con validación de HOUSHI
- **Cancelación de alertas escalonadas** de regularización (30d, 7d, 0d, +7d)
- **Transición de estado vital** de `NN` a `Activo`
- **Notificaciones a múltiples stakeholders** regulatorios (SENASA, Stud Book)
- **Preservación de historial** de identidad provisional
- **Transacción ACID compleja** con 6 operaciones en paralelo

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson
9. **Modelar migración de identidad**: Componentes específicos para DID provisional → definitivo
10. **Modelar compliance regulatorio**: Componentes para validación SENASA/Stud Book

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **15 componentes Boundary** (interfaces de usuario, API, sistemas externos)
- ✅ **20 componentes Control** (coordinadores de lógica de negocio)
- ✅ **10 componentes Entity** (aggregate root, entidades, value objects)
- ✅ **11 actores** (3 primarios, 6 secundarios internos, 2 secundarios externos)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **6 flujos de interacción** principales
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
| `01_Requirements_Specification.md` (UMA-03) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-03) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-03) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-03) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-03) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-02) | **Predecesor**: equino NN debe existir |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC03 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Coordinador, SENASA |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebForm, APIEndpoint |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | RegularizationCoordinator |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Equino, Identificador |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC03 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Coordinador → WebForm |
| **R2** | Boundary → Control | ✅ WebForm → RegularizationCoordinator |
| **R3** | Control → Entity | ✅ RegularizationCoordinator → Equino |
| **R4** | Control → Control | ✅ RegularizationCoordinator → DIDMigrator |
| **R5** | Entity → Entity | ✅ Equino → Identificador |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC03 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC03 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC03 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC03 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC03 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC03 |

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
| **RD11** | **Regulatory Compliance** | Componentes para validación regulatoria |
| **RD12** | **Atomic Migration** | Componentes para migración atómica de DID |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Coordinador` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormRegularizacion`, `APIEndpoint` |
| **Control** | Sustantivo + "Coordinator/Validator/Migrator" | `RegularizationCoordinator`, `DIDMigrator` |
| **Entity** | Sustantivo de dominio | `Equino`, `Identificador` |
| **Value Object** | Sustantivo de dominio | `DIDProvisional`, `DIDDefinitivo` |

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

### 3.3. Anotaciones de Componentes

Cada componente incluye:

```
[Nombre]
<<stereotype>>
- atributos clave
+ métodos públicos
[SLA: <target]
[RFs: RF-XXX]
[REG: Ley/Resolución]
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
    rectangle "Código" as Code
    rectangle "Tests" as Tests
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
| **Aggregate Root: Equino** | → Entity `Equino` + Control `RegularizationCoordinator` |
| **Entity: Identificador** | → Entity `Identificador` + Control `IdentifierValidator` |
| **Entity: Propietario** | → Entity `Propietario` + Control `OwnerValidator` |
| **Entity: Genealogia** | → Entity `Genealogia` + Control `GenealogyValidator` |
| **Entity: DocumentoEquino** | → Entity `DocumentoEquino` + Control `DocumentManager` |
| **Entity: HistorialEstados** | → Entity `HistorialEstados` + Control `StateTransitionManager` |
| **Entity: AlertaRegularizacion** | → Entity `AlertaRegularizacion` + Control `AlertCanceller` |
| **VO: DID** | → VO `DID` + Control `DIDMigrator` |
| **VO: DIDProvisional** | → VO `DIDProvisional` (referenciado por Equino) |
| **VO: DIDDefinitivo** | → VO `DIDDefinitivo` (generado en migración) |
| **VO: Microchip** | → VO `Microchip` + Control `MicrochipValidator` |
| **VO: UELN** | → VO `UELN` + Control `UELNValidator` |
| **VO: EstadoVital** | → VO `EstadoVital` + Control `StateTransitionValidator` |
| **VO: TransicionEstado** | → VO `TransicionEstado` (referenciado por HistorialEstados) |
| **VO: Visibilidad** | → VO `Visibilidad` (referenciado por Equino) |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |
| **VO: AtributoVersionado** | → VO `AtributoVersionado` (referenciado por Equino) |
| **VO: CoordenadasGPS** | → VO `CoordenadasGPS` (no aplica en UC03) |
| **VO: IdentificadorVinculado** | → VO `IdentificadorVinculado` (referenciado por Identificador) |

### 4.3. Diferencias Clave con UMA-01 y UMA-02

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) |
|---------|----------------------|-------------|------------------------|
| **Boundaries** | 9 | 13 | **15** (+ DIDResolver, LegalHoldResolver, AlertCanceller) |
| **Controls** | 10 | 18 | **20** (+ DIDMigrator, StateTransitionManager, RegulatoryValidator, AlertCanceller, LegalHoldResolver, StakeholderNotifier) |
| **Entities** | 5 | 7 | **10** (+ HistorialEstados, AlertaRegularizacion, DIDMigracion) |
| **Value Objects** | 6 | 10 | **12** (+ DIDProvisional, DIDDefinitivo, TransicionEstado, IdentificadorVinculado) |
| **Actors** | 11 | 13 | **11** (3 primarios + 6 internos + 2 externos) |
| **Regulatory Components** | 0 | 0 | **3** (SENASA Validator, Stud Book Validator, HOUSHI Validator) |
| **Migration Components** | 0 | 0 | **2** (DIDMigrator, StateTransitionManager) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC03_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) — UC03: Regularizar Identidad Provisional (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario" as Vet #1976D2
actor "Propietario" as Prop #1976D2

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "SHUGO IAM" as SHUGO #757575
actor "KIZUSHI" as KIZUSHI #757575
actor "HITO" as HITO #757575
actor "NOTIFY" as NOTIFY #757575
actor "HOUSHI" as HOUSHI #757575
actor "OMOTE" as OMOTE #757575

' ===== ACTORES SECUNDARIOS EXTERNOS =====
actor "SENASA" as SENASA #424242
actor "Stud Books" as StudBook #424242

' ===== BOUNDARIES =====
package "🔵 Boundaries (Interfaces)" {
    boundary "WebForm\nRegularización" as WebForm #1976D2
    boundary "API Endpoint\nPOST /v1/equinos/nn/{id}/regularizar" as API #1976D2
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
    boundary "HOUSHI Interface\n(REST)" as HOUSHI_IF #1976D2
    boundary "OMOTE Interface\n(REST)" as OMOTE_IF #1976D2
    boundary "SENASA Interface\n(REST)" as SENASA_IF #1976D2
    boundary "StudBook Interface\n(REST)" as StudBook_IF #1976D2
    boundary "DID Resolver\nInterface" as DIDResolver_IF #1976D2
    boundary "Alert Scheduler\nInterface" as AlertSched_IF #1976D2
}

' ===== CONTROLS =====
package "🟢 Controls (Coordinadores)" {
    control "Regularization\nCoordinator" as RegCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "Owner\nValidator" as OwnerVal #388E3C
    control "Equino\nValidator" as EquinoVal #388E3C
    control "Deadline\nValidator" as DeadlineVal #388E3C
    control "Legal Hold\nValidator" as LegalHoldVal #388E3C
    control "Identifier\nValidator" as IdVal #388E3C
    control "Microchip\nValidator" as MicrochipVal #388E3C
    control "UELN\nValidator" as UELNVal #388E3C
    control "Uniqueness\nChecker" as UniqCheck #388E3C
    control "Regulatory\nValidator" as RegVal #388E3C
    control "DID\nMigrator" as DIDMig #388E3C
    control "State Transition\nManager" as StateMgr #388E3C
    control "Alert\nCanceller" as AlertCancel #388E3C
    control "Legal Hold\nResolver" as LegalHoldRes #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
    control "Stakeholder\nNotifier" as StakeholderNotif #388E3C
}

' ===== ENTITIES =====
package "🟠 Entities (Dominio)" {
    entity "Equino\n(Aggregate Root)" as Equino #F57C00
    entity "Identificador" as Identif #F57C00
    entity "Propietario" as Propiet #F57C00
    entity "Genealogia" as Geneal #F57C00
    entity "DocumentoEquino" as DocEq #F57C00
    entity "HistorialEstados" as Historial #F57C00
    entity "AlertaRegularizacion" as Alerta #F57C00
    entity "DenunciaAsociada" as Denuncia #F57C00
    entity "DIDMigracion" as DIDMigEnt #F57C00
}

' ===== VALUE OBJECTS =====
package "🟣 Value Objects" {
    entity "DIDProvisional" as DIDProv #7B1FA2
    entity "DIDDefinitivo" as DIDDef #7B1FA2
    entity "Microchip" as Micro #7B1FA2
    entity "UELN" as UELN #7B1FA2
    entity "EstadoVital" as EstadoV #7B1FA2
    entity "TransicionEstado" as TransEst #7B1FA2
    entity "Visibilidad" as Visib #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
    entity "AtributoVersionado" as AtribVer #7B1FA2
    entity "IdentificadorVinculado" as IdVinc #7B1FA2
}

' ===== RELACIONES ACTOR → BOUNDARY =====
Coord --> WebForm : "Inicia regularización"
Coord --> API : "POST /v1/equinos/nn/{id}/regularizar"
Vet --> API : "Regularización desde clínica"
Prop --> API : "Regularización de propio equino"

' ===== RELACIONES BOUNDARY → CONTROL =====
WebForm --> RegCoord : "Submit regularización"
API --> RegCoord : "Forward request"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
HITO_IF --> OwnerVal : "Validate owner"
KIZUSHI_IF --> SealMgr : "Seal event"
NOTIFY_IF --> StakeholderNotif : "Send notifications"
HOUSHI_IF --> LegalHoldVal : "Validate legal hold"
OMOTE_IF --> StakeholderNotif : "Update public profile"
SENASA_IF --> RegVal : "Validate microchip"
StudBook_IF --> RegVal : "Validate UELN"
DIDResolver_IF --> DIDMig : "Publish DID"
AlertSched_IF --> AlertCancel : "Cancel alerts"

' ===== RELACIONES CONTROL → CONTROL =====
RegCoord --> AuthVal : "Validate auth"
RegCoord --> AuthzVal : "Validate perms"
RegCoord --> OwnerVal : "Validate owner"
RegCoord --> EquinoVal : "Validate equino NN"
RegCoord --> DeadlineVal : "Validate deadline"
RegCoord --> LegalHoldVal : "Validate legal hold"
RegCoord --> IdVal : "Validate identifiers"
IdVal --> MicrochipVal : "Validate microchip"
IdVal --> UELNVal : "Validate UELN"
RegCoord --> UniqCheck : "Check uniqueness"
RegCoord --> RegVal : "Validate regulatorily"
RegVal --> SENASA_IF : "Validate with SENASA"
RegVal --> StudBook_IF : "Validate with Stud Book"
RegCoord --> DIDMig : "Migrate DID"
RegCoord --> StateMgr : "Update state"
RegCoord --> AlertCancel : "Cancel alerts"
RegCoord --> LegalHoldRes : "Resolve legal hold"
RegCoord --> PersistMgr : "Persist data"
RegCoord --> EventPub : "Publish events"
RegCoord --> SealMgr : "Seal events"
RegCoord --> StakeholderNotif : "Notify stakeholders"

' ===== RELACIONES CONTROL → ENTITY =====
PersistMgr --> Equino : "Update"
PersistMgr --> Identif : "Create"
PersistMgr --> Propiet : "Update"
PersistMgr --> Historial : "Create"
PersistMgr --> Alerta : "Cancel"
PersistMgr --> Denuncia : "Update"
PersistMgr --> DIDMigEnt : "Create"
DIDMig --> DIDProv : "Read"
DIDMig --> DIDDef : "Create"
StateMgr --> EstadoV : "Update"
StateMgr --> TransEst : "Create"
IdVal --> Micro : "Validate"
IdVal --> UELN : "Validate"
UniqCheck --> Identif : "Query"
SealMgr --> Firma : "Create signature"
EventPub --> Equino : "Read state"

' ===== RELACIONES ENTITY → ENTITY =====
Equino --> Identif : "has 0..*"
Equino --> Propiet : "has 0..*"
Equino --> Geneal : "has 0..1"
Equino --> DocEq : "has 0..*"
Equino --> Historial : "has 1..*"
Equino --> Alerta : "has 0..*"
Equino --> Denuncia : "has 0..1"
Equino --> DIDMigEnt : "has 0..1"
Equino --> DIDProv : "identified by (anterior)"
Equino --> DIDDef : "identified by (nuevo)"
Equino --> EstadoV : "has"
Equino --> Visib : "has"
Equino --> AtribVer : "has"
Identif --> Micro : "can be"
Identif --> UELN : "can be"
Identif --> IdVinc : "linked to"
DocEq --> Firma : "signed with"
Historial --> TransEst : "contains"
Historial --> DIDProv : "preserves"
Historial --> DIDDef : "records"

' ===== RELACIONES CONTROL → ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
OwnerVal --> HITO : "Validate owner"
LegalHoldVal --> HOUSHI : "Validate legal hold"
RegVal --> SENASA : "Validate microchip"
RegVal --> StudBook : "Validate UELN"
DIDMig --> KIZUSHI : "Publish DID"
SealMgr --> KIZUSHI : "Seal with PQC"
StakeholderNotif --> NOTIFY : "Send notifications"
StakeholderNotif --> OMOTE : "Update profile"
AlertCancel --> NOTIFY : "Cancel alerts"

note right of RegCoord
  **Control Principal:**
  Coordina todo el flujo
  de regularización desde
  validación hasta notificación
end note

note right of Equino
  **Aggregate Root:**
  - Controla migración de DID
  - Controla transición de estado
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado de estado
end note

note right of DIDMig
  **Migración DID:**
  - DID provisional → definitivo
  - Preserva historial
  - Publica en resolver
end note

note right of RegVal
  **Validación Regulatoria:**
  - SENASA (microchip)
  - Stud Book (UELN)
  - Fallback graceful
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 3 | Coordinador, Veterinario, Propietario |
| **Actores Secundarios Internos** | 6 | SHUGO, KIZUSHI, HITO, NOTIFY, HOUSHI, OMOTE |
| **Actores Secundarios Externos** | 2 | SENASA, Stud Books |
| **Boundaries** | 12 | WebForm, API, 10 interfaces de sistemas |
| **Controls** | 20 | RegularizationCoordinator, Validators, Migrators, Managers |
| **Entities** | 9 | Equino, Identificador, Propietario, Genealogia, DocumentoEquino, HistorialEstados, AlertaRegularizacion, DenunciaAsociada, DIDMigracion |
| **Value Objects** | 10 | DIDProvisional, DIDDefinitivo, Microchip, UELN, EstadoVital, TransicionEstado, Visibilidad, FirmaHibrida, AtributoVersionado, IdentificadorVinculado |
| **TOTAL** | **62** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory |
|----|----------|------|-----------------|-----------|-----|------------|
| **B-001** | WebForm Regularización | UI Web | Coordinador | HTTPS + WebSocket | < 200ms render | — |
| **B-002** | API Endpoint POST /v1/equinos/nn/{id}/regularizar | REST API | Todos | HTTPS + JSON | < 300ms p95 | — |
| **B-003** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | — |
| **B-004** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | — |
| **B-005** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | — |
| **B-006** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | — |
| **B-007** | HOUSHI Interface | REST | Sistema | HTTPS + JWT | < 2000ms | Ley 14.346 Art. 5 |
| **B-008** | OMOTE Interface | REST | Sistema | HTTPS + JWT | < 500ms | — |
| **B-009** | SENASA Interface | REST | Sistema | HTTPS + API Key | < 2000ms | SENASA Res. 211/2019 |
| **B-010** | StudBook Interface | REST | Sistema | HTTPS + API Key | < 2000ms | — |
| **B-011** | DID Resolver Interface | REST | Sistema | HTTPS + DID Protocol | < 500ms | W3C DID Core |
| **B-012** | Alert Scheduler Interface | REST | Sistema | HTTPS + JWT | < 200ms | — |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Regularización**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para regularización guiada de equinos NN |
| **Actor Principal** | Coordinador de Santuario |
| **Flujo** | Wizard de 3 pasos (Identificadores → Revisión → Confirmación) |
| **Características** | Progressive disclosure, real-time validation, skeleton screens |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para validación regulatoria) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-090 |
| **RNFs Relacionados** | RNF-041 a RNF-050 (UX/Accessibility) |

**Interacciones:**

```
Coordinador → WebForm: Inicia regularización
WebForm → RegularizationCoordinator: Submit datos
RegularizationCoordinator → WebForm: Retorna resultado (200/400/403/404/409/422)
WebForm → Coordinador: Muestra confirmación o error
```

---

#### **B-002: API Endpoint POST /v1/equinos/nn/{id}/regularizar**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API (NestJS/Express) |
| **Responsabilidad** | Endpoint principal para regularización de equinos NN |
| **Actor Principal** | Todos los actores primarios |
| **Flujo** | Request → Validation → Processing → Response |
| **Características** | OpenAPI 3.0, rate limiting, idempotency, PQC signatures |
| **Protocolo** | HTTPS + JSON |
| **Versionado** | URL versioning (/v1/, /v2/) |
| **RFs Relacionados** | RF-001 a RF-090 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-070 (todos) |
| **Regulatory** | Ley 14.346, SENASA Res. 211/2019 |

**Interacciones:**

```
Actor → API: POST /v1/equinos/nn/{id}/regularizar {body}
API → RegularizationCoordinator: Forward request
RegularizationCoordinator → API: Retorna EquinoRegularizadoResponse
API → Actor: HTTP 200/400/403/404/409/422/500
```

---

#### **B-009: SENASA Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación oficial de microchips y notificación de regularización |
| **Actor Principal** | Sistema (RegularizationCoordinator → RegulatoryValidator) |
| **Flujo** | Validar microchip → Notificar regularización |
| **Características** | API Key authentication, rate limiting, circuit breaker |
| **Protocolo** | HTTPS + JSON |
| **SLA** | < 2000ms |
| **Fallback** | Local validation + flag para verificación posterior |
| **RFs Relacionados** | RF-078, RF-052 |
| **RNFs Relacionados** | RNF-017, RNF-018, RNF-019 |
| **Regulatory** | SENASA Res. 211/2019 |

**Interacciones:**

```
RegulatoryValidator → SENASA_IF: POST /v1/microchips/verificar {microchip}
SENASA_IF → SENASA: REST call
SENASA → SENASA_IF: Válido/Inválido/No encontrado
SENASA_IF → RegulatoryValidator: Resultado

RegulatoryValidator → SENASA_IF: POST /v1/regularizaciones/notificar {equino_id, microchip}
SENASA_IF → SENASA: REST call
SENASA → SENASA_IF: Confirmación
SENASA_IF → RegulatoryValidator: Resultado
```

---

#### **B-010: StudBook Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación de UELN y notificación de regularización |
| **Actor Principal** | Sistema (RegularizationCoordinator → RegulatoryValidator) |
| **Flujo** | Validar UELN → Notificar regularización |
| **Características** | API Key authentication, rate limiting, circuit breaker |
| **Protocolo** | HTTPS + JSON |
| **SLA** | < 2000ms |
| **Fallback** | Local validation + flag para verificación posterior |
| **RFs Relacionados** | RF-079, RF-053 |
| **RNFs Relacionados** | RNF-017, RNF-018, RNF-019 |

**Interacciones:**

```
RegulatoryValidator → StudBook_IF: GET /v1/ueln/{ueln}
StudBook_IF → StudBook: REST call
StudBook → StudBook_IF: Válido/Inválido/No encontrado
StudBook_IF → RegulatoryValidator: Resultado

RegulatoryValidator → StudBook_IF: POST /v1/regularizaciones/notificar {equino_id, ueln}
StudBook_IF → StudBook: REST call
StudBook → StudBook_IF: Confirmación
StudBook_IF → RegulatoryValidator: Resultado
```

---

#### **B-007: HOUSHI Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación de Legal Hold y resolución de denuncias |
| **Actor Principal** | Sistema (RegularizationCoordinator → LegalHoldValidator) |
| **Flujo** | Validar estado de denuncia → Resolver Legal Hold |
| **Características** | API Key authentication, ZKP proof validation |
| **Protocolo** | HTTPS + JSON |
| **SLA** | < 2000ms |
| **Fallback** | Manual review si HOUSHI falla |
| **RFs Relacionados** | RF-004, RF-049, RF-051 |
| **RNFs Relacionados** | RNF-034 |
| **Regulatory** | Ley 14.346 Art. 5 |

**Interacciones:**

```
LegalHoldValidator → HOUSHI_IF: GET /v1/denuncias/{numero}/estado
HOUSHI_IF → HOUSHI: REST call
HOUSHI → HOUSHI_IF: Archivada/Activa/No encontrada
HOUSHI_IF → LegalHoldValidator: Resultado

LegalHoldValidator → HOUSHI_IF: POST /v1/legal-holds/resolver {denuncia_id}
HOUSHI_IF → HOUSHI: REST call
HOUSHI → HOUSHI_IF: Confirmación
HOUSHI_IF → LegalHoldValidator: Resultado
```

---

#### **B-011: DID Resolver Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Publicación de DID definitivo en resolver |
| **Actor Principal** | Sistema (DIDMigrator → KIZUSHI) |
| **Flujo** | Publicar DID Document → Verificar publicación |
| **Características** | W3C DID Core compliant, mTLS |
| **Protocolo** | HTTPS + DID Protocol |
| **SLA** | < 500ms |
| **RFs Relacionados** | RF-022 |
| **RNFs Relacionados** | RNF-021 |
| **Regulatory** | W3C DID Core |

**Interacciones:**

```
DIDMigrator → DIDResolver_IF: POST /v1/dids {did, didDocument}
DIDResolver_IF → KIZUSHI: DID Protocol call
KIZUSHI → DIDResolver_IF: Confirmación
DIDResolver_IF → DIDMigrator: Resultado
```

---

#### **B-012: Alert Scheduler Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Cancelación de alertas de regularización pendientes |
| **Actor Principal** | Sistema (AlertCanceller → NOTIFY) |
| **Flujo** | Cancelar alertas → Confirmar cancelación |
| **Características** | Event-driven, idempotent |
| **Protocolo** | HTTPS + JSON |
| **SLA** | < 200ms |
| **RFs Relacionados** | RF-048 |
| **RNFs Relacionados** | RNF-020 |

**Interacciones:**

```
AlertCanceller → AlertSched_IF: DELETE /v1/alertas/equino/{equino_id}
AlertSched_IF → NOTIFY: Event call
NOTIFY → AlertSched_IF: Confirmación
AlertSched_IF → AlertCanceller: Resultado
```

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory |
|----|---------|-----------------|-----|------------------|------------|
| **C-001** | RegularizationCoordinator | Coordina todo el flujo de regularización | < 3000ms total | RF-001 a RF-090 | Ley 14.346, SENASA |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-041 | — |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-042 | — |
| **C-004** | OwnerValidator | Valida propiedad del equino con HITO | < 100ms | RF-043 | — |
| **C-005** | EquinoValidator | Valida existencia y estado NN del equino | < 30ms | RF-001, RF-002 | — |
| **C-006** | DeadlineValidator | Valida que deadline NO ha vencido | < 5ms | RF-003 | Ley 14.346 |
| **C-007** | LegalHoldValidator | Valida Legal Hold con HOUSHI | < 2000ms | RF-004, RF-049 | Ley 14.346 Art. 5 |
| **C-008** | IdentifierValidator | Valida formato de identificadores | < 10ms | RF-005 a RF-007 | ISO 11784/11785, UELN |
| **C-009** | MicrochipValidator | Valida formato de microchip específicamente | < 5ms | RF-005 | ISO 11784/11785 |
| **C-010** | UELNValidator | Valida formato de UELN específicamente | < 5ms | RF-006 | UELN Standard |
| **C-011** | UniquenessChecker | Verifica unicidad de identificadores | < 20ms | RF-010, RF-011 | — |
| **C-012** | RegulatoryValidator | Valida con SENASA/Stud Book | < 2000ms | RF-078, RF-079 | SENASA Res. 211/2019 |
| **C-013** | DIDMigrator | Migra DID provisional a definitivo | < 150ms | RF-017, RF-018, RF-020, RF-022 | W3C DID Core |
| **C-014** | StateTransitionManager | Actualiza estado vital NN → Activo | < 10ms | RF-023 | — |
| **C-015** | AlertCanceller | Cancela alertas de regularización | < 200ms | RF-048 | — |
| **C-016** | LegalHoldResolver | Resuelve Legal Hold si aplica | < 2000ms | RF-049, RF-051 | Ley 14.346 Art. 5 |
| **C-017** | PersistenceManager | Persiste datos en BD con ACID | < 80ms | RF-026 a RF-032 | — |
| **C-018** | EventPublisher | Emite eventos de dominio en Kafka | < 20ms | RF-033 a RF-040 | — |
| **C-019** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-041 a RF-047 | RFC 3126, RFC 3161 |
| **C-020** | StakeholderNotifier | Notifica a stakeholders | < 500ms | RF-052 a RF-056 | SENASA Res. 211/2019 |

### 7.2. Descripción Detallada de Controls

#### **C-001: RegularizationCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todo el flujo de regularización desde validación hasta notificación |
| **Dependencias** | C-002 a C-020, B-003 a B-012 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-017 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-090 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-070 (todos) |
| **Regulatory** | Ley 14.346, SENASA Res. 211/2019, GDPR Art. 25 |

**Métodos públicos:**

```typescript
class RegularizationCoordinator {
  async regularizarEquinoNN(equinoNNId: UUID, command: RegularizarEquinoCommand, actor: ActorContext): Promise<Result<EquinoRegularizadoResponse, Error>>;
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateOwner(actorDID: DID, equinoNNId: UUID): Promise<Result<void, Error>>;
  private async validateEquinoNN(equinoNNId: UUID): Promise<Result<Equino, Error>>;
  private async validateDeadline(equinoNN: Equino): Promise<Result<void, Error>>;
  private async validateLegalHold(equinoNN: Equino): Promise<Result<void, Error>>;
  private async validateIdentifiers(identifiers: IdentifierDTO[]): Promise<Result<void, Error>>;
  private async checkUniqueness(identifiers: IdentifierDTO[]): Promise<Result<void, Error>>;
  private async validateRegulatorily(identifiers: IdentifierDTO[]): Promise<Result<void, Error>>;
  private async migrateDID(equinoNN: Equino): Promise<Result<DIDDefinitivo, Error>>;
  private async updateState(equinoNN: Equino, identifiers: Identificador[]): Promise<Result<void, Error>>;
  private async cancelAlerts(equinoNNId: UUID): Promise<Result<void, Error>>;
  private async resolveLegalHold(equinoNN: Equino): Promise<Result<void, Error>>;
  private async persistData(equinoNN: Equino, identifiers: Identificador[]): Promise<Result<void, Error>>;
  private async publishEvents(equinoNN: Equino): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async notifyStakeholders(equinoNN: Equino, identifiers: Identificador[]): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateOwner() → HITO
4. validateEquinoNN() → Database
5. validateDeadline() → Date calculation
6. validateLegalHold() → HOUSHI
7. validateIdentifiers() → IdentifierValidator
8. checkUniqueness() → Database
9. validateRegulatorily() → SENASA + Stud Book
10. migrateDID() → DIDMigrator + KIZUSHI
11. updateState() → StateTransitionManager
12. cancelAlerts() → AlertCanceller + NOTIFY
13. resolveLegalHold() → LegalHoldResolver + HOUSHI
14. persistData() → PersistenceManager (ACID transaction)
15. publishEvents() → EventPublisher (Kafka)
16. sealEvents() → SealingManager (KIZUSHI)
17. notifyStakeholders() → StakeholderNotifier + NOTIFY + SENASA + Stud Book + OMOTE
```

---

#### **C-006: DeadlineValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar que el deadline de regularización (90 días) NO ha vencido |
| **Dependencias** | Equino entity |
| **Patrón** | Date validation |
| **RFs Relacionados** | RF-003 |
| **RNFs Relacionados** | RNF-031 |
| **Regulatory** | Ley 14.346, SENASA Res. 211/2019 |

**Métodos públicos:**

```typescript
class DeadlineValidator {
  async validate(equinoNN: Equino): Promise<Result<void, Error>>;
  private calculateDeadline(fechaRegistro: Date): Date;
  private isDeadlineExceeded(fechaRegistro: Date): boolean;
  private getDaysRemaining(fechaRegistro: Date): number;
}
```

---

#### **C-007: LegalHoldValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar que el Legal Hold está resuelto (si existe) |
| **Dependencias** | HOUSHI Interface, Equino entity |
| **Patrón** | External API validation + circuit breaker |
| **RFs Relacionados** | RF-004, RF-049 |
| **RNFs Relacionados** | RNF-034 |
| **Regulatory** | Ley 14.346 Art. 5 |

**Métodos públicos:**

```typescript
class LegalHoldValidator {
  async validate(equinoNN: Equino): Promise<Result<void, Error>>;
  private async checkWithHOUSHI(denunciaId: UUID): Promise<Result<DenunciaStatus, Error>>;
  private isLegalHoldResolved(denunciaStatus: DenunciaStatus): boolean;
}
```

---

#### **C-012: RegulatoryValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar identificadores con organismos regulatorios (SENASA, Stud Book) |
| **Dependencias** | SENASA Interface, StudBook Interface |
| **Patrón** | External API validation + circuit breaker + fallback |
| **RFs Relacionados** | RF-078, RF-079 |
| **RNFs Relacionados** | RNF-017, RNF-018 |
| **Regulatory** | SENASA Res. 211/2019 |

**Métodos públicos:**

```typescript
class RegulatoryValidator {
  async validate(identifiers: IdentifierDTO[]): Promise<Result<void, Error>>;
  private async validateWithSENASA(microchip: Microchip): Promise<Result<SENASAResponse, Error>>;
  private async validateWithStudBook(ueln: UELN): Promise<Result<StudBookResponse, Error>>;
  private handleFallback(identifier: IdentifierDTO): void;
}
```

---

#### **C-013: DIDMigrator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Migrator Control |
| **Responsabilidad** | Migrar DID provisional a definitivo con preservación de historial |
| **Dependencias** | DID Resolver Interface, KIZUSHI Interface, Equino entity, HistorialEstados entity |
| **Patrón** | Atomic migration + history preservation |
| **RFs Relacionados** | RF-017, RF-018, RF-020, RF-022 |
| **RNFs Relacionados** | RNF-021 |
| **Regulatory** | W3C DID Core |

**Métodos públicos:**

```typescript
class DIDMigrator {
  async migrate(equinoNN: Equino): Promise<Result<DIDDefinitivo, Error>>;
  private async generateDIDDefinitivo(): Promise<Result<DIDDefinitivo, Error>>;
  private async createDIDDocument(did: DIDDefinitivo): Promise<Result<DIDDocument, Error>>;
  private async publishDIDDocument(did: DIDDefinitivo, document: DIDDocument): Promise<Result<void, Error>>;
  private async preserveDIDProvisional(equinoNN: Equino, didDefinitivo: DIDDefinitivo): Promise<Result<HistorialEstados, Error>>;
}
```

---

#### **C-014: StateTransitionManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Actualizar estado vital de NN a Activo con vinculación de identificadores |
| **Dependencias** | Equino entity, Identificador entity, HistorialEstados entity |
| **Patrón** | Atomic state transition + history recording |
| **RFs Relacionados** | RF-023, RF-024, RF-025 |
| **RNFs Relacionados** | RNF-032 |

**Métodos públicos:**

```typescript
class StateTransitionManager {
  async update(equinoNN: Equino, identifiers: Identificador[]): Promise<Result<void, Error>>;
  private async transitionState(equinoNN: Equino, nuevoEstado: EstadoVital): Promise<Result<void, Error>>;
  private async linkIdentifiers(equinoNN: Equino, identifiers: Identificador[]): Promise<Result<void, Error>>;
  private async recordTransition(equinoNN: Equino, didProvisional: DIDProvisional, didDefinitivo: DIDDefinitivo): Promise<Result<HistorialEstados, Error>>;
  private async incrementVersion(equinoNN: Equino): Promise<Result<void, Error>>;
}
```

---

#### **C-015: AlertCanceller**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Canceller Control |
| **Responsabilidad** | Cancelar alertas de regularización pendientes (30d, 7d, 0d, +7d) |
| **Dependencias** | Alert Scheduler Interface, NOTIFY Interface, AlertaRegularizacion entity |
| **Patrón** | Batch cancellation + async notification |
| **RFs Relacionados** | RF-048 |
| **RNFs Relacionados** | RNF-020 |

**Métodos públicos:**

```typescript
class AlertCanceller {
  async cancel(equinoNNId: UUID): Promise<Result<void, Error>>;
  private async findPendingAlerts(equinoNNId: UUID): Promise<Result<AlertaRegularizacion[], Error>>;
  private async cancelAlerts(alertas: AlertaRegularizacion[]): Promise<Result<void, Error>>;
  private async notifyCancellation(alertas: AlertaRegularizacion[]): Promise<Result<void, Error>>;
}
```

---

#### **C-016: LegalHoldResolver**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Resolver Control |
| **Responsabilidad** | Resolver Legal Hold si la denuncia fue archivada |
| **Dependencias** | HOUSHI Interface, DenunciaAsociada entity, Equino entity |
| **Patrón** | External API validation + atomic resolution |
| **RFs Relacionados** | RF-049, RF-051 |
| **RNFs Relacionados** | RNF-034 |
| **Regulatory** | Ley 14.346 Art. 5 |

**Métodos públicos:**

```typescript
class LegalHoldResolver {
  async resolve(equinoNN: Equino): Promise<Result<void, Error>>;
  private async validateWithHOUSHI(denunciaId: UUID): Promise<Result<DenunciaStatus, Error>>;
  private async deactivateLegalHold(equinoNN: Equino): Promise<Result<void, Error>>;
  private async notifyHOUSHI(equinoNN: Equino): Promise<Result<void, Error>>;
}
```

---

#### **C-020: StakeholderNotifier**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Notifier Control |
| **Responsabilidad** | Notificar a stakeholders (propietario, coordinador, SENASA, Stud Book) |
| **Dependencias** | NOTIFY Interface, SENASA Interface, StudBook Interface, OMOTE Interface |
| **Patrón** | Fan-out notification + circuit breaker |
| **RFs Relacionados** | RF-052 a RF-056 |
| **RNFs Relacionados** | RNF-019 |
| **Regulatory** | SENASA Res. 211/2019 |

**Métodos públicos:**

```typescript
class StakeholderNotifier {
  async notify(equinoNN: Equino, identifiers: Identificador[]): Promise<Result<void, Error>>;
  private async notifyOwner(equinoNN: Equino): Promise<Result<void, Error>>;
  private async notifyCoordinator(equinoNN: Equino): Promise<Result<void, Error>>;
  private async notifySENASA(equinoNN: Equino, microchip: Microchip): Promise<Result<void, Error>>;
  private async notifyStudBook(equinoNN: Equino, ueln: UELN): Promise<Result<void, Error>>;
  private async updatePublicProfile(equinoNN: Equino): Promise<Result<void, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory |
|----|--------|------|----------------|------------------|------------|
| **E-001** | Equino | Aggregate Root | ✅ Sí | RF-001 a RF-090 | Ley 14.346 |
| **E-002** | Identificador | Entity | ❌ No | RF-010, RF-011, RF-024 | ISO 11784/11785, UELN |
| **E-003** | Propietario | Entity | ❌ No | RF-043 | — |
| **E-004** | Genealogia | Entity | ❌ No | RF-074 | — |
| **E-005** | DocumentoEquino | Entity | ❌ No | RF-075 | — |
| **E-006** | HistorialEstados | Entity | ❌ No | RF-004, RF-005 | — |
| **E-007** | AlertaRegularizacion | Entity | ❌ No | RF-048 | — |
| **E-008** | DenunciaAsociada | Entity | ❌ No | RF-049, RF-051 | Ley 14.346 Art. 5 |
| **E-009** | DIDMigracion | Entity | ❌ No | RF-017, RF-018 | W3C DID Core |

### 8.2. Descripción Detallada de Entities

#### **E-001: Equino (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Representar un equino en proceso de regularización de NN a identificado |
| **Invariantes** | INV-UC03-001 a INV-UC03-020 |
| **Relaciones** | 0..* Identificador, 0..* Propietario, 0..1 Genealogia, 0..* DocumentoEquino, 1..* HistorialEstados, 0..* AlertaRegularizacion, 0..1 DenunciaAsociada, 0..1 DIDMigracion |
| **RFs Relacionados** | RF-001 a RF-090 |
| **RNFs Relacionados** | RNF-001 a RNF-070 |
| **Regulatory** | Ley 14.346, SENASA Res. 211/2019, GDPR Art. 25 |

**Métodos públicos:**

```typescript
class Equino extends AggregateRoot<EquinoProps> {
  static regularizar(equinoNN: Equino, command: RegularizarEquinoCommand): Result<Equino, Error>;
  migrarDID(didDefinitivo: DIDDefinitivo): Result<void, Error>;
  vincularIdentificador(id: Identificador): Result<void, Error>;
  actualizarEstadoVital(nuevoEstado: EstadoVital, razon: string): Result<void, Error>;
  cancelarAlertasPendientes(): Result<void, Error>;
  resolverLegalHold(): Result<void, Error>;
  agregarHistorialEstado(historial: HistorialEstados): Result<void, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-006: HistorialEstados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar el historial de transiciones de estado vital del equino, preservando el DID provisional anterior |
| **Invariantes** | INV-HIST-001 a INV-HIST-004 |
| **Relaciones** | Pertenece a 1 Equino, contiene 1 TransicionEstado, preserva 1 DIDProvisional, registra 1 DIDDefinitivo |
| **RFs Relacionados** | RF-004, RF-005 |
| **Regulatory** | GDPR Art. 30 (ROPA), ISO 27001 A.12 |

**Métodos públicos:**

```typescript
class HistorialEstados extends Entity<HistorialEstadosProps> {
  static crear(estadoAnterior: EstadoVital, estadoNuevo: EstadoVital, razon: string): Result<HistorialEstados, Error>;
  esTransicionValida(): boolean;
  preservarDIDProvisional(didProvisional: DIDProvisional): void;
  registrarDIDDefinitivo(didDefinitivo: DIDDefinitivo): void;
}
```

---

#### **E-007: AlertaRegularizacion**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una alerta de regularización pendiente que debe cancelarse durante la regularización |
| **Invariantes** | INV-ALERT-001 a INV-ALERT-004 |
| **Relaciones** | Pertenece a 1 Equino |
| **RFs Relacionados** | RF-048 |

**Métodos públicos:**

```typescript
class AlertaRegularizacion extends Entity<AlertaRegularizacionProps> {
  cancelar(): Result<void, Error>;
  marcarEnviada(): void;
  esPendiente(): boolean;
}
```

---

#### **E-009: DIDMigracion**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar la migración de DID provisional a definitivo con preservación de historial |
| **Invariantes** | INV-DIDMIG-001 a INV-DIDMIG-003 |
| **Relaciones** | Pertenece a 1 Equino, referencia 1 DIDProvisional, genera 1 DIDDefinitivo |
| **RFs Relacionados** | RF-017, RF-018 |
| **Regulatory** | W3C DID Core |

**Métodos públicos:**

```typescript
class DIDMigracion extends Entity<DIDMigracionProps> {
  static crear(didProvisional: DIDProvisional, didDefinitivo: DIDDefinitivo): Result<DIDMigracion, Error>;
  preservarHistorial(): Result<HistorialEstados, Error>;
  publicarEnResolver(): Promise<Result<void, Error>>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory |
|----|-------|------|------------|------------|------------|
| **A-001** | Coordinador de Santuario | Primario (Humano) | Media | 🔴 Crítica | — |
| **A-002** | Veterinario | Primario (Humano) | Baja | 🟠 Alta | — |
| **A-003** | Propietario | Primario (Humano) | Baja | 🟡 Media | — |
| **A-004** | SHUGO IAM | Secundario (Sistema) | Alta | 🔴 Crítica | — |
| **A-005** | KIZUSHI | Secundario (Sistema) | Alta | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-006** | HITO | Secundario (Sistema) | Media | 🟠 Alta | — |
| **A-007** | NOTIFY | Secundario (Sistema) | Media | 🟠 Alta | — |
| **A-008** | HOUSHI | Secundario (Sistema) | Baja | 🟠 Alta | Ley 14.346 Art. 5 |
| **A-009** | OMOTE | Secundario (Sistema) | Baja | 🟡 Media | — |
| **A-010** | SENASA | Secundario (Sistema Externo) | Alta | 🔴 Crítica | SENASA Res. 211/2019 |
| **A-011** | Stud Books | Secundario (Sistema Externo) | Alta | 🟠 Alta | UELN Standard |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC03 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Coordinador → WebForm |
| **R2** | Boundary → Control | ✅ Cumplida | WebForm → RegularizationCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | RegularizationCoordinator → Equino |
| **R4** | Control → Control | ✅ Cumplida | RegularizationCoordinator → DIDMigrator |
| **R5** | Entity → Entity | ✅ Cumplida | Equino → Identificador |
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

title Validación de Reglas BCE — UC03 (疾風)

rectangle "✅ Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(Coordinador → WebForm)" as R1
    rectangle "R2: Boundary → Control\n(WebForm → RegularizationCoordinator)" as R2
    rectangle "R3: Control → Entity\n(RegularizationCoordinator → Equino)" as R3
    rectangle "R4: Control → Control\n(RegularizationCoordinator → DIDMigrator)" as R4
    rectangle "R5: Entity → Entity\n(Equino → Identificador)" as R5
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
| **WebForm (B-001)** | RF-001 a RF-090 | 100% |
| **API Endpoint (B-002)** | RF-001 a RF-090 | 100% |
| **RegularizationCoordinator (C-001)** | RF-001 a RF-090 | 100% |
| **AuthenticationValidator (C-002)** | RF-041 | 1.1% |
| **AuthorizationValidator (C-003)** | RF-042 | 1.1% |
| **OwnerValidator (C-004)** | RF-043 | 1.1% |
| **EquinoValidator (C-005)** | RF-001, RF-002 | 2.2% |
| **DeadlineValidator (C-006)** | RF-003 | 1.1% |
| **LegalHoldValidator (C-007)** | RF-004, RF-049 | 2.2% |
| **IdentifierValidator (C-008)** | RF-005 a RF-007 | 3.3% |
| **MicrochipValidator (C-009)** | RF-005 | 1.1% |
| **UELNValidator (C-010)** | RF-006 | 1.1% |
| **UniquenessChecker (C-011)** | RF-010, RF-011 | 2.2% |
| **RegulatoryValidator (C-012)** | RF-078, RF-079 | 2.2% |
| **DIDMigrator (C-013)** | RF-017, RF-018, RF-020, RF-022 | 4.4% |
| **StateTransitionManager (C-014)** | RF-023, RF-024, RF-025 | 3.3% |
| **AlertCanceller (C-015)** | RF-048 | 1.1% |
| **LegalHoldResolver (C-016)** | RF-049, RF-051 | 2.2% |
| **PersistenceManager (C-017)** | RF-026 a RF-032 | 7.8% |
| **EventPublisher (C-018)** | RF-033 a RF-040 | 8.9% |
| **SealingManager (C-019)** | RF-041 a RF-047 | 7.8% |
| **StakeholderNotifier (C-020)** | RF-052 a RF-056 | 5.6% |
| **Equino (E-001)** | RF-001 a RF-090 | 100% |
| **Identificador (E-002)** | RF-010, RF-011, RF-024 | 3.3% |
| **Propietario (E-003)** | RF-043 | 1.1% |
| **Genealogia (E-004)** | RF-074 | 1.1% |
| **DocumentoEquino (E-005)** | RF-075 | 1.1% |
| **HistorialEstados (E-006)** | RF-004, RF-005 | 2.2% |
| **AlertaRegularizacion (E-007)** | RF-048 | 1.1% |
| **DenunciaAsociada (E-008)** | RF-049, RF-051 | 2.2% |
| **DIDMigracion (E-009)** | RF-017, RF-018 | 2.2% |

### 11.2. Cobertura de Requisitos No Funcionales

| Componente | RNFs Cubiertos | % Cobertura |
|------------|----------------|-------------|
| **WebForm (B-001)** | RNF-041 a RNF-050 | 14.3% |
| **API Endpoint (B-002)** | RNF-001 a RNF-029 | 41.4% |
| **RegularizationCoordinator (C-001)** | RNF-001 a RNF-070 | 100% |
| **AuthenticationValidator (C-002)** | RNF-032 | 1.4% |
| **AuthorizationValidator (C-003)** | RNF-033 | 1.4% |
| **DeadlineValidator (C-006)** | RNF-031 | 1.4% |
| **LegalHoldValidator (C-007)** | RNF-034 | 1.4% |
| **RegulatoryValidator (C-012)** | RNF-017, RNF-018 | 2.9% |
| **DIDMigrator (C-013)** | RNF-021 | 1.4% |
| **StateTransitionManager (C-014)** | RNF-032 | 1.4% |
| **AlertCanceller (C-015)** | RNF-020 | 1.4% |
| **LegalHoldResolver (C-016)** | RNF-034 | 1.4% |
| **PersistenceManager (C-017)** | RNF-014, RNF-032 | 2.9% |
| **EventPublisher (C-018)** | RNF-018 | 1.4% |
| **SealingManager (C-019)** | RNF-067 | 1.4% |
| **StakeholderNotifier (C-020)** | RNF-019 | 1.4% |
| **Equino (E-001)** | RNF-001 a RNF-070 | 100% |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory |
|---------------------------------|----------------|------|------------|
| **Iniciar regularización** | WebForm, API | Boundary | — |
| **Validar autenticación** | AuthenticationValidator | Control | — |
| **Validar permisos** | AuthorizationValidator | Control | — |
| **Validar propietario** | OwnerValidator | Control | — |
| **Validar equino NN** | EquinoValidator | Control | — |
| **Validar deadline** | DeadlineValidator | Control | Ley 14.346 |
| **Validar Legal Hold** | LegalHoldValidator | Control | Ley 14.346 Art. 5 |
| **Validar formato identificadores** | IdentifierValidator, MicrochipValidator, UELNValidator | Control | ISO 11784/11785, UELN |
| **Verificar unicidad** | UniquenessChecker | Control | — |
| **Validar regulatoriamente** | RegulatoryValidator | Control | SENASA Res. 211/2019 |
| **Migrar DID** | DIDMigrator | Control | W3C DID Core |
| **Actualizar estado vital** | StateTransitionManager | Control | — |
| **Cancelar alertas** | AlertCanceller | Control | — |
| **Resolver Legal Hold** | LegalHoldResolver | Control | Ley 14.346 Art. 5 |
| **Persistir en BD** | PersistenceManager | Control | — |
| **Emitir eventos** | EventPublisher | Control | — |
| **Sellar con PQC + LTV** | SealingManager | Control | RFC 3126, RFC 3161 |
| **Notificar stakeholders** | StakeholderNotifier | Control | SENASA Res. 211/2019 |
| **Actualizar perfil público** | StakeholderNotifier → OMOTE | Control + Boundary | — |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 12 | 26.7% |
| **Control** | 28 | 62.2% |
| **Entity** | 5 | 11.1% |
| **TOTAL** | **45** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 10 | 22.2% |
| **Migración** | 3 | 6.7% |
| **Persistencia** | 6 | 13.3% |
| **Notificación** | 5 | 11.1% |
| **Regulatoria** | 4 | 8.9% |
| **Criptográfica** | 3 | 6.7% |
| **Transición de estado** | 2 | 4.4% |
| **Cancelación** | 2 | 4.4% |
| **Resolución** | 2 | 4.4% |
| **Emisión de eventos** | 2 | 4.4% |
| **Otras** | 6 | 13.3% |
| **TOTAL** | **45** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | WebForm, API |
| **ValidatingEquino** | EquinoValidator, Equino entity |
| **ValidatingDeadline** | DeadlineValidator, Equino entity |
| **DeadlineExceeded** | DeadlineValidator, SENASA Interface, KIZUSHI Interface |
| **ValidatingLegalHold** | LegalHoldValidator, HOUSHI Interface, DenunciaAsociada entity |
| **ValidatingIdentifiers** | IdentifierValidator, MicrochipValidator, UELNValidator, Microchip VO, UELN VO |
| **VerifyingUniqueness** | UniquenessChecker, Identificador entity |
| **ValidatingRegulatorily** | RegulatoryValidator, SENASA Interface, StudBook Interface |
| **MigratingDID** | DIDMigrator, DID Resolver Interface, KIZUSHI Interface, DIDProvisional VO, DIDDefinitivo VO, DIDMigracion entity |
| **UpdatingState** | StateTransitionManager, Equino entity, Identificador entity, EstadoVital VO, TransicionEstado VO, HistorialEstados entity |
| **CancellingAlerts** | AlertCanceller, Alert Scheduler Interface, NOTIFY Interface, AlertaRegularizacion entity |
| **ResolvingLegalHold** | LegalHoldResolver, HOUSHI Interface, DenunciaAsociada entity |
| **Persisting** | PersistenceManager, Equino entity, Identificador entity, Propietario entity, HistorialEstados entity, AlertaRegularizacion entity, DenunciaAsociada entity, DIDMigracion entity |
| **EmittingEvents** | EventPublisher, Kafka, EquinoRegularizado event, DIDMigrado event, LegalHoldResuelto event, AlertasCanceladas event |
| **Sealing** | SealingManager, KIZUSHI Interface, FirmaHibrida VO |
| **NotifyingStakeholders** | StakeholderNotifier, NOTIFY Interface, SENASA Interface, StudBook Interface, OMOTE Interface |
| **UpdatingPublicProfile** | StakeholderNotifier, OMOTE Interface, Equino entity |
| **Completed** | API, NOTIFY Interface, KIZUSHI Interface |
| **Failed** | API, KIZUSHI Interface |
| **EventPending** | EventPublisher, KIZUSHI Interface |
| **LegalHoldPending** | LegalHoldResolver, HOUSHI Interface |
| **DLQ** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 22 |
| **Estados cubiertos por componentes** | 22 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 2 (DeadlineExceeded, ValidatingLegalHold) |
| **Estados de migración** | 1 (MigratingDID) |
| **Estados de transición** | 1 (UpdatingState) |
| **Estados de notificación** | 2 (NotifyingStakeholders, UpdatingPublicProfile) |
| **Estados con múltiples componentes** | 18 |
| **Estados con un solo componente** | 4 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Regularización Exitosa Completa (Happy Path)

```
Coordinador → WebForm: Inicia regularización
WebForm → API: POST /v1/equinos/nn/{id}/regularizar
API → RegularizationCoordinator: regularizarEquinoNN(command)

RegularizationCoordinator → AuthenticationValidator: validateToken(token)
AuthenticationValidator → SHUGO Interface: introspectToken(token)
SHUGO Interface → SHUGO IAM: OIDC introspection
SHUGO IAM → AuthenticationValidator: Claims válidos
AuthenticationValidator → RegularizationCoordinator: Token válido

RegularizationCoordinator → AuthorizationValidator: checkPermission(claims)
AuthorizationValidator → SHUGO Interface: evaluatePolicies(claims)
SHUGO Interface → SHUGO IAM: OPA/Rego evaluation
SHUGO IAM → AuthorizationValidator: Allow decision
AuthorizationValidator → RegularizationCoordinator: Permisos OK

RegularizationCoordinator → OwnerValidator: validateOwner(actorDID, equinoNNId)
OwnerValidator → HITO Interface: validateOwner(actorDID)
HITO Interface → HITO: REST call
HITO → OwnerValidator: Owner válido
OwnerValidator → RegularizationCoordinator: Propietario OK

RegularizationCoordinator → EquinoValidator: validateEquinoNN(equinoNNId)
EquinoValidator → Equino: findById(equinoNNId)
Equino → EquinoValidator: Equino NN encontrado
EquinoValidator → Equino: validateEstadoVital(NN)
Equino → EquinoValidator: Estado es NN
EquinoValidator → RegularizationCoordinator: Equino válido

RegularizationCoordinator → DeadlineValidator: validateDeadline(equinoNN)
DeadlineValidator → DeadlineValidator: calculateDeadline(fechaRegistro)
DeadlineValidator → DeadlineValidator: isDeadlineExceeded()
DeadlineValidator → RegularizationCoordinator: Deadline vigente

RegularizationCoordinator → LegalHoldValidator: validateLegalHold(equinoNN)
LegalHoldValidator → HOUSHI Interface: validateDenuncia(denunciaId)
HOUSHI Interface → HOUSHI: REST call
HOUSHI → LegalHoldValidator: Denuncia archivada
LegalHoldValidator → RegularizationCoordinator: Legal Hold resuelto

RegularizationCoordinator → IdentifierValidator: validateIdentifiers(identifiers)
IdentifierValidator → MicrochipValidator: validate(microchip)
MicrochipValidator → MicrochipValidator: validateFormat(ISO 11784/11785)
MicrochipValidator → MicrochipValidator: validateChecksumLuhn()
MicrochipValidator → IdentifierValidator: Microchip válido
IdentifierValidator → UELNValidator: validate(ueln)
UELNValidator → UELNValidator: validateFormat(15 chars)
UELNValidator → IdentifierValidator: UELN válido
IdentifierValidator → RegularizationCoordinator: Identificadores válidos

RegularizationCoordinator → UniquenessChecker: checkUniqueness(identifiers)
UniquenessChecker → Identificador: findByMicrochip(microchip)
Identificador → UniquenessChecker: Sin duplicados
UniquenessChecker → Identificador: findByUELN(ueln)
Identificador → UniquenessChecker: Sin duplicados
UniquenessChecker → RegularizationCoordinator: Sin duplicados

RegularizationCoordinator → RegulatoryValidator: validateRegulatorily(identifiers)
RegulatoryValidator → SENASA Interface: validateMicrochip(microchip)
SENASA Interface → SENASA: REST call
SENASA → RegulatoryValidator: Microchip válido
RegulatoryValidator → StudBook Interface: validateUELN(ueln)
StudBook Interface → StudBook: REST call
StudBook → RegulatoryValidator: UELN válido
RegulatoryValidator → RegularizationCoordinator: Validación regulatoria OK

RegularizationCoordinator → DIDMigrator: migrateDID(equinoNN)
DIDMigrator → DIDMigrator: generateDIDDefinitivo()
DIDMigrator → DIDMigrator: createDIDDocument(didDefinitivo)
DIDMigrator → DID Resolver Interface: publishDIDDocument(didDefinitivo, document)
DID Resolver Interface → KIZUSHI: DID Protocol call
KIZUSHI → DID Resolver Interface: Confirmación
DID Resolver Interface → DIDMigrator: DID publicado
DIDMigrator → DIDMigrator: preserveDIDProvisional(equinoNN, didDefinitivo)
DIDMigrator → HistorialEstados: create(estadoAnterior, estadoNuevo, razon)
HistorialEstados → DIDMigrator: Historial creado
DIDMigrator → RegularizationCoordinator: DID migrado

RegularizationCoordinator → StateTransitionManager: updateState(equinoNN, identifiers)
StateTransitionManager → Equino: transitionState(NN, Activo)
Equino → StateTransitionManager: Estado actualizado
StateTransitionManager → Equino: linkIdentifiers(identifiers)
Equino → StateTransitionManager: Identificadores vinculados
StateTransitionManager → Equino: incrementVersion()
Equino → StateTransitionManager: Versión incrementada
StateTransitionManager → RegularizationCoordinator: Estado actualizado

RegularizationCoordinator → AlertCanceller: cancelAlerts(equinoNNId)
AlertCanceller → Alert Scheduler Interface: findPendingAlerts(equinoNNId)
Alert Scheduler Interface → AlertCanceller: 4 alertas pendientes
AlertCanceller → Alert Scheduler Interface: cancelAlerts(alertas)
Alert Scheduler Interface → NOTIFY Interface: Event call
NOTIFY Interface → AlertCanceller: Alertas canceladas
AlertCanceller → RegularizationCoordinator: Alertas canceladas

RegularizationCoordinator → LegalHoldResolver: resolveLegalHold(equinoNN)
LegalHoldResolver → HOUSHI Interface: validateDenunciaArchived(denunciaId)
HOUSHI Interface → HOUSHI: REST call
HOUSHI → LegalHoldResolver: Denuncia archivada
LegalHoldResolver → DenunciaAsociada: deactivateLegalHold()
DenunciaAsociada → LegalHoldResolver: Legal Hold desactivado
LegalHoldResolver → HOUSHI Interface: notifyResolution(equinoNNId)
HOUSHI Interface → HOUSHI: REST call
HOUSHI → LegalHoldResolver: Confirmación
LegalHoldResolver → RegularizationCoordinator: Legal Hold resuelto

RegularizationCoordinator → PersistenceManager: persistData(equinoNN, identifiers)
PersistenceManager → Equino: update()
Equino → PersistenceManager: Equino actualizado
PersistenceManager → Identificador: create()
Identificador → PersistenceManager: Identificador creado
PersistenceManager → Propietario: update()
Propietario → PersistenceManager: Propietario actualizado
PersistenceManager → HistorialEstados: create()
HistorialEstados → PersistenceManager: Historial creado
PersistenceManager → AlertaRegularizacion: cancel()
AlertaRegularizacion → PersistenceManager: Alerta cancelada
PersistenceManager → DenunciaAsociada: update()
DenunciaAsociada → PersistenceManager: Denuncia actualizada
PersistenceManager → DIDMigracion: create()
DIDMigracion → PersistenceManager: Migración creada
PersistenceManager → RegularizationCoordinator: Datos persistidos

RegularizationCoordinator → EventPublisher: publishEvents(equinoNN)
EventPublisher → Kafka: publish(EquinoRegularizado)
Kafka → EventPublisher: Ack
EventPublisher → Kafka: publish(DIDMigrado)
Kafka → EventPublisher: Ack
EventPublisher → Kafka: publish(LegalHoldResuelto)
Kafka → EventPublisher: Ack
EventPublisher → Kafka: publish(AlertasCanceladas)
Kafka → EventPublisher: Ack
EventPublisher → RegularizationCoordinator: Eventos publicados

RegularizationCoordinator → SealingManager: sealEvents(events)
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
SealingManager → RegularizationCoordinator: Eventos sellados

RegularizationCoordinator → StakeholderNotifier: notifyStakeholders(equinoNN, identifiers)
StakeholderNotifier → NOTIFY Interface: notifyOwner(equinoNN)
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → StakeholderNotifier: Ack
StakeholderNotifier → NOTIFY Interface: notifyCoordinator(equinoNN)
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → StakeholderNotifier: Ack
StakeholderNotifier → SENASA Interface: notifyRegularization(equinoNN, microchip)
SENASA Interface → SENASA: REST call
SENASA → StakeholderNotifier: Confirmación
StakeholderNotifier → StudBook Interface: notifyRegularization(equinoNN, ueln)
StudBook Interface → StudBook: REST call
StudBook → StakeholderNotifier: Confirmación
StakeholderNotifier → OMOTE Interface: updatePublicProfile(equinoNN)
OMOTE Interface → OMOTE: REST call
OMOTE → StakeholderNotifier: Perfil actualizado
StakeholderNotifier → RegularizationCoordinator: Stakeholders notificados

RegularizationCoordinator → API: return EquinoRegularizadoResponse
API → WebForm: HTTP 200 OK + response
WebForm → Coordinador: Muestra confirmación con DID definitivo
```

**Duración total estimada:** ~2500ms (p50), ~4500ms (p95)

---

### 14.2. Flujo 2: Regularización con Deadline Vencido

```
Coordinador → WebForm: Inicia regularización
WebForm → API: POST /v1/equinos/nn/{id}/regularizar
API → RegularizationCoordinator: regularizarEquinoNN(command)

RegularizationCoordinator → EquinoValidator: validateEquinoNN(equinoNNId)
EquinoValidator → Equino: findById(equinoNNId)
Equino → EquinoValidator: Equino NN encontrado
EquinoValidator → RegularizationCoordinator: Equino válido

RegularizationCoordinator → DeadlineValidator: validateDeadline(equinoNN)
DeadlineValidator → DeadlineValidator: calculateDeadline(fechaRegistro)
DeadlineValidator → DeadlineValidator: isDeadlineExceeded()
DeadlineValidator → RegularizationCoordinator: Deadline vencido

RegularizationCoordinator → SENASA Interface: notifyDeadlineExceeded(equinoNN)
SENASA Interface → SENASA: REST call
SENASA → RegularizationCoordinator: Notificación enviada

RegularizationCoordinator → KIZUSHI Interface: logNonCompliance(equinoNN)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → RegularizationCoordinator: Log creado

RegularizationCoordinator → Equino: updateEstadoVital(NoRegularizado)
Equino → RegularizationCoordinator: Estado actualizado

RegularizationCoordinator → API: return HTTP 422 DEADLINE_EXCEEDED
API → WebForm: HTTP 422 + error details
WebForm → Coordinador: Muestra error de deadline vencido
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

### 14.3. Flujo 3: Regularización con Legal Hold Activo

```
Coordinador → WebForm: Inicia regularización
WebForm → API: POST /v1/equinos/nn/{id}/regularizar
API → RegularizationCoordinator: regularizarEquinoNN(command)

RegularizationCoordinator → EquinoValidator: validateEquinoNN(equinoNNId)
EquinoValidator → Equino: findById(equinoNNId)
Equino → EquinoValidator: Equino NN encontrado
EquinoValidator → RegularizationCoordinator: Equino válido

RegularizationCoordinator → DeadlineValidator: validateDeadline(equinoNN)
DeadlineValidator → RegularizationCoordinator: Deadline vigente

RegularizationCoordinator → LegalHoldValidator: validateLegalHold(equinoNN)
LegalHoldValidator → HOUSHI Interface: validateDenuncia(denunciaId)
HOUSHI Interface → HOUSHI: REST call
HOUSHI → LegalHoldValidator: Denuncia activa (no archivada)
LegalHoldValidator → RegularizationCoordinator: Legal Hold activo sin resolver

RegularizationCoordinator → API: return HTTP 403 LEGAL_HOLD_ACTIVE
API → WebForm: HTTP 403 + error details
WebForm → Coordinador: Muestra error de Legal Hold activo
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

### 14.4. Flujo 4: Regularización con SENASA/Stud Book Caídos

```
Coordinador → WebForm: Inicia regularización
WebForm → API: POST /v1/equinos/nn/{id}/regularizar
API → RegularizationCoordinator: regularizarEquinoNN(command)

RegularizationCoordinator → EquinoValidator: validateEquinoNN(equinoNNId)
... (validaciones previas exitosas) ...

RegularizationCoordinator → RegulatoryValidator: validateRegulatorily(identifiers)
RegulatoryValidator → SENASA Interface: validateMicrochip(microchip)
SENASA Interface → SENASA: REST call
SENASA → SENASA Interface: Timeout > 2000ms
SENASA Interface → RegulatoryValidator: SENASA no disponible
RegulatoryValidator → RegulatoryValidator: activateCircuitBreaker(SENASA)
RegulatoryValidator → RegulatoryValidator: handleFallback(microchip)
RegulatoryValidator → StudBook Interface: validateUELN(ueln)
StudBook Interface → StudBook: REST call
StudBook → StudBook Interface: UELN válido
StudBook Interface → RegulatoryValidator: UELN válido
RegulatoryValidator → RegularizationCoordinator: Validación parcial (SENASA flagged)

... (continúa flujo normal con flag pending_senasa_verification) ...
```

**Duración total estimada:** ~4500ms (p50), ~6500ms (p95)

---

### 14.5. Flujo 5: Regularización con KIZUSHI Caído

```
Coordinador → WebForm: Inicia regularización
WebForm → API: POST /v1/equinos/nn/{id}/regularizar
API → RegularizationCoordinator: regularizarEquinoNN(command)

... (flujos 1-4 exitosos hasta Persisting) ...

RegularizationCoordinator → EventPublisher: publishEvents(equinoNN)
EventPublisher → Kafka: publish(EquinoRegularizado)
Kafka → EventPublisher: Ack
EventPublisher → RegularizationCoordinator: Eventos publicados

RegularizationCoordinator → SealingManager: sealEvents(events)
SealingManager → KIZUSHI Interface: sealWithPQC(event)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → KIZUSHI Interface: Timeout > 1000ms
KIZUSHI Interface → SealingManager: KIZUSHI no disponible
SealingManager → SealingManager: bufferEvent(event)
SealingManager → SealingManager: retryWithBackoff(3 attempts)
SealingManager → KIZUSHI Interface: retrySeal(event)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → KIZUSHI Interface: Timeout
KIZUSHI Interface → SealingManager: KIZUSHI no disponible
SealingManager → SealingManager: sendToDLQ(event)
SealingManager → SealingManager: alertSRETeam(PagerDuty)
SealingManager → RegularizationCoordinator: Evento en DLQ

RegularizationCoordinator → API: return HTTP 202 EVENT_PENDING
API → WebForm: HTTP 202 + event_pending details
WebForm → Coordinador: Muestra "Regularización exitosa, evento pendiente de sellado"
```

**Duración total estimada:** ~3500ms (p50), ~5500ms (p95)

---

### 14.6. Flujo 6: Regularización con HOUSHI Caído (Legal Hold Pending)

```
Coordinador → WebForm: Inicia regularización
WebForm → API: POST /v1/equinos/nn/{id}/regularizar
API → RegularizationCoordinator: regularizarEquinoNN(command)

... (flujos 1-5 exitosos hasta ResolvingLegalHold) ...

RegularizationCoordinator → LegalHoldResolver: resolveLegalHold(equinoNN)
LegalHoldResolver → HOUSHI Interface: validateDenunciaArchived(denunciaId)
HOUSHI Interface → HOUSHI: REST call
HOUSHI → HOUSHI Interface: Timeout > 2000ms
HOUSHI Interface → LegalHoldResolver: HOUSHI no disponible
LegalHoldResolver → LegalHoldResolver: activateCircuitBreaker(HOUSHI)
LegalHoldResolver → RegularizationCoordinator: HOUSHI no disponible

RegularizationCoordinator → API: return HTTP 202 LEGAL_HOLD_PENDING
API → WebForm: HTTP 202 + legal_hold_pending details
WebForm → Coordinador: Muestra "Regularización exitosa, Legal Hold pendiente de resolución manual"

RegularizationCoordinator → NOTIFY Interface: notifyLegalCounsel(equinoNN)
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → RegularizationCoordinator: Notificación enviada
```

**Duración total estimada:** ~4000ms (p50), ~6000ms (p95)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Componente

| Componente | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|------------|----------------------|----------------------------|
| **WebForm (B-001)** | Input validation, CSRF tokens, HTTPS | XSS, CSRF |
| **API Endpoint (B-002)** | Rate limiting, WAF, JWT validation, PQC signatures | DoS, spoofing, tampering |
| **AuthenticationValidator (C-002)** | Token validation, MFA check | Spoofing |
| **AuthorizationValidator (C-003)** | RBAC + ABAC + ReBAC, SoD check | Elevation of privilege |
| **DeadlineValidator (C-006)** | Date validation, timezone handling | Tampering |
| **LegalHoldValidator (C-007)** | HOUSHI API validation, ZKP check | Spoofing, tampering |
| **RegulatoryValidator (C-012)** | Circuit breakers, fallback validation | DoS, information disclosure |
| **DIDMigrator (C-013)** | UUID v4 entropy, key generation | Spoofing |
| **StateTransitionManager (C-014)** | State machine validation, version check | Tampering |
| **PersistenceManager (C-017)** | ACID transactions, encryption at rest | Tampering |
| **EventPublisher (C-018)** | Idempotency keys, at-least-once delivery | Repudiation |
| **SealingManager (C-019)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **StakeholderNotifier (C-020)** | Notification encryption, access control | Information disclosure |
| **Equino (E-001)** | Invariantes de dominio, versionado | Tampering |
| **HistorialEstados (E-006)** | Inmutabilidad, audit trail | Tampering, repudiation |
| **DIDMigracion (E-009)** | DID validation, history preservation | Spoofing, tampering |

### 15.2. Privacidad por Componente

| Componente | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|------------|------------------|----------------------|------------------------|
| **WebForm (B-001)** | Datos del equino, actor | 🟡 Confidencial | Input validation, encryption in transit |
| **API Endpoint (B-002)** | Todos los datos del request | 🟠 Restringido | PII masking in logs, encryption |
| **LegalHoldValidator (C-007)** | Datos de denuncia | 🔴 Crítico | ZKP proofs, access control |
| **RegulatoryValidator (C-012)** | Microchip, UELN | 🟠 Restringido | Hash in logs, minimal disclosure |
| **DIDMigrator (C-013)** | DID provisional y definitivo | 🟢 Público | Public identifiers |
| **PersistenceManager (C-017)** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **EventPublisher (C-018)** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **SealingManager (C-019)** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **StakeholderNotifier (C-020)** | Notificaciones | 🟡 Confidencial | Encryption, minimal disclosure |
| **Equino (E-001)** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **HistorialEstados (E-006)** | DID provisional, transiciones | 🟡 Confidencial | Access control, audit trail |
| **DIDMigracion (E-009)** | DID provisional y definitivo | 🟢 Público | Public identifiers |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Componentes Afectados |
|---------|----------------|----------------------|
| **Autenticación** | OAuth 2.0 + MFA | B-001, B-002, C-002 |
| **Autorización** | RBAC + ABAC + ReBAC | C-003 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | E-001 a E-009 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | C-019, E-005 |
| **Audit trail** | KIZUSHI WORM | C-019, B-004 |
| **Rate limiting** | Per tenant + endpoint | B-002 |
| **Input validation** | JSON Schema + custom | C-008, C-009, C-010 |
| **Output sanitization** | PII masking | C-020, B-008 |
| **Secret management** | KMS + HSM | C-013, C-019 |
| **Regulatory compliance** | Ley 14.346, SENASA | C-006, C-007, C-012, C-016, C-020 |
| **Legal Hold enforcement** | HOUSHI validation | C-007, C-016 |
| **Deadline enforcement** | Date validation | C-006 |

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
| **HOUSHI Interface (B-007)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **OMOTE Interface (B-008)** | 200ms | 400ms | 500ms | < 500ms |
| **SENASA Interface (B-009)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **StudBook Interface (B-010)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DID Resolver Interface (B-011)** | 200ms | 400ms | 500ms | < 500ms |
| **Alert Scheduler Interface (B-012)** | 100ms | 180ms | 200ms | < 200ms |
| **RegularizationCoordinator (C-001)** | 2000ms | 3500ms | 4500ms | < 3000ms |
| **AuthenticationValidator (C-002)** | 5ms | 10ms | 20ms | < 50ms |
| **AuthorizationValidator (C-003)** | 20ms | 40ms | 50ms | < 50ms |
| **OwnerValidator (C-004)** | 50ms | 90ms | 100ms | < 100ms |
| **EquinoValidator (C-005)** | 20ms | 25ms | 30ms | < 30ms |
| **DeadlineValidator (C-006)** | 2ms | 4ms | 5ms | < 5ms |
| **LegalHoldValidator (C-007)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **IdentifierValidator (C-008)** | 5ms | 8ms | 10ms | < 10ms |
| **MicrochipValidator (C-009)** | 2ms | 4ms | 5ms | < 5ms |
| **UELNValidator (C-010)** | 2ms | 4ms | 5ms | < 5ms |
| **UniquenessChecker (C-011)** | 10ms | 18ms | 20ms | < 20ms |
| **RegulatoryValidator (C-012)** | 1500ms | 1800ms | 2000ms | < 2000ms |
| **DIDMigrator (C-013)** | 100ms | 130ms | 150ms | < 150ms |
| **StateTransitionManager (C-014)** | 5ms | 9ms | 10ms | < 10ms |
| **AlertCanceller (C-015)** | 150ms | 180ms | 200ms | < 200ms |
| **LegalHoldResolver (C-016)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **PersistenceManager (C-017)** | 60ms | 75ms | 80ms | < 80ms |
| **EventPublisher (C-018)** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager (C-019)** | 300ms | 450ms | 500ms | < 500ms |
| **StakeholderNotifier (C-020)** | 300ms | 450ms | 500ms | < 500ms |

### 16.2. Bottlenecks Identificados

| Bottleneck | Componente | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Validación Legal Hold (HOUSHI)** | C-007 | API externa lenta | Circuit breaker + fallback manual | Integration Lead |
| **Validación SENASA** | C-012 | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Validación Stud Book** | C-012 | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Migración de DID** | C-013 | KIZUSHI WORM storage | Async + buffer | SRE Lead |
| **Sellado PQC** | C-019 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | C-020 | APIs externas lentas | Async + retry | Integration Lead |
| **Transacción ACID compleja** | C-017 | 6 operaciones en paralelo | Optimistic locking | DBA Lead |
| **Resolución de Legal Hold** | C-016 | HOUSHI API lenta | Circuit breaker + fallback manual | Integration Lead |

### 16.3. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de autenticación** | C-002 | -80% latencia | SHUGO token cache (5 min TTL) |
| **Cache de propietario** | C-004 | -90% latencia | HITO cache (15 min TTL) |
| **Validaciones en paralelo** | C-012 | -50% latencia | Fork SENASA + Stud Book |
| **Generación de DID en paralelo** | C-013 | -30% latencia | UUID + DID + Document en paralelo |
| **Cancelación de alertas en batch** | C-015 | -40% latencia | Batch de 4 alertas |
| **Persistencia en paralelo** | C-017 | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | C-018 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | C-019 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | C-020 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | C-007, C-012, C-016 | Previene cascading failures | Resilience4j |

---

## 17. Consideraciones Regulatorias y de Compliance

### 17.1. Componentes Regulatorios

| Componente | Regulación | Requisito | Implementación |
|------------|-----------|-----------|----------------|
| **DeadlineValidator (C-006)** | Ley 14.346, SENASA Res. 211/2019 | Regularización en 90 días | Date validation + alert |
| **LegalHoldValidator (C-007)** | Ley 14.346 Art. 5 | Resolución de denuncias | HOUSHI API validation |
| **RegulatoryValidator (C-012)** | SENASA Res. 211/2019 | Validación de microchip/UELN | SENASA/Stud Book APIs |
| **StakeholderNotifier (C-020)** | SENASA Res. 211/2019 | Notificación de regularización | SENASA/Stud Book API calls |
| **SealingManager (C-019)** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |
| **HistorialEstados (E-006)** | GDPR Art. 30, ISO 27001 A.12 | Audit trail inmutable | KIZUSHI WORM + PQC |

### 17.2. Compliance Checklist

| Requisito | Componente | Verificación |
|-----------|-----------|--------------|
| **Ley 14.346 Art. 3: Identificación obligatoria** | RegulatoryValidator (C-012) | Integration test |
| **Ley 14.346 Art. 5: Denuncias de maltrato** | LegalHoldValidator (C-007), LegalHoldResolver (C-016) | Legal audit |
| **Regularización en 90 días** | DeadlineValidator (C-006) | Compliance test |
| **Notificación a SENASA** | StakeholderNotifier (C-020) | Integration test |
| **Trazabilidad completa** | HistorialEstados (E-006), SealingManager (C-019) | Audit trail verification |
| **GDPR Art. 25: Privacy by Design** | Todos los componentes | Privacy audit |
| **GDPR Art. 30: ROPA** | HistorialEstados (E-006), SealingManager (C-019) | Compliance audit |
| **GDPR Art. 32: Seguridad** | SealingManager (C-019), PersistenceManager (C-017) | Security audit |
| **RFC 3126: Long-Term Validation** | SealingManager (C-019) | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager (C-019) | Crypto audit |
| **W3C DID Core: Identidad descentralizada** | DIDMigrator (C-013) | W3C compliance |
| **ISO 27001: Gestión de seguridad** | Todos los componentes | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos los componentes | External audit |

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
| **WebForm (B-001)** | RF-001 a RF-090 | RNF-041 a RNF-050 | BR-UMA-001 a BR-018 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-E-01 |
| **API Endpoint (B-002)** | RF-001 a RF-090 | RNF-001 a RNF-029 | BR-UMA-001 a BR-018 | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | UMA-03-T-I-01 |
| **RegularizationCoordinator (C-001)** | RF-001 a RF-090 | RNF-001 a RNF-070 | BR-UMA-001 a BR-018 | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | UMA-03-T-I-01 |
| **AuthenticationValidator (C-002)** | RF-041 | RNF-032 | — | SHUGO KAGI | — | UMA-03-T-S-01 |
| **AuthorizationValidator (C-003)** | RF-042 | RNF-033 | — | SHUGO TORII | — | UMA-03-T-S-02 |
| **OwnerValidator (C-004)** | RF-043 | RNF-033 | — | HITO API | — | UMA-03-T-I-01 |
| **EquinoValidator (C-005)** | RF-001, RF-002 | RNF-031 | BR-UMA-001, BR-002 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-01, U-02 |
| **DeadlineValidator (C-006)** | RF-003 | RNF-031 | BR-UMA-012 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-03 |
| **LegalHoldValidator (C-007)** | RF-004, RF-049 | RNF-034 | BR-UMA-040 | HOUSHI API | — | UMA-03-T-S-03 |
| **IdentifierValidator (C-008)** | RF-005 a RF-007 | RNF-031 | BR-UMA-003, BR-004 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-04, U-05 |
| **MicrochipValidator (C-009)** | RF-005 | RNF-031 | BR-UMA-003 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-04 |
| **UELNValidator (C-010)** | RF-006 | RNF-031 | BR-UMA-004 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-05 |
| **UniquenessChecker (C-011)** | RF-010, RF-011 | RNF-017 | BR-UMA-006, BR-007 | — | — | UMA-03-T-I-03, I-04 |
| **RegulatoryValidator (C-012)** | RF-078, RF-079 | RNF-017, RNF-018 | SENASA Res. 211/2019 | SENASA API, StudBook API | — | UMA-03-T-I-12, I-13 |
| **DIDMigrator (C-013)** | RF-017, RF-018, RF-020, RF-022 | RNF-021 | BR-UMA-009 | DID Resolver API | DIDMigrado | UMA-03-T-U-08 |
| **StateTransitionManager (C-014)** | RF-023, RF-024, RF-025 | RNF-032 | BR-UMA-011 | — | EquinoRegularizado | UMA-03-T-U-09 |
| **AlertCanceller (C-015)** | RF-048 | RNF-020 | BR-UMA-013 | Alert Scheduler API | AlertasCanceladas | UMA-03-T-I-14 |
| **LegalHoldResolver (C-016)** | RF-049, RF-051 | RNF-034 | BR-UMA-040 | HOUSHI API | LegalHoldResuelto | UMA-03-T-S-04 |
| **PersistenceManager (C-017)** | RF-026 a RF-032 | RNF-014, RNF-032 | — | — | — | UMA-03-T-I-02 |
| **EventPublisher (C-018)** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegularizado, DIDMigrado | UMA-03-T-I-08 |
| **SealingManager (C-019)** | RF-041 a RF-047 | RNF-067 | — | KIZUSHI API | EventSealed | UMA-03-T-I-10 |
| **StakeholderNotifier (C-020)** | RF-052 a RF-056 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, StudBook, OMOTE APIs | — | UMA-03-T-I-12, I-13, I-15 |
| **Equino (E-001)** | RF-001 a RF-090 | RNF-001 a RNF-070 | BR-UMA-001 a BR-018 | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | UMA-03-T-* |
| **Identificador (E-002)** | RF-010, RF-011, RF-024 | RNF-027 a RNF-037 | BR-UMA-002 a BR-007 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-I-* |
| **Propietario (E-003)** | RF-043 | RNF-029 a RNF-030 | BR-UMA-026 a BR-030 | HITO API | — | UMA-03-T-I-* |
| **Genealogia (E-004)** | RF-074 | RNF-027 a RNF-037 | BR-UMA-021 a BR-025 | PUT /v1/equinos/nn/{id}/genealogia | — | UMA-03-T-I-* |
| **DocumentoEquino (E-005)** | RF-075 | RNF-027 a RNF-037 | BR-UMA-031 a BR-035 | POST /v1/equinos/nn/{id}/documentos | — | UMA-03-T-I-* |
| **HistorialEstados (E-006)** | RF-004, RF-005 | RNF-067 | BR-UMA-009, BR-018 | — | DIDMigrado | UMA-03-T-U-* |
| **AlertaRegularizacion (E-007)** | RF-048 | RNF-020 | BR-UMA-012, BR-013 | Alert Scheduler API | AlertasCanceladas | UMA-03-T-I-* |
| **DenunciaAsociada (E-008)** | RF-049, RF-051 | RNF-034 | BR-UMA-040 | HOUSHI API | LegalHoldResuelto | UMA-03-T-S-* |
| **DIDMigracion (E-009)** | RF-017, RF-018 | RNF-021 | BR-UMA-009 | DID Resolver API | DIDMigrado | UMA-03-T-U-* |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-UC03-001: Orchestrator Pattern con RegularizationCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de regularización tiene 20+ pasos secuenciales con dependencias complejas, incluyendo validaciones regulatorias y migración de DID.
- **Decisión:** Usar RegularizationCoordinator como orchestrator central en lugar de choreography distribuida.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-UC03-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de deadline, Legal Hold, identificadores, microchip, UELN y regulatoria son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión:** Separar en 7 Validators independientes en lugar de un solo Validator.
- **Consecuencias:**
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-UC03-003: DIDMigrator como Control Dedicado para Migración de Identidad

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID provisional a definitivo es una operación crítica que requiere preservación de historial y publicación en resolver.
- **Decisión:** Modelar DIDMigrator como control separado con responsabilidad exclusiva de migración de DID.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Migración puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategia de migración
  - ⚠️ Dependencia de KIZUSHI DID Resolver
  - ⚠️ Requiere preservación de historial
  - ⚠️ Necesita validación de unicidad de DID definitivo

### 19.4. ADR-RD-UC03-004: StateTransitionManager como Control Dedicado para Transición de Estado

- **Estado**: ✅ Accepted
- **Contexto:** La transición de estado vital de NN a Activo debe ser atómica con la vinculación de identificadores y el registro en historial.
- **Decisión:** Modelar StateTransitionManager como control separado con responsabilidad exclusiva de transición de estado.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Transición atómica garantizada
  - ✅ Historial de transiciones completo
  - ⚠️ Complejidad de validación de transiciones
  - ⚠️ Requiere integración con máquina de estados
  - ⚠️ Necesita versionado optimistic locking

### 19.5. ADR-RD-UC03-005: AlertCanceller como Control Dedicado para Cancelación de Alertas

- **Estado**: ✅ Accepted
- **Contexto:** Las 4 alertas escalonadas (30d, 7d, 0d, +7d) deben cancelarse automáticamente durante la regularización.
- **Decisión:** Modelar AlertCanceller como control separado con responsabilidad exclusiva de cancelación de alertas.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cancelación en batch eficiente
  - ✅ Notificación de cancelación a stakeholders
  - ⚠️ Dependencia de Alert Scheduler
  - ⚠️ Requiere integración con NOTIFY
  - ⚠️ Necesita logging de cancelación

### 19.6. ADR-RD-UC03-006: LegalHoldResolver como Control Dedicado para Resolución de Legal Hold

- **Estado**: ✅ Accepted
- **Contexto:** El Legal Hold debe resolverse automáticamente si la denuncia fue archivada, pero requiere validación con HOUSHI.
- **Decisión:** Modelar LegalHoldResolver como control separado con responsabilidad exclusiva de resolución de Legal Hold.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Validación con HOUSHI explícita
  - ✅ Resolución automática cuando es posible
  - ⚠️ Dependencia de HOUSHI API
  - ⚠️ Requiere fallback manual si HOUSHI falla
  - ⚠️ Necesita coordinación con Legal Counsel

### 19.7. ADR-RD-UC03-007: RegulatoryValidator con Fallback Graceful

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son obligatorias regulatoriamente, pero las APIs externas pueden fallar.
- **Decisión:** Modelar RegulatoryValidator con fallback graceful: si la API falla, continuar con validación local + flag para verificación posterior.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Regularización no bloqueada
  - ⚠️ Posible regularización sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 19.8. ADR-RD-UC03-008: StakeholderNotifier con Fan-out de Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere notificaciones a múltiples stakeholders (propietario, coordinador, SENASA, Stud Book, OMOTE).
- **Decisión:** Modelar StakeholderNotifier como control con fan-out de notificaciones en paralelo.
- **Consecuencias:**
  - ✅ Notificaciones rápidas y eficientes
  - ✅ Manejo independiente de fallos por stakeholder
  - ✅ Trazabilidad de notificaciones enviadas
  - ⚠️ Complejidad de manejo de fallos parciales
  - ⚠️ Requiere idempotency para retries
  - ⚠️ Necesita logging de cada notificación

### 19.9. ADR-RD-UC03-009: HistorialEstados como Entity para Preservación de DID Provisional

- **Estado**: ✅ Accepted
- **Contexto:** El DID provisional debe preservarse en el historial de transiciones para trazabilidad completa, incluso después de la migración a DID definitivo.
- **Decisión:** Modelar HistorialEstados como entity separada con campos para DID provisional anterior y DID definitivo nuevo.
- **Consecuencias:**
  - ✅ Trazabilidad completa de identidad
  - ✅ Compatibilidad con sistemas que consultan DID provisional
  - ✅ Audit trail inmutable
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere documentación clara de migración

### 19.10. ADR-RD-UC03-010: DIDMigracion como Entity para Trazabilidad de Migración

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID debe ser trazable y auditable, con preservación de ambos DIDs (provisional y definitivo).
- **Decisión:** Modelar DIDMigracion como entity separada con relación 0..1 a Equino.
- **Consecuencias:**
  - ✅ Trazabilidad completa de migración
  - ✅ Audit trail de migraciones
  - ✅ Fácil querying de migraciones
  - ⚠️ Storage adicional para migraciones
  - ⚠️ Complejidad de queries de migración
  - ⚠️ Requiere validación de unicidad de DID definitivo

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-UC03-001** | RegularizationCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-UC03-002** | SENASA/Stud Book APIs caen frecuentemente | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-RD-UC03-003** | HOUSHI API no disponible para Legal Hold | 2 | 5 | 10 | Fallback manual + SLA de resolución | Integration Lead |
| **RISK-RD-UC03-004** | Migración de DID deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-RD-UC03-005** | Alertas no se cancelan correctamente | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-RD-UC03-006** | Deadline vencido no se detecta correctamente | 2 | 4 | 8 | Validación de fecha + testing | QA Lead |
| **RISK-RD-UC03-007** | Identificadores duplicados no se detectan | 2 | 5 | 10 | Uniqueness check + database constraints | DBA Lead |
| **RISK-RD-UC03-008** | Notificaciones regulatorias fallan | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-RD-UC03-009** | Perfil público no se actualiza en OMOTE | 2 | 3 | 6 | Retry + fallback manual | Integration Lead |
| **RISK-RD-UC03-010** | Race condition en regularización concurrente | 2 | 4 | 8 | Database constraints + optimistic locking | Architect |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API Endpoint** | `:API_Endpoint` | Boundary lifeline |
| **RegularizationCoordinator** | `:RegularizationCoordinator` | Control lifeline |
| **AuthenticationValidator** | `:AuthenticationValidator` | Control lifeline |
| **AuthorizationValidator** | `:AuthorizationValidator` | Control lifeline |
| **OwnerValidator** | `:OwnerValidator` | Control lifeline |
| **EquinoValidator** | `:EquinoValidator` | Control lifeline |
| **DeadlineValidator** | `:DeadlineValidator` | Control lifeline |
| **LegalHoldValidator** | `:LegalHoldValidator` | Control lifeline |
| **IdentifierValidator** | `:IdentifierValidator` | Control lifeline |
| **MicrochipValidator** | `:MicrochipValidator` | Control lifeline |
| **UELNValidator** | `:UELNValidator` | Control lifeline |
| **UniquenessChecker** | `:UniquenessChecker` | Control lifeline |
| **RegulatoryValidator** | `:RegulatoryValidator` | Control lifeline |
| **DIDMigrator** | `:DIDMigrator` | Control lifeline |
| **StateTransitionManager** | `:StateTransitionManager` | Control lifeline |
| **AlertCanceller** | `:AlertCanceller` | Control lifeline |
| **LegalHoldResolver** | `:LegalHoldResolver` | Control lifeline |
| **PersistenceManager** | `:PersistenceManager` | Control lifeline |
| **EventPublisher** | `:EventPublisher` | Control lifeline |
| **SealingManager** | `:SealingManager` | Control lifeline |
| **StakeholderNotifier** | `:StakeholderNotifier` | Control lifeline |
| **Equino** | `:Equino` | Entity lifeline |
| **Identificador** | `:Identificador` | Entity lifeline |
| **Propietario** | `:Propietario` | Entity lifeline |
| **Genealogia** | `:Genealogia` | Entity lifeline |
| **DocumentoEquino** | `:DocumentoEquino` | Entity lifeline |
| **HistorialEstados** | `:HistorialEstados` | Entity lifeline |
| **AlertaRegularizacion** | `:AlertaRegularizacion` | Entity lifeline |
| **DenunciaAsociada** | `:DenunciaAsociada` | Entity lifeline |
| **DIDMigracion** | `:DIDMigracion` | Entity lifeline |
| **SHUGO IAM** | `:SHUGO_IAM` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |
| **HOUSHI** | `:HOUSHI` | System lifeline |
| **OMOTE** | `:OMOTE` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **StudBook** | `:StudBook` | System lifeline |
| **DID Resolver** | `:DID_Resolver` | System lifeline |
| **Alert Scheduler** | `:Alert_Scheduler` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Coordinador | WebForm | `iniciarRegularizacion()` | Sync |
| WebForm | API | `POST /v1/equinos/nn/{id}/regularizar` | Sync |
| API | RegularizationCoordinator | `regularizarEquinoNN(command)` | Sync |
| RegularizationCoordinator | AuthenticationValidator | `validateToken(token)` | Sync |
| AuthenticationValidator | SHUGO_IAM | `introspectToken(token)` | Sync |
| SHUGO_IAM | AuthenticationValidator | `claims` | Sync |
| RegularizationCoordinator | AuthorizationValidator | `checkPermission(claims)` | Sync |
| AuthorizationValidator | SHUGO_IAM | `evaluatePolicies(claims)` | Sync |
| SHUGO_IAM | AuthorizationValidator | `decision` | Sync |
| RegularizationCoordinator | OwnerValidator | `validateOwner(actorDID, equinoNNId)` | Sync |
| OwnerValidator | HITO | `validateOwner(actorDID)` | Sync |
| HITO | OwnerValidator | `ownerValido` | Sync |
| RegularizationCoordinator | EquinoValidator | `validateEquinoNN(equinoNNId)` | Sync |
| EquinoValidator | Equino | `findById(equinoNNId)` | Sync |
| Equino | EquinoValidator | `equinoNN` | Sync |
| EquinoValidator | Equino | `validateEstadoVital(NN)` | Sync |
| Equino | EquinoValidator | `estadoValido` | Sync |
| RegularizationCoordinator | DeadlineValidator | `validateDeadline(equinoNN)` | Sync |
| DeadlineValidator | DeadlineValidator | `calculateDeadline(fechaRegistro)` | Sync |
| DeadlineValidator | DeadlineValidator | `isDeadlineExceeded()` | Sync |
| DeadlineValidator | RegularizationCoordinator | `deadlineVigente` | Sync |
| RegularizationCoordinator | LegalHoldValidator | `validateLegalHold(equinoNN)` | Sync |
| LegalHoldValidator | HOUSHI | `validateDenuncia(denunciaId)` | Sync |
| HOUSHI | LegalHoldValidator | `denunciaArchivada` | Sync |
| LegalHoldValidator | RegularizationCoordinator | `legalHoldResuelto` | Sync |
| RegularizationCoordinator | IdentifierValidator | `validateIdentifiers(identifiers)` | Sync |
| IdentifierValidator | MicrochipValidator | `validate(microchip)` | Sync |
| MicrochipValidator | IdentifierValidator | `microchipValido` | Sync |
| IdentifierValidator | UELNValidator | `validate(ueln)` | Sync |
| UELNValidator | IdentifierValidator | `uelnValido` | Sync |
| IdentifierValidator | RegularizationCoordinator | `identificadoresValidos` | Sync |
| RegularizationCoordinator | UniquenessChecker | `checkUniqueness(identifiers)` | Sync |
| UniquenessChecker | Identificador | `findByMicrochip(microchip)` | Sync |
| Identificador | UniquenessChecker | `sinDuplicados` | Sync |
| UniquenessChecker | Identificador | `findByUELN(ueln)` | Sync |
| Identificador | UniquenessChecker | `sinDuplicados` | Sync |
| UniquenessChecker | RegularizationCoordinator | `sinDuplicados` | Sync |
| RegularizationCoordinator | RegulatoryValidator | `validateRegulatorily(identifiers)` | Sync |
| RegulatoryValidator | SENASA | `validateMicrochip(microchip)` | Sync |
| SENASA | RegulatoryValidator | `microchipValido` | Sync |
| RegulatoryValidator | StudBook | `validateUELN(ueln)` | Sync |
| StudBook | RegulatoryValidator | `uelnValido` | Sync |
| RegulatoryValidator | RegularizationCoordinator | `validacionRegulatoriaOK` | Sync |
| RegularizationCoordinator | DIDMigrator | `migrateDID(equinoNN)` | Sync |
| DIDMigrator | DIDMigrator | `generateDIDDefinitivo()` | Sync |
| DIDMigrator | DIDMigrator | `createDIDDocument(didDefinitivo)` | Sync |
| DIDMigrator | DID_Resolver | `publishDIDDocument(didDefinitivo, document)` | Sync |
| DID_Resolver | DIDMigrator | `didPublicado` | Sync |
| DIDMigrator | DIDMigrator | `preserveDIDProvisional(equinoNN, didDefinitivo)` | Sync |
| DIDMigrator | HistorialEstados | `create(estadoAnterior, estadoNuevo, razon)` | Sync |
| HistorialEstados | DIDMigrator | `historialCreado` | Sync |
| DIDMigrator | RegularizationCoordinator | `DIDMigrado` | Sync |
| RegularizationCoordinator | StateTransitionManager | `updateState(equinoNN, identifiers)` | Sync |
| StateTransitionManager | Equino | `transitionState(NN, Activo)` | Sync |
| Equino | StateTransitionManager | `estadoActualizado` | Sync |
| StateTransitionManager | Equino | `linkIdentifiers(identifiers)` | Sync |
| Equino | StateTransitionManager | `identificadoresVinculados` | Sync |
| StateTransitionManager | Equino | `incrementVersion()` | Sync |
| Equino | StateTransitionManager | `versionIncrementada` | Sync |
| StateTransitionManager | RegularizationCoordinator | `estadoActualizado` | Sync |
| RegularizationCoordinator | AlertCanceller | `cancelAlerts(equinoNNId)` | Sync |
| AlertCanceller | Alert_Scheduler | `findPendingAlerts(equinoNNId)` | Sync |
| Alert_Scheduler | AlertCanceller | `4 alertas pendientes` | Sync |
| AlertCanceller | Alert_Scheduler | `cancelAlerts(alertas)` | Sync |
| Alert_Scheduler | NOTIFY | `cancelAlerts(alertas)` | Async |
| NOTIFY | AlertCanceller | `alertasCanceladas` | Async |
| AlertCanceller | RegularizationCoordinator | `alertasCanceladas` | Sync |
| RegularizationCoordinator | LegalHoldResolver | `resolveLegalHold(equinoNN)` | Sync |
| LegalHoldResolver | HOUSHI | `validateDenunciaArchived(denunciaId)` | Sync |
| HOUSHI | LegalHoldResolver | `denunciaArchivada` | Sync |
| LegalHoldResolver | DenunciaAsociada | `deactivateLegalHold()` | Sync |
| DenunciaAsociada | LegalHoldResolver | `legalHoldDesactivado` | Sync |
| LegalHoldResolver | HOUSHI | `notifyResolution(equinoNNId)` | Sync |
| HOUSHI | LegalHoldResolver | `confirmacion` | Sync |
| LegalHoldResolver | RegularizationCoordinator | `legalHoldResuelto` | Sync |
| RegularizationCoordinator | PersistenceManager | `persistData(equinoNN, identifiers)` | Sync |
| PersistenceManager | Equino | `update()` | Sync |
| Equino | PersistenceManager | `equinoActualizado` | Sync |
| PersistenceManager | Identificador | `create()` | Sync |
| Identificador | PersistenceManager | `identificadorCreado` | Sync |
| PersistenceManager | Propietario | `update()` | Sync |
| Propietario | PersistenceManager | `propietarioActualizado` | Sync |
| PersistenceManager | HistorialEstados | `create()` | Sync |
| HistorialEstados | PersistenceManager | `historialCreado` | Sync |
| PersistenceManager | AlertaRegularizacion | `cancel()` | Sync |
| AlertaRegularizacion | PersistenceManager | `alertaCancelada` | Sync |
| PersistenceManager | DenunciaAsociada | `update()` | Sync |
| DenunciaAsociada | PersistenceManager | `denunciaActualizada` | Sync |
| PersistenceManager | DIDMigracion | `create()` | Sync |
| DIDMigracion | PersistenceManager | `migracionCreada` | Sync |
| PersistenceManager | RegularizationCoordinator | `datosPersistidos` | Sync |
| RegularizationCoordinator | EventPublisher | `publishEvents(equinoNN)` | Sync |
| EventPublisher | Kafka | `publish(EquinoRegularizado)` | Async |
| Kafka | EventPublisher | `ack` | Async |
| EventPublisher | Kafka | `publish(DIDMigrado)` | Async |
| Kafka | EventPublisher | `ack` | Async |
| EventPublisher | Kafka | `publish(LegalHoldResuelto)` | Async |
| Kafka | EventPublisher | `ack` | Async |
| EventPublisher | Kafka | `publish(AlertasCanceladas)` | Async |
| Kafka | EventPublisher | `ack` | Async |
| EventPublisher | RegularizationCoordinator | `eventosPublicados` | Sync |
| RegularizationCoordinator | SealingManager | `sealEvents(events)` | Sync |
| SealingManager | SealingManager | `calculateSHA512(event)` | Sync |
| SealingManager | SealingManager | `signWithEd25519(hash)` | Sync |
| SealingManager | SealingManager | `signWithMLDSA65(hash)` | Sync |
| SealingManager | KIZUSHI | `getTimestamp(hash)` | Sync |
| KIZUSHI | SealingManager | `timestamp` | Sync |
| SealingManager | SealingManager | `createLTVAarchive(hash, signatures, timestamp)` | Sync |
| SealingManager | KIZUSHI | `storeInWORM(archive)` | Sync |
| KIZUSHI | SealingManager | `ltvArchiveRef` | Sync |
| SealingManager | RegularizationCoordinator | `eventosSellados` | Sync |
| RegularizationCoordinator | StakeholderNotifier | `notifyStakeholders(equinoNN, identifiers)` | Sync |
| StakeholderNotifier | NOTIFY | `notifyOwner(equinoNN)` | Async |
| NOTIFY | StakeholderNotifier | `ack` | Async |
| StakeholderNotifier | NOTIFY | `notifyCoordinator(equinoNN)` | Async |
| NOTIFY | StakeholderNotifier | `ack` | Async |
| StakeholderNotifier | SENASA | `notifyRegularization(equinoNN, microchip)` | Sync |
| SENASA | StakeholderNotifier | `confirmacion` | Sync |
| StakeholderNotifier | StudBook | `notifyRegularization(equinoNN, ueln)` | Sync |
| StudBook | StakeholderNotifier | `confirmacion` | Sync |
| StakeholderNotifier | OMOTE | `updatePublicProfile(equinoNN)` | Sync |
| OMOTE | StakeholderNotifier | `perfilActualizado` | Sync |
| StakeholderNotifier | RegularizationCoordinator | `stakeholdersNotificados` | Sync |
| RegularizationCoordinator | API | `EquinoRegularizadoResponse` | Sync |
| API | WebForm | `200 OK + response` | Sync |
| WebForm | Coordinador | `mostrarConfirmacion()` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **alt** | Alternativa | Token válido/inválido | AuthenticationValidator, SHUGO_IAM |
| **alt** | Alternativa | Permisos OK/denegados | AuthorizationValidator, SHUGO_IAM |
| **alt** | Alternativa | Owner válido/inválido | OwnerValidator, HITO |
| **alt** | Alternativa | Equino existe/no existe | EquinoValidator, Equino |
| **alt** | Alternativa | Estado NN/otro | EquinoValidator, Equino |
| **alt** | Alternativa | Deadline vigente/vencido | DeadlineValidator, Equino |
| **alt** | Alternativa | Legal Hold resuelto/activo | LegalHoldValidator, HOUSHI |
| **alt** | Alternativa | Identificadores válidos/inválidos | IdentifierValidator, MicrochipValidator, UELNValidator |
| **alt** | Alternativa | Sin duplicados/duplicado | UniquenessChecker, Identificador |
| **alt** | Alternativa | Validación regulatoria OK/falla | RegulatoryValidator, SENASA, StudBook |
| **alt** | Alternativa | DID migrado/falla | DIDMigrator, DID_Resolver, KIZUSHI |
| **alt** | Alternativa | Estado actualizado/falla | StateTransitionManager, Equino |
| **alt** | Alternativa | Alertas canceladas/falla | AlertCanceller, Alert_Scheduler, NOTIFY |
| **alt** | Alternativa | Legal Hold resuelto/pendiente | LegalHoldResolver, HOUSHI |
| **alt** | Alternativa | Persistencia OK/falla | PersistenceManager, Equino, Identificador, etc. |
| **alt** | Alternativa | Eventos publicados/falla | EventPublisher, Kafka |
| **alt** | Alternativa | Sellado OK/falla | SealingManager, KIZUSHI |
| **alt** | Alternativa | Notificaciones enviadas/fallan | StakeholderNotifier, NOTIFY, SENASA, StudBook, OMOTE |
| **loop** | Bucle | Retry hasta 3 veces | SealingManager, KIZUSHI |
| **par** | Paralelo | Validaciones regulatorias en paralelo | RegulatoryValidator, SENASA, StudBook |
| **par** | Paralelo | Notificaciones en paralelo | StakeholderNotifier, NOTIFY, SENASA, StudBook, OMOTE |
| **par** | Paralelo | Persistencia en paralelo | PersistenceManager, Equino, Identificador, Propietario, HistorialEstados, AlertaRegularizacion, DenunciaAsociada, DIDMigracion |
| **break** | Excepción | Error de BD | PersistenceManager |
| **critical** | Región crítica | Transacción ACID | PersistenceManager |
| **opt** | Opcional | Genealogía | Genealogia |
| **opt** | Opcional | Documentos | DocumentoEquino |
| **opt** | Opcional | Legal Hold | LegalHoldValidator, LegalHoldResolver, HOUSHI |
| **opt** | Opcional | Notificación a SENASA | StakeholderNotifier, SENASA |
| **opt** | Opcional | Notificación a Stud Book | StakeholderNotifier, StudBook |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-03) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | Actividades mapeadas a componentes |
| `04_Initial_Domain_Model.md` (UMA-03) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-03) | Estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-02) | Predecesor: equino NN debe existir |
| `07_Sequence_Diagram.md` | Evoluciona a interacciones dinámicas |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_AI_Ethics_Standards.md` | ML en detección de duplicados |
| `11_Privacy_Framework.md` | Privacidad en componentes |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (Ley 14.346, SENASA) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |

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
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Robustness Diagram con 12 Boundaries, 20 Controls, 9 Entities, 10 Value Objects, 11 actores, reglas BCE validadas, 3 matrices de trazabilidad, 6 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias, 10 ADRs y 10 riesgos |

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
- **Anexo M:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo N:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo O:** W3C DID Core Specification
- **Anexo P:** RFC 3126 - Long-Term Validation
- **Anexo Q:** RFC 3161 - Timestamps
- **Anexo R:** GDPR - Protección de Datos

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-03. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel y desarrolladores.</i>
</div>