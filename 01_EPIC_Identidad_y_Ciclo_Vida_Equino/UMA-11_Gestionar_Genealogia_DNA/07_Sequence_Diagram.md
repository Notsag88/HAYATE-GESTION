# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ICONIX Process, ISO/IEC/IEEE 29148, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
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

Este **Sequence Diagram** modela las **interacciones dinámicas entre los componentes** del caso de uso **UMA-11: Gestionar Genealogía y DNA** a lo largo del tiempo, siguiendo el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (`alt`, `opt`, `loop`, `par`, `break`, `critical`) y los **timelines de performance** para cada flujo, con énfasis en las particularidades únicas de este UC:

- **Naturaleza asíncrona de las pruebas de DNA**: Dependencia de laboratorios externos con tiempos de procesamiento de 24-48h.
- **Validación genética compleja**: Algoritmo de Wright para endogamia, detección de ciclos en grafos genealógicos.
- **Protección de datos sensibles (GDPR Art. 9)**: Flujos de consentimiento explícito y crypto-shredding.
- **Certificación regulatoria**: Validación con WAHO Stud Book y estándares ISAG 2023.
- **Interoperabilidad clínica**: Conversión y exportación en HL7 FHIR R4 Genomics (MolecularSequence).
- **Inmutabilidad criptográfica**: Sellado de certificados con PQC + LTV en KIZUSHI.

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los componentes BCE interactúan paso a paso, incluyendo la espera asíncrona de resultados de laboratorio.
2. **Documentar mensajes**: Especificar nombre, parámetros, tipo (sync/async) y retorno de cada mensaje.
3. **Modelar fragmentos de interacción**: `alt` (alternativas), `opt` (opcionales), `loop` (bucles), `par` (paralelo), `break` (excepción), `critical` (sección crítica ACID).
4. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos, incluyendo la asincronía de laboratorios y la validación GDPR Art. 9.
5. **Detectar gaps**: Identificar mensajes o componentes faltantes antes de la implementación.
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados.
7. **Servir de base**: Para el diseño final de clases y la implementación de código.
8. **Documentar performance**: Timelines estimados para cada interacción, diferenciando latencia local vs. tiempo de laboratorio.
9. **Modelar concurrencia**: Procesamiento paralelo de validaciones (ISAG, WAHO, Wright).
10. **Modelar crypto-shredding**: Flujo de eliminación criptográfica de datos genéticos.

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** con el flujo de éxito completo (Registro + DNA + Certificación).
- ✅ **5 diagramas de flujos alternativos** (Fallback laboratorio, Endogamia alta, Certificación WAHO, Exportación FHIR Genomics, Revocación consentimiento).
- ✅ **5 diagramas de flujos de excepción** (Ciclo genealógico, Discordancia DNA, Consentimiento inválido, Laboratorio no ISAG, KIZUSHI no disponible).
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
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-11) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-11) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-11) | **Complementa**: estados gestionados |
| `06_Robustness_Diagram.md` (UMA-11) | **Refina**: componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 9) |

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
| **SD10** | **Genetics-Aware** | Procesos genéticos modelados explícitamente |
| **SD11** | **Genealogy-Aware** | Validación de aciclicidad y jerarquía |
| **SD12** | **Lab-Integration-Aware** | Flujos asíncronos con laboratorios externos |
| **SD13** | **Consent-Aware** | Consentimiento explícito versionado GDPR Art. 9 |
| **SD14** | **Audit-Aware** | Auditoría inmutable con KIZUSHI |
| **SD15** | **Regulatory-Aware** | Cumplimiento con WAHO, ISAG, SENASA, GDPR Art. 9 |
| **SD16** | **Privacy-Aware** | Protección de datos genéticos sensibles |
| **SD17** | **Signature-Aware** | Firma digital para operaciones críticas |
| **SD18** | **Algorithm-Aware** | Algoritmo de Wright para endogamia |
| **SD19** | **Certification-Aware** | Certificación de pureza de raza |
| **SD20** | **Export-Aware** | Exportación en HL7 FHIR Genomics |
| **SD21** | **Graceful Fallback** | Fallbacks graceful modelados con `alt` |
| **SD22** | **Bidirectional Integration** | Integración con laboratorios, WAHO, ISAG, SENASA |
| **SD23** | **Crypto-Shredding-Aware** | Eliminación criptográfica de datos genéticos |
| **SD24** | **History-Preservation** | Preservación de historial inmutable |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Vet`, `Gen`, `Coord`, `Prop`, `Lab` |
| **Boundary** | Sustantivo + tipo de interfaz | `Web`, `API` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `Coord`, `Val`, `GestorPruebas` |
| **Entity** | Sustantivo de dominio | `Genealogia`, `PruebaDNA` |
| **System** | Nombre del sistema externo | `UMA15`, `WAHO`, `ISAG`, `SENASA`, `KIZ`, `HL7`, `LabExt` |
| **Message** | verbo + sustantivo (camelCase) | `registrarGenealogia()`, `calcularEndogamia()` |
| **Parameter** | nombre: Tipo | `genealogia: Genealogia`, `laboratorio: LaboratorioDNA` |
| **Return** | `return Result<Tipo>` | `return Result<PruebaDNA>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (Laboratorios, WAHO, ISAG, SENASA, HL7, KIZUSHI) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: WAHO/ISAG/SENASA/GDPR] [ETH: Art. X]
```

---

## 4. Diagrama de Secuencia Principal (Flujo de Éxito)

### 4.1. Diagrama UML Completo

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'actorBkg': '#3498db', 'actorBorder': '#2980b9', 'actorTextColor': '#fff', 'actorLineColor': '#95a5a6', 'signalColor': '#ecf0f1', 'signalTextColor': '#ecf0f1', 'noteBkgColor': '#34495e', 'noteTextColor': '#ecf0f1', 'noteBorderColor': '#95a5a6', 'activationBkgColor': '#2ecc71', 'activationBorderColor': '#27ae60'}}}%%
sequenceDiagram
    autonumber
    
    actor Coord as Coordinador
    participant Web as WebFormGenealogia
    participant API as API_Endpoint
    participant GenealogiaCoord as GenealogiaCoordinator
    participant ConsentimientoVal as ConsentimientoValidator
    participant ValGenealogia as ValidadorGenealogia
    participant CalculadorW as CalculadorWright
    participant GestorPruebas as GestorPruebasDNA
    participant LaboratorioInt as LaboratorioIntegration
    participant LabExt as Laboratorio_DNA_Externo
    participant ISAGVal as ISAGValidator
    participant GestorCert as GestorCertificados
    participant WAHOVal as WAHOValidator
    participant GestorDatosGen as GestorDatosGeneticos
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI
    participant Seal as SealingManager
    participant Event as EventPublisher
    participant Kafka as Kafka
    participant UMA15 as UMA-15_API
    participant UMA17 as UMA-17_API
    participant SENASA as SENASA_API

    rect rgb(20, 60, 100)
        Note over Coord,API: == Inicio de Registro de Genealogía y Solicitud DNA ==
        Coord ->> Web: registrarGenealogia(padre, madre, abuelos)<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/genealogias<br/>{body: RegistrarGenealogiaCommand}<br/>[< 500ms]
        activate API
        API ->> GenealogiaCoord: registrarGenealogia(command, actor)<br/>[< 2500ms total]
        activate GenealogiaCoord
    end

    rect rgb(30, 70, 50)
        Note over GenealogiaCoord,ConsentimientoVal: == Validación de Consentimiento GDPR Art. 9 ==
        GenealogiaCoord ->> ConsentimientoVal: validateConsentimiento(equinoId) [SLA: <100ms]
        activate ConsentimientoVal
        ConsentimientoVal -->> GenealogiaCoord: return Result<boolean>
        deactivate ConsentimientoVal
    end

    rect rgb(70, 50, 30)
        Note over GenealogiaCoord,CalculadorW: == Validación de Consistencia Genealógica ==
        GenealogiaCoord ->> ValGenealogia: validarAciclicidad(genealogia) [SLA: <100ms]
        activate ValGenealogia
        ValGenealogia -->> GenealogiaCoord: return Result<boolean>
        deactivate ValGenealogia

        GenealogiaCoord ->> ValGenealogia: validarExistenciaPadres(genealogia) [SLA: <50ms]
        activate ValGenealogia
        ValGenealogia -->> GenealogiaCoord: return Result<boolean>
        deactivate ValGenealogia

        GenealogiaCoord ->> CalculadorW: calcularCoeficiente(genealogia) [SLA: <200ms]
        activate CalculadorW
        CalculadorW -->> GenealogiaCoord: return Result<CoeficienteEndogamia>
        deactivate CalculadorW
    end

    rect rgb(30, 70, 70)
        Note over GenealogiaCoord,LaboratorioInt: == Solicitud de Prueba de DNA ==
        GenealogiaCoord ->> GestorPruebas: solicitarPruebaDNA(tipo, laboratorio, muestra) [SLA: <500ms]
        activate GestorPruebas
        GestorPruebas ->> LaboratorioInt: enviarMuestra(prueba) [SLA: <5000ms]
        activate LaboratorioInt
        LaboratorioInt ->> LabExt: POST /v1/laboratorio/muestras [timeout: 5000ms]
        activate LabExt
        LabExt -->> LaboratorioInt: return {status: "recibida", trackingId: "..."}
        deactivate LabExt
        LaboratorioInt -->> GestorPruebas: return Result<void>
        deactivate LaboratorioInt
        GestorPruebas -->> GenealogiaCoord: return Result<PruebaDNA>
        deactivate GestorPruebas
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,KIZ: == Persistencia y Auditoría ==
        critical Transacción ACID
            GenealogiaCoord ->> Audit: logAuditEntry(actor, "GenealogiaRegistrada", genealogiaId) [SLA: <500ms]
            activate Audit
            Audit ->> KIZ: logAudit(entry)
            activate KIZ
            KIZ -->> Audit: return confirmation
            deactivate KIZ
            Audit -->> GenealogiaCoord: return Result<void>
            deactivate Audit
        end
    end

    rect rgb(70, 70, 30)
        Note over GenealogiaCoord,Kafka: == Emisión de Eventos y Sellado ==
        GenealogiaCoord ->> Event: publishEvents(events) [SLA: <20ms async]
        activate Event
        Event ->> Kafka: publish(topic: "uma.genealogia.registrada", key, value)
        activate Kafka
        Kafka -->> Event: return ack
        deactivate Kafka
        Event -->> GenealogiaCoord: return Result<void>
        deactivate Event

        GenealogiaCoord ->> Seal: sealEvents(events) [SLA: <500ms]
        activate Seal
        par Sellado Criptográfico en Paralelo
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
        Seal -->> GenealogiaCoord: return Result<LTVArchive>
        deactivate Seal
    end

    rect rgb(50, 30, 70)
        Note over GenealogiaCoord,SENASA: == Sincronización con Sistemas Externos ==
        par Sincronización en Paralelo
            GenealogiaCoord ->> UMA15: sincronizarGenealogia(genealogia) [SLA: <500ms]
            activate UMA15
            UMA15 -->> GenealogiaCoord: return Result<void>
            deactivate UMA15
        and
            GenealogiaCoord ->> UMA17: sincronizarCertificados(certificados) [SLA: <500ms]
            activate UMA17
            UMA17 -->> GenealogiaCoord: return Result<void>
            deactivate UMA17
        and
            GenealogiaCoord ->> SENASA: notificarCertificacion(certificado) [SLA: <2000ms]
            activate SENASA
            SENASA -->> GenealogiaCoord: return Result<void>
            deactivate SENASA
        end
    end

    rect rgb(20, 60, 100)
        Note over GenealogiaCoord,Coord: == Respuesta al Cliente ==
        GenealogiaCoord -->> API: return GenealogiaResponse<br/>{HTTP 201 Created}
        deactivate GenealogiaCoord
        API -->> Web: return 201 + genealogia details
        deactivate API
        Web -->> Coord: showConfirmation("Genealogía registrada y muestra enviada")
        deactivate Web
    end

    Note over GenealogiaCoord: **Orchestrator Principal:**<br/>Coordina todas las operaciones<br/>de gestión de genealogía y DNA
    Note over ConsentimientoVal: **Validación GDPR Art. 9:**<br/>Consentimiento explícito<br/>para datos genéticos
    Note over CalculadorW: **Algoritmo de Wright:**<br/>Cálculo de coeficiente<br/>de endogamia
    Note over Seal: **Sellado Criptográfico:**<br/>SHA-512 + Ed25519 + ML-DSA-65<br/>RFC 3161 + RFC 3126
    Note over LaboratorioInt: **Integración Laboratorio:**<br/>Circuit breaker + fallback<br/>asíncrono con reintentos
```

