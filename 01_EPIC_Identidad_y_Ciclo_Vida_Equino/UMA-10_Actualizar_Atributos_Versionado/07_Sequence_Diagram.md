# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ICONIX Process, ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
> **Mermaid Version:** 11.x (`sequenceDiagram` nativo)  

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

Este **Sequence Diagram** modela las **interacciones dinámicas entre los componentes** del caso de uso **UMA-10: Actualizar Atributos con Versionado** a lo largo del tiempo, siguiendo el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (`alt`, `opt`, `loop`, `par`, `break`, `critical`) y los **timelines de performance** para cada flujo, con énfasis en las particularidades únicas de este UC:

- **Versionado temporal explícito** con `valid_from` y `valid_to`.
- **Almacenamiento Snapshot + Delta** para optimización de storage.
- **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos).
- **Firma digital obligatoria** para atributos clínicos críticos.
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI.
- **Sincronización eventual** con UMA-15 (perfil), UMA-17 (pasaporte) y SENASA.
- **Detección de anomalías y tendencias** mediante ML.
- **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation).
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20.

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los componentes BCE interactúan paso a paso.
2. **Documentar mensajes**: Especificar nombre, parámetros, tipo (sync/async) y retorno de cada mensaje.
3. **Modelar fragmentos de interacción**: `alt` (alternativas), `opt` (opcionales), `loop` (bucles), `par` (paralelo), `break` (excepción), `critical` (sección crítica ACID).
4. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos.
5. **Detectar gaps**: Identificar mensajes o componentes faltantes antes de la implementación.
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados.
7. **Servir de base**: Para el diseño final de clases y la implementación de código.
8. **Documentar performance**: Timelines estimados para cada interacción.
9. **Modelar concurrencia**: Procesamiento paralelo de validaciones, sincronizaciones y sellado criptográfico.
10. **Modelar fallbacks graceful**: UMA-15/17/SENASA asíncronos, reconciliación.
11. **Modelar integración bidireccional**: Con UMA-15, UMA-17, SENASA y HL7 FHIR.
12. **Modelar protección especial**: De datos clínicos sensibles (GDPR Art. 5, 7, 16, 20).

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** con el flujo de éxito completo.
- ✅ **6 diagramas de flujos alternativos** (actualización masiva, consulta as-of-date, restauración, fallback asíncrono, exportación FHIR, reconciliación).
- ✅ **5 diagramas de flujos de excepción** (valor fuera de rango, firma inválida, superposición temporal, KIZUSHI no disponible, ML detector falla).
- ✅ **Descripción detallada** de cada mensaje (parámetros, tipo, retorno, SLA).
- ✅ **Matriz de mensajes vs. requisitos** (RFs, RNFs, reglas).
- ✅ **Consideraciones de concurrencia** y sincronización.
- ✅ **Consideraciones de performance** con timelines detallados.
- ✅ **Consideraciones regulatorias, de compliance y éticas**.
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos del diagrama.
- ✅ **15 riesgos** específicos.
- ✅ **Evolución** hacia el Final Class Design.

### 1.4. No Alcance

- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`).
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`).
- ❌ Implementación de código (→ repositorio).
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-10) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-10) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-10) | **Complementa**: estados gestionados |
| `06_Robustness_Diagram.md` (UMA-10) | **Refina**: componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 5, 7, 16, 20) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Sintaxis Mermaid (`sequenceDiagram`) |
|----------|--------------|--------------------------------------|
| **Lifeline** | Línea punteada vertical | `participant Nombre as Alias` |
| **Activation Bar** | Rectángulo delgado en lifeline | `activate Alias` / `deactivate Alias` |
| **Synchronous Message** | Línea sólida con flecha cerrada | `A ->> B: mensaje()` |
| **Asynchronous Message** | Línea sólida con flecha abierta | `A -->> B: mensaje()` |
| **Reply Message** | Línea punteada con flecha abierta | `B -->> A: return Result` |
| **Self Message** | Línea que vuelve al mismo componente | `A ->> A: mensajeInterno()` |
| **Fragment (alt)** | Rectángulo con `alt` | `alt [condición] ... else ... end` |
| **Fragment (opt)** | Rectángulo con `opt` | `opt [condición] ... end` |
| **Fragment (loop)** | Rectángulo con `loop` | `loop [colección] ... end` |
| **Fragment (par)** | Rectángulo con `par` | `par [tarea 1] ... and [tarea 2] ... end` |
| **Fragment (break)** | Rectángulo con `break` | `break [excepción] ... end` |
| **Fragment (critical)** | Rectángulo con `critical` | `critical [sección ACID] ... option [error] ... end` |
| **Creation Message** | Línea con `<<create>>` | `create Nombre` |
| **Destruction Message** | Línea con `X` | `destroy Nombre` |
| **Rect (Highlight)** | Rectángulo de color | `rect rgb(r, g, b) ... end` |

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
| **SD10** | **Clinical-Aware** | Procesos clínicos modelados explícitamente |
| **SD11** | **Temporal-Aware** | Versionado y consultas "as of date" |
| **SD12** | **Validation-Aware** | Validaciones multi-nivel modeladas |
| **SD13** | **Async-Processing-Aware** | Procesamiento asíncrono con mensajes asíncronos |
| **SD14** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **SD15** | **Regulatory-Aware** | Cumplimiento con HL7 FHIR, UCUM, SENASA, Ley 14.346 |
| **SD16** | **Privacy-Aware** | Protección de datos clínicos (GDPR Art. 5, 7, 16, 20) |
| **SD17** | **Signature-Aware** | Firma digital para atributos críticos |
| **SD18** | **ML-Aware** | Detección de anomalías y tendencias |
| **SD19** | **Export-Aware** | Exportación en HL7 FHIR R4 |
| **SD20** | **Graceful Fallback** | Fallbacks graceful modelados con `alt` |
| **SD21** | **Bidirectional Integration** | Integración con UMA-15, UMA-17, SENASA |
| **SD22** | **Snapshot-Delta-Aware** | Optimización de storage |
| **SD23** | **History-Preservation** | Preservación de historial inmutable |
| **SD24** | **Reconciliation-Aware** | Reconciliación con sistemas externos |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Vet`, `Coord`, `Prop` |
| **Boundary** | Sustantivo + tipo de interfaz | `Web`, `API` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `Coord`, `Val`, `GestorVer` |
| **Entity** | Sustantivo de dominio | `Atributo`, `Version` |
| **System** | Nombre del sistema externo | `UMA15`, `SENASA`, `KIZ` |
| **Message** | verbo + sustantivo (camelCase) | `crearVersion()`, `validarRango()` |
| **Parameter** | nombre: Tipo | `valor: ValorAtributo`, `unidad: UnidadMedida` |
| **Return** | `return Result<Tipo>` | `return Result<Version>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (UMA-15, UMA-17, SENASA, KIZUSHI, HL7) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: HL7/UCUM/SENASA] [ETH: GDPR Art. X]
```

---

## 4. Diagrama de Secuencia Principal (Flujo de Éxito)

### 4.1. Diagrama UML Completo

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'actorBkg': '#3498db', 'actorBorder': '#2980b9', 'actorTextColor': '#fff', 'actorLineColor': '#95a5a6', 'signalColor': '#ecf0f1', 'signalTextColor': '#ecf0f1', 'noteBkgColor': '#34495e', 'noteTextColor': '#ecf0f1', 'noteBorderColor': '#95a5a6', 'activationBkgColor': '#2ecc71', 'activationBorderColor': '#27ae60'}}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant Coord as AtributoCoordinator
    participant FirmaVal as FirmaDigitalValidator
    participant Val as ValidadorAtributos
    participant GestorJust as GestorJustificaciones
    participant GestorVer as GestorVersiones
    participant GestorSnap as GestorSnapshots
    participant GestorDelta as GestorDeltas
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Seal as SealingManager
    participant Event as EventPublisher
    participant Kafka as Kafka
    participant Sync15 as SincronizadorUMA15
    participant Sync17 as SincronizadorUMA17
    participant Notif as NotificadorSENASA
    participant DetAnom as DetectorAnomalias
    participant DetML as DetectorML

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Creacion de Version ==
        Vet ->> Web: crearVersion(valor, unidad, justificacion)<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/versiones<br/>{body: CrearVersionCommand}<br/>[< 500ms]
        activate API
        API ->> Coord: crearVersion(command, actor)<br/>[< 2000ms total]
        activate Coord
    end

    rect rgb(30, 70, 50)
        Note over Coord,FirmaVal: == Autenticacion y Firma Digital ==
        Coord ->> FirmaVal: validateFirmaDigital(firma) [SLA: <200ms]
        activate FirmaVal
        FirmaVal ->> FirmaVal: validateCertificate()
        FirmaVal -->> Coord: return Result<boolean>
        deactivate FirmaVal
    end

    rect rgb(70, 50, 30)
        Note over Coord,GestorJust: == Validaciones Multi-Nivel ==
        Coord ->> Val: validarRango(valor, rango) [SLA: <100ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> Val: validarUnidad(unidad, tipoAtributo) [SLA: <50ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> Val: validarCoherenciaTemporal(periodo) [SLA: <50ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> Val: validarCoherenciaEntreAtributos(atributos) [SLA: <100ms]
        activate Val
        Val -->> Coord: return Result<boolean>
        deactivate Val

        Coord ->> GestorJust: validarJustificacion(justificacion) [SLA: <50ms]
        activate GestorJust
        GestorJust -->> Coord: return Result<boolean>
        deactivate GestorJust

        Coord ->> GestorJust: cifrarJustificacion(justificacion) [SLA: <100ms]
        activate GestorJust
        GestorJust -->> Coord: return Result<Justificacion>
        deactivate GestorJust
    end

    rect rgb(30, 70, 70)
        Note over Coord,GestorDelta: == Creacion de Version (Snapshot + Delta) ==
        Coord ->> GestorVer: crearNuevaVersion(valor, unidad, validFrom) [SLA: <300ms]
        activate GestorVer
        
        alt [Primera Version]
            GestorVer ->> GestorSnap: crearSnapshot(valor) [SLA: <100ms]
            activate GestorSnap
            GestorSnap -->> GestorVer: return Result<Snapshot>
            deactivate GestorSnap
        else [Versiones Posteriores]
            GestorVer ->> GestorDelta: crearDelta(versionAnterior, valor) [SLA: <100ms]
            activate GestorDelta
            GestorDelta -->> GestorVer: return Result<Delta>
            deactivate GestorDelta
        end
        
        GestorVer -->> Coord: return Result<Version>
        deactivate GestorVer

        Coord ->> GestorVer: cerrarVersionAnterior(validTo) [SLA: <50ms]
        activate GestorVer
        GestorVer -->> Coord: return Result<void>
        deactivate GestorVer
    end

    rect rgb(70, 30, 30)
        Note over Coord,KIZ: == Persistencia y Auditoria ==
        critical Transaccion ACID
            Coord ->> Audit: logAuditEntry(actor, "AtributoVersionado", versionId) [SLA: <500ms]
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
        Note over Coord,Kafka: == Emision de Eventos y Sellado ==
        Coord ->> Event: publishEvents(events) [SLA: <20ms async]
        activate Event
        Event ->> Kafka: publish(topic: "uma.atributo.versionado", key, value)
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

    rect rgb(50, 30, 70)
        Note over Coord,Notif: == Sincronizacion con Sistemas Externos ==
        par Sincronizacion en Paralelo
            Coord ->> Sync15: sincronizarAtributo(atributo) [SLA: <500ms]
            activate Sync15
            Sync15 -->> Coord: return Result<void>
            deactivate Sync15
        and
            Coord ->> Sync17: sincronizarAtributo(atributo) [SLA: <500ms]
            activate Sync17
            Sync17 -->> Coord: return Result<void>
            deactivate Sync17
        and
            opt [Atributo Critico]
                Coord ->> Notif: notificarCambio(atributo) [SLA: <2000ms]
                activate Notif
                Notif -->> Coord: return Result<void>
                deactivate Notif
            end
        end
    end

    rect rgb(50, 50, 70)
        Note over Coord,DetML: == Deteccion de Anomalias y Tendencias ==
        Coord ->> DetAnom: detectarAnomalia(atributo, valor) [SLA: <500ms]
        activate DetAnom
        DetAnom ->> DetML: evaluateMLModel(valor, historial)
        activate DetML
        DetML -->> DetAnom: return Result<AlertaAnomalia>
        deactivate DetML
        DetAnom -->> Coord: return Result<AlertaAnomalia>
        deactivate DetAnom

        Coord ->> DetAnom: detectarTendencia(atributo) [SLA: <500ms]
        activate DetAnom
        DetAnom ->> DetML: evaluateTrendModel(historial)
        activate DetML
        DetML -->> DetAnom: return Result<AlertaTendencia>
        deactivate DetML
        DetAnom -->> Coord: return Result<AlertaTendencia>
        deactivate DetAnom
    end

    rect rgb(20, 60, 100)
        Note over Coord,Vet: == Respuesta al Cliente ==
        Coord -->> API: return VersionResponse<br/>{HTTP 201 Created}
        deactivate Coord
        API -->> Web: return 201 + version details
        deactivate API
        Web -->> Vet: showConfirmation("Version creada")
        deactivate Web
    end

    Note over Coord: **Orchestrator Principal:**<br/>Coordina todas las operaciones<br/>de gestion de atributos
    Note over GestorJust: **Cifrado de Justificacion:**<br/>AES-256-GCM<br/>GDPR Art. 5, 7 compliant
    Note over Seal: **Sellado Criptografico:**<br/>SHA-512 + Ed25519 + ML-DSA-65<br/>RFC 3161 + RFC 3126
    Note over Sync15: **Sincronizador UMA-15/17:**<br/>Circuit breaker + fallback<br/>asincrono con reintentos
    Note over DetML: **Detector ML:**<br/>Anomalias y Tendencias<br/>con umbrales configurables
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

### 4.2. Resumen del Flujo Principal

| Fase | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|------|--------------------------|-----------------|----------------------|
| **Inicio** | Vet, Web, API, Coord | < 100ms | — |
| **Autenticación y Firma** | FirmaVal, KIZUSHI | < 200ms | Validación de certificado |
| **Validaciones Multi-Nivel** | Val, GestorJust | < 450ms | Validación de coherencia entre atributos |
| **Creación de Versión** | GestorVer, GestorSnap, GestorDelta | < 400ms | Creación de Snapshot/Delta |
| **Persistencia y Auditoría** | Audit, KIZUSHI | < 500ms | Sellado PQC + LTV |
| **Emisión de Eventos** | Event, Kafka, Seal, KIZUSHI | < 700ms | ML-DSA-65 signing |
| **Sincronización Externa** | Sync15, Sync17, Notif | < 2000ms | Network I/O externo |
| **Detección ML** | DetAnom, DetML | < 1000ms | Modelo ML complejo |
| **Respuesta al Cliente** | Coord, API, Web, Vet | < 50ms | — |
| **TOTAL** | — | **~2000ms (p50)** | **~3000ms (p95)** |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Flujo Alternativo 1: Actualización Masiva de Atributos

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Coord as Coordinador
    participant Web as WebForm
    participant API as API_Endpoint
    participant AtribCoord as AtributoCoordinator
    participant Val as ValidadorAtributos
    participant GestorVer as GestorVersiones
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Coord,API: == Inicio de Actualizacion Masiva ==
        Coord ->> Web: seleccionarEquino("Actualizacion Masiva")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/atributos/{equinoId}/masiva<br/>{body: ActualizacionMasivaCommand}<br/>[< 500ms]
        activate API
        API ->> AtribCoord: actualizarMasivo(command, actor)
        activate AtribCoord
    end

    rect rgb(70, 50, 30)
        Note over AtribCoord,Val: == Validaciones en Lote ==
        loop Para cada atributo en el lote
            AtribCoord ->> Val: validarRango(valor, rango) [SLA: <100ms]
            activate Val
            Val -->> AtribCoord: return Result<boolean>
            deactivate Val
        end
    end

    rect rgb(30, 70, 70)
        Note over AtribCoord,GestorVer: == Transaccion Atomica ==
        critical Transaccion ACID
            AtribCoord ->> GestorVer: crearVersiones(lote) [SLA: <1000ms]
            activate GestorVer
            GestorVer -->> AtribCoord: return Result<Version[]>
            deactivate GestorVer
        option [Fallo en algun atributo]
            AtribCoord ->> AtribCoord: rollbackTransaccion()
            Note right of AtribCoord: RF-UMA-10-008:<br/>Rollback atomico si<br/>algun atributo falla
        end
    end

    rect rgb(70, 30, 30)
        Note over AtribCoord,KIZ: == Auditoria ==
        AtribCoord ->> Audit: logAuditEntry(actor, "ActualizacionMasiva", loteId) [SLA: <500ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> AtribCoord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over AtribCoord,Coord: == Respuesta ==
        AtribCoord -->> API: return ActualizacionMasivaResponse<br/>{HTTP 201 Created}
        deactivate AtribCoord
        API -->> Web: return 201 + detalles
        deactivate API
        Web -->> Coord: showConfirmation("Actualizacion masiva exitosa")
        deactivate Web
    end

    Note over GestorVer: **RF-UMA-10-008:**<br/>Actualizacion masiva en<br/>transaccion atomica
```

