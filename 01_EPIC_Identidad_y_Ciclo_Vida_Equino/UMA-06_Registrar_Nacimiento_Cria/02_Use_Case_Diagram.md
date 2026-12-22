# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Caso de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Tech Leads, Legal Counsel, Compliance Officers y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Cockburn Use Case Model, ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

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
- [12. Consideraciones de Seguridad, Privacidad y Compliance](#12-consideraciones-de-seguridad-privacidad-y-compliance)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos del Diagrama](#14-riesgos-específicos-del-diagrama)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-06: Registrar Nacimiento**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño, con énfasis en las particularidades únicas de este UC:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración con UMA-05** para detección de duplicados en nacimientos
- **Integración con UMA-11** para gestión de genealogía
- **Fallback graceful** a validación manual cuando stud books fallan
- **Certificado temporal** cuando emisión permanente falla
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, UX, desarrollo, legal y compliance
5. **Facilitar la trazabilidad** hacia requisitos, APIs y tests
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-06
8. **Servir de base** para los diagramas de actividad, secuencia y robustez
9. **Documentar compliance** regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346)
10. **Modelar integración** con stud books y laboratorios DNA
11. **Modelar genealogía** como eje central del registro
12. **Modelar certificación** con validez legal

### 1.3. Alcance

Este documento cubre:

- ✅ **12 actores** (3 primarios, 6 secundarios internos, 3 secundarios externos) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-06) con 16 sub-casos include y 5 extend
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **6 escenarios de uso** (happy path + alternativos + excepciones)
- ✅ **Casos de uso relacionados** del EPIC 01
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad, privacidad y compliance**
- ✅ **10 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Casos de uso de otros EPICs

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | **Fuente de requisitos**: este diagrama los visualiza |
| `01_Requirements_Specification.md` (UMA-01) | **Integración**: modelo de equino identificado |
| `01_Requirements_Specification.md` (UMA-02) | **Integración**: modelo de equino NN |
| `01_Requirements_Specification.md` (UMA-03) | **Integración**: equino regularizado |
| `01_Requirements_Specification.md` (UMA-04) | **Integración**: identificadores verificados |
| `01_Requirements_Specification.md` (UMA-05) | **Integración bidireccional**: detección de duplicados |
| `01_Requirements_Specification.md` (UMA-11) | **Integración bidireccional**: gestión de genealogía |
| `01_EPIC_Domain_Model.md` | **Complementa**: modelo de dominio compartido |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades y VOs |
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

| Nivel | Descripción | Aplicación en UMA-06 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-06 |
| **Fish Level (Subfunction)** | Sub-función reutilizable | ✅ Casos de uso `<<include>>` |
| **Clam Level (Summary)** | Resumen de alto nivel | ✅ Casos de uso `<<extend>>` |
| **Cloud Level (Enterprise)** | Objetivo empresarial | ✅ Registro genealógico oficial |

### 2.3. Principios de Diseño del Diagrama

| # | Principio | Descripción |
|---|-----------|-------------|
| **UCD1** | **Actor-Centric** | Cada actor tiene un propósito claro |
| **UCD2** | **Goal-Oriented** | Cada caso de uso representa un objetivo |
| **UCD3** | **Minimal Coupling** | Casos de uso independientes cuando es posible |
| **UCD4** | **Maximal Cohesion** | Cada caso de uso hace una sola cosa |
| **UCD5** | **Boundary Clarity** | Límites del sistema bien definidos |
| **UCD6** | **Traceability** | Cada elemento es trazable a requisitos |
| **UCD7** | **Completeness** | Todosos los actores y casos de uso documentados |
| **UCD8** | **Consistency** | Notación UML estándar en todo el diagrama |
| **UCD9** | **Genealogy-Aware** | Gestión genealógica integrada |
| **UCD10** | **Certification-Aware** | Certificación con validez legal |
| **UCD11** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books |
| **UCD12** | **Graceful Fallback** | Fallback a validación manual |
| **UCD13** | **Bidirectional Integration** | Integración con UMA-05 y UMA-11 |
| **UCD14** | **DNA Verification** | Verificación opcional de parentesco |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Actor principal** | Coordinador | Rescatista | Coordinador/Veterinario/Propietario | Coordinador/Veterinario/Propietario | Revisor + ML Engineer + Ethics | **Coordinador + Veterinario + Propietario** |
| **Propósito** | Crear identidad | Crear identidad provisional | Regularizar identidad | Gestionar IDs | Detectar y resolver duplicados | **Registrar nacimiento con genealogía** |
| **Operación** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | **Create + Validate + Certify** |
| **Genealogía** | No | No | No | No | No | **Sí (core)** |
| **Certificación** | No | No | No | No | No | **Sí (certificado nacimiento)** |
| **DNA Verification** | No | No | No | No | No | **Sí (opcional)** |
| **Stud Book Integration** | No | No | Sí | Sí | Sí | **Sí (validación genealógica)** |
| **Sub-casos include** | 10 | 13 | 15 | 14 | 16 | **16** |
| **Sub-casos extend** | 2 | 1 | 4 | 4 | 5 | **5** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | Alta | Muy Alta | **Alta** |
| **Actores únicos** | 3 primarios | 3 primarios | 3 primarios | 3 primarios | 4 primarios | **3 primarios + Veterinario DNA** |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Coordinador de Santuario, Veterinario, Propietario | Inician el registro de nacimiento para lograr un objetivo |
| **Secundarios (Internos)** | KIZUSHI, SHUGO IAM, NOTIFY, UMA-05, UMA-11, HITO | Sistemas internos que asisten al caso de uso |
| **Secundarios (Externos)** | SENASA, Stud Books, Laboratorio DNA | Sistemas externos que validan o reciben notificaciones |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Coordinador de Santuario | Primario | Alta (diaria) | 🔴 Crítica |
| **ACT-02** | Veterinario | Primario | Media (semanal) | 🟠 Alta |
| **ACT-03** | Propietario | Primario | Baja (por nacimiento) | 🟡 Media |
| **ACT-04** | KIZUSHI | Secundario Interno | Alta (por registro) | 🔴 Crítica |
| **ACT-05** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-06** | NOTIFY | Secundario Interno | Media (por registro) | 🟠 Alta |
| **ACT-07** | UMA-05 | Secundario Interno | Alta (por registro) | 🔴 Crítica |
| **ACT-08** | UMA-11 | Secundario Interno | Alta (por registro) | 🔴 Crítica |
| **ACT-09** | HITO | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-10** | SENASA | Secundario Externo | Media (por registro) | 🔴 Crítica |
| **ACT-11** | Stud Books | Secundario Externo | Media (por registro) | 🔴 Crítica |
| **ACT-12** | Laboratorio DNA | Secundario Externo | Baja (opcional) | 🟡 Media |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC06_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

title Diagrama de Caso de Uso — UMA-06: Registrar Nacimiento (疾風)

left to right direction

' ============================================
' ACTORES PRIMARIOS
' ============================================
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario\nDNA" as Vet #1976D2
actor "Propietario" as Prop #1976D2

' ============================================
' ACTORES SECUNDARIOS INTERNOS
' ============================================
actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "UMA-05\n(Detección Duplicados)" as UMA05 #757575
actor "UMA-11\n(Gestión Genealogía)" as UMA11 #757575

' ============================================
' ACTORES SECUNDARIOS EXTERNOS
' ============================================
actor "SENASA\n(Regulador)" as SENASA #795548
actor "Stud Books\n(Registros Genealógicos)" as StudBooks #795548
actor "Laboratorio DNA\n(Certificación)" as DNALab #795548

