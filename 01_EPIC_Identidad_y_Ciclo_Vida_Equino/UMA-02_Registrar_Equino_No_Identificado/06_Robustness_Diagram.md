# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, UX Designers, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148  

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
- [17. Consideraciones Offline-First (KIDŌ)](#17-consideraciones-offline-first-kidō)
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

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-02: Registrar Equino No Identificado (NN)**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades de este UC: **foto obligatoria con EXIF sanitization**, **ubicación generalizada**, **DID provisional**, **código de caso NN**, **deadline de regularización con alertas escalonadas**, **offline-first con KIDŌ**, y **vinculación opcional con denuncias**.

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson
9. **Modelar offline-first**: Componentes específicos para KIDŌ
10. **Modelar alertas escalonadas**: Componentes para deadline de regularización

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **13 componentes Boundary** (interfaces de usuario, API, hardware, sistemas externos)
- ✅ **16 componentes Control** (coordinadores de lógica de negocio)
- ✅ **13 componentes Entity** (aggregate root, entidades, value objects)
- ✅ **13 actores** (3 primarios, 7 secundarios internos, 3 secundarios externos)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **6 flujos de interacción** principales
- ✅ **Consideraciones de seguridad, privacidad y performance**
- ✅ **Consideraciones offline-first** con KIDŌ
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
| `01_Requirements_Specification.md` | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` | **Complementa**: estados gestionados por Controls |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC02 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Rescatista, Cámara, GPS |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebForm, MobileApp, APIEndpoint |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | RegistrationCoordinator |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | EquinoNN, FotoReseña |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC02 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Rescatista → MobileApp |
| **R2** | Boundary → Control | ✅ MobileApp → RegistrationCoordinator |
| **R3** | Control → Entity | ✅ RegistrationCoordinator → EquinoNN |
| **R4** | Control → Control | ✅ RegistrationCoordinator → PhotoValidator |
| **R5** | Entity → Entity | ✅ EquinoNN → FotoReseña |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC02 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC02 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC02 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC02 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC02 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC02 |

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
| **RD11** | **Offline-First** | Componentes KIDŌ modelados explícitamente |
| **RD12** | **Privacy by Design** | EXIF sanitization y location generalization |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Rescatista` |
| **Boundary** | Sustantivo + tipo de interfaz | `MobileApp`, `APIEndpoint` |
| **Control** | Sustantivo + "Coordinator/Validator/Manager" | `RegistrationCoordinator`, `PhotoValidator` |
| **Entity** | Sustantivo de dominio | `EquinoNN`, `FotoReseña` |
| **Value Object** | Sustantivo de dominio | `DIDProvisional`, `CodigoCasoNN` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Boundary | Interfaces de usuario y API |
| **🟢 Verde** | Control | Lógica de coordinación |
| **🟠 Naranja** | Entity | Entidades de dominio |
| **🟣 Morado** | Value Object | Objetos de valor inmutables |
| **⚫ Negro** | Actor | Actores humanos y sistemas |
| **🔴 Rojo** | External System | Sistemas externos |
| **🟡 Amarillo** | Offline Component | Componentes KIDŌ |

### 3.3. Anotaciones de Componentes

Cada componente incluye:

```
[Nombre]
<<stereotype>>
- atributos clave
+ métodos públicos
[SLA: <target]
[RFs: RF-XXX]
[OFFLINE: yes/no]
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
| **Aggregate Root: EquinoNN** | → Entity `EquinoNN` + Control `RegistrationCoordinator` |
| **Entity: FotoReseña** | → Entity `FotoReseña` + Control `PhotoValidator` + Control `EXIFSanitizer` |
| **Entity: UbicacionGeneralizada** | → Entity `UbicacionGeneralizada` + Control `LocationGeneralizer` |
| **Entity: EquipoRescate** | → Entity `EquipoRescate` + Control `EquipoValidator` |
| **Entity: DenunciaAsociada** | → Entity `DenunciaAsociada` + Control `DenunciaLinker` |
| **VO: DIDProvisional** | → VO `DIDProvisional` + Control `DIDGenerator` |
| **VO: CodigoCasoNN** | → VO `CodigoCasoNN` + Control `CodigoCasoGenerator` |
| **VO: CondicionEquino** | → VO `CondicionEquino` + Control `CondicionValidator` |
| **VO: EdadAproximada** | → VO `EdadAproximada` (referenciado por EquinoNN) |
| **VO: SenasParticulares** | → VO `SenasParticulares` (referenciado por EquinoNN) |
| **VO: DeadlineRegularizacion** | → VO `DeadlineRegularizacion` + Control `DeadlineCalculator` |
| **VO: AlertaRegularizacion** | → VO `AlertaRegularizacion` + Control `AlertScheduler` |
| **VO: CoordenadasGPS** | → VO `CoordenadasGPS` (solo proceso, no persistido) |
| **VO: DescripcionFisica** | → VO `DescripcionFisica` + Control `DescripcionValidator` |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |

### 4.3. Diferencias Clave con UMA-01

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) |
|---------|----------------------|-------------|
| **Boundaries** | 9 | 13 (+ Cámara, GPS, KIDŌ, HOUSHI, RESCUE) |
| **Controls** | 10 | 16 (+ PhotoValidator, EXIFSanitizer, LocationGeneralizer, EquipoValidator, CodigoCasoGenerator, DeadlineCalculator, AlertScheduler, SyncManager) |
| **Entities** | 5 | 6 (+ FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada) |
| **Value Objects** | 6 | 10 (+ DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, SenasParticulares, DeadlineRegularizacion, AlertaRegularizacion, CoordenadasGPS, DescripcionFisica) |
| **Actores** | 11 | 13 (+ Cámara, GPS) |
| **Offline Components** | 0 | 3 (KIDŌ Engine, SQLCipher, CRDTs) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC02_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) — UC02: Registrar Equino NN (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Rescatista" as Resc #1976D2
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario\nGuardia" as Vet #1976D2

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "KIDŌ\n(Offline Engine)" as KIDO #FFC107
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM" as SHUGO #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Alertas)" as NOTIFY #757575
actor "HOUSHI\n(Legal)" as HOUSHI #757575
actor "RESCUE\n(Operativos)" as RESCUE #757575

' ===== ACTORES SECUNDARIOS EXTERNOS (Hardware) =====
actor "Cámara\nDispositivo" as Camera #424242
actor "GPS\nDispositivo" as GPS #424242

' ===== ACTORES SECUNDARIOS EXTERNOS (Sistemas) =====
actor "SENASA" as SENASA #424242
actor "Stud Books" as StudBook #424242

' ===== BOUNDARIES =====
package "🔵 Boundaries (Interfaces)" {
    boundary "MobileApp\n(KIDŌ Offline)" as MobileApp #1976D2
    boundary "WebForm\nRegistro (4 pasos)" as WebForm #1976D2
    boundary "API Endpoint\nPOST /v1/equinos/nn" as API #1976D2
    boundary "Cámara API\n(Nativa)" as CameraAPI #1976D2
    boundary "GPS API\n(Nativa)" as GPSAPI #1976D2
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
    boundary "HOUSHI Interface\n(REST)" as HOUSHI_IF #1976D2
    boundary "RESCUE Interface\n(Event-driven)" as RESCUE_IF #1976D2
    boundary "SENASA Interface\n(REST)" as SENASA_IF #1976D2
    boundary "StudBook Interface\n(REST)" as StudBook_IF #1976D2
}

' ===== CONTROLS =====
package "🟢 Controls (Coordinadores)" {
    control "Registration\nCoordinator" as RegCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "Photo\nValidator" as PhotoVal #388E3C
    control "EXIF\nSanitizer" as EXIFSan #388E3C
    control "Location\nGeneralizer" as LocGen #388E3C
    control "Descripcion\nValidator" as DescVal #388E3C
    control "Equipo\nValidator" as EquipoVal #388E3C
    control "Condicion\nValidator" as CondVal #388E3C
    control "DID\nGenerator" as DIDGen #388E3C
    control "CodigoCaso\nGenerator" as CodigoGen #388E3C
    control "Deadline\nCalculator" as DeadlineCalc #388E3C
    control "Alert\nScheduler" as AlertSched #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
    control "Sync\nManager (KIDŌ)" as SyncMgr #FFC107
    control "Denuncia\nLinker" as DenunciaLink #388E3C
}

' ===== ENTITIES =====
package "🟠 Entities (Dominio)" {
    entity "EquinoNN\n(Aggregate Root)" as EquinoNN #F57C00
    entity "FotoReseña" as Foto #F57C00
    entity "UbicacionGeneralizada" as Ubicacion #F57C00
    entity "EquipoRescate" as Equipo #F57C00
    entity "DenunciaAsociada" as Denuncia #F57C00
    entity "Identificador" as Identif #F57C00
    entity "Propietario" as Propiet #F57C00
}

' ===== VALUE OBJECTS =====
package "🟣 Value Objects" {
    entity "DIDProvisional" as DIDProv #7B1FA2
    entity "CodigoCasoNN" as Codigo #7B1FA2
    entity "CondicionEquino" as Condicion #7B1FA2
    entity "EdadAproximada" as Edad #7B1FA2
    entity "SenasParticulares" as Senas #7B1FA2
    entity "DeadlineRegularizacion" as Deadline #7B1FA2
    entity "AlertaRegularizacion" as Alerta #7B1FA2
    entity "CoordenadasGPS" as Coords #7B1FA2
    entity "DescripcionFisica" as DescFisica #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
}

' ===== RELACIONES ACTOR → BOUNDARY =====
Resc --> MobileApp : "Inicia registro NN"
Resc --> API : "POST /v1/equinos/nn"
Coord --> WebForm : "Inicia registro NN"
Coord --> API : "POST /v1/equinos/nn"
Vet --> API : "Registro emergencia"
Camera --> CameraAPI : "Captura foto"
GPS --> GPSAPI : "Obtiene ubicación"

' ===== RELACIONES BOUNDARY → CONTROL =====
MobileApp --> RegCoord : "Submit registro"
WebForm --> RegCoord : "Submit registro"
API --> RegCoord : "Forward request"
CameraAPI --> PhotoVal : "Foto capturada"
GPSAPI --> LocGen : "Coordenadas"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
KIZUSHI_IF --> SealMgr : "Seal event"
HITO_IF --> EquipoVal : "Validate equipo"
NOTIFY_IF --> AlertSched : "Program alertas"
HOUSHI_IF --> DenunciaLink : "Link denuncia"
RESCUE_IF --> RegCoord : "Crear ticket emergencia"
SENASA_IF --> LocGen : "Validar ubicación"
StudBook_IF --> LocGen : "Validar ubicación"

' ===== RELACIONES CONTROL → CONTROL =====
RegCoord --> AuthVal : "Validate auth"
RegCoord --> AuthzVal : "Validate perms"
RegCoord --> PhotoVal : "Validate photo"
PhotoVal --> EXIFSan : "Sanitize EXIF"
RegCoord --> DescVal : "Validate descripcion"
RegCoord --> LocGen : "Generalize location"
RegCoord --> EquipoVal : "Validate equipo"
RegCoord --> CondVal : "Validate condicion"
RegCoord --> DIDGen : "Generate DID"
RegCoord --> CodigoGen : "Generate codigo"
RegCoord --> DeadlineCalc : "Calculate deadline"
DeadlineCalc --> AlertSched : "Schedule alerts"
RegCoord --> PersistMgr : "Persist data"
RegCoord --> EventPub : "Publish event"
RegCoord --> SealMgr : "Seal event"
RegCoord --> DenunciaLink : "Link denuncia (optional)"
RegCoord --> SyncMgr : "Sync offline (KIDŌ)"

' ===== RELACIONES CONTROL → ENTITY =====
PersistMgr --> EquinoNN : "Create/Update"
PersistMgr --> Foto : "Create"
PersistMgr --> Ubicacion : "Create"
PersistMgr --> Equipo : "Create/Reference"
PersistMgr --> Denuncia : "Create (optional)"
DIDGen --> DIDProv : "Generate"
CodigoGen --> Codigo : "Generate"
DeadlineCalc --> Deadline : "Calculate"
AlertSched --> Alerta : "Create"
LocGen --> Ubicacion : "Create"
EXIFSan --> Foto : "Sanitize"
SealMgr --> Firma : "Create signature"
EventPub --> EquinoNN : "Read state"

' ===== RELACIONES ENTITY → ENTITY =====
EquinoNN --> Foto : "has 1..*"
EquinoNN --> Ubicacion : "has 1"
EquinoNN --> Equipo : "assigned 1"
EquinoNN --> Denuncia : "linked 0..1"
EquinoNN --> DIDProv : "identified by"
EquinoNN --> Codigo : "has"
EquinoNN --> Condicion : "has"
EquinoNN --> DescFisica : "has"
EquinoNN --> Deadline : "has"
DescFisica --> Edad : "contains"
DescFisica --> Senas : "contains"
Foto --> Firma : "signed with"
Ubicacion --> Coords : "generalized from (not stored)"

' ===== RELACIONES CONTROL → ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
EquipoVal --> HITO : "Validate equipo"
SealMgr --> KIZUSHI : "PQC + LTV seal"
AlertSched --> NOTIFY : "Send alerts"
DenunciaLink --> HOUSHI : "Validate denuncia"
LocGen --> SENASA : "Validate location"
LocGen --> StudBook : "Validate location"
SyncMgr --> KIDO : "Offline sync"
RegCoord --> RESCUE : "Create emergency ticket"

note right of RegCoord
  **Control Principal:**
  Coordina todo el flujo
  de registro NN desde
  captura hasta alertas
end note

note right of EquinoNN
  **Aggregate Root:**
  - Estado vital: NN
  - DID provisional
  - Código caso NN
  - Deadline 90 días
  - Foto obligatoria
end note

note right of MobileApp
  **KIDŌ Offline:**
  - SQLCipher local
  - CRDTs para sync
  - Device certificate
  - Sync diferido
end note

note right of PhotoVal
  **Foto Obligatoria:**
  - JPG/PNG, < 10MB
  - EXIF sanitizado
  - Hash SHA-512
  - Firma PQC + LTV
end note

note right of LocGen
  **Privacy by Design:**
  - Nunca coordenadas exactas
  - Solo ciudad/región
  - GDPR Art. 25 compliant
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 3 | Rescatista, Coordinador, Veterinario |
| **Actores Secundarios Internos** | 7 | KIDŌ, KIZUSHI, SHUGO, HITO, NOTIFY, HOUSHI, RESCUE |
| **Actores Secundarios Externos (Hardware)** | 2 | Cámara, GPS |
| **Actores Secundarios Externos (Sistemas)** | 2 | SENASA, Stud Books |
| **Boundaries** | 13 | MobileApp, WebForm, API, Cámara, GPS, Interfaces |
| **Controls** | 18 | RegistrationCoordinator, Validators, Generators, Managers |
| **Entities** | 7 | EquinoNN, FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada, Identificador, Propietario |
| **Value Objects** | 10 | DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, SenasParticulares, DeadlineRegularizacion, AlertaRegularizacion, CoordenadasGPS, DescripcionFisica, FirmaHibrida |
| **TOTAL** | **62** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Offline |
|----|----------|------|-----------------|-----------|-----|---------|
| **B-001** | MobileApp (KIDŌ) | UI Mobile | Rescatista | HTTPS + BLE + LoRa | < 500ms render | ✅ Sí |
| **B-002** | WebForm Registro | UI Web | Coordinador | HTTPS + WebSocket | < 200ms render | ❌ No |
| **B-003** | API Endpoint POST /v1/equinos/nn | REST API | Todos | HTTPS + JSON | < 200ms p95 | ❌ No |
| **B-004** | Cámara API | Hardware API | Rescatista | Native Camera API | < 500ms capture | ✅ Sí |
| **B-005** | GPS API | Hardware API | Rescatista | Native Location API | < 100ms | ✅ Sí |
| **B-006** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | ❌ No |
| **B-007** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | ❌ No |
| **B-008** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | ❌ No |
| **B-009** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | ❌ No |
| **B-010** | HOUSHI Interface | REST | Sistema | HTTPS + JWT | < 2000ms | ❌ No |
| **B-011** | RESCUE Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | ❌ No |
| **B-012** | SENASA Interface | REST | Sistema | HTTPS + API Key | < 2000ms | ❌ No |
| **B-013** | StudBook Interface | REST | Sistema | HTTPS + API Key | < 2000ms | ❌ No |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: MobileApp (KIDŌ Offline)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Mobile (React Native + KIDŌ Engine) |
| **Responsabilidad** | Registro offline-first de equinos NN en campo |
| **Actor Principal** | Rescatista |
| **Flujo** | Formulario simplificado + captura de foto + sync cuando hay conexión |
| **Características** | Offline-first, CRDTs, SQLCipher, sync queue, device certificate |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | Sí (KIDŌ engine) |
| **Idiomas** | es-AR |
| **RFs Relacionados** | RF-001 a RF-080, RF-011, RF-012 |
| **RNFs Relacionados** | RNF-004, RNF-005, RNF-021, RNF-022 (Offline) |

**Interacciones:**

```
Rescatista → MobileApp: Inicia registro NN
MobileApp → CameraAPI: Captura foto
MobileApp → GPSAPI: Obtiene ubicación
MobileApp → RegistrationCoordinator: Submit datos (online)
MobileApp → KIDŌ Engine: Guarda localmente (offline)
KIDŌ Engine → RegistrationCoordinator: Sync cuando online
RegistrationCoordinator → MobileApp: Confirma sync
MobileApp → Rescatista: Muestra estado de sync
```

---

#### **B-002: WebForm Registro**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para registro guiado de equinos NN |
| **Actor Principal** | Coordinador de Santuario |
| **Flujo** | Wizard de 4 pasos (Foto → Descripción → Ubicación/Equipo → Revisión) |
| **Características** | Progressive disclosure, real-time validation, skeleton screens |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-080 |
| **RNFs Relacionados** | RNF-042 a RNF-052 (UX/Accessibility) |

**Interacciones:**

```
Coordinador → WebForm: Inicia registro NN
WebForm → CameraAPI: Solicita captura de foto
WebForm → RegistrationCoordinator: Submit datos validados
RegistrationCoordinator → WebForm: Retorna resultado (201/400/409)
WebForm → Coordinador: Muestra confirmación o error
```

---

#### **B-003: API Endpoint POST /v1/equinos/nn**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API (NestJS/Express) |
| **Responsabilidad** | Endpoint principal para registro de equinos NN |
| **Actor Principal** | Todos los actores primarios |
| **Flujo** | Request → Validation → Processing → Response |
| **Características** | OpenAPI 3.0, rate limiting, idempotency, PQC signatures |
| **Protocolo** | HTTPS + JSON |
| **Versionado** | URL versioning (/v1/, /v2/) |
| **RFs Relacionados** | RF-001 a RF-080 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-071 (todos) |

**Interacciones:**

```
Actor → API: POST /v1/equinos/nn {body}
API → RegistrationCoordinator: Forward request
RegistrationCoordinator → API: Retorna EquinoNNResponse
API → Actor: HTTP 201/400/403/409/500
```

---

#### **B-004: Cámara API**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Hardware API (Native) |
| **Responsabilidad** | Captura de foto de reseña gráfica |
| **Actor Principal** | Rescatista, Coordinador, Veterinario |
| **Flujo** | Solicitar permisos → Capturar → Validar formato → Retornar imagen |
| **Características** | Native camera, flash control, focus, resolution control |
| **Formatos** | JPG, PNG |
| **Tamaño máximo** | 10MB |
| **RFs Relacionados** | RF-001 a RF-008 |
| **RNFs Relacionados** | RNF-040, RNF-050 |

**Interacciones:**

```
Actor → CameraAPI: Solicitar captura
CameraAPI → Actor: Permisos de cámara
Actor → CameraAPI: Confirmar permisos
CameraAPI → Actor: Mostrar vista previa
Actor → CameraAPI: Capturar foto
CameraAPI → PhotoValidator: Retornar imagen
```

---

#### **B-005: GPS API**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Hardware API (Native) |
| **Responsabilidad** | Obtener coordenadas GPS del hallazgo |
| **Actor Principal** | Rescatista |
| **Flujo** | Solicitar permisos → Obtener coordenadas → Generalizar |
| **Características** | Native location, accuracy control, battery optimization |
| **Precisión mínima** | 100 metros |
| **RFs Relacionados** | RF-016, RF-017 |
| **RNFs Relacionados** | RNF-041, RNF-050 |

**Interacciones:**

```
Actor → GPSAPI: Solicitar ubicación
GPSAPI → Actor: Permisos de ubicación
Actor → GPSAPI: Confirmar permisos
GPSAPI → LocationGeneralizer: Retornar coordenadas (lat, lon)
LocationGeneralizer → GPSAPI: Coordenadas generalizadas
```

---

#### **B-006 a B-013: Interfaces de Sistemas**

*(Ver descripción detallada en `02_Use_Case_Diagram.md` Sección 5.2)*

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Offline |
|----|---------|-----------------|-----|------------------|---------|
| **C-001** | RegistrationCoordinator | Coordina todo el flujo de registro NN | < 800ms total | RF-001 a RF-080 | ❌ |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-056 | ❌ |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-057 | ❌ |
| **C-004** | PhotoValidator | Valida formato y tamaño de foto | < 50ms | RF-001 a RF-003 | ✅ |
| **C-005** | EXIFSanitizer | Sanitiza metadatos EXIF de fotos | < 100ms | RF-004 | ✅ |
| **C-006** | LocationGeneralizer | Generaliza coordenadas a ciudad/región | < 50ms | RF-016, RF-017 | ✅ |
| **C-007** | DescripcionValidator | Valida descripción física | < 10ms | RF-009 a RF-015 | ✅ |
| **C-008** | EquipoValidator | Valida equipo de rescate con HITO | < 100ms | RF-021, RF-022 | ❌ |
| **C-009** | CondicionValidator | Valida condición del equino | < 5ms | RF-013 | ✅ |
| **C-010** | DIDGenerator | Genera DID provisional soberano | < 150ms | RF-025 a RF-029 | ✅ |
| **C-011** | CodigoCasoGenerator | Genera código de caso NN único | < 10ms | RF-026, RF-027 | ✅ |
| **C-012** | DeadlineCalculator | Calcula deadline de regularización | < 50ms | RF-032 | ✅ |
| **C-013** | AlertScheduler | Programa alertas escalonadas | < 200ms | RF-057 a RF-063 | ❌ |
| **C-014** | PersistenceManager | Persiste datos en BD con ACID | < 50ms | RF-034 a RF-041 | ❌ |
| **C-015** | EventPublisher | Emite eventos de dominio en Kafka | < 20ms | RF-042 a RF-049 | ❌ |
| **C-016** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-050 a RF-056 | ❌ |
| **C-017** | SyncManager (KIDŌ) | Sincroniza datos offline con servidor | Variable | RF-011, RF-012 | ✅ |
| **C-018** | DenunciaLinker | Vincula denuncia opcional con Legal Hold | < 2000ms | RF-076 a RF-080 | ❌ |

### 7.2. Descripción Detallada de Controls

#### **C-001: RegistrationCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todo el flujo de registro NN desde captura hasta alertas |
| **Dependencias** | C-002 a C-018, B-006 a B-013 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-014 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + KIDŌ sync |
| **RFs Relacionados** | RF-001 a RF-080 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-071 (todos) |
| **Offline** | No (pero delega a SyncManager para offline) |

**Métodos públicos:**

```typescript
class RegistrationCoordinator {
  async registerEquinoNN(command: CrearEquinoNNCommand): Promise<Result<EquinoNNResponse, Error>>;
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validatePhoto(photo: ImageFile): Promise<Result<void, Error>>;
  private async sanitizeEXIF(photo: ImageFile): Promise<Result<ImageFile, Error>>;
  private async validateDescripcion(desc: DescripcionFisica): Promise<Result<void, Error>>;
  private async generalizeLocation(coords: CoordenadasGPS): Promise<Result<UbicacionGeneralizada, Error>>;
  private async validateEquipo(equipoId: UUID): Promise<Result<void, Error>>;
  private async validateCondicion(condicion: CondicionEquino): Promise<Result<void, Error>>;
  private async generateIdentity(): Promise<Result<{did: DIDProvisional, codigo: CodigoCasoNN}, Error>>;
  private async calculateDeadline(fechaRegistro: Date): Promise<Result<DeadlineRegularizacion, Error>>;
  private async persistData(equinoNN: EquinoNN): Promise<Result<void, Error>>;
  private async publishEvent(equinoNN: EquinoNN): Promise<Result<void, Error>>;
  private async sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>;
  private async scheduleAlerts(deadline: DeadlineRegularizacion): Promise<Result<void, Error>>;
  private async linkDenuncia(equinoNN: EquinoNN, denuncia: DenunciaAsociada): Promise<Result<void, Error>>;
  private async syncOffline(data: EquinoNNData): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validatePhoto() → PhotoValidator
4. sanitizeEXIF() → EXIFSanitizer
5. validateDescripcion() → DescripcionValidator
6. generalizeLocation() → LocationGeneralizer
7. validateEquipo() → EquipoValidator + HITO
8. validateCondicion() → CondicionValidator
9. generateIdentity() → DIDGenerator + CodigoCasoGenerator
10. calculateDeadline() → DeadlineCalculator
11. persistData() → PersistenceManager (ACID transaction)
12. publishEvent() → EventPublisher (Kafka)
13. sealEvent() → SealingManager (KIZUSHI)
14. scheduleAlerts() → AlertScheduler + NOTIFY
15. linkDenuncia() → DenunciaLinker + HOUSHI (optional)
16. syncOffline() → SyncManager + KIDŌ (if offline)
```

---

#### **C-004: PhotoValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar formato, tamaño y calidad de foto de reseña |
| **Dependencias** | Cámara API, GPS API |
| **Patrón** | Validation chain |
| **RFs Relacionados** | RF-001 a RF-003 |
| **RNFs Relacionados** | RNF-040 |
| **Offline** | ✅ Sí |

**Métodos públicos:**

```typescript
class PhotoValidator {
  async validate(photo: ImageFile): Promise<Result<void, Error>>;
  private validateFormat(photo: ImageFile): Result<void, Error>;
  private validateSize(photo: ImageFile): Result<void, Error>;
  private validateQuality(photo: ImageFile): Result<void, Error>;
  private validateMetadata(photo: ImageFile): Result<void, Error>;
}
```

---

#### **C-005: EXIFSanitizer**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Sanitizer Control |
| **Responsabilidad** | Eliminar metadatos EXIF sensibles de fotos |
| **Dependencias** | PhotoValidator |
| **Patrón** | Data transformation |
| **RFs Relacionados** | RF-004 |
| **RNFs Relacionados** | RNF-040, RNF-041 |
| **Offline** | ✅ Sí |

**Métodos públicos:**

```typescript
class EXIFSanitizer {
  async sanitize(photo: ImageFile): Promise<Result<ImageFile, Error>>;
  private removeGPSData(photo: ImageFile): ImageFile;
  private removeDeviceData(photo: ImageFile): ImageFile;
  private removeDateTime(photo: ImageFile): ImageFile;
  private removePersonalData(photo: ImageFile): ImageFile;
  private calculateHash(photo: ImageFile): string;
}
```

---

#### **C-006: LocationGeneralizer**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Generalizer Control |
| **Responsabilidad** | Convertir coordenadas GPS exactas en ciudad/región generalizada |
| **Dependencias** | GPS API, SENASA API, StudBook API |
| **Patrón** | Data transformation + privacy by design |
| **RFs Relacionados** | RF-016, RF-017 |
| **RNFs Relacionados** | RNF-041 |
| **Offline** | ✅ Sí (con fallback a input manual) |

**Métodos públicos:**

```typescript
class LocationGeneralizer {
  async generalize(coords: CoordenadasGPS): Promise<Result<UbicacionGeneralizada, Error>>;
  async generalizeFromManualInput(input: ManualLocationInput): Promise<Result<UbicacionGeneralizada, Error>>;
  private convertCoordsToCity(coords: CoordenadasGPS): string;
  private convertCoordsToRegion(coords: CoordenadasGPS): string;
  private convertCoordsToCountry(coords: CoordenadasGPS): string;
  private validateGeneralization(ubicacion: UbicacionGeneralizada): boolean;
}
```

---

#### **C-010: DIDGenerator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Generator Control |
| **Responsabilidad** | Generar DID provisional soberano en formato `did:hayate:nn:{uuid-v4}` |
| **Dependencias** | KIZUSHI (resolver) |
| **Patrón** | UUID v4 generation + W3C DID Document creation |
| **RFs Relacionados** | RF-025 a RF-029 |
| **RNFs Relacionados** | RNF-021 |
| **Offline** | ✅ Sí (generación local) |

**Métodos públicos:**

```typescript
class DIDGenerator {
  async generateDIDProvisional(): Promise<Result<DIDProvisional, Error>>;
  async createDIDDocument(did: DIDProvisional, keys: KeyPair): Promise<Result<DIDDocument, Error>>;
  async publishDIDDocument(did: DIDProvisional, document: DIDDocument): Promise<Result<void, Error>>;
  async convertToDefinitiveDID(didProvisional: DIDProvisional): Promise<Result<DID, Error>>;
  private async generateUUIDv4(): Promise<string>;
  private async generateKeyPair(): Promise<KeyPair>;
}
```

---

#### **C-011: CodigoCasoGenerator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Generator Control |
| **Responsabilidad** | Generar código único de caso NN en formato `NN-YYYY-NNNNN` |
| **Dependencias** | Database (sequence generator) |
| **Patrón** | Sequential number generation with year prefix |
| **RFs Relacionados** | RF-026, RF-027 |
| **RNFs Relacionados** | RNF-021 |
| **Offline** | ✅ Sí (secuencia local con sync) |

**Métodos públicos:**

```typescript
class CodigoCasoGenerator {
  async generateCodigo(anio: number): Promise<Result<CodigoCasoNN, Error>>;
  async generateCodigoOffline(): Promise<Result<CodigoCasoNN, Error>>;
  private async getNextSequence(anio: number): Promise<number>;
  private async resetSequence(anio: number): Promise<void>;
  private validateFormat(codigo: CodigoCasoNN): boolean;
}
```

---

#### **C-012: DeadlineCalculator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Calculator Control |
| **Responsabilidad** | Calcular deadline de regularización (90 días) y alertas escalonadas |
| **Dependencias** | AlertScheduler |
| **Patrón** | Date calculation + alert scheduling |
| **RFs Relacionados** | RF-032, RF-057 a RF-063 |
| **RNFs Relacionados** | RNF-020 |
| **Offline** | ✅ Sí (cálculo local) |

**Métodos públicos:**

```typescript
class DeadlineCalculator {
  async calculateDeadline(fechaRegistro: Date, diasPlazo: number): Promise<Result<DeadlineRegularizacion, Error>>;
  async calculateAlertas(deadline: DeadlineRegularizacion): Promise<Result<AlertaRegularizacion[], Error>>;
  private calculateFechaDeadline(fechaRegistro: Date, diasPlazo: number): Date;
  private calculateAlerta30Dias(fechaDeadline: Date): Date;
  private calculateAlerta7Dias(fechaDeadline: Date): Date;
  private calculateAlertaEnDeadline(fechaDeadline: Date): Date;
  private calculateAlertaPostDeadline(fechaDeadline: Date): Date;
}
```

---

#### **C-013: AlertScheduler**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Scheduler Control |
| **Responsabilidad** | Programar 4 alertas escalonadas para deadline de regularización |
| **Dependencias** | NOTIFY Interface, Database |
| **Patrón** | Scheduled task management |
| **RFs Relacionados** | RF-057 a RF-063 |
| **RNFs Relacionados** | RNF-020 |
| **Offline** | ❌ No (requiere servidor) |

**Métodos públicos:**

```typescript
class AlertScheduler {
  async scheduleAlerts(alertas: AlertaRegularizacion[]): Promise<Result<void, Error>>;
  async cancelAlerts(equinoNNId: UUID): Promise<Result<void, Error>>;
  async resendAlerts(equinoNNId: UUID): Promise<Result<void, Error>>;
  private scheduleAlert(alerta: AlertaRegularizacion): Promise<void>;
  private notifyRecipients(alerta: AlertaRegularizacion): Promise<void>;
  private markAsSent(alertaId: UUID): Promise<void>;
}
```

---

#### **C-017: SyncManager (KIDŌ)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Sync Control |
| **Responsabilidad** | Sincronizar datos offline con servidor cuando hay conectividad |
| **Dependencias** | KIDŌ Engine, SQLCipher, CRDTs, RegistrationCoordinator |
| **Patrón** | Offline-first sync with conflict resolution |
| **RFs Relacionados** | RF-011, RF-012 |
| **RNFs Relacionados** | RNF-021, RNF-022 |
| **Offline** | ✅ Sí (es el componente offline) |

**Métodos públicos:**

```typescript
class SyncManager {
  async syncPendingData(): Promise<Result<void, Error>>;
  async enqueueForSync(data: EquinoNNData): Promise<Result<void, Error>>;
  async resolveConflicts(local: EquinoNNData, remote: EquinoNNData): Promise<Result<EquinoNNData, Error>>;
  async checkConnectivity(): Promise<boolean>;
  private async syncWithCRDTs(local: EquinoNNData, remote: EquinoNNData): Promise<EquinoNNData>;
  private async syncWithServerWins(local: EquinoNNData, remote: EquinoNNData): Promise<EquinoNNData>;
  private async syncWithLocalWins(local: EquinoNNData, remote: EquinoNNData): Promise<EquinoNNData>;
  private async retrySync(data: EquinoNNData, attempt: number): Promise<void>;
}
```

---

#### **C-018: DenunciaLinker**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Linker Control |
| **Responsabilidad** | Vincular denuncia opcional con equino NN y activar Legal Hold |
| **Dependencias** | HOUSHI Interface, EquinoNN, DenunciaAsociada |
| **Patrón** | Optional linking with automatic Legal Hold activation |
| **RFs Relacionados** | RF-076 a RF-080 |
| **RNFs Relacionados** | RNF-034 |
| **Offline** | ❌ No (requiere HOUSHI) |

**Métodos públicos:**

```typescript
class DenunciaLinker {
  async linkDenuncia(equinoNN: EquinoNN, denuncia: DenunciaAsociada): Promise<Result<void, Error>>;
  async unlinkDenuncia(equinoNN: EquinoNN): Promise<Result<void, Error>>;
  async activateLegalHold(equinoNN: EquinoNN): Promise<Result<void, Error>>;
  async deactivateLegalHold(equinoNN: EquinoNN): Promise<Result<void, Error>>;
  async protectDenuncianteIdentity(denuncia: DenunciaAsociada): Promise<Result<void, Error>>;
  private async validateDenunciaWithHOUSHI(denuncia: DenunciaAsociada): Promise<boolean>;
  private async generateZKPProof(denuncianteDID: DID): Promise<string>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Offline |
|----|--------|------|----------------|------------------|---------|
| **E-001** | EquinoNN | Aggregate Root | ✅ Sí | RF-001 a RF-080 | ✅ Sí |
| **E-002** | FotoReseña | Entity | ❌ No | RF-001 a RF-008 | ✅ Sí |
| **E-003** | UbicacionGeneralizada | Entity | ❌ No | RF-016, RF-017 | ✅ Sí |
| **E-004** | EquipoRescate | Entity | ❌ No | RF-021, RF-022 | ❌ No |
| **E-005** | DenunciaAsociada | Entity | ❌ No | RF-076 a RF-080 | ❌ No |
| **E-006** | Identificador | Entity | ❌ No | RF-011 a RF-017 | ❌ No |
| **E-007** | Propietario | Entity | ❌ No | RF-026 a RF-030 | ❌ No |

### 8.2. Descripción Detallada de Entities

#### **E-001: EquinoNN (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Representar un equino no identificado con identidad provisional |
| **Invariantes** | INV-UC02-001 a INV-UC02-018 |
| **Relaciones** | 1..* FotoReseña, 1 UbicacionGeneralizada, 1 EquipoRescate, 0..1 DenunciaAsociada |
| **RFs Relacionados** | RF-001 a RF-080 |
| **RNFs Relacionados** | RNF-001 a RNF-071 |
| **Offline** | ✅ Sí (con KIDŌ) |

**Métodos públicos:**

```typescript
class EquinoNN extends AggregateRoot<EquinoNNProps> {
  static create(command: CrearEquinoNNCommand): Result<EquinoNN, Error>;
  agregarFotoReseña(foto: FotoReseña): Result<void, Error>;
  asignarUbicacion(ubicacion: UbicacionGeneralizada): Result<void, Error>;
  asignarEquipoRescate(equipo: EquipoRescate): Result<void, Error>;
  vincularDenuncia(denuncia: DenunciaAsociada): Result<void, Error>;
  activarLegalHold(): Result<void, Error>;
  desactivarLegalHold(): Result<void, Error>;
  regularizar(did: DID, identificadores: Identificador[]): Result<void, Error>;
  calcularDiasRestantes(): number;
  estaVencido(): boolean;
  requiereAtencionInmediata(): boolean;
}
```

---

#### **E-002: FotoReseña**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una foto de reseña gráfica del equino NN |
| **Invariantes** | INV-FOTO-001 a INV-FOTO-006 |
| **Relaciones** | Pertenece a 1 EquinoNN, contiene 1 FirmaHibrida |
| **RFs Relacionados** | RF-001 a RF-008 |
| **Offline** | ✅ Sí (almacenamiento local con SQLCipher) |

**Métodos públicos:**

```typescript
class FotoReseña extends Entity<FotoReseñaProps> {
  static crear(url: URI, hash: string, firma: FirmaHibrida): Result<FotoReseña, Error>;
  verificarIntegridad(): Result<boolean, Error>;
  sanitizarEXIF(): Result<void, Error>;
  esPrincipal(): boolean;
}
```

---

#### **E-003: UbicacionGeneralizada**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar la ubicación generalizada del hallazgo (nunca coordenadas exactas) |
| **Invariantes** | INV-UBI-001 a INV-UBI-005 |
| **Relaciones** | Pertenece a 1 EquinoNN, puede generalizarse desde CoordenadasGPS |
| **RFs Relacionados** | RF-016, RF-017 |
| **Offline** | ✅ Sí |

**Métodos públicos:**

```typescript
class UbicacionGeneralizada extends Entity<UbicacionGeneralizadaProps> {
  static crear(ciudad: string, region: string, pais: string): Result<UbicacionGeneralizada, Error>;
  static generalizarDeCoordenadas(coords: CoordenadasGPS): Result<UbicacionGeneralizada, Error>;
  validar(): Result<boolean, Error>;
  tieneCoordenadasExactas(): boolean;
}
```

---

#### **E-004: EquipoRescate**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar el equipo de rescate asignado al registro |
| **Invariantes** | INV-EQ-001 a INV-EQ-003 |
| **Relaciones** | Asignado a 1 EquinoNN, referencia a HITO para miembros |
| **RFs Relacionados** | RF-021, RF-022 |
| **Offline** | ❌ No (requiere validación con HITO) |

**Métodos públicos:**

```typescript
class EquipoRescate extends Entity<EquipoRescateProps> {
  validar(): Result<boolean, Error>;
  agregarMiembro(miembro: MiembroEquipo): Result<void, Error>;
  removerMiembro(actorDID: DID): Result<void, Error>;
  esActivo(): boolean;
}
```

---

#### **E-005: DenunciaAsociada**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una denuncia de maltrato asociada opcionalmente al equino NN |
| **Invariantes** | INV-DEN-001 a INV-DEN-004 |
| **Relaciones** | Vinculada a 1 EquinoNN (0..1), referencia a HOUSHI |
| **RFs Relacionados** | RF-076 a RF-080 |
| **Offline** | ❌ No (requiere validación con HOUSHI) |

**Métodos públicos:**

```typescript
class DenunciaAsociada extends Entity<DenunciaAsociadaProps> {
  static crear(numero: string, organismo: string): Result<DenunciaAsociada, Error>;
  activarLegalHold(): Result<void, Error>;
  protegerIdentidadDenunciante(): Result<void, Error>;
  validarConHOUSHI(): Promise<boolean>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Offline |
|----|-------|------|------------|------------|---------|
| **A-001** | Rescatista | Primario (Humano) | Alta | 🔴 Crítica | ✅ Sí |
| **A-002** | Coordinador de Santuario | Primario (Humano) | Media | 🟠 Alta | ❌ No |
| **A-003** | Veterinario de Guardia | Primario (Humano) | Baja | 🟡 Media | ❌ No |
| **A-004** | KIDŌ (Offline Engine) | Secundario (Sistema) | Alta | 🔴 Crítica | ✅ Sí |
| **A-005** | KIZUSHI | Secundario (Sistema) | Alta | 🔴 Crítica | ❌ No |
| **A-006** | SHUGO IAM | Secundario (Sistema) | Alta | 🔴 Crítica | ❌ No |
| **A-007** | HITO | Secundario (Sistema) | Media | 🟠 Alta | ❌ No |
| **A-008** | NOTIFY | Secundario (Sistema) | Media | 🟠 Alta | ❌ No |
| **A-009** | HOUSHI | Secundario (Sistema) | Baja | 🟡 Media | ❌ No |
| **A-010** | RESCUE | Secundario (Sistema) | Baja | 🟡 Media | ❌ No |
| **A-011** | Cámara del Dispositivo | Secundario (Hardware) | Alta | 🔴 Crítica | ✅ Sí |
| **A-012** | GPS del Dispositivo | Secundario (Hardware) | Media | 🟠 Alta | ✅ Sí |
| **A-013** | SENASA | Secundario (Sistema Externo) | Media | 🟠 Alta | ❌ No |
| **A-014** | Stud Books | Secundario (Sistema Externo) | Baja | 🟡 Media | ❌ No |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC02 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Rescatista → MobileApp |
| **R2** | Boundary → Control | ✅ Cumplida | MobileApp → RegistrationCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | RegistrationCoordinator → EquinoNN |
| **R4** | Control → Control | ✅ Cumplida | RegistrationCoordinator → PhotoValidator |
| **R5** | Entity → Entity | ✅ Cumplida | EquinoNN → FotoReseña |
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

title Validación de Reglas BCE — UC02 (疾風)

rectangle "✅ Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(Rescatista → MobileApp)" as R1
    rectangle "R2: Boundary → Control\n(MobileApp → RegistrationCoordinator)" as R2
    rectangle "R3: Control → Entity\n(RegistrationCoordinator → EquinoNN)" as R3
    rectangle "R4: Control → Control\n(RegistrationCoordinator → PhotoValidator)" as R4
    rectangle "R5: Entity → Entity\n(EquinoNN → FotoReseña)" as R5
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
| **MobileApp (B-001)** | RF-001 a RF-015, RF-060 a RF-068 | 28.75% |
| **WebForm (B-002)** | RF-001 a RF-015, RF-048 a RF-075 | 35% |
| **API Endpoint (B-003)** | RF-001 a RF-080 | 100% |
| **Cámara API (B-004)** | RF-001 a RF-008 | 10% |
| **GPS API (B-005)** | RF-016, RF-017 | 2.5% |
| **SHUGO Interface (B-006)** | RF-056, RF-057 | 2.5% |
| **KIZUSHI Interface (B-007)** | RF-050 a RF-056 | 8.75% |
| **HITO Interface (B-008)** | RF-021, RF-022 | 2.5% |
| **NOTIFY Interface (B-009)** | RF-057 a RF-063 | 8.75% |
| **HOUSHI Interface (B-010)** | RF-076 a RF-080 | 6.25% |
| **RESCUE Interface (B-011)** | RF-075 | 1.25% |
| **SENASA Interface (B-012)** | RF-069 | 1.25% |
| **StudBook Interface (B-013)** | RF-069 | 1.25% |
| **RegistrationCoordinator (C-001)** | RF-001 a RF-080 | 100% |
| **PhotoValidator (C-004)** | RF-001 a RF-003 | 3.75% |
| **EXIFSanitizer (C-005)** | RF-004 | 1.25% |
| **LocationGeneralizer (C-006)** | RF-016, RF-017 | 2.5% |
| **DescripcionValidator (C-007)** | RF-009 a RF-015 | 8.75% |
| **EquipoValidator (C-008)** | RF-021, RF-022 | 2.5% |
| **CondicionValidator (C-009)** | RF-013 | 1.25% |
| **DIDGenerator (C-010)** | RF-025 a RF-029 | 6.25% |
| **CodigoCasoGenerator (C-011)** | RF-026, RF-027 | 2.5% |
| **DeadlineCalculator (C-012)** | RF-032 | 1.25% |
| **AlertScheduler (C-013)** | RF-057 a RF-063 | 8.75% |
| **PersistenceManager (C-014)** | RF-034 a RF-041 | 10% |
| **EventPublisher (C-015)** | RF-042 a RF-049 | 10% |
| **SealingManager (C-016)** | RF-050 a RF-056 | 8.75% |
| **SyncManager (C-017)** | RF-011, RF-012 | 2.5% |
| **DenunciaLinker (C-018)** | RF-076 a RF-080 | 6.25% |
| **EquinoNN (E-001)** | RF-001 a RF-080 | 100% |
| **FotoReseña (E-002)** | RF-001 a RF-008 | 10% |
| **UbicacionGeneralizada (E-003)** | RF-016, RF-017 | 2.5% |
| **EquipoRescate (E-004)** | RF-021, RF-022 | 2.5% |
| **DenunciaAsociada (E-005)** | RF-076 a RF-080 | 6.25% |

### 11.2. Cobertura de Requisitos No Funcionales

| Componente | RNFs Cubiertos | % Cobertura |
|------------|----------------|-------------|
| **MobileApp (B-001)** | RNF-004, RNF-005, RNF-021, RNF-022, RNF-042 a RNF-052 | 22.5% |
| **API Endpoint (B-003)** | RNF-001 a RNF-026 | 36.6% |
| **Cámara API (B-004)** | RNF-040, RNF-050 | 2.8% |
| **GPS API (B-005)** | RNF-041, RNF-050 | 2.8% |
| **RegistrationCoordinator (C-001)** | RNF-001 a RNF-071 | 100% |
| **PhotoValidator (C-004)** | RNF-040 | 1.4% |
| **EXIFSanitizer (C-005)** | RNF-040, RNF-041 | 2.8% |
| **LocationGeneralizer (C-006)** | RNF-041 | 1.4% |
| **DIDGenerator (C-010)** | RNF-021 | 1.4% |
| **CodigoCasoGenerator (C-011)** | RNF-021 | 1.4% |
| **DeadlineCalculator (C-012)** | RNF-020 | 1.4% |
| **AlertScheduler (C-013)** | RNF-020 | 1.4% |
| **PersistenceManager (C-014)** | RNF-014, RNF-041 | 2.8% |
| **EventPublisher (C-015)** | RNF-018 | 1.4% |
| **SealingManager (C-016)** | RNF-068 | 1.4% |
| **SyncManager (C-017)** | RNF-021, RNF-022 | 2.8% |
| **EquinoNN (E-001)** | RNF-001 a RNF-071 | 100% |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Offline |
|---------------------------------|----------------|------|---------|
| **Iniciar registro NN** | MobileApp, WebForm | Boundary | ✅ |
| **Validar autenticación** | AuthenticationValidator | Control | ❌ |
| **Validar permisos** | AuthorizationValidator | Control | ❌ |
| **Capturar foto de reseña** | Cámara API, PhotoValidator | Boundary + Control | ✅ |
| **Sanitizar EXIF** | EXIFSanitizer | Control | ✅ |
| **Ingresar descripción física** | MobileApp, WebForm, DescripcionValidator | Boundary + Control | ✅ |
| **Ingresar ubicación** | GPS API, LocationGeneralizer | Boundary + Control | ✅ |
| **Seleccionar equipo de rescate** | HITO Interface, EquipoValidator | Boundary + Control | ❌ |
| **Indicar condición del equino** | CondicionValidator | Control | ✅ |
| **Indicar denuncia asociada** | HOUSHI Interface, DenunciaLinker | Boundary + Control | ❌ |
| **Revisar resumen** | MobileApp, WebForm | Boundary | ✅ |
| **Confirmar registro** | MobileApp, WebForm | Boundary | ✅ |
| **Generar UUID v4** | DIDGenerator | Control | ✅ |
| **Generar DID provisional** | DIDGenerator | Control | ✅ |
| **Generar código de caso NN** | CodigoCasoGenerator | Control | ✅ |
| **Crear DID Document** | DIDGenerator | Control | ✅ |
| **Calcular deadline** | DeadlineCalculator | Control | ✅ |
| **Programar alertas** | AlertScheduler | Control | ❌ |
| **Persistir en BD** | PersistenceManager | Control | ❌ |
| **Almacenar foto en S3** | PersistenceManager | Control | ❌ |
| **Emitir evento** | EventPublisher | Control | ❌ |
| **Sellar con PQC + LTV** | SealingManager | Control | ❌ |
| **Sincronizar offline** | SyncManager | Control | ✅ |
| **Notificar éxito** | NOTIFY Interface | Boundary | ❌ |
| **Incrementar métrica** | RegistrationCoordinator | Control | ❌ |
| **Loguear operación** | KIZUSHI Interface | Boundary | ❌ |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 16 | 38.1% |
| **Control** | 22 | 52.4% |
| **Entity** | 4 | 9.5% |
| **TOTAL** | **42** | **100%** |

### 12.3. Distribución de Actividades Offline vs. Online

| Modo | Cantidad de Actividades | % del Total |
|------|-------------------------|-------------|
| **Offline** | 18 | 42.9% |
| **Online** | 24 | 57.1% |
| **TOTAL** | **42** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | MobileApp, WebForm, API Endpoint |
| **CapturandoFoto** | Cámara API, PhotoValidator, MobileApp, WebForm |
| **SanitizandoEXIF** | EXIFSanitizer, FotoReseña |
| **IngresandoDatos** | MobileApp, WebForm, DescripcionValidator, LocationGeneralizer, EquipoValidator, CondicionValidator |
| **ValidandoDescripcion** | DescripcionValidator, DescripcionFisica |
| **GeneralizandoUbicacion** | GPS API, LocationGeneralizer, CoordenadasGPS, UbicacionGeneralizada |
| **ValidandoEquipo** | HITO Interface, EquipoValidator, EquipoRescate |
| **GenerandoIdentidad** | DIDGenerator, CodigoCasoGenerator, DIDProvisional, CodigoCasoNN |
| **CalculandoDeadline** | DeadlineCalculator, DeadlineRegularizacion, AlertaRegularizacion |
| **Persistiendo** | PersistenceManager, EquinoNN, FotoReseña, UbicacionGeneralizada, EquipoRescate |
| **EmitiendoEvento** | EventPublisher, EquinoNN, Kafka |
| **Sellando** | SealingManager, KIZUSHI Interface, FirmaHibrida |
| **ProgramandoAlertas** | AlertScheduler, NOTIFY Interface, AlertaRegularizacion |
| **Completed** | API Endpoint, NOTIFY Interface, RegistrationCoordinator |
| **Failed** | API Endpoint, RegistrationCoordinator |
| **EventPending** | EventPublisher, KIZUSHI Interface |
| **OfflineIdle** | KIDŌ, MobileApp |
| **OfflineCapturando** | KIDŌ, Cámara API, PhotoValidator |
| **OfflineIngresando** | KIDŌ, MobileApp, DescripcionValidator |
| **OfflineGenerando** | KIDŌ, DIDGenerator, CodigoCasoGenerator |
| **OfflinePending** | KIDŌ, SyncManager, SQLCipher |
| **Syncing** | SyncManager, RegistrationCoordinator, CRDTs |
| **DLQ** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 23 |
| **Estados cubiertos por componentes** | 23 |
| **% Cobertura** | 100% |
| **Estados offline** | 6 |
| **Estados online** | 17 |
| **Estados con múltiples componentes** | 15 |
| **Estados con un solo componente** | 8 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Registro Exitoso Online (Happy Path)

```
Rescatista → MobileApp: Inicia registro NN
MobileApp → CameraAPI: Solicita captura de foto
CameraAPI → Rescatista: Solicita permisos de cámara
Rescatista → CameraAPI: Confirma permisos
CameraAPI → PhotoValidator: Retorna foto capturada
PhotoValidator → EXIFSanitizer: Foto válida
EXIFSanitizer → MobileApp: Foto sanitizada con hash SHA-512
MobileApp → RegistrationCoordinator: Submit datos
RegistrationCoordinator → AuthenticationValidator: Validar token
AuthenticationValidator → SHUGO Interface: Introspect token
SHUGO Interface → SHUGO IAM: OIDC introspection
SHUGO IAM → AuthenticationValidator: Claims válidos
AuthenticationValidator → RegistrationCoordinator: Token válido
RegistrationCoordinator → AuthorizationValidator: Validar permisos
AuthorizationValidator → SHUGO Interface: Evaluate policies
SHUGO Interface → SHUGO IAM: OPA/Rego evaluation
SHUGO IAM → AuthorizationValidator: Allow decision
AuthorizationValidator → RegistrationCoordinator: Permisos OK
RegistrationCoordinator → DescripcionValidator: Validar descripción
DescripcionValidator → RegistrationCoordinator: Descripción válida
RegistrationCoordinator → GPSAPI: Solicitar ubicación
GPSAPI → Rescatista: Solicita permisos GPS
Rescatista → GPSAPI: Confirma permisos
GPSAPI → LocationGeneralizer: Retorna coordenadas
LocationGeneralizer → RegistrationCoordinator: Ubicación generalizada
RegistrationCoordinator → HITO Interface: Validar equipo
HITO Interface → HITO: REST call
HITO → EquipoValidator: Equipo válido
EquipoValidator → RegistrationCoordinator: Equipo OK
RegistrationCoordinator → CondicionValidator: Validar condición
CondicionValidator → RegistrationCoordinator: Condición válida
RegistrationCoordinator → DIDGenerator: Generar DID provisional
DIDGenerator → KIZUSHI Interface: Publicar DID Document
KIZUSHI Interface → KIZUSHI: Publish
KIZUSHI → DIDGenerator: Confirmación
DIDGenerator → RegistrationCoordinator: DID provisional generado
RegistrationCoordinator → CodigoCasoGenerator: Generar código caso
CodigoCasoGenerator → RegistrationCoordinator: Código NN-2026-00142
RegistrationCoordinator → DeadlineCalculator: Calcular deadline
DeadlineCalculator → AlertScheduler: Programar 4 alertas
AlertScheduler → NOTIFY Interface: Enviar alertas
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → AlertScheduler: Ack
AlertScheduler → RegistrationCoordinator: Alertas programadas
RegistrationCoordinator → PersistenceManager: Persistir datos
PersistenceManager → EquinoNN: Create
PersistenceManager → FotoReseña: Create
PersistenceManager → UbicacionGeneralizada: Create
PersistenceManager → EquipoRescate: Create/Reference
PersistenceManager → RegistrationCoordinator: Persistencia OK
RegistrationCoordinator → EventPublisher: Emitir evento
EventPublisher → Kafka: Publish EquinoNNCreado
Kafka → EventPublisher: Ack
EventPublisher → RegistrationCoordinator: Evento emitido
RegistrationCoordinator → SealingManager: Sellar evento
SealingManager → KIZUSHI Interface: Seal with PQC + LTV
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → SealingManager: ltv_archive_ref
SealingManager → RegistrationCoordinator: Evento sellado
RegistrationCoordinator → API Endpoint: Construir response
API Endpoint → MobileApp: HTTP 201 + EquinoNNResponse
MobileApp → Rescatista: Muestra confirmación con DID provisional
```

**Duración total estimada:** ~800ms (p50), ~1500ms (p95)

---

### 14.2. Flujo 2: Registro Offline (KIDŌ)

```
Rescatista → MobileApp: Inicia registro NN (sin conectividad)
MobileApp → KIDŌ Engine: Detectar modo offline
KIDŌ Engine → MobileApp: Modo offline activado
MobileApp → CameraAPI: Solicita captura de foto
CameraAPI → PhotoValidator: Retorna foto capturada
PhotoValidator → EXIFSanitizer: Foto válida
EXIFSanitizer → MobileApp: Foto sanitizada
MobileApp → RegistrationCoordinator: Submit datos (local)
RegistrationCoordinator → DescripcionValidator: Validar descripción (local)
DescripcionValidator → RegistrationCoordinator: Descripción válida
RegistrationCoordinator → LocationGeneralizer: Generalizar ubicación (local)
LocationGeneralizer → RegistrationCoordinator: Ubicación generalizada
RegistrationCoordinator → EquipoValidator: Validar equipo (cache local)
EquipoValidator → RegistrationCoordinator: Equipo válido (cache)
RegistrationCoordinator → CondicionValidator: Validar condición
CondicionValidator → RegistrationCoordinator: Condición válida
RegistrationCoordinator → DIDGenerator: Generar DID provisional (local)
DIDGenerator → RegistrationCoordinator: DID provisional generado
RegistrationCoordinator → CodigoCasoGenerator: Generar código caso (local)
CodigoCasoGenerator → RegistrationCoordinator: Código NN-2026-00143
RegistrationCoordinator → DeadlineCalculator: Calcular deadline (local)
DeadlineCalculator → RegistrationCoordinator: Deadline calculado
RegistrationCoordinator → KIDŌ Engine: Almacenar en SQLCipher
KIDŌ Engine → MobileApp: Confirmación local
MobileApp → Rescatista: Muestra confirmación offline
... (Cuando hay conectividad) ...
KIDŌ Engine → SyncManager: Detectar conectividad
SyncManager → RegistrationCoordinator: Iniciar sync
RegistrationCoordinator → AuthenticationValidator: Validar token (online)
AuthenticationValidator → SHUGO Interface: Introspect token
SHUGO Interface → SHUGO IAM: OIDC introspection
SHUGO IAM → AuthenticationValidator: Claims válidos
RegistrationCoordinator → PersistenceManager: Persistir datos (online)
PersistenceManager → EquinoNN: Create
PersistenceManager → FotoReseña: Create
PersistenceManager → UbicacionGeneralizada: Create
PersistenceManager → EquipoRescate: Create/Reference
PersistenceManager → RegistrationCoordinator: Persistencia OK
RegistrationCoordinator → EventPublisher: Emitir evento
EventPublisher → Kafka: Publish EquinoNNCreado
Kafka → EventPublisher: Ack
RegistrationCoordinator → SealingManager: Sellar evento
SealingManager → KIZUSHI Interface: Seal with PQC + LTV
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → SealingManager: ltv_archive_ref
RegistrationCoordinator → AlertScheduler: Programar alertas
AlertScheduler → NOTIFY Interface: Enviar alertas
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → AlertScheduler: Ack
RegistrationCoordinator → SyncManager: Sync completado
SyncManager → KIDŌ Engine: Marcar como sincronizado
KIDŌ Engine → MobileApp: Notificar sync exitoso
MobileApp → Rescatista: Muestra "Sync completado"
```

**Duración total estimada:** ~300ms offline + ~500ms sync = ~800ms total

---

### 14.3. Flujo 3: Fallo de Autenticación

```
Rescatista → MobileApp: Inicia registro NN
MobileApp → RegistrationCoordinator: Submit datos
RegistrationCoordinator → AuthenticationValidator: Validar token
AuthenticationValidator → SHUGO Interface: Introspect token
SHUGO Interface → SHUGO IAM: OIDC introspection
SHUGO IAM → AuthenticationValidator: Token inválido/expirado
AuthenticationValidator → RegistrationCoordinator: Fallo de autenticación
RegistrationCoordinator → API Endpoint: Retornar error
API Endpoint → MobileApp: HTTP 401 AUTHENTICATION_REQUIRED
MobileApp → Rescatista: Muestra error de autenticación
```

**Duración total estimada:** ~50ms

---

### 14.4. Flujo 4: Foto con EXIF Malicioso

```
Rescatista → MobileApp: Inicia registro NN
MobileApp → CameraAPI: Solicita captura de foto
CameraAPI → PhotoValidator: Retorna foto capturada
PhotoValidator → EXIFSanitizer: Foto válida
EXIFSanitizer → EXIFSanitizer: Detecta EXIF con ubicación exacta
EXIFSanitizer → EXIFSanitizer: Sanitiza EXIF automáticamente
EXIFSanitizer → KIZUSHI Interface: Loguea sanitización
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → EXIFSanitizer: Confirmación
EXIFSanitizer → MobileApp: Foto sanitizada
MobileApp → RegistrationCoordinator: Submit datos
... (continúa flujo normal) ...
```

**Duración total estimada:** ~200ms (incluye sanitización)

---

### 14.5. Flujo 5: KIZUSHI Falla (Recovery)

```
Rescatista → MobileApp: Inicia registro NN
... (flujos 1-4 exitosos hasta Persistiendo) ...
RegistrationCoordinator → EventPublisher: Emitir evento
EventPublisher → Kafka: Publish EquinoNNCreado
Kafka → EventPublisher: Ack
EventPublisher → RegistrationCoordinator: Evento emitido
RegistrationCoordinator → SealingManager: Sellar evento
SealingManager → KIZUSHI Interface: Seal with PQC + LTV
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → KIZUSHI Interface: Timeout
KIZUSHI Interface → SealingManager: Fallo de KIZUSHI
SealingManager → RegistrationCoordinator: KIZUSHI no disponible
RegistrationCoordinator → EventPublisher: Bufferizar evento
EventPublisher → LocalBuffer: Store event
LocalBuffer → EventPublisher: Buffered
EventPublisher → RegistrationCoordinator: Evento bufferizado
RegistrationCoordinator → API Endpoint: Retornar 202
API Endpoint → MobileApp: HTTP 202 EVENT_PENDING
MobileApp → Rescatista: Muestra "Registro exitoso, evento pendiente de sellado"
... (Background retry) ...
EventPublisher → KIZUSHI Interface: Retry seal
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → KIZUSHI Interface: OK
KIZUSHI Interface → EventPublisher: Sellado OK
EventPublisher → RegistrationCoordinator: Evento sellado
RegistrationCoordinator → AlertScheduler: Programar alertas
AlertScheduler → NOTIFY Interface: Enviar alertas
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → AlertScheduler: Ack
RegistrationCoordinator → MobileApp: Notificar éxito
MobileApp → Rescatista: Muestra "Sellado completado"
```

**Duración total estimada:** ~1000ms (sin contar retry background)

---

### 14.6. Flujo 6: Con Denuncia Asociada

```
Rescatista → MobileApp: Inicia registro NN
... (flujos 1-5 exitosos hasta CondicionValidator) ...
RegistrationCoordinator → CondicionValidator: Validar condición
CondicionValidator → RegistrationCoordinator: Condición válida
Rescatista → MobileApp: Marca checkbox "Hay denuncia asociada"
MobileApp → RegistrationCoordinator: Submit con denuncia
RegistrationCoordinator → HOUSHI Interface: Validar denuncia
HOUSHI Interface → HOUSHI: REST call
HOUSHI → DenunciaLinker: Denuncia válida
DenunciaLinker → RegistrationCoordinator: Denuncia OK
RegistrationCoordinator → DenunciaLinker: Vincular denuncia
DenunciaLinker → DenunciaAsociada: Create
DenunciaLinker → EquinoNN: Activar Legal Hold
EquinoNN → DenunciaLinker: Legal Hold activado
DenunciaLinker → HOUSHI Interface: Notificar vinculación
HOUSHI Interface → HOUSHI: REST call
HOUSHI → DenunciaLinker: Confirmación
DenunciaLinker → RegistrationCoordinator: Denuncia vinculada
... (continúa flujo normal) ...
```

**Duración total estimada:** ~2500ms (incluye validación HOUSHI)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Componente

| Componente | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|------------|----------------------|----------------------------|
| **MobileApp (B-001)** | Device certificate, jailbreak detection, SQLCipher | Spoofing, tampering |
| **Cámara API (B-004)** | Input validation, size limit | Injection, DoS |
| **GPS API (B-005)** | Permission control, accuracy limit | Information disclosure |
| **PhotoValidator (C-004)** | Format validation, size limit | Injection, tampering |
| **EXIFSanitizer (C-005)** | Metadata stripping, hash calculation | Information disclosure |
| **LocationGeneralizer (C-006)** | Coordinate generalization, privacy filter | Information disclosure |
| **AuthenticationValidator (C-002)** | Token validation, MFA check | Spoofing |
| **AuthorizationValidator (C-003)** | RBAC + ABAC + ReBAC, SoD check | Elevation of privilege |
| **DIDGenerator (C-010)** | UUID v4 entropy, key generation | Spoofing |
| **PersistenceManager (C-014)** | ACID transactions, encryption at rest | Tampering |
| **EventPublisher (C-015)** | Idempotency keys, at-least-once delivery | Repudiation |
| **SealingManager (C-016)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **SyncManager (C-017)** | CRDTs, conflict resolution, encryption | Tampering, information disclosure |
| **DenunciaLinker (C-018)** | ZKP proofs, Legal Hold activation | Information disclosure, repudiation |
| **EquinoNN (E-001)** | Invariantes de dominio, versionado | Tampering |
| **FotoReseña (E-002)** | Hash integrity, PQC signatures | Tampering, repudiation |
| **UbicacionGeneralizada (E-003)** | No exact coordinates, privacy filter | Information disclosure |
| **DenunciaAsociada (E-005)** | ZKP anonymity, Legal Hold | Information disclosure, repudiation |

### 15.2. Privacidad por Componente

| Componente | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|------------|------------------|----------------------|------------------------|
| **MobileApp (B-001)** | Foto, ubicación GPS | 🟠 Restringido | EXIF sanitization, location generalization |
| **Cámara API (B-004)** | Foto con EXIF | 🟠 Restringido | EXIF stripping |
| **GPS API (B-005)** | Coordenadas exactas | 🔴 Crítico | Generalization, no storage |
| **PhotoValidator (C-004)** | Foto | 🟠 Restringido | Validation, no storage |
| **EXIFSanitizer (C-005)** | Metadatos EXIF | 🔴 Crítico | Stripping, logging |
| **LocationGeneralizer (C-006)** | Coordenadas → Ciudad/Región | 🟡 Confidencial | Generalization algorithm |
| **EquinoNN (E-001)** | Todos los datos del equino NN | 🟠 Restringido | Encryption, access control |
| **FotoReseña (E-002)** | Foto con hash | 🟠 Restringido | Hash, PQC signature |
| **UbicacionGeneralizada (E-003)** | Ciudad/Región | 🟢 Público | No exact coordinates |
| **DenunciaAsociada (E-005)** | Número de denuncia, denunciante | 🔴 Crítico | ZKP, Legal Hold |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Componentes Afectados |
|---------|----------------|----------------------|
| **Autenticación** | OAuth 2.0 + MFA | B-001, B-002, B-003, C-002 |
| **Autorización** | RBAC + ABAC + ReBAC | C-003 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | E-001 a E-007 |
| **Cifrado local (offline)** | SQLCipher | B-001, C-017 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | C-016, E-002 |
| **Audit trail** | KIZUSHI WORM | C-016, B-007 |
| **Rate limiting** | Per tenant + endpoint | B-003 |
| **Input validation** | JSON Schema + custom | C-004, C-007 |
| **Output sanitization** | EXIF stripping, location generalization | C-005, C-006 |
| **Secret management** | KMS + HSM | C-010, C-016 |
| **Device attestation** | Jailbreak detection | B-001 |
| **Biometric auth** | FaceID/TouchID | B-001 |
| **Remote wipe** | Capacidad de borrar datos remotos | B-001, C-017 |

---

## 16. Consideraciones de Performance

### 16.1. Latencia por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **MobileApp (B-001)** | 200ms | 400ms | 600ms | < 500ms render |
| **WebForm (B-002)** | 100ms | 200ms | 300ms | < 200ms render |
| **API Endpoint (B-003)** | 50ms | 100ms | 200ms | < 200ms |
| **Cámara API (B-004)** | 300ms | 450ms | 500ms | < 500ms capture |
| **GPS API (B-005)** | 50ms | 90ms | 100ms | < 100ms |
| **SHUGO Interface (B-006)** | 5ms | 10ms | 20ms | < 50ms |
| **KIZUSHI Interface (B-007)** | 100ms | 180ms | 200ms | < 200ms |
| **HITO Interface (B-008)** | 50ms | 90ms | 100ms | < 100ms |
| **NOTIFY Interface (B-009)** | 200ms | 400ms | 500ms | < 500ms async |
| **HOUSHI Interface (B-010)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **RESCUE Interface (B-011)** | 200ms | 400ms | 500ms | < 500ms async |
| **SENASA Interface (B-012)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **StudBook Interface (B-013)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **RegistrationCoordinator (C-001)** | 600ms | 1200ms | 1800ms | < 1500ms |
| **AuthenticationValidator (C-002)** | 5ms | 10ms | 20ms | < 50ms |
| **AuthorizationValidator (C-003)** | 20ms | 40ms | 50ms | < 50ms |
| **PhotoValidator (C-004)** | 20ms | 40ms | 50ms | < 50ms |
| **EXIFSanitizer (C-005)** | 50ms | 90ms | 100ms | < 100ms |
| **LocationGeneralizer (C-006)** | 30ms | 45ms | 50ms | < 50ms |
| **DescripcionValidator (C-007)** | 5ms | 8ms | 10ms | < 10ms |
| **EquipoValidator (C-008)** | 50ms | 90ms | 100ms | < 100ms |
| **CondicionValidator (C-009)** | 2ms | 4ms | 5ms | < 5ms |
| **DIDGenerator (C-010)** | 100ms | 130ms | 150ms | < 150ms |
| **CodigoCasoGenerator (C-011)** | 5ms | 8ms | 10ms | < 10ms |
| **DeadlineCalculator (C-012)** | 30ms | 45ms | 50ms | < 50ms |
| **AlertScheduler (C-013)** | 150ms | 180ms | 200ms | < 200ms |
| **PersistenceManager (C-014)** | 30ms | 45ms | 50ms | < 50ms |
| **EventPublisher (C-015)** | 10ms | 15ms | 20ms | < 20ms |
| **SealingManager (C-016)** | 300ms | 450ms | 500ms | < 500ms |
| **SyncManager (C-017)** | Variable | Variable | Variable | — |
| **DenunciaLinker (C-018)** | 1000ms | 1800ms | 2000ms | < 2000ms |

### 16.2. Bottlenecks Identificados

| Bottleneck | Componente | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Cámara capture** | B-004 | Hardware lento en dispositivos antiguos | Fallback a galería, compression | UX Lead |
| **EXIF sanitization** | C-005 | Librería pesada | Web Worker, async processing | Security Engineer |
| **HOUSHI validation** | B-010, C-018 | API externa lenta | Circuit breaker + fallback | Integration Lead |
| **SENASA/StudBook APIs** | B-012, B-013 | APIs externas lentas | Circuit breaker + fallback | Integration Lead |
| **PQC signing** | C-016 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **KIZUSHI WORM storage** | B-007, C-016 | I/O intensivo | Buffer + batch writes | SRE Lead |
| **Database writes** | C-014 | Múltiples inserts | Batch insert + connection pooling | DBA Lead |
| **Alert scheduling** | C-013 | 4 alertas en paralelo | Batch scheduling | SRE Lead |

### 16.3. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de autenticación** | C-002 | -80% latencia | SHUGO token cache (5 min TTL) |
| **Cache de equipos** | C-008 | -90% latencia | HITO equipos cache (15 min TTL) |
| **EXIF sanitization async** | C-005 | No bloquea | Web Worker |
| **Location caching** | C-006 | -50% latencia | Cache de ubicaciones frecuentes |
| **Generación en paralelo** | C-010, C-011 | -30% latencia | DID + código en paralelo |
| **Persistencia en paralelo** | C-014 | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | C-015 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | C-016 | No bloquea | Buffer + retry si KIZUSHI falla |
| **Alertas en batch** | C-013 | -40% latencia | Batch de 4 alertas |
| **Foto upload async** | B-004 | No bloquea | S3 multipart upload |
| **Offline-first** | B-001, C-017 | UX inmediata | KIDŌ local storage |

---

## 17. Consideraciones Offline-First (KIDŌ)

### 17.1. Componentes Offline

| Componente | Tipo | Responsabilidad Offline | Sync Strategy |
|------------|------|------------------------|---------------|
| **MobileApp (B-001)** | Boundary | UI offline, captura de foto, ingreso de datos | Sync cuando hay conexión |
| **KIDŌ Engine (A-004)** | Actor | Motor de sincronización | CRDTs + conflict resolution |
| **SQLCipher** | Storage | Almacenamiento local cifrado | Encryption at rest |
| **SyncManager (C-017)** | Control | Coordinación de sync | Queue + retry + backoff |
| **PhotoValidator (C-004)** | Control | Validación de foto offline | Local validation |
| **EXIFSanitizer (C-005)** | Control | Sanitización EXIF offline | Local processing |
| **LocationGeneralizer (C-006)** | Control | Generalización de ubicación offline | Local algorithm |
| **DescripcionValidator (C-007)** | Control | Validación de descripción offline | Local validation |
| **CondicionValidator (C-009)** | Control | Validación de condición offline | Local validation |
| **DIDGenerator (C-010)** | Control | Generación de DID provisional offline | Local UUID generation |
| **CodigoCasoGenerator (C-011)** | Control | Generación de código caso offline | Local sequence |
| **DeadlineCalculator (C-012)** | Control | Cálculo de deadline offline | Local calculation |

### 17.2. Estrategia de Sync

| Aspecto | Estrategia | Implementación |
|---------|------------|----------------|
| **Detección de conectividad** | Network status API | KIDŌ Engine |
| **Queue de sync** | FIFO, máx 1000 eventos | SyncManager |
| **Conflict resolution** | CRDTs (Yjs/Automerge) | SyncManager |
| **Retry strategy** | Exponential backoff | 1s, 2s, 4s, 8s, 16s, 32s |
| **Max retries** | 5 intentos | Luego manual trigger |
| **Storage limit** | 500MB local | Oldest-first eviction |
| **Encryption** | SQLCipher (AES-256) | KIDŌ Engine |
| **Authentication** | Device certificate | mTLS |
| **Authorization** | Token cache (1h TTL) | KIDŌ Engine |

### 17.3. Consideraciones de Seguridad Offline

| Control | Implementación | Justificación |
|---------|----------------|---------------|
| **SQLCipher encryption** | AES-256 para datos locales | Protección en dispositivo perdido |
| **Device certificate** | mTLS para sync | Autenticación de dispositivo |
| **Token cache** | JWT con TTL corto (1h) | Minimizar ventana de ataque |
| **Biometric auth** | FaceID/TouchID para app | Protección de acceso local |
| **Remote wipe** | Capacidad de borrar datos remotos | En caso de dispositivo perdido |
| **Jailbreak detection** | Detección de dispositivo comprometido | Prevención de ataques |
| **Local validation** | Validación de datos offline | Prevención de datos inválidos |
| **Sequence generation** | Código de caso con secuencia local | Prevención de colisiones |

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
| **MobileApp (B-001)** | RF-001 a RF-015, RF-060 a RF-068 | RNF-004, RNF-005, RNF-021, RNF-022, RNF-042 a RNF-052 | BR-UMA-008 a BR-013 | POST /v1/equinos/nn | — | UMA-02-T-E-01 |
| **API Endpoint (B-003)** | RF-001 a RF-080 | RNF-001 a RNF-026 | BR-UMA-001 a BR-035 | POST /v1/equinos/nn | EquinoNNCreado | UMA-02-T-I-01 |
| **RegistrationCoordinator (C-001)** | RF-001 a RF-080 | RNF-001 a RNF-071 | BR-UMA-001 a BR-035, BR-UC02-001 a BR-015 | POST /v1/equinos/nn | EquinoNNCreado | UMA-02-T-I-01 |
| **PhotoValidator (C-004)** | RF-001 a RF-003 | RNF-040 | BR-UMA-008 | Cámara API | — | UMA-02-T-U-01 |
| **EXIFSanitizer (C-005)** | RF-004 | RNF-040, RNF-041 | BR-UMA-034 | — | — | UMA-02-T-S-03 |
| **LocationGeneralizer (C-006)** | RF-016, RF-017 | RNF-041 | BR-UMA-036 | GPS API | — | UMA-02-T-S-04 |
| **DescripcionValidator (C-007)** | RF-009 a RF-015 | RNF-031 | BR-UMA-008 a BR-013 | POST /v1/equinos/nn | — | UMA-02-T-U-02 a 10 |
| **EquipoValidator (C-008)** | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-01 |
| **CondicionValidator (C-009)** | RF-013 | RNF-031 | BR-UC02-006 | POST /v1/equinos/nn | — | UMA-02-T-U-03 |
| **DIDGenerator (C-010)** | RF-025 a RF-029 | RNF-021 | — | DID Resolver | — | UMA-02-T-U-04 |
| **CodigoCasoGenerator (C-011)** | RF-026, RF-027 | RNF-021 | BR-UC02-007 | — | — | UMA-02-T-U-05 |
| **DeadlineCalculator (C-012)** | RF-032 | RNF-020 | BR-UC02-003, BR-004 | — | — | UMA-02-T-U-06 |
| **AlertScheduler (C-013)** | RF-057 a RF-063 | RNF-020 | BR-UC02-004 | NOTIFY API | AlertaProgramada | UMA-02-T-I-06 |
| **PersistenceManager (C-014)** | RF-034 a RF-041 | RNF-014, RNF-041 | — | — | — | UMA-02-T-I-02 |
| **EventPublisher (C-015)** | RF-042 a RF-049 | RNF-018 | — | Kafka | EquinoNNCreado | UMA-02-T-I-04 |
| **SealingManager (C-016)** | RF-050 a RF-056 | RNF-068 | — | KIZUSHI | EventSealed | UMA-02-T-I-05 |
| **SyncManager (C-017)** | RF-011, RF-012 | RNF-021, RNF-022 | — | KIDŌ API | SyncCompletado | UMA-02-T-I-07 |
| **DenunciaLinker (C-018)** | RF-076 a RF-080 | RNF-034 | BR-UC02-009, BR-010, BR-015 | HOUSHI API | DenunciaVinculada | UMA-02-T-I-08 |
| **EquinoNN (E-001)** | RF-001 a RF-080 | RNF-001 a RNF-071 | BR-UMA-001 a BR-035, BR-UC02-001 a BR-015 | POST /v1/equinos/nn | EquinoNNCreado | UMA-02-T-* |
| **FotoReseña (E-002)** | RF-001 a RF-008 | RNF-040 | BR-UMA-033, BR-034, BR-035 | POST /v1/equinos/nn/fotos | FotoReseñaAdjuntada | UMA-02-T-I-* |
| **UbicacionGeneralizada (E-003)** | RF-016, RF-017 | RNF-041 | BR-UMA-036 | POST /v1/equinos/nn | — | UMA-02-T-S-* |
| **EquipoRescate (E-004)** | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-* |
| **DenunciaAsociada (E-005)** | RF-076 a RF-080 | RNF-034 | BR-UMA-040 | HOUSHI API | DenunciaVinculada | UMA-02-T-I-* |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-UC02-001: Orchestrator Pattern con RegistrationCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de registro NN tiene 16+ pasos secuenciales con dependencias complejas, incluyendo offline-first.
- **Decisión:** Usar RegistrationCoordinator como orchestrator central en lugar de choreography distribuida.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-UC02-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** PhotoValidator, EXIFSanitizer, LocationGeneralizer, DescripcionValidator, EquipoValidator, CondicionValidator son responsabilidades distintas con diferentes SLAs.
- **Decisión:** Separar en 6 Validators independientes en lugar de un solo Validator.
- **Consecuencias:**
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-UC02-003: Boundaries Separados para Hardware (Cámara, GPS)

- **Estado**: ✅ Accepted
- **Contexto:** Cámara y GPS son hardware del dispositivo con SLAs y contratos diferentes.
- **Decisión:** Modelar cada hardware como un Boundary separado en lugar de un solo "Device" boundary.
- **Consecuencias:**
  - ✅ Circuit breakers independientes
  - ✅ Fallbacks específicos por hardware
  - ✅ Monitoring granular
  - ⚠️ Más boundaries que mantener
  - ⚠️ Complejidad de integración
  - ⚠️ Requiere adapters específicos

### 19.4. ADR-RD-UC02-004: SyncManager como Control Dedicado para Offline-First

- **Estado**: ✅ Accepted
- **Contexto:** El offline-first es crítico para rescatistas en campo; necesita un control dedicado.
- **Decisión:** Modelar SyncManager (KIDŌ) como control separado con responsabilidad exclusiva de sync.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Sync puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategia de sync
  - ⚠️ Dependencia de KIDŌ engine
  - ⚠️ Complejidad de conflict resolution
  - ⚠️ Requiere CRDTs

### 19.5. ADR-RD-UC02-005: DenunciaLinker como Control Opcional

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación con denuncias es opcional pero tiene implicaciones legales importantes (Legal Hold).
- **Decisión:** Modelar DenunciaLinker como control separado que solo se activa si hay denuncia.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Legal Hold automático
  - ✅ Integración con HOUSHI
  - ⚠️ Complejidad de integración
  - ⚠️ Legal Hold puede bloquear operaciones
  - ⚠️ Requiere coordinación con HOUSHI

### 19.6. ADR-RD-UC02-006: AlertScheduler como Control Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** Las 4 alertas escalonadas (30d, 7d, 0d, +7d) requieren programación y monitoreo.
- **Decisión:** Modelar AlertScheduler como control separado con responsabilidad exclusiva de alertas.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Alertas pueden evolucionar independientemente
  - ✅ Fácil reemplazo de estrategia de alertas
  - ⚠️ Dependencia de NOTIFY
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita monitoreo de alertas enviadas

### 19.7. ADR-RD-UC02-007: LocationGeneralizer con Privacy by Design

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino y al denunciante.
- **Decisión:** Modelar LocationGeneralizer como control que NUNCA almacena coordenadas exactas.
- **Consecuencias:**
  - ✅ Privacidad máxima
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Prevención de Linkability e Identifiability (LINDDUN)
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización
  - ⚠️ Posible frustración de rescatistas

### 19.8. ADR-RD-UC02-008: EXIFSanitizer como Control Obligatorio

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

### 19.9. ADR-RD-UC02-009: CodigoCasoGenerator con Secuencia Distribuida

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

### 19.10. ADR-RD-UC02-010: DeadlineCalculator con Alertas Escalonadas

- **Estado**: ✅ Accepted
- **Contexto:** El deadline de regularización de 90 días requiere alertas escalonadas para cumplir con Ley 14.346 y SENASA.
- **Decisión:** Modelar DeadlineCalculator con 4 alertas programadas (30d, 7d, 0d, +7d) y escalamiento a autoridades.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Posible sobrecarga de alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Escalamiento a autoridades puede ser sensible

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-UC02-001** | RegistrationCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-UC02-002** | EXIFSanitizer no sanitiza completamente | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-RD-UC02-003** | LocationGeneralizer es demasiado agresivo | 3 | 3 | 9 | Algoritmo configurable + review manual | Product Owner |
| **RISK-RD-UC02-004** | SyncManager pierde datos offline | 2 | 5 | 10 | CRDTs + local backup + retry logic | KIDŌ Lead |
| **RISK-RD-UC02-005** | AlertScheduler no programa alertas correctamente | 3 | 4 | 12 | Testing de scheduler + monitoring | SRE Lead |
| **RISK-RD-UC02-006** | CodigoCasoGenerator tiene colisiones | 2 | 4 | 8 | Secuencia distribuida + validación | DBA Lead |
| **RISK-RD-UC02-007** | DenunciaLinker activa Legal Hold incorrectamente | 2 | 4 | 8 | Review manual + SLA de resolución | Legal Counsel |
| **RISK-RD-UC02-008** | Cámara API no está disponible en dispositivo | 3 | 4 | 12 | Fallback a descripción textual + foto posterior | UX Lead |
| **RISK-RD-UC02-009** | GPS API no está disponible en dispositivo | 3 | 3 | 9 | Fallback a input manual | UX Lead |
| **RISK-RD-UC02-010** | Reglas BCE no se cumplen en implementación | 2 | 4 | 8 | ArchUnit tests + code review | Tech Lead |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Rescatista** | `:Rescatista` | Actor lifeline |
| **MobileApp** | `:MobileApp` | Boundary lifeline |
| **API Endpoint** | `:API_Endpoint` | Boundary lifeline |
| **RegistrationCoordinator** | `:RegistrationCoordinator` | Control lifeline |
| **PhotoValidator** | `:PhotoValidator` | Control lifeline |
| **EXIFSanitizer** | `:EXIFSanitizer` | Control lifeline |
| **LocationGeneralizer** | `:LocationGeneralizer` | Control lifeline |
| **DescripcionValidator** | `:DescripcionValidator` | Control lifeline |
| **EquipoValidator** | `:EquipoValidator` | Control lifeline |
| **CondicionValidator** | `:CondicionValidator` | Control lifeline |
| **DIDGenerator** | `:DIDGenerator` | Control lifeline |
| **CodigoCasoGenerator** | `:CodigoCasoGenerator` | Control lifeline |
| **DeadlineCalculator** | `:DeadlineCalculator` | Control lifeline |
| **AlertScheduler** | `:AlertScheduler` | Control lifeline |
| **PersistenceManager** | `:PersistenceManager` | Control lifeline |
| **EventPublisher** | `:EventPublisher` | Control lifeline |
| **SealingManager** | `:SealingManager` | Control lifeline |
| **SyncManager** | `:SyncManager` | Control lifeline |
| **DenunciaLinker** | `:DenunciaLinker` | Control lifeline |
| **EquinoNN** | `:EquinoNN` | Entity lifeline |
| **FotoReseña** | `:FotoReseña` | Entity lifeline |
| **UbicacionGeneralizada** | `:UbicacionGeneralizada` | Entity lifeline |
| **EquipoRescate** | `:EquipoRescate` | Entity lifeline |
| **DenunciaAsociada** | `:DenunciaAsociada` | Entity lifeline |
| **SHUGO IAM** | `:SHUGO_IAM` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |
| **HOUSHI** | `:HOUSHI` | System lifeline |
| **RESCUE** | `:RESCUE` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **StudBook** | `:StudBook` | System lifeline |
| **KIDŌ** | `:KIDO` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Rescatista | MobileApp | `iniciarRegistroNN()` | Sync |
| MobileApp | CameraAPI | `capturarFoto()` | Sync |
| CameraAPI | PhotoValidator | `validarFoto(foto)` | Sync |
| PhotoValidator | EXIFSanitizer | `sanitizarEXIF(foto)` | Sync |
| EXIFSanitizer | MobileApp | `fotoSanitizada` | Sync |
| MobileApp | RegistrationCoordinator | `registerEquinoNN(command)` | Sync |
| RegistrationCoordinator | AuthenticationValidator | `validateToken(token)` | Sync |
| AuthenticationValidator | SHUGO_IAM | `introspectToken(token)` | Sync |
| SHUGO_IAM | AuthenticationValidator | `claims` | Sync |
| RegistrationCoordinator | AuthorizationValidator | `checkPermission(claims)` | Sync |
| AuthorizationValidator | SHUGO_IAM | `evaluatePolicies(claims)` | Sync |
| SHUGO_IAM | AuthorizationValidator | `decision` | Sync |
| RegistrationCoordinator | PhotoValidator | `validatePhoto(photo)` | Sync |
| RegistrationCoordinator | EXIFSanitizer | `sanitizeEXIF(photo)` | Sync |
| RegistrationCoordinator | DescripcionValidator | `validateDescripcion(desc)` | Sync |
| RegistrationCoordinator | GPSAPI | `obtenerUbicacion()` | Sync |
| GPSAPI | LocationGeneralizer | `generalizar(coords)` | Sync |
| LocationGeneralizer | RegistrationCoordinator | `ubicacionGeneralizada` | Sync |
| RegistrationCoordinator | EquipoValidator | `validateEquipo(equipoId)` | Sync |
| EquipoValidator | HITO | `validateEquipo(equipoId)` | Sync |
| HITO | EquipoValidator | `equipoValido` | Sync |
| RegistrationCoordinator | CondicionValidator | `validateCondicion(condicion)` | Sync |
| RegistrationCoordinator | DIDGenerator | `generateDIDProvisional()` | Sync |
| DIDGenerator | KIZUSHI | `publishDIDDocument(did)` | Sync |
| KIZUSHI | DIDGenerator | `confirmacion` | Sync |
| RegistrationCoordinator | CodigoCasoGenerator | `generateCodigoCaso()` | Sync |
| RegistrationCoordinator | DeadlineCalculator | `calculateDeadline(fechaRegistro)` | Sync |
| DeadlineCalculator | AlertScheduler | `scheduleAlerts(alertas)` | Sync |
| AlertScheduler | NOTIFY | `enviarAlertas(alertas)` | Async |
| RegistrationCoordinator | PersistenceManager | `persistEquinoNN(equinoNN)` | Sync |
| PersistenceManager | EquinoNN | `create()` | Sync |
| PersistenceManager | FotoReseña | `create()` | Sync |
| PersistenceManager | UbicacionGeneralizada | `create()` | Sync |
| PersistenceManager | EquipoRescate | `create()` | Sync |
| RegistrationCoordinator | EventPublisher | `publishEvent(EquinoNNCreado)` | Async |
| EventPublisher | Kafka | `publish(topic, event)` | Async |
| RegistrationCoordinator | SealingManager | `sealEvent(event)` | Sync |
| SealingManager | KIZUSHI | `sealWithPQC(event)` | Sync |
| KIZUSHI | SealingManager | `ltvArchiveRef` | Sync |
| RegistrationCoordinator | DenunciaLinker | `linkDenuncia(equinoNN, denuncia)` | Sync (optional) |
| DenunciaLinker | HOUSHI | `validateDenuncia(denuncia)` | Sync (optional) |
| HOUSHI | DenunciaLinker | `denunciaValida` | Sync (optional) |
| RegistrationCoordinator | RESCUE | `crearTicketEmergencia(equinoNN)` | Async (if critical) |
| RegistrationCoordinator | API Endpoint | `EquinoNNResponse` | Sync |
| API Endpoint | MobileApp | `201 Created + response` | Sync |
| MobileApp | Rescatista | `mostrarConfirmacion()` | Sync |
| SyncManager | KIDŌ | `syncPendingData()` | Async (offline) |
| KIDŌ | SyncManager | `syncCompletado` | Async (offline) |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **alt** | Alternativa | Token válido/inválido | AuthenticationValidator, SHUGO_IAM |
| **alt** | Alternativa | Permisos OK/denegados | AuthorizationValidator, SHUGO_IAM |
| **alt** | Alternativa | Foto válida/inválida | PhotoValidator |
| **alt** | Alternativa | EXIF sanitizado/con datos sensibles | EXIFSanitizer |
| **alt** | Alternativa | Descripción válida/inválida | DescripcionValidator |
| **alt** | Alternativa | GPS disponible/no disponible | GPSAPI, LocationGeneralizer |
| **alt** | Alternativa | Equipo válido/inválido | EquipoValidator, HITO |
| **alt** | Alternativa | Condición válida/inválida | CondicionValidator |
| **alt** | Alternativa | DID único/duplicado | DIDGenerator, KIZUSHI |
| **alt** | Alternativa | Código único/duplicado | CodigoCasoGenerator |
| **alt** | Alternativa | KIZUSHI OK/falla | SealingManager, KIZUSHI |
| **alt** | Alternativa | Hay denuncia/no hay | DenunciaLinker, HOUSHI |
| **alt** | Alternativa | Condición crítica/no crítica | CondicionValidator, RESCUE |
| **loop** | Bucle | Retry hasta 3 veces | SealingManager, KIZUSHI |
| **par** | Paralelo | DID + Código en paralelo | DIDGenerator, CodigoCasoGenerator |
| **par** | Paralelo | 4 alertas en paralelo | AlertScheduler, NOTIFY |
| **par** | Paralelo | Insert EquinoNN + Foto + Ubicacion + Equipo | PersistenceManager |
| **break** | Excepción | Error de BD | PersistenceManager |
| **critical** | Región crítica | Transacción ACID | PersistenceManager |
| **opt** | Opcional | Denuncia asociada | DenunciaLinker, HOUSHI |
| **opt** | Opcional | Condición crítica | CondicionValidator, RESCUE |
| **opt** | Opcional | Modo offline | SyncManager, KIDŌ |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `03_Activity_Diagram.md` | Actividades mapeadas a componentes |
| `04_Initial_Domain_Model.md` | Entidades y VOs |
| `05_State_Machine_Diagram.md` | Estados gestionados por Controls |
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

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |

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
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Robustness Diagram con 13 Boundaries, 18 Controls, 7 Entities, 10 Value Objects, 14 actores, reglas BCE validadas, 3 matrices de trazabilidad, 6 flujos de interacción, consideraciones de seguridad/privacidad/performance/offline-first, 10 ADRs y 10 riesgos |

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

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-02. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>