# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel, Compliance Officers y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 State Machines, Harel Statecharts, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Contexto: Relación con la Máquina de Estados Global del EPIC](#4-contexto-relación-con-la-máquina-de-estados-global-del-epic)
- [5. Máquina de Estados del Proceso de Gestión (UC04)](#5-máquina-de-estados-del-proceso-de-gestión-uc04)
- [6. Máquina de Estados del Identificador (Vista Global)](#6-máquina-de-estados-del-identificador-vista-global)
- [7. Descripción Detallada de Estados](#7-descripción-detallada-de-estados)
- [8. Descripción Detallada de Transiciones](#8-descripción-detallada-de-transiciones)
- [9. Estados Compuestos y Sub-Máquinas](#9-estados-compuestos-y-sub-máquinas)
- [10. Regiones Ortogonales (Concurrencia)](#10-regiones-ortogonales-concurrencia)
- [11. Historias y Checkpoints](#11-historias-y-checkpoints)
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

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de gestión de identificadores** como el **ciclo de vida de verificación** de cada identificador individual.

A diferencia de los UCs anteriores, UMA-04 introduce una **máquina de estados dual**:

1. **Máquina del Proceso de Gestión (UC04)**: Modela el flujo interno del caso de uso, desde que el actor inicia la gestión hasta que la operación (vinculación, verificación, actualización, desvinculación, re-verificación) se completa exitosamente.

2. **Máquina del Estado de Verificación del Identificador**: Modela los estados específicos de cada identificador individual (`Pendiente`, `Verificado`, `VerificacionFallida`, `PendienteReVerificacion`, `ReVerificacionFallida`, `Desvinculado`) y sus transiciones a lo largo del ciclo de vida completo.

### 1.2. Doble Perspectiva

Este documento aborda **dos máquinas de estados complementarias**:

1. **Máquina de Estados del Proceso de Gestión (UC04)**: Modela el flujo interno del caso de uso, con estados como `Idle`, `ValidatingEquino`, `ValidatingFormat`, `VerifyingUniqueness`, `VerifyingRegulatorily`, `Linking`, `Verifying`, `Updating`, `Unlinking`, `ReVerifying`, `Persisting`, `EmittingEvents`, `Sealing`, `Notifying`, `Completed`, `Failed`, `EventPending`.

2. **Máquina de Estados del Identificador (Vista Global)**: Modela cómo el UC04 interactúa con la máquina de estados del identificador individual, que tiene estados únicos: `Pendiente`, `Verificado`, `VerificacionFallida`, `PendienteReVerificacion`, `ReVerificacionFallida`, `Desvinculado`.

### 1.3. Particularidades de UMA-04 vs. UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) |
|---------|---------------------|---------------------|------------------------|---------------------|
| **Estados del proceso** | 13 | 15 | 17 | **18** (+ ReVerifying, Unlinking) |
| **Estados del identificador** | 1 (creado) | 0 | 1 (vinculado) | **6** (ciclo de vida completo) |
| **Transiciones** | 28 | 32 | 38 | **40+** |
| **Estados compuestos** | 3 | 4 | 5 | **6** (+ VerifyingRegulatorily, ReVerifying) |
| **Regiones ortogonales** | 2 | 3 | 4 | **4** (+ re-verificación periódica) |
| **Ciclo de vida CRUD** | Create only | Create only | Update + Migrate | **Full CRUD** |
| **Re-verificación periódica** | No | No | No | **Sí** (cada 12 meses) |
| **Fallback regulatorio** | No | No | Sí | **Sí** (con flag pending_verification) |
| **Soft delete** | No | No | No | **Sí** (desvinculación) |
| **Optimistic locking** | No | No | Sí | **Sí** (version field) |
| **Estados de identificador** | 1 | 0 | 1 | **6** |
| **Integración UMA-05** | Opcional | Opcional | No | **Obligatoria** |

### 1.4. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC04
2. **Documentar estados y transiciones** del proceso de gestión de identificadores
3. **Modelar máquina de estados del identificador** con 6 estados de verificación
4. **Especificar guardas y efectos** de cada transición
5. **Integrar con la máquina global** del ciclo de vida del equino
6. **Identificar estados compuestos** y regiones ortogonales
7. **Modelar concurrencia** con regiones ortogonales (verificación regulatoria, notificaciones)
8. **Servir como contrato** entre negocio, desarrollo, legal y compliance
9. **Facilitar la trazabilidad** desde requisitos hasta implementación
10. **Servir de base** para el diagrama de secuencia y robustez
11. **Identificar puntos de fallo** y estrategias de recovery
12. **Modelar re-verificación periódica** con job scheduler
13. **Modelar fallback regulatorio** con flags de estado
14. **Modelar desvinculación segura** con validaciones estrictas
15. **Modelar optimistic locking** para prevenir race conditions

### 1.5. Alcance

Este documento cubre:

- ✅ **2 máquinas de estados**: Proceso de Gestión + Identificador (vista global)
- ✅ **18 estados** en la máquina del proceso de gestión
- ✅ **6 estados** en la máquina del identificador
- ✅ **40+ transiciones** con guardas y efectos documentados
- ✅ **6 estados compuestos** con sub-máquinas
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
| `01_Requirements_Specification.md` (UMA-04) | **Fuente**: flujos y reglas de negocio |
| `02_Use_Case_Diagram.md` (UMA-04) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-04) | **Complementa**: entidades y VOs |
| `01_Requirements_Specification.md` (UMA-03) | **Predecesor**: equino debe estar en estado Activo |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Referencia**: máquina global del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de estados |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machines

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC04 |
|----------|--------------|-------------|
| **State** | Rectángulo redondeado | Estados del proceso y del identificador |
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

| Concepto | Descripción | Aplicación en UC04 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `VerifyingRegulatorily` con sub-estados |
| **Orthogonal Regions** | Concurrencia explícita | Verificación SENASA + Stud Book + FEI en paralelo |
| **History States** | Memoria de estado anterior | Recovery tras fallo de APIs regulatorias |
| **Deferred Events** | Eventos pospuestos | Eventos de re-verificación programada |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones de progreso |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC04-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC04-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC04-3** | **Reachability** | Todos los estados alcanzables desde initial |
| **SM-UC04-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC04-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC04-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC04-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC04-8** | **Entry/Exit Actions** | Acciones de entrada/salida explícitas |
| **SM-UC04-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC04-10** | **Traceability** | Cada estado trazable a requisitos |
| **SM-UC04-11** | **CRUD Lifecycle** | Ciclo de vida CRUD completo modelado |
| **SM-UC04-12** | **Append-Only Integrity** | Estados de historial inmutable |
| **SM-UC04-13** | **Safe Unlinking** | Desvinculación con validaciones estrictas |
| **SM-UC04-14** | **Graceful Fallback** | Fallback para APIs regulatorias |
| **SM-UC04-15** | **Periodic Re-verification** | Estados de re-verificación periódica |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `VerifyingRegulatorily` |
| **Transición** | verbo + sustantivo | `verificarConOrganismo` |
| **Evento** | sustantivo + verbo en pasado | `IdentificadorVerificado` |
| **Guarda** | expresión booleana | `[formato válido]` |
| **Efecto** | verbo en infinitivo | `/ actualizar estado verificación` |
| **Entry Action** | `entry / inicializar` | `entry / iniciar timer re-verificación` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear APIs externas` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Estados de validación | `ValidatingEquino`, `ValidatingFormat`, `VerifyingUniqueness` |
| **🟢 Verde** | Estados de éxito | `Completed`, `Verificado` |
| **🟠 Naranja** | Estados de espera/retry | `VerificacionFallida`, `PendienteReVerificacion`, `EventPending` |
| **🔴 Rojo** | Estados de fallo | `Failed`, `ReVerificacionFallida` |
| **🟣 Morado** | Estados de operación CRUD | `Linking`, `Updating`, `Unlinking`, `ReVerifying` |
| **🟡 Amarillo** | Estados de notificación | `Notifying`, `Pendiente` |
| **⚫ Negro** | Pseudostados | Initial, Final, History, Junction |

### 3.3. Anotaciones de Performance

Cada estado incluye:

```
[SLA: <target] [Avg Duration: Xms] [Timeout: Yms]
```

**Ejemplo:**

```
[SLA: <500ms] [Avg: 200ms] [Timeout: 2000ms]
```

### 3.4. Anotaciones Regulatorias

Cada estado regulatorio incluye:

```
[REG: Ley/Resolución] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [Compliance: Obligatorio]
```

---

## 4. Contexto: Relación con la Máquina de Estados Global del EPIC

### 4.1. Posición del UC04 en la Máquina Global

El UC04 opera sobre equinos ya identificados (estado `Activo`) y gestiona el ciclo de vida completo de sus identificadores. Es el **UC de gestión continua** post-regularización.

```plantuml
@startuml UC04_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC04 en la Maquina de Estados Global

[*] --> NN : "UC02: Registrar Equino NN"

NN --> Activo : "UC03: Regularizar Identidad\n(con microchip/UELN)"
NN --> Fallecido : "UC18: Fallecimiento\n(sin regularizar)"

Activo --> Activo : "UC04: Gestionar Identificadores\n(CRUD + Re-verificacion)\n[Misma maquina, cambia identificadores]"

Activo --> En_Rescate : "UC18: Transicion a Rescate"
Activo --> Retirado : "UC18: Transicion a Retiro"
Activo --> Fallecido : "UC18: Fallecimiento Natural"

En_Rescate --> En_Rehabilitacion : "UC18"
En_Rehabilitacion --> Activo : "UC18"
En_Rehabilitacion --> Adoptado : "UC18"
Adoptado --> Activo : "UC18 (retorno)"
Retirado --> Fallecido : "UC18"
Fallecido --> [*]

note right of Activo
  **UC04 opera aqui:**
  - CRUD de identificadores
  - Re-verificacion periodica
  - Desvinculacion segura
  - Historial inmutable
  Sin cambiar estado vital del equino
end note

note left of Activo
  **UC de Gestion Continua (UC04):**
  A diferencia de UC01/02/03 que
  crean o transicionan, UC04
  gestiona el ciclo de vida de
  identificadores existentes
end note

@enduml

```

### 4.2. Diferencias entre Máquina de UC04 y Máquina Global

| Aspecto | Máquina de UC04 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de gestión (minutos) | Ciclo de vida completo (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a minutos | Años |
| **Actores** | Sistema + actor que gestiona | Múltiples actores y sistemas |
| **Transiciones** | 40+ | 14 |
| **Estados** | 18 (proceso) + 6 (identificador) | 7 |
| **Propósito** | Validar gestión exitosa | Gestionar ciclo de vida |
| **CRUD operations** | Sí (completo) | No |
| **Re-verificación** | Sí (cada 12 meses) | No |
| **Fallback regulatorio** | Sí (con flags) | No |
| **Soft delete** | Sí (desvinculación) | No |
| **Optimistic locking** | Sí (version field) | No |

---

## 5. Máquina de Estados del Proceso de Gestión (UC04)

### 5.1. Diagrama Principal

```plantuml
@startuml UC04_State_Machine_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Maquina de Estados del Proceso de Gestion - UC04

[*] --> Idle

state Idle {
    entry : inicializar contexto
    do : esperar input del actor
    exit : validar permisos
}

Idle --> ValidatingEquino : request recibido - validar equino

state ValidatingEquino {
    entry : buscar equino en BD
    do : validar existencia, estado vital Activo y Legal Hold resuelto
    exit : retornar resultado
}

ValidatingEquino --> SelectingOperation : equino valido y Activo
ValidatingEquino --> Failed : equino no existe (404)
ValidatingEquino --> Failed : estado no es Activo (409)
ValidatingEquino --> Failed : Legal Hold activo (403)

state SelectingOperation {
    entry : cargar tipos de operacion
    do : mostrar opciones CRUD
    exit : seleccionar operacion
}

SelectingOperation --> ValidatingFormat : operacion = Vincular
SelectingOperation --> Verifying : operacion = Verificar
SelectingOperation --> Updating : operacion = Actualizar
SelectingOperation --> Unlinking : operacion = Desvincular
SelectingOperation --> ReVerifying : operacion = Re-verificar
SelectingOperation --> QueryingHistory : operacion = Consultar historial

state ValidatingFormat {
    entry : cargar validador por tipo
    do : validar formato, checksum Luhn (microchip) y estructura (UELN)
    exit : retornar resultado
}

ValidatingFormat --> VerifyingUniqueness : formato valido
ValidatingFormat --> Failed : formato invalido (400)

state VerifyingUniqueness {
    entry : consultar BD
    do : verificar unicidad global y duplicados fuzzy con UMA-05
    exit : retornar resultado
}

VerifyingUniqueness --> VerifyingRegulatorily : sin duplicados
VerifyingUniqueness --> Failed : duplicado exacto (409)
VerifyingUniqueness --> FlaggedForReview : duplicado probable - flaggear para revision

state FlaggedForReview {
    entry : flaggear identificador
    do : notificar a revisor y programar revision manual
    exit : continuar con vinculacion pendiente
}

FlaggedForReview --> VerifyingRegulatorily : revision manual OK

state VerifyingRegulatorily {
    entry : preparar requests
    do : verificar con SENASA (microchip), Stud Book (UELN) y FEI (registro FEI)
    exit : consolidar resultados
}

VerifyingRegulatorily --> Linking : verificaciones OK
VerifyingRegulatorily --> Linking : verificaciones fallan - fallback graceful

state Linking {
    entry : crear identificador
    do : crear registro en BD, entrada en historial e incrementar version
    exit : retornar resultado
}

Linking --> EmittingEvents : identificador vinculado
Linking --> Failed : vinculacion falla (500)

state Verifying {
    entry : contactar organismo
    do : validar con API externa, actualizar estado y programar re-verificacion
    exit : retornar resultado
}

Verifying --> EmittingEvents : verificacion exitosa
Verifying --> VerificacionFallida : verificacion falla - marcar fallido

state VerificacionFallida {
    entry : marcar estado fallido
    do : loguear error en KIZUSHI, notificar a coordinador y programar reintento
    exit : retornar resultado
}

VerificacionFallida --> Verifying : reintento exitoso
VerificacionFallida --> Failed : reintento falla

state Updating {
    entry : validar permisos
    do : validar campos y justificacion, crear nueva version y preservar anterior
    exit : retornar resultado
}

Updating --> EmittingEvents : actualizacion exitosa
Updating --> Failed : actualizacion falla (400)

state Unlinking {
    entry : validar seguridad
    do : validar no es unico ID verificado, justificacion (min 50 chars), soft delete e historial
    exit : retornar resultado
}

Unlinking --> EmittingEvents : desvinculacion exitosa
Unlinking --> Failed : desvinculacion insegura (422)
Unlinking --> Failed : justificacion insuficiente (400)

state ReVerifying {
    entry : validar estado actual
    do : contactar organismo externo, actualizar fecha y programar proxima re-verificacion
    exit : retornar resultado
}

ReVerifying --> EmittingEvents : re-verificacion exitosa
ReVerifying --> ReVerificacionFallida : re-verificacion falla - marcar fallido

state ReVerificacionFallida {
    entry : marcar estado fallido
    do : loguear error en KIZUSHI, notificar a coordinador y programar reintento automatico
    exit : retornar resultado
}

ReVerificacionFallida --> ReVerifying : reintento exitoso
ReVerificacionFallida --> Failed : reintento falla

state QueryingHistory {
    entry : cargar filtros
    do : ejecutar query aplicando filtros (tipo, fecha, actor)
    exit : retornar resultado
}

QueryingHistory --> Completed : consulta exitosa - retornar historial
QueryingHistory --> Failed : consulta falla

state EmittingEvents {
    entry : crear CloudEvents
    do : publicar eventos de ciclo de vida del identificador
    exit : confirmar publicacion
}

EmittingEvents --> Sealing : eventos emitidos
EmittingEvents --> EventPending : Kafka falla - buffer + retry

state Sealing {
    entry : calcular hash SHA-512
    do : firmar (Ed25519 + ML-DSA-65), timestamp RFC 3161, LTV y WORM
    exit : retornar referencia
}

Sealing --> Notifying : sellado OK
Sealing --> EventPending : KIZUSHI falla - buffer + retry

state Notifying {
    entry : preparar notificaciones
    do : notificar propietario, coordinador, organismo externo y actualizar OMOTE
    exit : confirmar notificaciones
}

Notifying --> Completed : notificaciones enviadas (201/200)
Notifying --> Completed : notificaciones fallan - continuar (best effort)

state Completed {
    entry : retornar HTTP 201/200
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

EventPending --> Completed : retry exitoso (202)
EventPending --> DLQ : 3 retries fallan - enviar a DLQ

state DLQ {
    entry : enviar a Dead Letter Queue
    do : alertar a SRE
    exit : esperar intervencion manual
}

DLQ --> [*] : requiere intervencion

note right of VerifyingRegulatorily
  **Regiones Ortogonales:**
  - SENASA (si microchip)
  - Stud Book (si UELN)
  - FEI (si registro FEI)
  Ejecucion en paralelo
end note

note right of Unlinking
  **Desvinculacion Segura:**
  - Validacion de unico ID verificado
  - Justificacion obligatoria (min 50 chars)
  - Soft delete (no hard delete)
  - Audit trail completo
end note

note right of ReVerifying
  **Re-verificacion:**
  - Automatica cada 12 meses
  - On-demand por usuario
  - Fallback graceful si organismo falla
end note

@enduml

```

### 5.2. Resumen de la Máquina de Estados del Proceso

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 18 |
| **Estados simples** | 12 |
| **Estados compuestos** | 6 (ValidatingEquino, ValidatingFormat, VerifyingRegulatorily, Linking, Unlinking, ReVerifying) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 40+ |
| **Transiciones con guardas** | 22 |
| **Transiciones con efectos** | 40+ |
| **Entry actions** | 18 |
| **Exit actions** | 18 |
| **Do activities** | 30+ |
| **Regiones ortogonales** | 4 |
| **Duración total estimada (p50)** | < 1500ms |
| **Duración total estimada (p95)** | < 2500ms |

---

## 6. Máquina de Estados del Identificador (Vista Global)

### 6.1. Diagrama de Estados del Identificador

```plantuml
@startuml UC04_Identifier_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del Identificador — Vista Global (疾風)

[*] --> Pendiente : "UC04: Vincular Identificador\n(creación inicial)"

Pendiente --> Verificado : "UC04: Verificar con Organismo\n(SENASA/StudBook/FEI)"
Pendiente --> VerificacionFallida : "UC04: Verificación falla\n(organismo no disponible)"

Verificado --> PendienteReVerificacion : "UC04: Job Scheduler\n(cada 12 meses)"
Verificado --> Desvinculado : "UC04: Desvincular\n(con justificación)"

VerificacionFallida --> Pendiente : "UC04: Reintento\n(verificación manual)"
VerificacionFallida --> Desvinculado : "UC04: Desvincular\n(si no se puede verificar)"

PendienteReVerificacion --> Verificado : "UC04: Re-verificación exitosa\n(organismo disponible)"
PendienteReVerificacion --> ReVerificacionFallida : "UC04: Re-verificación falla\n(organismo no disponible)"

ReVerificacionFallida --> PendienteReVerificacion : "UC04: Reintento automático\n(programado)"
ReVerificacionFallida --> Desvinculado : "UC04: Desvincular\n(si no se puede re-verificar)"

Desvinculado --> [*] : "Estado final\n(soft delete)"

note right of Pendiente
  **Estado Inicial:**
  - Identificador vinculado
  - Verificación pendiente
  - Flag: pending_verification
  - Si organismo falla en vinculación
end note

note right of Verificado
  **Estado Operativo:**
  - Identificador verificado
  - Próxima re-verificación programada
  - Puede ser desvinculado
  - Puede ser actualizado
end note

note right of PendienteReVerificacion
  **Estado Transicional:**
  - Requiere re-verificación
  - Job scheduler ejecuta cada 12 meses
  - Puede volver a Verificado
  - Puede ir a ReVerificacionFallida
end note

note right of VerificacionFallida
  **Estado de Error:**
  - Verificación falló
  - Requiere reintento manual
  - Notificación a coordinador
  - Puede desvincularse si no se resuelve
end note

note right of ReVerificacionFallida
  **Estado de Error:**
  - Re-verificación falló
  - Reintento automático programado
  - Notificación a coordinador
  - Puede desvincularse si no se resuelve
end note

note right of Desvinculado
  **Estado Final:**
  - Soft delete aplicado
  - Audit trail preservado
  - Justificación registrada
  - No se puede revertir
end note

@enduml
```

### 6.2. Descripción de Estados del Identificador

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Pendiente** | Identificador vinculado pero no verificado | Vinculación inicial, Fallback regulatorio | Verificado, VerificacionFallida | Horas a días |
| **Verificado** | Identificador verificado por organismo | Verificación exitosa, Re-verificación exitosa | PendienteReVerificacion, Desvinculado | 12 meses |
| **VerificacionFallida** | Verificación falló | Verificación con organismo caído | Pendiente (reintento), Desvinculado | Días a semanas |
| **PendienteReVerificacion** | Requiere re-verificación | 12 meses transcurridos, On-demand | Verificado, ReVerificacionFallida | Horas a días |
| **ReVerificacionFallida** | Re-verificación falló | Re-verificación con organismo caído | PendienteReVerificacion (reintento), Desvinculado | Días a semanas |
| **Desvinculado** | Identificador desvinculado (soft delete) | Desvinculación segura | — (estado final) | Permanente |

### 6.3. Transiciones del Identificador

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Pendiente` | Vincular identificador | Formato válido + sin duplicados | Crear registro + historial |
| `Pendiente → Verificado` | Verificar con organismo | Organismo responde OK | Actualizar estado + fecha verificación |
| `Pendiente → VerificacionFallida` | Verificación falla | Organismo no responde | Marcar fallido + notificar coordinador |
| `Verificado → PendienteReVerificacion` | 12 meses transcurridos | Job scheduler | Programar re-verificación |
| `Verificado → Desvinculado` | Desvincular | No es único ID verificado + justificación | Soft delete + historial |
| `VerificacionFallida → Pendiente` | Reintento exitoso | Organismo responde OK | Actualizar estado |
| `VerificacionFallida → Desvinculado` | Desvincular | No se puede verificar | Soft delete + historial |
| `PendienteReVerificacion → Verificado` | Re-verificación exitosa | Organismo responde OK | Actualizar fecha verificación |
| `PendienteReVerificacion → ReVerificacionFallida` | Re-verificación falla | Organismo no responde | Marcar fallido + notificar |
| `ReVerificacionFallida → PendienteReVerificacion` | Reintento automático | Job scheduler | Reprogramar re-verificación |
| `ReVerificacionFallida → Desvinculado` | Desvincular | No se puede re-verificar | Soft delete + historial |
| `Desvinculado → [*]` | — | — | Estado final |

### 6.4. Invariantes de la Máquina del Identificador

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-ID-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `EstadoVerificacion.esTransicionValida()` |
| **INV-ID-002** | Desvinculado es final | No hay transiciones salientes de Desvinculado | `estadoVerificacion != Desvinculado → tiene transiciones` |
| **INV-ID-003** | Historial completo | Todas las transiciones quedan registradas | `historialIdentificadores.length >= 1` |
| **INV-ID-004** | Re-verificación programada | Identificadores verificados tienen próxima re-verificación | `estadoVerificacion == Verificado → fechaProximaReVerificacion != null` |
| **INV-ID-005** | Soft delete preservado | Identificadores desvinculados se preservan | `estadoVerificacion == Desvinculado → deletedAt != null` |
| **INV-ID-006** | Justificación obligatoria | Desvinculación requiere justificación | `estadoVerificacion == Desvinculado → justificacion != null` |

---

## 7. Descripción Detallada de Estados

### 7.1. Estados del Proceso de Gestión

#### 7.1.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir el request de gestión de identificador |
| **Entry Action** | `inicializar contexto de gestión` |
| **Do Activity** | `esperar input del actor` |
| **Exit Action** | `validar permisos del actor` |
| **SLA** | — |
| **Timeout** | 30 minutos (session timeout) |
| **RFs Relacionados** | RF-029, RF-030 |
| **RNFs Relacionados** | RNF-029, RNF-030 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-001 | `request recibido` | `[token válido]` | `/ validar permisos` | ValidatingEquino |
| T-002 | `session timeout` | — | `/ limpiar contexto` | Failed |

---

#### 7.1.2. Estado: ValidatingEquino (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-002` |
| **Nombre** | ValidatingEquino |
| **Tipo** | Estado compuesto |
| **Descripción** | Validación de existencia, estado vital y Legal Hold del equino |
| **Entry Action** | `buscar equino en BD` |
| **Do Activity** | `validar existencia` |
| **Do Activity** | `validar estado vital Activo` |
| **Do Activity** | `validar Legal Hold resuelto` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-003, RF-004, RF-005, RF-009 |
| **RNFs Relacionados** | RNF-031, RNF-034 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `BuscandoEquino` | Buscar equino por ID | → `ValidandoExistencia` |
| `ValidandoExistencia` | Verificar que existe | → `ValidandoEstado` o `Failed` |
| `ValidandoEstado` | Verificar estado vital Activo | → `ValidandoLegalHold` o `Failed` |
| `ValidandoLegalHold` | Verificar Legal Hold resuelto | → `SelectingOperation` o `Failed` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-003 | `equino válido` | `[existente AND estado == Activo AND !legalHoldActivo]` | `/ seleccionar operación` | SelectingOperation |
| T-004 | `equino no existe` | `[!existente]` | `/ retornar 404` | Failed |
| T-005 | `estado no es Activo` | `[estado != Activo]` | `/ retornar 409` | Failed |
| T-006 | `Legal Hold activo` | `[legalHoldActivo]` | `/ retornar 403` | Failed |

---

#### 7.1.3. Estado: SelectingOperation

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-003` |
| **Nombre** | SelectingOperation |
| **Tipo** | Estado simple |
| **Descripción** | Selección del tipo de operación CRUD a realizar |
| **Entry Action** | `cargar tipos de operación` |
| **Do Activity** | `mostrar opciones CRUD` |
| **Exit Action** | `seleccionar operación` |
| **SLA** | < 100ms (UX) |
| **Timeout** | 5 minutos (UX) |
| **RFs Relacionados** | RF-001, RF-016, RF-020, RF-025, RF-031 |
| **RNFs Relacionados** | RNF-042, RNF-043 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-007 | `operación = Vincular` | `[tipo == Vincular]` | `/ validar formato` | ValidatingFormat |
| T-008 | `operación = Verificar` | `[tipo == Verificar]` | `/ verificar con organismo` | Verifying |
| T-009 | `operación = Actualizar` | `[tipo == Actualizar]` | `/ validar permisos` | Updating |
| T-010 | `operación = Desvincular` | `[tipo == Desvincular]` | `/ validar seguridad` | Unlinking |
| T-011 | `operación = Re-verificar` | `[tipo == ReVerificar]` | `/ validar estado` | ReVerifying |
| T-012 | `operación = Consultar historial` | `[tipo == ConsultarHistorial]` | `/ ejecutar query` | QueryingHistory |

---

#### 7.1.4. Estado: ValidatingFormat (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-004` |
| **Nombre** | ValidatingFormat |
| **Tipo** | Estado compuesto |
| **Descripción** | Validación del formato del identificador según su tipo |
| **Entry Action** | `cargar validador por tipo` |
| **Do Activity** | `validar formato según tipo` |
| **Do Activity** | `validar checksum Luhn (si microchip)` |
| **Do Activity** | `validar estructura (si UELN)` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 10ms |
| **Timeout** | 100ms |
| **RFs Relacionados** | RF-009 a RF-015 |
| **RNFs Relacionados** | RNF-031 |
| **Regulatory** | ISO 11784/11785, UELN Standard, SENASA Res. 211/2019 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ValidandoMicrochip` | Validar formato ISO 11784/11785 | → `VerifyingUniqueness` o `Failed` |
| `ValidandoUELN` | Validar formato UELN | → `VerifyingUniqueness` o `Failed` |
| `ValidandoRegistroSENASA` | Validar formato SEN-YYYY-NNNNN | → `VerifyingUniqueness` o `Failed` |
| `ValidandoRegistroFEI` | Validar formato FEI-XXX-NNNNN | → `VerifyingUniqueness` o `Failed` |
| `ValidandoRegistroStudBook` | Validar formato específico | → `VerifyingUniqueness` o `Failed` |
| `ValidandoNombreRegistrado` | Validar 1-100 chars | → `VerifyingUniqueness` o `Failed` |
| `ValidandoTattoo` | Validar formato alfanumérico | → `VerifyingUniqueness` o `Failed` |
| `ValidandoOtro` | Validar formato personalizado | → `VerifyingUniqueness` o `Failed` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `formato válido` | `[tipo.validar(valor)]` | `/ verificar unicidad` | VerifyingUniqueness |
| T-014 | `formato inválido` | `[!tipo.validar(valor)]` | `/ retornar 400` | Failed |

---

#### 7.1.5. Estado: VerifyingUniqueness

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-005` |
| **Nombre** | VerifyingUniqueness |
| **Tipo** | Estado simple |
| **Descripción** | Verificación de unicidad global del identificador + integración con UMA-05 |
| **Entry Action** | `consultar BD` |
| **Do Activity** | `verificar unicidad global` |
| **Do Activity** | `integrar con UMA-05` |
| **Do Activity** | `detectar duplicados fuzzy` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-004, RF-071 a RF-073 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-015 | `sin duplicados` | `[microchip único AND UELN único AND !UMA05.duplicadoExacto]` | `/ verificar regulatoriamente` | VerifyingRegulatorily |
| T-016 | `duplicado exacto` | `[duplicadoExacto]` | `/ retornar 409` | Failed |
| T-017 | `duplicado probable` | `[UMA05.duplicadoProbable AND score 0.80-0.95]` | `/ flaggear para revisión` | FlaggedForReview |

---

#### 7.1.6. Estado: FlaggedForReview

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-006` |
| **Nombre** | FlaggedForReview |
| **Tipo** | Estado simple |
| **Descripción** | Identificador flaggeado para revisión manual por duplicado probable |
| **Entry Action** | `flaggear identificador` |
| **Do Activity** | `notificar a revisor` |
| **Do Activity** | `programar revisión manual` |
| **Exit Action** | `continuar con vinculación pendiente` |
| **SLA** | < 100ms |
| **Timeout** | 24 horas (revisión manual) |
| **RFs Relacionados** | RF-072 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-018 | `revisión manual OK` | `[revisor.aproba]` | `/ continuar` | VerifyingRegulatorily |
| T-019 | `revisión manual rechaza` | `[revisor.rechaza]` | `/ retornar 409` | Failed |
| T-020 | `timeout revisión` | `[tiempo > 24h]` | `/ retornar 408` | Failed |

---

#### 7.1.7. Estado: VerifyingRegulatorily (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-007` |
| **Nombre** | VerifyingRegulatorily |
| **Tipo** | Estado compuesto |
| **Descripción** | Validación regulatoria con SENASA, Stud Book y FEI en paralelo |
| **Entry Action** | `preparar requests` |
| **Do Activity** | `verificar con SENASA (si microchip)` |
| **Do Activity** | `verificar con Stud Book (si UELN)` |
| **Do Activity** | `verificar con FEI (si registro FEI)` |
| **Exit Action** | `consolidar resultados` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-005, RF-016 a RF-019 |
| **RNFs Relacionados** | RNF-017, RNF-018 |
| **Regulatory** | SENASA Res. 211/2019, UELN Standard, FEI Regulations |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **SENASA Validation** | Validación de microchip | < 2000ms | 5000ms |
| **Stud Book Validation** | Validación de UELN | < 2000ms | 5000ms |
| **FEI Validation** | Validación de registro FEI | < 2000ms | 5000ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-021 | `verificaciones OK` | `[SENASA OK OR flag] AND [StudBook OK OR flag] AND [FEI OK OR flag]` | `/ vincular identificador` | Linking |
| T-022 | `todas las verificaciones fallan` | `[SENASA falla AND StudBook falla AND FEI falla]` | `/ fallback graceful` | Linking |

---

#### 7.1.8. Estado: Linking (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-008` |
| **Nombre** | Linking |
| **Tipo** | Estado compuesto |
| **Descripción** | Vinculación del identificador al equino con creación de historial |
| **Entry Action** | `crear identificador` |
| **Do Activity** | `crear registro en BD` |
| **Do Activity** | `crear entrada en historial` |
| **Do Activity** | `incrementar version` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001, RF-031, RF-004 |
| **RNFs Relacionados** | RNF-032, RNF-040 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `CreandoIdentificador` | Crear registro en BD | → `CreandoHistorial` |
| `CreandoHistorial` | Crear entrada en historial | → `IncrementandoVersion` |
| `IncrementandoVersion` | Incrementar version del equino | → `EmittingEvents` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-023 | `vinculación exitosa` | `[BD commit OK]` | `/ emitir eventos` | EmittingEvents |
| T-024 | `vinculación falla` | `[BD error]` | `/ retornar 500` | Failed |

---

#### 7.1.9. Estado: Verifying

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-009` |
| **Nombre** | Verifying |
| **Tipo** | Estado simple |
| **Descripción** | Verificación de identificador existente con organismo externo |
| **Entry Action** | `contactar organismo` |
| **Do Activity** | `validar con API externa` |
| **Do Activity** | `actualizar estado verificación` |
| **Do Activity** | `programar próxima re-verificación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-005, RF-016 |
| **RNFs Relacionados** | RNF-017, RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-025 | `verificación exitosa` | `[organismo OK]` | `/ emitir eventos` | EmittingEvents |
| T-026 | `verificación falla` | `[organismo error]` | `/ marcar fallido` | VerificacionFallida |

---

#### 7.1.10. Estado: VerificacionFallida

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-010` |
| **Nombre** | VerificacionFallida |
| **Tipo** | Estado simple |
| **Descripción** | Verificación falló, requiere reintento manual |
| **Entry Action** | `marcar estado fallido` |
| **Do Activity** | `loguear error en KIZUSHI` |
| **Do Activity** | `notificar a coordinador` |
| **Do Activity** | `programar reintento` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 7 días (reintento manual) |
| **RFs Relacionados** | RF-018, RF-030 |
| **RNFs Relacionados** | RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-027 | `reintento exitoso` | `[organismo OK]` | `/ continuar` | Verifying |
| T-028 | `reintento falla` | `[organismo error]` | `/ retornar error` | Failed |
| T-029 | `timeout reintento` | `[tiempo > 7 días]` | `/ desvincular` | Unlinking |

---

#### 7.1.11. Estado: Updating

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-011` |
| **Nombre** | Updating |
| **Tipo** | Estado simple |
| **Descripción** | Actualización de datos permitidos del identificador con versionado |
| **Entry Action** | `validar permisos` |
| **Do Activity** | `validar campos permitidos` |
| **Do Activity** | `solicitar justificación` |
| **Do Activity** | `crear nueva versión` |
| **Do Activity** | `preservar versión anterior en historial` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-020 a RF-024 |
| **RNFs Relacionados** | RNF-032, RNF-040 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-030 | `actualización exitosa` | `[campos permitidos AND justificación OK]` | `/ emitir eventos` | EmittingEvents |
| T-031 | `campos no permitidos` | `[campos in whitelist]` | `/ retornar 400` | Failed |
| T-032 | `justificación insuficiente` | `[justificación.length < 50]` | `/ retornar 400` | Failed |

---

#### 7.1.12. Estado: Unlinking (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-012` |
| **Nombre** | Unlinking |
| **Tipo** | Estado compuesto |
| **Descripción** | Desvinculación segura de identificador con validaciones estrictas |
| **Entry Action** | `validar seguridad` |
| **Do Activity** | `validar no es único ID verificado` |
| **Do Activity** | `solicitar justificación (mín 50 chars)` |
| **Do Activity** | `validar justificación` |
| **Do Activity** | `soft delete (no hard delete)` |
| **Do Activity** | `crear entrada en historial` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 200ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-025 a RF-030 |
| **RNFs Relacionados** | RNF-032, RNF-040, RNF-041 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ValidandoSeguridad` | Validar no es único ID verificado | → `SolicitandoJustificacion` o `Failed` |
| `SolicitandoJustificacion` | Solicitar justificación (mín 50 chars) | → `ValidandoJustificacion` |
| `ValidandoJustificacion` | Validar justificación | → `EjecutandoSoftDelete` o `Failed` |
| `EjecutandoSoftDelete` | Soft delete + historial | → `EmittingEvents` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-033 | `desvinculación exitosa` | `[!únicoVerificado AND justificación >= 50]` | `/ emitir eventos` | EmittingEvents |
| T-034 | `desvinculación insegura` | `[únicoVerificado]` | `/ retornar 422` | Failed |
| T-035 | `justificación insuficiente` | `[justificación.length < 50]` | `/ retornar 400` | Failed |

---

#### 7.1.13. Estado: ReVerifying

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-013` |
| **Nombre** | ReVerifying |
| **Tipo** | Estado simple |
| **Descripción** | Re-verificación de identificador (automática cada 12 meses o on-demand) |
| **Entry Action** | `validar estado actual` |
| **Do Activity** | `contactar organismo externo` |
| **Do Activity** | `actualizar fecha verificación` |
| **Do Activity** | `programar próxima re-verificación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-016 a RF-019 |
| **RNFs Relacionados** | RNF-017, RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-036 | `re-verificación exitosa` | `[organismo OK]` | `/ emitir eventos` | EmittingEvents |
| T-037 | `re-verificación falla` | `[organismo error]` | `/ marcar fallido` | ReVerificacionFallida |

---

#### 7.1.14. Estado: ReVerificacionFallida

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-014` |
| **Nombre** | ReVerificacionFallida |
| **Tipo** | Estado simple |
| **Descripción** | Re-verificación falló, requiere reintento automático |
| **Entry Action** | `marcar estado fallido` |
| **Do Activity** | `loguear error en KIZUSHI` |
| **Do Activity** | `notificar a coordinador` |
| **Do Activity** | `programar reintento automático` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 24 horas (reintento automático) |
| **RFs Relacionados** | RF-018, RF-030 |
| **RNFs Relacionados** | RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-038 | `reintento exitoso` | `[organismo OK]` | `/ continuar` | ReVerifying |
| T-039 | `reintento falla` | `[organismo error]` | `/ retornar error` | Failed |
| T-040 | `timeout reintento` | `[tiempo > 24h]` | `/ desvincular` | Unlinking |

---

#### 7.1.15. Estado: QueryingHistory

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-015` |
| **Nombre** | QueryingHistory |
| **Tipo** | Estado simple |
| **Descripción** | Consulta del historial inmutable de cambios del identificador |
| **Entry Action** | `cargar filtros` |
| **Do Activity** | `ejecutar query` |
| **Do Activity** | `aplicar filtros (tipo, fecha, actor)` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-031 a RF-034 |
| **RNFs Relacionados** | RNF-031 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-041 | `consulta exitosa` | `[query OK]` | `/ retornar historial` | Completed |
| T-042 | `consulta falla` | `[query error]` | `/ retornar error` | Failed |

---

#### 7.1.16. Estado: EmittingEvents

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-016` |
| **Nombre** | EmittingEvents |
| **Tipo** | Estado simple |
| **Descripción** | Emisión de eventos de dominio en Kafka |
| **Entry Action** | `crear CloudEvents` |
| **Do Activity** | `publicar IdentificadorVinculado/Verificado/Actualizado/Desvinculado/ReVerificado` |
| **Exit Action** | `confirmar publicación` |
| **SLA** | < 20ms (asíncrono) |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-035 a RF-044 |
| **RNFs Relacionados** | RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-043 | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | Sealing |
| T-044 | `Kafka falla` | `[timeout OR error]` | `/ bufferizar localmente` | EventPending |

---

#### 7.1.17. Estado: Sealing

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-017` |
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
| **RFs Relacionados** | RF-045 a RF-051 |
| **RNFs Relacionados** | RNF-067 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-045 | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | Notifying |
| T-046 | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

#### 7.1.18. Estado: Notifying

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-018` |
| **Nombre** | Notifying |
| **Tipo** | Estado simple |
| **Descripción** | Notificación a stakeholders (propietario, coordinador, organismos, OMOTE) |
| **Entry Action** | `preparar notificaciones` |
| **Do Activity** | `notificar al propietario` |
| **Do Activity** | `notificar al coordinador` |
| **Do Activity** | `notificar a organismo externo (si aplica)` |
| **Do Activity** | `actualizar perfil público en OMOTE` |
| **Exit Action** | `confirmar notificaciones` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-052 a RF-057 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-047 | `notificaciones enviadas` | `[todas confirmadas]` | `/ retornar 201/200` | Completed |
| T-048 | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | Completed |

---

#### 7.1.19. Estado: Completed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-019` |
| **Nombre** | Completed |
| **Tipo** | Estado final exitoso |
| **Descripción** | Gestión de identificador completada exitosamente |
| **Entry Action** | `retornar HTTP 201/200` |
| **Do Activity** | `notificar a actor` |
| **Do Activity** | `incrementar métricas` |
| **Do Activity** | `loguear en KIZUSHI audit trail` |
| **Exit Action** | `limpiar contexto de gestión` |
| **SLA** | — |
| **Timeout** | — |
| **RFs Relacionados** | RF-058 a RF-070 |
| **RNFs Relacionados** | RNF-001 a RNF-003 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-049 | `flujo exitoso` | — | `/ limpiar recursos` | [*] |

---

#### 7.1.20. Estados de Fallo

##### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-020` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Gestión de identificador fallida con error específico |
| **Entry Action** | `loguear error en KIZUSHI` |
| **Do Activity** | `retornar código HTTP apropiado` |
| **Exit Action** | `limpiar contexto` |

##### EventPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-021` |
| **Nombre** | EventPending |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando sellado |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con exponential backoff (3 intentos)` |
| **Exit Action** | `alertar a SRE si falla` |

##### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC04-022` |
| **Nombre** | DLQ |
| **Tipo** | Estado final de fallo crítico |
| **Descripción** | Evento en Dead Letter Queue tras 3 retries fallidos |
| **Entry Action** | `enviar a DLQ` |
| **Do Activity** | `alertar a SRE team (PagerDuty)` |
| **Exit Action** | `esperar intervención manual` |

---

## 8. Descripción Detallada de Transiciones

### 8.1. Tabla Completa de Transiciones

| ID | Nombre | Estado Origen | Estado Destino | Evento Trigger | Guarda | Efecto | RFs | RNFs |
|----|--------|---------------|----------------|----------------|--------|--------|-----|------|
| **T-001** | iniciarGestion | Idle | ValidatingEquino | `request recibido` | `[token válido]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | equinoValido | ValidatingEquino | SelectingOperation | `equino válido` | `[existente AND estado == Activo AND !legalHoldActivo]` | `/ seleccionar operación` | RF-003, RF-004, RF-005, RF-009 | RNF-031, RNF-034 |
| **T-004** | equinoNoExiste | ValidatingEquino | Failed | `equino no existe` | `[!existente]` | `/ retornar 404` | RF-064 | RNF-031 |
| **T-005** | estadoNoActivo | ValidatingEquino | Failed | `estado no es Activo` | `[estado != Activo]` | `/ retornar 409` | RF-064 | RNF-031 |
| **T-006** | legalHoldActivo | ValidatingEquino | Failed | `Legal Hold activo` | `[legalHoldActivo]` | `/ retornar 403` | RF-068 | RNF-034 |
| **T-007** | operacionVincular | SelectingOperation | ValidatingFormat | `operación = Vincular` | `[tipo == Vincular]` | `/ validar formato` | RF-001 | RNF-031 |
| **T-008** | operacionVerificar | SelectingOperation | Verifying | `operación = Verificar` | `[tipo == Verificar]` | `/ verificar con organismo` | RF-005 | RNF-017 |
| **T-009** | operacionActualizar | SelectingOperation | Updating | `operación = Actualizar` | `[tipo == Actualizar]` | `/ validar permisos` | RF-020 | RNF-032 |
| **T-010** | operacionDesvincular | SelectingOperation | Unlinking | `operación = Desvincular` | `[tipo == Desvincular]` | `/ validar seguridad` | RF-025 | RNF-032 |
| **T-011** | operacionReVerificar | SelectingOperation | ReVerifying | `operación = Re-verificar` | `[tipo == ReVerificar]` | `/ validar estado` | RF-016 | RNF-017 |
| **T-012** | operacionConsultar | SelectingOperation | QueryingHistory | `operación = Consultar historial` | `[tipo == ConsultarHistorial]` | `/ ejecutar query` | RF-032 | RNF-031 |
| **T-013** | formatoValido | ValidatingFormat | VerifyingUniqueness | `formato válido` | `[tipo.validar(valor)]` | `/ verificar unicidad` | RF-009 a RF-015 | RNF-031 |
| **T-014** | formatoInvalido | ValidatingFormat | Failed | `formato inválido` | `[!tipo.validar(valor)]` | `/ retornar 400` | RF-063 | RNF-031 |
| **T-015** | sinDuplicados | VerifyingUniqueness | VerifyingRegulatorily | `sin duplicados` | `[!duplicadoExacto AND !UMA05.duplicadoProbable]` | `/ verificar regulatoriamente` | RF-004, RF-071 | RNF-017 |
| **T-016** | duplicadoExacto | VerifyingUniqueness | Failed | `duplicado exacto` | `[duplicadoExacto]` | `/ retornar 409` | RF-065 | RNF-017 |
| **T-017** | duplicadoProbable | VerifyingUniqueness | FlaggedForReview | `duplicado probable` | `[UMA05.duplicadoProbable AND score 0.80-0.95]` | `/ flaggear para revisión` | RF-072 | RNF-017 |
| **T-018** | revisionManualOK | FlaggedForReview | VerifyingRegulatorily | `revisión manual OK` | `[revisor.aproba]` | `/ continuar` | RF-072 | RNF-017 |
| **T-019** | revisionManualRechaza | FlaggedForReview | Failed | `revisión manual rechaza` | `[revisor.rechaza]` | `/ retornar 409` | RF-072 | RNF-017 |
| **T-020** | timeoutRevision | FlaggedForReview | Failed | `timeout revisión` | `[tiempo > 24h]` | `/ retornar 408` | RF-072 | RNF-017 |
| **T-021** | verificacionesOK | VerifyingRegulatorily | Linking | `verificaciones OK` | `[SENASA OK OR flag] AND [StudBook OK OR flag] AND [FEI OK OR flag]` | `/ vincular identificador` | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 |
| **T-022** | verificacionesFALLAN | VerifyingRegulatorily | Linking | `todas las verificaciones fallan` | `[SENASA falla AND StudBook falla AND FEI falla]` | `/ fallback graceful` | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 |
| **T-023** | vinculacionOK | Linking | EmittingEvents | `vinculación exitosa` | `[BD commit OK]` | `/ emitir eventos` | RF-001, RF-031, RF-004 | RNF-032, RNF-040 |
| **T-024** | vinculacionFalla | Linking | Failed | `vinculación falla` | `[BD error]` | `/ retornar 500` | RF-001 | RNF-032 |
| **T-025** | verificacionOK | Verifying | EmittingEvents | `verificación exitosa` | `[organismo OK]` | `/ emitir eventos` | RF-005, RF-016 | RNF-017, RNF-018 |
| **T-026** | verificacionFalla | Verifying | VerificacionFallida | `verificación falla` | `[organismo error]` | `/ marcar fallido` | RF-005, RF-016 | RNF-017, RNF-018 |
| **T-027** | reintentoOK | VerificacionFallida | Verifying | `reintento exitoso` | `[organismo OK]` | `/ continuar` | RF-018 | RNF-018 |
| **T-028** | reintentoFalla | VerificacionFallida | Failed | `reintento falla` | `[organismo error]` | `/ retornar error` | RF-018 | RNF-018 |
| **T-029** | timeoutReintento | VerificacionFallida | Unlinking | `timeout reintento` | `[tiempo > 7 días]` | `/ desvincular` | RF-018 | RNF-018 |
| **T-030** | actualizacionOK | Updating | EmittingEvents | `actualización exitosa` | `[campos permitidos AND justificación OK]` | `/ emitir eventos` | RF-020 a RF-024 | RNF-032, RNF-040 |
| **T-031** | camposNoPermitidos | Updating | Failed | `campos no permitidos` | `[campos in whitelist]` | `/ retornar 400` | RF-021 | RNF-032 |
| **T-032** | justificacionInsuficiente | Updating | Failed | `justificación insuficiente` | `[justificación.length < 50]` | `/ retornar 400` | RF-024 | RNF-041 |
| **T-033** | desvinculacionOK | Unlinking | EmittingEvents | `desvinculación exitosa` | `[!únicoVerificado AND justificación >= 50]` | `/ emitir eventos` | RF-025 a RF-030 | RNF-032, RNF-040, RNF-041 |
| **T-034** | desvinculacionInsegura | Unlinking | Failed | `desvinculación insegura` | `[únicoVerificado]` | `/ retornar 422` | RF-066 | RNF-040 |
| **T-035** | justificacionInsuficiente | Unlinking | Failed | `justificación insuficiente` | `[justificación.length < 50]` | `/ retornar 400` | RF-063 | RNF-041 |
| **T-036** | reverificacionOK | ReVerifying | EmittingEvents | `re-verificación exitosa` | `[organismo OK]` | `/ emitir eventos` | RF-016 a RF-019 | RNF-017, RNF-018 |
| **T-037** | reverificacionFalla | ReVerifying | ReVerificacionFallida | `re-verificación falla` | `[organismo error]` | `/ marcar fallido` | RF-016 a RF-019 | RNF-017, RNF-018 |
| **T-038** | reintentoOK | ReVerificacionFallida | ReVerifying | `reintento exitoso` | `[organismo OK]` | `/ continuar` | RF-018 | RNF-018 |
| **T-039** | reintentoFalla | ReVerificacionFallida | Failed | `reintento falla` | `[organismo error]` | `/ retornar error` | RF-018 | RNF-018 |
| **T-040** | timeoutReintento | ReVerificacionFallida | Unlinking | `timeout reintento` | `[tiempo > 24h]` | `/ desvincular` | RF-018 | RNF-018 |
| **T-041** | consultaOK | QueryingHistory | Completed | `consulta exitosa` | `[query OK]` | `/ retornar historial` | RF-031 a RF-034 | RNF-031 |
| **T-042** | consultaFalla | QueryingHistory | Failed | `consulta falla` | `[query error]` | `/ retornar error` | RF-033 | RNF-031 |
| **T-043** | eventosEmitidos | EmittingEvents | Sealing | `eventos emitidos` | `[ack de Kafka]` | `/ sellar con PQC` | RF-035 a RF-044 | RNF-018 |
| **T-044** | kafkaFalla | EmittingEvents | EventPending | `Kafka falla` | `[timeout OR error]` | `/ bufferizar` | RF-043 | RNF-018 |
| **T-045** | selladoOK | Sealing | Notifying | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | RF-045 a RF-051 | RNF-067 |
| **T-046** | kizushiFalla | Sealing | EventPending | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-050 | RNF-067 |
| **T-047** | notificacionesEnviadas | Notifying | Completed | `notificaciones enviadas` | `[todas confirmadas]` | `/ retornar 201/200` | RF-052 a RF-057 | RNF-019 |
| **T-048** | notificacionesFALLAN | Notifying | Completed | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | RF-052 a RF-057 | RNF-019 |
| **T-049** | flujoExitoso | Completed | [*] | `flujo exitoso` | — | `/ limpiar recursos` | — | — |
| **T-050** | retryExitoso | EventPending | Completed | `retry exitoso` | `[KIZUSHI confirma]` | `/ retornar 202` | RF-044 | RNF-019 |
| **T-051** | retriesAgotados | EventPending | DLQ | `3 retries fallan` | — | `/ alertar SRE` | RF-044 | RNF-019 |

### 8.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-002** | Baja | Bajo | Alta | 🔴 Alta |
| **T-003 a T-006** | Media | Medio | Alta | 🔴 Alta |
| **T-007 a T-012** | Baja | Bajo | Alta | 🟠 Media |
| **T-013 a T-014** | Baja | Bajo | Alta | 🔴 Alta |
| **T-015 a T-017** | Media | Medio | Media | 🔴 Alta |
| **T-018 a T-020** | Media | Medio | Baja | 🟡 Media |
| **T-021 a T-022** | Alta | Alto | Media | 🔴 Alta |
| **T-023 a T-024** | Media | Alto | Media | 🔴 Alta |
| **T-025 a T-029** | Media | Medio | Media | 🟠 Alta |
| **T-030 a T-032** | Media | Medio | Media | 🟠 Alta |
| **T-033 a T-035** | Alta | Alto | Baja | 🔴 Alta |
| **T-036 a T-040** | Media | Medio | Media | 🟠 Alta |
| **T-041 a T-042** | Baja | Bajo | Alta | 🟡 Media |
| **T-043 a T-049** | Media | Medio | Alta | 🟠 Alta |
| **T-050 a T-051** | Media | Medio | Baja | 🟡 Media |

---

## 9. Estados Compuestos y Sub-Máquinas

### 9.1. Estado Compuesto: ValidatingEquino

```plantuml
@startuml UC04_ValidatingEquino_SubMachine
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
    do : validar estado_vital == Activo
    exit : retornar resultado
}

ValidandoEstado --> ValidandoLegalHold : [estado es Activo]
ValidandoEstado --> [*] : [estado no es Activo]

state ValidandoLegalHold {
    entry : consultar HOUSHI
    do : validar Legal Hold resuelto
    exit : retornar resultado
}

ValidandoLegalHold --> [*] : [Legal Hold resuelto]
ValidandoLegalHold --> [*] : [Legal Hold activo]

@enduml

```

### 9.2. Estado Compuesto: ValidatingFormat

```plantuml
@startuml UC04_ValidatingFormat_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: ValidatingFormat

[*] --> SeleccionandoValidador

state SeleccionandoValidador {
    entry : cargar validador por tipo
    do : seleccionar estrategia
    exit : retornar validador
}

SeleccionandoValidador --> ValidandoMicrochip : [tipo == Microchip]
SeleccionandoValidador --> ValidandoUELN : [tipo == UELN]
SeleccionandoValidador --> ValidandoRegistroSENASA : [tipo == RegistroSENASA]
SeleccionandoValidador --> ValidandoRegistroFEI : [tipo == RegistroFEI]
SeleccionandoValidador --> ValidandoRegistroStudBook : [tipo == RegistroStudBook]
SeleccionandoValidador --> ValidandoNombreRegistrado : [tipo == NombreRegistrado]
SeleccionandoValidador --> ValidandoTattoo : [tipo == Tattoo]
SeleccionandoValidador --> ValidandoOtro : [tipo == Otro]

state ValidandoMicrochip {
    entry : validar 15 digitos numericos
    do : validar checksum Luhn, codigo pais y codigo fabricante
    exit : retornar resultado
}

state ValidandoUELN {
    entry : validar 15 caracteres alfanumericos
    do : validar estructura Pais 3 + Raza 3 + Numero 9 y codigo pais ISO
    exit : retornar resultado
}

state ValidandoRegistroSENASA {
    entry : validar formato SEN-YYYY-NNNNN
    do : validar ano y numero secuencial
    exit : retornar resultado
}

state ValidandoRegistroFEI {
    entry : validar formato FEI-XXX-NNNNN
    do : validar codigo pais y numero secuencial
    exit : retornar resultado
}

state ValidandoRegistroStudBook {
    entry : validar formato especifico del Stud Book
    do : validar contra catalogo
    exit : retornar resultado
}

state ValidandoNombreRegistrado {
    entry : validar 1-100 caracteres alfanumericos
    do : validar caracteres permitidos
    exit : retornar resultado
}

state ValidandoTattoo {
    entry : validar formato alfanumerico
    do : validar contra catalogo
    exit : retornar resultado
}

state ValidandoOtro {
    entry : validar formato personalizado
    do : validar contra reglas custom
    exit : retornar resultado
}

ValidandoMicrochip --> [*] : [valido]
ValidandoUELN --> [*] : [valido]
ValidandoRegistroSENASA --> [*] : [valido]
ValidandoRegistroFEI --> [*] : [valido]
ValidandoRegistroStudBook --> [*] : [valido]
ValidandoNombreRegistrado --> [*] : [valido]
ValidandoTattoo --> [*] : [valido]
ValidandoOtro --> [*] : [valido]

@enduml

```

### 9.3. Estado Compuesto: VerifyingRegulatorily

```plantuml
@startuml UC04_VerifyingRegulatorily_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: VerifyingRegulatorily

[*] --> fork

state "Verificacion SENASA" as SENASA {
    [*] --> VerificandoMicrochip
    VerificandoMicrochip --> MicrochipValido : [valido]
    VerificandoMicrochip --> MicrochipInvalido : [invalido]
    VerificandoMicrochip --> SENASATimeout : [timeout]
    MicrochipValido --> [*]
    MicrochipInvalido --> [*]
    SENASATimeout --> [*]
}

state "Verificacion Stud Book" as StudBook {
    [*] --> VerificandoUELN
    VerificandoUELN --> UELNValido : [valido]
    VerificandoUELN --> UELNInvalido : [invalido]
    VerificandoUELN --> StudBookTimeout : [timeout]
    UELNValido --> [*]
    UELNInvalido --> [*]
    StudBookTimeout --> [*]
}

state "Verificacion FEI" as FEI {
    [*] --> VerificandoRegistroFEI
    VerificandoRegistroFEI --> FEIValido : [valido]
    VerificandoRegistroFEI --> FEIInvalido : [invalido]
    VerificandoRegistroFEI --> FEITimeout : [timeout]
    FEIValido --> [*]
    FEIInvalido --> [*]
    FEITimeout --> [*]
}

fork --> SENASA
fork --> StudBook
fork --> FEI

SENASA --> join
StudBook --> join
FEI --> join

join --> ConsolidandoResultados

state ConsolidandoResultados {
    entry : consolidar resultados
    do : aplicar logica de fallback y determinar estado final
    exit : retornar resultado
}

ConsolidandoResultados --> [*] : [resultado consolidado]

@enduml

```

### 9.4. Estado Compuesto: Linking

```plantuml
@startuml UC04_Linking_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: Linking

[*] --> CreandoIdentificador

state CreandoIdentificador {
    entry : crear registro en BD
    do : insertar en uma.identificadores y aplicar constraints
    exit : retornar resultado
}

CreandoIdentificador --> CreandoHistorial : [registro creado]
CreandoIdentificador --> [*] : [error]

state CreandoHistorial {
    entry : crear entrada en historial
    do : insertar en uma.historial_identificadores y aplicar trigger append-only
    exit : retornar resultado
}

CreandoHistorial --> IncrementandoVersion : [historial creado]
CreandoHistorial --> [*] : [error]

state IncrementandoVersion {
    entry : incrementar version del equino
    do : optimistic locking check y UPDATE equinos SET version = version + 1
    exit : retornar resultado
}

IncrementandoVersion --> CommitTransaccion : [version incrementada]
IncrementandoVersion --> [*] : [error]

state CommitTransaccion {
    entry : commit transaccion ACID
    do : validar integridad
    exit : retornar resultado
}

CommitTransaccion --> [*] : [commit OK]
CommitTransaccion --> [*] : [rollback]

@enduml

```

### 9.5. Estado Compuesto: Unlinking

```plantuml
@startuml UC04_Unlinking_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: Unlinking

[*] --> ValidandoSeguridad

state ValidandoSeguridad {
    entry : validar no es unico ID verificado
    do : contar identificadores verificados y validar count > 1
    exit : retornar resultado
}

ValidandoSeguridad --> SolicitandoJustificacion : [no es unico]
ValidandoSeguridad --> [*] : [es unico]

state SolicitandoJustificacion {
    entry : solicitar justificacion
    do : mostrar formulario y validar min 50 caracteres
    exit : retornar justificacion
}

SolicitandoJustificacion --> ValidandoJustificacion : [justificacion recibida]
SolicitandoJustificacion --> [*] : [justificacion insuficiente]

state ValidandoJustificacion {
    entry : validar justificacion
    do : validar longitud >= 50 y validar contenido
    exit : retornar resultado
}

ValidandoJustificacion --> EjecutandoSoftDelete : [justificacion valida]
ValidandoJustificacion --> [*] : [justificacion invalida]

state EjecutandoSoftDelete {
    entry : soft delete
    do : UPDATE identificadores SET deleted_at = NOW(), activo = false
    do : crear entrada en historial y preservar justificacion
    exit : retornar resultado
}

EjecutandoSoftDelete --> CommitTransaccion : [soft delete OK]
EjecutandoSoftDelete --> [*] : [error]

state CommitTransaccion {
    entry : commit transaccion ACID
    do : validar integridad
    exit : retornar resultado
}

CommitTransaccion --> [*] : [commit OK]
CommitTransaccion --> [*] : [rollback]

@enduml

```

### 9.6. Estado Compuesto: ReVerifying

```plantuml
@startuml UC04_ReVerifying_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: ReVerifying

[*] --> ValidandoEstadoActual

state ValidandoEstadoActual {
    entry : validar estado actual
    do : verificar estado == Verificado OR PendienteReVerificacion
    exit : retornar resultado
}

ValidandoEstadoActual --> ContactandoOrganismo : [estado valido]
ValidandoEstadoActual --> [*] : [estado invalido]

state ContactandoOrganismo {
    entry : contactar organismo externo
    do : ejecutar API call y aplicar timeout 2000ms
    exit : retornar resultado
}

ContactandoOrganismo --> ActualizandoFechaVerificacion : [organismo OK]
ContactandoOrganismo --> MarcandoFallido : [organismo error]

state ActualizandoFechaVerificacion {
    entry : actualizar fecha verificacion
    do : UPDATE identificadores SET fecha_verificacion = NOW()
    do : programar proxima re-verificacion (+12 meses)
    exit : retornar resultado
}

ActualizandoFechaVerificacion --> ProgramandoProximaReVerificacion : [fecha actualizada]
ProgramandoProximaReVerificacion --> [*] : [proxima re-verificacion programada]

state MarcandoFallido {
    entry : marcar estado fallido
    do : UPDATE identificadores SET estado_verificacion = ReVerificacionFallida
    do : notificar a coordinador y programar reintento automatico
    exit : retornar resultado
}

MarcandoFallido --> [*] : [estado actualizado]

@enduml

```

---

## 10. Regiones Ortogonales (Concurrencia)

### 10.1. Concurrencia en VerifyingRegulatorily

El estado `VerifyingRegulatorily` tiene **3 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **SENASA Validation** | Validación de microchip | < 2000ms | 5000ms |
| **Stud Book Validation** | Validación de UELN | < 2000ms | 5000ms |
| **FEI Validation** | Validación de registro FEI | < 2000ms | 5000ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Todas OK** | Continuar a `Linking` sin flags |
| **SENASA falla, Stud Book OK** | Continuar con flag `pending_senasa_verification` |
| **SENASA OK, Stud Book falla** | Continuar con flag `pending_studbook_verification` |
| **SENASA OK, FEI falla** | Continuar con flag `pending_fei_verification` |
| **Todas fallan** | Continuar con todos los flags |

---

### 10.2. Concurrencia en Linking

El estado `Linking` tiene **3 actividades secuenciales** (no paralelas por dependencia):

| Actividad | Duración | Dependencia |
|-----------|----------|-------------|
| **Crear identificador en BD** | < 20ms | Ninguna |
| **Crear entrada en historial** | < 20ms | Identificador creado |
| **Incrementar version** | < 10ms | Historial creado |

**Sincronización:** Todas las actividades deben completar antes de salir del estado.

---

### 10.3. Concurrencia en Unlinking

El estado `Unlinking` tiene **4 actividades secuenciales** (no paralelas por dependencia):

| Actividad | Duración | Dependencia |
|-----------|----------|-------------|
| **Validar seguridad** | < 10ms | Ninguna |
| **Solicitar justificación** | < 100ms (UX) | Validación OK |
| **Validar justificación** | < 10ms | Justificación recibida |
| **Ejecutar soft delete** | < 20ms | Justificación válida |

**Sincronización:** Todas las actividades deben completar antes de salir del estado.

---

### 10.4. Concurrencia en EmittingEvents

El estado `EmittingEvents` tiene **hasta 5 eventos** que se publican en paralelo:

| Evento | Topic | Duración |
|--------|-------|----------|
| **IdentificadorVinculado** | `uma.identificadores.vinculados` | < 20ms |
| **IdentificadorVerificado** | `uma.identificadores.verificados` | < 20ms |
| **IdentificadorActualizado** | `uma.identificadores.actualizados` | < 20ms |
| **IdentificadorDesvinculado** | `uma.identificadores.desvinculados` | < 20ms |
| **IdentificadorReVerificado** | `uma.identificadores.reverificados` | < 20ms |

**Sincronización:** Todos los eventos deben publicarse antes de salir del estado.

---

### 10.5. Concurrencia en Notifying

El estado `Notifying` tiene **5 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificación a Propietario** | NOTIFY interno | < 500ms | 2000ms |
| **Notificación a Coordinador** | NOTIFY interno | < 500ms | 2000ms |
| **Notificación a SENASA** | API externa (si microchip) | < 2000ms | 5000ms |
| **Notificación a Stud Book** | API externa (si UELN) | < 2000ms | 5000ms |
| **Notificación a FEI** | API externa (si registro FEI) | < 2000ms | 5000ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado compuesto.

---

### 10.6. Concurrencia en Sealing

El estado `Sealing` tiene **4 operaciones secuenciales** (no paralelas por dependencia):

| Operación | Duración | Dependencia |
|-----------|----------|-------------|
| **Calcular hash SHA-512** | < 10ms | Evento |
| **Firmar con Ed25519** | < 5ms | Hash |
| **Firmar con ML-DSA-65** | < 100ms | Hash |
| **Obtener timestamp TSA** | < 50ms | Hash |
| **Crear LTV Archive** | < 100ms | Timestamp + firmas |
| **Almacenar en WORM** | < 200ms | LTV Archive |

**Total secuencial:** ~465ms (p50), ~800ms (p95)

---

## 11. Historias y Checkpoints

### 11.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **VerifyingRegulatorily** | Deep History | Recovery tras fallo de APIs regulatorias |
| **Linking** | Deep History | Recovery tras fallo de BD |
| **Unlinking** | Deep History | Recovery tras fallo de validación |
| **ReVerifying** | Deep History | Recovery tras fallo de re-verificación |
| **Sealing** | Deep History | Recovery tras fallo de KIZUSHI |
| **EventPending** | Shallow History | Recovery tras fallo de retry |

### 11.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `ValidatingEquino` | Equino validado | Re-validar no necesario |
| **CP-02** | After `ValidatingFormat` | Formato validado | Re-validar no necesario |
| **CP-03** | After `VerifyingUniqueness` | Unicidad verificada | Re-verificar no necesario |
| **CP-04** | After `VerifyingRegulatorily` | Verificación regulatoria completada | Re-validar no necesario |
| **CP-05** | After `Linking` | Identificador vinculado | Rollback si falla sellado |
| **CP-06** | After `Verifying` | Identificador verificado | Re-verificar no necesario |
| **CP-07** | After `Updating` | Identificador actualizado | Rollback si falla sellado |
| **CP-08** | After `Unlinking` | Identificador desvinculado | Rollback si falla sellado |
| **CP-09** | After `ReVerifying` | Identificador re-verificado | Re-reverificar no necesario |
| **CP-10** | After `EmittingEvents` | Eventos emitidos | Re-emitir no necesario |
| **CP-11** | After `Sealing` | Eventos sellados | Re-sellar no necesario |
| **CP-12** | After `Notifying` | Notificaciones enviadas | Re-enviar no necesario |

### 11.3. Estrategia de Recovery

```plantuml
@startuml UC04_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar último checkpoint;

if (¿Checkpoint disponible?) then (Sí)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-05, CP-07 o CP-08?) then (Sí)
        :Datos ya persistidos;
        :Verificar si necesita re-sellado;
    else (No)
        :Reanudar desde checkpoint;
    endif
else (No)
    :Reiniciar desde Idle;
    :Actor debe re-iniciar gestión;
endif

:Continuar flujo normal;

stop

@enduml
```

---

## 12. Matriz de Estados vs. Actividades

### 12.1. Mapeo Completo

| Estado UC04 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Iniciar gestión | — |
| **ValidatingEquino** | Validar existencia, estado vital, Legal Hold | < 100ms |
| **SelectingOperation** | Seleccionar tipo de operación CRUD | < 100ms (UX) |
| **ValidatingFormat** | Validar formato según tipo | < 10ms |
| **VerifyingUniqueness** | Verificar unicidad global + UMA-05 | < 500ms |
| **FlaggedForReview** | Flaggea para revisión manual | < 100ms |
| **VerifyingRegulatorily** | Validar con SENASA/Stud Book/FEI | < 2000ms |
| **Linking** | Vincular identificador + historial | < 100ms |
| **Verifying** | Verificar con organismo externo | < 2000ms |
| **VerificacionFallida** | Marcar como fallido + notificar | < 100ms |
| **Updating** | Actualizar datos + versionado | < 100ms |
| **Unlinking** | Desvincular con restricciones | < 200ms |
| **ReVerifying** | Re-verificar con organismo | < 2000ms |
| **ReVerificacionFallida** | Marcar como fallido + notificar | < 100ms |
| **QueryingHistory** | Consultar historial inmutable | < 100ms |
| **EmittingEvents** | Emitir eventos de dominio | < 20ms |
| **Sealing** | Sellar con PQC + LTV | < 500ms |
| **Notifying** | Notificar stakeholders | < 500ms |
| **Completed** | Retornar 201/200 + notificar + métricas | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **EventPending** | Buffer + retry | Variable |
| **DLQ** | Intervención manual | Variable |

### 12.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (Vinculación)** | 1500ms | 2500ms | 3500ms |
| **Con fallback regulatorio** | 1700ms | 2700ms | 3700ms |
| **Con re-verificación** | 2000ms | 3000ms | 4000ms |
| **Con desvinculación** | 1600ms | 2600ms | 3600ms |
| **Con actualización** | 1400ms | 2400ms | 3400ms |
| **Con consulta historial** | 500ms | 1000ms | 1500ms |
| **Con KIZUSHI fallback** | 1700ms | 2700ms | 3700ms |

---

## 13. Matriz de Estados vs. Requisitos

### 13.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-029, RF-030 | 2.7% |
| **ValidatingEquino** | RF-003, RF-004, RF-005, RF-009 | 5.5% |
| **SelectingOperation** | RF-001, RF-016, RF-020, RF-025, RF-031 | 6.8% |
| **ValidatingFormat** | RF-009 a RF-015 | 9.6% |
| **VerifyingUniqueness** | RF-004, RF-071 a RF-073 | 5.5% |
| **FlaggedForReview** | RF-072 | 1.4% |
| **VerifyingRegulatorily** | RF-005, RF-016 a RF-019 | 6.8% |
| **Linking** | RF-001, RF-031, RF-004 | 4.1% |
| **Verifying** | RF-005, RF-016 | 2.7% |
| **VerificacionFallida** | RF-018, RF-030 | 2.7% |
| **Updating** | RF-020 a RF-024 | 6.8% |
| **Unlinking** | RF-025 a RF-030 | 8.2% |
| **ReVerifying** | RF-016 a RF-019 | 5.5% |
| **ReVerificacionFallida** | RF-018, RF-030 | 2.7% |
| **QueryingHistory** | RF-031 a RF-034 | 5.5% |
| **EmittingEvents** | RF-035 a RF-044 | 13.7% |
| **Sealing** | RF-045 a RF-051 | 9.6% |
| **Notifying** | RF-052 a RF-057 | 8.2% |
| **Completed** | RF-058 a RF-070 | 16.4% |
| **Failed** | RF-063 a RF-070, RF-080 a RF-090 | 26.0% |
| **EventPending** | RF-043, RF-044 | 2.7% |
| **DLQ** | RF-044 | 1.4% |
| **TOTAL** | **73 RFs** | **100%** |

### 13.2. Cobertura de Requisitos No Funcionales

| Estado | RNFs Cubiertos | % Cobertura |
|--------|----------------|-------------|
| **ValidatingEquino** | RNF-031, RNF-034 | 2.8% |
| **ValidatingFormat** | RNF-031 | 1.4% |
| **VerifyingUniqueness** | RNF-017 | 1.4% |
| **VerifyingRegulatorily** | RNF-017, RNF-018 | 2.8% |
| **Linking** | RNF-032, RNF-040 | 2.8% |
| **Verifying** | RNF-017, RNF-018 | 2.8% |
| **VerificacionFallida** | RNF-018 | 1.4% |
| **Updating** | RNF-032, RNF-040 | 2.8% |
| **Unlinking** | RNF-032, RNF-040, RNF-041 | 4.2% |
| **ReVerifying** | RNF-017, RNF-018 | 2.8% |
| **ReVerificacionFallida** | RNF-018 | 1.4% |
| **QueryingHistory** | RNF-031 | 1.4% |
| **EmittingEvents** | RNF-018 | 1.4% |
| **Sealing** | RNF-067 | 1.4% |
| **Notifying** | RNF-019 | 1.4% |
| **Completed** | RNF-001 a RNF-003, RNF-057 | 7.0% |
| **Failed** | RNF-016 | 1.4% |
| **EventPending** | RNF-019 | 1.4% |
| **DLQ** | RNF-019 | 1.4% |
| **TOTAL** | **71 RNFs** | **100%** |

### 13.3. Trazabilidad Completa

| Estado | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|--------|-----|------|--------|------|---------|-------|
| **Idle** | RF-029, RF-030 | RNF-029, RNF-030 | — | — | — | UMA-04-T-S-01 |
| **ValidatingEquino** | RF-003, RF-004, RF-005, RF-009 | RNF-031, RNF-034 | BR-UMA-019 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-01 |
| **SelectingOperation** | RF-001, RF-016, RF-020, RF-025, RF-031 | RNF-042, RNF-043 | — | — | — | UMA-04-T-E-01 |
| **ValidatingFormat** | RF-009 a RF-015 | RNF-031 | BR-UMA-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **VerifyingUniqueness** | RF-004, RF-071 a RF-073 | RNF-017 | BR-UMA-022, BR-053 | UMA-05 | — | UMA-04-T-I-02 |
| **FlaggedForReview** | RF-072 | RNF-017 | BR-UMA-054 | UMA-05 | — | UMA-04-T-I-03 |
| **VerifyingRegulatorily** | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 | SENASA Res. 211/2019, UELN, FEI | SENASA, Stud Book, FEI | — | UMA-04-T-I-04 |
| **Linking** | RF-001, RF-031, RF-004 | RNF-032, RNF-040 | BR-UMA-019, BR-043 | — | IdentificadorVinculado | UMA-04-T-I-05 |
| **Verifying** | RF-005, RF-016 | RNF-017, RNF-018 | BR-UMA-023 | SENASA, Stud Book, FEI | IdentificadorVerificado | UMA-04-T-I-06 |
| **VerificacionFallida** | RF-018, RF-030 | RNF-018 | BR-UMA-030 | — | IdentificadorVerificacionFallida | UMA-04-T-I-07 |
| **Updating** | RF-020 a RF-024 | RNF-032, RNF-040 | BR-UMA-032 a BR-036 | — | IdentificadorActualizado | UMA-04-T-I-08 |
| **Unlinking** | RF-025 a RF-030 | RNF-032, RNF-040, RNF-041 | BR-UMA-037 a BR-042 | — | IdentificadorDesvinculado | UMA-04-T-I-09 |
| **ReVerifying** | RF-016 a RF-019 | RNF-017, RNF-018 | BR-UMA-028, BR-029 | SENASA, Stud Book, FEI | IdentificadorReVerificado | UMA-04-T-I-10 |
| **ReVerificacionFallida** | RF-018, RF-030 | RNF-018 | BR-UMA-030 | — | IdentificadorReVerificacionFallida | UMA-04-T-I-11 |
| **QueryingHistory** | RF-031 a RF-034 | RNF-031 | BR-UMA-043 a BR-046 | — | — | UMA-04-T-I-12 |
| **EmittingEvents** | RF-035 a RF-044 | RNF-018 | — | Kafka | Todos los eventos | UMA-04-T-I-13 |
| **Sealing** | RF-045 a RF-051 | RNF-067 | — | KIZUSHI | EventSealed | UMA-04-T-I-14 |
| **Notifying** | RF-052 a RF-057 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, Stud Book, FEI, OMOTE | — | UMA-04-T-I-15 |
| **Completed** | RF-058 a RF-070 | RNF-001 a RNF-003, RNF-057 | — | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-E-01 |
| **Failed** | RF-063 a RF-070, RF-080 a RF-090 | RNF-016 | — | — | — | UMA-04-T-S-01 a S-10 |
| **EventPending** | RF-043, RF-044 | RNF-019 | — | KIZUSHI | — | UMA-04-T-I-16 |
| **DLQ** | RF-044 | RNF-019 | — | KIZUSHI | — | UMA-04-T-I-17 |

---

## 14. Consideraciones de Concurrencia y Race Conditions

### 14.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble vinculación del mismo identificador | Dos coordinadores vinculan simultáneamente | Database constraint `UNIQUE(tipo, valor)` + transaction isolation |
| **RC-002** | Doble verificación del mismo identificador | Dos requests simultáneos | Optimistic locking con `version` field |
| **RC-003** | Doble actualización del mismo identificador | Dos coordinadores actualizan simultáneamente | Optimistic locking con `version` field |
| **RC-004** | Doble desvinculación del mismo identificador | Dos coordinadores desvinculan simultáneamente | Optimistic locking + soft delete |
| **RC-005** | Doble re-verificación del mismo identificador | Job scheduler + request manual simultáneos | Idempotency key + distributed lock |

### 14.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-002, RC-003, RC-004 | `version` field en Identificador |
| **Idempotency Keys** | RC-005 | `idempotency_key` en requests |
| **Distributed Locks** | RC-001, RC-005 | Redis lock (opcional, para alta concurrencia) |
| **Transaction Isolation** | Todos | READ COMMITTED + SERIALIZABLE para operaciones críticas |

### 14.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC04_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados

state "VerifyingRegulatorily" as Verificando {
    state "Verificando SENASA" as SENASA
    state "Verificando Stud Book" as StudBook
    state "Verificando FEI" as FEI

    SENASA --> [*] : [valido OR flag]
    StudBook --> [*] : [valido OR flag]
    FEI --> [*] : [valido OR flag]
}

state "Linking" as Vinculando {
    state "Creando Identificador" as CreandoID
    state "Creando Historial" as CreandoHist
    state "Incrementando Version" as IncVersion

    CreandoID --> CreandoHist : [creado]
    CreandoHist --> IncVersion : [creado]
    IncVersion --> [*] : [incrementado]
}

state "Unlinking" as Desvinculando {
    state "Validando Seguridad" as ValSeg
    state "Solicitando Justificacion" as SolJust
    state "Validando Justificacion" as ValJust
    state "Ejecutando Soft Delete" as SoftDel

    ValSeg --> SolJust : [no es unico]
    SolJust --> ValJust : [recibida]
    ValJust --> SoftDel : [valida]
    SoftDel --> [*] : [ejecutado]
}

state "ReVerifying" as ReVerificando {
    state "Validando Estado" as ValEst
    state "Contactando Organismo" as ContOrg
    state "Actualizando Fecha" as ActFecha
    state "Programando Proxima" as ProgProx

    ValEst --> ContOrg : [valido]
    ContOrg --> ActFecha : [OK]
    ActFecha --> ProgProx : [actualizada]
    ProgProx --> [*] : [programada]
}

note right of Verificando
  **Regiones ortogonales:**
  SENASA, Stud Book y FEI
  se verifican en paralelo
end note

note right of Vinculando
  **Transaccion ACID:**
  Todas las operaciones deben
  completar o todas hacen rollback
end note

note right of Desvinculando
  **Validaciones secuenciales:**
  Cada paso depende del anterior
end note

note right of ReVerificando
  **Ciclo de re-verificacion:**
  Cada 12 meses automaticamente
end note

@enduml

```

---

## 15. Consideraciones de Performance

### 15.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **ValidatingEquino** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **SelectingOperation** | 50ms | 90ms | 100ms | < 100ms | 5 min (UX) |
| **ValidatingFormat** | 5ms | 8ms | 10ms | < 10ms | 100ms |
| **VerifyingUniqueness** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **FlaggedForReview** | 50ms | 90ms | 100ms | < 100ms | 24h |
| **VerifyingRegulatorily** | 1500ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **Linking** | 60ms | 90ms | 100ms | < 100ms | 500ms |
| **Verifying** | 1000ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **VerificacionFallida** | 50ms | 90ms | 100ms | < 100ms | 7 días |
| **Updating** | 60ms | 90ms | 100ms | < 100ms | 500ms |
| **Unlinking** | 150ms | 180ms | 200ms | < 200ms | 1000ms |
| **ReVerifying** | 1000ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **ReVerificacionFallida** | 50ms | 90ms | 100ms | < 100ms | 24h |
| **QueryingHistory** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **EmittingEvents** | 10ms | 18ms | 20ms | < 20ms | 1000ms |
| **Sealing** | 300ms | 450ms | 500ms | < 500ms | 2000ms |
| **Notifying** | 300ms | 450ms | 500ms | < 500ms | 2000ms |
| **Completed** | 50ms | 90ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 9ms | 10ms | < 10ms | — |
| **EventPending** | 1000ms | 2000ms | 3000ms | < 3000ms | 10000ms |
| **DLQ** | — | — | — | — | — |

### 15.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Cache de autenticación** | Idle | -80% latencia | SHUGO token cache |
| **Cache de validación equino** | ValidatingEquino | -90% latencia | Redis cache (5 min TTL) |
| **Validaciones en paralelo** | VerifyingRegulatorily | -50% latencia | Fork SENASA + Stud Book + FEI |
| **Cache de unicidad** | VerifyingUniqueness | -80% latencia | Redis cache (1h TTL) |
| **Batch inserts** | Linking | -40% latencia | Múltiples INSERTs en una query |
| **Soft delete optimizado** | Unlinking | -30% latencia | UPDATE con flag en lugar de DELETE |
| **Emisión asíncrona** | EmittingEvents | No bloquea | Kafka producer async |
| **Sellado asíncrono** | Sealing | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | Notifying | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | VerifyingRegulatorily, Verifying, ReVerifying | Previene cascading failures | Resilience4j |

### 15.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **Verificación SENASA/Stud Book/FEI** | VerifyingRegulatorily | APIs externas lentas | Circuit breaker + fallback local | Integration Lead |
| **Detección de duplicados fuzzy** | VerifyingUniqueness | ML processing | Async + caching | ML Engineer |
| **Sellado PQC** | Sealing | ML-DSA-65 es lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones regulatorias** | Notifying | APIs externas lentas | Async + retry | Integration Lead |
| **Transacción ACID compleja** | Linking, Unlinking | Múltiples operaciones | Batch inserts + optimistic locking | DBA Lead |
| **Re-verificación periódica** | ReVerifying | Job scheduler | Distributed scheduler | SRE Lead |

---

## 16. Consideraciones Regulatorias y de Compliance

### 16.1. Estados con Implicaciones Regulatorias

| Estado | Regulación | Requisito | Implementación |
|--------|-----------|-----------|----------------|
| **ValidatingFormat** | ISO 11784/11785, UELN Standard | Formato de identificadores | `TipoIdentificador.validar()` |
| **VerifyingRegulatorily** | SENASA Res. 211/2019, UELN, FEI | Validación oficial | APIs externas |
| **Linking** | Ley 14.346 | Trazabilidad completa | Historial append-only |
| **Unlinking** | Ley 14.346 | Justificación obligatoria | `JustificacionDesvinculacion` |
| **ReVerifying** | SENASA Res. 211/2019 | Re-verificación periódica | Job scheduler cada 12 meses |
| **Sealing** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |

### 16.2. Audit Trail Regulatorio

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Vinculación de identificador** | ✅ Sí | Permanente | Auditores |
| **Verificación regulatoria** | ✅ Sí | Permanente | SENASA/Stud Book + Auditores |
| **Re-verificación** | ✅ Sí | Permanente | Auditores |
| **Actualización de datos** | ✅ Sí | Permanente | Auditores |
| **Desvinculación** | ✅ Sí | Permanente | Auditores + Legal |
| **Justificación de desvinculación** | ✅ Sí | Permanente | Auditores + Legal |
| **Detección de duplicados** | ✅ Sí | Permanente | Auditores |
| **Fallback regulatorio** | ✅ Sí | Permanente | Auditores |

### 16.3. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Microchip válido** | ✅ Cumplido | `ValidatingFormat` |
| **UELN Standard: UELN válido** | ✅ Cumplido | `ValidatingFormat` |
| **Ley 14.346: Trazabilidad completa** | ✅ Cumplido | `HistorialIdentificadores` append-only |
| **SENASA Res. 211/2019: Validación oficial** | ✅ Cumplido | `VerifyingRegulatorily` |
| **FEI Regulations: Validación oficial** | ✅ Cumplido | `VerifyingRegulatorily` |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | `Publication Firewall` |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | KIZUSHI audit trail |
| **GDPR Art. 32: Seguridad** | ✅ Cumplido | AES-256-GCM + TLS 1.3 + PQC |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en KIZUSHI WORM |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en sellado |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en eventos |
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
| **Idle** | Iniciar gestión | RF-029, RF-030 | RNF-029, RNF-030 | — | — | — | UMA-04-T-S-01 |
| **ValidatingEquino** | Validar existencia, estado, Legal Hold | RF-003, RF-004, RF-005, RF-009 | RNF-031, RNF-034 | BR-UMA-019 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-01 |
| **SelectingOperation** | Seleccionar operación CRUD | RF-001, RF-016, RF-020, RF-025, RF-031 | RNF-042, RNF-043 | — | — | — | UMA-04-T-E-01 |
| **ValidatingFormat** | Validar formato | RF-009 a RF-015 | RNF-031 | BR-UMA-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-02 |
| **VerifyingUniqueness** | Verificar unicidad | RF-004, RF-071 a RF-073 | RNF-017 | BR-UMA-022, BR-053 | UMA-05 | — | UMA-04-T-I-02 |
| **FlaggedForReview** | Flaggea para revisión | RF-072 | RNF-017 | BR-UMA-054 | UMA-05 | — | UMA-04-T-I-03 |
| **VerifyingRegulatorily** | Validar regulatoriamente | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 | SENASA Res. 211/2019, UELN, FEI | SENASA, Stud Book, FEI | — | UMA-04-T-I-04 |
| **Linking** | Vincular identificador | RF-001, RF-031, RF-004 | RNF-032, RNF-040 | BR-UMA-019, BR-043 | — | IdentificadorVinculado | UMA-04-T-I-05 |
| **Verifying** | Verificar con organismo | RF-005, RF-016 | RNF-017, RNF-018 | BR-UMA-023 | SENASA, Stud Book, FEI | IdentificadorVerificado | UMA-04-T-I-06 |
| **VerificacionFallida** | Marcar como fallido | RF-018, RF-030 | RNF-018 | BR-UMA-030 | — | IdentificadorVerificacionFallida | UMA-04-T-I-07 |
| **Updating** | Actualizar datos | RF-020 a RF-024 | RNF-032, RNF-040 | BR-UMA-032 a BR-036 | — | IdentificadorActualizado | UMA-04-T-I-08 |
| **Unlinking** | Desvincular identificador | RF-025 a RF-030 | RNF-032, RNF-040, RNF-041 | BR-UMA-037 a BR-042 | — | IdentificadorDesvinculado | UMA-04-T-I-09 |
| **ReVerifying** | Re-verificar | RF-016 a RF-019 | RNF-017, RNF-018 | BR-UMA-028, BR-029 | SENASA, Stud Book, FEI | IdentificadorReVerificado | UMA-04-T-I-10 |
| **ReVerificacionFallida** | Marcar como fallido | RF-018, RF-030 | RNF-018 | BR-UMA-030 | — | IdentificadorReVerificacionFallida | UMA-04-T-I-11 |
| **QueryingHistory** | Consultar historial | RF-031 a RF-034 | RNF-031 | BR-UMA-043 a BR-046 | — | — | UMA-04-T-I-12 |
| **EmittingEvents** | Emitir eventos | RF-035 a RF-044 | RNF-018 | — | Kafka | Todos | UMA-04-T-I-13 |
| **Sealing** | Sellar PQC + LTV | RF-045 a RF-051 | RNF-067 | — | KIZUSHI | EventSealed | UMA-04-T-I-14 |
| **Notifying** | Notificar stakeholders | RF-052 a RF-057 | RNF-019 | SENASA Res. 211/2019 | NOTIFY, SENASA, Stud Book, FEI, OMOTE | — | UMA-04-T-I-15 |
| **Completed** | Retornar 201/200 | RF-058 a RF-070 | RNF-001 a RNF-003, RNF-057 | — | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-E-01 |
| **Failed** | Retornar error | RF-063 a RF-070, RF-080 a RF-090 | RNF-016 | — | — | — | UMA-04-T-S-01 a S-10 |
| **EventPending** | Buffer + retry | RF-043, RF-044 | RNF-019 | — | KIZUSHI | — | UMA-04-T-I-16 |
| **DLQ** | Intervención manual | RF-044 | RNF-019 | — | KIZUSHI | — | UMA-04-T-I-17 |

---

## 18. ADRs de la Máquina de Estados

### 18.1. ADR-SM-UC04-001: Máquina de Estados Dual (Proceso + Identificador)

- **Estado**: ✅ Accepted
- **Contexto:** UC04 tiene dos perspectivas de estados: el proceso interno de gestión y el estado de verificación del identificador individual.
- **Decisión:** Modelar dos máquinas de estados separadas pero relacionadas: una para el proceso de gestión (18 estados) y otra para el ciclo de vida del identificador (6 estados).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de la máquina del identificador
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre ambas

### 18.2. ADR-SM-UC04-002: Estados Compuestos para Validaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de formato, regulatorias, vinculación, desvinculación y re-verificación son procesos complejos con múltiples sub-pasos.
- **Decisión:** Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias:**
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 18.3. ADR-SM-UC04-003: Regiones Ortogonales para Verificaciones Regulatorias en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las verificaciones con SENASA, Stud Book y FEI son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar regiones ortogonales en el estado `VerifyingRegulatorily` para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reduce latencia total (-50% en verificaciones regulatorias)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 18.4. ADR-SM-UC04-004: Estados de Verificación del Identificador con Máquina Propia

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores pasan por múltiples estados de verificación a lo largo de su ciclo de vida (Pendiente, Verificado, VerificacionFallida, PendienteReVerificacion, ReVerificacionFallida, Desvinculado).
- **Decisión:** Modelar estos estados como una máquina de estados separada con transiciones específicas.
- **Consecuencias:**
  - ✅ Ciclo de vida completo documentado
  - ✅ Transiciones explícitas y validadas
  - ✅ Fácil extensión a nuevos estados
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere sincronización con máquina del proceso
  - ⚠️ Necesita validación de invariantes

### 18.5. ADR-SM-UC04-005: History States para Recovery de Fallos Transitorios

- **Estado**: ✅ Accepted
- **Contexto:** Fallos transitorios en APIs regulatorias, KIZUSHI o BD no deben requerir reinicio completo de la gestión.
- **Decisión:** Usar History States (deep history) en estados críticos para permitir recovery sin perder progreso.
- **Consecuencias:**
  - ✅ Mejor experiencia de usuario (no reiniciar desde cero)
  - ✅ Reducción de tiempo de recovery
  - ✅ Resiliencia ante fallos transitorios
  - ⚠️ Complejidad de implementación de checkpoints
  - ⚠️ Requiere storage de estado histórico
  - ⚠️ Posible inconsistencia si checkpoint está corrupto

### 18.6. ADR-SM-UC04-006: Estados de Fallo Explícitos (Failed, EventPending, DLQ)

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

### 18.7. ADR-SM-UC04-007: FlaggedForReview como Estado Intermedio para Duplicados Probables

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados fuzzy (score 0.80-0.95) requiere revisión manual antes de continuar.
- **Decisión:** Modelar `FlaggedForReview` como estado intermedio con timeout de 24 horas.
- **Consecuencias:**
  - ✅ Prevención de duplicados accidentales
  - ✅ Proceso de revisión manual explícito
  - ✅ Timeout para evitar bloqueos eternos
  - ⚠️ Requiere integración con sistema de revisión
  - ⚠️ Posible delay en vinculación
  - ⚠️ Necesita notificaciones a revisores

### 18.8. ADR-SM-UC04-008: VerificacionFallida y ReVerificacionFallida como Estados de Error

- **Estado**: ✅ Accepted
- **Contexto:** Las verificaciones y re-verificaciones pueden fallar por problemas con APIs externas.
- **Decisión:** Modelar estados de error explícitos con reintentos programados.
- **Consecuencias:**
  - ✅ Manejo explícito de errores
  - ✅ Reintentos automáticos programados
  - ✅ Notificaciones a coordinadores
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita monitoreo de reintentos

### 18.9. ADR-SM-UC04-009: Desvinculación como Estado Compuesto con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación es una operación crítica que requiere validaciones estrictas (no único ID verificado, justificación obligatoria, soft delete).
- **Decisión:** Modelar `Unlinking` como estado compuesto con sub-máquina de validaciones secuenciales.
- **Consecuencias:**
  - ✅ Validaciones estrictas garantizadas
  - ✅ Audit trail completo
  - ✅ Prevención de desvinculaciones accidentales
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Necesita proceso de apelación

### 18.10. ADR-SM-UC04-010: Re-verificación Periódica con Job Scheduler

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores verificados deben re-verificarse cada 12 meses para mantener validez.
- **Decisión:** Modelar `ReVerifying` como estado con job scheduler automático + re-verificación on-demand.
- **Consecuencias:**
  - ✅ Identificadores siempre actualizados
  - ✅ Detección temprana de problemas
  - ✅ Compliance regulatorio
  - ⚠️ Carga adicional en APIs externas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita alertas para fallos de re-verificación

---

## 19. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-UC04-001** | Deadlock en regiones ortogonales | 2 | 5 | 10 | Timeouts explícitos + circuit breakers | Architect |
| **RISK-SM-UC04-002** | History state corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SM-UC04-003** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |
| **RISK-SM-UC04-004** | Estado huérfano no alcanzable | 1 | 3 | 3 | Validación automática en CI/CD | Tech Lead |
| **RISK-SM-UC04-005** | Performance degradation en estado Sealing | 3 | 4 | 12 | Async sealing + buffer + retry | Crypto Lead |
| **RISK-SM-UC04-006** | APIs regulatorias caen durante verificación | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-SM-UC04-007** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-SM-UC04-008** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-SM-UC04-009** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-SM-UC04-010** | Race condition en gestión concurrente | 2 | 4 | 8 | Optimistic locking + unique constraints | Architect |

---

## 20. Referencias Cruzadas

### 20.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-04) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-04) | Entidades y VOs |
| `01_Requirements_Specification.md` (UMA-03) | Predecesor: equino debe estar en estado Activo |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Máquina de estados global del equino |
| `04_Identifier_Standards.md` (EPIC) | Estándares de identificación |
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
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI) |

### 20.3. Estándares Externos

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
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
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
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de la máquina de estados con 2 máquinas (proceso + identificador), 18 estados del proceso, 6 estados del identificador, 40+ transiciones con guardas y efectos, 6 estados compuestos con sub-máquinas, 4 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias, 10 ADRs y 10 riesgos |

---

## 22. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados del Identificador en PlantUML (source code)
- **Anexo D:** Matriz de Estados vs. Actividades (CSV)
- **Anexo E:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo F:** Tabla Completa de Transiciones (CSV)
- **Anexo G:** Performance Benchmarks por Estado
- **Anexo H:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, FEI)
- **Anexo I:** Audit Trail Specification
- **Anexo J:** CRUD Operations State Transitions
- **Anexo K:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo L:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo M:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo N:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo O:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)
- **Anexo P:** ISO 11784/11785 - Microchips de Animales
- **Anexo Q:** UELN Standard (WAHO)
- **Anexo R:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo S:** FEI Regulations
- **Anexo T:** Ley 14.346 - Bienestar Animal Argentina

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico de la gestión de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-04. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers y desarrolladores.</i>
</div>