**Duración total estimada:** ~2500ms (p50), ~3500ms (p95) para registro local; procesamiento de laboratorio es asíncrono (24-48h).

### 4.2. Resumen del Flujo Principal

| Fase | Componentes Involucrados | Latencia Target | Bottleneck Potencial |
|------|--------------------------|-----------------|----------------------|
| **Inicio** | Coord, Web, API, GenealogiaCoord | < 100ms | — |
| **Validación Consentimiento** | ConsentimientoValidator | < 100ms | — |
| **Validación Genealógica** | ValidadorGenealogia, CalculadorWright | < 350ms | Algoritmo de Wright (O(V+E)) |
| **Solicitud Prueba DNA** | GestorPruebasDNA, LaboratorioIntegration | < 5000ms | Network I/O a laboratorio externo |
| **Persistencia y Auditoría** | AuditTrailManager, KIZUSHI | < 500ms | Sellado PQC + LTV |
| **Emisión de Eventos** | EventPublisher, Kafka, SealingManager | < 700ms | ML-DSA-65 signing |
| **Sincronización Externa** | UMA-15, UMA-17, SENASA | < 2000ms | Network I/O externo |
| **Respuesta al Cliente** | GenealogiaCoord, API, Web, Coord | < 50ms | — |
| **TOTAL (Local)** | — | **~2500ms (p50)** | **~3500ms (p95)** |
| **TOTAL (Asíncrono Lab)** | — | **24-48 horas** | Tiempo biológico de procesamiento |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Flujo Alternativo 1: Fallback a Laboratorio Alternativo

**Condición de activación:** El laboratorio principal no responde o está fuera de servicio.

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant GestorPruebas as GestorPruebasDNA
    participant LaboratorioInt as LaboratorioIntegration
    participant LabPrincipal as Laboratorio_Principal_API
    participant Fallback as FallbackManager
    participant LabAlternativo as Laboratorio_Alternativo_API
    participant Job as JobScheduler

    rect rgb(50, 30, 70)
        Note over GestorPruebas,LabPrincipal: == Intento de Envío de Muestra ==
        GestorPruebas ->> LaboratorioInt: enviarMuestra(prueba) [SLA: <5000ms]
        activate LaboratorioInt
        LaboratorioInt ->> LabPrincipal: POST /v1/laboratorio/muestras<br/>[timeout: 5000ms]
        activate LabPrincipal

        LabPrincipal -->> LaboratorioInt: return Error {TIMEOUT OR CONNECTION_REFUSED}
        deactivate LabPrincipal

        LaboratorioInt ->> LaboratorioInt: activateCircuitBreaker()
        Note right of LaboratorioInt: RNF-UMA-11-001:<br/>Circuit breaker se abre<br/>tras 5 fallos consecutivos

        LaboratorioInt -->> GestorPruebas: return Error
        deactivate LaboratorioInt
    end

    rect rgb(70, 30, 30)
        Note over LaboratorioInt,Fallback: == Activación de Fallback ==
        GestorPruebas ->> Fallback: handleLaboratorioFallback(prueba) [SLA: <100ms]
        activate Fallback

        Fallback ->> Fallback: seleccionarLaboratorioAlternativo()
        Fallback ->> LabAlternativo: POST /v1/laboratorio/muestras [timeout: 5000ms]
        activate LabAlternativo
        LabAlternativo -->> Fallback: return {status: "ok", trackingId: "..."}
        deactivate LabAlternativo

        Fallback -->> GestorPruebas: return Result<void> {prueba enviada a alternativo}
        deactivate Fallback
    end

    rect rgb(30, 70, 70)
        Note over Fallback,Job: == Programación de Reconciliación ==
        Fallback ->> Job: scheduleReconciliationJob("verificar-muestra-lab-principal", pruebaId, delay: 86400000) [SLA: <100ms]
        activate Job
        Job -->> Fallback: return Result<void>
        deactivate Job
    end

    Note over Fallback: **RF-UMA-11-026:**<br/>**BR-UMA-11-026:**<br/>Fallback de Sincronización<br/>Laboratorio alternativo +<br/>reconciliación periódica
