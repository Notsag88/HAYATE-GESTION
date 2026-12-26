# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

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

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-07: Importación Masiva de Equinos Legacy**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
- **Fallback graceful** a validación manual, notificación diferida y certificado temporal
- **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM
- **Procesamiento asíncrono** con jobs en cola y dashboard de progreso
- **Rollback transaccional** completo en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Checkpointing** para recovery ante fallos
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson
9. **Modelar procesamiento masivo**: Componentes específicos para bulk operations
10. **Modelar procesamiento asíncrono**: Componentes para jobs y dashboard de progreso
11. **Modelar integración bidireccional**: Con UMA-03, UMA-04, UMA-05
12. **Modelar fallbacks graceful**: A asignación local, detección local, notificación diferida
13. **Modelar rollback transaccional**: Como estrategia de recovery
14. **Modelar protección especial**: De datos legacy (GDPR Art. 25)

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **14 componentes Boundary** (interfaces de usuario, API, sistemas regulatorios, parsers, transformers)
- ✅ **28 componentes Control** (coordinadores de lógica de negocio)
- ✅ **9 componentes Entity** (aggregate root, entidades, VOs relacionados)
- ✅ **12 componentes Value Object** (tipos, estados, identificadores)
- ✅ **13 actores** (2 primarios, 8 secundarios internos, 3 secundarios externos)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **8 flujos de interacción** principales (uno por cada operación clave)
- ✅ **Consideraciones de seguridad, privacidad, performance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos
- ✅ **Evolución** hacia el diagrama de secuencia

### 1.4. No Alcance

