# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Caso de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Tech Leads, Legal Counsel y auditores de negocio  
> **Estándar de Referencia:** UML 2.5, Cockburn Use Case Model, IEEE 830, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard  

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

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño, con énfasis en las particularidades únicas de este UC:

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular)
- **Re-verificación periódica** automática con organismos externos
- **Desvinculación segura** con restricciones estrictas y justificación obligatoria
- **Historial inmutable** de todos los cambios (append-only)
- **Integración regulatoria** con SENASA, Stud Books y FEI
- **Detección de duplicados fuzzy** con UMA-05
- **Validación de formatos** específicos por tipo (ISO 11784/11785, UELN, etc.)

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, UX, desarrollo, legal y compliance
5. **Facilitar la trazabilidad** hacia requisitos, APIs y tests
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-04
8. **Servir de base** para los diagramas de actividad, secuencia y robustez
9. **Documentar compliance regulatorio** (ISO 11784/11785, UELN, SENASA)
10. **Modelar ciclo de vida completo** de identificadores post-regularización

### 1.3. Alcance

Este documento cubre:

- ✅ **11 actores** (3 primarios, 5 secundarios internos, 3 secundarios externos) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-04) con 14 sub-casos include y 4 extend
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **6 escenarios de uso** (happy path + alternativos + excepciones)
- ✅ **Casos de uso relacionados** del EPIC 01
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad y privacidad**
- ✅ **8 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Casos de uso de otros EPICs

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | **Fuente de requisitos**: este diagrama los visualiza |
| `01_Requirements_Specification.md` (UMA-01) | **Complementa**: modelo de equino identificado |
| `01_Requirements_Specification.md` (UMA-02) | **Predecesor**: equino NN debe regularizarse primero |
| `01_Requirements_Specification.md` (UMA-03) | **Predecesor**: equino debe estar en estado Activo |
| `01_EPIC_Domain_Model.md` | **Complementa**: modelo de dominio compartido |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Identifier_Standards.md` | **Complementa**: estándares de identificación |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints relacionados |
| `07_Domain_Events_Contract.md` | **Emite**: eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos de actores |
| `10_Privacy_Retention_LegalHold.md` | **Aplica**: privacidad y retención |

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

| Nivel | Descripción | Aplicación en UMA-04 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-04 |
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
| **UCD9** | **Regulatory Compliance** | Integración con SENASA, Stud Book, FEI |
| **UCD10** | **CRUD Lifecycle** | Ciclo de vida completo de identificadores |
| **UCD11** | **Append-Only Audit** | Historial inmutable de cambios |
| **UCD12** | **Safe Unlinking** | Desvinculación con restricciones |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) |
|---------|----------------------|-------------|------------------------|----------------------|
| **Actor principal** | Coordinador | Rescatista | Coordinador/Veterinario/Propietario | **Coordinador/Veterinario/Propietario** |
| **Operación principal** | Crear | Crear | Actualizar + Migrar | **CRUD completo** |
| **Dispositivo** | Web/Desktop | Mobile (prioritario) | Web (desktop/tablet) | **Web + Mobile** |
| **Conectividad** | Online | Offline-first (KIDŌ) | Online obligatorio | **Online obligatorio** |
| **Integraciones externas** | SENASA/Stud Book | Opcional | Obligatorias | **Periódicas + on-demand** |
| **Historial** | No | No | Migración DID | **Completo e inmutable** |
| **Sub-casos include** | 10 | 13 | 15 | **14** |
| **Sub-casos extend** | 2 | 1 | 4 | **4** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | **Alta** |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Coordinador de Santuario, Veterinario, Propietario Verificado | Inician la gestión de identificadores para lograr un objetivo |
| **Secundarios (Internos)** | KIZUSHI, SHUGO IAM, HITO, NOTIFY, OMOTE, UMA-05 | Sistemas internos que asisten al caso de uso |
| **Secundarios (Externos)** | SENASA, Stud Books, FEI | Sistemas externos que validan identificadores |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Coordinador de Santuario | Primario | Alta (diaria) | 🔴 Crítica |
| **ACT-02** | Veterinario | Primario | Media (semanal) | 🟠 Alta |
| **ACT-03** | Propietario Verificado | Primario | Baja (eventual) | 🟡 Media |
| **ACT-04** | KIZUSHI | Secundario Interno | Alta (por cambio) | 🔴 Crítica |
| **ACT-05** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-06** | HITO | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-07** | NOTIFY | Secundario Interno | Media (por cambio) | 🟠 Alta |
| **ACT-08** | OMOTE | Secundario Interno | Media (por cambio) | 🟡 Media |
| **ACT-09** | UMA-05 | Secundario Interno | Alta (por vinculación) | 🟠 Alta |
| **ACT-10** | SENASA | Secundario Externo | Alta (por verificación) | 🔴 Crítica |
| **ACT-11** | Stud Books | Secundario Externo | Alta (por verificación) | 🟠 Alta |
| **ACT-12** | FEI | Secundario Externo | Baja (por verificación) | 🟡 Media |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC04_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

title Diagrama de Caso de Uso - UMA-04: Gestionar Identificadores

left to right direction

' Actores Primarios
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario" as Vet #1976D2
actor "Propietario\nVerificado" as Prop #1976D2
actor "Usuario Autorizado\n(uma:identificador:*)" as UserAuth #1976D2

' Actores Secundarios Internos
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "OMOTE\n(Portal Publico)" as OMOTE #757575
actor "UMA-05\n(Duplicados)" as UMA05 #757575

' Actores Secundarios Externos
actor "SENASA\n(Validacion Microchip)" as SENASA #424242
actor "Stud Books\n(Validacion UELN)" as StudBook #424242
actor "FEI\n(Validacion Registro)" as FEI #424242

' Sistema UMA
package "Sistema HAYATE\n(UMA Engine)" {
    usecase "UMA-04: Gestionar\nIdentificadores" as UC04 #4CAF50

    usecase "Vincular Nuevo\nIdentificador" as UC04_1
    usecase "Validar Formato\npor Tipo" as UC04_2
    usecase "Verificar Unicidad\nGlobal" as UC04_3
    usecase "Verificar con\nOrganismo Externo" as UC04_4
    usecase "Re-verificar\nPeriodicamente" as UC04_5
    usecase "Actualizar Datos\nde Identificador" as UC04_6
    usecase "Desvincular\nIdentificador" as UC04_7
    usecase "Consultar Historial\nde Cambios" as UC04_8
    usecase "Emitir Eventos\nde Dominio" as UC04_9
    usecase "Sellar Cambios\ncon PQC + LTV" as UC04_10
    usecase "Notificar a\nOrganismos" as UC04_11
    usecase "Integrar con\nUMA-05" as UC04_12
    usecase "Validar Permisos\nRBAC/ABAC" as UC04_13
    usecase "Validar Legal Hold\nResuelto" as UC04_14
}

' Sub-UCs extend (opcionales)
usecase "Re-verificacion\nOn-Demand" as UC04_15
usecase "Exportar Historial\n(JSON/PDF)" as UC04_16
usecase "Fallback Regulatorio\nGraceful" as UC04_17
usecase "Deteccion de\nDuplicados Fuzzy" as UC04_18

' Relaciones Actor -> UC Principal
Coord --> UC04 : "Gestiona identificadores"
Vet --> UC04 : "Gestiona identificadores"
Prop --> UC04 : "Actualiza datos propios"

' Generalizacion de actores primarios
Coord -up-|> UserAuth
Vet -up-|> UserAuth
Prop -up-|> UserAuth
UserAuth --> UC04

' Relaciones UC Principal -> Sub-UCs (include)
UC04 ..> UC04_1 : <<include>>
UC04 ..> UC04_2 : <<include>>
UC04 ..> UC04_3 : <<include>>
UC04 ..> UC04_4 : <<include>>
UC04 ..> UC04_5 : <<include>>
UC04 ..> UC04_6 : <<include>>
UC04 ..> UC04_7 : <<include>>
UC04 ..> UC04_8 : <<include>>
UC04 ..> UC04_9 : <<include>>
UC04 ..> UC04_10 : <<include>>
UC04 ..> UC04_11 : <<include>>
UC04 ..> UC04_12 : <<include>>
UC04 ..> UC04_13 : <<include>>
UC04 ..> UC04_14 : <<include>>

' Relaciones UC Principal -> Sub-UCs opcionales (extend)
UC04_15 ..> UC04 : <<extend>>
UC04_16 ..> UC04_8 : <<extend>>
UC04_17 ..> UC04_4 : <<extend>>
UC04_18 ..> UC04_12 : <<extend>>

' Relaciones Sub-UCs -> Actores Secundarios
UC04_4 --> SENASA : "Validar microchip"
UC04_4 --> StudBook : "Validar UELN"
UC04_4 --> FEI : "Validar registro FEI"
UC04_5 --> SENASA : "Re-validar microchip"
UC04_5 --> StudBook : "Re-validar UELN"
UC04_9 --> KIZUSHI : "Emitir evento"
UC04_10 --> KIZUSHI : "Sellar con PQC"
UC04_11 --> NOTIFY : "Notificar"
UC04_11 --> OMOTE : "Actualizar perfil"
UC04_12 --> UMA05 : "Detectar duplicados"
UC04_13 --> SHUGO : "Validar permisos"
UC04_14 --> HITO : "Validar Legal Hold"

note right of UC04
  **Caso de Uso Principal:**
  - ID: UMA-04
  - Prioridad: Critica
  - Fase: MVP (Sprint 4-5)
  - Complejidad: Alta
  - Operacion: CRUD completo
end note

note right of UC04_7
  **Desvinculacion Segura:**
  - No permite desvincular
    unico ID verificado
  - Requiere justificacion
    (min 50 caracteres)
  - Soft delete
  - Audit trail completo
end note

note right of UC04_5
  **Re-verificacion Periodica:**
  - Automatica cada 12 meses
  - On-demand por usuario
  - Alertas si falla
  - Job programado
end note

note right of UC04_8
  **Historial Inmutable:**
  - Append-only table
  - Triggers de prevencion
  - Compliance ISO 27001
  - Exportable JSON/PDF
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC04_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas — UMA-04 (疾風)

package "Actores Primarios" {
    actor "Coordinador" as Coord
    actor "Veterinario" as Vet
    actor "Propietario" as Prop
}

package "Usuario Autorizado (Generalización)" {
    actor "Usuario Autorizado\n(uma:identificador:*)" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC04.1: Vincular Nuevo ID" as UC1
    usecase "UC04.2: Validar Formato" as UC2
    usecase "UC04.3: Verificar Unicidad" as UC3
    usecase "UC04.4: Verificar con Organismo" as UC4
    usecase "UC04.5: Re-verificar Periódicamente" as UC5
    usecase "UC04.6: Actualizar Datos" as UC6
    usecase "UC04.7: Desvincular ID" as UC7
    usecase "UC04.8: Consultar Historial" as UC8
    usecase "UC04.9: Emitir Eventos" as UC9
    usecase "UC04.10: Sellar con PQC" as UC10
    usecase "UC04.11: Notificar a Organismos" as UC11
    usecase "UC04.12: Integrar con UMA-05" as UC12
    usecase "UC04.13: Validar Permisos" as UC13
    usecase "UC04.14: Validar Legal Hold" as UC14
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC04.15: Re-verificación On-Demand" as UC15
    usecase "UC04.16: Exportar Historial" as UC16
    usecase "UC04.17: Fallback Regulatorio" as UC17
    usecase "UC04.18: Detección Duplicados Fuzzy" as UC18
}

UserAuth --> Coord : <<generalize>>
UserAuth --> Vet : <<generalize>>
UserAuth --> Prop : <<generalize>>

UC1 ..> UC04_Main : <<include>>
UC2 ..> UC04_Main : <<include>>
UC3 ..> UC04_Main : <<include>>
UC4 ..> UC04_Main : <<include>>
UC5 ..> UC04_Main : <<include>>
UC6 ..> UC04_Main : <<include>>
UC7 ..> UC04_Main : <<include>>
UC8 ..> UC04_Main : <<include>>
UC9 ..> UC04_Main : <<include>>
UC10 ..> UC04_Main : <<include>>
UC11 ..> UC04_Main : <<include>>
UC12 ..> UC04_Main : <<include>>
UC13 ..> UC04_Main : <<include>>
UC14 ..> UC04_Main : <<include>>

UC15 .> UC04_Main : <<extend>>
UC16 .> UC08 : <<extend>>
UC17 .> UC04 : <<extend>>
UC18 .> UC12 : <<extend>>

note right of UC1
  **CRUD Create:**
  Vincula nuevo identificador
  al equino identificado
end note

note right of UC6
  **CRUD Update:**
  Actualiza datos permitidos
  del identificador
end note

note right of UC7
  **CRUD Delete (soft):**
  Desvincula identificador
  con restricciones
end note

note right of UC8
  **CRUD Read:**
  Consulta historial completo
  de cambios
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
| **Descripción** | Responsable de la operación diaria del santuario, gestiona identificadores de equinos identificados |
| **Objetivo Principal** | Vincular, verificar, actualizar y desvincular identificadores de equinos del santuario |
| **Frecuencia de Uso** | Alta (diaria) |
| **Nivel de Autoridad** | Alto: puede gestionar todos los identificadores del tenant |
| **Autenticación** | OAuth 2.0 + MFA (TOTP o hardware) |
| **Permisos Requeridos** | `uma:identificador:manage`, `uma:identificador:verify`, `uma:identificador:unlink` |
| **Dispositivos** | Web (desktop/tablet) |
| **Conectividad** | Online obligatorio |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Validaciones regulatorias lentas, justificaciones tediosas |
| **Relación con UC** | Actor principal en 70% de las gestiones de identificadores |

**Escenario Típico:**
> "María, coordinadora del Refugio Los Aromos, recibe un equino identificado 'Esperanza' que necesita vincular su UELN al sistema. Abre HAYATE, selecciona el equino, ingresa el UELN, el sistema valida con Stud Book, y vincula el identificador al equino con estado 'verificado'."

---

#### **ACT-02: Veterinario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Profesional clínico que valida y vincula identificadores clínicos de equinos atendidos |
| **Objetivo Principal** | Vincular identificadores clínicos (microchip, certificado sanitario) a equinos atendidos |
| **Frecuencia de Uso** | Media (semanal) |
| **Nivel de Autoridad** | Alto: puede vincular y verificar identificadores clínicos |
| **Autenticación** | OAuth 2.0 + MFA + Verificación KYC |
| **Permisos Requeridos** | `uma:identificador:manage`, `uma:identificador:verify` |
| **Dispositivos** | Tablet (clínica), Web (oficina) |
| **Conectividad** | Online |
| **Idioma** | es-AR, en-US |
| **Tech Literacy** | Alta |
| **Pain Points** | Integración con sistemas de clínica, validación de microchip |
| **Relación con UC** | Actor principal en 20% de las gestiones de identificadores |

**Escenario Típico:**
> "El Dr. Carlos atiende a 'Relámpago' e implanta un nuevo microchip. Desde su tablet, abre HAYATE, vincula el microchip al equino, el sistema valida con SENASA, y el identificador queda verificado."

---

#### **ACT-03: Propietario Verificado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Dueño legal del equino que puede actualizar datos propios de identificadores |
| **Objetivo Principal** | Actualizar datos permitidos de identificadores de sus propios equinos |
| **Frecuencia de Uso** | Baja (eventual) |
| **Nivel de Autoridad** | Medio: solo puede actualizar datos propios de sus equinos |
| **Autenticación** | OAuth 2.0 + MFA + Verificación propiedad |
| **Permisos Requeridos** | `uma:identificador:update` (solo sus equinos) |
| **Dispositivos** | Web (desktop/mobile) |
| **Conectividad** | Online |
| **Idioma** | es-AR, en-US, pt-BR |
| **Tech Literacy** | Media |
| **Pain Points** | Verificación de propiedad, campos limitados |
| **Relación con UC** | Actor principal en 10% de las gestiones de identificadores |

**Escenario Típico:**
> "Juan, propietario de 'Trueno', necesita actualizar el organismo certificador de un registro. Abre HAYATE, verifica su propiedad, actualiza el campo permitido, y el sistema guarda el cambio con historial."

---

### 5.2. Actores Secundarios Internos

#### **ACT-04: KIZUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage |
| **Interacción con UC04** | Sellar eventos de cambios de identificadores |
| **Protocolo** | gRPC + REST |
| **SLA** | 99.99% disponibilidad, < 500ms latency |
| **Fallback** | Buffer local + retry + DLQ |
| **Criticalidad** | 🔴 Sin KIZUSHI, no hay compliance legal |

---

#### **ACT-05: SHUGO IAM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Responsabilidad** | Autenticación, autorización y gestión de relaciones |
| **Interacción con UC04** | Validar autenticación y permisos de gestión |
| **Protocolo** | OIDC + SCIM 2.0 + GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-06: HITO**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Validación de propietario y Legal Hold |
| **Interacción con UC04** | Validar que el actor es propietario del equino y que no hay Legal Hold |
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
| **Interacción con UC04** | Notificar cambios de identificadores a propietarios y organismos |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.5% delivery rate |
| **Fallback** | Best effort, retry con backoff |
| **Criticalidad** | 🟠 Alta para notificaciones |

---

#### **ACT-08: OMOTE**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Portal público de equinos |
| **Interacción con UC04** | Actualizar perfil público con nuevos identificadores |
| **Protocolo** | REST |
| **SLA** | 99% disponibilidad, < 500ms latency |
| **Fallback** | Skip si falla (no bloquea gestión) |
| **Criticalidad** | 🟡 Media |

---

#### **ACT-09: UMA-05 (Detección de Duplicados)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Detección de identificadores duplicados fuzzy |
| **Interacción con UC04** | Validar que no existan duplicados al vincular nuevo identificador |
| **Protocolo** | Event-driven + REST |
| **SLA** | 99.5% disponibilidad, < 500ms latency |
| **Fallback** | Local check (solo duplicados exactos) |
| **Criticalidad** | 🟠 Alta |

---

### 5.3. Actores Secundarios Externos

#### **ACT-10: SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación oficial de microchips en Argentina |
| **Interacción con UC04** | Validar y re-validar microchips |
| **Protocolo** | REST API |
| **SLA** | 99.5% (externo, no controlado) |
| **Fallback** | Local validation + flag `pending_verification` |
| **Criticalidad** | 🔴 Crítica para microchips |

---

#### **ACT-11: Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación de UELN y genealogía |
| **Interacción con UC04** | Validar y re-validar UELN |
| **Protocolo** | REST API |
| **SLA** | 99% (externo, no controlado) |
| **Fallback** | Local validation + flag `pending_verification` |
| **Criticalidad** | 🟠 Alta para UELN |

---

#### **ACT-12: FEI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación de registros FEI para competiciones |
| **Interacción con UC04** | Validar registros FEI |
| **Protocolo** | REST API |
| **SLA** | 99% (externo, no controlado) |
| **Fallback** | Local validation + flag |
| **Criticalidad** | 🟡 Media |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-04

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-04 |
| **Nombre** | Vincular, Validar y Gestionar Identificadores |
| **Actor Principal** | Coordinador de Santuario (generalizado: Usuario Autorizado con permisos `uma:identificador:*`) |
| **Actores Secundarios** | KIZUSHI, SHUGO IAM, HITO, NOTIFY, OMOTE, UMA-05, SENASA, Stud Books, FEI |
| **Descripción** | Permite gestionar el ciclo de vida completo de identificadores de equinos ya identificados (estado `Activo`): vincular nuevos identificadores, verificar con organismos externos, re-verificar periódicamente, actualizar datos permitidos, desvincular con restricciones, y consultar historial inmutable |
| **Precondiciones** | Equino existe en estado `Activo`, actor autenticado con permisos, no hay Legal Hold activo, KIZUSHI disponible |
| **Postcondiciones (Éxito)** | Identificador vinculado/actualizado/desvinculado, historial preservado, eventos emitidos y sellados, organismos notificados |
| **Postcondiciones (Fallo)** | Ningún dato modificado, error específico retornado, intento logueado |
| **Flujo Principal** | 20 pasos (ver `01_Requirements_Specification.md` sección 5.1) |
| **Flujos Alternativos** | 6 (fallback regulatorio, re-verificación on-demand, actualización, desvinculación segura, idempotency, dry-run) |
| **Flujos de Excepción** | 16 (auth, permisos, equino no existe, Legal Hold, formato inválido, duplicado, organismo caído, desvinculación insegura, justificación insuficiente, KIZUSHI caído, SHUGO caído, BD falla, race condition, payload grande, content-type, cross-tenant) |
| **Frecuencia** | Media-Alta (gestión continua post-regularización) |
| **Complejidad** | Alta (CRUD + validación regulatoria + historial inmutable) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 4-5) |
| **Estimación** | 240 Story Points, 10 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC04.1: Vincular Nuevo Identificador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SENASA, Stud Book, FEI, UMA-05 |
| **Descripción** | Vincular un nuevo identificador (microchip, UELN, registro FEI, etc.) a un equino ya identificado |
| **Entrada** | Tipo de identificador, valor, organismo certificador |
| **Salida** | Identificador vinculado con estado "verificado" o "pendiente" |
| **Errores** | 400 si formato inválido, 409 si duplicado |
| **SLA** | < 500ms |

---

#### **UC04.2: Validar Formato por Tipo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar el formato del identificador según su tipo (ISO 11784/11785 para microchip, UELN standard, etc.) |
| **Entrada** | Tipo de identificador, valor |
| **Salida** | Formato válido o errores específicos |
| **Errores** | 400 si formato inválido |
| **SLA** | < 10ms |

---

#### **UC04.3: Verificar Unicidad Global**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | PostgreSQL |
| **Descripción** | Verificar que el identificador no esté asociado a otro equino en el sistema |
| **Entrada** | Tipo de identificador, valor |
| **Salida** | Identificador único o duplicado |
| **Errores** | 409 si duplicado |
| **SLA** | < 20ms |

---

#### **UC04.4: Verificar con Organismo Externo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SENASA, Stud Book, FEI |
| **Descripción** | Validar el identificador con el organismo certificador correspondiente |
| **Entrada** | Tipo de identificador, valor |
| **Salida** | Identificador verificado o pendiente |
| **Errores** | Fallback a validación local si organismo falla |
| **SLA** | < 2000ms |

---

#### **UC04.5: Re-verificar Periódicamente**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Scheduler, SENASA, Stud Book, FEI |
| **Descripción** | Re-verificar identificadores automáticamente cada 12 meses |
| **Entrada** | Job programado |
| **Salida** | Identificadores re-verificados o marcados como fallidos |
| **Errores** | Alertas si re-verificación falla |
| **SLA** | Variable (job background) |

---

#### **UC04.6: Actualizar Datos de Identificador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO (para validación de propietario) |
| **Descripción** | Actualizar campos permitidos del identificador (organismo_certificador, metadata, es_principal) |
| **Entrada** | Campos actualizables, justificación |
| **Salida** | Identificador actualizado con nueva versión |
| **Errores** | 400 si campos no permitidos |
| **SLA** | < 100ms |

---

#### **UC04.7: Desvincular Identificador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY, organismos externos |
| **Descripción** | Desvincular un identificador del equino con restricciones estrictas (no único verificado, justificación obligatoria, soft delete) |
| **Entrada** | ID del identificador, justificación (mín 50 chars) |
| **Salida** | Identificador marcado como desvinculado |
| **Errores** | 422 si desvinculación insegura, 400 si justificación insuficiente |
| **SLA** | < 200ms |

---

#### **UC04.8: Consultar Historial de Cambios**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Consultar el historial inmutable de todos los cambios de identificadores del equino |
| **Entrada** | equino_id, filtros opcionales (tipo, fecha, actor) |
| **Salida** | Lista de cambios ordenados cronológicamente |
| **Errores** | 404 si equino no existe |
| **SLA** | < 100ms |

---

#### **UC04.9: Emitir Eventos de Dominio**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emitir eventos de dominio (IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado) |
| **Entrada** | Datos del cambio |
| **Salida** | Eventos publicados en Kafka |
| **Errores** | Buffer local + retry + DLQ |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC04.10: Sellar Cambios con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Sellar eventos de cambios con firma PQC (Ed25519 + ML-DSA-65) + LTV Archive |
| **Entrada** | Eventos de dominio |
| **Salida** | Eventos sellados con ltv_archive_ref |
| **Errores** | Buffer + retry + DLQ |
| **SLA** | < 500ms |

---

#### **UC04.11: Notificar a Organismos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY, SENASA, Stud Book, FEI, OMOTE |
| **Descripción** | Notificar a organismos externos y stakeholders sobre cambios de identificadores |
| **Entrada** | Tipo de cambio, datos del identificador |
| **Salida** | Notificaciones enviadas |
| **Errores** | Best effort, retry |
| **SLA** | < 500ms (asíncrono) |

---

#### **UC04.12: Integrar con UMA-05**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-05 |
| **Descripción** | Integrar con UMA-05 para detectar duplicados fuzzy al vincular nuevo identificador |
| **Entrada** | Datos del nuevo identificador |
| **Salida** | Resultado de detección de duplicados |
| **Errores** | Fallback a detección local de duplicados exactos |
| **SLA** | < 500ms |

---

#### **UC04.13: Validar Permisos RBAC/ABAC**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SHUGO IAM |
| **Descripción** | Validar que el actor tiene permisos adecuados para la operación solicitada |
| **Entrada** | Token JWT, acción solicitada |
| **Salida** | Decisión allow/deny |
| **Errores** | 403 si permisos insuficientes |
| **SLA** | < 50ms |

---

#### **UC04.14: Validar Legal Hold Resuelto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO, HOUSHI |
| **Descripción** | Validar que no hay Legal Hold activo sobre el equino |
| **Entrada** | equino_id |
| **Salida** | Legal Hold resuelto o activo |
| **Errores** | 403 si Legal Hold activo |
| **SLA** | < 100ms |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC04.15: Re-verificación On-Demand**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | SENASA, Stud Book, FEI |
| **Condición de Extensión** | Si el usuario solicita re-verificación manual |
| **Descripción** | Re-verificar un identificador específico on-demand |
| **Entrada** | ID del identificador |
| **Salida** | Identificador re-verificado o marcado como fallido |
| **Errores** | Fallback a validación local si organismo falla |
| **SLA** | < 2000ms |

---

#### **UC04.16: Exportar Historial (JSON/PDF)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | S3 WORM |
| **Condición de Extensión** | Si el usuario solicita exportación del historial |
| **Descripción** | Exportar el historial completo de cambios en formato JSON o PDF |
| **Entrada** | equino_id, formato (JSON/PDF) |
| **Salida** | Archivo exportado en S3 WORM |
| **Errores** | 500 si exportación falla |
| **SLA** | < 5000ms |

---

#### **UC04.17: Fallback Regulatorio Graceful**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | — (interno) |
| **Condición de Extensión** | Si el organismo externo no responde |
| **Descripción** | Continuar con validación local + flag `pending_verification` si organismo falla |
| **Entrada** | Timeout o error de organismo externo |
| **Salida** | Identificador vinculado con flag pendiente |
| **Errores** | Continúa con validación local |
| **SLA** | < 50ms (fallback) |

---

#### **UC04.18: Detección de Duplicados Fuzzy**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | UMA-05, ML Service |
| **Condición de Extensión** | Si UMA-05 detecta duplicado probable (0.80-0.95) |
| **Descripción** | Flaggea el identificador para revisión manual si hay duplicado probable |
| **Entrada** | Datos del identificador + score de similitud |
| **Salida** | Identificador flaggeado para revisión |
| **Errores** | Fallback a revisión manual |
| **SLA** | < 500ms |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC04 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC04 incluye UC04.1 a UC04.14 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC04.15 a UC04.18 extienden UC04 o sub-UCs |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | Coordinador, Veterinario, Propietario generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC04 (Principal)** | UC04.1 a UC04.14 | UC04.15, UC04.16, UC04.17 | — |
| **UC04.1 (Vincular)** | — | — | — |
| **UC04.2 (Validar Formato)** | — | — | — |
| **UC04.3 (Verificar Unicidad)** | — | — | — |
| **UC04.4 (Verificar Organismo)** | — | UC04.17 | — |
| **UC04.5 (Re-verificar)** | — | UC04.15 | — |
| **UC04.6 (Actualizar)** | — | — | — |
| **UC04.7 (Desvincular)** | — | — | — |
| **UC04.8 (Consultar Historial)** | — | UC04.16 | — |
| **UC04.9 (Emitir Eventos)** | — | — | — |
| **UC04.10 (Sellar PQC)** | — | — | — |
| **UC04.11 (Notificar)** | — | — | — |
| **UC04.12 (Integrar UMA-05)** | — | UC04.18 | — |
| **UC04.13 (Validar Permisos)** | — | — | — |
| **UC04.14 (Validar Legal Hold)** | — | — | — |
| **UC04.15 (Re-verificar On-Demand)** | — | UC04 | — |
| **UC04.16 (Exportar Historial)** | — | UC04.8 | — |
| **UC04.17 (Fallback Regulatorio)** | — | UC04.4 | — |
| **UC04.18 (Detección Fuzzy)** | — | UC04.12 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC04_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones — UMA-04 (疾風)

rectangle "UC04: Gestionar Identificadores" as UC04

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC04.1: Vincular Nuevo ID" as UC1
    rectangle "UC04.2: Validar Formato" as UC2
    rectangle "UC04.3: Verificar Unicidad" as UC3
    rectangle "UC04.4: Verificar con Organismo" as UC4
    rectangle "UC04.5: Re-verificar Periódicamente" as UC5
    rectangle "UC04.6: Actualizar Datos" as UC6
    rectangle "UC04.7: Desvincular ID" as UC7
    rectangle "UC04.8: Consultar Historial" as UC8
    rectangle "UC04.9: Emitir Eventos" as UC9
    rectangle "UC04.10: Sellar con PQC" as UC10
    rectangle "UC04.11: Notificar a Organismos" as UC11
    rectangle "UC04.12: Integrar con UMA-05" as UC12
    rectangle "UC04.13: Validar Permisos" as UC13
    rectangle "UC04.14: Validar Legal Hold" as UC14
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC04.15: Re-verificación On-Demand" as UC15
    rectangle "UC04.16: Exportar Historial" as UC16
    rectangle "UC04.17: Fallback Regulatorio" as UC17
    rectangle "UC04.18: Detección Duplicados Fuzzy" as UC18
}

UC04 ..> UC1 : <<include>>
UC04 ..> UC2 : <<include>>
UC04 ..> UC3 : <<include>>
UC04 ..> UC4 : <<include>>
UC04 ..> UC5 : <<include>>
UC04 ..> UC6 : <<include>>
UC04 ..> UC7 : <<include>>
UC04 ..> UC8 : <<include>>
UC04 ..> UC9 : <<include>>
UC04 ..> UC10 : <<include>>
UC04 ..> UC11 : <<include>>
UC04 ..> UC12 : <<include>>
UC04 ..> UC13 : <<include>>
UC04 ..> UC14 : <<include>>

UC15 .> UC04 : <<extend>>
UC16 .> UC8 : <<extend>>
UC17 .> UC4 : <<extend>>
UC18 .> UC12 : <<extend>>

note right of Include
  **14 sub-casos obligatorios:**
  Se ejecutan según la
  operación solicitada
end note

note right of Extend
  **4 sub-casos opcionales:**
  Se ejecutan solo si
  se cumplen condiciones
end note

note bottom of UC17
  **Fallback Graceful:**
  Si organismo externo falla,
  continúa con validación local
  y flag pending_verification
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC04 | UC04.1 | UC04.2 | UC04.3 | UC04.4 | UC04.5 | UC04.6 | UC04.7 | UC04.8 | UC04.9 | UC04.10 | UC04.11 | UC04.12 | UC04.13 | UC04.14 | UC04.15 | UC04.16 | UC04.17 | UC04.18 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Coordinador** | ✅ I | ✅ I | — | — | — | — | ✅ I | ✅ I | ✅ I | — | — | — | — | — | — | ✅ I | ✅ I | — | — |
| **Veterinario** | ✅ I | ✅ I | — | — | — | — | ✅ I | ✅ I | ✅ I | — | — | — | — | — | — | ✅ I | ✅ I | — | — |
| **Propietario** | ✅ I | — | — | — | — | — | ✅ I | — | ✅ I | — | — | — | — | — | — | — | ✅ I | — | — |
| **KIZUSHI** | — | — | — | — | — | — | — | — | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | ✅ S | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — |
| **OMOTE** | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — |
| **UMA-05** | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | ✅ S |
| **SENASA** | — | — | — | — | ✅ S | ✅ S | — | — | — | — | — | ✅ S | — | — | — | ✅ S | — | — | — |
| **Stud Book** | — | — | — | — | ✅ S | ✅ S | — | — | — | — | — | ✅ S | — | — | — | ✅ S | — | — | — |
| **FEI** | — | — | — | — | ✅ S | ✅ S | — | — | — | — | — | ✅ S | — | — | — | ✅ S | — | — | — |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 3 (Coordinador, Veterinario, Propietario) |
| **Actores Secundarios Internos** | 6 (KIZUSHI, SHUGO, HITO, NOTIFY, OMOTE, UMA-05) |
| **Actores Secundarios Externos** | 3 (SENASA, Stud Books, FEI) |
| **Total de Actores** | 12 |
| **Casos de Uso Include** | 14 |
| **Casos de Uso Extend** | 4 |
| **Total de Casos de Uso** | 19 (1 principal + 14 include + 4 extend) |
| **Complejidad de Interacción** | Alta (12 actores × 19 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Vinculación Completa con Microchip y UELN)

**Actor:** Coordinador de Santuario  
**Contexto:** Equino identificado "Esperanza" necesita vincular microchip y UELN

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador selecciona equino "Esperanza" de la lista | Detalle del equino identificado mostrado |
| 2 | Sistema valida autenticación y permisos | OK |
| 3 | Sistema valida que equino está en estado `Activo` | OK |
| 4 | Sistema valida que no hay Legal Hold activo | OK |
| 5 | Coordinador selecciona "Vincular nuevo identificador" | Formulario de vinculación abierto |
| 6 | Coordinador ingresa tipo "Microchip" y valor "032123456789012" | — |
| 7 | Sistema valida formato (ISO 11784/11785, 15 dígitos, checksum Luhn) | OK |
| 8 | Sistema verifica unicidad global del microchip | OK (sin duplicados) |
| 9 | Sistema valida microchip con SENASA API | OK (microchip válido) |
| 10 | Sistema integra con UMA-05 para detectar duplicados fuzzy | OK (sin duplicados fuzzy) |
| 11 | Coordinador confirma vinculación | — |
| 12 | Sistema crea registro en `uma.identificadores` | OK |
| 13 | Sistema crea entrada en `uma.historial_identificadores` | OK |
| 14 | Sistema emite evento `IdentificadorVinculado` | OK |
| 15 | Sistema emite evento `IdentificadorVerificado` | OK |
| 16 | Sistema sella eventos con PQC + LTV en KIZUSHI | OK |
| 17 | Sistema notifica a SENASA la vinculación | OK |
| 18 | Sistema actualiza perfil público en OMOTE | OK |
| 19 | Sistema retorna HTTP 201 Created | OK |
| 20 | Coordinador ve confirmación con identificador vinculado | OK |

**Resultado:** Microchip vinculado exitosamente al equino "Esperanza" con estado "verificado".

---

### 9.2. Escenario 2: Re-verificación Periódica Automática

**Actor:** Scheduler (sistema)  
**Contexto:** Job programado ejecuta re-verificación cada 12 meses

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Scheduler ejecuta job de re-verificación | Job iniciado |
| 2 | Sistema selecciona identificadores con última verificación > 12 meses | 50 identificadores encontrados |
| 3 | Para cada identificador, sistema valida con organismo externo | — |
| 4 | Sistema actualiza `fecha_verificacion` si válido | 45 identificadores re-verificados |
| 5 | Sistema marca como `verification_failed` si inválido | 3 identificadores fallidos |
| 6 | Sistema marca como `pending_reverification` si organismo no responde | 2 identificadores pendientes |
| 7 | Sistema emite eventos correspondientes | OK |
| 8 | Sistema notifica a coordinadores sobre fallos | OK |

**Resultado:** 50 identificadores procesados, 45 re-verificados, 3 fallidos, 2 pendientes.

---

### 9.3. Escenario 3: Actualización de Datos por Propietario

**Actor:** Propietario Verificado  
**Contexto:** Juan necesita actualizar el organismo certificador de un registro de "Trueno"

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Propietario selecciona equino "Trueno" | Detalle del equino mostrado |
| 2 | Sistema valida autenticación y propiedad | OK |
| 3 | Propietario selecciona "Actualizar datos" | Formulario de actualización abierto |
| 4 | Propietario ingresa nuevo organismo certificador | — |
| 5 | Sistema valida que el campo es actualizable | OK |
| 6 | Sistema solicita justificación | Justificación requerida |
| 7 | Propietario ingresa justificación (mín 50 chars) | OK |
| 8 | Sistema crea nueva versión del identificador | OK |
| 9 | Sistema preserva versión anterior en historial | OK |
| 10 | Sistema emite evento `IdentificadorActualizado` | OK |
| 11 | Sistema sella evento con PQC + LTV | OK |
| 12 | Sistema retorna HTTP 200 OK | OK |
| 13 | Propietario ve confirmación con nueva versión | OK |

**Resultado:** Organismo certificador actualizado exitosamente con historial de versiones preservado.

---

### 9.4. Escenario 4: Desvinculación Segura de Identificador

**Actor:** Coordinador de Santuario  
**Contexto:** María necesita desvincular un identificador obsoleto de "Esperanza"

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador selecciona equino "Esperanza" | Detalle del equino mostrado |
| 2 | Sistema valida autenticación y permisos | OK |
| 3 | Coordinador selecciona "Desvincular identificador" | Formulario de desvinculación abierto |
| 4 | Sistema valida que el equino tiene al menos otro identificador verificado | OK |
| 5 | Sistema solicita justificación (mín 50 chars) | Justificación requerida |
| 6 | Coordinador ingresa justificación | OK |
| 7 | Sistema valida justificación | OK |
| 8 | Sistema marca identificador como "desvinculado" (soft delete) | OK |
| 9 | Sistema crea entrada en historial de desvinculación | OK |
| 10 | Sistema emite evento `IdentificadorDesvinculado` | OK |
| 11 | Sistema sella evento con PQC + LTV | OK |
| 12 | Sistema notifica a organismo externo | OK |
| 13 | Sistema actualiza perfil público en OMOTE | OK |
| 14 | Sistema retorna HTTP 200 OK | OK |
| 15 | Coordinador ve confirmación con identificador desvinculado | OK |

**Resultado:** Identificador desvinculado exitosamente con audit trail completo.

---

### 9.5. Escenario 5: Fallback Regulatorio Graceful (SENASA Caído)

**Actor:** Coordinador de Santuario  
**Contexto:** SENASA API está caída, coordinador necesita vincular microchip urgentemente

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-8 | (Mismo que escenario 1) | — |
| 9 | Sistema intenta validar microchip con SENASA API | Timeout > 2000ms |
| 10 | Sistema activa circuit breaker para SENASA | Circuit breaker abierto |
| 11 | Sistema continúa con validación local de formato | OK |
| 12 | Sistema marca microchip como `pending_senasa_verification` | Flag activado |
| 13 | Sistema programa re-verificación automática en 24h | Job programado |
| 14-19 | (Continúa flujo normal) | — |
| 20 | Coordinador ve confirmación con advertencia de verificación pendiente | OK |

**Resultado:** Microchip vinculado exitosamente con flag de verificación pendiente.

---

### 9.6. Escenario 6: Desvinculación Insegura Bloqueada

**Actor:** Coordinador de Santuario  
**Contexto:** María intenta desvincular el único identificador verificado de "Relámpago"

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador selecciona equino "Relámpago" | Detalle del equino mostrado |
| 2 | Sistema valida autenticación y permisos | OK |
| 3 | Coordinador selecciona "Desvincular identificador" | Formulario de desvinculación abierto |
| 4 | Sistema valida que el equino tiene al menos otro identificador verificado | FAIL (único ID verificado) |
| 5 | Sistema retorna HTTP 422 `UNSAFE_UNLINK` | Error |
| 6 | Sistema muestra mensaje: "No se puede desvincular el único identificador verificado" | Mensaje mostrado |
| 7 | Sistema sugiere vincular nuevo identificador primero | Sugerencia mostrada |

**Resultado:** Desvinculación bloqueada por seguridad. Coordinador debe vincular nuevo identificador primero.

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

UC03 --> UC04 : "Habilita gestión\npost-regularización"
UC04 --> UC05 : "Detecta duplicados\nal vincular"
UC04 --> UC11 : "Genealogía vía UELN"
UC04 --> UC14 : "Búsqueda por\nidentificadores"
UC04 --> UC15 : "Consulta perfil con\nidentificadores"
UC04 --> UC17 : "Pasaporte de Vida\nrequiere IDs verificados"
UC04 --> UC18 : "Transiciones\npost-gestión"
UC04 --> UC20 : "Legal Hold\nbloquea gestión"

note right of UC04
  **UC de Gestión Continua:**
  UC04 opera sobre equinos
  ya identificados (post-UMA-03)
  CRUD completo de identificadores
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-01** | Complementario | Registro alternativo (identificado desde inicio) |
| **UMA-02** | Predecesor indirecto | Equino NN debe regularizarse primero (UMA-03) |
| **UMA-03** | Predecesor directo | Equino debe estar en estado Activo para gestionar IDs |
| **UMA-05** | Complementario | Detección de duplicados al vincular |
| **UMA-06** | Relacionado | Registro de nacimientos (genealogía) |
| **UMA-11** | Consecuente | Gestión de genealogía vía UELN |
| **UMA-14** | Consecuente | Búsqueda por identificadores |
| **UMA-15** | Consecuente | Consulta de perfil integral con identificadores |
| **UMA-17** | Consecuente | Generación de Pasaporte de Vida (requiere IDs verificados) |
| **UMA-18** | Consecuente | Transiciones de estado vital post-gestión |
| **UMA-20** | Relacionado | Legal Hold bloquea gestión de identificadores |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-002: Gestión completa de identificadores equinos |
| **Stakeholder need** | SN-004: Coordinadores necesitan gestionar identificadores post-regularización |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rules** | BR-UMA-019 a BR-UMA-055 |
| **UC ID** | UMA-04 (en `04_Master_UC_Registry.md`) |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos/{id}/identificadores`, `PATCH`, `DELETE`, `GET` (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `IdentificadorVinculado`, `IdentificadorVerificado`, `IdentificadorActualizado`, `IdentificadorDesvinculado`, `IdentificadorReVerificado` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Identificador`, `HistorialIdentificadores`, `OrganismoCertificador` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-04-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; Ley 14.346; ISO 11784/11785; UELN |
| **ADRs** | ADR-UMA-04-001 a ADR-UMA-04-010 |
| **Riesgos** | RISK-TECH-004, RISK-SEC-004, RISK-DEP-003 |

### 11.3. Matriz de Trazabilidad

| Actor | UC04 | UC04.1 | UC04.2 | UC04.3 | UC04.4 | UC04.5 | UC04.6 | UC04.7 | UC04.8 | UC04.9 | UC04.10 | UC04.11 | UC04.12 | UC04.13 | UC04.14 | UC04.15 | UC04.16 | UC04.17 | UC04.18 |
|-------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Coordinador** | I | I | — | — | — | — | I | I | I | — | — | — | — | — | — | I | I | — | — |
| **Veterinario** | I | I | — | — | — | — | I | I | I | — | — | — | — | — | — | I | I | — | — |
| **Propietario** | I | — | — | — | — | — | I | — | I | — | — | — | — | — | — | — | I | — | — |
| **KIZUSHI** | — | — | — | — | — | — | — | — | — | S | S | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | S | — | — | — | — | — | — | — | S | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — |
| **OMOTE** | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — |
| **UMA-05** | — | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | S |
| **SENASA** | — | — | — | — | S | S | — | — | — | — | — | S | — | — | — | S | — | — | — |
| **Stud Book** | — | — | — | — | S | S | — | — | — | — | — | S | — | — | — | S | — | — | — |
| **FEI** | — | — | — | — | S | S | — | — | — | — | — | S | — | — | — | S | — | — | — |

---

## 12. Consideraciones de Seguridad y Privacidad

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **Coordinador** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Veterinario** | OAuth 2.0 + MFA + KYC | RBAC + ABAC | KIZUSHI WORM + PQC |
| **Propietario** | OAuth 2.0 + MFA + Verificación propiedad | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **HITO** | mTLS + JWT | Internal | Internal logs |
| **NOTIFY** | mTLS + JWT | Internal | Internal logs |
| **OMOTE** | mTLS + JWT | Internal | Internal logs |
| **UMA-05** | mTLS + JWT | Internal | Internal logs |
| **SENASA** | API Key + OAuth 2.0 + mTLS | API scope | External logs |
| **Stud Book** | API Key + mTLS | API scope | External logs |
| **FEI** | API Key + OAuth 2.0 | API scope | External logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **Coordinador** | Todos los identificadores del tenant | 🟠 Restringido | ✅ Sí (propietario) |
| **Veterinario** | Identificadores clínicos | 🟠 Restringido | ✅ Sí (propietario) |
| **Propietario** | Solo sus propios equinos | 🟡 Confidencial | ✅ Sí (auto-consentimiento) |
| **KIZUSHI** | Eventos sellados | 🔴 Crítico | ✅ Sí (propietario) |
| **SHUGO IAM** | Actor metadata | 🟡 Confidencial | ✅ Sí (actor) |
| **HITO** | Propietario metadata | 🟡 Confidencial | ✅ Sí (propietario) |
| **NOTIFY** | Email, teléfono | 🟡 Confidencial | ✅ Sí (actor) |
| **OMOTE** | Perfil público | 🟢 Público | ✅ Sí (propietario) |
| **UMA-05** | Datos para detección de duplicados | 🟠 Restringido | ✅ Sí (propietario) |
| **SENASA** | Microchip | 🟠 Restringido | ✅ Sí (propietario) |
| **Stud Book** | UELN | 🟢 Público | ✅ Sí (propietario) |
| **FEI** | Registro FEI | 🟢 Público | ✅ Sí (propietario) |

### 12.3. Controles de Seguridad en el Diagrama

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Autenticación** | OAuth 2.0 + MFA | UC04 (general) |
| **Autorización** | RBAC + ABAC + ReBAC | UC04.13 |
| **Validación de formato** | ISO 11784/11785, UELN standard | UC04.2 |
| **Unicidad global** | Database constraints | UC04.3 |
| **Verificación regulatoria** | SENASA/Stud Book/FEI APIs | UC04.4 |
| **Re-verificación periódica** | Job scheduler | UC04.5 |
| **Mass assignment prevention** | DTOs estrictos | UC04.6 |
| **Desvinculación segura** | Validación + justificación | UC04.7 |
| **Historial append-only** | Triggers de prevención | UC04.8 |
| **Audit trail** | KIZUSHI WORM | UC04.10 |
| **Notificaciones regulatorias** | SENASA/Stud Book/FEI APIs | UC04.11 |
| **Detección de duplicados** | UMA-05 integration | UC04.12 |
| **Optimistic locking** | Campo `version` | UC04.6 |
| **Publication Firewall** | OMOTE sanitization | UC04.11 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-UC04-001: CRUD Completo sobre Identificadores con Restricciones

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores requieren gestión completa (vincular, verificar, actualizar, desvincular) pero con restricciones estrictas para mantener integridad.
- **Decisión:** Modelar CRUD completo con restricciones: no desvincular único ID verificado, justificación obligatoria para desvinculación, soft delete en lugar de hard delete.
- **Consecuencias:**
  - ✅ Flexibilidad de gestión post-regularización
  - ✅ Integridad de datos mantenida
  - ✅ Audit trail completo
  - ⚠️ Complejidad de validaciones de seguridad
  - ⚠️ Requiere justificación para operaciones críticas
  - ⚠️ Necesita proceso formal de enmienda para correcciones

### 13.2. ADR-UCD-UC04-002: Validación de Formato Específica por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Cada tipo de identificador tiene un formato específico (ISO 11784/11785 para microchip, UELN standard, etc.).
- **Decisión:** Modelar validación de formato como sub-UC específico por tipo con Strategy Pattern.
- **Consecuencias:**
  - ✅ Validación precisa por tipo
  - ✅ Fácil extensión a nuevos tipos
  - ✅ Compliance con estándares internacionales
  - ⚠️ Más código que mantener
  - ⚠️ Requiere actualización cuando cambian estándares
  - ⚠️ Necesita tests exhaustivos por tipo

### 13.3. ADR-UCD-UC04-003: Re-verificación Periódica como Sub-UC Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores deben re-verificarse periódicamente para mantener su validez.
- **Decisión:** Modelar re-verificación periódica como sub-UC obligatorio con job programado cada 12 meses + re-verificación on-demand como extend.
- **Consecuencias:**
  - ✅ Identificadores siempre actualizados
  - ✅ Detección temprana de problemas
  - ✅ Compliance regulatorio
  - ⚠️ Carga adicional en APIs externas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita alertas para fallos de re-verificación

### 13.4. ADR-UCD-UC04-004: Historial Inmutable como Sub-UC Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** Todos los cambios de identificadores deben ser trazables e inmutables para compliance.
- **Decisión:** Modelar consulta de historial como sub-UC obligatorio con tabla append-only y triggers de prevención.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Trazabilidad legal
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 13.5. ADR-UCD-UC04-005: Desvinculación Segura como Sub-UC con Restricciones

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación de identificadores es una operación crítica que puede afectar la identidad del equino.
- **Decisión:** Modelar desvinculación como sub-UC con restricciones: no único ID verificado, justificación obligatoria, soft delete.
- **Consecuencias:**
  - ✅ Prevención de desvinculaciones accidentales
  - ✅ Audit trail de justificaciones
  - ✅ Integridad de identidad mantenida
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere validación compleja
  - ⚠️ Necesita proceso de apelación

### 13.6. ADR-UCD-UC04-006: Fallback Graceful para Organismos Externos

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI pueden fallar o tener latencia alta.
- **Decisión:** Modelar fallback graceful como extend de UC04.4: si la API falla, continuar con validación local + flag `pending_verification`.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Vinculación no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Posible vinculación sin verificación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 13.7. ADR-UCD-UC04-007: Integración con UMA-05 para Detección de Duplicados

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación de nuevos identificadores debe verificar que no existan duplicados fuzzy.
- **Decisión:** Modelar integración con UMA-05 como sub-UC obligatorio con detección de duplicados fuzzy como extend.
- **Consecuencias:**
  - ✅ Prevención de duplicados de identidad
  - ✅ Integridad de datos mejorada
  - ✅ Compliance regulatorio
  - ⚠️ Dependencia de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 13.8. ADR-UCD-UC04-008: Exportación de Historial como Extend Opcional

- **Estado**: ✅ Accepted
- **contexto:** Los usuarios pueden necesitar exportar el historial de cambios para auditorías o compliance.
- **Decisión:** Modelar exportación de historial (JSON/PDF) como extend opcional de UC04.8.
- **Consecuencias:**
  - ✅ Flexibilidad para auditorías
  - ✅ Compliance con regulaciones de exportación
  - ✅ Mejor experiencia de usuario
  - ⚠️ Storage adicional para archivos exportados
  - ⚠️ Requiere generación de PDF
  - ⚠️ Necesita control de acceso a exportaciones

---

## 14. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UCD-UC04-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-UCD-UC04-002** | Stud Book API no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-UCD-UC04-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-UCD-UC04-004** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-UCD-UC04-005** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-UCD-UC04-006** | Organismo externo no disponible | 3 | 4 | 12 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-UCD-UC04-007** | Detección de duplicados falsa positiva | 3 | 3 | 9 | Threshold configurable + manual review | ML Engineer |
| **RISK-UCD-UC04-008** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-UCD-UC04-009** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-UCD-UC04-010** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-04) | Requisitos que este diagrama visualiza |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (creación con IDs) |
| `01_Requirements_Specification.md` (UMA-02) | UC precedente (creación sin IDs) |
| `01_Requirements_Specification.md` (UMA-03) | UC precedente (regularización con IDs) |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades y VOs) |
| `02_Equine_Lifecycle_State_Model.md` | Estado Activo requerido |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | Estándares de identificación |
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
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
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
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Use Case Diagram con 12 actores, 19 casos de uso (1 principal + 14 include + 4 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, 6 escenarios, casos de uso relacionados, trazabilidad, seguridad/privacidad y 8 ADRs |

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
- **Anexo I:** ISO 11784/11785 Standard (https://www.iso.org/standard/16416.html)
- **Anexo J:** UELN Standard (WAHO)
- **Anexo K:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo L:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo M:** FEI Regulations
- **Anexo N:** GDPR Full Text (https://gdpr.eu/)
- **Anexo O:** WCAG 2.1 Guidelines (https://www.w3.org/TR/WCAG21/)

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción para la gestión completa de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-04. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Tech Leads, Legal Counsel y Compliance Officers.</i>
</div>