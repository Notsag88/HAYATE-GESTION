# 07_Sequence_Diagram — Diagrama de Secuencia del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Secuencia — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5 Sequence Diagrams, ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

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

Este **Sequence Diagram** modela las **interacciones dinámicas entre los componentes** del caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)** a lo largo del tiempo, siguiendo el estándar **UML 2.5**. Documenta los **mensajes síncronos y asíncronos**, los **fragmentos de interacción** (`alt`, `opt`, `loop`, `par`, `break`, `critical`) y los **timelines de performance** para cada flujo, con énfasis en las particularidades únicas de este UC:

- **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
- **Validación multi-formato** con verificación de integridad y autenticidad
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** para visualización eficiente
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual
- **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Visualizar interacciones dinámicas**: Mostrar cómo los componentes BCE interactúan paso a paso
2. **Documentar mensajes**: Especificar nombre, parámetros, tipo (sync/async) y retorno de cada mensaje
3. **Modelar fragmentos de interacción**: `alt` (alternativas), `opt` (opcionales), `loop` (bucles), `par` (paralelo), `break` (excepción), `critical` (sección crítica ACID)
4. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
5. **Detectar gaps**: Identificar mensajes o componentes faltantes antes de la implementación
6. **Facilitar trazabilidad**: Mapear mensajes a requisitos, actividades y estados
7. **Servir de base**: Para el diseño final de clases y la implementación de código
8. **Documentar performance**: Timelines estimados para cada interacción
9. **Modelar concurrencia**: Procesamiento paralelo de miniaturas, notificaciones y sellado
10. **Modelar fallbacks graceful**: S3 directo, queue local, validación manual
11. **Modelar integración bidireccional**: Con UMA-15 y UMA-16
12. **Modelar protección especial**: De fotos y GPS (GDPR Art. 25)

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de secuencia principal** con el flujo de éxito completo
- ✅ **7 diagramas de flujos alternativos** (consentimiento GPS, sin GPS, versionado, cambio visibilidad, eliminación segura, fallback CDN, fallback S3)
- ✅ **10 diagramas de flujos de excepción** (errores de archivo, metadata, cifrado, S3, CDN, KIZUSHI, equino, permisos, duplicadas, consentimiento)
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
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-08) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | **Complementa**: flujos de control |
| `04_Initial_Domain_Model.md` (UMA-08) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-08) | **Complementa**: estados gestionados |
| `06_Robustness_Diagram.md` (UMA-08) | **Refina**: componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Sequence Diagrams

**Elementos modelados:**

| Elemento | Notación UML | Uso en UC08 |
|----------|--------------|-------------|
| **Lifeline** | Línea punteada vertical | Vida del componente (Actor, Boundary, Control, Entity, System) |
| **Activation Bar** | Rectángulo delgado en lifeline | Período de actividad del componente |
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
| **SD10** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente |
| **SD11** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con `loop` y `par` |
| **SD12** | **Async-Processing-Aware** | Procesamiento asíncrono con mensajes asíncronos |
| **SD13** | **Versioning-Aware** | Versionado de fotos modelado con fragments específicos |
| **SD14** | **Rollback-Aware** | Estrategias de recovery modeladas con `break` y `critical` |
| **SD15** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 |
| **SD16** | **Privacy-Aware** | Protección de fotos y GPS (GDPR Art. 25) |
| **SD17** | **Consent-Aware** | Consentimiento explícito para geolocalización |
| **SD18** | **Graceful Fallback** | Fallbacks graceful modelados con `alt` |
| **SD19** | **Bidirectional Integration** | Integración con UMA-15 y UMA-16 |
| **SD20** | **CDN-Aware** | Distribución de contenido con invalidación rápida |
| **SD21** | **Encryption-Aware** | Cifrado de fotos y GPS con AES-256-GCM |
| **SD22** | **Checkpoint-Aware** | Recovery points para fallos |

---

## 3. Principios de Diseño del Diagrama de Secuencia

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Coord`, `Vet`, `Prop` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebForm`, `API_Endpoint` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `FotoCoord`, `FileVal` |
| **Entity** | Sustantivo de dominio | `Foto`, `FotoVersion` |
| **System** | Nombre del sistema externo | `S3`, `CDN`, `KIZUSHI` |
| **Message** | verbo + sustantivo (camelCase) | `validateToken()`, `persistData()` |
| **Parameter** | nombre: Tipo | `token: string`, `archivo: ArchivoFoto` |
| **Return** | `return Result<Tipo>` | `return Result<Claims>` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo de Lifeline | Uso |
|-------|------------------|-----|
| **🔵 Azul** | Actor | Actores humanos |
| **🟢 Verde** | Boundary | Interfaces de usuario y API |
| **🟠 Naranja** | Control | Lógica de coordinación |
| **🟣 Morado** | Entity | Entidades de dominio |
| **⚫ Negro** | System | Sistemas externos (S3, CDN, KIZUSHI) |
| **🔴 Rojo** | Fragment (break) | Excepciones y errores |
| **🟡 Amarillo** | Fragment (critical) | Secciones críticas ACID |

### 3.3. Anotaciones de Performance y Regulatorias

Cada mensaje crítico incluye anotaciones:

```
[SLA: <target] [p50: Xms] [p95: Yms]
[REG: ISO/UELN/SENASA] [ETH: GDPR Art. 25]
```

---

## 4. Diagrama de Secuencia Principal (Flujo de Éxito)

### 4.1. Diagrama UML Completo