- ❌ Diagrama de secuencia detallado (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Implementación de código (→ repositorio)
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-07) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-07) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-07) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-07) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | **Integración bidireccional**: validación de padres, detección duplicados, asignación IDs |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25 para datos legacy) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC07 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Data Migration Specialist, Administrador |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebFormImportacion, APIEndpoint, FileParser |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | ImportacionCoordinator, FileValidator |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Importacion, ImportacionBatch, ImportacionRegistro |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC07 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Data Migration Specialist → WebFormImportacion |
| **R2** | Boundary → Control | ✅ WebFormImportacion → ImportacionCoordinator |
| **R3** | Control → Entity | ✅ ImportacionCoordinator → Importacion |
| **R4** | Control → Control | ✅ ImportacionCoordinator → FileValidator |
| **R5** | Entity → Entity | ✅ Importacion → ImportacionBatch |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC07 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC07 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC07 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC07 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC07 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC07 |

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
| **RD11** | **Migration-Aware** | Procesos de migración legacy modelados explícitamente |
| **RD12** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing |
| **RD13** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs y dashboard |
| **RD14** | **Rollback-Aware** | Estrategias de recovery modeladas |
| **RD15** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 |
| **RD16** | **Privacy-Aware** | Protección de datos legacy (GDPR Art. 25) |
| **RD17** | **Graceful Fallback** | Fallbacks graceful modelados |
| **RD18** | **Bidirectional Integration** | Integración con UMA-03, UMA-04, UMA-05 |
| **RD19** | **Dry-Run Support** | Modo de prueba sin persistir cambios |
| **RD20** | **Custom Transformation** | Scripts configurables en sandbox |
| **RD21** | **Checkpointing** | Recovery points para fallos |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Data Migration Specialist`, `Administrador` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormImportacion`, `APIEndpoint`, `FileParser` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `ImportacionCoordinator`, `FileValidator` |
| **Entity** | Sustantivo de dominio | `Importacion`, `ImportacionBatch`, `ImportacionRegistro` |
| **Value Object** | Sustantivo de dominio | `ArchivoImportacion`, `FormatoArchivo`, `ProgresoImportacion` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Boundary | Interfaces de usuario y API |
| **🟢 Verde** | Control | Lógica de coordinación |
| **🟠 Naranja** | Entity | Entidades de dominio |
| **🟣 Morado** | Value Object | Objetos de valor inmutables |
| **⚫ Negro** | Actor | Actores humanos y sistemas |
| **🔴 Rojo** | Regulatory Component | Componentes regulatorios (SENASA, stud books) |
| **🟡 Amarillo** | Migration Component | Componentes de migración legacy |
| **🟤 Marrón** | Async Component | Componentes de procesamiento asíncrono |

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
[ETH: GDPR Art. 25]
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
| **Aggregate Root: Importacion** | → Entity `Importacion` + Control `ImportacionCoordinator` |
| **Entity: ImportacionBatch** | → Entity `ImportacionBatch` + Control `BatchProcessor` |
| **Entity: ImportacionRegistro** | → Entity `ImportacionRegistro` + Control `DataTransformer` |
| **Entity: ImportacionError** | → Entity `ImportacionError` + Control `ErrorManager` |
| **Entity: ImportacionLog** | → Entity `ImportacionLog` + Control `AuditTrailManager` |
| **Entity: ImportacionReporte** | → Entity `ImportacionReporte` + Control `ReportGenerator` |
| **Entity: MapeoCampos** | → Entity `MapeoCampos` + Control `MappingConfigurator` |
| **Entity: TransformacionCustom** | → Entity `TransformacionCustom` + Control `ScriptValidator` |
| **Entity: EquinoImportado** | → Entity `EquinoImportado` + Control `IDAssigner` |
| **VO: ArchivoImportacion** | → VO `ArchivoImportacion` + Control `FileValidator` |
| **VO: FormatoArchivo** | → VO `FormatoArchivo` + Control `FileParser` |
| **VO: ProgresoImportacion** | → VO `ProgresoImportacion` + Control `ProgressTracker` |
| **VO: EstadisticasImportacion** | → VO `EstadisticasImportacion` + Control `StatisticsCalculator` |
| **VO: ConfiguracionImportacion** | → VO `ConfiguracionImportacion` |
| **VO: ResultadoValidacion** | → VO `ResultadoValidacion` + Control `DataValidator` |
| **VO: RegistroLegacy** | → VO `RegistroLegacy` + Control `LegacyDataParser` |
| **VO: RegistroTransformado** | → VO `RegistroTransformado` + Control `DataTransformer` |
| **VO: DuplicadoDetectado** | → VO `DuplicadoDetectado` + Control `DuplicateDetector` |
| **VO: ResolucionDuplicado** | → VO `ResolucionDuplicado` + Control `ResolutionAssistant` |
| **VO: JobImportacion** | → VO `JobImportacion` + Control `JobSchedulerService` |
| **VO: CheckpointImportacion** | → VO `CheckpointImportacion` + Control `CheckpointManager` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Boundaries** | 9 | 13 | 12 | 12 | 14 | 12 | **14** (+ FileParser, DataTransformer, JobScheduler, CheckpointManager) |
| **Controls** | 10 | 18 | 20 | 26 | 28 | 26 | **28** (+ ImportacionCoordinator, FileValidator, MappingConfigurator, DataTransformer, DuplicateDetector, IDAssigner, BatchProcessor, ProgressTracker, RollbackManager, ReportGenerator, FallbackManager, NotificationService, AuditTrailManager, PersistenceManager, EventPublisher, SealingManager, CheckpointManager, ScriptValidator, ResolutionAssistant, ErrorManager, StatisticsCalculator, LegacyDataParser) |
| **Entities** | 5 | 7 | 9 | 6 | 8 | 6 | **9** (+ Importacion, ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado) |
| **Value Objects** | 8 | 11 | 12 | 10 | 12 | 10 | **12** (+ ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion) |
| **Actors** | 11 | 13 | 11 | 13 | 14 | 12 | **13** (+ Data Migration Specialist, Administrador, SENASA, Stud Books, Sistemas Legacy) |
| **Migration Components** | 0 | 0 | 0 | 0 | 0 | 0 | **3** (FileParser, DataTransformer, LegacyDataParser) |
| **Async Components** | 0 | 0 | 0 | 0 | 0 | 0 | **3** (JobSchedulerService, ProgressTracker, CheckpointManager) |
| **Rollback Components** | 0 | 0 | 0 | 0 | 0 | 0 | **1** (RollbackManager) |
| **Bulk Components** | 0 | 0 | 0 | 0 | 0 | 0 | **2** (BatchProcessor, DuplicateDetector) |
| **Fallback Components** | 0 | 0 | 0 | 0 | 0 | 0 | **1** (FallbackManager con 3 fallbacks) |
| **Bidirectional Integration** | No | No | No | No | Sí | Sí | **Sí** (UMA-03 + UMA-04 + UMA-05) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC07_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) — UC07: Importación Masiva de Equinos Legacy (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Data Migration\nSpecialist" as DMS #1976D2
actor "Administrador" as Admin #1976D2

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM" as SHUGO #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "UMA-03\n(Regularización)" as UMA03 #757575
actor "UMA-04\n(Gestión IDs)" as UMA04 #757575
actor "UMA-05\n(Detección Duplicados)" as UMA05 #757575
actor "Job Scheduler" as Scheduler #757575

' ===== ACTORES SECUNDARIOS EXTERNOS =====
actor "SENASA\n(Regulador)" as SENASA #D32F2F
actor "Stud Books\n(Registros Genealógicos)" as StudBooks #D32F2F
actor "Sistemas Legacy\n(Fuente de Datos)" as Legacy #795548

' ===== BOUNDARIES =====
package "🔵 Boundaries (Interfaces)" {
    boundary "WebForm\nImportación" as WebForm #1976D2
    boundary "API Endpoint\n/v1/importaciones/*" as API #1976D2
    boundary "File Parser\n(Multi-formato)" as FileParser #795548
    boundary "Data Transformer\n(Legacy → HAYATE)" as DataTransformer #795548
    boundary "UMA-05\nInterface" as UMA05_IF #1976D2
    boundary "UMA-04\nInterface" as UMA04_IF #1976D2
    boundary "UMA-03\nInterface" as UMA03_IF #1976D2
    boundary "SENASA Interface\n(REST)" as SENASA_IF #D32F2F
    boundary "Stud Book\nInterface" as StudBook_IF #D32F2F
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
    boundary "Job Scheduler\nInterface" as Scheduler_IF #795548
}

' ===== CONTROLS =====
package "🟢 Controls (Coordinadores)" {
    control "Importación\nCoordinator" as ImpCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "File\nValidator" as FileVal #388E3C
    control "Mapping\nConfigurator" as MapConfig #388E3C
    control "Data\nValidator" as DataVal #388E3C
    control "Duplicate\nDetector" as DupDet #388E3C
    control "ID\nAssigner" as IDAssign #388E3C
    control "Batch\nProcessor" as BatchProc #388E3C
    control "Progress\nTracker" as ProgTrack #388E3C
    control "Rollback\nManager" as RollbackMgr #388E3C
    control "Report\nGenerator" as RepGen #388E3C
    control "Fallback\nManager" as FallbackMgr #388E3C
    control "Notification\nService" as NotifSvc #388E3C
    control "Audit Trail\nManager" as AuditMgr #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
    control "Checkpoint\nManager" as CheckMgr #388E3C
    control "Script\nValidator" as ScriptVal #795548
    control "Resolution\nAssistant" as ResAssist #388E3C
    control "Error\nManager" as ErrorMgr #388E3C
    control "Statistics\nCalculator" as StatsCalc #388E3C
    control "Legacy Data\nParser" as LegacyParser #795548
    control "Job Scheduler\nService" as JobSvc #388E3C
    control "UMA-03\nIntegration" as UMA03Int #388E3C
    control "UMA-04\nIntegration" as UMA04Int #388E3C
    control "UMA-05\nIntegration" as UMA05Int #388E3C
}

' ===== ENTITIES =====
package "🟠 Entities (Dominio)" {
    entity "Importacion\n(Aggregate Root)" as Importacion #F57C00
    entity "ImportacionBatch" as Batch #F57C00
    entity "ImportacionRegistro" as Registro #F57C00
    entity "ImportacionError" as Error #F57C00
    entity "ImportacionLog" as Log #F57C00
    entity "ImportacionReporte" as Reporte #F57C00
    entity "MapeoCampos" as Mapeo #F57C00
    entity "TransformacionCustom" as Transform #F57C00
    entity "EquinoImportado" as EquinoImp #F57C00
}

' ===== VALUE OBJECTS =====
package "🟣 Value Objects" {
    entity "ArchivoImportacion" as Archivo #7B1FA2
    entity "FormatoArchivo" as Formato #7B1FA2
    entity "ProgresoImportacion" as Progreso #7B1FA2
    entity "EstadisticasImportacion" as Estadisticas #7B1FA2
    entity "ConfiguracionImportacion" as Config #7B1FA2
    entity "ResultadoValidacion" as ResultadoVal #7B1FA2
    entity "RegistroLegacy" as RegLegacy #7B1FA2
    entity "RegistroTransformado" as RegTrans #7B1FA2
    entity "DuplicadoDetectado" as Duplicado #7B1FA2
    entity "ResolucionDuplicado" as Resolucion #7B1FA2
    entity "JobImportacion" as Job #7B1FA2
    entity "CheckpointImportacion" as Checkpoint #7B1FA2
    entity "AuditEntry" as AuditEntry #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
}

' ===== RELACIONES ACTOR → BOUNDARY =====
DMS --> WebForm : "Sube archivo legacy\nConfigura mapeo\nAprueba importación\nMonitorea progreso"
Admin --> WebForm : "Supervisa importación\nAprueba rollback\nConsulta reportes"
Legacy --> FileParser : "Provee datos legacy"
Scheduler_IF --> JobSvc : "Trigger reintentos"

' ===== RELACIONES BOUNDARY → CONTROL =====
WebForm --> ImpCoord : "Submit importación"
API --> ImpCoord : "Forward request"
FileParser --> LegacyParser : "Parse legacy data"
DataTransformer --> DataTransformer : "Transform data"
UMA05_IF --> UMA05Int : "Detect duplicates"
UMA04_IF --> UMA04Int : "Assign IDs"
UMA03_IF --> UMA03Int : "Regularize equinos"
SENASA_IF --> NotifSvc : "Notify birth"
StudBook_IF --> NotifSvc : "Notify registration"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
HITO_IF --> FileVal : "Validate actors"
KIZUSHI_IF --> AuditMgr : "Log audit entry"
KIZUSHI_IF --> SealMgr : "Seal with PQC"
NOTIFY_IF --> NotifSvc : "Send notifications"

' ===== RELACIONES CONTROL → CONTROL =====
ImpCoord --> AuthVal : "Validate auth"
ImpCoord --> AuthzVal : "Validate perms"
ImpCoord --> FileVal : "Validate file"
ImpCoord --> MapConfig : "Configure mapping"
ImpCoord --> DataVal : "Validate data"
ImpCoord --> DupDet : "Detect duplicates"
ImpCoord --> IDAssign : "Assign IDs"
ImpCoord --> BatchProc : "Process batches"
ImpCoord --> ProgTrack : "Track progress"
ImpCoord --> RollbackMgr : "Handle rollback"
ImpCoord --> RepGen : "Generate report"
ImpCoord --> FallbackMgr : "Handle fallbacks"
ImpCoord --> NotifSvc : "Notify stakeholders"
ImpCoord --> AuditMgr : "Log audit entry"
ImpCoord --> PersistMgr : "Persist data"
ImpCoord --> EventPub : "Publish events"
ImpCoord --> SealMgr : "Seal events"
ImpCoord --> CheckMgr : "Manage checkpoints"
ImpCoord --> ScriptVal : "Validate script"
ImpCoord --> ResAssist : "Assist resolution"
ImpCoord --> ErrorMgr : "Manage errors"
ImpCoord --> StatsCalc : "Calculate statistics"
ImpCoord --> LegacyParser : "Parse legacy data"
ImpCoord --> JobSvc : "Schedule jobs"
ImpCoord --> UMA03Int : "Integrate with UMA-03"
ImpCoord --> UMA04Int : "Integrate with UMA-04"
ImpCoord --> UMA05Int : "Integrate with UMA-05"

FileVal --> FileParser : "Parse file"
MapConfig --> DataTransformer : "Apply mapping"
DataTransformer --> DataTransformer : "Transform data"
DupDet --> UMA05 : "Detect duplicates"
DupDet --> FallbackMgr : "Fallback if fails"
IDAssign --> UMA04 : "Assign IDs"
IDAssign --> FallbackMgr : "Fallback if fails"
BatchProc --> CheckMgr : "Save checkpoint"
RollbackMgr --> PersistMgr : "Rollback transaction"
NotifSvc --> SENASA : "Notify SENASA"
NotifSvc --> StudBooks : "Notify stud books"
NotifSvc --> NOTIFY : "Notify stakeholders"
AuditMgr --> KIZUSHI : "Log audit"
SealMgr --> KIZUSHI : "Seal with PQC"
ScriptVal --> Transform : "Validate script"
ResAssist --> Duplicado : "Assist resolution"
ErrorMgr --> Error : "Manage errors"
StatsCalc --> Estadisticas : "Calculate statistics"
LegacyParser --> RegLegacy : "Parse legacy data"
JobSvc --> Scheduler_IF : "Schedule job"
UMA03Int --> UMA03 : "Regularize"
UMA04Int --> UMA04 : "Assign IDs"
UMA05Int --> UMA05 : "Detect duplicates"

' ===== RELACIONES CONTROL → ENTITY =====
PersistMgr --> Importacion : "Load/Update"
PersistMgr --> Batch : "Create/Update"
PersistMgr --> Registro : "Create/Update"
PersistMgr --> Error : "Create/Update"
PersistMgr --> Log : "Create"
PersistMgr --> Reporte : "Create"
PersistMgr --> Mapeo : "Load/Update"
PersistMgr --> Transform : "Load/Update"
PersistMgr --> EquinoImp : "Create"

ImpCoord --> Importacion : "Load/Update"
FileVal --> Archivo : "Validate"
MapConfig --> Mapeo : "Configure"
DataTransformer --> RegTrans : "Transform"
DupDet --> Duplicado : "Detect"
IDAssign --> EquinoImp : "Assign IDs"
BatchProc --> Batch : "Process"
ProgTrack --> Progreso : "Track"
RollbackMgr --> Importacion : "Rollback"
RepGen --> Reporte : "Generate"
AuditMgr --> Log : "Log"
SealMgr --> Firma : "Seal"
CheckMgr --> Checkpoint : "Save"
ScriptVal --> Transform : "Validate"
ResAssist --> Resolucion : "Assist"
ErrorMgr --> Error : "Manage"
StatsCalc --> Estadisticas : "Calculate"
LegacyParser --> RegLegacy : "Parse"
JobSvc --> Job : "Schedule"

' ===== RELACIONES ENTITY → ENTITY =====
Importacion --> Batch : "has 0..*"
Importacion --> Registro : "has 0..*"
Importacion --> Error : "has 0..*"
Importacion --> Log : "has 0..*"
Importacion --> Reporte : "has 0..*"
Importacion --> EquinoImp : "has 0..*"

Importacion --> Archivo : "has"
Importacion --> Mapeo : "has"
Importacion --> Transform : "has 0..1"
Importacion --> Config : "has"
Importacion --> Progreso : "has"
Importacion --> Estadisticas : "has"

Batch --> Checkpoint : "has 0..1"

Registro --> RegLegacy : "has"
Registro --> RegTrans : "has 0..1"
Registro --> ResultadoVal : "has 0..1"
Registro --> Duplicado : "has 0..1"
Registro --> Resolucion : "has 0..1"
Registro --> EquinoImp : "has 0..1"

Error --> AuditEntry : "has"

Log --> Firma : "signed with"

Reporte --> Firma : "signed with 0..1"

EquinoImp --> Equino : "references"

' ===== RELACIONES CONTROL → ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
FileVal --> HITO : "Validate actors"
DupDet --> UMA05 : "Detect duplicates"
IDAssign --> UMA04 : "Assign IDs"
UMA03Int --> UMA03 : "Regularize"
NotifSvc --> SENASA : "Notify birth"
NotifSvc --> StudBooks : "Notify registration"
NotifSvc --> NOTIFY : "Send notifications"
AuditMgr --> KIZUSHI : "Log audit"
SealMgr --> KIZUSHI : "Seal with PQC"

note right of ImpCoord
  **Control Principal:**
  Coordina todas las operaciones
  de importación masiva
  con información legacy
end note

note right of FileParser
  **Parser Multi-formato:**
  - CSV
  - Excel (.xlsx, .xls)
  - JSON
  - XML
  - Archivos legacy propietarios
end note

note right of DataTransformer
  **Transformación de Datos:**
  - Mapeo configurable
  - Transformación custom
  - Validación masiva
end note

note right of DupDet
  **Detección de Duplicados:**
  - Integración con UMA-05
  - Procesamiento en bulk
  - Fallback a detección local
end note

note right of BatchProc
  **Procesamiento por Lotes:**
  - Divide importación en lotes
  - Procesa lotes en paralelo
  - Checkpointing para recovery
end note

note right of RollbackMgr
  **Rollback Transaccional:**
  - Unit of Work pattern
  - Savepoints de BD
  - Reversión completa
end note

note right of CheckMgr
  **Checkpoint Manager:**
  - Guarda estado de lotes
  - Recovery ante fallos
  - Distributed locks
end note

note right of FallbackMgr
  **Fallback Manager:**
  - Asignación local de IDs
  - Detección local de duplicados
  - Notificación diferida
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 2 | Data Migration Specialist, Administrador |
| **Actores Secundarios Internos** | 8 | KIZUSHI, SHUGO, HITO, NOTIFY, UMA-03, UMA-04, UMA-05, Job Scheduler |
| **Actores Secundarios Externos** | 3 | SENASA, Stud Books, Sistemas Legacy |
| **Boundaries** | 14 | WebForm, API, FileParser, DataTransformer, UMA-05, UMA-04, UMA-03, SENASA, StudBook, SHUGO, KIZUSHI, HITO, NOTIFY, JobScheduler |
| **Controls** | 28 | ImportacionCoordinator, AuthenticationValidator, AuthorizationValidator, FileValidator, MappingConfigurator, DataValidator, DuplicateDetector, IDAssigner, BatchProcessor, ProgressTracker, RollbackManager, ReportGenerator, FallbackManager, NotificationService, AuditTrailManager, PersistenceManager, EventPublisher, SealingManager, CheckpointManager, ScriptValidator, ResolutionAssistant, ErrorManager, StatisticsCalculator, LegacyDataParser, JobSchedulerService, UMA03Integration, UMA04Integration, UMA05Integration |
| **Entities** | 9 | Importacion, ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado |
| **Value Objects** | 14 | ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion, AuditEntry, FirmaHibrida |
| **TOTAL** | **70** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory/Ethics |
|----|----------|------|-----------------|-----------|-----|-------------------|
| **B-001** | WebForm Importación | UI Web | DMS/Admin | HTTPS + WebSocket | < 200ms render | GDPR Art. 25 |
| **B-002** | API Endpoint /v1/importaciones/* | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-003** | File Parser (Multi-formato) | Parser | Sistema | Internal | < 500ms/MB | — |
| **B-004** | Data Transformer (Legacy → HAYATE) | Transformer | Sistema | Internal | < 300ms/1000 | — |
| **B-005** | UMA-05 Interface | Event-driven + REST | Sistema | Kafka + REST | < 1000ms | — |
| **B-006** | UMA-04 Interface | Event-driven + REST | Sistema | Kafka + REST | < 500ms | — |
| **B-007** | UMA-03 Interface | Event-driven + REST | Sistema | Kafka + REST | < 500ms | — |
| **B-008** | SENASA Interface | REST | Sistema | HTTPS + API Key | < 2000ms | SENASA Res. 211/2019 |
| **B-009** | Stud Book Interface | REST | Sistema | HTTPS + API Key | < 2000ms | UELN Standard |
| **B-010** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | — |
| **B-011** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | RFC 3126, RFC 3161 |
| **B-012** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | — |
| **B-013** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | — |
| **B-014** | Job Scheduler Interface | REST | Sistema | HTTPS + JWT | < 200ms | — |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Importación**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para importación masiva de datos legacy |
| **Actor Principal** | Data Migration Specialist |
| **Flujo** | Wizard de configuración + subida de archivo + mapeo de campos + validación + aprobación + monitoreo de progreso |
| **Características** | Validación en tiempo real, preview de mapeo, drag & drop de archivos, progreso visual, logs en tiempo real, resolución asistida de duplicados |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para procesamiento asíncrono) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 |
| **RNFs Relacionados** | RNF-037 a RNF-046 |
| **Ética** | GDPR Art. 25 (protección de datos legacy) |

**Interacciones:**

```
DMS → WebForm: Sube archivo legacy
WebForm → ImportacionCoordinator: Submit importación
ImportacionCoordinator → WebForm: Retorna resultado (200/202/400/409)
WebForm → DMS: Muestra confirmación o error
```

---

#### **B-003: File Parser (Multi-formato)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Parser multi-formato |
| **Responsabilidad** | Parsear archivos legacy en múltiples formatos (CSV, Excel, JSON, XML, propietario) |
| **Actor Principal** | Sistema (ImportacionCoordinator → LegacyDataParser) |
| **Flujo** | Detectar formato → Seleccionar parser → Extraer datos estructurados |
| **Características** | Soporte multi-formato, validación de integridad, detección automática de formato |
| **Protocolo** | Internal |
| **SLA** | < 500ms por MB |
| **Fallback** | Error si formato no soportado |
| **RFs Relacionados** | RF-001 a RF-005, RF-009 |
| **RNFs Relacionados** | RNF-001 |
| **Regulatory** | — |

**Interacciones:**

```
LegacyDataParser → FileParser: parse(archivo)
FileParser → Legacy: Lee archivo
Legacy → FileParser: Retorna datos crudos
FileParser → LegacyDataParser: Retorna datos estructurados
```

---

#### **B-004: Data Transformer (Legacy → HAYATE)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Transformer |
| **Responsabilidad** | Transformar datos legacy al esquema HAYATE aplicando mapeo y reglas de transformación |
| **Actor Principal** | Sistema (ImportacionCoordinator → DataTransformer) |
| **Flujo** | Aplicar mapeo → Aplicar transformación custom (si aplica) → Validar datos transformados |
| **Características** | Mapeo configurable, transformación custom con scripts en sandbox, validación masiva |
| **Protocolo** | Internal |
| **SLA** | < 300ms por 1000 registros |
| **Fallback** | Error si transformación falla |
| **RFs Relacionados** | RF-017, RF-020, RF-024 |
| **RNFs Relacionados** | RNF-005 |
| **Regulatory** | — |

---

#### **B-008: SENASA Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Notificación oficial de importaciones masivas |
| **Actor Principal** | Sistema (NotificationService → SENASA) |
| **Flujo** | Enviar datos de importación → SENASA confirma → Retornar ack |
| **Características** | Notificación automática, circuit breaker, fallback a notificación diferida |
| **Protocolo** | HTTPS + API Key |
| **SLA** | < 2000ms |
| **Fallback** | Job diferido con exponential backoff |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-019 |
| **Regulatory** | SENASA Res. 211/2019 |

---

### 6.3. Boundaries Específicos de UC07

| Boundary | Especificidad UC07 | Descripción |
|----------|-------------------|-------------|
| **File Parser** | Única | Parser multi-formato para datos legacy |
| **Data Transformer** | Única | Transformación de datos legacy al esquema HAYATE |
| **UMA-03 Interface** | Única | Integración con UC de regularización posterior |
| **UMA-04 Interface** | Única | Integración con UC de asignación de IDs |
| **UMA-05 Interface** | Única | Integración con UC de detección de duplicados |
| **Job Scheduler Interface** | Única | Procesamiento asíncrono con jobs en cola |

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory/Ethics |
|----|---------|-----------------|-----|------------------|-------------------|
| **C-001** | ImportacionCoordinator | Coordina todas las operaciones de importación masiva | < 3500ms total | RF-001 a RF-091 | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-029 | — |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-030 | — |
| **C-004** | FileValidator | Valida formato, tamaño e integridad de archivo | < 100ms | RF-006, RF-007, RF-008 | — |
| **C-005** | MappingConfigurator | Configura y valida mapeo de campos | < 100ms | RF-018, RF-019, RF-005 | — |
| **C-006** | DataValidator | Valida datos transformados | < 200ms/1000 | RF-011, RF-012, RF-013 | — |
| **C-007** | DuplicateDetector | Detecta duplicados con UMA-05 | < 100ms/registro | RF-025, RF-026 | — |
| **C-008** | IDAssigner | Asigna identificadores con UMA-04 | < 50ms/registro | RF-032, RF-033 | UELN Standard |
| **C-009** | BatchProcessor | Procesa lotes de registros | Variable | RF-040 | — |
| **C-010** | ProgressTracker | Rastrea progreso de importación | < 50ms | RF-042 | — |
| **C-011** | RollbackManager | Gestiona rollback transaccional | < 5000ms | RF-047, RF-048, RF-049 | — |
| **C-012** | ReportGenerator | Genera reportes estadísticos | < 1000ms | RF-056, RF-057, RF-058, RF-059 | — |
| **C-013** | FallbackManager | Gestiona fallbacks graceful | < 100ms | RF-038, RF-043 | — |
| **C-014** | NotificationService | Gestiona notificaciones a organismos | < 2000ms | RF-039, RF-040, RF-041, RF-042 | SENASA Res. 211/2019 |
| **C-015** | AuditTrailManager | Gestiona audit trail inmutable | < 200ms | RF-067, RF-068, RF-069, RF-070, RF-071, RF-072 | ISO 27001 A.12 |
| **C-016** | PersistenceManager | Persiste datos en BD con ACID | < 80ms/lote | RF-047 | — |
| **C-017** | EventPublisher | Publica eventos de dominio en Kafka | < 20ms | RF-073 a RF-083 | — |
| **C-018** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-075 | RFC 3126, RFC 3161 |
| **C-019** | CheckpointManager | Gestiona checkpoints para recovery | < 100ms | RF-047 a RF-051 | — |
| **C-020** | ScriptValidator | Valida scripts custom en sandbox | < 500ms | RF-020 | — |
| **C-021** | ResolutionAssistant | Asiste en resolución de duplicados | Variable | RF-030 | — |
| **C-022** | ErrorManager | Gestiona errores detectados | < 100ms | RF-015, RF-016 | — |
| **C-023** | StatisticsCalculator | Calcula estadísticas de importación | < 500ms | RF-057, RF-058, RF-059 | — |
| **C-024** | LegacyDataParser | Parsea datos legacy | < 500ms/MB | RF-009 | — |
| **C-025** | JobSchedulerService | Gestiona jobs de reintento | < 100ms | RF-037, RF-038, RF-043 | — |
| **C-026** | UMA03Integration | Integra con UMA-03 para regularización | < 500ms | RF-061, RF-062 | — |
| **C-027** | UMA04Integration | Integra con UMA-04 para asignación de IDs | < 500ms | RF-063, RF-064 | UELN Standard |
| **C-028** | UMA05Integration | Integra con UMA-05 para detección de duplicados | < 1000ms | RF-065, RF-066 | — |

### 7.2. Descripción Detallada de Controls

#### **C-001: ImportacionCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones de importación masiva |
| **Dependencias** | C-002 a C-028, B-001 a B-014 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-016 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-091 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-065 (todos) |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346 |

**Métodos públicos:**

```typescript
class ImportacionCoordinator {
  async iniciarImportacion(datos: IniciarImportacionCommand, actor: ActorContext): Promise<Result<ImportacionResponse, Error>>;
  async pausarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async reanudarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async cancelarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async ejecutarRollback(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async consultarProgreso(importacionId: UUID, actor: ActorContext): Promise<Result<ProgresoResponse, Error>>;
  async consultarLogs(importacionId: UUID, filtros: LogFiltros, actor: ActorContext): Promise<Result<LogResponse, Error>>;
  async consultarReporte(importacionId: UUID, actor: ActorContext): Promise<Result<ReporteResponse, Error>>;
  async exportarReporte(importacionId: UUID, formato: 'JSON' | 'PDF', actor: ActorContext): Promise<Result<ExportedReport, Error>>;
  async consultarAuditTrail(importacionId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>;
  async configurarMapeo(mapeo: ConfigurarMapeoCommand, actor: ActorContext): Promise<Result<MapeoResponse, Error>>;
  async subirArchivo(archivo: File, actor: ActorContext): Promise<Result<ArchivoResponse, Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateFile(archivo: File): Promise<Result<ArchivoImportacion, Error>>;
  private async parseFile(archivo: ArchivoImportacion): Promise<Result<DatosParseados, Error>>;
  private async configureMapping(mapeo: MapeoCampos): Promise<Result<void, Error>>;
  private async transformData(datos: DatosParseados, mapeo: MapeoCampos, transformacion?: TransformacionCustom): Promise<Result<DatosTransformados, Error>>;
  private async validateData(datos: DatosTransformados): Promise<Result<ResultadoValidacion, Error>>;
  private async detectDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>;
  private async resolveDuplicates(duplicados: DuplicadoDetectado[]): Promise<Result<ResolucionDuplicado[], Error>>;
  private async assignIDs(datos: DatosTransformados): Promise<Result<EquinoImportado[], Error>>;
  private async processBatches(datos: DatosTransformados): Promise<Result<void, Error>>;
  private async persistData(datos: DatosTransformados): Promise<Result<void, Error>>;
  private async registerGenealogy(datos: DatosTransformados): Promise<Result<void, Error>>;
  private async regularizeEquinos(equinos: EquinoImportado[]): Promise<Result<void, Error>>;
  private async publishEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async notifyStakeholders(importacion: Importacion): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateFile() → FileValidator
4. parseFile() → LegacyDataParser + FileParser
5. configureMapping() → MappingConfigurator
6. transformData() → DataTransformer
7. validateData() → DataValidator
8. detectDuplicates() → DuplicateDetector + UMA-05
9. resolveDuplicates() → ResolutionAssistant
10. assignIDs() → IDAssigner + UMA-04
11. processBatches() → BatchProcessor
12. persistData() → PersistenceManager (ACID transaction)
13. registerGenealogy() → UMA-11 Integration
14. regularizeEquinos() → UMA-03 Integration
15. publishEvents() → EventPublisher (Kafka)
16. sealEvents() → SealingManager (KIZUSHI)
17. notifyStakeholders() → NotificationService + NOTIFY + SENASA + Stud Books
```

---

#### **C-007: DuplicateDetector**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Detector Control |
| **Responsabilidad** | Detectar duplicados en bulk usando integración con UMA-05 |
| **Dependencias** | UMA-05 Interface, FallbackManager |
| **Patrón** | Detector + Circuit Breaker + Fallback |
| **RFs Relacionados** | RF-025, RF-026, RF-027, RF-028, RF-029, RF-030, RF-031 |
| **RNFs Relacionados** | RNF-008, RNF-018 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class DuplicateDetector {
  async detectDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>;
  async detectDuplicatesBulk(datos: DatosTransformados[]): Promise<Result<DuplicadoDetectado[][], Error>>;
  async checkExactDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>;
  async checkProbableDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>;
  async pauseIfHighDuplicateRate(duplicados: DuplicadoDetectado[], total: number): Promise<Result<boolean, Error>>;
  
  private async callUMA05API(datos: DatosTransformados): Promise<Result<DuplicateDetectionResponse, Error>>;
  private async handleFallback(datos: DatosTransformados, error: Error): Promise<Result<DuplicadoDetectado[], Error>>;
}
```

---

#### **C-008: IDAssigner**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Assigner Control |
| **Responsabilidad** | Asignar identificadores únicos (UELN, DID, código de caso) en bulk usando UMA-04 |
| **Dependencias** | UMA-04 Interface, FallbackManager |
| **Patrón** | Assigner + Circuit Breaker + Fallback |
| **RFs Relacionados** | RF-032, RF-033, RF-034, RF-035, RF-036, RF-037, RF-038 |
| **RNFs Relacionados** | RNF-010, RNF-017 |
| **Regulatory** | UELN Standard |

**Métodos públicos:**

```typescript
class IDAssigner {
  async assignIDs(datos: DatosTransformados): Promise<Result<EquinoImportado, Error>>;
  async assignIDsBulk(datos: DatosTransformados[]): Promise<Result<EquinoImportado[], Error>>;
  async assignUELN(datos: DatosTransformados): Promise<Result<UELN, Error>>;
  async assignDID(datos: DatosTransformados): Promise<Result<DID, Error>>;
  async assignCodigoCaso(datos: DatosTransformados): Promise<Result<CodigoCaso, Error>>;
  async checkIDUniqueness(ids: string[]): Promise<Result<boolean, Error>>;
  
  private async callUMA04API(datos: DatosTransformados): Promise<Result<IDAssignmentResponse, Error>>;
  private async handleFallback(datos: DatosTransformados, error: Error): Promise<Result<EquinoImportado, Error>>;
}
```

---

#### **C-009: BatchProcessor**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Processor Control |
| **Responsabilidad** | Procesar lotes de registros de forma asíncrona |
| **Dependencias** | JobSchedulerService, CheckpointManager, PersistenceManager |
| **Patrón** | Processor + Async + Checkpoint |
| **RFs Relacionados** | RF-039, RF-040, RF-041, RF-042, RF-043, RF-044, RF-045, RF-046 |
| **RNFs Relacionados** | RNF-001, RNF-019 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class BatchProcessor {
  async processBatches(datos: DatosTransformados[]): Promise<Result<void, Error>>;
  async processBatch(batch: ImportacionBatch): Promise<Result<void, Error>>;
  async pauseBatch(batchId: UUID): Promise<Result<void, Error>>;
  async resumeBatch(batchId: UUID): Promise<Result<void, Error>>;
  async cancelBatch(batchId: UUID): Promise<Result<void, Error>>;
  async saveCheckpoint(batch: ImportacionBatch): Promise<Result<void, Error>>;
  async restoreCheckpoint(batchId: UUID): Promise<Result<ImportacionBatch, Error>>;
  
  private async splitIntoBatches(datos: DatosTransformados[], batchSize: number): Promise<Result<ImportacionBatch[], Error>>;
  private async processBatchParallel(batches: ImportacionBatch[]): Promise<Result<void, Error>>;
}
```

---

#### **C-011: RollbackManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar rollback transaccional completo en caso de errores críticos |
| **Dependencias** | PersistenceManager, AuditTrailManager, CheckpointManager |
| **Patrón** | Manager + Unit of Work + Savepoints |
| **RFs Relacionados** | RF-047, RF-048, RF-049, RF-050, RF-051 |
| **RNFs Relacionados** | RNF-014 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class RollbackManager {
  async executeRollback(importacionId: UUID): Promise<Result<void, Error>>;
  async executeSelectiveRollback(importacionId: UUID, batches: UUID[]): Promise<Result<void, Error>>;
  async createSavepoint(transaction: Transaction): Promise<Result<Savepoint, Error>>;
  async restoreSavepoint(savepoint: Savepoint): Promise<Result<void, Error>>;
  async logRollback(importacionId: UUID, reason: string): Promise<Result<void, Error>>;
  
  private async rollbackEquinosImportados(importacionId: UUID, tx: Transaction): Promise<Result<void, Error>>;
  private async rollbackRegistros(importacionId: UUID, tx: Transaction): Promise<Result<void, Error>>;
  private async rollbackBatches(importacionId: UUID, tx: Transaction): Promise<Result<void, Error>>;
  private async rollbackImportacion(importacionId: UUID, tx: Transaction): Promise<Result<void, Error>>;
}
```

---

#### **C-013: FallbackManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar fallbacks graceful ante fallos de servicios externos |
| **Dependencias** | JobSchedulerService, DuplicateDetector, IDAssigner, NotificationService |
| **Patrón** | Manager + Circuit Breaker + Retry |
| **RFs Relacionados** | RF-038, RF-043 |
| **RNFs Relacionados** | RNF-017, RNF-018, RNF-019 |

**Métodos públicos:**

```typescript
class FallbackManager {
  async handleDuplicateDetectionFallback(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>;
  async handleIDAssignmentFallback(datos: DatosTransformados): Promise<Result<EquinoImportado, Error>>;
  async handleSENASAFallback(importacion: Importacion): Promise<Result<void, Error>>;
  async handleStudBookFallback(importacion: Importacion): Promise<Result<void, Error>>;
  async scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>;
  
  private async notifyFallbackActivation(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
  private async logFallbackInAuditTrail(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
}
```

---

#### **C-019: CheckpointManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar checkpoints para recovery ante fallos |
| **Dependencias** | PersistenceManager, Redis |
| **Patrón** | Manager + Checkpointing |
| **RFs Relacionados** | RF-047 a RF-051 |
| **RNFs Relacionados** | RNF-014 |

**Métodos públicos:**

```typescript
class CheckpointManager {
  async saveCheckpoint(batch: ImportacionBatch): Promise<Result<void, Error>>;
  async restoreCheckpoint(batchId: UUID): Promise<Result<ImportacionBatch, Error>>;
  async deleteCheckpoint(batchId: UUID): Promise<Result<void, Error>>;
  async listCheckpoints(importacionId: UUID): Promise<Result<CheckpointImportacion[], Error>>;
  
  private async serializeCheckpoint(batch: ImportacionBatch): Promise<Result<JSONB, Error>>;
  private async deserializeCheckpoint(data: JSONB): Promise<Result<CheckpointImportacion, Error>>;
}
```

---

#### **C-020: ScriptValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar scripts custom de transformación en sandbox seguro |
| **Dependencias** | TransformacionCustom Entity |
| **Patrón** | Validator + Sandbox |
| **RFs Relacionados** | RF-020 |
| **RNFs Relacionados** | RNF-036 |
| **Ética** | Seguridad de scripts custom |

**Métodos públicos:**

```typescript
class ScriptValidator {
  async validateScript(script: string, language: string): Promise<Result<void, Error>>;
  async executeScript(script: string, language: string, data: JSONB): Promise<Result<JSONB, Error>>;
  async checkScriptSecurity(script: string): Promise<Result<void, Error>>;
  
  private async createSandbox(): Promise<Result<Sandbox, Error>>;
  private async destroySandbox(sandbox: Sandbox): Promise<Result<void, Error>>;
}
```

---

#### **C-021: ResolutionAssistant**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Assistant Control |
| **Responsabilidad** | Asistir en resolución de duplicados detectados |
| **Dependencias** | DuplicateDetector, DuplicadoDetectado VO |
| **Patrón** | Assistant + Suggestion |
| **RFs Relacionados** | RF-030 |
| **RNFs Relacionados** | RNF-019 |

**Métodos públicos:**

```typescript
class ResolutionAssistant {
  async suggestResolutions(duplicados: DuplicadoDetectado[]): Promise<Result<SugerenciaResolucion[], Error>>;
  async applyResolution(duplicado: DuplicadoDetectado, resolucion: ResolucionDuplicado): Promise<Result<void, Error>>;
  async validateResolution(resolucion: ResolucionDuplicado): Promise<Result<boolean, Error>>;
  
  private async generateSuggestions(duplicado: DuplicadoDetectado): Promise<Result<SugerenciaResolucion[], Error>>;
  private async scoreSuggestions(suggestions: SugerenciaResolucion[]): Promise<Result<SugerenciaResolucion[], Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory/Ethics |
|----|--------|------|----------------|------------------|-------------------|
| **E-001** | Importacion | Aggregate Root | ✅ Sí | RF-001 a RF-091 | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **E-002** | ImportacionBatch | Entity | ❌ No | RF-039 a RF-046 | — |
| **E-003** | ImportacionRegistro | Entity | ❌ No | RF-009 a RF-031 | — |
| **E-004** | ImportacionError | Entity | ❌ No | RF-015, RF-016, RF-052 a RF-055 | — |
| **E-005** | ImportacionLog | Entity | ❌ No | RF-052 a RF-055, RF-067 a RF-072 | ISO 27001 A.12 |
| **E-006** | ImportacionReporte | Entity | ❌ No | RF-056 a RF-060 | RFC 3126, RFC 3161 |
| **E-007** | MapeoCampos | Entity | ❌ No | RF-018, RF-019 | — |
| **E-008** | TransformacionCustom | Entity | ❌ No | RF-020 | — |
| **E-009** | EquinoImportado | Entity | ❌ No | RF-032 a RF-038, RF-061 a RF-066 | UELN Standard |

### 8.2. Descripción Detallada de Entities

#### **E-001: Importacion (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones de importación masiva |
| **Invariantes** | INV-UC07-001 a INV-UC07-020 |
| **Relaciones** | 0..* ImportacionBatch, 0..* ImportacionRegistro, 0..* ImportacionError, 0..* ImportacionLog, 0..* ImportacionReporte, 0..* EquinoImportado, 1 MapeoCampos, 0..1 TransformacionCustom |
| **RFs Relacionados** | RF-001 a RF-091 |
| **RNFs Relacionados** | RNF-001 a RNF-065 |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, Ley 14.346 |

**Métodos públicos:**

```typescript
class Importacion extends AggregateRoot<ImportacionProps> {
  static load(id: UUID, repo: ImportacionRepository): Promise<Result<Importacion, Error>>;
  iniciarImportacion(): Result<void, Error>;
  procesarLote(batch: ImportacionBatch): Result<void, Error>;
  pausarImportacion(): Result<void, Error>;
  reanudarImportacion(): Result<void, Error>;
  cancelarImportacion(): Result<void, Error>;
  ejecutarRollback(): Result<void, Error>;
  generarReporte(): Result<ImportacionReporte, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-002: ImportacionBatch**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un lote de procesamiento dentro de una importación masiva |
| **Invariantes** | INV-BATCH-001 a INV-BATCH-004 |
| **Relaciones** | Pertenece a 1 Importacion; contiene 0..* ImportacionRegistro, 0..* ImportacionError; tiene 0..1 CheckpointImportacion |
| **RFs Relacionados** | RF-039 a RF-046 |
| **RNFs Relacionados** | RNF-001, RNF-014 |

**Métodos públicos:**

```typescript
class ImportacionBatch extends Entity<BatchProps> {
  static crear(importacionId: UUID, numeroLote: number, tamaño: number): Result<ImportacionBatch, Error>;
  iniciarProcesamiento(): Result<void, Error>;
  completarProcesamiento(): Result<void, Error>;
  fallarProcesamiento(error: string): Result<void, Error>;
  guardarCheckpoint(checkpoint: CheckpointImportacion): Result<void, Error>;
}
```

---

#### **E-003: ImportacionRegistro**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un registro individual procesado dentro de una importación |
| **Invariantes** | INV-REG-001 a INV-REG-006 |
| **Relaciones** | Pertenece a 1 Importacion, 1 ImportacionBatch; tiene 1 RegistroLegacy, 0..1 RegistroTransformado, 0..1 ResultadoValidacion, 0..1 DuplicadoDetectado, 0..1 ResolucionDuplicado, 0..1 EquinoImportado |
| **RFs Relacionados** | RF-009 a RF-031 |
| **RNFs Relacionados** | RNF-005, RNF-008, RNF-010 |

**Métodos públicos:**

```typescript
class ImportacionRegistro extends Entity<RegistroProps> {
  static crear(importacionId: UUID, batchId: UUID, numero: number, datos: RegistroLegacy): Result<ImportacionRegistro, Error>;
  transformarDatos(datos: RegistroTransformado): Result<void, Error>;
  validarDatos(resultado: ResultadoValidacion): Result<void, Error>;
  marcarDuplicado(duplicado: DuplicadoDetectado): Result<void, Error>;
  resolverDuplicado(resolucion: ResolucionDuplicado): Result<void, Error>;
  completarImportacion(equinoId: UUID): Result<void, Error>;
  marcarError(error: string): Result<void, Error>;
}
```

---

#### **E-004: ImportacionError**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un error detectado durante la importación |
| **Invariantes** | INV-ERR-001 a INV-ERR-003 |
| **Relaciones** | Pertenece a 1 Importacion; 0..1 ImportacionRegistro, 0..1 ImportacionBatch; tiene 1 AuditEntry |
| **RFs Relacionados** | RF-015, RF-016, RF-052 a RF-055 |
| **RNFs Relacionados** | RNF-019, RNF-062 |

**Métodos públicos:**

```typescript
class ImportacionError extends Entity<ErrorProps> {
  static crear(importacionId: UUID, tipo: TipoError, prioridad: PrioridadError, mensaje: string): Result<ImportacionError, Error>;
  resolver(): Result<void, Error>;
  escalar(): Result<void, Error>;
  ignorar(justificacion: string): Result<void, Error>;
  esCritico(): boolean;
}
```

---

#### **E-005: ImportacionLog**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity (Append-Only) |
| **Responsabilidad** | Representar una entrada de audit trail inmutable para la importación |
| **Invariantes** | INV-LOG-001 a INV-LOG-003 |
| **Relaciones** | Pertenece a 1 Importacion; tiene 1 FirmaHibrida |
| **RFs Relacionados** | RF-052 a RF-055, RF-067 a RF-072 |
| **RNFs Relacionados** | RNF-041, RNF-062 |
| **Regulatory** | ISO 27001 A.12, SOC 2 |

**Métodos públicos:**

```typescript
class ImportacionLog extends Entity<LogProps> {
  static crear(importacionId: UUID, actorDID: DID, accion: string, recurso: string): Result<ImportacionLog, Error>;
  sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>;
}
```

---

#### **E-006: ImportacionReporte**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un reporte estadístico generado al finalizar la importación |
| **Invariantes** | INV-REP-001 a INV-REP-003 |
| **Relaciones** | Pertenece a 1 Importacion; tiene 0..1 FirmaHibrida |
| **RFs Relacionados** | RF-056 a RF-060 |
| **RNFs Relacionados** | RNF-001, RNF-062, RNF-063 |
| **Regulatory** | RFC 3126, RFC 3161 |

**Métodos públicos:**

```typescript
class ImportacionReporte extends Entity<ReporteProps> {
  static crear(importacionId: UUID, tipo: string, contenido: JSONB): Result<ImportacionReporte, Error>;
  sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>;
  exportar(formato: 'JSON' | 'PDF'): Result<ExportedReport, Error>;
}
```

---

#### **E-007: MapeoCampos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una configuración de mapeo de campos desde el formato legacy al esquema HAYATE |
| **Invariantes** | INV-MAP-001 a INV-MAP-003 |
| **Relaciones** | Usado por 0..* Importacion |
| **RFs Relacionados** | RF-018, RF-019 |
| **RNFs Relacionados** | RNF-031 |

**Métodos públicos:**

```typescript
class MapeoCampos extends Entity<MapeoProps> {
  static crear(nombre: string, formato: FormatoArchivoEnum, mapeos: JSONB): Result<MapeoCampos, Error>;
  validar(): Result<void, Error>;
  activar(): Result<void, Error>;
  desactivar(): Result<void, Error>;
  esValido(): boolean;
}
```

---

#### **E-008: TransformacionCustom**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un script custom de transformación ejecutado en sandbox seguro |
| **Invariantes** | INV-TRANS-001 a INV-TRANS-004 |
| **Relaciones** | Usado por 0..* Importacion |
| **RFs Relacionados** | RF-020 |
| **RNFs Relacionados** | RNF-036 |
| **Ética** | Seguridad de scripts custom |

**Métodos públicos:**

```typescript
class TransformacionCustom extends Entity<TransformProps> {
  static crear(nombre: string, script: string, lenguaje: string): Result<TransformacionCustom, Error>;
  validarEnSandbox(): Result<void, Error>;
  ejecutar(datos: JSONB): Result<JSONB, Error>;
  esValido(): boolean;
}
```

---

#### **E-009: EquinoImportado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un equino creado desde datos legacy |
| **Invariantes** | INV-EQIMP-001 a INV-EQIMP-003 |
| **Relaciones** | Pertenece a 1 Importacion, 1 ImportacionRegistro; referencia 1 Equino |
| **RFs Relacionados** | RF-032 a RF-038, RF-061 a RF-066 |
| **RNFs Relacionados** | RNF-008, RNF-010 |
| **Regulatory** | UELN Standard |

**Métodos públicos:**

```typescript
class EquinoImportado extends Entity<EquinoImpProps> {
  static crear(importacionId: UUID, registroId: UUID, equinoId: UUID): Result<EquinoImportado, Error>;
  asignarIdentificadores(ids: JSONB): Result<void, Error>;
  marcarParaRegularizacion(): Result<void, Error>;
  completarRegularizacion(): Result<void, Error>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory/Ethics |
|----|-------|------|------------|------------|-------------------|
| **A-001** | Data Migration Specialist | Primario (Humano) | Baja (por migración) | 🔴 Crítica | — |
| **A-002** | Administrador | Primario (Humano) | Media (monitoreo) | 🟠 Alta | — |
| **A-003** | KIZUSHI | Secundario (Sistema) | Alta (por importación) | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-004** | SHUGO IAM | Secundario (Sistema) | Alta (por request) | 🔴 Crítica | — |
| **A-005** | HITO | Secundario (Sistema) | Media (por validación) | 🟠 Alta | — |
| **A-006** | NOTIFY | Secundario (Sistema) | Media (por importación) | 🟠 Alta | — |
| **A-007** | UMA-03 | Secundario (Sistema) | Media (por importación) | 🟠 Alta | — |
| **A-008** | UMA-04 | Secundario (Sistema) | Alta (por importación) | 🔴 Crítica | UELN Standard |
| **A-009** | UMA-05 | Secundario (Sistema) | Alta (por importación) | 🔴 Crítica | — |
| **A-010** | Job Scheduler | Secundario (Sistema) | Alta (procesamiento async) | 🔴 Crítica | — |
| **A-011** | SENASA | Secundario Externo | Media (por importación) | 🔴 Crítica | SENASA Res. 211/2019 |
| **A-012** | Stud Books | Secundario Externo | Media (por importación) | 🔴 Crítica | UELN Standard |
| **A-013** | Sistemas Legacy | Secundario Externo | Baja (fuente de datos) | 🟠 Alta | — |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC07 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | DMS → WebFormImportacion |
| **R2** | Boundary → Control | ✅ Cumplida | WebFormImportacion → ImportacionCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | ImportacionCoordinator → Importacion |
| **R4** | Control → Control | ✅ Cumplida | ImportacionCoordinator → FileValidator |
| **R5** | Entity → Entity | ✅ Cumplida | Importacion → ImportacionBatch |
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

title Validación de Reglas BCE — UC07 (疾風)

rectangle "✅ Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(DMS → WebFormImportacion)" as R1
    rectangle "R2: Boundary → Control\n(WebFormImportacion → ImportacionCoordinator)" as R2
    rectangle "R3: Control → Entity\n(ImportacionCoordinator → Importacion)" as R3
    rectangle "R4: Control → Control\n(ImportacionCoordinator → FileValidator)" as R4
    rectangle "R5: Entity → Entity\n(Importacion → ImportacionBatch)" as R5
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
| **WebForm (B-001)** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 | 30.8% |
| **API Endpoint (B-002)** | RF-001 a RF-091 | 100% |
| **File Parser (B-003)** | RF-001 a RF-005, RF-009 | 6.6% |
| **Data Transformer (B-004)** | RF-017, RF-020, RF-024 | 3.3% |
| **UMA-05 Interface (B-005)** | RF-025, RF-026 | 2.2% |
| **UMA-04 Interface (B-006)** | RF-032 a RF-038 | 7.7% |
| **UMA-03 Interface (B-007)** | RF-061, RF-062 | 2.2% |
| **SENASA Interface (B-008)** | RF-039 | 1.1% |
| **Stud Book Interface (B-009)** | RF-040 | 1.1% |
| **ImportacionCoordinator (C-001)** | RF-001 a RF-091 | 100% |
| **AuthenticationValidator (C-002)** | RF-029 | 1.1% |
| **AuthorizationValidator (C-003)** | RF-030 | 1.1% |
| **FileValidator (C-004)** | RF-006, RF-007, RF-008 | 3.3% |
| **MappingConfigurator (C-005)** | RF-018, RF-019, RF-005 | 3.3% |
| **DataValidator (C-006)** | RF-011, RF-012, RF-013 | 3.3% |
| **DuplicateDetector (C-007)** | RF-025 a RF-031 | 7.7% |
| **IDAssigner (C-008)** | RF-032 a RF-038 | 7.7% |
| **BatchProcessor (C-009)** | RF-039 a RF-046 | 8.8% |
| **ProgressTracker (C-010)** | RF-042, RF-043 | 2.2% |
| **RollbackManager (C-011)** | RF-047 a RF-051 | 5.5% |
| **ReportGenerator (C-012)** | RF-056 a RF-060 | 5.5% |
| **FallbackManager (C-013)** | RF-038, RF-043 | 2.2% |
| **NotificationService (C-014)** | RF-039 a RF-042 | 4.4% |
| **AuditTrailManager (C-015)** | RF-067 a RF-072 | 6.6% |
| **PersistenceManager (C-016)** | RF-047 | 1.1% |
| **EventPublisher (C-017)** | RF-073 a RF-083 | 12.1% |
| **SealingManager (C-018)** | RF-075 | 1.1% |
| **CheckpointManager (C-019)** | RF-047 a RF-051 | 5.5% |
| **ScriptValidator (C-020)** | RF-020 | 1.1% |
| **ResolutionAssistant (C-021)** | RF-030 | 1.1% |
| **ErrorManager (C-022)** | RF-015, RF-016 | 2.2% |
| **StatisticsCalculator (C-023)** | RF-057, RF-058, RF-059 | 3.3% |
| **LegacyDataParser (C-024)** | RF-009 | 1.1% |
| **JobSchedulerService (C-025)** | RF-037, RF-038, RF-043 | 3.3% |
| **UMA03Integration (C-026)** | RF-061, RF-062 | 2.2% |
| **UMA04Integration (C-027)** | RF-063, RF-064 | 2.2% |
| **UMA05Integration (C-028)** | RF-065, RF-066 | 2.2% |
| **Importacion (E-001)** | RF-001 a RF-091 | 100% |
| **ImportacionBatch (E-002)** | RF-039 a RF-046 | 8.8% |
| **ImportacionRegistro (E-003)** | RF-009 a RF-031 | 25.3% |
| **ImportacionError (E-004)** | RF-015, RF-016, RF-052 a RF-055 | 6.6% |
| **ImportacionLog (E-005)** | RF-052 a RF-055, RF-067 a RF-072 | 13.2% |
| **ImportacionReporte (E-006)** | RF-056 a RF-060 | 5.5% |
| **MapeoCampos (E-007)** | RF-018, RF-019 | 2.2% |
| **TransformacionCustom (E-008)** | RF-020 | 1.1% |
| **EquinoImportado (E-009)** | RF-032 a RF-038, RF-061 a RF-066 | 14.3% |

### 11.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-036 | 100% |
| **Usabilidad** | RNF-037 a RNF-046 | 100% |
| **Mantenibilidad** | RNF-047 a RNF-054 | 100% |
| **Compliance** | RNF-055 a RNF-065 | 100% |
| **TOTAL** | **65 RNFs** | **100%** |

### 11.3. Cobertura de Requisitos de Ética en IA

| Categoría RE | REs Cubiertos | % Cobertura |
|--------------|---------------|-------------|
| **Privacy (Legacy Data)** | RE-004 | 5% |
| **Consent** | RE-016 | 5% |
| **Transparency** | RE-001 | 5% |
| **Accountability** | RE-003 | 5% |
| **Data Minimization** | RE-004 | 5% |
| **Purpose Limitation** | RE-004 | 5% |
| **TOTAL** | **6 REs aplicables** | **100%** |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory/Ethics |
|--------------------------------|----------------|------|-------------------|
| **Subir archivo legacy** | WebForm, API, FileValidator, LegacyDataParser | Boundary + Control | — |
| **Validar autenticación** | AuthenticationValidator | Control | — |
| **Validar permisos** | AuthorizationValidator | Control | — |
| **Validar formato y tamaño** | FileValidator | Control | — |
| **Calcular checksum** | FileValidator | Control | — |
| **Parsear archivo** | LegacyDataParser, FileParser | Control + Boundary | — |
| **Configurar mapeo** | MappingConfigurator | Control | — |
| **Validar mapeo** | MappingConfigurator | Control | — |
| **Transformar datos legacy** | DataTransformer | Control | — |
| **Validar datos transformados** | DataValidator | Control | — |
| **Detectar duplicados** | DuplicateDetector, UMA05Integration | Control | — |
| **Resolver duplicados** | ResolutionAssistant | Control | — |
| **Asignar IDs** | IDAssigner, UMA04Integration | Control | UELN Standard |
| **Procesar asíncronamente** | BatchProcessor, JobSchedulerService | Control | — |
| **Mostrar progreso** | ProgressTracker | Control | — |
| **Persistir en BD** | PersistenceManager | Control | — |
| **Registrar genealogía** | UMA03Integration | Control | — |
| **Marcar para regularización** | UMA03Integration | Control | — |
| **Emitir eventos** | EventPublisher | Control | — |
| **Sellar con PQC + LTV** | SealingManager | Control | RFC 3126, RFC 3161 |
| **Notificar a SENASA** | NotificationService | Control | SENASA Res. 211/2019 |
| **Notificar a stud books** | NotificationService | Control | UELN Standard |
| **Notificar a stakeholders** | NotificationService, NOTIFY | Control | — |
| **Generar logs detallados** | AuditTrailManager | Control | ISO 27001 A.12 |
| **Generar reporte estadístico** | ReportGenerator, StatisticsCalculator | Control | — |
| **Ejecutar rollback** | RollbackManager | Control | — |
| **Guardar checkpoint** | CheckpointManager | Control | — |
| **Validar script custom** | ScriptValidator | Control | — |
| **Ejecutar script custom** | DataTransformer | Control | — |
| **Asistir en resolución** | ResolutionAssistant | Control | — |
| **Gestionar errores** | ErrorManager | Control | — |
| **Calcular estadísticas** | StatisticsCalculator | Control | — |
| **Programar job de reintento** | JobSchedulerService | Control | — |
| **Fallback a asignación local** | FallbackManager | Control | — |
| **Fallback a detección local** | FallbackManager | Control | — |
| **Fallback a notificación diferida** | FallbackManager | Control | — |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 14 | 20.0% |
| **Control** | 50 | 71.4% |
| **Entity** | 6 | 8.6% |
| **TOTAL** | **70** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 12 | 17.1% |
| **Registro** | 8 | 11.4% |
| **Transformación** | 6 | 8.6% |
| **Detección** | 5 | 7.1% |
| **Asignación** | 4 | 5.7% |
| **Procesamiento** | 5 | 7.1% |
| **Persistencia** | 4 | 5.7% |
| **Eventos** | 3 | 4.3% |
| **Notificación** | 5 | 7.1% |
| **Fallback** | 3 | 4.3% |
| **Seguridad/Privacidad** | 6 | 8.6% |
| **Otras** | 9 | 12.9% |
| **TOTAL** | **70** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | WebForm, API |
| **ValidatingAuth** | AuthenticationValidator, SHUGO Interface |
| **ValidatingPerms** | AuthorizationValidator, SHUGO Interface |
| **ValidatingFile** | FileValidator |
| **ParsingFile** | LegacyDataParser, FileParser |
| **ConfiguringMapping** | MappingConfigurator |
| **TransformingData** | DataTransformer |
| **ValidatingData** | DataValidator |
| **DetectingDuplicates** | DuplicateDetector, UMA05Integration, UMA-05 Interface |
| **ResolvingDuplicates** | ResolutionAssistant |
| **Paused** | ProgressTracker, NotificationService |
| **AssigningIDs** | IDAssigner, UMA04Integration, UMA-04 Interface |
| **HandlingFallbackAssignment** | FallbackManager |
| **ProcessingAsync** | BatchProcessor, JobSchedulerService |
| **PersistingBatch** | PersistenceManager, PostgreSQL |
| **RegisteringGenealogy** | UMA03Integration, UMA-03 Interface |
| **RegularizingEquinos** | UMA03Integration, UMA-03 Interface |
| **EmittingEvents** | EventPublisher, Kafka |
| **SealingEvents** | SealingManager, KIZUSHI Interface |
| **NotifyingStakeholders** | NotificationService, NOTIFY Interface |
| **NotifyingSENASA** | NotificationService, SENASA Interface |
| **HandlingFallbackNotification** | FallbackManager, JobSchedulerService |
| **NotifyingStudBooks** | NotificationService, StudBook Interface |
| **GeneratingReport** | ReportGenerator, StatisticsCalculator |
| **Completed** | API, NOTIFY Interface, KIZUSHI Interface |
| **Failed** | API, KIZUSHI Interface, ErrorManager |
| **Cancelled** | API, KIZUSHI Interface |
| **EventPending** | EventPublisher, KIZUSHI Interface |
| **DLQ** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 28 (proceso) + 7 (importación) + 4 (batch) + 7 (registro) + 5 (job) + 5 (error) = 56 |
| **Estados cubiertos por componentes** | 56 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 5 (ParsingFile, AssigningIDs, NotifyingSENASA, NotifyingStudBooks, SealingEvents) |
| **Estados éticos** | 2 (TransformingData, DetectingDuplicates) |
| **Estados de fallback** | 3 (HandlingFallbackAssignment, HandlingFallbackNotification, HandlingFallbackCertificate) |
| **Estados de integración** | 4 (DetectingDuplicates, RegisteringGenealogy, RegularizingEquinos, DetectingDuplicates) |
| **Estados con múltiples componentes** | 25 |
| **Estados con un solo componente** | 3 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Importación Completa de Datos Legacy

```
DMS → WebForm: MSG-001: solicitarImportacion(archivo, mapeo, configuracion)\n{< 100ms}
activate WebForm
WebForm → API: MSG-002: POST /v1/importaciones/iniciar\n{body: IniciarImportacionCommand}\n{< 500ms}
activate API
API → ImpCoord: MSG-003: iniciarImportacion(command, actor)\n{< 3500ms total}
activate ImpCoord

== Autenticación y Autorización ==
ImpCoord → AuthVal: MSG-004: validateToken(token)\n{SLA: <50ms}
activate AuthVal
AuthVal → SHUGO: MSG-005: introspectToken(token)\n{OIDC}
activate SHUGO
SHUGO --> AuthVal: MSG-006: return Claims\n{sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> ImpCoord: MSG-007: return Result<Claims>\n{[token válido]}
deactivate AuthVal

ImpCoord → AuthzVal: MSG-008: checkPermission(claims, "uma:importacion:execute")\n{SLA: <50ms}
activate AuthzVal
AuthzVal → SHUGO: MSG-009: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal: MSG-010: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> ImpCoord: MSG-011: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Archivo ==
ImpCoord → FileVal: MSG-012: validateFile(archivo)\n{SLA: <100ms}
activate FileVal
FileVal → FileVal: MSG-013: validateFormato()\n{Self message}
FileVal → FileVal: MSG-014: validateTamaño()\n{Self message}
FileVal → FileVal: MSG-015: calcularChecksum()\n{Self message, SHA-256}
FileVal --> ImpCoord: MSG-016: return Result<ArchivoImportacion>\n{[archivo válido]}
deactivate FileVal

== Parseo de Archivo ==
ImpCoord → LegacyParser: MSG-017: parseFile(archivo)\n{SLA: <500ms/MB}
activate LegacyParser
LegacyParser → FileParser: MSG-018: parse(archivo)\n{Internal}
activate FileParser
FileParser → Legacy: MSG-019: read(archivo)\n{File I/O}
activate Legacy
Legacy --> FileParser: MSG-020: return datos crudos
deactivate Legacy
FileParser --> LegacyParser: MSG-021: return datos estructurados
deactivate FileParser
LegacyParser --> ImpCoord: MSG-022: return Result<DatosParseados>\n{[datos parseados]}
deactivate LegacyParser

== Configuración de Mapeo ==
ImpCoord → MapConfig: MSG-023: configureMapping(mapeo)\n{SLA: <100ms}
activate MapConfig
MapConfig → MapConfig: MSG-024: validateMapping()\n{Self message}
MapConfig --> ImpCoord: MSG-025: return Result<void>\n{[mapeo configurado]}
deactivate MapConfig

== Transformación de Datos ==
ImpCoord → DataTransformer: MSG-026: transformData(datos, mapeo, transformacion)\n{SLA: <300ms/1000}
activate DataTransformer

par Transformación en Paralelo
    DataTransformer → DataTransformer: MSG-027: applyBaseTransformation()\n{Self message}
else
    DataTransformer → ScriptVal: MSG-028: validateScript(transformacion)\n{SLA: <500ms}
    activate ScriptVal
    ScriptVal → Transform: MSG-029: validarEnSandbox()\n{Entity}
    activate Transform
    Transform --> ScriptVal: MSG-030: return Result<void>\n{[script válido]}
    deactivate Transform
    ScriptVal --> DataTransformer: MSG-031: return Result<void>\n{[script validado]}
    deactivate ScriptVal
    
    DataTransformer → DataTransformer: MSG-032: applyCustomTransformation()\n{Self message}
end

DataTransformer --> ImpCoord: MSG-033: return Result<DatosTransformados>\n{[datos transformados]}
deactivate DataTransformer

== Validación de Datos ==
ImpCoord → DataVal: MSG-034: validateData(datos)\n{SLA: <200ms/1000}
activate DataVal
DataVal → DataVal: MSG-035: validateEstructura()\n{Self message}
DataVal → DataVal: MSG-036: validateTipos()\n{Self message}
DataVal → DataVal: MSG-037: validateRangos()\n{Self message}
DataVal → DataVal: MSG-038: validateUnicidad()\n{Self message}
DataVal --> ImpCoord: MSG-039: return Result<ResultadoValidacion>\n{[datos válidos]}
deactivate DataVal

== Detección de Duplicados ==
ImpCoord → DupDet: MSG-040: detectDuplicates(datos)\n{SLA: <100ms/registro}
activate DupDet
DupDet → UMA05Int: MSG-041: detectarDuplicados(datos)\n{SLA: <1000ms}
activate UMA05Int
UMA05Int → UMA05: MSG-042: detectarDuplicados(datos)\n{Event-driven}
activate UMA05
UMA05 --> UMA05Int: MSG-043: return Result<void>\n{[duplicados detectados]}
deactivate UMA05
UMA05Int --> DupDet: MSG-044: return Result<DuplicadoDetectado[]>\n{[duplicados detectados]}
deactivate UMA05Int
DupDet --> ImpCoord: MSG-045: return Result<DuplicadoDetectado[]>\n{[duplicados detectados]}
deactivate DupDet

== Resolución de Duplicados ==
ImpCoord → ResAssist: MSG-046: suggestResolutions(duplicados)\n{SLA: Variable}
activate ResAssist
ResAssist → ResAssist: MSG-047: generateSuggestions()\n{Self message}
ResAssist → ResAssist: MSG-048: scoreSuggestions()\n{Self message}
ResAssist --> ImpCoord: MSG-049: return Result<SugerenciaResolucion[]>\n{[sugerencias generadas]}
deactivate ResAssist

DMS → WebForm: MSG-050: revisarSugerencias()\n{Intervención manual}
WebForm --> DMS: MSG-051: return resoluciones
DMS → WebForm: MSG-052: aprobarResoluciones(resoluciones)
WebForm → API: MSG-053: POST /v1/importaciones/{id}/duplicados/resolver\n{body: resoluciones}
API → ImpCoord: MSG-054: resolveDuplicates(resoluciones)
ImpCoord → ResAssist: MSG-055: applyResolutions(resoluciones)
activate ResAssist
ResAssist --> ImpCoord: MSG-056: return Result<void>\n{[resoluciones aplicadas]}
deactivate ResAssist

== Asignación de IDs ==
ImpCoord → IDAssign: MSG-057: assignIDs(datos)\n{SLA: <50ms/registro}
activate IDAssign
IDAssign → UMA04Int: MSG-058: assignIDs(datos)\n{SLA: <500ms}
activate UMA04Int
UMA04Int → UMA04: MSG-059: asignarIDs(datos)\n{Event-driven}
activate UMA04

alt [UMA-04 disponible]
    UMA04 --> UMA04Int: MSG-060: return Result<EquinoImportado[]>\n{[IDs asignados]}
    deactivate UMA04
    UMA04Int --> IDAssign: MSG-061: return Result<EquinoImportado[]>\n{[IDs asignados]}
    deactivate UMA04Int
else [UMA-04 no disponible]
    UMA04 --> UMA04Int: MSG-062: return Error\n{timeout OR connection refused}
    deactivate UMA04
    
    UMA04Int → UMA04Int: MSG-063: activateCircuitBreaker()\n{Self message}
    
    UMA04Int → FallbackMgr: MSG-064: handleIDAssignmentFallback(datos)\n{SLA: <100ms}
    activate FallbackMgr
    FallbackMgr --> UMA04Int: MSG-065: return Result<EquinoImportado[]>\n{[IDs locales asignados]}
    deactivate FallbackMgr
    UMA04Int --> IDAssign: MSG-066: return Result<EquinoImportado[]>\n{[IDs locales asignados]}
    deactivate UMA04Int
end

IDAssign --> ImpCoord: MSG-067: return Result<EquinoImportado[]>\n{[IDs asignados]}
deactivate IDAssign

== Procesamiento Asíncrono ==
ImpCoord → BatchProc: MSG-068: processBatches(datos)\n{SLA: Variable}
activate BatchProc

loop Para cada lote
    BatchProc → BatchProc: MSG-069: processBatch(batch)\n{Self message}
    BatchProc → CheckMgr: MSG-070: saveCheckpoint(batch)\n{SLA: <100ms}
    activate CheckMgr
    CheckMgr --> BatchProc: MSG-071: return Result<void>\n{[checkpoint guardado]}
    deactivate CheckMgr
end

BatchProc --> ImpCoord: MSG-072: return Result<void>\n{[lotes procesados]}
deactivate BatchProc

== Persistencia en BD ==
ImpCoord → PersistMgr: MSG-073: persistData(datos)\n{SLA: <80ms/lote}
activate PersistMgr

critical Transacción ACID
    PersistMgr → Importacion: MSG-074: save()\n{Entity}
    activate Importacion
    Importacion --> PersistMgr: MSG-075: return Importacion\n{guardado}
    deactivate Importacion
    
    PersistMgr → Batch: MSG-076: save()\n{Entity}
    activate Batch
    Batch --> PersistMgr: MSG-077: return ImportacionBatch\n{guardado}
    deactivate Batch
    
    PersistMgr → Registro: MSG-078: save()\n{Entity}
    activate Registro
    Registro --> PersistMgr: MSG-079: return ImportacionRegistro\n{guardado}
    deactivate Registro
end

PersistMgr --> ImpCoord: MSG-080: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Registro de Genealogía ==
ImpCoord → UMA03Int: MSG-081: registerGenealogy(datos)\n{SLA: <500ms}
activate UMA03Int
UMA03Int → UMA03: MSG-082: registrarGenealogia(datos)\n{Event-driven}
activate UMA03
UMA03 --> UMA03Int: MSG-083: return Result<void>\n{[genealogía registrada]}
deactivate UMA03
UMA03Int --> ImpCoord: MSG-084: return Result<void>\n{[genealogía registrada]}
deactivate UMA03Int

== Regularización de Equinos ==
ImpCoord → UMA03Int: MSG-085: regularizeEquinos(equinos)\n{SLA: <500ms}
activate UMA03Int
UMA03Int → UMA03: MSG-086: regularizarEquinos(equinos)\n{Event-driven}
activate UMA03
UMA03 --> UMA03Int: MSG-087: return Result<void>\n{[equinos marcados]}
deactivate UMA03
UMA03Int --> ImpCoord: MSG-088: return Result<void>\n{[equinos marcados]}
deactivate UMA03Int

== Emisión de Eventos ==
ImpCoord → EventPub: MSG-089: publishEvents(events)\n{SLA: <20ms async}
activate EventPub

EventPub → Kafka: MSG-090: publish(topic: "uma.importacion.iniciada",\nkey: importacion_id,\nvalue: CloudEvent ImportacionIniciada)\n{Async}
activate Kafka
Kafka --> EventPub: MSG-091: return ack
deactivate Kafka

EventPub --> ImpCoord: MSG-092: return Result<void>\n{[eventos publicados]}
deactivate EventPub

== Sellado con PQC + LTV ==
ImpCoord → SealMgr: MSG-093: sealEvents(events)\n{SLA: <500ms}
activate SealMgr

par Sellado Criptográfico en Paralelo
    SealMgr → SealMgr: MSG-094: calculateSHA512(event)\n{< 10ms}
else
    SealMgr → SealMgr: MSG-095: signWithEd25519(hash)\n{< 5ms}
else
    SealMgr → SealMgr: MSG-096: signWithMLDSA65(hash)\n{< 100ms}
else
    SealMgr → KIZUSHI: MSG-097: getTimestamp(hash)\n{RFC 3161, < 50ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr: MSG-098: return Timestamp
    deactivate KIZUSHI
end

SealMgr → SealMgr: MSG-099: createLTVArchive(hash, signatures, timestamp)\n{RFC 3126, < 100ms}
SealMgr → KIZUSHI: MSG-100: storeInWORM(archive)\n{S3 Object Lock, < 200ms}
activate KIZUSHI
KIZUSHI --> SealMgr: MSG-101: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> ImpCoord: MSG-102: return Result<LTVArchive>\n{[eventos sellados]}
deactivate SealMgr

== Notificación a Stakeholders ==
ImpCoord → NotifSvc: MSG-103: notifyStakeholders(importacion)\n{SLA: <500ms}
activate NotifSvc

par Notificaciones en Paralelo
    NotifSvc → NOTIFY: MSG-104: notifyDMS()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> NotifSvc: MSG-105: return ack
    deactivate NOTIFY
else
    NotifSvc → NOTIFY: MSG-106: notifyAdmin()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> NotifSvc: MSG-107: return ack
    deactivate NOTIFY
else
    NotifSvc → SENASA: MSG-108: notifySENASA()\n{REST, timeout 2s}
    activate SENASA
    SENASA --> NotifSvc: MSG-109: return confirmation\n{[notificación recibida]}
    deactivate SENASA
else
    NotifSvc → StudBooks: MSG-110: notifyStudBooks()\n{REST, timeout 2s}
    activate StudBooks
    StudBooks --> NotifSvc: MSG-111: return confirmation\n{[notificación recibida]}
    deactivate StudBooks
end

NotifSvc --> ImpCoord: MSG-112: return Result<void>\n{[stakeholders notificados]}
deactivate NotifSvc

== Generación de Reporte ==
ImpCoord → RepGen: MSG-113: generateReport(importacion)\n{SLA: <1000ms}
activate RepGen
RepGen → StatsCalc: MSG-114: calculateStatistics(importacion)\n{SLA: <500ms}
activate StatsCalc
StatsCalc --> RepGen: MSG-115: return Result<EstadisticasImportacion>\n{[estadísticas calculadas]}
deactivate StatsCalc
RepGen --> ImpCoord: MSG-116: return Result<ImportacionReporte>\n{[reporte generado]}
deactivate RepGen

== Respuesta al Cliente ==
ImpCoord → API: MSG-117: return ImportacionResponse\n{id, job_id, reporte}\n{HTTP 202 Accepted}
deactivate ImpCoord
API → WebForm: MSG-118: return 202 + job_id + reporte details\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
deactivate API
WebForm → DMS: MSG-119: showConfirmation("Importación iniciada")\n{Job ID: xxx, Progreso: dashboard}
deactivate WebForm

note right of ImpCoord
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de importación masiva
  con información legacy
end note

note right of FileParser
  **Parser Multi-formato:**
  - CSV
  - Excel (.xlsx, .xls)
  - JSON
  - XML
  - Archivos legacy propietarios
end note

note right of DataTransformer
  **Transformación de Datos:**
  - Mapeo configurable
  - Transformación custom
  - Validación masiva
end note

note right of DupDet
  **Detección de Duplicados:**
  - Integración con UMA-05
  - Procesamiento en bulk
  - Fallback a detección local
end note

note right of BatchProc
  **Procesamiento por Lotes:**
  - Divide importación en lotes
  - Procesa lotes en paralelo
  - Checkpointing para recovery
end note

note right of SealMgr
  **Sellado Criptográfico:**
  - SHA-512 hash
  - Ed25519 signature
  - ML-DSA-65 signature
  - RFC 3161 timestamp
  - RFC 3126 LTV Archive
end note

note right of FallbackMgr
  **Fallback Manager:**
  - Asignación local de IDs
  - Detección local de duplicados
  - Notificación diferida
end note

@enduml
```

**Duración total estimada:** ~2000ms (p50), ~3500ms (p95)

---

### 14.2. Flujo 2: Dry-Run (Prueba sin Persistir)

```
DMS → WebForm: MSG-DR-001: solicitarDryRun(archivo, mapeo, configuracion)\n{< 100ms}
activate WebForm
WebForm → API: MSG-DR-002: POST /v1/importaciones/dry-run\n{body: DryRunCommand}\n{< 500ms}
activate API
API → ImpCoord: MSG-DR-003: ejecutarDryRun(command, actor)\n{< 3500ms total}
activate ImpCoord

== MSG-004 a MSG-039: Mismos que flujo principal ==
== (Autenticación, Autorización, Validación, Parseo, Mapeo, Transformación, Validación, Detección) ==

== SIN Persistencia ==
note right of ImpCoord
  **Dry-Run Mode:**
  No se ejecutan los pasos
  de persistencia, eventos,
  sellado, notificaciones
end note

== Generación de Reporte de Simulación ==
ImpCoord → RepGen: MSG-DR-040: generateSimulationReport(datos)\n{SLA: <1000ms}
activate RepGen
RepGen --> ImpCoord: MSG-DR-041: return Result<ImportacionReporte>\n{[reporte de simulación]}
deactivate RepGen

== Respuesta al Cliente ==
ImpCoord → API: MSG-DR-042: return DryRunResponse\n{reporte, estadisticas}\n{HTTP 200 OK}
deactivate ImpCoord
API → WebForm: MSG-DR-043: return 200 + simulation report
deactivate API
WebForm → DMS: MSG-DR-044: showSimulationReport("Resultado de simulación")
deactivate WebForm
```

**Duración total estimada:** ~2000ms (p50), ~3500ms (p95)

---

### 14.3. Flujo 3: Rollback Transaccional Completo

```
Admin → WebForm: MSG-RB-001: solicitarRollback(importacionId)\n{< 100ms}
activate WebForm
WebForm → API: MSG-RB-002: POST /v1/importaciones/{id}/rollback\n{< 500ms}
activate API
API → ImpCoord: MSG-RB-003: ejecutarRollback(importacionId, actor)\n{< 5000ms}
activate ImpCoord

== Validación de Permisos ==
ImpCoord → AuthzVal: MSG-RB-004: checkPermission(claims, "uma:importacion:rollback")\n{SLA: <50ms}
activate AuthzVal
AuthzVal --> ImpCoord: MSG-RB-005: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Ejecución de Rollback ==
ImpCoord → RollbackMgr: MSG-RB-006: executeRollback(importacionId)\n{SLA: <5000ms}
activate RollbackMgr

critical Transacción ACID
    RollbackMgr → PersistMgr: MSG-RB-007: rollbackEquinosImportados(importacionId, tx)\n{SLA: <500ms}
    activate PersistMgr
    PersistMgr --> RollbackMgr: MSG-RB-008: return Result<void>\n{[equinos revertidos]}
    deactivate PersistMgr
    
    RollbackMgr → PersistMgr: MSG-RB-009: rollbackRegistros(importacionId, tx)\n{SLA: <500ms}
    activate PersistMgr
    PersistMgr --> RollbackMgr: MSG-RB-010: return Result<void>\n{[registros revertidos]}
    deactivate PersistMgr
    
    RollbackMgr → PersistMgr: MSG-RB-011: rollbackBatches(importacionId, tx)\n{SLA: <500ms}
    activate PersistMgr
    PersistMgr --> RollbackMgr: MSG-RB-012: return Result<void>\n{[lotes revertidos]}
    deactivate PersistMgr
    
    RollbackMgr → PersistMgr: MSG-RB-013: rollbackImportacion(importacionId, tx)\n{SLA: <500ms}
    activate PersistMgr
    PersistMgr --> RollbackMgr: MSG-RB-014: return Result<void>\n{[importación revertida]}
    deactivate PersistMgr
end

RollbackMgr --> ImpCoord: MSG-RB-015: return Result<void>\n{[rollback completado]}
deactivate RollbackMgr

== Logueo en Audit Trail ==
ImpCoord → AuditMgr: MSG-RB-016: logRollback(importacionId, reason)\n{SLA: <200ms}
activate AuditMgr
AuditMgr → KIZUSHI: MSG-RB-017: logAudit(entry)\n{gRPC}
activate KIZUSHI
KIZUSHI --> AuditMgr: MSG-RB-018: return confirmation
deactivate KIZUSHI
AuditMgr --> ImpCoord: MSG-RB-019: return Result<void>\n{[audit logged]}
deactivate AuditMgr

== Notificación ==
ImpCoord → NotifSvc: MSG-RB-020: notifyRollback(importacionId)\n{SLA: <500ms}
activate NotifSvc
NotifSvc --> ImpCoord: MSG-RB-021: return Result<void>\n{[notificaciones enviadas]}
deactivate NotifSvc

== Respuesta al Cliente ==
ImpCoord → API: MSG-RB-022: return RollbackResponse\n{status: "rolled_back"}\n{HTTP 200 OK}
deactivate ImpCoord
API → WebForm: MSG-RB-023: return 200 + rollback confirmation
deactivate API
WebForm → Admin: MSG-RB-024: showConfirmation("Rollback completado")
deactivate WebForm

note right of RollbackMgr
  **RF-UMA-07-047 a RF-07-051:**
  Rollback transaccional
  completo ejecutado
end note

@enduml
```

**Duración total estimada:** ~5000ms (p50), ~8000ms (p95)

---

### 14.4. Flujo 4: Fallback a Asignación Local cuando UMA-04 no está Disponible

```
ImpCoord → IDAssign: MSG-FA-001: assignIDs(datos)\n{SLA: <50ms/registro}
activate IDAssign
IDAssign → UMA04Int: MSG-FA-002: assignIDs(datos)\n{SLA: <500ms}
activate UMA04Int
UMA04Int → UMA04: MSG-FA-003: asignarIDs(datos)\n{timeout 500ms}
activate UMA04

UMA04 --> UMA04Int: MSG-FA-004: return Error\n{timeout OR connection refused}
deactivate UMA04

UMA04Int → UMA04Int: MSG-FA-005: activateCircuitBreaker()\n{Self message}

note right of UMA04Int
  **RNF-UMA-07-019:**
  Circuit breaker se abre
  tras 5 fallos consecutivos
end note

UMA04Int → FallbackMgr: MSG-FA-006: handleIDAssignmentFallback(datos)\n{SLA: <100ms}
activate FallbackMgr

FallbackMgr → FallbackMgr: MSG-FA-007: assignIDsLocalmente(datos)\n{Self message}

FallbackMgr --> UMA04Int: MSG-FA-008: return Result<EquinoImportado[]>\n{[IDs locales asignados]}
deactivate FallbackMgr

UMA04Int --> IDAssign: MSG-FA-009: return Result<EquinoImportado[]>\n{[IDs locales asignados]}
deactivate UMA04Int

IDAssign --> ImpCoord: MSG-FA-010: return Result<EquinoImportado[]>\n{[IDs locales asignados]}
deactivate IDAssign

note right of FallbackMgr
  **RF-UMA-07-038:**
  **UC07.30 (Fallback)**
  Asignación local de IDs
  cuando UMA-04 no disponible
end note

@enduml
```

**Duración total estimada:** ~100ms (p50), ~200ms (p95)

---

### 14.5. Flujo 5: Fallback a Detección Local cuando UMA-05 no está Disponible

```
ImpCoord → DupDet: MSG-FD-001: detectDuplicates(datos)\n{SLA: <100ms/registro}
activate DupDet
DupDet → UMA05Int: MSG-FD-002: detectarDuplicados(datos)\n{SLA: <1000ms}
activate UMA05Int
UMA05Int → UMA05: MSG-FD-003: detectarDuplicados(datos)\n{timeout 1000ms}
activate UMA05

UMA05 --> UMA05Int: MSG-FD-004: return Error\n{timeout OR connection refused}
deactivate UMA05

UMA05Int → UMA05Int: MSG-FD-005: activateCircuitBreaker()\n{Self message}

note right of UMA05Int
  **RNF-UMA-07-018:**
  Circuit breaker se abre
  tras 5 fallos consecutivos
end note

UMA05Int → FallbackMgr: MSG-FD-006: handleDuplicateDetectionFallback(datos)\n{SLA: <100ms}
activate FallbackMgr

FallbackMgr → FallbackMgr: MSG-FD-007: detectDuplicatesLocalmente(datos)\n{Self message}

FallbackMgr --> UMA05Int: MSG-FD-008: return Result<DuplicadoDetectado[]>\n{[duplicados locales detectados]}
deactivate FallbackMgr

UMA05Int --> DupDet: MSG-FD-009: return Result<DuplicadoDetectado[]>\n{[duplicados locales detectados]}
deactivate UMA05Int

DupDet --> ImpCoord: MSG-FD-010: return Result<DuplicadoDetectado[]>\n{[duplicados locales detectados]}
deactivate DupDet

note right of FallbackMgr
  **RF-UMA-07-025:**
  Fallback a detección local
  cuando UMA-05 no disponible
end note

@enduml
```

**Duración total estimada:** ~100ms (p50), ~200ms (p95)

---

### 14.6. Flujo 6: Fallback a Notificación Diferida cuando SENASA no está Disponible

```
ImpCoord → NotifSvc: MSG-FN-001: notifySENASA(importacion)\n{SLA: <2000ms}
activate NotifSvc
NotifSvc → SENASA: MSG-FN-002: notificarImportacion(datos)\n{REST, timeout 2s}
activate SENASA

SENASA --> NotifSvc: MSG-FN-003: return Error\n{timeout OR connection refused}
deactivate SENASA

NotifSvc → NotifSvc: MSG-FN-004: activateCircuitBreaker()\n{Self message}

note right of NotifSvc
  **RNF-UMA-07-018:**
  Circuit breaker se abre
  tras 5 fallos consecutivos
end note

NotifSvc → FallbackMgr: MSG-FN-005: handleSENASAFallback(importacion)\n{SLA: <100ms}
activate FallbackMgr

FallbackMgr → JobSvc: MSG-FN-006: scheduleRetryJob(importacionId, "SENASA")\n{SLA: <100ms}
activate JobSvc

loop Reintentos con Exponential Backoff [1..5]
    JobSvc → JobSvc: MSG-FN-007: wait(delay)\n{1min, 5min, 15min, 1h, 6h}
    JobSvc → SENASA: MSG-FN-008: reintentarNotificacion(importacion)\n{REST}
    activate SENASA
    alt [SENASA disponible en reintento]
        SENASA --> JobSvc: MSG-FN-009: return confirmation
        deactivate SENASA
        JobSvc --> FallbackMgr: MSG-FN-010: return Result<void>\n{[notificación exitosa]}
    else [SENASA aún no disponible]
        SENASA --> JobSvc: MSG-FN-011: return Error
        deactivate SENASA
    end
end

JobSvc --> FallbackMgr: MSG-FN-012: return Result<void>\n{[todos los reintentos fallaron]}
deactivate JobSvc

FallbackMgr --> NotifSvc: MSG-FN-013: return Result<void>\n{[notificación diferida]}
deactivate FallbackMgr

NotifSvc --> ImpCoord: MSG-FN-014: return Result<void>\n{[notificación diferida]}
deactivate NotifSvc

note right of FallbackMgr
  **RF-UMA-07-043:**
  **UC07.30 (Fallback)**
  Job de reintento programado
  con exponential backoff:
  1min, 5min, 15min, 1h, 6h
end note

@enduml
```

**Duración total estimada:** ~200ms (p50, sin espera de reintentos), Variable (con reintentos)

---

### 14.7. Flujo 7: Transformación Custom con Script en Sandbox

```
DMS → WebForm: MSG-TC-001: configurarTransformacionCustom(script, lenguaje)\n{< 100ms}
activate WebForm
WebForm → API: MSG-TC-002: POST /v1/importaciones/transformaciones\n{body: TransformacionCustomDTO}\n{< 500ms}
activate API
API → ImpCoord: MSG-TC-003: configurarTransformacion(dto, actor)\n{< 1000ms}
activate ImpCoord

== Validación de Script en Sandbox ==
ImpCoord → ScriptVal: MSG-TC-004: validateScript(script, lenguaje)\n{SLA: <500ms}
activate ScriptVal

ScriptVal → ScriptVal: MSG-TC-005: createSandbox()\n{Self message}

ScriptVal → ScriptVal: MSG-TC-006: executeScriptInSandbox(script, lenguaje)\n{Self message, <200ms}

ScriptVal → ScriptVal: MSG-TC-007: checkScriptSecurity(script)\n{Self message}

alt [Script seguro]
    ScriptVal → ScriptVal: MSG-TC-008: destroySandbox()\n{Self message}
    ScriptVal --> ImpCoord: MSG-TC-009: return Result<void>\n{[script validado]}
else [Script malicioso]
    ScriptVal → ScriptVal: MSG-TC-010: destroySandbox()\n{Self message}
    ScriptVal --> ImpCoord: MSG-TC-011: return Result.fail()\n{[script rechazado]}
end

deactivate ScriptVal

== Aplicación de Transformación Custom ==
ImpCoord → DataTransformer: MSG-TC-012: transformData(datos, transformacion)\n{SLA: <500ms/1000}
activate DataTransformer

DataTransformer → Transform: MSG-TC-013: ejecutar(datos)\n{Entity}
activate Transform
Transform --> DataTransformer: MSG-TC-014: return Result<JSONB>\n{[datos transformados]}
deactivate Transform

DataTransformer --> ImpCoord: MSG-TC-015: return Result<DatosTransformados>\n{[datos transformados]}
deactivate DataTransformer

== Respuesta al Cliente ==
ImpCoord → API: MSG-TC-016: return TransformacionResponse\n{id, nombre, estado}\n{HTTP 201 Created}
deactivate ImpCoord
API → WebForm: MSG-TC-017: return 201 + transformacion details
deactivate API
WebForm → DMS: MSG-TC-018: showConfirmation("Transformación custom configurada")
deactivate WebForm

note right of ScriptVal
  **RF-UMA-07-020:**
  **UC07.23 (Custom Transform)**
  Script validado en sandbox
  seguro antes de ejecución
end note

@enduml
```

**Duración total estimada:** ~1000ms (p50), ~1500ms (p95)

---

### 14.8. Flujo 8: Resolución Asistida de Duplicados

```
DMS → WebForm: MSG-RA-001: revisarDuplicados(importacionId)\n{< 100ms}
activate WebForm
WebForm → API: MSG-RA-002: GET /v1/importaciones/{id}/duplicados\n{< 500ms}
activate API
API → ImpCoord: MSG-RA-003: consultarDuplicados(importacionId, actor)\n{< 1000ms}
activate ImpCoord

ImpCoord → ResAssist: MSG-RA-004: suggestResolutions(duplicados)\n{SLA: Variable}
activate ResAssist

ResAssist → ResAssist: MSG-RA-005: generateSuggestions(duplicado)\n{Self message, por cada duplicado}

ResAssist → ResAssist: MSG-RA-006: scoreSuggestions(suggestions)\n{Self message}

ResAssist --> ImpCoord: MSG-RA-007: return Result<SugerenciaResolucion[]>\n{[sugerencias generadas]}
deactivate ResAssist

ImpCoord → API: MSG-RA-008: return DuplicadosResponse\n{duplicados, sugerencias}\n{HTTP 200 OK}
deactivate ImpCoord
API → WebForm: MSG-RA-009: return 200 + duplicados + sugerencias
deactivate API
WebForm → DMS: MSG-RA-010: showDuplicadosWithSuggestions("Duplicados detectados")

== Resolución Manual ==
DMS → WebForm: MSG-RA-011: resolverDuplicado(duplicadoId, resolucion)\n{< 100ms}
WebForm → API: MSG-RA-012: POST /v1/importaciones/{id}/duplicados/{dupId}/resolver\n{body: ResolucionDTO}\n{< 500ms}
activate API
API → ImpCoord: MSG-RA-013: resolverDuplicado(duplicadoId, resolucion, actor)\n{< 1000ms}
activate ImpCoord

ImpCoord → ResAssist: MSG-RA-014: applyResolution(duplicado, resolucion)\n{SLA: <500ms}
activate ResAssist
ResAssist --> ImpCoord: MSG-RA-015: return Result<void>\n{[resolución aplicada]}
deactivate ResAssist

ImpCoord → API: MSG-RA-016: return ResolucionResponse\n{status: "resolved"}\n{HTTP 200 OK}
deactivate ImpCoord
API → WebForm: MSG-RA-017: return 200 + resolution confirmation
deactivate API
WebForm → DMS: MSG-RA-018: showConfirmation("Duplicado resuelto")
deactivate WebForm

note right of ResAssist
  **RF-UMA-07-030:**
  **UC07.27 (Resolución Manual)**
  Resolución asistida de
  duplicados detectados
end note

@enduml
```

**Duración total estimada:** ~1000ms (p50, sin intervención manual), Variable (con intervención manual)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Componente

| Componente | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|------------|----------------------|----------------------------|
| **WebForm (B-001)** | Input validation, CSRF tokens, HTTPS | XSS, CSRF |
| **API Endpoint (B-002)** | Rate limiting, WAF, JWT validation, PQC signatures | DoS, spoofing, tampering |
| **File Parser (B-003)** | File signature validation, size limits | Spoofing, tampering |
| **Data Transformer (B-004)** | Sandbox isolation, script validation | Tampering, information disclosure |
| **UMA-05 Interface (B-005)** | mTLS, JWT | Spoofing, tampering |
| **UMA-04 Interface (B-006)** | mTLS, JWT | Spoofing, tampering |
| **UMA-03 Interface (B-007)** | mTLS, JWT | Spoofing, tampering |
| **SENASA Interface (B-008)** | mTLS, API Key, certificate pinning | Spoofing, tampering |
| **Stud Book Interface (B-009)** | mTLS, API Key, certificate pinning | Spoofing, tampering |
| **AuthenticationValidator (C-002)** | Token validation, MFA check | Spoofing |
| **AuthorizationValidator (C-003)** | RBAC + ABAC + ReBAC, SoD check | Elevation of privilege |
| **FileValidator (C-004)** | Database constraints, parameterized queries | SQL injection, tampering |
| **ScriptValidator (C-020)** | Sandbox isolation, security checks | Tampering, information disclosure |
| **AuditTrailManager (C-015)** | Append-only enforcement, PQC signatures | Tampering, repudiation |
| **PersistenceManager (C-016)** | ACID transactions, encryption at rest | Tampering |
| **EventPublisher (C-017)** | Idempotency keys, at-least-once delivery | Repudiation |
| **SealingManager (C-018)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **Importacion (E-001)** | Domain invariants, versioning | Tampering |
| **ImportacionLog (E-005)** | Append-only, PQC signatures | Tampering, repudiation |

### 15.2. Privacidad por Componente

| Componente | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|------------|------------------|----------------------|------------------------|
| **WebForm (B-001)** | Datos de importación, archivos legacy | 🟠 Restringido | Input validation, encryption in transit |
| **API Endpoint (B-002)** | Todos los datos del request | 🟠 Restringido | PII masking in logs, encryption |
| **File Parser (B-003)** | Datos legacy | 🔴 Crítico | Encryption at rest, access control |
| **Data Transformer (B-004)** | Datos transformados | 🟠 Restringido | Encryption at rest, access control |
| **ScriptValidator (C-020)** | Scripts custom | 🟡 Confidencial | Sandbox isolation, access control |
| **AuditTrailManager (C-015)** | Audit trail completo | 🔴 Crítico | PQC signatures, WORM storage |
| **PersistenceManager (C-016)** | Todos los datos | 🟠 Restringido | Encryption at rest, access control |
| **Importacion (E-001)** | Datos de importación | 🟠 Restringido | Encryption at rest, access control |
| **ImportacionLog (E-005)** | Audit trail | 🔴 Crítico | PQC signatures, WORM storage |
| **ArchivoImportacion (VO)** | Archivo legacy | 🔴 Crítico | Encryption at rest, checksum validation |
| **RegistroLegacy (VO)** | Datos legacy | 🔴 Crítico | Encryption at rest |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Componentes Afectados |
|---------|----------------|----------------------|
| **Autenticación** | OAuth 2.0 + MFA | B-001, B-002, C-002 |
| **Autorización** | RBAC + ABAC + ReBAC | C-003 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | E-001 a E-009 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | C-018, E-005, E-006 |
| **Audit trail** | KIZUSHI WORM | C-015, B-011 |
| **Rate limiting** | Per tenant + endpoint | B-002 |
| **Input validation** | JSON Schema + custom | C-004, C-006 |
| **Output sanitization** | PII masking | C-014, B-001 |
| **Secret management** | KMS + HSM | C-018 |
| **Mass assignment prevention** | DTOs estrictos | B-002 |
| **BOLA prevention** | RLS + tenant validation | E-001 a E-009 |
| **Optimistic locking** | Version field | C-016, E-001 |
| **Append-only enforcement** | Triggers en BD | C-015, E-005 |
| **Sandbox isolation** | Aislamiento de ejecución | C-020 |
| **Circuit breakers** | Resilience4j | C-007, C-008, C-014 |
| **Fallback graceful** | 3 tipos | C-013 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, Ley 14.346 | C-008, C-014 |
| **Ethics compliance** | GDPR Art. 25 | C-020, E-001 |

---

## 16. Consideraciones de Performance

### 16.1. Latencia por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **WebForm (B-001)** | 100ms | 200ms | 300ms | < 200ms render |
| **API Endpoint (B-002)** | 50ms | 100ms | 200ms | < 200ms |
| **File Parser (B-003)** | 250ms/MB | 450ms/MB | 500ms/MB | < 500ms/MB |
| **Data Transformer (B-004)** | 150ms/1000 | 270ms/1000 | 300ms/1000 | < 300ms/1000 |
| **UMA-05 Interface (B-005)** | 500ms | 900ms | 1000ms | < 1000ms |
| **UMA-04 Interface (B-006)** | 250ms | 450ms | 500ms | < 500ms |
| **UMA-03 Interface (B-007)** | 250ms | 450ms | 500ms | < 500ms |
| **SENASA Interface (B-008)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **Stud Book Interface (B-009)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **SHUGO Interface (B-010)** | 5ms | 10ms | 20ms | < 50ms |
| **KIZUSHI Interface (B-011)** | 100ms | 180ms | 200ms | < 200ms |
| **HITO Interface (B-012)** | 50ms | 90ms | 100ms | < 100ms |
| **NOTIFY Interface (B-013)** | 200ms | 400ms | 500ms | < 500ms async |
| **Job Scheduler Interface (B-014)** | 100ms | 180ms | 200ms | < 200ms |
| **ImportacionCoordinator (C-001)** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **AuthenticationValidator (C-002)** | 5ms | 10ms | 20ms | < 50ms |
| **AuthorizationValidator (C-003)** | 20ms | 40ms | 50ms | < 50ms |
| **FileValidator (C-004)** | 50ms | 90ms | 100ms | < 100ms |
| **MappingConfigurator (C-005)** | 50ms | 90ms | 100ms | < 100ms |
| **DataValidator (C-006)** | 100ms | 180ms | 200ms | < 200ms/1000 |
| **DuplicateDetector (C-007)** | 50ms | 90ms | 100ms | < 100ms/registro |
| **IDAssigner (C-008)** | 25ms | 45ms | 50ms | < 50ms/registro |
| **BatchProcessor (C-009)** | 500ms | 900ms | 1000ms | < 1000ms/lote |
| **ProgressTracker (C-010)** | 25ms | 45ms | 50ms | < 50ms |
| **RollbackManager (C-011)** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **ReportGenerator (C-012)** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager (C-013)** | 50ms | 90ms | 100ms | < 100ms |
| **NotificationService (C-014)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager (C-015)** | 100ms | 180ms | 200ms | < 200ms |
| **PersistenceManager (C-016)** | 60ms | 75ms | 80ms | < 80ms/lote |
| **EventPublisher (C-017)** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager (C-018)** | 300ms | 450ms | 500ms | < 500ms |
| **CheckpointManager (C-019)** | 50ms | 90ms | 100ms | < 100ms |
| **ScriptValidator (C-020)** | 250ms | 450ms | 500ms | < 500ms |
| **ResolutionAssistant (C-021)** | 500ms | 900ms | 1000ms | < 1000ms |
| **ErrorManager (C-022)** | 50ms | 90ms | 100ms | < 100ms |
| **StatisticsCalculator (C-023)** | 250ms | 450ms | 500ms | < 500ms |
| **LegacyDataParser (C-024)** | 250ms | 450ms | 500ms | < 500ms/MB |
| **JobSchedulerService (C-025)** | 50ms | 90ms | 100ms | < 100ms |
| **UMA03Integration (C-026)** | 250ms | 450ms | 500ms | < 500ms |
| **UMA04Integration (C-027)** | 250ms | 450ms | 500ms | < 500ms |
| **UMA05Integration (C-028)** | 500ms | 900ms | 1000ms | < 1000ms |

### 16.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de autenticación** | C-002 | -80% latencia | SHUGO token cache |
| **Cache de mapeos** | C-005 | -50% latencia | Redis cache (1h TTL) |
| **Cache de validaciones** | C-006 | -50% latencia | Redis cache |
| **Batch inserts** | C-016 | -40% latencia | Múltiples INSERTs en una query |
| **Emisión asíncrona** | C-017 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | C-018 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | C-014 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | C-007, C-008, C-014 | Previene cascading failures | Resilience4j |
| **Fallback a reglas locales** | C-013 | No bloquea | Validación/asignación local |
| **Checkpoint caching** | C-019 | -50% latencia | Redis cache |
| **Script caching** | C-020 | -50% latencia | Cache de scripts validados |
| **Parallel batch processing** | C-009 | -60% latencia | Procesamiento paralelo de lotes |

### 16.3. Bottlenecks Identificados

| Bottleneck | Componente | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Parseo de archivos grandes** | B-003, C-024 | I/O intensivo | Streaming + chunking | Data Architect |
| **Transformación de datos** | B-004, C-021 | Scripts complejos | Sandbox optimization | Data Architect |
| **Detección de duplicados** | C-007 | ML inference intensivo | GPU + caching | ML Engineer |
| **Asignación de IDs** | C-008 | Contención en secuencias | Distributed locks | Architect |
| **Sellado PQC** | C-018 | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | C-014 | Múltiples destinos | Batch notifications | Integration Lead |
| **Generación de reportes** | C-012, C-023 | Agregaciones complejas | Pre-computation | Data Architect |
| **Resolución manual** | C-021 | Proceso humano | UI optimizada + capacitación | UX Designer |

---

## 17. Consideraciones Regulatorias, de Compliance y Éticas

### 17.1. Componentes Regulatorios

| Componente | Regulación | Requisito | Implementación |
|------------|-----------|-----------|----------------|
| **IDAssigner (C-008)** | UELN Standard | Formato de UELN | Validador específico |
| **NotificationService (C-014)** | SENASA Res. 211/2019 | Notificación oficial de importaciones | SENASA API call |
| **NotificationService (C-014)** | Stud Book Standards | Notificación oficial de importaciones | Stud Book API call |
| **AuditTrailManager (C-015)** | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers |
| **SealingManager (C-018)** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |
| **ReportGenerator (C-012)** | RFC 3126, RFC 3161 | Certificado con validez legal | PQC + LTV + WORM |
| **ScriptValidator (C-020)** | GDPR Art. 25 | Privacy by design | Sandbox isolation |
| **FileValidator (C-004)** | ISO 11784/11785 | Formato de microchip | Validador específico |

### 17.2. Componentes Éticos

| Componente | Principio Ético | Implementación |
|------------|-----------------|----------------|
| **FileValidator (C-004)** | Privacy | Cifrado de datos legacy |
| **DataTransformer (B-004)** | Privacy | Cifrado de datos transformados |
| **ScriptValidator (C-020)** | Privacy | Sandbox isolation |
| **AuditTrailManager (C-015)** | Accountability | Audit trail inmutable |
| **PersistenceManager (C-016)** | Data Minimization | Solo datos necesarios |
| **ImportacionCoordinator (C-001)** | Purpose Limitation | Solo para migración |
| **ReportGenerator (C-012)** | Transparency | Reporte con información completa |
| **FallbackManager (C-013)** | Safety | Fallback graceful ante fallos |

### 17.3. Compliance Checklist

| Requisito | Componente | Verificación |
|-----------|-----------|--------------|
| **UELN Standard: Formato de UELN** | C-008 | Unit test |
| **SENASA Res. 211/2019: Notificación oficial** | C-014 | Integration test |
| **Stud Book Standards: Notificación oficial** | C-014 | Integration test |
| **Trazabilidad completa** | C-015 | Compliance audit |
| **GDPR Art. 25: Privacy by design** | C-020, B-003, B-004 | Privacy audit |
| **GDPR Art. 30: ROPA** | C-015, C-018 | Compliance audit |
| **GDPR Art. 32: Seguridad** | C-018, C-016 | Security audit |
| **RFC 3126: Long-Term Validation** | C-018 | Crypto audit |
| **RFC 3161: Timestamp** | C-018 | Crypto audit |
| **ISO 11784/11785: Formato de microchip** | C-004 | Unit test |
| **Ley 14.346: Trazabilidad histórica** | C-015 | Legal audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |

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
| **WebForm (B-001)** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 | RNF-037 a RNF-046 | — | BR-UMA-154 a BR-UMA-173, BR-UMA-195 a BR-UMA-199 | POST/GET/PATCH/DELETE /v1/importaciones/* | — | UMA-07-T-E-01 |
| **API Endpoint (B-002)** | RF-001 a RF-091 | RNF-001 a RNF-034 | — | BR-UMA-154 a BR-UMA-225 | POST/GET/PATCH/DELETE /v1/importaciones/* | Todos | UMA-07-T-I-01 |
| **File Parser (B-003)** | RF-001 a RF-005, RF-009 | RNF-001 | — | BR-UMA-154 a BR-UMA-158, BR-UMA-162 | File upload | — | UMA-07-T-U-01 |
| **Data Transformer (B-004)** | RF-017, RF-020, RF-024 | RNF-005 | — | BR-UMA-170, BR-UMA-173, BR-UMA-194 | — | — | UMA-07-T-U-02 |
| **UMA-05 Interface (B-005)** | RF-025, RF-026 | RNF-008 | — | BR-UMA-178, BR-UMA-179 | UMA-05 Event-driven + REST | DuplicadoDetectado | UMA-07-T-I-02 |
| **UMA-04 Interface (B-006)** | RF-032 a RF-038 | RNF-010 | — | BR-UMA-185 a BR-UMA-191 | UMA-04 Event-driven + REST | IdentificadorAsignado | UMA-07-T-I-03 |
| **UMA-03 Interface (B-007)** | RF-061, RF-062 | RNF-008 | — | BR-UMA-214, BR-UMA-215 | UMA-03 Event-driven + REST | — | UMA-07-T-I-04 |
| **SENASA Interface (B-008)** | RF-039 | RNF-019 | — | BR-UMA-139 | SENASA API REST | — | UMA-07-T-I-05 |
| **Stud Book Interface (B-009)** | RF-040 | RNF-019 | — | BR-UMA-140 | Stud Book API REST | — | UMA-07-T-I-06 |
| **ImportacionCoordinator (C-001)** | RF-001 a RF-091 | RNF-001 a RNF-065 | RE-001 a RE-006 | BR-UMA-154 a BR-UMA-225 | POST/GET/PATCH/DELETE /v1/importaciones/* | Todos | UMA-07-T-I-01 |
| **AuthenticationValidator (C-002)** | RF-029 | RNF-029 | — | — | SHUGO KAGI | — | UMA-07-T-S-01 |
| **AuthorizationValidator (C-003)** | RF-030 | RNF-030 | — | — | SHUGO TORII | — | UMA-07-T-S-02 |
| **FileValidator (C-004)** | RF-006, RF-007, RF-008 | RNF-031 | — | BR-UMA-159 a BR-UMA-161 | POST /v1/importaciones/archivo | — | UMA-07-T-U-03 |
| **MappingConfigurator (C-005)** | RF-018, RF-019, RF-005 | RNF-031 | — | BR-UMA-171, BR-UMA-172, BR-UMA-159 | POST/GET/PATCH /v1/importaciones/mapeo | — | UMA-07-T-U-04 |
| **DataValidator (C-006)** | RF-011, RF-012, RF-013 | RNF-031 | — | BR-UMA-164 a BR-UMA-166 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-05 |
| **DuplicateDetector (C-007)** | RF-025 a RF-031 | RNF-008, RNF-018 | — | BR-UMA-178 a BR-UMA-184 | UMA-05 | DuplicadoDetectado | UMA-07-T-I-02 |
| **IDAssigner (C-008)** | RF-032 a RF-038 | RNF-010, RNF-017 | — | BR-UMA-185 a BR-UMA-191 | UMA-04 | IdentificadorAsignado | UMA-07-T-I-03 |
| **BatchProcessor (C-009)** | RF-039 a RF-046 | RNF-001, RNF-019 | — | BR-UMA-192 a BR-UMA-199 | — | LoteProcesado, ProgresoActualizado | UMA-07-T-I-07 |
| **ProgressTracker (C-010)** | RF-042, RF-043 | RNF-001 | — | BR-UMA-195, BR-UMA-196 | GET /v1/importaciones/{id}/progreso | ProgresoActualizado | UMA-07-T-I-08 |
| **RollbackManager (C-011)** | RF-047 a RF-051 | RNF-014 | — | BR-UMA-200 a BR-UMA-204 | POST /v1/importaciones/{id}/rollback | ImportacionRollback | UMA-07-T-I-09 |
| **ReportGenerator (C-012)** | RF-056 a RF-060 | RNF-001, RNF-062, RNF-063 | — | BR-UMA-209 a BR-UMA-213 | GET /v1/importaciones/{id}/reporte | ImportacionCompletada | UMA-07-T-I-10 |
| **FallbackManager (C-013)** | RF-038, RF-043 | RNF-017, RNF-018, RNF-019 | — | BR-UMA-191, BR-UMA-143 | — | — | UMA-07-T-I-11 |
| **NotificationService (C-014)** | RF-039 a RF-042 | RNF-019 | — | BR-UMA-139 a BR-UMA-142 | SENASA API, Stud Book API | — | UMA-07-T-I-05 |
| **AuditTrailManager (C-015)** | RF-052 a RF-055, RF-067 a RF-072 | RNF-041, RNF-062 | RE-003 | BR-UMA-205 a BR-UMA-213, BR-UMA-220 a BR-UMA-225 | GET /v1/importaciones/{id}/audit-trail | — | UMA-07-T-I-12 |
| **PersistenceManager (C-016)** | RF-047 | RNF-008, RNF-014 | — | — | — | — | UMA-07-T-I-13 |
| **EventPublisher (C-017)** | RF-073 a RF-083 | RNF-051 | — | — | Kafka | Todos | UMA-07-T-I-14 |
| **SealingManager (C-018)** | RF-075 | RNF-062, RNF-063 | — | BR-UMA-135 | KIZUSHI | EventSealed | UMA-07-T-I-15 |
| **CheckpointManager (C-019)** | RF-047 a RF-051 | RNF-014 | — | BR-UMA-200 a BR-UMA-204 | — | — | UMA-07-T-I-16 |
| **ScriptValidator (C-020)** | RF-020 | RNF-036 | RE-004 | BR-UMA-173 | — | — | UMA-07-T-U-06 |
| **ResolutionAssistant (C-021)** | RF-030 | RNF-019 | — | BR-UMA-183 | — | — | UMA-07-T-I-17 |
| **ErrorManager (C-022)** | RF-015, RF-016 | RNF-019 | — | BR-UMA-167 a BR-UMA-169 | — | ErrorDetectado | UMA-07-T-I-18 |
| **StatisticsCalculator (C-023)** | RF-057, RF-058, RF-059 | RNF-001 | — | BR-UMA-210 a BR-UMA-212 | — | — | UMA-07-T-I-19 |
| **LegacyDataParser (C-024)** | RF-009 | RNF-001 | — | BR-UMA-162 | File upload | — | UMA-07-T-U-01 |
| **JobSchedulerService (C-025)** | RF-037, RF-038, RF-043 | RNF-019 | — | BR-UMA-191, BR-UMA-143 | — | ReintentoProgramado | UMA-07-T-I-11 |
| **UMA03Integration (C-026)** | RF-061, RF-062 | RNF-008 | — | BR-UMA-214, BR-UMA-215 | UMA-03 | — | UMA-07-T-I-04 |
| **UMA04Integration (C-027)** | RF-063, RF-064 | RNF-010 | — | BR-UMA-216, BR-UMA-217 | UMA-04 | IdentificadorAsignado | UMA-07-T-I-03 |
| **UMA05Integration (C-028)** | RF-065, RF-066 | RNF-008 | — | BR-UMA-218, BR-UMA-219 | UMA-05 | DuplicadoDetectado | UMA-07-T-I-02 |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-UC07-001: Orchestrator Pattern con ImportacionCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de importación masiva tiene múltiples operaciones (registro, validación, transformación, detección, asignación, persistencia, notificación) con dependencias complejas, incluyendo integración con UMA-03, UMA-04, UMA-05.
- **Decisión**: Usar ImportacionCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-UC07-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación (archivo, mapeo, datos, script) son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión**: Separar en múltiples Validators independientes (FileValidator, MappingConfigurator, DataValidator, ScriptValidator) en lugar de un solo Validator.
- **Consecuencias**:
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-UC07-003: Managers Separados para Cada Operación de Resolución

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de resolución (rollback, fallback, checkpoint, reporte) tienen responsabilidades y validaciones distintas.
- **Decisión**: Modelar cada operación de resolución como un Manager separado (RollbackManager, FallbackManager, CheckpointManager, ReportGenerator).
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 19.4. ADR-RD-UC07-004: File Parser y Data Transformer como Boundaries Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** El parseo de archivos multi-formato y la transformación de datos legacy son procesos complejos con requisitos específicos.
- **Decisión**: Modelar File Parser y Data Transformer como boundaries separados con responsabilidad exclusiva.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Fácil evolución independiente
  - ✅ Reutilización de parsers/transformers
  - ⚠️ Dos boundaries que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita manejo de formatos específicos

### 19.5. ADR-RD-UC07-005: FallbackManager como Control Dedicado para Fallbacks Graceful

- **Estado**: ✅ Accepted
- **Contexto:** UC07 tiene 3 fallbacks específicos: asignación local (UMA-04), detección local (UMA-05), notificación diferida (SENASA).
- **Decisión**: Modelar FallbackManager como control separado con responsabilidad exclusiva de gestionar todos los fallbacks.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento de resiliencia
  - ✅ Continuidad del servicio
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Complejidad de manejo de múltiples fallbacks
  - ⚠️ Necesita monitoring de uso de fallbacks

### 19.6. ADR-RD-UC07-006: ScriptValidator y ResolutionAssistant como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La validación de scripts custom en sandbox y la resolución asistida de duplicados son procesos complejos con requisitos de seguridad y UX específicos.
- **Decisión**: Modelar ScriptValidator y ResolutionAssistant como controls separados con responsabilidad exclusiva.
- **Consecuencias**:
  - ✅ Seguridad de scripts custom
  - ✅ UX optimizada para resolución
  - ✅ Audit trail específico
  - ⚠️ Complejidad de sandbox
  - ⚠️ Overhead de performance
  - ⚠️ Requiere expertise en seguridad

### 19.7. ADR-RD-UC07-007: UMA03Integration, UMA04Integration, UMA05Integration como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** UC07 debe integrarse bidireccionalmente con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados).
- **Decisión**: Modelar UMA03Integration, UMA04Integration, UMA05Integration como controls separados con responsabilidad exclusiva de integración bidireccional.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Integración bidireccional clara
  - ✅ Fácil evolución independiente
  - ⚠️ Tres controls que mantener
  - ⚠️ Requiere coordinación entre ellos
  - ⚠️ Necesita manejo de fallbacks

### 19.8. ADR-RD-UC07-008: BatchProcessor como Control Dedicado para Procesamiento por Lotes

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento de miles/millones de registros requiere división en lotes para control de memoria y performance.
- **Decisión**: Modelar BatchProcessor como control separado con responsabilidad exclusiva de procesamiento por lotes.
- **Consecuencias**:
  - ✅ Control de uso de memoria
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere CheckpointManager
  - ⚠️ Complejidad de manejo de lotes fallidos
  - ⚠️ Necesita monitoring de progreso

### 19.9. ADR-RD-UC07-009: CheckpointManager como Control Dedicado para Recovery

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento asíncrono de grandes volúmenes requiere checkpoints para recovery ante fallos.
- **Decisión**: Modelar CheckpointManager como control separado con responsabilidad exclusiva de gestión de checkpoints.
- **Consecuencias**:
  - ✅ Recovery ante fallos
  - ✅ Progreso preservado
  - ✅ Mejor resiliencia
  - ⚠️ Requiere storage adicional
  - ⚠️ Complejidad de gestión de checkpoints
  - ⚠️ Necesita monitoring de checkpoints

### 19.10. ADR-RD-UC07-010: ErrorManager como Control Dedicado para Gestión de Errores

- **Estado**: ✅ Accepted
- **Contexto:** Los errores detectados durante la importación requieren gestión específica con clasificación, priorización y resolución.
- **Decisión**: Modelar ErrorManager como control separado con responsabilidad exclusiva de gestión de errores.
- **Consecuencias**:
  - ✅ Clasificación de errores
  - ✅ Priorización de resolución
  - ✅ Audit trail específico
  - ⚠️ Requiere UI de gestión
  - ⚠️ Complejidad de manejo de múltiples errores
  - ⚠️ Necesita monitoring de errores

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-UC07-001** | ImportacionCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-UC07-002** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-RD-UC07-003** | Stud Books APIs no disponibles | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-RD-UC07-004** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-RD-UC07-005** | UMA-05 no detecta todos los duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-RD-UC07-006** | UMA-04 no asigna IDs correctamente | 2 | 4 | 8 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-RD-UC07-007** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-RD-UC07-008** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-RD-UC07-009** | Scripts custom maliciosos | 2 | 4 | 8 | Sandbox seguro + validación | Security Lead |
| **RISK-RD-UC07-010** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-RD-UC07-011** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-RD-UC07-012** | Performance degradation por archivo grande | 3 | 3 | 9 | Streaming + chunking + batch processing | Data Architect |
| **RISK-RD-UC07-013** | Resolución manual no se completa en 24h | 3 | 3 | 9 | Escalado automático + alertas | Operations Lead |
| **RISK-RD-UC07-014** | Checkpoint corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-RD-UC07-015** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **DMS** | `:DMS` | Actor lifeline |
| **Admin** | `:Admin` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API Endpoint** | `:API_Endpoint` | Boundary lifeline |
| **File Parser** | `:FileParser` | Boundary lifeline |
| **Data Transformer** | `:DataTransformer` | Boundary lifeline |
| **UMA-05 Interface** | `:UMA05_IF` | Boundary lifeline |
| **UMA-04 Interface** | `:UMA04_IF` | Boundary lifeline |
| **UMA-03 Interface** | `:UMA03_IF` | Boundary lifeline |
| **SENASA Interface** | `:SENASA_IF` | Boundary lifeline |
| **Stud Book Interface** | `:StudBook_IF` | Boundary lifeline |
| **SHUGO Interface** | `:SHUGO_IF` | Boundary lifeline |
| **KIZUSHI Interface** | `:KIZUSHI_IF` | Boundary lifeline |
| **HITO Interface** | `:HITO_IF` | Boundary lifeline |
| **NOTIFY Interface** | `:NOTIFY_IF` | Boundary lifeline |
| **Job Scheduler Interface** | `:Scheduler_IF` | Boundary lifeline |
| **ImportacionCoordinator** | `:ImpCoord` | Control lifeline |
| **AuthenticationValidator** | `:AuthVal` | Control lifeline |
| **AuthorizationValidator** | `:AuthzVal` | Control lifeline |
| **FileValidator** | `:FileVal` | Control lifeline |
| **MappingConfigurator** | `:MapConfig` | Control lifeline |
| **DataValidator** | `:DataVal` | Control lifeline |
| **DuplicateDetector** | `:DupDet` | Control lifeline |
| **IDAssigner** | `:IDAssign` | Control lifeline |
| **BatchProcessor** | `:BatchProc` | Control lifeline |
| **ProgressTracker** | `:ProgTrack` | Control lifeline |
| **RollbackManager** | `:RollbackMgr` | Control lifeline |
| **ReportGenerator** | `:RepGen` | Control lifeline |
| **FallbackManager** | `:FallbackMgr` | Control lifeline |
| **NotificationService** | `:NotifSvc` | Control lifeline |
| **AuditTrailManager** | `:AuditMgr` | Control lifeline |
| **PersistenceManager** | `:PersistMgr` | Control lifeline |
| **EventPublisher** | `:EventPub` | Control lifeline |
| **SealingManager** | `:SealMgr` | Control lifeline |
| **CheckpointManager** | `:CheckMgr` | Control lifeline |
| **ScriptValidator** | `:ScriptVal` | Control lifeline |
| **ResolutionAssistant** | `:ResAssist` | Control lifeline |
| **ErrorManager** | `:ErrorMgr` | Control lifeline |
| **StatisticsCalculator** | `:StatsCalc` | Control lifeline |
| **LegacyDataParser** | `:LegacyParser` | Control lifeline |
| **JobSchedulerService** | `:JobSvc` | Control lifeline |
| **UMA03Integration** | `:UMA03Int` | Control lifeline |
| **UMA04Integration** | `:UMA04Int` | Control lifeline |
| **UMA05Integration** | `:UMA05Int` | Control lifeline |
| **Importacion** | `:Importacion` | Entity lifeline |
| **ImportacionBatch** | `:Batch` | Entity lifeline |
| **ImportacionRegistro** | `:Registro` | Entity lifeline |
| **ImportacionError** | `:Error` | Entity lifeline |
| **ImportacionLog** | `:Log` | Entity lifeline |
| **ImportacionReporte** | `:Reporte` | Entity lifeline |
| **MapeoCampos** | `:Mapeo` | Entity lifeline |
| **TransformacionCustom** | `:Transform` | Entity lifeline |
| **EquinoImportado** | `:EquinoImp` | Entity lifeline |
| **SHUGO IAM** | `:SHUGO_IAM` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |
| **UMA-03** | `:UMA03` | System lifeline |
| **UMA-04** | `:UMA04` | System lifeline |
| **UMA-05** | `:UMA05` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **Stud Books** | `:StudBooks` | System lifeline |
| **Sistemas Legacy** | `:Legacy` | System lifeline |
| **Kafka** | `:Kafka` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| DMS | WebForm | `solicitarImportacion(archivo, mapeo, configuracion)` | Sync |
| WebForm | API | `POST /v1/importaciones/iniciar` | Sync |
| API | ImpCoord | `iniciarImportacion(command, actor)` | Sync |
| ImpCoord | AuthVal | `validateToken(token)` | Sync |
| AuthVal | SHUGO | `introspectToken(token)` | Sync |
| SHUGO | AuthVal | `return Claims` | Reply |
| AuthVal | ImpCoord | `return Result<Claims>` | Reply |
| ImpCoord | AuthzVal | `checkPermission(claims, action)` | Sync |
| AuthzVal | SHUGO | `evaluatePolicies(claims)` | Sync |
| SHUGO | AuthzVal | `return Decision` | Reply |
| AuthzVal | ImpCoord | `return Result<boolean>` | Reply |
| ImpCoord | FileVal | `validateFile(archivo)` | Sync |
| FileVal | FileVal | `validateFormato()` | Self |
| FileVal | FileVal | `validateTamaño()` | Self |
| FileVal | FileVal | `calcularChecksum()` | Self |
| FileVal | ImpCoord | `return Result<ArchivoImportacion>` | Reply |
| ImpCoord | LegacyParser | `parseFile(archivo)` | Sync |
| LegacyParser | FileParser | `parse(archivo)` | Sync |
| FileParser | Legacy | `read(archivo)` | Sync |
| Legacy | FileParser | `return datos crudos` | Reply |
| FileParser | LegacyParser | `return datos estructurados` | Reply |
| LegacyParser | ImpCoord | `return Result<DatosParseados>` | Reply |
| ImpCoord | MapConfig | `configureMapping(mapeo)` | Sync |
| MapConfig | MapConfig | `validateMapping()` | Self |
| MapConfig | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | DataTransformer | `transformData(datos, mapeo, transformacion)` | Sync |
| DataTransformer | ScriptVal | `validateScript(transformacion)` | Sync |
| ScriptVal | Transform | `validarEnSandbox()` | Sync |
| Transform | ScriptVal | `return Result<void>` | Reply |
| ScriptVal | DataTransformer | `return Result<void>` | Reply |
| DataTransformer | DataTransformer | `applyBaseTransformation()` | Self |
| DataTransformer | DataTransformer | `applyCustomTransformation()` | Self |
| DataTransformer | ImpCoord | `return Result<DatosTransformados>` | Reply |
| ImpCoord | DataVal | `validateData(datos)` | Sync |
| DataVal | DataVal | `validateEstructura()` | Self |
| DataVal | DataVal | `validateTipos()` | Self |
| DataVal | DataVal | `validateRangos()` | Self |
| DataVal | DataVal | `validateUnicidad()` | Self |
| DataVal | ImpCoord | `return Result<ResultadoValidacion>` | Reply |
| ImpCoord | DupDet | `detectDuplicates(datos)` | Sync |
| DupDet | UMA05Int | `detectarDuplicados(datos)` | Sync |
| UMA05Int | UMA05 | `detectarDuplicados(datos)` | Sync |
| UMA05 | UMA05Int | `return Result<void>` | Reply |
| UMA05Int | DupDet | `return Result<DuplicadoDetectado[]>` | Reply |
| DupDet | ImpCoord | `return Result<DuplicadoDetectado[]>` | Reply |
| ImpCoord | ResAssist | `suggestResolutions(duplicados)` | Sync |
| ResAssist | ResAssist | `generateSuggestions()` | Self |
| ResAssist | ResAssist | `scoreSuggestions()` | Self |
| ResAssist | ImpCoord | `return Result<SugerenciaResolucion[]>` | Reply |
| DMS | WebForm | `revisarSugerencias()` | Sync |
| WebForm | DMS | `return resoluciones` | Reply |
| DMS | WebForm | `aprobarResoluciones(resoluciones)` | Sync |
| WebForm | API | `POST /v1/importaciones/{id}/duplicados/resolver` | Sync |
| API | ImpCoord | `resolveDuplicates(resoluciones)` | Sync |
| ImpCoord | ResAssist | `applyResolutions(resoluciones)` | Sync |
| ResAssist | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | IDAssign | `assignIDs(datos)` | Sync |
| IDAssign | UMA04Int | `assignIDs(datos)` | Sync |
| UMA04Int | UMA04 | `asignarIDs(datos)` | Sync |
| UMA04 | UMA04Int | `return Result<EquinoImportado[]>` | Reply |
| UMA04Int | IDAssign | `return Result<EquinoImportado[]>` | Reply |
| IDAssign | ImpCoord | `return Result<EquinoImportado[]>` | Reply |
| ImpCoord | BatchProc | `processBatches(datos)` | Sync |
| BatchProc | BatchProc | `processBatch(batch)` | Self |
| BatchProc | CheckMgr | `saveCheckpoint(batch)` | Sync |
| CheckMgr | BatchProc | `return Result<void>` | Reply |
| BatchProc | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | PersistMgr | `persistData(datos)` | Sync |
| PersistMgr | Importacion | `save()` | Sync |
| Importacion | PersistMgr | `return Importacion` | Reply |
| PersistMgr | Batch | `save()` | Sync |
| Batch | PersistMgr | `return ImportacionBatch` | Reply |
| PersistMgr | Registro | `save()` | Sync |
| Registro | PersistMgr | `return ImportacionRegistro` | Reply |
| PersistMgr | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | UMA03Int | `registerGenealogy(datos)` | Sync |
| UMA03Int | UMA03 | `registrarGenealogia(datos)` | Sync |
| UMA03 | UMA03Int | `return Result<void>` | Reply |
| UMA03Int | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | UMA03Int | `regularizeEquinos(equinos)` | Sync |
| UMA03Int | UMA03 | `regularizarEquinos(equinos)` | Sync |
| UMA03 | UMA03Int | `return Result<void>` | Reply |
| UMA03Int | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | EventPub | `publishEvents(events)` | Sync |
| EventPub | Kafka | `publish(topic, key, value)` | Async |
| Kafka | EventPub | `return ack` | Async |
| EventPub | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | SealMgr | `sealEvents(events)` | Sync |
| SealMgr | SealMgr | `calculateSHA512(event)` | Self |
| SealMgr | SealMgr | `signWithEd25519(hash)` | Self |
| SealMgr | SealMgr | `signWithMLDSA65(hash)` | Self |
| SealMgr | KIZUSHI | `getTimestamp(hash)` | Sync |
| KIZUSHI | SealMgr | `return Timestamp` | Reply |
| SealMgr | SealMgr | `createLTVArchive(hash, signatures, timestamp)` | Self |
| SealMgr | KIZUSHI | `storeInWORM(archive)` | Sync |
| KIZUSHI | SealMgr | `return ltv_archive_ref` | Reply |
| SealMgr | ImpCoord | `return Result<LTVArchive>` | Reply |
| ImpCoord | NotifSvc | `notifyStakeholders(importacion)` | Sync |
| NotifSvc | NOTIFY | `notifyDMS()` | Async |
| NOTIFY | NotifSvc | `return ack` | Async |
| NotifSvc | NOTIFY | `notifyAdmin()` | Async |
| NOTIFY | NotifSvc | `return ack` | Async |
| NotifSvc | SENASA | `notifySENASA()` | Sync |
| SENASA | NotifSvc | `return confirmation` | Reply |
| NotifSvc | StudBooks | `notifyStudBooks()` | Sync |
| StudBooks | NotifSvc | `return confirmation` | Reply |
| NotifSvc | ImpCoord | `return Result<void>` | Reply |
| ImpCoord | RepGen | `generateReport(importacion)` | Sync |
| RepGen | StatsCalc | `calculateStatistics(importacion)` | Sync |
| StatsCalc | RepGen | `return Result<EstadisticasImportacion>` | Reply |
| RepGen | ImpCoord | `return Result<ImportacionReporte>` | Reply |
| ImpCoord | API | `return ImportacionResponse` | Sync |
| API | WebForm | `return 202 + job_id + reporte details` | Sync |
| WebForm | DMS | `showConfirmation("Importación iniciada")` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **F-001** | par | Transformación en paralelo | DataTransformer, ScriptVal |
| **F-002** | par | Sellado criptográfico en paralelo | SealMgr |
| **F-003** | par | Notificaciones en paralelo | NotifSvc, NOTIFY, SENASA, StudBooks |
| **F-004** | par | Procesamiento de lotes en paralelo | BatchProc |
| **F-005** | alt | UMA-04 disponible / no disponible | IDAssign, UMA04Int, FallbackMgr |
| **F-006** | alt | UMA-05 disponible / no disponible | DupDet, UMA05Int, FallbackMgr |
| **F-007** | alt | SENASA disponible / no disponible | NotifSvc, SENASA, FallbackMgr |
| **F-008** | alt | Stud Books disponible / no disponible | NotifSvc, StudBooks, FallbackMgr |
| **F-009** | alt | KIZUSHI disponible / no disponible | SealMgr, KIZUSHI, FallbackMgr |
| **F-010** | alt | Script seguro / malicioso | ScriptVal, Transform |
| **F-011** | loop | Para cada lote | BatchProc, CheckMgr |
| **F-012** | loop | Para cada reintento | JobSvc, SENASA |
| **F-013** | loop | Para cada reintento | JobSvc, StudBooks |
| **F-014** | loop | Para cada reintento | JobSvc, KIZUSHI |
| **F-015** | break | Error de BD | PersistMgr |
| **F-016** | break | Error de autenticación | AuthVal |
| **F-017** | break | Error de autorización | AuthzVal |
| **F-018** | break | Error de validación | FileVal, MapConfig, DataVal |
| **F-019** | break | Error de archivo | FileParser |
| **F-020** | break | Error de transformación | DataTransformer |
| **F-021** | critical | Transacción ACID | PersistMgr |
| **F-022** | opt | Notificación a SENASA | NotifSvc, SENASA |
| **F-023** | opt | Notificación a stud books | NotifSvc, StudBooks |
| **F-024** | opt | Transformación custom | ScriptVal, Transform |
| **F-025** | opt | Resolución manual | ResAssist |
| **F-026** | opt | Dry-run mode | ImpCoord, RepGen |
| **F-027** | opt | Importación incremental | ImpCoord, BatchProc |
| **F-028** | opt | Rollback | RollbackMgr, PersistMgr |
| **F-029** | opt | Pausar/reanudar | ImpCoord, BatchProc |
| **F-030** | opt | Cancelar | ImpCoord, BatchProc |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-07) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | Actividades mapeadas a componentes |
| `04_Initial_Domain_Model.md` (UMA-07) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-07) | Estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en datos legacy |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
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
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del Robustness Diagram con 14 Boundaries, 28 Controls, 9 Entities, 14 Value Objects, 13 actores, reglas BCE validadas, 3 matrices de trazabilidad, 8 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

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
- **Anexo M:** ISO 11784/11785 Standard
- **Anexo N:** UELN Standard (WAHO)
- **Anexo O:** SENASA Resolución 211/2019
- **Anexo P:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Q:** GDPR Art. 25 - Privacy by Design
- **Anexo R:** GDPR - Protección de Datos
- **Anexo S:** ISO 27001 - Gestión de Seguridad
- **Anexo T:** SOC 2 Type II - Controles de Seguridad
- **Anexo U:** Lista de Formatos Legacy Soportados
- **Anexo V:** Templates de Mapeo de Campos Predefinidos
- **Anexo W:** Ejemplos de Transformación Custom
- **Anexo X:** Procedimiento de Resolución Asistida
- **Anexo Y:** Procedimiento de Rollback Transaccional
- **Anexo Z:** Procedimiento de Recuperación ante Fallos
- **Anexo AA:** Procedimiento de Notificación Diferida
- **Anexo AB:** Procedimiento de Asignación Local de IDs
- **Anexo AC:** Procedimiento de Detección Local de Duplicados

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño de la migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-07. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>