# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, ML Engineers, Ethics Board, QA Leads, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ISO/IEC/IEEE 29148, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Secuencia](#3-principios-de-diseño-del-diagrama-de-secuencia)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Diagrama de Secuencia Principal: Detección de Duplicado Exacto](#5-diagrama-de-secuencia-principal-detección-de-duplicado-exacto)
- [6. Diagrama de Secuencia Principal: Detección de Duplicado Probable](#6-diagrama-de-secuencia-principal-detección-de-duplicado-probable)
- [7. Diagramas de Secuencia de Flujos Alternativos](#7-diagramas-de-secuencia-de-flujos-alternativos)
- [8. Diagramas de Secuencia de Flujos de Excepción](#8-diagramas-de-secuencia-de-flujos-de-excepción)
- [9. Descripción Detallada de Mensajes](#9-descripción-detallada-de-mensajes)
- [10. Matriz de Mensajes vs. Requisitos](#10-matriz-de-mensajes-vs-requisitos)
- [11. Matriz de Mensajes vs. Actividades](#11-matriz-de-mensajes-vs-actividades)
- [12. Matriz de Mensajes vs. Estados](#12-matriz-de-mensajes-vs-estados)
- [13. Consideraciones de Concurrencia](#13-consideraciones-de-concurrencia)
- [14. Consideraciones de Performance](#14-consideraciones-de-performance)
- [15. Consideraciones de Seguridad y Privacidad](#15-consideraciones-de-seguridad-y-privacidad)
- [16. Consideraciones Regulatorias, de Compliance y Éticas](#16-consideraciones-regulatorias-de-compliance-y-éticas)
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs del Diagrama](#18-adrs-del-diagrama)
- [19. Riesgos Específicos](#19-riesgos-específicos)
- [20. Evolución hacia el Final Class Design](#20-evolución-hacia-el-final-class-design)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Sequence Diagram** modela formalmente las **interacciones dinámicas entre objetos** del caso de uso **UMA-05: Detectar y Resolver Duplicados** a lo largo del tiempo, utilizando el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (alt, loop, par, break, critical, opt), los **timelines de performance** y las **secuencias de mensajes** para todos los flujos principales, alternativos y de excepción, con énfasis en las particularidades únicas de este UC:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model inference** con GPU Cluster y circuit breakers
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** con ajuste automático
- **Circuit breakers** para ML Model y GPU Cluster
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board con auditoría periódica
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los 71 componentes BCE interactúan en el tiempo
2. **Documentar mensajes**: Especificar nombre, parámetros, retorno y tipo (sync/async) de cada mensaje
3. **Modelar fragmentos de interacción**: alt (alternativas), loop (bucles), par (paralelo), break (excepción), critical (región crítica), opt (opcional)
4. **Validar arquitectura**: Verificar que los componentes del Robustness Diagram pueden cumplir todos los flujos
5. **Servir de base**: Para el diseño final de clases y la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Identificar bottlenecks**: Puntos de alta latencia o complejidad
8. **Documentar concurrencia**: Mensajes paralelos y sincronización
9. **Especificar performance**: Timings y SLAs por mensaje
10. **Servir como contrato**: Entre frontend, backend, ML engineering, ethics y legal
11. **Modelar ML lifecycle**: Inference, feedback, retraining
12. **Modelar supervisión ética**: Auditoría, aprobación, transparencia

### 1.3. Alcance

Este documento cubre:

- ✅ **8 diagramas de secuencia principales** (detección exacta, detección probable, revisión manual con merge, desambiguación con feedback, fallback ML, ajuste automático thresholds, reasignación por timeout, auditoría ética)
- ✅ **6 diagramas de secuencia de flujos alternativos** (merge parcial, escalado supervisor, desactivación automática ML, feedback loop, reintento con circuit breaker, exportación audit trail)
- ✅ **16 diagramas de secuencia de flujos de excepción**
- ✅ **180+ mensajes** documentados con nombre, parámetros, retorno y tipo
- ✅ **35 fragmentos de interacción** (alt, loop, par, break, critical, opt)
- ✅ **60+ lifelines** (actores, boundaries, controls, entities, sistemas externos)
- ✅ **3 matrices de trazabilidad** (mensajes vs. requisitos, actividades, estados)
- ✅ **Consideraciones de concurrencia** con mensajes paralelos
- ✅ **Consideraciones de performance** con timings por mensaje
- ✅ **Consideraciones de seguridad y privacidad** por mensaje
- ✅ **Consideraciones regulatorias, de compliance y éticas** (ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22, IEEE 7010, NIST AI RMF)
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos
- ✅ **Evolución** hacia el Final Class Design

### 1.4. No Alcance

- ❌ Implementación de código (→ repositorio de código)
- ❌ Diagrama de comunicación (→ opcional, no requerido)
- ❌ Diagrama de timing (→ opcional, no requerido)
- ❌ Diagrama de interacción general (→ cubierto por Activity Diagram)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-05) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | **Refina**: actividades en mensajes secuenciales |
| `04_Initial_Domain_Model.md` (UMA-05) | **Complementa**: entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-05) | **Complementa**: estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-05) | **Refina**: componentes BCE en lifelines |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración bidireccional**: detección en tiempo real |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_AI_Ethics_Standards.md` | **Rige**: ética en IA |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC05 |
|----------|--------------|-------------|
| **Lifeline** | Línea punteada vertical | Representa un objeto/actor en el tiempo |
| **Activation Bar** | Rectángulo delgado en lifeline | Período de actividad del
| **Message (Sync)** | Línea sólida con flecha cerrada | Llamada síncrona con espera de respuesta |
| **Message (Async)** | Línea sólida con flecha abierta | Llamada asíncrona sin espera |
| **Reply Message** | Línea punteada con flecha abierta | Respuesta a un mensaje síncrono |
| **Create Message** | Línea con flecha abierta a objeto | Creación de nuevo objeto |
| **Destroy Message** | Línea con X en objeto | Destrucción de objeto |
| **Self Message** | Línea que vuelve al mismo objeto | Llamada interna |
| **Fragment (alt)** | Rectángulo con [condición] | Comportamiento alternativo |
| **Fragment (loop)** | Rectángulo con [condición de bucle] | Comportamiento repetitivo |
| **Fragment (par)** | Rectángulo con líneas punteadas | Comportamiento paralelo |
| **Fragment (break)** | Rectángulo con [condición de ruptura] | Excepción que rompe el flujo |
| **Fragment (critical)** | Rectángulo con región crítica | Transacción atómica |
| **Fragment (opt)** | Rectángulo con [condición opcional] | Comportamiento opcional |
| **Fragment (ref)** | Rectángulo con referencia | Referencia a otro diagrama |
| **Note** | Rectángulo con esquina doblada | Anotación adicional |
| **Constraint** | Texto entre llaves {} | Restricción de tiempo o condición |

### 2.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Lifeline Actor** | `:ActorName` | `:Revisor` |
| **Lifeline Boundary** | `:BoundaryName` | `:WebForm` |
| **Lifeline Control** | `:ControlName` | `:DupDetCoord` |
| **Lifeline Entity** | `:EntityName` | `:Deteccion` |
| **Lifeline System** | `:SystemName` | `:MLModelService` |
| **Message Sync** | `methodName(param): returnType` | `detectarDuplicados(equinoId): Result<Deteccion>` |
| **Message Async** | `methodName(param)` | `publishEvent(event)` |
| **Fragment alt** | `[condition]` | `[score > 0.95]` |
| **Fragment loop** | `[condition, min..max]` | `[retry, 1..3]` |
| **Fragment par** | `parallel` | — |
| **Timing** | `{time constraint}` | `{< 500ms}` |

### 2.3. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **SD1** | **Complete** | Todos los flujos documentados |
| **SD2** | **Consistent** | Notación UML estándar |
| **SD3** | **Traceable** | Cada mensaje trazable a requisitos |
| **SD4** | **Performant** | Timings y SLAs documentados |
| **SD5** | **Secure** | Consideraciones de seguridad por mensaje |
| **SD6** | **Readable** | Diagramas legibles y bien organizados |
| **SD7** | **Maintainable** | Fácil de actualizar |
| **SD8** | **Testable** | Mensajes verificables con tests |
| **SD9** | **Implementable** | Mapeable directamente a código |
| **SD10** | **Validated** | Validado con stakeholders |
| **SD11** | **Ethics-Aware** | Flujos éticos modelados explícitamente |
| **SD12** | **ML-Aware** | Ciclo de vida de ML modelado |
| **SD13** | **Human-in-the-Loop** | Revisión humana obligatoria |
| **SD14** | **Two-Level Detection** | Detección exacta + probable |
| **SD15** | **Feedback Loop** | Aprendizaje continuo del ML |
| **SD16** | **Graceful Fallback** | Fallback a reglas heurísticas |
| **SD17** | **Bidirectional Integration** | Integración con otros UCs |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Reglas de Construcción

| Regla | Descripción | Aplicación en UC05 |
|-------|-------------|-------------------|
| **R1** | Cada mensaje debe tener nombre único | MSG-001 a MSG-180+ |
| **R2** | Mensajes síncronos deben tener respuesta | `detectarDuplicados` → `Result<Deteccion>` |
| **R3** | Mensajes asíncronos no tienen respuesta | `publishEvent` |
| **R4** | Fragmentos deben tener condiciones claras | `[score > 0.95]` |
| **R5** | Lifelines deben representar componentes reales | DupDetCoord, MLInference, etc. |
| **R6** | Activation bars deben mostrar duración | `{< 500ms}` |
| **R7** | Self messages para lógica interna | `coordinator.validate()` |
| **R8** | Create/Destroy para ciclo de vida | `new DeteccionDuplicado()`, `softDelete` |
| **R9** | Notes para contexto adicional | SLA, RF, RNF, REG, ETH references |
| **R10** | Constraints para timing | `{< 2500ms total}` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor Primario | Revisor, Coordinador, ML Engineer, Ethics Board |
| **🟢 Verde** | Boundary | WebForm, API Endpoint |
| **🟠 Naranja** | Control | DupDetCoord, Validators, Managers |
| **🟣 Morado** | Entity | Equino, DeteccionDuplicado, MLModel |
| **⚫ Negro** | Sistema Externo | SHUGO, KIZUSHI, SENASA, Stud Book, FEI |
| **🔴 Rojo** | Mensaje de Error | Excepciones, fallos |
| **🟡 Amarillo** | Mensaje Asíncrono | Events, notifications |
| **🟤 Marrón** | ML Component | ML Model Service, GPU Cluster |
| **🟤 Gris** | Ethics Component | Ethics Board API, EthicsAuditor |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye:

```
MSG-XXX: methodName(param): returnType
{SLA: <Xms} {p50: Yms} {p95: Zms}
[RF-XXX] [RNF-XXX] [REG: Ley/Resolución] [ETH: IEEE 7010/NIST AI RMF]
```

**Ejemplo:**

```
MSG-045: calculateSimilarity(features1, features2): ScoreSimilitud
{SLA: <300ms} {p50: 250ms} {p95: 450ms}
[RF-004] [RNF-004] [ETH: IEEE 7010 - Transparencia]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Sequence Diagram en el Flujo de Diseño

```plantuml
@startuml Design_Process_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Diseno - Posicion del Sequence Diagram

rectangle "📋 Análisis" {
    rectangle "Requirements" as Req
    rectangle "Use Case" as UC
    rectangle "Activity" as Act
}

rectangle "🏗️ Diseño Estático" {
    rectangle "Domain Model" as DM
    rectangle "State Machine" as SM
    rectangle "Robustness (BCE)" as RD
}

rectangle "🏗️ Diseño Dinámico" {
    rectangle "Sequence Diagram" as SD
    rectangle "Communication Diagram" as CD
    rectangle "Timing Diagram" as TD
}

rectangle "⚙️ Implementación" {
    rectangle "Class Design" as CD2
    rectangle "Code" as Code
    rectangle "Tests" as Tests
}

Req --> UC
UC --> Act
Act --> DM
DM --> SM
SM --> RD
RD --> SD
SD --> CD2
CD2 --> Code
Code --> Tests

note right of SD
  **ESTE DOCUMENTO:**
  Puente entre diseño
  estático (BCE) y
  diseño final (Clases)
end note

@enduml

```

### 4.2. Evolución desde el Robustness Diagram

| Componente BCE | Lifeline en Sequence Diagram | Mensajes Típicos |
|----------------|------------------------------|------------------|
| **Revisor** | `:Revisor` | `abrirColaRevision()`, `decidirAccion()` |
| **Coordinador** | `:Coordinador` | `solicitarDeteccion()`, `recibirNotificacion()` |
| **ML Engineer** | `:MLEngineer` | `ajustarThresholds()`, `reentrenarModelo()` |
| **Ethics Board** | `:EthicsBoard` | `auditarModelo()`, `aprobarModelo()` |
| **WebForm** | `:WebForm` | `submitRevision()`, `showResult()` |
| **API Endpoint** | `:API_Endpoint` | `POST/GET/PATCH/DELETE /v1/duplicados/*`, `return 200/201/409` |
| **DuplicateDetectionCoordinator** | `:DupDetCoord` | `detectarDuplicados()`, `resolverDuplicado()`, `ejecutarMerge()`, `ejecutarDesambiguacion()` |
| **MLInferenceService** | `:MLInference` | `calculateSimilarity()`, `loadMLModel()` |
| **FeatureExtractor** | `:FeatureExt` | `extractFeatures()` |
| **SimilarityCalculator** | `:SimCalc` | `calculateScore()` |
| **MLDecisionMaker** | `:MLDecision` | `makeDecision()` |
| **ThresholdManager** | `:ThreshMgr` | `loadThresholds()`, `adjustThresholds()` |
| **HeuristicRulesService** | `:HeuristicSvc` | `fallbackToHeuristics()` |
| **CircuitBreakerML** | `:CBML` | `checkCircuitBreaker()` |
| **RevisionQueueManager** | `:RevQueueMgr` | `assignReviewer()`, `reassignReviewer()` |
| **RevisionCoordinator** | `:RevCoord` | `coordinateReview()` |
| **KYCValidator** | `:KYCVal` | `validateKYC()` |
| **MergeCoordinator** | `:MergeCoord` | `executeMerge()` |
| **DesambiguacionCoordinator** | `:DesambCoord` | `executeDesambiguacion()` |
| **FeedbackProcessor** | `:FeedProc` | `processFeedback()` |
| **MLTrainingService** | `:MLTraining` | `updateTrainingDataset()`, `retrainModel()` |
| **MLMetricsMonitor** | `:MLMetricsMon` | `monitorMetrics()` |
| **EthicsAuditor** | `:EthicsAuditor` | `auditMLModel()`, `verifyFairness()` |
| **Equino** | `:Equino` | `load()`, `detectarDuplicados()` |
| **DeteccionDuplicado** | `:Deteccion` | `crear()`, `resolver()` |
| **MLModel** | `:MLModel` | `loadActivo()`, `desactivar()` |
| **ML Model Service** | `:MLModelService` | `inference()` |
| **GPU Cluster** | `:GPU` | `compute()` |
| **Ethics Board API** | `:EthicsAPI` | `audit()`, `approve()` |
| **SENASA** | `:SENASA` | `validateMicrochip()` |
| **Stud Book** | `:StudBook` | `validateUELN()` |
| **FEI** | `:FEI` | `validateRegistro()` |
| **Kafka** | `:Kafka` | `publish(topic, event)` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Lifelines** | 23 | 33 | 40+ | 55+ | **65+** (+ ML Model Service, GPU Cluster, Ethics Board API, EthicsAuditor, FeedbackProcessor, MLTrainingService, MLMetricsMonitor, RevisionQueueManager, RevisionCoordinator, KYCValidator, HeuristicRulesService, CircuitBreakerML) |
| **Mensajes** | 60+ | 98+ | 124+ | 150+ | **180+** |
| **Fragmentos** | 15 | 20 | 25+ | 30+ | **35+** |
| **Flujos principales** | 1 | 1 | 1 | 6 | **8** (uno por cada operación clave) |
| **Flujos alternativos** | 6 | 8 | 6 | 6 | **6** |
| **Flujos de excepción** | 19 | 22 | 17 | 16 | **16** |
| **ML messages** | 0 | 0 | 0 | 0 | **25+** |
| **Ethics messages** | 0 | 0 | 0 | 0 | **15+** |
| **Feedback messages** | 0 | 0 | 0 | 0 | **10+** |
| **Regulatory messages** | 0 | 0 | 15+ | 18+ | **20+** |
| **Re-review messages** | 0 | 0 | 0 | 8+ | **12+** |
| **History messages** | 0 | 0 | 8+ | 10+ | **15+** |
| **Merge messages** | 0 | 0 | 0 | 0 | **8+** |
| **Disambiguation messages** | 0 | 0 | 0 | 0 | **6+** |

---

## 5. Diagrama de Secuencia Principal: Detección de Duplicado Exacto

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC05_Sequence_Diagram_DeteccionExacta
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBackgroundColor #E3F2FD
skinparam sequenceParticipantBorderColor #1976D2
skinparam sequenceLifeLineBorderColor #424242
skinparam sequenceGroupBackgroundColor #FFF3E0
skinparam sequenceGroupBorderColor #F57C00

title Diagrama de Secuencia Principal — UC05: Detección de Duplicado Exacto (疾風)

actor "Coordinador" as Coord #1976D2
participant "WebForm\n(B-001)" as WebForm #1976D2
participant "API Endpoint\n(B-002)" as API #1976D2
participant "Duplicate\nDetection\nCoordinator (C-001)" as DupDetCoord #388E3C
participant "Authentication\nValidator (C-002)" as AuthVal #388E3C
participant "SHUGO IAM\n(A-006)" as SHUGO #757575
participant "Authorization\nValidator (C-003)" as AuthzVal #388E3C
participant "Owner\nValidator (C-004)" as OwnerVal #388E3C
participant "HITO\n(A-007)" as HITO #757575
participant "Equino\nValidator (C-005)" as EquinoVal #388E3C
participant "Circuit\nBreaker ML (C-013)" as CBML #D32F2F
participant "Feature\nExtractor (C-007)" as FeatureExt #D32F2F
participant "SENASA\n(A-013)" as SENASA #424242
participant "Stud Book\n(A-014)" as StudBook #424242
participant "ML Inference\nService (C-006)" as MLInference #D32F2F
participant "ML Model\nService (A-010)" as MLModelService #D32F2F
participant "GPU Cluster\n(A-011)" as GPU #D32F2F
participant "Similarity\nCalculator (C-008)" as SimCalc #D32F2F
participant "Confidence\nCalculator (C-010)" as ConfCalc #D32F2F
participant "Threshold\nManager (C-011)" as ThreshMgr #388E3C
participant "ML Decision\nMaker (C-009)" as MLDecision #D32F2F
participant "Equino\n(E-001)" as Equino #F57C00
participant "Deteccion\nDuplicado (E-002)" as Deteccion #F57C00
participant "Persistence\nManager (C-024)" as PersistMgr #388E3C
participant "Audit Trail\nManager (C-023)" as AuditMgr #388E3C
participant "KIZUSHI\n(A-005)" as KIZUSHI #757575
participant "Event\nPublisher (C-025)" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "Sealing\nManager (C-026)" as SealMgr #388E3C
participant "Stakeholder\nNotifier (C-027)" as StakeholderNotif #388E3C
participant "NOTIFY\n(A-008)" as NOTIFY #757575
participant "UMA-01/02/03/04\n(A-009)" as UMA_Others #757575

Coord -> WebForm : MSG-001: solicitarDeteccionDuplicados(equinoId, nuevoIdentificador)\n{< 100ms}
activate WebForm
WebForm -> API : MSG-002: POST /v1/duplicados/detectar\n{body: DetectarDuplicadosRequest}\n{< 500ms}
activate API
API -> DupDetCoord : MSG-003: detectarDuplicados(equinoId, nuevoIdentificador)\n{< 2500ms total}
activate DupDetCoord

== Autenticación y Autorización ==
DupDetCoord -> AuthVal : MSG-004: validateToken(token)\n{SLA: <50ms}
activate AuthVal
AuthVal -> SHUGO : MSG-005: introspectToken(token)\n{OIDC}
activate SHUGO
SHUGO --> AuthVal : MSG-006: return Claims\n{sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> DupDetCoord : MSG-007: return Result<Claims>\n{[token válido]}
deactivate AuthVal

DupDetCoord -> AuthzVal : MSG-008: checkPermission(claims, "uma:duplicado:detect")\n{SLA: <50ms}
activate AuthzVal
AuthzVal -> SHUGO : MSG-009: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal : MSG-010: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> DupDetCoord : MSG-011: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Propietario y Equino ==
DupDetCoord -> OwnerVal : MSG-012: validateOwner(actorDID, equinoId)\n{SLA: <100ms}
activate OwnerVal
OwnerVal -> HITO : MSG-013: validateOwner(actorDID)\n{REST}
activate HITO
HITO --> OwnerVal : MSG-014: return OwnerValido\n{actorDID, tipo, activo}
deactivate HITO
OwnerVal --> DupDetCoord : MSG-015: return Result<void>\n{[propietario OK]}
deactivate OwnerVal

DupDetCoord -> EquinoVal : MSG-016: validateEquino(equinoId)\n{SLA: <30ms}
activate EquinoVal
EquinoVal -> Equino : MSG-017: findById(equinoId)\n{DB Query}
activate Equino
Equino --> EquinoVal : MSG-018: return Equino
deactivate Equino
EquinoVal --> DupDetCoord : MSG-019: return Result<Equino>\n{[equino válido]}
deactivate EquinoVal

== Verificación de Circuit Breaker ==
DupDetCoord -> CBML : MSG-020: checkCircuitBreaker()\n{SLA: <10ms}
activate CBML
CBML -> CBML : MSG-021: checkState()\n{Self message}
CBML --> DupDetCoord : MSG-022: return CircuitBreakerState\n{[cerrado]}
deactivate CBML

== Extracción de Features ==
DupDetCoord -> FeatureExt : MSG-023: extractFeatures(nuevoIdentificador)\n{SLA: <50ms}
activate FeatureExt

par Extracción de Features en Paralelo
    FeatureExt -> SENASA : MSG-024: validateMicrochip(microchip)\n{REST, timeout 2s}
    activate SENASA
    SENASA --> FeatureExt : MSG-025: return SENASAResponse\n{valido: true}
    deactivate SENASA
else
    FeatureExt -> StudBook : MSG-026: validateUELN(ueln)\n{REST, timeout 2s}
    activate StudBook
    StudBook --> FeatureExt : MSG-027: return StudBookResponse\n{valido: true}
    deactivate StudBook
end

FeatureExt --> DupDetCoord : MSG-028: return Features\n{microchip, ueln, nombre, foto, caracteristicas}
deactivate FeatureExt

== Cálculo de Similitud con ML ==
DupDetCoord -> MLInference : MSG-029: calculateSimilarity(features1, features2, mlModelId)\n{SLA: <500ms}
activate MLInference

MLInference -> MLModelService : MSG-030: inference(features1, features2)\n{gRPC, timeout 300ms}
activate MLModelService

MLModelService -> GPU : MSG-031: compute(features1, features2)\n{CUDA, timeout 100ms}
activate GPU
GPU --> MLModelService : MSG-032: return Score\n{similitud: 0.97}
deactivate GPU

MLModelService --> MLInference : MSG-033: return ScoreSimilitud\n{valor: 0.97, tipo: Compuesta}
deactivate MLModelService

MLInference --> DupDetCoord : MSG-034: return ScoreSimilitud\n{valor: 0.97}
deactivate MLInference

== Cálculo de Score y Confianza ==
DupDetCoord -> SimCalc : MSG-035: calculateScore(features1, features2)\n{SLA: <500ms}
activate SimCalc
SimCalc -> SimCalc : MSG-036: aplicarPonderacion()\n{Self message}
SimCalc --> DupDetCoord : MSG-037: return ScoreSimilitud\n{valor: 0.97, tipo: Compuesta}
deactivate SimCalc

DupDetCoord -> ConfCalc : MSG-038: calculateConfidence(score)\n{SLA: <50ms}
activate ConfCalc
ConfCalc -> ConfCalc : MSG-039: calcularIntervalo()\n{Self message}
ConfCalc --> DupDetCoord : MSG-040: return ScoreConfianza\n{valor: 0.95, intervalo: "95%"}
deactivate ConfCalc

== Carga de Thresholds y Decisión ML ==
DupDetCoord -> ThreshMgr : MSG-041: loadThresholds(tipo)\n{SLA: <100ms}
activate ThreshMgr
ThreshMgr -> ThreshMgr : MSG-042: cargarConfiguracion()\n{Self message}
ThreshMgr --> DupDetCoord : MSG-043: return Threshold\n{tipo: Microchip, exacto: 0.95, probable: 0.80}
deactivate ThreshMgr

DupDetCoord -> MLDecision : MSG-044: makeDecision(score, threshold)\n{SLA: <100ms}
activate MLDecision
MLDecision -> MLDecision : MSG-045: compararConThresholds()\n{Self message}
MLDecision --> DupDetCoord : MSG-046: return DecisionML\n{tipo: Exacto, score: 0.97, explicabilidad: "Score > 0.95"}
deactivate MLDecision

== Clasificación como Duplicado Exacto ==
alt [Score > 0.95 - Duplicado Exacto]
    DupDetCoord -> DupDetCoord : MSG-047: bloquearVinculacion()\n{Self message}
    
    DupDetCoord -> Deteccion : MSG-048: crear(equinoOrigen, equinoComparado, score, decision)\n{Entity creation}
    activate Deteccion
    Deteccion --> DupDetCoord : MSG-049: return DeteccionDuplicado\n{tipo: Exacto, score: 0.97}
    deactivate Deteccion
    
    == Persistencia (Transacción ACID) ==
    DupDetCoord -> PersistMgr : MSG-050: persistData(deteccion)\n{SLA: <80ms}
    activate PersistMgr
    
    critical Transacción ACID
        PersistMgr -> Deteccion : MSG-051: save()\n{Entity}
        activate Deteccion
        Deteccion --> PersistMgr : MSG-052: return DeteccionDuplicado\n{guardado}
        deactivate Deteccion
    end
    
    PersistMgr --> DupDetCoord : MSG-053: return Result<void>\n{[commit exitoso]}
    deactivate PersistMgr
    
    == Audit Trail ==
    DupDetCoord -> AuditMgr : MSG-054: logAuditEntry(actor, accion, recurso)\n{SLA: <200ms}
    activate AuditMgr
    AuditMgr -> AuditMgr : MSG-055: crearAuditEntry()\n{Self message}
    AuditMgr -> KIZUSHI : MSG-056: logAudit(entry)\n{gRPC, timeout 1s}
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-057: return confirmation
    deactivate KIZUSHI
    AuditMgr --> DupDetCoord : MSG-058: return Result<void>\n{[audit logged]}
    deactivate AuditMgr
    
    == Emisión de Eventos ==
    DupDetCoord -> EventPub : MSG-059: publishEvents(deteccion)\n{SLA: <20ms async}
    activate EventPub
    
    EventPub -> Kafka : MSG-060: publish(topic: "uma.duplicados.detectados",\nkey: deteccion_id,\nvalue: CloudEvent DuplicadoDetectado)\n{Async}
    activate Kafka
    Kafka --> EventPub : MSG-061: return ack
    deactivate Kafka
    
    EventPub --> DupDetCoord : MSG-062: return Result<void>\n{[eventos publicados]}
    deactivate EventPub
    
    == Sellado Criptográfico ==
    DupDetCoord -> SealMgr : MSG-063: sealEvents(events)\n{SLA: <500ms}
    activate SealMgr
    
    par Sellado Criptográfico en Paralelo
        SealMgr -> SealMgr : MSG-064: calculateSHA512(event)\n{< 10ms}
    else
        SealMgr -> SealMgr : MSG-065: signWithEd25519(hash)\n{< 5ms}
    else
        SealMgr -> SealMgr : MSG-066: signWithMLDSA65(hash)\n{< 100ms}
    else
        SealMgr -> KIZUSHI : MSG-067: getTimestamp(hash)\n{RFC 3161, < 50ms}
        activate KIZUSHI
        KIZUSHI --> SealMgr : MSG-068: return Timestamp
        deactivate KIZUSHI
    end
    
    SealMgr -> SealMgr : MSG-069: createLTVArchive(hash, signatures, timestamp)\n{RFC 3126, < 100ms}
    SealMgr -> KIZUSHI : MSG-070: storeInWORM(archive)\n{S3 Object Lock, < 200ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-071: return ltv_archive_ref
    deactivate KIZUSHI
    SealMgr --> DupDetCoord : MSG-072: return Result<LTVArchive>\n{[eventos sellados]}
    deactivate SealMgr
    
    == Notificación a Stakeholders ==
    DupDetCoord -> StakeholderNotif : MSG-073: notifyStakeholders(deteccion)\n{SLA: <500ms}
    activate StakeholderNotif
    
    par Notificaciones en Paralelo
        StakeholderNotif -> NOTIFY : MSG-074: notifyCoordinator(equinoExistente)\n{Event-driven, async}
        activate NOTIFY
        NOTIFY --> StakeholderNotif : MSG-075: return ack
        deactivate NOTIFY
    else
        StakeholderNotif -> NOTIFY : MSG-076: notifyCoordinator(equinoNuevo)\n{Event-driven, async}
        activate NOTIFY
        NOTIFY --> StakeholderNotif : MSG-077: return ack
        deactivate NOTIFY
    else
        StakeholderNotif -> UMA_Others : MSG-078: notifyBlocking(equinoNuevo)\n{Event call}
        activate UMA_Others
        UMA_Others --> StakeholderNotif : MSG-079: return confirmation\n{[bloqueo aplicado]}
        deactivate UMA_Others
    end
    
    StakeholderNotif --> DupDetCoord : MSG-080: return Result<void>\n{[stakeholders notificados]}
    deactivate StakeholderNotif
    
    == Respuesta al Cliente ==
    DupDetCoord -> API : MSG-081: return DeteccionDuplicadoResponse\n{id, tipo: Exacto, score: 0.97,\nmessage: "Duplicado exacto detectado,\nvinculación bloqueada"}\n{HTTP 409 Conflict}
    deactivate DupDetCoord
    API -> WebForm : MSG-082: return 409 + error details\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
    deactivate API
    WebForm -> Coord : MSG-083: showError("Duplicado exacto detectado")\n{Vinculación bloqueada}
    deactivate WebForm
    
    == Métricas y Audit Trail (Async) ==
    DupDetCoord -> DupDetCoord : MSG-084: incrementMetric(\n"duplicados_exactos_detectados_total")\n{Self message}
    
    DupDetCoord -> KIZUSHI : MSG-085: logAuditTrail(\ntype: "DuplicadoExactoDetectado",\nactor: actorDID,\nresource: deteccion_id)\n{Async}
    activate KIZUSHI
    KIZUSHI --> DupDetCoord : MSG-086: return confirmation
    deactivate KIZUSHI

end

@enduml
```

### 5.2. Resumen del Flujo Principal de Detección Exacta

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Autenticación y Autorización** | MSG-004 a MSG-011 | < 100ms | < 100ms |
| **Validación de Propietario y Equino** | MSG-012 a MSG-019 | < 130ms | < 200ms |
| **Verificación de Circuit Breaker** | MSG-020 a MSG-022 | < 10ms | < 20ms |
| **Extracción de Features (paralelo)** | MSG-023 a MSG-028 | < 50ms | < 100ms |
| **Cálculo de Similitud con ML** | MSG-029 a MSG-034 | < 500ms | < 600ms |
| **Cálculo de Score y Confianza** | MSG-035 a MSG-040 | < 550ms | < 600ms |
| **Carga de Thresholds y Decisión ML** | MSG-041 a MSG-046 | < 200ms | < 300ms |
| **Clasificación como Duplicado Exacto** | MSG-047 a MSG-049 | < 100ms | < 150ms |
| **Persistencia (ACID)** | MSG-050 a MSG-053 | < 80ms | < 100ms |
| **Audit Trail** | MSG-054 a MSG-058 | < 200ms | < 300ms |
| **Emisión de Eventos** | MSG-059 a MSG-062 | < 20ms | < 50ms |
| **Sellado Criptográfico** | MSG-063 a MSG-072 | < 500ms | < 600ms |
| **Notificación a Stakeholders** | MSG-073 a MSG-080 | < 500ms | < 1000ms |
| **Respuesta al Cliente** | MSG-081 a MSG-083 | < 10ms | < 20ms |
| **Métricas y Audit Trail (Async)** | MSG-084 a MSG-086 | < 50ms async | < 100ms |
| **TOTAL** | **86 mensajes** | **~1500ms p50** | **< 2500ms p95** |

### 5.3. Fragmentos de Interacción Utilizados

| Fragmento | Tipo | Condición | Mensajes |
|-----------|------|-----------|----------|
| **F-001** | par | Extracción de features en paralelo | MSG-024 a MSG-027 |
| **F-002** | alt | Score > 0.95 / 0.80-0.95 / < 0.80 | MSG-047 a MSG-083 |
| **F-003** | critical | Transacción ACID | MSG-051 a MSG-052 |
| **F-004** | par | Sellado criptográfico en paralelo | MSG-064 a MSG-068 |
| **F-005** | par | Notificaciones en paralelo | MSG-074 a MSG-079 |

---

## 6. Diagrama de Secuencia Principal: Detección de Duplicado Probable

### 6.1. Diagrama UML Completo

```plantuml
@startuml UC05_Sequence_Diagram_DeteccionProbable
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7

title Diagrama de Secuencia Principal — UC05: Detección de Duplicado Probable (疾風)

actor "Coordinador" as Coord #1976D2
participant "API Endpoint" as API #1976D2
participant "Duplicate\nDetection\nCoordinator" as DupDetCoord #388E3C
participant "ML Inference\nService" as MLInference #D32F2F
participant "ML Decision\nMaker" as MLDecision #D32F2F
participant "Revision\nQueue Manager" as RevQueueMgr #388E3C
participant "HITO" as HITO #757575
participant "KYC\nValidator" as KYCVal #388E3C
participant "Deteccion\nDuplicado" as Deteccion #F57C00
participant "Cola\nRevision" as Cola #F57C00
participant "Persistence\nManager" as PersistMgr #388E3C
participant "Event\nPublisher" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "Sealing\nManager" as SealMgr #388E3C
participant "KIZUSHI" as KIZUSHI #757575
participant "Stakeholder\nNotifier" as StakeholderNotif #388E3C
participant "NOTIFY" as NOTIFY #757575
participant "UMA-01/02/03/04" as UMA_Others #757575
actor "Revisor" as Revisor #1976D2

Coord -> API : MSG-P-001: POST /v1/duplicados/detectar
API -> DupDetCoord : MSG-P-002: detectarDuplicados(equinoId, nuevoIdentificador)
activate DupDetCoord

... (autenticación, autorización, validación similar a detección exacta) ...

DupDetCoord -> MLInference : MSG-P-003: calculateSimilarity(features1, features2, mlModelId)
activate MLInference
MLInference --> DupDetCoord : MSG-P-004: return ScoreSimilitud\n{valor: 0.87}
deactivate MLInference

DupDetCoord -> MLDecision : MSG-P-005: makeDecision(score, threshold)
activate MLDecision
MLDecision --> DupDetCoord : MSG-P-006: return DecisionML\n{tipo: Probable, score: 0.87,\nexplicabilidad: "Score 0.80-0.95"}
deactivate MLDecision

alt [0.80 <= Score <= 0.95 - Duplicado Probable]
    DupDetCoord -> DupDetCoord : MSG-P-007: flaggearParaRevision()\n{Self message}
    
    DupDetCoord -> Deteccion : MSG-P-008: crear(equinoOrigen, equinoComparado, score, decision)
    activate Deteccion
    Deteccion --> DupDetCoord : MSG-P-009: return DeteccionDuplicado\n{tipo: Probable, score: 0.87}
    deactivate Deteccion
    
    DupDetCoord -> PersistMgr : MSG-P-010: persistData(deteccion)
    activate PersistMgr
    PersistMgr --> DupDetCoord : MSG-P-011: return Result<void>
    deactivate PersistMgr
    
    == Asignación de Revisor ==
    DupDetCoord -> RevQueueMgr : MSG-P-012: assignReviewer(deteccion)
    activate RevQueueMgr
    
    RevQueueMgr -> HITO : MSG-P-013: findAvailableReviewers()
    activate HITO
    HITO --> RevQueueMgr : MSG-P-014: return ListaRevisores
    deactivate HITO
    
    RevQueueMgr -> KYCVal : MSG-P-015: validateKYC(revisor)
    activate KYCVal
    KYCVal -> HITO : MSG-P-016: validateKYC(revisorDID)
    activate HITO
    HITO --> KYCVal : MSG-P-017: return KYCValido
    deactivate HITO
    KYCVal --> RevQueueMgr : MSG-P-018: return Result<void>\n{[KYC OK]}
    deactivate KYCVal
    
    RevQueueMgr -> RevQueueMgr : MSG-P-019: applyRoundRobinStrategy()\n{Self message}
    
    RevQueueMgr -> Cola : MSG-P-020: create(deteccionId, revisorDID, prioridad)
    activate Cola
    Cola --> RevQueueMgr : MSG-P-021: return ColaRevisionDuplicados\n{creada}
    deactivate Cola
    
    RevQueueMgr --> DupDetCoord : MSG-P-022: return Result<ColaRevision>\n{[revisor asignado]}
    deactivate RevQueueMgr
    
    == Audit Trail y Eventos ==
    DupDetCoord -> EventPub : MSG-P-023: publishEvents(deteccion)
    activate EventPub
    EventPub -> Kafka : MSG-P-024: publish(topic: "uma.duplicados.probables",\nvalue: CloudEvent DuplicadoProbableDetectado)
    activate Kafka
    Kafka --> EventPub : MSG-P-025: return ack
    deactivate Kafka
    EventPub --> DupDetCoord : MSG-P-026: return Result<void>
    deactivate EventPub
    
    DupDetCoord -> SealMgr : MSG-P-027: sealEvents(events)
    activate SealMgr
    SealMgr -> KIZUSHI : MSG-P-028: sealWithPQC(event)
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-P-029: return ltv_archive_ref
    deactivate KIZUSHI
    SealMgr --> DupDetCoord : MSG-P-030: return Result<LTVArchive>
    deactivate SealMgr
    
    == Notificación a Stakeholders ==
    DupDetCoord -> StakeholderNotif : MSG-P-031: notifyStakeholders(deteccion)
    activate StakeholderNotif
    
    par Notificaciones en Paralelo
        StakeholderNotif -> NOTIFY : MSG-P-032: notifyRevisor(revisor)
        activate NOTIFY
        NOTIFY --> StakeholderNotif : MSG-P-033: return ack
        deactivate NOTIFY
    else
        StakeholderNotif -> UMA_Others : MSG-P-034: notifyFlagging(equinoNuevo)
        activate UMA_Others
        UMA_Others --> StakeholderNotif : MSG-P-035: return confirmation
        deactivate UMA_Others
    end
    
    StakeholderNotif --> DupDetCoord : MSG-P-036: return Result<void>
    deactivate StakeholderNotif
    
    == Respuesta al Cliente ==
    DupDetCoord -> API : MSG-P-037: return DeteccionDuplicadoResponse\n{id, tipo: Probable, score: 0.87,\nmessage: "Duplicado probable detectado,\nrequiere revisión manual"}\n{HTTP 201 Created con advertencia}
    deactivate DupDetCoord
    API -> Coord : MSG-P-038: HTTP 201 Created + warning
    
    == Revisión Manual por Revisor ==
    Revisor -> API : MSG-P-039: GET /v1/duplicados/cola-revision
    API -> DupDetCoord : MSG-P-040: consultarColaRevision()
    activate DupDetCoord
    DupDetCoord -> RevQueueMgr : MSG-P-041: getQueueStatus()
    activate RevQueueMgr
    RevQueueMgr -> Cola : MSG-P-042: findByEstado('Pendiente')
    activate Cola
    Cola --> RevQueueMgr : MSG-P-043: return ListaDuplicados
    deactivate Cola
    RevQueueMgr --> DupDetCoord : MSG-P-044: return ColaRevisionResponse
    deactivate RevQueueMgr
    DupDetCoord -> API : MSG-P-045: return ColaRevisionResponse
    deactivate DupDetCoord
    API -> Revisor : MSG-P-046: HTTP 200 OK + cola de revisión
    
    Revisor -> API : MSG-P-047: GET /v1/duplicados/detecciones/{id}
    API -> DupDetCoord : MSG-P-048: consultarDeteccion(deteccionId)
    activate DupDetCoord
    DupDetCoord -> PersistMgr : MSG-P-049: loadDeteccion(deteccionId)
    activate PersistMgr
    PersistMgr -> Deteccion : MSG-P-050: findById(deteccionId)
    activate Deteccion
    Deteccion --> PersistMgr : MSG-P-051: return DeteccionDuplicado
    deactivate Deteccion
    PersistMgr --> DupDetCoord : MSG-P-052: return DeteccionDuplicado
    deactivate PersistMgr
    DupDetCoord -> API : MSG-P-053: return DeteccionDuplicadoResponse
    deactivate DupDetCoord
    API -> Revisor : MSG-P-054: HTTP 200 OK + detección (score, features, explicación ML)
    
    Revisor -> API : MSG-P-055: POST /v1/duplicados/detecciones/{id}/resolver\n{body: {decision: "EsDuplicado", justificacion: "..."}}
    API -> DupDetCoord : MSG-P-056: resolverDuplicado(deteccionId, decision)
    activate DupDetCoord
    
    DupDetCoord -> Deteccion : MSG-P-057: resolver(decision)
    activate Deteccion
    Deteccion --> DupDetCoord : MSG-P-058: return Result<void>
    deactivate Deteccion
    
    ... (continúa con flujo de merge o desambiguación) ...
    
end

@enduml
```

### 6.2. Resumen del Flujo de Detección Probable

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Detección inicial** | MSG-P-001 a MSG-P-006 | < 1000ms | < 1500ms |
| **Flaggeo para revisión** | MSG-P-007 a MSG-P-011 | < 100ms | < 200ms |
| **Asignación de revisor** | MSG-P-012 a MSG-P-022 | < 300ms | < 500ms |
| **Audit trail y eventos** | MSG-P-023 a MSG-P-030 | < 500ms | < 700ms |
| **Notificación a stakeholders** | MSG-P-031 a MSG-P-036 | < 500ms | < 1000ms |
| **Respuesta al cliente** | MSG-P-037 a MSG-P-038 | < 10ms | < 20ms |
| **Consulta de cola por revisor** | MSG-P-039 a MSG-P-046 | < 500ms | < 1000ms |
| **Consulta de detección por revisor** | MSG-P-047 a MSG-P-054 | < 300ms | < 500ms |
| **Resolución por revisor** | MSG-P-055 a MSG-P-058 | < 100ms | < 200ms |
| **TOTAL (hasta resolución)** | **58 mensajes** | **~2800ms p50** | **< 4000ms p95** |

---

## 7. Diagramas de Secuencia de Flujos Alternativos

### 7.1. Alternativa 1: Fallback a Reglas Heurísticas cuando ML está Caído

```plantuml
@startuml UC05_Alt_FallbackML
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Fallback a Reglas Heurísticas (疾風)

participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "CircuitBreakerML" as CBML
participant "HeuristicRulesService" as HeuristicSvc
participant "MLDecisionMaker" as MLDecision
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY

DupDetCoord -> CBML : MSG-ALT-001: checkCircuitBreaker()
activate CBML
CBML -> CBML : MSG-ALT-002: checkState()\n{Self message}
CBML --> DupDetCoord : MSG-ALT-003: return CircuitBreakerState\n{[ABIERTO]}
deactivate CBML

note right of CBML
  **RNF-UMA-05-018:**
  Circuit breaker se abre
  tras 5 fallos consecutivos
end note

DupDetCoord -> HeuristicSvc : MSG-ALT-004: fallbackToHeuristics(features1, features2)
activate HeuristicSvc

HeuristicSvc -> HeuristicSvc : MSG-ALT-005: applyExactMatch(features1, features2)\n{Self message}
HeuristicSvc -> HeuristicSvc : MSG-ALT-006: applySubstringMatch(features1, features2)\n{Self message}
HeuristicSvc -> HeuristicSvc : MSG-ALT-007: applyLevenshteinDistance(features1, features2)\n{Self message}

HeuristicSvc --> DupDetCoord : MSG-ALT-008: return ScoreSimilitud\n{valor: 0.82, tipo: Compuesta,\nfallback: true}
deactivate HeuristicSvc

note right of HeuristicSvc
  **RF-UMA-05-017:**
  **UC05.17 (Fallback)**
  Reglas heurísticas
  en lugar de ML
end note

DupDetCoord -> MLDecision : MSG-ALT-009: makeDecision(score, threshold)
activate MLDecision
MLDecision --> DupDetCoord : MSG-ALT-010: return DecisionML\n{tipo: Probable, score: 0.82,\nmodelo: "fallback-heuristico"}
deactivate MLDecision

DupDetCoord -> AuditMgr : MSG-ALT-011: logAuditEntry(actor, "FallbackHeuristico", recurso)
activate AuditMgr
AuditMgr -> KIZUSHI : MSG-ALT-012: logFallback(entry)
activate KIZUSHI
KIZUSHI --> AuditMgr : MSG-ALT-013: return confirmation
deactivate KIZUSHI
AuditMgr --> DupDetCoord : MSG-ALT-014: return Result<void>
deactivate AuditMgr

DupDetCoord -> StakeholderNotif : MSG-ALT-015: notifyMLEngineer("MLModelNoDisponible")
activate StakeholderNotif
StakeholderNotif -> NOTIFY : MSG-ALT-016: notifyMLEngineer()
activate NOTIFY
NOTIFY --> StakeholderNotif : MSG-ALT-017: return ack
deactivate NOTIFY
StakeholderNotif --> DupDetCoord : MSG-ALT-018: return Result<void>
deactivate StakeholderNotif

DupDetCoord -> API : MSG-ALT-019: return DeteccionDuplicadoResponse\n{tipo: Probable, score: 0.82,\nwarning: "Detección con fallback heurístico"}

note right of DupDetCoord
  **RF-UMA-05-017:**
  Detección continúa con
  reglas heurísticas,
  ML Engineer notificado,
  audit trail preservado
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-003**: Circuit breaker ABIERTO
- **MSG-ALT-004 a MSG-ALT-008**: Fallback a reglas heurísticas (exact match, substring, Levenshtein)
- **MSG-ALT-010**: Decisión ML con modelo "fallback-heuristico"
- **MSG-ALT-011 a MSG-ALT-014**: Log de fallback en audit trail
- **MSG-ALT-015 a MSG-ALT-018**: Notificación a ML Engineer
- **Respuesta**: HTTP 201 con advertencia de fallback

---

### 7.2. Alternativa 2: Merge Parcial de Identidades

```plantuml
@startuml UC05_Alt_MergeParcial
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Merge Parcial de Identidades (疾風)

actor "Revisor" as Revisor
participant "API Endpoint" as API
participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "MergeCoordinator" as MergeCoord
participant "Equino Primario" as EquinoPrim
participant "Equino Secundario" as EquinoSec
participant "MergeIdentidades" as Merge
participant "PersistenceManager" as PersistMgr
participant "EventPublisher" as EventPub
participant "Kafka" as Kafka
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY

Revisor -> API : MSG-ALT-M-001: POST /v1/duplicados/detecciones/{id}/resolver\n{body: {decision: "EsDuplicado", tipoMerge: "Parcial"}}
API -> DupDetCoord : MSG-ALT-M-002: resolverDuplicado(deteccionId, decision)
activate DupDetCoord

DupDetCoord -> MergeCoord : MSG-ALT-M-003: executeMerge(equinoPrimario, equinoSecundario, deteccionId, config)
activate MergeCoord

MergeCoord -> MergeCoord : MSG-ALT-M-004: validateMergePossible(equinoPrimario, equinoSecundario)\n{Self message}

note right of MergeCoord
  **RF-UMA-05-032:**
  **UC05.18 (Merge Parcial)**
  Detecta inconsistencias
  críticas entre equinos
end note

alt [Inconsistencias críticas detectadas]
    MergeCoord --> DupDetCoord : MSG-ALT-M-005: return Result.fail()\n{[inconsistencias críticas]}
    DupDetCoord -> API : MSG-ALT-M-006: return HTTP 409 MERGE_FAILED
    API -> Revisor : MSG-ALT-M-007: showError("Merge completo no posible,\nofreciendo merge parcial")
else [Merge completo posible]
    MergeCoord -> MergeCoord : MSG-ALT-M-008: offerPartialMerge()\n{Self message}
    MergeCoord --> DupDetCoord : MSG-ALT-M-009: return Result.offerPartialMerge()
    DupDetCoord -> API : MSG-ALT-M-010: return HTTP 200 OFFER_PARTIAL_MERGE
    API -> Revisor : MSG-ALT-M-011: showOffer("¿Desea ejecutar merge parcial?")
    Revisor -> API : MSG-ALT-M-012: POST /v1/duplicados/merge\n{body: {tipoMerge: "Parcial", camposFusionados: [...]}}
    API -> DupDetCoord : MSG-ALT-M-013: ejecutarMergeParcial(config)
    activate DupDetCoord
    
    DupDetCoord -> MergeCoord : MSG-ALT-M-014: executePartialMerge(equinoPrimario, equinoSecundario, config)
    activate MergeCoord
    
    MergeCoord -> PersistMgr : MSG-ALT-M-015: executeAtomicPartialMerge(config)
    activate PersistMgr
    
    critical Transacción ACID
        PersistMgr -> EquinoPrim : MSG-ALT-M-016: updateCamposFusionados()
        activate EquinoPrim
        EquinoPrim --> PersistMgr : MSG-ALT-M-017: return Equino actualizado
        deactivate EquinoPrim
        
        PersistMgr -> EquinoSec : MSG-ALT-M-018: preserveDatosInconsistentes()
        activate EquinoSec
        EquinoSec --> PersistMgr : MSG-ALT-M-019: return Equino preservado
        deactivate EquinoSec
        
        PersistMgr -> Merge : MSG-ALT-M-020: create(tipoMerge: Parcial)
        activate Merge
        Merge --> PersistMgr : MSG-ALT-M-021: return MergeIdentidades
        deactivate Merge
    end
    
    PersistMgr --> MergeCoord : MSG-ALT-M-022: return Result<MergeIdentidades>
    deactivate PersistMgr
    
    MergeCoord --> DupDetCoord : MSG-ALT-M-023: return Result<MergeIdentidades>\n{[merge parcial ejecutado]}
    deactivate MergeCoord
    
    DupDetCoord -> EventPub : MSG-ALT-M-024: publishEvents(merge)
    activate EventPub
    EventPub -> Kafka : MSG-ALT-M-025: publish(IdentidadesParcialmenteFusionadas)
    activate Kafka
    Kafka --> EventPub : MSG-ALT-M-026: return ack
    deactivate Kafka
    EventPub --> DupDetCoord : MSG-ALT-M-027: return Result<void>
    deactivate EventPub
    
    DupDetCoord -> SealMgr : MSG-ALT-M-028: sealEvents(events)
    activate SealMgr
    SealMgr -> KIZUSHI : MSG-ALT-M-029: sealWithPQC(event)
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-ALT-M-030: return ltv_archive_ref
    deactivate KIZUSHI
    SealMgr --> DupDetCoord : MSG-ALT-M-031: return Result<LTVArchive>
    deactivate SealMgr
    
    DupDetCoord -> StakeholderNotif : MSG-ALT-M-032: notifyStakeholders(merge)
    activate StakeholderNotif
    StakeholderNotif -> NOTIFY : MSG-ALT-M-033: notifyStakeholders()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-ALT-M-034: return ack
    deactivate NOTIFY
    StakeholderNotif --> DupDetCoord : MSG-ALT-M-035: return Result<void>
    deactivate StakeholderNotif
    
    DupDetCoord -> API : MSG-ALT-M-036: return MergeIdentidadesResponse\n{tipoMerge: Parcial}
    deactivate DupDetCoord
    API -> Revisor : MSG-ALT-M-037: HTTP 200 OK\n{merge parcial completado}
end

deactivate DupDetCoord

note right of MergeCoord
  **RF-UMA-05-032:**
  Merge parcial ejecutado,
  audit trail completo,
  stakeholders notificados
end note

@enduml
```

---

### 7.3. Alternativa 3: Reasignación Automática por Timeout

```plantuml
@startuml UC05_Alt_Reasignacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Reasignación Automática por Timeout (疾風)

participant "Job Scheduler" as Scheduler
participant "RevisionQueueManager" as RevQueueMgr
participant "ColaRevisionDuplicados" as Cola
participant "HITO" as HITO
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI

Scheduler -> RevQueueMgr : MSG-ALT-R-001: triggerReassignment()\n{Cada hora}
activate RevQueueMgr

RevQueueMgr -> Cola : MSG-ALT-R-002: findVencidas()
activate Cola
Cola --> RevQueueMgr : MSG-ALT-R-003: return ListaDuplicadosVencidos\n{10 duplicados}
deactivate Cola

loop Para cada duplicado vencido (1..10)
    RevQueueMgr -> RevQueueMgr : MSG-ALT-R-004: checkReasignaciones(cola)\n{Self message}
    
    alt [Reasignaciones < 3]
        RevQueueMgr -> HITO : MSG-ALT-R-005: findAvailableReviewer()
        activate HITO
        HITO --> RevQueueMgr : MSG-ALT-R-006: return NuevoRevisor
        deactivate HITO
        
        RevQueueMgr -> Cola : MSG-ALT-R-007: reasignar(nuevoRevisorDID)
        activate Cola
        Cola --> RevQueueMgr : MSG-ALT-R-008: return Result<void>\n{[reasignado]}
        deactivate Cola
        
        RevQueueMgr -> StakeholderNotif : MSG-ALT-R-009: notifyRevisor(nuevoRevisor)
        activate StakeholderNotif
        StakeholderNotif -> NOTIFY : MSG-ALT-R-010: notifyRevisor()
        activate NOTIFY
        NOTIFY --> StakeholderNotif : MSG-ALT-R-011: return ack
        deactivate NOTIFY
        StakeholderNotif --> RevQueueMgr : MSG-ALT-R-012: return Result<void>
        deactivate StakeholderNotif
    else [Reasignaciones >= 3]
        RevQueueMgr -> RevQueueMgr : MSG-ALT-R-013: escalateToSupervisor(cola)\n{Self message}
        
        RevQueueMgr -> StakeholderNotif : MSG-ALT-R-014: notifySupervisor(cola)
        activate StakeholderNotif
        StakeholderNotif -> NOTIFY : MSG-ALT-R-015: notifySupervisor()
        activate NOTIFY
        NOTIFY --> StakeholderNotif : MSG-ALT-R-016: return ack
        deactivate NOTIFY
        StakeholderNotif --> RevQueueMgr : MSG-ALT-R-017: return Result<void>
        deactivate StakeholderNotif
    end
    
    RevQueueMgr -> AuditMgr : MSG-ALT-R-018: logAuditEntry("ReasignacionAutomatica")
    activate AuditMgr
    AuditMgr -> KIZUSHI : MSG-ALT-R-019: logReasignacion(entry)
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-ALT-R-020: return confirmation
    deactivate KIZUSHI
    AuditMgr --> RevQueueMgr : MSG-ALT-R-021: return Result<void>
    deactivate AuditMgr
end

RevQueueMgr --> Scheduler : MSG-ALT-R-022: return Result<void>\n{[reasignación completada]}
deactivate RevQueueMgr

note right of RevQueueMgr
  **RF-UMA-05-022:**
  **UC05.19 (Reasignación)**
  Duplicado reasignado
  automáticamente, supervisor
  notificado si necesario,
  audit trail completo
end note

@enduml
```

---

### 7.4. Alternativa 4: Desactivación Automática de ML por Accuracy Bajo

```plantuml
@startuml UC05_Alt_DesactivacionML
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Desactivación Automática ML (疾風)

participant "MLMetricsMonitor" as MLMetricsMon
participant "MLModel" as MLModel
participant "MLTrainingService" as MLTraining
participant "HeuristicRulesService" as HeuristicSvc
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI
participant "EventPublisher" as EventPub
participant "Kafka" as Kafka

MLMetricsMon -> MLMetricsMon : MSG-ALT-D-001: monitorMetrics()\n{Continuous}\n{Self message}

MLMetricsMon -> MLModel : MSG-ALT-D-002: loadRecentMetrics()
activate MLModel
MLModel --> MLMetricsMon : MSG-ALT-D-003: return MetricasRecientes
deactivate MLModel

MLMetricsMon -> MLMetricsMon : MSG-ALT-D-004: checkAccuracy(mlModel)\n{Self message}

alt [Accuracy < 0.80]
    MLMetricsMon -> MLTraining : MSG-ALT-D-005: desactivarMLModel(mlModel)
    activate MLTraining
    MLTraining -> MLModel : MSG-ALT-D-006: desactivar("Accuracy < 0.80")
    activate MLModel
    MLModel --> MLTraining : MSG-ALT-D-007: return Result<void>\n{[desactivado]}
    deactivate MLModel
    
    MLMetricsMon -> HeuristicSvc : MSG-ALT-D-008: activateFallback()
    activate HeuristicSvc
    HeuristicSvc -> HeuristicSvc : MSG-ALT-D-009: activateFallbackRules()\n{Self message}
    HeuristicSvc --> MLMetricsMon : MSG-ALT-D-010: return Result<void>\n{[fallback activado]}
    deactivate HeuristicSvc
    
    MLMetricsMon -> StakeholderNotif : MSG-ALT-D-011: notifyMLEngineer("MLModelDesactivado")
    activate StakeholderNotif
    StakeholderNotif -> NOTIFY : MSG-ALT-D-012: notifyMLEngineer()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-ALT-D-013: return ack
    deactivate NOTIFY
    
    StakeholderNotif -> StakeholderNotif : MSG-ALT-D-014: notifyEthicsBoard("MLModelDesactivado")\n{Self message}
    StakeholderNotif -> NOTIFY : MSG-ALT-D-015: notifyEthicsBoard()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-ALT-D-016: return ack
    deactivate NOTIFY
    StakeholderNotif --> MLMetricsMon : MSG-ALT-D-017: return Result<void>
    deactivate StakeholderNotif
    
    MLMetricsMon -> AuditMgr : MSG-ALT-D-018: logAuditEntry("DesactivacionML")
    activate AuditMgr
    AuditMgr -> KIZUSHI : MSG-ALT-D-019: logDesactivacion(entry)
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-ALT-D-020: return confirmation
    deactivate KIZUSHI
    AuditMgr --> MLMetricsMon : MSG-ALT-D-021: return Result<void>
    deactivate AuditMgr
    
    MLMetricsMon -> EventPub : MSG-ALT-D-022: publishEvents(MLModelDesactivado)
    activate EventPub
    EventPub -> Kafka : MSG-ALT-D-023: publish(MLModelDesactivado)
    activate Kafka
    Kafka --> EventPub : MSG-ALT-D-024: return ack
    deactivate Kafka
    EventPub --> MLMetricsMon : MSG-ALT-D-025: return Result<void>
    deactivate EventPub
    
    MLTraining --> MLMetricsMon : MSG-ALT-D-026: return Result<void>\n{[ML desactivado]}
    deactivate MLTraining
else [0.80 <= Accuracy < 0.95]
    MLMetricsMon -> ThreshMgr : MSG-ALT-D-027: adjustThresholds(metrics)
    activate ThreshMgr
    ThreshMgr -> ThreshMgr : MSG-ALT-D-028: calcularNuevosThresholds()\n{Self message}
    ThreshMgr --> MLMetricsMon : MSG-ALT-D-029: return Result<void>\n{[thresholds ajustados]}
    deactivate ThreshMgr
    
    MLMetricsMon -> StakeholderNotif : MSG-ALT-D-030: notifyMLEngineer("ThresholdsAjustados")
    activate StakeholderNotif
    StakeholderNotif -> NOTIFY : MSG-ALT-D-031: notifyMLEngineer()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-ALT-D-032: return ack
    deactivate NOTIFY
    StakeholderNotif --> MLMetricsMon : MSG-ALT-D-033: return Result<void>
    deactivate StakeholderNotif
    
    MLMetricsMon -> EventPub : MSG-ALT-D-034: publishEvents(ThresholdAjustado)
    activate EventPub
    EventPub -> Kafka : MSG-ALT-D-035: publish(ThresholdAjustado)
    activate Kafka
    Kafka --> EventPub : MSG-ALT-D-036: return ack
    deactivate Kafka
    EventPub --> MLMetricsMon : MSG-ALT-D-037: return Result<void>
    deactivate EventPub
else [Accuracy >= 0.95]
    MLMetricsMon -> MLMetricsMon : MSG-ALT-D-038: logMetric("Accuracy OK")\n{Self message}
end

note right of MLMetricsMon
  **RF-UMA-05-021:**
  **UC05.21 (Desactivación)**
  ML desactivado automáticamente,
  fallback activado, stakeholders
  notificados, audit trail preservado
end note

@enduml
```

---

### 7.5. Alternativa 5: Auditoría Ética del ML Model

```plantuml
@startuml UC05_Alt_AuditoriaEtica
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Auditoría Ética del ML Model (疾風)

actor "Ethics Board" as Ethics
participant "Ethics Board API" as EthicsAPI
participant "EthicsAuditor" as EthicsAuditor
participant "MLModel" as MLModel
participant "MLMetric" as MLMetric
participant "AuditEntry" as AuditEntry
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY

Ethics -> EthicsAPI : MSG-ALT-E-001: POST /v1/ethics/audit\n{body: {mlModelId: "..."}}
EthicsAPI -> EthicsAuditor : MSG-ALT-E-002: auditMLModel(mlModelId)
activate EthicsAuditor

EthicsAuditor -> MLModel : MSG-ALT-E-003: loadMLModel(mlModelId)
activate MLModel
MLModel --> EthicsAuditor : MSG-ALT-E-004: return MLModel
deactivate MLModel

EthicsAuditor -> EthicsAuditor : MSG-ALT-E-005: verifyFairness(mlModel)\n{Self message}
EthicsAuditor -> MLMetric : MSG-ALT-E-006: loadRecentMetrics()
activate MLMetric
MLMetric --> EthicsAuditor : MSG-ALT-E-007: return MetricasRecientes
deactivate MLMetric

EthicsAuditor -> EthicsAuditor : MSG-ALT-E-008: verifyTransparency(mlModel)\n{Self message}
EthicsAuditor -> EthicsAuditor : MSG-ALT-E-009: verifyAccountability(mlModel)\n{Self message}

EthicsAuditor -> EthicsAuditor : MSG-ALT-E-010: generateAuditReport(mlModel)\n{Self message}

EthicsAuditor -> AuditEntry : MSG-ALT-E-011: create(actorDID, "AuditoriaEtica", mlModelId)
activate AuditEntry
AuditEntry --> EthicsAuditor : MSG-ALT-E-012: return AuditEntry
deactivate AuditEntry

alt [Cumple estándares]
    EthicsAuditor -> MLModel : MSG-ALT-E-013: solicitarAprobacionEthics()
    activate MLModel
    MLModel --> EthicsAuditor : MSG-ALT-E-014: return Result<void>\n{[aprobado]}
    deactivate MLModel
    
    EthicsAuditor -> StakeholderNotif : MSG-ALT-E-015: notifyMLEngineer("MLModelAprobado")
    activate StakeholderNotif
    StakeholderNotif -> NOTIFY : MSG-ALT-E-016: notifyMLEngineer()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-ALT-E-017: return ack
    deactivate NOTIFY
    StakeholderNotif --> EthicsAuditor : MSG-ALT-E-018: return Result<void>
    deactivate StakeholderNotif
else [No cumple estándares]
    EthicsAuditor -> MLTraining : MSG-ALT-E-019: desactivarMLModel(mlModel)
    activate MLTraining
    MLTraining -> MLModel : MSG-ALT-E-020: desactivar("No cumple estándares éticos")
    activate MLModel
    MLModel --> MLTraining : MSG-ALT-E-021: return Result<void>
    deactivate MLModel
    MLTraining --> EthicsAuditor : MSG-ALT-E-022: return Result<void>
    deactivate MLTraining
    
    EthicsAuditor -> StakeholderNotif : MSG-ALT-E-023: notifyMLEngineer("MLModelRechazado")
    activate StakeholderNotif
    StakeholderNotif -> NOTIFY : MSG-ALT-E-024: notifyMLEngineer()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-ALT-E-025: return ack
    deactivate NOTIFY
    StakeholderNotif --> EthicsAuditor : MSG-ALT-E-026: return Result<void>
    deactivate StakeholderNotif
end

EthicsAuditor -> EthicsAuditor : MSG-ALT-E-027: publishTransparencyReport()\n{Self message}

EthicsAuditor -> EthicsAPI : MSG-ALT-E-028: return AuditReport
deactivate EthicsAuditor

EthicsAPI -> Ethics : MSG-ALT-E-029: HTTP 200 OK + AuditReport

note right of EthicsAuditor
  **RF-UMA-05-016:**
  **UC05.16 (Auditar Decisiones ML)**
  Auditoría ética completada,
  modelo aprobado o rechazado,
  stakeholders notificados
end note

@enduml
```

---

### 7.6. Alternativa 6: Feedback Loop para Mejora Continua del ML

```plantuml
@startuml UC05_Alt_FeedbackLoop
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Feedback Loop para Mejora Continua del ML (疾風)

participant "FeedbackProcessor" as FeedProc
participant "FeedbackRevisor" as Feedback
participant "MLTrainingService" as MLTraining
participant "MLModel" as MLModel
participant "PersistenceManager" as PersistMgr
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY

FeedProc -> Feedback : MSG-ALT-F-001: loadPendingFeedbacks()
activate Feedback
Feedback --> FeedProc : MSG-ALT-F-002: return ListaFeedbacksPendientes\n{15 feedbacks}
deactivate Feedback

loop Para cada feedback (1..15)
    FeedProc -> FeedProc : MSG-ALT-F-003: processFeedback(feedback)\n{Self message}
    
    FeedProc -> MLTraining : MSG-ALT-F-004: updateTrainingDataset(feedback)
    activate MLTraining
    MLTraining -> MLModel : MSG-ALT-F-005: actualizarDatasetEntrenamiento(feedback)
    activate MLModel
    MLModel --> MLTraining : MSG-ALT-F-006: return Result<void>\n{[dataset actualizado]}
    deactivate MLModel
    MLTraining --> FeedProc : MSG-ALT-F-007: return Result<void>\n{[feedback procesado]}
    deactivate MLTraining
    
    FeedProc -> PersistMgr : MSG-ALT-F-008: saveFeedback(feedback)
    activate PersistMgr
    PersistMgr -> Feedback : MSG-ALT-F-009: update()
    activate Feedback
    Feedback --> PersistMgr : MSG-ALT-F-010: return Feedback actualizado
    deactivate Feedback
    PersistMgr --> FeedProc : MSG-ALT-F-011: return Result<void>
    deactivate PersistMgr
end

MLTraining -> MLTraining : MSG-ALT-F-012: checkRetrainingNeeded()\n{Self message}

alt [Retraining needed]
    MLTraining -> MLModel : MSG-ALT-F-013: iniciarReentrenamiento()
    activate MLModel
    MLModel --> MLTraining : MSG-ALT-F-014: return Result<void>\n{[reentrenamiento iniciado]}
    deactivate MLModel
    
    MLTraining -> StakeholderNotif : MSG-ALT-F-015: notifyMLEngineer("ReentrenamientoIniciado")
    activate StakeholderNotif
    StakeholderNotif -> NOTIFY : MSG-ALT-F-016: notifyMLEngineer()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-ALT-F-017: return ack
    deactivate NOTIFY
    StakeholderNotif --> MLTraining : MSG-ALT-F-018: return Result<void>
    deactivate StakeholderNotif
else [No retraining needed]
    MLTraining -> MLTraining : MSG-ALT-F-019: logMetric("No requiere reentrenamiento")\n{Self message}
end

note right of FeedProc
  **RF-UMA-05-015:**
  **UC05.15 (Feedback)**
  Feedback loop completado,
  dataset actualizado,
  reentrenamiento iniciado
  si es necesario
end note

@enduml
```

---

## 8. Diagramas de Secuencia de Flujos de Excepción

### 8.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC05_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

actor "Actor" as Actor
participant "API Endpoint" as API
participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "AuthenticationValidator" as AuthVal
participant "KIZUSHI" as KIZUSHI

Actor -> API : MSG-EXC-001: POST /v1/duplicados/detectar\n{sin token}
API -> DupDetCoord : MSG-EXC-002: detectarDuplicados(equinoId, nuevoIdentificador)
activate DupDetCoord

DupDetCoord -> AuthVal : MSG-EXC-003: validateToken(token)\n{token: null}
activate AuthVal
AuthVal -> AuthVal : MSG-EXC-004: validarPresenciaToken()\n{return: false}
AuthVal --> DupDetCoord : MSG-EXC-005: return Result.fail()\n{[token ausente]}
deactivate AuthVal

DupDetCoord -> API : MSG-EXC-006: return Error\n{HTTP 401 AUTHENTICATION_REQUIRED}
deactivate DupDetCoord

API -> Actor : MSG-EXC-007: HTTP 401 + error details

DupDetCoord -> KIZUSHI : MSG-EXC-008: logIntentoFallido(\ntype: "AuthenticationFailed",\nactor: null,\nip: "192.168.1.1")\n{Async}
activate KIZUSHI
KIZUSHI --> DupDetCoord : MSG-EXC-009: return confirmation
deactivate KIZUSHI

note right of AuthVal
  **RF-UMA-05-066:**
  **RNF-UMA-05-037**
  Log en KIZUSHI
end note

@enduml
```

---

### 8.2. Excepción 2: Actor sin Permisos Adecuados

```plantuml
@startuml UC05_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos Adecuados (疾風)

actor "Usuario" as User
participant "API Endpoint" as API
participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "AuthorizationValidator" as AuthzVal
participant "SHUGO IAM" as SHUGO
participant "KIZUSHI" as KIZUSHI

User -> API : MSG-EXC-P-001: POST /v1/duplicados/detectar
API -> DupDetCoord : MSG-EXC-P-002: detectarDuplicados(equinoId, nuevoIdentificador)
activate DupDetCoord

DupDetCoord -> AuthzVal : MSG-EXC-P-003: checkPermission(claims, "uma:duplicado:detect")
activate AuthzVal
AuthzVal -> SHUGO : MSG-EXC-P-004: evaluatePolicies(claims)
activate SHUGO
SHUGO --> AuthzVal : MSG-EXC-P-005: return Decision\n{deny}
deactivate SHUGO
AuthzVal --> DupDetCoord : MSG-EXC-P-006: return Result.fail()\n{[permisos insuficientes]}
deactivate AuthzVal

DupDetCoord -> API : MSG-EXC-P-007: return Error\n{HTTP 403 INSUFFICIENT_PERMISSIONS}
deactivate DupDetCoord

API -> User : MSG-EXC-P-008: HTTP 403 + error details

DupDetCoord -> KIZUSHI : MSG-EXC-P-009: logIntentoFallido(\ntype: "AuthorizationViolation",\nactor: actorDID)
activate KIZUSHI
KIZUSHI --> DupDetCoord : MSG-EXC-P-010: return confirmation
deactivate KIZUSHI

note right of AuthzVal
  **RF-UMA-05-066:**
  **RNF-UMA-05-038**
  Log en KIZUSHI
end note

@enduml
```

---

### 8.3. Excepción 3: ML Model no Disponible

```plantuml
@startuml UC05_Exc_MLNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — ML Model no Disponible (疾風)

participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "CircuitBreakerML" as CBML
participant "HeuristicRulesService" as HeuristicSvc
participant "KIZUSHI" as KIZUSHI
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY

DupDetCoord -> CBML : MSG-EXC-ML-001: checkCircuitBreaker()
activate CBML
CBML -> CBML : MSG-EXC-ML-002: checkState()\n{Self message}
CBML --> DupDetCoord : MSG-EXC-ML-003: return CircuitBreakerState\n{[ABIERTO]}
deactivate CBML

note right of CBML
  **RNF-UMA-05-018:**
  Circuit breaker se abre
  tras 5 fallos consecutivos
end note

DupDetCoord -> HeuristicSvc : MSG-EXC-ML-004: fallbackToHeuristics(features1, features2)
activate HeuristicSvc
HeuristicSvc -> HeuristicSvc : MSG-EXC-ML-005: applyRules()\n{Self message}
HeuristicSvc --> DupDetCoord : MSG-EXC-ML-006: return ScoreSimilitud\n{valor: 0.75, fallback: true}
deactivate HeuristicSvc

note right of HeuristicSvc
  **RF-UMA-05-017:**
  **UC05.17 (Fallback)**
  Reglas heurísticas
  en lugar de ML
end note

DupDetCoord -> KIZUSHI : MSG-EXC-ML-007: logFallback(\ntype: "MLModelNoDisponible",\nfeatures: "...")
activate KIZUSHI
KIZUSHI --> DupDetCoord : MSG-EXC-ML-008: return confirmation
deactivate KIZUSHI

DupDetCoord -> StakeholderNotif : MSG-EXC-ML-009: notifyMLEngineer("MLModelNoDisponible")
activate StakeholderNotif
StakeholderNotif -> NOTIFY : MSG-EXC-ML-010: notifyMLEngineer()
activate NOTIFY
NOTIFY --> StakeholderNotif : MSG-EXC-ML-011: return ack
deactivate NOTIFY
StakeholderNotif --> DupDetCoord : MSG-EXC-ML-012: return Result<void>
deactivate StakeholderNotif

DupDetCoord -> API : MSG-EXC-ML-013: return DeteccionDuplicadoResponse\n{warning: "Detección con fallback heurístico"}

@enduml
```

---

### 8.4. Excepción 4: GPU Cluster no Disponible

```plantuml
@startuml UC05_Exc_GPUNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — GPU Cluster no Disponible (疾風)

participant "MLInferenceService" as MLInference
participant "MLModelService" as MLModelService
participant "GPU Cluster" as GPU
participant "KIZUSHI" as KIZUSHI
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY

MLInference -> MLModelService : MSG-EXC-GPU-001: inference(features1, features2)
activate MLModelService

MLModelService -> GPU : MSG-EXC-GPU-002: compute(features1, features2)\n{CUDA, timeout 100ms}
activate GPU

alt [GPU disponible]
    GPU --> MLModelService : MSG-EXC-GPU-003: return Score\n{similitud: 0.97}
    deactivate GPU
else [GPU no disponible]
    GPU --> MLModelService : MSG-EXC-GPU-004: return Error\n{timeout OR connection refused}
    deactivate GPU
    
    MLModelService -> MLModelService : MSG-EXC-GPU-005: fallbackToCPU()\n{Self message}
    note right of MLModelService
      **RNF-UMA-05-004:**
      Latencia aumenta 10x
    end note
    
    MLModelService -> MLModelService : MSG-EXC-GPU-006: computeOnCPU(features1, features2)\n{Self message, timeout 1000ms}
    
    MLModelService --> MLInference : MSG-EXC-GPU-007: return ScoreSimilitud\n{valor: 0.96, cpu: true}
end

deactivate MLModelService

MLInference -> KIZUSHI : MSG-EXC-GPU-008: logGPUFallback(\ntype: "GPUNoDisponible")
activate KIZUSHI
KIZUSHI --> MLInference : MSG-EXC-GPU-009: return confirmation
deactivate KIZUSHI

MLInference -> StakeholderNotif : MSG-EXC-GPU-010: notifySRETeam("GPUNoDisponible")
activate StakeholderNotif
StakeholderNotif -> NOTIFY : MSG-EXC-GPU-011: notifySRETeam()
activate NOTIFY
NOTIFY --> StakeholderNotif : MSG-EXC-GPU-012: return ack
deactivate NOTIFY
StakeholderNotif --> MLInference : MSG-EXC-GPU-013: return Result<void>
deactivate StakeholderNotif

@enduml
```

---

### 8.5. Excepción 5: Merge Falla por Inconsistencia Crítica

```plantuml
@startuml UC05_Exc_MergeFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Merge Falla por Inconsistencia (疾風)

actor "Revisor" as Revisor
participant "API Endpoint" as API
participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "MergeCoordinator" as MergeCoord
participant "Equino Primario" as EquinoPrim
participant "Equino Secundario" as EquinoSec
participant "PersistenceManager" as PersistMgr
participant "KIZUSHI" as KIZUSHI
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY

Revisor -> API : MSG-EXC-M-001: POST /v1/duplicados/merge\n{body: {...}}
API -> DupDetCoord : MSG-EXC-M-002: ejecutarMerge(equinoPrimario, equinoSecundario, deteccionId, config)
activate DupDetCoord

DupDetCoord -> MergeCoord : MSG-EXC-M-003: executeMerge(equinoPrimario, equinoSecundario, deteccionId, config)
activate MergeCoord

MergeCoord -> MergeCoord : MSG-EXC-M-004: validateConsistency(equinoPrimario, equinoSecundario)\n{Self message}

alt [Inconsistencia crítica detectada]
    MergeCoord -> PersistMgr : MSG-EXC-M-005: rollbackTransaction()
    activate PersistMgr
    PersistMgr --> MergeCoord : MSG-EXC-M-006: return Result<void>\n{[rollback completado]}
    deactivate PersistMgr
    
    MergeCoord --> DupDetCoord : MSG-EXC-M-007: return Result.fail()\n{[inconsistencia crítica]}
    deactivate MergeCoord
    
    DupDetCoord -> API : MSG-EXC-M-008: return Error\n{HTTP 409 MERGE_FAILED}
    deactivate DupDetCoord
    
    API -> Revisor : MSG-EXC-M-009: HTTP 409 + error details
    
    DupDetCoord -> KIZUSHI : MSG-EXC-M-010: logError(\ntype: "MergeFailed",\nreason: "Inconsistencia crítica")
    activate KIZUSHI
    KIZUSHI --> DupDetCoord : MSG-EXC-M-011: return confirmation
    deactivate KIZUSHI
    
    DupDetCoord -> StakeholderNotif : MSG-EXC-M-012: notifySRETeam("MergeFailed")
    activate StakeholderNotif
    StakeholderNotif -> NOTIFY : MSG-EXC-M-013: notifySRETeam()
    activate NOTIFY
    NOTIFY --> StakeholderNotif : MSG-EXC-M-014: return ack
    deactivate NOTIFY
    StakeholderNotif --> DupDetCoord : MSG-EXC-M-015: return Result<void>
    deactivate StakeholderNotif
else [Sin inconsistencias]
    MergeCoord -> PersistMgr : MSG-EXC-M-016: executeAtomicMerge()
    activate PersistMgr
    PersistMgr -> EquinoPrim : MSG-EXC-M-017: update()
    activate EquinoPrim
    EquinoPrim --> PersistMgr : MSG-EXC-M-018: return Equino actualizado
    deactivate EquinoPrim
    PersistMgr -> EquinoSec : MSG-EXC-M-019: softDelete()
    activate EquinoSec
    EquinoSec --> PersistMgr : MSG-EXC-M-020: return Equino eliminado
    deactivate EquinoSec
    PersistMgr --> MergeCoord : MSG-EXC-M-021: return Result<MergeIdentidades>
    deactivate PersistMgr
    MergeCoord --> DupDetCoord : MSG-EXC-M-022: return Result<MergeIdentidades>\n{[merge exitoso]}
    deactivate MergeCoord
end

note right of MergeCoord
  **RF-UMA-05-028:**
  **RNF-UMA-05-008**
  Atomicidad garantizada
end note

@enduml
```

---

### 8.6. Excepción 6: Revisor sin KYC Validado

```plantuml
@startuml UC05_Exc_RevisorSinKYC
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Revisor sin KYC Validado (疾風)

participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "RevisionQueueManager" as RevQueueMgr
participant "HITO" as HITO
participant "KYCValidator" as KYCVal
participant "KIZUSHI" as KIZUSHI

DupDetCoord -> RevQueueMgr : MSG-EXC-KYC-001: assignReviewer(deteccion)
activate RevQueueMgr

RevQueueMgr -> HITO : MSG-EXC-KYC-002: findAvailableReviewer()
activate HITO
HITO --> RevQueueMgr : MSG-EXC-KYC-003: return Revisor\n{did: "did:hayate:revisor-456", kyc: false}
deactivate HITO

RevQueueMgr -> KYCVal : MSG-EXC-KYC-004: validateKYC(revisor)
activate KYCVal
KYCVal -> HITO : MSG-EXC-KYC-005: validateKYC(revisorDID)
activate HITO
HITO --> KYCVal : MSG-EXC-KYC-006: return KYCStatus\n{validado: false}
deactivate HITO
KYCVal --> RevQueueMgr : MSG-EXC-KYC-007: return Result.fail()\n{[KYC no validado]}
deactivate KYCVal

RevQueueMgr -> RevQueueMgr : MSG-EXC-KYC-008: findNextAvailableReviewer()\n{Self message}

alt [Otro revisor con KYC disponible]
    RevQueueMgr --> DupDetCoord : MSG-EXC-KYC-009: return Result<ColaRevision>\n{[revisor alternativo asignado]}
    deactivate RevQueueMgr
else [No hay revisores con KYC]
    RevQueueMgr --> DupDetCoord : MSG-EXC-KYC-010: return Result.fail()\n{[no hay revisores con KYC]}
    deactivate RevQueueMgr
    
    DupDetCoord -> API : MSG-EXC-KYC-011: return Error\n{HTTP 403 KYC_NOT_VALIDATED}
    
    DupDetCoord -> KIZUSHI : MSG-EXC-KYC-012: logIntento(\ntype: "KYCNotValidated",\nrevisor: revisorDID)
    activate KIZUSHI
    KIZUSHI --> DupDetCoord : MSG-EXC-KYC-013: return confirmation
    deactivate KIZUSHI
end

note right of KYCVal
  **RF-UMA-05-020:**
  **RS-UMA-05-020**
  KYC obligatorio para revisores
end note

@enduml
```

---

### 8.7. Excepción 7: Timeout en Revisión Manual (24h)

```plantuml
@startuml UC05_Exc_TimeoutRevision
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Timeout en Revisión Manual (疾風)

participant "Job Scheduler" as Scheduler
participant "RevisionQueueManager" as RevQueueMgr
participant "ColaRevisionDuplicados" as Cola
participant "HITO" as HITO
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI

Scheduler -> RevQueueMgr : MSG-EXC-T-001: triggerReassignment()\n{Cada hora}
activate RevQueueMgr

RevQueueMgr -> Cola : MSG-EXC-T-002: findVencidas()
activate Cola
Cola --> RevQueueMgr : MSG-EXC-T-003: return ListaDuplicadosVencidos\n{5 duplicados}
deactivate Cola

loop Para cada duplicado vencido (1..5)
    RevQueueMgr -> RevQueueMgr : MSG-EXC-T-004: checkReasignaciones(cola)\n{Self message}
    
    alt [Reasignaciones < 3]
        RevQueueMgr -> HITO : MSG-EXC-T-005: findAvailableReviewer()
        activate HITO
        HITO --> RevQueueMgr : MSG-EXC-T-006: return NuevoRevisor
        deactivate HITO
        
        RevQueueMgr -> Cola : MSG-EXC-T-007: reasignar(nuevoRevisorDID)
        activate Cola
        Cola --> RevQueueMgr : MSG-EXC-T-008: return Result<void>\n{[reasignado]}
        deactivate Cola
        
        RevQueueMgr -> StakeholderNotif : MSG-EXC-T-009: notifyRevisor(nuevoRevisor)
        activate StakeholderNotif
        StakeholderNotif -> NOTIFY : MSG-EXC-T-010: notifyRevisor()
        activate NOTIFY
        NOTIFY --> StakeholderNotif : MSG-EXC-T-011: return ack
        deactivate NOTIFY
        StakeholderNotif --> RevQueueMgr : MSG-EXC-T-012: return Result<void>
        deactivate StakeholderNotif
    else [Reasignaciones >= 3]
        RevQueueMgr -> RevQueueMgr : MSG-EXC-T-013: escalateToSupervisor(cola)\n{Self message}
        
        RevQueueMgr -> StakeholderNotif : MSG-EXC-T-014: notifySupervisor(cola)
        activate StakeholderNotif
        StakeholderNotif -> NOTIFY : MSG-EXC-T-015: notifySupervisor()
        activate NOTIFY
        NOTIFY --> StakeholderNotif : MSG-EXC-T-016: return ack
        deactivate NOTIFY
        StakeholderNotif --> RevQueueMgr : MSG-EXC-T-017: return Result<void>
        deactivate StakeholderNotif
    end
    
    RevQueueMgr -> AuditMgr : MSG-EXC-T-018: logAuditEntry("ReasignacionAutomatica")
    activate AuditMgr
    AuditMgr -> KIZUSHI : MSG-EXC-T-019: logReasignacion(entry)
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-EXC-T-020: return confirmation
    deactivate KIZUSHI
    AuditMgr --> RevQueueMgr : MSG-EXC-T-021: return Result<void>
    deactivate AuditMgr
end

RevQueueMgr --> Scheduler : MSG-EXC-T-022: return Result<void>\n{[reasignación completada]}
deactivate RevQueueMgr

note right of RevQueueMgr
  **RF-UMA-05-022:**
  **UC05.19 (Reasignación)**
  Timeout de 24h manejado,
  reasignación automática,
  escalado tras 3 intentos
end note

@enduml
```

---

### 8.8. Excepción 8: Accuracy del ML por Debajo de 0.80

```plantuml
@startuml UC05_Exc_AccuracyBajo
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — Accuracy del ML por Debajo de 0.80 (疾風)

participant "MLMetricsMonitor" as MLMetricsMon
participant "MLModel" as MLModel
participant "MLTrainingService" as MLTraining
participant "HeuristicRulesService" as HeuristicSvc
participant "StakeholderNotifier" as StakeholderNotif
participant "NOTIFY" as NOTIFY
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI
participant "EventPublisher" as EventPub
participant "Kafka" as Kafka

MLMetricsMon -> MLMetricsMon : MSG-EXC-A-001: monitorMetrics()\n{Continuous}\n{Self message}

MLMetricsMon -> MLModel : MSG-EXC-A-002: loadRecentMetrics()
activate MLModel
MLModel --> MLMetricsMon : MSG-EXC-A-003: return MetricasRecientes\n{accuracy: 0.78}
deactivate MLModel

MLMetricsMon -> MLMetricsMon : MSG-EXC-A-004: checkAccuracy(mlModel)\n{Self message}

note right of MLMetricsMon
  **RF-UMA-05-021:**
  **UC05.21 (Desactivación)**
  Accuracy < 0.80
end note

MLMetricsMon -> MLTraining : MSG-EXC-A-005: desactivarMLModel(mlModel)
activate MLTraining
MLTraining -> MLModel : MSG-EXC-A-006: desactivar("Accuracy < 0.80")
activate MLModel
MLModel --> MLTraining : MSG-EXC-A-007: return Result<void>\n{[desactivado]}
deactivate MLModel

MLMetricsMon -> HeuristicSvc : MSG-EXC-A-008: activateFallback()
activate HeuristicSvc
HeuristicSvc -> HeuristicSvc : MSG-EXC-A-009: activateFallbackRules()\n{Self message}
HeuristicSvc --> MLMetricsMon : MSG-EXC-A-010: return Result<void>\n{[fallback activado]}
deactivate HeuristicSvc

MLMetricsMon -> StakeholderNotif : MSG-EXC-A-011: notifyMLEngineer("MLModelDesactivado")
activate StakeholderNotif
StakeholderNotif -> NOTIFY : MSG-EXC-A-012: notifyMLEngineer()
activate NOTIFY
NOTIFY --> StakeholderNotif : MSG-EXC-A-013: return ack
deactivate NOTIFY

StakeholderNotif -> StakeholderNotif : MSG-EXC-A-014: notifyEthicsBoard("MLModelDesactivado")\n{Self message}
StakeholderNotif -> NOTIFY : MSG-EXC-A-015: notifyEthicsBoard()
activate NOTIFY
NOTIFY --> StakeholderNotif : MSG-EXC-A-016: return ack
deactivate NOTIFY
StakeholderNotif --> MLMetricsMon : MSG-EXC-A-017: return Result<void>
deactivate StakeholderNotif

MLMetricsMon -> AuditMgr : MSG-EXC-A-018: logAuditEntry("DesactivacionML")
activate AuditMgr
AuditMgr -> KIZUSHI : MSG-EXC-A-019: logDesactivacion(entry)
activate KIZUSHI
KIZUSHI --> AuditMgr : MSG-EXC-A-020: return confirmation
deactivate KIZUSHI
AuditMgr --> MLMetricsMon : MSG-EXC-A-021: return Result<void>
deactivate AuditMgr

MLMetricsMon -> EventPub : MSG-EXC-A-022: publishEvents(MLModelDesactivado)
activate EventPub
EventPub -> Kafka : MSG-EXC-A-023: publish(MLModelDesactivado)
activate Kafka
Kafka --> EventPub : MSG-EXC-A-024: return ack
deactivate Kafka
EventPub --> MLMetricsMon : MSG-EXC-A-025: return Result<void>
deactivate EventPub

MLTraining --> MLMetricsMon : MSG-EXC-A-026: return Result<void>\n{[ML desactivado]}
deactivate MLTraining

@enduml
```

---

### 8.9. Excepción 9: KIZUSHI no Disponible

```plantuml
@startuml UC05_Exc_KIZUSHINoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — KIZUSHI no Disponible (疾風)

participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "Local Buffer" as Buffer
participant "Dead Letter Queue" as DLQ

DupDetCoord -> SealMgr : MSG-EXC-K-001: sealEvents(events)
activate SealMgr

SealMgr -> KIZUSHI : MSG-EXC-K-002: sealWithPQC(events)\n{timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-EXC-K-003: return ltv_archive_refs
    SealMgr --> DupDetCoord : MSG-EXC-K-004: return Result<LTVArchive[]>\n{[sellado OK]}
else [KIZUSHI no disponible]
    KIZUSHI --> SealMgr : MSG-EXC-K-005: return Error\n{timeout OR connection refused}
    
    loop Retry with Exponential Backoff [1..3]
        SealMgr -> KIZUSHI : MSG-EXC-K-006: retrySeal(events)\n{backoff: 1s, 2s, 4s}
        KIZUSHI --> SealMgr : MSG-EXC-K-007: return Error
    end
    
    alt [3 retries fallan]
        SealMgr -> Buffer : MSG-EXC-K-008: bufferEvents(events)\n{máx 1000 eventos}
        Buffer --> SealMgr : MSG-EXC-K-009: return confirmation
        SealMgr -> DLQ : MSG-EXC-K-010: sendToDLQ(events)\n{alert SRE}
        SealMgr --> DupDetCoord : MSG-EXC-K-011: return Result<LTVArchive[]>\n{[eventos en DLQ]}
        DupDetCoord -> API : MSG-EXC-K-012: return HTTP 202 EVENT_PENDING
    else [retry exitoso]
        KIZUSHI --> SealMgr : MSG-EXC-K-013: return ltv_archive_refs
        SealMgr --> DupDetCoord : MSG-EXC-K-014: return Result<LTVArchive[]>\n{[sellado OK]}
        DupDetCoord -> API : MSG-EXC-K-015: return HTTP 201 Created
    end
end

deactivate KIZUSHI
deactivate SealMgr

note right of Buffer
  **RF-UMA-05-043, RF-053:**
  **Excepción 9**
  Buffer + retry + DLQ
end note

@enduml
```

---

### 8.10. Excepción 10: SHUGO IAM no Disponible

```plantuml
@startuml UC05_Exc_SHUGONoDisp
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — SHUGO IAM no Disponible (疾風)

participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "AuthenticationValidator" as AuthVal
participant "SHUGO IAM" as SHUGO

DupDetCoord -> AuthVal : MSG-EXC-S-001: validateToken(token)

AuthVal -> SHUGO : MSG-EXC-S-002: introspectToken(token)\n{timeout 500ms}
activate SHUGO

alt [SHUGO disponible]
    SHUGO --> AuthVal : MSG-EXC-S-003: return Claims
    AuthVal --> DupDetCoord : MSG-EXC-S-004: return Result<Claims>
else [SHUGO no disponible]
    SHUGO --> AuthVal : MSG-EXC-S-005: return Error\n{timeout OR 503}
    AuthVal --> DupDetCoord : MSG-EXC-S-006: return Result.fail()\n{[SHUGO unavailable]}
    DupDetCoord -> API : MSG-EXC-S-007: return HTTP 503 SERVICE_UNAVAILABLE
    API -> API : MSG-EXC-S-008: addHeader("Retry-After: 60")
end

deactivate SHUGO

note right of SHUGO
  **RF-UMA-05-069:**
  **RNF-UMA-05-013**
end note

@enduml
```

---

### 8.11. Excepción 11: Base de Datos Falla

```plantuml
@startuml UC05_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — Base de Datos Falla (疾風)

participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "PersistenceManager" as PersistMgr
participant "PostgreSQL" as DB
participant "KIZUSHI" as KIZUSHI

DupDetCoord -> PersistMgr : MSG-EXC-BD-001: persistData(deteccion)

PersistMgr -> DB : MSG-EXC-BD-002: BEGIN TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-003: return transactionId

PersistMgr -> DB : MSG-EXC-BD-004: INSERT detecciones_duplicados\nINSERT cola_revision\nUPDATE equinos
DB --> PersistMgr : MSG-EXC-BD-005: return Error\n{connection timeout}

PersistMgr -> DB : MSG-EXC-BD-006: ROLLBACK TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-007: return confirmation

PersistMgr --> DupDetCoord : MSG-EXC-BD-008: return Result.fail()\n{[database error]}

DupDetCoord -> API : MSG-EXC-BD-009: return HTTP 500 INTERNAL_ERROR

DupDetCoord -> KIZUSHI : MSG-EXC-BD-010: logFalloBD(\ntype: "DatabaseError",\nerror: "connection timeout")
activate KIZUSHI
KIZUSHI --> DupDetCoord : MSG-EXC-BD-011: return confirmation
deactivate KIZUSHI

note right of PersistMgr
  **RF-UMA-05-082:**
  **RNF-UMA-05-014**
  ACID guarantee
  Sin side effects
end note

@enduml
```

---

### 8.12. Excepción 12: Conflicto Concurrente (Race Condition)

```plantuml
@startuml UC05_Exc_RaceCondition
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — Conflicto Concurrente (疾風)

actor "Coordinador A" as CoordA
actor "Coordinador B" as CoordB
participant "API Endpoint A" as API_A
participant "API Endpoint B" as API_B
participant "DuplicateDetectionCoordinator A" as DupDetCoordA
participant "DuplicateDetectionCoordinator B" as DupDetCoordB
participant "VersionManager" as VersionMgr
participant "PostgreSQL" as DB

par Requests Simultáneos
    CoordA -> API_A : MSG-EXC-RC-001: POST /v1/duplicados/detectar
    API_A -> DupDetCoordA : MSG-EXC-RC-002: detectarDuplicados(equinoId, nuevoIdentificador)
    
    CoordB -> API_B : MSG-EXC-RC-003: POST /v1/duplicados/detectar
    API_B -> DupDetCoordB : MSG-EXC-RC-004: detectarDuplicados(equinoId, nuevoIdentificador)
end

DupDetCoordA -> VersionMgr : MSG-EXC-RC-005: checkVersion(deteccion, dbVersion: 1)
VersionMgr -> DB : MSG-EXC-RC-006: SELECT version FROM detecciones WHERE id = {id}
DB --> VersionMgr : MSG-EXC-RC-007: return version: 1
VersionMgr --> DupDetCoordA : MSG-EXC-RC-008: return Result<void>\n{[versión coincide]}

DupDetCoordB -> VersionMgr : MSG-EXC-RC-009: checkVersion(deteccion, dbVersion: 1)
VersionMgr -> DB : MSG-EXC-RC-010: SELECT version FROM detecciones WHERE id = {id}
DB --> VersionMgr : MSG-EXC-RC-011: return version: 2\n{[actualizado por A]}
VersionMgr --> DupDetCoordB : MSG-EXC-RC-012: return Result.fail()\n{[optimistic locking conflict]}

DupDetCoordA -> DB : MSG-EXC-RC-013: UPDATE detecciones SET version = 2\nWHERE id = {id} AND version = 1
DB --> DupDetCoordA : MSG-EXC-RC-014: return success\n{[primero en actualizar]}

DupDetCoordB -> API_B : MSG-EXC-RC-015: return HTTP 409 CONFLICT\n{message: "La versión de la detección ha cambiado"}
DupDetCoordA -> API_A : MSG-EXC-RC-016: return HTTP 201 Created

note right of VersionMgr
  **RF-UMA-05-087:**
  **RNF-UMA-05-045**
  Optimistic locking previene
  actualizaciones concurrentes
end note

@enduml
```

---

### 8.13. Excepción 13: Feedback Loop Falla

```plantuml
@startuml UC05_Exc_FeedbackFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Feedback Loop Falla (疾風)

participant "DesambiguacionCoordinator" as DesambCoord
participant "FeedbackProcessor" as FeedProc
participant "MLTrainingService" as MLTraining
participant "Local Buffer" as Buffer
participant "Dead Letter Queue" as DLQ

DesambCoord -> FeedProc : MSG-EXC-F-001: processFeedback(deteccionId, feedback)
activate FeedProc

FeedProc -> MLTraining : MSG-EXC-F-002: updateTrainingDataset(feedback)
activate MLTraining

alt [ML Training disponible]
    MLTraining --> FeedProc : MSG-EXC-F-003: return Result<void>\n{[dataset actualizado]}
else [ML Training no disponible]
    MLTraining --> FeedProc : MSG-EXC-F-004: return Error\n{timeout OR connection refused}
    
    loop Retry with Exponential Backoff [1..3]
        FeedProc -> MLTraining : MSG-EXC-F-005: retryUpdateTrainingDataset(feedback)\n{backoff: 1s, 2s, 4s}
        MLTraining --> FeedProc : MSG-EXC-F-006: return Error
    end
    
    alt [3 retries fallan]
        FeedProc -> Buffer : MSG-EXC-F-007: bufferFeedback(feedback)\n{máx 1000 feedbacks}
        Buffer --> FeedProc : MSG-EXC-F-008: return confirmation
        FeedProc -> DLQ : MSG-EXC-F-009: sendToDLQ(feedback)\n{alert ML Engineer}
        FeedProc --> DesambCoord : MSG-EXC-F-010: return Result<void>\n{[feedback en DLQ]}
    else [retry exitoso]
        MLTraining --> FeedProc : MSG-EXC-F-011: return Result<void>\n{[dataset actualizado]}
    end
end

deactivate MLTraining
deactivate FeedProc

note right of FeedProc
  **RF-UMA-05-015, RF-035:**
  Feedback loop con retry,
  buffer local y DLQ
end note

@enduml
```

---

### 8.14. Excepción 14: Ethics Board no Aprueba Modelo

```plantuml
@startuml UC05_Exc_EthicsNoAprueba
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — Ethics Board no Aprueba Modelo (疾風)

actor "ML Engineer" as MLEngineer
participant "API Endpoint" as API
participant "EthicsAuditor" as EthicsAuditor
participant "Ethics Board API" as EthicsAPI
participant "MLModel" as MLModel
participant "KIZUSHI" as KIZUSHI

MLEngineer -> API : MSG-EXC-E-001: POST /v1/ml/models/{id}/request-approval
API -> EthicsAuditor : MSG-EXC-E-002: solicitarAprobacionEthics(mlModelId)
activate EthicsAuditor

EthicsAuditor -> EthicsAPI : MSG-EXC-E-003: submitForApproval(mlModelId)
activate EthicsAPI

alt [Ethics Board aprueba]
    EthicsAPI --> EthicsAuditor : MSG-EXC-E-004: return ApprovalResult\n{aprobado: true}
    deactivate EthicsAPI
    
    EthicsAuditor -> MLModel : MSG-EXC-E-005: aprobarModelo()
    activate MLModel
    MLModel --> EthicsAuditor : MSG-EXC-E-006: return Result<void>\n{[modelo aprobado]}
    deactivate MLModel
    
    EthicsAuditor -> API : MSG-EXC-E-007: return ApprovalResponse\n{status: "approved"}
    deactivate EthicsAuditor
    API -> MLEngineer : MSG-EXC-E-008: HTTP 200 OK\n{modelo aprobado}
else [Ethics Board rechaza]
    EthicsAPI --> EthicsAuditor : MSG-EXC-E-009: return ApprovalResult\n{aprobado: false, razones: [...]}
    deactivate EthicsAPI
    
    EthicsAuditor -> MLModel : MSG-EXC-E-010: bloquearDespliegue()
    activate MLModel
    MLModel --> EthicsAuditor : MSG-EXC-E-011: return Result<void>\n{[despliegue bloqueado]}
    deactivate MLModel
    
    EthicsAuditor -> KIZUSHI : MSG-EXC-E-012: logRechazo(\ntype: "EthicsBoardRejection",\nrazones: [...])
    activate KIZUSHI
    KIZUSHI --> EthicsAuditor : MSG-EXC-E-013: return confirmation
    deactivate KIZUSHI
    
    EthicsAuditor -> API : MSG-EXC-E-014: return ApprovalResponse\n{status: "rejected", razones: [...]}
    deactivate EthicsAuditor
    API -> MLEngineer : MSG-EXC-E-015: HTTP 403 REJECTED\n{modelo rechazado}
    
    MLEngineer -> MLEngineer : MSG-EXC-E-016: ajustarModelo(razones)\n{Self message}
    MLEngineer -> API : MSG-EXC-E-017: POST /v1/ml/models/{id}/request-approval\n{modelo ajustado}
end

note right of EthicsAuditor
  **RF-UMA-05-016:**
  **UC05.16 (Auditar Decisiones ML)**
  Ethics Board revisa modelo,
  aprueba o rechaza con razones
end note

@enduml
```

---

### 8.15. Excepción 15: Payload Demasiado Grande

```plantuml
@startuml UC05_Exc_PayloadGrande
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — Payload Demasiado Grande (疾風)

actor "Actor" as Actor
participant "API Gateway" as Gateway

Actor -> Gateway : MSG-EXC-PAY-001: POST /v1/duplicados/detectar\n{body > 5MB, ej: foto grande}

Gateway -> Gateway : MSG-EXC-PAY-002: validatePayloadSize()\n{Self message}

Gateway -> Actor : MSG-EXC-PAY-003: HTTP 413 PAYLOAD_TOO_LARGE\n{message: "Payload excede límite de 5MB"}

note right of Gateway
  **RF-UMA-05-088:**
  Límite 5MB
end note

@enduml
```

---

### 8.16. Excepción 16: Cross-Tenant Attempt

```plantuml
@startuml UC05_Exc_CrossTenant
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Cross-Tenant Attempt (疾風)

actor "Actor" as Actor
participant "API Endpoint" as API
participant "DuplicateDetectionCoordinator" as DupDetCoord
participant "AuthorizationValidator" as AuthzVal
participant "KIZUSHI" as KIZUSHI

Actor -> API : MSG-EXC-CT-001: POST /v1/duplicados/detectar\n{tenant_id: "tenant-999"}
API -> DupDetCoord : MSG-EXC-CT-002: detectarDuplicados(equinoId, nuevoIdentificador)

DupDetCoord -> AuthzVal : MSG-EXC-CT-003: checkPermission(claims, action)
activate AuthzVal
AuthzVal -> AuthzVal : MSG-EXC-CT-004: validarTenantIsolation()\n{actor.tenant_id != request.tenant_id}
AuthzVal --> DupDetCoord : MSG-EXC-CT-005: return Result.fail()\n{[tenant mismatch]}
deactivate AuthzVal

DupDetCoord -> API : MSG-EXC-CT-006: return HTTP 403 CROSS_TENANT_FORBIDDEN
API -> Actor : MSG-EXC-CT-007: HTTP 403 + error details

DupDetCoord -> KIZUSHI : MSG-EXC-CT-008: logIntentoCrossTenant(\ntype: "CrossTenantAttempt",\nactor: actorDID,\nrequestedTenant: "tenant-999",\nactualTenant: "tenant-123")
activate KIZUSHI
KIZUSHI --> DupDetCoord : MSG-EXC-CT-009: return confirmation
deactivate KIZUSHI

DupDetCoord -> DupDetCoord : MSG-EXC-CT-010: alertarCISO()\n{Self message}

note right of AuthzVal
  **RF-UMA-05-090:**
  **RNF-UMA-05-039**
  BOLA prevention
end note

@enduml
```

---

### 8.17. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC05_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC05 (疾風)

start

:Actor solicita detección de duplicados;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Cargar ML Model;
fork again
  :Verificar circuit breaker;
fork again
  :Extraer features;
fork again
  :Calcular similitud;
fork again
  :Clasificar duplicado;
fork again
  :Ejecutar acción (bloqueo/flaggeo);
fork again
  :Persistir en BD;
fork again
  :Emitir eventos;
fork again
  :Sellar con PQC;
fork again
  :Notificar stakeholders;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (1: No autenticado)
      :Retornar 401;
    case (2: Sin permisos)
      :Retornar 403;
    case (3: ML no disponible)
      :Fallback a reglas heurísticas;
    case (4: GPU no disponible)
      :Fallback a CPU;
    case (5: Merge falla)
      :Rollback + 409;
    case (6: Revisor sin KYC)
      :Reasignar + 403;
    case (7: Timeout revisión)
      :Reasignar + log;
    case (8: Accuracy bajo)
      :Desactivar ML + fallback;
    case (9: KIZUSHI caído)
      :Buffer + retry → 202;
    case (10: SHUGO caído)
      :Retornar 503;
    case (11: BD falla)
      :Rollback → 500;
    case (12: Race condition)
      :Primer request wins → 409;
    case (13: Feedback falla)
      :Buffer + DLQ;
    case (14: Ethics no aprueba)
      :Bloquear despliegue;
    case (15: Payload grande)
      :Retornar 413;
    case (16: Cross-tenant)
      :Retornar 403 + alert CISO;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 200/201/409 según caso;
  stop

endif

@enduml
```

---

## 9. Descripción Detallada de Mensajes

### 9.1. Catálogo de Mensajes (Extracto)

| ID | Mensaje | De | A | Tipo | Parámetros | Retorno | SLA | RFs | RNFs | Regulatory/Ethics |
|----|---------|----|----|------|-----------|---------|-----|-----|------|-------------------|
| **MSG-001** | solicitarDeteccionDuplicados() | Coordinador | WebForm | Sync | equinoId, nuevoIdentificador | — | < 100ms | — | RNF-057 | — |
| **MSG-002** | POST /v1/duplicados/detectar | WebForm | API | Sync | DetectarDuplicadosRequest | HTTP Response | < 500ms | RF-001 | RNF-001 | — |
| **MSG-003** | detectarDuplicados(equinoId, nuevoIdentificador) | API | DupDetCoord | Sync | UUID, Identificador | Result<Deteccion> | < 2500ms | RF-001 a RF-077 | RNF-001 a RNF-087 | IEEE 7010, NIST AI RMF |
| **MSG-004** | validateToken(token) | DupDetCoord | AuthVal | Sync | token: string | Result<Claims> | < 50ms | RF-029 | RNF-037 | — |
| **MSG-005** | introspectToken(token) | AuthVal | SHUGO | Sync | token: string | TokenInfo | < 10ms | RF-029 | RNF-037 | — |
| **MSG-006** | return Claims | SHUGO | AuthVal | Reply | sub, roles, tenant_id | Claims | < 10ms | RF-029 | RNF-037 | — |
| **MSG-007** | return Result<Claims> | AuthVal | DupDetCoord | Reply | Result | Result<Claims> | < 50ms | RF-029 | RNF-037 | — |
| **MSG-008** | checkPermission(claims, action) | DupDetCoord | AuthzVal | Sync | claims: Claims, action: string | Result<boolean> | < 50ms | RF-038 | RNF-038 | — |
| **MSG-009** | evaluatePolicies(claims) | AuthzVal | SHUGO | Sync | claims: Claims | Decision | < 30ms | RF-038 | RNF-038 | — |
| **MSG-010** | return Decision | SHUGO | AuthzVal | Reply | allow/deny | Decision | < 30ms | RF-038 | RNF-038 | — |
| **MSG-011** | return Result<boolean> | AuthzVal | DupDetCoord | Reply | Result | Result<boolean> | < 50ms | RF-038 | RNF-038 | — |
| **MSG-012** | validateOwner(actorDID, equinoId) | DupDetCoord | OwnerVal | Sync | actorDID: DID, equinoId: UUID | Result<void> | < 100ms | RF-005 | RNF-030 | — |
| **MSG-013** | validateOwner(actorDID) | OwnerVal | HITO | Sync | actorDID: DID | OwnerValido | < 50ms | RF-005 | RNF-030 | — |
| **MSG-014** | return OwnerValido | HITO | OwnerVal | Reply | actorDID, tipo, activo | OwnerValido | < 50ms | RF-005 | RNF-030 | — |
| **MSG-015** | return Result<void> | OwnerVal | DupDetCoord | Reply | Result | Result<void> | < 100ms | RF-005 | RNF-030 | — |
| **MSG-016** | validateEquino(equinoId) | DupDetCoord | EquinoVal | Sync | equinoId: UUID | Result<Equino> | < 30ms | RF-003 | RNF-031 | — |
| **MSG-017** | findById(equinoId) | EquinoVal | Equino | Sync | equinoId: UUID | Equino | < 20ms | RF-003 | RNF-031 | — |
| **MSG-018** | return Equino | Equino | EquinoVal | Reply | Equino | Equino | < 20ms | RF-003 | RNF-031 | — |
| **MSG-019** | return Result<Equino> | EquinoVal | DupDetCoord | Reply | Result | Result<Equino> | < 30ms | RF-003 | RNF-031 | — |
| **MSG-020** | checkCircuitBreaker() | DupDetCoord | CBML | Sync | — | CircuitBreakerState | < 10ms | RF-018 | RNF-018 | — |
| **MSG-021** | checkState() | CBML | CBML | Self | — | CircuitBreakerState | < 5ms | RF-018 | RNF-018 | — |
| **MSG-022** | return CircuitBreakerState | CBML | DupDetCoord | Reply | state | CircuitBreakerState | < 10ms | RF-018 | RNF-018 | — |
| **MSG-023** | extractFeatures(nuevoIdentificador) | DupDetCoord | FeatureExt | Sync | identificador: Identificador | Features | < 50ms | RF-003 | RNF-004 | ISO 11784/11785, UELN |
| **MSG-024** | validateMicrochip(microchip) | FeatureExt | SENASA | Sync | microchip: string | SENASAResponse | < 2000ms | RF-003 | RNF-004 | SENASA Res. 211/2019 |
| **MSG-025** | return SENASAResponse | SENASA | FeatureExt | Reply | valido: boolean | SENASAResponse | < 2000ms | RF-003 | RNF-004 | SENASA Res. 211/2019 |
| **MSG-026** | validateUELN(ueln) | FeatureExt | StudBook | Sync | ueln: string | StudBookResponse | < 2000ms | RF-003 | RNF-004 | UELN Standard |
| **MSG-027** | return StudBookResponse | StudBook | FeatureExt | Reply | valido: boolean | StudBookResponse | < 2000ms | RF-003 | RNF-004 | UELN Standard |
| **MSG-028** | return Features | FeatureExt | DupDetCoord | Reply | Features | Features | < 50ms | RF-003 | RNF-004 | ISO 11784/11785, UELN |
| **MSG-029** | calculateSimilarity(features1, features2, mlModelId) | DupDetCoord | MLInference | Sync | features1, features2, mlModelId | ScoreSimilitud | < 500ms | RF-004 | RNF-004 | IEEE 7010 |
| **MSG-030** | inference(features1, features2) | MLInference | MLModelService | Sync | features1, features2 | Score | < 300ms | RF-004 | RNF-004 | IEEE 7010 |
| **MSG-031** | compute(features1, features2) | MLModelService | GPU | Sync | features1, features2 | Score | < 100ms | RF-004 | RNF-004 | — |
| **MSG-032** | return Score | GPU | MLModelService | Reply | similitud: decimal | Score | < 100ms | RF-004 | RNF-004 | — |
| **MSG-033** | return ScoreSimilitud | MLModelService | MLInference | Reply | ScoreSimilitud | ScoreSimilitud | < 300ms | RF-004 | RNF-004 | IEEE 7010 |
| **MSG-034** | return ScoreSimilitud | MLInference | DupDetCoord | Reply | ScoreSimilitud | ScoreSimilitud | < 500ms | RF-004 | RNF-004 | IEEE 7010 |
| **MSG-035** | calculateScore(features1, features2) | DupDetCoord | SimCalc | Sync | features1, features2 | ScoreSimilitud | < 500ms | RF-004 | RNF-004 | — |
| **MSG-036** | aplicarPonderacion() | SimCalc | SimCalc | Self | — | void | < 250ms | RF-004 | RNF-004 | — |
| **MSG-037** | return ScoreSimilitud | SimCalc | DupDetCoord | Reply | ScoreSimilitud | ScoreSimilitud | < 500ms | RF-004 | RNF-004 | — |
| **MSG-038** | calculateConfidence(score) | DupDetCoord | ConfCalc | Sync | score: ScoreSimilitud | ScoreConfianza | < 50ms | RF-003 | RNF-001 | — |
| **MSG-039** | calcularIntervalo() | ConfCalc | ConfCalc | Self | — | void | < 25ms | RF-003 | RNF-001 | — |
| **MSG-040** | return ScoreConfianza | ConfCalc | DupDetCoord | Reply | ScoreConfianza | ScoreConfianza | < 50ms | RF-003 | RNF-001 | — |
| **MSG-041** | loadThresholds(tipo) | DupDetCoord | ThreshMgr | Sync | tipo: TipoIdentificador | Threshold | < 100ms | RF-010, RF-013 | RNF-024 | — |
| **MSG-042** | cargarConfiguracion() | ThreshMgr | ThreshMgr | Self | — | void | < 50ms | RF-010, RF-013 | RNF-024 | — |
| **MSG-043** | return Threshold | ThreshMgr | DupDetCoord | Reply | Threshold | Threshold | < 100ms | RF-010, RF-013 | RNF-024 | — |
| **MSG-044** | makeDecision(score, threshold) | DupDetCoord | MLDecision | Sync | score: ScoreSimilitud, threshold: Threshold | DecisionML | < 100ms | RF-003 | RNF-001 | IEEE 7010 |
| **MSG-045** | compararConThresholds() | MLDecision | MLDecision | Self | — | void | < 50ms | RF-003 | RNF-001 | IEEE 7010 |
| **MSG-046** | return DecisionML | MLDecision | DupDetCoord | Reply | DecisionML | DecisionML | < 100ms | RF-003 | RNF-001 | IEEE 7010 |
| **MSG-047** | bloquearVinculacion() | DupDetCoord | DupDetCoord | Self | — | void | < 10ms | RF-005 | RNF-001 | — |
| **MSG-048** | crear(equinoOrigen, equinoComparado, score, decision) | DupDetCoord | Deteccion | Sync | Equino, Equino, Score, Decision | DeteccionDuplicado | < 20ms | RF-001 | RNF-032 | — |
| **MSG-049** | return DeteccionDuplicado | Deteccion | DupDetCoord | Reply | DeteccionDuplicado | DeteccionDuplicado | < 20ms | RF-001 | RNF-032 | — |
| **MSG-050** | persistData(deteccion) | DupDetCoord | PersistMgr | Sync | deteccion: DeteccionDuplicado | Result<void> | < 80ms | RF-032 | RNF-014, RNF-032 | — |
| **MSG-051** | save() | PersistMgr | Deteccion | Sync | — | DeteccionDuplicado | < 20ms | RF-032 | RNF-032 | — |
| **MSG-052** | return DeteccionDuplicado | Deteccion | PersistMgr | Reply | DeteccionDuplicado | DeteccionDuplicado | < 20ms | RF-032 | RNF-032 | — |
| **MSG-053** | return Result<void> | PersistMgr | DupDetCoord | Reply | Result | Result<void> | < 80ms | RF-032 | RNF-014, RNF-032 | — |
| **MSG-054** | logAuditEntry(actor, accion, recurso) | DupDetCoord | AuditMgr | Sync | actor: DID, accion: string, recurso: string | Result<void> | < 200ms | RF-036 | RNF-041 | ISO 27001 A.12 |
| **MSG-055** | crearAuditEntry() | AuditMgr | AuditMgr | Self | — | AuditEntry | < 100ms | RF-036 | RNF-041 | ISO 27001 A.12 |
| **MSG-056** | logAudit(entry) | AuditMgr | KIZUSHI | Sync | entry: AuditEntry | confirmation | < 100ms | RF-036 | RNF-041 | ISO 27001 A.12 |
| **MSG-057** | return confirmation | KIZUSHI | AuditMgr | Reply | confirmation | confirmation | < 100ms | RF-036 | RNF-041 | ISO 27001 A.12 |
| **MSG-058** | return Result<void> | AuditMgr | DupDetCoord | Reply | Result | Result<void> | < 200ms | RF-036 | RNF-041 | ISO 27001 A.12 |
| **MSG-059** | publishEvents(deteccion) | DupDetCoord | EventPub | Sync | deteccion: DeteccionDuplicado | Result<void> | < 20ms | RF-043 a RF-047 | RNF-051 | — |
| **MSG-060** | publish(topic, key, value) | EventPub | Kafka | Async | topic, key, CloudEvent | ack | < 10ms | RF-043 | RNF-051 | — |
| **MSG-061** | return ack | Kafka | EventPub | Reply | ack | ack | < 10ms | RF-043 | RNF-051 | — |
| **MSG-062** | return Result<void> | EventPub | DupDetCoord | Reply | Result | Result<void> | < 20ms | RF-043 a RF-047 | RNF-051 | — |
| **MSG-063** | sealEvents(events) | DupDetCoord | SealMgr | Sync | events: DomainEvent[] | Result<LTVArchive[]> | < 500ms | RF-042 | RNF-081, RNF-082 | RFC 3126, RFC 3161 |
| **MSG-064** | calculateSHA512(event) | SealMgr | SealMgr | Self | event: DomainEvent | hash: string | < 10ms | RF-042 | RNF-081 | — |
| **MSG-065** | signWithEd25519(hash) | SealMgr | SealMgr | Self | hash: string | signature: string | < 5ms | RF-042 | RNF-081 | — |
| **MSG-066** | signWithMLDSA65(hash) | SealMgr | SealMgr | Self | hash: string | signature: string | < 100ms | RF-042 | RNF-081 | NIST FIPS 204 |
| **MSG-067** | getTimestamp(hash) | SealMgr | KIZUSHI | Sync | hash: string | Timestamp | < 50ms | RF-042 | RNF-081 | RFC 3161 |
| **MSG-068** | return Timestamp | KIZUSHI | SealMgr | Reply | Timestamp | Timestamp | < 50ms | RF-042 | RNF-081 | RFC 3161 |
| **MSG-069** | createLTVArchive(hash, signatures, timestamp) | SealMgr | SealMgr | Self | hash, signatures, timestamp | LTVArchive | < 100ms | RF-042 | RNF-081 | RFC 3126 |
| **MSG-070** | storeInWORM(archive) | SealMgr | KIZUSHI | Sync | archive: LTVArchive | ltv_archive_ref | < 200ms | RF-042 | RNF-082 | RFC 3126 |
| **MSG-071** | return ltv_archive_ref | KIZUSHI | SealMgr | Reply | ltv_archive_ref | string | < 200ms | RF-042 | RNF-082 | RFC 3126 |
| **MSG-072** | return Result<LTVArchive[]> | SealMgr | DupDetCoord | Reply | Result | Result<LTVArchive[]> | < 500ms | RF-042 | RNF-081, RNF-082 | RFC 3126, RFC 3161 |
| **MSG-073** | notifyStakeholders(deteccion) | DupDetCoord | StakeholderNotif | Sync | deteccion: DeteccionDuplicado | Result<void> | < 500ms | RF-054 a RF-059 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-074** | notifyCoordinator(equinoExistente) | StakeholderNotif | NOTIFY | Async | equinoExistente: UUID | ack | < 200ms | RF-054 | RNF-019 | — |
| **MSG-075** | return ack | NOTIFY | StakeholderNotif | Reply | ack | ack | < 200ms | RF-054 | RNF-019 | — |
| **MSG-076** | notifyCoordinator(equinoNuevo) | StakeholderNotif | NOTIFY | Async | equinoNuevo: UUID | ack | < 200ms | RF-055 | RNF-019 | — |
| **MSG-077** | return ack | NOTIFY | StakeholderNotif | Reply | ack | ack | < 200ms | RF-055 | RNF-019 | — |
| **MSG-078** | notifyBlocking(equinoNuevo) | StakeholderNotif | UMA_Others | Sync | equinoNuevo: UUID | confirmation | < 500ms | RF-054 | RNF-019 | — |
| **MSG-079** | return confirmation | UMA_Others | StakeholderNotif | Reply | confirmation | confirmation | < 500ms | RF-054 | RNF-019 | — |
| **MSG-080** | return Result<void> | StakeholderNotif | DupDetCoord | Reply | Result | Result<void> | < 500ms | RF-054 a RF-059 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-081** | return DeteccionDuplicadoResponse | DupDetCoord | API | Sync | DeteccionDuplicadoResponse | HTTP Response | < 10ms | RF-060 | RNF-001 a RNF-003 | — |
| **MSG-082** | return 409 + error details | API | WebForm | Sync | HTTP Response | HTTP Response | < 10ms | RF-060 | RNF-001 a RNF-003 | — |
| **MSG-083** | showError("Duplicado exacto detectado") | WebForm | Coord | Sync | error: string | — | < 50ms | — | RNF-041 a RNF-050 | — |
| **MSG-084** | incrementMetric("duplicados_exactos_detectados_total") | DupDetCoord | DupDetCoord | Self | metricName: string | — | < 5ms | POST-07 | RNF-072 | — |
| **MSG-085** | logAuditTrail(type, actor, resource) | DupDetCoord | KIZUSHI | Async | type, actor, resource | confirmation | < 50ms | POST-08 | RNF-041 | ISO 27001 A.12 |
| **MSG-086** | return confirmation | KIZUSHI | DupDetCoord | Reply | confirmation | confirmation | < 50ms | POST-08 | RNF-041 | ISO 27001 A.12 |

### 9.2. Tipos de Mensajes

| Tipo | Notación | Cantidad en UC05 | Ejemplo |
|------|----------|------------------|---------|
| **Sync** | Línea sólida con flecha cerrada | 110 | detectarDuplicados(equinoId) |
| **Async** | Línea sólida con flecha abierta | 30 | publishEvent(event) |
| **Reply** | Línea punteada con flecha abierta | 110 | return Claims |
| **Self** | Línea que vuelve al mismo objeto | 20 | checkState() |
| **Create** | Línea con flecha abierta a objeto | 10 | new DeteccionDuplicado() |
| **Destroy** | Línea con X en objeto | 0 | — |

### 9.3. Fragmentos de Interacción

| ID | Tipo | Condición | Mensajes |
|----|------|-----------|----------|
| **F-001** | par | Extracción de features en paralelo | MSG-024 a MSG-027 |
| **F-002** | alt | Score > 0.95 / 0.80-0.95 / < 0.80 | MSG-047 a MSG-083 |
| **F-003** | critical | Transacción ACID | MSG-051 a MSG-052 |
| **F-004** | par | Sellado criptográfico en paralelo | MSG-064 a MSG-068 |
| **F-005** | par | Notificaciones en paralelo | MSG-074 a MSG-079 |
| **F-006** | alt | Token válido/inválido | MSG-006, MSG-007 |
| **F-007** | alt | Permisos OK/denegados | MSG-010, MSG-011 |
| **F-008** | alt | Propietario válido/inválido | MSG-014, MSG-015 |
| **F-009** | alt | Equino existe/no existe | MSG-018 |
| **F-010** | alt | Circuit breaker cerrado/abierto | MSG-022 |
| **F-011** | alt | SENASA disponible/no disponible | MSG-025 |
| **F-012** | alt | Stud Book disponible/no disponible | MSG-027 |
| **F-013** | alt | ML Model disponible/no disponible | MSG-033 |
| **F-014** | alt | GPU disponible/no disponible | MSG-032 |
| **F-015** | alt | Merge posible/no posible | MSG-EXC-M-005 |
| **F-016** | alt | Ethics Board aprueba/rechaza | MSG-EXC-E-004 |
| **F-017** | alt | Reasignaciones < 3 / >= 3 | MSG-EXC-T-004 |
| **F-018** | alt | Accuracy < 0.80 / 0.80-0.95 / >= 0.95 | MSG-ALT-D-004 |
| **F-019** | alt | KIZUSHI disponible/no disponible | MSG-EXC-K-002 |
| **F-020** | alt | SHUGO disponible/no disponible | MSG-EXC-S-002 |
| **F-021** | alt | BD disponible/no disponible | MSG-EXC-BD-002 |
| **F-022** | alt | Revisor con KYC/sin KYC | MSG-EXC-KYC-004 |
| **F-023** | alt | Feedback disponible/no disponible | MSG-EXC-F-002 |
| **F-024** | alt | Retraining needed/no needed | MSG-ALT-F-012 |
| **F-025** | loop | Para cada feedback pendiente | MSG-ALT-F-003 |
| **F-026** | loop | Para cada duplicado vencido | MSG-EXC-T-004 |
| **F-027** | loop | Para cada retry | MSG-EXC-K-006 |
| **F-028** | loop | Para cada identificador en batch | MSG-ALT-R-004 |
| **F-029** | par | Requests simultáneos (race condition) | MSG-EXC-RC-001, MSG-EXC-RC-003 |
| **F-030** | opt | Notificación a SENASA | MSG-024, MSG-025 |
| **F-031** | opt | Notificación a Stud Book | MSG-026, MSG-027 |
| **F-032** | opt | Notificación a FEI | MSG-028 |
| **F-033** | opt | Notificación a Ethics Board | MSG-ALT-D-014 |
| **F-034** | opt | Notificación a UMA-01/02/03/04 | MSG-078, MSG-079 |
| **F-035** | break | Error de BD | MSG-EXC-BD-005 |

---

## 10. Matriz de Mensajes vs. Requisitos

### 10.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| **MSG-001 a MSG-003** | RF-001, RF-060 | 2.6% |
| **MSG-004 a MSG-007** | RF-029 | 1.3% |
| **MSG-008 a MSG-011** | RF-038 | 1.3% |
| **MSG-012 a MSG-015** | RF-005 | 1.3% |
| **MSG-016 a MSG-019** | RF-003 | 1.3% |
| **MSG-020 a MSG-022** | RF-018 | 1.3% |
| **MSG-023 a MSG-028** | RF-003 | 1.3% |
| **MSG-029 a MSG-034** | RF-004 | 1.3% |
| **MSG-035 a MSG-037** | RF-004 | 1.3% |
| **MSG-038 a MSG-040** | RF-003 | 1.3% |
| **MSG-041 a MSG-043** | RF-010, RF-013 | 2.6% |
| **MSG-044 a MSG-046** | RF-003 | 1.3% |
| **MSG-047 a MSG-049** | RF-001, RF-005 | 2.6% |
| **MSG-050 a MSG-053** | RF-032 | 1.3% |
| **MSG-054 a MSG-058** | RF-036 | 1.3% |
| **MSG-059 a MSG-062** | RF-043 a RF-053 | 14.3% |
| **MSG-063 a MSG-072** | RF-042 | 1.3% |
| **MSG-073 a MSG-080** | RF-054 a RF-059 | 7.8% |
| **MSG-081 a MSG-083** | RF-060 | 1.3% |
| **MSG-084 a MSG-086** | POST-07, POST-08 | 2.6% |
| **MSG-P-001 a MSG-P-058** | RF-001 a RF-077 | 100% |
| **MSG-ALT-001 a MSG-ALT-019** | RF-017, RF-021 | 2.6% |
| **MSG-ALT-M-001 a MSG-ALT-M-037** | RF-032 | 1.3% |
| **MSG-ALT-R-001 a MSG-ALT-R-022** | RF-022, RF-023 | 2.6% |
| **MSG-ALT-D-001 a MSG-ALT-D-038** | RF-021 | 1.3% |
| **MSG-ALT-E-001 a MSG-ALT-E-029** | RF-016 | 1.3% |
| **MSG-ALT-F-001 a MSG-ALT-F-019** | RF-015, RF-035 | 2.6% |
| **MSG-EXC-001 a MSG-EXC-16** | RF-060 a RF-070, RF-080 a RF-090 | 38.4% |
| **TOTAL** | **77 RFs** | **100%** |

### 10.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Calidad ML** | RNF-021 a RNF-028 | 100% |
| **Escalabilidad** | RNF-029 a RNF-034 | 100% |
| **Seguridad** | RNF-035 a RNF-046 | 100% |
| **Ética en IA** | RNF-047 a RNF-056 | 100% |
| **Usabilidad** | RNF-057 a RNF-066 | 100% |
| **Mantenibilidad** | RNF-067 a RNF-075 | 100% |
| **Compliance** | RNF-076 a RNF-087 | 100% |
| **TOTAL** | **87 RNFs** | **100%** |

### 10.3. Cobertura de Requisitos de Ética en IA

| Categoría RE | REs Cubiertos | % Cobertura |
|--------------|---------------|-------------|
| **Transparencia** | RE-001, RE-002 | 10% |
| **Fairness** | RE-004 | 5% |
| **Accountability** | RE-003, RE-006 | 10% |
| **Privacy** | RE-004 | 5% |
| **Safety** | RE-005 | 5% |
| **Security** | RE-006 | 5% |
| **Inclusiveness** | RE-007 | 5% |
| **Reliability** | RE-008 | 5% |
| **Ethics Oversight** | RE-009, RE-010 | 10% |
| **Stakeholder Engagement** | RE-011 | 5% |
| **Documentation** | RE-012, RE-013 | 10% |
| **Continuous Improvement** | RE-014, RE-015 | 10% |
| **Appeal Mechanism** | RE-016 | 5% |
| **Public Transparency** | RE-017 | 5% |
| **TOTAL** | **20 REs** | **100%** |

---

## 11. Matriz de Mensajes vs. Actividades

### 11.1. Mapeo Actividades → Mensajes

| Actividad (03_Activity_Diagram) | Mensajes (Sequence Diagram) |
|--------------------------------|----------------------------|
| **Solicitar detección de duplicados** | MSG-001, MSG-002 |
| **Validar autenticación** | MSG-004 a MSG-007 |
| **Validar permisos** | MSG-008 a MSG-011 |
| **Validar propietario** | MSG-012 a MSG-015 |
| **Validar equino** | MSG-016 a MSG-019 |
| **Cargar ML Model** | MSG-020 a MSG-022 |
| **Extraer features** | MSG-023 a MSG-028 |
| **Buscar similares** | MSG-029 a MSG-034 |
| **Calcular similitud** | MSG-035 a MSG-037 |
| **Calcular confianza** | MSG-038 a MSG-040 |
| **Cargar thresholds** | MSG-041 a MSG-043 |
| **Clasificar duplicado** | MSG-044 a MSG-046 |
| **Bloquear vinculación** | MSG-047 a MSG-049 |
| **Flaggear para revisión** | MSG-P-007 a MSG-P-011 |
| **Asignar revisor** | MSG-P-012 a MSG-P-022 |
| **Revisar manualmente** | MSG-P-039 a MSG-P-058 |
| **Ejecutar merge** | MSG-ALT-M-001 a MSG-ALT-M-037 |
| **Ejecutar desambiguación** | MSG-ALT-F-001 a MSG-ALT-F-019 |
| **Enviar feedback al ML** | MSG-ALT-F-003 a MSG-ALT-F-011 |
| **Persistir en BD** | MSG-050 a MSG-053 |
| **Emitir eventos** | MSG-059 a MSG-062 |
| **Sellar con PQC + LTV** | MSG-063 a MSG-072 |
| **Notificar a stakeholders** | MSG-073 a MSG-080 |
| **Ajustar thresholds** | MSG-ALT-D-027 a MSG-ALT-D-037 |
| **Desactivar ML** | MSG-ALT-D-005 a MSG-ALT-D-026 |
| **Reasignar revisor** | MSG-ALT-R-001 a MSG-ALT-R-022 |
| **Escalar a supervisor** | MSG-ALT-R-013 a MSG-ALT-R-017 |
| **Auditar ML Model** | MSG-ALT-E-001 a MSG-ALT-E-029 |
| **Retornar 200/201/409** | MSG-081 a MSG-083 |
| **Incrementar métrica** | MSG-084 |
| **Loguear operación** | MSG-085, MSG-086 |

### 11.2. Cobertura de Actividades

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | 60 |
| **Actividades cubiertas por mensajes** | 60 |
| **% Cobertura** | 100% |
| **Mensajes totales** | 180+ |
| **Mensajes sync** | 110 |
| **Mensajes async** | 30 |
| **Mensajes self** | 20 |
| **Mensajes reply** | 110 |

---

## 12. Matriz de Mensajes vs. Estados

### 12.1. Mapeo Estados → Mensajes

| Estado (05_State_Machine_Diagram) | Mensajes (Sequence Diagram) |
|-----------------------------------|----------------------------|
| **Idle** | MSG-001 |
| **ValidatingAuth** | MSG-004 a MSG-007 |
| **ValidatingPerms** | MSG-008 a MSG-011 |
| **LoadingMLModel** | MSG-020 a MSG-022 |
| **FallbackHeuristico** | MSG-ALT-004 a MSG-ALT-010 |
| **ExtractingFeatures** | MSG-023 a MSG-028 |
| **SearchingSimilar** | MSG-029 a MSG-034 |
| **CalculatingSimilarity** | MSG-035 a MSG-037 |
| **ConsolidatingScores** | MSG-038 a MSG-040 |
| **ClassifyingDuplicate** | MSG-041 a MSG-046 |
| **BlockingLink** | MSG-047 a MSG-049 |
| **FlaggingForReview** | MSG-P-007 a MSG-P-011 |
| **AssigningReviewer** | MSG-P-012 a MSG-P-022 |
| **Reviewing** | MSG-P-039 a MSG-P-058 |
| **Merging** | MSG-ALT-M-001 a MSG-ALT-M-037 |
| **Disambiguating** | MSG-ALT-F-001 a MSG-ALT-F-019 |
| **EscalatingSupervisor** | MSG-ALT-R-013 a MSG-ALT-R-017 |
| **EscalatingEthicsBoard** | MSG-ALT-E-001 a MSG-ALT-E-029 |
| **Timeout** | MSG-ALT-R-001 a MSG-ALT-R-022 |
| **ContinuingNormal** | MSG-P-043 |
| **EmittingEvents** | MSG-059 a MSG-062 |
| **Sealing** | MSG-063 a MSG-072 |
| **Notifying** | MSG-073 a MSG-080 |
| **AdjustingThresholds** | MSG-ALT-D-027 a MSG-ALT-D-037 |
| **DeactivatingML** | MSG-ALT-D-005 a MSG-ALT-D-026 |
| **Completed** | MSG-081 a MSG-086 |
| **Failed** | MSG-EXC-001 a MSG-EXC-16 |
| **EventPending** | MSG-EXC-K-008 a MSG-EXC-K-012 |

### 12.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 22 (proceso) + 12 (detección) + 7 (ML Model) = 41 |
| **Estados cubiertos por mensajes** | 41 |
| **% Cobertura** | 100% |

---

## 13. Consideraciones de Concurrencia

### 13.1. Mensajes Paralelos

| Fragmento | Mensajes Paralelos | Sincronización | Duración Total |
|-----------|-------------------|----------------|----------------|
| **F-001** | MSG-024 (SENASA) + MSG-026 (Stud Book) | Join tras todos completados | max(2000ms, 2000ms) = 2000ms |
| **F-003** | MSG-051 a MSG-052 (Persistencia ACID) | Join tras todos completados | max(20ms, 20ms) = 20ms |
| **F-004** | MSG-064 a MSG-068 (Sellado criptográfico) | Join tras todos completados | max(10ms, 5ms, 100ms, 50ms) = 100ms |
| **F-005** | MSG-074 a MSG-079 (Notificaciones) | Join tras todas completadas | max(200ms, 200ms, 500ms) = 500ms |

### 13.2. Consideraciones de Thread Safety

| Componente | Thread Safety | Estrategia |
|------------|---------------|------------|
| **DuplicateDetectionCoordinator** | Stateless | Nuevo por request |
| **AuthenticationValidator** | Stateless + Cache | Thread-safe cache |
| **AuthorizationValidator** | Stateless + Cache | Thread-safe cache |
| **OwnerValidator** | Stateless + Cache | Thread-safe cache |
| **EquinoValidator** | Stateless | Thread-safe |
| **MLInferenceService** | Stateless + Cache | Thread-safe cache |
| **FeatureExtractor** | Stateless | Thread-safe |
| **SimilarityCalculator** | Stateless | Thread-safe |
| **MLDecisionMaker** | Stateless | Thread-safe |
| **ConfidenceCalculator** | Stateless | Thread-safe |
| **ThresholdManager** | Stateless + Cache | Thread-safe cache |
| **HeuristicRulesService** | Stateless | Thread-safe |
| **CircuitBreakerML** | Stateless + Redis | Thread-safe state |
| **RevisionQueueManager** | Stateless + Distributed Lock | Thread-safe lock |
| **RevisionCoordinator** | Stateless | Thread-safe |
| **KYCValidator** | Stateless + Cache | Thread-safe cache |
| **MergeCoordinator** | Stateless | Thread-safe |
| **DesambiguacionCoordinator** | Stateless | Thread-safe |
| **FeedbackProcessor** | Stateless | Thread-safe |
| **MLTrainingService** | Stateless | Thread-safe |
| **MLMetricsMonitor** | Stateless | Thread-safe |
| **EthicsAuditor** | Stateless | Thread-safe |
| **AuditTrailManager** | Stateless | Thread-safe |
| **PersistenceManager** | Stateful (Transaction) | ACID isolation |
| **EventPublisher** | Stateless + Kafka Producer | Idempotent producer |
| **SealingManager** | Stateless + KIZUSHI | Retry + idempotency |
| **StakeholderNotifier** | Stateless | Thread-safe |

### 13.3. Manejo de Race Conditions

| Race Condition | Escenario | Mitigación en Sequence Diagram |
|----------------|-----------|-------------------------------|
| **Doble detección del mismo identificador** | Dos coordinadores detectan simultáneamente | Database constraint `UNIQUE(equino_origen_id, equino_comparado_id, tipo_identificador)` + transaction isolation |
| **Doble asignación del mismo revisor** | Dos duplicados asignados al mismo revisor | Distributed lock en Redis |
| **Doble merge del mismo duplicado** | Dos revisores deciden merge simultáneamente | Optimistic locking con `version` field |
| **Doble desambiguación del mismo duplicado** | Dos revisores deciden desambiguación simultáneamente | Optimistic locking con `version` field |
| **Doble escalado del mismo duplicado** | Timeout + decisión de revisor simultáneos | Estado atómico + transaction isolation |
| **Doble ajuste de thresholds** | Dos ML Engineers ajustan thresholds simultáneamente | Optimistic locking + audit trail |
| **Doble desactivación de ML Model** | Accuracy bajo + ML Engineer desactivan simultáneamente | Estado atómico + transaction isolation |

---

## 14. Consideraciones de Performance

### 14.1. Timings por Mensaje

| Mensaje | p50 | p95 | p99 | SLA |
|---------|-----|-----|-----|-----|
| **MSG-001** | 50ms | 100ms | 200ms | < 200ms |
| **MSG-002** | 100ms | 200ms | 300ms | < 500ms |
| **MSG-003** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **MSG-004 a MSG-007** | 10ms | 40ms | 50ms | < 50ms |
| **MSG-008 a MSG-011** | 20ms | 45ms | 50ms | < 50ms |
| **MSG-012 a MSG-015** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-016 a MSG-019** | 20ms | 25ms | 30ms | < 30ms |
| **MSG-020 a MSG-022** | 5ms | 8ms | 10ms | < 10ms |
| **MSG-023 a MSG-028** | 25ms | 45ms | 50ms | < 50ms |
| **MSG-029 a MSG-034** | 250ms | 450ms | 500ms | < 500ms |
| **MSG-035 a MSG-037** | 250ms | 450ms | 500ms | < 500ms |
| **MSG-038 a MSG-040** | 25ms | 45ms | 50ms | < 50ms |
| **MSG-041 a MSG-043** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-044 a MSG-046** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-047 a MSG-049** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-050 a MSG-053** | 60ms | 75ms | 80ms | < 80ms |
| **MSG-054 a MSG-058** | 100ms | 180ms | 200ms | < 200ms |
| **MSG-059 a MSG-062** | 10ms | 18ms | 20ms | < 20ms |
| **MSG-063 a MSG-072** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-073 a MSG-080** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-081 a MSG-083** | 5ms | 10ms | 20ms | < 20ms |
| **MSG-084 a MSG-086** | 20ms | 40ms | 50ms | < 50ms async |

### 14.2. Optimizaciones de Performance

| Optimización | Mensajes Afectados | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | MSG-005, MSG-006 | -80% latencia | SHUGO token cache |
| **Cache de propietario** | MSG-013, MSG-014 | -90% latencia | HITO cache |
| **Extracción de features en paralelo** | MSG-024, MSG-026 | -50% latencia | Fork SENASA + Stud Book |
| **Cache de validación regulatoria** | MSG-024, MSG-026 | -80% latencia | Redis cache (24h TTL) |
| **Batch inserts** | MSG-051, MSG-052 | -40% latencia | Múltiples INSERTs en una query |
| **Emisión asíncrona** | MSG-060, MSG-074, MSG-076 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | MSG-063 a MSG-072 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | MSG-073 a MSG-080 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | MSG-020 a MSG-022, MSG-029 a MSG-034 | Previene cascading failures | Resilience4j |
| **GPU inference** | MSG-030 a MSG-032 | -90% latencia | GPU Cluster dedicado |

### 14.3. Bottlenecks Identificados

| Bottleneck | Mensajes | Causa | Mitigación | Owner |
|------------|----------|-------|------------|-------|
| **ML Model inference** | MSG-029 a MSG-034 | Cómputo intensivo | GPU Cluster + caching | ML Engineer |
| **Búsqueda de similares** | MSG-029 a MSG-034 | Query compleja en BD | Índices optimizados + caching | DBA Lead |
| **Merge atómico** | MSG-ALT-M-015 a MSG-ALT-M-022 | Transacción compleja | Optimistic locking + retry | Architect |
| **Sellado PQC** | MSG-063 a MSG-072 | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones múltiples** | MSG-073 a MSG-080 | Múltiples destinos | Batch notifications | Integration Lead |
| **Feedback loop** | MSG-ALT-F-003 a MSG-ALT-F-011 | Actualización de dataset | Async + queue | ML Engineer |
| **Auditoría ética** | MSG-ALT-E-001 a MSG-ALT-E-029 | Proceso humano | Workflow optimizado | Ethics Lead |
| **Revisión manual** | MSG-P-039 a MSG-P-058 | Proceso humano | UI optimizada + capacitación | UX Designer |

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Mensaje

| Mensaje | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|---------|----------------------|----------------------------|
| **MSG-002** | HTTPS, JWT validation, rate limiting | Spoofing, DoS |
| **MSG-005** | mTLS, token introspection | Spoofing, tampering |
| **MSG-009** | OPA policies, RBAC/ABAC/ReBAC | Elevation of privilege |
| **MSG-013** | API key, HTTPS | Spoofing |
| **MSG-017** | RLS policies, parameterized queries | SQL injection, BOLA |
| **MSG-024** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-026** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-030** | mTLS, hash verification | Spoofing, tampering |
| **MSG-031** | mTLS, access control | Spoofing, tampering |
| **MSG-048** | Entity creation with validation | Tampering |
| **MSG-051** | ACID transaction, encryption at rest | Tampering |
| **MSG-056** | Audit trail, PQC signatures | Repudiation, tampering |
| **MSG-060** | Idempotency key, at-least-once delivery | Repudiation |
| **MSG-065** | Ed25519 signature | Repudiation |
| **MSG-066** | ML-DSA-65 signature | Repudiation |
| **MSG-070** | WORM storage, LTV archive | Tampering, repudiation |
| **MSG-074** | API key, HTTPS | Spoofing |
| **MSG-076** | API key, HTTPS | Spoofing |
| **MSG-078** | API key, HTTPS | Spoofing |

### 15.2. Privacidad por Mensaje

| Mensaje | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|---------|------------------|----------------------|------------------------|
| **MSG-002** | Datos del identificador, actor | 🟠 Restringido | Encryption in transit, input validation |
| **MSG-013** | Actor metadata | 🟡 Confidencial | Token encryption, minimal disclosure |
| **MSG-017** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, access control |
| **MSG-024** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **MSG-026** | UELN | 🟢 Público | Public data, no special controls |
| **MSG-030** | Features ML | 🔴 Crítico | ZKP, encryption at rest |
| **MSG-048** | Datos de detección | 🟠 Restringido | Encryption at rest, access control |
| **MSG-056** | Audit trail | 🔴 Crítico | PQC signatures, WORM storage |
| **MSG-060** | Evento DuplicadoDetectado | 🟠 Restringido | PII masking in logs |
| **MSG-070** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **MSG-074** | Microchip + equino_id | 🟠 Restringido | Encryption, minimal disclosure |
| **MSG-076** | UELN + equino_id | 🟢 Público | Public data, no special controls |
| **MSG-078** | Datos de bloqueo | 🟠 Restringido | Encryption, minimal disclosure |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Mensajes Afectados |
|---------|----------------|-------------------|
| **Autenticación** | OAuth 2.0 + MFA | MSG-004 a MSG-007 |
| **Autorización** | RBAC + ABAC + ReBAC | MSG-008 a MSG-011 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | MSG-002, MSG-005, MSG-009, MSG-013, MSG-024, MSG-026, MSG-030, MSG-031, MSG-074, MSG-076, MSG-078 |
| **Cifrado en reposo** | AES-256-GCM | MSG-051, MSG-052 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | MSG-065, MSG-066 |
| **Audit trail** | KIZUSHI WORM | MSG-056, MSG-070, MSG-085 |
| **Rate limiting** | Per tenant + endpoint | MSG-002 |
| **Input validation** | JSON Schema + custom | MSG-023, MSG-024 |
| **Output sanitization** | PII masking | MSG-074, MSG-076 |
| **Secret management** | KMS + HSM | MSG-065, MSG-066 |
| **Mass assignment prevention** | DTOs estrictos | MSG-002 |
| **BOLA prevention** | RLS + tenant validation | MSG-017, MSG-048 |
| **Optimistic locking** | Version field | MSG-051, MSG-052 |
| **Append-only enforcement** | Triggers en BD | MSG-056 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, FEI | MSG-024, MSG-026, MSG-030 |
| **Ethics compliance** | IEEE 7010, NIST AI RMF, GDPR Art. 22 | MSG-030, MSG-ALT-E-001 a MSG-ALT-E-029 |

---

## 16. Consideraciones Regulatorias, de Compliance y Éticas

### 16.1. Mensajes con Implicaciones Regulatorias

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| **MSG-024** | SENASA Res. 211/2019 | Validación oficial de microchip | SENASA API call |
| **MSG-026** | UELN Standard | Validación oficial de UELN | Stud Book API call |
| **MSG-030** | ISO 11784/11785 | Formato de microchip | FeatureExtractor |
| **MSG-044** | IEEE 7010 | Explicabilidad de decisiones ML | MLDecisionMaker |
| **MSG-056** | ISO 27001 A.12, SOC 2 | Audit trail inmutable | AuditTrailManager |
| **MSG-065** | NIST FIPS 204 | Firma PQC (ML-DSA-65) | SealingManager |
| **MSG-067** | RFC 3161 | Timestamp de TSA | KIZUSHI |
| **MSG-069** | RFC 3126 | LTV Archive | SealingManager |
| **MSG-070** | RFC 3126 | WORM storage | KIZUSHI |
| **MSG-074** | SENASA Res. 211/2019 | Notificación de detección | SENASA API call |
| **MSG-076** | UELN Standard | Notificación de detección | Stud Book API call |
| **MSG-P-039 a MSG-P-058** | GDPR Art. 22 | Supervisión humana obligatoria | RevisionCoordinator |
| **MSG-ALT-E-001 a MSG-ALT-E-029** | IEEE 7010, NIST AI RMF | Auditoría ética | EthicsAuditor |

### 16.2. Compliance Checklist por Mensaje

| Mensaje | ISO 11784/11785 | UELN | SENASA | FEI | GDPR | RFC 3126 | RFC 3161 | ISO 27001 | SOC 2 | IEEE 7010 | NIST AI RMF |
|---------|:---------------:|:----:|:------:|:---:|:----:|:--------:|:--------:|:---------:|:-----:|:---------:|:-----------:|
| **MSG-024** | ✅ | — | ✅ | — | — | — | — | ✅ | ✅ | — | — |
| **MSG-026** | — | ✅ | — | — | — | — | — | ✅ | ✅ | — | — |
| **MSG-030** | ✅ | — | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ |
| **MSG-044** | — | — | — | — | — | — | — | — | — | ✅ | ✅ |
| **MSG-056** | — | — | — | — | ✅ | — | — | ✅ | ✅ | ✅ | ✅ |
| **MSG-065** | — | — | — | — | — | ✅ | — | ✅ | ✅ | — | — |
| **MSG-067** | — | — | — | — | — | — | ✅ | ✅ | ✅ | — | — |
| **MSG-069** | — | — | — | — | — | ✅ | — | ✅ | ✅ | — | — |
| **MSG-070** | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ | — | — |
| **MSG-074** | — | — | ✅ | — | — | — | — | ✅ | ✅ | — | — |
| **MSG-076** | — | ✅ | — | — | — | — | — | ✅ | ✅ | — | — |
| **MSG-P-039 a MSG-P-058** | — | — | — | — | ✅ | — | — | — | — | ✅ | ✅ |
| **MSG-ALT-E-001 a MSG-ALT-E-029** | — | — | — | — | — | — | — | — | — | ✅ | ✅ |

---

## 17. Trazabilidad

### 17.1. Trazabilidad hacia Atrás

| Elemento del Sequence Diagram | Origen |
|-------------------------------|--------|
| **Lifelines** | `06_Robustness_Diagram.md` (componentes BCE) |
| **Mensajes** | `03_Activity_Diagram.md` (actividades) |
| **Fragmentos** | `01_Requirements_Specification.md` (flujos alternativos/excepción) |
| **Timings** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Seguridad** | `08_SHUGO_Authorization_Matrix.md` (controles) |
| **Regulatorio** | `10_Privacy_Retention_LegalHold.md`, `Compliance_Framework.md` |
| **Ético** | `10_AI_Ethics_Standards.md` (IEEE 7010, NIST AI RMF) |

### 17.2. Trazabilidad hacia Adelante

| Elemento del Sequence Diagram | Destino |
|-------------------------------|---------|
| **Lifelines** | `08_Final_Class_Design.md` (clases) |
| **Mensajes** | `08_Final_Class_Design.md` (métodos) |
| **Fragmentos** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Timings** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Seguridad** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 17.3. Matriz de Trazabilidad Completa

| Mensaje | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|---------|-----|------|-----|--------|------|---------|-------|
| **MSG-001 a MSG-003** | RF-001, RF-060 | RNF-001, RNF-057 | — | — | POST /v1/duplicados/detectar | — | UMA-05-T-E-01 |
| **MSG-004 a MSG-007** | RF-029 | RNF-037 | — | — | SHUGO KAGI | — | UMA-05-T-S-01 |
| **MSG-008 a MSG-011** | RF-038 | RNF-038 | — | — | SHUGO TORII | — | UMA-05-T-S-02 |
| **MSG-012 a MSG-015** | RF-005 | RNF-030 | — | — | HITO | — | UMA-05-T-I-01 |
| **MSG-016 a MSG-019** | RF-003 | RNF-031 | — | BR-UMA-019 | POST /v1/duplicados/detectar | — | UMA-05-T-U-01 |
| **MSG-020 a MSG-022** | RF-018 | RNF-018 | — | — | — | — | UMA-05-T-ML-07 |
| **MSG-023 a MSG-028** | RF-003 | RNF-004 | RE-004 | BR-UMA-058 | SENASA, Stud Book | — | UMA-05-T-ML-02 |
| **MSG-029 a MSG-034** | RF-004 | RNF-004 | RE-001 | BR-UMA-055 | ML Model Service, GPU | — | UMA-05-T-ML-03 |
| **MSG-035 a MSG-037** | RF-004 | RNF-004 | — | BR-UMA-055 | — | — | UMA-05-T-U-02 |
| **MSG-038 a MSG-040** | RF-003 | RNF-001 | RE-001 | BR-UMA-055 | — | — | UMA-05-T-U-03 |
| **MSG-041 a MSG-043** | RF-010, RF-013 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | — | — | UMA-05-T-AD-01 |
| **MSG-044 a MSG-046** | RF-003 | RNF-001 | RE-001, RE-019 | BR-UMA-055 | — | — | UMA-05-T-ML-05 |
| **MSG-047 a MSG-049** | RF-001, RF-005 | RNF-032 | — | BR-UMA-055 | — | DuplicadoDetectado | UMA-05-T-I-02 |
| **MSG-050 a MSG-053** | RF-032 | RNF-014, RNF-032 | — | — | — | — | UMA-05-T-I-08 |
| **MSG-054 a MSG-058** | RF-036 | RNF-041 | RE-003, RE-009 | BR-UMA-083 | KIZUSHI | — | UMA-05-T-I-07 |
| **MSG-059 a MSG-062** | RF-043 a RF-053 | RNF-051 | — | — | Kafka | DuplicadoDetectado | UMA-05-T-I-11 |
| **MSG-063 a MSG-072** | RF-042 | RNF-081, RNF-082 | — | BR-UMA-088 | KIZUSHI | EventSealed | UMA-05-T-I-12 |
| **MSG-073 a MSG-080** | RF-054 a RF-059 | RNF-019 | RE-010 | BR-UMA-089 a BR-093 | NOTIFY, SENASA, Stud Book, FEI, UMA-01/02/03/04 | — | UMA-05-T-I-13 |
| **MSG-081 a MSG-083** | RF-060 | RNF-001 a RNF-003 | — | — | POST /v1/duplicados/detectar | — | UMA-05-T-E-01 |
| **MSG-084 a MSG-086** | POST-07, POST-08 | RNF-072, RNF-041 | — | — | — | — | UMA-05-T-P-01, UMA-05-T-S-04 |

---

## 18. ADRs del Diagrama

### 18.1. ADR-SD-UC05-001: Orchestrator Pattern con DuplicateDetectionCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de detección y resolución de duplicados tiene múltiples operaciones (detección, revisión, merge, desambiguación, feedback) con dependencias complejas, incluyendo ML Model, revisión humana y supervisión ética.
- **Decisión:** Usar DuplicateDetectionCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias:**
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 18.2. ADR-SD-UC05-002: Separación de ML Services en Controls Independientes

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

### 18.3. ADR-SD-UC05-003: Managers Separados para Cada Operación de Resolución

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

### 18.4. ADR-SD-UC05-004: Fragmentos Par (par) para Cálculo de Similitud Multi-Tipo en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Los cálculos de similitud para diferentes tipos de identificadores (microchip, UELN, nombre, foto, características) son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar fragmento `par` para modelar concurrencia explícita en cálculo de similitud multi-tipo.
- **Consecuencias:**
  - ✅ Reduce latencia total (-50% en cálculo de similitud)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 18.5. ADR-SD-UC05-005: Fragmento Critical para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de DeteccionDuplicado + ColaRevision + RevisionManual debe ser atómica.
- **Decisión:** Usar fragmento `critical` para modelar transacción ACID en el diagrama de secuencia.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático en fallo
  - ✅ Modelo fiel a la implementación
  - ⚠️ Bloqueo de recursos durante transacción
  - ⚠️ Posible deadlock en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 18.6. ADR-SD-UC05-006: Fragmentos Opt para Notificaciones Regulatorias Condicionales

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a SENASA, Stud Book y FEI son condicionales (solo si hay microchip, UELN o registro FEI respectivamente).
- **Decisión:** Usar fragmento `opt` para modelar comportamiento condicional en notificaciones regulatorias.
- **Consecuencias:**
  - ✅ Claridad sobre comportamiento condicional
  - ✅ Fácil identificación de paths condicionales
  - ✅ Modelo fiel a la implementación
  - ⚠️ Complejidad de diagrama
  - ⚠️ Requiere testing de ambos paths
  - ⚠️ Necesita documentación clara de condiciones

### 18.7. ADR-SD-UC05-007: Fragmentos Loop para Re-verificación Periódica en Batch

- **Estado**: ✅ Accepted
- **Contexto:** La re-verificación periódica procesa múltiples identificadores en batch cada 12 meses.
- **Decisión:** Usar fragmento `loop` para modelar procesamiento batch en re-verificación periódica.
- **Consecuencias:**
  - ✅ Claridad sobre procesamiento batch
  - ✅ Fácil identificación de iteraciones
  - ✅ Modelo fiel a la implementación
  - ⚠️ Complejidad de diagrama
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita logging de cada iteración

### 18.8. ADR-SD-UC05-008: Timings y SLAs Anotados en Cada Mensaje

- **Estado**: ✅ Accepted
- **Contexto:** Performance es crítico; cada mensaje debe tener SLA documentado, especialmente para APIs regulatorias externas y ML inference.
- **Decisión:** Anotar cada mensaje con SLA, p50, p95, p99 en el diagrama de secuencia, incluyendo anotaciones regulatorias y éticas.
- **Consecuencias:**
  - ✅ Performance expectations claras
  - ✅ Fácil identificación de bottlenecks
  - ✅ Validación automatizable en tests
  - ✅ Compliance regulatorio y ético documentado
  - ⚠️ Diagrama más complejo visualmente
  - ⚠️ Requiere mantenimiento de timings
  - ⚠️ Necesita benchmarks reales para validar

### 18.9. ADR-SD-UC05-009: Fallback Graceful para APIs Regulatorias y ML

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book, FEI y ML Model pueden fallar o tener latencia alta, pero la detección de duplicados no debe bloquearse.
- **Decisión:** Modelar fallback graceful como fragmento `alt` en el diagrama de secuencia, con flag `pending_verification` si la API falla y fallback a reglas heurísticas si ML falla.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas y ML
  - ✅ Detección no bloqueada
  - ⚠️ Posible detección sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 18.10. ADR-SD-UC05-010: Revisión Humana Obligatoria con GDPR Art. 22 Compliance

- **Estado**: ✅ Accepted
- **Contexto:** La revisión de duplicados probables requiere supervisión humana obligatoria para cumplir con GDPR Art. 22.
- **Decisión:** Modelar revisión humana obligatoria como secuencia con validaciones estrictas: KYC validado, justificación obligatoria, audit trail completo.
- **Consecuencias:**
  - ✅ Cumplimiento GDPR Art. 22
  - ✅ Audit trail de decisiones humanas
  - ✅ Accountability clara
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere validación compleja
  - ⚠️ Necesita proceso de apelación

---

## 19. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-UC05-001** | Mensaje síncrono bloquea respuesta | 3 | 4 | 12 | Async para operaciones no críticas | Architect |
| **RISK-SD-UC05-002** | Fragmento par no sincroniza correctamente | 2 | 4 | 8 | Join conditions explícitas + tests | Tech Lead |
| **RISK-SD-UC05-003** | Timings desactualizados vs. realidad | 3 | 3 | 9 | Automated benchmarks en CI/CD | SRE Lead |
| **RISK-SD-UC05-004** | Mensaje asíncrono se pierde | 2 | 4 | 8 | At-least-once delivery + DLQ | Integration Lead |
| **RISK-SD-UC05-005** | Transacción ACID falla parcialmente | 2 | 5 | 10 | Rollback automático + retry | DBA Lead |
| **RISK-SD-UC05-006** | SENASA/Stud Book/FEI APIs caen durante verificación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-SD-UC05-007** | ML Model no disponible | 3 | 5 | 15 | Fallback a reglas heurísticas + alerting | ML Engineer |
| **RISK-SD-UC05-008** | Revisión manual no se completa en timeout | 3 | 3 | 9 | Reasignación automática + escalado | Operations Lead |
| **RISK-SD-UC05-009** | Merge falla por inconsistencia | 2 | 5 | 10 | Validación previa + rollback automático | Architect |
| **RISK-SD-UC05-010** | Feedback loop no mejora ML Model | 3 | 4 | 12 | Monitoreo de métricas + reentrenamiento manual | ML Engineer |

---

## 20. Evolución hacia el Final Class Design

### 20.1. Mapeo de Lifelines a Clases

| Lifeline | Clase en Final Class Design | Método |
|----------|----------------------------|--------|
| **DuplicateDetectionCoordinator** | `DuplicateDetectionCoordinatorService` | `detectarDuplicados()`, `resolverDuplicado()`, `ejecutarMerge()`, `ejecutarDesambiguacion()`, `enviarFeedbackML()`, `ajustarThresholds()`, `auditarDecisionesML()` |
| **AuthenticationValidator** | `AuthenticationValidatorService` | `validateToken(token)` |
| **AuthorizationValidator** | `AuthorizationValidatorService` | `checkPermission(claims, action)` |
| **OwnerValidator** | `OwnerValidatorService` | `validateOwner(actorDID, equinoId)` |
| **EquinoValidator** | `EquinoValidatorService` | `validateEquino(equinoId)` |
| **MLInferenceService** | `MLInferenceServiceService` | `calculateSimilarity(features1, features2, mlModelId)`, `loadMLModel(mlModelId)` |
| **FeatureExtractor** | `FeatureExtractorService` | `extractFeatures(identificador)` |
| **SimilarityCalculator** | `SimilarityCalculatorService` | `calculateScore(features1, features2)` |
| **MLDecisionMaker** | `MLDecisionMakerService` | `makeDecision(score, threshold)` |
| **ConfidenceCalculator** | `ConfidenceCalculatorService` | `calculateConfidence(score)` |
| **ThresholdManager** | `ThresholdManagerService` | `loadThresholds(tipo)`, `adjustThresholds(metrics)` |
| **HeuristicRulesService** | `HeuristicRulesServiceService` | `fallbackToHeuristics(features1, features2)` |
| **CircuitBreakerML** | `CircuitBreakerMLService` | `checkCircuitBreaker()` |
| **RevisionQueueManager** | `RevisionQueueManagerService` | `assignReviewer(deteccion)`, `reassignReviewer(colaId)`, `escalateToSupervisor(colaId)` |
| **RevisionCoordinator** | `RevisionCoordinatorService` | `coordinateReview(deteccionId, decision)` |
| **KYCValidator** | `KYCValidatorService` | `validateKYC(revisorDID)` |
| **MergeCoordinator** | `MergeCoordinatorService` | `executeMerge(equinoPrimario, equinoSecundario, deteccionId, config)` |
| **DesambiguacionCoordinator** | `DesambiguacionCoordinatorService` | `executeDesambiguacion(deteccion, justificacion)` |
| **FeedbackProcessor** | `FeedbackProcessorService` | `processFeedback(deteccionId, feedback)` |
| **MLTrainingService** | `MLTrainingServiceService` | `updateTrainingDataset(feedback)`, `retrainModel()` |
| **MLMetricsMonitor** | `MLMetricsMonitorService` | `monitorMetrics()`, `checkAccuracy(mlModel)` |
| **EthicsAuditor** | `EthicsAuditorService` | `auditMLModel(mlModelId)`, `verifyFairness(mlModel)`, `verifyTransparency(mlModel)`, `verifyAccountability(mlModel)` |
| **AuditTrailManager** | `AuditTrailManagerService` | `logAuditEntry(actor, accion, recurso)` |
| **PersistenceManager** | `DeteccionDuplicadoRepository`, `MLModelRepository` | `save(deteccion)`, `findById(id)`, `findByEquinoId(equinoId)` |
| **EventPublisher** | `EventPublisherService` | `publishEvent(event)` |
| **SealingManager** | `SealingManagerService` | `sealEvent(event)` |
| **StakeholderNotifier** | `StakeholderNotifierService` | `notifyStakeholders(deteccion)` |
| **ResolutionService** | `ResolutionServiceService` | `resolveDuplicate(deteccionId, decision)` |
| **Equino** | `Equino` (Entity) | `load()`, `detectarDuplicados()`, `resolverDuplicado()`, `ejecutarMerge()`, `ejecutarDesambiguacion()`, `enviarFeedbackML()` |
| **DeteccionDuplicado** | `DeteccionDuplicado` (Entity) | `crear()`, `asignarRevisor()`, `resolver()`, `esDuplicadoExacto()`, `esDuplicadoProbable()`, `requiereRevisionManual()` |
| **MLModel** | `MLModel` (Entity) | `loadActivo()`, `activar()`, `desactivar()`, `actualizarMetricas()`, `solicitarAprobacionEthics()`, `esActivo()`, `esAccuracyValido()` |

### 20.2. Mapeo de Mensajes a Métodos

| Mensaje | Método en Clase | Parámetros | Retorno |
|---------|----------------|-----------|---------|
| **MSG-003** | `detectarDuplicados(equinoId, nuevoIdentificador)` | UUID, Identificador | Result<DeteccionDuplicado, Error> |
| **MSG-004** | `validateToken(token)` | token: string | Result<Claims, Error> |
| **MSG-008** | `checkPermission(claims, action)` | claims: Claims, action: string | Result<boolean, Error> |
| **MSG-012** | `validateOwner(actorDID, equinoId)` | actorDID: DID, equinoId: UUID | Result<void, Error> |
| **MSG-016** | `validateEquino(equinoId)` | equinoId: UUID | Result<Equino, Error> |
| **MSG-020** | `checkCircuitBreaker()` | — | CircuitBreakerState |
| **MSG-023** | `extractFeatures(nuevoIdentificador)` | identificador: Identificador | Features |
| **MSG-029** | `calculateSimilarity(features1, features2, mlModelId)` | Features, Features, UUID | ScoreSimilitud |
| **MSG-035** | `calculateScore(features1, features2)` | Features, Features | ScoreSimilitud |
| **MSG-038** | `calculateConfidence(score)` | score: ScoreSimilitud | ScoreConfianza |
| **MSG-041** | `loadThresholds(tipo)` | tipo: TipoIdentificador | Threshold |
| **MSG-044** | `makeDecision(score, threshold)` | score: ScoreSimilitud, threshold: Threshold | DecisionML |
| **MSG-048** | `crear(equinoOrigen, equinoComparado, score, decision)` | Equino, Equino, Score, Decision | DeteccionDuplicado |
| **MSG-050** | `persistData(deteccion)` | deteccion: DeteccionDuplicado | Result<void, Error> |
| **MSG-054** | `logAuditEntry(actor, accion, recurso)` | actor: DID, accion: string, recurso: string | Result<void, Error> |
| **MSG-059** | `publishEvents(deteccion)` | deteccion: DeteccionDuplicado | Result<void, Error> |
| **MSG-063** | `sealEvents(events)` | events: DomainEvent[] | Result<LTVArchive[], Error> |
| **MSG-073** | `notifyStakeholders(deteccion)` | deteccion: DeteccionDuplicado | Result<void, Error> |
| **MSG-P-012** | `assignReviewer(deteccion)` | deteccion: DeteccionDuplicado | Result<ColaRevisionDuplicados, Error> |
| **MSG-P-056** | `resolverDuplicado(deteccionId, decision)` | UUID, DecisionHumana | Result<void, Error> |
| **MSG-ALT-M-003** | `executeMerge(equinoPrimario, equinoSecundario, deteccionId, config)` | Equino, Equino, UUID, MergeConfig | Result<MergeIdentidades, Error> |
| **MSG-ALT-F-001** | `processFeedback(deteccionId, feedback)` | UUID, FeedbackRevisor | Result<void, Error> |
| **MSG-ALT-E-002** | `auditMLModel(mlModelId)` | UUID | Result<AuditReport, Error> |

### 20.3. Consideraciones de Diseño

| Aspecto | Consideración | Impacto en Class Design |
|---------|---------------|------------------------|
| **Stateless Controls** | Todos los Controls son stateless | Singleton scope, thread-safe |
| **Aggregate Root** | Equino es Aggregate Root | Transacciones pasan por Equino |
| **Value Objects** | ScoreSimilitud, Features, DecisionML, etc. son inmutables | Immutable classes, equality by value |
| **Domain Events** | DuplicadoDetectado, DuplicadoProbableDetectado, etc. | Event sourcing pattern |
| **Repository Pattern** | PersistenceManager usa Repository | Interface + implementation |
| **Service Layer** | Controls son services | @Service annotation, transactional |
| **Dependency Injection** | Controls injected en Coordinator | Constructor injection |
| **Error Handling** | Result pattern para errores | Result<T, E> type |
| **Regulatory Compliance** | Validators específicos para SENASA/Stud Book/FEI | Circuit breakers + fallbacks |
| **Ethics Compliance** | EthicsAuditor con supervisión periódica | Audit trail + approval workflow |
| **ML Lifecycle** | MLModel con versionado, métricas, feedback | State machine + feedback loop |
| **CRUD Operations** | Managers separados para cada operación | MergeCoordinator, DesambiguacionCoordinator, FeedbackProcessor |
| **Append-Only Integrity** | AuditTrailManager con triggers de prevención | Inmutabilidad garantizada |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Circuit Breakers** | CircuitBreakerML con estado en Redis | Resiliencia ante fallos de ML |
| **Fallback Graceful** | HeuristicRulesService cuando ML falla | Continuidad del servicio |
| **Human-in-the-Loop** | RevisionCoordinator con KYC validado | GDPR Art. 22 compliance |
| **Feedback Loop** | FeedbackProcessor + MLTrainingService | Mejora continua del ML Model |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-05) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | Actividades mapeadas a mensajes |
| `04_Initial_Domain_Model.md` (UMA-05) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-05) | Estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-05) | Componentes BCE como lifelines |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de mensajes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en MSG-065, MSG-066, MSG-070 |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad en mensajes |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI, GDPR) |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | API contracts |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Simulation** | Simul8, AnyLogic | Simulación de secuencias |
| **Validation** | Custom scripts | Trazabilidad automática |
| **Documentation** | Markdown, Git | Versionado |
| **Testing** | Pact, WireMock | Contract testing |
| **Monitoring** | Datadog, Grafana | Métricas de mensajes |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del Sequence Diagram con 8 diagramas principales (uno por cada operación clave), 6 diagramas de flujos alternativos, 16 diagramas de flujos de excepción, 180+ mensajes documentados, 35 fragmentos de interacción, 60+ lifelines, descripción detallada de mensajes, 3 matrices de trazabilidad, consideraciones de concurrencia/performance/seguridad/privacidad/regulatorias/éticas, 10 ADRs y 10 riesgos |

---

## 23. Anexos

- **Anexo A:** Diagrama de Secuencia Principal (Detección Exacta) en PlantUML (source code)
- **Anexo B:** Diagrama de Secuencia Principal (Detección Probable) en PlantUML (source code)
- **Anexo C:** Diagramas de Flujos Alternativos en PlantUML (source code)
- **Anexo D:** Diagramas de Flujos de Excepción en PlantUML (source code)
- **Anexo E:** Catálogo Completo de Mensajes (CSV)
- **Anexo F:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo G:** Matriz de Mensajes vs. Actividades (CSV)
- **Anexo H:** Matriz de Mensajes vs. Estados (CSV)
- **Anexo I:** Performance Benchmarks por Mensaje
- **Anexo J:** Security Threats por Mensaje (STRIDE)
- **Anexo K:** Privacy Impact por Mensaje (DPIA)
- **Anexo L:** Regulatory Compliance Checklist por Mensaje
- **Anexo M:** Ethics Compliance Checklist por Mensaje
- **Anexo N:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo O:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo P:** CloudEvents Specification (https://cloudevents.io/)
- **Anexo Q:** OpenAPI 3.0 Specification (https://www.openapis.org/)
- **Anexo R:** IEEE 7010 Standard (https://standards.ieee.org/standard/7010-2021.html)
- **Anexo S:** NIST AI RMF (https://www.nist.gov/artificial-intelligence-risk-management-framework)
- **Anexo T:** GDPR Art. 22 - Automated Decision-Making (https://gdpr.eu/article-22)
- **Anexo U:** ISO 11784/11785 - Microchips de Animales
- **Anexo V:** UELN Standard (WAHO)
- **Anexo W:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo X:** FEI Regulations
- **Anexo Y:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Z:** RFC 3126 - Long-Term Validation
- **Anexo AA:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón dinámico de la detección y resolución de duplicados en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de secuencia del UC UMA-05. Acceso obligatorio para Domain Architects, Tech Leads, ML Engineers, Ethics Board, Legal Counsel, Compliance Officers y desarrolladores.</i>
</div>