```plantuml
@startuml UC08_Main_Sequence_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam maxMessageSize 150
autonumber

title Diagrama de Secuencia Principal - UC08: Resena Grafica

actor "Coord" as Coord
boundary "WebForm" as WebForm
boundary "API" as API
control "FotoCoord" as FotoCoord
control "AuthVal" as AuthVal
control "AuthzVal" as AuthzVal
control "FileVal" as FileVal
control "EXIFExt" as EXIFExt
control "MetaSan" as MetaSan
control "ConsVal" as ConsVal
control "PhotoEnc" as PhotoEnc
control "GPSEnc" as GPSEnc
control "ThumbGen" as ThumbGen
control "HashCalc" as HashCalc
control "DupDet" as DupDet
control "PhotoAssoc" as PhotoAssoc
control "VisApp" as VisApp
control "PersistMgr" as PersistMgr
control "AuditMgr" as AuditMgr
control "EventPub" as EventPub
control "SealMgr" as SealMgr
control "CDNMgr" as CDNMgr
control "S3Mgr" as S3Mgr
control "NotifSvc" as NotifSvc
control "UMA15Int" as UMA15Int
control "UMA16Int" as UMA16Int
control "FallbackMgr" as FallbackMgr
entity "Foto" as Foto
entity "FotoMin" as FotoMin
entity "FotoVer" as FotoVer
entity "Consent" as Consent
entity "AuditEntry" as AuditEntry
participant "SHUGO" as SHUGO
participant "HITO" as HITO
participant "KIZUSHI" as KIZUSHI
participant "Kafka" as Kafka
participant "S3" as S3
participant "CDN" as CDN
participant "NOTIFY" as NOTIFY
participant "UMA15" as UMA15
participant "UMA16" as UMA16
participant "EXIF" as EXIF
participant "HashP" as HashP

== Inicio de Subida ==
Coord -> WebForm : solicitarSubida(archivo, equinoId)\n[< 100ms]
activate WebForm
WebForm -> API : POST /v1/fotos {body: SubirFotoCommand}\n[< 500ms]
activate API
API -> FotoCoord : subirFoto(command, actor)\n[< 3500ms total]
activate FotoCoord

== Autenticacion y Autorizacion ==
FotoCoord -> AuthVal : validateToken(token) [SLA: <50ms]
activate AuthVal
AuthVal -> SHUGO : introspectToken(token) [OIDC]
activate SHUGO
SHUGO --> AuthVal : return Claims {sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> FotoCoord : return Result<Claims>
deactivate AuthVal

FotoCoord -> AuthzVal : checkPermission(claims, "uma:foto:create") [SLA: <50ms]
activate AuthzVal
AuthzVal -> SHUGO : evaluatePolicies(claims) [OPA/Rego]
activate SHUGO
SHUGO --> AuthzVal : return Decision {allow}
deactivate SHUGO
AuthzVal --> FotoCoord : return Result<boolean>
deactivate AuthzVal

alt [Token o Permisos invalidos]
    FotoCoord --> API : return Error(401/403)
    API --> WebForm : return Error
    WebForm --> Coord : showConfirmation("Error de autenticacion/autorizacion")
    break
end

== Validacion de Relacion Actor-Equino ==
FotoCoord -> PhotoAssoc : validateRelation(actor, equinoId) [SLA: <100ms]
activate PhotoAssoc
PhotoAssoc -> HITO : validateRelation(actor, equinoId) [REST]
activate HITO
HITO --> PhotoAssoc : return Result<boolean>
deactivate HITO
PhotoAssoc --> FotoCoord : return Result<boolean>
deactivate PhotoAssoc

alt [Relacion no valida]
    FotoCoord --> API : return Error(403, "RELACION_NO_VALIDA")
    API --> WebForm : return Error
    WebForm --> Coord : showConfirmation("No tiene relacion con el equino")
    break
end

== Validacion de Archivo ==
FotoCoord -> FileVal : validateFile(archivo) [SLA: <100ms]
activate FileVal
FileVal -> FileVal : validateFormato() [Self message]
FileVal -> FileVal : validateTamano() [Self message]
FileVal -> FileVal : calcularChecksum() [Self message, SHA-256]
FileVal --> FotoCoord : return Result<ArchivoFoto>
deactivate FileVal

alt [Archivo invalido]
    FotoCoord --> API : return Error(400, "ARCHIVO_INVALIDO")
    API --> WebForm : return Error
    WebForm --> Coord : showConfirmation("Archivo invalido")
    break
end

== Extraccion y Sanitizacion de Metadata ==
FotoCoord -> EXIFExt : extractMetadata(archivo) [SLA: <100ms]
activate EXIFExt
EXIFExt -> EXIF : parseEXIF(archivo)
activate EXIF
EXIF --> EXIFExt : return MetadataEXIF {camara, fecha, GPS, autor}
deactivate EXIF
EXIFExt --> FotoCoord : return Result<MetadataEXIF>
deactivate EXIFExt

FotoCoord -> MetaSan : sanitizeMetadata(metadata) [SLA: <50ms]
activate MetaSan
MetaSan -> MetaSan : removeSensitiveData() [Self message]
MetaSan --> FotoCoord : return Result<MetadataEXIF>
deactivate MetaSan

== Validacion de GPS y Consentimiento ==
alt [GPS presente en metadata]
    FotoCoord -> ConsVal : validateConsent(actor, fotoId) [SLA: <50ms]
    activate ConsVal
    ConsVal -> Consent : checkConsent(actor, fotoId)
    activate Consent
    Consent --> ConsVal : return Result<boolean>
    deactivate Consent

    alt [Consentimiento otorgado]
        ConsVal --> FotoCoord : return Result<boolean> {consentimiento valido}
        deactivate ConsVal

        FotoCoord -> GPSEnc : encryptGPS(ubicacion) [SLA: <100ms]
        activate GPSEnc
        GPSEnc -> GPSEnc : encryptWithAES256GCM() [Self message]
        GPSEnc --> FotoCoord : return Result<UbicacionGPS>
        deactivate GPSEnc
    else [Consentimiento NO otorgado]
        ConsVal --> FotoCoord : return Result<boolean> {consentimiento invalido}
        deactivate ConsVal

        FotoCoord -> MetaSan : removeGPS(metadata) [SLA: <50ms]
        activate MetaSan
        MetaSan --> FotoCoord : return Result<MetadataEXIF>
        deactivate MetaSan
    end
else [GPS no presente]
end

== Cifrado de Foto ==
FotoCoord -> PhotoEnc : encryptPhoto(archivo) [SLA: <100ms/10MB]
activate PhotoEnc
PhotoEnc -> PhotoEnc : encryptWithAES256GCM() [Self message]
PhotoEnc --> FotoCoord : return Result<ArchivoFoto>
deactivate PhotoEnc

== Almacenamiento en S3 y Generacion de Miniaturas (Paralelo) ==
par Almacenamiento en S3
    FotoCoord -> S3Mgr : storePhoto(archivo) [SLA: <2000ms]
    activate S3Mgr
    S3Mgr -> S3 : upload(archivo) [HTTPS]
    activate S3

    alt [S3 disponible]
        S3 --> S3Mgr : return confirmation
        deactivate S3
    else [S3 no disponible]
        S3 --> S3Mgr : return Error {timeout OR connection refused}
        deactivate S3

        S3Mgr -> FallbackMgr : handleS3Fallback(archivo) [SLA: <100ms]
        activate FallbackMgr
        FallbackMgr -> FallbackMgr : storeInQueueLocal(archivo) [Self message]
        FallbackMgr --> S3Mgr : return Result<void> {foto en queue local}
        deactivate FallbackMgr
    end

    S3Mgr --> FotoCoord : return Result<void>
    deactivate S3Mgr
else Generacion de Miniaturas
    FotoCoord -> ThumbGen : generateThumbnails(archivo) [SLA: <500ms]
    activate ThumbGen
    ThumbGen -> ThumbGen : generateSmall(archivo) [Self message]
    ThumbGen -> ThumbGen : generateMedium(archivo) [Self message]
    ThumbGen -> ThumbGen : generateLarge(archivo) [Self message]
    ThumbGen --> FotoCoord : return Result<FotoMiniatura[]>
    deactivate ThumbGen

    FotoCoord -> CDNMgr : storeThumbnails(miniaturas) [SLA: <500ms]
    activate CDNMgr
    CDNMgr -> CDN : upload(miniaturas) [HTTPS]
    activate CDN

    alt [CDN disponible]
        CDN --> CDNMgr : return confirmation
        deactivate CDN
    else [CDN no disponible]
        CDN --> CDNMgr : return Error {timeout OR connection refused}
        deactivate CDN

        CDNMgr -> FallbackMgr : handleCDNFallback(miniaturas) [SLA: <100ms]
        activate FallbackMgr
        FallbackMgr -> S3Mgr : storeInS3Direct(miniaturas) [SLA: <2000ms]
        activate S3Mgr
        S3Mgr --> FallbackMgr : return Result<void>
        deactivate S3Mgr
        FallbackMgr --> CDNMgr : return Result<void> {miniaturas en S3}
        deactivate FallbackMgr
    end

    CDNMgr --> FotoCoord : return Result<void>
    deactivate CDNMgr
end

== Calculo de Hash Perceptual y Deteccion de Duplicadas ==
FotoCoord -> HashCalc : calculateHash(archivo) [SLA: <300ms]
activate HashCalc
HashCalc -> HashP : calculateHash(archivo)
activate HashP
HashP --> HashCalc : return HashPerceptual {pHash OR dHash}
deactivate HashP
HashCalc --> FotoCoord : return Result<HashPerceptual>
deactivate HashCalc

FotoCoord -> DupDet : detectDuplicates(hash) [SLA: <500ms]
activate DupDet
DupDet -> HashP : compareHashes(hash, fotos_existentes)
activate HashP
HashP --> DupDet : return Foto[] {fotos similares}
deactivate HashP

alt [Duplicadas detectadas]
    DupDet --> FotoCoord : return Result<Foto[]> {duplicadas}
    deactivate DupDet

    FotoCoord -> NotifSvc : notifyDuplicates(fotos) [SLA: <500ms]
    activate NotifSvc
    NotifSvc --> FotoCoord : return Result<void>
    deactivate NotifSvc

    Coord -> WebForm : decidirAccion(fotos) [Intervencion manual]
    WebForm --> Coord : return decision {reemplazar/subir nueva/cancelar}

    alt [Decision: Cancelar]
        FotoCoord --> API : return Error(409, "SUBIDA_CANCELADA")
        API --> WebForm : return Error
        WebForm --> Coord : showConfirmation("Subida cancelada")
        break
    else [Decision: Reemplazar / Subir nueva]
    end
else [Sin duplicadas]
    DupDet --> FotoCoord : return Result<Foto[]> {vacio}
    deactivate DupDet
end

== Asociacion con Equino y Aplicacion de Visibilidad ==
FotoCoord -> PhotoAssoc : associatePhoto(foto, equinoId) [SLA: <50ms]
activate PhotoAssoc
PhotoAssoc --> FotoCoord : return Result<void>
deactivate PhotoAssoc

FotoCoord -> VisApp : applyVisibility(foto, visibilidad) [SLA: <50ms]
activate VisApp
VisApp --> FotoCoord : return Result<void>
deactivate VisApp

== Persistencia en BD ==
FotoCoord -> PersistMgr : persistData(foto) [SLA: <80ms]
activate PersistMgr

critical Transaccion ACID
    PersistMgr -> Foto : save() [Entity]
    activate Foto
    Foto --> PersistMgr : return Foto
    deactivate Foto

    PersistMgr -> FotoMin : save() [Entity]
    activate FotoMin
    FotoMin --> PersistMgr : return FotoMiniatura[]
    deactivate FotoMin

    PersistMgr -> FotoVer : save() [Entity]
    activate FotoVer
    FotoVer --> PersistMgr : return FotoVersion
    deactivate FotoVer

    PersistMgr -> Consent : save() [Entity, si GPS]
    activate Consent
    Consent --> PersistMgr : return ConsentimientoGeolocalizacion
    deactivate Consent
end

PersistMgr --> FotoCoord : return Result<void>
deactivate PersistMgr

== Creacion de Audit Entry y Sellado ==
FotoCoord -> AuditMgr : logAuditEntry(actor, "FotoSubida", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr -> AuditEntry : create() [Entity]
activate AuditEntry
AuditEntry --> AuditMgr : return AuditEntry
deactivate AuditEntry
AuditMgr --> FotoCoord : return Result<void>
deactivate AuditMgr

FotoCoord -> SealMgr : sealEvents(events) [SLA: <500ms]
activate SealMgr
par Sellado Criptografico en Paralelo
    SealMgr -> SealMgr : calculateSHA512() [< 10ms]
else
    SealMgr -> SealMgr : signWithEd25519() [< 5ms]
else
    SealMgr -> SealMgr : signWithMLDSA65() [< 100ms]
else
    SealMgr -> KIZUSHI : getTimestamp() [RFC 3161, <50ms]
    activate KIZUSHI
    KIZUSHI --> SealMgr : return Timestamp
    deactivate KIZUSHI
end
SealMgr -> SealMgr : createLTVArchive() [RFC 3126, <100ms]
SealMgr -> KIZUSHI : storeInWORM(archive) [S3 Object Lock, <200ms]
activate KIZUSHI
KIZUSHI --> SealMgr : return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> FotoCoord : return Result<LTVArchive>
deactivate SealMgr

== Emision de Eventos ==
FotoCoord -> EventPub : publishEvents(events) [SLA: <20ms async]
activate EventPub

EventPub -> Kafka : publish(topic: "uma.fotos.subida", key: fotoId, value: CloudEvent)
activate Kafka
Kafka --> EventPub : return ack
deactivate Kafka

EventPub -> Kafka : publish(topic: "uma.fotos.visibilidad", key: fotoId, value: CloudEvent)
activate Kafka
Kafka --> EventPub : return ack
deactivate Kafka

opt [GPS presente y consentimiento otorgado]
    EventPub -> Kafka : publish(topic: "uma.fotos.geolocalizacion", key: fotoId, value: CloudEvent)
    activate Kafka
    Kafka --> EventPub : return ack
    deactivate Kafka
end

EventPub --> FotoCoord : return Result<void>
deactivate EventPub

== Notificaciones a Stakeholders ==
FotoCoord -> NotifSvc : notifyStakeholders(foto) [SLA: <500ms]
activate NotifSvc
par Notificaciones en Paralelo
    NotifSvc -> NOTIFY : notifyActor() [Event-driven, async]
    activate NOTIFY
    NOTIFY --> NotifSvc : return ack
    deactivate NOTIFY
else
    NotifSvc -> UMA15 : notifyProfileUpdate() [Event-driven, async]
    activate UMA15
    UMA15 --> NotifSvc : return ack
    deactivate UMA15
else
    NotifSvc -> UMA16 : notifyVisibilityChange() [Event-driven, async]
    activate UMA16
    UMA16 --> NotifSvc : return ack
    deactivate UMA16
end
NotifSvc --> FotoCoord : return Result<void>
deactivate NotifSvc

== Respuesta al Cliente ==
FotoCoord --> API : return FotoResponse {id, urls, metadata, visibilidad, audit_trail_ref} [HTTP 201 Created]
deactivate FotoCoord
API --> WebForm : return 201 + foto details + X-Hayate-Signature + X-Hayate-PQC-Signature + X-Request-Id
deactivate API
WebForm --> Coord : showConfirmation("Foto subida exitosamente", fotoId)
deactivate WebForm

note right of FotoCoord
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de gestion de fotos
  con cifrado y audit trail
end note

note right of PhotoEnc
  **Cifrado de Fotos:**
  - AES-256-GCM
  - Cifrado en reposo
  - Integridad verificada
end note

note right of GPSEnc
  **Cifrado de GPS:**
  - AES-256-GCM
  - Solo con consentimiento
  - GDPR Art. 25 compliant
end note

note right of SealMgr
  **Sellado Criptografico:**
  - SHA-512 hash
  - Ed25519 signature
  - ML-DSA-65 signature
  - RFC 3161 timestamp
  - RFC 3126 LTV Archive
end note

note right of S3Mgr
  **Almacenamiento S3:**
  - WORM storage
  - Retention 20+ anos
  - Fallback a queue local
end note

note right of CDNMgr
  **Almacenamiento CDN:**
  - Distribucion global
  - Invalidacion rapida
  - Fallback a S3 directo
end note

note right of FallbackMgr
  **Fallback Manager:**
  - S3 directo si CDN falla
  - Queue local si S3 falla
  - Validacion manual si hash falla
end note

@enduml

```

**Duración total estimada:** ~2500ms (p50), ~4000ms (p95)

### 4.2. Resumen del Flujo Principal

| Fase | Componentes Involucrados | Duración Estimada (p95) |
|------|--------------------------|-------------------------|
| **Inicio** | Coord, WebForm, API, FotoCoord | < 100ms |
| **Autenticación y Autorización** | AuthVal, AuthzVal, SHUGO | < 100ms |
| **Validación de Relación** | PhotoAssoc, HITO | < 100ms |
| **Validación de Archivo** | FileVal | < 100ms |
| **Extracción y Sanitización de Metadata** | EXIFExt, MetaSan, EXIF | < 150ms |
| **Validación de GPS y Consentimiento** | ConsVal, GPSEnc, Consent | < 150ms |
| **Cifrado de Foto** | PhotoEnc | < 100ms |
| **Almacenamiento S3 + Generación Miniaturas** | S3Mgr, S3, ThumbGen, CDNMgr, CDN | < 2500ms (paralelo) |
| **Cálculo de Hash Perceptual** | HashCalc, HashP | < 300ms |
| **Detección de Duplicadas** | DupDet, HashP | < 500ms |
| **Asociación con Equino** | PhotoAssoc | < 50ms |
| **Aplicación de Visibilidad** | VisApp | < 50ms |
| **Persistencia en BD** | PersistMgr, Foto, FotoMin, FotoVer, Consent | < 80ms |
| **Creación de Audit Entry** | AuditMgr, AuditEntry | < 200ms |
| **Sellado con PQC + LTV** | SealMgr, KIZUSHI | < 500ms |
| **Emisión de Eventos** | EventPub, Kafka | < 20ms |
| **Notificaciones a Stakeholders** | NotifSvc, NOTIFY, UMA15, UMA16 | < 500ms (paralelo) |
| **Respuesta al Cliente** | FotoCoord, API, WebForm, Coord | < 50ms |
| **TOTAL** | — | **~4000ms (p95)** |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Flujo Alternativo 1: Subida con Geolocalización Consentida

