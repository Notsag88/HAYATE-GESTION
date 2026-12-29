# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Business Analysts, QA Leads, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad clínica y regulatoria  
> **Estándar de Referencia:** UML 2.5 Activity Diagrams, BPMN 2.0, ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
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

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-10: Actualizar Atributos con Versionado** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante la gestión versionada de atributos clínicos y operativos del equino, con énfasis en las particularidades únicas de este UC:

- **Versionado temporal explícito** con `valid_from` y `valid_to`.
- **Almacenamiento Snapshot + Delta** para optimización.
- **Validación multi-nivel** (rangos por raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos).
- **Firma digital obligatoria** para atributos clínicos críticos.
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI.
- **Sincronización eventual** con UMA-15 (perfil) y UMA-17 (pasaporte).
- **Notificación regulatoria** a SENASA para atributos críticos.
- **Detección de anomalías y tendencias** mediante ML.
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16 y 20.

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC10 de forma ejecutable.
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades.
3. **Modelar decisiones** (gateways) con condiciones explícitas.
4. **Modelar concurrencia** (forks/joins) donde aplica (validaciones paralelas, sincronizaciones).
5. **Servir como contrato** entre negocio, desarrollo, legal y compliance.
6. **Facilitar la trazabilidad** desde requisitos hasta implementación.
7. **Servir de base** para los diagramas de secuencia y robustez.
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones.
9. **Validar performance** con tiempos estimados por actividad.
10. **Documentar compliance regulatorio y ético** (HL7 FHIR, SENASA, GDPR).

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|------------------|-------------------------------|
| **Operación principal** | Gestionar identidad nominal | **Gestionar evolución temporal de atributos** |
| **Volumen** | 1-5 cambios por equino | **Múltiples cambios por atributo a lo largo de la vida** |
| **Validación** | Formato, lista negra, prefijo | **Rangos, unidades, coherencia temporal, coherencia entre atributos** |
| **Temporalidad** | Historial simple | **Snapshot + Delta, consultas "as of date"** |
| **Firma requerida** | MFA del propietario | **Firma digital del veterinario (atributos clínicos)** |
| **Integración regulatoria** | Stud Books (WAHO) | **SENASA (atributos críticos) + HL7 FHIR** |
| **Inteligencia** | No | **Sí (Detector de anomalías y tendencias ML)** |
| **Exportación** | JSON/PDF | **JSON/PDF/HL7 FHIR Observation** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con ~25 nodos de actividad (~40 pasos)
- ✅ **4 diagramas de flujos alternativos** (actualización masiva, consulta as-of-date, restauración, exportación)
- ✅ **5 diagramas de flujos de excepción** (valor fuera de rango, superposición temporal, firma inválida, fallo de sincronización, fallo de notificación SENASA)
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos

### 1.5. No Alcance

- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Casos de uso de otros UCs del EPIC

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-10) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/04/06/08/09) | **Integración bidireccional**: validación de equinos, UMA-15, UMA-17 |
| `04_Initial_Domain_Model.md` (UMA-10) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-10) | **Complementa**: estados de versión |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 5, 7, 16, 20) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC10 |
|----------|----------|-------------|
| **Initial Node** | Círculo negro con borde | Punto de inicio del flujo |
| **Final Node** | Círculo negro con círculo alrededor | Punto de fin exitoso |
| **Flow Final Node** | Círculo con X | Fin de flujo alternativo/excepción |
| **Action** | Rectángulo redondeado | Actividad atómica |
| **Decision/Merge** | Rombo | Gateway con condiciones mutuamente excluyentes |
| **Fork/Join** | Barra gruesa horizontal/vertical | Concurrencia y sincronización |
| **Swimlane** | Partición vertical/horizontal | Responsabilidad por actor/rol/sistema |
| **Object Flow** | Línea con objeto | Paso de datos entre acciones |
| **Interruptible Region** | Rectángulo con borde punteado | Región cancelable |
| **Expansion Region** | Rectángulo con borde punteado | Iteración sobre colección |

### 2.2. Representación en Mermaid

Dado que Mermaid no tiene un tipo de diagrama `activityDiagram` nativo con swimlanes tradicionales, utilizamos `flowchart TB` con `subgraph` para simular carriles por actor/sistema:

