# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (sequenceDiagram nativo)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Secuencia](#3-principios-de-diseño-del-diagrama-de-secuencia)
- [4. Diagrama de Secuencia Principal (Flujo de Éxito)](#4-diagrama-de-secuencia-principal-flujo-de-éxito)
- [5. Diagramas de Flujos Alternativos](#5-diagramas-de-flujos-alternativos)
- [6. Diagramas de Flujos de Excepción](#6-diagramas-de-flujos-de-excepción)
- [7. Descripción Detallada de Mensajes](#7-descripción-detallada-de-mensajes)
- [8. Matriz de Mensajes vs. Requisitos](#8-matriz-de-mensajes-vs-requisitos)
- [9. Consideraciones de Concurrencia y Sincronización](#9-consideraciones-de-concurrencia-y-sincronización)
- [10. Consideraciones de Performance (Timelines)](#10-consideraciones-de-performance-timelines)
- [11. Consideraciones Regulatorias, de Compliance y Éticas](#11-consideraciones-regulatorias-de-compliance-y-éticas)
- [12. Trazabilidad](#12-trazabilidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Evolución hacia el Final Class Design](#15-evolución-hacia-el-final-class-design)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)
- [17. Historial de Cambios](#17-historial-de-cambios)
- [18. Anexos](#18-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Sequence Diagram** modela las **interacciones dinámicas entre los componentes** del caso de uso **UMA-09: Gestionar Nombres y Alias** a lo largo del tiempo, siguiendo el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (`alt`, `opt`, `loop`, `par`, `break`, `critical`) y los **timelines de performance** para cada flujo, con énfasis en las particularidades únicas de este UC:

- **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos
- **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO)
- **Verificación externa** de unicidad con APIs de Stud Books
- **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres, cifrada con AES-256-GCM)
- **Autenticación fuerte** con MFA para cambios críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Fallback asíncrono** cuando APIs externas no responden
- **Integración bidireccional** con Stud Books oficiales
- **Prevención de fraude** mediante auditoría criptográfica
- **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los componentes BCE interactúan paso a paso
2. **Documentar mensajes**: Especificar nombre, parámetros, tipo (sync/async) y retorno de cada mensaje
3. **Modelar fragmentos de interacción**: `alt` (alternativas), `opt` (opcionales), `loop` (bucles), `par` (paralelo), `break` (excepción), `critical` (sección crítica ACID)
4. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
5. **Detectar gaps**: Identificar mensajes o componentes faltantes antes de la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Servir de base**: Para el diseño final de clases y la implementación de código
8. **Documentar performance**: Timelines estimados para cada interacción
9. **Modelar concurrencia**: Procesamiento paralelo de validaciones, notificaciones y sellado
10. **Modelar fallbacks graceful**: Stud Book asíncrono, validación local, reconciliación
11. **Modelar integración bidireccional**: Con Stud Books
12. **Modelar protección especial**: De justificaciones (GDPR Art. 5 y 16)

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** con el flujo de éxito completo
- ✅ **6 diagramas de flujos alternativos** (registro alias, consulta historial, desactivación, establecimiento principal, fallback Stud Book, reconciliación)
- ✅ **8 diagramas de flujos de excepción** (errores de validación, timeout Stud Book, KIZUSHI no disponible, MFA fallido, justificación insuficiente, lista negra, nombre duplicado, concurrencia)
- ✅ **Descripción detallada** de cada mensaje (parámetros, tipo, retorno, SLA)
- ✅ **Matriz de mensajes vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con timelines detallados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos
- ✅ **Evolución** hacia el Final Class Design

### 1.4. No Alcance

- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Implementación de código (→ repositorio)
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-09) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-09) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-09) | **Complementa**: estados gestionados |
| `06_Robustness_Diagram.md` (UMA-09) | **Refina**: componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 5 y 16) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC09 |
|----------|--------------|-------------|
| **Lifeline** | Línea punteada vertical | Vida del componente (Actor, Boundary, Control, Entity, System) |
| **Activation Bar** | Rectetángulo delgado en lifeline | Período de actividad del componente |
| **Synchronous Message** | Línea sólida con flecha cerrada | Llamada síncrona con espera de respuesta |
| **Asynchronous Message** | Línea sólida con flecha abierta | Llamada asíncrona sin espera (ej. Kafka) |
| **Reply Message** | Línea punteada con flecha abierta | Respuesta a un mensaje síncrono |
| **Self Message** | Línea que vuelve al mismo componente | Llamada interna al mismo componente |
| **Fragment (alt)** | Rectángulo con `alt` | Comportamiento alternativo (if/else) |
| **Fragment (opt)** | Rectángulo con `opt` | Comportamiento opcional (if) |
| **Fragment (loop)** | Rectángulo con `loop` | Iteración sobre colección (for/while) |
| **Fragment (par)** | Rectángulo con `par` | Ejecución en paralelo |
| **Fragment (break)** | Rectángulo con `break` | Excepción que rompe el flujo |
| **Fragment (critical)** | Rectángulo con `critical` | Sección crítica que no puede ser interrumpida (ACID) |
| **Creation Message** | Línea con `<<create>>` | Creación de un nuevo objeto |
| **Destruction Message** | Línea con `X` | Destrucción de un objeto |

### 2.2. Proceso ICONIX

**Fases aplicadas:**

1. **Domain Modeling** → `04_Initial_Domain_Model.md` ✅
2. **Use Case Modeling** → `02_Use_Case_Diagram.md` ✅
3. **Robustness Analysis** → `06_Robustness_Diagram.md` ✅
4. **Sequence Diagrams** → **Este documento** 🎯
5. **Class Design** → `08_Final_Class_Design.md` ⏳

### 2.3. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **SD1** | **Single Responsibility** | Cada componente tiene una responsabilidad clara en la interacción |
| **SD2** | **High Cohesion** | Mensajes relacionados están agrupados en fragments |
| **SD3** | **Low Coupling** | Dependencias mínimas entre componentes |
| **SD4** | **Traceability** | Cada mensaje trazable a requisitos |
| **SD5** | **Testability** | Mensajes diseñados para ser mockeados en tests |
| **SD6** | **Reusability** | Fragments reutilizables entre flujos |
| **SD7** | **Completeness** | Todos los flujos cubiertos por secuencias |
| **SD8** | **Consistency** | Notación UML estándar en todo el diagrama |
| **SD9** | **Readability** | Diagrama legible, evitando "spaghetti" de mensajes |
| **SD10** | **Identity-Aware** | Procesos de identidad modelados explícitamente |
| **SD11** | **Validation-Aware** | Validaciones multi-nivel modeladas |
| **SD12** | **Async-Processing-Aware** | Procesamiento asíncrono con mensajes asíncronos |
| **SD13** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **SD14** | **Regulatory-Aware** | Cumplimiento con WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **SD15** | **Privacy-Aware** | Protección de justificaciones (GDPR Art. 5 y 16) |
| **SD16** | **MFA-Aware** | Autenticación fuerte para cambios críticos |
| **SD17** | **Graceful Fallback** | Fallbacks graceful modelados con `alt` |
| **SD18** | **Bidirectional Integration** | Integración con Stud Books |
| **SD19** | **Blacklist-Aware** | Lista negra de palabras prohibidas |
| **SD20** | **Encryption-Aware** | Cifrado de justificaciones con AES-256-GCM |
| **SD21** | **History-Preservation** | Preservación de historial inmutable |
| **SD22** | **Reconciliation-Aware** | Reconciliación con Stud Book |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Propietario`, `Coordinador` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebForm`, `API_Endpoint` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `NombreCoord`, `FileVal` |
| **Entity** | Sustantivo de dominio | `Nombre`, `Solicitud` |
| **System** | Nombre del sistema externo | `StudBook`, `KIZUSHI` |
| **Message** | verbo + sustantivo (camelCase) | `validateToken()`, `persistData()` |
| **Parameter** | nombre: Tipo | `token: string`, `texto: TextoNombre` |
| **Return** | `return Result<Tipo>` | `return Result<Nombre>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (Stud Book, KIZUSHI) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: WAHO/ISO/SENASA] [ETH: GDPR Art. 5/16]
```

---

## 4. Diagrama de Secuencia Principal (Flujo de Éxito)

### 4.1. Diagrama UML Completo

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'actorBkg': '#3498db', 'actorBorder': '#2980b9', 'actorTextColor': '#fff', 'actorLineColor': '#95a5a6', 'signalColor': '#ecf0f1', 'signalTextColor': '#ecf0f1', 'noteBkgColor': '#34495e', 'noteTextColor': '#ecf0f1', 'noteBorderColor': '#95a5a6', 'activationBkgColor': '#2ecc71', 'activationBorderColor': '#27ae60'}}}%%
sequenceDiagram
    autonumber

    actor Prop as Propietario
    participant Web as WebForm
    participant API as API_Endpoint
    participant Coord as NombreCoordinator
    participant MFA as MFAValidator
    participant Perm as PermissionValidator
    participant Val as ValidadorNombres
    participant LN as GestorListaNegra
    participant Just as GestorJustificaciones
    participant Sol as GestorSolicitudes
    participant Sync as SincronizadorStudBook
    participant SBInt as StudBookIntegration
    participant SB as StudBook_API
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Seal as SealingManager
    participant Event as EventPublisher
    participant Kafka as Kafka
    participant Notif as NotificationService
    participant NOTIFY as NOTIFY

    rect rgb(20, 60, 100)
        Note over Prop,API: == Inicio de Solicitud de Cambio ==
        Prop ->> Web: solicitarCambioNombre(nuevo, justificacion)<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/nombres/{id}/cambiar<br/>{body: SolicitudCambioCommand}<br/>[< 500ms]
        activate API
        API ->> Coord: solicitarCambio(command, actor)<br/>[< 2000ms total]
        activate Coord
    end

    rect rgb(30, 70, 50)
        Note over Coord,Perm: == Autenticacion y Autorizacion ==
        Coord ->> MFA: validateMFA(token) [SLA: <500ms]
        activate MFA
        MFA ->> MFA: validateMFAChallenge()
        MFA -->> Coord: return Result<boolean>
        deactivate MFA

        Coord ->> Perm: checkPermission(claims, "uma:nombre:update") [SLA: <50ms]
        activate Perm
        Perm ->> Perm: evaluatePolicies()
        Perm -->> Coord: return Result<boolean>
        deactivate Perm
    end

    rect rgb(70, 50, 30)
        Note over Coord,Just: == Validaciones Multi-Nivel ==
        Coord ->> Val: validarFormato(texto) [SLA: <100ms]
        activate Val
        Val ->> Val: validarLongitud()
        Val ->> Val: validarCaracteres()
        Val ->> Val: validarNoNumeroPuro()
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> LN: validarListaNegra(texto) [SLA: <50ms]
        activate LN
        LN ->> LN: consultarLista()
        LN -->> Coord: return Result<boolean>
        deactivate LN

        Coord ->> Val: validarPrefijo(texto, equinoId) [SLA: <50ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> Just: validarJustificacion(justificacion) [SLA: <50ms]
        activate Just
        Just ->> Just: validarLongitudMin50()
        Just -->> Coord: return Result<boolean>
        deactivate Just

        Coord ->> Just: cifrarJustificacion(justificacion) [SLA: <100ms]
        activate Just
        Just ->> Just: encryptWithAES256GCM()
        Just -->> Coord: return Result<Justificacion>
        deactivate Just
    end

    rect rgb(50, 30, 70)
        Note over Coord,SB: == Sincronizacion con Stud Book ==
        Coord ->> Sync: verificarDisponibilidad(texto, anio) [SLA: <2000ms]
        activate Sync
        Sync ->> SBInt: verificarDisponibilidad(texto, anio)
        activate SBInt
        SBInt ->> SB: GET /v1/nombres/disponibilidad<br/>[timeout: 2000ms]
        activate SB

        alt [Stud Book disponible]
            SB -->> SBInt: return {disponible: true}
            SBInt -->> Sync: return Result<boolean>
        else [Stud Book no disponible]
            SB -->> SBInt: return Error {timeout}
            SBInt ->> SBInt: activateCircuitBreaker()
            Note right of SBInt: RNF-UMA-09-002:<br/>Circuit breaker se abre<br/>tras 5 fallos consecutivos
            SBInt ->> Sync: handleFallback()
            Sync ->> Sync: marcarComoPendiente()
            Sync -->> Coord: return Result<boolean> {pendiente}
        end
        deactivate SB
        deactivate SBInt

        Sync -->> Coord: return Result<boolean>
        deactivate Sync
    end

    rect rgb(30, 70, 70)
        Note over Coord,Sol: == Creacion de Solicitud ==
        Coord ->> Sol: crearSolicitud(texto, justificacion) [SLA: <200ms]
        activate Sol
        Sol ->> Sol: generateId()
        Sol ->> Sol: setState(Pendiente)
        Sol -->> Coord: return Result<SolicitudCambioNombre>
        deactivate Sol
    end

    rect rgb(70, 30, 30)
        Note over Coord,KIZ: == Persistencia y Auditoria ==
        critical Transaccion ACID
            Coord ->> Audit: logAuditEntry(actor, "SolicitudCambioCreada", solicitudId) [SLA: <200ms]
            activate Audit
            Audit ->> KIZ: logAudit(entry)
            activate KIZ
            KIZ -->> Audit: return confirmation
            deactivate KIZ
            Audit -->> Coord: return Result<void>
            deactivate Audit
        end
    end

    rect rgb(70, 70, 30)
        Note over Coord,Kafka: == Emision de Eventos ==
        Coord ->> Event: publishEvents(events) [SLA: <20ms async]
        activate Event
        Event ->> Kafka: publish(topic: "uma.nombre.solicitud.creada", key, value)
        activate Kafka
        Kafka -->> Event: return ack
        deactivate Kafka
        Event -->> Coord: return Result<void>
        deactivate Event

        Coord ->> Seal: sealEvents(events) [SLA: <500ms]
        activate Seal
        par Sellado Criptografico en Paralelo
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
        Seal -->> Coord: return Result<LTVArchive>
        deactivate Seal
    end

    rect rgb(50, 50, 70)
        Note over Coord,NOTIFY: == Notificaciones ==
        Coord ->> Notif: notifyStakeholders(solicitud) [SLA: <500ms]
        activate Notif
        par Notificaciones en Paralelo
            Notif ->> NOTIFY: notifyActor() [Event-driven, async]
            activate NOTIFY
            NOTIFY -->> Notif: return ack
            deactivate NOTIFY
        and
            Notif ->> SB: notifyStudBook() [Event-driven, async]
            activate SB
            SB -->> Notif: return ack
            deactivate SB
        end
        Notif -->> Coord: return Result<void>
        deactivate Notif
    end

    rect rgb(20, 60, 100)
        Note over Coord,Prop: == Respuesta al Cliente ==
        Coord -->> API: return SolicitudResponse<br/>{HTTP 202 Accepted}
        deactivate Coord
        API -->> Web: return 202 + solicitud details
        deactivate API
        Web -->> Prop: showConfirmation("Solicitud enviada")
        deactivate Web
    end

    Note over Coord: **Orchestrator Principal:**<br/>Coordina todas las operaciones<br/>de gestion de nombres
    Note over Just: **Cifrado de Justificacion:**<br/>AES-256-GCM<br/>GDPR Art. 5, 16 compliant
    Note over Seal: **Sellado Criptografico:**<br/>SHA-512 + Ed25519 + ML-DSA-65<br/>RFC 3161 + RFC 3126
    Note over Sync: **Sincronizador Stud Book:**<br/>Circuit breaker + fallback<br/>asincrono con reintentos

```

**Duración total estimada:** ~1500ms (p50), ~2500ms (p95)

### 4.2. Resumen del Flujo Principal

| Fase | Componentes Involucrados | Duración Estimada (p95) |
|------|--------------------------|-------------------------|
| **Inicio** | Prop, Web, API, Coord | < 100ms |
| **Autenticación y Autorización** | MFA, Perm | < 550ms |
| **Validaciones Multi-Nivel** | Val, LN, Just | < 350ms |
| **Sincronización con Stud Book** | Sync, SBInt, SB | < 2000ms |
| **Creación de Solicitud** | Sol | < 200ms |
| **Persistencia y Auditoría** | Audit, KIZ | < 200ms |
| **Emisión de Eventos** | Event, Kafka, Seal, KIZ | < 700ms |
| **Notificaciones** | Notif, NOTIFY, SB | < 500ms |
| **Respuesta al Cliente** | Coord, API, Web, Prop | < 50ms |
| **TOTAL** | — | **~2500ms (p95)** |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Flujo Alternativo 1: Registro de Alias Interno

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor CoordActor as Coordinador
    participant Web as WebForm
    participant API as API_Endpoint
    participant NombreCoord as NombreCoordinator
    participant GestorAlias as GestorAlias
    participant Val as ValidadorNombres
    participant LN as GestorListaNegra
    participant Nombre as Nombre
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over CoordActor,API: == Inicio de Registro de Alias ==
        CoordActor ->> Web: seleccionarEquino("Agregar Alias")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/nombres/{id}/alias<br/>{body: AliasCommand}<br/>[< 500ms]
        activate API
        API ->> NombreCoord: agregarAlias(command, actor)
        activate NombreCoord
    end

    rect rgb(70, 50, 30)
        Note over NombreCoord,LN: == Validaciones ==
        NombreCoord ->> Val: validarFormato(texto) [SLA: <100ms]
        activate Val
        Val -->> NombreCoord: return Result<boolean>
        deactivate Val

        NombreCoord ->> LN: validarListaNegra(texto) [SLA: <50ms]
        activate LN
        LN -->> NombreCoord: return Result<boolean>
        deactivate LN

        NombreCoord ->> GestorAlias: validarUnicidad(texto, tenantId) [SLA: <100ms]
        activate GestorAlias
        GestorAlias -->> NombreCoord: return Result<boolean>
        deactivate GestorAlias

        NombreCoord ->> GestorAlias: validarLimite(nombreId) [SLA: <50ms]
        activate GestorAlias
        GestorAlias -->> NombreCoord: return Result<boolean> {<= 5}
        deactivate GestorAlias
    end

    rect rgb(30, 70, 70)
        Note over NombreCoord,Nombre: == Creacion de Alias ==
        NombreCoord ->> GestorAlias: crearAlias(texto, nombreId) [SLA: <100ms]
        activate GestorAlias
        GestorAlias ->> Nombre: agregarAlias(alias)
        activate Nombre
        Nombre -->> GestorAlias: return Result<void>
        deactivate Nombre
        GestorAlias -->> NombreCoord: return Result<Alias>
        deactivate GestorAlias
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,KIZ: == Auditoria ==
        NombreCoord ->> Audit: logAuditEntry(actor, "AliasRegistrado", aliasId) [SLA: <200ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> NombreCoord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over NombreCoord,CoordActor: == Respuesta ==
        NombreCoord -->> API: return AliasResponse<br/>{HTTP 201 Created}
        deactivate NombreCoord
        API -->> Web: return 201 + alias details
        deactivate API
        Web -->> CoordActor: showConfirmation("Alias registrado")
        deactivate Web
    end

    Note over GestorAlias: **RF-UMA-09-002:**<br/>Registro de alias interno<br/>sin validacion externa
    Note over LN: **BR-UMA-09-004:**<br/>Validacion contra lista negra
```

**Duración total estimada:** ~500ms (p50), ~800ms (p95)

### 5.2. Flujo Alternativo 2: Consulta de Historial Inmutable

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Prop as Propietario
    participant Web as WebForm
    participant API as API_Endpoint
    participant NombreCoord as NombreCoordinator
    participant GestorHist as GestorHistorial
    participant Nombre as Nombre
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Prop,API: == Inicio de Consulta ==
        Prop ->> Web: seleccionarEquino("Ver Historial")<br/>[< 100ms]
        activate Web
        Web ->> API: GET /v1/nombres/{id}/historial<br/>[< 300ms]
        activate API
        API ->> NombreCoord: consultarHistorial(nombreId, actor)
        activate NombreCoord
    end

    rect rgb(30, 70, 70)
        Note over NombreCoord,Nombre: == Recuperacion de Historial ==
        NombreCoord ->> GestorHist: obtenerHistorial(nombreId) [SLA: <300ms]
        activate GestorHist
        GestorHist ->> Nombre: getHistorial()
        activate Nombre
        Nombre -->> GestorHist: return HistorialNombre[]
        deactivate Nombre
        GestorHist -->> NombreCoord: return Result<HistorialResponse>
        deactivate GestorHist
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,KIZ: == Verificacion de Integridad ==
        loop Para cada entrada del historial
            NombreCoord ->> KIZ: verificarFirma(entry) [SLA: <50ms]
            activate KIZ
            KIZ -->> NombreCoord: return {valida: true, ltv_ref: "..."}
            deactivate KIZ
        end
    end

    rect rgb(20, 60, 100)
        Note over NombreCoord,Prop: == Respuesta ==
        NombreCoord -->> API: return HistorialResponse<br/>{HTTP 200 OK}
        deactivate NombreCoord
        API -->> Web: return 200 + historial details
        deactivate API
        Web -->> Prop: mostrarHistorialCompleto()
        deactivate Web
    end

    Note over GestorHist: **RF-UMA-09-013:**<br/>Historial inmutable<br/>con firmas PQC + LTV
    Note over KIZ: **RFC 3126 + RFC 3161:**<br/>Long-Term Validation<br/>con validez 20+ anos
```

**Duración total estimada:** ~300ms (p50), ~500ms (p95)

### 5.3. Flujo Alternativo 3: Desactivación de Alias

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor CoordActor as Coordinador
    participant Web as WebForm
    participant API as API_Endpoint
    participant NombreCoord as NombreCoordinator
    participant GestorAlias as GestorAlias
    participant Nombre as Nombre
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over CoordActor,API: == Inicio de Desactivacion ==
        CoordActor ->> Web: seleccionarAlias("Desactivar")<br/>[< 100ms]
        activate Web
        Web ->> API: DELETE /v1/alias/{id}<br/>[< 500ms]
        activate API
        API ->> NombreCoord: desactivarAlias(aliasId, actor)
        activate NombreCoord
    end

    rect rgb(30, 70, 70)
        Note over NombreCoord,Nombre: == Desactivacion Logica ==
        NombreCoord ->> GestorAlias: desactivar(aliasId) [SLA: <100ms]
        activate GestorAlias
        GestorAlias ->> Nombre: desactivarAlias(aliasId)
        activate Nombre
        Nombre ->> Nombre: markAsInactive()
        Nombre -->> GestorAlias: return Result<void>
        deactivate Nombre
        GestorAlias -->> NombreCoord: return Result<void>
        deactivate GestorAlias
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,KIZ: == Auditoria ==
        NombreCoord ->> Audit: logAuditEntry(actor, "AliasDesactivado", aliasId) [SLA: <200ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> NombreCoord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over NombreCoord,CoordActor: == Respuesta ==
        NombreCoord -->> API: return {status: "desactivado"}<br/>{HTTP 200 OK}
        deactivate NombreCoord
        API -->> Web: return 200 + confirmation
        deactivate API
        Web -->> CoordActor: showConfirmation("Alias desactivado")
        deactivate Web
    end

    Note over Nombre: **RF-UMA-09-005:**<br/>Desactivacion logica (soft delete)<br/>preservando historial
```

**Duración total estimada:** ~400ms (p50), ~600ms (p95)

### 5.4. Flujo Alternativo 4: Establecer Nombre Principal

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Prop as Propietario
    participant Web as WebForm
    participant API as API_Endpoint
    participant NombreCoord as NombreCoordinator
    participant Nombre as Nombre
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Prop,API: == Inicio de Cambio Principal ==
        Prop ->> Web: seleccionarNombre("Establecer como Principal")<br/>[< 100ms]
        activate Web
        Web ->> API: PATCH /v1/nombres/{id}/principal<br/>[< 500ms]
        activate API
        API ->> NombreCoord: establecerPrincipal(nombreId, actor)
        activate NombreCoord
    end

    rect rgb(30, 70, 70)
        Note over NombreCoord,Nombre: == Cambio de Principal ==
        NombreCoord ->> Nombre: establecerPrincipal() [SLA: <100ms]
        activate Nombre
        Nombre ->> Nombre: validateEligible()
        Nombre ->> Nombre: setEsPrincipal(true)
        Nombre ->> Nombre: unsetOthersEsPrincipal()
        Nombre -->> NombreCoord: return Result<void>
        deactivate Nombre
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,KIZ: == Auditoria ==
        NombreCoord ->> Audit: logAuditEntry(actor, "NombrePrincipalCambiado", nombreId) [SLA: <200ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> NombreCoord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over NombreCoord,Prop: == Respuesta ==
        NombreCoord -->> API: return {status: "actualizado"}<br/>{HTTP 200 OK}
        deactivate NombreCoord
        API -->> Web: return 200 + confirmation
        deactivate API
        Web -->> Prop: showConfirmation("Nombre principal actualizado")
        deactivate Web
    end

    Note over Nombre: **RF-UMA-09-006:**<br/>Establecer nombre principal<br/>con constraint de unicidad
```

**Duración total estimada:** ~400ms (p50), ~600ms (p95)

### 5.5. Flujo Alternativo 5: Fallback Asíncrono cuando Stud Book no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber

    participant NombreCoord as NombreCoordinator
    participant Sync as SincronizadorStudBook
    participant SBInt as StudBookIntegration
    participant SB as StudBook_API
    participant FB as FallbackManager
    participant Job as JobScheduler
    participant Sol as GestorSolicitudes
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(50, 30, 70)
        Note over NombreCoord,SB: == Intento de Sincronizacion ==
        NombreCoord ->> Sync: verificarDisponibilidad(texto, anio) [SLA: <2000ms]
        activate Sync
        Sync ->> SBInt: verificarDisponibilidad(texto, anio)
        activate SBInt
        SBInt ->> SB: GET /v1/nombres/disponibilidad<br/>[timeout: 2000ms]
        activate SB

        SB -->> SBInt: return Error {timeout OR connection refused}
        deactivate SB

        SBInt ->> SBInt: activateCircuitBreaker()
        Note right of SBInt: RNF-UMA-09-002:<br/>Circuit breaker se abre<br/>tras 5 fallos consecutivos

        SBInt -->> Sync: return Error
        deactivate SBInt
    end

    rect rgb(70, 50, 30)
        Note over Sync,FB: == Activacion de Fallback ==
        Sync ->> FB: handleStudBookFallback(solicitud) [SLA: <100ms]
        activate FB

        FB ->> Sol: marcarComoPendienteValidacionExterna(solicitudId) [SLA: <100ms]
        activate Sol
        Sol -->> FB: return Result<void>
        deactivate Sol

        FB ->> Job: scheduleRetryJob("sincronizar-stud-book", solicitudId, delay: 60000) [SLA: <100ms]
        activate Job
        Job -->> FB: return Result<void>
        deactivate Job

        FB ->> Audit: logAuditEntry("FallbackStudBookActivado", solicitudId) [SLA: <200ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> FB: return Result<void>
        deactivate Audit

        FB -->> Sync: return Result<void> {solicitud en estado pendiente}
        deactivate FB
    end

    rect rgb(30, 70, 70)
        Note over Job,SB: == Reintentos Asincronos ==
        loop Exponential Backoff (1min, 5min, 15min, 1h, 6h)
            Job ->> SBInt: reintentarSincronizacion(solicitudId)
            activate SBInt
            SBInt ->> SB: GET /v1/nombres/disponibilidad
            activate SB

            alt [Stud Book disponible]
                SB -->> SBInt: return {disponible: true}
                SBInt ->> Sol: aprobarSolicitud(solicitudId)
                activate Sol
                Sol -->> SBInt: return Result<void>
                deactivate Sol
                SBInt -->> Job: return Result<void>
            else [Stud Book no disponible]
                SB -->> SBInt: return Error
                SBInt -->> Job: return Error
                Note right of Job: Programar siguiente reintento<br/>con backoff exponencial
            end
            deactivate SB
            deactivate SBInt
        end
    end

    Note over FB: **RF-UMA-09-010:**<br/>**UC09.2 (Fallback)**<br/>Marcado como "Pendiente de<br/>Validacion Externa"
    Note over Job: **BR-UMA-09-010:**<br/>Reintentos con backoff<br/>exponencial

```

**Duración total estimada:** ~2100ms (p50), ~2500ms (p95)

### 5.6. Flujo Alternativo 6: Reconciliación Periódica con Stud Book

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Cron as CronScheduler
    participant Reconciliation as ReconciliationService
    participant NombreRepo as NombreRepository
    participant SBInt as StudBookIntegration
    participant SB as StudBook_API
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Notif as NotificationService
    participant NOTIFY as NOTIFY

    rect rgb(20, 60, 100)
        Note over Cron,Reconciliation: == Inicio de Reconciliacion ==
        Cron ->> Reconciliation: reconciliarDatos() [cada 24h]
        activate Reconciliation
    end

    rect rgb(70, 50, 30)
        Note over Reconciliation,NombreRepo: == Deteccion de Inconsistencias ==
        Reconciliation ->> NombreRepo: obtenerNombresPendientes() [SLA: <500ms]
        activate NombreRepo
        NombreRepo -->> Reconciliation: return Nombre[] {estado: PendienteValidacion}
        deactivate NombreRepo

        Reconciliation ->> Reconciliation: detectarInconsistencias() [SLA: <1000ms]
        Note right of Reconciliation: Comparar nombres locales<br/>con Stud Book
    end

    rect rgb(50, 30, 70)
        Note over Reconciliation,SB: == Verificacion con Stud Book ==
        loop Para cada inconsistencia detectada
            Reconciliation ->> SBInt: verificarEstado(nombre) [SLA: <2000ms]
            activate SBInt
            SBInt ->> SB: GET /v1/nombres/{id}/estado
            activate SB
            SB -->> SBInt: return {estado: "Aprobado" | "Rechazado" | "NoEncontrado"}
            deactivate SB
            SBInt -->> Reconciliation: return Result<EstadoSincronizacion>
            deactivate SBInt

            alt [Estado: Aprobado]
                Reconciliation ->> NombreRepo: actualizarEstado(nombreId, "Aprobado")
                activate NombreRepo
                NombreRepo -->> Reconciliation: return Result<void>
                deactivate NombreRepo
            else [Estado: Rechazado]
                Reconciliation ->> NombreRepo: actualizarEstado(nombreId, "Rechazado")
                activate NombreRepo
                NombreRepo -->> Reconciliation: return Result<void>
                deactivate NombreRepo
            else [Estado: NoEncontrado]
                Reconciliation ->> NombreRepo: marcarParaRevisionManual(nombreId)
                activate NombreRepo
                NombreRepo -->> Reconciliation: return Result<void>
                deactivate NombreRepo
            end
        end
    end

    rect rgb(70, 30, 30)
        Note over Reconciliation,KIZ: == Auditoria ==
        Reconciliation ->> Audit: logAuditEntry("ReconciliacionCompletada", reporte) [SLA: <200ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> Reconciliation: return Result<void>
        deactivate Audit
    end

    rect rgb(50, 50, 70)
        Note over Reconciliation,NOTIFY: == Notificaciones ==
        Reconciliation ->> Notif: notifyInconsistencias(reporte) [SLA: <500ms]
        activate Notif
        Notif ->> NOTIFY: notifyAdmin()
        activate NOTIFY
        NOTIFY -->> Notif: return ack
        deactivate NOTIFY
        Notif -->> Reconciliation: return Result<void>
        deactivate Notif
    end

    rect rgb(20, 60, 100)
        Note over Reconciliation,Cron: == Finalizacion ==
        Reconciliation -->> Cron: return Result<ReporteReconciliacion>
        deactivate Reconciliation
    end

    Note over Reconciliation: **RF-UMA-09-016:**<br/>Reconciliacion periodica<br/>cada 24 horas
    Note over SBInt: **BR-UMA-09-010:**<br/>Verificacion con fuente<br/>de verdad externa
```

**Duración total estimada:** ~5000ms (p50), ~10000ms (p95)

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Error de Validación de Nombre

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Prop as Propietario
    participant Web as WebForm
    participant API as API_Endpoint
    participant NombreCoord as NombreCoordinator
    participant Val as ValidadorNombres

    rect rgb(20, 60, 100)
        Note over Prop,API: == Inicio de Solicitud ==
        Prop ->> Web: ingresarNombreInvalido("12345")<br/>[solo numeros]
        activate Web
        Web ->> API: POST /v1/nombres/{id}/cambiar
        activate API
        API ->> NombreCoord: solicitarCambio(command, actor)
        activate NombreCoord
    end

    rect rgb(70, 50, 30)
        Note over NombreCoord,Val: == Validacion Fallida ==
        NombreCoord ->> Val: validarFormato(texto) [SLA: <100ms]
        activate Val
        Val ->> Val: validarNoNumeroPuro()
        Val -->> NombreCoord: return Result.fail(NUMERO_PURO_ERROR)
        deactivate Val
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,Prop: == Manejo de Error ==
        NombreCoord ->> NombreCoord: handleError(error)
        Note right of NombreCoord: Registrar error en AuditTrail

        NombreCoord -->> API: return Error(400, "NUMERO_PURO_ERROR")
        deactivate NombreCoord
        API -->> Web: return 400 + error details
        deactivate API
        Web -->> Prop: showError("El nombre no puede ser solo numeros")
        deactivate Web
    end

    Note over Val: **RF-UMA-09-007:**<br/>**BR-UMA-09-003:**<br/>Prohibicion de numeros puros
```

### 6.2. Excepción 2: Error de Validación de Metadata

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Prop as Propietario
    participant Web as WebForm
    participant API as API_Endpoint
    participant NombreCoord as NombreCoordinator
    participant LN as GestorListaNegra

    rect rgb(20, 60, 100)
        Note over Prop,API: == Inicio de Solicitud ==
        Prop ->> Web: ingresarNombreConPalabraProhibida("SOLD TEST")
        activate Web
        Web ->> API: POST /v1/nombres/{id}/cambiar
        activate API
        API ->> NombreCoord: solicitarCambio(command, actor)
        activate NombreCoord
    end

    rect rgb(70, 50, 30)
        Note over NombreCoord,LN: == Validacion de Lista Negra ==
        NombreCoord ->> LN: validarListaNegra(texto) [SLA: <50ms]
        activate LN
        LN ->> LN: consultarLista()
        LN ->> LN: encontrarPalabraProhibida("SOLD")
        LN -->> NombreCoord: return Result.fail(PALABRA_PROHIBIDA_ERROR, "SOLD")
        deactivate LN
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,Prop: == Manejo de Error ==
        NombreCoord ->> NombreCoord: handleError(error)
        Note right of NombreCoord: Registrar error en AuditTrail

        NombreCoord -->> API: return Error(400, "PALABRA_PROHIBIDA_ERROR", palabra: "SOLD")
        deactivate NombreCoord
        API -->> Web: return 400 + error details
        deactivate API
        Web -->> Prop: showError("El nombre contiene una palabra prohibida: SOLD")
        deactivate Web
    end

    Note over LN: **RF-UMA-09-009:**<br/>**BR-UMA-09-004:**<br/>Lista negra de palabras
```

### 6.3. Excepción 3: Timeout en Justificación

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber

    participant NombreCoord as NombreCoordinator
    participant Just as GestorJustificaciones

    rect rgb(70, 50, 30)
        Note over NombreCoord,Just: == Cifrado de Justificacion ==
        NombreCoord ->> Just: cifrarJustificacion(justificacion) [SLA: <100ms]
        activate Just
        Just ->> Just: encryptWithAES256GCM()

        alt [Timeout]
            Just -->> NombreCoord: return Error {TIMEOUT}
            NombreCoord ->> NombreCoord: handleError(error)
            Note right of NombreCoord: Reintentar con justificacion mas corta<br/>o comprimir
        else [Exito]
            Just -->> NombreCoord: return Result<Justificacion>
        end
        deactivate Just
    end

    Note over Just: **RF-UMA-09-014:**<br/>**RS-UMA-09-019:**<br/>Cifrado en reposo<br/>con AES-256-GCM

```

### 6.4. Excepción 4: Stud Book no Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Sync as SincronizadorStudBook
    participant SBInt as StudBookIntegration
    participant FB as FallbackManager
    participant SB as StudBook_API

    rect rgb(50, 30, 70)
        Note over Sync,SB: == Intento de Sincronizacion ==
        Sync ->> SBInt: verificarDisponibilidad(texto, anio) [SLA: <2000ms]
        activate SBInt
        SBInt ->> SB: GET /v1/nombres/disponibilidad<br/>[timeout: 2000ms]
        activate SB

        SB -->> SBInt: return Error {TIMEOUT OR CONNECTION_REFUSED}
        deactivate SB
    end

    rect rgb(70, 30, 30)
        Note over SBInt,FB: == Activacion de Circuit Breaker ==
        SBInt ->> SBInt: activateCircuitBreaker()
        Note right of SBInt: RNF-UMA-09-002:<br/>Circuit breaker se abre<br/>tras 5 fallos consecutivos

        SBInt ->> FB: handleStudBookFallback(solicitud) [SLA: <100ms]
        activate FB

        FB ->> FB: storeInQueueLocal(solicitud)
        FB -->> SBInt: return Result<void> {solicitud en queue local}
        deactivate FB

        SBInt -->> Sync: return Result<void> {fallback activado}
        deactivate SBInt
    end

    Note over FB: **RNF-UMA-09-018:**<br/>**UC09.2 (Fallback)**<br/>Fallback a queue local<br/>cuando Stud Book no disponible
```

### 6.5. Excepción 5: KIZUSHI no Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber

    participant Seal as SealingManager
    participant KIZ as KIZUSHI

    rect rgb(70, 30, 30)
        Note over Seal,KIZ: == Intento de Sellado ==
        Seal ->> KIZ: sealEvent(event) [timeout: 1000ms]
        activate KIZ

        KIZ -->> Seal: return Error {TIMEOUT OR CONNECTION_REFUSED}
        deactivate KIZ
    end

    rect rgb(70, 50, 30)
        Note over Seal,Seal: == Buffer y Reintento ==
        Seal ->> Seal: bufferEventLocally(event)

        loop Reintentos con Exponential Backoff [1..3]
            Seal ->> KIZ: sealEvent(event) [timeout: 1000ms]
            activate KIZ

            alt [KIZUSHI disponible]
                KIZ -->> Seal: return confirmation
            else [KIZUSHI no disponible]
                KIZ -->> Seal: return Error
            end
            deactivate KIZ
        end
    end

    rect rgb(70, 30, 30)
        Note over Seal,Seal: == Manejo de Fallo Persistente ==
        alt [Todos los reintentos fallan]
            Seal ->> Seal: sendToDLQ(event)
            Seal ->> Seal: alertSRE()
            Note right of Seal: RF-UMA-09-067
        else [Algun reintento exitoso]
            Note right of Seal: Continuar con flujo normal
        end
    end

    Note over Seal: **RF-UMA-09-067:**<br/>Buffer + retry + DLQ<br/>cuando KIZUSHI no disponible

```

### 6.6. Excepción 6: Equino No Encontrado

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant NombreCoord as NombreCoordinator
    participant GestorAlias as GestorAlias
    participant HITO as HITO

    rect rgb(30, 70, 70)
        Note over NombreCoord,HITO: == Validacion de Relacion ==
        NombreCoord ->> GestorAlias: validateRelation(actor, equinoId) [SLA: <100ms]
        activate GestorAlias
        GestorAlias ->> HITO: validateRelation(actor, equinoId) [REST]
        activate HITO

        HITO -->> GestorAlias: return Error {EQUINO_NO_ENCONTRADO}
        deactivate HITO

        GestorAlias -->> NombreCoord: return Result.fail(EQUINO_NO_ENCONTRADO)
        deactivate GestorAlias
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,NombreCoord: == Manejo de Error ==
        NombreCoord ->> NombreCoord: handleError(error)
        Note right of NombreCoord: Retornar 404 Not Found al cliente
    end

    Note over GestorAlias: **RF-UMA-09-023:**<br/>Validacion de relacion<br/>actor-equino
```

### 6.7. Excepción 7: Permisos Insuficientes

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant NombreCoord as NombreCoordinator
    participant Perm as PermissionValidator
    participant SHUGO as SHUGO

    rect rgb(30, 70, 50)
        Note over NombreCoord,SHUGO: == Validacion de Permisos ==
        NombreCoord ->> Perm: checkPermission(claims, "uma:nombre:update") [SLA: <50ms]
        activate Perm
        Perm ->> SHUGO: evaluatePolicies(claims) [OPA/Rego]
        activate SHUGO

        SHUGO -->> Perm: return Decision {deny}
        deactivate SHUGO

        Perm -->> NombreCoord: return Result.fail(INSUFFICIENT_PERMISSIONS)
        deactivate Perm
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,NombreCoord: == Manejo de Error ==
        NombreCoord ->> NombreCoord: handleError(error)
        Note right of NombreCoord: Retornar 403 Forbidden al cliente
        Note right of NombreCoord: Loguear intento como posible<br/>violacion de seguridad
    end

    Note over Perm: **RF-UMA-09-031:**<br/>**RNF-UMA-09-031:**<br/>Validacion de permisos<br/>RBAC + ABAC + ReBAC
```

### 6.8. Excepción 8: Nombre Duplicado Detectado

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber

    actor Prop as Propietario
    participant Web as WebForm
    participant NombreCoord as NombreCoordinator
    participant Sync as SincronizadorStudBook
    participant SBInt as StudBookIntegration
    participant SB as StudBook_API

    rect rgb(20, 60, 100)
        Note over Prop,Web: == Inicio de Solicitud ==
        Prop ->> Web: ingresarNombreDuplicado("HF Esperanza")
        activate Web
        Web ->> NombreCoord: solicitarCambio(command, actor)
        activate NombreCoord
    end

    rect rgb(50, 30, 70)
        Note over NombreCoord,SB: == Verificacion de Unicidad ==
        NombreCoord ->> Sync: verificarDisponibilidad(texto, anio) [SLA: <2000ms]
        activate Sync
        Sync ->> SBInt: verificarDisponibilidad(texto, anio)
        activate SBInt
        SBInt ->> SB: GET /v1/nombres/disponibilidad
        activate SB

        SB -->> SBInt: return {disponible: false, motivo: "Nombre ya registrado en 2020"}
        deactivate SB
        SBInt -->> Sync: return Result.fail(NOMBRE_DUPLICADO)
        deactivate SBInt
        Sync -->> NombreCoord: return Result.fail(NOMBRE_DUPLICADO)
        deactivate Sync
    end

    rect rgb(70, 30, 30)
        Note over NombreCoord,Prop: == Manejo de Duplicado ==
        NombreCoord -->> Web: return Error(409, "NOMBRE_DUPLICADO", detalles)
        deactivate NombreCoord
        Web -->> Prop: mostrarComparacionVisual(detalles)
        deactivate Web

        Prop ->> Web: decidirAccion() {reemplazar/cancelar}
        activate Web

        alt [Decision: Cancelar]
            Web -->> Prop: showConfirmation("Solicitud cancelada")
        else [Decision: Reemplazar]
            Web ->> NombreCoord: reemplazarNombre(nombreId, nuevoTexto)
            activate NombreCoord
            Note right of NombreCoord: Continuar con flujo normal<br/>con nuevo texto
            NombreCoord -->> Web: return Result<void>
            deactivate NombreCoord
            Web -->> Prop: showConfirmation("Nombre reemplazado")
        end
        deactivate Web
    end

    Note over Sync: **RF-UMA-09-021:**<br/>Deteccion de nombres duplicados<br/>por verificacion con Stud Book

```

---

## 7. Descripción Detallada de Mensajes

### 7.1. Tabla de Mensajes Principales

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 1 | Prop | Web | `solicitarCambioNombre()` | Sync | nuevo, justificacion | void | < 100ms | RF-001 a RF-008 |
| 2 | Web | API | `POST /v1/nombres/{id}/cambiar` | Sync | body: SolicitudCambioCommand | HTTP 202/400 | < 500ms | RF-001 a RF-018 |
| 3 | API | NombreCoord | `solicitarCambio()` | Sync | command, actor | Result<SolicitudResponse> | < 2000ms | RF-001 a RF-018 |
| 4 | NombreCoord | MFA | `validateMFA()` | Sync | token: string | Result<Claims> | < 500ms | RF-004 |
| 5 | NombreCoord | Perm | `checkPermission()` | Sync | claims, action | Result<boolean> | < 50ms | RF-004 |
| 6 | NombreCoord | Val | `validarFormato()` | Sync | texto: TextoNombre | Result<boolean> | < 100ms | RF-007 a RF-009 |
| 7 | NombreCoord | LN | `validarListaNegra()` | Sync | texto: TextoNombre | Result<boolean> | < 50ms | RF-009 |
| 8 | NombreCoord | Just | `validarJustificacion()` | Sync | justificacion: string | Result<boolean> | < 50ms | RF-014 |
| 9 | NombreCoord | Just | `cifrarJustificacion()` | Sync | justificacion: string | Result<Justificacion> | < 100ms | RF-014 |
| 10 | NombreCoord | Sync | `verificarDisponibilidad()` | Sync | texto, anio | Result<boolean> | < 2000ms | RF-010 |
| 11 | NombreCoord | Sol | `crearSolicitud()` | Sync | texto, justificacion | Result<SolicitudCambioNombre> | < 200ms | RF-004 |
| 12 | NombreCoord | Audit | `logAuditEntry()` | Sync | actor, accion, recurso | Result<void> | < 200ms | RF-013 |
| 13 | NombreCoord | Event | `publishEvents()` | Async | events | Result<void> | < 20ms | RF-013 |
| 14 | NombreCoord | Seal | `sealEvents()` | Sync | events | Result<LTVArchive> | < 500ms | RF-013 |
| 15 | NombreCoord | Notif | `notifyStakeholders()` | Sync | solicitud | Result<void> | < 500ms | RF-017 |

### 7.2. Mensajes de Sistemas Externos

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 16 | SBInt | SB | `GET /v1/nombres/disponibilidad` | Sync | texto, anio | {disponible: boolean} | < 2000ms | RF-010 |
| 17 | Event | Kafka | `publish()` | Async | topic, key, value | ack | < 20ms | RF-013 |
| 18 | Seal | KIZUSHI | `getTimestamp()` | Sync | hash | Timestamp | < 50ms | RF-013 |
| 19 | Seal | KIZUSHI | `storeInWORM()` | Sync | archive | ltv_archive_ref | < 200ms | RF-013 |
| 20 | Notif | NOTIFY | `notifyActor()` | Async | — | ack | < 500ms | RF-017 |
| 21 | Notif | SB | `notifyStudBook()` | Async | — | ack | < 500ms | RF-016 |

---

## 8. Matriz de Mensajes vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| `solicitarCambioNombre()` | RF-001 a RF-008 | 44.4% |
| `POST /v1/nombres/{id}/cambiar` | RF-001 a RF-018 | 100% |
| `solicitarCambio()` | RF-001 a RF-018 | 100% |
| `validateMFA()` | RF-004 | 5.6% |
| `checkPermission()` | RF-004 | 5.6% |
| `validarFormato()` | RF-007 a RF-009 | 16.7% |
| `validarListaNegra()` | RF-009 | 5.6% |
| `validarJustificacion()` | RF-014 | 5.6% |
| `cifrarJustificacion()` | RF-014 | 5.6% |
| `verificarDisponibilidad()` | RF-010 | 5.6% |
| `crearSolicitud()` | RF-004 | 5.6% |
| `logAuditEntry()` | RF-013 | 5.6% |
| `publishEvents()` | RF-013 | 5.6% |
| `sealEvents()` | RF-013 | 5.6% |
| `notifyStakeholders()` | RF-017 | 5.6% |
| **TOTAL** | **18 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-003 | 100% |
| **Seguridad** | RNF-004 a RNF-006 | 100% |
| **Usabilidad** | RNF-007 a RNF-008 | 100% |
| **Compliance** | RNF-009 a RNF-010 | 100% |
| **TOTAL** | **10 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Fragmentos de Concurrencia (`par`)

| Fragmento | Descripción | Componentes Involucrados | Sincronización |
|-----------|-------------|--------------------------|----------------|
| **F-001** | Sellado criptográfico en paralelo | Seal (SHA-512, Ed25519, ML-DSA-65, Timestamp) | Join implícito antes de `createLTVArchive()` |
| **F-002** | Notificaciones en paralelo | Notif -> NOTIFY, SB | Join implícito al final del bloque `par` |
| **F-003** | Validaciones multi-nivel en paralelo (opcional) | Val, LN, Just | Join implícito antes de continuar |

### 9.2. Secciones Críticas (`critical`)

| Sección | Descripción | Componentes Involucrados | Garantía |
|---------|-------------|--------------------------|----------|
| **C-001** | Transacción ACID de persistencia + auditoría | Audit, KIZUSHI | Atomicidad, Consistencia, Aislamiento, Durabilidad |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación en Secuencia |
|-----------|-------------------------|
| **Doble solicitud de cambio** | Optimistic locking con `version` field en `Nombre` |
| **Doble registro de alias** | Database constraint `UNIQUE(tenant_id, alias_texto, activo)` |
| **Cambio de nombre mientras se valida** | Estado de nombre bloquea operaciones conflictivas |
| **Sincronización concurrente con Stud Book** | Distributed lock en Redis |
| **Múltiples intentos de MFA** | Rate limiting + account lockout |

---

## 10. Consideraciones de Performance (Timelines)

### 10.1. Timelines por Fase

| Fase | Componentes | p50 | p95 | p99 | SLA |
|------|-------------|-----|-----|-----|-----|
| **Inicio** | Prop, Web, API, NombreCoord | 50ms | 100ms | 150ms | < 200ms |
| **Autenticación y Autorización** | MFA, Perm, SHUGO | 300ms | 500ms | 550ms | < 600ms |
| **Validaciones Multi-Nivel** | Val, LN, Just | 200ms | 300ms | 350ms | < 400ms |
| **Sincronización con Stud Book** | Sync, SBInt, SB | 1000ms | 1800ms | 2000ms | < 2000ms |
| **Creación de Solicitud** | Sol | 100ms | 180ms | 200ms | < 200ms |
| **Persistencia y Auditoría** | Audit, KIZUSHI | 100ms | 180ms | 200ms | < 200ms |
| **Emisión de Eventos** | Event, Kafka | 10ms | 18ms | 20ms | < 20ms |
| **Sellado con PQC + LTV** | Seal, KIZUSHI | 250ms | 450ms | 500ms | < 500ms |
| **Notificaciones** | Notif, NOTIFY, SB | 250ms | 450ms | 500ms | < 500ms |
| **Respuesta al Cliente** | NombreCoord, API, Web, Prop | 25ms | 45ms | 50ms | < 50ms |
| **TOTAL** | — | **~2000ms** | **~3500ms** | **~4000ms** | **< 5000ms** |

### 10.2. Optimizaciones de Performance en Secuencia

| Optimización | Mensaje Afectado | Impacto | Implementación |
|--------------|------------------|---------|----------------|
| **Cache de autenticación** | `validateMFA()` | -80% latencia | SHUGO token cache |
| **Cache de permisos** | `checkPermission()` | -80% latencia | SHUGO policies cache |
| **Cache de validaciones** | `validarFormato()`, `validarListaNegra()` | -50% latencia | Redis cache (1h TTL) |
| **Emisión asíncrona** | `publishEvents()` | No bloquea | Kafka producer async |
| **Sellado asíncrono** | `sealEvents()` | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | `notifyStakeholders()` | No bloquea | Event-driven |
| **Circuit breakers** | `verificarDisponibilidad()` | Previene cascading failures | Resilience4j |
| **Fallback a validación local** | `verificarDisponibilidad()` | No bloquea | Stud Book fallback |
| **Batch processing** | `logAuditEntry()` | -40% latencia | Múltiples entries en lote |
| **Parallel validation** | `validarFormato()`, `validarListaNegra()`, etc. | -40% latencia | Promise.all |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Mensajes Regulatorios

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| `validarFormato()` | WAHO Naming Rules | Formato de nombre | Validador específico en Val |
| `verificarDisponibilidad()` | UELN Standard | Formato de UELN | Validador específico en Sync |
| `notifyStudBook()` | SENASA Res. 211/2019 | Documentación oficial | SENASA API call en Notif |
| `logAuditEntry()` | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers en Audit |
| `sealEvents()` | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive en Seal |

### 11.2. Mensajes Éticos

| Mensaje | Principio Ético | Implementación |
|---------|-----------------|----------------|
| `cifrarJustificacion()` | Privacy | Cifrado AES-256-GCM |
| `validarListaNegra()` | Ethics | Prevención de nombres ofensivos |
| `logAuditEntry()` | Accountability | Audit trail inmutable |
| `notifyStakeholders()` | Transparency | Notificación a stakeholders |
| `validateMFA()` | Consent | Autenticación fuerte |

### 11.3. Compliance Checklist

| Requisito | Mensaje | Verificación |
|-----------|---------|--------------|
| **WAHO: Reglas de nomenclatura** | `validarFormato()` | Unit test |
| **ISO 11784/11785: Vinculación nombre-microchip** | `solicitarCambio()` | Integration test |
| **UELN Standard: Formato de UELN** | `verificarDisponibilidad()` | Unit test |
| **SENASA Res. 211/2019: Documentación oficial** | `notifyStudBook()` | Integration test |
| **Trazabilidad completa** | `logAuditEntry()` | Compliance audit |
| **GDPR Art. 5: Minimización** | `cifrarJustificacion()` | Privacy audit |
| **GDPR Art. 16: Rectificación** | `solicitarCambio()` | Legal audit |
| **Ley 14.346: Trazabilidad histórica** | `logAuditEntry()` | Legal audit |
| **RFC 3126: Long-Term Validation** | `sealEvents()` | Crypto audit |
| **RFC 3161: Timestamp** | `getTimestamp()` | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | `validateMFA()`, `checkPermission()` | External audit |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Mensaje | Origen |
|---------|--------|
| `solicitarCambioNombre()` | `03_Activity_Diagram.md` (Actividad: Solicitar cambio) |
| `validateMFA()` | `01_Requirements_Specification.md` (RF-004) |
| `checkPermission()` | `01_Requirements_Specification.md` (RF-004) |
| `validarFormato()` | `01_Requirements_Specification.md` (RF-007 a RF-009) |
| `validarListaNegra()` | `01_Requirements_Specification.md` (RF-009) |
| `validarJustificacion()` | `01_Requirements_Specification.md` (RF-014) |
| `cifrarJustificacion()` | `01_Requirements_Specification.md` (RF-014) |
| `verificarDisponibilidad()` | `01_Requirements_Specification.md` (RF-010) |
| `crearSolicitud()` | `01_Requirements_Specification.md` (RF-004) |
| `logAuditEntry()` | `01_Requirements_Specification.md` (RF-013) |
| `publishEvents()` | `01_Requirements_Specification.md` (RF-013) |
| `sealEvents()` | `01_Requirements_Specification.md` (RF-013) |
| `notifyStakeholders()` | `01_Requirements_Specification.md` (RF-017) |

### 12.2. Trazabilidad hacia Adelante

| Mensaje | Destino |
|---------|---------|
| `solicitarCambioNombre()` | `08_Final_Class_Design.md` (WebForm, API) |
| `validateMFA()` | `08_Final_Class_Design.md` (MFAValidator) |
| `checkPermission()` | `08_Final_Class_Design.md` (PermissionValidator) |
| `validarFormato()` | `08_Final_Class_Design.md` (ValidadorNombres) |
| `validarListaNegra()` | `08_Final_Class_Design.md` (GestorListaNegra) |
| `validarJustificacion()` | `08_Final_Class_Design.md` (GestorJustificaciones) |
| `cifrarJustificacion()` | `08_Final_Class_Design.md` (GestorJustificaciones) |
| `verificarDisponibilidad()` | `08_Final_Class_Design.md` (SincronizadorStudBook) |
| `crearSolicitud()` | `08_Final_Class_Design.md` (GestorSolicitudes) |
| `logAuditEntry()` | `08_Final_Class_Design.md` (AuditTrailManager) |
| `publishEvents()` | `08_Final_Class_Design.md` (EventPublisher) |
| `sealEvents()` | `08_Final_Class_Design.md` (SealingManager) |
| `notifyStakeholders()` | `08_Final_Class_Design.md` (NotificationService) |

---

## 13. ADRs del Diagrama

### 13.1. ADR-SD-09-001: Orchestrator Pattern con NombreCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de nombres tiene múltiples operaciones (validación, solicitud, sincronización, auditoría, sellado, notificación) con dependencias complejas, incluyendo integración con Stud Book.
- **Decisión**: Usar NombreCoordinator como orchestrator central que coordina todas las operaciones en secuencia.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 13.2. ADR-SD-09-002: Secciones Críticas (`critical`) para Transacciones ACID

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de solicitudes y el registro en audit trail requieren garantías fuertes de atomicidad, consistencia, aislamiento y durabilidad.
- **Decisión**: Usar fragmentos `critical` en el diagrama de secuencia para denotar secciones que no pueden ser interrumpidas y deben ejecutarse como una transacción ACID.
- **Consecuencias**:
  - ✅ Garantía de integridad de datos
  - ✅ Rollback automático en caso de fallo
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Posible bloqueo de recursos durante la transacción
  - ⚠️ Requiere manejo adecuado de timeouts
  - ⚠️ Necesita monitoreo de transacciones largas

### 13.3. ADR-SD-09-003: Fragmentos Paralelos (`par`) para Operaciones Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Operaciones como el sellado criptográfico (SHA-512, Ed25519, ML-DSA-65, Timestamp) y las notificaciones a múltiples destinos (NOTIFY, Stud Book) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar fragmentos `par` en el diagrama de secuencia para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-30% en sellado, -60% en notificaciones)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.4. ADR-SD-09-004: Fallbacks Graceful con Fragmentos `alt`

- **Estado**: ✅ Accepted
- **Contexto:** UC09 tiene 1 fallback específico: Stud Book asíncrono.
- **Decisión**: Modelar fallbacks como fragmentos `alt` en el diagrama de secuencia para mostrar claramente el flujo alternativo cuando el servicio principal no está disponible.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoring de uso de fallbacks

### 13.5. ADR-SD-09-005: Bucles (`loop`) para Reintentos con Exponential Backoff

- **Estado**: ✅ Accepted
- **Contexto:** Los reintentos de operaciones fallidas (Stud Book, KIZUSHI) requieren backoff exponencial para evitar saturar los servicios.
- **Decisión**: Usar fragmentos `loop` en el diagrama de secuencia para modelar el procesamiento iterativo de reintentos con backoff.
- **Consecuencias**:
  - ✅ Control de uso de recursos
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere CheckpointManager
  - ⚠️ Complejidad de manejo de reintentos fallidos
  - ⚠️ Necesita monitoring de reintentos

### 13.6. ADR-SD-09-006: Mensajes Asíncronos para Eventos y Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio y las notificaciones a stakeholders no deben bloquear el flujo principal de solicitud.
- **Decisión**: Usar mensajes asíncronos (flecha abierta) para `publishEvents()` y `notifyStakeholders()`.
- **Consecuencias**:
  - ✅ No bloquea el flujo principal
  - ✅ Mejor performance percibida
  - ✅ Resiliencia ante fallos de consumidores
  - ⚠️ Requiere manejo de mensajes perdidos (DLQ)
  - ⚠️ Complejidad de debugging de flujos asíncronos
  - ⚠️ Necesita monitoring de colas

### 13.7. ADR-SD-09-007: Cifrado de Justificaciones con AES-256-GCM

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen datos personales que requieren protección especial (GDPR Art. 5 y 16).
- **Decisión**: Modelar un mensaje específico `cifrarJustificacion()` en el diagrama de secuencia que ejecuta cifrado AES-256-GCM antes de persistir.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ✅ Protección de privacidad
  - ✅ Control granular del actor
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

### 13.8. ADR-SD-09-008: Validación Multi-Nivel en Secuencia

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de formato, lista negra, prefijo y justificación son independientes pero proporcionan feedback específico al usuario.
- **Decisión**: Ejecutar validaciones en secuencia (no en paralelo) para proporcionar feedback específico sobre la primera regla violada.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ✅ Cumplimiento de UX best practices
  - ⚠️ Latencia ligeramente mayor (~350ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones
  - ⚠️ Necesita documentación clara de orden

### 13.9. ADR-SD-09-009: Sincronización Asíncrona con Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** La API de Stud Book puede ser lenta o no estar disponible, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Modelar la sincronización con Stud Book como un mensaje síncrono con timeout (2000ms), seguido de un flujo alternativo asíncrono con reintentos programados.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de Stud Book
  - ✅ Trazabilidad completa de reintentos
  - ⚠️ Estado intermedio "Pendiente" que debe gestionarse
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Necesita monitoring de jobs

### 13.10. ADR-SD-09-010: Reconciliación Periódica con Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** Los datos locales pueden divergir de los datos en Stud Book, requiriendo reconciliación periódica.
- **Decisión**: Modelar un flujo de reconciliación periódico (cada 24h) como un mensaje asíncrono iniciado por CronScheduler.
- **Consecuencias**:
  - ✅ Consistencia eventual garantizada
  - ✅ Detección temprana de inconsistencias
  - ✅ Cumplimiento regulatorio
  - ⚠️ Overhead de reconciliación
  - ⚠️ Requiere scheduling periódico
  - ⚠️ Necesita monitoring de reconciliación

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-09-001** | Stud Book API cae durante verificación | 3 | 4 | 12 | Circuit breaker + fallback asíncrono + job de reintento | Integration Lead |
| **RISK-SD-09-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-SD-09-003** | Lista negra desactualizada | 3 | 3 | 9 | Proceso de actualización semestral + alertas | Legal Counsel |
| **RISK-SD-09-004** | Intento de fraude con cambio de nombre | 2 | 5 | 10 | MFA obligatorio + audit inmutable + justificación | Security Lead |
| **RISK-SD-09-005** | Race condition en solicitudes concurrentes | 3 | 3 | 9 | Optimistic locking + testing | Architect |
| **RISK-SD-09-006** | Timeout de validación Stud Book | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-SD-09-007** | Pérdida de justificación en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-SD-09-008** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-SD-09-009** | Inconsistencia entre nombre local y Stud Book | 3 | 4 | 12 | ReconciliationService periódico | Integration Lead |
| **RISK-SD-09-010** | Bypass de MFA | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-SD-09-011** | Justificación insuficiente aceptada | 2 | 3 | 6 | Validación estricta de longitud | QA Lead |
| **RISK-SD-09-012** | Alias duplicado en tenant | 3 | 3 | 9 | Database constraint UNIQUE | DBA Lead |
| **RISK-SD-09-013** | Exceso de alias activos (>5) | 3 | 2 | 6 | Validación estricta en backend | QA Lead |
| **RISK-SD-09-014** | Cambio de nombre principal no autorizado | 2 | 4 | 8 | RBAC estricto + audit trail | Security Lead |
| **RISK-SD-09-015** | Exposición de datos personales en justificación | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |

---

## 15. Evolución hacia el Final Class Design

### 15.1. Mapeo de Mensajes a Métodos de Clase

| Mensaje en Secuencia | Clase Destino | Método Destino |
|----------------------|---------------|----------------|
| `solicitarCambioNombre()` | `WebFormController` | `solicitarCambio()` |
| `POST /v1/nombres/{id}/cambiar` | `NombreAPI` | `cambiarNombre()` |
| `solicitarCambio()` | `NombreCoordinator` | `solicitarCambio()` |
| `validateMFA()` | `MFAValidator` | `validateMFA()` |
| `checkPermission()` | `PermissionValidator` | `checkPermission()` |
| `validarFormato()` | `ValidadorNombres` | `validarFormato()` |
| `validarListaNegra()` | `GestorListaNegra` | `validarListaNegra()` |
| `validarJustificacion()` | `GestorJustificaciones` | `validarJustificacion()` |
| `cifrarJustificacion()` | `GestorJustificaciones` | `cifrarJustificacion()` |
| `verificarDisponibilidad()` | `SincronizadorStudBook` | `verificarDisponibilidad()` |
| `crearSolicitud()` | `GestorSolicitudes` | `crearSolicitud()` |
| `logAuditEntry()` | `AuditTrailManager` | `logAuditEntry()` |
| `publishEvents()` | `EventPublisher` | `publishEvents()` |
| `sealEvents()` | `SealingManager` | `sealEvents()` |
| `notifyStakeholders()` | `NotificationService` | `notifyStakeholders()` |

### 15.2. Mapeo de Entidades a Clases

| Entidad en Secuencia | Clase Destino |
|----------------------|---------------|
| `Nombre` | `Nombre` (Aggregate Root) |
| `Alias` | `Alias` (Entity) |
| `HistorialNombre` | `HistorialNombre` (Entity) |
| `SolicitudCambioNombre` | `SolicitudCambioNombre` (Entity) |
| `TextoNombre` | `TextoNombre` (Value Object) |
| `Justificacion` | `Justificacion` (Value Object) |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-09) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-09) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-09) | Estados gestionados por los componentes |
| `06_Robustness_Diagram.md` (UMA-09) | Componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en justificaciones |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |

### 16.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | Mermaid, PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest, WireMock | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Diagrama de Secuencia con 1 diagrama principal, 6 diagramas alternativos, 8 diagramas de excepción, descripción detallada de mensajes, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 18. Anexos

- **Anexo A:** Diagrama de Secuencia Principal en Mermaid (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en Mermaid (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en Mermaid (source code)
- **Anexo D:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo E:** Mapeo de Mensajes a Métodos de Clase (CSV)
- **Anexo F:** Performance Timelines por Mensaje
- **Anexo G:** Regulatory Compliance Checklist (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo H:** Ethics Compliance Checklist (GDPR Art. 5 y 16)
- **Anexo I:** UML 2.5 Sequence Diagram Specification
- **Anexo J:** ICONIX Process Documentation
- **Anexo K:** WAHO Naming Rules
- **Anexo L:** ISO 11784/11785 Standard
- **Anexo M:** UELN Standard (WAHO)
- **Anexo N:** SENASA Resolución 211/2019
- **Anexo O:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo P:** GDPR Art. 5 - Principios de Tratamiento
- **Anexo Q:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo R:** RFC 3126 - Long-Term Validation
- **Anexo S:** RFC 3161 - Timestamps
- **Anexo T:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo U:** Reglas de Nomenclatura de Stud Books
- **Anexo V:** Configuración de MFA
- **Anexo W:** Procedimiento de Justificación de Cambio
- **Anexo X:** Procedimiento de Fallback Asíncrono
- **Anexo Y:** Procedimiento de Reconciliación con Stud Book
- **Anexo Z:** Procedimiento de Recuperación ante Fallos

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón de las interacciones dinámicas de la gestión de nombres y alias en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⏱️ Este documento contiene el diagrama de secuencia del UC UMA-09. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>