# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, QA Leads, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 State Machines, Harel Statecharts, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Máquina de Estados del Proceso de Importación (UC07)](#5-máquina-de-estados-del-proceso-de-importación-uc07)
- [6. Máquina de Estados de la Importación (Vista de Ciclo de Vida)](#6-máquina-de-estados-de-la-importación-vista-de-ciclo-de-vida)
- [7. Máquina de Estados del Batch](#7-máquina-de-estados-del-batch)
- [8. Máquina de Estados del Registro](#8-máquina-de-estados-del-registro)
- [9. Máquina de Estados del Job](#9-máquina-de-estados-del-job)
- [10. Máquina de Estados del Error](#10-máquina-de-estados-del-error)
- [11. Descripción Detallada de Estados del Proceso](#11-descripción-detallada-de-estados-del-proceso)
- [12. Descripción Detallada de Estados de Importación](#12-descripción-detallada-de-estados-de-importación)
- [13. Descripción Detallada de Estados de Batch](#13-descripción-detallada-de-estados-de-batch)
- [14. Descripción Detallada de Estados de Registro](#14-descripción-detallada-de-estados-de-registro)
- [15. Descripción Detallada de Estados de Job](#15-descripción-detallada-de-estados-de-job)
- [16. Descripción Detallada de Estados de Error](#16-descripción-detallada-de-estados-de-error)
- [17. Descripción Detallada de Transiciones](#17-descripción-detallada-de-transiciones)
- [18. Estados Compuestos y Sub-Máquinas](#18-estados-compuestos-y-sub-máquinas)
- [19. Regiones Ortogonales (Concurrencia)](#19-regiones-ortogonales-concurrencia)
- [20. Historias y Checkpoints](#20-historias-y-checkpoints)
- [21. Matriz de Estados vs. Actividades](#21-matriz-de-estados-vs-actividades)
- [22. Matriz de Estados vs. Requisitos](#22-matriz-de-estados-vs-requisitos)
- [23. Consideraciones de Concurrencia y Race Conditions](#23-consideraciones-de-concurrencia-y-race-conditions)
- [24. Consideraciones de Performance](#24-consideraciones-de-performance)
- [25. Consideraciones Regulatorias, de Compliance y Éticas](#25-consideraciones-regulatorias-de-compliance-y-éticas)
- [26. Trazabilidad](#26-trazabilidad)
- [27. ADRs de la Máquina de Estados](#27-adrs-de-la-máquina-de-estados)
- [28. Riesgos Específicos](#28-riesgos-específicos)
- [29. Referencias Cruzadas](#29-referencias-cruzadas)
- [30. Historial de Cambios](#30-historial-de-cambios)
- [31. Anexos](#31-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-07: Importación Masiva de Equinos Legacy** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de importación masiva** como los **ciclos de vida** de las entidades principales: Importacion, Batch, Registro, Job y Error, con énfasis en las particularidades únicas de este UC:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Procesamiento asíncrono** para grandes volúmenes con jobs en cola
- **Progreso en tiempo real** con dashboard interactivo
- **Rollback transaccional** en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Logs detallados** con estadísticas y reportes exportables
- **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
- **Fallback graceful** a validación manual, notificación diferida y asignación local
- **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM
- **Checkpointing** para recovery ante fallos
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Triple Perspectiva

Este documento aborda **seis máquinas de estados complementarias**:

1. **Máquina de Estados del Proceso de Importación (UC07)**: Modela el flujo interno del caso de uso, desde que se solicita la importación hasta que se completa la migración con todas las notificaciones regulatorias. Esta máquina tiene estados como `Idle`, `ValidatingAuth`, `ValidatingPerms`, `ValidatingFile`, `ParsingFile`, `ConfiguringMapping`, `ValidatingMapping`, `TransformingData`, `ValidatingData`, `DetectingDuplicates`, `ResolvingDuplicates`, `AssigningIDs`, `ProcessingAsync`, `PersistingBatch`, `RegisteringGenealogy`, `RegularizingEquinos`, `EmittingEvents`, `SealingEvents`, `NotifyingStakeholders`, `NotifyingSENASA`, `NotifyingStudBooks`, `GeneratingReport`, `HandlingFallbackManual`, `HandlingFallbackNotification`, `HandlingFallbackAssignment`, `Completed`, `Failed`, `EventPending`, `DLQ`.

2. **Máquina de Estados de la Importación (Vista de Ciclo de Vida)**: Modela cómo una importación específica evoluciona a través de su ciclo de vida, con estados únicos: `Iniciada`, `EnProgreso`, `Pausada`, `Completada`, `Fallida`, `Cancelada`, `Rollback`.

3. **Máquina de Estados del Batch**: Modela el ciclo de vida de un lote de procesamiento, con estados: `Pendiente`, `Procesando`, `Completado`, `Fallido`.

4. **Máquina de Estados del Registro**: Modela el ciclo de vida de un registro individual procesado, con estados: `Pendiente`, `Validado`, `Transformado`, `Duplicado`, `Importado`, `Error`, `Omitido`.

5. **Máquina de Estados del Job**: Modela el ciclo de vida de un job asíncrono, con estados: `Pendiente`, `Ejecutando`, `Completado`, `Fallido`, `Cancelado`.

6. **Máquina de Estados del Error**: Modela el ciclo de vida de un error detectado, con estados: `Detectado`, `EnAnálisis`, `Resuelto`, `Ignorado`, `Escalado`.

### 1.3. Particularidades de UMA-07 vs. UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Estado inicial** | — | NN | NN | Activo | Cualquiera (padres) | Cualquiera (padres) | **Archivo legacy** |
| **Operación principal** | Crear | Crear | Actualizar + Migrar | CRUD | Detect + Resolve | Create + Validate + Certify | **Bulk Import + Transform + Validate + Async Process** |
| **Estados del proceso** | 13 | 15 | 17 | 18 | 22 | 23 | **28** (+ ValidatingFile, ParsingFile, ConfiguringMapping, ValidatingMapping, TransformingData, DetectingDuplicates, ResolvingDuplicates, AssigningIDs, ProcessingAsync, PersistingBatch, RegisteringGenealogy, RegularizingEquinos, HandlingFallbackManual, HandlingFallbackNotification, HandlingFallbackAssignment) |
| **Estados de importación** | 1 (creado) | 0 | 1 (regularizado) | 6 (verificación) | 12 (detección) | 8 (ciclo de vida) | **7** (Iniciada, EnProgreso, Pausada, Completada, Fallida, Cancelada, Rollback) |
| **Estados de batch** | 0 | 0 | 0 | 0 | 0 | 0 | **4** (Pendiente, Procesando, Completado, Fallido) |
| **Estados de registro** | 0 | 0 | 0 | 0 | 0 | 0 | **7** (Pendiente, Validado, Transformado, Duplicado, Importado, Error, Omitido) |
| **Estados de job** | 0 | 0 | 0 | 0 | 0 | 0 | **5** (Pendiente, Ejecutando, Completado, Fallido, Cancelado) |
| **Estados de error** | 0 | 0 | 0 | 0 | 0 | 0 | **5** (Detectado, EnAnálisis, Resuelto, Ignorado, Escalado) |
| **Transiciones** | 28 | 32 | 38 | 40+ | 55+ | 70+ | **100+** |
| **Estados compuestos** | 3 | 4 | 5 | 6 | 8 | 10 | **12** (+ ValidatingFile, ParsingFile, TransformingData, DetectingDuplicates, ProcessingAsync, PersistingBatch, NotifyingStakeholders, NotifyingSENASA, NotifyingStudBooks, GeneratingReport, HandlingFallbackManual, HandlingFallbackNotification) |
| **Regiones ortogonales** | 2 | 3 | 4 | 4 | 5 | 6 | **8** (+ procesamiento paralelo de batches, notificaciones regulatorias en paralelo, validación multi-formato en paralelo) |
| **Multi-formato** | No | No | No | No | No | No | **Sí (core)** |
| **Async processing** | No | No | No | No | No | No | **Sí (core)** |
| **Data transformation** | No | No | No | No | No | No | **Sí (core)** |
| **Field mapping** | No | No | No | No | No | No | **Sí (core)** |
| **Rollback** | No | No | No | Sí | Sí | Sí | **Sí (transaccional completo)** |
| **Real-time progress** | No | No | No | No | No | No | **Sí (dashboard)** |
| **Dry-run mode** | No | No | No | No | No | No | **Sí** |
| **Custom transformation** | No | No | No | No | No | No | **Sí** |
| **Asisted resolution** | No | No | No | No | No | No | **Sí** |
| **Bidirectional Integration** | No | No | No | No | Sí | Sí | **Sí (UMA-03 + UMA-04 + UMA-05)** |
| **Fallback graceful** | No | No | Sí | Sí | Sí | Sí | **Sí (3 fallbacks)** |
| **Checkpointing** | No | No | No | No | No | No | **Sí** |
| **Legacy data protection** | No | No | No | No | No | No | **Sí (cifrado + audit)** |

### 1.4. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC07
2. **Documentar estados y transiciones** del proceso de importación masiva
3. **Modelar máquina de estados de la Importación** con 7 estados de ciclo de vida
4. **Modelar máquina de estados del Batch** con 4 estados
5. **Modelar máquina de estados del Registro** con 7 estados
6. **Modelar máquina de estados del Job** con 5 estados
7. **Modelar máquina de estados del Error** con 5 estados
8. **Especificar guardas y efectos** de cada transición
9. **Integrar con la máquina global** del ciclo de vida del equino
10. **Identificar estados compuestos** y regiones ortogonales
11. **Modelar concurrencia** con regiones ortogonales (procesamiento paralelo de batches, notificaciones regulatorias en paralelo)
12. **Servir como contrato** entre negocio, desarrollo, legal y compliance
13. **Facilitar la trazabilidad** desde requisitos hasta implementación
14. **Servir de base** para el diagrama de secuencia y robustez
15. **Identificar puntos de fallo** y estrategias de recovery
16. **Modelar procesamiento asíncrono** con jobs en cola
17. **Modelar rollback transaccional** como estrategia de recovery
18. **Modelar checkpointing** para recuperación ante fallos
19. **Modelar fallbacks graceful** (validación manual, notificación diferida, asignación local)
20. **Modelar protección especial** de datos legacy (GDPR Art. 25)

### 1.5. Alcance

Este documento cubre:

- ✅ **6 máquinas de estados**: Proceso de Importación + Importación (ciclo de vida) + Batch + Registro + Job + Error
- ✅ **28 estados** en la máquina del proceso de importación
- ✅ **7 estados** en la máquina de la Importación
- ✅ **4 estados** en la máquina del Batch
- ✅ **7 estados** en la máquina del Registro
- ✅ **5 estados** en la máquina del Job
- ✅ **5 estados** en la máquina del Error
- ✅ **100+ transiciones** con guardas y efectos documentados
- ✅ **12 estados compuestos** con sub-máquinas
- ✅ **8 regiones ortogonales** para concurrencia
- ✅ **Historias y checkpoints** para recovery
- ✅ **Matrices de trazabilidad** completas
- ✅ **Consideraciones de concurrencia** y race conditions
- ✅ **Consideraciones de performance** por estado
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **10 ADRs** específicos de la máquina de estados
- ✅ **15 riesgos** específicos

### 1.6. No Alcance

- ❌ Máquina de estados completa del EPIC (→ `02_Equine_Lifecycle_State_Model.md`)
- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)

### 1.7. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: flujos y reglas de negocio |
| `02_Use_Case_Diagram.md` (UMA-07) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-07) | **Complementa**: entidades y VOs |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | **Integración bidireccional**: validación de padres, detección duplicados, asignación IDs |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Referencia**: máquina global del equino |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de estados |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machines

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC07 |
|----------|--------------|-------------|
| **State** | Rectángulo redondeado | Estados del proceso, importación, batch, registro, job, error |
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

| Concepto | Descripción | Aplicación en UC07 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `ProcessingAsync` con sub-estados de batch |
| **Orthogonal Regions** | Concurrencia explícita | Procesamiento paralelo de batches, notificaciones regulatorias en paralelo |
| **History States** | Memoria de estado anterior | Recovery tras fallo de API externa |
| **Deferred Events** | Eventos pospuestos | Eventos de notificación diferida |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones de progreso |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC07-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC07-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC07-3** | **Reachability** | Todos los estados alcanzables de inicio |
| **SM-UC07-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC07-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC07-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC07-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC07-8** | **Entry/Exit Actions** | Acciones de entrada/salida explícitas |
| **SM-UC07-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC07-10** | **Traceability** | Cada estado trazable a requisitos |
| **SM-UC07-11** | **Migration-Aware** | Procesos de migración legacy modelados explícitamente |
| **SM-UC07-12** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing |
| **SM-UC07-13** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs en cola |
| **SM-UC07-14** | **Rollback-Aware** | Estrategias de recovery modeladas |
| **SM-UC07-15** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 |
| **SM-UC07-16** | **Privacy-Aware** | Protección de datos legacy (GDPR Art. 25) |
| **SM-UC07-17** | **Graceful Fallback** | Fallbacks graceful modelados |
| **SM-UC07-18** | **Bidirectional Integration** | Integración con UMA-03, UMA-04, UMA-05 |
| **SM-UC07-19** | **Dry-Run Support** | Modo de prueba sin persistir cambios |
| **SM-UC07-20** | **Custom Transformation** | Scripts configurables en sandbox |
| **SM-UC07-21** | **Checkpointing** | Recovery points para fallos |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `ProcessingAsync`, `ValidatingFile` |
| **Transición** | verbo + sustantivo | `procesarLote`, `validarArchivo` |
| **Evento** | sustantivo + verbo en pasado | `ImportacionIniciada`, `BatchCompletado` |
| **Guarda** | expresión booleana | `[archivo.formato == CSV]` |
| **Efecto** | verbo en infinitivo | `/ crear job de importación` |
| **Entry Action** | `entry / inicializar` | `entry / cargar archivo en memoria` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear progreso` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Estados de validación | `ValidatingAuth`, `ValidatingPerms`, `ValidatingFile`, `ValidatingMapping`, `ValidatingData` |
| **🟢 Verde** | Estados de éxito | `Completed`, `Completado`, `Importado`, `Verificado`, `Resuelto` |
| **🟠 Naranja** | Estados de espera/retry | `Pausada`, `Pendiente`, `EnAnálisis`, `Reintentando` |
| **🔴 Rojo** | Estados de fallo | `Failed`, `Fallido`, `Error`, `Omitido`, `Cancelado`, `Rollback` |
| **🟣 Morado** | Estados de procesamiento | `ProcessingAsync`, `Procesando`, `Transformado`, `Ejecutando` |
| **🟡 Amarillo** | Estados de notificación | `NotifyingStakeholders`, `NotifyingSENASA`, `NotifyingStudBooks` |
| **⚫ Negro** | Pseudostados | Initial, Final, History, Junction |
| **🟤 Marrón** | Estados de datos legacy | `ParsingFile`, `TransformingData`, `DetectingDuplicates` |
| **🔷 Cian** | Estados de integración | `RegisteringGenealogy`, `RegularizingEquinos`, `AssigningIDs` |

### 3.3. Anotaciones de Performance

Cada estado incluye:

```
[SLA: <target] [Avg Duration: Xms] [Timeout: Yms]
```

**Ejemplo:**

```
[SLA: <2000ms] [Avg: 1000ms] [Timeout: 3000ms]
```

### 3.4. Anotaciones Regulatorias y Éticas

Cada estado regulatorio/ético incluye:

```
[REG: Ley/Resolución] [ETH: GDPR Art. 25] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [ETH: GDPR Art. 25 - Legacy Data] [Compliance: Obligatorio]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del UC07 en la Máquina Global del EPIC

El UC07 opera sobre **datos legacy** y crea **nuevos equinos** en estado `NN` o `Activo` (según contexto). Es el **puente de migración** entre sistemas legacy y el ecosistema HAYATE.

```plantuml
@startuml UC07_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC07 en la Máquina de Estados Global (疾風)

rectangle "🐎 Máquina Global del Equino" {
    state "NN" as NN
    state "Activo" as Activo
    state "En_Rescate" as Rescate
    state "En_Rehabilitacion" as Rehab
    state "Adoptado" as Adoptado
    state "Retirado" as Retirado
    state "Fallecido" as Fallecido
    state "NoRegularizado" as NoReg
}

[*] --> NN : "UC02: Registrar Equino NN"
[*] --> Activo : "UC01: Registrar Equino Identificado"
[*] --> NN : "UC07: Importación Masiva Legacy\n(equinos sin regularizar)"

NN --> Activo : "UC03: Regularizar Identidad"
NN --> Fallecido : "UC18: Fallecimiento\n(sin regularizar)"

Activo --> Rescate : "UC18: Transición a Rescate"
Activo --> Retirado : "UC18: Transición a Retiro"
Activo --> Fallecido : "UC18: Fallecimiento Natural"

Rescate --> Rehab : "UC18"
Rehab --> Activo : "UC18"
Rehab --> Adoptado : "UC18"
Adoptado --> Activo : "UC18 (retorno)"
Retirado --> Fallecido : "UC18"
Fallecido --> [*]

note right of UC07
  **UC07: Importación Masiva Legacy**
  - Crea nuevos equinos desde datos legacy
  - Los equinos nacen en estado NN
  - Requiere regularización posterior (UC03)
  - Integra con UMA-03, UMA-04, UMA-05
end note

note right of NN
  **UC07 usa datos legacy como entrada:**
  - Archivos CSV/Excel/JSON/XML
  - Mapeo configurable de campos
  - Transformación al esquema HAYATE
  - Los equinos importados quedan en NN
  - Requieren regularización posterior
end note

@enduml
```

### 4.2. Diferencias entre Máquina de UC07 y Máquina Global

| Aspecto | Máquina de UC07 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de importación masiva (minutos a horas) | Ciclo de vida completo (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a horas (según volumen) | Años |
| **Actores** | DMS, Admin, KIZUSHI, SHUGO, UMA-03/04/05, SENASA, Stud Books | Múltiples actores y sistemas |
| **Transiciones** | 100+ | 14 |
| **Estados** | 28 (proceso) + 7 (importación) + 4 (batch) + 7 (registro) + 5 (job) + 5 (error) = 56 | 7 |
| **Propósito** | Validar importación masiva exitosa | Gestionar ciclo de vida |
| **Multi-formato** | Sí (CSV, Excel, JSON, XML, legacy) | No |
| **Async processing** | Sí (jobs en cola) | No |
| **Data transformation** | Sí (legacy → HAYATE) | No |
| **Field mapping** | Sí (configurable) | No |
| **Rollback** | Sí (transaccional completo) | No |
| **Checkpointing** | Sí (recovery points) | No |
| **Fallback graceful** | Sí (3 fallbacks) | No |
| **Bidirectional Integration** | Sí (UMA-03 + UMA-04 + UMA-05) | No |
| **Legacy data protection** | Sí (cifrado + audit) | No |

---

## 5. Máquina de Estados del Proceso de Importación (UC07)

### 5.1. Diagrama Principal

```plantuml
@startuml UC07_State_Machine_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Máquina de Estados del Proceso de Importación — UC07: Importación Masiva Legacy (疾風)

[*] --> Idle : "Trigger desde UI\n(DMS/Admin)"

state Idle {
    entry / inicializar contexto de importación
    do / esperar trigger
    exit / validar permisos
}

Idle --> ValidatingAuth : "trigger recibido\n/ validar autenticación"

state ValidatingAuth {
    entry / validar token con SHUGO
    do / introspect JWT
    exit / retornar resultado
}

ValidatingAuth --> ValidatingPerms : "token válido\n/ validar permisos"
ValidatingAuth --> Failed : "token inválido\n/ retornar 401"

state ValidatingPerms {
    entry / validar permisos con SHUGO
    do / evaluar políticas OPA
    exit / retornar resultado
}

ValidatingPerms --> ValidatingFile : "permisos OK\n/ validar archivo"
ValidatingPerms --> Failed : "permisos insuficientes\n/ retornar 403"

state ValidatingFile {
    entry / validar formato y tamaño
    do / calcular checksum SHA-256
    exit / retornar resultado
}

ValidatingFile --> ParsingFile : "archivo válido\n/ parsear archivo"
ValidatingFile --> Failed : "archivo inválido\n/ retornar 400"

state ParsingFile {
    entry / seleccionar parser según formato
    do / extraer datos estructurados
    exit / retornar datos parseados
}

ParsingFile --> ConfiguringMapping : "datos extraídos\n/ configurar mapeo"
ParsingFile --> Failed : "error de parsing\n/ retornar 400"

state ConfiguringMapping {
    entry / aplicar mapeo de campos
    do / validar mapeo configurado
    exit / retornar mapeo validado
}

ConfiguringMapping --> TransformingData : "mapeo válido\n/ transformar datos"
ConfiguringMapping --> Failed : "mapeo inválido\n/ retornar 400"

state TransformingData {
    state "Aplicar Transformación Base" as TransBase
    state "Aplicar Transformación Custom" as TransCustom
    
    TransBase -[*]-> Transformando
    Transformando --> Transformado
    Transformado -[*]->
    
    TransCustom -[*]-> TransformandoCustom
    TransformandoCustom --> TransformadoCustom
    TransformadoCustom -[*]->
}

TransformingData --> ValidatingData : "datos transformados\n/ validar datos"
TransformingData --> Failed : "error de transformación\n/ retornar 400"

state ValidatingData {
    entry / validar estructura, tipos, rangos
    do / validar unicidad de datos críticos
    exit / retornar resultado
}

ValidatingData --> DetectingDuplicates : "datos válidos\n/ detectar duplicados"
ValidatingData --> Failed : "datos inválidos\n/ retornar 400"

state DetectingDuplicates {
    entry / integrar con UMA-05
    do / detectar duplicados en bulk
    exit / retornar resultado
}

DetectingDuplicates --> ResolvingDuplicates : "duplicados detectados\n< 50%\n/ resolver duplicados"
DetectingDuplicates --> AssigningIDs : "sin duplicados\n/ asignar IDs"
DetectingDuplicates --> Paused : "duplicados detectados\n> 50%\n/ pausar importación"

state ResolvingDuplicates {
    entry / mostrar lista de duplicados
    do / esperar resolución manual
    exit / retornar duplicados resueltos
}

ResolvingDuplicates --> AssigningIDs : "duplicados resueltos\n/ asignar IDs"
ResolvingDuplicates --> Paused : "resolución fallida\n/ pausar importación"

state Paused {
    entry / pausar procesamiento
    do / esperar intervención manual
    exit / reanudar o cancelar
}

Paused --> AssigningIDs : "intervención manual completada\n/ reanudar"
Paused --> Cancelled : "cancelación solicitada\n/ cancelar"

state AssigningIDs {
    entry / integrar con UMA-04
    do / asignar UELN, DID, código caso
    exit / retornar IDs asignados
}

AssigningIDs --> ProcessingAsync : "IDs asignados\n/ procesar asíncronamente"
AssigningIDs --> HandlingFallbackAssignment : "UMA-04 no disponible\n/ activar fallback"

state HandlingFallbackAssignment {
    entry / asignar IDs localmente
    do / marcar para sincronización posterior
    exit / retornar IDs locales
}

HandlingFallbackAssignment --> ProcessingAsync : "IDs locales asignados\n/ continuar"

state ProcessingAsync {
    state "Procesar Lote 1" as Lote1
    state "Procesar Lote 2" as Lote2
    state "Procesar Lote N" as LoteN
    
    Lote1 -[*]-> ProcesandoLote1
    ProcesandoLote1 --> Lote1Completado
    Lote1Completado -[*]->
    
    Lote2 -[*]-> ProcesandoLote2
    ProcesandoLote2 --> Lote2Completado
    Lote2Completado -[*]->
    
    LoteN -[*]-> ProcesandoLoteN
    ProcesandoLoteN --> LoteNCompletado
    LoteNCompletado -[*]->
}

ProcessingAsync --> PersistingBatch : "todos los lotes procesados\n/ persistir en BD"
ProcessingAsync --> EventPending : "error crítico\n/ bufferizar"

state PersistingBatch {
    entry / crear transacción ACID
    do / persistir registros en BD
    exit / retornar resultado
}

PersistingBatch --> RegisteringGenealogy : "registros persistidos\n/ registrar genealogía"
PersistingBatch --> Failed : "error de BD\n/ ejecutar rollback"

state RegisteringGenealogy {
    entry / integrar con UMA-11
    do / registrar relaciones padre-madre-hijo
    exit / retornar resultado
}

RegisteringGenealogy --> RegularizingEquinos : "genealogía registrada\n/ marcar para regularización"
RegisteringGenealogy --> EventPending : "UMA-11 no disponible\n/ bufferizar"

state RegularizingEquinos {
    entry / integrar con UMA-03
    do / marcar equinos para regularización
    exit / retornar resultado
}

RegularizingEquinos --> EmittingEvents : "equinos marcados\n/ emitir eventos"
RegularizingEquinos --> EventPending : "UMA-03 no disponible\n/ bufferizar"

state EmittingEvents {
    entry / crear CloudEvents
    do / publicar ImportacionCompletada
    do / publicar IdentificadorAsignado
    do / publicar DuplicadoDetectado
    exit / confirmar publicación
}

EmittingEvents --> SealingEvents : "eventos emitidos\n/ sellar con PQC"
EmittingEvents --> EventPending : "Kafka falla\n/ bufferizar"

state SealingEvents {
    entry / calcular hash SHA-512
    do / firmar con Ed25519
    do / firmar con ML-DSA-65
    do / obtener timestamp RFC 3161
    do / crear LTV Archive
    do / almacenar en WORM
    exit / retornar referencia
}

SealingEvents --> NotifyingStakeholders : "sellado OK\n/ notificar stakeholders"
SealingEvents --> EventPending : "KIZUSHI falla\n/ bufferizar"

state NotifyingStakeholders {
    state "Notificar al DMS" as NotifDMS
    state "Notificar al Admin" as NotifAdmin
    
    NotifDMS -[*]-> Enviando
    Enviando --> Confirmado
    Confirmado -[*]->
    
    NotifAdmin -[*]-> Enviando
    Enviando --> Confirmado
    Confirmado -[*]->
}

NotifyingStakeholders --> NotifyingSENASA : "stakeholders notificados\n/ notificar SENASA"

state NotifyingSENASA {
    entry / notificar importación a SENASA
    do / enviar datos oficiales
    exit / retornar resultado
}

NotifyingSENASA --> NotifyingStudBooks : "SENASA notificado\n/ notificar stud books"
NotifyingSENASA --> HandlingFallbackNotification : "SENASA no disponible\n/ activar fallback"

state HandlingFallbackNotification {
    entry / crear job de notificación diferida
    do / bufferizar notificación
    do / programar reintentos
    exit / retornar job creado
}

HandlingFallbackNotification --> NotifyingStudBooks : "job creado\n/ continuar"

state NotifyingStudBooks {
    entry / notificar importación a stud books
    do / enviar datos genealógicos
    exit / retornar resultado
}

NotifyingStudBooks --> GeneratingReport : "stud books notificados\n/ generar reporte"
NotifyingStudBooks --> EventPending : "stud books no disponibles\n/ bufferizar"

state GeneratingReport {
    entry / calcular estadísticas
    do / generar reporte estadístico
    do / exportar en JSON/PDF
    exit / retornar reporte
}

GeneratingReport --> Completed : "reporte generado\n/ retornar resultado"
GeneratingReport --> Failed : "error generando reporte\n/ retornar error"

state Completed {
    entry / retornar HTTP 200 OK
    do / notificar a actor
    do / incrementar métricas
    do / loguear en KIZUSHI
    exit / limpiar contexto
}

Completed --> [*] : "flujo exitoso"

state Failed {
    entry / loguear error
    do / retornar código HTTP
    exit / limpiar contexto
}

Failed --> [*] : "flujo fallido"

state Cancelled {
    entry / loguear cancelación
    do / retornar código HTTP
    exit / limpiar contexto
}

Cancelled --> [*] : "flujo cancelado"

state EventPending {
    entry / bufferizar evento
    do / retry con backoff
    exit / alertar SRE
}

EventPending --> Completed : "retry exitoso\n/ retornar 202"
EventPending --> DLQ : "3 retries fallan\n/ enviar a DLQ"

state DLQ {
    entry / enviar a Dead Letter Queue
    do / alertar a SRE
    exit / esperar intervención manual
}

DLQ --> [*] : "requiere intervención"

note right of ProcessingAsync
  **Regiones Ortogonales:**
  - Procesar Lote 1
  - Procesar Lote 2
  - Procesar Lote N
  Ejecución en paralelo
end note

note right of NotifyingStakeholders
  **Regiones Ortogonales:**
  - Notificar al DMS
  - Notificar al Admin
  Ejecución en paralelo
end note

note right of TransformingData
  **Regiones Ortogonales:**
  - Transformación Base
  - Transformación Custom
  Ejecución en paralelo (si aplica)
end note

note right of SealingEvents
  **Sellado Criptográfico:**
  - SHA-512 hash
  - Ed25519 signature
  - ML-DSA-65 signature
  - RFC 3161 timestamp
  - RFC 3126 LTV Archive
end note

@enduml
```

### 5.2. Resumen de la Máquina de Estados del Proceso

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 28 |
| **Estados simples** | 16 |
| **Estados compuestos** | 12 (ValidatingFile, ParsingFile, ConfiguringMapping, TransformingData, ValidatingData, DetectingDuplicates, ResolvingDuplicates, AssigningIDs, ProcessingAsync, PersistingBatch, NotifyingStakeholders, NotifyingSENASA) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 100+ |
| **Transiciones con guardas** | 60 |
| **Transiciones con efectos** | 100+ |
| **Entry actions** | 28 |
| **Exit actions** | 28 |
| **Do activities** | 70+ |
| **Regiones ortogonales** | 8 |
| **Duración total estimada (p50)** | Variable (depende del volumen) |
| **Duración total estimada (p95)** | < 2000ms por 1000 registros |
| **Duración total estimada (p99)** | < 3500ms por 1000 registros |

---

## 6. Máquina de Estados de la Importación (Vista de Ciclo de Vida)

### 6.1. Diagrama de Estados de la Importación

```plantuml
@startuml UC07_Importacion_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados de la Importación — Vista de Ciclo de Vida (疾風)

[*] --> Iniciada : "UC07: Inicio de importación\n(creación inicial)"

Iniciada --> EnProgreso : "UC07: Job asíncrono\ninicia procesamiento"

EnProgreso --> Pausada : "UC07: Duplicados > 50%\nO solicitud manual"
EnProgreso --> Completada : "UC07: Todos los lotes\nprocesados exitosamente"
EnProgreso --> Fallida : "UC07: Error crítico\nirrecuperable"
EnProgreso --> Cancelada : "UC07: Cancelación\nsolicitada por Admin"
EnProgreso --> Rollback : "UC07: Error crítico\nrequiere reversión"

Pausada --> EnProgreso : "UC07: Intervención manual\ncompletada\n/ reanudar"
Pausada --> Cancelada : "UC07: Cancelación\nsolicitada"

Rollback --> Fallida : "UC07: Rollback completado\n/ marcar como fallida"
Rollback --> Iniciada : "UC07: Rollback completado\n/ reiniciar importación"

Completada --> [*] : "Estado final\n(importación exitosa)"
Fallida --> [*] : "Estado final\n(importación fallida)"
Cancelada --> [*] : "Estado final\n(importación cancelada)"

note right of Iniciada
  **Estado Inicial:**
  - Importación creada
  - Archivo subido
  - Mapeo configurado
  - Job programado
end note

note right of EnProgreso
  **Importación en Proceso:**
  - Lotes siendo procesados
  - Progreso actualizado
  - Dashboard activo
  - Checkpoints guardados
end note

note right of Pausada
  **Importación Pausada:**
  - Duplicados > 50%
  - O solicitud manual
  - Esperando intervención
  - Estado preservado
end note

note right of Completada
  **Importación Completada:**
  - Todos los lotes procesados
  - Reporte generado
  - Notificaciones enviadas
  - Audit trail completo
end note

note right of Fallida
  **Importación Fallida:**
  - Error crítico irrecuperable
  - Rollback ejecutado (si aplica)
  - Audit trail preservado
  - Notificación de fallo
end note

note right of Cancelada
  **Importación Cancelada:**
  - Cancelación solicitada
  - Procesamiento detenido
  - Estado preservado
  - Audit trail preservado
end note

note right of Rollback
  **Rollback en Ejecución:**
  - Error crítico detectado
  - Reversión en progreso
  - Transacción ACID
  - Checkpoint cargado
end note

@enduml
```

### 6.2. Descripción de Estados de la Importación

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Iniciada** | Importación creada con archivo y configuración | Trigger de inicio | EnProgreso | Segundos |
| **EnProgreso** | Importación en proceso de ejecución | Inicio de job | Pausada, Completada, Fallida, Cancelada, Rollback | Minutos a horas |
| **Pausada** | Importación pausada esperando intervención | Duplicados > 50% o solicitud manual | EnProgreso, Cancelada | Variable |
| **Completada** | Importación completada exitosamente | Todos los lotes procesados | — (estado final) | Permanente |
| **Fallida** | Importación fallida con error crítico | Error irrecuperable | — (estado final) | Permanente |
| **Cancelada** | Importación cancelada por el usuario | Solicitud de cancelación | — (estado final) | Permanente |
| **Rollback** | Rollback en ejecución | Error crítico con rollback habilitado | Fallida, Iniciada | Minutos |

### 6.3. Transiciones de la Importación

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Iniciada` | Trigger de inicio | — | Crear registro en importaciones |
| `Iniciada → EnProgreso` | Inicio de job | `[job programado]` | Iniciar procesamiento |
| `EnProgreso → Pausada` | Duplicados > 50% | `[duplicados > 50%]` | Pausar procesamiento |
| `EnProgreso → Completada` | Todos los lotes procesados | `[todos los lotes OK]` | Marcar como completada |
| `EnProgreso → Fallida` | Error crítico | `[error crítico]` | Marcar como fallida |
| `EnProgreso → Cancelada` | Solicitud de cancelación | `[cancelación solicitada]` | Marcar como cancelada |
| `EnProgreso → Rollback` | Error crítico con rollback | `[rollback habilitado]` | Iniciar rollback |
| `Pausada → EnProgreso` | Intervención manual completada | `[intervención OK]` | Reanudar procesamiento |
| `Pausada → Cancelada` | Solicitud de cancelación | `[cancelación solicitada]` | Marcar como cancelada |
| `Rollback → Fallida` | Rollback completado | `[rollback OK]` | Marcar como fallida |
| `Rollback → Iniciada` | Rollback completado | `[rollback OK]` | Reiniciar importación |

### 6.4. Invariantes de la Máquina de la Importación

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-IMP-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `Importacion.esTransicionValida()` |
| **INV-IMP-002** | Estados finales son terminales | No hay transiciones salientes de Completada, Fallida, Cancelada | `estado in [Completada, Fallida, Cancelada] → no tiene transiciones` |
| **INV-IMP-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-IMP-004** | Job único en progreso | Solo un job puede estar en estado Ejecutando | `jobs.filter(j => j.estado == Ejecutando).length <= 1` |
| **INV-IMP-005** | Checkpoint válido | Si estado es EnProgreso, debe existir checkpoint | `estado == EnProgreso → checkpoint != null` |
| **INV-IMP-006** | Rollback atómico | Si estado es Rollback, debe haber transacción ACID | `estado == Rollback → transaccionACID != null` |
| **INV-IMP-007** | Cancelación autorizada | Solo actores autorizados pueden cancelar | `actor tiene permiso uma:importacion:cancel` |
| **INV-IMP-008** | Audit trail inmutable | Todas las transiciones deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |
| **INV-IMP-009** | Progreso consistente | El progreso debe ser consistente con los lotes procesados | `progreso == lotesCompletados / totalLotes` |
| **INV-IMP-010** | Estadísticas completas | Si estado es Completada, estadísticas deben estar completas | `estado == Completada → estadisticas.completas()` |

---

## 7. Máquina de Estados del Batch

### 7.1. Diagrama de Estados del Batch

```plantuml
@startuml UC07_Batch_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del Batch (疾風)

[*] --> Pendiente : "UC07: Crear batch\nal iniciar importación"

Pendiente --> Procesando : "UC07: Job scheduler\ninicia procesamiento"

Procesando --> Completado : "UC07: Todos los registros\ndel batch procesados"
Procesando --> Fallido : "UC07: Error crítico\nen procesamiento"

Completado --> [*] : "Estado final\n(batch completado)"
Fallido --> [*] : "Estado final\n(batch fallido)"

note right of Pendiente
  **Estado Inicial:**
  - Batch creado
  - Registros asignados
  - Esperando procesamiento
end note

note right of Procesando
  **Batch en Proceso:**
  - Registros siendo procesados
  - Checkpoint actualizado
  - Progreso reportado
end note

note right of Completado
  **Batch Completado:**
  - Todos los registros procesados
  - Estadísticas calculadas
  - Audit trail firmado
end note

note right of Fallido
  **Batch Fallido:**
  - Error crítico detectado
  - Rollback ejecutado
  - Error logueado
end note

@enduml
```

### 7.2. Descripción de Estados del Batch

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Pendiente** | Batch creado esperando procesamiento | Creación de batch | Procesando | Segundos |
| **Procesando** | Batch en proceso de ejecución | Inicio de job | Completado, Fallido | Segundos a minutos |
| **Completado** | Batch procesado exitosamente | Todos los registros procesados | — (estado final) | Permanente |
| **Fallido** | Batch fallido con error crítico | Error crítico | — (estado final) | Permanente |

### 7.3. Transiciones del Batch

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Pendiente` | Crear batch | — | Crear registro en importacion_batches |
| `Pendiente → Procesando` | Inicio de job | `[job iniciado]` | Iniciar procesamiento |
| `Procesando → Completado` | Todos los registros procesados | `[todos OK]` | Actualizar estado |
| `Procesando → Fallido` | Error crítico | `[error crítico]` | Ejecutar rollback |

### 7.4. Invariantes de la Máquina del Batch

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-BATCH-001** | Transiciones válidas | Solo transiciones permitidas | `Batch.esTransicionValida()` |
| **INV-BATCH-002** | Estados finales son terminales | No hay transiciones salientes de Completado o Fallido | `estado in [Completado, Fallido] → no tiene transiciones` |
| **INV-BATCH-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-BATCH-004** | Checkpoint si procesando | Si estado es Procesando, checkpoint debe existir | `estado == Procesando → checkpoint != null` |
| **INV-BATCH-005** | Tamaño de lote válido | Tamaño de lote debe ser > 0 y <= 10000 | `tamañoLote > 0 AND tamañoLote <= 10000` |

---

## 8. Máquina de Estados del Registro

### 8.1. Diagrama de Estados del Registro

```plantuml
@startuml UC07_Registro_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del Registro (疾風)

[*] --> Pendiente : "UC07: Registro creado\ndesde archivo legacy"

Pendiente --> Validado : "UC07: Validación\nde datos exitosa"
Pendiente --> Error : "UC07: Error de\nvalidación detectado"

Validado --> Transformado : "UC07: Transformación\nde datos completada"
Validado --> Error : "UC07: Error de\ntransformación"

Transformado --> Duplicado : "UMA-05: Duplicado\ndetectado"
Transformado --> Importado : "UC07: Registro\nimportado exitosamente"
Transformado --> Error : "UC07: Error de\npersistencia"
Transformado --> Omitido : "UC07: Registro\nomitido (modo incremental)"

Duplicado --> Importado : "UC07: Duplicado\nresuelto manualmente"
Duplicado --> Error : "UC07: Error en\nresolución de duplicado"

Importado --> [*] : "Estado final\n(registro importado)"
Error --> [*] : "Estado final\n(registro con error)"
Omitido --> [*] : "Estado final\n(registro omitido)"

note right of Pendiente
  **Estado Inicial:**
  - Registro creado
  - Datos legacy cargados
  - Esperando validación
end note

note right of Validado
  **Registro Validado:**
  - Datos validados
  - Estructura OK
  - Tipos OK
  - Rangos OK
end note

note right of Transformado
  **Registro Transformado:**
  - Datos transformados
  - Mapeo aplicado
  - Transformación custom (si aplica)
end note

note right of Duplicado
  **Registro Duplicado:**
  - Duplicado detectado por UMA-05
  - Esperando resolución manual
  - Score de similitud calculado
end note

note right of Importado
  **Registro Importado:**
  - Equino creado
  - IDs asignados
  - Genealogía registrada
  - Notificaciones enviadas
end note

note right of Error
  **Registro con Error:**
  - Error detectado
  - Tipo de error clasificado
  - Prioridad asignada
  - Requiere intervención
end note

note right of Omitido
  **Registro Omitido:**
  - Modo incremental
  - Registro ya existente
  - No requiere procesamiento
end note

@enduml
```

### 8.2. Descripción de Estados del Registro

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Pendiente** | Registro creado esperando validación | Creación de registro | Validado, Error | Milisegundos |
| **Validado** | Registro validado exitosamente | Validación completada | Transformado, Error | Milisegundos |
| **Transformado** | Registro transformado al esquema HAYATE | Transformación completada | Duplicado, Importado, Error, Omitido | Milisegundos |
| **Duplicado** | Duplicado detectado por UMA-05 | UMA-05 detecta duplicado | Importado, Error | Variable (depende de resolución manual) |
| **Importado** | Registro importado exitosamente | Importación completada | — (estado final) | Permanente |
| **Error** | Registro con error | Error detectado | — (estado final) | Permanente |
| **Omitido** | Registro omitido (modo incremental) | Registro ya existente | — (estado final) | Permanente |

### 8.3. Transiciones del Registro

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Pendiente` | Crear registro | — | Crear registro en importacion_registros |
| `Pendiente → Validado` | Validación completada | `[validación OK]` | Actualizar estado |
| `Pendiente → Error` | Error de validación | `[validación falla]` | Actualizar estado |
| `Validado → Transformado` | Transformación completada | `[transformación OK]` | Actualizar estado |
| `Validado → Error` | Error de transformación | `[transformación falla]` | Actualizar estado |
| `Transformado → Duplicado` | UMA-05 detecta duplicado | `[UMA05.detectaDuplicado]` | Actualizar estado |
| `Transformado → Importado` | Importación completada | `[importación OK]` | Actualizar estado |
| `Transformado → Error` | Error de persistencia | `[persistencia falla]` | Actualizar estado |
| `Transformado → Omitido` | Modo incremental | `[modo incremental AND ya existe]` | Actualizar estado |
| `Duplicado → Importado` | Duplicado resuelto | `[resolución OK]` | Actualizar estado |
| `Duplicado → Error` | Error en resolución | `[resolución falla]` | Actualizar estado |

### 8.4. Invariantes de la Máquina del Registro

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-REG-001** | Transiciones válidas | Solo transiciones permitidas | `Registro.esTransicionValida()` |
| **INV-REG-002** | Estados finales son terminales | No hay transiciones salientes de Importado, Error, Omitido | `estado in [Importado, Error, Omitido] → no tiene transiciones` |
| **INV-REG-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-REG-004** | Datos legacy presentes | Todo registro debe tener datos legacy | `datosLegacy != null` |
| **INV-REG-005** | Datos transformados si transformado | Si estado es Transformado, datos transformados deben existir | `estado in [Transformado, Duplicado, Importado] → datosTransformados != null` |
| **INV-REG-006** | Duplicado detectado si estado Duplicado | Si estado es Duplicado, duplicado debe estar detectado | `estado == Duplicado → duplicadoDetectado != null` |
| **INV-REG-007** | Resolución si duplicado resuelto | Si estado es Importado y venía de Duplicado, resolución debe existir | `estado == Importado AND previousEstado == Duplicado → resolucionDuplicado != null` |
| **INV-REG-008** | Error si estado Error | Si estado es Error, error debe estar registrado | `estado == Error → error != null` |
| **INV-REG-009** | Equino si estado Importado | Si estado es Importado, equino debe estar creado | `estado == Importado → equinoImportadoId != null` |
| **INV-REG-010** | Audit trail firmado | Todas las transiciones deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |

---

## 9. Máquina de Estados del Job

### 9.1. Diagrama de Estados del Job

```plantuml
@startuml UC07_Job_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del Job (疾風)

[*] --> Pendiente : "UC07: Job programado\npara procesamiento"

Pendiente --> Ejecutando : "Job Scheduler\ninicia ejecución"

Ejecutando --> Completado : "UC07: Job completado\nexitosamente"
Ejecutando --> Fallido : "UC07: Job falló\ncon error"
Ejecutando --> Pendiente : "UC07: Job reintentará\n(después de backoff)"

Fallido --> Pendiente : "UC07: Reintento\nprogramado"
Fallido --> Cancelado : "UC07: Job cancelado\npor Admin"

Completado --> [*] : "Estado final\n(job completado)"
Cancelado --> [*] : "Estado final\n(job cancelado)"

note right of Pendiente
  **Estado Inicial:**
  - Job programado
  - Esperando ejecución
  - Retry count = 0
end note

note right of Ejecutando
  **Job en Ejecución:**
  - Procesamiento en curso
  - Checkpoint actualizado
  - Progreso reportado
end note

note right of Completado
  **Job Completado:**
  - Procesamiento exitoso
  - Resultados persistidos
  - Audit trail firmado
end note

note right of Fallido
  **Job Fallido:**
  - Error detectado
  - Retry count incrementado
  - Esperando reintento o cancelación
end note

note right of Cancelado
  **Job Cancelado:**
  - Cancelación solicitada
  - Procesamiento detenido
  - Audit trail preservado
end note

@enduml
```

### 9.2. Descripción de Estados del Job

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Pendiente** | Job programado esperando ejecución | Programación de job | Ejecutando | Segundos a minutos |
| **Ejecutando** | Job en proceso de ejecución | Inicio de ejecución | Completado, Fallido, Pendiente | Segundos a horas |
| **Completado** | Job completado exitosamente | Ejecución exitosa | — (estado final) | Permanente |
| **Fallido** | Job fallido con error | Error detectado | Pendiente, Cancelado | Variable |
| **Cancelado** | Job cancelado por el usuario | Solicitud de cancelación | — (estado final) | Permanente |

### 9.3. Transiciones del Job

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Pendiente` | Programar job | — | Crear registro en jobs |
| `Pendiente → Ejecutando` | Inicio de ejecución | `[job iniciado]` | Iniciar procesamiento |
| `Ejecutando → Completado` | Ejecución exitosa | `[ejecución OK]` | Actualizar estado |
| `Ejecutando → Fallido` | Error detectado | `[error detectado]` | Actualizar estado |
| `Ejecutando → Pendiente` | Reintento programado | `[reintento < max]` | Actualizar estado |
| `Fallido → Pendiente` | Reintento programado | `[reintento < max]` | Actualizar estado |
| `Fallido → Cancelado` | Cancelación solicitada | `[cancelación solicitada]` | Actualizar estado |

### 9.4. Invariantes de la Máquina del Job

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-JOB-001** | Transiciones válidas | Solo transiciones permitidas | `Job.esTransicionValida()` |
| **INV-JOB-002** | Estados finales son terminales | No hay transiciones salientes de Completado o Cancelado | `estado in [Completado, Cancelado] → no tiene transiciones` |
| **INV-JOB-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-JOB-004** | Retry count válido | Retry count debe ser >= 0 y <= max retries | `reintentos >= 0 AND reintentos <= maxReintentos` |
| **INV-JOB-005** | Fecha próxima reintento | Si estado es Pendiente y reintentos > 0, próxima ejecución debe existir | `estado == Pendiente AND reintentos > 0 → proximaEjecucion != null` |
| **INV-JOB-006** | Error si fallido | Si estado es Fallido, error debe estar registrado | `estado == Fallido → ultimoError != null` |
| **INV-JOB-007** | Audit trail firmado | Todas las transiciones deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |

---

## 10. Máquina de Estados del Error

### 10.1. Diagrama de Estados del Error

```plantuml
@startuml UC07_Error_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del Error (疾風)

[*] --> Detectado : "UC07: Error detectado\ndurante procesamiento"

Detectado --> EnAnálisis : "UC07: Error en análisis\npor DMS/Admin"

EnAnálisis --> Resuelto : "UC07: Error resuelto\nmanualmente"
EnAnálisis --> Ignorado : "UC07: Error ignorado\n(no crítico)"
EnAnálisis --> Escalado : "UC07: Error escalado\na SRE/Legal"

Resuelto --> [*] : "Estado final\n(error resuelto)"
Ignorado --> [*] : "Estado final\n(error ignorado)"
Escalado --> [*] : "Estado final\n(error escalado)"

note right of Detectado
  **Estado Inicial:**
  - Error detectado
  - Tipo clasificado
  - Prioridad asignada
  - Mensaje registrado
end note

note right of EnAnálisis
  **Error en Análisis:**
  - DMS/Admin revisando
  - Causa raíz identificada
  - Solución propuesta
end note

note right of Resuelto
  **Error Resuelto:**
  - Solución aplicada
  - Validación completada
  - Audit trail firmado
end note

note right of Ignorado
  **Error Ignorado:**
  - No crítico
  - Justificación registrada
  - Audit trail firmado
end note

note right of Escalado
  **Error Escalado:**
  - Escalado a SRE/Legal
  - Ticket creado
  - Audit trail firmado
end note

@enduml
```

### 10.2. Descripción de Estados del Error

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Detectado** | Error detectado durante procesamiento | Detección de error | EnAnálisis | Segundos |
| **EnAnálisis** | Error en análisis por DMS/Admin | Inicio de análisis | Resuelto, Ignorado, Escalado | Minutos a horas |
| **Resuelto** | Error resuelto manualmente | Resolución completada | — (estado final) | Permanente |
| **Ignorado** | Error ignorado (no crítico) | Decisión de ignorar | — (estado final) | Permanente |
| **Escalado** | Error escalado a SRE/Legal | Decisión de escalar | — (estado final) | Permanente |

### 10.3. Transiciones del Error

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Detectado` | Detección de error | — | Crear registro en importacion_errores |
| `Detectado → EnAnálisis` | Inicio de analysis | `[análisis iniciado]` | Actualizar estado |
|
| `EnAnális → Resuelto` | Resolución completada | `[resolución OK]` | Actualizar estado |
| `EnAnálisis → Ignorado` | Decisión de ignorar | `[no crítico]` | Actualizar estado |
| `EnAnálisis → Escalado` | Decisión de escalar | `[crítico]` | Actualizar estado |

### 10.4. Invariantes de la Máquina del Error

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-ERR-001** | Transiciones válidas | Solo transiciones permitidas | `Error.esTransicionValida()` |
| **INV-ERR-002** | Estados finales son terminales | No hay transiciones salientes de Resuelto, Ignorado, Escalado | `estado in [Resuelto, Ignorado, Escalado] → no tiene transiciones` |
| **INV-ERR-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-ERR-004** | Tipo clasificado | Todo error debe tener tipo clasificado | `tipoError != null` |
| **INV-ERR-005** | Prioridad asignada | Todo error debe tener prioridad asignada | `prioridad != null` |
| **INV-ERR-006** | Mensaje registrado | Todo error debe tener mensaje registrado | `mensaje.length > 0` |
| **INV-ERR-007** | Fecha resolución si resuelto | Si estado es Resuelto, fecha de resolución debe existir | `estado == Resuelto → fechaResolucion != null` |
| **INV-ERR-008** | Justificación si ignorado | Si estado es Ignorado, justificación debe existir | `estado == Ignorado → justificacion != null` |
| **INV-ERR-009** | Ticket si escalado | Si estado es Escalado, ticket debe existir | `estado == Escalado → ticketId != null` |
| **INV-ERR-010** | Audit trail firmado | Todas las transiciones deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |

---

## 11. Descripción Detallada de Estados del Proceso

### 11.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir trigger de importación |
| **Entry Action** | `inicializar contexto de importación` |
| **Do Activity** | `esperar trigger` |
| **Exit Action** | `validar permisos` |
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

### 11.2. Estado: ValidatingAuth

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-002` |
| **Nombre** | ValidatingAuth |
| **Tipo** | Estado simple |
| **Descripción** | Validación de autenticación del actor con SHUGO |
| **Entry Action** | `validar token con SHUGO KAGI` |
| **Do Activity** | `introspect JWT` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-029 |
| **RNFs Relacionados** | RNF-029 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-003 | `token válido` | `[JWT válido AND no expirado]` | `/ validar permisos` | ValidatingPerms |
| T-004 | `token inválido` | `[JWT inválido OR expirado]` | `/ retornar 401` | Failed |

---

### 11.3. Estado: ValidatingPerms

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-003` |
| **Nombre** | ValidatingPerms |
| **Tipo** | Estado simple |
| **Descripción** | Validación de permisos del actor con SHUGO |
| **Entry Action** | `validar permisos con SHUGO TORII` |
| **Do Activity** | `evaluar políticas OPA` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-030 |
| **RNFs Relacionados** | RNF-030 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-005 | `permisos OK` | `[actor tiene uma:importacion:execute]` | `/ validar archivo` | ValidatingFile |
| T-006 | `permisos insuficientes` | `[actor no tiene permisos]` | `/ retornar 403` | Failed |

---

### 11.4. Estado: ValidatingFile

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-004` |
| **Nombre** | ValidatingFile |
| **Tipo** | Estado simple |
| **Descripción** | Validación de formato y tamaño del archivo |
| **Entry Action** | `validar formato y tamaño` |
| **Do Activity** | `calcular checksum SHA-256` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-006, RF-007, RF-008 |
| **RNFs Relacionados** | RNF-031 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-007 | `archivo válido` | `[formato soportado AND tamaño <= 10GB]` | `/ parsear archivo` | ParsingFile |
| T-008 | `archivo inválido` | `[formato no soportado OR tamaño > 10GB]` | `/ retornar 400` | Failed |

---

### 11.5. Estado: ParsingFile

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-005` |
| **Nombre** | ParsingFile |
| **Tipo** | Estado simple |
| **Descripción** | Parseo del archivo según formato |
| **Entry Action** | `seleccionar parser según formato` |
| **Do Activity** | `extraer datos estructurados` |
| **Exit Action** | `retornar datos parseados` |
| **SLA** | < 500ms por MB |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-009 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-009 | `datos extraídos` | `[parseo OK]` | `/ configurar mapeo` | ConfiguringMapping |
| T-010 | `error de parsing` | `[parseo falla]` | `/ retornar 400` | Failed |

---

### 11.6. Estado: ConfiguringMapping

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-006` |
| **Nombre** | ConfiguringMapping |
| **Tipo** | Estado simple |
| **Descripción** | Configuración y validación del mapeo de campos |
| **Entry Action** | `aplicar mapeo de campos` |
| **Do Activity** | `validar mapeo configurado` |
| **Exit Action** | `retornar mapeo validado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-018, RF-019, RF-005 |
| **RNFs Relacionados** | RNF-031 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-011 | `mapeo válido` | `[mapeo completo AND tipos compatibles]` | `/ transformar datos` | TransformingData |
| T-012 | `mapeo inválido` | `[mapeo incompleto OR tipos incompatibles]` | `/ retornar 400` | Failed |

---

### 11.7. Estado: TransformingData (Compuesto con Regiones Ortogonales)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-007` |
| **Nombre** | TransformingData |
| **Tipo** | Estado compuesto con regiones ortogonales |
| **Descripción** | Transformación de datos legacy al esquema HAYATE |
| **Entry Action** | `iniciar transformación` |
| **Do Activity** | `aplicar transformación base` |
| **Do Activity** | `aplicar transformación custom (si aplica)` |
| **Exit Action** | `retornar datos transformados` |
| **SLA** | < 300ms por 1000 registros |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-017, RF-020 |
| **RNFs Relacionados** | RNF-005 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Aplicar Transformación Base** | Transformación estándar de datos | < 200ms por 1000 registros |
| **Aplicar Transformación Custom** | Transformación custom con script | < 500ms por 1000 registros |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `datos transformados` | `[transformación OK]` | `/ validar datos` | ValidatingData |
| T-014 | `error de transformación` | `[transformación falla]` | `/ retornar 400` | Failed |

---

### 11.8. Estado: ValidatingData

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-008` |
| **Nombre** | ValidatingData |
| **Tipo** | Estado simple |
| **Descripción** | Validación de datos transformados |
| **Entry Action** | `validar estructura, tipos, rangos` |
| **Do Activity** | `validar unicidad de datos críticos` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 200ms por 1000 registros |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-011, RF-012, RF-013 |
| **RNFs Relacionados** | RNF-031 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-015 | `datos válidos` | `[validación OK]` | `/ detectar duplicados` | DetectingDuplicates |
| T-016 | `datos inválidos` | `[validación falla]` | `/ retornar 400` | Failed |

---

### 11.9. Estado: DetectingDuplicates

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-009` |
| **Nombre** | DetectingDuplicates |
| **Tipo** | Estado simple |
| **Descripción** | Detección de duplicados con UMA-05 |
| **Entry Action** | `integrar con UMA-05` |
| **Do Activity** | `detectar duplicados en bulk` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms por registro |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-025, RF-026 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-017 | `duplicados < 50%` | `[UMA05.detectaDuplicados < 50%]` | `/ resolver duplicados` | ResolvingDuplicates |
| T-018 | `sin duplicados` | `[UMA05.detectaDuplicados == 0]` | `/ asignar IDs` | AssigningIDs |
| T-019 | `duplicados > 50%` | `[UMA05.detectaDuplicados > 50%]` | `/ pausar importación` | Paused |

---

### 11.10. Estado: ResolvingDuplicates

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-010` |
| **Nombre** | ResolvingDuplicates |
| **Tipo** | Estado simple |
| **Descripción** | Resolución manual de duplicados detectados |
| **Entry Action** | `mostrar lista de duplicados` |
| **Do Activity** | `esperar resolución manual` |
| **Exit Action** | `retornar duplicados resueltos` |
| **SLA** | Variable (depende de intervención manual) |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-029, RF-030 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-020 | `duplicados resueltos` | `[resolución OK]` | `/ asignar IDs` | AssigningIDs |
| T-021 | `resolución fallida` | `[resolución falla]` | `/ pausar importación` | Paused |
| T-022 | `timeout 24h` | `[tiempo > 24h]` | `/ retornar error` | Failed |

---

### 11.11. Estado: Paused

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-011` |
| **Nombre** | Paused |
| **Tipo** | Estado simple |
| **Descripción** | Importación pausada esperando intervención manual |
| **Entry Action** | `pausar procesamiento` |
| **Do Activity** | `esperar intervención manual` |
| **Exit Action** | `reanudar o cancelar` |
| **SLA** | Variable |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-044, RF-045 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-023 | `intervención manual completada` | `[intervención OK]` | `/ reanudar` | AssigningIDs |
| T-024 | `cancelación solicitada` | `[cancelación solicitada]` | `/ cancelar` | Cancelled |
| T-025 | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | Failed |

---

### 11.12. Estado: AssigningIDs

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-012` |
| **Nombre** | AssigningIDs |
| **Tipo** | Estado simple |
| **Descripción** | Asignación de identificadores con UMA-04 |
| **Entry Action** | `integrar con UMA-04` |
| **Do Activity** | `asignar UELN, DID, código caso` |
| **Exit Action** | `retornar IDs asignados` |
| **SLA** | < 50ms por registro |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-032, RF-033 |
| **RNFs Relacionados** | RNF-010 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-026 | `IDs asignados` | `[UMA04.asignaIDs OK]` | `/ procesar asíncronamente` | ProcessingAsync |
| T-027 | `UMA-04 no disponible` | `[UMA04 timeout OR error]` | `/ activar fallback` | HandlingFallbackAssignment |

---

### 11.13. Estado: HandlingFallbackAssignment

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-013` |
| **Nombre** | HandlingFallbackAssignment |
| **Tipo** | Estado simple |
| **Descripción** | Fallback a asignación local de IDs cuando UMA-04 no está disponible |
| **Entry Action** | `asignar IDs localmente` |
| **Do Activity** | `marcar para sincronización posterior` |
| **Exit Action** | `retornar IDs locales` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-038 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-028 | `IDs locales asignados` | — | `/ continuar` | ProcessingAsync |

---

### 11.14. Estado: ProcessingAsync (Compuesto con Regiones Ortogonales)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-014` |
| **Nombre** | ProcessingAsync |
| **Tipo** | Estado compuesto con regiones ortogonales |
| **Descripción** | Procesamiento asíncrono de lotes |
| **Entry Action** | `iniciar procesamiento asíncrono` |
| **Do Activity** | `procesar lote 1` |
| **Do Activity** | `procesar lote 2` |
| **Do Activity** | `procesar lote N` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable (depende del volumen) |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-039, RF-040 |
| **RNFs Relacionados** | RNF-001 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Procesar Lote 1** | Procesamiento del primer lote | < 1000ms |
| **Procesar Lote 2** | Procesamiento del segundo lote | < 1000ms |
| **Procesar Lote N** | Procesamiento del enésimo lote | < 1000ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-029 | `todos los lotes procesados` | `[todos los lotes OK]` | `/ persistir en BD` | PersistingBatch |
| T-030 | `error crítico` | `[error crítico]` | `/ bufferizar` | EventPending |

---

### 11.15. Estado: PersistingBatch

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-015` |
| **Nombre** | PersistingBatch |
| **Tipo** | Estado simple |
| **Descripción** | Persistencia de lotes en base de datos |
| **Entry Action** | `crear transacción ACID` |
| **Do Activity** | `persistir registros en BD` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 80ms por lote |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-047 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-031 | `registros persistidos` | `[BD commit OK]` | `/ registrar genealogía` | RegisteringGenealogy |
| T-032 | `error de BD` | `[BD error]` | `/ ejecutar rollback` | Failed |

---

### 11.16. Estado: RegisteringGenealogy

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-016` |
| **Nombre** | RegisteringGenealogy |
| **Tipo** | Estado simple |
| **Descripción** | Registro de genealogía con UMA-11 |
| **Entry Action** | `integrar con UMA-11` |
| **Do Activity** | `registrar relaciones padre-madre-hijo` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-061 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-033 | `genealogía registrada` | `[UMA11 confirma]` | `/ marcar para regularización` | RegularizingEquinos |
| T-034 | `UMA-11 no disponible` | `[UMA11 timeout OR error]` | `/ bufferizar` | EventPending |

---

### 11.17. Estado: RegularizingEquinos

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-017` |
| **Nombre** | RegularizingEquinos |
| **Tipo** | Estado simple |
| **Descripción** | Marcado de equinos para regularización con UMA-03 |
| **Entry Action** | `integrar con UMA-03` |
| **Do Activity** | `marcar equinos para regularización` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-062 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-035 | `equinos marcados` | `[UMA03 confirma]` | `/ emitir eventos` | EmittingEvents |
| T-036 | `UMA-03 no disponible` | `[UMA03 timeout OR error]` | `/ bufferizar` | EventPending |

---

### 11.18. Estado: EmittingEvents

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-018` |
| **Nombre** | EmittingEvents |
| **Tipo** | Estado simple |
| **Descripción** | Emisión de eventos de dominio en Kafka |
| **Entry Action** | `crear CloudEvents` |
| **Do Activity** | `publicar ImportacionCompletada` |
| **Do Activity** | `publicar IdentificadorAsignado` |
| **Do Activity** | `publicar DuplicadoDetectado` |
| **Exit Action** | `confirmar publicación` |
| **SLA** | < 20ms (asíncrono) |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-073 a RF-077 |
| **RNFs Relacionados** | RNF-051 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-037 | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | SealingEvents |
| T-038 | `Kafka falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

### 11.19. Estado: SealingEvents

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-019` |
| **Nombre** | SealingEvents |
| **Tipo** | Estado simple |
| **Descripción** | Sellado criptográfico de eventos con PQC + LTV |
| **Entry Action** | `calcular hash SHA-512 del evento` |
| **Do Activity** | `firmar con Ed25519` |
| **Do Activity** | `firmar con ML-DSA-65` |
| **Do Activity** | `obtener timestamp RFC 3161 de TSA` |
| **Do Activity** | `crear LTV Archive RFC 3126` |
| **Do Activity** | `almacenar en S3 WORM` |
| **Exit Action** | `retornar ltv_archive_ref` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-075 |
| **RNFs Relacionados** | RNF-062, RNF-063 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-039 | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | NotifyingStakeholders |
| T-040 | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

### 11.20. Estado: NotifyingStakeholders (Compuesto con Regiones Ortogonales)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-020` |
| **Nombre** | NotifyingStakeholders |
| **Tipo** | Estado compuesto con regiones ortogonales |
| **Descripción** | Notificación a stakeholders (DMS, Admin) |
| **Entry Action** | `preparar notificaciones` |
| **Do Activity** | `notificar al DMS` |
| **Do Activity** | `notificar al Admin` |
| **Exit Action** | `confirmar notificaciones` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-041, RF-042 |
| **RNFs Relacionados** | RNF-019 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificar al DMS** | Notificación al Data Migration Specialist | < 500ms | 2000ms |
| **Notificar al Admin** | Notificación al Administrador | < 500ms | 2000ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-041 | `notificaciones enviadas` | `[todas confirmadas]` | `/ notificar SENASA` | NotifyingSENASA |
| T-042 | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | NotifyingSENASA |

---

### 11.21. Estado: NotifyingSENASA

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-021` |
| **Nombre** | NotifyingSENASA |
| **Tipo** | Estado simple |
| **Descripción** | Notificación de importación a SENASA |
| **Entry Action** | `notificar importación a SENASA` |
| **Do Activity** | `enviar datos oficiales` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 3000ms |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-043 | `SENASA notificado` | `[SENASA confirma]` | `/ notificar stud books` | NotifyingStudBooks |
| T-044 | `SENASA no disponible` | `[timeout OR error]` | `/ activar fallback` | HandlingFallbackNotification |

---

### 11.22. Estado: HandlingFallbackNotification

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-022` |
| **Nombre** | HandlingFallbackNotification |
| **Tipo** | Estado simple |
| **Descripción** | Fallback a notificación diferida cuando SENASA no está disponible |
| **Entry Action** | `crear job de notificación diferida` |
| **Do Activity** | `bufferizar notificación` |
| **Do Activity** | `programar reintentos` |
| **Exit Action** | `retornar job creado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-043 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-045 | `job creado` | — | `/ continuar` | NotifyingStudBooks |

---

### 11.23. Estado: NotifyingStudBooks

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-023` |
| **Nombre** | NotifyingStudBooks |
| **Tipo** | Estado simple |
| **Descripción** | Notificación de importación a stud books |
| **Entry Action** | `notificar importación a stud books` |
| **Do Activity** | `enviar datos genealógicos` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 3000ms |
| **RFs Relacionados** | RF-040 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-046 | `stud books notificados` | `[stud books confirman]` | `/ generar reporte` | GeneratingReport |
| T-047 | `stud books no disponibles` | `[timeout OR error]` | `/ bufferizar` | EventPending |

---

### 11.24. Estado: GeneratingReport

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-024` |
| **Nombre** | GeneratingReport |
| **Tipo** | Estado simple |
| **Descripción** | Generación de reporte estadístico final |
| **Entry Action** | `calcular estadísticas` |
| **Do Activity** | `generar reporte estadístico` |
| **Do Activity** | `exportar en JSON/PDF` |
| **Exit Action** | `retornar reporte` |
| **SLA** | < 1000ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-056 a RF-059 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-048 | `reporte generado` | — | `/ retornar resultado` | Completed |
| T-049 | `error generando reporte` | `[error]` | `/ retornar error` | Failed |

---

### 11.25. Estados de Fallo

#### Completed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-025` |
| **Nombre** | Completed |
| **Tipo** | Estado final de éxito |
| **Descripción** | Proceso de importación completado exitosamente |
| **Entry Action** | `retornar HTTP 200 OK` |
| **Do Activity** | `notificar a actor` |
| **Do Activity** | `incrementar métricas` |
| **Do Activity** | `loguear en KIZUSHI` |
| **Exit Action** | `limpiar contexto` |

#### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-026` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Proceso de importación fallido con error específico |
| **Entry Action** | `loguear error` |
| **Do Activity** | `retornar código HTTP` |
| **Exit Action** | `limpiar contexto` |

#### Cancelled

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-027` |
| **Nombre** | Cancelled |
| **Tipo** | Estado final de cancelación |
| **Descripción** | Proceso de importación cancelado por el usuario |
| **Entry Action** | `loguear cancelación` |
| **Do Activity** | `retornar código HTTP` |
| **Exit Action** | `limpiar contexto` |

#### EventPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-028` |
| **Nombre** | EventPending |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando procesamiento |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con exponential backoff (3 intentos)` |
| **Exit Action** | `alertar a SRE si falla` |

#### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC07-029` |
| **Nombre** | DLQ |
| **Tipo** | Estado final de fallo crítico |
| **Descripción** | Evento en Dead Letter Queue tras 3 retries fallidos |
| **Entry Action** | `enviar a DLQ` |
| **Do Activity** | `alertar a SRE team (PagerDuty)` |
| **Exit Action** | `esperar intervención manual` |

---

## 12. Descripción Detallada de Estados de Importación

### 12.1. Estado: Iniciada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-IMP-001` |
| **Nombre** | Iniciada |
| **Tipo** | Estado inicial |
| **Descripción** | Importación creada con archivo y configuración |
| **Entry Action** | `crear registro en importaciones` |
| **Do Activity** | `esperar inicio de job` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001 a RF-008 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-050 | `inicio de job` | `[job programado]` | `/ iniciar procesamiento` | EnProgreso |

---

### 12.2. Estado: EnProgreso

| Atributo | Valor |
|----------|-------|
| **ID** | `S-IMP-002` |
| **Nombre** | EnProgreso |
| **Tipo** | Estado simple |
| **Descripción** | Importación en proceso de ejecución |
| **Entry Action** | `iniciar procesamiento` |
| **Do Activity** | `procesar lotes` |
| **Do Activity** | `actualizar progreso` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable (depende del volumen) |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-039 a RF-046 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-051 | `duplicados > 50%` | `[UMA05.detectaDuplicados > 50%]` | `/ pausar procesamiento` | Pausada |
| T-052 | `todos los lotes procesados` | `[todos los lotes OK]` | `/ marcar como completada` | Completada |
| T-053 | `error crítico` | `[error crítico]` | `/ marcar como fallida` | Fallida |
| T-054 | `cancelación solicitada` | `[cancelación solicitada]` | `/ marcar como cancelada` | Cancelada |
| T-055 | `error crítico con rollback` | `[rollback habilitado]` | `/ iniciar rollback` | Rollback |

---

### 12.3. Estado: Pausada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-IMP-003` |
| **Nombre** | Pausada |
| **Tipo** | Estado simple |
| **Descripción** | Importación pausada esperando intervención manual |
| **Entry Action** | `pausar procesamiento` |
| **Do Activity** | `esperar intervención manual` |
| **Exit Action** | `reanudar o cancelar` |
| **SLA** | Variable |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-044, RF-045 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-056 | `intervención manual completada` | `[intervención OK]` | `/ reanudar procesamiento` | EnProgreso |
| T-057 | `cancelación solicitada` | `[cancelación solicitada]` | `/ marcar como cancelada` | Cancelada |
| T-058 | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | Failed |

---

### 12.4. Estado: Completada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-IMP-004` |
| **Nombre** | Completada |
| **Tipo** | Estado final |
| **Descripción** | Importación completada exitosamente |
| **Entry Action** | `marcar como completada` |
| **Do Activity** | `generar reporte` |
| **Do Activity** | `firmar audit entry` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-056 a RF-060 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-059 | `importación completada` | — | `/ retornar resultado` | [*] |

---

### 12.5. Estado: Fallida

| Atributo | Valor |
|----------|-------|
| **ID** | `S-IMP-005` |
| **Nombre** | Fallida |
| **Tipo** | Estado final |
| **Descripción** | Importación fallida con error crítico |
| **Entry Action** | `marcar como fallida` |
| **Do Activity** | `notificar a coordinador` |
| **Do Activity** | `loguear error` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-047 a RF-051 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-060 | `importación fallida` | — | `/ retornar resultado` | [*] |

---

### 12.6. Estado: Cancelada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-IMP-006` |
| **Nombre** | Cancelada |
| **Tipo** | Estado final |
| **Descripción** | Importación cancelada por el usuario |
| **Entry Action** | `marcar como cancelada` |
| **Do Activity** | `preservar audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-046 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-061 | `importación cancelada` | — | `/ retornar resultado` | [*] |

---

### 12.7. Estado: Rollback

| Atributo | Valor |
|----------|-------|
| **ID** | `S-IMP-007` |
| **Nombre** | Rollback |
| **Tipo** | Estado simple |
| **Descripción** | Rollback en ejecución |
| **Entry Action** | `iniciar rollback` |
| **Do Activity** | `revertir cambios` |
| **Do Activity** | `loguear rollback` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable |
| **Timeout** | 1h |
| **RFs Relacionados** | RF-047 a RF-051 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-062 | `rollback completado` | `[rollback OK]` | `/ marcar como fallida` | Fallida |
| T-063 | `rollback completado con reinicio` | `[rollback OK AND reinicio solicitado]` | `/ reiniciar importación` | Iniciada |
| T-064 | `timeout 1h` | `[tiempo > 1h]` | `/ retornar error` | Failed |

---

## 13. Descripción Detallada de Estados de Batch

### 13.1. Estado: Pendiente (Batch)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-BATCH-001` |
| **Nombre** | Pendiente |
| **Tipo** | Estado inicial |
| **Descripción** | Batch creado esperando procesamiento |
| **Entry Action** | `crear registro en importacion_batches` |
| **Do Activity** | `esperar procesamiento` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-040 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-065 | `inicio de job` | `[job iniciado]` | `/ iniciar procesamiento` | Procesando |

---

### 13.2. Estado: Procesando (Batch)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-BATCH-002` |
| **Nombre** | Procesando |
| **Tipo** | Estado simple |
| **Descripción** | Batch en proceso de ejecución |
| **Entry Action** | `iniciar procesamiento` |
| **Do Activity** | `procesar registros` |
| **Do Activity** | `actualizar checkpoint` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 1000ms |
| **Timeout** | 1h |
| **RFs Relacionados** | RF-040 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-066 | `todos los registros procesados` | `[todos OK]` | `/ actualizar estado` | Completado |
| T-067 | `error crítico` | `[error crítico]` | `/ ejecutar rollback` | Fallido |

---

### 13.3. Estado: Completado (Batch)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-BATCH-003` |
| **Nombre** | Completado |
| **Tipo** | Estado final |
| **Descripción** | Batch procesado exitosamente |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `calcular estadísticas` |
| **Do Activity** | `firmar audit entry` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-056 a RF-059 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-068 | `batch completado` | — | `/ retornar resultado` | [*] |

---

### 13.4. Estado: Fallido (Batch)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-BATCH-004` |
| **Nombre** | Fallido |
| **Tipo** | Estado final |
| **Descripción** | Batch fallido con error crítico |
| **Entry Action** | `ejecutar rollback` |
| **Do Activity** | `loguear error` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-047 a RF-051 |
| **RNFs Relacionados** | RNF-014 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-069 | `batch fallido` | — | `/ retornar resultado` | [*] |

---

## 14. Descripción Detallada de Estados de Registro

### 14.1. Estado: Pendiente (Registro)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-REG-001` |
| **Nombre** | Pendiente |
| **Tipo** | Estado inicial |
| **Descripción** | Registro creado esperando validación |
| **Entry Action** | `crear registro en importacion_registros` |
| **Do Activity** | `esperar validación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-009 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-070 | `validación completada` | `[validación OK]` | `/ actualizar estado` | Validado |
| T-071 | `error de validación` | `[validación falla]` | `/ actualizar estado` | Error |

---

### 14.2. Estado: Validado (Registro)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-REG-002` |
| **Nombre** | Validado |
| **Tipo** | Estado simple |
| **Descripción** | Registro validado exitosamente |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `firmar audit entry` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-010 a RF-013 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-072 | `transformación completada` | `[transformación OK]` | `/ actualizar estado` | Transformado |
| T-073 | `error de transformación` | `[transformación falla]` | `/ actualizar estado` | Error |

---

### 14.3. Estado: Transformado (Registro)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-REG-003` |
| **Nombre** | Transformado |
| **Tipo** | Estado simple |
| **Descripción** | Registro transformado al esquema HAYATE |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `aplicar mapeo` |
| **Do Activity** | `aplicar transformación custom` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 300ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-017, RF-020 |
| **RNFs Relacionados** | RNF-005 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-074 | `UMA-05 detecta duplicado` | `[UMA05.detectaDuplicado]` | `/ actualizar estado` | Duplicado |
| T-075 | `importación completada` | `[importación OK]` | `/ actualizar estado` | Importado |
| T-076 | `error de persistencia` | `[persistencia falla]` | `/ actualizar estado` | Error |
| T-077 | `modo incremental AND ya existe` | `[modo incremental AND ya existe]` | `/ actualizar estado` | Omitido |

---

### 14.4. Estado: Duplicado (Registro)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-REG-004` |
| **Nombre** | Duplicado |
| **Tipo** | Estado simple |
| **Descripción** | Duplicado detectado por UMA-05 |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `esperar resolución manual` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable (depende de resolución manual) |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-025 a RF-031 |
| **RNFs Relacionados** | RNF-010 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-078 | `duplicado resuelto` | `[resolución OK]` | `/ actualizar estado` | Importado |
| T-079 | `error en resolución` | `[resolución falla]` | `/ actualizar estado` | Error |

---

### 14.5. Estado: Importado (Registro)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-REG-005` |
| **Nombre** | Importado |
| **Tipo** | Estado final |
| **Descripción** | Registro importado exitosamente |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `crear equino` |
| **Do Activity** | `asignar IDs` |
| **Do Activity** | `registrar genealogía` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-032 a RF-038, RF-061 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-080 | `registro importado` | — | `/ retornar resultado` | [*] |

---

### 14.6. Estado: Error (Registro)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-REG-006` |
| **Nombre** | Error |
| **Tipo** | Estado final |
| **Descripción** | Registro con error |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `registrar error` |
| **Do Activity** | `notificar a coordinador` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-015, RF-016 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-081 | `registro con error` | — | `/ retornar resultado` | [*] |

---

### 14.7. Estado: Omitido (Registro)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-REG-007` |
| **Nombre** | Omitido |
| **Tipo** | Estado final |
| **Descripción** | Registro omitido (modo incremental) |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `loguear omisión` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-022 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-082 | `registro omitido` | — | `/ retornar resultado` | [*] |

---

## 15. Descripción Detallada de Estados de Job

### 15.1. Estado: Pendiente (Job)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-JOB-001` |
| **Nombre** | Pendiente |
| **Tipo** | Estado inicial |
| **Descripción** | Job programado esperando ejecución |
| **Entry Action** | `crear registro en jobs` |
| **Do Activity** | `esperar ejecución` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-083 | `inicio de ejecución` | `[job iniciado]` | `/ iniciar procesamiento` | Ejecutando |

---

### 15.2. Estado: Ejecutando (Job)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-JOB-002` |
| **Nombre** | Ejecutando |
| **Tipo** | Estado simple |
| **Descripción** | Job en proceso de ejecución |
| **Entry Action** | `iniciar procesamiento` |
| **Do Activity** | `ejecutar lógica del job` |
| **Do Activity** | `actualizar checkpoint` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable |
| **Timeout** | 1h |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-084 | `ejecución completada` | `[ejecución OK]` | `/ actualizar estado` | Completado |
| T-085 | `error detectado` | `[error detectado]` | `/ actualizar estado` | Fallido |
| T-086 | `reintento programado` | `[reintento < max]` | `/ actualizar estado` | Pendiente |

---

### 15.3. Estado: Completado (Job)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-JOB-003` |
| **Nombre** | Completado |
| **Tipo** | Estado final |
| **Descripción** | Job completado exitosamente |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `loguear completación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-001 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-087 | `job completado` | — | `/ retornar resultado` | [*] |

---

### 15.4. Estado: Fallido (Job)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-JOB-004` |
| **Nombre** | Fallido |
| **Tipo** | Estado simple |
| **Descripción** | Job fallido con error |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `loguear error` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-088 | `reintento programado` | `[reintento < max]` | `/ actualizar estado` | Pendiente |
| T-089 | `cancelación solicitada` | `[cancelación solicitada]` | `/ actualizar estado` | Cancelado |

---

### 15.5. Estado: Cancelado (Job)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-JOB-005` |
| **Nombre** | Cancelado |
| **Tipo** | Estado final |
| **Descripción** | Job cancelado por el usuario |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `loguear cancelación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-046 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-090 | `job cancelado` | — | `/ retornar resultado` | [*] |

---

## 16. Descripción Detallada de Estados de Error

### 16.1. Estado: Detectado (Error)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ERR-001` |
| **Nombre** | Detectado |
| **Tipo** | Estado inicial |
| **Descripción** | Error detectado durante procesamiento |
| **Entry Action** | `crear registro en importacion_errores` |
| **Do Activity** | `clasificar tipo de error` |
| **Do Activity** | `asignar prioridad` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-015, RF-016 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-091 | `inicio de análisis` | `[análisis iniciado]` | `/ actualizar estado` | EnAnálisis |

---

### 16.2. Estado: EnAnálisis (Error)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ERR-002` |
| **Nombre** | EnAnálisis |
| **Tipo** | Estado simple |
| **Descripción** | Error en análisis por DMS/Admin |
| **Entry Action** | `iniciar análisis` |
| **Do Activity** | `identificar causa raíz` |
| **Do Activity** | `proponer solución` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable |
| **Timeout** | 24h |
| **RFs Relacionados** | RF-015, RF-016 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-092 | `resolución completada` | `[resolución OK]` | `/ actualizar estado` | Resuelto |
| T-093 | `decisión de ignorar` | `[no crítico]` | `/ actualizar estado` | Ignorado |
| T-094 | `decisión de escalar` | `[crítico]` | `/ actualizar estado` | Escalado |

---

### 16.3. Estado: Resuelto (Error)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ERR-003` |
| **Nombre** | Resuelto |
| **Tipo** | Estado final |
| **Descripción** | Error resuelto manualmente |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `aplicar solución` |
| **Do Activity** | `validar resolución` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-015, RF-016 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-095 | `error resuelto` | — | `/ retornar resultado` | [*] |

---

### 16.4. Estado: Ignorado (Error)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ERR-004` |
| **Nombre** | Ignorado |
| **Tipo** | Estado final |
| **Descripción** | Error ignorado (no crítico) |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `registrar justificación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-015, RF-016 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-096 | `error ignorado` | — | `/ retornar resultado` | [*] |

---

### 16.5. Estado: Escalado (Error)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-ERR-005` |
| **Nombre** | Escalado |
| **Tipo** | Estado final |
| **Descripción** | Error escalado a SRE/Legal |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `crear ticket` |
| **Do Activity** | `notificar a SRE/Legal` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-015, RF-016 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-097 | `error escalado` | — | `/ retornar resultado` | [*] |

---

## 17. Descripción Detallada de Transiciones

### 17.1. Tabla Completa de Transiciones del Proceso

| ID | Nombre | Estado Origen | Estado Destino | Evento Trigger | Guarda | Efecto | RFs | RNFs |
|----|--------|---------------|----------------|----------------|--------|--------|-----|------|
| **T-001** | iniciarProceso | Idle | ValidatingAuth | `trigger recibido` | `[token válido]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | tokenValido | ValidatingAuth | ValidatingPerms | `token válido` | `[JWT válido AND no expirado]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-004** | tokenInvalido | ValidatingAuth | Failed | `token inválido` | `[JWT inválido OR expirado]` | `/ retornar 401` | RF-065 | RNF-029 |
| **T-005** | permisosOK | ValidatingPerms | ValidatingFile | `permisos OK` | `[actor tiene uma:importacion:execute]` | `/ validar archivo` | RF-030 | RNF-030 |
| **T-006** | permisosInsuficientes | ValidatingPerms | Failed | `permisos insuficientes` | `[actor no tiene permisos]` | `/ retornar 403` | RF-065 | RNF-030 |
| **T-007** | archivoValido | ValidatingFile | ParsingFile | `archivo válido` | `[formato soportado AND tamaño <= 10GB]` | `/ parsear archivo` | RF-006, RF-007 | RNF-031 |
| **T-008** | archivoInvalido | ValidatingFile | Failed | `archivo inválido` | `[formato no soportado OR tamaño > 10GB]` | `/ retornar 400` | RF-064 | RNF-031 |
| **T-009** | datosExtraidos | ParsingFile | ConfiguringMapping | `datos extraídos` | `[parseo OK]` | `/ configurar mapeo` | RF-009 | RNF-001 |
| **T-010** | errorParsing | ParsingFile | Failed | `error de parsing` | `[parseo falla]` | `/ retornar 400` | RF-064 | RNF-001 |
| **T-011** | mapeoValido | ConfiguringMapping | TransformingData | `mapeo válido` | `[mapeo completo AND tipos compatibles]` | `/ transformar datos` | RF-018, RF-019 | RNF-031 |
| **T-012** | mapeoInvalido | ConfiguringMapping | Failed | `mapeo inválido` | `[mapeo incompleto OR tipos incompatibles]` | `/ retornar 400` | RF-064 | RNF-031 |
| **T-013** | datosTransformados | TransformingData | ValidatingData | `datos transformados` | `[transformación OK]` | `/ validar datos` | RF-017, RF-020 | RNF-005 |
| **T-014** | errorTransformacion | TransformingData | Failed | `error de transformación` | `[transformación falla]` | `/ retornar 400` | RF-064 | RNF-005 |
| **T-015** | datosValidos | ValidatingData | DetectingDuplicates | `datos válidos` | `[validación OK]` | `/ detectar duplicados` | RF-011 a RF-013 | RNF-031 |
| **T-016** | datosInvalidos | ValidatingData | Failed | `datos inválidos` | `[validación falla]` | `/ retornar 400` | RF-064 | RNF-031 |
| **T-017** | duplicadosMenor50 | DetectingDuplicates | ResolvingDuplicates | `duplicados < 50%` | `[UMA05.detectaDuplicados < 50%]` | `/ resolver duplicados` | RF-025, RF-026 | RNF-008 |
| **T-018** | sinDuplicados | DetectingDuplicates | AssigningIDs | `sin duplicados` | `[UMA05.detectaDuplicados == 0]` | `/ asignar IDs` | RF-025, RF-026 | RNF-008 |
| **T-019** | duplicadosMayor50 | DetectingDuplicates | Paused | `duplicados > 50%` | `[UMA05.detectaDuplicados > 50%]` | `/ pausar importación` | RF-031 | RNF-008 |
| **T-020** | duplicadosResueltos | ResolvingDuplicates | AssigningIDs | `duplicados resueltos` | `[resolución OK]` | `/ asignar IDs` | RF-029, RF-030 | RNF-019 |
| **T-021** | resolucionFallida | ResolvingDuplicates | Paused | `resolución fallida` | `[resolución falla]` | `/ pausar importación` | RF-031 | RNF-019 |
| **T-022** | timeout24h | ResolvingDuplicates | Failed | `timeout 24h` | `[tiempo > 24h]` | `/ retornar error` | RF-021 | RNF-019 |
| **T-023** | intervencionManual | Paused | AssigningIDs | `intervención manual completada` | `[intervención OK]` | `/ reanudar` | RF-044, RF-045 | RNF-019 |
| **T-024** | cancelacionSolicitada | Paused | Cancelled | `cancelación solicitada` | `[cancelación solicitada]` | `/ cancelar` | RF-046 | RNF-062 |
| **T-025** | timeout72h | Paused | Failed | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | RF-021 | RNF-019 |
| **T-026** | idsAsignados | AssigningIDs | ProcessingAsync | `IDs asignados` | `[UMA04.asignaIDs OK]` | `/ procesar asíncronamente` | RF-032, RF-033 | RNF-010 |
| **T-027** | uma04NoDisponible | AssigningIDs | HandlingFallbackAssignment | `UMA-04 no disponible` | `[UMA04 timeout OR error]` | `/ activar fallback` | RF-038 | RNF-017 |
| **T-028** | idsLocalesAsignados | HandlingFallbackAssignment | ProcessingAsync | `IDs locales asignados` | — | `/ continuar` | RF-038 | RNF-017 |
| **T-029** | todosLotesProcesados | ProcessingAsync | PersistingBatch | `todos los lotes procesados` | `[todos los lotes OK]` | `/ persistir en BD` | RF-039, RF-040 | RNF-001 |
| **T-030** | errorCritico | ProcessingAsync | EventPending | `error crítico` | `[error crítico]` | `/ bufferizar` | RF-047 | RNF-014 |
| **T-031** | registrosPersistidos | PersistingBatch | RegisteringGenealogy | `registros persistidos` | `[BD commit OK]` | `/ registrar genealogía` | RF-047 | RNF-014 |
| **T-032** | errorBD | PersistingBatch | Failed | `error de BD` | `[BD error]` | `/ ejecutar rollback` | RF-082 | RNF-014 |
| **T-033** | genealogíaRegistrada | RegisteringGenealogy | RegularizingEquinos | `genealogía registrada` | `[UMA11 confirma]` | `/ marcar para regularización` | RF-061 | RNF-008 |
| **T-034** | uma11NoDisponible | RegisteringGenealogy | EventPending | `UMA-11 no disponible` | `[UMA11 timeout OR error]` | `/ bufferizar` | RF-061 | RNF-008 |
| **T-035** | equinosMarcados | RegularizingEquinos | EmittingEvents | `equinos marcados` | `[UMA03 confirma]` | `/ emitir eventos` | RF-062 | RNF-008 |
| **T-036** | uma03NoDisponible | RegularizingEquinos | EventPending | `UMA-03 no disponible` | `[UMA03 timeout OR error]` | `/ bufferizar` | RF-062 | RNF-008 |
| **T-037** | eventosEmitidos | EmittingEvents | SealingEvents | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | RF-054 a RF-056 | RNF-051 |
| **T-038** | kafkaFalla | EmittingEvents | EventPending | `Kafka falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-054 a RF-056 | RNF-051 |
| **T-039** | selladoOK | SealingEvents | NotifyingStakeholders | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | RF-035, RF-036 | RNF-062, RNF-063 |
| **T-040** | kizushiFalla | SealingEvents | EventPending | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-035 | RNF-062, RNF-063 |
| **T-041** | notificacionesEnviadas | NotifyingStakeholders | NotifyingSENASA | `notificaciones enviadas` | `[todas confirmadas]` | `/ notificar SENASA` | RF-041, RF-042 | RNF-019 |
| **T-042** | notificacionesFallan | NotifyingStakeholders | NotifyingSENASA | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | RF-041, RF-042 | RNF-019 |
| **T-043** | senasaNotificado | NotifyingSENASA | NotifyingStudBooks | `SENASA notificado` | `[SENASA confirma]` | `/ notificar stud books` | RF-039 | RNF-019 |
| **T-044** | senasaNoDisponible | NotifyingSENASA | HandlingFallbackNotification | `SENASA no disponible` | `[timeout OR error]` | `/ activar fallback` | RF-043 | RNF-019 |
| **T-045** | jobCreado | HandlingFallbackNotification | NotifyingStudBooks | `job creado` | — | `/ continuar` | RF-043 | RNF-019 |
| **T-046** | studBooksNotificados | NotifyingStudBooks | GeneratingReport | `stud books notificados` | `[stud books confirman]` | `/ generar reporte` | RF-040 | RNF-019 |
| **T-047** | studBooksNoDisponibles | NotifyingStudBooks | EventPending | `stud books no disponibles` | `[timeout OR error]` | `/ bufferizar` | RF-040 | RNF-019 |
| **T-048** | reporteGenerado | GeneratingReport | Completed | `reporte generado` | — | `/ retornar resultado` | RF-056 a RF-059 | RNF-001 |
| **T-049** | errorReporte | GeneratingReport | Failed | `error generando reporte` | `[error]` | `/ retornar error` | RF-064 | RNF-001 |

### 17.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-002** | Baja | Bajo | Alta | 🔴 Alta |
| **T-003 a T-006** | Baja | Bajo | Alta | 🔴 Alta |
| **T-007 a T-010** | Media | Medio | Alta | 🔴 Alta |
| **T-011 a T-012** | Baja | Bajo | Alta | 🟠 Alta |
| **T-013 a T-014** | Media | Medio | Alta | 🔴 Alta |
| **T-015 a T-016** | Media | Medio | Alta | 🔴 Alta |
| **T-017 a T-019** | Alta | Alto | Media | 🔴 Alta |
| **T-020 a T-022** | Media | Medio | Media | 🟠 Alta |
| **T-023 a T-025** | Media | Medio | Baja | 🟠 Alta |
| **T-026 a T-028** | Media | Alto | Alta | 🔴 Alta |
| **T-029 a T-030** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-031 a T-032** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-033 a T-036** | Media | Alto | Alta | 🟠 Alta |
| **T-037 a T-038** | Media | Medio | Alta | 🟠 Alta |
| **T-039 a T-040** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-041 a T-042** | Media | Medio | Alta | 🟠 Alta |
| **T-043 a T-045** | Media | Alto | Alta | 🟠 Alta |
| **T-046 a T-047** | Media | Alto | Alta | 🟠 Alta |
| **T-048 a T-049** | Media | Medio | Alta | 🟠 Alta |

---

## 18. Estados Compuestos y Sub-Máquinas

### 18.1. Estado Compuesto: TransformingData

```plantuml
@startuml UC07_TransformingData_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: TransformingData (疾風)

[*] --> fork

state "Aplicar Transformación Base" as TransBase {
    [*] --> Transformando
    state Transformando {
        entry / aplicar mapeo de campos
        do / transformar formatos de fecha
        do / transformar formatos de identificadores
        do / transformar datos genealógicos
        exit / retornar datos transformados
    }
    Transformando --> Transformado : [transformación OK]
    Transformando --> Error : [transformación falla]
    Transformado --> [*]
    Error --> [*]
}

state "Aplicar Transformación Custom" as TransCustom {
    [*] --> TransformandoCustom
    state TransformandoCustom {
        entry / validar script en sandbox
        do / ejecutar script custom
        exit / retornar datos transformados
    }
    TransformandoCustom --> TransformadoCustom : [script OK]
    TransformandoCustom --> ErrorCustom : [script falla]
    TransformadoCustom --> [*]
    ErrorCustom --> [*]
}

fork --> TransBase
fork --> TransCustom

TransBase --> join
TransCustom --> join

join --> Resultado

state Resultado {
    entry / consolidar resultados
    do / si ambos OK → continuar
    do / si alguno falla → retornar error
    exit / retornar resultado
}

Resultado --> [*] : [ambos OK]
Resultado --> [*] : [alguno falla]

note right of TransBase
  **Transformación Base:**
  - Aplicar mapeo de campos
  - Transformar formatos de fecha
  - Transformar formatos de identificadores
  - Transformar datos genealógicos
end note

note right of TransCustom
  **Transformación Custom:**
  - Validar script en sandbox
  - Ejecutar script custom
  - Retornar datos transformados
end note

note right of Resultado
  **Consolidación:**
  - Ambos deben estar OK
  - Si alguno falla → error
end note

@enduml
```

### 18.2. Estado Compuesto: ProcessingAsync

```plantuml
@startuml UC07_ProcessingAsync_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: ProcessingAsync (疾風)

[*] --> fork

state "Procesar Lote 1" as Lote1 {
    [*] --> ProcesandoLote1
    state ProcesandoLote1 {
        entry / cargar lote 1
        do / procesar registros del lote 1
        do / actualizar checkpoint
        exit / retornar resultado
    }
    ProcesandoLote1 --> Lote1Completado : [lote OK]
    ProcesandoLote1 --> Lote1Fallido : [lote falla]
    Lote1Completado --> [*]
    Lote1Fallido --> [*]
}

state "Procesar Lote 2" as Lote2 {
    [*] --> ProcesandoLote2
    state ProcesandoLote2 {
        entry / cargar lote 2
        do / procesar registros del lote 2
        do / actualizar checkpoint
        exit / retornar resultado
    }
    ProcesandoLote2 --> Lote2Completado : [lote OK]
    ProcesandoLote2 --> Lote2Fallido : [lote falla]
    Lote2Completado --> [*]
    Lote2Fallido --> [*]
}

state "Procesar Lote N" as LoteN {
    [*] --> ProcesandoLoteN
    state ProcesandoLoteN {
        entry / cargar lote N
        do / procesar registros del lote N
        do / actualizar checkpoint
        exit / retornar resultado
    }
    ProcesandoLoteN --> LoteNCompletado : [lote OK]
    ProcesandoLoteN --> LoteNFallido : [lote falla]
    LoteNCompletado --> [*]
    LoteNFallido --> [*]
}

fork --> Lote1
fork --> Lote2
fork --> LoteN

Lote1 --> join
Lote2 --> join
LoteN --> join

join --> Consolidar

state Consolidar {
    entry / consolidar resultados
    do / si todos OK → continuar
    do / si alguno falla → rollback
    exit / retornar resultado
}

Consolidar --> [*] : [todos OK]
Consolidar --> [*] : [alguno falla]

note right of Lote1
  **Lote 1:**
  - Cargar lote 1
  - Procesar registros
  - Actualizar checkpoint
end note

note right of Lote2
  **Lote 2:**
  - Cargar lote 2
  - Procesar registros
  - Actualizar checkpoint
end note

note right of LoteN
  **Lote N:**
  - Cargar lote N
  - Procesar registros
  - Actualizar checkpoint
end note

note right of Consolidar
  **Consolidación:**
  - Todos deben estar OK
  - Si alguno falla → rollback
end note

@enduml
```

### 18.3. Estado Compuesto: NotifyingStakeholders

```plantuml
@startuml UC07_NotifyingStakeholders_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: NotifyingStakeholders (疾風)

[*] --> fork

state "Notificar al DMS" as NotifDMS {
    [*] --> EnviandoDMS
    state EnviandoDMS {
        entry / preparar notificación
        do / enviar email
        do / enviar push
        exit / confirmar envío
    }
    EnviandoDMS --> ConfirmadoDMS : [envío OK]
    ConfirmadoDMS --> [*]
}

state "Notificar al Admin" as NotifAdmin {
    [*] --> EnviandoAdmin
    state EnviandoAdmin {
        entry / preparar notificación
        do / enviar email
        do / enviar push
        exit / confirmar envío
    }
    EnviandoAdmin --> ConfirmadoAdmin : [envío OK]
    ConfirmadoAdmin --> [*]
}

fork --> NotifDMS
fork --> NotifAdmin

NotifDMS --> join
NotifAdmin --> join

join --> ConsolidarNotif

state ConsolidarNotif {
    entry / consolidar resultados
    do / si todas OK → continuar
    do / si alguna falla → best effort
    exit / retornar resultado
}

ConsolidarNotif --> [*] : [notificaciones enviadas]

note right of NotifDMS
  **Notificación DMS:**
  - Email + Push
  - Información de importación
  - Reporte disponible
end note

note right of NotifAdmin
  **Notificación Admin:**
  - Email + Push
  - Información de importación
  - Estado de validación
end note

@enduml
```

---

## 19. Regiones Ortogonales (Concurrencia)

### 19.1. Concurrencia en TransformingData

El estado `TransformingData` tiene **2 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Aplicar Transformación Base** | Transformación estándar de datos | < 200ms por 1000 registros |
| **Aplicar Transformación Custom** | Transformación custom con script | < 500ms por 1000 registros |

**Sincronización:** Ambas regiones deben completar antes de continuar.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Ambas OK** | Continuar con ValidatingData |
| **Transformación Base falla** | Retornar error |
| **Transformación Custom falla** | Retornar error |
| **Ambas fallan** | Retornar error con detalles de ambos fallos |

### 19.2. Concurrencia en ProcessingAsync

El estado `ProcessingAsync` tiene **N regiones ortogonales** (una por lote) que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Procesar Lote 1** | Procesamiento del primer lote | < 1000ms |
| **Procesar Lote 2** | Procesamiento del segundo lote | < 1000ms |
| **Procesar Lote N** | Procesamiento del enésimo lote | < 1000ms |

**Sincronización:** Todas las regiones deben completar antes de continuar.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Todos OK** | Continuar con PersistingBatch |
| **Algún lote falla** | Ejecutar rollback completo |
| **Todos fallan** | Ejecutar rollback completo + alertar SRE |

### 19.3. Concurrencia en NotifyingStakeholders

El estado `NotifyingStakeholders` tiene **2 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificar al DMS** | Notificación al Data Migration Specialist | < 500ms | 2000ms |
| **Notificar al Admin** | Notificación al Administrador | < 500ms | 2000ms |

**Sincronización:** Ambas regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Todas OK** | Continuar con NotifyingSENASA |
| **Alguna falla** | Continuar con best effort (no bloquea) |
| **Todas fallan** | Continuar con best effort + alertar SRE |

### 19.4. Concurrencia en SealingEvents

El estado `SealingEvents` tiene **4 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **SHA-512 hash** | Cálculo de hash SHA-512 del evento | < 10ms |
| **Ed25519 signature** | Firma clásica Ed25519 | < 5ms |
| **ML-DSA-65 signature** | Firma post-cuántica ML-DSA-65 | < 100ms |
| **RFC 3161 timestamp** | Solicitud de timestamp a TSA | < 50ms |

**Sincronización:** Todas las regiones deben completar antes de crear LTV Archive.

### 19.5. Concurrencia en EmittingEvents

El estado `EmittingEvents` tiene **4 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **ImportacionCompletada** | Publicar evento ImportacionCompletada | < 20ms |
| **IdentificadorAsignado** | Publicar evento IdentificadorAsignado | < 20ms |
| **DuplicadoDetectado** | Publicar evento DuplicadoDetectado | < 20ms |
| **ProgresoActualizado** | Publicar evento ProgresoActualizado | < 20ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado.

### 19.6. Concurrencia en NotifyingSENASA y NotifyingStudBooks

Estos estados tienen **2 regiones ortogonales** implícitas:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Enviar notificación** | Enviar notificación a organismo | < 2000ms |
| **Esperar confirmación** | Esperar confirmación de recepción | < 1000ms |

---

## 20. Historias y Checkpoints

### 20.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **TransformingData** | Deep History | Recovery tras fallo de transformación |
| **ProcessingAsync** | Deep History | Recovery tras fallo de procesamiento de lote |
| **PersistingBatch** | Deep History | Recovery tras fallo de persistencia |
| **RegisteringGenealogy** | Deep History | Recovery tras fallo de registro de genealogía |
| **RegularizingEquinos** | Deep History | Recovery tras fallo de regularización |
| **EmittingEvents** | Deep History | Recovery tras fallo de emisión de eventos |
| **SealingEvents** | Deep History | Recovery tras fallo de sellado |
| **NotifyingStakeholders** | Deep History | Recovery tras fallo de notificación |
| **NotifyingSENASA** | Shallow History | Recovery tras fallo de SENASA |
| **NotifyingStudBooks** | Shallow History | Recovery tras fallo de stud books |
| **GeneratingReport** | Deep History | Recovery tras fallo de generación de reporte |
| **Importacion.EnProgreso** | Deep History | Recovery tras fallo de importación |
| **Batch.Procesando** | Deep History | Recovery tras fallo de batch |
| **Registro.Transformado** | Deep History | Recovery tras fallo de registro |
| **Job.Ejecutando** | Shallow History | Recovery tras fallo de job |
| **Error.EnAnálisis** | Shallow History | Recovery tras fallo de análisis de error |

### 20.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `ValidatingAuth` | Token validado | Re-validar no necesario |
| **CP-02** | After `ValidatingPerms` | Permisos validados | Re-validar no necesario |
| **CP-03** | After `ValidatingFile` | Archivo validado | Re-validar no necesario |
| **CP-04** | After `ParsingFile` | Datos parseados | Re-parsear no necesario |
| **CP-05** | After `ConfiguringMapping` | Mapeo configurado | Re-configurar no necesario |
| **CP-06** | After `TransformingData` | Datos transformados | Re-transformar no necesario |
| **CP-07** | After `ValidatingData` | Datos validados | Re-validar no necesario |
| **CP-08** | After `DetectingDuplicates` | Detección completada | Re-detectar no necesario |
| **CP-09** | After `ResolvingDuplicates` | Duplicados resueltos | Re-resolver no necesario |
| **CP-10** | After `AssigningIDs` | IDs asignados | Re-asignar no necesario |
| **CP-11** | After `ProcessingAsync` | Lotes procesados | Rollback si falla siguiente |
| **CP-12** | After `PersistingBatch` | Registros persistidos | Rollback si falla siguiente |
| **CP-13** | After `RegisteringGenealogy` | Genealogía registrada | Rollback si falla siguiente |
| **CP-14** | After `RegularizingEquinos` | Equinos marcados | Rollback si falla siguiente |
| **CP-15** | After `EmittingEvents` | Eventos emitidos | Re-emitir no necesario |
| **CP-16** | After `SealingEvents` | Eventos sellados | Re-sellar no necesario |
| **CP-17** | After `NotifyingStakeholders` | Notificaciones enviadas | Re-enviar no necesario |
| **CP-18** | After `NotifyingSENASA` | SENASA notificado | Re-notificar no necesario |
| **CP-19** | After `NotifyingStudBooks` | Stud books notificados | Re-notificar no necesario |
| **CP-20** | After `GeneratingReport` | Reporte generado | Re-generar no necesario |

### 20.3. Estrategia de Recovery

```plantuml
@startuml UC07_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar último checkpoint;

if (¿Checkpoint disponible?) then (Sí)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-11, CP-12, CP-13 o CP-14?) then (Sí)
        :Datos ya persistidos;
        :Verificar si necesita rollback;
    else (No)
        :Reanudar desde checkpoint;
    endif
else (No)
    :Reiniciar desde Idle;
    :Actor debe re-iniciar importación;
endif

:Continuar flujo normal;

stop

@enduml
```

---

## 21. Matriz de Estados vs. Actividades

### 21.1. Mapeo Completo

| Estado UC07 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Esperar trigger | — |
| **ValidatingAuth** | Validar autenticación con SHUGO | < 50ms |
| **ValidatingPerms** | Validar permisos con SHUGO | < 50ms |
| **ValidatingFile** | Validar formato y tamaño + calcular checksum | < 100ms |
| **ParsingFile** | Parsear archivo según formato | < 500ms por MB |
| **ConfiguringMapping** | Aplicar mapeo de campos | < 100ms |
| **TransformingData** | Transformar datos legacy | < 300ms por 1000 registros |
| **ValidatingData** | Validar datos transformados | < 200ms por 1000 registros |
| **DetectingDuplicates** | Integrar con UMA-05 | < 1000ms |
| **ResolvingDuplicates** | Resolución manual de duplicados | Variable (depende de intervención manual) |
| **Paused** | Esperar intervención manual | Variable |
| **AssigningIDs** | Integrar con UMA-04 | < 500ms |
| **HandlingFallbackAssignment** | Asignar IDs localmente | < 100ms |
| **ProcessingAsync** | Procesar lotes | Variable (depende del volumen) |
| **PersistingBatch** | Persistir en BD | < 80ms por lote |
| **RegisteringGenealogy** | Integrar con UMA-11 | < 500ms |
| **RegularizingEquinos** | Integrar con UMA-03 | < 500ms |
| **EmittingEvents** | Emitir eventos de dominio | < 20ms |
| **SealingEvents** | Sellar con PQC + LTV | < 500ms |
| **NotifyingStakeholders** | Notificar a DMS y Admin | < 500ms |
| **NotifyingSENASA** | Notificar a SENASA | < 2000ms |
| **HandlingFallbackNotification** | Crear job de notificación diferida | < 100ms |
| **NotifyingStudBooks** | Notificar a stud books | < 2000ms |
| **GeneratingReport** | Generar reporte estadístico | < 1000ms |
| **Completed** | Retornar 200 OK + notificar + métricas + log | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **Cancelled** | Retornar cancelación | < 10ms |
| **EventPending** | Buffer + retry | Variable |
| **DLQ** | Intervención manual | Variable |

### 21.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (sin DNA)** | 2000ms | 3200ms | 3500ms |
| **Happy Path (con DNA)** | Variable | Variable | Variable |
| **Con fallback de asignación** | 2100ms | 3300ms | 3600ms |
| **Con fallback de notificación** | 2100ms | 3300ms | 3600ms |
| **Con fallback de sellado** | 2500ms | 3700ms | 4000ms |
| **Con resolución de duplicados** | 24h | 48h | 72h |
| **Con rollback** | 1h | 2h | 3h |

---

## 22. Matriz de Estados vs. Requisitos

### 22.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-001, RF-002 | 2.2% |
| **ValidatingAuth** | RF-029 | 1.1% |
| **ValidatingPerms** | RF-030 | 1.1% |
| **ValidatingFile** | RF-006, RF-007, RF-008 | 3.3% |
| **ParsingFile** | RF-009 | 1.1% |
| **ConfiguringMapping** | RF-018, RF-019, RF-005 | 3.3% |
| **TransformingData** | RF-017, RF-020 | 2.2% |
| **ValidatingData** | RF-011 a RF-013 | 3.3% |
| **DetectingDuplicates** | RF-025, RF-026 | 2.2% |
| **ResolvingDuplicates** | RF-029, RF-030 | 2.2% |
| **Paused** | RF-044, RF-045 | 2.2% |
| **AssigningIDs** | RF-032, RF-033 | 2.2% |
| **HandlingFallbackAssignment** | RF-038 | 1.1% |
| **ProcessingAsync** | RF-039, RF-040 | 2.2% |
| **PersistingBatch** | RF-047 | 1.1% |
| **RegisteringGenealogy** | RF-061 | 1.1% |
| **RegularizingEquinos** | RF-062 | 1.1% |
| **EmittingEvents** | RF-073 a RF-077 | 5.5% |
| **SealingEvents** | RF-075 | 1.1% |
| **NotifyingStakeholders** | RF-041, RF-042 | 2.2% |
| **NotifyingSENASA** | RF-039 | 1.1% |
| **HandlingFallbackNotification** | RF-043 | 1.1% |
| **NotifyingStudBooks** | RF-040 | 1.1% |
| **GeneratingReport** | RF-056 a RF-059 | 4.4% |
| **Completed** | RF-084, RF-090, RF-091 | 3.3% |
| **Failed** | RF-086 a RF-089 | 4.4% |
| **Cancelled** | RF-046 | 1.1% |
| **EventPending** | RF-082, RF-083 | 2.2% |
| **DLQ** | RF-083 | 1.1% |
| **TOTAL** | **91 RFs** | **100%** |

### 22.2. Cobertura de Requisitos No Funcionales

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

---

## 23. Consideraciones de Concurrencia y Race Conditions

### 23.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble importación del mismo archivo | Dos DMS importan el mismo archivo simultáneamente | Database constraint `UNIQUE(archivo_checksum, tenant_id)` + transaction isolation |
| **RC-002** | Doble asignación de UELN | Dos importaciones reciben mismo UELN | Database constraint `UNIQUE(ueln)` + sequence generator |
| **RC-003** | Doble asignación de código de caso | Dos importaciones reciben mismo código | Database constraint `UNIQUE(codigo_caso)` + sequence generator |
| **RC-004** | Doble procesamiento de lote | Dos jobs procesan el mismo lote simultáneamente | Distributed lock en Redis |
| **RC-005** | Doble emisión de certificado | Dos emisiones simultáneas para misma importación | Optimistic locking con `version` field |
| **RC-006** | Doble notificación a SENASA | Dos notificaciones simultáneas | Idempotency key + distributed lock |
| **RC-007** | Doble notificación a stud books | Dos notificaciones simultáneas | Idempotency key + distributed lock |
| **RC-008** | Doble detección de duplicados | Dos detecciones simultáneas | Distributed lock en UMA-05 |
| **RC-009** | Doble asignación de IDs | Dos asignaciones simultáneas | Distributed lock en UMA-04 |
| **RC-010** | Doble registro de genealogía | Dos registros simultáneos | Distributed lock en UMA-11 |

### 23.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001, RC-002, RC-003 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-005 | `version` field en importaciones |
| **Distributed Locks** | RC-004, RC-006, RC-007, RC-008, RC-009, RC-010 | Redis lock con TTL |
| **Transaction Isolation** | RC-001 | READ COMMITTED + SERIALIZABLE para operaciones críticas |
| **Idempotency Keys** | RC-006, RC-007 | `idempotency_key` en requests |
| **State Machines** | RC-004, RC-005 | Validación de transiciones de estado |

### 23.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC07_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados (疾風)

state "TransformingData" as TD {
    state "Aplicar Transformación Base" as TB
    state "Aplicar Transformación Custom" as TC
    
    TB --> TC : [paralelo]
}

state "ProcessingAsync" as PA {
    state "Procesar Lote 1" as L1
    state "Procesar Lote 2" as L2
    state "Procesar Lote N" as LN
    
    L1 --> L2 : [paralelo]
    L2 --> LN : [paralelo]
}

state "SealingEvents" as SE {
    state "SHA-512 hash" as SHA
    state "Ed25519 signature" as ED
    state "ML-DSA-65 signature" as ML
    state "RFC 3161 timestamp" as TS
    
    SHA --> ED : [paralelo]
    ED --> ML : [paralelo]
    ML --> TS : [paralelo]
}

state "NotifyingStakeholders" as NS {
    state "Notificar DMS" as ND
    state "Notificar Admin" as NA
    
    ND --> NA : [paralelo]
}

note right of TD
  **Regiones ortogonales:**
  2 transformaciones en paralelo
end note

note right of PA
  **Regiones ortogonales:**
  N lotes en paralelo
end note

note right of SE
  **Regiones ortogonales:**
  4 operaciones criptográficas en paralelo
end note

note right of NS
  **Regiones ortogonales:**
  2 notificaciones en paralelo
end note

@enduml
```

---

## 24. Consideraciones de Performance

### 24.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **ValidatingAuth** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **ValidatingPerms** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **ValidatingFile** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ParsingFile** | 250ms | 450ms | 500ms | < 500ms/MB | 2000ms |
| **ConfiguringMapping** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **TransformingData** | 150ms | 270ms | 300ms | < 300ms/1000 | 1000ms |
| **ValidatingData** | 100ms | 180ms | 200ms | < 200ms/1000 | 1000ms |
| **DetectingDuplicates** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **ResolvingDuplicates** | Variable | Variable | Variable | Variable | 24h |
| **Paused** | Variable | Variable | Variable | Variable | 72h |
| **AssigningIDs** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **HandlingFallbackAssignment** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **ProcessingAsync** | Variable | Variable | Variable | Variable | 24h |
| **PersistingBatch** | 40ms | 70ms | 80ms | < 80ms/lote | 500ms |
| **RegisteringGenealogy** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **RegularizingEquinos** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **EmittingEvents** | 10ms | 18ms | 20ms | < 20ms | 1000ms |
| **SealingEvents** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **NotifyingStakeholders** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **NotifyingSENASA** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **HandlingFallbackNotification** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **NotifyingStudBooks** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **GeneratingReport** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **Completed** | 50ms | 90ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 9ms | 10ms | < 10ms | — |
| **Cancelled** | 5ms | 9ms | 10ms | < 10ms | — |
| **EventPending** | 500ms | 1000ms | 1500ms | < 1500ms | 10000ms |
| **DLQ** | — | — | — | — | — |

### 24.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Cache de autenticación** | ValidatingAuth | -80% latencia | SHUGO token cache |
| **Cache de permisos** | ValidatingPerms | -80% latencia | SHUGO policies cache |
| **Cache de validaciones** | ValidatingFile, ValidatingData | -50% latencia | Redis cache (1h TTL) |
| **Cache de mapeos** | ConfiguringMapping | -50% latencia | Redis cache |
| **Forks paralelos** | TransformingData, ProcessingAsync, SealingEvents, NotifyingStakeholders | -40% latencia total | Secciones 18, 19 |
| **Batch inserts** | PersistingBatch | -40% latencia | Múltiples INSERTs en una query |
| **Async notifications** | NotifyingStakeholders, NotifyingSENASA, NotifyingStudBooks | No bloquea | NOTIFY event-driven |
| **Async sealing** | SealingEvents | No bloquea | Buffer + retry |
| **Circuit breakers** | DetectingDuplicates, AssigningIDs, NotifyingSENASA, NotifyingStudBooks | Previene cascading failures | Resilience4j |
| **Fallback a asignación local** | HandlingFallbackAssignment | No bloquea | Asignación local |
| **Fallback a detección local** | DetectingDuplicates | No bloquea | Detección local |
| **Fallback a notificación diferida** | HandlingFallbackNotification | No bloquea | Job scheduler |
| **Checkpointing** | ProcessingAsync, PersistingBatch | Recovery rápido | CheckpointManager |

### 24.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **Parsing de archivos grandes** | ParsingFile | I/O intensivo | Streaming + chunking | Data Architect |
| **Detección de duplicados** | DetectingDuplicates | ML inference intensivo | GPU + caching | ML Engineer |
| **Asignación de IDs** | AssigningIDs | Contención en secuencias | Distributed locks | Architect |
| **Sellado PQC** | SealingEvents | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | NotifyingStakeholders, NotifyingSENASA, NotifyingStudBooks | Múltiples destinos | Batch notifications | Integration Lead |
| **Transformación custom** | TransformingData | Scripts complejos | Sandbox optimization | Data Architect |
| **Generación de reportes** | GeneratingReport | Agregaciones complejas | Pre-computation | Data Architect |
| **Resolución manual de duplicados** | ResolvingDuplicates | Proceso humano | UI optimizada + capacitación | UX Designer |

---

## 25. Consideraciones Regulatorias, de Compliance y Éticas

### 25.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC07 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en AssigningIDs | Unit test |
| **UELN Standard** | Formato de UELN | Validación en AssigningIDs | Unit test |
| **SENASA Res. 211/2019** | Notificación de importaciones | NotifyingSENASA | Integration test |
| **Stud Book Standards** | Notificación de importaciones | NotifyingStudBooks | Integration test |
| **GDPR Art. 25** | Privacy by design | Cifrado de datos legacy, audit trail | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en identificadores | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en SealingEvents | Crypto audit |
| **RFC 3161** | Timestamp | TSA timestamp en SealingEvents | Crypto audit |

### 25.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Legacy Data)** | Cifrado AES-256-GCM | Privacy audit |
| **Consent** | Consentimiento explícito para importación | Consent tracking |
| **Transparency** | Reporte estadístico completo | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios para importación | Privacy audit |
| **Purpose Limitation** | Solo para migración de datos | Privacy audit |

### 25.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Inicio de importación** | ✅ Sí | Permanente | Auditores |
| **Validación de archivo** | ✅ Sí | Permanente | Auditores |
| **Transformación de datos** | ✅ Sí | Permanente | Auditores |
| **Detección de duplicados** | ✅ Sí | Permanente | Auditores |
| **Asignación de IDs** | ✅ Sí | Permanente | Auditores |
| **Persistencia en BD** | ✅ Sí | Permanente | Auditores |
| **Notificaciones** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Rollbacks** | ✅ Sí | Permanente | Auditores |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 25.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | AssigningIDs |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | AssigningIDs |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | NotifyingSENASA |
| **Stud Book Standards: Notificación** | ✅ Cumplido | NotifyingStudBooks |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | Cifrado + audit trail |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en SealingEvents |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en SealingEvents |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en identificadores |

---

## 26. Trazabilidad

### 26.1. Trazabilidad hacia Atrás

| Elemento de la Máquina de Estados | Origen |
|-----------------------------------|--------|
| **Estados** | `03_Activity_Diagram.md` (actividades) |
| **Transiciones** | `01_Requirements_Specification.md` (flujos) |
| **Guardas** | `03_Business_Rules_Catalog.md` (reglas) |
| **Efectos** | `07_Domain_Events_Contract.md` (eventos) |
| **Entry/Exit Actions** | `09_NFR_and_Performance_Targets.md` (SLAs) |

### 26.2. Trazabilidad hacia Adelante

| Elemento de la Máquina de Estados | Destino |
|-----------------------------------|---------|
| **Estados** | `08_Final_Class_Design.md` (implementación) |
| **Transiciones** | `07_Sequence_Diagram.md` (interacciones) |
| **Guardas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Efectos** | `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Entry/Exit Actions** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 26.3. Matriz de Trazabilidad de Estados

| Estado | Actividades (03) | RFs (01) | RNFs (01) | Reglas (03) | APIs (06) | Eventos (07) | Tests (13) |
|--------|------------------|----------|-----------|-------------|-----------|--------------|------------|
| **Idle** | Esperar trigger | RF-001, RF-002 | RNF-029, RNF-030 | — | — | — | UMA-07-T-S-01 |
| **ValidatingAuth** | Validar autenticación | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-07-T-S-01 |
| **ValidatingPerms** | Validar permisos | RF-030 | RNF-030 | — | SHUGO TORII | — | UMA-07-T-S-02 |
| **ValidatingFile** | Validar formato y tamaño | RF-006, RF-007, RF-008 | RNF-031 | BR-UMA-159 a BR-161 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-01 |
| **ParsingFile** | Parsear archivo | RF-009 | RNF-001 | BR-UMA-162 | POST /v1/importaciones/iniciar | — | UMA-07-T-I-01 |
| **ConfiguringMapping** | Aplicar mapeo | RF-018, RF-019, RF-005 | RNF-031 | BR-UMA-171, BR-172, BR-159 | POST/GET /v1/importaciones/mapeo | — | UMA-07-T-U-02 |
| **TransformingData** | Transformar datos | RF-017, RF-020 | RNF-005 | BR-UMA-170, BR-173 | POST /v1/importaciones/iniciar | — | UMA-07-T-I-02 |
| **ValidatingData** | Validar datos | RF-011 a RF-013 | RNF-031 | BR-UMA-164 a BR-166 | POST /v1/importaciones/iniciar | — | UMA-07-T-U-03 |
| **DetectingDuplicates** | Detectar duplicados | RF-025, RF-026 | RNF-008 | BR-UMA-178, BR-179 | UMA-05 | DuplicadoDetectado | UMA-07-T-I-03 |
| **ResolvingDuplicates** | Resolver duplicados | RF-029, RF-030 | RNF-019 | BR-UMA-182, BR-183 | POST /v1/importaciones/{id}/duplicados | DuplicadoDetectado | UMA-07-T-I-04 |
| **Paused** | Esperar intervención | RF-044, RF-045 | RNF-019 | BR-UMA-196, BR-197 | POST /v1/importaciones/{id}/pausar | ImportacionPausada | UMA-07-T-I-05 |
| **AssigningIDs** | Asignar IDs | RF-032, RF-033 | RNF-010 | BR-UMA-185, BR-186 | UMA-04 | IdentificadorAsignado | UMA-07-T-I-06 |
| **HandlingFallbackAssignment** | Fallback asignación | RF-038 | RNF-017 | BR-UMA-191 | — | IdentificadorAsignado | UMA-07-T-I-07 |
| **ProcessingAsync** | Procesar lotes | RF-039, RF-040 | RNF-001 | BR-UMA-192, BR-193 | POST /v1/importaciones/iniciar | LoteProcesado, ProgresoActualizado | UMA-07-T-I-08 |
| **PersistingBatch** | Persistir en BD | RF-047 | RNF-014 | BR-UMA-200 | — | — | UMA-07-T-I-09 |
| **RegisteringGenealogy** | Registrar genealogía | RF-061 | RNF-008 | BR-UMA-214 | UMA-11 | — | UMA-07-T-I-10 |
| **RegularizingEquinos** | Marcar para regularización | RF-062 | RNF-008 | BR-UMA-215 | UMA-03 | — | UMA-07-T-I-11 |
| **EmittingEvents** | Emitir eventos | RF-073 a RF-077 | RNF-051 | — | Kafka | ImportacionIniciada, ImportacionCompletada, etc. | UMA-07-T-I-12 |
| **SealingEvents** | Sellar eventos | RF-075 | RNF-062, RNF-063 | BR-UMA-135 | KIZUSHI | EventSealed | UMA-07-T-I-13 |
| **NotifyingStakeholders** | Notificar stakeholders | RF-041, RF-042 | RNF-019 | BR-UMA-141, BR-142 | NOTIFY | — | UMA-07-T-I-14 |
| **NotifyingSENASA** | Notificar SENASA | RF-039 | RNF-019 | BR-UMA-139 | SENASA | — | UMA-07-T-I-15 |
| **HandlingFallbackNotification** | Notificación diferida | RF-043 | RNF-019 | BR-UMA-143 | — | — | UMA-07-T-I-16 |
| **NotifyingStudBooks** | Notificar stud books | RF-040 | RNF-019 | BR-UMA-140 | Stud Books | — | UMA-07-T-I-17 |
| **GeneratingReport** | Generar reporte | RF-056 a RF-059 | RNF-001 | BR-UMA-209 a BR-212 | GET /v1/importaciones/{id}/reporte | ImportacionCompletada | UMA-07-T-I-18 |
| **Completed** | Completado | RF-084, RF-090, RF-091 | RNF-001 a RNF-003, RNF-057 | — | POST /v1/importaciones/iniciar | ImportacionCompletada | UMA-07-T-E-01 |
| **Failed** | Fallido | RF-086 a RF-089 | RNF-016 | — | — | ImportacionFallida | UMA-07-T-S-03 a S-10 |
| **Cancelled** | Cancelado | RF-046 | RNF-062 | — | POST /v1/importaciones/{id}/cancelar | ImportacionCancelada | UMA-07-T-S-11 |
| **EventPending** | Evento pendiente | RF-082, RF-083 | RNF-019 | — | KIZUSHI | — | UMA-07-T-I-19 |
| **DLQ** | Dead Letter Queue | RF-083 | RNF-019 | — | KIZUSHI | — | UMA-07-T-I-20 |

---

## 27. ADRs de la Máquina de Estados

### 27.1. ADR-SM-UC07-001: Seis Máquinas de Estados Separadas

- **Estado**: ✅ Accepted
- **Contexto:** UC07 tiene múltiples perspectivas de estados: el proceso de importación, el ciclo de vida de la importación, el ciclo de vida del batch, el ciclo de vida del registro, el ciclo de vida del job y el ciclo de vida del error.
- **Decisión**: Modelar 6 máquinas de estados separadas pero relacionadas: una para el proceso de importación (28 estados), otra para el ciclo de vida de la importación (7 estados), otra para el ciclo de vida del batch (4 estados), otra para el ciclo de vida del registro (7 estados), otra para el ciclo de vida del job (5 estados), y otra para el ciclo de vida del error (5 estados).
- **Consecuencias**:
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de máquinas de estados
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre máquinas

### 27.2. ADR-SM-UC07-002: Estados Compuestos para Operaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de transformación de datos, procesamiento asíncrono, sellado criptográfico y notificación a stakeholders son procesos complejos con múltiples sub-pasos.
- **Decisión**: Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias**:
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 27.3. ADR-SM-UC07-003: Regiones Ortogonales para Transformación de Datos en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las transformaciones base y custom son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar regiones ortogonales en el estado `TransformingData` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-40% en transformación)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 27.4. ADR-SM-UC07-004: Regiones Ortogonales para Procesamiento de Lotes en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** El procesamiento de lotes es independiente entre lotes y puede ejecutarse en paralelo para reducir latencia total.
- **Decisión**: Usar regiones ortogonales en el estado `ProcessingAsync` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-60% en procesamiento)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 27.5. ADR-SM-UC07-005: Regiones Ortogonales para Operaciones Criptográficas en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones criptográficas (SHA-512, Ed25519, ML-DSA-65, RFC 3161 timestamp) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar regiones ortogonales en el estado `SealingEvents` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-30% en sellado)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 27.6. ADR-SM-UC07-006: History States para Recovery de Fallos Transitorios

- **Estado**: ✅ Accepted
- **Contexto:** Fallos transitorios en APIs externas (UMA-03, UMA-04, UMA-05, SENASA, Stud Books) no deben requerir reinicio completo de la importación.
- **Decisión**: Usar History States (deep history) en estados críticos para permitir recovery sin perder progreso.
- **Consecuencias**:
  - ✅ Mejor experiencia de usuario (no reiniciar desde cero)
  - ✅ Reducción de tiempo de recovery
  - ✅ Resiliencia ante fallos transitorios
  - ⚠️ Complejidad de implementación de checkpoints
  - ⚠️ Requiere storage de estado histórico
  - ⚠️ Posible inconsistencia si checkpoint está corrupto

### 27.7. ADR-SM-UC07-007: Estados de Fallo Explícitos (Failed, Cancelled, EventPending, DLQ)

- **Estado**: ✅ Accepted
- **Contexto:** Los fallos no son excepciones raras; son parte normal del flujo que debe modelarse explícitamente.
- **Decisión**: Modelar 4 estados de fallo/recovery explícitos en lugar de manejar fallos como excepciones no modeladas.
- **Consecuencias**:
  - ✅ Todos los caminos de fallo documentados
  - ✅ Recovery strategies explícitas
  - ✅ Mejor debugging y monitoring
  - ⚠️ Diagrama más complejo
  - ⚠️ Requiere manejo de cada estado de fallo
  - ⚠️ Necesita alertas y dashboards para estados de fallo

### 27.8. ADR-SM-UC07-008: Estados de Fallback (HandlingFallbackAssignment, HandlingFallbackNotification)

- **Estado**: ✅ Accepted
- **Contexto:** Cuando APIs externas (UMA-04, SENASA, Stud Books) fallan, el sistema debe continuar con funcionalidad reducida sin bloquear la importación.
- **Decisión**: Modelar `HandlingFallbackAssignment` y `HandlingFallbackNotification` como estados explícitos con transiciones específicas.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Audit trail de fallbacks
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoreo de uso de fallbacks

### 27.9. ADR-SM-UC07-009: Estados de Job con Ciclo de Vida Completo

- **Estado**: ✅ Accepted
- **Contexto:** Los jobs de procesamiento asíncrono tienen un ciclo de vida completo desde pendiente hasta completado/fallido/cancelado, con estados intermedios críticos.
- **Decisión**: Modelar 5 estados del job: `Pendiente`, `Ejecutando`, `Completado`, `Fallido`, `Cancelado`.
- **Consecuencias**:
  - ✅ Ciclo de vida completo documentado
  - ✅ Transiciones explícitas y validadas
  - ✅ Fácil extensión a nuevos estados
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere sincronización con máquina del proceso
  - ⚠️ Necesita validación de invariantes

### 27.10. ADR-SM-UC07-010: Estados de Error con Ciclo de Vida Completo

- **Estado**: ✅ Accepted
- **Contexto:** Los errores detectados durante la importación tienen un ciclo de vida completo desde detectado hasta resuelto/ignorado/escalado, con estados intermedios críticos.
- **Decisión**: Modelar 5 estados del error: `Detectado`, `EnAnálisis`, `Resuelto`, `Ignorado`, `Escalado`.
- **Consecuencias**:
  - ✅ Ciclo de vida completo documentado
  - ✅ Transiciones explícitas y validadas
  - ✅ Fácil extensión a nuevos estados
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere sincronización con máquina del proceso
  - ⚠️ Necesita validación de invariantes

---

## 28. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-UC07-001** | Deadlock en regiones ortogonales | 2 | 5 | 10 | Timeouts explícitos + circuit breakers | Architect |
| **RISK-SM-UC07-002** | History state corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SM-UC07-003** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |
| **RISK-SM-UC07-004** | Estado huérfano no alcanzable | 1 | 3 | 3 | Validación automática en CI/CD | Tech Lead |
| **RISK-SM-UC07-005** | Performance degradation en estado SealingEvents | 3 | 4 | 12 | Async sealing + buffer + retry | Crypto Lead |
| **RISK-SM-UC07-006** | UMA-05 no responde en timeout | 3 | 4 | 12 | Circuit breaker + fallback a detección local | Integration Lead |
| **RISK-SM-UC07-007** | SENASA no responde en timeout | 3 | 3 | 9 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-SM-UC07-008** | Stud Books no responden en timeout | 3 | 3 | 9 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-SM-UC07-009** | UMA-04 no responde en timeout | 3 | 4 | 12 | Circuit breaker + fallback a asignación local | Integration Lead |
| **RISK-SM-UC07-010** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-SM-UC07-011** | Resolución manual tarda más de 24h | 3 | 3 | 9 | Escalado automático + alertas | Operations Lead |
| **RISK-SM-UC07-012** | Procesamiento asíncrono excede 24h | 2 | 4 | 8 | Monitoring + alertas + reintentos | SRE Lead |
| **RISK-SM-UC07-013** | Rollback no revierte todos los cambios | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-SM-UC07-014** | Checkpointing no guarda estado completo | 2 | 4 | 8 | Validation de checkpoints + recovery testing | SRE Lead |
| **RISK-SM-UC07-015** | Estados de error no se resuelven correctamente | 2 | 4 | 8 | Testing exhaustivo de estados de error | QA Lead |

---

## 29. Referencias Cruzadas

### 29.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-07) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-07) | Entidades y VOs |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | Integración bidireccional |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Máquina de estados global del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 29.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en estado SealingEvents |
| `11_Privacy_Framework.md` | Privacidad en estados de datos legacy |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 29.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Extensiones de UML |
| **SCXML** | W3C | https://www.w3.org/TR/scxml/ | State Chart XML |
| **XState** | David Khourshid | https://xstate.js.org/ | State machines en JS |
| **Akka FSM** | Lightbend | https://doc.akka.io/ | FSM en Scala/Java |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 29.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 30. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial de la máquina de estados con 6 máquinas (proceso + importación + batch + registro + job + error), 28 estados del proceso, 7 estados de importación, 4 estados de batch, 7 estados de registro, 5 estados de job, 5 estados de error, 100+ transiciones con guardas y efectos, 12 estados compuestos con sub-máquinas, 8 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 31. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados de la Importación en PlantUML (source code)
- **Anexo D:** Máquina de Estados del Batch en PlantUML (source code)
- **Anexo E:** Máquina de Estados del Registro en PlantUML (source code)
- **Anexo F:** Máquina de Estados del Job en PlantUML (source code)
- **Anexo G:** Máquina de Estados del Error en PlantUML (source code)
- **Anexo H:** Matriz de Estados vs. Actividades (CSV)
- **Anexo I:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo J:** Tabla Completa de Transiciones (CSV)
- **Anexo K:** Performance Benchmarks por Estado
- **Anexo L:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo M:** Ethics Compliance Checklist (GDPR Art. 25)
- **Anexo N:** Audit Trail Specification
- **Anexo O:** Job Lifecycle State Transitions
- **Anexo P:** Error Lifecycle State Transitions
- **Anexo Q:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo R:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo S:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo T:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo U:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)
- **Anexo V:** ISO 11784/11785 - Microchips de Animales
- **Anexo W:** UELN Standard (WAHO)
- **Anexo X:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo Y:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Z:** GDPR Art. 25 - Privacy by Design
- **Anexo AA:** RFC 3126 - Long-Term Validation
- **Anexo AB:** RFC 3161 - Timestamps
- **Anexo AC:** Lista de Formatos Legacy Soportados
- **Anexo AD:** Templates de Mapeo de Campos Predefinidos
- **Anexo AE:** Ejemplos de Transformación Custom
- **Anexo AF:** Procedimiento de Resolución Asistida de Duplicados
- **Anexo AG:** Procedimiento de Rollback Transaccional
- **Anexo AH:** Procedimiento de Recuperación ante Fallos
- **Anexo AI:** Procedimiento de Notificación Diferida
- **Anexo AJ:** Procedimiento de Asignación Local de IDs
- **Anexo AK:** Procedimiento de Detección Local de Duplicados

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico de la migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-07. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>