| Elemento UML | Sintaxis Mermaid | Forma Visual |
|--------------|------------------|--------------|
| **Initial Node** | `start` | Círculo negro |
| **Final Node** | `stop` | Círculo con borde |
| **Flow Final Node** | `stop` dentro de excepción | Círculo con X |
| **Action** | `:acción;` o `id["acción"]` | Rectángulo redondeado |
| **Decision** | `if {condición} then ... else ... endif` | Rombo |
| **Fork/Join** | `par ... end` | Barras paralelas |
| **Swimlane** | `subgraph Actor { ... }` | Partición con título |
| **Object Flow** | `A -->\|"objeto"\| B` | Línea con etiqueta |
| **Note** | `note right of X` | Nota lateral |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **AD1** | **Single Entry, Single Exit** | Cada actividad tiene un punto de entrada y uno de salida |
| **AD2** | **No Dead Ends** | Todos los caminos llevan a un nodo final o de excepción |
| **AD3** | **Explicit Conditions** | Todas las decisiones tienen condiciones documentadas |
| **AD4** | **Named Activities** | Cada acción tiene un nombre claro y accionable |
| **AD5** | **Swimlane Clarity** | Cada swimlane representa un actor/rol/sistema claro |
| **AD6** | **Concurrency Explicit** | Forks/joins explícitos donde hay paralelismo |
| **AD7** | **Exception Handling** | Excepciones modeladas, no ignoradas |
| **AD8** | **Performance Annotations** | Tiempos estimados en actividades críticas |
| **AD9** | **Regulatory Compliance** | Validaciones regulatorias explícitas |
| **AD10** | **Ethics Compliance** | Protección de datos y consentimiento |
| **AD11** | **Clinical-Aware** | Procesos clínicos modelados explícitamente |
| **AD12** | **Temporal-Aware** | Versionado y consultas "as of date" |
| **AD13** | **Validation-Aware** | Validaciones multi-nivel (rangos, unidades, coherencia) |
| **AD14** | **Async-Processing-Aware** | Sincronización eventual con fallback |
| **AD15** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **AD16** | **Signature-Aware** | Firma digital para atributos críticos |
| **AD17** | **ML-Aware** | Detección de anomalías y tendencias |
| **AD18** | **Interoperability-Aware** | Soporte HL7 FHIR R4 |
| **AD19** | **Graceful Fallback** | Fallbacks graceful modelados |
| **AD20** | **Bidirectional Integration** | Integración con UMA-15, UMA-17, SENASA |
| **AD21** | **Snapshot-Delta-Aware** | Optimización de storage |
| **AD22** | **History-Preservation** | Preservación de historial inmutable |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Validar rangos`, `Crear versión` |
| **Decisión** | Pregunta con ¿? | `¿Valor en rango?`, `¿Firma válida?` |
| **Swimlane Actor** | Nombre del rol | `Veterinario`, `Coordinador` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `Validador` |
| **Objeto** | Sustantivo con tipo | `Atributo : Entity`, `Versión : ValueObject` |
| **Excepción** | Nombre del error | `VALOR_FUERA_RANGO`, `FIRMA_INVALIDA` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Veterinario, Coordinador, Propietario |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | Validador, KIZUSHI, Detector ML |
| **🟣 Morado** | Sistemas externos | UMA-15, UMA-17, SENASA, HL7 |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | Jobs de reintento, notificaciones |
| **🟤 Marrón** | Clinical Data | Atributos, versiones, snapshots |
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
[REG: SENASA/HL7/GDPR] [ETH: Art. X] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: SENASA Res. 211/2019] [ETH: GDPR Art. 5] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Actor Primario: Veterinario / Coordinador"]
        A1["Seleccionar equino y\natributo a actualizar"]
        A2["Ingresar nuevo valor,\nunidades y justificacion"]
        A3["Firmar digitalmente\n(si atributo critico)"]
        A4["Recibir confirmacion\nde version creada"]
    end

    subgraph Validador["Validador de Atributos (Motor Interno)"]
        A5["Validar rangos y unidades\nUCUM por especie/raza/edad"]
        A6["Validar coherencia temporal\n(valid_from < valid_to)"]
        A7["Validar coherencia entre\natributos relacionados"]
    end

    subgraph UMA["UMA Engine (Orquestador)"]
        A8["Crear nueva version\ncon valid_from = NOW()"]
        A9["Cerrar version anterior\ncon valid_to = NOW()"]
        A10["Almacenar snapshot/delta\noptimizando storage"]
        A11["Emitir evento\nAtributoVersionado"]
        A12["Incrementar metricas"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit Inmutable)"]
        A13["Registrar en audit trail\ncon firma PQC + LTV"]
    end

    subgraph Sync["Sistemas Externos (UMA-15/17, SENASA)"]
        A14["Sincronizar con UMA-15\n(perfil integral)"]
        A15["Sincronizar con UMA-17\n(pasaporte de vida)"]
        A16["Notificar a SENASA\n(si atributo critico)"]
    end

    subgraph ML["Detector de Anomalias (ML)"]
        A17["Evaluar cambio vs\numbrales configurables"]
        A18["Detectar tendencia\nsignificativa"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3

    A3 --> A5
    A5 --> A6
    A6 --> A7

    A7 --> A8
    A8 --> A9
    A9 --> A10
    A10 --> A13
    A13 --> A11

    A11 --> A14
    A11 --> A15
    A14 --> A16
    A15 --> A16
    A16 --> A17
    A17 --> A18
    A18 --> A12
    A12 --> A4
    A4 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff
    classDef mlNode fill:#f1c40f,stroke:#f39c12,stroke-width:2px,color:#000

    class A1,A2,A3,A4 actorNode
    class A5,A6,A7,A8,A9,A10,A11,A12 systemNode
    class A13 auditNode
    class A14,A15,A16 externalNode
    class A17,A18 mlNode
```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-10 (creación de nueva versión de atributo) consta de **~20 pasos** distribuidos en **5 swimlanes** (Actor, Validador, UMA Engine, KIZUSHI, Sistemas Externos, ML) con **1 fork asíncrono** para la sincronización con UMA-15/17 y SENASA.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~20 |
| **Total de decisiones** | 5 (validaciones) |
| **Total de forks asíncronos** | 1 (sincronización externa) |
| **Swimlanes** | 5 |
| **Tiempo total estimado (p50)** | ~1500ms |
| **Tiempo total estimado (p95)** | ~2000ms |
| **Tiempo total estimado (p99)** | ~2500ms |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Actor (Veterinario/Coordinador)** | 4 | 20% |
| **Validador de Atributos** | 3 | 15% |
| **UMA Engine** | 5 | 25% |
| **KIZUSHI** | 1 | 5% |
| **Sistemas Externos** | 3 | 15% |
| **Detector ML** | 2 | 10% |
| **TOTAL** | **20** | **100%** |

### 4.3. Detalles Paso a Paso

