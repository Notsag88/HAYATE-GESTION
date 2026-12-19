# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, ML Engineers, Ethics Board, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 State Machines, Harel Statecharts, ISO/IEC/IEEE 29148, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Contexto: Relación con la Máquina de Estados Global del EPIC](#4-contexto-relación-con-la-máquina-de-estados-global-del-epic)
- [5. Máquina de Estados del Proceso de Detección y Resolución (UC05)](#5-máquina-de-estados-del-proceso-de-detección-y-resolución-uc05)
- [6. Máquina de Estados del DetecciónDuplicado (Vista de Ciclo de Vida)](#6-máquina-de-estados-del-deteccionduplicado-vista-de-ciclo-de-vida)
- [7. Máquina de Estados del MLModel (Vista de Ciclo de Vida)](#7-máquina-de-estados-del-mlmodel-vista-de-ciclo-de-vida)
- [8. Descripción Detallada de Estados del Proceso](#8-descripción-detallada-de-estados-del-proceso)
- [9. Descripción Detallada de Estados de Detección](#9-descripción-detallada-de-estados-de-detección)
- [10. Descripción Detallada de Estados de ML Model](#10-descripción-detallada-de-estados-de-ml-model)
- [11. Descripción Detallada de Transiciones](#11-descripción-detallada-de-transiciones)
- [12. Estados Compuestos y Sub-Máquinas](#12-estados-compuestos-y-sub-máquinas)
- [13. Regiones Ortogonales (Concurrencia)](#13-regiones-ortogonales-concurrencia)
- [14. Historias y Checkpoints](#14-historias-y-checkpoints)
- [15. Matriz de Estados vs. Actividades](#15-matriz-de-estados-vs-actividades)
- [16. Matriz de Estados vs. Requisitos](#16-matriz-de-estados-vs-requisitos)
- [17. Consideraciones de Concurrencia y Race Conditions](#17-consideraciones-de-concurrencia-y-race-conditions)
- [18. Consideraciones de Performance](#18-consideraciones-de-performance)
- [19. Consideraciones Regulatorias, de Compliance y Éticas](#19-consideraciones-regulatorias-de-compliance-y-éticas)
- [20. Trazabilidad](#20-trazabilidad)
- [21. ADRs de la Máquina de Estados](#21-adrs-de-la-máquina-de-estados)
- [22. Riesgos Específicos](#22-riesgos-específicos)
- [23. Referencias Cruzadas](#23-referencias-cruzadas)
- [24. Historial de Cambios](#24-historial-de-cambios)
- [25. Anexos](#25-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-05: Detectar y Resolver Duplicados** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de detección y resolución** como el **ciclo de vida de las detecciones** y el **ciclo de vida del ML Model**, con énfasis en las particularidades únicas de este UC:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model** con múltiples estados (Entrenando, Validando, Activo, Desactivado, Obsoleto)
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con estados de cola
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** por tipo de identificador
- **Ajuste automático** de thresholds según métricas de accuracy
- **Circuit breakers** para ML Model y GPU Cluster
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV

### 1.2. Triple Perspectiva

Este documento aborda **tres máquinas de estados complementarias**:

1. **Máquina de Estados del Proceso de Detección y Resolución (UC05)**: Modela el flujo interno del caso de uso, desde que se solicita la detección hasta que se completa la resolución (merge o desambiguación). Esta máquina tiene estados como `Idle`, `ValidatingAuth`, `ValidatingPerms`, `LoadingMLModel`, `ExtractingFeatures`, `SearchingSimilar`, `CalculatingSimilarity`, `ClassifyingDuplicate`, `BlockingLink`, `FlaggingForReview`, `AssigningReviewer`, `Reviewing`, `Merging`, `Disambiguating`, `SendingFeedback`, `PersistingAudit`, `EmittingEvents`, `Sealing`, `Notifying`, `AdjustingThresholds`, `Completed`, `Failed`.

2. **Máquina de Estados del DeteccionDuplicado (Vista de Ciclo de Vida)**: Modela cómo una detección específica evoluciona a través de su ciclo de vida, con estados únicos: `Pendiente`, `ExactoDetectado`, `ProbableDetectado`, `NoDuplicado`, `Asignado`, `EnRevision`, `ResueltoMerge`, `ResueltoDesambiguacion`, `EscaladoSupervisor`, `EscaladoEthicsBoard`, `Timeout`, `Cancelado`.

3. **Máquina de Estados del MLModel (Vista de Ciclo de Vida)**: Modela cómo el ML Model evoluciona a través de su ciclo de vida, con estados únicos: `Entrenando`, `Validando`, `PendienteAprobacionEthics`, `Activo`, `Desactivado`, `Obsoleto`, `Fallback`.

### 1.3. Particularidades de UMA-05 vs. UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) | UMA-05 (Detección Duplicados) |
|---------|---------------------|---------------------|------------------------|---------------------|------------------------------|
| **Estado inicial del equino** | — | NN | NN | Activo | **Cualquiera** |
| **Operación principal** | Crear | Crear | Actualizar + Migrar | CRUD | **Detect + Resolve** |
| **Estados del proceso** | 13 | 15 | 17 | 18 | **22** (+ LoadingMLModel, ExtractingFeatures, CalculatingSimilarity, ClassifyingDuplicate, BlockingLink, FlaggingForReview, AssigningReviewer, Reviewing, Merging, Disambiguating, SendingFeedback, AdjustingThresholds) |
| **Estados de detección** | 1 (creado) | 0 | 1 (vinculado) | 6 (verificación) | **12** (ciclo de vida completo) |
| **Estados de ML Model** | 0 | 0 | 0 | 0 | **7** (Entrenando → Obsoleto) |
| **Transiciones** | 28 | 32 | 38 | 40+ | **55+** |
| **Estados compuestos** | 3 | 4 | 5 | 6 | **8** (+ CalculatingSimilarity, Reviewing, Merging, Disambiguating) |
| **Regiones ortogonales** | 2 | 3 | 4 | 4 | **5** (+ cálculo de similitud multi-tipo, notificaciones multi-stakeholder) |
| **ML Integration** | No | No | No | Opcional | **Sí (core)** |
| **Ethics Oversight** | No | No | No | No | **Sí (obligatorio)** |
| **Human Review** | No | No | No | Opcional | **Sí (obligatorio para probables)** |
| **Feedback Loop** | No | No | No | No | **Sí** |
| **Two-Level Detection** | No | No | No | No | **Sí** |
| **Bidirectional Integration** | No | No | No | No | **Sí (con UMA-01/02/03/04)** |
| **Fallback graceful** | No | No | Sí | Sí | **Sí (a reglas heurísticas)** |
| **Circuit breakers** | No | No | Sí | Sí | **Sí (ML + GPU)** |
| **Revisión humana obligatoria** | No | No | No | No | **Sí (GDPR Art. 22)** |

### 1.4. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC05
2. **Documentar estados y transiciones** del proceso de detección y resolución
3. **Modelar máquina de estados del DeteccionDuplicado** con 12 estados de ciclo de vida
4. **Modelar máquina de estados del MLModel** con 7 estados de ciclo de vida
5. **Especificar guardas y efectos** de cada transición
6. **Integrar con la máquina global** del ciclo de vida del equino
7. **Identificar estados compuestos** y regiones ortogonales
8. **Modelar concurrencia** con regiones ortogonales (cálculo multi-tipo, notificaciones multi-stakeholder)
9. **Servir como contrato** entre negocio, desarrollo, ML engineering, legal, compliance y ética
10. **Facilitar la trazabilidad** desde requisitos hasta implementación
11. **Servir de base** para el diagrama de secuencia y robustez
12. **Identificar puntos de fallo** y estrategias de recovery
13. **Modelar ML lifecycle** (detección, inference, feedback, ajuste)
14. **Modelar supervisión ética** (auditoría, aprobación, transparencia)
15. **Modelar integración bidireccional** con otros UCs
16. **Modelar fallback graceful** a reglas heurísticas
17. **Modelar circuit breakers** para ML Model y GPU Cluster

### 1.5. Alcance

Este documento cubre:

- ✅ **3 máquinas de estados**: Proceso de Detección/Resolución + DeteccionDuplicado (ciclo de vida) + MLModel (ciclo de vida)
- ✅ **22 estados** en la máquina del proceso de detección/resolución
- ✅ **12 estados** en la máquina del DeteccionDuplicado
- ✅ **7 estados** en la máquina del MLModel
- ✅ **55+ transiciones** con guardas y efectos documentados
- ✅ **8 estados compuestos** con sub-máquinas
- ✅ **5 regiones ortogonales** para concurrencia
- ✅ **Historias y checkpoints** para recovery
- ✅ **Matrices de trazabilidad** completas
- ✅ **Consideraciones de concurrencia** y race conditions
- ✅ **Consideraciones de performance** por estado
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **10 ADRs** específicos de la máquina de estados
- ✅ **10 riesgos** específicos

### 1.6. No Alcance

- ❌ Máquina de estados completa del EPIC (→ `02_Equine_Lifecycle_State_Model.md`)
- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)

### 1.7. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: flujos y reglas de negocio |
| `02_Use_Case_Diagram.md` (UMA-05) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-05) | **Complementa**: entidades y VOs |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración bidireccional**: detección en tiempo real |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Referencia**: máquina global del equino |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de estados |
| `10_AI_Ethics_Standards.md` | **Rige**: ética en IA |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machines

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC05 |
|----------|--------------|-------------|
| **State** | Rectángulo redondeado | Estados del proceso, detección y ML Model |
| **Initial Pseudostate** | Círculo negro sólido | Punto de inicio |
| **Final State** | Círculo negro con borde | Estado terminal exitoso |
| **Transition** | Línea con flecha | Cambios entre estados |
| **Guard Condition** | `[condición]` | Condiciones de transición |
| **Trigger/Event** | `evento(param)` | Disparadores de transición |
| **Effect/Action** | `/ acción` | Efectos de transición |
| **Entry Action** | `entry / acción` | Al entrar al estado |
| **Exit Action** | `exit / acción` | Al salir del estado |
| **Do Activity** | `do / actividad` | Actividad continua en estado |
| **Composite State** | Estado con sub-máquina | Estados compuestos |
| **Orthogonal Regions** | Línea punteada horizontal | Concurrencia |
| **History State** | H en círculo | Recovery de estado |
| **Junction/Merge** | Círculo negro pequeño | Puntos de decisión |
| **Choice Pseudostate** | Rombo | Decisiones dinámicas |

### 2.2. Harel Statecharts

**Extensiones aplicadas:**

| Concepto | Descripción | Aplicación en UC05 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `CalculatingSimilarity` con sub-estados por tipo |
| **Orthogonal Regions** | Concurrencia explícita | Cálculo multi-tipo en paralelo, notificaciones multi-stakeholder |
| **History States** | Memoria de estado anterior | Recovery tras fallo de ML Model |
| **Deferred Events** | Eventos pospuestos | Eventos de feedback al ML Model |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones de progreso |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC05-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC05-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC05-3** | **Reachability** | Todos los estados alcanzables desde initial |
| **SM-UC05-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC05-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC05-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC05-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC05-8** | **Entry/Exit Actions** | Acciones de entrada/salida explícitas |
| **SM-UC05-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC05-10** | **Traceability** | Cada estado trazable a requisitos |
| **SM-UC05-11** | **Ethics Compliance** | Supervisión ética modelada explícitamente |
| **SM-UC05-12** | **Human-in-the-Loop** | Revisión humana obligatoria para casos críticos |
| **SM-UC05-13** | **Two-Level Detection** | Detección exacta + probable con diferentes acciones |
| **SM-UC05-14** | **Feedback Loop** | Aprendizaje continuo del ML Model |
| **SM-UC05-15** | **Graceful Fallback** | Fallback a reglas heurísticas cuando ML falla |
| **SM-UC05-16** | **Circuit Breaker** | Protección contra fallos en cascada |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `CalculatingSimilarity` |
| **Transición** | verbo + sustantivo | `calcularSimilitud` |
| **Evento** | sustantivo + verbo en pasado | `DuplicadoDetectado` |
| **Guarda** | expresión booleana | `[score > 0.95]` |
| **Efecto** | verbo en infinitivo | `/ bloquear vinculación` |
| **Entry Action** | `entry / inicializar` | `entry / cargar ML Model` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear accuracy` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Estados de validación | `ValidatingAuth`, `ValidatingPerms`, `LoadingMLModel` |
| **🟢 Verde** | Estados de éxito | `Completed`, `ResueltoMerge`, `ResueltoDesambiguacion`, `Activo` |
| **🟠 Naranja** | Estados de espera/retry | `Asignado`, `EnRevision`, `PendienteAprobacionEthics`, `Fallback` |
| **🔴 Rojo** | Estados de fallo | `Failed`, `Desactivado`, `Timeout`, `MergeFallido` |
| **🟣 Morado** | Estados de ML | `Entrenando`, `Validando`, `Obsoleto` |
| **🟡 Amarillo** | Estados de notificación | `Notifying`, `Pendiente` |
| **⚫ Negro** | Pseudostados | Initial, Final, History, Junction |
| **🟤 Marrón** | Estados de ética | `EscaladoEthicsBoard`, `PendienteAprobacionEthics` |

### 3.3. Anotaciones de Performance

Cada estado incluye:

```
[SLA: <target] [Avg Duration: Xms] [Timeout: Yms]
```

**Ejemplo:**

```
[SLA: <1000ms] [Avg: 500ms] [Timeout: 2000ms]
```

### 3.4. Anotaciones Regulatorias y Éticas

Cada estado regulatorio/ético incluye:

```
[REG: Ley/Resolución] [ETH: IEEE 7010 / NIST AI RMF / GDPR Art. 22] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [ETH: IEEE 7010 - Fairness] [Compliance: Obligatorio]
```

---

## 4. Contexto: Relación con la Máquina de Estados Global del EPIC

### 4.1. Posición del UC05 en la Máquina Global

El UC05 opera sobre equinos en cualquier estado vital y es **triggered** por los UCs UMA-01, 02, 03, 04 durante sus operaciones. Es el **sistema de integridad** del ecosistema HAYATE.

```plantuml
@startuml UC05_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC05 en la Maquina de Estados Global

[*] --> NN : "UC02: Registrar Equino NN"

NN --> Activo : "UC03: Regularizar Identidad\n(con microchip/UELN)"
NN --> Fallecido : "UC18: Fallecimiento\n(sin regularizar)"

Activo --> En_Rescate : "UC18: Transición a Rescate"
Activo --> Retirado : "UC18: Transición a Retiro"
Activo --> Fallecido : "UC18: Fallecimiento Natural"

En_Rescate --> En_Rehabilitacion : "UC18"
En_Rehabilitacion --> Activo : "UC18"
En_Rehabilitacion --> Adoptado : "UC18"
Adoptado --> Activo : "UC18 (retorno)"
Retirado --> Fallecido : "UC18"
Fallecido --> [*]

note right of NN
  **UC02 crea el equino aquí**
  UC05 detecta duplicados
  durante la creación
end note

note right of Activo
  **UC03 transiciona NN -> Activo**
  UC01 crea directamente aquí
  UC04 gestiona IDs aquí
  UC05 detecta duplicados
  en cada operación
end note

legend left
  **UC05 - Sistema de Integridad:**
  - Detecta duplicados
  - Resuelve duplicados
  - Bloquea vinculación
  - Notifica stakeholders
  - Aprende de feedback
  Integración bidireccional con todos los UCs
endlegend

@enduml

```

### 4.2. Diferencias entre Máquina de UC05 y Máquina Global

| Aspecto | Máquina de UC05 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de detección/resolución (minutos) | Ciclo de vida completo (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a minutos | Años |
| **Actores** | Sistema + revisor + ML Engineer + Ethics Board | Múltiples actores y sistemas |
| **Transiciones** | 55+ | 14 |
| **Estados** | 22 (proceso) + 12 (detección) + 7 (ML) = 41 | 7 |
| **Propósito** | Validar detección/resolución exitosa | Gestionar ciclo de vida |
| **ML Integration** | Sí (core) | No |
| **Ethics Oversight** | Sí (obligatorio) | No |
| **Human Review** | Sí (obligatorio para probables) | No |
| **Feedback Loop** | Sí | No |
| **Two-Level Detection** | Sí | No |
| **Bidirectional Integration** | Sí (con UMA-01/02/03/04) | No |

---

## 5. Máquina de Estados del Proceso de Detección y Resolución (UC05)

### 5.1. Diagrama Principal

```plantuml
@startuml UC05_State_Machine_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Maquina de Estados del Proceso de Deteccion y Resolucion - UC05

[*] --> Idle : "Trigger desde UC01/02/03/04\no Coordinador"

state Idle {
    entry: inicializar contexto
    do: esperar trigger
    exit: validar permisos
}

Idle --> ValidatingAuth : "trigger recibido\n/ validar autenticación"

state ValidatingAuth {
    entry: validar token con SHUGO
    do: introspect JWT
    exit: retornar resultado
}

ValidatingAuth --> ValidatingPerms : "token válido\n/ validar permisos"
ValidatingAuth --> Failed : "token inválido\n/ retornar 401"

state ValidatingPerms {
    entry: validar permisos con SHUGO
    do: evaluar políticas OPA
    exit: retornar resultado
}

ValidatingPerms --> LoadingMLModel : "permisos OK\n/ cargar ML Model"
ValidatingPerms --> Failed : "permisos insuficientes\n/ retornar 403"

state LoadingMLModel {
    entry: cargar ML Model activo
    do: verificar hash de integridad
    do: verificar circuit breaker
    exit: retornar resultado
}

LoadingMLModel --> ExtractingFeatures : "ML Model disponible\n/ extraer features"
LoadingMLModel --> FallbackHeuristico : "ML Model no disponible\n/ activar fallback"
LoadingMLModel --> Failed : "ML Model corrupto\n/ retornar 500"

state FallbackHeuristico {
    entry: activar reglas heurísticas
    do: aplicar exact match
    do: aplicar substring match
    do: aplicar Levenshtein distance
    exit: retornar score aproximado
}

FallbackHeuristico --> ClassifyingDuplicate : "score aproximado\n/ clasificar duplicado"

state ExtractingFeatures {
    entry: cargar features del nuevo identificador
    do: extraer features de microchip
    do: extraer features de UELN
    do: extraer features de nombre
    do: extraer features de foto
    do: extraer features de características
    exit: retornar features
}

ExtractingFeatures --> SearchingSimilar : "features extraídas\n/ buscar similares en BD"

state SearchingSimilar {
    entry: consultar BD
    do: buscar por tipo y valor
    do: aplicar índices B-Tree
    exit: retornar candidatos
}

SearchingSimilar --> CalculatingSimilarity : "candidatos encontrados\n/ calcular similitud"
SearchingSimilar --> ClassifyingDuplicate : "no hay candidatos\n/ clasificar como NoDuplicado"

state CalculatingSimilarity {
    state "Similitud Microchip" as SimMicro
    state "Similitud UELN" as SimUELN
    state "Similitud Nombre" as SimNombre
    state "Similitud Foto" as SimFoto
    state "Similitud Características" as SimCaract

    SimMicro --> Calculando
    Calculando --> Resultado
    Resultado --> [*]

    SimUELN --> Calculando
    Calculando --> Resultado
    Resultado --> [*]

    SimNombre --> Calculando
    Calculando --> Resultado
    Resultado --> [*]

    SimFoto --> Calculando
    Calculando --> Resultado
    Resultado --> [*]

    SimCaract --> Calculando
    Calculando --> Resultado
    Resultado --> [*]
}

CalculatingSimilarity --> ConsolidatingScores : "similitudes calculadas\n/ consolidar scores"

state ConsolidatingScores {
    entry: consolidar scores por tipo
    do: aplicar ponderación
    exit: retornar score final
}

ConsolidatingScores --> ClassifyingDuplicate : "score final\n/ clasificar duplicado"

state ClassifyingDuplicate {
    entry: cargar thresholds configurados
    do: comparar score con thresholds
    do: clasificar tipo de detección
    exit: retornar clasificación
}

ClassifyingDuplicate --> BlockingLink : "[score > 0.95]\n/ duplicado exacto"
ClassifyingDuplicate --> FlaggingForReview : "[0.80 <= score <= 0.95]\n/ duplicado probable"
ClassifyingDuplicate --> ContinuingNormal : "[score < 0.80]\n/ no es duplicado"

state BlockingLink {
    entry: bloquear vinculación
    do: crear registro en detecciones_duplicados
    do: crear entrada en audit trail
    exit: retornar resultado
}

BlockingLink --> EmittingEvents : "bloqueo completado\n/ emitir eventos"
BlockingLink --> Failed : "bloqueo falla\n/ retornar error"

state FlaggingForReview {
    entry: permitir vinculación con flag
    do: crear registro en detecciones_duplicados
    do: crear entrada en cola de revisión
    exit: retornar resultado
}

FlaggingForReview --> AssigningReviewer : "flag creado\n/ asignar revisor"

state AssigningReviewer {
    entry: buscar revisor disponible
    do: validar KYC del revisor
    do: aplicar estrategia round-robin
    exit: retornar revisor asignado
}

AssigningReviewer --> Reviewing : "revisor asignado\n/ iniciar revisión"
AssigningReviewer --> Failed : "no hay revisores disponibles\n/ escalar a supervisor"

state Reviewing {
    state "Analizar Score" as Analizar
    state "Comparar Features" as Comparar
    state "Decidir Acción" as Decidir

    Analizar -right-> Comparar
    Comparar -right-> Decidir

    note right of Analizar
      Revisor analiza score
      de similitud
    end note

    note right of Comparar
      Revisor compara features
      lado a lado
    end note

    note right of Decidir
      Revisor decide:
      - Es duplicado
      - No es duplicado
      - Requiere escalado
    end note
}

Reviewing --> Merging : "[decisión = EsDuplicado]\n/ ejecutar merge"
Reviewing --> Disambiguating : "[decisión = NoEsDuplicado]\n/ ejecutar desambiguación"
Reviewing --> EscalatingSupervisor : "[decisión = RequiereEscalado]\n/ escalar a supervisor"
Reviewing --> Timeout : "[timeout 24h]\n/ reasignar"

state Merging {
    entry: validar merge posible
    do: ejecutar merge atómico
    do: preservar historial
    do: mantener DID definitivo
    do: actualizar referencias
    exit: retornar resultado
}

Merging --> EmittingEvents : "merge exitoso\n/ emitir eventos"
Merging --> Failed : "merge falla\n/ rollback + retornar error"

state Disambiguating {
    entry: validar desambiguación
    do: registrar justificación
    do: enviar feedback al ML Model
    do: actualizar dataset de entrenamiento
    exit: retornar resultado
}

Disambiguating --> EmittingEvents : "desambiguación exitosa\n/ emitir eventos"
Disambiguating --> Failed : "desambiguación falla\n/ retornar error"

state EscalatingSupervisor {
    entry: escalar a supervisor
    do: notificar supervisor
    do: esperar decisión
    exit: retornar resultado
}

EscalatingSupervisor --> EscalatingEthicsBoard : "[supervisor escala]\n/ escalar a Ethics Board"
EscalatingSupervisor --> Merging : "[supervisor decide merge]\n/ ejecutar merge"
EscalatingSupervisor --> Disambiguating : "[supervisor decide desambiguación]\n/ ejecutar desambiguación"

state EscalatingEthicsBoard {
    entry: escalar a Ethics Board
    do: notificar Ethics Board
    do: esperar aprobación
    exit: retornar resultado
}

EscalatingEthicsBoard --> Merging : "[Ethics Board aprueba merge]\n/ ejecutar merge"
EscalatingEthicsBoard --> Disambiguating : "[Ethics Board aprueba desambiguación]\n/ ejecutar desambiguación"
EscalatingEthicsBoard --> Failed : "[Ethics Board rechaza]\n/ retornar error"

state Timeout {
    entry: timeout de revisión
    do: reasignar a otro revisor
    do: notificar nuevo revisor
    exit: retornar resultado
}

Timeout --> AssigningReviewer : "[reasignaciones < 3]\n/ reasignar"
Timeout --> EscalatingSupervisor : "[reasignaciones >= 3]\n/ escalar"

state ContinuingNormal {
    entry: continuar con flujo normal
    do: permitir vinculación
    exit: retornar resultado
}

ContinuingNormal --> EmittingEvents : "vinculación permitida\n/ emitir eventos"

state EmittingEvents {
    entry: crear CloudEvents
    do: publicar DuplicadoDetectado/DuplicadoProbableDetectado/DuplicadoResuelto/IdentidadesFusionadas/DesambiguacionCompletada
    exit: confirmar publicación
}

EmittingEvents --> Sealing : "eventos emitidos\n/ sellar con PQC"
EmittingEvents --> EventPending : "Kafka falla\n/ buffer + retry"

state Sealing {
    entry: calcular hash SHA-512
    do: firmar con Ed25519
    do: firmar con ML-DSA-65
    do: obtener timestamp RFC 3161
    do: crear LTV Archive
    do: almacenar en WORM
    exit: retornar referencia
}

Sealing --> Notifying : "sellado OK\n/ notificar stakeholders"
Sealing --> EventPending : "KIZUSHI falla\n/ buffer + retry"

state Notifying {
    state "Notificar Coordinador\nEquino Existente" as NotifCoordExist
    state "Notificar Coordinador\nEquino Nuevo" as NotifCoordNuevo
    state "Notificar Revisor" as NotifRevisor
    state "Notificar ML Engineer" as NotifMLEng
    state "Notificar Ethics Board" as NotifEthics

    NotifCoordExist --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]

    NotifCoordNuevo --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]

    NotifRevisor --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]

    NotifMLEng --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]

    NotifEthics --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]
}

Notifying --> AdjustingThresholds : "notificaciones enviadas\n/ ajustar thresholds"
Notifying --> Completed : "notificaciones fallan\n/ continuar (best effort)"

state AdjustingThresholds {
    entry: monitorear métricas de accuracy
    do: calcular nuevos thresholds
    do: aplicar ajustes
    exit: retornar resultado
}

AdjustingThresholds --> Completed : "thresholds ajustados\n/ retornar resultado"
AdjustingThresholds --> DeactivatingML : "[accuracy < 0.80]\n/ desactivar ML"

state DeactivatingML {
    entry: desactivar ML Model
    do: notificar ML Engineer
    do: notificar Ethics Board
    do: activar fallback permanente
    exit: retornar resultado
}

DeactivatingML --> Completed : "ML desactivado\n/ retornar resultado"

state Completed {
    entry: retornar HTTP 200/201/409
    do: notificar a actor
    do: incrementar métricas
    do: loguear en KIZUSHI
    exit: limpiar contexto
}

Completed --> [*] : "flujo exitoso"

state Failed {
    entry: loguear error
    do: retornar código HTTP
    exit: limpiar contexto
}

Failed --> [*] : "flujo fallido"

state EventPending {
    entry: bufferizar evento
    do: retry con backoff
    exit: alertar SRE
}

EventPending --> Completed : "retry exitoso\n/ retornar 202"
EventPending --> DLQ : "3 retries fallan\n/ enviar a DLQ"

state DLQ {
    entry: enviar a Dead Letter Queue
    do: alertar a SRE
    exit: esperar intervención manual
}

DLQ --> [*] : "requiere intervención"

note right of CalculatingSimilarity
  **Regiones Ortogonales:**
  - Similitud Microchip
  - Similitud UELN
  - Similitud Nombre
  - Similitud Foto
  - Similitud Características
  Ejecución en paralelo
end note

note right of Reviewing
  **Revisión Humana:**
  - Analizar score
  - Comparar features
  - Decidir acción
  GDPR Art. 22 compliance
end note

note right of Merging
  **Merge Atómico:**
  - Transacción ACID
  - Preservar historial
  - Mantener DID definitivo
  - Actualizar referencias
end note

note right of Notifying
  **Regiones Ortogonales:**
  - Notificar Coordinador Existente
  - Notificar Coordinador Nuevo
  - Notificar Revisor
  - Notificar ML Engineer
  - Notificar Ethics Board
  Ejecución en paralelo
end note

@enduml

```

### 5.2. Resumen de la Máquina de Estados del Proceso

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 22 |
| **Estados simples** | 14 |
| **Estados compuestos** | 8 (LoadingMLModel, ExtractingFeatures, SearchingSimilar, CalculatingSimilarity, ClassifyingDuplicate, Reviewing, Merging, Disambiguating, Notifying, AdjustingThresholds) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 55+ |
| **Transiciones con guardas** | 30 |
| **Transiciones con efectos** | 55+ |
| **Entry actions** | 22 |
| **Exit actions** | 22 |
| **Do activities** | 40+ |
| **Regiones ortogonales** | 5 |
| **Duración total estimada (p50)** | < 1500ms (detección exacta) |
| **Duración total estimada (p95)** | < 2500ms (detección probable) |
| **Duración total estimada (p99)** | < 3500ms (con revisión manual) |

---

## 6. Máquina de Estados del DeteccionDuplicado (Vista de Ciclo de Vida)

### 6.1. Diagrama de Estados del DeteccionDuplicado

```plantuml
@startuml UC05_Deteccion_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del DeteccionDuplicado — Vista de Ciclo de Vida (疾風)

[*] --> Pendiente : "UC05: Trigger de detección\n(creación inicial)"

Pendiente --> ExactoDetectado : "UC05: Score > 0.95\n(duplicado exacto)"
Pendiente --> ProbableDetectado : "UC05: Score 0.80-0.95\n(duplicado probable)"
Pendiente --> NoDuplicado : "UC05: Score < 0.80\n(no es duplicado)"

ExactoDetectado --> Cancelado : "UC05: Vinculación bloqueada\nautomáticamente"

ProbableDetectado --> Asignado : "UC05: Asignar a revisor"

Asignado --> EnRevision : "UC05: Revisor abre caso"
Asignado --> Timeout : "UC05: Timeout 24h"

EnRevision --> ResueltoMerge : "UC05: Revisor decide merge"
EnRevision --> ResueltoDesambiguacion : "UC05: Revisor decide desambiguación"
EnRevision --> EscaladoSupervisor : "UC05: Revisor escala"
EnRevision --> Timeout : "UC05: Timeout 24h"

Timeout --> Reasignado : "UC05: Reasignar a otro revisor"
Reasignado --> Asignado : "UC05: Nuevo revisor asignado"
Reasignado --> EscaladoSupervisor : "UC05: 3 reasignaciones fallan"

EscaladoSupervisor --> ResueltoMerge : "UC05: Supervisor decide merge"
EscaladoSupervisor --> ResueltoDesambiguacion : "UC05: Supervisor decide desambiguación"
EscaladoSupervisor --> EscaladoEthicsBoard : "UC05: Supervisor escala"

EscaladoEthicsBoard --> ResueltoMerge : "UC05: Ethics Board aprueba merge"
EscaladoEthicsBoard --> ResueltoDesambiguacion : "UC05: Ethics Board aprueba desambiguación"
EscaladoEthicsBoard --> Cancelado : "UC05: Ethics Board rechaza"

ResueltoMerge --> [*] : "Estado final\n(merge completado)"
ResueltoDesambiguacion --> [*] : "Estado final\n(desambiguación completada)"
NoDuplicado --> [*] : "Estado final\n(no es duplicado)"
Cancelado --> [*] : "Estado final\n(cancelado)"

note right of Pendiente
  **Estado Inicial:**
  - Detección creada
  - Score no calculado
  - Esperando ML inference
end note

note right of ExactoDetectado
  **Duplicado Exacto:**
  - Score > 0.95
  - Bloqueo automático
  - No requiere revisión humana
end note

note right of ProbableDetectado
  **Duplicado Probable:**
  - Score 0.80-0.95
  - Requiere revisión humana
  - GDPR Art. 22 compliance
end note

note right of NoDuplicado
  **No es Duplicado:**
  - Score < 0.80
  - Vinculación permitida
  - Sin acciones adicionales
end note

note right of Asignado
  **Revisor Asignado:**
  - KYC validado
  - Round-robin o por carga
  - Timeout 24h
end note

note right of EnRevision
  **En Revisión:**
  - Revisor analizando
  - Comparando features
  - Decisión pendiente
end note

note right of ResueltoMerge
  **Merge Completado:**
  - Identidades fusionadas
  - Historial preservado
  - DID definitivo mantenido
end note

note right of ResueltoDesambiguacion
  **Desambiguación Completada:**
  - Falso positivo identificado
  - Feedback enviado al ML
  - Dataset actualizado
end note

note right of EscaladoSupervisor
  **Escalado a Supervisor:**
  - Caso complejo
  - O 3 reasignaciones fallidas
  - Esperando decisión
end note

note right of EscaladoEthicsBoard
  **Escalado a Ethics Board:**
  - Caso ético complejo
  - Esperando aprobación
  - Supervisión ética
end note

@enduml
```

### 6.2. Descripción de Estados del DeteccionDuplicado

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Pendiente** | Detección creada, score no calculado | Trigger de detección | ExactoDetectado, ProbableDetectado, NoDuplicado | Segundos |
| **ExactoDetectado** | Duplicado exacto detectado (score > 0.95) | ML inference | Cancelado | Minutos |
| **ProbableDetectado** | Duplicado probable detectado (score 0.80-0.95) | ML inference | Asignado | Minutos |
| **NoDuplicado** | No es duplicado (score < 0.80) | ML inference | — (estado final) | Segundos |
| **Asignado** | Revisor asignado, esperando revisión | Asignación automática | EnRevision, Timeout | Horas |
| **EnRevision** | Revisor analizando el caso | Revisor abre caso | ResueltoMerge, ResueltoDesambiguacion, EscaladoSupervisor, Timeout | Minutos a horas |
| **Timeout** | Timeout de revisión (24h) | Timer expira | Reasignado | Segundos |
| **Reasignado** | Duplicado reasignado a otro revisor | Reasignación automática | Asignado, EscaladoSupervisor | Segundos |
| **EscaladoSupervisor** | Escalado a supervisor | Revisor o sistema escala | ResueltoMerge, ResueltoDesambiguacion, EscaladoEthicsBoard | Horas a días |
| **EscaladoEthicsBoard** | Escalado a Ethics Board | Supervisor escala | ResueltoMerge, ResueltoDesambiguacion, Cancelado | Días a semanas |
| **ResueltoMerge** | Merge completado | Revisor/supervisor/Ethics Board decide merge | — (estado final) | Minutos |
| **ResueltoDesambiguacion** | Desambiguación completada | Revisor/supervisor/Ethics Board decide desambiguación | — (estado final) | Minutos |
| **Cancelado** | Detección cancelada | Bloqueo automático o Ethics Board rechaza | — (estado final) | Segundos |

### 6.3. Transiciones del DeteccionDuplicado

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Pendiente` | Trigger de detección | — | Crear registro en detecciones_duplicados |
| `Pendiente → ExactoDetectado` | ML inference completada | `[score > 0.95]` | Bloquear vinculación, crear audit entry |
| `Pendiente → ProbableDetectado` | ML inference completada | `[0.80 <= score <= 0.95]` | Flaggear para revisión, crear entrada en cola |
| `Pendiente → NoDuplicado` | ML inference completada | `[score < 0.80]` | Permitir vinculación |
| `ExactoDetectado → Cancelado` | Bloqueo automático | — | Notificar coordinadores, emitir evento |
| `ProbableDetectado → Asignado` | Asignación automática | `[revisor disponible]` | Asignar revisor, notificar |
| `Asignado → EnRevision` | Revisor abre caso | — | Iniciar timer de timeout |
| `Asignado → Timeout` | Timer 24h expira | `[timeout]` | Reasignar automáticamente |
| `EnRevision → ResueltoMerge` | Revisor decide merge | `[decisión = EsDuplicado]` | Ejecutar merge atómico |
| `EnRevision → ResueltoDesambiguacion` | Revisor decide desambiguación | `[decisión = NoEsDuplicado]` | Ejecutar desambiguación, enviar feedback |
| `EnRevision → EscaladoSupervisor` | Revisor escala | `[decisión = RequiereEscalado]` | Notificar supervisor |
| `EnRevision → Timeout` | Timer 24h expira | `[timeout]` | Reasignar automáticamente |
| `Timeout → Reasignado` | Reasignación automática | `[reasignaciones < 3]` | Asignar nuevo revisor |
| `Timeout → EscaladoSupervisor` | Reasignación falla | `[reasignaciones >= 3]` | Escalar a supervisor |
| `Reasignado → Asignado` | Nuevo revisor asignado | — | Notificar nuevo revisor |
| `Reasignado → EscaladoSupervisor` | 3 reasignaciones fallan | — | Escalar a supervisor |
| `EscaladoSupervisor → ResueltoMerge` | Supervisor decide merge | — | Ejecutar merge atómico |
| `EscaladoSupervisor → ResueltoDesambiguacion` | Supervisor decide desambiguación | — | Ejecutar desambiguación, enviar feedback |
| `EscaladoSupervisor → EscaladoEthicsBoard` | Supervisor escala | — | Notificar Ethics Board |
| `EscaladoEthicsBoard → ResueltoMerge` | Ethics Board aprueba merge | `[aprobación]` | Ejecutar merge atómico |
| `EscaladoEthicsBoard → ResueltoDesambiguacion` | Ethics Board aprueba desambiguación | `[aprobación]` | Ejecutar desambiguación, enviar feedback |
| `EscaladoEthicsBoard → Cancelado` | Ethics Board rechaza | `[rechazo]` | Cancelar detección |
| `ResueltoMerge → [*]` | — | — | Estado final |
| `ResueltoDesambiguacion → [*]` | — | — | Estado final |
| `NoDuplicado → [*]` | — | — | Estado final |
| `Cancelado → [*]` | — | — | Estado final |

### 6.4. Invariantes de la Máquina del DeteccionDuplicado

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-DET-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `DeteccionDuplicado.esTransicionValida()` |
| **INV-DET-002** | Estados finales son terminales | No hay transiciones salientes de ResueltoMerge, ResueltoDesambiguacion, NoDuplicado, Cancelado | `estado in [ResueltoMerge, ResueltoDesambiguacion, NoDuplicado, Cancelado] → no tiene transiciones` |
| **INV-DET-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-DET-004** | Revisión humana obligatoria | Duplicados probables deben tener revisión humana | `estado in [ProbableDetectado, Asignado, EnRevision, EscaladoSupervisor, EscaladoEthicsBoard] → revisionManual != null` |
| **INV-DET-005** | Timeout máximo | Revisión no puede exceder 24h sin reasignación | `estado = EnRevision → (NOW - fechaAsignacion) <= 24h` |
| **INV-DET-006** | Máximo 3 reasignaciones | Tras 3 reasignaciones, escalar a supervisor | `reasignaciones <= 3` |
| **INV-DET-007** | KYC obligatorio para revisores | Todo revisor debe tener KYC validado | `revisionManual.revisor.kycValidado == true` |
| **INV-DET-008** | Justificación obligatoria | Toda decisión humana debe tener justificación | `revisionManual.justificacion.length >= 50` |
| **INV-DET-009** | Feedback preservado | Desambiguación debe enviar feedback al ML | `estado = ResueltoDesambiguacion → feedbackML != null` |
| **INV-DET-010** | Audit trail inmutable | Todas las transiciones deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |

---

## 7. Máquina de Estados del MLModel (Vista de Ciclo de Vida)

### 7.1. Diagrama de Estados del MLModel

```plantuml
@startuml UC05_MLModel_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del MLModel — Vista de Ciclo de Vida (疾風)

[*] --> Entrenando : "ML Engineer inicia\nentrenamiento"

Entrenando --> Validando : "entrenamiento completado\n/ validar métricas"

Validando --> PendienteAprobacionEthics : "métricas válidas\n/ solicitar aprobación"
Validando --> Entrenando : "métricas inválidas\n/ reentrenar"

PendienteAprobacionEthics --> Activo : "Ethics Board aprueba"
PendienteAprobacionEthics --> Entrenando : "Ethics Board rechaza\n/ reentrenar"

Activo --> Desactivado : "accuracy < 0.80\n/ desactivación automática"
Activo --> Obsoleto : "nueva versión disponible\n/ reemplazar"

Desactivado --> Fallback : "fallback activado\n/ usar reglas heurísticas"
Desactivado --> Entrenando : "ML Engineer reentrena"

Fallback --> Activo : "ML reactivado\n/ accuracy > 0.95"

Obsoleto --> [*] : "modelo archivado"

note right of Entrenando
  **Estado de Entrenamiento:**
  - Carga de dataset
  - Ajuste de hiperparámetros
  - Entrenamiento del modelo
  - Duración: horas a días
end note

note right of Validando
  **Estado de Validación:**
  - Testing en dataset de validación
  - Cálculo de métricas:
    - Accuracy > 0.95
    - Precision > 0.90
    - Recall > 0.90
    - F1-Score > 0.90
    - Fairness > 0.90
end note

note right of PendienteAprobacionEthics
  **Estado de Aprobación Ética:**
  - Ethics Board revisa modelo
  - Verifica fairness, transparencia
  - Aprueba o rechaza
  - Duración: días a semanas
end note

note right of Activo
  **Estado Activo:**
  - Modelo en producción
  - Inference en tiempo real
  - Monitoreo continuo de métricas
  - Feedback loop activo
end note

note right of Desactivado
  **Estado Desactivado:**
  - Modelo desactivado automáticamente
  - Accuracy < 0.80
  - Fallback a reglas heurísticas
  - Notificación a ML Engineer + Ethics Board
end note

note right of Fallback
  **Estado Fallback:**
  - Reglas heurísticas activas
  - Menor accuracy
  - Mayor latencia de revisión manual
  - ML Engineer trabajando en reentrenamiento
end note

note right of Obsoleto
  **Estado Obsoleto:**
  - Modelo reemplazado por nueva versión
  - Archivado para auditoría
  - No se usa para inference
end note

@enduml
```

### 7.2. Descripción de Estados del MLModel

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Entrenando** | Modelo en entrenamiento | ML Engineer inicia entrenamiento | Validando | Horas a días |
| **Validando** | Modelo en validación | Entrenamiento completado | PendienteAprobacionEthics, Entrenando | Minutos a horas |
| **PendienteAprobacionEthics** | Esperando aprobación del Ethics Board | Métricas válidas | Activo, Entrenando | Días a semanas |
| **Activo** | Modelo en producción | Ethics Board aprueba | Desactivado, Obsoleto | Semanas a meses |
| **Desactivado** | Modelo desactivado automáticamente | Accuracy < 0.80 | Fallback, Entrenando | Horas a días |
| **Fallback** | Reglas heurísticas activas | Desactivación automática | Activo | Días a semanas |
| **Obsoleto** | Modelo reemplazado | Nueva versión disponible | — (estado final) | Permanente |

### 7.3. Transiciones del MLModel

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Entrenando` | ML Engineer inicia entrenamiento | — | Cargar dataset, ajustar hiperparámetros |
| `Entrenando → Validando` | Entrenamiento completado | — | Calcular métricas en dataset de validación |
| `Validando → PendienteAprobacionEthics` | Métricas válidas | `[accuracy > 0.95 AND precision > 0.90 AND recall > 0.90 AND f1 > 0.90 AND fairness > 0.90]` | Solicitar aprobación al Ethics Board |
| `Validando → Entrenando` | Métricas inválidas | `[NOT (accuracy > 0.95 AND precision > 0.90 AND recall > 0.90 AND f1 > 0.90 AND fairness > 0.90)]` | Reentrenar con nuevos hiperparámetros |
| `PendienteAprobacionEthics → Activo` | Ethics Board aprueba | `[aprobación]` | Desplegar modelo en producción |
| `PendienteAprobacionEthics → Entrenando` | Ethics Board rechaza | `[rechazo]` | Reentrenar con feedback del Ethics Board |
| `Activo → Desactivado` | Accuracy cae por debajo de 0.80 | `[accuracy < 0.80]` | Desactivar modelo automáticamente |
| `Activo → Obsoleto` | Nueva versión disponible | `[nuevaVersión.desplegada]` | Archivar modelo actual |
| `Desactivado → Fallback` | Fallback activado | — | Activar reglas heurísticas |
| `Desactivado → Entrenando` | ML Engineer reentrena | `[reentrenamiento.iniciado]` | Iniciar nuevo entrenamiento |
| `Fallback → Activo` | ML reactivado | `[accuracy > 0.95]` | Reactivar modelo en producción |
| `Obsoleto → [*]` | — | — | Estado final |

### 7.4. Invariantes de la Máquina del MLModel

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-ML-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `MLModel.esTransicionValida()` |
| **INV-ML-002** | Accuracy mínimo para activación | Accuracy debe ser > 0.95 para activar modelo | `estado = Activo → accuracy > 0.95` |
| **INV-ML-003** | Fairness mínimo | Fairness debe ser > 0.90 | `estado = Activo → fairness > 0.90` |
| **INV-ML-004** | Ethics Board approval | Modelo activo debe tener aprobación del Ethics Board | `estado = Activo → ethicsBoardApproved == true` |
| **INV-ML-005** | Hash de integridad | Modelo debe tener hash de integridad verificado | `hashIntegridad.valida()` |
| **INV-ML-006** | Versionado semver | Versión debe cumplir semver | `version.matches(semverRegex)` |
| **INV-ML-007** | Fechas consistentes | `fechaEntrenamiento <= fechaActivacion <= fechaDesactivacion` | Validación de fechas |
| **INV-ML-008** | Fallback configurado | Si ML está desactivado, debe haber fallback | `estado in [Desactivado, Fallback] → fallbackReglas.configurado` |
| **INV-ML-009** | Circuit breaker configurado | ML Model debe tener circuit breaker | `circuitBreaker.configurado` |
| **INV-ML-010** | Métricas actualizadas | Métricas deben actualizarse continuamente | `fechaUltimaMedicion >= NOW - 1h` |

---

## 8. Descripción Detallada de Estados del Proceso

### 8.1. Estados del Proceso de Detección y Resolución

#### 8.1.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir trigger de detección |
| **Entry Action** | `inicializar contexto de detección` |
| **Do Activity** | `esperar trigger desde UC01/02/03/04 o Coordinador` |
| **Exit Action** | `validar permisos del actor` |
| **SLA** | — |
| **Timeout** | 30 minutos (session timeout) |
| **RFs Relacionados** | RF-001, RF-002 |
| **RNFs Relacionados** | RNF-029, RNF-030 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-001 | `trigger recibido` | `[token válido]` | `/ validar permisos` | ValidatingAuth |
| T-002 | `session timeout` | — | `/ limpiar contexto` | Failed |

---

#### 8.1.2. Estado: ValidatingAuth

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-002` |
| **Nombre** | ValidatingAuth |
| **Tipo** | Estado simple |
| **Descripción** | Validación de autenticación del actor con SHUGO |
| **Entry Action** | `validar token con SHUGO KAGI` |
| **Do Activity** | `introspect JWT` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-029 |
| **RNFs Relacionados** | RNF-037 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-003 | `token válido` | `[JWT válido AND no expirado]` | `/ validar permisos` | ValidatingPerms |
| T-004 | `token inválido` | `[JWT inválido OR expirado]` | `/ retornar 401` | Failed |

---

#### 8.1.3. Estado: ValidatingPerms

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-003` |
| **Nombre** | ValidatingPerms |
| **Tipo** | Estado simple |
| **Descripción** | Validación de permisos del actor con SHUGO |
| **Entry Action** | `validar permisos con SHUGO TORII` |
| **Do Activity** | `evaluar políticas OPA` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-038 |
| **RNFs Relacionados** | RNF-038 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-005 | `permisos OK` | `[actor tiene uma:duplicado:detect]` | `/ cargar ML Model` | LoadingMLModel |
| T-006 | `permisos insuficientes` | `[actor no tiene permisos]` | `/ retornar 403` | Failed |

---

#### 8.1.4. Estado: LoadingMLModel

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-004` |
| **Nombre** | LoadingMLModel |
| **Tipo** | Estado simple |
| **Descripción** | Carga del ML Model activo desde registry |
| **Entry Action** | `cargar ML Model activo` |
| **Do Activity** | `verificar hash de integridad` |
| **Do Activity** | `verificar circuit breaker` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-045 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-007 | `ML Model disponible` | `[ML Model activo AND hash válido AND circuit breaker cerrado]` | `/ extraer features` | ExtractingFeatures |
| T-008 | `ML Model no disponible` | `[ML Model inactivo OR circuit breaker abierto]` | `/ activar fallback` | FallbackHeuristico |
| T-009 | `ML Model corrupto` | `[hash inválido]` | `/ retornar 500` | Failed |

---

#### 8.1.5. Estado: FallbackHeuristico

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-005` |
| **Nombre** | FallbackHeuristico |
| **Tipo** | Estado simple |
| **Descripción** | Fallback a reglas heurísticas cuando ML Model no está disponible |
| **Entry Action** | `activar reglas heurísticas` |
| **Do Activity** | `aplicar exact match` |
| **Do Activity** | `aplicar substring match` |
| **Do Activity** | `aplicar Levenshtein distance` |
| **Exit Action** | `retornar score aproximado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-017 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-010 | `score aproximado calculado` | — | `/ clasificar duplicado` | ClassifyingDuplicate |

---

#### 8.1.6. Estado: ExtractingFeatures (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-006` |
| **Nombre** | ExtractingFeatures |
| **Tipo** | Estado compuesto |
| **Descripción** | Extracción de features del nuevo identificador para ML |
| **Entry Action** | `cargar features del nuevo identificador` |
| **Do Activity** | `extraer features de microchip` |
| **Do Activity** | `extraer features de UELN` |
| **Do Activity** | `extraer features de nombre` |
| **Do Activity** | `extraer features de foto` |
| **Do Activity** | `extraer features de características` |
| **Exit Action** | `retornar features` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-003 |
| **RNFs Relacionados** | RNF-004 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ExtrayendoMicrochip` | Extraer features de microchip | → `ExtrayendoUELN` |
| `ExtrayendoUELN` | Extraer features de UELN | → `ExtrayendoNombre` |
| `ExtrayendoNombre` | Extraer features de nombre | → `ExtrayendoFoto` |
| `ExtrayendoFoto` | Extraer features de foto | → `ExtrayendoCaracteristicas` |
| `ExtrayendoCaracteristicas` | Extraer features de características | → `SearchingSimilar` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-011 | `features extraídas` | `[features válidas]` | `/ buscar similares` | SearchingSimilar |
| T-012 | `extracción falla` | `[error en extracción]` | `/ retornar error` | Failed |

---

#### 8.1.7. Estado: SearchingSimilar

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-007` |
| **Nombre** | SearchingSimilar |
| **Tipo** | Estado simple |
| **Descripción** | Búsqueda de identificadores similares en la base de datos |
| **Entry Action** | `consultar BD` |
| **Do Activity** | `buscar por tipo y valor` |
| **Do Activity** | `aplicar índices B-Tree` |
| **Exit Action** | `retornar candidatos` |
| **SLA** | < 200ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-001 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `candidatos encontrados` | `[candidatos.length > 0]` | `/ calcular similitud` | CalculatingSimilarity |
| T-014 | `no hay candidatos` | `[candidatos.length == 0]` | `/ clasificar como NoDuplicado` | ClassifyingDuplicate |

---

#### 8.1.8. Estado: CalculatingSimilarity (Compuesto con Regiones Ortogonales)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-008` |
| **Nombre** | CalculatingSimilarity |
| **Tipo** | Estado compuesto con regiones ortogonales |
| **Descripción** | Cálculo de similitud entre identificadores usando ML Model |
| **Entry Action** | `iniciar cálculo de similitud` |
| **Do Activity** | `calcular similitud de microchip` |
| **Do Activity** | `calcular similitud de UELN` |
| **Do Activity** | `calcular similitud de nombre` |
| **Do Activity** | `calcular similitud de foto` |
| **Do Activity** | `calcular similitud de características` |
| **Exit Action** | `retornar scores` |
| **SLA** | < 300ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-004 |
| **RNFs Relacionados** | RNF-004 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Similitud Microchip** | Cálculo de similitud de microchips | < 300ms |
| **Similitud UELN** | Cálculo de similitud de UELN | < 300ms |
| **Similitud Nombre** | Cálculo de similitud de nombres | < 300ms |
| **Similitud Foto** | Cálculo de similitud de fotos | < 300ms |
| **Similitud Características** | Cálculo de similitud de características físicas | < 300ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-015 | `similitudes calculadas` | `[todas las regiones completadas]` | `/ consolidar scores` | ConsolidatingScores |

---

#### 8.1.9. Estado: ConsolidatingScores

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-009` |
| **Nombre** | ConsolidatingScores |
| **Tipo** | Estado simple |
| **Descripción** | Consolidación de scores de similitud en score final |
| **Entry Action** | `consolidar scores por tipo` |
| **Do Activity** | `aplicar ponderación` |
| **Exit Action** | `retornar score final` |
| **SLA** | < 50ms |
| **Timeout** | 100ms |
| **RFs Relacionados** | RF-003 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-016 | `score final calculado` | — | `/ clasificar duplicado` | ClassifyingDuplicate |

---

#### 8.1.10. Estado: ClassifyingDuplicate

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-010` |
| **Nombre** | ClassifyingDuplicate |
| **Tipo** | Estado simple |
| **Descripción** | Clasificación del duplicado según score y thresholds |
| **Entry Action** | `cargar thresholds configurados` |
| **Do Activity** | `comparar score con thresholds` |
| **Do Activity** | `clasificar tipo de detección` |
| **Exit Action** | `retornar clasificación` |
| **SLA** | < 10ms |
| **Timeout** | 50ms |
| **RFs Relacionados** | RF-001, RF-002 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-017 | `duplicado exacto` | `[score > 0.95]` | `/ bloquear vinculación` | BlockingLink |
| T-018 | `duplicado probable` | `[0.80 <= score <= 0.95]` | `/ flaggear para revisión` | FlaggingForReview |
| T-019 | `no es duplicado` | `[score < 0.80]` | `/ continuar con flujo normal` | ContinuingNormal |

---

#### 8.1.11. Estado: BlockingLink

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-011` |
| **Nombre** | BlockingLink |
| **Tipo** | Estado simple |
| **Descripción** | Bloqueo automático de vinculación por duplicado exacto |
| **Entry Action** | `bloquear vinculación` |
| **Do Activity** | `crear registro en detecciones_duplicados` |
| **Do Activity** | `crear entrada en audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-005 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-020 | `bloqueo completado` | `[registro creado AND audit entry creada]` | `/ emitir eventos` | EmittingEvents |
| T-021 | `bloqueo falla` | `[error en BD]` | `/ retornar error` | Failed |

---

#### 8.1.12. Estado: FlaggingForReview

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-012` |
| **Nombre** | FlaggingForReview |
| **Tipo** | Estado simple |
| **Descripción** | Flaggear duplicado probable para revisión manual |
| **Entry Action** | `permitir vinculación con flag` |
| **Do Activity** | `crear registro en detecciones_duplicados` |
| **Do Activity** | `crear entrada en cola de revisión` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-006 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-022 | `flag creado` | `[registro creado AND entrada en cola creada]` | `/ asignar revisor` | AssigningReviewer |

---

#### 8.1.13. Estado: AssigningReviewer

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-013` |
| **Nombre** | AssigningReviewer |
| **Tipo** | Estado simple |
| **Descripción** | Asignación automática de revisor para duplicado probable |
| **Entry Action** | `buscar revisor disponible` |
| **Do Activity** | `validar KYC del revisor` |
| **Do Activity** | `aplicar estrategia round-robin` |
| **Exit Action** | `retornar revisor asignado` |
| **SLA** | < 200ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-020 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-023 | `revisor asignado` | `[revisor disponible AND KYC validado]` | `/ iniciar revisión` | Reviewing |
| T-024 | `no hay revisores disponibles` | `[revisores.length == 0]` | `/ escalar a supervisor` | EscalatingSupervisor |

---

#### 8.1.14. Estado: Reviewing (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-014` |
| **Nombre** | Reviewing |
| **Tipo** | Estado compuesto |
| **Descripción** | Revisión manual del duplicado probable por revisor humano |
| **Entry Action** | `revisor abre caso` |
| **Do Activity** | `analizar score de similitud` |
| **Do Activity** | `comparar features lado a lado` |
| **Do Activity** | `decidir acción` |
| **Exit Action** | `retornar decisión` |
| **SLA** | < 120min (2h) |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-024, RF-025, RF-026 |
| **RNFs Relacionados** | RNF-057, RNF-058, RNF-059 |
| **Regulatory** | GDPR Art. 22 (supervisión humana obligatoria) |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `AnalizarScore` | Revisor analiza score de similitud | → `CompararFeatures` |
| `CompararFeatures` | Revisor compara features lado a lado | → `DecidirAccion` |
| `DecidirAccion` | Revisor decide: merge, desambiguación o escalado | → `Merging` o `Disambiguating` o `EscalatingSupervisor` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-025 | `decisión = merge` | `[revisor.decision == EsDuplicado]` | `/ ejecutar merge` | Merging |
| T-026 | `decisión = desambiguación` | `[revisor.decision == NoEsDuplicado]` | `/ ejecutar desambiguación` | Disambiguating |
| T-027 | `decisión = escalado` | `[revisor.decision == RequiereEscalado]` | `/ escalar a supervisor` | EscalatingSupervisor |
| T-028 | `timeout` | `[tiempo > 24h]` | `/ reasignar` | Timeout |

---

#### 8.1.15. Estado: Merging (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-015` |
| **Nombre** | Merging |
| **Tipo** | Estado compuesto |
| **Descripción** | Ejecución de merge atómico de identidades |
| **Entry Action** | `validar merge posible` |
| **Do Activity** | `ejecutar merge atómico` |
| **Do Activity** | `preservar historial` |
| **Do Activity** | `mantener DID definitivo` |
| **Do Activity** | `actualizar referencias` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-027, RF-028, RF-029, RF-030, RF-031 |
| **RNFs Relacionados** | RNF-008 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ValidandoMerge` | Validar que merge es posible | → `EjecutandoMerge` |
| `EjecutandoMerge` | Ejecutar merge atómico | → `PreservandoHistorial` |
| `PreservandoHistorial` | Preservar historial completo | → `ManteniendoDID` |
| `ManteniendoDID` | Mantener DID definitivo del primario | → `ActualizandoReferencias` |
| `ActualizandoReferencias` | Actualizar referencias en todos los UCs | → `EmittingEvents` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-029 | `merge exitoso` | `[BD commit OK]` | `/ emitir eventos` | EmittingEvents |
| T-030 | `merge falla` | `[BD error]` | `/ rollback + retornar error` | Failed |

---

#### 8.1.16. Estado: Disambiguating (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-016` |
| **Nombre** | Disambiguating |
| **Tipo** | Estado compuesto |
| **Descripción** | Ejecución de desambiguación con feedback al ML Model |
| **Entry Action** | `validar desambiguación` |
| **Do Activity** | `registrar justificación` |
| **Do Activity** | `enviar feedback al ML Model` |
| **Do Activity** | `actualizar dataset de entrenamiento` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 1000ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-033, RF-034, RF-035 |
| **RNFs Relacionados** | RNF-008, RNF-027 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ValidandoDesambiguacion` | Validar desambiguación | → `RegistrandoJustificacion` |
| `RegistrandoJustificacion` | Registrar justificación del revisor | → `EnviandoFeedback` |
| `EnviandoFeedback` | Enviar feedback al ML Model | → `ActualizandoDataset` |
| `ActualizandoDataset` | Actualizar dataset de entrenamiento | → `EmittingEvents` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-031 | `desambiguación exitosa` | `[feedback enviado AND dataset actualizado]` | `/ emitir eventos` | EmittingEvents |
| T-032 | `desambiguación falla` | `[error en feedback]` | `/ retornar error` | Failed |

---

#### 8.1.17. Estado: EscalatingSupervisor

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-017` |
| **Nombre** | EscalatingSupervisor |
| **Tipo** | Estado simple |
| **Descripción** | Escalado a supervisor para casos complejos |
| **Entry Action** | `escalar a supervisor` |
| **Do Activity** | `notificar supervisor` |
| **Do Activity** | `esperar decisión` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 24h |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-023 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-033 | `supervisor decide merge` | `[supervisor.decision == Merge]` | `/ ejecutar merge` | Merging |
| T-034 | `supervisor decide desambiguación` | `[supervisor.decision == Desambiguacion]` | `/ ejecutar desambiguación` | Disambiguating |
| T-035 | `supervisor escala a Ethics Board` | `[supervisor.decision == EscalarEthics]` | `/ escalar a Ethics Board` | EscalatingEthicsBoard |
| T-036 | `timeout` | `[tiempo > 72h]` | `/ retornar error` | Failed |

---

#### 8.1.18. Estado: EscalatingEthicsBoard

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-018` |
| **Nombre** | EscalatingEthicsBoard |
| **Tipo** | Estado simple |
| **Descripción** | Escalado a Ethics Board para casos éticos complejos |
| **Entry Action** | `escalar a Ethics Board` |
| **Do Activity** | `notificar Ethics Board` |
| **Do Activity** | `esperar aprobación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 7 días |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-047, RNF-048, RNF-049, RNF-050 |
| **Regulatory** | IEEE 7010, NIST AI RMF |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-037 | `Ethics Board aprueba merge` | `[ethics.aprobacion == Merge]` | `/ ejecutar merge` | Merging |
| T-038 | `Ethics Board aprueba desambiguación` | `[ethics.aprobacion == Desambiguacion]` | `/ ejecutar desambiguación` | Disambiguating |
| T-039 | `Ethics Board rechaza` | `[ethics.aprobacion == Rechazo]` | `/ retornar error` | Failed |
| T-040 | `timeout` | `[tiempo > 30 días]` | `/ retornar error` | Failed |

---

#### 8.1.19. Estado: Timeout

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-019` |
| **Nombre** | Timeout |
| **Tipo** | Estado simple |
| **Descripción** | Timeout de revisión manual (24h) |
| **Entry Action** | `timeout de revisión` |
| **Do Activity** | `reasignar a otro revisor` |
| **Do Activity** | `notificar nuevo revisor` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-021, RF-022 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-041 | `reasignación exitosa` | `[reasignaciones < 3]` | `/ reasignar` | AssigningReviewer |
| T-042 | `reasignación falla` | `[reasignaciones >= 3]` | `/ escalar a supervisor` | EscalatingSupervisor |

---

#### 8.1.20. Estado: ContinuingNormal

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-020` |
| **Nombre** | ContinuingNormal |
| **Tipo** | Estado simple |
| **Descripción** | Continuación del flujo normal cuando no hay duplicado |
| **Entry Action** | `continuar con flujo normal` |
| **Do Activity** | `permitir vinculación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-005 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-043 | `vinculación permitida` | — | `/ emitir eventos` | EmittingEvents |

---

#### 8.1.21. Estado: EmittingEvents

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-021` |
| **Nombre** | EmittingEvents |
| **Tipo** | Estado simple |
| **Descripción** | Emisión de eventos de dominio en Kafka |
| **Entry Action** | `crear CloudEvents` |
| **Do Activity** | `publicar DuplicadoDetectado/DuplicadoProbableDetectado/DuplicadoResuelto/IdentidadesFusionadas/DesambiguacionCompletada` |
| **Exit Action** | `confirmar publicación` |
| **SLA** | < 20ms (asíncrono) |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-043 a RF-047 |
| **RNFs Relacionados** | RNF-051 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-044 | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | Sealing |
| T-045 | `Kafka falla` | `[timeout OR error]` | `/ bufferizar localmente` | EventPending |

---

#### 8.1.22. Estado: Sealing

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-022` |
| **Nombre** | Sealing |
| **Tipo** | Estado simple |
| **Descripción** | Sellado criptográfico de eventos con PQC + LTV en KIZUSHI |
| **Entry Action** | `calcular hash SHA-512 del evento` |
| **Do Activity** | `firmar con Ed25519` |
| **Do Activity** | `firmar con ML-DSA-65` |
| **Do Activity** | `obtener timestamp RFC 3161 de TSA` |
| **Do Activity** | `crear LTV Archive RFC 3126` |
| **Do Activity** | `almacenar en S3 WORM` |
| **Exit Action** | `retornar ltv_archive_ref` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-042 |
| **RNFs Relacionados** | RNF-081, RNF-082 |
| **Regulatory** | RFC 3126, RFC 3161 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-046 | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | Notifying |
| T-047 | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

#### 8.1.23. Estado: Notifying (Compuesto con Regiones Ortogonales)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-023` |
| **Nombre** | Notifying |
| **Tipo** | Estado compuesto con regiones ortogonales |
| **Descripción** | Notificación a stakeholders (coordinadores, revisores, ML Engineer, Ethics Board) |
| **Entry Action** | `preparar notificaciones` |
| **Do Activity** | `notificar al coordinador del equino existente` |
| **Do Activity** | `notificar al coordinador del equino nuevo` |
| **Do Activity** | `notificar al revisor asignado` |
| **Do Activity** | `notificar al ML Engineer` |
| **Do Activity** | `notificar al Ethics Board` |
| **Exit Action** | `confirmar notificaciones` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-054 a RF-059 |
| **RNFs Relacionados** | RNF-019 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificar Coordinador Equino Existente** | Notificación al coordinador del equino existente | < 500ms | 2000ms |
| **Notificar Coordinador Equino Nuevo** | Notificación al coordinador del equino nuevo | < 500ms | 2000ms |
| **Notificar Revisor** | Notificación al revisor asignado | < 500ms | 2000ms |
| **Notificar ML Engineer** | Notificación al ML Engineer | < 500ms | 2000ms |
| **Notificar Ethics Board** | Notificación al Ethics Board | < 500ms | 2000ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-048 | `notificaciones enviadas` | `[todas confirmadas]` | `/ ajustar thresholds` | AdjustingThresholds |
| T-049 | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | Completed |

---

#### 8.1.24. Estado: AdjustingThresholds

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-024` |
| **Nombre** | AdjustingThresholds |
| **Tipo** | Estado simple |
| **Descripción** | Ajuste automático de thresholds según métricas de accuracy |
| **Entry Action** | `monitorear métricas de accuracy` |
| **Do Activity** | `calcular nuevos thresholds` |
| **Do Activity** | `aplicar ajustes` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-010, RF-014 |
| **RNFs Relacionados** | RNF-024 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-050 | `thresholds ajustados` | `[accuracy >= 0.80]` | `/ retornar resultado` | Completed |
| T-051 | `accuracy crítico` | `[accuracy < 0.80]` | `/ desactivar ML` | DeactivatingML |

---

#### 8.1.25. Estado: DeactivatingML

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-025` |
| **Nombre** | DeactivatingML |
| **Tipo** | Estado simple |
| **Descripción** | Desactivación automática del ML Model por accuracy crítico |
| **Entry Action** | `desactivar ML Model` |
| **Do Activity** | `notificar ML Engineer` |
| **Do Activity** | `notificar Ethics Board` |
| **Do Activity** | `activar fallback permanente` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-021 |
| **RNFs Relacionados** | RNF-021 |
| **Regulatory** | IEEE 7010, NIST AI RMF |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-052 | `ML desactivado` | — | `/ retornar resultado` | Completed |

---

#### 8.1.26. Estados de Fallo

##### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-026` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Proceso de detección/resolución fallido con error específico |
| **Entry Action** | `loguear error en KIZUSHI` |
| **Do Activity** | `retornar código HTTP apropiado` |
| **Exit Action** | `limpiar contexto` |

##### EventPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-027` |
| **Nombre** | EventPending |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando sellado |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con exponential backoff (3 intentos)` |
| **Exit Action** | `alertar a SRE si falla` |

##### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC05-028` |
| **Nombre** | DLQ |
| **Tipo** | Estado final de fallo crítico |
| **Descripción** | Evento en Dead Letter Queue tras 3 retries fallidos |
| **Entry Action** | `enviar a DLQ` |
| **Do Activity** | `alertar a SRE team (PagerDuty)` |
| **Exit Action** | `esperar intervención manual` |

---

## 9. Descripción Detallada de Estados de Detección

### 9.1. Estado: Pendiente

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-001` |
| **Nombre** | Pendiente |
| **Tipo** | Estado inicial |
| **Descripción** | Detección creada, score no calculado |
| **Entry Action** | `crear registro en detecciones_duplicados` |
| **Do Activity** | `esperar ML inference` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 1000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-001, RF-002 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-053 | `score > 0.95` | `[score > 0.95]` | `/ bloquear vinculación` | ExactoDetectado |
| T-054 | `score 0.80-0.95` | `[0.80 <= score <= 0.95]` | `/ flaggear para revisión` | ProbableDetectado |
| T-055 | `score < 0.80` | `[score < 0.80]` | `/ permitir vinculación` | NoDuplicado |

---

### 9.2. Estado: ExactoDetectado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-002` |
| **Nombre** | ExactoDetectado |
| **Tipo** | Estado simple |
| **Descripción** | Duplicado exacto detectado (score > 0.95) |
| **Entry Action** | `bloquear vinculación` |
| **Do Activity** | `crear audit entry` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001, RF-005 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-056 | `bloqueo completado` | — | `/ notificar coordinadores` | Cancelado |

---

### 9.3. Estado: ProbableDetectado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-003` |
| **Nombre** | ProbableDetectado |
| **Tipo** | Estado simple |
| **Descripción** | Duplicado probable detectado (score 0.80-0.95) |
| **Entry Action** | `permitir vinculación con flag` |
| **Do Activity** | `crear entrada en cola de revisión` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-002, RF-006 |
| **RNFs Relacionados** | RNF-001 |
| **Regulatory** | GDPR Art. 22 (supervisión humana obligatoria) |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-057 | `revisor asignado` | — | `/ notificar revisor` | Asignado |

---

### 9.4. Estado: NoDuplicado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-004` |
| **Nombre** | NoDuplicado |
| **Tipo** | Estado final |
| **Descripción** | No es duplicado (score < 0.80) |
| **Entry Action** | `permitir vinculación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-005 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-058 | `vinculación permitida` | — | `/ retornar 201` | [*] |

---

### 9.5. Estado: Asignado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-005` |
| **Nombre** | Asignado |
| **Tipo** | Estado simple |
| **Descripción** | Revisor asignado, esperando revisión |
| **Entry Action** | `asignar revisor` |
| **Do Activity** | `validar KYC del revisor` |
| **Do Activity** | `notificar revisor` |
| **Do Activity** | `iniciar timer de timeout (24h)` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 200ms |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-020 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-059 | `revisor abre caso` | — | `/ iniciar revisión` | EnRevision |
| T-060 | `timeout 24h` | `[tiempo > 24h]` | `/ reasignar` | Timeout |

---

### 9.6. Estado: EnRevision

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-006` |
| **Nombre** | EnRevision |
| **Tipo** | Estado simple |
| **Descripción** | Revisor analizando el caso |
| **Entry Action** | `revisor abre caso` |
| **Do Activity** | `analizar score de similitud` |
| **Do Activity** | `comparar features lado a lado` |
| **Do Activity** | `decidir acción` |
| **Exit Action** | `retornar decisión` |
| **SLA** | < 120min (2h) |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-024, RF-025, RF-026 |
| **RNFs Relacionados** | RNF-057, RNF-058, RNF-059 |
| **Regulatory** | GDPR Art. 22 (supervisión humana obligatoria) |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-061 | `decisión = merge` | `[revisor.decision == EsDuplicado]` | `/ ejecutar merge` | ResueltoMerge |
| T-062 | `decisión = desambiguación` | `[revisor.decision == NoEsDuplicado]` | `/ ejecutar desambiguación` | ResueltoDesambiguacion |
| T-063 | `decisión = escalado` | `[revisor.decision == RequiereEscalado]` | `/ escalar a supervisor` | EscaladoSupervisor |
| T-064 | `timeout 24h` | `[tiempo > 24h]` | `/ reasignar` | Timeout |

---

### 9.7. Estado: Timeout

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-007` |
| **Nombre** | Timeout |
| **Tipo** | Estado simple |
| **Descripción** | Timeout de revisión (24h) |
| **Entry Action** | `timeout de revisión` |
| **Do Activity** | `reasignar a otro revisor` |
| **Do Activity** | `notificar nuevo revisor` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-021, RF-022 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-065 | `reasignación exitosa` | `[reasignaciones < 3]` | `/ reasignar` | Reasignado |
| T-066 | `reasignación falla` | `[reasignaciones >= 3]` | `/ escalar a supervisor` | EscaladoSupervisor |

---

### 9.8. Estado: Reasignado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-008` |
| **Nombre** | Reasignado |
| **Tipo** | Estado simple |
| **Descripción** | Duplicado reasignado a otro revisor |
| **Entry Action** | `reasignar duplicado` |
| **Do Activity** | `notificar nuevo revisor` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-022 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-067 | `nuevo revisor asignado` | — | `/ notificar revisor` | Asignado |
| T-068 | `3 reasignaciones fallan` | `[reasignaciones >= 3]` | `/ escalar a supervisor` | EscaladoSupervisor |

---

### 9.9. Estado: EscaladoSupervisor

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-009` |
| **Nombre** | EscaladoSupervisor |
| **Tipo** | Estado simple |
| **Descripción** | Escalado a supervisor para casos complejos |
| **Entry Action** | `escalar a supervisor` |
| **Do Activity** | `notificar supervisor` |
| **Do Activity** | `esperar decisión` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 24h |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-023 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-069 | `supervisor decide merge` | `[supervisor.decision == Merge]` | `/ ejecutar merge` | ResueltoMerge |
| T-070 | `supervisor decide desambiguación` | `[supervisor.decision == Desambiguacion]` | `/ ejecutar desambiguación` | ResueltoDesambiguacion |
| T-071 | `supervisor escala a Ethics Board` | `[supervisor.decision == EscalarEthics]` | `/ escalar a Ethics Board` | EscaladoEthicsBoard |
| T-072 | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | Failed |

---

### 9.10. Estado: EscaladoEthicsBoard

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-010` |
| **Nombre** | EscaladoEthicsBoard |
| **Tipo** | Estado simple |
| **Descripción** | Escalado a Ethics Board para casos éticos complejos |
| **Entry Action** | `escalar a Ethics Board` |
| **Do Activity** | `notificar Ethics Board` |
| **Do Activity** | `esperar aprobación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 7 días |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-047, RNF-048, RNF-049, RNF-050 |
| **Regulatory** | IEEE 7010, NIST AI RMF |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-073 | `Ethics Board aprueba merge` | `[ethics.aprobacion == Merge]` | `/ ejecutar merge` | ResueltoMerge |
| T-074 | `Ethics Board aprueba desambiguación` | `[ethics.aprobacion == Desambiguacion]` | `/ ejecutar desambiguación` | ResueltoDesambiguacion |
| T-075 | `Ethics Board rechaza` | `[ethics.aprobacion == Rechazo]` | `/ cancelar detección` | Cancelado |
| T-076 | `timeout 30 días` | `[tiempo > 30 días]` | `/ retornar error` | Failed |

---

### 9.11. Estado: ResueltoMerge

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-011` |
| **Nombre** | ResueltoMerge |
| **Tipo** | Estado final |
| **Descripción** | Merge completado exitosamente |
| **Entry Action** | `ejecutar merge atómico` |
| **Do Activity** | `preservar historial` |
| **Do Activity** | `mantener DID definitivo` |
| **Do Activity** | `actualizar referencias` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-027, RF-028, RF-029, RF-030, RF-031 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-077 | `merge completado` | — | `/ emitir eventos` | [*] |

---

### 9.12. Estado: ResueltoDesambiguacion

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-012` |
| **Nombre** | ResueltoDesambiguacion |
| **Tipo** | Estado final |
| **Descripción** | Desambiguación completada exitosamente |
| **Entry Action** | `ejecutar desambiguación` |
| **Do Activity** | `registrar justificación` |
| **Do Activity** | `enviar feedback al ML Model` |
| **Do Activity** | `actualizar dataset de entrenamiento` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 1000ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-033, RF-034, RF-035 |
| **RNFs Relacionados** | RNF-008, RNF-027 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-078 | `desambiguación completada` | — | `/ emitir eventos` | [*] |

---

### 9.13. Estado: Cancelado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DET-013` |
| **Nombre** | Cancelado |
| **Tipo** | Estado final |
| **Descripción** | Detección cancelada (bloqueo automático o rechazo de Ethics Board) |
| **Entry Action** | `cancelar detección` |
| **Do Activity** | `registrar cancelación en audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-005 |
| **RNFs Relacionados** | RNF-041 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-079 | `cancelación completada` | — | `/ retornar resultado` | [*] |

---

## 10. Descripción Detallada de Estados de ML Model

### 10.1. Estado: Entrenando

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ML-001` |
| **Nombre** | Entrenando |
| **Tipo** | Estado inicial |
| **Descripción** | Modelo en entrenamiento |
| **Entry Action** | `cargar dataset` |
| **Do Activity** | `ajustar hiperparámetros` |
| **Do Activity** | `entrenar modelo` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 24h |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-027 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-080 | `entrenamiento completado` | — | `/ validar métricas` | Validando |

---

### 10.2. Estado: Validando

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ML-002` |
| **Nombre** | Validando |
| **Tipo** | Estado simple |
| **Descripción** | Modelo en validación |
| **Entry Action** | `cargar dataset de validación` |
| **Do Activity** | `calcular métricas: accuracy, precision, recall, F1-score, fairness` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 1h |
| **Timeout** | 2h |
| **RFs Relacionados** | RF-018 |
| **RNFs Relacionados** | RNF-021 a RNF-026 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-081 | `métricas válidas` | `[accuracy > 0.95 AND precision > 0.90 AND recall > 0.90 AND f1 > 0.90 AND fairness > 0.90]` | `/ solicitar aprobación Ethics Board` | PendienteAprobacionEthics |
| T-082 | `métricas inválidas` | `[NOT (accuracy > 0.95 AND precision > 0.90 AND recall > 0.90 AND f1 > 0.90 AND fairness > 0.90)]` | `/ reentrenar` | Entrenando |

---

### 10.3. Estado: PendienteAprobacionEthics

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ML-003` |
| **Nombre** | PendienteAprobacionEthics |
| **Tipo** | Estado simple |
| **Descripción** | Esperando aprobación del Ethics Board |
| **Entry Action** | `solicitar aprobación al Ethics Board` |
| **Do Activity** | `Ethics Board revisa modelo` |
| **Do Activity** | `verifica fairness, transparencia` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 7 días |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-047 a RNF-056 |
| **Regulatory** | IEEE 7010, NIST AI RMF |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-083 | `Ethics Board aprueba` | `[aprobación]` | `/ desplegar modelo` | Activo |
| T-084 | `Ethics Board rechaza` | `[rechazo]` | `/ reentrenar` | Entrenando |

---

### 10.4. Estado: Activo

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ML-004` |
| **Nombre** | Activo |
| **Tipo** | Estado simple |
| **Descripción** | Modelo en producción |
| **Entry Action** | `desplegar modelo en producción` |
| **Do Activity** | `inference en tiempo real` |
| **Do Activity** | `monitoreo continuo de métricas` |
| **Do Activity** | `feedback loop activo` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 300ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-003, RF-004 |
| **RNFs Relacionados** | RNF-004, RNF-005 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-085 | `accuracy cae < 0.80` | `[accuracy < 0.80]` | `/ desactivar modelo` | Desactivado |
| T-086 | `nueva versión disponible` | `[nuevaVersión.desplegada]` | `/ archivar modelo` | Obsoleto |

---

### 10.5. Estado: Desactivado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ML-005` |
| **Nombre** | Desactivado |
| **Tipo** | Estado simple |
| **Descripción** | Modelo desactivado automáticamente |
| **Entry Action** | `desactivar modelo` |
| **Do Activity** | `notificar ML Engineer` |
| **Do Activity** | `notificar Ethics Board` |
| **Do Activity** | `activar fallback permanente` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-021 |
| **RNFs Relacionados** | RNF-021 |
| **Regulatory** | IEEE 7010, NIST AI RMF |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-087 | `fallback activado` | — | `/ usar reglas heurísticas` | Fallback |
| T-088 | `ML Engineer reentrena` | `[reentrenamiento.iniciado]` | `/ iniciar nuevo entrenamiento` | Entrenando |

---

### 10.6. Estado: Fallback

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ML-006` |
| **Nombre** | Fallback |
| **Tipo** | Estado simple |
| **Descripción** | Reglas heurísticas activas |
| **Entry Action** | `activar reglas heurísticas` |
| **Do Activity** | `aplicar exact match` |
| **Do Activity** | `aplicar substring match` |
| **Do Activity** | `aplicar Levenshtein distance` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-017 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-089 | `ML reactivado` | `[accuracy > 0.95]` | `/ reactivar modelo` | Activo |

---

### 10.7. Estado: Obsoleto

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ML-007` |
| **Nombre** | Obsoleto |
| **Tipo** | Estado final |
| **Descripción** | Modelo reemplazado por nueva versión |
| **Entry Action** | `archivar modelo` |
| **Do Activity** | `preservar para auditoría` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-045 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-090 | `modelo archivado` | — | `/ retornar resultado` | [*] |

---

## 11. Descripción Detallada de Transiciones

### 11.1. Tabla Completa de Transiciones del Proceso

| ID | Nombre | Estado Origen | Estado Destino | Evento Trigger | Guarda | Efecto | RFs | RNFs |
|----|--------|---------------|----------------|----------------|--------|--------|-----|------|
| **T-001** | iniciarDeteccion | Idle | ValidatingAuth | `trigger recibido` | `[token válido]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | tokenValido | ValidatingAuth | ValidatingPerms | `token válido` | `[JWT válido AND no expirado]` | `/ validar permisos` | RF-029 | RNF-037 |
| **T-004** | tokenInvalido | ValidatingAuth | Failed | `token inválido` | `[JWT inválido OR expirado]` | `/ retornar 401` | RF-066 | RNF-037 |
| **T-005** | permisosOK | ValidatingPerms | LoadingMLModel | `permisos OK` | `[actor tiene uma:duplicado:detect]` | `/ cargar ML Model` | RF-038 | RNF-038 |
| **T-006** | permisosInsuficientes | ValidatingPerms | Failed | `permisos insuficientes` | `[actor no tiene permisos]` | `/ retornar 403` | RF-066 | RNF-038 |
| **T-007** | mlModelDisponible | LoadingMLModel | ExtractingFeatures | `ML Model disponible` | `[ML Model activo AND hash válido AND circuit breaker cerrado]` | `/ extraer features` | RF-016 | RNF-045 |
| **T-008** | mlModelNoDisponible | LoadingMLModel | FallbackHeuristico | `ML Model no disponible` | `[ML Model inactivo OR circuit breaker abierto]` | `/ activar fallback` | RF-017 | RNF-017 |
| **T-009** | mlModelCorrupto | LoadingMLModel | Failed | `ML Model corrupto` | `[hash inválido]` | `/ retornar 500` | RF-016 | RNF-045 |
| **T-010** | scoreAproximado | FallbackHeuristico | ClassifyingDuplicate | `score aproximado calculado` | — | `/ clasificar duplicado` | RF-017 | RNF-017 |
| **T-011** | featuresExtraidas | ExtractingFeatures | SearchingSimilar | `features extraídas` | `[features válidas]` | `/ buscar similares` | RF-003 | RNF-004 |
| **T-012** | extraccionFalla | ExtractingFeatures | Failed | `extracción falla` | `[error en extracción]` | `/ retornar error` | RF-003 | RNF-004 |
| **T-013** | candidatosEncontrados | SearchingSimilar | CalculatingSimilarity | `candidatos encontrados` | `[candidatos.length > 0]` | `/ calcular similitud` | RF-001 | RNF-001 |
| **T-014** | noHayCandidatos | SearchingSimilar | ClassifyingDuplicate | `no hay candidatos` | `[candidatos.length == 0]` | `/ clasificar como NoDuplicado` | RF-001 | RNF-001 |
| **T-015** | similitudesCalculadas | CalculatingSimilarity | ConsolidatingScores | `similitudes calculadas` | `[todas las regiones completadas]` | `/ consolidar scores` | RF-004 | RNF-004 |
| **T-016** | scoreFinalCalculado | ConsolidatingScores | ClassifyingDuplicate | `score final calculado` | — | `/ clasificar duplicado` | RF-003 | RNF-001 |
| **T-017** | duplicadoExacto | ClassifyingDuplicate | BlockingLink | `duplicado exacto` | `[score > 0.95]` | `/ bloquear vinculación` | RF-001, RF-005 | RNF-001 |
| **T-018** | duplicadoProbable | ClassifyingDuplicate | FlaggingForReview | `duplicado probable` | `[0.80 <= score <= 0.95]` | `/ flaggear para revisión` | RF-002, RF-006 | RNF-001 |
| **T-019** | noEsDuplicado | ClassifyingDuplicate | ContinuingNormal | `no es duplicado` | `[score < 0.80]` | `/ continuar con flujo normal` | RF-005 | RNF-001 |
| **T-020** | bloqueoCompletado | BlockingLink | EmittingEvents | `bloqueo completado` | `[registro creado AND audit entry creada]` | `/ emitir eventos` | RF-005 | RNF-001 |
| **T-021** | bloqueoFalla | BlockingLink | Failed | `bloqueo falla` | `[error en BD]` | `/ retornar error` | RF-005 | RNF-001 |
| **T-022** | flagCreado | FlaggingForReview | AssigningReviewer | `flag creado` | `[registro creado AND entrada en cola creada]` | `/ asignar revisor` | RF-006 | RNF-001 |
| **T-023** | revisorAsignado | AssigningReviewer | Reviewing | `revisor asignado` | `[revisor disponible AND KYC validado]` | `/ iniciar revisión` | RF-020 | RNF-001 |
| **T-024** | noHayRevisores | AssigningReviewer | EscalatingSupervisor | `no hay revisores disponibles` | `[revisores.length == 0]` | `/ escalar a supervisor` | RF-020 | RNF-001 |
| **T-025** | decisionMerge | Reviewing | Merging | `decisión = merge` | `[revisor.decision == EsDuplicado]` | `/ ejecutar merge` | RF-024, RF-027 | RNF-057 |
| **T-026** | decisionDesambiguacion | Reviewing | Disambiguating | `decisión = desambiguación` | `[revisor.decision == NoEsDuplicado]` | `/ ejecutar desambiguación` | RF-024, RF-033 | RNF-057 |
| **T-027** | decisionEscalado | Reviewing | EscalatingSupervisor | `decisión = escalado` | `[revisor.decision == RequiereEscalado]` | `/ escalar a supervisor` | RF-023, RF-024 | RNF-057 |
| **T-028** | timeoutRevision | Reviewing | Timeout | `timeout 24h` | `[tiempo > 24h]` | `/ reasignar` | RF-021 | RNF-019 |
| **T-029** | mergeExitoso | Merging | EmittingEvents | `merge exitoso` | `[BD commit OK]` | `/ emitir eventos` | RF-027 a RF-031 | RNF-008 |
| **T-030** | mergeFalla | Merging | Failed | `merge falla` | `[BD error]` | `/ rollback + retornar error` | RF-027 a RF-031 | RNF-008 |
| **T-031** | desambiguacionExitosa | Disambiguating | EmittingEvents | `desambiguación exitosa` | `[feedback enviado AND dataset actualizado]` | `/ emitir eventos` | RF-033 a RF-035 | RNF-008, RNF-027 |
| **T-032** | desambiguacionFalla | Disambiguating | Failed | `desambiguación falla` | `[error en feedback]` | `/ retornar error` | RF-033 a RF-035 | RNF-008, RNF-027 |
| **T-033** | supervisorDecideMerge | EscalatingSupervisor | Merging | `supervisor decide merge` | `[supervisor.decision == Merge]` | `/ ejecutar merge` | RF-023 | RNF-019 |
| **T-034** | supervisorDecideDesambiguacion | EscalatingSupervisor | Disambiguating | `supervisor decide desambiguación` | `[supervisor.decision == Desambiguacion]` | `/ ejecutar desambiguación` | RF-023 | RNF-019 |
| **T-035** | supervisorEscalaEthics | EscalatingSupervisor | EscalatingEthicsBoard | `supervisor escala a Ethics Board` | `[supervisor.decision == EscalarEthics]` | `/ escalar a Ethics Board` | RF-023 | RNF-019 |
| **T-036** | timeoutSupervisor | EscalatingSupervisor | Failed | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | RF-023 | RNF-019 |
| **T-037** | ethicsApruebaMerge | EscalatingEthicsBoard | Merging | `Ethics Board aprueba merge` | `[ethics.aprobacion == Merge]` | `/ ejecutar merge` | RF-016 | RNF-047 a RNF-050 |
| **T-038** | ethicsApruebaDesambiguacion | EscalatingEthicsBoard | Disambiguating | `Ethics Board aprueba desambiguación` | `[ethics.aprobacion == Desambiguacion]` | `/ ejecutar desambiguación` | RF-016 | RNF-047 a RNF-050 |
| **T-039** | ethicsRechaza | EscalatingEthicsBoard | Failed | `Ethics Board rechaza` | `[ethics.aprobacion == Rechazo]` | `/ retornar error` | RF-016 | RNF-047 a RNF-050 |
| **T-040** | timeoutEthics | EscalatingEthicsBoard | Failed | `timeout 30 días` | `[tiempo > 30 días]` | `/ retornar error` | RF-016 | RNF-047 a RNF-050 |
| **T-041** | reasignacionExitosa | Timeout | AssigningReviewer | `reasignación exitosa` | `[reasignaciones < 3]` | `/ reasignar` | RF-022 | RNF-019 |
| **T-042** | reasignacionFalla | Timeout | EscalatingSupervisor | `reasignación falla` | `[reasignaciones >= 3]` | `/ escalar a supervisor` | RF-022, RF-023 | RNF-019 |
| **T-043** | vinculacionPermitida | ContinuingNormal | EmittingEvents | `vinculación permitida` | — | `/ emitir eventos` | RF-005 | RNF-001 |
| **T-044** | eventosEmitidos | EmittingEvents | Sealing | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | RF-043 a RF-047 | RNF-051 |
| **T-045** | kafkaFalla | EmittingEvents | EventPending | `Kafka falla` | `[timeout OR error]` | `/ bufferizar` | RF-043 | RNF-051 |
| **T-046** | selladoOK | Sealing | Notifying | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | RF-042 | RNF-081, RNF-082 |
| **T-047** | kizushiFalla | Sealing | EventPending | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-042 | RNF-081, RNF-082 |
| **T-048** | notificacionesEnviadas | Notifying | AdjustingThresholds | `notificaciones enviadas` | `[todas confirmadas]` | `/ ajustar thresholds` | RF-054 a RF-059 | RNF-019 |
| **T-049** | notificacionesFALLAN | Notifying | Completed | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | RF-054 a RF-059 | RNF-019 |
| **T-050** | thresholdsAjustados | AdjustingThresholds | Completed | `thresholds ajustados` | `[accuracy >= 0.80]` | `/ retornar resultado` | RF-010, RF-014 | RNF-024 |
| **T-051** | accuracyCritico | AdjustingThresholds | DeactivatingML | `accuracy crítico` | `[accuracy < 0.80]` | `/ desactivar ML` | RF-021 | RNF-021 |
| **T-052** | mlDesactivado | DeactivatingML | Completed | `ML desactivado` | — | `/ retornar resultado` | RF-021 | RNF-021 |
| **T-053** | flujoExitoso | Completed | [*] | `flujo exitoso` | — | `/ limpiar recursos` | — | — |

### 11.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-002** | Baja | Bajo | Alta | 🔴 Alta |
| **T-003 a T-006** | Baja | Bajo | Alta | 🔴 Alta |
| **T-007 a T-009** | Media | Alto | Alta | 🔴 Alta |
| **T-010** | Baja | Bajo | Baja | 🟡 Media |
| **T-011 a T-012** | Media | Medio | Alta | 🔴 Alta |
| **T-013 a T-014** | Media | Medio | Alta | 🔴 Alta |
| **T-015 a T-016** | Alta | Alto | Alta | 🔴 Alta |
| **T-017 a T-019** | Media | Medio | Alta | 🔴 Alta |
| **T-020 a T-022** | Media | Alto | Media | 🔴 Alta |
| **T-023 a T-024** | Media | Medio | Media | 🟠 Alta |
| **T-025 a T-028** | Alta | Alto | Media | 🔴 Alta |
| **T-029 a T-032** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-033 a T-040** | Alta | Alto | Baja | 🟠 Alta |
| **T-041 a T-042** | Media | Medio | Baja | 🟡 Media |
| **T-043 a T-049** | Media | Medio | Alta | 🟠 Alta |
| **T-050 a T-052** | Media | Alto | Baja | 🟠 Alta |
| **T-053** | Baja | Bajo | Alta | 🟢 Baja |

---

## 12. Estados Compuestos y Sub-Máquinas

### 12.1. Estado Compuesto: ExtractingFeatures

```plantuml
@startuml UC05_ExtractingFeatures_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: ExtractingFeatures

[*] --> ExtrayendoMicrochip

state ExtrayendoMicrochip {
    entry: extraer features de microchip
    do: aplicar ISO 11784/11785
    exit: retornar features
}

ExtrayendoMicrochip --> ExtrayendoUELN : [features extraídas]
ExtrayendoMicrochip --> ErrorState : [error]

state ExtrayendoUELN {
    entry: extraer features de UELN
    do: aplicar UELN Standard
    exit: retornar features
}

ExtrayendoUELN --> ExtrayendoNombre : [features extraídas]
ExtrayendoUELN --> ErrorState : [error]

state ExtrayendoNombre {
    entry: extraer features de nombre
    do: aplicar NLP
    exit: retornar features
}

ExtrayendoNombre --> ExtrayendoFoto : [features extraídas]
ExtrayendoNombre --> ErrorState : [error]

state ExtrayendoFoto {
    entry: extraer features de foto
    do: aplicar CNN
    exit: retornar features
}

ExtrayendoFoto --> ExtrayendoCaracteristicas : [features extraídas]
ExtrayendoFoto --> ErrorState : [error]

state ExtrayendoCaracteristicas {
    entry: extraer features de características
    do: aplicar análisis físico
    exit: retornar features
}

state "Exit" as ExitState
state "Error" as ErrorState

ExtrayendoCaracteristicas --> ExitState : [features extraídas]
ExtrayendoCaracteristicas --> ErrorState : [error]
ExitState --> [*]
ErrorState --> [*]

@enduml

```

### 12.2. Estado Compuesto: CalculatingSimilarity (con Regiones Ortogonales)

```plantuml
@startuml UC05_CalculatingSimilarity_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: CalculatingSimilarity

state fork_sim <<fork>>
state join_sim <<join>>

[*] --> fork_sim

state "Similitud Microchip" as Micro {
    [*] --> CalculandoMicro
    CalculandoMicro --> ResultadoMicro : [calculado]
    ResultadoMicro --> [*]
}

state "Similitud UELN" as UELN {
    [*] --> CalculandoUELN
    CalculandoUELN --> ResultadoUELN : [calculado]
    ResultadoUELN --> [*]
}

state "Similitud Nombre" as Nombre {
    [*] --> CalculandoNombre
    CalculandoNombre --> ResultadoNombre : [calculado]
    ResultadoNombre --> [*]
}

state "Similitud Foto" as Foto {
    [*] --> CalculandoFoto
    CalculandoFoto --> ResultadoFoto : [calculado]
    ResultadoFoto --> [*]
}

state "Similitud Características" as Caract {
    [*] --> CalculandoCaract
    CalculandoCaract --> ResultadoCaract : [calculado]
    ResultadoCaract --> [*]
}

fork_sim --> Micro
fork_sim --> UELN
fork_sim --> Nombre
fork_sim --> Foto
fork_sim --> Caract

Micro --> join_sim
UELN --> join_sim
Nombre --> join_sim
Foto --> join_sim
Caract --> join_sim

join_sim --> Consolidando

state Consolidando {
    entry: consolidar scores por tipo
    do: aplicar ponderación
    exit: retornar score final
}

state "Exit" as ExitState
Consolidando --> ExitState : [score final]
ExitState --> [*]

@enduml

```

### 12.3. Estado Compuesto: Reviewing

```plantuml
@startuml UC05_Reviewing_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: Reviewing

[*] --> AnalizarScore

state AnalizarScore {
    entry: revisor analiza score
    do: comparar con thresholds
    do: evaluar confianza ML
    exit: retornar análisis
}

AnalizarScore --> CompararFeatures : [análisis completado]

state CompararFeatures {
    entry: revisor compara features
    do: visualizar lado a lado
    do: identificar similitudes
    do: identificar diferencias
    exit: retornar comparación
}

CompararFeatures --> DecidirAccion : [comparación completada]

state DecidirAccion {
    entry: revisor decide acción
    do: evaluar opciones (Es duplicado -> merge, No es duplicado -> desambiguación, Requiere escalado -> supervisor/Ethics)
    exit: retornar decisión
}

state "Exit" as ExitState
DecidirAccion --> ExitState : [decisión = merge]
DecidirAccion --> ExitState : [decisión = desambiguación]
DecidirAccion --> ExitState : [decisión = escalado]
ExitState --> [*]

note right of DecidirAccion
  **GDPR Art. 22:**
  Supervisión humana
  obligatoria para
  decisiones automatizadas
end note

@enduml

```

### 12.4. Estado Compuesto: Merging

```plantuml
@startuml UC05_Merging_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: Merging

[*] --> ValidandoMerge

state ValidandoMerge {
    entry: validar merge posible
    do: verificar consistencia
    do: validar permisos
    exit: retornar resultado
}

ValidandoMerge --> EjecutandoMerge : [merge posible]
ValidandoMerge --> ExitState : [merge no posible]

state EjecutandoMerge {
    entry: ejecutar merge atómico
    do: transacción ACID
    exit: retornar resultado
}

EjecutandoMerge --> PreservandoHistorial : [merge ejecutado]
EjecutandoMerge --> ExitState : [merge falla]

state PreservandoHistorial {
    entry: preservar historial completo
    do: copiar historial de ambos equinos
    exit: retornar resultado
}

PreservandoHistorial --> ManteniendoDID : [historial preservado]

state ManteniendoDID {
    entry: mantener DID definitivo
    do: preservar DID del primario
    exit: retornar resultado
}

ManteniendoDID --> ActualizandoReferencias : [DID mantenido]

state ActualizandoReferencias {
    entry: actualizar referencias
    do: actualizar en todos los UCs
    exit: retornar resultado
}

state "Exit" as ExitState
ActualizandoReferencias --> ExitState : [referencias actualizadas]
ExitState --> [*]

note right of EjecutandoMerge
  **Transacción ACID:**
  - Atomicidad
  - Consistencia
  - Isolation
  - Durabilidad
end note

@enduml

```

### 12.5. Estado Compuesto: Disambiguating

```plantuml
@startuml UC05_Disambiguating_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: Disambiguating

[*] --> ValidandoDesambiguacion

state ValidandoDesambiguacion {
    entry: validar desambiguación
    do: verificar justificación
    exit: retornar resultado
}

ValidandoDesambiguacion --> RegistrandoJustificacion : [desambiguación válida]
ValidandoDesambiguacion --> ExitState : [desambiguación inválida]

state RegistrandoJustificacion {
    entry: registrar justificación
    do: guardar en audit trail
    exit: retornar resultado
}

RegistrandoJustificacion --> EnviandoFeedback : [justificación registrada]

state EnviandoFeedback {
    entry: enviar feedback al ML Model
    do: actualizar dataset
    exit: retornar resultado
}

EnviandoFeedback --> ActualizandoDataset : [feedback enviado]

state ActualizandoDataset {
    entry: actualizar dataset de entrenamiento
    do: agregar ejemplo
    exit: retornar resultado
}

state "Exit" as ExitState
ActualizandoDataset --> ExitState : [dataset actualizado]
ExitState --> [*]

note right of EnviandoFeedback
  **Feedback Loop:**
  Mejora continua del
  ML Model con feedback
  de revisores humanos
end note

@enduml

```

### 12.6. Estado Compuesto: Notifying (con Regiones Ortogonales)

```plantuml
@startuml UC05_Notifying_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: Notifying

state fork_notify <<fork>>
state join_notify <<join>>

[*] --> fork_notify

state "Notificar Coordinador\nEquino Existente" as CoordExist {
    [*] --> Enviando
    Enviando --> Confirmado : [confirmación]
    Confirmado --> [*]
}

state "Notificar Coordinador\nEquino Nuevo" as CoordNuevo {
    [*] --> Enviando
    Enviando --> Confirmado : [confirmación]
    Confirmado --> [*]
}

state "Notificar Revisor" as Revisor {
    [*] --> Enviando
    Enviando --> Confirmado : [confirmación]
    Confirmado --> [*]
}

state "Notificar ML Engineer" as MLEng {
    [*] --> Enviando
    Enviando --> Confirmado : [confirmación]
    Confirmado --> [*]
}

state "Notificar Ethics Board" as Ethics {
    [*] --> Enviando
    Enviando --> Confirmado : [confirmación]
    Confirmado --> [*]
}

fork_notify --> CoordExist
fork_notify --> CoordNuevo
fork_notify --> Revisor
fork_notify --> MLEng
fork_notify --> Ethics

CoordExist --> join_notify
CoordNuevo --> join_notify
Revisor --> join_notify
MLEng --> join_notify
Ethics --> join_notify

state "Exit" as ExitState
join_notify --> ExitState : [todas confirmadas]
ExitState --> [*]

@enduml

```

---

## 13. Regiones Ortogonales (Concurrencia)

### 13.1. Concurrencia en CalculatingSimilarity

El estado `CalculatingSimilarity` tiene **5 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Similitud Microchip** | Cálculo de similitud de microchips | < 300ms | 1000ms |
| **Similitud UELN** | Cálculo de similitud de UELN | < 300ms | 1000ms |
| **Similitud Nombre** | Cálculo de similitud de nombres | < 300ms | 1000ms |
| **Similitud Foto** | Cálculo de similitud de fotos | < 300ms | 1000ms |
| **Similitud Características** | Cálculo de similitud de características físicas | < 300ms | 1000ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Todas OK** | Consolidar scores normalmente |
| **Alguna falla** | Usar fallback para esa región |
| **Todas fallan** | Activar fallback heurístico completo |

---

### 13.2. Concurrencia en Notifying

El estado `Notifying` tiene **5 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificar Coordinador Equino Existente** | Notificación al coordinador del equino existente | < 500ms | 2000ms |
| **Notificar Coordinador Equino Nuevo** | Notificación al coordinador del equino nuevo | < 500ms | 2000ms |
| **Notificar Revisor** | Notificación al revisor asignado | < 500ms | 2000ms |
| **Notificar ML Engineer** | Notificación al ML Engineer | < 500ms | 2000ms |
| **Notificar Ethics Board** | Notificación al Ethics Board | < 500ms | 2000ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Todas OK** | Continuar con flujo normal |
| **Alguna falla** | Continuar con best effort |
| **Todas fallan** | Continuar con best effort, alertar SRE |

---

## 14. Historias y Checkpoints

### 14.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **CalculatingSimilarity** | Deep History | Recovery tras fallo de alguna región de similitud |
| **Reviewing** | Deep History | Recovery tras fallo de revisión |
| **Merging** | Deep History | Recovery tras fallo de merge |
| **Disambiguating** | Deep History | Recovery tras fallo de desambiguación |
| **Notifying** | Deep History | Recovery tras fallo de notificación |
| **AdjustingThresholds** | Shallow History | Recovery tras fallo de ajuste |
| **MLModel.Activo** | Deep History | Recovery tras desactivación temporal |
| **MLModel.Fallback** | Shallow History | Recovery tras reactivación |

### 14.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `ValidatingAuth` | Token validado | Re-validar no necesario |
| **CP-02** | After `ValidatingPerms` | Permisos validados | Re-validar no necesario |
| **CP-03** | After `LoadingMLModel` | ML Model cargado | Re-cargar no necesario |
| **CP-04** | After `ExtractingFeatures` | Features extraídas | Re-extraer no necesario |
| **CP-05** | After `SearchingSimilar` | Candidatos encontrados | Re-buscar no necesario |
| **CP-06** | After `CalculatingSimilarity` | Similitudes calculadas | Re-calcular no necesario |
| **CP-07** | After `ConsolidatingScores` | Score final consolidado | Re-consolidar no necesario |
| **CP-08** | After `ClassifyingDuplicate` | Duplicado clasificado | Re-clasificar no necesario |
| **CP-09** | After `BlockingLink` | Vinculación bloqueada | Rollback si falla sellado |
| **CP-10** | After `FlaggingForReview` | Flag creado | Rollback si falla asignación |
| **CP-11** | After `AssigningReviewer` | Revisor asignado | Re-asignar si falla |
| **CP-12** | After `Reviewing` | Revisión completada | Rollback si falla merge/desambiguación |
| **CP-13** | After `Merging` | Merge completado | Rollback si falla sellado |
| **CP-14** | After `Disambiguating` | Desambiguación completada | Rollback si falla sellado |
| **CP-15** | After `EmittingEvents` | Eventos emitidos | Re-emitir no necesario |
| **CP-16** | After `Sealing` | Eventos sellados | Re-sellar no necesario |
| **CP-17** | After `Notifying` | Notificaciones enviadas | Re-enviar no necesario |
| **CP-18** | After `AdjustingThresholds` | Thresholds ajustados | Re-ajustar no necesario |

### 14.3. Estrategia de Recovery

```plantuml
@startuml UC05_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar último checkpoint;

if (¿Checkpoint disponible?) then (Sí)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-09, CP-13 o CP-14?) then (Sí)
        :Datos ya persistidos;
        :Verificar si necesita re-sellado;
    else (No)
        :Reanudar desde checkpoint;
    endif
else (No)
    :Reiniciar desde Idle;
    :Actor debe re-iniciar detección;
endif

:Continuar flujo normal;

stop

@enduml
```

---

## 15. Matriz de Estados vs. Actividades

### 15.1. Mapeo Completo

| Estado UC05 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Esperar trigger | — |
| **ValidatingAuth** | Validar autenticación con SHUGO | < 50ms |
| **ValidatingPerms** | Validar permisos con SHUGO | < 50ms |
| **LoadingMLModel** | Cargar ML Model desde registry | < 100ms |
| **FallbackHeuristico** | Aplicar reglas heurísticas | < 100ms |
| **ExtractingFeatures** | Extraer features del nuevo identificador | < 50ms |
| **SearchingSimilar** | Buscar identificadores similares en BD | < 200ms |
| **CalculatingSimilarity** | Calcular similitud con ML Model | < 300ms |
| **ConsolidatingScores** | Consolidar scores de similitud | < 50ms |
| **ClassifyingDuplicate** | Clasificar tipo de detección | < 10ms |
| **BlockingLink** | Bloquear vinculación | < 100ms |
| **FlaggingForReview** | Flaggear para revisión manual | < 100ms |
| **AssigningReviewer** | Asignar revisor | < 200ms |
| **Reviewing** | Revisión manual | < 120min (2h) |
| **Merging** | Ejecutar merge atómico | < 2000ms |
| **Disambiguating** | Ejecutar desambiguación | < 1000ms |
| **EscalatingSupervisor** | Escalar a supervisor | < 24h |
| **EscalatingEthicsBoard** | Escalar a Ethics Board | < 7 días |
| **Timeout** | Timeout de revisión | < 100ms |
| **ContinuingNormal** | Continuar con flujo normal | < 100ms |
| **EmittingEvents** | Emitir eventos de dominio | < 20ms |
| **Sealing** | Sellar con PQC + LTV | < 500ms |
| **Notifying** | Notificar stakeholders | < 500ms |
| **AdjustingThresholds** | Ajustar thresholds | < 100ms |
| **DeactivatingML** | Desactivar ML Model | < 100ms |
| **Completed** | Retornar 200/201/409 + notificar + métricas | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **EventPending** | Buffer + retry | Variable |
| **DLQ** | Intervención manual | Variable |

### 15.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (detección exacta)** | 1500ms | 2500ms | 3500ms |
| **Happy Path (detección probable con revisión)** | 2500ms | 4000ms | 5500ms |
| **Happy Path (no duplicado)** | 1000ms | 1800ms | 2500ms |
| **Con fallback heurístico** | 1700ms | 2700ms | 3700ms |
| **Con merge** | 3000ms | 5000ms | 7000ms |
| **Con desambiguación** | 2500ms | 4000ms | 5500ms |
| **Con escalado a supervisor** | 24h | 48h | 72h |
| **Con escalado a Ethics Board** | 7 días | 14 días | 30 días |
| **Con KIZUSHI fallback** | 1700ms | 2700ms | 3700ms |

---

## 16. Matriz de Estados vs. Requisitos

### 16.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-001, RF-002 | 2.6% |
| **ValidatingAuth** | RF-029 | 1.3% |
| **ValidatingPerms** | RF-038 | 1.3% |
| **LoadingMLModel** | RF-016 | 1.3% |
| **FallbackHeuristico** | RF-017 | 1.3% |
| **ExtractingFeatures** | RF-003 | 1.3% |
| **SearchingSimilar** | RF-001 | 1.3% |
| **CalculatingSimilarity** | RF-004 | 1.3% |
| **ConsolidatingScores** | RF-003 | 1.3% |
| **ClassifyingDuplicate** | RF-001, RF-002 | 2.6% |
| **BlockingLink** | RF-005 | 1.3% |
| **FlaggingForReview** | RF-006 | 1.3% |
| **AssigningReviewer** | RF-020 | 1.3% |
| **Reviewing** | RF-024, RF-025, RF-026 | 3.9% |
| **Merging** | RF-027 a RF-032 | 7.8% |
| **Disambiguating** | RF-033 a RF-035 | 3.9% |
| **EscalatingSupervisor** | RF-023 | 1.3% |
| **EscalatingEthicsBoard** | RF-016 | 1.3% |
| **Timeout** | RF-021, RF-022 | 2.6% |
| **ContinuingNormal** | RF-005 | 1.3% |
| **EmittingEvents** | RF-043 a RF-053 | 14.3% |
| **Sealing** | RF-042 | 1.3% |
| **Notifying** | RF-054 a RF-059 | 7.8% |
| **AdjustingThresholds** | RF-010, RF-014 | 2.6% |
| **DeactivatingML** | RF-021 | 1.3% |
| **Completed** | RF-060 a RF-070 | 14.3% |
| **Failed** | RF-065 a RF-069 | 6.5% |
| **EventPending** | RF-052, RF-053 | 2.6% |
| **DLQ** | RF-053 | 1.3% |
| **TOTAL** | **77 RFs** | **100%** |

### 16.2. Cobertura de Requisitos No Funcionales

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

### 16.3. Cobertura de Requisitos de Ética en IA

| Estado | REs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **LoadingMLModel** | RE-013 (Integridad del modelo) | 5% |
| **Reviewing** | RE-006 (Human oversight) | 5% |
| **Merging** | RE-003 (Accountability) | 5% |
| **Disambiguating** | RE-005 (Feedback loop), RE-007 (Right to explanation) | 10% |
| **EscalatingEthicsBoard** | RE-009 (Ethics Board review) | 5% |
| **AdjustingThresholds** | RE-002 (Transparencia thresholds) | 5% |
| **DeactivatingML** | RE-010 (Public transparency) | 5% |
| **Completed** | RE-001 (Transparencia), RE-004 (Privacy), RE-008 (Right to appeal) | 15% |
| **Failed** | RE-011 (Stakeholder consultation) | 5% |
| **TOTAL** | **20 REs** | **100%** |

### 16.4. Trazabilidad Completa

| Estado | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|--------|-----|------|-----|--------|------|---------|-------|
| **Idle** | RF-001, RF-002 | RNF-029, RNF-030 | — | — | — | — | UMA-05-T-S-01 |
| **ValidatingAuth** | RF-029 | RNF-037 | — | — | SHUGO KAGI | — | UMA-05-T-S-01 |
| **ValidatingPerms** | RF-038 | RNF-038 | — | — | SHUGO TORII | — | UMA-05-T-S-02 |
| **LoadingMLModel** | RF-016 | RNF-045 | RE-013 | BR-UMA-063 | ML Model Service | — | UMA-05-T-ML-01 |
| **FallbackHeuristico** | RF-017 | RNF-017 | — | BR-UMA-064 | — | — | UMA-05-T-ML-06 |
| **ExtractingFeatures** | RF-003 | RNF-004 | — | BR-UMA-058 | ML Model Service | — | UMA-05-T-ML-02 |
| **SearchingSimilar** | RF-001 | RNF-001 | — | BR-UMA-053 | PostgreSQL | — | UMA-05-T-I-01 |
| **CalculatingSimilarity** | RF-004 | RNF-004 | RE-001 | BR-UMA-055 | ML Model + GPU | — | UMA-05-T-ML-03 |
| **ConsolidatingScores** | RF-003 | RNF-001 | — | BR-UMA-055 | — | — | UMA-05-T-U-01 |
| **ClassifyingDuplicate** | RF-001, RF-002 | RNF-001 | RE-001 | BR-UMA-053, BR-054 | — | — | UMA-05-T-U-02 |
| **BlockingLink** | RF-005 | RNF-001 | — | BR-UMA-055 | UMA-01/02/03/04 | DuplicadoDetectado | UMA-05-T-I-02 |
| **FlaggingForReview** | RF-006 | RNF-001 | RE-006 | BR-UMA-054 | UMA-01/02/03/04 | DuplicadoProbableDetectado | UMA-05-T-I-03 |
| **AssigningReviewer** | RF-020 | RNF-001 | RE-006 | BR-UMA-067 | HITO | — | UMA-05-T-I-04 |
| **Reviewing** | RF-024, RF-025, RF-026 | RNF-057, RNF-058, RNF-059 | RE-006, RE-007 | BR-UMA-071 a BR-073 | — | — | UMA-05-T-I-05 |
| **Merging** | RF-027 a RF-032 | RNF-008 | RE-003, RE-009 | BR-UMA-074 a BR-079 | — | IdentidadesFusionadas | UMA-05-T-I-06 |
| **Disambiguating** | RF-033 a RF-035 | RNF-008, RNF-027 | RE-005, RE-007 | BR-UMA-080 a BR-082 | — | DesambiguacionCompletada | UMA-05-T-I-07 |
| **EscalatingSupervisor** | RF-023 | RNF-019 | RE-009 | BR-UMA-070 | — | — | UMA-05-T-I-08 |
| **EscalatingEthicsBoard** | RF-016 | RNF-047 a RNF-050 | RE-009, RE-010 | BR-UMA-100 | Ethics Board API | — | UMA-05-T-ETH-01 |
| **Timeout** | RF-021, RF-022 | RNF-019 | — | BR-UMA-068, BR-069 | — | — | UMA-05-T-I-09 |
| **ContinuingNormal** | RF-005 | RNF-001 | — | BR-UMA-055 | — | — | UMA-05-T-I-10 |
| **EmittingEvents** | RF-043 a RF-053 | RNF-051 | — | — | Kafka | Todos | UMA-05-T-I-11 |
| **Sealing** | RF-042 | RNF-081, RNF-082 | — | BR-UMA-088 | KIZUSHI | EventSealed | UMA-05-T-I-12 |
| **Notifying** | RF-054 a RF-059 | RNF-019 | RE-010 | BR-UMA-089 a BR-093 | NOTIFY | — | UMA-05-T-I-13 |
| **AdjustingThresholds** | RF-010, RF-014 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | — | ThresholdAjustado | UMA-05-T-AD-01 |
| **DeactivatingML** | RF-021 | RNF-021 | RE-011 | BR-UMA-065 | — | MLModelDesactivado | UMA-05-T-ML-05 |
| **Completed** | RF-060 a RF-070 | RNF-001 a RNF-003, RNF-057 | RE-001, RE-004, RE-008 | — | POST /v1/duplicados/* | — | UMA-05-T-E-01 |
| **Failed** | RF-065 a RF-069 | RNF-016 | — | — | — | — | UMA-05-T-S-03 a S-10 |
| **EventPending** | RF-052, RF-053 | RNF-019 | — | — | KIZUSHI | — | UMA-05-T-I-14 |
| **DLQ** | RF-053 | RNF-019 | — | — | KIZUSHI | — | UMA-05-T-I-15 |

---

## 17. Consideraciones de Concurrencia y Race Conditions

### 17.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble detección del mismo identificador | Dos UCs disparan detección simultáneamente | Database constraint `UNIQUE(equino_origen_id, equino_comparado_id, tipo_identificador)` + transaction isolation |
| **RC-002** | Doble asignación del mismo revisor | Dos duplicados asignados al mismo revisor simultáneamente | Distributed lock en Redis |
| **RC-003** | Doble merge del mismo duplicado | Dos revisores deciden merge simultáneamente | Optimistic locking con `version` field |
| **RC-004** | Doble desambiguación del mismo duplicado | Dos revisores deciden desambiguación simultáneamente | Optimistic locking con `version` field |
| **RC-005** | Doble escalado del mismo duplicado | Timeout + decisión de revisor simultáneos | Estado atómico + transaction isolation |
| **RC-006** | Doble ajuste de thresholds | Dos ML Engineers ajustan thresholds simultáneamente | Optimistic locking + audit trail |
| **RC-007** | Doble desactivación de ML Model | Accuracy bajo + ML Engineer desactivan simultáneamente | Estado atómico + transaction isolation |

### 17.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-003, RC-004, RC-006 | `version` field en DeteccionDuplicado, MLModel |
| **Distributed Locks** | RC-002 | Redis lock para asignación de revisores |
| **Transaction Isolation** | RC-001, RC-005, RC-007 | READ COMMITTED + SERIALIZABLE para operaciones críticas |
| **Idempotency Keys** | RC-001, RC-002 | `idempotency_key` en requests |
| **State Machines** | RC-005, RC-007 | Validación de transiciones de estado |

### 17.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC05_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados

state "CalculatingSimilarity" as Calculando {
    state "Similitud Microchip" as Micro
    state "Similitud UELN" as UELN
    state "Similitud Nombre" as Nombre
    state "Similitud Foto" as Foto
    state "Similitud Características" as Caract
    state "Exit" as ExitCalc

    Micro --> ExitCalc : [calculado]
    UELN --> ExitCalc : [calculado]
    Nombre --> ExitCalc : [calculado]
    Foto --> ExitCalc : [calculado]
    Caract --> ExitCalc : [calculado]
    ExitCalc --> [*]
}

state "Reviewing" as Revisando {
    state "Analizar Score" as Analizar
    state "Comparar Features" as Comparar
    state "Decidir Acción" as Decidir
    state "Exit" as ExitRev

    Analizar --> Comparar : [analizado]
    Comparar --> Decidir : [comparado]
    Decidir --> ExitRev : [decisión tomada]
    ExitRev --> [*]
}

state "Merging" as Fusionando {
    state "Validando Merge" as ValMerge
    state "Ejecutando Merge" as EjecMerge
    state "Preservando Historial" as PresHist
    state "Manteniendo DID" as MantDID
    state "Actualizando Referencias" as ActRef
    state "Exit" as ExitMerge

    ValMerge --> EjecMerge : [válido]
    EjecMerge --> PresHist : [ejecutado]
    PresHist --> MantDID : [preservado]
    MantDID --> ActRef : [mantenido]
    ActRef --> ExitMerge : [actualizado]
    ExitMerge --> [*]
}

state "Disambiguating" as Desambiguando {
    state "Validando Desambiguación" as ValDesamb
    state "Registrando Justificación" as RegJust
    state "Enviando Feedback" as EnvFeedback
    state "Actualizando Dataset" as ActDataset
    state "Exit" as ExitDisamb

    ValDesamb --> RegJust : [válida]
    RegJust --> EnvFeedback : [registrada]
    EnvFeedback --> ActDataset : [enviado]
    ActDataset --> ExitDisamb : [actualizado]
    ExitDisamb --> [*]
}

state "Notifying" as Notificando {
    state "Notificar Coordinador Existente" as NotCoordExist
    state "Notificar Coordinador Nuevo" as NotCoordNuevo
    state "Notificar Revisor" as NotRevisor
    state "Notificar ML Engineer" as NotMLEng
    state "Notificar Ethics Board" as NotEthics
    state "Exit" as ExitNotif

    NotCoordExist --> ExitNotif : [notificado]
    NotCoordNuevo --> ExitNotif : [notificado]
    NotRevisor --> ExitNotif : [notificado]
    NotMLEng --> ExitNotif : [notificado]
    NotEthics --> ExitNotif : [notificado]
    ExitNotif --> [*]
}

note right of Calculando
  **Regiones ortogonales:**
  5 tipos de similitud
  se calculan en paralelo
end note

note right of Revisando
  **Secuencial:**
  Cada paso depende
  del anterior
end note

note right of Fusionando
  **Transacción ACID:**
  Todas las operaciones deben
  completar o todas hacen rollback
end note

note right of Desambiguando
  **Secuencial con feedback:**
  Cada paso depende del anterior
  + feedback al ML Model
end note

note right of Notificando
  **Regiones ortogonales:**
  5 stakeholders se
  notifican en paralelo
end note

@enduml

```

---

## 18. Consideraciones de Performance

### 18.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **ValidatingAuth** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **ValidatingPerms** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **LoadingMLModel** | 50ms | 90ms | 100ms | < 100ms | 1000ms |
| **FallbackHeuristico** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ExtractingFeatures** | 25ms | 45ms | 50ms | < 50ms | 500ms |
| **SearchingSimilar** | 100ms | 180ms | 200ms | < 200ms | 1000ms |
| **CalculatingSimilarity** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **ConsolidatingScores** | 25ms | 45ms | 50ms | < 50ms | 100ms |
| **ClassifyingDuplicate** | 5ms | 8ms | 10ms | < 10ms | 50ms |
| **BlockingLink** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **FlaggingForReview** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **AssigningReviewer** | 100ms | 180ms | 200ms | < 200ms | 1000ms |
| **Reviewing** | 60min | 90min | 120min | < 120min | 24h |
| **Merging** | 1000ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **Disambiguating** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **EscalatingSupervisor** | 12h | 24h | 48h | < 48h | 72h |
| **EscalatingEthicsBoard** | 3 días | 5 días | 7 días | < 7 días | 30 días |
| **Timeout** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ContinuingNormal** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **EmittingEvents** | 10ms | 18ms | 20ms | < 20ms | 1000ms |
| **Sealing** | 250ms | 450ms | 500ms | < 500ms | 2000ms |
| **Notifying** | 250ms | 450ms | 500ms | < 500ms | 2000ms |
| **AdjustingThresholds** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **DeactivatingML** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **Completed** | 50ms | 90ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 9ms | 10ms | < 10ms | — |
| **EventPending** | 500ms | 1000ms | 1500ms | < 1500ms | 10000ms |
| **DLQ** | — | — | — | — | — |

### 18.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Cache de autenticación** | ValidatingAuth | -80% latencia | SHUGO token cache |
| **Cache de ML Model** | LoadingMLModel | -50% latencia | ML Model cache (5 min TTL) |
| **Cache de features** | ExtractingFeatures | -80% latencia | Redis cache (1h TTL) |
| **Cálculo de similitud en paralelo** | CalculatingSimilarity | -50% latencia | Fork 5 tipos de similitud |
| **Batch processing para detección** | SearchingSimilar | -60% latencia | Procesar múltiples identificadores en lote |
| **Persistencia en paralelo** | Merging, Disambiguating | -20% latencia | Batch inserts |
| **Emisión asíncrona** | EmittingEvents | No bloquea | Kafka producer async |
| **Sellado asíncrono** | Sealing | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | Notifying | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | LoadingMLModel, CalculatingSimilarity | Previene cascading failures | Resilience4j |
| **GPU inference** | CalculatingSimilarity | -90% latencia | GPU Cluster dedicado |

### 18.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **ML Model inference** | CalculatingSimilarity | Cómputo intensivo | GPU Cluster + caching | ML Engineer |
| **Búsqueda de similares** | SearchingSimilar | Query compleja en BD | Índices optimizados + caching | DBA Lead |
| **Merge atómico** | Merging | Transacción compleja | Optimistic locking + retry | Architect |
| **Sellado PQC** | Sealing | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones múltiples** | Notifying | Múltiples destinos | Batch notifications | Integration Lead |
| **Feedback loop** | Disambiguating | Actualización de dataset | Async + queue | ML Engineer |
| **Revisión manual** | Reviewing | Proceso humano | UI optimizada + capacitación | UX Designer |
| **Escalado a supervisor/Ethics** | EscalatingSupervisor, EscalatingEthicsBoard | Proceso humano | Workflow optimizado | Operations Lead |

---

## 19. Consideraciones Regulatorias, de Compliance y Éticas

### 19.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC05 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en ExtractingFeatures | Unit test |
| **UELN Standard** | Formato de UELN | Validación en ExtractingFeatures | Unit test |
| **SENASA Res. 211/2019** | Validación oficial de microchips | Integración con SENASA API | Integration test |
| **GDPR Art. 22** | Supervisión humana en decisiones automatizadas | Reviewing (revisión manual obligatoria) | Ethics audit |
| **GDPR Art. 25** | Privacy by design | ZKP para features ML, publication firewall | Privacy audit |
| **GDPR Art. 30** | Registro de actividades de tratamiento | Audit trail inmutable | Compliance audit |
| **IEEE 7010** | Well-being metrics para IA | 8 principios éticos implementados | Ethics audit |
| **NIST AI RMF** | AI risk management | Fallback, circuit breakers, monitoring | Ethics audit |
| **Ley 14.346** | Trazabilidad completa | Audit trail inmutable + PQC + LTV | Compliance audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |

### 19.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Transparencia** | Explicación de score de similitud en Reviewing | UX test |
| **Fairness** | Testing de bias por raza, edad, ubicación en MLMetric | Fairness test |
| **Accountability** | Revisor humano como responsable final en Reviewing | Ethics audit |
| **Privacy** | ZKP para features ML, PII encryption | Privacy audit |
| **Safety** | Fallback a reglas heurísticas si ML falla | Safety test |
| **Security** | Adversarial testing, input validation | Security test |
| **Inclusiveness** | Revisión humana obligatoria para casos críticos | UX test |
| **Reliability** | Métricas de accuracy monitoreadas continuamente | ML metrics test |

### 19.3. Audit Trail Regulatorio y Ético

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

### 19.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Validación de microchip** | ✅ Cumplido | ExtractingFeatures |
| **UELN Standard: Validación de UELN** | ✅ Cumplido | ExtractingFeatures |
| **SENASA Res. 211/2019: Validación oficial** | ✅ Cumplido | Integración SENASA |
| **GDPR Art. 22: Supervisión humana** | ✅ Cumplido | Reviewing (revisión manual obligatoria) |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | ZKP + publication firewall |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **IEEE 7010: Well-being metrics** | ✅ Cumplido | 8 principios éticos |
| **NIST AI RMF: Risk management** | ✅ Cumplido | Fallback + circuit breakers |
| **Ley 14.346: Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en KIZUSHI WORM |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en sellado |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |

---

## 20. Trazabilidad

### 20.1. Trazabilidad hacia Atrás

| Elemento de la Máquina de Estados | Origen |
|-----------------------------------|--------|
| **Estados** | `03_Activity_Diagram.md` (actividades) |
| **Transiciones** | `01_Requirements_Specification.md` (flujos) |
| **Guardas** | `03_Business_Rules_Catalog.md` (reglas) |
| **Efectos** | `07_Domain_Events_Contract.md` (eventos) |
| **Entry/Exit Actions** | `09_NFR_and_Performance_Targets.md` (SLAs) |

### 20.2. Trazabilidad hacia Adelante

| Elemento de la Máquina de Estados | Destino |
|-----------------------------------|---------|
| **Estados** | `08_Final_Class_Design.md` (implementación) |
| **Transiciones** | `07_Sequence_Diagram.md` (interacciones) |
| **Guardas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Efectos** | `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Entry/Exit Actions** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 20.3. Matriz de Trazabilidad de Estados

| Estado | Actividades (03) | RFs (01) | RNFs (01) | REs (01) | Reglas (03) | APIs (06) | Eventos (07) | Tests (13) |
|--------|------------------|----------|-----------|----------|-------------|-----------|--------------|------------|
| **Idle** | Esperar trigger | RF-001, RF-002 | RNF-029, RNF-030 | — | — | — | — | UMA-05-T-S-01 |
| **ValidatingAuth** | Validar autenticación | RF-029 | RNF-037 | — | — | SHUGO KAGI | — | UMA-05-T-S-01 |
| **ValidatingPerms** | Validar permisos | RF-038 | RNF-038 | — | — | SHUGO TORII | — | UMA-05-T-S-02 |
| **LoadingMLModel** | Cargar ML Model | RF-016 | RNF-045 | RE-013 | BR-UMA-063 | ML Model Service | — | UMA-05-T-ML-01 |
| **FallbackHeuristico** | Aplicar reglas heurísticas | RF-017 | RNF-017 | — | BR-UMA-064 | — | — | UMA-05-T-ML-06 |
| **ExtractingFeatures** | Extraer features | RF-003 | RNF-004 | — | BR-UMA-058 | ML Model Service | — | UMA-05-T-ML-02 |
| **SearchingSimilar** | Buscar similares | RF-001 | RNF-001 | — | BR-UMA-053 | PostgreSQL | — | UMA-05-T-I-01 |
| **CalculatingSimilarity** | Calcular similitud | RF-004 | RNF-004 | RE-001 | BR-UMA-055 | ML Model + GPU | — | UMA-05-T-ML-03 |
| **ConsolidatingScores** | Consolidar scores | RF-003 | RNF-001 | — | BR-UMA-055 | — | — | UMA-05-T-U-01 |
| **ClassifyingDuplicate** | Clasificar duplicado | RF-001, RF-002 | RNF-001 | RE-001 | BR-UMA-053, BR-054 | — | — | UMA-05-T-U-02 |
| **BlockingLink** | Bloquear vinculación | RF-005 | RNF-001 | — | BR-UMA-055 | UMA-01/02/03/04 | DuplicadoDetectado | UMA-05-T-I-02 |
| **FlaggingForReview** | Flaggear para revisión | RF-006 | RNF-001 | RE-006 | BR-UMA-054 | UMA-01/02/03/04 | DuplicadoProbableDetectado | UMA-05-T-I-03 |
| **AssigningReviewer** | Asignar revisor | RF-020 | RNF-001 | RE-006 | BR-UMA-067 | HITO | — | UMA-05-T-I-04 |
| **Reviewing** | Revisión manual | RF-024, RF-025, RF-026 | RNF-057, RNF-058, RNF-059 | RE-006, RE-007 | BR-UMA-071 a BR-073 | — | — | UMA-05-T-I-05 |
| **Merging** | Ejecutar merge | RF-027 a RF-032 | RNF-008 | RE-003, RE-009 | BR-UMA-074 a BR-079 | — | IdentidadesFusionadas | UMA-05-T-I-06 |
| **Disambiguating** | Ejecutar desambiguación | RF-033 a RF-035 | RNF-008, RNF-027 | RE-005, RE-007 | BR-UMA-080 a BR-082 | — | DesambiguacionCompletada | UMA-05-T-I-07 |
| **EscalatingSupervisor** | Escalar a supervisor | RF-023 | RNF-019 | RE-009 | BR-UMA-070 | — | — | UMA-05-T-I-08 |
| **EscalatingEthicsBoard** | Escalar a Ethics Board | RF-016 | RNF-047 a RNF-050 | RE-009, RE-010 | BR-UMA-100 | Ethics Board API | — | UMA-05-T-ETH-01 |
| **Timeout** | Timeout de revisión | RF-021, RF-022 | RNF-019 | — | BR-UMA-068, BR-069 | — | — | UMA-05-T-I-09 |
| **ContinuingNormal** | Continuar flujo normal | RF-005 | RNF-001 | — | BR-UMA-055 | — | — | UMA-05-T-I-10 |
| **EmittingEvents** | Emitir eventos | RF-043 a RF-053 | RNF-051 | — | — | Kafka | Todos | UMA-05-T-I-11 |
| **Sealing** | Sellar con PQC + LTV | RF-042 | RNF-081, RNF-082 | — | BR-UMA-088 | KIZUSHI | EventSealed | UMA-05-T-I-12 |
| **Notifying** | Notificar stakeholders | RF-054 a RF-059 | RNF-019 | RE-010 | BR-UMA-089 a BR-093 | NOTIFY | — | UMA-05-T-I-13 |
| **AdjustingThresholds** | Ajustar thresholds | RF-010, RF-014 | RNF-024 | RE-002 | BR-UMA-060, BR-061 | — | ThresholdAjustado | UMA-05-T-AD-01 |
| **DeactivatingML** | Desactivar ML | RF-021 | RNF-021 | RE-011 | BR-UMA-065 | — | MLModelDesactivado | UMA-05-T-ML-05 |
| **Completed** | Retornar 200/201/409 | RF-060 a RF-070 | RNF-001 a RNF-003, RNF-057 | RE-001, RE-004, RE-008 | — | POST /v1/duplicados/* | — | UMA-05-T-E-01 |
| **Failed** | Retornar error | RF-065 a RF-069 | RNF-016 | — | — | — | — | UMA-05-T-S-03 a S-10 |
| **EventPending** | Buffer + retry | RF-052, RF-053 | RNF-019 | — | — | KIZUSHI | — | UMA-05-T-I-14 |
| **DLQ** | Intervención manual | RF-053 | RNF-019 | — | — | KIZUSHI | — | UMA-05-T-I-15 |

---

## 21. ADRs de la Máquina de Estados

### 21.1. ADR-SM-UC05-001: Triple Máquina de Estados (Proceso + Detección + ML Model)

- **Estado**: ✅ Accepted
- **Contexto:** UC05 tiene tres perspectivas de estados: el proceso interno de detección/resolución, el ciclo de vida de las detecciones, y el ciclo de vida del ML Model.
- **Decisión:** Modelar tres máquinas de estados separadas pero relacionadas: una para el proceso de detección/resolución (22 estados), otra para el ciclo de vida de detección (12 estados), y otra para el ciclo de vida del ML Model (7 estados).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de máquinas de estados
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre ambas

### 21.2. ADR-SM-UC05-002: Estados Compuestos para Operaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de extracción de features, cálculo de similitud, revisión, merge y desambiguación son procesos complejos con múltiples sub-pasos.
- **Decisión:** Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias:**
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 21.3. ADR-SM-UC05-003: Regiones Ortogonales para Cálculo de Similitud Multi-Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Los cálculos de similitud para diferentes tipos de identificadores (microchip, UELN, nombre, foto, características) son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar regiones ortogonales en el estado `CalculatingSimilarity` para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reduce latencia total (-50% en cálculo de similitud)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 21.4. ADR-SM-UC05-004: Regiones Ortogonales para Notificaciones Multi-Stakeholder

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a diferentes stakeholders (coordinadores, revisores, ML Engineer, Ethics Board) son independientes y pueden ejecutarse en paralelo.
- **Decisión:** Usar regiones ortogonales en el estado `Notifying` para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reduce latencia total (-60% en notificaciones)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 21.5. ADR-SM-UC05-005: History States para Recovery de Fallos Transitorios

- **Estado**: ✅ Accepted
- **Contexto:** Fallos transitorios en ML Model, KIZUSHI, GPU Cluster no deben requerir reinicio completo de la detección/resolución.
- **Decisión:** Usar History States (deep history) en estados críticos para permitir recovery sin perder progreso.
- **Consecuencias:**
  - ✅ Mejor experiencia de usuario (no reiniciar desde cero)
  - ✅ Reducción de tiempo de recovery
  - ✅ Resiliencia ante fallos transitorios
  - ⚠️ Complejidad de implementación de checkpoints
  - ⚠️ Requiere storage de estado histórico
  - ⚠️ Posible inconsistencia si checkpoint está corrupto

### 21.6. ADR-SM-UC05-006: Estados de Fallo Explícitos (Failed, EventPending, DLQ)

- **Estado**: ✅ Accepted
- **Contexto:** Los fallos no son excepciones raras; son parte normal del flujo que debe modelarse explícitamente.
- **Decisión:** Modelar 3 estados de fallo/recovery explícitos en lugar de manejar fallos como excepciones no modeladas.
- **Consecuencias:**
  - ✅ Todos los caminos de fallo documentados
  - ✅ Recovery strategies explícitas
  - ✅ Mejor debugging y monitoring
  - ⚠️ Diagrama más complejo
  - ⚠️ Requiere manejo de cada estado de fallo
  - ⚠️ Necesita alertas y dashboards para estados de fallo

### 21.7. ADR-SM-UC05-007: Estados de Escalado (Supervisor y Ethics Board)

- **Estado**: ✅ Accepted
- **Contexto:** Los casos complejos pueden requerir escalado a supervisor o Ethics Board, con tiempos de respuesta variables.
- **Decisión:** Modelar `EscalatingSupervisor` y `EscalatingEthicsBoard` como estados explícitos con timeouts específicos.
- **Consecuencias:**
  - ✅ Manejo explícito de casos complejos
  - ✅ Supervisión ética garantizada
  - ✅ Compliance con IEEE 7010, NIST AI RMF
  - ⚠️ Latencia variable (horas a semanas)
  - ⚠️ Requiere procesos de escalado claros
  - ⚠️ Necesita SLAs definidos

### 21.8. ADR-SM-UC05-008: Estados de ML Model con Ciclo de Vida Completo

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model tiene un ciclo de vida completo desde entrenamiento hasta obsolescencia, con estados intermedios críticos.
- **Decisión:** Modelar 7 estados del ML Model: `Entrenando`, `Validando`, `PendienteAprobacionEthics`, `Activo`, `Desactivado`, `Fallback`, `Obsoleto`.
- **Consecuencias:**
  - ✅ Ciclo de vida completo documentado
  - ✅ Transiciones explícitas y validadas
  - ✅ Fácil extensión a nuevos estados
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere sincronización con máquina del proceso
  - ⚠️ Necesita validación de invariantes

### 21.9. ADR-SM-UC05-009: Fallback Graceful como Estado Explícito

- **Estado**: ✅ Accepted
- **Contexto:** Cuando ML Model falla, el sistema debe continuar con reglas heurísticas sin bloquear la detección.
- **Decisión:** Modelar `FallbackHeuristico` como estado explícito con transiciones específicas.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de ML
  - ✅ Continuidad del servicio
  - ✅ Audit trail de fallbacks
  - ⚠️ Menor accuracy que ML
  - ⚠️ Requiere mantenimiento de reglas heurísticas
  - ⚠️ Necesita monitoreo de uso de fallback

### 21.10. ADR-SM-UC05-010: DeactivatingML como Estado de Emergencia

- **Estado**: ✅ Accepted
- **Contexto:** Si accuracy del ML cae por debajo de 0.80, el sistema debe desactivar ML automáticamente para proteger integridad.
- **Decisión:** Modelar `DeactivatingML` como estado de emergencia con notificaciones automáticas a ML Engineer y Ethics Board.
- **Consecuencias:**
  - ✅ Protección de integridad del sistema
  - ✅ Notificaciones automáticas a stakeholders
  - ✅ Compliance con ética en IA
  - ⚠️ Degradación de servicio
  - ⚠️ Requiere proceso de reactivación
  - ⚠️ Necesita monitoreo continuo de accuracy

---

## 22. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-UC05-001** | Deadlock en regiones ortogonales | 2 | 5 | 10 | Timeouts explícitos + circuit breakers | Architect |
| **RISK-SM-UC05-002** | History state corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SM-UC05-003** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |
| **RISK-SM-UC05-004** | Estado huérfano no alcanzable | 1 | 3 | 3 | Validación automática en CI/CD | Tech Lead |
| **RISK-SM-UC05-005** | Performance degradation en estado Sealing | 3 | 4 | 12 | Async sealing + buffer + retry | Crypto Lead |
| **RISK-SM-UC05-006** | ML Model accuracy cae por debajo de 0.80 | 3 | 5 | 15 | Monitoreo continuo + desactivación automática + fallback | ML Engineer |
| **RISK-SM-UC05-007** | Revisor no responde en timeout | 3 | 3 | 9 | Reasignación automática + escalado | Operations Lead |
| **RISK-SM-UC05-008** | Merge falla por inconsistencia | 2 | 5 | 10 | Validación previa + rollback automático | Architect |
| **RISK-SM-UC05-009** | Audit trail se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-SM-UC05-010** | Ethics Board no responde en timeout | 2 | 5 | 10 | Escalado automático + backup approvers | Ethics Lead |

---

## 23. Referencias Cruzadas

### 23.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-05) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-05) | Entidades y VOs |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | Integración bidireccional |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Máquina de estados global del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 23.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en estado Sealing |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad en estados |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, GDPR) |

### 23.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Extensiones de UML |
| **SCXML** | W3C | https://www.w3.org/TR/scxml/ | State Chart XML |
| **XState** | David Khourshid | https://xstate.js.org/ | State machines en JS |
| **Akka FSM** | Lightbend | https://doc.akka.io/ | FSM en Scala/Java |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 23.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 24. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de la máquina de estados con 3 máquinas (proceso + detección + ML Model), 22 estados del proceso, 12 estados de detección, 7 estados de ML Model, 55+ transiciones con guardas y efectos, 8 estados compuestos con sub-máquinas, 5 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 10 riesgos |

---

## 25. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados del DeteccionDuplicado en PlantUML (source code)
- **Anexo D:** Máquina de Estados del MLModel en PlantUML (source code)
- **Anexo E:** Matriz de Estados vs. Actividades (CSV)
- **Anexo F:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo G:** Tabla Completa de Transiciones (CSV)
- **Anexo H:** Performance Benchmarks por Estado
- **Anexo I:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, GDPR)
- **Anexo J:** Ethics Compliance Checklist (IEEE 7010, NIST AI RMF, GDPR Art. 22)
- **Anexo K:** Audit Trail Specification
- **Anexo L:** ML Lifecycle State Transitions
- **Anexo M:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo N:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo O:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo P:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo Q:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)
- **Anexo R:** IEEE 7010 Standard (https://standards.ieee.org/standard/7010-2021.html)
- **Anexo S:** NIST AI RMF (https://www.nist.gov/artificial-intelligence-risk-management-framework)
- **Anexo T:** GDPR Art. 22 - Automated Decision-Making (https://gdpr.eu/article-22)
- **Anexo U:** ISO 11784/11785 - Microchips de Animales
- **Anexo V:** UELN Standard (WAHO)
- **Anexo W:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo X:** Ley 14.346 - Bienestar Animal Argentina

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico de la detección y resolución de duplicados en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-05. Acceso obligatorio para Domain Architects, Tech Leads, ML Engineers, Ethics Board, Legal Counsel y desarrolladores.</i>
</div>