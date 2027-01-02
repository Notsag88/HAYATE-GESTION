# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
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

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-11: Gestionar Genealogía y DNA**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **Genealogía jerárquica**: Registro de padre, madre, abuelos, bisabuelos con validación de aciclicidad.
- **Pruebas de DNA**: Solicitudes, procesamiento, resultados y certificación con marcadores ISAG.
- **Certificados de pureza de raza**: Validación con reglas WAHO Stud Book.
- **Coeficiente de endogamia**: Cálculo automático con algoritmo de Wright.
- **Consentimiento explícito versionado**: Para datos genéticos sensibles (GDPR Art. 9).
- **Datos genéticos cifrados**: AES-256-GCM para resultados de DNA y marcadores genéticos.
- **Registro histórico inmutable**: Con firmas PQC + LTV en KIZUSHI.
- **Integración con laboratorios**: APIs de laboratorios certificados ISAG.
- **Validación con WAHO**: Reglas de stud book para certificación oficial.
- **Exportación HL7 FHIR Genomics**: Recurso MolecularSequence para interoperabilidad clínica.
- **Cumplimiento de estándares**: GDPR Art. 9, WAHO Stud Book Rules, ISAG 2023 Panel, SENASA Res. 211/2019, Ley 14.346, HL7 FHIR R4 Genomics.

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design.
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras.
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos.
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación.
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados.
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases.
7. **Documentar responsabilidades**: De cada componente del sistema.
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson.
9. **Modelar validación genética**: Componentes específicos para ISAG, WAHO, Wright.
10. **Modelar integración con laboratorios**: Componentes para procesamiento asíncrono de muestras.
11. **Modelar consentimiento GDPR Art. 9**: Componentes para gestión de datos genéticos sensibles.
12. **Modelar certificación criptográfica**: Componentes para sellado PQC + LTV.
13. **Modelar exportación clínica**: Componentes para HL7 FHIR Genomics.
14. **Modelar protección especial**: De datos genéticos sensibles.

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE.
- ✅ **16 componentes Boundary** (interfaces de usuario, API, sistemas de validación, APIs externas).
- ✅ **22 componentes Control** (coordinadores de lógica de negocio).
- ✅ **6 componentes Entity** (aggregate root, entidades, VOs relacionados).
- ✅ **14 componentes Value Object** (tipos, estados, identificadores).
- ✅ **14 actores** (5 primarios, 9 secundarios).
- ✅ **Reglas de conexión BCE** validadas.
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados).
- ✅ **4 flujos de interacción** principales (uno por cada operación clave).
- ✅ **Consideraciones de seguridad, privacidad, performance y éticas**.
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos del diagrama.
- ✅ **20 riesgos** específicos.
- ✅ **Evolución** hacia el diagrama de secuencia.

### 1.4. No Alcance

