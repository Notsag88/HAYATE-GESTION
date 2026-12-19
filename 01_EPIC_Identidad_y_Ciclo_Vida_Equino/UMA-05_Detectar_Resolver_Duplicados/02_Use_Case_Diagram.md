# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Caso de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Tech Leads, ML Engineers, Ethics Board, Legal Counsel y auditores de calidad  
> **Estándar de Referencia:** UML 2.5, Cockburn Use Case Model, IEEE 830, ISO/IEC/IEEE 29148, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, Ley 14.346, SENASA Res. 211/2019  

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
- [12. Consideraciones de Seguridad, Privacidad y Ética en IA](#12-consideraciones-de-seguridad-privacidad-y-ética-en-ia)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos del Diagrama](#14-riesgos-específicos-del-diagrama)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-05: Detectar y Resolver Duplicados**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño, con énfasis en las particularidades únicas de este UC:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model** para cálculo de score de similitud con múltiples tipos (microchip, UELN, nombre, foto, características)
- **Revisión manual obligatoria** para duplicados probables (GDPR Art. 22 compliance)
- **Merge de identidades** atómico con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Feedback loop** para mejora continua del ML
- **Thresholds configurables** por tipo de identificador
- **Ajuste automático** de thresholds según métricas de accuracy
- **Ethics Board oversight** con revisión periódica
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, UX, desarrollo, ML engineering, legal, compliance y ética
5. **Facilitar la trazabilidad** hacia requisitos, APIs y tests
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-05
8. **Servir de base** para los diagramas de actividad, secuencia y robustez
9. **Documentar compliance** regulatorio y ético (GDPR Art. 22, IEEE 7010, NIST AI RMF)
10. **Modelar integración** con ML Model y supervisión ética

### 1.3. Alcance

Este documento cubre:

- ✅ **14 actores** (3 primarios, 7 secundarios internos, 2 secundarios externos, 2 sistemas ML) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-05) con 16 sub-casos include y 5 extend
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **6 escenarios de uso** (happy path + alternativos + excepciones)
- ✅ **Casos de uso relacionados** del EPIC 01
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad, privacidad y ética en IA**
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
| `01_Requirements_Specification.md` (UMA-05) | **Fuente de requisitos**: este diagrama los visualiza |
| `01_Requirements_Specification.md` (UMA-01) | **Integración bidireccional**: detección en creación |
| `01_Requirements_Specification.md` (UMA-02) | **Integración bidireccional**: detección en creación NN |
| `01_Requirements_Specification.md` (UMA-03) | **Integración bidireccional**: detección en regularización |
| `01_Requirements_Specification.md` (UMA-04) | **Integración bidireccional**: detección en vinculación |
| `01_EPIC_Domain_Model.md` | **Complementa**: modelo de dominio compartido |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades y VOs |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints relacionados |
| `07_Domain_Events_Contract.md` | **Emite**: eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos de actores |
| `10_Privacy_Retention_LegalHold.md` | **Aplica**: privacidad y retención |
| `10_AI_Ethics_Standards.md` | **Crítico**: ética en IA |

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

| Nivel | Descripción | Aplicación en UMA-05 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-05 |
| **Fish Level (Subfunction)** | Sub-función reutilizable | ✅ Casos de uso `<<include>>` |
| **Clam Level (Summary)** | Resumen de alto nivel | ✅ Casos de uso `<<extend>>` |
| **Cloud Level (Enterprise)** | Objetivo empresarial | ✅ Detección y resolución de duplicados |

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
| **UCD9** | **Ethics-Aware** | Supervisión ética integrada |
| **UCD10** | **ML-Aware** | Integración con ML Model explícita |
| **UCD11** | **Human-in-the-Loop** | Revisión humana obligatoria para casos críticos |
| **UCD12** | **Feedback Loop** | Aprendizaje continuo del ML Model |
| **UCD13** | **Two-Level Detection** | Detección exacta + probable con diferentes acciones |
| **UCD14** | **Bidirectional Integration** | Integración con otros UCs en ambas direcciones |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Actor principal** | Coordinador | Rescatista | Coordinador/Veterinario/Propietario | Coordinador/Veterinario/Propietario | **Revisor + ML Engineer + Ethics Board** |
| **Propósito** | Crear identidad | Crear identidad provisional | Regularizar identidad | Gestionar IDs | **Detectar y resolver duplicados** |
| **Operación** | Create | Create | Update + Migrate | CRUD | **Detect + Resolve** |
| **ML Integration** | No | No | No | Opcional | **Sí (core)** |
| **Ethics Oversight** | No | No | No | No | **Sí (obligatorio)** |
| **Human Review** | No | No | No | Opcional | **Sí (obligatorio para probables)** |
| **Sub-casos include** | 10 | 13 | 15 | 14 | **16** |
| **Sub-casos extend** | 2 | 1 | 4 | 4 | **5** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | Alta | **Muy Alta** |
| **Actores únicos** | 3 primarios | 3 primarios | 3 primarios | 3 primarios | **4 primarios (Revisor, Coordinador, ML Engineer, Ethics)** |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Revisor de Duplicados, Coordinador de Santuario, ML Engineer, Ethics Board | Inician la detección/resolución para lograr un objetivo |
| **Secundarios (Internos)** | KIZUSHI, SHUGO IAM, NOTIFY, UMA-01/02/03/04, HITO | Sistemas internos que asisten al caso de uso |
| **Secundarios (Sistemas ML)** | ML Model Service, GPU Cluster | Sistemas de ML para inference |
| **Secundarios (Gobernanza)** | Ethics Board API | API de gobernanza ética |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Revisor de Duplicados | Primario | Alta (diaria) | 🔴 Crítica |
| **ACT-02** | Coordinador de Santuario | Primario | Media (semanal) | 🟠 Alta |
| **ACT-03** | ML Engineer | Primario | Baja (mensual) | 🟠 Alta |
| **ACT-04** | Ethics Board | Primario | Baja (semestral) | 🔴 Crítica |
| **ACT-05** | KIZUSHI | Secundario Interno | Alta (por detección) | 🔴 Crítica |
| **ACT-06** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-07** | NOTIFY | Secundario Interno | Media (por detección/resolución) | 🟠 Alta |
| **ACT-08** | UMA-01/02/03/04 | Secundario Interno | Alta (por cada operación) | 🔴 Crítica |
| **ACT-09** | HITO | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-10** | ML Model Service | Secundario ML | Alta (por detección) | 🔴 Crítica |
| **ACT-11** | GPU Cluster | Secundario ML | Alta (por inference) | 🟠 Alta |
| **ACT-12** | Ethics Board API | Secundario Gobernanza | Baja (por auditoría) | 🟠 Alta |
| **ACT-13** | SENASA | Secundario Externo | Media (por validación) | 🟡 Media |
| **ACT-14** | Stud Books | Secundario Externo | Media (por validación) | 🟡 Media |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC05_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

title Diagrama de Caso de Uso — UMA-05: Detectar y Resolver Duplicados (疾風)

left to right direction

' ============================================
' ACTORES PRIMARIOS
' ============================================
actor "Revisor\nDuplicados" as Revisor #1976D2
actor "Coordinador\nSantuario" as Coord #1976D2
actor "ML Engineer" as MLEngineer #1976D2
actor "Ethics Board" as Ethics #1976D2

' ============================================
' ACTORES SECUNDARIOS INTERNOS
' ============================================
actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "UMA-01/02/03/04\n(Integración UCs)" as UMA_Others #757575

' ============================================
' ACTORES SECUNDARIOS ML
' ============================================
actor "ML Model\nService" as MLModel #757575
actor "GPU Cluster\n(Inference)" as GPU #757575

' ============================================
' ACTORES SECUNDARIOS GOBERNANZA
' ============================================
actor "Ethics Board\nAPI" as EthicsAPI #757575

' ============================================
' ACTORES GENERALIZADOS (declarados primero)
' ============================================
actor "Usuario Autorizado\n(uma:duplicado:review)" as UserAuth #4CAF50
actor "Usuario Autorizado\n(uma:duplicado:detect)" as UserAuth2 #4CAF50
actor "Usuario Autorizado\n(uma:duplicado:configure_ml)" as UserAuth3 #4CAF50
actor "Usuario Autorizado\n(uma:duplicado:audit)" as UserAuth4 #4CAF50

