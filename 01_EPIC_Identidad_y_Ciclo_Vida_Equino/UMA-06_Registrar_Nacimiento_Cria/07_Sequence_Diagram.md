# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Secuencia](#3-principios-de-diseño-del-diagrama-de-secuencia)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Diagrama de Secuencia Principal: Registro Completo de Nacimiento](#5-diagrama-de-secuencia-principal-registro-completo-de-nacimiento)
- [6. Diagrama de Secuencia Principal: Verificación DNA Opcional](#6-diagrama-de-secuencia-principal-verificación-dna-opcional)
- [7. Diagramas de Secuencia de Flujos Alternativos](#7-diagramas-de-secuencia-de-flujos-alternativos)
- [8. Diagramas de Secuencia de Flujos de Excepción](#8-diagramas-de-secuencia-de-flujos-de-excepción)
- [9. Descripción Detallada de Mensajes](#9-descripción-detallada-de-mensajes)
- [10. Matriz de Mensajes vs. Requisitos](#10-matriz-de-mensajes-vs-requisitos)
- [11. Matriz de Mensajes vs. Actividades](#11-matriz-de-mensajes-vs-actividades)
- [12. Matriz de Mensajes vs. Estados](#12-matriz-de-mensajes-vs-estados)
- [13. Consideraciones de Concurrencia](#13-consideraciones-de-concurrencia)
- [14. Consideraciones de Performance](#14-consideraciones-de-performance)
- [15. Consideraciones de Seguridad y Privacidad](#15-consideraciones-de-seguridad-y-privacidad)
- [16. Consideraciones Regulatorias, de Compliance y Éticas](#16-consideraciones-regulatorias-de-compliance-y-éticas)
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs del Diagrama](#18-adrs-del-diagrama)
- [19. Riesgos Específicos](#19-riesgos-específicos)
- [20. Evolución hacia el Final Class Design](#20-evolución-hacia-el-final-class-design)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Sequence Diagram** modela formalmente las **interacciones dinámicas entre objetos** del caso de uso **UMA-06: Registrar Nacimiento** a lo largo del tiempo, utilizando el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (alt, loop, par, break, critical, opt), los **timelines de performance** y las **secuencias de mensajes** para todos los flujos principales, alternativos y de excepción, con énfasis en las particularidades únicas de este UC:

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
- **Protección especial** para datos DNA (GDPR Art. 9) con ZKP
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los 64 componentes BCE interactúan en el tiempo
2. **Documentar mensajes**: Especificar nombre, parámetros, retorno y tipo (sync/async) de cada mensaje
3. **Modelar fragmentos de interacción**: alt (alternativas), loop (bucles), par (paralelo), break (excepción), critical (región crítica), opt (opcional)
4. **Validar arquitectura**: Verificar que los componentes del Robustness Diagram pueden cumplir todos los flujos
5. **Servir de base**: Para el diseño final de clases y la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Identificar bottlenecks**: Puntos de alta latencia o complejidad
8. **Documentar concurrencia**: Mensajes paralelos y sincronización
9. **Especificar performance**: Timings y SLAs por mensaje
10. **Servir como contrato**: Entre frontend, backend, legal, compliance y ética
11. **Modelar integración regulatoria**: Con stud books, SENASA, laboratorios DNA
12. **Modelar protección de datos DNA**: GDPR Art. 9 con ZKP y cifrado

### 1.3. Alcance

Este documento cubre:

- ✅ **8 diagramas de secuencia principales** (registro completo, verificación DNA, fallback validación manual, certificado temporal, notificación diferida, integración UMA-05, integración UMA-11, protección DNA)
- ✅ **6 diagramas de secuencia de flujos alternativos** (validación genealógica pendiente, DNA no solicitado, certificado permanente tras temporal, reintentos programados, validación manual completada, notificación diferida ejecutada)
- ✅ **16 diagramas de secuencia de flujos de excepción**
- ✅ **200+ mensajes** documentados con nombre, parámetros, retorno y tipo
- ✅ **40 fragmentos de interacción** (alt, loop, par, break, critical, opt)
- ✅ **65+ lifelines** (actores, boundaries, controls, entities, sistemas externos)
- ✅ **3 matrices de trazabilidad** (mensajes vs. requisitos, actividades, estados)
- ✅ **Consideraciones de concurrencia** con mensajes paralelos
- ✅ **Consideraciones de performance** con timings por mensaje
- ✅ **Consideraciones de seguridad y privacidad** por mensaje
- ✅ **Consideraciones regulatorias, de compliance y éticas** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9)
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **12 riesgos** específicos
- ✅ **Evolución** hacia el Final Class Design

### 1.4. No Alcance

- ❌ Implementación de código (→ repositorio de código)
- ❌ Diagrama de comunicación (→ opcional, no requerido)
- ❌ Diagrama de timing (→ opcional, no requerido)
- ❌ Diagrama de interacción general (→ cubierto por Activity Diagram)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-06) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | **Refina**: actividades en mensajes secuenciales |
| `04_Initial_Domain_Model.md` (UMA-06) | **Complementa**: entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-06) | **Complementa**: estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-06) | **Refina**: componentes BCE en lifelines |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/11) | **Integración bidireccional**: validación padres, detección duplicados, genealogía |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 9) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC06 |
|----------|--------------|-------------|
| **Lifeline** | Línea punteada vertical | Representa un objeto/actor en el tiempo |
| **Activation Bar** | Rectángulo delgado en lifeline | Período de actividad del objeto |
| **Message (Sync)** | Línea sólida con flecha cerrada | Llamada síncrona con espera de respuesta |
| **Message (Async)** | Línea sólida con flecha abierta | Llamada asíncrona sin espera |
| **Reply Message** | Línea punteada con flecha abierta | Respuesta a un mensaje síncrono |
| **Create Message** | Línea con flecha abierta a objeto | Creación de nuevo objeto |
| **Destroy Message** | Línea con X en objeto | Destrucción de objeto |
| **Self Message** | Línea que vuelve al mismo objeto | Llamada interna |
| **Fragment (alt)** | Rectángulo con [condición] | Comportamiento alternativo |
| **Fragment (loop)** | Rectángulo con [condición de bucle] | Comportamiento repetitivo |
| **Fragment (par)** | Rectángulo con líneas punteadas | Comportamiento paralelo |
| **Fragment (break)** | Rectángulo con [condición de ruptura] | Excepción que rompe el flujo |
| **Fragment (critical)** | Rectángulo con región crítica | Transacción atómica |
| **Fragment (opt)** | Rectángulo con [condición opcional] | Comportamiento opcional |
| **Fragment (ref)** | Rectángulo con referencia | Referencia a otro diagrama |
| **Note** | Rectángulo con esquina doblada | Anotación adicional |
| **Constraint** | Texto entre llaves {} | Restricción de tiempo o condición |

### 2.2. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Lifeline Actor** | `:ActorName` | `:Coordinador` |
| **Lifeline Boundary** | `:BoundaryName` | `:WebForm` |
| **Lifeline Control** | `:ControlName` | `:NacRegCoord` |
| **Lifeline Entity** | `:EntityName` | `:Nacimiento` |
| **Lifeline System** | `:SystemName` | `:SENASA` |
| **Message Sync** | `methodName(param): returnType` | `registrarNacimiento(datos): Result<Nacimiento>` |
| **Message Async** | `methodName(param)` | `notifyStakeholders(event)` |
| **Fragment alt** | `[condition]` | `[stud book disponible]` |
| **Fragment loop** | `[condition, min..max]` | `[reintento, 1..3]` |
| **Fragment par** | `parallel` | — |
| **Timing** | `{time constraint}` | `{< 500ms}` |

### 2.3. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **SD1** | **Complete** | Todos los flujos documentados |
| **SD2** | **Consistent** | Notación UML estándar |
| **SD3** | **Traceable** | Cada mensaje trazable a requisitos |
| **SD4** | **Performant** | Timings y SLAs documentados |
| **SD5** | **Secure** | Consideraciones de seguridad por mensaje |
| **SD6** | **Readable** | Diagramas legibles y bien organizados |
| **SD7** | **Maintainable** | Fácil de actualizar |
| **SD8** | **Testable** | Mensajes verificables con tests |
| **SD9** | **Implementable** | Mapeable directamente a código |
| **SD10** | **Validated** | Validado con stakeholders |
| **SD11** | **Genealogy-Aware** | Flujos genealógicos modelados explícitamente |
| **SD12** | **Certification-Aware** | Flujos de certificación modelados |
| **SD13** | **Regulatory-Aware** | Integración regulatoria modelada |
| **SD14** | **Privacy-Aware** | Protección de datos DNA (GDPR Art. 9) |
| **SD15** | **Graceful Fallback** | Fallbacks modelados explícitamente |
| **SD16** | **Bidirectional Integration** | Integración con UMA-05 y UMA-11 |
| **SD17** | **DNA Verification** | Verificación opcional modelada |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Reglas de Construcción

| Regla | Descripción | Aplicación en UC06 |
|-------|-------------|-------------------|
| **R1** | Cada mensaje debe tener nombre único | MSG-001 a MSG-200+ |
| **R2** | Mensajes síncronos deben tener respuesta | `registrarNacimiento` → `Result<Nacimiento>` |
| **R3** | Mensajes asíncronos no tienen respuesta | `notifyStakeholders` |
| **R4** | Fragmentos deben tener condiciones claras | `[stud book disponible]` |
| **R5** | Lifelines deben representar componentes reales | NacRegCoord, StudBookVal, etc. |
| **R6** | Activation bars deben mostrar duración | `{< 500ms}` |
| **R7** | Self messages para lógica interna | `coordinator.validate()` |
| **R8** | Create/Destroy para ciclo de vida | `new Nacimiento()`, `softDelete` |
| **R9** | Notes para contexto adicional | SLA, RF, RNF, REG, ETH references |
| **R10** | Constraints para timing | `{< 2000ms total}` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor Primario | Coordinador, Veterinario, Propietario |
| **🟢 Verde** | Boundary | WebForm, API Endpoint |
| **🟠 Naranja** | Control | NacRegCoord, Validators, Managers |
| **🟣 Morado** | Entity | Equino, Nacimiento, Certificado, etc. |
| **⚫ Negro** | Sistema Externo | SHUGO, KIZUSHI, SENASA, Stud Books |
| **🔴 Rojo** | Mensaje de Error | Excepciones, fallos |
| **🟡 Amarillo** | Mensaje Asíncrono | Events, notifications |
| **🟤 Marrón** | DNA Component | DNAVerificationService, DNALab |
| **🟤 Gris** | Certification Component | CertificateIssuer, SealingManager |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye:

```
MSG-XXX: methodName(param): returnType
{SLA: <Xms} {p50: Yms} {p95: Zms}
[RF-XXX] [RNF-XXX] [REG: Ley/Resolución] [ETH: GDPR Art. 9]
```

**Ejemplo:**

```
MSG-045: validateWithStudBook(nacimiento): Result<ValidacionGenealogica>
{SLA: <2000ms} {p50: 1000ms} {p95: 1800ms}
[RF-021] [RNF-004] [REG: UELN Standard]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Sequence Diagram en el Flujo de Diseño

```plantuml
@startuml Design_Process_Sequence
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Diseno - Posicion del Sequence Diagram

rectangle "📋 Análisis" {
    rectangle "Requirements" as Req
    rectangle "Use Case" as UC
    rectangle "Activity" as Act
}

rectangle "🏗️ Diseño Estático" {
    rectangle "Domain Model" as DM
    rectangle "State Machine" as SM
    rectangle "Robustness (BCE)" as RD
}

rectangle "🏗️ Diseño Dinámico" {
    rectangle "Sequence Diagram" as SD
    rectangle "Communication Diagram" as CD
    rectangle "Timing Diagram" as TD
}

rectangle "⚙️ Implementación" {
    rectangle "Class Design" as CD2
    rectangle "Code" as Code
    rectangle "Tests" as Tests
}

Req --> UC
UC --> Act
Act --> DM
DM --> SM
SM --> RD
RD --> SD
SD --> CD2
CD2 --> Code
Code --> Tests

note right of SD
  **ESTE DOCUMENTO:**
  Puente entre diseño
  estático (BCE) y
  diseño final (Clases)
end note

@enduml

```

### 4.2. Evolución desde el Robustness Diagram

| Componente BCE | Lifeline en Sequence Diagram | Mensajes Típicos |
|----------------|------------------------------|------------------|
| **Coordinador** | `:Coordinador` | `solicitarRegistroNacimiento()`, `recibirConfirmacion()` |
| **Veterinario** | `:Veterinario` | `solicitarVerificacionDNA()`, `cargarResultadoDNA()` |
| **Propietario** | `:Propietario` | `solicitarCertificado()`, `consultarGenealogia()` |
| **WebForm** | `:WebForm` | `submitRegistro()`, `showResult()` |
| **API Endpoint** | `:API_Endpoint` | `POST/GET/PATCH/DELETE /v1/nacimientos/*`, `return 200/201/409` |
| **NacimientoRegistrationCoordinator** | `:NacRegCoord` | `registrarNacimiento()`, `emitirCertificado()`, `validarGenealogia()` |
| **AuthenticationValidator** | `:AuthVal` | `validateToken()` |
| **AuthorizationValidator** | `:AuthzVal` | `checkPermission()` |
| **ParentValidator** | `:ParentVal` | `validateParents()` |
| **CompatibilityValidator** | `:CompatVal` | `validateCompatibility()` |
| **UELNGenerator** | `:UELNGen` | `generateUELN()` |
| **CodigoCasoGenerator** | `:CodigoGen` | `generateCodigoCaso()` |
| **StudBookValidator** | `:StudBookVal` | `validateWithStudBook()` |
| **DNAVerificationService** | `:DNAVerif` | `requestVerification()`, `processResult()` |
| **CertificateIssuer** | `:CertIssuer` | `issueCertificate()`, `issueTemporaryCertificate()` |
| **GenealogyService** | `:GenealogySvc` | `registerGenealogy()` |
| **UMA05Integration** | `:UMA05Int` | `detectDuplicates()` |
| **UMA11Integration** | `:UMA11Int` | `registerInUMA11()` |
| **FallbackManager** | `:FallbackMgr` | `handleStudBookFallback()`, `handleSENASAFallback()` |
| **NotificationService** | `:NotifSvc` | `notifySENASA()`, `notifyStudBooks()` |
| **AuditTrailManager** | `:AuditMgr` | `logAuditEntry()` |
| **PersistenceManager** | `:PersistMgr` | `persistData()` |
| **EventPublisher** | `:EventPub` | `publishEvent()` |
| **SealingManager** | `:SealMgr` | `sealEvent()` |
| **StakeholderNotifier** | `:StakeNotif` | `notifyStakeholders()` |
| **PhotoEncryptionService** | `:PhotoEnc` | `encryptPhoto()` |
| **DNADataEncryption** | `:DNAEnc` | `encryptDNAData()` |
| **JobSchedulerService** | `:JobSvc` | `scheduleRetryJob()` |
| **ConsentValidator** | `:ConsentVal` | `validateConsent()` |
| **ZKPGenerator** | `:ZKPGen` | `generateZKPProof()` |
| **Equino** | `:Equino` | `load()`, `registrarNacimiento()` |
| **Nacimiento** | `:Nacimiento` | `crear()`, `actualizarEstado()` |
| **CertificadoNacimiento** | `:Certificado` | `emitir()`, `sellar()` |
| **ValidacionGenealogica** | `:ValGen` | `validar()`, `marcarPendienteManual()` |
| **VerificacionDNA** | `:VerifDNA` | `registrarResultado()` |
| **Genealogia** | `:Genealogia` | `registrar()` |
| **SHUGO IAM** | `:SHUGO_IAM` | `introspectToken()`, `evaluatePolicies()` |
| **KIZUSHI** | `:KIZUSHI` | `sealEvent()`, `logAudit()` |
| **HITO** | `:HITO` | `validateEquino()` |
| **NOTIFY** | `:NOTIFY` | `notifyStakeholders()` |
| **UMA-05** | `:UMA05` | `detectarDuplicados()` |
| **UMA-11** | `:UMA11` | `registrarGenealogia()` |
| **SENASA** | `:SENASA` | `notificarNacimiento()` |
| **Stud Books** | `:StudBooks` | `validarGenealogia()` |
| **Laboratorio DNA** | `:DNALab` | `processSamples()` |
| **Kafka** | `:Kafka` | `publish(topic, event)` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Lifelines** | 23 | 33 | 40+ | 55+ | 65+ | **65+** (+ StudBookValidator, DNAVerificationService, CertificateIssuer, GenealogyService, UMA05Integration, UMA11Integration, FallbackManager, NotificationService, ConsentValidator, ZKPGenerator) |
| **Mensajes** | 60+ | 98+ | 124+ | 150+ | 180+ | **200+** |
| **Fragmentos** | 15 | 20 | 25+ | 30+ | 35+ | **40+** |
| **Flujos principales** | 1 | 1 | 1 | 6 | 8 | **8** (uno por cada operación clave) |
| **Flujos alternativos** | 6 | 8 | 6 | 6 | 6 | **6** |
| **Flujos de excepción** | 19 | 22 | 17 | 16 | 16 | **16** |
| **Genealogy messages** | 0 | 0 | 0 | 0 | 0 | **15+** |
| **Certification messages** | 0 | 0 | 0 | 0 | 0 | **12+** |
| **DNA messages** | 0 | 0 | 0 | 0 | 0 | **10+** |
| **Regulatory messages** | 0 | 0 | 15+ | 18+ | 20+ | **25+** |
| **Fallback messages** | 0 | 0 | 8+ | 10+ | 10+ | **12+** |
| **Integration messages** | 0 | 0 | 8+ | 10+ | 12+ | **15+** |
| **Privacy messages** | 0 | 0 | 5+ | 5+ | 8+ | **10+** |
| **ADRs** | 5 | 10 | 10 | 10 | 10 | **10** |
| **Riesgos** | 5 | 10 | 10 | 10 | 10 | **12** |

---

## 5. Diagrama de Secuencia Principal: Registro Completo de Nacimiento

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC06_Sequence_Diagram_RegistroCompleto
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam sequenceArrowThickness 2
skinparam sequenceParticipantBackgroundColor #E3F2FD
skinparam sequenceParticipantBorderColor #1976D2
skinparam sequenceLifeLineBorderColor #424242
skinparam sequenceGroupBackgroundColor #FFF3E0
skinparam sequenceGroupBorderColor #F57C00

title Diagrama de Secuencia Principal — UC06: Registro Completo de Nacimiento (疾風)

actor "Coordinador" as Coord #1976D2
participant "WebForm\n(B-001)" as WebForm #1976D2
participant "API Endpoint\n(B-002)" as API #1976D2
participant "Nacimiento\nRegistration\nCoordinator (C-001)" as NacRegCoord #388E3C
participant "Authentication\nValidator (C-002)" as AuthVal #388E3C
participant "SHUGO IAM\n(A-005)" as SHUGO #757575
participant "Authorization\nValidator (C-003)" as AuthzVal #388E3C
participant "Parent\nValidator (C-004)" as ParentVal #388E3C
participant "HITO\n(A-006)" as HITO #757575
participant "Compatibility\nValidator (C-005)" as CompatVal #388E3C
participant "UMA-05\nIntegration (C-013)" as UMA05Int #388E3C
participant "UMA-05\n(A-008)" as UMA05 #757575
participant "UELN\nGenerator (C-006)" as UELNGen #388E3C
participant "CodigoCaso\nGenerator (C-007)" as CodigoGen #388E3C
participant "Persistence\nManager (C-018)" as PersistMgr #388E3C
participant "Nacimiento\n(E-002)" as Nacimiento #F57C00
participant "UMA-11\nIntegration (C-014)" as UMA11Int #388E3C
participant "UMA-11\n(A-009)" as UMA11 #757575
participant "StudBook\nValidator (C-008)" as StudBookVal #D32F2F
participant "Stud Books\n(A-011)" as StudBooks #795548
participant "Certificate\nIssuer (C-011)" as CertIssuer #F57C00
participant "Sealing\nManager (C-020)" as SealMgr #388E3C
participant "KIZUSHI\n(A-004)" as KIZUSHI #757575
participant "Stakeholder\nNotifier (C-021)" as StakeNotif #388E3C
participant "NOTIFY\n(A-007)" as NOTIFY #757575
participant "SENASA\n(A-010)" as SENASA #795548
participant "Event\nPublisher (C-019)" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "Audit Trail\nManager (C-017)" as AuditMgr #388E3C

Coord -> WebForm : MSG-001: solicitarRegistroNacimiento(datos)\n{< 100ms}
activate WebForm
WebForm -> API : MSG-002: POST /v1/nacimientos/registrar\n{body: RegistrarNacimientoCommand}\n{< 500ms}
activate API
API -> NacRegCoord : MSG-003: registrarNacimiento(command, actor)\n{< 3500ms total}
activate NacRegCoord

== Autenticación y Autorización ==
NacRegCoord -> AuthVal : MSG-004: validateToken(token)\n{SLA: <50ms}
activate AuthVal
AuthVal -> SHUGO : MSG-005: introspectToken(token)\n{OIDC}
activate SHUGO
SHUGO --> AuthVal : MSG-006: return Claims\n{sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> NacRegCoord : MSG-007: return Result<Claims>\n{[token válido]}
deactivate AuthVal

NacRegCoord -> AuthzVal : MSG-008: checkPermission(claims, "uma:nacimiento:register")\n{SLA: <50ms}
activate AuthzVal
AuthzVal -> SHUGO : MSG-009: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal : MSG-010: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> NacRegCoord : MSG-011: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Padres ==
NacRegCoord -> ParentVal : MSG-012: validateParents(madreId, padreId)\n{SLA: <100ms}
activate ParentVal

par Validación en Paralelo
    ParentVal -> HITO : MSG-013: validateEquino(madreId)\n{REST}
    activate HITO
    HITO --> ParentVal : MSG-014: return Equino\n{madre}
    deactivate HITO
else
    ParentVal -> HITO : MSG-015: validateEquino(padreId)\n{REST}
    activate HITO
    HITO --> ParentVal : MSG-016: return Equino\n{padre}
    deactivate HITO
end

ParentVal --> NacRegCoord : MSG-017: return Result<void>\n{[padres válidos]}
deactivate ParentVal

== Validación de Compatibilidad ==
NacRegCoord -> CompatVal : MSG-018: validateCompatibility(madre, padre)\n{SLA: <50ms}
activate CompatVal
CompatVal --> NacRegCoord : MSG-019: return Result<void>\n{[compatibles]}
deactivate CompatVal

== Detección de Duplicados ==
NacRegCoord -> UMA05Int : MSG-020: detectDuplicates(datos)\n{SLA: <1000ms}
activate UMA05Int
UMA05Int -> UMA05 : MSG-021: detectarDuplicados(datos)\n{Event-driven}
activate UMA05
UMA05 --> UMA05Int : MSG-022: return Result<void>\n{[sin duplicados]}
deactivate UMA05
UMA05Int --> NacRegCoord : MSG-023: return Result<void>\n{[sin duplicados]}
deactivate UMA05Int

== Generación de Identificadores ==
NacRegCoord -> UELNGen : MSG-024: generateUELN()\n{SLA: <50ms}
activate UELNGen
UELNGen --> NacRegCoord : MSG-025: return UELNProvisional\n{ARG-2026-000123}
deactivate UELNGen

NacRegCoord -> CodigoGen : MSG-026: generateCodigoCaso()\n{SLA: <50ms}
activate CodigoGen
CodigoGen --> NacRegCoord : MSG-027: return CodigoCaso\n{NAC-2026-000456}
deactivate CodigoGen

== Creación de Registro ==
NacRegCoord -> PersistMgr : MSG-028: persistData(nacimiento)\n{SLA: <80ms}
activate PersistMgr

critical Transacción ACID
    PersistMgr -> Nacimiento : MSG-029: save()\n{Entity}
    activate Nacimiento
    Nacimiento --> PersistMgr : MSG-030: return Nacimiento\n{guardado}
    deactivate Nacimiento
end

PersistMgr --> NacRegCoord : MSG-031: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Registro de Genealogía ==
NacRegCoord -> UMA11Int : MSG-032: registerGenealogy(nacimiento)\n{SLA: <500ms}
activate UMA11Int
UMA11Int -> UMA11 : MSG-033: registrarGenealogia(datos)\n{Event-driven}
activate UMA11
UMA11 --> UMA11Int : MSG-034: return Result<void>\n{[genealogía registrada]}
deactivate UMA11
UMA11Int --> NacRegCoord : MSG-035: return Result<void>\n{[genealogía registrada]}
deactivate UMA11Int

== Validación con Stud Book ==
NacRegCoord -> StudBookVal : MSG-036: validateWithStudBook(nacimiento)\n{SLA: <2000ms}
activate StudBookVal
StudBookVal -> StudBooks : MSG-037: validarGenealogia(datos)\n{REST, timeout 2s}
activate StudBooks
StudBooks --> StudBookVal : MSG-038: return ValidationResult\n{pureza: true, lineas: [...]}
deactivate StudBooks
StudBookVal --> NacRegCoord : MSG-039: return Result<ValidacionGenealogica>\n{[validación exitosa]}
deactivate StudBookVal

== Emisión de Certificado ==
NacRegCoord -> CertIssuer : MSG-040: issueCertificate(nacimiento)\n{SLA: <1000ms}
activate CertIssuer
CertIssuer --> NacRegCoord : MSG-041: return Result<CertificadoNacimiento>\n{[certificado emitido]}
deactivate CertIssuer

== Sellado con PQC + LTV ==
NacRegCoord -> SealMgr : MSG-042: sealEvents(events)\n{SLA: <500ms}
activate SealMgr

par Sellado Criptográfico en Paralelo
    SealMgr -> SealMgr : MSG-043: calculateSHA512(event)\n{< 10ms}
else
    SealMgr -> SealMgr : MSG-044: signWithEd25519(hash)\n{< 5ms}
else
    SealMgr -> SealMgr : MSG-045: signWithMLDSA65(hash)\n{< 100ms}
else
    SealMgr -> KIZUSHI : MSG-046: getTimestamp(hash)\n{RFC 3161, < 50ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr : MSG-047: return Timestamp
    deactivate KIZUSHI
end

SealMgr -> SealMgr : MSG-048: createLTVArchive(hash, signatures, timestamp)\n{RFC 3126, < 100ms}
SealMgr -> KIZUSHI : MSG-049: storeInWORM(archive)\n{S3 Object Lock, < 200ms}
activate KIZUSHI
KIZUSHI --> SealMgr : MSG-050: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> NacRegCoord : MSG-051: return Result<LTVArchive>\n{[eventos sellados]}
deactivate SealMgr

== Notificación a Stakeholders ==
NacRegCoord -> StakeNotif : MSG-052: notifyStakeholders(nacimiento)\n{SLA: <500ms}
activate StakeNotif

par Notificaciones en Paralelo
    StakeNotif -> NOTIFY : MSG-053: notifyPropietario()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeNotif : MSG-054: return ack
    deactivate NOTIFY
else
    StakeNotif -> NOTIFY : MSG-055: notifyCoordinador()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeNotif : MSG-056: return ack
    deactivate NOTIFY
else
    StakeNotif -> SENASA : MSG-057: notifySENASA()\n{REST, timeout 2s}
    activate SENASA
    SENASA --> StakeNotif : MSG-058: return confirmation\n{[notificación recibida]}
    deactivate SENASA
else
    StakeNotif -> StudBooks : MSG-059: notifyStudBooks()\n{REST, timeout 2s}
    activate StudBooks
    StudBooks --> StakeNotif : MSG-060: return confirmation\n{[notificación recibida]}
    deactivate StudBooks
end

StakeNotif --> NacRegCoord : MSG-061: return Result<void>\n{[stakeholders notificados]}
deactivate StakeNotif

== Emisión de Eventos ==
NacRegCoord -> EventPub : MSG-062: publishEvents(events)\n{SLA: <20ms async}
activate EventPub

EventPub -> Kafka : MSG-063: publish(topic: "uma.nacimientos.registrados",\nkey: nacimiento_id,\nvalue: CloudEvent NacimientoRegistrado)\n{Async}
activate Kafka
Kafka --> EventPub : MSG-064: return ack
deactivate Kafka

EventPub -> Kafka : MSG-065: publish(topic: "uma.nacimientos.certificados",\nvalue: CloudEvent CertificadoEmitido)\n{Async}
activate Kafka
Kafka --> EventPub : MSG-066: return ack
deactivate Kafka

EventPub -> Kafka : MSG-067: publish(topic: "uma.nacimientos.genealogias",\nvalue: CloudEvent GenealogiaValidada)\n{Async}
activate Kafka
Kafka --> EventPub : MSG-068: return ack
deactivate Kafka

EventPub --> NacRegCoord : MSG-069: return Result<void>\n{[eventos publicados]}
deactivate EventPub

== Audit Trail ==
NacRegCoord -> AuditMgr : MSG-070: logAuditEntry(actor, "NacimientoRegistrado", nacimiento_id)\n{SLA: <200ms}
activate AuditMgr
AuditMgr -> KIZUSHI : MSG-071: logAudit(entry)\n{gRPC}
activate KIZUSHI
KIZUSHI --> AuditMgr : MSG-072: return confirmation
deactivate KIZUSHI
AuditMgr --> NacRegCoord : MSG-073: return Result<void>\n{[audit logged]}
deactivate AuditMgr

== Respuesta al Cliente ==
NacRegCoord -> API : MSG-074: return NacimientoResponse\n{id, ueln, codigo, certificado}\n{HTTP 201 Created}
deactivate NacRegCoord
API -> WebForm : MSG-075: return 201 + certificate details\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
deactivate API
WebForm -> Coord : MSG-076: showConfirmation("Nacimiento registrado exitosamente")\n{Certificado disponible para descarga}
deactivate WebForm

note right of NacRegCoord
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de registro de nacimiento
  con información genealógica
end note

note right of StudBookVal
  **Validación Genealógica:**
  - Consulta stud books oficiales
  - Verifica pureza de raza
  - Valida líneas de sangre
  - Fallback a validación manual
end note

note right of CertIssuer
  **Certificado con Validez Legal:**
  - Información genealógica completa
  - UELN provisional
  - Código de caso
  - Firma PQC + LTV
end note

note right of SealMgr
  **Sellado Criptográfico:**
  - SHA-512 hash
  - Ed25519 signature
  - ML-DSA-65 signature
  - RFC 3161 timestamp
  - RFC 3126 LTV Archive
end note

@enduml
```

### 5.2. Resumen del Flujo Principal de Registro Completo

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Autenticación y Autorización** | MSG-004 a MSG-011 | < 100ms | < 100ms |
| **Validación de Padres (paralelo)** | MSG-012 a MSG-017 | < 100ms | < 200ms |
| **Validación de Compatibilidad** | MSG-018 a MSG-019 | < 50ms | < 100ms |
| **Detección de Duplicados** | MSG-020 a MSG-023 | < 1000ms | < 1500ms |
| **Generación de Identificadores** | MSG-024 a MSG-027 | < 100ms | < 200ms |
| **Creación de Registro** | MSG-028 a MSG-031 | < 80ms | < 100ms |
| **Registro de Genealogía** | MSG-032 a MSG-035 | < 500ms | < 600ms |
| **Validación con Stud Book** | MSG-036 a MSG-039 | < 2000ms | < 2500ms |
| **Emisión de Certificado** | MSG-040 a MSG-041 | < 1000ms | < 1200ms |
| **Sellado con PQC + LTV** | MSG-042 a MSG-051 | < 500ms | < 600ms |
| **Notificación a Stakeholders** | MSG-052 a MSG-061 | < 500ms | < 1000ms |
| **Emisión de Eventos** | MSG-062 a MSG-069 | < 20ms | < 50ms |
| **Audit Trail** | MSG-070 a MSG-073 | < 200ms | < 300ms |
| **Respuesta al Cliente** | MSG-074 a MSG-076 | < 10ms | < 20ms |
| **TOTAL** | **76 mensajes** | **~2000ms p50** | **< 3500ms p95** |

### 5.3. Fragmentos de Interacción Utilizados

| Fragmento | Tipo | Condición | Mensajes |
|-----------|------|-----------|----------|
| **F-001** | par | Validación de padres en paralelo | MSG-013 a MSG-016 |
| **F-002** | critical | Transacción ACID | MSG-029 a MSG-030 |
| **F-003** | par | Sellado criptográfico en paralelo | MSG-043 a MSG-047 |
| **F-004** | par | Notificaciones en paralelo | MSG-053 a MSG-060 |

---

## 6. Diagrama de Secuencia Principal: Verificación DNA Opcional

### 6.1. Diagrama UML Completo

```plantuml
@startuml UC06_Sequence_Diagram_DNA
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7

title Diagrama de Secuencia Principal — UC06: Verificación DNA Opcional (疾風)

actor "Veterinario" as Vet #1976D2
participant "WebForm" as WebForm #1976D2
participant "API Endpoint" as API #1976D2
participant "NacimientoRegistrationCoordinator" as NacRegCoord #388E3C
participant "ConsentValidator" as ConsentVal #388E3C
participant "DNADataEncryption" as DNAEnc #795548
participant "ZKPGenerator" as ZKPGen #795548
participant "DNAVerificationService" as DNAVerif #795548
participant "DNAResultValidator" as DNAResultVal #795548
participant "Laboratorio DNA" as DNALab #795548
participant "PersistenceManager" as PersistMgr #388E3C
participant "VerificacionDNA" as VerifDNA #795548
participant "EventPublisher" as EventPub #388E3C
participant "Kafka" as Kafka #757575
participant "SealingManager" as SealMgr #388E3C
participant "KIZUSHI" as KIZUSHI #757575
participant "StakeholderNotifier" as StakeNotif #388E3C
participant "NOTIFY" as NOTIFY #757575
participant "AuditTrailManager" as AuditMgr #388E3C

Vet -> WebForm : MSG-DNA-001: solicitarVerificacionDNA(nacimientoId)\n{< 100ms}
activate WebForm
WebForm -> API : MSG-DNA-002: POST /v1/nacimientos/{id}/dna\n{body: DNAVerificationRequest}\n{< 500ms}
activate API
API -> NacRegCoord : MSG-DNA-003: verificarDNA(nacimientoId, resultado, actor)\n{< Variable}
activate NacRegCoord

== Validación de Consentimiento ==
NacRegCoord -> ConsentVal : MSG-DNA-004: validateConsent(consentimiento)\n{SLA: <50ms}
activate ConsentVal
ConsentVal --> NacRegCoord : MSG-DNA-005: return Result<void>\n{[consentimiento válido]}
deactivate ConsentVal

== Cifrado de Datos DNA ==
NacRegCoord -> DNAEnc : MSG-DNA-006: encryptDNAData(datos)\n{SLA: <100ms}
activate DNAEnc
DNAEnc --> NacRegCoord : MSG-DNA-007: return Result<JSONB>\n{[datos cifrados AES-256-GCM]}
deactivate DNAEnc

== Generación de ZKP Proof ==
NacRegCoord -> ZKPGen : MSG-DNA-008: generateZKPProof(datos)\n{SLA: <500ms}
activate ZKPGen
ZKPGen --> NacRegCoord : MSG-DNA-009: return Result<JSONB>\n{[ZKP proof generado]}
deactivate ZKPGen

== Envío a Laboratorio ==
NacRegCoord -> DNAVerif : MSG-DNA-010: sendToLab(nacimiento, muestras)\n{SLA: <5000ms}
activate DNAVerif
DNAVerif -> DNALab : MSG-DNA-011: processSamples(muestras)\n{REST, timeout 5s}
activate DNALab
DNALab --> DNAVerif : MSG-DNA-012: return JobId\n{job en proceso}
deactivate DNALab
DNAVerif --> NacRegCoord : MSG-DNA-013: return Result<VerificacionDNA>\n{[verificación en proceso]}
deactivate DNAVerif

note right of DNAVerif
  **Procesamiento Asincrónico:**
  Laboratorio DNA procesa muestras
  en días/semanas
  Resultado se recibe vía callback
end note

== Recepción de Resultado (días/semanas después) ==
DNALab -> DNAVerif : MSG-DNA-014: callback(resultado)\n{REST}
activate DNAVerif
DNAVerif -> DNAResultVal : MSG-DNA-015: validateResult(resultado)\n{SLA: <100ms}
activate DNAResultVal
DNAResultVal --> DNAVerif : MSG-DNA-016: return Result<void>\n{[resultado válido]}
deactivate DNAResultVal
DNAVerif --> NacRegCoord : MSG-DNA-017: return Result<VerificacionDNA>\n{[resultado recibido]}
deactivate DNAVerif

== Actualización de Registro ==
NacRegCoord -> PersistMgr : MSG-DNA-018: updateDNAVerification(verificacion)\n{SLA: <80ms}
activate PersistMgr
PersistMgr -> VerifDNA : MSG-DNA-019: save()\n{Entity}
activate VerifDNA
VerifDNA --> PersistMgr : MSG-DNA-020: return VerificacionDNA\n{guardado}
deactivate VerifDNA
PersistMgr --> NacRegCoord : MSG-DNA-021: return Result<void>\n{[actualizado]}
deactivate PersistMgr

== Emisión de Eventos ==
NacRegCoord -> EventPub : MSG-DNA-022: publishEvents(DNAVerificado)\n{SLA: <20ms}
activate EventPub
EventPub -> Kafka : MSG-DNA-023: publish(DNAVerificado)\n{Async}
activate Kafka
Kafka --> EventPub : MSG-DNA-024: return ack
deactivate Kafka
EventPub --> NacRegCoord : MSG-DNA-025: return Result<void>\n{[evento publicado]}
deactivate EventPub

== Sellado de Eventos ==
NacRegCoord -> SealMgr : MSG-DNA-026: sealEvents(events)\n{SLA: <500ms}
activate SealMgr
SealMgr -> KIZUSHI : MSG-DNA-027: sealWithPQC(event)\n{gRPC}
activate KIZUSHI
KIZUSHI --> SealMgr : MSG-DNA-028: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> NacRegCoord : MSG-DNA-029: return Result<LTVArchive>\n{[eventos sellados]}
deactivate SealMgr

== Notificación a Stakeholders ==
NacRegCoord -> StakeNotif : MSG-DNA-030: notifyStakeholders(verificacion)\n{SLA: <500ms}
activate StakeNotif
StakeNotif -> NOTIFY : MSG-DNA-031: notifyVeterinario()\n{Event-driven, async}
activate NOTIFY
NOTIFY --> StakeNotif : MSG-DNA-032: return ack
deactivate NOTIFY
StakeNotif --> NacRegCoord : MSG-DNA-033: return Result<void>\n{[stakeholders notificados]}
deactivate StakeNotif

== Audit Trail ==
NacRegCoord -> AuditMgr : MSG-DNA-034: logAuditEntry(actor, "DNAVerificado", verificacion_id)\n{SLA: <200ms}
activate AuditMgr
AuditMgr -> KIZUSHI : MSG-DNA-035: logAudit(entry)\n{gRPC}
activate KIZUSHI
KIZUSHI --> AuditMgr : MSG-DNA-036: return confirmation
deactivate KIZUSHI
AuditMgr --> NacRegCoord : MSG-DNA-037: return Result<void>\n{[audit logged]}
deactivate AuditMgr

== Respuesta al Cliente ==
NacRegCoord -> API : MSG-DNA-038: return VerificacionResponse\n{id, estado, resultado}\n{HTTP 200 OK}
deactivate NacRegCoord
API -> WebForm : MSG-DNA-039: return 200 + verification details
deactivate API
WebForm -> Vet : MSG-DNA-040: showConfirmation("DNA verificado exitosamente")
deactivate WebForm

note right of DNAEnc
  **GDPR Art. 9 Compliance:**
  - Cifrado AES-256-GCM
  - ZKP proof para privacidad
  - Audit trail específico
  - Acceso restringido
end note

note right of ZKPGen
  **Zero-Knowledge Proof:**
  - Prueba de validez sin revelar datos
  - Generado con circom/snarkjs
  - Verificable públicamente
end note

@enduml
```

### 6.2. Resumen del Flujo de Verificación DNA

| Fase | Mensajes | Duración Estimada | SLA Total |
|------|----------|-------------------|-----------|
| **Validación de Consentimiento** | MSG-DNA-004 a MSG-DNA-005 | < 50ms | < 100ms |
| **Cifrado de Datos DNA** | MSG-DNA-006 a MSG-DNA-007 | < 100ms | < 200ms |
| **Generación de ZKP Proof** | MSG-DNA-008 a MSG-DNA-009 | < 500ms | < 600ms |
| **Envío a Laboratorio** | MSG-DNA-010 a MSG-DNA-013 | < 5000ms | < 6000ms |
| **Recepción de Resultado** | MSG-DNA-014 a MSG-DNA-017 | Variable (días/semanas) | Variable |
| **Actualización de Registro** | MSG-DNA-018 a MSG-DNA-021 | < 80ms | < 100ms |
| **Emisión de Eventos** | MSG-DNA-022 a MSG-DNA-025 | < 20ms | < 50ms |
| **Sellado de Eventos** | MSG-DNA-026 a MSG-DNA-029 | < 500ms | < 600ms |
| **Notificación a Stakeholders** | MSG-DNA-030 a MSG-DNA-033 | < 500ms | < 1000ms |
| **Audit Trail** | MSG-DNA-034 a MSG-DNA-037 | < 200ms | < 300ms |
| **Respuesta al Cliente** | MSG-DNA-038 a MSG-DNA-040 | < 10ms | < 20ms |
| **TOTAL (sin espera laboratorio)** | **40 mensajes** | **~2000ms p50** | **< 3000ms p95** |

---

## 7. Diagramas de Secuencia de Flujos Alternativos

### 7.1. Alternativa 1: Fallback a Validación Manual cuando Stud Book no está Disponible

```plantuml
@startuml UC06_Alt_FallbackManual
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Fallback a Validación Manual (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "StudBookValidator" as StudBookVal
participant "Stud Books" as StudBooks
participant "FallbackManager" as FallbackMgr
participant "PersistenceManager" as PersistMgr
participant "ValidacionGenealogica" as ValGen
participant "StakeholderNotifier" as StakeNotif
participant "NOTIFY" as NOTIFY
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI

NacRegCoord -> StudBookVal : MSG-ALT-001: validateWithStudBook(nacimiento)
activate StudBookVal

StudBookVal -> StudBooks : MSG-ALT-002: validarGenealogia(datos)\n{REST, timeout 2s}
activate StudBooks

alt [Stud Book disponible]
    StudBooks --> StudBookVal : MSG-ALT-003: return ValidationResult\n{pureza: true}
    StudBookVal --> NacRegCoord : MSG-ALT-004: return Result<ValidacionGenealogica>
else [Stud Book no disponible]
    StudBooks --> StudBookVal : MSG-ALT-005: return Error\n{timeout OR connection refused}
    
    StudBookVal -> StudBookVal : MSG-ALT-006: activateCircuitBreaker()\n{Self message}
    
    note right of StudBookVal
      **RNF-UMA-06-018:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    StudBookVal -> FallbackMgr : MSG-ALT-007: handleStudBookFallback(nacimiento)\n{SLA: <100ms}
    activate FallbackMgr
    
    FallbackMgr -> FallbackMgr : MSG-ALT-008: createManualValidationTicket()\n{Self message}
    
    FallbackMgr -> PersistMgr : MSG-ALT-009: persistTicket(ticket)\n{SLA: <80ms}
    activate PersistMgr
    PersistMgr -> ValGen : MSG-ALT-010: save()\n{Entity}
    activate ValGen
    ValGen --> PersistMgr : MSG-ALT-011: return ValidacionGenealogica
    deactivate ValGen
    PersistMgr --> FallbackMgr : MSG-ALT-012: return Result<void>
    deactivate PersistMgr
    
    FallbackMgr -> StakeNotif : MSG-ALT-013: notifyCoordinador(ticket)\n{SLA: <500ms}
    activate StakeNotif
    StakeNotif -> NOTIFY : MSG-ALT-014: notifyCoordinador()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeNotif : MSG-ALT-015: return ack
    deactivate NOTIFY
    StakeNotif --> FallbackMgr : MSG-ALT-016: return Result<void>
    deactivate StakeNotif
    
    FallbackMgr -> AuditMgr : MSG-ALT-017: logAuditEntry("FallbackManual", ticket_id)\n{SLA: <200ms}
    activate AuditMgr
    AuditMgr -> KIZUSHI : MSG-ALT-018: logAudit(entry)\n{gRPC}
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-ALT-019: return confirmation
    deactivate KIZUSHI
    AuditMgr --> FallbackMgr : MSG-ALT-020: return Result<void>
    deactivate AuditMgr
    
    FallbackMgr --> StudBookVal : MSG-ALT-021: return Result<ValidacionGenealogica>\n{[ticket creado]}
    deactivate FallbackMgr
    
    StudBookVal --> NacRegCoord : MSG-ALT-022: return Result<ValidacionGenealogica>\n{[validación pendiente manual]}
end

deactivate StudBooks
deactivate StudBookVal

note right of FallbackMgr
  **RF-UMA-06-024:**
  **UC06.17 (Fallback)**
  Validación manual activada,
  ticket creado, coordinador
  notificado
end note

@enduml
```

**Diferencias con Happy Path:**
- **MSG-ALT-005**: Stud book retorna error
- **MSG-ALT-006**: Circuit breaker se activa
- **MSG-ALT-007 a MSG-ALT-021**: Fallback a validación manual
- **Resultado**: Validación pendiente manual con ticket creado

---

### 7.2. Alternativa 2: Certificado Temporal cuando KIZUSHI no está Disponible

```plantuml
@startuml UC06_Alt_CertificadoTemporal
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Certificado Temporal (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "CertificateIssuer" as CertIssuer
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "FallbackManager" as FallbackMgr
participant "CertificadoNacimiento" as Certificado
participant "JobSchedulerService" as JobSvc
participant "StakeholderNotifier" as StakeNotif
participant "NOTIFY" as NOTIFY

NacRegCoord -> CertIssuer : MSG-ALT-C-001: issueCertificate(nacimiento)
activate CertIssuer

CertIssuer -> SealMgr : MSG-ALT-C-002: sealCertificate(certificado)\n{SLA: <500ms}
activate SealMgr

SealMgr -> KIZUSHI : MSG-ALT-C-003: sealWithPQC(event)\n{gRPC, timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-ALT-C-004: return ltv_archive_ref
    SealMgr --> CertIssuer : MSG-ALT-C-005: return Result<CertificadoNacimiento>\n{[certificado permanente]}
    CertIssuer --> NacRegCoord : MSG-ALT-C-006: return Result<CertificadoNacimiento>\n{[certificado permanente]}
else [KIZUSHI no disponible]
    KIZUSHI --> SealMgr : MSG-ALT-C-007: return Error\n{timeout OR connection refused}
    
    SealMgr -> SealMgr : MSG-ALT-C-008: activateCircuitBreaker()\n{Self message}
    
    note right of SealMgr
      **RNF-UMA-06-017:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    SealMgr -> FallbackMgr : MSG-ALT-C-009: handleKIZUSHIFallback(nacimiento)\n{SLA: <100ms}
    activate FallbackMgr
    
    FallbackMgr -> CertIssuer : MSG-ALT-C-010: issueTemporaryCertificate(nacimiento)\n{SLA: <500ms}
    activate CertIssuer
    CertIssuer -> Certificado : MSG-ALT-C-011: create(tipo: Temporal, validez: 30días)
    activate Certificado
    Certificado --> CertIssuer : MSG-ALT-C-012: return CertificadoNacimiento\n{temporal}
    deactivate Certificado
    CertIssuer --> FallbackMgr : MSG-ALT-C-013: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    deactivate CertIssuer
    
    FallbackMgr -> JobSvc : MSG-ALT-C-014: scheduleRetryJob(certificadoId)\n{SLA: <100ms}
    activate JobSvc
    JobSvc --> FallbackMgr : MSG-ALT-C-015: return Result<void>\n{[job programado]}
    deactivate JobSvc
    
    FallbackMgr -> StakeNotif : MSG-ALT-C-016: notifyCoordinador("Certificado temporal emitido")\n{SLA: <500ms}
    activate StakeNotif
    StakeNotif -> NOTIFY : MSG-ALT-C-017: notifyCoordinador()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeNotif : MSG-ALT-C-018: return ack
    deactivate NOTIFY
    StakeNotif --> FallbackMgr : MSG-ALT-C-019: return Result<void>
    deactivate StakeNotif
    
    FallbackMgr --> SealMgr : MSG-ALT-C-020: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    deactivate FallbackMgr
    
    SealMgr --> CertIssuer : MSG-ALT-C-021: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    CertIssuer --> NacRegCoord : MSG-ALT-C-022: return Result<CertificadoNacimiento>\n{[certificado temporal]}
end

deactivate KIZUSHI
deactivate SealMgr
deactivate CertIssuer

note right of FallbackMgr
  **RF-UMA-06-037:**
  **UC06.18 (Certificado Temporal)**
  Certificado temporal emitido,
  job de reintento programado,
  buffer + retry activado
end note

@enduml
```

---

### 7.3. Alternativa 3: Notificación Diferida cuando SENASA no está Disponible

```plantuml
@startuml UC06_Alt_NotificacionDiferida
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Notificación Diferida a SENASA (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "NotificationService" as NotifSvc
participant "SENASA" as SENASA
participant "FallbackManager" as FallbackMgr
participant "JobSchedulerService" as JobSvc
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI

NacRegCoord -> NotifSvc : MSG-ALT-N-001: notifySENASA(nacimiento)\n{SLA: <2000ms}
activate NotifSvc

NotifSvc -> SENASA : MSG-ALT-N-002: notificarNacimiento(datos)\n{REST, timeout 2s}
activate SENASA

alt [SENASA disponible]
    SENASA --> NotifSvc : MSG-ALT-N-003: return confirmation\n{[notificación recibida]}
    NotifSvc --> NacRegCoord : MSG-ALT-N-004: return Result<void>\n{[SENASA notificado]}
else [SENASA no disponible]
    SENASA --> NotifSvc : MSG-ALT-N-005: return Error\n{timeout OR connection refused}
    
    NotifSvc -> NotifSvc : MSG-ALT-N-006: activateCircuitBreaker()\n{Self message}
    
    note right of NotifSvc
      **RNF-UMA-06-019:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    NotifSvc -> FallbackMgr : MSG-ALT-N-007: handleSENASAFallback(nacimiento)\n{SLA: <100ms}
    activate FallbackMgr
    
    FallbackMgr -> JobSvc : MSG-ALT-N-008: scheduleRetryJob(nacimientoId, "SENASA")\n{SLA: <100ms}
    activate JobSvc
    
    loop Reintentos con Exponential Backoff [1..5]
        JobSvc -> JobSvc : MSG-ALT-N-009: wait(delay)\n{1min, 5min, 15min, 1h, 6h}
        JobSvc -> SENASA : MSG-ALT-N-010: reintentarNotificacion(nacimiento)\n{REST}
        activate SENASA
        alt [SENASA disponible en reintento]
            SENASA --> JobSvc : MSG-ALT-N-011: return confirmation
            deactivate SENASA
            JobSvc --> FallbackMgr : MSG-ALT-N-012: return Result<void>\n{[notificación exitosa]}
        else [SENASA aún no disponible]
            SENASA --> JobSvc : MSG-ALT-N-013: return Error
            deactivate SENASA
        end
    end
    
    JobSvc --> FallbackMgr : MSG-ALT-N-014: return Result<void>\n{[todos los reintentos fallaron]}
    deactivate JobSvc
    
    FallbackMgr -> AuditMgr : MSG-ALT-N-015: logAuditEntry("NotificacionSENASAFallida", nacimiento_id)\n{SLA: <200ms}
    activate AuditMgr
    AuditMgr -> KIZUSHI : MSG-ALT-N-016: logAudit(entry)\n{gRPC}
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-ALT-N-017: return confirmation
    deactivate KIZUSHI
    AuditMgr --> FallbackMgr : MSG-ALT-N-018: return Result<void>
    deactivate AuditMgr
    
    FallbackMgr --> NotifSvc : MSG-ALT-N-019: return Result<void>\n{[notificación diferida]}
    deactivate FallbackMgr
    
    NotifSvc --> NacRegCoord : MSG-ALT-N-020: return Result<void>\n{[notificación diferida]}
end

deactivate SENASA
deactivate NotifSvc

note right of FallbackMgr
  **RF-UMA-06-043:**
  **UC06.19 (Notificación Diferida)**
  Job de reintento programado
  con exponential backoff:
  1min, 5min, 15min, 1h, 6h
end note

@enduml
```

---

### 7.4. Alternativa 4: Validación Genealógica Pendiente

```plantuml
@startuml UC06_Alt_ValidacionPendiente
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Validación Genealógica Pendiente (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "StudBookValidator" as StudBookVal
participant "Stud Books" as StudBooks
participant "PersistenceManager" as PersistMgr
participant "ValidacionGenealogica" as ValGen
participant "StakeholderNotifier" as StakeNotif
participant "NOTIFY" as NOTIFY

NacRegCoord -> StudBookVal : MSG-ALT-VP-001: validateWithStudBook(nacimiento)
activate StudBookVal

StudBookVal -> StudBooks : MSG-ALT-VP-002: validarGenealogia(datos)
activate StudBooks

alt [Stud Book valida automáticamente]
    StudBooks --> StudBookVal : MSG-ALT-VP-003: return ValidationResult\n{pureza: true}
    StudBookVal --> NacRegCoord : MSG-ALT-VP-004: return Result<ValidacionGenealogica>\n{[validación exitosa]}
else [Stud Book responde pero no valida]
    StudBooks --> StudBookVal : MSG-ALT-VP-005: return ValidationResult\n{estado: "pendiente"}
    
    StudBookVal -> PersistMgr : MSG-ALT-VP-006: persistValidation(estado: Pendiente)
    activate PersistMgr
    PersistMgr -> ValGen : MSG-ALT-VP-007: save()\n{Entity}
    activate ValGen
    ValGen --> PersistMgr : MSG-ALT-VP-008: return ValidacionGenealogica
    deactivate ValGen
    PersistMgr --> StudBookVal : MSG-ALT-VP-009: return Result<void>
    deactivate PersistMgr
    
    StudBookVal -> StakeNotif : MSG-ALT-VP-010: notifyStudBook("Validación pendiente")
    activate StakeNotif
    StakeNotif -> StudBooks : MSG-ALT-VP-011: notifyPendingValidation()\n{REST}
    activate StudBooks
    StudBooks --> StakeNotif : MSG-ALT-VP-012: return ack
    deactivate StudBooks
    StakeNotif --> StudBookVal : MSG-ALT-VP-013: return Result<void>
    deactivate StakeNotif
    
    StudBookVal --> NacRegCoord : MSG-ALT-VP-014: return Result<ValidacionGenealogica>\n{[validación pendiente]}
end

deactivate StudBooks
deactivate StudBookVal

note right of StudBookVal
  **RF-UMA-06-024:**
  **UC06.21 (Validación Pendiente)**
  Validación marcada como pendiente,
  notificación enviada a stud book
end note

@enduml
```

---

### 7.5. Alternativa 5: DNA No Solicitado

```plantuml
@startuml UC06_Alt_DNANoSolicitado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — DNA No Solicitado (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "DNAVerificationService" as DNAVerif
participant "PersistenceManager" as PersistMgr
participant "VerificacionDNA" as VerifDNA

NacRegCoord -> DNAVerif : MSG-ALT-DN-001: checkDNARequested(nacimiento)
activate DNAVerif

DNAVerif -> DNAVerif : MSG-ALT-DN-002: isDNARequested()\n{Self message}

alt [DNA solicitado]
    DNAVerif --> NacRegCoord : MSG-ALT-DN-003: return Result<void>\n{[DNA solicitado, continuar]}
else [DNA no solicitado]
    DNAVerif -> PersistMgr : MSG-ALT-DN-004: createVerificacionDNA(estado: NoSolicitado)
    activate PersistMgr
    PersistMgr -> VerifDNA : MSG-ALT-DN-005: save()\n{Entity}
    activate VerifDNA
    VerifDNA --> PersistMgr : MSG-ALT-DN-006: return VerificacionDNA\n{estado: NoSolicitado}
    deactivate VerifDNA
    PersistMgr --> DNAVerif : MSG-ALT-DN-007: return Result<void>
    deactivate PersistMgr
    
    DNAVerif --> NacRegCoord : MSG-ALT-DN-008: return Result<void>\n{[DNA no solicitado, marcar como NoSolicitado]}
end

deactivate DNAVerif

note right of DNAVerif
  **RF-UMA-06-026:**
  Verificación DNA opcional
  Si no se solicita, se marca
  como NoSolicitado
end note

@enduml
```

---

### 7.6. Alternativa 6: Certificado Permanente tras Temporal

```plantuml
@startuml UC06_Alt_CertificadoPermanente
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 6 — Certificado Permanente tras Temporal (疾風)

participant "JobSchedulerService" as JobSvc
participant "CertificateIssuer" as CertIssuer
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "CertificadoNacimiento" as Certificado
participant "PersistenceManager" as PersistMgr
participant "StakeholderNotifier" as StakeNotif
participant "NOTIFY" as NOTIFY

JobSvc -> JobSvc : MSG-ALT-CP-001: executeRetryJob()\n{Cada hora}
activate JobSvc

JobSvc -> CertIssuer : MSG-ALT-CP-002: retryIssueCertificate(certificadoId)
activate CertIssuer

CertIssuer -> SealMgr : MSG-ALT-CP-003: sealCertificate(certificado)
activate SealMgr

SealMgr -> KIZUSHI : MSG-ALT-CP-004: sealWithPQC(event)
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-ALT-CP-005: return ltv_archive_ref
    SealMgr --> CertIssuer : MSG-ALT-CP-006: return Result<CertificadoNacimiento>
    
    CertIssuer -> Certificado : MSG-ALT-CP-007: upgradeToPermanent(ltvRef)
    activate Certificado
    Certificado --> CertIssuer : MSG-ALT-CP-008: return CertificadoNacimiento\n{tipo: Permanente}
    deactivate Certificado
    
    CertIssuer -> PersistMgr : MSG-ALT-CP-009: updateCertificate(certificado)
    activate PersistMgr
    PersistMgr --> CertIssuer : MSG-ALT-CP-010: return Result<void>
    deactivate PersistMgr
    
    CertIssuer -> StakeNotif : MSG-ALT-CP-011: notifyStakeholders("Certificado permanente emitido")
    activate StakeNotif
    StakeNotif -> NOTIFY : MSG-ALT-CP-012: notifyPropietario()
    activate NOTIFY
    NOTIFY --> StakeNotif : MSG-ALT-CP-013: return ack
    deactivate NOTIFY
    StakeNotif --> CertIssuer : MSG-ALT-CP-014: return Result<void>
    deactivate StakeNotif
    
    CertIssuer --> JobSvc : MSG-ALT-CP-015: return Result<void>\n{[certificado permanente emitido]}
else [KIZUSHI aún no disponible]
    KIZUSHI --> SealMgr : MSG-ALT-CP-016: return Error
    SealMgr --> CertIssuer : MSG-ALT-CP-017: return Result.fail()
    
    CertIssuer --> JobSvc : MSG-ALT-CP-018: return Result.fail()\n{[reintento falló]}
    
    JobSvc -> JobSvc : MSG-ALT-CP-019: scheduleNextRetry()\n{Self message}
end

deactivate KIZUSHI
deactivate SealMgr
deactivate CertIssuer
deactivate JobSvc

note right of JobSvc
  **RF-UMA-06-037, RF-06-038:**
  Job de reintento ejecutado
  cada hora hasta que KIZUSHI
  esté disponible o certificado
  temporal expire (30 días)
end note

@enduml
```

---

## 8. Diagramas de Secuencia de Flujos de Excepción

### 8.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC06_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

actor "Actor" as Actor
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "AuthenticationValidator" as AuthVal
participant "KIZUSHI" as KIZUSHI

Actor -> API : MSG-EXC-001: POST /v1/nacimientos/registrar\n{sin token}
API -> NacRegCoord : MSG-EXC-002: registrarNacimiento(command)
activate NacRegCoord

NacRegCoord -> AuthVal : MSG-EXC-003: validateToken(token)\n{token: null}
activate AuthVal
AuthVal -> AuthVal : MSG-EXC-004: validarPresenciaToken()\n{return: false}
AuthVal --> NacRegCoord : MSG-EXC-005: return Result.fail()\n{[token ausente]}
deactivate AuthVal

NacRegCoord -> API : MSG-EXC-006: return Error\n{HTTP 401 AUTHENTICATION_REQUIRED}
deactivate NacRegCoord

API -> Actor : MSG-EXC-007: HTTP 401 + error details

NacRegCoord -> KIZUSHI : MSG-EXC-008: logIntentoFallido(\ntype: "AuthenticationFailed",\nactor: null,\nip: "192.168.1.1")\n{Async}
activate KIZUSHI
KIZUSHI --> NacRegCoord : MSG-EXC-009: return confirmation
deactivate KIZUSHI

note right of AuthVal
  **RF-UMA-06-065:**
  **RNF-UMA-06-029**
  Log en KIZUSHI
end note

@enduml
```

---

### 8.2. Excepción 2: Actor sin Permisos de Registro

```plantuml
@startuml UC06_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos de Registro (疾風)

actor "Usuario" as User
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "AuthorizationValidator" as AuthzVal
participant "SHUGO IAM" as SHUGO
participant "KIZUSHI" as KIZUSHI

User -> API : MSG-EXC-P-001: POST /v1/nacimientos/registrar
API -> NacRegCoord : MSG-EXC-P-002: registrarNacimiento(command)
activate NacRegCoord

NacRegCoord -> AuthzVal : MSG-EXC-P-003: checkPermission(claims, "uma:nacimiento:register")
activate AuthzVal
AuthzVal -> SHUGO : MSG-EXC-P-004: evaluatePolicies(claims)
activate SHUGO
SHUGO --> AuthzVal : MSG-EXC-P-005: return Decision\n{deny}
deactivate SHUGO
AuthzVal --> NacRegCoord : MSG-EXC-P-006: return Result.fail()\n{[permisos insuficientes]}
deactivate AuthzVal

NacRegCoord -> API : MSG-EXC-P-007: return Error\n{HTTP 403 INSUFFICIENT_PERMISSIONS}
deactivate NacRegCoord

API -> User : MSG-EXC-P-008: HTTP 403 + error details

NacRegCoord -> KIZUSHI : MSG-EXC-P-009: logIntentoFallido(\ntype: "AuthorizationViolation",\nactor: actorDID)
activate KIZUSHI
KIZUSHI --> NacRegCoord : MSG-EXC-P-010: return confirmation
deactivate KIZUSHI

note right of AuthzVal
  **RF-UMA-06-065:**
  **RNF-UMA-06-030**
  Log en KIZUSHI
end note

@enduml
```

---

### 8.3. Excepción 3: Información de Nacimiento Inválida

```plantuml
@startuml UC06_Exc_InfoInvalida
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Información de Nacimiento Inválida (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "NacimientoRegistrationCoordinator" as NacRegCoord2

Coord -> API : MSG-EXC-I-001: POST /v1/nacimientos/registrar\n{body con fecha futura}
API -> NacRegCoord : MSG-EXC-I-002: registrarNacimiento(command)
activate NacRegCoord

NacRegCoord -> NacRegCoord : MSG-EXC-I-003: validateInformation(datos)\n{Self message}

alt [Fecha futura]
    NacRegCoord -> API : MSG-EXC-I-004: return Error\n{HTTP 400 FECHA_FUTURA_INVALIDA}
else [Fecha < 1950]
    NacRegCoord -> API : MSG-EXC-I-005: return Error\n{HTTP 400 FECHA_ANTIGUA_INVALIDA}
else [Sexo inválido]
    NacRegCoord -> API : MSG-EXC-I-006: return Error\n{HTTP 400 SEXO_INVALIDO}
else [Raza no en catálogo]
    NacRegCoord -> API : MSG-EXC-I-007: return Error\n{HTTP 400 RAZA_NO_ENCONTRADA}
else [Color no en catálogo]
    NacRegCoord -> API : MSG-EXC-I-008: return Error\n{HTTP 400 COLOR_NO_ENCONTRADO}
end

deactivate NacRegCoord

API -> Coord : MSG-EXC-I-009: HTTP 400 + error details

note right of NacRegCoord
  **RF-UMA-06-064:**
  Validación de información
  de nacimiento
end note

@enduml
```

---

### 8.4. Excepción 4: Madre No Encontrada o No Activa

```plantuml
@startuml UC06_Exc_MadreNoEncontrada
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Madre No Encontrada o No Activa (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "ParentValidator" as ParentVal
participant "HITO" as HITO

Coord -> API : MSG-EXC-M-001: POST /v1/nacimientos/registrar\n{madreId: "xxx"}
API -> NacRegCoord : MSG-EXC-M-002: registrarNacimiento(command)
activate NacRegCoord

NacRegCoord -> ParentVal : MSG-EXC-M-003: validateParents(madreId, padreId)
activate ParentVal

ParentVal -> HITO : MSG-EXC-M-004: validateEquino(madreId)
activate HITO

alt [Madre no existe]
    HITO --> ParentVal : MSG-EXC-M-005: return null
    ParentVal --> NacRegCoord : MSG-EXC-M-006: return Result.fail()\n{MADRE_NO_ENCONTRADA}
    NacRegCoord -> API : MSG-EXC-M-007: return Error\n{HTTP 404 MADRE_NO_ENCONTRADA}
else [Madre no está activa]
    HITO --> ParentVal : MSG-EXC-M-008: return Equino\n{estado: NoActivo}
    ParentVal --> NacRegCoord : MSG-EXC-M-009: return Result.fail()\n{MADRE_NO_ACTIVA}
    NacRegCoord -> API : MSG-EXC-M-010: return Error\n{HTTP 400 MADRE_NO_ACTIVA}
else [Madre sin identificadores verificados]
    HITO --> ParentVal : MSG-EXC-M-011: return Equino\n{identificadores: []}
    ParentVal --> NacRegCoord : MSG-EXC-M-012: return Result.fail()\n{MADRE_SIN_IDENTIFICADORES}
    NacRegCoord -> API : MSG-EXC-M-013: return Error\n{HTTP 400 MADRE_SIN_IDENTIFICADORES}
else [Madre válida]
    HITO --> ParentVal : MSG-EXC-M-014: return Equino\n{estado: Activo, identificadores: [...]}
    ParentVal --> NacRegCoord : MSG-EXC-M-015: return Result<void>\n{[madre válida]}
end

deactivate HITO
deactivate ParentVal

deactivate NacRegCoord
API -> Coord : MSG-EXC-M-016: HTTP error + details

note right of ParentVal
  **RF-UMA-06-066:**
  **RF-UMA-06-010 a RF-06-011**
  Validación exhaustiva de madre
end note

@enduml
```

---

### 8.5. Excepción 5: Padre No Encontrado o No Activo

```plantuml
@startuml UC06_Exc_PadreNoEncontrado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Padre No Encontrado o No Activo (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "ParentValidator" as ParentVal
participant "HITO" as HITO

Coord -> API : MSG-EXC-P-001: POST /v1/nacimientos/registrar\n{padreId: "xxx"}
API -> NacRegCoord : MSG-EXC-P-002: registrarNacimiento(command)
activate NacRegCoord

NacRegCoord -> ParentVal : MSG-EXC-P-003: validateParents(madreId, padreId)
activate ParentVal

ParentVal -> HITO : MSG-EXC-P-004: validateEquino(padreId)
activate HITO

alt [Padre no existe]
    HITO --> ParentVal : MSG-EXC-P-005: return null
    ParentVal --> NacRegCoord : MSG-EXC-P-006: return Result.fail()\n{PADRE_NO_ENCONTRADO}
    NacRegCoord -> API : MSG-EXC-P-007: return Error\n{HTTP 404 PADRE_NO_ENCONTRADO}
else [Padre no está activo]
    HITO --> ParentVal : MSG-EXC-P-008: return Equino\n{estado: NoActivo}
    ParentVal --> NacRegCoord : MSG-EXC-P-009: return Result.fail()\n{PADRE_NO_ACTIVO}
    NacRegCoord -> API : MSG-EXC-P-010: return Error\n{HTTP 400 PADRE_NO_ACTIVO}
else [Padre sin identificadores verificados]
    HITO --> ParentVal : MSG-EXC-P-011: return Equino\n{identificadores: []}
    ParentVal --> NacRegCoord : MSG-EXC-P-012: return Result.fail()\n{PADRE_SIN_IDENTIFICADORES}
    NacRegCoord -> API : MSG-EXC-P-013: return Error\n{HTTP 400 PADRE_SIN_IDENTIFICADORES}
else [Padre válido]
    HITO --> ParentVal : MSG-EXC-P-014: return Equino\n{estado: Activo, identificadores: [...]}
    ParentVal --> NacRegCoord : MSG-EXC-P-015: return Result<void>\n{[padre válido]}
end

deactivate HITO
deactivate ParentVal

deactivate NacRegCoord
API -> Coord : MSG-EXC-P-016: HTTP error + details

note right of ParentVal
  **RF-UMA-06-066:**
  **RF-UMA-06-013 a RF-06-014**
  Validación exhaustiva de padre
end note

@enduml
```

---

### 8.6. Excepción 6: Incompatibilidad de Razas

```plantuml
@startuml UC06_Exc_RazasIncompatibles
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Incompatibilidad de Razas (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "CompatibilityValidator" as CompatVal
participant "KIZUSHI" as KIZUSHI

NacRegCoord -> CompatVal : MSG-EXC-R-001: validateCompatibility(madre, padre)
activate CompatVal

CompatVal -> CompatVal : MSG-EXC-R-002: checkCompatibility(madre.raza, padre.raza)\n{Self message}

alt [Razas incompatibles]
    CompatVal --> NacRegCoord : MSG-EXC-R-003: return Result.fail()\n{RAZAS_INCOMPATIBLES}
    NacRegCoord -> API : MSG-EXC-R-004: return Error\n{HTTP 400 RAZAS_INCOMPATIBLES}
    
    note right of NacRegCoord
      **RF-UMA-06-064:**
      **RF-UMA-06-015**
      Razas no compatibles
      para cruza
    end note
    
    NacRegCoord -> KIZUSHI : MSG-EXC-R-005: logIntento(\ntype: "RazasIncompatibles",\nmadre: madre.raza,\npadre: padre.raza)
    activate KIZUSHI
    KIZUSHI --> NacRegCoord : MSG-EXC-R-006: return confirmation
    deactivate KIZUSHI
else [Razas compatibles]
    CompatVal --> NacRegCoord : MSG-EXC-R-007: return Result<void>\n{[compatibles]}
end

deactivate CompatVal

@enduml
```

---

### 8.7. Excepción 7: Duplicado Detectado por UMA-05

```plantuml
@startuml UC06_Exc_DuplicadoDetectado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Duplicado Detectado por UMA-05 (疾風)

actor "Coordinador" as Coord
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "UMA-05 Integration" as UMA05Int
participant "UMA-05" as UMA05
participant "StakeholderNotifier" as StakeNotif
participant "NOTIFY" as NOTIFY
participant "KIZUSHI" as KIZUSHI

Coord -> API : MSG-EXC-D-001: POST /v1/nacimientos/registrar
API -> NacRegCoord : MSG-EXC-D-002: registrarNacimiento(command)
activate NacRegCoord

NacRegCoord -> UMA05Int : MSG-EXC-D-003: detectDuplicates(datos)
activate UMA05Int
UMA05Int -> UMA05 : MSG-EXC-D-004: detectarDuplicados(datos)
activate UMA05

UMA05 -> UMA05 : MSG-EXC-D-005: analizarDatos()\n{Self message}

alt [Duplicado detectado]
    UMA05 --> UMA05Int : MSG-EXC-D-006: return Result<Duplicado>\n{duplicado: true, score: 0.97}
    UMA05Int --> NacRegCoord : MSG-EXC-D-007: return Result.fail()\n{DUPLICADO_DETECTADO}
    
    NacRegCoord -> API : MSG-EXC-D-008: return Error\n{HTTP 409 DUPLICADO_DETECTADO}
    API -> Coord : MSG-EXC-D-009: HTTP 409 + error details
    
    NacRegCoord -> StakeNotif : MSG-EXC-D-010: notifyCoordinador("Duplicado detectado")
    activate StakeNotif
    StakeNotif -> NOTIFY : MSG-EXC-D-011: notifyCoordinador()
    activate NOTIFY
    NOTIFY --> StakeNotif : MSG-EXC-D-012: return ack
    deactivate NOTIFY
    StakeNotif --> NacRegCoord : MSG-EXC-D-013: return Result<void>
    deactivate StakeNotif
    
    NacRegCoord -> KIZUSHI : MSG-EXC-D-014: logIntento(\ntype: "DuplicadoDetectado",\ndatos: datos)
    activate KIZUSHI
    KIZUSHI --> NacRegCoord : MSG-EXC-D-015: return confirmation
    deactivate KIZUSHI
else [Sin duplicados]
    UMA05 --> UMA05Int : MSG-EXC-D-016: return Result<void>\n{duplicado: false}
    UMA05Int --> NacRegCoord : MSG-EXC-D-017: return Result<void>\n{[sin duplicados]}
end

deactivate UMA05
deactivate UMA05Int
deactivate NacRegCoord

note right of UMA05Int
  **RF-UMA-06-045, RF-06-046:**
  Integración bidireccional
  con UMA-05 para detección
  de duplicados en nacimientos
end note

@enduml
```

---

### 8.8. Excepción 8: DNA Verification Falla

```plantuml
@startuml UC06_Exc_DNAFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — DNA Verification Falla (疾風)

actor "Veterinario" as Vet
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "DNAVerificationService" as DNAVerif
participant "DNAResultValidator" as DNAResultVal
participant "StakeholderNotifier" as StakeNotif
participant "NOTIFY" as NOTIFY
participant "KIZUSHI" as KIZUSHI

Vet -> API : MSG-EXC-DNA-001: POST /v1/nacimientos/{id}/dna\n{resultado DNA}
API -> NacRegCoord : MSG-EXC-DNA-002: verificarDNA(nacimientoId, resultado)
activate NacRegCoord

NacRegCoord -> DNAVerif : MSG-EXC-DNA-003: processResult(resultado)
activate DNAVerif

DNAVerif -> DNAResultVal : MSG-EXC-DNA-004: validateResult(resultado)
activate DNAResultVal

alt [DNA válido]
    DNAResultVal --> DNAVerif : MSG-EXC-DNA-005: return Result<void>\n{[válido]}
    DNAVerif --> NacRegCoord : MSG-EXC-DNA-006: return Result<VerificacionDNA>\n{estado: Verificado}
else [DNA inconsistente]
    DNAResultVal --> DNAVerif : MSG-EXC-DNA-007: return Result.fail()\n{INCONSISTENTE}
    DNAVerif --> NacRegCoord : MSG-EXC-DNA-008: return Result<VerificacionDNA>\n{estado: Inconsistente}
    
    NacRegCoord -> StakeNotif : MSG-EXC-DNA-009: notifyCoordinador("DNA inconsistente")
    activate StakeNotif
    StakeNotif -> NOTIFY : MSG-EXC-DNA-010: notifyCoordinador()
    activate NOTIFY
    NOTIFY --> StakeNotif : MSG-EXC-DNA-011: return ack
    deactivate NOTIFY
    StakeNotif --> NacRegCoord : MSG-EXC-DNA-012: return Result<void>
    deactivate StakeNotif
    
    NacRegCoord -> KIZUSHI : MSG-EXC-DNA-013: logInconsistencia(\ntype: "DNAInconsistente",\nresultado: resultado)
    activate KIZUSHI
    KIZUSHI --> NacRegCoord : MSG-EXC-DNA-014: return confirmation
    deactivate KIZUSHI
else [DNA fallido]
    DNAResultVal --> DNAVerif : MSG-EXC-DNA-015: return Result.fail()\n{FALLIDO}
    DNAVerif --> NacRegCoord : MSG-EXC-DNA-016: return Result<VerificacionDNA>\n{estado: Fallido}
end

deactivate DNAResultVal
deactivate DNAVerif

NacRegCoord -> API : MSG-EXC-DNA-017: return VerificacionResponse
deactivate NacRegCoord
API -> Vet : MSG-EXC-DNA-018: HTTP 200 + verification details

note right of DNAResultVal
  **RF-UMA-06-030:**
  **Excepción 8**
  DNA inconsistente o fallido
end note

@enduml
```

---

### 8.9. Excepción 9: Stud Book no Disponible

```plantuml
@startuml UC06_Exc_StudBookNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — Stud Book no Disponible (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "StudBookValidator" as StudBookVal
participant "Stud Books" as StudBooks
participant "FallbackManager" as FallbackMgr
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI

NacRegCoord -> StudBookVal : MSG-EXC-SB-001: validateWithStudBook(nacimiento)
activate StudBookVal

StudBookVal -> StudBooks : MSG-EXC-SB-002: validarGenealogia(datos)\n{REST, timeout 2s}
activate StudBooks

alt [Stud Book disponible]
    StudBooks --> StudBookVal : MSG-EXC-SB-003: return ValidationResult
    StudBookVal --> NacRegCoord : MSG-EXC-SB-004: return Result<ValidacionGenealogica>
else [Stud Book no disponible]
    StudBooks --> StudBookVal : MSG-EXC-SB-005: return Error\n{timeout OR connection refused}
    
    StudBookVal -> StudBookVal : MSG-EXC-SB-006: activateCircuitBreaker()\n{Self message}
    
    note right of StudBookVal
      **RNF-UMA-06-018:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    StudBookVal -> FallbackMgr : MSG-EXC-SB-007: handleStudBookFallback(nacimiento)
    activate FallbackMgr
    FallbackMgr --> StudBookVal : MSG-EXC-SB-008: return Result<ValidacionGenealogica>\n{[fallback activado]}
    deactivate FallbackMgr
    
    StudBookVal -> AuditMgr : MSG-EXC-SB-009: logAuditEntry("StudBookNoDisponible", nacimiento_id)
    activate AuditMgr
    AuditMgr -> KIZUSHI : MSG-EXC-SB-010: logAudit(entry)
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-EXC-SB-011: return confirmation
    deactivate KIZUSHI
    AuditMgr --> StudBookVal : MSG-EXC-SB-012: return Result<void>
    deactivate AuditMgr
    
    StudBookVal --> NacRegCoord : MSG-EXC-SB-013: return Result<ValidacionGenealogica>\n{[validación pendiente manual]}
end

deactivate StudBooks
deactivate StudBookVal

@enduml
```

---

### 8.10. Excepción 10: SENASA no Disponible

```plantuml
@startuml UC06_Exc_SENASANoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — SENASA no Disponible (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "NotificationService" as NotifSvc
participant "SENASA" as SENASA
participant "FallbackManager" as FallbackMgr
participant "JobSchedulerService" as JobSvc
participant "AuditTrailManager" as AuditMgr
participant "KIZUSHI" as KIZUSHI

NacRegCoord -> NotifSvc : MSG-EXC-SE-001: notifySENASA(nacimiento)
activate NotifSvc

NotifSvc -> SENASA : MSG-EXC-SE-002: notificarNacimiento(datos)\n{REST, timeout 2s}
activate SENASA

alt [SENASA disponible]
    SENASA --> NotifSvc : MSG-EXC-SE-003: return confirmation
    NotifSvc --> NacRegCoord : MSG-EXC-SE-004: return Result<void>\n{[SENASA notificado]}
else [SENASA no disponible]
    SENASA --> NotifSvc : MSG-EXC-SE-005: return Error\n{timeout OR connection refused}
    
    NotifSvc -> NotifSvc : MSG-EXC-SE-006: activateCircuitBreaker()\n{Self message}
    
    note right of NotifSvc
      **RNF-UMA-06-019:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    NotifSvc -> FallbackMgr : MSG-EXC-SE-007: handleSENASAFallback(nacimiento)
    activate FallbackMgr
    
    FallbackMgr -> JobSvc : MSG-EXC-SE-008: scheduleRetryJob(nacimientoId, "SENASA")
    activate JobSvc
    JobSvc --> FallbackMgr : MSG-EXC-SE-009: return Result<void>\n{[job programado]}
    deactivate JobSvc
    
    FallbackMgr -> AuditMgr : MSG-EXC-SE-010: logAuditEntry("SENASANoDisponible", nacimiento_id)
    activate AuditMgr
    AuditMgr -> KIZUSHI : MSG-EXC-SE-011: logAudit(entry)
    activate KIZUSHI
    KIZUSHI --> AuditMgr : MSG-EXC-SE-012: return confirmation
    deactivate KIZUSHI
    AuditMgr --> FallbackMgr : MSG-EXC-SE-013: return Result<void>
    deactivate AuditMgr
    
    FallbackMgr --> NotifSvc : MSG-EXC-SE-014: return Result<void>\n{[notificación diferida]}
    deactivate FallbackMgr
    
    NotifSvc --> NacRegCoord : MSG-EXC-SE-015: return Result<void>\n{[notificación diferida]}
end

deactivate SENASA
deactivate NotifSvc

@enduml
```

---

### 8.11. Excepción 11: KIZUSHI no Disponible

```plantuml
@startuml UC06_Exc_KIZUSHINoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — KIZUSHI no Disponible (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "SealingManager" as SealMgr
participant "KIZUSHI" as KIZUSHI
participant "FallbackManager" as FallbackMgr
participant "CertificateIssuer" as CertIssuer
participant "JobSchedulerService" as JobSvc

NacRegCoord -> SealMgr : MSG-EXC-K-001: sealEvents(events)
activate SealMgr

SealMgr -> KIZUSHI : MSG-EXC-K-002: sealWithPQC(event)\n{timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr : MSG-EXC-K-003: return ltv_archive_ref
    SealMgr --> NacRegCoord : MSG-EXC-K-004: return Result<LTVArchive>\n{[sellado OK]}
else [KIZUSHI no disponible]
    KIZUSHI --> SealMgr : MSG-EXC-K-005: return Error\n{timeout OR connection refused}
    
    loop Retry with Exponential Backoff [1..3]
        SealMgr -> KIZUSHI : MSG-EXC-K-006: retrySeal(event)\n{backoff: 1s, 2s, 4s}
        KIZUSHI --> SealMgr : MSG-EXC-K-007: return Error
    end
    
    alt [3 retries fallan]
        SealMgr -> FallbackMgr : MSG-EXC-K-008: handleKIZUSHIFallback(nacimiento)
        activate FallbackMgr
        
        FallbackMgr -> CertIssuer : MSG-EXC-K-009: issueTemporaryCertificate(nacimiento)
        activate CertIssuer
        CertIssuer --> FallbackMgr : MSG-EXC-K-010: return Result<CertificadoNacimiento>\n{[certificado temporal]}
        deactivate CertIssuer
        
        FallbackMgr -> JobSvc : MSG-EXC-K-011: scheduleRetryJob(certificadoId)
        activate JobSvc
        JobSvc --> FallbackMgr : MSG-EXC-K-012: return Result<void>\n{[job programado]}
        deactivate JobSvc
        
        FallbackMgr --> SealMgr : MSG-EXC-K-013: return Result<CertificadoNacimiento>\n{[certificado temporal]}
        deactivate FallbackMgr
        
        SealMgr --> NacRegCoord : MSG-EXC-K-014: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    else [retry exitoso]
        KIZUSHI --> SealMgr : MSG-EXC-K-015: return ltv_archive_ref
        SealMgr --> NacRegCoord : MSG-EXC-K-016: return Result<LTVArchive>\n{[sellado OK]}
    end
end

deactivate KIZUSHI
deactivate SealMgr

note right of SealMgr
  **RF-UMA-06-037:**
  **Excepción 11**
  Buffer + retry + DLQ
end note

@enduml
```

---

### 8.12. Excepción 12: SHUGO IAM no Disponible

```plantuml
@startuml UC06_Exc_SHUGONoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — SHUGO IAM no Disponible (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "AuthenticationValidator" as AuthVal
participant "SHUGO IAM" as SHUGO

NacRegCoord -> AuthVal : MSG-EXC-SH-001: validateToken(token)

AuthVal -> SHUGO : MSG-EXC-SH-002: introspectToken(token)\n{timeout 500ms}
activate SHUGO

alt [SHUGO disponible]
    SHUGO --> AuthVal : MSG-EXC-SH-003: return Claims
    AuthVal --> NacRegCoord : MSG-EXC-SH-004: return Result<Claims>
else [SHUGO no disponible]
    SHUGO --> AuthVal : MSG-EXC-SH-005: return Error\n{timeout OR 503}
    AuthVal --> NacRegCoord : MSG-EXC-SH-006: return Result.fail()\n{[SHUGO unavailable]}
    NacRegCoord -> API : MSG-EXC-SH-007: return HTTP 503 SERVICE_UNAVAILABLE
    API -> API : MSG-EXC-SH-008: addHeader("Retry-After: 60")
end

deactivate SHUGO

note right of SHUGO
  **RF-UMA-06-068:**
  **RNF-UMA-06-013**
end note

@enduml
```

---

### 8.13. Excepción 13: Base de Datos Falla

```plantuml
@startuml UC06_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Base de Datos Falla (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "PersistenceManager" as PersistMgr
participant "PostgreSQL" as DB
participant "KIZUSHI" as KIZUSHI

NacRegCoord -> PersistMgr : MSG-EXC-BD-001: persistData(nacimiento)

PersistMgr -> DB : MSG-EXC-BD-002: BEGIN TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-003: return transactionId

PersistMgr -> DB : MSG-EXC-BD-004: INSERT nacimientos\nINSERT certificados\nINSERT validaciones
DB --> PersistMgr : MSG-EXC-BD-005: return Error\n{connection timeout}

PersistMgr -> DB : MSG-EXC-BD-006: ROLLBACK TRANSACTION
DB --> PersistMgr : MSG-EXC-BD-007: return confirmation

PersistMgr --> NacRegCoord : MSG-EXC-BD-008: return Result.fail()\n{[database error]}

NacRegCoord -> API : MSG-EXC-BD-009: return HTTP 500 INTERNAL_ERROR

NacRegCoord -> KIZUSHI : MSG-EXC-BD-010: logFalloBD(\ntype: "DatabaseError",\nerror: "connection timeout")
activate KIZUSHI
KIZUSHI --> NacRegCoord : MSG-EXC-BD-011: return confirmation
deactivate KIZUSHI

note right of PersistMgr
  **RF-UMA-06-082:**
  **RNF-UMA-06-014**
  ACID guarantee
  Sin side effects
end note

@enduml
```

---

### 8.14. Excepción 14: UMA-05 no Disponible

```plantuml
@startuml UC06_Exc_UMA05NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — UMA-05 no Disponible (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "UMA-05 Integration" as UMA05Int
participant "UMA-05" as UMA05

NacRegCoord -> UMA05Int : MSG-EXC-U5-001: detectDuplicates(datos)
activate UMA05Int

UMA05Int -> UMA05 : MSG-EXC-U5-002: detectarDuplicados(datos)\n{timeout 1s}
activate UMA05

alt [UMA-05 disponible]
    UMA05 --> UMA05Int : MSG-EXC-U5-003: return Result<void>\n{[sin duplicados]}
    UMA05Int --> NacRegCoord : MSG-EXC-U5-004: return Result<void>
else [UMA-05 no disponible]
    UMA05 --> UMA05Int : MSG-EXC-U5-005: return Error\n{timeout OR connection refused}
    
    UMA05Int -> UMA05Int : MSG-EXC-U5-006: activateFallback()\n{Self message}
    
    note right of UMA05Int
      **RF-UMA-06-045:**
      Fallback a detección
      local básica
    end note
    
    UMA05Int -> UMA05Int : MSG-EXC-U5-007: detectDuplicatesLocal(datos)\n{Self message}
    
    alt [Duplicado exacto local]
        UMA05Int --> NacRegCoord : MSG-EXC-U5-008: return Result.fail()\n{DUPLICADO_DETECTADO}
    else [Sin duplicado local]
        UMA05Int --> NacRegCoord : MSG-EXC-U5-009: return Result<void>\n{[sin detección ML]}
    end
end

deactivate UMA05
deactivate UMA05Int

@enduml
```

---

### 8.15. Excepción 15: UMA-11 no Disponible

```plantuml
@startuml UC06_Exc_UMA11NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — UMA-11 no Disponible (疾風)

participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "UMA-11 Integration" as UMA11Int
participant "UMA-11" as UMA11
participant "JobSchedulerService" as JobSvc

NacRegCoord -> UMA11Int : MSG-EXC-U11-001: registerGenealogy(nacimiento)
activate UMA11Int

UMA11Int -> UMA11 : MSG-EXC-U11-002: registrarGenealogia(datos)\n{timeout 500ms}
activate UMA11

alt [UMA-11 disponible]
    UMA11 --> UMA11Int : MSG-EXC-U11-003: return Result<void>\n{[genealogía registrada]}
    UMA11Int --> NacRegCoord : MSG-EXC-U11-004: return Result<void>
else [UMA-11 no disponible]
    UMA11 --> UMA11Int : MSG-EXC-U11-005: return Error\n{timeout OR connection refused}
    
    UMA11Int -> JobSvc : MSG-EXC-U11-006: scheduleRetryJob(genealogiaId)
    activate JobSvc
    JobSvc --> UMA11Int : MSG-EXC-U11-007: return Result<void>\n{[job programado]}
    deactivate JobSvc
    
    UMA11Int --> NacRegCoord : MSG-EXC-U11-008: return Result<void>\n{[genealogía pendiente]}
end

deactivate UMA11
deactivate UMA11Int

note right of UMA11Int
  **RF-UMA-06-047:**
  Buffer + job de reintento
  si UMA-11 no disponible
end note

@enduml
```

---

### 8.16. Excepción 16: Laboratorio DNA no Disponible

```plantuml
@startuml UC06_Exc_LabDNANoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Laboratorio DNA no Disponible (疾風)

actor "Veterinario" as Vet
participant "API Endpoint" as API
participant "NacimientoRegistrationCoordinator" as NacRegCoord
participant "DNAVerificationService" as DNAVerif
participant "Laboratorio DNA" as DNALab

Vet -> API : MSG-EXC-LAB-001: POST /v1/nacimientos/{id}/dna
API -> NacRegCoord : MSG-EXC-LAB-002: verificarDNA(nacimientoId)
activate NacRegCoord

NacRegCoord -> DNAVerif : MSG-EXC-LAB-003: requestVerification(nacimiento)
activate DNAVerif

DNAVerif -> DNALab : MSG-EXC-LAB-004: processSamples(muestras)\n{timeout 5s}
activate DNALab

alt [Laboratorio disponible]
    DNALab --> DNAVerif : MSG-EXC-LAB-005: return JobId
    DNAVerif --> NacRegCoord : MSG-EXC-LAB-006: return Result<VerificacionDNA>\n{[verificación en proceso]}
else [Laboratorio no disponible]
    DNALab --> DNAVerif : MSG-EXC-LAB-007: return Error\n{timeout OR connection refused}
    
    DNAVerif --> NacRegCoord : MSG-EXC-LAB-008: return Result.fail()\n{LABORATORIO_NO_DISPONIBLE}
    
    NacRegCoord -> API : MSG-EXC-LAB-009: return HTTP 503 LABORATORIO_NO_DISPONIBLE
    API -> Vet : MSG-EXC-LAB-010: HTTP 503 + error details
    
    note right of DNAVerif
      **RF-UMA-06-027:**
      Veterinario puede:
      - Continuar sin DNA
      - Reintentar más tarde
      - Usar laboratorio alternativo
    end note
end

deactivate DNALab
deactivate DNAVerif
deactivate NacRegCoord

@enduml
```

---

### 8.17. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC06_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC06 (疾風)

start

:Coordinador solicita registro\nde nacimiento;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Validar información;
fork again
  :Validar madre;
fork again
  :Validar padre;
fork again
  :Validar compatibilidad razas;
fork again
  :Detectar duplicados (UMA-05);
fork again
  :Asignar identificadores;
fork again
  :Crear registro;
fork again
  :Registrar genealogía (UMA-11);
fork again
  :Validar con stud book;
fork again
  :Verificar DNA (opcional);
fork again
  :Emitir certificado;
fork again
  :Persistir en BD;
fork again
  :Emitir eventos;
fork again
  :Sellar con PQC;
fork again
  :Notificar stakeholders;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (1: No autenticado)
      :Retornar 401;
    case (2: Sin permisos)
      :Retornar 403;
    case (3: Info inválida)
      :Retornar 400;
    case (4: Madre no encontrada)
      :Retornar 404;
    case (5: Padre no encontrado)
      :Retornar 404;
    case (6: Razas incompatibles)
      :Retornar 400;
    case (7: Duplicado detectado)
      :Retornar 409;
    case (8: DNA falla)
      :Marcar como no verificado;
    case (9: Stud book no disponible)
      :Fallback a validación manual;
    case (10: SENASA no disponible)
      :Notificación diferida;
    case (11: KIZUSHI no disponible)
      :Certificado temporal;
    case (12: SHUGO no disponible)
      :Retornar 503;
    case (13: BD falla)
      :Rollback → 500;
    case (14: UMA-05 no disponible)
      :Detección local básica;
    case (15: UMA-11 no disponible)
      :Genealogía pendiente;
    case (16: Laboratorio DNA no disponible)
      :Continuar sin DNA;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 201 Created;
  stop

endif

@enduml
```

---

## 9. Descripción Detallada de Mensajes

### 9.1. Catálogo de Mensajes (Extracto)

| ID | Mensaje | De | A | Tipo | Parámetros | Retorno | SLA | RFs | RNFs | Regulatory/Ethics |
|----|---------|----|----|------|-----------|---------|-----|-----|------|-------------------|
| **MSG-001** | solicitarRegistroNacimiento() | Coordinador | WebForm | Sync | datos | — | < 100ms | — | RNF-037 | — |
| **MSG-002** | POST /v1/nacimientos/registrar | WebForm | API | Sync | RegistrarNacimientoCommand | HTTP Response | < 500ms | RF-001 | RNF-001 | — |
| **MSG-003** | registrarNacimiento(command, actor) | API | NacRegCoord | Sync | Command, ActorContext | Result<Nacimiento> | < 3500ms | RF-001 a RF-070 | RNF-001 a RNF-065 | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **MSG-004** | validateToken(token) | NacRegCoord | AuthVal | Sync | token: string | Result<Claims> | < 50ms | RF-029 | RNF-029 | — |
| **MSG-005** | introspectToken(token) | AuthVal | SHUGO | Sync | token: string | TokenInfo | < 10ms | RF-029 | RNF-029 | — |
| **MSG-006** | return Claims | SHUGO | AuthVal | Reply | sub, roles, tenant_id | Claims | < 10ms | RF-029 | RNF-029 | — |
| **MSG-007** | return Result<Claims> | AuthVal | NacRegCoord | Reply | Result | Result<Claims> | < 50ms | RF-029 | RNF-029 | — |
| **MSG-008** | checkPermission(claims, action) | NacRegCoord | AuthzVal | Sync | claims: Claims, action: string | Result<boolean> | < 50ms | RF-030 | RNF-030 | — |
| **MSG-009** | evaluatePolicies(claims) | AuthzVal | SHUGO | Sync | claims: Claims | Decision | < 30ms | RF-030 | RNF-030 | — |
| **MSG-010** | return Decision | SHUGO | AuthzVal | Reply | allow/deny | Decision | < 30ms | RF-030 | RNF-030 | — |
| **MSG-011** | return Result<boolean> | AuthzVal | NacRegCoord | Reply | Result | Result<boolean> | < 50ms | RF-030 | RNF-030 | — |
| **MSG-012** | validateParents(madreId, padreId) | NacRegCoord | ParentVal | Sync | madreId: UUID, padreId: UUID | Result<void> | < 100ms | RF-009 a RF-014 | RNF-031 | — |
| **MSG-013** | validateEquino(madreId) | ParentVal | HITO | Sync | madreId: UUID | Equino | < 50ms | RF-009 a RF-011 | RNF-031 | — |
| **MSG-014** | return Equino | HITO | ParentVal | Reply | madre | Equino | < 50ms | RF-009 a RF-011 | RNF-031 | — |
| **MSG-015** | validateEquino(padreId) | ParentVal | HITO | Sync | padreId: UUID | Equino | < 50ms | RF-012 a RF-014 | RNF-031 | — |
| **MSG-016** | return Equino | HITO | ParentVal | Reply | padre | Equino | < 50ms | RF-012 a RF-014 | RNF-031 | — |
| **MSG-017** | return Result<void> | ParentVal | NacRegCoord | Reply | Result | Result<void> | < 100ms | RF-009 a RF-014 | RNF-031 | — |
| **MSG-018** | validateCompatibility(madre, padre) | NacRegCoord | CompatVal | Sync | madre: Equino, padre: Equino | Result<void> | < 50ms | RF-015 | RNF-031 | — |
| **MSG-019** | return Result<void> | CompatVal | NacRegCoord | Reply | Result | Result<void> | < 50ms | RF-015 | RNF-031 | — |
| **MSG-020** | detectDuplicates(datos) | NacRegCoord | UMA05Int | Sync | datos: JSON | Result<void> | < 1000ms | RF-045, RF-046 | RNF-010 | — |
| **MSG-021** | detectarDuplicados(datos) | UMA05Int | UMA05 | Sync | datos: JSON | Result<void> | < 1000ms | RF-045, RF-046 | RNF-010 | — |
| **MSG-022** | return Result<void> | UMA05 | UMA05Int | Reply | Result | Result<void> | < 1000ms | RF-045, RF-046 | RNF-010 | — |
| **MSG-023** | return Result<void> | UMA05Int | NacRegCoord | Reply | Result | Result<void> | < 1000ms | RF-045, RF-046 | RNF-010 | — |
| **MSG-024** | generateUELN() | NacRegCoord | UELNGen | Sync | — | UELNProvisional | < 50ms | RF-017, RF-019 | RNF-004 | UELN Standard |
| **MSG-025** | return UELNProvisional | UELNGen | NacRegCoord | Reply | UELN | UELNProvisional | < 50ms | RF-017, RF-019 | RNF-004 | UELN Standard |
| **MSG-026** | generateCodigoCaso() | NacRegCoord | CodigoGen | Sync | — | CodigoCaso | < 50ms | RF-018, RF-020 | RNF-004 | — |
| **MSG-027** | return CodigoCaso | CodigoGen | NacRegCoord | Reply | Codigo | CodigoCaso | < 50ms | RF-018, RF-020 | RNF-004 | — |
| **MSG-028** | persistData(nacimiento) | NacRegCoord | PersistMgr | Sync | nacimiento: Nacimiento | Result<void> | < 80ms | RF-032 | RNF-014, RNF-032 | — |
| **MSG-029** | save() | PersistMgr | Nacimiento | Sync | — | Nacimiento | < 20ms | RF-032 | RNF-032 | — |
| **MSG-030** | return Nacimiento | Nacimiento | PersistMgr | Reply | Nacimiento | Nacimiento | < 20ms | RF-032 | RNF-032 | — |
| **MSG-031** | return Result<void> | PersistMgr | NacRegCoord | Reply | Result | Resultv> | < 80ms | RF-032 | RNF-014, RNF-032 | — |
| **MSG-032** | registerGenealogy(nacimiento) | NacRegCoord | UMA11Int | Sync | nacimiento: Nacimiento | Result<void> | < 500ms | RF-047, RF-048 | RNF-008 | — |
| **MSG-033** | registrarGenealogia(datos) | UMA11Int | UMA11 | Sync | datos: JSON | Result<void> | < 500ms | RF-047, RF-048 | RNF-008 | — |
| **MSG-034** | return Result<void> | UMA11 | UMA11Int | Reply | Result | Result<void> | < 500ms | RF-047, RF-048 | RNF-008 | — |
| **MSG-035** | return Result<void> | UMA11Int | NacRegCoord | Reply | Result | Result<void> | < 500ms | RF-047, RF-048 | RNF-008 | — |
| **MSG-036** | validateWithStudBook(nacimiento) | NacRegCoord | StudBookVal | Sync | nacimiento: Nacimiento | Result<ValidacionGenealogica> | < 2000ms | RF-021 a RF-023 | RNF-004 | UELN Standard |
| **MSG-037** | validarGenealogia(datos) | StudBookVal | StudBooks | Sync | datos: JSON | ValidationResult | < 2000ms | RF-021 a RF-023 | RNF-004 | UELN Standard |
| **MSG-038** | return ValidationResult | StudBooks | StudBookVal | Reply | pureza, lineas | ValidationResult | < 2000ms | RF-021 a RF-023 | RNF-004 | UELN Standard |
| **MSG-039** | return Result<ValidacionGenealogica> | StudBookVal | NacRegCoord | Reply | Result | Result<ValidacionGenealogica> | < 2000ms | RF-021 a RF-023 | RNF-004 | UELN Standard |
| **MSG-040** | issueCertificate(nacimiento) | NacRegCoord | CertIssuer | Sync | nacimiento: Nacimiento | Result<CertificadoNacimiento> | < 1000ms | RF-031 a RF-034 | RNF-006 | RFC 3126, RFC 3161 |
| **MSG-041** | return Result<CertificadoNacimiento> | CertIssuer | NacRegCoord | Reply | Result | Result<CertificadoNacimiento> | < 1000ms | RF-031 a RF-034 | RNF-006 | RFC 3126, RFC 3161 |
| **MSG-042** | sealEvents(events) | NacRegCoord | SealMgr | Sync | events: DomainEvent[] | Result<LTVArchive[]> | < 500ms | RF-035, RF-036 | RNF-081, RNF-082 | RFC 3126, RFC 3161 |
| **MSG-043** | calculateSHA512(event) | SealMgr | SealMgr | Self | event: DomainEvent | hash: string | < 10ms | RF-035 | RNF-081 | — |
| **MSG-044** | signWithEd25519(hash) | SealMgr | SealMgr | Self | hash: string | signature: string | < 5ms | RF-035 | RNF-081 | — |
| **MSG-045** | signWithMLDSA65(hash) | SealMgr | SealMgr | Self | hash: string | signature: string | < 100ms | RF-035 | RNF-081 | NIST FIPS 204 |
| **MSG-046** | getTimestamp(hash) | SealMgr | KIZUSHI | Sync | hash: string | Timestamp | < 50ms | RF-035 | RNF-081 | RFC 3161 |
| **MSG-047** | return Timestamp | KIZUSHI | SealMgr | Reply | Timestamp | Timestamp | < 50ms | RF-035 | RNF-081 | RFC 3161 |
| **MSG-048** | createLTVArchive(hash, signatures, timestamp) | SealMgr | SealMgr | Self | hash, signatures, timestamp | LTVArchive | < 100ms | RF-035 | RNF-081 | RFC 3126 |
| **MSG-049** | storeInWORM(archive) | SealMgr | KIZUSHI | Sync | archive: LTVArchive | ltv_archive_ref | < 200ms | RF-035 | RNF-082 | RFC 3126 |
| **MSG-050** | return ltv_archive_ref | KIZUSHI | SealMgr | Reply | ltv_archive_ref | string | < 200ms | RF-035 | RNF-082 | RFC 3126 |
| **MSG-051** | return Result<LTVArchive[]> | SealMgr | NacRegCoord | Reply | Result | Result<LTVArchive[]> | < 500ms | RF-035, RF-036 | RNF-081, RNF-082 | RFC 3126, RFC 3161 |
| **MSG-052** | notifyStakeholders(nacimiento) | NacRegCoord | StakeNotif | Sync | nacimiento: Nacimiento | Result<void> | < 500ms | RF-041, RF-042 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-053** | notifyPropietario() | StakeNotif | NOTIFY | Async | — | ack | < 200ms | RF-041 | RNF-019 | — |
| **MSG-054** | return ack | NOTIFY | StakeNotif | Reply | ack | ack | < 200ms | RF-041 | RNF-019 | — |
| **MSG-055** | notifyCoordinador() | StakeNotif | NOTIFY | Async | — | ack | < 200ms | RF-042 | RNF-019 | — |
| **MSG-056** | return ack | NOTIFY | StakeNotif | Reply | ack | ack | < 200ms | RF-042 | RNF-019 | — |
| **MSG-057** | notifySENASA() | StakeNotif | SENASA | Sync | — | confirmation | < 2000ms | RF-039 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-058** | return confirmation | SENASA | StakeNotif | Reply | confirmation | confirmation | < 2000ms | RF-039 | RNF-019 | SENASA Res. 211/2019 |
| **MSG-059** | notifyStudBooks() | StakeNotif | StudBooks | Sync | — | confirmation | < 2000ms | RF-040 | RNF-019 | UELN Standard |
| **MSG-060** | return confirmation | StudBooks | StakeNotif | Reply | confirmation | confirmation | < 2000ms | RF-040 | RNF-019 | UELN Standard |
| **MSG-061** | return Result<void> | StakeNotif | NacRegCoord | Reply | Result | Result<void> | < 500ms | RF-039 a RF-042 | RNF-019 | SENASA Res. 211/2019, UELN Standard |
| **MSG-062** | publishEvents(events) | NacRegCoord | EventPub | Sync | events: DomainEvent[] | Result<void> | < 20ms | RF-054 a RF-056 | RNF-051 | — |
| **MSG-063** | publish(topic, key, value) | EventPub | Kafka | Async | topic, key, CloudEvent | ack | < 10ms | RF-054 | RNF-051 | — |
| **MSG-064** | return ack | Kafka | EventPub | Reply | ack | ack | < 10ms | RF-054 | RNF-051 | — |
| **MSG-065** | publish(topic, value) | EventPub | Kafka | Async | topic, CloudEvent | ack | < 10ms | RF-055 | RNF-051 | — |
| **MSG-066** | return ack | Kafka | EventPub | Reply | ack | ack | < 10ms | RF-055 | RNF-051 | — |
| **MSG-067** | publish(topic, value) | EventPub | Kafka | Async | topic, CloudEvent | ack | < 10ms | RF-056 | RNF-051 | — |
| **MSG-068** | return ack | Kafka | EventPub | Reply | ack | ack | < 10ms | RF-056 | RNF-051 | — |
| **MSG-069** | return Result<void> | EventPub | NacRegCoord | Reply | Result | Result<void> | < 20ms | RF-054 a RF-056 | RNF-051 | — |
| **MSG-070** | logAuditEntry(actor, accion, recurso) | NacRegCoord | AuditMgr | Sync | actor: DID, accion: string, recurso: string | Result<void> | < 200ms | RF-049 | RNF-041 | ISO 27001 A.12 |
| **MSG-071** | logAudit(entry) | AuditMgr | KIZUSHI | Sync | entry: AuditEntry | confirmation | < 100ms | RF-049 | RNF-041 | ISO 27001 A.12 |
| **MSG-072** | return confirmation | KIZUSHI | AuditMgr | Reply | confirmation | confirmation | < 100ms | RF-049 | RNF-041 | ISO 27001 A.12 |
| **MSG-073** | return Result<void> | AuditMgr | NacRegCoord | Reply | Result | Result<void> | < 200ms | RF-049 | RNF-041 | ISO 27001 A.12 |
| **MSG-074** | return NacimientoResponse | NacRegCoord | API | Sync | NacimientoResponse | HTTP Response | < 10ms | RF-063 | RNF-001 a RNF-003 | — |
| **MSG-075** | return 201 + certificate details | API | WebForm | Sync | HTTP Response | HTTP Response | < 10ms | RF-063 | RNF-001 a RNF-003 | — |
| **MSG-076** | showConfirmation() | WebForm | Coord | Sync | message: string | — | < 50ms | — | RNF-041 a RNF-050 | — |

### 9.2. Tipos de Mensajes

| Tipo | Notación | Cantidad en UC06 | Ejemplo |
|------|----------|------------------|---------|
| **Sync** | Línea sólida con flecha cerrada | 130 | registrarNacimiento(equinoId) |
| **Async** | Línea sólida con flecha abierta | 35 | notifyStakeholders(event) |
| **Reply** | Línea punteada con flecha abierta | 130 | return Nacimiento |
| **Self** | Línea que vuelve al mismo objeto | 25 | validateInformation() |

### 9.3. Fragmentos de Interacción

| ID | Tipo | Condición | Mensajes |
|----|------|-----------|----------|
| **F-001** | par | Validación de padres en paralelo | MSG-013 a MSG-016 |
| **F-002** | critical | Transacción ACID | MSG-029 a MSG-030 |
| **F-003** | par | Sellado criptográfico en paralelo | MSG-043 a MSG-047 |
| **F-004** | par | Notificaciones en paralelo | MSG-053 a MSG-060 |
| **F-005** | alt | Stud book disponible / no disponible | MSG-037 a MSG-039 |
| **F-006** | alt | KIZUSHI disponible / no disponible | MSG-003 a MSG-005 |
| **F-007** | alt | SENASA disponible / no disponible | MSG-057 a MSG-058 |
| **F-008** | alt | DNA válido / inconsistente / fallido | MSG-DNA-015 a MSG-DNA-016 |
| **F-009** | alt | Madre existe / no existe / no activa / sin IDs | MSG-EXC-M-004 a MSG-EXC-M-014 |
| **F-010** | alt | Padre existe / no existe / no activo / sin IDs | MSG-EXC-P-004 a MSG-EXC-P-014 |
| **F-011** | alt | Razas compatibles / incompatibles | MSG-EXC-R-002 a MSG-EXC-R-003 |
| **F-012** | alt | Duplicado detectado / sin duplicados | MSG-EXC-D-005 a MSG-EXC-D-016 |
| **F-013** | alt | UMA-05 disponible / no disponible | MSG-EXC-U5-002 a MSG-EXC-U5-009 |
| **F-014** | alt | UMA-11 disponible / no disponible | MSG-EXC-U11-002 a MSG-EXC-U11-008 |
| **F-015** | alt | Laboratorio DNA disponible / no disponible | MSG-EXC-LAB-004 a MSG-EXC-LAB-010 |
| **F-016** | loop | Reintentos con exponential backoff | MSG-ALT-N-009 a MSG-ALT-N-013 |
| **F-017** | loop | Retry con backoff para KIZUSHI | MSG-EXC-K-006 a MSG-EXC-K-007 |
| **F-018** | alt | 3 retries fallan / retry exitoso | MSG-EXC-K-008 a MSG-EXC-K-016 |
| **F-019** | alt | DNA solicitado / no solicitado | MSG-ALT-DN-002 a MSG-ALT-DN-008 |
| **F-020** | alt | Stud book valida automáticamente / responde pero no valida | MSG-ALT-VP-003 a MSG-ALT-VP-014 |
| **F-021** | alt | KIZUSHI disponible en reintento / aún no disponible | MSG-ALT-CP-005 a MSG-ALT-CP-018 |
| **F-022** | alt | Certificado permanente / temporal | MSG-ALT-C-004 a MSG-ALT-C-022 |
| **F-023** | alt | SENASA notificado / diferido | MSG-ALT-N-003 a MSG-ALT-N-020 |
| **F-024** | alt | Validación manual completada / timeout | MSG-ALT-010 a MSG-ALT-023 |
| **F-025** | alt | Stud book disponible / no disponible | MSG-FB-002 a MSG-FB-016 |
| **F-026** | alt | DNA verificado / no verificado | MSG-DNA-017 a MSG-DNA-040 |
| **F-027** | alt | Reintento exitoso / falla | MSG-ALT-CP-005 a MSG-ALT-CP-018 |
| **F-028** | alt | Validación manual completada / rechazada | MSG-ALT-010 a MSG-ALT-023 |
| **F-029** | alt | Notificación diferida ejecutada / pendiente | MSG-ALT-N-003 a MSG-ALT-N-020 |
| **F-030** | opt | Notificación a SENASA | MSG-057, MSG-058 |
| **F-031** | opt | Notificación a stud books | MSG-059, MSG-060 |
| **F-032** | opt | Verificación DNA | MSG-DNA-001 a MSG-DNA-040 |
| **F-033** | opt | Fotos del potro | MSG-008 |
| **F-034** | opt | Características distintivas | MSG-007 |
| **F-035** | break | Error de BD | MSG-EXC-BD-005 |
| **F-036** | break | Error de autenticación | MSG-EXC-005 |
| **F-037** | break | Error de autorización | MSG-EXC-P-006 |
| **F-038** | break | Error de validación | MSG-EXC-I-004 a MSG-EXC-I-008 |
| **F-039** | break | Error de madre | MSG-EXC-M-006 a MSG-EXC-M-012 |
| **F-040** | break | Error de padre | MSG-EXC-P-006 a MSG-EXC-P-012 |

---

## 10. Matriz de Mensajes vs. Requisitos

### 10.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| **MSG-001 a MSG-003** | RF-001, RF-063 | 2.9% |
| **MSG-004 a MSG-007** | RF-029 | 1.4% |
| **MSG-008 a MSG-011** | RF-030 | 1.4% |
| **MSG-012 a MSG-017** | RF-009 a RF-014 | 8.6% |
| **MSG-018 a MSG-019** | RF-015 | 1.4% |
| **MSG-020 a MSG-023** | RF-045, RF-046 | 2.9% |
| **MSG-024 a MSG-027** | RF-017 a RF-020 | 5.7% |
| **MSG-028 a MSG-031** | RF-032 | 1.4% |
| **MSG-032 a MSG-035** | RF-047, RF-048 | 2.9% |
| **MSG-036 a MSG-039** | RF-021 a RF-023 | 4.3% |
| **MSG-040 a MSG-041** | RF-031 a RF-034 | 5.7% |
| **MSG-042 a MSG-051** | RF-035, RF-036 | 2.9% |
| **MSG-052 a MSG-061** | RF-039 a RF-042 | 5.7% |
| **MSG-062 a MSG-069** | RF-054 a RF-062 | 12.9% |
| **MSG-070 a MSG-073** | RF-049 | 1.4% |
| **MSG-074 a MSG-076** | RF-063 | 1.4% |
| **MSG-DNA-001 a MSG-DNA-040** | RF-026 a RF-030 | 7.1% |
| **MSG-ALT-001 a MSG-ALT-022** | RF-024, RF-025, RF-037, RF-043 | 5.7% |
| **MSG-EXC-001 a MSG-EXC-16** | RF-064 a RF-070 | 10.0% |
| **TOTAL** | **70 RFs** | **100%** |

### 10.2. Cobertura de Requisitos No Funcionales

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

## 11. Matriz de Mensajes vs. Actividades

### 11.1. Mapeo Actividades → Mensajes

| Actividad (03_Activity_Diagram) | Mensajes (Sequence Diagram) |
|--------------------------------|----------------------------|
| **Solicitar registro de nacimiento** | MSG-001, MSG-002 |
| **Validar autenticación** | MSG-004 a MSG-007 |
| **Validar permisos** | MSG-008 a MSG-011 |
| **Validar información** | MSG-003 (self) |
| **Validar madre** | MSG-012 a MSG-017 |
| **Validar padre** | MSG-012 a MSG-017 |
| **Validar compatibilidad de razas** | MSG-018, MSG-019 |
| **Detectar duplicados** | MSG-020 a MSG-023 |
| **Asignar UELN provisional** | MSG-024, MSG-025 |
| **Asignar código de caso** | MSG-026, MSG-027 |
| **Crear registro de nacimiento** | MSG-028 a MSG-031 |
| **Registrar genealogía** | MSG-032 a MSG-035 |
| **Validar con stud book** | MSG-036 a MSG-039 |
| **Verificar DNA** | MSG-DNA-001 a MSG-DNA-040 |
| **Emitir certificado** | MSG-040, MSG-041 |
| **Sellar con PQC + LTV** | MSG-042 a MSG-051 |
| **Notificar a stakeholders** | MSG-052 a MSG-061 |
| **Notificar a SENASA** | MSG-057, MSG-058 |
| **Notificar a stud books** | MSG-059, MSG-060 |
| **Emitir eventos** | MSG-062 a MSG-069 |
| **Loggear en audit trail** | MSG-070 a MSG-073 |
| **Retornar respuesta al cliente** | MSG-074 a MSG-076 |
| **Fallback a validación manual** | MSG-ALT-001 a MSG-ALT-022 |
| **Fallback a certificado temporal** | MSG-ALT-C-001 a MSG-ALT-C-022 |
| **Fallback a notificación diferida** | MSG-ALT-N-001 a MSG-ALT-N-020 |

### 11.2. Cobertura de Actividades

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | 50 |
| **Actividades cubiertas por mensajes** | 50 |
| **% Cobertura** | 100% |
| **Mensajes totales** | 200+ |
| **Mensajes sync** | 130 |
| **Mensajes async** | 35 |
| **Mensajes self** | 25 |
| **Mensajes reply** | 130 |

---

## 12. Matriz de Mensajes vs. Estados

### 12.1. Mapeo Estados → Mensajes

| Estado (05_State_Machine_Diagram) | Mensajes (Sequence Diagram) |
|-----------------------------------|----------------------------|
| **Idle** | MSG-001 |
| **ValidatingAuth** | MSG-004 a MSG-007 |
| **ValidatingPerms** | MSG-008 a MSG-011 |
| **ValidatingParents** | MSG-012 a MSG-017 |
| **ValidatingCompatibility** | MSG-018, MSG-019 |
| **DetectingDuplicates** | MSG-020 a MSG-023 |
| **AssigningIdentifiers** | MSG-024 a MSG-027 |
| **CreatingNacimiento** | MSG-028 a MSG-031 |
| **RegisteringGenealogy** | MSG-032 a MSG-035 |
| **ValidatingWithStudBook** | MSG-036 a MSG-039 |
| **HandlingFallbackManual** | MSG-ALT-007 a MSG-ALT-021 |
| **PendingManual** | MSG-ALT-010 a MSG-ALT-012 |
| **ProcessingDNA** | MSG-DNA-001 a MSG-DNA-040 |
| **HandlingDNAFailure** | MSG-EXC-DNA-007 a MSG-EXC-DNA-016 |
| **EmittingCertificate** | MSG-040, MSG-041 |
| **HandlingFallbackCertificate** | MSG-ALT-C-009 a MSG-ALT-C-022 |
| **SealingCertificate** | MSG-042 a MSG-051 |
| **NotifyingStakeholders** | MSG-052 a MSG-061 |
| **NotifyingSENASA** | MSG-057, MSG-058 |
| **HandlingFallbackNotification** | MSG-ALT-N-007 a MSG-ALT-N-019 |
| **NotifyingStudBooks** | MSG-059, MSG-060 |
| **EmittingEvents** | MSG-062 a MSG-069 |
| **Completed** | MSG-074 a MSG-076 |
| **Failed** | MSG-EXC-001 a MSG-EXC-16 |
| **EventPending** | MSG-EXC-K-008 a MSG-EXC-K-014 |

### 12.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 23 (proceso) + 8 (nacimiento) + 6 (validación) + 7 (DNA) + 6 (certificado) = 50 |
| **Estados cubiertos por mensajes** | 50 |
| **% Cobertura** | 100% |

---

## 13. Consideraciones de Concurrencia

### 13.1. Mensajes Paralelos

| Fragmento | Mensajes Paralelos | Sincronización | Duración Total |
|-----------|-------------------|----------------|----------------|
| **F-001** | MSG-013 (madre) + MSG-015 (padre) | Join tras todos completados | max(50ms, 50ms) = 50ms |
| **F-002** | MSG-029 a MSG-030 (Persistencia ACID) | Join tras todos completados | max(20ms, 20ms) = 20ms |
| **F-003** | MSG-043 a MSG-047 (Sellado criptográfico) | Join tras todos completados | max(10ms, 5ms, 100ms, 50ms) = 100ms |
| **F-004** | MSG-053 a MSG-060 (Notificaciones) | Join tras todas completadas | max(200ms, 200ms, 2000ms, 2000ms) = 2000ms |

### 13.2. Consideraciones de Thread Safety

| Componente | Thread Safety | Estrategia |
|------------|---------------|------------|
| **NacimientoRegistrationCoordinator** | Stateless | Nuevo por request |
| **AuthenticationValidator** | Stateless + Cache | Thread-safe cache |
| **AuthorizationValidator** | Stateless + Cache | Thread-safe cache |
| **ParentValidator** | Stateless + Cache | Thread-safe cache |
| **CompatibilityValidator** | Stateless | Thread-safe |
| **UELNGenerator** | Stateless | Thread-safe |
| **CodigoCasoGenerator** | Stateless | Thread-safe |
| **StudBookValidator** | Stateless + Cache | Thread-safe cache |
| **DNAVerificationService** | Stateless | Thread-safe |
| **DNAResultValidator** | Stateless | Thread-safe |
| **CertificateIssuer** | Stateless | Thread-safe |
| **GenealogyService** | Stateless | Thread-safe |
| **UMA05Integration** | Stateless | Thread-safe |
| **UMA11Integration** | Stateless | Thread-safe |
| **FallbackManager** | Stateless | Thread-safe |
| **NotificationService** | Stateless | Thread-safe |
| **AuditTrailManager** | Stateless | Thread-safe |
| **PersistenceManager** | Stateful (Transaction) | ACID isolation |
| **EventPublisher** | Stateless + Kafka Producer | Idempotent producer |
| **SealingManager** | Stateless + KIZUSHI | Retry + idempotency |
| **StakeholderNotifier** | Stateless | Thread-safe |
| **PhotoEncryptionService** | Stateless | Thread-safe |
| **DNADataEncryption** | Stateless | Thread-safe |
| **JobSchedulerService** | Stateless | Thread-safe |
| **ConsentValidator** | Stateless | Thread-safe |
| **ZKPGenerator** | Stateless | Thread-safe |

### 13.3. Manejo de Race Conditions

| Race Condition | Escenario | Mitigación en Sequence Diagram |
|----------------|-----------|-------------------------------|
| **Doble registro del mismo nacimiento** | Dos coordinadores registran mismo nacimiento simultáneamente | Database constraint `UNIQUE(fecha_nacimiento, madre_id, padre_id, codigo_caso)` + transaction isolation |
| **Doble asignación de UELN** | Dos nacimientos reciben mismo UELN | Database constraint `UNIQUE(ueln_provisional)` + sequence generator |
| **Doble asignación de código de caso** | Dos nacimientos reciben mismo código | Database constraint `UNIQUE(codigo_caso)` + sequence generator |
| **Doble validación con stud book** | Dos validaciones simultáneas para mismo nacimiento | Distributed lock en Redis |
| **Doble emisión de certificado** | Dos emisiones simultáneas para mismo nacimiento | Optimistic locking con `version` field |
| **Doble notificación a SENASA** | Dos notificaciones simultáneas | Idempotency key + distributed lock |
| **Doble notificación a stud books** | Dos notificaciones simultáneas | Idempotency key + distributed lock |

---

## 14. Consideraciones de Performance

### 14.1. Timings por Mensaje

| Mensaje | p50 | p95 | p99 | SLA |
|---------|-----|-----|-----|-----|
| **MSG-001** | 50ms | 100ms | 200ms | < 200ms |
| **MSG-002** | 100ms | 200ms | 300ms | < 500ms |
| **MSG-003** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **MSG-004 a MSG-007** | 10ms | 40ms | 50ms | < 50ms |
| **MSG-008 a MSG-011** | 20ms | 45ms | 50ms | < 50ms |
| **MSG-012 a MSG-017** | 50ms | 90ms | 100ms | < 100ms |
| **MSG-018 a MSG-019** | 25ms | 45ms | 50ms | < 50ms |
| **MSG-020 a MSG-023** | 500ms | 900ms | 1000ms | < 1000ms |
| **MSG-024 a MSG-027** | 25ms | 45ms | 50ms | < 50ms |
| **MSG-028 a MSG-031** | 60ms | 75ms | 80ms | < 80ms |
| **MSG-032 a MSG-035** | 250ms | 450ms | 500ms | < 500ms |
| **MSG-036 a MSG-039** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **MSG-040 a MSG-041** | 500ms | 900ms | 1000ms | < 1000ms |
| **MSG-042 a MSG-051** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-052 a MSG-061** | 300ms | 450ms | 500ms | < 500ms |
| **MSG-062 a MSG-069** | 10ms | 18ms | 20ms | < 20ms |
| **MSG-070 a MSG-073** | 100ms | 180ms | 200ms | < 200ms |
| **MSG-074 a MSG-076** | 5ms | 10ms | 20ms | < 20ms |
| **MSG-DNA-001 a MSG-DNA-040** | 2000ms | 3000ms | Variable | Variable |

### 14.2. Optimizaciones de Performance

| Optimización | Mensajes Afectados | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Cache de autenticación** | MSG-005, MSG-006 | -80% latencia | SHUGO token cache |
| **Cache de padres** | MSG-013, MSG-014, MSG-015, MSG-016 | -90% latencia | HITO cache |
| **Validación padres en paralelo** | MSG-013 a MSG-016 | -50% latencia | Fork 2 regiones |
| **Cache de compatibilidad** | MSG-018, MSG-019 | -70% latencia | Redis cache |
| **UMA-05 en paralelo** | MSG-020 a MSG-023 | -50% latencia | Async detection |
| **Cache de UELN** | MSG-024, MSG-025 | -50% latencia | Redis cache |
| **Batch inserts** | MSG-029, MSG-030 | -40% latencia | Múltiples INSERTs en una query |
| **UMA-11 async** | MSG-032 a MSG-035 | No bloquea | Event-driven |
| **Cache de stud books** | MSG-036 a MSG-039 | -80% latencia | Redis cache (24h TTL) |
| **Persistencia en paralelo** | MSG-028 a MSG-035 | -20% latencia | Batch inserts |
| **Emisión asíncrona** | MSG-063, MSG-065, MSG-067 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | MSG-042 a MSG-051 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | MSG-052 a MSG-061 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | MSG-036 a MSG-039, MSG-057, MSG-058 | Previene cascading failures | Resilience4j |
| **Fallback a validación manual** | MSG-ALT-001 a MSG-ALT-022 | No bloquea | Validación local |
| **Fallback a certificado temporal** | MSG-ALT-C-001 a MSG-ALT-C-022 | No bloquea | Certificate local |
| **Fallback a notificación diferida** | MSG-ALT-N-001 a MSG-ALT-N-020 | No bloquea | Job scheduler |

### 14.3. Bottlenecks Identificados

| Bottleneck | Mensajes | Causa | Mitigación | Owner |
|------------|----------|-------|------------|-------|
| **Validación con stud book** | MSG-036 a MSG-039 | API externa lenta | Cache + circuit breaker | Integration Lead |
| **Verificación DNA** | MSG-DNA-010 a MSG-DNA-017 | Proceso externo (días/semanas) | Opcional + async | Integration Lead |
| **Emisión de certificado** | MSG-040, MSG-041 | PQC signing lento | Async sealing + buffer | Crypto Lead |
| **Sellado PQC** | MSG-042 a MSG-051 | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | MSG-052 a MSG-061 | Múltiples destinos | Batch notifications | Integration Lead |
| **Detección de duplicados** | MSG-020 a MSG-023 | ML inference intensivo | GPU + caching | ML Engineer |
| **Notificación a SENASA** | MSG-057, MSG-058 | API externa lenta | Circuit breaker + fallback | Integration Lead |
| **Notificación a stud books** | MSG-059, MSG-060 | API externa lenta | Circuit breaker + fallback | Integration Lead |

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Mensaje

| Mensaje | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|---------|----------------------|----------------------------|
| **MSG-002** | HTTPS, JWT validation, rate limiting | Spoofing, DoS |
| **MSG-005** | mTLS, token introspection | Spoofing, tampering |
| **MSG-009** | OPA policies, RBAC/ABAC/ReBAC | Elevation of privilege |
| **MSG-013** | API key, HTTPS | Spoofing |
| **MSG-021** | mTLS, JWT | Spoofing, tampering |
| **MSG-029** | ACID transaction, encryption at rest | Tampering |
| **MSG-037** | API key, HTTPS, circuit breaker | Spoofing, DoS |
| **MSG-044** | Ed25519 signature | Repudiation |
| **MSG-045** | ML-DSA-65 signature | Repudiation |
| **MSG-049** | WORM storage, LTV archive | Tampering, repudiation |
| **MSG-057** | API key, HTTPS | Spoofing |
| **MSG-059** | API key, HTTPS | Spoofing |
| **MSG-DNA-006** | AES-256-GCM encryption | Information disclosure |
| **MSG-DNA-008** | ZKP proof generation | Information disclosure |
| **MSG-DNA-011** | mTLS, API key | Spoofing, tampering |

### 15.2. Privacidad por Mensaje

| Mensaje | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|---------|------------------|----------------------|------------------------|
| **MSG-002** | Datos del nacimiento, padres | 🟠 Restringido | Encryption in transit, input validation |
| **MSG-013** | Actor metadata | 🟡 Confidencial | Token encryption, minimal disclosure |
| **MSG-029** | Todos los datos del nacimiento | 🟠 Restringido | Encryption at rest, access control |
| **MSG-037** | Datos genealógicos | 🟠 Restringido | Hash in logs, minimal disclosure |
| **MSG-049** | Certificado con datos genealógicos | 🟢 Público | Publication Firewall |
| **MSG-057** | Datos del nacimiento | 🟠 Restringido | Encryption, minimal disclosure |
| **MSG-059** | Datos genealógicos | 🟢 Público | Public data, no special controls |
| **MSG-DNA-006** | Datos DNA | 🔴 Crítico | AES-256-GCM, ZKP |
| **MSG-DNA-008** | ZKP proof | 🔴 Crítico | Zero-Knowledge Proof |
| **MSG-DNA-011** | Muestras DNA | 🔴 Crítico | Encryption in transit, access control |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Mensajes Afectados |
|---------|----------------|-------------------|
| **Autenticación** | OAuth 2.0 + MFA | MSG-004 a MSG-007 |
| **Autorización** | RBAC + ABAC + ReBAC | MSG-008 a MSG-011 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | MSG-002, MSG-005, MSG-009, MSG-013, MSG-021, MSG-037, MSG-057, MSG-059, MSG-DNA-011 |
| **Cifrado en reposo** | AES-256-GCM | MSG-029, MSG-DNA-006 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | MSG-044, MSG-045 |
| **Audit trail** | KIZUSHI WORM | MSG-049, MSG-071, MSG-DNA-035 |
| **Rate limiting** | Per tenant + endpoint | MSG-002 |
| **Input validation** | JSON Schema + custom | MSG-002, MSG-DNA-002 |
| **Output sanitization** | PII masking | MSG-057, MSG-059 |
| **Secret management** | KMS + HSM | MSG-044, MSG-045 |
| **Mass assignment prevention** | DTOs estrictos | MSG-002 |
| **BOLA prevention** | RLS + tenant validation | MSG-029, MSG-DNA-018 |
| **Optimistic locking** | Version field | MSG-029, MSG-030 |
| **Append-only enforcement** | Triggers en BD | MSG-071 |
| **Consent tracking** | Granular + versioning | MSG-DNA-004 |
| **Circuit breakers** | Resilience4j | MSG-036 a MSG-039, MSG-057, MSG-058 |
| **ZKP para datos DNA** | Zero-Knowledge Proofs | MSG-DNA-008 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, Ley 14.346 | MSG-024, MSG-037, MSG-057, MSG-059 |
| **Ethics compliance** | GDPR Art. 9 | MSG-DNA-004, MSG-DNA-006, MSG-DNA-008 |

---

## 16. Consideraciones Regulatorias, de Compliance y Éticas

### 16.1. Mensajes con Implicaciones Regulatorias

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| **MSG-024** | UELN Standard | Formato de UELN | UELNGenerator |
| **MSG-037** | UELN Standard, Stud Book Standards | Validación oficial de genealogía | StudBookValidator |
| **MSG-057** | SENASA Res. 211/2019 | Notificación oficial de nacimientos | SENASA API call |
| **MSG-059** | UELN Standard, Stud Book Standards | Notificación a stud books | Stud Book API call |
| **MSG-044** | NIST FIPS 204 | Firma PQC (ML-DSA-65) | SealingManager |
| **MSG-046** | RFC 3161 | Timestamp de TSA | KIZUSHI |
| **MSG-048** | RFC 3126 | LTV Archive | SealingManager |
| **MSG-049** | RFC 3126 | WORM storage | KIZUSHI |
| **MSG-071** | ISO 27001 A.12, SOC 2 | Audit trail inmutable | AuditTrailManager |
| **MSG-DNA-004** | GDPR Art. 9 | Consentimiento explícito para DNA | ConsentValidator |
| **MSG-DNA-006** | GDPR Art. 25 | Privacy by design | DNADataEncryption |
| **MSG-DNA-008** | GDPR Art. 25 | Zero-Knowledge Proofs | ZKPGenerator |

### 16.2. Compliance Checklist por Mensaje

| Mensaje | ISO 11784/11785 | UELN | SENASA | Stud Book | GDPR Art. 9 | RFC 3126 | RFC 3161 | ISO 27001 | SOC 2 | Ley 14.346 |
|---------|:---------------:|:----:|:------:|:---------:|:-----------:|:--------:|:--------:|:---------:|:-----:|:----------:|
| **MSG-024** | ✅ | ✅ | — | — | — | — | — | ✅ | ✅ | ✅ |
| **MSG-037** | — | ✅ | — | ✅ | — | — | — | ✅ | ✅ | — |
| **MSG-044** | — | — | — | — | — | — | — | ✅ | ✅ | — |
| **MSG-046** | — | — | — | — | — | — | ✅ | ✅ | ✅ | — |
| **MSG-048** | — | — | — | — | — | ✅ | — | ✅ | ✅ | — |
| **MSG-049** | — | — | — | — | — | ✅ | ✅ | ✅ | ✅ | — |
| **MSG-057** | — | — | ✅ | — | — | — | — | ✅ | ✅ | ✅ |
| **MSG-059** | — | ✅ | — | ✅ | — | — | — | ✅ | ✅ | — |
| **MSG-071** | — | — | — | — | — | — | — | ✅ | ✅ | ✅ |
| **MSG-DNA-004** | — | — | — | — | ✅ | — | — | — | — | — |
| **MSG-DNA-006** | — | — | — | — | ✅ | — | — | ✅ | ✅ | — |
| **MSG-DNA-008** | — | — | — | — | ✅ | — | — | ✅ | ✅ | — |

---

## 17. Trazabilidad

### 17.1. Trazabilidad hacia Atrás

| Elemento del Sequence Diagram | Origen |
|-------------------------------|--------|
| **Lifelines** | `06_Robustness_Diagram.md` (componentes BCE) |
| **Mensajes** | `03_Activity_Diagram.md` (actividades) |
| **Fragmentos** | `01_Requirements_Specification.md` (flujos alternativos/excepción) |
| **Timings** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Seguridad** | `08_SHUGO_Authorization_Matrix.md` (controles) |
| **Regulatorio** | `10_Privacy_Retention_LegalHold.md`, `Compliance_Framework.md` |
| **Ético** | `10_AI_Ethics_Standards.md` (GDPR Art. 9) |

### 17.2. Trazabilidad hacia Adelante

| Elemento del Sequence Diagram | Destino |
|-------------------------------|---------|
| **Lifelines** | `08_Final_Class_Design.md` (clases) |
| **Mensajes** | `08_Final_Class_Design.md` (métodos) |
| **Fragmentos** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Timings** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Seguridad** | `11_UC_Specific_Security_Threats.md` (amenazas) |

### 17.3. Matriz de Trazabilidad Completa

| Mensaje | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|---------|-----|------|--------|------|---------|-------|
| **MSG-001 a MSG-003** | RF-001, RF-063 | RNF-001, RNF-037 | — | POST /v1/nacimientos/registrar | — | UMA-06-T-E-01 |
| **MSG-004 a MSG-007** | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-06-T-S-01 |
| **MSG-008 a MSG-011** | RF-030 | RNF-030 | — | SHUGO TORII | — | UMA-06-T-S-02 |
| **MSG-012 a MSG-017** | RF-009 a RF-014 | RNF-031 | BR-UMA-109 a BR-114 | HITO | — | UMA-06-T-I-02 |
| **MSG-018 a MSG-019** | RF-015 | RNF-031 | BR-UMA-115 | — | — | UMA-06-T-U-04 |
| **MSG-020 a MSG-023** | RF-045, RF-046 | RNF-010 | BR-UMA-145, BR-146 | UMA-05 | DuplicadoDetectado | UMA-06-T-I-01 |
| **MSG-024 a MSG-027** | RF-017 a RF-020 | RNF-004 | BR-UMA-117 a BR-120 | — | — | UMA-06-T-U-05 |
| **MSG-028 a MSG-031** | RF-032 | RNF-014, RNF-032 | — | — | NacimientoRegistrado | UMA-06-T-I-10 |
| **MSG-032 a MSG-035** | RF-047, RF-048 | RNF-008 | BR-UMA-147, BR-148 | UMA-11 | GenealogiaValidada | UMA-06-T-I-03 |
| **MSG-036 a MSG-039** | RF-021 a RF-023 | RNF-004 | BR-UMA-121 a BR-123 | Stud Books | GenealogiaValidada | UMA-06-T-I-04 |
| **MSG-040 a MSG-041** | RF-031 a RF-034 | RNF-006 | BR-UMA-131 a BR-134 | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido | UMA-06-T-I-06 |
| **MSG-042 a MSG-051** | RF-035, RF-036 | RNF-081, RNF-082 | BR-UMA-135, BR-136 | KIZUSHI | EventSealed | UMA-06-T-I-07 |
| **MSG-052 a MSG-061** | RF-039 a RF-042 | RNF-019 | BR-UMA-139 a BR-142 | NOTIFY, SENASA, Stud Books | — | UMA-06-T-I-13 |
| **MSG-062 a MSG-069** | RF-054 a RF-062 | RNF-051 | — | Kafka | Todos | UMA-06-T-I-11 |
| **MSG-070 a MSG-073** | RF-049 | RNF-041 | BR-UMA-149 | GET /v1/nacimientos/{id}/audit-trail | — | UMA-06-T-I-09 |
| **MSG-074 a MSG-076** | RF-063 | RNF-001 a RNF-003 | — | POST /v1/nacimientos/registrar | — | UMA-06-T-E-01 |
| **MSG-DNA-001 a MSG-DNA-040** | RF-026 a RF-030 | RNF-004, RNF-036 | BR-UMA-126 a BR-130 | DNA Lab | DNAVerificado | UMA-06-T-I-05 |
| **MSG-ALT-001 a MSG-ALT-022** | RF-024, RF-025 | RNF-017 | BR-UMA-124, BR-125 | — | ValidacionManualRequerida | UMA-06-T-I-08 |
| **MSG-ALT-C-001 a MSG-ALT-C-022** | RF-037, RF-038 | RNF-017 | BR-UMA-137, BR-138 | — | CertificadoTemporalEmitido | UMA-06-T-I-10 |
| **MSG-ALT-N-001 a MSG-ALT-N-020** | RF-043 | RNF-019 | BR-UMA-143 | — | — | UMA-06-T-I-14 |
| **MSG-EXC-001 a MSG-EXC-16** | RF-064 a RF-070 | RNF-016 | — | — | — | UMA-06-T-S-03 a S-10 |

---

## 18. ADRs del Diagrama

### 18.1. ADR-SD-UC06-001: Orchestrator Pattern con NacimientoRegistrationCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de registro de nacimiento tiene múltiples operaciones (registro, validación, certificación, notificación) con dependencias complejas, incluyendo integración con stud books, SENASA, UMA-05, UMA-11, y verificación DNA opcional.
- **Decisión**: Usar NacimientoRegistrationCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 18.2. ADR-SD-UC06-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación (padres, compatibilidad, stud book, DNA) son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión**: Separar en múltiples Validators independientes (ParentValidator, CompatibilityValidator, StudBookValidator, DNAVerificationService, DNAResultValidator, ConsentValidator) en lugar de un solo Validator.
- **Consecuencias**:
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 18.3. ADR-SD-UC06-003: Managers Separados para Cada Operación de Resolución

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de resolución (certificado, genealogía, fallbacks) tienen responsabilidades y validaciones distintas.
- **Decisión**: Modelar cada operación de resolución como un Manager separado (CertificateIssuer, GenealogyService, FallbackManager).
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 18.4. ADR-SD-UC06-004: Fragmentos Par (par) para Validación de Padres en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones de madre y padre son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar fragmento `par` para modelar concurrencia explícita en validación de padres.
- **Consecuencias**:
  - ✅ Reduce latencia total (-50% en validación de padres)
  - ✅ Modelo fiel a la implementación
  - ✅ Identifica oportunidades de optimización
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita join conditions claras

### 18.5. ADR-SD-UC06-005: Fragmento Critical para Transacción ACID Compleja

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de Nacimiento + Certificado + Validación + DNA + Genealogía debe ser atómica.
- **Decisión**: Usar fragmento `critical` para modelar transacción ACID en el diagrama de secuencia.
- **Consecuencias**:
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático en fallo
  - ✅ Modelo fiel a la implementación
  - ⚠️ Bloqueo de recursos durante transacción
  - ⚠️ Posible deadlock en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 18.6. ADR-SD-UC06-006: Fragmentos Opt para Notificaciones Regulatorias Condicionales

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a SENASA y stud books son condicionales (solo si hay microchip, UELN o registro FEI respectivamente).
- **Decisión**: Usar fragmento `opt` para modelar comportamiento condicional en notificaciones regulatorias.
- **Consecuencias**:
  - ✅ Claridad sobre comportamiento condicional
  - ✅ Fácil identificación de paths condicionales
  - ✅ Modelo fiel a la implementación
  - ⚠️ Complejidad de diagrama
  - ⚠️ Requiere testing de ambos paths
  - ⚠️ Necesita documentación clara de condiciones

### 18.7. ADR-SD-UC06-007: Fragmentos Loop para Reintentos Programados

- **Estado**: ✅ Accepted
- **Contexto:** Los reintentos de notificación a SENASA y reintento de certificado permanente se ejecutan en bucle con exponential backoff.
- **Decisión**: Usar fragmento `loop` para modelar procesamiento de reintentos en el diagrama de secuencia.
- **Consecuencias**:
  - ✅ Claridad sobre procesamiento de reintentos
  - ✅ Fácil identificación de iteraciones
  - ✅ Modelo fiel a la implementación
  - ⚠️ Complejidad de diagrama
  - ⚠️ Requiere manejo de fallos parciales
  - ⚠️ Necesita logging de cada iteración

### 18.8. ADR-SD-UC06-008: Timings y SLAs Anotados en Cada Mensaje

- **Estado**: ✅ Accepted
- **Contexto:** Performance es crítico; cada mensaje debe tener SLA documentado, especialmente para APIs regulatorias externas y verificación DNA.
- **Decisión**: Anotar cada mensaje con SLA, p50, p95, p99 en el diagrama de secuencia, incluyendo anotaciones regulatorias y éticas.
- **Consecuencias**:
  - ✅ Performance expectations claras
  - ✅ Fácil identificación de bottlenecks
  - ✅ Validación automatizable en tests
  - ✅ Compliance regulatorio y ético documentado
  - ⚠️ Diagrama más complejo visualmente
  - ⚠️ Requiere mantenimiento de timings
  - ⚠️ Necesita benchmarks reales para validar

### 18.9. ADR-SD-UC06-009: Fallback Graceful para APIs Regulatorias y KIZUSHI

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books, SENASA y KIZUSHI pueden fallar o tener latencia alta, pero el registro de nacimiento no debe bloquearse.
- **Decisión**: Modelar fallback graceful como fragmento `alt` en el diagrama de secuencia, con validación manual si stud book falla, notificación diferida si SENASA falla, y certificado temporal si KIZUSHI falla.
- **Consecuencias**:
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Registro no bloqueado
  - ⚠️ Posible registro sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 18.10. ADR-SD-UC06-010: Protección Especial de Datos DNA con ZKP y Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA son altamente sensibles (GDPR Art. 9) y requieren protección especial con cifrado AES-256-GCM y Zero-Knowledge Proofs.
- **Decisión**: Modelar protección especial de datos DNA como secuencia con ConsentValidator, DNADataEncryption y ZKPGenerator.
- **Consecuencias**:
  - ✅ Cumplimiento GDPR Art. 9
  - ✅ Protección de datos sensibles
  - ✅ Audit trail de consentimiento
  - ⚠️ Overhead de performance
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere key management

---

## 19. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-UC06-001** | Mensaje síncrono bloquea respuesta | 3 | 4 | 12 | Async para operaciones no críticas | Architect |
| **RISK-SD-UC06-002** | Fragmento par no sincroniza correctamente | 2 | 4 | 8 | Join conditions explícitas + tests | Tech Lead |
| **RISK-SD-UC06-003** | Timings desactualizados vs. realidad | 3 | 3 | 9 | Automated benchmarks en CI/CD | SRE Lead |
| **RISK-SD-UC06-004** | Mensaje asíncrono se pierde | 2 | 4 | 8 | At-least-once delivery + DLQ | Integration Lead |
| **RISK-SD-UC06-005** | Transacción ACID falla parcialmente | 2 | 5 | 10 | Rollback automático + retry | DBA Lead |
| **RISK-SD-UC06-006** | Stud Book API cae durante validación | 3 | 4 | 12 | Circuit breaker + fallback a validación manual | Integration Lead |
| **RISK-SD-UC06-007** | SENASA API no responde | 3 | 3 | 9 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-SD-UC06-008** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Certificado temporal + job de reintento | SRE Lead |
| **RISK-SD-UC06-009** | Laboratorio DNA no disponible | 2 | 3 | 6 | Fallback a registro sin DNA | Integration Lead |
| **RISK-SD-UC06-010** | UMA-05 no detecta duplicados | 2 | 5 | 10 | Fallback a detección local + testing exhaustivo | QA Lead |
| **RISK-SD-UC06-011** | UMA-11 no registra genealogía | 2 | 4 | 8 | Buffer + job de reintento | QA Lead |
| **RISK-SD-UC06-012** | Datos DNA se filtran | 1 | 5 | 5 | Cifrado AES-256-GCM + ZKP + access control | Security Lead |

---

## 20. Evolución hacia el Final Class Design

### 20.1. Mapeo de Lifelines a Clases

| Lifeline | Clase en Final Class Design | Método |
|----------|----------------------------|--------|
| **NacimientoRegistrationCoordinator** | `NacimientoRegistrationCoordinatorService` | `registrarNacimiento()`, `emitirCertificado()`, `validarGenealogia()`, `verificarDNA()`, `consultarNacimiento()`, `listarNacimientos()`, `consultarAuditTrail()` |
| **AuthenticationValidator** | `AuthenticationValidatorService` | `validateToken(token)` |
| **AuthorizationValidator** | `AuthorizationValidatorService` | `checkPermission(claims, action)` |
| **ParentValidator** | `ParentValidatorService` | `validateParents(madreId, padreId)` |
| **CompatibilityValidator** | `CompatibilityValidatorService` | `validateCompatibility(madre, padre)` |
| **UELNGenerator** | `UELNGeneratorService` | `generateUELN()` |
| **CodigoCasoGenerator** | `CodigoCasoGeneratorService` | `generateCodigoCaso()` |
| **StudBookValidator** | `StudBookValidatorService` | `validateWithStudBook(nacimiento)` |
| **DNAVerificationService** | `DNAVerificationServiceService` | `requestVerification()`, `processResult()` |
| **DNAResultValidator** | `DNAResultValidatorService` | `validateResult(resultado)` |
| **CertificateIssuer** | `CertificateIssuerService` | `issueCertificate(nacimiento)`, `issueTemporaryCertificate(nacimiento)` |
| **GenealogyService** | `GenealogyServiceService` | `registerGenealogy(nacimiento)` |
| **UMA05Integration** | `UMA05IntegrationService` | `detectDuplicates(datos)` |
| **UMA11Integration** | `UMA11IntegrationService` | `registerInUMA11(datos)` |
| **FallbackManager** | `FallbackManagerService` | `handleStudBookFallback()`, `handleSENASAFallback()`, `handleKIZUSHIFallback()` |
| **NotificationService** | `NotificationServiceService` | `notifySENASA()`, `notifyStudBooks()` |
| **AuditTrailManager** | `AuditTrailManagerService` | `logAuditEntry(actor, accion, recurso)` |
| **PersistenceManager** | `NacimientoRepository`, `CertificadoRepository` | `save(nacimiento)`, `findById(id)`, `findByEquinoId(equinoId)` |
| **EventPublisher** | `EventPublisherService` | `publishEvent(event)` |
| **SealingManager** | `SealingManagerService` | `sealEvent(event)` |
| **StakeholderNotifier** | `StakeholderNotifierService` | `notifyStakeholders(nacimiento)` |
| **PhotoEncryptionService** | `PhotoEncryptionServiceService` | `encryptPhoto(foto)` |
| **DNADataEncryption** | `DNADataEncryptionService` | `encryptDNAData(datos)` |
| **JobSchedulerService** | `JobSchedulerServiceService` | `scheduleRetryJob(jobType, data, delay)` |
| **ConsentValidator** | `ConsentValidatorService` | `validateConsent(consentimiento)` |
| **ZKPGenerator** | `ZKPGeneratorService` | `generateZKPProof(datos)` |
| **Equino** | `Equino` (Entity) | `load()`, `registrarNacimiento()`, `emitirCertificado()`, `validarGenealogia()`, `verificarDNA()`, `registrarGenealogia()` |
| **Nacimiento** | `Nacimiento` (Entity) | `crear()`, `actualizarEstado()`, `asignarUELN()`, `asignarCodigoCaso()`, `esValido()`, `tienePadresVerificados()` |
| **CertificadoNacimiento** | `CertificadoNacimiento` (Entity) | `emitir()`, `sellar()`, `esTemporal()`, `esPermanente()`, `estaVigente()` |
| **ValidacionGenealogica** | `ValidacionGenealogica` (Entity) | `validarConStudBook()`, `marcarPendienteManual()`, `completarValidacion()`, `esValida()` |
| **VerificacionDNA** | `VerificacionDNA` (Entity) | `registrarResultado()`, `esVerificado()`, `esInconsistente()` |
| **Genealogia** | `Genealogia` (Entity) | `registrarEnUMA11()`, `esCompleta()` |

### 20.2. Mapeo de Mensajes a Métodos

| Mensaje | Método en Clase | Parámetros | Retorno |
|---------|----------------|-----------|---------|
| **MSG-003** | `registrarNacimiento(command, actor)` | RegistrarNacimientoCommand, ActorContext | Result<NacimientoResponse, Error> |
| **MSG-004** | `validateToken(token)` | token: string | Result<Claims, Error> |
| **MSG-008** | `checkPermission(claims, action)` | claims: Claims, action: string | Result<boolean, Error> |
| **MSG-012** | `validateParents(madreId, padreId)` | madreId: UUID, padreId: UUID | Result<void, Error> |
| **MSG-018** | `validateCompatibility(madre, padre)` | madre: Equino, padre: Equino | Result<void, Error> |
| **MSG-020** | `detectDuplicates(datos)` | datos: JSON | Result<void, Error> |
| **MSG-024** | `generateUELN()` | — | UELNProvisional |
| **MSG-026** | `generateCodigoCaso()` | — | CodigoCaso |
| **MSG-028** | `persistData(nacimiento)` | nacimiento: Nacimiento | Result<void, Error> |
| **MSG-032** | `registerGenealogy(nacimiento)` | nacimiento: Nacimiento | Result<void, Error> |
| **MSG-036** | `validateWithStudBook(nacimiento)` | nacimiento: Nacimiento | Result<ValidacionGenealogica, Error> |
| **MSG-040** | `issueCertificate(nacimiento)` | nacimiento: Nacimiento | Result<CertificadoNacimiento, Error> |
| **MSG-042** | `sealEvents(events)` | events: DomainEvent[] | Result<LTVArchive[], Error> |
| **MSG-052** | `notifyStakeholders(nacimiento)` | nacimiento: Nacimiento | Result<void, Error> |
| **MSG-DNA-003** | `verificarDNA(nacimientoId, resultado, actor)` | UUID, ResultadoDNA, ActorContext | Result<VerificacionResponse, Error> |
| **MSG-DNA-004** | `validateConsent(consentimiento)` | consentimiento: Consentimiento | Result<void, Error> |
| **MSG-DNA-006** | `encryptDNAData(datos)` | datos: JSONB | Result<JSONB, Error> |
| **MSG-DNA-008** | `generateZKPProof(datos)` | datos: JSONB | Result<JSONB, Error> |
| **MSG-DNA-010** | `sendToLab(nacimiento, muestras)` | Nacimiento, MuestrasDNA | Result<VerificacionDNA, Error> |
| **MSG-DNA-015** | `validateResult(resultado)` | resultado: ResultadoDNA | Result<void, Error> |
| **MSG-ALT-007** | `handleStudBookFallback(nacimiento)` | Nacimiento | Result<ValidacionGenealogica, Error> |
| **MSG-ALT-C-010** | `issueTemporaryCertificate(nacimiento)` | Nacimiento | Result<CertificadoNacimiento, Error> |
| **MSG-ALT-N-007** | `handleSENASAFallback(nacimiento)` | Nacimiento | Result<void, Error> |

### 20.3. Consideraciones de Diseño

| Aspecto | Consideración | Impacto en Class Design |
|---------|---------------|------------------------|
| **Stateless Controls** | Todos los Controls son stateless | Singleton scope, thread-safe |
| **Aggregate Root** | Equino es Aggregate Root | Transacciones pasan por Equino |
| **Value Objects** | UELNProvisional, CodigoCaso, etc. son inmutables | Immutable classes, equality by value |
| **Domain Events** | NacimientoRegistrado, CertificadoEmitido, etc. | Event sourcing pattern |
| **Repository Pattern** | PersistenceManager usa Repository | Interface + implementation |
| **Service Layer** | Controls son services | @Service annotation, transactional |
| **Dependency Injection** | Controls injected en Coordinator | Constructor injection |
| **Error Handling** | Result pattern para errores | Result<T, E> type |
| **Regulatory Compliance** | Validators específicos para stud books, SENASA, DNA | Circuit breakers + fallbacks |
| **Ethics Compliance** | ConsentValidator, DNADataEncryption, ZKPGenerator | GDPR Art. 9 compliance |
| **Genealogy Management** | StudBookValidator, GenealogyService | Integration con UMA-11 |
| **CRUD Operations** | Managers separados para cada operación | CertificateIssuer, GenealogyService, FallbackManager |
| **Append-Only Integrity** | AuditTrailManager con triggers de prevención | Inmutabilidad garantizada |
| **Optimistic Locking** | VersionManager con campo version | Prevención de race conditions |
| **Circuit Breakers** | CircuitBreaker con estado en Redis | Resiliencia ante fallos externos |
| **Fallback Graceful** | FallbackManager con 3 fallbacks | Continuidad del servicio |
| **DNA Protection** | DNADataEncryption + ZKPGenerator | GDPR Art. 9 compliance |
| **Job Scheduling** | JobSchedulerService con exponential backoff | Reintentos programados |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | Actividades mapeadas a mensajes |
| `04_Initial_Domain_Model.md` (UMA-06) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-06) | Estados gestionados por mensajes |
| `06_Robustness_Diagram.md` (UMA-06) | Componentes BCE como lifelines |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/11) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de mensajes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en MSG-044, MSG-045, MSG-048, MSG-DNA-008 |
| `10_Privacy_Framework.md` | Privacidad en mensajes DNA |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9) |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | API contracts |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **NIST FIPS 204** | NIST | https://csrc.nist.gov/publications/detail/fips/204/final | ML-DSA-65 |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Simulation** | Simul8, AnyLogic | Simulación de secuencias |
| **Validation** | Custom scripts | Trazabilidad automática |
| **Documentation** | Markdown, Git | Versionado |
| **Testing** | Pact, WireMock | Contract testing |
| **Monitoring** | Datadog, Grafana | Métricas de mensajes |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial del Sequence Diagram con 8 diagramas principales (uno por cada operación clave), 6 diagramas de flujos alternativos, 16 diagramas de flujos de excepción, 200+ mensajes documentados, 40 fragmentos de interacción, 65+ lifelines, descripción detallada de mensajes, 3 matrices de trazabilidad, consideraciones de concurrencia/performance/seguridad/privacidad/regulatorias/éticas, 10 ADRs y 12 riesgos |

---

## 23. Anexos

- **Anexo A:** Diagrama de Secuencia Principal (Registro Completo) en PlantUML (source code)
- **Anexo B:** Diagrama de Secuencia Principal (Verificación DNA) en PlantUML (source code)
- **Anexo C:** Diagramas de Flujos Alternativos en PlantUML (source code)
- **Anexo D:** Diagramas de Flujos de Excepción en PlantUML (source code)
- **Anexo E:** Catálogo Completo de Mensajes (CSV)
- **Anexo F:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo G:** Matriz de Mensajes vs. Actividades (CSV)
- **Anexo H:** Matriz de Mensajes vs. Estados (CSV)
- **Anexo I:** Performance Benchmarks por Mensaje
- **Anexo J:** Security Threats por Mensaje (STRIDE)
- **Anexo K:** Privacy Impact por Mensaje (DPIA)
- **Anexo L:** Regulatory Compliance Checklist por Mensaje
- **Anexo M:** Ethics Compliance Checklist por Mensaje
- **Anexo N:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo O:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo P:** CloudEvents Specification (https://cloudevents.io/)
- **Anexo Q:** OpenAPI 3.0 Specification (https://www.openapis.org/)
- **Anexo R:** ISO 11784/11785 - Microchips de Animales
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo U:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo V:** GDPR Art. 9 - Special Categories of Data
- **Anexo W:** GDPR Art. 25 - Privacy by Design
- **Anexo X:** W3C DID Core Specification
- **Anexo Y:** RFC 3126 - Long-Term Validation
- **Anexo Z:** RFC 3161 - Timestamps
- **Anexo AA:** NIST FIPS 204 - ML-DSA-65
- **Anexo AB:** ISO 27001 - Security Management
- **Anexo AC:** SOC 2 Type II - Security Controls
- **Anexo AD:** Lista de Stud Books Oficiales
- **Anexo AE:** Lista de Laboratorios DNA Certificados
- **Anexo AF:** Catálogo de Razas Equinas
- **Anexo AG:** Catálogo de Compatibilidad de Razas
- **Anexo AH:** Formato de UELN Provisional
- **Anexo AI:** Formato de Código de Caso
- **Anexo AJ:** Template de Certificado de Nacimiento
- **Anexo AK:** Proceso de Validación Manual de Stud Books
- **Anexo AL:** Proceso de Notificación Diferida a SENASA
- **Anexo AM:** Proceso de Reintento de Certificado Permanente

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón dinámico del registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de secuencia del UC UMA-06. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>