| Paso | Actor | Sistema | Descripción | SLA |
|------|-------|---------|-------------|-----|
| 1 | Veterinario | — | Selecciona equino y atributo | — |
| 2 | Veterinario | — | Ingresa valor, unidades, justificación | — |
| 3 | Veterinario | — | Firma digitalmente (si crítico) | — |
| 4 | — | Validador | Valida rangos y unidades UCUM | < 100ms |
| 5 | — | Validador | Valida coherencia temporal | < 50ms |
| 6 | — | Validador | Valida coherencia entre atributos | < 100ms |
| 7 | — | UMA | Crea nueva versión (valid_from = NOW) | < 50ms |
| 8 | — | UMA | Cierra versión anterior (valid_to = NOW) | < 50ms |
| 9 | — | UMA | Almacena snapshot/delta | < 100ms |
| 10 | — | KIZUSHI | Registra en audit trail PQC + LTV | < 500ms |
| 11 | — | UMA | Emite evento AtributoVersionado | < 20ms |
| 12 | — | UMA | Sincroniza con UMA-15 | < 500ms |
| 13 | — | UMA | Sincroniza con UMA-17 | < 500ms |
| 14 | — | UMA | Notifica a SENASA (si crítico) | < 2000ms |
| 15 | — | ML | Evalúa cambio vs umbrales | < 200ms |
| 16 | — | ML | Detecta tendencia significativa | < 500ms |
| 17 | — | UMA | Incrementa métricas | < 10ms |
| 18 | Veterinario | — | Recibe confirmación | — |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Actualización Masiva de Atributos

