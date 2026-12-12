# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 State Machines, Harel Statecharts, ISO/IEC/IEEE 29148  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Contexto: Relación con la Máquina de Estados Global del EPIC](#4-contexto-relación-con-la-máquina-de-estados-global-del-epic)
- [5. Máquina de Estados del Proceso de Registro (UC01)](#5-máquina-de-estados-del-proceso-de-registro-uc01)
- [6. Descripción Detallada de Estados](#6-descripción-detallada-de-estados)
- [7. Descripción Detallada de Transiciones](#7-descripción-detallada-de-transiciones)
- [8. Estados Compuestos y Sub-Máquinas](#8-estados-compuestos-y-sub-máquinas)
- [9. Regiones Ortogonales (Concurrencia)](#9-regiones-ortogonales-concurrencia)
- [10. Historias y Checkpoints](#10-historias-y-checkpoints)
- [11. Máquina de Estados del Equino (Vista Global desde UC01)](#11-máquina-de-estados-del-equino-vista-global-desde-uc01)
- [12. Matriz de Estados vs. Actividades](#12-matriz-de-estados-vs-actividades)
- [13. Matriz de Estados vs. Requisitos](#13-matriz-de-estados-vs-requisitos)
- [14. Consideraciones de Concurrencia y Race Conditions](#14-consideraciones-de-concurrencia-y-race-conditions)
- [15. Consideraciones de Performance](#15-consideraciones-de-performance)
- [16. Trazabilidad](#16-trazabilidad)
- [17. ADRs de la Máquina de Estados](#17-adrs-de-la-máquina-de-estados)
- [18. Riesgos Específicos](#18-riesgos-específicos)
- [19. Referencias Cruzadas](#19-referencias-cruzadas)
- [20. Historial de Cambios](#20-historial-de-cambios)
- [21. Anexos](#21-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-01: Registrar Equino Identificado** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de registro** como el **ciclo de vida inicial del equino** creado.

### 1.2. Doble Perspectiva

Este documento aborda **dos máquinas de estados complementarias**:

1. **Máquina de Estados del Proceso de Registro (UC01)**: Modela el flujo interno del caso de uso, desde que el actor inicia el registro hasta que el equino está completamente registrado y sellado. Esta máquina tiene estados como `Idle`, `Validating`, `CheckingUniqueness`, `Persisting`, `Sealing`, `Completed`, `Failed`.

2. **Máquina de Estados del Equino (Vista Global)**: Modela cómo el UC01 interactúa con la máquina de estados global del equino definida en `02_Equine_Lifecycle_State_Model.md`. El UC01 crea el equino en estado `Activo` (o `NN` en casos especiales), que es el punto de partida de su ciclo de vida.

### 1.3. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC01
2. **Documentar estados y transiciones** del proceso de registro
3. **Especificar guardas y efectos** de cada transición
4. **Integrar con la máquina global** del ciclo de vida del equino
5. **Identificar estados compuestos** y regiones ortogonales
6. **Modelar concurrencia** con regiones ortogonales
7. **Servir como contrato** entre negocio, desarrollo y QA
8. **Facilitar la trazabilidad** desde requisitos hasta implementación
9. **Servir de base** para el diagrama de secuencia y robustez
10. **Identificar puntos de fallo** y estrategias de recovery

### 1.4. Alcance

Este documento cubre:

- ✅ **2 máquinas de estados**: Proceso de Registro + Equino (vista global)
- ✅ **13 estados** en la máquina del proceso de registro
- ✅ **7 estados** en la máquina global del equino (referenciados)
- ✅ **25+ transiciones** con guardas y efectos documentados
- ✅ **3 estados compuestos** con sub-máquinas
- ✅ **2 regiones ortogonales** para concurrencia
- ✅ **Historias y checkpoints** para recovery
- ✅ **Matrices de trazabilidad** completas
- ✅ **Consideraciones de concurrencia** y race conditions
- ✅ **Consideraciones de performance** por estado
- ✅ **3 ADRs** específicos de la máquina de estados
- ✅ **5 riesgos** específicos

### 1.5. No Alcance

- ❌ Máquina de estados completa del EPIC (→ `02_Equine_Lifecycle_State_Model.md`)
- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: flujos y reglas de negocio |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades y VOs |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Referencia**: máquina global del equino |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de estados |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machines

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC01 |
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

| Concepto | Descripción | Aplicación en UC01 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `Validating` con sub-estados |
| **Orthogonal Regions** | Concurrencia explícita | Validación + Persistencia en paralelo |
| **History States** | Memoria de estado anterior | Recovery tras fallo de KIZUSHI |
| **Deferred Events** | Eventos pospuestos | Eventos de SENASA/Stud Book |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones internas |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC01-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC01-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC01-3** | **Reachability** | Todos los estados alcanzables desde initial |
| **SM-UC01-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC01-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC01-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC01-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC01-8** | **Entry/Exit Actions** | Acciones de entrada/salida explícitas |
| **SM-UC01-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC01-10** | **Traceability** | Cada estado trazable a requisitos |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `ValidatingInput` |
| **Transición** | verbo + sustantivo | `validateInput` |
| **Evento** | sustantivo + verbo en pasado | `inputValidated` |
| **Guarda** | expresión booleana | `[formato válido]` |
| **Efecto** | verbo en infinitivo | `/ crear equino` |
| **Entry Action** | `entry / inicializar` | `entry / iniciar timer` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear progreso` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Estados de validación | `ValidatingInput`, `CheckingUniqueness` |
| **🟢 Verde** | Estados de éxito | `Completed`, `Sealed` |
| **🟠 Naranja** | Estados de espera/retry | `WaitingForExternal`, `Retrying` |
| **🔴 Rojo** | Estados de fallo | `Failed`, `Rejected` |
| **🟣 Morado** | Estados de persistencia | `Persisting`, `EmittingEvent` |
| **⚫ Negro** | Pseudostados | Initial, Final, History, Junction |

### 3.3. Anotaciones de Performance

Cada estado incluye:

```
[SLA: <target] [Avg Duration: Xms] [Timeout: Yms]
```

**Ejemplo:**

```
[SLA: <50ms] [Avg: 20ms] [Timeout: 2000ms]
```

---

## 4. Contexto: Relación con la Máquina de Estados Global del EPIC

### 4.1. Posición del UC01 en la Máquina Global

El UC01 es el **punto de entrada** del ciclo de vida del equino. Crea el equino en uno de dos estados iniciales:

- **`Activo`**: Si el equino tiene identificadores completos (microchip y/o UELN verificados)
- **`NN`** (No Identificado): Si el equino tiene identificación parcial (solo para casos especiales)

```plantuml
@startuml UC01_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC01 en la Máquina de Estados Global (疾風)

[*] --> NN : "UC02: Registrar Equino NN"
NN --> Activo : "UC03: Regularizar Identidad"

[*] --> Activo : "UC01: Registrar Equino Identificado\n(Punto de entrada principal)"

Activo --> En_Rescate : "UC18: Transición a Rescate"
Activo --> Retirado : "UC18: Transición a Retiro"
Activo --> Fallecido : "UC18: Fallecimiento"

En_Rescate --> En_Rehabilitacion : "UC18"
En_Rehabilitacion --> Activo : "UC18"
En_Rehabilitacion --> Adoptado : "UC18"
Adoptado --> Activo : "UC18 (retorno)"
Retirado --> Fallecido : "UC18"
Fallecido --> [*]

note right of Activo
  **UC01 crea el equino aquí**
  Este es el estado inicial
  para el 95% de los casos
end note

note left of NN
  **UC02 crea el equino aquí**
  Solo para rescates sin
  identificación previa
end note

@enduml
```

### 4.2. Diferencias entre Máquina de UC01 y Máquina Global

| Aspecto | Máquina de UC01 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de registro (minutos) | Ciclo de vida completo (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a minutos | Años |
| **Actores** | Sistema + actor que registra | Múltiples actores y sistemas |
| **Transiciones** | 25+ | 14 |
| **Estados** | 13 | 7 |
| **Propósito** | Validar creación exitosa | Gestionar ciclo de vida |

---

## 5. Máquina de Estados del Proceso de Registro (UC01)

### 5.1. Diagrama Principal

```plantuml
@startuml UC01_State_Machine_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Máquina de Estados del Proceso de Registro — UC01 (疾風)

[*] --> Idle : "Actor inicia registro"

state Idle {
    Idle : entry / inicializar contexto
    Idle : do / esperar input del actor
    Idle : exit / validar permisos
}

Idle --> Authenticating : "request recibido\n/ validar token"

state Authenticating {
    Authenticating : entry / llamar SHUGO KAGI
    Authenticating : do / introspect token
    Authenticating : exit / obtener claims
}

Authenticating --> Authorizing : "token válido\n/ extraer roles"
Authenticating --> Failed : "token inválido\n/ retornar 401"

state Authorizing {
    Authorizing : entry / llamar SHUGO TORII
    Authorizing : do / evaluar políticas OPA
    Authorizing : exit / obtener decisión
}

Authorizing --> ValidatingInput : "permisos OK\n/ iniciar validación"
Authorizing --> Failed : "sin permisos\n/ retornar 403"

state ValidatingInput {
    ValidatingInput : entry / cargar schema JSON
    ValidatingInput : do / validar campos
    ValidatingInput : exit / retornar resultado
}

ValidatingInput --> CheckingUniqueness : "datos válidos\n/ verificar unicidad"
ValidatingInput --> Failed : "datos inválidos\n/ retornar 400"

state CheckingUniqueness {
    CheckingUniqueness : entry / consultar BD
    CheckingUniqueness : do / verificar microchip + UELN
    CheckingUniqueness : exit / retornar resultado
}

CheckingUniqueness --> DetectingDuplicates : "sin duplicados exactos\n/ ejecutar ML"
CheckingUniqueness --> Failed : "duplicado exacto\n/ retornar 409"

state DetectingDuplicates {
    DetectingDuplicates : entry / cargar modelo ML
    DetectingDuplicates : do / calcular similitud
    DetectingDuplicates : exit / retornar score
}

DetectingDuplicates --> ExternalVerification : "score menor a 0.85\n/ verificar externos"
DetectingDuplicates --> PendingReview : "score mayor o igual a 0.85\n/ flaggear"

state ExternalVerification {
    ExternalVerification : entry / preparar requests
    ExternalVerification : do / llamar SENASA + Stud Book
    ExternalVerification : exit / consolidar resultados
}

ExternalVerification --> GeneratingIdentity : "verificaciones OK\n/ generar DID"
ExternalVerification --> GeneratingIdentity : "verificaciones fallan\n/ continuar con flag"

state GeneratingIdentity {
    GeneratingIdentity : entry / generar UUID v4
    GeneratingIdentity : do / crear DID Document
    GeneratingIdentity : do / generar claves PQC
    GeneratingIdentity : exit / publicar en resolver
}

GeneratingIdentity --> Persisting : "DID generado\n/ persistir en BD"
GeneratingIdentity --> Failed : "DID generation falla\n/ retornar 500"

state Persisting {
    Persisting : entry / iniciar transacción ACID
    Persisting : do / insertar equino
    Persisting : do / insertar identificadores
    Persisting : do / insertar propietario
    Persisting : exit / commit transacción
}

Persisting --> EmittingEvent : "persistencia OK\n/ emitir evento"
Persisting --> Failed : "persistencia falla\n/ rollback + 500"

state EmittingEvent {
    EmittingEvent : entry / crear CloudEvent
    EmittingEvent : do / publicar en Kafka
    EmittingEvent : exit / confirmar publicación
}

EmittingEvent --> Sealing : "evento emitido\n/ sellar con PQC"
EmittingEvent --> EventPending : "Kafka falla\n/ buffer + retry"

state Sealing {
    Sealing : entry / calcular SHA-512
    Sealing : do / firmar Ed25519
    Sealing : do / firmar ML-DSA-65
    Sealing : do / obtener timestamp TSA
    Sealing : do / crear LTV Archive
    Sealing : do / almacenar en WORM
    Sealing : exit / retornar referencia
}

Sealing --> Completed : "sellado OK\n/ retornar 201"
Sealing --> EventPending : "KIZUSHI falla\n/ buffer + retry"

state EventPending {
    EventPending : entry / bufferizar evento
    EventPending : do / retry con backoff
    EventPending : exit / alertar SRE
}

EventPending --> Completed : "retry exitoso\n/ retornar 202"
EventPending --> DLQ : "3 retries fallan\n/ enviar a DLQ"

state PendingReview {
    PendingReview : entry / crear ticket de revisión
    PendingReview : do / notificar a coordinador
    PendingReview : exit / esperar resolución
}

PendingReview --> Completed : "revisión manual OK\n/ retornar 202"
PendingReview --> Rejected : "revisión manual falla\n/ retornar 422"

state Completed {
    Completed : entry / retornar 201/202
    Completed : do / notificar a NOTIFY
    Completed : do / incrementar métricas
    Completed : do / loguear en KIZUSHI
    Completed : exit / limpiar contexto
}

Completed --> [*] : "flujo exitoso"

state Failed {
    Failed : entry / loguear error
    Failed : do / retornar código HTTP
    Failed : exit / limpiar contexto
}

Failed --> [*] : "flujo fallido"

state Rejected {
    Rejected : entry / loguear rechazo
    Rejected : do / retornar 422
    Rejected : exit / limpiar contexto
}

Rejected --> [*] : "flujo rechazado"

state DLQ {
    DLQ : entry / enviar a Dead Letter Queue
    DLQ : do / alertar a SRE
    DLQ : exit / esperar intervención manual
}

DLQ --> [*] : "requiere intervención"

note right of Sealing
  **Estado Crítico:**
  - Hash SHA-512
  - Firma Ed25519 + ML-DSA-65
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  - WORM Storage
  Duración: ~200ms
end note

note right of Persisting
  **Transacción ACID:**
  - Equino
  - Identificadores
  - Propietario
  - Genealogía (opcional)
  - Documentos (opcional)
  Duración: ~50ms
end note

@enduml
```

### 5.2. Resumen de la Máquina de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 13 |
| **Estados simples** | 10 |
| **Estados compuestos** | 3 (ValidatingInput, CheckingUniqueness, ExternalVerification) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 28 |
| **Transiciones con guardas** | 15 |
| **Transiciones con efectos** | 28 |
| **Entry actions** | 13 |
| **Exit actions** | 13 |
| **Do activities** | 18 |
| **Regiones ortogonales** | 2 |
| **Duración total estimada (p50)** | < 500ms |
| **Duración total estimada (p95)** | < 1000ms |

---

## 6. Descripción Detallada de Estados

### 6.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir el request de registro |
| **Entry Action** | `inicializar contexto de registro` |
| **Do Activity** | `esperar input del actor` |
| **Exit Action** | `validar permisos del actor` |
| **SLA** | — |
| **Timeout** | 30 minutos (session timeout) |
| **RFs Relacionados** | RF-056, RF-057 |
| **RNFs Relacionados** | RNF-029, RNF-030 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-001 | `request recibido` | `[token válido]` | `/ validar permisos` | Authenticating |
| T-002 | `session timeout` | — | `/ limpiar contexto` | Failed |

---

### 6.2. Estado: Authenticating

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-002` |
| **Nombre** | Authenticating |
| **Tipo** | Estado simple |
| **Descripción** | Validación de autenticación con SHUGO KAGI |
| **Entry Action** | `llamar SHUGO KAGI introspection` |
| **Do Activity** | `introspect token JWT` |
| **Exit Action** | `obtener claims (sub, roles, tenant_id)` |
| **SLA** | < 10ms (cache), < 50ms (introspection) |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-056 |
| **RNFs Relacionados** | RNF-029 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-003 | `token validado` | `[roles incluyen uma:equino:create]` | `/ extraer roles` | Authorizing |
| T-004 | `token inválido` | — | `/ loguear intento` | Failed |

---

### 6.3. Estado: Authorizing

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-003` |
| **Nombre** | Authorizing |
| **Tipo** | Estado simple |
| **Descripción** | Validación de permisos con SHUGO TORII + KIZUNA |
| **Entry Action** | `llamar SHUGO TORII` |
| **Do Activity** | `evaluar políticas OPA/Rego` |
| **Exit Action** | `obtener decisión allow/deny` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-057 |
| **RNFs Relacionados** | RNF-030 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-005 | `permisos OK` | `[decision = allow]` | `/ iniciar validación` | ValidatingInput |
| T-006 | `sin permisos` | `[decision = deny]` | `/ loguear intento` | Failed |

---

### 6.4. Estado: ValidatingInput (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-004` |
| **Nombre** | ValidatingInput |
| **Tipo** | Estado compuesto |
| **Descripción** | Validación de formato de datos de entrada |
| **Entry Action** | `cargar JSON Schema` |
| **Do Activity** | `validar campos contra schema` |
| **Exit Action** | `retornar resultado de validación` |
| **SLA** | < 5ms |
| **Timeout** | 100ms |
| **RFs Relacionados** | RF-001 a RF-010 |
| **RNFs Relacionados** | RNF-031 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ValidatingBasicData` | Nombre, sexo, raza, fecha | → `ValidatingIdentifiers` |
| `ValidatingIdentifiers` | Microchip, UELN | → `ValidatingOwner` |
| `ValidatingOwner` | Propietario | → `ValidatingDocuments` |
| `ValidatingDocuments` | Documentos opcionales | → `ValidatingGenealogy` |
| `ValidatingGenealogy` | Genealogía opcional | → [exit] |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-007 | `validación OK` | `[todos los campos válidos]` | `/ iniciar unicidad` | CheckingUniqueness |
| T-008 | `validación falla` | `[campo inválido]` | `/ retornar errores` | Failed |

---

### 6.5. Estado: CheckingUniqueness (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-005` |
| **Nombre** | CheckingUniqueness |
| **Tipo** | Estado compuesto |
| **Descripción** | Verificación de unicidad global de identificadores |
| **Entry Action** | `consultar base de datos` |
| **Do Activity** | `verificar microchip + UELN` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 20ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-011, RF-012 |
| **RNFs Relacionados** | RNF-017 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `CheckingMicrochip` | Verificar unicidad de microchip | → `CheckingUELN` |
| `CheckingUELN` | Verificar unicidad de UELN | → `CheckingDID` |
| `CheckingDID` | Verificar unicidad de DID | → [exit] |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-009 | `sin duplicados` | `[microchip único AND UELN único]` | `/ iniciar ML` | DetectingDuplicates |
| T-010 | `duplicado exacto` | `[microchip OR UELN existe]` | `/ retornar 409` | Failed |

---

### 6.6. Estado: DetectingDuplicates

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-006` |
| **Nombre** | DetectingDuplicates |
| **Tipo** | Estado simple |
| **Descripción** | Detección de duplicados probables con ML |
| **Entry Action** | `cargar modelo ML` |
| **Do Activity** | `calcular similitud con registros existentes` |
| **Exit Action** | `retornar score de confianza` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-014, RF-016 |
| **RNFs Relacionados** | RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-011 | `sin duplicados probables` | `[score < 0.85]` | `/ verificar externos` | ExternalVerification |
| T-012 | `duplicado probable` | `[score >= 0.85]` | `/ flaggear para revisión` | PendingReview |

---

### 6.7. Estado: ExternalVerification (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-007` |
| **Nombre** | ExternalVerification |
| **Tipo** | Estado compuesto |
| **Descripción** | Verificación con sistemas externos (SENASA, Stud Books) |
| **Entry Action** | `preparar requests` |
| **Do Activity** | `llamar APIs externas en paralelo` |
| **Exit Action** | `consolidar resultados` |
| **SLA** | < 2000ms |
| **Timeout** | 5000ms |
| **RFs Relacionados** | RF-069 |
| **RNFs Relacionados** | RNF-017, RNF-018 |

**Regiones Ortogonales:**

| Región | Descripción | Estados |
|--------|-------------|---------|
| **SENASA Verification** | Verificación de microchip | `CallingSENASA`, `SENASAOk`, `SENASAFailed` |
| **Stud Book Verification** | Verificación de UELN | `CallingStudBook`, `StudBookOk`, `StudBookFailed` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `verificaciones OK` | `[SENASA OK OR flag] AND [StudBook OK OR flag]` | `/ generar DID` | GeneratingIdentity |
| T-014 | `verificaciones fallan` | `[SENASA falla AND StudBook falla]` | `/ continuar con flag` | GeneratingIdentity |

---

### 6.8. Estado: GeneratingIdentity

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-008` |
| **Nombre** | GeneratingIdentity |
| **Tipo** | Estado simple |
| **Descripción** | Generación de DID soberano y DID Document |
| **Entry Action** | `generar UUID v4` |
| **Do Activity** | `crear DID Document W3C` |
| **Do Activity** | `generar claves Ed25519 + ML-DSA-65` |
| **Exit Action** | `publicar en resolver did:hayate` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-018 a RF-022 |
| **RNFs Relacionados** | RNF-021 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-015 | `DID generado` | `[DID único]` | `/ persistir en BD` | Persisting |
| T-016 | `DID generation falla` | `[colisión OR error]` | `/ retry hasta 3 veces` | Failed |

---

### 6.9. Estado: Persisting

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-009` |
| **Nombre** | Persisting |
| **Tipo** | Estado simple |
| **Descripción** | Persistencia en base de datos con transacción ACID |
| **Entry Action** | `iniciar transacción ACID` |
| **Do Activity** | `insertar equino en uma.equinos` |
| **Do Activity** | `insertar identificadores en uma.identificadores` |
| **Do Activity** | `insertar propietario en uma.propietarios` |
| **Exit Action** | `commit transacción` |
| **SLA** | < 50ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-026 a RF-032 |
| **RNFs Relacionados** | RNF-014, RNF-032 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-017 | `persistencia OK` | `[commit exitoso]` | `/ emitir evento` | EmittingEvent |
| T-018 | `persistencia falla` | `[error de BD]` | `/ rollback transacción` | Failed |

---

### 6.10. Estado: EmittingEvent

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-010` |
| **Nombre** | EmittingEvent |
| **Tipo** | Estado simple |
| **Descripción** | Emisión del evento EquinoRegistrado en Kafka |
| **Entry Action** | `crear CloudEvent 1.0` |
| **Do Activity** | `publicar en topic uma.equinos` |
| **Exit Action** | `confirmar publicación` |
| **SLA** | < 20ms (asíncrono) |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-033 a RF-040 |
| **RNFs Relacionados** | RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-019 | `evento emitido` | `[ack de Kafka]` | `/ sellar con PQC` | Sealing |
| T-020 | `Kafka falla` | `[timeout OR error]` | `/ bufferizar localmente` | EventPending |

---

### 6.11. Estado: Sealing

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-011` |
| **Nombre** | Sealing |
| **Tipo** | Estado simple |
| **Descripción** | Sellado criptográfico del evento con PQC + LTV en KIZUSHI |
| **Entry Action** | `calcular hash SHA-512 del evento` |
| **Do Activity** | `firmar con Ed25519` |
| **Do Activity** | `firmar con ML-DSA-65` |
| **Do Activity** | `obtener timestamp RFC 3161 de TSA` |
| **Do Activity** | `crear LTV Archive RFC 3126` |
| **Do Activity** | `almacenar en S3 WORM` |
| **Exit Action** | `retornar ltv_archive_ref` |
| **SLA** | < 200ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-041 a RF-047 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-021 | `sellado OK` | `[KIZUSHI confirma]` | `/ retornar 201` | Completed |
| T-022 | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

### 6.12. Estado: Completed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-012` |
| **Nombre** | Completed |
| **Tipo** | Estado final exitoso |
| **Descripción** | Registro completado exitosamente |
| **Entry Action** | `retornar HTTP 201/202` |
| **Do Activity** | `notificar a NOTIFY` |
| **Do Activity** | `incrementar métrica equinos_registrados_total` |
| **Do Activity** | `loguear en KIZUSHI audit trail` |
| **Exit Action** | `limpiar contexto de registro` |
| **SLA** | — |
| **Timeout** | — |
| **RFs Relacionados** | RF-048 a RF-059, POST-07, POST-09 |
| **RNFs Relacionados** | RNF-001 a RNF-003 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-023 | `flujo exitoso` | — | `/ limpiar recursos` | [*] |

---

### 6.13. Estados de Fallo

#### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-013` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Registro fallido con error específico |
| **Entry Action** | `loguear error en KIZUSHI` |
| **Do Activity** | `retornar código HTTP apropiado` |
| **Exit Action** | `limpiar contexto` |

#### EventPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-014` |
| **Nombre** | EventPending |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando sellado |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con exponential backoff (3 intentos)` |
| **Exit Action** | `alertar a SRE si falla` |

#### PendingReview

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-015` |
| **Nombre** | PendingReview |
| **Tipo** | Estado de espera manual |
| **Descripción** | Registro flaggeado para revisión manual de duplicado |
| **Entry Action** | `crear ticket de revisión` |
| **Do Activity** | `notificar a coordinador` |
| **Exit Action** | `esperar resolución` |

#### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC01-016` |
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
| **T-001** | iniciarAutenticacion | Idle | Authenticating | `request recibido` | `[token presente]` | `/ validar token` | RF-056 | RNF-029 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | tokenValido | Authenticating | Authorizing | `token validado` | `[roles incluyen uma:equino:create]` | `/ extraer claims` | RF-056 | RNF-029 |
| **T-004** | tokenInvalido | Authenticating | Failed | `token inválido` | — | `/ loguear intento` | RF-056 | RNF-029 |
| **T-005** | permisosOK | Authorizing | ValidatingInput | `permisos OK` | `[decision = allow]` | `/ iniciar validación` | RF-057 | RNF-030 |
| **T-006** | sinPermisos | Authorizing | Failed | `sin permisos` | `[decision = deny]` | `/ loguear intento` | RF-057 | RNF-030 |
| **T-007** | validacionOK | ValidatingInput | CheckingUniqueness | `validación OK` | `[todos los campos válidos]` | `/ iniciar unicidad` | RF-001 a RF-010 | RNF-031 |
| **T-008** | validacionFalla | ValidatingInput | Failed | `validación falla` | `[campo inválido]` | `/ retornar errores` | RF-001 a RF-010 | RNF-031 |
| **T-009** | sinDuplicados | CheckingUniqueness | DetectingDuplicates | `sin duplicados` | `[microchip único AND UELN único]` | `/ iniciar ML` | RF-011, RF-012 | RNF-017 |
| **T-010** | duplicadoExacto | CheckingUniqueness | Failed | `duplicado exacto` | `[microchip OR UELN existe]` | `/ retornar 409` | RF-011, RF-012 | RNF-017 |
| **T-011** | sinDuplicadosProbables | DetectingDuplicates | ExternalVerification | `sin duplicados probables` | `[score < 0.85]` | `/ verificar externos` | RF-014 | RNF-018 |
| **T-012** | duplicadoProbable | DetectingDuplicates | PendingReview | `duplicado probable` | `[score >= 0.85]` | `/ flaggear` | RF-014, RF-016 | RNF-018 |
| **T-013** | verificacionesOK | ExternalVerification | GeneratingIdentity | `verificaciones OK` | `[SENASA OK OR flag] AND [StudBook OK OR flag]` | `/ generar DID` | RF-069 | RNF-017, RNF-018 |
| **T-014** | verificacionesFALLAN | ExternalVerification | GeneratingIdentity | `verificaciones fallan` | `[SENASA falla AND StudBook falla]` | `/ continuar con flag` | RF-069 | RNF-017, RNF-018 |
| **T-015** | DIDGenerado | GeneratingIdentity | Persisting | `DID generado` | `[DID único]` | `/ persistir en BD` | RF-018 a RF-022 | RNF-021 |
| **T-016** | DIDGeneracionFalla | GeneratingIdentity | Failed | `DID generation falla` | `[colisión OR error]` | `/ retry hasta 3 veces` | RF-018 a RF-022 | RNF-021 |
| **T-017** | persistenciaOK | Persisting | EmittingEvent | `persistencia OK` | `[commit exitoso]` | `/ emitir evento` | RF-026 a RF-032 | RNF-014, RNF-032 |
| **T-018** | persistenciaFalla | Persisting | Failed | `persistencia falla` | `[error de BD]` | `/ rollback` | RF-026 a RF-032 | RNF-014, RNF-032 |
| **T-019** | eventoEmitido | EmittingEvent | Sealing | `evento emitido` | `[ack de Kafka]` | `/ sellar con PQC` | RF-033 a RF-040 | RNF-018 |
| **T-020** | kafkaFalla | EmittingEvent | EventPending | `Kafka falla` | `[timeout OR error]` | `/ bufferizar` | RF-033 a RF-040 | RNF-018 |
| **T-021** | selladoOK | Sealing | Completed | `sellado OK` | `[KIZUSHI confirma]` | `/ retornar 201` | RF-041 a RF-047 | RNF-062 |
| **T-022** | kizushiFalla | Sealing | EventPending | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-041 a RF-047 | RNF-062 |
| **T-023** | flujoExitoso | Completed | [*] | `flujo exitoso` | — | `/ limpiar recursos` | — | — |
| **T-024** | retryExitoso | EventPending | Completed | `retry exitoso` | `[KIZUSHI confirma]` | `/ retornar 202` | RF-040 | RNF-019 |
| **T-025** | retriesAgotados | EventPending | DLQ | `3 retries fallan` | — | `/ alertar SRE` | RF-040 | RNF-019 |
| **T-026** | revisionManualOK | PendingReview | Completed | `revisión manual OK` | `[coordinador aprueba]` | `/ retornar 202` | RF-016 | — |
| **T-027** | revisionManualFalla | PendingReview | Rejected | `revisión manual falla` | `[coordinador rechaza]` | `/ retornar 422` | RF-016 | — |
| **T-028** | intervencionManual | DLQ | Completed | `intervención manual` | `[SRE resuelve]` | `/ procesar evento` | RF-040 | RNF-019 |

### 7.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-006** | Baja | Bajo | Alta | 🔴 Alta |
| **T-007 a T-010** | Media | Medio | Alta | 🔴 Alta |
| **T-011 a T-012** | Alta | Medio | Media | 🟠 Media |
| **T-013 a T-014** | Media | Alto | Media | 🟠 Media |
| **T-015 a T-016** | Alta | Alto | Baja | 🔴 Alta |
| **T-017 a T-018** | Media | Alto | Baja | 🔴 Alta |
| **T-019 a T-020** | Media | Medio | Baja | 🟠 Media |
| **T-021 a T-022** | Alta | Alto | Baja | 🔴 Alta |
| **T-023 a T-028** | Media | Medio | Muy Baja | 🟡 Media |

---

## 8. Estados Compuestos y Sub-Máquinas

### 8.1. Estado Compuesto: ValidatingInput

```plantuml
@startuml UC01_ValidatingInput_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: ValidatingInput (疾風)

[*] --> ValidatingBasicData

state ValidatingBasicData {
    ValidatingBasicData : entry / cargar schema de datos básicos
    ValidatingBasicData : do / validar nombre, sexo, raza, fecha, capa
    ValidatingBasicData : exit / retornar resultado
}

ValidatingBasicData --> ValidatingIdentifiers : [datos básicos OK]
ValidatingBasicData --> [*] : [datos básicos fallan]

state ValidatingIdentifiers {
    ValidatingIdentifiers : entry / cargar schema de identificadores
    ValidatingIdentifiers : do / validar microchip y/o UELN
    ValidatingIdentifiers : exit / retornar resultado
}

ValidatingIdentifiers --> ValidatingOwner : [identificadores OK]
ValidatingIdentifiers --> [*] : [identificadores fallan]

state ValidatingOwner {
    ValidatingOwner : entry / cargar schema de propietario
    ValidatingOwner : do / validar actor_did, tipo, fecha
    ValidatingOwner : exit / retornar resultado
}

ValidatingOwner --> ValidatingDocuments : [propietario OK]
ValidatingOwner --> [*] : [propietario falla]

state ValidatingDocuments {
    ValidatingDocuments : entry / cargar schema de documentos
    ValidatingDocuments : do / validar documentos opcionales
    ValidatingDocuments : exit / retornar resultado
}

ValidatingDocuments --> ValidatingGenealogy : [documentos OK]
ValidatingDocuments --> [*] : [documentos fallan]

state ValidatingGenealogy {
    ValidatingGenealogy : entry / cargar schema de genealogía
    ValidatingGenealogy : do / validar genealogía opcional
    ValidatingGenealogy : exit / retornar resultado
}

ValidatingGenealogy --> [*] : [genealogía OK o no presente]

@enduml
```

### 8.2. Estado Compuesto: CheckingUniqueness

```plantuml
@startuml UC01_CheckingUniqueness_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: CheckingUniqueness (疾風)

[*] --> CheckingMicrochip

state CheckingMicrochip {
    CheckingMicrochip : entry / consultar uma.identificadores
    CheckingMicrochip : do / WHERE tipo = 'Microchip' AND valor = <microchip>
    CheckingMicrochip : exit / retornar resultado
}

CheckingMicrochip --> CheckingUELN : [microchip único]
CheckingMicrochip --> [*] : [microchip duplicado]

state CheckingUELN {
    CheckingUELN : entry / consultar uma.identificadores
    CheckingUELN : do / WHERE tipo = 'UELN' AND valor = <ueln>
    CheckingUELN : exit / retornar resultado
}

CheckingUELN --> CheckingDID : [UELN único]
CheckingUELN --> [*] : [UELN duplicado]

state CheckingDID {
    CheckingDID : entry / consultar uma.equinos
    CheckingDID : do / WHERE did = <did_generado>
    CheckingDID : exit / retornar resultado
}

CheckingDID --> [*] : [DID único]

@enduml
```

### 8.3. Estado Compuesto: ExternalVerification

```plantuml
@startuml UC01_ExternalVerification_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: ExternalVerification con Regiones Ortogonales (疾風)

state "ExternalVerification" as ExtVer {
    state "SENASA Verification" as SENASA {
        [*] --> CallingSENASA

        state CallingSENASA {
            CallingSENASA : entry / llamar SENASA API
            CallingSENASA : do / POST /v1/microchips/verificar
            CallingSENASA : exit / retornar resultado
        }

        CallingSENASA --> SENASAOk : [200 OK]
        CallingSENASA --> SENASAFailed : [timeout OR 5xx]

        state SENASAOk {
            SENASAOk : entry / marcar como verificado
        }

        state SENASAFailed {
            SENASAAFailed : entry / flaggear para verificación posterior
            SENASAAFailed : do / loguear fallo
        }

        SENASAOk --> [*]
        SENASAFailed --> [*]
    }

    --

    state "Stud Book Verification" as StudBook {
        [*] --> CallingStudBook

        state CallingStudBook {
            CallingStudBook : entry / llamar Stud Book API
            CallingStudBook : do / GET /v1/ueln/<ueln>
            CallingStudBook : exit / retornar resultado
        }

        CallingStudBook --> StudBookOk : [200 OK]
        CallingStudBook --> StudBookFailed : [timeout OR 5xx]

        state StudBookOk {
            StudBookOk : entry / marcar como verificado
        }

        state StudBookFailed {
            StudBookFailed : entry / flaggear para verificación posterior
            StudBookFailed : do / loguear fallo
        }

        StudBookOk --> [*]
        StudBookFailed --> [*]
    }
}

[*] --> ExtVer
ExtVer --> [*]

@enduml
```

---

## 9. Regiones Ortogonales (Concurrencia)

### 9.1. Concurrencia en ExternalVerification

El estado `ExternalVerification` tiene **2 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **SENASA Verification** | Verificación de microchip con SENASA | < 2000ms | 5000ms |
| **Stud Book Verification** | Verificación de UELN con Stud Book | < 2000ms | 5000ms |

**Sincronización:** Ambas regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Ambas OK** | Continuar a `GeneratingIdentity` sin flags |
| **SENASA falla, Stud Book OK** | Continuar con flag `pending_senasa_verification` |
| **SENASA OK, Stud Book falla** | Continuar con flag `pending_studbook_verification` |
| **Ambas fallan** | Continuar con ambos flags |

### 9.2. Concurrencia en GeneratingIdentity

El estado `GeneratingIdentity` tiene **3 actividades concurrentes**:

| Actividad | Duración | Dependencia |
|-----------|----------|-------------|
| **Generar UUID v4** | < 1ms | Ninguna |
| **Crear DID Document W3C** | < 30ms | UUID v4 |
| **Generar claves Ed25519 + ML-DSA-65** | < 100ms | UUID v4 |

**Sincronización:** Las 3 actividades deben completar antes de salir del estado.

### 9.3. Concurrencia en Persisting

El estado `Persisting` tiene **3 operaciones concurrentes** dentro de una transacción ACID:

| Operación | Tabla | Duración |
|-----------|-------|----------|
| **Insertar equino** | `uma.equinos` | < 20ms |
| **Insertar identificadores** | `uma.identificadores` | < 20ms |
| **Insertar propietario** | `uma.propietarios` | < 20ms |

**Sincronización:** Todas deben completar para commit, o todas hacen rollback.

### 9.4. Concurrencia en Sealing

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

## 10. Historias y Checkpoints

### 10.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **ExternalVerification** | Deep History | Recovery tras timeout de SENASA/Stud Book |
| **Sealing** | Deep History | Recovery tras fallo de KIZUSHI |
| **EventPending** | Shallow History | Recovery tras fallo de retry |

### 10.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `ValidatingInput` | Datos validados | Re-validar no necesario |
| **CP-02** | After `CheckingUniqueness` | Unicidad verificada | Re-verificar no necesario |
| **CP-03** | After `GeneratingIdentity` | DID generado | Re-generar no necesario |
| **CP-04** | After `Persisting` | Equino persistido | Rollback si falla sellado |
| **CP-05** | After `EmittingEvent` | Evento emitido | Re-emitir no necesario |
| **CP-06** | After `Sealing` | Evento sellado | Re-sellar no necesario |

### 10.3. Estrategia de Recovery

```plantuml
@startuml UC01_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar último checkpoint;

if (¿Checkpoint disponible?) then (Sí)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-04 o posterior?) then (Sí)
        :Equino ya persistido;
        :Verificar si necesita re-sellado;
    else (No)
        :Reanudar desde checkpoint;
    endif
else (No)
    :Reiniciar desde Idle;
    :Actor debe re-iniciar registro;
endif

:Continuar flujo normal;

stop

@enduml
```

---

## 11. Máquina de Estados del Equino (Vista Global desde UC01)

### 11.1. Diagrama de Estados del Equino

```plantuml
@startuml UC01_Equino_Global_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados Global del Equino — Vista desde UC01 (疾風)

[*] --> Activo : "UC01: Registrar Equino Identificado\n(con identificadores completos)"

[*] --> NN : "UC02: Registrar Equino NN\n(sin identificadores)"

NN --> Activo : "UC03: Regularizar Identidad\n(con microchip/UELN)"

Activo --> En_Rescate : "UC18: Transición a Rescate"
Activo --> Retirado : "UC18: Transición a Retiro"
Activo --> Fallecido : "UC18: Fallecimiento Natural"

En_Rescate --> En_Rehabilitacion : "UC18"
En_Rescate --> Fallecido : "UC18"

En_Rehabilitacion --> Activo : "UC18"
En_Rehabilitacion --> Adoptado : "UC18"
En_Rehabilitacion --> Retirado : "UC18"
En_Rehabilitacion --> Fallecido : "UC18"

Adoptado --> Activo : "UC18 (retorno)"
Adoptado --> Fallecido : "UC18"

Retirado --> Fallecido : "UC18"

Fallecido --> [*] : "Estado final"

note right of Activo
  **UC01 crea el equino aquí**
  Este es el estado inicial
  para el 95% de los casos
  de UC01
end note

note left of NN
  **UC02 crea el equino aquí**
  UC01 NO crea equinos en estado NN
  (excepto casos especiales)
end note

@enduml
```

### 11.2. Transiciones Gestionadas por UC01

| Transición | UC Responsable | Frecuencia en UC01 |
|------------|----------------|-------------------|
| **[*] → Activo** | UC01 | 95% de los casos |
| **[*] → NN** | UC02 | 0% (no gestionado por UC01) |
| **NN → Activo** | UC03 | 5% (regularización) |
| **Activo → En_Rescate** | UC18 | 0% (no gestionado por UC01) |
| **Activo → Retirado** | UC18 | 0% (no gestionado por UC01) |
| **Activo → Fallecido** | UC18 | 0% (no gestionado por UC01) |

### 11.3. Invariantes de la Máquina Global

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-GLOBAL-001** | Estado inicial válido | Todo equino debe empezar en Activo o NN | `estadoVital in [Activo, NN]` |
| **INV-GLOBAL-002** | Transiciones válidas | Solo transiciones permitidas por la máquina | `EstadoVitalTransiciones.esValida()` |
| **INV-GLOBAL-003** | Fallecido es final | No hay transiciones salientes de Fallecido | `estadoVital != Fallecido → tiene transiciones` |
| **INV-GLOBAL-004** | Historial completo | Todas las transiciones quedan registradas | `historialEstados.length >= 1` |

---

## 12. Matriz de Estados vs. Actividades

### 12.1. Mapeo Completo

| Estado UC01 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Iniciar registro | — |
| **Authenticating** | Validar autenticación (SHUGO KAGI) | < 10ms |
| **Authorizing** | Validar permisos (SHUGO TORII) | < 50ms |
| **ValidatingInput** | Validar formato de datos | < 5ms |
| **CheckingUniqueness** | Verificar unicidad global | < 20ms |
| **DetectingDuplicates** | Detectar duplicados (ML) | < 100ms |
| **ExternalVerification** | Verificar con SENASA + Stud Book | < 2000ms |
| **GeneratingIdentity** | Generar DID + DID Document + claves | < 150ms |
| **Persisting** | Persistir en BD (ACID) | < 50ms |
| **EmittingEvent** | Emitir evento EquinoRegistrado | < 20ms |
| **Sealing** | Sellar con PQC + LTV en KIZUSHI | < 500ms |
| **Completed** | Retornar 201 + notificar + métricas | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **EventPending** | Buffer + retry | Variable |
| **PendingReview** | Esperar revisión manual | Variable |
| **DLQ** | Intervención manual | Variable |

### 12.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (sin verificaciones externas)** | 450ms | 800ms | 1200ms |
| **Happy Path (con verificaciones externas)** | 2450ms | 3800ms | 5000ms |
| **Con duplicado fuzzy** | 550ms | 900ms | 1300ms |
| **Con KIZUSHI fallback** | 650ms | 1000ms | 1500ms |
| **Con SENASA timeout** | 2450ms | 3800ms | 5000ms |

---

## 13. Matriz de Estados vs. Requisitos

### 13.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-056 | 1.3% |
| **Authenticating** | RF-056 | 1.3% |
| **Authorizing** | RF-057 | 1.3% |
| **ValidatingInput** | RF-001 a RF-010 | 12.8% |
| **CheckingUniqueness** | RF-011, RF-012, RF-015 | 3.8% |
| **DetectingDuplicates** | RF-014, RF-016 | 2.6% |
| **ExternalVerification** | RF-069 | 1.3% |
| **GeneratingIdentity** | RF-018 a RF-022 | 6.4% |
| **Persisting** | RF-023 a RF-032 | 12.8% |
| **EmittingEvent** | RF-033 a RF-040 | 10.3% |
| **Sealing** | RF-041 a RF-047 | 9.0% |
| **Completed** | RF-048 a RF-059, POST-07, POST-09 | 19.2% |
| **Failed** | RF-053 a RF-059 | 9.0% |
| **EventPending** | RF-040, RF-070 | 2.6% |
| **PendingReview** | RF-016 | 1.3% |
| **DLQ** | RF-040 | 1.3% |
| **TOTAL** | **78 RFs** | **100%** |

### 13.2. Cobertura de Requisitos No Funcionales

| Estado | RNFs Cubiertos | % Cobertura |
|--------|----------------|-------------|
| **Authenticating** | RNF-029 | 1.6% |
| **Authorizing** | RNF-030 | 1.6% |
| **ValidatingInput** | RNF-031 | 1.6% |
| **CheckingUniqueness** | RNF-017 | 1.6% |
| **DetectingDuplicates** | RNF-018 | 1.6% |
| **ExternalVerification** | RNF-017, RNF-018 | 3.1% |
| **GeneratingIdentity** | RNF-021 | 1.6% |
| **Persisting** | RNF-014, RNF-032 | 3.1% |
| **EmittingEvent** | RNF-018 | 1.6% |
| **Sealing** | RNF-062 | 1.6% |
| **Completed** | RNF-001 a RNF-003, RNF-019, RNF-034, RNF-053 | 12.5% |
| **Failed** | RNF-016 | 1.6% |
| **EventPending** | RNF-019 | 1.6% |
| **DLQ** | RNF-019 | 1.6% |
| **TOTAL** | **64 RNFs** | **100%** |

### 13.3. Trazabilidad Completa

| Estado | RFs | RNFs | Reglas de Negocio | APIs | Eventos | Tests |
|--------|-----|------|-------------------|------|---------|-------|
| **Idle** | RF-056 | RNF-029 | — | — | — | UMA-01-T-S-01 |
| **Authenticating** | RF-056 | RNF-029 | — | SHUGO KAGI | — | UMA-01-T-S-01 |
| **Authorizing** | RF-057 | RNF-030 | — | SHUGO TORII | — | UMA-01-T-S-02 |
| **ValidatingInput** | RF-001 a RF-010 | RNF-031 | BR-UMA-001 a BR-UMA-010 | POST /v1/equinos | — | UMA-01-T-U-01 a 10 |
| **CheckingUniqueness** | RF-011, RF-012, RF-015 | RNF-017 | BR-UMA-002, BR-UMA-007 | — | — | UMA-01-T-I-03, 04 |
| **DetectingDuplicates** | RF-014, RF-016 | RNF-018 | — | ML Service | — | UMA-01-T-I-11 |
| **ExternalVerification** | RF-069 | RNF-017, RNF-018 | — | SENASA, Stud Book | — | UMA-01-T-I-12, 13 |
| **GeneratingIdentity** | RF-018 a RF-022 | RNF-021 | — | DID Resolver | — | UMA-01-T-U-08 |
| **Persisting** | RF-023 a RF-032 | RNF-014, RNF-032 | BR-UMA-026 | — | — | UMA-01-T-I-01, 02 |
| **EmittingEvent** | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegistrado | UMA-01-T-I-08 |
| **Sealing** | RF-041 a RF-047 | RNF-062 | — | KIZUSHI | EventSealed | UMA-01-T-I-10 |
| **Completed** | RF-048 a RF-059, POST-07, POST-09 | RNF-001 a RNF-003, RNF-019, RNF-034, RNF-053 | — | POST /v1/equinos | — | UMA-01-T-E-01 |
| **Failed** | RF-053 a RF-059 | RNF-016 | — | — | — | UMA-01-T-S-01 a 05 |
| **EventPending** | RF-040, RF-070 | RNF-019 | — | KIZUSHI | — | UMA-01-T-I-14 |
| **PendingReview** | RF-016 | — | — | — | — | UMA-01-T-I-11 |
| **DLQ** | RF-040 | RNF-019 | — | KIZUSHI | — | UMA-01-T-I-15 |

---

## 14. Consideraciones de Concurrencia y Race Conditions

### 14.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble registro con mismo microchip | Dos coordinadores registran simultáneamente | Database constraint `UNIQUE(microchip)` + transaction isolation |
| **RC-002** | Doble registro con mismo UELN | Dos coordinadores registran simultáneamente | Database constraint `UNIQUE(ueln)` |
| **RC-003** | Doble generación de DID | Colisión de UUID v4 (extremadamente rara) | Retry con nuevo UUID |
| **RC-004** | Doble persistencia de propietario | Dos requests simultáneos | Constraint `UNIQUE(equino_id) WHERE activo = true` |
| **RC-005** | Doble emisión de evento | Retry de Kafka producer | Idempotency key en evento |

### 14.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001, RC-002, RC-004 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-003 | `version` field en Equino |
| **Idempotency Keys** | RC-005 | `idempotency_key` en eventos |
| **Distributed Locks** | RC-001, RC-002 | Redis lock (opcional, para alta concurrencia) |
| **Transaction Isolation** | Todos | READ COMMITTED + SERIALIZABLE para operaciones críticas |

### 14.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC01_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados (疾風)

state "CheckingUniqueness" as Checking {
    state "Verificando Microchip" as Microchip
    state "Verificando UELN" as UELN
    state "Verificando DID" as DID

    [*] --> Microchip
    [*] --> UELN

    Microchip --> DID : [microchip único]
    UELN --> DID : [UELN único]
    DID --> [*] : [DID único]

    Microchip --> [*] : [microchip duplicado]
    UELN --> [*] : [UELN duplicado]
    DID --> [*] : [DID duplicado]
}

state "Persisting" as Persisting {
    state "Insertando Equino" as Equino
    state "Insertando Identificadores" as Identificadores
    state "Insertando Propietario" as Propietario
    state "Rollback" as Rollback

    [*] --> Equino

    Equino --> Identificadores : [equino insertado]
    Identificadores --> Propietario : [identificadores insertados]
    Propietario --> [*] : [propietario insertado]

    Equino --> Rollback : [error]
    Identificadores --> Rollback : [error]
    Propietario --> Rollback : [error]

    Rollback --> [*]
}

note right of Checking
  **Verificación en paralelo:**
  Microchip y UELN se verifican
  simultáneamente para reducir
  latencia total
end note

note right of Persisting
  **Transacción ACID:**
  Todas las operaciones deben
  completar o todas hacen rollback
end note

@enduml
```

---

## 15. Consideraciones de Performance

### 15.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **Authenticating** | 5ms | 10ms | 20ms | < 10ms | 500ms |
| **Authorizing** | 20ms | 40ms | 50ms | < 50ms | 500ms |
| **ValidatingInput** | 2ms | 5ms | 10ms | < 5ms | 100ms |
| **CheckingUniqueness** | 10ms | 15ms | 20ms | < 20ms | 500ms |
| **DetectingDuplicates** | 50ms | 80ms | 100ms | < 100ms | 500ms |
| **ExternalVerification** | 1500ms | 1800ms | 2000ms | < 2000ms | 5000ms |
| **GeneratingIdentity** | 100ms | 130ms | 150ms | < 150ms | 500ms |
| **Persisting** | 30ms | 45ms | 50ms | < 50ms | 1000ms |
| **EmittingEvent** | 10ms | 15ms | 20ms | < 20ms | 1000ms |
| **Sealing** | 300ms | 450ms | 500ms | < 500ms | 2000ms |
| **Completed** | 50ms | 80ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 10ms | 20ms | < 20ms | — |
| **EventPending** | 1000ms | 2000ms | 3000ms | < 3000ms | 10000ms |
| **PendingReview** | Variable | Variable | Variable | — | 7 días |
| **DLQ** | — | — | — | — | — |

### 15.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Cache de autenticación** | Authenticating | -80% latencia | SHUGO token cache (5 min TTL) |
| **Verificación en paralelo** | ExternalVerification | -50% latencia | Fork/join de SENASA + Stud Book |
| **Generación en paralelo** | GeneratingIdentity | -30% latencia | UUID + DID + claves en paralelo |
| **Persistencia en paralelo** | Persisting | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | EmittingEvent | No bloquea | Kafka producer async |
| **Sellado asíncrono** | Sealing | No bloquea | Buffer + retry si KIZUSHI falla |
| **Batch de métricas** | Completed | -90% overhead | Batch de 100 métricas cada 1s |

### 15.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **PQC signing** | Sealing | ML-DSA-65 es lento | Hybrid signatures + async | Crypto Lead |
| **ML duplicate detection** | DetectingDuplicates | Modelo pesado | Caching + async | ML Engineer |
| **SENASA/Stud Book APIs** | ExternalVerification | Latencia externa | Circuit breaker + fallback | Integration Lead |
| **KIZUSHI WORM storage** | Sealing | I/O intensivo | Buffer + batch writes | SRE Lead |
| **Database writes** | Persisting | Múltiples inserts | Batch insert + connection pooling | DBA Lead |

---

## 16. Trazabilidad

### 16.1. Trazabilidad hacia Atrás

| Elemento de la Máquina de Estados | Origen |
|-----------------------------------|--------|
| **Estados** | `03_Activity_Diagram.md` (actividades) |
| **Transiciones** | `01_Requirements_Specification.md` (flujos) |
| **Guardas** | `03_Business_Rules_Catalog.md` (reglas) |
| **Efectos** | `07_Domain_Events_Contract.md` (eventos) |
| **Entry/Exit Actions** | `09_NFR_and_Performance_Targets.md` (SLAs) |

### 16.2. Trazabilidad hacia Adelante

| Elemento de la Máquina de Estados | Destino |
|-----------------------------------|---------|
| **Estados** | `08_Final_Class_Design.md` (implementación) |
| **Transiciones** | `07_Sequence_Diagram.md` (interacciones) |
| **Guardas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Efectos** | `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Entry/Exit Actions** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 16.3. Matriz de Trazabilidad de Estados

| Estado | Actividades (03) | RFs (01) | RNFs (01) | Reglas (03) | APIs (06) | Eventos (07) | Tests (13) |
|--------|------------------|----------|-----------|-------------|-----------|--------------|------------|
| **Idle** | Iniciar registro | RF-056 | RNF-029 | — | — | — | UMA-01-T-S-01 |
| **Authenticating** | Validar autenticación | RF-056 | RNF-029 | — | SHUGO KAGI | — | UMA-01-T-S-01 |
| **Authorizing** | Validar permisos | RF-057 | RNF-030 | — | SHUGO TORII | — | UMA-01-T-S-02 |
| **ValidatingInput** | Validar formato | RF-001 a RF-010 | RNF-031 | BR-UMA-001 a BR-UMA-010 | POST /v1/equinos | — | UMA-01-T-U-01 a 10 |
| **CheckingUniqueness** | Verificar unicidad | RF-011, RF-012, RF-015 | RNF-017 | BR-UMA-002, BR-UMA-007 | — | — | UMA-01-T-I-03, 04 |
| **DetectingDuplicates** | Detectar duplicados ML | RF-014, RF-016 | RNF-018 | — | ML Service | — | UMA-01-T-I-11 |
| **ExternalVerification** | Verificar externos | RF-069 | RNF-017, RNF-018 | — | SENASA, Stud Book | — | UMA-01-T-I-12, 13 |
| **GeneratingIdentity** | Generar DID | RF-018 a RF-022 | RNF-021 | — | DID Resolver | — | UMA-01-T-U-08 |
| **Persisting** | Persistir en BD | RF-023 a RF-032 | RNF-014, RNF-032 | BR-UMA-026 | — | — | UMA-01-T-I-01, 02 |
| **EmittingEvent** | Emitir evento | RF-033 a RF-040 | RNF-018 | — | Kafka | EquinoRegistrado | UMA-01-T-I-08 |
| **Sealing** | Sellar PQC + LTV | RF-041 a RF-047 | RNF-062 | — | KIZUSHI | EventSealed | UMA-01-T-I-10 |
| **Completed** | Retornar 201 | RF-048 a RF-059, POST-07, POST-09 | RNF-001 a RNF-003, RNF-019, RNF-034, RNF-053 | — | POST /v1/equinos | — | UMA-01-T-E-01 |
| **Failed** | Retornar error | RF-053 a RF-059 | RNF-016 | — | — | — | UMA-01-T-S-01 a 05 |
| **EventPending** | Buffer + retry | RF-040, RF-070 | RNF-019 | — | KIZUSHI | — | UMA-01-T-I-14 |
| **PendingReview** | Esperar revisión | RF-016 | — | — | — | — | UMA-01-T-I-11 |
| **DLQ** | Intervención manual | RF-040 | RNF-019 | — | KIZUSHI | — | UMA-01-T-I-15 |

---

## 17. ADRs de la Máquina de Estados

### 17.1. ADR-SM-UC01-001: Máquina de Estados del Proceso vs. Máquina Global del Equino

- **Estado**: ✅ Accepted
- **Contexto:** El UC01 tiene dos perspectivas de estados: el proceso interno de registro y el estado global del equino creado.
- **Decisión:** Modelar dos máquinas de estados separadas pero relacionadas: una para el proceso de registro (13 estados) y otra para el ciclo de vida del equino (7 estados, referenciada desde `02_Equine_Lifecycle_State_Model.md`).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de la máquina global
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre ambas

### 17.2. ADR-SM-UC01-002: Estados Compuestos para Validaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de entrada, unicidad y verificaciones externas son procesos complejos con múltiples sub-pasos.
- **Decisión:** Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias:**
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 17.3. ADR-SM-UC01-003: Regiones Ortogonales para Verificaciones Externas en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las verificaciones con SENASA y Stud Book son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar regiones ortogonales en el estado `ExternalVerification` para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reducción de latencia (-50% en verificaciones externas)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 17.4. ADR-SM-UC01-004: History States para Recovery de Fallos Transitorios

- **Estado**: ✅ Accepted
- **Contexto:** Fallos transitorios en KIZUSHI o APIs externas no deben requerir reinicio completo del registro.
- **Decisión:** Usar History States (deep history) en estados críticos para permitir recovery sin perder progreso.
- **Consecuencias:**
  - ✅ Mejor experiencia de usuario (no reiniciar desde cero)
  - ✅ Reducción de tiempo de recovery
  - ✅ Resiliencia ante fallos transitorios
  - ⚠️ Complejidad de implementación de checkpoints
  - ⚠️ Requiere storage de estado histórico
  - ⚠️ Posible inconsistencia si checkpoint está corrupto

### 17.5. ADR-SM-UC01-005: Estados de Fallo Explícitos (Failed, EventPending, PendingReview, DLQ)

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

---

## 18. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-001** | Deadlock en regiones ortogonales | 2 | 5 | 10 | Timeouts explícitos + circuit breakers | Architect |
| **RISK-SM-002** | History state corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SM-003** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |
| **RISK-SM-004** | Estado huérfano no alcanzable | 1 | 3 | 3 | Validación automática en CI/CD | Tech Lead |
| **RISK-SM-005** | Performance degradation en estado Sealing | 3 | 4 | 12 | Async sealing + buffer + retry | Crypto Lead |

---

## 19. Referencias Cruzadas

### 19.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `03_Activity_Diagram.md` | Flujos de control |
| `04_Initial_Domain_Model.md` | Entidades y VOs |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 19.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `02_Equine_Lifecycle_State_Model.md` | Máquina de estados global del equino |
| `09_Cryptographic_Standards.md` | PQC + LTV en estado Sealing |
| `10_AI_Ethics_Standards.md` | ML en estado DetectingDuplicates |
| `11_Privacy_Framework.md` | Privacidad en estados |

### 19.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Extensiones de UML |
| **SCXML** | W3C | https://www.w3.org/TR/scxml/ | State Chart XML |
| **XState** | David Khourshid | https://xstate.js.org/ | State machines en JS |
| **Akka FSM** | Lightbend | https://doc.akka.io/ | FSM en Scala/Java |

### 19.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado de máquina |

---

## 20. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la máquina de estados con 2 máquinas (proceso + equino global), 13 estados del proceso, 7 estados del equino, 28 transiciones con guardas y efectos, 3 estados compuestos con sub-máquinas, 2 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia y performance, 5 ADRs y 5 riesgos |

---

## 21. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados del Equino Global en PlantUML (source code)
- **Anexo D:** Matriz de Estados vs. Actividades (CSV)
- **Anexo E:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo F:** Tabla Completa de Transiciones (CSV)
- **Anexo G:** Performance Benchmarks por Estado
- **Anexo H:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo I:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo J:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo K:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo L:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico del registro en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-01. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>