' ============================================
' USUARIOS AUTORIZADOS (Generalización)
' ============================================
actor "Usuario Autorizado\n(uma:nacimiento:register)" as UserAuth1 #4CAF50
actor "Usuario Autorizado\n(uma:nacimiento:verify_dna)" as UserAuth2 #4CAF50
actor "Usuario Autorizado\n(uma:nacimiento:request_certificate)" as UserAuth3 #4CAF50

' ============================================
' SISTEMA UMA
' ============================================
package "Sistema HAYATE\n(UMA-06 Engine)" {
    usecase "UMA-06: Registrar\nNacimiento" as UC06 #4CAF50
    
    usecase "Registrar Información\nde Nacimiento" as UC06_1
    usecase "Vincular con Padres\nVerificados" as UC06_2
    usecase "Asignar Identificadores\nProvisionales" as UC06_3
    usecase "Validar Genealogía\ncon Stud Books" as UC06_4
    usecase "Verificar Parentesco\nmediante DNA" as UC06_5
    usecase "Emitir Certificado\nde Nacimiento" as UC06_6
    usecase "Notificar a Organismos\nRegulatorios" as UC06_7
    usecase "Detectar Duplicados\n(UMA-05)" as UC06_8
    usecase "Gestionar Genealogía\n(UMA-11)" as UC06_9
    usecase "Mantener Audit Trail\nInmutable" as UC06_10
    usecase "Emitir Eventos de\nDominio" as UC06_11
    usecase "Sellar con PQC + LTV" as UC06_12
    usecase "Notificar a\nStakeholders" as UC06_13
    usecase "Integrar con UCs\n(UMA-01/02/03/04)" as UC06_14
    usecase "Validar Compatibilidad\nde Razas" as UC06_15
    usecase "Registrar Fotos\ndel Potro" as UC06_16
}

' ============================================
' SUB-UCs EXTEND (OPCIONALES)
' ============================================
usecase "Fallback a Validación\nManual" as UC06_17
usecase "Certificado Temporal\n(si permanente falla)" as UC06_18
usecase "Notificación Diferida\na SENASA" as UC06_19
usecase "Verificación DNA\nOpcional" as UC06_20
usecase "Validación Genealógica\nPendiente" as UC06_21

' ============================================
' RELACIONES ACTOR -> UC PRINCIPAL
' ============================================
Coord --> UC06 : "Registra nacimiento\nVincula padres\nSolicita certificado"
Vet --> UC06 : "Verifica DNA\n(emite resultado)"
Prop --> UC06 : "Solicita certificado\nConsulta genealogía"

' ============================================
' GENERALIZACIÓN DE ACTORES PRIMARIOS
' ============================================
Coord -up-|> UserAuth1
Vet -up-|> UserAuth2
Prop -up-|> UserAuth3

UserAuth1 --> UC06
UserAuth2 --> UC06
UserAuth3 --> UC06

' ============================================
' RELACIONES UC PRINCIPAL -> SUB-UCs (INCLUDE)
' ============================================
UC06 ..> UC06_1 : <<include>>
UC06 ..> UC06_2 : <<include>>
UC06 ..> UC06_3 : <<include>>
UC06 ..> UC06_4 : <<include>>
UC06 ..> UC06_5 : <<include>>
UC06 ..> UC06_6 : <<include>>
UC06 ..> UC06_7 : <<include>>
UC06 ..> UC06_8 : <<include>>
UC06 ..> UC06_9 : <<include>>
UC06 ..> UC06_10 : <<include>>
UC06 ..> UC06_11 : <<include>>
UC06 ..> UC06_12 : <<include>>
UC06 ..> UC06_13 : <<include>>
UC06 ..> UC06_14 : <<include>>
UC06 ..> UC06_15 : <<include>>
UC06 ..> UC06_16 : <<include>>

' ============================================
' RELACIONES UC PRINCIPAL -> SUB-UCs (EXTEND)
' ============================================
UC06_17 .> UC06_4 : <<extend>>
UC06_18 .> UC06_6 : <<extend>>
UC06_19 .> UC06_7 : <<extend>>
UC06_20 .> UC06_5 : <<extend>>
UC06_21 .> UC06_4 : <<extend>>

' ============================================
' RELACIONES SUB-UCs -> ACTORES SECUNDARIOS
' ============================================
UC06_4 --> StudBooks : "Valida genealogía"
UC06_5 --> DNALab : "Verifica parentesco"
UC06_7 --> SENASA : "Notifica nacimiento"
UC06_7 --> StudBooks : "Notifica registro"
UC06_8 --> UMA05 : "Detecta duplicados"
UC06_9 --> UMA11 : "Registra genealogía"
UC06_10 --> KIZUSHI : "Audit trail"
UC06_12 --> KIZUSHI : "Sella con PQC"
UC06_13 --> NOTIFY : "Envía notificaciones"
UC06_14 --> HITO : "Valida actores"

note right of UC06
  **Caso de Uso Principal:**
  - ID: UMA-06
  - Prioridad: 🟠 Alta
  - Fase: MVP (Sprint 6-7)
  - Complejidad: Alta
  - Genealogía: Sí (core)
  - Certificación: Sí (legal)
  - DNA: Sí (opcional)
end note

note right of UC06_4
  **Validación Genealógica:**
  - Consulta stud books oficiales
  - Verifica pureza de raza
  - Valida líneas de sangre
  - Fallback a validación manual
end note

note right of UC06_5
  **Verificación DNA:**
  - Opcional pero recomendada
  - Confirma parentesco biológico
  - Realizada por veterinario
  - Laboratorio certificado
end note

note right of UC06_6
  **Certificado de Nacimiento:**
  - Validez legal
  - Firma PQC + LTV
  - Información genealógica completa
  - Almacenado en KIZUSHI WORM
end note

note bottom of UC06_17
  **Fallback Graceful:**
  Si stud book falla,
  usar validación manual
end note

note bottom of UC06_18
  **Certificado Temporal:**
  Si KIZUSHI falla,
  emitir certificado temporal
  con validez de 30 días
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC06_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas — UMA-06 (疾風)

package "Actores Primarios" {
    actor "Coordinador" as Coord
    actor "Veterinario" as Vet
    actor "Propietario" as Prop
}

package "Usuarios Autorizados (Generalización)" {
    actor "Usuario Autorizado\n(uma:nacimiento:*)" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC06.1: Registrar Información" as UC1
    usecase "UC06.2: Vincular con Padres" as UC2
    usecase "UC06.3: Asignar Identificadores" as UC3
    usecase "UC06.4: Validar Genealogía" as UC4
    usecase "UC06.5: Verificar DNA" as UC5
    usecase "UC06.6: Emitir Certificado" as UC6
    usecase "UC06.7: Notificar Organismos" as UC7
    usecase "UC06.8: Detectar Duplicados" as UC8
    usecase "UC06.9: Gestionar Genealogía" as UC9
    usecase "UC06.10: Mantener Audit Trail" as UC10
    usecase "UC06.11: Emitir Eventos" as UC11
    usecase "UC06.12: Sellar con PQC" as UC12
    usecase "UC06.13: Notificar Stakeholders" as UC13
    usecase "UC06.14: Integrar con UCs" as UC14
    usecase "UC06.15: Validar Compatibilidad Razas" as UC15
    usecase "UC06.16: Registrar Fotos" as UC16
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC06.17: Fallback Validación Manual" as UC17
    usecase "UC06.18: Certificado Temporal" as UC18
    usecase "UC06.19: Notificación Diferida" as UC19
    usecase "UC06.20: Verificación DNA Opcional" as UC20
    usecase "UC06.21: Validación Genealógica Pendiente" as UC21
}

UserAuth --> Coord : <<generalize>>
UserAuth --> Vet : <<generalize>>
UserAuth --> Prop : <<generalize>>

