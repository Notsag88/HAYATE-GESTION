# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, ML Engineers, Ethics Board, UX Designers, QA Leads, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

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

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-05: Detectar y Resolver Duplicados**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model** como componente central con inference, feedback loop y versionado
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** por tipo de identificador con ajuste automático
- **Circuit breakers** para ML Model y GPU Cluster
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board con auditoría periódica
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson
9. **Modelar ML lifecycle**: Componentes específicos para ML Model, inference, feedback
10. **Modelar supervisión ética**: Componentes para Ethics Board y auditoría
11. **Modelar integración bidireccional**: Con UMA-01, 02, 03, 04
12. **Modelar fallback graceful**: A reglas heurísticas cuando ML falla

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **14 componentes Boundary** (interfaces de usuario, API, sistemas ML, sistemas externos, gobernanza)
- ✅ **28 componentes Control** (coordinadores de lógica de negocio)
- ✅ **8 componentes Entity** (aggregate root, entidades, ML Model)
- ✅ **12 componentes Value Object** (tipos, estados, scores, features)
- ✅ **14 actores** (4 primarios, 6 secundarios internos, 2 secundarios ML, 2 secundarios gobernanza)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **8 flujos de interacción** principales (uno por cada operación clave)
- ✅ **Consideraciones de seguridad, privacidad, performance y éticas**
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
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-05) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-05) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-05) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-05) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración bidireccional**: detección en tiempo real |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_AI_Ethics_Standards.md` | **Rige**: ética en IA |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC05 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Revisor, ML Engineer, Ethics Board |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebFormRevision, APIEndpoint, MLModelService_IF |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | DuplicateDetectionCoordinator, MLInferenceService |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | DeteccionDuplicado, MLModel, MergeIdentidades |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC05 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Revisor → WebFormRevision |
| **R2** | Boundary → Control | ✅ WebFormRevision → DuplicateDetectionCoordinator |
| **R3** | Control → Entity | ✅ DuplicateDetectionCoordinator → DeteccionDuplicado |
| **R4** | Control → Control | ✅ DuplicateDetectionCoordinator → MLInferenceService |
| **R5** | Entity → Entity | ✅ DeteccionDuplicado → MLModel |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC05 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC05 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC05 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC05 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC05 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC05 |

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
| **RD11** | **ML-Aware** | Componentes específicos para ML lifecycle |
| **RD12** | **Ethics-Aware** | Componentes para supervisión ética |
| **RD13** | **Human-in-the-Loop** | Componentes para revisión humana |
| **RD14** | **Two-Level Detection** | Componentes para detección exacta + probable |
| **RD15** | **Feedback Loop** | Componentes para aprendizaje continuo |
| **RD16** | **Graceful Fallback** | Componentes para fallback a reglas heurísticas |
| **RD17** | **Bidirectional Integration** | Componentes para integración con otros UCs |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Revisor`, `MLEngineer`, `EthicsBoard` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormRevision`, `APIEndpoint`, `MLModelService_IF` |
| **Control** | Sustantivo + "Coordinator/Service/Manager" | `DuplicateDetectionCoordinator`, `MLInferenceService` |
| **Entity** | Sustantivo de dominio | `DeteccionDuplicado`, `MLModel`, `MergeIdentidades` |
| **Value Object** | Sustantivo de dominio | `ScoreSimilitud`, `Features`, `DecisionML` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Boundary | Interfaces de usuario y API |
| **🟢 Verde** | Control | Lógica de coordinación |
| **🟠 Naranja** | Entity | Entidades de dominio |
| **🟣 Morado** | Value Object | Objetos de valor inmutables |
| **⚫ Negro** | Actor | Actores humanos y sistemas |
| **🔴 Rojo** | ML Component | Componentes de ML |
| **🟡 Amarillo** | Ethics Component | Componentes de ética |
| **🟤 Marrón** | Fallback Component | Componentes de fallback |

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
[ETH: IEEE 7010/NIST AI RMF]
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
| **Aggregate Root: Equino** | → Entity `Equino` + Control `DuplicateDetectionCoordinator` |
| **Entity: DeteccionDuplicado** | → Entity `DeteccionDuplicado` + Controls `DetectionService`, `ResolutionService` |
| **Entity: ColaRevisionDuplicados** | → Entity `ColaRevisionDuplicados` + Control `RevisionQueueManager` |
| **Entity: RevisionManual** | → Entity `RevisionManual` + Control `RevisionCoordinator` |
| **Entity: MergeIdentidades** | → Entity `MergeIdentidades` + Control `MergeCoordinator` |
| **Entity: Desambiguacion** | → Entity `Desambiguacion` + Control `DesambiguacionCoordinator` |
| **Entity: MLModel** | → Entity `MLModel` + Control `MLInferenceService`, `MLTrainingService` |
| **Entity: MLMetric** | → Entity `MLMetric` + Control `MLMetricsMonitor` |
| **VO: ScoreSimilitud** | → VO `ScoreSimilitud` + Control `SimilarityCalculator` |
| **VO: Features** | → VO `Features` + Control `FeatureExtractor` |
| **VO: DecisionML** | → VO `DecisionML` + Control `MLDecisionMaker` |
| **VO: DecisionHumana** | → VO `DecisionHumana` + Control `HumanDecisionValidator` |
| **VO: Threshold** | → VO `Threshold` + Control `ThresholdManager` |
| **VO: MLMetricValue** | → VO `MLMetricValue` + Control `MLMetricsCalculator` |
| **VO: ScoreConfianza** | → VO `ScoreConfianza` + Control `ConfidenceCalculator` |
| **VO: FeedbackRevisor** | → VO `FeedbackRevisor` + Control `FeedbackProcessor` |
| **VO: AuditEntry** | → VO `AuditEntry` + Control `AuditTrailManager` |
| **VO: MLEvent** | → VO `MLEvent` + Control `MLEventPublisher` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Boundaries** | 9 | 13 | 12 | 12 | **14** (+ ML Model Service, GPU Cluster, Ethics Board API) |
| **Controls** | 10 | 18 | 20 | 26 | **28** (+ MLInferenceService, MLTrainingService, MLDecisionMaker, SimilarityCalculator, FeatureExtractor, ConfidenceCalculator, FeedbackProcessor, EthicsAuditor, ThresholdManager, MLMetricsMonitor, RevisionQueueManager, RevisionCoordinator, MergeCoordinator, DesambiguacionCoordinator) |
| **Entities** | 5 | 7 | 9 | 6 | **8** (+ DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric) |
| **Value Objects** | 8 | 11 | 12 | 10 | **12** (+ ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue, ScoreConfianza, FeedbackRevisor, AuditEntry, MLEvent) |
| **Actors** | 11 | 13 | 11 | 13 | **14** (+ ML Model Service, GPU Cluster, Ethics Board API) |
| **ML Components** | 0 | 0 | 0 | 0 | **3** (ML Model Service, GPU Cluster, ML Training Service) |
| **Ethics Components** | 0 | 0 | 0 | 0 | **2** (Ethics Board API, EthicsAuditor) |
| **Fallback Components** | 0 | 0 | 0 | 0 | **1** (HeuristicRulesService) |
| **Feedback Components** | 0 | 0 | 0 | 0 | **2** (FeedbackProcessor, MLTrainingService) |
| **Two-Level Detection** | No | No | No | No | **Sí** |
| **Human Review** | No | No | No | Opcional | **Obligatorio** |
| **Ethics Oversight** | No | No | No | No | **Obligatorio** |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC05_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) — UC05: Detectar y Resolver Duplicados (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Revisor\nDuplicados" as Revisor #1976D2
actor "Coordinador\nSantuario" as Coord #1976D2
actor "ML Engineer" as MLEngineer #1976D2
actor "Ethics Board" as Ethics #795548

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM" as SHUGO #757575
actor "HITO\n(Actores + KYC)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "UMA-01/02/03/04\n(Integración UCs)" as UMA_Others #757575

' ===== ACTORES SECUNDARIOS ML =====
actor "ML Model\nService" as MLModelService #D32F2F
actor "GPU Cluster\n(Inference)" as GPU #D32F2F

' ===== ACTORES SECUNDARIOS GOBERNANZA =====
actor "Ethics Board\nAPI" as EthicsAPI #795548

' ===== BOUNDARIES =====
package "🔵 Boundaries (Interfaces)" {
    boundary "WebForm\nRevisión Duplicados" as WebForm #1976D2
    boundary "API Endpoint\n/v1/duplicados/*" as API #1976D2
    boundary "ML Model\nService Interface" as MLModel_IF #D32F2F
    boundary "GPU Cluster\nInterface" as GPU_IF #D32F2F
    boundary "Ethics Board\nAPI Interface" as Ethics_IF #795548
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
    boundary "UMA-01/02/03/04\nInterface" as UMA_IF #1976D2
    boundary "SENASA Interface\n(REST)" as SENASA_IF #1976D2
    boundary "Stud Book Interface\n(REST)" as StudBook_IF #1976D2
    boundary "FEI Interface\n(REST)" as FEI_IF #1976D2
    boundary "Job Scheduler\nInterface" as Scheduler_IF #1976D2
}

' ===== CONTROLS =====
package "🟢 Controls (Coordinadores)" {
    control "Duplicate\nDetection\nCoordinator" as DupDetCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "Owner\nValidator" as OwnerVal #388E3C
    control "Equino\nValidator" as EquinoVal #388E3C
    control "ML Inference\nService" as MLInference #D32F2F
    control "Feature\nExtractor" as FeatureExt #D32F2F
    control "Similarity\nCalculator" as SimCalc #D32F2F
    control "ML Decision\nMaker" as MLDecision #D32F2F
    control "Confidence\nCalculator" as ConfCalc #D32F2F
    control "Threshold\nManager" as ThreshMgr #388E3C
    control "Heuristic\nRules Service" as HeuristicSvc #795548
    control "Circuit\nBreaker ML" as CBML #D32F2F
    control "Revision Queue\nManager" as RevQueueMgr #388E3C
    control "Revision\nCoordinator" as RevCoord #388E3C
    control "KYC\nValidator" as KYCVal #388E3C
    control "Merge\nCoordinator" as MergeCoord #388E3C
    control "Desambiguacion\nCoordinator" as DesambCoord #388E3C
    control "Feedback\nProcessor" as FeedProc #D32F2F
    control "ML Training\nService" as MLTraining #D32F2F
    control "ML Metrics\nMonitor" as MLMetricsMon #D32F2F
    control "Ethics\nAuditor" as EthicsAuditor #795548
    control "Audit Trail\nManager" as AuditMgr #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
    control "Stakeholder\nNotifier" as StakeholderNotif #388E3C
    control "Resolution\nService" as ResolSvc #388E3C
}

' ===== ENTITIES =====
package "🟠 Entities (Dominio)" {
    entity "Equino\n(Aggregate Root)" as Equino #F57C00
    entity "DeteccionDuplicado" as Deteccion #F57C00
    entity "ColaRevisionDuplicados" as Cola #F57C00
    entity "RevisionManual" as Revision #F57C00
    entity "MergeIdentidades" as Merge #F57C00
    entity "Desambiguacion" as Desamb #F57C00
    entity "MLModel" as MLModel #D32F2F
    entity "MLMetric" as MLMetric #D32F2F
}

' ===== VALUE OBJECTS =====
package "🟣 Value Objects" {
    entity "ScoreSimilitud" as Score #7B1FA2
    entity "Features" as Features #7B1FA2
    entity "DecisionML" as DecisionML #7B1FA2
    entity "DecisionHumana" as DecisionHumana #7B1FA2
    entity "Threshold" as Threshold #7B1FA2
    entity "MLMetricValue" as MLMetricValue #7B1FA2
    entity "ScoreConfianza" as ScoreConf #7B1FA2
    entity "FeedbackRevisor" as Feedback #7B1FA2
    entity "AuditEntry" as AuditEntry #7B1FA2
    entity "MLEvent" as MLEvent #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
    entity "TipoDeteccion" as TipoDet #7B1FA2
}

' ===== RELACIONES ACTOR → BOUNDARY =====
Revisor --> WebForm : "Revisa duplicados probables"
Coord --> API : "Dispara detección"
MLEngineer --> API : "Ajusta thresholds"
Ethics --> Ethics_IF : "Audita decisiones ML"
Scheduler_IF --> RevQueueMgr : "Trigger timeout"

' ===== RELACIONES BOUNDARY → CONTROL =====
WebForm --> DupDetCoord : "Submit revisión"
API --> DupDetCoord : "Forward request"
MLModel_IF --> MLInference : "Inference"
GPU_IF --> MLInference : "Compute"
Ethics_IF --> EthicsAuditor : "Audit request"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
HITO_IF --> OwnerVal : "Validate owner"
HITO_IF --> KYCVal : "Validate KYC"
KIZUSHI_IF --> AuditMgr : "Log audit entry"
KIZUSHI_IF --> SealMgr : "Seal event"
NOTIFY_IF --> StakeholderNotif : "Send notifications"
UMA_IF --> DupDetCoord : "Trigger detection"
SENASA_IF --> FeatureExt : "Validate microchip"
StudBook_IF --> FeatureExt : "Validate UELN"
FEI_IF --> FeatureExt : "Validate FEI registry"

' ===== RELACIONES CONTROL → CONTROL =====
DupDetCoord --> AuthVal : "Validate auth"
DupDetCoord --> AuthzVal : "Validate perms"
DupDetCoord --> OwnerVal : "Validate owner"
DupDetCoord --> EquinoVal : "Validate equino"
DupDetCoord --> FeatureExt : "Extract features"
DupDetCoord --> MLInference : "Calculate similarity"
DupDetCoord --> SimCalc : "Calculate score"
DupDetCoord --> ConfCalc : "Calculate confidence"
DupDetCoord --> MLDecision : "Make decision"
DupDetCoord --> ThreshMgr : "Load thresholds"
DupDetCoord --> CBML : "Check circuit breaker"
DupDetCoord --> RevQueueMgr : "Assign reviewer"
DupDetCoord --> RevCoord : "Coordinate review"
DupDetCoord --> MergeCoord : "Execute merge"
DupDetCoord --> DesambCoord : "Execute disambiguation"
DupDetCoord --> FeedProc : "Process feedback"
DupDetCoord --> AuditMgr : "Log audit entry"
DupDetCoord --> PersistMgr : "Persist data"
DupDetCoord --> EventPub : "Publish events"
DupDetCoord --> SealMgr : "Seal events"
DupDetCoord --> StakeholderNotif : "Notify stakeholders"
DupDetCoord --> ResolSvc : "Resolve duplicate"

FeatureExt --> SimCalc : "Provide features"
SimCalc --> Score : "Calculate score"
MLInference --> MLDecision : "Provide inference"
MLDecision --> ThreshMgr : "Apply thresholds"
ThreshMgr --> Threshold : "Load threshold"
CBML --> HeuristicSvc : "Fallback to rules"
HeuristicSvc --> Score : "Calculate heuristic score"

RevQueueMgr --> RevCoord : "Assign to reviewer"
RevCoord --> KYCVal : "Validate KYC"
RevCoord --> Revision : "Execute review"
Revision --> DecisionHumana : "Record decision"
DecisionHumana --> MergeCoord : "If merge"
DecisionHumana --> DesambCoord : "If disambiguation"

MergeCoord --> Merge : "Execute merge"
Merge --> PersistMgr : "Persist merge"

DesambCoord --> Desamb : "Execute disambiguation"
Desamb --> FeedProc : "Send feedback"
FeedProc --> MLTraining : "Update training data"
MLTraining --> MLModel : "Retrain model"

MLMetricsMon --> MLMetric : "Monitor metrics"
MLMetric --> MLMetricValue : "Calculate metrics"
MLMetricValue --> ThreshMgr : "Adjust thresholds"

EthicsAuditor --> MLModel : "Audit model"
EthicsAuditor --> MLMetric : "Audit metrics"

AuditMgr --> AuditEntry : "Create entry"
AuditEntry --> Firma : "Sign with PQC"

EventPub --> MLEvent : "Publish event"

' ===== RELACIONES CONTROL → ENTITY =====
PersistMgr --> Equino : "Load/Update"
PersistMgr --> Deteccion : "Create/Update"
PersistMgr --> Cola : "Create/Update"
PersistMgr --> Revision : "Create/Update"
PersistMgr --> Merge : "Create"
PersistMgr --> Desamb : "Create"
PersistMgr --> MLModel : "Load/Update"
PersistMgr --> MLMetric : "Create"

MLInference --> MLModel : "Load model"
MLInference --> GPU : "Use GPU"

' ===== RELACIONES ENTITY → ENTITY =====
Equino --> Deteccion : "has 0..*"
Equino --> Revision : "has 0..*"
Equino --> Merge : "has 0..*"
Equino --> Desamb : "has 0..*"

Deteccion --> Score : "has score"
Deteccion --> Features : "has features"
Deteccion --> DecisionML : "has ML decision"
Deteccion --> DecisionHumana : "has human decision"
Deteccion --> Cola : "assigned to"

Revision --> DecisionHumana : "contains"
Revision --> AuditEntry : "signed with"

Merge --> AuditEntry : "signed with"

Desamb --> Feedback : "sends feedback"
Desamb --> AuditEntry : "signed with"

MLModel --> MLMetric : "has 0..*"
MLModel --> MLEvent : "emits"

' ===== RELACIONES CONTROL → ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
OwnerVal --> HITO : "Validate owner"
KYCVal --> HITO : "Validate KYC"
MLInference --> MLModelService : "Inference request"
MLInference --> GPU : "GPU compute"
EthicsAuditor --> EthicsAPI : "Audit request"
AuditMgr --> KIZUSHI : "Log audit"
SealMgr --> KIZUSHI : "Seal with PQC"
StakeholderNotif --> NOTIFY : "Send notifications"
StakeholderNotif --> UMA_Others : "Notify UCs"
ResolSvc --> UMA_Others : "Block/Allow linking"

note right of DupDetCoord
  **Control Principal:**
  Coordina todas las operaciones
  de detección y resolución
  de duplicados
end note

note right of MLInference
  **ML Inference:**
  - Carga ML Model
  - Usa GPU Cluster
  - Calcula similitud
  - Circuit breaker
  - Fallback a heurísticas
end note

note right of RevCoord
  **Revisión Humana:**
  - Valida KYC del revisor
  - Asigna duplicados
  - Gestiona timeouts
  - GDPR Art. 22 compliance
end note

note right of EthicsAuditor
  **Ethics Oversight:**
  - Audita decisiones ML
  - Verifica fairness
  - Aprueba modelos
  - IEEE 7010 compliance
end note

note right of MergeCoord
  **Merge Atómico:**
  - Transacción ACID
  - Preserva historial
  - Mantiene DID definitivo
  - Actualiza referencias
end note

note right of FeedProc
  **Feedback Loop:**
  - Procesa feedback de revisores
  - Actualiza dataset
  - Reentrena ML Model
  - Mejora continua
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 4 | Revisor, Coordinador, ML Engineer, Ethics Board |
| **Actores Secundarios Internos** | 5 | KIZUSHI, SHUGO, HITO, NOTIFY, UMA-01/02/03/04 |
| **Actores Secundarios ML** | 2 | ML Model Service, GPU Cluster |
| **Actores Secundarios Gobernanza** | 1 | Ethics Board API |
| **Actores Secundarios Externos** | 2 | SENASA, Stud Book, FEI |
| **Boundaries** | 14 | WebForm, API, ML Model Service, GPU Cluster, Ethics Board API, 10 interfaces de sistemas |
| **Controls** | 28 | DuplicateDetectionCoordinator, MLInferenceService, RevisionCoordinator, MergeCoordinator, etc. |
| **Entities** | 8 | Equino, DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric |
| **Value Objects** | 12 | ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue, etc. |
| **TOTAL** | **71** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory/Ethics |
|----|----------|------|-----------------|-----------|-----|-------------------|
| **B-001** | WebForm Revisión Duplicados | UI Web | Revisor | HTTPS + WebSocket | < 200ms render | GDPR Art. 22 |
| **B-002** | API Endpoint /v1/duplicados/* | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-003** | ML Model Service Interface | gRPC | Sistema | mTLS + Protobuf | < 300ms | IEEE 7010 |
| **B-004** | GPU Cluster Interface | CUDA/gRPC | Sistema | mTLS | < 100ms | — |
| **B-005** | Ethics Board API Interface | REST | Sistema | HTTPS + JWT | < 2000ms | IEEE 7010, NIST AI RMF |
| **B-006** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | — |
| **B-007** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | — |
| **B-008** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | — |
| **B-009** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | — |
| **B-010** | UMA-01/02/03/04 Interface | Event-driven | Sistema | Kafka + REST | < 500ms | — |
| **B-011** | SENASA Interface | REST | Sistema | HTTPS + API Key | < 2000ms | SENASA Res. 211/2019 |
| **B-012** | Stud Book Interface | REST | Sistema | HTTPS + API Key | < 2000ms | UELN Standard |
| **B-013** | FEI Interface | REST | Sistema | HTTPS + API Key | < 2000ms | FEI Regulations |
| **B-014** | Job Scheduler Interface | REST | Sistema | HTTPS + JWT | < 200ms | — |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Revisión Duplicados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para revisión manual de duplicados probables |
| **Actor Principal** | Revisor de Duplicados |
| **Flujo** | Cola de revisión + comparación lado a lado + formulario de decisión |
| **Características** | Vista comparativa, highlight de similitudes/diferencias, explicación de decisión ML, justificación obligatoria |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para ML inference) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-019 a RF-026 |
| **RNFs Relacionados** | RNF-057 a RNF-066 |
| **Ética** | GDPR Art. 22 (explicabilidad de decisiones ML) |

**Interacciones:**

```
Revisor → WebForm: Abre cola de revisión
WebForm → DuplicateDetectionCoordinator: Submit decisión
DuplicateDetectionCoordinator → WebForm: Retorna resultado (200/400/403)
WebForm → Revisor: Muestra confirmación o error
```

---

#### **B-003: ML Model Service Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | gRPC Service |
| **Responsabilidad** | Inference de ML Model para cálculo de similitud |
| **Actor Principal** | Sistema (DuplicateDetectionCoordinator → MLInferenceService) |
| **Flujo** | Cargar modelo → Extraer features → Calcular similitud → Retornar score |
| **Características** | Versionado de modelos, circuit breaker, fallback a reglas heurísticas |
| **Protocolo** | gRPC + mTLS |
| **SLA** | < 300ms |
| **Fallback** | HeuristicRulesService |
| **RFs Relacionados** | RF-003, RF-004, RF-011 |
| **RNFs Relacionados** | RNF-004, RNF-005, RNF-018 |
| **Ética** | IEEE 7010 (transparencia, fairness) |

**Interacciones:**

```
MLInferenceService → MLModelService_IF: inference(features)
MLModelService_IF → MLModelService: gRPC call
MLModelService → MLModelService_IF: ScoreSimilitud
MLModelService_IF → MLInferenceService: Resultado
```

---

#### **B-004: GPU Cluster Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | CUDA/gRPC Service |
| **Responsabilidad** | Compute para inference de ML |
| **Actor Principal** | Sistema (MLInferenceService → GPU Cluster) |
| **Flujo** | Recibir features → Ejecutar inference → Retornar resultado |
| **Características** | GPU acceleration, batch processing |
| **Protocolo** | CUDA / gRPC |
| **SLA** | < 100ms |
| **Fallback** | CPU (más lento) |
| **RFs Relacionados** | RF-003, RF-004 |
| **RNFs Relacionados** | RNF-004 |

---

#### **B-005: Ethics Board API Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | API para auditoría ética de decisiones ML |
| **Actor Principal** | Sistema (EthicsAuditor → Ethics Board API) |
| **Flujo** | Solicitar auditoría → Ethics Board revisa → Aprobar/rechazar |
| **Características** | Transparencia, fairness testing, accountability |
| **Protocolo** | HTTPS + JWT |
| **SLA** | < 2000ms |
| **Fallback** | Auditoría manual |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-047 a RNF-056 |
| **Ética** | IEEE 7010, NIST AI RMF |

**Interacciones:**

```
EthicsAuditor → Ethics_IF: POST /v1/ethics/audit
Ethics_IF → EthicsAPI: REST call
EthicsAPI → Ethics_IF: AuditResult
Ethics_IF → EthicsAuditor: Resultado
```

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory/Ethics |
|----|---------|-----------------|-----|------------------|-------------------|
| **C-001** | DuplicateDetectionCoordinator | Coordina todas las operaciones de detección y resolución | < 2500ms total | RF-001 a RF-077 | ISO 11784/11785, UELN, SENASA, IEEE 7010 |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-029 | — |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-038 | — |
| **C-004** | OwnerValidator | Valida propiedad del equino con HITO | < 100ms | RF-005 | — |
| **C-005** | EquinoValidator | Valida existencia y estado del equino | < 30ms | RF-003 | — |
| **C-006** | MLInferenceService | Ejecuta inference de ML Model | < 300ms | RF-003, RF-004 | IEEE 7010 |
| **C-007** | FeatureExtractor | Extrae features de identificadores | < 50ms | RF-003 | — |
| **C-008** | SimilarityCalculator | Calcula score de similitud | < 300ms | RF-004 | — |
| **C-009** | MLDecisionMaker | Toma decisiones basadas en ML | < 100ms | RF-003 | IEEE 7010 |
| **C-010** | ConfidenceCalculator | Calcula score de confianza | < 50ms | RF-003 | — |
| **C-011** | ThresholdManager | Gestiona thresholds configurables | < 100ms | RF-010, RF-013, RF-014 | — |
| **C-012** | HeuristicRulesService | Fallback a reglas heurísticas | < 100ms | RF-017 | — |
| **C-013** | CircuitBreakerML | Circuit breaker para ML Model | < 10ms | RF-018 | — |
| **C-014** | RevisionQueueManager | Gestiona cola de revisión | < 200ms | RF-019, RF-020 | GDPR Art. 22 |
| **C-015** | RevisionCoordinator | Coordina revisión manual | < 100ms | RF-024, RF-025, RF-026 | GDPR Art. 22 |
| **C-016** | KYCValidator | Valida KYC de revisores | < 100ms | RF-020 | — |
| **C-017** | MergeCoordinator | Coordina merge atómico | < 2000ms | RF-027 a RF-032 | — |
| **C-018** | DesambiguacionCoordinator | Coordina desambiguación | < 1000ms | RF-033 a RF-035 | — |
| **C-019** | FeedbackProcessor | Procesa feedback de revisores | < 500ms | RF-015, RF-035 | IEEE 7010 |
| **C-020** | MLTrainingService | Reentrena ML Model | Variable | RF-016 | IEEE 7010 |
| **C-021** | MLMetricsMonitor | Monitorea métricas de ML | < 100ms | RF-018 | IEEE 7010 |
| **C-022** | EthicsAuditor | Auditoría ética de decisiones ML | < 2000ms | RF-016 | IEEE 7010, NIST AI RMF |
| **C-023** | AuditTrailManager | Gestiona audit trail inmutable | < 200ms | RF-036 a RF-042 | ISO 27001 A.12 |
| **C-024** | PersistenceManager | Persiste datos en BD con ACID | < 80ms | RF-032 | — |
| **C-025** | EventPublisher | Emite eventos de dominio en Kafka | < 20ms | RF-043 a RF-053 | — |
| **C-026** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-042 | RFC 3126, RFC 3161 |
| **C-027** | StakeholderNotifier | Notifica a stakeholders | < 500ms | RF-054 a RF-059 | — |
| **C-028** | ResolutionService | Servicio de resolución de duplicados | < 2000ms | RF-027 a RF-035 | — |

### 7.2. Descripción Detallada de Controls

#### **C-001: DuplicateDetectionCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones de detección y resolución de duplicados |
| **Dependencias** | C-002 a C-028, B-001 a B-014 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-024 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-077 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-087 (todos) |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations |
| **Ethics** | IEEE 7010, NIST AI RMF, GDPR Art. 22 |

**Métodos públicos:**

```typescript
class DuplicateDetectionCoordinator {
  async detectarDuplicados(equinoId: UUID, nuevoIdentificador: Identificador, actor: ActorContext): Promise<Result<DeteccionDuplicado, Error>>;
  async resolverDuplicado(deteccionId: UUID, decision: DecisionHumana, actor: ActorContext): Promise<Result<void, Error>>;
  async ejecutarMerge(equinoPrimarioId: UUID, equinoSecundarioId: UUID, deteccionId: UUID, config: MergeConfig, actor: ActorContext): Promise<Result<MergeIdentidades, Error>>;
  async ejecutarDesambiguacion(deteccionId: UUID, justificacion: string, actor: ActorContext): Promise<Result<Desambiguacion, Error>>;
  async enviarFeedbackML(deteccionId: UUID, feedback: FeedbackRevisor, actor: ActorContext): Promise<Result<void, Error>>;
  async ajustarThresholds(tipo: TipoIdentificador, limiteExacto: number, limiteProbable: number, actor: ActorContext): Promise<Result<void, Error>>;
  async auditarDecisionesML(mlModelId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateOwner(actorDID: DID, equinoId: UUID): Promise<Result<void, Error>>;
  private async validateEquino(equinoId: UUID): Promise<Result<Equino, Error>>;
  private async extractFeatures(identificador: Identificador): Promise<Result<Features, Error>>;
  private async calculateSimilarity(features1: Features, features2: Features): Promise<Result<ScoreSimilitud, Error>>;
  private async makeMLDecision(score: ScoreSimilitud, threshold: Threshold): Promise<Result<DecisionML, Error>>;
  private async assignReviewer(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>;
  private async executeMergeAtomic(equinoPrimario: Equino, equinoSecundario: Equino, deteccionId: UUID, config: MergeConfig): Promise<Result<MergeIdentidades, Error>>;
  private async executeDisambiguation(deteccion: DeteccionDuplicado, justificacion: string): Promise<Result<Desambiguacion, Error>>;
  private async processFeedback(deteccionId: UUID, feedback: FeedbackRevisor): Promise<Result<void, Error>>;
  private async persistData(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>;
  private async publishEvents(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async notifyStakeholders(deteccion: DeteccionDuplicado): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateOwner() → HITO
4. validateEquino() → Database
5. extractFeatures() → FeatureExtractor
6. calculateSimilarity() → SimilarityCalculator + MLInferenceService
7. makeMLDecision() → MLDecisionMaker + ThresholdManager
8. [Si duplicado exacto] → Bloquear vinculación
9. [Si duplicado probable] → assignReviewer() → RevisionQueueManager
10. [Si revisión manual] → executeMerge() o executeDisambiguation()
11. persistData() → PersistenceManager (ACID transaction)
12. publishEvents() → EventPublisher (Kafka)
13. sealEvents() → SealingManager (KIZUSHI)
14. notifyStakeholders() → StakeholderNotifier + NOTIFY + UMA-01/02/03/04
15. processFeedback() → FeedbackProcessor + MLTrainingService
```

---

#### **C-006: MLInferenceService**

| Atributo | Valor |
|----------|-------|
| **Tipo** | ML Service Control |
| **Responsabilidad** | Ejecutar inference de ML Model para cálculo de similitud |
| **Dependencias** | ML Model Service Interface, GPU Cluster Interface, CircuitBreakerML, HeuristicRulesService |
| **Patrón** | Service + Circuit Breaker + Fallback |
| **RFs Relacionados** | RF-003, RF-004, RF-011 |
| **RNFs Relacionados** | RNF-004, RNF-005, RNF-018 |
| **Regulatory** | IEEE 7010 (transparencia, fairness) |

**Métodos públicos:**

```typescript
class MLInferenceService {
  async calculateSimilarity(features1: Features, features2: Features, mlModelId: UUID): Promise<Result<ScoreSimilitud, Error>>;
  async loadMLModel(mlModelId: UUID): Promise<Result<MLModel, Error>>;
  async checkCircuitBreaker(): Promise<Result<boolean, Error>>;
  async fallbackToHeuristics(features1: Features, features2: Features): Promise<Result<ScoreSimilitud, Error>>;
  
  private async executeInference(features1: Features, features2: Features, mlModel: MLModel): Promise<Result<ScoreSimilitud, Error>>;
  private async useGPU(features1: Features, features2: Features, mlModel: MLModel): Promise<Result<ScoreSimilitud, Error>>;
  private async useCPU(features1: Features, features2: Features, mlModel: MLModel): Promise<Result<ScoreSimilitud, Error>>;
}
```

---

#### **C-014: RevisionQueueManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Queue Manager Control |
| **Responsabilidad** | Gestionar cola de revisión para duplicados probables |
| **Dependencias** | HITO Interface, KYCValidator, RevisionCoordinator |
| **Patrón** | Queue + Round-Robin Assignment |
| **RFs Relacionados** | RF-019, RF-020, RF-021, RF-022, RF-023 |
| **RNFs Relacionados** | RNF-019 |
| **Regulatory** | GDPR Art. 22 (supervisión humana obligatoria) |

**Métodos públicos:**

```typescript
class RevisionQueueManager {
  async assignReviewer(deteccion: DeteccionDuplicado): Promise<Result<ColaRevisionDuplicados, Error>>;
  async reassignReviewer(colaId: UUID): Promise<Result<void, Error>>;
  async escalateToSupervisor(colaId: UUID): Promise<Result<void, Error>>;
  async checkTimeout(colaId: UUID): Promise<Result<boolean, Error>>;
  async getQueueStatus(): Promise<Result<QueueStatus, Error>>;
  
  private async findAvailableReviewer(): Promise<Result<Revisor, Error>>;
  private async validateReviewerKYC(revisorId: UUID): Promise<Result<boolean, Error>>;
  private async applyRoundRobinStrategy(): Promise<Result<Revisor, Error>>;
  private async applyLoadBalancingStrategy(): Promise<Result<Revisor, Error>>;
}
```

---

#### **C-017: MergeCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Coordinator Control |
| **Responsabilidad** | Coordinar merge atómico de identidades |
| **Dependencias** | PersistenceManager, AuditTrailManager, EventPublisher |
| **Patrón** | Coordinator + Unit of Work |
| **RFs Relacionados** | RF-027 a RF-032 |
| **RNFs Relacionados** | RNF-008 |

**Métodos públicos:**

```typescript
class MergeCoordinator {
  async executeMerge(equinoPrimario: Equino, equinoSecundario: Equino, deteccionId: UUID, config: MergeConfig, actor: ActorContext): Promise<Result<MergeIdentidades, Error>>;
  async validateMergePossible(equinoPrimario: Equino, equinoSecundario: Equino): Promise<Result<boolean, Error>>;
  async preserveHistory(equinoPrimario: Equino, equinoSecundario: Equino): Promise<Result<void, Error>>;
  async maintainDIDDefinitivo(equinoPrimario: Equino): Promise<Result<void, Error>>;
  async updateReferences(equinoPrimario: Equino, equinoSecundario: Equino): Promise<Result<number, Error>>;
  async rollbackMerge(mergeId: UUID): Promise<Result<void, Error>>;
  
  private async executeAtomicMerge(equinoPrimario: Equino, equinoSecundario: Equino, config: MergeConfig): Promise<Result<MergeIdentidades, Error>>;
  private async validateConsistency(equinoPrimario: Equino, equinoSecundario: Equino): Promise<Result<boolean, Error>>;
}
```

---

#### **C-019: FeedbackProcessor**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Processor Control |
| **Responsabilidad** | Procesar feedback de revisores para mejora continua del ML Model |
| **Dependencias** | MLTrainingService, PersistenceManager |
| **Patrón** | Processor + Feedback Loop |
| **RFs Relacionados** | RF-015, RF-035 |
| **RNFs Relacionados** | RNF-027 |
| **Ethics** | IEEE 7010 (aprendizaje continuo) |

**Métodos públicos:**

```typescript
class FeedbackProcessor {
  async processFeedback(deteccionId: UUID, feedback: FeedbackRevisor, actor: ActorContext): Promise<Result<void, Error>>;
  async updateTrainingDataset(feedback: FeedbackRevisor): Promise<Result<void, Error>>;
  async validateFeedback(feedback: FeedbackRevisor): Promise<Result<boolean, Error>>;
  async triggerRetraining(): Promise<Result<void, Error>>;
  
  private async saveFeedback(feedback: FeedbackRevisor): Promise<Result<void, Error>>;
  private async notifyMLTraining(feedback: FeedbackRevisor): Promise<Result<void, Error>>;
}
```

---

#### **C-022: EthicsAuditor**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Auditor Control |
| **Responsabilidad** | Auditar decisiones ML para cumplimiento ético |
| **Dependencias** | Ethics Board API Interface, MLModel, MLMetric |
| **Patrón** | Auditor + Compliance Checker |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-047 a RNF-056 |
| **Ethics** | IEEE 7010, NIST AI RMF, GDPR Art. 22 |

**Métodos públicos:**

```typescript
class EthicsAuditor {
  async auditMLModel(mlModelId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>;
  async auditMLDecisions(deteccionId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>;
  async verifyFairness(mlModelId: UUID): Promise<Result<FairnessReport, Error>>;
  async verifyTransparency(mlModelId: UUID): Promise<Result<TransparencyReport, Error>>;
  async verifyAccountability(mlModelId: UUID): Promise<Result<AccountabilityReport, Error>>;
  async requestEthicsBoardApproval(mlModelId: UUID): Promise<Result<void, Error>>;
  
  private async generateAuditReport(mlModelId: UUID): Promise<Result<AuditReport, Error>>;
  private async checkCompliance(mlModelId: UUID): Promise<Result<ComplianceStatus, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory/Ethics |
|----|--------|------|----------------|------------------|-------------------|
| **E-001** | Equino | Aggregate Root | ✅ Sí | RF-001 a RF-077 | ISO 11784/11785, UELN, SENASA |
| **E-002** | DeteccionDuplicado | Entity | ❌ No | RF-001 a RF-006, RF-036 a RF-042 | GDPR Art. 22 |
| **E-003** | ColaRevisionDuplicados | Entity | ❌ No | RF-019 a RF-023 | GDPR Art. 22 |
| **E-004** | RevisionManual | Entity | ❌ No | RF-024 a RF-026 | GDPR Art. 22 |
| **E-005** | MergeIdentidades | Entity | ❌ No | RF-027 a RF-032 | — |
| **E-006** | Desambiguacion | Entity | ❌ No | RF-033 a RF-035 | — |
| **E-007** | MLModel | Entity | ❌ No | RF-011 a RF-018 | IEEE 7010, NIST AI RMF |
| **E-008** | MLMetric | Entity | ❌ No | RF-018 | IEEE 7010 |

### 8.2. Descripción Detallada de Entities

#### **E-001: Equino (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones de detección y resolución de duplicados |
| **Invariantes** | INV-UC05-001 a INV-UC05-025 |
| **Relaciones** | 0..* DeteccionDuplicado, 0..* RevisionManual, 0..* MergeIdentidades, 0..* Desambiguacion |
| **RFs Relacionados** | RF-001 a RF-077 |
| **RNFs Relacionados** | RNF-001 a RNF-087 |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 22 |
| **Ethics** | IEEE 7010, NIST AI RMF |

**Métodos públicos:**

```typescript
class Equino extends AggregateRoot<EquinoProps> {
  static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>;
  detectarDuplicados(nuevoIdentificador: Identificador): Result<DeteccionDuplicado, Error>;
  resolverDuplicado(deteccionId: UUID, decision: DecisionHumana): Result<void, Error>;
  ejecutarMerge(equinoSecundarioId: UUID, config: MergeConfig): Result<MergeIdentidades, Error>;
  ejecutarDesambiguacion(deteccionId: UUID, justificacion: string): Result<Desambiguacion, Error>;
  enviarFeedbackML(deteccionId: UUID, feedback: FeedbackRevisor): Result<void, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-002: DeteccionDuplicado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una detección de duplicado entre dos equinos |
| **Invariantes** | INV-DET-001 a INV-DET-006 |
| **Relaciones** | Pertenece a 1 Equino (origen), 1 Equino (comparado), tiene 1 ScoreSimilitud, 1 Features, 1 DecisionML, 0..1 DecisionHumana, 0..1 ColaRevisionDuplicados |
| **RFs Relacionados** | RF-001 a RF-006, RF-036 a RF-042 |
| **Regulatory** | GDPR Art. 22 |

**Métodos públicos:**

```typescript
class DeteccionDuplicado extends Entity<DeteccionDuplicadoProps> {
  static crear(equinoOrigen: Equino, equinoComparado: Equino, score: ScoreSimilitud, decision: DecisionML): Result<DeteccionDuplicado, Error>;
  asignarRevisor(revisorDID: DID): Result<void, Error>;
  resolver(decision: DecisionHumana): Result<void, Error>;
  esDuplicadoExacto(): boolean;
  esDuplicadoProbable(): boolean;
  requiereRevisionManual(): boolean;
}
```

---

#### **E-007: MLModel**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un modelo de ML usado para detección de duplicados |
| **Invariantes** | INV-ML-001 a INV-ML-006 |
| **Relaciones** | 0..* MLMetric, 0..* MLEvent |
| **RFs Relacionados** | RF-011 a RF-018 |
| **RNFs Relacionados** | RNF-021 a RNF-028, RNF-045 |
| **Ethics** | IEEE 7010, NIST AI RMF |

**Métodos públicos:**

```typescript
class MLModel extends Entity<MLModelProps> {
  static crear(nombre: string, version: string, tipo: TipoMLModelEnum): Result<MLModel, Error>;
  activar(): Result<void, Error>;
  desactivar(razon: string): Result<void, Error>;
  actualizarMetricas(metricas: MLMetricValue): Result<void, Error>;
  solicitarAprobacionEthics(): Result<void, Error>;
  esActivo(): boolean;
  esAccuracyValido(): boolean;
  esFairnessValido(): boolean;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory/Ethics |
|----|-------|------|------------|------------|-------------------|
| **A-001** | Revisor de Duplicados | Primario (Humano) | Alta (diaria) | 🔴 Crítica | GDPR Art. 22 (KYC) |
| **A-002** | Coordinador de Santuario | Primario (Humano) | Media (semanal) | 🟠 Alta | — |
| **A-003** | ML Engineer | Primario (Humano) | Baja (mensual) | 🟠 Alta | IEEE 7010 |
| **A-004** | Ethics Board | Primario (Humano/Comité) | Baja (semestral) | 🔴 Crítica | IEEE 7010, NIST AI RMF |
| **A-005** | KIZUSHI | Secundario (Sistema) | Alta (por detección) | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-006** | SHUGO IAM | Secundario (Sistema) | Alta (por request) | 🔴 Crítica | — |
| **A-007** | HITO | Secundario (Sistema) | Media (por validación) | 🟠 Alta | — |
| **A-008** | NOTIFY | Secundario (Sistema) | Media (por detección/resolución) | 🟠 Alta | — |
| **A-009** | UMA-01/02/03/04 | Secundario (Sistema) | Alta (por cada operación) | 🔴 Crítica | — |
| **A-010** | ML Model Service | Secundario ML | Alta (por detección) | 🔴 Crítica | IEEE 7010 |
| **A-011** | GPU Cluster | Secundario ML | Alta (por inference) | 🟠 Alta | — |
| **A-012** | Ethics Board API | Secundario Gobernanza | Baja (por auditoría) | 🟠 Alta | IEEE 7010, NIST AI RMF |
| **A-013** | SENASA | Secundario Externo | Media (por validación) | 🟡 Media | SENASA Res. 211/2019 |
| **A-014** | Stud Books | Secundario Externo | Media (por validación) | 🟡 Media | UELN Standard |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC05 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Revisor → WebFormRevision |
| **R2** | Boundary → Control | ✅ Cumplida | WebFormRevision → DuplicateDetectionCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | DuplicateDetectionCoordinator → DeteccionDuplicado |
| **R4** | Control → Control | ✅ Cumplida | DuplicateDetectionCoordinator → MLInferenceService |
| **R5** | Entity → Entity | ✅ Cumplida | DeteccionDuplicado → MLModel |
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

title Validación de Reglas BCE — UC05 (疾風)

rectangle "✅ Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(Revisor → WebFormRevision)" as R1
    rectangle "R2: Boundary → Control\n(WebFormRevision → DuplicateDetectionCoordinator)" as R2
    rectangle "R3: Control → Entity\n(DuplicateDetectionCoordinator → DeteccionDuplicado)" as R3
    rectangle "R4: Control → Control\n(DuplicateDetectionCoordinator → MLInferenceService)" as R4
    rectangle "R5: Entity → Entity\n(DeteccionDuplicado → MLModel)" as R5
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
| **WebForm (B-001)** | RF-019 a RF-026, RF-071 a RF-077 | 23.4% |
| **API Endpoint (B-002)** | RF-001 a RF-077 | 100% |
| **ML Model Service Interface (B-003)** | RF-003, RF-004, RF-011 | 3.9% |
| **GPU Cluster Interface (B-004)** | RF-003, RF-004 | 2.6% |
| **Ethics Board API Interface (B-005)** | RF-016 | 1.3% |
| **DuplicateDetectionCoordinator (C-001)** | RF-001 a RF-077 | 100% |
| **AuthenticationValidator (C-002)** | RF-029 | 1.3% |
| **AuthorizationValidator (C-003)** | RF-038 | 1.3% |
| **OwnerValidator (C-004)** | RF-005 | 1.3% |
| **EquinoValidator (C-005)** | RF-003 | 1.3% |
| **MLInferenceService (C-006)** | RF-003, RF-004, RF-011 | 3.9% |
| **FeatureExtractor (C-007)** | RF-003 | 1.3% |
| **SimilarityCalculator (C-008)** | RF-004 | 1.3% |
| **MLDecisionMaker (C-009)** | RF-003 | 1.3% |
| **ConfidenceCalculator (C-010)** | RF-003 | 1.3% |
| **ThresholdManager (C-011)** | RF-010, RF-013, RF-014 | 3.9% |
| **HeuristicRulesService (C-012)** | RF-017 | 1.3% |
| **CircuitBreakerML (C-013)** | RF-018 | 1.3% |
| **RevisionQueueManager (C-014)** | RF-019, RF-020, RF-021, RF-022, RF-023 | 6.5% |
| **RevisionCoordinator (C-015)** | RF-024, RF-025, RF-026 | 3.9% |
| **KYCValidator (C-016)** | RF-020 | 1.3% |
| **MergeCoordinator (C-017)** | RF-027 a RF-032 | 7.8% |
| **DesambiguacionCoordinator (C-018)** | RF-033 a RF-035 | 3.9% |
| **FeedbackProcessor (C-019)** | RF-015, RF-035 | 2.6% |
| **MLTrainingService (C-020)** | RF-016 | 1.3% |
| **MLMetricsMonitor (C-021)** | RF-018 | 1.3% |
| **EthicsAuditor (C-022)** | RF-016 | 1.3% |
| **AuditTrailManager (C-023)** | RF-036 a RF-042 | 9.1% |
| **PersistenceManager (C-024)** | RF-032 | 1.3% |
| **EventPublisher (C-025)** | RF-043 a RF-053 | 14.3% |
| **SealingManager (C-026)** | RF-042 | 1.3% |
| **StakeholderNotifier (C-027)** | RF-054 a RF-059 | 7.8% |
| **ResolutionService (C-028)** | RF-027 a RF-035 | 11.7% |
| **Equino (E-001)** | RF-001 a RF-077 | 100% |
| **DeteccionDuplicado (E-002)** | RF-001 a RF-006, RF-036 a RF-042 | 15.6% |
| **ColaRevisionDuplicados (E-003)** | RF-019 a RF-023 | 6.5% |
| **RevisionManual (E-004)** | RF-024 a RF-026 | 3.9% |
| **MergeIdentidades (E-005)** | RF-027 a RF-032 | 7.8% |
| **Desambiguacion (E-006)** | RF-033 a RF-035 | 3.9% |
| **MLModel (E-007)** | RF-011 a RF-018 | 10.4% |
| **MLMetric (E-008)** | RF-018 | 1.3% |

### 11.2. Cobertura de Requisitos No Funcionales

| Componente | RNFs Cubiertos | % Cobertura |
|------------|----------------|-------------|
| **WebForm (B-001)** | RNF-057 a RNF-066 | 11.5% |
| **API Endpoint (B-002)** | RNF-001 a RNF-034 | 39.1% |
| **ML Model Service Interface (B-003)** | RNF-004, RNF-005, RNF-018 | 3.4% |
| **GPU Cluster Interface (B-004)** | RNF-004 | 1.1% |
| **Ethics Board API Interface (B-005)** | RNF-047 a RNF-056 | 11.5
| **DuplicateDetectionCoordinator (C-001)** | RNF-001 a RNF-087 | 100% |
| **AuthenticationValidator (C-002)** | RNF-037 | 1.1% |
| **AuthorizationValidator (C-003)** | RNF-038 | 1.1% |
| **MLInferenceService (C-006)** | RNF-004, RNF-005, RNF-018 | 3.4% |
| **RevisionQueueManager (C-014)** | RNF-019 | 1.1% |
| **MergeCoordinator (C-017)** | RNF-008 | 1.1% |
| **FeedbackProcessor (C-019)** | RNF-027 | 1.1% |
| **EthicsAuditor (C-022)** | RNF-047 a RNF-056 | 11.5% |
| **AuditTrailManager (C-023)** | RNF-041, RNF-081 | 2.3% |
| **PersistenceManager (C-024)** | RNF-008 | 1.1% |
| **EventPublisher (C-025)** | RNF-051 | 1.1% |
| **SealingManager (C-026)** | RNF-081, RNF-082 | 2.3% |
| **StakeholderNotifier (C-027)** | RNF-019 | 1.1% |
| **Equino (E-001)** | RNF-001 a RNF-087 | 100% |
| **DeteccionDuplicado (E-002)** | RNF-001, RNF-041 | 2.3% |
| **MLModel (E-007)** | RNF-021 a RNF-028, RNF-045 | 10.3% |

### 11.3. Cobertura de Requisitos de Ética en IA

| Componente | REs Cubiertos | % Cobertura |
|------------|---------------|-------------|
| **Ethics Board API Interface (B-005)** | RE-009, RE-010 | 10% |
| **MLInferenceService (C-006)** | RE-001, RE-019 | 10% |
| **MLDecisionMaker (C-009)** | RE-001, RE-019 | 10% |
| **RevisionCoordinator (C-015)** | RE-006, RE-007 | 10% |
| **KYCValidator (C-016)** | RE-006 | 5% |
| **FeedbackProcessor (C-019)** | RE-005, RE-008 | 10% |
| **MLTrainingService (C-020)** | RE-005, RE-014, RE-015 | 15% |
| **MLMetricsMonitor (C-021)** | RE-004, RE-020 | 10% |
| **EthicsAuditor (C-022)** | RE-002, RE-003, RE-009, RE-011, RE-012, RE-013 | 30% |
| **AuditTrailManager (C-023)** | RE-003, RE-009 | 10% |
| **MLModel (E-007)** | RE-001 a RE-020 | 100% |
| **MLMetric (E-008)** | RE-004, RE-020 | 10% |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory/Ethics |
|---------------------------------|----------------|------|-------------------|
| **Solicitar detección de duplicados** | WebForm, API | Boundary | — |
| **Validar autenticación** | AuthenticationValidator | Control | — |
| **Validar permisos** | AuthorizationValidator | Control | — |
| **Validar propietario** | OwnerValidator | Control | — |
| **Validar equino** | EquinoValidator | Control | — |
| **Cargar ML Model** | MLInferenceService | Control | IEEE 7010 |
| **Extraer features** | FeatureExtractor | Control | — |
| **Buscar similares** | SimilarityCalculator | Control | — |
| **Calcular similitud** | MLInferenceService, SimilarityCalculator | Control | IEEE 7010 |
| **Consolidar scores** | ConfidenceCalculator | Control | — |
| **Clasificar duplicado** | MLDecisionMaker, ThresholdManager | Control | IEEE 7010 |
| **Bloquear vinculación** | DuplicateDetectionCoordinator | Control | — |
| **Flaggear para revisión** | RevisionQueueManager | Control | GDPR Art. 22 |
| **Asignar revisor** | RevisionQueueManager, KYCValidator | Control | GDPR Art. 22 |
| **Revisar manualmente** | RevisionCoordinator | Control | GDPR Art. 22 |
| **Decidir acción** | RevisionCoordinator | Control | GDPR Art. 22 |
| **Ejecutar merge** | MergeCoordinator | Control | — |
| **Ejecutar desambiguación** | DesambiguacionCoordinator | Control | — |
| **Enviar feedback al ML** | FeedbackProcessor | Control | IEEE 7010 |
| **Consultar historial** | AuditTrailManager | Control | ISO 27001 A.12 |
| **Persistir en BD** | PersistenceManager | Control | — |
| **Emitir eventos** | EventPublisher | Control | — |
| **Sellar con PQC + LTV** | SealingManager | Control | RFC 3126, RFC 3161 |
| **Notificar a stakeholders** | StakeholderNotifier | Control | — |
| **Ajustar thresholds** | ThresholdManager, MLMetricsMonitor | Control | IEEE 7010 |
| **Desactivar ML** | MLTrainingService, EthicsAuditor | Control | IEEE 7010, NIST AI RMF |
| **Auditar decisiones ML** | EthicsAuditor | Control | IEEE 7010, NIST AI RMF |
| **Fallback a reglas heurísticas** | HeuristicRulesService | Control | — |
| **Reasignar revisor** | RevisionQueueManager | Control | GDPR Art. 22 |
| **Escalar a supervisor** | RevisionQueueManager | Control | — |
| **Escalar a Ethics Board** | EthicsAuditor | Control | IEEE 7010, NIST AI RMF |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 14 | 20.6% |
| **Control** | 45 | 66.2% |
| **Entity** | 9 | 13.2% |
| **TOTAL** | **68** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 15 | 22.1% |
| **Detección** | 8 | 11.8% |
| **Revisión** | 6 | 8.8% |
| **Resolución** | 8 | 11.8% |
| **ML Lifecycle** | 10 | 14.7% |
| **Persistencia** | 6 | 8.8% |
| **Notificación** | 5 | 7.4% |
| **Ética** | 5 | 7.4% |
| **Fallback** | 3 | 4.4% |
| **Otras** | 2 | 2.9% |
| **TOTAL** | **68** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | WebForm, API |
| **ValidatingAuth** | AuthenticationValidator, SHUGO Interface |
| **ValidatingPerms** | AuthorizationValidator, SHUGO Interface |
| **LoadingMLModel** | MLInferenceService, ML Model Service Interface, CircuitBreakerML |
| **FallbackHeuristico** | HeuristicRulesService |
| **ExtractingFeatures** | FeatureExtractor, SENASA/Stud Book/FEI Interfaces |
| **SearchingSimilar** | SimilarityCalculator, PersistenceManager |
| **CalculatingSimilarity** | MLInferenceService, SimilarityCalculator, GPU Cluster Interface |
| **ConsolidatingScores** | ConfidenceCalculator |
| **ClassifyingDuplicate** | MLDecisionMaker, ThresholdManager |
| **BlockingLink** | DuplicateDetectionCoordinator, PersistenceManager |
| **FlaggingForReview** | RevisionQueueManager, PersistenceManager |
| **AssigningReviewer** | RevisionQueueManager, KYCValidator, HITO Interface |
| **Reviewing** | RevisionCoordinator, WebForm |
| **Merging** | MergeCoordinator, PersistenceManager |
| **Disambiguating** | DesambiguacionCoordinator, FeedbackProcessor, PersistenceManager |
| **EscalatingSupervisor** | RevisionQueueManager, NOTIFY Interface |
| **EscalatingEthicsBoard** | EthicsAuditor, Ethics Board API Interface |
| **Timeout** | RevisionQueueManager |
| **ContinuingNormal** | DuplicateDetectionCoordinator |
| **EmittingEvents** | EventPublisher, Kafka |
| **Sealing** | SealingManager, KIZUSHI Interface |
| **Notifying** | StakeholderNotifier, NOTIFY Interface, UMA-01/02/03/04 Interface |
| **AdjustingThresholds** | ThresholdManager, MLMetricsMonitor |
| **DeactivatingML** | MLTrainingService, EthicsAuditor, NOTIFY Interface |
| **Completed** | API, NOTIFY Interface, KIZUSHI Interface |
| **Failed** | API, KIZUSHI Interface |
| **EventPending** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 22 (proceso) + 12 (detección) + 7 (ML Model) = 41 |
| **Estados cubiertos por componentes** | 41 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 3 (LoadingMLModel, ExtractingFeatures, CalculatingSimilarity) |
| **Estados éticos** | 2 (EscalatingEthicsBoard, DeactivatingML) |
| **Estados de revisión** | 4 (AssigningReviewer, Reviewing, Timeout, EscalatingSupervisor) |
| **Estados de resolución** | 2 (Merging, Disambiguating) |
| **Estados con múltiples componentes** | 18 |
| **Estados con un solo componente** | 4 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Detección de Duplicado Exacto con ML

```
Coordinador → WebForm: Solicita detección de duplicados
WebForm → API: POST /v1/duplicados/detectar
API → DuplicateDetectionCoordinator: detectarDuplicados(equinoId, nuevoIdentificador)

DuplicateDetectionCoordinator → AuthenticationValidator: validateToken(token)
AuthenticationValidator → SHUGO Interface: introspectToken(token)
SHUGO Interface → SHUGO IAM: OIDC introspection
SHUGO IAM → AuthenticationValidator: Claims válidos
AuthenticationValidator → DuplicateDetectionCoordinator: Token válido

DuplicateDetectionCoordinator → AuthorizationValidator: checkPermission(claims)
AuthorizationValidator → SHUGO Interface: evaluatePolicies(claims)
SHUGO Interface → SHUGO IAM: OPA/Rego evaluation
SHUGO IAM → AuthorizationValidator: Allow decision
AuthorizationValidator → DuplicateDetectionCoordinator: Permisos OK

DuplicateDetectionCoordinator → OwnerValidator: validateOwner(actorDID, equinoId)
OwnerValidator → HITO Interface: validateOwner(actorDID)
HITO Interface → HITO: REST call
HITO → OwnerValidator: Owner válido
OwnerValidator → DuplicateDetectionCoordinator: Propietario OK

DuplicateDetectionCoordinator → EquinoValidator: validateEquino(equinoId)
EquinoValidator → Equino: findById(equinoId)
Equino → EquinoValidator: Equino encontrado
EquinoValidator → DuplicateDetectionCoordinator: Equino válido

DuplicateDetectionCoordinator → CircuitBreakerML: checkCircuitBreaker()
CircuitBreakerML → CircuitBreakerML: checkState()
CircuitBreakerML → DuplicateDetectionCoordinator: Circuit breaker cerrado

DuplicateDetectionCoordinator → FeatureExtractor: extractFeatures(nuevoIdentificador)
FeatureExtractor → SENASA Interface: validateMicrochip(microchip)
SENASA Interface → SENASA: REST call
SENASA → FeatureExtractor: Microchip válido
FeatureExtractor → StudBook Interface: validateUELN(ueln)
StudBook Interface → StudBook: REST call
StudBook → FeatureExtractor: UELN válido
FeatureExtractor → DuplicateDetectionCoordinator: Features extraídas

DuplicateDetectionCoordinator → MLInferenceService: calculateSimilarity(features1, features2, mlModelId)
MLInferenceService → MLModelService_IF: inference(features1, features2)
MLModelService_IF → MLModelService: gRPC call
MLModelService → GPU_IF: compute(features1, features2)
GPU_IF → GPU Cluster: CUDA call
GPU Cluster → GPU_IF: Resultado
GPU_IF → MLModelService: Score
MLModelService → MLModelService_IF: ScoreSimilitud
MLModelService_IF → MLInferenceService: Score
MLInferenceService → DuplicateDetectionCoordinator: ScoreSimilitud

DuplicateDetectionCoordinator → SimilarityCalculator: calculateScore(features1, features2)
SimilarityCalculator → Score: crear(valor, tipo)
Score → SimilarityCalculator: ScoreSimilitud
SimilarityCalculator → DuplicateDetectionCoordinator: Score final

DuplicateDetectionCoordinator → ConfidenceCalculator: calculateConfidence(score)
ConfidenceCalculator → ScoreConf: crear(valor)
ScoreConf → ConfidenceCalculator: ScoreConfianza
ConfidenceCalculator → DuplicateDetectionCoordinator: Score de confianza

DuplicateDetectionCoordinator → ThresholdManager: loadThresholds(tipo)
ThresholdManager → Threshold: crear(tipo, exacto, probable)
Threshold → ThresholdManager: Threshold
ThresholdManager → DuplicateDetectionCoordinator: Thresholds cargados

DuplicateDetectionCoordinator → MLDecisionMaker: makeDecision(score, threshold)
MLDecisionMaker → DecisionML: crear(tipo, score, modelo)
DecisionML → MLDecisionMaker: DecisionML
MLDecisionMaker → DuplicateDetectionCoordinator: Decisión ML (Exacto/Probable/NoDuplicado)

alt [Score > 0.95 (Duplicado Exacto)]
    DuplicateDetectionCoordinator → DuplicateDetectionCoordinator: bloquearVinculacion()
    DuplicateDetectionCoordinator → PersistMgr: persistData(deteccion)
    PersistMgr → Deteccion: create()
    Deteccion → PersistMgr: Detección creada
    PersistMgr → DuplicateDetectionCoordinator: Datos persistidos
    
    DuplicateDetectionCoordinator → AuditMgr: logAuditEntry(actor, accion, recurso)
    AuditMgr → AuditEntry: crear(actorDID, accion, recurso)
    AuditEntry → AuditMgr: AuditEntry
    AuditMgr → KIZUSHI Interface: logAudit(entry)
    KIZUSHI Interface → KIZUSHI: gRPC call
    KIZUSHI → AuditMgr: Confirmación
    
    DuplicateDetectionCoordinator → EventPub: publishEvents(deteccion)
    EventPub → Kafka: publish(DuplicadoDetectado)
    Kafka → EventPub: Ack
    EventPub → DuplicateDetectionCoordinator: Eventos publicados
    
    DuplicateDetectionCoordinator → SealMgr: sealEvents(events)
    SealMgr → SealMgr: calculateSHA512(event)
    SealMgr → SealMgr: signWithEd25519(hash)
    SealMgr → SealMgr: signWithMLDSA65(hash)
    SealMgr → KIZUSHI Interface: getTimestamp(hash)
    KIZUSHI Interface → KIZUSHI: gRPC call
    KIZUSHI → SealMgr: Timestamp
    SealMgr → SealMgr: createLTVAarchive(hash, signatures, timestamp)
    SealMgr → KIZUSHI Interface: storeInWORM(archive)
    KIZUSHI Interface → KIZUSHI: gRPC call
    KIZUSHI → SealMgr: ltv_archive_ref
    SealMgr → DuplicateDetectionCoordinator: Eventos sellados
    
    DuplicateDetectionCoordinator → StakeholderNotif: notifyStakeholders(deteccion)
    StakeholderNotif → NOTIFY Interface: notifyCoordinator(equinoExistente)
    NOTIFY Interface → NOTIFY: Kafka message
    NOTIFY → StakeholderNotif: Ack
    StakeholderNotif → NOTIFY Interface: notifyCoordinator(equinoNuevo)
    NOTIFY Interface → NOTIFY: Kafka message
    NOTIFY → StakeholderNotif: Ack
    StakeholderNotif → UMA_IF: notifyBlocking(equinoNuevo)
    UMA_IF → UMA_Others: Event call
    UMA_Others → StakeholderNotif: Confirmación
    StakeholderNotif → DuplicateDetectionCoordinator: Stakeholders notificados
    
    DuplicateDetectionCoordinator → API: return DeteccionDuplicadoResponse
    API → WebForm: HTTP 409 Conflict + response
    WebForm → Coordinador: Muestra error "Duplicado exacto detectado"
else [0.80 <= Score <= 0.95 (Duplicado Probable)]
    DuplicateDetectionCoordinator → DuplicateDetectionCoordinator: flaggearParaRevision()
    DuplicateDetectionCoordinator → PersistMgr: persistData(deteccion)
    PersistMgr → Deteccion: create()
    Deteccion → PersistMgr: Detección creada
    PersistMgr → DuplicateDetectionCoordinator: Datos persistidos
    
    DuplicateDetectionCoordinator → RevQueueMgr: assignReviewer(deteccion)
    RevQueueMgr → HITO Interface: findAvailableReviewers()
    HITO Interface → HITO: REST call
    HITO → RevQueueMgr: Lista de revisores
    RevQueueMgr → KYCVal: validateKYC(revisor)
    KYCVal → HITO Interface: validateKYC(revisorDID)
    HITO Interface → HITO: REST call
    HITO → KYCVal: KYC válido
    KYCVal → RevQueueMgr: KYC OK
    RevQueueMgr → RevQueueMgr: applyRoundRobinStrategy()
    RevQueueMgr → Cola: create(deteccionId, revisorDID, prioridad)
    Cola → RevQueueMgr: ColaRevisionDuplicados creada
    RevQueueMgr → DuplicateDetectionCoordinator: Revisor asignado
    
    DuplicateDetectionCoordinator → AuditMgr: logAuditEntry(actor, accion, recurso)
    DuplicateDetectionCoordinator → EventPub: publishEvents(deteccion)
    EventPub → Kafka: publish(DuplicadoProbableDetectado)
    DuplicateDetectionCoordinator → SealMgr: sealEvents(events)
    DuplicateDetectionCoordinator → StakeholderNotif: notifyStakeholders(deteccion)
    StakeholderNotif → NOTIFY Interface: notifyRevisor(revisor)
    NOTIFY Interface → NOTIFY: Kafka message
    NOTIFY → StakeholderNotif: Ack
    StakeholderNotif → UMA_IF: notifyFlagging(equinoNuevo)
    UMA_IF → UMA_Others: Event call
    UMA_Others → StakeholderNotif: Confirmación
    StakeholderNotif → DuplicateDetectionCoordinator: Stakeholders notificados
    
    DuplicateDetectionCoordinator → API: return DeteccionDuplicadoResponse
    API → WebForm: HTTP 201 Created + response (con advertencia)
    WebForm → Coordinador: Muestra confirmación con advertencia de revisión pendiente
else [Score < 0.80 (No es Duplicado)]
    DuplicateDetectionCoordinator → DuplicateDetectionCoordinator: continuarFlujoNormal()
    DuplicateDetectionCoordinator → API: return DeteccionDuplicadoResponse
    API → WebForm: HTTP 201 Created + response
    WebForm → Coordinador: Muestra confirmación sin advertencias
end
```

**Duración total estimada:** ~1500ms (p50), ~2500ms (p95)

---

### 14.2. Flujo 2: Revisión Manual con Merge

```
Revisor → WebForm: Abre cola de revisión
WebForm → API: GET /v1/duplicados/cola-revision
API → DuplicateDetectionCoordinator: consultarColaRevision()
DuplicateDetectionCoordinator → RevQueueMgr: getQueueStatus()
RevQueueMgr → Cola: findByEstado('Pendiente')
Cola → RevQueueMgr: Lista de duplicados pendientes
RevQueueMgr → DuplicateDetectionCoordinator: Cola de revisión
DuplicateDetectionCoordinator → API: return ColaRevisionResponse
API → WebForm: HTTP 200 OK + response
WebForm → Revisor: Muestra cola de revisión

Revisor → WebForm: Selecciona duplicado probable
WebForm → API: GET /v1/duplicados/detecciones/{id}
API → DuplicateDetectionCoordinator: consultarDeteccion(deteccionId)
DuplicateDetectionCoordinator → PersistMgr: loadDeteccion(deteccionId)
PersistMgr → Deteccion: findById(deteccionId)
Deteccion → PersistMgr: Detección encontrada
PersistMgr → DuplicateDetectionCoordinator: Detección cargada
DuplicateDetectionCoordinator → API: return DeteccionDuplicadoResponse
API → WebForm: HTTP 200 OK + response
WebForm → Revisor: Muestra información de detección (score, features, explicación ML)

Revisor → WebForm: Analiza duplicado y decide "Es duplicado"
WebForm → API: POST /v1/duplicados/detecciones/{id}/resolver
API → DuplicateDetectionCoordinator: resolverDuplicado(deteccionId, decision)

DuplicateDetectionCoordinator → RevCoord: coordinateReview(deteccionId, decision)
RevCoord → Revision: create(deteccionId, revisorDID, decision, justificacion)
Revision → RevCoord: RevisionManual creada
RevCoord → KYCVal: validateKYC(revisorDID)
KYCVal → HITO Interface: validateKYC(revisorDID)
HITO Interface → HITO: REST call
HITO → KYCVal: KYC válido
KYCVal → RevCoord: KYC OK
RevCoord → DuplicateDetectionCoordinator: Revisión coordinada

DuplicateDetectionCoordinator → MergeCoord: executeMerge(equinoPrimario, equinoSecundario, deteccionId, config)
MergeCoord → MergeCoord: validateMergePossible(equinoPrimario, equinoSecundario)
MergeCoord → PersistMgr: executeAtomicMerge(equinoPrimario, equinoSecundario, config)
PersistMgr → Equino: update()
Equino → PersistMgr: Equino actualizado
PersistMgr → Merge: create(equinoPrimarioId, equinoSecundarioId, deteccionId, config)
Merge → PersistMgr: Merge creado
PersistMgr → DuplicateDetectionCoordinator: Merge ejecutado

DuplicateDetectionCoordinator → AuditMgr: logAuditEntry(actor, accion, recurso)
AuditMgr → AuditEntry: create(actorDID, accion, recurso)
AuditEntry → AuditMgr: AuditEntry creada
AuditMgr → KIZUSHI Interface: logAudit(entry)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → AuditMgr: Confirmación

DuplicateDetectionCoordinator → EventPub: publishEvents(merge)
EventPub → Kafka: publish(IdentidadesFusionadas)
Kafka → EventPub: Ack
EventPub → DuplicateDetectionCoordinator: Eventos publicados

DuplicateDetectionCoordinator → SealMgr: sealEvents(events)
SealMgr → KIZUSHI Interface: sealWithPQC(event)
KIZUSHI Interface → KIZUSHI: gRPC call
KIZUSHI → SealMgr: ltv_archive_ref
SealMgr → DuplicateDetectionCoordinator: Eventos sellados

DuplicateDetectionCoordinator → StakeholderNotif: notifyStakeholders(merge)
StakeholderNotif → NOTIFY Interface: notifyStakeholders(merge)
NOTIFY Interface → NOTIFY: Kafka message
NOTIFY → StakeholderNotif: Ack
StakeholderNotif → UMA_IF: notifyMerge(equinoPrimario, equinoSecundario)
UMA_IF → UMA_Others: Event call
UMA_Others → StakeholderNotif: Confirmación
StakeholderNotif → DuplicateDetectionCoordinator: Stakeholders notificados

DuplicateDetectionCoordinator → API: return MergeIdentidadesResponse
API → WebForm: HTTP 200 OK + response
WebForm → Revisor: Muestra confirmación de merge
```

**Duración total estimada:** ~2500ms (p50), ~4000ms (p95)

---

### 14.3. Flujo 3: Desambiguación con Feedback al ML Model

```
Revisor → WebForm: Analiza duplicado probable
WebForm → Revisor: Decide "No es duplicado" (falso positivo)

Revisor → WebForm: Ingresa justificación (mín 50 chars)
WebForm → API: POST /v1/duplicados/detecciones/{id}/desambiguar
API → DuplicateDetectionCoordinator: ejecutarDesambiguacion(deteccionId, justificacion)

DuplicateDetectionCoordinator → DesambCoord: executeDesambiguacion(deteccion, justificacion)
DesambCoord → Desamb: create(deteccionId, equinoOrigenId, equinoComparadoId, revisorDID, justificacion)
Desamb → DesambCoord: Desambiguacion creada
DesambCoord → DuplicateDetectionCoordinator: Desambiguación ejecutada

DuplicateDetectionCoordinator → FeedProc: processFeedback(deteccionId, feedback)
FeedProc → Feedback: create(deteccionId, decisionCorrecta, tipoFeedback, comentarios)
Feedback → FeedProc: FeedbackRevisor creado
FeedProc → MLTraining: updateTrainingDataset(feedback)
MLTraining → MLModel: actualizarDatasetEntrenamiento(feedback)
MLModel → MLTraining: Dataset actualizado
MLTraining → FeedProc: Feedback procesado
FeedProc → DuplicateDetectionCoordinator: Feedback procesado

DuplicateDetectionCoordinator → AuditMgr: logAuditEntry(actor, accion, recurso)
DuplicateDetectionCoordinator → EventPub: publishEvents(desambiguacion)
EventPub → Kafka: publish(DesambiguacionCompletada)
DuplicateDetectionCoordinator → SealMgr: sealEvents(events)
DuplicateDetectionCoordinator → StakeholderNotif: notifyStakeholders(desambiguacion)

DuplicateDetectionCoordinator → API: return DesambiguacionResponse
API → WebForm: HTTP 200 OK + response
WebForm → Revisor: Muestra confirmación de desambiguación
```

**Duración total estimada:** ~1500ms (p50), ~2500ms (p95)

---

### 14.4. Flujo 4: Fallback a Reglas Heurísticas cuando ML está Caído

```
Coordinador → WebForm: Solicita detección de duplicados
WebForm → API: POST /v1/duplicados/detectar
API → DuplicateDetectionCoordinator: detectarDuplicados(equinoId, nuevoIdentificador)

DuplicateDetectionCoordinator → CircuitBreakerML: checkCircuitBreaker()
CircuitBreakerML → CircuitBreakerML: checkState()
CircuitBreakerML → DuplicateDetectionCoordinator: Circuit breaker ABIERTO

DuplicateDetectionCoordinator → HeuristicSvc: fallbackToHeuristics(features1, features2)
HeuristicSvc → HeuristicSvc: applyExactMatch(features1, features2)
HeuristicSvc → HeuristicSvc: applySubstringMatch(features1, features2)
HeuristicSvc → HeuristicSvc: applyLevenshteinDistance(features1, features2)
HeuristicSvc → Score: crear(valor, tipo)
Score → HeuristicSvc: ScoreSimilitud
HeuristicSvc → DuplicateDetectionCoordinator: Score aproximado

DuplicateDetectionCoordinator → MLDecisionMaker: makeDecision(score, threshold)
MLDecisionMaker → DuplicateDetectionCoordinator: Decisión ML

DuplicateDetectionCoordinator → AuditMgr: logAuditEntry(actor, "FallbackHeuristico", recurso)
AuditMgr → KIZUSHI Interface: logFallback(entry)

DuplicateDetectionCoordinator → StakeholderNotif: notifyMLEngineer("MLModelNoDisponible")
StakeholderNotif → NOTIFY Interface: notifyMLEngineer()

DuplicateDetectionCoordinator → API: return DeteccionDuplicadoResponse
API → WebForm: HTTP 201 Created + response (con advertencia de fallback)
WebForm → Coordinador: Muestra confirmación con advertencia
```

**Duración total estimada:** ~1000ms (p50), ~1500ms (p95)

---

### 14.5. Flujo 5: Ajuste Automático de Thresholds por Accuracy Bajo

```
MLMetricsMon → MLMetric: loadRecentMetrics()
MLMetric → MLMetricsMon: Métricas recientes

MLMetricsMon → MLMetricsMon: checkAccuracy(mlModel)

alt [Accuracy < 0.80]
    MLMetricsMon → MLTraining: desactivarMLModel(mlModel)
    MLTraining → MLModel: desactivar("Accuracy < 0.80")
    MLModel → MLTraining: ML Model desactivado
    
    MLMetricsMon → HeuristicSvc: activateFallback()
    HeuristicSvc → HeuristicSvc: activateFallbackRules()
    
    MLMetricsMon → StakeholderNotif: notifyMLEngineer("MLModelDesactivado")
    MLMetricsMon → StakeholderNotif: notifyEthicsBoard("MLModelDesactivado")
    
    MLMetricsMon → EventPub: publishEvents(MLModelDesactivado)
    EventPub → Kafka: publish(MLModelDesactivado)
else [0.80 <= Accuracy < 0.95]
    MLMetricsMon → ThreshMgr: adjustThresholds(metrics)
    ThreshMgr → Threshold: actualizar(limiteExacto, limiteProbable)
    Threshold → ThreshMgr: Thresholds ajustados
    
    MLMetricsMon → StakeholderNotif: notifyMLEngineer("ThresholdsAjustados")
    
    MLMetricsMon → EventPub: publishEvents(ThresholdAjustado)
    EventPub → Kafka: publish(ThresholdAjustado)
else [Accuracy >= 0.95]
    MLMetricsMon → MLMetricsMon: logMetric("Accuracy OK")
end
```

**Duración total estimada:** ~100ms (p50), ~200ms (p95)

---

### 14.6. Flujo 6: Reasignación Automática por Timeout

```
Scheduler → Scheduler_IF: triggerReassignment()
Scheduler_IF → RevQueueMgr: reassignTimeoutDuplicados()

RevQueueMgr → Cola: findVencidas()
Cola → RevQueueMgr: Lista de duplicados vencidos

loop Para cada duplicado vencido
    RevQueueMgr → RevQueueMgr: checkReasignaciones(cola)
    
    alt [Reasignaciones < 3]
        RevQueueMgr → HITO Interface: findAvailableReviewer()
        HITO Interface → HITO: REST call
        HITO → RevQueueMgr: Nuevo revisor
        
        RevQueueMgr → Cola: reasignar(nuevoRevisorDID)
        Cola → RevQueueMgr: Duplicado reasignado
        
        RevQueueMgr → StakeholderNotif: notifyRevisor(nuevoRevisor)
        StakeholderNotif → NOTIFY Interface: notifyRevisor()
    else [Reasignaciones >= 3]
        RevQueueMgr → RevQueueMgr: escalateToSupervisor(cola)
        
        RevQueueMgr → StakeholderNotif: notifySupervisor(cola)
        StakeholderNotif → NOTIFY Interface: notifySupervisor()
    end
end

RevQueueMgr → AuditMgr: logAuditEntry("ReasignacionAutomatica")
```

**Duración total estimada:** ~500ms (p50), ~1000ms (p95)

---

### 14.7. Flujo 7: Auditoría Ética del ML Model

```
Ethics → Ethics_IF: POST /v1/ethics/audit
Ethics_IF → EthicsAuditor: auditMLModel(mlModelId)

EthicsAuditor → MLModel: loadMLModel(mlModelId)
MLModel → EthicsAuditor: ML Model cargado

EthicsAuditor → EthicsAuditor: verifyFairness(mlModel)
EthicsAuditor → MLMetric: loadRecentMetrics()
MLMetric → EthicsAuditor: Métricas recientes

EthicsAuditor → EthicsAuditor: verifyTransparency(mlModel)
EthicsAuditor → EthicsAuditor: verifyAccountability(mlModel)

EthicsAuditor → EthicsAuditor: generateAuditReport(mlModel)
EthicsAuditor → AuditEntry: create(actorDID, "AuditoriaEtica", mlModelId)
AuditEntry → EthicsAuditor: AuditEntry creada

alt [Cumple estándares]
    EthicsAuditor → MLModel: solicitarAprobacionEthics()
    MLModel → EthicsAuditor: ML Model aprobado
    
    EthicsAuditor → StakeholderNotif: notifyMLEngineer("MLModelAprobado")
else [No cumple estándares]
    EthicsAuditor → MLTraining: desactivarMLModel(mlModel)
    MLTraining → MLModel: desactivar("No cumple estándares éticos")
    
    EthicsAuditor → StakeholderNotif: notifyMLEngineer("MLModelRechazado")
end

EthicsAuditor → EthicsAuditor: publishTransparencyReport()

EthicsAuditor → Ethics_IF: return AuditReport
Ethics_IF → Ethics: HTTP 200 OK + AuditReport
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

### 14.8. Flujo 8: Feedback Loop para Mejora Continua del ML

```
FeedProc → Feedback: loadPendingFeedbacks()
Feedback → FeedProc: Lista de feedbacks pendientes

loop Para cada feedback
    FeedProc → FeedProc: processFeedback(feedback)
    FeedProc → MLTraining: updateTrainingDataset(feedback)
    MLTraining → MLModel: actualizarDatasetEntrenamiento(feedback)
    MLModel → MLTraining: Dataset actualizado
    MLTraining → FeedProc: Feedback procesado
    
    FeedProc → PersistMgr: saveFeedback(feedback)
    PersistMgr → Feedback: update()
    Feedback → PersistMgr: Feedback actualizado
end

MLTraining → MLTraining: checkRetrainingNeeded()

alt [Retraining needed]
    MLTraining → MLModel: iniciarReentrenamiento()
    MLModel → MLTraining: Reentrenamiento iniciado
    
    MLTraining → StakeholderNotif: notifyMLEngineer("ReentrenamientoIniciado")
else [No retraining needed]
    MLTraining → MLTraining: logMetric("No requiere reentrenamiento")
end
```

**Duración total estimada:** ~1000ms (p50), ~2000ms (p95)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Componente

| Componente | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|------------|----------------------|----------------------------|
| **WebForm (B-001)** | Input validation, CSRF tokens, HTTPS | XSS, CSRF |
| **API Endpoint (B-002)** | Rate limiting, WAF, JWT validation, PQC signatures | DoS, spoofing, tampering |
| **ML Model Service Interface (B-003)** | mTLS, hash verification, input validation | Spoofing, ML poisoning |
| **GPU Cluster Interface (B-004)** | mTLS, access control | Spoofing, tampering |
| **Ethics Board API Interface (B-005)** | mTLS, JWT, access control | Spoofing, tampering |
| **AuthenticationValidator (C-002)** | Token validation, MFA check | Spoofing |
| **AuthorizationValidator (C-003)** | RBAC + ABAC + ReBAC, SoD check | Elevation of privilege |
| **MLInferenceService (C-006)** | Hash verification, input validation, circuit breaker | ML poisoning, tampering |
| **FeatureExtractor (C-007)** | Input sanitization, format validation | Injection, tampering |
| **SimilarityCalculator (C-008)** | Database constraints, parameterized queries | SQL injection, tampering |
| **RevisionQueueManager (C-014)** | KYC validation, access control | Spoofing, elevation of privilege |
| **KYCValidator (C-016)** | HITO integration, KYC check | Spoofing |
| **MergeCoordinator (C-017)** | ACID transactions, optimistic locking | Tampering, race conditions |
| **FeedbackProcessor (C-019)** | Input validation, access control | Injection, tampering |
| **EthicsAuditor (C-022)** | Audit trail, access control, PQC signatures | Tampering, repudiation |
| **AuditTrailManager (C-023)** | Append-only enforcement, PQC signatures | Tampering, repudiation |
| **PersistenceManager (C-024)** | ACID transactions, encryption at rest | Tampering |
| **EventPublisher (C-025)** | Idempotency keys, at-least-once delivery | Repudiation |
| **SealingManager (C-026)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **StakeholderNotifier (C-027)** | Notification encryption, access control | Information disclosure |
| **Equino (E-001)** | Invariantes de dominio, versionado | Tampering |
| **DeteccionDuplicado (E-002)** | Invariantes de dominio, inmutabilidad | Tampering |
| **MLModel (E-007)** | Hash verification, version control, Ethics approval | ML poisoning, tampering |

### 15.2. Privacidad por Componente

| Componente | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|------------|------------------|----------------------|------------------------|
| **WebForm (B-001)** | Datos del revisor, decisiones | 🟡 Confidencial | Input validation, encryption in transit |
| **API Endpoint (B-002)** | Todos los datos del request | 🟠 Restringido | PII masking in logs, encryption |
| **ML Model Service Interface (B-003)** | Features ML | 🔴 Crítico | ZKP, encryption at rest |
| **FeatureExtractor (C-007)** | Features de identificadores | 🔴 Crítico | ZKP, encryption at rest |
| **RevisionCoordinator (C-015)** | Decisiones de revisores, justificaciones | 🔴 Crítico | PII encryption, access control |
| **KYCValidator (C-016)** | KYC data de revisores | 🔴 Crítico | PII encryption, minimal disclosure |
| **FeedbackProcessor (C-019)** | Feedback de revisores | 🟠 Restringido | Encryption at rest |
| **EthicsAuditor (C-022)** | Auditorías éticas | 🔴 Crítico | Access control, audit trail |
| **AuditTrailManager (C-023)** | Audit trail completo | 🔴 Crítico | PQC signatures, WORM storage |
| **PersistenceManager (C-024)** | Todos los datos | 🟠 Restringido | Encryption at rest, access control |
| **EventPublisher (C-025)** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **SealingManager (C-026)** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **StakeholderNotifier (C-027)** | Notificaciones | 🟡 Confidencial | Encryption, minimal disclosure |
| **DeteccionDuplicado (E-002)** | Datos de detección | 🟠 Restringido | Encryption at rest, access control |
| **RevisionManual (E-004)** | Decisiones y justificaciones | 🔴 Crítico | PII encryption, access control |
| **MLModel (E-007)** | Features ML, métricas | 🔴 Crítico | ZKP, encryption at rest |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Componentes Afectados |
|---------|----------------|----------------------|
| **Autenticación** | OAuth 2.0 + MFA | B-001, B-002, C-002 |
| **Autorización** | RBAC + ABAC + ReBAC | C-003 |
| **KYC para revisores** | HITO integration | C-016 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | E-001 a E-008 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | C-026, E-004 |
| **ZKP para features ML** | Zero-Knowledge Proofs | C-007, E-007 |
| **Audit trail** | KIZUSHI WORM | C-023, B-007 |
| **Rate limiting** | Per tenant + endpoint | B-002 |
| **Input validation** | JSON Schema + custom | C-007, C-019 |
| **Output sanitization** | PII masking | C-027, B-001 |
| **Secret management** | KMS + HSM | C-026 |
| **Mass assignment prevention** | DTOs estrictos | B-002 |
| **BOLA prevention** | RLS + tenant validation | E-001 a E-008 |
| **Optimistic locking** | Version field | C-017, E-002 |
| **Append-only enforcement** | Triggers en BD | C-023, E-004 |
| **ML poisoning prevention** | Adversarial testing + input validation | C-006, C-007 |
| **Circuit breakers** | Resilience4j | C-013 |
| **Human oversight** | Revisión humana obligatoria | C-015, E-004 |
| **Right to appeal** | Mecanismo de apelación | C-015, E-004 |
| **Ethics Board oversight** | Auditoría periódica | C-022, B-005 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, FEI | C-007, B-011, B-012, B-013 |
| **Ethics compliance** | IEEE 7010, NIST AI RMF, GDPR Art. 22 | C-006, C-009, C-015, C-022 |

---

## 16. Consideraciones de Performance

### 16.1. Latencia por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **WebForm (B-001)** | 100ms | 200ms | 300ms | < 200ms render |
| **API Endpoint (B-002)** | 50ms | 100ms | 200ms | < 200ms |
| **ML Model Service Interface (B-003)** | 150ms | 280ms | 300ms | < 300ms |
| **GPU Cluster Interface (B-004)** | 50ms | 90ms | 100ms | < 100ms |
| **Ethics Board API Interface (B-005)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **SHUGO Interface (B-006)** | 5ms | 10ms | 20ms | < 50ms |
| **KIZUSHI Interface (B-007)** | 100ms | 180ms | 200ms | < 200ms |
| **HITO Interface (B-008)** | 50ms | 90ms | 100ms | < 100ms |
| **NOTIFY Interface (B-009)** | 200ms | 400ms | 500ms | < 500ms async |
| **UMA-01/02/03/04 Interface (B-010)** | 200ms | 400ms | 500ms | < 500ms |
| **SENASA Interface (B-011)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **Stud Book Interface (B-012)** | 1200ms | 1800ms | 2000ms | < 2000ms |
| **FEI Interface (B-013)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **Job Scheduler Interface (B-014)** | 100ms | 180ms | 200ms | < 200ms |
| **DuplicateDetectionCoordinator (C-001)** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **AuthenticationValidator (C-002)** | 5ms | 10ms | 20ms | < 50ms |
| **AuthorizationValidator (C-003)** | 20ms | 40ms | 50ms | < 50ms |
| **OwnerValidator (C-004)** | 50ms | 90ms | 100ms | < 100ms |
| **EquinoValidator (C-005)** | 20ms | 25ms | 30ms | < 30ms |
| **MLInferenceService (C-006)** | 250ms | 450ms | 500ms | < 500ms |
| **FeatureExtractor (C-007)** | 25ms | 45ms | 50ms | < 50ms |
| **SimilarityCalculator (C-008)** | 250ms | 450ms | 500ms | < 500ms |
| **MLDecisionMaker (C-009)** | 50ms | 90ms | 100ms | < 100ms |
| **ConfidenceCalculator (C-010)** | 25ms | 45ms | 50ms | < 50ms |
| **ThresholdManager (C-011)** | 50ms | 90ms | 100ms | < 100ms |
| **HeuristicRulesService (C-012)** | 50ms | 90ms | 100ms | < 100ms |
| **CircuitBreakerML (C-013)** | 5ms | 8ms | 10ms | < 10ms |
| **RevisionQueueManager (C-014)** | 100ms | 180ms | 200ms | < 200ms |
| **RevisionCoordinator (C-015)** | 50ms | 90ms | 100ms | < 100ms |
| **KYCValidator (C-016)** | 50ms | 90ms | 100ms | < 100ms |
| **MergeCoordinator (C-017)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DesambiguacionCoordinator (C-018)** | 500ms | 900ms | 1000ms | < 1000ms |
| **FeedbackProcessor (C-019)** | 250ms | 450ms | 500ms | < 500ms |
| **MLTrainingService (C-020)** | Variable | Variable | Variable | Variable |
| **MLMetricsMonitor (C-021)** | 50ms | 90ms | 100ms | < 100ms |
| **EthicsAuditor (C-022)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager (C-023)** | 100ms | 180ms | 200ms | < 200ms |
| **PersistenceManager (C-024)** | 60ms | 75ms | 80ms | < 80ms |
| **EventPublisher (C-025)** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager (C-026)** | 300ms | 450ms | 500ms | < 500ms |
| **StakeholderNotifier (C-027)** | 300ms | 450ms | 500ms | < 500ms |
| **ResolutionService (C-028)** | 1500ms | 2200ms | 2500ms | < 2500ms |

### 16.2. Bottlenecks Identificados

| Bottleneck | Componente | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **ML Model inference** | C-006 | Cómputo intensivo | GPU Cluster + caching | ML Engineer |
| **Búsqueda de similares** | C-008 | Query compleja en BD | Índices optimizados + caching | DBA Lead |
| **Merge atómico** | C-017 | Transacción compleja | Optimistic locking + retry | Architect |
| **Sellado PQC** | C-026 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones múltiples** | C-027 | Múltiples destinos | Batch notifications | Integration Lead |
| **Feedback loop** | C-019 | Actualización de dataset | Async + queue | ML Engineer |
| **Auditoría ética** | C-022 | Proceso humano | Workflow optimizado | Ethics Lead |
| **Revisión manual** | C-015 | Proceso humano | UI optimizada + capacitación | UX Designer |

### 16.3. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de autenticación** | C-002 | -80% latencia | SHUGO token cache |
| **Cache de ML Model** | C-006 | -50% latencia | ML Model cache (5 min TTL) |
| **Cache de features** | C-007 | -80% latencia | Redis cache (1h TTL) |
| **Cálculo de similitud en paralelo** | C-008 | -50% latencia | Fork 5 tipos de similitud |
| **GPU inference** | C-006 | -90% latencia | GPU Cluster dedicado |
| **Batch processing para detección** | C-001 | -60% latencia | Procesar múltiples identificadores en lote |
| **Persistencia en paralelo** | C-024 | -20% latencia | Batch inserts |
| **Emisión asíncrona** | C-025 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | C-026 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | C-027 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | C-013 | Previene cascading failures | Resilience4j |
| **Fallback a reglas heurísticas** | C-012 | No bloquea | Reglas locales |

---

## 17. Consideraciones Regulatorias, de Compliance y Éticas

### 17.1. Componentes Regulatorios

| Componente | Regulación | Requisito | Implementación |
|------------|-----------|-----------|----------------|
| **FeatureExtractor (C-007)** | ISO 11784/11785, UELN Standard | Formato de identificadores | Validadores específicos por tipo |
| **SENASA Interface (B-011)** | SENASA Res. 211/2019 | Validación oficial de microchips | SENASA API integration |
| **Stud Book Interface (B-012)** | UELN Standard | Validación oficial de UELN | Stud Book API integration |
| **FEI Interface (B-013)** | FEI Regulations | Validación oficial de registros FEI | FEI API integration |
| **AuditTrailManager (C-023)** | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers |
| **SealingManager (C-026)** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |
| **StakeholderNotifier (C-027)** | SENASA Res. 211/2019 | Notificación de cambios | SENASA/Stud Book/FEI API calls |
| **RevisionCoordinator (C-015)** | GDPR Art. 22 | Supervisión humana obligatoria | Revisión manual obligatoria |
| **EthicsAuditor (C-022)** | IEEE 7010, NIST AI RMF | Auditoría ética | Auditoría periódica |

### 17.2. Componentes Éticos

| Componente | Principio Ético | Implementación |
|------------|-----------------|----------------|
| **MLInferenceService (C-006)** | Transparencia | Explicación de score de similitud |
| **MLDecisionMaker (C-009)** | Explicabilidad | Explicación de decisiones ML |
| **MLMetricsMonitor (C-021)** | Fairness | Monitoreo de métricas de fairness |
| **RevisionCoordinator (C-015)** | Accountability | Revisor humano como responsable final |
| **FeatureExtractor (C-007)** | Privacy | ZKP para features ML |
| **HeuristicRulesService (C-012)** | Safety | Fallback a reglas heurísticas |
| **CircuitBreakerML (C-013)** | Security | Circuit breaker para ML Model |
| **KYCValidator (C-016)** | Inclusiveness | Revisión humana obligatoria |
| **MLMetricsMonitor (C-021)** | Reliability | Monitoreo continuo de métricas |
| **EthicsAuditor (C-022)** | Ética completa | Auditoría ética periódica |

### 17.3. Compliance Checklist

| Requisito | Componente | Verificación |
|-----------|-----------|--------------|
| **ISO 11784/11785: Microchip válido** | FeatureExtractor (C-007) | Unit test |
| **UELN Standard: UELN válido** | FeatureExtractor (C-007) | Unit test |
| **SENASA Res. 211/2019: Validación oficial** | SENASA Interface (B-011) | Integration test |
| **FEI Regulations: Validación oficial** | FEI Interface (B-013) | Integration test |
| **Trazabilidad completa** | AuditTrailManager (C-023) | Compliance audit |
| **GDPR Art. 22: Supervisión humana** | RevisionCoordinator (C-015) | Ethics audit |
| **GDPR Art. 25: Privacy by design** | FeatureExtractor (C-007) | Privacy audit |
| **GDPR Art. 30: ROPA** | AuditTrailManager (C-023), SealingManager (C-026) | Compliance audit |
| **GDPR Art. 32: Seguridad** | SealingManager (C-026), PersistenceManager (C-024) | Security audit |
| **IEEE 7010: Well-being metrics** | MLInferenceService (C-006), MLDecisionMaker (C-009), EthicsAuditor (C-022) | Ethics audit |
| **NIST AI RMF: Risk management** | CircuitBreakerML (C-013), HeuristicRulesService (C-012), EthicsAuditor (C-022) | Ethics audit |
| **RFC 3126: Long-Term Validation** | SealingManager (C-026) | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager (C-026) | Crypto audit |
| **W3C DID Core: Identidad descentralizada** | EventPublisher (C-025) | W3C compliance |
| **ISO 27001: Gestión de seguridad** | Todos los componentes | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos los componentes | External audit |
| **Ley 14.346: Bienestar animal** | AuditTrailManager (C-023) | Legal audit |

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

| Componente | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|------------|-----|------|-----|--------|------|---------|-------|
| **WebForm (B-001)** | RF-019 a RF-026, RF-071 a RF-077 | RNF-057 a RNF-066 | RE-006, RE-007 | BR-UMA-066 a BR-073 | POST/GET/PATCH/DELETE /v1/duplicados/* | — | UMA-05-T-E-01 |
| **API Endpoint (B-002)** | RF-001 a RF-077 | RNF-001 a RNF-034 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | UMA-05-T-I-01 |
| **ML Model Service Interface (B-003)** | RF-003, RF-004, RF-011 | RNF-004, RNF-005, RNF-018 | RE-001, RE-019 | BR-UMA-058 | ML Model Service gRPC | — | UMA-05-T-ML-01 |
| **GPU Cluster Interface (B-004)** | RF-003, RF-004 | RNF-004 | — | BR-UMA-058 | GPU Cluster CUDA/gRPC | — | UMA-05-T-ML-02 |
| **Ethics Board API Interface (B-005)** | RF-016 | RNF-047 a RNF-056 | RE-002, RE-003, RE-009, RE-010, RE-011, RE-012, RE-013 | BR-UMA-100 | Ethics Board API REST | — | UMA-05-T-ETH-01 |
| **DuplicateDetectionCoordinator (C-001)** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | UMA-05-T-I-01 |
| **AuthenticationValidator (C-002)** | RF-029 | RNF-037 | — | — | SHUGO KAGI | — | UMA-05-T-S-01 |
| **AuthorizationValidator (C-003)** | RF-038 | RNF-038 | — | — | SHUGO TORII | — | UMA-05-T-S-02 |
| **OwnerValidator (C-004)** | RF-005 | RNF-030 | — | — | HITO | — | UMA-05-T-I-02 |
| **EquinoValidator (C-005)** | RF-003 | RNF-031 | — | BR-UMA-019 | POST/GET/PATCH/DELETE /v1/duplicados/* | — | UMA-05-T-U-01 |
| **MLInferenceService (C-006)** | RF-003, RF-004, RF-011 | RNF-004, RNF-005, RNF-018 | RE-001, RE-019 | BR-UMA-058 | ML Model Service gRPC | — | UMA-05-T-ML-03 |
| **FeatureExtractor (C-007)** | RF-003 | RNF-004 | RE-004 | BR-UMA-058 | SENASA, Stud Book, FEI APIs | — | UMA-05-T-ML-04 |
| **SimilarityCalculator (C-008)** | RF-004 | RNF-004 | RE-001 | BR-UMA-055 | ML Model Service gRPC | — | UMA-05-T-U-02 |
| **MLDecisionMaker (C-009)** | RF-003 | RNF-001 | RE-001, RE-019 | BR-UMA-055 | — | — | UMA-05-T-ML-05 |
| **ConfidenceCalculator (C-010)** | RF-003 | RNF-001 | RE-001 | BR-UMA-055 | — | — | UMA-05-T-U-03 |
| **ThresholdManager (C-011)** | RF-010, RF-013, RF-014 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | PUT /v1/duplicados/config/thresholds | ThresholdAjustado | UMA-05-T-AD-01 |
| **HeuristicRulesService (C-012)** | RF-017 | RNF-017 | — | BR-UMA-064 | — | — | UMA-05-T-ML-06 |
| **CircuitBreakerML (C-013)** | RF-018 | RNF-018 | — | BR-UMA-065 | — | — | UMA-05-T-ML-07 |
| **RevisionQueueManager (C-014)** | RF-019, RF-020, RF-021, RF-022, RF-023 | RNF-019 | RE-006 | BR-UMA-066 a BR-070 | GET /v1/duplicados/cola-revision | — | UMA-05-T-I-03 |
| **RevisionCoordinator (C-015)** | RF-024, RF-025, RF-026 | RNF-057, RNF-058, RNF-059 | RE-006, RE-007 | BR-UMA-071 a BR-073 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto | UMA-05-T-I-04 |
| **KYCValidator (C-016)** | RF-020 | RNF-046 | RE-006 | BR-UMA-067 | HITO | — | UMA-05-T-S-03 |
| **MergeCoordinator (C-017)** | RF-027 a RF-032 | RNF-008 | RE-003, RE-009 | BR-UMA-074 a BR-079 | POST /v1/duplicados/merge | IdentidadesFusionadas | UMA-05-T-I-05 |
| **DesambiguacionCoordinator (C-018)** | RF-033 a RF-035 | RNF-008, RNF-027 | RE-005, RE-007 | BR-UMA-080 a BR-082 | POST /v1/duplicados/desambiguar | DesambiguacionCompletada | UMA-05-T-I-06 |
| **FeedbackProcessor (C-019)** | RF-015, RF-035 | RNF-027 | RE-005, RE-008 | BR-UMA-062, BR-082 | POST /v1/duplicados/feedback | — | UMA-05-T-ML-08 |
| **MLTrainingService (C-020)** | RF-016 | RNF-021 a RNF-028 | RE-005, RE-014, RE-015 | BR-UMA-063 | — | — | UMA-05-T-ML-09 |
| **MLMetricsMonitor (C-021)** | RF-018 | RNF-021 a RNF-028 | RE-004, RE-020 | BR-UMA-065 | GET /v1/duplicados/metrics/ml | — | UMA-05-T-ML-10 |
| **EthicsAuditor (C-022)** | RF-016 | RNF-047 a RNF-056 | RE-002, RE-003, RE-009, RE-011, RE-012, RE-013 | BR-UMA-100 | Ethics Board API | — | UMA-05-T-ETH-02 |
| **AuditTrailManager (C-023)** | RF-036 a RF-042 | RNF-041, RNF-081, RNF-082 | RE-003, RE-009 | BR-UMA-083 a BR-088 | GET /v1/duplicados/audit-trail | — | UMA-05-T-I-07 |
| **PersistenceManager (C-024)** | RF-032 | RNF-008 | — | — | — | — | UMA-05-T-I-08 |
| **EventPublisher (C-025)** | RF-043 a RF-053 | RNF-051 | — | — | Kafka | Todos | UMA-05-T-I-09 |
| **SealingManager (C-026)** | RF-042 | RNF-081, RNF-082 | — | BR-UMA-088 | KIZUSHI | EventSealed | UMA-05-T-I-10 |
| **StakeholderNotifier (C-027)** | RF-054 a RF-059 | RNF-019 | RE-010 | BR-UMA-089 a BR-093 | NOTIFY, SENASA, Stud Book, FEI, UMA-01/02/03/04 | — | UMA-05-T-I-11 |
| **ResolutionService (C-028)** | RF-027 a RF-035 | RNF-008 | RE-003, RE-005, RE-007, RE-009 | BR-UMA-074 a BR-082 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada | UMA-05-T-I-12 |
| **Equino (E-001)** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | UMA-05-T-* |
| **DeteccionDuplicado (E-002)** | RF-001 a RF-006, RF-036 a RF-042 | RNF-001, RNF-041 | — | BR-UMA-053 a BR-056, BR-083 a BR-088 | POST /v1/duplicados/detectar | DuplicadoDetectado, DuplicadoProbableDetectado | UMA-05-T-I-13 |
| **ColaRevisionDuplicados (E-003)** | RF-019 a RF-023 | RNF-019 | RE-006 | BR-UMA-066 a BR-070 | GET /v1/duplicados/cola-revision | — | UMA-05-T-I-14 |
| **RevisionManual (E-004)** | RF-024 a RF-026 | RNF-041, RNF-046, RNF-057, RNF-058, RNF-059 | RE-006, RE-007 | BR-UMA-071 a BR-073 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto | UMA-05-T-I-15 |
| **MergeIdentidades (E-005)** | RF-027 a RF-032 | RNF-008 | RE-003, RE-009 | BR-UMA-074 a BR-079 | POST /v1/duplicados/merge | IdentidadesFusionadas | UMA-05-T-I-16 |
| **Desambiguacion (E-006)** | RF-033 a RF-035 | RNF-008, RNF-027 | RE-005, RE-007 | BR-UMA-080 a BR-082 | POST /v1/duplicados/desambiguar | DesambiguacionCompletada | UMA-05-T-I-17 |
| **MLModel (E-007)** | RF-011 a RF-018 | RNF-021 a RNF-028, RNF-045 | RE-001 a RE-020 | BR-UMA-058 a BR-065 | PUT /v1/duplicados/config/thresholds | MLModelDesactivado, ThresholdAjustado | UMA-05-T-ML-* |
| **MLMetric (E-008)** | RF-018 | RNF-021 a RNF-028 | RE-004, RE-020 | BR-UMA-065 | GET /v1/duplicados/metrics/ml | — | UMA-05-T-ML-10 |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-UC05-001: Orchestrator Pattern con DuplicateDetectionCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de detección y resolución de duplicados tiene múltiples operaciones (detección, revisión, merge, desambiguación, feedback) con dependencias complejas, incluyendo ML Model, revisión humana, y supervisión ética.
- **Decisión:** Usar DuplicateDetectionCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-UC05-002: Separación de ML Services en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de ML (inference, feature extraction, similarity calculation, decision making, confidence calculation) son responsabilidades distintas con diferentes SLAs y requisitos éticos.
- **Decisión:** Separar en múltiples ML Services independientes (MLInferenceService, FeatureExtractor, SimilarityCalculator, MLDecisionMaker, ConfidenceCalculator) en lugar de un solo ML Service.
- **Consecuencias:**
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento ético explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-UC05-003: Managers Separados para Cada Operación de Resolución

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de resolución (merge, desambiguación, feedback) tienen responsabilidades y validaciones distintas.
- **Decisión:** Modelar cada operación de resolución como un Manager separado (MergeCoordinator, DesambiguacionCoordinator, FeedbackProcessor).
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 19.4. ADR-RD-UC05-004: RevisionQueueManager y RevisionCoordinator como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La revisión manual tiene dos fases: asignación en cola y ejecución de la revisión, con requisitos éticos específicos (GDPR Art. 22).
- **Decisión:** Modelar RevisionQueueManager (asignación) y RevisionCoordinator (ejecución) como controls separados con responsabilidad exclusiva de revisión manual.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Revisión manual confiable
  - ✅ Cumplimiento GDPR Art. 22
  - ⚠️ Dos controles que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita timeout handling

### 19.5. ADR-RD-UC05-005: EthicsAuditor como Control Dedicado para Supervisión Ética

- **Estado**: ✅ Accepted
- **Contexto:** El uso de ML para detección de duplicados requiere supervisión ética con auditoría periódica.
- **Decisión:** Modelar EthicsAuditor como control separado con responsabilidad exclusiva de auditoría ética.
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento ético garantizado
  - ✅ Transparencia y accountability
  - ⚠️ Requiere Ethics Board activo
  - ⚠️ Tiempo de aprobación
  - ⚠️ Costo de supervisión

### 19.6. ADR-RD-UC05-006: CircuitBreakerML y HeuristicRulesService para Fallback Graceful

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model puede fallar o no estar disponible, pero la detección de duplicados no debe bloquearse.
- **Decisión:** Implementar CircuitBreakerML para detectar fallos de ML y HeuristicRulesService como fallback a reglas heurísticas.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de ML
  - ✅ Continuidad del servicio
  - ✅ Mejor experiencia de usuario
  - ⚠️ Menor accuracy con reglas heurísticas
  - ⚠️ Requiere mantenimiento de reglas heurísticas
  - ⚠️ Necesita monitoring de uso de fallback

### 19.7. ADR-RD-UC05-007: FeedbackProcessor y MLTrainingService para Feedback Loop

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model necesita mejorar continuamente con feedback de revisores humanos.
- **Decisión:** Modelar FeedbackProcessor (procesamiento de feedback) y MLTrainingService (reentrenamiento) como controls separados con responsabilidad exclusiva de feedback loop.
- **Consecuencias:**
  - ✅ ML Model mejora continuamente
  - ✅ Reducción de falsos positivos/negativos
  - ✅ Adaptación a casos específicos
  - ⚠️ Requiere versionado de modelos
  - ⚠️ Necesita validación de feedback
  - ⚠️ Riesgo de overfitting

### 19.8. ADR-RD-UC05-008: AuditTrailManager como Control Dedicado para Audit Trail Inmutable

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser auditables e inmutables para compliance regulatorio y ético.
- **Decisión:** Modelar AuditTrailManager como control separado con responsabilidad exclusiva de gestión de audit trail inmutable.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2, IEEE 7010
  - ✅ Trazabilidad legal y ética
  - ⚠️ Storage adicional para audit trail
  - ⚠️ Complejidad de queries de audit trail
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 19.9. ADR-RD-UC05-009: ThresholdManager y MLMetricsMonitor para Ajuste Automático

- **Estado**: ✅ Accepted
- **Contexto:** Los thresholds pueden necesitar ajuste según métricas de accuracy del ML Model, y las métricas deben monitorearse continuamente.
- **Decisión:** Modelar ThresholdManager (gestión de thresholds) y MLMetricsMonitor (monitoreo de métricas) como controls separados con responsabilidad exclusiva de ajuste automático.
- **Consecuencias:**
  - ✅ Optimización continua
  - ✅ Adaptación a cambios
  - ✅ Mejor performance
  - ⚠️ Requiere monitoreo continuo
  - ⚠️ Posible oscilación
  - ⚠️ Necesita supervisión humana

### 19.10. ADR-RD-UC05-010: StakeholderNotifier con Fan-out de Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** La detección y resolución de duplicados requiere notificaciones a múltiples stakeholders (coordinadores, revisores, ML Engineer, Ethics Board, UMA-01/02/03/04).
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
| **RISK-RD-UC05-001** | DuplicateDetectionCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-UC05-002** | ML Model Service no disponible | 3 | 5 | 15 | Circuit breaker + fallback a reglas heurísticas | ML Engineer + SRE Lead |
| **RISK-RD-UC05-003** | GPU Cluster no disponible | 2 | 4 | 8 | Fallback a CPU (más lento) + alerting | SRE Lead |
| **RISK-RD-UC05-004** | Ethics Board no responde en timeout | 2 | 5 | 10 | Escalado automático + backup approvers | Ethics Lead |
| **RISK-RD-UC05-005** | Revisores humanos no disponibles | 3 | 3 | 9 | Reasignación automática + escalado a supervisor | Operations Lead |
| **RISK-RD-UC05-006** | Merge falla por inconsistencia | 2 | 5 | 10 | Validación previa + rollback automático | Architect |
| **RISK-RD-UC05-007** | Feedback loop no mejora ML Model | 3 | 4 | 12 | Monitoreo de métricas + reentrenamiento manual | ML Engineer |
| **RISK-RD-UC05-008** | Audit trail se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-RD-UC05-009** | ML poisoning attack | 2 | 5 | 10 | Adversarial testing + input validation + hash verification | Security Lead |
| **RISK-RD-UC05-010** | Thresholds mal configurados | 3 | 3 | 9 | Testing exhaustivo + monitoreo + supervisión humana | ML Engineer |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Revisor** | `:Revisor` | Actor lifeline |
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **ML Engineer** | `:MLEngineer` | Actor lifeline |
| **Ethics Board** | `:EthicsBoard` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API Endpoint** | `:API_Endpoint` | Boundary lifeline |
| **ML Model Service Interface** | `:MLModelService_IF` | Boundary lifeline |
| **GPU Cluster Interface** | `:GPU_IF` | Boundary lifeline |
| **Ethics Board API Interface** | `:Ethics_IF` | Boundary lifeline |
| **DuplicateDetectionCoordinator** | `:DupDetCoord` | Control lifeline |
| **AuthenticationValidator** | `:AuthVal` | Control lifeline |
| **AuthorizationValidator** | `:AuthzVal` | Control lifeline |
| **OwnerValidator** | `:OwnerVal` | Control lifeline |
| **EquinoValidator** | `:EquinoVal` | Control lifeline |
| **MLInferenceService** | `:MLInference` | Control lifeline |
| **FeatureExtractor** | `:FeatureExt` | Control lifeline |
| **SimilarityCalculator** | `:SimCalc` | Control lifeline |
| **MLDecisionMaker** | `:MLDecision` | Control lifeline |
| **ConfidenceCalculator** | `:ConfCalc` | Control lifeline |
| **ThresholdManager** | `:ThreshMgr` | Control lifeline |
| **HeuristicRulesService** | `:HeuristicSvc` | Control lifeline |
| **CircuitBreakerML** | `:CBML` | Control lifeline |
| **RevisionQueueManager** | `:RevQueueMgr` | Control lifeline |
| **RevisionCoordinator** | `:RevCoord` | Control lifeline |
| **KYCValidator** | `:KYCVal` | Control lifeline |
| **MergeCoordinator** | `:MergeCoord` | Control lifeline |
| **DesambiguacionCoordinator** | `:DesambCoord` | Control lifeline |
| **FeedbackProcessor** | `:FeedProc` | Control lifeline |
| **MLTrainingService** | `:MLTraining` | Control lifeline |
| **MLMetricsMonitor** | `:MLMetricsMon` | Control lifeline |
| **EthicsAuditor** | `:EthicsAuditor` | Control lifeline |
| **AuditTrailManager** | `:AuditMgr` | Control lifeline |
| **PersistenceManager** | `:PersistMgr` | Control lifeline |
| **EventPublisher** | `:EventPub` | Control lifeline |
| **SealingManager** | `:SealMgr` | Control lifeline |
| **StakeholderNotifier** | `:StakeholderNotif` | Control lifeline |
| **ResolutionService** | `:ResolSvc` | Control lifeline |
| **Equino** | `:Equino` | Entity lifeline |
| **DeteccionDuplicado** | `:Deteccion` | Entity lifeline |
| **ColaRevisionDuplicados** | `:Cola` | Entity lifeline |
| **RevisionManual** | `:Revision` | Entity lifeline |
| **MergeIdentidades** | `:Merge` | Entity lifeline |
| **Desambiguacion** | `:Desamb` | Entity lifeline |
| **MLModel** | `:MLModel` | Entity lifeline |
| **MLMetric** | `:MLMetric` | Entity lifeline |
| **SHUGO IAM** | `:SHUGO_IAM` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |
| **UMA-01/02/03/04** | `:UMA_Others` | System lifeline |
| **ML Model Service** | `:MLModelService` | System lifeline |
| **GPU Cluster** | `:GPU` | System lifeline |
| **Ethics Board API** | `:EthicsAPI` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **Stud Book** | `:StudBook` | System lifeline |
| **FEI** | `:FEI` | System lifeline |
| **Kafka** | `:Kafka` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Revisor | WebForm | `abrirColaRevision()` | Sync |
| WebForm | API | `GET /v1/duplicados/cola-revision` | Sync |
| API | DupDetCoord | `consultarColaRevision()` | Sync |
| DupDetCoord | RevQueueMgr | `getQueueStatus()` | Sync |
| RevQueueMgr | Cola | `findByEstado('Pendiente')` | Sync |
| Cola | RevQueueMgr | `listaDuplicados` | Sync |
| RevQueueMgr | DupDetCoord | `ColaRevisionResponse` | Sync |
| DupDetCoord | API | `ColaRevisionResponse` | Sync |
| API | WebForm | `HTTP 200 OK + response` | Sync |
| WebForm | Revisor | `mostrarColaRevision()` | Sync |
| Revisor | WebForm | `seleccionarDuplicado(deteccionId)` | Sync |
| WebForm | API | `GET /v1/duplicados/detecciones/{id}` | Sync |
| API | DupDetCoord | `consultarDeteccion(deteccionId)` | Sync |
| DupDetCoord | PersistMgr | `loadDeteccion(deteccionId)` | Sync |
| PersistMgr | Deteccion | `findById(deteccionId)` | Sync |
| Deteccion | PersistMgr | `deteccion` | Sync |
| PersistMgr | DupDetCoord | `DeteccionDuplicado` | Sync |
| DupDetCoord | API | `DeteccionDuplicadoResponse` | Sync |
| API | WebForm | `HTTP 200 OK + response` | Sync |
| WebForm | Revisor | `mostrarDeteccion()` | Sync |
| Revisor | WebForm | `decidirAccion(deteccionId, decision)` | Sync |
| WebForm | API | `POST /v1/duplicados/detecciones/{id}/resolver` | Sync |
| API | DupDetCoord | `resolverDuplicado(deteccionId, decision)` | Sync |
| DupDetCoord | RevCoord | `coordinateReview(deteccionId, decision)` | Sync |
| RevCoord | Revision | `create(deteccionId, revisorDID, decision, justificacion)` | Sync |
| Revision | RevCoord | `RevisionManual` | Sync |
| RevCoord | KYCVal | `validateKYC(revisorDID)` | Sync |
| KYCVal | HITO | `validateKYC(revisorDID)` | Sync |
| HITO | KYCVal | `KYC válido` | Sync |
| KYCVal | RevCoord | `KYC OK` | Sync |
| RevCoord | DupDetCoord | `Revision coordinada` | Sync |
| DupDetCoord | MergeCoord | `executeMerge(equinoPrimario, equinoSecundario, deteccionId, config)` | Sync |
| MergeCoord | MergeCoord | `validateMergePossible(equinoPrimario, equinoSecundario)` | Sync |
| MergeCoord | PersistMgr | `executeAtomicMerge(equinoPrimario, equinoSecundario, config)` | Sync |
| PersistMgr | Equino | `update()` | Sync |
| Equino | PersistMgr | `Equino actualizado` | Sync |
| PersistMgr | Merge | `create(equinoPrimarioId, equinoSecundarioId, deteccionId, config)` | Sync |
| Merge | PersistMgr | `Merge creado` | Sync |
| PersistMgr | DupDetCoord | `Merge ejecutado` | Sync |
| DupDetCoord | AuditMgr | `logAuditEntry(actor, accion, recurso)` | Sync |
| AuditMgr | AuditEntry | `create(actorDID, accion, recurso)` | Sync |
| AuditEntry | AuditMgr | `AuditEntry creada` | Sync |
| AuditMgr | KIZUSHI | `logAudit(entry)` | Sync |
| KIZUSHI | AuditMgr | `Confirmación` | Sync |
| DupDetCoord | EventPub | `publishEvents(merge)` | Sync |
| EventPub | Kafka | `publish(IdentidadesFusionadas)` | Async |
| Kafka | EventPub | `ack` | Async |
| EventPub | DupDetCoord | `Eventos publicados` | Sync |
| DupDetCoord | SealMgr | `sealEvents(events)` | Sync |
| SealMgr | KIZUSHI | `sealWithPQC(event)` | Sync |
| KIZUSHI | SealMgr | `ltv_archive_ref` | Sync |
| SealMgr | DupDetCoord | `Eventos sellados` | Sync |
| DupDetCoord | StakeholderNotif | `notifyStakeholders(merge)` | Sync |
| StakeholderNotif | NOTIFY | `notifyStakeholders(merge)` | Async |
| NOTIFY | StakeholderNotif | `ack` | Async |
| StakeholderNotif | UMA_Others | `notifyMerge(equinoPrimario, equinoSecundario)` | Async |
| UMA_Others | StakeholderNotif | `Confirmación` | Async |
| StakeholderNotif | DupDetCoord | `Stakeholders notificados` | Sync |
| DupDetCoord | API | `MergeIdentidadesResponse` | Sync |
| API | WebForm | `HTTP 200 OK + response` | Sync |
| WebForm | Revisor | `mostrarConfirmacionMerge()` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **alt** | Alternativa | Score > 0.95 / 0.80-0.95 / < 0.80 | MLDecisionMaker, ThresholdManager |
| **alt** | Alternativa | Decisión revisor: merge / desambiguación / escalado | RevisionCoordinator |
| **alt** | Alternativa | ML Model disponible / no disponible | CircuitBreakerML, HeuristicRulesService |
| **alt** | Alternativa | Merge posible / no posible | MergeCoordinator |
| **alt** | Alternativa | Ethics Board aprueba / rechaza | EthicsAuditor |
| **alt** | Alternativa | Accuracy >= 0.95 / 0.80-0.95 / < 0.80 | MLMetricsMonitor, ThresholdManager, MLTrainingService |
| **alt** | Alternativa | Reasignaciones < 3 / >= 3 | RevisionQueueManager |
| **alt** | Alternativa | Feedback positivo / negativo / neutral | FeedbackProcessor |
| **loop** | Bucle | Para cada duplicado vencido | RevisionQueueManager |
| **loop** | Bucle | Para cada feedback pendiente | FeedbackProcessor |
| **loop** | Bucle | Para cada identificador en batch | DuplicateDetectionCoordinator |
| **par** | Paralelo | Cálculo de similitud multi-tipo | SimilarityCalculator |
| **par** | Paralelo | Notificaciones multi-stakeholder | StakeholderNotifier |
| **par** | Paralelo | Sellado criptográfico paralelo | SealingManager |
| **par** | Paralelo | Validaciones regulatorias en paralelo | FeatureExtractor |
| **break** | Excepción | Error de BD | PersistenceManager |
| **critical** | Región crítica | Transacción ACID | PersistenceManager |
| **opt** | Opcional | Notificación a SENASA | StakeholderNotifier |
| **opt** | Opcional | Notificación a Stud Book | StakeholderNotifier |
| **opt** | Opcional | Notificación a FEI | StakeholderNotifier |
| **opt** | Opcional | Notificación a Ethics Board | StakeholderNotifier |
| **opt** | Opcional | Justificación para desambiguación | DesambiguacionCoordinator |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-05) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | Actividades mapeadas a componentes |
| `04_Initial_Domain_Model.md` (UMA-05) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-05) | Estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | Integración bidireccional |
| `07_Sequence_Diagram.md` | Evoluciona a interacciones dinámicas |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad en componentes |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI, GDPR) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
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
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Robustness Diagram con 14 Boundaries, 28 Controls, 8 Entities, 12 Value Objects, 14 actores, reglas BCE validadas, 3 matrices de trazabilidad, 8 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias/éticas, 10 ADRs y 10 riesgos |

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
- **Anexo M:** IEEE 7010 Standard (Well-being Metrics for AI)
- **Anexo N:** NIST AI RMF (AI Risk Management Framework)
- **Anexo O:** GDPR Art. 22 (Automated Decision-Making)
- **Anexo P:** ISO 11784/11785 Standard
- **Anexo Q:** UELN Standard (WAHO)
- **Anexo R:** SENASA Resolución 211/2019
- **Anexo S:** FEI Regulations
- **Anexo T:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo U:** GDPR - Protección de Datos
- **Anexo V:** ISO 27001 - Gestión de Seguridad
- **Anexo W:** SOC 2 Type II - Controles de Seguridad

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-05. Acceso obligatorio para Domain Architects, Tech Leads, ML Engineers, Ethics Board, Legal Counsel, Compliance Officers y desarrolladores.</i>
</div>