' ============================================
' SISTEMA UMA
' ============================================
package "Sistema HAYATE\n(UMA-05 Engine)" {
    usecase "UMA-05: Detectar y\nResolver Duplicados" as UC05 #4CAF50
    
    usecase "Detectar Duplicados\nExactos (score > 0.95)" as UC05_1
    usecase "Detectar Duplicados\nProbables (0.80-0.95)" as UC05_2
    usecase "Calcular Score de\nSimilitud con ML" as UC05_3
    usecase "Bloquear Vinculación\n(duplicado exacto)" as UC05_4
    usecase "Flaggear para\nRevisión Manual" as UC05_5
    usecase "Gestionar Cola de\nRevisión" as UC05_6
    usecase "Resolver Duplicados\n(Merge)" as UC05_7
    usecase "Desambiguar\nIdentidades" as UC05_8
    usecase "Mantener Audit Trail\nInmutable" as UC05_9
    usecase "Ajustar Thresholds\nDinámicamente" as UC05_10
    usecase "Emitir Eventos de\nDominio" as UC05_11
    usecase "Sellar con PQC + LTV" as UC05_12
    usecase "Notificar a\nStakeholders" as UC05_13
    usecase "Integrar con UCs\n(UMA-01/02/03/04)" as UC05_14
    usecase "Feedback a\nML Model" as UC05_15
    usecase "Auditar Decisiones\nML" as UC05_16
}

' ============================================
' SUB-UCs EXTEND (OPCIONALES)
' ============================================
usecase "Fallback a Reglas\nHeurísticas" as UC05_17
usecase "Merge Parcial de\nIdentidades" as UC05_18
usecase "Reasignación\nAutomática" as UC05_19
usecase "Escalado a\nSupervisor" as UC05_20
usecase "Desactivación\nAutomática ML" as UC05_21

' ============================================
' RELACIONES ACTOR -> UC PRINCIPAL
' ============================================
Revisor --> UC05 : "Revisa duplicados probables\nResuelve duplicados"
Coord --> UC05 : "Dispara detección\nRecibe notificaciones"
MLEngineer --> UC05 : "Ajusta thresholds\nEntrena ML Model"
Ethics --> UC05 : "Audita decisiones ML\nAprueba cambios"

' ============================================
' GENERALIZACIÓN DE ACTORES PRIMARIOS
' (ahora declarados previamente)
' ============================================
Revisor -up-|> UserAuth
Coord -up-|> UserAuth2
MLEngineer -up-|> UserAuth3
Ethics -up-|> UserAuth4

UserAuth --> UC05
UserAuth2 --> UC05
UserAuth3 --> UC05
UserAuth4 --> UC05

' ============================================
' RELACIONES UC PRINCIPAL -> SUB-UCs (INCLUDE)
' ============================================
UC05 ..> UC05_1 : <<include>>
UC05 ..> UC05_2 : <<include>>
UC05 ..> UC05_3 : <<include>>
UC05 ..> UC05_4 : <<include>>
UC05 ..> UC05_5 : <<include>>
UC05 ..> UC05_6 : <<include>>
UC05 ..> UC05_7 : <<include>>
UC05 ..> UC05_8 : <<include>>
UC05 ..> UC05_9 : <<include>>
UC05 ..> UC05_10 : <<include>>
UC05 ..> UC05_11 : <<include>>
UC05 ..> UC05_12 : <<include>>
UC05 ..> UC05_13 : <<include>>
UC05 ..> UC05_14 : <<include>>
UC05 ..> UC05_15 : <<include>>
UC05 ..> UC05_16 : <<include>>

' ============================================
' RELACIONES UC PRINCIPAL -> SUB-UCs (EXTEND)
' ============================================
UC05_17 .> UC05_3 : <<extend>>
UC05_18 .> UC05_7 : <<extend>>
UC05_19 .> UC05_6 : <<extend>>
UC05_20 .> UC05_6 : <<extend>>
UC05_21 .> UC05_10 : <<extend>>

' ============================================
' RELACIONES SUB-UCs -> ACTORES SECUNDARIOS
' ============================================
UC05_3 --> MLModel : "Inference"
UC05_3 --> GPU : "Compute"
UC05_6 --> HITO : "Validar revisor KYC"
UC05_9 --> KIZUSHI : "Audit trail"
UC05_12 --> KIZUSHI : "Sellar con PQC"
UC05_13 --> NOTIFY : "Enviar notificaciones"
UC05_14 --> UMA_Others : "Integración bidireccional"
UC05_15 --> MLModel : "Feedback loop"
UC05_16 --> EthicsAPI : "Auditoría ética"

' ============================================
' NOTAS INFORMATIVAS
' ============================================
note right of UC05
  **Caso de Uso Principal:**
  - ID: UMA-05
  - Prioridad: 🔴 Crítica
  - Fase: MVP (Sprint 5-6)
  - Complejidad: Muy Alta
  - ML Integration: Sí (core)
  - Ethics Oversight: Sí (obligatorio)
end note

note right of UC05_3
  **ML Model:**
  - Similitud de microchips
  - Similitud de UELN
  - Similitud de nombres
  - Similitud de fotos
  - Similitud de características
end note

note right of UC05_7
  **Merge de Identidades:**
  - Combina dos equinos en uno
  - Preserva historial completo
  - Mantiene DID definitivo
  - Actualiza referencias
end note

note right of UC05_8
  **Desambiguación:**
  - Determina si son equinos diferentes
  - Feedback al ML Model
  - Audit trail completo
end note

note right of UC05_10
  **Thresholds Dinámicos:**
  - Exacto: > 0.95
  - Probable: 0.80 - 0.95
  - Configurable por tipo
  - Ajuste automático según accuracy
end note

note bottom of UserAuth
  **Generalización de Actores:**
  Cada actor primario hereda
  permisos específicos de
  "Usuario Autorizado"
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC05_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas — UMA-05 (疾風)

package "Actores Primarios" {
    actor "Revisor" as Revisor
    actor "Coordinador" as Coord
    actor "ML Engineer" as MLEngineer
    actor "Ethics Board" as Ethics
}

package "Usuarios Autorizados (Generalización)" {
    actor "Usuario Autorizado\n(uma:duplicado:*)" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC05.1: Detectar Duplicados Exactos" as UC1
    usecase "UC05.2: Detectar Duplicados Probables" as UC2
    usecase "UC05.3: Calcular Score con ML" as UC3
    usecase "UC05.4: Bloquear Vinculación" as UC4
    usecase "UC05.5: Flaggear para Revisión" as UC5
    usecase "UC05.6: Gestionar Cola Revisión" as UC6
    usecase "UC05.7: Resolver Duplicados (Merge)" as UC7
    usecase "UC05.8: Desambiguar Identidades" as UC8
    usecase "UC05.9: Mantener Audit Trail" as UC9
    usecase "UC05.10: Ajustar Thresholds" as UC10
    usecase "UC05.11: Emitir Eventos" as UC11
    usecase "UC05.12: Sellar con PQC" as UC12
    usecase "UC05.13: Notificar Stakeholders" as UC13
    usecase "UC05.14: Integrar con UCs" as UC14
    usecase "UC05.15: Feedback a ML" as UC15
    usecase "UC05.16: Auditar Decisiones ML" as UC16
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC05.17: Fallback a Reglas" as UC17
    usecase "UC05.18: Merge Parcial" as UC18
    usecase "UC05.19: Reasignación Automática" as UC19
    usecase "UC05.20: Escalado a Supervisor" as UC20
    usecase "UC05.21: Desactivación Automática ML" as UC21
}

UserAuth --> Revisor : <<generalize>>
UserAuth --> Coord : <<generalize>>
UserAuth --> MLEngineer : <<generalize>>
UserAuth --> Ethics : <<generalize>>

UC1 ..> UC05_Main : <<include>>
UC2 ..> UC05_Main : <<include>>
UC3 ..> UC05_Main : <<include>>
UC4 ..> UC05_Main : <<include>>
UC5 ..> UC05_Main : <<include>>
UC6 ..> UC05_Main : <<include>>
UC7 ..> UC05_Main : <<include>>
UC8 ..> UC05_Main : <<include>>
UC9 ..> UC05_Main : <<include>>
UC10 ..> UC05_Main : <<include>>
UC11 ..> UC05_Main : <<include>>
UC12 ..> UC05_Main : <<include>>
UC13 ..> UC05_Main : <<include>>
UC14 ..> UC05_Main : <<include>>
UC15 ..> UC05_Main : <<include>>
UC16 ..> UC05_Main : <<include>>

UC17 .> UC3 : <<extend>>
UC18 .> UC7 : <<extend>>
UC19 .> UC6 : <<extend>>
UC20 .> UC6 : <<extend>>
UC21 .> UC10 : <<extend>>

note right of UC1
  **Detección Exacta:**
  Score > 0.95
  Bloqueo automático
end note

note right of UC2
  **Detección Probable:**
  Score 0.80-0.95
  Revisión manual
end note