UC1 ..> UC06_Main : <<include>>
UC2 ..> UC06_Main : <<include>>
UC3 ..> UC06_Main : <<include>>
UC4 ..> UC06_Main : <<include>>
UC5 ..> UC06_Main : <<include>>
UC6 ..> UC06_Main : <<include>>
UC7 ..> UC06_Main : <<include>>
UC8 ..> UC06_Main : <<include>>
UC9 ..> UC06_Main : <<include>>
UC10 ..> UC06_Main : <<include>>
UC11 ..> UC06_Main : <<include>>
UC12 ..> UC06_Main : <<include>>
UC13 ..> UC06_Main : <<include>>
UC14 ..> UC06_Main : <<include>>
UC15 ..> UC06_Main : <<include>>
UC16 ..> UC06_Main : <<include>>

UC17 .> UC4 : <<extend>>
UC18 .> UC6 : <<extend>>
UC19 .> UC7 : <<extend>>
UC20 .> UC5 : <<extend>>
UC21 .> UC4 : <<extend>>

note right of UC4
  **Validación Genealógica:**
  Consulta stud books oficiales
  para verificar pureza de raza
end note

note right of UC5
  **Verificación DNA:**
  Opcional, realizada por
  veterinario con laboratorio
  certificado
end note

note right of UC6
  **Certificado Legal:**
  Validez legal con firma
  PQC + LTV, almacenado
  en KIZUSHI WORM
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
| **Descripción** | Responsable del registro de nacimientos en el santuario, vincula potros con padres verificados y solicita certificados |
| **Objetivo Principal** | Registrar nacimientos con información genealógica completa y válida |
| **Frecuencia de Uso** | Alta (diaria durante temporada de nacimientos) |
| **Nivel de Autoridad** | Alto: puede registrar nacimientos, vincular padres, solicitar certificados |
| **Autenticación** | OAuth 2.0 + MFA |
| **Permisos Requeridos** | `uma:nacimiento:register`, `uma:nacimiento:read`, `uma:nacimiento:request_certificate` |
| **Dispositivos** | Web (desktop/tablet) |
| **Conectividad** | Online |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Validación de stud books, compatibilidad de razas, emisión de certificados |
| **Relación con UC** | Actor principal en 70% de los registros |

**Escenario Típico:**
> "María, coordinadora del Refugio Los Aromos, registra el nacimiento de un potro Criollo. Selecciona la madre 'Esperanza' y el padre 'Relámpago' de la lista de equinos activos. El sistema valida que ambos tienen identificadores verificados y que las razas son compatibles. María ingresa la fecha, lugar, sexo y color del potro. El sistema asigna UELN provisional y código de caso, valida genealogía con stud books, detecta duplicados con UMA-05, registra genealogía en UMA-11, emite certificado con validez legal y notifica a SENASA y stud books."

---

#### **ACT-02: Veterinario DNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Profesional que realiza verificación DNA opcional para confirmar parentesco biológico |
| **Objetivo Principal** | Verificar parentesco mediante análisis DNA |
| **Frecuencia de Uso** | Media (semanal, según necesidad) |
| **Nivel de Autoridad** | Medio: puede registrar resultados DNA |
| **Autenticación** | OAuth 2.0 + MFA + KYC |
| **Permisos Requeridos** | `uma:nacimiento:verify_dna`, `uma:nacimiento:read` |
| **Dispositivos** | Web (desktop) + Mobile (en campo) |
| **Conectividad** | Online |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Alta |
| **Pain Points** | Coordinación con laboratorios DNA, tiempos de procesamiento |
| **Relación con UC** | Actor principal en 30% de los registros (verificación DNA opcional) |

**Escenario Típico:**
> "Carlos, veterinario certificado, toma muestras de DNA del potro recién nacido y de sus padres. Envía las muestras al laboratorio DNA certificado. Cuando recibe los resultados, los carga en el sistema. El sistema valida los resultados y actualiza el registro de nacimiento con verificación DNA confirmada. Si los resultados son inconsistentes, el sistema alerta al coordinador."

---

#### **ACT-03: Propietario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Dueño legal del equino que solicita certificado de nacimiento y consulta genealogía |
| **Objetivo Principal** | Obtener certificado de nacimiento con validez legal |
| **Frecuencia de Uso** | Baja (por nacimiento) |
| **Nivel de Autoridad** | Bajo: puede solicitar certificados y consultar información |
| **Autenticación** | OAuth 2.0 + MFA |
| **Permisos Requeridos** | `uma:nacimiento:request_certificate`, `uma:nacimiento:read` |
| **Dispositivos** | Web (desktop/mobile) |
| **Conectividad** | Online |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Obtener certificado con validez legal, consultar genealogía |
| **Relación con UC** | Actor principal en solicitud de certificados |

**Escenario Típico:**
> "Juan, propietario de 'Esperanza', recibe notificación del nacimiento de un potro. Solicita el certificado de nacimiento a través del portal. El sistema genera el certificado con validez legal, firmado con PQC + LTV, y lo pone a disposición para descarga. Juan también puede consultar la genealogía completa del potro."

---

### 5.2. Actores Secundarios Internos

#### **ACT-04: KIZUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage |
| **Interacción con UC06** | Sellar eventos de registro, mantener audit trail, almacenar certificados |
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
| **Interacción con UC06** | Validar autenticación y permisos de registro |
| **Protocolo** | OIDC + SCIM 2.0 + GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-06: NOTIFY**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Notificaciones multi-canal a stakeholders |
| **Interacción con UC06** | Notificar registro, certificado emitido, validaciones |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.5% delivery rate |
| **Fallback** | Best effort, retry con backoff |
| **Criticalidad** | 🟠 Alta para notificaciones |

---

#### **ACT-07: UMA-05**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema UC) |
| **Responsabilidad** | Detección de duplicados en nacimientos |
| **Interacción con UC06** | Detectar duplicados antes de registrar nacimiento |
| **Protocolo** | Event-driven + REST |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Sin detección (degradación graceful) |
| **Criticalidad** | 🔴 Integración crítica |

---

#### **ACT-08: UMA-11**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema UC) |
| **Responsabilidad** | Gestión de genealogía |
| **Interacción con UC06** | Registrar relación genealógica padre-madre-hijo |
| **Protocolo** | Event-driven + REST |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Sin genealogía (degradación graceful) |
| **Criticalidad** | 🔴 Integración crítica |

---

#### **ACT-09: HITO**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Validación de actores (padres, veterinario) |
| **Interacción con UC06** | Validar que padres están activos y tienen identificadores verificados |
| **Protocolo** | REST + GraphQL |
| **SLA** | 99.9% disponibilidad, < 100ms latency |
| **Fallback** | Cache local de actores validados |
| **Criticalidad** | 🟠 Alta |

---

### 5.3. Actores Secundarios Externos

#### **ACT-10: SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Notificación oficial de nacimientos |
| **Interacción con UC06** | Recibir notificación de nacimiento |
| **Protocolo** | REST API |
| **SLA** | 99.5% (externo, no controlado) |
| **Fallback** | Notificación diferida con job |
| **Criticalidad** | 🔴 Crítica para compliance |

---

#### **ACT-11: Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación genealógica oficial |
| **Interacción con UC06** | Validar pureza de raza y líneas de sangre |
| **Protocolo** | REST API |
| **SLA** | 99% (externo, no controlado) |
| **Fallback** | Validación manual con ticket |
| **Criticalidad** | 🔴 Crítica para genealogía |

---