**Duración total estimada:** ~3000ms (p50), ~5000ms (p95)

### 5.2. Flujo Alternativo 2: Consulta "As Of Date"

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant AtribCoord as AtributoCoordinator
    participant GestorVer as GestorVersiones
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Consulta Temporal ==
        Vet ->> Web: seleccionarEquino("Consultar As-Of-Date")<br/>[< 100ms]
        activate Web
        Web ->> API: GET /v1/atributos/{id}/versiones?fecha={fecha}<br/>[< 300ms]
        activate API
        API ->> AtribCoord: consultarAsOfDate(atributoId, fecha, actor)
        activate AtribCoord
    end

    rect rgb(30, 70, 70)
        Note over AtribCoord,GestorVer: == Busqueda Temporal ==
        AtribCoord ->> GestorVer: buscarVersionEnFecha(atributoId, fecha) [SLA: <200ms]
        activate GestorVer
        GestorVer ->> GestorVer: query("SELECT * FROM versiones WHERE atributo_id = $1 AND valid_from <= $2 AND (valid_to IS NULL OR valid_to > $2)")
        GestorVer -->> AtribCoord: return Result<Version>
        deactivate GestorVer
    end

    rect rgb(70, 30, 30)
        Note over AtribCoord,KIZ: == Verificacion de Integridad ==
        AtribCoord ->> KIZ: verificarFirma(version.auditEntry) [SLA: <50ms]
        activate KIZ
        KIZ -->> AtribCoord: return {valida: true, ltv_ref: "..."}
        deactivate KIZ
    end

    rect rgb(20, 60, 100)
        Note over AtribCoord,Vet: == Respuesta ==
        AtribCoord -->> API: return VersionResponse<br/>{HTTP 200 OK}
        deactivate AtribCoord
        API -->> Web: return 200 + version details
        deactivate API
        Web -->> Vet: mostrarVersionEnFecha()
        deactivate Web
    end

    Note over GestorVer: **RF-UMA-10-004:**<br/>Consulta temporal<br/>"as of date"
    Note over KIZ: **RFC 3126 + RFC 3161:**<br/>Long-Term Validation<br/>con validez 20+ anos
```

**Duración total estimada:** ~300ms (p50), ~500ms (p95)

### 5.3. Flujo Alternativo 3: Restauración de Versión Anterior

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant AtribCoord as AtributoCoordinator
    participant FirmaVal as FirmaDigitalValidator
    participant GestorJust as GestorJustificaciones
    participant GestorVer as GestorVersiones
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Restauracion ==
        Vet ->> Web: seleccionarVersion("Restaurar")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/versiones/{versionId}/restaurar<br/>{body: RestaurarVersionCommand}<br/>[< 500ms]
        activate API
        API ->> AtribCoord: restaurarVersion(command, actor)
        activate AtribCoord
    end

    rect rgb(30, 70, 50)
        Note over AtribCoord,FirmaVal: == Validacion de Firma Digital ==
        AtribCoord ->> FirmaVal: validateFirmaDigital(firma) [SLA: <200ms]
        activate FirmaVal
        FirmaVal -->> AtribCoord: return Result<boolean>
        deactivate FirmaVal
    end

    rect rgb(70, 50, 30)
        Note over AtribCoord,GestorJust: == Validacion de Justificacion ==
        AtribCoord ->> GestorJust: validarJustificacion(justificacion) [SLA: <50ms]
        activate GestorJust
        GestorJust -->> AtribCoord: return Result<boolean>
        deactivate GestorJust

        AtribCoord ->> GestorJust: cifrarJustificacion(justificacion) [SLA: <100ms]
        activate GestorJust
        GestorJust -->> AtribCoord: return Result<Justificacion>
        deactivate GestorJust
    end

    rect rgb(30, 70, 70)
        Note over AtribCoord,GestorVer: == Restauracion de Version ==
        AtribCoord ->> GestorVer: restaurarVersion(atributo, versionId, actor, firma, justificacion) [SLA: <500ms]
        activate GestorVer
        GestorVer ->> GestorVer: obtenerVersionHistorica(versionId)
        GestorVer ->> GestorVer: crearNuevaVersionConDatosHistoricos()
        GestorVer ->> GestorVer: cerrarVersionActual()
        GestorVer -->> AtribCoord: return Result<Version>
        deactivate GestorVer
    end

    rect rgb(70, 30, 30)
        Note over AtribCoord,KIZ: == Auditoria ==
        AtribCoord ->> Audit: logAuditEntry(actor, "VersionRestaurada", versionId) [SLA: <500ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> AtribCoord: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over AtribCoord,Vet: == Respuesta ==
        AtribCoord -->> API: return VersionResponse<br/>{HTTP 201 Created}
        deactivate AtribCoord
        API -->> Web: return 201 + version details
        deactivate API
        Web -->> Vet: showConfirmation("Version restaurada")
        deactivate Web
    end

    Note over GestorVer: **RF-UMA-10-006:**<br/>**BR-UMA-10-013:**<br/>Restauracion crea nueva version<br/>con datos historicos, no modifica<br/>la existente
```

**Duración total estimada:** ~1500ms (p50), ~2000ms (p95)

### 5.4. Flujo Alternativo 4: Fallback Asíncrono cuando UMA-15/17 no están Disponibles

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant AtribCoord as AtributoCoordinator
    participant Sync15 as SincronizadorUMA15
    participant UMA15 as UMA-15_API
    participant Fallback as FallbackManager
    participant Job as JobScheduler

    rect rgb(50, 30, 70)
        Note over AtribCoord,UMA15: == Intento de Sincronizacion ==
        AtribCoord ->> Sync15: sincronizarAtributo(atributo) [SLA: <500ms]
        activate Sync15
        Sync15 ->> UMA15: POST /v1/uma15/perfiles/{equino_id}/atributos<br/>[timeout: 500ms]
        activate UMA15

        UMA15 -->> Sync15: return Error {TIMEOUT OR CONNECTION_REFUSED}
        deactivate UMA15

        Sync15 ->> Sync15: activateCircuitBreaker()
        Note right of Sync15: RNF-UMA-10-001:<br/>Circuit breaker se abre<br/>tras 5 fallos consecutivos

        Sync15 -->> AtribCoord: return Error
        deactivate Sync15
    end

    rect rgb(70, 30, 30)
        Note over Sync15,Fallback: == Activacion de Fallback ==
        AtribCoord ->> Fallback: handleUMA15Fallback(atributo) [SLA: <100ms]
        activate Fallback

        Fallback ->> Fallback: storeInQueueLocal(atributo)
        Fallback ->> Job: scheduleRetryJob("sincronizar-uma15", atributoId, delay: 60000) [SLA: <100ms]
        activate Job
        Job -->> Fallback: return Result<void>
        deactivate Job

        Fallback -->> AtribCoord: return Result<void> {atributo en queue local}
        deactivate Fallback
    end

    rect rgb(30, 70, 70)
        Note over Job,UMA15: == Reintentos Asincronos ==
        loop Exponential Backoff (1min, 5min, 15min, 1h, 6h)
            Job ->> Sync15: reintentarSincronizacion(atributoId)
            activate Sync15
            Sync15 ->> UMA15: POST /v1/uma15/perfiles/{equino_id}/atributos
            activate UMA15

            alt [UMA-15 disponible]
                UMA15 -->> Sync15: return {status: "ok"}
                deactivate UMA15
                Sync15 -->> Job: return Result<void>
                deactivate Sync15
            else [UMA-15 no disponible]
                UMA15 -->> Sync15: return Error
                deactivate UMA15
                Sync15 -->> Job: return Error
                deactivate Sync15
                Note right of Job: Programar siguiente reintento<br/>con backoff exponencial
            end
        end
    end

    Note over Fallback: **RF-UMA-10-026:**<br/>**BR-UMA-10-015:**<br/>Fallback de Sincronizacion<br/>Buffer local + reintento<br/>con backoff exponencial
