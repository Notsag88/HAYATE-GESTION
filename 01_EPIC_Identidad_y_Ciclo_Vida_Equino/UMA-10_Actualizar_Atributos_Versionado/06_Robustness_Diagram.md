# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
> **Mermaid Version:** 11.x (flowchart con subgraphs para BCE, sequenceDiagram nativo)  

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

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-10: Actualizar Atributos con Versionado**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **Versionado temporal explícito** con `valid_from` y `valid_to`.
- **Almacenamiento Snapshot + Delta** para optimización.
- **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos).
- **Firma digital obligatoria** para atributos clínicos críticos.
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI.
- **Sincronización eventual** con UMA-15 (perfil), UMA-17 (pasaporte) y SENASA.
- **Detección de anomalías y tendencias** mediante ML.
- **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation).
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16 y 20.

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design.
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras.
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos.
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación.
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados.
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases.
7. **Documentar responsabilidades**: De cada componente del sistema.
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson.
9. **Modelar validación multi-nivel**: Componentes específicos para rangos, unidades y coherencia.
10. **Modelar sincronización asíncrona**: Componentes para integración con UMA-15/17/SENASA.
11. **Modelar detección ML**: Componentes para anomalías y tendencias.
12. **Modelar exportación clínica**: Componentes para HL7 FHIR.
13. **Modelar protección especial**: De datos clínicos sensibles (GDPR Art. 5, 7, 16, 20).

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE.
- ✅ **14 componentes Boundary** (interfaces de usuario, API, sistemas de validación, APIs externas).
- ✅ **21 componentes Control** (coordinadores de lógica de negocio).
- ✅ **6 componentes Entity** (aggregate root, entidades, VOs relacionados).
- ✅ **12 componentes Value Object** (tipos, estados, identificadores).
- ✅ **10 actores** (3 primarios, 7 secundarios).
- ✅ **Reglas de conexión BCE** validadas.
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados).
- ✅ **4 flujos de interacción** principales (uno por cada operación clave).
- ✅ **Consideraciones de seguridad, privacidad, performance y éticas**.
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos del diagrama.
- ✅ **15 riesgos** específicos.
- ✅ **Evolución** hacia el diagrama de secuencia.

### 1.4. No Alcance

- ❌ Diagrama de secuencia detallado (→ `07_Sequence_Diagram.md`).
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`).
- ❌ Implementación de código (→ repositorio).
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-10) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-10) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-10) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-10) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/04/06/08/09) | **Integración bidireccional**: validación de equinos, UMA-15, UMA-17 |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 5, 7, 16, 20) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC10 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Veterinario, Coordinador, Propietario |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebFormAtributos, APIEndpoint, ValidadorAtributos |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | AtributoCoordinator, GestorVersiones |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | AtributoVersionado, Version, Snapshot |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC10 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Veterinario → WebFormAtributos |
| **R2** | Boundary → Control | ✅ WebFormAtributos → AtributoCoordinator |
| **R3** | Control → Entity | ✅ AtributoCoordinator → AtributoVersionado |
| **R4** | Control → Control | ✅ AtributoCoordinator → ValidadorAtributos |
| **R5** | Entity → Entity | ✅ AtributoVersionado → Version |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC10 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC10 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC10 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC10 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC10 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC10 |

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
| **RD11** | **Clinical-Aware** | Procesos clínicos modelados explícitamente |
| **RD12** | **Temporal-Aware** | Versionado y consultas "as of date" |
| **RD13** | **Validation-Aware** | Validaciones multi-nivel modeladas |
| **RD14** | **Async-Processing-Aware** | Sincronización eventual con fallback |
| **RD15** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **RD16** | **Signature-Aware** | Firma digital para atributos críticos |
| **RD17** | **ML-Aware** | Detección de anomalías y tendencias |
| **RD18** | **Export-Aware** | Exportación en HL7 FHIR R4 |
| **RD19** | **Regulatory-Aware** | Cumplimiento con HL7 FHIR, UCUM, SENASA, Ley 14.346 |
| **RD20** | **Privacy-Aware** | Protección de datos clínicos (GDPR Art. 5, 7, 16, 20) |
| **RD21** | **Graceful Fallback** | Fallbacks graceful modelados |
| **RD22** | **Bidirectional Integration** | Integración con UMA-15, UMA-17, SENASA |
| **RD23** | **Snapshot-Delta-Aware** | Optimización de storage |
| **RD24** | **History-Preservation** | Preservación de historial inmutable |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Veterinario`, `Coordinador` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormAtributos`, `APIEndpoint`, `ValidadorAtributos` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `AtributoCoordinator`, `GestorVersiones` |
| **Entity** | Sustantivo de dominio | `AtributoVersionado`, `Version`, `Snapshot` |
| **Value Object** | Sustantivo de dominio | `ValorAtributo`, `UnidadMedida` |
| **Message** | verbo + sustantivo (camelCase) | `crearVersion()`, `validarRango()` |
| **Parameter** | nombre: Tipo | `valor: ValorAtributo`, `unidad: UnidadMedida` |
| **Return** | `return Result<Tipo>` | `return Result<Version>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (UMA-15, UMA-17, SENASA, KIZUSHI, HL7) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: HL7/UCUM/SENASA] [ETH: GDPR Art. X]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Robustness Diagram en el Flujo de Diseño

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Analisis["Analisis"]
        Req["Requirements\nSpecification"]
        UC["Use Case\nDiagram"]
        Act["Activity\nDiagram"]
    end

    subgraph Diseno["Diseno"]
        DM["Domain Model\n(Initial)"]
        SM["State Machine\nDiagram"]
        RD["Robustness\nDiagram"]
        SD["Sequence\nDiagram"]
        CD["Final Class\nDesign"]
    end

    subgraph Implementacion["Implementacion"]
        Code["Codigo\nTypeScript"]
        Tests["Tests\nUnit/Int/E2E"]
    end

    Req --> UC
    UC --> Act
    Act --> DM
    DM --> SM
    SM --> RD
    RD --> SD
    SD --> CD
    CD --> Code
    Code --> Tests

    classDef analysis fill:#3498db,stroke:#2980b9,color:#fff
    classDef design fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef impl fill:#e67e22,stroke:#d35400,color:#fff

    class Req,UC,Act analysis
    class DM,SM,RD,SD,CD design
    class Code,Tests impl