#### **ACT-12: Laboratorio DNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Verificación de parentesco mediante DNA |
| **Interacción con UC06** | Recibir muestras, retornar resultados |
| **Protocolo** | REST API + File upload |
| **SLA** | 95% (externo, no controlado) |
| **Fallback** | Registro sin verificación DNA |
| **Criticalidad** | 🟡 Media (opcional) |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-06

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-06 |
| **Nombre** | Registrar Nacimiento |
| **Actor Principal** | Coordinador de Santuario (registro) + Veterinario (DNA) + Propietario (certificado) |
| **Actores Secundarios** | KIZUSHI, SHUGO IAM, HITO, NOTIFY, UMA-05, UMA-11, SENASA, Stud Books, Laboratorio DNA |
| **Descripción** | Permite registrar el nacimiento de un equino con información genealógica completa, vincularlo con padres verificados, validar genealogía con stud books, opcionalmente verificar parentesco mediante DNA, emitir certificado con validez legal, y notificar a organismos regulatorios |
| **Precondiciones** | Padres registrados y activos con identificadores verificados, stud books accesibles, KIZUSHI disponible, UMA-05 y UMA-11 operativos |
| **Postcondiciones (Éxito)** | Nacimiento registrado, genealogía validada, certificado emitido, organismos notificados, audit trail completo, eventos emitidos y sellados |
| **Postcondiciones (Fallo)** | Ningún dato modificado, error específico retornado, intento logueado |
| **Flujo Principal** | 42 pasos (ver `01_Requirements_Specification.md` sección 5) |
| **Flujos Alternativos** | 5 (fallback validación manual, certificado temporal, notificación diferida, verificación DNA opcional, validación pendiente) |
| **Flujos de Excepción** | 8 (padre/madre no encontrado, stud book no disponible, SENASA no disponible, KIZUSHI no disponible, UMA-05 detecta duplicado, DNA falla, incompatibilidad de razas, certificado temporal) |
| **Frecuencia** | Media (según temporada de nacimientos) |
| **Complejidad** | Alta (genealogía + validación + certificación + DNA) |
| **Prioridad MVP** | 🟠 Alta |
| **Fase** | Fase 1: Fundación (Sprint 6-7) |
| **Estimación** | 360 Story Points, 8 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC06.1: Registrar Información de Nacimiento**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Registrar información básica del nacimiento (fecha, lugar, sexo, raza, color, características) |
| **Entrada** | Datos del nacimiento |
| **Salida** | Registro de nacimiento creado |
| **Errores** | Validación de fecha, formato inválido |
| **SLA** | < 500ms |

---

#### **UC06.2: Vincular con Padres Verificados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO |
| **Descripción** | Vincular potro con madre y padre verificados, validando que estén activos y tengan identificadores |
| **Entrada** | IDs de madre y padre |
| **Salida** | Relación genealógica establecida |
| **Errores** | Padre/madre no encontrado, no activo, sin identificadores |
| **SLA** | < 300ms |

---

#### **UC06.3: Asignar Identificadores Provisionales**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Asignar UELN provisional y código de caso únicos |
| **Entrada** | Datos del nacimiento |
| **Salida** | UELN provisional y código de caso asignados |
| **Errores** | Conflicto de unicidad |
| **SLA** | < 100ms |

---

#### **UC06.4: Validar Genealogía con Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Stud Books |
| **Descripción** | Validar pureza de raza y líneas de sangre con stud books oficiales |
| **Entrada** | Información genealógica |
| **Salida** | Validación de stud book |
| **Errores** | Stud book no disponible, validación fallida |
| **SLA** | < 2000ms |

---

#### **UC06.5: Verificar Parentesco mediante DNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio si se solicita) |
| **Actor Secundario** | Laboratorio DNA, Veterinario |
| **Descripción** | Verificar parentesco biológico mediante análisis DNA |
| **Entrada** | Muestras de DNA |
| **Salida** | Resultado de verificación DNA |
| **Errores** | Laboratorio no disponible, resultado inconsistente |
| **SLA** | Variable (días/semanas) |

---

#### **UC06.6: Emitir Certificado de Nacimiento**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Emitir certificado de nacimiento con validez legal, firmado con PQC + LTV |
| **Entrada** | Datos del nacimiento y genealogía |
| **Salida** | Certificado emitido y almacenado en WORM |
| **Errores** | KIZUSHI no disponible |
| **SLA** | < 1000ms |

---

#### **UC06.7: Notificar a Organismos Regulatorios**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SENASA, Stud Books |
| **Descripción** | Notificar nacimiento a SENASA y stud books oficiales |
| **Entrada** | Datos del nacimiento |
| **Salida** | Notificaciones enviadas |
| **Errores** | SENASA/stud book no disponible |
| **SLA** | < 2000ms |

---

#### **UC06.8: Detectar Duplicados (UMA-05)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-05 |
| **Descripción** | Detectar duplicados en nacimientos mediante integración con UMA-05 |
| **Entrada** | Datos del nacimiento |
| **Salida** | Resultado de detección |
| **Errores** | UMA-05 no disponible, duplicado detectado |
| **SLA** | < 1000ms |

---

#### **UC06.9: Gestionar Genealogía (UMA-11)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-11 |
| **Descripción** | Registrar relación genealógica padre-madre-hijo en UMA-11 |
| **Entrada** | Datos genealógicos |
| **Salida** | Genealogía registrada |
| **Errores** | UMA-11 no disponible |
| **SLA** | < 500ms |

---

#### **UC06.10: Mantener Audit Trail Inmutable**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Mantener audit trail inmutable de todas las operaciones de registro |
| **Entrada** | Eventos de registro |
| **Salida** | Audit trail completo en KIZUSHI WORM |
| **Errores** | KIZUSHI no disponible |
| **SLA** | < 500ms |

---

#### **UC06.11: Emitir Eventos de Dominio**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emitir eventos de dominio (NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado) |
| **Entrada** | Resultados de registro |
| **Salida** | Eventos publicados en Kafka |
| **Errores** | Kafka no disponible |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC06.12: Sellar con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Sellar eventos con firma PQC (Ed25519 + ML-DSA-65) + LTV Archive |
| **Entrada** | Eventos de dominio |
| **Salida** | Eventos sellados con ltv_archive_ref |
| **Errores** | KIZUSHI no disponible |
| **SLA** | < 500ms |

---

#### **UC06.13: Notificar a Stakeholders**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY |
| **Descripción** | Notificar a stakeholders (propietario, coordinador, veterinario) |
| **Entrada** | Eventos de registro |
| **Salida** | Notificaciones enviadas |
| **Errores** | NOTIFY no disponible |
| **SLA** | < 500ms (asíncrono) |

---

#### **UC06.14: Integrar con UCs (UMA-01/02/03/04)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-01/02/03/04 |
| **Descripción** | Integración bidireccional con otros UCs para validación de padres |
| **Entrada** | IDs de padres |
| **Salida** | Validación de padres |
| **Errores** | UCs no disponibles |
| **SLA** | < 500ms |

---

#### **UC06.15: Validar Compatibilidad de Razas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar que las razas de madre y padre son compatibles para cruza |
| **Entrada** | Razas de madre y padre |
| **Salida** | Validación de compatibilidad |
| **Errores** | Razas incompatibles |
| **SLA** | < 100ms |

---

#### **UC06.16: Registrar Fotos del Potro**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio si se solicitan) |
| **Actor Secundario** | S3 |
| **Descripción** | Registrar fotos del potro recién nacido |
| **Entrada** | Fotos del potro |
| **Salida** | Fotos almacenadas en S3 |
| **Errores** | S3 no disponible |
| **SLA** | < 2000ms |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC06.17: Fallback a Validación Manual**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | — (interno) |
| **Condición de Extensión** | Si stud book no está disponible |
| **Descripción** | Usar validación manual cuando stud book falla |
| **Entrada** | Información genealógica |
| **Salida** | Ticket de validación manual creado |
| **Errores** | Validación manual falla |
| **SLA** | < 100ms |