```

**Duración total estimada:** ~10000ms (p50), ~15000ms (p95)

---

### 5.2. Flujo Alternativo 2: Detección de Endogamia Alta

**Condición de activación:** El coeficiente de endogamia calculado excede el umbral configurable (default 6.25%).

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant GenealogiaCoord as GenealogiaCoordinator
    participant CalculadorW as CalculadorWright
    participant GestorAlertas as GestorAlertas
    participant Notify as NotificationService
    participant NOTIFY as NOTIFY
    participant Vet as Veterinario
    participant Gen as Genetista

    rect rgb(30, 70, 70)
        Note over GenealogiaCoord,CalculadorW: == Cálculo de Coeficiente de Endogamia ==
        GenealogiaCoord ->> CalculadorW: calcularCoeficiente(genealogia) [SLA: <200ms]
        activate CalculadorW
        CalculadorW -->> GenealogiaCoord: return Result<CoeficienteEndogamia> {valor: 0.08}
        deactivate CalculadorW
    end

    rect rgb(70, 50, 30)
        Note over GenealogiaCoord,GestorAlertas: == Detección de Endogamia Alta ==
        alt [Coeficiente > 6.25%]
            GenealogiaCoord ->> GestorAlertas: generarAlertaEndogamia(equinoId, coeficiente) [SLA: <200ms]
            activate GestorAlertas
            GestorAlertas ->> GestorAlertas: crearAlerta(tipo: "EndogamiaAlta", severidad: "Media")
            GestorAlertas -->> GenealogiaCoord: return Result<AlertaEndogamia>
            deactivate GestorAlertas
        else [Coeficiente <= 6.25%]
            Note right of GenealogiaCoord: Continuar flujo normal
        end
    end

    rect rgb(50, 30, 70)
        Note over GenealogiaCoord,NOTIFY: == Notificaciones ==
        GenealogiaCoord ->> Notify: notifyEndogamiaAlert(alerta) [SLA: <500ms]
        activate Notify
        par Notificaciones en Paralelo
            Notify ->> NOTIFY: notifyVeterinario(vetId, alerta)
            activate NOTIFY
            NOTIFY -->> Notify: return ack
            deactivate NOTIFY
        and
            Notify ->> NOTIFY: notifyGenetista(genId, alerta)
            activate NOTIFY
            NOTIFY -->> Notify: return ack
            deactivate NOTIFY
        end
        Notify -->> GenealogiaCoord: return Result<void>
        deactivate Notify
    end

    Note over CalculadorW: **RF-UMA-11-013:**<br/>**BR-UMA-11-013:**<br/>Cálculo con algoritmo<br/>de Wright
    Note over GestorAlertas: **RF-UMA-11-014:**<br/>**BR-UMA-11-014:**<br/>Umbral de endogamia<br/>configurable (6.25%)
```

**Duración total estimada:** ~900ms (p50), ~1200ms (p95)

---

### 5.3. Flujo Alternativo 3: Certificación de Pureza de Raza con WAHO

**Condición de activación:** Se solicita certificación de pureza de raza y se requiere validación con WAHO Stud Book.

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Gen as Genetista
    participant Web as WebFormCertificado
    participant API as API_Endpoint
    participant GestorCert as GestorCertificados
    participant WAHOVal as WAHOValidator
    participant WAHO as WAHO_StudBook_API
    participant Seal as SealingManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Gen,API: == Inicio de Certificación de Pureza ==
        Gen ->> Web: solicitarCertificacionPureza(raza)<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/certificados/pureza<br/>{body: CertificarPurezaCommand}<br/>[< 500ms]
        activate API
        API ->> GestorCert: certificarPurezaRaza(command, actor)
        activate GestorCert
    end

    rect rgb(70, 50, 30)
        Note over GestorCert,WAHO: == Validación con WAHO Stud Book ==
        GestorCert ->> WAHOVal: validarPurezaRaza(genealogia, raza) [SLA: <1000ms]
        activate WAHOVal
        WAHOVal ->> WAHO: POST /v1/waho/studbook/validate<br/>[timeout: 1000ms]
        activate WAHO
        WAHO -->> WAHOVal: return {valido: true, reglasCumplidas: [...]}
        deactivate WAHO
        WAHOVal -->> GestorCert: return Result<CertificadoPureza>
        deactivate WAHOVal
    end

    rect rgb(30, 70, 70)
        Note over GestorCert,KIZ: == Generación y Sellado de Certificado ==
        GestorCert ->> GestorCert: generarCertificadoDNA(certificadoPureza) [SLA: <200ms]
        GestorCert ->> Seal: sealCertificate(certificado) [SLA: <500ms]
        activate Seal
        Seal ->> KIZ: storeInWORM(certificado) [S3 Object Lock, <200ms]
        activate KIZ
        KIZ -->> Seal: return ltv_archive_ref
        deactivate KIZ
        Seal -->> GestorCert: return Result<CertificadoDNA>
        deactivate Seal
    end

    rect rgb(20, 60, 100)
        Note over GestorCert,Gen: == Respuesta ==
        GestorCert -->> API: return CertificadoResponse<br/>{HTTP 201 Created}
        deactivate GestorCert
        API -->> Web: return 201 + certificado details
        deactivate API
        Web -->> Gen: showConfirmation("Certificado de pureza emitido")
        deactivate Web
    end

    Note over WAHOVal: **RF-UMA-11-027:**<br/>**BR-UMA-11-016:**<br/>Validación con reglas<br/>WAHO Stud Book
    Note over Seal: **BR-UMA-11-015:**<br/>Certificación inmutable<br/>sellada con PQC + LTV
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

### 5.4. Flujo Alternativo 4: Exportación de Documentación en HL7 FHIR Genomics

**Condición de activación:** Usuario solicita exportación de documentación genética en formato HL7 FHIR Genomics.

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Vet as Veterinario
    participant Web as WebFormExport
    participant API as API_Endpoint
    participant ExportDoc as ExportadorDocumentacion
    participant FHIRConv as FHIRConverter
    participant GenealogiaCoord as GenealogiaCoordinator

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Exportación FHIR Genomics ==
        Vet ->> Web: seleccionarFormato("HL7_FHIR_GENOMICS")<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/genealogias/{id}/export<br/>{body: ExportarDocumentacionCommand}<br/>[< 1000ms]
        activate API
        API ->> ExportDoc: exportarDocumentacion(command, actor)
        activate ExportDoc
    end

    rect rgb(30, 70, 70)
        Note over ExportDoc,GenealogiaCoord: == Recuperación de Documentación Genética ==
        ExportDoc ->> GenealogiaCoord: obtenerDocumentacionCompleta(genealogiaId) [SLA: <500ms]
        activate GenealogiaCoord
        GenealogiaCoord -->> ExportDoc: return Result<DocumentacionGenetica>
        deactivate GenealogiaCoord
    end

    rect rgb(50, 50, 70)
        Note over ExportDoc,FHIRConv: == Conversión a HL7 FHIR Genomics ==
        ExportDoc ->> FHIRConv: convertirAFHIRGenomics(documentacion) [SLA: <1000ms]
        activate FHIRConv
        FHIRConv ->> FHIRConv: generateMolecularSequenceResources()
        FHIRConv ->> FHIRConv: createFHIRBundle()
        FHIRConv -->> ExportDoc: return Result<FHIRBundle>
        deactivate FHIRConv
    end

    rect rgb(20, 60, 100)
        Note over ExportDoc,Vet: == Respuesta ==
        ExportDoc -->> API: return ExportFileResponse<br/>{HTTP 200 OK}
        deactivate ExportDoc
        API -->> Web: return 200 + file download URL
        deactivate API
        Web -->> Vet: downloadFile("documentacion_fhir_genomics.json")
        deactivate Web
    end

    Note over FHIRConv: **RF-UMA-11-030:**<br/>**BR-UMA-11-030:**<br/>Interoperabilidad HL7 FHIR<br/>R4 Genomics (MolecularSequence)