```plantuml
@startuml UC08_Alt_GPS_Consentido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 1 - Subida con Geolocalizacion Consentida

actor "Coord" as Coord
boundary "WebForm" as WebForm
boundary "API" as API
control "FotoCoord" as FotoCoord
control "EXIFExt" as EXIFExt
control "ConsVal" as ConsVal
control "GPSEnc" as GPSEnc
control "PersistMgr" as PersistMgr
control "AuditMgr" as AuditMgr
entity "Consent" as Consent
entity "AuditEntry" as AuditEntry
participant "EXIF" as EXIF
participant "KIZUSHI" as KIZUSHI

Coord -> WebForm : solicitarSubida(archivo, equinoId)
activate WebForm
WebForm -> API : POST /v1/fotos {body: SubirFotoCommand}
activate API
API -> FotoCoord : subirFoto(command, actor)
activate FotoCoord

== MSG-004 a MSG-027: Mismos que flujo principal ==
== (Autenticacion, Autorizacion, Validacion, Parseo, Extraccion) ==

FotoCoord -> EXIFExt : extractMetadata(archivo) [SLA: <100ms]
activate EXIFExt
EXIFExt -> EXIF : parseEXIF(archivo)
activate EXIF
EXIF --> EXIFExt : return MetadataEXIF {GPS: lat, lng}
deactivate EXIF
EXIFExt --> FotoCoord : return Result<MetadataEXIF>
deactivate EXIFExt

note right of EXIFExt
  **GPS detectado en metadata**
end note

WebForm -> Coord : solicitarConsentimiento("Almacenar GPS?")
Coord -> WebForm : otorgarConsentimiento(firma_digital)

FotoCoord -> ConsVal : validateConsent(actor, fotoId) [SLA: <50ms]
activate ConsVal
ConsVal --> FotoCoord : return Result<boolean> {consentimiento valido}
deactivate ConsVal

FotoCoord -> GPSEnc : encryptGPS(ubicacion) [SLA: <100ms]
activate GPSEnc
GPSEnc -> GPSEnc : encryptWithAES256GCM() [Self message]
GPSEnc --> FotoCoord : return Result<UbicacionGPS>
deactivate GPSEnc

FotoCoord -> PersistMgr : persistGPS(ubicacion) [SLA: <80ms]
activate PersistMgr
PersistMgr -> Consent : save() [Entity]
activate Consent
Consent --> PersistMgr : return ConsentimientoGeolocalizacion
deactivate Consent
PersistMgr --> FotoCoord : return Result<void>
deactivate PersistMgr

FotoCoord -> AuditMgr : logAuditEntry(actor, "GeolocalizacionConsentida", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr -> AuditEntry : create() [Entity]
activate AuditEntry
AuditEntry --> AuditMgr : return AuditEntry
deactivate AuditEntry
AuditMgr -> KIZUSHI : sealEntry(AuditEntry) [gRPC]
activate KIZUSHI
KIZUSHI --> AuditMgr : return confirmation
deactivate KIZUSHI
AuditMgr --> FotoCoord : return Result<void>
deactivate AuditMgr

== MSG-039 a MSG-108: Mismos que flujo principal ==
== (Cifrado, Almacenamiento, Miniaturas, Hash, Duplicadas, Asociacion, Visibilidad, Persistencia, Eventos, Sellado, Notificaciones, Reporte, Respuesta) ==

FotoCoord --> API : return FotoResponse {id, urls, metadata, GPS_cifrado}
deactivate FotoCoord
API --> WebForm : return 201 + foto details
deactivate API
WebForm --> Coord : showConfirmation("Foto subida con GPS consentido")
deactivate WebForm

note right of GPSEnc
  **RF-UMA-08-036:**
  Cifrado de GPS con
  AES-256-GCM
  GDPR Art. 25 compliant
end note

note right of ConsVal
  **RF-UMA-08-035:**
  Validacion de consentimiento
  explicito para geolocalizacion
end note

@enduml
```

**Duración total estimada:** ~2600ms (p50), ~4100ms (p95)

### 5.2. Flujo Alternativo 2: Subida sin Geolocalización

```plantuml
@startuml UC08_Alt_Sin_GPS
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 2 - Subida sin Geolocalizacion

actor "Coord" as Coord
boundary "WebForm" as WebForm
boundary "API" as API
control "FotoCoord" as FotoCoord
control "EXIFExt" as EXIFExt
control "ConsVal" as ConsVal
control "MetaSan" as MetaSan
control "AuditMgr" as AuditMgr
entity "AuditEntry" as AuditEntry
participant "EXIF" as EXIF
participant "KIZUSHI" as KIZUSHI

Coord -> WebForm : solicitarSubida(archivo, equinoId)
activate WebForm
WebForm -> API : POST /v1/fotos {body: SubirFotoCommand}
activate API
API -> FotoCoord : subirFoto(command, actor)
activate FotoCoord

== MSG-004 a MSG-027: Mismos que flujo principal ==

FotoCoord -> EXIFExt : extractMetadata(archivo) [SLA: <100ms]
activate EXIFExt
EXIFExt -> EXIF : parseEXIF(archivo)
activate EXIF
EXIF --> EXIFExt : return MetadataEXIF {GPS: lat, lng}
deactivate EXIF
EXIFExt --> FotoCoord : return Result<MetadataEXIF>
deactivate EXIFExt

WebForm -> Coord : solicitarConsentimiento("Almacenar GPS?")
Coord -> WebForm : NO otorgar consentimiento

FotoCoord -> ConsVal : validateConsent(actor, fotoId) [SLA: <50ms]
activate ConsVal
ConsVal --> FotoCoord : return Result<boolean> {consentimiento NO otorgado}
deactivate ConsVal

FotoCoord -> MetaSan : removeGPS(metadata) [SLA: <50ms]
activate MetaSan
MetaSan -> MetaSan : sanitizeGPS() [Self message]
MetaSan --> FotoCoord : return Result<MetadataEXIF> {sin GPS}
deactivate MetaSan

FotoCoord -> AuditMgr : logAuditEntry(actor, "ConsentimientoNoOtorgado", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr -> AuditEntry : create() [Entity]
activate AuditEntry
AuditEntry --> AuditMgr : return AuditEntry
deactivate AuditEntry
AuditMgr -> KIZUSHI : sealEntry(AuditEntry) [gRPC]
activate KIZUSHI
KIZUSHI --> AuditMgr : return confirmation
deactivate KIZUSHI
AuditMgr --> FotoCoord : return Result<void>
deactivate AuditMgr

note right of MetaSan
  **RF-UMA-08-037:**
  **RP-UMA-08-015:**
  Sanitizacion automatica
  GPS eliminado de metadata
end note

note right of AuditMgr
  **Audit trail preserva evidencia**
  **del rechazo de consentimiento**
end note

== MSG-039 a MSG-108: Mismos que flujo principal ==

FotoCoord --> API : return FotoResponse {id, urls, metadata_sin_GPS}
deactivate FotoCoord
API --> WebForm : return 201 + foto details
deactivate API
WebForm --> Coord : showConfirmation("Foto subida sin GPS")
deactivate WebForm

@enduml

```

**Duración total estimada:** ~2500ms (p50), ~4000ms (p95)

### 5.3. Flujo Alternativo 3: Versionado de Foto

```plantuml
@startuml UC08_Alt_Versionado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 3 - Versionado de Foto

actor "Coord" as Coord
boundary "WebForm" as WebForm
boundary "API" as API
control "FotoCoord" as FotoCoord
control "VerMgr" as VerMgr
control "PersistMgr" as PersistMgr
control "EventPub" as EventPub
control "AuditMgr" as AuditMgr
control "UMA15Int" as UMA15Int
entity "Foto" as Foto
entity "FotoVer" as FotoVer
entity "AuditEntry" as AuditEntry
participant "Kafka" as Kafka
participant "KIZUSHI" as KIZUSHI
participant "UMA15" as UMA15

Coord -> WebForm : seleccionarFotoExistente(fotoId)
activate WebForm
WebForm -> API : POST /v1/fotos/{id}/versionar {body: VersionarFotoCommand}
activate API
API -> FotoCoord : versionarFoto(command, actor)
activate FotoCoord

== MSG-004 a MSG-035: Mismos que flujo principal ==
== (Autenticacion, Autorizacion, Validacion, Cifrado, Almacenamiento, Miniaturas, Hash) ==

FotoCoord -> VerMgr : createVersion(foto, nuevaFoto) [SLA: <2000ms]
activate VerMgr

VerMgr -> PersistMgr : createSnapshot(foto) [SLA: <500ms]
activate PersistMgr
PersistMgr -> FotoVer : save() [Entity]
activate FotoVer
FotoVer --> PersistMgr : return FotoVersion
deactivate FotoVer
PersistMgr --> VerMgr : return Result<FotoVersion>
deactivate PersistMgr

VerMgr --> FotoCoord : return Result<FotoVersion>
deactivate VerMgr

FotoCoord -> PersistMgr : updateFotoReference(foto, nuevaFoto) [SLA: <80ms]
activate PersistMgr
PersistMgr -> Foto : update() [Entity]
activate Foto
Foto --> PersistMgr : return Foto
deactivate Foto
PersistMgr --> FotoCoord : return Result<void>
deactivate PersistMgr

FotoCoord -> EventPub : publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub -> Kafka : publish(topic: "uma.fotos.versionada", key: fotoId, value: CloudEvent)
activate Kafka
Kafka --> EventPub : return ack
deactivate Kafka
EventPub --> FotoCoord : return Result<void>
deactivate EventPub

FotoCoord -> UMA15Int : notifyProfileUpdate(foto) [SLA: <500ms]
activate UMA15Int
UMA15Int -> UMA15 : updateProfile(foto) [Event-driven]
activate UMA15
UMA15 --> UMA15Int : return Result<void>
deactivate UMA15
UMA15Int --> FotoCoord : return Result<void>
deactivate UMA15Int

FotoCoord -> AuditMgr : logAuditEntry(actor, "FotoVersionada", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr -> AuditEntry : create() [Entity]
activate AuditEntry
AuditEntry --> AuditMgr : return AuditEntry
deactivate AuditEntry
AuditMgr -> KIZUSHI : sealEntry(AuditEntry) [gRPC]
activate KIZUSHI
KIZUSHI --> AuditMgr : return confirmation
deactivate KIZUSHI
AuditMgr --> FotoCoord : return Result<void>
deactivate AuditMgr

FotoCoord --> API : return VersionResponse {version_id, foto_id} [HTTP 201 Created]
deactivate FotoCoord
API --> WebForm : return 201 + version details
deactivate API
WebForm --> Coord : showConfirmation("Foto versionada exitosamente")
deactivate WebForm

note right of VerMgr
  **RF-UMA-08-043:**
  **RF-UMA-08-044:**
  Versionado de foto
  con preservacion de historial
end note

@enduml

```

**Duración total estimada:** ~2000ms (p50), ~3000ms (p95)

### 5.4. Flujo Alternativo 4: Cambio de Visibilidad con Invalidación de CDN