---

#### **UC06.18: Certificado Temporal**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | KIZUSHI |
| **Condición de Extensión** | Si emisión de certificado permanente falla |
| **Descripción** | Emitir certificado temporal con validez de 30 días |
| **Entrada** | Datos del nacimiento |
| **Salida** | Certificado temporal emitido |
| **Errores** | KIZUSHI no disponible |
| **SLA** | < 500ms |

---

#### **UC06.19: Notificación Diferida a SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | SENASA |
| **Condición de Extensión** | Si SENASA API no está disponible |
| **Descripción** | Crear job para reintentar notificación a SENASA |
| **Entrada** | Datos del nacimiento |
| **Salida** | Job de notificación diferida creado |
| **Errores** | Job scheduler no disponible |
| **SLA** | < 100ms |

---

#### **UC06.20: Verificación DNA Opcional**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Veterinario, Laboratorio DNA |
| **Condición de Extensión** | Si se solicita verificación DNA |
| **Descripción** | Verificación DNA opcional para confirmar parentesco |
| **Entrada** | Muestras de DNA |
| **Salida** | Resultado de verificación DNA |
| **Errores** | Laboratorio no disponible |
| **SLA** | Variable (días/semanas) |

---

#### **UC06.21: Validación Genealógica Pendiente**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Stud Books |
| **Condición de Extensión** | Si stud book no valida automáticamente |
| **Descripción** | Marcar validación genealógica como pendiente |
| **Entrada** | Información genealógica |
| **Salida** | Registro marcado como pendiente |
| **Errores** | Stud book no responde |
| **SLA** | < 100ms |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC06 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC06 incluye UC06.1 a UC06.16 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC06.17 a UC06.21 extienden UC06 o sub-UCs |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | Coordinador, Veterinario, Propietario generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC06 (Principal)** | UC06.1 a UC06.16 | UC06.17, UC06.18, UC06.19, UC06.20, UC06.21 | — |
| **UC06.1 (Registrar Información)** | — | — | — |
| **UC06.2 (Vincular con Padres)** | — | — | — |
| **UC06.3 (Asignar Identificadores)** | — | — | — |
| **UC06.4 (Validar Genealogía)** | — | UC06.17, UC06.21 | — |
| **UC06.5 (Verificar DNA)** | — | UC06.20 | — |
| **UC06.6 (Emitir Certificado)** | — | UC06.18 | — |
| **UC06.7 (Notificar Organismos)** | — | UC06.19 | — |
| **UC06.8 (Detectar Duplicados)** | — | — | — |
| **UC06.9 (Gestionar Genealogía)** | — | — | — |
| **UC06.10 (Audit Trail)** | — | — | — |
| **UC06.11 (Emitir Eventos)** | — | — | — |
| **UC06.12 (Sellar con PQC)** | — | — | — |
| **UC06.13 (Notificar Stakeholders)** | — | — | — |
| **UC06.14 (Integrar con UCs)** | — | — | — |
| **UC06.15 (Validar Compatibilidad)** | — | — | — |
| **UC06.16 (Registrar Fotos)** | — | — | — |
| **UC06.17 (Fallback Manual)** | — | UC06 | — |
| **UC06.18 (Certificado Temporal)** | — | UC06.6 | — |
| **UC06.19 (Notificación Diferida)** | — | UC06.7 | — |
| **UC06.20 (DNA Opcional)** | — | UC06.5 | — |
| **UC06.21 (Validación Pendiente)** | — | UC06.4 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC06_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones — UMA-06 (疾風)

rectangle "UC06: Registrar Nacimiento" as UC06

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC06.1: Registrar Información" as UC1
    rectangle "UC06.2: Vincular con Padres" as UC2
    rectangle "UC06.3: Asignar Identificadores" as UC3
    rectangle "UC06.4: Validar Genealogía" as UC4
    rectangle "UC06.5: Verificar DNA" as UC5
    rectangle "UC06.6: Emitir Certificado" as UC6
    rectangle "UC06.7: Notificar Organismos" as UC7
    rectangle "UC06.8: Detectar Duplicados" as UC8
    rectangle "UC06.9: Gestionar Genealogía" as UC9
    rectangle "UC06.10: Audit Trail" as UC10
    rectangle "UC06.11: Emitir Eventos" as UC11
    rectangle "UC06.12: Sellar con PQC" as UC12
    rectangle "UC06.13: Notificar Stakeholders" as UC13
    rectangle "UC06.14: Integrar con UCs" as UC14
    rectangle "UC06.15: Validar Compatibilidad" as UC15
    rectangle "UC06.16: Registrar Fotos" as UC16
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC06.17: Fallback Manual" as UC17
    rectangle "UC06.18: Certificado Temporal" as UC18
    rectangle "UC06.19: Notificación Diferida" as UC19
    rectangle "UC06.20: DNA Opcional" as UC20
    rectangle "UC06.21: Validación Pendiente" as UC21
}

UC06 ..> UC1 : <<include>>
UC06 ..> UC2 : <<include>>
UC06 ..> UC3 : <<include>>
UC06 ..> UC4 : <<include>>
UC06 ..> UC5 : <<include>>
UC06 ..> UC6 : <<include>>
UC06 ..> UC7 : <<include>>
UC06 ..> UC8 : <<include>>
UC06 ..> UC9 : <<include>>
UC06 ..> UC10 : <<include>>
UC06 ..> UC11 : <<include>>
UC06 ..> UC12 : <<include>>
UC06 ..> UC13 : <<include>>
UC06 ..> UC14 : <<include>>
UC06 ..> UC15 : <<include>>
UC06 ..> UC16 : <<include>>

UC17 .> UC4 : <<extend>>
UC18 .> UC6 : <<extend>>
UC19 .> UC7 : <<extend>>
UC20 .> UC5 : <<extend>>
UC21 .> UC4 : <<extend>>

note right of Include
  **16 sub-casos obligatorios:**
  Registro + Vinculación +
  Identificadores + Genealogía +
  DNA + Certificado + Notificaciones +
  Audit Trail + Eventos + Sellado
end note

note right of Extend
  **5 sub-casos opcionales:**
  Fallbacks + Certificado temporal +
  Notificación diferida + DNA opcional +
  Validación pendiente
end note

note bottom of UC17
  **Fallback Graceful:**
  Si stud book falla,
  usar validación manual
end note

note bottom of UC18
  **Certificado Temporal:**
  Si KIZUSHI falla,
  emitir certificado temporal
  con validez de 30 días
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC06 | UC06.1 | UC06.2 | UC06.3 | UC06.4 | UC06.5 | UC06.6 | UC06.7 | UC06.8 | UC06.9 | UC06.10 | UC06.11 | UC06.12 | UC06.13 | UC06.14 | UC06.15 | UC06.16 | UC06.17 | UC06.18 | UC06.19 | UC06.20 | UC06.21 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Coordinador** | ✅ I | ✅ I | ✅ I | ✅ I | ✅ I | — | ✅ I | — | — | — | — | — | — | — | — | ✅ I | ✅ I | — | — | — | — | — |
| **Veterinario** | ✅ I | — | — | — | — | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ I | — |
| **Propietario** | ✅ I | — | — | — | — | — | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **KIZUSHI** | — | — | — | — | — | — | ✅ S | — | — | — | ✅ S | — | ✅ S | — | — | — | — | — | ✅ S | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — |
| **UMA-05** | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-11** | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — |
| **SENASA** | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — |
| **Stud Books** | — | — | — | — | ✅ S | — | — | ✅ S | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | ✅ S |
| **Laboratorio DNA** | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 3 (Coordinador, Veterinario, Propietario) |
| **Actores Secundarios Internos** | 6 (KIZUSHI, SHUGO, HITO, NOTIFY, UMA-05, UMA-11) |
| **Actores Secundarios Externos** | 3 (SENASA, Stud Books, Laboratorio DNA) |
| **Total de Actores** | 12 |
| **Casos de Uso Include** | 16 |
| **Casos de Uso Extend** | 5 |
| **Total de Casos de Uso** | 22 (1 principal + 16 include + 5 extend) |
| **Complejidad de Interacción** | Alta (12 actores × 22 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Registro Completo con Validación de Stud Book)