**Condición de activación:** El Coordinador actualiza múltiples atributos en una sola transacción atómica.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Coordinador de Santuario"]
        A1["Seleccionar equino"]
        A2["Ingresar multiples\nvalores de atributos"]
        A3["Confirmar actualizacion\nmasiva"]
        A10["Recibir confirmacion\nde actualizacion masiva"]
    end

    subgraph Validador["Validador de Atributos"]
        A4["Validar rangos y unidades\npara cada atributo"]
        A5["Validar coherencia temporal\npara cada atributo"]
        A6["Validar coherencia entre\natributos relacionados"]
    end

    subgraph UMA["UMA Engine"]
        A7["Iniciar transaccion\natomica"]
        A8["Crear nuevas versiones\npara cada atributo"]
        A9["Cerrar versiones\nanteriores"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit)"]
        A11["Registrar en audit trail\ncon firma PQC + LTV"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A7 --> A8
    A8 --> A9
    A9 --> A11
    A11 --> A10
    A10 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A10 actorNode
    class A4,A5,A6,A7,A8,A9 systemNode
    class A11 auditNode
```

**Resultado:** Múltiples atributos actualizados en transacción atómica. Si alguno falla, todos se revierten (rollback).

**Diferencias con flujo principal:**
- No requiere firma digital (atributos operativos)
- No requiere justificación individual
- Transacción atómica (rollback si falla alguno)
- Validación en lote

**Tiempo estimado:** ~3000ms (p95)

---

### 5.2. Alternativa 2: Consulta "As Of Date"

**Condición de activación:** Usuario consulta el estado de un atributo en una fecha histórica específica.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Usuario (Veterinario/Coordinador/Propietario)"]
        A1["Seleccionar equino\ny atributo"]
        A2["Ingresar fecha\nhistorica especifica"]
        A3["Solicitar consulta\n'as of date'"]
        A6["Visualizar version\nvigente en fecha"]
    end

    subgraph UMA["UMA Engine"]
        A4["Validar permisos\nde lectura"]
        A5["Buscar version donde\nvalid_from <= fecha AND\n(valid_to IS NULL OR\nvalid_to > fecha)"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff

    class A1,A2,A3,A6 actorNode
    class A4,A5 systemNode
```

**Resultado:** Versión vigente en la fecha solicitada mostrada con todos sus metadatos.

**Tiempo estimado:** ~200ms (p95)

---

### 5.3. Alternativa 3: Restauración de Versión Anterior

**Condición de activación:** Veterinario restaura una versión anterior de un atributo, creando una nueva versión con datos históricos.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Veterinario"]
        A1["Seleccionar equino,\natributo y version\na restaurar"]
        A2["Ingresar justificacion\nde restauracion\n(min 30 chars)"]
        A3["Firmar digitalmente"]
        A8["Recibir confirmacion\nde restauracion"]
    end

    subgraph Validador["Validador de Atributos"]
        A4["Validar rangos y unidades\nde datos historicos"]
    end

    subgraph UMA["UMA Engine"]
        A5["Crear nueva version\ncon datos historicos"]
        A6["Cerrar version actual\ncon valid_to = NOW()"]
    end

    subgraph KIZUSHI["KIZUSHI (Audit)"]
        A7["Registrar restauracion\nen audit trail"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A7 --> A8
    A8 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef auditNode fill:#e67e22,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A8 actorNode
    class A4,A5,A6 systemNode
    class A7 auditNode
```

**Resultado:** Nueva versión creada con datos históricos. Versión actual cerrada. Restauración registrada en audit trail.

**Tiempo estimado:** ~1500ms (p95)

---

### 5.4. Alternativa 4: Exportación de Historial Clínico

**Condición de activación:** Usuario exporta el historial completo de atributos en formatos estándar (PDF, JSON, HL7 FHIR).

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Usuario (Veterinario/Coordinador/Propietario)"]
        A1["Seleccionar equino\ny rango de atributos"]
        A2["Seleccionar formato\n(PDF, JSON, HL7 FHIR)"]
        A3["Solicitar exportacion"]
        A7["Descargar archivo\ngenerado"]
    end

    subgraph UMA["UMA Engine"]
        A4["Validar permisos\nde exportacion"]
        A5["Recuperar historial\ncompleto"]
        A6["Generar archivo\nen formato solicitado"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A7 --> stop(("Fin"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff

    class A1,A2,A3,A7 actorNode
    class A4,A5,A6 systemNode
```

**Resultado:** Archivo descargable con historial completo, firmas PQC visibles (en PDF) o embebidas (en JSON/FHIR).

**Tiempo estimado:** ~5000ms (p95) para historiales largos.

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Valor Fuera de Rango

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Veterinario"]
        A1["Ingresar valor de atributo"]
        A5["Recibir mensaje de error\ncon rango permitido"]
        A6["Corregir valor\ne intentar nuevamente"]
    end

    subgraph Validador["Validador de Atributos"]
        A2["Validar rango por\nespecie/raza/edad"]
        A3{"¿Valor dentro\ndel rango?"}
        A4["Retornar error especifico\n(VALOR_FUERA_RANGO)"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|No| A4
    A4 --> A5
    A5 --> A6
    A6 --> A2
    A3 -->|Sí| stop(("Continuar\ncon flujo principal"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A5,A6 actorNode
    class A2,A4 systemNode
    class A3 decisionNode
```

**Resultado:** Usuario recibe mensaje de error específico y puede corregir.

**Errores posibles:**
- `VALOR_FUERA_RANGO`: Valor no está dentro del rango configurado
- `UNIDAD_INCOMPATIBLE`: Unidad no compatible con tipo de atributo
- `RANGO_NO_CONFIGURADO`: No hay rango configurado para especie/raza/edad

---

### 6.2. Excepción 2: Superposición Temporal

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Veterinario"]
        A1["Ingresar valid_from\ny valid_to"]
        A5["Recibir mensaje de error\ncon superposicion"]
        A6["Ajustar fechas\ne intentar nuevamente"]
    end

    subgraph Validador["Validador de Atributos"]
        A2["Validar coherencia\ntemporal"]
        A3{"¿Hay superposicion\ncon versiones existentes?"}
        A4["Retornar error especifico\n(SUPERPOSICION_TEMPORAL)"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|Sí| A4
    A4 --> A5
    A5 --> A6
    A6 --> A2
    A3 -->|No| stop(("Continuar\ncon flujo principal"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A5,A6 actorNode
    class A2,A4 systemNode
    class A3 decisionNode
```

**Resultado:** Usuario recibe mensaje de error específico y debe ajustar fechas.

---

### 6.3. Excepción 3: Firma Digital Inválida

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph Actor["Veterinario"]
        A1["Firmar digitalmente\natributo critico"]
        A2["Ingresar credenciales\nMFA"]
        A6["Recibir mensaje de\nerror de autenticacion"]
        A7["Reintentar o contactar\nsoporte"]
    end

    subgraph SHUGO["SHUGO IAM"]
        A3["Validar firma digital\ny credenciales MFA"]
        A4{"¿Firma y MFA\nvalidos?"}
        A5["Retornar 401 Unauthorized\nFIRMA_INVALIDA"]
    end

    start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 -->|No| A5
    A5 --> A6
    A6 --> A7
    A7 --> A1
    A4 -->|Sí| stop(("Continuar\ncon flujo principal"))

    classDef actorNode fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff
    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A6,A7 actorNode
    class A3,A4,A5 systemNode
```

**Resultado:** Operación rechazada, usuario debe reintentar o contactar soporte.

**Medidas de seguridad adicionales:**
- Bloqueo de cuenta tras 5 intentos fallidos
- Notificación al propietario por email
- Registro en audit trail de intento fallido

---

### 6.4. Excepción 4: Fallo de Sincronización con UMA-15/17

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph UMA["UMA Engine"]
        A1["Intentar sincronizar\ncon UMA-15/17"]
        A2{"¿UMA-15/17 disponible\ny responde en <500ms?"}
        A3["Marcar sincronizacion\ncomo pendiente"]
        A4["Bufferizar actualizacion\nlocalmente"]
        A5["Programar job de\nreintento con backoff"]
    end

    subgraph External["UMA-15/17"]
        A6["Timeout o error"]
    end

    start --> A1
    A1 --> A2
    A2 -->|Sí| stop(("Sincronizacion\nexitosa"))
    A2 -->|No| A3
    A3 --> A4
    A4 --> A5
    A5 --> stop(("Actualizacion\nbufferizada"))

    A1 -. "Timeout" .-> A6

    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A4,A5 systemNode
    class A6 externalNode
```

**Resultado:** Actualización bufferizada localmente con reintentos automáticos.

**Estrategia de Reintento:**
| Intento | Delay | Total acumulado |
|---------|-------|-----------------|
| 1 | 1 minuto | 1 minuto |
| 2 | 5 minutos | 6 minutos |
| 3 | 15 minutos | 21 minutos |
| 4 | 1 hora | 1h 21min |
| 5 | 6 horas | 7h 21min |
| 6+ | 24 horas | 31h 21min |

**Tiempo total estimado (p95):** ~2500ms (timeout + fallback)

---

### 6.5. Excepción 5: Fallo de Notificación a SENASA

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    start(("Inicio"))

    subgraph UMA["UMA Engine"]
        A1["Intentar notificar\ncambio a SENASA"]
        A2{"¿SENASA disponible\ny responde en <2000ms?"}
        A3["Marcar notificacion\ncomo pendiente"]
        A4["Bufferizar notificacion\nlocalmente"]
        A5["Programar job de\nreintento con backoff"]
    end

    subgraph SENASA["SENASA API"]
        A6["Timeout o error"]
    end

    start --> A1
    A1 --> A2
    A2 -->|Sí| stop(("Notificacion\nexitosa"))
    A2 -->|No| A3
    A3 --> A4
    A4 --> A5
    A5 --> stop(("Notificacion\nbufferizada"))

    A1 -. "Timeout" .-> A6

    classDef systemNode fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef externalNode fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    classDef decisionNode fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff

    class A1,A2,A3,A4,A5 systemNode
    class A6 externalNode
```

**Resultado:** Notificación bufferizada localmente con reintentos automáticos.

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC10 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 5 | Fin de flujos de excepción |
| **Action** | ▭ | ~25 | Actividades atómicas |
| **Decision/Merge** | ◇ | 10+ | Gateways con condiciones |
| **Fork/Join** | ▬ | 1 | Concurrencia (sync asíncrono) |
| **Object Flow** | → con objeto | ~20 | Paso de datos |
| **Note** | 📝 | ~25 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Seleccionar equino y atributo | Actor | — | RF-001 | — |
| **A02** | Ingresar valor, unidades, justificación | Actor | — | RF-001, RF-016 | — |
| **A03** | Firmar digitalmente | Actor | — | RF-014 | RNF-009 |
| **A04** | Validar rangos y unidades | Validador | < 100ms | RF-009, RF-010 | RNF-005 |
| **A05** | Validar coherencia temporal | Validador | < 50ms | RF-012 | RNF-005 |
| **A06** | Validar coherencia entre atributos | Validador | < 100ms | RF-013 | RNF-005 |
| **A07** | Crear nueva versión | UMA | < 50ms | RF-001 | RNF-001 |
| **A08** | Cerrar versión anterior | UMA | < 50ms | RF-001 | RNF-001 |
| **A09** | Almacenar snapshot/delta | UMA | < 100ms | RF-018 | RNF-015 |
| **A10** | Registrar en audit trail | KIZUSHI | < 500ms | RF-015 | RNF-010 |
| **A11** | Emitir evento | UMA | < 20ms | RF-015 | RNF-004 |
| **A12** | Sincronizar con UMA-15 | UMA | < 500ms | RF-023 | RNF-001 |
| **A13** | Sincronizar con UMA-17 | UMA | < 500ms | RF-024 | RNF-001 |
| **A14** | Notificar a SENASA | UMA | < 2000ms | RF-021 | RNF-011 |
| **A15** | Evaluar cambio vs umbrales | ML | < 200ms | RF-019 | RNF-009 |
| **A16** | Detectar tendencia | ML | < 500ms | RF-020 | RNF-009 |
| **A17** | Incrementar métricas | UMA | < 10ms | — | RNF-014 |
| **A18** | Recibir confirmación | Actor | — | RF-001 | — |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Valor en rango? | Rango configurado por especie/raza/edad | Sí/No | RF-009 |
| **D02** | ¿Unidad compatible? | UCUM compatible con tipo de atributo | Sí/No | RF-010 |
| **D03** | ¿Coherencia temporal? | valid_from < valid_to, sin superposición | Sí/No | RF-012 |
| **D04** | ¿Coherencia entre atributos? | Relaciones lógicas válidas | Sí/No | RF-013 |
| **D05** | ¿Firma digital válida? | Certificado válido, no revocado, MFA correcto | Sí/No | RF-014 |
| **D06** | ¿Atributo crítico? | Peso, condición corporal, tratamiento | Sí/No | RF-021 |
| **D07** | ¿Cambio anómalo? | Excede umbrales configurables | Sí/No | RF-019 |
| **D08** | ¿Tendencia significativa? | Patrón sostenido en tiempo | Sí/No | RF-020 |
| **D09** | ¿UMA-15/17 disponible? | Timeout < 500ms | Sí/No | RF-023, RF-024 |
| **D10** | ¿SENASA disponible? | Timeout < 2000ms | Sí/No | RF-021 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01-A03 (Actor)** | RF-001, RF-014, RF-016 | 11.5% |
| **A04-A06 (Validador)** | RF-009 a RF-013 | 19.2% |
| **A07-A11 (UMA Engine)** | RF-001, RF-015, RF-017, RF-018 | 15.4% |
| **A12-A14 (Sincronización)** | RF-021, RF-023, RF-024 | 11.5% |
| **A15-A16 (ML)** | RF-019, RF-020 | 7.7% |
| **A17-A18 (Métricas/Confirmación)** | RF-001 | 3.8% |
| **Flujos Alternativos** | RF-002 a RF-008, RF-025, RF-026 | 30.8% |
| **Flujos de Excepción** | RF-009 a RF-026 | 100% |
| **TOTAL** | **26 RFs** | **100%** |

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
| **F01** | Sincronización asíncrona con UMA-15/17/SENASA | Sync UMA-15 + Sync UMA-17 + Notificación SENASA | Todos completados o bufferizados | RNF-001, RNF-014 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Creación de versión** | Transacción ACID completa | Consistencia fuerte requerida |
| **Cierre de versión anterior** | Síncrono con rollback si falla | Integridad temporal garantizada |
| **Sincronización con UMA-15/17** | Asíncrona con fallback | Performance + resiliencia |
| **Notificación a SENASA** | Asíncrona con fallback | Performance + resiliencia |
| **Detección de anomalías** | Asíncrona best-effort | Performance + resiliencia |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación |
|-----------|------------|
| **Doble creación de versión** | Database constraint `UNIQUE(atributo_id, valid_from)` + transaction isolation |
| **Actualización masiva concurrente** | Distributed lock en Redis por `equino_id` |
| **Restauración concurrente** | Optimistic locking con `version` field |
| **Sincronización concurrente con UMA-15/17** | Idempotency keys en requests |
| **Múltiples firmas digitales** | Rate limiting + account lockout |

### 9.4. Manejo de Concurrencia en Estados

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> Vigente : Crear version
    
    state "Version de Atributo" as Version {
        state "Validacion" as Val
        state "Creacion" as Crear
        state "Auditoria" as Audit
        
        Val --> Crear : [secuencial]
        Crear --> Audit : [secuencial]
    }
    
    Vigente --> Version
    Version --> Vigente : "valid_to = NOW()"
    Version --> Cerrada : "valid_to < NOW()"
    
    Cerrada --> [*]
    
    note right of Version
        **Regiones ortogonales:**
        - Validacion (sync)
        - Creacion (ACID)
        - Auditoria (sync)
    end note
```

---

## 10. Consideraciones de Performance

### 10.1. Tiempos por Actividad

| Actividad | p50 | p95 | p99 | SLA | Timeout |
|-----------|-----|-----|-----|-----|---------|
| **A01-A03: Interacción actor** | Variable | Variable | Variable | Variable | 60000ms |
| **A04: Validar rangos** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A05: Validar coherencia temporal** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A06: Validar coherencia atributos** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A07-A09: Crear/cerrar versión** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A10: Audit en KIZUSHI** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A11: Emitir evento** | 10ms | 18ms | 20ms | < 20ms | 100ms |
| **A12-A13: Sincronizar UMA-15/17** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A14: Notificar SENASA** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **A15-A16: Detección ML** | 200ms | 450ms | 500ms | < 500ms | 1000ms |
| **A17: Incrementar métricas** | 5ms | 9ms | 10ms | < 10ms | 50ms |
| **A18: Confirmación al actor** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **TOTAL (p50)** | ~1500ms | — | — | < 2000ms | — |
| **TOTAL (p95)** | — | ~2000ms | — | < 2500ms | — |
| **TOTAL (p99)** | — | — | ~2500ms | < 3000ms | — |

### 10.2. Optimizaciones de Performance

| Optimización | Actividad Afectada | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de rangos** | A04 | -50% latencia | Redis cache (24h TTL) |
| **Cache de coherencia** | A05, A06 | -40% latencia | Redis cache (1h TTL) |
| **Validaciones en paralelo** | A04-A06 | -30% latencia | Promise.all |
| **Audit asíncrono** | A10 | No bloquea | Background job |
| **Sincronización asíncrona** | A12-A14 | No bloquea | Job scheduler |
| **Detección ML asíncrona** | A15-A16 | No bloquea | Job scheduler |
| **Circuit breakers** | A12-A14 | Previene cascading failures | Resilience4j |
| **Batch processing** | A10 | -40% latencia | Múltiples entries en lote |
| **Snapshot optimization** | A09 | -70% storage | Solo primera versión |
| **Delta compression** | A09 | -50% storage | Compresión de deltas |

### 10.3. Bottlenecks Identificados

| Bottleneck | Actividad | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Audit en KIZUSHI** | A10 | Sellado PQC + LTV lento | Parallel operations | Crypto Lead |
| **Notificación SENASA** | A14 | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Detección ML** | A15-A16 | Modelo ML complejo | GPU acceleration | Data Scientist |
| **Sincronización UMA-15/17** | A12-A13 | Network I/O externo | Circuit breaker + fallback | Integration Lead |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC10 | Verificación |
|----------|-----------|------------------------|--------------|
| **HL7 FHIR R4** | Intercambio de datos clínicos | Exportación en formato Observation | Integration test |
| **UCUM** | Unidades de medida estándar | Validación y conversión automática | Unit test |
| **Escala de Henneke** | Condición corporal equina | Rango válido 1-9 | Unit test |
| **SENASA Res. 211/2019** | Notificación de atributos críticos | Notificación automática | Integration test |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo | Legal audit |
| **GDPR Art. 5** | Minimización de datos | Solo atributos necesarios | Privacy audit |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito | Legal audit |
| **GDPR Art. 16** | Derecho de rectificación | Flujo de restauración | Legal audit |
| **GDPR Art. 20** | Derecho a la portabilidad | Exportación en formatos estándar | Legal audit |
| **ISO 27001 A.12** | Audit trail inmutable | KIZUSHI con PQC + LTV | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Firma digital + MFA | External audit |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Transparency** | Historial completo visible | UX test |
| **Accountability** | Audit trail inmutable con DID | Compliance audit |
| **Data Minimization** | Solo atributos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para cuidado del equino | Privacy audit |
| **No Repudio** | Firma PQC + LTV en KIZUSHI | Crypto audit |
| **Right to Rectification** | Flujos de restauración con audit | Legal audit |
| **Right to Portability** | Exportación en HL7 FHIR | Legal audit |

### 11.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Creación de versión** | ✅ Sí | Permanente | Auditores |
| **Cierre de versión anterior** | ✅ Sí | Permanente | Auditores |
| **Restauración de versión** | ✅ Sí | Permanente | Auditores |
| **Exportación de historial** | ✅ Sí | Permanente | Auditores |
| **Sincronización con UMA-15/17** | ✅ Sí | Permanente | Auditores |
| **Notificación a SENASA** | ✅ Sí | Permanente | Auditores |
| **Detección de anomalía** | ✅ Sí | Permanente | Auditores + Veterinario |
| **Detección de tendencia** | ✅ Sí | Permanente | Auditores + Veterinario |
| **Fallos de sincronización** | ✅ Sí | Permanente | Auditores + SRE |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 11.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **HL7 FHIR R4: Intercambio clínico** | ✅ Cumplido | A15-A16, UC10.7 |
| **UCUM: Unidades estándar** | ✅ Cumplido | A04, UC10.9 |
| **Escala de Henneke: Condición corporal** | ✅ Cumplido | A04, UC10.9 |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | A14, UC10.16 |
| **Ley 14.346: Trazabilidad** | ✅ Cumplido | A10, UC10.12 |
| **GDPR Art. 5: Minimización** | ✅ Cumplido | Catálogo cerrado de atributos |
| **GDPR Art. 7: Consentimiento** | ✅ Cumplido | Consentimiento explícito |
| **GDPR Art. 16: Rectificación** | ✅ Cumplido | UC10.6 (Restauración) |
| **GDPR Art. 20: Portabilidad** | ✅ Cumplido | UC10.7 (Exportación) |
| **ISO 27001: Audit trail** | ✅ Cumplido | A10, UC10.12 |
| **SOC 2: Seguridad** | ✅ Cumplido | A03, UC10.1 (Firma digital) |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Swimlanes** | `02_Use_Case_Diagram.md` (actores) |
| **Actividades** | `01_Requirements_Specification.md` (flujos) |
| **Decisiones** | `08_Reglas_de_Negocio.md` (reglas BR-UMA-10-001 a BR-UMA-10-015) |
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
| **A01** | Seleccionar equino y atributo | RF-001 | — | — | — | — | UMA-10-T-U-01 |
| **A02** | Ingresar valor, unidades, justificación | RF-001, RF-016 | — | BR-10-007 | — | — | UMA-10-T-U-02 |
| **A03** | Firmar digitalmente | RF-014 | RNF-009 | BR-10-006 | SHUGO | — | UMA-10-T-S-01 |
| **A04** | Validar rangos y unidades | RF-009, RF-010 | RNF-005 | BR-10-004, BR-10-005 | Validador | — | UMA-10-T-U-03 |
| **A05** | Validar coherencia temporal | RF-012 | RNF-005 | BR-10-002, BR-10-003 | Validador | — | UMA-10-T-U-04 |
| **A06** | Validar coherencia entre atributos | RF-013 | RNF-005 | BR-10-009 | Validador | — | UMA-10-T-U-05 |
| **A07** | Crear nueva versión | RF-001 | RNF-001 | BR-10-001 | POST /v1/atributos | AtributoVersionado | UMA-10-T-I-01 |
| **A08** | Cerrar versión anterior | RF-001 | RNF-001 | BR-10-001 | PATCH /v1/atributos | AtributoVersionado | UMA-10-T-I-02 |
| **A09** | Almacenar snapshot/delta | RF-018 | RNF-015 | BR-10-008 | POST /v1/atributos | — | UMA-10-T-I-03 |
| **A10** | Registrar en audit trail | RF-015 | RNF-010 | BR-10-008 | KIZUSHI | — | UMA-10-T-I-04 |
| **A11** | Emitir evento | RF-015 | RNF-004 | — | Kafka | AtributoVersionado | UMA-10-T-I-05 |
| **A12** | Sincronizar con UMA-15 | RF-023 | RNF-001 | BR-10-010 | UMA-15 API | — | UMA-10-T-I-06 |
| **A13** | Sincronizar con UMA-17 | RF-024 | RNF-001 | BR-10-010 | UMA-17 API | — | UMA-10-T-I-07 |
| **A14** | Notificar a SENASA | RF-021 | RNF-011 | — | SENASA API | — | UMA-10-T-I-08 |
| **A15** | Evaluar cambio vs umbrales | RF-019 | RNF-009 | BR-10-011 | Detector ML | AlertaAnomala | UMA-10-T-I-09 |
| **A16** | Detectar tendencia | RF-020 | RNF-009 | BR-10-011 | Detector ML | AlertaTendencia | UMA-10-T-I-10 |
| **A17** | Incrementar métricas | — | RNF-014 | — | — | — | UMA-10-T-P-01 |
| **A18** | Recibir confirmación | RF-001 | — | — | — | — | UMA-10-T-E-01 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-10-001: Validaciones Secuenciales en Lugar de Paralelas

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de rangos, coherencia temporal y coherencia entre atributos podrían ejecutarse en paralelo para reducir latencia.
- **Decisión:** Ejecutar validaciones de forma secuencial para proporcionar feedback específico al usuario sobre la primera regla violada.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ⚠️ Latencia ligeramente mayor (~250ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones

### 13.2. ADR-AD-10-002: Sincronización Asíncrona con UMA-15/17 y SENASA

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de UMA-15, UMA-17 y SENASA pueden ser lentas o no estar disponibles, bloqueando el flujo síncrono.
- **Decisión:** Crear la versión localmente y delegar la sincronización a jobs asíncronos con reintentos y fallback.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de servicios externos
  - ⚠️ Estado intermedio "Pendiente" que debe gestionarse
  - ⚠️ Requiere monitoring de jobs

### 13.3. ADR-AD-10-003: Audit Inmediato en KIZUSHI

- **Estado**: ✅ Accepted
- **Contexto:** El registro en audit trail es crítico para compliance y no repudio.
- **Decisión:** Ejecutar el sellado en KIZUSHI de forma síncrona como parte del flujo principal, con fallback a buffer local si KIZUSHI falla.
- **Consecuencias**:
  - ✅ Garantía de audit trail completo
  - ✅ Cumplimiento de no repudio
  - ⚠️ Latencia adicional (~500ms)
  - ⚠️ Requiere fallback robusto

### 13.4. ADR-AD-10-004: Firma Digital Obligatoria para Atributos Críticos

- **Estado**: ✅ Accepted
- **Contexto:** Los atributos clínicos críticos son sensibles y deben protegerse contra suplantación.
- **Decisión:** Requerir firma digital válida del veterinario antes de procesar cambios en atributos críticos.
- **Consecuencias**:
  - ✅ Máxima seguridad para cambios críticos
  - ✅ Prevención de fraude y suplantación
  - ⚠️ Fricción adicional para el veterinario
  - ⚠️ Requiere UX clara para el flujo de firma

### 13.5. ADR-AD-10-005: Snapshot + Delta para Optimización de Storage

- **Estado**: ✅ Accepted
- **Contexto:** El historial de versiones puede crecer rápidamente, requiriendo optimización de storage.
- **Decisión:** Almacenar snapshot completo para la primera versión y deltas para versiones posteriores.
- **Consecuencias**:
  - ✅ Reducción de ~70% en storage
  - ✅ Reconstrucción eficiente de versiones históricas
  - ⚠️ Complejidad de lógica de reconstrucción
  - ⚠️ Requiere validación de integridad de deltas

### 13.6. ADR-AD-10-006: Detección de Anomalías con ML

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios anómalos en atributos pueden indicar problemas de salud que requieren atención inmediata.
- **Decisión:** Integrar detector de anomalías basado en ML con umbrales configurables como paso condicional (`<<extend>>`).
- **Consecuencias**:
  - ✅ Detección temprana de problemas de salud
  - ✅ Alertas proactivas al veterinario
  - ⚠️ Requiere entrenamiento de modelo ML
  - ⚠️ Posibles falsos positivos que requieren ajuste

### 13.7. ADR-AD-10-007: Fallback con Backoff Exponencial

- **Estado**: ✅ Accepted
- **Contexto:** Los reintentos de sincronización con UMA-15/17 y SENASA pueden saturar los servicios.
- **Decisión:** Implementar backoff exponencial (1min, 5min, 15min, 1h, 6h, 24h) para reintentos.
- **Consecuencias**:
  - ✅ Evita saturación de APIs externas
  - ✅ Mayor probabilidad de éxito en reintentos
  - ⚠️ Latencia total alta en caso de fallos persistentes
  - ⚠️ Requiere monitoring de cola de reintentos

### 13.8. ADR-AD-10-008: Transacción Atómica para Actualización Masiva

- **Estado**: ✅ Accepted
- **Contexto:** La actualización masiva de múltiples atributos debe ser atómica para mantener consistencia.
- **Decisión:** Implementar UC10.8 con transacción ACID (rollback si algún atributo falla).
- **Consecuencias**:
  - ✅ Consistencia de datos garantizada
  - ✅ Prevención de actualizaciones parciales
  - ⚠️ Mayor complejidad de transacciones
  - ⚠️ Posible bloqueo de recursos durante transacción larga

### 13.9. ADR-AD-10-009: Consultas Temporales "As Of Date"

- **Estado**: ✅ Accepted
- **Contexto:** Los veterinarios y auditores necesitan consultar el estado de un atributo en fechas históricas específicas.
- **Decisión:** Implementar UC10.4 con soporte nativo para consultas temporales usando índices en `valid_from` y `valid_to`.
- **Consecuencias**:
  - ✅ Soporte para análisis clínicos retrospectivos
  - ✅ Cumplimiento de requisitos de auditoría regulatoria
  - ⚠️ Requiere índices temporales en BD
  - ⚠️ Complejidad de queries con rangos de fechas

### 13.10. ADR-AD-10-010: Exportación en Formatos Estándar (HL7 FHIR)

- **Estado**: ✅ Accepted
- **Contexto:** El historial de atributos debe exportarse en formatos estándar para interoperabilidad con sistemas clínicos externos.
- **Decisión:** Implementar UC10.7 con soporte para PDF, JSON y HL7 FHIR R4 Observation.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Cumplimiento de GDPR Art. 20 (portabilidad)
  - ⚠️ Complejidad de implementación de FHIR
  - ⚠️ Requiere certificación HL7

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-10-001** | UMA-15/17/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallback asíncrono + job de reintento | Integration Lead |
| **RISK-AD-10-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-AD-10-003** | Rangos no configurados para raza/edad | 3 | 3 | 9 | Proceso de configuración inicial + alertas | Data Architect |
| **RISK-AD-10-004** | Intento de fraude con manipulación de historial | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-AD-10-005** | Race condition en actualizaciones concurrentes | 3 | 4 | 12 | Optimistic locking + distributed locks | Architect |
| **RISK-AD-10-006** | Timeout de sincronización con UMA-15/17 | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-AD-10-007** | Pérdida de versión en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-AD-10-008** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-AD-10-009** | Inconsistencia entre atributos relacionados | 3 | 4 | 12 | Validación de coherencia + alertas | QA Lead |
| **RISK-AD-10-010** | Bypass de firma digital | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-AD-10-011** | Conversión incorrecta de unidades | 2 | 4 | 8 | Librería UCUM validada + tests exhaustivos | QA Lead |
| **RISK-AD-10-012** | Falsos positivos en detección de anomalías | 3 | 3 | 9 | Umbrales configurables + validación veterinaria | Data Scientist |
| **RISK-AD-10-013** | Performance degradada con historial largo | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-AD-10-014** | Incompatibilidad con HL7 FHIR | 2 | 4 | 8 | Validación de schemas + tests de interoperabilidad | Integration Lead |
| **RISK-AD-10-015** | Storage excesivo por snapshots completos | 3 | 3 | 9 | Snapshot inicial + deltas + compresión | DBA Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/04/06/08/09) | Integración bidireccional |
| `04_Initial_Domain_Model.md` (UMA-10) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-10) | Estados gestionados |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en KIZUSHI |
| `10_Privacy_Framework.md` | Privacidad en atributos clínicos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (SENASA, Ley 14.346, HL7 FHIR) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 Activity Diagrams** | OMG | https://www.omg.org/spec/UML/ | Notación de actividades |
| **BPMN 2.0** | OMG | https://www.bpmn.org/ | Modelado de procesos |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del diagrama de actividad con 1 diagrama principal (~20 pasos, 5 swimlanes, 1 fork), 4 diagramas de flujos alternativos, 5 diagramas de flujos de excepción, descripción detallada de nodos, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en Mermaid (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en Mermaid (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en Mermaid (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (SENASA, Ley 14.346, HL7 FHIR, GDPR)
- **Anexo G:** Ethics Compliance Checklist (GDPR Art. 5, 7, 16, 20)
- **Anexo H:** Audit Trail Specification
- **Anexo I:** Catálogo de Atributos Versionables con Rangos
- **Anexo J:** Especificación de Conversión de Unidades (UCUM)
- **Anexo K:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo L:** Umbrales Configurables para Alertas de Cambio Anómalo
- **Anexo M:** Matriz de Coherencia entre Atributos Relacionados
- **Anexo N:** Procedimiento de Firma Digital para Veterinarios
- **Anexo O:** Procedimiento de Restauración de Versiones
- **Anexo P:** Procedimiento de Exportación de Historial Clínico
- **Anexo Q:** Procedimiento de Sincronización con UMA-15/17
- **Anexo R:** Procedimiento de Notificación a SENASA
- **Anexo S:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo T:** Procedimiento de Fallback y Reconciliación
- **Anexo U:** Procedimiento de Recuperación ante Fallos
- **Anexo V:** Procedimiento de Auditoría de Cambios
- **Anexo W:** UML 2.5 Activity Diagram Specification
- **Anexo X:** BPMN 2.0 Specification
- **Anexo Y:** HL7 FHIR R4 Specification
- **Anexo Z:** UCUM Specification
- **Anexo AA:** ISO 11784/11785 Standard
- **Anexo AB:** UELN Standard (WAHO)
- **Anexo AC:** SENASA Resolución 211/2019
- **Anexo AD:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AE:** GDPR Art. 5, 7, 16, 20
- **Anexo AF:** RFC 3126 - Long-Term Validation
- **Anexo AG:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo de la gestión versionada de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-10. Acceso obligatorio para Tech Leads, Business Analysts, Data Architects, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores.</i>
</div>