```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

---

### 5.5. Flujo Alternativo 5: Revocación de Consentimiento con Crypto-Shredding

**Condición de activación:** El propietario revoca el consentimiento para el procesamiento de datos genéticos (GDPR Art. 17).

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    actor Prop as Propietario
    participant Web as WebFormConsentimiento
    participant API as API_Endpoint
    participant GestorConsent as GestorConsentimientos
    participant ConsentimientoVal as ConsentimientoValidator
    participant GestorDatosGen as GestorDatosGeneticos
    participant Audit as AuditTrailManager
    participant KIZ as KIZUSHI

    rect rgb(20, 60, 100)
        Note over Prop,API: == Inicio de Revocación de Consentimiento ==
        Prop ->> Web: revocarConsentimiento(consentimientoId)<br/>[< 100ms]
        activate Web
        Web ->> API: POST /v1/consentimientos/{id}/revocar<br/>{body: RevocarConsentimientoCommand}<br/>[< 500ms]
        activate API
        API ->> GestorConsent: revocarConsentimiento(command, actor)
        activate GestorConsent
    end

    rect rgb(30, 70, 50)
        Note over GestorConsent,ConsentimientoVal: == Validación de Consentimiento ==
        GestorConsent ->> ConsentimientoVal: validateConsentimiento(consentimientoId) [SLA: <100ms]
        activate ConsentimientoVal
        ConsentimientoVal -->> GestorConsent: return Result<boolean>
        deactivate ConsentimientoVal
    end

    rect rgb(70, 30, 30)
        Note over GestorConsent,GestorDatosGen: == Crypto-Shredding de Datos Genéticos ==
        GestorConsent ->> GestorDatosGen: cryptoShredding(equinoId) [SLA: <500ms]
        activate GestorDatosGen
        GestorDatosGen ->> GestorDatosGen: rotarClavesCifrado()
        GestorDatosGen ->> GestorDatosGen: eliminarDatosDescifrables()
        GestorDatosGen -->> GestorConsent: return Result<void>
        deactivate GestorDatosGen
    end

    rect rgb(30, 70, 70)
        Note over GestorConsent,KIZ: == Actualización de Estado y Auditoría ==
        GestorConsent ->> GestorConsent: actualizarEstadoConsentimiento("Revocado") [SLA: <100ms]
        GestorConsent ->> Audit: logAuditEntry(actor, "ConsentimientoRevocado", consentimientoId) [SLA: <500ms]
        activate Audit
        Audit ->> KIZ: logAudit(entry)
        activate KIZ
        KIZ -->> Audit: return confirmation
        deactivate KIZ
        Audit -->> GestorConsent: return Result<void>
        deactivate Audit
    end

    rect rgb(20, 60, 100)
        Note over GestorConsent,Prop: == Respuesta ==
        GestorConsent -->> API: return ConsentimientoResponse<br/>{HTTP 200 OK}
        deactivate GestorConsent
        API -->> Web: return 200 + consentimiento details
        deactivate API
        Web -->> Prop: showConfirmation("Consentimiento revocado y datos genéticos eliminados")
        deactivate Web
    end

    Note over GestorDatosGen: **RF-UMA-11-027:**<br/>**BR-UMA-11-027:**<br/>Cifrado de datos genéticos<br/>con AES-256-GCM
    Note over GestorConsent: **GDPR Art. 9 + Art. 17:**<br/>Crypto-shredding de<br/>datos genéticos sensibles
```

**Duración total estimada:** ~1500ms (p50), ~2000ms (p95)

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Ciclo Genealógico Detectado

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Coord as Coordinador
    participant API as API_Endpoint
    participant GenealogiaCoord as GenealogiaCoordinator
    participant ValGenealogia as ValidadorGenealogia

    rect rgb(20, 60, 100)
        Note over Coord,API: == Inicio de Registro ==
        Coord ->> API: POST /v1/genealogias
        activate API
        API ->> GenealogiaCoord: registrarGenealogia(command, actor)
        activate GenealogiaCoord
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,ValGenealogia: == Detección de Ciclo ==
        GenealogiaCoord ->> ValGenealogia: validarAciclicidad(genealogia) [SLA: <100ms]
        activate ValGenealogia
        ValGenealogia ->> ValGenealogia: detectCyclesDFS(genealogia)
        ValGenealogia -->> GenealogiaCoord: return Result.fail(CICLO_GENEALOGICO)
        deactivate ValGenealogia
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,Coord: == Manejo de Error ==
        GenealogiaCoord ->> GenealogiaCoord: handleError(error)
        Note right of GenealogiaCoord: Registrar error en AuditTrail

        GenealogiaCoord -->> API: return Error(400, "CICLO_GENEALOGICO", detalles)
        deactivate GenealogiaCoord
        API -->> Coord: return 400 + error details
        deactivate API
    end

    Note over ValGenealogia: **RF-UMA-11-002:**<br/>**BR-UMA-11-001:**<br/>Genealogía sin ciclos<br/>(aciclicidad)
```

### 6.2. Excepción 2: Discordancia de DNA (Concordancia < 95%)

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant LabExt as Laboratorio_DNA_Externo
    participant LaboratorioInt as LaboratorioIntegration
    participant ISAGVal as ISAGValidator
    participant GenealogiaCoord as GenealogiaCoordinator
    participant GestorAlertas as GestorAlertas

    rect rgb(50, 30, 70)
        Note over LabExt,ISAGVal: == Recepción de Resultados ==
        LabExt ->> LaboratorioInt: return {concordancia: 85.5, marcadores: [...]}
        LaboratorioInt ->> ISAGVal: validarResultados(resultados) [SLA: <500ms]
        activate ISAGVal
        ISAGVal -->> LaboratorioInt: return Result<boolean> {valido: true}
        deactivate ISAGVal
    end

    rect rgb(70, 30, 30)
        Note over LaboratorioInt,GestorAlertas: == Detección de Discordancia ==
        LaboratorioInt ->> GenealogiaCoord: procesarResultados(pruebaId, resultados)
        activate GenealogiaCoord
        GenealogiaCoord ->> GenealogiaCoord: calcularConcordancia(resultados)
        
        alt [Concordancia < 95%]
            GenealogiaCoord ->> GestorAlertas: generarAlertaInconsistencia(pruebaId, concordancia) [SLA: <200ms]
            activate GestorAlertas
            GestorAlertas -->> GenealogiaCoord: return Result<AlertaInconsistencia>
            deactivate GestorAlertas
            GenealogiaCoord ->> GenealogiaCoord: marcarPruebaComoRechazada(pruebaId)
        else [Concordancia >= 95%]
            Note right of GenealogiaCoord: Continuar flujo normal
        end
        GenealogiaCoord -->> LaboratorioInt: return Result<void>
        deactivate GenealogiaCoord
    end

    Note over ISAGVal: **RF-UMA-11-011:**<br/>**BR-UMA-11-010:**<br/>Concordancia mínima<br/>95% para parentesco
```

### 6.3. Excepción 3: Consentimiento No Válido (GDPR Art. 9)

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Vet as Veterinario
    participant API as API_Endpoint
    participant GenealogiaCoord as GenealogiaCoordinator
    participant ConsentimientoVal as ConsentimientoValidator

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Solicitud de Prueba DNA ==
        Vet ->> API: POST /v1/pruebas-dna
        activate API
        API ->> GenealogiaCoord: solicitarPruebaDNA(command, actor)
        activate GenealogiaCoord
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,ConsentimientoVal: == Validación de Consentimiento ==
        GenealogiaCoord ->> ConsentimientoVal: validateConsentimiento(equinoId) [SLA: <100ms]
        activate ConsentimientoVal
        ConsentimientoVal ->> ConsentimientoVal: checkConsentimientoVigente(equinoId)
        ConsentimientoVal -->> GenealogiaCoord: return Result.fail(CONSENTIMIENTO_NO_VIGENTE)
        deactivate ConsentimientoVal
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,Vet: == Manejo de Error ==
        GenealogiaCoord ->> GenealogiaCoord: handleError(error)
        Note right of GenealogiaCoord: Registrar error en AuditTrail

        GenealogiaCoord -->> API: return Error(403, "CONSENTIMIENTO_NO_VIGENTE", detalles)
        deactivate GenealogiaCoord
        API -->> Vet: return 403 + error details
        deactivate API
    end

    Note over ConsentimientoVal: **RF-UMA-11-023:**<br/>**BR-UMA-11-023:**<br/>Consentimiento explícito<br/>para datos genéticos (GDPR Art. 9)