```plantuml
@startuml UC08_Alt_Cambio_Visibilidad
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 4 - Cambio de Visibilidad

actor "Coord" as Coord
boundary "WebForm" as WebForm
boundary "API" as API
control "FotoCoord" as FotoCoord
control "AuthzVal" as AuthzVal
control "VisApp" as VisApp
control "PersistMgr" as PersistMgr
control "CDNMgr" as CDNMgr
control "EventPub" as EventPub
control "UMA16Int" as UMA16Int
control "AuditMgr" as AuditMgr
entity "Foto" as Foto
entity "AuditEntry" as AuditEntry
participant "SHUGO" as SHUGO
participant "CDN" as CDN
participant "Kafka" as Kafka
participant "KIZUSHI" as KIZUSHI
participant "UMA16" as UMA16

Coord -> WebForm : cambiarVisibilidad(fotoId, visibilidad)
activate WebForm
WebForm -> API : PATCH /v1/fotos/{id}/visibilidad {body: CambiarVisibilidadCommand}
activate API
API -> FotoCoord : cambiarVisibilidad(command, actor)
activate FotoCoord

FotoCoord -> AuthzVal : checkPermission(claims, "uma:foto:update") [SLA: <50ms]
activate AuthzVal
AuthzVal -> SHUGO : evaluatePolicies(claims)
activate SHUGO
SHUGO --> AuthzVal : return Decision {allow}
deactivate SHUGO
AuthzVal --> FotoCoord : return Result<boolean>
deactivate AuthzVal

FotoCoord -> PersistMgr : loadFoto(fotoId) [SLA: <50ms]
activate PersistMgr
PersistMgr -> Foto : load()
activate Foto
Foto --> PersistMgr : return Foto
deactivate Foto
PersistMgr --> FotoCoord : return Result<Foto>
deactivate PersistMgr

FotoCoord -> VisApp : applyVisibility(foto, visibilidad) [SLA: <50ms]
activate VisApp
VisApp -> VisApp : validateVisibility(visibilidad) [Self message]
VisApp --> FotoCoord : return Result<void>
deactivate VisApp

FotoCoord -> PersistMgr : updateVisibilidad(foto) [SLA: <80ms]
activate PersistMgr
PersistMgr -> Foto : update()
activate Foto
Foto --> PersistMgr : return Foto
deactivate Foto
PersistMgr --> FotoCoord : return Result<void>
deactivate PersistMgr

FotoCoord -> CDNMgr : invalidateCache(fotoId) [SLA: <100ms]
activate CDNMgr
CDNMgr -> CDN : invalidate(fotoId) [HTTPS]
activate CDN

alt [Visibilidad cambio a privada]
    CDN --> CDNMgr : return confirmation {cache invalidado}
    deactivate CDN

    CDNMgr -> CDNMgr : deleteThumbnails(fotoId) [Self message]
    CDNMgr --> FotoCoord : return Result<void>
else [Visibilidad cambio a publica/restringida]
    CDN --> CDNMgr : return confirmation {cache invalidado}
    deactivate CDN
    CDNMgr --> FotoCoord : return Result<void>
end
deactivate CDNMgr

FotoCoord -> EventPub : publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub -> Kafka : publish(topic: "uma.fotos.visibilidad", key: fotoId, value: CloudEvent)
activate Kafka
Kafka --> EventPub : return ack
deactivate Kafka
EventPub --> FotoCoord : return Result<void>
deactivate EventPub

FotoCoord -> UMA16Int : notifyVisibilityChange(foto) [SLA: <500ms]
activate UMA16Int
UMA16Int -> UMA16 : applyVisibilityPolicies(foto) [Event-driven]
activate UMA16
UMA16 --> UMA16Int : return Result<void>
deactivate UMA16
UMA16Int --> FotoCoord : return Result<void>
deactivate UMA16Int

FotoCoord -> AuditMgr : logAuditEntry(actor, "VisibilidadCambiada", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr -> AuditEntry : create() [Entity]
activate AuditEntry
AuditEntry --> AuditMgr : return AuditEntry
deactivate AuditEntry
AuditMgr -> KIZUSHI : sealEntry(AuditEntry) [gRPC]
activate KIZUSHI
KIZUSHI --> AuditMgr : return confirmation
deactivate KIZUSHI
AuditMgr --> FotoCoord : return Result<void>
deactivate AuditMgr

FotoCoord --> API : return VisibilidadResponse {foto_id, visibilidad} [HTTP 200 OK]
deactivate FotoCoord
API --> WebForm : return 200 + visibilidad details
deactivate API
WebForm --> Coord : showConfirmation("Visibilidad cambiada")
deactivate WebForm

note right of CDNMgr
  **RF-UMA-08-033:**
  Invalidacion rapida de cache
  < 100ms
end note

note right of UMA16Int
  **RF-UMA-08-050:**
  Notificacion a UMA-16
  para aplicar politicas
end note

@enduml

```

**Duración total estimada:** ~1000ms (p50), ~1500ms (p95)

### 5.5. Flujo Alternativo 5: Eliminación Segura

```plantuml
@startuml UC08_Alt_Eliminacion
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 5 - Eliminacion Segura

actor "Coord" as Coord
boundary "WebForm" as WebForm
boundary "API" as API
control "FotoCoord" as FotoCoord
control "AuthzVal" as AuthzVal
control "DelMgr" as DelMgr
control "PersistMgr" as PersistMgr
control "CDNMgr" as CDNMgr
control "S3Mgr" as S3Mgr
control "EventPub" as EventPub
control "UMA15Int" as UMA15Int
control "UMA16Int" as UMA16Int
control "AuditMgr" as AuditMgr
entity "Foto" as Foto
entity "FotoElim" as FotoElim
entity "AuditEntry" as AuditEntry
participant "SHUGO" as SHUGO
participant "CDN" as CDN
participant "S3" as S3
participant "Kafka" as Kafka
participant "KIZUSHI" as KIZUSHI
participant "UMA15" as UMA15
participant "UMA16" as UMA16

Coord -> WebForm : eliminarFoto(fotoId)
activate WebForm
WebForm -> API : DELETE /v1/fotos/{id}
activate API
API -> FotoCoord : eliminarFoto(fotoId, actor)
activate FotoCoord

FotoCoord -> AuthzVal : checkPermission(claims, "uma:foto:delete") [SLA: <50ms]
activate AuthzVal
AuthzVal -> SHUGO : evaluatePolicies(claims)
activate SHUGO
SHUGO --> AuthzVal : return Decision {allow}
deactivate SHUGO
AuthzVal --> FotoCoord : return Result<boolean>
deactivate AuthzVal

WebForm -> Coord : solicitarConfirmacion("Eliminar foto?")
Coord -> WebForm : confirmarEliminacion()

FotoCoord -> DelMgr : deletePhoto(fotoId) [SLA: <1000ms]
activate DelMgr

DelMgr -> PersistMgr : markAsDeleted(fotoId) [SLA: <80ms]
activate PersistMgr
PersistMgr -> Foto : update(estado = "Eliminada")
activate Foto
Foto --> PersistMgr : return Foto
deactivate Foto
PersistMgr --> DelMgr : return Result<void>
deactivate PersistMgr

par Eliminacion de Miniaturas
    DelMgr -> CDNMgr : deleteThumbnails(fotoId) [SLA: <500ms]
    activate CDNMgr
    CDNMgr -> CDN : delete(fotoId) [HTTPS]
    activate CDN
    CDN --> CDNMgr : return confirmation
    deactivate CDN
    CDNMgr --> DelMgr : return Result<void>
    deactivate CDNMgr
else Movimiento a Cuarentena
    DelMgr -> S3Mgr : moveToQuarantine(fotoId) [SLA: <2000ms]
    activate S3Mgr
    S3Mgr -> S3 : move(fotoId, bucket: "quarantine") [HTTPS]
    activate S3
    S3 --> S3Mgr : return confirmation
    deactivate S3
    S3Mgr --> DelMgr : return Result<void>
    deactivate S3Mgr
end

DelMgr --> FotoCoord : return Result<void>
deactivate DelMgr

FotoCoord -> EventPub : publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub -> Kafka : publish(topic: "uma.fotos.eliminada", key: fotoId, value: CloudEvent)
activate Kafka
Kafka --> EventPub : return ack
deactivate Kafka
EventPub --> FotoCoord : return Result<void>
deactivate EventPub

par Notificaciones
    FotoCoord -> UMA15Int : notifyProfileUpdate(fotoId) [SLA: <500ms]
    activate UMA15Int
    UMA15Int -> UMA15 : updateProfile(fotoId) [Event-driven]
    activate UMA15
    UMA15 --> UMA15Int : return ack
    deactivate UMA15
    UMA15Int --> FotoCoord : return Result<void>
    deactivate UMA15Int
else
    FotoCoord -> UMA16Int : notifyVisibilityUpdate(fotoId) [SLA: <500ms]
    activate UMA16Int
    UMA16Int -> UMA16 : updateVisibility(fotoId) [Event-driven]
    activate UMA16
    UMA16 --> UMA16Int : return ack
    deactivate UMA16
    UMA16Int --> FotoCoord : return Result<void>
    deactivate UMA16Int
end

FotoCoord -> AuditMgr : logAuditEntry(actor, "FotoEliminada", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr -> AuditEntry : create() [Entity]
activate AuditEntry
AuditEntry --> AuditMgr : return AuditEntry
deactivate AuditEntry
AuditMgr -> KIZUSHI : sealEntry(AuditEntry) [gRPC]
activate KIZUSHI
KIZUSHI --> AuditMgr : return confirmation
deactivate KIZUSHI
AuditMgr --> FotoCoord : return Result<void>
deactivate AuditMgr

FotoCoord -> DelMgr : schedulePermanentDeletion(fotoId, 30) [SLA: <100ms]
activate DelMgr
DelMgr -> FotoElim : save() [Entity]
activate FotoElim
FotoElim --> DelMgr : return FotoEliminada
deactivate FotoElim
DelMgr --> FotoCoord : return Result<void>
deactivate DelMgr

FotoCoord --> API : return DeleteResponse {foto_id, estado: "EnCuarentena", fecha_eliminacion_definitiva} [HTTP 200 OK]
deactivate FotoCoord
API --> WebForm : return 200 + delete confirmation
deactivate API
WebForm --> Coord : showConfirmation("Foto eliminada (en cuarentena 30 dias)")
deactivate WebForm

note right of DelMgr
  **RF-UMA-08-040:**
  **RF-UMA-08-042:**
  Eliminacion segura
  con cuarentena de 30 dias
end note

@enduml

```

**Duración total estimada:** ~1000ms (p50), ~1500ms (p95)

### 5.6. Flujo Alternativo 6: Fallback a S3 Directo cuando CDN no está Disponible

```plantuml
@startuml UC08_Alt_Fallback_CDN
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 6 - Fallback a S3 Directo

control "FotoCoord" as FotoCoord
control "CDNMgr" as CDNMgr
control "FallbackMgr" as FallbackMgr
control "S3Mgr" as S3Mgr
participant "CDN" as CDN
participant "S3" as S3

FotoCoord -> CDNMgr : storeThumbnails(miniaturas) [SLA: <500ms]
activate CDNMgr
CDNMgr -> CDN : upload(miniaturas) [timeout 500ms]
activate CDN

CDN --> CDNMgr : return Error {timeout OR connection refused}
deactivate CDN

CDNMgr -> CDNMgr : activateCircuitBreaker() [Self message]
note right: RNF-UMA-08-019: Circuit breaker se abre tras 5 fallos consecutivos

CDNMgr -> FallbackMgr : handleCDNFallback(miniaturas) [SLA: <100ms]
activate FallbackMgr

FallbackMgr -> S3Mgr : storeInS3Direct(miniaturas) [SLA: <2000ms]
activate S3Mgr
S3Mgr -> S3 : upload(miniaturas) [HTTPS]
activate S3
S3 --> S3Mgr : return confirmation
deactivate S3
S3Mgr --> FallbackMgr : return Result<void>
deactivate S3Mgr

FallbackMgr --> CDNMgr : return Result<void> {miniaturas en S3}
deactivate FallbackMgr

CDNMgr --> FotoCoord : return Result<void> {miniaturas en S3}
deactivate CDNMgr

note right of FallbackMgr
  **RF-UMA-08-019:**
  **UC08.26 (Fallback)**
  Almacenamiento en S3 directo
  cuando CDN no disponible
end note

@enduml

```