```

**Duración total estimada:** ~700ms (p50), ~1000ms (p95)

### 5.5. Flujo Alternativo 5: Exportación de Historial en HL7 FHIR

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant AtribCoord as AtributoCoordinator
    participant Export as ExportadorHistorial
    participant FHIR as FHIRConverter
    participant GestorVer as GestorVersiones
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Exportacion ==
        Vet ->> Web: seleccionarFormato("HL7 FHIR")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/export<br/>{body: ExportCommand}<br/>[< 1000ms]
        activate API
        API ->> AtribCoord: exportarHistorial(command, actor)
        activate AtribCoord
    end

    rect rgb(30, 70, 70)
        Note over AtribCoord,GestorVer: == Recuperacion de Historial ==
        AtribCoord ->> GestorVer: consultarHistorial(atributoId) [SLA: <300ms]
        activate GestorVer
        GestorVer -->> AtribCoord: return Result<Version[]>
        deactivate GestorVer
    end

    rect rgb(70, 30, 30)
        Note over AtribCoord,KIZ: == Verificacion de Integridad ==
        loop Para cada version del historial
            AtribCoord ->> KIZ: verificarFirma(entry) [SLA: <50ms]
            activate KIZ
            KIZ -->> AtribCoord: return {valida: true, ltv_ref: "..."}
            deactivate KIZ
        end
    end

    rect rgb(50, 50, 70)
        Note over AtribCoord,FHIR: == Conversion a HL7 FHIR ==
        AtribCoord ->> Export: exportarFHIR(historial, rangoFechas) [SLA: <1000ms]
        activate Export
        Export ->> FHIR: convertirAFHIR(versions) [SLA: <500ms]
        activate FHIR
        FHIR ->> FHIR: generateObservationResources()
        FHIR ->> FHIR: createFHIRBundle()
        FHIR -->> Export: return Result<FHIRBundle>
        deactivate FHIR
        Export -->> AtribCoord: return Result<ExportFile>
        deactivate Export
    end

    rect rgb(20, 60, 100)
        Note over AtribCoord,Vet: == Respuesta ==
        AtribCoord -->> API: return ExportFileResponse<br/>{HTTP 200 OK}
        deactivate AtribCoord
        API -->> Web: return 200 + file download URL
        deactivate API
        Web -->> Vet: downloadFile("historial_fhir.json")
        deactivate Web
    end

    Note over Export: **RF-UMA-10-025:**<br/>**BR-UMA-10-014:**<br/>Exportacion en formato<br/>HL7 FHIR R4 Observation
    Note over FHIR: **HL7 FHIR R4:**<br/>Bundle con recursos<br/>Observation para cada version
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

### 5.6. Flujo Alternativo 6: Reconciliación Periódica con Sistemas Externos

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Cron as CronScheduler
    participant Reconciliation as ReconciliationService
    participant AtribRepo as AtributoRepository
    participant Sync15 as SincronizadorUMA15
    participant Sync17 as SincronizadorUMA17
    participant UMA15 as UMA-15_API
    participant UMA17 as UMA-17_API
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
        Note over Reconciliation,AtribRepo: == Deteccion de Inconsistencias ==
        Reconciliation ->> AtribRepo: obtenerAtributosPendientes() [SLA: <500ms]
        activate AtribRepo
        AtribRepo -->> Reconciliation: return AtributoVersionado[] {estado: Pendiente}
        deactivate AtribRepo

        Reconciliation ->> Reconciliation: detectarInconsistencias() [SLA: <1000ms]
        Note right of Reconciliation: Comparar atributos locales<br/>con UMA-15/17
    end

    rect rgb(50, 30, 70)
        Note over Reconciliation,UMA17: == Verificacion con Sistemas Externos ==
        loop Para cada inconsistencia detectada
            Reconciliation ->> Sync15: verificarEstado(atributo) [SLA: <500ms]
            activate Sync15
            Sync15 ->> UMA15: GET /v1/uma15/perfiles/{equino_id}/atributos/{atributo_id}
            activate UMA15
            UMA15 -->> Sync15: return {estado: "Sincronizado" | "NoEncontrado"}
            deactivate UMA15
            Sync15 -->> Reconciliation: return Result<EstadoSincronizacion>
            deactivate Sync15

            Reconciliation ->> Sync17: verificarEstado(atributo) [SLA: <500ms]
            activate Sync17
            Sync17 ->> UMA17: GET /v1/uma17/pasaportes/{equino_id}/atributos/{atributo_id}
            activate UMA17
            UMA17 -->> Sync17: return {estado: "Sincronizado" | "NoEncontrado"}
            deactivate UMA17
            Sync17 -->> Reconciliation: return Result<EstadoSincronizacion>
            deactivate Sync17

            alt [Estado: Sincronizado]
                Reconciliation ->> AtribRepo: actualizarEstado(atributoId, "Sincronizado")
                activate AtribRepo
                AtribRepo -->> Reconciliation: return Result<void>
                deactivate AtribRepo
            else [Estado: NoEncontrado]
                Reconciliation ->> AtribRepo: marcarParaRevisionManual(atributoId)
                activate AtribRepo
                AtribRepo -->> Reconciliation: return Result<void>
                deactivate AtribRepo
            end
        end
    end

    rect rgb(70, 30, 30)
        Note over Reconciliation,KIZ: == Auditoria ==
        Reconciliation ->> Audit: logAuditEntry("ReconciliacionCompletada", reporte) [SLA: <500ms]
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

    Note over Reconciliation: **RF-UMA-10-026:**<br/>Reconciliacion periodica<br/>cada 24 horas
    Note over Sync15: **BR-UMA-10-015:**<br/>Verificacion con fuente<br/>de verdad externa
```

**Duración total estimada:** ~5000ms (p50), ~10000ms (p95)

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Valor Fuera de Rango

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant AtribCoord as AtributoCoordinator
    participant Val as ValidadorAtributos

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Creacion ==
        Vet ->> Web: ingresarValorFueraDeRango(1500)<br/>[Rango valido: 200-1200 kg]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/versiones
        activate API
        API ->> AtribCoord: crearVersion(command, actor)
        activate AtribCoord
    end

    rect rgb(70, 50, 30)
        Note over AtribCoord,Val: == Validacion Fallida ==
        AtribCoord ->> Val: validarRango(valor, rango) [SLA: <100ms]
        activate Val
        Val ->> Val: validarRangoPorEspecieRazaEdad()
        Val -->> AtribCoord: return Result.fail(VALOR_FUERA_RANGO)
        deactivate Val
    end

    rect rgb(70, 30, 30)
        Note over AtribCoord,Vet: == Manejo de Error ==
        AtribCoord ->> AtribCoord: handleError(error)
        Note right of AtribCoord: Registrar error en AuditTrail

        AtribCoord -->> API: return Error(400, "VALOR_FUERA_RANGO", rango_permitido)
        deactivate AtribCoord
        API -->> Web: return 400 + error details
        deactivate API
        Web -->> Vet: showError("El valor debe estar entre 200 y 1200 kg")
        deactivate Web
    end

    Note over Val: **RF-UMA-10-009:**<br/>**BR-UMA-10-004:**<br/>Rango valido por<br/>especie/raza/edad