```

### 6.4. Excepción 4: Laboratorio No Certificado ISAG

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    
    participant Vet as Veterinario
    participant API as API_Endpoint
    participant GenealogiaCoord as GenealogiaCoordinator
    participant LaboratorioInt as LaboratorioIntegration

    rect rgb(20, 60, 100)
        Note over Vet,API: == Inicio de Solicitud de Prueba DNA ==
        Vet ->> API: POST /v1/pruebas-dna
        activate API
        API ->> GenealogiaCoord: solicitarPruebaDNA(command, actor)
        activate GenealogiaCoord
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,LaboratorioInt: == Validación de Laboratorio ==
        GenealogiaCoord ->> LaboratorioInt: validarLaboratorioCertificado(laboratorioId) [SLA: <200ms]
        activate LaboratorioInt
        LaboratorioInt ->> LaboratorioInt: checkCertificacionISAG(laboratorioId)
        LaboratorioInt -->> GenealogiaCoord: return Result.fail(LABORATORIO_NO_CERTIFICADO)
        deactivate LaboratorioInt
    end

    rect rgb(70, 30, 30)
        Note over GenealogiaCoord,Vet: == Manejo de Error ==
        GenealogiaCoord ->> GenealogiaCoord: handleError(error)
        Note right of GenealogiaCoord: Registrar error en AuditTrail

        GenealogiaCoord -->> API: return Error(400, "LABORATORIO_NO_CERTIFICADO", detalles)
        deactivate GenealogiaCoord
        API -->> Vet: return 400 + error details
        deactivate API
    end

    Note over LaboratorioInt: **RF-UMA-11-008:**<br/>**BR-UMA-11-008:**<br/>Solo laboratorios certificados<br/>ISAG pueden procesar muestras
```

### 6.5. Excepción 5: KIZUSHI no Disponible para Sellado

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber

    participant Seal as SealingManager
    participant KIZ as KIZUSHI

    rect rgb(70, 30, 30)
        Note over Seal,KIZ: == Intento de Sellado ==
        Seal ->> KIZ: sealCertificate(certificado) [timeout: 1000ms]
        activate KIZ

        KIZ -->> Seal: return Error {TIMEOUT OR CONNECTION_REFUSED}
        deactivate KIZ
    end

    rect rgb(70, 50, 30)
        Note over Seal,Seal: == Buffer y Reintento ==
        Seal ->> Seal: bufferCertificateLocally(certificado)

        loop Reintentos con Exponential Backoff [1..3]
            Seal ->> KIZ: sealCertificate(certificado) [timeout: 1000ms]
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
            Seal ->> Seal: sendToDLQ(certificado)
            Seal ->> Seal: alertSRE()
            Note right of Seal: RF-UMA-11-015
        else [Algun reintento exitoso]
            Note right of Seal: Continuar con flujo normal
        end
    end

    Note over Seal: **RF-UMA-11-015:**<br/>Buffer + retry + DLQ<br/>cuando KIZUSHI no disponible