**Duración total estimada:** ~2100ms (p50), ~2500ms (p95)

### 5.7. Flujo Alternativo 7: Fallback a Queue Local cuando S3 no está Disponible

```plantuml
@startuml UC08_Alt_Fallback_S3
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Flujo Alternativo 7 - Fallback a Queue Local

control "FotoCoord" as FotoCoord
control "S3Mgr" as S3Mgr
control "FallbackMgr" as FallbackMgr
participant "S3" as S3

FotoCoord -> S3Mgr : storePhoto(archivo) [SLA: <2000ms]
activate S3Mgr
S3Mgr -> S3 : upload(archivo) [timeout 2000ms]
activate S3

S3 --> S3Mgr : return Error {timeout OR connection refused}
deactivate S3

S3Mgr -> S3Mgr : activateCircuitBreaker() [Self message]
note right: RNF-UMA-08-018: Circuit breaker se abre tras 5 fallos consecutivos

S3Mgr -> FallbackMgr : handleS3Fallback(archivo) [SLA: <100ms]
activate FallbackMgr

FallbackMgr -> FallbackMgr : storeInQueueLocal(archivo) [Self message]
FallbackMgr -> FallbackMgr : scheduleRetryJob() [Self message]
FallbackMgr --> S3Mgr : return Result<void> {foto en queue local}
deactivate FallbackMgr

S3Mgr --> FotoCoord : return Result<void> {foto en queue local}
deactivate S3Mgr

note right of FallbackMgr
  **RF-UMA-08-018:**
  **UC08.26 (Fallback)**
  Almacenamiento en queue local
  cuando S3 no disponible
  Job de reintento programado
end note

@enduml

```

**Duración total estimada:** ~2100ms (p50), ~2500ms (p95)

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Error de Formato de Foto

```plantuml
@startuml UC08_Exc_FormatError
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 1 - Error de Formato de Foto (疾風)

control "FotoCoord" as FotoCoord
control "FileVal" as FileVal

FotoCoord -> FileVal : validateFile(archivo) [SLA: <100ms]
activate FileVal

FileVal -> FileVal : validateFormato() [Self message]

alt [Formato no soportado]
    FileVal --> FotoCoord : return Error {FORMATO_NO_SOPORTADO}
    deactivate FileVal
    
    FotoCoord --> FotoCoord : handleError(error)
    note right: Registrar error en AuditTrail
else [Formato soportado]
    FileVal --> FotoCoord : return Result<ArchivoFoto>
    deactivate FileVal
end

note right of FileVal
  **RF-UMA-08-006:**
  Soporte multi-formato
  (JPEG, PNG, HEIC, WebP, TIFF)
end note

@enduml
```

### 6.2. Excepción 2: Error de Validación de Metadata

```plantuml
@startuml UC08_Exc_MetadataError
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 2 - Error de Validacion de Metadata (疾風)

control "FotoCoord" as FotoCoord
control "MetaVal" as MetaVal

FotoCoord -> MetaVal : validateMetadata(metadata) [SLA: <100ms]
activate MetaVal

MetaVal -> MetaVal : validateEstructura() [Self message]
MetaVal -> MetaVal : validateTipos() [Self message]
MetaVal -> MetaVal : validateRangos() [Self message]

alt [Metadata invalida]
    MetaVal --> FotoCoord : return Error {VALIDATION_ERROR, detalles}
    deactivate MetaVal
    
    FotoCoord --> FotoCoord : handleError(error)
    note right: Retornar 400 Bad Request al cliente
else [Metadata valida]
    MetaVal --> FotoCoord : return Result<ResultadoValidacion>
    deactivate MetaVal
end

note right of MetaVal
  **RF-UMA-08-010 a RF-08-014:**
  Validacion de metadata EXIF
  (camara, fecha, GPS, autor)
end note

@enduml
```

### 6.3. Excepción 3: Timeout en Cifrado de Foto

```plantuml
@startuml UC08_Exc_EncryptionTimeout
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 3 - Timeout en Cifrado de Foto (疾風)

control "FotoCoord" as FotoCoord
control "PhotoEnc" as PhotoEnc

FotoCoord -> PhotoEnc : encryptPhoto(archivo) [SLA: <100ms/10MB]
activate PhotoEnc
PhotoEnc -> PhotoEnc : encryptWithAES256GCM() [Self message]

alt [Timeout]
    PhotoEnc --> FotoCoord : return Error {TIMEOUT}
    deactivate PhotoEnc
    
    FotoCoord --> FotoCoord : handleError(error)
    note right: Reintentar con foto mas pequena o comprimir
else [Exito]
    PhotoEnc --> FotoCoord : return Result<ArchivoFoto>
    deactivate PhotoEnc
end

note right of PhotoEnc
  **RF-UMA-08-016:**
  **RS-UMA-08-019:**
  Cifrado en reposo
  con AES-256-GCM
end note

@enduml
```

### 6.4. Excepción 4: S3 no Disponible

```plantuml
@startuml UC08_Exc_S3NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 4 - S3 no Disponible

control "S3Mgr" as S3Mgr
control "FallbackMgr" as FallbackMgr
participant "S3" as S3

S3Mgr -> S3 : upload(archivo) [timeout 2000ms]
activate S3

S3 --> S3Mgr : return Error {TIMEOUT OR CONNECTION_REFUSED}
deactivate S3

S3Mgr -> S3Mgr : activateCircuitBreaker() [Self message]
note right: RNF-UMA-08-020: Circuit breaker se abre tras 5 fallos consecutivos

S3Mgr -> FallbackMgr : handleS3Fallback(archivo) [SLA: <100ms]
activate FallbackMgr

FallbackMgr -> FallbackMgr : storeInQueueLocal(archivo) [Self message]
FallbackMgr --> S3Mgr : return Result<void> {foto en queue local}
deactivate FallbackMgr

note right of FallbackMgr
  **RNF-UMA-08-018:**
  Fallback a queue local
  cuando S3 no disponible
end note

@enduml
```

### 6.5. Excepción 5: CDN no Disponible

```plantuml
@startuml UC08_Exc_CDNNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 5 - CDN no Disponible

control "CDNMgr" as CDNMgr
control "FallbackMgr" as FallbackMgr
control "S3Mgr" as S3Mgr
participant "CDN" as CDN
participant "S3" as S3

CDNMgr -> CDN : upload(miniaturas) [timeout 500ms]
activate CDN

CDN --> CDNMgr : return Error {TIMEOUT OR CONNECTION_REFUSED}
deactivate CDN

CDNMgr -> CDNMgr : activateCircuitBreaker() [Self message]
note right: RNF-UMA-08-019: Circuit breaker se abre tras 5 fallos consecutivos

CDNMgr -> FallbackMgr : handleCDNFallback(miniaturas) [SLA: <100ms]
activate FallbackMgr

FallbackMgr -> S3Mgr : storeInS3Direct(miniaturas) [SLA: <2000ms]
activate S3Mgr
S3Mgr -> S3 : upload(miniaturas) [HTTPS]
activate S3
S3 --> S3Mgr : return confirmation
deactivate S3
S3Mgr --> FallbackMgr : return Result<void>
deactivate S3Mgr

FallbackMgr --> CDNMgr : return Result<void> {miniaturas en S3}
deactivate FallbackMgr

note right of FallbackMgr
  **RNF-UMA-08-019:**
  Fallback a S3 directo
  cuando CDN no disponible
end note

@enduml
```

### 6.6. Excepción 6: KIZUSHI no Disponible

```plantuml
@startuml UC08_Exc_KIZUSHINoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 6 - KIZUSHI no Disponible

control "SealMgr" as SealMgr
participant "KIZUSHI" as KIZUSHI

SealMgr -> KIZUSHI : sealEvent(event) [timeout 1000ms]
activate KIZUSHI

KIZUSHI --> SealMgr : return Error {TIMEOUT OR CONNECTION_REFUSED}
deactivate KIZUSHI

SealMgr -> SealMgr : bufferEventLocally(event) [Self message]

loop Reintentos con Exponential Backoff [1..3]
    SealMgr -> KIZUSHI : sealEvent(event) [timeout 1000ms]
    activate KIZUSHI

    alt [KIZUSHI disponible]
        KIZUSHI --> SealMgr : return confirmation
        deactivate KIZUSHI
    else [KIZUSHI no disponible]
        KIZUSHI --> SealMgr : return Error
        deactivate KIZUSHI
    end
end

alt [Todos los reintentos fallan]
    SealMgr -> SealMgr : sendToDLQ(event) [Self message]
    SealMgr -> SealMgr : alertSRE() [Self message]
    note right: RF-UMA-08-067
else [Algun reintento exitoso]
end

note right of SealMgr
  **RF-UMA-08-067:**
  Buffer + retry + DLQ
  cuando KIZUSHI no disponible
end note

@enduml
```

### 6.7. Excepción 7: Equino No Encontrado

```plantuml
@startuml UC08_Exc_EquinoNoEncontrado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 7 - Equino No Encontrado

control "FotoCoord" as FotoCoord
control "PhotoAssoc" as PhotoAssoc
participant "HITO" as HITO

FotoCoord -> PhotoAssoc : validateRelation(actor, equinoId) [SLA: <100ms]
activate PhotoAssoc
PhotoAssoc -> HITO : validateRelation(actor, equinoId) [REST]
activate HITO

HITO --> PhotoAssoc : return Error {EQUINO_NO_ENCONTRADO}
deactivate HITO

PhotoAssoc --> FotoCoord : return Result.fail(EQUINO_NO_ENCONTRADO)
deactivate PhotoAssoc

FotoCoord --> FotoCoord : handleError(error)
note right: Retornar 404 Not Found al cliente

note right of PhotoAssoc
  **RF-UMA-08-023:**
  Validacion de relacion
  actor-equino
end note

@enduml
```

### 6.8. Excepción 8: Permisos Insuficientes

```plantuml
@startuml UC08_Exc_PermisosInsuficientes
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 8 - Permisos Insuficientes

control "FotoCoord" as FotoCoord
control "AuthzVal" as AuthzVal
participant "SHUGO" as SHUGO

FotoCoord -> AuthzVal : checkPermission(claims, "uma:foto:create") [SLA: <50ms]
activate AuthzVal
AuthzVal -> SHUGO : evaluatePolicies(claims) [OPA/Rego]
activate SHUGO

SHUGO --> AuthzVal : return Decision {deny}
deactivate SHUGO

AuthzVal --> FotoCoord : return Result.fail(INSUFFICIENT_PERMISSIONS)
deactivate AuthzVal

FotoCoord --> FotoCoord : handleError(error)
note right: Retornar 403 Forbidden al cliente
note right: Loguear intento como posible violacion de seguridad

note right of AuthzVal
  **RF-UMA-08-031:**
  **RNF-UMA-08-031:**
  Validacion de permisos
  RBAC + ABAC + ReBAC
end note

@enduml
```

### 6.9. Excepción 9: Duplicada Detectada

