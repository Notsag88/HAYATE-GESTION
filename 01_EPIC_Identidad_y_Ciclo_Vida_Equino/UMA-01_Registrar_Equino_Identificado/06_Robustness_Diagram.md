# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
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
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs del Diagrama](#18-adrs-del-diagrama)
- [19. Riesgos Específicos](#19-riesgos-específicos)
- [20. Evolución hacia el Diagrama de Secuencia](#20-evolución-hacia-el-diagrama-de-secuencia)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-01: Registrar Equino Identificado**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema.

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **9 componentes Boundary** (interfaces de usuario, API, sistemas externos)
- ✅ **10 componentes Control** (coordinadores de lógica de negocio)
- ✅ **13 componentes Entity** (aggregate root, entidades, value objects)
- ✅ **10 actores** (3 primarios, 4 secundarios internos, 3 secundarios externos)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **5 flujos de interacción** principales
- ✅ **Consideraciones de seguridad, privacidad y performance**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **3 ADRs** específicos del diagrama
- ✅ **5 riesgos** específicos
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

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC01 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Coordinador, SENASA |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebForm, APIEndpoint |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | RegistrationCoordinator |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Equino, Identificador |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC01 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Coordinador → WebForm |
| **R2** | Boundary → Control | ✅ WebForm → RegistrationCoordinator |
| **R3** | Control → Entity | ✅ RegistrationCoordinator → Equino |
| **R4** | Control → Control | ✅ RegistrationCoordinator → AuthenticationValidator |
| **R5** | Entity → Entity | ✅ Equino → Identificador |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC01 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC01 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC01 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC01 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC01 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC01 |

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

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Coordinador` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormRegistro`, `APIEndpoint` |
| **Control** | Sustantivo + "Coordinator/Validator/Manager" | `RegistrationCoordinator` |
| **Entity** | Sustantivo de dominio | `Equino`, `Identificador` |
| **Value Object** | Sustantivo de dominio | `DID`, `Microchip` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Boundary | Interfaces de usuario y API |
| **🟢 Verde** | Control | Lógica de coordinación |
| **🟠 Naranja** | Entity | Entidades de dominio |
| **🟣 Morado** | Value Object | Objetos de valor inmutables |
| **⚫ Negro** | Actor | Actores humanos y sistemas |
| **🔴 Rojo** | External System | Sistemas externos |

### 3.3. Anotaciones de Componentes

Cada componente incluye:

```
[Nombre]
<<stereotype>>
- atributos clave
+ métodos públicos
[SLA: <target]
[RFs: RF-XXX]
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
| **Aggregate Root: Equino** | → Entity `Equino` + Control `RegistrationCoordinator` |
| **Entity: Identificador** | → Entity `Identificador` + Control `UniquenessChecker` |
| **Entity: Propietario** | → Entity `Propietario` + Control `OwnerValidator` |
| **Entity: Genealogía** | → Entity `Genealogia` + Control `GenealogyValidator` |
| **Entity: DocumentoEquino** | → Entity `DocumentoEquino` + Control `DocumentManager` |
| **VO: DID** | → VO `DID` + Control `DIDGenerator` |
| **VO: Microchip** | → VO `Microchip` + Control `InputValidator` |
| **VO: UELN** | → VO `UELN` + Control `InputValidator` |
| **VO: EstadoVital** | → VO `EstadoVital` (referenciado por Equino) |
| **VO: Visibilidad** | → VO `Visibilidad` (referenciado por Equino) |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC01_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) — UC01: Registrar Equino Identificado (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Rescatista" as Resc #1976D2
actor "Veterinario" as Vet #1976D2

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "SHUGO IAM" as SHUGO #757575
actor "KIZUSHI" as KIZUSHI #757575
actor "HITO" as HITO #757575
actor "NOTIFY" as NOTIFY #757575
actor "ML Service" as ML #757575

' ===== ACTORES SECUNDARIOS EXTERNOS =====
actor "SENASA" as SENASA #424242
actor "Stud Books" as StudBook #424242
actor "FEI" as FEI #424242

' ===== BOUNDARIES =====
package "🔵 Boundaries (Interfaces)" {
    boundary "WebForm\nRegistro (4 pasos)" as WebForm #1976D2
    boundary "MobileApp\nOffline-First" as MobileApp #1976D2
    boundary "API Endpoint\nPOST /v1/equinos" as API #1976D2
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
    boundary "SENASA Interface\n(REST)" as SENASA_IF #1976D2
    boundary "StudBook Interface\n(REST)" as StudBook_IF #1976D2
}

' ===== CONTROLS =====
package "🟢 Controls (Coordinadores)" {
    control "Registration\nCoordinator" as RegCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "Input\nValidator" as InputVal #388E3C
    control "Uniqueness\nChecker" as UniqCheck #388E3C
    control "Duplicate\nDetector (ML)" as DupDetect #388E3C
    control "DID\nGenerator" as DIDGen #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
}

' ===== ENTITIES =====
package "🟠 Entities (Dominio)" {
    entity "Equino\n(Aggregate Root)" as Equino #F57C00
    entity "Identificador" as Identif #F57C00
    entity "Propietario" as Propiet #F57C00
    entity "Genealogia" as Geneal #F57C00
    entity "DocumentoEquino" as DocEq #F57C00
}

' ===== VALUE OBJECTS =====
package "🟣 Value Objects" {
    entity "DID" as DID #7B1FA2
    entity "Microchip" as Micro #7B1FA2
    entity "UELN" as UELN #7B1FA2
    entity "EstadoVital" as EstadoV #7B1FA2
    entity "Visibilidad" as Visib #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
}

' ===== RELACIONES ACTOR → BOUNDARY =====
Coord --> WebForm : "Inicia registro"
Coord --> API : "POST /v1/equinos"
Resc --> MobileApp : "Registro offline"
Resc --> API : "Sync cuando online"
Vet --> API : "Registro desde clínica"

' ===== RELACIONES BOUNDARY → CONTROL =====
WebForm --> RegCoord : "Submit registro"
MobileApp --> RegCoord : "Submit registro"
API --> RegCoord : "Forward request"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
KIZUSHI_IF --> SealMgr : "Seal event"
HITO_IF --> RegCoord : "Validate owner"
NOTIFY_IF --> RegCoord : "Send notification"
SENASA_IF --> UniqCheck : "Verify microchip"
StudBook_IF --> UniqCheck : "Verify UELN"

' ===== RELACIONES CONTROL → CONTROL =====
RegCoord --> AuthVal : "Validate auth"
RegCoord --> AuthzVal : "Validate perms"
RegCoord --> InputVal : "Validate input"
RegCoord --> UniqCheck : "Check uniqueness"
RegCoord --> DupDetect : "Detect duplicates"
RegCoord --> DIDGen : "Generate DID"
RegCoord --> PersistMgr : "Persist data"
RegCoord --> EventPub : "Publish event"
RegCoord --> SealMgr : "Seal event"
RegCoord --> HITO_IF : "Validate owner"
RegCoord --> NOTIFY_IF : "Notify success"
DupDetect --> ML : "Run ML model"

' ===== RELACIONES CONTROL → ENTITY =====
PersistMgr --> Equino : "Create/Update"
PersistMgr --> Identif : "Create"
PersistMgr --> Propiet : "Create"
PersistMgr --> Geneal : "Create (optional)"
PersistMgr --> DocEq : "Create (optional)"
DIDGen --> DID : "Generate"
InputVal --> Micro : "Validate"
InputVal --> UELN : "Validate"
UniqCheck --> Identif : "Query"
SealMgr --> Firma : "Create signature"
EventPub --> Equino : "Read state"

' ===== RELACIONES ENTITY → ENTITY =====
Equino --> Identif : "has 1..*"
Equino --> Propiet : "has 0..*"
Equino --> Geneal : "has 0..1"
Equino --> DocEq : "has 0..*"
Equino --> EstadoV : "has"
Equino --> Visib : "has"
Identif --> Micro : "can be"
Identif --> UELN : "can be"
DocEq --> Firma : "signed with"

' ===== RELACIONES CONTROL → ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
SealMgr --> KIZUSHI : "PQC + LTV seal"
UniqCheck --> SENASA : "Verify microchip"
UniqCheck --> StudBook : "Verify UELN"
EventPub --> NOTIFY : "Send notification"

note right of RegCoord
  **Control Principal:**
  Coordina todo el flujo
  de registro desde
  validación hasta sellado
end note

note right of Equino
  **Aggregate Root:**
  Controla todas las
  transacciones sobre
  entidades relacionadas
end note

note right of WebForm
  **Boundary Principal:**
  Wizard de 4 pasos
  para registro guiado
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 3 | Coordinador, Rescatista, Veterinario |
| **Actores Secundarios Internos** | 5 | SHUGO, KIZUSHI, HITO, NOTIFY, ML Service |
| **Actores Secundarios Externos** | 3 | SENASA, Stud Books, FEI |
| **Boundaries** | 9 | WebForm, MobileApp, API, Interfaces |
| **Controls** | 10 | RegistrationCoordinator, Validators, Managers |
| **Entities** | 5 | Equino, Identificador, Propietario, Genealogia, Documento |
| **Value Objects** | 6 | DID, Microchip, UELN, EstadoVital, Visibilidad, FirmaHibrida |
| **TOTAL** | **41** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA |
|----|----------|------|-----------------|-----------|-----|
| **B-001** | WebForm Registro | UI Web | Coordinador | HTTPS + WebSocket | < 200ms render |
| **B-002** | MobileApp Offline-First | UI Mobile | Rescatista | HTTPS + BLE + LoRa | < 500ms render |
| **B-003** | API Endpoint POST /v1/equinos | REST API | Todos | HTTPS + JSON | < 200ms p95 |
| **B-004** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms |
| **B-005** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms |
| **B-006** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms |
| **B-007** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async |
| **B-008** | SENASA Interface | REST | Sistema | HTTPS + API Key | < 2000ms |
| **B-009** | StudBook Interface | REST | Sistema | HTTPS + API Key | < 2000ms |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Registro**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz de usuario para registro guiado de equinos |
| **Actor Principal** | Coordinador de Santuario |
| **Flujo** | Wizard de 4 pasos (Datos Básicos → Identificadores → Propietario → Revisión) |
| **Características** | Progressive disclosure, real-time validation, skeleton screens |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-010, RF-048 a RF-059 |
| **RNFs Relacionados** | RNF-038 a RNF-047 (UX/Accessibility) |

**Interacciones:**

```
Coordinador → WebForm: Inicia registro
WebForm → RegistrationCoordinator: Submit datos validados
RegistrationCoordinator → WebForm: Retorna resultado (201/400/409)
WebForm → Coordinador: Muestra confirmación o error
```

---

#### **B-002: MobileApp Offline-First**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Mobile (React Native + KIDŌ) |
| **Responsabilidad** | Registro offline de equinos en campo |
| **Actor Principal** | Rescatista |
| **Flujo** | Formulario simplificado + sync cuando hay conexión |
| **Características** | Offline-first, CRDTs, SQLCipher, sync queue |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | Sí (KIDŌ engine) |
| **Idiomas** | es-AR |
| **RFs Relacionados** | RF-001 a RF-010, RF-060 a RF-068 |
| **RNFs Relacionados** | RNF-004, RNF-005 (Offline) |

**Interacciones:**

```
Rescatista → MobileApp: Inicia registro offline
MobileApp → KIDŌ: Guarda localmente (SQLCipher)
KIDŌ → RegistrationCoordinator: Sync cuando online
RegistrationCoordinator → MobileApp: Confirma sync
MobileApp → Rescatista: Muestra estado de sync
```

---

#### **B-003: API Endpoint POST /v1/equinos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API (NestJS/Express) |
| **Responsabilidad** | Endpoint principal para registro de equinos |
| **Actor Principal** | Todos los actores primarios |
| **Flujo** | Request → Validation → Processing → Response |
| **Características** | OpenAPI 3.0, rate limiting, idempotency, PQC signatures |
| **Protocolo** | HTTPS + JSON |
| **Versionado** | URL versioning (/v1/, /v2/) |
| **RFs Relacionados** | RF-001 a RF-078 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-064 (todos) |

**Interacciones:**

```
Actor → API: POST /v1/equinos {body}
API → RegistrationCoordinator: Forward request
RegistrationCoordinator → API: Retorna EquinoResponse
API → Actor: HTTP 201/400/409/500
```

---

#### **B-004: SHUGO Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | OIDC + SCIM 2.0 + GraphQL |
| **Responsabilidad** | Autenticación y autorización |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Protocolo** | HTTPS + JWT + mTLS |
| **SLA** | < 50ms |
| **RFs Relacionados** | RF-056, RF-057 |
| **RNFs Relacionados** | RNF-029, RNF-030 |

**Interacciones:**

```
RegistrationCoordinator → SHUGO_IF: Introspect token
SHUGO_IF → SHUGO: OIDC introspection
SHUGO → SHUGO_IF: Claims (sub, roles, tenant_id)
SHUGO_IF → AuthenticationValidator: Token válido
RegistrationCoordinator → SHUGO_IF: Evaluate policies
SHUGO_IF → SHUGO: OPA/Rego evaluation
SHUGO → SHUGO_IF: Allow/Deny decision
SHUGO_IF → AuthorizationValidator: Decisión
```

---

#### **B-005: KIZUSHI Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | gRPC + REST |
| **Responsabilidad** | Audit trail inmutable con PQC + LTV |
| **Protocolo** | mTLS + Protobuf (gRPC), HTTPS + JSON (REST) |
| **SLA** | < 200ms |
| **RFs Relacionados** | RF-041 a RF-047 |
| **RNFs Relacionados** | RNF-062 |

**Interacciones:**

```
SealingManager → KIZUSHI_IF: Seal event {hash, signatures, timestamp}
KIZUSHI_IF → KIZUSHI: gRPC call
KIZUSHI → KIZUSHI_IF: ltv_archive_ref
KIZUSHI_IF → SealingManager: Confirmación de sellado
```

---

#### **B-006: HITO Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST + GraphQL |
| **Responsabilidad** | Validación de propietario y consentimiento |
| **Protocolo** | HTTPS + JWT |
| **SLA** | < 100ms |
| **RFs Relacionados** | RF-024, RP-001 |
| **RNFs Relacionados** | RNF-028 |

**Interacciones:**

```
RegistrationCoordinator → HITO_IF: Validate owner {actorDID}
HITO_IF → HITO: REST call
HITO → HITO_IF: Owner data + consent status
HITO_IF → RegistrationCoordinator: Owner válido/inválido
```

---

#### **B-007: NOTIFY Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Event-driven (Kafka) |
| **Responsabilidad** | Notificaciones multi-canal |
| **Protocolo** | Kafka + HTTPS |
| **SLA** | < 500ms (asíncrono) |
| **RFs Relacionados** | POST-07 |
| **RNFs Relacionados** | RNF-019 |

**Interacciones:**

```
RegistrationCoordinator → NOTIFY_IF: Publish NotificationEvent
NOTIFY_IF → NOTIFY: Kafka message
NOTIFY → NOTIFY_IF: Ack
NOTIFY_IF → RegistrationCoordinator: Confirmación (async)
```

---

#### **B-008: SENASA Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Verificación oficial de microchips |
| **Protocolo** | HTTPS + API Key |
| **SLA** | < 2000ms (con timeout) |
| **RFs Relacionados** | RF-069 |
| **RNFs Relacionados** | RNF-017, RNF-018 |

**Interacciones:**

```
UniquenessChecker → SENASA_IF: Verify microchip {numero}
SENASA_IF → SENASA: REST call
SENASA → SENASA_IF: Válido/Inválido/No encontrado
SENASA_IF → UniquenessChecker: Resultado
```

---

#### **B-009: StudBook Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Verificación de UELN y genealogía |
| **Protocolo** | HTTPS + API Key |
| **SLA** | < 2000ms (con timeout) |
| **RFs Relacionados** | RF-069 |
| **RNFs Relacionados** | RNF-017, RNF-018 |

**Interacciones:**

```
UniquenessChecker → StudBook_IF: Verify UELN {codigo}
StudBook_IF → StudBook: REST call
StudBook → StudBook_IF: Válido/Inválido/No encontrado
StudBook_IF → UniquenessChecker: Resultado
```

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados |
|----|---------|-----------------|-----|------------------|
| **C-001** | RegistrationCoordinator | Coordina todo el flujo de registro | < 500ms total | RF-001 a RF-078 |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-056 |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-057 |
| **C-004** | InputValidator | Valida formato de datos de entrada | < 5ms | RF-001 a RF-010 |
| **C-005** | UniquenessChecker | Verifica unicidad global de identificadores | < 20ms | RF-011, RF-012 |
| **C-006** | DuplicateDetector | Detecta duplicados probables con ML | < 100ms | RF-014, RF-016 |
| **C-007** | DIDGenerator | Genera DID soberano y DID Document | < 150ms | RF-018 a RF-022 |
| **C-008** | PersistenceManager | Persiste datos en BD con ACID | < 50ms | RF-026 a RF-032 |
| **C-009** | EventPublisher | Emite eventos de dominio en Kafka | < 20ms | RF-033 a RF-040 |
| **C-010** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-041 a RF-047 |

### 7.2. Descripción Detallada de Controls

#### **C-001: RegistrationCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todo el flujo de registro desde validación hasta sellado |
| **Dependencias** | C-002 a C-010, B-004 a B-009 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-008 |
| **Manejo de fallos** | Circuit breakers + retry + fallback |
| **RFs Relacionados** | RF-001 a RF-078 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-064 (todos) |

**Métodos públicos:**

```typescript
class RegistrationCoordinator {
  async registerEquino(command: CrearEquinoCommand): Promise<Result<EquinoResponse, Error>>;
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateInput(data: EquinoData): Promise<Result<void, Error>>;
  private async checkUniqueness(identifiers: Identifier[]): Promise<Result<void, Error>>;
  private async detectDuplicates(data: EquinoData): Promise<Result<DuplicateDetection, Error>>;
  private async generateIdentity(): Promise<Result<DID, Error>>;
  private async persistData(equino: Equino): Promise<Result<void, Error>>;
  private async publishEvent(equino: Equino): Promise<Result<void, Error>>;
  private async sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateInput() → InputValidator
4. checkUniqueness() → UniquenessChecker + SENASA + StudBook
5. detectDuplicates() → DuplicateDetector + ML Service
6. generateIdentity() → DIDGenerator
7. persistData() → PersistenceManager (ACID transaction)
8. publishEvent() → EventPublisher (Kafka)
9. sealEvent() → SealingManager (KIZUSHI)
10. notifySuccess() → NOTIFY Interface
```

---

#### **C-002: AuthenticationValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar autenticación del actor con SHUGO KAGI |
| **Dependencias** | B-004 (SHUGO Interface) |
| **Patrón** | Token introspection + caching |
| **Cache** | 5 minutos TTL en Redis |
| **RFs Relacionados** | RF-056 |
| **RNFs Relacionados** | RNF-029 |

**Métodos públicos:**

```typescript
class AuthenticationValidator {
  async validateToken(token: string): Promise<Result<Claims, Error>>;
  private async introspectToken(token: string): Promise<TokenInfo>;
  private async getCachedClaims(token: string): Promise<Claims | null>;
  private async cacheClaims(token: string, claims: Claims): Promise<void>;
}
```

---

#### **C-003: AuthorizationValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar permisos del actor con SHUGO TORII + KIZUNA |
| **Dependencias** | B-004 (SHUGO Interface) |
| **Patrón** | RBAC + ABAC + ReBAC con OPA/Rego |
| **Cache** | 15 minutos TTL para roles |
| **RFs Relacionados** | RF-057 |
| **RNFs Relacionados** | RNF-030 |

**Métodos públicos:**

```typescript
class AuthorizationValidator {
  async checkPermission(actorDID: string, action: string, resource: Resource): Promise<Result<boolean, Error>>;
  private async evaluateRBAC(roles: string[], action: string): Promise<boolean>;
  private async evaluateABAC(attributes: Attributes, context: Context): Promise<boolean>;
  private async evaluateReBAC(actorDID: string, resource: Resource): Promise<boolean>;
  private async checkSoD(actorDID: string, action: string): Promise<boolean>;
}
```

---

#### **C-004: InputValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar formato de datos de entrada contra JSON Schema y reglas de negocio |
| **Dependencias** | Value Objects (Microchip, UELN, DID) |
| **Patrón** | JSON Schema validation + custom validators |
| **RFs Relacionados** | RF-001 a RF-010 |
| **RNFs Relacionados** | RNF-031 |

**Métodos públicos:**

```typescript
class InputValidator {
  async validate(data: CrearEquinoCommand): Promise<Result<void, ValidationError[]>>;
  private validateNombre(nombre: string): Result<void, Error>;
  private validateSexo(sexo: string): Result<void, Error>;
  private validateMicrochip(microchip: string): Result<void, Error>;
  private validateUELN(ueln: string): Result<void, Error>;
  private validateFechaNacimiento(fecha: Date): Result<void, Error>;
  private validateRaza(raza: string): Result<void, Error>;
  private validateCapa(capa: string): Result<void, Error>;
}
```

---

#### **C-005: UniquenessChecker**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Checker Control |
| **Responsabilidad** | Verificar unicidad global de microchip y UELN |
| **Dependencias** | Entity Identificador, B-008 (SENASA), B-009 (StudBook) |
| **Patrón** | Database query + external API calls con circuit breaker |
| **RFs Relacionados** | RF-011, RF-012, RF-069 |
| **RNFs Relacionados** | RNF-017, RNF-018 |

**Métodos públicos:**

```typescript
class UniquenessChecker {
  async checkMicrochipUniqueness(microchip: string): Promise<Result<boolean, Error>>;
  async checkUELNUniqueness(ueln: string): Promise<Result<boolean, Error>>;
  async verifyWithSENASA(microchip: string): Promise<Result<SENASAResponse, Error>>;
  async verifyWithStudBook(ueln: string): Promise<Result<StudBookResponse, Error>>;
  private async checkDatabaseUniqueness(identifier: Identifier): Promise<boolean>;
}
```

---

#### **C-006: DuplicateDetector**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Detector Control |
| **Responsabilidad** | Detectar duplicados probables usando ML |
| **Dependencias** | ML Service, Entity Equino |
| **Patrón** | ML model inference + rule-based fallback |
| **RFs Relacionados** | RF-014, RF-016 |
| **RNFs Relacionados** | RNF-018 |

**Métodos públicos:**

```typescript
class DuplicateDetector {
  async detectDuplicates(data: EquinoData): Promise<Result<DuplicateDetection, Error>>;
  private async runMLModel(data: EquinoData): Promise<MLPrediction>;
  private async applyRuleBasedDetection(data: EquinoData): Promise<RulePrediction>;
  private async combinePredictions(ml: MLPrediction, rule: RulePrediction): Promise<DuplicateDetection>;
}
```

---

#### **C-007: DIDGenerator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Generator Control |
| **Responsabilidad** | Generar DID soberano y DID Document W3C |
| **Dependencias** | Value Object DID, KIZUSHI (resolver) |
| **Patrón** | UUID v4 generation + W3C DID Document creation |
| **RFs Relacionados** | RF-018 a RF-022 |
| **RNFs Relacionados** | RNF-021 |

**Métodos públicos:**

```typescript
class DIDGenerator {
  async generateDID(): Promise<Result<DID, Error>>;
  async createDIDDocument(did: DID, keys: KeyPair): Promise<Result<DIDDocument, Error>>;
  async publishDIDDocument(did: DID, document: DIDDocument): Promise<Result<void, Error>>;
  private async generateUUIDv4(): Promise<string>;
  private async generateKeyPair(): Promise<KeyPair>;
}
```

---

#### **C-008: PersistenceManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Persistir datos en PostgreSQL con transacción ACID |
| **Dependencias** | Entities (Equino, Identificador, Propietario, Genealogia, Documento) |
| **Patrón** | Unit of Work + Repository + ACID transaction |
| **RFs Relacionados** | RF-026 a RF-032 |
| **RNFs Relacionados** | RNF-014, RNF-032 |

**Métodos públicos:**

```typescript
class PersistenceManager {
  async persistEquino(equino: Equino): Promise<Result<void, Error>>;
  private async beginTransaction(): Promise<Transaction>;
  private async insertEquino(equino: Equino, tx: Transaction): Promise<void>;
  private async insertIdentifiers(identifiers: Identifier[], tx: Transaction): Promise<void>;
  private async insertOwner(owner: Propietario, tx: Transaction): Promise<void>;
  private async insertGenealogy(genealogy: Genealogia, tx: Transaction): Promise<void>;
  private async insertDocuments(documents: DocumentoEquino[], tx: Transaction): Promise<void>;
  private async commitTransaction(tx: Transaction): Promise<void>;
  private async rollbackTransaction(tx: Transaction): Promise<void>;
}
```

---

#### **C-009: EventPublisher**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Publisher Control |
| **Responsabilidad** | Emitir eventos de dominio en Kafka |
| **Dependencias** | Kafka, Entity Equino |
| **Patrón** | At-least-once delivery + idempotency keys |
| **RFs Relacionados** | RF-033 a RF-040 |
| **RNFs Relacionados** | RNF-018 |

**Métodos públicos:**

```typescript
class EventPublisher {
  async publishEvent(event: DomainEvent): Promise<Result<void, Error>>;
  private async createCloudEvent(event: DomainEvent): Promise<CloudEvent>;
  private async publishToKafka(event: CloudEvent): Promise<Result<void, Error>>;
  private async handleFailure(event: CloudEvent, error: Error): Promise<void>;
  private async sendToDLQ(event: CloudEvent): Promise<void>;
}
```

---

#### **C-010: SealingManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Sellar eventos con PQC + LTV en KIZUSHI |
| **Dependencias** | B-005 (KIZUSHI Interface), Value Object FirmaHibrida |
| **Patrón** | Hash + Sign + Timestamp + LTV Archive + WORM Storage |
| **RFs Relacionados** | RF-041 a RF-047 |
| **RNFs Relacionados** | RNF-062 |

**Métodos públicos:**

```typescript
class SealingManager {
  async sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>;
  private async calculateHash(event: DomainEvent): Promise<string>;
  private async signWithEd25519(hash: string): Promise<string>;
  private async signWithMLDSA65(hash: string): Promise<string>;
  private async getTimestamp(hash: string): Promise<Timestamp>;
  private async createLTVArchive(hash: string, signatures: Signatures, timestamp: Timestamp): Promise<LTVArchive>;
  private async storeInWORM(archive: LTVArchive): Promise<Result<void, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados |
|----|--------|------|----------------|------------------|
| **E-001** | Equino | Aggregate Root | ✅ Sí | RF-001 a RF-078 |
| **E-002** | Identificador | Entity | ❌ No | RF-011 a RF-017 |
| **E-003** | Propietario | Entity | ❌ No | RF-026 a RF-030 |
| **E-004** | Genealogia | Entity | ❌ No | RF-021 a RF-025 |
| **E-005** | DocumentoEquino | Entity | ❌ No | RF-031 a RF-035 |

### 8.2. Descripción Detallada de Entities

#### **E-001: Equino (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Representar un equino individual con identidad completa |
| **Invariantes** | INV-UC01-001 a INV-UC01-015 |
| **Relaciones** | 1..* Identificador, 0..* Propietario, 0..1 Genealogia, 0..* DocumentoEquino |
| **RFs Relacionados** | RF-001 a RF-078 |
| **RNFs Relacionados** | RNF-001 a RNF-064 |

**Métodos públicos:**

```typescript
class Equino extends AggregateRoot<EquinoProps> {
  static create(command: CrearEquinoCommand): Result<Equino, Error>;
  agregarIdentificador(identificador: Identificador): Result<void, Error>;
  asignarPropietario(propietario: Propietario): Result<void, Error>;
  agregarGenealogia(genealogia: Genealogia): Result<void, Error>;
  agregarDocumento(documento: DocumentoEquino): Result<void, Error>;
  cambiarEstadoVital(nuevoEstado: EstadoVital, razon: string): Result<void, Error>;
  generarPasaporteVida(): Result<VerifiableCredential, Error>;
}
```

---

#### **E-002: Identificador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un identificador único vinculado al equino |
| **Invariantes** | INV-ID-001 a INV-ID-003 |
| **Relaciones** | Pertenece a 1 Equino, puede ser Microchip o UELN |
| **RFs Relacionados** | RF-011 a RF-017 |

**Métodos públicos:**

```typescript
class Identificador extends Entity<IdentificadorProps> {
  verificar(organismo: string): Result<void, Error>;
  desvincular(): Result<void, Error>;
}
```

---

#### **E-003: Propietario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar la relación de propiedad entre actor humano y equino |
| **Invariantes** | INV-PROP-001 a INV-PROP-003 |
| **Relaciones** | Pertenece a 1 Equino, referencia 1 DocumentoEquino (transferencia) |
| **RFs Relacionados** | RF-026 a RF-030 |

**Métodos públicos:**

```typescript
class Propietario extends Entity<PropietarioProps> {
  transferir(nuevoPropietario: Propietario, documento: DocumentoEquino): Result<void, Error>;
}
```

---

#### **E-004: Genealogia**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar el árbol genealógico del equino |
| **Invariantes** | INV-GEN-001 a INV-GEN-003 |
| **Relaciones** | Pertenece a 1 Equino (1:1), referencia 1 DocumentoEquino (certificado DNA) |
| **RFs Relacionados** | RF-021 a RF-025 |

**Métodos públicos:**

```typescript
class Genealogia extends Entity<GenealogiaProps> {
  validarConsanguinidad(): Result<boolean, Error>;
}
```

---

#### **E-005: DocumentoEquino**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un documento asociado al equino con firma PQC |
| **Invariantes** | INV-DOC-001 a INV-DOC-003 |
| **Relaciones** | Pertenece a 1 Equino, contiene 1 FirmaHibrida |
| **RFs Relacionados** | RF-031 a RF-035 |

**Métodos públicos:**

```typescript
class DocumentoEquino extends Entity<DocumentoEquinoProps> {
  verificarIntegridad(): Result<boolean, Error>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **A-001** | Coordinador de Santuario | Primario (Humano) | Alta | 🔴 Crítica |
| **A-002** | Rescatista | Primario (Humano) | Media | 🟠 Alta |
| **A-003** | Veterinario | Primario (Humano) | Media | 🟠 Alta |
| **A-004** | SHUGO IAM | Secundario (Sistema) | Alta | 🔴 Crítica |
| **A-005** | KIZUSHI | Secundario (Sistema) | Alta | 🔴 Crítica |
| **A-006** | HITO | Secundario (Sistema) | Media | 🟠 Alta |
| **A-007** | NOTIFY | Secundario (Sistema) | Media | 🟡 Media |
| **A-008** | ML Service | Secundario (Sistema) | Media | 🟠 Alta |
| **A-009** | SENASA | Secundario (Sistema Externo) | Media | 🟠 Alta |
| **A-010** | Stud Books | Secundario (Sistema Externo) | Baja | 🟡 Media |
| **A-011** | FEI | Secundario (Sistema Externo) | Baja | 🟢 Baja |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC01 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Coordinador → WebForm |
| **R2** | Boundary → Control | ✅ Cumplida | WebForm → RegistrationCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | RegistrationCoordinator → Equino |
| **R4** | Control → Control | ✅ Cumplida | RegistrationCoordinator → AuthenticationValidator |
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

title Validación de Reglas BCE — UC01 (疾風)

rectangle "✅ Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(Coordinador → WebForm)" as R1
    rectangle "R2: Boundary → Control\n(WebForm → RegistrationCoordinator)" as R2
    rectangle "R3: Control → Entity\n(RegistrationCoordinator → Equino)" as R3
    rectangle "R4: Control → Control\n(RegistrationCoordinator → AuthValidator)" as R4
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
| **WebForm (B-001)** | RF-001 a RF-010, RF-048 a RF-059 | 24.4% |
| **MobileApp (B-002)** | RF-060 a RF-068 | 11.5% |
| **API Endpoint (B-003)** | RF-001 a RF-078 | 100% |
| **SHUGO Interface (B-004)** | RF-056, RF-057 | 2.6% |
| **KIZUSHI Interface (B-005)** | RF-041 a RF-047 | 9.0% |
| **HITO Interface (B-006)** | RF-024 | 1.3% |
| **NOTIFY Interface (B-007)** | POST-07 | 1.3% |
| **SENASA Interface (B-008)** | RF-069 | 1.3% |
| **StudBook Interface (B-009)** | RF-069 | 1.3% |
| **RegistrationCoordinator (C-001)** | RF-001 a RF-078 | 100% |
| **AuthenticationValidator (C-002)** | RF-056 | 1.3% |
| **AuthorizationValidator (C-003)** | RF-057 | 1.3% |
| **InputValidator (C-004)** | RF-001 a RF-010 | 12.8% |
| **UniquenessChecker (C-005)** | RF-011, RF-012, RF-015 | 3.8% |
| **DuplicateDetector (C-006)** | RF-014, RF-016 | 2.6% |
| **DIDGenerator (C-007)** | RF-018 a RF-022 | 6.4% |
| **PersistenceManager (C-008)** | RF-026 a RF-032 | 9.0% |
| **EventPublisher (C-009)** | RF-033 a RF-040 | 10.3% |
| **SealingManager (C-010)** | RF-041 a RF-047 | 9.0% |
| **Equino (E-001)** | RF-001 a RF-078 | 100% |
| **Identificador (E-002)** | RF-011 a RF-017 | 9.0% |
| **Propietario (E-003)** | RF-026 a RF-030 | 6.4% |
| **Genealogia (E-004)** | RF-021 a RF-025 | 6.4% |
| **DocumentoEquino (E-005)** | RF-031 a RF-035 | 6.4% |

### 11.2. Cobertura de Requisitos No Funcionales

| Componente | RNFs Cubiertos | % Cobertura |
|------------|----------------|-------------|
| **WebForm (B-001)** | RNF-038 a RNF-047 | 15.6% |
| **API Endpoint (B-003)** | RNF-001 a RNF-026 | 40.6% |
| **SHUGO Interface (B-004)** | RNF-029, RNF-030 | 3.1% |
| **KIZUSHI Interface (B-005)** | RNF-062 | 1.6% |
| **RegistrationCoordinator (C-001)** | RNF-001 a RNF-064 | 100% |
| **AuthenticationValidator (C-002)** | RNF-029 | 1.6% |
| **AuthorizationValidator (C-003)** | RNF-030 | 1.6% |
| **InputValidator (C-004)** | RNF-031 | 1.6% |
| **UniquenessChecker (C-005)** | RNF-017 | 1.6% |
| **DuplicateDetector (C-006)** | RNF-018 | 1.6% |
| **DIDGenerator (C-007)** | RNF-021 | 1.6% |
| **PersistenceManager (C-008)** | RNF-014, RNF-032 | 3.1% |
| **EventPublisher (C-009)** | RNF-018 | 1.6% |
| **SealingManager (C-010)** | RNF-062 | 1.6% |
| **Equino (E-001)** | RNF-001 a RNF-064 | 100% |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo |
|---------------------------------|----------------|------|
| **Iniciar registro** | WebForm / MobileApp | Boundary |
| **Validar autenticación** | AuthenticationValidator | Control |
| **Validar permisos** | AuthorizationValidator | Control |
| **Ingresar datos básicos** | WebForm / MobileApp | Boundary |
| **Validar formato de datos** | InputValidator | Control |
| **Ingresar identificadores** | WebForm / MobileApp | Boundary |
| **Validar formato de identificadores** | InputValidator | Control |
| **Verificar unicidad** | UniquenessChecker | Control |
| **Detectar duplicados ML** | DuplicateDetector | Control |
| **Verificar con SENASA** | SENASA Interface + UniquenessChecker | Boundary + Control |
| **Verificar con Stud Book** | StudBook Interface + UniquenessChecker | Boundary + Control |
| **Seleccionar propietario** | WebForm / MobileApp | Boundary |
| **Validar propietario** | HITO Interface | Boundary |
| **Revisar resumen** | WebForm / MobileApp | Boundary |
| **Confirmar registro** | WebForm / MobileApp | Boundary |
| **Generar UUID v4** | DIDGenerator | Control |
| **Generar DID soberano** | DIDGenerator | Control |
| **Crear DID Document** | DIDGenerator | Control |
| **Asignar estado vital Activo** | Equino | Entity |
| **Inicializar versionado** | Equino | Entity |
| **Persistir equino** | PersistenceManager | Control |
| **Persistir identificadores** | PersistenceManager | Control |
| **Persistir propietario** | PersistenceManager | Control |
| **Aplicar constraints de BD** | PersistenceManager | Control |
| **Cifrar datos sensibles** | PersistenceManager | Control |
| **Emitir evento EquinoRegistrado** | EventPublisher | Control |
| **Calcular hash SHA-512** | SealingManager | Control |
| **Firmar con Ed25519** | SealingManager | Control |
| **Firmar con ML-DSA-65** | SealingManager | Control |
| **Obtener timestamp RFC 3161** | SealingManager | Control |
| **Crear LTV Archive** | SealingManager | Control |
| **Almacenar en KIZUSHI WORM** | KIZUSHI Interface + SealingManager | Boundary + Control |
| **Construir EquinoResponse** | API Endpoint | Boundary |
| **Agregar headers** | API Endpoint | Boundary |
| **Retornar HTTP 201** | API Endpoint | Boundary |
| **Enviar notificación** | NOTIFY Interface | Boundary |
| **Incrementar métrica** | RegistrationCoordinator | Control |
| **Loguear operación** | KIZUSHI Interface | Boundary |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 14 | 36.8% |
| **Control** | 20 | 52.6% |
| **Entity** | 4 | 10.5% |
| **TOTAL** | **38** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | WebForm, MobileApp, API Endpoint |
| **Authenticating** | AuthenticationValidator, SHUGO Interface |
| **Authorizing** | AuthorizationValidator, SHUGO Interface |
| **ValidatingInput** | InputValidator, WebForm, MobileApp, API Endpoint |
| **CheckingUniqueness** | UniquenessChecker, SENASA Interface, StudBook Interface |
| **DetectingDuplicates** | DuplicateDetector, ML Service |
| **ExternalVerification** | SENASA Interface, StudBook Interface, UniquenessChecker |
| **GeneratingIdentity** | DIDGenerator, KIZUSHI Interface |
| **Persisting** | PersistenceManager, Equino, Identificador, Propietario, Genealogia, DocumentoEquino |
| **EmittingEvent** | EventPublisher, Equino |
| **Sealing** | SealingManager, KIZUSHI Interface, FirmaHibrida |
| **Completed** | API Endpoint, NOTIFY Interface, RegistrationCoordinator |
| **Failed** | API Endpoint, RegistrationCoordinator |
| **EventPending** | EventPublisher, KIZUSHI Interface |
| **PendingReview** | WebForm, RegistrationCoordinator |
| **DLQ** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 16 |
| **Estados cubiertos por componentes** | 16 |
| **% Cobertura** | 100% |
| **Estados con múltiples componentes** | 8 |
| **Estados con un solo componente** | 8 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Registro Exitoso (Happy Path)

```
Coordinador → WebForm: Inicia registro
WebForm → RegistrationCoordinator: Submit datos
RegistrationCoordinator → AuthenticationValidator: Validar token
AuthenticationValidator → SHUGO Interface: Introspect token
SHUGO Interface → SHUGO: OIDC introspection
SHUGO → SHUGO Interface: Claims válidos
SHUGO Interface → AuthenticationValidator: Token válido
AuthenticationValidator → RegistrationCoordinator: OK
RegistrationCoordinator → AuthorizationValidator: Validar permisos
AuthorizationValidator → SHUGO Interface: Evaluate policies
SHUGO Interface → SHUGO: OPA/Rego evaluation
SHUGO → SHUGO Interface: Allow decision
SHUGO Interface → AuthorizationValidator: Permisos OK
AuthorizationValidator → RegistrationCoordinator: OK
RegistrationCoordinator → InputValidator: Validar datos
InputValidator → WebForm: Datos válidos
WebForm → RegistrationCoordinator: OK
RegistrationCoordinator → UniquenessChecker: Verificar unicidad
UniquenessChecker → SENASA Interface: Verificar microchip
SENASA Interface → SENASA: REST call
SENASA → SENASA Interface: Válido
SENASA Interface → UniquenessChecker: OK
UniquenessChecker → StudBook Interface: Verificar UELN
StudBook Interface → StudBook: REST call
StudBook → StudBook Interface: Válido
StudBook Interface → UniquenessChecker: OK
UniquenessChecker → RegistrationCoordinator: Sin duplicados
RegistrationCoordinator → DIDGenerator: Generar DID
DIDGenerator → KIZUSHI Interface: Publicar DID Document
KIZUSHI Interface → KIZUSHI: Publish
KIZUSHI → KIZUSHI Interface: OK
KIZUSHI Interface → DIDGenerator: DID publicado
DIDGenerator → RegistrationCoordinator: DID generado
RegistrationCoordinator → PersistenceManager: Persistir datos
PersistenceManager → Equino: Create
PersistenceManager → Identificador: Create
PersistenceManager → Propietario: Create
PersistenceManager → RegistrationCoordinator: Persistencia OK
RegistrationCoordinator → EventPublisher: Emitir evento
EventPublisher → Kafka: Publish EquinoRegistrado
Kafka → EventPublisher: Ack
EventPublisher → RegistrationCoordinator: Evento emitido
RegistrationCoordinator → SealingManager: Sellar evento
SealingManager → KIZUSHI Interface: Seal with PQC + LTV
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → KIZUSHI Interface: ltv_archive_ref
KIZUSHI Interface → SealingManager: Sellado OK
SealingManager → RegistrationCoordinator: Evento sellado
RegistrationCoordinator → NOTIFY Interface: Notificar éxito
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → NOTIFY Interface: Ack
NOTIFY Interface → RegistrationCoordinator: Notificación enviada
RegistrationCoordinator → API Endpoint: Construir response
API Endpoint → WebForm: HTTP 201 + EquinoResponse
WebForm → Coordinador: Muestra confirmación
```

**Duración total estimada:** ~500ms (p50), ~1000ms (p95)

---

### 14.2. Flujo 2: Fallo de Autenticación

```
Coordinador → WebForm: Inicia registro
WebForm → RegistrationCoordinator: Submit datos
RegistrationCoordinator → AuthenticationValidator: Validar token
AuthenticationValidator → SHUGO Interface: Introspect token
SHUGO Interface → SHUGO: OIDC introspection
SHUGO → SHUGO Interface: Token inválido
SHUGO Interface → AuthenticationValidator: Token inválido
AuthenticationValidator → RegistrationCoordinator: Fallo de autenticación
RegistrationCoordinator → API Endpoint: Retornar error
API Endpoint → WebForm: HTTP 401 AUTHENTICATION_REQUIRED
WebForm → Coordinador: Muestra error de autenticación
```

**Duración total estimada:** ~50ms

---

### 14.3. Flujo 3: Duplicado Detectado

```
Coordinador → WebForm: Inicia registro
WebForm → RegistrationCoordinator: Submit datos
RegistrationCoordinator → AuthenticationValidator: Validar token
AuthenticationValidator → SHUGO Interface: Introspect token
SHUGO Interface → SHUGO: OIDC introspection
SHUGO → SHUGO Interface: Claims válidos
SHUGO Interface → AuthenticationValidator: Token válido
AuthenticationValidator → RegistrationCoordinator: OK
RegistrationCoordinator → AuthorizationValidator: Validar permisos
AuthorizationValidator → SHUGO Interface: Evaluate policies
SHUGO Interface → SHUGO: OPA/Rego evaluation
SHUGO → SHUGO Interface: Allow decision
SHUGO Interface → AuthorizationValidator: Permisos OK
AuthorizationValidator → RegistrationCoordinator: OK
RegistrationCoordinator → InputValidator: Validar datos
InputValidator → WebForm: Datos válidos
WebForm → RegistrationCoordinator: OK
RegistrationCoordinator → UniquenessChecker: Verificar unicidad
UniquenessChecker → Database: Query microchip
Database → UniquenessChecker: Microchip existe
UniquenessChecker → RegistrationCoordinator: Duplicado detectado
RegistrationCoordinator → API Endpoint: Retornar error
API Endpoint → WebForm: HTTP 409 DUPLICATE_RESOURCE
WebForm → Coordinador: Muestra error de duplicado
```

**Duración total estimada:** ~100ms

---

### 14.4. Flujo 4: KIZUSHI Falla (Recovery)

```
Coordinador → WebForm: Inicia registro
... (flujos 1-3 exitosos hasta Persisting) ...
RegistrationCoordinator → EventPublisher: Emitir evento
EventPublisher → Kafka: Publish EquinoRegistrado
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
API Endpoint → WebForm: HTTP 202 EVENT_PENDING
WebForm → Coordinador: Muestra "Registro exitoso, evento pendiente de sellado"
... (Background retry) ...
EventPublisher → KIZUSHI Interface: Retry seal
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → KIZUSHI Interface: OK
KIZUSHI Interface → EventPublisher: Sellado OK
EventPublisher → RegistrationCoordinator: Evento sellado
RegistrationCoordinator → NOTIFY Interface: Notificar éxito
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → NOTIFY Interface: Ack
NOTIFY Interface → RegistrationCoordinator: Notificación enviada
```

**Duración total estimada:** ~700ms (sin contar retry background)

---

### 14.5. Flujo 5: SENASA Timeout (Fallback)

```
Coordinador → WebForm: Inicia registro
... (flujos 1-3 exitosos hasta CheckingUniqueness) ...
RegistrationCoordinator → UniquenessChecker: Verificar unicidad
UniquenessChecker → SENASA Interface: Verificar microchip
SENASA Interface → SENASA: REST call
SENASA → SENASA Interface: Timeout 2000ms
SENASA Interface → UniquenessChecker: SENASA no disponible
UniquenessChecker → RegistrationCoordinator: SENASA falla, continuar con flag
RegistrationCoordinator → UniquenessChecker: Continuar con StudBook
UniquenessChecker → StudBook Interface: Verificar UELN
StudBook Interface → StudBook: REST call
StudBook → StudBook Interface: Válido
StudBook Interface → UniquenessChecker: UELN válido
UniquenessChecker → RegistrationCoordinator: StudBook OK, SENASA pending
RegistrationCoordinator → DIDGenerator: Generar DID (con flag pending_senasa_verification)
... (resto del flujo normal) ...
```

**Duración total estimada:** ~2500ms (incluye timeout de SENASA)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Componente

| Componente | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|------------|----------------------|----------------------------|
| **WebForm (B-001)** | Input sanitization, CSRF tokens, HTTPS | XSS, CSRF |
| **MobileApp (B-002)** | Device certificate, jailbreak detection, SQLCipher | Spoofing, tampering |
| **API Endpoint (B-003)** | Rate limiting, WAF, JWT validation, PQC signatures | DoS, spoofing, tampering |
| **SHUGO Interface (B-004)** | mTLS, OIDC, token introspection | Spoofing, repudiation |
| **KIZUSHI Interface (B-005)** | mTLS, PQC signatures, WORM storage | Tampering, repudiation |
| **HITO Interface (B-006)** | mTLS, JWT validation | Spoofing |
| **NOTIFY Interface (B-007)** | mTLS, event signing | Tampering |
| **SENASA Interface (B-008)** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **StudBook Interface (B-009)** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **AuthenticationValidator (C-002)** | Token validation, MFA check | Spoofing |
| **AuthorizationValidator (C-003)** | RBAC + ABAC + ReBAC, SoD check | Elevation of privilege |
| **InputValidator (C-004)** | JSON Schema validation, sanitization | Injection, tampering |
| **UniquenessChecker (C-005)** | Database constraints, transaction isolation | Tampering |
| **DuplicateDetector (C-006)** | ML model validation, bias checks | Information disclosure |
| **DIDGenerator (C-007)** | UUID v4 entropy, key generation | Spoofing |
| **PersistenceManager (C-008)** | ACID transactions, encryption at rest | Tampering |
| **EventPublisher (C-009)** | Idempotency keys, at-least-once delivery | Repudiation |
| **SealingManager (C-010)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **Equino (E-001)** | Invariantes de dominio, versionado | Tampering |
| **Identificador (E-002)** | Uniqueness constraints, verification | Tampering |
| **Propietario (E-003)** | Single active owner, signed documents | Tampering, repudiation |
| **Genealogia (E-004)** | Consanguinity validation, DNA certificates | Information disclosure |
| **DocumentoEquino (E-005)** | Hash integrity, PQC signatures | Tampering, repudiation |

### 15.2. Privacidad por Componente

| Componente | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|------------|------------------|----------------------|------------------------|
| **WebForm (B-001)** | Nombre, email, teléfono del propietario | 🟡 Confidencial | Encryption in transit, input validation |
| **MobileApp (B-002)** | Ubicación GPS, fotos | 🟠 Restringido | GPS sanitization, EXIF stripping |
| **API Endpoint (B-003)** | Todos los datos del request | 🟠 Restringido | PII masking in logs, encryption |
| **SHUGO Interface (B-004)** | Actor DID, roles | 🟡 Confidencial | Token encryption, minimal disclosure |
| **KIZUSHI Interface (B-005)** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **HITO Interface (B-006)** | Consentimientos, PII | 🟠 Restringido | ZKP proofs, consent management |
| **NOTIFY Interface (B-007)** | Email, teléfono | 🟡 Confidencial | Encryption, minimal disclosure |
| **SENASA Interface (B-008)** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **StudBook Interface (B-009)** | UELN, genealogía | 🟢 Público | Public data, no special controls |
| **Equino (E-001)** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **Identificador (E-002)** | Microchip, UELN | 🟠 Restringido | Hash in logs, Publication Firewall |
| **Propietario (E-003)** | Actor DID, tipo | 🟠 Restringido | Encryption, access control |
| **Genealogia (E-004)** | Padre, madre, DNA | 🟡 Confidencial | Access control, minimal disclosure |
| **DocumentoEquino (E-005)** | Documentos legales | 🔴 Crítico | Encryption, PQC signatures, WORM |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Componentes Afectados |
|---------|----------------|----------------------|
| **Autenticación** | OAuth 2.0 + MFA | B-001, B-002, B-003, C-002 |
| **Autorización** | RBAC + ABAC + ReBAC | C-003 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | E-001 a E-005 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | C-010, E-005 |
| **Audit trail** | KIZUSHI WORM | C-010, B-005 |
| **Rate limiting** | Per tenant + endpoint | B-003 |
| **Input validation** | JSON Schema + custom | C-004 |
| **Output sanitization** | Publication Firewall | B-001, B-002 |
| **Secret management** | KMS + HSM | C-007, C-010 |

---

## 16. Consideraciones de Performance

### 16.1. Latencia por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **WebForm (B-001)** | 100ms | 200ms | 300ms | < 200ms render |
| **MobileApp (B-002)** | 200ms | 400ms | 600ms | < 500ms render |
| **API Endpoint (B-003)** | 50ms | 100ms | 200ms | < 200ms |
| **SHUGO Interface (B-004)** | 5ms | 10ms | 20ms | < 50ms |
| **KIZUSHI Interface (B-005)** | 100ms | 180ms | 200ms | < 200ms |
| **HITO Interface (B-006)** | 50ms | 90ms | 100ms | < 100ms |
| **NOTIFY Interface (B-007)** | 200ms | 400ms | 500ms | < 500ms async |
| **SENASA Interface (B-008)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **StudBook Interface (B-009)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **RegistrationCoordinator (C-001)** | 450ms | 800ms | 1200ms | < 1000ms |
| **AuthenticationValidator (C-002)** | 5ms | 10ms | 20ms | < 50ms |
| **AuthorizationValidator (C-003)** | 20ms | 40ms | 50ms | < 50ms |
| **InputValidator (C-004)** | 2ms | 5ms | 10ms | < 5ms |
| **UniquenessChecker (C-005)** | 10ms | 15ms | 20ms | < 20ms |
| **DuplicateDetector (C-006)** | 50ms | 80ms | 100ms | < 100ms |
| **DIDGenerator (C-007)** | 100ms | 130ms | 150ms | < 150ms |
| **PersistenceManager (C-008)** | 30ms | 45ms | 50ms | < 50ms |
| **EventPublisher (C-009)** | 10ms | 15ms | 20ms | < 20ms |
| **SealingManager (C-010)** | 300ms | 450ms | 500ms | < 500ms |

### 16.2. Bottlenecks Identificados

| Bottleneck | Componente | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **SENASA/Stud Book latency** | B-008, B-009 | APIs externas lentas | Circuit breaker + fallback | Integration Lead |
| **PQC signing** | C-010 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **ML duplicate detection** | C-006 | Modelo pesado | Caching + async | ML Engineer |
| **KIZUSHI WORM storage** | B-005 | I/O intensivo | Buffer + batch writes | SRE Lead |
| **Database writes** | C-008 | Múltiples inserts | Batch insert + connection pooling | DBA Lead |

### 16.3. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de autenticación** | C-002 | -80% latencia | Redis cache (5 min TTL) |
| **Verificación en paralelo** | C-005 | -50% latencia | Fork/join SENASA + StudBook |
| **Generación en paralelo** | C-007 | -30% latencia | UUID + DID + claves en paralelo |
| **Persistencia en paralelo** | C-008 | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | C-009 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | C-010 | No bloquea | Buffer + retry si KIZUSHI falla |
| **Batch de métricas** | C-001 | -90% overhead | Batch de 100 métricas cada 1s |

---

## 17. Trazabilidad

### 17.1. Trazabilidad hacia Atrás

| Componente BCE | Origen |
|----------------|--------|
| **Boundaries** | `02_Use_Case_Diagram.md` (actores), `06_API_Contract_OpenAPI.md` (endpoints) |
| **Controls** | `03_Activity_Diagram.md` (actividades), `01_Requirements_Specification.md` (requisitos) |
| **Entities** | `04_Initial_Domain_Model.md` (entidades y VOs) |
| **Actores** | `02_Use_Case_Diagram.md` (catálogo de actores) |

### 17.2. Trazabilidad hacia Adelante

| Componente BCE | Destino |
|----------------|---------|
| **Boundaries** | `07_Sequence_Diagram.md` (interacciones), `12_UX_Flows_and_Wireframes.md` (UI) |
| **Controls** | `07_Sequence_Diagram.md` (lógica), `08_Final_Class_Design.md` (implementación) |
| **Entities** | `08_Final_Class_Design.md` (clases), `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Actores** | `08_SHUGO_Authorization_Matrix.md` (permisos) |

### 17.3. Matriz de Trazabilidad Completa

| Componente | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|------------|-----|------|--------|------|---------|-------|
| **WebForm (B-001)** | RF-001 a RF-010, RF-048 a RF-059 | RNF-038 a RNF-047 | BR-UMA-001 a BR-UMA-010 | POST /v1/equinos | — | UMA-01-T-E-01 |
| **API Endpoint (B-003)** | RF-001 a RF-078 | RNF-001 a RNF-026 | BR-UMA-001 a BR-UMA-035 | POST /v1/equinos | EquinoRegistrado | UMA-01-T-I-01 |
| **RegistrationCoordinator (C-001)** | RF-001 a RF-078 | RNF-001 a RNF-064 | BR-UMA-001 a BR-UMA-035 | POST /v1/equinos | EquinoRegistrado | UMA-01-T-I-01 |
| **AuthenticationValidator (C-002)** | RF-056 | RNF-029 | — | SHUGO KAGI | — | UMA-01-T-S-01 |
| **AuthorizationValidator (C-003)** | RF-057 | RNF-030 | — | SHUGO TORII | — | UMA-01-T-S-02 |
| **InputValidator (C-004)** | RF-001 a RF-010 | RNF-031 | BR-UMA-001 a BR-UMA-010 | POST /v1/equinos | — | UMA-01-T-U-01 a 10 |
| **UniquenessChecker (C-005)** | RF-011, RF-012, RF-015 | RNF-017 | BR-UMA-002, BR-UMA-007 | SENASA, StudBook | — | UMA-01-T-I-03, 04 |
| **DuplicateDetector (C-006)** | RF-014, RF-016 | RNF-018 | — | ML Service | — | UMA-01-T-I-11 |
| **DIDGenerator (C-007)** | RF-018 a RF-022 | RNF-021 | — | DID Resolver | — | UMA-01-T-U-08 |
| **PersistenceManager (C-008)** | RF-026 a RF-032 | RNF-014, RNF-032 | BR-UMA-026 | — | — | UMA-01-T-I-01, 02 |
| **EventPublisher (C-009)** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegistrado | UMA-01-T-I-08 |
| **SealingManager (C-010)** | RF-041 a RF-047 | RNF-062 | — | KIZUSHI | EventSealed | UMA-01-T-I-10 |
| **Equino (E-001)** | RF-001 a RF-078 | RNF-001 a RNF-064 | BR-UMA-001 a BR-UMA-035 | POST /v1/equinos | EquinoRegistrado | UMA-01-T-* |
| **Identificador (E-002)** | RF-011 a RF-017 | RNF-027 a RNF-037 | BR-UMA-001 a BR-UMA-007 | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado | UMA-01-T-I-* |
| **Propietario (E-003)** | RF-026 a RF-030 | RNF-029 a RNF-030 | BR-UMA-026 a BR-UMA-030 | POST /v1/equinos/{id}/propietarios | PropietarioAsignado | UMA-01-T-I-* |
| **Genealogia (E-004)** | RF-021 a RF-025 | RNF-027 a RNF-037 | BR-UMA-021 a BR-UMA-025 | PUT /v1/equinos/{id}/genealogia | GenealogiaRegistrada | UMA-01-T-I-* |
| **DocumentoEquino (E-005)** | RF-031 a RF-035 | RNF-027 a RNF-037 | BR-UMA-031 a BR-UMA-035 | POST /v1/equinos/{id}/documentos | DocumentoAdjuntado | UMA-01-T-I-* |

---

## 18. ADRs del Diagrama

### 18.1. ADR-RD-001: Orchestrator Pattern sobre Choreography

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de registro tiene 10+ pasos secuenciales con dependencias complejas.
- **Decisión:** Usar RegistrationCoordinator como orchestrator central en lugar de choreography distribuida.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 18.2. ADR-RD-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Authentication, Authorization e Input Validation son responsabilidades distintas con diferentes SLAs.
- **Decisión:** Separar en 3 Controls independientes (AuthenticationValidator, AuthorizationValidator, InputValidator) en lugar de un solo Validator.
- **Consecuencias:**
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 18.3. ADR-RD-003: Boundaries Separados para Sistemas Externos

- **Estado**: ✅ Accepted
- **Contexto:** SENASA, Stud Books y FEI son sistemas externos con SLAs y contratos diferentes.
- **Decisión:** Modelar cada sistema externo como un Boundary separado en lugar de un solo "ExternalSystems" boundary.
- **Consecuencias:**
  - ✅ Circuit breakers independientes
  - ✅ Fallbacks específicos por sistema
  - ✅ Monitoring granular
  - ⚠️ Más boundaries que mantener
  - ⚠️ Complejidad de integración
  - ⚠️ Requiere adapters específicos

### 18.4. ADR-RD-004: Value Objects como Entities en el Diagrama

- **Estado**: ✅ Accepted
- **Contexto:** DID, Microchip, UELN, etc. son Value Objects en el modelo de dominio, pero necesitan ser referenciados en el diagrama de robustez.
- **Decisión:** Modelar VOs como Entities en el diagrama de robustez para claridad visual, manteniendo su semántica de VO en el modelo de dominio.
- **Consecuencias:**
  - ✅ Claridad en el diagrama
  - ✅ Trazabilidad completa
  - ✅ Fácil mapeo a código
  - ⚠️ Posible confusión entre VO y Entity
  - ⚠️ Requiere documentación clara de la diferencia
  - ⚠️ Necesita consistencia entre diagramas

### 18.5. ADR-RD-005: ML Service como Actor Secundario

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados usa un modelo de ML que es un servicio externo al motor UMA.
- **Decisión:** Modelar ML Service como actor secundario en lugar de un Control interno.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ ML Service puede evolucionar independientemente
  - ✅ Fácil reemplazo del modelo
  - ⚠️ Dependencia externa
  - ⚠️ Latencia adicional de red
  - ⚠️ Requiere contract testing

---

## 19. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-001** | RegistrationCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-002** | Boundaries externos (SENASA, StudBook) caen frecuentemente | 3 | 4 | 12 | Circuit breakers + fallbacks + caching | Integration Lead |
| **RISK-RD-003** | ML Service tiene sesgos no detectados | 3 | 4 | 12 | Bias audits + diverse training data | ML Engineer |
| **RISK-RD-004** | KIZUSHI Interface tiene latencia alta | 2 | 5 | 10 | Async sealing + buffer + retry | SRE Lead |
| **RISK-RD-005** | Reglas BCE no se cumplen en implementación | 2 | 4 | 8 | ArchUnit tests + code review | Tech Lead |

---

## 20. Evolución hacia el Diagrama de Secuencia

### 20.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **RegistrationCoordinator** | `:RegistrationCoordinator` | Control lifeline |
| **AuthenticationValidator** | `:AuthenticationValidator` | Control lifeline |
| **SHUGO Interface** | `:SHUGO_IAM` | System lifeline |
| **Equino** | `:Equino` | Entity lifeline |
| **KIZUSHI Interface** | `:KIZUSHI` | System lifeline |

### 20.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Coordinador | WebForm | `iniciarRegistro()` | Sync |
| WebForm | RegistrationCoordinator | `registrarEquino(command)` | Sync |
| RegistrationCoordinator | AuthenticationValidator | `validarToken(token)` | Sync |
| AuthenticationValidator | SHUGO_IAM | `introspectToken(token)` | Sync |
| SHUGO_IAM | AuthenticationValidator | `claims` | Sync |
| RegistrationCoordinator | AuthorizationValidator | `validarPermisos(claims)` | Sync |
| AuthorizationValidator | SHUGO_IAM | `evaluatePolicies(claims)` | Sync |
| SHUGO_IAM | AuthorizationValidator | `decision` | Sync |
| RegistrationCoordinator | InputValidator | `validarDatos(data)` | Sync |
| RegistrationCoordinator | UniquenessChecker | `verificarUnicidad(identifiers)` | Sync |
| UniquenessChecker | SENASA | `verificarMicrochip(microchip)` | Sync |
| SENASA | UniquenessChecker | `resultado` | Sync |
| RegistrationCoordinator | DuplicateDetector | `detectarDuplicados(data)` | Sync |
| DuplicateDetector | ML_Service | `predecirDuplicado(data)` | Sync |
| ML_Service | DuplicateDetector | `score` | Sync |
| RegistrationCoordinator | DIDGenerator | `generarDID()` | Sync |
| DIDGenerator | KIZUSHI | `publicarDIDDocument(did)` | Sync |
| KIZUSHI | DIDGenerator | `confirmacion` | Sync |
| RegistrationCoordinator | PersistenceManager | `persistirEquino(equino)` | Sync |
| PersistenceManager | Equino | `create()` | Sync |
| RegistrationCoordinator | EventPublisher | `publicarEvento(event)` | Async |
| EventPublisher | Kafka | `publish(event)` | Async |
| RegistrationCoordinator | SealingManager | `sellarEvento(event)` | Sync |
| SealingManager | KIZUSHI | `sellarPQC(event)` | Sync |
| KIZUSHI | SealingManager | `ltvArchiveRef` | Sync |
| RegistrationCoordinator | NOTIFY | `notificarExito(notificacion)` | Async |
| RegistrationCoordinator | WebForm | `EquinoResponse` | Sync |
| WebForm | Coordinador | `mostrarConfirmacion()` | Sync |

### 20.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **alt** | Alternativa | Token válido/inválido | AuthenticationValidator, SHUGO_IAM |
| **alt** | Alternativa | Permisos OK/denegados | AuthorizationValidator, SHUGO_IAM |
| **alt** | Alternativa | Datos válidos/inválidos | InputValidator |
| **alt** | Alternativa | Sin duplicados/duplicado exacto | UniquenessChecker |
| **alt** | Alternativa | Score < 0.85 / >= 0.85 | DuplicateDetector, ML_Service |
| **alt** | Alternativa | SENASA OK/falla | UniquenessChecker, SENASA |
| **alt** | Alternativa | StudBook OK/falla | UniquenessChecker, StudBook |
| **alt** | Alternativa | KIZUSHI OK/falla | SealingManager, KIZUSHI |
| **loop** | Bucle | Retry hasta 3 veces | SealingManager, KIZUSHI |
| **par** | Paralelo | SENASA + StudBook en paralelo | UniquenessChecker, SENASA, StudBook |
| **par** | Paralelo | UUID + DID + claves en paralelo | DIDGenerator |
| **par** | Paralelo | Insert equino + identificadores + propietario | PersistenceManager |
| **break** | Excepción | Error de BD | PersistenceManager |
| **critical** | Región crítica | Transacción ACID | PersistenceManager |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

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

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en componentes |
| `Security_Threat_Model.md` | Amenazas STRIDE |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de diseño |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Architecture Validation** | ArchUnit, jqassistant | Validación de reglas BCE |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Robustness Diagram con 9 Boundaries, 10 Controls, 5 Entities, 6 Value Objects, 11 actores, reglas BCE validadas, 3 matrices de trazabilidad, 5 flujos de interacción, consideraciones de seguridad/privacidad/performance, 5 ADRs y 5 riesgos |

---

## 23. Anexos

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
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-01. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>