- ❌ Diagrama de secuencia detallado (→ `07_Sequence_Diagram.md`).
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`).
- ❌ Implementación de código (→ repositorio).
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-11) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-11) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-11) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-11) | **Complementa**: estados gestionados por los componentes |
| `01_Requirements_Specification.md` (UMA-06/09/10) | **Integración bidireccional**: nacimiento, nombres, atributos |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 9) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC11 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Veterinario, Genetista, Coordinador, Propietario, Laboratorio |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebFormGenealogia, APIEndpoint, ValidadorGenealogia |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | GenealogiaCoordinator, CalculadorWright |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Genealogia, PruebaDNA, CertificadoDNA |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC11 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Veterinario → WebFormGenealogia |
| **R2** | Boundary → Control | ✅ WebFormGenealogia → GenealogiaCoordinator |
| **R3** | Control → Entity | ✅ GenealogiaCoordinator → Genealogia |
| **R4** | Control → Control | ✅ GenealogiaCoordinator → CalculadorWright |
| **R5** | Entity → Entity | ✅ Genealogia → PruebaDNA |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC11 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC11 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC11 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC11 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC11 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC11 |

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
| **RD11** | **Genetics-Aware** | Procesos genéticos modelados explícitamente |
| **RD12** | **Genealogy-Aware** | Validación de aciclicidad y jerarquía |
| **RD13** | **Lab-Integration-Aware** | Flujos asíncronos con laboratorios externos |
| **RD14** | **Consent-Aware** | Consentimiento explícito versionado GDPR Art. 9 |
| **RD15** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **RD16** | **Regulatory-Aware** | Cumplimiento con WAHO, ISAG, SENASA, GDPR Art. 9 |
| **RD17** | **Privacy-Aware** | Protección de datos genéticos sensibles |
| **RD18** | **Algorithm-Aware** | Algoritmo de Wright para endogamia |
| **RD19** | **Certification-Aware** | Certificación de pureza de raza |
| **RD20** | **Export-Aware** | Exportación en HL7 FHIR Genomics |
| **RD21** | **Graceful Fallback** | Fallbacks graceful modelados |
| **RD22** | **Bidirectional Integration** | Integración con laboratorios, WAHO, ISAG, SENASA |
| **RD23** | **Signature-Aware** | Firma digital para operaciones críticas |
| **RD24** | **History-Preservation** | Preservación de historial inmutable |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Veterinario`, `Genetista`, `Coordinador` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormGenealogia`, `APIEndpoint`, `ValidadorGenealogia` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `GenealogiaCoordinator`, `CalculadorWright` |
| **Entity** | Sustantivo de dominio | `Genealogia`, `PruebaDNA`, `CertificadoDNA` |
| **System** | Nombre del sistema externo | `LaboratorioDNA`, `WAHO`, `ISAG`, `SENASA` |
| **Message** | verbo + sustantivo (camelCase) | `registrarGenealogia()`, `calcularEndogamia()` |
| **Parameter** | nombre: Tipo | `genealogia: Genealogia`, `laboratorio: LaboratorioDNA` |
| **Return** | `return Result<Tipo>` | `return Result<PruebaDNA>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (Laboratorios, WAHO, ISAG, SENASA, HL7) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: WAHO/ISAG/SENASA/GDPR] [ETH: Art. X]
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
| **Aggregate Root: Genealogia** | → Entity `Genealogia` + Control `GenealogiaCoordinator` |
| **Entity: PruebaDNA** | → Entity `PruebaDNA` + Control `GestorPruebasDNA` |
| **Entity: CertificadoDNA** | → Entity `CertificadoDNA` + Control `GestorCertificados` |
| **Entity: ConsentimientoDNA** | → Entity `ConsentimientoDNA` + Control `GestorConsentimientos` |
| **Entity: LaboratorioDNA** | → Entity `LaboratorioDNA` + Control `LaboratorioIntegration` |
| **Entity: MarcadorGenetico** | → Entity `MarcadorGenetico` + Control `ISAGValidator` |
| **VO: CoeficienteEndogamia** | → VO `CoeficienteEndogamia` + Control `CalculadorWright` |
| **VO: ResultadoConcordancia** | → VO `ResultadoConcordancia` + Control `ValidadorGenealogia` |
| **VO: PanelISAG** | → VO `PanelISAG` + Control `ISAGValidator` |
| **VO: CertificadoPureza** | → VO `CertificadoPureza` + Control `WAHOValidator` |
| **VO: LaboratorioCertificado** | → VO `LaboratorioCertificado` + Control `LaboratorioIntegration` |
| **VO: AlgoritmoWright** | → VO `AlgoritmoWright` + Control `CalculadorWright` |
| **VO: MuestraDNA** | → VO `MuestraDNA` + Control `GestorPruebasDNA` |
| **VO: FirmaDigital** | → VO `FirmaDigital` + Control `FirmaDigitalValidator` |
| **VO: Justificacion** | → VO `Justificacion` + Control `GestorJustificaciones` |
| **VO: AuditEntry** | → VO `AuditEntry` + Control `AuditTrailManager` |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |
| **VO: ConfiguracionUmbrales** | → VO `ConfiguracionUmbrales` + Control `GestorConsentimientos` |
| **VO: FHIRBundle** | → VO `FHIRBundle` + Control `FHIRConverter` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Boundaries** | 14 | **16** (+ WebFormGenealogia, WebFormPruebaDNA, WebFormCertificado, WebFormConsentimiento, Laboratorio_IF, WAHO_IF, ISAG_IF, HL7_IF) |
| **Controls** | 21 | **22** (+ GenealogiaCoordinator, ValidadorGenealogia, GestorPruebasDNA, GestorCertificados, GestorConsentimientos, LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorDocumentacion, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter, GestorDatosGeneticos, CalculadorWright, GestorJustificaciones, ConsentimientoValidator) |
| **Entities** | 6 | **6** (+ Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico) |
| **Value Objects** | 12 | **14** (+ CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle, ConsentimientoVersion) |
| **Actors** | 10 | **14** (+ Veterinario, Genetista, Coordinador, Propietario, Laboratorio, ValidadorGenealogia, UMA-06, UMA-15, UMA-17, KIZUSHI, WAHO, ISAG, SENASA, HL7) |
| **Validation Components** | 4 | **6** (ValidadorGenealogia, ISAGValidator, WAHOValidator, ConsentimientoValidator, FirmaDigitalValidator, LaboratorioIntegration) |
| **Algorithm Components** | 0 | **1** (CalculadorWright) |
| **Async Components** | 4 | **4** (LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier) |
| **Security Components** | 5 | **6** (FirmaDigitalValidator, GestorDatosGeneticos, SealingManager, AuditTrailManager, FHIRConverter, ConsentimientoValidator) |
| **Audit Components** | 2 | **2** (AuditTrailManager, GestorCertificados) |
| **Fallback Components** | 1 | **1** (FallbackManager con Laboratorios/WAHO/SENASA fallback) |
| **Export Components** | 1 | **1** (ExportadorDocumentacion con HL7 FHIR Genomics) |
| **Reconciliation Components** | 1 | **1** (ReconciliationService) |
| **Bidirectional Integration** | Sí | **Sí** (Laboratorios, WAHO, ISAG, SENASA) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
flowchart TB
    %% ===== ACTORES PRIMARIOS =====
    Veterinario(("Veterinario"))
    Genetista(("Genetista"))
    Coordinador(("Coordinador"))
    Propietario(("Propietario"))
    Laboratorio(("Laboratorio DNA"))

    %% ===== ACTORES SECUNDARIOS =====
    ValidadorGenealogia[["Validador\nGenealogia"]]
    UMA06[["UMA-06\nRegistro Nacimiento"]]
    UMA15[["UMA-15\nPerfil Integral"]]
    UMA17[["UMA-17\nPasaporte Vida"]]
    KIZUSHI[["KIZUSHI\nAudit + PQC + LTV"]]
    WAHO[["WAHO\nStud Book"]]
    ISAG[["ISAG\nGenetic Standards"]]
    SENASA[["SENASA\nRegulador"]]
    HL7[["HL7 FHIR\nGenomics"]]

    %% ===== BOUNDARIES =====
    subgraph Boundaries["Boundaries (Interfaces)"]
        WebFormGenealogia["WebForm\nGenealogia"]
        WebFormPruebaDNA["WebForm\nPrueba DNA"]
        WebFormCertificado["WebForm\nCertificado"]
        WebFormConsentimiento["WebForm\nConsentimiento"]
        API["API Endpoint\n/v1/genealogias/*"]
        Laboratorio_IF["Laboratorio\nInterface"]
        WAHO_IF["WAHO\nInterface"]
        ISAG_IF["ISAG\nInterface"]
        SENASA_IF["SENASA\nInterface"]
        KIZUSHI_IF["KIZUSHI\nInterface"]
        HL7_IF["HL7\nInterface"]
        UMA06_IF["UMA-06\nInterface"]
        UMA15_IF["UMA-15\nInterface"]
        UMA17_IF["UMA-17\nInterface"]
        Consentimiento_IF["Consentimiento\nInterface"]
        Export_IF["Export\nInterface"]
    end

    %% ===== CONTROLS =====
    subgraph Controls["Controls (Coordinadores)"]
        GenealogiaCoord["Genealogia\nCoordinator"]
        ValGenealogia["Validador\nGenealogia"]
        GestorPruebas["Gestor\nPruebasDNA"]
        GestorCertificados["Gestor\nCertificados"]
        GestorConsentimientos["Gestor\nConsentimientos"]
        LaboratorioInt["Laboratorio\nIntegration"]
        WAHOVal["WAHO\nValidator"]
        ISAGVal["ISAG\nValidator"]
        SENASANotif["Notificador\nSENASA"]
        AuditMgr["Audit Trail\nManager"]
        EventPub["Event\nPublisher"]
        SealMgr["Sealing\nManager"]
        FirmaVal["Firma Digital\nValidator"]
        ExportDoc["Exportador\nDocumentacion"]
        FallbackMgr["Fallback\nManager"]
        JobSched["Job\nScheduler"]
        Reconciliation["Reconciliation\nService"]
        FHIRConv["FHIR\nConverter"]
        GestorDatosGen["Gestor Datos\nGeneticos"]
        CalculadorWright["Calculador\nWright"]
        GestorJust["Gestor\nJustificaciones"]
        ConsentimientoVal["Consentimiento\nValidator"]
    end

    %% ===== ENTITIES =====
    subgraph Entities["Entities (Dominio)"]
        Genealogia["Genealogia\n(Aggregate Root)"]
        PruebaDNA["PruebaDNA"]
        CertificadoDNA["CertificadoDNA"]
        ConsentimientoDNA["ConsentimientoDNA"]
        LaboratorioDNA["LaboratorioDNA"]
        MarcadorGenetico["MarcadorGenetico"]
    end

    %% ===== VALUE OBJECTS =====
    subgraph ValueObjects["Value Objects"]
        CoeficienteEndog["CoeficienteEndogamia"]
        ResultadoConc["ResultadoConcordancia"]
        PanelISAG["PanelISAG"]
        CertificadoPureza["CertificadoPureza"]
        LaboratorioCert["LaboratorioCertificado"]
        AlgoritmoWright["AlgoritmoWright"]
        MuestraDNA["MuestraDNA"]
        FirmaDigital["FirmaDigital"]
        Justificacion["Justificacion"]
        AuditEntry["AuditEntry"]
        FirmaHibrida["FirmaHibrida"]
        ConfigUmbrales["ConfigUmbrales"]
        FHIRBundle["FHIRBundle"]
        ConsentimientoVersion["ConsentimientoVersion"]
    end

    %% ===== RELACIONES ACTOR -> BOUNDARY =====
    Veterinario --> WebFormGenealogia
    Veterinario --> WebFormPruebaDNA
    Veterinario --> API
    Veterinario --> WebFormCertificado
    Veterinario --> Export_IF

    Genetista --> WebFormGenealogia
    Genetista --> WebFormCertificado
    Genetista --> API
    Genetista --> Export_IF

    Coordinador --> WebFormGenealogia
    Coordinador --> WebFormPruebaDNA
    Coordinador --> WebFormConsentimiento
    Coordinador --> API
    Coordinador --> Export_IF

    Propietario --> WebFormConsentimiento
    Propietario --> Consentimiento_IF
    Propietario --> API
    Propietario --> Export_IF

    Laboratorio --> Laboratorio_IF

    ValidadorGenealogia --> WebFormGenealogia
    UMA06 --> UMA06_IF
    UMA15 --> UMA15_IF
    UMA17 --> UMA17_IF
    KIZUSHI --> KIZUSHI_IF
    WAHO --> WAHO_IF
    ISAG --> ISAG_IF
    SENASA --> SENASA_IF
    HL7 --> HL7_IF

    %% ===== RELACIONES BOUNDARY -> CONTROL =====
    WebFormGenealogia --> GenealogiaCoord
    WebFormPruebaDNA --> GestorPruebas
    WebFormCertificado --> GestorCertificados
    WebFormConsentimiento --> GestorConsentimientos
    Consentimiento_IF --> ConsentimientoVal
    API --> GenealogiaCoord
    Laboratorio_IF --> LaboratorioInt
    WAHO_IF --> WAHOVal
    ISAG_IF --> ISAGVal
    SENASA_IF --> SENASANotif
    KIZUSHI_IF --> AuditMgr
    KIZUSHI_IF --> SealMgr
    HL7_IF --> FHIRConv
    UMA06_IF --> GenealogiaCoord
    UMA15_IF --> GenealogiaCoord
    UMA17_IF --> GestorCertificados
    Export_IF --> ExportDoc

    %% ===== RELACIONES CONTROL -> CONTROL =====
    GenealogiaCoord --> ValGenealogia
    GenealogiaCoord --> GestorPruebas
    GenealogiaCoord --> GestorCertificados
    GenealogiaCoord --> GestorConsentimientos
    GenealogiaCoord --> LaboratorioInt
    GenealogiaCoord --> WAHOVal
    GenealogiaCoord --> ISAGVal
    GenealogiaCoord --> SENASANotif
    GenealogiaCoord --> AuditMgr
    GenealogiaCoord --> EventPub
    GenealogiaCoord --> SealMgr
    GenealogiaCoord --> FirmaVal
    GenealogiaCoord --> ExportDoc
    GenealogiaCoord --> FallbackMgr
    GenealogiaCoord --> JobSched
    GenealogiaCoord --> Reconciliation
    GenealogiaCoord --> FHIRConv
    GenealogiaCoord --> GestorDatosGen
    GenealogiaCoord --> CalculadorWright
    GenealogiaCoord --> GestorJust
    GenealogiaCoord --> ConsentimientoVal

    GestorPruebas --> LaboratorioInt
    GestorPruebas --> ISAGVal
    GestorPruebas --> GestorDatosGen

    GestorCertificados --> WAHOVal
    GestorCertificados --> SENASANotif
    GestorCertificados --> SealMgr

    GestorConsentimientos --> ConsentimientoVal
    GestorConsentimientos --> GestorDatosGen

    LaboratorioInt --> FallbackMgr
    WAHOVal --> FallbackMgr
    ISAGVal --> FallbackMgr
    SENASANotif --> FallbackMgr

    FallbackMgr --> JobSched
    JobSched --> Reconciliation

    Reconciliation --> LaboratorioInt
    Reconciliation --> WAHOVal
    Reconciliation --> SENASANotif

    ExportDoc --> FHIRConv

    CalculadorWright --> ValGenealogia

    %% ===== RELACIONES CONTROL -> ENTITY =====
    GenealogiaCoord --> Genealogia
    GestorPruebas --> PruebaDNA
    GestorCertificados --> CertificadoDNA
    GestorConsentimientos --> ConsentimientoDNA
    LaboratorioInt --> LaboratorioDNA
    ISAGVal --> MarcadorGenetico

    %% ===== RELACIONES ENTITY -> ENTITY =====
    Genealogia --> PruebaDNA
    Genealogia --> CertificadoDNA
    Genealogia --> ConsentimientoDNA
    PruebaDNA --> LaboratorioDNA
    PruebaDNA --> MarcadorGenetico

    %% ===== RELACIONES ENTITY -> VALUE OBJECT =====
    Genealogia --> CoeficienteEndog
    Genealogia --> ResultadoConc
    Genealogia --> FirmaDigital
    Genealogia --> Justificacion
    Genealogia --> AuditEntry
    Genealogia --> FHIRBundle

    PruebaDNA --> MuestraDNA
    PruebaDNA --> PanelISAG
    PruebaDNA --> ResultadoConc

    CertificadoDNA --> CertificadoPureza
    CertificadoDNA --> FirmaDigital
    CertificadoDNA --> AuditEntry
    CertificadoDNA --> FirmaHibrida

    ConsentimientoDNA --> ConsentimientoVersion
    ConsentimientoDNA --> ConfigUmbrales

    LaboratorioDNA --> LaboratorioCert

    AuditEntry --> FirmaHibrida

    ExportDoc --> FHIRBundle

    %% ===== RELACIONES CONTROL -> ACTOR (sistemas) =====
    FirmaVal --> KIZUSHI
    AuditMgr --> KIZUSHI
    SealMgr --> KIZUSHI
    LaboratorioInt --> Laboratorio
    WAHOVal --> WAHO
    ISAGVal --> ISAG
    SENASANotif --> SENASA
    FHIRConv --> HL7
    CalculadorWright --> Genealogia

    %% ===== ESTILOS =====
    classDef actorPrimary fill:#3498db,stroke:#2980b9,color:#fff
    classDef actorSecondary fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef boundary fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef control fill:#e67e22,stroke:#d35400,color:#fff
    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef valueObject fill:#f39c12,stroke:#d35400,color:#fff

    class Veterinario,Genetista,Coordinador,Propietario,Laboratorio actorPrimary
    class ValidadorGenealogia,UMA06,UMA15,UMA17,KIZUSHI,WAHO,ISAG,SENASA,HL7 actorSecondary
    class WebFormGenealogia,WebFormPruebaDNA,WebFormCertificado,WebFormConsentimiento,API,Laboratorio_IF,WAHO_IF,ISAG_IF,SENASA_IF,KIZUSHI_IF,HL7_IF,UMA06_IF,UMA15_IF,UMA17_IF,Consentimiento_IF,Export_IF boundary
    class GenealogiaCoord,ValGenealogia,GestorPruebas,GestorCertificados,GestorConsentimientos,LaboratorioInt,WAHOVal,ISAGVal,SENASANotif,AuditMgr,EventPub,SealMgr,FirmaVal,ExportDoc,FallbackMgr,JobSched,Reconciliation,FHIRConv,GestorDatosGen,CalculadorWright,GestorJust,ConsentimientoVal control
    class Genealogia,PruebaDNA,CertificadoDNA,ConsentimientoDNA,LaboratorioDNA,MarcadorGenetico entity
    class CoeficienteEndog,ResultadoConc,PanelISAG,CertificadoPureza,LaboratorioCert,AlgoritmoWright,MuestraDNA,FirmaDigital,Justificacion,AuditEntry,FirmaHibrida,ConfigUmbrales,FHIRBundle,ConsentimientoVersion valueObject
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 5 | Veterinario, Genetista, Coordinador, Propietario, Laboratorio |
| **Actores Secundarios** | 9 | ValidadorGenealogia, UMA-06, UMA-15, UMA-17, KIZUSHI, WAHO, ISAG, SENASA, HL7 |
| **Boundaries** | 16 | WebFormGenealogia, WebFormPruebaDNA, WebFormCertificado, WebFormConsentimiento, API, Laboratorio_IF, WAHO_IF, ISAG_IF, SENASA_IF, KIZUSHI_IF, HL7_IF, UMA06_IF, UMA15_IF, UMA17_IF, Consentimiento_IF, Export_IF |
| **Controls** | 22 | GenealogiaCoordinator, ValidadorGenealogia, GestorPruebasDNA, GestorCertificados, GestorConsentimientos, LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorDocumentacion, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter, GestorDatosGeneticos, CalculadorWright, GestorJustificaciones, ConsentimientoValidator |
| **Entities** | 6 | Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico |
| **Value Objects** | 14 | CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle, ConsentimientoVersion |
| **TOTAL** | **72** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory/Ethics |
|----|----------|------|-----------------|-----------|-----|-------------------|
| **B-001** | WebForm Genealogia | UI Web | Veterinario/Coordinador | HTTPS + WebSocket | < 200ms render | GDPR Art. 9 |
| **B-002** | WebForm Prueba DNA | UI Web | Veterinario/Coordinador | HTTPS + WebSocket | < 200ms render | GDPR Art. 9 |
| **B-003** | WebForm Certificado | UI Web | Genetista/Coordinador | HTTPS + WebSocket | < 200ms render | WAHO |
| **B-004** | WebForm Consentimiento | UI Web | Propietario | HTTPS + WebSocket | < 200ms render | GDPR Art. 7, 9 |
| **B-005** | API Endpoint /v1/genealogias/* | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-006** | Laboratorio Interface | REST | Sistema | HTTPS + JWT | < 5000ms | ISAG |
| **B-007** | WAHO Interface | REST | Sistema | HTTPS + JWT | < 1000ms | WAHO Stud Book Rules |
| **B-008** | ISAG Interface | REST | Sistema | HTTPS + JWT | < 500ms | ISAG 2023 Panel |
| **B-009** | SENASA Interface | REST | Sistema | HTTPS + JWT | < 2000ms | SENASA Res. 211/2019 |
| **B-010** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 500ms | RFC 3126, RFC 3161 |
| **B-011** | HL7 Interface | FHIR REST | Sistema | HTTPS + FHIR | < 1000ms | HL7 FHIR R4 Genomics |
| **B-012** | UMA-06 Interface | REST | Sistema | HTTPS + JWT | < 500ms | — |
| **B-013** | UMA-15 Interface | REST | Sistema | HTTPS + JWT | < 500ms | — |
| **B-014** | UMA-17 Interface | REST | Sistema | HTTPS + JWT | < 500ms | — |
| **B-015** | Consentimiento Interface | REST | Sistema | HTTPS + JWT | < 200ms | GDPR Art. 7, 9 |
| **B-016** | Export Interface | REST | Sistema | HTTPS + JSON | < 1000ms | HL7 FHIR Genomics |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Genealogia**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para registro y consulta de genealogía |
| **Actor Principal** | Veterinario, Coordinador |
| **Flujo** | Registro de genealogía + consulta de árbol genealógico |
| **Características** | Validación de aciclicidad en tiempo real, árbol genealógico interactivo, firma digital |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para validación) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-005 |
| **RNFs Relacionados** | RNF-011, RNF-012, RNF-013 |
| **Ética** | GDPR Art. 9 (protección de datos genéticos) |

**Interacciones:**

```
Veterinario → WebForm: registrarGenealogia(padre, madre, abuelos)
WebForm → GenealogiaCoordinator: submit(command)
GenealogiaCoordinator → WebForm: return Result<Response>
WebForm → Veterinario: mostrarConfirmacion("Genealogía registrada")
```

---

#### **B-002: WebForm Prueba DNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para solicitud y seguimiento de pruebas de DNA |
| **Actor Principal** | Veterinario, Coordinador |
| **Flujo** | Solicitud de prueba + seguimiento de estado + recepción de resultados |
| **Características** | Selección de laboratorio certificado, firma digital de toma de muestra, tracking en tiempo real |
| **Protocolo** | HTTPS + WebSocket |
| **SLA** | < 200ms |
| **Fallback** | Error si laboratorio no certificado |
| **RFs Relacionados** | RF-006 a RF-012 |
| **RNFs Relacionados** | RNF-006, RNF-009 |
| **Regulatory** | ISAG 2023 Panel, GDPR Art. 9 |

---

#### **B-006: Laboratorio Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Comunicación con laboratorios de DNA certificados |
| **Actor Principal** | Sistema (invocado por GestorPruebasDNA) |
| **Flujo** | Envío de muestras + recepción de resultados |
| **Características** | Timeout configurable (5000ms), retry con backoff, fallback a laboratorio alternativo |
| **Protocolo** | HTTPS + JWT |
| **SLA** | < 5000ms |
| **Fallback** | Laboratorio alternativo + buffer local |
| **RFs Relacionados** | RF-008, RF-029 |
| **RNFs Relacionados** | RNF-001, RNF-006 |
| **Regulatory** | ISAG 2023 Panel |

---

#### **B-007: WAHO Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación de genealogía según reglas de stud book WAHO |
| **Actor Principal** | Sistema (invocado por WAHOValidator) |
| **Flujo** | Envío de genealogía + recepción de validación |
| **Características** | Timeout configurable (1000ms), cache de reglas WAHO, fallback a validación local |
| **Protocolo** | HTTPS + JWT |
| **SLA** | < 1000ms |
| **Fallback** | Validación local con reglas cacheadas |
| **RFs Relacionados** | RF-021, RF-022, RF-027 |
| **RNFs Relacionados** | RNF-005 |
| **Regulatory** | WAHO Stud Book Rules |

---

#### **B-011: HL7 Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | FHIR REST API |
| **Responsabilidad** | Intercambio de datos genómicos en formato HL7 FHIR R4 Genomics |
| **Actor Principal** | Sistema (invocado por FHIRConverter) |
| **Flujo** | Conversión a FHIR + envío a servidor HL7 |
| **Características** | Validación de schema FHIR, recurso MolecularSequence, timeout configurable (1000ms) |
| **Protocolo** | HTTPS + FHIR |
| **SLA** | < 1000ms |
| **Fallback** | Exportación local |
| **RFs Relacionados** | RF-030 |
| **RNFs Relacionados** | RNF-011 |
| **Regulatory** | HL7 FHIR R4 Genomics |

---

### 6.3. Boundaries Específicos de UC11

| Boundary | Especificidad UC11 | Descripción |
|----------|-------------------|-------------|
| **WebForm Genealogia** | Única | Componente UI para registro de árbol genealógico con validación de aciclicidad |
| **WebForm Prueba DNA** | Única | Componente UI para solicitud y seguimiento de pruebas de DNA |
| **WebForm Certificado** | Única | Componente UI para visualización y descarga de certificados |
| **WebForm Consentimiento** | Única | Componente UI para gestión de consentimiento GDPR Art. 9 |
| **Laboratorio Interface** | Única | Interface REST para comunicación con laboratorios de DNA |
| **WAHO Interface** | Única | Interface REST para validación con stud book WAHO |
| **ISAG Interface** | Única | Interface REST para validación de estándares ISAG |
| **HL7 Interface** | Única | Interface FHIR REST para intercambio de datos genómicos |
| **Consentimiento Interface** | Única | Interface REST para gestión de consentimientos |
| **Export Interface** | Única | Interface REST para exportación en HL7 FHIR Genomics |

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory/Ethics |
|----|---------|-----------------|-----|------------------|-------------------|
| **C-001** | GenealogiaCoordinator | Coordina todas las operaciones de gestión de genealogía | < 2500ms total | RF-001 a RF-030 | GDPR Art. 9, WAHO, ISAG, SENASA |
| **C-002** | ValidadorGenealogia | Valida consistencia de genealogía (aciclicidad, existencia de padres) | < 200ms | RF-002 | — |
| **C-003** | GestorPruebasDNA | Gestiona ciclo de vida de pruebas de DNA | < 500ms | RF-006 a RF-012 | ISAG 2023 |
| **C-004** | GestorCertificados | Gestiona emisión y validación de certificados | < 500ms | RF-018, RF-021, RF-022 | WAHO, PQC + LTV |
| **C-005** | GestorConsentimientos | Gestiona consentimientos explícitos versionados | < 200ms | RF-023, RF-024 | GDPR Art. 7, 9 |
| **C-006** | LaboratorioIntegration | Integra con laboratorios de DNA externos | < 5000ms | RF-008, RF-029 | ISAG |
| **C-007** | WAHOValidator | Valida genealogía con reglas WAHO Stud Book | < 1000ms | RF-021, RF-022, RF-027 | WAHO Stud Book Rules |
| **C-008** | ISAGValidator | Valida resultados de DNA con estándares ISAG | < 500ms | RF-009, RF-011 | ISAG 2023 Panel |
| **C-009** | SENASANotifier | Notifica certificaciones a SENASA | < 2000ms | RF-028 | SENASA Res. 211/2019 |
| **C-010** | AuditTrailManager | Gestiona audit trail inmutable | < 500ms | RF-015, RF-016, RF-017 | ISO 27001 A.12 |
| **C-011** | EventPublisher | Publica eventos de dominio en Kafka | < 20ms | RF-015 | — |
| **C-012** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-018 | RFC 3126, RFC 3161 |
| **C-013** | FirmaDigitalValidator | Valida firma digital del Veterinario/Genetista | < 200ms | RF-010 | — |
| **C-014** | ExportadorDocumentacion | Exporta documentación en formatos estándar | < 1000ms | RF-005, RF-019, RF-030 | HL7 FHIR R4 Genomics |
| **C-015** | FallbackManager | Gestiona fallbacks graceful | < 100ms | RF-026 | — |
| **C-016** | JobScheduler | Programa jobs de reintento | < 100ms | RF-026 | — |
| **C-017** | ReconciliationService | Reconcilia datos con sistemas externos | < 5000ms | RF-026 | — |
| **C-018** | FHIRConverter | Convierte datos a formato HL7 FHIR Genomics | < 500ms | RF-030 | HL7 FHIR R4 Genomics |
| **C-019** | GestorDatosGeneticos | Gestiona cifrado de datos genéticos | < 200ms | RF-027 | GDPR Art. 9 |
| **C-020** | CalculadorWright | Calcula coeficiente de endogamia con algoritmo de Wright | < 200ms | RF-013, RF-014 | Wright's Coefficient |
| **C-021** | GestorJustificaciones | Gestiona justificaciones cifradas | < 200ms | RF-005 | GDPR Art. 5, 7 |
| **C-022** | ConsentimientoValidator | Valida consentimiento explícito | < 100ms | RF-023, RF-024 | GDPR Art. 7, 9 |

### 7.2. Descripción Detallada de Controls

#### **C-001: GenealogiaCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones de gestión de genealogía y certificación genética |
| **Dependencias** | C-002 a C-022, B-001 a B-016 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-010 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-030 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-015 (todos) |
| **Regulatory** | GDPR Art. 9, WAHO Stud Book Rules, ISAG 2023, SENASA Res. 211/2019, Ley 14.346, HL7 FHIR R4 Genomics |

**Métodos públicos:**

```typescript
class GenealogiaCoordinator {
  async registrarGenealogia(command: RegistrarGenealogiaCommand, actor: ActorContext): Promise<Result<GenealogiaResponse, Error>>;
  async solicitarPruebaDNA(command: SolicitarPruebaDNACommand, actor: ActorContext): Promise<Result<PruebaDNAResponse, Error>>;
  async validarParentesco(command: ValidarParentescoCommand, actor: ActorContext): Promise<Result<ValidacionParentescoResponse, Error>>;
  async calcularEndogamia(equinoId: UUID, actor: ActorContext): Promise<Result<CoeficienteEndogamiaResponse, Error>>;
  async certificarPurezaRaza(command: CertificarPurezaRazaCommand, actor: ActorContext): Promise<Result<CertificadoResponse, Error>>;
  async consultarCertificado(certificadoId: UUID, actor: ActorContext): Promise<Result<CertificadoResponse, Error>>;
  async exportarDocumentacion(command: ExportarDocumentacionCommand, actor: ActorContext): Promise<Result<ExportFileResponse, Error>>;
  async gestionarConsentimiento(command: GestionarConsentimientoCommand, actor: ActorContext): Promise<Result<ConsentimientoResponse, Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateConsentimiento(equinoId: UUID): Promise<Result<boolean, Error>>;
  private async validateFirmaDigital(firma: FirmaDigital): Promise<Result<boolean, Error>>;
  private async validateLaboratorio(laboratorioId: UUID): Promise<Result<boolean, Error>>;
  private async validateGenealogiaConsistency(genealogia: Genealogia): Promise<Result<boolean, Error>>;
  private async calcularCoeficienteEndogamia(genealogia: Genealogia): Promise<Result<CoeficienteEndogamia, Error>>;
  private async validarConcordanciaDNA(resultado: ResultadoConcordancia, umbral: decimal): Promise<Result<boolean, Error>>;
  private async validarPurezaRazaWAHO(genealogia: Genealogia): Promise<Result<boolean, Error>>;
  private async cifrarDatosGeneticos(datos: any): Promise<Result<any, Error>>;
  private async persistData(genealogia: Genealogia): Promise<Result<void, Error>>;
  private async logAuditEntry(actorDID: DID, action: string, resource: string): Promise<Result<void, Error>>;
  private async publishEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async sincronizarConUMA06(genealogia: Genealogia): Promise<Result<void, Error>>;
  private async sincronizarConUMA15(genealogia: Genealogia): Promise<Result<void, Error>>;
  private async sincronizarConUMA17(certificado: CertificadoDNA): Promise<Result<void, Error>>;
  private async notificarSENASA(certificado: CertificadoDNA): Promise<Result<void, Error>>;
  private async exportarFHIR(genealogia: Genealogia): Promise<Result<FHIRBundle, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateConsentimiento() → ConsentimientoValidator
4. validateFirmaDigital() → FirmaDigitalValidator
5. validateLaboratorio() → LaboratorioIntegration
6. validateGenealogiaConsistency() → ValidadorGenealogia
7. calcularCoeficienteEndogamia() → CalculadorWright
8. validarConcordanciaDNA() → ISAGValidator
9. validarPurezaRazaWAHO() → WAHOValidator
10. cifrarDatosGeneticos() → GestorDatosGeneticos
11. persistData() → Genealogia (ACID transaction)
12. logAuditEntry() → AuditTrailManager
13. publishEvents() → EventPublisher (Kafka)
14. sealEvents() → SealingManager (KIZUSHI)
15. sincronizarConUMA06() → UMA06Integration
16. sincronizarConUMA15() → UMA15Integration
17. sincronizarConUMA17() → UMA17Integration
18. notificarSENASA() → SENASANotifier
19. exportarFHIR() → FHIRConverter
```

---

#### **C-002: ValidadorGenealogia**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar consistencia de genealogía (aciclicidad, existencia de padres, nivel de genealogía) |
| **Dependencias** | Genealogia, EquinoRepository |
| **Patrón** | Chain of Responsibility |
| **RFs Relacionados** | RF-002 |
| **RNFs Relacionados** | RNF-005 |
| **Algoritmos** | DFS para detección de ciclos, BFS para validación de niveles |

**Métodos públicos:**

```typescript
class ValidadorGenealogia {
  async validarAciclicidad(genealogia: Genealogia): Promise<Result<boolean, Error>>;
  async validarExistenciaPadres(genealogia: Genealogia): Promise<Result<boolean, Error>>;
  async validarNivelGenealogia(genealogia: Genealogia): Promise<Result<boolean, Error>>;
  async validarPadresUnicos(genealogia: Genealogia): Promise<Result<boolean, Error>>;
  async validarConsistenciaCompleta(genealogia: Genealogia): Promise<Result<boolean, Error>>;
}
```

---

#### **C-020: CalculadorWright**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Algorithm Control |
| **Responsabilidad** | Calcular coeficiente de endogamia usando algoritmo de Wright |
| **Dependencias** | Genealogia, AlgoritmoWright VO |
| **Patrón** | Strategy (diferentes implementaciones de algoritmo) |
| **RFs Relacionados** | RF-013, RF-014 |
| **RNFs Relacionados** | RNF-003 |
| **Algoritmos** | Wright's Coefficient of Inbreeding, Path Coefficient Method |
| **Complejidad** | O(V + E) donde V = vértices (equinos), E = aristas (relaciones padre-hijo) |

**Métodos públicos:**

```typescript
class CalculadorWright {
  async calcularCoeficiente(genealogia: Genealogia): Promise<Result<CoeficienteEndogamia, Error>>;
  async calcularNivelEndogamia(coeficiente: CoeficienteEndogamia): Promise<Result<NivelEndogamiaEnum, Error>>;
  async detectarEndogamiaAlta(genealogia: Genealogia, umbral: decimal): Promise<Result<AlertaEndogamia, Error>>;
  async detectarEndogamiaCritica(genealogia: Genealogia, umbral: decimal): Promise<Result<AlertaEndogamia, Error>>;
  
  private pathCoefficientMethod(genealogia: Genealogia): decimal;
  private commonAncestors(genealogia: Genealogia): Equino[];
  private inbreedingCoefficient(equino: Equino, ancestroComun: Equino): decimal;
}
```

---

#### **C-006: LaboratorioIntegration**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Integration Control |
| **Responsabilidad** | Integrar con laboratorios de DNA externos para procesamiento de muestras |
| **Dependencias** | LaboratorioDNA, LaboratorioCertificado, FallbackManager, JobScheduler |
| **Patrón** | Circuit Breaker + Retry + Fallback |
| **RFs Relacionados** | RF-008, RF-029 |
| **RNFs Relacionados** | RNF-001, RNF-006 |
| **Timeout** | 5000ms |
| **Retry Policy** | 3 intentos con backoff exponencial (1min, 5min, 15min) |
| **Fallback** | Laboratorio alternativo + buffer local |

**Métodos públicos:**

```typescript
class LaboratorioIntegration {
  async enviarMuestra(prueba: PruebaDNA): Promise<Result<void, Error>>;
  async recibirResultados(pruebaId: UUID): Promise<Result<ResultadoConcordancia, Error>>;
  async validarLaboratorioCertificado(laboratorioId: UUID): Promise<Result<boolean, Error>>;
  async fallbackALaboratorioAlternativo(prueba: PruebaDNA): Promise<Result<void, Error>>;
  
  private circuitBreaker: CircuitBreaker;
  private retryPolicy: RetryPolicy;
  private fallbackManager: FallbackManager;
}
```

---

#### **C-007: WAHOValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar genealogía según reglas de WAHO Stud Book |
| **Dependencias** | WAHO Interface, FallbackManager |
| **Patrón** | Circuit Breaker + Cache + Fallback |
| **RFs Relacionados** | RF-021, RF-022, RF-027 |
| **RNFs Relacionados** | RNF-005 |
| **Timeout** | 1000ms |
| **Cache TTL** | 24h para reglas WAHO |
| **Fallback** | Validación local con reglas cacheadas |

**Métodos públicos:**

```typescript
class WAHOValidator {
  async validarPurezaRaza(genealogia: Genealogia, raza: string): Promise<Result<CertificadoPureza, Error>>;
  async validarReglasWAHO(genealogia: Genealogia): Promise<Result<boolean, Error>>;
  async obtenerReglasWAHO(raza: string): Promise<Result<ReglasWAHO, Error>>;
  
  private circuitBreaker: CircuitBreaker;
  private cache: RedisCache;
  private fallbackManager: FallbackManager;
}
```

---

#### **C-008: ISAGValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar resultados de DNA con estándares ISAG 2023 Panel |
| **Dependencias** | ISAG Interface, PanelISAG VO |
| **Patrón** | Circuit Breaker + Cache |
| **RFs Relacionados** | RF-009, RF-011 |
| **RNFs Relacionados** | RNF-005 |
| **Timeout** | 500ms |
| **Cache TTL** | 24h para paneles ISAG |

**Métodos públicos:**

```typescript
class ISAGValidator {
  async validarResultadoDNA(resultado: ResultadoConcordancia, panel: PanelISAG): Promise<Result<boolean, Error>>;
  async validarMarcadoresGeneticos(marcadores: MarcadorGenetico[], panel: PanelISAG): Promise<Result<boolean, Error>>;
  async obtenerPanelISAG(version: string): Promise<Result<PanelISAG, Error>>;
  
  private circuitBreaker: CircuitBreaker;
  private cache: RedisCache;
}
```

---

#### **C-019: GestorDatosGeneticos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Security Control |
| **Responsabilidad** | Gestionar cifrado de datos genéticos sensibles (GDPR Art. 9) |
| **Dependencias** | AWS KMS, HashiCorp Vault |
| **Patrón** | Encryption + Key Rotation |
| **RFs Relacionados** | RF-027 |
| **RNFs Relacionados** | RNF-008 |
| **Algoritmo** | AES-256-GCM |
| **Key Rotation** | Cada 90 días |

**Métodos públicos:**

```typescript
class GestorDatosGeneticos {
  async cifrar(datos: any): Promise<Result<any, Error>>;
  async descifrar(datosCifrados: any): Promise<Result<any, Error>>;
  async cryptoShredding(datosCifrados: any): Promise<Result<void, Error>>;
  async rotarClaves(): Promise<Result<void, Error>>;
  
  private encryptionKey: string;
  private kmsClient: AWSKMS;
  private vaultClient: HashiCorpVault;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory/Ethics |
|----|--------|------|----------------|------------------|-------------------|
| **E-001** | Genealogia | Aggregate Root | ✅ Sí | RF-001 a RF-005, RF-013 a RF-014, RF-017, RF-025 a RF-030 | GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346 |
| **E-002** | PruebaDNA | Entity | ❌ No | RF-006 a RF-012 | ISAG 2023, GDPR Art. 9 |
| **E-003** | CertificadoDNA | Entity | ❌ No | RF-018, RF-021, RF-022 | WAHO, PQC + LTV |
| **E-004** | ConsentimientoDNA | Entity | ❌ No | RF-023, RF-024 | GDPR Art. 7, 9 |
| **E-005** | LaboratorioDNA | Entity | ❌ No | RF-008, RF-029 | ISAG |
| **E-006** | MarcadorGenetico | Entity | ❌ No | RF-009 | ISAG 2023 |

### 8.2. Descripción Detallada de Entities

#### **E-001: Genealogia (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones de gestión de genealogía y certificación genética |
| **Invariantes** | INV-UC11-001 a INV-UC11-020 |
| **Relaciones** | 0..* PruebaDNA, 0..* CertificadoDNA, 0..* ConsentimientoDNA, 0..1 CoeficienteEndogamia, 1 FirmaDigital, 1 Justificacion, 1..* AuditEntry |
| **RFs Relacionados** | RF-001 a RF-005, RF-013 a RF-014, RF-017, RF-025 a RF-030 |
| **RNFs Relacionados** | RNF-001 a RNF-015 |
| **Regulatory** | GDPR Art. 9, WAHO Stud Book Rules, ISAG 2023, SENASA Res. 211/2019, Ley 14.346, HL7 FHIR R4 Genomics |

**Métodos públicos:**

```typescript
class Genealogia extends AggregateRoot {
  static load(id: UUID, repo: GenealogiaRepository): Promise<Result<Genealogia, Error>>;
  registrarGenealogia(padreId: UUID, madreId: UUID, abuelos: UUID[], actor: ActorContext): Result<Genealogia, Error>;
  solicitarPruebaDNA(tipoPrueba: TipoPruebaEnum, laboratorio: LaboratorioDNA, muestra: MuestraDNA, actor: ActorContext): Result<PruebaDNA, Error>;
  validarParentesco(pruebaId: UUID, resultado: ResultadoConcordancia, actor: ActorContext): Result<PruebaDNA, Error>;
  certificarPurezaRaza(raza: string, reglasWAHO: ReglasWAHO, actor: ActorContext): Result<CertificadoDNA, Error>;
  calcularCoeficienteEndogamia(): Result<CoeficienteEndogamia, Error>;
  detectarEndogamiaAlta(umbral: decimal): Result<AlertaEndogamia, Error>;
  detectarInconsistenciaParentesco(resultado: ResultadoConcordancia): Result<AlertaInconsistencia, Error>;
  otorgarConsentimiento(propietarioDID: DID, texto: string, fechaExpiracion: DateTime): Result<ConsentimientoDNA, Error>;
  renovarConsentimiento(consentimientoId: UUID, actor: ActorContext): Result<ConsentimientoDNA, Error>;
  revocarConsentimiento(consentimientoId: UUID, actor: ActorContext): Result<ConsentimientoDNA, Error>;
  exportarDocumentacion(formato: FormatoExportacionEnum, rangoFechas: PeriodoVigencia, actor: ActorContext): Result<ExportFile, Error>;
  sincronizarConUMA06(): Result<void, Error>;
  sincronizarConUMA15(): Result<void, Error>;
  sincronizarConUMA17(): Result<void, Error>;
  validarConWAHO(): Result<void, Error>;
  notificarSENASA(): Result<void, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-002: PruebaDNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una prueba de DNA realizada a un equino |
| **Invariantes** | INV-PRUEBA-001 a INV-PRUEBA-007 |
| **Relaciones** | Pertenece a 1 Genealogia; tiene 0..* MarcadorGenetico, 1 LaboratorioDNA, 1 PanelISAG, 0..1 ResultadoConcordancia, 1 MuestraDNA |
| **RFs Relacionados** | RF-006 a RF-012 |
| **RNFs Relacionados** | RNF-002, RNF-005, RNF-006, RNF-008 |
| **Regulatory** | ISAG 2023 Panel, GDPR Art. 9 |

**Métodos públicos:**

```typescript
class PruebaDNA extends Entity {
  static crear(genealogiaId: UUID, laboratorioId: UUID, tipoPrueba: TipoPruebaEnum, muestra: MuestraDNA, panelISAG: PanelISAG, veterinarioDID: DID, fechaTomaMuestra: DateTime): Result<PruebaDNA, Error>;
  procesarResultado(resultado: ResultadoConcordancia, genetistaDID: DID, fechaRecepcion: DateTime): Result<PruebaDNA, Error>;
  validarResultado(resultado: ResultadoConcordancia): Result<PruebaDNA, Error>;
  certificar(): Result<PruebaDNA, Error>;
  esVigente(): boolean;
}
```

---

#### **E-003: CertificadoDNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un certificado oficial de DNA emitido para un equino |
| **Invariantes** | INV-CERT-001 a INV-CERT-004 |
| **Relaciones** | Pertenece a 1 PruebaDNA; tiene 0..1 CertificadoPureza, 1 FirmaDigital, 1 AuditEntry |
| **RFs Relacionados** | RF-018, RF-021, RF-022 |
| **RNFs Relacionados** | RNF-010, RNF-011 |
| **Regulatory** | WAHO Stud Book Rules, PQC + LTV |

**Métodos públicos:**

```typescript
class CertificadoDNA extends Entity {
  static crear(pruebaId: UUID, tipoCertificado: TipoCertificadoEnum, certificadoPureza: CertificadoPureza, firmaDigital: FirmaDigital, auditEntry: AuditEntry): Result<CertificadoDNA, Error>;
  emitir(): Result<CertificadoDNA, Error>;
  sellarConPQC(): Result<CertificadoDNA, Error>;
  esVigente(): boolean;
}
```

---

#### **E-004: ConsentimientoDNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar el consentimiento explícito del propietario para pruebas de DNA (GDPR Art. 9) |
| **Invariantes** | INV-CONSENT-001 a INV-CONSENT-005 |
| **Relaciones** | Pertenece a 1 Genealogia; tiene 1 ConsentimientoVersion, 0..1 ConfiguracionUmbrales |
| **RFs Relacionados** | RF-023, RF-024 |
| **RNFs Relacionados** | RNF-007 |
| **Regulatory** | GDPR Art. 7, 9 |

**Métodos públicos:**

```typescript
class ConsentimientoDNA extends Entity {
  static crear(equinoId: UUID, propietarioDID: DID, textoConsentimiento: string, fechaOtorgamiento: DateTime, fechaExpiracion: DateTime): Result<ConsentimientoDNA, Error>;
  renovar(nuevoTexto: string, nuevaFechaExpiracion: DateTime, actor: ActorContext): Result<ConsentimientoDNA, Error>;
  revocar(actor: ActorContext): Result<ConsentimientoDNA, Error>;
  esVigente(): boolean;
  esValido(): boolean;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory/Ethics |
|----|-------|------|------------|------------|-------------------|
| **A-001** | Veterinario | Primario (Humano) | Media (semanal) | 🔴 Crítica | Firma digital, toma de muestras |
| **A-002** | Genetista | Primario (Humano) | Media (semanal) | 🔴 Crítica | Firma digital, validación genética |
| **A-003** | Coordinador | Primario (Humano) | Alta (diaria) | 🟠 Alta | Gestión operativa de genealogía |
| **A-004** | Propietario | Primario (Humano) | Media (semanal) | 🟠 Alta | Consentimiento (GDPR Art. 9), consulta, exportación |
| **A-005** | Laboratorio DNA | Primario (Sistema/Humano) | Alta (por muestra) | 🔴 Crítica | Procesamiento de muestras, envío de resultados |
| **A-006** | ValidadorGenealogia | Secundario (Sistema) | Alta (por operación) | 🔴 Crítica | Validación de consistencia genealógica |
| **A-007** | UMA-06 | Secundario (Sistema) | Media (por nacimiento) | 🔴 Alta | Datos de nacimiento |
| **A-008** | UMA-15 | Secundario (Sistema) | Alta (por cambio) | 🔴 Alta | Perfil integral |
| **A-009** | UMA-17 | Secundario (Sistema) | Alta (por certificación) | 🔴 Alta | Pasaporte de vida |
| **A-010** | KIZUSHI | Secundario (Sistema) | Alta (por operación) | 🔴 Crítica | Audit trail inmutable, sellado PQC + LTV |
| **A-011** | WAHO | Secundario (Sistema) | Media (por certificación) | 🔴 Alta | Reglas de stud book |
| **A-012** | ISAG | Secundario (Sistema) | Media (por validación) | 🟠 Alta | Estándares de marcadores genéticos |
| **A-013** | SENASA | Secundario (Sistema) | Media (por certificación) | 🟠 Alta | Notificación regulatoria |
| **A-014** | HL7 FHIR | Secundario (Sistema) | Baja (por exportación) | 🟠 Alta | Intercambio de datos genómicos |

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC11 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Veterinario → WebFormGenealogia |
| **R2** | Boundary → Control | ✅ Cumplida | WebFormGenealogia → GenealogiaCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | GenealogiaCoordinator → Genealogia |
| **R4** | Control → Control | ✅ Cumplida | GenealogiaCoordinator → CalculadorWright |
| **R5** | Entity → Entity | ✅ Cumplida | Genealogia → PruebaDNA |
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
        R1["R1: Actor → Boundary\n(Veterinario → WebFormGenealogia)"]
        R2["R2: Boundary → Control\n(WebFormGenealogia → GenealogiaCoordinator)"]
        R3["R3: Control → Entity\n(GenealogiaCoordinator → Genealogia)"]
        R4["R4: Control → Control\n(GenealogiaCoordinator → CalculadorWright)"]
        R5["R5: Entity → Entity\n(Genealogia → PruebaDNA)"]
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
| **WebForm Genealogia (B-001)** | RF-001 a RF-005 | 16.7% |
| **WebForm Prueba DNA (B-002)** | RF-006 a RF-012 | 23.3% |
| **WebForm Certificado (B-003)** | RF-018, RF-021, RF-022 | 10% |
| **WebForm Consentimiento (B-004)** | RF-023, RF-024 | 6.7% |
| **API Endpoint (B-005)** | RF-001 a RF-030 | 100% |
| **Laboratorio Interface (B-006)** | RF-008, RF-029 | 6.7% |
| **WAHO Interface (B-007)** | RF-021, RF-022, RF-027 | 10% |
| **ISAG Interface (B-008)** | RF-009, RF-011 | 6.7% |
| **SENASA Interface (B-009)** | RF-028 | 3.3% |
| **KIZUSHI Interface (B-010)** | RF-015, RF-018 | 6.7% |
| **HL7 Interface (B-011)** | RF-030 | 3.3% |
| **UMA-06/15/17 Interface (B-012/013/014)** | RF-025, RF-026 | 6.7% |
| **Consentimiento Interface (B-015)** | RF-023, RF-024 | 6.7% |
| **Export Interface (B-016)** | RF-005, RF-019, RF-030 | 10% |
| **GenealogiaCoordinator (C-001)** | RF-001 a RF-030 | 100% |
| **ValidadorGenealogia (C-002)** | RF-002 | 3.3% |
| **GestorPruebasDNA (C-003)** | RF-006 a RF-012 | 23.3% |
| **GestorCertificados (C-004)** | RF-018, RF-021, RF-022 | 10% |
| **GestorConsentimientos (C-005)** | RF-023, RF-024 | 6.7% |
| **LaboratorioIntegration (C-006)** | RF-008, RF-029 | 6.7% |
| **WAHOValidator (C-007)** | RF-021, RF-022, RF-027 | 10% |
| **ISAGValidator (C-008)** | RF-009, RF-011 | 6.7% |
| **SENASANotifier (C-009)** | RF-028 | 3.3% |
| **AuditTrailManager (C-010)** | RF-015, RF-016, RF-017 | 10% |
| **EventPublisher (C-011)** | RF-015 | 3.3% |
| **SealingManager (C-012)** | RF-018 | 3.3% |
| **FirmaDigitalValidator (C-013)** | RF-010 | 3.3% |
| **ExportadorDocumentacion (C-014)** | RF-005, RF-019, RF-030 | 10% |
| **FallbackManager (C-015)** | RF-026 | 3.3% |
| **JobScheduler (C-016)** | RF-026 | 3.3% |
| **ReconciliationService (C-017)** | RF-026 | 3.3% |
| **FHIRConverter (C-018)** | RF-030 | 3.3% |
| **GestorDatosGeneticos (C-019)** | RF-027 | 3.3% |
| **CalculadorWright (C-020)** | RF-013, RF-014 | 6.7% |
| **GestorJustificaciones (C-021)** | RF-005 | 3.3% |
| **ConsentimientoValidator (C-022)** | RF-023, RF-024 | 6.7% |
| **Genealogia (E-001)** | RF-001 a RF-005, RF-013 a RF-014, RF-017, RF-025 a RF-030 | 40% |
| **PruebaDNA (E-002)** | RF-006 a RF-012 | 23.3% |
| **CertificadoDNA (E-003)** | RF-018, RF-021, RF-022 | 10% |
| **ConsentimientoDNA (E-004)** | RF-023, RF-024 | 6.7% |
| **LaboratorioDNA (E-005)** | RF-008, RF-029 | 6.7% |
| **MarcadorGenetico (E-006)** | RF-009 | 3.3% |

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
| **Privacy (Datos Genéticos)** | RE-001, RE-004 | 50% |
| **Consent** | RE-002 | 25% |
| **Transparency** | RE-001 | 25% |
| **Accountability** | RE-003 | 25% |
| **Data Minimization** | RE-004 | 25% |
| **Animal Welfare** | RE-005 | 25% |
| **Scientific Integrity** | RE-006 | 25% |
| **TOTAL** | **4 REs aplicables** | **100%** |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory/Ethics |
|--------------------------------|----------------|------|-------------------|
| **Seleccionar equino y solicitar genealogía** | WebFormGenealogia, API | Boundary | GDPR Art. 9 |
| **Ingresar datos de padre, madre y abuelos** | WebFormGenealogia | Boundary | — |
| **Solicitar prueba de DNA** | WebFormPruebaDNA, API | Boundary | GDPR Art. 9 |
| **Otorgar consentimiento explícito** | WebFormConsentimiento, Consentimiento_IF | Boundary | GDPR Art. 7, 9 |
| **Validar consistencia genealógica** | ValidadorGenealogia | Control | — |
| **Validar existencia de padres** | ValidadorGenealogia | Control | — |
| **Calcular coeficiente de endogamia** | CalculadorWright | Control | Wright's Coefficient |
| **Procesar muestra de DNA** | LaboratorioIntegration, Laboratorio_IF | Control + Boundary | ISAG 2023 |
| **Enviar resultados de DNA** | Laboratorio, Laboratorio_IF | Actor + Boundary | ISAG 2023 |
| **Validar resultados de DNA** | ISAGValidator, ISAG_IF | Control + Boundary | ISAG 2023 Panel |
| **Firmar digitalmente validación** | FirmaDigitalValidator | Control | — |
| **Certificar pureza de raza** | WAHOValidator, WAHO_IF | Control + Boundary | WAHO Stud Book Rules |
| **Cifrar datos genéticos** | GestorDatosGeneticos | Control | GDPR Art. 9 |
| **Registrar genealogía y resultados** | GenealogiaCoordinator, Genealogia | Control + Entity | — |
| **Registrar en audit trail** | AuditTrailManager, KIZUSHI_IF | Control + Boundary | ISO 27001 |
| **Sellar con PQC + LTV** | SealingManager, KIZUSHI_IF | Control + Boundary | RFC 3126, RFC 3161 |
| **Sincronizar con UMA-06/15/17** | UMA06_IF, UMA15_IF, UMA17_IF | Boundary | — |
| **Notificar a SENASA** | SENASANotifier, SENASA_IF | Control + Boundary | SENASA Res. 211/2019 |
| **Exportar documentación** | ExportadorDocumentacion, FHIRConverter, HL7_IF, Export_IF | Control + Boundary | HL7 FHIR R4 Genomics |
| **Fallback de sincronización** | FallbackManager, JobScheduler | Control | — |
| **Reconciliar con sistemas externos** | ReconciliationService | Control | — |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 16 | 35.6% |
| **Control** | 24 | 53.3% |
| **Entity** | 5 | 11.1% |
| **TOTAL** | **45** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación Genealógica** | 8 | 17.8% |
| **Pruebas de DNA** | 10 | 22.2% |
| **Certificación** | 6 | 13.3% |
| **Consentimiento** | 4 | 8.9% |
| **Cifrado/Seguridad** | 5 | 11.1% |
| **Registro/Audit** | 6 | 13.3% |
| **Sincronización** | 8 | 17.8% |
| **Exportación** | 3 | 6.7% |
| **Fallback/Reconciliación** | 3 | 6.7% |
| **Otras** | 2 | 4.4% |
| **TOTAL** | **45** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Solicitada (PruebaDNA)** | GenealogiaCoordinator, GestorPruebasDNA, ConsentimientoValidator, LaboratorioIntegration |
| **MuestraTomada (PruebaDNA)** | GestorPruebasDNA, FirmaDigitalValidator, GestorDatosGeneticos |
| **EnProcesamiento (PruebaDNA)** | LaboratorioIntegration, JobScheduler, FallbackManager |
| **ResultadosRecibidos (PruebaDNA)** | LaboratorioIntegration, ISAGValidator, GestorPruebasDNA |
| **Validada (PruebaDNA)** | ISAGValidator, FirmaDigitalValidator, CalculadorWright, GestorPruebasDNA |
| **Certificada (PruebaDNA)** | GestorCertificados, SealingManager, AuditTrailManager, SENASANotifier, UMA15Integration, UMA17Integration, WAHOValidator |
| **Rechazada (PruebaDNA)** | ISAGValidator, CalculadorWright, GestorPruebasDNA, AuditTrailManager |
| **Cancelada (PruebaDNA)** | GestorPruebasDNA, FallbackManager, JobScheduler |
| **Borrador (CertificadoDNA)** | GestorCertificados, FirmaDigitalValidator |
| **PendienteFirma (CertificadoDNA)** | GestorCertificados, FirmaDigitalValidator |
| **Emitido (CertificadoDNA)** | GestorCertificados, SealingManager, AuditTrailManager, SENASANotifier, WAHOValidator |
| **Revocado (CertificadoDNA)** | GestorCertificados, AuditTrailManager, SENASANotifier, WAHOValidator |
| **Vencido (CertificadoDNA)** | GestorCertificados, JobScheduler |
| **Pendiente (ConsentimientoDNA)** | GestorConsentimientos, ConsentimientoValidator |
| **Otorgado (ConsentimientoDNA)** | GestorConsentimientos, ConsentimientoValidator, GestorDatosGeneticos |
| **Renovado (ConsentimientoDNA)** | GestorConsentimientos, ConsentimientoValidator |
| **Revocado (ConsentimientoDNA)** | GestorConsentimientos, ConsentimientoValidator, GestorDatosGeneticos |
| **Expirado (ConsentimientoDNA)** | GestorConsentimientos, JobScheduler |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 8 (PruebaDNA) + 5 (CertificadoDNA) + 5 (ConsentimientoDNA) = 18 |
| **Estados cubiertos por componentes** | 18 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 6 (Certificada, Emitido, Revocado Cert, Otorgado, Revocado Cons, Expirado) |
| **Estados éticos** | 4 (Solicitada con consentimiento, MuestraTomada con firma, Otorgado con GDPR Art. 9, Revocado con crypto-shredding) |
| **Estados de fallback** | 2 (EnProcesamiento con fallback, Cancelada con fallback) |
| **Estados de integración** | 4 (Certificada, Emitido, Revocado Cert, Vencido) |
| **Estados con múltiples componentes** | 12 |
| **Estados con un solo componente** | 6 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Registro Completo de Genealogía con Certificación DNA

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'actorBkg': '#3498db', 'actorBorder': '#2980b9', 'actorTextColor': '#fff', 'actorLineColor': '#95a5a6', 'signalColor': '#ecf0f1', 'signalTextColor': '#ecf0f1', 'noteBkgColor': '#34495e', 'noteTextColor': '#ecf0f1', 'noteBorderColor': '#95a5a6', 'activationBkgColor': '#2ecc71', 'activationBorderColor': '#27ae60'}}}%%
sequenceDiagram
    autonumber
    
    actor Coord as Coordinador
    participant Web as WebFormGenealogia
    participant API as API_Endpoint
    participant GenealogiaCoord as GenealogiaCoordinator
    participant ValGenealogia as ValidadorGenealogia
    participant ConsentimientoVal as ConsentimientoValidator
    participant GestorPruebas as GestorPruebasDNA
    participant LaboratorioInt as LaboratorioIntegration
    participant ISAGVal as ISAGValidator
    participant CalculadorW as CalculadorWright
    participant GestorCert as GestorCertificados
    participant WAHOVal as WAHOValidator
    participant GestorDatosGen as GestorDatosGeneticos
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Seal as SealingManager
    participant Event as EventPublisher
    participant Kafka as Kafka
    participant UMA15 as UMA-15_API
    participant UMA17 as UMA-17_API
    participant SENASA as SENASA_API

    rect rgb(20, 60, 100)
        Note over Coord,API: == Inicio de Registro de Genealogía ==
        Coord ->> Web: registrarGenealogia(padre, madre, abuelos)<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/genealogias<br/>{body: RegistrarGenealogiaCommand}<br/>[< 500ms]
        activate API
        API ->> GenealogiaCoord: registrarGenealogia(command, actor)<br/>[< 2500ms total]
        activate GenealogiaCoord
    end

    rect rgb(30, 70, 50)
        Note over GenealogiaCoord,ConsentimientoVal: == Validación de Consentimiento GDPR Art. 9 ==
        GenealogiaCoord ->> ConsentimientoVal: validateConsentimiento(equinoId) [SLA: <100ms]
        activate ConsentimientoVal
        ConsentimientoVal -->> GenealogiaCoord: return Result<boolean>
        deactivate ConsentimientoVal
    end

    rect rgb(70, 50, 30)
        Note over GenealogiaCoord,ValGenealogia: == Validación de Consistencia Genealógica ==
        GenealogiaCoord ->> ValGenealogia: validarAciclicidad(genealogia) [SLA: <100ms]
        activate ValGenealogia
        ValGenealogia -->> GenealogiaCoord: return Result<boolean>
        deactivate ValGenealogia

        GenealogiaCoord ->> ValGenealogia: validarExistenciaPadres(genealogia) [SLA: <50ms]
        activate ValGenealogia
        ValGenealogia -->> GenealogiaCoord: return Result<boolean>
        deactivate ValGenealogia

        GenealogiaCoord ->> CalculadorW: calcularCoeficiente(genealogia) [SLA: <200ms]
        activate CalculadorW
        CalculadorW -->> GenealogiaCoord: return Result<CoeficienteEndogamia>
        deactivate CalculadorW
    end

    rect rgb(30, 70, 70)
        Note over GenealogiaCoord,GestorPruebas: == Solicitud de Prueba de DNA ==
        GenealogiaCoord ->> GestorPruebas: solicitarPruebaDNA(tipo, laboratorio, muestra) [SLA: <500ms]
        activate GestorPruebas
        GestorPruebas ->> LaboratorioInt: enviarMuestra(prueba) [SLA: <5000ms]
        activate LaboratorioInt
        LaboratorioInt -->> GestorPruebas: return Result<void>
        deactivate LaboratorioInt
        GestorPruebas -->> GenealogiaCoord: return Result<PruebaDNA>
        deactivate GestorPruebas
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,KIZ: == Persistencia y Auditoría ==
        critical Transacción ACID
            GenealogiaCoord ->> Audit: logAuditEntry(actor, "GenealogiaRegistrada", genealogiaId) [SLA: <500ms]
            activate Audit
            Audit ->> KIZ: logAudit(entry)
            activate KIZ
            KIZ -->> Audit: return confirmation
            deactivate KIZ
            Audit -->> GenealogiaCoord: return Result<void>
            deactivate Audit
        end
    end

    rect rgb(70, 70, 30)
        Note over GenealogiaCoord,Kafka: == Emisión de Eventos y Sellado ==
        GenealogiaCoord ->> Event: publishEvents(events) [SLA: <20ms async]
        activate Event
        Event ->> Kafka: publish(topic: "uma.genealogia.registrada", key, value)
        activate Kafka
        Kafka -->> Event: return ack
        deactivate Kafka
        Event -->> GenealogiaCoord: return Result<void>
        deactivate Event

        GenealogiaCoord ->> Seal: sealEvents(events) [SLA: <500ms]
        activate Seal
        par Sellado Criptográfico en Paralelo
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
        Seal -->> GenealogiaCoord: return Result<LTVArchive>
        deactivate Seal
    end

    rect rgb(50, 30, 70)
        Note over GenealogiaCoord,SENASA: == Sincronización con Sistemas Externos ==
        par Sincronización en Paralelo
            GenealogiaCoord ->> UMA15: sincronizarGenealogia(genealogia) [SLA: <500ms]
            activate UMA15
            UMA15 -->> GenealogiaCoord: return Result<void>
            deactivate UMA15
        and
            GenealogiaCoord ->> UMA17: sincronizarCertificados(certificados) [SLA: <500ms]
            activate UMA17
            UMA17 -->> GenealogiaCoord: return Result<void>
            deactivate UMA17
        and
            GenealogiaCoord ->> SENASA: notificarCertificacion(certificado) [SLA: <2000ms]
            activate SENASA
            SENASA -->> GenealogiaCoord: return Result<void>
            deactivate SENASA
        end
    end

    rect rgb(20, 60, 100)
        Note over GenealogiaCoord,Coord: == Respuesta al Cliente ==
        GenealogiaCoord -->> API: return GenealogiaResponse<br/>{HTTP 201 Created}
        deactivate GenealogiaCoord
        API -->> Web: return 201 + genealogia details
        deactivate API
        Web -->> Coord: showConfirmation("Genealogía registrada")
        deactivate Web
    end

    Note over GenealogiaCoord: **Orchestrator Principal:**<br/>Coordina todas las operaciones<br/>de gestión de genealogía y DNA
    Note over ConsentimientoVal: **Validación GDPR Art. 9:**<br/>Consentimiento explícito<br/>para datos genéticos
    Note over CalculadorW: **Algoritmo de Wright:**<br/>Cálculo de coeficiente<br/>de endogamia
    Note over Seal: **Sellado Criptográfico:**<br/>SHA-512 + Ed25519 + ML-DSA-65<br/>RFC 3161 + RFC 3126
    Note over LaboratorioInt: **Integración Laboratorio:**<br/>Circuit breaker + fallback<br/>asíncrono con reintentos
```

**Duración total estimada:** ~2500ms (p50), ~3500ms (p95)

---

### 14.2. Flujo 2: Fallback a Laboratorio Alternativo cuando Laboratorio Principal no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant GestorPruebas as GestorPruebasDNA
    participant LaboratorioInt as LaboratorioIntegration
    participant Laboratorio as Laboratorio_DNA_API
    participant Fallback as FallbackManager
    participant Job as JobScheduler

    rect rgb(50, 30, 70)
        Note over GestorPruebas,Laboratorio: == Intento de Envío de Muestra ==
        GestorPruebas ->> LaboratorioInt: enviarMuestra(prueba) [SLA: <5000ms]
        activate LaboratorioInt
        LaboratorioInt ->> Laboratorio: POST /v1/laboratorio/muestras<br/>[timeout: 5000ms]
        activate Laboratorio

        Laboratorio -->> LaboratorioInt: return Error {TIMEOUT OR CONNECTION_REFUSED}
        deactivate Laboratorio

        LaboratorioInt ->> LaboratorioInt: activateCircuitBreaker()
        Note right of LaboratorioInt: RNF-UMA-11-001:<br/>Circuit breaker se abre<br/>tras 5 fallos consecutivos

        LaboratorioInt -->> GestorPruebas: return Error
        deactivate LaboratorioInt
    end

    rect rgb(70, 30, 30)
        Note over LaboratorioInt,Fallback: == Activación de Fallback ==
        GestorPruebas ->> Fallback: handleLaboratorioFallback(prueba) [SLA: <100ms]
        activate Fallback

        Fallback ->> Fallback: storeInQueueLocal(prueba)
        Fallback ->> Job: scheduleRetryJob("enviar-muestra-laboratorio", pruebaId, delay: 60000) [SLA: <100ms]
        activate Job
        Job -->> Fallback: return Result<void>
        deactivate Job

        Fallback -->> GestorPruebas: return Result<void> {prueba en queue local}
        deactivate Fallback
    end

    rect rgb(30, 70, 70)
        Note over Job,Laboratorio: == Reintentos Asíncronos ==
        loop Exponential Backoff (1min, 5min, 15min, 1h, 6h)
            Job ->> LaboratorioInt: reintentarEnvioMuestra(pruebaId)
            activate LaboratorioInt
            LaboratorioInt ->> Laboratorio: POST /v1/laboratorio/muestras
            activate Laboratorio

            alt [Laboratorio disponible]
                Laboratorio -->> LaboratorioInt: return {status: "ok"}
                deactivate Laboratorio
                LaboratorioInt -->> Job: return Result<void>
                deactivate LaboratorioInt
            else [Laboratorio no disponible]
                Laboratorio -->> LaboratorioInt: return Error
                deactivate Laboratorio
                LaboratorioInt -->> Job: return Error
                deactivate LaboratorioInt
                Note right of Job: Programar siguiente reintento<br/>con backoff exponencial
            end
        end
    end

    Note over Fallback: **RF-UMA-11-026:**<br/>**BR-UMA-11-026:**<br/>Fallback de Sincronización<br/>Buffer local + reintento<br/>con backoff exponencial
```

**Duración total estimada:** ~700ms (p50), ~1000ms (p95)

---

### 14.3. Flujo 3: Validación de Parentesco con DNA y Detección de Inconsistencia

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Genetista
    participant Web as WebFormCertificado
    participant API as API_Endpoint
    participant GenealogiaCoord as GenealogiaCoordinator
    participant ISAGVal as ISAGValidator
    participant CalculadorW as CalculadorWright
    participant GestorCert as GestorCertificados
    participant WAHOVal as WAHOValidator
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Genetista,API: == Inicio de Validación de Parentesco ==
        Genetista ->> Web: seleccionarPruebaDNA("Validar Parentesco")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/pruebas-dna/{pruebaId}/validar<br/>{body: ValidarParentescoCommand}<br/>[< 500ms]
        activate API
        API ->> GenealogiaCoord: validarParentesco(command, actor)
        activate GenealogiaCoord
    end

    rect rgb(30, 70, 50)
        Note over GenealogiaCoord,ISAGVal: == Validación de Estándares ISAG ==
        GenealogiaCoord ->> ISAGVal: validarResultadoDNA(resultado, panelISAG) [SLA: <500ms]
        activate ISAGVal
        ISAGVal -->> GenealogiaCoord: return Result<boolean>
        deactivate ISAGVal
    end

    rect rgb(70, 50, 30)
        Note over GenealogiaCoord,CalculadorW: == Cálculo de Concordancia y Endogamia ==
        GenealogiaCoord ->> GenealogiaCoord: calcularConcordanciaGenetica(resultado) [SLA: <200ms]
        GenealogiaCoord ->> CalculadorW: calcularCoeficiente(genealogia) [SLA: <200ms]
        activate CalculadorW
        CalculadorW -->> GenealogiaCoord: return Result<CoeficienteEndogamia>
        deactivate CalculadorW
    end

    rect rgb(30, 70, 70)
        Note over GenealogiaCoord,GestorCert: == Decisión de Certificación ==
        alt [Concordancia >= 95% AND Endogamia <= 25%]
            GenealogiaCoord ->> GestorCert: certificarPurezaRaza(raza, reglasWAHO) [SLA: <500ms]
            activate GestorCert
            GestorCert ->> WAHOVal: validarPurezaRaza(genealogia, raza) [SLA: <1000ms]
            activate WAHOVal
            WAHOVal -->> GestorCert: return Result<CertificadoPureza>
            deactivate WAHOVal
            GestorCert -->> GenealogiaCoord: return Result<CertificadoDNA>
            deactivate GestorCert
        else [Concordancia < 95% OR Endogamia > 25%]
            GenealogiaCoord ->> GenealogiaCoord: generarAlertaInconsistencia()
            Note right of GenealogiaCoord: RF-UMA-11-012:<br/>Alerta de inconsistencia<br/>de parentesco
        end
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,KIZ: == Auditoría ==
        GenealogiaCoord ->> Audit: logAuditEntry(actor, "ParentescoValidado", pruebaId) [SLA: <500ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> GenealogiaCoord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over GenealogiaCoord,Genetista: == Respuesta ==
        GenealogiaCoord -->> API: return ValidacionParentescoResponse<br/>{HTTP 200 OK}
        deactivate GenealogiaCoord
        API -->> Web: return 200 + validacion details
        deactivate API
        Web -->> Genetista: showConfirmation("Parentesco validado")
        deactivate Web
    end

    Note over ISAGVal: **RF-UMA-11-009:**<br/>**BR-UMA-11-009:**<br/>Validación con estándares<br/>ISAG 2023 Panel
    Note over CalculadorW: **RF-UMA-11-013:**<br/>**BR-UMA-11-013:**<br/>Cálculo con algoritmo<br/>de Wright
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

### 14.4. Flujo 4: Gestión de Consentimiento con Crypto-Shredding (GDPR Art. 9)

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Prop as Propietario
    participant Web as WebFormConsentimiento
    participant API as API_Endpoint
    participant GenealogiaCoord as GenealogiaCoordinator
    participant ConsentimientoVal as ConsentimientoValidator
    participant GestorConsent as GestorConsentimientos
    participant GestorDatosGen as GestorDatosGeneticos
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Prop,API: == Inicio de Gestión de Consentimiento ==
        Prop ->> Web: gestionarConsentimiento("Revocar")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/consentimientos/{consentimientoId}/revocar<br/>{body: RevocarConsentimientoCommand}<br/>[< 500ms]
        activate API
        API ->> GenealogiaCoord: gestionarConsentimiento(command, actor)
        activate GenealogiaCoord
    end

    rect rgb(30, 70, 50)
        Note over GenealogiaCoord,ConsentimientoVal: == Validación de Consentimiento ==
        GenealogiaCoord ->> ConsentimientoVal: validateConsentimiento(consentimientoId) [SLA: <100ms]
        activate ConsentimientoVal
        ConsentimientoVal -->> GenealogiaCoord: return Result<boolean>
        deactivate ConsentimientoVal
    end

    rect rgb(70, 50, 30)
        Note over GenealogiaCoord,GestorDatosGen: == Crypto-Shredding de Datos Genéticos ==
        GenealogiaCoord ->> GestorDatosGen: cryptoShredding(datosGeneticos) [SLA: <500ms]
        activate GestorDatosGen
        GestorDatosGen ->> GestorDatosGen: rotarClavesCifrado()
        GestorDatosGen ->> GestorDatosGen: eliminarDatosDescifrables()
        GestorDatosGen -->> GenealogiaCoord: return Result<void>
        deactivate GestorDatosGen
    end

    rect rgb(30, 70, 70)
        Note over GenealogiaCoord,GestorConsent: == Actualización de Estado de Consentimiento ==
        GenealogiaCoord ->> GestorConsent: revocarConsentimiento(consentimientoId, actor) [SLA: <200ms]
        activate GestorConsent
        GestorConsent -->> GenealogiaCoord: return Result<ConsentimientoDNA>
        deactivate GestorConsent
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,KIZ: == Auditoría ==
        GenealogiaCoord ->> Audit: logAuditEntry(actor, "ConsentimientoRevocado", consentimientoId) [SLA: <500ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> GenealogiaCoord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over GenealogiaCoord,Prop: == Respuesta ==
        GenealogiaCoord -->> API: return ConsentimientoResponse<br/>{HTTP 200 OK}
        deactivate GenealogiaCoord
        API -->> Web: return 200 + consentimiento details
        deactivate API
        Web -->> Prop: showConfirmation("Consentimiento revocado")
        deactivate Web
    end

    Note over ConsentimientoVal: **RF-UMA-11-023:**<br/>**BR-UMA-11-023:**<br/>Consentimiento explícito<br/>para datos genéticos
    Note over GestorDatosGen: **GDPR Art. 9 + Art. 17:**<br/>Crypto-shredding de<br/>datos genéticos sensibles
```

**Duración total estimada:** ~1500ms (p50), ~2000ms (p95)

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
| **Domain** | ConsentimientoDNA con Publication Firewall, Consentimiento versionado |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest (AES-256-GCM), audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para datos genéticos |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-256 | Checksum en MuestraDNA, Justificacion |
| **Cifrado en reposo** | AES-256-GCM | GestorDatosGeneticos |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | AuditEntry |
| **Timestamp** | RFC 3161 | AuditEntry.timestamp |
| **Firma Digital** | Certificado X.509 + biometría | FirmaDigital VO |
| **Crypto-shredding** | Rotación de claves + eliminación | GestorDatosGeneticos |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Firma digital del Veterinario/Genetista** | FirmaDigitalValidator | Suplantación de identidad |
| **Cifrado de datos genéticos** | GestorDatosGeneticos | Fuga de datos genéticos (GDPR Art. 9) |
| **Audit trail inmutable** | AuditTrailManager + KIZUSHI | Repudiación |
| **Historial append-only** | PruebaDNA, CertificadoDNA, ConsentimientoDNA + triggers | Modificación de historial |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Fallback asíncrono** | FallbackManager | Bloqueo por Laboratorios/WAHO/SENASA caídos |
| **Reconciliation** | ReconciliationService | Inconsistencias con sistemas externos |
| **Validación de consentimiento** | ConsentimientoValidator | Procesamiento sin consentimiento GDPR Art. 9 |
| **Crypto-shredding** | GestorDatosGeneticos | Datos genéticos después de revocación |

---

## 16. Consideraciones de Performance

### 16.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **GenealogiaCoordinator** | 1500ms | 2200ms | 2500ms | < 2500ms |
| **ValidadorGenealogia** | 100ms | 180ms | 200ms | < 200ms |
| **GestorPruebasDNA** | 300ms | 450ms | 500ms | < 500ms |
| **GestorCertificados** | 300ms | 450ms | 500ms | < 500ms |
| **GestorConsentimientos** | 100ms | 180ms | 200ms | < 200ms |
| **LaboratorioIntegration** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **WAHOValidator** | 500ms | 900ms | 1000ms | < 1000ms |
| **ISAGValidator** | 250ms | 450ms | 500ms | < 500ms |
| **SENASANotifier** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager** | 250ms | 450ms | 500ms | < 500ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 250ms | 450ms | 500ms | < 500ms |
| **FirmaDigitalValidator** | 100ms | 180ms | 200ms | < 200ms |
| **ExportadorDocumentacion** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |
| **JobScheduler** | 50ms | 90ms | 100ms | < 100ms |
| **ReconciliationService** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **FHIRConverter** | 200ms | 450ms | 500ms | < 500ms |
| **GestorDatosGeneticos** | 100ms | 180ms | 200ms | < 200ms |
| **CalculadorWright** | 100ms | 180ms | 200ms | < 200ms |
| **GestorJustificaciones** | 100ms | 180ms | 200ms | < 200ms |
| **ConsentimientoValidator** | 50ms | 90ms | 100ms | < 100ms |

### 16.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de reglas WAHO** | WAHOValidator | -60% latencia |
| **Cache de paneles ISAG** | ISAGValidator | -50% latencia |
| **Cache de consentimientos** | ConsentimientoValidator | -70% latencia |
| **Cache de laboratorios certificados** | LaboratorioIntegration | -40% latencia |
| **Validaciones en paralelo** | ValidadorGenealogia | -30% latencia |
| **Cifrado asíncrono** | GestorDatosGeneticos | No bloquea |
| **Audit asíncrono** | AuditTrailManager | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Sincronización asíncrona** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | No bloquea |
| **Cálculo de Wright optimizado** | CalculadorWright | -40% tiempo |
| **Detección de ciclos optimizada** | ValidadorGenealogia | -50% tiempo |
| **Circuit breakers** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | Previene cascading failures |
| **Fallback a buffer local** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | No bloquea |
| **Batch processing** | GestorCertificados | -40% latencia |
| **FHIR batch conversion** | FHIRConverter | -50% latencia |

### 16.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Procesamiento de DNA** | Tiempo biológico de laboratorio | SLA con laboratorios + alertas de demora | Integration Lead |
| **Validación con WAHO** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Notificación SENASA** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Cálculo de endogamia** | Complejidad algorítmica O(V+E) | Algoritmo Wright optimizado + caching | Data Scientist |
| **Detección de ciclos** | Complejidad algorítmica O(V+E) | DFS optimizado + visited set | Architect |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |

---

## 17. Consideraciones Regulatorias, de Compliance y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC11 |
|----------|-----------|------------------------|
| **GDPR Art. 9** | Protección de datos genéticos | GestorDatosGeneticos con cifrado AES-256-GCM + ConsentimientoValidator |
| **GDPR Art. 7** | Consentimiento informado | ConsentimientoDNA con versionado |
| **GDPR Art. 16** | Derecho de rectificación | Flujo de corrección de genealogía |
| **GDPR Art. 17** | Derecho al olvido | Crypto-shredding en GestorDatosGeneticos |
| **GDPR Art. 20** | Derecho a la portabilidad | ExportadorDocumentacion con HL7 FHIR Genomics |
| **WAHO Stud Book Rules** | Reglas de genealogía | WAHOValidator con reglas cacheadas |
| **ISAG 2023 Panel** | Estándares de marcadores genéticos | ISAGValidator con paneles validados |
| **HL7 FHIR R4 Genomics** | Intercambio de datos genómicos | FHIRConverter con recurso MolecularSequence |
| **SENASA Res. 211/2019** | Certificación de DNA | SENASANotifier con notificación automática |
| **Ley 14.346** | Trazabilidad histórica | AuditTrailManager con KIZUSHI |
| **ISO 11784/11785** | Vinculación genealogía-microchip | Genealogia entity |
| **UELN Standard** | Formato de UELN | Genealogia entity |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers |
| **SOC 2 Type II** | Controles de seguridad | FirmaDigitalValidator, AuditTrailManager |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC |
| **Wright's Coefficient** | Cálculo de endogamia | CalculadorWright con algoritmo de Wright |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Datos Genéticos)** | Cifrado AES-256-GCM + GDPR Art. 9 | GestorDatosGeneticos |
| **Consent** | Consentimiento explícito versionado | ConsentimientoDNA entity |
| **Transparency** | Genealogía y certificados visibles | WebFormGenealogia, WebFormCertificado |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo datos genéticos necesarios | Catálogo cerrado de datos |
| **Purpose Limitation** | Solo para certificación y prevención | Todos los componentes |
| **No Repudio** | Firma PQC + LTV + Firma Digital | SealingManager, FirmaDigitalValidator |
| **Right to Rectification** | Corrección de genealogía | GenealogiaCoordinator |
| **Right to Erasure** | Crypto-shredding de datos genéticos | GestorDatosGeneticos |
| **Right to Portability** | Exportación en HL7 FHIR Genomics | ExportadorDocumentacion, FHIRConverter |
| **Animal Welfare** | Prevención de endogamia | CalculadorWright, ValidadorGenealogia |
| **Scientific Integrity** | Estándares ISAG + WAHO | ISAGValidator, WAHOValidator |

### 17.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **GDPR Art. 9: Protección datos genéticos** | GestorDatosGeneticos, ConsentimientoValidator | Legal audit |
| **GDPR Art. 7: Consentimiento informado** | ConsentimientoDNA entity | Legal audit |
| **GDPR Art. 16: Rectificación** | GenealogiaCoordinator | Legal audit |
| **GDPR Art. 17: Derecho al olvido** | GestorDatosGeneticos (crypto-shredding) | Legal audit |
| **GDPR Art. 20: Portabilidad** | ExportadorDocumentacion | Legal audit |
| **WAHO Stud Book Rules: Genealogía** | WAHOValidator | Integration test |
| **ISAG 2023 Panel: Marcadores genéticos** | ISAGValidator | Integration test |
| **HL7 FHIR R4 Genomics: Intercambio clínico** | FHIRConverter | Integration test |
| **SENASA Res. 211/2019: Certificación** | SENASANotifier | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **Ley 14.346: Trazabilidad histórica** | PruebaDNA, CertificadoDNA, ConsentimientoDNA | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | FirmaDigitalValidator, AuditTrailManager | External audit |
| **Wright's Coefficient: Endogamia** | CalculadorWright | Unit test |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Componente BCE | Origen |
|----------------|--------|
| **Genealogia** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **PruebaDNA** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **CertificadoDNA** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **ConsentimientoDNA** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **LaboratorioDNA** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **MarcadorGenetico** | `04_Initial_Domain_Model.md` Sección 7.6 |
| **CoeficienteEndogamia** | `04_Initial_Domain_Model.md` Sección 8.2 |
| **ResultadoConcordancia** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **PanelISAG** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **CertificadoPureza** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **LaboratorioCertificado** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **AlgoritmoWright** | `04_Initial_Domain_Model.md` Sección 8.7 |
| **MuestraDNA** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **FirmaDigital** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **Justificacion** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.11 |
| **FirmaHibrida** | `04_Initial_Domain_Model.md` Sección 8.12 |
| **ConfiguracionUmbrales** | `04_Initial_Domain_Model.md` Sección 8.13 |
| **FHIRBundle** | `04_Initial_Domain_Model.md` Sección 8.14 |
| **ConsentimientoVersion** | `04_Initial_Domain_Model.md` Sección 8.15 |
| **GenealogiaCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **ValidadorGenealogia** | `06_Robustness_Diagram.md` C-002 |
| **GestorPruebasDNA** | `06_Robustness_Diagram.md` C-003 |
| **GestorCertificados** | `06_Robustness_Diagram.md` C-004 |
| **GestorConsentimientos** | `06_Robustness_Diagram.md` C-005 |
| **LaboratorioIntegration** | `06_Robustness_Diagram.md` C-006 |
| **WAHOValidator** | `06_Robustness_Diagram.md` C-007 |
| **ISAGValidator** | `06_Robustness_Diagram.md` C-008 |
| **SENASANotifier** | `06_Robustness_Diagram.md` C-009 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-010 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-011 |
| **SealingManager** | `06_Robustness_Diagram.md` C-012 |
| **FirmaDigitalValidator** | `06_Robustness_Diagram.md` C-013 |
| **ExportadorDocumentacion** | `06_Robustness_Diagram.md` C-014 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-015 |
| **JobScheduler** | `06_Robustness_Diagram.md` C-016 |
| **ReconciliationService** | `06_Robustness_Diagram.md` C-017 |
| **FHIRConverter** | `06_Robustness_Diagram.md` C-018 |
| **GestorDatosGeneticos** | `06_Robustness_Diagram.md` C-019 |
| **CalculadorWright** | `06_Robustness_Diagram.md` C-020 |
| **GestorJustificaciones** | `06_Robustness_Diagram.md` C-021 |
| **ConsentimientoValidator** | `06_Robustness_Diagram.md` C-022 |

### 18.2. Trazabilidad hacia Adelante

| Componente BCE | Destino |
|----------------|---------|
| **Genealogia** | `10_UC_Specific_Data_Model.md` (tabla `uma.genealogias`) |
| **PruebaDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.pruebas_dna`) |
| **CertificadoDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_dna`) |
| **ConsentimientoDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.consentimientos_dna`) |
| **LaboratorioDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.laboratorios_dna`) |
| **MarcadorGenetico** | `10_UC_Specific_Data_Model.md` (tabla `uma.marcadores_geneticos`) |
| **CoeficienteEndogamia** | `10_UC_Specific_Data_Model.md` (tabla `uma.coeficientes_endogamia`) |
| **ResultadoConcordancia** | `10_UC_Specific_Data_Model.md` (tabla `uma.resultados_concordancia`) |
| **PanelISAG** | `10_UC_Specific_Data_Model.md` (tabla `uma.paneles_isag`) |
| **CertificadoPureza** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_pureza`) |
| **LaboratorioCertificado** | `10_UC_Specific_Data_Model.md` (tabla `uma.laboratorios_certificados`) |
| **MuestraDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.muestras_dna`) |
| **FirmaDigital** | `09_Cryptographic_Standards.md` (cifrado) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ConfiguracionUmbrales** | `08_Final_Class_Design.md` (implementación) |
| **FHIRBundle** | `08_Final_Class_Design.md` (implementación) |
| **ConsentimientoVersion** | `08_Final_Class_Design.md` (implementación) |
| **GenealogiaCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **GenealogiaController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **GenealogiaRegistrada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Solicitada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Procesada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Validada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **CertificadoGenerado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **EndogamiaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **InconsistenciaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ConsentimientoRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Genealogia** | RF-001 a RF-005, RF-013 a RF-014, RF-017, RF-025 a RF-030 | RNF-001 a RNF-015 | BR-UMA-11-001 a BR-UMA-11-005, BR-UMA-11-013 a BR-UMA-11-014, BR-UMA-11-017, BR-UMA-11-019, BR-UMA-11-025 a BR-UMA-11-030 | POST/GET/PATCH/DELETE /v1/genealogias/* | GenealogiaRegistrada, EndogamiaDetectada, InconsistenciaDetectada | UMA-11-T-* |
| **PruebaDNA** | RF-006 a RF-012, RF-015, RF-020, RF-029 | RNF-002, RNF-005, RNF-006, RNF-008 | BR-UMA-11-006 a BR-UMA-11-012, BR-UMA-11-015, BR-UMA-11-018, BR-UMA-11-027 | POST /v1/pruebas-dna | PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada | UMA-11-T-I-01 |
| **CertificadoDNA** | RF-010, RF-018, RF-021, RF-022 | RNF-010, RNF-011 | BR-UMA-11-015, BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados | CertificadoGenerado | UMA-11-T-I-02 |
| **ConsentimientoDNA** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos | ConsentimientoRegistrado | UMA-11-T-I-03 |
| **LaboratorioDNA** | RF-008, RF-029 | RNF-005 | BR-UMA-11-008 | POST /v1/laboratorios | — | UMA-11-T-U-01 |
| **MarcadorGenetico** | RF-009 | RNF-005 | BR-UMA-11-009 | POST /v1/marcadores | — | UMA-11-T-U-02 |
| **CoeficienteEndogamia** | RF-013, RF-014 | RNF-003 | BR-UMA-11-013, BR-UMA-11-014 | POST /v1/genealogias/{id}/endogamia | EndogamiaDetectada | UMA-11-T-U-03 |
| **ResultadoConcordancia** | RF-011, RF-012 | RNF-005 | BR-UMA-11-010, BR-UMA-11-011, BR-UMA-11-012 | POST /v1/pruebas-dna/{id}/validar | PruebaDNA_Validada | UMA-11-T-U-04 |
| **PanelISAG** | RF-009 | RNF-005 | BR-UMA-11-009 | POST /v1/paneles-isag | — | UMA-11-T-U-05 |
| **CertificadoPureza** | RF-021, RF-022 | RNF-011 | BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados-pureza | CertificadoGenerado | UMA-11-T-U-06 |
| **LaboratorioCertificado** | RF-008 | RNF-005 | BR-UMA-11-008 | POST /v1/laboratorios-certificados | — | UMA-11-T-U-07 |
| **MuestraDNA** | RF-007 | RNF-005 | BR-UMA-11-007 | POST /v1/muestras-dna | PruebaDNA_Solicitada | UMA-11-T-U-08 |
| **FirmaDigital** | RF-010 | RNF-009 | BR-UMA-11-007 | POST /v1/firmas-digitales | — | UMA-11-T-U-09 |
| **Justificacion** | RF-005 | RNF-007 | BR-UMA-11-005 | POST /v1/justificaciones | — | UMA-11-T-U-10 |
| **AuditEntry** | RF-015, RF-016 | RNF-010 | BR-UMA-11-015 | GET /v1/audit | — | UMA-11-T-I-04 |
| **FirmaHibrida** | RF-015 | RNF-010 | BR-UMA-11-015 | POST /v1/audit | — | UMA-11-T-I-05 |
| **ConfiguracionUmbrales** | RF-014 | RNF-009 | BR-UMA-11-014 | POST /v1/configuraciones-umbrales | — | UMA-11-T-U-11 |
| **FHIRBundle** | RF-030 | RNF-011 | BR-UMA-11-019, BR-UMA-11-030 | POST /v1/export/fhir | — | UMA-11-T-I-06 |
| **ConsentimientoVersion** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos/versiones | ConsentimientoRegistrado | UMA-11-T-U-12 |
| **GenealogiaCoordinator** | RF-001 a RF-030 | RNF-001 a RNF-015 | BR-UMA-11-001 a BR-UMA-11-030 | POST/GET/PATCH/DELETE /v1/genealogias/* | Todos | UMA-11-T-I-01 |
| **ValidadorGenealogia** | RF-002 | RNF-005 | BR-UMA-11-001, BR-UMA-11-002, BR-UMA-11-003 | POST /v1/genealogias/validar | — | UMA-11-T-U-13 |
| **GestorPruebasDNA** | RF-006 a RF-012 | RNF-002, RNF-006 | BR-UMA-11-006 a BR-UMA-11-012 | POST /v1/pruebas-dna | PruebaDNA_Solicitada, PruebaDNA_Procesada | UMA-11-T-I-07 |
| **GestorCertificados** | RF-018, RF-021, RF-022 | RNF-010, RNF-011 | BR-UMA-11-015, BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados | CertificadoGenerado | UMA-11-T-I-08 |
| **GestorConsentimientos** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos | ConsentimientoRegistrado | UMA-11-T-I-09 |
| **LaboratorioIntegration** | RF-008, RF-029 | RNF-001 | BR-UMA-11-008 | Laboratorio API | — | UMA-11-T-I-10 |
| **WAHOValidator** | RF-021, RF-022, RF-027 | RNF-005 | BR-UMA-11-016, BR-UMA-11-022 | WAHO API | — | UMA-11-T-I-11 |
| **ISAGValidator** | RF-009, RF-011 | RNF-005 | BR-UMA-11-009, BR-UMA-11-010 | ISAG API | — | UMA-11-T-I-12 |
| **SENASANotifier** | RF-028 | RNF-001 | BR-UMA-11-029 | SENASA API | — | UMA-11-T-I-13 |
| **AuditTrailManager** | RF-015, RF-016, RF-017 | RNF-010 | BR-UMA-11-015 | GET /v1/audit | — | UMA-11-T-I-14 |
| **EventPublisher** | RF-015 | RNF-004 | — | Kafka | Todos | UMA-11-T-I-15 |
| **SealingManager** | RF-018 | RNF-010 | BR-UMA-11-015 | KIZUSHI | — | UMA-11-T-I-16 |
| **FirmaDigitalValidator** | RF-010 | RNF-009 | BR-UMA-11-007 | POST /v1/firmas-digitales | — | UMA-11-T-U-14 |
| **ExportadorDocumentacion** | RF-005, RF-019, RF-030 | RNF-011 | BR-UMA-11-019, BR-UMA-11-030 | POST /v1/export | — | UMA-11-T-I-17 |
| **FallbackManager** | RF-026 | RNF-001 | BR-UMA-11-026 | — | — | UMA-11-T-I-18 |
| **JobScheduler** | RF-026 | RNF-001 | BR-UMA-11-026 | — | — | UMA-11-T-I-19 |
| **ReconciliationService** | RF-026 | RNF-001 | BR-UMA-11-026 | Laboratorio, WAHO, SENASA API | — | UMA-11-T-I-20 |
| **FHIRConverter** | RF-030 | RNF-011 | BR-UMA-11-030 | HL7 FHIR Genomics | — | UMA-11-T-I-21 |
| **GestorDatosGeneticos** | RF-027 | RNF-008 | BR-UMA-11-027 | POST /v1/datos-geneticos | — | UMA-11-T-U-15 |
| **CalculadorWright** | RF-013, RF-014 | RNF-003 | BR-UMA-11-013, BR-UMA-11-014 | POST /v1/genealogias/{id}/endogamia | EndogamiaDetectada | UMA-11-T-U-16 |
| **GestorJustificaciones** | RF-005 | RNF-007 | BR-UMA-11-005 | POST /v1/justificaciones | — | UMA-11-T-U-17 |
| **ConsentimientoValidator** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos/validar | — | UMA-11-T-U-18 |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-11-001: Orchestrator Pattern con GenealogiaCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de genealogía y DNA tiene múltiples operaciones (validación, certificación, sincronización, auditoría, sellado, cálculo de endogamia, exportación) con dependencias complejas, incluyendo integración con laboratorios, WAHO, ISAG, SENASA y HL7 FHIR.
- **Decisión**: Usar GenealogiaCoordinator como orchestrator central que coordina todas las operaciones en secuencia.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-11-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación (genealogía, ISAG, WAHO, consentimiento) son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión**: Separar en múltiples Validators independientes (ValidadorGenealogia, ISAGValidator, WAHOValidator, ConsentimientoValidator) en lugar de un solo Validator.
- **Consecuencias**:
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-11-003: CalculadorWright como Control Dedicado para Algoritmo de Endogamia

- **Estado**: ✅ Accepted
- **Contexto:** El cálculo de coeficiente de endogamia requiere un algoritmo especializado (Wright's Coefficient) con complejidad computacional significativa.
- **Decisión**: Modelar CalculadorWright como control separado con responsabilidad exclusiva de cálculo de endogamia.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Fácil evolución del algoritmo
  - ✅ Reutilización de implementación
  - ⚠️ Control que mantener
  - ⚠️ Requiere optimización para genealogías profundas
  - ⚠️ Necesita validación con genetistas

### 19.4. ADR-RD-11-004: LaboratorioIntegration con Circuit Breaker y Fallback

- **Estado**: ✅ Accepted
- **Contexto:** La integración con laboratorios de DNA es asíncrona y propensa a fallos (timeout, errores de red, laboratorio no disponible).
- **Decisión**: Implementar LaboratorioIntegration con circuit breaker, retry con backoff exponencial y fallback a laboratorio alternativo.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de laboratorios
  - ✅ Continuidad del servicio
  - ✅ Trazabilidad de reintentos
  - ⚠️ Complejidad de manejo de estados
  - ⚠️ Requiere monitoring de circuit breaker
  - ⚠️ Necesita job de reconciliación

### 19.5. ADR-RD-11-005: GestorDatosGeneticos con Cifrado AES-256-GCM y Crypto-Shredding

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos son sensibles (GDPR Art. 9) y requieren protección especial tanto en reposo como en tránsito, con capacidad de eliminación criptográfica.
- **Decisión**: Modelar GestorDatosGeneticos como control separado con responsabilidad exclusiva de cifrado AES-256-GCM y crypto-shredding.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Protección de datos genéticos sensibles
  - ✅ Capacidad de derecho al olvido
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management estricto

### 19.6. ADR-RD-11-006: ConsentimientoValidator con Versionado y Trazabilidad

- **Estado**: ✅ Accepted
- **Contexto:** El consentimiento para datos genéticos debe ser explícito, versionado y con trazabilidad completa para cumplimiento de GDPR Art. 7 y 9.
- **Decisión**: Modelar ConsentimientoValidator como control separado con responsabilidad exclusiva de validación de consentimiento versionado.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 7 y 9
  - ✅ Trazabilidad completa de consentimientos
  - ✅ Prevención de procesamiento sin consentimiento
  - ⚠️ Fricción adicional para el propietario
  - ⚠️ Requiere gestión de versiones
  - ⚠️ Necesita validación de vigencia

### 19.7. ADR-RD-11-007: WAHOValidator e ISAGValidator como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La validación con WAHO Stud Book Rules e ISAG 2023 Panel son procesos distintos con diferentes requisitos regulatorios.
- **Decisión**: Modelar WAHOValidator e ISAGValidator como controls separados con responsabilidad exclusiva de cada validación regulatoria.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento regulatorio explícito
  - ✅ Fácil evolución independiente
  - ⚠️ Dos controls que mantener
  - ⚠️ Requiere coordinación entre ellos
  - ⚠️ Necesita manejo de fallbacks específicos

### 19.8. ADR-RD-11-008: ExportadorDocumentacion y FHIRConverter como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La exportación de documentación genética en formatos estándar (PDF, JSON, HL7 FHIR Genomics) requiere conversión compleja.
- **Decisión**: Modelar ExportadorDocumentacion y FHIRConverter como controls separados con responsabilidad exclusiva de exportación y conversión.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Soporte para múltiples formatos
  - ✅ Cumplimiento de HL7 FHIR R4 Genomics
  - ⚠️ Complejidad de implementación de FHIR Genomics
  - ⚠️ Requiere certificación HL7
  - ⚠️ Necesita mantenimiento de schemas FHIR

### 19.9. ADR-RD-11-009: FallbackManager como Control Dedicado para Fallbacks Graceful

- **Estado**: ✅ Accepted
- **Contexto:** UC11 tiene 4 fallbacks específicos: Laboratorio asíncrono, WAHO asíncrono, ISAG asíncrono, SENASA asíncrono.
- **Decisión**: Modelar FallbackManager como control separado con responsabilidad exclusiva de gestionar los fallbacks.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de fallback
  - ✅ Cumplimiento de resiliencia
  - ✅ Continuidad del servicio
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Complejidad de manejo de fallback
  - ⚠️ Necesita monitoring de uso de fallbacks

### 19.10. ADR-RD-11-010: ReconciliationService como Control Dedicado para Reconciliación

- **Estado**: ✅ Accepted
- **Contexto:** Los datos locales pueden divergir de los datos en laboratorios, WAHO y SENASA, requiriendo reconciliación periódica.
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
| **RISK-RD-11-001** | GenealogiaCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-11-002** | Laboratorios/WAHO/ISAG/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks asíncronos + job de reintento | Integration Lead |
| **RISK-RD-11-003** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-RD-11-004** | Panel ISAG desactualizado | 3 | 3 | 9 | Proceso de actualización periódica + alertas | Data Architect |
| **RISK-RD-11-005** | Intento de fraude con manipulación de genealogía | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-RD-11-006** | Race condition en registro de genealogía concurrente | 3 | 4 | 12 | Optimistic locking + distributed locks | Architect |
| **RISK-RD-11-007** | Timeout de integración con laboratorios | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-RD-11-008** | Pérdida de prueba de DNA en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-RD-11-009** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-RD-11-010** | Inconsistencia entre genealogía y resultados de DNA | 3 | 4 | 12 | Validación de consistencia + alertas | QA Lead |
| **RISK-RD-11-011** | Bypass de firma digital | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-RD-11-012** | Error en cálculo de coeficiente de endogamia | 2 | 4 | 8 | Validación con genetistas + algoritmo de Wright | Data Scientist |
| **RISK-RD-11-013** | Falsos positivos en detección de endogamia | 3 | 3 | 9 | Umbrales configurables + validación genetista | Data Scientist |
| **RISK-RD-11-014** | Performance degradada con genealogías profundas | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-RD-11-015** | Incompatibilidad con HL7 FHIR Genomics | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-RD-11-016** | Laboratorio no certificado procesa muestra | 2 | 4 | 8 | Validación de certificación de laboratorio | QA Lead |
| **RISK-RD-11-017** | Consentimiento no válido para prueba de DNA | 3 | 4 | 12 | Consentimiento explícito versionado + validación | Legal Counsel |
| **RISK-RD-11-018** | Fuga de datos genéticos | 1 | 5 | 5 | Cifrado AES-256-GCM + RLS + GDPR Art. 9 | Security Lead |
| **RISK-RD-11-019** | Genealogía con ciclos no detectada | 2 | 4 | 8 | Validación de aciclicidad + constraint UNIQUE | DBA Lead |
| **RISK-RD-11-020** | Reglas de WAHO cambian sin aviso | 3 | 3 | 9 | Monitoreo de cambios + actualización de reglas | Integration Lead |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Veterinario** | `:Veterinario` | Actor lifeline |
| **Genetista** | `:Genetista` | Actor lifeline |
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **Propietario** | `:Propietario` | Actor lifeline |
| **Laboratorio** | `:Laboratorio` | Actor lifeline |
| **WebFormGenealogia** | `:WebFormGenealogia` | Boundary lifeline |
| **WebFormPruebaDNA** | `:WebFormPruebaDNA` | Boundary lifeline |
| **WebFormCertificado** | `:WebFormCertificado` | Boundary lifeline |
| **WebFormConsentimiento** | `:WebFormConsentimiento` | Boundary lifeline |
| **API** | `:API` | Boundary lifeline |
| **Laboratorio_IF** | `:Laboratorio_IF` | Boundary lifeline |
| **WAHO_IF** | `:WAHO_IF` | Boundary lifeline |
| **ISAG_IF** | `:ISAG_IF` | Boundary lifeline |
| **SENASA_IF** | `:SENASA_IF` | Boundary lifeline |
| **KIZUSHI_IF** | `:KIZUSHI_IF` | Boundary lifeline |
| **HL7_IF** | `:HL7_IF` | Boundary lifeline |
| **UMA06_IF** | `:UMA06_IF` | Boundary lifeline |
| **UMA15_IF** | `:UMA15_IF` | Boundary lifeline |
| **UMA17_IF** | `:UMA17_IF` | Boundary lifeline |
| **Consentimiento_IF** | `:Consentimiento_IF` | Boundary lifeline |
| **Export_IF** | `:Export_IF` | Boundary lifeline |
| **GenealogiaCoordinator** | `:GenealogiaCoordinator` | Control lifeline |
| **ValidadorGenealogia** | `:ValidadorGenealogia` | Control lifeline |
| **GestorPruebasDNA** | `:GestorPruebasDNA` | Control lifeline |
| **GestorCertificados** | `:GestorCertificados` | Control lifeline |
| **GestorConsentimientos** | `:GestorConsentimientos` | Control lifeline |
| **LaboratorioIntegration** | `:LaboratorioIntegration` | Control lifeline |
| **WAHOValidator** | `:WAHOValidator` | Control lifeline |
| **ISAGValidator** | `:ISAGValidator` | Control lifeline |
| **SENASANotifier** | `:SENASANotifier` | Control lifeline |
| **AuditTrailManager** | `:AuditTrailManager` | Control lifeline |
| **EventPublisher** | `:EventPublisher` | Control lifeline |
| **SealingManager** | `:SealingManager` | Control lifeline |
| **FirmaDigitalValidator** | `:FirmaDigitalValidator` | Control lifeline |
| **ExportadorDocumentacion** | `:ExportadorDocumentacion` | Control lifeline |
| **FallbackManager** | `:FallbackManager` | Control lifeline |
| **JobScheduler** | `:JobScheduler` | Control lifeline |
| **ReconciliationService** | `:ReconciliationService` | Control lifeline |
| **FHIRConverter** | `:FHIRConverter` | Control lifeline |
| **GestorDatosGeneticos** | `:GestorDatosGeneticos` | Control lifeline |
| **CalculadorWright** | `:CalculadorWright` | Control lifeline |
| **GestorJustificaciones** | `:GestorJustificaciones` | Control lifeline |
| **ConsentimientoValidator** | `:ConsentimientoValidator` | Control lifeline |
| **Genealogia** | `:Genealogia` | Entity lifeline |
| **PruebaDNA** | `:PruebaDNA` | Entity lifeline |
| **CertificadoDNA** | `:CertificadoDNA` | Entity lifeline |
| **ConsentimientoDNA** | `:ConsentimientoDNA` | Entity lifeline |
| **LaboratorioDNA** | `:LaboratorioDNA` | Entity lifeline |
| **MarcadorGenetico** | `:MarcadorGenetico` | Entity lifeline |
| **Laboratorio** | `:Laboratorio` | System lifeline |
| **WAHO** | `:WAHO` | System lifeline |
| **ISAG** | `:ISAG` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HL7** | `:HL7` | System lifeline |
| **UMA-06** | `:UMA-06` | System lifeline |
| **UMA-15** | `:UMA-15` | System lifeline |
| **UMA-17** | `:UMA-17` | System lifeline |
| **Kafka** | `:Kafka` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Coordinador | WebFormGenealogia | `registrarGenealogia(padre, madre, abuelos)` | Sync |
| WebFormGenealogia | API | `POST /v1/genealogias` | Sync |
| API | GenealogiaCoordinator | `registrarGenealogia(command, actor)` | Sync |
| GenealogiaCoordinator | ConsentimientoValidator | `validateConsentimiento(equinoId)` | Sync |
| ConsentimientoValidator | GenealogiaCoordinator | `return Result<boolean>` | Reply |
| GenealogiaCoordinator | ValidadorGenealogia | `validarAciclicidad(genealogia)` | Sync |
| ValidadorGenealogia | GenealogiaCoordinator | `return Result<boolean>` | Reply |
| GenealogiaCoordinator | ValidadorGenealogia | `validarExistenciaPadres(genealogia)` | Sync |
| ValidadorGenealogia | GenealogiaCoordinator | `return Result<boolean>` | Reply |
| GenealogiaCoordinator | CalculadorWright | `calcularCoeficiente(genealogia)` | Sync |
| CalculadorWright | GenealogiaCoordinator | `return Result<CoeficienteEndogamia>` | Reply |
| GenealogiaCoordinator | GestorPruebasDNA | `solicitarPruebaDNA(tipo, laboratorio, muestra)` | Sync |
| GestorPruebasDNA | LaboratorioIntegration | `enviarMuestra(prueba)` | Sync |
| LaboratorioIntegration | Laboratorio | `POST /v1/laboratorio/muestras` | Sync |
| Laboratorio | LaboratorioIntegration | `return {status: "ok"}` | Reply |
| LaboratorioIntegration | GestorPruebasDNA | `return Result<void>` | Reply |
| GestorPruebasDNA | GenealogiaCoordinator | `return Result<PruebaDNA>` | Reply |
| GenealogiaCoordinator | AuditTrailManager | `logAuditEntry(actor, "GenealogiaRegistrada", genealogiaId)` | Sync |
| AuditTrailManager | KIZUSHI | `logAudit(entry)` | Sync |
| KIZUSHI | AuditTrailManager | `return confirmation` | Reply |
| AuditTrailManager | GenealogiaCoordinator | `return Result<void>` | Reply |
| GenealogiaCoordinator | EventPublisher | `publishEvents(events)` | Sync |
| EventPublisher | Kafka | `publish(topic, key, value)` | Async |
| Kafka | EventPublisher | `return ack` | Async |
| EventPublisher | GenealogiaCoordinator | `return Result<void>` | Reply |
| GenealogiaCoordinator | SealingManager | `sealEvents(events)` | Sync |
| SealingManager | KIZUSHI | `sealEvent(event)` | Sync |
| KIZUSHI | SealingManager | `return LTVArchive` | Reply |
| SealingManager | GenealogiaCoordinator | `return Result<LTVArchive>` | Reply |
| GenealogiaCoordinator | UMA15 | `sincronizarGenealogia(genealogia)` | Sync |
| UMA15 | GenealogiaCoordinator | `return Result<void>` | Reply |
| GenealogiaCoordinator | UMA17 | `sincronizarCertificados(certificados)` | Sync |
| UMA17 | GenealogiaCoordinator | `return Result<void>` | Reply |
| GenealogiaCoordinator | SENASA | `notificarCertificacion(certificado)` | Sync |
| SENASA | GenealogiaCoordinator | `return Result<void>` | Reply |
| GenealogiaCoordinator | API | `return GenealogiaResponse` | Sync |
| API | WebFormGenealogia | `return 201 + genealogia details` | Sync |
| WebFormGenealogia | Coordinador | `showConfirmation("Genealogía registrada")` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **F-001** | alt | Laboratorio disponible / no disponible | LaboratorioIntegration, FallbackManager |
| **F-002** | alt | WAHO disponible / no disponible | WAHOValidator, FallbackManager |
| **F-003** | alt | ISAG disponible / no disponible | ISAGValidator, FallbackManager |
| **F-004** | alt | SENASA disponible / no disponible | SENASANotifier, FallbackManager |
| **F-005** | alt | Consentimiento válido / no válido | ConsentimientoValidator |
| **F-006** | alt | Concordancia >= 95% / < 95% | ISAGValidator |
| **F-007** | alt | Coeficiente de endogamia <= 25% / > 25% | CalculadorWright |
| **F-008** | alt | Pureza de raza confirmada / no confirmada | WAHOValidator |
| **F-009** | loop | Para cada marcador genético de la prueba | ISAGValidator |
| **F-010** | loop | Para cada ancestro en genealogía | CalculadorWright |
| **F-011** | break | Error de BD | AuditTrailManager |
| **F-012** | break | Error de firma digital | FirmaDigitalValidator |
| **F-013** | break | Error de validación | ValidadorGenealogia, ISAGValidator, WAHOValidator, ConsentimientoValidator |
| **F-014** | critical | Transacción ACID | AuditTrailManager |
| **F-015** | opt | Sincronización con UMA-06/15/17 | UMA06Integration, UMA15Integration, UMA17Integration |
| **F-016** | opt | Notificación a SENASA | SENASANotifier |
| **F-017** | opt | Cálculo de endogamia | CalculadorWright |
| **F-018** | opt | Detección de inconsistencia | ValidadorGenealogia |
| **F-019** | opt | Exportación en HL7 FHIR Genomics | ExportadorDocumentacion, FHIRConverter |
| **F-020** | par | Sincronización en paralelo | UMA06Integration, UMA15Integration, UMA17Integration, SENASANotifier |
| **F-021** | par | Sellado criptográfico en paralelo | SealingManager (SHA-512, Ed25519, ML-DSA-65, Timestamp) |
| **F-022** | par | Cifrado de datos genéticos en paralelo | GestorDatosGeneticos (AES-256-GCM) |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-11) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-11) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-11) | Estados gestionados por los componentes |
| `01_Requirements_Specification.md` (UMA-06/09/10) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en datos genéticos (GDPR Art. 9) |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISAG, SENASA, GDPR Art. 9) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación genealogía-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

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
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del Robustness Diagram con 16 Boundaries, 22 Controls, 6 Entities, 14 Value Objects, 14 actores, reglas BCE validadas, 3 matrices de trazabilidad, 4 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias/éticas, 10 ADRs y 20 riesgos |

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
- **Anexo M:** HL7 FHIR R4 Genomics Specification
- **Anexo N:** ISAG 2023 Panel Specification
- **Anexo O:** WAHO Stud Book Rules
- **Anexo P:** GDPR Art. 5, 7, 9, 16, 17, 20
- **Anexo Q:** ISO 11784/11785 Standard
- **Anexo R:** UELN Standard (WAHO)
- **Anexo S:** SENASA Resolución 211/2019
- **Anexo T:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo U:** ISO 27001 - Security Management
- **Anexo V:** SOC 2 Type II - Security Controls
- **Anexo W:** Wright's Coefficient of Inbreeding
- **Anexo X:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo Y:** Lista de Laboratorios de DNA Certificados
- **Anexo Z:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo AA:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo AB:** Umbrales Configurables para Alertas de Endogamia
- **Anexo AC:** Matriz de Consanguinidad Permitida por Raza
- **Anexo AD:** Procedimiento de Firma Digital para Veterinarios y Genetistas
- **Anexo AE:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo AF:** Procedimiento de Certificación de Pureza de Raza
- **Anexo AG:** Procedimiento de Cálculo de Coeficiente de Endogamia
- **Anexo AH:** Procedimiento de Validación de Parentesco con DNA
- **Anexo AI:** Procedimiento de Sincronización con UMA-06/15/17
- **Anexo AJ:** Procedimiento de Notificación a SENASA
- **Anexo AK:** Procedimiento de Validación con WAHO Stud Book
- **Anexo AL:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo AM:** Procedimiento de Fallback y Reconciliación
- **Anexo AN:** Procedimiento de Exportación de Documentación en HL7 FHIR Genomics
- **Anexo AO:** Procedimiento de Recuperación ante Fallos
- **Anexo AP:** Procedimiento de Auditoría de Integridad de Genealogía

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño de la gestión de genealogía y certificación genética en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-11. Acceso obligatorio para Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y desarrolladores.</i>
</div>