```

### 6.2. Excepción 2: Firma Digital Inválida

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant AtribCoord as AtributoCoordinator
    participant FirmaVal as FirmaDigitalValidator
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Creacion ==
        Vet ->> Web: firmarDigitalmente(certificado_expirado)
        activate Web
        Web ->> API: POST /v1/atributos/{id}/versiones
        activate API
        API ->> AtribCoord: crearVersion(command, actor)
        activate AtribCoord
    end

    rect rgb(70, 50, 30)
        Note over AtribCoord,FirmaVal: == Validacion de Firma ==
        AtribCoord ->> FirmaVal: validateFirmaDigital(firma) [SLA: <200ms]
        activate FirmaVal
        FirmaVal ->> KIZ: validateCertificate(certificado)
        activate KIZ
        KIZ -->> FirmaVal: return {valida: false, motivo: "Certificado expirado"}
        deactivate KIZ
        FirmaVal -->> AtribCoord: return Result.fail(FIRMA_INVALIDA)
        deactivate FirmaVal
    end

    rect rgb(70, 30, 30)
        Note over AtribCoord,Vet: == Manejo de Error ==
        AtribCoord ->> AtribCoord: handleError(error)
        Note right of AtribCoord: Loguear intento en AuditTrail

        AtribCoord -->> API: return Error(401, "FIRMA_INVALIDA", motivo)
        deactivate AtribCoord
        API -->> Web: return 401 + error details
        deactivate API
        Web -->> Vet: showError("La firma digital no es válida. Certificado expirado.")
        deactivate Web
    end

    Note over FirmaVal: **RF-UMA-10-014:**<br/>**BR-UMA-10-006:**<br/>Firma digital valida<br/>para atributos criticos
```

### 6.3. Excepción 3: Superposición Temporal

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebForm
    participant API as API_Endpoint
    participant AtribCoord as AtributoCoordinator
    participant Val as ValidadorAtributos

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Creacion ==
        Vet ->> Web: ingresarPeriodoVigencia(valid_from: 2026-01-01, valid_to: 2026-06-01)<br/>[Existe version: 2026-03-01 a 2026-09-01]
        activate Web
        Web ->> API: POST /v1/atributos/{id}/versiones
        activate API
        API ->> AtribCoord: crearVersion(command, actor)
        activate AtribCoord
    end

    rect rgb(70, 50, 30)
        Note over AtribCoord,Val: == Validacion Temporal ==
        AtribCoord ->> Val: validarCoherenciaTemporal(periodo) [SLA: <50ms]
        activate Val
        Val ->> Val: verificarSuperposicion(periodo, versiones_existentes)
        Val -->> AtribCoord: return Result.fail(SUPERPOSICION_TEMPORAL)
        deactivate Val
    end

    rect rgb(70, 30, 30)
        Note over AtribCoord,Vet: == Manejo de Error ==
        AtribCoord ->> AtribCoord: handleError(error)
        Note right of AtribCoord: Registrar error en AuditTrail

        AtribCoord -->> API: return Error(400, "SUPERPOSICION_TEMPORAL", versiones_superpuestas)
        deactivate AtribCoord
        API -->> Web: return 400 + error details
        deactivate API
        Web -->> Vet: showError("El período de vigencia se superpone con una versión existente.")
        deactivate Web
    end

    Note over Val: **RF-UMA-10-012:**<br/>**BR-UMA-10-003:**<br/>No superposicion<br/>temporal
```

### 6.4. Excepción 4: KIZUSHI no Disponible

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
                deactivate KIZ
            else [KIZUSHI no disponible]
                KIZ -->> Seal: return Error
                deactivate KIZ
            end
        end
    end

    rect rgb(70, 30, 30)
        Note over Seal,Seal: == Manejo de Fallo Persistente ==
        alt [Todos los reintentos fallan]
            Seal ->> Seal: sendToDLQ(event)
            Seal ->> Seal: alertSRE()
            Note right of Seal: RF-UMA-10-015
        else [Algun reintento exitoso]
            Note right of Seal: Continuar con flujo normal
        end
    end

    Note over Seal: **RF-UMA-10-015:**<br/>Buffer + retry + DLQ<br/>cuando KIZUSHI no disponible
```

### 6.5. Excepción 5: ML Detector Falla o Genera Falso Positivo

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant DetAnom as DetectorAnomalias
    participant DetML as DetectorML
    participant Vet as Veterinario

    rect rgb(50, 50, 70)
        Note over DetAnom,DetML: == Deteccion de Anomalia ==
        DetAnom ->> DetML: evaluateMLModel(valor, historial) [SLA: <500ms]
        activate DetML

        alt [Modelo ML falla]
            DetML -->> DetAnom: return Error {MODEL_FAILURE}
            deactivate DetML
            DetAnom ->> DetAnom: logError(error)
            Note right of DetAnom: Continuar sin alerta<br/>pero loguear error
        else [Falso positivo detectado]
            DetML -->> DetAnom: return Result<AlertaAnomalia> {severidad: Alta}
            deactivate DetML
            DetAnom ->> DetAnom: generarAlerta(alerta)
        end
    end

    rect rgb(70, 30, 30)
        Note over DetAnom,Vet: == Revision Veterinaria ==
        DetAnom ->> Vet: notifyAlerta(alerta)
        activate Vet
        Vet ->> Vet: revisarAlerta()

        alt [Confirmar anomalia]
            Vet ->> DetAnom: confirmarAnomalia(alertaId)
            DetAnom ->> DetAnom: actualizarEstado(alertaId, "Confirmada")
        else [Descartar falso positivo]
            Vet ->> DetAnom: descartarAnomalia(alertaId, justificacion)
            DetAnom ->> DetAnom: actualizarEstado(alertaId, "Descartada")
            DetAnom ->> DetML: feedbackFalsoPositivo(valor, historial)
            Note right of DetML: Ajustar modelo ML<br/>para reducir falsos positivos
        end
        deactivate Vet
    end

    Note over DetML: **RF-UMA-10-019:**<br/>**BR-UMA-10-011:**<br/>Deteccion de anomalias<br/>con ML adaptativo