**Actor:** Coordinador de Santuario  
**Contexto:** Nacimiento de potro Criollo con padres verificados

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador inicia registro de nacimiento | Formulario abierto |
| 2 | Coordinador ingresa fecha, lugar, sexo, raza, color | Datos validados |
| 3 | Coordinador selecciona madre 'Esperanza' de lista | Madre validada (activa, con identificadores) |
| 4 | Coordinador selecciona padre 'Relámpago' de lista | Padre validado (activo, con identificadores) |
| 5 | Sistema valida compatibilidad de razas | Compatibilidad confirmada |
| 6 | Sistema integra con UMA-05 para detectar duplicados | Sin duplicados detectados |
| 7 | Sistema asigna UELN provisional 'ARG-2026-000123' | UELN único asignado |
| 8 | Sistema asigna código de caso 'NAC-2026-000456' | Código único asignado |
| 9 | Sistema crea registro de nacimiento en BD | Registro creado |
| 10 | Sistema integra con UMA-11 para registrar genealogía | Genealogía registrada |
| 11 | Sistema valida genealogía con stud book | Validación exitosa |
| 12 | Sistema emite certificado de nacimiento | Certificado emitido |
| 13 | Sistema sella certificado con PQC + LTV en KIZUSHI | Certificado sellado |
| 14 | Sistema emite eventos de dominio | Eventos emitidos |
| 15 | Sistema notifica a SENASA | Notificación enviada |
| 16 | Sistema notifica a stud book | Notificación enviada |
| 17 | Sistema notifica al propietario | Notificación enviada |
| 18 | Sistema notifica al coordinador | Notificación enviada |
| 19 | Sistema retorna HTTP 201 Created con certificado | Respuesta enviada |

**Resultado:** Nacimiento registrado exitosamente con genealogía validada, certificado emitido y notificaciones enviadas.

---

### 9.2. Escenario 2: Registro con Verificación DNA

**Actor:** Coordinador + Veterinario  
**Contexto:** Nacimiento con verificación DNA opcional

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-11 | (Mismos que escenario 1) | — |
| 12 | Veterinario toma muestras de DNA | Muestras tomadas |
| 13 | Veterinario envía muestras a laboratorio | Muestras enviadas |
| 14 | Laboratorio procesa muestras (días/semanas) | Proceso en curso |
| 15 | Laboratorio retorna resultados | Resultados recibidos |
| 16 | Veterinario carga resultados en sistema | Resultados cargados |
| 17 | Sistema valida resultados | Validación exitosa |
| 18 | Sistema actualiza registro con verificación DNA | Registro actualizado |
| 19-28 | (Continúa con escenario 1 desde paso 12) | — |

**Resultado:** Nacimiento registrado con verificación DNA confirmada.

---

### 9.3. Escenario 3: Fallback a Validación Manual cuando Stud Book Falla

**Actor:** Coordinador  
**Contexto:** Stud book API no disponible

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-10 | (Mismos que escenario 1) | — |
| 11 | Sistema intenta validar con stud book | Stud book no responde |
| 12 | Circuit breaker de stud book se abre | Fallback activado |
| 13 | Sistema marca validación como "pendiente manual" | Registro marcado |
| 14 | Sistema crea ticket de validación manual | Ticket creado |
| 15 | Sistema notifica al coordinador | Notificación enviada |
| 16-26 | (Continúa con escenario 1 desde paso 12) | — |

**Resultado:** Nacimiento registrado con validación genealógica pendiente de validación manual.

---

### 9.4. Escenario 4: Certificado Temporal cuando KIZUSHI Falla

**Actor:** Coordinador  
**Contexto:** KIZUSHI no disponible para sellado permanente

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-13 | (Mismos que escenario 1) | — |
| 14 | Sistema intenta emitir certificado permanente | KIZUSHI no responde |
| 15 | Sistema activa fallback a certificado temporal | Fallback activado |
| 16 | Sistema emite certificado temporal con validez 30 días | Certificado temporal emitido |
| 17 | Sistema crea job para reintentar emisión permanente | Job creado |
| 18 | Sistema bufferiza evento para sellado posterior | Evento bufferizado |
| 19-26 | (Continúa con escenario 1 desde paso 14) | — |

**Resultado:** Nacimiento registrado con certificado temporal de 30 días, job de reintento creado.

---

### 9.5. Escenario 5: Bloqueo por Duplicado Detectado

**Actor:** Coordinador  
**Contexto:** UMA-05 detecta duplicado

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-5 | (Mismos que escenario 1) | — |
| 6 | Sistema integra con UMA-05 para detectar duplicados | UMA-05 analiza |
| 7 | UMA-05 detecta duplicado exacto | Duplicado detectado |
| 8 | Sistema bloquea registro | Registro bloqueado |
| 9 | Sistema retorna HTTP 409 Conflict | Respuesta enviada |
| 10 | Sistema notifica al coordinador | Notificación enviada |
| 11 | Sistema loguea en audit trail | Log creado |

**Resultado:** Registro bloqueado por duplicado detectado, coordinador notificado.

---

### 9.6. Escenario 6: Incompatibilidad de Razas

**Actor:** Coordinador  
**Contexto:** Madre y padre de razas incompatibles

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-3 | (Mismos que escenario 1) | — |
| 4 | Coordinador selecciona padre de raza incompatible | Padre seleccionado |
| 5 | Sistema valida compatibilidad de razas | Incompatibilidad detectada |
| 6 | Sistema retorna HTTP 400 Bad Request | Respuesta enviada |
| 7 | Sistema muestra mensaje "Razas incompatibles para cruza" | Mensaje mostrado |
| 8 | Sistema loguea intento en audit trail | Log creado |

**Resultado:** Registro bloqueado por incompatibilidad de razas.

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

UC01 --> UC06 : "Provee padres\npara nacimiento"
UC02 --> UC06 : "Provee padres NN\npara nacimiento"
UC03 --> UC06 : "Regulariza padres\npara nacimiento"
UC04 --> UC06 : "Provee identificadores\nverificados de padres"
UC05 --> UC06 : "Detecta duplicados\nen nacimientos"
UC06 --> UC11 : "Registra genealogía"
UC06 --> UC17 : "Habilita Pasaporte\nde Vida"
UC06 --> UC18 : "Habilita transiciones\nde estado vital"

