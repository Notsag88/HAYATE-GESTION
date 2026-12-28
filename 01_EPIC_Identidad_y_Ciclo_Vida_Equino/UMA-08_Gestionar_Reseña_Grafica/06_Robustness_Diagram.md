# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Robustez](#3-principios-de-diseño-del-diagrama-de-robustez)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Diagrama de Robustez Principal (BCE Completo)](#5-diagrama-de-robustez-principal-bce-completo)
- [6. Componentes Boundary (Interfaces)](#6-componentes-boundary-interfaces)
- [7. Componentes Control (Coordinadores)](#7-componentes-control-coordinadores)
- [8. Componentes Entity (Entidades de Dominio)](#8-componentes-entity-entidades-de-dominio)
- [9. Actores Externos](#9-actores-externos)
- [10. Reglas de Conexión BCE](#10-reglas-de-conexión-bce)
- [11. Matriz de Componentes vs. Requisitos](#11-matriz-de-componentes-vs-requisitos)
- [12. Matriz de Componentes vs. Actividades](#12-matriz-de-componentes-vs-actividades)
- [13. Matriz de Componentes vs. Estados](#13-matriz-de-componentes-vs-estados)
- [14. Flujos de Interacción Principales](#14-flujos-de-interacción-principales)
- [15. Consideraciones de Seguridad y Privacidad](#15-consideraciones-de-seguridad-y-privacidad)
- [16. Consideraciones de Performance](#16-consideraciones-de-performance)
- [17. Consideraciones Regulatorias, de Compliance y Éticas](#17-consideraciones-regulatorias-de-compliance-y-éticas)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Diagrama](#19-adrs-del-diagrama)
- [20. Riesgos Específicos](#20-riesgos-específicos)
- [21. Evolución hacia el Diagrama de Secuencia](#21-evolución-hacia-el-diagrama-de-secuencia)
- [22. Referencias Cruzadas](#22-referencias-cruzadas)
- [23. Historial de Cambios](#23-historial-de-cambios)
- [24. Anexos](#24-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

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

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson
9. **Modelar procesamiento multimedia**: Componentes específicos para gestión de fotos
10. **Modelar procesamiento asíncrono**: Componentes para generación de miniaturas
11. **Modelar integración bidireccional**: Con UMA-15 y UMA-16
12. **Modelar fallbacks graceful**: A S3 directo, queue local, validación manual
13. **Modelar protección especial**: De fotos y GPS (GDPR Art. 25)
14. **Modelar versionado**: Con preservación de historial
15. **Modelar eliminación segura**: Con cuarentena de 30 días

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **14 componentes Boundary** (interfaces de usuario, API, sistemas multimedia, parsers, extractores)
- ✅ **28 componentes Control** (coordinadores de lógica de negocio)
- ✅ **9 componentes Entity** (aggregate root, entidades, VOs relacionados)
- ✅ **14 componentes Value Object** (tipos, estados, identificadores)
- ✅ **13 actores** (3 primarios, 7 secundarios internos, 3 secundarios externos)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **8 flujos de interacción** principales (uno por cada operación clave)
- ✅ **Consideraciones de seguridad, privacidad, performance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos
- ✅ **Evolución** hacia el diagrama de secuencia

### 1.4. No Alcance

- ❌ Diagrama de secuencia detallado (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Implementación de código (→ repositorio)
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-08) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-08) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-08) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-08) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | **Integración bidireccional**: validación de equinos, perfil integral, visibilidad |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC08 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Coordinador, Veterinario, Propietario |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebFormGaleria, APIEndpoint, FileParser |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | FotoCoordinator, FileValidator |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Foto, FotoVersion, FotoMiniatura |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC08 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Coordinador → WebFormGaleria |
| **R2** | Boundary → Control | ✅ WebFormGaleria → FotoCoordinator |
| **R3** | Control → Entity | ✅ FotoCoordinator → Foto |
| **R4** | Control → Control | ✅ FotoCoordinator → FileValidator |
| **R5** | Entity → Entity | ✅ Foto → FotoVersion |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC08 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC08 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC08 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC08 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC08 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC08 |

### 2.3. Proceso ICONIX

**Fases aplicadas:**

1. **Domain Modeling** → `04_Initial_Domain_Model.md` ✅
2. **Use Case Modeling** → `02_Use_Case_Diagram.md` ✅
3. **Robustness Analysis** → **Este documento** 🎯
4. **Sequence Diagrams** → `07_Sequence_Diagram.md` ⏳
5. **Class Design** → `08_Final_Class_Design.md` ⏳

### 2.4. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **RD1** | **Single Responsibility** | Cada componente tiene una responsabilidad clara |
| **RD2** | **High Cohesion** | Componentes relacionados están juntos |
| **RD3** | **Low Coupling** | Dependencias mínimas entre componentes |
| **RD4** | **BCE Compliance** | Todas las conexiones siguen reglas de Jacobson |
| **RD5** | **Traceability** | Cada componente trazable a requisitos |
| **RD6** | **Testability** | Componentes diseñados para ser testeables |
| **RD7** | **Reusability** | Controls reutilizables entre UCs |
| **RD8** | **Completeness** | Todos los flujos cubiertos por componentes |
| **RD9** | **Consistency** | Notación UML estándar en todo el diagrama |
| **RD10** | **Readability** | Diagrama legible y bien organizado |
| **RD11** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente |
| **RD12** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing |
| **RD13** | **Async-Processing-Aware** | Procesamiento asíncrono con generación de miniaturas |
| **RD14** | **Versioning-Aware** | Versionado de fotos con preservación de historial |
| **RD15** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 |
| **RD16** | **Privacy-Aware** | Protección de fotos y GPS (GDPR Art. 25) |
| **RD17** | **Consent-Aware** | Consentimiento explícito para geolocalización |
| **RD18** | **Graceful Fallback** | Fallbacks graceful modelados |
| **RD19** | **Bidirectional Integration** | Integración con UMA-15 y UMA-16 |
| **RD20** | **CDN-Aware** | Distribución de contenido con invalidación rápida |
| **RD21** | **Encryption-Aware** | Cifrado de fotos y GPS con AES-256-GCM |
| **RD22** | **Checkpoint-Aware** | Recovery points para fallos |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Coordinador`, `Veterinario`, `Propietario` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormGaleria`, `APIEndpoint`, `FileParser` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `FotoCoordinator`, `FileValidator` |
| **Entity** | Sustantivo de dominio | `Foto`, `FotoVersion`, `FotoMiniatura` |
| **Value Object** | Sustantivo de dominio | `ArchivoFoto`, `MetadataEXIF`, `UbicacionGPS` |
| **Message** | verbo + sustantivo (camelCase) | `subirFoto()`, `validarArchivo()` |
| **Parameter** | nombre: Tipo | `archivo: ArchivoFoto`, `visibilidad: VisibilidadFoto` |
| **Return** | `return Result<Tipo>` | `return Result<Foto>` |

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

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Robustness Diagram en el Flujo de Diseño

```plantuml
@startuml Design_Process_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Diseño - Posicion del Robustness Diagram (疾風)

rectangle "Analisis" {
    rectangle "Requirements\nSpecification" as Req
    rectangle "Use Case\nDiagram" as UC
    rectangle "Activity\nDiagram" as Act
}

rectangle "Diseno" {
    rectangle "Domain Model\n(Initial)" as DM
    rectangle "State Machine\nDiagram" as SM
    rectangle "Robustness\nDiagram" as RD
    rectangle "Sequence\nDiagram" as SD
    rectangle "Final Class\nDesign" as CD
}

rectangle "Implementacion" {
    rectangle "Codigo\nTypeScript" as Code
    rectangle "Tests\nUnit/Int/E2E" as Tests
}

Req --> UC : "Refina"
UC --> Act : "Detalla flujos"
Act --> DM : "Identifica entidades"
DM --> SM : "Modela estados"
SM --> RD : "Asigna responsabilidades"
RD --> SD : "Define interacciones"
SD --> CD : "Disena clases"
CD --> Code : "Implementa"
Code --> Tests : "Valida"

note right of RD
  **ESTE DOCUMENTO:**
  Puente entre analisis
  estatico y diseno
  dinamico
end note

@enduml
```

### 4.2. Evolución desde el Modelo de Dominio Inicial

| Elemento en `04_Initial_Domain_Model.md` | Evolución en Robustness Diagram |
|------------------------------------------|--------------------------------|
| **Aggregate Root: Foto** | → Entity `Foto` + Control `FotoCoordinator` |
| **Entity: FotoVersion** | → Entity `FotoVersion` + Control `VersioningManager` |
| **Entity: FotoMiniatura** | → Entity `FotoMiniatura` + Control `ThumbnailGenerator` |
| **Entity: FotoTag** | → Entity `FotoTag` + Control `TagManager` |
| **Entity: ConsentimientoGeolocalizacion** | → Entity `ConsentimientoGeolocalizacion` + Control `ConsentValidator` |
| **Entity: FotoEliminada** | → Entity `FotoEliminada` + Control `DeletionManager` |
| **VO: ArchivoFoto** | → VO `ArchivoFoto` + Control `FileValidator` |
| **VO: MetadataEXIF** | → VO `MetadataEXIF` + Control `EXIFExtractor` |
| **VO: UbicacionGPS** | → VO `UbicacionGPS` + Control `GPSEncryptor` |
| **VO: HashPerceptual** | → VO `HashPerceptual` + Control `HashCalculator` |
| **VO: VisibilidadFoto** | → VO `VisibilidadFoto` + Control `VisibilityManager` |
| **VO: ChecksumFoto** | → VO `ChecksumFoto` + Control `ChecksumCalculator` |
| **VO: MiniaturaConfig** | → VO `MiniaturaConfig` + Control `ThumbnailGenerator` |
| **VO: Etiqueta** | → VO `Etiqueta` + Control `TagManager` |
| **VO: AuditEntry** | → VO `AuditEntry` + Control `AuditTrailManager` |
| **VO: FirmaHibrida** | → VO `FirmaHibrida` + Control `SealingManager` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Boundaries** | 9 | 13 | 12 | 12 | 14 | 12 | 14 | **14** (+ FileParser, MetadataExtractor, ThumbnailGenerator, HashCalculator, CDNManager, S3Manager, VersionManager, DeletionManager) |
| **Controls** | 10 | 18 | 20 | 26 | 28 | 26 | 28 | **28** (+ FotoCoordinator, FileValidator, MetadataValidator, SizeValidator, ChecksumCalculator, EXIFExtractor, MetadataSanitizer, PhotoEncryptor, GPSEncryptor, ConsentValidator, ThumbnailGenerator, HashCalculator, DuplicateDetector, PhotoAssociator, VisibilityApplier, PersistenceManager, AuditTrailManager, EventPublisher, SealingManager, CDNManager, S3Manager, NotificationService, UMA15Integration, UMA16Integration, VersioningManager, DeletionManager, FallbackManager, StatisticsCalculator) |
| **Entities** | 5 | 7 | 9 | 6 | 8 | 6 | 9 | **9** (+ Foto, FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada, ArchivoFoto, MetadataEXIF, UbicacionGPS) |
| **Value Objects** | 8 | 11 | 12 | 10 | 12 | 10 | 12 | **14** (+ FormatoFoto, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry, FirmaHibrida, DatosCifrados, EstadoFoto, EstadoVersion, EstadoMiniatura, EstadoConsentimiento) |
| **Actors** | 11 | 13 | 11 | 13 | 14 | 12 | 13 | **13** (+ Coordinador, Veterinario, Propietario, S3, CDN, UMA-15, UMA-16, Camera/Mobile, EXIF Parser, Hash Perceptual Service) |
| **Multimedia Components** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **6** (FileParser, MetadataExtractor, ThumbnailGenerator, HashCalculator, CDNManager, S3Manager) |
| **Security Components** | 0 | 0 | 0 | 0 | 3 | 4 | 4 | **5** (PhotoEncryptor, GPSEncryptor, MetadataSanitizer, ConsentValidator, SealingManager) |
| **Versioning Components** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **1** (VersioningManager) |
| **Deletion Components** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **1** (DeletionManager) |
| **Fallback Components** | 0 | 0 | 0 | 0 | 0 | 0 | 1 | **1** (FallbackManager con 3 fallbacks) |
| **Bidirectional Integration** | No | No | No | No | Sí | Sí | Sí | **Sí** (UMA-15 + UMA-16) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC08_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) - UC08: Resena Grafica (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Coordinador" as Coord #1976D2
actor "Veterinario" as Vet #1976D2
actor "Propietario" as Prop #1976D2

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM" as SHUGO #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "UMA-15\n(Perfil Integral)" as UMA15 #757575
actor "UMA-16\n(Visibilidad)" as UMA16 #757575
actor "S3 WORM\n(Storage)" as S3 #757575
actor "CDN\n(Distribucion)" as CDN #757575

' ===== ACTORES SECUNDARIOS EXTERNOS =====
actor "Camara/Movil\n(Fuente de Fotos)" as Camera #795548
actor "EXIF Parser\n(Metadata)" as EXIF #795548
actor "Hash Perceptual\nService" as HashP #795548

' ===== BOUNDARIES =====
package "Boundaries (Interfaces)" {
    boundary "WebForm\nGaleria" as WebForm #1976D2
    boundary "API Endpoint\n/v1/fotos/*" as API #1976D2
    boundary "File Parser\n(Multi-formato)" as FileParser #795548
    boundary "Metadata\nExtractor" as MetadataExtractor #795548
    boundary "Thumbnail\nGenerator" as ThumbnailGenerator #795548
    boundary "Hash\nCalculator" as HashCalculator #795548
    boundary "CDN\nInterface" as CDN_IF #1976D2
    boundary "S3\nInterface" as S3_IF #1976D2
    boundary "UMA-15\nInterface" as UMA15_IF #1976D2
    boundary "UMA-16\nInterface" as UMA16_IF #1976D2
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
}

' ===== CONTROLS =====
package "Controls (Coordinadores)" {
    control "Foto\nCoordinator" as FotoCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "File\nValidator" as FileVal #388E3C
    control "Metadata\nValidator" as MetaVal #388E3C
    control "Size\nValidator" as SizeVal #388E3C
    control "Checksum\nCalculator" as CheckCalc #388E3C
    control "EXIF\nExtractor" as EXIFExt #388E3C
    control "Metadata\nSanitizer" as MetaSan #388E3C
    control "Photo\nEncryptor" as PhotoEnc #388E3C
    control "GPS\nEncryptor" as GPSEnc #388E3C
    control "Consent\nValidator" as ConsVal #388E3C
    control "Thumbnail\nGenerator" as ThumbGen #388E3C
    control "Hash\nCalculator" as HashCalc #388E3C
    control "Duplicate\nDetector" as DupDet #388E3C
    control "Photo\nAssociator" as PhotoAssoc #388E3C
    control "Visibility\nApplier" as VisApp #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Audit Trail\nManager" as AuditMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
    control "CDN\nManager" as CDNMgr #388E3C
    control "S3\nManager" as S3Mgr #388E3C
    control "Notification\nService" as NotifSvc #388E3C
    control "UMA-15\nIntegration" as UMA15Int #388E3C
    control "UMA-16\nIntegration" as UMA16Int #388E3C
    control "Versioning\nManager" as VerMgr #388E3C
    control "Deletion\nManager" as DelMgr #388E3C
    control "Fallback\nManager" as FallbackMgr #388E3C
}

' ===== ENTITIES =====
package "Entities (Dominio)" {
    entity "Foto\n(Aggregate Root)" as Foto #F57C00
    entity "FotoVersion" as FotoVer #F57C00
    entity "FotoMiniatura" as FotoMin #F57C00
    entity "FotoTag" as FotoTag #F57C00
    entity "ConsentimientoGeolocalizacion" as Consent #F57C00
    entity "FotoEliminada" as FotoElim #F57C00
}

' ===== VALUE OBJECTS =====
package "Value Objects" {
    entity "ArchivoFoto" as Archivo #7B1FA2
    entity "MetadataEXIF" as Metadata #7B1FA2
    entity "UbicacionGPS" as Ubicacion #7B1FA2
    entity "HashPerceptual" as Hash #7B1FA2
    entity "VisibilidadFoto" as Visibilidad #7B1FA2
    entity "ChecksumFoto" as Checksum #7B1FA2
    entity "MiniaturaConfig" as MiniConfig #7B1FA2
    entity "Etiqueta" as Etiqueta #7B1FA2
    entity "AuditEntry" as AuditEntry #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
}

' ===== RELACIONES ACTOR -> BOUNDARY =====
Coord --> WebForm : "Sube fotos\nGestiona visibilidad\nEtiqueta y ordena"
Vet --> WebForm : "Sube fotos clinicas\nGestiona visibilidad"
Prop --> WebForm : "Sube fotos personales\nGestiona visibilidad"
Camera --> FileParser : "Provee fotos"
EXIF --> MetadataExtractor : "Provee metadata"
HashP --> HashCalculator : "Provee hash"

' ===== RELACIONES BOUNDARY -> CONTROL =====
WebForm --> FotoCoord : "Submit foto"
API --> FotoCoord : "Forward request"
FileParser --> FileVal : "Parse file"
MetadataExtractor --> EXIFExt : "Extract metadata"
ThumbnailGenerator --> ThumbGen : "Generate thumbnails"
HashCalculator --> HashCalc : "Calculate hash"
CDN_IF --> CDNMgr : "Store thumbnails"
S3_IF --> S3Mgr : "Store photo"
UMA15_IF --> UMA15Int : "Update profile"
UMA16_IF --> UMA16Int : "Apply visibility"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
HITO_IF --> PhotoAssoc : "Validate relation"
KIZUSHI_IF --> AuditMgr : "Log audit entry"
KIZUSHI_IF --> SealMgr : "Seal with PQC"
NOTIFY_IF --> NotifSvc : "Send notifications"

' ===== RELACIONES CONTROL -> CONTROL =====
FotoCoord --> AuthVal : "Validate auth"
FotoCoord --> AuthzVal : "Validate perms"
FotoCoord --> FileVal : "Validate file"
FotoCoord --> MetaVal : "Validate metadata"
FotoCoord --> SizeVal : "Validate size"
FotoCoord --> CheckCalc : "Calculate checksum"
FotoCoord --> EXIFExt : "Extract EXIF"
FotoCoord --> MetaSan : "Sanitize metadata"
FotoCoord --> PhotoEnc : "Encrypt photo"
FotoCoord --> GPSEnc : "Encrypt GPS"
FotoCoord --> ConsVal : "Validate consent"
FotoCoord --> ThumbGen : "Generate thumbnails"
FotoCoord --> HashCalc : "Calculate hash"
FotoCoord --> DupDet : "Detect duplicates"
FotoCoord --> PhotoAssoc : "Associate photo"
FotoCoord --> VisApp : "Apply visibility"
FotoCoord --> PersistMgr : "Persist data"
FotoCoord --> AuditMgr : "Log audit entry"
FotoCoord --> EventPub : "Publish events"
FotoCoord --> SealMgr : "Seal events"
FotoCoord --> CDNMgr : "Manage CDN"
FotoCoord --> S3Mgr : "Manage S3"
FotoCoord --> NotifSvc : "Notify stakeholders"
FotoCoord --> UMA15Int : "Integrate UMA-15"
FotoCoord --> UMA16Int : "Integrate UMA-16"
FotoCoord --> VerMgr : "Manage versioning"
FotoCoord --> DelMgr : "Manage deletion"
FotoCoord --> FallbackMgr : "Handle fallbacks"

FileVal --> FileParser : "Parse file"
EXIFExt --> MetadataExtractor : "Extract metadata"
ThumbGen --> ThumbnailGenerator : "Generate thumbnails"
HashCalc --> HashCalculator : "Calculate hash"
DupDet --> HashCalculator : "Compare hashes"
PhotoAssoc --> HITO : "Validate relation"
CDNMgr --> CDN : "Store thumbnails"
S3Mgr --> S3 : "Store photo"
UMA15Int --> UMA15 : "Update profile"
UMA16Int --> UMA16 : "Apply visibility"
AuditMgr --> KIZUSHI : "Log audit"
SealMgr --> KIZUSHI : "Seal with PQC"
NotifSvc --> NOTIFY : "Send notifications"

' ===== RELACIONES CONTROL -> ENTITY =====
PersistMgr --> Foto : "Load/Update"
PersistMgr --> FotoVer : "Create/Update"
PersistMgr --> FotoMin : "Create/Update"
PersistMgr --> FotoTag : "Create/Update"
PersistMgr --> Consent : "Create/Update"
PersistMgr --> FotoElim : "Create"

FotoCoord --> Foto : "Load/Update"
FileVal --> Archivo : "Validate"
MetaVal --> Metadata : "Validate"
SizeVal --> Archivo : "Validate"
CheckCalc --> Checksum : "Calculate"
EXIFExt --> Metadata : "Extract"
MetaSan --> Metadata : "Sanitize"
PhotoEnc --> Archivo : "Encrypt"
GPSEnc --> Ubicacion : "Encrypt"
ConsVal --> Consent : "Validate"
ThumbGen --> FotoMin : "Generate"
HashCalc --> Hash : "Calculate"
DupDet --> Hash : "Compare"
PhotoAssoc --> Foto : "Associate"
VisApp --> Visibilidad : "Apply"
AuditMgr --> AuditEntry : "Log"
SealMgr --> Firma : "Seal"
VerMgr --> FotoVer : "Create"
DelMgr --> FotoElim : "Create"

' ===== RELACIONES ENTITY -> ENTITY =====
Foto --> FotoVer : "has 0..*"
Foto --> FotoMin : "has 0..*"
Foto --> FotoTag : "has 0..*"
Foto --> Consent : "has 0..1"
Foto --> FotoElim : "has 0..1"

Foto --> Archivo : "has"
Foto --> Metadata : "has"
Foto --> Ubicacion : "has 0..1"
Foto --> Hash : "has"
Foto --> Checksum : "has"
Foto --> Visibilidad : "has"

FotoVer --> Archivo : "has"
FotoVer --> Checksum : "has"
FotoVer --> Metadata : "has 0..1"

FotoMin --> MiniConfig : "has"

FotoTag --> Etiqueta : "has"

Consent --> AuditEntry : "has"

FotoElim --> AuditEntry : "has"

AuditEntry --> Firma : "signed with"

' ===== RELACIONES CONTROL -> ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
PhotoAssoc --> HITO : "Validate relation"
DupDet --> HashP : "Detect duplicates"
CDNMgr --> CDN : "Store thumbnails"
S3Mgr --> S3 : "Store photo"
NotifSvc --> NOTIFY : "Send notifications"
AuditMgr --> KIZUSHI : "Log audit"
SealMgr --> KIZUSHI : "Seal with PQC"
UMA15Int --> UMA15 : "Update profile"
UMA16Int --> UMA16 : "Apply visibility"

note right of FotoCoord
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de gestion de fotos
  con cifrado y audit trail
end note

note right of FileParser
  **Parser Multi-formato:**
  - JPEG
  - PNG
  - HEIC
  - WebP
  - TIFF
end note

note right of MetadataExtractor
  **Extractor de Metadata:**
  - Camara (marca, modelo)
  - Fecha de toma
  - GPS (latitud, longitud)
  - Autor
end note

note right of ThumbnailGenerator
  **Generador de Miniaturas:**
  - Small (150px)
  - Medium (500px)
  - Large (1000px)
  - Almacenamiento en CDN
end note

note right of HashCalculator
  **Calculador de Hash:**
  - pHash o dHash
  - Deteccion de duplicadas
  - Threshold configurable
end note

note right of PhotoEncryptor
  **Cifrado de Fotos:**
  - AES-256-GCM
  - Cifrado en reposo
  - Integridad verificada
end note

note right of GPSEncryptor
  **Cifrado de GPS:**
  - AES-256-GCM
  - Solo con consentimiento
  - GDPR Art. 25 compliant
end note

note right of CDNManager
  **Gestor de CDN:**
  - Almacenamiento de miniaturas
  - Invalidacion rapida
  - Fallback a S3 directo
end note

note right of S3Manager
  **Gestor de S3:**
  - Almacenamiento de fotos cifradas
  - WORM storage
  - Retention 20+ años
end note

note right of VersioningManager
  **Gestor de Versionado:**
  - Snapshot de version anterior
  - Preservacion de historial
  - Restauracion posible
end note

note right of DeletionManager
  **Gestor de Eliminacion:**
  - Soft delete
  - Cuarentena 30 dias
  - Restauracion posible
end note

note right of FallbackManager
  **Gestor de Fallbacks:**
  - S3 directo si CDN falla
  - Queue local si S3 falla
  - Validacion manual si hash falla
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 3 | Coordinador, Veterinario, Propietario |
| **Actores Secundarios Internos** | 8 | KIZUSHI, SHUGO, HITO, NOTIFY, UMA-15, UMA-16, S3, CDN |
| **Actores Secundarios Externos** | 3 | Cámara/Móvil, EXIF Parser, Hash Perceptual Service |
| **Boundaries** | 14 | WebForm, API, FileParser, MetadataExtractor, ThumbnailGenerator, HashCalculator, CDN, S3, UMA-15, UMA-16, SHUGO, KIZUSHI, HITO, NOTIFY |
| **Controls** | 28 | FotoCoordinator, FileValidator, MetadataValidator, SizeValidator, ChecksumCalculator, EXIFExtractor, MetadataSanitizer, PhotoEncryptor, GPSEncryptor, ConsentValidator, ThumbnailGenerator, HashCalculator, DuplicateDetector, PhotoAssociator, VisibilityApplier, PersistenceManager, AuditTrailManager, EventPublisher, SealingManager, CDNManager, S3Manager, NotificationService, UMA15Integration, UMA16Integration, VersioningManager, DeletionManager, FallbackManager, StatisticsCalculator |
| **Entities** | 9 | Foto, FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada, ArchivoFoto, MetadataEXIF, UbicacionGPS |
| **Value Objects** | 14 | FormatoFoto, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry, FirmaHibrida, DatosCifrados, EstadoFoto, EstadoVersion, EstadoMiniatura, EstadoConsentimiento |
| **TOTAL** | **70** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory/Ethics |
|----|----------|------|-----------------|-----------|-----|-------------------|
| **B-001** | WebForm Galeria | UI Web | Coord/Vet/Prop | HTTPS + WebSocket | < 200ms render | GDPR Art. 25 |
| **B-002** | API Endpoint /v1/fotos/* | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-003** | File Parser (Multi-formato) | Parser | Sistema | Internal | < 500ms/MB | — |
| **B-004** | Metadata Extractor | Extractor | Sistema | Internal | < 100ms | EXIF 3.0 |
| **B-005** | Thumbnail Generator | Generator | Sistema | Internal | < 500ms | — |
| **B-006** | Hash Calculator | Calculator | Sistema | Internal | < 300ms | — |
| **B-007** | CDN Interface | REST | Sistema | HTTPS | < 500ms | — |
| **B-008** | S3 Interface | REST | Sistema | HTTPS | < 2000ms | — |
| **B-009** | UMA-15 Interface | Event-driven | Sistema | Kafka + REST | < 500ms | — |
| **B-010** | UMA-16 Interface | Event-driven | Sistema | Kafka + REST | < 500ms | — |
| **B-011** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | — |
| **B-012** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | RFC 3126, RFC 3161 |
| **B-013** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | — |
| **B-014** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | — |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Galeria**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para gestión de fotos |
| **Actor Principal** | Coordinador, Veterinario, Propietario |
| **Flujo** | Galería de fotos + subida + gestión de visibilidad + etiquetado + ordenamiento |
| **Características** | Drag & drop, preview, progreso de subida, comparación de duplicadas, mapa de fotos geolocalizadas |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para subida) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 |
| **RNFs Relacionados** | RNF-037 a RNF-049 |
| **Ética** | GDPR Art. 25 (protección de fotos y GPS) |

**Interacciones:**

```
Coord/Vet/Prop → WebForm: Sube foto
WebForm → FotoCoordinator: Submit foto
FotoCoordinator → WebForm: Retorna resultado (200/201/400/409)
WebForm → Coord/Vet/Prop: Muestra confirmación o error
```

---

#### **B-003: File Parser (Multi-formato)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Parser multi-formato |
| **Responsabilidad** | Parsear fotos en múltiples formatos (JPEG, PNG, HEIC, WebP, TIFF) |
| **Actor Principal** | Sistema (FotoCoordinator → FileValidator) |
| **Flujo** | Detectar formato → Seleccionar parser → Validar integridad → Extraer datos |
| **Características** | Soporte multi-formato, validación de integridad, detección automática de formato |
| **Protocolo** | Internal |
| **SLA** | < 500ms por MB |
| **Fallback** | Error si formato no soportado |
| **RFs Relacionados** | RF-001 a RF-005, RF-009 |
| **RNFs Relacionados** | RNF-001 |
| **Regulatory** | — |

**Interacciones:**

```
FileValidator → FileParser: parse(archivo)
FileParser → Camera: Lee foto
Camera → FileParser: Retorna datos crudos
FileParser → FileValidator: Retorna datos parseados
```

---

#### **B-004: Metadata Extractor**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Extractor de metadata |
| **Responsabilidad** | Extraer metadata EXIF de fotos (cámara, fecha, GPS, autor) |
| **Actor Principal** | Sistema (FotoCoordinator → EXIFExtractor) |
| **Flujo** | Detectar metadata → Extraer campos → Validar integridad → Retornar metadata |
| **Características** | Soporte EXIF 3.0, extracción de campos sensibles, sanitización automática |
| **Protocolo** | Internal |
| **SLA** | < 100ms |
| **Fallback** | Metadata vacía si no disponible |
| **RFs Relacionados** | RF-010 a RF-014 |
| **RNFs Relacionados** | RNF-032 |
| **Regulatory** | EXIF 3.0 |

---

#### **B-007: CDN Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Almacenamiento y distribución de miniaturas |
| **Actor Principal** | Sistema (CDNManager → CDN) |
| **Flujo** | Subir miniaturas → Invalidar cache → Verificar disponibilidad |
| **Características** | Distribución global, invalidación rápida (< 100ms), fallback a S3 directo |
| **Protocolo** | HTTPS |
| **SLA** | < 500ms |
| **Fallback** | S3 directo si CDN falla |
| **RFs Relacionados** | RF-019, RF-033 |
| **RNFs Relacionados** | RNF-015, RNF-019 |
| **Regulatory** | — |

---

#### **B-008: S3 Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Almacenamiento inmutable de fotos cifradas |
| **Actor Principal** | Sistema (S3Manager → S3) |
| **Flujo** | Subir foto cifrada → Verificar integridad → Aplicar retention |
| **Características** | WORM storage, retention 20+ años, cifrado AES-256-GCM |
| **Protocolo** | HTTPS |
| **SLA** | < 2000ms |
| **Fallback** | Queue local si S3 falla |
| **RFs Relacionados** | RF-017, RF-042 |
| **RNFs Relacionados** | RNF-014, RNF-018 |
| **Regulatory** | GDPR Art. 25 |

---

### 6.3. Boundaries Específicos de UC08

| Boundary | Especificidad UC08 | Descripción |
|----------|-------------------|-------------|
| **File Parser** | Única | Parser multi-formato para fotos |
| **Metadata Extractor** | Única | Extractor de metadata EXIF |
| **Thumbnail Generator** | Única | Generador de miniaturas |
| **Hash Calculator** | Única | Calculador de hash perceptual |
| **CDN Interface** | Única | Interfaz para distribución de miniaturas |
| **S3 Interface** | Única | Interfaz para almacenamiento de fotos cifradas |

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory/Ethics |
|----|---------|-----------------|-----|------------------|-------------------|
| **C-001** | FotoCoordinator | Coordina todas las operaciones de gestión de fotos | < 3500ms total | RF-001 a RF-077 | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-030 | — |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-031 | — |
| **C-004** | FileValidator | Valida formato, tamaño e integridad de foto | < 100ms | RF-006, RF-007, RF-008 | — |
| **C-005** | MetadataValidator | Valida metadata EXIF | < 100ms | RF-010 a RF-014 | EXIF 3.0 |
| **C-006** | SizeValidator | Valida tamaño de foto | < 50ms | RF-007 | — |
| **C-007** | ChecksumCalculator | Calcula checksum SHA-256 | < 200ms/10MB | RF-008 | — |
| **C-008** | EXIFExtractor | Extrae metadata EXIF | < 100ms | RF-010 a RF-014 | EXIF 3.0 |
| **C-009** | MetadataSanitizer | Sanitiza metadata sensible | < 50ms | RF-015 | GDPR Art. 25 |
| **C-010** | PhotoEncryptor | Cifra fotos con AES-256-GCM | < 100ms/10MB | RF-016 | GDPR Art. 25 |
| **C-011** | GPSEncryptor | Cifra GPS con AES-256-GCM | < 100ms | RF-036 | GDPR Art. 25 |
| **C-012** | ConsentValidator | Valida consentimiento de geolocalización | < 50ms | RF-035 | GDPR Art. 25 |
| **C-013** | ThumbnailGenerator | Genera miniaturas (small, medium, large) | < 500ms | RF-018 | — |
| **C-014** | HashCalculator | Calcula hash perceptual | < 300ms | RF-020 | — |
| **C-015** | DuplicateDetector | Detecta fotos similares por hash perceptual | < 500ms | RF-021 | — |
| **C-016** | PhotoAssociator | Asocia foto con equino | < 50ms | RF-022 | — |
| **C-017** | VisibilityApplier | Aplica visibilidad por defecto | < 50ms | RF-029 a RF-034 | GDPR Art. 25 |
| **C-018** | PersistenceManager | Persiste datos en PostgreSQL con ACID | < 80ms | RF-040 | — |
| **C-019** | AuditTrailManager | Gestiona audit trail inmutable | < 200ms | RF-051 a RF-056 | ISO 27001 A.12 |
| **C-020** | EventPublisher | Publica eventos de dominio en Kafka | < 20ms | RF-057 a RF-067 | — |
| **C-021** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-054 | RFC 3126, RFC 3161 |
| **C-022** | CDNManager | Gestiona almacenamiento y invalidación de CDN | < 500ms | RF-019, RF-033 | — |
| **C-023** | S3Manager | Gestiona almacenamiento en S3 WORM | < 2000ms | RF-017, RF-042 | GDPR Art. 25 |
| **C-024** | NotificationService | Gestiona notificaciones a stakeholders | < 500ms | RF-028, RF-046 a RF-050 | — |
| **C-025** | UMA15Integration | Integra con UMA-15 para perfil integral | < 500ms | RF-046, RF-047 | — |
| **C-026** | UMA16Integration | Integra con UMA-16 para control de visibilidad | < 500ms | RF-049, RF-050 | — |
| **C-027** | VersioningManager | Gestiona versionado de fotos | < 2000ms | RF-043, RF-044 | — |
| **C-028** | DeletionManager | Gestiona eliminación segura con cuarentena | < 1000ms | RF-040, RF-041, RF-042 | — |
| **C-029** | FallbackManager | Gestiona fallbacks graceful | < 100ms | RF-017, RF-019 | — |
| **C-030** | StatisticsCalculator | Calcula estadísticas de gestión de fotos | < 500ms | RF-056 a RF-060 | — |

### 7.2. Descripción Detallada de Controls

#### **C-001: FotoCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones de gestión de fotos |
| **Dependencias** | C-002 a C-030, B-001 a B-014 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-018 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-077 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-068 (todos) |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346 |

**Métodos públicos:**

```typescript
class FotoCoordinator {
  async subirFoto(archivo: ArchivoFoto, equinoId: UUID, actor: ActorContext): Promise<Result<FotoResponse, Error>>;
  async consultarFoto(fotoId: UUID, actor: ActorContext): Promise<Result<FotoResponse, Error>>;
  async listarFotos(equinoId: UUID, filtros: FotoFiltros, actor: ActorContext): Promise<Result<FotoListResponse, Error>>;
  async cambiarVisibilidad(fotoId: UUID, visibilidad: VisibilidadFoto, actor: ActorContext): Promise<Result<void, Error>>;
  async eliminarFoto(fotoId: UUID, actor: ActorContext): Promise<Result<void, Error>>;
  async versionarFoto(fotoId: UUID, nuevaFoto: ArchivoFoto, actor: ActorContext): Promise<Result<void, Error>>;
  async agregarTag(fotoId: UUID, etiqueta: Etiqueta, actor: ActorContext): Promise<Result<void, Error>>;
  async ordenarFotos(equinoId: UUID, orden: string[], actor: ActorContext): Promise<Result<void, Error>>;
  async consultarAuditTrail(fotoId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>;
  async subirFotosMasivo(archivos: ArchivoFoto[], equinoId: UUID, actor: ActorContext): Promise<Result<FotoListResponse, Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateFile(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>>;
  private async extractMetadata(archivo: ArchivoFoto): Promise<Result<MetadataEXIF, Error>>;
  private async sanitizeMetadata(metadata: MetadataEXIF): Promise<Result<MetadataEXIF, Error>>;
  private async encryptPhoto(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>>;
  private async encryptGPS(ubicacion: UbicacionGPS): Promise<Result<UbicacionGPS, Error>>;
  private async validateConsent(actor: ActorContext, fotoId: UUID): Promise<Result<boolean, Error>>;
  private async generateThumbnails(archivo: ArchivoFoto): Promise<Result<FotoMiniatura[], Error>>;
  private async calculateHash(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>>;
  private async detectDuplicates(hash: HashPerceptual): Promise<Result<Foto[], Error>>;
  private async associatePhoto(foto: Foto, equinoId: UUID): Promise<Result<void, Error>>;
  private async applyVisibility(foto: Foto, visibilidad: VisibilidadFoto): Promise<Result<void, Error>>;
  private async persistData(foto: Foto): Promise<Result<void, Error>>;
  private async logAuditEntry(actorDID: DID, action: string, resource: string): Promise<Result<void, Error>>;
  private async publishEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async notifyStakeholders(foto: Foto): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateFile() → FileValidator
4. extractMetadata() → EXIFExtractor
5. sanitizeMetadata() → MetadataSanitizer
6. encryptPhoto() → PhotoEncryptor
7. encryptGPS() → GPSEncryptor (si consentimiento)
8. validateConsent() → ConsentValidator (si GPS presente)
9. generateThumbnails() → ThumbnailGenerator
10. calculateHash() → HashCalculator
11. detectDuplicates() → DuplicateDetector
12. associatePhoto() → PhotoAssociator
13. applyVisibility() → VisibilityApplier
14. persistData() → PersistenceManager (ACID transaction)
15. logAuditEntry() → AuditTrailManager
16. publishEvents() → EventPublisher (Kafka)
17. sealEvents() → SealingManager (KIZUSHI)
18. notifyStakeholders() → NotificationService + NOTIFY + UMA-15 + UMA-16
```

---

#### **C-010: PhotoEncryptor**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Encryptor Control |
| **Responsabilidad** | Cifrar fotos con AES-256-GCM antes de almacenamiento |
| **Dependencias** | KMS, S3Manager |
| **Patrón** | Encryptor + Circuit Breaker |
| **RFs Relacionados** | RF-016 |
| **RNFs Relacionados** | RNF-029 |
| **Regulatory** | GDPR Art. 25 |

**Métodos públicos:**

```typescript
class PhotoEncryptor {
  async encryptPhoto(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>>;
  async decryptPhoto(archivo: ArchivoFoto): Promise<Result<ArchivoFoto, Error>>;
  async validateEncryption(archivo: ArchivoFoto): Promise<Result<boolean, Error>>;
  
  private async getEncryptionKey(): Promise<Result<string, Error>>;
  private async encryptWithAES256GCM(data: Buffer, key: string): Promise<Result<Buffer, Error>>;
  private async decryptWithAES256GCM(data: Buffer, key: string): Promise<Result<Buffer, Error>>;
}
```

---

#### **C-014: HashCalculator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Calculator Control |
| **Responsabilidad** | Calcular hash perceptual (pHash/dHash) para detección de duplicadas |
| **Dependencias** | Hash Perceptual Service |
| **Patrón** | Calculator + Circuit Breaker |
| **RFs Relacionados** | RF-020 |
| **RNFs Relacionados** | RNF-008 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class HashCalculator {
  async calculateHash(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>>;
  async compareHashes(hash1: HashPerceptual, hash2: HashPerceptual): Promise<Result<number, Error>>;
  async isSimilar(hash1: HashPerceptual, hash2: HashPerceptual, threshold: number): Promise<Result<boolean, Error>>;
  
  private async calculatePHash(archivo: ArchivoFoto): Promise<Result<string, Error>>;
  private async calculateDHash(archivo: ArchivoFoto): Promise<Result<string, Error>>;
}
```

---

#### **C-022: CDNManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar almacenamiento y invalidación de CDN |
| **Dependencias** | CDN Interface, FallbackManager |
| **Patrón** | Manager + Circuit Breaker + Fallback |
| **RFs Relacionados** | RF-019, RF-033 |
| **RNFs Relacionados** | RNF-015, RNF-019 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class CDNManager {
  async storeThumbnails(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>>;
  async invalidateCache(fotoId: UUID): Promise<Result<void, Error>>;
  async deleteThumbnails(fotoId: UUID): Promise<Result<void, Error>>;
  async getThumbnailURL(fotoId: UUID, tamano: TamañoMiniaturaEnum): Promise<Result<string, Error>>;
  
  private async callCDNAPI(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>>;
  private async handleFallback(miniaturas: FotoMiniatura[], error: Error): Promise<Result<void, Error>>;
}
```

---

#### **C-027: VersioningManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar versionado de fotos con preservación de historial |
| **Dependencias** | PersistenceManager, AuditTrailManager |
| **Patrón** | Manager + Snapshot |
| **RFs Relacionados** | RF-043, RF-044 |
| **RNFs Relacionados** | RNF-014 |
| **Regulatory** | — |

**Métodos públicos:**

```typescript
class VersioningManager {
  async createVersion(foto: Foto, nuevaFoto: ArchivoFoto): Promise<Result<FotoVersion, Error>>;
  async restoreVersion(fotoId: UUID, versionId: UUID): Promise<Result<void, Error>>;
  async listVersions(fotoId: UUID): Promise<Result<FotoVersion[], Error>>;
  async deleteVersion(versionId: UUID): Promise<Result<void, Error>>;
  
  private async createSnapshot(foto: Foto): Promise<Result<FotoVersion, Error>>;
  private async preserveHistorical(version: FotoVersion): Promise<Result<void, Error>>;
}
```

---

#### **C-028: DeletionManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar eliminación segura con cuarentena de 30 días |
| **Dependencias** | PersistenceManager, AuditTrailManager, CDNManager, S3Manager |
| **Patrón** | Manager + Soft Delete + Cuarentena |
| **RFs Relacionados** | RF-040, RF-041, RF-042 |
| **RNFs Relacionados** | RNF-014 |
| **Regulatory** | GDPR Art. 17 (Right to Erasure) |

**Métodos públicos:**

```typescript
class DeletionManager {
  async deletePhoto(fotoId: UUID): Promise<Result<void, Error>>;
  async restorePhoto(fotoId: UUID): Promise<Result<void, Error>>;
  async deletePermanently(fotoId: UUID): Promise<Result<void, Error>>;
  async listDeletedPhotos(): Promise<Result<FotoEliminada[], Error>>;
  
  private async moveToQuarantine(foto: Foto): Promise<Result<FotoEliminada, Error>>;
  private async deleteThumbnailsFromCDN(fotoId: UUID): Promise<Result<void, Error>>;
  private async movePhotoToQuarantineBucket(fotoId: UUID): Promise<Result<void, Error>>;
  private async schedulePermanentDeletion(fotoId: UUID, days: number): Promise<Result<void, Error>>;
}
```

---

#### **C-029: FallbackManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar fallbacks graceful ante fallos de servicios externos |
| **Dependencias** | S3Manager, CDNManager, HashCalculator |
| **Patrón** | Manager + Circuit Breaker + Retry |
| **RFs Relacionados** | RF-017, RF-019 |
| **RNFs Relacionados** | RNF-017, RNF-018, RNF-019 |

**Métodos públicos:**

```typescript
class FallbackManager {
  async handleCDNFallback(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>>;
  async handleS3Fallback(foto: Foto): Promise<Result<void, Error>>;
  async handleHashFallback(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>>;
  async scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>;
  
  private async storeInS3Direct(miniaturas: FotoMiniatura[]): Promise<Result<void, Error>>;
  private async storeInQueueLocal(foto: Foto): Promise<Result<void, Error>>;
  private async calculateHashLocal(archivo: ArchivoFoto): Promise<Result<HashPerceptual, Error>>;
  private async notifyFallbackActivation(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
  private async logFallbackInAuditTrail(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory/Ethics |
|----|--------|------|----------------|------------------|-------------------|
| **E-001** | Foto | Aggregate Root | ✅ Sí | RF-001 a RF-077 | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **E-002** | FotoVersion | Entity | ❌ No | RF-043, RF-044 | — |
| **E-003** | FotoMiniatura | Entity | ❌ No | RF-018, RF-019 | — |
| **E-004** | FotoTag | Entity | ❌ No | RF-026, RF-027 | — |
| **E-005** | ConsentimientoGeolocalizacion | Entity | ❌ No | RF-035, RF-036, RF-038 | GDPR Art. 25 |
| **E-006** | FotoEliminada | Entity | ❌ No | RF-040, RF-041, RF-042 | GDPR Art. 17 |
| **E-007** | ArchivoFoto | Value Object | ❌ No | RF-001 a RF-008 | GDPR Art. 25 |
| **E-008** | MetadataEXIF | Value Object | ❌ No | RF-010 a RF-015 | EXIF 3.0 |
| **E-009** | UbicacionGPS | Value Object | ❌ No | RF-035, RF-036 | GDPR Art. 25 |

### 8.2. Descripción Detallada de Entities

#### **E-001: Foto (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones de gestión de fotos |
| **Invariantes** | INV-UC08-001 a INV-UC08-018 |
| **Relaciones** | 0..* FotoVersion, 0..* FotoMiniatura, 0..* FotoTag, 0..1 ConsentimientoGeolocalizacion, 0..1 FotoEliminada, 1 ArchivoFoto, 1 MetadataEXIF, 0..1 UbicacionGPS, 1 HashPerceptual, 1 ChecksumFoto, 1 VisibilidadFoto |
| **RFs Relacionados** | RF-001 a RF-077 |
| **RNFs Relacionados** | RNF-001 a RNF-068 |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346 |

**Métodos públicos:**

```typescript
class Foto extends AggregateRoot {
  static load(id: UUID, repo: FotoRepository): Promise<Result<Foto, Error>>;
  subirFoto(archivo: ArchivoFoto): Result<void, Error>;
  cambiarVisibilidad(visibilidad: VisibilidadFoto): Result<void, Error>;
  versionar(nuevaFoto: ArchivoFoto): Result<void, Error>;
  eliminar(): Result<void, Error>;
  agregarTag(etiqueta: Etiqueta): Result<void, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-002: FotoVersion**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una versión histórica de una foto |
| **Invariantes** | INV-VERSION-001 a INV-VERSION-004 |
| **Relaciones** | Pertenece a 1 Foto; tiene 1 ArchivoFoto, 1 ChecksumFoto, 0..1 MetadataEXIF |
| **RFs Relacionados** | RF-043, RF-044 |
| **RNFs Relacionados** | RNF-014 |

**Métodos públicos:**

```typescript
class FotoVersion extends Entity {
  static crear(fotoId: UUID, numero: number, archivo: ArchivoFoto): Result<FotoVersion, Error>;
  restaurar(): Result<void, Error>;
}
```

---

#### **E-003: FotoMiniatura**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una miniatura generada de una foto |
| **Invariantes** | INV-MINIATURA-001 a INV-MINIATURA-004 |
| **Relaciones** | Pertenece a 1 Foto; tiene 1 TamañoMiniaturaEnum, 1 DimensionesFoto |
| **RFs Relacionados** | RF-018, RF-019 |
| **RNFs Relacionados** | RNF-006, RNF-015 |

**Métodos públicos:**

```typescript
class FotoMiniatura extends Entity {
  static crear(fotoId: UUID, tamano: TamañoMiniaturaEnum, ancho: number, alto: number): Result<FotoMiniatura, Error>;
  invalidarCache(): Result<void, Error>;
  eliminarDeCDN(): Result<void, Error>;
}
```

---

#### **E-005: ConsentimientoGeolocalizacion**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity (Append-Only) |
| **Responsabilidad** | Representar el consentimiento explícito del propietario para almacenar GPS |
| **Invariantes** | INV-CONSENT-001 a INV-CONSENT-007 |
| **Relaciones** | Pertenece a 1 Foto; tiene 1 TipoConsentimientoEnum, 1 EstadoConsentimientoEnum |
| **RFs Relacionados** | RF-035, RF-036, RF-038 |
| **RNFs Relacionados** | RNF-068 |
| **Regulatory** | GDPR Art. 25 |

**Métodos públicos:**

```typescript
class ConsentimientoGeolocalizacion extends Entity {
  static crear(actorDID: DID, fotoId: UUID, tipo: TipoConsentimientoEnum): Result<ConsentimientoGeolocalizacion, Error>;
  revocar(): Result<void, Error>;
  esVigente(): boolean;
}
```

**Nota:** Esta entidad es append-only. Los triggers de BD previenen UPDATE y DELETE.

---

#### **E-006: FotoEliminada**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una foto eliminada en cuarentena |
| **Invariantes** | INV-ELIM-001 a INV-ELIM-004 |
| **Relaciones** | Pertenece a 1 Foto; tiene 1 EstadoEliminacionEnum |
| **RFs Relacionados** | RF-040, RF-041, RF-042 |
| **RNFs Relacionados** | RNF-014 |
| **Regulatory** | GDPR Art. 17 |

**Métodos públicos:**

```typescript
class FotoEliminada extends Entity {
  static crear(fotoId: UUID): Result<FotoEliminada, Error>;
  restaurar(): Result<void, Error>;
  eliminarDefinitivamente(): Result<void, Error>;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory/Ethics |
|----|-------|------|------------|------------|-------------------|
| **A-001** | Coordinador | Primario (Humano) | Alta (diaria) | 🔴 Crítica | — |
| **A-002** | Veterinario | Primario (Humano) | Alta (diaria) | 🔴 Crítica | — |
| **A-003** | Propietario | Primario (Humano) | Media (semanal) | 🟠 Alta | — |
| **A-004** | KIZUSHI | Secundario (Sistema) | Alta (por foto) | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-005** | SHUGO IAM | Secundario (Sistema) | Alta (por request) | 🔴 Crítica | — |
| **A-006** | S3 WORM | Secundario (Sistema) | Alta (por foto) | 🔴 Crítica | GDPR Art. 25 |
| **A-007** | CDN | Secundario (Sistema) | Alta (por visualización) | 🟠 Alta | — |
| **A-008** | UMA-15 | Secundario (Sistema) | Media (por foto) | 🟠 Alta | — |
| **A-009** | UMA-16 | Secundario (Sistema) | Media (por cambio visibilidad) | 🟠 Alta | — |
| **A-010** | HITO | Secundario (Sistema) | Media (por validación) | 🟠 Alta | — |
| **A-011** | Cámara/Móvil | Secundario (Sistema) | Alta (por foto) | 🟠 Alta | — |
| **A-012** | EXIF Parser | Secundario (Sistema) | Alta (por foto) | 🟠 Alta | EXIF 3.0 |
| **A-013** | Hash Perceptual Service | Secundario (Sistema) | Alta (por foto) | 🟠 Alta | — |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC08 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Coord → WebFormGaleria |
| **R2** | Boundary → Control | ✅ Cumplida | WebFormGaleria → FotoCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | FotoCoordinator → Foto |
| **R4** | Control → Control | ✅ Cumplida | FotoCoordinator → FileValidator |
| **R5** | Entity → Entity | ✅ Cumplida | Foto → FotoVersion |
| **R6** | Actor → Control (prohibido) | ✅ No violada | — |
| **R7** | Actor → Entity (prohibido) | ✅ No violada | — |
| **R8** | Boundary → Boundary (prohibido) | ✅ No violada | — |
| **R9** | Boundary → Entity (prohibido) | ✅ No violada | — |
| **R10** | Entity → Control (prohibido) | ✅ No violada | — |
| **R11** | Entity → Boundary (prohibido) | ✅ No violada | — |

### 10.2. Matriz de Conexiones

| From \ To | Actor | Boundary | Control | Entity | VO |
|-----------|:-----:|:--------:|:-------:|:------:|:--:|
| **Actor** | — | ✅ | ❌ | ❌ | ❌ |
| **Boundary** | ✅ | ❌ | ✅ | ❌ | ❌ |
| **Control** | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Entity** | ❌ | ❌ | ❌ | ✅ | ✅ |
| **VO** | ❌ | ❌ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Conexión permitida, ❌ = Conexión prohibida, — = No aplica

### 10.3. Diagrama de Validación de Reglas

```plantuml
@startuml BCE_Rules_Validation
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Validacion de Reglas BCE - UC08 (疾風)

rectangle "Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(Coord → WebForm)" as R1
    rectangle "R2: Boundary → Control\n(WebForm → FotoCoordinator)" as R2
    rectangle "R3: Control → Entity\n(FotoCoordinator → Foto)" as R3
    rectangle "R4: Control → Control\n(FotoCoordinator → FileValidator)" as R4
    rectangle "R5: Entity → Entity\n(Foto → FotoVersion)" as R5
}

rectangle "Reglas No Violadas" as NO_VIOLATION {
    rectangle "R6: Actor → Control (prohibido)" as R6
    rectangle "R7: Actor → Entity (prohibido)" as R7
    rectangle "R8: Boundary → Boundary (prohibido)" as R8
    rectangle "R9: Boundary → Entity (prohibido)" as R9
    rectangle "R10: Entity → Control (prohibido)" as R10
    rectangle "R11: Entity → Boundary (prohibido)" as R11
}

note right of OK
  **5 reglas cumplidas:**
  Todas las conexiones
  permitidas estan presentes
end note

note right of NO_VIOLATION
  **6 reglas no violadas:**
  Ninguna conexion prohibida
  existe en el diagrama
end note

@enduml
```

---

## 11. Matriz de Componentes vs. Requisitos

### 11.1. Cobertura de Requisitos Funcionales

| Componente | RFs Cubiertos | % Cobertura |
|------------|---------------|-------------|
| **WebForm (B-001)** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 | 30.8% |
| **API Endpoint (B-002)** | RF-001 a RF-077 | 100% |
| **File Parser (B-003)** | RF-001 a RF-005, RF-009 | 6.6% |
| **Metadata Extractor (B-004)** | RF-010 a RF-014 | 5.5% |
| **Thumbnail Generator (B-005)** | RF-018 | 1.1% |
| **Hash Calculator (B-006)** | RF-020, RF-021 | 2.2% |
| **CDN Interface (B-007)** | RF-019, RF-033 | 2.2% |
| **S3 Interface (B-008)** | RF-017, RF-042 | 2.2% |
| **UMA-15 Interface (B-009)** | RF-046, RF-047 | 2.2% |
| **UMA-16 Interface (B-010)** | RF-049, RF-050 | 2.2% |
| **FotoCoordinator (C-001)** | RF-001 a RF-077 | 100% |
| **AuthenticationValidator (C-002)** | RF-030 | 1.1% |
| **AuthorizationValidator (C-003)** | RF-031 | 1.1% |
| **FileValidator (C-004)** | RF-006, RF-007, RF-008 | 3.3% |
| **MetadataValidator (C-005)** | RF-010 a RF-014 | 5.5% |
| **SizeValidator (C-006)** | RF-007 | 1.1% |
| **ChecksumCalculator (C-007)** | RF-008 | 1.1% |
| **EXIFExtractor (C-008)** | RF-010 a RF-014 | 5.5% |
| **MetadataSanitizer (C-009)** | RF-015 | 1.1% |
| **PhotoEncryptor (C-010)** | RF-016 | 1.1% |
| **GPSEncryptor (C-011)** | RF-036 | 1.1% |
| **ConsentValidator (C-012)** | RF-035 | 1.1% |
| **ThumbnailGenerator (C-013)** | RF-018 | 1.1% |
| **HashCalculator (C-014)** | RF-020 | 1.1% |
| **DuplicateDetector (C-015)** | RF-021 | 1.1% |
| **PhotoAssociator (C-016)** | RF-022 | 1.1% |
| **VisibilityApplier (C-017)** | RF-029 a RF-034 | 6.6% |
| **PersistenceManager (C-018)** | RF-040 | 1.1% |
| **AuditTrailManager (C-019)** | RF-051 a RF-056 | 6.6% |
| **EventPublisher (C-020)** | RF-057 a RF-067 | 12.1% |
| **SealingManager (C-021)** | RF-054 | 1.1% |
| **CDNManager (C-022)** | RF-019, RF-033 | 2.2% |
| **S3Manager (C-023)** | RF-017, RF-042 | 2.2% |
| **NotificationService (C-024)** | RF-028, RF-046 a RF-050 | 6.6% |
| **UMA15Integration (C-025)** | RF-046, RF-047 | 2.2% |
| **UMA16Integration (C-026)** | RF-049, RF-050 | 2.2% |
| **VersioningManager (C-027)** | RF-043, RF-044 | 2.2% |
| **DeletionManager (C-028)** | RF-040, RF-041, RF-042 | 3.3% |
| **FallbackManager (C-029)** | RF-017, RF-019 | 2.2% |
| **StatisticsCalculator (C-030)** | RF-056 a RF-060 | 5.5% |
| **Foto (E-001)** | RF-001 a RF-077 | 100% |
| **FotoVersion (E-002)** | RF-043, RF-044 | 2.2% |
| **FotoMiniatura (E-003)** | RF-018, RF-019 | 2.2% |
| **FotoTag (E-004)** | RF-026, RF-027 | 2.2% |
| **ConsentimientoGeolocalizacion (E-005)** | RF-035, RF-036, RF-038 | 3.3% |
| **FotoEliminada (E-006)** | RF-040, RF-041, RF-042 | 3.3% |
| **ArchivoFoto (E-007)** | RF-001 a RF-008 | 8.8% |
| **MetadataEXIF (E-008)** | RF-010 a RF-015 | 6.6% |
| **UbicacionGPS (E-009)** | RF-035, RF-036 | 2.2% |

### 11.2. Cobertura de Requisitos No Funcionales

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

### 11.3. Cobertura de Requisitos de Ética en IA

| Categoría RE | REs Cubiertos | % Cobertura |
|--------------|---------------|-------------|
| **Privacy (Photos)** | RE-004 | 5% |
| **Privacy (GPS)** | RE-004 | 5% |
| **Consent** | RE-016 | 5% |
| **Transparency** | RE-001 | 5% |
| **Accountability** | RE-003 | 5% |
| **Data Minimization** | RE-004 | 5% |
| **Purpose Limitation** | RE-004 | 5% |
| **TOTAL** | **7 REs aplicables** | **100%** |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory/Ethics |
|--------------------------------|----------------|------|-------------------|
| **Subir foto** | WebForm, API, FileValidator, FileParser | Boundary + Control | — |
| **Validar autenticación** | AuthenticationValidator | Control | — |
| **Validar permisos** | AuthorizationValidator | Control | — |
| **Validar formato** | FileValidator | Control | — |
| **Validar tamaño** | SizeValidator | Control | — |
| **Calcular checksum** | ChecksumCalculator | Control | — |
| **Extraer metadata EXIF** | EXIFExtractor, MetadataExtractor | Control + Boundary | EXIF 3.0 |
| **Sanitizar metadata** | MetadataSanitizer | Control | GDPR Art. 25 |
| **Cifrar foto** | PhotoEncryptor | Control | GDPR Art. 25 |
| **Cifrar GPS** | GPSEncryptor | Control | GDPR Art. 25 |
| **Validar consentimiento** | ConsentValidator | Control | GDPR Art. 25 |
| **Generar miniaturas** | ThumbnailGenerator | Control | — |
| **Calcular hash perceptual** | HashCalculator | Control | — |
| **Detectar duplicadas** | DuplicateDetector | Control | — |
| **Asociar con equino** | PhotoAssociator | Control | — |
| **Aplicar visibilidad** | VisibilityApplier | Control | GDPR Art. 25 |
| **Persistir en BD** | PersistenceManager | Control | — |
| **Crear audit entry** | AuditTrailManager | Control | ISO 27001 A.12 |
| **Sellar con PQC + LTV** | SealingManager | Control | RFC 3126, RFC 3161 |
| **Emitir eventos** | EventPublisher | Control | — |
| **Notificar a stakeholders** | NotificationService | Control | — |
| **Notificar a UMA-15** | UMA15Integration | Control | — |
| **Notificar a UMA-16** | UMA16Integration | Control | — |
| **Almacenar en S3** | S3Manager | Control | GDPR Art. 25 |
| **Almacenar en CDN** | CDNManager | Control | — |
| **Versionar foto** | VersioningManager | Control | — |
| **Eliminar foto** | DeletionManager | Control | GDPR Art. 17 |
| **Manejar fallbacks** | FallbackManager | Control | — |
| **Calcular estadísticas** | StatisticsCalculator | Control | — |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 14 | 20.0% |
| **Control** | 50 | 71.4% |
| **Entity** | 6 | 8.6% |
| **TOTAL** | **70** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 12 | 17.1% |
| **Registro** | 8 | 11.4% |
| **Transformación** | 6 | 8.6% |
| **Cifrado** | 5 | 7.1% |
| **Detección** | 4 | 5.7% |
| **Asociación** | 3 | 4.3% |
| **Persistencia** | 4 | 5.7% |
| **Eventos** | 3 | 4.3% |
| **Notificación** | 5 | 7.1% |
| **Fallback** | 3 | 4.3% |
| **Seguridad/Privacidad** | 6 | 8.6% |
| **Otras** | 11 | 15.7% |
| **TOTAL** | **70** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | WebForm, API |
| **ValidandoAuth** | AuthenticationValidator, SHUGO Interface |
| **ValidandoPerms** | AuthorizationValidator, SHUGO Interface |
| **ValidandoRelacion** | PhotoAssociator, HITO Interface |
| **ValidandoFormato** | FileValidator |
| **ValidandoTamano** | SizeValidator |
| **CalculandoChecksum** | ChecksumCalculator |
| **VerificandoExistente** | PersistenceManager |
| **ExtrayendoEXIF** | EXIFExtractor, MetadataExtractor |
| **ValidandoGPS** | ConsentValidator |
| **SolicitandoConsentimiento** | ConsentValidator |
| **CifrandoGPS** | GPSEncryptor |
| **SanitizandoMetadata** | MetadataSanitizer |
| **CifrandoFoto** | PhotoEncryptor |
| **AlmacenandoS3** | S3Manager, S3 Interface |
| **GenerandoMiniaturas** | ThumbnailGenerator |
| **AlmacenandoCDN** | CDNManager, CDN Interface |
| **CalculandoHash** | HashCalculator |
| **DetectandoDuplicadas** | DuplicateDetector, HashCalculator |
| **NotificandoDuplicadas** | NotificationService |
| **AsociandoEquino** | PhotoAssociator, HITO Interface |
| **AplicandoVisibilidad** | VisibilityApplier |
| **PersistiendoBD** | PersistenceManager |
| **CreandoAudit** | AuditTrailManager |
| **SellandoPQC** | SealingManager, KIZUSHI Interface |
| **EmitiendoEventos** | EventPublisher, Kafka |
| **NotificandoActores** | NotificationService, NOTIFY Interface |
| **GenerandoReporte** | StatisticsCalculator |
| **Completed** | API, NOTIFY Interface, KIZUSHI Interface |
| **Failed** | API, KIZUSHI Interface, AuditTrailManager |
| **Cancelada** | API, KIZUSHI Interface |
| **Rollback** | PersistenceManager, AuditTrailManager |
| **Bufferizado** | EventPublisher, KIZUSHI Interface |
| **DLQ** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 25 (proceso) + 4 (foto) + 2 (versión) + 4 (miniatura) + 3 (consentimiento) + 3 (eliminación) = 41 |
| **Estados cubiertos por componentes** | 41 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 5 (ExtrayendoEXIF, CifrandoGPS, AlmacenandoS3, SellandoPQC, NotificandoActores) |
| **Estados éticos** | 3 (ValidandoGPS, SolicitandoConsentimiento, CifrandoFoto) |
| **Estados de fallback** | 3 (AlmacenandoS3 con fallback, AlmacenandoCDN con fallback, DetectandoDuplicadas con fallback) |
| **Estados de integración** | 4 (AsociandoEquino, NotificandoActores, NotificandoUMA15, NotificandoUMA16) |
| **Estados con múltiples componentes** | 25 |
| **Estados con un solo componente** | 3 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Subida Completa de Foto

```
Coord → WebForm: MSG-001: solicitarSubida(archivo, equinoId)\n{< 100ms}
activate WebForm
WebForm → API: MSG-002: POST /v1/fotos\n{body: SubirFotoCommand}\n{< 500ms}
activate API
API → FotoCoord: MSG-003: subirFoto(command, actor)\n{< 3500ms total}
activate FotoCoord

== Autenticación y Autorización ==
FotoCoord → AuthVal: MSG-004: validateToken(token) [SLA: <50ms]
activate AuthVal
AuthVal → AuthVal: MSG-005: introspectToken()
AuthVal --> FotoCoord: MSG-006: return Result<Claims>
deactivate AuthVal

FotoCoord → AuthzVal: MSG-007: checkPermission(claims, "uma:foto:create") [SLA: <50ms]
activate AuthzVal
AuthzVal → AuthzVal: MSG-008: evaluatePolicies()
AuthzVal --> FotoCoord: MSG-009: return Result<boolean>
deactivate AuthzVal

alt [Token o Permisos inválidos]
    FotoCoord --> API: MSG-010: return Error(401/403)
    API --> WebForm: MSG-011: return Error
    WebForm --> Coord: MSG-012: showConfirmation("Error de autenticación/autorización")
    break
end

== Validación de Relación ==
FotoCoord → PhotoAssoc: MSG-013: validateRelation(actor, equinoId) [SLA: <100ms]
activate PhotoAssoc
PhotoAssoc → HITO: MSG-014: validateRelation(actor, equinoId)
activate HITO
HITO --> PhotoAssoc: MSG-015: return Result<boolean>
deactivate HITO
PhotoAssoc --> FotoCoord: MSG-016: return Result<boolean>
deactivate PhotoAssoc

== Validación y Parseo de Archivo ==
FotoCoord → FileVal: MSG-017: validateFile(archivo) [SLA: <100ms]
activate FileVal
FileVal → FileVal: MSG-018: validateFormato()
FileVal → FileVal: MSG-019: validateTamano()
FileVal → FileVal: MSG-020: calcularChecksum()
FileVal --> FotoCoord: MSG-021: return Result<ArchivoFoto>
deactivate FileVal

== Extracción y Sanitización de Metadata ==
FotoCoord → EXIFExt: MSG-022: extractMetadata(archivo) [SLA: <100ms]
activate EXIFExt
EXIFExt → MetadataExtractor: MSG-023: extract(archivo)
activate MetadataExtractor
MetadataExtractor → EXIF: MSG-024: parseEXIF(archivo)
activate EXIF
EXIF --> MetadataExtractor: MSG-025: return MetadataEXIF
deactivate EXIF
MetadataExtractor --> EXIFExt: MSG-026: return MetadataEXIF
deactivate MetadataExtractor
EXIFExt --> FotoCoord: MSG-027: return Result<MetadataEXIF>
deactivate EXIFExt

FotoCoord → MetaSan: MSG-028: sanitizeMetadata(metadata) [SLA: <50ms]
activate MetaSan
MetaSan --> FotoCoord: MSG-029: return Result<MetadataEXIF>
deactivate MetaSan

== Validación de GPS y Consentimiento ==
alt [GPS presente en metadata]
    FotoCoord → ConsVal: MSG-030: validateConsent(actor, fotoId) [SLA: <50ms]
    activate ConsVal
    
    alt [Consentimiento otorgado]
        FotoCoord → GPSEnc: MSG-031: encryptGPS(ubicacion) [SLA: <100ms]
        activate GPSEnc
        GPSEnc --> FotoCoord: MSG-032: return Result<UbicacionGPS>
        deactivate GPSEnc
    else [Consentimiento NO otorgado]
        FotoCoord → MetaSan: MSG-033: removeGPS(metadata) [SLA: <50ms]
        activate MetaSan
        MetaSan --> FotoCoord: MSG-034: return Result<MetadataEXIF>
        deactivate MetaSan
    end
    
    deactivate ConsVal
end

== Cifrado de Foto ==
FotoCoord → PhotoEnc: MSG-035: encryptPhoto(archivo) [SLA: <100ms/10MB]
activate PhotoEnc
PhotoEnc --> FotoCoord: MSG-036: return Result<ArchivoFoto>
deactivate PhotoEnc

== Almacenamiento en S3 y Generación de Miniaturas (Paralelo) ==
par Almacenamiento en S3
    FotoCoord → S3Mgr: MSG-037: storePhoto(archivo) [SLA: <2000ms]
    activate S3Mgr
    S3Mgr → S3: MSG-038: upload(archivo)
    activate S3
    
    alt [S3 disponible]
        S3 --> S3Mgr: MSG-039: return confirmation
        deactivate S3
    else [S3 no disponible]
        S3 --> S3Mgr: MSG-040: return Error
        deactivate S3
        S3Mgr → FallbackMgr: MSG-041: handleS3Fallback(archivo)
        activate FallbackMgr
        FallbackMgr --> S3Mgr: MSG-042: return Result<void>
        deactivate FallbackMgr
    end
    
    S3Mgr --> FotoCoord: MSG-043: return Result<void>
    deactivate S3Mgr
else Generación de Miniaturas
    FotoCoord → ThumbGen: MSG-044: generateThumbnails(archivo) [SLA: <500ms]
    activate ThumbGen
    ThumbGen → ThumbnailGenerator: MSG-045: generate(archivo)
    activate ThumbnailGenerator
    ThumbnailGenerator --> ThumbGen: MSG-046: return FotoMiniatura[]
    deactivate ThumbnailGenerator
    ThumbGen --> FotoCoord: MSG-047: return Result<FotoMiniatura[]>
    deactivate ThumbGen
    
    FotoCoord → CDNMgr: MSG-048: storeThumbnails(miniaturas) [SLA: <500ms]
    activate CDNMgr
    CDNMgr → CDN: MSG-049: upload(miniaturas)
    activate CDN
    
    alt [CDN disponible]
        CDN --> CDNMgr: MSG-050: return confirmation
        deactivate CDN
    else [CDN no disponible]
        CDN --> CDNMgr: MSG-051: return Error
        deactivate CDN
        CDNMgr → FallbackMgr: MSG-052: handleCDNFallback(miniaturas)
        activate FallbackMgr
        FallbackMgr --> CDNMgr: MSG-053: return Result<void>
        deactivate FallbackMgr
    end
    
    CDNMgr --> FotoCoord: MSG-054: return Result<void>
    deactivate CDNMgr
end

== Cálculo de Hash Perceptual y Detección de Duplicadas ==
FotoCoord → HashCalc: MSG-055: calculateHash(archivo) [SLA: <300ms]
activate HashCalc
HashCalc → HashCalculator: MSG-056: calculate(archivo)
activate HashCalculator
HashCalculator → HashP: MSG-057: calculateHash(archivo)
activate HashP
HashP --> HashCalculator: MSG-058: return HashPerceptual
deactivate HashP
HashCalculator --> HashCalc: MSG-059: return HashPerceptual
deactivate HashCalculator
HashCalc --> FotoCoord: MSG-060: return Result<HashPerceptual>
deactivate HashCalc

FotoCoord → DupDet: MSG-061: detectDuplicates(hash) [SLA: <500ms]
activate DupDet
DupDet → HashCalculator: MSG-062: compareHashes(hash)
activate HashCalculator
HashCalculator --> DupDet: MSG-063: return Foto[]
deactivate HashCalculator

alt [Duplicadas detectadas]
    DupDet --> FotoCoord: MSG-064: return Result<Foto[]>
    deactivate DupDet
    
    FotoCoord → NotifSvc: MSG-065: notifyDuplicates(fotos) [SLA: <500ms]
    activate NotifSvc
    NotifSvc --> FotoCoord: MSG-066: return Result<void>
    deactivate NotifSvc
    
    Coord → WebForm: MSG-067: decidirAccion(fotos)\n{Intervención manual}
    WebForm --> Coord: MSG-068: return decision
else [Sin duplicadas]
    DupDet --> FotoCoord: MSG-069: return Result<Foto[]>
    deactivate DupDet
end

== Asociación con Equino y Aplicación de Visibilidad ==
FotoCoord → PhotoAssoc: MSG-070: associatePhoto(foto, equinoId) [SLA: <50ms]
activate PhotoAssoc
PhotoAssoc --> FotoCoord: MSG-071: return Result<void>
deactivate PhotoAssoc

FotoCoord → VisApp: MSG-072: applyVisibility(foto, visibilidad) [SLA: <50ms]
activate VisApp
VisApp --> FotoCoord: MSG-073: return Result<void>
deactivate VisApp

== Persistencia en BD ==
FotoCoord → PersistMgr: MSG-074: persistData(foto) [SLA: <80ms]
activate PersistMgr

critical Transacción ACID
    PersistMgr → Foto: MSG-075: save()
    activate Foto
    Foto --> PersistMgr: MSG-076: return Foto
    deactivate Foto
    
    PersistMgr → FotoMin: MSG-077: save()
    activate FotoMin
    FotoMin --> PersistMgr: MSG-078: return FotoMiniatura[]
    deactivate FotoMin
    
    PersistMgr → FotoTag: MSG-079: save()
    activate FotoTag
    FotoTag --> PersistMgr: MSG-080: return FotoTag[]
    deactivate FotoTag
    
    PersistMgr --> FotoCoord: MSG-081: return Result<void>
    deactivate PersistMgr
end

== Emisión de Eventos y Sellado ==
FotoCoord → EventPub: MSG-082: publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub → Kafka: MSG-083: publish(topic: "uma.fotos.*", key, value)
activate Kafka
Kafka --> EventPub: MSG-084: return ack
deactivate Kafka
EventPub --> FotoCoord: MSG-085: return Result<void>
deactivate EventPub

FotoCoord → SealMgr: MSG-086: sealEvents(events) [SLA: <500ms]
activate SealMgr
par Sellado Criptográfico en Paralelo
    SealMgr → SealMgr: MSG-087: calculateSHA512()
else
    SealMgr → SealMgr: MSG-088: signWithEd25519()
else
    SealMgr → SealMgr: MSG-089: signWithMLDSA65()
else
    SealMgr → KIZUSHI: MSG-090: getTimestamp() [RFC 3161, <50ms]
    activate KIZUSHI
    KIZUSHI --> SealMgr: MSG-091: return Timestamp
    deactivate KIZUSHI
end
SealMgr → SealMgr: MSG-092: createLTVArchive() [RFC 3126, <100ms]
SealMgr → KIZUSHI: MSG-093: storeInWORM(archive) [S3 Object Lock, <200ms]
activate KIZUSHI
KIZUSHI --> SealMgr: MSG-094: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> FotoCoord: MSG-095: return Result<LTVArchive>
deactivate SealMgr

== Notificaciones y Reporte ==
FotoCoord → NotifSvc: MSG-096: notifyStakeholders(foto) [SLA: <500ms]
activate NotifSvc
par Notificaciones en Paralelo
    NotifSvc → NOTIFY: MSG-097: notifyActor() [Event-driven, async]
    activate NOTIFY
    NOTIFY --> NotifSvc: MSG-098: return ack
    deactivate NOTIFY
else
    NotifSvc → UMA15: MSG-099: notifyProfileUpdate() [Event-driven, async]
    activate UMA15
    UMA15 --> NotifSvc: MSG-100: return ack
    deactivate UMA15
else
    NotifSvc → UMA16: MSG-101: notifyVisibilityChange() [Event-driven, async]
    activate UMA16
    UMA16 --> NotifSvc: MSG-102: return ack
    deactivate UMA16
end
NotifSvc --> FotoCoord: MSG-103: return Result<void>
deactivate NotifSvc

FotoCoord → StatsCalc: MSG-104: calculateStatistics(foto) [SLA: <500ms]
activate StatsCalc
StatsCalc --> FotoCoord: MSG-105: return Result<EstadisticasFoto>
deactivate StatsCalc

== Respuesta al Cliente ==
FotoCoord --> API: MSG-106: return FotoResponse {id, urls, metadata}\n{HTTP 201 Created}
deactivate FotoCoord
API --> WebForm: MSG-107: return 201 + foto details
deactivate API
WebForm --> Coord: MSG-108: showConfirmation("Foto subida exitosamente")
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
  **Sellado Criptográfico:**
  - SHA-512 hash
  - Ed25519 signature
  - ML-DSA-65 signature
  - RFC 3161 timestamp
  - RFC 3126 LTV Archive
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

---

### 14.2. Flujo 2: Subida con Geolocalización Consentida

```
Coord → WebForm: MSG-GPS-001: solicitarSubida(archivo, equinoId)\n{< 100ms}
activate WebForm
WebForm → API: MSG-GPS-002: POST /v1/fotos\n{body: SubirFotoCommand}\n{< 500ms}
activate API
API → FotoCoord: MSG-GPS-003: subirFoto(command, actor)\n{< 3500ms total}
activate FotoCoord

== MSG-004 a MSG-027: Mismos que flujo principal ==
== (Autenticación, Autorización, Validación, Parseo, Extracción) ==

== Validación de GPS y Consentimiento ==
FotoCoord → EXIFExt: MSG-GPS-028: extractMetadata(archivo)
activate EXIFExt
EXIFExt --> FotoCoord: MSG-GPS-029: return Result<MetadataEXIF>\n{GPS presente}
deactivate EXIFExt

FotoCoord → ConsVal: MSG-GPS-030: validateConsent(actor, fotoId) [SLA: <50ms]
activate ConsVal

alt [Consentimiento otorgado]
    ConsVal --> FotoCoord: MSG-GPS-031: return Result<boolean>\n{consentimiento valido}
    deactivate ConsVal
    
    FotoCoord → GPSEnc: MSG-GPS-032: encryptGPS(ubicacion) [SLA: <100ms]
    activate GPSEnc
    GPSEnc --> FotoCoord: MSG-GPS-033: return Result<UbicacionGPS>\n{GPS cifrado}
    deactivate GPSEnc
    
    FotoCoord → PersistMgr: MSG-GPS-034: persistGPS(ubicacion) [SLA: <80ms]
    activate PersistMgr
    PersistMgr --> FotoCoord: MSG-GPS-035: return Result<void>
    deactivate PersistMgr
else [Consentimiento NO otorgado]
    ConsVal --> FotoCoord: MSG-GPS-036: return Result<boolean>\n{consentimiento invalido}
    deactivate ConsVal
    
    FotoCoord → MetaSan: MSG-GPS-037: removeGPS(metadata) [SLA: <50ms]
    activate MetaSan
    MetaSan --> FotoCoord: MSG-GPS-038: return Result<MetadataEXIF>\n{GPS eliminado}
    deactivate MetaSan
end

== MSG-GPS-039 a MSG-108: Mismos que flujo principal ==
== (Cifrado, Almacenamiento, Miniaturas, Hash, Duplicadas, Asociación, Visibilidad, Persistencia, Eventos, Sellado, Notificaciones, Reporte, Respuesta) ==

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

---

### 14.3. Flujo 3: Cambio de Visibilidad con Invalidación de CDN

```
Coord → WebForm: MSG-VIS-001: cambiarVisibilidad(fotoId, visibilidad)\n{< 100ms}
activate WebForm
WebForm → API: MSG-VIS-002: PATCH /v1/fotos/{id}/visibilidad\n{body: CambiarVisibilidadCommand}\n{< 500ms}
activate API
API → FotoCoord: MSG-VIS-003: cambiarVisibilidad(command, actor)\n{< 1000ms total}
activate FotoCoord

== Autenticación y Autorización ==
FotoCoord → AuthVal: MSG-VIS-004: validateToken(token) [SLA: <50ms]
activate AuthVal
AuthVal --> FotoCoord: MSG-VIS-005: return Result<Claims>
deactivate AuthVal

FotoCoord → AuthzVal: MSG-VIS-006: checkPermission(claims, "uma:foto:update") [SLA: <50ms]
activate AuthzVal
AuthzVal --> FotoCoord: MSG-VIS-007: return Result<boolean>
deactivate AuthzVal

== Cargar Foto ==
FotoCoord → PersistMgr: MSG-VIS-008: loadFoto(fotoId) [SLA: <50ms]
activate PersistMgr
PersistMgr → Foto: MSG-VIS-009: load()
activate Foto
Foto --> PersistMgr: MSG-VIS-010: return Foto
deactivate Foto
PersistMgr --> FotoCoord: MSG-VIS-011: return Result<Foto>
deactivate PersistMgr

== Aplicar Visibilidad ==
FotoCoord → VisApp: MSG-VIS-012: applyVisibility(foto, visibilidad) [SLA: <50ms]
activate VisApp
VisApp → VisApp: MSG-VIS-013: validateVisibility(visibilidad)
VisApp --> FotoCoord: MSG-VIS-014: return Result<void>
deactivate VisApp

FotoCoord → PersistMgr: MSG-VIS-015: updateVisibilidad(foto) [SLA: <80ms]
activate PersistMgr
PersistMgr --> FotoCoord: MSG-VIS-016: return Result<void>
deactivate PersistMgr

== Invalidación de CDN ==
FotoCoord → CDNMgr: MSG-VIS-017: invalidateCache(fotoId) [SLA: <100ms]
activate CDNMgr
CDNMgr → CDN: MSG-VIS-018: invalidate(fotoId)
activate CDN

alt [Visibilidad cambió a privada]
    CDN --> CDNMgr: MSG-VIS-019: return confirmation\n{cache invalidado}
    deactivate CDN
    
    CDNMgr → CDNMgr: MSG-VIS-020: deleteThumbnails(fotoId)
    CDNMgr --> FotoCoord: MSG-VIS-021: return Result<void>
else [Visibilidad cambió a pública/restringida]
    CDN --> CDNMgr: MSG-VIS-022: return confirmation\n{cache invalidado}
    deactivate CDN
    CDNMgr --> FotoCoord: MSG-VIS-023: return Result<void>
end
deactivate CDNMgr

== Emisión de Eventos ==
FotoCoord → EventPub: MSG-VIS-024: publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub → Kafka: MSG-VIS-025: publish(topic: "uma.fotos.visibilidad", key, value)
activate Kafka
Kafka --> EventPub: MSG-VIS-026: return ack
deactivate Kafka
EventPub --> FotoCoord: MSG-VIS-027: return Result<void>
deactivate EventPub

== Notificación a UMA-16 ==
FotoCoord → UMA16Int: MSG-VIS-028: notifyVisibilityChange(foto) [SLA: <500ms]
activate UMA16Int
UMA16Int → UMA16: MSG-VIS-029: applyVisibilityPolicies(foto)
activate UMA16
UMA16 --> UMA16Int: MSG-VIS-030: return Result<void>
deactivate UMA16
UMA16Int --> FotoCoord: MSG-VIS-031: return Result<void>
deactivate UMA16Int

== Audit Trail ==
FotoCoord → AuditMgr: MSG-VIS-032: logAuditEntry(actor, "VisibilidadCambiada", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr → KIZUSHI: MSG-VIS-033: logAudit(entry)
activate KIZUSHI
KIZUSHI --> AuditMgr: MSG-VIS-034: return confirmation
deactivate KIZUSHI
AuditMgr --> FotoCoord: MSG-VIS-035: return Result<void>
deactivate AuditMgr

== Respuesta al Cliente ==
FotoCoord --> API: MSG-VIS-036: return VisibilidadResponse\n{HTTP 200 OK}
deactivate FotoCoord
API --> WebForm: MSG-VIS-037: return 200 + visibilidad details
deactivate API
WebForm --> Coord: MSG-VIS-038: showConfirmation("Visibilidad cambiada")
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

---

### 14.4. Flujo 4: Rollback Completo

```
Admin → WebForm: MSG-RB-001: solicitarRollback(fotoId)\n{< 100ms}
activate WebForm
WebForm → API: MSG-RB-002: POST /v1/fotos/{id}/rollback\n{< 500ms}
activate API
API → FotoCoord: MSG-RB-003: ejecutarRollback(fotoId, actor)\n{< 5000ms}
activate FotoCoord

== Autenticación y Autorización ==
FotoCoord → AuthzVal: MSG-RB-004: checkPermission(claims, "uma:foto:rollback") [SLA: <50ms]
activate AuthzVal
AuthzVal --> FotoCoord: MSG-RB-005: return Result<boolean>
deactivate AuthzVal

alt [Permisos válidos]
    == Cargar Foto ==
    FotoCoord → PersistMgr: MSG-RB-006: loadFoto(fotoId) [SLA: <50ms]
    activate PersistMgr
    PersistMgr --> FotoCoord: MSG-RB-007: return Result<Foto>
    deactivate PersistMgr
    
    == Ejecutar Rollback ==
    FotoCoord → DelMgr: MSG-RB-008: executeRollback(fotoId) [SLA: <5000ms]
    activate DelMgr
    
    critical Transacción ACID
        DelMgr → PersistMgr: MSG-RB-009: rollbackMiniaturas(fotoId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr --> DelMgr: MSG-RB-010: return Result<void>
        deactivate PersistMgr
        
        DelMgr → PersistMgr: MSG-RB-011: rollbackVersiones(fotoId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr --> DelMgr: MSG-RB-012: return Result<void>
        deactivate PersistMgr
        
        DelMgr → PersistMgr: MSG-RB-013: rollbackTags(fotoId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr --> DelMgr: MSG-RB-014: return Result<void>
        deactivate PersistMgr
        
        DelMgr → PersistMgr: MSG-RB-015: rollbackFoto(fotoId, tx) [SLA: <500ms]
        activate PersistMgr
        PersistMgr --> DelMgr: MSG-RB-016: return Result<void>
        deactivate PersistMgr
        
        PersistMgr --> DelMgr: MSG-RB-017: return Result<void>
        deactivate PersistMgr
    end
    
    DelMgr --> FotoCoord: MSG-RB-018: return Result<void>
    deactivate DelMgr
    
    == Audit Trail ==
    FotoCoord → AuditMgr: MSG-RB-019: logRollback(fotoId, reason) [SLA: <200ms]
    activate AuditMgr
    AuditMgr --> FotoCoord: MSG-RB-020: return Result<void>
    deactivate AuditMgr
    
    == Notificación ==
    FotoCoord → NotifSvc: MSG-RB-021: notifyRollback(fotoId) [SLA: <500ms]
    activate NotifSvc
    NotifSvc --> FotoCoord: MSG-RB-022: return Result<void>
    deactivate NotifSvc
    
    FotoCoord --> API: MSG-RB-023: return RollbackResponse\n{status: "rolled_back"}\n{HTTP 200 OK}
    deactivate FotoCoord
    API --> WebForm: MSG-RB-024: return 200 + rollback confirmation
    deactivate API
    WebForm --> Admin: MSG-RB-025: showConfirmation("Rollback completado")
    deactivate WebForm
else [Permisos inválidos]
    FotoCoord --> API: MSG-RB-026: return Error(403)
    deactivate FotoCoord
    API --> WebForm: MSG-RB-027: return 403
    deactivate API
    WebForm --> Admin: MSG-RB-028: showConfirmation("Error de permisos")
    deactivate WebForm
end

note right of DelMgr
  **RF-UMA-08-047 a RF-08-051:**
  Rollback transaccional
  completo ejecutado
end note

@enduml
```

**Duración total estimada:** ~5000ms (p50), ~8000ms (p95)

---

### 14.5. Flujo 5: Fallback a S3 Directo cuando CDN no está Disponible

```
FotoCoord → CDNMgr: MSG-FB-001: storeThumbnails(miniaturas) [SLA: <500ms]
activate CDNMgr
CDNMgr → CDN: MSG-FB-002: upload(miniaturas) [timeout 500ms]
activate CDN

CDN --> CDNMgr: MSG-FB-003: return Error\n{timeout OR connection refused}
deactivate CDN

CDNMgr → CDNMgr: MSG-FB-004: activateCircuitBreaker()
note right: RNF-UMA-08-019: Circuit breaker se abre tras 5 fallos consecutivos

CDNMgr → FallbackMgr: MSG-FB-005: handleCDNFallback(miniaturas) [SLA: <100ms]
activate FallbackMgr

FallbackMgr → S3Mgr: MSG-FB-006: storeInS3Direct(miniaturas) [SLA: <2000ms]
activate S3Mgr
S3Mgr → S3: MSG-FB-007: upload(miniaturas)
activate S3
S3 --> S3Mgr: MSG-FB-008: return confirmation
deactivate S3
S3Mgr --> FallbackMgr: MSG-FB-009: return Result<void>
deactivate S3Mgr

FallbackMgr --> CDNMgr: MSG-FB-010: return Result<void>\n{miniaturas en S3}
deactivate FallbackMgr

CDNMgr --> FotoCoord: MSG-FB-011: return Result<void>\n{miniaturas en S3}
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

---

### 14.6. Flujo 6: Versionado de Foto

```
Coord → WebForm: MSG-VER-001: versionarFoto(fotoId, nuevaFoto)\n{< 100ms}
activate WebForm
WebForm → API: MSG-VER-002: POST /v1/fotos/{id}/versionar\n{body: VersionarFotoCommand}\n{< 500ms}
activate API
API → FotoCoord: MSG-VER-003: versionarFoto(command, actor)\n{< 2000ms total}
activate FotoCoord

== MSG-VER-004 a MSG-VER-035: Mismos que flujo principal ==
== (Autenticación, Autorización, Validación, Cifrado, Almacenamiento, Miniaturas, Hash) ==

== Versionado ==
FotoCoord → VerMgr: MSG-VER-036: createVersion(foto, nuevaFoto) [SLA: <2000ms]
activate VerMgr

VerMgr → PersistMgr: MSG-VER-037: createSnapshot(foto) [SLA: <500ms]
activate PersistMgr
PersistMgr --> VerMgr: MSG-VER-038: return Result<FotoVersion>
deactivate PersistMgr

VerMgr --> FotoCoord: MSG-VER-039: return Result<FotoVersion>
deactivate VerMgr

== Actualizar Referencia ==
FotoCoord → PersistMgr: MSG-VER-040: updateFotoReference(foto, nuevaFoto) [SLA: <80ms]
activate PersistMgr
PersistMgr --> FotoCoord: MSG-VER-041: return Result<void>
deactivate PersistMgr

== Emisión de Eventos ==
FotoCoord → EventPub: MSG-VER-042: publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub → Kafka: MSG-VER-043: publish(topic: "uma.fotos.versionada", key, value)
activate Kafka
Kafka --> EventPub: MSG-VER-044: return ack
deactivate Kafka
EventPub --> FotoCoord: MSG-VER-045: return Result<void>
deactivate EventPub

== Notificación a UMA-15 ==
FotoCoord → UMA15Int: MSG-VER-046: notifyProfileUpdate(foto) [SLA: <500ms]
activate UMA15Int
UMA15Int --> FotoCoord: MSG-VER-047: return Result<void>
deactivate UMA15Int

== Audit Trail ==
FotoCoord → AuditMgr: MSG-VER-048: logAuditEntry(actor, "FotoVersionada", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr --> FotoCoord: MSG-VER-049: return Result<void>
deactivate AuditMgr

== Respuesta al Cliente ==
FotoCoord --> API: MSG-VER-050: return VersionResponse\n{HTTP 201 Created}
deactivate FotoCoord
API --> WebForm: MSG-VER-051: return 201 + version details
deactivate API
WebForm --> Coord: MSG-VER-052: showConfirmation("Foto versionada")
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

---

### 14.7. Flujo 7: Eliminación Segura

```
Coord → WebForm: MSG-DEL-001: eliminarFoto(fotoId)\n{< 100ms}
activate WebForm
WebForm → API: MSG-DEL-002: DELETE /v1/fotos/{id}\n{< 500ms}
activate API
API → FotoCoord: MSG-DEL-003: eliminarFoto(fotoId, actor)\n{< 1000ms total}
activate FotoCoord

== MSG-DEL-004 a MSG-DEL-007: Mismos que flujo principal ==
== (Autenticación, Autorización, Validación) ==

== Eliminación Segura ==
FotoCoord → DelMgr: MSG-DEL-008: deletePhoto(fotoId) [SLA: <1000ms]
activate DelMgr

DelMgr → PersistMgr: MSG-DEL-009: markAsDeleted(fotoId) [SLA: <80ms]
activate PersistMgr
PersistMgr --> DelMgr: MSG-DEL-010: return Result<void>
deactivate PersistMgr

par Eliminación de Miniaturas
    DelMgr → CDNMgr: MSG-DEL-011: deleteThumbnails(fotoId) [SLA: <500ms]
    activate CDNMgr
    CDNMgr --> DelMgr: MSG-DEL-012: return Result<void>
    deactivate CDNMgr
else Movimiento a Cuarentena
    DelMgr → S3Mgr: MSG-DEL-013: moveToQuarantine(fotoId) [SLA: <2000ms]
    activate S3Mgr
    S3Mgr --> DelMgr: MSG-DEL-014: return Result<void>
    deactivate S3Mgr
end

DelMgr --> FotoCoord: MSG-DEL-015: return Result<void>
deactivate DelMgr

== Actualización de Asociación ==
FotoCoord → PhotoAssoc: MSG-DEL-016: updateAssociation(fotoId) [SLA: <50ms]
activate PhotoAssoc
PhotoAssoc --> FotoCoord: MSG-DEL-017: return Result<void>
deactivate PhotoAssoc

== Emisión de Eventos ==
FotoCoord → EventPub: MSG-DEL-018: publishEvents(events) [SLA: <20ms async]
activate EventPub
EventPub → Kafka: MSG-DEL-019: publish(topic: "uma.fotos.eliminada", key, value)
activate Kafka
Kafka --> EventPub: MSG-DEL-020: return ack
deactivate Kafka
EventPub --> FotoCoord: MSG-DEL-021: return Result<void>
deactivate EventPub

== Notificaciones ==
FotoCoord → NotifSvc: MSG-DEL-022: notifyStakeholders(fotoId) [SLA: <500ms]
activate NotifSvc
par Notificaciones en Paralelo
    NotifSvc → UMA15: MSG-DEL-023: notifyProfileUpdate()
    activate UMA15
    UMA15 --> NotifSvc: MSG-DEL-024: return ack
    deactivate UMA15
else
    NotifSvc → UMA16: MSG-DEL-025: notifyVisibilityUpdate()
    activate UMA16
    UMA16 --> NotifSvc: MSG-DEL-026: return ack
    deactivate UMA16
end
NotifSvc --> FotoCoord: MSG-DEL-027: return Result<void>
deactivate NotifSvc

== Audit Trail ==
FotoCoord → AuditMgr: MSG-DEL-028: logAuditEntry(actor, "FotoEliminada", fotoId) [SLA: <200ms]
activate AuditMgr
AuditMgr --> FotoCoord: MSG-DEL-029: return Result<void>
deactivate AuditMgr

== Programación de Eliminación Definitiva ==
FotoCoord → DelMgr: MSG-DEL-030: schedulePermanentDeletion(fotoId, 30) [SLA: <100ms]
activate DelMgr
DelMgr --> FotoCoord: MSG-DEL-031: return Result<void>
deactivate DelMgr

== Respuesta al Cliente ==
FotoCoord --> API: MSG-DEL-032: return DeleteResponse\n{HTTP 200 OK}
deactivate FotoCoord
API --> WebForm: MSG-DEL-033: return 200 + delete confirmation
deactivate API
WebForm --> Coord: MSG-DEL-034: showConfirmation("Foto eliminada (en cuarentena 30 dias)")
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

---

### 14.8. Flujo 8: Integración Bidireccional con UMA-15 y UMA-16

```
FotoCoord → UMA15Int: MSG-INT-001: notifyProfileUpdate(foto) [SLA: <500ms]
activate UMA15Int
UMA15Int → UMA15: MSG-INT-002: updateProfile(foto)
activate UMA15

alt [UMA-15 disponible]
    UMA15 --> UMA15Int: MSG-INT-003: return Result<void>\n{perfil actualizado}
    deactivate UMA15
    UMA15Int --> FotoCoord: MSG-INT-004: return Result<void>
else [UMA-15 no disponible]
    UMA15 --> UMA15Int: MSG-INT-005: return Error\n{timeout OR connection refused}
    deactivate UMA15
    
    UMA15Int → UMA15Int: MSG-INT-006: activateCircuitBreaker()
    note right: Circuit breaker se abre tras 5 fallos consecutivos
    
    UMA15Int → FallbackMgr: MSG-INT-007: handleUMA15Fallback(foto)
    activate FallbackMgr
    FallbackMgr --> UMA15Int: MSG-INT-008: return Result<void>\n{evento bufferizado}
    deactivate FallbackMgr
    UMA15Int --> FotoCoord: MSG-INT-009: return Result<void>\n{evento bufferizado}
end
deactivate UMA15Int

FotoCoord → UMA16Int: MSG-INT-010: notifyVisibilityChange(foto) [SLA: <500ms]
activate UMA16Int
UMA16Int → UMA16: MSG-INT-011: applyVisibilityPolicies(foto)
activate UMA16

alt [UMA-16 disponible]
    UMA16 --> UMA16Int: MSG-INT-012: return Result<void>\n{politicas aplicadas}
    deactivate UMA16
    UMA16Int --> FotoCoord: MSG-INT-013: return Result<void>
else [UMA-16 no disponible]
    UMA16 --> UMA16Int: MSG-INT-014: return Error\n{timeout OR connection refused}
    deactivate UMA16
    
    UMA16Int → UMA16Int: MSG-INT-015: activateCircuitBreaker()
    note right: Circuit breaker se abre tras 5 fallos consecutivos
    
    UMA16Int → FallbackMgr: MSG-INT-016: handleUMA16Fallback(foto)
    activate FallbackMgr
    FallbackMgr --> UMA16Int: MSG-INT-017: return Result<void>\n{evento bufferizado}
    deactivate FallbackMgr
    UMA16Int --> FotoCoord: MSG-INT-018: return Result<void>\n{evento bufferizado}
end
deactivate UMA16Int

note right of UMA15Int
  **RF-UMA-08-046:**
  **RF-UMA-08-047:**
  Integracion bidireccional
  con UMA-15 (perfil integral)
end note

note right of UMA16Int
  **RF-UMA-08-049:**
  **RF-UMA-08-050:**
  Integracion bidireccional
  con UMA-16 (visibilidad)
end note

note right of FallbackMgr
  **Fallback Manager:**
  - Buffer de eventos
  - Reintento programado
  - Exponential backoff
end note

@enduml
```

**Duración total estimada:** ~1000ms (p50), ~1500ms (p95)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Capa

| Capa | Controles de Seguridad |
|------|----------------------|
| **Domain** | Invariantes, validación de VOs, encapsulación |
| **Application** | Autenticación, autorización, validación de input, mass assignment prevention |
| **Infrastructure** | Cifrado en reposo, mTLS, secret management, append-only triggers |
| **Interface** | Rate limiting, WAF, input sanitization |

### 15.2. Privacidad por Capa

| Capa | Controles de Privacidad |
|------|------------------------|
| **Domain** | VisibilidadFoto con Publication Firewall, ConsentimientoGeolocalizacion |
| **Application** | Consent validation, data minimization, PII masking |
| **Infrastructure** | PII encryption at rest, audit trail inmutable |
| **Interface** | Publication Firewall, ZKP para fotos y GPS |

### 15.3. Controles Criptográficos

| Control | Implementación | Clase |
|---------|----------------|-------|
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-256 | ChecksumFoto VO |
| **Cifrado en reposo** | AES-256-GCM | ArchivoFoto, UbicacionGPS |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Infrastructure clients |
| **LTV Archive** | RFC 3126 | AuditEntry |
| **Timestamp** | RFC 3161 | AuditEntry.timestamp |
| **ZKP para fotos** | Zero-Knowledge Proofs | ArchivoFoto.zkpProof |

### 15.4. Controles de Seguridad Específicos

| Control | Implementación | Amenazas Mitigadas |
|---------|----------------|-------------------|
| **Mass assignment prevention** | DTOs estrictos + @JsonIgnore | Inyección de campos no permitidos |
| **BOLA prevention** | RLS + tenant validation | Acceso a fotos de otro tenant |
| **Optimistic locking** | Campo `version` | Race conditions |
| **Append-only enforcement** | Triggers en BD | Modificación de audit trail |
| **Consent validation** | ConsentValidator | Uso sin consentimiento |
| **Circuit breakers** | Resilience4j | Cascading failures |
| **Rate limiting** | API Gateway | DoS attacks |
| **Input validation** | JSON Schema + custom | XSS, SQL injection |
| **Audit trail** | KIZUSHI WORM | Repudiación |
| **Photo encryption** | AES-256-GCM | Fuga de fotos |
| **GPS encryption** | AES-256-GCM | Fuga de ubicación |
| **Metadata sanitization** | MetadataSanitizer | Fuga de metadata sensible |
| **Consent tracking** | Granular + versioning | Uso sin consentimiento |
| **Ethics oversight** | Auditoría periódica | Decisiones no éticas |

---

## 16. Consideraciones de Performance

### 16.1. Performance por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **FotoCoordinator** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **FileValidator** | 50ms | 90ms | 100ms | < 100ms |
| **MetadataExtractor** | 50ms | 90ms | 100ms | < 100ms |
| **PhotoEncryptor** | 50ms | 90ms | 100ms | < 100ms/10MB |
| **GPSEncryptor** | 50ms | 90ms | 100ms | < 100ms |
| **ThumbnailGenerator** | 250ms | 450ms | 500ms | < 500ms |
| **HashCalculator** | 150ms | 270ms | 300ms | < 300ms |
| **DuplicateDetector** | 250ms | 450ms | 500ms | < 500ms |
| **CDNManager** | 250ms | 450ms | 500ms | < 500ms |
| **S3Manager** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **PersistenceManager** | 40ms | 70ms | 80ms | < 80ms |
| **AuditTrailManager** | 100ms | 180ms | 200ms | < 200ms |
| **EventPublisher** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager** | 250ms | 450ms | 500ms | < 500ms |
| **NotificationService** | 250ms | 450ms | 500ms | < 500ms |
| **UMA15Integration** | 250ms | 450ms | 500ms | < 500ms |
| **UMA16Integration** | 250ms | 450ms | 500ms | < 500ms |
| **VersioningManager** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DeletionManager** | 500ms | 900ms | 1000ms | < 1000ms |
| **FallbackManager** | 50ms | 90ms | 100ms | < 100ms |

### 16.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto |
|--------------|---------------------|---------|
| **Cache de autenticación** | AuthenticationValidator | -80% latencia |
| **Cache de permisos** | AuthorizationValidator | -80% latencia |
| **Cache de validaciones** | FileValidator, MetadataValidator | -50% latencia |
| **Batch processing** | ThumbnailGenerator | -60% latencia |
| **Parallel processing** | CDNManager, S3Manager | -40% latencia |
| **Emisión asíncrona** | EventPublisher | No bloquea |
| **Sellado asíncrono** | SealingManager | No bloquea |
| **Notificaciones asíncronas** | NotificationService | No bloquea |
| **Circuit breakers** | CDNManager, S3Manager, UMA15Integration, UMA16Integration | Previene cascading failures |
| **Fallback a S3 directo** | FallbackManager | No bloquea |
| **Fallback a queue local** | FallbackManager | No bloquea |
| **Checkpointing** | VersioningManager, DeletionManager | Recovery rápido |
| **Parallel batch processing** | ThumbnailGenerator | -80% latencia |

### 16.3. Bottlenecks Identificados

| Bottleneck | Causa | Mitigación | Owner |
|------------|-------|------------|-------|
| **Cifrado de fotos grandes** | CPU intensivo | Parallel encryption + GPU acceleration | Crypto Lead |
| **Cálculo hash perceptual** | Algoritmo complejo | GPU + caching | ML Engineer |
| **Almacenamiento S3** | Network I/O | Streaming upload + multipart | SRE Lead |
| **Sellado PQC** | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | Múltiples destinos | Batch notifications | Integration Lead |
| **Generación miniaturas** | Image processing | Parallel generation | Data Architect |
| **Extracción EXIF** | Parsing complejo | Lazy extraction | Data Architect |

---

## 17. Consideraciones Regulatorias, de Compliance y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC08 |
|----------|-----------|------------------------|
| **ISO 11784/11785** | Formato de microchip | Validación en fotos con microchip visible |
| **UELN Standard** | Formato de UELN | Validación en fotos con UELN visible |
| **SENASA Res. 211/2019** | Documentación visual | Fotos como evidencia |
| **Stud Book Standards** | Documentación visual | Fotos como evidencia |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC |
| **GDPR Art. 25** | Special categories of data (fotos, GPS) | Cifrado + consentimiento + audit trail |
| **GDPR Art. 30** | Privacy by design | ZKP para fotos y GPS, Publication Firewall |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers |
| **SOC 2 Type II** | Controles de seguridad | Optimistic locking, append-only |
| **EXIF 3.0** | Metadata de imágenes | Extracción y sanitización |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Clase |
|-----------------|----------------|-------|
| **Privacy (Photos)** | Cifrado AES-256-GCM | PhotoEncryptor |
| **Privacy (GPS)** | Cifrado + consentimiento | GPSEncryptor + ConsentValidator |
| **Consent** | Consentimiento explícito para GPS | ConsentValidator |
| **Transparency** | Metadata visible al actor | MetadataEXIF |
| **Accountability** | Audit trail inmutable | AuditTrailManager |
| **Data Minimization** | Solo metadata necesaria | MetadataSanitizer |
| **Purpose Limitation** | Solo para documentación equina | Todos los componentes |

### 17.3. Compliance Checklist

| Requisito | Clase | Verificación |
|-----------|-------|--------------|
| **ISO 11784/11785: Formato de microchip** | FileValidator | Unit test |
| **UELN Standard: Formato de UELN** | FileValidator | Unit test |
| **SENASA Res. 211/2019: Documentación visual** | UMA15Integration | Integration test |
| **Stud Book Standards: Documentación visual** | UMA15Integration | Integration test |
| **Trazabilidad completa** | AuditTrailManager | Compliance audit |
| **GDPR Art. 25: Fotos protegidas** | PhotoEncryptor | Privacy audit |
| **GDPR Art. 25: GPS protegido** | GPSEncryptor | Privacy audit |
| **GDPR Art. 30: Privacy by design** | MetadataSanitizer + ConsentValidator | Privacy audit |
| **GDPR Art. 30: ROPA** | AuditTrailManager, SealingManager | Compliance audit |
| **GDPR Art. 32: Seguridad** | FirmaHibrida, PersistenceManager | Security audit |
| **Ley 14.346: Trazabilidad histórica** | Foto | Legal audit |
| **RFC 3126: Long-Term Validation** | SealingManager | Crypto audit |
| **RFC 3161: Timestamp** | SealingManager | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |
| **EXIF 3.0: Metadata de imágenes** | MetadataExtractor | Unit test |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Componente BCE | Origen |
|----------------|--------|
| **Foto** | `04_Initial_Domain_Model.md` Sección 6 (extendido) |
| **FotoVersion** | `04_Initial_Domain_Model.md` Sección 7.1 |
| **FotoMiniatura** | `04_Initial_Domain_Model.md` Sección 7.2 |
| **FotoTag** | `04_Initial_Domain_Model.md` Sección 7.3 |
| **ConsentimientoGeolocalizacion** | `04_Initial_Domain_Model.md` Sección 7.4 |
| **FotoEliminada** | `04_Initial_Domain_Model.md` Sección 7.5 |
| **ArchivoFoto** | `04_Initial_Domain_Model.md` Sección 8.1 |
| **MetadataEXIF** | `04_Initial_Domain_Model.md` Sección 8.3 |
| **UbicacionGPS** | `04_Initial_Domain_Model.md` Sección 8.4 |
| **HashPerceptual** | `04_Initial_Domain_Model.md` Sección 8.5 |
| **VisibilidadFoto** | `04_Initial_Domain_Model.md` Sección 8.6 |
| **ChecksumFoto** | `04_Initial_Domain_Model.md` Sección 8.8 |
| **MiniaturaConfig** | `04_Initial_Domain_Model.md` Sección 8.9 |
| **Etiqueta** | `04_Initial_Domain_Model.md` Sección 8.10 |
| **AuditEntry** | `04_Initial_Domain_Model.md` Sección 8.11 |
| **FotoCoordinator** | `06_Robustness_Diagram.md` C-001 |
| **FileValidator** | `06_Robustness_Diagram.md` C-004 |
| **MetadataValidator** | `06_Robustness_Diagram.md` C-005 |
| **SizeValidator** | `06_Robustness_Diagram.md` C-006 |
| **ChecksumCalculator** | `06_Robustness_Diagram.md` C-007 |
| **EXIFExtractor** | `06_Robustness_Diagram.md` C-008 |
| **MetadataSanitizer** | `06_Robustness_Diagram.md` C-009 |
| **PhotoEncryptor** | `06_Robustness_Diagram.md` C-010 |
| **GPSEncryptor** | `06_Robustness_Diagram.md` C-011 |
| **ConsentValidator** | `06_Robustness_Diagram.md` C-012 |
| **ThumbnailGenerator** | `06_Robustness_Diagram.md` C-013 |
| **HashCalculator** | `06_Robustness_Diagram.md` C-014 |
| **DuplicateDetector** | `06_Robustness_Diagram.md` C-015 |
| **PhotoAssociator** | `06_Robustness_Diagram.md` C-016 |
| **VisibilityApplier** | `06_Robustness_Diagram.md` C-017 |
| **PersistenceManager** | `06_Robustness_Diagram.md` C-018 |
| **AuditTrailManager** | `06_Robustness_Diagram.md` C-019 |
| **EventPublisher** | `06_Robustness_Diagram.md` C-020 |
| **SealingManager** | `06_Robustness_Diagram.md` C-021 |
| **CDNManager** | `06_Robustness_Diagram.md` C-022 |
| **S3Manager** | `06_Robustness_Diagram.md` C-023 |
| **NotificationService** | `06_Robustness_Diagram.md` C-024 |
| **UMA15Integration** | `06_Robustness_Diagram.md` C-025 |
| **UMA16Integration** | `06_Robustness_Diagram.md` C-026 |
| **VersioningManager** | `06_Robustness_Diagram.md` C-027 |
| **DeletionManager** | `06_Robustness_Diagram.md` C-028 |
| **FallbackManager** | `06_Robustness_Diagram.md` C-029 |

### 18.2. Trazabilidad hacia Adelante

| Componente BCE | Destino |
|----------------|---------|
| **Foto** | `10_UC_Specific_Data_Model.md` (tabla `uma.fotos`) |
| **FotoVersion** | `10_UC_Specific_Data_Model.md` (tabla `uma.foto_versiones`) |
| **FotoMiniatura** | `10_UC_Specific_Data_Model.md` (tabla `uma.foto_miniaturas`) |
| **FotoTag** | `10_UC_Specific_Data_Model.md` (tabla `uma.foto_tags`) |
| **ConsentimientoGeolocalizacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.consentimientos_geolocalizacion`) |
| **FotoEliminada** | `10_UC_Specific_Data_Model.md` (tabla `uma.fotos_eliminadas`) |
| **ArchivoFoto** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **MetadataEXIF** | `08_Final_Class_Design.md` (implementación) |
| **UbicacionGPS** | `09_Cryptographic_Standards.md` (cifrado) |
| **HashPerceptual** | `08_Final_Class_Design.md` (implementación) |
| **VisibilidadFoto** | `08_Final_Class_Design.md` (implementación) |
| **ChecksumFoto** | `08_Final_Class_Design.md` (implementación) |
| **MiniaturaConfig** | `08_Final_Class_Design.md` (implementación) |
| **Etiqueta** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **FotoCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **FotoController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **FotoSubida** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **FotoEliminada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **VisibilidadCambiada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **FotoVersionada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DuplicadaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **GeolocalizacionConsentida** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Foto** | RF-001 a RF-077 | RNF-001 a RNF-068 | BR-UMA-226 a BR-UMA-281 | POST/GET/PATCH/DELETE /v1/fotos/* | Todos | UMA-08-T-* |
| **FotoVersion** | RF-043, RF-044 | RNF-014 | BR-UMA-268, BR-UMA-269 | POST /v1/fotos/{id}/versionar | FotoVersionada | UMA-08-T-I-01 |
| **FotoMiniatura** | RF-018, RF-019 | RNF-006, RNF-015 | BR-UMA-243, BR-UMA-244 | GET /v1/fotos/{id}/miniaturas | — | UMA-08-T-I-02 |
| **FotoTag** | RF-026, RF-027 | RNF-031 | BR-UMA-251, BR-UMA-252 | POST/DELETE /v1/fotos/{id}/tags | — | UMA-08-T-I-03 |
| **ConsentimientoGeolocalizacion** | RF-035, RF-036, RF-038 | RNF-029, RNF-068 | BR-UMA-260, BR-UMA-261, BR-UMA-263 | POST /v1/fotos/{id}/consentimiento | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **FotoEliminada** | RF-040, RF-041, RF-042 | RNF-014 | BR-UMA-265, BR-UMA-266, BR-UMA-267 | DELETE /v1/fotos/{id} | FotoEliminada | UMA-08-T-I-04 |
| **ArchivoFoto** | RF-001 a RF-008 | RNF-029, RNF-032 | BR-UMA-226 a BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-01 |
| **MetadataEXIF** | RF-010 a RF-015 | RNF-029, RNF-032 | BR-UMA-235 a BR-UMA-240 | POST /v1/fotos | — | UMA-08-T-U-02 |
| **UbicacionGPS** | RF-035, RF-036 | RNF-029 | BR-UMA-260, BR-UMA-261 | POST /v1/fotos | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **HashPerceptual** | RF-020, RF-021 | RNF-008 | BR-UMA-245, BR-UMA-246 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-05 |
| **VisibilidadFoto** | RF-029 a RF-034 | RNF-031 | BR-UMA-254 a BR-UMA-259 | PATCH /v1/fotos/{id}/visibilidad | VisibilidadCambiada | UMA-08-T-I-06 |
| **ChecksumFoto** | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-03 |
| **MiniaturaConfig** | RF-018 | RNF-006 | BR-UMA-243 | GET /v1/fotos/{id}/miniaturas | — | UMA-08-T-I-02 |
| **Etiqueta** | RF-026, RF-027 | RNF-031 | BR-UMA-251, BR-UMA-252 | POST/DELETE /v1/fotos/{id}/tags | — | UMA-08-T-I-03 |
| **AuditEntry** | RF-051 a RF-056 | RNF-065 | BR-UMA-276 a BR-UMA-281 | GET /v1/fotos/{id}/audit-trail | — | UMA-08-T-I-07 |
| **FirmaHibrida** | RF-054 | RNF-065, RNF-066 | BR-UMA-279 | POST /v1/fotos/{id}/seal | EventSealed | UMA-08-T-I-08 |
| **FotoCoordinator** | RF-001 a RF-077 | RNF-001 a RNF-068 | BR-UMA-226 a BR-UMA-281 | POST/GET/PATCH/DELETE /v1/fotos/* | Todos | UMA-08-T-I-01 |
| **FileValidator** | RF-006, RF-007, RF-008 | RNF-032 | BR-UMA-231 a BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-01 |
| **MetadataValidator** | RF-010 a RF-014 | RNF-032 | BR-UMA-235 a BR-UMA-239 | POST /v1/fotos | — | UMA-08-T-U-02 |
| **SizeValidator** | RF-007 | RNF-032 | BR-UMA-232 | POST /v1/fotos | — | UMA-08-T-U-03 |
| **ChecksumCalculator** | RF-008 | RNF-032 | BR-UMA-233 | POST /v1/fotos | — | UMA-08-T-U-04 |
| **EXIFExtractor** | RF-010 a RF-014 | RNF-032 | BR-UMA-235 a BR-UMA-239 | POST /v1/fotos | — | UMA-08-T-I-01 |
| **MetadataSanitizer** | RF-015 | RNF-029 | BR-UMA-240 | POST /v1/fotos | — | UMA-08-T-S-01 |
| **PhotoEncryptor** | RF-016 | RNF-029 | BR-UMA-241 | POST /v1/fotos | — | UMA-08-T-S-02 |
| **GPSEncryptor** | RF-036 | RNF-029 | BR-UMA-261 | POST /v1/fotos | — | UMA-08-T-S-03 |
| **ConsentValidator** | RF-035 | RNF-068 | BR-UMA-260 | POST /v1/fotos/{id}/consentimiento | GeolocalizacionConsentida | UMA-08-T-E-01 |
| **ThumbnailGenerator** | RF-018 | RNF-006 | BR-UMA-243 | GET /v1/fotos/{id}/miniaturas | — | UMA-08-T-I-02 |
| **HashCalculator** | RF-020 | RNF-008 | BR-UMA-245 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-05 |
| **DuplicateDetector** | RF-021 | RNF-008 | BR-UMA-246 | POST /v1/fotos | DuplicadaDetectada | UMA-08-T-I-05 |
| **PhotoAssociator** | RF-022 | RNF-031 | BR-UMA-247 | POST /v1/fotos | — | UMA-08-T-I-03 |
| **VisibilityApplier** | RF-029 a RF-034 | RNF-031 | BR-UMA-254 a BR-UMA-259 | PATCH /v1/fotos/{id}/visibilidad | VisibilidadCambiada | UMA-08-T-I-06 |
| **PersistenceManager** | RF-040 | RNF-014 | BR-UMA-265 | POST /v1/fotos | — | UMA-08-T-I-04 |
| **AuditTrailManager** | RF-051 a RF-056 | RNF-065 | BR-UMA-276 a BR-UMA-281 | GET /v1/fotos/{id}/audit-trail | — | UMA-08-T-I-07 |
| **EventPublisher** | RF-057 a RF-067 | RNF-051 | — | Kafka | Todos | UMA-08-T-I-09 |
| **SealingManager** | RF-054 | RNF-065, RNF-066 | BR-UMA-279 | KIZUSHI | EventSealed | UMA-08-T-I-08 |
| **CDNManager** | RF-019, RF-033 | RNF-015, RNF-019 | BR-UMA-244, BR-UMA-258 | CDN | — | UMA-08-T-I-02 |
| **S3Manager** | RF-017, RF-042 | RNF-014, RNF-018 | BR-UMA-242, BR-UMA-267 | S3 | — | UMA-08-T-I-04 |
| **NotificationService** | RF-028, RF-046 a RF-050 | RNF-019 | BR-UMA-253, BR-UMA-271 a BR-UMA-275 | NOTIFY, UMA-15, UMA-16 | — | UMA-08-T-I-10 |
| **UMA15Integration** | RF-046, RF-047 | RNF-008 | BR-UMA-271, BR-UMA-272 | UMA-15 | FotoSubida, FotoEliminada | UMA-08-T-I-11 |
| **UMA16Integration** | RF-049, RF-050 | RNF-008 | BR-UMA-274, BR-UMA-275 | UMA-16 | VisibilidadCambiada | UMA-08-T-I-12 |
| **VersioningManager** | RF-043, RF-044 | RNF-014 | BR-UMA-268, BR-UMA-269 | POST /v1/fotos/{id}/versionar | FotoVersionada | UMA-08-T-I-01 |
| **DeletionManager** | RF-040, RF-041, RF-042 | RNF-014 | BR-UMA-265, BR-UMA-266, BR-UMA-267 | DELETE /v1/fotos/{id} | FotoEliminada | UMA-08-T-I-04 |
| **FallbackManager** | RF-017, RF-019 | RNF-017, RNF-018, RNF-019 | BR-UMA-242, BR-UMA-244 | — | — | UMA-08-T-I-13 |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-UC08-001: Orchestrator Pattern con FotoCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de gestión de fotos tiene múltiples operaciones (subida, validación, cifrado, almacenamiento, miniaturas, hash, detección, asociación, visibilidad, persistencia, eventos, sellado, notificaciones) con dependencias complejas, incluyendo integración con UMA-15 y UMA-16.
- **Decisión**: Usar FotoCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-UC08-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación (archivo, metadata, tamaño, checksum, consentimiento) son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión**: Separar en múltiples Validators independientes (FileValidator, MetadataValidator, SizeValidator, ChecksumCalculator, ConsentValidator) en lugar de un solo Validator.
- **Consecuencias**:
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-UC08-003: Managers Separados para Cada Operación de Resolución

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de resolución (versionado, eliminación, CDN, S3, fallback) tienen responsabilidades y validaciones distintas.
- **Decisión**: Modelar cada operación de resolución como un Manager separado (VersioningManager, DeletionManager, CDNManager, S3Manager, FallbackManager).
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 19.4. ADR-RD-UC08-004: File Parser y Metadata Extractor como Boundaries Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** El parseo de archivos multi-formato y la extracción de metadata EXIF son procesos complejos con requisitos específicos.
- **Decisión**: Modelar File Parser y Metadata Extractor como boundaries separados con responsabilidad exclusiva.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Fácil evolución independiente
  - ✅ Reutilización de parsers/extractors
  - ⚠️ Dos boundaries que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita manejo de formatos específicos

### 19.5. ADR-RD-UC08-005: FallbackManager como Control Dedicado para Fallbacks Graceful

- **Estado**: ✅ Accepted
- **Contexto:** UC08 tiene 3 fallbacks específicos: S3 directo (CDN), queue local (S3), validación manual (hash).
- **Decisión**: Modelar FallbackManager como control separado con responsabilidad exclusiva de gestionar todos los fallbacks.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento de resiliencia
  - ✅ Continuidad del servicio
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Complejidad de manejo de múltiples fallbacks
  - ⚠️ Necesita monitoring de uso de fallbacks

### 19.6. ADR-RD-UC08-006: PhotoEncryptor y GPSEncryptor como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** El cifrado de fotos y GPS son procesos complejos con requisitos de seguridad y privacidad específicos (GDPR Art. 25).
- **Decisión**: Modelar PhotoEncryptor y GPSEncryptor como controls separados con responsabilidad exclusiva.
- **Consecuencias**:
  - ✅ Seguridad de fotos y GPS
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere expertise en criptografía

### 19.7. ADR-RD-UC08-007: UMA15Integration y UMA16Integration como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** UC08 debe integrarse bidireccionalmente con UMA-15 (perfil integral) y UMA-16 (visibilidad).
- **Decisión**: Modelar UMA15Integration y UMA16Integration como controls separados con responsabilidad exclusiva de integración bidireccional.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Integración bidireccional clara
  - ✅ Fácil evolución independiente
  - ⚠️ Dos controls que mantener
  - ⚠️ Requiere coordinación entre ellos
  - ⚠️ Necesita manejo de fallbacks

### 19.8. ADR-RD-UC08-008: ThumbnailGenerator como Control Dedicado para Procesamiento de Miniaturas

- **Estado**: ✅ Accepted
- **Contexto:** La generación de miniaturas es un proceso intensivo que requiere división en 3 tamaños para optimización de visualización.
- **Decisión**: Modelar ThumbnailGenerator como control separado con responsabilidad exclusiva de generación de miniaturas.
- **Consecuencias**:
  - ✅ Control de uso de memoria
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Requiere CDNManager
  - ⚠️ Complejidad de manejo de múltiples tamaños
  - ⚠️ Necesita monitoring de generación

### 19.9. ADR-RD-UC08-009: HashCalculator como Control Dedicado para Detección de Duplicadas

- **Estado**: ✅ Accepted
- **Contexto:** La detección de fotos duplicadas requiere cálculo de hash perceptual y comparación con fotos existentes.
- **Decisión**: Modelar HashCalculator como control separado con responsabilidad exclusiva de cálculo de hash perceptual.
- **Consecuencias**:
  - ✅ Detección de duplicadas
  - ✅ Reducción de storage
  - ✅ Mejor experiencia de usuario
  - ⚠️ Overhead de cálculo de hash
  - ⚠️ Posibles falsos positivos/negativos
  - ⚠️ Requiere threshold configurable

### 19.10. ADR-RD-UC08-010: CDNManager y S3Manager como Controls Dedicados para Almacenamiento

- **Estado**: ✅ Accepted
- **Contexto:** El almacenamiento de fotos y miniaturas requiere integración con CDN para distribución global y S3 para almacenamiento inmutable.
- **Decisión**: Modelar CDNManager y S3Manager como controls separados con responsabilidad exclusiva de almacenamiento y distribución.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Fácil evolución independiente
  - ✅ Reutilización en otros UCs
  - ⚠️ Dos controls que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita manejo de fallbacks

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-UC08-001** | FotoCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-UC08-002** | CDN no disponible | 3 | 4 | 12 | Circuit breaker + fallback a S3 directo | Integration Lead |
| **RISK-RD-UC08-003** | S3 no disponible | 2 | 5 | 10 | Circuit breaker + fallback a queue local | SRE Lead |
| **RISK-RD-UC08-004** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-RD-UC08-005** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-RD-UC08-006** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-RD-UC08-007** | Versionado falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de versionado + monitoring | DBA Lead |
| **RISK-RD-UC08-008** | Fotos se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-RD-UC08-009** | GPS se filtra | 2 | 4 | 8 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-RD-UC08-010** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-RD-UC08-011** | Pérdida de progreso en generación de miniaturas | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-RD-UC08-012** | Performance degradation por foto grande | 3 | 3 | 9 | Streaming + chunking + batch processing | Data Architect |
| **RISK-RD-UC08-013** | Resolución manual no se completa en 24h | 3 | 3 | 9 | Escalado automático + alertas | Operations Lead |
| **RISK-RD-UC08-014** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-RD-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Coord** | `:Coord` | Actor lifeline |
| **Vet** | `:Vet` | Actor lifeline |
| **Prop** | `:Prop` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API** | `:API` | Boundary lifeline |
| **FileParser** | `:FileParser` | Boundary lifeline |
| **MetadataExtractor** | `:MetadataExtractor` | Boundary lifeline |
| **ThumbnailGenerator** | `:ThumbnailGenerator` | Boundary lifeline |
| **HashCalculator** | `:HashCalculator` | Boundary lifeline |
| **CDN_IF** | `:CDN_IF` | Boundary lifeline |
| **S3_IF** | `:S3_IF` | Boundary lifeline |
| **UMA15_IF** | `:UMA15_IF` | Boundary lifeline |
| **UMA16_IF** | `:UMA16_IF` | Boundary lifeline |
| **SHUGO_IF** | `:SHUGO_IF` | Boundary lifeline |
| **KIZUSHI_IF** | `:KIZUSHI_IF` | Boundary lifeline |
| **HITO_IF** | `:HITO_IF` | Boundary lifeline |
| **NOTIFY_IF** | `:NOTIFY_IF` | Boundary lifeline |
| **FotoCoord** | `:FotoCoord` | Control lifeline |
| **AuthVal** | `:AuthVal` | Control lifeline |
| **AuthzVal** | `:AuthzVal` | Control lifeline |
| **FileVal** | `:FileVal` | Control lifeline |
| **MetaVal** | `:MetaVal` | Control lifeline |
| **SizeVal** | `:SizeVal` | Control lifeline |
| **CheckCalc** | `:CheckCalc` | Control lifeline |
| **EXIFExt** | `:EXIFExt` | Control lifeline |
| **MetaSan** | `:MetaSan` | Control lifeline |
| **PhotoEnc** | `:PhotoEnc` | Control lifeline |
| **GPSEnc** | `:GPSEnc` | Control lifeline |
| **ConsVal** | `:ConsVal` | Control lifeline |
| **ThumbGen** | `:ThumbGen` | Control lifeline |
| **HashCalc** | `:HashCalc` | Control lifeline |
| **DupDet** | `:DupDet` | Control lifeline |
| **PhotoAssoc** | `:PhotoAssoc` | Control lifeline |
| **VisApp** | `:VisApp` | Control lifeline |
| **PersistMgr** | `:PersistMgr` | Control lifeline |
| **AuditMgr** | `:AuditMgr` | Control lifeline |
| **EventPub** | `:EventPub` | Control lifeline |
| **SealMgr** | `:SealMgr` | Control lifeline |
| **CDNMgr** | `:CDNMgr` | Control lifeline |
| **S3Mgr** | `:S3Mgr` | Control lifeline |
| **NotifSvc** | `:NotifSvc` | Control lifeline |
| **UMA15Int** | `:UMA15Int` | Control lifeline |
| **UMA16Int** | `:UMA16Int` | Control lifeline |
| **VerMgr** | `:VerMgr` | Control lifeline |
| **DelMgr** | `:DelMgr` | Control lifeline |
| **FallbackMgr** | `:FallbackMgr` | Control lifeline |
| **Foto** | `:Foto` | Entity lifeline |
| **FotoVer** | `:FotoVer` | Entity lifeline |
| **FotoMin** | `:FotoMin` | Entity lifeline |
| **FotoTag** | `:FotoTag` | Entity lifeline |
| **Consent** | `:Consent` | Entity lifeline |
| **FotoElim** | `:FotoElim` | Entity lifeline |
| **Archivo** | `:Archivo` | Entity lifeline |
| **Metadata** | `:Metadata` | Entity lifeline |
| **Ubicacion** | `:Ubicacion` | Entity lifeline |
| **SHUGO** | `:SHUGO` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |
| **UMA15** | `:UMA15` | System lifeline |
| **UMA16** | `:UMA16` | System lifeline |
| **S3** | `:S3` | System lifeline |
| **CDN** | `:CDN` | System lifeline |
| **Camera** | `:Camera` | System lifeline |
| **EXIF** | `:EXIF` | System lifeline |
| **HashP** | `:HashP` | System lifeline |
| **Kafka** | `:Kafka` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Coord | WebForm | `solicitarSubida(archivo, equinoId)` | Sync |
| WebForm | API | `POST /v1/fotos` | Sync |
| API | FotoCoord | `subirFoto(command, actor)` | Sync |
| FotoCoord | AuthVal | `validateToken(token)` | Sync |
| AuthVal | SHUGO | `introspectToken(token)` | Sync |
| SHUGO | AuthVal | `return Claims` | Reply |
| AuthVal | FotoCoord | `return Result<Claims>` | Reply |
| FotoCoord | AuthzVal | `checkPermission(claims, action)` | Sync |
| AuthzVal | SHUGO | `evaluatePolicies(claims)` | Sync |
| SHUGO | AuthzVal | `return Decision` | Reply |
| AuthzVal | FotoCoord | `return Result<boolean>` | Reply |
| FotoCoord | FileVal | `validateFile(archivo)` | Sync |
| FileVal | FileParser | `parse(archivo)` | Sync |
| FileParser | Camera | `read(archivo)` | Sync |
| Camera | FileParser | `return datos crudos` | Reply |
| FileParser | FileVal | `return datos parseados` | Reply |
| FileVal | FotoCoord | `return Result<ArchivoFoto>` | Reply |
| FotoCoord | EXIFExt | `extractMetadata(archivo)` | Sync |
| EXIFExt | MetadataExtractor | `extract(archivo)` | Sync |
| MetadataExtractor | EXIF | `parseEXIF(archivo)` | Sync |
| EXIF | MetadataExtractor | `return MetadataEXIF` | Reply |
| MetadataExtractor | EXIFExt | `return MetadataEXIF` | Reply |
| EXIFExt | FotoCoord | `return Result<MetadataEXIF>` | Reply |
| FotoCoord | MetaSan | `sanitizeMetadata(metadata)` | Sync |
| MetaSan | FotoCoord | `return Result<MetadataEXIF>` | Reply |
| FotoCoord | PhotoEnc | `encryptPhoto(archivo)` | Sync |
| PhotoEnc | FotoCoord | `return Result<ArchivoFoto>` | Reply |
| FotoCoord | S3Mgr | `storePhoto(archivo)` | Sync |
| S3Mgr | S3 | `upload(archivo)` | Sync |
| S3 | S3Mgr | `return confirmation` | Reply |
| S3Mgr | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | ThumbGen | `generateThumbnails(archivo)` | Sync |
| ThumbGen | ThumbnailGenerator | `generate(archivo)` | Sync |
| ThumbnailGenerator | ThumbGen | `return FotoMiniatura[]` | Reply |
| ThumbGen | FotoCoord | `return Result<FotoMiniatura[]>` | Reply |
| FotoCoord | CDNMgr | `storeThumbnails(miniaturas)` | Sync |
| CDNMgr | CDN | `upload(miniaturas)` | Sync |
| CDN | CDNMgr | `return confirmation` | Reply |
| CDNMgr | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | HashCalc | `calculateHash(archivo)` | Sync |
| HashCalc | HashCalculator | `calculate(archivo)` | Sync |
| HashCalculator | HashP | `calculateHash(archivo)` | Sync |
| HashP | HashCalculator | `return HashPerceptual` | Reply |
| HashCalculator | HashCalc | `return HashPerceptual` | Reply |
| HashCalc | FotoCoord | `return Result<HashPerceptual>` | Reply |
| FotoCoord | DupDet | `detectDuplicates(hash)` | Sync |
| DupDet | HashCalculator | `compareHashes(hash)` | Sync |
| HashCalculator | DupDet | `return Foto[]` | Reply |
| DupDet | FotoCoord | `return Result<Foto[]>` | Reply |
| FotoCoord | PhotoAssoc | `associatePhoto(foto, equinoId)` | Sync |
| PhotoAssoc | HITO | `validateRelation(actor, equinoId)` | Sync |
| HITO | PhotoAssoc | `return Result<boolean>` | Reply |
| PhotoAssoc | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | VisApp | `applyVisibility(foto, visibilidad)` | Sync |
| VisApp | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | PersistMgr | `persistData(foto)` | Sync |
| PersistMgr | Foto | `save()` | Sync |
| Foto | PersistMgr | `return Foto` | Reply |
| PersistMgr | FotoMin | `save()` | Sync |
| FotoMin | PersistMgr | `return FotoMiniatura[]` | Reply |
| PersistMgr | FotoTag | `save()` | Sync |
| FotoTag | PersistMgr | `return FotoTag[]` | Reply |
| PersistMgr | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | AuditMgr | `logAuditEntry(actor, action, resource)` | Sync |
| AuditMgr | KIZUSHI | `logAudit(entry)` | Sync |
| KIZUSHI | AuditMgr | `return confirmation` | Reply |
| AuditMgr | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | EventPub | `publishEvents(events)` | Sync |
| EventPub | Kafka | `publish(topic, key, value)` | Async |
| Kafka | EventPub | `return ack` | Async |
| EventPub | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | SealMgr | `sealEvents(events)` | Sync |
| SealMgr | KIZUSHI | `getTimestamp()` | Sync |
| KIZUSHI | SealMgr | `return Timestamp` | Reply |
| SealMgr | KIZUSHI | `storeInWORM(archive)` | Sync |
| KIZUSHI | SealMgr | `return ltv_archive_ref` | Reply |
| SealMgr | FotoCoord | `return Result<LTVArchive>` | Reply |
| FotoCoord | NotifSvc | `notifyStakeholders(foto)` | Sync |
| NotifSvc | NOTIFY | `notifyActor()` | Async |
| NOTIFY | NotifSvc | `return ack` | Async |
| NotifSvc | UMA15 | `notifyProfileUpdate()` | Async |
| UMA15 | NotifSvc | `return ack` | Async |
| NotifSvc | UMA16 | `notifyVisibilityChange()` | Async |
| UMA16 | NotifSvc | `return ack` | Async |
| NotifSvc | FotoCoord | `return Result<void>` | Reply |
| FotoCoord | API | `return FotoResponse` | Sync |
| API | WebForm | `return 201 + foto details` | Sync |
| WebForm | Coord | `showConfirmation("Foto subida exitosamente")` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **F-001** | par | Almacenamiento en paralelo | S3Mgr, CDNMgr |
| **F-002** | par | Sellado criptográfico en paralelo | SealMgr |
| **F-003** | par | Notificaciones en paralelo | NotifSvc, NOTIFY, UMA15, UMA16 |
| **F-004** | par | Generación de miniaturas en paralelo | ThumbGen |
| **F-005** | par | Eventos de dominio en paralelo | EventPub |
| **F-006** | alt | CDN disponible / no disponible | CDNMgr, FallbackMgr |
| **F-007** | alt | S3 disponible / no disponible | S3Mgr, FallbackMgr |
| **F-008** | alt | KIZUSHI disponible / no disponible | SealMgr, FallbackMgr |
| **F-009** | alt | GPS presente / no presente | EXIFExt, GPSEnc, MetaSan |
| **F-010** | alt | Consentimiento otorgado / no otorgado | ConsVal, GPSEnc, MetaSan |
| **F-011** | alt | Duplicadas detectadas / no detectadas | DupDet, NotifSvc |
| **F-012** | alt | Permisos válidos / inválidos | AuthzVal |
| **F-013** | alt | Token válido / inválido | AuthVal |
| **F-014** | alt | Relación válida / inválida | PhotoAssoc |
| **F-015** | alt | Formato válido / inválido | FileVal |
| **F-016** | alt | Tamaño válido / inválido | SizeVal |
| **F-017** | loop | Para cada miniatura | ThumbGen |
| **F-018** | loop | Para cada reintento | FallbackMgr |
| **F-019** | break | Error de BD | PersistMgr |
| **F-020** | break | Error de autenticación | AuthVal |
| **F-021** | break | Error de autorización | AuthzVal |
| **F-022** | break | Error de validación | FileVal, MetaVal, SizeVal |
| **F-023** | break | Error de archivo | FileParser |
| **F-024** | break | Error de metadata | MetadataExtractor |
| **F-025** | break | Error de cifrado | PhotoEnc, GPSEnc |
| **F-026** | critical | Transacción ACID | PersistMgr |
| **F-027** | opt | Notificación a UMA-15 | UMA15Int |
| **F-028** | opt | Notificación a UMA-16 | UMA16Int |
| **F-029** | opt | Versionado | VerMgr |
| **F-030** | opt | Eliminación | DelMgr |
| **F-031** | opt | Cambio de visibilidad | VisApp |
| **F-032** | opt | Etiquetado | FotoTag |
| **F-033** | opt | Ordenamiento | Foto |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-08) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | Flujos de control |
| `04_Initial_Domain_Model.md` (UMA-08) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-08) | Estados gestionados |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | Integración bidireccional |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en SealingManager |
| `10_Privacy_Framework.md` | Privacidad en fotos y GPS |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

### 22.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Architecture Validation** | ArchUnit, jqassistant | Validación de reglas BCE |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest, WireMock | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Robustness Diagram con 14 Boundaries, 28 Controls, 9 Entities, 14 Value Objects, 13 actores, reglas BCE validadas, 3 matrices de trazabilidad, 8 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias/éticas, 10 ADRs y 15 riesgos |

---

## 24. Anexos

- **Anexo A:** Diagrama de Robustez en PlantUML (source code)
- **Anexo B:** Matriz de Componentes vs. Requisitos (CSV)
- **Anexo C:** Matriz de Componentes vs. Actividades (CSV)
- **Anexo D:** Matriz de Componentes vs. Estados (CSV)
- **Anexo E:** Reglas BCE Validation Script (ArchUnit)
- **Anexo F:** Component Catalog (JSON)
- **Anexo G:** Jacobson's BCE Original Paper
- **Anexo H:** ICONIX Process Documentation
- **Anexo I:** GRASP Patterns Reference
- **Anexo J:** SOLID Principles Reference
- **Anexo K:** UML 2.5 Specification
- **Anexo L:** Domain-Driven Design Reference
- **Anexo M:** ISO 11784/11785 Standard
- **Anexo N:** UELN Standard (WAHO)
- **Anexo O:** SENASA Resolución 211/2019
- **Anexo P:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Q:** GDPR Art. 25 - Privacy by Design
- **Anexo R:** GDPR - Protección de Datos
- **Anexo S:** ISO 27001 - Gestión de Seguridad
- **Anexo T:** SOC 2 Type II - Controles de Seguridad
- **Anexo U:** EXIF 3.0 Specification
- **Anexo V:** Lista de Formatos de Foto Soportados
- **Anexo W:** Ejemplos de Metadata EXIF
- **Anexo X:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo Y:** Configuración de CDN
- **Anexo Z:** Procedimiento de Sanitización de Metadata
- **Anexo AA:** Procedimiento de Versionado de Fotos
- **Anexo AB:** Procedimiento de Eliminación Segura
- **Anexo AC:** Procedimiento de Cambio de Visibilidad
- **Anexo AD:** Procedimiento de Consentimiento de Geolocalización
- **Anexo AE:** Procedimiento de Detección de Duplicadas

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño de la gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-08. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>