```plantuml
@startuml UC08_Exc_DuplicadaDetectada
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 9 - Duplicada Detectada

actor "Coord" as Coord
boundary "WebForm" as WebForm
control "FotoCoord" as FotoCoord
control "DupDet" as DupDet
control "NotifSvc" as NotifSvc
participant "HashP" as HashP

FotoCoord -> DupDet : detectDuplicates(hash) [SLA: <500ms]
activate DupDet
DupDet -> HashP : compareHashes(hash, fotos_existentes)
activate HashP

HashP --> DupDet : return Foto[] {fotos similares}
deactivate HashP

alt [Duplicadas detectadas]
    DupDet --> FotoCoord : return Result<Foto[]> {duplicadas}
    deactivate DupDet

    FotoCoord -> NotifSvc : notifyDuplicates(fotos) [SLA: <500ms]
    activate NotifSvc
    NotifSvc --> FotoCoord : return Result<void>
    deactivate NotifSvc

    FotoCoord --> WebForm : return Error(409, "DUPLICADA_DETECTADA", fotos_similares)

    WebForm -> Coord : mostrarComparacionVisual(fotos)
    Coord -> WebForm : decidirAccion() {reemplazar/subir nueva/cancelar}

    alt [Decision: Cancelar]
        WebForm --> Coord : showConfirmation("Subida cancelada")
    else [Decision: Reemplazar]
        WebForm -> FotoCoord : reemplazarFoto(fotoId, nuevaFoto)
    else [Decision: Subir nueva]
        WebForm -> FotoCoord : subirComoNueva(archivo)
    end
else [Sin duplicadas]
    DupDet --> FotoCoord : return Result<Foto[]> {vacio}
    deactivate DupDet
end

note right of DupDet
  **RF-UMA-08-021:**
  Deteccion de fotos similares
  por hash perceptual
end note

@enduml
```


### 6.10. Excepción 10: Consentimiento Revocado

```plantuml
@startuml UC08_Exc_ConsentimientoRevocado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
autonumber

title Excepcion 10 - Consentimiento Revocado (疾風)

control "FotoCoord" as FotoCoord
control "ConsVal" as ConsVal
control "MetaSan" as MetaSan
control "AuditMgr" as AuditMgr
entity "Consent" as Consent
entity "AuditEntry" as AuditEntry

FotoCoord -> ConsVal : validateConsent(actor, fotoId) [SLA: <50ms]
activate ConsVal
ConsVal -> Consent : checkConsent(actor, fotoId)
activate Consent

alt [Consentimiento vigente]
    Consent --> ConsVal : return Result<boolean> {consentimiento valido}
    deactivate Consent
    ConsVal --> FotoCoord : return Result<boolean>
    deactivate ConsVal
else [Consentimiento revocado]
    Consent --> ConsVal : return Result<boolean> {consentimiento invalido}
    deactivate Consent
    ConsVal --> FotoCoord : return Result<boolean>
    deactivate ConsVal
    
    FotoCoord --> FotoCoord : return Error(403, "CONSENTIMIENTO_INVALIDO")
    note right: RP-UMA-08-012
    
    FotoCoord -> MetaSan : removeGPS(metadata) [SLA: <50ms]
    activate MetaSan
    MetaSan --> FotoCoord : return Result<MetadataEXIF> {sin GPS}
    deactivate MetaSan
    
    FotoCoord -> AuditMgr : logAuditEntry(actor, "ConsentimientoRevocado", fotoId) [SLA: <200ms]
    activate AuditMgr
    AuditMgr -> AuditEntry : create() [Entity]
    activate AuditEntry
    AuditEntry --> AuditMgr : return AuditEntry
    deactivate AuditEntry
    AuditMgr --> FotoCoord : return Result<void>
    deactivate AuditMgr
end

note right of ConsVal
  **RF-UMA-08-035:**
  **RP-UMA-08-012:**
  Validacion de consentimiento
  explicito para geolocalizacion
end note

@enduml
```

---

## 7. Descripción Detallada de Mensajes

### 7.1. Tabla de Mensajes Principales

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 1 | Coord | WebForm | `solicitarSubida()` | Sync | archivo, equinoId | void | < 100ms | RF-001 a RF-008 |
| 2 | WebForm | API | `POST /v1/fotos` | Sync | body: SubirFotoCommand | HTTP 201/400 | < 500ms | RF-001 a RF-077 |
| 3 | API | FotoCoord | `subirFoto()` | Sync | command, actor | Result<FotoResponse> | < 3500ms | RF-001 a RF-077 |
| 4 | FotoCoord | AuthVal | `validateToken()` | Sync | token: string | Result<Claims> | < 50ms | RF-030 |
| 5 | AuthVal | SHUGO | `introspectToken()` | Sync | token | Claims | < 50ms | RF-030 |
| 6 | FotoCoord | AuthzVal | `checkPermission()` | Sync | claims, action | Result<boolean> | < 50ms | RF-031 |
| 7 | FotoCoord | PhotoAssoc | `validateRelation()` | Sync | actor, equinoId | Result<boolean> | < 100ms | RF-023 |
| 8 | FotoCoord | FileVal | `validateFile()` | Sync | archivo | Result<ArchivoFoto> | < 100ms | RF-006 a RF-008 |
| 9 | FotoCoord | EXIFExt | `extractMetadata()` | Sync | archivo | Result<MetadataEXIF> | < 100ms | RF-010 a RF-014 |
| 10 | FotoCoord | MetaSan | `sanitizeMetadata()` | Sync | metadata | Result<MetadataEXIF> | < 50ms | RF-015 |
| 11 | FotoCoord | ConsVal | `validateConsent()` | Sync | actor, fotoId | Result<boolean> | < 50ms | RF-035 |
| 12 | FotoCoord | GPSEnc | `encryptGPS()` | Sync | ubicacion | Result<UbicacionGPS> | < 100ms | RF-036 |
| 13 | FotoCoord | PhotoEnc | `encryptPhoto()` | Sync | archivo | Result<ArchivoFoto> | < 100ms/10MB | RF-016 |
| 14 | FotoCoord | S3Mgr | `storePhoto()` | Sync | archivo | Result<void> | < 2000ms | RF-017 |
| 15 | FotoCoord | ThumbGen | `generateThumbnails()` | Sync | archivo | Result<FotoMiniatura[]> | < 500ms | RF-018 |
| 16 | FotoCoord | CDNMgr | `storeThumbnails()` | Sync | miniaturas | Result<void> | < 500ms | RF-019 |
| 17 | FotoCoord | HashCalc | `calculateHash()` | Sync | archivo | Result<HashPerceptual> | < 300ms | RF-020 |
| 18 | FotoCoord | DupDet | `detectDuplicates()` | Sync | hash | Result<Foto[]> | < 500ms | RF-021 |
| 19 | FotoCoord | PhotoAssoc | `associatePhoto()` | Sync | foto, equinoId | Result<void> | < 50ms | RF-022 |
| 20 | FotoCoord | VisApp | `applyVisibility()` | Sync | foto, visibilidad | Result<void> | < 50ms | RF-029 a RF-034 |
| 21 | FotoCoord | PersistMgr | `persistData()` | Sync | foto | Result<void> | < 80ms | RF-040 |
| 22 | FotoCoord | AuditMgr | `logAuditEntry()` | Sync | actor, accion, recurso | Result<void> | < 200ms | RF-051 |
| 23 | FotoCoord | SealMgr | `sealEvents()` | Sync | events | Result<LTVArchive> | < 500ms | RF-054 |
| 24 | FotoCoord | EventPub | `publishEvents()` | Async | events | Result<void> | < 20ms | RF-057 a RF-067 |
| 25 | FotoCoord | NotifSvc | `notifyStakeholders()` | Sync | foto | Result<void> | < 500ms | RF-028, RF-046 a RF-050 |

### 7.2. Mensajes de Sistemas Externos

| # | De | A | Mensaje | Tipo | Parámetros | Retorno | SLA | RFs |
|---|----|---|---------|------|------------|---------|-----|-----|
| 26 | S3Mgr | S3 | `upload()` | Sync | archivo | confirmation | < 2000ms | RF-017 |
| 27 | CDNMgr | CDN | `upload()` | Sync | miniaturas | confirmation | < 500ms | RF-019 |
| 28 | EventPub | Kafka | `publish()` | Async | topic, key, value | ack | < 20ms | RF-057 a RF-067 |
| 29 | SealMgr | KIZUSHI | `getTimestamp()` | Sync | hash | Timestamp | < 50ms | RF-054 |
| 30 | SealMgr | KIZUSHI | `storeInWORM()` | Sync | archive | ltv_archive_ref | < 200ms | RF-054 |
| 31 | NotifSvc | NOTIFY | `notifyActor()` | Async | — | ack | < 500ms | RF-028 |
| 32 | NotifSvc | UMA15 | `notifyProfileUpdate()` | Async | — | ack | < 500ms | RF-046, RF-047 |
| 33 | NotifSvc | UMA16 | `notifyVisibilityChange()` | Async | — | ack | < 500ms | RF-049, RF-050 |

---

## 8. Matriz de Mensajes vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Mensaje | RFs Cubiertos | % Cobertura |
|---------|---------------|-------------|
| `solicitarSubida()` | RF-001 a RF-008 | 8.8% |
| `POST /v1/fotos` | RF-001 a RF-077 | 100% |
| `subirFoto()` | RF-001 a RF-077 | 100% |
| `validateToken()` | RF-030 | 1.1% |
| `checkPermission()` | RF-031 | 1.1% |
| `validateRelation()` | RF-023 | 1.1% |
| `validateFile()` | RF-006, RF-007, RF-008 | 3.3% |
| `extractMetadata()` | RF-010 a RF-014 | 5.5% |
| `sanitizeMetadata()` | RF-015 | 1.1% |
| `validateConsent()` | RF-035 | 1.1% |
| `encryptGPS()` | RF-036 | 1.1% |
| `encryptPhoto()` | RF-016 | 1.1% |
| `storePhoto()` | RF-017 | 1.1% |
| `generateThumbnails()` | RF-018 | 1.1% |
| `storeThumbnails()` | RF-019 | 1.1% |
| `calculateHash()` | RF-020 | 1.1% |
| `detectDuplicates()` | RF-021 | 1.1% |
| `associatePhoto()` | RF-022 | 1.1% |
| `applyVisibility()` | RF-029 a RF-034 | 6.6% |
| `persistData()` | RF-040 | 1.1% |
| `logAuditEntry()` | RF-051 | 1.1% |
| `sealEvents()` | RF-054 | 1.1% |
| `publishEvents()` | RF-057 a RF-067 | 12.1% |
| `notifyStakeholders()` | RF-028, RF-046 a RF-050 | 6.6% |
| **TOTAL** | **77 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-021 | 100% |
| **Escalabilidad** | RNF-022 a RNF-027 | 100% |
| **Seguridad** | RNF-028 a RNF-037 | 100% |
| **Usabilidad** | RNF-038 a RNF-049 | 100% |
| **Mantenibilidad** | RNF-050 a RNF-057 | 100% |
| **Compliance** | RNF-058 a RNF-068 | 100% |
| **TOTAL** | **68 RNFs** | **100%** |

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Fragmentos de Concurrencia (`par`)

| Fragmento | Descripción | Componentes Involucrados | Sincronización |
|-----------|-------------|--------------------------|----------------|
| **F-001** | Almacenamiento S3 + Generación de Miniaturas | S3Mgr, ThumbGen | Join implícito al final del bloque `par` |
| **F-002** | Sellado criptográfico en paralelo | SealMgr (SHA-512, Ed25519, ML-DSA-65, Timestamp) | Join implícito antes de `createLTVArchive()` |
| **F-003** | Notificaciones en paralelo | NotifSvc -> NOTIFY, UMA15, UMA16 | Join implícito al final del bloque `par` |
| **F-004** | Eliminación de miniaturas + Movimiento a cuarentena | CDNMgr, S3Mgr | Join implícito al final del bloque `par` |
| **F-005** | Notificaciones UMA-15 + UMA-16 | UMA15Int, UMA16Int | Join implícito al final del bloque `par` |