note right of UC06
  **Punto de Entrada Genealógico:**
  UC06 es el punto de entrada
  genealógico del ecosistema
  Integra con UCs anteriores
  para validar padres
  Integra con UCs posteriores
  para habilitar funcionalidades
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-01** | Predecesor | Provee modelo de equino identificado (padres) |
| **UMA-02** | Predecesor | Provee modelo de equino NN (padres) |
| **UMA-03** | Predecesor | Regulariza identidad de padres |
| **UMA-04** | Predecesor | Provee identificadores verificados de padres |
| **UMA-05** | Bidireccional | UC06 solicita detección de duplicados; UC05 bloquea si duplicado |
| **UMA-06** | — | Este caso de uso |
| **UMA-07** | Relacionado | Importación masiva de nacimientos legacy |
| **UMA-08** | Consecuente | Actualización de reseña gráfica post-registro |
| **UMA-09** | Consecuente | Gestión de nombres y alias post-registro |
| **UMA-10** | Consecuente | Actualización de atributos post-registro |
| **UMA-11** | Consecuente | Gestión de genealogía (relaciones padre-madre-hijo) |
| **UMA-12** | Consecuente | Gestión de multimedia post-registro |
| **UMA-13** | Consecuente | Documentos de propiedad post-registro |
| **UMA-14** | Consecuente | Búsqueda de equinos por genealogía |
| **UMA-15** | Consecuente | Consulta de perfil integral con genealogía |
| **UMA-16** | Consecuente | Visibilidad y privacidad post-registro |
| **UMA-17** | Consecuente | Pasaporte de Vida requiere registro de nacimiento |
| **UMA-18** | Consecuente | Transiciones de estado vital post-registro |
| **UMA-19** | Consecuente | Archivado y restauración post-registro |
| **UMA-20** | Relacionado | Legal Hold puede bloquear registro |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-004: Registro de nacimientos con genealogía |
| **Stakeholder need** | SN-006: Sistema debe registrar nacimientos con validación genealógica |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino con integridad |
| **Business Rules** | BR-UMA-101 a BR-UMA-153 |
| **UC ID** | UMA-06 (en `04_Master_UC_Registry.md`) |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/nacimientos/registrar`, etc. (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `NacimientoRegistrado`, `CertificadoEmitido`, `GenealogiaValidada`, `DNAVerificado` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Nacimiento`, `CertificadoNacimiento`, `ValidacionGenealogica`, `VerificacionDNA`, `Genealogia` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-06-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR |
| **ADRs** | ADR-UMA-06-001 a ADR-UMA-06-010 |
| **Riesgos** | RISK-TECH-006, RISK-SEC-006, RISK-REG-003 |

### 11.3. Matriz de Trazabilidad

| Actor | UC06 | UC06.1 | UC06.2 | UC06.3 | UC06.4 | UC06.5 | UC06.6 | UC06.7 | UC06.8 | UC06.9 | UC06.10 | UC06.11 | UC06.12 | UC06.13 | UC06.14 | UC06.15 | UC06.16 |
|-------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Coordinador** | I | I | I | I | I | — | I | — | — | — | — | — | — | — | — | I | I |
| **Veterinario** | I | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — |
| **Propietario** | I | — | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — |
| **KIZUSHI** | — | — | — | — | — | — | S | — | — | — | S | — | S | — | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | S | — | — | — | — | — | — | — | — | — | — | — | S | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — |
| **UMA-05** | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — |
| **UMA-11** | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — |
| **SENASA** | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — |
| **Stud Books** | — | — | — | — | S | — | — | S | — | — | — | — | — | — | — | — | — |
| **Laboratorio DNA** | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — |

---

## 12. Consideraciones de Seguridad, Privacidad y Compliance

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **Coordinador** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Veterinario** | OAuth 2.0 + MFA + KYC | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Propietario** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **HITO** | mTLS + JWT | Internal | Internal logs |
| **NOTIFY** | mTLS + JWT | Internal | Internal logs |
| **UMA-05** | mTLS + JWT | Internal | Internal logs |
| **UMA-11** | mTLS + JWT | Internal | Internal logs |
| **SENASA** | API Key + OAuth 2.0 + mTLS | API scope | External logs |
| **Stud Books** | API Key + mTLS | API scope | External logs |
| **Laboratorio DNA** | API Key + OAuth 2.0 | API scope | External logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **Coordinador** | Datos de nacimiento, padres, potro | 🟠 Restringido | ✅ Sí |
| **Veterinario** | Datos DNA, muestras | 🔴 Crítico | ✅ Sí (explícito) |
| **Propietario** | Certificado, genealogía | 🟡 Confidencial | ✅ Sí |
| **KIZUSHI** | Audit trail, eventos sellados | 🔴 Crítico | ✅ Sí |
| **SHUGO IAM** | Actor metadata | 🟡 Confidencial | ✅ Sí |
| **HITO** | Actor metadata | 🟡 Confidencial | ✅ Sí |
| **NOTIFY** | Email, teléfono | 🟡 Confidencial | ✅ Sí |
| **UMA-05** | Datos de nacimiento | 🟠 Restringido | ✅ Sí |
| **UMA-11** | Datos genealógicos | 🟠 Restringido | ✅ Sí |
| **SENASA** | Datos de nacimiento | 🟠 Restringido | ✅ Sí |
| **Stud Books** | Datos genealógicos | 🟢 Público | ✅ Sí |
| **Laboratorio DNA** | Muestras DNA, resultados | 🔴 Crítico | ✅ Sí (explícito) |

### 12.3. Compliance Regulatorio

| Regulación | Requisito | Implementación en UC06 | Verificación |
|------------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en UC06.3 | Unit test |
| **UELN Standard** | Formato de UELN | Validación en UC06.3 | Unit test |
| **SENASA Res. 211/2019** | Notificación de nacimientos | UC06.7 + UC06.19 | Integration test |
| **Stud Book Standards** | Validación genealógica | UC06.4 + UC06.17 + UC06.21 | Integration test |
| **GDPR Art. 9** | Datos sensibles (DNA) | Cifrado + consentimiento explícito | Privacy audit |
| **GDPR Art. 25** | Privacy by design | ZKP, encryption, audit trail | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Registro de nacimientos | UC06 completo | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **DNA Testing Regulations** | Certificación de laboratorios | Validación de certificaciones | Legal audit |

### 12.4. Controles de Seguridad Específicos

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Autenticación** | OAuth 2.0 + MFA + KYC (veterinario) | UC06 (general) |
| **Autorización** | RBAC + ABAC + ReBAC | UC06.1, UC06.2, UC06.6 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | UC06.5, UC06.16 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | UC06.6, UC06.12 |
| **Hash de integridad** | SHA-512 | UC06.6 |
| **Audit trail** | KIZUSHI WORM | UC06.10 |
| **Privacy by design** | ZKP para datos DNA | UC06.5 |
| **Rate limiting** | 50 registros/hora por tenant | UC06.1 |
| **Input validation** | JSON Schema + custom | UC06.1, UC06.2 |
| **Output sanitization** | PII masking | UC06.6, UC06.13 |
| **Secret management** | KMS + HSM | UC06.12 |
| **Mass assignment prevention** | DTOs estrictos | UC06.1 |
| **BOLA prevention** | RLS + tenant validation | UC06.1, UC06.2 |
| **Certificate pinning** | Certificados de stud books | UC06.4 |
| **DNA results protection** | Cifrado + access control | UC06.5 |
| **Photo encryption** | Cifrado en reposo | UC06.16 |
| **Consent tracking** | Granular + versionado | UC06 (general) |
| **Circuit breakers** | Resilience4j | UC06.4, UC06.7 |
| **Fallback graceful** | Validación manual, notificación diferida | UC06.17, UC06.19 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-UC06-001: UELN Provisional con Formato Estándar

- **Estado**: ✅ Accepted
- **Contexto:** Los nacimientos requieren un identificador único antes de que el stud book asigne UELN definitivo.
- **Decisión**: Modelar UELN provisional con formato estándar (PAÍS-AÑO-SECUENCIA) que se convierte en definitivo tras validación de stud book.
- **Consecuencias**:
  - ✅ Identificación única desde el nacimiento
  - ✅ Compatible con estándar UELN
  - ✅ Fácil conversión a definitivo
  - ⚠️ Requiere coordinación con stud books
  - ⚠️ Posible conflicto si stud book asigna diferente UELN
  - ⚠️ Necesita proceso de conversión