```

### 4.2. Evolución desde el Modelo de Dominio Inicial

| Elemento en `04_Initial_Domain_Model.md` | Evolución en Robustness Diagram |
|------------------------------------------|--------------------------------|
| **Aggregate Root: AtributoVersionado** | → Entity `AtributoVersionado` + Control `AtributoCoordinator` |
| **Entity: Version** | → Entity `Version` + Control `GestorVersiones` |
| **Entity: Snapshot** | → Entity `Snapshot` + Control `GestorSnapshots` |
| **Entity: Delta** | → Entity `Delta` + Control `GestorDeltas` |
| **Entity: AlertaAnomalia** | → Entity `AlertaAnomalia` + Control `DetectorAnomalias` |
| **Entity: AlertaTendencia** | → Entity `AlertaTendencia` + Control `DetectorTendencias` |
| **VO: ValorAtributo** | → VO `ValorAtributo` + Control `ValidadorAtributos` |
| **VO: UnidadMedida** | → VO `UnidadMedida` + Control `ValidadorAtributos` |
| **VO: RangoValido** | → VO `RangoValido` + Control `ValidadorAtributos` |
| **VO: PeriodoVigencia** | → VO `PeriodoVigencia` + Control `ValidadorAtributos` |
| **VO: FirmaDigital** | → VO `FirmaDigital` + Control `FirmaDigitalValidator` |
| **VO: Justificacion** | → VO `Justificacion` + Control `GestorJustificaciones` |
| **VO: AuditEntry** | → VO `AuditEntry` + Control `AuditTrailManager` |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |
| **VO: ConfiguracionUmbrales** | → VO `ConfiguracionUmbrales` + Control `DetectorAnomalias` |
| **VO: PatronTendencia** | → VO `PatronTendencia` + Control `DetectorTendencias` |
| **VO: FHIRBundle** | → VO `FHIRBundle` + Control `FHIRConverter` |
| **VO: ExportFormat** | → VO `ExportFormat` + Control `ExportadorHistorial` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|------------------|-------------------------------|
| **Boundaries** | 12 | **14** (+ RangoUI, UnidadUI, FirmaDigitalUI, HistorialUI, AlertaUI, ExportUI, UMA15_IF, UMA17_IF, SENASA_IF, KIZUSHI_IF, HL7_IF) |
| **Controls** | 18 | **21** (+ AtributoCoordinator, ValidadorAtributos, GestorVersiones, GestorSnapshots, GestorDeltas, GestorAlertas, DetectorAnomalias, DetectorTendencias, SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorHistorial, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter) |
| **Entities** | 6 | **6** (+ AtributoVersionado, Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia) |
| **Value Objects** | 10 | **12** (+ ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat) |
| **Actors** | 5 | **10** (+ Veterinario, Coordinador, Propietario, ValidadorAtributos, UMA-15, UMA-17, KIZUSHI, SENASA, HL7, Detector) |
| **Validation Components** | 3 | **4** (ValidadorAtributos, GestorRangos, GestorUnidades, FirmaDigitalValidator) |
| **ML Components** | 0 | **2** (DetectorAnomalias, DetectorTendencias) |
| **Async Components** | 2 | **4** (SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, JobScheduler) |
| **Security Components** | 4 | **5** (FirmaDigitalValidator, GestorJustificaciones, SealingManager, AuditTrailManager, FHIRConverter) |
| **Audit Components** | 2 | **2** (AuditTrailManager, GestorVersiones) |
| **Fallback Components** | 1 | **1** (FallbackManager con UMA-15/17/SENASA fallback) |
| **Export Components** | 0 | **1** (ExportadorHistorial con HL7 FHIR) |
| **Reconciliation Components** | 1 | **1** (ReconciliationService) |
| **Bidirectional Integration** | Sí | **Sí** (UMA-15, UMA-17, SENASA) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
flowchart TB
    %% ===== ACTORES PRIMARIOS =====
    Veterinario(("Veterinario"))
    Coordinador(("Coordinador"))
    Propietario(("Propietario"))

    %% ===== ACTORES SECUNDARIOS =====
    ValidadorAtributos[["Validador\nAtributos"]]
    UMA15[["UMA-15\nPerfil Integral"]]
    UMA17[["UMA-17\nPasaporte Vida"]]
    KIZUSHI[["KIZUSHI\nAudit + PQC + LTV"]]
    SENASA[["SENASA\nRegulador"]]
    HL7[["HL7 FHIR\nClinico Externo"]]
    DetectorML[["Detector\nAnomalias ML"]]

    %% ===== BOUNDARIES =====
    subgraph Boundaries["Boundaries (Interfaces)"]
        WebForm["WebForm\nAtributos"]
        API["API Endpoint\n/v1/atributos/*"]
        RangoUI["Rango\nUI"]
        UnidadUI["Unidad\nUI"]
        FirmaUI["Firma Digital\nUI"]
        HistorialUI["Historial\nUI"]
        AlertaUI["Alerta\nUI"]
        ExportUI["Export\nUI"]
        UMA15_IF["UMA-15\nInterface"]
        UMA17_IF["UMA-17\nInterface"]
        SENASA_IF["SENASA\nInterface"]
        KIZUSHI_IF["KIZUSHI\nInterface"]
        HL7_IF["HL7\nInterface"]
        Detector_IF["Detector\nInterface"]
    end

    %% ===== CONTROLS =====
    subgraph Controls["Controls (Coordinadores)"]
        AtributoCoord["Atributo\nCoordinator"]
        ValAtributos["Validador\nAtributos"]
        GestorVersiones["Gestor\nVersiones"]
        GestorSnapshots["Gestor\nSnapshots"]
        GestorDeltas["Gestor\nDeltas"]
        GestorAlertas["Gestor\nAlertas"]
        DetectorAnomalias["Detector\nAnomalias"]
        DetectorTendencias["Detector\nTendencias"]
        SyncUMA15["Sincronizador\nUMA-15"]
        SyncUMA17["Sincronizador\nUMA-17"]
        NotifSENASA["Notificador\nSENASA"]
        AuditMgr["Audit Trail\nManager"]
        EventPub["Event\nPublisher"]
        SealMgr["Sealing\nManager"]
        FirmaVal["Firma Digital\nValidator"]
        Exportador["Exportador\nHistorial"]
        FallbackMgr["Fallback\nManager"]
        JobSched["Job\nScheduler"]
        Reconciliation["Reconciliation\nService"]
        FHIRConv["FHIR\nConverter"]
    end

    %% ===== ENTITIES =====
    subgraph Entities["Entities (Dominio)"]
        Atributo["AtributoVersionado\n(Aggregate Root)"]
        Version["Version"]
        Snapshot["Snapshot"]
        Delta["Delta"]
        AlertaAnom["AlertaAnomalia"]
        AlertaTend["AlertaTendencia"]
    end

    %% ===== VALUE OBJECTS =====
    subgraph ValueObjects["Value Objects"]
        ValorAtr["ValorAtributo"]
        UnidadMed["UnidadMedida"]
        RangoVal["RangoValido"]
        PeriodoVig["PeriodoVigencia"]
        FirmaDig["FirmaDigital"]
        Justif["Justificacion"]
        AuditEntry["AuditEntry"]
        FirmaHib["FirmaHibrida"]
        ConfigUmb["ConfigUmbrales"]
        PatronTend["PatronTendencia"]
        FHIRBundle["FHIRBundle"]
        ExportFmt["ExportFormat"]
    end

    %% ===== RELACIONES ACTOR -> BOUNDARY =====
    Veterinario --> WebForm
    Veterinario --> API
    Veterinario --> FirmaUI
    Veterinario --> HistorialUI
    Veterinario --> AlertaUI
    Veterinario --> ExportUI

    Coordinador --> WebForm
    Coordinador --> API
    Coordinador --> HistorialUI
    Coordinador --> AlertaUI

    Propietario --> WebForm
    Propietario --> API
    Propietario --> HistorialUI
    Propietario --> ExportUI

    ValidadorAtributos --> RangoUI
    ValidadorAtributos --> UnidadUI
    UMA15 --> UMA15_IF
    UMA17 --> UMA17_IF
    SENASA --> SENASA_IF
    KIZUSHI --> KIZUSHI_IF
    HL7 --> HL7_IF
    DetectorML --> Detector_IF

    %% ===== RELACIONES BOUNDARY -> CONTROL =====
    WebForm --> AtributoCoord
    API --> AtributoCoord
    RangoUI --> ValAtributos
    UnidadUI --> ValAtributos
    FirmaUI --> FirmaVal
    HistorialUI --> GestorVersiones
    AlertaUI --> GestorAlertas
    ExportUI --> Exportador
    UMA15_IF --> SyncUMA15
    UMA17_IF --> SyncUMA17
    SENASA_IF --> NotifSENASA
    KIZUSHI_IF --> AuditMgr
    KIZUSHI_IF --> SealMgr
    HL7_IF --> FHIRConv
    Detector_IF --> DetectorAnomalias
    Detector_IF --> DetectorTendencias

    %% ===== RELACIONES CONTROL -> CONTROL =====
    AtributoCoord --> ValAtributos
    AtributoCoord --> GestorVersiones
    AtributoCoord --> GestorSnapshots
    AtributoCoord --> GestorDeltas
    AtributoCoord --> GestorAlertas
    AtributoCoord --> SyncUMA15
    AtributoCoord --> SyncUMA17
    AtributoCoord --> NotifSENASA
    AtributoCoord --> AuditMgr
    AtributoCoord --> EventPub
    AtributoCoord --> SealMgr
    AtributoCoord --> FirmaVal
    AtributoCoord --> Exportador
    AtributoCoord --> FallbackMgr
    AtributoCoord --> FHIRConv

    GestorVersiones --> GestorSnapshots
    GestorVersiones --> GestorDeltas
    GestorAlertas --> DetectorAnomalias
    GestorAlertas --> DetectorTendencias
    SyncUMA15 --> FallbackMgr
    SyncUMA17 --> FallbackMgr
    NotifSENASA --> FallbackMgr
    FallbackMgr --> JobSched
    JobSched --> Reconciliation
    Reconciliation --> SyncUMA15
    Reconciliation --> SyncUMA17
    Exportador --> FHIRConv

    %% ===== RELACIONES CONTROL -> ENTITY =====
    AtributoCoord --> Atributo
    GestorVersiones --> Version
    GestorSnapshots --> Snapshot
    GestorDeltas --> Delta
    GestorAlertas --> AlertaAnom
    GestorAlertas --> AlertaTend

    %% ===== RELACIONES ENTITY -> ENTITY =====
    Atributo --> Version
    Version --> Snapshot
    Version --> Delta
    Atributo --> AlertaAnom
    Atributo --> AlertaTend

    %% ===== RELACIONES ENTITY -> VALUE OBJECT =====
    Atributo --> ValorAtr
    Atributo --> UnidadMed
    Atributo --> RangoVal
    Atributo --> PeriodoVig
    Version --> FirmaDig
    Version --> Justif
    Version --> AuditEntry
    AuditEntry --> FirmaHib
    AlertaAnom --> ConfigUmb
    AlertaTend --> PatronTend
    Exportador --> FHIRBundle
    Exportador --> ExportFmt

    %% ===== RELACIONES CONTROL -> ACTOR (sistemas) =====
    FirmaVal --> KIZUSHI
    AuditMgr --> KIZUSHI
    SealMgr --> KIZUSHI
    SyncUMA15 --> UMA15
    SyncUMA17 --> UMA17
    NotifSENASA --> SENASA
    FHIRConv --> HL7
    DetectorAnomalias --> DetectorML
    DetectorTendencias --> DetectorML

    %% ===== ESTILOS =====
    classDef actorPrimary fill:#3498db,stroke:#2980b9,color:#fff
    classDef actorSecondary fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef boundary fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef control fill:#e67e22,stroke:#d35400,color:#fff
    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef valueObject fill:#f39c12,stroke:#d35400,color:#fff

    class Veterinario,Coordinador,Propietario actorPrimary
    class ValidadorAtributos,UMA15,UMA17,KIZUSHI,SENASA,HL7,DetectorML actorSecondary
    class WebForm,API,RangoUI,UnidadUI,FirmaUI,HistorialUI,AlertaUI,ExportUI,UMA15_IF,UMA17_IF,SENASA_IF,KIZUSHI_IF,HL7_IF,Detector_IF boundary
    class AtributoCoord,ValAtributos,GestorVersiones,GestorSnapshots,GestorDeltas,GestorAlertas,DetectorAnomalias,DetectorTendencias,SyncUMA15,SyncUMA17,NotifSENASA,AuditMgr,EventPub,SealMgr,FirmaVal,Exportador,FallbackMgr,JobSched,Reconciliation,FHIRConv control
    class Atributo,Version,Snapshot,Delta,AlertaAnom,AlertaTend entity
    class ValorAtr,UnidadMed,RangoVal,PeriodoVig,FirmaDig,Justif,AuditEntry,FirmaHib,ConfigUmb,PatronTend,FHIRBundle,ExportFmt valueObject
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 3 | Veterinario, Coordinador, Propietario |
| **Actores Secundarios** | 7 | ValidadorAtributos, UMA-15, UMA-17, KIZUSHI, SENASA, HL7, DetectorML |
| **Boundaries** | 14 | WebForm, API, RangoUI, UnidadUI, FirmaUI, HistorialUI, AlertaUI, ExportUI, UMA15_IF, UMA17_IF, SENASA_IF, KIZUSHI_IF, HL7_IF, Detector_IF |
| **Controls** | 21 | AtributoCoordinator, ValidadorAtributos, GestorVersiones, GestorSnapshots, GestorDeltas, GestorAlertas, DetectorAnomalias, DetectorTendencias, SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorHistorial, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter |
| **Entities** | 6 | AtributoVersionado, Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia |
| **Value Objects** | 12 | ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat |
| **TOTAL** | **63** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory/Ethics |
|----|----------|------|-----------------|-----------|-----|-------------------|
| **B-001** | WebForm Atributos | UI Web | Veterinario/Coordinador | HTTPS + WebSocket | < 200ms render | GDPR Art. 5 |
| **B-002** | API Endpoint /v1/atributos/* | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-003** | Rango UI | UI Component | Sistema | Internal | < 100ms | UCUM |
| **B-004** | Unidad UI | UI Component | Sistema | Internal | < 100ms | UCUM |
| **B-005** | Firma Digital UI | UI Component | Sistema | Internal | < 500ms | — |
| **B-006** | Historial UI | UI Component | Sistema | Internal | < 300ms | — |
| **B-007** | Alerta UI | UI Component | Sistema | Internal | < 200ms | — |
| **B-008** | Export UI | UI Component | Sistema | Internal | < 1000ms | HL7 FHIR |
| **B-009** | UMA-15 Interface | REST | Sistema | HTTPS + JWT | < 500ms | — |
| **B-010** | UMA-17 Interface | REST | Sistema | HTTPS + JWT | < 500ms | — |
| **B-011** | SENASA Interface | REST | Sistema | HTTPS + JWT | < 2000ms | SENASA Res. 211/2019 |
| **B-012** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 500ms | RFC 3126, RFC 3161 |
| **B-013** | HL7 Interface | FHIR REST | Sistema | HTTPS + FHIR | < 1000ms | HL7 FHIR R4 |
| **B-014** | Detector Interface | Internal API | Sistema | Internal | < 500ms | — |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Atributos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para gestión de atributos versionados |
| **Actor Principal** | Veterinario, Coordinador, Propietario |
| **Flujo** | Registro de atributos + consulta historial + alertas + exportación |
| **Características** | Validación en tiempo real, timeline interactivo, firma digital, conversión de unidades |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para sincronización) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-008, RF-015, RF-019, RF-020 |
| **RNFs Relacionados** | RNF-011, RNF-012, RNF-013 |
| **Ética** | GDPR Art. 5 (minimización de datos) |

**Interacciones:**

```
Veterinario → WebForm: crearVersion(valor, unidad, justificacion)
WebForm → AtributoCoordinator: submit(command)
AtributoCoordinator → WebForm: return Result<Response>
WebForm → Veterinario: mostrarConfirmacion("Versión creada")
```

---

#### **B-003: Rango UI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Component |
| **Responsabilidad** | Mostrar rangos válidos por especie/raza/edad |
| **Actor Principal** | Sistema (invocado por WebForm/API) |
| **Flujo** | Consultar rango → Mostrar rango válido → Validar entrada |
| **Características** | Rangos dinámicos por especie/raza/edad, feedback inmediato |
| **Protocolo** | Internal |
| **SLA** | < 100ms |
| **Fallback** | Error si rango no configurado |
| **RFs Relacionados** | RF-009 |
| **RNFs Relacionados** | RNF-005 |
| **Regulatory** | UCUM |

---

#### **B-008: Export UI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Component |
| **Responsabilidad** | Exportar historial en formatos estándar |
| **Actor Principal** | Sistema (invocado por Veterinario/Coordinador/Propietario) |
| **Flujo** | Seleccionar formato → Generar archivo → Descargar |
| **Características** | Soporte PDF, JSON, HL7 FHIR, firmas PQC visibles |
| **Protocolo** | Internal |
| **SLA** | < 1000ms |
| **Fallback** | Error si formato no soportado |
| **RFs Relacionados** | RF-007, RF-025 |
| **RNFs Relacionados** | RNF-013 |
| **Regulatory** | HL7 FHIR R4, GDPR Art. 20 |

---

### 6.3. Boundaries Específicos de UC10

| Boundary | Especificidad UC10 | Descripción |
|----------|-------------------|-------------|
| **Rango UI** | Única | Componente UI para rangos por especie/raza/edad |
| **Unidad UI** | Única | Componente UI para conversión de unidades UCUM |
| **Firma Digital UI** | Única | Componente UI para firma digital del veterinario |
| **Historial UI** | Única | Componente UI para timeline de versiones |
| **Alerta UI** | Única | Componente UI para gestión de alertas ML |
| **Export UI** | Única | Componente UI para exportación HL7 FHIR |
| **UMA-15 Interface** | Única | Interface REST para sincronización con perfil |
| **UMA-17 Interface** | Única | Interface REST para sincronización con pasaporte |
| **SENASA Interface** | Única | Interface REST para notificación regulatoria |
| **HL7 Interface** | Única | Interface FHIR REST para intercambio clínico |
| **Detector Interface** | Única | Interface para detector de anomalías y tendencias ML |

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory/Ethics |
|----|---------|-----------------|-----|------------------|-------------------|
| **C-001** | AtributoCoordinator | Coordina todas las operaciones de gestión de atributos | < 2000ms total | RF-001 a RF-026 | HL7 FHIR, UCUM, SENASA, Ley 14.346 |
| **C-002** | ValidadorAtributos | Valida rangos, unidades, coherencia temporal y entre atributos | < 200ms | RF-009 a RF-013 | UCUM |
| **C-003** | GestorVersiones | Gestiona ciclo de vida de versiones | < 300ms | RF-001, RF-006 | — |
| **C-004** | GestorSnapshots | Gestiona snapshots de primera versión | < 100ms | RF-018 | — |
| **C-005** | GestorDeltas | Gestiona deltas de versiones posteriores | < 100ms | RF-018 | — |
| **C-006** | GestorAlertas | Gestiona alertas clínicas | < 200ms | RF-019, RF-020 | — |
| **C-007** | DetectorAnomalias | Detecta cambios anómalos con ML | < 500ms | RF-019 | — |
| **C-008** | DetectorTendencias | Detecta tendencias significativas con ML | < 500ms | RF-020 | — |
| **C-009** | SincronizadorUMA15 | Sincroniza con perfil integral | < 500ms | RF-023 | — |
| **C-010** | SincronizadorUMA17 | Sincroniza con pasaporte de vida | < 500ms | RF-024 | — |
| **C-011** | NotificadorSENASA | Notifica cambios críticos a SENASA | < 2000ms | RF-021 | SENASA Res. 211/2019 |
| **C-012** | AuditTrailManager | Gestiona audit trail inmutable | < 500ms | RF-015 | ISO 27001 A.12 |
| **C-013** | EventPublisher | Publica eventos de dominio | < 20ms | RF-015 | — |
| **C-014** | SealingManager | Sella eventos con PQC + LTV | < 500ms | RF-015 | RFC 3126, RFC 3161 |
| **C-015** | FirmaDigitalValidator | Valida firma digital del veterinario | < 200ms | RF-014 | — |
| **C-016** | ExportadorHistorial | Exporta historial en formatos estándar | < 1000ms | RF-007, RF-025 | HL7 FHIR R4 |
| **C-017** | FallbackManager | Gestiona fallbacks graceful | < 100ms | RF-026 | — |
| **C-018** | JobScheduler | Programa jobs de reintento | < 100ms | RF-026 | — |
| **C-019** | ReconciliationService | Reconcilia datos con sistemas externos | < 5000ms | RF-026 | — |
| **C-020** | FHIRConverter | Convierte datos a formato HL7 FHIR | < 500ms | RF-025 | HL7 FHIR R4 |
| **C-021** | GestorJustificaciones | Gestiona justificaciones cifradas | < 200ms | RF-016 | GDPR Art. 5, 7 |

### 7.2. Descripción Detallada de Controls

#### **C-001: AtributoCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones de gestión de atributos |
| **Dependencias** | C-002 a C-021, B-001 a B-014 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-012 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-026 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-015 (todos) |
| **Regulatory** | HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16, 20 |

**Métodos públicos:**

```typescript
class AtributoCoordinator {
  async crearVersion(command: CrearVersionCommand, actor: ActorContext): Promise<Result<VersionResponse, Error>>;
  async consultarVersionActual(atributoId: UUID, actor: ActorContext): Promise<Result<VersionResponse, Error>>;
  async consultarHistorial(atributoId: UUID, actor: ActorContext): Promise<Result<HistorialResponse, Error>>;
  async consultarAsOfDate(atributoId: UUID, fecha: DateTime, actor: ActorContext): Promise<Result<VersionResponse, Error>>;
  async compararVersiones(atributoId: UUID, versionId1: UUID, versionId2: UUID, actor: ActorContext): Promise<Result<ComparacionResponse, Error>>;
  async restaurarVersion(atributoId: UUID, versionId: UUID, command: RestaurarVersionCommand, actor: ActorContext): Promise<Result<VersionResponse, Error>>;
  async exportarHistorial(atributoId: UUID, formato: FormatoExportacionEnum, rangoFechas: PeriodoVigencia, actor: ActorContext): Promise<Result<ExportFile, Error>>;
  async actualizarMasivo(equinoId: UUID, command: ActualizacionMasivaCommand, actor: ActorContext): Promise<Result<ActualizacionMasivaResponse, Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateFirmaDigital(firma: FirmaDigital): Promise<Result<boolean, Error>>;
  private async validateJustificacion(justificacion: string): Promise<Result<boolean, Error>>;
  private async validateRango(valor: ValorAtributo, rango: RangoValido): Promise<Result<boolean, Error>>;
  private async validateUnidad(unidad: UnidadMedida, tipoAtributo: TipoAtributoEnum): Promise<Result<boolean, Error>>;
  private async validateCoherenciaTemporal(periodo: PeriodoVigencia): Promise<Result<boolean, Error>>;
  private async validateCoherenciaEntreAtributos(atributos: AtributoVersionado[]): Promise<Result<boolean, Error>>;
  private async crearNuevaVersion(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, validFrom: DateTime, actor: ActorContext, firmaDigital: FirmaDigital | null, justificacion: Justificacion | null): Promise<Result<Version, Error>>;
  private async cerrarVersionAnterior(version: Version, validTo: DateTime): Promise<Result<void, Error>>;
  private async almacenarSnapshotODelta(version: Version): Promise<Result<void, Error>>;
  private async persistData(atributo: AtributoVersionado): Promise<Result<void, Error>>;
  private async logAuditEntry(actorDID: DID, action: string, resource: string): Promise<Result<void, Error>>;
  private async publishEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async sincronizarConUMA15(atributo: AtributoVersionado): Promise<Result<void, Error>>;
  private async sincronizarConUMA17(atributo: AtributoVersionado): Promise<Result<void, Error>>;
  private async notificarSENASA(atributo: AtributoVersionado): Promise<Result<void, Error>>;
  private async detectarAnomalia(atributo: AtributoVersionado, valor: ValorAtributo): Promise<Result<AlertaAnomalia, Error>>;
  private async detectarTendencia(atributo: AtributoVersionado): Promise<Result<AlertaTendencia, Error>>;
  private async exportarHistorial(atributo: AtributoVersionado, formato: FormatoExportacionEnum): Promise<Result<ExportFile, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateFirmaDigital() → FirmaDigitalValidator
4. validateJustificacion() → GestorJustificaciones
5. validateRango() → ValidadorAtributos
6. validateUnidad() → ValidadorAtributos
7. validateCoherenciaTemporal() → ValidadorAtributos
8. validateCoherenciaEntreAtributos() → ValidadorAtributos
9. crearNuevaVersion() → GestorVersiones
10. cerrarVersionAnterior() → GestorVersiones
11. almacenarSnapshotODelta() → GestorSnapshots/GestorDeltas
12. persistData() → AtributoVersionado (ACID transaction)
13. logAuditEntry() → AuditTrailManager
14. publishEvents() → EventPublisher (Kafka)
15. sealEvents() → SealingManager (KIZUSHI)
16. sincronizarConUMA15() → SincronizadorUMA15
17. sincronizarConUMA17() → SincronizadorUMA17
18. notificarSENASA() → NotificadorSENASA
19. detectarAnomalia() → DetectorAnomalias
20. detectarTendencia() → DetectorTendencias
21. exportarHistorial() → ExportadorHistorial → FHIRConverter
```

---

#### **C-002: ValidadorAtributos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar rangos, unidades, coherencia temporal y entre atributos |
| **Dependencias** | RangoValido, UnidadMedida, PeriodoVigencia |
| **Patrón** | Chain of Responsibility |
| **RFs Relacionados** | RF-009 a RF-013 |
| **RNFs Relacionados** | RNF-005 |
| **Regulatory** | UCUM |

**Métodos públicos:**

```typescript
class ValidadorAtributos {
  async validarRango(valor: ValorAtributo, rango: RangoValido): Promise<Result<boolean, Error>>;
  async validarUnidad(unidad: UnidadMedida, tipoAtributo: TipoAtributoEnum): Promise<Result<boolean, Error>>;
  async convertirUnidad(valor: ValorAtributo, unidadOrigen: UnidadMedida, unidadDestino: UnidadMedida): Promise<Result<ValorAtributo, Error>>;
  async validarCoherenciaTemporal(periodo: PeriodoVigencia, versionesExistentes: Version[]): Promise<Result<boolean, Error>>;
  async validarCoherenciaEntreAtributos(atributos: AtributoVersionado[]): Promise<Result<boolean, Error>>;
}
```

---

#### **C-003: GestorVersiones**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar ciclo de vida de versiones |
| **Dependencias** | VersionRepository, GestorSnapshots, GestorDeltas |
| **Patrón** | Manager + State Machine |
| **RFs Relacionados** | RF-001, RF-006 |
| **RNFs Relacionados** | RNF-001 |

**Métodos públicos:**

```typescript
class GestorVersiones {
  async crearVersion(atributo: AtributoVersionado, valor: ValorAtributo, unidad: UnidadMedida, validFrom: DateTime, actor: ActorContext, firmaDigital: FirmaDigital | null, justificacion: Justificacion | null): Promise<Result<Version, Error>>;
  async cerrarVersion(version: Version, validTo: DateTime): Promise<Result<void, Error>>;
  async restaurarVersion(atributo: AtributoVersionado, versionId: UUID, actor: ActorContext, firmaDigital: FirmaDigital, justificacion: Justificacion): Promise<Result<Version, Error>>;
  async consultarVersionActual(atributoId: UUID): Promise<Result<Version, Error>>;
  async consultarHistorial(atributoId: UUID): Promise<Result<Version[], Error>>;
  async consultarAsOfDate(atributoId: UUID, fecha: DateTime): Promise<Result<Version, Error>>;
  async compararVersiones(versionId1: UUID, versionId2: UUID): Promise<Result<ComparacionVersiones, Error>>;
}
```

---

#### **C-007: DetectorAnomalias**

| Atributo | Valor |
|----------|-------|
| **Tipo** | ML Detector Control |
| **Responsabilidad** | Detectar cambios anómalos en atributos |
| **Dependencias** | ConfiguracionUmbrales, ML Model |
| **Patrón** | ML Detector + Threshold |
| **RFs Relacionados** | RF-019 |
| **RNFs Relacionados** | RNF-009 |

**Métodos públicos:**

```typescript
class DetectorAnomalias {
  async detectarAnomalia(atributo: AtributoVersionado, valor: ValorAtributo, configuracion: ConfiguracionUmbrales): Promise<Result<AlertaAnomalia, Error>>;
  async evaluarUmbral(valor: ValorAtributo, historial: Version[], umbrales: JSONB): Promise<Result<boolean, Error>>;
  async generarAlerta(atributo: AtributoVersionado, valor: ValorAtributo, tipo: TipoAlertaEnum, severidad: SeveridadAlertaEnum, descripcion: string): Promise<Result<AlertaAnomalia, Error>>;
}
```

---

#### **C-016: ExportadorHistorial**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Export Control |
| **Responsabilidad** | Exportar historial en formatos estándar |
| **Dependencias** | FHIRConverter, VersionRepository |
| **Patrón** | Strategy + Converter |
| **RFs Relacionados** | RF-007, RF-025 |
| **RNFs Relacionados** | RNF-013 |
| **Regulatory** | HL7 FHIR R4, GDPR Art. 20 |

**Métodos públicos:**

```typescript
class ExportadorHistorial {
  async exportarPDF(atributo: AtributoVersionado, rangoFechas: PeriodoVigencia): Promise<Result<ExportFile, Error>>;
  async exportarJSON(atributo: AtributoVersionado, rangoFechas: PeriodoVigencia): Promise<Result<ExportFile, Error>>;
  async exportarFHIR(atributo: AtributoVersionado, rangoFechas: PeriodoVigencia): Promise<Result<FHIRBundle, Error>>;
}
```

---

#### **C-017: FallbackManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar fallbacks graceful ante fallos de UMA-15/17/SENASA |
| **Dependencias** | JobScheduler, SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA |
| **Patrón** | Manager + Circuit Breaker + Retry |
| **RFs Relacionados** | RF-026 |
| **RNFs Relacionados** | RNF-001 |

**Métodos públicos:**

```typescript
class FallbackManager {
  async handleUMA15Fallback(atributo: AtributoVersionado): Promise<Result<void, Error>>;
  async handleUMA17Fallback(atributo: AtributoVersionado): Promise<Result<void, Error>>;
  async handleSENASAFallback(atributo: AtributoVersionado): Promise<Result<void, Error>>;
  async scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory/Ethics |
|----|--------|------|----------------|------------------|-------------------|
| **E-001** | AtributoVersionado | Aggregate Root | ✅ Sí | RF-001 a RF-026 | HL7 FHIR, UCUM, SENASA, Ley 14.346 |
| **E-002** | Version | Entity | ❌ No | RF-001, RF-006 | — |
| **E-003** | Snapshot | Entity | ❌ No | RF-018 | — |
| **E-004** | Delta | Entity | ❌ No | RF-018 | — |
| **E-005** | AlertaAnomalia | Entity | ❌ No | RF-019 | — |
| **E-006** | AlertaTendencia | Entity | ❌ No | RF-020 | — |

### 8.2. Descripción Detallada de Entities

#### **E-001: AtributoVersionado (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones de gestión de atributos versionados |
| **Invariantes** | INV-UC10-001 a INV-UC10-018 |
| **Relaciones** | 0..* Version, 0..* AlertaAnomalia, 0..* AlertaTendencia, 1 ValorAtributo, 1 UnidadMedida, 1 RangoValido, 1 PeriodoVigencia |
| **RFs Relacionados** | RF-001 a RF-026 |
| **RNFs Relacionados** | RNF-001 a RNF-015 |
| **Regulatory** | HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16, 20 |

**Métodos públicos:**

```typescript
class AtributoVersionado extends AggregateRoot {
  static load(id: UUID, repo: AtributoVersionadoRepository): Promise<Result<AtributoVersionado, Error>>;
  crearVersion(valor: ValorAtributo, unidad: UnidadMedida, validFrom: DateTime, actor: ActorContext, firmaDigital: FirmaDigital | null, justificacion: Justificacion | null): Result<Version, Error>;
  restaurarVersion(versionId: UUID, actor: ActorContext, firmaDigital: FirmaDigital, justificacion: Justificacion): Result<Version, Error>;
  consultarVersion(fecha: DateTime): Result<Version, Error>;
  consultarHistorial(): Result<Version[], Error>;
  compararVersiones(versionId1: UUID, versionId2: UUID): Result<ComparacionVersiones, Error>;
  generarAlertaAnomalia(valor: ValorAtributo, umbrales: ConfiguracionUmbrales): Result<AlertaAnomalia, Error>;
  generarAlertaTendencia(historial: Version[], patron: PatronTendencia): Result<AlertaTendencia, Error>;
  exportarHistorial(formato: FormatoExportacionEnum, rangoFechas: PeriodoVigencia): Result<ExportFile, Error>;
  sincronizarConUMA15(): Result<void, Error>;
  sincronizarConUMA17(): Result<void, Error>;
  notificarSENASA(): Result<void, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-002: Version**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una versión individual de un atributo |
| **Invariantes** | INV-VER-001 a INV-VER-007 |
| **Relaciones** | Pertenece a 1 AtributoVersionado; tiene 0..1 Snapshot, 0..1 Delta, 0..1 FirmaDigital, 0..1 Justificacion, 1 AuditEntry |
| **RFs Relacionados** | RF-001, RF-006 |
| **RNFs Relacionados** | RNF-001, RNF-005 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class Version extends Entity {
  static crear(atributoId: UUID, numeroVersion: integer, snapshot: Snapshot | null, delta: Delta | null, firmaDigital: FirmaDigital | null, justificacion: Justificacion | null, validFrom: DateTime, actorDID: DID): Result<Version, Error>;
  cerrar(validTo: DateTime): Result<void, Error>;
  esVigente(): boolean;
  obtenerValor(): Result<ValorAtributo, Error>;
}
```

---

#### **E-005: AlertaAnomalia**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una alerta de cambio anómalo |
| **Invariantes** | INV-ALERT-ANOM-001 a INV-ALERT-ANOM-003 |
| **Relaciones** | Pertenece a 1 AtributoVersionado; tiene 1 ConfiguracionUmbrales |
| **RFs Relacionados** | RF-019 |
| **RNFs Relacionados** | RNF-009 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class AlertaAnomalia extends Entity {
  static crear(atributoId: UUID, configuracionUmbralesId: UUID, tipoAlerta: TipoAlertaEnum, severidad: SeveridadAlertaEnum, descripcion: string, fechaDeteccion: DateTime): Result<AlertaAnomalia, Error>;
  resolver(): Result<void, Error>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory/Ethics |
|----|-------|------|------------|------------|-------------------|
| **A-001** | Veterinario | Primario (Humano) | Alta (diaria) | 🔴 Crítica | Firma digital, atributos clínicos |
| **A-002** | Coordinador | Primario (Humano) | Alta (diaria) | 🟠 Alta | Atributos operativos |
| **A-003** | Propietario | Primario (Humano) | Media (semanal) | 🟠 Alta | Consulta, exportación (GDPR Art. 20) |
| **A-004** | ValidadorAtributos | Secundario (Sistema) | Alta (por operación) | 🔴 Crítica | UCUM |
| **A-005** | UMA-15 | Secundario (Sistema) | Alta (por cambio) | 🔴 Crítica | — |
| **A-006** | UMA-17 | Secundario (Sistema) | Alta (por cambio crítico) | 🔴 Crítica | — |
| **A-007** | KIZUSHI | Secundario (Sistema) | Alta (por cambio) | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-008** | SENASA | Secundario (Sistema) | Media (por cambio crítico) | 🟠 Alta | SENASA Res. 211/2019 |
| **A-009** | HL7 FHIR | Secundario (Sistema) | Media (por exportación) | 🟠 Alta | HL7 FHIR R4 |
| **A-010** | DetectorML | Secundario (Sistema) | Alta (por cambio) | 🟠 Alta | — |

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC10 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Veterinario → WebFormAtributos |
| **R2** | Boundary → Control | ✅ Cumplida | WebFormAtributos → AtributoCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | AtributoCoordinator → AtributoVersionado |
| **R4** | Control → Control | ✅ Cumplida | AtributoCoordinator → ValidadorAtributos |
| **R5** | Entity → Entity | ✅ Cumplida | AtributoVersionado → Version |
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

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph ReglasCumplidas["Reglas Cumplidas"]
        R1["R1: Actor → Boundary\n(Veterinario → WebForm)"]
        R2["R2: Boundary → Control\n(WebForm → AtributoCoordinator)"]
        R3["R3: Control → Entity\n(AtributoCoordinator → AtributoVersionado)"]
        R4["R4: Control → Control\n(AtributoCoordinator → ValidadorAtributos)"]
        R5["R5: Entity → Entity\n(AtributoVersionado → Version)"]
    end

    subgraph ReglasNoVioladas["Reglas No Violadas"]
        R6["R6: Actor → Control (prohibido)"]
        R7["R7: Actor → Entity (prohibido)"]
        R8["R8: Boundary → Boundary (prohibido)"]
        R9["R9: Boundary → Entity (prohibido)"]
        R10["R10: Entity → Control (prohibido)"]
        R11["R11: Entity → Boundary (prohibido)"]
    end

    classDef ok fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef noViolation fill:#3498db,stroke:#2980b9,color:#fff

    class R1,R2,R3,R4,R5 ok
    class R6,R7,R8,R9,R10,R11 noViolation
```

---

## 11. Matriz de Componentes vs. Requisitos

### 11.1. Cobertura de Requisitos Funcionales

| Componente | RFs Cubiertos | % Cobertura |
|------------|---------------|-------------|
| **WebForm (B-001)** | RF-001 a RF-008, RF-019, RF-020 | 34.6% |
| **API Endpoint (B-002)** | RF-001 a RF-026 | 100% |
| **Rango UI (B-003)** | RF-009 | 3.8% |
| **Unidad UI (B-004)** | RF-010, RF-011 | 7.7% |
| **Firma Digital UI (B-005)** | RF-014 | 3.8% |
| **Historial UI (B-006)** | RF-003, RF-004, RF-005 | 11.5% |
| **Alerta UI (B-007)** | RF-019, RF-020 | 7.7% |
| **Export UI (B-008)** | RF-007, RF-025 | 7.7% |
| **UMA-15 Interface (B-009)** | RF-023 | 3.8% |
| **UMA-17 Interface (B-010)** | RF-024 | 3.8% |
| **SENASA Interface (B-011)** | RF-021 | 3.8% |
| **KIZUSHI Interface (B-012)** | RF-015 | 3.8% |
| **HL7 Interface (B-013)** | RF-025 | 3.8% |
| **Detector Interface (B-014)** | RF-019, RF-020 | 7.7% |
| **AtributoCoordinator (C-001)** | RF-001 a RF-026 | 100% |
| **ValidadorAtributos (C-002)** | RF-009 a RF-013 | 19.2% |
| **GestorVersiones (C-003)** | RF-001, RF-006 | 7.7% |
| **GestorSnapshots (C-004)** | RF-018 | 3.8% |
| **GestorDeltas (C-005)** | RF-018 | 3.8% |
| **GestorAlertas (C-006)** | RF-019, RF-020 | 7.7% |
| **DetectorAnomalias (C-007)** | RF-019 | 3.8% |
| **DetectorTendencias (C-008)** | RF-020 | 3.8% |
| **SincronizadorUMA15 (C-009)** | RF-023 | 3.8% |
| **SincronizadorUMA17 (C-010)** | RF-024 | 3.8% |
| **NotificadorSENASA (C-011)** | RF-021 | 3.8% |
| **AuditTrailManager (C-012)** | RF-015, RF-017 | 7.7% |
| **EventPublisher (C-013)** | RF-015 | 3.8% |
| **SealingManager (C-014)** | RF-015 | 3.8% |
| **FirmaDigitalValidator (C-015)** | RF-014 | 3.8% |
| **ExportadorHistorial (C-016)** | RF-007, RF-025 | 7.7% |
| **FallbackManager (C-017)** | RF-026 | 3.8% |
| **JobScheduler (C-018)** | RF-026 | 3.8% |
| **ReconciliationService (C-019)** | RF-026 | 3.8% |
| **FHIRConverter (C-020)** | RF-025 | 3.8% |
| **GestorJustificaciones (C-021)** | RF-016 | 3.8% |
| **AtributoVersionado (E-001)** | RF-001 a RF-026 | 100% |
| **Version (E-002)** | RF-001, RF-006 | 7.7% |
| **Snapshot (E-003)** | RF-018 | 3.8% |
| **Delta (E-004)** | RF-018 | 3.8% |
| **AlertaAnomalia (E-005)** | RF-019 | 3.8% |
| **AlertaTendencia (E-006)** | RF-020 | 3.8% |

### 11.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-006 | 100% |
| **Seguridad** | RNF-007 a RNF-010 | 100% |
| **Usabilidad** | RNF-011 a RNF-013 | 100% |
| **Escalabilidad** | RNF-014 a RNF-015 | 100% |
| **TOTAL** | **15 RNFs** | **100%** |

### 11.3. Cobertura de Requisitos de Ética en IA

| Categoría RE | REs Cubiertos | % Cobertura |
|--------------|---------------|-------------|
| **Privacy (Justificaciones)** | RE-005 | 16.7% |
| **Transparency** | RE-001 | 16.7% |
| **Accountability** | RE-002, RE-006 | 33.3% |
| **Data Minimization** | RE-005 | 16.7% |
| **No Repudio** | RE-002 | 16.7% |
| **Right to Rectification** | RE-003 | 16.7% |
| **Right to Portability** | RE-004 | 16.7% |
| **TOTAL** | **6 REs aplicables** | **100%** |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory/Ethics |
|--------------------------------|----------------|------|-------------------|
| **Seleccionar equino y atributo** | WebForm, API | Boundary | — |
| **Ingresar valor, unidades, justificación** | WebForm, RangoUI, UnidadUI | Boundary | UCUM, GDPR Art. 5 |
| **Firmar digitalmente** | FirmaUI, FirmaDigitalValidator | Boundary + Control | — |
| **Validar rangos y unidades** | ValidadorAtributos | Control | UCUM |
| **Validar coherencia temporal** | ValidadorAtributos | Control | — |
| **Validar coherencia entre atributos** | ValidadorAtributos | Control | — |
| **Crear nueva versión** | GestorVersiones | Control | — |
| **Cerrar versión anterior** | GestorVersiones | Control | — |
| **Almacenar snapshot/delta** | GestorSnapshots, GestorDeltas | Control | — |
| **Registrar en audit trail** | AuditTrailManager, KIZUSHI Interface | Control + Boundary | ISO 27001 |
| **Sellar con PQC + LTV** | SealingManager, KIZUSHI Interface | Control + Boundary | RFC 3126, RFC 3161 |
| **Sincronizar con UMA-15** | SincronizadorUMA15, UMA-15 Interface | Control + Boundary | — |
| **Sincronizar con UMA-17** | SincronizadorUMA17, UMA-17 Interface | Control + Boundary | — |
| **Notificar a SENASA** | NotificadorSENASA, SENASA Interface | Control + Boundary | SENASA Res. 211/2019 |
| **Detectar anomalía** | DetectorAnomalias, Detector Interface | Control + Boundary | — |
| **Detectar tendencia** | DetectorTendencias, Detector Interface | Control + Boundary | — |
| **Exportar historial** | ExportadorHistorial, FHIRConverter, HL7 Interface | Control + Boundary | HL7 FHIR R4, GDPR Art. 20 |
| **Fallback de sincronización** | FallbackManager, JobScheduler | Control | — |
| **Reconciliar con sistemas externos** | ReconciliationService | Control | — |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 14 | 35.0% |
| **Control** | 22 | 55.0% |
| **Entity** | 4 | 10.0% |
| **TOTAL** | **40** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 8 | 20.0% |
| **Versionado** | 6 | 15.0% |
| **Cifrado/Seguridad** | 4 | 10.0% |
| **Registro/Audit** | 5 | 12.5% |
| **Sincronización** | 6 | 15.0% |
| **Detección ML** | 2 | 5.0% |
| **Exportación** | 3 | 7.5% |
| **Fallback/Reconciliación** | 3 | 7.5% |
| **Otras** | 3 | 7.5% |
| **TOTAL** | **40** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Borrador (Versión)** | AtributoCoordinator, GestorVersiones, FirmaDigitalValidator, GestorJustificaciones |
| **Vigente (Versión)** | AtributoCoordinator, GestorVersiones, SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, AuditTrailManager |
| **Cerrada (Versión)** | GestorVersiones, AuditTrailManager |
| **Restaurada (Versión)** | AtributoCoordinator, GestorVersiones, FirmaDigitalValidator, GestorJustificaciones, AuditTrailManager |
| **Invalidada (Versión)** | AtributoCoordinator, GestorVersiones, AuditTrailManager |
| **Detectada (Alerta)** | DetectorAnomalias, DetectorTendencias, GestorAlertas |
| **EnRevision (Alerta)** | GestorAlertas, Veterinario (actor) |
| **Resuelta (Alerta)** | GestorAlertas, AuditTrailManager |
| **Descartada (Alerta)** | GestorAlertas, AuditTrailManager |
| **Pendiente (Sync)** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, JobScheduler |
| **Enviando (Sync)** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA |
| **Completada (Sync)** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, AuditTrailManager |
| **Fallida (Sync)** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, FallbackManager |
| **Bufferizada (Sync)** | FallbackManager, JobScheduler, ReconciliationService |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 5 (Versión) + 4 (Alerta) + 5 (Sync) = 14 |
| **Estados cubiertos por componentes** | 14 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 5 (Vigente, Completada Sync, Bufferizada Sync, Resuelta Alerta, Descartada Alerta) |
| **Estados éticos** | 3 (Borrador con justificación, Restaurada con firma, Invalidada por seguridad) |
| **Estados de fallback** | 1 (Bufferizada Sync) |
| **Estados de integración** | 3 (Vigente con sync, Completada Sync, Fallida Sync) |
| **Estados con múltiples componentes** | 10 |
| **Estados con un solo componente** | 4 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Creación Completa de Versión con Validación Exitosa

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'actorBkg': '#3498db', 'actorBorder': '#2980b9', 'actorTextColor': '#fff', 'actorLineColor': '#95a5a6', 'signalColor': '#ecf0f1', 'signalTextColor': '#ecf0f1', 'noteBkgColor': '#34495e', 'noteTextColor': '#ecf0f1', 'noteBorderColor': '#95a5a6', 'activationBkgColor': '#2ecc71', 'activationBorderColor': '#27ae60'}}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant Coord as AtributoCoordinator
    participant FirmaVal as FirmaDigitalValidator
    participant Val as ValidadorAtributos
    participant GestorJust as GestorJustificaciones
    participant GestorVer as GestorVersiones
    participant GestorSnap as GestorSnapshots
    participant GestorDelta as GestorDeltas
    participant Sync15 as SincronizadorUMA15
    participant Sync17 as SincronizadorUMA17
    participant Notif as NotificadorSENASA
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Seal as SealingManager
    participant Event as EventPublisher
    participant Kafka as Kafka
    participant DetAnom as DetectorAnomalias
    participant DetTend as DetectorTendencias
    participant Fallback as FallbackManager

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Creacion de Version ==
        Vet ->> Web: crearVersion(valor, unidad, justificacion)<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/versiones<br/>{body: CrearVersionCommand}<br/>[< 500ms]
        activate API
        API ->> Coord: crearVersion(command, actor)<br/>[< 2000ms total]
        activate Coord
    end

    rect rgb(30, 70, 50)
        Note over Coord,FirmaVal: == Autenticacion y Firma Digital ==
        Coord ->> FirmaVal: validateFirmaDigital(firma) [SLA: <200ms]
        activate FirmaVal
        FirmaVal ->> FirmaVal: validateCertificate()
        FirmaVal -->> Coord: return Result<boolean>
        deactivate FirmaVal
    end

    rect rgb(70, 50, 30)
        Note over Coord,GestorJust: == Validaciones Multi-Nivel ==
        Coord ->> Val: validarRango(valor, rango) [SLA: <100ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> Val: validarUnidad(unidad, tipoAtributo) [SLA: <50ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> Val: validarCoherenciaTemporal(periodo) [SLA: <50ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> Val: validarCoherenciaEntreAtributos(atributos) [SLA: <100ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> GestorJust: validarJustificacion(justificacion) [SLA: <50ms]
        activate GestorJust
        GestorJust -->> Coord: return Result<boolean>
        deactivate GestorJust

        Coord ->> GestorJust: cifrarJustificacion(justificacion) [SLA: <100ms]
        activate GestorJust
        GestorJust -->> Coord: return Result<Justificacion>
        deactivate GestorJust
    end

    rect rgb(30, 70, 70)
        Note over Coord,GestorDelta: == Creacion de Version ==
        Coord ->> GestorVer: crearNuevaVersion(valor, unidad, validFrom) [SLA: <300ms]
        activate GestorVer
        GestorVer ->> GestorSnap: crearSnapshot(valor) [SLA: <100ms]
        activate GestorSnap
        GestorSnap -->> GestorVer: return Result<Snapshot>
        deactivate GestorSnap
        GestorVer ->> GestorDelta: crearDelta(versionAnterior, valor) [SLA: <100ms]
        activate GestorDelta
        GestorDelta -->> GestorVer: return Result<Delta>
        deactivate GestorDelta
        GestorVer -->> Coord: return Result<Version>
        deactivate GestorVer

        Coord ->> GestorVer: cerrarVersionAnterior(validTo) [SLA: <50ms]
        activate GestorVer
        GestorVer -->> Coord: return Result<void>
        deactivate GestorVer
    end

    rect rgb(70, 30, 30)
        Note over Coord,KIZ: == Persistencia y Auditoria ==
        critical Transaccion ACID
            Coord ->> Audit: logAuditEntry(actor, "AtributoVersionado", versionId) [SLA: <500ms]
            activate Audit
            Audit ->> KIZ: logAudit(entry)
            activate KIZ
            KIZ -->> Audit: return confirmation
            deactivate KIZ
            Audit -->> Coord: return Result<void>
            deactivate Audit
        end
    end

    rect rgb(70, 70, 30)
        Note over Coord,Kafka: == Emision de Eventos y Sellado ==
        Coord ->> Event: publishEvents(events) [SLA: <20ms async]
        activate Event
        Event ->> Kafka: publish(topic: "uma.atributo.versionado", key, value)
        activate Kafka
        Kafka -->> Event: return ack
        deactivate Kafka
        Event -->> Coord: return Result<void>
        deactivate Event

        Coord ->> Seal: sealEvents(events) [SLA: <500ms]
        activate Seal
        par Sellado Criptografico en Paralelo
            Seal ->> Seal: calculateSHA512() [< 10ms]
        and
            Seal ->> Seal: signWithEd25519() [< 5ms]
        and
            Seal ->> Seal: signWithMLDSA65() [< 100ms]
        and
            Seal ->> KIZ: getTimestamp() [RFC 3161, <50ms]
            activate KIZ
            KIZ -->> Seal: return Timestamp
            deactivate KIZ
        end
        Seal ->> Seal: createLTVArchive() [RFC 3126, <100ms]
        Seal ->> KIZ: storeInWORM(archive) [S3 Object Lock, <200ms]
        activate KIZ
        KIZ -->> Seal: return ltv_archive_ref
        deactivate KIZ
        Seal -->> Coord: return Result<LTVArchive>
        deactivate Seal
    end

    rect rgb(50, 30, 70)
        Note over Coord,Notif: == Sincronizacion con Sistemas Externos ==
        par Sincronizacion en Paralelo
            Coord ->> Sync15: sincronizarAtributo(atributo) [SLA: <500ms]
            activate Sync15
            Sync15 -->> Coord: return Result<void>
            deactivate Sync15
        and
            Coord ->> Sync17: sincronizarAtributo(atributo) [SLA: <500ms]
            activate Sync17
            Sync17 -->> Coord: return Result<void>
            deactivate Sync17
        and
            Coord ->> Notif: notificarCambio(atributo) [SLA: <2000ms]
            activate Notif
            Notif -->> Coord: return Result<void>
            deactivate Notif
        end
    end

    rect rgb(50, 50, 70)
        Note over Coord,DetTend: == Deteccion de Anomalias y Tendencias ==
        Coord ->> DetAnom: detectarAnomalia(atributo, valor) [SLA: <500ms]
        activate DetAnom
        DetAnom -->> Coord: return Result<AlertaAnomalia>
        deactivate DetAnom

        Coord ->> DetTend: detectarTendencia(atributo) [SLA: <500ms]
        activate DetTend
        DetTend -->> Coord: return Result<AlertaTendencia>
        deactivate DetTend
    end

    rect rgb(20, 60, 100)
        Note over Coord,Vet: == Respuesta al Cliente ==
        Coord -->> API: return VersionResponse<br/>{HTTP 201 Created}
        deactivate Coord
        API -->> Web: return 201 + version details
        deactivate API
        Web -->> Vet: showConfirmation("Version creada")
        deactivate Web
    end

    Note over Coord: **Orchestrator Principal:**<br/>Coordina todas las operaciones<br/>de gestion de atributos
    Note over GestorJust: **Cifrado de Justificacion:**<br/>AES-256-GCM<br/>GDPR Art. 5, 7 compliant
    Note over Seal: **Sellado Criptografico:**<br/>SHA-512 + Ed25519 + ML-DSA-65<br/>RFC 3161 + RFC 3126
    Note over Sync15: **Sincronizador UMA-15:**<br/>Circuit breaker + fallback<br/>asincrono con reintentos
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

### 14.2. Flujo 2: Fallback a Validación Local cuando UMA-15 no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Coord as AtributoCoordinator
    participant Sync15 as SincronizadorUMA15
    participant UMA15 as UMA-15_API
    participant Fallback as FallbackManager
    participant Job as JobScheduler

    Coord ->> Sync15: sincronizarAtributo(atributo) [SLA: <500ms]
    activate Sync15
    Sync15 ->> UMA15: POST /v1/uma15/perfiles/{equino_id}/atributos<br/>[timeout: 500ms]
    activate UMA15

    UMA15 -->> Sync15: return Error {TIMEOUT OR CONNECTION_REFUSED}
    deactivate UMA15

    Sync15 ->> Sync15: activateCircuitBreaker()
    Note right of Sync15: RNF-UMA-10-001:<br/>Circuit breaker se abre<br/>tras 5 fallos consecutivos

    Sync15 ->> Fallback: handleUMA15Fallback(atributo) [SLA: <100ms]
    activate Fallback

    Fallback ->> Fallback: storeInQueueLocal(atributo)
    Fallback ->> Job: scheduleRetryJob("sincronizar-uma15", atributoId, delay: 60000) [SLA: <100ms]
    activate Job
    Job -->> Fallback: return Result<void>
    deactivate Job

    Fallback -->> Sync15: return Result<void> {atributo en queue local}
    deactivate Fallback

    Sync15 -->> Coord: return Result<void> {fallback activado}
    deactivate Sync15

    Note over Fallback: **RF-UMA-10-026:**<br/>**Fallback de Sincronizacion**<br/>Buffer local + reintento<br/>con backoff exponencial
    Note over Job: **BR-UMA-10-015:**<br/>Reintentos con backoff<br/>exponencial (1min, 5min, 15min, 1h, 6h)
```

**Duración total estimada:** ~700ms (p50), ~1000ms (p95)

---

### 14.3. Flujo 3: Restauración de Versión Anterior

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant Coord as AtributoCoordinator
    participant FirmaVal as FirmaDigitalValidator
    participant GestorVer as GestorVersiones
    participant GestorJust as GestorJustificaciones
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Restauracion ==
        Vet ->> Web: seleccionarVersion("Restaurar")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/versiones/{versionId}/restaurar<br/>{body: RestaurarVersionCommand}<br/>[< 500ms]
        activate API
        API ->> Coord: restaurarVersion(command, actor)
        activate Coord
    end

    rect rgb(30, 70, 50)
        Note over Coord,FirmaVal: == Validacion de Firma Digital ==
        Coord ->> FirmaVal: validateFirmaDigital(firma) [SLA: <200ms]
        activate FirmaVal
        FirmaVal -->> Coord: return Result<boolean>
        deactivate FirmaVal
    end

    rect rgb(70, 50, 30)
        Note over Coord,GestorJust: == Validacion de Justificacion ==
        Coord ->> GestorJust: validarJustificacion(justificacion) [SLA: <50ms]
        activate GestorJust
        GestorJust -->> Coord: return Result<boolean>
        deactivate GestorJust

        Coord ->> GestorJust: cifrarJustificacion(justificacion) [SLA: <100ms]
        activate GestorJust
        GestorJust -->> Coord: return Result<Justificacion>
        deactivate GestorJust
    end

    rect rgb(30, 70, 70)
        Note over Coord,GestorVer: == Restauracion de Version ==
        Coord ->> GestorVer: restaurarVersion(atributo, versionId, actor, firma, justificacion) [SLA: <500ms]
        activate GestorVer
        GestorVer ->> GestorVer: obtenerVersionHistorica(versionId)
        GestorVer ->> GestorVer: crearNuevaVersionConDatosHistoricos()
        GestorVer ->> GestorVer: cerrarVersionActual()
        GestorVer -->> Coord: return Result<Version>
        deactivate GestorVer
    end

    rect rgb(70, 30, 30)
        Note over Coord,KIZ: == Auditoria ==
        Coord ->> Audit: logAuditEntry(actor, "VersionRestaurada", versionId) [SLA: <500ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> Coord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over Coord,Vet: == Respuesta ==
        Coord -->> API: return VersionResponse<br/>{HTTP 201 Created}
        deactivate Coord
        API -->> Web: return 201 + version details
        deactivate API
        Web -->> Vet: showConfirmation("Version restaurada")
        deactivate Web
    end

    Note over GestorVer: **RF-UMA-10-006:**<br/>**BR-UMA-10-013:**<br/>Restauracion crea nueva version<br/>con datos historicos, no modifica<br/>la existente
```

**Duración total estimada:** ~1500ms (p50), ~2000ms (p95)

---

### 14.4. Flujo 4: Exportación de Historial en HL7 FHIR

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant Coord as AtributoCoordinator
    participant Export as ExportadorHistorial
    participant FHIR as FHIRConverter
    participant GestorVer as GestorVersiones
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Exportacion ==
        Vet ->> Web: seleccionarFormato("HL7 FHIR")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/export<br/>{body: ExportCommand}<br/>[< 1000ms]
        activate API
        API ->> Coord: exportarHistorial(command, actor)
        activate Coord
    end

    rect rgb(30, 70, 70)
        Note over Coord,GestorVer: == Recuperacion de Historial ==
        Coord ->> GestorVer: consultarHistorial(atributoId) [SLA: <300ms]
        activate GestorVer
        GestorVer -->> Coord: return Result<Version[]>
        deactivate GestorVer
    end

    rect rgb(70, 30, 30)
        Note over Coord,KIZ: == Verificacion de Integridad ==
        loop Para cada version del historial
            Coord ->> KIZ: verificarFirma(entry) [SLA: <50ms]
            activate KIZ
            KIZ -->> Coord: return {valida: true, ltv_ref: "..."}
            deactivate KIZ
        end
    end

    rect rgb(50, 50, 70)
        Note over Coord,FHIR: == Conversion a HL7 FHIR ==
        Coord ->> Export: exportarFHIR(historial, rangoFechas) [SLA: <1000ms]
        activate Export
        Export ->> FHIR: convertirAFHIR(versions) [SLA: <500ms]
        activate FHIR
        FHIR ->> FHIR: generateObservationResources()
        FHIR ->> FHIR: createFHIRBundle()
        FHIR -->> Export: return Result<FHIRBundle>
        deactivate FHIR
        Export -->> Coord: return Result<ExportFile>
        deactivate Export
    end

    rect rgb(20, 60, 100)
        Note over Coord,Vet: == Respuesta ==
        Coord -->> API: return ExportFileResponse<br/>{HTTP 200 OK}
        deactivate Coord
        API -->> Web: return 200 + file download URL
        deactivate API
        Web -->> Vet: downloadFile("historial_fhir.json")
        deactivate Web
    end

    Note over Export: **RF-UMA-10-025:**<br/>**BR-UMA-10-014:**<br/>Exportacion en formato<br/>HL7 FHIR R4 Observation
    Note over FHIR: **HL7 FHIR R4:**<br/>Bundle con recursos<br/>Observation para cada version
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Capa

| Capa | Controles de Seguridad |
|------|----------------------|
| **Domain** | Invariantes, validación de VOs, encapsulación |
| **Application** | Autenticación, autorización, validación de input, mass assignment prevention |
| **Infrastructure** | Cifrado en reposo, mTLS, secret management, append-only triggers |
| **Interface** | Rate limiting, WAF, input sanitization |

### 15.2. Privacidad por Capa

| Capa | Controles de Privacidad |
|------|------------------------|
| **Domain** | Justificacion con Publication Firewall, Consentimiento |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para justificaciones |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-256 | Checksum en ValorAtributo, Justificacion |
| **Cifrado en reposo** | AES-256-GCM | Justificacion, Snapshot, Delta |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | AuditEntry |
| **Timestamp** | RFC 3161 | AuditEntry.timestamp |
| **Firma Digital** | Certificado X.509 + biometría | FirmaDigital VO |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Firma digital del veterinario** | FirmaDigitalValidator | Suplantación de identidad |
| **Justificación cifrada** | GestorJustificaciones | Fuga de datos personales |
| **Audit trail inmutable** | AuditTrailManager + KIZUSHI | Repudiación |
| **Historial append-only** | Version + triggers | Modificación de historial |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Fallback asíncrono** | FallbackManager | Bloqueo por UMA-15/17/SENASA caídos |
| **Reconciliation** | ReconciliationService | Inconsistencias con sistemas externos |
| **ML detection** | DetectorAnomalias, DetectorTendencias | Cambios anómalos no detectados |

---

## 16. Consideraciones de Performance

### 16.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **AtributoCoordinator** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **ValidadorAtributos** | 100ms | 180ms | 200ms | < 200ms |
| **GestorVersiones** | 200ms | 350ms | 400ms | < 400ms |
| **GestorSnapshots** | 50ms | 90ms | 100ms | < 100ms |
| **GestorDeltas** | 50ms | 90ms | 100ms | < 100ms |
| **GestorAlertas** | 100ms | 180ms | 200ms | < 200ms |
| **DetectorAnomalias** | 200ms | 450ms | 500ms | < 500ms |
| **DetectorTendencias** | 200ms | 450ms | 500ms | < 500ms |
| **SincronizadorUMA15** | 250ms | 450ms | 500ms | < 500ms |
| **SincronizadorUMA17** | 250ms | 450ms | 500ms | < 500ms |
| **NotificadorSENASA** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 250ms | 450ms | 500ms | < 500ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 250ms | 450ms | 500ms | < 500ms |
| **FirmaDigitalValidator** | 100ms | 180ms | 200ms | < 200ms |
| **ExportadorHistorial** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |
| **JobScheduler** | 50ms | 90ms | 100ms | < 100ms |
| **ReconciliationService** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **FHIRConverter** | 200ms | 450ms | 500ms | < 500ms |
| **GestorJustificaciones** | 100ms | 180ms | 200ms | < 200ms |

### 16.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de rangos** | ValidadorAtributos | -50% latencia |
| **Cache de unidades** | ValidadorAtributos | -40% latencia |
| **Validaciones en paralelo** | ValidadorAtributos | -30% latencia |
| **Snapshot/Delta optimization** | GestorSnapshots, GestorDeltas | -70% storage |
| **Audit asíncrono** | AuditTrailManager | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Sincronización asíncrona** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA | No bloquea |
| **Detección ML asíncrona** | DetectorAnomalias, DetectorTendencias | No bloquea |
| **Circuit breakers** | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA | Previene cascading failures |
| **Fallback a buffer local** | FallbackManager | No bloquea |
| **Batch processing** | GestorAlertas | -40% latencia |
| **FHIR batch conversion** | FHIRConverter | -50% latencia |

### 16.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Notificación SENASA** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Detección ML** | Modelo ML complejo | GPU acceleration | Data Scientist |
| **Sincronización UMA-15/17** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Exportación FHIR** | Conversión compleja | Batch processing | Integration Lead |

---

## 17. Consideraciones Regulatorias, de Compliance y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC10 |
|----------|-----------|------------------------|
| **HL7 FHIR R4** | Intercambio de datos clínicos | FHIRConverter, ExportadorHistorial |
| **UCUM** | Unidades de medida estándar | UnidadMedida VO, ValidadorAtributos |
| **Escala de Henneke** | Condición corporal equina | RangoValido VO |
| **SENASA Res. 211/2019** | Notificación de atributos críticos | NotificadorSENASA |
| **Ley 14.346** | Trazabilidad histórica | AuditTrailManager con KIZUSHI |
| **GDPR Art. 5** | Minimización de datos | Solo atributos necesarios |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito |
| **GDPR Art. 16** | Derecho de rectificación | GestorVersiones (restauración) |
| **GDPR Art. 20** | Derecho a la portabilidad | ExportadorHistorial |
| **ISO 11784/11785** | Vinculación atributos-microchip | AtributoVersionado |
| **UELN Standard** | Formato de UELN | AtributoVersionado |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers |
| **SOC 2 Type II** | Controles de seguridad | FirmaDigitalValidator, AuditTrailManager |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Justificaciones)** | Cifrado AES-256-GCM | GestorJustificaciones |
| **Consent** | Consentimiento explícito para atributos clínicos | Consentimiento tracking |
| **Transparency** | Historial visible | HistorialUI |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo atributos necesarios | Catálogo cerrado de atributos |
| **Purpose Limitation** | Solo para cuidado del equino | Todos los componentes |
| **No Repudio** | Firma PQC + LTV + Firma Digital | SealingManager, FirmaDigitalValidator |
| **Right to Rectification** | Restauración de versiones | GestorVersiones |
| **Right to Portability** | Exportación en HL7 FHIR | ExportadorHistorial, FHIRConverter |

### 17.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **HL7 FHIR R4: Intercambio clínico** | FHIRConverter, ExportadorHistorial | Integration test |
| **UCUM: Unidades estándar** | UnidadMedida, ValidadorAtributos | Unit test |
| **Escala de Henneke: Condición corporal** | RangoValido | Unit test |
| **SENASA Res. 211/2019: Notificación** | NotificadorSENASA | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **GDPR Art. 5: Minimización** | Catálogo de atributos | Privacy audit |
| **GDPR Art. 7: Consentimiento** | Consentimiento tracking | Legal audit |
| **GDPR Art. 16: Rectificación** | GestorVersiones (restauración) | Legal audit |
| **GDPR Art. 20: Portabilidad** | ExportadorHistorial | Legal audit |
| **Ley 14.346: Trazabilidad histórica** | Version, AuditEntry | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | FirmaDigitalValidator, AuditTrailManager | External audit |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Componente BCE | Origen |
|----------------|--------|
| **AtributoVersionado** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **Version** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **Snapshot** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **Delta** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **AlertaAnomalia** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **AlertaTendencia** | `04_Initial_Domain_Model.md` Sección 7.6 |
| **ValorAtributo** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **UnidadMedida** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **RangoValido** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **PeriodoVigencia** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **FirmaDigital** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **Justificacion** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.7 |
| **FirmaHibrida** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **ConfiguracionUmbrales** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **PatronTendencia** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **FHIRBundle** | `04_Initial_Domain_Model.md` Sección 8.11 |
| **ExportFormat** | `04_Initial_Domain_Model.md` Sección 8.12 |
| **AtributoCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **ValidadorAtributos** | `06_Robustness_Diagram.md` C-002 |
| **GestorVersiones** | `06_Robustness_Diagram.md` C-003 |
| **GestorSnapshots** | `06_Robustness_Diagram.md` C-004 |
| **GestorDeltas** | `06_Robustness_Diagram.md` C-005 |
| **GestorAlertas** | `06_Robustness_Diagram.md` C-006 |
| **DetectorAnomalias** | `06_Robustness_Diagram.md` C-007 |
| **DetectorTendencias** | `06_Robustness_Diagram.md` C-008 |
| **SincronizadorUMA15** | `06_Robustness_Diagram.md` C-009 |
| **SincronizadorUMA17** | `06_Robustness_Diagram.md` C-010 |
| **NotificadorSENASA** | `06_Robustness_Diagram.md` C-011 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-012 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-013 |
| **SealingManager** | `06_Robustness_Diagram.md` C-014 |
| **FirmaDigitalValidator** | `06_Robustness_Diagram.md` C-015 |
| **ExportadorHistorial** | `06_Robustness_Diagram.md` C-016 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-017 |
| **JobScheduler** | `06_Robustness_Diagram.md` C-018 |
| **ReconciliationService** | `06_Robustness_Diagram.md` C-019 |
| **FHIRConverter** | `06_Robustness_Diagram.md` C-020 |
| **GestorJustificaciones** | `06_Robustness_Diagram.md` C-021 |

### 18.2. Trazabilidad hacia Adelante

| Componente BCE | Destino |
|----------------|---------|
| **AtributoVersionado** | `10_UC_Specific_Data_Model.md` (tabla `uma.atributos_versionados`) |
| **Version** | `10_UC_Specific_Data_Model.md` (tabla `uma.versiones`) |
| **Snapshot** | `10_UC_Specific_Data_Model.md` (tabla `uma.snapshots`) |
| **Delta** | `10_UC_Specific_Data_Model.md` (tabla `uma.deltas`) |
| **AlertaAnomalia** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_anomalias`) |
| **AlertaTendencia** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_tendencias`) |
| **ValorAtributo** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **UnidadMedida** | `08_Final_Class_Design.md` (implementación) |
| **RangoValido** | `08_Final_Class_Design.md` (implementación) |
| **PeriodoVigencia** | `08_Final_Class_Design.md` (implementación) |
| **FirmaDigital** | `09_Cryptographic_Standards.md` (cifrado) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ConfiguracionUmbrales** | `08_Final_Class_Design.md` (implementación) |
| **PatronTendencia** | `08_Final_Class_Design.md` (implementación) |
| **FHIRBundle** | `08_Final_Class_Design.md` (implementación) |
| **ExportFormat** | `08_Final_Class_Design.md` (implementación) |
| **AtributoCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **AtributoController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **AtributoVersionado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **VersionRestaurada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AlertaAnomalaGenerada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AlertaTendenciaGenerada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SincronizacionCompletada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **HistorialExportado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **AtributoVersionado** | RF-001 a RF-026 | RNF-001 a RNF-015 | BR-UMA-10-001 a BR-UMA-10-015 | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | UMA-10-T-* |
| **Version** | RF-001, RF-006 | RNF-001, RNF-005 | BR-UMA-10-001, BR-UMA-10-002, BR-UMA-10-003 | POST /v1/atributos/{id}/versiones | AtributoVersionado, VersionRestaurada | UMA-10-T-I-01 |
| **Snapshot** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-02 |
| **Delta** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-03 |
| **AlertaAnomalia** | RF-019 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas/anomalias | AlertaAnomalaGenerada | UMA-10-T-I-04 |
| **AlertaTendencia** | RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas/tendencias | AlertaTendenciaGenerada | UMA-10-T-I-05 |
| **ValorAtributo** | RF-001 | RNF-005 | BR-UMA-10-004 | POST /v1/atributos | — | UMA-10-T-U-01 |
| **UnidadMedida** | RF-010 | RNF-005 | BR-UMA-10-005 | POST /v1/atributos | — | UMA-10-T-U-02 |
| **RangoValido** | RF-009 | RNF-005 | BR-UMA-10-004 | POST /v1/atributos | — | UMA-10-T-U-03 |
| **PeriodoVigencia** | RF-002 | RNF-001 | BR-UMA-10-002, BR-UMA-10-003 | POST /v1/atributos | — | UMA-10-T-U-04 |
| **FirmaDigital** | RF-014 | RNF-009 | BR-UMA-10-006 | POST /v1/atributos | — | UMA-10-T-U-05 |
| **Justificacion** | RF-016 | RNF-007 | BR-UMA-10-007 | POST /v1/atributos | — | UMA-10-T-U-06 |
| **AuditEntry** | RF-015, RF-017 | RNF-010 | BR-UMA-10-008 | GET /v1/audit | — | UMA-10-T-I-06 |
| **FirmaHibrida** | RF-015 | RNF-010 | BR-UMA-10-008 | POST /v1/audit | — | UMA-10-T-I-07 |
| **ConfiguracionUmbrales** | RF-019 | RNF-009 | BR-UMA-10-011 | POST /v1/configuraciones/umbrales | — | UMA-10-T-U-07 |
| **PatronTendencia** | RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/configuraciones/tendencias | — | UMA-10-T-U-08 |
| **FHIRBundle** | RF-025 | RNF-013 | BR-UMA-10-014 | POST /v1/export/fhir | — | UMA-10-T-I-08 |
| **ExportFormat** | RF-007 | RNF-013 | BR-UMA-10-014 | POST /v1/export | — | UMA-10-T-I-09 |
| **AtributoCoordinator** | RF-001 a RF-026 | RNF-001 a RNF-015 | BR-UMA-10-001 a BR-UMA-10-015 | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | UMA-10-T-I-01 |
| **ValidadorAtributos** | RF-009 a RF-013 | RNF-005 | BR-UMA-10-004, BR-UMA-10-005, BR-UMA-10-009 | POST /v1/atributos | — | UMA-10-T-U-03 |
| **GestorVersiones** | RF-001, RF-006 | RNF-001, RNF-005 | BR-UMA-10-001, BR-UMA-10-002, BR-UMA-10-003, BR-UMA-10-013 | POST /v1/atributos/{id}/versiones | AtributoVersionado, VersionRestaurada | UMA-10-T-I-01 |
| **GestorSnapshots** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-02 |
| **GestorDeltas** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-03 |
| **GestorAlertas** | RF-019, RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas | AlertaAnomalaGenerada, AlertaTendenciaGenerada | UMA-10-T-I-04 |
| **DetectorAnomalias** | RF-019 | RNF-009 | BR-UMA-10-011 | Detector ML | AlertaAnomalaGenerada | UMA-10-T-I-09 |
| **DetectorTendencias** | RF-020 | RNF-009 | BR-UMA-10-011 | Detector ML | AlertaTendenciaGenerada | UMA-10-T-I-10 |
| **SincronizadorUMA15** | RF-023 | RNF-001 | BR-UMA-10-010, BR-UMA-10-015 | UMA-15 API | SincronizacionCompletada | UMA-10-T-I-06 |
| **SincronizadorUMA17** | RF-024 | RNF-001 | BR-UMA-10-010, BR-UMA-10-015 | UMA-17 API | SincronizacionCompletada | UMA-10-T-I-07 |
| **NotificadorSENASA** | RF-021 | RNF-011 | SENASA Res. 211/2019 | SENASA API | — | UMA-10-T-I-08 |
| **AuditTrailManager** | RF-015, RF-017 | RNF-010 | BR-UMA-10-008 | GET /v1/audit | — | UMA-10-T-I-06 |
| **EventPublisher** | RF-015 | RNF-004 | — | Kafka | Todos | UMA-10-T-I-05 |
| **SealingManager** | RF-015 | RNF-010 | BR-UMA-10-008 | KIZUSHI | — | UMA-10-T-I-07 |
| **FirmaDigitalValidator** | RF-014 | RNF-009 | BR-UMA-10-006 | POST /v1/atributos | — | UMA-10-T-U-05 |
| **ExportadorHistorial** | RF-007, RF-025 | RNF-013 | BR-UMA-10-014 | POST /v1/export | HistorialExportado | UMA-10-T-I-09 |
| **FallbackManager** | RF-026 | RNF-001 | BR-UMA-10-015 | — | — | UMA-10-T-I-10 |
| **JobScheduler** | RF-026 | RNF-001 | BR-UMA-10-015 | — | — | UMA-10-T-I-11 |
| **ReconciliationService** | RF-026 | RNF-001 | BR-UMA-10-015 | UMA-15, UMA-17, SENASA API | — | UMA-10-T-I-12 |
| **FHIRConverter** | RF-025 | RNF-013 | BR-UMA-10-014 | HL7 FHIR R4 | — | UMA-10-T-I-08 |
| **GestorJustificaciones** | RF-016 | RNF-007 | BR-UMA-10-007 | POST /v1/atributos | — | UMA-10-T-U-06 |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-10-001: Orchestrator Pattern con AtributoCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de atributos tiene múltiples operaciones (validación, versionado, sincronización, auditoría, sellado, detección ML, exportación) con dependencias complejas, incluyendo integración con UMA-15, UMA-17, SENASA y HL7 FHIR.
- **Decisión**: Usar AtributoCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-10-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación (rangos, unidades, coherencia temporal, coherencia entre atributos) son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión**: Separar en múltiples Validators independientes (ValidadorAtributos, GestorRangos, GestorUnidades, FirmaDigitalValidator) en lugar de un solo Validator.
- **Consecuencias**:
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-10-003: Managers Separados para Snapshot y Delta

- **Estado**: ✅ Accepted
- **Contexto:** El almacenamiento de snapshot (primera versión) y delta (versiones posteriores) son procesos distintos con diferentes estrategias de optimización.
- **Decisión**: Modelar cada operación de almacenamiento como un Manager separado (GestorSnapshots, GestorDeltas).
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 19.4. ADR-RD-10-004: DetectorAnomalias y DetectorTendencias como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La detección de anomalías y tendencias son procesos de ML complejos con requisitos específicos.
- **Decisión**: Modelar DetectorAnomalias y DetectorTendencias como controls separados con responsabilidad exclusiva.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Fácil evolución independiente
  - ✅ Reutilización de modelos ML
  - ⚠️ Dos controls que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita manejo de falsos positivos

### 19.5. ADR-RD-10-005: FallbackManager como Control Dedicado para Fallbacks Graceful

- **Estado**: ✅ Accepted
- **Contexto:** UC10 tiene 3 fallbacks específicos: UMA-15, UMA-17, SENASA.
- **Decisión**: Modelar FallbackManager como control separado con responsabilidad exclusiva de gestionar los fallbacks.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento de resiliencia
  - ✅ Continuidad del servicio
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Complejidad de manejo de fallback
  - ⚠️ Necesita monitoring de uso de fallback

### 19.6. ADR-RD-10-006: GestorJustificaciones como Control Dedicado para Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen datos personales que requieren protección especial (GDPR Art. 5, 7).
- **Decisión**: Modelar GestorJustificaciones como control separado con responsabilidad exclusiva de cifrado AES-256-GCM.
- **Consecuencias**:
  - ✅ Seguridad de justificaciones
  - ✅ Cumplimiento de GDPR Art. 5, 7
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere expertise en criptografía

### 19.7. ADR-RD-10-007: Sincronizadores Separados para UMA-15, UMA-17 y SENASA

- **Estado**: ✅ Accepted
- **Contexto:** UC10 debe integrarse con tres sistemas externos distintos (UMA-15, UMA-17, SENASA) con diferentes SLAs y requisitos.
- **Decisión**: Modelar SincronizadorUMA15, SincronizadorUMA17 y NotificadorSENASA como controls separados con responsabilidad exclusiva de cada integración.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Integración específica por sistema
  - ✅ Fácil evolución independiente
  - ⚠️ Tres controls que mantener
  - ⚠️ Requiere coordinación entre ellos
  - ⚠️ Necesita manejo de fallbacks específicos

### 19.8. ADR-RD-10-008: ExportadorHistorial y FHIRConverter como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La exportación de historial en formatos estándar (PDF, JSON, HL7 FHIR) requiere conversión compleja.
- **Decisión**: Modelar ExportadorHistorial y FHIRConverter como controls separados con responsabilidad exclusiva de exportación y conversión.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Soporte para múltiples formatos
  - ✅ Cumplimiento de HL7 FHIR R4
  - ⚠️ Complejidad de implementación de FHIR
  - ⚠️ Requiere certificación HL7
  - ⚠️ Necesita mantenimiento de schemas FHIR

### 19.9. ADR-RD-10-009: GestorVersiones como Control Dedicado para Ciclo de Vida

- **Estado**: ✅ Accepted
- **Contexto:** El ciclo de vida de versiones (creación, cierre, restauración, consulta) es complejo y requiere gestión especializada.
- **Decisión**: Modelar GestorVersiones como control separado con responsabilidad exclusiva de gestión de ciclo de vida de versiones.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida
  - ✅ Fácil evolución de funcionalidades
  - ✅ Audit trail específico
  - ⚠️ Control que mantener
  - ⚠️ Requiere coordinación con GestorSnapshots y GestorDeltas
  - ⚠️ Necesita manejo de estados complejos

### 19.10. ADR-RD-10-010: ReconciliationService como Control Dedicado para Reconciliación

- **Estado**: ✅ Accepted
- **Contexto:** Los datos locales pueden divergir de los datos en UMA-15, UMA-17 y SENASA, requiriendo reconciliación periódica.
- **Decisión**: Modelar ReconciliationService como control separado con responsabilidad exclusiva de reconciliación.
- **Consecuencias**:
  - ✅ Consistencia eventual garantizada
  - ✅ Detección temprana de inconsistencias
  - ✅ Cumplimiento regulatorio
  - ⚠️ Overhead de reconciliación
  - ⚠️ Requiere scheduling periódico
  - ⚠️ Necesita monitoring de reconciliación

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-10-001** | AtributoCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-10-002** | UMA-15/17/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallback asíncrono + job de reintento | Integration Lead |
| **RISK-RD-10-003** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-RD-10-004** | Rangos no configurados para raza/edad | 3 | 3 | 9 | Proceso de configuración inicial + alertas | Data Architect |
| **RISK-RD-10-005** | Intento de fraude con manipulación de historial | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-RD-10-006** | Race condition en actualizaciones concurrentes | 3 | 4 | 12 | Optimistic locking + distributed locks | Architect |
| **RISK-RD-10-007** | Timeout de sincronización con UMA-15/17 | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-RD-10-008** | Pérdida de versión en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-RD-10-009** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-RD-10-010** | Inconsistencia entre atributos relacionados | 3 | 4 | 12 | Validación de coherencia + alertas | QA Lead |
| **RISK-RD-10-011** | Bypass de firma digital | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-RD-10-012** | Conversión incorrecta de unidades | 2 | 4 | 8 | Librería UCUM validada + tests exhaustivos | QA Lead |
| **RISK-RD-10-013** | Falsos positivos en detección de anomalías | 3 | 3 | 9 | Umbrales configurables + validación veterinaria | Data Scientist |
| **RISK-RD-10-014** | Performance degradada con historial largo | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-RD-10-015** | Incompatibilidad con HL7 FHIR | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Veterinario** | `:Veterinario` | Actor lifeline |
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **Propietario** | `:Propietario` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API** | `:API` | Boundary lifeline |
| **RangoUI** | `:RangoUI` | Boundary lifeline |
| **UnidadUI** | `:UnidadUI` | Boundary lifeline |
| **FirmaUI** | `:FirmaUI` | Boundary lifeline |
| **HistorialUI** | `:HistorialUI` | Boundary lifeline |
| **AlertaUI** | `:AlertaUI` | Boundary lifeline |
| **ExportUI** | `:ExportUI` | Boundary lifeline |
| **UMA15_IF** | `:UMA15_IF` | Boundary lifeline |
| **UMA17_IF** | `:UMA17_IF` | Boundary lifeline |
| **SENASA_IF** | `:SENASA_IF` | Boundary lifeline |
| **KIZUSHI_IF** | `:KIZUSHI_IF` | Boundary lifeline |
| **HL7_IF** | `:HL7_IF` | Boundary lifeline |
| **Detector_IF** | `:Detector_IF` | Boundary lifeline |
| **AtributoCoordinator** | `:AtributoCoordinator` | Control lifeline |
| **ValidadorAtributos** | `:ValidadorAtributos` | Control lifeline |
| **GestorVersiones** | `:GestorVersiones` | Control lifeline |
| **GestorSnapshots** | `:GestorSnapshots` | Control lifeline |
| **GestorDeltas** | `:GestorDeltas` | Control lifeline |
| **GestorAlertas** | `:GestorAlertas` | Control lifeline |
| **DetectorAnomalias** | `:DetectorAnomalias` | Control lifeline |
| **DetectorTendencias** | `:DetectorTendencias` | Control lifeline |
| **SincronizadorUMA15** | `:SincronizadorUMA15` | Control lifeline |
| **SincronizadorUMA17** | `:SincronizadorUMA17` | Control lifeline |
| **NotificadorSENASA** | `:NotificadorSENASA` | Control lifeline |
| **AuditTrailManager** | `:AuditTrailManager` | Control lifeline |
| **EventPublisher** | `:EventPublisher` | Control lifeline |
| **SealingManager** | `:SealingManager` | Control lifeline |
| **FirmaDigitalValidator** | `:FirmaDigitalValidator` | Control lifeline |
| **ExportadorHistorial** | `:ExportadorHistorial` | Control lifeline |
| **FallbackManager** | `:FallbackManager` | Control lifeline |
| **JobScheduler** | `:JobScheduler` | Control lifeline |
| **ReconciliationService** | `:ReconciliationService` | Control lifeline |
| **FHIRConverter** | `:FHIRConverter` | Control lifeline |
| **GestorJustificaciones** | `:GestorJustificaciones` | Control lifeline |
| **Atributo** | `:Atributo` | Entity lifeline |
| **Version** | `:Version` | Entity lifeline |
| **Snapshot** | `:Snapshot` | Entity lifeline |
| **Delta** | `:Delta` | Entity lifeline |
| **AlertaAnom** | `:AlertaAnom` | Entity lifeline |
| **AlertaTend** | `:AlertaTend` | Entity lifeline |
| **UMA15** | `:UMA15` | System lifeline |
| **UMA17** | `:UMA17` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HL7** | `:HL7` | System lifeline |
| **DetectorML** | `:DetectorML` | System lifeline |
| **Kafka** | `:Kafka` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Veterinario | WebForm | `crearVersion(valor, unidad, justificacion)` | Sync |
| WebForm | API | `POST /v1/atributos/{id}/versiones` | Sync |
| API | AtributoCoordinator | `crearVersion(command, actor)` | Sync |
| AtributoCoordinator | FirmaDigitalValidator | `validateFirmaDigital(firma)` | Sync |
| FirmaDigitalValidator | KIZUSHI | `validateCertificate(certificado)` | Sync |
| KIZUSHI | FirmaDigitalValidator | `return {valida: true}` | Reply |
| FirmaDigitalValidator | AtributoCoordinator | `return Result<boolean>` | Reply |
| AtributoCoordinator | ValidadorAtributos | `validarRango(valor, rango)` | Sync |
| ValidadorAtributos | AtributoCoordinator | `return Result<boolean>` | Reply |
| AtributoCoordinator | ValidadorAtributos | `validarUnidad(unidad, tipoAtributo)` | Sync |
| ValidadorAtributos | AtributoCoordinator | `return Result<boolean>` | Reply |
| AtributoCoordinator | ValidadorAtributos | `validarCoherenciaTemporal(periodo)` | Sync |
| ValidadorAtributos | AtributoCoordinator | `return Result<boolean>` | Reply |
| AtributoCoordinator | ValidadorAtributos | `validarCoherenciaEntreAtributos(atributos)` | Sync |
| ValidadorAtributos | AtributoCoordinator | `return Result<boolean>` | Reply |
| AtributoCoordinator | GestorJustificaciones | `validarJustificacion(justificacion)` | Sync |
| GestorJustificaciones | AtributoCoordinator | `return Result<boolean>` | Reply |
| AtributoCoordinator | GestorJustificaciones | `cifrarJustificacion(justificacion)` | Sync |
| GestorJustificaciones | AtributoCoordinator | `return Result<Justificacion>` | Reply |
| AtributoCoordinator | GestorVersiones | `crearNuevaVersion(valor, unidad, validFrom)` | Sync |
| GestorVersiones | GestorSnapshots | `crearSnapshot(valor)` | Sync |
| GestorSnapshots | GestorVersiones | `return Result<Snapshot>` | Reply |
| GestorVersiones | GestorDeltas | `crearDelta(versionAnterior, valor)` | Sync |
| GestorDeltas | GestorVersiones | `return Result<Delta>` | Reply |
| GestorVersiones | AtributoCoordinator | `return Result<Version>` | Reply |
| AtributoCoordinator | GestorVersiones | `cerrarVersionAnterior(validTo)` | Sync |
| GestorVersiones | AtributoCoordinator | `return Result<void>` | Reply |
| AtributoCoordinator | AuditTrailManager | `logAuditEntry(actor, "AtributoVersionado", versionId)` | Sync |
| AuditTrailManager | KIZUSHI | `logAudit(entry)` | Sync |
| KIZUSHI | AuditTrailManager | `return confirmation` | Reply |
| AuditTrailManager | AtributoCoordinator | `return Result<void>` | Reply |
| AtributoCoordinator | EventPublisher | `publishEvents(events)` | Sync |
| EventPublisher | Kafka | `publish(topic, key, value)` | Async |
| Kafka | EventPublisher | `return ack` | Async |
| EventPublisher | AtributoCoordinator | `return Result<void>` | Reply |
| AtributoCoordinator | SealingManager | `sealEvents(events)` | Sync |
| SealingManager | KIZUSHI | `sealEvent(event)` | Sync |
| KIZUSHI | SealingManager | `return LTVArchive` | Reply |
| SealingManager | AtributoCoordinator | `return Result<LTVArchive>` | Reply |
| AtributoCoordinator | SincronizadorUMA15 | `sincronizarAtributo(atributo)` | Sync |
| SincronizadorUMA15 | UMA15 | `POST /v1/uma15/perfiles/{equino_id}/atributos` | Sync |
| UMA15 | SincronizadorUMA15 | `return {status: "ok"}` | Reply |
| SincronizadorUMA15 | AtributoCoordinator | `return Result<void>` | Reply |
| AtributoCoordinator | SincronizadorUMA17 | `sincronizarAtributo(atributo)` | Sync |
| SincronizadorUMA17 | UMA17 | `POST /v1/uma17/pasaportes/{equino_id}/atributos` | Sync |
| UMA17 | SincronizadorUMA17 | `return {status: "ok"}` | Reply |
| SincronizadorUMA17 | AtributoCoordinator | `return Result<void>` | Reply |
| AtributoCoordinator | NotificadorSENASA | `notificarCambio(atributo)` | Sync |
| NotificadorSENASA | SENASA | `POST /v1/senasa/notificaciones/atributos` | Sync |
| SENASA | NotificadorSENASA | `return {confirmation: "..."}` | Reply |
| NotificadorSENASA | AtributoCoordinator | `return Result<void>` | Reply |
| AtributoCoordinator | DetectorAnomalias | `detectarAnomalia(atributo, valor)` | Sync |
| DetectorAnomalias | DetectorML | `detectar(anomalia, atributo, valor)` | Sync |
| DetectorML | DetectorAnomalias | `return Result<AlertaAnomalia>` | Reply |
| DetectorAnomalias | AtributoCoordinator | `return Result<AlertaAnomalia>` | Reply |
| AtributoCoordinator | DetectorTendencias | `detectarTendencia(atributo)` | Sync |
| DetectorTendencias | DetectorML | `detectar(tendencia, atributo)` | Sync |
| DetectorML | DetectorTendencias | `return Result<AlertaTendencia>` | Reply |
| DetectorTendencias | AtributoCoordinator | `return Result<AlertaTendencia>` | Reply |
| AtributoCoordinator | API | `return VersionResponse` | Sync |
| API | WebForm | `return 201 + version details` | Sync |
| WebForm | Veterinario | `showConfirmation("Version creada")` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **F-001** | alt | UMA-15/17/SENASA disponible / no disponible | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, FallbackManager |
| **F-002** | alt | Firma digital válida / inválida | FirmaDigitalValidator |
| **F-003** | alt | Valor en rango / fuera de rango | ValidadorAtributos |
| **F-004** | alt | Unidad compatible / incompatible | ValidadorAtributos |
| **F-005** | alt | Coherencia temporal válida / inválida | ValidadorAtributos |
| **F-006** | alt | Coherencia entre atributos válida / inválida | ValidadorAtributos |
| **F-007** | alt | Justificación válida / inválida | GestorJustificaciones |
| **F-008** | alt | Anomalía detectada / no detectada | DetectorAnomalias |
| **F-009** | alt | Tendencia detectada / no detectada | DetectorTendencias |
| **F-010** | loop | Para cada versión del historial | GestorVersiones, KIZUSHI |
| **F-011** | break | Error de BD | AuditTrailManager |
| **F-012** | break | Error de firma digital | FirmaDigitalValidator |
| **F-013** | break | Error de validación | ValidadorAtributos, GestorJustificaciones |
| **F-014** | critical | Transacción ACID | AuditTrailManager |
| **F-015** | opt | Sincronización con UMA-15/17 | SincronizadorUMA15, SincronizadorUMA17 |
| **F-016** | opt | Notificación a SENASA | NotificadorSENASA |
| **F-017** | opt | Detección de anomalías | DetectorAnomalias |
| **F-018** | opt | Detección de tendencias | DetectorTendencias |
| **F-019** | opt | Exportación en HL7 FHIR | ExportadorHistorial, FHIRConverter |
| **F-020** | par | Sincronización en paralelo | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA |
| **F-021** | par | Sellado criptográfico en paralelo | SealingManager (SHA-512, Ed25519, ML-DSA-65, Timestamp) |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-10) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-10) | Estados gestionados por los componentes |
| `01_Requirements_Specification.md` (UMA-01/02/04/06/08/09) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en justificaciones |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (HL7 FHIR, UCUM, SENASA, Ley 14.346) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 22.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | Mermaid, PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Architecture Validation** | ArchUnit, jqassistant | Validación de reglas BCE |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest, WireMock | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Robustness Diagram con 14 Boundaries, 21 Controls, 6 Entities, 12 Value Objects, 10 actores, reglas BCE validadas, 3 matrices de trazabilidad, 4 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 24. Anexos

- **Anexo A:** Diagrama de Robustez en Mermaid (source code)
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
- **Anexo M:** HL7 FHIR R4 Specification
- **Anexo N:** UCUM Specification
- **Anexo O:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo P:** ISO 11784/11785 Standard
- **Anexo Q:** UELN Standard (WAHO)
- **Anexo R:** SENASA Resolución 211/2019
- **Anexo S:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo T:** GDPR Art. 5, 7, 16, 20
- **Anexo U:** ISO 27001 - Security Management
- **Anexo V:** SOC 2 Type II - Security Controls
- **Anexo W:** Catálogo de Atributos Versionables con Rangos por Raza y Edad
- **Anexo X:** Especificación de Conversión de Unidades (UCUM)
- **Anexo Y:** Configuración de Firma Digital para Veterinarios
- **Anexo Z:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo AA:** Procedimiento de Exportación de Historial Clínico
- **Anexo AB:** Procedimiento de Sincronización con UMA-15/17
- **Anexo AC:** Procedimiento de Notificación a SENASA
- **Anexo AD:** Procedimiento de Fallback y Reconciliación
- **Anexo AE:** Procedimiento de Recuperación ante Fallos
- **Anexo AF:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño de la gestión versionada de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-10. Acceso obligatorio para Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>