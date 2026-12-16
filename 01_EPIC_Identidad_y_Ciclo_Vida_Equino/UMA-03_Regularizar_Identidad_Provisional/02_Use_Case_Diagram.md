# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Caso de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Tech Leads, Legal Counsel y auditores de negocio  
> **Estándar de Referencia:** UML 2.5, Cockburn Use Case Model, IEEE 830, ISO/IEC/IEEE 29148, Ley 14.346, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Actores del Sistema](#3-actores-del-sistema)
- [4. Diagrama de Caso de Uso UML](#4-diagrama-de-caso-de-uso-uml)
- [5. Descripción Detallada de Actores](#5-descripción-detallada-de-actores)
- [6. Descripción Detallada de Casos de Uso](#6-descripción-detallada-de-casos-de-uso)
- [7. Relaciones entre Casos de Uso](#7-relaciones-entre-casos-de-uso)
- [8. Matriz de Actores vs. Casos de Uso](#8-matriz-de-actores-vs-casos-de-uso)
- [9. Escenarios de Uso](#9-escenarios-de-uso)
- [10. Casos de Uso Relacionados (EPIC 01)](#10-casos-de-uso-relacionados-epic-01)
- [11. Trazabilidad](#11-trazabilidad)
- [12. Consideraciones de Seguridad y Privacidad](#12-consideraciones-de-seguridad-y-privacidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos del Diagrama](#14-riesgos-específicos-del-diagrama)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-03: Regularizar Identidad Provisional**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño, con énfasis en las particularidades de este UC: **migración de DID provisional a definitivo**, **validación regulatoria con SENASA/Stud Book**, **resolución de Legal Hold**, **cancelación de alertas de regularización**, y **notificaciones a múltiples stakeholders**.

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, UX, desarrollo y legal
5. **Facilitar la trazabilidad** hacia requisitos, APIs y tests
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-03
8. **Servir de base** para los diagramas de actividad, secuencia y robustez
9. **Documentar compliance regulatorio** (Ley 14.346, SENASA)
10. **Modelar migración de identidad** (DID provisional → definitivo)

### 1.3. Alcance

Este documento cubre:

- ✅ **8 actores** (3 primarios, 5 secundarios internos/externos) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-03) con 15 sub-casos include y 4 extend
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **6 escenarios de uso** (happy path + alternativos + excepciones)
- ✅ **Casos de uso relacionados** del EPIC 01
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad y privacidad**
- ✅ **7 ADRs** específicos del diagrama
- ✅ **5 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Casos de uso de otros EPICs

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | **Fuente de requisitos**: este diagrama los visualiza |
| `01_Requirements_Specification.md` (UMA-02) | **Predecesor**: equino NN debe existir |
| `02_Use_Case_Diagram.md` (UMA-01) | **Complementa**: modelo de equino identificado |
| `02_Use_Case_Diagram.md` (UMA-02) | **Complementa**: modelo de equino NN |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades y VOs |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints relacionados |
| `07_Domain_Events_Contract.md` | **Emite**: eventos EquinoRegularizado, DIDMigrado, etc. |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos de actores |
| `10_Privacy_Retention_LegalHold.md` | **Aplica**: Legal Hold y privacidad |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en este documento |
|----------|----------|----------------------|
| **Actor** | Stick figure | Representa roles que interactúan con el sistema |
| **Use Case** | Elipse | Representa funcionalidad observable |
| **System Boundary** | Rectángulo | Delimita el sistema UMA |
| **Association** | Línea sólida | Relación actor-caso de uso |
| **Include** | Línea punteada con `<<include>>` | Comportamiento obligatorio |
| **Extend** | Línea punteada con `<<extend>>` | Comportamiento opcional |
| **Generalization** | Línea sólida con triángulo | Herencia entre actores o casos de uso |

### 2.2. Modelo de Cockburn

**Niveles de caso de uso aplicados:**

| Nivel | Descripción | Aplicación en UMA-03 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-03 |
| **Fish Level (Subfunction)** | Sub-función reutilizable | ✅ Casos de uso `<<include>>` |
| **Clam Level (Summary)** | Resumen de alto nivel | ✅ Casos de uso `<<extend>>` |

### 2.3. Principios de Diseño del Diagrama

| # | Principio | Descripción |
|---|-----------|-------------|
| **UCD1** | **Actor-Centric** | Cada actor tiene un propósito claro |
| **UCD2** | **Goal-Oriented** | Cada caso de uso representa un objetivo |
| **UCD3** | **Minimal Coupling** | Casos de uso independientes cuando es posible |
| **UCD4** | **Maximal Cohesion** | Cada caso de uso hace una sola cosa |
| **UCD5** | **Boundary Clarity** | Límites del sistema bien definidos |
| **UCD6** | **Traceability** | Cada elemento es trazable a requisitos |
| **UCD7** | **Completeness** | Todos los actores y casos de uso documentados |
| **UCD8** | **Consistency** | Notación UML estándar en todo el diagrama |
| **UCD9** | **Regulatory Compliance** | Integración con SENASA, Stud Book, HOUSHI |
| **UCD10** | **Identity Migration** | Migración de DID provisional a definitivo |

### 2.4. Diferencias Clave con UMA-01 y UMA-02

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) |
|---------|----------------------|-------------|------------------------|
| **Actor principal** | Coordinador | Rescatista | Coordinador/Veterinario/Propietario |
| **Propósito** | Crear identidad | Crear identidad provisional | Migrar identidad provisional → definitiva |
| **Estado inicial** | — | NN | NN |
| **Estado final** | Activo | NN | Activo |
| **DID** | Definitivo desde inicio | Provisional | Migración provisional → definitivo |
| **Identificadores** | Obligatorios al crear | Ninguno | Obligatorios al regularizar |
| **Deadline** | No aplica | 90 días | Debe estar vigente |
| **Legal Hold** | No aplica | Opcional | Debe resolverse |
| **Alertas** | No aplica | 4 escalonadas | Cancelar pendientes |
| **Validación externa** | SENASA/Stud Book | Opcional | Obligatoria |
| **Notificaciones** | NOTIFY | NOTIFY | SENASA + Stud Book + NOTIFY + HOUSHI |
| **Sub-casos include** | 10 | 13 | 15 |
| **Sub-casos extend** | 2 | 1 | 4 |
| **Complejidad regulatoria** | Media | Baja | Alta |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Coordinador de Santuario, Veterinario, Propietario | Inician la regularización para lograr un objetivo |
| **Secundarios (Internos)** | SHUGO IAM, KIZUSHI, HITO, NOTIFY, HOUSHI, OMOTE | Sistemas internos que asisten al caso de uso |
| **Secundarios (Externos)** | SENASA, Stud Books | Sistemas externos que validan identificadores |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Coordinador de Santuario | Primario | Media (semanal) | 🔴 Crítica |
| **ACT-02** | Veterinario | Primario | Baja (por regularización) | 🟠 Alta |
| **ACT-03** | Propietario | Primario | Baja (por regularización) | 🟡 Media |
| **ACT-04** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-05** | KIZUSHI | Secundario Interno | Alta (por regularización) | 🔴 Crítica |
| **ACT-06** | HITO | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-07** | NOTIFY | Secundario Interno | Media (por regularización) | 🟠 Alta |
| **ACT-08** | HOUSHI | Secundario Interno | Baja (si hay Legal Hold) | 🟠 Alta |
| **ACT-09** | OMOTE | Secundario Interno | Baja (por actualización) | 🟡 Media |
| **ACT-10** | SENASA | Secundario Externo | Alta (por microchip) | 🔴 Crítica |
| **ACT-11** | Stud Books | Secundario Externo | Alta (por UELN) | 🟠 Alta |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC03_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

title Diagrama de Caso de Uso — UMA-03: Regularizar Identidad Provisional (疾風)

left to right direction

' Actores Primarios
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario" as Vet #1976D2
actor "Propietario" as Prop #1976D2
actor "Usuario Autorizado\n(uma:equino:regularize)" as UserAuth #1976D2

' Actores Secundarios Internos
actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "HOUSHI\n(Legal)" as HOUSHI #757575
actor "OMOTE\n(Portal Público)" as OMOTE #757575

' Actores Secundarios Externos
actor "SENASA\n(Validación Microchip)" as SENASA #424242
actor "Stud Books\n(Validación UELN)" as StudBook #424242

' Sistema UMA
package "Sistema HAYATE\n(UMA Engine)" {
    usecase "UMA-03: Regularizar\nIdentidad Provisional" as UC03 #4CAF50
    
    usecase "Validar Existencia\ny Estado NN" as UC03_1
    usecase "Validar Deadline\nVigente" as UC03_2
    usecase "Validar Legal Hold\nResuelto" as UC03_3
    usecase "Validar Formato de\nIdentificadores" as UC03_4
    usecase "Verificar Unicidad\nde Identificadores" as UC03_5
    usecase "Validar con SENASA\n(si microchip)" as UC03_6
    usecase "Validar con Stud Book\n(si UELN)" as UC03_7
    usecase "Migrar DID Provisional\na Definitivo" as UC03_8
    usecase "Actualizar Estado\nVital NN → Activo" as UC03_9
    usecase "Cancelar Alertas\nPendientes" as UC03_10
    usecase "Resolver Legal Hold\n(si aplica)" as UC03_11
    usecase "Emitir Evento\nEquinoRegularizado" as UC03_12
    usecase "Sellar Transición\ncon PQC + LTV" as UC03_13
    usecase "Notificar a\nStakeholders" as UC03_14
    usecase "Actualizar Perfil\nPúblico" as UC03_15

    ' Sub-UCs extend (opcionales)
    usecase "Regularizar con\nGenealogía Completa" as UC03_16
    usecase "Regularizar con\nDocumentos Adicionales" as UC03_17
    usecase "Notificar a SENASA" as UC03_18
    usecase "Notificar a Stud Book" as UC03_19
}

' Relaciones Actor -> UC Principal
Coord --> UC03 : "Inicia regularización"
Vet --> UC03 : "Inicia regularización"
Prop --> UC03 : "Inicia regularización"

' Generalización de actores primarios
Coord -up-|> UserAuth
Vet -up-|> UserAuth
Prop -up-|> UserAuth
UserAuth --> UC03

' Relaciones UC Principal -> Sub-UCs (include)
UC03 ..> UC03_1 : <<include>>
UC03 ..> UC03_2 : <<include>>
UC03 ..> UC03_3 : <<include>>
UC03 ..> UC03_4 : <<include>>
UC03 ..> UC03_5 : <<include>>
UC03 ..> UC03_6 : <<include>>
UC03 ..> UC03_7 : <<include>>
UC03 ..> UC03_8 : <<include>>
UC03 ..> UC03_9 : <<include>>
UC03 ..> UC03_10 : <<include>>
UC03 ..> UC03_11 : <<include>>
UC03 ..> UC03_12 : <<include>>
UC03 ..> UC03_13 : <<include>>
UC03 ..> UC03_14 : <<include>>
UC03 ..> UC03_15 : <<include>>

' Relaciones UC Principal -> Sub-UCs opcionales (extend)
UC03_16 ..> UC03 : <<extend>>
UC03_17 ..> UC03 : <<extend>>
UC03_18 ..> UC03 : <<extend>>
UC03_19 ..> UC03 : <<extend>>

' Relaciones Sub-UCs -> Actores Secundarios
UC03_6 --> SENASA : "Validar microchip"
UC03_7 --> StudBook : "Validar UELN"
UC03_8 --> KIZUSHI : "Migrar DID"
UC03_12 --> KIZUSHI : "Sellar evento"
UC03_13 --> KIZUSHI : "PQC + LTV"
UC03_14 --> NOTIFY : "Notificar stakeholders"
UC03_11 --> HOUSHI : "Resolver Legal Hold"
UC03_15 --> OMOTE : "Actualizar perfil"
UC03_1 --> HITO : "Validar propietario"

note right of UC03
  **Caso de Uso Principal:**
  - ID: UMA-03
  - Prioridad: 🔴 Crítica
  - Fase: MVP (Sprint 3-4)
  - Complejidad: Muy Alta
  - Regulatory: Ley 14.346, SENASA
end note

note right of UC03_8
  **Migración DID:**
  did:hayate:nn:{uuid}
  → did:hayate:{uuid}
  Preserva historial
end note

note right of UC03_11
  **Legal Hold:**
  Solo se resuelve si
  denuncia fue archivada
  por autoridad competente
end note

note right of UC03_10
  **Cancelación Alertas:**
  - 30 días
  - 7 días
  - En deadline
  - Post-deadline
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC03_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas — UMA-03 (疾風)

package "Actores Primarios" {
    actor "Coordinador" as Coord
    actor "Veterinario" as Vet
    actor "Propietario" as Prop
}

package "Usuario Autorizado (Generalización)" {
    actor "Usuario Autorizado\n(uma:equino:regularize)" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC03.1: Validar Existencia y Estado NN" as UC1
    usecase "UC03.2: Validar Deadline Vigente" as UC2
    usecase "UC03.3: Validar Legal Hold Resuelto" as UC3
    usecase "UC03.4: Validar Formato Identificadores" as UC4
    usecase "UC03.5: Verificar Unicidad Identificadores" as UC5
    usecase "UC03.6: Validar con SENASA" as UC6
    usecase "UC03.7: Validar con Stud Book" as UC7
    usecase "UC03.8: Migrar DID Provisional a Definitivo" as UC8
    usecase "UC03.9: Actualizar Estado Vital" as UC9
    usecase "UC03.10: Cancelar Alertas Pendientes" as UC10
    usecase "UC03.11: Resolver Legal Hold" as UC11
    usecase "UC03.12: Emitir Evento" as UC12
    usecase "UC03.13: Sellar con PQC+LTV" as UC13
    usecase "UC03.14: Notificar Stakeholders" as UC14
    usecase "UC03.15: Actualizar Perfil Público" as UC15
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC03.16: Regularizar con Genealogía" as UC16
    usecase "UC03.17: Regularizar con Documentos" as UC17
    usecase "UC03.18: Notificar a SENASA" as UC18
    usecase "UC03.19: Notificar a Stud Book" as UC19
}

UserAuth --> Coord : <<generalize>>
UserAuth --> Vet : <<generalize>>
UserAuth --> Prop : <<generalize>>

UC1 ..> UC03_Main : <<include>>
UC2 ..> UC03_Main : <<include>>
UC3 ..> UC03_Main : <<include>>
UC4 ..> UC03_Main : <<include>>
UC5 ..> UC03_Main : <<include>>
UC6 ..> UC03_Main : <<include>>
UC7 ..> UC03_Main : <<include>>
UC8 ..> UC03_Main : <<include>>
UC9 ..> UC03_Main : <<include>>
UC10 ..> UC03_Main : <<include>>
UC11 ..> UC03_Main : <<include>>
UC12 ..> UC03_Main : <<include>>
UC13 ..> UC03_Main : <<include>>
UC14 ..> UC03_Main : <<include>>
UC15 ..> UC03_Main : <<include>>

UC16 .> UC03_Main : <<extend>>
UC17 .> UC03_Main : <<extend>>
UC18 .> UC03_Main : <<extend>>
UC19 .> UC03_Main : <<extend>>

note right of UC1
  **Precondición:**
  Equino debe existir
  y estar en estado NN
end note

note right of UC2
  **Deadline:**
  fecha_registro + 90 días
  > fecha_actual
end note

note right of UC8
  **Migración DID:**
  Atómica con actualización
  de estado vital
end note

note right of UC11
  **Legal Hold:**
  Requiere validación
  con HOUSHI API
end note

@enduml
```

---

## 5. Descripción Detallada de Actores

### 5.1. Actores Primarios

#### **ACT-01: Coordinador de Santuario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Responsable de la operación diaria del santuario, con permisos para regularizar equinos NN |
| **Objetivo Principal** | Regularizar equinos NN antes del deadline de 90 días para cumplir con Ley 14.346 y SENASA |
| **Frecuencia de Uso** | Media (semanal, según flujo de ingresos de equinos NN) |
| **Nivel de Autoridad** | Alto: puede regularizar equinos del tenant |
| **Autenticación** | OAuth 2.0 + MFA (TOTP o hardware) |
| **Permisos Requeridos** | `uma:equino:regularize` |
| **Dispositivos** | Web (desktop/tablet) |
| **Conectividad** | Online (requisito para validación SENASA/Stud Book) |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Presión regulatoria por deadline, complejidad de Legal Hold |
| **Relación con UC** | Actor principal en 70% de las regularizaciones |

**Escenario Típico:**
> "María, coordinadora del Refugio Los Aromos, recibe notificación de que el equino NN 'Esperanza' está a 30 días del deadline. Abre HAYATE, verifica que la denuncia asociada fue archivada, ingresa el microchip implantado por el veterinario, valida con SENASA, y completa la regularización. El sistema migra el DID provisional a definitivo, cancela las alertas pendientes, y notifica a SENASA."

---

#### **ACT-02: Veterinario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Profesional clínico que valida la identificación del equino y puede iniciar la regularización |
| **Objetivo Principal** | Validar microchip/UELN y regularizar equinos atendidos en clínica |
| **Frecuencia de Uso** | Baja (por regularización) |
| **Nivel de Autoridad** | Alto: puede regularizar equinos atendidos |
| **Autenticación** | OAuth 2.0 + MFA + Verificación KYC |
| **Permisos Requeridos** | `uma:equino:regularize` |
| **Dispositivos** | Tablet (clínica), Web (oficina) |
| **Conectividad** | Online |
| **Idioma** | es-AR, en-US |
| **Tech Literacy** | Alta |
| **Pain Points** | Integración con sistemas de clínica, validación de microchip |
| **Relación con UC** | Actor principal en 20% de las regularizaciones |

**Escenario Típico:**
> "El Dr. Carlos atiende un caballo rescatado 'Relámpago' que fue registrado como NN. Implanta el microchip, valida el formato, y desde su tablet inicia la regularización en HAYATE. El sistema valida con SENASA, migra el DID, y actualiza el estado vital a Activo."

---

#### **ACT-03: Propietario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Dueño legal del equino que puede iniciar la regularización de sus propios equinos NN |
| **Objetivo Principal** | Regularizar equinos NN de su propiedad para obtener identidad definitiva |
| **Frecuencia de Uso** | Baja (una vez por equino NN) |
| **Nivel de Autoridad** | Medio: solo puede regularizar sus propios equinos |
| **Autenticación** | OAuth 2.0 + MFA + Verificación propiedad |
| **Permisos Requeridos** | `uma:equino:regularize` (solo sus equinos) |
| **Dispositivos** | Web (desktop/mobile) |
| **Conectividad** | Online |
| **Idioma** | es-AR, en-US, pt-BR |
| **Tech Literacy** | Media |
| **Pain Points** | Verificación de propiedad, complejidad del proceso |
| **Relación con UC** | Actor principal en 10% de las regularizaciones |

**Escenario Típico:**
> "Juan, propietario de 'Trueno' (registrado como NN), recibe notificación de que el deadline se acerca. Abre HAYATE, verifica su propiedad del equino, ingresa el UELN del Stud Book, y completa la regularización. El sistema valida con el Stud Book, migra el DID, y actualiza el perfil público."

---

### 5.2. Actores Secundarios Internos

#### **ACT-04: SHUGO IAM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Responsabilidad** | Autenticación, autorización y gestión de relaciones |
| **Interacción con UC03** | Validar autenticación y permisos de regularización |
| **Protocolo** | OIDC + SCIM 2.0 + GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-05: KIZUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage, migración de DID |
| **Interacción con UC03** | Sellar evento EquinoRegularizado, migrar DID provisional a definitivo |
| **Protocolo** | gRPC + REST |
| **SLA** | 99.99% disponibilidad, < 500ms latency |
| **Fallback** | Buffer local + retry + DLQ |
| **Criticalidad** | 🔴 Sin KIZUSHI, no hay compliance legal |

---

#### **ACT-06: HITO**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Validación de propietario y consentimiento |
| **Interacción con UC03** | Validar que el actor es propietario del equino NN |
| **Protocolo** | REST + GraphQL |
| **SLA** | 99.9% disponibilidad, < 100ms latency |
| **Fallback** | Cache local de propietarios frecuentes |
| **Criticalidad** | 🟠 Alta, pero con fallback |

---

#### **ACT-07: NOTIFY**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Notificaciones multi-canal a stakeholders |
| **Interacción con UC03** | Notificar regularización exitosa a propietario, coordinador, SENASA |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.5% delivery rate |
| **Fallback** | Best effort, retry con backoff |
| **Criticalidad** | 🟠 Alta para notificaciones regulatorias |

---

#### **ACT-08: HOUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Gestión de denuncias y Legal Hold |
| **Interacción con UC03** | Validar que denuncia fue archivada para resolver Legal Hold |
| **Protocolo** | REST |
| **SLA** | 99% disponibilidad, < 2000ms latency |
| **Fallback** | Manual review si HOUSHI falla |
| **Criticalidad** | 🟠 Alta (solo si hay Legal Hold) |

---

#### **ACT-09: OMOTE**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Portal público de equinos |
| **Interacción con UC03** | Actualizar perfil público con nueva identidad definitiva |
| **Protocolo** | REST |
| **SLA** | 99% disponibilidad, < 500ms latency |
| **Fallback** | Skip si falla (no bloquea regularización) |
| **Criticalidad** | 🟡 Media |

---

### 5.3. Actores Secundarios Externos

#### **ACT-10: SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación oficial de microchips en Argentina |
| **Interacción con UC03** | Validar microchip durante regularización |
| **Protocolo** | REST API |
| **SLA** | 99.5% (externo, no controlado) |
| **Fallback** | Local validation + flag para verificación posterior |
| **Criticalidad** | 🔴 Crítica para microchip |

---

#### **ACT-11: Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación de UELN y genealogía |
| **Interacción con UC03** | Validar UELN durante regularización |
| **Protocolo** | REST API |
| **SLA** | 99% (externo, no controlado) |
| **Fallback** | Local validation + flag para verificación posterior |
| **Criticalidad** | 🟠 Alta para UELN |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-03

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-03 |
| **Nombre** | Regularizar Identidad Provisional |
| **Actor Principal** | Coordinador de Santuario (generalizado: Usuario Autorizado con permiso `uma:equino:regularize`) |
| **Actores Secundarios** | SHUGO IAM, KIZUSHI, HITO, NOTIFY, HOUSHI, OMOTE, SENASA, Stud Books |
| **Descripción** | Permite convertir un equino NN (registrado vía UMA-02) en un equino identificado, migrando el DID provisional a definitivo, vinculando identificadores (microchip/UELN), actualizando el estado vital a Activo, cancelando alertas de regularización, resolviendo Legal Hold si aplica, y notificando a stakeholders regulatorios |
| **Precondiciones** | Equino NN existe, está en estado NN, deadline vigente, Legal Hold resuelto (si aplica), actor autenticado con permisos |
| **Postcondiciones (Éxito)** | DID definitivo creado, identificadores vinculados, estado vital Activo, alertas canceladas, Legal Hold resuelto (si aplicaba), evento sellado con PQC + LTV, stakeholders notificados |
| **Postcondiciones (Fallo)** | Ningún dato modificado, error específico retornado, intento logueado |
| **Flujo Principal** | 37 pasos (ver `01_Requirements_Specification.md` sección 5.1) |
| **Flujos Alternativos** | 6 (solo microchip, solo UELN, con genealogía, con documentos, idempotency, dry-run) |
| **Flujos de Excepción** | 25 (auth, permisos, equino no existe, estado inválido, deadline vencido, Legal Hold, identificadores inválidos/duplicados, SENASA/Stud Book caídos, DID migration falla, etc.) |
| **Frecuencia** | Media (una vez por equino NN, dentro de los 90 días) |
| **Complejidad** | Muy Alta (migración de identidad + validaciones regulatorias) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 3-4) |
| **Estimación** | 230 Story Points, 10 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC03.1: Validar Existencia y Estado NN**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO, PostgreSQL |
| **Descripción** | Validar que el equino NN existe en el sistema y está en estado vital `NN` |
| **Entrada** | equino_nn_id |
| **Salida** | Equino NN válido o error |
| **Errores** | 404 si no existe, 409 si no está en estado NN |
| **SLA** | < 20ms |

---

#### **UC03.2: Validar Deadline Vigente**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar que el deadline de regularización (90 días desde registro NN) NO ha vencido |
| **Entrada** | fecha_registro del equino NN |
| **Salida** | Deadline vigente o vencido |
| **Errores** | 422 si deadline vencido |
| **SLA** | < 5ms |

---

#### **UC03.3: Validar Legal Hold Resuelto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HOUSHI |
| **Descripción** | Si el equino NN tiene Legal Hold activo, validar que la denuncia fue archivada por autoridad competente |
| **Entrada** | equino_nn_id, denuncia_id |
| **Salida** | Legal Hold resuelto o activo |
| **Errores** | 403 si Legal Hold activo sin resolver |
| **SLA** | < 2000ms |

---

#### **UC03.4: Validar Formato de Identificadores**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar formato de microchip (ISO 11784/11785, 15 dígitos, checksum Luhn) y/o UELN (15 caracteres alfanuméricos) |
| **Entrada** | microchip y/o UELN |
| **Salida** | Identificadores válidos o errores de formato |
| **Errores** | 400 si formato inválido |
| **SLA** | < 10ms |

---

#### **UC03.5: Verificar Unicidad de Identificadores**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | PostgreSQL |
| **Descripción** | Verificar que el microchip y/o UELN no están asociados a otros equinos en el sistema |
| **Entrada** | microchip y/o UELN |
| **Salida** | Identificadores únicos o duplicados |
| **Errores** | 409 si duplicado |
| **SLA** | < 20ms |

---

#### **UC03.6: Validar con SENASA (si microchip)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio si hay microchip) |
| **Actor Secundario** | SENASA |
| **Descripción** | Validar microchip con SENASA API para verificar que está registrado oficialmente |
| **Entrada** | microchip |
| **Salida** | Microchip válido o inválido |
| **Errores** | Fallback a validación local si SENASA cae |
| **SLA** | < 2000ms |

---

#### **UC03.7: Validar con Stud Book (si UELN)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio si hay UELN) |
| **Actor Secundario** | Stud Book |
| **Descripción** | Validar UELN con Stud Book API para verificar registro oficial y genealogía |
| **Entrada** | UELN |
| **Salida** | UELN válido o inválido |
| **Errores** | Fallback a validación local si Stud Book cae |
| **SLA** | < 2000ms |

---

#### **UC03.8: Migrar DID Provisional a Definitivo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Generar DID definitivo `did:hayate:{uuid}` y migrar desde DID provisional `did:hayate:nn:{uuid}`, preservando historial |
| **Entrada** | DID provisional |
| **Salida** | DID definitivo + DID Document W3C |
| **Errores** | 500 si migración falla tras 3 retries |
| **SLA** | < 150ms |

---

#### **UC03.9: Actualizar Estado Vital NN → Activo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Actualizar estado vital del equino de `NN` a `Activo` como parte de transacción atómica |
| **Entrada** | equino_nn_id |
| **Salida** | Estado vital actualizado |
| **Errores** | 422 si transición inválida |
| **SLA** | < 10ms |

---

#### **UC03.10: Cancelar Alertas Pendientes**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY |
| **Descripción** | Cancelar todas las alertas de regularización pendientes (30d, 7d, 0d, +7d) programadas en UC02 |
| **Entrada** | equino_nn_id |
| **Salida** | Alertas canceladas |
| **Errores** | Continuar con regularización si cancelación falla (async) |
| **SLA** | < 200ms |

---

#### **UC03.11: Resolver Legal Hold (si aplica)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio si hay Legal Hold) |
| **Actor Secundario** | HOUSHI |
| **Descripción** | Desactivar Legal Hold si la denuncia fue archivada por autoridad competente |
| **Entrada** | equino_nn_id, denuncia_id |
| **Salida** | Legal Hold resuelto o pendiente |
| **Errores** | 202 con `LEGAL_HOLD_PENDING` si HOUSHI no disponible |
| **SLA** | < 2000ms |

---

#### **UC03.12: Emitir Evento EquinoRegularizado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emitir evento CloudEvents 1.0 en topic `uma.equinos.regularizados` |
| **Entrada** | Datos del equino regularizado |
| **Salida** | Evento publicado |
| **Errores** | Buffer local + retry + DLQ |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC03.13: Sellar Transición con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Sellar evento con firma PQC (Ed25519 + ML-DSA-65) + LTV Archive |
| **Entrada** | Evento EquinoRegularizado |
| **Salida** | Evento sellado con ltv_archive_ref |
| **Errores** | Buffer + retry + DLQ |
| **SLA** | < 500ms |

---

#### **UC03.14: Notificar a Stakeholders**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY |
| **Descripción** | Notificar regularización exitosa a propietario, coordinador, y otros stakeholders |
| **Entrada** | equino_id, actor_did |
| **Salida** | Notificaciones enviadas |
| **Errores** | Best effort, retry |
| **SLA** | < 500ms (asíncrono) |

---

#### **UC03.15: Actualizar Perfil Público**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | OMOTE |
| **Descripción** | Actualizar perfil público del equino con nueva identidad definitiva |
| **Entrada** | equino_id, did_definitivo |
| **Salida** | Perfil actualizado |
| **Errores** | Skip si OMOTE falla |
| **SLA** | < 500ms |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC03.16: Regularizar con Genealogía Completa**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | — (interno) |
| **Condición de Extensión** | Si el coordinador conoce padre/madre del equino |
| **Descripción** | Registrar genealogía completa durante la regularización |
| **Entrada** | DID de padre y/o madre, coeficiente de consanguinidad |
| **Salida** | Genealogía registrada |
| **Errores** | 422 si coeficiente > 0.25 |
| **SLA** | < 100ms |

---

#### **UC03.17: Regularizar con Documentos Adicionales**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | S3 WORM |
| **Condición de Extensión** | Si el coordinador tiene documentos adicionales |
| **Descripción** | Adjuntar documentos (certificados, fotos) durante la regularización |
| **Entrada** | Archivos de documentos |
| **Salida** | Documentos almacenados en S3 WORM |
| **Errores** | 413 si payload > 15MB |
| **SLA** | < 2000ms |

---

#### **UC03.18: Notificar a SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | SENASA |
| **Condición de Extensión** | Si hay microchip válido |
| **Descripción** | Notificar a SENASA la regularización del equino con microchip |
| **Entrada** | microchip, equino_id |
| **Salida** | Notificación enviada |
| **Errores** | Retry + DLQ si SENASA falla |
| **SLA** | < 2000ms |

---

#### **UC03.19: Notificar a Stud Book**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Stud Book |
| **Condición de Extensión** | Si hay UELN válido |
| **Descripción** | Notificar al Stud Book la regularización del equino con UELN |
| **Entrada** | UELN, equino_id |
| **Salida** | Notificación enviada |
| **Errores** | Retry + DLQ si Stud Book falla |
| **SLA** | < 2000ms |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC03 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC03 incluye UC03.1 a UC03.15 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC03.16 a UC03.19 extienden UC03 |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | Coordinador, Veterinario, Propietario generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC03 (Principal)** | UC03.1 a UC03.15 | UC03.16 a UC03.19 | — |
| **UC03.1 (Validar Existencia)** | — | — | — |
| **UC03.2 (Validar Deadline)** | — | — | — |
| **UC03.3 (Validar Legal Hold)** | — | — | — |
| **UC03.4 (Validar Formato)** | — | — | — |
| **UC03.5 (Verificar Unicidad)** | — | — | — |
| **UC03.6 (Validar SENASA)** | — | — | — |
| **UC03.7 (Validar Stud Book)** | — | — | — |
| **UC03.8 (Migrar DID)** | — | — | — |
| **UC03.9 (Actualizar Estado)** | — | — | — |
| **UC03.10 (Cancelar Alertas)** | — | — | — |
| **UC03.11 (Resolver Legal Hold)** | — | — | — |
| **UC03.12 (Emitir Evento)** | — | — | — |
| **UC03.13 (Sellar PQC+LTV)** | — | — | — |
| **UC03.14 (Notificar)** | — | — | — |
| **UC03.15 (Actualizar Perfil)** | — | — | — |
| **UC03.16 (Genealogía)** | — | UC03 | — |
| **UC03.17 (Documentos)** | — | UC03 | — |
| **UC03.18 (Notificar SENASA)** | — | UC03 | — |
| **UC03.19 (Notificar Stud Book)** | — | UC03 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC03_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones — UMA-03 (疾風)

rectangle "UC03: Regularizar Identidad Provisional" as UC03

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC03.1: Validar Existencia y Estado NN" as UC1
    rectangle "UC03.2: Validar Deadline Vigente" as UC2
    rectangle "UC03.3: Validar Legal Hold Resuelto" as UC3
    rectangle "UC03.4: Validar Formato Identificadores" as UC4
    rectangle "UC03.5: Verificar Unicidad Identificadores" as UC5
    rectangle "UC03.6: Validar con SENASA" as UC6
    rectangle "UC03.7: Validar con Stud Book" as UC7
    rectangle "UC03.8: Migrar DID Provisional a Definitivo" as UC8
    rectangle "UC03.9: Actualizar Estado Vital" as UC9
    rectangle "UC03.10: Cancelar Alertas Pendientes" as UC10
    rectangle "UC03.11: Resolver Legal Hold" as UC11
    rectangle "UC03.12: Emitir Evento" as UC12
    rectangle "UC03.13: Sellar PQC+LTV" as UC13
    rectangle "UC03.14: Notificar Stakeholders" as UC14
    rectangle "UC03.15: Actualizar Perfil Público" as UC15
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC03.16: Regularizar con Genealogía" as UC16
    rectangle "UC03.17: Regularizar con Documentos" as UC17
    rectangle "UC03.18: Notificar a SENASA" as UC18
    rectangle "UC03.19: Notificar a Stud Book" as UC19
}

UC03 ..> UC1 : <<include>>
UC03 ..> UC2 : <<include>>
UC03 ..> UC3 : <<include>>
UC03 ..> UC4 : <<include>>
UC03 ..> UC5 : <<include>>
UC03 ..> UC6 : <<include>>
UC03 ..> UC7 : <<include>>
UC03 ..> UC8 : <<include>>
UC03 ..> UC9 : <<include>>
UC03 ..> UC10 : <<include>>
UC03 ..> UC11 : <<include>>
UC03 ..> UC12 : <<include>>
UC03 ..> UC13 : <<include>>
UC03 ..> UC14 : <<include>>
UC03 ..> UC15 : <<include>>

UC16 .> UC03 : <<extend>>
UC17 .> UC03 : <<extend>>
UC18 .> UC03 : <<extend>>
UC19 .> UC03 : <<extend>>

note right of Include
  **15 sub-casos obligatorios:**
  Se ejecutan siempre que
  UC03 se ejecuta
end note

note right of Extend
  **4 sub-casos opcionales:**
  Se ejecutan solo si
  se cumplen condiciones
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC03 | UC03.1 | UC03.2 | UC03.3 | UC03.4 | UC03.5 | UC03.6 | UC03.7 | UC03.8 | UC03.9 | UC03.10 | UC03.11 | UC03.12 | UC03.13 | UC03.14 | UC03.15 | UC03.16 | UC03.17 | UC03.18 | UC03.19 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Coordinador** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ I | ✅ I | — | — |
| **Veterinario** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ I | ✅ I | — | — |
| **Propietario** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | ✅ S | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **KIZUSHI** | — | — | — | — | — | — | — | — | ✅ S | — | — | — | ✅ S | ✅ S | — | — | — | — | — | — |
| **HITO** | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | ✅ S | — | — | — | — | — |
| **HOUSHI** | — | — | — | ✅ S | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — |
| **OMOTE** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — |
| **SENASA** | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — |
| **Stud Book** | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | ✅ S |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 3 (Coordinador, Veterinario, Propietario) |
| **Actores Secundarios Internos** | 6 (SHUGO, KIZUSHI, HITO, NOTIFY, HOUSHI, OMOTE) |
| **Actores Secundarios Externos** | 2 (SENASA, Stud Books) |
| **Total de Actores** | 11 |
| **Casos de Uso Include** | 15 |
| **Casos de Uso Extend** | 4 |
| **Total de Casos de Uso** | 20 (1 principal + 15 include + 4 extend) |
| **Complejidad de Interacción** | Muy Alta (11 actores × 20 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Regularización Completa con Microchip y UELN)

**Actor:** Coordinador de Santuario  
**Contexto:** Equino NN registrado hace 60 días, sin Legal Hold, con microchip y UELN disponibles

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador selecciona equino NN "Esperanza" de la lista | Detalle del equino NN mostrado |
| 2 | Sistema valida autenticación y permisos | OK |
| 3 | Sistema valida que equino existe y está en estado NN | OK |
| 4 | Sistema valida que deadline NO venció (60 días < 90 días) | OK |
| 5 | Sistema valida que no hay Legal Hold activo | OK |
| 6 | Coordinador ingresa microchip "032123456789012" y UELN "ARG001234567890" | — |
| 7 | Sistema valida formato de identificadores | OK |
| 8 | Sistema verifica unicidad de microchip y UELN | OK (sin duplicados) |
| 9 | Sistema valida microchip con SENASA API | OK (microchip registrado) |
| 10 | Sistema valida UELN con Stud Book API | OK (UELN registrado) |
| 11 | Coordinador confirma regularización | — |
| 12 | Sistema genera DID definitivo "did:hayate:550e8400-..." | OK |
| 13 | Sistema migra DID provisional a definitivo | OK |
| 14 | Sistema vincula microchip y UELN al equino | OK |
| 15 | Sistema actualiza estado vital de NN a Activo | OK |
| 16 | Sistema cancela 4 alertas de regularización pendientes | OK |
| 17 | Sistema emite evento EquinoRegularizado | OK |
| 18 | Sistema sella evento con PQC + LTV en KIZUSHI | OK |
| 19 | Sistema notifica a SENASA la regularización | OK |
| 20 | Sistema notifica a Stud Book la regularización | OK |
| 21 | Sistema notifica a propietario y coordinador | OK |
| 22 | Sistema actualiza perfil público en OMOTE | OK |
| 23 | Sistema retorna HTTP 200 con EquinoRegularizadoResponse | OK |
| 24 | Coordinador ve confirmación con DID definitivo | OK |

**Resultado:** Equino "Esperanza" regularizado con DID definitivo, microchip y UELN vinculados, estado vital Activo, alertas canceladas, stakeholders notificados.

---

### 9.2. Escenario 2: Regularización Solo con Microchip (sin UELN)

**Actor:** Veterinario  
**Contexto:** Equino NN con microchip implantado pero sin UELN registrado

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-5 | (Mismo que escenario 1) | — |
| 6 | Veterinario ingresa solo microchip "076123456789012" | — |
| 7 | Sistema valida formato de microchip | OK |
| 8 | Sistema verifica unicidad de microchip | OK |
| 9 | Sistema omite validación con Stud Book (sin UELN) | Skip |
| 10 | Sistema valida microchip con SENASA API | OK |
| 11-24 | (Continúa flujo normal) | — |

**Resultado:** Equino regularizado solo con microchip. UELN puede agregarse posteriormente vía UMA-04.

---

### 9.3. Escenario 3: Regularización con Legal Hold Resuelto

**Actor:** Coordinador de Santuario  
**Contexto:** Equino NN con denuncia archivada por autoridad competente

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-4 | (Mismo que escenario 1) | — |
| 5 | Sistema detecta Legal Hold activo | Legal Hold encontrado |
| 6 | Sistema valida con HOUSHI que denuncia fue archivada | OK (denuncia archivada) |
| 7 | Sistema resuelve Legal Hold automáticamente | Legal Hold desactivado |
| 8-24 | (Continúa flujo normal) | — |

**Resultado:** Equino regularizado con Legal Hold resuelto. HOUSHI notificado de la resolución.

---

### 9.4. Escenario 4: Regularización con Genealogía Completa

**Actor:** Coordinador de Santuario  
**Contexto:** Equino NN con padre y madre conocidos

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-11 | (Mismo que escenario 1) | — |
| 12 | Coordinador ingresa DID de padre "did:hayate:padre-uuid" y madre "did:hayate:madre-uuid" | — |
| 13 | Sistema valida que DIDs de padres existen | OK |
| 14 | Sistema valida coeficiente de consanguinidad < 0.25 | OK (0.0625) |
| 15 | Sistema crea registro de genealogía | OK |
| 16-24 | (Continúa flujo normal) | — |

**Resultado:** Equino regularizado con genealogía completa desde el inicio.

---

### 9.5. Escenario 5: Deadline Vencido (Excepción)

**Actor:** Coordinador de Santuario  
**Contexto:** Equino NN registrado hace 95 días (deadline vencido)

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-3 | (Mismo que escenario 1) | — |
| 4 | Sistema valida deadline | FAIL (95 días > 90 días) |
| 5 | Sistema retorna HTTP 422 `DEADLINE_EXCEEDED` | Error |
| 6 | Sistema notifica automáticamente a SENASA | Notificación enviada |
| 7 | Sistema loguea incumplimiento en KIZUSHI | Audit trail |
| 8 | Equino NN pasa a estado "No Regularizado" | Estado actualizado |

**Resultado:** Regularización bloqueada. Equino NN marcado como "No Regularizado" con consecuencias legales.

---

### 9.6. Escenario 6: Legal Hold Activo sin Resolver (Excepción)

**Actor:** Coordinador de Santuario  
**Contexto:** Equino NN con denuncia activa sin archivar

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-4 | (Mismo que escenario 1) | — |
| 5 | Sistema detecta Legal Hold activo | Legal Hold encontrado |
| 6 | Sistema valida con HOUSHI estado de denuncia | FAIL (denuncia activa) |
| 7 | Sistema retorna HTTP 403 `LEGAL_HOLD_ACTIVE` | Error |
| 8 | Sistema informa que debe resolverse denuncia primero | Mensaje mostrado |

**Resultado:** Regularización bloqueada. Debe resolverse la denuncia antes de regularizar.

---

## 10. Casos de Uso Relacionados (EPIC 01)

### 10.1. Mapa de Casos de Uso del EPIC 01

```plantuml
@startuml EPIC01_UC_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Casos de Uso — EPIC 01 UMA (疾風)

package "🔴 MVP Crítico (12 UCs)" {
    rectangle "UMA-01: Registrar\nEquino Identificado" as UC01
    rectangle "UMA-02: Registrar\nEquino NN" as UC02
    rectangle "UMA-03: Regularizar\nIdentidad" as UC03
    rectangle "UMA-04: Gestionar\nIdentificadores" as UC04
    rectangle "UMA-05: Detectar\nDuplicados" as UC05
    rectangle "UMA-06: Registrar\nNacimiento" as UC06
    rectangle "UMA-11: Gestionar\nGenealogía" as UC11
    rectangle "UMA-14: Buscar\nEquinos" as UC14
    rectangle "UMA-15: Consultar\nPerfil" as UC15
    rectangle "UMA-17: Generar\nPasaporte Vida" as UC17
    rectangle "UMA-18: Gestionar\nTransiciones" as UC18
    rectangle "UMA-20: Gestionar\nLegal Hold" as UC20
}

package "🟡 Fase 2 (7 UCs)" {
    rectangle "UMA-07: Importación\nMasiva" as UC07
    rectangle "UMA-08: Reseña\nGráfica" as UC08
    rectangle "UMA-09: Nombres\nAlias" as UC09
    rectangle "UMA-10: Actualizar\nAtributos" as UC10
    rectangle "UMA-12: Multimedia\nDocumentos" as UC12
    rectangle "UMA-13: Documentos\nPropiedad" as UC13
    rectangle "UMA-16: Visibilidad\nPrivacidad" as UC16
}

package "🟢 Fase 3 (1 UC)" {
    rectangle "UMA-19: Archivar\nRestaurar" as UC19
}

UC02 --> UC03 : "Regulariza NN\na identificado"
UC03 --> UC01 : "Convierte a\nidentificado"
UC03 --> UC04 : "Gestiona IDs\npost-regularización"
UC03 --> UC05 : "Detecta duplicados\npost-regularización"
UC03 --> UC11 : "Genealogía\npost-regularización"
UC03 --> UC14 : "Busca equinos\nregularizados"
UC03 --> UC15 : "Consulta perfil\nregularizado"
UC03 --> UC17 : "Genera Pasaporte\nVida"
UC03 --> UC18 : "Transiciones\npost-regularización"
UC03 --> UC20 : "Legal Hold\npost-regularización"

note right of UC03
  **UC Puente:**
  UC03 conecta el flujo
  NN (UC02) con el flujo
  identificado (UC01)
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-01** | Complementario | Registro alternativo (identificado desde inicio) |
| **UMA-02** | Predecesor | UC03 regulariza equinos creados por UC02 |
| **UMA-04** | Consecuente | Gestión posterior de identificadores |
| **UMA-05** | Consecuente | Detección de duplicados post-regularización |
| **UMA-06** | Relacionado | Registro de nacimientos (genealogía) |
| **UMA-11** | Consecuente | Gestión de genealogía post-regularización |
| **UMA-14** | Consecuente | Búsqueda de equinos regularizados |
| **UMA-15** | Consecuente | Consulta de perfil integral post-regularización |
| **UMA-17** | Consecuente | Generación de Pasaporte de Vida |
| **UMA-18** | Consecuente | Transiciones de estado vital post-regularización |
| **UMA-20** | Consecuente | Legal Hold post-regularización |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-001: Identidad única y verificable para cada equino |
| **Stakeholder need** | SN-003: Coordinadores necesitan regularizar equinos NN |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rules** | BR-UMA-001 a BR-UMA-012, BR-UMA-040 |
| **UC ID** | UMA-03 (en `04_Master_UC_Registry.md`) |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos/nn/{id}/regularizar` (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `EquinoRegularizado`, `DIDMigrado`, `LegalHoldResuelto`, `AlertasCanceladas` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Equino`, `Identificador`, `Propietario`, `Genealogía`, `DocumentoEquino`, `AlertaRegularizacion`, `DenunciaAsociada` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-03-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; Ley 14.346; SENASA Res. 211/2019 |
| **ADRs** | ADR-UMA-03-001 a ADR-UMA-03-007 |
| **Riesgos** | RISK-TECH-003, RISK-SEC-003, RISK-DEP-002 |

### 11.3. Matriz de Trazabilidad

| Actor | UC03 | UC03.1 | UC03.2 | UC03.3 | UC03.8 | UC03.12 | UC03.13 | UC03.18 | UC03.19 |
|-------|:----:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|
| **Coordinador** | I | — | — | — | — | — | — | — | — |
| **Veterinario** | I | — | — | — | — | — | — | — | — |
| **Propietario** | I | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | S | S | S | — | — | — | — | — |
| **KIZUSHI** | — | — | — | — | S | S | S | — | — |
| **HITO** | — | S | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — |
| **HOUSHI** | — | — | — | S | — | — | — | — | — |
| **OMOTE** | — | — | — | — | — | — | — | — | — |
| **SENASA** | — | — | — | — | — | — | — | S | — |
| **Stud Book** | — | — | — | — | — | — | — | — | S |

---

## 12. Consideraciones de Seguridad y Privacidad

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **Coordinador** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Veterinario** | OAuth 2.0 + MFA + KYC | RBAC + ABAC | KIZUSHI WORM + PQC |
| **Propietario** | OAuth 2.0 + MFA + Verificación propiedad | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **HITO** | mTLS + JWT | Internal | Internal logs |
| **NOTIFY** | mTLS + JWT | Internal | Internal logs |
| **HOUSHI** | mTLS + JWT | Internal | Internal logs |
| **OMOTE** | mTLS + JWT | Internal | Internal logs |
| **SENASA** | API Key + OAuth 2.0 | API scope | External logs |
| **Stud Book** | API Key | API scope | External logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **Coordinador** | Equino NN completo, DID provisional, identificadores | 🟠 Restringido | ✅ Sí (propietario) |
| **Veterinario** | Equino NN, microchip/UELN | 🟠 Restringido | ✅ Sí (propietario) |
| **Propietario** | Solo sus equinos NN | 🟡 Confidencial | ✅ Sí (auto-consentimiento) |
| **SHUGO IAM** | Actor metadata | 🟡 Confidencial | ✅ Sí (actor) |
| **KIZUSHI** | Eventos sellados | 🔴 Crítico | ✅ Sí (propietario) |
| **HITO** | Propietario metadata | 🟡 Confidencial | ✅ Sí (propietario) |
| **NOTIFY** | Email, teléfono | 🟡 Confidencial | ✅ Sí (actor) |
| **HOUSHI** | Denuncia metadata | 🔴 Crítico | ✅ Sí (denunciante) |
| **OMOTE** | Perfil público | 🟢 Público | ✅ Sí (propietario) |
| **SENASA** | Microchip | 🟠 Restringido | ✅ Sí (propietario) |
| **Stud Book** | UELN, genealogía | 🟢 Público | ✅ Sí (propietario) |

### 12.3. Controles de Seguridad en el Diagrama

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Autenticación** | OAuth 2.0 + MFA | UC03 (general) |
| **Autorización** | RBAC + ABAC + ReBAC | UC03 (general) |
| **Validación de identificadores** | Formato ISO + checksum | UC03.4 |
| **Unicidad de identificadores** | Database constraints | UC03.5 |
| **Validación regulatoria** | SENASA/Stud Book APIs | UC03.6, UC03.7 |
| **Migración de DID** | PQC signatures | UC03.8 |
| **Transición de estado** | State machine validation | UC03.9 |
| **Cancelación de alertas** | Atomic transaction | UC03.10 |
| **Legal Hold enforcement** | HOUSHI validation | UC03.11 |
| **Audit trail** | KIZUSHI WORM | UC03.13 |
| **Notificaciones regulatorias** | SENASA/Stud Book APIs | UC03.18, UC03.19 |
| **Publication Firewall** | OMOTE sanitization | UC03.15 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-UC03-001: Tres Actores Primarios con Diferentes Niveles de Autoridad

- **Estado**: ✅ Accepted
- **Contexto:** La regularización puede ser iniciada por coordinador, veterinario o propietario, cada uno con diferentes niveles de autoridad.
- **Decisión:** Modelar tres actores primarios con generalización a "Usuario Autorizado" y validación de permisos específica por rol.
- **Consecuencias:**
  - ✅ Flexibilidad para diferentes contextos de uso
  - ✅ Control granular de permisos
  - ✅ UX adaptada a cada rol
  - ⚠️ Complejidad de validación de permisos
  - ⚠️ Requiere ReBAC para propietario (solo sus equinos)
  - ⚠️ Necesita documentación clara de responsabilidades

### 13.2. ADR-UCD-UC03-002: Validación Regulatoria Obligatoria con SENASA/Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere validación de identificadores con organismos oficiales para cumplir con Ley 14.346 y SENASA Res. 211/2019.
- **Decisión:** Hacer la validación con SENASA (microchip) y Stud Book (UELN) obligatoria, con fallback a validación local + flag si las APIs fallan.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio garantizado
  - ✅ Identificadores verificados oficialmente
  - ✅ Trazabilidad legal completa
  - ⚠️ Dependencia de APIs externas
  - ⚠️ Posibles delays si APIs están caídas
  - ⚠️ Requiere circuit breakers y fallbacks

### 13.3. ADR-UCD-UC03-003: Migración de DID como Operación Atómica

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID provisional a definitivo debe ser atómica con la actualización de estado vital para mantener consistencia.
- **Decisión:** Implementar migración de DID y actualización de estado vital en la misma transacción ACID.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 13.4. ADR-UCD-UC03-004: Cancelación Automática de Alertas de Regularización

- **Estado**: ✅ Accepted
- **Contexto:** Una vez regularizado el equino, las alertas de regularización pendientes deben cancelarse automáticamente para evitar notificaciones innecesarias.
- **Decisión:** Cancelar todas las alertas pendientes como parte de la transacción de regularización, con notificación a stakeholders.
- **Consecuencias:**
  - ✅ No se envían alertas innecesarias
  - ✅ Limpieza automática del sistema
  - ✅ Mejor experiencia de usuario
  - ⚠️ Requiere integración con Alert Scheduler
  - ⚠️ Posible fallo si Alert Scheduler está caído
  - ⚠️ Necesita logging de cancelación

### 13.5. ADR-UCD-UC03-005: Resolución de Legal Hold con Validación de HOUSHI

- **Estado**: ✅ Accepted
- **Contexto:** Si el equino NN tiene Legal Hold activo por denuncia, la regularización solo puede proceder si la denuncia fue archivada por autoridad competente.
- **Decisión:** Validar con HOUSHI API que la denuncia fue archivada antes de permitir la regularización. Si HOUSHI no está disponible, retornar 202 con `LEGAL_HOLD_PENDING`.
- **Consecuencias:**
  - ✅ Cumplimiento legal estricto
  - ✅ Protección de evidencia
  - ✅ Trazabilidad de resoluciones
  - ⚠️ Dependencia de HOUSHI API
  - ⚠️ Posible bloqueo si HOUSHI está caído
  - ⚠️ Requiere coordinación con Legal Counsel

### 13.6. ADR-UCD-UC03-006: Notificación Automática a SENASA y Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** La regularización de un equino NN debe notificarse a los organismos oficiales para mantener registros actualizados.
- **Decisión:** Notificar automáticamente a SENASA (si hay microchip) y Stud Book (si hay UELN) como parte del flujo de regularización, con retry y DLQ si fallan.
- **Consecuencias:**
  - ✅ Registros oficiales actualizados
  - ✅ Cumplimiento regulatorio
  - ✅ Trazabilidad completa
  - ⚠️ Dependencia de APIs externas
  - ⚠️ Posibles delays si APIs están lentas
  - ⚠️ Requiere circuit breakers y fallbacks

### 13.7. ADR-UCD-UC03-007: Preservación de DID Provisional en Historial

- **Estado**: ✅ Accepted
- **Contexto:** El DID provisional debe preservarse en el historial de transiciones para trazabilidad completa, incluso después de la migración a DID definitivo.
- **Decisión:** Almacenar el DID provisional en el campo `did_provisional_anterior` del historial de transiciones, y mantener referencia en el DID Document definitivo.
- **Consecuencias:**
  - ✅ Trazabilidad completa de identidad
  - ✅ Compatibilidad con sistemas que consultan DID provisional
  - ✅ Audit trail inmutable
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere documentación clara de migración

---

## 14. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UCD-UC03-001** | SENASA API cae durante regularización | 3 | 4 | 12 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-UCD-UC03-002** | Stud Book API cae durante regularización | 3 | 3 | 9 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-UCD-UC03-003** | Migración de DID falla y deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-UCD-UC03-004** | Legal Hold no se resuelve correctamente | 2 | 5 | 10 | Validación con HOUSHI + fallback manual | Legal Counsel |
| **RISK-UCD-UC03-005** | Alertas no se cancelan después de regularización | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-UCD-UC03-006** | Deadline vencido no se detecta correctamente | 2 | 4 | 8 | Validación de fecha + testing | QA Lead |
| **RISK-UCD-UC03-007** | Identificadores duplicados no se detectan | 2 | 5 | 10 | Uniqueness check + database constraints | DBA Lead |
| **RISK-UCD-UC03-008** | Notificación a SENASA/Stud Book falla | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-UCD-UC03-009** | Perfil público no se actualiza en OMOTE | 2 | 3 | 6 | Retry + fallback manual | Integration Lead |
| **RISK-UCD-UC03-010** | Race condition en regularización concurrente | 2 | 4 | 8 | Database constraints + optimistic locking | Architect |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (equino identificado) |
| `01_Requirements_Specification.md` (UMA-02) | UC precedente (equino NN) |
| `01_Requirements_Specification.md` (UMA-03) | Requisitos que este diagrama visualiza |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades y VOs) |
| `02_Equine_Lifecycle_State_Model.md` | Transición NN → Activo |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | Estándares de identificadores |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | APIs expuestas |
| `07_Domain_Events_Contract.md` | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores |
| `09_NFR_and_Performance_Targets.md` | SLAs y targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad y retención |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Testing de UC |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV para sellado |
| `10_AI_Ethics_Standards.md` | ML en detección de duplicados |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Use Case Model** | Cockburn | https://alistair.cockburn.us/ | Modelo de casos de uso |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Use Case Diagram con 11 actores, 20 casos de uso (1 principal + 15 include + 4 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, 6 escenarios, casos de uso relacionados, trazabilidad, seguridad/privacidad y 7 ADRs |

---

## 17. Anexos

- **Anexo A:** Diagrama UML en PlantUML (source code)
- **Anexo B:** Matriz de Actores vs. Casos de Uso (CSV)
- **Anexo C:** Glosario de Términos UML
- **Anexo D:** Referencia UML 2.5 (https://www.omg.org/spec/UML/)
- **Anexo E:** Use Case Model de Cockburn (https://alistair.cockburn.us/)
- **Anexo F:** IEEE 830 Standard (https://en.wikipedia.org/wiki/IEEE_830)
- **Anexo G:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo H:** W3C DID Core Specification (https://www.w3.org/TR/did-core/)
- **Anexo I:** ISO 11784/11785 (Microchips)
- **Anexo J:** UELN Standard (WAHO)
- **Anexo K:** Ley 14.346 (Bienestar Animal Argentina)
- **Anexo L:** SENASA Resolución 211/2019
- **Anexo M:** GDPR Full Text (https://gdpr.eu/)
- **Anexo N:** WCAG 2.1 Guidelines (https://www.w3.org/TR/WCAG21/)

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción para la regularización de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-03. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Tech Leads y Legal Counsel.</i>
</div>