### 9.2. Secciones Críticas (`critical`)

| Sección | Descripción | Componentes Involucrados | Garantía |
|---------|-------------|--------------------------|----------|
| **C-001** | Transacción ACID de persistencia | PersistMgr, Foto, FotoMin, FotoVer, Consent | Atomicidad, Consistencia, Aislamiento, Durabilidad |

### 9.3. Manejo de Race Conditions

| Escenario | Mitigación en Secuencia |
|-----------|-------------------------|
| **Doble subida de misma foto** | Checksum validation en `FileVal` + Unique constraint en BD |
| **Doble cambio de visibilidad** | Optimistic locking con `version` field en `Foto` |
| **Doble eliminación** | Soft delete + idempotency key en `DelMgr` |
| **Subida mientras se elimina** | Estado de foto bloquea operaciones conflictivas |
| **Cambio visibilidad mientras se sube** | Estado de foto bloquea operaciones conflictivas |

---

## 10. Consideraciones de Performance (Timelines)

### 10.1. Timelines por Fase

| Fase | Componentes | p50 | p95 | p99 | SLA |
|------|-------------|-----|-----|-----|-----|
| **Inicio** | Coord, WebForm, API, FotoCoord | 50ms | 100ms | 150ms | < 200ms |
| **Autenticación y Autorización** | AuthVal, AuthzVal, SHUGO | 30ms | 50ms | 80ms | < 100ms |
| **Validación de Relación** | PhotoAssoc, HITO | 50ms | 90ms | 100ms | < 100ms |
| **Validación de Archivo** | FileVal | 50ms | 90ms | 100ms | < 100ms |
| **Extracción y Sanitización de Metadata** | EXIFExt, MetaSan, EXIF | 100ms | 150ms | 200ms | < 200ms |
| **Validación de GPS y Consentimiento** | ConsVal, GPSEnc, Consent | 100ms | 150ms | 200ms | < 200ms |
| **Cifrado de Foto** | PhotoEnc | 50ms | 90ms | 100ms | < 100ms |
| **Almacenamiento S3 + Generación Miniaturas** | S3Mgr, S3, ThumbGen, CDNMgr, CDN | 1500ms | 2500ms | 3000ms | < 3000ms |
| **Cálculo de Hash Perceptual** | HashCalc, HashP | 150ms | 270ms | 300ms | < 300ms |
| **Detección de Duplicadas** | DupDet, HashP | 250ms | 450ms | 500ms | < 500ms |
| **Asociación con Equino** | PhotoAssoc | 25ms | 45ms | 50ms | < 50ms |
| **Aplicación de Visibilidad** | VisApp | 25ms | 45ms | 50ms | < 50ms |
| **Persistencia en BD** | PersistMgr, Foto, FotoMin, FotoVer, Consent | 40ms | 70ms | 80ms | < 80ms |
| **Creación de Audit Entry** | AuditMgr, AuditEntry | 100ms | 180ms | 200ms | < 200ms |
| **Sellado con PQC + LTV** | SealMgr, KIZUSHI | 250ms | 450ms | 500ms | < 500ms |
| **Emisión de Eventos** | EventPub, Kafka | 10ms | 18ms | 20ms | < 20ms |
| **Notificaciones a Stakeholders** | NotifSvc, NOTIFY, UMA15, UMA16 | 250ms | 450ms | 500ms | < 500ms |
| **Respuesta al Cliente** | FotoCoord, API, WebForm, Coord | 25ms | 45ms | 50ms | < 50ms |
| **TOTAL** | — | **~2500ms** | **~4000ms** | **~5000ms** | **< 5000ms** |

### 10.2. Optimizaciones de Performance en Secuencia

| Optimización | Mensaje Afectado | Impacto | Implementación |
|--------------|------------------|---------|----------------|
| **Cache de autenticación** | `validateToken()` | -80% latencia | SHUGO token cache |
| **Batch processing** | `generateThumbnails()` | -60% latencia | Múltiples tamaños en paralelo |
| **Emisión asíncrona** | `publishEvents()` | No bloquea | Kafka producer async |
| **Sellado asíncrono** | `sealEvents()` | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | `notifyStakeholders()` | No bloquea | Event-driven |
| **Circuit breakers** | `storePhoto()`, `storeThumbnails()` | Previene cascading failures | Resilience4j |
| **Parallel batch processing** | `generateThumbnails()` | -80% latencia | Procesamiento paralelo de tamaños |
| **Fallback a S3 directo** | `storeThumbnails()` | No bloquea | CDN fallback |
| **Fallback a queue local** | `storePhoto()` | No bloquea | S3 fallback |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Mensajes Regulatorios

| Mensaje | Regulación | Requisito | Implementación |
|---------|-----------|-----------|----------------|
| `validateFile()` | ISO 11784/11785 | Formato de microchip visible | Validador específico en FileVal |
| `applyVisibility()` | UELN Standard | Formato de UELN visible | Validador específico en VisApp |
| `notifyStakeholders()` | SENASA Res. 211/2019 | Documentación visual | SENASA API call en NotifSvc |
| `logAuditEntry()` | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers en AuditMgr |
| `sealEvents()` | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive en SealMgr |
| `extractMetadata()` | EXIF 3.0 | Metadata de imágenes | Validador específico en EXIFExt |

### 11.2. Mensajes Éticos

| Mensaje | Principio Ético | Implementación |
|---------|-----------------|----------------|
| `validateFile()` | Privacy | Cifrado de fotos |
| `extractMetadata()` | Privacy | Cifrado de metadata |
| `sanitizeMetadata()` | Data Minimization | Solo datos necesarios |
| `logAuditEntry()` | Accountability | Audit trail inmutable |
| `notifyStakeholders()` | Transparency | Notificación a stakeholders |
| `validateConsent()` | Consent | Consentimiento explícito para GPS |

### 11.3. Compliance Checklist

| Requisito | Mensaje | Verificación |
|-----------|---------|--------------|
| **ISO 11784/11785: Formato de microchip** | `validateFile()` | Unit test |
| **UELN Standard: Formato de UELN** | `applyVisibility()` | Unit test |
| **SENASA Res. 211/2019: Documentación visual** | `notifyStakeholders()` | Integration test |
| **Trazabilidad completa** | `logAuditEntry()` | Compliance audit |
| **GDPR Art. 25: Privacy by design** | `encryptPhoto()`, `encryptGPS()` | Privacy audit |
| **GDPR Art. 30: ROPA** | `logAuditEntry()`, `sealEvents()` | Compliance audit |
| **RFC 3126: Long-Term Validation** | `sealEvents()` | Crypto audit |
| **RFC 3161: Timestamp** | `getTimestamp()` | Crypto audit |
| **EXIF 3.0: Metadata de imágenes** | `extractMetadata()` | Unit test |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Mensaje | Origen |
|---------|--------|
| `solicitarSubida()` | `03_Activity_Diagram.md` (Actividad: Subir foto) |
| `validateToken()` | `01_Requirements_Specification.md` (RF-030) |
| `checkPermission()` | `01_Requirements_Specification.md` (RF-031) |
| `validateRelation()` | `01_Requirements_Specification.md` (RF-023) |
| `validateFile()` | `01_Requirements_Specification.md` (RF-006, RF-007, RF-008) |
| `extractMetadata()` | `01_Requirements_Specification.md` (RF-010 a RF-014) |
| `sanitizeMetadata()` | `01_Requirements_Specification.md` (RF-015) |
| `validateConsent()` | `01_Requirements_Specification.md` (RF-035) |
| `encryptGPS()` | `01_Requirements_Specification.md` (RF-036) |
| `encryptPhoto()` | `01_Requirements_Specification.md` (RF-016) |
| `storePhoto()` | `01_Requirements_Specification.md` (RF-017) |
| `generateThumbnails()` | `01_Requirements_Specification.md` (RF-018) |
| `storeThumbnails()` | `01_Requirements_Specification.md` (RF-019) |
| `calculateHash()` | `01_Requirements_Specification.md` (RF-020) |
| `detectDuplicates()` | `01_Requirements_Specification.md` (RF-021) |
| `associatePhoto()` | `01_Requirements_Specification.md` (RF-022) |
| `applyVisibility()` | `01_Requirements_Specification.md` (RF-029 a RF-034) |
| `persistData()` | `01_Requirements_Specification.md` (RF-040) |
| `logAuditEntry()` | `01_Requirements_Specification.md` (RF-051) |
| `sealEvents()` | `01_Requirements_Specification.md` (RF-054) |
| `publishEvents()` | `01_Requirements_Specification.md` (RF-057 a RF-067) |
| `notifyStakeholders()` | `01_Requirements_Specification.md` (RF-028, RF-046 a RF-050) |

### 12.2. Trazabilidad hacia Adelante

| Mensaje | Destino |
|---------|---------|
| `solicitarSubida()` | `08_Final_Class_Design.md` (WebForm, API) |
| `validateToken()` | `08_Final_Class_Design.md` (AuthenticationValidator) |
| `checkPermission()` | `08_Final_Class_Design.md` (AuthorizationValidator) |
| `validateRelation()` | `08_Final_Class_Design.md` (PhotoAssociator) |
| `validateFile()` | `08_Final_Class_Design.md` (FileValidator) |
| `extractMetadata()` | `08_Final_Class_Design.md` (EXIFExtractor) |
| `sanitizeMetadata()` | `08_Final_Class_Design.md` (MetadataSanitizer) |
| `validateConsent()` | `08_Final_Class_Design.md` (ConsentValidator) |
| `encryptGPS()` | `08_Final_Class_Design.md` (GPSEncryptor) |
| `encryptPhoto()` | `08_Final_Class_Design.md` (PhotoEncryptor) |
| `storePhoto()` | `08_Final_Class_Design.md` (S3Manager) |
| `generateThumbnails()` | `08_Final_Class_Design.md` (ThumbnailGenerator) |
| `storeThumbnails()` | `08_Final_Class_Design.md` (CDNManager) |
| `calculateHash()` | `08_Final_Class_Design.md` (HashCalculator) |
| `detectDuplicates()` | `08_Final_Class_Design.md` (DuplicateDetector) |
| `associatePhoto()` | `08_Final_Class_Design.md` (PhotoAssociator) |
| `applyVisibility()` | `08_Final_Class_Design.md` (VisibilityApplier) |
| `persistData()` | `08_Final_Class_Design.md` (PersistenceManager, Entities) |
| `logAuditEntry()` | `08_Final_Class_Design.md` (AuditTrailManager) |
| `sealEvents()` | `08_Final_Class_Design.md` (SealingManager) |
| `publishEvents()` | `08_Final_Class_Design.md` (EventPublisher) |
| `notifyStakeholders()` | `08_Final_Class_Design.md` (NotificationService) |

---

## 13. ADRs del Diagrama

### 13.1. ADR-SD-UC08-001: Orchestrator Pattern con FotoCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de fotos tiene múltiples operaciones (subida, validación, cifrado, almacenamiento, miniaturas, hash, detección, asociación, visibilidad, persistencia, notificación) con dependencias complejas, incluyendo integración con UMA-15 y UMA-16.
- **Decisión**: Usar FotoCoordinator como orchestrator central que coordina todas las operaciones en secuencia.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 13.2. ADR-SD-UC08-002: Secciones Críticas (`critical`) para Transacciones ACID

- **Estado**: ✅ Accepted
- **Contexto:** La persistencia de fotos, miniaturas, versiones y consentimientos requiere garantías fuertes de atomicidad, consistencia, aislamiento y durabilidad.
- **Decisión**: Usar fragmentos `critical` en el diagrama de secuencia para denotar secciones que no pueden ser interrumpidas y deben ejecutarse como una transacción ACID.
- **Consecuencias**:
  - ✅ Garantía de integridad de datos
  - ✅ Rollback automático en caso de fallo
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Posible bloqueo de recursos durante la transacción
  - ⚠️ Requiere manejo adecuado de timeouts
  - ⚠️ Necesita monitoreo de transacciones largas

