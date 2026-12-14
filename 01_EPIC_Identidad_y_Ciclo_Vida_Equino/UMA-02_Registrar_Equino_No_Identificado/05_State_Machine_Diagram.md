# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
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
- [5. Máquina de Estados del Proceso de Registro (UC02)](#5-máquina-de-estados-del-proceso-de-registro-uc02)
- [6. Descripción Detallada de Estados](#6-descripción-detallada-de-estados)
- [7. Descripción Detallada de Transiciones](#7-descripción-detallada-de-transiciones)
- [8. Estados Compuestos y Sub-Máquinas](#8-estados-compuestos-y-sub-máquinas)
- [9. Regiones Ortogonales (Concurrencia)](#9-regiones-ortogonales-concurrencia)
- [10. Historias y Checkpoints](#10-historias-y-checkpoints)
- [11. Máquina de Estados del EquinoNN (Vista Global desde UC02)](#11-máquina-de-estados-del-equinonn-vista-global-desde-uc02)
- [12. Matriz de Estados vs. Actividades](#12-matriz-de-estados-vs-actividades)
- [13. Matriz de Estados vs. Requisitos](#13-matriz-de-estados-vs-requisitos)
- [14. Consideraciones de Concurrencia y Race Conditions](#14-consideraciones-de-concurrencia-y-race-conditions)
- [15. Consideraciones de Performance](#15-consideraciones-de-performance)
- [16. Consideraciones Offline-First (KIDŌ)](#16-consideraciones-offline-first-kidō)
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs de la Máquina de Estados](#18-adrs-de-la-máquina-de-estados)
- [19. Riesgos Específicos](#19-riesgos-específicos)
- [20. Referencias Cruzadas](#20-referencias-cruzadas)
- [21. Historial de Cambios](#21-historial-de-cambios)
- [22. Anexos](#22-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-02: Registrar Equino No Identificado (NN)** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de registro NN** como el **ciclo de vida inicial del equino NN** creado.

### 1.2. Doble Perspectiva

Este documento aborda **dos máquinas de estados complementarias**:

1. **Máquina de Estados del Proceso de Registro (UC02)**: Modela el flujo interno del caso de uso, desde que el actor inicia el registro hasta que el equino NN está completamente registrado y sellado. Esta máquina tiene estados como `Idle`, `CapturandoFoto`, `ValidandoDatos`, `GenerandoIdentidad`, `Persistiendo`, `Sellando`, `ProgramandoAlertas`, `Completed`, `Failed`.

2. **Máquina de Estados del EquinoNN (Vista Global)**: Modela cómo el UC02 interactúa con la máquina de estados global del equino definida en `02_Equine_Lifecycle_State_Model.md`. El UC02 crea el equino en estado `NN`, que es el punto de partida de su ciclo de vida, con transiciones especiales hacia `Activo` (via regularización UMA-03) o `Fallecido`.

### 1.3. Particularidades de UMA-02 vs. UMA-01

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) |
|---------|----------------------|-------------|
| **Estado inicial** | `Activo` | `NN` |
| **Estados del proceso** | 13 | 15 (+ CapturandoFoto, ProgramandoAlertas) |
| **Transiciones** | 28 | 32 (+ offline, sync, alerts) |
| **Estados compuestos** | 3 | 4 (+ OfflineSync) |
| **Regiones ortogonales** | 2 | 3 (+ Alertas) |
| **Offline-first** | No | Sí (KIDŌ) |
| **Foto obligatoria** | No | Sí |
| **Deadline** | No | Sí (90 días) |
| **Alertas escalonadas** | No | Sí (4 alertas) |
| **Legal Hold** | Opcional | Automático si hay denuncia |

### 1.4. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC02
2. **Documentar estados y transiciones** del proceso de registro NN
3. **Especificar guardas y efectos** de cada transición
4. **Integrar con la máquina global** del ciclo de vida del equino
5. **Identificar estados compuestos** y regiones ortogonales
6. **Modelar concurrencia** con regiones ortogonales (foto + datos + ubicación)
7. **Servir como contrato** entre negocio, desarrollo y QA
8. **Facilitar la trazabilidad** desde requisitos hasta implementación
9. **Servir de base** para el diagrama de secuencia y robustez
10. **Identificar puntos de fallo** y estrategias de recovery
11. **Modelar offline-first** con estados de sync
12. **Modelar alertas escalonadas** para deadline de regularización

### 1.5. Alcance

Este documento cubre:

- ✅ **2 máquinas de estados**: Proceso de Registro + EquinoNN (vista global)
- ✅ **15 estados** en la máquina del proceso de registro
- ✅ **7 estados** en la máquina global del equino NN (referenciados)
- ✅ **32+ transiciones** con guardas y efectos documentados
- ✅ **4 estados compuestos** con sub-máquinas
- ✅ **3 regiones ortogonales** para concurrencia
- ✅ **Historias y checkpoints** para recovery
- ✅ **Matrices de trazabilidad** completas
- ✅ **Consideraciones de concurrencia** y race conditions
- ✅ **Consideraciones de performance** por estado
- ✅ **Consideraciones offline-first** con KIDŌ
- ✅ **3 ADRs** específicos de la máquina de estados
- ✅ **5 riesgos** específicos

### 1.6. No Alcance

- ❌ Máquina de estados completa del EPIC (→ `02_Equine_Lifecycle_State_Model.md`)
- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)

### 1.7. Relación con Otros Documentos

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

| Elemento | Notación UML | Uso en UC02 |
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

| Concepto | Descripción | Aplicación en UC02 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `CapturandoFoto` con sub-estados |
| **Orthogonal Regions** | Concurrencia explícita | Foto + Datos + Ubicación en paralelo |
| **History States** | Memoria de estado anterior | Recovery tras fallo de KIZUSHI |
| **Deferred Events** | Eventos pospuestos | Eventos de alertas programadas |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones de progreso |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC02-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC02-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC02-3** | **Reachability** | Todos los estados alcanzables desde initial |
| **SM-UC02-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC02-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC02-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC02-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC02-8** | **Entry/Exit Actions** | Acciones de entrada/salida explícitas |
| **SM-UC02-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC02-10** | **Traceability** | Cada estado trazable a requisitos |
| **SM-UC02-11** | **Offline-First Awareness** | Estados de sync modelados |
| **SM-UC02-12** | **Alert Scheduling** | Estados de alertas programadas |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `CapturandoFoto` |
| **Transición** | verbo + sustantivo | `capturarFoto` |
| **Evento** | sustantivo + verbo en pasado | `fotoCapturada` |
| **Guarda** | expresión booleana | `[foto válida]` |
| **Efecto** | verbo en infinitivo | `/ generar DID provisional` |
| **Entry Action** | `entry / inicializar` | `entry / iniciar timer` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear progreso` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Estados de captura de datos | `CapturandoFoto`, `IngresandoDatos` |
| **🟢 Verde** | Estados de éxito | `Completed`, `Synced` |
| **🟠 Naranja** | Estados de espera/retry | `WaitingForConnectivity`, `Retrying` |
| **🔴 Rojo** | Estados de fallo | `Failed`, `Rejected` |
| **🟣 Morado** | Estados de persistencia | `Persisting`, `Sealing` |
| **🟡 Amarillo** | Estados de alertas | `AlertasProgramadas`, `DeadlinePending` |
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

### 3.4. Anotaciones de Modo Offline

Cada estado incluye:

```
[OFFLINE: yes/no] [SYNC: immediate/deferred]
```

---

## 4. Contexto: Relación con la Máquina de Estados Global del EPIC

### 4.1. Posición del UC02 en la Máquina Global

El UC02 es el **punto de entrada alternativo** del ciclo de vida del equino. Crea el equino en estado `NN` (No Identificado), que es el estado inicial para equinos rescatados sin documentación.

```plantuml
@startuml UC02_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC02 en la Máquina de Estados Global (疾風)

[*] --> NN : "UC02: Registrar Equino NN\n(Punto de entrada alternativo)"

NN --> Activo : "UC03: Regularizar Identidad\n(con microchip/UELN)"
NN --> Fallecido : "UC18: Fallecimiento\n(sin regularizar)"

Activo --> En_Rescate : "UC18: Transición a Rescate"
Activo --> Retirado : "UC18: Transición a Retiro"
Activo --> Fallecido : "UC18: Fallecimiento"

En_Rescate --> En_Rehabilitacion : "UC18"
En_Rehabilitacion --> Activo : "UC18"
En_Rehabilitacion --> Adoptado : "UC18"
Adoptado --> Activo : "UC18 (retorno)"
Retirado --> Fallecido : "UC18"
Fallecido --> [*]

note right of NN
  **UC02 crea el equino aquí**
  Este es el estado inicial
  para el 40% de los casos
  (equinos rescatados)
end note

note left of Activo
  **UC01 crea el equino aquí**
  Estado inicial para el 60%
  de los casos (identificados)
end note

@enduml
```

### 4.2. Diferencias entre Máquina de UC02 y Máquina Global

| Aspecto | Máquina de UC02 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de registro (minutos) | Ciclo de vida completo (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a minutos | Años |
| **Actores** | Sistema + actor que registra | Múltiples actores y sistemas |
| **Transiciones** | 32+ | 14 |
| **Estados** | 15 | 7 |
| **Propósito** | Validar creación exitosa | Gestionar ciclo de vida |
| **Offline-first** | Sí (KIDŌ) | No |
| **Alertas** | Sí (deadline) | No |

---

## 5. Máquina de Estados del Proceso de Registro (UC02)

### 5.1. Diagrama Principal

```plantuml
@startuml UC02_State_Machine_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Máquina de Estados del Proceso de Registro — UC02 (疾風)

[*] --> Idle : "Actor inicia registro NN"

state Idle {
    Idle : entry / inicializar contexto
    Idle : do / esperar input del actor
    Idle : exit / validar permisos
}

Idle --> CapturandoFoto : "request recibido\n/ iniciar captura"

state CapturandoFoto {
    CapturandoFoto : entry / activar cámara
    CapturandoFoto : do / guiar encuadre
    CapturandoFoto : exit / validar formato
}

CapturandoFoto --> SanitizandoEXIF : "foto capturada\n/ procesar EXIF"
CapturandoFoto --> Failed : "cámara no disponible\n/ fallback textual"

state SanitizandoEXIF {
    SanitizandoEXIF : entry / cargar librería EXIF
    SanitizandoEXIF : do / eliminar metadatos sensibles
    SanitizandoEXIF : exit / calcular hash SHA-512
}

SanitizandoEXIF --> IngresandoDatos : "EXIF sanitizado\n/ iniciar formulario"
SanitizandoEXIF --> Failed : "sanitización falla\n/ retornar error"

state IngresandoDatos {
    IngresandoDatos : entry / cargar formulario
    IngresandoDatos : do / validar campos en tiempo real
    IngresandoDatos : exit / consolidar datos
}

IngresandoDatos --> ValidandoDescripcion : "datos ingresados\n/ validar descripción"
IngresandoDatos --> Failed : "datos inválidos\n/ retornar 400"

state ValidandoDescripcion {
    ValidandoDescripcion : entry / cargar schema
    ValidandoDescripcion : do / validar sexo, edad, capa
    ValidandoDescripcion : exit / retornar resultado
}

ValidandoDescripcion --> GeneralizandoUbicacion : "descripción válida\n/ procesar ubicación"
ValidandoDescripcion --> Failed : "descripción inválida\n/ retornar 400"

state GeneralizandoUbicacion {
    GeneralizandoUbicacion : entry / obtener GPS o input manual
    GeneralizandoUbicacion : do / generalizar coordenadas
    GeneralizandoUbicacion : exit / validar formato
}

GeneralizandoUbicacion --> ValidandoEquipo : "ubicación generalizada\n/ validar equipo"
GeneralizandoUbicacion --> Failed : "ubicación inválida\n/ retornar 400"

state ValidandoEquipo {
    ValidandoEquipo : entry / consultar HITO
    ValidandoEquipo : do / validar equipo activo
    ValidandoEquipo : exit / retornar resultado
}

ValidandoEquipo --> GenerandoIdentidad : "equipo válido\n/ generar identidad"
ValidandoEquipo --> Failed : "equipo inválido\n/ retornar 400"

state GenerandoIdentidad {
    GenerandoIdentidad : entry / generar UUID v4
    GenerandoIdentidad : do / crear DID provisional
    GenerandoIdentidad : do / generar código caso NN
    GenerandoIdentidad : exit / publicar en resolver
}

GenerandoIdentidad --> CalculandoDeadline : "identidad generada\n/ calcular deadline"
GenerandoIdentidad --> Failed : "generación falla\n/ retornar 500"

state CalculandoDeadline {
    CalculandoDeadline : entry / obtener fecha registro
    CalculandoDeadline : do / sumar 90 días
    CalculandoDeadline : do / calcular 4 alertas
    CalculandoDeadline : exit / programar alertas
}

CalculandoDeadline --> Persistiendo : "deadline calculado\n/ persistir datos"
CalculandoDeadline --> Failed : "cálculo falla\n/ retornar 500"

state Persistiendo {
    Persistiendo : entry / iniciar transacción ACID
    Persistiendo : do / insertar EquinoNN
    Persistiendo : do / insertar FotoReseña
    Persistiendo : do / insertar UbicacionGeneralizada
    Persistiendo : do / insertar EquipoRescate
    Persistiendo : exit / commit transacción
}

Persistiendo --> EmitiendoEvento : "persistencia OK\n/ emitir evento"
Persistiendo --> Failed : "persistencia falla\n/ rollback + 500"

state EmitiendoEvento {
    EmitiendoEvento : entry / crear CloudEvent
    EmitiendoEvento : do / publicar en Kafka
    EmitiendoEvento : exit / confirmar publicación
}

EmitiendoEvento --> Sellando : "evento emitido\n/ sellar con PQC"
EmitiendoEvento --> EventPending : "Kafka falla\n/ buffer + retry"

state Sellando {
    Sellando : entry / calcular SHA-512
    Sellando : do / firmar Ed25519
    Sellando : do / firmar ML-DSA-65
    Sellando : do / obtener timestamp TSA
    Sellando : do / crear LTV Archive
    Sellando : do / almacenar en WORM
    Sellando : exit / retornar referencia
}

Sellando --> ProgramandoAlertas : "sellado OK\n/ programar alertas"
Sellando --> EventPending : "KIZUSHI falla\n/ buffer + retry"

state ProgramandoAlertas {
    ProgramandoAlertas : entry / crear 4 alertas
    ProgramandoAlertas : do / programar en scheduler
    ProgramandoAlertas : do / notificar a NOTIFY
    ProgramandoAlertas : exit / confirmar programación
}

ProgramandoAlertas --> Completed : "alertas programadas\n/ retornar 201"
ProgramandoAlertas --> Failed : "programación falla\n/ alertar SRE"

state Completed {
    Completed : entry / retornar 201/202
    Completed : do / notificar a actor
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

state EventPending {
    EventPending : entry / bufferizar evento
    EventPending : do / retry con backoff
    EventPending : exit / alertar SRE
}

EventPending --> Completed : "retry exitoso\n/ retornar 202"
EventPending --> DLQ : "3 retries fallan\n/ enviar a DLQ"

state DLQ {
    DLQ : entry / enviar a Dead Letter Queue
    DLQ : do / alertar a SRE
    DLQ : exit / esperar intervención manual
}

DLQ --> [*] : "requiere intervención"

note right of Sellando
  **Estado Crítico:**
  - Hash SHA-512
  - Firma Ed25519 + ML-DSA-65
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  - WORM Storage
  Duración: ~500ms
end note

note right of Persistiendo
  **Transacción ACID:**
  - EquinoNN
  - FotoReseña
  - UbicacionGeneralizada
  - EquipoRescate
  Duración: ~50ms
end note

note right of ProgramandoAlertas
  **4 Alertas Escalonadas:**
  - 30 días antes
  - 7 días antes
  - En deadline
  - 7 días después
  Duración: ~200ms
end note

@enduml
```

### 5.2. Resumen de la Máquina de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 15 |
| **Estados simples** | 11 |
| **Estados compuestos** | 4 (CapturandoFoto, IngresandoDatos, ValidandoDescripcion, GeneralizandoUbicacion) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 32 |
| **Transiciones con guardas** | 18 |
| **Transiciones con efectos** | 32 |
| **Entry actions** | 15 |
| **Exit actions** | 15 |
| **Do activities** | 22 |
| **Regiones ortogonales** | 3 |
| **Duración total estimada (p50)** | < 800ms |
| **Duración total estimada (p95)** | < 1500ms |

---

## 6. Descripción Detallada de Estados

### 6.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir el request de registro NN |
| **Entry Action** | `inicializar contexto de registro` |
| **Do Activity** | `esperar input del actor` |
| **Exit Action** | `validar permisos del actor` |
| **SLA** | — |
| **Timeout** | 30 minutos (session timeout) |
| **RFs Relacionados** | RF-056, RF-057 |
| **RNFs Relacionados** | RNF-031, RNF-032 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-001 | `request recibido` | `[token válido]` | `/ validar permisos` | CapturandoFoto |
| T-002 | `session timeout` | — | `/ limpiar contexto` | Failed |

---

### 6.2. Estado: CapturandoFoto (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-002` |
| **Nombre** | CapturandoFoto |
| **Tipo** | Estado compuesto |
| **Descripción** | Captura de foto de reseña gráfica obligatoria |
| **Entry Action** | `activar cámara del dispositivo` |
| **Do Activity** | `mostrar guía de encuadre` |
| **Exit Action** | `validar formato y tamaño` |
| **SLA** | < 500ms |
| **Timeout** | 60 segundos |
| **RFs Relacionados** | RF-001 a RF-008 |
| **RNFs Relacionados** | RNF-040 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `ActivandoCamara` | Inicializar cámara del dispositivo | → `GuiandoEncuadre` |
| `GuiandoEncuadre` | Mostrar overlay de guía | → `Capturando` |
| `Capturando` | Tomar foto | → `ValidandoFormato` |
| `ValidandoFormato` | Validar JPG/PNG, < 10MB | → `SanitizandoEXIF` o `Reintentando` |
| `Reintentando` | Solicitar nueva foto | → `GuiandoEncuadre` |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-003 | `foto válida` | `[formato OK AND tamaño < 10MB]` | `/ iniciar sanitización` | SanitizandoEXIF |
| T-004 | `foto inválida` | `[formato OR tamaño inválido]` | `/ solicitar reintento` | CapturandoFoto (Reintentando) |
| T-005 | `cámara no disponible` | `[device.camera == null]` | `/ activar fallback textual` | Failed |

---

### 6.3. Estado: SanitizandoEXIF

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-003` |
| **Nombre** | SanitizandoEXIF |
| **Tipo** | Estado simple |
| **Descripción** | Eliminación de metadatos EXIF sensibles de la foto |
| **Entry Action** | `cargar librería de procesamiento EXIF` |
| **Do Activity** | `eliminar GPS, dispositivo, fecha exacta` |
| **Exit Action** | `calcular hash SHA-512 de foto sanitizada` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-004 |
| **RNFs Relacionados** | RNF-040 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-006 | `EXIF sanitizado` | `[sanitización exitosa]` | `/ iniciar formulario` | IngresandoDatos |
| T-007 | `sanitización falla` | `[error en procesamiento]` | `/ retornar error` | Failed |

---

### 6.4. Estado: IngresandoDatos (Compuesto)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-004` |
| **Nombre** | IngresandoDatos |
| **Tipo** | Estado compuesto |
| **Descripción** | Ingreso de descripción física, ubicación, equipo y condición |
| **Entry Action** | `cargar formulario de 4 pasos` |
| **Do Activity** | `validar campos en tiempo real` |
| **Exit Action** | `consolidar datos ingresados` |
| **SLA** | < 2000ms (tiempo de usuario) |
| **Timeout** | 10 minutos |
| **RFs Relacionados** | RF-009 a RF-024 |
| **RNFs Relacionados** | RNF-042 a RNF-052 |

**Sub-Estados:**

| Sub-Estado | Descripción | Transición Salida |
|------------|-------------|-------------------|
| `IngresandoDescripcion` | Sexo, edad, capa, señas | → `IngresandoUbicacion` |
| `IngresandoUbicacion` | Ciudad/región o GPS | → `SeleccionandoEquipo` |
| `SeleccionandoEquipo` | Equipo de rescate | → `IndicandoCondicion` |
| `IndicandoCondicion` | Buena/Regular/Mala/Crítica | → `RevisandoResumen` |
| `RevisandoResumen` | Confirmación final | → [exit] |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-008 | `datos completos` | `[todos los campos válidos]` | `/ iniciar validación` | ValidandoDescripcion |
| T-009 | `datos incompletos` | `[campos obligatorios faltantes]` | `/ solicitar completitud` | IngresandoDatos |
| T-010 | `timeout usuario` | `[> 10 minutos sin actividad]` | `/ guardar borrador` | Failed |

---

### 6.5. Estado: ValidandoDescripcion

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-005` |
| **Nombre** | ValidandoDescripcion |
| **Tipo** | Estado simple |
| **Descripción** | Validación de descripción física contra reglas de negocio |
| **Entry Action** | `cargar reglas de validación` |
| **Do Activity** | `validar sexo, edad, capa, señas` |
| **Exit Action** | `retornar resultado de validación` |
| **SLA** | < 10ms |
| **Timeout** | 100ms |
| **RFs Relacionados** | RF-009 a RF-015 |
| **RNFs Relacionados** | RNF-031 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-011 | `descripción válida` | `[sexo AND edad AND capa válidos]` | `/ iniciar generalización` | GeneralizandoUbicacion |
| T-012 | `descripción inválida` | `[campo inválido]` | `/ retornar errores` | Failed |

---

### 6.6. Estado: GeneralizandoUbicacion

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-006` |
| **Nombre** | GeneralizandoUbicacion |
| **Tipo** | Estado simple |
| **Descripción** | Conversión de coordenadas GPS a ciudad/región generalizada |
| **Entry Action** | `obtener coordenadas o input manual` |
| **Do Activity** | `aplicar algoritmo de generalización` |
| **Exit Action** | `validar formato de ubicación generalizada` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-016, RF-017 |
| **RNFs Relacionados** | RNF-041 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `ubicación generalizada` | `[ciudad AND región AND país]` | `/ validar equipo` | ValidandoEquipo |
| T-014 | `generalización falla` | `[coordenadas inválidas]` | `/ solicitar input manual` | GeneralizandoUbicacion |

---

### 6.7. Estado: ValidandoEquipo

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-007` |
| **Nombre** | ValidandoEquipo |
| **Tipo** | Estado simple |
| **Descripción** | Validación de equipo de rescate con HITO |
| **Entry Action** | `consultar HITO API` |
| **Do Activity** | `verificar equipo activo y miembros` |
| **Exit Action** | `retornar resultado de validación` |
| **SLA** | < 100ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-021, RF-022 |
| **RNFs Relacionados** | RNF-028 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-015 | `equipo válido` | `[equipo existe AND activo]` | `/ generar identidad` | GenerandoIdentidad |
| T-016 | `equipo inválido` | `[equipo no existe OR inactivo]` | `/ retornar error` | Failed |

---

### 6.8. Estado: GenerandoIdentidad

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-008` |
| **Nombre** | GenerandoIdentidad |
| **Tipo** | Estado simple |
| **Descripción** | Generación de DID provisional y código de caso NN |
| **Entry Action** | `generar UUID v4` |
| **Do Activity** | `crear DID provisional did:hayate:nn:{uuid}` |
| **Do Activity** | `generar código NN-YYYY-NNNNN` |
| **Exit Action** | `publicar DID en resolver` |
| **SLA** | < 150ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-025 a RF-031 |
| **RNFs Relacionados** | RNF-021 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-017 | `identidad generada` | `[DID único AND código único]` | `/ calcular deadline` | CalculandoDeadline |
| T-018 | `generación falla` | `[colisión OR error]` | `/ retry hasta 3 veces` | Failed |

---

### 6.9. Estado: CalculandoDeadline

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-009` |
| **Nombre** | CalculandoDeadline |
| **Tipo** | Estado simple |
| **Descripción** | Cálculo de deadline de regularización (90 días) y programación de alertas |
| **Entry Action** | `obtener fecha de registro` |
| **Do Activity** | `sumar 90 días` |
| **Do Activity** | `calcular 4 alertas (30d, 7d, 0d, +7d)` |
| **Exit Action** | `programar alertas en scheduler` |
| **SLA** | < 50ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-032, RF-057 a RF-063 |
| **RNFs Relacionados** | RNF-020 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-019 | `deadline calculado` | `[fecha válida]` | `/ persistir datos` | Persistiendo |
| T-020 | `cálculo falla` | `[fecha inválida]` | `/ retornar error` | Failed |

---

### 6.10. Estado: Persistiendo

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-010` |
| **Nombre** | Persistiendo |
| **Tipo** | Estado simple |
| **Descripción** | Persistencia en base de datos con transacción ACID |
| **Entry Action** | `iniciar transacción ACID` |
| **Do Activity** | `insertar EquinoNN` |
| **Do Activity** | `insertar FotoReseña` |
| **Do Activity** | `insertar UbicacionGeneralizada` |
| **Do Activity** | `insertar EquipoRescate` |
| **Exit Action** | `commit transacción` |
| **SLA** | < 50ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-034 a RF-041 |
| **RNFs Relacionados** | RNF-014, RNF-041 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-021 | `persistencia OK` | `[commit exitoso]` | `/ emitir evento` | EmitiendoEvento |
| T-022 | `persistencia falla` | `[error de BD]` | `/ rollback transacción` | Failed |

---

### 6.11. Estado: EmitiendoEvento

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-011` |
| **Nombre** | EmitiendoEvento |
| **Tipo** | Estado simple |
| **Descripción** | Emisión del evento EquinoNNCreado en Kafka |
| **Entry Action** | `crear CloudEvent 1.0` |
| **Do Activity** | `publicar en topic uma.equinos.nn` |
| **Exit Action** | `confirmar publicación` |
| **SLA** | < 20ms (asíncrono) |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-042 a RF-049 |
| **RNFs Relacionados** | RNF-018 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-023 | `evento emitido` | `[ack de Kafka]` | `/ sellar con PQC` | Sellando |
| T-024 | `Kafka falla` | `[timeout OR error]` | `/ bufferizar localmente` | EventPending |

---

### 6.12. Estado: Sellando

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-012` |
| **Nombre** | Sellando |
| **Tipo** | Estado simple |
| **Descripción** | Sellado criptográfico del evento con PQC + LTV en KIZUSHI |
| **Entry Action** | `calcular hash SHA-512 del evento` |
| **Do Activity** | `firmar con Ed25519` |
| **Do Activity** | `firmar con ML-DSA-65` |
| **Do Activity** | `obtener timestamp RFC 3161 de TSA` |
| **Do Activity** | `crear LTV Archive RFC 3126` |
| **Do Activity** | `almacenar en S3 WORM` |
| **Exit Action** | `retornar ltv_archive_ref` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-050 a RF-056 |
| **RNFs Relacionados** | RNF-068 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-025 | `sellado OK` | `[KIZUSHI confirma]` | `/ programar alertas` | ProgramandoAlertas |
| T-026 | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

### 6.13. Estado: ProgramandoAlertas

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-013` |
| **Nombre** | ProgramandoAlertas |
| **Tipo** | Estado simple |
| **Descripción** | Programación de 4 alertas escalonadas para deadline de regularización |
| **Entry Action** | `crear 4 objetos AlertaRegularizacion` |
| **Do Activity** | `programar en scheduler` |
| **Do Activity** | `notificar a NOTIFY` |
| **Exit Action** | `confirmar programación` |
| **SLA** | < 200ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-057 a RF-063 |
| **RNFs Relacionados** | RNF-020 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-027 | `alertas programadas` | `[4 alertas confirmadas]` | `/ retornar 201` | Completed |
| T-028 | `programación falla` | `[scheduler error]` | `/ alertar SRE` | Failed |

---

### 6.14. Estado: Completed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-014` |
| **Nombre** | Completed |
| **Tipo** | Estado final exitoso |
| **Descripción** | Registro NN completado exitosamente |
| **Entry Action** | `retornar HTTP 201/202` |
| **Do Activity** | `notificar a actor` |
| **Do Activity** | `incrementar métrica equinos_nn_registrados_total` |
| **Do Activity** | `loguear en KIZUSHI audit trail` |
| **Exit Action** | `limpiar contexto de registro` |
| **SLA** | — |
| **Timeout** | — |
| **RFs Relacionados** | RF-064 a RF-075, POST-10 a POST-12 |
| **RNFs Relacionados** | RNF-001 a RNF-003 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-029 | `flujo exitoso` | — | `/ limpiar recursos` | [*] |

---

### 6.15. Estados de Fallo

#### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-015` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Registro fallido con error específico |
| **Entry Action** | `loguear error en KIZUSHI` |
| **Do Activity** | `retornar código HTTP apropiado` |
| **Exit Action** | `limpiar contexto` |

#### EventPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-016` |
| **Nombre** | EventPending |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando sellado |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con exponential backoff (3 intentos)` |
| **Exit Action** | `alertar a SRE si falla` |

#### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC02-017` |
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
| **T-001** | iniciarCaptura | Idle | CapturandoFoto | `request recibido` | `[token válido]` | `/ validar permisos` | RF-056 | RNF-031 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | fotoValida | CapturandoFoto | SanitizandoEXIF | `foto capturada` | `[formato OK AND tamaño < 10MB]` | `/ iniciar sanitización` | RF-001 a RF-003 | RNF-040 |
| **T-004** | fotoInvalida | CapturandoFoto | CapturandoFoto | `foto inválida` | `[formato OR tamaño inválido]` | `/ solicitar reintento` | RF-001 a RF-003 | RNF-040 |
| **T-005** | camaraNoDisponible | CapturandoFoto | Failed | `cámara no disponible` | `[device.camera == null]` | `/ activar fallback` | RF-001 | RNF-040 |
| **T-006** | exifSanitizado | SanitizandoEXIF | IngresandoDatos | `EXIF sanitizado` | `[sanitización exitosa]` | `/ iniciar formulario` | RF-004 | RNF-040 |
| **T-007** | sanitizacionFalla | SanitizandoEXIF | Failed | `sanitización falla` | `[error en procesamiento]` | `/ retornar error` | RF-004 | RNF-040 |
| **T-008** | datosCompletos | IngresandoDatos | ValidandoDescripcion | `datos ingresados` | `[todos los campos válidos]` | `/ iniciar validación` | RF-009 a RF-024 | RNF-042 a RNF-052 |
| **T-009** | datosIncompletos | IngresandoDatos | IngresandoDatos | `datos incompletos` | `[campos obligatorios faltantes]` | `/ solicitar completitud` | RF-009 a RF-024 | RNF-042 a RNF-052 |
| **T-010** | timeoutUsuario | IngresandoDatos | Failed | `timeout usuario` | `[> 10 minutos sin actividad]` | `/ guardar borrador` | — | — |
| **T-011** | descripcionValida | ValidandoDescripcion | GeneralizandoUbicacion | `descripción válida` | `[sexo AND edad AND capa válidos]` | `/ iniciar generalización` | RF-009 a RF-015 | RNF-031 |
| **T-012** | descripcionInvalida | ValidandoDescripcion | Failed | `descripción inválida` | `[campo inválido]` | `/ retornar errores` | RF-009 a RF-015 | RNF-031 |
| **T-013** | ubicacionGeneralizada | GeneralizandoUbicacion | ValidandoEquipo | `ubicación generalizada` | `[ciudad AND región AND país]` | `/ validar equipo` | RF-016, RF-017 | RNF-041 |
| **T-014** | generalizacionFalla | GeneralizandoUbicacion | GeneralizandoUbicacion | `generalización falla` | `[coordenadas inválidas]` | `/ solicitar input manual` | RF-016, RF-017 | RNF-041 |
| **T-015** | equipoValido | ValidandoEquipo | GenerandoIdentidad | `equipo válido` | `[equipo existe AND activo]` | `/ generar identidad` | RF-021, RF-022 | RNF-028 |
| **T-016** | equipoInvalido | ValidandoEquipo | Failed | `equipo inválido` | `[equipo no existe OR inactivo]` | `/ retornar error` | RF-021, RF-022 | RNF-028 |
| **T-017** | identidadGenerada | GenerandoIdentidad | CalculandoDeadline | `identidad generada` | `[DID único AND código único]` | `/ calcular deadline` | RF-025 a RF-031 | RNF-021 |
| **T-018** | generacionFalla | GenerandoIdentidad | Failed | `generación falla` | `[colisión OR error]` | `/ retry hasta 3 veces` | RF-025 a RF-031 | RNF-021 |
| **T-019** | deadlineCalculado | CalculandoDeadline | Persistiendo | `deadline calculado` | `[fecha válida]` | `/ persistir datos` | RF-032, RF-057 a RF-063 | RNF-020 |
| **T-020** | calculoFalla | CalculandoDeadline | Failed | `cálculo falla` | `[fecha inválida]` | `/ retornar error` | RF-032, RF-057 a RF-063 | RNF-020 |
| **T-021** | persistenciaOK | Persistiendo | EmitiendoEvento | `persistencia OK` | `[commit exitoso]` | `/ emitir evento` | RF-034 a RF-041 | RNF-014, RNF-041 |
| **T-022** | persistenciaFalla | Persistiendo | Failed | `persistencia falla` | `[error de BD]` | `/ rollback` | RF-034 a RF-041 | RNF-014, RNF-041 |
| **T-023** | eventoEmitido | EmitiendoEvento | Sellando | `evento emitido` | `[ack de Kafka]` | `/ sellar con PQC` | RF-042 a RF-049 | RNF-018 |
| **T-024** | kafkaFalla | EmitiendoEvento | EventPending | `Kafka falla` | `[timeout OR error]` | `/ bufferizar` | RF-042 a RF-049 | RNF-018 |
| **T-025** | selladoOK | Sellando | ProgramandoAlertas | `sellado OK` | `[KIZUSHI confirma]` | `/ programar alertas` | RF-050 a RF-056 | RNF-068 |
| **T-026** | kizushiFalla | Sellando | EventPending | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-050 a RF-056 | RNF-068 |
| **T-027** | alertasProgramadas | ProgramandoAlertas | Completed | `alertas programadas` | `[4 alertas confirmadas]` | `/ retornar 201` | RF-057 a RF-063 | RNF-020 |
| **T-028** | programacionFalla | ProgramandoAlertas | Failed | `programación falla` | `[scheduler error]` | `/ alertar SRE` | RF-057 a RF-063 | RNF-020 |
| **T-029** | flujoExitoso | Completed | [*] | `flujo exitoso` | — | `/ limpiar recursos` | — | — |
| **T-030** | retryExitoso | EventPending | Completed | `retry exitoso` | `[KIZUSHI confirma]` | `/ retornar 202` | RF-049 | RNF-019 |
| **T-031** | retriesAgotados | EventPending | DLQ | `3 retries fallan` | — | `/ alertar SRE` | RF-049 | RNF-019 |
| **T-032** | intervencionManual | DLQ | Completed | `intervención manual` | `[SRE resuelve]` | `/ procesar evento` | RF-049 | RNF-019 |

### 7.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-002** | Baja | Bajo | Alta | 🔴 Alta |
| **T-003 a T-005** | Media | Medio | Alta | 🔴 Alta |
| **T-006 a T-007** | Media | Medio | Alta | 🔴 Alta |
| **T-008 a T-010** | Media | Medio | Alta | 🟠 Media |
| **T-011 a T-012** | Baja | Bajo | Alta | 🔴 Alta |
| **T-013 a T-014** | Media | Medio | Alta | 🟠 Media |
| **T-015 a T-016** | Baja | Bajo | Media | 🟠 Media |
| **T-017 a T-018** | Alta | Alto | Baja | 🔴 Alta |
| **T-019 a T-020** | Baja | Bajo | Baja | 🟠 Media |
| **T-021 a T-022** | Media | Alto | Baja | 🔴 Alta |
| **T-023 a T-024** | Media | Medio | Baja | 🟠 Media |
| **T-025 a T-026** | Alta | Alto | Baja | 🔴 Alta |
| **T-027 a T-028** | Media | Medio | Baja | 🟠 Media |
| **T-029 a T-032** | Media | Medio | Muy Baja | 🟡 Media |

---

## 8. Estados Compuestos y Sub-Máquinas

### 8.1. Estado Compuesto: CapturandoFoto

```plantuml
@startuml UC02_CapturandoFoto_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: CapturandoFoto (疾風)

[*] --> ActivandoCamara

state ActivandoCamara {
    ActivandoCamara : entry / solicitar permisos de cámara
    ActivandoCamara : do / inicializar dispositivo
    ActivandoCamara : exit / verificar disponibilidad
}

ActivandoCamara --> GuiandoEncuadre : [cámara disponible]
ActivandoCamara --> [*] : [cámara no disponible]

state GuiandoEncuadre {
    GuiandoEncuadre : entry / mostrar overlay de guía
    GuiandoEncuadre : do / detectar rostro/equino
    GuiandoEncuadre : exit / capturar foto
}

GuiandoEncuadre --> Capturando : [encuadre correcto]
GuiandoEncuadre --> GuiandoEncuadre : [encuadre incorrecto]

state Capturando {
    Capturando : entry / capturar imagen
    Capturando : do / procesar en memoria
    Capturando : exit / retornar imagen
}

Capturando --> ValidandoFormato : [foto capturada]

state ValidandoFormato {
    ValidandoFormato : entry / verificar formato
    ValidandoFormato : do / validar JPG/PNG
    ValidandoFormato : do / verificar tamaño menor a 10MB
    ValidandoFormato : exit / retornar resultado
}

ValidandoFormato --> [*] : [formato válido]
ValidandoFormato --> Reintentando : [formato inválido]

state Reintentando {
    Reintentando : entry / mostrar mensaje de error
    Reintentando : do / esperar confirmación
    Reintentando : exit / reiniciar captura
}

Reintentando --> GuiandoEncuadre : [usuario confirma]
Reintentando --> [*] : [usuario cancela]

@enduml
```

### 8.2. Estado Compuesto: IngresandoDatos

```plantuml
@startuml UC02_IngresandoDatos_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: IngresandoDatos (疾風)

[*] --> IngresandoDescripcion

state IngresandoDescripcion {
    IngresandoDescripcion : entry / cargar campos de descripción
    IngresandoDescripcion : do / validar sexo en tiempo real
    IngresandoDescripcion : do / validar edad en tiempo real
    IngresandoDescripcion : exit / consolidar descripción
}

IngresandoDescripcion --> IngresandoUbicacion : [descripción completa]
IngresandoDescripcion --> IngresandoDescripcion : [campos faltantes]

state IngresandoUbicacion {
    IngresandoUbicacion : entry / solicitar ubicación
    IngresandoUbicacion : do / obtener GPS o input manual
    IngresandoUbicacion : exit / validar formato
}

IngresandoUbicacion --> SeleccionandoEquipo : [ubicación válida]
IngresandoUbicacion --> IngresandoUbicacion : [ubicación inválida]

state SeleccionandoEquipo {
    SeleccionandoEquipo : entry / cargar lista de equipos
    SeleccionandoEquipo : do / filtrar equipos activos
    SeleccionandoEquipo : exit / validar selección
}

SeleccionandoEquipo --> IndicandoCondicion : [equipo seleccionado]
SeleccionandoEquipo --> SeleccionandoEquipo : [equipo inválido]

state IndicandoCondicion {
    IndicandoCondicion : entry / mostrar opciones de condición
    IndicandoCondicion : do / validar selección
    IndicandoCondicion : exit / consolidar condición
}

IndicandoCondicion --> RevisandoResumen : [condición válida]
IndicandoCondicion --> IndicandoCondicion : [condición inválida]

state RevisandoResumen {
    RevisandoResumen : entry / mostrar resumen completo
    RevisandoResumen : do / permitir ediciones
    RevisandoResumen : exit / confirmar datos
}

RevisandoResumen --> [*] : [usuario confirma]
RevisandoResumen --> IngresandoDescripcion : [usuario edita]

@enduml
```

### 8.3. Estado Compuesto: ValidandoDescripcion

```plantuml
@startuml UC02_ValidandoDescripcion_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: ValidandoDescripcion (疾風)

[*] --> ValidandoSexo

state ValidandoSexo {
    ValidandoSexo : entry / cargar enum Sexo
    ValidandoSexo : do / verificar valor ingresado
    ValidandoSexo : exit / retornar resultado
}

ValidandoSexo --> ValidandoEdad : [sexo válido]
ValidandoSexo --> [*] : [sexo inválido]

state ValidandoEdad {
    ValidandoEdad : entry / cargar enum EdadAproximada
    ValidandoEdad : do / verificar rango ingresado
    ValidandoEdad : exit / retornar resultado
}

ValidandoEdad --> ValidandoCapa : [edad válida]
ValidandoEdad --> [*] : [edad inválida]

state ValidandoCapa {
    ValidandoCapa : entry / cargar catálogo de capas
    ValidandoCapa : do / verificar valor ingresado
    ValidandoCapa : exit / retornar resultado
}

ValidandoCapa --> [*] : [capa válida OR capa opcional]

@enduml
```

### 8.4. Estado Compuesto: GeneralizandoUbicacion

```plantuml
@startuml UC02_GeneralizandoUbicacion_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Máquina: GeneralizandoUbicacion (疾風)

[*] --> ObteniendoCoordenadas

state ObteniendoCoordenadas {
    ObteniendoCoordenadas : entry / solicitar permiso GPS
    ObteniendoCoordenadas : do / obtener lat/lon del dispositivo
    ObteniendoCoordenadas : exit / verificar precisión
}

ObteniendoCoordenadas --> Generalizando : [GPS disponible AND precisión menor a 100m]
ObteniendoCoordenadas --> InputManual : [GPS no disponible]

state Generalizando {
    Generalizando : entry / cargar algoritmo de generalización
    Generalizando : do / convertir coords a ciudad/región
    Generalizando : do / eliminar precisión mayor a 3 decimales
    Generalizando : exit / retornar ubicación generalizada
}

state InputManual {
    InputManual : entry / mostrar formulario manual
    InputManual : do / validar ciudad/región/país
    InputManual : exit / retornar ubicación ingresada
}

Generalizando --> [*] : [generalización exitosa]
InputManual --> [*] : [input válido]

@enduml
```

---

## 9. Regiones Ortogonales (Concurrencia)

### 9.1. Concurrencia en CapturandoFoto

El estado `CapturandoFoto` tiene **2 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Captura de Imagen** | Tomar foto con cámara | < 500ms | 60s |
| **Validación de Formato** | Verificar JPG/PNG, < 10MB | < 50ms | 100ms |

**Sincronización:** Ambas regiones deben completar antes de salir del estado compuesto.

---

### 9.2. Concurrencia en IngresandoDatos

El estado `IngresandoDatos` tiene **4 regiones ortogonales** que se ejecutan secuencialmente pero con validación en paralelo:

| Región | Descripción | Duración | Dependencia |
|--------|-------------|----------|-------------|
| **Descripción Física** | Sexo, edad, capa, señas | < 10ms | Ninguna |
| **Ubicación** | Ciudad/región o GPS | < 50ms | Ninguna |
| **Equipo de Rescate** | Validación con HITO | < 100ms | Descripción válida |
| **Condición** | Buena/Regular/Mala/Crítica | < 5ms | Ninguna |

**Sincronización:** Todas las regiones deben completar antes de salir del estado compuesto.

---

### 9.3. Concurrencia en GenerandoIdentidad

El estado `GenerandoIdentidad` tiene **3 actividades concurrentes**:

| Actividad | Duración | Dependencia |
|-----------|----------|-------------|
| **Generar UUID v4** | < 1ms | Ninguna |
| **Crear DID Provisional** | < 50ms | UUID v4 |
| **Generar Código Caso NN** | < 10ms | UUID v4 |

**Sincronización:** Las 3 actividades deben completar antes de salir del estado.

---

### 9.4. Concurrencia en Persistiendo

El estado `Persistiendo` tiene **4 operaciones concurrentes** dentro de una transacción ACID:

| Operación | Tabla | Duración |
|-----------|-------|----------|
| **Insertar EquinoNN** | `uma.equinos_nn` | < 20ms |
| **Insertar FotoReseña** | `uma.fotos_reseña` | < 20ms |
| **Insertar UbicacionGeneralizada** | `uma.ubicaciones_nn` | < 20ms |
| **Insertar EquipoRescate** | `uma.equipos_rescate` (referencia) | < 5ms |

**Sincronización:** Todas deben completar para commit, o todas hacen rollback.

---

### 9.5. Concurrencia en Sellando

El estado `Sellando` tiene **4 operaciones secuenciales** (no paralelas por dependencia):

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

### 9.6. Concurrencia en ProgramandoAlertas

El estado `ProgramandoAlertas` tiene **4 alertas programadas en paralelo**:

| Alerta | Duración | Dependencia |
|--------|----------|-------------|
| **Alerta 30 días** | < 50ms | Deadline |
| **Alerta 7 días** | < 50ms | Deadline |
| **Alerta en deadline** | < 50ms | Deadline |
| **Alerta +7 días** | < 50ms | Deadline |

**Sincronización:** Las 4 alertas deben programarse antes de salir del estado.

---

## 10. Historias y Checkpoints

### 10.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **GeneralizandoUbicacion** | Deep History | Recovery tras fallo de GPS |
| **Sellando** | Deep History | Recovery tras fallo de KIZUSHI |
| **EventPending** | Shallow History | Recovery tras fallo de retry |
| **IngresandoDatos** | Deep History | Recovery tras timeout de usuario |

### 10.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `CapturandoFoto` | Foto capturada | Re-capturar no necesario |
| **CP-02** | After `SanitizandoEXIF` | Foto sanitizada + hash | Re-sanitizar no necesario |
| **CP-03** | After `IngresandoDatos` | Datos consolidados | Re-ingresar no necesario |
| **CP-04** | After `GenerandoIdentidad` | DID + código generados | Re-generar no necesario |
| **CP-05** | After `CalculandoDeadline` | Deadline + alertas calculadas | Re-calcular no necesario |
| **CP-06** | After `Persistiendo` | EquinoNN persistido | Rollback si falla sellado |
| **CP-07** | After `EmitiendoEvento` | Evento emitido | Re-emitir no necesario |
| **CP-08** | After `Sellando` | Evento sellado | Re-sellar no necesario |
| **CP-09** | After `ProgramandoAlertas` | Alertas programadas | Re-programar no necesario |

### 10.3. Estrategia de Recovery

```plantuml
@startuml UC02_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar último checkpoint;

if (¿Checkpoint disponible?) then (Sí)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-06 o posterior?) then (Sí)
        :EquinoNN ya persistido;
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

## 11. Máquina de Estados del EquinoNN (Vista Global desde UC02)

### 11.1. Diagrama de Estados del EquinoNN

```plantuml
@startuml UC02_EquinoNN_Global_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados Global del EquinoNN — Vista desde UC02 (疾風)

[*] --> NN : "UC02: Registrar Equino NN\n(con foto y descripción)"

NN --> Activo : "UC03: Regularizar Identidad\n(con microchip/UELN)"
NN --> Fallecido : "UC18: Fallecimiento\n(sin regularizar)"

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

note right of NN
  **UC02 crea el equino aquí**
  Este es el estado inicial
  para el 40% de los casos
  de UC02
end note

note left of Activo
  **UC01 crea el equino aquí**
  UC03 transiciona NN → Activo
  al regularizar
end note

@enduml
```

### 11.2. Transiciones Gestionadas por UC02

| Transición | UC Responsable | Frecuencia en UC02 |
|------------|----------------|-------------------|
| **[*] → NN** | UC02 | 100% de los casos |
| **NN → Activo** | UC03 | 0% (no gestionado por UC02) |
| **NN → Fallecido** | UC18 | 0% (no gestionado por UC02) |
| **Activo → En_Rescate** | UC18 | 0% (no gestionado por UC02) |
| **Activo → Retirado** | UC18 | 0% (no gestionado por UC02) |
| **Activo → Fallecido** | UC18 | 0% (no gestionado por UC02) |

### 11.3. Invariantes de la Máquina Global

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-GLOBAL-001** | Estado inicial NN | Todo equino de UC02 debe empezar en NN | `estadoVital == NN` |
| **INV-GLOBAL-002** | Transiciones válidas | Solo transiciones permitidas por la máquina | `EstadoVitalTransiciones.esValida()` |
| **INV-GLOBAL-003** | Fallecido es final | No hay transiciones salientes de Fallecido | `estadoVital != Fallecido → tiene transiciones` |
| **INV-GLOBAL-004** | Historial completo | Todas las transiciones quedan registradas | `historialEstados.length >= 1` |
| **INV-GLOBAL-005** | Deadline respetado | Regularización debe ocurrir antes de 90 días | `fechaRegularizacion <= deadline` |
| **INV-GLOBAL-006** | Legal Hold bloquea | Si hay Legal Hold, no se puede eliminar | `legalHoldActivo → no eliminar` |

---

## 12. Matriz de Estados vs. Actividades

### 12.1. Mapeo Completo

| Estado UC02 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Iniciar registro | — |
| **CapturandoFoto** | Capturar foto de reseña | < 500ms |
| **SanitizandoEXIF** | Sanitizar metadatos EXIF | < 100ms |
| **IngresandoDatos** | Ingresar descripción, ubicación, equipo, condición | < 2000ms (usuario) |
| **ValidandoDescripcion** | Validar formato de descripción | < 10ms |
| **GeneralizandoUbicacion** | Generalizar ubicación | < 50ms |
| **ValidandoEquipo** | Validar equipo de rescate | < 100ms |
| **GenerandoIdentidad** | Generar DID provisional + código caso | < 150ms |
| **CalculandoDeadline** | Calcular deadline + alertas | < 50ms |
| **Persistiendo** | Persistir en BD (ACID) | < 50ms |
| **EmitiendoEvento** | Emitir evento EquinoNNCreado | < 20ms |
| **Sellando** | Sellar con PQC + LTV en KIZUSHI | < 500ms |
| **ProgramandoAlertas** | Programar 4 alertas escalonadas | < 200ms |
| **Completed** | Retornar 201 + notificar + métricas | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **EventPending** | Buffer + retry | Variable |
| **DLQ** | Intervención manual | Variable |

### 12.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (sin verificaciones externas)** | 650ms | 1200ms | 1800ms |
| **Con fallback cámara** | 700ms | 1300ms | 1900ms |
| **Con fallback GPS** | 700ms | 1300ms | 1900ms |
| **Con KIZUSHI fallback** | 850ms | 1400ms | 2000ms |
| **Offline (KIDŌ)** | 300ms | 600ms | 1000ms |

---

## 13. Matriz de Estados vs. Requisitos

### 13.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-056 | 1.25% |
| **CapturandoFoto** | RF-001 a RF-008 | 10% |
| **SanitizandoEXIF** | RF-004 | 1.25% |
| **IngresandoDatos** | RF-009 a RF-024 | 20% |
| **ValidandoDescripcion** | RF-009 a RF-015 | 8.75% |
| **GeneralizandoUbicacion** | RF-016, RF-017 | 2.5% |
| **ValidandoEquipo** | RF-021, RF-022 | 2.5% |
| **GenerandoIdentidad** | RF-025 a RF-031 | 8.75% |
| **CalculandoDeadline** | RF-032, RF-057 a RF-063 | 10% |
| **Persistiendo** | RF-034 a RF-041 | 10% |
| **EmitiendoEvento** | RF-042 a RF-049 | 10% |
| **Sellando** | RF-050 a RF-056 | 8.75% |
| **ProgramandoAlertas** | RF-057 a RF-063 | 8.75% |
| **Completed** | RF-064 a RF-075, POST-10 a POST-12 | 15% |
| **Failed** | RF-071 a RF-075 | 5% |
| **EventPending** | RF-049, RF-070 | 2.5% |
| **DLQ** | RF-049 | 1.25% |
| **TOTAL** | **80 RFs** | **100%** |

### 13.2. Cobertura de Requisitos No Funcionales

| Estado | RNFs Cubiertos | % Cobertura |
|--------|----------------|-------------|
| **CapturandoFoto** | RNF-040 | 1.4% |
| **SanitizandoEXIF** | RNF-040 | 1.4% |
| **IngresandoDatos** | RNF-042 a RNF-052 | 15.5% |
| **ValidandoDescripcion** | RNF-031 | 1.4% |
| **GeneralizandoUbicacion** | RNF-041 | 1.4% |
| **ValidandoEquipo** | RNF-028 | 1.4% |
| **GenerandoIdentidad** | RNF-021 | 1.4% |
| **CalculandoDeadline** | RNF-020 | 1.4% |
| **Persistiendo** | RNF-014, RNF-041 | 2.8% |
| **EmitiendoEvento** | RNF-018 | 1.4% |
| **Sellando** | RNF-068 | 1.4% |
| **ProgramandoAlertas** | RNF-020 | 1.4% |
| **Completed** | RNF-001 a RNF-003, RNF-019, RNF-036, RNF-058 | 12.7% |
| **Failed** | RNF-016 | 1.4% |
| **EventPending** | RNF-019 | 1.4% |
| **DLQ** | RNF-019 | 1.4% |
| **TOTAL** | **71 RNFs** | **100%** |

### 13.3. Trazabilidad Completa

| Estado | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|--------|-----|------|--------|------|---------|-------|
| **Idle** | RF-056 | RNF-031 | — | — | — | UMA-02-T-S-01 |
| **CapturandoFoto** | RF-001 a RF-008 | RNF-040 | BR-UMA-008 | Cámara API | — | UMA-02-T-U-01 |
| **SanitizandoEXIF** | RF-004 | RNF-040 | BR-UMA-034 | — | — | UMA-02-T-S-03 |
| **IngresandoDatos** | RF-009 a RF-024 | RNF-042 a RNF-052 | BR-UMA-008 a BR-UMA-013 | POST /v1/equinos/nn | — | UMA-02-T-U-02 a 10 |
| **ValidandoDescripcion** | RF-009 a RF-015 | RNF-031 | BR-UMA-008 a BR-UMA-013 | POST /v1/equinos/nn | — | UMA-02-T-U-03 |
| **GeneralizandoUbicacion** | RF-016, RF-017 | RNF-041 | BR-UMA-036 | POST /v1/equinos/nn | — | UMA-02-T-S-04 |
| **ValidandoEquipo** | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-01 |
| **GenerandoIdentidad** | RF-025 a RF-031 | RNF-021 | — | DID Resolver | — | UMA-02-T-U-04 |
| **CalculandoDeadline** | RF-032, RF-057 a RF-063 | RNF-020 | BR-UMA-012 | — | AlertaProgramada | UMA-02-T-U-06 |
| **Persistiendo** | RF-034 a RF-041 | RNF-014, RNF-041 | — | — | — | UMA-02-T-I-02 |
| **EmitiendoEvento** | RF-042 a RF-049 | RNF-018 | — | Kafka | EquinoNNCreado | UMA-02-T-I-04 |
| **Sellando** | RF-050 a RF-056 | RNF-068 | — | KIZUSHI | EventSealed | UMA-02-T-I-05 |
| **ProgramandoAlertas** | RF-057 a RF-063 | RNF-020 | BR-UMA-012 | NOTIFY API | AlertaProgramada | UMA-02-T-I-06 |
| **Completed** | RF-064 a RF-075, POST-10 a POST-12 | RNF-001 a RNF-003, RNF-019, RNF-036, RNF-058 | — | POST /v1/equinos/nn | — | UMA-02-T-E-01 |
| **Failed** | RF-071 a RF-075 | RNF-016 | — | — | — | UMA-02-T-S-01 a 07 |
| **EventPending** | RF-049, RF-070 | RNF-019 | — | KIZUSHI | — | UMA-02-T-I-12 |
| **DLQ** | RF-049 | RNF-019 | — | KIZUSHI | — | UMA-02-T-I-13 |

---

## 14. Consideraciones de Concurrencia y Race Conditions

### 14.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble registro de mismo equino NN | Dos rescatistas registran simultáneamente | Database constraint `UNIQUE(codigo_caso)` + transaction isolation |
| **RC-002** | Doble generación de DID provisional | Colisión de UUID v4 (extremadamente rara) | Retry con nuevo UUID |
| **RC-003** | Doble generación de código caso | Colisión de secuencia | Database constraint `UNIQUE(codigo_caso)` |
| **RC-004** | Doble persistencia de equipo | Dos requests simultáneos | Constraint `UNIQUE(equipo_id)` |
| **RC-005** | Doble emisión de evento | Retry de Kafka producer | Idempotency key en evento |

### 14.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001, RC-003 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-002 | `version` field en EquinoNN |
| **Idempotency Keys** | RC-005 | `idempotency_key` en eventos |
| **Distributed Locks** | RC-001, RC-003 | Redis lock (opcional, para alta concurrencia) |
| **Transaction Isolation** | Todos | READ COMMITTED + SERIALIZABLE para operaciones críticas |

### 14.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC02_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados (疾風)

state "CapturandoFoto" as Capturando {
    state "Activando Cámara" as Camara
    state "Guiando Encuadre" as Encuadre
    state "Capturando" as Captura
    state "Validando Formato" as Validando
    state "Reintentando" as Reintentando

    [*] --> Camara

    Camara --> Encuadre : [cámara disponible]
    Encuadre --> Captura : [encuadre correcto]
    Captura --> Validando : [foto capturada]
    Validando --> [*] : [formato válido]

    Camara --> [*] : [cámara no disponible]
    Encuadre --> Encuadre : [encuadre incorrecto]
    Validando --> Reintentando : [formato inválido]
    Reintentando --> Encuadre : [reintentar]
    Reintentando --> [*] : [cancelar]
}

state "IngresandoDatos" as Ingresando {
    state "Descripción" as Desc
    state "Ubicación" as Ubic
    state "Equipo" as Equipo
    state "Condición" as Cond

    [*] --> Desc

    Desc --> Ubic : [descripción válida]
    Ubic --> Equipo : [ubicación válida]
    Equipo --> Cond : [equipo válido]
    Cond --> [*] : [condición válida]

    Desc --> Desc : [campos faltantes]
    Ubic --> Ubic : [ubicación inválida]
    Equipo --> Equipo : [equipo inválido]
    Cond --> Cond : [condición inválida]
}

note right of Capturando
  **Regiones ortogonales:**
  - Captura de imagen
  - Validación de formato
  Ejecución en paralelo
end note

note right of Ingresando
  **Secuencia con validación:**
  Cada paso valida antes
  de avanzar al siguiente
end note

@enduml
```

---

## 15. Consideraciones de Performance

### 15.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **CapturandoFoto** | 300ms | 450ms | 500ms | < 500ms | 60s |
| **SanitizandoEXIF** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **IngresandoDatos** | 1500ms | 1800ms | 2000ms | < 2000ms | 10 min |
| **ValidandoDescripcion** | 5ms | 8ms | 10ms | < 10ms | 100ms |
| **GeneralizandoUbicacion** | 30ms | 45ms | 50ms | < 50ms | 500ms |
| **ValidandoEquipo** | 50ms | 90ms | 100ms | < 100ms | 1000ms |
| **GenerandoIdentidad** | 100ms | 130ms | 150ms | < 150ms | 1000ms |
| **CalculandoDeadline** | 30ms | 45ms | 50ms | < 50ms | 500ms |
| **Persistiendo** | 30ms | 45ms | 50ms | < 50ms | 1000ms |
| **EmitiendoEvento** | 10ms | 18ms | 20ms | < 20ms | 1000ms |
| **Sellando** | 300ms | 450ms | 500ms | < 500ms | 2000ms |
| **ProgramandoAlertas** | 150ms | 180ms | 200ms | < 200ms | 1000ms |
| **Completed** | 50ms | 80ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 10ms | 20ms | < 20ms | — |
| **EventPending** | 1000ms | 2000ms | 3000ms | < 3000ms | 10000ms |
| **DLQ** | — | — | — | — | — |

### 15.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Captura asíncrona** | CapturandoFoto | No bloquea UI | Camera API async |
| **EXIF sanitization en background** | SanitizandoEXIF | No bloquea | Web Worker |
| **Validación en tiempo real** | IngresandoDatos | Mejor UX | Debounce 300ms |
| **GPS caching** | GeneralizandoUbicacion | -50% latencia | Cache de ubicación |
| **Equipo caching** | ValidandoEquipo | -80% latencia | Cache de equipos frecuentes |
| **Generación en paralelo** | GenerandoIdentidad | -30% latencia | UUID + DID + código en paralelo |
| **Persistencia en paralelo** | Persistiendo | -20% latencia | Inserts en paralelo dentro de transacción |
| **Emisión asíncrona** | EmitiendoEvento | No bloquea | Kafka producer async |
| **Sellado asíncrono** | Sellando | No bloquea | Buffer + retry si KIZUSHI falla |
| **Alertas en batch** | ProgramandoAlertas | -40% latencia | Batch de 4 alertas |

### 15.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **Captura de foto** | CapturandoFoto | Cámara lenta en dispositivos antiguos | Fallback a galería | UX Lead |
| **EXIF sanitization** | SanitizandoEXIF | Librería pesada | Optimizar algoritmo | Security Engineer |
| **PQC signing** | Sellando | ML-DSA-65 es lento | Hybrid signatures + async | Crypto Lead |
| **KIZUSHI WORM storage** | Sellando | I/O intensivo | Buffer + batch writes | SRE Lead |
| **Database writes** | Persistiendo | Múltiples inserts | Batch insert + connection pooling | DBA Lead |

---

## 16. Consideraciones Offline-First (KIDŌ)

### 16.1. Estados Offline

```plantuml
@startuml UC02_Offline_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Estados Offline-First con KIDŌ (疾風)

[*] --> OfflineIdle

state OfflineIdle {
    OfflineIdle : entry / verificar conectividad
    OfflineIdle : do / esperar input del actor
    OfflineIdle : exit / detectar modo offline
}

OfflineIdle --> OfflineCapturando : [sin conectividad]
OfflineIdle --> Idle : [con conectividad]

state OfflineCapturando {
    OfflineCapturando : entry / activar cámara offline
    OfflineCapturando : do / guardar foto en SQLCipher
    OfflineCapturando : exit / validar formato local
}

OfflineCapturando --> OfflineIngresando : [foto capturada]
OfflineCapturando --> OfflineFailed : [cámara falla]

state OfflineIngresando {
    OfflineIngresando : entry / cargar formulario offline
    OfflineIngresando : do / validar campos localmente
    OfflineIngresando : exit / consolidar datos
}

OfflineIngresando --> OfflineGenerando : [datos completos]
OfflineIngresando --> OfflineFailed : [datos inválidos]

state OfflineGenerando {
    OfflineGenerando : entry / generar DID provisional offline
    OfflineGenerando : do / generar código caso local
    OfflineGenerando : exit / almacenar en SQLCipher
}

OfflineGenerando --> OfflinePending : [identidad generada]
OfflineGenerando --> OfflineFailed : [generación falla]

state OfflinePending {
    OfflinePending : entry / encolar para sync
    OfflinePending : do / monitorear conectividad
    OfflinePending : exit / detectar conexión
}

OfflinePending --> Syncing : [conectividad restaurada]
OfflinePending --> OfflinePending : [sin conectividad]

state Syncing {
    Syncing : entry / iniciar sync con servidor
    Syncing : do / enviar datos encolados
    Syncing : do / resolver conflictos con CRDTs
    Syncing : exit / confirmar sync
}

Syncing --> Completed : [sync exitoso]
Syncing --> OfflinePending : [sync falla]

Completed --> [*]
OfflineFailed --> [*]

note right of OfflinePending
  **Sync Queue:**
  - Máx 1000 eventos
  - FIFO order
  - Retry con backoff
  - CRDTs para conflictos
end note

note right of Syncing
  **CRDTs:**
  - Yjs/Automerge
  - Merge automático
  - Manual review si necesario
end note

@enduml
```

### 16.2. Transiciones Offline

| Transición | Estado Origen | Estado Destino | Condición | Efecto |
|------------|---------------|----------------|-----------|--------|
| **T-OFF-001** | OfflineIdle | OfflineCapturando | Sin conectividad | Activar modo offline |
| **T-OFF-002** | OfflineIdle | Idle | Con conectividad | Cambiar a modo online |
| **T-OFF-003** | OfflineCapturando | OfflineIngresando | Foto capturada | Guardar en SQLCipher |
| **T-OFF-004** | OfflineCapturando | OfflineFailed | Cámara falla | Fallback textual |
| **T-OFF-005** | OfflineIngresando | OfflineGenerando | Datos completos | Validar localmente |
| **T-OFF-006** | OfflineIngresando | OfflineFailed | Datos inválidos | Solicitar corrección |
| **T-OFF-007** | OfflineGenerando | OfflinePending | Identidad generada | Encolar para sync |
| **T-OFF-008** | OfflineGenerando | OfflineFailed | Generación falla | Reintentar |
| **T-OFF-009** | OfflinePending | Syncing | Conectividad restaurada | Iniciar sync |
| **T-OFF-010** | OfflinePending | OfflinePending | Sin conectividad | Continuar esperando |
| **T-OFF-011** | Syncing | Completed | Sync exitoso | Confirmar registro |
| **T-OFF-012** | Syncing | OfflinePending | Sync falla | Reintentar |

### 16.3. Estrategia de Sync con CRDTs

| Aspecto | Estrategia | Implementación |
|---------|------------|----------------|
| **Conflictos de datos** | CRDTs (Yjs/Automerge) | Merge automático |
| **Conflictos de DID** | Server wins | DID provisional local reemplazado |
| **Conflictos de código** | Server wins | Código local reemplazado |
| **Conflictos de foto** | Local wins (si no existe) | Upload diferido |
| **Conflictos de ubicación** | Server wins | Ubicación local descartada |
| **Retry strategy** | Exponential backoff | 1s, 2s, 4s, 8s, 16s, 32s |
| **Max retries** | 5 intentos | Luego manual trigger |
| **Queue size** | Máx 1000 eventos | FIFO |
| **Storage limit** | 500MB local | Oldest-first eviction |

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
| **Idle** | Iniciar registro | RF-056 | RNF-031 | — | — | — | UMA-02-T-S-01 |
| **CapturandoFoto** | Capturar foto | RF-001 a RF-008 | RNF-040 | BR-UMA-008 | Cámara API | — | UMA-02-T-U-01 |
| **SanitizandoEXIF** | Sanitizar EXIF | RF-004 | RNF-040 | BR-UMA-034 | — | — | UMA-02-T-S-03 |
| **IngresandoDatos** | Ingresar datos | RF-009 a RF-024 | RNF-042 a RNF-052 | BR-UMA-008 a BR-013 | POST /v1/equinos/nn | — | UMA-02-T-U-02 a 10 |
| **ValidandoDescripcion** | Validar descripción | RF-009 a RF-015 | RNF-031 | BR-UMA-008 a BR-013 | POST /v1/equinos/nn | — | UMA-02-T-U-03 |
| **GeneralizandoUbicacion** | Generalizar ubicación | RF-016, RF-017 | RNF-041 | BR-UMA-036 | POST /v1/equinos/nn | — | UMA-02-T-S-04 |
| **ValidandoEquipo** | Validar equipo | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-01 |
| **GenerandoIdentidad** | Generar DID + código | RF-025 a RF-031 | RNF-021 | — | DID Resolver | — | UMA-02-T-U-04 |
| **CalculandoDeadline** | Calcular deadline | RF-032, RF-057 a RF-063 | RNF-020 | BR-UMA-012 | — | AlertaProgramada | UMA-02-T-U-06 |
| **Persistiendo** | Persistir en BD | RF-034 a RF-041 | RNF-014, RNF-041 | — | — | — | UMA-02-T-I-02 |
| **EmitiendoEvento** | Emitir evento | RF-042 a RF-049 | RNF-018 | — | Kafka | EquinoNNCreado | UMA-02-T-I-04 |
| **Sellando** | Sellar PQC + LTV | RF-050 a RF-056 | RNF-068 | — | KIZUSHI | EventSealed | UMA-02-T-I-05 |
| **ProgramandoAlertas** | Programar alertas | RF-057 a RF-063 | RNF-020 | BR-UMA-012 | NOTIFY API | AlertaProgramada | UMA-02-T-I-06 |
| **Completed** | Retornar 201 | RF-064 a RF-075, POST-10 a POST-12 | RNF-001 a RNF-003, RNF-019, RNF-036, RNF-058 | — | POST /v1/equinos/nn | — | UMA-02-T-E-01 |
| **Failed** | Retornar error | RF-071 a RF-075 | RNF-016 | — | — | — | UMA-02-T-S-01 a 07 |
| **EventPending** | Buffer + retry | RF-049, RF-070 | RNF-019 | — | KIZUSHI | — | UMA-02-T-I-12 |
| **DLQ** | Intervención manual | RF-049 | RNF-019 | — | KIZUSHI | — | UMA-02-T-I-13 |

---

## 18. ADRs de la Máquina de Estados

### 18.1. ADR-SM-UC02-001: Máquina de Estados del Proceso vs. Máquina Global del EquinoNN

- **Estado**: ✅ Accepted
- **Contexto:** El UC02 tiene dos perspectivas de estados: el proceso interno de registro y el estado global del equino NN creado.
- **Decisión:** Modelar dos máquinas de estados separadas pero relacionadas: una para el proceso de registro (15 estados) y otra para el ciclo de vida del equino NN (7 estados, referenciada desde `02_Equine_Lifecycle_State_Model.md`).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de la máquina global
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre ambas

### 18.2. ADR-SM-UC02-002: Estados Compuestos para Captura y Validación

- **Estado**: ✅ Accepted
- **Contexto:** La captura de foto y el ingreso de datos son procesos complejos con múltiples sub-pasos.
- **Decisión:** Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias:**
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 18.3. ADR-SM-UC02-003: Regiones Ortogonales para Captura y Validación en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** La captura de foto y la validación de formato pueden ejecutarse en paralelo para reducir latencia.
- **Decisión:** Usar regiones ortogonales en el estado `CapturandoFoto` para modelar concurrencia explícita.
- **Consecuencias:**
  - ✅ Reducción de latencia (-30% en captura)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 18.4. ADR-SM-UC02-004: History States para Recovery de Fallos Transitorios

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

### 18.5. ADR-SM-UC02-005: Estados Offline-First con KIDŌ

- **Estado**: ✅ Accepted
- **Contexto:** Los rescatistas operan en zonas sin conectividad; necesitan registrar equinos NN offline.
- **Decisión:** Modelar estados offline explícitos (OfflineIdle, OfflineCapturando, OfflineIngresando, OfflineGenerando, OfflinePending, Syncing) con sync diferido.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente (SQLCipher)
  - ✅ Sync automático cuando hay conexión
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere KIDŌ engine

### 18.6. ADR-SM-UC02-006: Estados de Alertas Programadas

- **Estado**: ✅ Accepted
- **Contexto:** El deadline de regularización de 90 días requiere alertas escalonadas automáticas.
- **Decisión:** Modelar estado `ProgramandoAlertas` con 4 alertas programadas en paralelo (30d, 7d, 0d, +7d).
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio (Ley 14.346, SENASA)
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Complejidad de scheduler
  - ⚠️ Requiere monitoreo de alertas
  - ⚠️ Posible sobrecarga de notificaciones

### 18.7. ADR-SM-UC02-007: Estados de Fallo Explícitos (Failed, EventPending, DLQ)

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

### 18.8. ADR-SM-UC02-008: Legal Hold como Estado Transversal

- **Estado**: ✅ Accepted
- **Contexto:** El Legal Hold puede activarse en cualquier momento si se vincula una denuncia.
- **Decisión:** Modelar Legal Hold como flag transversal en lugar de estado separado, para no complicar la máquina de estados.
- **Consecuencias:**
  - ✅ Flexibilidad para activar/desactivar
  - ✅ No interrumpe flujo principal
  - ✅ Fácil de auditar
  - ⚠️ Requiere validación en cada transición
  - ⚠️ Puede bloquear operaciones inesperadamente
  - ⚠️ Necesita coordinación con HOUSHI

### 18.9. ADR-SM-UC02-009: Condición Crítica como Trigger de Alertas

- **Estado**: ✅ Accepted
- **Contexto:** La condición "Crítica" del equino requiere atención inmediata y alertas de emergencia.
- **Decisión:** Modelar transición especial desde `IndicandoCondicion` a estado de alerta cuando condición es "Crítica".
- **Consecuencias:**
  - ✅ Respuesta rápida a emergencias
  - ✅ Notificación inmediata a veterinario
  - ✅ Creación automática de ticket en RESCUE
  - ⚠️ Posibles falsos positivos
  - ⚠️ Requiere validación veterinaria
  - ⚠️ Puede generar alertas innecesarias

### 18.10. ADR-SM-UC02-010: Timeout de Usuario con Guardado de Borrador

- **Estado**: ✅ Accepted
- **Contexto:** Los rescatistas pueden interrumpir el registro por emergencias o falta de tiempo.
- **Decisión:** Implementar timeout de 10 minutos con guardado automático de borrador en SQLCipher.
- **Consecuencias:**
  - ✅ No se pierden datos ingresados
  - ✅ Mejor experiencia de usuario
  - ✅ Resiliencia ante interrupciones
  - ⚠️ Requiere storage local
  - ⚠️ Complejidad de recuperación de borrador
  - ⚠️ Posible acumulación de borradores huérfanos

---

## 19. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-UC02-001** | Deadlock en regiones ortogonales | 2 | 5 | 10 | Timeouts explícitos + circuit breakers | Architect |
| **RISK-SM-UC02-002** | History state corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SM-UC02-003** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |
| **RISK-SM-UC02-004** | Estado huérfano no alcanzable | 1 | 3 | 3 | Validación automática en CI/CD | Tech Lead |
| **RISK-SM-UC02-005** | Performance degradation en estado Sellando | 3 | 4 | 12 | Async sealing + buffer + retry | Crypto Lead |
| **RISK-SM-UC02-006** | Sync offline falla y se pierden datos | 2 | 5 | 10 | CRDTs + local backup + retry logic | KIDŌ Lead |
| **RISK-SM-UC02-007** | Alertas no se programan correctamente | 2 | 4 | 8 | Testing de scheduler + monitoring | SRE Lead |
| **RISK-SM-UC02-008** | Legal Hold bloquea operaciones legítimas | 2 | 4 | 8 | Review manual + SLA de resolución | Legal Counsel |
| **RISK-SM-UC02-009** | Condición "Crítica" no dispara alertas | 3 | 4 | 12 | Testing + monitoring + alerting | Product Owner |
| **RISK-SM-UC02-010** | Borradores se acumulan sin cleanup | 3 | 2 | 6 | Job de limpieza periódica | SRE Lead |

---

## 20. Referencias Cruzadas

### 20.1. Documentos del EPIC 01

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

### 20.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `02_Equine_Lifecycle_State_Model.md` | Máquina de estados global del equino |
| `09_Cryptographic_Standards.md` | PQC + LTV en estado Sellando |
| `10_AI_Ethics_Standards.md` | ML en estado DetectingDuplicates |
| `11_Privacy_Framework.md` | Privacidad en estados |

### 20.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5 State Machines** | OMG | https://www.omg.org/spec/UML/ | Notación de estados |
| **Harel Statecharts** | David Harel | https://www.wisdom.weizmann.ac.il/~harel/ | Extensiones de UML |
| **SCXML** | W3C | https://www.w3.org/TR/scxml/ | State Chart XML |
| **XState** | David Khourshid | https://xstate.js.org/ | State machines en JS |
| **Akka FSM** | Lightbend | https://doc.akka.io/ | FSM en Scala/Java |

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
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la máquina de estados con 2 máquinas (proceso + equinoNN global), 15 estados del proceso, 7 estados del equino NN, 32 transiciones con guardas y efectos, 4 estados compuestos con sub-máquinas, 3 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia/performance/offline-first, 10 ADRs y 10 riesgos |

---

## 22. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados Offline en PlantUML (source code)
- **Anexo D:** Máquina de Estados del EquinoNN Global en PlantUML (source code)
- **Anexo E:** Matriz de Estados vs. Actividades (CSV)
- **Anexo F:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo G:** Tabla Completa de Transiciones (CSV)
- **Anexo H:** Performance Benchmarks por Estado
- **Anexo I:** Offline-First Sync Strategy
- **Anexo J:** CRDTs Conflict Resolution Algorithm
- **Anexo K:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo L:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo M:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo N:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo O:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico del registro NN en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-02. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>