### 13.2. ADR-UCD-UC06-002: Validación Genealógica con Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** La genealogía debe validarse con stud books oficiales para garantizar pureza de raza.
- **Decisión**: Modelar validación automática con stud books cuando sea posible, con fallback a validación manual cuando no lo sea.
- **Consecuencias**:
  - ✅ Validación oficial de genealogía
  - ✅ Cumplimiento de requisitos de stud books
  - ✅ Fallback graceful si stud book no disponible
  - ⚠️ Dependencia de APIs de stud books
  - ⚠️ Heterogeneidad de APIs de stud books
  - ⚠️ Costo de validación manual

### 13.3. ADR-UCD-UC06-003: Verificación DNA Opcional

- **Estado**: ✅ Accepted
- **Contexto:** La verificación DNA es costosa y no siempre necesaria.
- **Decisión**: Modelar verificación DNA como opcional pero recomendada, con integración con laboratorios certificados.
- **Consecuencias**:
  - ✅ Verificación científica de parentesco
  - ✅ Opcional para reducir costos
  - ✅ Integración con laboratorios certificados
  - ⚠️ Requiere coordinación con laboratorios
  - ⚠️ Tiempo de procesamiento (días/semanas)
  - ⚠️ Costo por test

### 13.4. ADR-UCD-UC06-004: Certificado de Nacimiento con Validez Legal

- **Estado**: ✅ Accepted
- **Contexto:** El certificado de nacimiento debe tener validez legal para trámites oficiales.
- **Decisión**: Modelar certificado con firma PQC + LTV, almacenado en KIZUSHI WORM con validez de 20+ años.
- **Consecuencias**:
  - ✅ Validez legal del certificado
  - ✅ Inmutabilidad del certificado
  - ✅ Validez a largo plazo (20+ años)
  - ⚠️ Complejidad de PQC + LTV
  - ⚠️ Costo de storage WORM
  - ⚠️ Requiere TSA confiable

### 13.5. ADR-UCD-UC06-005: Integración Bidireccional con UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** UC06 debe integrarse con UMA-05 para detectar duplicados en nacimientos.
- **Decisión**: Modelar integración bidireccional: UC06 llama a UC05 para detección, UC05 notifica a UC06 de bloqueos.
- **Consecuencias**:
  - ✅ Detección de duplicados en nacimientos
  - ✅ Prevención de registros duplicados
  - ✅ Integridad del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 13.6. ADR-UCD-UC06-006: Integración Bidireccional con UMA-11

- **Estado**: ✅ Accepted
- **Contexto:** UC06 debe integrarse con UMA-11 para gestionar genealogía.
- **Decisión**: Modelar integración bidireccional: UC06 registra genealogía en UC11, UC11 provee consultas genealógicas.
- **Consecuencias**:
  - ✅ Gestión centralizada de genealogía
  - ✅ Consultas genealógicas completas
  - ✅ Integridad de información genealógica
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 13.7. ADR-UCD-UC06-007: Fallback Graceful para Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books pueden fallar o no estar disponibles.
- **Decisión**: Modelar fallback graceful: si stud book falla, marcar como "pendiente de validación manual" y crear ticket.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de stud books
  - ✅ Registro no bloqueado
  - ⚠️ Validación diferida
  - ⚠️ Requiere proceso manual
  - ⚠️ Necesita circuit breakers

### 13.8. ADR-UCD-UC06-008: Notificación Diferida para SENASA

- **Estado**: ✅ Accepted
- **Contexto:** SENASA API puede fallar o no estar disponible.
- **Decisión**: Modelar notificación diferida: si SENASA falla, crear job para reintentar notificación.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de SENASA
  - ✅ Registro no bloqueado
  - ⚠️ Notificación diferida
  - ⚠️ Requiere job scheduler
  - ⚠️ Necesita circuit breakers

### 13.9. ADR-UCD-UC06-009: Certificado Temporal si Permanente Falla

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de certificado permanente puede fallar (KIZUSHI no disponible).
- **Decisión**: Modelar certificado temporal con validez de 30 días si permanente falla, con job para reintentar emisión permanente.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de KIZUSHI
  - ✅ Usuario tiene certificado provisional
  - ⚠️ Certificado temporal tiene validez limitada
  - ⚠️ Requiere job de reintento
  - ⚠️ Necesita buffer + DLQ

### 13.10. ADR-UCD-UC06-010: Protección Especial para Datos DNA

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA son altamente sensibles y requieren protección especial (GDPR Art. 9).
- **Decisión**: Modelar cifrado AES-256-GCM para datos DNA, con acceso restringido y audit trail específico.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

---

## 14. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UCD-UC06-001** | Stud book API no disponible | 3 | 4 | 12 | Circuit breaker + fallback a validación manual | Integration Lead |
| **RISK-UCD-UC06-002** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-UCD-UC06-003** | Laboratorio DNA no certificado | 2 | 3 | 6 | Verificación de certificaciones | Legal Counsel |
| **RISK-UCD-UC06-004** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ + certificado temporal | SRE Lead |
| **RISK-UCD-UC06-005** | UMA-05 no detecta duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback manual | QA Lead |
| **RISK-UCD-UC06-006** | UMA-11 no registra genealogía | 2 | 4 | 8 | Testing exhaustivo + retry | QA Lead |
| **RISK-UCD-UC06-007** | Padres no están correctamente registrados | 3 | 4 | 12 | Validación exhaustiva de padres | QA Lead |
| **RISK-UCD-UC06-008** | Razas incompatibles no detectadas | 2 | 4 | 8 | Catálogo de compatibilidad de razas | Domain Expert |
| **RISK-UCD-UC06-009** | Certificado temporal no se convierte en permanente | 2 | 3 | 6 | Job de reintento + alertas | SRE Lead |
| **RISK-UCD-UC06-010** | Datos DNA se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-06) | Requisitos que este diagrama visualiza |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (modelo de equino identificado) |
| `01_Requirements_Specification.md` (UMA-02) | UC complementario (modelo de equino NN) |
| `01_Requirements_Specification.md` (UMA-03) | UC complementario (equino regularizado) |
| `01_Requirements_Specification.md` (UMA-04) | UC complementario (identificadores verificados) |
| `01_Requirements_Specification.md` (UMA-05) | UC complementario (detección de duplicados) |
| `01_Requirements_Specification.md` (UMA-11) | UC complementario (gestión de genealogía) |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades y VOs) |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Diccionario de datos |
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
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9-processing-of-special-categories-of-personal-data/ | Datos sensibles (DNA) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |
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
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial del Use Case Diagram con 12 actores, 22 casos de uso (1 principal + 16 include + 5 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, 6 escenarios, casos de uso relacionados, trazabilidad, consideraciones de seguridad/privacidad/compliance y 10 ADRs |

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
- **Anexo I:** GDPR Art. 9 - Special Categories of Data (https://gdpr.eu/article-9)
- **Anexo J:** ISO 11784/11785 Standard
- **Anexo K:** UELN Standard (WAHO)
- **Anexo L:** SENASA Resolución 211/2019
- **Anexo M:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo N:** Ley 25.326 - Protección de Datos Argentina
- **Anexo O:** WCAG 2.1 Guidelines (https://www.w3.org/TR/WCAG21/)
- **Anexo P:** Lista de Stud Books Oficiales
- **Anexo Q:** Lista de Laboratorios DNA Certificados
- **Anexo R:** Catálogo de Razas Equinas
- **Anexo S:** Catálogo de Colores/Capas
- **Anexo T:** Formato de UELN Provisional
- **Anexo U:** Formato de Código de Caso
- **Anexo V:** Template de Certificado de Nacimiento

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción para el registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-06. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Tech Leads, Legal Counsel y auditores.</i>
</div>