```

---

## 7. Descripción Detallada de Mensajes

### 7.1. Tabla de Mensajes Principales

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 1 | Vet | Web | `crearVersion()` | Sync | valor, unidad, justificacion | void | < 100ms | RF-001 a RF-008 |
| 2 | Web | API | `POST /v1/atributos/{id}/versiones` | Sync | body: CrearVersionCommand | HTTP 201/400 | < 500ms | RF-001 a RF-026 |
| 3 | API | AtribCoord | `crearVersion()` | Sync | command, actor | Result<VersionResponse> | < 2000ms | RF-001 a RF-026 |
| 4 | AtribCoord | FirmaVal | `validateFirmaDigital()` | Sync | firma: FirmaDigital | Result<boolean> | < 200ms | RF-014 |
| 5 | AtribCoord | Val | `validarRango()` | Sync | valor: ValorAtributo, rango: RangoValido | Result<boolean> | < 100ms | RF-009 |
| 6 | AtribCoord | Val | `validarUnidad()` | Sync | unidad: UnidadMedida, tipo: TipoAtributoEnum | Result<boolean> | < 50ms | RF-010 |
| 7 | AtribCoord | Val | `validarCoherenciaTemporal()` | Sync | periodo: PeriodoVigencia | Result<boolean> | < 50ms | RF-012 |
| 8 | AtribCoord | Val | `validarCoherenciaEntreAtributos()` | Sync | atributos: AtributoVersionado[] | Result<boolean> | < 100ms | RF-013 |
| 9 | AtribCoord | GestorJust | `validarJustificacion()` | Sync | justificacion: string | Result<boolean> | < 50ms | RF-016 |
| 10 | AtribCoord | GestorJust | `cifrarJustificacion()` | Sync | justificacion: string | Result<Justificacion> | < 100ms | RF-016 |
| 11 | AtribCoord | GestorVer | `crearNuevaVersion()` | Sync | valor, unidad, validFrom | Result<Version> | < 300ms | RF-001 |
| 12 | GestorVer | GestorSnap | `crearSnapshot()` | Sync | valor: ValorAtributo | Result<Snapshot> | < 100ms | RF-018 |
| 13 | GestorVer | GestorDelta | `crearDelta()` | Sync | versionAnterior, valor | Result<Delta> | < 100ms | RF-018 |
| 14 | AtribCoord | GestorVer | `cerrarVersionAnterior()` | Sync | validTo: DateTime | Result<void> | < 50ms | RF-001 |
| 15 | AtribCoord | Audit | `logAuditEntry()` | Sync | actor, accion, recurso | Result<void> | < 500ms | RF-015 |
| 16 | AtribCoord | Event | `publishEvents()` | Async | events: DomainEvent[] | Result<void> | < 20ms | RF-015 |
| 17 | AtribCoord | Seal | `sealEvents()` | Sync | events: DomainEvent[] | Result<LTVArchive> | < 500ms | RF-015 |
| 18 | AtribCoord | Sync15 | `sincronizarAtributo()` | Sync | atributo: AtributoVersionado | Result<void> | < 500ms | RF-023 |
| 19 | AtribCoord | Sync17 | `sincronizarAtributo()` | Sync | atributo: AtributoVersionado | Result<void> | < 500ms | RF-024 |
| 20 | AtribCoord | Notif | `notificarCambio()` | Sync | atributo: AtributoVersionado | Result<void> | < 2000ms | RF-021 |
| 21 | AtribCoord | DetAnom | `detectarAnomalia()` | Sync | atributo, valor | Result<AlertaAnomalia> | < 500ms | RF-019 |
| 22 | AtribCoord | DetAnom | `detectarTendencia()` | Sync | atributo | Result<AlertaTendencia> | < 500ms | RF-020 |

### 7.2. Mensajes de Sistemas Externos

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 23 | FirmaVal | KIZUSHI | `validateCertificate()` | Sync | certificado: string | {valida: boolean} | < 100ms | RF-014 |
| 24 | Audit | KIZUSHI | `logAudit()` | Sync | entry: AuditEntry | confirmation | < 500ms | RF-015 |
| 25 | Event | Kafka | `publish()` | Async | topic, key, value | ack | < 20ms | RF-015 |
| 26 | Seal | KIZUSHI | `getTimestamp()` | Sync | hash: string | Timestamp | < 50ms | RF-015 |
| 27 | Seal | KIZUSHI | `storeInWORM()` | Sync | archive: LTVArchive | ltv_archive_ref | < 200ms | RF-015 |
| 28 | Sync15 | UMA-15 | `POST /v1/uma15/perfiles/{equino_id}/atributos` | Sync | atributo | {status: "ok"} | < 500ms | RF-023 |
| 29 | Sync17 | UMA-17 | `POST /v1/uma17/pasaportes/{equino_id}/atributos` | Sync | atributo | {status: "ok"} | < 500ms | RF-024 |
| 30 | Notif | SENASA | `POST /v1/senasa/notificaciones/atributos` | Sync | cambio | {confirmation: "..."} | < 2000ms | RF-021 |
| 31 | DetAnom | DetML | `evaluateMLModel()` | Sync | valor, historial | Result<AlertaAnomalia> | < 500ms | RF-019 |
| 32 | DetAnom | DetML | `evaluateTrendModel()` | Sync | historial | Result<AlertaTendencia> | < 500ms | RF-020 |

---

## 8. Matriz de Mensajes vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| `crearVersion()` | RF-001 a RF-008, RF-014, RF-016, RF-018 | 46.2% |
| `validarRango()` | RF-009 | 3.8% |
| `validarUnidad()` | RF-010, RF-011 | 7.7% |
| `validarCoherenciaTemporal()` | RF-012 | 3.8% |
| `validarCoherenciaEntreAtributos()` | RF-013 | 3.8% |
| `logAuditEntry()` | RF-015, RF-017 | 7.7% |
| `sealEvents()` | RF-015 | 3.8% |
| `sincronizarAtributo()` | RF-023, RF-024 | 7.7% |
| `notificarCambio()` | RF-021 | 3.8% |
| `detectarAnomalia()` | RF-019 | 3.8% |
| `detectarTendencia()` | RF-020 | 3.8% |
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

### 9.1. Fragmentos de Concurrencia (`par`)

| Fragmento | Descripción | Componentes Involucrados | Sincronización |
|-----------|-------------|--------------------------|----------------|
| **F-001** | Sellado criptográfico en paralelo | Seal (SHA-512, Ed25519, ML-DSA-65, Timestamp) | Join implícito antes de `createLTVArchive()` |
| **F-002** | Sincronización en paralelo | Sync15, Sync17, Notif | Join implícito al final del bloque `par` |

### 9.2. Secciones Críticas (`critical`)

| Sección | Descripción | Componentes Involucrados | Garantía |
|---------|-------------|--------------------------|----------|
| **C-001** | Transacción ACID de persistencia + auditoría | Audit, KIZUSHI | Atomicidad, Consistencia, Aislamiento, Durabilidad |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación en Secuencia |
|-----------|-------------------------|
| **Doble creación de versión** | Optimistic locking con `version` field en `AtributoVersionado` |
| **Cierre de versión concurrente** | Distributed lock en Redis por `atributo_id` |
| **Restauración concurrente** | Distributed lock en Redis por `atributo_id` |
| **Sincronización concurrente con UMA-15/17** | Idempotency keys en requests |
| **Múltiples firmas digitales** | Rate limiting + account lockout |

---

## 10. Consideraciones de Performance (Timelines)

### 10.1. Timelines por Fase

| Fase | Componentes | p50 | p95 | p99 | SLA |
|------|-------------|-----|-----|-----|-----|
| **Inicio** | Vet, Web, API, AtribCoord | 50ms | 100ms | 150ms | < 200ms |
| **Autenticación y Firma** | FirmaVal, KIZUSHI | 100ms | 180ms | 200ms | < 200ms |
| **Validaciones Multi-Nivel** | Val, GestorJust | 250ms | 400ms | 450ms | < 500ms |
| **Creación de Versión** | GestorVer, GestorSnap, GestorDelta | 200ms | 350ms | 400ms | < 500ms |
| **Persistencia y Auditoría** | Audit, KIZUSHI | 250ms | 450ms | 500ms | < 500ms |
| **Emisión de Eventos** | Event, Kafka | 10ms | 18ms | 20ms | < 20ms |
| **Sellado con PQC + LTV** | Seal, KIZUSHI | 250ms | 450ms | 500ms | < 500ms |
| **Sincronización Externa** | Sync15, Sync17, Notif | 500ms | 1800ms | 2000ms | < 2000ms |
| **Detección ML** | DetAnom, DetML | 400ms | 900ms | 1000ms | < 1000ms |
| **Respuesta al Cliente** | AtribCoord, API, Web, Vet | 25ms | 45ms | 50ms | < 50ms |
| **TOTAL** | — | **~2000ms** | **~3000ms** | **~4000ms** | **< 5000ms** |

### 10.2. Optimizaciones de Performance en Secuencia

| Optimización | Mensaje Afectado | Impacto | Implementación |
|--------------|------------------|---------|----------------|
| **Cache de rangos** | `validarRango()` | -50% latencia | Redis cache (24h TTL) |
| **Cache de unidades** | `validarUnidad()` | -40% latencia | Redis cache (24h TTL) |
| **Validaciones en paralelo** | `validarRango()`, `validarUnidad()`, etc. | -30% latencia | Promise.all |
| **Snapshot/Delta optimization** | `crearSnapshot()`, `crearDelta()` | -70% storage | Solo primera versión snapshot |
| **Audit asíncrono** | `logAuditEntry()` | No bloquea | Background job |
| **Sellado asíncrono** | `sealEvents()` | No bloquea | Buffer + retry |
| **Sincronización asíncrona** | `sincronizarAtributo()`, `notificarCambio()` | No bloquea | Event-driven |
| **Detección ML asíncrona** | `detectarAnomalia()`, `detectarTendencia()` | No bloquea | Background job |
| **Circuit breakers** | `sincronizarAtributo()`, `notificarCambio()` | Previene cascading failures | Resilience4j |
| **Fallback a buffer local** | `sincronizarAtributo()`, `notificarCambio()` | No bloquea | FallbackManager |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Mensajes Regulatorios

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| `validarRango()` | UCUM | Unidades de medida estándar | Validador específico en Val |
| `validarUnidad()` | UCUM | Unidades compatibles | Validador específico en Val |
| `notificarCambio()` | SENASA Res. 211/2019 | Notificación de atributos críticos | SENASA API call en Notif |
| `logAuditEntry()` | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers en Audit |
| `sealEvents()` | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive en Seal |
| `convertirAFHIR()` | HL7 FHIR R4 | Intercambio de datos clínicos | FHIRConverter en Export |

### 11.2. Mensajes Éticos

| Mensaje | Principio Ético | Implementación |
|---------|-----------------|----------------|
| `cifrarJustificacion()` | Privacy | Cifrado AES-256-GCM |
| `validateFirmaDigital()` | Consent | Firma digital obligatoria |
| `logAuditEntry()` | Accountability | Audit trail inmutable |
| `notificarCambio()` | Transparency | Notificación a SENASA |
| `exportarFHIR()` | Portability | Exportación en HL7 FHIR |

### 11.3. Compliance Checklist

| Requisito | Mensaje | Verificación |
|-----------|---------|--------------|
| **HL7 FHIR R4: Intercambio clínico** | `convertirAFHIR()` | Unit test |
| **UCUM: Unidades estándar** | `validarUnidad()` | Unit test |
| **Escala de Henneke: Condición corporal** | `validarRango()` | Unit test |
| **SENASA Res. 211/2019: Notificación** | `notificarCambio()` | Integration test |
| **Trazabilidad completa** | `logAuditEntry()` | Compliance audit |
| **GDPR Art. 5: Minimización** | `cifrarJustificacion()` | Privacy audit |
| **GDPR Art. 7: Consentimiento** | `validateFirmaDigital()` | Legal audit |
| **GDPR Art. 16: Rectificación** | `restaurarVersion()` | Legal audit |
| **GDPR Art. 20: Portabilidad** | `exportarFHIR()` | Legal audit |
| **Ley 14.346: Trazabilidad histórica** | `logAuditEntry()` | Legal audit |
| **RFC 3126: Long-Term Validation** | `sealEvents()` | Crypto audit |
| **RFC 3161: Timestamp** | `getTimestamp()` | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | `validateFirmaDigital()`, `logAuditEntry()` | External audit |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Mensaje | Origen |
|---------|--------|
| `crearVersion()` | `03_Activity_Diagram.md` (Actividad: Crear nueva versión) |
| `validateFirmaDigital()` | `01_Requirements_Specification.md` (RF-014) |
| `validarRango()` | `01_Requirements_Specification.md` (RF-009) |
| `validarUnidad()` | `01_Requirements_Specification.md` (RF-010) |
| `validarCoherenciaTemporal()` | `01_Requirements_Specification.md` (RF-012) |
| `validarCoherenciaEntreAtributos()` | `01_Requirements_Specification.md` (RF-013) |
| `validarJustificacion()` | `01_Requirements_Specification.md` (RF-016) |
| `cifrarJustificacion()` | `01_Requirements_Specification.md` (RF-016) |
| `crearNuevaVersion()` | `01_Requirements_Specification.md` (RF-001) |
| `cerrarVersionAnterior()` | `01_Requirements_Specification.md` (RF-001) |
| `logAuditEntry()` | `01_Requirements_Specification.md` (RF-015) |
| `publishEvents()` | `01_Requirements_Specification.md` (RF-015) |
| `sealEvents()` | `01_Requirements_Specification.md` (RF-015) |
| `sincronizarAtributo()` | `01_Requirements_Specification.md` (RF-023, RF-024) |
| `notificarCambio()` | `01_Requirements_Specification.md` (RF-021) |
| `detectarAnomalia()` | `01_Requirements_Specification.md` (RF-019) |
| `detectarTendencia()` | `01_Requirements_Specification.md` (RF-020) |

### 12.2. Trazabilidad hacia Adelante

| Mensaje | Destino |
|---------|---------|
| `crearVersion()` | `08_Final_Class_Design.md` (WebForm, API) |
| `validateFirmaDigital()` | `08_Final_Class_Design.md` (FirmaDigitalValidator) |
| `validarRango()` | `08_Final_Class_Design.md` (ValidadorAtributos) |
| `validarUnidad()` | `08_Final_Class_Design.md` (ValidadorAtributos) |
| `validarCoherenciaTemporal()` | `08_Final_Class_Design.md` (ValidadorAtributos) |
| `validarCoherenciaEntreAtributos()` | `08_Final_Class_Design.md` (ValidadorAtributos) |
| `validarJustificacion()` | `08_Final_Class_Design.md` (GestorJustificaciones) |
| `cifrarJustificacion()` | `08_Final_Class_Design.md` (GestorJustificaciones) |
| `crearNuevaVersion()` | `08_Final_Class_Design.md` (GestorVersiones) |
| `cerrarVersionAnterior()` | `08_Final_Class_Design.md` (GestorVersiones) |
| `logAuditEntry()` | `08_Final_Class_Design.md` (AuditTrailManager) |
| `publishEvents()` | `08_Final_Class_Design.md` (EventPublisher) |
| `sealEvents()` | `08_Final_Class_Design.md` (SealingManager) |
| `sincronizarAtributo()` | `08_Final_Class_Design.md` (SincronizadorUMA15, SincronizadorUMA17) |
| `notificarCambio()` | `08_Final_Class_Design.md` (NotificadorSENASA) |
| `detectarAnomalia()` | `08_Final_Class_Design.md` (DetectorAnomalias) |
| `detectarTendencia()` | `08_Final_Class_Design.md` (DetectorTendencias) |

---

## 13. ADRs del Diagrama

### 13.1. ADR-SD-10-001: Orchestrator Pattern con AtributoCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de atributos tiene múltiples operaciones (validación, versionado, sincronización, auditoría, sellado, detección ML, exportación) con dependencias complejas, incluyendo integración con UMA-15, UMA-17, SENASA y HL7 FHIR.
- **Decisión**: Usar AtributoCoordinator como orchestrator central que coordina todas las operaciones en secuencia.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 13.2. ADR-SD-10-002: Secciones Críticas (`critical`) para Transacciones ACID

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de versiones y el registro en audit trail requieren garantías fuertes de atomicidad, consistencia, aislamiento y durabilidad.
- **Decisión**: Usar fragmentos `critical` en el diagrama de secuencia para denotar secciones que no pueden ser interrumpidas y deben ejecutarse como una transacción ACID.
- **Consecuencias**:
  - ✅ Garantía de integridad de datos
  - ✅ Rollback automático en caso de fallo
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Posible bloqueo de recursos durante la transacción
  - ⚠️ Requiere manejo adecuado de timeouts
  - ⚠️ Necesita monitoreo de transacciones largas

### 13.3. ADR-SD-10-003: Fragmentos Paralelos (`par`) para Operaciones Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Operaciones como el sellado criptográfico (SHA-512, Ed25519, ML-DSA-65, Timestamp) y las sincronizaciones con UMA-15, UMA-17 y SENASA son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar fragmentos `par` en el diagrama de secuencia para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-30% en sellado, -60% en sincronización)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.4. ADR-SD-10-004: Fallbacks Graceful con Fragmentos `alt`

- **Estado**: ✅ Accepted
- **Contexto:** UC10 tiene 3 fallbacks específicos: UMA-15 asíncrono, UMA-17 asíncrono, SENASA asíncrono.
- **Decisión**: Modelar fallbacks como fragmentos `alt` en el diagrama de secuencia para mostrar claramente el flujo alternativo cuando el servicio principal no está disponible.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoring de uso de fallbacks

### 13.5. ADR-SD-10-005: Bucles (`loop`) para Reintentos con Exponential Backoff

- **Estado**: ✅ Accepted
- **Contexto:** Los reintentos de operaciones fallidas (UMA-15, UMA-17, SENASA, KIZUSHI) requieren backoff exponencial para evitar saturar los servicios.
- **Decisión**: Usar fragmentos `loop` en el diagrama de secuencia para modelar el procesamiento iterativo de reintentos con backoff.
- **Consecuencias**:
  - ✅ Control de uso de recursos
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere CheckpointManager
  - ⚠️ Complejidad de manejo de reintentos fallidos
  - ⚠️ Necesita monitoring de reintentos

### 13.6. ADR-SD-10-006: Mensajes Asíncronos para Eventos y Sincronización

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio y las sincronizaciones con UMA-15/17/SENASA no deben bloquear el flujo principal de creación de versión.
- **Decisión**: Usar mensajes asíncronos (flecha abierta) para `publishEvents()`, `sincronizarAtributo()` y `notificarCambio()`.
- **Consecuencias**:
  - ✅ No bloquea el flujo principal
  - ✅ Mejor performance percibida
  - ✅ Resiliencia ante fallos de consumidores
  - ⚠️ Requiere manejo de mensajes perdidos (DLQ)
  - ⚠️ Complejidad de debugging de flujos asíncronos
  - ⚠️ Necesita monitoring de colas

### 13.7. ADR-SD-10-007: Cifrado de Justificaciones con AES-256-GCM

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen datos personales que requieren protección especial (GDPR Art. 5, 7).
- **Decisión**: Modelar un mensaje específico `cifrarJustificacion()` en el diagrama de secuencia que ejecuta cifrado AES-256-GCM antes de persistir.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 5, 7
  - ✅ Protección de privacidad
  - ✅ Control granular del actor
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

### 13.8. ADR-SD-10-008: Validación Multi-Nivel en Secuencia

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de rangos, unidades, coherencia temporal y coherencia entre atributos son independientes pero proporcionan feedback específico al usuario.
- **Decisión**: Ejecutar validaciones en secuencia (no en paralelo) para proporcionar feedback específico sobre la primera regla violada.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ✅ Cumplimiento de UX best practices
  - ⚠️ Latencia ligeramente mayor (~450ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones
  - ⚠️ Necesita documentación clara de orden

### 13.9. ADR-SD-10-009: Sincronización Asíncrona con UMA-15/17/SENASA

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de UMA-15, UMA-17 y SENASA pueden ser lentas o no estar disponibles, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Modelar la sincronización con UMA-15/17/SENASA como mensajes síncronos con timeout (500ms-2000ms), seguidos de un flujo alternativo asíncrono con reintentos programados.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de APIs externas
  - ✅ Trazabilidad completa de reintentos
  - ⚠️ Estado intermedio "Pendiente" que debe gestionarse
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Necesita monitoring de jobs

### 13.10. ADR-SD-10-010: Reconciliación Periódica con Sistemas Externos

- **Estado**: ✅ Accepted
- **Contexto:** Los datos locales pueden divergir de los datos en UMA-15, UMA-17 y SENASA, requiriendo reconciliación periódica.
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
| **RISK-SD-10-001** | UMA-15/17/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks asíncronos + job de reintento | Integration Lead |
| **RISK-SD-10-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-SD-10-003** | Rangos no configurados para raza/edad | 3 | 3 | 9 | Proceso de configuración inicial + alertas | Data Architect |
| **RISK-SD-10-004** | Intento de fraude con manipulación de historial | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-SD-10-005** | Race condition en actualizaciones concurrentes | 3 | 4 | 12 | Optimistic locking + distributed locks | Architect |
| **RISK-SD-10-006** | Timeout de sincronización con UMA-15/17 | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-SD-10-007** | Pérdida de versión en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-SD-10-008** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-SD-10-009** | Inconsistencia entre atributos relacionados | 3 | 4 | 12 | Validación de coherencia + alertas | QA Lead |
| **RISK-SD-10-010** | Bypass de firma digital | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-SD-10-011** | Conversión incorrecta de unidades | 2 | 4 | 8 | Librería UCUM validada + tests exhaustivos | QA Lead |
| **RISK-SD-10-012** | Falsos positivos en detección de anomalías | 3 | 3 | 9 | Umbrales configurables + validación veterinaria | Data Scientist |
| **RISK-SD-10-013** | Performance degradada con historial largo | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-SD-10-014** | Incompatibilidad con HL7 FHIR | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-SD-10-015** | ML Detector no detecta cambio crítico | 2 | 5 | 10 | Umbrales conservadores + validación veterinaria + ML adaptativo | Data Scientist |

---

## 15. Evolución hacia el Final Class Design

### 15.1. Mapeo de Mensajes a Métodos de Clase

| Mensaje en Secuencia | Clase Destino | Método Destino |
|----------------------|---------------|----------------|
| `crearVersion()` | `WebFormController` | `crearVersion()` |
| `POST /v1/atributos/{id}/versiones` | `AtributoAPI` | `crearVersion()` |
| `crearVersion()` | `AtributoCoordinator` | `crearVersion()` |
| `validateFirmaDigital()` | `FirmaDigitalValidator` | `validateFirmaDigital()` |
| `validarRango()` | `ValidadorAtributos` | `validarRango()` |
| `validarUnidad()` | `ValidadorAtributos` | `validarUnidad()` |
| `validarCoherenciaTemporal()` | `ValidadorAtributos` | `validarCoherenciaTemporal()` |
| `validarCoherenciaEntreAtributos()` | `ValidadorAtributos` | `validarCoherenciaEntreAtributos()` |
| `validarJustificacion()` | `GestorJustificaciones` | `validarJustificacion()` |
| `cifrarJustificacion()` | `GestorJustificaciones` | `cifrarJustificacion()` |
| `crearNuevaVersion()` | `GestorVersiones` | `crearNuevaVersion()` |
| `crearSnapshot()` | `GestorSnapshots` | `crearSnapshot()` |
| `crearDelta()` | `GestorDeltas` | `crearDelta()` |
| `cerrarVersionAnterior()` | `GestorVersiones` | `cerrarVersionAnterior()` |
| `logAuditEntry()` | `AuditTrailManager` | `logAuditEntry()` |
| `publishEvents()` | `EventPublisher` | `publishEvents()` |
| `sealEvents()` | `SealingManager` | `sealEvents()` |
| `sincronizarAtributo()` | `SincronizadorUMA15` | `sincronizarAtributo()` |
| `sincronizarAtributo()` | `SincronizadorUMA17` | `sincronizarAtributo()` |
| `notificarCambio()` | `NotificadorSENASA` | `notificarCambio()` |
| `detectarAnomalia()` | `DetectorAnomalias` | `detectarAnomalia()` |
| `detectarTendencia()` | `DetectorTendencias` | `detectarTendencia()` |

### 15.2. Mapeo de Entidades a Clases

| Entidad en Secuencia | Clase Destino |
|----------------------|---------------|
| `AtributoVersionado` | `AtributoVersionado` (Aggregate Root) |
| `Version` | `Version` (Entity) |
| `Snapshot` | `Snapshot` (Entity) |
| `Delta` | `Delta` (Entity) |
| `AlertaAnomalia` | `AlertaAnomalia` (Entity) |
| `AlertaTendencia` | `AlertaTendencia` (Entity) |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-10) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-10) | Estados gestionados por los componentes |
| `06_Robustness_Diagram.md` (UMA-10) | Componentes BCE que intercambian mensajes |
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
| `Compliance_Framework.md` | Marco regulatorio (HL7 FHIR, UCUM, SENASA, Ley 14.346) |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Diagrama de Secuencia con 1 diagrama principal, 6 diagramas alternativos, 5 diagramas de excepción, descripción detallada de mensajes, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 18. Anexos

- **Anexo A:** Diagrama de Secuencia Principal en Mermaid (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en Mermaid (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en Mermaid (source code)
- **Anexo D:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo E:** Mapeo de Mensajes a Métodos de Clase (CSV)
- **Anexo F:** Performance Timelines por Mensaje
- **Anexo G:** Regulatory Compliance Checklist (HL7 FHIR, UCUM, SENASA, Ley 14.346)
- **Anexo H:** Ethics Compliance Checklist (GDPR Art. 5, 7, 16, 20)
- **Anexo I:** UML 2.5 Sequence Diagram Specification
- **Anexo J:** ICONIX Process Documentation
- **Anexo K:** HL7 FHIR R4 Specification
- **Anexo L:** UCUM Specification
- **Anexo M:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo N:** ISO 11784/11785 Standard
- **Anexo O:** UELN Standard (WAHO)
- **Anexo P:** SENASA Resolución 211/2019
- **Anexo Q:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo R:** GDPR Art. 5, 7, 16, 20
- **Anexo S:** RFC 3126 - Long-Term Validation
- **Anexo T:** RFC 3161 - Timestamps
- **Anexo U:** Catálogo de Atributos Versionables con Rangos
- **Anexo V:** Especificación de Conversión de Unidades (UCUM)
- **Anexo W:** Configuración de Firma Digital para Veterinarios
- **Anexo X:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo Y:** Procedimiento de Exportación de Historial Clínico
- **Anexo Z:** Procedimiento de Sincronización con UMA-15/17
- **Anexo AA:** Procedimiento de Notificación a SENASA
- **Anexo AB:** Procedimiento de Fallback y Reconciliación
- **Anexo AC:** Procedimiento de Recuperación ante Fallos
- **Anexo AD:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón de las interacciones dinámicas de la gestión versionada de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⏱️ Este documento contiene el diagrama de secuencia del UC UMA-10. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>