### 13.3. ADR-SD-UC08-003: Fragmentos Paralelos (`par`) para Operaciones Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Operaciones como el almacenamiento S3 + generación de miniaturas, sellado criptográfico (SHA-512, Ed25519, ML-DSA-65, Timestamp) y notificaciones a múltiples stakeholders (NOTIFY, UMA-15, UMA-16) son independientes y pueden ejecutarse en paralelo.
- **Decisión**: Usar fragmentos `par` en el diagrama de secuencia para modelar concurrencia explícita.
- **Consecuencias**:
  - ✅ Reduce latencia total (-40% en almacenamiento, -30% en sellado, -60% en notificaciones)
  - ✅ Modelo fiel a la implementación
  - ✅ Manejo explícito de fallos parciales
  - ⚠️ Complejidad de sincronización
  - ⚠️ Requiere join conditions claras
  - ⚠️ Posible overhead de coordinación

### 13.4. ADR-SD-UC08-004: Fallbacks Graceful con Fragmentos `alt`

- **Estado**: ✅ Accepted
- **Contexto:** UC08 tiene 3 fallbacks específicos: S3 directo (CDN), queue local (S3), validación manual (hash).
- **Decisión**: Modelar fallbacks como fragmentos `alt` en el diagrama de secuencia para mostrar claramente el flujo alternativo cuando el servicio principal no está disponible.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de servicios externos
  - ✅ Continuidad del servicio
  - ✅ Claridad en el diseño para desarrolladores
  - ⚠️ Menor calidad de servicio durante fallback
  - ⚠️ Requiere mantenimiento de lógica de fallback
  - ⚠️ Necesita monitoring de uso de fallbacks

### 13.5. ADR-SD-UC08-005: Bucles (`loop`) para Reintentos con Exponential Backoff

- **Estado**: ✅ Accepted
- **Contexto:** Los reintentos de operaciones fallidas (KIZUSHI, S3, CDN) requieren backoff exponencial para evitar saturar los servicios.
- **Decisión**: Usar fragmentos `loop` en el diagrama de secuencia para modelar el procesamiento iterativo de reintentos con backoff.
- **Consecuencias**:
  - ✅ Control de uso de recursos
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere CheckpointManager
  - ⚠️ Complejidad de manejo de reintentos fallidos
  - ⚠️ Necesita monitoring de reintentos

### 13.6. ADR-SD-UC08-006: Mensajes Asíncronos para Eventos y Notificaciones

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de eventos de dominio y las notificaciones a stakeholders no deben bloquear el flujo principal de subida.
- **Decisión**: Usar mensajes asíncronos (flecha abierta) para `publishEvents()` y `notifyStakeholders()`.
- **Consecuencias**:
  - ✅ No bloquea el flujo principal
  - ✅ Mejor performance percibida
  - ✅ Resiliencia ante fallos de consumidores
  - ⚠️ Requiere manejo de mensajes perdidos (DLQ)
  - ⚠️ Complejidad de debugging de flujos asíncronos
  - ⚠️ Necesita monitoring de colas

### 13.7. ADR-SD-UC08-007: Consentimiento Explícito para Geolocalización

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener GPS en metadata EXIF, lo que revela ubicación del actor/equino.
- **Decisión**: Modelar un flujo alternativo que solicita consentimiento explícito antes de almacenar GPS, con opción de eliminarlo automáticamente si no se otorga.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Protección de privacidad
  - ✅ Control granular del actor
  - ⚠️ Fricción adicional en flujo de subida
  - ⚠️ Requiere UI clara para consentimiento
  - ⚠️ Necesita versionado de consentimientos

### 13.8. ADR-SD-UC08-008: Versionado de Fotos con Preservación de Historial

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden querer reemplazar fotos manteniendo historial completo.
- **Decisión**: Modelar un flujo alternativo de versionado que crea snapshot de versión anterior y la preserva en histórico.
- **Consecuencias**:
  - ✅ Historial completo de cambios
  - ✅ Posibilidad de restaurar versiones
  - ✅ Audit trail de cambios
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI para visualizar historial

### 13.9. ADR-SD-UC08-009: Eliminación Segura con Cuarentena

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos eliminadas pueden necesitar ser recuperadas o auditadas.
- **Decisión**: Modelar un flujo alternativo de eliminación segura con movimiento a bucket de cuarentena (30 días) antes de eliminación definitiva.
- **Consecuencias**:
  - ✅ Posibilidad de recuperación
  - ✅ Audit trail completo
  - ✅ Cumplimiento de requisitos legales
  - ⚠️ Storage adicional durante cuarentena
  - ⚠️ Complejidad de gestión de cuarentena
  - ⚠️ Necesita job de limpieza automática

### 13.10. ADR-SD-UC08-010: Circuit Breakers en Integraciones Externas

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs externas (S3, CDN, KIZUSHI) pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Modelar la activación de circuit breakers en el diagrama de secuencia cuando se detectan fallos consecutivos.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Fail-fast para el usuario
  - ✅ Tiempo de recuperación para el servicio externo
  - ⚠️ Requiere configuración de umbrales
  - ⚠️ Necesita monitoring de estado del circuit breaker
  - ⚠️ Necesita lógica de fallback asociada

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-SD-UC08-001** | FotoCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-SD-UC08-002** | CDN no disponible | 3 | 4 | 12 | Circuit breaker + fallback a S3 directo | Integration Lead |
| **RISK-SD-UC08-003** | S3 no disponible | 2 | 5 | 10 | Circuit breaker + fallback a queue local | SRE Lead |
| **RISK-SD-UC08-004** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-SD-UC08-005** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-SD-UC08-006** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-SD-UC08-007** | Versionado falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de versionado + monitoring | DBA Lead |
| **RISK-SD-UC08-008** | Fotos se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-SD-UC08-009** | GPS se filtra | 2 | 4 | 8 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-SD-UC08-010** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-SD-UC08-011** | Pérdida de progreso en generación de miniaturas | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-SD-UC08-012** | Performance degradation por foto grande | 3 | 3 | 9 | Streaming + chunking + batch processing | Data Architect |
| **RISK-SD-UC08-013** | Resolución manual no se completa en 24h | 3 | 3 | 9 | Escalado automático + alertas | Operations Lead |
| **RISK-SD-UC08-014** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-SD-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 15. Evolución hacia el Final Class Design

### 15.1. Mapeo de Mensajes a Métodos de Clase

| Mensaje en Secuencia | Clase Destino | Método Destino |
|----------------------|---------------|----------------|
| `solicitarSubida()` | `WebFormController` | `solicitarSubida()` |
| `POST /v1/fotos` | `FotoAPI` | `subirFoto()` |
| `subirFoto()` | `FotoCoordinator` | `subirFoto()` |
| `validateToken()` | `AuthenticationValidator` | `validateToken()` |
| `checkPermission()` | `AuthorizationValidator` | `checkPermission()` |
| `validateRelation()` | `PhotoAssociator` | `validateRelation()` |
| `validateFile()` | `FileValidator` | `validateFile()` |
| `extractMetadata()` | `EXIFExtractor` | `extractMetadata()` |
| `sanitizeMetadata()` | `MetadataSanitizer` | `sanitizeMetadata()` |
| `validateConsent()` | `ConsentValidator` | `validateConsent()` |
| `encryptGPS()` | `GPSEncryptor` | `encryptGPS()` |
| `encryptPhoto()` | `PhotoEncryptor` | `encryptPhoto()` |
| `storePhoto()` | `S3Manager` | `storePhoto()` |
| `generateThumbnails()` | `ThumbnailGenerator` | `generateThumbnails()` |
| `storeThumbnails()` | `CDNManager` | `storeThumbnails()` |
| `calculateHash()` | `HashCalculator` | `calculateHash()` |
| `detectDuplicates()` | `DuplicateDetector` | `detectDuplicates()` |
| `associatePhoto()` | `PhotoAssociator` | `associatePhoto()` |
| `applyVisibility()` | `VisibilityApplier` | `applyVisibility()` |
| `persistData()` | `PersistenceManager` | `persistData()` |
| `logAuditEntry()` | `AuditTrailManager` | `logAuditEntry()` |
| `sealEvents()` | `SealingManager` | `sealEvents()` |
| `publishEvents()` | `EventPublisher` | `publishEvents()` |
| `notifyStakeholders()` | `NotificationService` | `notifyStakeholders()` |

### 15.2. Mapeo de Entidades a Clases

| Entidad en Secuencia | Clase Destino |
|----------------------|---------------|
| `Foto` | `Foto` (Aggregate Root) |
| `FotoVersion` | `FotoVersion` (Entity) |
| `FotoMiniatura` | `FotoMiniatura` (Entity) |
| `FotoTag` | `FotoTag` (Entity) |
| `ConsentimientoGeolocalizacion` | `ConsentimientoGeolocalizacion` (Entity) |
| `FotoEliminada` | `FotoEliminada` (Entity) |
| `ArchivoFoto` | `ArchivoFoto` (Value Object) |
| `MetadataEXIF` | `MetadataEXIF` (Value Object) |
| `UbicacionGPS` | `UbicacionGPS` (Value Object) |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | Requisitos que los mensajes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-08) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-08) | Entidades que intercambian mensajes |
| `05_State_Machine_Diagram.md` (UMA-08) | Estados gestionados por los componentes |
| `06_Robustness_Diagram.md` (UMA-08) | Componentes BCE que intercambian mensajes |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en fotos y GPS |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25) |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

### 16.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest, WireMock | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Diagrama de Secuencia con 1 diagrama principal, 7 diagramas alternativos, 10 diagramas de excepción, descripción detallada de mensajes, matrices de trazabilidad, consideraciones de concurrencia/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 18. Anexos

- **Anexo A:** Diagrama de Secuencia Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos en PlantUML (source code)
- **Anexo C:** Diagramas de Flujos de Excepción en PlantUML (source code)
- **Anexo D:** Matriz de Mensajes vs. Requisitos (CSV)
- **Anexo E:** Mapeo de Mensajes a Métodos de Clase (CSV)
- **Anexo F:** Performance Timelines por Mensaje
- **Anexo G:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo H:** Ethics Compliance Checklist (GDPR Art. 25)
- **Anexo I:** UML 2.5 Sequence Diagram Specification
- **Anexo J:** ICONIX Process Documentation
- **Anexo K:** ISO 11784/11785 - Microchips de Animales
- **Anexo L:** UELN Standard (WAHO)
- **Anexo M:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo N:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo O:** GDPR Art. 25 - Privacy by Design
- **Anexo P:** GDPR - Protección de Datos
- **Anexo Q:** ISO 27001 - Gestión de Seguridad
- **Anexo R:** SOC 2 Type II - Controles de Seguridad
- **Anexo S:** EXIF 3.0 Specification
- **Anexo T:** Lista de Formatos de Foto Soportados
- **Anexo U:** Ejemplos de Metadata EXIF
- **Anexo V:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo W:** Configuración de CDN
- **Anexo X:** Procedimiento de Sanitización de Metadata
- **Anexo Y:** Procedimiento de Versionado de Fotos
- **Anexo Z:** Procedimiento de Eliminación Segura
- **Anexo AA:** Procedimiento de Cambio de Visibilidad
- **Anexo AB:** Procedimiento de Consentimiento de Geolocalización
- **Anexo AC:** Procedimiento de Detección de Duplicadas

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de secuencia como corazón de las interacciones dinámicas de la gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⏱️ Este documento contiene el diagrama de secuencia del UC UMA-08. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>