```

---

## 7. Descripción Detallada de Mensajes

### 7.1. Tabla de Mensajes Principales

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 1 | Coord | Web | `registrarGenealogia()` | Sync | padre, madre, abuelos | void | < 100ms | RF-001 a RF-005 |
| 2 | Web | API | `POST /v1/genealogias` | Sync | body: RegistrarGenealogiaCommand | HTTP 201/400 | < 500ms | RF-001 a RF-030 |
| 3 | API | GenealogiaCoord | `registrarGenealogia()` | Sync | command, actor | Result<GenealogiaResponse> | < 2500ms | RF-001 a RF-030 |
| 4 | GenealogiaCoord | ConsentimientoVal | `validateConsentimiento()` | Sync | equinoId | Result<boolean> | < 100ms | RF-023, RF-024 |
| 5 | GenealogiaCoord | ValGenealogia | `validarAciclicidad()` | Sync | genealogia | Result<boolean> | < 100ms | RF-002 |
| 6 | GenealogiaCoord | ValGenealogia | `validarExistenciaPadres()` | Sync | genealogia | Result<boolean> | < 50ms | RF-002 |
| 7 | GenealogiaCoord | CalculadorW | `calcularCoeficiente()` | Sync | genealogia | Result<CoeficienteEndogamia> | < 200ms | RF-013, RF-014 |
| 8 | GenealogiaCoord | GestorPruebas | `solicitarPruebaDNA()` | Sync | tipo, laboratorio, muestra | Result<PruebaDNA> | < 500ms | RF-006 a RF-012 |
| 9 | GestorPruebas | LaboratorioInt | `enviarMuestra()` | Sync | prueba | Result<void> | < 5000ms | RF-008 |
| 10 | LaboratorioInt | LabExt | `POST /v1/laboratorio/muestras` | Sync | muestra | {status, trackingId} | < 5000ms | RF-029 |
| 11 | GenealogiaCoord | Audit | `logAuditEntry()` | Sync | actor, accion, recurso | Result<void> | < 500ms | RF-015, RF-016 |
| 12 | GenealogiaCoord | Event | `publishEvents()` | Async | events | Result<void> | < 20ms | RF-015 |
| 13 | GenealogiaCoord | Seal | `sealEvents()` | Sync | events | Result<LTVArchive> | < 500ms | RF-018 |
| 14 | GenealogiaCoord | UMA15 | `sincronizarGenealogia()` | Sync | genealogia | Result<void> | < 500ms | RF-025 |
| 15 | GenealogiaCoord | UMA17 | `sincronizarCertificados()` | Sync | certificados | Result<void> | < 500ms | RF-026 |
| 16 | GenealogiaCoord | SENASA | `notificarCertificacion()` | Sync | certificado | Result<void> | < 2000ms | RF-028 |

### 7.2. Mensajes de Sistemas Externos

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 17 | LaboratorioInt | LabExt | `POST /v1/laboratorio/muestras` | Sync | muestra | {status, trackingId} | < 5000ms | RF-029 |
| 18 | LabExt | LaboratorioInt | `return {concordancia, marcadores}` | Async | resultados | void | 24-48h | RF-008 |
| 19 | WAHOVal | WAHO | `POST /v1/waho/studbook/validate` | Sync | genealogia | {valido, errores} | < 1000ms | RF-027 |
| 20 | ISAGVal | ISAG | `POST /v1/isag/validate` | Sync | resultados | {valido, marcadores} | < 500ms | RF-009 |
| 21 | SENASANotif | SENASA | `POST /v1/senasa/notificaciones/dna` | Sync | certificacion | {confirmation} | < 2000ms | RF-028 |
| 22 | FHIRConv | HL7 | `POST /fhir/R4/MolecularSequence` | Sync | bundle | {status} | < 1000ms | RF-030 |
| 23 | Audit | KIZUSHI | `logAudit()` | Sync | entry | confirmation | < 500ms | RF-015 |
| 24 | Seal | KIZUSHI | `sealCertificate()` | Sync | certificado | ltv_archive_ref | < 500ms | RF-018 |

---

## 8. Matriz de Mensajes vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| `registrarGenealogia()` | RF-001 a RF-005, RF-013, RF-014, RF-017, RF-025 a RF-030 | 43.3% |
| `validateConsentimiento()` | RF-023, RF-024 | 6.7% |
| `validarAciclicidad()` | RF-002 | 3.3% |
| `validarExistenciaPadres()` | RF-002 | 3.3% |
| `calcularCoeficiente()` | RF-013, RF-014 | 6.7% |
| `solicitarPruebaDNA()` | RF-006 a RF-012 | 23.3% |
| `enviarMuestra()` | RF-008, RF-029 | 6.7% |
| `logAuditEntry()` | RF-015, RF-016 | 6.7% |
| `publishEvents()` | RF-015 | 3.3% |
| `sealEvents()` | RF-018 | 3.3% |
| `sincronizarGenealogia()` | RF-025 | 3.3% |
| `sincronizarCertificados()` | RF-026 | 3.3% |
| `notificarCertificacion()` | RF-028 | 3.3% |
| **TOTAL** | **30 RFs** | **100%** |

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
| **F-002** | Sincronización en paralelo | UMA15, UMA17, SENASA | Join implícito al final del bloque `par` |
| **F-003** | Notificaciones en paralelo | NOTIFY (Veterinario, Genetista, Propietario) | Join implícito al final del bloque `par` |
| **F-004** | Cifrado de datos genéticos en paralelo | GestorDatosGeneticos (AES-256-GCM) | Join implícito antes de persistencia |

### 9.2. Secciones Críticas (`critical`)

| Sección | Descripción | Componentes Involucrados | Garantía |
|---------|-------------|--------------------------|----------|
| **C-001** | Transacción ACID de persistencia + auditoría | AuditTrailManager, KIZUSHI | Atomicidad, Consistencia, Aislamiento, Durabilidad |
| **C-002** | Validación de consentimiento GDPR Art. 9 | ConsentimientoValidator | No procesamiento sin consentimiento válido |
| **C-003** | Certificación de pureza de raza | GestorCertificados, WAHOValidator | Integridad de certificación |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación en Secuencia |
|-----------|-------------------------|
| **Doble registro de genealogía** | Optimistic locking con `version` field en `Genealogia` |
| **Resultado de laboratorio llega mientras consentimiento es revocado** | Guarda `[consentimiento_vigente]` en transición `EnProcesamiento --> ResultadosRecibidos` |
| **Certificación concurrente de pureza** | Distributed lock en Redis por `equino_id` |
| **Sincronización concurrente con WAHO** | Idempotency keys en requests |
| **Múltiples firmas digitales** | Rate limiting + account lockout |

---

## 10. Consideraciones de Performance (Timelines)

### 10.1. Timelines por Fase

| Fase | Componentes | p50 | p95 | p99 | SLA |
|------|-------------|-----|-----|-----|-----|
| **Inicio** | Coord, Web, API, GenealogiaCoord | 50ms | 100ms | 150ms | < 200ms |
| **Validación Consentimiento** | ConsentimientoValidator | 50ms | 90ms | 100ms | < 100ms |
| **Validación Genealógica** | ValidadorGenealogia, CalculadorWright | 200ms | 350ms | 400ms | < 400ms |
| **Solicitud Prueba DNA** | GestorPruebasDNA, LaboratorioIntegration | 2500ms | 4500ms | 5000ms | < 5000ms |
| **Persistencia y Auditoría** | AuditTrailManager, KIZUSHI | 250ms | 450ms | 500ms | < 500ms |
| **Emisión de Eventos** | EventPublisher, Kafka | 10ms | 18ms | 20ms | < 20ms |
| **Sellado con PQC + LTV** | SealingManager, KIZUSHI | 250ms | 450ms | 500ms | < 500ms |
| **Sincronización Externa** | UMA-15, UMA-17, SENASA | 1000ms | 1800ms | 2000ms | < 2000ms |
| **Respuesta al Cliente** | GenealogiaCoord, API, Web, Coord | 25ms | 45ms | 50ms | < 50ms |
| **TOTAL (Local)** | — | **~2500ms** | **~3500ms** | **~4000ms** | **< 5000ms** |
| **TOTAL (Asíncrono Lab)** | — | **24h** | **48h** | **72h** | **< 48h** |

### 10.2. Optimizaciones de Performance en Secuencia

| Optimización | Mensaje Afectado | Impacto | Implementación |
|--------------|------------------|---------|----------------|
| **Cache de consentimientos** | `validateConsentimiento()` | -70% latencia | Redis cache (1h TTL) |
| **Cache de reglas WAHO** | `validarPurezaRaza()` | -60% latencia | Redis cache (24h TTL) |
| **Cache de paneles ISAG** | `validarResultadosDNA()` | -50% latencia | Redis cache (24h TTL) |
| **Cache de laboratorios certificados** | `validarLaboratorioCertificado()` | -40% latencia | Redis cache (24h TTL) |
| **Validaciones en paralelo** | `validarAciclicidad()`, `validarExistenciaPadres()` | -30% latencia | Promise.all |
| **Cálculo de Wright optimizado** | `calcularCoeficiente()` | -40% tiempo | Memoization + caching de ancestros |
| **Detección de ciclos optimizada** | `validarAciclicidad()` | -50% tiempo | DFS con visited set |
| **Audit asíncrono** | `logAuditEntry()` | No bloquea | Background job |
| **Sellado asíncrono** | `sealEvents()` | No bloquea | Buffer + retry |
| **Sincronización asíncrona** | `sincronizarGenealogia()`, `sincronizarCertificados()`, `notificarCertificacion()` | No bloquea | Event-driven |
| **Circuit breakers** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | Previene cascading failures | Resilience4j |
| **Fallback a buffer local** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier | No bloquea | FallbackManager |
| **Crypto-shredding en background** | GestorDatosGeneticos | No bloquea | Job asíncrono para rotación de claves |

### 10.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Procesamiento de DNA** | Tiempo biológico de laboratorio | SLA con laboratorios + alertas de demora | Integration Lead |
| **Validación con WAHO** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Notificación SENASA** | Network I/O externo | Circuit breaker + fallback | Integration Lead |
| **Cálculo de endogamia** | Complejidad algorítmica O(V+E) | Algoritmo Wright optimizado + caching | Data Scientist |
| **Detección de ciclos** | Complejidad algorítmica O(V+E) | DFS optimizado + visited set | Architect |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Crypto-shredding** | Rotación de claves AES-256-GCM | Background job + key management | Security Lead |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Mensajes Regulatorios

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| `validateConsentimiento()` | GDPR Art. 9 | Consentimiento explícito para datos genéticos | ConsentimientoValidator con versionado |
| `validarAciclicidad()` | WAHO Stud Book Rules | Genealogía sin ciclos | ValidadorGenealogia con DFS |
| `validarExistenciaPadres()` | WAHO Stud Book Rules | Padres únicos y existentes | ValidadorGenealogia con BFS |
| `calcularCoeficiente()` | Wright's Coefficient | Cálculo de endogamia | CalculadorWright con algoritmo de Wright |
| `validarResultadosDNA()` | ISAG 2023 Panel | Estándares de marcadores genéticos | ISAGValidator con paneles validados |
| `validarPurezaRaza()` | WAHO Stud Book Rules | Reglas de pureza de raza | WAHOValidator con reglas cacheadas |
| `notificarCertificacion()` | SENASA Res. 211/2019 | Notificación de certificaciones | SENASANotifier con formato oficial |
| `convertirAFHIRGenomics()` | HL7 FHIR R4 Genomics | Intercambio de datos genómicos | FHIRConverter con recurso MolecularSequence |
| `logAuditEntry()` | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers en AuditTrailManager |
| `sealEvents()` | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive en SealingManager |
| `cryptoShredding()` | GDPR Art. 17 | Derecho al olvido | Rotación de claves + eliminación en GestorDatosGeneticos |

### 11.2. Mensajes Éticos

| Mensaje | Principio Ético | Implementación |
|---------|-----------------|----------------|
| `validateConsentimiento()` | Consent | Consentimiento explícito versionado |
| `logAuditEntry()` | Accountability | Audit trail inmutable |
| `notificarCertificacion()` | Transparency | Notificación a SENASA |
| `convertirAFHIRGenomics()` | Portability | Exportación en HL7 FHIR Genomics |
| `cryptoShredding()` | Right to Erasure | Eliminación criptográfica de datos genéticos |
| `calcularCoeficiente()` | Animal Welfare | Prevención de endogamia |
| `validarResultadosDNA()` | Scientific Integrity | Estándares ISAG + WAHO |

### 11.3. Compliance Checklist

| Requisito | Mensaje | Verificación |
|-----------|---------|--------------|
| **GDPR Art. 9: Protección datos genéticos** | `validateConsentimiento()`, `cryptoShredding()` | Legal audit |
| **GDPR Art. 7: Consentimiento informado** | `validateConsentimiento()` | Legal audit |
| **GDPR Art. 16: Rectificación** | `registrarGenealogia()` (corrección) | Legal audit |
| **GDPR Art. 17: Derecho al olvido** | `cryptoShredding()` | Legal audit |
| **GDPR Art. 20: Portabilidad** | `convertirAFHIRGenomics()` | Legal audit |
| **WAHO Stud Book Rules: Genealogía** | `validarAciclicidad()`, `validarExistenciaPadres()`, `validarPurezaRaza()` | Integration test |
| **ISAG 2023 Panel: Marcadores genéticos** | `validarResultadosDNA()` | Integration test |
| **HL7 FHIR R4 Genomics: Intercambio clínico** | `convertirAFHIRGenomics()` | Unit test |
| **SENASA Res. 211/2019: Certificación** | `notificarCertificacion()` | Integration test |
| **Trazabilidad completa** | `logAuditEntry()` | Compliance audit |
| **Ley 14.346: Trazabilidad histórica** | `logAuditEntry()`, `sealEvents()` | Legal audit |
| **RFC 3126: Long-Term Validation** | `sealEvents()` | Crypto audit |
| **RFC 3161: Timestamp** | `sealEvents()` | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | `validateConsentimiento()`, `logAuditEntry()` | External audit |
| **Wright's Coefficient: Endogamia** | `calcularCoeficiente()` | Unit test |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Mensaje | Origen |
|---------|--------|
| `registrarGenealogia()` | `03_Activity_Diagram.md` (Actividad: Registrar genealogía) |
| `validateConsentimiento()` | `01_Requirements_Specification.md` (RF-023, RF-024) |
| `validarAciclicidad()` | `01_Requirements_Specification.md` (RF-002) |
| `validarExistenciaPadres()` | `01_Requirements_Specification.md` (RF-002) |
| `calcularCoeficiente()` | `01_Requirements_Specification.md` (RF-013, RF-014) |
| `solicitarPruebaDNA()` | `01_Requirements_Specification.md` (RF-006) |
| `enviarMuestra()` | `01_Requirements_Specification.md` (RF-008) |
| `validarResultadosDNA()` | `01_Requirements_Specification.md` (RF-009) |
| `logAuditEntry()` | `01_Requirements_Specification.md` (RF-015, RF-016) |
| `publishEvents()` | `01_Requirements_Specification.md` (RF-015) |
| `sealEvents()` | `01_Requirements_Specification.md` (RF-018) |
| `sincronizarGenealogia()` | `01_Requirements_Specification.md` (RF-025) |
| `sincronizarCertificados()` | `01_Requirements_Specification.md` (RF-026) |
| `notificarCertificacion()` | `01_Requirements_Specification.md` (RF-028) |
| `convertirAFHIRGenomics()` | `01_Requirements_Specification.md` (RF-030) |
| `cryptoShredding()` | `01_Requirements_Specification.md` (RF-023, RF-024, GDPR Art. 17) |

### 12.2. Trazabilidad hacia Adelante

| Mensaje | Destino |
|---------|---------|
| `registrarGenealogia()` | `08_Final_Class_Design.md` (WebFormGenealogia, API) |
| `validateConsentimiento()` | `08_Final_Class_Design.md` (ConsentimientoValidator) |
| `validarAciclicidad()` | `08_Final_Class_Design.md` (ValidadorGenealogia) |
| `validarExistenciaPadres()` | `08_Final_Class_Design.md` (ValidadorGenealogia) |
| `calcularCoeficiente()` | `08_Final_Class_Design.md` (CalculadorWright) |
| `solicitarPruebaDNA()` | `08_Final_Class_Design.md` (GestorPruebasDNA) |
| `enviarMuestra()` | `08_Final_Class_Design.md` (LaboratorioIntegration) |
| `validarResultadosDNA()` | `08_Final_Class_Design.md` (ISAGValidator) |
| `logAuditEntry()` | `08_Final_Class_Design.md` (AuditTrailManager) |
| `publishEvents()` | `08_Final_Class_Design.md` (EventPublisher) |
| `sealEvents()` | `08_Final_Class_Design.md` (SealingManager) |
| `sincronizarGenealogia()` | `08_Final_Class_Design.md` (UMA15Integration) |
| `sincronizarCertificados()` | `08_Final_Class_Design.md` (UMA17Integration) |
| `notificarCertificacion()` | `08_Final_Class_Design.md` (SENASANotifier) |
| `convertirAFHIRGenomics()` | `08_Final_Class_Design.md` (FHIRConverter) |
| `cryptoShredding()` | `08_Final_Class_Design.md` (GestorDatosGeneticos) |

---

## 13. ADRs del Diagrama

### 13.1. ADR-SD-11-001: Orchestrator Pattern con GenealogiaCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de genealogía y DNA tiene múltiples operaciones (validación, certificación, sincronización, auditoría, sellado, cálculo de endogamia, exportación) con dependencias complejas, incluyendo integración con laboratorios, WAHO, ISAG, SENASA y HL7 FHIR.
- **Decisión**: Usar GenealogiaCoordinator como orchestrator central que coordina todas las operaciones en secuencia.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 13.2. ADR-SD-11-002: Secciones Críticas (`critical`) para Transacciones ACID

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de genealogía y el registro en audit trail requieren garantías fuertes de atomicidad, consistencia, aislamiento y durabilidad.
- **Decisión**: Usar fragmentos `critical` en el diagrama de secuencia para denotar secciones que no pueden ser interrumpidas y deben ejecutarse como una transacción ACID.
- **Consecuencias**:
  - ✅ Garantía de integridad de datos
  - ✅ Rollback automático en caso de fallo
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Posible bloqueo de recursos durante la transacción
  - ⚠️ Requiere manejo adecuado de timeouts
  - ⚠️ Necesita monitoreo de transacciones largas

### 13.3. ADR-SD-11-003: Fragmentos Paralelos (`par`) para Operaciones Independientes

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

### 13.4. ADR-SD-11-004: Fallbacks Graceful con Fragmentos `alt`

- **Estado**: ✅ Accepted
- **Contexto:** UC11 tiene 4 fallbacks específicos: Laboratorio asíncrono, WAHO asíncrono, ISAG asíncrono, SENASA asíncrono.
- **Decisión**: Modelar fallbacks como fragmentos `alt` en el diagrama de secuencia para mostrar claramente el flujo alternativo cuando el servicio principal no está disponible.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoring de uso de fallbacks

### 13.5. ADR-SD-11-005: Bucles (`loop`) para Reintentos con Exponential Backoff

- **Estado**: ✅ Accepted
- **Contexto:** Los reintentos de operaciones fallidas (Laboratorio, WAHO, ISAG, SENASA, KIZUSHI) requieren backoff exponencial para evitar saturar los servicios.
- **Decisión**: Usar fragmentos `loop` en el diagrama de secuencia para modelar el procesamiento iterativo de reintentos con backoff.
- **Consecuencias**:
  - ✅ Control de uso de recursos
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere CheckpointManager
  - ⚠️ Complejidad de manejo de reintentos fallidos
  - ⚠️ Necesita monitoring de reintentos

### 13.6. ADR-SD-11-006: Mensajes Asíncronos para Eventos y Sincronización

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio y las sincronizaciones con UMA-15/17/SENASA no deben bloquear el flujo principal de registro de genealogía.
- **Decisión**: Usar mensajes asíncronos (flecha abierta) para `publishEvents()`, `sincronizarGenealogia()`, `sincronizarCertificados()` y `notificarCertificacion()`.
- **Consecuencias**:
  - ✅ No bloquea el flujo principal
  - ✅ Mejor performance percibida
  - ✅ Resiliencia ante fallos de consumidores
  - ⚠️ Requiere manejo de mensajes perdidos (DLQ)
  - ⚠️ Complejidad de debugging de flujos asíncronos
  - ⚠️ Necesita monitoring de colas

### 13.7. ADR-SD-11-007: Cifrado de Datos Genéticos con AES-256-GCM y Crypto-Shredding

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos son sensibles (GDPR Art. 9) y requieren protección especial tanto en reposo como en tránsito, con capacidad de eliminación criptográfica.
- **Decisión**: Modelar un mensaje específico `cryptoShredding()` en el diagrama de secuencia que ejecuta rotación de claves y eliminación de datos descifrables.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 9 y Art. 17
  - ✅ Protección de datos genéticos sensibles
  - ✅ Control granular del propietario
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management estricto
  - ⚠️ Necesita validación de eliminación completa

### 13.8. ADR-SD-11-008: Validación de Consistencia Genealógica en Secuencia

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de aciclicidad, existencia de padres y cálculo de endogamia son independientes pero proporcionan feedback específico al usuario.
- **Decisión**: Ejecutar validaciones en secuencia (no en paralelo) para proporcionar feedback específico sobre la primera regla violada.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ✅ Cumplimiento de UX best practices
  - ⚠️ Latencia ligeramente mayor (~350ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones
  - ⚠️ Necesita documentación clara de orden

### 13.9. ADR-SD-11-009: Integración Asíncrona con Laboratorios de DNA

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de laboratorios de DNA pueden ser lentas (24-48h) o no estar disponibles, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Modelar la integración con laboratorios como mensajes síncronos con timeout (5000ms), seguidos de un flujo alternativo asíncrono con reintentos programados.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de laboratorios
  - ✅ Trazabilidad completa de reintentos
  - ⚠️ Estado intermedio "EnProcesamiento" que debe gestionarse
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Necesita monitoring de jobs

### 13.10. ADR-SD-11-010: Reconciliación Periódica con Sistemas Externos

- **Estado**: ✅ Accepted
- **Contexto:** Los datos locales pueden divergir de los datos en laboratorios, WAHO y SENASA, requiriendo reconciliación periódica.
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
| **RISK-SD-11-001** | Laboratorios/WAHO/ISAG/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks asíncronos + job de reintento | Integration Lead |
| **RISK-SD-11-002** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-SD-11-003** | Panel ISAG desactualizado | 3 | 3 | 9 | Proceso de actualización periódica + alertas | Data Architect |
| **RISK-SD-11-004** | Intento de fraude con manipulación de genealogía | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-SD-11-005** | Race condition en registro de genealogía concurrente | 3 | 4 | 12 | Optimistic locking + distributed locks | Architect |
| **RISK-SD-11-006** | Timeout de integración con laboratorios | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-SD-11-007** | Pérdida de prueba de DNA en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-SD-11-008** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-SD-11-009** | Inconsistencia entre genealogía y resultados de DNA | 3 | 4 | 12 | Validación de consistencia + alertas | QA Lead |
| **RISK-SD-11-010** | Bypass de firma digital | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-SD-11-011** | Error en cálculo de coeficiente de endogamia | 2 | 4 | 8 | Validación con genetistas + algoritmo de Wright | Data Scientist |
| **RISK-SD-11-012** | Falsos positivos en detección de endogamia | 3 | 3 | 9 | Umbrales configurables + validación genetista | Data Scientist |
| **RISK-SD-11-013** | Performance degradada con genealogías profundas | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-SD-11-014** | Incompatibilidad con HL7 FHIR Genomics | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-SD-11-015** | Laboratorio no certificado procesa muestra | 2 | 4 | 8 | Validación de certificación de laboratorio | QA Lead |
| **RISK-SD-11-016** | Consentimiento no válido para prueba de DNA | 3 | 4 | 12 | Consentimiento explícito versionado + validación | Legal Counsel |
| **RISK-SD-11-017** | Fuga de datos genéticos | 1 | 5 | 5 | Cifrado AES-256-GCM + RLS + GDPR Art. 9 | Security Lead |
| **RISK-SD-11-018** | Genealogía con ciclos no detectada | 2 | 4 | 8 | Validación de aciclicidad + constraint UNIQUE | DBA Lead |
| **RISK-SD-11-019** | Reglas de WAHO cambian sin aviso | 3 | 3 | 9 | Monitoreo de cambios + actualización de reglas | Integration Lead |
| **RISK-SD-11-020** | Crypto-shredding no elimina todos los datos | 1 | 5 | 5 | Validación de eliminación completa + audit trail | Security Lead |

---

## 15. Evolución hacia el Final Class Design

### 15.1. Mapeo de Mensajes a Métodos de Clase

| Mensaje en Secuencia | Clase Destino | Método Destino |
|----------------------|---------------|----------------|
| `registrarGenealogia()` | `WebFormGenealogiaController` | `registrarGenealogia()` |
| `POST /v1/genealogias` | `GenealogiaAPI` | `registrarGenealogia()` |
| `registrarGenealogia()` | `GenealogiaCoordinator` | `registrarGenealogia()` |
| `validateConsentimiento()` | `ConsentimientoValidator` | `validateConsentimiento()` |
| `validarAciclicidad()` | `ValidadorGenealogia` | `validarAciclicidad()` |
| `validarExistenciaPadres()` | `ValidadorGenealogia` | `validarExistenciaPadres()` |
| `calcularCoeficiente()` | `CalculadorWright` | `calcularCoeficiente()` |
| `solicitarPruebaDNA()` | `GestorPruebasDNA` | `solicitarPruebaDNA()` |
| `enviarMuestra()` | `LaboratorioIntegration` | `enviarMuestra()` |
| `validarResultadosDNA()` | `ISAGValidator` | `validarResultadosDNA()` |
| `logAuditEntry()` | `AuditTrailManager` | `logAuditEntry()` |
| `publishEvents()` | `EventPublisher` | `publishEvents()` |
| `sealEvents()` | `SealingManager` | `sealEvents()` |
| `sincronizarGenealogia()` | `UMA15Integration` | `sincronizarGenealogia()` |
| `sincronizarCertificados()` | `UMA17Integration` | `sincronizarCertificados()` |
| `notificarCertificacion()` | `SENASANotifier` | `notificarCertificacion()` |
| `convertirAFHIRGenomics()` | `FHIRConverter` | `convertirAFHIRGenomics()` |
| `cryptoShredding()` | `GestorDatosGeneticos` | `cryptoShredding()` |

### 15.2. Mapeo de Entidades a Clases

| Entidad en Secuencia | Clase Destino |
|----------------------|---------------|
| `Genealogia` | `Genealogia` (Aggregate Root) |
| `PruebaDNA` | `PruebaDNA` (Entity) |
| `CertificadoDNA` | `CertificadoDNA` (Entity) |
| `ConsentimientoDNA` | `ConsentimientoDNA` (Entity) |
| `LaboratorioDNA` | `LaboratorioDNA` (Entity) |
| `MarcadorGenetico` | `MarcadorGenetico` (Entity) |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-11) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-11) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-11) | Estados gestionados por los componentes |
| `06_Robustness_Diagram.md` (UMA-11) | Componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en datos genéticos (GDPR Art. 9) |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISAG, SENASA, GDPR Art. 9) |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación genealogía-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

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
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del Diagrama de Secuencia con 1 diagrama principal, 5 diagramas alternativos, 5 diagramas de excepción, descripción detallada de mensajes, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 20 riesgos |

---

## 18. Anexos

- **Anexo A:** Diagrama de Secuencia Principal en Mermaid (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en Mermaid (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en Mermaid (source code)
- **Anexo D:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo E:** Mapeo de Mensajes a Métodos de Clase (CSV)
- **Anexo F:** Performance Timelines por Mensaje
- **Anexo G:** Regulatory Compliance Checklist (WAHO, ISAG, SENASA, GDPR Art. 9, HL7 FHIR)
- **Anexo H:** Ethics Compliance Checklist (GDPR Art. 9, 7, 16, 17, 20)
- **Anexo I:** UML 2.5 Sequence Diagram Specification
- **Anexo J:** ICONIX Process Documentation
- **Anexo K:** HL7 FHIR R4 Genomics Specification
- **Anexo L:** ISAG 2023 Panel Specification
- **Anexo M:** WAHO Stud Book Rules
- **Anexo N:** GDPR Art. 9 Implementation Guide
- **Anexo O:** GDPR Art. 7, 16, 17, 20 Implementation Guide
- **Anexo P:** ISO 11784/11785 Standard
- **Anexo Q:** UELN Standard (WAHO)
- **Anexo R:** SENASA Resolución 211/2019
- **Anexo S:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo T:** RFC 3126 - Long-Term Validation
- **Anexo U:** RFC 3161 - Timestamps
- **Anexo V:** Wright's Coefficient of Inbreeding
- **Anexo W:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo X:** Lista de Laboratorios de DNA Certificados
- **Anexo Y:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo Z:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo AA:** Umbrales Configurables para Alertas de Endogamia
- **Anexo AB:** Matriz de Consanguinidad Permitida por Raza
- **Anexo AC:** Procedimiento de Firma Digital para Veterinarios y Genetistas
- **Anexo AD:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo AE:** Procedimiento de Certificación de Pureza de Raza
- **Anexo AF:** Procedimiento de Cálculo de Coeficiente de Endogamia
- **Anexo AG:** Procedimiento de Validación de Parentesco con DNA
- **Anexo AH:** Procedimiento de Sincronización con UMA-06/15/17
- **Anexo AI:** Procedimiento de Notificación a SENASA
- **Anexo AJ:** Procedimiento de Validación con WAHO Stud Book
- **Anexo AK:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo AL:** Procedimiento de Fallback y Reconciliación
- **Anexo AM:** Procedimiento de Exportación de Documentación en HL7 FHIR Genomics
- **Anexo AN:** Procedimiento de Recuperación ante Fallos
- **Anexo AO:** Procedimiento de Auditoría de Integridad de Genealogía

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón de las interacciones dinámicas de la gestión de genealogía y certificación genética en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⏱️ Este documento contiene el diagrama de secuencia del UC UMA-11. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y desarrolladores.</i>
</div>