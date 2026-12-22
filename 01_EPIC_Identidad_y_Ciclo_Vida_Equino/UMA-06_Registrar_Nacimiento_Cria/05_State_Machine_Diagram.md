# 05_State_Machine_Diagram — Diagrama de Máquina de Estados del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Máquina de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 State Machines, Harel Statecharts, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño de la Máquina de Estados](#3-principios-de-diseño-de-la-máquina-de-estados)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Máquina de Estados del Proceso de Registro (UC06)](#5-máquina-de-estados-del-proceso-de-registro-uc06)
- [6. Máquina de Estados del Nacimiento (Vista de Ciclo de Vida)](#6-máquina-de-estados-del-nacimiento-vista-de-ciclo-de-vida)
- [7. Máquina de Estados de ValidaciónGenealogica](#7-máquina-de-estados-de-validacióngenealógica)
- [8. Máquina de Estados de VerificacionDNA](#8-máquina-de-estados-de-verificaciondna)
- [9. Máquina de Estados de CertificadoNacimiento](#9-máquina-de-estados-de-certificadonacimiento)
- [10. Descripción Detallada de Estados del Proceso](#10-descripción-detallada-de-estados-del-proceso)
- [11. Descripción Detallada de Estados del Nacimiento](#11-descripción-detallada-de-estados-del-nacimiento)
- [12. Descripción Detallada de Estados de Validación](#12-descripción-detallada-de-estados-de-validación)
- [13. Descripción Detallada de Estados de DNA](#13-descripción-detallada-de-estados-de-dna)
- [14. Descripción Detallada de Estados de Certificado](#14-descripción-detallada-de-estados-de-certificado)
- [15. Descripción Detallada de Transiciones](#15-descripción-detallada-de-transiciones)
- [16. Estados Compuestos y Sub-Máquinas](#16-estados-compuestos-y-sub-máquinas)
- [17. Regiones Ortogonales (Concurrencia)](#17-regiones-ortogonales-concurrencia)
- [18. Historias y Checkpoints](#18-historias-y-checkpoints)
- [19. Matriz de Estados vs. Actividades](#19-matriz-de-estados-vs-actividades)
- [20. Matriz de Estados vs. Requisitos](#20-matriz-de-estados-vs-requisitos)
- [21. Consideraciones de Concurrencia y Race Conditions](#21-consideraciones-de-concurrencia-y-race-conditions)
- [22. Consideraciones de Performance](#22-consideraciones-de-performance)
- [23. Consideraciones Regulatorias, de Compliance y Éticas](#23-consideraciones-regulatorias-de-compliance-y-éticas)
- [24. Trazabilidad](#24-trazabilidad)
- [25. ADRs de la Máquina de Estados](#25-adrs-de-la-máquina-de-estados)
- [26. Riesgos Específicos](#26-riesgos-específicos)
- [27. Referencias Cruzadas](#27-referencias-cruzadas)
- [28. Historial de Cambios](#28-historial-de-cambios)
- [29. Anexos](#29-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **State Machine Diagram** modela formalmente el **comportamiento dinámico basado en estados** del caso de uso **UMA-06: Registrar Nacimiento** utilizando el estándar **UML 2.5 State Machines** complementado con **Harel Statecharts**. Documenta los **estados**, **transiciones**, **guardas**, **efectos**, **eventos**, **acciones de entrada/salida** y **actividades internas** que gobiernan tanto el **proceso de registro de nacimiento** como los **ciclos de vida** de las entidades principales: Nacimiento, ValidaciónGenealógica, VerificaciónDNA y CertificadoNacimiento, con énfasis en las particularidades únicas de este UC:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
- **Fallback graceful** a validación manual cuando stud books fallan
- **Certificado temporal** cuando emisión permanente falla
- **Notificación diferida** cuando SENASA no responde
- **Protección especial** para datos DNA (GDPR Art. 9)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Triple Perspectiva

Este documento aborda **cinco máquinas de estados complementarias**:

1. **Máquina de Estados del Proceso de Registro (UC06)**: Modela el flujo interno del caso de uso, desde que se solicita el registro hasta que se completa la certificación y notificación. Esta máquina tiene estados como `Idle`, `ValidatingAuth`, `ValidatingPerms`, `ValidatingParents`, `ValidatingCompatibility`, `DetectingDuplicates`, `AssigningIdentifiers`, `CreatingNacimiento`, `RegisteringGenealogy`, `ValidatingWithStudBook`, `ProcessingDNA`, `EmittingCertificate`, `SealingCertificate`, `NotifyingStakeholders`, `NotifyingSENASA`, `NotifyingStudBooks`, `HandlingFallbackManual`, `HandlingFallbackNotification`, `HandlingFallbackCertificate`, `Completed`, `Failed`, `EventPending`, `DLQ`.

2. **Máquina de Estados del Nacimiento (Vista de Ciclo de Vida)**: Modela cómo un nacimiento específico evoluciona a través de su ciclo de vida, con estados únicos: `Registrado`, `PendienteValidacion`, `Validado`, `ConDNA`, `SinDNA`, `DuplicadoDetectado`, `PendienteManual`, `Cancelado`.

3. **Máquina de Estados de ValidaciónGenealogica**: Modela el ciclo de vida de la validación con stud books, con estados: `Pendiente`, `EnProceso`, `Validada`, `Rechazada`, `PendienteManual`, `TicketCreado`.

4. **Máquina de Estados de VerificacionDNA**: Modela el ciclo de vida de la verificación DNA opcional, con estados: `NoSolicitado`, `Solicitado`, `MuestrasTomadas`, `EnProceso`, `Verificado`, `Inconsistente`, `Fallido`.

5. **Máquina de Estados de CertificadoNacimiento**: Modela el ciclo de vida del certificado, con estados: `Pendiente`, `Emitiendo`, `Temporal`, `Permanente`, `Expirado`, `Reintentando`.

### 1.3. Particularidades de UMA-06 vs. UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) | UMA-05 (Detección Duplicados) | UMA-06 (Registro Nacimiento) |
|---------|---------------------|---------------------|------------------------|---------------------|------------------------------|------------------------------|
| **Estado inicial del equino** | — | NN | NN | Activo | **Cualquiera (padres)** |
| **Operación principal** | Crear | Crear | Actualizar + Migrar | CRUD | Detect + Resolve | **Create + Validate + Certify** |
| **Estados del proceso** | 13 | 15 | 17 | 18 | 22 | **23** (+ ValidatingParents, ValidatingCompatibility, RegisteringGenealogy, ValidatingWithStudBook, ProcessingDNA, EmittingCertificate, NotifyingSENASA, NotifyingStudBooks, HandlingFallbackManual, HandlingFallbackNotification, HandlingFallbackCertificate) |
| **Estados de nacimiento** | 1 (creado) | 0 | 1 (regularizado) | 6 (verificación) | 12 (detección) | **8** (ciclo de vida completo) |
| **Estados de validación** | 0 | 0 | 0 | 0 | 0 | **6** (genealogía con stud books) |
| **Estados de DNA** | 0 | 0 | 0 | 0 | 0 | **7** (verificación opcional) |
| **Estados de certificado** | 0 | 0 | 0 | 0 | 0 | **6** (con validez legal) |
| **Transiciones** | 28 | 32 | 38 | 40+ | 55+ | **70+** |
| **Estados compuestos** | 3 | 4 | 5 | 6 | 8 | **10** (+ ValidatingParents, NotifyingStakeholders, EmittingCertificate, etc.) |
| **Regiones ortogonales** | 2 | 3 | 4 | 4 | 5 | **6** (+ validación padres en paralelo, notificaciones regulatorias en paralelo) |
| **Genealogía** | No | No | No | No | No | **Sí (core)** |
| **Certificación** | No | No | No | No | No | **Sí (certificado nacimiento)** |
| **DNA Verification** | No | No | No | No | No | **Sí (opcional)** |
| **Stud Book Integration** | No | No | Sí | Sí | Sí | **Sí (validación genealógica)** |
| **Bidirectional Integration** | No | No | No | No | Sí | **Sí (con UMA-05 + UMA-11)** |
| **Fallback graceful** | No | No | Sí | Sí | Sí | **Sí (3 fallbacks: manual, notificación, certificado)** |
| **GDPR Art. 9** | No | No | No | No | No | **Sí (datos DNA)** |

### 1.4. Propósito

1. **Modelar formalmente** el comportamiento basado en estados del UC06
2. **Documentar estados y transiciones** del proceso de registro de nacimiento
3. **Modelar máquina de estados del Nacimiento** con 8 estados de ciclo de vida
4. **Modelar máquina de estados de ValidaciónGenealógica** con 6 estados
5. **Modelar máquina de estados de VerificacionDNA** con 7 estados
6. **Modelar máquina de estados de CertificadoNacimiento** con 6 estados
7. **Especificar guardas y efectos** de cada transición
8. **Integrar con la máquina global** del ciclo de vida del equino
9. **Identificar estados compuestos** y regiones ortogonales
10. **Modelar concurrencia** con regiones ortogonales (validación padres, notificaciones regulatorias)
11. **Servir como contrato** entre negocio, desarrollo, legal y compliance
12. **Facilitar la trazabilidad** desde requisitos hasta implementación
13. **Servir de base** para el diagrama de secuencia y robustez
14. **Identificar puntos de fallo** y estrategias de recovery
15. **Modelar genealogía** como eje central del registro
16. **Modelar certificación** con validez legal
17. **Modelar fallbacks graceful** (validación manual, notificación diferida, certificado temporal)
18. **Modelar protección especial** de datos DNA (GDPR Art. 9)

### 1.5. Alcance

Este documento cubre:

- ✅ **5 máquinas de estados**: Proceso de Registro + Nacimiento (ciclo de vida) + ValidaciónGenealógica + VerificacionDNA + CertificadoNacimiento
- ✅ **23 estados** en la máquina del proceso de registro
- ✅ **8 estados** en la máquina del Nacimiento
- ✅ **6 estados** en la máquina de ValidaciónGenealógica
- ✅ **7 estados** en la máquina de VerificacionDNA
- ✅ **6 estados** en la máquina de CertificadoNacimiento
- ✅ **70+ transiciones** con guardas y efectos documentados
- ✅ **10 estados compuestos** con sub-máquinas
- ✅ **6 regiones ortogonales** para concurrencia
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
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: flujos y reglas de negocio |
| `02_Use_Case_Diagram.md` (UMA-06) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-06) | **Complementa**: entidades y VOs |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración bidireccional**: validación de padres |
| `01_Requirements_Specification.md` (UMA-05) | **Integración bidireccional**: detección de duplicados |
| `01_Requirements_Specification.md` (UMA-11) | **Integración bidireccional**: gestión de genealogía |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Referencia**: máquina global del equino |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de estados |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 9) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 State Machines

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC06 |
|----------|--------------|-------------|
| **State** | Rectángulo redondeado | Estados del proceso, nacimiento, validación, DNA, certificado |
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

| Concepto | Descripción | Aplicación en UC06 |
|----------|-------------|-------------------|
| **State Hierarchy** | Estados anidados | `ValidatingParents` con sub-estados madre/padre |
| **Orthogonal Regions** | Concurrencia explícita | Validación padres en paralelo, notificaciones regulatorias en paralelo |
| **History States** | Memoria de estado anterior | Recovery tras fallo de stud book |
| **Deferred Events** | Eventos pospuestos | Eventos de notificación diferida |
| **Internal Transitions** | Sin cambio de estado | Actualizaciones de progreso |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **SM-UC06-1** | **Completeness** | Todos los estados y transiciones documentados |
| **SM-UC06-2** | **Determinism** | Sin ambigüedad en transiciones |
| **SM-UC06-3** | **Reachability** | Todos los estados alcanzables de inicio |
| **SM-UC06-4** | **No Deadlocks** | Sin estados sin salida (excepto final) |
| **SM-UC06-5** | **No Orphan States** | Sin estados no referenciados |
| **SM-UC06-6** | **Explicit Guards** | Todas las condiciones documentadas |
| **SM-UC06-7** | **Named Transitions** | Todas las transiciones tienen nombre |
| **SM-UC06-8** | **Entry/Exit Actions** | Acciones de entrada/salida explícitas |
| **SM-UC06-9** | **Hierarchical States** | Sub-estados donde aplica |
| **SM-UC06-10** | **Traceability** | Cada estado trazable a requisitos |
| **SM-UC06-11** | **Genealogy-Aware** | Gestión genealógica modelada explícitamente |
| **SM-UC06-12** | **Certification-Aware** | Certificación con validez legal modelada |
| **SM-UC06-13** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books |
| **SM-UC06-14** | **Privacy-Aware** | Protección de datos DNA (GDPR Art. 9) |
| **SM-UC06-15** | **Graceful Fallback** | Fallback a validación manual, notificación diferida, certificado temporal |
| **SM-UC06-16** | **Bidirectional Integration** | Integración con UMA-05 y UMA-11 |
| **SM-UC06-17** | **DNA Verification** | Verificación opcional de parentesco |

---

## 3. Principios de Diseño de la Máquina de Estados

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Estado** | PascalCase | `ValidatingParents` |
| **Transición** | verbo + sustantivo | `validarPadres` |
| **Evento** | sustantivo + verbo en pasado | `NacimientoRegistrado` |
| **Guarda** | expresión booleana | `[madre.estadoVital == Activo]` |
| **Efecto** | verbo en infinitivo | `/ crear registro de nacimiento` |
| **Entry Action** | `entry / inicializar` | `entry / cargar datos de padres` |
| **Exit Action** | `exit / limpiar` | `exit / liberar recursos` |
| **Do Activity** | `do / actividad continua` | `do / monitorear stud books` |

### 3.2. Paleta de Colores (Semántica)

| Color | Significado | Uso |
|-------|-------------|-----|
| **🔵 Azul** | Estados de validación | `ValidatingAuth`, `ValidatingPerms`, `ValidatingParents`, `ValidatingCompatibility` |
| **🟢 Verde** | Estados de éxito | `Completed`, `Validada`, `Verificado`, `Permanente` |
| **🟠 Naranja** | Estados de espera/retry | `PendienteValidacion`, `PendienteManual`, `EnProceso`, `Reintentando` |
| **🔴 Rojo** | Estados de fallo | `Failed`, `Rechazada`, `Inconsistente`, `Fallido`, `Expirado` |
| **🟣 Morado** | Estados de DNA | `NoSolicitado`, `Solicitado`, `MuestrasTomadas`, `EnProceso` |
| **🟡 Amarillo** | Estados de notificación | `NotifyingStakeholders`, `NotifyingSENASA`, `NotifyingStudBooks` |
| **⚫ Negro** | Pseudostados | Initial, Final, History, Junction |
| **🟤 Marrón** | Estados de certificación | `Pendiente`, `Emitiendo`, `Temporal` |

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
[REG: Ley/Resolución] [ETH: GDPR Art. 9] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [ETH: GDPR Art. 9 - DNA Data] [Compliance: Obligatorio]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del UC06 en la Máquina Global del EPIC

El UC06 opera sobre equinos en cualquier estado vital (como padres) y crea nuevos equinos en estado `NN` o `Activo`. Es el **punto de entrada genealógico** del ecosistema HAYATE.

```plantuml
@startuml UC06_Global_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto de UC06 en la Maquina de Estados Global

state "Maquina Global del Equino" as GlobalMachine {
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

note right of Activo
  **UC06 usa equinos activos como padres:**
  - Madre debe estar Activa
  - Padre debe estar Activo
  - Ambos deben tener IDs verificados
  - Razas compatibles
end note

legend right
  **UC06: Registrar Nacimiento**
  - Crea nuevos equinos (hijos)
  - Usa equinos existentes como padres
  - Los padres pueden estar en
    cualquier estado vital
  - Los hijos nacen en estado NN
    o Activo (según contexto)
endlegend

@enduml

```

### 4.2. Diferencias entre Máquina de UC06 y Máquina Global

| Aspecto | Máquina de UC06 | Máquina Global (EPIC) |
|---------|-----------------|----------------------|
| **Alcance** | Proceso de registro de nacimiento (minutos a días) | Ciclo de vida completo (años) |
| **Granularidad** | Estados de proceso internos | Estados de negocio |
| **Duración** | Segundos a días (DNA) | Años |
| **Actores** | Coordinador, Veterinario, Propietario, KIZUSHI, SHUGO, Stud Books, SENASA, UMA-05, UMA-11 | Múltiples actores y sistemas |
| **Transiciones** | 70+ | 14 |
| **Estados** | 23 (proceso) + 8 (nacimiento) + 6 (validación) + 7 (DNA) + 6 (certificado) = 50 | 7 |
| **Propósito** | Validar registro de nacimiento exitoso | Gestionar ciclo de vida |
| **Genealogía** | Sí (core) | No |
| **Certificación** | Sí (certificado legal) | No |
| **DNA Verification** | Sí (opcional) | No |
| **Stud Book Integration** | Sí (validación genealógica) | No |
| **Fallback graceful** | Sí (3 fallbacks) | No |
| **GDPR Art. 9** | Sí (protección DNA) | No |

---

## 5. Máquina de Estados del Proceso de Registro (UC06)

### 5.1. Diagrama Principal

```plantuml
@startuml UC06_State_Machine_Main
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Maquina de Estados del Proceso de Registro - UC06: Registrar Nacimiento

[*] --> Idle : "Trigger desde UI\n(Coordinador/Veterinario)"

state Idle {
    entry: inicializar contexto de registro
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

ValidatingPerms --> ValidatingParents : "permisos OK\n/ validar padres"
ValidatingPerms --> Failed : "permisos insuficientes\n/ retornar 403"

state ValidatingParents {
    state "Validar Madre" as ValMadre
    state "Validar Padre" as ValPadre

    ValMadre --> CheckingMadre
    CheckingMadre --> MadreOK
    CheckingMadre --> MadreFail
    MadreOK --> [*]

    ValPadre --> CheckingPadre
    CheckingPadre --> PadreOK
    CheckingPadre --> PadreFail
    PadreOK --> [*]
}

ValidatingParents --> ValidatingCompatibility : "ambos padres OK\n/ validar compatibilidad"
ValidatingParents --> Failed : "algún padre inválido\n/ retornar 404"

state ValidatingCompatibility {
    entry: validar compatibilidad de razas
    do: consultar catálogo de razas
    exit: retornar resultado
}

ValidatingCompatibility --> DetectingDuplicates : "razas compatibles\n/ detectar duplicados"
ValidatingCompatibility --> Failed : "razas incompatibles\n/ retornar 400"

state DetectingDuplicates {
    entry: integrar con UMA-05
    do: solicitar detección de duplicados
    exit: retornar resultado
}

DetectingDuplicates --> AssigningIdentifiers : "sin duplicados\n/ asignar identificadores"
DetectingDuplicates --> Failed : "duplicado detectado\n/ retornar 409"

state AssigningIdentifiers {
    entry: generar UELN provisional
    do: generar código de caso único
    exit: retornar identificadores
}

AssigningIdentifiers --> CreatingNacimiento : "identificadores asignados\n/ crear registro"

state CreatingNacimiento {
    entry: crear registro de nacimiento
    do: persistir en BD
    exit: retornar nacimiento creado
}

CreatingNacimiento --> RegisteringGenealogy : "nacimiento creado\n/ registrar genealogía"
CreatingNacimiento --> Failed : "error en BD\n/ retornar 500"

state RegisteringGenealogy {
    entry: integrar con UMA-11
    do: registrar relación genealógica
    exit: retornar resultado
}

RegisteringGenealogy --> ValidatingWithStudBook : "genealogía registrada\n/ validar con stud book"
RegisteringGenealogy --> EventPending : "UMA-11 no disponible\n/ bufferizar"

state ValidatingWithStudBook {
    entry: consultar stud book oficial
    do: validar pureza de raza
    do: validar líneas de sangre
    exit: retornar resultado
}

ValidatingWithStudBook --> ProcessingDNA : "validación exitosa\n/ procesar DNA"
ValidatingWithStudBook --> HandlingFallbackManual : "stud book no disponible\n/ activar fallback"
ValidatingWithStudBook --> PendingManual : "validación pendiente\n/ crear ticket"

state HandlingFallbackManual {
    entry: activar validación manual
    do: crear ticket de validación
    do: notificar a coordinador
    exit: retornar ticket creado
}

HandlingFallbackManual --> ProcessingDNA : "ticket creado\n/ continuar con DNA"

state PendingManual {
    entry: marcar como pendiente
    do: esperar validación manual
    exit: retornar resultado
}

PendingManual --> ProcessingDNA : "validación manual completada\n/ continuar con DNA"

state ProcessingDNA {
    entry: verificar si DNA fue solicitado
    do: procesar resultado DNA
    exit: retornar resultado
}

ProcessingDNA --> EmittingCertificate : "DNA verificado o no solicitado\n/ emitir certificado"
ProcessingDNA --> HandlingDNAFailure : "DNA falló\n/ manejar fallo"

state HandlingDNAFailure {
    entry: marcar como DNA fallido
    do: notificar a veterinario
    do: alertar a coordinador
    exit: retornar resultado
}

HandlingDNAFailure --> EmittingCertificate : "DNA fallido\n/ continuar sin DNA"

state EmittingCertificate {
    entry: generar certificado de nacimiento
    do: incluir información genealógica
    do: incluir identificadores
    exit: retornar certificado
}

EmittingCertificate --> SealingCertificate : "certificado generado\n/ sellar con PQC"
EmittingCertificate --> HandlingFallbackCertificate : "KIZUSHI no disponible\n/ activar fallback"

state HandlingFallbackCertificate {
    entry: emitir certificado temporal
    do: establecer validez 30 días
    do: crear job de reintento
    exit: retornar certificado temporal
}

HandlingFallbackCertificate --> NotifyingStakeholders : "certificado temporal emitido\n/ notificar stakeholders"

state SealingCertificate {
    entry: calcular hash SHA-512
    do: firmar con Ed25519
    do: firmar con ML-DSA-65
    do: obtener timestamp RFC 3161
    do: crear LTV Archive
    do: almacenar en WORM
    exit: retornar referencia
}

SealingCertificate --> NotifyingStakeholders : "sellado OK\n/ notificar stakeholders"
SealingCertificate --> EventPending : "KIZUSHI falla\n/ buffer + retry"

state NotifyingStakeholders {
    state "Notificar al Propietario" as NotifProp
    state "Notificar al Coordinador" as NotifCoord
    state "Notificar al Veterinario" as NotifVet

    NotifProp --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]

    NotifCoord --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]

    NotifVet --> Enviando
    Enviando --> Confirmado
    Confirmado --> [*]
}

NotifyingStakeholders --> NotifyingSENASA : "stakeholders notificados\n/ notificar SENASA"

state NotifyingSENASA {
    entry: notificar nacimiento a SENASA
    do: enviar datos oficiales
    exit: retornar resultado
}

NotifyingSENASA --> NotifyingStudBooks : "SENASA notificado\n/ notificar stud books"
NotifyingSENASA --> HandlingFallbackNotification : "SENASA no disponible\n/ activar fallback"

state HandlingFallbackNotification {
    entry: crear job de notificación diferida
    do: bufferizar notificación
    do: programar reintentos
    exit: retornar job creado
}

HandlingFallbackNotification --> NotifyingStudBooks : "job creado\n/ continuar con stud books"

state NotifyingStudBooks {
    entry: notificar registro a stud books
    do: enviar datos genealógicos
    exit: retornar resultado
}

NotifyingStudBooks --> EmittingEvents : "stud books notificados\n/ emitir eventos"
NotifyingStudBooks --> EventPending : "stud books no disponibles\n/ bufferizar"

state EmittingEvents {
    entry: crear CloudEvents
    do: publicar NacimientoRegistrado
    do: publicar CertificadoEmitido
    do: publicar GenealogiaValidada
    do: publicar DNAVerificado (si aplica)
    exit: confirmar publicación
}

EmittingEvents --> Completed : "eventos emitidos\n/ retornar resultado"
EmittingEvents --> EventPending : "Kafka falla\n/ buffer + retry"

state Completed {
    entry: retornar HTTP 201 Created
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

note right of ValidatingParents
  **Regiones Ortogonales:**
  - Validar Madre
  - Validar Padre
  Ejecución en paralelo
end note

note right of NotifyingStakeholders
  **Regiones Ortogonales:**
  - Notificar Propietario
  - Notificar Coordinador
  - Notificar Veterinario
  Ejecución en paralelo
end note

note right of EmittingCertificate
  **Certificado con Validez Legal:**
  - Información genealógica
  - Identificadores provisionales
  - Fecha y lugar de nacimiento
  - Firma PQC + LTV
end note

note right of SealingCertificate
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
| **Total de estados** | 23 |
| **Estados simples** | 13 |
| **Estados compuestos** | 10 (ValidatingParents, ValidatingWithStudBook, HandlingFallbackManual, PendingManual, ProcessingDNA, HandlingDNAFailure, EmittingCertificate, HandlingFallbackCertificate, SealingCertificate, NotifyingStakeholders, NotifyingSENASA, HandlingFallbackNotification, NotifyingStudBooks, EmittingEvents) |
| **Pseudostados** | 5 (Initial, Final, History, Junction, Choice) |
| **Transiciones** | 70+ |
| **Transiciones con guardas** | 40 |
| **Transiciones con efectos** | 70+ |
| **Entry actions** | 23 |
| **Exit actions** | 23 |
| **Do activities** | 50+ |
| **Regiones ortogonales** | 6 |
| **Duración total estimada (p50)** | < 2000ms (registro completo sin DNA) |
| **Duración total estimada (p95)** | < 3500ms (con validación stud book) |
| **Duración total estimada (p99)** | < 5000ms (con DNA verification) |

---

## 6. Máquina de Estados del Nacimiento (Vista de Ciclo de Vida)

### 6.1. Diagrama de Estados del Nacimiento

```plantuml
@startuml UC06_Nacimiento_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados del Nacimiento — Vista de Ciclo de Vida (疾風)

[*] --> Registrado : "UC06: Registro de nacimiento\n(creación inicial)"

Registrado --> PendienteValidacion : "UC06: Iniciar validación\ngenealógica"

PendienteValidacion --> Validado : "UC06: Stud book valida\ngenealogía"
PendienteValidacion --> PendienteManual : "UC06: Stud book no disponible\nfallback a manual"
PendienteValidacion --> DuplicadoDetectado : "UMA-05: Duplicado\ndetectado"

PendienteManual --> Validado : "UC06: Validación manual\ncompletada"
PendienteManual --> Rechazado : "UC06: Validación manual\nrechazada"

Validado --> ConDNA : "UC06: DNA verificado\n(parentesco confirmado)"
Validado --> SinDNA : "UC06: DNA no solicitado\no no disponible"

ConDNA --> Cancelado : "UC06: Cancelación\nsolicitada"
SinDNA --> Cancelado : "UC06: Cancelación\nsolicitada"
DuplicadoDetectado --> Cancelado : "UC06: Duplicado\nresuelto"
Rechazado --> Cancelado : "UC06: Rechazo\nconfirmado"

note right of Registrado
  **Estado Inicial:**
  - Nacimiento registrado
  - Información básica completa
  - UELN provisional asignado
  - Código de caso asignado
end note

note right of PendienteValidacion
  **Validación en Proceso:**
  - Stud book consultado
  - Pureza de raza en validación
  - Líneas de sangre en validación
end note

note right of PendienteManual
  **Validación Manual:**
  - Stud book no disponible
  - Ticket creado
  - Validador humano asignado
end note

note right of Validado
  **Genealogía Validada:**
  - Stud book confirmó pureza
  - Líneas de sangre validadas
  - Certificado puede emitirse
end note

note right of ConDNA
  **DNA Verificado:**
  - Parentesco confirmado
  - Laboratorio certificado
  - Probabilidad > 99%
end note

note right of SinDNA
  **Sin Verificación DNA:**
  - DNA no solicitado
  - O DNA no disponible
  - Parentesco por declaración
end note

note right of DuplicadoDetectado
  **Duplicado Detectado:**
  - UMA-05 detectó duplicado
  - Registro bloqueado
  - Requiere resolución
end note

note right of Rechazado
  **Validación Rechazada:**
  - Stud book rechazó genealogía
  - O validación manual rechazó
  - Requiere corrección
end note

note right of Cancelado
  **Estado Final:**
  - Nacimiento cancelado
  - Audit trail preservado
  - Certificado revocado (si existía)
end note

@enduml
```

### 6.2. Descripción de Estados del Nacimiento

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Registrado** | Nacimiento registrado con información básica | Trigger de registro | PendienteValidacion, DuplicadoDetectado | Segundos |
| **PendienteValidacion** | Validación genealógica en proceso con stud book | Inicio de validación | Validado, PendienteManual, DuplicadoDetectado | Minutos a horas |
| **PendienteManual** | Validación manual en proceso (fallback) | Stud book no disponible | Validado, Rechazado | Horas a días |
| **Validado** | Genealogía validada exitosamente | Validación completada | ConDNA, SinDNA | Permanente |
| **ConDNA** | DNA verificado (parentesco confirmado) | DNA completado | Cancelado | Permanente |
| **SinDNA** | DNA no verificado (no solicitado o no disponible) | DNA no realizado | Cancelado | Permanente |
| **DuplicadoDetectado** | Duplicado detectado por UMA-05 | UMA-05 detecta | Cancelado | Variable |
| **Rechazado** | Validación rechazada | Validación falla | Cancelado | Variable |
| **Cancelado** | Nacimiento cancelado | Cancelación solicitada | — (estado final) | Permanente |

### 6.3. Transiciones del Nacimiento

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Registrado` | Trigger de registro | — | Crear registro en nacimientos |
| `Registrado → PendienteValidacion` | Iniciar validación | `[estudio genealógico requerido]` | Consultar stud book |
| `Registrado → DuplicadoDetectado` | UMA-05 detecta duplicado | `[score > 0.95]` | Bloquear registro |
| `PendienteValidacion → Validado` | Stud book valida | `[pureza confirmada]` | Actualizar estado |
| `PendienteValidacion → PendienteManual` | Stud book no disponible | `[timeout OR error]` | Crear ticket manual |
| `PendienteValidacion → DuplicadoDetectado` | UMA-05 detecta duplicado | `[score > 0.95]` | Bloquear registro |
| `PendienteManual → Validado` | Validación manual completada | `[validador aprueba]` | Actualizar estado |
| `PendienteManual → Rechazado` | Validación manual rechazada | `[validador rechaza]` | Actualizar estado |
| `Validado → ConDNA` | DNA verificado | `[resultado DNA válido]` | Actualizar estado |
| `Validado → SinDNA` | DNA no solicitado | `[DNA no requerido]` | Actualizar estado |
| `ConDNA → Cancelado` | Cancelación solicitada | `[actor autorizado]` | Revocar certificado |
| `SinDNA → Cancelado` | Cancelación solicitada | `[actor autorizado]` | Revocar certificado |
| `DuplicadoDetectado → Cancelado` | Duplicado resuelto | `[resolución completada]` | Cancelar registro |
| `Rechazado → Cancelado` | Rechazo confirmado | `[rechazo confirmado]` | Cancelar registro |

### 6.4. Invariantes de la Máquina del Nacimiento

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-NAC-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `Nacimiento.esTransicionValida()` |
| **INV-NAC-002** | Estados finales son terminales | No hay transiciones salientes de Cancelado | `estado == Cancelado → no tiene transiciones` |
| **INV-NAC-003** | Historial completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-NAC-004** | Validación requerida | Nacimiento debe pasar por validación antes de certificado | `estado in [Validado, ConDNA, SinDNA] → certificado puede emitirse` |
| **INV-NAC-005** | DNA opcional | DNA no es obligatorio para registro | `estado in [ConDNA, SinDNA] → ambos válidos` |
| **INV-NAC-006** | Duplicado bloquea | Duplicado detectado bloquea registro | `estado == DuplicadoDetectado → no puede avanzar` |
| **INV-NAC-007** | Cancelación autorizada | Solo actores autorizados pueden cancelar | `actor tiene permiso uma:nacimiento:cancel` |
| **INV-NAC-008** | Audit trail inmutable | Todas las transiciones deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |
| **INV-NAC-009** | UELN único | UELN provisional debe ser único | `!nacimientoRepository.existsByUeln(ueln)` |
| **INV-NAC-010** | Código único | Código de caso debe ser único | `!nacimientoRepository.existsByCodigo(codigo)` |

---

## 7. Máquina de Estados de ValidaciónGenealogica

### 7.1. Diagrama de Estados de ValidaciónGenealogica

```plantuml
@startuml UC06_ValidacionGenealogica_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados de ValidaciónGenealogica (疾風)

[*] --> Pendiente : "UC06: Crear validación\nal registrar nacimiento"

Pendiente --> EnProceso : "UC06: Iniciar validación\ncon stud book"

EnProceso --> Validada : "Stud book confirma\npureza de raza"
EnProceso --> Rechazada : "Stud book rechaza\npureza de raza"
EnProceso --> PendienteManual : "Stud book no disponible\no timeout"

PendientManual --> TicketCreado : "UC06: Crear ticket\nde validación manual"

TicketCreado --> Validada : "Validador humano\naprueba genealogía"
TicketCreado --> Rechazada : "Validador humano\nrechaza genealogía"

Validada --> [*] : "Estado final\n(genealogía validada)"
Rechazada --> [*] : "Estado final\n(genealogía rechazada)"

note right of Pendiente
  **Estado Inicial:**
  - Validación creada
  - Stud book no consultado
  - Esperando inicio
end note

note right of EnProceso
  **Validación en Proceso:**
  - Stud book consultado
  - Pureza de raza en validación
  - Líneas de sangre en validación
  - Timeout: 2000ms
end note

note right of PendienteManual
  **Fallback a Manual:**
  - Stud book no disponible
  - Circuit breaker abierto
  - Requiere validación humana
end note

note right of TicketCreado
  **Ticket Creado:**
  - Ticket de validación manual
  - Validador humano asignado
  - SLA: 24h
end note

note right of Validada
  **Validación Exitosa:**
  - Pureza de raza confirmada
  - Líneas de sangre validadas
  - Audit trail firmado
end note

note right of Rechazada
  **Validación Rechazada:**
  - Pureza de raza rechazada
  - O líneas de sangre inconsistentes
  - Requiere corrección
end note

@enduml
```

### 7.2. Descripción de Estados de ValidaciónGenealogica

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Pendiente** | Validación creada pero no iniciada | Creación de validación | EnProceso | Segundos |
| **EnProceso** | Validación en curso con stud book | Inicio de validación | Validada, Rechazada, PendienteManual | Segundos a minutos |
| **PendienteManual** | Fallback a validación manual | Stud book no disponible | TicketCreado | Minutos |
| **TicketCreado** | Ticket de validación manual creado | Ticket asignado | Validada, Rechazada | Horas a días |
| **Validada** | Validación completada exitosamente | Stud book o validador humano aprueba | — (estado final) | Permanente |
| **Rechazada** | Validación rechazada | Stud book o validador humano rechaza | — (estado final) | Permanente |

### 7.3. Transiciones de ValidaciónGenealogica

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Pendiente` | Crear validación | — | Crear registro en validaciones_genealogicas |
| `Pendiente → EnProceso` | Iniciar validación | — | Consultar stud book |
| `EnProceso → Validada` | Stud book valida | `[pureza confirmada]` | Actualizar estado, firmar audit entry |
| `EnProceso → Rechazada` | Stud book rechaza | `[pureza rechazada]` | Actualizar estado, firmar audit entry |
| `EnProceso → PendienteManual` | Stud book no disponible | `[timeout OR error]` | Activar fallback |
| `PendienteManual → TicketCreado` | Crear ticket | — | Asignar validador humano |
| `TicketCreado → Validada` | Validador humano aprueba | `[aprobación]` | Actualizar estado, firmar audit entry |
| `TicketCreado → Rechazada` | Validador humano rechaza | `[rechazo]` | Actualizar estado, firmar audit entry |

### 7.4. Invariantes de la Máquina de ValidaciónGenealogica

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-VAL-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `ValidacionGenealogica.esTransicionValida()` |
| **INV-VAL-002** | Estados finales son terminales | No hay transiciones salientes de Validada o Rechazada | `estado in [Validada, Rechazada] → no tiene transiciones` |
| **INV-VAL-003** | Audit trail completo | Todas las transiciones quedan registradas | `auditEntries.length >= transicionesRealizadas` |
| **INV-VAL-004** | Ticket si pendiente manual | Si estado es PendienteManual o TicketCreado, ticket debe existir | `estado in [PendienteManual, TicketCreado] → ticketValidacionManual != null` |
| **INV-VAL-005** | Pureza si validada | Si estado es Validada, pureza debe estar definida | `estado == Validada → purezaRaza != null` |
| **INV-VAL-006** | Fecha si validada o rechazada | Si estado es Validada o Rechazada, fecha debe estar definida | `estado in [Validada, Rechazada] → fechaValidacion != null` |
| **INV-VAL-007** | Audit entry firmado | Todas las audit entries deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |

---

## 8. Máquina de Estados de VerificacionDNA

### 8.1. Diagrama de Estados de VerificacionDNA

```plantuml
@startuml UC06_VerificacionDNA_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados de VerificacionDNA (疾風)

[*] --> NoSolicitado : "UC06: Nacimiento registrado\nsin DNA"

NoSolicitado --> Solicitado : "Veterinario solicita\nverificación DNA"

Solicitado --> MuestrasTomadas : "Veterinario toma\nmuestras de DNA"

MuestrasTomadas --> EnProceso : "Muestras enviadas a\nlaboratorio certificado"

EnProceso --> Verificado : "Laboratorio confirma\nparentesco (>99%)"
EnProceso --> Inconsistente : "Laboratorio detecta\ninconsistencia"
EnProceso --> Fallido : "Laboratorio no puede\nprocesar muestras"

Verificado --> [*] : "Estado final\n(DNA verificado)"
Inconsistente --> [*] : "Estado final\n(DNA inconsistente)"
Fallido --> [*] : "Estado final\n(DNA fallido)"

note right of NoSolicitado
  **Estado Inicial:**
  - DNA no solicitado
  - Nacimiento registrado
  - Parentesco por declaración
end note

note right of Solicitado
  **DNA Solicitado:**
  - Veterinario solicita verificación
  - Consentimiento obtenido
  - GDPR Art. 9 compliance
end note

note right of MuestrasTomadas
  **Muestras Tomadas:**
  - Muestras de potro, madre, padre
  - Cifradas con AES-256-GCM
  - ZKP proof generado
end note

note right of EnProceso
  **En Proceso:**
  - Laboratorio certificado procesa
  - Tiempo: días a semanas
  - Audit trail actualizado
end note

note right of Verificado
  **DNA Verificado:**
  - Parentesco confirmado
  - Probabilidad > 99%
  - Resultado cifrado
end note

note right of Inconsistente
  **DNA Inconsistente:**
  - Parentesco no confirmado
  - Alerta a coordinador
  - Ticket de revisión creado
end note

note right of Fallido
  **DNA Fallido:**
  - Laboratorio no puede procesar
  - Muestras dañadas
  - O laboratorio no disponible
end note

@enduml
```

### 8.2. Descripción de Estados de VerificacionDNA

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **NoSolicitado** | DNA no solicitado | Registro de nacimiento | Solicitado | Permanente (hasta solicitud) |
| **Solicitado** | DNA solicitado por veterinario | Solicitud de veterinario | MuestrasTomadas | Minutos |
| **MuestrasTomadas** | Muestras tomadas y cifradas | Veterinario toma muestras | EnProceso | Minutos a horas |
| **EnProceso** | Laboratorio procesando muestras | Muestras enviadas | Verificado, Inconsistente, Fallido | Días a semanas |
| **Verificado** | DNA verificado (parentesco confirmado) | Laboratorio confirma | — (estado final) | Permanente |
| **Inconsistente** | DNA inconsistente (parentesco no confirmado) | Laboratorio detecta inconsistencia | — (estado final) | Permanente |
| **Fallido** | DNA fallido (laboratorio no puede procesar) | Laboratorio falla | — (estado final) | Permanente |

### 8.3. Transiciones de VerificacionDNA

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → NoSolicitado` | Registro de nacimiento | — | Crear registro en verificaciones_dna |
| `NoSolicitado → Solicitado` | Veterinario solicita | `[consentimiento válido]` | Cifrar datos con AES-256-GCM |
| `Solicitado → MuestrasTomadas` | Veterinario toma muestras | — | Generar ZKP proof |
| `MuestrasTomadas → EnProceso` | Muestras enviadas | — | Notificar laboratorio |
| `EnProceso → Verificado` | Laboratorio confirma | `[probabilidad > 99%]` | Actualizar estado, firmar audit entry |
| `EnProceso → Inconsistente` | Laboratorio detecta inconsistencia | `[probabilidad < 99%]` | Actualizar estado, alertar coordinador |
| `EnProceso → Fallido` | Laboratorio falla | `[error de procesamiento]` | Actualizar estado, notificar veterinario |

### 8.4. Invariantes de la Máquina de VerificacionDNA

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-DNA-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `VerificacionDNA.esTransicionValida()` |
| **INV-DNA-002** | Estados finales son terminales | No hay transiciones salientes de Verificado, Inconsistente, Fallido | `estado in [Verificado, Inconsistente, Fallido] → no tiene transiciones` |
| **INV-DNA-003** | Consentimiento obligatorio | DNA requiere consentimiento explícito (GDPR Art. 9) | `estado != NoSolicitado → consentimientoValido == true` |
| **INV-DNA-004** | Datos cifrados | Datos DNA deben estar cifrados con AES-256-GCM | `datosCifrados.encrypted == true` |
| **INV-DNA-005** | ZKP proof | ZKP proof debe existir si muestras tomadas | `estado in [MuestrasTomadas, EnProceso, Verificado, Inconsistente, Fallido] → zkpProof != null` |
| **INV-DNA-006** | Resultado si verificado | Si estado es Verificado, resultado debe existir | `estado == Verificado → resultadoDNA != null` |
| **INV-DNA-007** | Fecha resultado si completado | Si estado es Verificado, Inconsistente o Fallido, fecha debe existir | `estado in [Verificado, Inconsistente, Fallido] → fechaResultado != null` |
| **INV-DNA-008** | Laboratorio certificado | Laboratorio debe estar en lista blanca | `laboratorioId in laboratoriosCertificados` |
| **INV-DNA-009** | Veterinario con DID | Veterinario debe tener DID válido | `veterinarioDID.valido() == true` |
| **INV-DNA-010** | Audit trail firmado | Todas las audit entries deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |

---

## 9. Máquina de Estados de CertificadoNacimiento

### 9.1. Diagrama de Estados de CertificadoNacimiento

```plantuml
@startuml UC06_Certificado_States
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Máquina de Estados de CertificadoNacimiento (疾風)

[*] --> Pendiente : "UC06: Nacimiento validado\n(certificado puede emitirse)"

Pendiente --> Emitiendo : "UC06: Iniciar emisión\nde certificado"

Emitiendo --> Temporal : "KIZUSHI no disponible\n(emergencia)"
Emitiendo --> Permanente : "KIZUSHI disponible\n(certificado sellado)"

Temporal --> Reintentando : "Job de reintento\nprogramado"

Reintentando --> Permanente : "Reintento exitoso\n(KIZUSHI disponible)"
Reintentando --> Temporal : "Reintento falla\n(KIZUSHI no disponible)"
Reintentando --> Expirado : "30 días pasan\n(sin reintento exitoso)"

Permanente --> Expirado : "Revocación\nsolicitada"
Temporal --> Expirado : "30 días pasan\n(validez expirada)"

Expirado --> [*] : "Estado final\n(certificado expirado)"
Permanente --> [*] : "Estado final\n(certificado permanente)"

note right of Pendiente
  **Estado Inicial:**
  - Certificado no emitido
  - Nacimiento validado
  - Esperando emisión
end note

note right of Emitiendo
  **Emisión en Proceso:**
  - Generando contenido
  - Incluyendo información genealógica
  - Preparando firma PQC
end note

note right of Temporal
  **Certificado Temporal:**
  - Validez: 30 días
  - KIZUSHI no disponible
  - Job de reintento creado
end note

note right of Permanente
  **Certificado Permanente:**
  - Validez: 20+ años
  - Firma PQC + LTV
  - Almacenado en KIZUSHI WORM
end note

note right of Reintentando
  **Reintento en Proceso:**
  - Job programado
  - Exponential backoff
  - Máximo 5 reintentos
end note

note right of Expirado
  **Certificado Expirado:**
  - Validez expirada
  - Revocado
  - Audit trail preservado
end note

@enduml
```

### 9.2. Descripción de Estados de CertificadoNacimiento

| Estado | Descripción | Entradas Posibles | Salidas Posibles | Duración Típica |
|--------|-------------|-------------------|------------------|-----------------|
| **Pendiente** | Certificado no emitido | Nacimiento validado | Emitiendo | Permanente (hasta emisión) |
| **Emitiendo** | Certificado en proceso de emisión | Inicio de emisión | Temporal, Permanente | Segundos |
| **Temporal** | Certificado temporal emitido (30 días) | KIZUSHI no disponible | Reintentando, Expirado | 30 días máximo |
| **Permanente** | Certificado permanente emitido | KIZUSHI disponible | Expirado | 20+ años |
| **Reintentando** | Reintento de emisión permanente en proceso | Job de reintento | Permanente, Temporal, Expirado | Minutos a horas |
| **Expirado** | Certificado expirado o revocado | Validez expirada o revocación | — (estado final) | Permanente |

### 9.3. Transiciones de CertificadoNacimiento

| Transición | Evento Trigger | Guarda | Efecto |
|------------|----------------|--------|--------|
| `[*] → Pendiente` | Nacimiento validado | — | Crear registro en certificados_nacimiento |
| `Pendiente → Emitiendo` | Iniciar emisión | — | Generar contenido |
| `Emitiendo → Temporal` | KIZUSHI no disponible | `[timeout OR error]` | Emitir certificado temporal |
| `Emitiendo → Permanente` | KIZUSHI disponible | `[success]` | Sellar con PQC + LTV |
| `Temporal → Reintentando` | Job de reintento | — | Programar reintento |
| `Reintentando → Permanente` | Reintento exitoso | `[KIZUSHI disponible]` | Sellar con PQC + LTV |
| `Reintentando → Temporal` | Reintento falla | `[KIZUSHI no disponible]` | Actualizar fecha de expiración |
| `Reintentando → Expirado` | 30 días pasan | `[fecha actual > fecha expiración]` | Marcar como expirado |
| `Temporal → Expirado` | 30 días pasan | `[fecha actual > fecha expiración]` | Marcar como expirado |
| `Permanente → Expirado` | Revocación solicitada | `[actor autorizado]` | Revocar certificado |

### 9.4. Invariantes de la Máquina de CertificadoNacimiento

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-CERT-001** | Transiciones válidas | Solo transiciones permitidas por la máquina | `CertificadoNacimiento.esTransicionValida()` |
| **INV-CERT-002** | Estados finales son terminales | No hay transiciones salientes de Expirado o Permanente (sin revocación) | `estado in [Expirado] → no tiene transiciones` |
| **INV-CERT-003** | Temporal con expiración | Si tipo es Temporal, fecha de expiración debe existir | `tipo == Temporal → fechaExpiracion != null` |
| **INV-CERT-004** | Temporal <= 30 días | Si tipo es Temporal, validez debe ser <= 30 días | `tipo == Temporal → (fechaExpiracion - fechaEmision) <= 30 days` |
| **INV-CERT-005** | Permanente sin expiración | Si tipo es Permanente, fecha de expiración no debe existir | `tipo == Permanente → fechaExpiracion == null` |
| **INV-CERT-006** | Firma PQC si permanente | Si tipo es Permanente, firma PQC debe existir | `tipo == Permanente → firmaPQC != null` |
| **INV-CERT-007** | LTV Archive si permanente | Si tipo es Permanente, LTV archive debe existir | `tipo == Permanente → ltvArchiveRef != null` |
| **INV-CERT-008** | Audit trail firmado | Todas las audit entries deben estar firmadas con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |
| **INV-CERT-009** | Job de reintento si temporal | Si tipo es Temporal, job de reintento debe existir | `tipo == Temporal → jobReintento != null` |
| **INV-CERT-010** | Revocación autorizada | Solo actores autorizados pueden revocar | `actor tiene permiso uma:certificado:revoke` |

---

## 10. Descripción Detallada de Estados del Proceso

### 10.1. Estado: Idle

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-001` |
| **Nombre** | Idle |
| **Tipo** | Estado inicial |
| **Descripción** | Estado de espera antes de recibir trigger de registro |
| **Entry Action** | `inicializar contexto de registro` |
| **Do Activity** | `esperar trigger desde UI` |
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

### 10.2. Estado: ValidatingAuth

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-002` |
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

### 10.3. Estado: ValidatingPerms

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-003` |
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
| T-005 | `permisos OK` | `[actor tiene uma:nacimiento:register]` | `/ validar padres` | ValidatingParents |
| T-006 | `permisos insuficientes` | `[actor no tiene permisos]` | `/ retornar 403` | Failed |

---

### 10.4. Estado: ValidatingParents (Compuesto con Regiones Ortogonales)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-004` |
| **Nombre** | ValidatingParents |
| **Tipo** | Estado compuesto con regiones ortogonales |
| **Descripción** | Validación de madre y padre en paralelo |
| **Entry Action** | `cargar datos de madre y padre` |
| **Do Activity** | `validar madre` |
| **Do Activity** | `validar padre` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 200ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-009 a RF-014 |
| **RNFs Relacionados** | RNF-031 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Validar Madre** | Validar que madre existe, está activa y tiene IDs verificados | < 100ms |
| **Validar Padre** | Validar que padre existe, está activo y tiene IDs verificados | < 100ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-007 | `ambos padres OK` | `[madre.valida AND padre.valida]` | `/ validar compatibilidad` | ValidatingCompatibility |
| T-008 | `algún padre inválido` | `[!madre.valida OR !padre.valida]` | `/ retornar 404` | Failed |

---

### 10.5. Estado: ValidatingCompatibility

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-005` |
| **Nombre** | ValidatingCompatibility |
| **Tipo** | Estado simple |
| **Descripción** | Validación de compatibilidad de razas entre madre y padre |
| **Entry Action** | `consultar catálogo de compatibilidad de razas` |
| **Do Activity** | `validar compatibilidad` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 50ms |
| **Timeout** | 200ms |
| **RFs Relacionados** | RF-015 |
| **RNFs Relacionados** | RNF-031 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-009 | `razas compatibles` | `[madre.raza.esCompatibleCon(padre.raza)]` | `/ detectar duplicados` | DetectingDuplicates |
| T-010 | `razas incompatibles` | `[!madre.raza.esCompatibleCon(padre.raza)]` | `/ retornar 400` | Failed |

---

### 10.6. Estado: DetectingDuplicates

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-006` |
| **Nombre** | DetectingDuplicates |
| **Tipo** | Estado simple |
| **Descripción** | Detección de duplicados con UMA-05 |
| **Entry Action** | `integrar con UMA-05` |
| **Do Activity** | `solicitar detección de duplicados` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 1000ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-045, RF-046 |
| **RNFs Relacionados** | RNF-010 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-011 | `sin duplicados` | `[!UMA05.detectaDuplicado]` | `/ asignar identificadores` | AssigningIdentifiers |
| T-012 | `duplicado detectado` | `[UMA05.detectaDuplicado]` | `/ retornar 409` | Failed |

---

### 10.7. Estado: AssigningIdentifiers

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-007` |
| **Nombre** | AssigningIdentifiers |
| **Tipo** | Estado simple |
| **Descripción** | Asignación de UELN provisional y código de caso únicos |
| **Entry Action** | `generar UELN provisional` |
| **Do Activity** | `generar código de caso único` |
| **Exit Action** | `retornar identificadores` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-017, RF-018, RF-019, RF-020 |
| **RNFs Relacionados** | RNF-004 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-013 | `identificadores asignados` | `[UELN único AND código único]` | `/ crear registro` | CreatingNacimiento |

---

### 10.8. Estado: CreatingNacimiento

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-008` |
| **Nombre** | CreatingNacimiento |
| **Tipo** | Estado simple |
| **Descripción** | Creación del registro de nacimiento en base de datos |
| **Entry Action** | `crear registro de nacimiento` |
| **Do Activity** | `persistir en BD` |
| **Exit Action** | `retornar nacimiento creado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001 a RF-008 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-014 | `nacimiento creado` | `[BD commit OK]` | `/ registrar genealogía` | RegisteringGenealogy |
| T-015 | `error en BD` | `[BD error]` | `/ retornar 500` | Failed |

---

### 10.9. Estado: RegisteringGenealogy

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-009` |
| **Nombre** | RegisteringGenealogy |
| **Tipo** | Estado simple |
| **Descripción** | Registro de relación genealógica en UMA-11 |
| **Entry Action** | `integrar con UMA-11` |
| **Do Activity** | `registrar relación padre-madre-hijo` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-047, RF-048 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-016 | `genealogía registrada` | `[UMA11 confirma]` | `/ validar con stud book` | ValidatingWithStudBook |
| T-017 | `UMA-11 no disponible` | `[UMA11 timeout OR error]` | `/ bufferizar` | EventPending |

---

### 10.10. Estado: ValidatingWithStudBook

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-010` |
| **Nombre** | ValidatingWithStudBook |
| **Tipo** | Estado simple |
| **Descripción** | Validación de genealogía con stud book oficial |
| **Entry Action** | `consultar stud book oficial` |
| **Do Activity** | `validar pureza de raza` |
| **Do Activity** | `validar líneas de sangre` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 3000ms |
| **RFs Relacionados** | RF-021, RF-022, RF-023 |
| **RNFs Relacionados** | RNF-004 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-018 | `validación exitosa` | `[stud book confirma]` | `/ procesar DNA` | ProcessingDNA |
| T-019 | `stud book no disponible` | `[timeout OR error]` | `/ activar fallback` | HandlingFallbackManual |
| T-020 | `validación pendiente` | `[stud book responde pero no valida]` | `/ crear ticket` | PendingManual |

---

### 10.11. Estado: HandlingFallbackManual

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-011` |
| **Nombre** | HandlingFallbackManual |
| **Tipo** | Estado simple |
| **Descripción** | Fallback a validación manual cuando stud book no está disponible |
| **Entry Action** | `activar validación manual` |
| **Do Activity** | `crear ticket de validación` |
| **Do Activity** | `notificar a coordinador` |
| **Exit Action** | `retornar ticket creado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-024, RF-025 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-021 | `ticket creado` | — | `/ continuar con DNA` | ProcessingDNA |

---

### 10.12. Estado: PendingManual

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-012` |
| **Nombre** | PendingManual |
| **Tipo** | Estado simple |
| **Descripción** | Validación genealógica pendiente de validación manual |
| **Entry Action** | `marcar como pendiente` |
| **Do Activity** | `esperar validación manual` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 24h |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-024, RF-025 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-022 | `validación manual completada` | `[validador aprueba]` | `/ continuar con DNA` | ProcessingDNA |
| T-023 | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | Failed |

---

### 10.13. Estado: ProcessingDNA

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-013` |
| **Nombre** | ProcessingDNA |
| **Tipo** | Estado simple |
| **Descripción** | Procesamiento de verificación DNA (opcional) |
| **Entry Action** | `verificar si DNA fue solicitado` |
| **Do Activity** | `procesar resultado DNA` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable (días a semanas) |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-026 a RF-030 |
| **RNFs Relacionados** | RNF-004, RNF-036 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-024 | `DNA verificado o no solicitado` | `[!DNA solicitado OR DNA válido]` | `/ emitir certificado` | EmittingCertificate |
| T-025 | `DNA falló` | `[DNA error]` | `/ manejar fallo` | HandlingDNAFailure |

---

### 10.14. Estado: HandlingDNAFailure

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-014` |
| **Nombre** | HandlingDNAFailure |
| **Tipo** | Estado simple |
| **Descripción** | Manejo de fallo en verificación DNA |
| **Entry Action** | `marcar como DNA fallido` |
| **Do Activity** | `notificar a veterinario` |
| **Do Activity** | `alertar a coordinador` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-030 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-026 | `DNA fallido` | — | `/ continuar sin DNA` | EmittingCertificate |

---

### 10.15. Estado: EmittingCertificate

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-015` |
| **Nombre** | EmittingCertificate |
| **Tipo** | Estado simple |
| **Descripción** | Emisión de certificado de nacimiento con validez legal |
| **Entry Action** | `generar certificado de nacimiento` |
| **Do Activity** | `incluir información genealógica` |
| **Do Activity** | `incluir identificadores` |
| **Exit Action** | `retornar certificado` |
| **SLA** | < 1000ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-031 a RF-034 |
| **RNFs Relacionados** | RNF-006 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-027 | `certificado generado` | — | `/ sellar con PQC` | SealingCertificate |
| T-028 | `KIZUSHI no disponible` | `[timeout OR error]` | `/ activar fallback` | HandlingFallbackCertificate |

---

### 10.16. Estado: HandlingFallbackCertificate

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-016` |
| **Nombre** | HandlingFallbackCertificate |
| **Tipo** | Estado simple |
| **Descripción** | Fallback a certificado temporal cuando KIZUSHI no está disponible |
| **Entry Action** | `emitir certificado temporal` |
| **Do Activity** | `establecer validez 30 días` |
| **Do Activity** | `crear job de reintento` |
| **Exit Action** | `retornar certificado temporal` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-037, RF-038 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-029 | `certificado temporal emitido` | — | `/ notificar stakeholders` | NotifyingStakeholders |

---

### 10.17. Estado: SealingCertificate

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-017` |
| **Nombre** | SealingCertificate |
| **Tipo** | Estado simple |
| **Descripción** | Sellado criptográfico del certificado con PQC + LTV |
| **Entry Action** | `calcular hash SHA-512 del certificado` |
| **Do Activity** | `firmar con Ed25519` |
| **Do Activity** | `firmar con ML-DSA-65` |
| **Do Activity** | `obtener timestamp RFC 3161 de TSA` |
| **Do Activity** | `crear LTV Archive RFC 3126` |
| **Do Activity** | `almacenar en S3 WORM` |
| **Exit Action** | `retornar ltv_archive_ref` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-035, RF-036 |
| **RNFs Relacionados** | RNF-062, RNF-063 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-030 | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | NotifyingStakeholders |
| T-031 | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

### 10.18. Estado: NotifyingStakeholders (Compuesto con Regiones Ortogonales)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-018` |
| **Nombre** | NotifyingStakeholders |
| **Tipo** | Estado compuesto con regiones ortogonales |
| **Descripción** | Notificación a stakeholders (propietario, coordinador, veterinario) |
| **Entry Action** | `preparar notificaciones` |
| **Do Activity** | `notificar al propietario` |
| **Do Activity** | `notificar al coordinador` |
| **Do Activity** | `notificar al veterinario` |
| **Exit Action** | `confirmar notificaciones` |
| **SLA** | < 500ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-041, RF-042 |
| **RNFs Relacionados** | RNF-019 |

**Regiones Ortogonales:**

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificar al Propietario** | Notificación al propietario del equino | < 500ms | 2000ms |
| **Notificar al Coordinador** | Notificación al coordinador del santuario | < 500ms | 2000ms |
| **Notificar al Veterinario** | Notificación al veterinario (si DNA) | < 500ms | 2000ms |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-032 | `notificaciones enviadas` | `[todas confirmadas]` | `/ notificar SENASA` | NotifyingSENASA |
| T-033 | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | NotifyingSENASA |

---

### 10.19. Estado: NotifyingSENASA

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-019` |
| **Nombre** | NotifyingSENASA |
| **Tipo** | Estado simple |
| **Descripción** | Notificación de nacimiento a SENASA |
| **Entry Action** | `notificar nacimiento a SENASA` |
| **Do Activity** | `enviar datos oficiales` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 3000ms |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-034 | `SENASA notificado` | `[SENASA confirma]` | `/ notificar stud books` | NotifyingStudBooks |
| T-035 | `SENASA no disponible` | `[timeout OR error]` | `/ activar fallback` | HandlingFallbackNotification |

---

### 10.20. Estado: HandlingFallbackNotification

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-020` |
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
| T-036 | `job creado` | — | `/ continuar con stud books` | NotifyingStudBooks |

---

### 10.21. Estado: NotifyingStudBooks

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-021` |
| **Nombre** | NotifyingStudBooks |
| **Tipo** | Estado simple |
| **Descripción** | Notificación de registro a stud books |
| **Entry Action** | `notificar registro a stud books` |
| **Do Activity** | `enviar datos genealógicos` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 3000ms |
| **RFs Relacionados** | RF-040 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-037 | `stud books notificados` | `[stud books confirman]` | `/ emitir eventos` | EmittingEvents |
| T-038 | `stud books no disponibles` | `[timeout OR error]` | `/ bufferizar` | EventPending |

---

### 10.22. Estado: EmittingEvents

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-022` |
| **Nombre** | EmittingEvents |
| **Tipo** | Estado simple |
| **Descripción** | Emisión de eventos de dominio en Kafka |
| **Entry Action** | `crear CloudEvents` |
| **Do Activity** | `publicar NacimientoRegistrado` |
| **Do Activity** | `publicar CertificadoEmitido` |
| **Do Activity** | `publicar GenealogiaValidada` |
| **Do Activity** | `publicar DNAVerificado (si aplica)` |
| **Exit Action** | `confirmar publicación` |
| **SLA** | < 20ms (asíncrono) |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-054 a RF-056 |
| **RNFs Relacionados** | RNF-051 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-039 | `eventos emitidos` | `[ack de Kafka]` | `/ retornar resultado` | Completed |
| T-040 | `Kafka falla` | `[timeout OR error]` | `/ bufferizar + retry` | EventPending |

---

### 10.23. Estados de Fallo

#### Completed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-023` |
| **Nombre** | Completed |
| **Tipo** | Estado final de éxito |
| **Descripción** | Proceso de registro completado exitosamente |
| **Entry Action** | `retornar HTTP 201 Created` |
| **Do Activity** | `notificar a actor` |
| **Do Activity** | `incrementar métricas` |
| **Do Activity** | `loguear en KIZUSHI` |
| **Exit Action** | `limpiar contexto` |

#### Failed

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-024` |
| **Nombre** | Failed |
| **Tipo** | Estado final de fallo |
| **Descripción** | Proceso de registro fallido con error específico |
| **Entry Action** | `loguear error` |
| **Do Activity** | `retornar código HTTP` |
| **Exit Action** | `limpiar contexto` |

#### EventPending

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-025` |
| **Nombre** | EventPending |
| **Tipo** | Estado de recovery |
| **Descripción** | Evento en buffer esperando procesamiento |
| **Entry Action** | `bufferizar evento localmente` |
| **Do Activity** | `retry con exponential backoff (3 intentos)` |
| **Exit Action** | `alertar a SRE si falla` |

#### DLQ (Dead Letter Queue)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-UC06-026` |
| **Nombre** | DLQ |
| **Tipo** | Estado final de fallo crítico |
| **Descripción** | Evento en Dead Letter Queue tras 3 retries fallidos |
| **Entry Action** | `enviar a DLQ` |
| **Do Activity** | `alertar a SRE team (PagerDuty)` |
| **Exit Action** | `esperar intervención manual` |

---

## 11. Descripción Detallada de Estados del Nacimiento

### 11.1. Estado: Registrado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-001` |
| **Nombre** | Registrado |
| **Tipo** | Estado inicial |
| **Descripción** | Nacimiento registrado con información básica |
| **Entry Action** | `crear registro en nacimientos` |
| **Do Activity** | `esperar validación genealógica` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-001 a RF-008 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-041 | `iniciar validación` | `[genealogía requiere validación]` | `/ consultar stud book` | PendienteValidacion |
| T-042 | `duplicado detectado` | `[UMA-05 detecta]` | `/ bloquear registro` | DuplicadoDetectado |

---

### 11.2. Estado: PendienteValidacion

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-002` |
| **Nombre** | PendienteValidacion |
| **Tipo** | Estado simple |
| **Descripción** | Validación genealógica en proceso con stud book |
| **Entry Action** | `consultar stud book` |
| **Do Activity** | `validar pureza de raza` |
| **Do Activity** | `validar líneas de sangre` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 3000ms |
| **RFs Relacionados** | RF-021, RF-022, RF-023 |
| **RNFs Relacionados** | RNF-004 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-043 | `validación exitosa` | `[stud book confirma]` | `/ actualizar estado` | Validado |
| T-044 | `stud book no disponible` | `[timeout OR error]` | `/ activar fallback` | PendienteManual |
| T-045 | `duplicado detectado` | `[UMA-05 detecta]` | `/ bloquear registro` | DuplicadoDetectado |

---

### 11.3. Estado: PendienteManual

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-003` |
| **Nombre** | PendienteManual |
| **Tipo** | Estado simple |
| **Descripción** | Validación manual en proceso (fallback) |
| **Entry Action** | `crear ticket de validación manual` |
| **Do Activity** | `asignar validador humano` |
| **Do Activity** | `esperar validación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 24h |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-024, RF-025 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-046 | `validación manual completada` | `[validador aprueba]` | `/ actualizar estado` | Validado |
| T-047 | `validación manual rechazada` | `[validador rechaza]` | `/ actualizar estado` | Rechazado |
| T-048 | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | Cancelado |

---

### 11.4. Estado: Validado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-004` |
| **Nombre** | Validado |
| **Tipo** | Estado simple |
| **Descripción** | Genealogía validada exitosamente |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `firmar audit entry` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-021, RF-022 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-049 | `DNA verificado` | `[DNA válido]` | `/ actualizar estado` | ConDNA |
| T-050 | `DNA no solicitado` | `[DNA no requerido]` | `/ actualizar estado` | SinDNA |

---

### 11.5. Estado: ConDNA

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-005` |
| **Nombre** | ConDNA |
| **Tipo** | Estado simple |
| **Descripción** | DNA verificado (parentesco confirmado) |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `cifrar datos DNA` |
| **Do Activity** | `generar ZKP proof` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-029 |
| **RNFs Relacionados** | RNF-036 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-051 | `cancelación solicitada` | `[actor autorizado]` | `/ revocar certificado` | Cancelado |

---

### 11.6. Estado: SinDNA

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-006` |
| **Nombre** | SinDNA |
| **Tipo** | Estado simple |
| **Descripción** | DNA no verificado (no solicitado o no disponible) |
| **Entry Action** | `actualizar estado` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-026 |
| **RNFs Relacionados** | RNF-004 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-052 | `cancelación solicitada` | `[actor autorizado]` | `/ revocar certificado` | Cancelado |

---

### 11.7. Estado: DuplicadoDetectado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-007` |
| **Nombre** | DuplicadoDetectado |
| **Tipo** | Estado simple |
| **Descripción** | Duplicado detectado por UMA-05 |
| **Entry Action** | `bloquear registro` |
| **Do Activity** | `notificar a coordinador` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-045, RF-046 |
| **RNFs Relacionados** | RNF-010 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-053 | `duplicado resuelto` | `[resolución completada]` | `/ cancelar registro` | Cancelado |

---

### 11.8. Estado: Rechazado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-008` |
| **Nombre** | Rechazado |
| **Tipo** | Estado simple |
| **Descripción** | Validación rechazada |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `notificar a coordinador` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-024, RF-025 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-054 | `rechazo confirmado` | — | `/ cancelar registro` | Cancelado |

---

### 11.9. Estado: Cancelado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-NAC-009` |
| **Nombre** | Cancelado |
| **Tipo** | Estado final |
| **Descripción** | Nacimiento cancelado |
| **Entry Action** | `revocar certificado (si existe)` |
| **Do Activity** | `preservar audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-049 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-055 | `cancelación completada` | — | `/ retornar resultado` | [*] |

---

## 12. Descripción Detallada de Estados de Validación

### 12.1. Estado: Pendiente (Validación)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-VAL-001` |
| **Nombre** | Pendiente |
| **Tipo** | Estado inicial |
| **Descripción** | Validación creada pero no iniciada |
| **Entry Action** | `crear registro en validaciones_genealogicas` |
| **Do Activity** | `esperar inicio de validación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-021 |
| **RNFs Relacionados** | RNF-008 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-056 | `iniciar validación` | — | `/ consultar stud book` | EnProceso |

---

### 12.2. Estado: EnProceso

| Atributo | Valor |
|----------|-------|
| **ID** | `S-VAL-002` |
| **Nombre** | EnProceso |
| **Tipo** | Estado simple |
| **Descripción** | Validación en curso con stud book |
| **Entry Action** | `consultar stud book oficial` |
| **Do Activity** | `validar pureza de raza` |
| **Do Activity** | `validar líneas de sangre` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 2000ms |
| **Timeout** | 3000ms |
| **RFs Relacionados** | RF-021, RF-022, RF-023 |
| **RNFs Relacionados** | RNF-004 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-057 | `stud book valida` | `[pureza confirmada]` | `/ actualizar estado` | Validada |
| T-058 | `stud book rechaza` | `[pureza rechazada]` | `/ actualizar estado` | Rechazada |
| T-059 | `stud book no disponible` | `[timeout OR error]` | `/ activar fallback` | PendienteManual |

---

### 12.3. Estado: PendienteManual

| Atributo | Valor |
|----------|-------|
| **ID** | `S-VAL-003` |
| **Nombre** | PendienteManual |
| **Tipo** | Estado simple |
| **Descripción** | Fallback a validación manual |
| **Entry Action** | `activar validación manual` |
| **Do Activity** | `crear ticket de validación` |
| **Exit Action** | `retornar ticket creado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-024, RF-025 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-060 | `ticket creado` | — | `/ asignar validador` | TicketCreado |

---

### 12.4. Estado: TicketCreado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-VAL-004` |
| **Nombre** | TicketCreado |
| **Tipo** | Estado simple |
| **Descripción** | Ticket de validación manual creado |
| **Entry Action** | `asignar validador humano` |
| **Do Activity** | `notificar a validador` |
| **Do Activity** | `esperar validación` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 24h |
| **Timeout** | 72h |
| **RFs Relacionados** | RF-024, RF-025 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-061 | `validador aprueba` | `[aprobación]` | `/ actualizar estado` | Validada |
| T-062 | `validador rechaza` | `[rechazo]` | `/ actualizar estado` | Rechazada |
| T-063 | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | Rechazada |

---

### 12.5. Estado: Validada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-VAL-005` |
| **Nombre** | Validada |
| **Tipo** | Estado final |
| **Descripción** | Validación completada exitosamente |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `firmar audit entry` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-021, RF-022 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-064 | `validación completada` | — | `/ retornar resultado` | [*] |

---

### 12.6. Estado: Rechazada

| Atributo | Valor |
|----------|-------|
| **ID** | `S-VAL-006` |
| **Nombre** | Rechazada |
| **Tipo** | Estado final |
| **Descripción** | Validación rechazada |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `notificar a coordinador` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-024, RF-025 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-065 | `rechazo completado` | — | `/ retornar resultado` | [*] |

---

## 13. Descripción Detallada de Estados de DNA

### 13.1. Estado: NoSolicitado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DNA-001` |
| **Nombre** | NoSolicitado |
| **Tipo** | Estado inicial |
| **Descripción** | DNA no solicitado |
| **Entry Action** | `crear registro en verificaciones_dna` |
| **Do Activity** | `esperar solicitud` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-026 |
| **RNFs Relacionados** | RNF-004 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-066 | `veterinario solicita` | `[consentimiento válido]` | `/ cifrar datos` | Solicitado |

---

### 13.2. Estado: Solicitado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DNA-002` |
| **Nombre** | Solicitado |
| **Tipo** | Estado simple |
| **Descripción** | DNA solicitado por veterinario |
| **Entry Action** | `obtener consentimiento explícito` |
| **Do Activity** | `cifrar datos con AES-256-GCM` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-026 |
| **RNFs Relacionados** | RNF-036 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-067 | `veterinario toma muestras` | — | `/ generar ZKP proof` | MuestrasTomadas |

---

### 13.3. Estado: MuestrasTomadas

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DNA-003` |
| **Nombre** | MuestrasTomadas |
| **Tipo** | Estado simple |
| **Descripción** | Muestras tomadas y cifradas |
| **Entry Action** | `generar ZKP proof` |
| **Do Activity** | `preparar envío a laboratorio` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-027 |
| **RNFs Relacionados** | RNF-036 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-068 | `muestras enviadas` | — | `/ notificar laboratorio` | EnProceso |

---

### 13.4. Estado: EnProceso

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DNA-004` |
| **Nombre** | EnProceso |
| **Tipo** | Estado simple |
| **Descripción** | Laboratorio procesando muestras |
| **Entry Action** | `notificar laboratorio` |
| **Do Activity** | `esperar resultado` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable (días a semanas) |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-027 |
| **RNFs Relacionados** | RNF-004 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-069 | `laboratorio confirma` | `[probabilidad > 99%]` | `/ actualizar estado` | Verificado |
| T-070 | `laboratorio detecta inconsistencia` | `[probabilidad < 99%]` | `/ actualizar estado` | Inconsistente |
| T-071 | `laboratorio falla` | `[error de procesamiento]` | `/ actualizar estado` | Fallido |
| T-072 | `timeout 30 días` | `[tiempo > 30 días]` | `/ retornar error` | Fallido |

---

### 13.5. Estado: Verificado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DNA-005` |
| **Nombre** | Verificado |
| **Tipo** | Estado final |
| **Descripción** | DNA verificado (parentesco confirmado) |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `firmar audit entry` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-029 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-073 | `DNA verificado` | — | `/ retornar resultado` | [*] |

---

### 13.6. Estado: Inconsistente

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DNA-006` |
| **Nombre** | Inconsistente |
| **Tipo** | Estado final |
| **Descripción** | DNA inconsistente (parentesco no confirmado) |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `alertar a coordinador` |
| **Do Activity** | `crear ticket de revisión` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-030 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-074 | `DNA inconsistente` | — | `/ retornar resultado` | [*] |

---

### 13.7. Estado: Fallido

| Atributo | Valor |
|----------|-------|
| **ID** | `S-DNA-007` |
| **Nombre** | Fallido |
| **Tipo** | Estado final |
| **Descripción** | DNA fallido (laboratorio no puede procesar) |
| **Entry Action** | `actualizar estado` |
| **Do Activity** | `notificar a veterinario` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-030 |
| **RNFs Relacionados** | RNF-019 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-075 | `DNA fallido` | — | `/ retornar resultado` | [*] |

---

## 14. Descripción Detallada de Estados de Certificado

### 14.1. Estado: Pendiente (Certificado)

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CERT-001` |
| **Nombre** | Pendiente |
| **Tipo** | Estado inicial |
| **Descripción** | Certificado no emitido |
| **Entry Action** | `crear registro en certificados_nacimiento` |
| **Do Activity** | `esperar emisión` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-031 |
| **RNFs Relacionados** | RNF-006 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-076 | `iniciar emisión` | — | `/ generar contenido` | Emitiendo |

---

### 14.2. Estado: Emitiendo

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CERT-002` |
| **Nombre** | Emitiendo |
| **Tipo** | Estado simple |
| **Descripción** | Certificado en proceso de emisión |
| **Entry Action** | `generar contenido` |
| **Do Activity** | `incluir información genealógica` |
| **Do Activity** | `incluir identificadores` |
| **Exit Action** | `retornar certificado` |
| **SLA** | < 1000ms |
| **Timeout** | 2000ms |
| **RFs Relacionados** | RF-032, RF-033, RF-034 |
| **RNFs Relacionados** | RNF-006 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-077 | `KIZUSHI disponible` | — | `/ sellar con PQC` | Permanente |
| T-078 | `KIZUSHI no disponible` | `[timeout OR error]` | `/ emitir temporal` | Temporal |

---

### 14.3. Estado: Temporal

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CERT-003` |
| **Nombre** | Temporal |
| **Tipo** | Estado simple |
| **Descripción** | Certificado temporal emitido (30 días) |
| **Entry Action** | `emitir certificado temporal` |
| **Do Activity** | `establecer validez 30 días` |
| **Do Activity** | `crear job de reintento` |
| **Exit Action** | `retornar certificado temporal` |
| **SLA** | < 500ms |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-037, RF-038 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-079 | `job de reintento` | — | `/ programar reintento` | Reintentando |
| T-080 | `30 días pasan` | `[fecha actual > fecha expiración]` | `/ marcar como expirado` | Expirado |

---

### 14.4. Estado: Permanente

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CERT-004` |
| **Nombre** | Permanente |
| **Tipo** | Estado simple |
| **Descripción** | Certificado permanente emitido |
| **Entry Action** | `sellar con PQC + LTV` |
| **Do Activity** | `almacenar en KIZUSHI WORM` |
| **Exit Action** | `retornar certificado permanente` |
| **SLA** | < 500ms |
| **Timeout** | 1000ms |
| **RFs Relacionados** | RF-035, RF-036 |
| **RNFs Relacionados** | RNF-062, RNF-063 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-081 | `certificado permanente` | — | `/ retornar resultado` | [*] |
| T-082 | `revocación solicitada` | `[actor autorizado]` | `/ revocar certificado` | Expirado |

---

### 14.5. Estado: Reintentando

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CERT-005` |
| **Nombre** | Reintentando |
| **Tipo** | Estado simple |
| **Descripción** | Reintento de emisión permanente en proceso |
| **Entry Action** | `programar reintento` |
| **Do Activity** | `exponential backoff` |
| **Do Activity** | `esperar KIZUSHI` |
| **Exit Action** | `retornar resultado` |
| **SLA** | Variable (minutos a horas) |
| **Timeout** | 30 días |
| **RFs Relacionados** | RF-037, RF-038 |
| **RNFs Relacionados** | RNF-017 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-083 | `reintento exitoso` | `[KIZUSHI disponible]` | `/ sellar con PQC` | Permanente |
| T-084 | `reintento falla` | `[KIZUSHI no disponible]` | `/ actualizar fecha expiración` | Temporal |
| T-085 | `30 días pasan` | `[fecha actual > fecha expiración]` | `/ marcar como expirado` | Expirado |

---

### 14.6. Estado: Expirado

| Atributo | Valor |
|----------|-------|
| **ID** | `S-CERT-006` |
| **Nombre** | Expirado |
| **Tipo** | Estado final |
| **Descripción** | Certificado expirado o revocado |
| **Entry Action** | `marcar como expirado` |
| **Do Activity** | `preservar audit trail` |
| **Exit Action** | `retornar resultado` |
| **SLA** | < 100ms |
| **Timeout** | 500ms |
| **RFs Relacionados** | RF-038 |
| **RNFs Relacionados** | RNF-062 |

**Transiciones Salientes:**

| Transición | Evento | Guarda | Efecto | Estado Destino |
|------------|--------|--------|--------|----------------|
| T-086 | `certificado expirado` | — | `/ retornar resultado` | [*] |

---

## 15. Descripción Detallada de Transiciones

### 15.1. Tabla Completa de Transiciones del Proceso

| ID | Nombre | Estado Origen | Estado Destino | Evento Trigger | Guarda | Efecto | RFs | RNFs |
|----|--------|---------------|----------------|----------------|--------|--------|-----|------|
| **T-001** | iniciarRegistro | Idle | ValidatingAuth | `trigger recibido` | `[token válido]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-002** | sessionTimeout | Idle | Failed | `session timeout` | — | `/ limpiar contexto` | — | — |
| **T-003** | tokenValido | ValidatingAuth | ValidatingPerms | `token válido` | `[JWT válido AND no expirado]` | `/ validar permisos` | RF-029 | RNF-029 |
| **T-004** | tokenInvalido | ValidatingAuth | Failed | `token inválido` | `[JWT inválido OR  expirado]` | `/ retornar 401` | RF-065 | RNF-029 |
| **T-005** | permisosOK | ValidatingPerms | ValidatingParents | `permisos OK` | `[actor tiene uma:nacimiento:register]` | `/ validar padres` | RF-030 | RNF-030 |
| **T-006** | permisosInsuficientes | ValidatingPerms | Failed | `permisos insuficientes` | `[actor no tiene permisos]` | `/ retornar 403` | RF-065 | RNF-030 |
| **T-007** | padresOK | ValidatingParents | ValidatingCompatibility | `ambos padres OK` | `[madre.valida AND padre.valida]` | `/ validar compatibilidad` | RF-009 a RF-014 | RNF-031 |
| **T-008** | padreInvalido | ValidatingParents | Failed | `algún padre inválido` | `[!madre.valida OR !padre.valida]` | `/ retornar 404` | RF-066 | RNF-031 |
| **T-009** | razasCompatibles | ValidatingCompatibility | DetectingDuplicates | `razas compatibles` | `[madre.raza.esCompatibleCon(padre.raza)]` | `/ detectar duplicados` | RF-015 | RNF-031 |
| **T-010** | razasIncompatibles | ValidatingCompatibility | Failed | `razas incompatibles` | `[!madre.raza.esCompatibleCon(padre.raza)]` | `/ retornar 400` | RF-064 | RNF-031 |
| **T-011** | sinDuplicados | DetectingDuplicates | AssigningIdentifiers | `sin duplicados` | `[!UMA05.detectaDuplicado]` | `/ asignar identificadores` | RF-045, RF-046 | RNF-010 |
| **T-012** | duplicadoDetectado | DetectingDuplicates | Failed | `duplicado detectado` | `[UMA05.detectaDuplicado]` | `/ retornar 409` | RF-067 | RNF-010 |
| **T-013** | identificadoresAsignados | AssigningIdentifiers | CreatingNacimiento | `identificadores asignados` | `[UELN único AND código único]` | `/ crear registro` | RF-017 a RF-020 | RNF-004 |
| **T-014** | nacimientoCreado | CreatingNacimiento | RegisteringGenealogy | `nacimiento creado` | `[BD commit OK]` | `/ registrar genealogía` | RF-001 a RF-008 | RNF-008 |
| **T-015** | errorBD | CreatingNacimiento | Failed | `error en BD` | `[BD error]` | `/ retornar 500` | RF-082 | RNF-014 |
| **T-016** | genealogíaRegistrada | RegisteringGenealogy | ValidatingWithStudBook | `genealogía registrada` | `[UMA11 confirma]` | `/ validar con stud book` | RF-047, RF-048 | RNF-008 |
| **T-017** | uma11NoDisponible | RegisteringGenealogy | EventPending | `UMA-11 no disponible` | `[UMA11 timeout OR error]` | `/ bufferizar` | RF-047 | RNF-008 |
| **T-018** | validacionExitosa | ValidatingWithStudBook | ProcessingDNA | `validación exitosa` | `[stud book confirma]` | `/ procesar DNA` | RF-021 a RF-023 | RNF-004 |
| **T-019** | studBookNoDisponible | ValidatingWithStudBook | HandlingFallbackManual | `stud book no disponible` | `[timeout OR error]` | `/ activar fallback` | RF-024, RF-025 | RNF-017 |
| **T-020** | validacionPendiente | ValidatingWithStudBook | PendingManual | `validación pendiente` | `[stud book responde pero no valida]` | `/ crear ticket` | RF-024, RF-025 | RNF-019 |
| **T-021** | ticketCreado | HandlingFallbackManual | ProcessingDNA | `ticket creado` | — | `/ continuar con DNA` | RF-024, RF-025 | RNF-017 |
| **T-022** | validacionManualCompletada | PendingManual | ProcessingDNA | `validación manual completada` | `[validador aprueba]` | `/ continuar con DNA` | RF-024, RF-025 | RNF-019 |
| **T-023** | timeout72h | PendingManual | Failed | `timeout 72h` | `[tiempo > 72h]` | `/ retornar error` | RF-021 | RNF-019 |
| **T-024** | dnaVerificadoONoSolicitado | ProcessingDNA | EmittingCertificate | `DNA verificado o no solicitado` | `[!DNA solicitado OR DNA válido]` | `/ emitir certificado` | RF-026 a RF-030 | RNF-004, RNF-036 |
| **T-025** | dnaFalla | ProcessingDNA | HandlingDNAFailure | `DNA falló` | `[DNA error]` | `/ manejar fallo` | RF-030 | RNF-019 |
| **T-026** | dnaFallido | HandlingDNAFailure | EmittingCertificate | `DNA fallido` | — | `/ continuar sin DNA` | RF-030 | RNF-019 |
| **T-027** | certificadoGenerado | EmittingCertificate | SealingCertificate | `certificado generado` | — | `/ sellar con PQC` | RF-031 a RF-034 | RNF-006 |
| **T-028** | kizushiNoDisponible | EmittingCertificate | HandlingFallbackCertificate | `KIZUSHI no disponible` | `[timeout OR error]` | `/ activar fallback` | RF-037, RF-038 | RNF-017 |
| **T-029** | certificadoTemporalEmitido | HandlingFallbackCertificate | NotifyingStakeholders | `certificado temporal emitido` | — | `/ notificar stakeholders` | RF-037, RF-038 | RNF-017 |
| **T-030** | selladoOK | SealingCertificate | NotifyingStakeholders | `sellado OK` | `[KIZUSHI confirma]` | `/ notificar stakeholders` | RF-035, RF-036 | RNF-062, RNF-063 |
| **T-031** | kizushiFalla | SealingCertificate | EventPending | `KIZUSHI falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-035 | RNF-062, RNF-063 |
| **T-032** | notificacionesEnviadas | NotifyingStakeholders | NotifyingSENASA | `notificaciones enviadas` | `[todas confirmadas]` | `/ notificar SENASA` | RF-041, RF-042 | RNF-019 |
| **T-033** | notificacionesFallan | NotifyingStakeholders | NotifyingSENASA | `notificaciones fallan` | `[error en NOTIFY]` | `/ continuar (best effort)` | RF-041, RF-042 | RNF-019 |
| **T-034** | senasaNotificado | NotifyingSENASA | NotifyingStudBooks | `SENASA notificado` | `[SENASA confirma]` | `/ notificar stud books` | RF-039 | RNF-019 |
| **T-035** | senasaNoDisponible | NotifyingSENASA | HandlingFallbackNotification | `SENASA no disponible` | `[timeout OR error]` | `/ activar fallback` | RF-043 | RNF-019 |
| **T-036** | jobCreado | HandlingFallbackNotification | NotifyingStudBooks | `job creado` | — | `/ continuar con stud books` | RF-043 | RNF-019 |
| **T-037** | studBooksNotificados | NotifyingStudBooks | EmittingEvents | `stud books notificados` | `[stud books confirman]` | `/ emitir eventos` | RF-040 | RNF-019 |
| **T-038** | studBooksNoDisponibles | NotifyingStudBooks | EventPending | `stud books no disponibles` | `[timeout OR error]` | `/ bufferizar` | RF-040 | RNF-019 |
| **T-039** | eventosEmitidos | EmittingEvents | Completed | `eventos emitidos` | `[ack de Kafka]` | `/ retornar resultado` | RF-054 a RF-056 | RNF-051 |
| **T-040** | kafkaFalla | EmittingEvents | EventPending | `Kafka falla` | `[timeout OR error]` | `/ bufferizar + retry` | RF-054 a RF-056 | RNF-051 |

### 15.2. Matriz de Complejidad de Transiciones

| Transición | Complejidad | Riesgo | Frecuencia | Criticidad |
|------------|-------------|--------|------------|------------|
| **T-001 a T-002** | Baja | Bajo | Alta | 🔴 Alta |
| **T-003 a T-006** | Baja | Bajo | Alta | 🔴 Alta |
| **T-007 a T-008** | Media | Medio | Alta | 🔴 Alta |
| **T-009 a T-010** | Baja | Bajo | Alta | 🟠 Alta |
| **T-011 a T-012** | Media | Alto | Alta | 🔴 Alta |
| **T-013 a T-015** | Media | Medio | Alta | 🔴 Alta |
| **T-016 a T-017** | Media | Alto | Alta | 🔴 Alta |
| **T-018 a T-020** | Alta | Alto | Alta | 🔴 Alta |
| **T-021 a T-023** | Media | Medio | Media | 🟠 Alta |
| **T-024 a T-026** | Alta | Alto | Media | 🔴 Alta |
| **T-027 a T-029** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-030 a T-031** | Muy Alta | Muy Alto | Media | 🔴 Alta |
| **T-032 a T-033** | Media | Medio | Alta | 🟠 Alta |
| **T-034 a T-036** | Media | Alto | Alta | 🟠 Alta |
| **T-037 a T-038** | Media | Alto | Alta | 🟠 Alta |
| **T-039 a T-040** | Media | Medio | Alta | 🟠 Alta |

---

## 16. Estados Compuestos y Sub-Máquinas

### 16.1. Estado Compuesto: ValidatingParents

```plantuml
@startuml UC06_ValidatingParents_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: ValidatingParents

state fork_parents <<fork>>
state join_parents <<join>>

[*] --> fork_parents

state "Validar Madre" as Madre {
    [*] --> CheckingMadre
    state CheckingMadre {
        entry: validar que madre existe
        do: validar que madre está activa
        do: validar que madre tiene IDs verificados
        exit: retornar resultado
    }
    CheckingMadre --> MadreOK : [madre válida]
    CheckingMadre --> MadreFail : [madre inválida]
    MadreOK --> [*]
    MadreFail --> [*]
}

state "Validar Padre" as Padre {
    [*] --> CheckingPadre
    state CheckingPadre {
        entry: validar que padre existe
        do: validar que padre está activo
        do: validar que padre tiene IDs verificados
        exit: retornar resultado
    }
    CheckingPadre --> PadreOK : [padre válido]
    CheckingPadre --> PadreFail : [padre inválido]
    PadreOK --> [*]
    PadreFail --> [*]
}

fork_parents --> Madre
fork_parents --> Padre

Madre --> join_parents
Padre --> join_parents

join_parents --> Resultado

state Resultado {
    entry: consolidar resultados
    do: si ambos OK -> continuar
    do: si alguno falla -> retornar error
    exit: retornar resultado
}

Resultado --> [*] : [ambos OK]
Resultado --> [*] : [alguno falla]

note right of Madre
  **Validación de Madre:**
  - Existe en sistema
  - Estado = Activo
  - Tiene identificadores verificados
end note

note right of Padre
  **Validación de Padre:**
  - Existe en sistema
  - Estado = Activo
  - Tiene identificadores verificados
end note

note right of Resultado
  **Consolidación:**
  - Ambos padres deben ser válidos
  - Si alguno falla -> error
end note

@enduml

```

### 16.2. Estado Compuesto: NotifyingStakeholders

```plantuml
@startuml UC06_NotifyingStakeholders_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: NotifyingStakeholders

state fork_notif <<fork>>
state join_notif <<join>>

[*] --> fork_notif

state "Notificar Propietario" as Prop {
    [*] --> EnviandoProp
    state EnviandoProp {
        entry: preparar notificación
        do: enviar email
        do: enviar push
        exit: confirmar envío
    }
    EnviandoProp --> ConfirmadoProp : [envío OK]
    ConfirmadoProp --> [*]
}

state "Notificar Coordinador" as Coord {
    [*] --> EnviandoCoord
    state EnviandoCoord {
        entry: preparar notificación
        do: enviar email
        do: enviar push
        exit: confirmar envío
    }
    EnviandoCoord --> ConfirmadoCoord : [envío OK]
    ConfirmadoCoord --> [*]
}

state "Notificar Veterinario" as Vet {
    [*] --> EnviandoVet
    state EnviandoVet {
        entry: preparar notificación
        do: enviar email
        do: enviar push
        exit: confirmar envío
    }
    EnviandoVet --> ConfirmadoVet : [envío OK]
    ConfirmadoVet --> [*]
}

fork_notif --> Prop
fork_notif --> Coord
fork_notif --> Vet

Prop --> join_notif
Coord --> join_notif
Vet --> join_notif

join_notif --> Consolidar

state Consolidar {
    entry: consolidar resultados
    do: si todas OK -> continuar
    do: si alguna falla -> best effort
    exit: retornar resultado
}

Consolidar --> [*] : [notificaciones enviadas]

note right of Prop
  **Notificación Propietario:**
  - Email + Push
  - Información del nacimiento
  - Certificado disponible
end note

note right of Coord
  **Notificación Coordinador:**
  - Email + Push
  - Información del nacimiento
  - Estado de validación
end note

note right of Vet
  **Notificación Veterinario:**
  - Email + Push
  - Solo si DNA solicitado
  - Resultado DNA
end note

@enduml

```

### 16.3. Estado Compuesto: EmittingCertificate

```plantuml
@startuml UC06_EmittingCertificate_SubMachine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Sub-Maquina: EmittingCertificate

[*] --> GenerandoContenido

state GenerandoContenido {
    entry: generar contenido del certificado
    do: incluir información genealógica
    do: incluir identificadores
    do: incluir fecha y lugar
    exit: retornar contenido
}

GenerandoContenido --> PreparandoFirma : [contenido generado]

state PreparandoFirma {
    entry: preparar firma PQC
    do: calcular hash SHA-512
    do: preparar firma Ed25519
    do: preparar firma ML-DSA-65
    exit: retornar firma preparada
}

PreparandoFirma --> SolicitandoTimestamp : [firma preparada]

state SolicitandoTimestamp {
    entry: solicitar timestamp RFC 3161
    do: contactar TSA
    exit: retornar timestamp
}

SolicitandoTimestamp --> CreandoLTV : [timestamp obtenido]

state CreandoLTV {
    entry: crear LTV Archive RFC 3126
    do: empaquetar firma + timestamp
    exit: retornar LTV Archive
}

CreandoLTV --> AlmacenandoWORM : [LTV creado]

state AlmacenandoWORM {
    entry: almacenar en S3 WORM
    do: enviar a KIZUSHI
    exit: retornar ltv_archive_ref
}

AlmacenandoWORM --> [*] : [certificado emitido]

note right of GenerandoContenido
  **Contenido del Certificado:**
  - Información genealógica completa
  - UELN provisional
  - Código de caso
  - Fecha y lugar de nacimiento
  - Datos de padres
end note

note right of PreparandoFirma
  **Firma PQC:**
  - SHA-512 hash
  - Ed25519 (clásica)
  - ML-DSA-65 (post-cuántica)
end note

note right of CreandoLTV
  **LTV Archive:**
  - RFC 3126 compliant
  - Validez 20+ años
  - Incluye todos los elementos
end note

@enduml

```

---

## 17. Regiones Ortogonales (Concurrencia)

### 17.1. Concurrencia en ValidatingParents

El estado `ValidatingParents` tiene **2 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Validar Madre** | Validación de madre (existe, activa, IDs verificados) | < 100ms |
| **Validar Padre** | Validación de padre (existe, activo, IDs verificados) | < 100ms |

**Sincronización:** Ambas regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Ambas OK** | Continuar con ValidatingCompatibility |
| **Madre falla** | Retornar error 404 MADRE_NO_ENCONTRADA |
| **Padre falla** | Retornar error 404 PADRE_NO_ENCONTRADO |
| **Ambas fallan** | Retornar error 404 con detalles de ambos fallos |

### 17.2. Concurrencia en NotifyingStakeholders

El estado `NotifyingStakeholders` tiene **3 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada | Timeout |
|--------|-------------|-------------------|---------|
| **Notificar Propietario** | Notificación al propietario del equino | < 500ms | 2000ms |
| **Notificar Coordinador** | Notificación al coordinador del santuario | < 500ms | 2000ms |
| **Notificar Veterinario** | Notificación al veterinario (si DNA) | < 500ms | 2000ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado compuesto.

**Manejo de Fallos Parciales:**

| Escenario | Comportamiento |
|-----------|----------------|
| **Todas OK** | Continuar con NotifyingSENASA |
| **Alguna falla** | Continuar con best effort (no bloquea) |
| **Todas fallan** | Continuar con best effort + alertar SRE |

### 17.3. Concurrencia en SealingCertificate

El estado `SealingCertificate` tiene **4 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **SHA-512 hash** | Cálculo de hash SHA-512 del certificado | < 10ms |
| **Ed25519 signature** | Firma clásica Ed25519 | < 5ms |
| **ML-DSA-65 signature** | Firma post-cuántica ML-DSA-65 | < 100ms |
| **RFC 3161 timestamp** | Solicitud de timestamp a TSA | < 50ms |

**Sincronización:** Todas las regiones deben completar antes de crear LTV Archive.

### 17.4. Concurrencia en EmittingEvents

El estado `EmittingEvents` tiene **4 regiones ortogonales** que se ejecutan en paralelo:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **NacimientoRegistrado** | Publicar evento NacimientoRegistrado | < 20ms |
| **CertificadoEmitido** | Publicar evento CertificadoEmitido | < 20ms |
| **GenealogiaValidada** | Publicar evento GenealogiaValidada | < 20ms |
| **DNAVerificado** | Publicar evento DNAVerificado (si aplica) | < 20ms |

**Sincronización:** Todas las regiones deben completar antes de salir del estado.

### 17.5. Concurrencia en NotifyingSENASA y NotifyingStudBooks

Estos estados tienen **2 regiones ortogonales** implícitas:

| Región | Descripción | Duración Estimada |
|--------|-------------|-------------------|
| **Enviar notificación** | Enviar notificación a organismo | < 2000ms |
| **Esperar confirmación** | Esperar confirmación de recepción | < 1000ms |

---

## 18. Historias y Checkpoints

### 18.1. History States

**Propósito:** Permitir recovery de estado tras fallos transitorios.

| Estado con History | Tipo de History | Uso |
|--------------------|-----------------|-----|
| **ValidatingParents** | Deep History | Recovery tras fallo de alguna validación |
| **ValidatingWithStudBook** | Deep History | Recovery tras fallo de stud book |
| **ProcessingDNA** | Deep History | Recovery tras fallo de DNA |
| **EmittingCertificate** | Deep History | Recovery tras fallo de emisión |
| **SealingCertificate** | Deep History | Recovery tras fallo de sellado |
| **NotifyingStakeholders** | Deep History | Recovery tras fallo de notificación |
| **NotifyingSENASA** | Shallow History | Recovery tras fallo de SENASA |
| **NotifyingStudBooks** | Shallow History | Recovery tras fallo de stud books |
| **EmittingEvents** | Deep History | Recovery tras fallo de eventos |
| **Nacimiento.Validado** | Deep History | Recovery tras fallo de DNA |
| **ValidacionGenealogica.TicketCreado** | Shallow History | Recovery tras fallo de validador |
| **VerificacionDNA.EnProceso** | Deep History | Recovery tras fallo de laboratorio |
| **CertificadoNacimiento.Reintentando** | Shallow History | Recovery tras fallo de reintento |

### 18.2. Checkpoints

**Propósito:** Puntos de guardado para recovery en caso de fallo.

| Checkpoint | Estado | Datos Guardados | Recovery |
|------------|--------|-----------------|----------|
| **CP-01** | After `ValidatingAuth` | Token validado | Re-validar no necesario |
| **CP-02** | After `ValidatingPerms` | Permisos validados | Re-validar no necesario |
| **CP-03** | After `ValidatingParents` | Padres validados | Re-validar no necesario |
| **CP-04** | After `ValidatingCompatibility` | Compatibilidad validada | Re-validar no necesario |
| **CP-05** | After `DetectingDuplicates` | Detección completada | Re-detectar no necesario |
| **CP-06** | After `AssigningIdentifiers` | Identificadores asignados | Re-asignar no necesario |
| **CP-07** | After `CreatingNacimiento` | Nacimiento creado | Rollback si falla siguiente |
| **CP-08** | After `RegisteringGenealogy` | Genealogía registrada | Rollback si falla siguiente |
| **CP-09** | After `ValidatingWithStudBook` | Validación completada | Rollback si falla siguiente |
| **CP-10** | After `ProcessingDNA` | DNA procesado | Rollback si falla siguiente |
| **CP-11** | After `EmittingCertificate` | Certificado emitido | Rollback si falla siguiente |
| **CP-12** | After `SealingCertificate` | Certificado sellado | Rollback si falla siguiente |
| **CP-13** | After `NotifyingStakeholders` | Notificaciones enviadas | Reenviar no necesario |
| **CP-14** | After `NotifyingSENASA` | SENASA notificado | Re-notificar no necesario |
| **CP-15** | After `NotifyingStudBooks` | Stud books notificados | Re-notificar no necesario |
| **CP-16** | After `EmittingEvents` | Eventos emitidos | Re-emitir no necesario |

### 18.3. Estrategia de Recovery

```plantuml
@startuml UC06_Recovery_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia de Recovery con Checkpoints (疾風)

start

:Fallo detectado en estado X;

:Consultar último checkpoint;

if (¿Checkpoint disponible?) then (Sí)
    :Restaurar estado desde checkpoint;
    
    if (¿Checkpoint es CP-07, CP-08, CP-09, CP-10, CP-11 o CP-12?) then (Sí)
        :Datos ya persistidos;
        :Verificar si necesita rollback;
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

## 19. Matriz de Estados vs. Actividades

### 19.1. Mapeo Completo

| Estado UC06 | Actividades del Diagrama de Actividad | Duración Estimada |
|-------------|--------------------------------------|-------------------|
| **Idle** | Esperar trigger | — |
| **ValidatingAuth** | Validar autenticación con SHUGO | < 50ms |
| **ValidatingPerms** | Validar permisos con SHUGO | < 50ms |
| **ValidatingParents** | Validar madre + Validar padre (paralelo) | < 200ms |
| **ValidatingCompatibility** | Validar compatibilidad de razas | < 50ms |
| **DetectingDuplicates** | Integrar con UMA-05 | < 1000ms |
| **AssigningIdentifiers** | Asignar UELN + código caso | < 100ms |
| **CreatingNacimiento** | Crear registro en BD | < 100ms |
| **RegisteringGenealogy** | Integrar con UMA-11 | < 500ms |
| **ValidatingWithStudBook** | Validar con stud book | < 2000ms |
| **HandlingFallbackManual** | Crear ticket de validación manual | < 100ms |
| **PendingManual** | Esperar validación manual | < 24h |
| **ProcessingDNA** | Procesar verificación DNA | Variable (días a semanas) |
| **HandlingDNAFailure** | Manejar fallo de DNA | < 100ms |
| **EmittingCertificate** | Emitir certificado | < 1000ms |
| **HandlingFallbackCertificate** | Emitir certificado temporal | < 500ms |
| **SealingCertificate** | Sellar con PQC + LTV | < 500ms |
| **NotifyingStakeholders** | Notificar propietarios, coordinadores, veterinarios | < 500ms |
| **NotifyingSENASA** | Notificar a SENASA | < 2000ms |
| **HandlingFallbackNotification** | Crear job de notificación diferida | < 100ms |
| **NotifyingStudBooks** | Notificar a stud books | < 2000ms |
| **EmittingEvents** | Emitir eventos de dominio | < 20ms |
| **Completed** | Retornar 201 Created + notificar + métricas | < 100ms |
| **Failed** | Retornar error HTTP | < 10ms |
| **EventPending** | Buffer + retry | Variable |
| **DLQ** | Intervención manual | Variable |

### 19.2. Duración Total Estimada

| Escenario | p50 | p95 | p99 |
|-----------|-----|-----|-----|
| **Happy Path (sin DNA)** | 2000ms | 3200ms | 3500ms |
| **Happy Path (con DNA)** | Variable | Variable | Variable |
| **Con fallback manual** | 2100ms | 3300ms | 3600ms |
| **Con fallback certificado** | 2500ms | 3700ms | 4000ms |
| **Con fallback notificación** | 2100ms | 3300ms | 3600ms |
| **Con validación pendiente** | 24h | 48h | 72h |
| **Con DNA pendiente** | 7 días | 14 días | 30 días |

---

## 20. Matriz de Estados vs. Requisitos

### 20.1. Cobertura de Requisitos Funcionales

| Estado | RFs Cubiertos | % Cobertura |
|--------|---------------|-------------|
| **Idle** | RF-001, RF-002 | 2.9% |
| **ValidatingAuth** | RF-029 | 1.4% |
| **ValidatingPerms** | RF-030 | 1.4% |
| **ValidatingParents** | RF-009 a RF-014 | 8.6% |
| **ValidatingCompatibility** | RF-015 | 1.4% |
| **DetectingDuplicates** | RF-045, RF-046 | 2.9% |
| **AssigningIdentifiers** | RF-017 a RF-020 | 5.7% |
| **CreatingNacimiento** | RF-001 a RF-008 | 11.4% |
| **RegisteringGenealogy** | RF-047, RF-048 | 2.9% |
| **ValidatingWithStudBook** | RF-021 a RF-023 | 4.3% |
| **HandlingFallbackManual** | RF-024, RF-025 | 2.9% |
| **PendingManual** | RF-024, RF-025 | 2.9% |
| **ProcessingDNA** | RF-026 a RF-030 | 7.1% |
| **HandlingDNAFailure** | RF-030 | 1.4% |
| **EmittingCertificate** | RF-031 a RF-034 | 5.7% |
| **HandlingFallbackCertificate** | RF-037, RF-038 | 2.9% |
| **SealingCertificate** | RF-035, RF-036 | 2.9% |
| **NotifyingStakeholders** | RF-041, RF-042 | 2.9% |
| **NotifyingSENASA** | RF-039 | 1.4% |
| **HandlingFallbackNotification** | RF-043 | 1.4% |
| **NotifyingStudBooks** | RF-040 | 1.4% |
| **EmittingEvents** | RF-054 a RF-062 | 12.9% |
| **Completed** | RF-063, RF-069, RF-070 | 4.3% |
| **Failed** | RF-064 a RF-068 | 7.1% |
| **EventPending** | RF-052, RF-053 | 2.9% |
| **DLQ** | RF-053 | 1.4% |
| **TOTAL** | **70 RFs** | **100%** |

### 20.2. Cobertura de Requisitos No Funcionales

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

## 21. Consideraciones de Concurrencia y Race Conditions

### 21.1. Race Conditions Identificadas

| ID | Race Condition | Escenario | Mitigación |
|----|----------------|-----------|------------|
| **RC-001** | Doble registro del mismo nacimiento | Dos coordinadores registran mismo nacimiento simultáneamente | Database constraint `UNIQUE(fecha_nacimiento, madre_id, padre_id, codigo_caso)` + transaction isolation |
| **RC-002** | Doble asignación de UELN | Dos nacimientos reciben mismo UELN | Database constraint `UNIQUE(ueln_provisional)` + sequence generator |
| **RC-003** | Doble asignación de código de caso | Dos nacimientos reciben mismo código | Database constraint `UNIQUE(codigo_caso)` + sequence generator |
| **RC-004** | Doble validación con stud book | Dos validaciones simultáneas para mismo nacimiento | Distributed lock en Redis |
| **RC-005** | Doble emisión de certificado | Dos emisiones simultáneas para mismo nacimiento | Optimistic locking con `version` field |
| **RC-006** | Doble notificación a SENASA | Dos notificaciones simultáneas | Idempotency key + distributed lock |
| **RC-007** | Doble notificación a stud books | Dos notificaciones simultáneas | Idempotency key + distributed lock |

### 21.2. Estrategias de Prevención

| Estrategia | Aplicación | Implementación |
|------------|-----------|----------------|
| **Database Constraints** | RC-001, RC-002, RC-003 | UNIQUE constraints + CHECK constraints |
| **Optimistic Locking** | RC-005 | `version` field en certificados_nacimiento |
| **Distributed Locks** | RC-004, RC-006, RC-007 | Redis lock con TTL |
| **Transaction Isolation** | RC-001 | READ COMMITTED + SERIALIZABLE para operaciones críticas |
| **Idempotency Keys** | RC-006, RC-007 | `idempotency_key` en requests |
| **State Machines** | RC-004, RC-005 | Validación de transiciones de estado |

### 21.3. Manejo de Concurrencia en Estados

```plantuml
@startuml UC06_Concurrency_Handling
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Manejo de Concurrencia en Estados (疾風)

state "ValidatingParents" as VP {
    state "Validar Madre" as VM
    state "Validar Padre" as VP2
    
    VM --> VP2 : [paralelo]
}

state "NotifyingStakeholders" as NS {
    state "Notificar Propietario" as NP
    state "Notificar Coordinador" as NC
    state "Notificar Veterinario" as NV
    
    NP --> NC : [paralelo]
    NC --> NV : [paralelo]
}

state "SealingCertificate" as SC {
    state "SHA-512 hash" as SHA
    state "Ed25519 signature" as ED
    state "ML-DSA-65 signature" as ML
    state "RFC 3161 timestamp" as TS
    
    SHA --> ED : [paralelo]
    ED --> ML : [paralelo]
    ML --> TS : [paralelo]
}

state "EmittingEvents" as EE {
    state "NacimientoRegistrado" as NR
    state "CertificadoEmitido" as CE
    state "GenealogiaValidada" as GV
    state "DNAVerificado" as DV
    
    NR --> CE : [paralelo]
    CE --> GV : [paralelo]
    GV --> DV : [paralelo]
}

note right of VP
  **Regiones ortogonales:**
  2 validaciones en paralelo
end note

note right of NS
  **Regiones ortogonales:**
  3 notificaciones en paralelo
end note

note right of SC
  **Regiones ortogonales:**
  4 operaciones criptográficas en paralelo
end note

note right of EE
  **Regiones ortogonales:**
  4 eventos en paralelo
end note

@enduml
```

---

## 22. Consideraciones de Performance

### 22.1. Tiempos por Estado

| Estado | p50 | p95 | p99 | SLA | Timeout |
|--------|-----|-----|-----|-----|---------|
| **Idle** | — | — | — | — | 30 min |
| **ValidatingAuth** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **ValidatingPerms** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **ValidatingParents** | 100ms | 180ms | 200ms | < 200ms | 1000ms |
| **ValidatingCompatibility** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **DetectingDuplicates** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **AssigningIdentifiers** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **CreatingNacimiento** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **RegisteringGenealogy** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **ValidatingWithStudBook** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **HandlingFallbackManual** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **PendingManual** | 12h | 24h | 72h | < 72h | 72h |
| **ProcessingDNA** | Variable | Variable | Variable | Variable | 30 días |
| **HandlingDNAFailure** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **EmittingCertificate** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **HandlingFallbackCertificate** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **SealingCertificate** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **NotifyingStakeholders** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **NotifyingSENASA** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **HandlingFallbackNotification** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **NotifyingStudBooks** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **EmittingEvents** | 10ms | 18ms | 20ms | < 20ms | 1000ms |
| **Completed** | 50ms | 90ms | 100ms | < 100ms | — |
| **Failed** | 5ms | 9ms | 10ms | < 10ms | — |
| **EventPending** | 500ms | 1000ms | 1500ms | < 1500ms | 10000ms |
| **DLQ** | — | — | — | — | — |

### 22.2. Optimizaciones de Performance

| Optimización | Estado Afectado | Impacto | Implementación |
|--------------|-----------------|---------|----------------|
| **Cache de autenticación** | ValidatingAuth | -80% latencia | SHUGO token cache |
| **Cache de padres** | ValidatingParents | -90% latencia | HITO cache |
| **Validación padres en paralelo** | ValidatingParents | -50% latencia | Fork 2 regiones |
| **Cache de compatibilidad razas** | ValidatingCompatibility | -80% latencia | Redis cache |
| **UMA-05 en paralelo** | DetectingDuplicates | -50% latencia | Async detection |
| **Cache de UELN** | AssigningIdentifiers | -50% latencia | Redis cache |
| **Batch inserts** | CreatingNacimiento | -40% latencia | Múltiples INSERTs en una query |
| **UMA-11 async** | RegisteringGenealogy | No bloquea | Event-driven |
| **Cache de stud books** | ValidatingWithStudBook | -80% latencia | Redis cache (24h TTL) |
| **Persistencia en paralelo** | CreatingNacimiento, RegisteringGenealogy | -20% latencia | Batch inserts |
| **Emisión asíncrona** | EmittingEvents | No bloquea | Kafka producer async |
| **Sellado asíncrono** | SealingCertificate | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | NotifyingStakeholders, NotifyingSENASA, NotifyingStudBooks | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | ValidatingWithStudBook, NotifyingSENASA, NotifyingStudBooks | Previene cascading failures | Resilience4j |
| **Fallback a validación manual** | HandlingFallbackManual | No bloquea | Reglas locales |
| **Fallback a certificado temporal** | HandlingFallbackCertificate | No bloquea | Certificate local |
| **Fallback a notificación diferida** | HandlingFallbackNotification | No bloquea | Job scheduler |

### 22.3. Bottlenecks Identificados

| Bottleneck | Estado | Causa | Mitigación | Owner |
|------------|--------|-------|------------|-------|
| **Validación con stud book** | ValidatingWithStudBook | API externa lenta | Cache + circuit breaker | Integration Lead |
| **Verificación DNA** | ProcessingDNA | Proceso externo (días/semanas) | Opcional + async | Integration Lead |
| **Emisión de certificado** | EmittingCertificate | PQC signing lento | Async sealing + buffer | Crypto Lead |
| **Sellado PQC** | SealingCertificate | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | NotifyingStakeholders, NotifyingSENASA, NotifyingStudBooks | Múltiples destinos | Batch notifications | Integration Lead |
| **Detección de duplicados** | DetectingDuplicates | ML inference intensivo | GPU + caching | ML Engineer |
| **Validación manual** | PendingManual | Proceso humano | UI optimizada + capacitación | UX Designer |

---

## 23. Consideraciones Regulatorias, de Compliance y Éticas

### 23.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC06 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en AssigningIdentifiers | Unit test |
| **UELN Standard** | Formato de UELN | Validación en AssigningIdentifiers | Unit test |
| **SENASA Res. 211/2019** | Notificación de nacimientos | NotifyingSENASA | Integration test |
| **Stud Book Standards** | Validación genealógica | ValidatingWithStudBook | Integration test |
| **GDPR Art. 9** | Datos sensibles (DNA) | ProcessingDNA con cifrado | Privacy audit |
| **GDPR Art. 25** | Privacy by design | ZKP para DNA, Publication Firewall | Privacy audit |
| **GDPR Art. 30** | Registro de actividades | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Registro de nacimientos | CreatingNacimiento | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en certificados | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en SealingCertificate | Crypto audit |
| **RFC 3161** | Timestamp | TSA timestamp en SealingCertificate | Crypto audit |

### 23.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (DNA)** | Cifrado AES-256-GCM, ZKP | Privacy audit |
| **Consent** | Consentimiento explícito para DNA | Consent tracking |
| **Transparency** | Certificado con información completa | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para registro de nacimiento | Privacy audit |

### 23.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Registro de nacimiento** | ✅ Sí | Permanente | Auditores |
| **Validación con stud book** | ✅ Sí | Permanente | Auditores |
| **Verificación DNA** | ✅ Sí | Permanente | Auditores + DPO |
| **Emisión de certificado** | ✅ Sí | Permanente | Auditores |
| **Notificaciones** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Certificados temporales** | ✅ Sí | Permanente | Auditores |

### 23.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Microchip válido** | ✅ Cumplido | AssigningIdentifiers |
| **UELN Standard: UELN válido** | ✅ Cumplido | AssigningIdentifiers |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | NotifyingSENASA |
| **Stud Book Standards: Validación** | ✅ Cumplido | ValidatingWithStudBook |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 9: DNA protegido** | ✅ Cumplido | ProcessingDNA con cifrado |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | ZKP + Publication Firewall |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Registro de nacimientos** | ✅ Cumplido | CreatingNacimiento |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en SealingCertificate |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp en SealingCertificate |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en certificados |

---

## 24. Trazabilidad

### 24.1. Trazabilidad hacia Atrás

| Elemento de la Máquina de Estados | Origen |
|-----------------------------------|--------|
| **Estados** | `03_Activity_Diagram.md` (actividades) |
| **Transiciones** | `01_Requirements_Specification.md` (flujos) |
| **Guardas** | `03_Business_Rules_Catalog.md` (reglas) |
| **Efectos** | `07_Domain_Events_Contract.md` (eventos) |
| **Entry/Exit Actions** | `09_NFR_and_Performance_Targets.md` (SLAs) |

### 24.2. Trazabilidad hacia Adelante

| Elemento de la Máquina de Estados | Destino |
|-----------------------------------|---------|
| **Estados** | `08_Final_Class_Design.md` (implementación) |
| **Transiciones** | `07_Sequence_Diagram.md` (interacciones) |
| **Guardas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Efectos** | `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Entry/Exit Actions** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 24.3. Matriz de Trazabilidad de Estados

| Estado | Actividades (03) | RFs (01) | RNFs (01) | Reglas (03) | APIs (06) | Eventos (07) | Tests (13) |
|--------|------------------|----------|-----------|-------------|-----------|--------------|------------|
| **Idle** | Esperar trigger | RF-001, RF-002 | RNF-029, RNF-030 | — | — | — | UMA-06-T-S-01 |
| **ValidatingAuth** | Validar autenticación | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-06-T-S-01 |
| **ValidatingPerms** | Validar permisos | RF-030 | RNF-030 | — | SHUGO TORII | — | UMA-06-T-S-02 |
| **ValidatingParents** | Validar madre + padre | RF-009 a RF-014 | RNF-031 | BR-UMA-109 a BR-114 | HITO | — | UMA-06-T-U-02 |
| **ValidatingCompatibility** | Validar compatibilidad | RF-015 | RNF-031 | BR-UMA-115 | — | — | UMA-06-T-U-04 |
| **DetectingDuplicates** | Detectar duplicados | RF-045, RF-046 | RNF-010 | BR-UMA-145, BR-146 | UMA-05 | DuplicadoDetectado | UMA-06-T-I-01 |
| **AssigningIdentifiers** | Asignar identificadores | RF-017 a RF-020 | RNF-004 | BR-UMA-117 a BR-120 | — | — | UMA-06-T-U-05 |
| **CreatingNacimiento** | Crear registro | RF-001 a RF-008 | RNF-008 | BR-UMA-101 a BR-108 | POST /v1/nacimientos/registrar | NacimientoRegistrado | UMA-06-T-I-02 |
| **RegisteringGenealogy** | Registrar genealogía | RF-047, RF-048 | RNF-008 | BR-UMA-147, BR-148 | UMA-11 | GenealogiaValidada | UMA-06-T-I-03 |
| **ValidatingWithStudBook** | Validar con stud book | RF-021 a RF-023 | RNF-004 | BR-UMA-121 a BR-123 | Stud Books | GenealogiaValidada | UMA-06-T-I-04 |
| **HandlingFallbackManual** | Fallback a manual | RF-024, RF-025 | RNF-017 | BR-UMA-124, BR-125 | — | ValidacionManualRequerida | UMA-06-T-I-05 |
| **PendingManual** | Validación pendiente | RF-024, RF-025 | RNF-019 | BR-UMA-124, BR-125 | — | ValidacionManualRequerida | UMA-06-T-I-06 |
| **ProcessingDNA** | Procesar DNA | RF-026 a RF-030 | RNF-004, RNF-036 | BR-UMA-126 a BR-130 | Laboratorio DNA | DNAVerificado | UMA-06-T-I-07 |
| **HandlingDNAFailure** | Fallo DNA | RF-030 | RNF-019 | BR-UMA-130 | — | DNAVerificado | UMA-06-T-I-08 |
| **EmittingCertificate** | Emitir certificado | RF-031 a RF-034 | RNF-006 | BR-UMA-131 a BR-134 | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido | UMA-06-T-I-09 |
| **HandlingFallbackCertificate** | Certificado temporal | RF-037, RF-038 | RNF-017 | BR-UMA-137, BR-138 | — | CertificadoTemporalEmitido | UMA-06-T-I-10 |
| **SealingCertificate** | Sellar certificado | RF-035, RF-036 | RNF-062, RNF-063 | BR-UMA-135, BR-136 | KIZUSHI | EventSealed | UMA-06-T-I-11 |
| **NotifyingStakeholders** | Notificar stakeholders | RF-041, RF-042 | RNF-019 | BR-UMA-141, BR-142 | NOTIFY | — | UMA-06-T-I-12 |
| **NotifyingSENASA** | Notificar SENASA | RF-039 | RNF-019 | BR-UMA-139 | SENASA | — | UMA-06-T-I-13 |
| **HandlingFallbackNotification** | Notificación diferida | RF-043 | RNF-019 | BR-UMA-143 | — | — | UMA-06-T-I-14 |
| **NotifyingStudBooks** | Notificar stud books | RF-040 | RNF-019 | BR-UMA-140 | Stud Books | — | UMA-06-T-I-15 |
| **EmittingEvents** | Emitir eventos | RF-054 a RF-062 | RNF-051 | — | Kafka | Todos | UMA-06-T-I-16 |
| **Completed** | Completado | RF-063, RF-069, RF-070 | RNF-001 a RNF-003, RNF-057 | — | POST /v1/nacimientos/registrar | — | UMA-06-T-E-01 |
| **Failed** | Fallido | RF-064 a RF-068 | RNF-016 | — | — | — | UMA-06-T-S-03 a S-10 |
| **EventPending** | Evento pendiente | RF-052, RF-053 | RNF-019 | — | KIZUSHI | — | UMA-06-T-I-17 |
| **DLQ** | Dead Letter Queue | RF-053 | RNF-019 | — | KIZUSHI | — | UMA-06-T-I-18 |

---

## 25. ADRs de la Máquina de Estados

### 25.1. ADR-SM-UC06-001: Cinco Máquinas de Estados Separadas

- **Estado**: ✅ Accepted
- **Contexto:** UC06 tiene múltiples perspectivas de estados: el proceso de registro, el ciclo de vida del nacimiento, el ciclo de vida de la validación genealógica, el ciclo de vida de la verificación DNA y el ciclo de vida del certificado.
- **Decisión**: Modelar 5 máquinas de estados separadas pero relacionadas: una para el proceso de registro (23 estados), otra para el ciclo de vida del nacimiento (8 estados), otra para validación genealógica (6 estados), otra para verificación DNA (7 estados), y otra para el certificado (6 estados).
- **Consecuencias**:
  - ✅ Claridad de responsabilidades
  - ✅ Reutilización de máquinas de estados
  - ✅ Fácil mantenimiento independiente
  - ⚠️ Requiere sincronización entre máquinas
  - ⚠️ Posible confusión si no se documenta bien la relación
  - ⚠️ Necesita trazabilidad clara entre máquinas

### 25.2. ADR-SM-UC06-002: Estados Compuestos para Operaciones Complejas

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación de padres, notificación a stakeholders, emisión de certificado y sellado criptográfico son procesos complejos con múltiples sub-pasos.
- **Decisión**: Modelar como estados compuestos con sub-máquinas en lugar de estados planos.
- **Consecuencias**:
  - ✅ Mejor legibilidad del diagrama principal
  - ✅ Encapsulamiento de complejidad
  - ✅ Reutilización de sub-máquinas en otros UCs
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere herramientas que soporten estados compuestos
  - ⚠️ Puede dificultar debugging

### 25.3. ADR-SM-UC06-003: Regiones Ortogonales para Validación de Padres en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de madre y padre son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar regiones ortogonales en el estado `ValidatingParents` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-50% en validación de padres)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 25.4. ADR-SM-UC06-004: Regiones Ortogonales para Notificaciones Multi-Stakeholder

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a diferentes stakeholders (propietario, coordinador, veterinario) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar regiones ortogonales en el estado `NotifyingStakeholders` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-60% en notificaciones)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 25.5. ADR-SM-UC06-005: Regiones Ortogonales para Operaciones Criptográficas en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones criptográficas (SHA-512, Ed25519, ML-DSA-65, RFC 3161 timestamp) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar regiones ortogonales en el estado `SealingCertificate` para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-40% en sellado)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 25.6. ADR-SM-UC06-006: History States para Recovery de Fallos Transitorios

- **Estado**: ✅ Accepted
- **Contexto:** Fallos transitorios en stud books, SENASA, KIZUSHI, DNA labs no deben requerir reinicio completo del registro.
- **Decisión**: Usar History States (deep history) en estados críticos para permitir recovery sin perder progreso.
- **Consecuencias**:
  - ✅ Mejor experiencia de usuario (no reiniciar desde cero)
  - ✅ Reducción de tiempo de recovery
  - ✅ Resiliencia ante fallos transitorios
  - ⚠️ Complejidad de implementación de checkpoints
  - ⚠️ Requiere storage de estado histórico
  - ⚠️ Posible inconsistencia si checkpoint está corrupto

### 25.7. ADR-SM-UC06-007: Estados de Fallo Explícitos (Failed, EventPending, DLQ)

- **Estado**: ✅ Accepted
- **Contexto:** Los fallos no son excepciones raras; son parte normal del flujo que debe modelarse explícitamente.
- **Decisión**: Modelar 3 estados de fallo/recovery explícitos en lugar de manejar fallos como excepciones no modeladas.
- **Consecuencias**:
  - ✅ Todos los caminos de fallo documentados
  - ✅ Recovery strategies explícitas
  - ✅ Mejor debugging y monitoring
  - ⚠️ Diagrama más complejo
  - ⚠️ Requiere manejo de cada estado de fallo
  - ⚠️ Necesita alertas y dashboards para estados de fallo

### 25.8. ADR-SM-UC06-008: Estados de Fallback (HandlingFallbackManual, HandlingFallbackCertificate, HandlingFallbackNotification)

- **Estado**: ✅ Accepted
- **Contexto:** Cuando stud books, KIZUSHI o SENASA fallan, el sistema debe continuar con funcionalidad reducida sin bloquear el registro.
- **Decisión**: Modelar `HandlingFallbackManual`, `HandlingFallbackCertificate` y `HandlingFallbackNotification` como estados explícitos con transiciones específicas.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Audit trail de fallbacks
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoreo de uso de fallbacks

### 25.9. ADR-SM-UC06-009: Estados de DNA con Ciclo de Vida Completo

- **Estado**: ✅ Accepted
- **Contexto:** La verificación DNA tiene un ciclo de vida completo desde no solicitado hasta verificado/inconsistente/fallido, con estados intermedios críticos.
- **Decisión**: Modelar 7 estados del DNA: `NoSolicitado`, `Solicitado`, `MuestrasTomadas`, `EnProceso`, `Verificado`, `Inconsistente`, `Fallido`.
- **Consecuencias**:
  - ✅ Ciclo de vida completo documentado
  - ✅ Transiciones explícitas y validadas
  - ✅ Fácil extensión a nuevos estados
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere sincronización con máquina del proceso
  - ⚠️ Necesita validación de invariantes

### 25.10. ADR-SM-UC06-010: Estados de Certificado con Ciclo de Vida Completo

- **Estado**: ✅ Accepted
- **Contexto:** El certificado de nacimiento tiene un ciclo de vida completo desde pendiente hasta permanente/expirado, con estados intermedios críticos (temporal, reintentando).
- **Decisión**: Modelar 6 estados del certificado: `Pendiente`, `Emitiendo`, `Temporal`, `Permanente`, `Reintentando`, `Expirado`.
- **Consecuencias**:
  - ✅ Ciclo de vida completo documentado
  - ✅ Transiciones explícitas y validadas
  - ✅ Fácil extensión a nuevos estados
  - ⚠️ Complejidad adicional de modelado
  - ⚠️ Requiere sincronización con máquina del proceso
  - ⚠️ Necesita validación de invariantes

---

## 26. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SM-UC06-001** | Deadlock en regiones ortogonales | 2 | 5 | 10 | Timeouts explícitos + circuit breakers | Architect |
| **RISK-SM-UC06-002** | History state corrupto tras fallo | 1 | 4 | 4 | Validation de checkpoints + fallback a Idle | SRE Lead |
| **RISK-SM-UC06-003** | Transición ambigua por guardas solapadas | 2 | 4 | 8 | Guardas mutuamente excluyentes + tests | QA Lead |
| **RISK-SM-UC06-004** | Estado huérfano no alcanzable | 1 | 3 | 3 | Validación automática en CI/CD | Tech Lead |
| **RISK-SM-UC06-005** | Performance degradation en estado SealingCertificate | 3 | 4 | 12 | Async sealing + buffer + retry | Crypto Lead |
| **RISK-SM-UC06-006** | Stud book no responde en timeout | 3 | 4 | 12 | Circuit breaker + fallback a validación manual | Integration Lead |
| **RISK-SM-UC06-007** | SENASA no responde en timeout | 3 | 3 | 9 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-SM-UC06-008** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Certificado temporal + job de reintento | SRE Lead |
| **RISK-SM-UC06-009** | DNA verification tarda más de 30 días | 2 | 3 | 6 | Timeout + notificación a veterinario | Integration Lead |
| **RISK-SM-UC06-010** | Validación manual no se completa en 72h | 3 | 3 | 9 | Escalado automático + alertas | Operations Lead |

---

## 27. Referencias Cruzadas

### 27.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-06) | Entidades y VOs |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/11) | Integración bidireccional |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Máquina de estados global del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de estados |
| `13_Test_Strategy_and_Acceptance.md` | Tests de estados y transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 27.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en estado SealingCertificate |
| `11_Privacy_Framework.md` | Privacidad en estados de DNA |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9) |

### 27.3. Estándares Externos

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
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 27.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas de estados |
| **Implementation** | XState, StateMachine, Akka FSM | Implementación de estados |
| **Validation** | Custom scripts | Validación de máquina |
| **Testing** | Jest, Pytest | Tests de estados y transiciones |
| **Monitoring** | Prometheus, Grafana | Métricas de estados |
| **Documentation** | Markdown, Git | Versionado |

---

## 28. Historial de Cambios

| Versión | Fecha | Fecha | Autor | Descripción |
|---------|-------|-------|-------|-------------|
| 1.0 | 2026-12-22 | 2026-12-22 | Gastón Ruiz | Creación inicial de la máquina de estados con 5 máquinas (proceso + nacimiento + validación + DNA + certificado), 23 estados del proceso, 8 estados de nacimiento, 6 estados de validación, 7 estados de DNA, 6 estados de certificado, 70+ transiciones con guardas y efectos, 10 estados compuestos con sub-máquinas, 6 regiones ortogonales, historias y checkpoints, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 10 riesgos |

---

## 29. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Sub-Máquinas en PlantUML (source code)
- **Anexo C:** Máquina de Estados del Nacimiento en PlantUML (source code)
- **Anexo D:** Máquina de Estados de ValidaciónGenealogica en PlantUML (source code)
- **Anexo E:** Máquina de Estados de VerificacionDNA en PlantUML (source code)
- **Anexo F:** Máquina de Estados de CertificadoNacimiento en PlantUML (source code)
- **Anexo G:** Matriz de Estados vs. Actividades (CSV)
- **Anexo H:** Matriz de Estados vs. Requisitos (CSV)
- **Anexo I:** Tabla Completa de Transiciones (CSV)
- **Anexo J:** Performance Benchmarks por Estado
- **Anexo K:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo L:** Ethics Compliance Checklist (GDPR Art. 9)
- **Anexo M:** Audit Trail Specification
- **Anexo N:** DNA Lifecycle State Transitions
- **Anexo O:** Certificate Lifecycle State Transitions
- **Anexo P:** UML 2.5 State Machines Specification (https://www.omg.org/spec/UML/)
- **Anexo Q:** Harel Statecharts Paper (https://www.wisdom.weizmann.ac.il/~harel/)
- **Anexo R:** SCXML Specification (https://www.w3.org/TR/scxml/)
- **Anexo S:** XState Documentation (https://xstate.js.org/docs/)
- **Anexo T:** Akka FSM Documentation (https://doc.akka.io/docs/akka/current/typed/fsm.html)
- **Anexo U:** ISO 11784/11785 - Microchips de Animales
- **Anexo V:** UELN Standard (WAHO)
- **Anexo W:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo X:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Y:** GDPR Art. 9 - Special Categories of Data
- **Anexo Z:** RFC 3126 - Long-Term Validation
- **Anexo AA:** RFC 3161 - Timestamps

---

<div align="center">
<i>馬 — "Caballo" — La máquina de estados como corazón del comportamiento dinámico del registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene la máquina de estados del UC UMA-06. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>