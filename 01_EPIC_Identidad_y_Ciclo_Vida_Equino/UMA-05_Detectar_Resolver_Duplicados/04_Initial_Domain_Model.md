# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, ML Engineers, Ethics Board, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, ISO/IEC/IEEE 29148, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama de Clases Inicial (UML)](#5-diagrama-de-clases-inicial-uml)
- [6. Aggregate Root: Equino (con detección de duplicados)](#6-aggregate-root-equino-con-detección-de-duplicados)
- [7. Entidades del UC](#7-entidades-del-uc)
- [8. Value Objects del UC](#8-value-objects-del-uc)
- [9. Enumeraciones](#9-enumeraciones)
- [10. Relaciones y Cardinalidades](#10-relaciones-y-cardinalidades)
- [11. Invariantes de Dominio Específicas del UC](#11-invariantes-de-dominio-específicas-del-uc)
- [12. Reglas de Negocio Aplicadas](#12-reglas-de-negocio-aplicadas)
- [13. Ejemplos de Instanciación](#13-ejemplos-de-instanciación)
- [14. Evolución hacia el Modelo Final](#14-evolución-hacia-el-modelo-final)
- [15. Consideraciones de Persistencia](#15-consideraciones-de-persistencia)
- [16. Consideraciones de Seguridad y Privacidad](#16-consideraciones-de-seguridad-y-privacidad)
- [17. Consideraciones Regulatorias y Éticas](#17-consideraciones-regulatorias-y-éticas)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Modelo](#19-adrs-del-modelo)
- [20. Riesgos Específicos del Modelo](#20-riesgos-específicos-del-modelo)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-05: Detectar y Resolver Duplicados**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs anteriores (UMA-01, UMA-02, UMA-03, UMA-04), este UC introduce **nuevas entidades de dominio** específicas del proceso de detección y resolución de duplicados, con particularidades únicas:

- **ML Model como entidad propia** con versionado, métricas y feedback loop
- **Detección en dos niveles**: Exacto (score > 0.95) + Probable (0.80-0.95)
- **Revisión humana obligatoria** (GDPR Art. 22 compliance)
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** por tipo de identificador
- **Ajuste automático** de thresholds según métricas de accuracy
- **Audit trail de decisiones ML** inmutable con firmas PQC
- **Supervisión ética** por Ethics Board
- **Integración bidireccional** con UMA-01, 02, 03, 04

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-05
2. **Identificar entidades y value objects** específicos de detección y resolución
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse durante detección y resolución
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar ML lifecycle** (detección, inference, feedback, ajuste)
10. **Modelar supervisión ética** (auditoría, aprobación, transparencia)
11. **Modelar integración bidireccional** con otros UCs

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) | UMA-05 (Detección Duplicados) |
|---------|---------------------|---------------------|------------------------|---------------------|------------------------------|
| **Aggregate Root** | Equino (creación) | EquinoNN (creación) | Equino (actualización + migración) | Equino (gestión CRUD) | **Equino (detección + resolución)** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD completo | **Detect + Resolve** |
| **Entidades nuevas** | — | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada | HistorialEstados, DIDMigracion, AlertaRegularizacion | HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion | **DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric** |
| **VOs nuevos** | Microchip, UELN, etc. | DIDProvisional, CodigoCasoNN | DIDDefinitivo, TransicionEstado | EstadoVerificacion, JustificacionDesvinculacion | **ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue** |
| **Domain Events** | EquinoRegistrado | EquinoNNCreado | EquinoRegularizado, DIDMigrado | IdentificadorVinculado, Verificado, Actualizado, Desvinculado | **DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado** |
| **ML Integration** | No | No | No | Opcional | **Sí (core)** |
| **Ethics Oversight** | No | No | No | No | **Sí (obligatorio)** |
| **Human Review** | No | No | No | Opcional | **Sí (obligatorio para probables)** |
| **Feedback Loop** | No | No | No | No | **Sí** |
| **Two-Level Detection** | No | No | No | No | **Sí** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con detección de duplicados)
- ✅ **7 Entidades nuevas**: DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric
- ✅ **12 Value Objects**: ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue, TipoDeteccion, TipoResolucion, ScoreConfianza, FeedbackRevisor, AuditEntry, MLEvent
- ✅ **10 Enumeraciones**: TipoDeteccionEnum, TipoResolucionEnum, EstadoRevisionEnum, EstadoMergeEnum, EstadoMLModelEnum, TipoSimilitudEnum, NivelDuplicadoEnum, TipoFeedbackEnum, EstadoThresholdEnum, MLDecisionTypeEnum
- ✅ **7 Domain Events**: DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado
- ✅ **2 Repository Interfaces**: DeteccionDuplicadoRepository, MLModelRepository
- ✅ **20 Relaciones** con cardinalidades
- ✅ **25 Invariantes de dominio** específicas del UC
- ✅ **22 Reglas de negocio** aplicadas
- ✅ **8 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + audit trail + ML artifacts)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, ZKP, encryption, GDPR Art. 22)
- ✅ **Consideraciones regulatorias y éticas** (ISO 11784/11785, UELN, SENASA, IEEE 7010, NIST AI RMF, GDPR Art. 22, Ley 14.346)
- ✅ **Trazabilidad completa** hacia requisitos y otros documentos
- ✅ **10 ADRs** específicos del modelo
- ✅ **10 Riesgos** específicos

### 1.5. No Alcance

- ❌ Modelo completo del EPIC (→ `01_EPIC_Domain_Model.md`)
- ❌ Máquina de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Modelo de datos específico (→ `10_UC_Specific_Data_Model.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-05) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | **Flujos**: actividades que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración bidireccional**: detección en tiempo real |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `03_Business_Rules_Catalog.md` (EPIC) | **Reglas**: BR-UMA-053 a BR-UMA-100 |
| `04_Identifier_Standards.md` (EPIC) | **Estándares**: ISO 11784/11785, UELN, SENASA |
| `10_AI_Ethics_Standards.md` (EPIC) | **Ética**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` (EPIC) | **Privacidad**: GDPR Art. 22, ZKP |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC05 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla detección y resolución de duplicados) |
| **Entity** | DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric |
| **Value Object** | ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue |
| **Domain Event** | DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado |
| **Repository** | DeteccionDuplicadoRepository, MLModelRepository (interfaces) |
| **Factory** | DeteccionFactory, MergeFactory, MLModelFactory |
| **Service (Domain)** | DeteccionService, MLInferenceService, EthicsAuditService |
| **Service (Application)** | DuplicadoDetectionCoordinator, RevisionManualCoordinator, MergeCoordinator, MLTrainingCoordinator |
| **Specification** | DuplicadoExacto, DuplicadoProbable, MergePosible, EthicsCompliant, MLAccuracyValido |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **IEEE 7010** | Well-being metrics para IA (transparencia, fairness, accountability) |
| **NIST AI RMF** | AI risk management (fallback, circuit breakers, monitoring) |
| **GDPR Art. 22** | Automated decision-making (revisión humana obligatoria) |
| **ISO 11784/11785** | Formato y validación de microchips |
| **UELN Standard (WAHO)** | Formato y validación de UELN |
| **SENASA Res. 211/2019** | Validación oficial de microchips en Argentina |
| **W3C DID Core** | Identidad descentralizada en eventos |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |
| **Ley 14.346 (AR)** | Bienestar animal, trazabilidad completa |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 15 Principios

| # | Principio | Descripción | Implementación en UC05 |
|---|-----------|-------------|----------------------|
| **DM-UC05-1** | **Aggregate-Centric** | Equino es el aggregate root | Todas las operaciones de detección y resolución pasan por Equino |
| **DM-UC05-2** | **Immutability by Default** | VOs son inmutables | ScoreSimilitud, Features, DecisionML, DecisionHumana son inmutables |
| **DM-UC05-3** | **Value Object Richness** | Conceptos del dominio son VOs | ScoreSimilitud, Features, Threshold, MLMetricValue |
| **DM-UC05-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 25 invariantes documentadas |
| **DM-UC05-5** | **Domain Events** | Cambios emiten eventos | 7 eventos específicos de UC05 |
| **DM-UC05-6** | **Privacy by Design** | Privacidad integrada en el modelo | ZKP para features ML, Publication Firewall |
| **DM-UC05-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en eventos y audit trail |
| **DM-UC05-8** | **Versioning** | ML Models versionados | MLModel entity con semver |
| **DM-UC05-9** | **Append-Only Integrity** | Audit trail inmutable | AuditEntry VO con triggers de prevención |
| **DM-UC05-10** | **Regulatory Compliance** | Cumple regulaciones de identificación | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM-UC05-11** | **Ethics Compliance** | Cumple estándares éticos de IA | IEEE 7010, NIST AI RMF, GDPR Art. 22 |
| **DM-UC05-12** | **Interoperability** | Compatible con estándares externos | W3C DID, ISO, UELN, SENASA |
| **DM-UC05-13** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM-UC05-14** | **Human-in-the-Loop** | Revisión humana obligatoria | RevisionManual entity con KYC |
| **DM-UC05-15** | **Feedback Loop** | Aprendizaje continuo del ML | FeedbackRevisor VO + MLModel retraining |

### 3.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Operación** | Crear | Crear | Actualizar + Migrar | CRUD completo | **Detect + Resolve** |
| **Entidades** | 4 | 6 | 7 | 5 | **7** (DeteccionDuplicado, ColaRevision, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric) |
| **Value Objects** | 8 | 10 | 10 | 10 | **12** (ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue, TipoDeteccion, TipoResolucion, ScoreConfianza, FeedbackRevisor, AuditEntry, MLEvent) |
| **Enumeraciones** | 5 | 6 | 6 | 9 | **10** (+ TipoDeteccion, TipoResolucion, EstadoRevision, EstadoMerge, EstadoMLModel, TipoSimilitud, NivelDuplicado, TipoFeedback, EstadoThreshold, MLDecisionType) |
| **Domain Events** | 1 | 4 | 4 | 5 | **7** (DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado) |
| **Repositories** | 1 | 1 | 1 | 2 | **2** (DeteccionDuplicadoRepository, MLModelRepository) |
| **Factories** | 1 | 2 | 2 | 3 | **3** (DeteccionFactory, MergeFactory, MLModelFactory) |
| **Specifications** | 3 | 5 | 5 | 4 | **5** (DuplicadoExacto, DuplicadoProbable, MergePosible, EthicsCompliant, MLAccuracyValido) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC05 en el Modelo del EPIC

```plantuml
@startuml UC05_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC05 en el EPIC 01 (疾風)

package "📦 EPIC 01: Modelo Completo" {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Identificador" as Identificador
    rectangle "Propietario" as Propietario
    rectangle "Genealogía" as Genealogia
    rectangle "DocumentoEquino" as Documento
    rectangle "AtributoVersionado" as Atributo
    rectangle "HistorialEstados" as HistorialEstados
    rectangle "HistorialIdentificadores" as HistorialIDs
}

package "🎯 UC05: Subconjunto Usado" {
    rectangle "Equino (detección + resolución)" as EquinoUC
    rectangle "DeteccionDuplicado" as Deteccion
    rectangle "ColaRevisionDuplicados" as Cola
    rectangle "RevisionManual" as Revision
    rectangle "MergeIdentidades" as Merge
    rectangle "Desambiguacion" as Desamb
    rectangle "MLModel" as ML
    rectangle "MLMetric" as Metric
    rectangle "ScoreSimilitud, Features\nDecisionML, DecisionHumana\nThreshold, MLMetricValue" as VOs
}

package "🔗 Integración Bidireccional" {
    rectangle "UMA-01\n(Creación ID)" as UMA01
    rectangle "UMA-02\n(Creación NN)" as UMA02
    rectangle "UMA-03\n(Regularización)" as UMA03
    rectangle "UMA-04\n(Gestión IDs)" as UMA04
}

Equino --> EquinoUC : "Detecta + Resuelve"
EquinoUC --> Deteccion : "Registra detección"
EquinoUC --> Cola : "Asigna a revisión"
EquinoUC --> Revision : "Ejecuta revisión"
EquinoUC --> Merge : "Fusiona identidades"
EquinoUC --> Desamb : "Desambigua"
EquinoUC --> ML : "Usa para inference"
ML --> Metric : "Monitorea"
ML --> VOs : "Usa"

UMA01 --> EquinoUC : "Dispara detección"
UMA02 --> EquinoUC : "Dispara detección"
UMA03 --> EquinoUC : "Dispara detección"
UMA04 --> EquinoUC : "Dispara detección"

EquinoUC --> UMA01 : "Bloquea si duplicado"
EquinoUC --> UMA02 : "Bloquea si duplicado"
EquinoUC --> UMA03 : "Bloquea si duplicado"
EquinoUC --> UMA04 : "Bloquea si duplicado"

note right of EquinoUC
  **Aggregate Root:**
  - Controla detección
  - Controla resolución
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con ML Model
end note

note right of ML
  **ML Model:**
  - Versionado semver
  - Métricas accuracy
  - Feedback loop
  - Ethics Board approval
  - Circuit breaker
end note

note right of Revision
  **Revisión Humana:**
  - KYC validado
  - Decisión documentada
  - Justificación obligatoria
  - GDPR Art. 22 compliance
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC05) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 7 | 10+ (+ Dataset, TrainingJob, EthicsAudit) |
| **Value Objects** | 12 | 15+ (+ FairnessMetrics, BiasReport) |
| **Enumeraciones** | 10 | 12+ (+ TipoBias, NivelRiesgo) |
| **Relaciones** | 20 | 28+ |
| **Invariantes** | 25 | 35+ |
| **Domain Events** | 7 | 20+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC05_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial — UC UMA-05: Detectar y Resolver Duplicados (疾風)

package "🐎 Aggregate: Equino" {
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - nombre: string
        - raza: string?
        - sexo: Sexo
        - fechaNacimiento: Date?
        - capa: string?
        - estadoVital: EstadoVital
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - identificadores: Identificador[]
        - deteccionesDuplicados: DeteccionDuplicado[]
        - revisionesManuales: RevisionManual[]
        - merges: MergeIdentidades[]
        - desambiguaciones: Desambiguacion[]
        - domainEvents: DomainEvent[]
        + static load(id: UUID, repo: EquinoRepository): Result<Equino, Error>
        + detectarDuplicados(nuevoIdentificador: Identificador): Result<DeteccionDuplicado, Error>
        + resolverDuplicado(deteccionId: UUID, decision: DecisionHumana): Result<void, Error>
        + ejecutarMerge(equinoSecundarioId: UUID, config: MergeConfig): Result<MergeIdentidades, Error>
        + ejecutarDesambiguacion(deteccionId: UUID, justificacion: string): Result<Desambiguacion, Error>
        + enviarFeedbackML(deteccionId: UUID, feedback: FeedbackRevisor): Result<void, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
}

package "🔍 Entity: DeteccionDuplicado" {
    class DeteccionDuplicado <<Entity>> {
        - id: UUID
        - equinoOrigenId: UUID
        - equinoComparadoId: UUID
        - identificadorOrigen: Identificador
        - identificadorComparado: Identificador
        - tipoDeteccion: TipoDeteccionEnum
        - scoreSimilitud: ScoreSimilitud
        - featuresExtraidas: Features
        - decisionML: DecisionML
        - decisionHumana: DecisionHumana?
        - estado: EstadoRevisionEnum
        - revisorAsignadoDID: DID?
        - fechaAsignacion: DateTime?
        - fechaRevision: DateTime?
        - tenantId: UUID
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(equinoOrigen: Equino, equinoComparado: Equino, score: ScoreSimilitud, decision: DecisionML): Result<DeteccionDuplicado, Error>
        + asignarRevisor(revisorDID: DID): Result<void, Error>
        + resolver(decision: DecisionHumana): Result<void, Error>
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
        + requiereRevisionManual(): boolean
    }
}

package "📋 Entity: ColaRevisionDuplicados" {
    class ColaRevisionDuplicados <<Entity>> {
        - id: UUID
        - deteccionId: UUID
        - revisorDID: DID
        - prioridad: integer
        - fechaAsignacion: DateTime
        - fechaLimiteRevision: DateTime
        - estado: EstadoRevisionEnum
        - reasignaciones: integer
        + static crear(deteccionId: UUID, revisorDID: DID, prioridad: integer): Result<ColaRevisionDuplicados, Error>
        + reasignar(nuevoRevisorDID: DID): Result<void, Error>
        + escalarASupervisor(): Result<void, Error>
        + estaVencida(): boolean
    }
}

package "👤 Entity: RevisionManual" {
    class RevisionManual <<Entity>> {
        - id: UUID
        - deteccionId: UUID
        - revisorDID: DID
        - decision: DecisionHumana
        - justificacion: string
        - kycValidado: boolean
        - fechaRevision: DateTime
        - auditEntry: AuditEntry
        + static crear(deteccionId: UUID, revisorDID: DID, decision: DecisionHumana, justificacion: string): Result<RevisionManual, Error>
        + validarKYC(): Result<void, Error>
        + esValida(): boolean
    }
}

package "🔗 Entity: MergeIdentidades" {
    class MergeIdentidades <<Entity>> {
        - id: UUID
        - equinoPrimarioId: UUID
        - equinoSecundarioId: UUID
        - deteccionId: UUID
        - tipoMerge: TipoMergeEnum
        - camposFusionados: string[]
        - camposPreservados: string[]
        - didDefinitivoPreservado: DIDDefinitivo
        - historialPreservado: boolean
        - referenciasActualizadas: integer
        - fechaMerge: DateTime
        - auditEntry: AuditEntry
        + static crear(equinoPrimario: Equino, equinoSecundario: Equino, deteccionId: UUID, config: MergeConfig): Result<MergeIdentidades, Error>
        + ejecutar(): Result<void, Error>
        + rollback(): Result<void, Error>
        + esAtomico(): boolean
    }
}

package "🔀 Entity: Desambiguacion" {
    class Desambiguacion <<Entity>> {
        - id: UUID
        - deteccionId: UUID
        - equinoOrigenId: UUID
        - equinoComparadoId: UUID
        - revisorDID: DID
        - justificacion: string
        - feedbackML: FeedbackRevisor
        - fechaDesambiguacion: DateTime
        - auditEntry: AuditEntry
        + static crear(deteccionId: UUID, equinoOrigen: Equino, equinoComparado: Equino, revisorDID: DID, justificacion: string): Result<Desambiguacion, Error>
        + enviarFeedbackML(): Result<void, Error>
        + esValida(): boolean
    }
}

package "🤖 Entity: MLModel" {
    class MLModel <<Entity>> {
        - id: UUID
        - nombre: string
        - version: string
        - tipo: TipoMLModelEnum
        - estado: EstadoMLModelEnum
        - accuracy: decimal
        - precision: decimal
        - recall: decimal
        - f1Score: decimal
        - fechaEntrenamiento: DateTime
        - fechaActivacion: DateTime
        - fechaDesactivacion: DateTime?
        - hashIntegridad: string
        - ethicsBoardApproved: boolean
        - datasetEntrenamientoId: UUID
        - tenantId: UUID
        - metadata: JSONB
        + static crear(nombre: string, version: string, tipo: TipoMLModelEnum): Result<MLModel, Error>
        + activar(): Result<void, Error>
        + desactivar(razon: string): Result<void, Error>
        + actualizarMetricas(metricas: MLMetricValue): Result<void, Error>
        + solicitarAprobacionEthics(): Result<void, Error>
        + esActivo(): boolean
        + esAccuracyValido(): boolean
    }
}

package "📊 Entity: MLMetric" {
    class MLMetric <<Entity>> {
        - id: UUID
        - mlModelId: UUID
        - accuracy: decimal
        - precision: decimal
        - recall: decimal
        - f1Score: decimal
        - falsePositiveRate: decimal
        - falseNegativeRate: decimal
        - fairnessScore: decimal
        - fechaMedicion: DateTime
        - datasetId: UUID
        + static crear(mlModelId: UUID, metricas: MLMetricValue): Result<MLMetric, Error>
        + esAccuracyValido(): boolean
        + esFairnessValido(): boolean
    }
}

package "🆔 Value Objects" {
    class ScoreSimilitud <<Value Object>> {
        - valor: decimal
        - tipoSimilitud: TipoSimilitudEnum
        + static crear(valor: decimal, tipo: TipoSimilitudEnum): Result<ScoreSimilitud, Error>
        + validar(): boolean
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
        + esNoDuplicado(): boolean
    }
    
    class Features <<Value Object>> {
        - microchipFeatures: JSONB?
        - uelnFeatures: JSONB?
        - nombreFeatures: JSONB?
        - fotoFeatures: JSONB?
        - caracteristicasFeatures: JSONB?
        - fechaExtraccion: DateTime
        + static crear(equino: Equino): Result<Features, Error>
        + validar(): boolean
    }
    
    class DecisionML <<Value Object>> {
        - tipoDeteccion: TipoDeteccionEnum
        - scoreConfianza: ScoreConfianza
        - featuresUsadas: string[]
        - modeloVersion: string
        - fechaDecision: DateTime
        - explicabilidad: string
        + static crear(tipo: TipoDeteccionEnum, score: ScoreConfianza, modelo: string): Result<DecisionML, Error>
        + validar(): boolean
        + esExplicable(): boolean
    }
    
    class DecisionHumana <<Value Object>> {
        - tipoResolucion: TipoResolucionEnum
        - revisorDID: DID
        - justificacion: string
        - fechaDecision: DateTime
        - kycValidado: boolean
        + static crear(tipo: TipoResolucionEnum, revisorDID: DID, justificacion: string): Result<DecisionHumana, Error>
        + validar(): boolean
        + tieneJustificacionSuficiente(): boolean
    }
    
    class Threshold <<Value Object>> {
        - tipoIdentificador: TipoIdentificadorEnum
        - limiteExacto: decimal
        - limiteProbable: decimal
        - fechaActualizacion: DateTime
        - actualizadoPor: DID
        + static crear(tipo: TipoIdentificadorEnum, exacto: decimal, probable: decimal): Result<Threshold, Error>
        + validar(): boolean
        + clasificar(score: ScoreSimilitud): TipoDeteccionEnum
    }
    
    class MLMetricValue <<Value Object>> {
        - accuracy: decimal
        - precision: decimal
        - recall: decimal
        - f1Score: decimal
        - falsePositiveRate: decimal
        - falseNegativeRate: decimal
        - fairnessScore: decimal
        - fechaMedicion: DateTime
        + static crear(accuracy: decimal, precision: decimal, recall: decimal, f1: decimal): Result<MLMetricValue, Error>
        + validar(): boolean
        + esAccuracyValido(): boolean
        + esFairnessValido(): boolean
    }
    
    class ScoreConfianza <<Value Object>> {
        - valor: decimal
        - intervalo: string
        + static crear(valor: decimal): Result<ScoreConfianza, Error>
        + validar(): boolean
    }
    
    class FeedbackRevisor <<Value Object>> {
        - deteccionId: UUID
        - decisionCorrecta: boolean
        - tipoFeedback: TipoFeedbackEnum
        - comentarios: string
        - revisorDID: DID
        - fechaFeedback: DateTime
        + static crear(deteccionId: UUID, decisionCorrecta: boolean, tipo: TipoFeedbackEnum, comentarios: string): Result<FeedbackRevisor, Error>
        + validar(): boolean
    }
    
    class AuditEntry <<Value Object>> {
        - actorDID: DID
        - accion: string
        - recurso: string
        - fecha: DateTime
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        + static crear(actorDID: DID, accion: string, recurso: string): Result<AuditEntry, Error>
        + validar(): boolean
        + esInmutable(): boolean
    }
    
    class MLEvent <<Value Object>> {
        - tipo: string
        - modeloId: UUID
        - modeloVersion: string
        - fecha: DateTime
        - datos: JSONB
        + static crear(tipo: string, modeloId: UUID, version: string): Result<MLEvent, Error>
        + validar(): boolean
    }
}

package "🎭 Enumeraciones" {
    enum TipoDeteccionEnum {
        Exacto
        Probable
        NoDuplicado
    }
    
    enum TipoResolucionEnum {
        Merge
        MergeParcial
        Desambiguacion
        EscaladoSupervisor
        EscaladoEthicsBoard
    }
    
    enum EstadoRevisionEnum {
        Pendiente
        Asignado
        EnRevision
        Resuelto
        Reasignado
        Escalado
        Timeout
    }
    
    enum EstadoMergeEnum {
        Pendiente
        Ejecutando
        Completado
        Fallido
        Rollback
    }
    
    enum EstadoMLModelEnum {
        Entrenando
        Validando
        Activo
        Desactivado
        Obsoleto
    }
    
    enum TipoSimilitudEnum {
        Microchip
        UELN
        Nombre
        Foto
        Caracteristicas
        Compuesta
    }
    
    enum NivelDuplicadoEnum {
        Exacto
        Probable
        Posible
        NoDuplicado
    }
    
    enum TipoFeedbackEnum {
        Positivo
        Negativo
        Neutral
        Correccion
    }
    
    enum EstadoThresholdEnum {
        Activo
        Inactivo
        Ajustando
    }
    
    enum MLDecisionTypeEnum {
        Deteccion
        Clasificacion
        Prediccion
        Clustering
    }
    
    enum TipoMergeEnum {
        Completo
        Parcial
        Selectivo
    }
    
    enum TipoMLModelEnum {
        SimilitudMicrochip
        SimilitudUELN
        SimilitudNombre
        SimilitudFoto
        SimilitudCaracteristicas
        Compuesto
    }
}

package "🎪 Domain Events" {
    class DuplicadoDetectado <<Event>> {
        + deteccionId: UUID
        + equinoOrigenId: UUID
        + equinoComparadoId: UUID
        + tipoDeteccion: TipoDeteccionEnum
        + scoreSimilitud: ScoreSimilitud
        + timestamp: DateTime
    }
    
    class DuplicadoProbableDetectado <<Event>> {
        + deteccionId: UUID
        + equinoOrigenId: UUID
        + equinoComparadoId: UUID
        + scoreSimilitud: ScoreSimilitud
        + revisorAsignadoDID: DID
        + timestamp: DateTime
    }
    
    class DuplicadoResuelto <<Event>> {
        + deteccionId: UUID
        + tipoResolucion: TipoResolucionEnum
        + revisorDID: DID
        + timestamp: DateTime
    }
    
    class IdentidadesFusionadas <<Event>> {
        + mergeId: UUID
        + equinoPrimarioId: UUID
        + equinoSecundarioId: UUID
        + tipoMerge: TipoMergeEnum
        + camposFusionados: string[]
        + timestamp: DateTime
    }
    
    class DesambiguacionCompletada <<Event>> {
        + desambiguacionId: UUID
        + equinoOrigenId: UUID
        + equinoComparadoId: UUID
        + revisorDID: DID
        + feedbackEnviado: boolean
        + timestamp: DateTime
    }
    
    class MLModelDesactivado <<Event>> {
        + mlModelId: UUID
        + razon: string
        + accuracyAnterior: decimal
        + timestamp: DateTime
    }
    
    class ThresholdAjustado <<Event>> {
        + thresholdId: UUID
        + tipoIdentificador: TipoIdentificadorEnum
        + limiteExactoAnterior: decimal
        + limiteExactoNuevo: decimal
        + limiteProbableAnterior: decimal
        + limiteProbableNuevo: decimal
        + timestamp: DateTime
    }
}

' Relaciones
Equino "1" *-- "0..*" DeteccionDuplicado : "registra"
Equino "1" *-- "0..*" RevisionManual : "ejecuta"
Equino "1" *-- "0..*" MergeIdentidades : "fusiona"
Equino "1" *-- "0..*" Desambiguacion : "desambigua"
Equino "1" *-- "0..*" Identificador : "tiene"

DeteccionDuplicado "1" -- "1" ScoreSimilitud : "tiene score"
DeteccionDuplicado "1" -- "1" Features : "tiene features"
DeteccionDuplicado "1" -- "1" DecisionML : "tiene decisión ML"
DeteccionDuplicado "0..1" -- "0..1" DecisionHumana : "tiene decisión humana"
DeteccionDuplicado "1" -- "0..1" ColaRevisionDuplicados : "asignado a"

RevisionManual "1" -- "1" DecisionHumana : "contiene"
RevisionManual "1" -- "1" AuditEntry : "firmado con"

MergeIdentidades "1" -- "1" AuditEntry : "firmado con"
MergeIdentidades "1" -- "1" DIDDefinitivo : "preserva"

Desambiguacion "1" -- "1" FeedbackRevisor : "envía feedback"
Desambiguacion "1" -- "1" AuditEntry : "firmado con"

MLModel "1" *-- "0..*" MLMetric : "monitorea"
MLModel "1" -- "1" MLEvent : "emite eventos"

note right of Equino
  **Aggregate Root:**
  - Controla detección
  - Controla resolución
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con ML Model
end note

note right of DeteccionDuplicado
  **Entidad Principal:**
  - Dos niveles (exacto/probable)
  - Score de similitud
  - Features extraídas
  - Decisiones ML + humana
end note

note right of MLModel
  **ML Model:**
  - Versionado semver
  - Métricas accuracy
  - Feedback loop
  - Ethics Board approval
  - Circuit breaker
end note

note right of RevisionManual
  **Revisión Humana:**
  - KYC validado
  - Decisión documentada
  - Justificación obligatoria
  - GDPR Art. 22 compliance
end note

@enduml
```

---

## 6. Aggregate Root: Equino (con detección de duplicados)

### 6.1. Descripción

**Equino** es el **Aggregate Root** del caso de uso UMA-05. Representa un equino sobre el cual se ejecutan operaciones de detección y resolución de duplicados. El aggregate controla todas las transacciones relacionadas con detección, revisión manual, merge, desambiguación y feedback al ML Model.

**Responsabilidades:**

1. Gestionar la detección de duplicados sobre identificadores existentes
2. Coordinar la revisión manual de duplicados probables
3. Ejecutar merge atómico de identidades cuando se confirma duplicado
4. Ejecutar desambiguación cuando se confirma que no es duplicado
5. Enviar feedback al ML Model para mejora continua
6. Mantener audit trail inmutable de todas las decisiones
7. Emitir eventos de dominio para trazabilidad
8. Integrarse bidireccionalmente con UMA-01, 02, 03, 04
9. Firmar cambios con PQC + LTV
10. Controlar visibilidad y privacidad

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `didDefinitivo` | DIDDefinitivo | ✅ | DID definitivo del equino | W3C DID Core |
| `nombre` | string | ✅ | Nombre del equino | 1-100 chars |
| `raza` | string? | ❌ | Raza del equino | Catálogo de razas |
| `sexo` | Sexo | ✅ | Sexo biológico | Macho/Hembra/Capon |
| `fechaNacimiento` | Date? | ❌ | Fecha de nacimiento | No futura, no < 1950 |
| `capa` | string? | ❌ | Color/pelaje | Catálogo de capas |
| `estadoVital` | EstadoVital | ✅ | Estado en ciclo de vida | NN/Activo/En_Rescate/etc. |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime? | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado |
| `identificadores` | Identificador[] | ✅ | Lista de identificadores | Al menos 1 |
| `deteccionesDuplicados` | DeteccionDuplicado[] | ✅ | Detecciones de duplicados | Audit trail |
| `revisionesManuales` | RevisionManual[] | ✅ | Revisiones manuales ejecutadas | Audit trail |
| `merges` | MergeIdentidades[] | ✅ | Merges de identidades | Audit trail |
| `desambiguaciones` | Desambiguacion[] | ✅ | Desambiguaciones ejecutadas | Audit trail |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar equino | UUID, EquinoRepository | Result<Equino, Error> | EquinoNoEncontradoError |
| `detectarDuplicados(nuevoIdentificador)` | Detectar duplicados para nuevo identificador | Identificador | Result<DeteccionDuplicado, Error> | MLNoDisponibleError |
| `resolverDuplicado(deteccionId, decision)` | Resolver duplicado con decisión humana | UUID, DecisionHumana | Result<void, Error> | DeteccionNoEncontradaError, DecisionInvalidaError |
| `ejecutarMerge(equinoSecundarioId, config)` | Ejecutar merge atómico de identidades | UUID, MergeConfig | Result<MergeIdentidades, Error> | MergeNoPosibleError, InconsistenciaError |
| `ejecutarDesambiguacion(deteccionId, justificacion)` | Ejecutar desambiguación | UUID, string | Result<Desambiguacion, Error> | DeteccionNoEncontradaError |
| `enviarFeedbackML(deteccionId, feedback)` | Enviar feedback al ML Model | UUID, FeedbackRevisor | Result<void, Error> | FeedbackInvalidoError |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC05-001** | Score entre 0.0 y 1.0 | Todo score de similitud debe estar en rango válido | `score.valor >= 0.0 AND score.valor <= 1.0` |
| **INV-UC05-002** | Detección inmutable | Una detección no puede modificarse después de creada | `deteccion.isReadOnly()` |
| **INV-UC05-003** | Revisión con KYC | Todo revisor debe tener KYC validado | `revision.revisor.kycValidado == true` |
| **INV-UC05-004** | Justificación obligatoria | Toda decisión humana debe tener justificación >= 50 chars | `decision.justificacion.length >= 50` |
| **INV-UC05-005** | Merge atómico | Merge debe ser todo o nada | `merge.isAtomic()` |
| **INV-UC05-006** | Historial preservado en merge | Merge debe preservar historial completo | `merge.historialPreservado == true` |
| **INV-UC05-007** | DID definitivo preservado | Merge debe mantener DID definitivo del primario | `merge.didDefinitivoPreservado != null` |
| **INV-UC05-008** | Audit trail completo | Todas las decisiones deben estar registradas | `auditEntries.length >= decisionesRealizadas` |
| **INV-UC05-009** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `eventos.all(e => e.firmaPQC.valida())` |
| **INV-UC05-010** | ML accuracy > 0.95 | ML Model activo debe tener accuracy > 0.95 | `mlModel.accuracy > 0.95` |
| **INV-UC05-011** | ML fairness válido | ML Model debe pasar fairness tests | `mlModel.fairnessScore > 0.90` |
| **INV-UC05-012** | Ethics Board approval | ML Model debe tener aprobación del Ethics Board | `mlModel.ethicsBoardApproved == true` |
| **INV-UC05-013** | Thresholds configurables | Thresholds deben estar configurados por tipo | `thresholds.all(t => t.valido)` |
| **INV-UC05-014** | Feedback loop completo | Feedback debe preservarse para reentrenamiento | `feedbacks.length >= revisionesCompletadas` |
| **INV-UC05-015** | Versionado de ML Models | ML Models deben estar versionados con semver | `mlModel.version.matches(semverRegex)` |
| **INV-UC05-016** | Circuit breaker ML | ML Model debe tener circuit breaker | `mlModel.circuitBreaker.configurado` |
| **INV-UC05-017** | Fallback a reglas | Si ML falla, debe haber fallback | `fallbackReglas.configurado` |
| **INV-UC05-018** | Revisión humana obligatoria | Duplicados probables requieren revisión humana | `duplicadosProbables.all(d => d.revisionManual != null)` |
| **INV-UC05-019** | Explicabilidad ML | Decisiones ML deben ser explicables | `decisionesML.all(d => d.explicabilidad != null)` |
| **INV-UC05-020** | Transparencia thresholds | Thresholds deben ser públicos | `thresholds.publicados` |
| **INV-UC05-021** | Right to appeal | Usuarios deben poder apelar decisiones ML | `mecanismoApelacion.configurado` |
| **INV-UC05-022** | Integración bidireccional | UC05 debe integrarse con UMA-01/02/03/04 | `integracionesUCs.activas` |
| **INV-UC05-023** | Tenant isolation | Detecciones deben estar aisladas por tenant | `detecciones.all(d => d.tenantId == equino.tenantId)` |
| **INV-UC05-024** | PII encryption | Features ML deben estar cifradas | `encryption.check(features)` |
| **INV-UC05-025** | Consentimiento para ML | Usuarios deben consentir uso de ML | `consent.check(actor, equino)` |

---

## 7. Entidades del UC

### 7.1. DeteccionDuplicado

**Descripción:** Representa una detección de duplicado entre dos equinos. Es la entidad principal del UC05 y soporta detección en dos niveles (exacto y probable), con integración al ML Model para cálculo de score de similitud.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único del registro | UUID v4 |
| `equinoOrigenId` | UUID | ✅ | FK al equino origen | UUID válido |
| `equinoComparadoId` | UUID | ✅ | FK al equino comparado | UUID válido, diferente de origen |
| `identificadorOrigen` | Identificador | ✅ | Identificador del equino origen | Entidad válida |
| `identificadorComparado` | Identificador | ✅ | Identificador del equino comparado | Entidad válida |
| `tipoDeteccion` | TipoDeteccionEnum | ✅ | Tipo de detección (Exacto/Probable/NoDuplicado) | Enum válido |
| `scoreSimilitud` | ScoreSimilitud | ✅ | Score de similitud calculado | 0.0-1.0 |
| `featuresExtraidas` | Features | ✅ | Features extraídas para ML | JSON válido |
| `decisionML` | DecisionML | ✅ | Decisión del ML Model | Entidad válida |
| `decisionHumana` | DecisionHumana? | ❌ | Decisión del revisor humano | Si revisión manual |
| `estado` | EstadoRevisionEnum | ✅ | Estado de la revisión | Enum válido |
| `revisorAsignadoDID` | DID? | ❌ | DID del revisor asignado | Si duplicado probable |
| `fechaAsignacion` | DateTime? | ❌ | Fecha de asignación | Si duplicado probable |
| `fechaRevision` | DateTime? | ❌ | Fecha de revisión | Si fue revisado |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(equinoOrigen, equinoComparado, score, decision)` | Factory method | Equino, Equino, ScoreSimilitud, DecisionML | Result<DeteccionDuplicado, Error> |
| `asignarRevisor(revisorDID)` | Asignar revisor | DID | Result<void, Error> |
| `resolver(decision)` | Resolver con decisión humana | DecisionHumana | Result<void, Error> |
| `esDuplicadoExacto()` | Verificar si es duplicado exacto | — | boolean |
| `esDuplicadoProbable()` | Verificar si es duplicado probable | — | boolean |
| `requiereRevisionManual()` | Verificar si requiere revisión manual | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-DET-001** | Score válido | Score debe estar entre 0.0 y 1.0 |
| **INV-DET-002** | Equinos diferentes | equinoOrigenId != equinoComparadoId |
| **INV-DET-003** | Inmutabilidad | Una vez creada, no puede modificarse (solo agregarse datos) |
| **INV-DET-004** | Decisión ML presente | Toda detección debe tener decisión ML |
| **INV-DET-005** | Revisión humana para probables | Duplicados probables deben tener revisión humana |
| **INV-DET-006** | Tenant isolation | Detección pertenece a un único tenant |

---

### 7.2. ColaRevisionDuplicados

**Descripción:** Representa la cola de revisión de duplicados probables, con asignación automática a revisores, timeouts y reasignaciones.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `deteccionId` | UUID | ✅ | FK a DeteccionDuplicado | UUID válido |
| `revisorDID` | DID | ✅ | DID del revisor asignado | DID válido + KYC |
| `prioridad` | integer | ✅ | Prioridad de revisión | >= 0 |
| `fechaAsignacion` | DateTime | ✅ | Fecha de asignación | No futura |
| `fechaLimiteRevision` | DateTime | ✅ | Fecha límite (24h) | > fechaAsignacion |
| `estado` | EstadoRevisionEnum | ✅ | Estado de la revisión | Enum válido |
| `reasignaciones` | integer | ✅ | Número de reasignaciones | >= 0 |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(deteccionId, revisorDID, prioridad)` | Factory method | UUID, DID, integer | Result<ColaRevisionDuplicados, Error> |
| `reasignar(nuevoRevisorDID)` | Reasignar a otro revisor | DID | Result<void, Error> |
| `escalarASupervisor()` | Escalar a supervisor | — | Result<void, Error> |
| `estaVencida()` | Verificar si está vencida | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-COLA-001** | Revisor con KYC | Revisor debe tener KYC validado |
| **INV-COLA-002** | Fecha límite válida | fechaLimiteRevision > fechaAsignacion |
| **INV-COLA-003** | Máximo 3 reasignaciones | Si reasignaciones > 3, escalar a supervisor |
| **INV-COLA-004** | Estado consistente | Estado debe coincidir con fecha de revisión |

---

### 7.3. RevisionManual

**Descripción:** Representa una revisión manual ejecutada por un revisor humano con KYC validado. Es obligatoria para duplicados probables (GDPR Art. 22 compliance).

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `deteccionId` | UUID | ✅ | FK a DeteccionDuplicado | UUID válido |
| `revisorDID` | DID | ✅ | DID del revisor | DID válido + KYC |
| `decision` | DecisionHumana | ✅ | Decisión del revisor | VO válido |
| `justificacion` | string | ✅ | Justificación de la decisión | Mín 50 chars |
| `kycValidado` | boolean | ✅ | Si el revisor tiene KYC validado | true |
| `fechaRevision` | DateTime | ✅ | Fecha de revisión | No futura |
| `auditEntry` | AuditEntry | ✅ | Entrada de audit trail | VO válido + PQC |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(deteccionId, revisorDID, decision, justificacion)` | Factory method | UUID, DID, DecisionHumana, string | Result<RevisionManual, Error> |
| `validarKYC()` | Validar KYC del revisor | — | Result<void, Error> |
| `esValida()` | Verificar validez de revisión | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-REV-001** | KYC obligatorio | Revisor debe tener KYC validado |
| **INV-REV-002** | Justificación mínima | Justificación debe tener >= 50 chars |
| **INV-REV-003** | Audit trail firmado | Audit entry debe tener firma PQC |
| **INV-REV-004** | Decisión documentada | Decisión debe estar completamente documentada |

---

### 7.4. MergeIdentidades

**Descripción:** Representa un merge atómico de dos identidades de equinos cuando se confirma que son el mismo equino.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoPrimarioId` | UUID | ✅ | FK al equino primario | UUID válido |
| `equinoSecundarioId` | UUID | ✅ | FK al equino secundario | UUID válido |
| `deteccionId` | UUID | ✅ | FK a DeteccionDuplicado | UUID válido |
| `tipoMerge` | TipoMergeEnum | ✅ | Tipo de merge (Completo/Parcial/Selectivo) | Enum válido |
| `camposFusionados` | string[] | ✅ | Lista de campos fusionados | No vacío |
| `camposPreservados` | string[] | ✅ | Lista de campos preservados | Puede estar vacío |
| `didDefinitivoPreservado` | DIDDefinitivo | ✅ | DID definitivo preservado | W3C DID |
| `historialPreservado` | boolean | ✅ | Si historial fue preservado | true |
| `referenciasActualizadas` | integer | ✅ | Número de referencias actualizadas | >= 0 |
| `fechaMerge` | DateTime | ✅ | Fecha del merge | No futura |
| `auditEntry` | AuditEntry | ✅ | Entrada de audit trail | VO válido + PQC |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(equinoPrimario, equinoSecundario, deteccionId, config)` | Factory method | Equino, Equino, UUID, MergeConfig | Result<MergeIdentidades, Error> |
| `ejecutar()` | Ejecutar merge atómico | — | Result<void, Error> |
| `rollback()` | Rollback del merge | — | Result<void, Error> |
| `esAtomico()` | Verificar atomicidad | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-MERGE-001** | Atomicidad | Merge debe ser atómico (todo o nada) |
| **INV-MERGE-002** | Historial preservado | Historial completo debe preservarse |
| **INV-MERGE-003** | DID definitivo preservado | DID definitivo del primario debe mantenerse |
| **INV-MERGE-004** | Referencias actualizadas | Todas las referencias deben actualizarse |
| **INV-MERGE-005** | Audit trail firmado | Audit entry debe tener firma PQC |

---

### 7.5. Desambiguacion

**Descripción:** Representa una desambiguación cuando se confirma que dos identificadores similares NO pertenecen al mismo equino.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `deteccionId` | UUID | ✅ | FK a DeteccionDuplicado | UUID válido |
| `equinoOrigenId` | UUID | ✅ | FK al equino origen | UUID válido |
| `equinoComparadoId` | UUID | ✅ | FK al equino comparado | UUID válido |
| `revisorDID` | DID | ✅ | DID del revisor | DID válido |
| `justificacion` | string | ✅ | Justificación de la desambiguación | Mín 50 chars |
| `feedbackML` | FeedbackRevisor | ✅ | Feedback para ML Model | VO válido |
| `fechaDesambiguacion` | DateTime | ✅ | Fecha de desambiguación | No futura |
| `auditEntry` | AuditEntry | ✅ | Entrada de audit trail | VO válido + PQC |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(deteccionId, equinoOrigen, equinoComparado, revisorDID, justificacion)` | Factory method | UUID, Equino, Equino, DID, string | Result<Desambiguacion, Error> |
| `enviarFeedbackML()` | Enviar feedback al ML Model | — | Result<void, Error> |
| `esValida()` | Verificar validez de desambiguación | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-DES-001** | Justificación mínima | Justificación debe tener >= 50 chars |
| **INV-DES-002** | Feedback enviado | Feedback debe enviarse al ML Model |
| **INV-DES-003** | Audit trail firmado | Audit entry debe tener firma PQC |
| **INV-DES-004** | Revisor identificado | Revisor debe estar identificado con DID |

---

### 7.6. MLModel

**Descripción:** Representa un modelo de ML usado para detección de duplicados, con versionado, métricas, feedback loop y aprobación del Ethics Board.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombre` | string | ✅ | Nombre del modelo | 1-255 chars |
| `version` | string | ✅ | Versión semver | Semver válido |
| `tipo` | TipoMLModelEnum | ✅ | Tipo de modelo | Enum válido |
| `estado` | EstadoMLModelEnum | ✅ | Estado del modelo | Enum válido |
| `accuracy` | decimal | ✅ | Accuracy del modelo | 0.0-1.0 |
| `precision` | decimal | ✅ | Precision del modelo | 0.0-1.0 |
| `recall` | decimal | ✅ | Recall del modelo | 0.0-1.0 |
| `f1Score` | decimal | ✅ | F1-Score del modelo | 0.0-1.0 |
| `fechaEntrenamiento` | DateTime | ✅ | Fecha de entrenamiento | No futura |
| `fechaActivacion` | DateTime | ✅ | Fecha de activación | >= fechaEntrenamiento |
| `fechaDesactivacion` | DateTime? | ❌ | Fecha de desactivación | > fechaActivacion |
| `hashIntegridad` | string | ✅ | Hash SHA-512 del modelo | 128 chars hex |
| `ethicsBoardApproved` | boolean | ✅ | Aprobado por Ethics Board | true para activación |
| `datasetEntrenamientoId` | UUID | ✅ | FK al dataset de entrenamiento | UUID válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `metadata` | JSONB | ❌ | Metadatos adicionales | JSON válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombre, version, tipo)` | Factory method | string, string, TipoMLModelEnum | Result<MLModel, Error> |
| `activar()` | Activar modelo | — | Result<void, Error> |
| `desactivar(razon)` | Desactivar modelo | string | Result<void, Error> |
| `actualizarMetricas(metricas)` | Actualizar métricas | MLMetricValue | Result<void, Error> |
| `solicitarAprobacionEthics()` | Solicitar aprobación | — | Result<void, Error> |
| `esActivo()` | Verificar si está activo | — | boolean |
| `esAccuracyValido()` | Verificar accuracy | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ML-001** | Accuracy mínimo | Accuracy debe ser > 0.95 para activación |
| **INV-ML-002** | Fairness score | Fairness debe ser > 0.90 |
| **INV-ML-003** | Ethics approval | Debe tener aprobación del Ethics Board |
| **INV-ML-004** | Hash integridad | Hash debe coincidir con modelo |
| **INV-ML-005** | Versionado semver | Versión debe cumplir semver |
| **INV-ML-006** | Fechas consistentes | fechaEntrenamiento <= fechaActivacion |

---

### 7.7. MLMetric

**Descripción:** Representa una medición de métricas del ML Model en un punto en el tiempo.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `mlModelId` | UUID | ✅ | FK a MLModel | UUID válido |
| `accuracy` | decimal | ✅ | Accuracy | 0.0-1.0 |
| `precision` | decimal | ✅ | Precision | 0.0-1.0 |
| `recall` | decimal | ✅ | Recall | 0.0-1.0 |
| `f1Score` | decimal | ✅ | F1-Score | 0.0-1.0 |
| `falsePositiveRate` | decimal | ✅ | Tasa de falsos positivos | 0.0-1.0 |
| `falseNegativeRate` | decimal | ✅ | Tasa de falsos negativos | 0.0-1.0 |
| `fairnessScore` | decimal | ✅ | Score de fairness | 0.0-1.0 |
| `fechaMedicion` | DateTime | ✅ | Fecha de medición | No futura |
| `datasetId` | UUID | ✅ | FK al dataset de prueba | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(mlModelId, metricas)` | Factory method | UUID, MLMetricValue | Result<MLMetric, Error> |
| `esAccuracyValido()` | Verificar accuracy | — | boolean |
| `esFairnessValido()` | Verificar fairness | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-MET-001** | Métricas en rango | Todas las métricas deben estar entre 0.0 y 1.0 |
| **INV-MET-002** | Fecha no futura | fechaMedicion <= NOW |
| **INV-MET-003** | Dataset válido | datasetId debe existir |

---

## 8. Value Objects del UC

### 8.1. ScoreSimilitud

**Descripción:** Representa un score de similitud entre dos identificadores, calculado por el ML Model.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | decimal | Valor del score | 0.0-1.0 |
| `tipoSimilitud` | TipoSimilitudEnum | Tipo de similitud | Microchip/UELN/Nombre/Foto/Caracteristicas/Compuesta |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor, tipo)` | Factory method | Result<ScoreSimilitud, Error> |
| `validar()` | Validar score | boolean |
| `esDuplicadoExacto()` | Verificar si es duplicado exacto (> 0.95) | boolean |
| `esDuplicadoProbable()` | Verificar si es duplicado probable (0.80-0.95) | boolean |
| `esNoDuplicado()` | Verificar si no es duplicado (< 0.80) | boolean |

**Ejemplo:**

```typescript
const score = ScoreSimilitud.crear(0.87, TipoSimilitudEnum.Microchip);
console.log(score.esDuplicadoExacto()); // false
console.log(score.esDuplicadoProbable()); // true
console.log(score.esNoDuplicado()); // false
```

---

### 8.2. Features

**Descripción:** Representa las features extraídas de un equino para el ML Model.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `microchipFeatures` | JSONB? | Features del microchip | JSON válido |
| `uelnFeatures` | JSONB? | Features del UELN | JSON válido |
| `nombreFeatures` | JSONB? | Features del nombre | JSON válido |
| `fotoFeatures` | JSONB? | Features de la foto | JSON válido |
| `caracteristicasFeatures` | JSONB? | Features de características | JSON válido |
| `fechaExtraccion` | DateTime | Fecha de extracción | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(equino)` | Factory method | Result<Features, Error> |
| `validar()` | Validar features | boolean |

---

### 8.3. DecisionML

**Descripción:** Representa una decisión tomada por el ML Model, con explicabilidad.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoDeteccion` | TipoDeteccionEnum | Tipo de detección | Exacto/Probable/NoDuplicado |
| `scoreConfianza` | ScoreConfianza | Score de confianza | 0.0-1.0 |
| `featuresUsadas` | string[] | Features usadas en la decisión | No vacío |
| `modeloVersion` | string | Versión del modelo usado | Semver válido |
| `fechaDecision` | DateTime | Fecha de la decisión | No futura |
| `explicabilidad` | string | Explicación de la decisión | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo, score, modelo)` | Factory method | Result<DecisionML, Error> |
| `validar()` | Validar decisión | boolean |
| `esExplicable()` | Verificar explicabilidad | boolean |

---

### 8.4. DecisionHumana

**Descripción:** Representa una decisión tomada por un revisor humano, con justificación obligatoria.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoResolucion` | TipoResolucionEnum | Tipo de resolución | Merge/MergeParcial/Desambiguacion/EscaladoSupervisor/EscaladoEthicsBoard |
| `revisorDID` | DID | DID del revisor | DID válido |
| `justificacion` | string | Justificación de la decisión | Mín 50 chars |
| `fechaDecision` | DateTime | Fecha de la decisión | No futura |
| `kycValidado` | boolean | Si el revisor tiene KYC validado | true |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo, revisorDID, justificacion)` | Factory method | Result<DecisionHumana, Error> |
| `validar()` | Validar decisión | boolean |
| `tieneJustificacionSuficiente()` | Verificar justificación | boolean |

---

### 8.5. Threshold

**Descripción:** Representa un threshold configurable por tipo de identificador para clasificación de duplicados.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoIdentificador` | TipoIdentificadorEnum | Tipo de identificador | Microchip/UELN/etc. |
| `limiteExacto` | decimal | Límite para duplicado exacto | > limiteProbable |
| `limiteProbable` | decimal | Límite para duplicado probable | > 0.0 |
| `fechaActualizacion` | DateTime | Fecha de actualización | No futura |
| `actualizadoPor` | DID | DID de quien actualizó | DID válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo, exacto, probable)` | Factory method | Result<Threshold, Error> |
| `validar()` | Validar threshold | boolean |
| `clasificar(score)` | Clasificar score según thresholds | TipoDeteccionEnum |

**Ejemplo:**

```typescript
const threshold = Threshold.crear(TipoIdentificadorEnum.Microchip, 0.95, 0.80);
console.log(threshold.clasificar(ScoreSimilitud.crear(0.97))); // Exacto
console.log(threshold.clasificar(ScoreSimilitud.crear(0.87))); // Probable
console.log(threshold.clasificar(ScoreSimilitud.crear(0.65))); // NoDuplicado
```

---

### 8.6. MLMetricValue

**Descripción:** Representa un conjunto de métricas del ML Model.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `accuracy` | decimal | Accuracy | 0.0-1.0 |
| `precision` | decimal | Precision | 0.0-1.0 |
| `recall` | decimal | Recall | 0.0-1.0 |
| `f1Score` | decimal | F1-Score | 0.0-1.0 |
| `falsePositiveRate` | decimal | Tasa de falsos positivos | 0.0-1.0 |
| `falseNegativeRate` | decimal | Tasa de falsos negativos | 0.0-1.0 |
| `fairnessScore` | decimal | Score de fairness | 0.0-1.0 |
| `fechaMedicion` | DateTime | Fecha de medición | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(accuracy, precision, recall, f1)` | Factory method | Result<MLMetricValue, Error> |
| `validar()` | Validar métricas | boolean |
| `esAccuracyValido()` | Verificar accuracy > 0.95 | boolean |
| `esFairnessValido()` | Verificar fairness > 0.90 | boolean |

---

### 8.7. ScoreConfianza

**Descripción:** Representa un score de confianza de una decisión ML.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | decimal | Valor del score | 0.0-1.0 |
| `intervalo` | string | Intervalo de confianza | "95%", "99%", etc. |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor)` | Factory method | Result<ScoreConfianza, Error> |
| `validar()` | Validar score | boolean |

---

### 8.8. FeedbackRevisor

**Descripción:** Representa el feedback de un revisor para mejorar el ML Model.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `deteccionId` | UUID | ID de la detección | UUID válido |
| `decisionCorrecta` | boolean | Si la decisión ML fue correcta | true/false |
| `tipoFeedback` | TipoFeedbackEnum | Tipo de feedback | Positivo/Negativo/Neutral/Correccion |
| `comentarios` | string | Comentarios adicionales | Opcional |
| `revisorDID` | DID | DID del revisor | DID válido |
| `fechaFeedback` | DateTime | Fecha del feedback | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(deteccionId, decisionCorrecta, tipo, comentarios)` | Factory method | Result<FeedbackRevisor, Error> |
| `validar()` | Validar feedback | boolean |

---

### 8.9. AuditEntry

**Descripción:** Representa una entrada en el audit trail inmutable con firma PQC.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `actorDID` | DID | DID del actor | DID válido |
| `accion` | string | Acción realizada | No vacío |
| `recurso` | string | Recurso afectado | No vacío |
| `fecha` | DateTime | Fecha de la acción | No futura |
| `firmaPQC` | FirmaHibrida | Firma PQC + LTV | Firma válida |
| `ltvArchiveRef` | string | Referencia al LTV Archive | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(actorDID, accion, recurso)` | Factory method | Result<AuditEntry, Error> |
| `validar()` | Validar entrada | boolean |
| `esInmutable()` | Verificar inmutabilidad | boolean |

---

### 8.10. MLEvent

**Descripción:** Representa un evento relacionado con el ML Model.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipo` | string | Tipo de evento | Entrenamiento/Activacion/Desactivacion/Ajuste |
| `modeloId` | UUID | ID del modelo | UUID válido |
| `modeloVersion` | string | Versión del modelo | Semver válido |
| `fecha` | DateTime | Fecha del evento | No futura |
| `datos` | JSONB | Datos adicionales | JSON válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo, modeloId, version)` | Factory method | Result<MLEvent, Error> |
| `validar()` | Validar evento | boolean |

---

## 9. Enumeraciones

### 9.1. TipoDeteccionEnum

| Valor | Descripción | Score Range |
|-------|-------------|-------------|
| `Exacto` | Duplicado exacto | > 0.95 |
| `Probable` | Duplicado probable | 0.80 - 0.95 |
| `NoDuplicado` | No es duplicado | < 0.80 |

### 9.2. TipoResolucionEnum

| Valor | Descripción |
|-------|-------------|
| `Merge` | Fusionar identidades completamente |
| `MergeParcial` | Fusionar solo algunos campos |
| `Desambiguacion` | Determinar que son equinos diferentes |
| `EscaladoSupervisor` | Escalar a supervisor |
| `EscaladoEthicsBoard` | Escalar a Ethics Board |

### 9.3. EstadoRevisionEnum

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Detección pendiente de asignación |
| `Asignado` | Detección asignada a revisor |
| `EnRevision` | Revisor está revisando |
| `Resuelto` | Detección resuelta |
| `Reasignado` | Detección reasignada |
| `Escalado` | Detección escalada |
| `Timeout` | Timeout de revisión |

### 9.4. EstadoMergeEnum

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Merge pendiente |
| `Ejecutando` | Merge en ejecución |
| `Completado` | Merge completado |
| `Fallido` | Merge falló |
| `Rollback` | Merge revertido |

### 9.5. EstadoMLModelEnum

| Valor | Descripción |
|-------|-------------|
| `Entrenando` | Modelo en entrenamiento |
| `Validando` | Modelo en validación |
| `Activo` | Modelo activo |
| `Desactivado` | Modelo desactivado |
| `Obsoleto` | Modelo obsoleto |

### 9.6. TipoSimilitudEnum

| Valor | Descripción |
|-------|-------------|
| `Microchip` | Similitud de microchips |
| `UELN` | Similitud de UELN |
| `Nombre` | Similitud de nombres |
| `Foto` | Similitud de fotos |
| `Caracteristicas` | Similitud de características físicas |
| `Compuesta` | Similitud compuesta |

### 9.7. NivelDuplicadoEnum

| Valor | Descripción |
|-------|-------------|
| `Exacto` | Duplicado exacto |
| `Probable` | Duplicado probable |
| `Posible` | Duplicado posible |
| `NoDuplicado` | No es duplicado |

### 9.8. TipoFeedbackEnum

| Valor | Descripción |
|-------|-------------|
| `Positivo` | Feedback positivo |
| `Negativo` | Feedback negativo |
| `Neutral` | Feedback neutral |
| `Correccion` | Corrección de decisión |

### 9.9. EstadoThresholdEnum

| Valor | Descripción |
|-------|-------------|
| `Activo` | Threshold activo |
| `Inactivo` | Threshold inactivo |
| `Ajustando` | Threshold en ajuste |

### 9.10. MLDecisionTypeEnum

| Valor | Descripción |
|-------|-------------|
| `Deteccion` | Decisión de detección |
| `Clasificacion` | Decisión de clasificación |
| `Prediccion` | Decisión de predicción |
| `Clustering` | Decisión de clustering |

### 9.11. TipoMergeEnum

| Valor | Descripción |
|-------|-------------|
| `Completo` | Merge completo de todas las entidades |
| `Parcial` | Merge parcial de algunas entidades |
| `Selectivo` | Merge selectivo de campos específicos |

### 9.12. TipoMLModelEnum

| Valor | Descripción |
|-------|-------------|
| `SimilitudMicrochip` | Modelo de similitud de microchips |
| `SimilitudUELN` | Modelo de similitud de UELN |
| `SimilitudNombre` | Modelo de similitud de nombres |
| `SimilitudFoto` | Modelo de similitud de fotos |
| `SimilitudCaracteristicas` | Modelo de similitud de características |
| `Compuesto` | Modelo compuesto |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC05_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC05 (疾風)

entity "Equino" as Equino {
  * id: UUID
  * didDefinitivo: DIDDefinitivo
  --
  estadoVital: EstadoVital
  version: integer
}

entity "DeteccionDuplicado" as Deteccion {
  * id: UUID
  * equinoOrigenId: UUID
  * equinoComparadoId: UUID
  --
  tipoDeteccion: TipoDeteccion
  scoreSimilitud: ScoreSimilitud
  estado: EstadoRevision
}

entity "ColaRevisionDuplicados" as Cola {
  * id: UUID
  * deteccionId: UUID
  * revisorDID: DID
  --
  prioridad: integer
  fechaLimiteRevision: DateTime
  estado: EstadoRevision
}

entity "RevisionManual" as Revision {
  * id: UUID
  * deteccionId: UUID
  * revisorDID: DID
  --
  decision: DecisionHumana
  justificacion: string
  kycValidado: boolean
}

entity "MergeIdentidades" as Merge {
  * id: UUID
  * equinoPrimarioId: UUID
  * equinoSecundarioId: UUID
  --
  tipoMerge: TipoMerge
  didDefinitivoPreservado: DIDDefinitivo
  historialPreservado: boolean
}

entity "Desambiguacion" as Desamb {
  * id: UUID
  * deteccionId: UUID
  * revisorDID: DID
  --
  justificacion: string
  feedbackML: FeedbackRevisor
}

entity "MLModel" as MLModel {
  * id: UUID
  * nombre: string
  * version: string
  --
  estado: EstadoMLModel
  accuracy: decimal
  ethicsBoardApproved: boolean
}

entity "MLMetric" as MLMetric {
  * id: UUID
  * mlModelId: UUID
  --
  accuracy: decimal
  precision: decimal
  fairnessScore: decimal
}

Equino ||--o{ Deteccion : "registra 0..*"
Equino ||--o{ Revision : "ejecuta 0..*"
Equino ||--o{ Merge : "fusiona 0..*"
Equino ||--o{ Desamb : "desambigua 0..*"

Deteccion ||--o| Cola : "asignado a 0..1"
Deteccion ||--o| Revision : "revisado por 0..1"
Deteccion ||--o| Merge : "resuelto con 0..1"
Deteccion ||--o| Desamb : "desambiguado con 0..1"

MLModel ||--o{ MLMetric : "monitorea 0..*"

note right of Equino
  **Aggregate Root**
  - Controla detección
  - Controla resolución
  - Emite eventos
end note

note right of Deteccion
  **Entidad Principal:**
  - Dos niveles (exacto/probable)
  - Score de similitud
  - Features extraídas
  - Decisiones ML + humana
end note

note right of MLModel
  **ML Model:**
  - Versionado semver
  - Métricas accuracy
  - Feedback loop
  - Ethics Board approval
end note

note right of Revision
  **Revisión Humana:**
  - KYC validado
  - Decisión documentada
  - Justificación obligatoria
  - GDPR Art. 22 compliance
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → DeteccionDuplicado** | Composición | 0..* | Un equino tiene múltiples detecciones | Audit trail |
| **Equino → RevisionManual** | Composición | 0..* | Un equino tiene múltiples revisiones | Audit trail |
| **Equino → MergeIdentidades** | Composición | 0..* | Un equino tiene múltiples merges | Audit trail |
| **Equino → Desambiguacion** | Composición | 0..* | Un equino tiene múltiples desambiguaciones | Audit trail |
| **Equino → Identificador** | Composición | 1..* | Un equino tiene al menos un identificador | INV-UC05-023 |
| **DeteccionDuplicado → ColaRevisionDuplicados** | Composición | 0..1 | Una detección puede estar en cola | Si duplicado probable |
| **DeteccionDuplicado → RevisionManual** | Composición | 0..1 | Una detección puede tener revisión | Si duplicado probable |
| **DeteccionDuplicado → MergeIdentidades** | Composición | 0..1 | Una detección puede resultar en merge | Si confirmado duplicado |
| **DeteccionDuplicado → Desambiguacion** | Composición | 0..1 | Una detección puede resultar en desambiguación | Si confirmado no duplicado |
| **DeteccionDuplicado → ScoreSimilitud** | Asociación | 1..1 | Una detección tiene un score | Siempre presente |
| **DeteccionDuplicado → Features** | Asociación | 1..1 | Una detección tiene features | Siempre presente |
| **DeteccionDuplicado → DecisionML** | Asociación | 1..1 | Una detección tiene decisión ML | Siempre presente |
| **DeteccionDuplicado → DecisionHumana** | Asociación | 0..1 | Una detección puede tener decisión humana | Si revisión manual |
| **RevisionManual → DecisionHumana** | Composición | 1..1 | Una revisión tiene una decisión | Siempre presente |
| **RevisionManual → AuditEntry** | Composición | 1..1 | Una revisión tiene audit entry | Siempre presente |
| **MergeIdentidades → AuditEntry** | Composición | 1..1 | Un merge tiene audit entry | Siempre presente |
| **MergeIdentidades → DIDDefinitivo** | Asociación | 1..1 | Un merge preserva un DID | Siempre presente |
| **Desambiguacion → FeedbackRevisor** | Composición | 1..1 | Una desambiguación tiene feedback | Siempre presente |
| **Desambiguacion → AuditEntry** | Composición | 1..1 | Una desambiguación tiene audit entry | Siempre presente |
| **MLModel → MLMetric** | Composición | 0..* | Un ML Model tiene múltiples métricas | Monitoreo continuo |
| **MLModel → MLEvent** | Composición | 0..* | Un ML Model emite múltiples eventos | Audit trail |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC05-001** | Score entre 0.0 y 1.0 | Todo score de similitud debe estar en rango válido | `score.valor >= 0.0 AND score.valor <= 1.0` | 🔴 Crítica |
| **INV-UC05-002** | Detección inmutable | Una detección no puede modificarse después de creada | `deteccion.isReadOnly()` | 🔴 Crítica |
| **INV-UC05-003** | Revisión con KYC | Todo revisor debe tener KYC validado | `revision.revisor.kycValidado == true` | 🔴 Crítica |
| **INV-UC05-004** | Justificación obligatoria | Toda decisión humana debe tener justificación >= 50 chars | `decision.justificacion.length >= 50` | 🔴 Crítica |
| **INV-UC05-005** | Merge atómico | Merge debe ser todo o nada | `merge.isAtomic()` | 🔴 Crítica |
| **INV-UC05-006** | Historial preservado en merge | Merge debe preservar historial completo | `merge.historialPreservado == true` | 🔴 Crítica |
| **INV-UC05-007** | DID definitivo preservado | Merge debe mantener DID definitivo del primario | `merge.didDefinitivoPreservado != null` | 🔴 Crítica |
| **INV-UC05-008** | Audit trail completo | Todas las decisiones deben estar registradas | `auditEntries.length >= decisionesRealizadas` | 🔴 Crítica |
| **INV-UC05-009** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `eventos.all(e => e.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC05-010** | ML accuracy > 0.95 | ML Model activo debe tener accuracy > 0.95 | `mlModel.accuracy > 0.95` | 🔴 Crítica |
| **INV-UC05-011** | ML fairness válido | ML Model debe pasar fairness tests | `mlModel.fairnessScore > 0.90` | 🔴 Crítica |
| **INV-UC05-012** | Ethics Board approval | ML Model debe tener aprobación del Ethics Board | `mlModel.ethicsBoardApproved == true` | 🔴 Crítica |
| **INV-UC05-013** | Thresholds configurables | Thresholds deben estar configurados por tipo | `thresholds.all(t => t.valido)` | 🟠 Alta |
| **INV-UC05-014** | Feedback loop completo | Feedback debe preservarse para reentrenamiento | `feedbacks.length >= revisionesCompletadas` | 🟠 Alta |
| **INV-UC05-015** | Versionado de ML Models | ML Models deben estar versionados con semver | `mlModel.version.matches(semverRegex)` | 🟠 Alta |
| **INV-UC05-016** | Circuit breaker ML | ML Model debe tener circuit breaker | `mlModel.circuitBreaker.configurado` | 🟠 Alta |
| **INV-UC05-017** | Fallback a reglas | Si ML falla, debe haber fallback | `fallbackReglas.configurado` | 🔴 Crítica |
| **INV-UC05-018** | Revisión humana obligatoria | Duplicados probables requieren revisión humana | `duplicadosProbables.all(d => d.revisionManual != null)` | 🔴 Crítica |
| **INV-UC05-019** | Explicabilidad ML | Decisiones ML deben ser explicables | `decisionesML.all(d => d.explicabilidad != null)` | 🔴 Crítica |
| **INV-UC05-020** | Transparencia thresholds | Thresholds deben ser públicos | `thresholds.publicados` | 🟠 Alta |
| **INV-UC05-021** | Right to appeal | Usuarios deben poder apelar decisiones ML | `mecanismoApelacion.configurado` | 🔴 Crítica |
| **INV-UC05-022** | Integración bidireccional | UC05 debe integrarse con UMA-01/02/03/04 | `integracionesUCs.activas` | 🔴 Crítica |
| **INV-UC05-023** | Tenant isolation | Detecciones deben estar aisladas por tenant | `detecciones.all(d => d.tenantId == equino.tenantId)` | 🔴 Crítica |
| **INV-UC05-024** | PII encryption | Features ML deben estar cifradas | `encryption.check(features)` | 🔴 Crítica |
| **INV-UC05-025** | Consentimiento para ML | Usuarios deben consentir uso de ML | `consent.check(actor, equino)` | 🔴 Crítica |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc05.ts
class InvarianteUC05 {
  public static asegurarScoreValido(score: ScoreSimilitud): void {
    if (score.valor < 0.0 || score.valor > 1.0) {
      throw new InvarianteVioladoError(`Score debe estar entre 0.0 y 1.0, recibido: ${score.valor}`);
    }
  }
  
  public static asegurarRevisionConKYC(revision: RevisionManual): void {
    if (!revision.kycValidado) {
      throw new InvarianteVioladoError('Revisor debe tener KYC validado');
    }
  }
  
  public static asegurarJustificacionSuficiente(justificacion: string): void {
    if (justificacion.length < 50) {
      throw new InvarianteVioladoError(`Justificación debe tener al menos 50 caracteres, recibido: ${justificacion.length}`);
    }
  }
  
  public static asegurarMergeAtomico(merge: MergeIdentidades): void {
    if (!merge.esAtomico()) {
      throw new InvarianteVioladoError('Merge debe ser atómico');
    }
  }
  
  public static asegurarMLAccuracyValido(mlModel: MLModel): void {
    if (mlModel.accuracy < 0.95) {
      throw new InvarianteVioladoError(`ML Model accuracy debe ser > 0.95, recibido: ${mlModel.accuracy}`);
    }
  }
  
  public static asegurarMLFairnessValido(mlModel: MLModel): void {
    if (mlModel.fairnessScore < 0.90) {
      throw new InvarianteVioladoError(`ML Model fairness debe ser > 0.90, recibido: ${mlModel.fairnessScore}`);
    }
  }
  
  public static asegurarEthicsApproval(mlModel: MLModel): void {
    if (!mlModel.ethicsBoardApproved) {
      throw new InvarianteVioladoError('ML Model debe tener aprobación del Ethics Board');
    }
  }
  
  public static asegurarRevisionHumanaObligatoria(deteccion: DeteccionDuplicado): void {
    if (deteccion.esDuplicadoProbable() && !deteccion.revisionManual) {
      throw new InvarianteVioladoError('Duplicados probables requieren revisión humana');
    }
  }
  
  public static asegurarExplicabilidadML(decision: DecisionML): void {
    if (!decision.esExplicable()) {
      throw new InvarianteVioladoError('Decisiones ML deben ser explicables');
    }
  }
  
  public static asegurarIntegracionBidireccional(equino: Equino, uc: string): void {
    if (!equino.integracionesUCs.has(uc)) {
      throw new InvarianteVioladoError(`UC05 debe integrarse con ${uc}`);
    }
  }
  
  public static asegurarTenantIsolation(deteccion: DeteccionDuplicado, equino: Equino): void {
    if (deteccion.tenantId !== equino.tenantId) {
      throw new InvarianteVioladoError('Detección debe pertenecer al mismo tenant que el equino');
    }
  }
  
  public static asegurarPIIEncryption(features: Features): void {
    if (!features.encrypted) {
      throw new InvarianteVioladoError('Features ML deben estar cifradas');
    }
  }
  
  public static asegurarConsentimientoML(actor: ActorContext, equino: Equino): void {
    if (!actor.consent.has('ml_detection')) {
      throw new InvarianteVioladoError('Actor debe tener consentimiento para ML');
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC05

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-053** | Detección de duplicados exactos | `DeteccionDuplicado.esDuplicadoExacto()` con score > 0.95 |
| **BR-UMA-054** | Detección de duplicados probables | `DeteccionDuplicado.esDuplicadoProbable()` con score 0.80-0.95 |
| **BR-UMA-055** | Bloqueo automático de duplicados exactos | `Equino.detectarDuplicados()` retorna error si duplicado exacto |
| **BR-UMA-056** | Flaggear duplicados probables para revisión | `ColaRevisionDuplicados.crear()` para duplicados probables |
| **BR-UMA-057** | Integración con UMA-01/02/03/04 | `Equino.integracionesUCs` con eventos bidireccionales |
| **BR-UMA-058** | ML Model para cálculo de similitud | `MLModel` entity con inference |
| **BR-UMA-059** | Múltiples modelos ML | `MLModel.tipo` con TipoMLModelEnum |
| **BR-UMA-060** | Thresholds configurables | `Threshold` VO con configuración por tipo |
| **BR-UMA-061** | Ajuste automático de thresholds | `MLModel.actualizarMetricas()` con ajuste automático |
| **BR-UMA-062** | Feedback loop para ML | `FeedbackRevisor` VO + `Desambiguacion.enviarFeedbackML()` |
| **BR-UMA-063** | Versionado de ML Models | `MLModel.version` con semver |
| **BR-UMA-064** | Fallback a reglas heurísticas | `MLModel.circuitBreaker` + fallback a reglas |
| **BR-UMA-065** | Métricas de accuracy | `MLMetric` entity con accuracy, precision, recall, F1 |
| **BR-UMA-066** | Cola de revisión | `ColaRevisionDuplicados` entity |
| **BR-UMA-067** | Asignación automática de revisores | `ColaRevisionDuplicados.crear()` con round-robin |
| **BR-UMA-068** | Timeout de revisión (24h) | `ColaRevisionDuplicados.fechaLimiteRevision` |
| **BR-UMA-069** | Reasignación automática | `ColaRevisionDuplicados.reasignar()` |
| **BR-UMA-070** | Escalado a supervisor | `ColaRevisionDuplicados.escalarASupervisor()` |
| **BR-UMA-071** | Decisión de revisor (merge/desambiguación) | `DecisionHumana` VO con TipoResolucionEnum |
| **BR-UMA-072** | Justificación obligatoria | `DecisionHumana.justificacion` mín 50 chars |
| **BR-UMA-073** | Información completa al revisor | `DeteccionDuplicado` con features, score, explicabilidad |
| **BR-UMA-074** | Merge de identidades | `MergeIdentidades` entity |
| **BR-UMA-075** | Merge atómico | `MergeIdentidades.esAtomico()` |
| **BR-UMA-076** | Preservar historial en merge | `MergeIdentidades.historialPreservado` |
| **BR-UMA-077** | Mantener DID definitivo | `MergeIdentidades.didDefinitivoPreservado` |
| **BR-UMA-078** | Actualizar referencias | `MergeIdentidades.referenciasActualizadas` |
| **BR-UMA-079** | Merge parcial | `MergeIdentidades.tipoMerge` con TipoMergeEnum.Parcial |
| **BR-UMA-080** | Desambiguación | `Desambiguacion` entity |
| **BR-UMA-081** | Desambiguación atómica | `Desambiguacion` con transaction |
| **BR-UMA-082** | Feedback a ML Model | `Desambiguacion.feedbackML` |
| **BR-UMA-083** | Audit trail de detecciones | `AuditEntry` en `DeteccionDuplicado` |
| **BR-UMA-084** | Audit trail de decisiones ML | `DecisionML` con explicabilidad |
| **BR-UMA-085** | Audit trail de decisiones humanas | `DecisionHumana` en `RevisionManual` |
| **BR-UMA-086** | Consulta de audit trail | `AuditEntry` con filtros |
| **BR-UMA-087** | Exportación de audit trail | `AuditEntry` con export JSON/PDF |
| **BR-UMA-088** | Sellado PQC de audit trail | `AuditEntry.firmaPQC` con LTV |
| **BR-UMA-089** | Notificación a coordinador del equino existente | `NOTIFY` integration |
| **BR-UMA-090** | Notificación a revisor asignado | `NOTIFY` integration |
| **BR-UMA-091** | Notificación de resolución | `NOTIFY` integration |
| **BR-UMA-092** | Notificación a ML Engineer en accuracy bajo | `NOTIFY` integration |
| **BR-UMA-093** | Notificación a Ethics Board en desactivación | `NOTIFY` integration |
| **BR-UMA-094** | Configuración de thresholds por tipo | `Threshold` VO |
| **BR-UMA-095** | Configuración de timeouts de revisión | `ColaRevisionDuplicados.fechaLimiteRevision` |
| **BR-UMA-096** | Configuración de asignación de revisores | `ColaRevisionDuplicados` con estrategia |
| **BR-UMA-097** | Configuración de notificaciones | `NOTIFY` integration |
| **BR-UMA-098** | Dashboard de métricas | `MLMetric` con dashboard |
| **BR-UMA-099** | Reportes de accuracy | `MLMetric` con reportes |
| **BR-UMA-100** | Auditoría de decisiones ML | `AuditEntry` con auditoría |

### 12.2. Reglas Específicas de UC05

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC05-001** | Detección en dos niveles (exacto/probable) | `ScoreSimilitud.esDuplicadoExacto()` + `esDuplicadoProbable()` |
| **BR-UC05-002** | Bloqueo automático de duplicados exactos | `Equino.detectarDuplicados()` retorna error |
| **BR-UC05-003** | Revisión manual obligatoria para probables | `INV-UC05-018` |
| **BR-UC05-004** | Merge atómico con preservación de historial | `MergeIdentidades.esAtomico()` + `historialPreservado` |
| **BR-UC05-005** | Desambiguación con feedback al ML | `Desambiguacion.enviarFeedbackML()` |
| **BR-UC05-006** | Feedback loop para mejora continua | `FeedbackRevisor` VO |
| **BR-UC05-007** | Thresholds configurables por tipo | `Threshold` VO |
| **BR-UC05-008** | Ajuste automático de thresholds | `MLModel.actualizarMetricas()` |
| **BR-UC05-009** | Circuit breaker para ML Model | `MLModel.circuitBreaker` |
| **BR-UC05-010** | Fallback a reglas heurísticas | Si ML falla |
| **BR-UC05-011** | Audit trail inmutable con PQC | `AuditEntry` con `firmaPQC` |
| **BR-UC05-012** | Versionado de ML Models con semver | `MLModel.version` |
| **BR-UC05-013** | Approval del Ethics Board | `MLModel.ethicsBoardApproved` |
| **BR-UC05-014** | Explicabilidad de decisiones ML | `DecisionML.explicabilidad` |
| **BR-UC05-015** | Fairness testing | `MLMetric.fairnessScore` |
| **BR-UC05-016** | Right to appeal | Mecanismo de apelación |
| **BR-UC05-017** | Transparencia de thresholds | `Threshold.publicados` |
| **BR-UC05-018** | Integración bidireccional con UCs | Eventos con UMA-01/02/03/04 |
| **BR-UC05-019** | Notificaciones a stakeholders | `NOTIFY` integration |
| **BR-UC05-020** | KYC validado para revisores | `RevisionManual.kycValidado` |
| **BR-UC05-021** | Justificación mínima 50 chars | `DecisionHumana.justificacion` |
| **BR-UC05-022** | Timeout de revisión 24h | `ColaRevisionDuplicados.fechaLimiteRevision` |
| **BR-UC05-023** | Reasignación automática tras timeout | `ColaRevisionDuplicados.reasignar()` |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc05.ts
class ReglasNegocioUC05 {
  // BR-UC05-001: Detección en dos niveles
  public static clasificarDuplicado(score: ScoreSimilitud, threshold: Threshold): TipoDeteccionEnum {
    return threshold.clasificar(score);
  }
  
  // BR-UC05-002: Bloqueo automático de duplicados exactos
  public static async bloquearSiDuplicadoExacto(
    equino: Equino,
    nuevoIdentificador: Identificador,
    deteccionRepository: DeteccionDuplicadoRepository
  ): Promise<Result<void, Error>> {
    const detecciones = await equino.detectarDuplicados(nuevoIdentificador);
    
    for (const deteccion of detecciones.value) {
      if (deteccion.esDuplicadoExacto()) {
        return Result.fail(new DuplicadoExactoError(deteccion.equinoComparadoId));
      }
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC05-003: Revisión manual obligatoria para probables
  public static async flaggearParaRevision(
    equino: Equino,
    deteccion: DeteccionDuplicado,
    colaRepository: ColaRevisionDuplicadosRepository
  ): Promise<Result<ColaRevisionDuplicados, Error>> {
    if (!deteccion.esDuplicadoProbable()) {
      return Result.fail(new NoEsDuplicadoProbableError());
    }
    
    const revisor = await colaRepository.asignarRevisorRoundRobin();
    const cola = ColaRevisionDuplicados.crear(deteccion.id, revisor.did, revisor.prioridad);
    
    if (cola.isFailure) return Result.fail(cola.error);
    
    await colaRepository.save(cola.value);
    
    return Result.ok(cola.value);
  }
  
  // BR-UC05-004: Merge atómico con preservación de historial
  public static async ejecutarMergeAtomico(
    equinoPrimario: Equino,
    equinoSecundario: Equino,
    deteccionId: UUID,
    config: MergeConfig,
    mergeRepository: MergeIdentidadesRepository
  ): Promise<Result<MergeIdentidades, Error>> {
    const merge = MergeIdentidades.crear(equinoPrimario, equinoSecundario, deteccionId, config);
    
    if (merge.isFailure) return Result.fail(merge.error);
    
    // Transacción atómica
    return mergeRepository.executeInTransaction(async (tx) => {
      const resultado = await merge.value.ejecutar();
      
      if (resultado.isFailure) {
        await merge.value.rollback();
        return Result.fail(resultado.error);
      }
      
      await mergeRepository.save(merge.value, tx);
      
      return Result.ok(merge.value);
    });
  }
  
  // BR-UC05-005: Desambiguación con feedback al ML
  public static async ejecutarDesambiguacion(
    deteccion: DeteccionDuplicado,
    revisorDID: DID,
    justificacion: string,
    desambiguacionRepository: DesambiguacionRepository
  ): Promise<Result<Desambiguacion, Error>> {
    const desambiguacion = Desambiguacion.crear(
      deteccion.id,
      deteccion.equinoOrigenId,
      deteccion.equinoComparadoId,
      revisorDID,
      justificacion
    );
    
    if (desambiguacion.isFailure) return Result.fail(desambiguacion.error);
    
    // Enviar feedback al ML Model
    await desambiguacion.value.enviarFeedbackML();
    
    await desambiguacionRepository.save(desambiguacion.value);
    
    return Result.ok(desambiguacion.value);
  }
  
  // BR-UC05-006: Feedback loop para mejora continua
  public static async procesarFeedback(
    feedback: FeedbackRevisor,
    mlModel: MLModel,
    feedbackRepository: FeedbackRevisorRepository
  ): Promise<Result<void, Error>> {
    await feedbackRepository.save(feedback);
    
    // Actualizar dataset de entrenamiento
    await mlModel.actualizarDatasetEntrenamiento(feedback);
    
    return Result.ok(undefined);
  }
  
  // BR-UC05-009: Circuit breaker para ML Model
  public static async ejecutarConCircuitBreaker<T>(
    mlModel: MLModel,
    operacion: () => Promise<T>
  ): Promise<Result<T, Error>> {
    if (!mlModel.circuitBreaker.estaCerrado()) {
      // Fallback a reglas heurísticas
      return Result.fail(new MLModelNoDisponibleError());
    }
    
    try {
      const resultado = await operacion();
      mlModel.circuitBreaker.registrarExito();
      return Result.ok(resultado);
    } catch (error) {
      mlModel.circuitBreaker.registrarFallo();
      return Result.fail(error);
    }
  }
  
  // BR-UC05-010: Fallback a reglas heurísticas
  public static async fallbackAReglasHeuristicas(
    equinoOrigen: Equino,
    equinoComparado: Equino
  ): Promise<Result<ScoreSimilitud, Error>> {
    // Reglas heurísticas simples
    let score = 0.0;
    
    // Exact match de microchip
    if (equinoOrigen.microchip === equinoComparado.microchip) {
      score = 1.0;
    }
    
    // Substring match de nombre
    if (equinoOrigen.nombre.includes(equinoComparado.nombre) || 
        equinoComparado.nombre.includes(equinoOrigen.nombre)) {
      score = Math.max(score, 0.8);
    }
    
    // Levenshtein distance de nombre
    const distancia = levenshtein(equinoOrigen.nombre, equinoComparado.nombre);
    const similitudNombre = 1 - (distancia / Math.max(equinoOrigen.nombre.length, equinoComparado.nombre.length));
    score = Math.max(score, similitudNombre * 0.6);
    
    return Result.ok(ScoreSimilitud.crear(score, TipoSimilitudEnum.Compuesta));
  }
  
  // BR-UC05-013: Approval del Ethics Board
  public static async solicitarAprobacionEthics(
    mlModel: MLModel,
    ethicsRepository: EthicsRepository
  ): Promise<Result<void, Error>> {
    const solicitud = await ethicsRepository.crearSolicitud(mlModel);
    
    if (solicitud.isFailure) return Result.fail(solicitud.error);
    
    // Esperar aprobación
    const aprobacion = await ethicsRepository.esperarAprobacion(solicitud.value.id);
    
    if (aprobacion.isFailure) return Result.fail(aprobacion.error);
    
    if (!aprobacion.value.aprobado) {
      return Result.fail(new EthicsBoardNoAproboError(aprobacion.value.razones));
    }
    
    mlModel.ethicsBoardApproved = true;
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Detección de Duplicado Exacto con ML

```typescript
// ejemplo-1-deteccion-exacta.ts
import { Equino, Identificador, MLModel, ScoreSimilitud, Features, DecisionML } from './domain';

// 1. Cargar equinos
const equinoOrigen = await Equino.load('equino-123-uuid', equinoRepository);
const equinoComparado = await Equino.load('equino-456-uuid', equinoRepository);

// 2. Cargar ML Model activo
const mlModel = await MLModel.loadActivo(mlModelRepository);

// 3. Extraer features de ambos equinos
const featuresOrigen = Features.crear(equinoOrigen);
const featuresComparado = Features.crear(equinoComparado);

// 4. Calcular score de similitud con ML
const score = await mlModel.calcularSimilitud(featuresOrigen.value, featuresComparado.value);

if (score.isFailure) {
  console.error('Error:', score.error.message);
  return;
}

// 5. Crear decisión ML
const decisionML = DecisionML.crear(
  score.value.esDuplicadoExacto() ? TipoDeteccionEnum.Exacto : TipoDeteccionEnum.Probable,
  score.value.confianza,
  mlModel.version
);

// 6. Crear detección
const deteccion = DeteccionDuplicado.crear(
  equinoOrigen,
  equinoComparado,
  score.value,
  decisionML.value
);

if (deteccion.isFailure) {
  console.error('Error:', deteccion.error.message);
  return;
}

// 7. Guardar detección
await deteccionRepository.save(deteccion.value);

// 8. Si es duplicado exacto, bloquear
if (deteccion.value.esDuplicadoExacto()) {
  console.log('Duplicado exacto detectado, bloqueando vinculación');
  // Emitir evento DuplicadoDetectado
  equinoOrigen.addEvent(new DuplicadoDetectado({
    deteccionId: deteccion.value.id,
    equinoOrigenId: equinoOrigen.id,
    equinoComparadoId: equinoComparado.id,
    tipoDeteccion: TipoDeteccionEnum.Exacto,
    scoreSimilitud: score.value,
    timestamp: new Date(),
  }));
} else if (deteccion.value.esDuplicadoProbable()) {
  console.log('Duplicado probable detectado, flaggeando para revisión');
  // Flaggear para revisión manual
  await ReglasNegocioUC05.flaggearParaRevision(equinoOrigen, deteccion.value, colaRepository);
  // Emitir evento DuplicadoProbableDetectado
  equinoOrigen.addEvent(new DuplicadoProbableDetectado({
    deteccionId: deteccion.value.id,
    equinoOrigenId: equinoOrigen.id,
    equinoComparadoId: equinoComparado.id,
    scoreSimilitud: score.value,
    revisorAsignadoDID: deteccion.value.revisorAsignadoDID,
    timestamp: new Date(),
  }));
}

console.log('Detección completada:', deteccion.value.id);
console.log('Score:', score.value.valor);
console.log('Tipo:', deteccion.value.tipoDeteccion);
```

---

### 13.2. Ejemplo 2: Revisión Manual con Merge

```typescript
// ejemplo-2-revision-manual-merge.ts
import { DeteccionDuplicado, RevisionManual, DecisionHumana, MergeIdentidades } from './domain';

// 1. Cargar detección de la cola
const deteccion = await DeteccionDuplicado.load('deteccion-123-uuid', deteccionRepository);

// 2. Cargar revisor con KYC validado
const revisor = await Revisor.load('revisor-456-uuid', revisorRepository);

if (!revisor.kycValidado) {
  console.error('Revisor no tiene KYC validado');
  return;
}

// 3. Revisor analiza detección
console.log('Score:', deteccion.scoreSimilitud.valor);
console.log('Features:', deteccion.featuresExtraidas);
console.log('Decisión ML:', deteccion.decisionML.explicabilidad);

// 4. Revisor decide que es duplicado
const decisionHumana = DecisionHumana.crear(
  TipoResolucionEnum.Merge,
  revisor.did,
  'Después de analizar las features y el score de 0.97, confirmo que son el mismo equino con microchip duplicado. El equino origen tiene el microchip original implantado en 2020, y el equino comparado tiene un microchip duplicado implantado erróneamente en 2023.'
);

if (decisionHumana.isFailure) {
  console.error('Error:', decisionHumana.error.message);
  return;
}

// 5. Crear revisión manual
const revision = RevisionManual.crear(
  deteccion.id,
  revisor.did,
  decisionHumana.value,
  decisionHumana.value.justificacion
);

if (revision.isFailure) {
  console.error('Error:', revision.error.message);
  return;
}

// 6. Guardar revisión
await revisionRepository.save(revision.value);

// 7. Resolver detección
await deteccion.resolver(decisionHumana.value);

// 8. Ejecutar merge
const config = new MergeConfig({
  tipoMerge: TipoMergeEnum.Completo,
  camposFusionados: ['identificadores', 'historialEstados', 'documentos'],
  camposPreservados: ['didDefinitivo', 'nombre', 'fechaNacimiento'],
  equinoPrimario: deteccion.equinoOrigenId,
  equinoSecundario: deteccion.equinoComparadoId,
});

const merge = await ReglasNegocioUC05.ejecutarMergeAtomico(
  equinoOrigen,
  equinoComparado,
  deteccion.id,
  config,
  mergeRepository
);

if (merge.isFailure) {
  console.error('Error en merge:', merge.error.message);
  return;
}

// 9. Emitir eventos
equinoOrigen.addEvent(new DuplicadoResuelto({
  deteccionId: deteccion.id,
  tipoResolucion: TipoResolucionEnum.Merge,
  revisorDID: revisor.did,
  timestamp: new Date(),
}));

equinoOrigen.addEvent(new IdentidadesFusionadas({
  mergeId: merge.value.id,
  equinoPrimarioId: equinoOrigen.id,
  equinoSecundarioId: equinoComparado.id,
  tipoMerge: TipoMergeEnum.Completo,
  camposFusionados: config.camposFusionados,
  timestamp: new Date(),
}));

console.log('Merge completado:', merge.value.id);
console.log('DID definitivo preservado:', merge.value.didDefinitivoPreservado);
console.log('Referencias actualizadas:', merge.value.referenciasActualizadas);
```

---

### 13.3. Ejemplo 3: Desambiguación con Feedback al ML

```typescript
// ejemplo-3-desambiguacion-feedback.ts
import { DeteccionDuplicado, Desambiguacion, DecisionHumana, FeedbackRevisor } from './domain';

// 1. Cargar detección de la cola
const deteccion = await DeteccionDuplicado.load('deteccion-789-uuid', deteccionRepository);

// 2. Cargar revisor con KYC validado
const revisor = await Revisor.load('revisor-012-uuid', revisorRepository);

// 3. Revisor analiza detección
console.log('Score:', deteccion.scoreSimilitud.valor);
console.log('Features:', deteccion.featuresExtraidas);

// 4. Revisor decide que NO es duplicado (falso positivo)
const decisionHumana = DecisionHumana.crear(
  TipoResolucionEnum.Desambiguacion,
  revisor.did,
  'Después de analizar las features y el score de 0.87, determino que NO son el mismo equino. El equino origen es un Criollo argentino de 5 años, mientras que el equino comparado es un Cuarto de Milla estadounidense de 3 años. Las similitudes en el nombre son coincidencias.'
);

if (decisionHumana.isFailure) {
  console.error('Error:', decisionHumana.error.message);
  return;
}

// 5. Crear feedback para ML Model
const feedback = FeedbackRevisor.crear(
  deteccion.id,
  false, // La decisión ML fue incorrecta
  TipoFeedbackEnum.Negativo,
  'Falso positivo: los equinos tienen diferentes razas, edades y países de origen. El modelo debe ajustar los pesos de las features de nombre para reducir similitudes coincidentes.'
);

if (feedback.isFailure) {
  console.error('Error:', feedback.error.message);
  return;
}

// 6. Ejecutar desambiguación
const desambiguacion = await ReglasNegocioUC05.ejecutarDesambiguacion(
  deteccion,
  revisor.did,
  decisionHumana.value.justificacion,
  desambiguacionRepository
);

if (desambiguacion.isFailure) {
  console.error('Error:', desambiguacion.error.message);
  return;
}

// 7. Resolver detección
await deteccion.resolver(decisionHumana.value);

// 8. Emitir eventos
equinoOrigen.addEvent(new DuplicadoResuelto({
  deteccionId: deteccion.id,
  tipoResolucion: TipoResolucionEnum.Desambiguacion,
  revisorDID: revisor.did,
  timestamp: new Date(),
}));

equinoOrigen.addEvent(new DesambiguacionCompletada({
  desambiguacionId: desambiguacion.value.id,
  equinoOrigenId: equinoOrigen.id,
  equinoComparadoId: equinoComparado.id,
  revisorDID: revisor.did,
  feedbackEnviado: true,
  timestamp: new Date(),
}));

console.log('Desambiguación completada:', desambiguacion.value.id);
console.log('Feedback enviado al ML Model');
```

---

### 13.4. Ejemplo 4: Fallback a Reglas Heurísticas cuando ML está Caído

```typescript
// ejemplo-4-fallback-reglas.ts
import { MLModel, ReglasNegocioUC05 } from './domain';

// 1. Intentar cargar ML Model
const mlModelResult = await MLModel.loadActivo(mlModelRepository);

if (mlModelResult.isFailure) {
  console.warn('ML Model no disponible, activando fallback a reglas heurísticas');
  
  // 2. Ejecutar fallback
  const score = await ReglasNegocioUC05.fallbackAReglasHeuristicas(
    equinoOrigen,
    equinoComparado
  );
  
  if (score.isFailure) {
    console.error('Error en fallback:', score.error.message);
    return;
  }
  
  console.log('Score calculado con reglas heurísticas:', score.value.valor);
  
  // 3. Crear detección con fallback
  const deteccion = DeteccionDuplicado.crear(
    equinoOrigen,
    equinoComparado,
    score.value,
    DecisionML.crear(
      score.value.esDuplicadoExacto() ? TipoDeteccionEnum.Exacto : 
      score.value.esDuplicadoProbable() ? TipoDeteccionEnum.Probable : 
      TipoDeteccionEnum.NoDuplicado,
      ScoreConfianza.crear(0.5), // Confianza baja para fallback
      'fallback-heuristico'
    ).value
  );
  
  // 4. Guardar detección
  await deteccionRepository.save(deteccion.value);
  
  // 5. Alertar a ML Engineer
  await notifyService.alertarMLEngineer({
    tipo: 'MLModelNoDisponible',
    mlModelId: null,
    timestamp: new Date(),
    fallbackActivado: true,
  });
  
  // 6. Loguear en audit trail
  await kizushiClient.logFallback({
    tipo: 'MLModelNoDisponible',
    equinoOrigenId: equinoOrigen.id,
    equinoComparadoId: equinoComparado.id,
    score: score.value.valor,
    timestamp: new Date(),
  });
  
  console.log('Fallback activado, detección creada con reglas heurísticas');
} else {
  // ML Model disponible, continuar con flujo normal
  const mlModel = mlModelResult.value;
  console.log('ML Model disponible:', mlModel.nombre, mlModel.version);
}
```

---

### 13.5. Ejemplo 5: Ajuste Automático de Thresholds por Accuracy Bajo

```typescript
// ejemplo-5-ajuste-thresholds.ts
import { MLModel, Threshold, MLMetric, ReglasNegocioUC05 } from './domain';

// 1. Cargar ML Model
const mlModel = await MLModel.loadActivo(mlModelRepository);

// 2. Cargar métricas recientes
const metricas = await mlModel.cargarMetricasRecientes(mlMetricRepository);

// 3. Verificar accuracy
if (!mlModel.esAccuracyValido()) {
  console.warn('ML Model accuracy bajo:', mlModel.accuracy);
  
  // 4. Si accuracy < 0.80, desactivar ML
  if (mlModel.accuracy < 0.80) {
    console.error('ML Model accuracy crítico, desactivando');
    
    await mlModel.desactivar('Accuracy < 0.80');
    
    // 5. Notificar a ML Engineer y Ethics Board
    await notifyService.alertarMLEngineer({
      tipo: 'MLModelDesactivado',
      mlModelId: mlModel.id,
      accuracy: mlModel.accuracy,
      timestamp: new Date(),
    });
    
    await notifyService.alertarEthicsBoard({
      tipo: 'MLModelDesactivado',
      mlModelId: mlModel.id,
      accuracy: mlModel.accuracy,
      timestamp: new Date(),
    });
    
    // 6. Emitir evento MLModelDesactivado
    mlModel.addEvent(new MLModelDesactivado({
      mlModelId: mlModel.id,
      razon: 'Accuracy < 0.80',
      accuracyAnterior: mlModel.accuracy,
      timestamp: new Date(),
    }));
    
    return;
  }
  
  // 7. Si accuracy entre 0.80 y 0.95, ajustar thresholds
  console.log('Ajustando thresholds automáticamente');
  
  const thresholdsActuales = await thresholdRepository.loadAll();
  
  for (const threshold of thresholdsActuales.value) {
    // Ajustar límites según accuracy
    const nuevoLimiteExacto = threshold.limiteExacto + 0.02; // Aumentar para ser más estricto
    const nuevoLimiteProbable = threshold.limiteProbable + 0.02;
    
    const nuevoThreshold = Threshold.crear(
      threshold.tipoIdentificador,
      nuevoLimiteExacto,
      nuevoLimiteProbable
    );
    
    if (nuevoThreshold.isFailure) {
      console.error('Error ajustando threshold:', nuevoThreshold.error.message);
      continue;
    }
    
    await thresholdRepository.save(nuevoThreshold.value);
    
    // 8. Emitir evento ThresholdAjustado
    mlModel.addEvent(new ThresholdAjustado({
      thresholdId: threshold.id,
      tipoIdentificador: threshold.tipoIdentificador,
      limiteExactoAnterior: threshold.limiteExacto,
      limiteExactoNuevo: nuevoLimiteExacto,
      limiteProbableAnterior: threshold.limiteProbable,
      limiteProbableNuevo: nuevoLimiteProbable,
      timestamp: new Date(),
    }));
  }
  
  // 9. Notificar a ML Engineer
  await notifyService.alertarMLEngineer({
    tipo: 'ThresholdsAjustados',
    mlModelId: mlModel.id,
    accuracy: mlModel.accuracy,
    timestamp: new Date(),
  });
  
  console.log('Thresholds ajustados automáticamente');
} else {
  console.log('ML Model accuracy válido:', mlModel.accuracy);
}
```

---

### 13.6. Ejemplo 6: Reasignación Automática por Timeout

```typescript
// ejemplo-6-reasignacion-timeout.ts
import { ColaRevisionDuplicados, ReglasNegocioUC05 } from './domain';

// Job programado cada hora
jobScheduler.schedule('reasignarDuplicadosVencidos', '0 * * * *', async () => {
  console.log('Ejecutando job de reasignación de duplicados vencidos');
  
  // 1. Cargar cola de revisión vencida
  const colasVencidas = await colaRepository.findVencidas();
  
  for (const cola of colasVencidas.value) {
    console.log(`Duplicado ${cola.deteccionId} vencido, reasignando`);
    
    // 2. Verificar número de reasignaciones
    if (cola.reasignaciones >= 3) {
      // 3. Escalar a supervisor
      console.log(`Duplicado ${cola.deteccionId} escalado a supervisor`);
      
      await cola.escalarASupervisor();
      
      // 4. Notificar a supervisor
      await notifyService.notificarSupervisor({
        tipo: 'DuplicadoEscalado',
        deteccionId: cola.deteccionId,
        reasignaciones: cola.reasignaciones,
        timestamp: new Date(),
      });
    } else {
      // 5. Reasignar a otro revisor
      const nuevoRevisor = await colaRepository.asignarRevisorRoundRobin();
      
      await cola.reasignar(nuevoRevisor.did);
      
      // 6. Notificar al nuevo revisor
      await notifyService.notificarRevisor({
        tipo: 'DuplicadoReasignado',
        deteccionId: cola.deteccionId,
        revisorDID: nuevoRevisor.did,
        timestamp: new Date(),
      });
      
      console.log(`Duplicado ${cola.deteccionId} reasignado a ${nuevoRevisor.did}`);
    }
    
    // 7. Guardar cambios
    await colaRepository.save(cola);
  }
  
  console.log(`Job completado, ${colasVencidas.value.length} duplicados procesados`);
});
```

---

### 13.7. Ejemplo 7: Feedback Loop para Mejora Continua del ML

```typescript
// ejemplo-7-feedback-loop.ts
import { FeedbackRevisor, MLModel, ReglasNegocioUC05 } from './domain';

// 1. Cargar feedback de revisores
const feedbacks = await feedbackRepository.findPendientes();

// 2. Procesar cada feedback
for (const feedback of feedbacks.value) {
  console.log(`Procesando feedback ${feedback.id}`);
  
  // 3. Enviar feedback al ML Model
  const resultado = await ReglasNegocioUC05.procesarFeedback(
    feedback,
    mlModel,
    feedbackRepository
  );
  
  if (resultado.isFailure) {
    console.error('Error procesando feedback:', resultado.error.message);
    continue;
  }
  
  // 4. Marcar feedback como procesado
  feedback.procesado = true;
  await feedbackRepository.save(feedback);
  
  console.log(`Feedback ${feedback.id} procesado exitosamente`);
}

// 5. Verificar si es necesario reentrenar el modelo
const metricas = await mlModel.cargarMetricasRecientes(mlMetricRepository);

if (mlModel.requiereReentrenamiento(metricas.value)) {
  console.log('ML Model requiere reentrenamiento');
  
  // 6. Iniciar proceso de reentrenamiento
  await mlModel.iniciarReentrenamiento();
  
  // 7. Notificar a ML Engineer
  await notifyService.alertarMLEngineer({
    tipo: 'ReentrenamientoIniciado',
    mlModelId: mlModel.id,
    timestamp: new Date(),
  });
  
  console.log('Reentrenamiento iniciado');
} else {
  console.log('ML Model no requiere reentrenamiento');
}
```

---

### 13.8. Ejemplo 8: Auditoría Ética del ML Model

```typescript
// ejemplo-8-auditoria-etica.ts
import { MLModel, EthicsBoard } from './domain';

// 1. Cargar ML Model
const mlModel = await MLModel.loadActivo(mlModelRepository);

// 2. Cargar Ethics Board
const ethicsBoard = await EthicsBoard.load(ethicsBoardRepository);

// 3. Iniciar auditoría ética
console.log('Iniciando auditoría ética del ML Model');

const auditoria = await ethicsBoard.iniciarAuditoria(mlModel);

if (auditoria.isFailure) {
  console.error('Error iniciando auditoría:', auditoria.error.message);
  return;
}

// 4. Ejecutar tests de fairness
const fairnessResults = await auditoria.value.ejecutarTestsFairness();

console.log('Resultados de fairness:', fairnessResults);

// 5. Verificar transparencia
const transparenciaResults = await auditoria.value.verificarTransparencia();

console.log('Resultados de transparencia:', transparenciaResults);

// 6. Verificar accountability
const accountabilityResults = await auditoria.value.verificarAccountability();

console.log('Resultados de accountability:', accountabilityResults);

// 7. Generar reporte de auditoría
const reporte = await auditoria.value.generarReporte();

console.log('Reporte de auditoría generado:', reporte.id);

// 8. Aprobar o rechazar modelo
if (reporte.cumpleEstándares()) {
  await mlModel.solicitarAprobacionEthics();
  console.log('ML Model aprobado por Ethics Board');
} else {
  await mlModel.desactivar('No cumple estándares éticos');
  console.log('ML Model desactivado por Ethics Board');
  
  // Notificar a ML Engineer
  await notifyService.alertarMLEngineer({
    tipo: 'MLModelRechazado',
    mlModelId: mlModel.id,
    razones: reporte.razonesRechazo,
    timestamp: new Date(),
  });
}

// 9. Publicar reporte de transparencia
await auditoria.value.publicarReporteTransparencia();

console.log('Reporte de transparencia publicado');
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 7 entidades, 12 VOs, 12 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de detección/resolución |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 10+ entidades, 15+ VOs, 15+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 7 | 10+ | Agregar Dataset, TrainingJob, EthicsAudit |
| **Value Objects** | 12 | 15+ | Agregar FairnessMetrics, BiasReport |
| **Enumeraciones** | 12 | 15+ | Agregar TipoBias, NivelRiesgo |
| **Relaciones** | 20 | 28+ | Agregar relaciones con otros UCs |
| **Invariantes** | 25 | 35+ | Agregar invariantes específicas |
| **Domain Events** | 7 | 20+ | Agregar todos los eventos del EPIC |

### 14.3. Criterios de Evolución

El modelo evoluciona cuando:

1. **Nuevos requisitos** del UC lo requieren
2. **Diagramas de estados** revelan nuevas entidades
3. **Diagramas de robustez** identifican nuevos boundaries
4. **Diagramas de secuencia** muestran nuevas interacciones
5. **Modelo de datos** requiere normalización adicional

---

## 15. Consideraciones de Persistencia

### 15.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Equino aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Equino** | `uma.equinos` | Aggregate root table |
| **DeteccionDuplicado** | `uma.detecciones_duplicados` | Entity table |
| **ColaRevisionDuplicados** | `uma.cola_revision_duplicados` | Entity table |
| **RevisionManual** | `uma.revisiones_manuales` | Entity table |
| **MergeIdentidades** | `uma.merges_identidades` | Entity table |
| **Desambiguacion** | `uma.desambiguaciones` | Entity table |
| **MLModel** | `uma.ml_models` | Entity table |
| **MLMetric** | `uma.ml_metrics` | Entity table |
| **ScoreSimilitud** | Embedded en `detecciones_duplicados.score` | Value object column |
| **Features** | `uma.features_ml` (separada por PII) | Value object table |
| **DecisionML** | Embedded en `detecciones_duplicados.decision_ml` | Value object column |
| **DecisionHumana** | Embedded en `revisiones_manuales.decision` | Value object column |
| **Threshold** | `uma.thresholds` | Value object table |
| **MLMetricValue** | Embedded en `ml_metrics.metricas` | Value object column |
| **FeedbackRevisor** | Embedded en `desambiguaciones.feedback` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table |
| **MLEvent** | `uma.ml_events` | Value object table |

### 15.3. Schema Inicial

```sql
-- Schema inicial para UC05
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones
CREATE TYPE uma.tipo_deteccion_enum AS ENUM ('Exacto', 'Probable', 'NoDuplicado');
CREATE TYPE uma.tipo_resolucion_enum AS ENUM ('Merge', 'MergeParcial', 'Desambiguacion', 'EscaladoSupervisor', 'EscaladoEthicsBoard');
CREATE TYPE uma.estado_revision_enum AS ENUM ('Pendiente', 'Asignado', 'EnRevision', 'Resuelto', 'Reasignado', 'Escalado', 'Timeout');
CREATE TYPE uma.estado_merge_enum AS ENUM ('Pendiente', 'Ejecutando', 'Completado', 'Fallido', 'Rollback');
CREATE TYPE uma.estado_ml_model_enum AS ENUM ('Entrenando', 'Validando', 'Activo', 'Desactivado', 'Obsoleto');
CREATE TYPE uma.tipo_similitud_enum AS ENUM ('Microchip', 'UELN', 'Nombre', 'Foto', 'Caracteristicas', 'Compuesta');
CREATE TYPE uma.nivel_duplicado_enum AS ENUM ('Exacto', 'Probable', 'Posible', 'NoDuplicado');
CREATE TYPE uma.tipo_feedback_enum AS ENUM ('Positivo', 'Negativo', 'Neutral', 'Correccion');
CREATE TYPE uma.estado_threshold_enum AS ENUM ('Activo', 'Inactivo', 'Ajustando');
CREATE TYPE uma.ml_decision_type_enum AS ENUM ('Deteccion', 'Clasificacion', 'Prediccion', 'Clustering');
CREATE TYPE uma.tipo_merge_enum AS ENUM ('Completo', 'Parcial', 'Selectivo');
CREATE TYPE uma.tipo_ml_model_enum AS ENUM ('SimilitudMicrochip', 'SimilitudUELN', 'SimilitudNombre', 'SimilitudFoto', 'SimilitudCaracteristicas', 'Compuesto');

-- Tabla: detecciones_duplicados
CREATE TABLE uma.detecciones_duplicados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_origen_id UUID NOT NULL REFERENCES uma.equinos(id),
    equino_comparado_id UUID NOT NULL REFERENCES uma.equinos(id),
    identificador_origen_id UUID NOT NULL REFERENCES uma.identificadores(id),
    identificador_comparado_id UUID NOT NULL REFERENCES uma.identificadores(id),
    tipo_deteccion uma.tipo_deteccion_enum NOT NULL,
    score_similitud DECIMAL(3, 2) NOT NULL CHECK (score_similitud >= 0.0 AND score_similitud <= 1.0),
    tipo_similitud uma.tipo_similitud_enum NOT NULL,
    features_extraidas_id UUID REFERENCES uma.features_ml(id),
    decision_ml JSONB NOT NULL,
    decision_humana JSONB,
    estado uma.estado_revision_enum NOT NULL DEFAULT 'Pendiente',
    revisor_asignado_did VARCHAR(255),
    fecha_asignacion TIMESTAMPTZ,
    fecha_revision TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_detecciones_equinos_diferentes CHECK (equino_origen_id != equino_comparado_id),
    CONSTRAINT chk_detecciones_tenant_origen CHECK (tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_origen_id)),
    CONSTRAINT chk_detecciones_tenant_comparado CHECK (tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_comparado_id))
);

-- Índices
CREATE INDEX idx_detecciones_equino_origen ON uma.detecciones_duplicados(equino_origen_id);
CREATE INDEX idx_detecciones_equino_comparado ON uma.detecciones_duplicados(equino_comparado_id);
CREATE INDEX idx_detecciones_tipo ON uma.detecciones_duplicados(tipo_deteccion);
CREATE INDEX idx_detecciones_estado ON uma.detecciones_duplicados(estado);
CREATE INDEX idx_detecciones_tenant ON uma.detecciones_duplicados(tenant_id);
CREATE INDEX idx_detecciones_score ON uma.detecciones_duplicados(score_similitud);
CREATE INDEX idx_detecciones_fecha ON uma.detecciones_duplicados(created_at DESC);

-- RLS
ALTER TABLE uma.detecciones_duplicados ENABLE ROW LEVEL SECURITY;
CREATE POLICY detecciones_tenant_isolation ON uma.detecciones_duplicados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Tabla: cola_revision_duplicados
CREATE TABLE uma.cola_revision_duplicados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id),
    revisor_did VARCHAR(255) NOT NULL,
    prioridad INTEGER NOT NULL DEFAULT 0,
    fecha_asignacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_limite_revision TIMESTAMPTZ NOT NULL,
    estado uma.estado_revision_enum NOT NULL DEFAULT 'Pendiente',
    reasignaciones INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_cola_fecha_limite CHECK (fecha_limite_revision > fecha_asignacion),
    CONSTRAINT chk_cola_reasignaciones CHECK (reasignaciones >= 0)
);

-- Índices
CREATE INDEX idx_cola_revisor ON uma.cola_revision_duplicados(revisor_did);
CREATE INDEX idx_cola_estado ON uma.cola_revision_duplicados(estado);
CREATE INDEX idx_cola_fecha_limite ON uma.cola_revision_duplicados(fecha_limite_revision);
CREATE INDEX idx_cola_pendientes ON uma.cola_revision_duplicados(fecha_limite_revision)
    WHERE estado = 'Pendiente';

-- Tabla: revisiones_manuales
CREATE TABLE uma.revisiones_manuales (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id),
    revisor_did VARCHAR(255) NOT NULL,
    decision JSONB NOT NULL,
    justificacion TEXT NOT NULL CHECK (LENGTH(justificacion) >= 50),
    kyc_validado BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_revision TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    audit_entry JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_revisiones_kyc CHECK (kyc_validado = TRUE)
);

-- Índices
CREATE INDEX idx_revisiones_deteccion ON uma.revisiones_manuales(deteccion_id);
CREATE INDEX idx_revisiones_revisor ON uma.revisiones_manuales(revisor_did);
CREATE INDEX idx_revisiones_fecha ON uma.revisiones_manuales(fecha_revision DESC);

-- Tabla: merges_identidades
CREATE TABLE uma.merges_identidades (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_primario_id UUID NOT NULL REFERENCES uma.equinos(id),
    equino_secundario_id UUID NOT NULL REFERENCES uma.equinos(id),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id),
    tipo_merge uma.tipo_merge_enum NOT NULL,
    campos_fusionados JSONB NOT NULL,
    campos_preservados JSONB NOT NULL,
    did_definitivo_preservado VARCHAR(255) NOT NULL,
    historial_preservado BOOLEAN NOT NULL DEFAULT TRUE,
    referencias_actualizadas INTEGER NOT NULL DEFAULT 0,
    fecha_merge TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    audit_entry JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_merges_equinos_diferentes CHECK (equino_primario_id != equino_secundario_id),
    CONSTRAINT chk_merges_historial CHECK (historial_preservado = TRUE)
);

-- Índices
CREATE INDEX idx_merges_primario ON uma.merges_identidades(equino_primario_id);
CREATE INDEX idx_merges_secundario ON uma.merges_identidades(equino_secundario_id);
CREATE INDEX idx_merges_deteccion ON uma.merges_identidades(deteccion_id);
CREATE INDEX idx_merges_fecha ON uma.merges_identidades(fecha_merge DESC);

-- Tabla: desambiguaciones
CREATE TABLE uma.desambiguaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deteccion_id UUID NOT NULL REFERENCES uma.detecciones_duplicados(id),
    equino_origen_id UUID NOT NULL REFERENCES uma.equinos(id),
    equino_comparado_id UUID NOT NULL REFERENCES uma.equinos(id),
    revisor_did VARCHAR(255) NOT NULL,
    justificacion TEXT NOT NULL CHECK (LENGTH(justificacion) >= 50),
    feedback_ml JSONB NOT NULL,
    fecha_desambiguacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    audit_entry JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_desambiguaciones_equinos_diferentes CHECK (equino_origen_id != equino_comparado_id)
);

-- Índices
CREATE INDEX idx_desambiguaciones_deteccion ON uma.desambiguaciones(deteccion_id);
CREATE INDEX idx_desambiguaciones_revisor ON uma.desambiguaciones(revisor_did);
CREATE INDEX idx_desambiguaciones_fecha ON uma.desambiguaciones(fecha_desambiguacion DESC);

-- Tabla: ml_models
CREATE TABLE uma.ml_models (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    version VARCHAR(50) NOT NULL,
    tipo uma.tipo_ml_model_enum NOT NULL,
    estado uma.estado_ml_model_enum NOT NULL DEFAULT 'Entrenando',
    accuracy DECIMAL(3, 2) NOT NULL CHECK (accuracy >= 0.0 AND accuracy <= 1.0),
    precision DECIMAL(3, 2) NOT NULL CHECK (precision >= 0.0 AND precision <= 1.0),
    recall DECIMAL(3, 2) NOT NULL CHECK (recall >= 0.0 AND recall <= 1.0),
    f1_score DECIMAL(3, 2) NOT NULL CHECK (f1_score >= 0.0 AND f1_score <= 1.0),
    fecha_entrenamiento TIMESTAMPTZ NOT NULL,
    fecha_activacion TIMESTAMPTZ,
    fecha_desactivacion TIMESTAMPTZ,
    hash_integridad VARCHAR(128) NOT NULL,
    ethics_board_approved BOOLEAN NOT NULL DEFAULT FALSE,
    dataset_entrenamiento_id UUID NOT NULL,
    tenant_id UUID NOT NULL,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_ml_models_version_semver CHECK (version ~ '^\d+\.\d+\.\d+$'),
    CONSTRAINT chk_ml_models_fechas CHECK (
        fecha_entrenamiento <= COALESCE(fecha_activacion, NOW()) AND
        (fecha_desactivacion IS NULL OR fecha_desactivacion > fecha_activacion)
    )
);

-- Índices
CREATE INDEX idx_ml_models_estado ON uma.ml_models(estado);
CREATE INDEX idx_ml_models_tipo ON uma.ml_models(tipo);
CREATE INDEX idx_ml_models_accuracy ON uma.ml_models(accuracy DESC);
CREATE INDEX idx_ml_models_tenant ON uma.ml_models(tenant_id);

-- Tabla: ml_metrics
CREATE TABLE uma.ml_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ml_model_id UUID NOT NULL REFERENCES uma.ml_models(id),
    accuracy DECIMAL(3, 2) NOT NULL CHECK (accuracy >= 0.0 AND accuracy <= 1.0),
    precision DECIMAL(3, 2) NOT NULL CHECK (precision >= 0.0 AND precision <= 1.0),
    recall DECIMAL(3, 2) NOT NULL CHECK (recall >= 0.0 AND recall <= 1.0),
    f1_score DECIMAL(3, 2) NOT NULL CHECK (f1_score >= 0.0 AND f1_score <= 1.0),
    false_positive_rate DECIMAL(3, 2) NOT NULL CHECK (false_positive_rate >= 0.0 AND false_positive_rate <= 1.0),
    false_negative_rate DECIMAL(3, 2) NOT NULL CHECK (false_negative_rate >= 0.0 AND false_negative_rate <= 1.0),
    fairness_score DECIMAL(3, 2) NOT NULL CHECK (fairness_score >= 0.0 AND fairness_score <= 1.0),
    fecha_medicion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    dataset_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_ml_metrics_fecha CHECK (fecha_medicion <= NOW())
);

-- Índices
CREATE INDEX idx_ml_metrics_model ON uma.ml_metrics(ml_model_id);
CREATE INDEX idx_ml_metrics_fecha ON uma.ml_metrics(fecha_medicion DESC);
CREATE INDEX idx_ml_metrics_accuracy ON uma.ml_metrics(accuracy DESC);

-- Tabla: thresholds
CREATE TABLE uma.thresholds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo_identificador uma.tipo_identificador_enum NOT NULL,
    limite_exacto DECIMAL(3, 2) NOT NULL CHECK (limite_exacto > limite_probable),
    limite_probable DECIMAL(3, 2) NOT NULL CHECK (limite_probable > 0.0),
    fecha_actualizacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actualizado_por VARCHAR(255) NOT NULL,
    estado uma.estado_threshold_enum NOT NULL DEFAULT 'Activo',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT uk_thresholds_tipo UNIQUE (tipo_identificador)
);

-- Índices
CREATE INDEX idx_thresholds_tipo ON uma.thresholds(tipo_identificador);
CREATE INDEX idx_thresholds_estado ON uma.thresholds(estado);

-- Tabla: audit_entries
CREATE TABLE uma.audit_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_did VARCHAR(255) NOT NULL,
    accion VARCHAR(255) NOT NULL,
    recurso VARCHAR(255) NOT NULL,
    fecha TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    firma_pqc JSONB NOT NULL,
    ltv_archive_ref VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_audit_entries_fecha CHECK (fecha <= NOW())
);

-- Índices
CREATE INDEX idx_audit_entries_actor ON uma.audit_entries(actor_did);
CREATE INDEX idx_audit_entries_fecha ON uma.audit_entries(fecha DESC);
CREATE INDEX idx_audit_entries_recurso ON uma.audit_entries(recurso);

-- Triggers para append-only en audit_entries
CREATE OR REPLACE FUNCTION uma.prevent_audit_entries_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar audit_entries. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_entries_update();

-- RLS para audit_entries
ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (actor_did IN (SELECT did FROM uma.actores WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Grants para audit_entries (append-only)
REVOKE UPDATE, DELETE ON uma.audit_entries FROM PUBLIC;
GRANT INSERT, SELECT ON uma.audit_entries TO uma_app_role;
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Features ML** | 🔴 Crítico | Cifrado con AES-256-GCM, ZKP |
| **Score de similitud** | 🟠 Restringido | Hash en logs |
| **Información de equinos comparados** | 🟠 Restringido | Encryption at rest |
| **Decisiones de revisores** | 🟡 Confidencial | Access control |
| **Justificaciones de revisores** | 🔴 Crítico | PII encryption |
| **Audit trail** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Feedback ML** | 🟠 Restringido | Encryption at rest |
| **Métricas ML** | 🟢 Público | Sin controles especiales |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | Features ML, justificaciones |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | AuditEntry, eventos |
| **Hash de integridad** | SHA-512 | MLModel.hashIntegridad |
| **Access control** | RBAC + ABAC + ReBAC | RevisionManual, MergeIdentidades |
| **Audit trail** | KIZUSHI WORM | AuditEntry |
| **Privacy by design** | ZKP para features ML | Features VO |
| **KYC para revisores** | HITO validation | RevisionManual.kycValidado |
| **Circuit breakers** | Resilience4j | MLModel |
| **Rate limiting** | API Gateway | Detecciones por tenant |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Data minimization** | Solo features necesarias | Features VO |
| **Purpose limitation** | Solo para detección de duplicados | Todos |
| **Storage limitation** | Políticas de retención | AuditEntry |
| **Right to be forgotten** | Crypto-shredding | Features ML |
| **Right to access** | DSAR support | AuditEntry |
| **Right to portability** | JSON/PDF export | AuditEntry |
| **Privacy by default** | Features cifradas por defecto | Features VO |
| **ZKP para features** | Zero-Knowledge Proofs | Features VO |
| **Consent tracking** | Granular consent | Todos |
| **GDPR Art. 22** | Revisión humana obligatoria | RevisionManual |

---

## 17. Consideraciones Regulatorias y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en Modelo | Verificación |
|----------|-----------|--------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en features | Unit test |
| **UELN Standard** | Formato de UELN | Validación en features | Unit test |
| **SENASA Res. 211/2019** | Validación oficial de microchips | Integración con SENASA API | Integration test |
| **GDPR Art. 22** | Supervisión humana en decisiones automatizadas | RevisionManual obligatoria | Ethics audit |
| **GDPR Art. 25** | Privacy by design | ZKP, encryption, audit trail | Privacy audit |
| **GDPR Art. 30** | Registro de actividades de tratamiento | AuditEntry inmutable | Compliance audit |
| **IEEE 7010** | Well-being metrics para IA | 8 principios éticos | Ethics audit |
| **NIST AI RMF** | AI risk management | Fallback, circuit breakers, monitoring | Ethics audit |
| **Ley 14.346** | Trazabilidad completa | Audit trail inmutable | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + triggers | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Transparencia** | Explicación de score de similitud en DecisionML | UX test |
| **Fairness** | Testing de bias por raza, edad, ubicación en MLMetric | Fairness test |
| **Accountability** | Revisor humano como responsable final en RevisionManual | Ethics audit |
| **Privacy** | ZKP para features ML, PII encryption | Privacy audit |
| **Safety** | Fallback a reglas heurísticas si ML falla | Safety test |
| **Security** | Adversarial testing, input validation | Security test |
| **Inclusiveness** | Revisión humana obligatoria para casos críticos | UX test |
| **Reliability** | Métricas de accuracy monitoreadas continuamente en MLMetric | ML metrics test |

### 17.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Detección de duplicado** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Decisión ML** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Decisión de revisor** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Merge de identidades** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Desambiguación** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Feedback al ML** | ✅ Sí | Permanente | ML Engineer + Ethics Board |
| **Ajuste de thresholds** | ✅ Sí | Permanente | ML Engineer + Ethics Board |
| **Desactivación de ML** | ✅ Sí | Permanente | Auditores + Ethics Board |
| **Aprobación de Ethics Board** | ✅ Sí | Permanente | Auditores |

### 17.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Validación de microchip** | ✅ Cumplido | Features VO |
| **UELN Standard: Validación de UELN** | ✅ Cumplido | Features VO |
| **SENASA Res. 211/2019: Validación oficial** | ✅ Cumplido | Integración SENASA |
| **GDPR Art. 22: Supervisión humana** | ✅ Cumplido | RevisionManual obligatoria |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | ZKP + encryption |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | AuditEntry inmutable |
| **IEEE 7010: Well-being metrics** | ✅ Cumplido | 8 principios éticos |
| **NIST AI RMF: Risk management** | ✅ Cumplido | Fallback + circuit breakers |
| **Ley 14.346: Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en KIZUSHI WORM |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en sellado |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Equino (Aggregate Root)** | `01_EPIC_Domain_Model.md` Sección 4.1 (extendido) |
| **DeteccionDuplicado (Entity)** | `01_Requirements_Specification.md` (UMA-05) RF-001 a RF-006 |
| **ColaRevisionDuplicados (Entity)** | `01_Requirements_Specification.md` (UMA-05) RF-019 a RF-023 |
| **RevisionManual (Entity)** | `01_Requirements_Specification.md` (UMA-05) RF-024 a RF-026 |
| **MergeIdentidades (Entity)** | `01_Requirements_Specification.md` (UMA-05) RF-027 a RF-032 |
| **Desambiguacion (Entity)** | `01_Requirements_Specification.md` (UMA-05) RF-033 a RF-035 |
| **MLModel (Entity)** | `01_Requirements_Specification.md` (UMA-05) RF-011 a RF-018 |
| **MLMetric (Entity)** | `01_Requirements_Specification.md` (UMA-05) RF-018 |
| **ScoreSimilitud (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-003 |
| **Features (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-003 |
| **DecisionML (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-003 |
| **DecisionHumana (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-024 a RF-026 |
| **Threshold (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-013, RF-014 |
| **MLMetricValue (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-018 |
| **ScoreConfianza (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-003 |
| **FeedbackRevisor (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-015, RF-035 |
| **AuditEntry (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-036 a RF-042 |
| **MLEvent (VO)** | `01_Requirements_Specification.md` (UMA-05) RF-016 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Equino** | `05_State_Machine_Diagram.md` (estados de detección/resolución), `08_Final_Class_Design.md` |
| **DeteccionDuplicado** | `10_UC_Specific_Data_Model.md` (tabla `uma.detecciones_duplicados`) |
| **ColaRevisionDuplicados** | `10_UC_Specific_Data_Model.md` (tabla `uma.cola_revision_duplicados`) |
| **RevisionManual** | `10_UC_Specific_Data_Model.md` (tabla `uma.revisiones_manuales`) |
| **MergeIdentidades** | `10_UC_Specific_Data_Model.md` (tabla `uma.merges_identidades`) |
| **Desambiguacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.desambiguaciones`) |
| **MLModel** | `10_UC_Specific_Data_Model.md` (tabla `uma.ml_models`) |
| **MLMetric** | `10_UC_Specific_Data_Model.md` (tabla `uma.ml_metrics`) |
| **ScoreSimilitud** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **Features** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **DecisionML** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **DecisionHumana** | `08_Final_Class_Design.md` (implementación) |
| **Threshold** | `08_Final_Class_Design.md` (implementación) |
| **MLMetricValue** | `08_Final_Class_Design.md` (implementación) |
| **FeedbackRevisor** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (implementación) |
| **MLEvent** | `07_Domain_Events_Contract.md` (eventos) |

### 18.3. Matriz de Trazabilidad

| Elemento | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|----------|-----|------|-----|--------|------|---------|-------|
| **Equino** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | POST /v1/duplicados/detectar | Todos | UMA-05-T-* |
| **DeteccionDuplicado** | RF-001 a RF-006 | RNF-001 a RNF-012 | — | BR-UMA-053 a BR-UMA-056 | POST /v1/duplicados/detectar | DuplicadoDetectado, DuplicadoProbableDetectado | UMA-05-T-I-01 |
| **ColaRevisionDuplicados** | RF-019 a RF-023 | RNF-019 | — | BR-UMA-066 a BR-UMA-070 | GET /v1/duplicados/cola-revision | — | UMA-05-T-I-02 |
| **RevisionManual** | RF-024 a RF-026 | RNF-041, RNF-046 | RE-006 | BR-UMA-071 a BR-UMA-073 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto | UMA-05-T-I-03 |
| **MergeIdentidades** | RF-027 a RF-032 | RNF-008, RNF-081 | RE-003, RE-009 | BR-UMA-074 a BR-UMA-079 | POST /v1/duplicados/merge | IdentidadesFusionadas | UMA-05-T-I-04 |
| **Desambiguacion** | RF-033 a RF-035 | RNF-008, RNF-027 | RE-005, RE-007 | BR-UMA-080 a BR-UMA-082 | POST /v1/duplicados/desambiguar | DesambiguacionCompletada | UMA-05-T-I-05 |
| **MLModel** | RF-011 a RF-018 | RNF-021 a RNF-028, RNF-045 | RE-001 a RE-020 | BR-UMA-058 a BR-UMA-065 | PUT /v1/duplicados/config/thresholds | MLModelDesactivado, ThresholdAjustado | UMA-05-T-ML-* |
| **MLMetric** | RF-018 | RNF-021 a RNF-028 | RE-001 a RE-020 | BR-UMA-065 | GET /v1/duplicados/metrics/ml | — | UMA-05-T-ML-02 |
| **ScoreSimilitud** | RF-003 | RNF-001, RNF-004 | RE-001 | BR-UMA-055 | POST /v1/duplicados/detectar | — | UMA-05-T-U-01 |
| **Features** | RF-003 | RNF-004, RNF-036 | RE-004 | BR-UMA-058 | POST /v1/duplicados/detectar | — | UMA-05-T-ML-02 |
| **DecisionML** | RF-003 | RNF-001, RNF-047 | RE-001, RE-019 | BR-UMA-058 | POST /v1/duplicados/detectar | — | UMA-05-T-ML-03 |
| **DecisionHumana** | RF-024 a RF-026 | RNF-041, RNF-046 | RE-003, RE-006, RE-007 | BR-UMA-071 a BR-UMA-073 | POST /v1/duplicados/detecciones/{id}/resolver | DuplicadoResuelto | UMA-05-T-I-03 |
| **Threshold** | RF-013, RF-014 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | PUT /v1/duplicados/config/thresholds | ThresholdAjustado | UMA-05-T-AD-01 |
| **MLMetricValue** | RF-018 | RNF-021 a RNF-028 | RE-001 a RE-020 | BR-UMA-065 | GET /v1/duplicados/metrics/ml | — | UMA-05-T-ML-02 |
| **ScoreConfianza** | RF-003 | RNF-001 | RE-001 | BR-UMA-058 | POST /v1/duplicados/detectar | — | UMA-05-T-U-01 |
| **FeedbackRevisor** | RF-015, RF-035 | RNF-027 | RE-005, RE-008 | BR-UMA-062, BR-082 | POST /v1/duplicados/feedback | — | UMA-05-T-ML-04 |
| **AuditEntry** | RF-036 a RF-042 | RNF-041, RNF-081, RNF-082 | RE-009 | BR-UMA-083 a BR-UMA-088 | GET /v1/duplicados/audit-trail | — | UMA-05-T-I-06 |
| **MLEvent** | RF-016 | RNF-021 | RE-013 | BR-UMA-063 | — | Todos los eventos ML | UMA-05-T-ML-05 |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC05-001: DeteccionDuplicado como Entity Principal con Dos Niveles

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados tiene dos niveles (exacto y probable) que requieren diferentes acciones.
- **Decisión:** Modelar DeteccionDuplicado como entity con métodos para clasificar en dos niveles.
- **Consecuencias:**
  - ✅ Bloqueo automático de duplicados ciertos
  - ✅ Revisión humana de casos ambiguos
  - ✅ Balance entre automatización y supervisión humana
  - ⚠️ Requiere ML Model con alta accuracy
  - ⚠️ Necesita revisores humanos capacitados
  - ⚠️ Costo de revisión manual

### 19.2. ADR-DM-UC05-002: MLModel como Entity Propia con Versionado

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model es un componente crítico que requiere versionado, métricas y feedback loop.
- **Decisión:** Modelar MLModel como entity separada con versionado semver, métricas de accuracy y aprobación del Ethics Board.
- **Consecuencias:**
  - ✅ Versionado explícito de modelos
  - ✅ Métricas de accuracy monitoreadas
  - ✅ Feedback loop para mejora continua
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Requiere approval del Ethics Board
  - ⚠️ Necesita monitoreo continuo

### 19.3. ADR-DM-UC05-003: ColaRevisionDuplicados y RevisionManual como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** La revisión manual tiene dos fases: asignación en cola y ejecución de la revisión.
- **Decisión:** Modelar ColaRevisionDuplicados (asignación) y RevisionManual (ejecución) como entities separadas.
- **Consecuencias:**
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de revisión
  - ✅ Audit trail separado para cada fase
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 19.4. ADR-DM-UC05-004: MergeIdentidades y Desambiguacion como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** La resolución de duplicados tiene dos caminos: merge (si es duplicado) o desambiguación (si no es duplicado).
- **Decisión:** Modelar MergeIdentidades y Desambiguacion como entities separadas con responsabilidades distintas.
- **Consecuencias:**
  - ✅ Separación clara de responsabilidades
  - ✅ Cada entity tiene su propio audit trail
  - ✅ Fácil extensión de tipos de resolución
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere validación de consistencia
  - ⚠️ Necesita feedback loop para desambiguación

### 19.5. ADR-DM-UC05-005: ScoreSimilitud y DecisionML como VOs con Validación Estricta

- **Estado**: ✅ Accepted
- **Contexto:** Los scores de similitud y las decisiones ML son críticos para la detección de duplicados.
- **Decisión:** Modelar ScoreSimilitud y DecisionML como VOs con validación estricta (rango 0.0-1.0, explicabilidad obligatoria).
- **Consecuencias:**
  - ✅ Validación encapsulada
  - ✅ Explicabilidad garantizada
  - ✅ Transparencia de decisiones
  - ⚠️ Requiere validación compleja
  - ⚠️ Posible overhead de validación
  - ⚠️ Necesita documentación clara de criterios

### 19.6. ADR-DM-UC05-006: DecisionHumana como VO con Justificación Obligatoria

- **Estado**: ✅ Accepted
- **Contexto:** Las decisiones humanas deben estar completamente documentadas para accountability.
- **Decisión:** Modelar DecisionHumana como VO con justificación obligatoria (mín 50 caracteres) y KYC validado.
- **Consecuencias:**
  - ✅ Accountability clara
  - ✅ Audit trail completo
  - ✅ Compliance con GDPR Art. 22
  - ⚠️ Fricción adicional para revisores
  - ⚠️ Requiere UI adecuada para capturar justificación
  - ⚠️ Necesita proceso de apelación

### 19.7. ADR-DM-UC05-007: Threshold como VO Configurable por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Diferentes tipos de identificadores requieren diferentes thresholds para clasificación.
- **Decisión:** Modelar Threshold como VO configurable por tipo de identificador con ajuste automático.
- **Consecuencias:**
  - ✅ Optimización por tipo
  - ✅ Flexibilidad de configuración
  - ✅ Mejor accuracy
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere administración
  - ⚠️ Posible inconsistencia entre tipos

### 19.8. ADR-DM-UC05-008: FeedbackRevisor como VO para ML Improvement

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model necesita mejorar continuamente con feedback de revisores humanos.
- **Decisión:** Modelar FeedbackRevisor como VO con tipo de feedback (positivo/negativo/neutral/corrección) y comentarios.
- **Consecuencias:**
  - ✅ ML Model mejora continuamente
  - ✅ Reducción de falsos positivos/negativos
  - ✅ Adaptación a casos específicos
  - ⚠️ Requiere versionado de modelos
  - ⚠️ Necesita validación de feedback
  - ⚠️ Riesgo de overfitting

### 19.9. ADR-DM-UC05-009: AuditEntry como VO Inmutable con PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser auditables e inmutables.
- **Decisión:** Modelar AuditEntry como VO inmutable con firma PQC + LTV en KIZUSHI WORM.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 19.10. ADR-DM-UC05-010: MLMetric como Entity para Monitoreo Continuo

- **Estado**: ✅ Accepted
- **Contexto:** Las métricas del ML Model deben monitorearse continuamente para detectar degradación.
- **Decisión:** Modelar MLMetric como entity con métricas de accuracy, precision, recall, F1-score y fairness.
- **Consecuencias:**
  - ✅ Monitoreo continuo de calidad
  - ✅ Detección temprana de degradación
  - ✅ Transparencia de performance
  - ⚠️ Storage adicional para métricas
  - ⚠️ Requiere procesamiento de métricas
  - ⚠️ Necesita alertas de degradación

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC05-001** | ML Model tiene accuracy < 0.95 | 3 | 5 | 15 | Testing exhaustivo + fallback a reglas | ML Engineer |
| **RISK-DM-UC05-002** | ML Model tiene bias | 2 | 5 | 10 | Fairness testing + Ethics Board review | ML Engineer + Ethics |
| **RISK-DM-UC05-003** | ML poisoning attack | 2 | 5 | 10 | Adversarial testing + input validation | Security Lead |
| **RISK-DM-UC05-004** | Falsos positivos altos | 3 | 4 | 12 | Ajuste de thresholds + revisión humana | ML Engineer |
| **RISK-DM-UC05-005** | Falsos negativos altos | 3 | 4 | 12 | Ajuste de thresholds + detección secundaria | ML Engineer |
| **RISK-DM-UC05-006** | ML Model no disponible | 3 | 4 | 12 | Fallback a reglas heurísticas | SRE Lead |
| **RISK-DM-UC05-007** | Revisores humanos no disponibles | 3 | 3 | 9 | Reasignación automática + escalado | Operations Lead |
| **RISK-DM-UC05-008** | Merge falla por inconsistencia | 2 | 5 | 10 | Rollback automático + validación previa | Architect |
| **RISK-DM-UC05-009** | Audit trail se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-DM-UC05-010** | Ethics Board no aprueba modelo | 2 | 5 | 10 | Revisión temprana + documentación completa | Ethics Lead |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-05) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-05) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | Integración bidireccional |
| `01_EPIC_Domain_Model.md` (EPIC) | Superconjunto: modelo completo del EPIC |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Estados del equino |
| `03_Business_Rules_Catalog.md` (EPIC) | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` (EPIC) | Estándares de identificación |
| `05_Data_Dictionary.md` (EPIC) | Diccionario de datos |
| `07_Domain_Events_Contract.md` (EPIC) | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` (EPIC) | Permisos de actores |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Privacidad y retención |
| `10_AI_Ethics_Standards.md` (EPIC) | Ética en IA |

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en AuditEntry |
| `10_AI_Ethics_Standards.md` | IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas de clases |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas UML |
| **DDD** | ArchUnit, jqassistant | Validación de arquitectura |
| **Persistence** | PostgreSQL, Prisma, TypeORM | ORM y base de datos |
| **Validation** | Zod, Joi, class-validator | Validación de VOs |
| **Testing** | Jest, Pytest | Unit tests de invariantes |
| **ML Testing** | TensorFlow, PyTorch | Fairness testing |
| **Ethics Auditing** | Custom tools | Ethics Board review |
| **Documentation** | Markdown, Git | Versionado |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Equino con detección + resolución), 7 entidades (DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric), 12 value objects (ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue, ScoreConfianza, FeedbackRevisor, AuditEntry, MLEvent), 12 enumeraciones, 7 domain events, 20 relaciones, 25 invariantes, 22 reglas de negocio, 8 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias/éticas, trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 23. Anexos

- **Anexo A:** Diagrama de Clases en PlantUML (source code)
- **Anexo B:** Diagrama de Relaciones en PlantUML (source code)
- **Anexo C:** Schema PostgreSQL completo (SQL)
- **Anexo D:** Ejemplos de Instanciación en TypeScript (code)
- **Anexo E:** Invariantes de Dominio (lista completa)
- **Anexo F:** Reglas de Negocio Aplicadas (mapeo completo)
- **Anexo G:** DDD Reference (Eric Evans)
- **Anexo H:** UML 2.5 Specification
- **Anexo I:** IEEE 7010 Standard (Well-being Metrics for AI)
- **Anexo J:** NIST AI RMF (AI Risk Management Framework)
- **Anexo K:** GDPR Art. 22 (Automated Decision-Making)
- **Anexo L:** ISO 11784/11785 Standard
- **Anexo M:** UELN Standard (WAHO)
- **Anexo N:** SENASA Resolución 211/2019
- **Anexo O:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo P:** W3C DID Core Specification
- **Anexo Q:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo R:** RFC 3126 (LTV)
- **Anexo S:** RFC 3161 (Timestamp)
- **Anexo T:** ISO 27001 - Security Management
- **Anexo U:** SOC 2 Type II - Security Controls
- **Anexo V:** ML Model Card Template
- **Anexo W:** Fairness Testing Protocol
- **Anexo X:** Ethics Board Review Checklist
- **Anexo Y:** Feedback Loop Design
- **Anexo Z:** Threshold Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la integridad de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-05. Acceso obligatorio para Domain Architects, Tech Leads, ML Engineers, Ethics Board, Legal Counsel y desarrolladores.</i>
</div>