note right of UC7
  **Merge Atómico:**
  Combina dos equinos
  Preserva historial
end note

note right of UC8
  **Desambiguación:**
  Determina no duplicado
  Feedback al ML
end note

@enduml
```

---

## 5. Descripción Detallada de Actores

### 5.1. Actores Primarios

#### **ACT-01: Revisor de Duplicados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Profesional capacitado que revisa duplicados probables y decide si son duplicados reales o falsos positivos |
| **Objetivo Principal** | Resolver duplicados probables mediante merge o desambiguación |
| **Frecuencia de Uso** | Alta (diaria) |
| **Nivel de Autoridad** | Alto: puede ejecutar merge y desambiguación |
| **Autenticación** | OAuth 2.0 + MFA + KYC validado |
| **Permisos Requeridos** | `uma:duplicado:review`, `uma:duplicado:resolve`, `uma:duplicado:merge`, `uma:duplicado:disambiguate` |
| **Dispositivos** | Web (desktop) |
| **Conectividad** | Online |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Alta (requiere entrenamiento en ML y ética) |
| **Pain Points** | Volumen de revisiones, complejidad de casos ambiguos |
| **Relación con UC** | Actor principal en 60% de las resoluciones |

**Escenario Típico:**
> "María, revisora de duplicados del Refugio Los Aromos, abre la cola de revisión. Ve un duplicado probable con score 0.87 entre dos microchips. Analiza las features extraídas por ML, compara los equinos lado a lado, y decide que son el mismo equino con microchip duplicado. Ejecuta merge preservando historial de ambos."

---

#### **ACT-02: Coordinador de Santuario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Responsable de la operación diaria del santuario que dispara detección de duplicados y recibe notificaciones |
| **Objetivo Principal** | Mantener integridad de identidades del santuario |
| **Frecuencia de Uso** | Media (semanal) |
| **Nivel de Autoridad** | Medio: puede disparar detección y recibir notificaciones |
| **Autenticación** | OAuth 2.0 + MFA |
| **Permisos Requeridos** | `uma:duplicado:detect`, `uma:duplicado:read`, `uma:duplicado:receive_notifications` |
| **Dispositivos** | Web (desktop/tablet) |
| **Conectividad** | Online |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Notificaciones de duplicados, comprensión de decisiones ML |
| **Relación con UC** | Actor principal en 30% de las detecciones |

**Escenario Típico:**
> "Juan, coordinador del Refugio Los Aromos, recibe notificación de que se detectó un duplicado probable entre dos equinos. Revisa la información y espera la decisión del revisor. Una vez resuelto, recibe notificación del resultado."

---

#### **ACT-03: ML Engineer**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Ingeniero de ML que ajusta thresholds, entrena modelos y monitorea métricas de accuracy |
| **Objetivo Principal** | Mantener y mejorar el ML Model de detección de duplicados |
| **Frecuencia de Uso** | Baja (mensual) |
| **Nivel de Autoridad** | Alto: puede ajustar thresholds y entrenar modelos |
| **Autenticación** | OAuth 2.0 + MFA + Role especial |
| **Permisos Requeridos** | `uma:duplicado:configure_ml`, `uma:duplicado:train_model`, `uma:duplicado:adjust_thresholds` |
| **Dispositivos** | Web (desktop) |
| **Conectividad** | Online |
| **Idioma** | es-AR, en-US |
| **Tech Literacy** | Muy Alta |
| **Pain Points** | Accuracy del modelo, fairness, explicabilidad |
| **Relación con UC** | Actor principal en 5% de las operaciones |

**Escenario Típico:**
> "Carlos, ML Engineer de HAYATE, revisa las métricas del modelo y detecta que la accuracy bajó a 0.93. Ajusta los thresholds, reentrena el modelo con nuevo dataset, y valida que fairness se mantiene."

---

#### **ACT-04: Ethics Board**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano/Comité) |
| **Descripción** | Comité de ética que audita decisiones ML y aprueba cambios al modelo |
| **Objetivo Principal** | Garantizar cumplimiento ético del ML Model |
| **Frecuencia de Uso** | Baja (semestral) |
| **Nivel de Autoridad** | Alto: puede aprobar/rechazar cambios al modelo |
| **Autenticación** | OAuth 2.0 + MFA + Role especial |
| **Permisos Requeridos** | `uma:duplicado:audit`, `uma:duplicado:approve_model_changes` |
| **Dispositivos** | Web (desktop) |
| **Conectividad** | Online |
| **Idioma** | es-AR, en-US |
| **Tech Literacy** | Alta en ética, media en ML |
| **Pain Points** | Transparencia de decisiones ML, fairness, accountability |
| **Relación con UC** | Actor principal en 5% de las operaciones |

**Escenario Típico:**
> "El Ethics Board revisa el modelo semestralmente, analiza métricas de fairness, verifica que no hay bias por raza/edad/ubicación, y aprueba los cambios propuestos por el ML Engineer."

---

### 5.2. Actores Secundarios Internos

#### **ACT-05: KIZUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage |
| **Interacción con UC05** | Sellar eventos de detección/resolución, mantener audit trail |
| **Protocolo** | gRPC + REST |
| **SLA** | 99.99% disponibilidad, < 500ms latency |
| **Fallback** | Buffer local + retry + DLQ |
| **Criticalidad** | 🔴 Sin KIZUSHI, no hay compliance legal |

---

#### **ACT-06: SHUGO IAM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Responsabilidad** | Autenticación, autorización y gestión de relaciones |
| **Interacción con UC05** | Validar autenticación y permisos de revisión |
| **Protocolo** | OIDC + SCIM 2.0 + GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-07: NOTIFY**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Notificaciones multi-canal a stakeholders |
| **Interacción con UC05** | Notificar detección, resolución, y alertas de accuracy bajo |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.5% delivery rate |
| **Fallback** | Best effort, retry con backoff |
| **Criticalidad** | 🟠 Alta para notificaciones |

---

#### **ACT-08: UMA-01/02/03/04**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistemas UC) |
| **Responsabilidad** | UCs que integran con UMA-05 para detección |
| **Interacción con UC05** | Disparar detección en cada operación, recibir bloqueos |
| **Protocolo** | Event-driven + REST |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Sin detección (degradación graceful) |
| **Criticalidad** | 🔴 Integración crítica |

---

#### **ACT-09: HITO**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Validación de revisores (KYC) |
| **Interacción con UC05** | Validar que revisores tienen KYC antes de asignarles duplicados |
| **Protocolo** | REST + GraphQL |
| **SLA** | 99.9% disponibilidad, < 100ms latency |
| **Fallback** | Cache local de revisores validados |
| **Criticalidad** | 🟠 Alta |

---

### 5.3. Actores Secundarios ML

#### **ACT-10: ML Model Service**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema ML) |
| **Responsabilidad** | Inference para cálculo de score de similitud |
| **Interacción con UC05** | Calcular score de similitud entre identificadores |
| **Protocolo** | gRPC |
| **SLA** | 99.9% disponibilidad, < 300ms latency |
| **Fallback** | Reglas heurísticas |
| **Criticalidad** | 🔴 Crítica para detección ML |

---

#### **ACT-11: GPU Cluster**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Infraestructura ML) |
| **Responsabilidad** | Compute para inference de ML |
| **Interacción con UC05** | Proveer capacidad de cómputo para ML |
| **Protocolo** | CUDA / gRPC |
| **SLA** | 99.5% disponibilidad |
| **Fallback** | CPU (más lento) |
| **Criticalidad** | 🟠 Alta |

---

### 5.4. Actores Secundarios de Gobernanza

#### **ACT-12: Ethics Board API**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema de Gobernanza) |
| **Responsabilidad** | API para auditoría ética |
| **Interacción con UC05** | Proveer interfaz para auditoría de decisiones ML |
| **Protocolo** | REST |
| **SLA** | 99% disponibilidad |
| **Fallback** | Auditoría manual |
| **Criticalidad** | 🟠 Alta |

---

### 5.5. Actores Secundarios Externos

#### **ACT-13: SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación oficial de microchips |
| **Interacción con UC05** | Validar microchips durante detección de duplicados |
| **Protocolo** | REST API |
| **SLA** | 99.5% (externo, no controlado) |
| **Fallback** | Local validation + flag |
| **Criticalidad** | 🟡 Media |

---

#### **ACT-14: Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación de UELN |
| **Interacción con UC05** | Validar UELN durante detección de duplicados |
| **Protocolo** | REST API |
| **SLA** | 99% (externo, no controlado) |
| **Fallback** | Local validation + flag |
| **Criticalidad** | 🟡 Media |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-05

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-05 |
| **Nombre** | Detectar y Resolver Duplicados |
| **Actor Principal** | Revisor de Duplicados (resolución) + Sistema (detección automática) |
| **Actores Secundarios** | KIZUSHI, SHUGO IAM, HITO, NOTIFY, UMA-01/02/03/04, ML Model, GPU Cluster, Ethics Board API, SENASA, Stud Books |
| **Descripción** | Permite detectar duplicados de identidad equina (exactos y probables) usando ML Model, bloquear duplicados exactos automáticamente, flaggear duplicados probables para revisión manual, resolver duplicados mediante merge de identidades o desambiguación, mantener audit trail inmutable, y ajustar thresholds dinámicamente según métricas de accuracy |
| **Precondiciones** | ML Model disponible y entrenado, thresholds configurados, revisores KYC validados, KIZUSHI disponible, UCs UMA-01/02/03/04 operativos |
| **Postcondiciones (Éxito)** | Duplicados detectados y bloqueados/flaggeados, duplicados probables resueltos por revisores, merges ejecutados atómicamente, desambiguaciones registradas, audit trail completo, eventos emitidos y sellados, stakeholders notificados |
| **Postcondiciones (Fallo)** | Ningún dato modificado, error específico retornado, intento logueado |
| **Flujo Principal** | 18 pasos (ver `01_Requirements_Specification.md` sección 5) |
| **Flujos Alternativos** | 5 (fallback ML, merge parcial, reasignación automática, escalado a supervisor, desactivación automática ML) |
| **Flujos de Excepción** | 5 (ML no disponible, merge falla, revisor sin permisos, timeout en revisión, accuracy bajo) |
| **Frecuencia** | Alta (detección continua en cada operación de UCs) |
| **Complejidad** | Muy Alta (ML + revisión manual + merge + desambiguación + ética) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 5-6) |
| **Estimación** | 435 Story Points, 10 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC05.1: Detectar Duplicados Exactos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | ML Model, GPU Cluster |
| **Descripción** | Detectar duplicados exactos con score > 0.95 y bloquear automáticamente la vinculación |
| **Entrada** | Datos del nuevo identificador |
| **Salida** | Duplicado exacto detectado, vinculación bloqueada |
| **Errores** | Fallback a reglas heurísticas si ML falla |
| **SLA** | < 1000ms |

---

#### **UC05.2: Detectar Duplicados Probables**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | ML Model, GPU Cluster |
| **Descripción** | Detectar duplicados probables con score 0.80-0.95 y flaggear para revisión manual |
| **Entrada** | Datos del nuevo identificador |
| **Salida** | Duplicado probable detectado, vinculación permitida con flag |
| **Errores** | Fallback a reglas heurísticas si ML falla |
| **SLA** | < 1000ms |

---

#### **UC05.3: Calcular Score de Similitud con ML**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | ML Model, GPU Cluster |
| **Descripción** | Calcular score de similitud entre identificadores usando ML Model |
| **Entrada** | Features de ambos identificadores |
| **Salida** | Score de similitud (0.0-1.0) |
| **Errores** | Fallback a reglas heurísticas |
| **SLA** | < 300ms |

---

#### **UC05.4: Bloquear Vinculación (Duplicado Exacto)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-01/02/03/04 |
| **Descripción** | Bloquear la vinculación cuando se detecta duplicado exacto |
| **Entrada** | Detección de duplicado exacto |
| **Salida** | Vinculación bloqueada, HTTP 409 retornado |
| **Errores** | Rollback de transacción |
| **SLA** | < 100ms |

---

#### **UC05.5: Flaggear para Revisión Manual**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-01/02/03/04 |
| **Descripción** | Permitir vinculación con flag `pending_review` cuando se detecta duplicado probable |
| **Entrada** | Detección de duplicado probable |
| **Salida** | Vinculación permitida con flag, HTTP 201 con advertencia |
| **Errores** | Continuar sin flag si falla |
| **SLA** | < 100ms |

---

#### **UC05.6: Gestionar Cola de Revisión**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO |
| **Descripción** | Gestionar cola de revisión para duplicados probables, asignar revisores, aplicar timeouts |
| **Entrada** | Duplicados probables detectados |
| **Salida** | Duplicados asignados a revisores, timeouts aplicados |
| **Errores** | Reasignación automática si timeout |
| **SLA** | < 500ms |

---

#### **UC05.7: Resolver Duplicados (Merge)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-01/02/03/04, KIZUSHI |
| **Descripción** | Ejecutar merge atómico de identidades cuando revisor confirma duplicado |
| **Entrada** | Decisión del revisor (merge), datos de ambos equinos |
| **Salida** | Identidades fusionadas, historial preservado, DID definitivo mantenido |
| **Errores** | Rollback automático si falla |
| **SLA** | < 2000ms |

---

#### **UC05.8: Desambiguar Identidades**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | ML Model, KIZUSHI |
| **Descripción** | Ejecutar desambiguación cuando revisor confirma que no es duplicado |
| **Entrada** | Decisión del revisor (desambiguación), justificación |
| **Salida** | Identidades desambiguadas, feedback al ML Model |
| **Errores** | Rollback automático si falla |
| **SLA** | < 1000ms |

---

#### **UC05.9: Mantener Audit Trail Inmutable**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Mantener audit trail inmutable de todas las detecciones y resoluciones |
| **Entrada** | Eventos de detección/resolución |
| **Salida** | Audit trail completo en KIZUSHI WORM |
| **Errores** | Buffer + retry + DLQ |
| **SLA** | < 500ms |

---

#### **UC05.10: Ajustar Thresholds Dinámicamente**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | ML Model |
| **Descripción** | Ajustar thresholds automáticamente según métricas de accuracy |
| **Entrada** | Métricas de accuracy, precision, recall |
| **Salida** | Thresholds ajustados |
| **Errores** | Notificar a ML Engineer si falla |
| **SLA** | < 100ms |

---

#### **UC05.11: Emitir Eventos de Dominio**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emitir eventos de dominio (DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada) |
| **Entrada** | Resultados de detección/resolución |
| **Salida** | Eventos publicados en Kafka |
| **Errores** | Buffer + retry + DLQ |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC05.12: Sellar con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Sellar eventos con firma PQC (Ed25519 + ML-DSA-65) + LTV Archive |
| **Entrada** | Eventos de dominio |
| **Salida** | Eventos sellados con ltv_archive_ref |
| **Errores** | Buffer + retry + DLQ |
| **SLA** | < 500ms |

---

#### **UC05.13: Notificar a Stakeholders**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY |
| **Descripción** | Notificar a stakeholders (coordinadores, revisores, ML Engineer, Ethics Board) |
| **Entrada** | Eventos de detección/resolución |
| **Salida** | Notificaciones enviadas |
| **Errores** | Best effort, retry |
| **SLA** | < 500ms (asíncrono) |

---

#### **UC05.14: Integrar con UCs (UMA-01/02/03/04)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-01/02/03/04 |
| **Descripción** | Integración bidireccional con otros UCs para detección en tiempo real |
| **Entrada** | Eventos de otros UCs |
| **Salida** | Detecciones y bloqueos |
| **Errores** | Sin detección (degradación graceful) |
| **SLA** | < 500ms |

---

#### **UC05.15: Feedback a ML Model**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | ML Model |
| **Descripción** | Incorporar feedback de revisores al entrenamiento del ML Model |
| **Entrada** | Decisiones de revisores (merge/desambiguación) |
| **Salida** | ML Model actualizado |
| **Errores** | Feedback en cola para próximo entrenamiento |
| **SLA** | < 1000ms |

---

#### **UC05.16: Auditar Decisiones ML**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Ethics Board API |
| **Descripción** | Permitir auditoría de decisiones ML por Ethics Board |
| **Entrada** | Decisiones ML |
| **Salida** | Reporte de auditoría |
| **Errores** | Auditoría manual |
| **SLA** | < 2000ms |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC05.17: Fallback a Reglas Heurísticas**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | — (interno) |
| **Condición de Extensión** | Si ML Model no está disponible |
| **Descripción** | Usar reglas heurísticas cuando ML Model falla |
| **Entrada** | Datos del identificador |
| **Salida** | Score aproximado |
| **Errores** | Sin detección |
| **SLA** | < 100ms |

---

#### **UC05.18: Merge Parcial de Identidades**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Revisor |
| **Condición de Extensión** | Si merge completo no es posible por inconsistencias |
| **Descripción** | Ejecutar merge parcial cuando merge completo falla |
| **Entrada** | Decisión del revisor (merge parcial), datos de ambos equinos |
| **Salida** | Identidades parcialmente fusionadas |
| **Errores** | Rollback automático |
| **SLA** | < 1500ms |

---

#### **UC05.19: Reasignación Automática**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | HITO |
| **Condición de Extensión** | Si revisor no responde en timeout (24h) |
| **Descripción** | Reasignar duplicado a otro revisor automáticamente |
| **Entrada** | Timeout de revisor |
| **Salida** | Duplicado reasignado |
| **Errores** | Escalado a supervisor tras 3 reasignaciones |
| **SLA** | < 100ms |

---

#### **UC05.20: Escalado a Supervisor**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | HITO |
| **Condición de Extensión** | Si 3 reasignaciones fallan |
| **Descripción** | Escalar duplicado a supervisor tras múltiples reasignaciones fallidas |
| **Entrada** | 3 reasignaciones fallidas |
| **Salida** | Duplicado escalado a supervisor |
| **Errores** | Notificar a ML Engineer |
| **SLA** | < 100ms |

---

#### **UC05.21: Desactivación Automática ML**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | ML Model |
| **Condición de Extensión** | Si accuracy del ML cae por debajo de 0.80 |
| **Descripción** | Desactivar ML automáticamente y usar fallback basado en reglas |
| **Entrada** | Métricas de accuracy < 0.80 |
| **Salida** | ML desactivado, fallback activado |
| **Errores** | Notificar a ML Engineer y Ethics Board |
| **SLA** | < 100ms |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC05 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC05 incluye UC05.1 a UC05.16 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC05.17 a UC05.21 extienden UC05 o sub-UCs |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | Revisor, Coordinador, ML Engineer, Ethics generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC05 (Principal)** | UC05.1 a UC05.16 | UC05.17, UC05.18, UC05.19, UC05.20, UC05.21 | — |
| **UC05.1 (Detectar Exactos)** | — | — | — |
| **UC05.2 (Detectar Probables)** | — | — | — |
| **UC05.3 (Calcular Score)** | — | UC05.17 | — |
| **UC05.4 (Bloquear Vinculación)** | — | — | — |
| **UC05.5 (Flaggear Revisión)** | — | — | — |
| **UC05.6 (Gestionar Cola)** | — | UC05.19, UC05.20 | — |
| **UC05.7 (Merge)** | — | UC05.18 | — |
| **UC05.8 (Desambiguar)** | — | — | — |
| **UC05.9 (Audit Trail)** | — | — | — |
| **UC05.10 (Ajustar Thresholds)** | — | UC05.21 | — |
| **UC05.11 (Emitir Eventos)** | — | — | — |
| **UC05.12 (Sellar PQC)** | — | — | — |
| **UC05.13 (Notificar)** | — | — | — |
| **UC05.14 (Integrar UCs)** | — | — | — |
| **UC05.15 (Feedback ML)** | — | — | — |
| **UC05.16 (Auditar ML)** | — | — | — |
| **UC05.17 (Fallback Reglas)** | — | UC05 | — |
| **UC05.18 (Merge Parcial)** | — | UC05.7 | — |
| **UC05.19 (Reasignación)** | — | UC05.6 | — |
| **UC05.20 (Escalado)** | — | UC05.6 | — |
| **UC05.21 (Desactivación ML)** | — | UC05.10 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC05_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones — UMA-05 (疾風)

rectangle "UC05: Detectar y Resolver Duplicados" as UC05

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC05.1: Detectar Exactos" as UC1
    rectangle "UC05.2: Detectar Probables" as UC2
    rectangle "UC05.3: Calcular Score ML" as UC3
    rectangle "UC05.4: Bloquear Vinculación" as UC4
    rectangle "UC05.5: Flaggear Revisión" as UC5
    rectangle "UC05.6: Gestionar Cola" as UC6
    rectangle "UC05.7: Resolver (Merge)" as UC7
    rectangle "UC05.8: Desambiguar" as UC8
    rectangle "UC05.9: Audit Trail" as UC9
    rectangle "UC05.10: Ajustar Thresholds" as UC10
    rectangle "UC05.11: Emitir Eventos" as UC11
    rectangle "UC05.12: Sellar PQC" as UC12
    rectangle "UC05.13: Notificar" as UC13
    rectangle "UC05.14: Integrar UCs" as UC14
    rectangle "UC05.15: Feedback ML" as UC15
    rectangle "UC05.16: Auditar ML" as UC16
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC05.17: Fallback Reglas" as UC17
    rectangle "UC05.18: Merge Parcial" as UC18
    rectangle "UC05.19: Reasignación Auto" as UC19
    rectangle "UC05.20: Escalado Supervisor" as UC20
    rectangle "UC05.21: Desactivación ML" as UC21
}

UC05 ..> UC1 : <<include>>
UC05 ..> UC2 : <<include>>
UC05 ..> UC3 : <<include>>
UC05 ..> UC4 : <<include>>
UC05 ..> UC5 : <<include>>
UC05 ..> UC6 : <<include>>
UC05 ..> UC7 : <<include>>
UC05 ..> UC8 : <<include>>
UC05 ..> UC9 : <<include>>
UC05 ..> UC10 : <<include>>
UC05 ..> UC11 : <<include>>
UC05 ..> UC12 : <<include>>
UC05 ..> UC13 : <<include>>
UC05 ..> UC14 : <<include>>
UC05 ..> UC15 : <<include>>
UC05 ..> UC16 : <<include>>

UC17 .> UC3 : <<extend>>
UC18 .> UC7 : <<extend>>
UC19 .> UC6 : <<extend>>
UC20 .> UC6 : <<extend>>
UC21 .> UC10 : <<extend>>

note right of Include
  **16 sub-casos obligatorios:**
  Detección + Revisión +
  Resolución + ML + Ética
end note

note right of Extend
  **5 sub-casos opcionales:**
  Fallbacks + escalados +
  desactivaciones automáticas
end note

note bottom of UC17
  **Fallback Graceful:**
  Si ML falla, usar
  reglas heurísticas
end note

note bottom of UC21
  **Desactivación Automática:**
  Si accuracy < 0.80,
  desactivar ML
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC05 | UC05.1 | UC05.2 | UC05.3 | UC05.4 | UC05.5 | UC05.6 | UC05.7 | UC05.8 | UC05.9 | UC05.10 | UC05.11 | UC05.12 | UC05.13 | UC05.14 | UC05.15 | UC05.16 | UC05.17 | UC05.18 | UC05.19 | UC05.20 | UC05.21 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Revisor** | ✅ I | — | — | — | — | — | ✅ I | ✅ I | ✅ I | — | — | — | — | — | — | — | — | — | ✅ I | — | — | — |
| **Coordinador** | ✅ I | ✅ I | ✅ I | — | — | — | — | — | — | — | — | — | — | ✅ I | — | — | — | — | — | — | — | — |
| **ML Engineer** | ✅ I | — | — | ✅ I | — | — | — | — | — | — | ✅ I | — | — | — | — | ✅ I | — | — | — | — | — | ✅ I |
| **Ethics Board** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ I | — | — | — | — | — |
| **KIZUSHI** | — | — | — | — | — | — | — | — | — | ✅ S | — | — | ✅ S | — | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | ✅ S | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — |
| **UMA-01/02/03/04** | — | ✅ S | ✅ S | — | ✅ S | ✅ S | — | ✅ S | ✅ S | — | — | ✅ S | — | ✅ S | ✅ S | — | — | — | — | — | — | — |
| **ML Model Service** | — | ✅ S | ✅ S | ✅ S | — | — | — | — | — | — | ✅ S | — | — | — | — | ✅ S | — | ✅ S | — | — | — | ✅ S |
| **GPU Cluster** | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Ethics Board API** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — |
| **SENASA** | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Stud Books** | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 4 (Revisor, Coordinador, ML Engineer, Ethics Board) |
| **Actores Secundarios Internos** | 5 (KIZUSHI, SHUGO, HITO, NOTIFY, UMA-01/02/03/04) |
| **Actores Secundarios ML** | 2 (ML Model Service, GPU Cluster) |
| **Actores Secundarios Gobernanza** | 1 (Ethics Board API) |
| **Actores Secundarios Externos** | 2 (SENASA, Stud Books) |
| **Total de Actores** | 14 |
| **Casos de Uso Include** | 16 |
| **Casos de Uso Extend** | 5 |
| **Total de Casos de Uso** | 22 (1 principal + 16 include + 5 extend) |
| **Complejidad de Interacción** | Muy Alta (14 actores × 22 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Detección y Bloqueo de Duplicado Exacto)

**Actor:** Sistema (triggered por UMA-04)  
**Contexto:** Coordinador intenta vincular microchip duplicado exacto

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | UMA-04 solicita detección de duplicados para nuevo microchip | Request recibido |
| 2 | Sistema valida autenticación y permisos | OK |
| 3 | Sistema carga ML Model desde registry | OK |
| 4 | Sistema extrae features del nuevo microchip | Features extraídas |
| 5 | Sistema busca microchips similares en BD | 5 candidatos encontrados |
| 6 | ML Model calcula score de similitud con cada candidato | Scores: 0.97, 0.45, 0.32, 0.28, 0.15 |
| 7 | Sistema identifica duplicado exacto (score 0.97 > 0.95) | Duplicado exacto detectado |
| 8 | Sistema bloquea vinculación del nuevo microchip | Vinculación bloqueada |
| 9 | Sistema crea registro en `uma.detecciones_duplicados` | Registro creado |
| 10 | Sistema crea entrada en audit trail | Audit trail actualizado |
| 11 | Sistema emite evento `DuplicadoDetectado` | Evento emitido |
| 12 | Sistema sella evento con PQC + LTV en KIZUSHI | Evento sellado |
| 13 | Sistema notifica al coordinador del equino existente | Notificación enviada |
| 14 | Sistema notifica al coordinador del nuevo equino | Notificación enviada |
| 15 | Sistema retorna HTTP 409 Conflict a UMA-04 | Respuesta enviada |
| 16 | Sistema incrementa métricas | Métricas actualizadas |
| 17 | Sistema loguea operación en KIZUSHI audit trail | Log creado |

**Resultado:** Duplicado exacto detectado y bloqueado, coordinadores notificados, audit trail completo.

---

### 9.2. Escenario 2: Detección de Duplicado Probable con Revisión Manual

**Actor:** Sistema (triggered por UMA-04) + Revisor  
**Contexto:** Coordinador intenta vincular microchip con duplicado probable

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-6 | (Mismo que escenario 1) | — |
| 7 | Sistema identifica duplicado probable (score 0.87, entre 0.80-0.95) | Duplicado probable detectado |
| 8 | Sistema permite vinculación con flag `pending_review` | Vinculación permitida con flag |
| 9 | Sistema crea registro en `uma.detecciones_duplicados` | Registro creado |
| 10 | Sistema crea entrada en cola de revisión `uma.cola_revision_duplicados` | Entrada en cola |
| 11 | Sistema asigna a revisor disponible (round-robin) | Revisor asignado |
| 12 | Sistema notifica al revisor asignado | Notificación enviada |
| 13 | Sistema emite evento `DuplicadoProbableDetectado` | Evento emitido |
| 14 | Sistema sella evento con PQC + LTV en KIZUSHI | Evento sellado |
| 15 | Sistema retorna HTTP 201 Created con advertencia a UMA-04 | Respuesta enviada |
| 16 | Sistema inicia timer de timeout (24h para revisión) | Timer iniciado |
| 17 | Revisor abre cola de revisión | Cola abierta |
| 18 | Revisor analiza duplicado probable con score 0.87 | Análisis iniciado |
| 19 | Revisor decide "Es duplicado" | Decisión tomada |
| 20 | Revisor solicita merge de identidades | Merge solicitado |
| 21 | Sistema valida que merge es posible | Validación OK |
| 22 | Sistema ejecuta merge de identidades (atómico) | Merge ejecutado |
| 23 | Sistema actualiza referencias en todos los UCs | Referencias actualizadas |
| 24 | Sistema crea entrada en audit trail de merge | Audit trail actualizado |
| 25 | Sistema emite evento `IdentidadesFusionadas` | Evento emitido |
| 26 | Sistema sella evento con PQC + LTV en KIZUSHI | Evento sellado |
| 27 | Sistema notifica a stakeholders | Notificaciones enviadas |
| 28 | Sistema retorna HTTP 200 OK | Respuesta enviada |

**Resultado:** Duplicado probable detectado, revisado manualmente, merge ejecutado, audit trail completo.

---

### 9.3. Escenario 3: Desambiguación con Feedback al ML Model

**Actor:** Revisor  
**Contexto:** Revisor determina que no es duplicado (falso positivo)

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-16 | (Mismo que escenario 2) | — |
| 17 | Revisor abre cola de revisión | Cola abierta |
| 18 | Revisor analiza duplicado probable con score 0.83 | Análisis iniciado |
| 19 | Revisor decide "No es duplicado" (falso positivo) | Decisión tomada |
| 20 | Revisor proporciona justificación detallada | Justificación ingresada |
| 21 | Sistema valida justificación (mín 50 caracteres) | Validación OK |
| 22 | Sistema marca como "falso positivo" | Estado actualizado |
| 23 | Sistema crea entrada en audit trail de desambiguación | Audit trail actualizado |
| 24 | Sistema envía feedback al ML Model | Feedback enviado |
| 25 | Sistema actualiza dataset de entrenamiento | Dataset actualizado |
| 26 | Sistema emite evento `DesambiguacionCompletada` | Evento emitido |
| 27 | Sistema sella evento con PQC + LTV en KIZUSHI | Evento sellado |
| 28 | Sistema retorna HTTP 200 OK | Respuesta enviada |

**Resultado:** Falso positivo identificado, feedback al ML Model, dataset actualizado, audit trail completo.

---

### 9.4. Escenario 4: Fallback a Reglas Heurísticas cuando ML está Caído

**Actor:** Sistema  
**Contexto:** ML Model no disponible

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | UMA-04 solicita detección de duplicados | Request recibido |
| 2 | Sistema intenta cargar ML Model | ML Model no disponible |
| 3 | Sistema detecta que ML Model está caído | Detección de fallo |
| 4 | Sistema activa fallback a detección basada en reglas | Fallback activado |
| 5 | Sistema aplica reglas heurísticas (exact match, substring, etc.) | Reglas aplicadas |
| 6 | Sistema calcula score aproximado | Score calculado |
| 7 | Sistema continúa con flujo normal | Flujo continúa |
| 8 | Sistema loguea uso de fallback en audit trail | Log creado |
| 9 | Sistema notifica a ML Engineer | Notificación enviada |

**Resultado:** Detección continúa con reglas heurísticas, ML Engineer notificado, audit trail preservado.

---

### 9.5. Escenario 5: Reasignación Automática por Timeout

**Actor:** Sistema  
**Contexto:** Revisor no responde en 24h

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Timer de 24h expira para duplicado probable | Timeout detectado |
| 2 | Sistema reasigna duplicado a otro revisor | Reasignación ejecutada |
| 3 | Sistema notifica al nuevo revisor | Notificación enviada |
| 4 | Sistema loguea reasignación en audit trail | Log creado |
| 5 | Si 3 reasignaciones fallan, sistema escala a supervisor | Escalado ejecutado |
| 6 | Sistema notifica al supervisor | Notificación enviada |

**Resultado:** Duplicado reasignado automáticamente, supervisor notificado si necesario, audit trail completo.

---

### 9.6. Escenario 6: Ajuste Automático de Thresholds por Accuracy Bajo

**Actor:** Sistema + ML Engineer  
**Contexto:** Accuracy del ML cae por debajo de 0.90

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Sistema monitorea métricas de accuracy continuamente | Monitoreo activo |
| 2 | Sistema detecta caída de accuracy a 0.88 (< 0.90) | Detección de caída |
| 3 | Sistema ajusta thresholds automáticamente | Thresholds ajustados |
| 4 | Sistema notifica a ML Engineer | Notificación enviada |
| 5 | Sistema loguea ajuste en audit trail | Log creado |
| 6 | Si accuracy cae a < 0.80, sistema desactiva ML | ML desactivado |
| 7 | Sistema activa fallback basado en reglas | Fallback activado |
| 8 | Sistema notifica a ML Engineer y Ethics Board | Notificaciones enviadas |

**Resultado:** Thresholds ajustados automáticamente, ML desactivado si accuracy muy bajo, stakeholders notificados.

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

UC01 --> UC05 : "Detecta duplicados\nal crear"
UC02 --> UC05 : "Detecta duplicados\nal crear NN"
UC03 --> UC05 : "Detecta duplicados\nal regularizar"
UC04 --> UC05 : "Detecta duplicados\nal vincular"

UC05 --> UC01 : "Bloquea creación\nsi duplicado exacto"
UC05 --> UC02 : "Bloquea creación NN\nsi duplicado exacto"
UC05 --> UC03 : "Bloquea regularización\nsi duplicado exacto"
UC05 --> UC04 : "Bloquea vinculación\nsi duplicado exacto"

UC05 --> UC11 : "Genealogía tras\nresolución duplicados"
UC05 --> UC14 : "Búsqueda tras\nresolución duplicados"
UC05 --> UC15 : "Consulta tras\nresolución duplicados"
UC05 --> UC17 : "Pasaporte Vida tras\nresolución duplicados"
UC05 --> UC18 : "Transiciones tras\nresolución duplicados"
UC05 --> UC20 : "Legal Hold tras\nresolución duplicados"

note right of UC05
  **UC de Integridad:**
  UC05 es el sistema de
  integridad de identidad
  del ecosistema HAYATE
  Integración bidireccional
  con todos los UCs
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-01** | Bidireccional | UC05 detecta duplicados al crear equino identificado; UC01 bloquea si duplicado exacto |
| **UMA-02** | Bidireccional | UC05 detecta duplicados al crear equino NN; UC02 bloquea si duplicado exacto |
| **UMA-03** | Bidireccional | UC05 detecta duplicados al regularizar; UC03 bloquea si duplicado exacto |
| **UMA-04** | Bidireccional | UC05 detecta duplicados al vincular; UC04 bloquea si duplicado exacto |
| **UMA-06** | Consecuente | UC05 habilita registro de nacimientos tras resolver duplicados |
| **UMA-11** | Consecuente | UC05 habilita gestión de genealogía tras resolver duplicados |
| **UMA-14** | Consecuente | UC05 habilita búsqueda tras resolver duplicados |
| **UMA-15** | Consecuente | UC05 habilita consulta de perfil tras resolver duplicados |
| **UMA-17** | Consecuente | UC05 habilita Pasaporte de Vida tras resolver duplicados |
| **UMA-18** | Consecuente | UC05 habilita transiciones de estado tras resolver duplicados |
| **UMA-20** | Consecuente | UC05 habilita Legal Hold tras resolver duplicados |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-003: Integridad de identidad equina |
| **Stakeholder need** | SN-005: Sistema debe detectar y resolver duplicados |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino con integridad |
| **Business Rules** | BR-UMA-053 a BR-UMA-100 |
| **UC ID** | UMA-05 (en `04_Master_UC_Registry.md`) |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/duplicados/detectar`, etc. (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `DuplicadoDetectado`, `DuplicadoProbableDetectado`, `DuplicadoResuelto`, `IdentidadesFusionadas`, `DesambiguacionCompletada` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `DeteccionDuplicado`, `ColaRevisionDuplicados`, `MergeIdentidades`, `Desambiguacion`, `MLModel`, `MLMetric`, `Threshold` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-05-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 22, IEEE 7010, NIST AI RMF, Ley 14.346, SENASA Res. 211/2019 |
| **ADRs** | ADR-UMA-05-001 a ADR-UMA-05-010 |
| **Riesgos** | RISK-TECH-005, RISK-SEC-005, RISK-ETH-001 |

### 11.3. Matriz de Trazabilidad

| Actor | UC05 | UC05.1 | UC05.2 | UC05.3 | UC05.4 | UC05.5 | UC05.6 | UC05.7 | UC05.8 | UC05.9 | UC05.10 | UC05.11 | UC05.12 | UC05.13 | UC05.14 | UC05.15 | UC05.16 |
|-------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **Revisor** | I | — | — | — | — | — | I | I | I | — | — | — | — | — | — | — | — |
| **Coordinador** | I | I | I | — | — | — | — | — | — | — | — | — | — | I | — | — | — |
| **ML Engineer** | I | — | — | I | — | — | — | — | — | — | I | — | — | — | — | I | — |
| **Ethics Board** | I | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | I |
| **KIZUSHI** | — | — | — | — | — | — | — | — | — | S | — | — | S | — | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — |
| **UMA-01/02/03/04** | — | S | S | — | S | S | — | S | S | — | — | S | — | S | S | — | — |
| **ML Model Service** | — | S | S | S | — | — | — | — | — | — | S | — | — | — | — | S | — |
| **GPU Cluster** | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Ethics Board API** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | S |
| **SENASA** | — | S | S | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Stud Books** | — | S | S | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

---

## 12. Consideraciones de Seguridad, Privacidad y Ética en IA

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **Revisor** | OAuth 2.0 + MFA + KYC | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Coordinador** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **ML Engineer** | OAuth 2.0 + MFA + Role especial | RBAC + ABAC | KIZUSHI WORM + PQC |
| **Ethics Board** | OAuth 2.0 + MFA + Role especial | RBAC + ABAC | KIZUSHI WORM + PQC |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **HITO** | mTLS + JWT | Internal | Internal logs |
| **NOTIFY** | mTLS + JWT | Internal | Internal logs |
| **UMA-01/02/03/04** | mTLS + JWT | Internal | Internal logs |
| **ML Model Service** | mTLS + JWT + Hash verification | Internal | Internal logs |
| **GPU Cluster** | mTLS + JWT | Internal | Internal logs |
| **Ethics Board API** | mTLS + JWT | Internal | Internal logs |
| **SENASA** | API Key + OAuth 2.0 + mTLS | API scope | External logs |
| **Stud Books** | API Key + mTLS | API scope | External logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **Revisor** | Features ML, audit trail | 🔴 Crítico | ✅ Sí (explícito) |
| **Coordinador** | Detecciones, notificaciones | 🟠 Restringido | ✅ Sí |
| **ML Engineer** | ML Model, métricas, thresholds | 🔴 Crítico | ✅ Sí (explícito) |
| **Ethics Board** | Decisiones ML, métricas de fairness | 🔴 Crítico | ✅ Sí (explícito) |
| **KIZUSHI** | Audit trail, eventos sellados | 🔴 Crítico | ✅ Sí |
| **SHUGO IAM** | Actor metadata | 🟡 Confidencial | ✅ Sí |
| **HITO** | Revisor metadata | 🟡 Confidencial | ✅ Sí |
| **NOTIFY** | Email, teléfono | 🟡 Confidencial | ✅ Sí |
| **UMA-01/02/03/04** | Datos de equinos | 🟠 Restringido | ✅ Sí |
| **ML Model Service** | Features ML | 🔴 Crítico | ✅ Sí (explícito) |
| **GPU Cluster** | Features ML | 🔴 Crítico | ✅ Sí (explícito) |
| **Ethics Board API** | Decisiones ML | 🔴 Crítico | ✅ Sí (explícito) |
| **SENASA** | Microchip | 🟠 Restringido | ✅ Sí |
| **Stud Books** | UELN | 🟢 Público | ✅ Sí |

### 12.3. Ética en IA (IEEE 7010, NIST AI RMF, GDPR Art. 22)

| Principio | Implementación en UC05 | Verificación |
|-----------|------------------------|--------------|
| **Transparencia** | Explicación de score de similitud, thresholds públicos | Ethics audit |
| **Fairness** | Testing de bias por raza, edad, ubicación | Fairness test |
| **Accountability** | Revisor humano como responsable final | Ethics audit |
| **Privacy** | ZKP para features ML, encryption, data minimization | Privacy audit |
| **Safety** | Fallback a reglas heurísticas si ML falla | Safety test |
| **Security** | Adversarial testing, input validation | Security test |
| **Inclusiveness** | Revisión humana obligatoria para casos críticos | UX test |
| **Reliability** | Métricas de accuracy monitoreadas continuamente | ML metrics test |

### 12.4. Controles de Seguridad Específicos

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Autenticación** | OAuth 2.0 + MFA + KYC | UC05 (general) |
| **Autorización** | RBAC + ABAC + ReBAC | UC05.6, UC05.7, UC05.8 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | Features ML, audit trail |
| **Firma PQC** | Ed25519 + ML-DSA-65 | UC05.12 |
| **Hash de integridad ML** | SHA-512 en cada carga de modelo | UC05.3 |
| **Audit trail** | KIZUSHI WORM | UC05.9 |
| **Privacy by design** | ZKP para features ML | UC05.3 |
| **ML poisoning prevention** | Adversarial testing + input validation | UC05.3 |
| **Rate limiting** | 100 detecciones/min por tenant | UC05.1, UC05.2 |
| **Input validation** | JSON Schema + custom | UC05.1, UC05.2 |
| **Output sanitization** | PII masking | UC05.13 |
| **Secret management** | KMS + HSM | UC05.12 |
| **KYC para revisores** | Validación de identidad | UC05.6 |
| **Human oversight** | Revisión humana obligatoria | UC05.7, UC05.8 |
| **Right to appeal** | Mecanismo de apelación | UC05.7, UC05.8 |
| **Ethics Board oversight** | Revisión periódica | UC05.16 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-UC05-001: Detección en Dos Niveles (Exacto vs. Probable)

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados tiene diferentes niveles de certeza que requieren diferentes acciones.
- **Decisión:** Modelar detección en dos niveles: exacto (score > 0.95) con bloqueo automático, y probable (score 0.80-0.95) con revisión manual.
- **Consecuencias:**
  - ✅ Bloqueo automático de duplicados ciertos
  - ✅ Revisión humana de casos ambiguos
  - ✅ Balance entre automatización y supervisión humana
  - ⚠️ Requiere ML Model con alta accuracy
  - ⚠️ Necesita revisores humanos capacitados
  - ⚠️ Costo de revisión manual

### 13.2. ADR-UCD-UC05-002: ML Model con Fallback a Reglas Heurísticas

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model puede fallar o no estar disponible.
- **Decisión:** Modelar ML Model como detector principal, con fallback a reglas heurísticas cuando ML no está disponible.
- **Consecuencias:**
  - ✅ Alta accuracy con ML
  - ✅ Resiliencia ante fallos de ML
  - ✅ Continuidad del servicio
  - ⚠️ Reglas heurísticas tienen menor accuracy
  - ⚠️ Requiere mantenimiento de dos sistemas
  - ⚠️ Posible inconsistencia entre ML y reglas

### 13.3. ADR-UCD-UC05-003: Revisión Humana Obligatoria para Duplicados Probables

- **Estado**: ✅ Accepted
- **Contexto:** GDPR Art. 22 requiere supervisión humana para decisiones automatizadas significativas.
- **Decisión:** Modelar revisión humana obligatoria para todos los duplicados probables antes de cualquier acción.
- **Consecuencias:**
  - ✅ Cumplimiento GDPR Art. 22
  - ✅ Decisiones más precisas
  - ✅ Accountability clara
  - ⚠️ Requiere revisores humanos
  - ⚠️ Latencia en resolución
  - ⚠️ Costo de personal

### 13.4. ADR-UCD-UC05-004: Merge Atómico de Identidades

- **Estado**: ✅ Accepted
- **Contexto:** El merge de identidades es una operación crítica que debe ser atómica para mantener integridad.
- **Decisión:** Modelar merge como transacción atómica con rollback automático si falla.
- **Consecuencias:**
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 13.5. ADR-UCD-UC05-005: Feedback Loop para ML Model

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model necesita mejorar continuamente con feedback de revisores humanos.
- **Decisión:** Modelar feedback loop donde decisiones de revisores alimentan el entrenamiento del ML Model.
- **Consecuencias:**
  - ✅ ML Model mejora continuamente
  - ✅ Reducción de falsos positivos/negativos
  - ✅ Adaptación a casos específicos
  - ⚠️ Requiere versionado de modelos
  - ⚠️ Necesita validación de feedback
  - ⚠️ Riesgo de overfitting

### 13.6. ADR-UCD-UC05-006: Audit Trail Inmutable con PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser auditables e inmutables.
- **Decisión:** Modelar audit trail inmutable con firmas PQC + LTV en KIZUSHI WORM.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 13.7. ADR-UCD-UC05-007: Thresholds Configurables por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Diferentes tipos de identificadores tienen diferentes características y requieren diferentes thresholds.
- **Decisión:** Modelar thresholds configurables por tipo de identificador (microchip, UELN, nombre, foto, etc.).
- **Consecuencias:**
  - ✅ Optimización por tipo
  - ✅ Flexibilidad de configuración
  - ✅ Mejor accuracy
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere administración
  - ⚠️ Posible inconsistencia entre tipos

### 13.8. ADR-UCD-UC05-008: Ajuste Automático de Thresholds

- **Estado**: ✅ Accepted
- **Contexto:** Los thresholds pueden necesitar ajuste según métricas de accuracy del ML Model.
- **Decisión:** Modelar ajuste automático de thresholds basado en métricas de accuracy, precision, recall.
- **Consecuencias:**
  - ✅ Optimización continua
  - ✅ Adaptación a cambios
  - ✅ Mejor performance
  - ⚠️ Requiere monitoreo continuo
  - ⚠️ Posible oscilación
  - ⚠️ Necesita supervisión humana

### 13.9. ADR-UCD-UC05-009: Integración Bidireccional con UCs

- **Estado**: ✅ Accepted
- **Contexto:** UMA-05 debe integrarse con UMA-01, 02, 03, 04 para detección en tiempo real.
- **Decisión:** Modelar integración bidireccional: UCs llaman a UMA-05 para detección, UMA-05 notifica a UCs de bloqueos.
- **Consecuencias:**
  - ✅ Detección en tiempo real
  - ✅ Prevención de duplicados
  - ✅ Integridad del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 13.10. ADR-UCD-UC05-010: Ethics Board Oversight

- **Estado**: ✅ Accepted
- **Contexto:** El uso de ML para detección de duplicados requiere supervisión ética.
- **Decisión:** Modelar supervisión del Ethics Board con revisión periódica del ML Model y sus decisiones.
- **Consecuencias:**
  - ✅ Cumplimiento ético
  - ✅ Transparencia
  - ✅ Accountability
  - ⚠️ Requiere Ethics Board activo
  - ⚠️ Tiempo de aprobación
  - ⚠️ Costo de supervisión

---

## 14. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UCD-UC05-001** | ML Model tiene accuracy < 0.95 | 3 | 5 | 15 | Testing exhaustivo + fallback a reglas | ML Engineer |
| **RISK-UCD-UC05-002** | ML Model tiene bias | 2 | 5 | 10 | Fairness testing + Ethics Board review | ML Engineer + Ethics |
| **RISK-UCD-UC05-003** | ML poisoning attack | 2 | 5 | 10 | Adversarial testing + input validation | Security Lead |
| **RISK-UCD-UC05-004** | Falsos positivos altos | 3 | 4 | 12 | Ajuste de thresholds + revisión humana | ML Engineer |
| **RISK-UCD-UC05-005** | Falsos negativos altos | 3 | 4 | 12 | Ajuste de thresholds + detección secundaria | ML Engineer |
| **RISK-UCD-UC05-006** | ML Model no disponible | 3 | 4 | 12 | Fallback a reglas heurísticas | SRE Lead |
| **RISK-UCD-UC05-007** | Revisores humanos no disponibles | 3 | 3 | 9 | Reasignación automática + escalado | Operations Lead |
| **RISK-UCD-UC05-008** | Merge falla por inconsistencia | 2 | 5 | 10 | Rollback automático + validación previa | Architect |
| **RISK-UCD-UC05-009** | Audit trail se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-UCD-UC05-010** | Ethics Board no aprueba modelo | 2 | 5 | 10 | Revisión temprana + documentación completa | Ethics Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-05) | Requisitos que este diagrama visualiza |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (detección en creación) |
| `01_Requirements_Specification.md` (UMA-02) | UC complementario (detección en creación NN) |
| `01_Requirements_Specification.md` (UMA-03) | UC complementario (detección en regularización) |
| `01_Requirements_Specification.md` (UMA-04) | UC complementario (detección en vinculación) |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades y VOs) |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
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
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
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
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22-right-not-to-be-subject-to-automated-decision-making/ | Automated decisions |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **ISO/IEC 25010** | ISO | https://www.iso.org/standard/35733.html | Quality models |
| **ISO/IEC 24029** | ISO | https://www.iso.org/standard/74286.html | ML assessment |
| **ISO/IEC 23894** | ISO | https://www.iso.org/standard/73517.html | AI risk management |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |
| **ML Testing** | TensorFlow, PyTorch | Fairness testing |
| **Ethics Auditing** | Custom tools | Ethics Board review |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Use Case Diagram con 14 actores, 22 casos de uso (1 principal + 16 include + 5 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, 6 escenarios, casos de uso relacionados, trazabilidad, consideraciones de seguridad/privacidad/ética y 10 ADRs |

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
- **Anexo I:** GDPR Art. 22 (https://gdpr.eu/article-22-right-not-to-be-subject-to-automated-decision-making/)
- **Anexo J:** IEEE 7010 Standard (https://standards.ieee.org/standard/7010-2021.html)
- **Anexo K:** NIST AI RMF (https://www.nist.gov/artificial-intelligence-risk-management-framework)
- **Anexo L:** ISO/IEC 25010 (https://www.iso.org/standard/35733.html)
- **Anexo M:** ISO/IEC 24029 (https://www.iso.org/standard/74286.html)
- **Anexo N:** ISO/IEC 23894 (https://www.iso.org/standard/73517.html)
- **Anexo O:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo P:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo Q:** WCAG 2.1 Guidelines (https://www.w3.org/TR/WCAG21/)
- **Anexo R:** ML Model Card Template
- **Anexo S:** Fairness Testing Protocol
- **Anexo T:** Ethics Board Review Checklist

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción para la integridad de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-05. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Tech Leads, ML Engineers, Ethics Board, Legal Counsel y auditores.</i>
</div>