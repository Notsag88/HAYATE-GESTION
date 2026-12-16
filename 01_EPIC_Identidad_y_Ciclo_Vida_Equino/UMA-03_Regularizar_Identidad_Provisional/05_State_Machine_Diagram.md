# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 State Machines, Harel Statecharts, ISO/IEC/IEEE 29148, Ley 14.346, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Contexto: Relación con la Máquina de Estados Global del EPIC](#4-contexto-relación-con-la-máquina-de-estados-global-del-epic)
- [5. Máquina de Estados del Proceso de Regularización (UC03)](#5-máquina-de-estados-del-proceso-de-regularización-uc03)
- [6. Descripción Detallada de Estados](#6-descripción-detallada-de-estados)
- [7. Descripción Detallada de Transiciones](#7-descripción-detallada-de-transiciones)
- [8. Estados Compuestos y Sub-Máquinas](#8-estados-compuestos-y-sub-máquinas)
- [9. Regiones Ortogonales (Concurrencia)](#9-regiones-ortogonales-concurrencia)
- [10. Historias y Checkpoints](#10-historias-y-checkpoints)
- [11. Máquina de Estados del Equino (Vista Global desde UC03)](#11-máquina-de-estados-del-equino-vista-global-desde-uc03)
- [12. Matriz de Estados vs. Actividades](#12-matriz-de-estados-vs-actividades)
- [13. Matriz de Estados vs. Requisitos](#13-matriz-de-estados-vs-requisitos)
- [14. Consideraciones de Concurrencia y Race Conditions](#14-consideraciones-de-concurrencia-y-race-conditions)
- [15. Consideraciones de Performance](#15-consideraciones-de-performance)
- [16. Consideraciones Regulatorias y de Compliance](#16-consideraciones-regulatorias-y-de-compliance)
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs de la Máquina de Estados](#18-adrs-de-la-máquina-de-estados)
- [19. Riesgos Específicos](#19-riesgos-específicos)
- [20. Referencias Cruzadas](#20-referencias-cruzadas)
- [21. Historial de Cambios](#21-historial-de-cambios)
- [22. Anexos](#22-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-03: Regularizar Identidad Provisional** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de regularización** como el **ciclo de vida del equino** durante la transición de `NN` a `Activo`.

### 1.2. Doble Perspectiva

Este documento aborda **dos máquinas de estados complementarias**:

1. **Máquina de Estados del Proceso de Regularización (UC03)**: Modela el flujo interno del caso de uso, desde que el actor inicia la regularización hasta que el equino está completamente regularizado con DID definitivo. Esta máquina tiene estados como `Idle`, `ValidatingEquino`, `ValidatingDeadline`, `ValidatingLegalHold`, `ValidatingIdentifiers`, `MigratingDID`, `UpdatingState`, `CancellingAlerts`, `ResolvingLegalHold`, `Persisting`, `Sealing`, `NotifyingStakeholders`, `Completed`, `Failed`.

2. **Máquina de Estados del Equino (Vista Global)**: Modela cómo el UC03 interactúa con la máquina de estados global del equino definida en `02_Equine_Lifecycle_State_Model.md`. El UC03 transiciona el equino de estado `NN` a `Activo`, con preservación del DID provisional en el historial.

### 1.3. Particularidades de UMA-03 vs. UMA-01 y UMA-02

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) |
|---------|----------------------|-------------|------------------------|
| **Estado inicial del equino** | — | NN | NN |
| **Estado final del equino** | Activo | NN | **Activo** |
| **Operación principal** | Crear | Crear | **Actualizar + Migrar** |
| **Estados del proceso** | 13 | 15 | **17** (+ ValidatingLegalHold, MigratingDID, CancellingAlerts, ResolvingLegalHold, NotifyingStakeholders) |
| **Transiciones** | 28 | 32 | **38** (+ migración DID, cancelación alertas, resolución Legal Hold) |
| **Estados compuestos** | 3 | 4 | **5** (+ MigratingDID) |
| **Regiones ortogonales** | 2 | 3 | **4** (+ Notificaciones regulatorias) |
| **Migración de DID** | No | No | **Sí** (provisional → definitivo) |
| **Validación regulatoria** | Opcional | Opcional | **Obligatoria** (SENASA/Stud Book) |
| **Legal Hold** | No aplica | Opcional | **Debe resolverse** |
| **Cancelación de alertas** | No | No | **Sí** (4 alertas) |
| **Notificaciones regulatorias** | No | No | **Sí** (SENASA, Stud Book) |
| **Preservación de historial** | No | No | **Sí** (DID provisional en historial) |

### 1.4. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC03
2. **Documentar estados y transiciones** del proceso de regularización
3. **Especificar guardas y efectos** de cada transición
4. **Integrar con la máquina global** del ciclo de vida del equino
5. **Identificar estados compuestos** y regiones ortogonales
6. **Modelar concurrencia** con regiones ortogonales (validaciones, migración, notificaciones)
7. **Servir como contrato** entre negocio, desarrollo, legal y QA
8. **Facilitar la trazabilidad** desde requisitos hasta implementación
9. **Servir de base** para el diagrama de secuencia y robustez
10. **Identificar puntos de fallo** y estrategias de recovery
11. **Modelar migración de identidad** con preservación de historial
12. **Modelar validación regulatoria** con SENASA/Stud Book
13. **Modelar resolución de Legal Hold** con HOUSHI
14. **Modelar cancelación de alertas** escalonadas

### 1.5. Alcance

Este documento cubre:

- ✅ **2 máquinas de estados**: Proceso de Regularización + Equino (vista global)
- ✅ **17 estados** en la máquina del proceso de regularización
- ✅ **7 estados** en la máquina global del equino (referenciados)
- ✅ **38+ transiciones** con guardas y efectos documentados
- ✅ **5 estados compuestos** con sub-máquinas
- ✅ **4 regiones ortogonales** para concurrencia
- ✅ **Historias y checkpoints** para recovery
- ✅ **Matrices de trazabilidad** completas
- ✅ **Consideraciones de concurrencia** y race conditions
- ✅ **Consideraciones de performance** por estado
- ✅ **Consideraciones regulatorias** y de compliance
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
| `01_Requirements_Specification.md` (UMA-03) | **Fuente**: flujos y reglas de negocio |
| `02_Use_Case_Diagram.md` (UMA-03) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-03) | **Complementa**: entidades y VOs |
| `01_Requirements_Specification.md` (UMA-02) | **Predecesor**: equino NN debe existir |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Referencia**: máquina global del equino |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de estados |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machines

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC03 |
|----------|--------------|-------------|
| **State** | Rectángulo redondeado | Estados del proceso y del equino |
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

| Concepto | Descripción | Aplicación en UC03 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `MigratingDID` con sub-estados |
| **Orthogonal Regions** | Concurrencia explícita | Validaciones + Migración + Notificaciones en paralelo |
| **History States** | Memoria de estado anterior | Recovery tras fallo de KIZUSHI |
| **Deferred Events** | Eventos pospuestos | Eventos de notificaciones regulatorias |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones de progreso |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC03-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC03-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC03-3** | **Reachability** | Todos los estados alcanzables desde initial |
| **SM-UC03-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC03-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC03-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC03-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC03-8** | **Entry/Exit Actions** | Acciones de entrada/salida explícitas |
| **SM-UC03-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC03-10** | **Traceability** | Cada estado trazable a requisitos |
| **SM-UC03-11** | **Regulatory Compliance** | Validaciones regulatorias modeladas |
| **SM-UC03-12** | **Atomic Migration** | Migración de DID atómica con estado |
| **SM-UC03-13** | **Legal Hold Enforcement** | Estados de Legal Hold explícitos |
| **SM-UC03-14** | **Alert Cancellation** | Estados de cancelación de alertas |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `MigratingDID` |
| **Transición** | verbo + sustantivo | `migrarDID` |
| **Evento** | sustantivo + verbo en pasado | `DIDMigrado` |
| **Guarda** | expresión booleana | `[deadline vigente]` |
| **Efecto** | verbo en infinitivo | `/ actualizar estado vital` |
| **Entry Action** | `entry / inicializar` | `entry / iniciar timer` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear progreso` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Estados de validación | `ValidatingEquino`, `ValidatingDeadline`, `ValidatingLegalHold` |
| **🟢 Verde** | Estados de éxito | `Completed`, `Notified` |
| **🟠 Naranja** | Estados de espera/retry | `WaitingForSENASA`, `Retrying` |
| **🔴 Rojo** | Estados de fallo | `Failed`, `Rejected`, `DeadlineExceeded` |
| **🟣 Morado** | Estados de migración | `MigratingDID`, `UpdatingState` |
| **🟡 Amarillo** | Estados de notificación | `NotifyingStakeholders`, `NotifyingSENASA` |
| **⚫ Negro** | Pseudostados | Initial, Final, History, Junction |

### 3.3. Anotaciones de Performance

Cada estado incluye:

```
[SLA: <target] [Avg Duration: Xms] [Timeout: Yms]
```

**Ejemplo:**

```
[SLA: <300ms] [Avg: 150ms] [Timeout: 3000ms]
```

### 3.4. Anotaciones Regulatorias

Cada estado regulatorio incluye:

```
[REG: Ley/Resolución] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: Ley 14.346 Art. 3] [Compliance: Obligatorio]
```

---

## 4. Contexto: Relación con la Máquina de Estados Global del EPIC

### 4.1. Posición del UC03 en la Máquina Global

El UC03 es el **puente crítico** en el ciclo de vida del equino. Transiciona el equino de estado `NN` (No Identificado) a `Activo` (Identificado), con migración de DID provisional a definitivo.

```plantuml
@startuml UC03_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC03 en la Máquina de Estados Global (疾風)

[*] --> NN : "UC02: Registrar Equino NN"

NN --> Activo : "UC03: Regularizar Identidad\n(con microchip/UELN)\n[Migración DID]"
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
  Estado inicial para el 40%
  de los casos
end note

note right of Activo
  **UC01 crea el equino aquí**
  **UC03 transiciona NN → Activo**
  Estado final tras regularización
end note

note left of Activo
  **Transición crítica (UC03):**
  - Migración DID provisional → definitivo
  - Vinculación de identificadores
  - Cancelación de alertas
  - Resolución de Legal Hold
  - Notificaciones regulatorias
end note

@enduml
```

### 4.2. Diferencias entre Máquina de UC03 y Máquina Global

| Aspecto | Máquina de UC03 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de regularización (minutos) | Ciclo de vida completo (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a minutos | Años |
| **Actores** | Sistema + actor que regulariza | Múltiples actores y sistemas |
| **Transiciones** | 38+ | 14 |
| **Estados** | 17 | 7 |
| **Propósito** | Validar regularización exitosa | Gestionar ciclo de vida |
| **Migración de DID** | Sí | No (solo transición de estado) |
| **Validación regulatoria** | Sí (SENASA/Stud Book) | No |
| **Legal Hold** | Sí (resolución) | No |
| **Cancelación de alertas** | Sí | No |

---

## 5. Máquina de Estados del Proceso de Regularización (UC03)

### 5.1. Diagrama Principal

```plantuml
@startuml UC03_State_Machine_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Maquina de Estados del Proceso de Regularizacion - UC03

[*] --> Idle

state Idle {
    entry : inicializar contexto
    do : esperar input del actor
    exit : validar permisos
}

Idle --> ValidatingEquino : request recibido - validar equino NN

state ValidatingEquino {
    entry : buscar equino en BD
    do : validar existencia y estado vital NN
    exit : retornar resultado
}

ValidatingEquino --> ValidatingDeadline : equino existe y esta en NN
ValidatingEquino --> Failed : equino no existe (404) o estado no es NN (409)

state ValidatingDeadline {
    entry : calcular fecha deadline
    do : comparar con fecha actual
    exit : retornar resultado
}

ValidatingDeadline --> ValidatingLegalHold : deadline vigente
ValidatingDeadline --> DeadlineExceeded : deadline vencido - notificar SENASA

state DeadlineExceeded {
    entry : notificar a SENASA
    do : loguear incumplimiento en KIZUSHI
    do : actualizar estado a No Regularizado
    exit : retornar 422
}

DeadlineExceeded --> [*] : flujo fallido

state ValidatingLegalHold {
    entry : consultar HOUSHI API
    do : validar estado de denuncia
    exit : retornar resultado
}

ValidatingLegalHold --> ValidatingIdentifiers : Legal Hold resuelto
ValidatingLegalHold --> Failed : Legal Hold activo sin resolver (403)

state ValidatingIdentifiers {
    entry : cargar formato de identificadores
    do : validar microchip (ISO 11784/11785) y UELN (15 chars)
    exit : retornar resultado
}

ValidatingIdentifiers --> VerifyingUniqueness : formato valido
ValidatingIdentifiers --> Failed : formato invalido (400)

state VerifyingUniqueness {
    entry : consultar BD
    do : verificar unicidad de microchip y UELN
    exit : retornar resultado
}

VerifyingUniqueness --> ValidatingRegulatorily : sin duplicados
VerifyingUniqueness --> Failed : duplicado detectado (409)

state ValidatingRegulatorily {
    entry : preparar requests
    do : validar con SENASA (microchip) y Stud Book (UELN)
    exit : consolidar resultados
}

ValidatingRegulatorily --> MigratingDID : validaciones OK
ValidatingRegulatorily --> MigratingDID : validaciones fallan - continuar con flag

state MigratingDID {
    entry : generar UUID v4
    do : crear DID definitivo, DID Document W3C y publicar en resolver
    exit : preservar DID provisional en historial
}

MigratingDID --> UpdatingState : DID migrado
MigratingDID --> Failed : migracion falla (500)

state UpdatingState {
    entry : iniciar transicion
    do : actualizar estado vital NN -> Activo, vincular IDs e incrementar versionado
    exit : retornar resultado
}

UpdatingState --> CancellingAlerts : estado actualizado
UpdatingState --> Failed : actualizacion falla (500)

state CancellingAlerts {
    entry : buscar alertas pendientes
    do : cancelar alertas (30d, 7d, deadline, post-deadline)
    exit : retornar resultado
}

CancellingAlerts --> ResolvingLegalHold : alertas canceladas
CancellingAlerts --> Failed : cancelacion falla

state ResolvingLegalHold {
    entry : verificar si hay Legal Hold
    do : validar con HOUSHI y desactivar Legal Hold
    exit : retornar resultado
}

ResolvingLegalHold --> Persisting : Legal Hold resuelto
ResolvingLegalHold --> LegalHoldPending : HOUSHI no disponible (202)

state Persisting {
    entry : iniciar transaccion ACID
    do : actualizar equino, IDs, propietario, alertas, Legal Hold e historial
    exit : commit transaccion
}

Persisting --> EmittingEvents : persistencia OK
Persisting --> Failed : persistencia falla - rollback + 500

state EmittingEvents {
    entry : crear CloudEvents
    do : publicar EquinoRegularizado, DIDMigrado, LegalHoldResuelto y AlertasCanceladas
    exit : confirmar publicacion
}

EmittingEvents --> Sealing : eventos emitidos
EmittingEvents --> EventPending : Kafka falla - buffer + retry

state Sealing {
    entry : calcular hash SHA-512
    do : firmar (Ed25519 + ML-DSA-65), timestamp RFC 3161, LTV y WORM
    exit : retornar referencia
}

Sealing --> NotifyingStakeholders : sellado OK
Sealing --> EventPending : KIZUSHI falla - buffer + retry

state NotifyingStakeholders {
    entry : preparar notificaciones
    do : notificar propietario, coordinador, SENASA y Stud Book
    exit : confirmar notificaciones
}

NotifyingStakeholders --> UpdatingPublicProfile : notificaciones enviadas
NotifyingStakeholders --> Completed : notificaciones fallan - continuar

state UpdatingPublicProfile {
    entry : actualizar OMOTE
    do : publicar DID definitivo y actualizar identificadores
    exit : retornar resultado
}

UpdatingPublicProfile --> Completed : perfil actualizado (200)
UpdatingPublicProfile --> Completed : perfil falla (200)

state Completed {
    entry : retornar HTTP 200 OK
    do : notificar a actor, incrementar metricas y loguear en KIZUSHI
    exit : limpiar contexto
}

Completed --> [*] : flujo exitoso

state Failed {
    entry : loguear error
    do : retornar codigo HTTP
    exit : limpiar contexto
}

Failed --> [*] : flujo fallido

state EventPending {
    entry : bufferizar evento
    do : retry con backoff
    exit : alertar SRE
}

EventPending --> Completed : retry exitoso (200)
EventPending --> DLQ : 3 retries fallan - enviar a DLQ

state LegalHoldPending {
    entry : retornar HTTP 202
    do : notificar a Legal Counsel y programar retry manual
    exit : esperar resolucion
}

LegalHoldPending --> [*] : requiere intervencion manual

state DLQ {
    entry : enviar a Dead Letter Queue
    do : alertar a SRE
    exit : esperar intervencion manual
}

DLQ --> [*] : requiere intervencion

note right of MigratingDID
  **Estado Critico:**
  - Generar DID definitivo
  - Crear DID Document W3C
  - Publicar en resolver
  - Preservar DID provisional
  Duracion: ~150ms
end note

note right of Persisting
  **Transaccion ACID Compleja:**
  - Actualizar equino
  - Insertar identificadores
  - Actualizar propietario
  - Cancelar alertas
  - Actualizar Legal Hold
  - Insertar historial
  Duracion: ~80ms
end note

note right of Sealing
  **Sellado Criptografico:**
  - Hash SHA-512
  - Firma Ed25519 + ML-DSA-65
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  - WORM Storage
  Duracion: ~500ms
end note

note right of NotifyingStakeholders
  **Notificaciones Regulatorias:**
  - Propietario
  - Coordinador
  - SENASA (si microchip)
  - Stud Book (si UELN)
  Duracion: ~500ms
end note

@enduml
```

### 5.2. Resumen de la Máquina de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 17 |
| **Estados simples** | 12 |
| **Estados compuestos** | 5 (ValidatingEquino, ValidatingIdentifiers, ValidatingRegulatorily, MigratingDID, NotifyingStakeholders) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 38 |
| **Transiciones con guardas** | 20 |
| **Transiciones con efectos** | 38 |
| **Entry actions** | 17 |
| **Exit actions** | 17 |
| **Do activities** | 28 |
| **Regiones ortogonales** | 4 |
| **Duración total estimada (p50)** | < 2500ms |
| **Duración total estimada (p95)** | < 4500ms |

---

## 6. Descripción Detallada de Estados

### 6.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir el request de regularización |
| **Entry Action** | `inicializar contexto de regularización` |
| **Do Activity** | `esperar input del actor` |
| **Exit Action** | `validar permisos del actor` |
| **SLA** | — |
| **Timeout** | 30 minutos (session timeout) |
| **RFs Relacionados** | RF-041, RF-042 |
| **RNFs Relacionados** | RNF-032, RNF-033 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-001 | `request recibido` | `[token válido]` | `/ validar permisos` | ValidatingEquino |
| T-002 | `session timeout` | — | `/ limpiar contexto` | Failed |

---

### 6.2. Estado: ValidatingEquino (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-002` |
| **Nombre** | ValidatingEquino |
| **Tipo** | Estado compuesto |
| **Descripción** | Validación de existencia y estado vital del equino NN |
| **Entry Action** | `buscar equino en BD` |
| **Do Activity** | `validar existencia` |
| **Do Activity** | `validar estado vital NN` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 30ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001, RF-002 |
| **RNFs Relacionados** | RNF-031 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `BuscandoEquino` | Buscar equino por ID | → `ValidandoExistencia` |
| `ValidandoExistencia` | Verificar que existe | → `ValidandoEstado` o `Failed` |
| `ValidandoEstado` | Verificar estado vital NN | → `ValidandoDeadline` o `Failed` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-003 | `equino existe y está en NN` | `[existente AND estado == NN]` | `/ validar deadline` | ValidatingDeadline |
| T-004 | `equino no existe` | `[!existente]` | `/ retornar 404` | Failed |
| T-005 | `estado no es NN` | `[estado != NN]` | `/ retornar 409` | Failed |

---

### 6.3. Estado: ValidatingDeadline

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-003` |
| **Nombre** | ValidatingDeadline |
| **Tipo** | Estado simple |
| **Descripción** | Validación de que el deadline de regularización (90 días) NO ha vencido |
| **Entry Action** | `calcular fecha deadline (fecha_registro + 90 días)` |
| **Do Activity** | `comparar con fecha actual` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 5ms |
| **Timeout** | 100ms |
| **RFs Relacionados** | RF-003 |
| **RNFs Relacionados** | RNF-031 |
| **Regulatory** | Ley 14.346, SENASA Res. 211/2019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-006 | `deadline vigente` | `[fecha_actual <= deadline]` | `/ validar Legal Hold` | ValidatingLegalHold |
| T-007 | `deadline vencido` | `[fecha_actual > deadline]` | `/ notificar SENASA` | DeadlineExceeded |

---

### 6.4. Estado: DeadlineExceeded

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-004` |
| **Nombre** | DeadlineExceeded |
| **Tipo** | Estado final de fallo regulatorio |
| **Descripción** | El deadline de regularización ha vencido, se notifica a SENASA y se actualiza estado |
| **Entry Action** | `notificar a SENASA automáticamente` |
| **Do Activity** | `loguear incumplimiento en KIZUSHI` |
| **Do Activity** | `actualizar estado a "No Regularizado"` |
| **Exit Action** | `retornar 422` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-066 |
| **RNFs Relacionados** | RNF-066 |
| **Regulatory** | Ley 14.346, SENASA Res. 211/2019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-008 | `notificación enviada` | — | `/ retornar 422` | [*] |

---

### 6.5. Estado: ValidatingLegalHold

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-005` |
| **Nombre** | ValidatingLegalHold |
| **Tipo** | Estado simple |
| **Descripción** | Validación de que el Legal Hold está resuelto (si existe) |
| **Entry Action** | `consultar HOUSHI API` |
| **Do Activity** | `validar estado de denuncia` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-004, RF-049 |
| **RNFs Relacionados** | RNF-034 |
| **Regulatory** | Ley 14.346 Art. 5 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-009 | `Legal Hold resuelto` | `[!legalHoldActivo OR denunciaArchivada]` | `/ validar identificadores` | ValidatingIdentifiers |
| T-010 | `Legal Hold activo sin resolver` | `[legalHoldActivo AND !denunciaArchivada]` | `/ retornar 403` | Failed |

---

### 6.6. Estado: ValidatingIdentifiers (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-006` |
| **Nombre** | ValidatingIdentifiers |
| **Tipo** | Estado compuesto |
| **Descripción** | Validación de formato de identificadores (microchip/UELN) |
| **Entry Action** | `cargar formato de identificadores` |
| **Do Activity** | `validar microchip (ISO 11784/11785, 15 dígitos, checksum Luhn)` |
| **Do Activity** | `validar UELN (15 caracteres alfanuméricos)` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 10ms |
| **Timeout** | 100ms |
| **RFs Relacionados** | RF-005 a RF-007 |
| **RNFs Relacionados** | RNF-031 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ValidandoMicrochip` | Validar formato microchip | → `ValidandoUELN` o `Failed` |
| `ValidandoUELN` | Validar formato UELN | → `VerifyingUniqueness` o `Failed` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-011 | `identificadores válidos` | `[microchip válido OR UELN válido]` | `/ verificar unicidad` | VerifyingUniqueness |
| T-012 | `identificadores inválidos` | `[microchip inválido AND UELN inválido]` | `/ retornar 400` | Failed |

---

### 6.7. Estado: VerifyingUniqueness

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-007` |
| **Nombre** | VerifyingUniqueness |
| **Tipo** | Estado simple |
| **Descripción** | Verificación de que los identificadores no están asociados a otros equinos |
| **Entry Action** | `consultar BD` |
| **Do Activity** | `verificar microchip único` |
| **Do Activity** | `verificar UELN único` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 20ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-010, RF-011 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `sin duplicados` | `[microchip único AND UELN único]` | `/ validar regulatoriamente` | ValidatingRegulatorily |
| T-014 | `duplicado detectado` | `[microchip duplicado OR UELN duplicado]` | `/ retornar 409` | Failed |

---

### 6.8. Estado: ValidatingRegulatorily (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-008` |
| **Nombre** | ValidatingRegulatorily |
| **Tipo** | Estado compuesto |
| **Descripción** | Validación regulatoria con SENASA (microchip) y Stud Book (UELN) |
| **Entry Action** | `preparar requests` |
| **Do Activity** | `validar con SENASA (si microchip)` |
| **Do Activity** | `validar con Stud Book (si UELN)` |
| **Exit Action** | `consolidar resultados` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-078, RF-079 |
| **RNFs Relacionados** | RNF-017, RNF-018 |
| **Regulatory** | SENASA Res. 211/2019 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **SENASA Validation** | Validación de microchip | < 2000ms | 5000ms |
| **Stud Book Validation** | Validación de UELN | < 2000ms | 5000ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-015 | `validaciones OK` | `[SENASA OK OR flag] AND [StudBook OK OR flag]` | `/ migrar DID` | MigratingDID |
| T-016 | `validaciones fallan` | `[SENASA falla AND StudBook falla]` | `/ continuar con flag` | MigratingDID |

---

### 6.9. Estado: MigratingDID (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-009` |
| **Nombre** | MigratingDID |
| **Tipo** | Estado compuesto |
| **Descripción** | Migración de DID provisional a definitivo con preservación de historial |
| **Entry Action** | `generar UUID v4` |
| **Do Activity** | `crear DID definitivo did:hayate:{uuid}` |
| **Do Activity** | `crear DID Document W3C` |
| **Do Activity** | `publicar en resolver` |
| **Exit Action** | `preservar DID provisional en historial` |
| **SLA** | < 150ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-017, RF-018, RF-020, RF-022 |
| **RNFs Relacionados** | RNF-021 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `GenerandoUUID` | Generar UUID v4 | → `CreandoDIDDefinitivo` |
| `CreandoDIDDefinitivo` | Crear DID definitivo | → `CreandoDIDDocument` |
| `CreandoDIDDocument` | Crear DID Document W3C | → `PublicandoEnResolver` |
| `PublicandoEnResolver` | Publicar en KIZUSHI resolver | → `PreservandoHistorial` |
| `PreservandoHistorial` | Preservar DID provisional en historial | → `UpdatingState` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-017 | `DID migrado` | `[DID único AND publicado]` | `/ actualizar estado vital` | UpdatingState |
| T-018 | `migración falla` | `[colisión OR error]` | `/ retry hasta 3 veces` | Failed |

---

### 6.10. Estado: UpdatingState

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-010` |
| **Nombre** | UpdatingState |
| **Tipo** | Estado simple |
| **Descripción** | Actualización de estado vital de NN a Activo con vinculación de identificadores |
| **Entry Action** | `iniciar transición` |
| **Do Activity** | `actualizar estado vital NN → Activo` |
| **Do Activity** | `vincular identificadores` |
| **Do Activity** | `incrementar versionado` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 10ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-023, RF-024, RF-025 |
| **RNFs Relacionados** | RNF-032 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-019 | `estado actualizado` | `[transición válida]` | `/ cancelar alertas` | CancellingAlerts |
| T-020 | `actualización falla` | `[transición inválida]` | `/ retornar 422` | Failed |

---

### 6.11. Estado: CancellingAlerts

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-011` |
| **Nombre** | CancellingAlerts |
| **Tipo** | Estado simple |
| **Descripción** | Cancelación de alertas de regularización pendientes (30d, 7d, 0d, +7d) |
| **Entry Action** | `buscar alertas pendientes` |
| **Do Activity** | `cancelar alerta 30 días` |
| **Do Activity** | `cancelar alerta 7 días` |
| **Do Activity** | `cancelar alerta en deadline` |
| **Do Activity** | `cancelar alerta post-deadline` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 200ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-048 |
| **RNFs Relacionados** | RNF-020 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-021 | `alertas canceladas` | `[4 alertas canceladas]` | `/ resolver Legal Hold` | ResolvingLegalHold |
| T-022 | `cancelación falla` | `[error en scheduler]` | `/ continuar asincrónicamente` | ResolvingLegalHold |

---

### 6.12. Estado: ResolvingLegalHold

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-012` |
| **Nombre** | ResolvingLegalHold |
| **Tipo** | Estado simple |
| **Descripción** | Resolución de Legal Hold si la denuncia fue archivada |
| **Entry Action** | `verificar si hay Legal Hold` |
| **Do Activity** | `validar con HOUSHI` |
| **Do Activity** | `desactivar Legal Hold` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-049, RF-051 |
| **RNFs Relacionados** | RNF-034 |
| **Regulatory** | Ley 14.346 Art. 5 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-023 | `Legal Hold resuelto` | `[denunciaArchivada]` | `/ persistir cambios` | Persisting |
| T-024 | `HOUSHI no disponible` | `[timeout OR error]` | `/ retornar 202` | LegalHoldPending |
| T-025 | `sin Legal Hold` | `[!legalHoldActivo]` | `/ persistir cambios` | Persisting |

---

### 6.13. Estado: Persisting

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-013` |
| **Nombre** | Persisting |
| **Tipo** | Estado simple |
| **Descripción** | Persistencia en base de datos con transacción ACID compleja |
| **Entry Action** | `iniciar transacción ACID` |
| **Do Activity** | `actualizar equino en BD` |
| **Do Activity** | `insertar identificadores` |
| **Do Activity** | `actualizar propietario` |
| **Do Activity** | `cancelar alertas en BD` |
| **Do Activity** | `actualizar Legal Hold en BD` |
| **Do Activity** | `insertar transición en historial` |
| **Exit Action** | `commit transacción` |
| **SLA** | < 80ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-026 a RF-032 |
| **RNFs Relacionados** | RNF-014, RNF-032 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-026 | `persistencia OK` | `[commit exitoso]` | `/ emitir eventos` | EmittingEvents |
| T-027 | `persistencia falla` | `[error de BD]` | `/ rollback transacción` | Failed |

---

### 6.14. Estado: EmittingEvents

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-014` |
| **Nombre** | EmittingEvents |
| **Tipo** | Estado simple |
| **Descripción** | Emisión de eventos de dominio en Kafka |
| **Entry Action** | `crear CloudEvents` |
| **Do Activity** | `publicar EquinoRegularizado` |
| **Do Activity** | `publicar DIDMigrado` |
| **Do Activity** | `publicar LegalHoldResuelto (si aplica)` |
| **Do Activity** | `publicar AlertasCanceladas` |
| **Exit Action** | `confirmar publicación` |
| **SLA** | < 20ms (asíncrono) |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-033 a RF-040 |
| **RNFs Relacionados** | RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-028 | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | Sealing |
| T-029 | `Kafka falla` | `[timeout OR error]` | `/ bufferizar localmente` | EventPending |

---

### 6.15. Estado: Sealing

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-015` |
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
| **RFs Relacionados** | RF-041 a RF-047 |
| **RNFs Relacionados** | RNF-067 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-030 | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | NotifyingStakeholders |
| T-031 | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

### 6.16. Estado: NotifyingStakeholders (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-016` |
| **Nombre** | NotifyingStakeholders |
| **Tipo** | Estado compuesto |
| **Descripción** | Notificación a stakeholders (propietario, coordinador, SENASA, Stud Book) |
| **Entry Action** | `preparar notificaciones` |
| **Do Activity** | `notificar a propietario` |
| **Do Activity** | `notificar a coordinador` |
| **Do Activity** | `notificar a SENASA (si microchip)` |
| **Do Activity** | `notificar a Stud Book (si UELN)` |
| **Exit Action** | `confirmar notificaciones` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-052 a RF-056 |
| **RNFs Relacionados** | RNF-019 |
| **Regulatory** | SENASA Res. 211/2019 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificación a Propietario/Coordinador** | NOTIFY interno | < 500ms | 2000ms |
| **Notificación a SENASA** | API externa (si microchip) | < 2000ms | 5000ms |
| **Notificación a Stud Book** | API externa (si UELN) | < 2000ms | 5000ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-032 | `notificaciones enviadas` | `[todas confirmadas]` | `/ actualizar perfil público` | UpdatingPublicProfile |
| T-033 | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar` | Completed |

---

### 6.17. Estado: UpdatingPublicProfile

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-017` |
| **Nombre** | UpdatingPublicProfile |
| **Tipo** | Estado simple |
| **Descripción** | Actualización de perfil público en OMOTE con DID definitivo |
| **Entry Action** | `actualizar OMOTE` |
| **Do Activity** | `publicar DID definitivo` |
| **Do Activity** | `actualizar identificadores` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-056 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-034 | `perfil actualizado` | `[OMOTE confirma]` | `/ retornar 200` | Completed |
| T-035 | `perfil falla` | `[OMOTE error]` | `/ retornar 200` | Completed |

---

### 6.18. Estado: Completed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-018` |
| **Nombre** | Completed |
| **Tipo** | Estado final exitoso |
| **Descripción** | Regularización completada exitosamente |
| **Entry Action** | `retornar HTTP 200 OK` |
| **Do Activity** | `notificar a actor` |
| **Do Activity** | `incrementar métrica equinos_regularizados_total` |
| **Do Activity** | `loguear en KIZUSHI audit trail` |
| **Exit Action** | `limpiar contexto de regularización` |
| **SLA** | — |
| **Timeout** | — |
| **RFs Relacionados** | RF-057 a RF-071, POST-01 a POST-15 |
| **RNFs Relacionados** | RNF-001 a RNF-003 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-036 | `flujo exitoso` | — | `/ limpiar recursos` | [*] |

---

### 6.19. Estados de Fallo

#### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-019` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Regularización fallida con error específico |
| **Entry Action** | `loguear error en KIZUSHI` |
| **Do Activity** | `retornar código HTTP apropiado` |
| **Exit Action** | `limpiar contexto` |

#### EventPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-020` |
| **Nombre** | EventPending |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando sellado |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con exponential backoff (3 intentos)` |
| **Exit Action** | `alertar a SRE si falla` |

#### LegalHoldPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-021` |
| **Nombre** | LegalHoldPending |
| **Tipo** | Estado de espera manual |
| **Descripción** | Legal Hold requiere resolución manual |
| **Entry Action** | `retornar HTTP 202` |
| **Do Activity** | `notificar a Legal Counsel` |
| **Do Activity** | `programar retry manual` |
| **Exit Action** | `esperar resolución` |

#### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC03-022` |
| **Nombre** | DLQ |
| **Tipo** | Estado final de fallo crítico |
| **Descripción** | Evento en Dead Letter Queue tras 3 retries fallidos |
| **Entry Action** | `enviar a DLQ` |
| **Do Activity** | `alertar a SRE team (PagerDuty)` |
| **Exit Action** | `esperar intervención manual` |

---

## 7. Descripción Detallada de Transiciones

### 7.1. Tabla Completa de Transiciones

| ID | Nombre | Estado Origen | Estado Destino | Evento Trigger | Guarda | Efecto | RFs | RNFs |
|----|--------|---------------|----------------|----------------|--------|--------|-----|------|
| **T-001** | iniciarValidacion | Idle | ValidatingEquino | `request recibido` | `[token válido]` | `/ validar permisos` | RF-041, RF-042 | RNF-032, RNF-033 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | equinoValido | ValidatingEquino | ValidatingDeadline | `equino existe y está en NN` | `[existente AND estado == NN]` | `/ validar deadline` | RF-001, RF-002 | RNF-031 |
| **T-004** | equinoNoExiste | ValidatingEquino | Failed | `equino no existe` | `[!existente]` | `/ retornar 404` | RF-064 | RNF-031 |
| **T-005** | estadoInvalido | ValidatingEquino | Failed | `estado no es NN` | `[estado != NN]` | `/ retornar 409` | RF-065 | RNF-031 |
| **T-006** | deadlineVigente | ValidatingDeadline | ValidatingLegalHold | `deadline vigente` | `[fecha_actual <= deadline]` | `/ validar Legal Hold` | RF-003 | RNF-031 |
| **T-007** | deadlineVencido | ValidatingDeadline | DeadlineExceeded | `deadline vencido` | `[fecha_actual > deadline]` | `/ notificar SENASA` | RF-066 | RNF-066 |
| **T-008** | notificacionEnviada | DeadlineExceeded | [*] | `notificación enviada` | — | `/ retornar 422` | RF-066 | RNF-066 |
| **T-009** | legalHoldResuelto | ValidatingLegalHold | ValidatingIdentifiers | `Legal Hold resuelto` | `[!legalHoldActivo OR denunciaArchivada]` | `/ validar identificadores` | RF-004, RF-049 | RNF-034 |
| **T-010** | legalHoldActivo | ValidatingLegalHold | Failed | `Legal Hold activo sin resolver` | `[legalHoldActivo AND !denunciaArchivada]` | `/ retornar 403` | RF-067 | RNF-034 |
| **T-011** | identificadoresValidos | ValidatingIdentifiers | VerifyingUniqueness | `identificadores válidos` | `[microchip válido OR UELN válido]` | `/ verificar unicidad` | RF-005 a RF-007 | RNF-031 |
| **T-012** | identificadoresInvalidos | ValidatingIdentifiers | Failed | `identificadores inválidos` | `[microchip inválido AND UELN inválido]` | `/ retornar 400` | RF-063 | RNF-031 |
| **T-013** | sinDuplicados | VerifyingUniqueness | ValidatingRegulatorily | `sin duplicados` | `[microchip único AND UELN único]` | `/ validar regulatoriamente` | RF-010, RF-011 | RNF-017 |
| **T-014** | duplicadoDetectado | VerifyingUniqueness | Failed | `duplicado detectado` | `[microchip duplicado OR UELN duplicado]` | `/ retornar 409` | RF-014 | RNF-017 |
| **T-015** | validacionesOK | ValidatingRegulatorily | MigratingDID | `validaciones OK` | `[SENASA OK OR flag] AND [StudBook OK OR flag]` | `/ migrar DID` | RF-078, RF-079 | RNF-017, RNF-018 |
| **T-016** | validacionesFALLAN | ValidatingRegulatorily | MigratingDID | `validaciones fallan` | `[SENASA falla AND StudBook falla]` | `/ continuar con flag` | RF-078, RF-079 | RNF-017, RNF-018 |
| **T-017** | DIDMigrado | MigratingDID | UpdatingState | `DID migrado` | `[DID único AND publicado]` | `/ actualizar estado vital` | RF-017, RF-018, RF-020, RF-022 | RNF-021 |
| **T-018** | migracionFalla | MigratingDID | Failed | `migración falla` | `[colisión OR error]` | `/ retry hasta 3 veces` | RF-017, RF-018 | RNF-021 |
| **T-019** | estadoActualizado | UpdatingState | CancellingAlerts | `estado actualizado` | `[transición válida]` | `/ cancelar alertas` | RF-023, RF-024, RF-025 | RNF-032 |
| **T-020** | actualizacionFalla | UpdatingState | Failed | `actualización falla` | `[transición inválida]` | `/ retornar 422` | RF-023 | RNF-032 |
| **T-021** | alertasCanceladas | CancellingAlerts | ResolvingLegalHold | `alertas canceladas` | `[4 alertas canceladas]` | `/ resolver Legal Hold` | RF-048 | RNF-020 |
| **T-022** | cancelacionFalla | CancellingAlerts | ResolvingLegalHold | `cancelación falla` | `[error en scheduler]` | `/ continuar asincrónicamente` | RF-048 | RNF-020 |
| **T-023** | legalHoldResuelto | ResolvingLegalHold | Persisting | `Legal Hold resuelto` | `[denunciaArchivada]` | `/ persistir cambios` | RF-049, RF-051 | RNF-034 |
| **T-024** | HOUSHINoDisponible | ResolvingLegalHold | LegalHoldPending | `HOUSHI no disponible` | `[timeout OR error]` | `/ retornar 202` | RF-049 | RNF-034 |
| **T-025** | sinLegalHold | ResolvingLegalHold | Persisting | `sin Legal Hold` | `[!legalHoldActivo]` | `/ persistir cambios` | RF-049 | RNF-034 |
| **T-026** | persistenciaOK | Persisting | EmittingEvents | `persistencia OK` | `[commit exitoso]` | `/ emitir eventos` | RF-026 a RF-032 | RNF-014, RNF-032 |
| **T-027** | persistenciaFalla | Persisting | Failed | `persistencia falla` | `[error de BD]` | `/ rollback transacción` | RF-026 a RF-032 | RNF-014, RNF-032 |
| **T-028** | eventosEmitidos | EmittingEvents | Sealing | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | RF-033 a RF-040 | RNF-018 |
| **T-029** | kafkaFalla | EmittingEvents | EventPending | `Kafka falla` | `[timeout OR error]` | `/ bufferizar` | RF-033 a RF-040 | RNF-018 |
| **T-030** | selladoOK | Sealing | NotifyingStakeholders | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | RF-041 a RF-047 | RNF-067 |
| **T-031** | kizushiFalla | Sealing | EventPending | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-041 a RF-047 | RNF-067 |
| **T-032** | notificacionesEnviadas | NotifyingStakeholders | UpdatingPublicProfile | `notificaciones enviadas` | `[todas confirmadas]` | `/ actualizar perfil público` | RF-052 a RF-056 | RNF-019 |
| **T-033** | notificacionesFALLAN | NotifyingStakeholders | Completed | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar` | RF-052 a RF-056 | RNF-019 |
| **T-034** | perfilActualizado | UpdatingPublicProfile | Completed | `perfil actualizado` | `[OMOTE confirma]` | `/ retornar 200` | RF-056 | RNF-019 |
| **T-035** | perfilFalla | UpdatingPublicProfile | Completed | `perfil falla` | `[OMOTE error]` | `/ retornar 200` | RF-056 | RNF-019 |
| **T-036** | flujoExitoso | Completed | [*] | `flujo exitoso` | — | `/ limpiar recursos` | — | — |
| **T-037** | retryExitoso | EventPending | Completed | `retry exitoso` | `[KIZUSHI confirma]` | `/ retornar 200` | RF-040 | RNF-019 |
| **T-038** | retriesAgotados | EventPending | DLQ | `3 retries fallan` | — | `/ alertar SRE` | RF-040 | RNF-019 |

### 7.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-002** | Baja | Bajo | Alta | 🔴 Alta |
| **T-003 a T-005** | Baja | Bajo | Alta | 🔴 Alta |
| **T-006 a T-008** | Media | Alto | Baja | 🔴 Alta |
| **T-009 a T-010** | Media | Alto | Baja | 🔴 Alta |
| **T-011 a T-012** | Baja | Bajo | Alta | 🔴 Alta |
| **T-013 a T-014** | Baja | Bajo | Media | 🔴 Alta |
| **T-015 a T-016** | Media | Alto | Media | 🟠 Media |
| **T-017 a T-018** | Alta | Alto | Baja | 🔴 Alta |
| **T-019 a T-020** | Baja | Bajo | Baja | 🟠 Media |
| **T-021 a T-022** | Media | Medio | Baja | 🟠 Media |
| **T-023 a T-025** | Media | Alto | Baja | 🔴 Alta |
| **T-026 a T-027** | Media | Alto | Baja | 🔴 Alta |
| **T-028 a T-029** | Media | Medio | Baja | 🟠 Media |
| **T-030 a T-031** | Alta | Alto | Baja | 🔴 Alta |
| **T-032 a T-033** | Media | Medio | Baja | 🟠 Media |
| **T-034 a T-035** | Baja | Bajo | Baja | 🟡 Media |
| **T-036 a T-038** | Media | Medio | Muy Baja | 🟡 Media |

---

## 8. Estados Compuestos y Sub-Máquinas

### 8.1. Estado Compuesto: ValidatingEquino

```plantuml
@startuml UC03_ValidatingEquino_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: ValidatingEquino

[*] --> BuscandoEquino

state BuscandoEquino {
    entry : consultar BD por equino_id
    do : ejecutar query con RLS
    exit : retornar resultado
}

BuscandoEquino --> ValidandoExistencia : [equino encontrado]
BuscandoEquino --> [*] : [equino no encontrado]

state ValidandoExistencia {
    entry : verificar que no esta eliminado
    do : validar deleted_at IS NULL
    exit : retornar resultado
}

ValidandoExistencia --> ValidandoEstado : [existe]
ValidandoExistencia --> [*] : [no existe]

state ValidandoEstado {
    entry : verificar estado vital
    do : validar estado_vital == NN
    exit : retornar resultado
}

ValidandoEstado --> [*] : [estado es NN]
ValidandoEstado --> [*] : [estado no es NN]

@enduml
```

### 8.2. Estado Compuesto: ValidatingIdentifiers

```plantuml
@startuml UC03_ValidatingIdentifiers_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: ValidatingIdentifiers

[*] --> ValidandoMicrochip

state ValidandoMicrochip {
    entry : cargar formato ISO 11784/11785
    do : validar 15 digitos numericos
    do : validar checksum Luhn
    exit : retornar resultado
}

ValidandoMicrochip --> ValidandoUELN : [microchip valido OR no presente]
ValidandoMicrochip --> [*] : [microchip invalido]

state ValidandoUELN {
    entry : cargar formato UELN
    do : validar 15 caracteres alfanumericos
    do : validar estructura Pais 3 + Raza 3 + Numero 9
    exit : retornar resultado
}

ValidandoUELN --> [*] : [UELN valido OR no presente]
ValidandoUELN --> [*] : [UELN invalido]

@enduml
```

### 8.3. Estado Compuesto: MigratingDID

```plantuml
@startuml UC03_MigratingDID_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: MigratingDID

[*] --> GenerandoUUID

state GenerandoUUID {
    entry : generar UUID v4
    do : verificar unicidad
    exit : retornar UUID
}

GenerandoUUID --> CreandoDIDDefinitivo : [UUID unico]
GenerandoUUID --> GenerandoUUID : [colision, reintentar]

state CreandoDIDDefinitivo {
    entry : crear DID en formato did:hayate:uuid
    do : validar formato W3C DID Core
    exit : retornar DID
}

CreandoDIDDefinitivo --> CreandoDIDDocument : [DID valido]

state CreandoDIDDocument {
    entry : crear DID Document W3C
    do : incluir claves Ed25519 + ML-DSA-65
    do : incluir service endpoints
    exit : retornar DID Document
}

CreandoDIDDocument --> PublicandoEnResolver : [DID Document valido]

state PublicandoEnResolver {
    entry : publicar en KIZUSHI resolver
    do : verificar publicacion
    exit : retornar confirmacion
}

PublicandoEnResolver --> PreservandoHistorial : [publicado]

state PreservandoHistorial {
    entry : crear entrada en historial
    do : preservar DID provisional
    do : registrar DID definitivo
    do : registrar actor y fecha
    exit : retornar historial
}

PreservandoHistorial --> [*] : [historial creado]

@enduml
```

### 8.4. Estado Compuesto: NotifyingStakeholders

```plantuml
@startuml UC03_NotifyingStakeholders_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: NotifyingStakeholders (疾風)

[*] --> fork

state "Notificación a Propietario/Coordinador" as Internal {
    [*] --> PreparandoNotificacion
    PreparandoNotificacion --> EnviandoNotificacion : [notificación lista]
    EnviandoNotificacion --> NotificacionEnviada : [enviada]
    EnviandoNotificacion --> NotificacionFallida : [error]
    NotificacionEnviada --> [*]
    NotificacionFallida --> [*]
}

state "Notificación a SENASA" as SENASA {
    [*] --> VerificandoMicrochip
    VerificandoMicrochip --> PreparandoNotificacionSENASA : [microchip presente]
    VerificandoMicrochip --> [*] : [sin microchip]
    PreparandoNotificacionSENASA --> EnviandoNotificacionSENASA : [notificación lista]
    EnviandoNotificacionSENASA --> NotificacionSENASAEnviada : [enviada]
    EnviandoNotificacionSENASA --> NotificacionSENASAFallida : [error/timeout]
    NotificacionSENASAEnviada --> [*]
    NotificacionSENASAFallida --> [*]
}

state "Notificación a Stud Book" as StudBook {
    [*] --> VerificandoUELN
    VerificandoUELN --> PreparandoNotificacionStudBook : [UELN presente]
    VerificandoUELN --> [*] : [sin UELN]
    PreparandoNotificacionStudBook --> EnviandoNotificacionStudBook : [notificación lista]
    EnviandoNotificacionStudBook --> NotificacionStudBookEnviada : [enviada]
    EnviandoNotificacionStudBook --> NotificacionStudBookFallida : [error/timeout]
    NotificacionStudBookEnviada --> [*]
    NotificacionStudBookFallida --> [*]
}

fork --> Internal
fork --> SENASA
fork --> StudBook

Internal --> join
SENASA --> join
StudBook --> join

join --> [*]

@enduml
```

---

## 9. Regiones Ortogonales (Concurrencia)

### 9.1. Concurrencia en ValidatingRegulatorily

El estado `ValidatingRegulatorily` tiene **2 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **SENASA Validation** | Validación de microchip | < 2000ms | 5000ms |
| **Stud Book Validation** | Validación de UELN | < 2000ms | 5000ms |

**Sincronización:** Ambas regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Ambas OK** | Continuar a `MigratingDID` sin flags |
| **SENASA falla, Stud Book OK** | Continuar con flag `pending_senasa_verification` |
| **SENASA OK, Stud Book falla** | Continuar con flag `pending_studbook_verification` |
| **Ambas fallan** | Continuar con ambos flags |

---

### 9.2. Concurrencia en MigratingDID

El estado `MigratingDID` tiene **4 actividades secuenciales** (no paralelas por dependencia):

| Actividad | Duración | Dependencia |
|-----------|----------|-------------|
| **Generar UUID v4** | < 1ms | Ninguna |
| **Crear DID Definitivo** | < 50ms | UUID v4 |
| **Crear DID Document** | < 50ms | DID Definitivo |
| **Publicar en Resolver** | < 50ms | DID Document |

**Sincronización:** Todas las actividades deben completar antes de salir del estado.

---

### 9.3. Concurrencia en Persisting

El estado `Persisting` tiene **6 operaciones concurrentes** dentro de una transacción ACID:

| Operación | Tabla | Duración |
|-----------|-------|----------|
| **Actualizar equino** | `uma.equinos` | < 20ms |
| **Insertar identificadores** | `uma.identificadores` | < 20ms |
| **Actualizar propietario** | `uma.propietarios` | < 20ms |
| **Cancelar alertas** | `uma.alertas_regularizacion` | < 10ms |
| **Actualizar Legal Hold** | `uma.denuncias_asociadas` | < 10ms |
| **Insertar historial** | `uma.historial_estados` | < 10ms |

**Sincronización:** Todas deben completar para commit, o todas hacen rollback.

---

### 9.4. Concurrencia en NotifyingStakeholders

El estado `NotifyingStakeholders` tiene **3 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificación Interna** | Propietario + Coordinador | < 500ms | 2000ms |
| **Notificación a SENASA** | API externa (si microchip) | < 2000ms | 5000ms |
| **Notificación a Stud Book** | API externa (si UELN) | < 2000ms | 5000ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado compuesto.

---

## 10. Historias y Checkpoints

### 10.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **ValidatingRegulatorily** | Deep History | Recovery tras fallo de SENASA/Stud Book |
| **MigratingDID** | Deep History | Recovery tras fallo de KIZUSHI |
| **Sealing** | Deep History | Recovery tras fallo de KIZUSHI |
| **EventPending** | Shallow History | Recovery tras fallo de retry |
| **Persisting** | Deep History | Recovery tras fallo de BD |

### 10.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `ValidatingEquino` | Equino NN validado | Re-validar no necesario |
| **CP-02** | After `ValidatingDeadline` | Deadline verificado | Re-validar no necesario |
| **CP-03** | After `ValidatingLegalHold` | Legal Hold validado | Re-validar no necesario |
| **CP-04** | After `ValidatingIdentifiers` | Identificadores validados | Re-validar no necesario |
| **CP-05** | After `VerifyingUniqueness` | Unicidad verificada | Re-verificar no necesario |
| **CP-06** | After `ValidatingRegulatorily` | Validación regulatoria completada | Re-validar no necesario |
| **CP-07** | After `MigratingDID` | DID definitivo generado | Re-generar no necesario |
| **CP-08** | After `UpdatingState` | Estado vital actualizado | Re-actualizar no necesario |
| **CP-09** | After `CancellingAlerts` | Alertas canceladas | Re-cancelar no necesario |
| **CP-10** | After `ResolvingLegalHold` | Legal Hold resuelto | Re-resolver no necesario |
| **CP-11** | After `Persisting` | Datos persistidos | Rollback si falla sellado |
| **CP-12** | After `EmittingEvents` | Eventos emitidos | Re-emitir no necesario |
| **CP-13** | After `Sealing` | Eventos sellados | Re-sellar no necesario |
| **CP-14** | After `NotifyingStakeholders` | Notificaciones enviadas | Re-enviar no necesario |

### 10.3. Estrategia de Recovery

```plantuml
@startuml UC03_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar último checkpoint;

if (¿Checkpoint disponible?) then (Sí)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-11 o posterior?) then (Sí)
        :Datos ya persistidos;
        :Verificar si necesita re-sellado;
    else (No)
        :Reanudar desde checkpoint;
    endif
else (No)
    :Reiniciar desde Idle;
    :Actor debe re-iniciar regularización;
endif

:Continuar flujo normal;

stop

@enduml
```

---

## 11. Máquina de Estados del Equino (Vista Global desde UC03)

### 11.1. Diagrama de Estados del Equino

```plantuml
@startuml UC03_Equino_Global_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados Global del Equino — Vista desde UC03 (疾風)

[*] --> NN : "UC02: Registrar Equino NN"

NN --> Activo : "UC03: Regularizar Identidad\n(con microchip/UELN)\n[Migración DID]"
NN --> Fallecido : "UC18: Fallecimiento\n(sin regularizar)"
NN --> NoRegularizado : "Deadline vencido\n(UC03 excepción)"

Activo --> En_Rescate : "UC18: Transición a Rescate"
Activo --> Retirado : "UC18: Transición a Retiro"
Activo --> Fallecido : "UC18: Fallecimiento Natural"

En_Rescate --> En_Rehabilitacion : "UC18"
En_Rehabilitacion --> Activo : "UC18"
En_Rehabilitacion --> Adoptado : "UC18"
Adoptado --> Activo : "UC18 (retorno)"
Retirado --> Fallecido : "UC18"
Fallecido --> [*]

NoRegularizado --> [*] : "Estado final con consecuencias legales"

note right of NN
  **UC02 crea el equino aquí**
  Estado inicial para el 40%
  de los casos
end note

note right of Activo
  **UC01 crea el equino aquí**
  **UC03 transiciona NN → Activo**
  Estado final tras regularización
end note

note right of NoRegularizado
  **UC03 excepción:**
  Estado especial cuando
  deadline vence sin regularizar
end note

@enduml
```

### 11.2. Transiciones Gestionadas por UC03

| Transición | UC Responsable | Frecuencia en UC03 |
|------------|----------------|-------------------|
| **NN → Activo** | UC03 | 95% de los casos (regularización exitosa) |
| **NN → NoRegularizado** | UC03 (excepción) | 5% de los casos (deadline vencido) |
| **NN → Fallecido** | UC18 | 0% (no gestionado por UC03) |

### 11.3. Invariantes de la Máquina Global

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-GLOBAL-001** | Transición válida | Solo se permite NN → Activo o NN → NoRegularizado | `estadoVitalAnterior == NN` |
| **INV-GLOBAL-002** | Migración de DID atómica | DID provisional y definitivo deben migrarse juntos | Transacción ACID |
| **INV-GLOBAL-003** | Preservación de historial | DID provisional debe preservarse en historial | `historialEstados.exists(h => h.didProvisionalAnterior != null)` |
| **INV-GLOBAL-004** | Identificadores verificados | Al menos un identificador debe estar verificado | `identificadores.length >= 1 AND identificadores.all(i => i.verificado)` |
| **INV-GLOBAL-005** | Alertas canceladas | Todas las alertas pendientes deben estar canceladas | `alertasPendientes.all(a => a.cancelada)` |
| **INV-GLOBAL-006** | Legal Hold resuelto | Si había Legal Hold, debe estar resuelto | `!legalHoldActivo || legalHoldResuelto` |
| **INV-GLOBAL-007** | Deadline respetado | Regularización debe ocurrir antes de 90 días | `fechaRegularizacion <= deadline` |
| **INV-GLOBAL-008** | Notificaciones regulatorias | SENASA/Stud Book deben ser notificados | `notificacionesEnviadas` |

---

## 12. Matriz de Estados vs. Actividades

### 12.1. Mapeo Completo

| Estado UC03 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Iniciar regularización | — |
| **ValidatingEquino** | Validar existencia y estado NN | < 30ms |
| **ValidatingDeadline** | Validar deadline de regularización | < 5ms |
| **DeadlineExceeded** | Notificar a SENASA, actualizar estado | < 2000ms |
| **ValidatingLegalHold** | Validar Legal Hold con HOUSHI | < 2000ms |
| **ValidatingIdentifiers** | Validar formato de identificadores | < 10ms |
| **VerifyingUniqueness** | Verificar unicidad de identificadores | < 20ms |
| **ValidatingRegulatorily** | Validar con SENASA/Stud Book | < 2000ms |
| **MigratingDID** | Migrar DID provisional a definitivo | < 150ms |
| **UpdatingState** | Actualizar estado vital y vincular identificadores | < 10ms |
| **CancellingAlerts** | Cancelar alertas de regularización | < 200ms |
| **ResolvingLegalHold** | Resolver Legal Hold si aplica | < 2000ms |
| **Persisting** | Persistir en BD (ACID) | < 80ms |
| **EmittingEvents** | Emitir eventos de dominio | < 20ms |
| **Sealing** | Sellar con PQC + LTV en KIZUSHI | < 500ms |
| **NotifyingStakeholders** | Notificar a stakeholders | < 500ms |
| **UpdatingPublicProfile** | Actualizar perfil público en OMOTE | < 500ms |
| **Completed** | Retornar 200 + notificar + métricas | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **EventPending** | Buffer + retry | Variable |
| **LegalHoldPending** | Esperar resolución manual | Variable |
| **DLQ** | Intervención manual | Variable |

### 12.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (sin validaciones externas)** | 1500ms | 2500ms | 4000ms |
| **Con validación SENASA** | 2500ms | 4000ms | 6000ms |
| **Con validación Stud Book** | 2500ms | 4000ms | 6000ms |
| **Con ambas validaciones (paralelo)** | 2500ms | 4000ms | 6000ms |
| **Con Legal Hold resuelto** | 3500ms | 5000ms | 7000ms |
| **Con KIZUSHI fallback** | 1700ms | 2700ms | 4200ms |
| **Con deadline vencido** | 2000ms | 3000ms | 4500ms |

---

## 13. Matriz de Estados vs. Requisitos

### 13.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-041, RF-042 | 2.2% |
| **ValidatingEquino** | RF-001, RF-002 | 2.2% |
| **ValidatingDeadline** | RF-003 | 1.1% |
| **DeadlineExceeded** | RF-066 | 1.1% |
| **ValidatingLegalHold** | RF-004, RF-049 | 2.2% |
| **ValidatingIdentifiers** | RF-005 a RF-007 | 3.3% |
| **VerifyingUniqueness** | RF-010, RF-011, RF-014 | 3.3% |
| **ValidatingRegulatorily** | RF-078, RF-079 | 2.2% |
| **MigratingDID** | RF-017, RF-018, RF-020, RF-022 | 4.4% |
| **UpdatingState** | RF-023, RF-024, RF-025 | 3.3% |
| **CancellingAlerts** | RF-048 | 1.1% |
| **ResolvingLegalHold** | RF-049, RF-051 | 2.2% |
| **Persisting** | RF-026 a RF-032 | 7.8% |
| **EmittingEvents** | RF-033 a RF-040 | 8.9% |
| **Sealing** | RF-041 a RF-047 | 7.8% |
| **NotifyingStakeholders** | RF-052 a RF-056 | 5.6% |
| **UpdatingPublicProfile** | RF-056 | 1.1% |
| **Completed** | RF-057 a RF-071, POST-01 a POST-15 | 16.7% |
| **Failed** | RF-063 a RF-071 | 10% |
| **EventPending** | RF-040, RF-080 | 2.2% |
| **LegalHoldPending** | RF-049, RF-086 | 2.2% |
| **DLQ** | RF-040 | 1.1% |
| **TOTAL** | **90 RFs** | **100%** |

### 13.2. Cobertura de Requisitos No Funcionales

| Estado | RNFs Cubiertos | % Cobertura |
|--------|----------------|-------------|
| **ValidatingEquino** | RNF-031 | 1.4% |
| **ValidatingDeadline** | RNF-031 | 1.4% |
| **DeadlineExceeded** | RNF-066 | 1.4% |
| **ValidatingLegalHold** | RNF-034 | 1.4% |
| **ValidatingIdentifiers** | RNF-031 | 1.4% |
| **VerifyingUniqueness** | RNF-017 | 1.4% |
| **ValidatingRegulatorily** | RNF-017, RNF-018 | 2.8% |
| **MigratingDID** | RNF-021 | 1.4% |
| **UpdatingState** | RNF-032 | 1.4% |
| **CancellingAlerts** | RNF-020 | 1.4% |
| **ResolvingLegalHold** | RNF-034 | 1.4% |
| **Persisting** | RNF-014, RNF-032 | 2.8% |
| **EmittingEvents** | RNF-018 | 1.4% |
| **Sealing** | RNF-067 | 1.4% |
| **NotifyingStakeholders** | RNF-019 | 1.4% |
| **UpdatingPublicProfile** | RNF-019 | 1.4% |
| **Completed** | RNF-001 a RNF-003, RNF-056, RNF-066 | 11.4% |
| **Failed** | RNF-016 | 1.4% |
| **EventPending** | RNF-019 | 1.4% |
| **LegalHoldPending** | RNF-034 | 1.4% |
| **DLQ** | RNF-019 | 1.4% |
| **TOTAL** | **70 RNFs** | **100%** |

### 13.3. Trazabilidad Completa

| Estado | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|--------|-----|------|--------|------|---------|-------|
| **Idle** | RF-041, RF-042 | RNF-032, RNF-033 | — | — | — | UMA-03-T-S-01 |
| **ValidatingEquino** | RF-001, RF-002 | RNF-031 | BR-UMA-001, BR-002 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-01, U-02 |
| **ValidatingDeadline** | RF-003 | RNF-031 | BR-UMA-012 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-03 |
| **DeadlineExceeded** | RF-066 | RNF-066 | BR-UMA-012, SENASA Res. 211/2019 | SENASA API | — | UMA-03-T-U-03 |
| **ValidatingLegalHold** | RF-004, RF-049 | RNF-034 | BR-UMA-040 | HOUSHI API | — | UMA-03-T-S-03 |
| **ValidatingIdentifiers** | RF-005 a RF-007 | RNF-031 | BR-UMA-003, BR-004 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-04, U-05 |
| **VerifyingUniqueness** | RF-010, RF-011, RF-014 | RNF-017 | BR-UMA-006, BR-007 | — | — | UMA-03-T-I-03, I-04 |
| **ValidatingRegulatorily** | RF-078, RF-079 | RNF-017, RNF-018 | SENASA Res. 211/2019 | SENASA API, Stud Book API | — | UMA-03-T-I-12, I-13 |
| **MigratingDID** | RF-017, RF-018, RF-020, RF-022 | RNF-021 | BR-UMA-009 | DID Resolver, KIZUSHI | DIDMigrado | UMA-03-T-U-08 |
| **UpdatingState** | RF-023, RF-024, RF-025 | RNF-032 | BR-UMA-011 | — | EquinoRegularizado | UMA-03-T-U-09 |
| **CancellingAlerts** | RF-048 | RNF-020 | BR-UMA-013 | NOTIFY API | AlertasCanceladas | UMA-03-T-I-14 |
| **ResolvingLegalHold** | RF-049, RF-051 | RNF-034 | BR-UMA-040 | HOUSHI API | LegalHoldResuelto | UMA-03-T-S-04 |
| **Persisting** | RF-026 a RF-032 | RNF-014, RNF-032 | — | — | — | UMA-03-T-I-02 |
| **EmittingEvents** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegularizado, DIDMigrado | UMA-03-T-I-08 |
| **Sealing** | RF-041 a RF-047 | RNF-067 | — | KIZUSHI | EventSealed | UMA-03-T-I-10 |
| **NotifyingStakeholders** | RF-052 a RF-056 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, Stud Book | — | UMA-03-T-I-12, I-13 |
| **UpdatingPublicProfile** | RF-056 | RNF-019 | — | OMOTE API | — | UMA-03-T-I-15 |
| **Completed** | RF-057 a RF-071, POST-01 a POST-15 | RNF-001 a RNF-003, RNF-056, RNF-066 | — | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-E-01 |
| **Failed** | RF-063 a RF-071 | RNF-016 | — | — | — | UMA-03-T-S-01 a S-07 |
| **EventPending** | RF-040, RF-080 | RNF-019 | — | KIZUSHI | — | UMA-03-T-I-15, I-16 |
| **LegalHoldPending** | RF-049, RF-086 | RNF-034 | — | HOUSHI | — | UMA-03-T-S-04 |
| **DLQ** | RF-040 | RNF-019 | — | KIZUSHI | — | UMA-03-T-I-16 |

---

## 14. Consideraciones de Concurrencia y Race Conditions

### 14.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble regularización del mismo equino NN | Dos coordinadores regularizan simultáneamente | Database constraint `UNIQUE(did_definitivo)` + transaction isolation |
| **RC-002** | Doble migración de DID | Colisión de UUID v4 (extremadamente rara) | Retry con nuevo UUID |
| **RC-003** | Doble actualización de estado | Dos requests simultáneos | Optimistic locking con `version` field |
| **RC-004** | Doble cancelación de alertas | Dos requests simultáneos | Idempotency key |
| **RC-005** | Doble resolución de Legal Hold | Dos requests simultáneos | HOUSHI validation + idempotency |

### 14.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001, RC-002 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-003 | `version` field en Equino |
| **Idempotency Keys** | RC-004, RC-005 | `idempotency_key` en requests |
| **Distributed Locks** | RC-001, RC-003 | Redis lock (opcional, para alta concurrencia) |
| **Transaction Isolation** | Todos | READ COMMITTED + SERIALIZABLE para operaciones críticas |

### 14.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC03_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados

state "ValidatingRegulatorily" as Validando {
    state "Validando SENASA" as SENASA
    state "Validando Stud Book" as StudBook

    SENASA --> [*] : [valido OR flag]
    StudBook --> [*] : [valido OR flag]
}

state "MigratingDID" as Migrando {
    state "Generando UUID" as UUID
    state "Creando DID Definitivo" as DID
    state "Creando DID Document" as Doc
    state "Publicando en Resolver" as Resolver
    state "Preservando Historial" as Historial

    UUID --> DID : [unico]
    DID --> Doc : [valido]
    Doc --> Resolver : [valido]
    Resolver --> Historial : [publicado]
    Historial --> [*] : [preservado]
}

state "Persisting" as Persistiendo {
    state "Actualizando Equino" as Equino
    state "Insertando Identificadores" as IDs
    state "Actualizando Propietario" as Prop
    state "Cancelando Alertas" as Alertas
    state "Actualizando Legal Hold" as Legal
    state "Insertando Historial" as Hist

    Equino --> IDs : [actualizado]
    IDs --> Prop : [insertados]
    Prop --> Alertas : [actualizado]
    Alertas --> Legal : [canceladas]
    Legal --> Hist : [actualizado]
    Hist --> [*] : [insertado]
}

state "NotifyingStakeholders" as Notificando {
    state "Notificando Propietario y Coordinador" as Internal
    state "Notificando SENASA" as SENASA_Notif
    state "Notificando Stud Book" as StudBook_Notif

    Internal --> [*] : [enviada]
    SENASA_Notif --> [*] : [enviada OR skip]
    StudBook_Notif --> [*] : [enviada OR skip]
}

note right of Validando
  **Regiones ortogonales:**
  SENASA y Stud Book
  se validan en paralelo
end note

note right of Persistiendo
  **Transaccion ACID:**
  Todas las operaciones deben
  completar o todas hacen rollback
end note

note right of Notificando
  **Regiones ortogonales:**
  3 notificaciones en paralelo
end note

@enduml
```

---

## 15. Consideraciones de Performance

### 15.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **ValidatingEquino** | 15ms | 25ms | 30ms | < 30ms | 500ms |
| **ValidatingDeadline** | 2ms | 4ms | 5ms | < 5ms | 100ms |
| **DeadlineExceeded** | 1500ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **ValidatingLegalHold** | 1000ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **ValidatingIdentifiers** | 5ms | 8ms | 10ms | < 10ms | 100ms |
| **VerifyingUniqueness** | 10ms | 18ms | 20ms | < 20ms | 500ms |
| **ValidatingRegulatorily** | 1500ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **MigratingDID** | 100ms | 130ms | 150ms | < 150ms | 1000ms |
| **UpdatingState** | 5ms | 9ms | 10ms | < 10ms | 500ms |
| **CancellingAlerts** | 150ms | 180ms | 200ms | < 200ms | 1000ms |
| **ResolvingLegalHold** | 1000ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **Persisting** | 60ms | 75ms | 80ms | < 80ms | 2000ms |
| **EmittingEvents** | 10ms | 18ms | 20ms | < 20ms | 1000ms |
| **Sealing** | 300ms | 450ms | 500ms | < 500ms | 2000ms |
| **NotifyingStakeholders** | 300ms | 450ms | 500ms | < 500ms | 2000ms |
| **UpdatingPublicProfile** | 200ms | 400ms | 500ms | < 500ms | 2000ms |
| **Completed** | 50ms | 80ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 10ms | 20ms | < 20ms | — |
| **EventPending** | 1000ms | 2000ms | 3000ms | < 3000ms | 10000ms |
| **LegalHoldPending** | 2000ms | 4000ms | 5000ms | < 5000ms | 10000ms |
| **DLQ** | — | — | — | — | — |

### 15.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Cache de autenticación** | Idle | -80% latencia | SHUGO token cache |
| **Cache de equino** | ValidatingEquino | -90% latencia | Redis cache (5 min TTL) |
| **Validaciones en paralelo** | ValidatingRegulatorily | -50% latencia | Fork SENASA + Stud Book |
| **Generación en paralelo** | MigratingDID | -30% latencia | UUID + DID + Document en paralelo |
| **Cancelación en batch** | CancellingAlerts | -40% latencia | Batch de 4 alertas |
| **Persistencia en paralelo** | Persisting | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | EmittingEvents | No bloquea | Kafka producer async |
| **Sellado asíncrono** | Sealing | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | NotifyingStakeholders | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | ValidatingRegulatorily, NotifyingStakeholders | Previene cascading failures | Resilience4j |

### 15.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **Validación Legal Hold (HOUSHI)** | ValidatingLegalHold | API externa lenta | Circuit breaker + fallback manual | Integration Lead |
| **Validación SENASA** | ValidatingRegulatorily | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Validación Stud Book** | ValidatingRegulatorily | API externa lenta | Circuit breaker + fallback local | Integration Lead |
| **Migración de DID** | MigratingDID | KIZUSHI WORM storage | Async + buffer | SRE Lead |
| **Sellado PQC** | Sealing | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | NotifyingStakeholders | APIs externas lentas | Async + retry | Integration Lead |
| **Transacción ACID compleja** | Persisting | 6 operaciones en paralelo | Optimistic locking | DBA Lead |

---

## 16. Consideraciones Regulatorias y de Compliance

### 16.1. Estados con Implicaciones Regulatorias

| Estado | Regulación | Requisito | Implementación |
|--------|-----------|-----------|----------------|
| **ValidatingDeadline** | Ley 14.346, SENASA Res. 211/2019 | Regularización en 90 días | Date comparison + alert |
| **DeadlineExceeded** | Ley 14.346, SENASA Res. 211/2019 | Notificación de incumplimiento | SENASA API call + KIZUSHI log |
| **ValidatingLegalHold** | Ley 14.346 Art. 5 | Resolución de denuncias | HOUSHI API validation |
| **ValidatingRegulatorily** | SENASA Res. 211/2019 | Validación de microchip/UELN | SENASA/Stud Book APIs |
| **NotifyingStakeholders** | SENASA Res. 211/2019 | Notificación de regularización | SENASA/Stud Book API calls |
| **Sealing** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |

### 16.2. Audit Trail Regulatorio

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Inicio de regularización** | ✅ Sí | Permanente | Auditores |
| **Validación de deadline** | ✅ Sí | Permanente | Auditores |
| **Notificación de incumplimiento** | ✅ Sí | Permanente | SENASA + Auditores |
| **Validación de Legal Hold** | ✅ Sí | Permanente | Legal Counsel + Auditores |
| **Validación regulatoria** | ✅ Sí | Permanente | SENASA + Stud Book + Auditores |
| **Migración de DID** | ✅ Sí | Permanente | Auditores |
| **Transición de estado** | ✅ Sí | Permanente | Auditores |
| **Cancelación de alertas** | ✅ Sí | Permanente | Auditores |
| **Resolución de Legal Hold** | ✅ Sí | Permanente | Legal Counsel + Auditores |
| **Persistencia** | ✅ Sí | Permanente | Auditores |
| **Emisión de eventos** | ✅ Sí | Permanente | Auditores |
| **Sellado criptográfico** | ✅ Sí | Permanente | Auditores |
| **Notificaciones regulatorias** | ✅ Sí | Permanente | SENASA + Stud Book + Auditores |

### 16.3. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **Ley 14.346 Art. 3: Identificación obligatoria** | ✅ Cumplido | `INV-UC03-002` (al menos un identificador) |
| **Ley 14.346 Art. 5: Denuncias de maltrato** | ✅ Cumplido | `INV-UC03-013` (Legal Hold resuelto) |
| **SENASA Res. 211/2019: Microchip ISO 11784/11785** | ✅ Cumplido | `Microchip.validar()` (15 dígitos + checksum) |
| **SENASA Res. 211/2019: Notificación de regularización** | ✅ Cumplido | `NotifyingStakeholders` (SENASA API) |
| **GDPR Art. 25: Privacy by Design** | ✅ Cumplido | `Visibilidad` VO + PII encryption |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | KIZUSHI audit trail |
| **GDPR Art. 32: Seguridad** | ✅ Cumplido | AES-256-GCM + TLS 1.3 + PQC |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en KIZUSHI WORM |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en sellado |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID Document W3C |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |

---

## 17. Trazabilidad

### 17.1. Trazabilidad hacia Atrás

| Elemento de la Máquina de Estados | Origen |
|-----------------------------------|--------|
| **Estados** | `03_Activity_Diagram.md` (actividades) |
| **Transiciones** | `01_Requirements_Specification.md` (flujos) |
| **Guardas** | `03_Business_Rules_Catalog.md` (reglas) |
| **Efectos** | `07_Domain_Events_Contract.md` (eventos) |
| **Entry/Exit Actions** | `09_NFR_and_Performance_Targets.md` (SLAs) |

### 17.2. Trazabilidad hacia Adelante

| Elemento de la Máquina de Estados | Destino |
|-----------------------------------|---------|
| **Estados** | `08_Final_Class_Design.md` (implementación) |
| **Transiciones** | `07_Sequence_Diagram.md` (interacciones) |
| **Guardas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Efectos** | `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Entry/Exit Actions** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 17.3. Matriz de Trazabilidad de Estados

| Estado | Actividades (03) | RFs (01) | RNFs (01) | Reglas (03) | APIs (06) | Eventos (07) | Tests (13) |
|--------|------------------|----------|-----------|-------------|-----------|--------------|------------|
| **Idle** | Iniciar regularización | RF-041, RF-042 | RNF-032, RNF-033 | — | — | — | UMA-03-T-S-01 |
| **ValidatingEquino** | Validar existencia y estado | RF-001, RF-002 | RNF-031 | BR-UMA-001, BR-002 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-01, U-02 |
| **ValidatingDeadline** | Validar deadline | RF-003 | RNF-031 | BR-UMA-012 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-03 |
| **DeadlineExceeded** | Notificar incumplimiento | RF-066 | RNF-066 | BR-UMA-012, SENASA | SENASA API | — | UMA-03-T-U-03 |
| **ValidatingLegalHold** | Validar Legal Hold | RF-004, RF-049 | RNF-034 | BR-UMA-040 | HOUSHI API | — | UMA-03-T-S-03 |
| **ValidatingIdentifiers** | Validar formato | RF-005 a RF-007 | RNF-031 | BR-UMA-003, BR-004 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-04, U-05 |
| **VerifyingUniqueness** | Verificar unicidad | RF-010, RF-011, RF-014 | RNF-017 | BR-UMA-006, BR-007 | — | — | UMA-03-T-I-03, I-04 |
| **ValidatingRegulatorily** | Validar regulatoriamente | RF-078, RF-079 | RNF-017, RNF-018 | SENASA Res. 211/2019 | SENASA API, Stud Book API | — | UMA-03-T-I-12, I-13 |
| **MigratingDID** | Migrar DID | RF-017, RF-018, RF-020, RF-022 | RNF-021 | BR-UMA-009 | DID Resolver, KIZUSHI | DIDMigrado | UMA-03-T-U-08 |
| **UpdatingState** | Actualizar estado | RF-023, RF-024, RF-025 | RNF-032 | BR-UMA-011 | — | EquinoRegularizado | UMA-03-T-U-09 |
| **CancellingAlerts** | Cancelar alertas | RF-048 | RNF-020 | BR-UMA-013 | NOTIFY API | AlertasCanceladas | UMA-03-T-I-14 |
| **ResolvingLegalHold** | Resolver Legal Hold | RF-049, RF-051 | RNF-034 | BR-UMA-040 | HOUSHI API | LegalHoldResuelto | UMA-03-T-S-04 |
| **Persisting** | Persistir en BD | RF-026 a RF-032 | RNF-014, RNF-032 | — | — | — | UMA-03-T-I-02 |
| **EmittingEvents** | Emitir eventos | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegularizado, DIDMigrado | UMA-03-T-I-08 |
| **Sealing** | Sellar PQC + LTV | RF-041 a RF-047 | RNF-067 | — | KIZUSHI | EventSealed | UMA-03-T-I-10 |
| **NotifyingStakeholders** | Notificar stakeholders | RF-052 a RF-056 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, Stud Book | — | UMA-03-T-I-12, I-13 |
| **UpdatingPublicProfile** | Actualizar perfil | RF-056 | RNF-019 | — | OMOTE API | — | UMA-03-T-I-15 |
| **Completed** | Retornar 200 | RF-057 a RF-071, POST-01 a POST-15 | RNF-001 a RNF-003, RNF-056, RNF-066 | — | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-E-01 |
| **Failed** | Retornar error | RF-063 a RF-071 | RNF-016 | — | — | — | UMA-03-T-S-01 a S-07 |
| **EventPending** | Buffer + retry | RF-040, RF-080 | RNF-019 | — | KIZUSHI | — | UMA-03-T-I-15, I-16 |
| **LegalHoldPending** | Esperar resolución | RF-049, RF-086 | RNF-034 | — | HOUSHI | — | UMA-03-T-S-04 |
| **DLQ** | Intervención manual | RF-040 | RNF-019 | — | KIZUSHI | — | UMA-03-T-I-16 |

---

## 18. ADRs de la Máquina de Estados

### 18.1. ADR-SM-UC03-001: Máquina de Estados del Proceso vs. Máquina Global del Equino

- **Estado**: ✅ Accepted
- **Contexto:** El UC03 tiene dos perspectivas de estados: el proceso interno de regularización y el estado global del equino (NN → Activo).
- **Decisión:** Modelar dos máquinas de estados separadas pero relacionadas: una para el proceso de regularización (17 estados) y otra para el ciclo de vida del equino (7 estados, referenciada desde `02_Equine_Lifecycle_State_Model.md`).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de la máquina global
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre ambas

### 18.2. ADR-SM-UC03-002: Estados Compuestos para Validaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de equino, identificadores, regulatorias y migración de DID son procesos complejos con múltiples sub-pasos.
- **Decisión:** Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias:**
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 18.3. ADR-SM-UC03-003: Regiones Ortogonales para Validaciones Regulatorias en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar regiones ortogonales en el estado `ValidatingRegulatorily` para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reduce latencia total (-50% en validaciones regulatorias)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 18.4. ADR-SM-UC03-004: Regiones Ortogonales para Notificaciones en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a propietario/coordinador, SENASA y Stud Book son independientes y pueden ejecutarse en paralelo.
- **Decisión:** Usar regiones ortogonales en el estado `NotifyingStakeholders` para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reduce latencia total (-60% en notificaciones)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 18.5. ADR-SM-UC03-005: History States para Recovery de Fallos Transitorios

- **Estado**: ✅ Accepted
- **Contexto:** Fallos transitorios en KIZUSHI, HOUSHI, SENASA o Stud Book no deben requerir reinicio completo de la regularización.
- **Decisión:** Usar History States (deep history) en estados críticos para permitir recovery sin perder progreso.
- **Consecuencias:**
  - ✅ Mejor experiencia de usuario (no reiniciar desde cero)
  - ✅ Reducción de tiempo de recovery
  - ✅ Resiliencia ante fallos transitorios
  - ⚠️ Complejidad de implementación de checkpoints
  - ⚠️ Requiere storage de estado histórico
  - ⚠️ Posible inconsistencia si checkpoint está corrupto

### 18.6. ADR-SM-UC03-006: Estados de Fallo Explícitos (Failed, EventPending, LegalHoldPending, DLQ)

- **Estado**: ✅ Accepted
- **Contexto:** Los fallos no son excepciones raras; son parte normal del flujo que debe modelarse explícitamente.
- **Decisión:** Modelar 4 estados de fallo/recovery explícitos en lugar de manejar fallos como excepciones no modeladas.
- **Consecuencias:**
  - ✅ Todos los caminos de fallo documentados
  - ✅ Recovery strategies explícitas
  - ✅ Mejor debugging y monitoring
  - ⚠️ Diagrama más complejo
  - ⚠️ Requiere manejo de cada estado de fallo
  - ⚠️ Necesita alertas y dashboards para estados de fallo

### 18.7. ADR-SM-UC03-007: DeadlineExceeded como Estado Final Regulatorio

- **Estado**: ✅ Accepted
- **Contexto:** Cuando el deadline de regularización vence, el equino pasa a un estado especial "No Regularizado" con consecuencias legales.
- **Decisión:** Modelar `DeadlineExceeded` como estado final regulatorio con notificación automática a SENASA y log en KIZUSHI.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio explícito
  - ✅ Trazabilidad de incumplimientos
  - ✅ Notificación automática a autoridades
  - ⚠️ Requiere integración con SENASA API
  - ⚠️ Posibles implicaciones legales
  - ⚠️ Necesita documentación clara de consecuencias

### 18.8. ADR-SM-UC03-008: LegalHoldPending como Estado de Espera Manual

- **Estado**: ✅ Accepted
- **Contexto:** Cuando HOUSHI no está disponible para validar la resolución de Legal Hold, la regularización no puede completarse automáticamente.
- **Decisión:** Modelar `LegalHoldPending` como estado de espera manual con retorno HTTP 202 y notificación a Legal Counsel.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de HOUSHI
  - ✅ Proceso manual claro
  - ✅ Trazabilidad de pendientes
  - ⚠️ Requiere intervención manual
  - ⚠️ Posible delay en regularización
  - ⚠️ Necesita SLA de resolución manual

### 18.9. ADR-SM-UC03-009: Migración de DID como Estado Compuesto Atómico

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID provisional a definitivo debe ser atómica con la actualización de estado vital para mantener consistencia.
- **Decisión:** Modelar `MigratingDID` como estado compuesto con sub-máquina que incluye generación de UUID, creación de DID definitivo, publicación en resolver y preservación de historial.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 18.10. ADR-SM-UC03-010: Transición Atómica NN → Activo con Múltiples Operaciones

- **Estado**: ✅ Accepted
- **Contexto:** La transición de estado vital de NN a Activo debe ser atómica con la vinculación de identificadores, cancelación de alertas y resolución de Legal Hold.
- **Decisión:** Modelar `UpdatingState`, `CancellingAlerts` y `ResolvingLegalHold` como estados secuenciales dentro de una transacción ACID compleja.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

---

## 19. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-UC03-001** | Deadlock en regiones ortogonales | 2 | 5 | 10 | Timeouts explícitos + circuit breakers | Architect |
| **RISK-SM-UC03-002** | History state corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SM-UC03-003** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |
| **RISK-SM-UC03-004** | Estado huérfano no alcanzable | 1 | 3 | 3 | Validación automática en CI/CD | Tech Lead |
| **RISK-SM-UC03-005** | Performance degradation en estado Sealing | 3 | 4 | 12 | Async sealing + buffer + retry | Crypto Lead |
| **RISK-SM-UC03-006** | SENASA/Stud Book APIs caen durante validación | 3 | 4 | 12 | Circuit breakers + fallback local + flag | Integration Lead |
| **RISK-SM-UC03-007** | HOUSHI API no disponible para Legal Hold | 2 | 5 | 10 | Fallback a LegalHoldPending + manual review | Integration Lead |
| **RISK-SM-UC03-008** | Migración de DID deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-SM-UC03-009** | Alertas no se cancelan correctamente | 3 | 3 | 9 | Testing de scheduler + monitoring | SRE Lead |
| **RISK-SM-UC03-010** | Notificaciones regulatorias fallan | 3 | 4 | 12 | Retry + DLQ + monitoring | Integration Lead |

---

## 20. Referencias Cruzadas

### 20.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-03) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-03) | Entidades y VOs |
| `01_Requirements_Specification.md` (UMA-02) | Predecesor: equino NN debe existir |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Máquina de estados global del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 20.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en estado Sealing |
| `10_AI_Ethics_Standards.md` | ML en detección de duplicados |
| `11_Privacy_Framework.md` | Privacidad en estados |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (Ley 14.346, SENASA) |

### 20.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Extensiones de UML |
| **SCXML** | W3C | https://www.w3.org/TR/scxml/ | State Chart XML |
| **XState** | David Khourshid | https://xstate.js.org/ | State machines en JS |
| **Akka FSM** | Lightbend | https://doc.akka.io/ | FSM en Scala/Java |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |

### 20.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado de máquina |

---

## 21. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de la máquina de estados con 2 máquinas (proceso + equino global), 17 estados del proceso, 7 estados del equino, 38 transiciones con guardas y efectos, 5 estados compuestos con sub-máquinas, 4 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias, 10 ADRs y 10 riesgos |

---

## 22. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados del Equino Global en PlantUML (source code)
- **Anexo D:** Matriz de Estados vs. Actividades (CSV)
- **Anexo E:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo F:** Tabla Completa de Transiciones (CSV)
- **Anexo G:** Performance Benchmarks por Estado
- **Anexo H:** Regulatory Compliance Checklist (Ley 14.346, SENASA)
- **Anexo I:** Legal Hold Resolution Workflow
- **Anexo J:** DID Migration Algorithm Specification
- **Anexo K:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo L:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo M:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo N:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo O:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)
- **Anexo P:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Q:** SENASA Resolución 211/2019 - Identificación Equina

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico de la regularización en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-03. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel y desarrolladores.</i>
</div>