# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de trazabilidad genética y regulatoria  
> **Estándar de Referencia:** UML 2.5 Activity Diagrams, BPMN 2.0, ISO/IEC/IEEE 29148, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
> **Mermaid Version:** 11.x (flowchart con subgraphs para swimlanes)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama](#3-principios-de-diseño-del-diagrama)
- [4. Diagrama de Actividad Principal (Flujo de Éxito)](#4-diagrama-de-actividad-principal-flujo-de-éxito)
- [5. Diagramas de Flujos Alternativos](#5-diagramas-de-flujos-alternativos)
- [6. Diagramas de Flujos de Excepción](#6-diagramas-de-flujos-de-excepción)
- [7. Descripción Detallada de Nodos](#7-descripción-detallada-de-nodos)
- [8. Matriz de Actividades vs. Requisitos](#8-matriz-de-actividades-vs-requisitos)
- [9. Consideraciones de Concurrencia y Sincronización](#9-consideraciones-de-concurrencia-y-sincronización)
- [10. Consideraciones de Performance](#10-consideraciones-de-performance)
- [11. Consideraciones Regulatorias, de Compliance y Éticas](#11-consideraciones-regulatorias-de-compliance-y-éticas)
- [12. Trazabilidad](#12-trazabilidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-11: Gestionar Genealogía y DNA** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la gestión integral de genealogía equina y certificación genética mediante DNA, con énfasis en las particularidades únicas de este UC:

- **Genealogía jerárquica**: Registro de padre, madre, abuelos, bisabuelos con validación de aciclicidad.
- **Datos genéticos sensibles**: Manejo estricto bajo GDPR Art. 9 con consentimiento explícito versionado.
- **Integración con laboratorios externos**: Flujo asíncrono para procesamiento de muestras y resultados ISAG.
- **Algoritmo de Wright**: Cálculo automático de coeficiente de consanguinidad para prevención de endogamia.
- **Certificación criptográfica**: Sellado de pruebas de DNA y certificados con PQC + LTV en KIZUSHI.
- **Validación regulatoria**: Cumplimiento de reglas WAHO Stud Book y estándares ISAG 2023.
- **Interoperabilidad clínica**: Conversión y exportación en formato HL7 FHIR R4 Genomics (MolecularSequence).

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC11 de forma ejecutable y precisa.
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades clínicas, genéticas y operativas.
3. **Modelar decisiones** (gateways) con condiciones explícitas (ej: concordancia >= 95%, coeficiente > 6.25%).
4. **Modelar concurrencia** (forks/joins) donde aplica (validaciones paralelas, sincronizaciones con múltiples stud books).
5. **Servir como contrato** entre negocio, desarrollo, legal, compliance, DPO y genetistas.
6. **Facilitar la trazabilidad** desde requisitos hasta implementación de lógica de flujo.
7. **Servir de base** para los diagramas de robustez y secuencia.
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones genéticas.
9. **Validar performance** con tiempos estimados por actividad (incluyendo algoritmos genéticos).
10. **Documentar compliance regulatorio y ético** (GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346).

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Operación principal** | Version + Validate + Track + Alert | **Genealogy + DNA + Certify + Prevent** |
| **Swimlanes clave** | Validador, UMA Engine, KIZUSHI, ML | **Genetista, Laboratorio DNA, Validador Genealogía, WAHO, ISAG** |
| **Algoritmos complejos** | Coherencia temporal | **Algoritmo de Wright (endogamia), Detección de ciclos en grafos** |
| **Datos sensibles** | Justificaciones clínicas | **Datos genéticos (GDPR Art. 9)** |
| **Integraciones externas** | UMA-15, UMA-17, SENASA | **+ Laboratorios DNA, WAHO Stud Book, ISAG, HL7 FHIR Genomics** |
| **Certificaciones** | No | **Certificado de Pureza de Raza, Certificado de DNA** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con ~30 nodos de actividad (~45 pasos) distribuidos en 6 swimlanes.
- ✅ **4 diagramas de flujos alternativos** (fallback laboratorio, endogamia alta, certificación pureza, exportación FHIR).
- ✅ **4 diagramas de flujos de excepción** (ciclo genealógico, discordancia DNA, consentimiento inválido, laboratorio no ISAG).
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join).
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas).
- ✅ **Consideraciones de concurrencia** y sincronización.
- ✅ **Consideraciones de performance** con tiempos estimados (incluyendo complejidad algorítmica).
- ✅ **Consideraciones regulatorias, de compliance y éticas**.
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos del diagrama.
- ✅ **15 riesgos** específicos.

### 1.5. No Alcance

- ❌ Diagrama de casos de uso (→ `02_Use_Case_Diagram.md`).
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`).
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`).
- ❌ Diagrama de estados (→ `05_State_Machine_Diagram.md`).
- ❌ Casos de uso de otros UCs del EPIC.

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: flujos y requisitos (30 RFs, 15 RNFs, 4 REs) |
| `02_Use_Case_Diagram.md` (UMA-11) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-06/09/10) | **Integración bidireccional**: nacimiento, nombres, atributos |
| `04_Initial_Domain_Model.md` (UMA-11) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-11) | **Complementa**: estados de prueba DNA y genealogía |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 9) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5 y BPMN 2.0

| Elemento | Notación UML | Sintaxis Mermaid (`flowchart`) |
|----------|--------------|--------------------------------|
| **Initial Node** | Círculo negro sólido | `start(("Inicio"))` |
| **Final Node** | Círculo negro con borde | `stop(("Fin"))` |
| **Flow Final Node** | Círculo con X | `stop(("Fin Excepción"))` |
| **Action** | Rectángulo redondeado | `A1["Acción"]` |
| **Decision/Merge** | Rombo | `D1{"¿Condición?"}` |
| **Fork/Join** | Barra gruesa horizontal/vertical | `par ... end` (simulado con subgraphs) |
| **Swimlane** | Partición vertical/horizontal | `subgraph Actor { ... }` |
| **Object Flow** | Línea con objeto | `A1 -->\|"objeto"\| A2` |
| **Note** | Rectángulo con esquina doblada | `note right of A1 : descripción` |

### 2.2. Representación en Mermaid

Dado que Mermaid no tiene un tipo de diagrama `activityDiagram` nativo con swimlanes tradicionales, utilizamos `flowchart TB` con `subgraph` para simular carriles por actor/rol/sistema:

| Elemento UML | Sintaxis Mermaid | Forma Visual |
|--------------|------------------|--------------|
| **Initial Node** | `start(("Inicio"))` | Círculo negro |
| **Final Node** | `stop(("Fin"))` | Círculo con borde |
| **Action** | `A1["acción"]` | Rectángulo redondeado |
| **Decision** | `D1{"¿condición?"}` | Rombo |
| **Swimlane** | `subgraph Actor { ... }` | Partición con título |
| **Object Flow** | `A1 -->\|"objeto"\| A2` | Línea con etiqueta |
| **Note** | `note right of A1` | Nota lateral |

### 2.3. Principios de Diseño de la Máquina de Actividad

| # | Principio | Descripción |
|---|-----------|-------------|
| **AD1** | **Single Entry, Single Exit** | Cada actividad tiene un punto de entrada y uno de salida. |
| **AD2** | **No Dead Ends** | Todos los caminos llevan a un nodo final o de excepción. |
| **AD3** | **Explicit Conditions** | Todas las decisiones tienen condiciones documentadas. |
| **AD4** | **Named Activities** | Cada acción tiene un nombre claro y accionable. |
| **AD5** | **Swimlane Clarity** | Cada swimlane representa un actor/rol/sistema claro. |
| **AD6** | **Concurrency Explicit** | Forks/joins explícitos donde hay paralelismo. |
| **AD7** | **Exception Handling** | Excepciones modeladas, no ignoradas. |
| **AD8** | **Performance Annotations** | Tiempos estimados en actividades críticas. |
| **AD9** | **Regulatory Compliance** | Validaciones regulatorias explícitas. |
| **AD10** | **Ethics Compliance** | Protección de datos genéticos (GDPR Art. 9). |
| **AD11** | **Genetics-Aware** | Procesos genéticos modelados explícitamente. |
| **AD12** | **Genealogy-Aware** | Validación de aciclicidad y jerarquía. |
| **AD13** | **Lab-Integration-Aware** | Flujos asíncronos con laboratorios externos. |
| **AD14** | **Consent-Aware** | Consentimiento explícito versionado. |
| **AD15** | **Audit-Aware** | Auditoría inmutable con KIZUSHI. |
| **AD16** | **Signature-Aware** | Firma digital para operaciones críticas. |
| **AD17** | **Algorithm-Aware** | Algoritmo de Wright para endogamia. |
| **AD18** | **Interoperability-Aware** | Soporte HL7 FHIR R4 Genomics. |
| **AD19** | **Graceful Fallback** | Fallbacks graceful modelados. |
| **AD20** | **Bidirectional Integration** | Integración con WAHO, ISAG, SENASA. |
| **AD21** | **Certification-Aware** | Certificación de pureza de raza. |
| **AD22** | **History-Preservation** | Preservación de historial inmutable. |
| **AD23** | **Privacy-by-Design** | Cifrado AES-256-GCM para datos genéticos. |
| **AD24** | **Multi-Actor Coordination** | Coordinación entre Veterinario, Genetista, Laboratorio. |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Validar consistencia genealógica`, `Calcular endogamia` |
| **Decisión** | Pregunta con ¿? | `¿Concordancia >= 95%?`, `¿Coeficiente > 6.25%?` |
| **Swimlane Actor** | Nombre del rol | `Veterinario`, `Genetista`, `Coordinador`, `Propietario`, `Laboratorio DNA` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `Validador Genealogía`, `KIZUSHI` |
| **Objeto** | Sustantivo con tipo | `Genealogía : Entity`, `ResultadoDNA : ValueObject` |
| **Excepción** | Nombre del error | `CICLO_GENEALOGICO`, `DISCORDANCIA_DNA`, `CONSENTIMIENTO_INVALIDO` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Veterinario, Genetista, Coordinador, Propietario |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | Validador, KIZUSHI, Algoritmo Wright |
| **🟣 Morado** | Sistemas externos | WAHO, ISAG, SENASA, HL7, Laboratorio |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | Jobs de reintento, notificaciones |
| **🟤 Marrón** | Genetic Data | Genealogía, DNA, marcadores ISAG |
| **🔷 Cian** | Storage/Audit | KIZUSHI, BD |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye:

```
[SLA: <target] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <200ms] [p50: 100ms] [p95: 180ms] [p99: 200ms]
```

### 3.4. Anotaciones Regulatorias y Éticas

Cada actividad regulatoria/ética incluye:

```
[REG: WAHO/ISAG/SENASA/GDPR] [ETH: Art. X] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: GDPR Art. 9] [ETH: Consentimiento explícito] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Actor Primario: Coordinador / Veterinario"]
        A1["Seleccionar equino y<br/>solicitar registro de genealogía"]
        A2["Ingresar datos de padre,<br/>madre y abuelos"]
        A3["Solicitar prueba de DNA<br/>para verificación"]
        A4["Recibir confirmación<br/>de certificación"]
    end

    subgraph Propietario["Propietario"]
        A5["Otorgar consentimiento<br/>explícito (GDPR Art. 9)"]
    end

    subgraph Validador["Validador de Genealogía (Motor Interno)"]
        A6["Validar consistencia<br/>genealógica (aciclicidad)"]
        A7["Validar existencia<br/>de padres declarados"]
        A8["Calcular coeficiente<br/>de endogamia (Wright)"]
    end

    subgraph Laboratorio["Laboratorio de DNA"]
        A9["Procesar muestra<br/>de DNA"]
        A10["Enviar resultados<br/>con marcadores ISAG"]
    end

    subgraph Genetista["Genetista"]
        A11["Validar resultados<br/>de DNA (ISAG)"]
        A12["Firmar digitalmente<br/>validación genética"]
        A13["Certificar pureza<br/>de raza"]
    end

    subgraph UMA["UMA Engine (Orquestador)"]
        A14["Cifrar datos genéticos<br/>AES-256-GCM"]
        A15["Registrar genealogía<br/>y resultados DNA"]
        A16["Emitir eventos<br/>de dominio"]
        A17["Incrementar métricas"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit Inmutable)"]
        A18["Registrar en audit trail<br/>con firma PQC + LTV"]
        A19["Sellar certificado<br/>con PQC + LTV"]
    end

    subgraph Sync["Sistemas Externos (UMA-15/17, WAHO, SENASA)"]
        A20["Sincronizar con<br/>UMA-15 (perfil)"]
        A21["Sincronizar con<br/>UMA-17 (pasaporte)"]
        A22["Validar con<br/>WAHO Stud Book"]
        A23["Notificar a<br/>SENASA"]
    end

    start --> A1
    A1 --> A2
    A2 --> A6
    A6 --> A7
    A7 --> A8
    A8 --> A3
    A3 --> A5
    A5 --> A9
    A9 --> A10
    A10 --> A11
    A11 --> A12
    A12 --> A13
    A13 --> A14
    A14 --> A15
    A15 --> A18
    A18 --> A19
    A19 --> A16
    A16 --> A20
    A16 --> A21
    A16 --> A22
    A22 --> A23
    A23 --> A17
    A17 --> A4
    A4 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff
    classDef geneticNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A4,A5 actorNode
    class A6,A7,A8,A11,A12,A13 geneticNode
    class A9,A10 externalNode
    class A14,A15,A16,A17,A20,A21,A22,A23 systemNode
    class A18,A19 auditNode
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-11 (registro de genealogía con certificación DNA) consta de **~25 pasos** distribuidos en **6 swimlanes** (Actor, Propietario, Validador, Laboratorio, Genetista, UMA Engine, KIZUSHI, Sistemas Externos) con **1 fork asíncrono** para la sincronización con UMA-15/17/WAHO/SENASA.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~25 |
| **Total de decisiones** | 6 (validaciones) |
| **Total de forks asíncronos** | 1 (sincronización externa) |
| **Swimlanes** | 6 |
| **Tiempo total estimado (p50)** | ~2500ms (local) + tiempo laboratorio (24-48h) |
| **Tiempo total estimado (p95)** | ~3500ms (local) + tiempo laboratorio (24-48h) |
| **Tiempo total estimado (p99)** | ~4000ms (local) + tiempo laboratorio (24-48h) |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Actor (Coordinador/Veterinario)** | 4 | 16% |
| **Propietario** | 1 | 4% |
| **Validador de Genealogía** | 3 | 12% |
| **Laboratorio DNA** | 2 | 8% |
| **Genetista** | 3 | 12% |
| **UMA Engine** | 4 | 16% |
| **KIZUSHI** | 2 | 8% |
| **Sistemas Externos** | 4 | 16% |
| **TOTAL** | **23** | **100%** |

### 4.3. Detalles Paso a Paso

| Paso | Actor | Sistema | Descripción | SLA |
|------|-------|---------|-------------|-----|
| 1 | Coordinador/Veterinario | — | Selecciona equino y solicita registro de genealogía | — |
| 2 | Coordinador/Veterinario | — | Ingresa datos de padre, madre y abuelos | — |
| 3 | — | Validador | Valida consistencia genealógica (aciclicidad) | < 100ms |
| 4 | — | Validador | Valida existencia de padres declarados | < 50ms |
| 5 | — | Validador | Calcula coeficiente de endogamia (Wright) | < 200ms |
| 6 | Coordinador/Veterinario | — | Solicita prueba de DNA para verificación | — |
| 7 | Propietario | — | Otorga consentimiento explícito (GDPR Art. 9) | — |
| 8 | — | Laboratorio | Procesa muestra de DNA | 24-48h |
| 9 | — | Laboratorio | Envía resultados con marcadores ISAG | — |
| 10 | Genetista | — | Valida resultados de DNA (ISAG) | < 500ms |
| 11 | Genetista | — | Firma digitalmente validación genética | — |
| 12 | Genetista | — | Certifica pureza de raza | < 200ms |
| 13 | — | UMA | Cifra datos genéticos AES-256-GCM | < 100ms |
| 14 | — | UMA | Registra genealogía y resultados DNA | < 50ms |
| 15 | — | KIZUSHI | Registra en audit trail con firma PQC + LTV | < 500ms |
| 16 | — | KIZUSHI | Sella certificado con PQC + LTV | < 500ms |
| 17 | — | UMA | Emite eventos de dominio | < 20ms |
| 18 | — | UMA | Sincroniza con UMA-15 (perfil) | < 500ms |
| 19 | — | UMA | Sincroniza con UMA-17 (pasaporte) | < 500ms |
| 20 | — | UMA | Valida con WAHO Stud Book | < 1000ms |
| 21 | — | UMA | Notifica a SENASA | < 2000ms |
| 22 | — | UMA | Incrementa métricas | < 10ms |
| 23 | Coordinador/Veterinario | — | Recibe confirmación de certificación | — |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Fallback cuando Laboratorio no está Disponible

**Condición de activación:** El laboratorio de DNA no responde o está fuera de servicio.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Coordinador / Veterinario"]
        A1["Solicitar prueba de DNA"]
        A6["Recibir confirmación<br/>con advertencia"]
    end

    subgraph UMA["UMA Engine"]
        A2["Intentar enviar solicitud<br/>a Laboratorio"]
        A3{"¿Laboratorio<br/>disponible?"}
        A4["Activar fallback<br/>a laboratorio alternativo"]
        A5["Bufferizar solicitud<br/>localmente"]
    end

    subgraph Laboratorio["Laboratorio DNA"]
        A7["Timeout o error"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|Sí| stop(("Continuar flujo normal"))
    A3 -->|No| A4
    A4 --> A5
    A5 --> A6
    A6 --> stop(("Fin"))

    A2 -. "Timeout" .-> A7

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A6 actorNode
    class A2,A3,A4,A5 systemNode
    class A7 externalNode
```

**Resultado:** Solicitud bufferizada localmente con reintentos automáticos o redirección a laboratorio alternativo.

**Tiempo estimado:** ~1000ms (p95)

---

### 5.2. Alternativa 2: Detección de Endogamia Alta

**Condición de activación:** El coeficiente de endogamia calculado excede el umbral configurable (default 6.25%).

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Validador["Validador de Genealogía"]
        A1["Calcular coeficiente<br/>de endogamia (Wright)"]
        A2{"¿Coeficiente > 6.25%?"}
    end

    subgraph UMA["UMA Engine"]
        A3["Generar alerta de<br/>endogamia alta"]
        A4["Notificar a Veterinario<br/>y Genetista"]
        A5["Notificar a Propietario"]
    end

    subgraph Genetista["Genetista"]
        A6["Revisar alerta<br/>y evaluar riesgo"]
        A7{"¿Aprobar con<br/>justificación especial?"}
        A8["Rechazar registro<br/>de genealogía"]
    end

    start --> A1
    A1 --> A2
    A2 -->|No| stop(("Continuar flujo normal"))
    A2 -->|Sí| A3
    A3 --> A4
    A3 --> A5
    A4 --> A6
    A5 --> A6
    A6 --> A7
    A7 -->|Sí| stop(("Continuar con justificación"))
    A7 -->|No| A8
    A8 --> stop(("Fin - Registro rechazado"))

    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff
    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff

    class A1,A2 systemNode
    class A3,A4,A5 systemNode
    class A6,A7,A8 actorNode
```

**Resultado:** Alerta generada, notificaciones enviadas, registro bloqueado hasta revisión del Genetista.

**Tiempo estimado:** ~500ms (p95)

---

### 5.3. Alternativa 3: Certificación de Pureza de Raza con WAHO

**Condición de activación:** Se solicita certificación de pureza de raza y se requiere validación con WAHO Stud Book.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Genetista["Genetista"]
        A1["Solicitar certificación<br/>de pureza de raza"]
        A4["Firmar digitalmente<br/>certificación"]
        A7["Recibir certificado<br/>oficial"]
    end

    subgraph UMA["UMA Engine"]
        A2["Validar genealogía<br/>según reglas WAHO"]
        A3{"¿Genealogía cumple<br/>requisitos WAHO?"}
        A5["Generar certificado<br/>de pureza de raza"]
        A6["Sellar certificado<br/>con PQC + LTV"]
    end

    subgraph WAHO["WAHO Stud Book"]
        A8["Recibir notificación<br/>de certificación"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|No| stop(("Fin - Certificación rechazada"))
    A3 -->|Sí| A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A6 --> A8
    A7 --> stop(("Fin - Certificado emitido"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A4,A7 actorNode
    class A2,A3,A5,A6 systemNode
    class A8 externalNode
```

**Resultado:** Certificado de pureza de raza generado, sellado criptográficamente y notificado a WAHO.

**Tiempo estimado:** ~2000ms (p95)

---

### 5.4. Alternativa 4: Exportación de Documentación en HL7 FHIR Genomics

**Condición de activación:** Usuario solicita exportación de documentación genética en formato HL7 FHIR Genomics.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Usuario (Veterinario/Genetista/Coordinador/Propietario)"]
        A1["Seleccionar equino<br/>y formato HL7 FHIR"]
        A2["Solicitar exportación"]
        A5["Descargar archivo<br/>FHIR Genomics"]
    end

    subgraph UMA["UMA Engine"]
        A3["Recuperar documentación<br/>genética completa"]
        A4["Convertir a formato<br/>HL7 FHIR MolecularSequence"]
    end

    subgraph HL7["HL7 FHIR Genomics Server"]
        A6["Validar schema<br/>FHIR Genomics"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A6
    A6 --> A5
    A5 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff

    class A1,A2,A5 actorNode
    class A3,A4 systemNode
    class A6 externalNode
```

**Resultado:** Archivo descargable en formato HL7 FHIR Genomics (MolecularSequence) con datos genéticos completos.

**Tiempo estimado:** ~1500ms (p95)

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Ciclo Genealógico Detectado

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Coordinador / Veterinario"]
        A1["Ingresar datos de<br/>padre, madre y abuelos"]
        A5["Recibir mensaje de error<br/>con ciclo detectado"]
        A6["Corregir genealogía<br/>e intentar nuevamente"]
    end

    subgraph Validador["Validador de Genealogía"]
        A2["Validar consistencia<br/>genealógica (aciclicidad)"]
        A3{"¿Se detecta<br/>ciclo genealógico?"}
        A4["Retornar error específico<br/>(CICLO_GENEALOGICO)"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|Sí| A4
    A4 --> A5
    A5 --> A6
    A6 --> A2
    A3 -->|No| stop(("Continuar con flujo principal"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A5,A6 actorNode
    class A2,A4 systemNode
    class A3 decisionNode
```

**Resultado:** Usuario recibe mensaje de error específico y debe corregir la genealogía.

**Errores posibles:**
- `CICLO_GENEALOGICO`: Se detectó un ciclo en el árbol genealógico (ej: equino es su propio abuelo).
- `PADRE_DUPLICADO`: Padre y madre son el mismo equino.
- `ANCESTRO_NO_EXISTENTE`: Padre o madre declarado no existe en el sistema.

---

### 6.2. Excepción 2: Discordancia de DNA (Concordancia < 95%)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Laboratorio["Laboratorio DNA"]
        A1["Enviar resultados<br/>de DNA con marcadores ISAG"]
    end

    subgraph Genetista["Genetista"]
        A2["Validar resultados<br/>de DNA (ISAG)"]
        A3{"¿Concordancia<br/>genética >= 95%?"}
        A4["Generar alerta de<br/>inconsistencia de parentesco"]
        A7["Decidir acción:<br/>corregir o rechazar"]
    end

    subgraph UMA["UMA Engine"]
        A5["Marcar validación<br/>como pendiente"]
        A6["Notificar a Veterinario<br/>y Propietario"]
        A8{"¿Corregir<br/>genealogía?"}
        A9["Rechazar resultado<br/>de DNA"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|Sí| stop(("Continuar con flujo principal"))
    A3 -->|No| A4
    A4 --> A5
    A4 --> A6
    A5 --> A7
    A6 --> A7
    A7 --> A8
    A8 -->|Sí| stop(("Corregir genealogía y reanudar"))
    A8 -->|No| A9
    A9 --> stop(("Fin - Resultado rechazado"))

    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1 externalNode
    class A2,A3,A4,A7 actorNode
    class A5,A6,A8,A9 systemNode
```

**Resultado:** Alerta de inconsistencia generada, Genetista decide corregir genealogía o rechazar resultado.

---

### 6.3. Excepción 3: Consentimiento No Válido (GDPR Art. 9)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Propietario["Propietario"]
        A1["Intentar otorgar<br/>consentimiento para DNA"]
        A6["Renovar consentimiento<br/>explícito"]
    end

    subgraph UMA["UMA Engine"]
        A2["Validar consentimiento<br/>explícito (GDPR Art. 9)"]
        A3{"¿Consentimiento<br/>válido y vigente?"}
        A4["Rechazar solicitud<br/>de prueba de DNA"]
        A5["Notificar a Propietario<br/>para renovar consentimiento"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|Sí| stop(("Continuar con flujo principal"))
    A3 -->|No| A4
    A4 --> A5
    A5 --> A6
    A6 --> A2

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A6 actorNode
    class A2,A3,A4,A5 systemNode
```

**Resultado:** Solicitud rechazada, Propietario debe renovar consentimiento explícito.

---

### 6.4. Excepción 4: Laboratorio Envía Resultados No ISAG

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Laboratorio["Laboratorio DNA"]
        A1["Enviar resultados<br/>de DNA"]
    end

    subgraph ISAG["ISAG Standards"]
        A2["Validar resultados<br/>contra panel ISAG 2023"]
        A3{"¿Resultados cumplen<br/>estándares ISAG?"}
    end

    subgraph UMA["UMA Engine"]
        A4["Rechazar resultados<br/>de DNA"]
        A5["Notificar a Laboratorio<br/>para re-procesamiento"]
        A6["Solicitar nueva prueba<br/>con laboratorio certificado"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|Sí| stop(("Continuar con flujo principal"))
    A3 -->|No| A4
    A4 --> A5
    A5 --> A6
    A6 --> stop(("Fin - Nueva prueba solicitada"))

    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1 externalNode
    class A2,A3 systemNode
    class A4,A5,A6 systemNode
```

**Resultado:** Resultados rechazados, se solicita nueva prueba con laboratorio certificado ISAG.

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC11 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 4 | Fin de flujos de excepción |
| **Action** | ▭ | ~30 | Actividades atómicas |
| **Decision/Merge** | ◇ | 10+ | Gateways con condiciones |
| **Fork/Join** | ▬ | 1 | Concurrencia (sync asíncrono) |
| **Swimlane** | Partición | 6 | Responsabilidad por actor/rol/sistema |
| **Object Flow** | → con objeto | ~25 | Paso de datos |
| **Note** | 📝 | ~30 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Seleccionar equino y solicitar genealogía | Actor | — | RF-001 | — |
| **A02** | Ingresar datos de padre, madre y abuelos | Actor | — | RF-001 | — |
| **A03** | Solicitar prueba de DNA | Actor | — | RF-006 | — |
| **A04** | Otorgar consentimiento explícito | Propietario | — | RF-023, RF-024 | RNF-007 |
| **A05** | Validar consistencia genealógica | Validador | < 100ms | RF-002 | RNF-005 |
| **A06** | Validar existencia de padres | Validador | < 50ms | RF-002 | RNF-005 |
| **A07** | Calcular coeficiente de endogamia | Validador | < 200ms | RF-013, RF-014 | RNF-003 |
| **A08** | Procesar muestra de DNA | Laboratorio | 24-48h | RF-008 | RNF-006 |
| **A09** | Enviar resultados con marcadores ISAG | Laboratorio | — | RF-008 | RNF-005 |
| **A10** | Validar resultados de DNA | Genetista | < 500ms | RF-009 | RNF-005 |
| **A11** | Firmar digitalmente validación | Genetista | — | RF-010 | RNF-009 |
| **A12** | Certificar pureza de raza | Genetista | < 200ms | RF-021, RF-022 | RNF-011 |
| **A13** | Cifrar datos genéticos | UMA | < 100ms | RF-027 | RNF-008 |
| **A14** | Registrar genealogía y resultados | UMA | < 50ms | RF-001, RF-008 | RNF-001 |
| **A15** | Registrar en audit trail | KIZUSHI | < 500ms | RF-015, RF-016 | RNF-010 |
| **A16** | Sellar certificado con PQC + LTV | KIZUSHI | < 500ms | RF-018 | RNF-010 |
| **A17** | Emitir eventos de dominio | UMA | < 20ms | RF-015 | RNF-004 |
| **A18** | Sincronizar con UMA-15 | UMA | < 500ms | RF-025 | RNF-001 |
| **A19** | Sincronizar con UMA-17 | UMA | < 500ms | RF-026 | RNF-001 |
| **A20** | Validar con WAHO Stud Book | UMA | < 1000ms | RF-027 | RNF-005 |
| **A21** | Notificar a SENASA | UMA | < 2000ms | RF-028 | RNF-001 |
| **A22** | Incrementar métricas | UMA | < 10ms | — | RNF-014 |
| **A23** | Recibir confirmación de certificación | Actor | — | RF-001 | — |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Consistencia genealógica válida? | Aciclicidad, padres únicos, existencia | Sí/No | RF-002 |
| **D02** | ¿Consentimiento válido? | GDPR Art. 9, vigente, explícito | Sí/No | RF-023, RF-024 |
| **D03** | ¿Resultados cumplen ISAG? | Panel ISAG 2023, marcadores válidos | Sí/No | RF-009 |
| **D04** | ¿Concordancia >= 95%? | Comparación de marcadores genéticos | Sí/No | RF-011, RF-012 |
| **D05** | ¿Coeficiente > 6.25%? | Algoritmo de Wright, umbral configurable | Sí/No | RF-013, RF-014 |
| **D06** | ¿Genealogía cumple WAHO? | Reglas de stud book WAHO | Sí/No | RF-021, RF-022 |
| **D07** | ¿Laboratorio disponible? | Timeout < 5000ms | Sí/No | RF-008 |
| **D08** | ¿WAHO disponible? | Timeout < 1000ms | Sí/No | RF-027 |
| **D09** | ¿SENASA disponible? | Timeout < 2000ms | Sí/No | RF-028 |
| **D10** | ¿Aprobar con justificación especial? | Coeficiente > 25%, Genetista decide | Sí/No | RF-013, RF-014 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01-A04 (Actores)** | RF-001, RF-006, RF-023, RF-024 | 13.3% |
| **A05-A07 (Validador)** | RF-002, RF-013, RF-014 | 10% |
| **A08-A09 (Laboratorio)** | RF-008 | 3.3% |
| **A10-A12 (Genetista)** | RF-009, RF-010, RF-011, RF-012, RF-021, RF-022 | 20% |
| **A13-A14 (UMA)** | RF-001, RF-008, RF-015, RF-016, RF-017, RF-018, RF-027 | 23.3% |
| **A15-A16 (KIZUSHI)** | RF-015, RF-018 | 6.7% |
| **A17-A22 (UMA/Sync)** | RF-015, RF-025, RF-026, RF-027, RF-028, RF-030 | 20% |
| **A23 (Actor)** | RF-001 | 3.3% |
| **Flujos Alternativos** | RF-019, RF-020, RF-029 | 10% |
| **Flujos de Excepción** | RF-002, RF-009, RF-011, RF-023 | 100% |
| **TOTAL** | **30 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-006 | 100% |
| **Seguridad** | RNF-007 a RNF-010 | 100% |
| **Usabilidad** | RNF-011 a RNF-013 | 100% |
| **Escalabilidad** | RNF-014 a RNF-015 | 100% |
| **TOTAL** | **15 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Sincronización asíncrona con UMA-15/17/WAHO/SENASA | Sync UMA-15 + Sync UMA-17 + Validar WAHO + Notificar SENASA | Todos completados o bufferizados | RNF-001, RNF-014 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Registro de genealogía** | Transacción ACID completa | Consistencia fuerte requerida |
| **Validación de DNA** | Síncrono con rollback si falla | Integridad genética garantizada |
| **Cifrado de datos genéticos** | Síncrono dentro de transacción | GDPR Art. 9 compliance |
| **Sincronización con UMA-15/17** | Asíncrona con fallback | Performance + resiliencia |
| **Notificación a SENASA** | Asíncrona con fallback | Performance + resiliencia |
| **Validación con WAHO** | Asíncrona con fallback | Performance + resiliencia |
| **Cálculo de endogamia** | Síncrono dentro de transacción | Prevención de endogamia |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación |
|-----------|------------|
| **Doble registro de genealogía simultáneo** | Distributed lock en Redis por `equino_id` |
| **Múltiples solicitudes de DNA para mismo equino** | Optimistic locking con `version` field |
| **Certificación concurrente de pureza** | Distributed lock en Redis por `equino_id` |
| **Sincronización concurrente con WAHO** | Idempotency keys en requests |
| **Múltiples firmas digitales** | Rate limiting + account lockout |

### 9.4. Manejo de Concurrencia en Estados

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> PendienteConsentimiento : Solicitar prueba DNA
    
    state "Prueba de DNA" as Prueba {
        state "PendienteConsentimiento" as PendienteCons
        state "EnProcesamiento" as Procesando
        state "ResultadosRecibidos" as Resultados
        state "Validada" as Validada
        state "Certificada" as Certificada
        state "Rechazada" as Rechazada
        
        PendienteCons --> Procesando : [consentimiento_valido]
        Procesando --> Resultados : [laboratorio_envia]
        Resultados --> Validada : [concordancia >= 95%]
        Resultados --> Rechazada : [concordancia < 95%]
        Validada --> Certificada : [genetista_firma]
    }
    
    PendienteConsentimiento --> Prueba
    Prueba --> Certificada : "certificado_generado"
    Prueba --> Rechazada : "resultado_rechazado"
    
    Certificada --> [*]
    Rechazada --> [*]
    
    note right of Prueba
        **Regiones ortogonales:**
        - Consentimiento (GDPR Art. 9)
        - Procesamiento (Laboratorio)
        - Validación (ISAG)
        - Certificación (Genetista)
    end note
```

---

## 10. Consideraciones de Performance

### 10.1. Tiempos por Actividad

| Actividad | p50 | p95 | p99 | SLA | Timeout |
|-----------|-----|-----|-----|-----|---------|
| **A01-A04: Interacción actor** | Variable | Variable | Variable | Variable | 60000ms |
| **A05: Validar consistencia genealógica** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A06: Validar existencia de padres** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A07: Calcular coeficiente de endogamia** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A08: Procesar muestra de DNA** | 24h | 48h | 72h | < 48h | 72h |
| **A09: Enviar resultados DNA** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A10: Validar resultados DNA** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A11: Firmar digitalmente** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A12: Certificar pureza de raza** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A13: Cifrar datos genéticos** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A14: Registrar genealogía** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A15: Registrar en audit trail** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A16: Sellar certificado** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A17: Emitir eventos** | 10ms | 18ms | 20ms | < 20ms | 100ms |
| **A18-A19: Sincronizar UMA-15/17** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A20: Validar con WAHO** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **A21: Notificar SENASA** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **A22: Incrementar métricas** | 5ms | 9ms | 10ms | < 10ms | 50ms |
| **A23: Confirmación al actor** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **TOTAL (p50)** | ~2500ms | — | — | < 3500ms | — |
| **TOTAL (p95)** | — | ~3500ms | — | < 4500ms | — |
| **TOTAL (p99)** | — | — | ~4000ms | < 5000ms | — |

### 10.2. Optimizaciones de Performance

| Optimización | Actividad Afectada | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de reglas WAHO** | A20 | -60% latencia | Redis cache (24h TTL) |
| **Cache de estándares ISAG** | A10 | -50% latencia | Redis cache (24h TTL) |
| **Validaciones en paralelo** | A05-A07 | -30% latencia | Promise.all |
| **Cifrado asíncrono** | A13 | No bloquea | Background job |
| **Audit asíncrono** | A15 | No bloquea | Background job |
| **Sellado asíncrono** | A16 | No bloquea | Background job |
| **Sincronización asíncrona** | A18-A21 | No bloquea | Job scheduler |
| **Algoritmo Wright optimizado** | A07 | -40% tiempo | Memoization + caching |
| **Detección de ciclos optimizada** | A05 | -50% tiempo | DFS con visited set |
| **Batch processing** | A14 | -40% latencia | Múltiples registros en lote |
| **Circuit breakers** | A18-A21 | Previene cascading failures | Resilience4j |
| **Fallback a buffer local** | A18-A21 | No bloquea | FallbackManager |

### 10.3. Bottlenecks Identificados

| Bottleneck | Actividad | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Procesamiento de DNA** | A08 | Tiempo biológico de laboratorio | SLA con laboratorios + alertas de demora | Integration Lead |
| **Validación con WAHO** | A20 | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Notificación SENASA** | A21 | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Cálculo de endogamia** | A07 | Complejidad algorítmica O(N) | Algoritmo Wright optimizado + caching | Data Scientist |
| **Detección de ciclos** | A05 | Complejidad algorítmica O(V+E) | DFS optimizado + visited set | Architect |
| **Sellado PQC** | A16 | ML-DSA-65 es lento | Parallel operations | Crypto Lead |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC11 | Verificación |
|----------|-----------|------------------------|--------------|
| **GDPR Art. 9** | Protección de datos genéticos | Consentimiento explícito + cifrado AES-256-GCM | Legal audit |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito versionado | Legal audit |
| **GDPR Art. 16** | Derecho de rectificación | Flujo de corrección con trazabilidad | Legal audit |
| **GDPR Art. 17** | Derecho al olvido | Crypto-shredding de datos genéticos | Legal audit |
| **GDPR Art. 20** | Derecho a la portabilidad | Exportación en HL7 FHIR Genomics | Legal audit |
| **WAHO Stud Book Rules** | Reglas de genealogía | Validación de genealogía según reglas WAHO | Integration test |
| **ISAG 2023 Panel** | Estándares de marcadores genéticos | Validación de resultados con estándares ISAG | Integration test |
| **HL7 FHIR R4 Genomics** | Intercambio de datos genómicos | Recurso MolecularSequence para exportación | Integration test |
| **SENASA Res. 211/2019** | Notificación de certificaciones | Notificación automática a SENASA | Integration test |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo con PQC + LTV | Legal audit |
| **ISO 27001 A.12** | Audit trail inmutable | KIZUSHI con PQC + LTV | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Firma digital + MFA + audit trail | External audit |
| **Wright's Coefficient** | Cálculo de endogamia | Algoritmo de Wright implementado | Unit test |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Datos Genéticos)** | Cifrado AES-256-GCM + GDPR Art. 9 | Privacy audit |
| **Consent** | Consentimiento explícito versionado | Consent tracking |
| **Transparency** | Genealogía y certificados visibles | UX test |
| **Accountability** | Audit trail inmutable con DID | Compliance audit |
| **Data Minimization** | Solo datos genéticos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para certificación y prevención | Privacy audit |
| **No Repudio** | Firma PQC + LTV + Firma Digital | Crypto audit |
| **Right to Rectification** | Flujo de corrección de genealogía | Legal audit |
| **Right to Erasure** | Crypto-shredding de datos genéticos | Legal audit |
| **Right to Portability** | Exportación en HL7 FHIR Genomics | Legal audit |
| **Animal Welfare** | Prevención de endogamia | Genetista validation |
| **Scientific Integrity** | Estándares ISAG + WAHO | Integration test |

### 11.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Registro de genealogía** | ✅ Sí | Permanente | Auditores |
| **Solicitud de prueba DNA** | ✅ Sí | Permanente | Auditores |
| **Consentimiento otorgado** | ✅ Sí | Permanente | Auditores + DPO |
| **Procesamiento de muestra** | ✅ Sí | Permanente | Auditores |
| **Recepción de resultados** | ✅ Sí | Permanente | Auditores |
| **Validación de DNA** | ✅ Sí | Permanente | Auditores + Genetista |
| **Certificación de pureza** | ✅ Sí | Permanente | Auditores + WAHO |
| **Cálculo de endogamia** | ✅ Sí | Permanente | Auditores |
| **Alerta de endogamia** | ✅ Sí | Permanente | Auditores + Veterinario |
| **Sincronización con UMA-15/17** | ✅ Sí | Permanente | Auditores |
| **Validación con WAHO** | ✅ Sí | Permanente | Auditores |
| **Notificación a SENASA** | ✅ Sí | Permanente | Auditores |
| **Exportación de documentación** | ✅ Sí | Permanente | Auditores |
| **Fallos de sincronización** | ✅ Sí | Permanente | Auditores + SRE |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 11.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **GDPR Art. 9: Protección datos genéticos** | ✅ Cumplido | Cifrado + consentimiento + access control |
| **GDPR Art. 7: Consentimiento informado** | ✅ Cumplido | Consentimiento explícito versionado |
| **GDPR Art. 16: Rectificación** | ✅ Cumplido | Flujo de corrección de genealogía |
| **GDPR Art. 17: Derecho al olvido** | ✅ Cumplido | Crypto-shredding de datos genéticos |
| **GDPR Art. 20: Portabilidad** | ✅ Cumplido | Exportación en HL7 FHIR Genomics |
| **WAHO Stud Book Rules: Genealogía** | ✅ Cumplido | Validación de genealogía según reglas WAHO |
| **ISAG 2023 Panel: Marcadores genéticos** | ✅ Cumplido | Validación de resultados con estándares ISAG |
| **HL7 FHIR R4 Genomics: Intercambio clínico** | ✅ Cumplido | Recurso MolecularSequence para exportación |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | Notificación automática a SENASA |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo con PQC + LTV |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | Firma digital + MFA + audit trail |
| **Wright's Coefficient: Endogamia** | ✅ Cumplido | Algoritmo de Wright implementado |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Swimlanes** | `02_Use_Case_Diagram.md` (actores) |
| **Actividades** | `01_Requirements_Specification.md` (flujos) |
| **Decisiones** | `08_Reglas_de_Negocio.md` (reglas BR-UMA-11-001 a BR-UMA-11-030) |
| **Forks/Joins** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Excepciones** | `16_Risk_Register_and_Assumptions.md` (riesgos) |

### 12.2. Trazabilidad hacia Adelante

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **Actividades** | `07_Sequence_Diagram.md` (interacciones) |
| **Decisiones** | `08_Final_Class_Design.md` (lógica) |
| **Excepciones** | `11_UC_Specific_Security_Threats.md` (amenazas) |
| **Performance** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Todas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |

### 12.3. Matriz de Trazabilidad de Actividades

| Actividad | Actividades (03) | RFs (01) | RNFs (01) | Reglas (BR) | APIs (06) | Eventos (07) | Tests (13) |
|-----------|------------------|----------|-----------|-------------|-----------|--------------|------------|
| **A01** | Seleccionar equino y solicitar genealogía | RF-001 | — | — | — | — | UMA-11-T-U-01 |
| **A02** | Ingresar datos de padre, madre y abuelos | RF-001 | — | BR-11-001 a BR-11-004 | — | — | UMA-11-T-U-02 |
| **A03** | Solicitar prueba de DNA | RF-006 | — | BR-11-006 | — | — | UMA-11-T-U-03 |
| **A04** | Otorgar consentimiento explícito | RF-023, RF-024 | RNF-007 | BR-11-023, BR-11-024 | — | — | UMA-11-T-U-04 |
| **A05** | Validar consistencia genealógica | RF-002 | RNF-005 | BR-11-001, BR-11-002, BR-11-003 | Validador | — | UMA-11-T-U-05 |
| **A06** | Validar existencia de padres | RF-002 | RNF-005 | BR-11-003 | Validador | — | UMA-11-T-U-06 |
| **A07** | Calcular coeficiente de endogamia | RF-013, RF-014 | RNF-003 | BR-11-013, BR-11-014 | Validador | — | UMA-11-T-U-07 |
| **A08** | Procesar muestra de DNA | RF-008 | RNF-006 | BR-11-008 | Laboratorio | — | UMA-11-T-I-01 |
| **A09** | Enviar resultados con marcadores ISAG | RF-008 | RNF-005 | BR-11-009 | Laboratorio | — | UMA-11-T-I-02 |
| **A10** | Validar resultados de DNA | RF-009 | RNF-005 | BR-11-009, BR-11-010 | ISAG | — | UMA-11-T-U-08 |
| **A11** | Firmar digitalmente validación | RF-010 | RNF-009 | BR-11-007 | SHUGO | — | UMA-11-T-S-01 |
| **A12** | Certificar pureza de raza | RF-021, RF-022 | RNF-011 | BR-11-021, BR-11-022 | WAHO | — | UMA-11-T-U-09 |
| **A13** | Cifrar datos genéticos | RF-027 | RNF-008 | BR-11-027 | KIZUSHI | — | UMA-11-T-S-02 |
| **A14** | Registrar genealogía y resultados | RF-001, RF-008 | RNF-001 | BR-11-001 a BR-11-005 | POST /v1/genealogia | GenealogiaRegistrada | UMA-11-T-I-03 |
| **A15** | Registrar en audit trail | RF-015, RF-016 | RNF-010 | BR-11-015 | KIZUSHI | — | UMA-11-T-I-04 |
| **A16** | Sellar certificado con PQC + LTV | RF-018 | RNF-010 | BR-11-015 | KIZUSHI | — | UMA-11-T-I-05 |
| **A17** | Emitir eventos de dominio | RF-015 | RNF-004 | — | Kafka | GenealogiaRegistrada, DNACertificado | UMA-11-T-I-06 |
| **A18** | Sincronizar con UMA-15 | RF-025 | RNF-001 | BR-11-025, BR-11-026 | UMA-15 API | — | UMA-11-T-I-07 |
| **A19** | Sincronizar con UMA-17 | RF-026 | RNF-001 | BR-11-025, BR-11-026 | UMA-17 API | — | UMA-11-T-I-08 |
| **A20** | Validar con WAHO Stud Book | RF-027 | RNF-005 | BR-11-016, BR-11-022 | WAHO API | — | UMA-11-T-I-09 |
| **A21** | Notificar a SENASA | RF-028 | RNF-001 | BR-11-029 | SENASA API | — | UMA-11-T-I-10 |
| **A22** | Incrementar métricas | — | RNF-014 | — | — | — | UMA-11-T-P-01 |
| **A23** | Recibir confirmación de certificación | RF-001 | — | — | — | — | UMA-11-T-E-01 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-11-001: Algoritmo de Wright para Cálculo de Endogamia

- **Estado**: ✅ Accepted
- **Contexto:** La endogamia puede causar problemas genéticos graves en equinos y debe detectarse proactivamente.
- **Decisión:** Implementar algoritmo de Wright para cálculo de coeficiente de consanguinidad, con umbrales configurables (6.25% alerta, 25% bloqueo automático).
- **Consecuencias**:
  - ✅ Prevención proactiva de problemas genéticos
  - ✅ Cumplimiento de normas de bienestar animal
  - ⚠️ Requiere genealogía completa hasta bisabuelos
  - ⚠️ Complejidad computacional para genealogías profundas
  - ⚠️ Posibles falsos positivos que requieren revisión de Genetista

### 13.2. ADR-AD-11-002: Consentimiento Explícito Versionado para DNA (GDPR Art. 9)

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos son datos sensibles especiales según GDPR Art. 9 y requieren consentimiento explícito versionado.
- **Decisión:** Implementar consentimiento explícito versionado con trazabilidad completa, cifrado AES-256-GCM y crypto-shredding cuando se solicita.
- **Consecuencias**:
  - ✅ Cumplimiento estricto de GDPR Art. 9
  - ✅ Protección de datos genéticos sensibles
  - ✅ Trazabilidad completa de consentimientos
  - ⚠️ Fricción adicional para el propietario
  - ⚠️ Requiere gestión de versiones de consentimiento
  - ⚠️ Necesita validación de vigencia antes de cada prueba

### 13.3. ADR-AD-11-003: Integración Asíncrona con Laboratorios de DNA

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de laboratorios de DNA pueden ser lentas o estar inactivas, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión:** Implementar integración asíncrona con laboratorios de DNA, con fallback a laboratorios alternativos y buffer local + reintentos.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de laboratorios
  - ⚠️ Requiere mecanismo robusto de reintento y reconciliación
  - ⚠️ Posible estado intermedio de "pendiente" que debe gestionarse

### 13.4. ADR-AD-11-004: Validación de Aciclicidad en Genealogía

- **Estado**: ✅ Accepted
- **Contexto:** Una genealogía con ciclos (un equino es su propio ancestro) es biológicamente imposible y indica error de datos.
- **Decisión:** Implementar validación de aciclicidad en cada registro de genealogía, rechazando automáticamente genealogías con ciclos.
- **Consecuencias**:
  - ✅ Integridad de genealogía garantizada
  - ✅ Prevención de errores de datos
  - ✅ Cumplimiento biológico
  - ⚠️ Complejidad de algoritmo de detección de ciclos
  - ⚠️ Requiere validación recursiva de ancestros

### 13.5. ADR-AD-11-005: Cifrado AES-256-GCM para Datos Genéticos

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos son sensibles (GDPR Art. 9) y requieren protección especial tanto en reposo como en tránsito.
- **Decisión:** Implementar cifrado AES-256-GCM para todos los datos genéticos (resultados de DNA, marcadores genéticos, certificados).
- **Consecuencias**:
  - ✅ Protección de datos genéticos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management estricto

### 13.6. ADR-AD-11-006: Validación de Genealogía con Reglas WAHO

- **Estado**: ✅ Accepted
- **Contexto:** La genealogía debe cumplir reglas de stud book WAHO para certificación oficial de pureza de raza.
- **Decisión:** Implementar validación de genealogía según reglas WAHO Stud Book, con fallback a validación local si WAHO no está disponible.
- **Consecuencias**:
  - ✅ Cumplimiento de estándares WAHO
  - ✅ Certificación oficial de genealogía
  - ✅ Interoperabilidad con stud books
  - ⚠️ Complejidad de reglas WAHO
  - ⚠️ Requiere actualización constante de reglas
  - ⚠️ Necesita validación con oficiales de stud book

### 13.7. ADR-AD-11-007: Integración Solo con Laboratorios Certificados ISAG

- **Estado**: ✅ Accepted
- **Contexto:** Las pruebas de DNA requieren laboratorios certificados con estándares ISAG para garantizar calidad de resultados.
- **Decisión:** Integrar solo con laboratorios certificados y autorizados en el sistema, con validación de certificación antes de cada prueba.
- **Consecuencias**:
  - ✅ Calidad de resultados garantizada
  - ✅ Cumplimiento de estándares ISAG
  - ✅ Trazabilidad de laboratorios
  - ⚠️ Limitación de laboratorios disponibles
  - ⚠️ Requiere proceso de certificación de laboratorios
  - ⚠️ Necesita monitoring de calidad de laboratorios

### 13.8. ADR-AD-11-008: Fallback Asíncrono para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de UMA-15, UMA-17, WAHO y SENASA pueden ser lentas o estar inactivas.
- **Decisión:** Si la sincronización supera los timeouts configurados, el sistema acepta la operación localmente y delega la sincronización a un job en segundo plano con reintentos.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de servicios externos
  - ⚠️ Requiere un mecanismo robusto de reintento y reconciliación
  - ⚠️ Posible estado intermedio de "pendiente" que debe gestionarse

### 13.9. ADR-AD-11-009: Interoperabilidad con HL7 FHIR Genomics

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos deben ser interoperables con sistemas clínicos externos usando estándar HL7 FHIR R4 Genomics.
- **Decisión:** Implementar soporte para HL7 FHIR R4 Genomics (recurso MolecularSequence) en exportación e importación de datos genómicos.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Cumplimiento de estándar HL7 FHIR R4 Genomics
  - ✅ Portabilidad de datos genéticos (GDPR Art. 20)
  - ⚠️ Complejidad de implementación de FHIR Genomics
  - ⚠️ Requiere certificación HL7
  - ⚠️ Necesita mantenimiento de schemas FHIR

### 13.10. ADR-AD-11-010: Prevención de Endogamia con Umbrales Configurables

- **Estado**: ✅ Accepted
- **Contexto:** La endogamia puede causar problemas genéticos graves y debe prevenirse proactivamente.
- **Decisión:** Implementar cálculo automático de coeficiente de endogamia con umbrales configurables (6.25% alerta, 25% bloqueo automático) y notificaciones a actores relevantes.
- **Consecuencias**:
  - ✅ Prevención proactiva de problemas genéticos
  - ✅ Cumplimiento de normas de bienestar animal
  - ✅ Alertas automáticas a actores relevantes
  - ⚠️ Requiere genealogía completa hasta bisabuelos
  - ⚠️ Complejidad computacional para genealogías profundas
  - ⚠️ Posibles falsos positivos que requieren revisión de Genetista

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-11-001** | Ciclo genealógico no detectado | 2 | 5 | 10 | Validación de aciclicidad + algoritmo DFS | Architect |
| **RISK-AD-11-002** | Laboratorio no disponible durante procesamiento | 3 | 4 | 12 | Fallback a laboratorio alternativo + buffer local | Integration Lead |
| **RISK-AD-11-003** | Consentimiento no válido para prueba de DNA | 3 | 4 | 12 | Consentimiento explícito versionado + validación | Legal Counsel |
| **RISK-AD-11-004** | Resultados de DNA no cumplen ISAG | 2 | 4 | 8 | Validación de estándares ISAG + rechazo automático | Genetista Lead |
| **RISK-AD-11-005** | Endogamia no detectada | 2 | 5 | 10 | Algoritmo de Wright + umbrales configurables | Data Scientist |
| **RISK-AD-11-006** | Fuga de datos genéticos | 1 | 5 | 5 | Cifrado AES-256-GCM + RLS + GDPR Art. 9 | Security Lead |
| **RISK-AD-11-007** | Pérdida de historial de pruebas de DNA | 1 | 5 | 5 | Audit trail inmutable + KIZUSHI WORM | DBA Lead |
| **RISK-AD-11-008** | Sincronización fallida con WAHO | 3 | 3 | 9 | Fallback asíncrono + reconciliación periódica | Integration Lead |
| **RISK-AD-11-009** | Incompatibilidad con HL7 FHIR Genomics | 2 | 4 | 8 | Validación de schemas FHIR + certificación HL7 | Integration Lead |
| **RISK-AD-11-010** | Violación de GDPR Art. 9 por exposición de datos genéticos | 1 | 5 | 5 | Cifrado + consentimientos + access control estricto | DPO |
| **RISK-AD-11-011** | Error en cálculo de coeficiente de endogamia | 2 | 4 | 8 | Validación con genetistas + algoritmo de Wright | Data Scientist |
| **RISK-AD-11-012** | Laboratorio envía resultados incorrectos | 2 | 4 | 8 | Validación cruzada + certificación de laboratorio | QA Lead |
| **RISK-AD-11-013** | SENASA rechaza notificaciones por formato incorrecto | 3 | 3 | 9 | Validación de formato SENASA + tests de integración | Integration Lead |
| **RISK-AD-11-014** | Storage excesivo por datos genéticos | 3 | 3 | 9 | Compresión + archiving de datos antiguos | DBA Lead |
| **RISK-AD-11-015** | Firma digital del Veterinario/Genetista no válida | 1 | 5 | 5 | Validación de certificado + revocación + renovación | Security Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-11) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-06/09/10) | Integración bidireccional |
| `04_Initial_Domain_Model.md` (UMA-11) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-11) | Estados gestionados |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en KIZUSHI |
| `10_Privacy_Framework.md` | Privacidad en datos genéticos (GDPR Art. 9) |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISAG, SENASA, GDPR Art. 9) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 Activity Diagrams** | OMG | https://www.omg.org/spec/UML/ | Notación de actividades |
| **BPMN 2.0** | OMG | https://www.bpmn.org/ | Modelado de procesos |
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
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | Mermaid, PlantUML, Lucidchart, draw.io | Diagramas de actividades |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del diagrama de actividad con 1 diagrama principal (~25 pasos, 6 swimlanes, 1 fork), 4 diagramas de flujos alternativos, 4 diagramas de flujos de excepción, descripción detallada de nodos, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en Mermaid (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en Mermaid (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en Mermaid (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (WAHO, ISAG, SENASA, GDPR Art. 9, HL7 FHIR)
- **Anexo G:** Ethics Compliance Checklist (GDPR Art. 5, 7, 9, 16, 17, 20)
- **Anexo H:** Audit Trail Specification
- **Anexo I:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo J:** Especificación de HL7 FHIR R4 Genomics (MolecularSequence)
- **Anexo K:** Reglas de Genealogía WAHO Stud Book
- **Anexo L:** Algoritmo de Wright para Cálculo de Endogamia
- **Anexo M:** Umbrales Configurables para Alertas de Endogamia
- **Anexo N:** Matriz de Consanguinidad Permitida por Raza
- **Anexo O:** Procedimiento de Firma Digital para Veterinarios y Genetistas
- **Anexo P:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo Q:** Procedimiento de Certificación de Pureza de Raza
- **Anexo R:** Procedimiento de Sincronización con UMA-15/17
- **Anexo S:** Procedimiento de Notificación a SENASA
- **Anexo T:** Procedimiento de Validación con WAHO Stud Book
- **Anexo U:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo V:** Procedimiento de Fallback y Reconciliación
- **Anexo W:** Procedimiento de Recuperación ante Fallos
- **Anexo X:** Procedimiento de Auditoría de Integridad de Genealogía
- **Anexo Y:** UML 2.5 Activity Diagram Specification
- **Anexo Z:** BPMN 2.0 Specification
- **Anexo AA:** HL7 FHIR R4 Genomics Specification
- **Anexo AB:** ISAG 2023 Panel Specification
- **Anexo AC:** WAHO Stud Book Rules
- **Anexo AD:** GDPR Art. 5, 7, 9, 16, 17, 20
- **Anexo AE:** ISO 11784/11785 Standard
- **Anexo AF:** UELN Standard (WAHO)
- **Anexo AG:** SENASA Resolución 211/2019
- **Anexo AH:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AI:** Wright's Coefficient of Inbreeding
- **Anexo AJ:** Lista de Laboratorios de DNA Certificados
- **Anexo AK:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo AL:** Lista de Enfermedades Genéticas Hereditarias Conocidas

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la gestión de genealogía y certificación genética en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-11. Acceso obligatorio para Tech Leads, Business Analysts, Data Architects, UX Designers, QA Leads, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>