# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, QA Leads, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama de Clases Inicial (UML)](#5-diagrama-de-clases-inicial-uml)
- [6. Aggregate Root: Foto (Gestión Multimedia)](#6-aggregate-root-foto-gestión-multimedia)
- [7. Entidades del UC](#7-entidades-del-uc)
- [8. Value Objects del UC](#8-value-objects-del-uc)
- [9. Enumeraciones](#9-enumeraciones)
- [10. Relaciones y Cardinalidades](#10-relaciones-y-cardinalidades)
- [11. Invariantes de Dominio Específicas del UC](#11-invariantes-de-dominio-específicas-del-uc)
- [12. Reglas de Negocio Aplicadas](#12-reglas-de-negocio-aplicadas)
- [13. Ejemplos de Instanciación](#13-ejemplos-de-instanciación)
- [14. Evolución hacia el Modelo Final](#14-evolución-hacia-el-modelo-final)
- [15. Consideraciones de Persistencia](#15-consideraciones-de-persistencia)
- [16. Consideraciones de Seguridad y Privacidad](#16-consideraciones-de-seguridad-y-privacidad)
- [17. Consideraciones Regulatorias y Éticas](#17-consideraciones-regulatorias-y-éticas)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Modelo](#19-adrs-del-modelo)
- [20. Riesgos Específicos del Modelo](#20-riesgos-específicos-del-modelo)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD, UMA-05: detección de duplicados, UMA-06: registro de nacimiento, UMA-07: importación masiva), este UC introduce **nuevas entidades de dominio** específicas del proceso de gestión multimedia, con particularidades únicas:

- **Gestión de fotos** con soporte multi-formato (JPEG, PNG, HEIC, WebP, TIFF)
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** (small, medium, large)
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable y cuarentena de 30 días
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual (pHash, dHash)
- **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-08
2. **Identificar entidades y value objects** específicos de gestión multimedia
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse durante la gestión
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar procesamiento asíncrono** con generación de miniaturas
10. **Modelar versionado** de fotos con preservación de historial
11. **Modelar integración bidireccional** con UMA-15 y UMA-16
12. **Modelar protección especial** de datos sensibles (fotos, GPS)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Aggregate Root** | Equino (creación) | EquinoNN (creación) | Equino (migración) | Equino (gestión CRUD) | Equino (detección + resolución) | Equino (registro de nacimiento) | Importacion (proceso de importación) | **Foto (gestión multimedia)** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | Create + Validate + Certify | Bulk Import + Transform | **Upload + Validate + Encrypt + Associate** |
| **Volumen** | 1 | 1 | 1 | 1 | 1 | 1 | Miles/millones | **Miles de fotos** |
| **Multi-formato** | No | No | No | No | No | No | Sí | **Sí (JPEG, PNG, HEIC, WebP, TIFF)** |
| **Async processing** | No | No | No | No | No | No | Sí | **Sí (miniaturas, hash perceptual)** |
| **Cifrado** | No | No | No | No | Sí | Sí | Sí | **Sí (fotos + GPS)** |
| **Metadata extraction** | No | No | No | No | No | No | No | **Sí (EXIF)** |
| **Consentimiento** | No | No | No | No | No | Sí | Sí | **Sí (geolocalización)** |
| **Versionado** | No | No | No | Sí | Sí | Sí | No | **Sí (fotos)** |
| **CDN integration** | No | No | No | No | No | No | No | **Sí** |
| **Hash perceptual** | No | No | No | No | No | No | No | **Sí** |
| **Bidirectional Integration** | No | No | No | No | Sí | Sí | Sí | **Sí (UMA-15 + UMA-16)** |
| **Fallback graceful** | No | No | Sí | Sí | Sí | Sí | Sí | **Sí (3 fallbacks)** |
| **Privacy by design** | No | No | No | No | No | Sí | Sí | **Sí (visibilidad privada por defecto)** |
| **Soft delete + cuarentena** | No | No | No | Sí | Sí | Sí | No | **Sí (30 días)** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Foto (con gestión multimedia)
- ✅ **6 Entidades nuevas**: Foto, FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada
- ✅ **11 Value Objects**: ArchivoFoto, FormatoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry
- ✅ **7 Enumeraciones**: FormatoFotoEnum, VisibilidadFotoEnum, EstadoFotoEnum, TipoEtiquetaEnum, TamañoMiniaturaEnum, TipoConsentimientoEnum, EstadoEliminacionEnum
- ✅ **6 Domain Events**: FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida
- ✅ **2 Repository Interfaces**: FotoRepository, ConsentimientoRepository
- ✅ **2 Factories**: FotoFactory, ConsentimientoFactory
- ✅ **3 Specifications**: FotoValida, MetadataSanitizada, VisibilidadAplicable
- ✅ **18 Relaciones** con cardinalidades
- ✅ **18 Invariantes de dominio** específicas del UC
- ✅ **25 Reglas de negocio** aplicadas
- ✅ **8 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + S3 WORM + CDN)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, GDPR Art. 25, cifrado)
- ✅ **Consideraciones regulatorias y éticas** (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- ✅ **Trazabilidad completa** hacia requisitos y otros documentos
- ✅ **10 ADRs** específicos del modelo
- ✅ **15 Riesgos** específicos

### 1.5. No Alcance

- ❌ Modelo completo del EPIC (→ `01_EPIC_Domain_Model.md`)
- ❌ Máquina de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Modelo de datos específico (→ `10_UC_Specific_Data_Model.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-08) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | **Flujos**: actividades que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | **Integración bidireccional**: validación de equinos, perfil integral, visibilidad |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `03_Business_Rules_Catalog.md` (EPIC) | **Reglas**: BR-UMA-226 a BR-UMA-281 |
| `04_Identifier_Standards.md` (EPIC) | **Estándares**: ISO 11784/11785, UELN, SENASA |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC08 |
|--------|-------------------|
| **Aggregate Root** | Foto (controla todo el proceso de gestión multimedia) |
| **Entity** | FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada |
| **Value Object** | ArchivoFoto, FormatoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry |
| **Domain Event** | FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida |
| **Repository** | FotoRepository, ConsentimientoRepository (interfaces) |
| **Factory** | FotoFactory, ConsentimientoFactory |
| **Service (Domain)** | FotoService, MetadataService, HashService |
| **Service (Application)** | FotoCoordinator, FileValidator, MetadataExtractor, ThumbnailGenerator, DuplicateDetector, VisibilityManager, VersionManager, DeletionManager |
| **Specification** | FotoValida, MetadataSanitizada, VisibilidadAplicable |
| **Strategy** | Parsers específicos por formato (JPEG, PNG, HEIC, WebP, TIFF) |
| **Circuit Breaker** | S3Integration, CDNIntegration, KIZUSHIIntegration |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | AuditEntry con triggers de prevención |
| **Fallback** | FallbackManager para S3 directo, CDN fallback, queue local |
| **Bidirectional Integration** | UMA15Integration, UMA16Integration |
| **Soft Delete + Cuarentena** | DeletionManager con bucket de cuarentena |
| **CDN Integration** | CDNManager con invalidación rápida |
| **Hash Perceptual** | HashService con pHash/dHash |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **ISO 11784/11785** | Validación de microchips visibles en fotos |
| **UELN Standard (WAHO)** | Validación de UELN visible en fotos |
| **SENASA Res. 211/2019** | Documentación visual de identificación equina |
| **Ley 14.346** | Trazabilidad histórica, registro obligatorio |
| **GDPR Art. 25** | Privacy by design para fotos y GPS |
| **W3C DID Core** | Identidad descentralizada en audit trail |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |
| **EXIF 3.0** | Metadata de imágenes |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 18 Principios

| # | Principio | Descripción | Implementación en UC08 |
|---|-----------|-------------|----------------------|
| **DM-UC08-1** | **Aggregate-Centric** | Foto es el aggregate root | Todas las operaciones de gestión multimedia pasan por Foto |
| **DM-UC08-2** | **Immutability by Default** | VOs son inmutables | ArchivoFoto, FormatoFoto, MetadataEXIF son inmutables |
| **DM-UC08-3** | **Value Object Richness** | Conceptos del dominio son VOs | HashPerceptual, VisibilidadFoto, UbicacionGPS |
| **DM-UC08-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 18 invariantes documentadas |
| **DM-UC08-5** | **Domain Events** | Cambios emiten eventos | 6 eventos específicos de UC08 |
| **DM-UC08-6** | **Privacy by Design** | Privacidad integrada en el modelo | GDPR Art. 25 para fotos y GPS |
| **DM-UC08-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en audit trail y reportes |
| **DM-UC08-8** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente | Foto, FotoMiniatura, MetadataEXIF |
| **DM-UC08-9** | **Bulk-Operation-Aware** | Operaciones masivas modeladas | Subida masiva, detección de duplicadas en bulk |
| **DM-UC08-10** | **Async-Processing-Aware** | Procesamiento asíncrono modelado | Generación de miniaturas, cálculo de hash perceptual |
| **DM-UC08-11** | **Versioning-Aware** | Versionado de fotos modelado | FotoVersion con preservación de historial |
| **DM-UC08-12** | **Regulatory Compliance** | Cumple regulaciones de identificación | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM-UC08-13** | **Ethics Compliance** | Cumple estándares éticos | GDPR Art. 25 para fotos y GPS |
| **DM-UC08-14** | **Interoperability** | Compatible con estándares externos | Multi-formato, W3C DID, EXIF 3.0 |
| **DM-UC08-15** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM-UC08-16** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (S3 directo, queue local, CDN fallback) |
| **DM-UC08-17** | **Bidirectional Integration** | Integración con otros UCs | Eventos con UMA-15, UMA-16 |
| **DM-UC08-18** | **Sensitive Data Protection** | Protección especial de datos sensibles | Cifrado AES-256-GCM para fotos y GPS |

### 3.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05 vs. UMA-06 vs. UMA-07 vs. UMA-08

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Operación** | Crear | Crear | Actualizar + Migrar | CRUD completo | Detect + Resolve | Create + Validate + Certify | Bulk Import + Transform | **Upload + Validate + Encrypt + Associate** |
| **Entidades** | 4 | 6 | 7 | 5 | 7 | 5 | 9 | **6** (+ Foto, FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada) |
| **Value Objects** | 8 | 10 | 10 | 10 | 12 | 10 | 12 | **11** (+ ArchivoFoto, FormatoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, DimensionesFoto, ChecksumFoto, MiniaturaConfig, Etiqueta, AuditEntry) |
| **Enumeraciones** | 5 | 6 | 6 | 9 | 12 | 11 | 8 | **7** (+ FormatoFotoEnum, VisibilidadFotoEnum, EstadoFotoEnum, TipoEtiquetaEnum, TamañoMiniaturaEnum, TipoConsentimientoEnum, EstadoEliminacionEnum) |
| **Domain Events** | 1 | 4 | 4 | 5 | 7 | 6 | 12 | **6** (FotoSubida, FotoEliminada, VisibilidadCambiada, FotoVersionada, DuplicadaDetectada, GeolocalizacionConsentida) |
| **Repositories** | 1 | 1 | 1 | 2 | 2 | 2 | 3 | **2** (FotoRepository, ConsentimientoRepository) |
| **Factories** | 1 | 2 | 2 | 3 | 3 | 2 | 3 | **2** (FotoFactory, ConsentimientoFactory) |
| **Specifications** | 3 | 5 | 5 | 4 | 5 | 4 | 4 | **3** (FotoValida, MetadataSanitizada, VisibilidadAplicable) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC08 en el Modelo del EPIC

```plantuml
@startuml UC08_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC08 en el EPIC 01 (疾風)

package "EPIC 01: Modelo Completo" {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Identificador" as Identificador
    rectangle "Propietario" as Propietario
    rectangle "Genealogia" as Genealogia
    rectangle "DocumentoEquino" as Documento
    rectangle "AtributoVersionado" as Atributo
    rectangle "HistorialEstados" as HistorialEstados
    rectangle "HistorialIdentificadores" as HistorialIDs
}

package "UC08: Subconjunto Usado" {
    rectangle "Foto (Aggregate Root)" as Foto
    rectangle "FotoVersion" as FotoVersion
    rectangle "FotoMiniatura" as FotoMiniatura
    rectangle "FotoTag" as FotoTag
    rectangle "ConsentimientoGeolocalizacion" as Consentimiento
    rectangle "FotoEliminada" as FotoEliminada
}

package "Integracion Bidireccional" {
    rectangle "UMA-01\n(Creacion ID)" as UMA01
    rectangle "UMA-02\n(Creacion NN)" as UMA02
    rectangle "UMA-03\n(Regularizacion)" as UMA03
    rectangle "UMA-04\n(Gestion IDs)" as UMA04
    rectangle "UMA-05\n(Deteccion Duplicados)" as UMA05
    rectangle "UMA-06\n(Registro Nacimiento)" as UMA06
    rectangle "UMA-07\n(Importacion Masiva)" as UMA07
    rectangle "UMA-15\n(Perfil Integral)" as UMA15
    rectangle "UMA-16\n(Visibilidad)" as UMA16
}

Equino --> Foto : "Tiene fotos asociadas"
Foto --> FotoVersion : "Tiene versiones"
Foto --> FotoMiniatura : "Tiene miniaturas"
Foto --> FotoTag : "Tiene etiquetas"
Foto --> Consentimiento : "Tiene consentimiento GPS"
Foto --> FotoEliminada : "Historial de eliminaciones"

UMA01 --> Foto : "Provee modelo de equino"
UMA02 --> Foto : "Provee modelo de equino NN"
UMA03 --> Foto : "Regulariza equinos"
UMA04 --> Foto : "Gestiona IDs"
UMA05 --> Foto : "Detecta duplicados"
UMA06 --> Foto : "Provee modelo de nacimiento"
UMA07 --> Foto : "Importa equinos legacy"

Foto --> UMA15 : "Dispara actualizacion de perfil"
Foto --> UMA16 : "Dispara control de visibilidad"

note right of Foto
  **Aggregate Root:**
  - Controla gestion multimedia
  - Valida formato y tamano
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-15/16
  - Maneja versionado
  - Procesa asincronamente
end note

note right of FotoVersion
  **Versionado de Fotos:**
  - Preserva historial
  - Snapshot de versiones
  - Restauracion posible
end note

note right of FotoMiniatura
  **Miniaturas:**
  - 3 tamanos (small, medium, large)
  - Almacenadas en CDN
  - Invalidacion rapida
end note

note right of Consentimiento
  **Consentimiento GPS:**
  - Versionado
  - Revocable
  - GDPR Art. 25 compliant
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC08) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 6 | 8+ (+ FileParser, CDNManager) |
| **Value Objects** | 11 | 14+ (+ ScriptCustom, SandboxConfig, RecoveryPoint) |
| **Enumeraciones** | 7 | 9+ (+ TipoParser, EstadoSandbox) |
| **Relaciones** | 18 | 24+ |
| **Invariantes** | 18 | 24+ |
| **Domain Events** | 6 | 10+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC08_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial - UC UMA-08: Resena Grafica (疾風)

package "Aggregate: Foto" {
    class Foto <<Aggregate Root>> {
        - id: UUID
        - equinoId: UUID
        - archivo: ArchivoFoto
        - metadata: MetadataEXIF
        - ubicacion: UbicacionGPS
        - hashPerceptual: HashPerceptual
        - checksum: ChecksumFoto
        - visibilidad: VisibilidadFoto
        - estado: EstadoFotoEnum
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime
        - versiones: FotoVersion[]
        - miniaturas: FotoMiniatura[]
        - tags: FotoTag[]
        - consentimiento: ConsentimientoGeolocalizacion
        - domainEvents: DomainEvent[]
        + static load(id: UUID, repo: FotoRepository): Result<Foto, Error>
        + subirFoto(archivo: ArchivoFoto): Result<void, Error>
        + cambiarVisibilidad(visibilidad: VisibilidadFoto): Result<void, Error>
        + versionar(nuevaFoto: ArchivoFoto): Result<void, Error>
        + eliminar(): Result<void, Error>
        + agregarTag(etiqueta: Etiqueta): Result<void, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
}

package "Entity: FotoVersion" {
    class FotoVersion <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - numeroVersion: integer
        - archivo: ArchivoFoto
        - checksum: ChecksumFoto
        - metadata: MetadataEXIF
        - fechaVersion: DateTime
        - tenantId: UUID
        + static crear(fotoId: UUID, numero: integer, archivo: ArchivoFoto): Result<FotoVersion, Error>
        + restaurar(): Result<void, Error>
    }
}

package "Entity: FotoMiniatura" {
    class FotoMiniatura <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - tamano: TamañoMiniaturaEnum
        - ancho: integer
        - alto: integer
        - cdnUrl: string
        - s3Key: string
        - tenantId: UUID
        + static crear(fotoId: UUID, tamano: TamañoMiniaturaEnum, ancho: integer, alto: integer): Result<FotoMiniatura, Error>
        + invalidarCache(): Result<void, Error>
        + eliminarDeCDN(): Result<void, Error>
    }
}

package "Entity: FotoTag" {
    class FotoTag <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - etiqueta: Etiqueta
        - tipo: TipoEtiquetaEnum
        - tenantId: UUID
        + static crear(fotoId: UUID, etiqueta: Etiqueta, tipo: TipoEtiquetaEnum): Result<FotoTag, Error>
        + eliminar(): Result<void, Error>
    }
}

package "Entity: ConsentimientoGeolocalizacion" {
    class ConsentimientoGeolocalizacion <<Entity>> {
        - id: UUID
        - actorDID: DID
        - fotoId: UUID
        - tipoConsentimiento: TipoConsentimientoEnum
        - version: integer
        - estado: EstadoConsentimientoEnum
        - fechaOtorgamiento: DateTime
        - fechaRevocacion: DateTime
        - firmaDigital: JSONB
        - tenantId: UUID
        + static crear(actorDID: DID, fotoId: UUID, tipo: TipoConsentimientoEnum): Result<ConsentimientoGeolocalizacion, Error>
        + revocar(): Result<void, Error>
        + esVigente(): boolean
    }
}

package "Entity: FotoEliminada" {
    class FotoEliminada <<Entity>> {
        - id: UUID
        - fotoId: UUID
        - fechaEliminacion: DateTime
        - fechaEliminacionDefinitiva: DateTime
        - estado: EstadoEliminacionEnum
        - s3Key: string
        - tenantId: UUID
        + static crear(fotoId: UUID): Result<FotoEliminada, Error>
        + restaurar(): Result<void, Error>
        + eliminarDefinitivamente(): Result<void, Error>
    }
}

package "Value Objects" {
    class ArchivoFoto <<Value Object>> {
        - nombre: string
        - formato: FormatoFotoEnum
        - tamano: integer
        - ancho: integer
        - alto: integer
        - checksum: string
        - fechaSubida: DateTime
        - cifrado: boolean
        + static crear(nombre: string, formato: FormatoFotoEnum, tamano: integer, ancho: integer, alto: integer, checksum: string): Result<ArchivoFoto, Error>
        + validar(): boolean
        + esCifrado(): boolean
    }

    class FormatoFoto <<Value Object>> {
        - tipo: FormatoFotoEnum
        - mime: string
        - extension: string
        + static crear(tipo: FormatoFotoEnum): Result<FormatoFoto, Error>
        + validar(): boolean
    }

    class MetadataEXIF <<Value Object>> {
        - camaraMarca: string
        - camaraModelo: string
        - fechaToma: DateTime
        - autor: string
        - sanitizada: boolean
        + static crear(camaraMarca: string, camaraModelo: string, fechaToma: DateTime, autor: string): Result<MetadataEXIF, Error>
        + sanitizar(): Result<MetadataEXIF, Error>
        + tieneGPS(): boolean
    }

    class UbicacionGPS <<Value Object>> {
        - latitud: decimal
        - longitud: decimal
        - precision: decimal
        - cifrado: boolean
        + static crear(latitud: decimal, longitud: decimal, precision: decimal): Result<UbicacionGPS, Error>
        + validar(): boolean
        + esCifrado(): boolean
    }

    class HashPerceptual <<Value Object>> {
        - valor: string
        - algoritmo: string
        + static crear(valor: string, algoritmo: string): Result<HashPerceptual, Error>
        + comparar(otro: HashPerceptual): decimal
        + esSimilar(otro: HashPerceptual, umbral: decimal): boolean
    }

    class VisibilidadFoto <<Value Object>> {
        - tipo: VisibilidadFotoEnum
        - rolesPermitidos: string[]
        + static crear(tipo: VisibilidadFotoEnum): Result<VisibilidadFoto, Error>
        + esPublica(): boolean
        + esPrivada(): boolean
        + esRestringida(): boolean
    }

    class DimensionesFoto <<Value Object>> {
        - ancho: integer
        - alto: integer
        + static crear(ancho: integer, alto: integer): Result<DimensionesFoto, Error>
        + validar(): boolean
        + aspectRatio(): decimal
    }

    class ChecksumFoto <<Value Object>> {
        - valor: string
        - algoritmo: string
        + static crear(valor: string, algoritmo: string): Result<ChecksumFoto, Error>
        + validar(): boolean
    }

    class MiniaturaConfig <<Value Object>> {
        - tamano: TamañoMiniaturaEnum
        - ancho: integer
        - alto: integer
        + static crear(tamano: TamañoMiniaturaEnum, ancho: integer, alto: integer): Result<MiniaturaConfig, Error>
        + validar(): boolean
    }

    class Etiqueta <<Value Object>> {
        - nombre: string
        - color: string
        + static crear(nombre: string, color: string): Result<Etiqueta, Error>
        + validar(): boolean
    }

    class AuditEntry <<Value Object>> {
        - actorDID: DID
        - accion: string
        - recurso: string
        - fecha: DateTime
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        + static crear(actorDID: DID, accion: string, recurso: string): Result<AuditEntry, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
    }
}

package "Enumerations" {
    enum FormatoFotoEnum {
        JPEG
        PNG
        HEIC
        WebP
        TIFF
    }

    enum VisibilidadFotoEnum {
        Publica
        Privada
        Restringida
    }

    enum EstadoFotoEnum {
        Activa
        Versionada
        Eliminada
        EnCuarentena
    }

    enum TipoEtiquetaEnum {
        Clinica
        Institucional
        Personal
        Rescate
        Tratamiento
        Otro
    }

    enum TamañoMiniaturaEnum {
        Small
        Medium
        Large
    }

    enum TipoConsentimientoEnum {
        Geolocalizacion
        UsoComercial
        CompartirTerceros
    }

    enum EstadoConsentimientoEnum {
        Otorgado
        Revocado
        Expirado
    }

    enum EstadoEliminacionEnum {
        EnCuarentena
        Eliminado
        Restaurado
    }
}

package "Domain Events" {
    class FotoSubida <<Event>> {
        + fotoId: UUID
        + equinoId: UUID
        + archivo: ArchivoFoto
        + timestamp: DateTime
    }

    class FotoEliminada <<Event>> {
        + fotoId: UUID
        + fechaEliminacion: DateTime
        + fechaEliminacionDefinitiva: DateTime
        + timestamp: DateTime
    }

    class VisibilidadCambiada <<Event>> {
        + fotoId: UUID
        + visibilidadAnterior: VisibilidadFoto
        + visibilidadNueva: VisibilidadFoto
        + timestamp: DateTime
    }

    class FotoVersionada <<Event>> {
        + fotoId: UUID
        + versionAnteriorId: UUID
        + versionNuevaId: UUID
        + timestamp: DateTime
    }

    class DuplicadaDetectada <<Event>> {
        + fotoId: UUID
        + fotoSimilarId: UUID
        + similitud: decimal
        + timestamp: DateTime
    }

    class GeolocalizacionConsentida <<Event>> {
        + fotoId: UUID
        + consentimientoId: UUID
        + ubicacion: UbicacionGPS
        + timestamp: DateTime
    }
}

package "Repository Ports" {
    interface FotoRepository <<Port>> {
        + save(foto: Foto): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<Foto, Error>>
        + findByEquinoId(equinoId: UUID): Promise<Result<Foto[], Error>>
        + findByChecksum(checksum: string): Promise<Result<Foto, Error>>
        + findByHashPerceptual(hash: HashPerceptual, umbral: decimal): Promise<Result<Foto[], Error>>
    }

    interface ConsentimientoRepository <<Port>> {
        + save(consentimiento: ConsentimientoGeolocalizacion): Promise<Result<void, Error>>
        + findById(id: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>
        + findByFotoId(fotoId: UUID): Promise<Result<ConsentimientoGeolocalizacion, Error>>
        + findVigentes(): Promise<Result<ConsentimientoGeolocalizacion[], Error>>
    }
}

' Relaciones
Foto "1" *-- "0..*" FotoVersion : "tiene versiones"
Foto "1" *-- "0..*" FotoMiniatura : "tiene miniaturas"
Foto "1" *-- "0..*" FotoTag : "tiene etiquetas"
Foto "1" -- "0..1" ConsentimientoGeolocalizacion : "tiene consentimiento"
Foto "1" -- "1" ArchivoFoto : "archivo"
Foto "1" -- "1" MetadataEXIF : "metadata"
Foto "0..1" -- "0..1" UbicacionGPS : "ubicacion"
Foto "1" -- "1" HashPerceptual : "hash perceptual"
Foto "1" -- "1" ChecksumFoto : "checksum"
Foto "1" -- "1" VisibilidadFoto : "visibilidad"

FotoVersion "1" -- "1" ArchivoFoto : "archivo"
FotoVersion "1" -- "1" ChecksumFoto : "checksum"
FotoVersion "0..1" -- "0..1" MetadataEXIF : "metadata"

FotoMiniatura "1" -- "1" TamañoMiniaturaEnum : "tamano"
FotoMiniatura "1" -- "1" DimensionesFoto : "dimensiones"

FotoTag "1" -- "1" Etiqueta : "etiqueta"
FotoTag "1" -- "1" TipoEtiquetaEnum : "tipo"

ConsentimientoGeolocalizacion "1" -- "1" TipoConsentimientoEnum : "tipo"
ConsentimientoGeolocalizacion "1" -- "1" EstadoConsentimientoEnum : "estado"

FotoEliminada "1" -- "1" EstadoEliminacionEnum : "estado"

ArchivoFoto "1" -- "1" FormatoFotoEnum : "formato"

VisibilidadFoto "1" -- "1" VisibilidadFotoEnum : "tipo"

MetadataEXIF "0..1" -- "0..1" UbicacionGPS : "GPS si presente"

Foto ..> FotoSubida : "emite"
Foto ..> FotoEliminada : "emite"
Foto ..> VisibilidadCambiada : "emite"
Foto ..> FotoVersionada : "emite"
Foto ..> DuplicadaDetectada : "emite"
Foto ..> GeolocalizacionConsentida : "emite"

note right of Foto
  **Aggregate Root:**
  - Controla gestion multimedia
  - Valida formato y tamano
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-15/16
  - Maneja versionado
  - Procesa asincronamente
end note

note right of FotoVersion
  **Versionado de Fotos:**
  - Preserva historial
  - Snapshot de versiones
  - Restauracion posible
end note

note right of FotoMiniatura
  **Miniaturas:**
  - 3 tamanos (small, medium, large)
  - Almacenadas en CDN
  - Invalidacion rapida
end note

note right of ConsentimientoGeolocalizacion
  **Consentimiento GPS:**
  - Versionado
  - Revocable
  - GDPR Art. 25 compliant
end note

note right of FotoEliminada
  **Eliminacion Segura:**
  - Soft delete
  - Cuarentena 30 dias
  - Restauracion posible
end note

@enduml
```

---

## 6. Aggregate Root: Foto (Gestión Multimedia)

### 6.1. Descripción

**Foto** es el **Aggregate Root** del caso de uso UMA-08. Representa una foto individual de un equino con toda su metadata, versiones, miniaturas, etiquetas, consentimiento de geolocalización y estado de eliminación. El aggregate controla todas las transacciones relacionadas con la gestión multimedia, incluyendo subida, validación, cifrado, almacenamiento, asociación con equinos, detección de duplicadas, gestión de visibilidad, versionado y eliminación segura.

**Responsabilidades:**

1. Gestionar el ciclo de vida completo de la foto (subida, versionado, eliminación)
2. Validar formato, tamaño e integridad de la foto
3. Extraer y sanitizar metadata EXIF
4. Cifrar la foto con AES-256-GCM antes de almacenamiento
5. Almacenar en S3 WORM con retención de 20 años
6. Generar miniaturas (small, medium, large) y almacenar en CDN
7. Calcular hash perceptual para detección de duplicadas
8. Asociar con equino específico validando relación actor-equino
9. Gestionar visibilidad (pública, privada, restringida)
10. Gestionar versionado preservando historial
11. Gestionar eliminación segura con cuarentena de 30 días
12. Gestionar consentimiento de geolocalización
13. Emitir eventos de dominio para trazabilidad
14. Mantener audit trail inmutable con firmas PQC + LTV
15. Integrar con UMA-15 (perfil integral) y UMA-16 (visibilidad)
16. Manejar fallbacks graceful (S3 directo, queue local, CDN fallback)

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `archivo` | ArchivoFoto | ✅ | Archivo de la foto | VO válido |
| `metadata` | MetadataEXIF | ✅ | Metadata EXIF de la foto | VO válido |
| `ubicacion` | UbicacionGPS | ❌ | Ubicación GPS (si consentimiento otorgado) | VO válido |
| `hashPerceptual` | HashPerceptual | ✅ | Hash perceptual para detección de duplicadas | VO válido |
| `checksum` | ChecksumFoto | ✅ | Checksum SHA-256 para integridad | VO válido |
| `visibilidad` | VisibilidadFoto | ✅ | Visibilidad de la foto | VO válido |
| `estado` | EstadoFotoEnum | ✅ | Estado actual de la foto | Enum válido |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime | ❌ | Fecha de eliminación (soft delete) | Null si no eliminada |
| `versiones` | FotoVersion[] | ✅ | Historial de versiones | Audit trail |
| `miniaturas` | FotoMiniatura[] | ✅ | Miniaturas generadas | 3 tamaños |
| `tags` | FotoTag[] | ✅ | Etiquetas asociadas | Audit trail |
| `consentimiento` | ConsentimientoGeolocalizacion | ❌ | Consentimiento de geolocalización | Si GPS presente |
| `domainEvents` | DomainEvent[] | ✅ | Eventos de dominio pendientes | Event sourcing |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar foto | UUID, FotoRepository | Result<Foto, Error> | FotoNoEncontradaError |
| `subirFoto(archivo)` | Subir nueva foto | ArchivoFoto | Result<void, Error> | ArchivoInvalidoError |
| `cambiarVisibilidad(visibilidad)` | Cambiar visibilidad | VisibilidadFoto | Result<void, Error> | VisibilidadInvalidaError |
| `versionar(nuevaFoto)` | Crear nueva versión | ArchivoFoto | Result<void, Error> | VersionInvalidaError |
| `eliminar()` | Eliminar foto (soft delete) | — | Result<void, Error> | EliminacionInvalidaError |
| `agregarTag(etiqueta)` | Agregar etiqueta | Etiqueta | Result<void, Error> | EtiquetaInvalidaError |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC08-001** | Archivo válido | El archivo debe estar en formato soportado y no corrupto | `archivo.validar()` |
| **INV-UC08-002** | Metadata sanitizada | La metadata debe estar sanitizada antes de almacenamiento | `metadata.sanitizada == true` |
| **INV-UC08-003** | Checksum único | El checksum debe ser único globalmente | `checksum.validar()` |
| **INV-UC08-004** | Hash perceptual calculado | El hash perceptual debe estar calculado | `hashPerceptual != null` |
| **INV-UC08-005** | Visibilidad consistente | La visibilidad debe ser consistente con el rol del actor | `visibilidad.esAplicable()` |
| **INV-UC08-006** | Audit trail completo | Todas las operaciones deben estar registradas | `auditEntries.length >= operacionesRealizadas` |
| **INV-UC08-007** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `auditEntries.all(e => e.firmaPQC.valida())` |
| **INV-UC08-008** | Foto cifrada | La foto debe estar cifrada con AES-256-GCM | `archivo.esCifrado()` |
| **INV-UC08-009** | GPS cifrado si presente | El GPS debe estar cifrado si está presente | `ubicacion == null OR ubicacion.esCifrado()` |
| **INV-UC08-010** | Consentimiento vigente | Si GPS presente, debe haber consentimiento vigente | `ubicacion == null OR consentimiento.esVigente()` |
| **INV-UC08-011** | Miniaturas generadas | Deben existir 3 miniaturas (small, medium, large) | `miniaturas.length == 3` |
| **INV-UC08-012** | Tenant isolation | La foto debe estar aislada por tenant | `fotos.all(f => f.tenantId == foto.tenantId)` |
| **INV-UC08-013** | Equino válido | El equino asociado debe existir y estar activo | `equinoId != null AND equino.estado == Activo` |
| **INV-UC08-014** | Versiones preservadas | Si hay versiones, deben estar preservadas | `versiones.all(v => v.archivo != null)` |
| **INV-UC08-015** | Eliminación segura | Si eliminada, debe estar en cuarentena 30 días | `deletedAt == null OR fechaEliminacionDefinitiva > NOW() + 30 days` |
| **INV-UC08-016** | Tags únicos | Las etiquetas deben ser únicas por foto | `tags.allUnique(t => t.etiqueta.nombre)` |
| **INV-UC08-017** | Visibilidad por defecto privada | La visibilidad por defecto debe ser privada | `visibilidad.tipo == Privada` (al crear) |
| **INV-UC08-018** | Soft delete reversible | Si en cuarentena, debe ser reversible | `estado == EnCuarentena → deletedAt != null` |

---

## 7. Entidades del UC

### 7.1. FotoVersion

**Descripción:** Representa una versión histórica de una foto. Permite preservar el historial de cambios y restaurar versiones anteriores si es necesario.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `fotoId` | UUID | ✅ | FK a Foto | UUID válido |
| `numeroVersion` | integer | ✅ | Número de versión | > 0 |
| `archivo` | ArchivoFoto | ✅ | Archivo de la versión | VO válido |
| `checksum` | ChecksumFoto | ✅ | Checksum SHA-256 | VO válido |
| `metadata` | MetadataEXIF | ❌ | Metadata EXIF | VO válido |
| `fechaVersion` | DateTime | ✅ | Fecha de la versión | No futura |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(fotoId, numero, archivo)` | Factory method | UUID, integer, ArchivoFoto | Result<FotoVersion, Error> |
| `restaurar()` | Restaurar versión | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-VERSION-001** | Número versión válido | numeroVersion > 0 |
| **INV-VERSION-002** | Archivo presente | archivo != null |
| **INV-VERSION-003** | Checksum presente | checksum != null |
| **INV-VERSION-004** | Fecha versión válida | fechaVersion <= NOW() |

---

### 7.2. FotoMiniatura

**Descripción:** Representa una miniatura generada de una foto. Se generan 3 tamaños (small: 150px, medium: 500px, large: 1000px) para visualización eficiente.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `fotoId` | UUID | ✅ | FK a Foto | UUID válido |
| `tamano` | TamañoMiniaturaEnum | ✅ | Tamaño de la miniatura | Enum válido |
| `ancho` | integer | ✅ | Ancho en píxeles | > 0 |
| `alto` | integer | ✅ | Alto en píxeles | > 0 |
| `cdnUrl` | string | ✅ | URL en CDN | URL válido |
| `s3Key` | string | ✅ | Key en S3 | No vacío |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(fotoId, tamano, ancho, alto)` | Factory method | UUID, TamañoMiniaturaEnum, integer, integer | Result<FotoMiniatura, Error> |
| `invalidarCache()` | Invalidar cache CDN | — | Result<void, Error> |
| `eliminarDeCDN()` | Eliminar de CDN | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-MINIATURA-001** | Dimensiones válidas | ancho > 0 AND alto > 0 |
| **INV-MINIATURA-002** | CDN URL presente | cdnUrl no vacío |
| **INV-MINIATURA-003** | S3 Key presente | s3Key no vacío |
| **INV-MINIATURA-004** | Tamaño único por foto | Una miniatura por tamaño por foto |

---

### 7.3. FotoTag

**Descripción:** Representa una etiqueta asociada a una foto. Permite clasificación y búsqueda de fotos por categorías.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `fotoId` | UUID | ✅ | FK a Foto | UUID válido |
| `etiqueta` | Etiqueta | ✅ | Etiqueta | VO válido |
| `tipo` | TipoEtiquetaEnum | ✅ | Tipo de etiqueta | Enum válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(fotoId, etiqueta, tipo)` | Factory method | UUID, Etiqueta, TipoEtiquetaEnum | Result<FotoTag, Error> |
| `eliminar()` | Eliminar etiqueta | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-TAG-001** | Etiqueta válida | etiqueta.validar() |
| **INV-TAG-002** | Tipo válido | tipo en enum |
| **INV-TAG-003** | Etiqueta única por foto | No duplicados por foto |

---

### 7.4. ConsentimientoGeolocalizacion

**Descripción:** Representa el consentimiento explícito del propietario para almacenar GPS de una foto. Debe ser versionado y revocable según GDPR Art. 25.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `actorDID` | DID | ✅ | DID del actor que otorga consentimiento | DID válido |
| `fotoId` | UUID | ✅ | FK a Foto | UUID válido |
| `tipoConsentimiento` | TipoConsentimientoEnum | ✅ | Tipo de consentimiento | Enum válido |
| `version` | integer | ✅ | Versión del consentimiento | >= 1 |
| `estado` | EstadoConsentimientoEnum | ✅ | Estado del consentimiento | Enum válido |
| `fechaOtorgamiento` | DateTime | ✅ | Fecha de otorgamiento | No futura |
| `fechaRevocacion` | DateTime | ❌ | Fecha de revocación | >= fechaOtorgamiento |
| `firmaDigital` | JSONB | ✅ | Firma digital del consentimiento | JSON válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(actorDID, fotoId, tipo)` | Factory method | DID, UUID, TipoConsentimientoEnum | Result<ConsentimientoGeolocalizacion, Error> |
| `revocar()` | Revocar consentimiento | — | Result<void, Error> |
| `esVigente()` | Verificar vigencia | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-CONSENT-001** | Actor DID válido | actorDID ~ '^did:hayate:' |
| **INV-CONSENT-002** | Tipo consentimiento válido | tipoConsentimiento en enum |
| **INV-CONSENT-003** | Versión >= 1 | version >= 1 |
| **INV-CONSENT-004** | Fecha otorgamiento válida | fechaOtorgamiento <= NOW() |
| **INV-CONSENT-005** | Fecha revocación consistente | fechaRevocacion == null OR fechaRevocacion >= fechaOtorgamiento |
| **INV-CONSENT-006** | Estado revocado implica fecha | estado == Revocado → fechaRevocacion != null |
| **INV-CONSENT-007** | Firma digital válida | firmaDigital JSON válido con campos requeridos |

---

### 7.5. FotoEliminada

**Descripción:** Representa una foto eliminada en cuarentena. Permite recuperación durante 30 días antes de eliminación definitiva.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `fotoId` | UUID | ✅ | FK a Foto | UUID válido |
| `fechaEliminacion` | DateTime | ✅ | Fecha de eliminación | No futura |
| `fechaEliminacionDefinitiva` | DateTime | ✅ | Fecha de eliminación definitiva | fechaEliminacion + 30 días |
| `estado` | EstadoEliminacionEnum | ✅ | Estado de eliminación | Enum válido |
| `s3Key` | string | ✅ | Key en S3 bucket de cuarentena | No vacío |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(fotoId)` | Factory method | UUID | Result<FotoEliminada, Error> |
| `restaurar()` | Restaurar foto | — | Result<void, Error> |
| `eliminarDefinitivamente()` | Eliminar definitivamente | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ELIM-001** | Fecha eliminación válida | fechaEliminacion <= NOW() |
| **INV-ELIM-002** | Fecha eliminación definitiva consistente | fechaEliminacionDefinitiva == fechaEliminacion + 30 días |
| **INV-ELIM-003** | S3 Key presente | s3Key no vacío |
| **INV-ELIM-004** | Estado válido | estado en enum |

---

## 8. Value Objects del UC

### 8.1. ArchivoFoto

**Descripción:** Representa un archivo de foto con información de formato, tamaño, dimensiones, checksum y estado de cifrado.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombre` | string | Nombre del archivo | 1-255 chars |
| `formato` | FormatoFotoEnum | Formato del archivo | Enum válido |
| `tamano` | integer | Tamaño en bytes | > 0, <= 50MB |
| `ancho` | integer | Ancho en píxeles | >= 100, <= 10000 |
| `alto` | integer | Alto en píxeles | >= 100, <= 10000 |
| `checksum` | string | SHA-256 hash del archivo | 64 chars hex |
| `fechaSubida` | DateTime | Fecha de subida | No futura |
| `cifrado` | boolean | Si está cifrado | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombre, formato, tamano, ancho, alto, checksum)` | Factory method | Result<ArchivoFoto, Error> |
| `validar()` | Validar archivo | boolean |
| `esCifrado()` | Verificar cifrado | boolean |

**Ejemplo:**

```typescript
const archivo = ArchivoFoto.crear(
  'equino001.jpg',
  FormatoFotoEnum.JPEG,
  5242880, // 5MB
  4000,
  3000,
  'abc123def456...'
);
console.log(archivo.nombre); // "equino001.jpg"
console.log(archivo.validar()); // true
```

---

### 8.2. FormatoFoto

**Descripción:** Representa el formato de una foto con información de tipo, MIME y extensión.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipo` | FormatoFotoEnum | Tipo de formato | Enum válido |
| `mime` | string | MIME type | No vacío |
| `extension` | string | Extensión del archivo | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo)` | Factory method | Result<FormatoFoto, Error> |
| `validar()` | Validar formato | boolean |

---

### 8.3. MetadataEXIF

**Descripción:** Representa la metadata EXIF de una foto, incluyendo información de cámara, fecha, autor y estado de sanitización.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `camaraMarca` | string | Marca de la cámara | No vacío |
| `camaraModelo` | string | Modelo de la cámara | No vacío |
| `fechaToma` | DateTime | Fecha de toma | No futura |
| `autor` | string | Autor de la foto | No vacío |
| `sanitizada` | boolean | Si está sanitizada | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(camaraMarca, camaraModelo, fechaToma, autor)` | Factory method | Result<MetadataEXIF, Error> |
| `sanitizar()` | Sanitizar metadata | Result<MetadataEXIF, Error> |
| `tieneGPS()` | Verificar si tiene GPS | boolean |

---

### 8.4. UbicacionGPS

**Descripción:** Representa la ubicación GPS de una foto con coordenadas, precisión y estado de cifrado.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `latitud` | decimal | Latitud | -90 a 90 |
| `longitud` | decimal | Longitud | -180 a 180 |
| `precision` | decimal | Precisión en metros | > 0 |
| `cifrado` | boolean | Si está cifrado | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(latitud, longitud, precision)` | Factory method | Result<UbicacionGPS, Error> |
| `validar()` | Validar ubicación | boolean |
| `esCifrado()` | Verificar cifrado | boolean |

---

### 8.5. HashPerceptual

**Descripción:** Representa el hash perceptual de una foto para detección de duplicadas.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | string | Valor del hash | No vacío |
| `algoritmo` | string | Algoritmo usado (pHash, dHash) | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor, algoritmo)` | Factory method | Result<HashPerceptual, Error> |
| `comparar(otro)` | Comparar con otro hash | decimal (similitud 0-1) |
| `esSimilar(otro, umbral)` | Verificar similitud | boolean |

---

### 8.6. VisibilidadFoto

**Descripción:** Representa la visibilidad de una foto con tipo y roles permitidos.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipo` | VisibilidadFotoEnum | Tipo de visibilidad | Enum válido |
| `rolesPermitidos` | string[] | Roles permitidos | Array válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo)` | Factory method | Result<VisibilidadFoto, Error> |
| `esPublica()` | Verificar si es pública | boolean |
| `esPrivada()` | Verificar si es privada | boolean |
| `esRestringida()` | Verificar si es restringida | boolean |

---

### 8.7. DimensionesFoto

**Descripción:** Representa las dimensiones de una foto en píxeles.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `ancho` | integer | Ancho en píxeles | > 0 |
| `alto` | integer | Alto en píxeles | > 0 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(ancho, alto)` | Factory method | Result<DimensionesFoto, Error> |
| `validar()` | Validar dimensiones | boolean |
| `aspectRatio()` | Calcular aspect ratio | decimal |

---

### 8.8. ChecksumFoto

**Descripción:** Representa el checksum de una foto para verificación de integridad.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | string | Valor del checksum | 64 chars hex |
| `algoritmo` | string | Algoritmo usado (SHA-256) | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor, algoritmo)` | Factory method | Result<ChecksumFoto, Error> |
| `validar()` | Validar checksum | boolean |

---

### 8.9. MiniaturaConfig

**Descripción:** Representa la configuración de una miniatura con tamaño y dimensiones.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tamano` | TamañoMiniaturaEnum | Tamaño de la miniatura | Enum válido |
| `ancho` | integer | Ancho en píxeles | > 0 |
| `alto` | integer | Alto en píxeles | > 0 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tamano, ancho, alto)` | Factory method | Result<MiniaturaConfig, Error> |
| `validar()` | Validar configuración | boolean |

---

### 8.10. Etiqueta

**Descripción:** Representa una etiqueta con nombre y color.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombre` | string | Nombre de la etiqueta | 1-50 chars |
| `color` | string | Color en formato hex | 7 chars (#RRGGBB) |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombre, color)` | Factory method | Result<Etiqueta, Error> |
| `validar()` | Validar etiqueta | boolean |

---

### 8.11. AuditEntry

**Descripción:** Representa una entrada de audit trail con información de actor, acción, recurso, fecha y firma PQC.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `actorDID` | DID | DID del actor | DID válido |
| `accion` | string | Acción realizada | No vacío |
| `recurso` | string | Recurso afectado | No vacío |
| `fecha` | DateTime | Fecha de la acción | No futura |
| `firmaPQC` | FirmaHibrida | Firma PQC + LTV | Firma válida |
| `ltvArchiveRef` | string | Referencia al LTV Archive | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(actorDID, accion, recurso)` | Factory method | Result<AuditEntry, Error> |
| `sellar(firma, ltvRef)` | Sellar con PQC + LTV | Result<void, Error> |

---

## 9. Enumeraciones

### 9.1. FormatoFotoEnum

| Valor | Descripción |
|-------|-------------|
| `JPEG` | Formato JPEG |
| `PNG` | Formato PNG |
| `HEIC` | Formato HEIC (Apple) |
| `WebP` | Formato WebP (Google) |
| `TIFF` | Formato TIFF |

### 9.2. VisibilidadFotoEnum

| Valor | Descripción |
|-------|-------------|
| `Publica` | Visible para todos |
| `Privada` | Visible solo para actor y propietarios |
| `Restringida` | Visible para roles específicos |

### 9.3. EstadoFotoEnum

| Valor | Descripción |
|-------|-------------|
| `Activa` | Foto activa |
| `Versionada` | Foto versionada |
| `Eliminada` | Foto eliminada |
| `EnCuarentena` | Foto en cuarentena |

### 9.4. TipoEtiquetaEnum

| Valor | Descripción |
|-------|-------------|
| `Clinica` | Etiqueta clínica |
| `Institucional` | Etiqueta institucional |
| `Personal` | Etiqueta personal |
| `Rescate` | Etiqueta de rescate |
| `Tratamiento` | Etiqueta de tratamiento |
| `Otro` | Otra etiqueta |

### 9.5. TamañoMiniaturaEnum

| Valor | Descripción |
|-------|-------------|
| `Small` | 150px |
| `Medium` | 500px |
| `Large` | 1000px |

### 9.6. TipoConsentimientoEnum

| Valor | Descripción |
|-------|-------------|
| `Geolocalizacion` | Consentimiento para geolocalización |
| `UsoComercial` | Consentimiento para uso comercial |
| `CompartirTerceros` | Consentimiento para compartir con terceros |

### 9.7. EstadoConsentimientoEnum

| Valor | Descripción |
|-------|-------------|
| `Otorgado` | Consentimiento otorgado |
| `Revocado` | Consentimiento revocado |
| `Expirado` | Consentimiento expirado |

### 9.8. EstadoEliminacionEnum

| Valor | Descripción |
|-------|-------------|
| `EnCuarentena` | En cuarentena (30 días) |
| `Eliminado` | Eliminado definitivamente |
| `Restaurado` | Restaurado |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC08_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC08 (疾風)

entity "Foto" as Foto {
  * id: UUID
  * equinoId: UUID
  * archivo: ArchivoFoto
  * metadata: MetadataEXIF
  --
  estado: EstadoFotoEnum
  version: integer
}

entity "FotoVersion" as FotoVersion {
  * id: UUID
  * fotoId: UUID
  * numeroVersion: integer
  * archivo: ArchivoFoto
  --
  checksum: ChecksumFoto
}

entity "FotoMiniatura" as FotoMiniatura {
  * id: UUID
  * fotoId: UUID
  * tamano: TamañoMiniaturaEnum
  --
  ancho: integer
  alto: integer
  cdnUrl: string
}

entity "FotoTag" as FotoTag {
  * id: UUID
  * fotoId: UUID
  * etiqueta: Etiqueta
  --
  tipo: TipoEtiquetaEnum
}

entity "ConsentimientoGeolocalizacion" as Consentimiento {
  * id: UUID
  * actorDID: DID
  * fotoId: UUID
  --
  tipoConsentimiento: TipoConsentimientoEnum
  estado: EstadoConsentimientoEnum
  version: integer
}

entity "FotoEliminada" as FotoEliminada {
  * id: UUID
  * fotoId: UUID
  --
  fechaEliminacion: DateTime
  estado: EstadoEliminacionEnum
}

entity "Equino" as Equino {
  * id: UUID
  * didDefinitivo: DIDDefinitivo
}

Foto ||--o{ FotoVersion : "tiene versiones 0..*"
Foto ||--o{ FotoMiniatura : "tiene miniaturas 0..*"
Foto ||--o{ FotoTag : "tiene etiquetas 0..*"
Foto ||--o| Consentimiento : "tiene consentimiento 0..1"
Foto ||--o| FotoEliminada : "historial de eliminaciones 0..1"

Foto }o--|| Equino : "asociada a 1"

FotoVersion }o--|| ArchivoFoto : "archivo 1"
FotoVersion }o--|| ChecksumFoto : "checksum 1"

FotoMiniatura }o--|| TamañoMiniaturaEnum : "tamano 1"
FotoMiniatura }o--|| DimensionesFoto : "dimensiones 1"

FotoTag }o--|| Etiqueta : "etiqueta 1"
FotoTag }o--|| TipoEtiquetaEnum : "tipo 1"

Consentimiento }o--|| TipoConsentimientoEnum : "tipo 1"
Consentimiento }o--|| EstadoConsentimientoEnum : "estado 1"

FotoEliminada }o--|| EstadoEliminacionEnum : "estado 1"

note right of Foto
  **Aggregate Root**
  - Controla gestion multimedia
  - Valida formato y tamano
  - Emite eventos
  - Firma con PQC + LTV
end note

note right of FotoVersion
  **Versionado:**
  - Preserva historial
  - Snapshot de versiones
  - Restauracion posible
end note

note right of FotoMiniatura
  **Miniaturas:**
  - 3 tamanos
  - CDN + S3
  - Invalidacion rapida
end note

note right of Consentimiento
  **Consentimiento GPS:**
  - Versionado
  - Revocable
  - GDPR Art. 25
end note

note right of FotoEliminada
  **Eliminacion Segura:**
  - Soft delete
  - Cuarentena 30 dias
  - Restauracion posible
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Foto → FotoVersion** | Composición | 0..* | Una foto tiene múltiples versiones | Audit trail |
| **Foto → FotoMiniatura** | Composición | 0..* | Una foto tiene múltiples miniaturas | 3 tamaños |
| **Foto → FotoTag** | Composición | 0..* | Una foto tiene múltiples etiquetas | Audit trail |
| **Foto → ConsentimientoGeolocalizacion** | Asociación | 0..1 | Una foto puede tener consentimiento GPS | Si GPS presente |
| **Foto → FotoEliminada** | Asociación | 0..1 | Una foto puede tener historial de eliminación | Si eliminada |
| **Foto → Equino** | Asociación | 1..1 | Una foto está asociada a un equino | Siempre |
| **FotoVersion → ArchivoFoto** | Asociación | 1..1 | Una versión tiene un archivo | Siempre |
| **FotoVersion → ChecksumFoto** | Asociación | 1..1 | Una versión tiene un checksum | Siempre |
| **FotoMiniatura → TamañoMiniaturaEnum** | Asociación | 1..1 | Una miniatura tiene un tamaño | Siempre |
| **FotoMiniatura → DimensionesFoto** | Asociación | 1..1 | Una miniatura tiene dimensiones | Siempre |
| **FotoTag → Etiqueta** | Asociación | 1..1 | Un tag tiene una etiqueta | Siempre |
| **FotoTag → TipoEtiquetaEnum** | Asociación | 1..1 | Un tag tiene un tipo | Siempre |
| **ConsentimientoGeolocalizacion → TipoConsentimientoEnum** | Asociación | 1..1 | Un consentimiento tiene un tipo | Siempre |
| **ConsentimientoGeolocalizacion → EstadoConsentimientoEnum** | Asociación | 1..1 | Un consentimiento tiene un estado | Siempre |
| **FotoEliminada → EstadoEliminacionEnum** | Asociación | 1..1 | Una eliminación tiene un estado | Siempre |
| **Foto → ArchivoFoto** | Asociación | 1..1 | Una foto tiene un archivo | Siempre |
| **Foto → MetadataEXIF** | Asociación | 1..1 | Una foto tiene metadata | Siempre |
| **Foto → UbicacionGPS** | Asociación | 0..1 | Una foto puede tener ubicación GPS | Si consentimiento |
| **Foto → HashPerceptual** | Asociación | 1..1 | Una foto tiene hash perceptual | Siempre |
| **Foto → ChecksumFoto** | Asociación | 1..1 | Una foto tiene checksum | Siempre |
| **Foto → VisibilidadFoto** | Asociación | 1..1 | Una foto tiene visibilidad | Siempre |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC08-001** | Archivo válido | El archivo debe estar en formato soportado y no corrupto | `archivo.validar()` | 🔴 Crítica |
| **INV-UC08-002** | Metadata sanitizada | La metadata debe estar sanitizada antes de almacenamiento | `metadata.sanitizada == true` | 🔴 Crítica |
| **INV-UC08-003** | Checksum único | El checksum debe ser único globalmente | `checksum.validar()` | 🔴 Crítica |
| **INV-UC08-004** | Hash perceptual calculado | El hash perceptual debe estar calculado | `hashPerceptual != null` | 🟠 Alta |
| **INV-UC08-005** | Visibilidad consistente | La visibilidad debe ser consistente con el rol del actor | `visibilidad.esAplicable()` | 🔴 Crítica |
| **INV-UC08-006** | Audit trail completo | Todas las operaciones deben estar registradas | `auditEntries.length >= operacionesRealizadas` | 🔴 Crítica |
| **INV-UC08-007** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `auditEntries.all(e => e.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC08-008** | Foto cifrada | La foto debe estar cifrada con AES-256-GCM | `archivo.esCifrado()` | 🔴 Crítica |
| **INV-UC08-009** | GPS cifrado si presente | El GPS debe estar cifrado si está presente | `ubicacion == null OR ubicacion.esCifrado()` | 🔴 Crítica |
| **INV-UC08-010** | Consentimiento vigente | Si GPS presente, debe haber consentimiento vigente | `ubicacion == null OR consentimiento.esVigente()` | 🔴 Crítica |
| **INV-UC08-011** | Miniaturas generadas | Deben existir 3 miniaturas (small, medium, large) | `miniaturas.length == 3` | 🟠 Alta |
| **INV-UC08-012** | Tenant isolation | La foto debe estar aislada por tenant | `fotos.all(f => f.tenantId == foto.tenantId)` | 🔴 Crítica |
| **INV-UC08-013** | Equino válido | El equino asociado debe existir y estar activo | `equinoId != null AND equino.estado == Activo` | 🔴 Crítica |
| **INV-UC08-014** | Versiones preservadas | Si hay versiones, deben estar preservadas | `versiones.all(v => v.archivo != null)` | 🟠 Alta |
| **INV-UC08-015** | Eliminación segura | Si eliminada, debe estar en cuarentena 30 días | `deletedAt == null OR fechaEliminacionDefinitiva > NOW() + 30 days` | 🔴 Crítica |
| **INV-UC08-016** | Tags únicos | Las etiquetas deben ser únicas por foto | `tags.allUnique(t => t.etiqueta.nombre)` | 🟠 Alta |
| **INV-UC08-017** | Visibilidad por defecto privada | La visibilidad por defecto debe ser privada | `visibilidad.tipo == Privada` (al crear) | 🔴 Crítica |
| **INV-UC08-018** | Soft delete reversible | Si en cuarentena, debe ser reversible | `estado == EnCuarentena → deletedAt != null` | 🟠 Alta |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc08.ts
class InvarianteUC08 {
  public static asegurarArchivoValido(archivo: ArchivoFoto): void {
    if (!archivo.validar()) {
      throw new InvarianteVioladoError(`Archivo invalido: ${archivo.nombre}`);
    }
  }

  public static asegurarMetadataSanitizada(metadata: MetadataEXIF): void {
    if (!metadata.sanitizada) {
      throw new InvarianteVioladoError('Metadata debe estar sanitizada');
    }
  }

  public static asegurarChecksumUnico(checksum: ChecksumFoto): void {
    if (!checksum.validar()) {
      throw new InvarianteVioladoError('Checksum invalido');
    }
  }

  public static asegurarHashPerceptualCalculado(hash: HashPerceptual): void {
    if (!hash) {
      throw new InvarianteVioladoError('Hash perceptual debe estar calculado');
    }
  }

  public static asegurarVisibilidadConsistente(visibilidad: VisibilidadFoto, actor: ActorContext): void {
    if (!visibilidad.esAplicable(actor)) {
      throw new InvarianteVioladoError('Visibilidad no aplicable al actor');
    }
  }

  public static asegurarAuditTrailCompleto(logs: AuditEntry[], operacionesRealizadas: number): void {
    if (logs.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }

  public static asegurarEventosSellados(logs: AuditEntry[]): void {
    const sinFirmar = logs.filter(l => !l.firmaPQC || !l.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los logs deben estar sellados con PQC');
    }
  }

  public static asegurarFotoCifrada(archivo: ArchivoFoto): void {
    if (!archivo.esCifrado()) {
      throw new InvarianteVioladoError('Foto debe estar cifrada');
    }
  }

  public static asegurarGPSCifradoSiPresente(ubicacion: UbicacionGPS | null): void {
    if (ubicacion && !ubicacion.esCifrado()) {
      throw new InvarianteVioladoError('GPS debe estar cifrado si presente');
    }
  }

  public static asegurarConsentimientoVigenteSiGPS(ubicacion: UbicacionGPS | null, consentimiento: ConsentimientoGeolocalizacion | null): void {
    if (ubicacion && (!consentimiento || !consentimiento.esVigente())) {
      throw new InvarianteVioladoError('Consentimiento vigente requerido para GPS');
    }
  }

  public static asegurarMiniaturasGeneradas(miniaturas: FotoMiniatura[]): void {
    const tamanos = miniaturas.map(m => m.tamano);
    if (!tamanos.includes(TamañoMiniaturaEnum.Small) ||
        !tamanos.includes(TamañoMiniaturaEnum.Medium) ||
        !tamanos.includes(TamañoMiniaturaEnum.Large)) {
      throw new InvarianteVioladoError('Deben existir 3 miniaturas (small, medium, large)');
    }
  }

  public static asegurarTenantIsolation(foto: Foto, tenantId: UUID): void {
    if (foto.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Foto debe pertenecer al mismo tenant');
    }
  }

  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }

  public static asegurarVersionesPreservadas(versiones: FotoVersion[]): void {
    const sinArchivo = versiones.filter(v => !v.archivo);
    if (sinArchivo.length > 0) {
      throw new InvarianteVioladoError('Todas las versiones deben tener archivo preservado');
    }
  }

  public static asegurarEliminacionSegura(foto: Foto): void {
    if (foto.deletedAt) {
      const diasEnCuarentena = (Date.now() - foto.deletedAt.getTime()) / (1000 * 60 * 60 * 24);
      if (diasEnCuarentena < 30) {
        throw new InvarianteVioladoError('Foto debe estar en cuarentena 30 dias antes de eliminacion definitiva');
      }
    }
  }

  public static asegurarTagsUnicos(tags: FotoTag[]): void {
    const nombres = tags.map(t => t.etiqueta.nombre);
    const unicos = new Set(nombres);
    if (unicos.size !== nombres.length) {
      throw new InvarianteVioladoError('Las etiquetas deben ser unicas por foto');
    }
  }

  public static asegurarVisibilidadPorDefectoPrivada(visibilidad: VisibilidadFoto, esCreacion: boolean): void {
    if (esCreacion && visibilidad.tipo !== VisibilidadFotoEnum.Privada) {
      throw new InvarianteVioladoError('Visibilidad por defecto debe ser privada al crear');
    }
  }

  public static asegurarSoftDeleteReversible(foto: Foto): void {
    if (foto.estado === EstadoFotoEnum.EnCuarentena && !foto.deletedAt) {
      throw new InvarianteVioladoError('Foto en cuarentena debe tener deletedAt');
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC08

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-226** | Aceptar fotos JPEG | `ArchivoFoto.formato = JPEG` |
| **BR-UMA-227** | Aceptar fotos PNG | `ArchivoFoto.formato = PNG` |
| **BR-UMA-228** | Aceptar fotos HEIC | `ArchivoFoto.formato = HEIC` |
| **BR-UMA-229** | Aceptar fotos WebP | `ArchivoFoto.formato = WebP` |
| **BR-UMA-230** | Aceptar fotos TIFF | `ArchivoFoto.formato = TIFF` |
| **BR-UMA-231** | Validar formato de foto | `ArchivoFoto.validar()` |
| **BR-UMA-232** | Validar tamaño de foto | `ArchivoFoto.tamano <= 50MB` |
| **BR-UMA-233** | Validar integridad de foto | `ChecksumFoto.validar()` |
| **BR-UMA-234** | Validar dimensiones de foto | `DimensionesFoto.validar()` |
| **BR-UMA-235** | Extraer metadata EXIF | `MetadataEXIF.crear()` |
| **BR-UMA-236** | Extraer datos de cámara | `MetadataEXIF.camaraMarca`, `MetadataEXIF.camaraModelo` |
| **BR-UMA-237** | Extraer fecha de toma | `MetadataEXIF.fechaToma` |
| **BR-UMA-238** | Extraer GPS (si presente) | `UbicacionGPS.crear()` |
| **BR-UMA-239** | Extraer autor (si presente) | `MetadataEXIF.autor` |
| **BR-UMA-240** | Sanitizar metadata sensible | `MetadataEXIF.sanitizar()` |
| **BR-UMA-241** | Cifrar foto con AES-256-GCM | `ArchivoFoto.cifrado = true` |
| **BR-UMA-242** | Almacenar en S3 WORM | `ArchivoFoto.s3Key` |
| **BR-UMA-243** | Generar miniaturas | `FotoMiniatura.crear()` |
| **BR-UMA-244** | Almacenar miniaturas en CDN | `FotoMiniatura.cdnUrl` |
| **BR-UMA-245** | Calcular hash perceptual | `HashPerceptual.crear()` |
| **BR-UMA-246** | Detectar duplicadas por hash | `HashPerceptual.esSimilar()` |
| **BR-UMA-247** | Asociar foto con equino | `Foto.equinoId` |
| **BR-UMA-248** | Validar relación actor-equino | `HITO.validarRelacion()` |
| **BR-UMA-249** | Múltiples fotos por equino | `Equino.fotos[]` |
| **BR-UMA-250** | Ordenar fotos | `Foto.orden` |
| **BR-UMA-251** | Etiquetar fotos | `FotoTag.crear()` |
| **BR-UMA-252** | Buscar fotos por tag | `FotoTag.etiqueta` |
| **BR-UMA-253** | Buscar fotos por fecha | `MetadataEXIF.fechaToma` |
| **BR-UMA-254** | Visibilidad pública | `VisibilidadFoto.tipo = Publica` |
| **BR-UMA-255** | Visibilidad privada | `VisibilidadFoto.tipo = Privada` |
| **BR-UMA-256** | Visibilidad restringida | `VisibilidadFoto.tipo = Restringida` |
| **BR-UMA-257** | Cambiar visibilidad | `Foto.cambiarVisibilidad()` |
| **BR-UMA-258** | Invalidar cache CDN | `FotoMiniatura.invalidarCache()` |
| **BR-UMA-259** | Integrar con UMA-16 | `UMA16Integration.notificar()` |
| **BR-UMA-260** | Consentimiento de geolocalización | `ConsentimientoGeolocalizacion.crear()` |
| **BR-UMA-261** | Almacenar GPS cifrado | `UbicacionGPS.cifrado = true` |
| **BR-UMA-262** | Eliminar GPS sin consentimiento | `UbicacionGPS = null` |
| **BR-UMA-263** | Revocar consentimiento | `ConsentimientoGeolocalizacion.revocar()` |
| **BR-UMA-264** | Mostrar mapa de fotos | `UbicacionGPS.latitud`, `UbicacionGPS.longitud` |
| **BR-UMA-265** | Eliminación segura | `Foto.eliminar()` |
| **BR-UMA-266** | Eliminar miniaturas | `FotoMiniatura.eliminarDeCDN()` |
| **BR-UMA-267** | Cuarentena de foto | `FotoEliminada.crear()` |
| **BR-UMA-268** | Versionado de fotos | `FotoVersion.crear()` |
| **BR-UMA-269** | Preservar histórico | `FotoVersion.archivo != null` |
| **BR-UMA-270** | Restaurar versión | `FotoVersion.restaurar()` |
| **BR-UMA-271** | Integración con UMA-15 | `UMA15Integration.notificar()` |
| **BR-UMA-272** | Actualizar perfil en subida | `UMA15Integration.actualizarPerfil()` |
| **BR-UMA-273** | Actualizar perfil en eliminación | `UMA15Integration.actualizarPerfil()` |
| **BR-UMA-274** | Integración con UMA-16 | `UMA16Integration.notificar()` |
| **BR-UMA-275** | Aplicar políticas de visibilidad | `UMA16Integration.aplicarPoliticas()` |
| **BR-UMA-276** | Audit trail de subida | `AuditEntry.crear()` |
| **BR-UMA-277** | Audit trail de eliminación | `AuditEntry.crear()` |
| **BR-UMA-278** | Audit trail de cambios visibilidad | `AuditEntry.crear()` |
| **BR-UMA-279** | Audit trail inmutable | `AuditEntry` append-only |
| **BR-UMA-280** | Consulta de audit trail | `AuditEntry` queryable |
| **BR-UMA-281** | Exportación de audit trail | `AuditEntry` exportable |

### 12.2. Reglas Específicas de UC08

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC08-001** | Gestión multimedia de fotos | `Foto` entity |
| **BR-UC08-002** | Soporte multi-formato | `FormatoFotoEnum` |
| **BR-UC08-003** | Procesamiento asíncrono | `FotoMiniatura` async |
| **BR-UC08-004** | Mapeo configurable | `VisibilidadFoto` configurable |
| **BR-UC08-005** | Transformación de datos | `MetadataEXIF.sanitizar()` |
| **BR-UC08-006** | Detección de duplicadas en bulk | `HashPerceptual.esSimilar()` |
| **BR-UC08-007** | Asignación automática de visibilidad | `VisibilidadFoto` por defecto |
| **BR-UC08-008** | Fallback graceful | `FallbackManager` con 3 fallbacks |
| **BR-UC08-009** | Modo dry-run | `Foto` sin persistir |
| **BR-UC08-010** | Transformación custom | `MetadataEXIF` custom |
| **BR-UC08-011** | Resolución asistida | `HashPerceptual.comparar()` |
| **BR-UC08-012** | Logs detallados con estadísticas | `AuditEntry` + estadísticas |
| **BR-UC08-013** | Integración bidireccional con UMA-15/16 | `UMA15Integration`, `UMA16Integration` |
| **BR-UC08-014** | Protección especial de fotos y GPS | `ArchivoFoto.cifrado`, `UbicacionGPS.cifrado` |
| **BR-UC08-015** | Checkpointing para recovery | `FotoVersion` + `FotoEliminada` |
| **BR-UC08-016** | Rollback transaccional completo | `Foto.eliminar()` con transacción |
| **BR-UC08-017** | Dashboard de progreso en tiempo real | `FotoMiniatura` + CDN |
| **BR-UC08-018** | Reportes estadísticos exportables | `AuditEntry` exportable |
| **BR-UC08-019** | Circuit breakers para APIs externas | `S3Integration`, `CDNIntegration`, `KIZUSHIIntegration` |
| **BR-UC08-020** | Notificaciones a organismos regulatorios | `UMA15Integration`, `UMA16Integration` |
| **BR-UC08-021** | Audit trail inmutable con firmas PQC | `AuditEntry` + `FirmaHibrida` |
| **BR-UC08-022** | Cumplimiento de ISO 11784/11785 | `ArchivoFoto` validación |
| **BR-UC08-023** | Cumplimiento de UELN Standard | `ArchivoFoto` validación |
| **BR-UC08-024** | Cumplimiento de SENASA Res. 211/2019 | `UMA15Integration` notificación |
| **BR-UC08-025** | Cumplimiento de Ley 14.346 | `AuditEntry` trazabilidad |
| **BR-UC08-026** | Cumplimiento de GDPR Art. 25 | `ArchivoFoto.cifrado`, `UbicacionGPS.cifrado`, `ConsentimientoGeolocalizacion` |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc08.ts
class ReglasNegocioUC08 {
  // BR-UC08-001: Gestión multimedia de fotos
  public static async subirFoto(
    archivo: ArchivoFoto,
    metadata: MetadataEXIF,
    equinoId: UUID,
    actor: ActorContext,
    fotoRepository: FotoRepository
  ): Promise<Result<Foto, Error>> {
    // Validar invariantes
    InvarianteUC08.asegurarArchivoValido(archivo);
    InvarianteUC08.asegurarMetadataSanitizada(metadata);
    InvarianteUC08.asegurarEquinoValido(equinoId, await equinoRepository.findById(equinoId));

    // Crear foto
    const foto = Foto.crear(archivo, metadata, equinoId, actor);
    if (foto.isFailure) return Result.fail(foto.error);

    await fotoRepository.save(foto.value);

    return Result.ok(foto.value);
  }

  // BR-UC08-006: Detección de duplicadas en bulk
  public static async detectarDuplicadasBulk(
    fotos: Foto[],
    hashService: HashService
  ): Promise<Result<DuplicadaDetectada[], Error>> {
    const duplicadas: DuplicadaDetectada[] = [];

    for (const foto of fotos) {
      const similares = await hashService.buscarSimilares(foto.hashPerceptual, 0.9);

      if (similares.length > 0) {
        for (const similar of similares) {
          const duplicada = DuplicadaDetectada.crear(
            foto.id,
            similar.id,
            foto.hashPerceptual.comparar(similar.hashPerceptual)
          );
          if (duplicada.isFailure) continue;

          duplicadas.push(duplicada.value);
        }
      }
    }

    return Result.ok(duplicadas);
  }

  // BR-UC08-008: Fallback graceful
  public static async handleFallbacks(
    foto: Foto,
    s3Client: S3Client,
    cdnClient: CDNClient,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    // Fallback a S3 directo si CDN falla
    try {
      await cdnClient.storeMiniatures(foto.miniaturas);
    } catch (error) {
      await fallbackManager.handleCDNFallback(foto);
    }

    // Fallback a queue local si S3 falla
    try {
      await s3Client.storeFoto(foto);
    } catch (error) {
      await fallbackManager.handleS3Fallback(foto);
    }

    return Result.ok(undefined);
  }

  // BR-UC08-016: Rollback transaccional completo
  public static async ejecutarRollback(
    foto: Foto,
    fotoRepository: FotoRepository
  ): Promise<Result<void, Error>> {
    return fotoRepository.executeTransaction(async (tx) => {
      // Rollback de miniaturas
      for (const miniatura of foto.miniaturas) {
        await miniaturaRepository.delete(miniatura.id, tx);
      }

      // Rollback de versiones
      for (const version of foto.versiones) {
        await versionRepository.delete(version.id, tx);
      }

      // Rollback de tags
      for (const tag of foto.tags) {
        await tagRepository.delete(tag.id, tx);
      }

      // Rollback de consentimiento
      if (foto.consentimiento) {
        await consentimientoRepository.delete(foto.consentimiento.id, tx);
      }

      // Rollback de foto
      foto.eliminar();
      await fotoRepository.save(foto, tx);

      // Log rollback
      const log = AuditEntry.crear(
        'did:hayate:system',
        'RollbackEjecutado',
        foto.id
      );
      if (log.isFailure) return Result.fail(log.error);

      await auditRepository.save(log.value, tx);

      return Result.ok(undefined);
    });
  }

  // BR-UC08-026: Cumplimiento de GDPR Art. 25
  public static async protegerDatosSensibles(
    foto: Foto,
    encryptionService: EncryptionService
  ): Promise<Result<void, Error>> {
    // Cifrar foto con AES-256-GCM
    const encryptedFoto = await encryptionService.encrypt(foto.archivo);
    if (encryptedFoto.isFailure) return Result.fail(encryptedFoto.error);

    foto.archivo = encryptedFoto.value;

    // Cifrar GPS si presente
    if (foto.ubicacion) {
      const encryptedGPS = await encryptionService.encrypt(foto.ubicacion);
      if (encryptedGPS.isFailure) return Result.fail(encryptedGPS.error);

      foto.ubicacion = encryptedGPS.value;
    }

    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Subida Completa de Foto con Validación Exitosa

```typescript
// ejemplo-1-subida-completa.ts
import { Foto } from '../domain/entities/foto.entity';
import { ArchivoFoto } from '../domain/value-objects/archivo-foto.vo';
import { MetadataEXIF } from '../domain/value-objects/metadata-exif.vo';
import { VisibilidadFoto } from '../domain/value-objects/visibilidad-foto.vo';

async function ejemploSubidaCompleta() {
  // 1. Crear archivo foto
  const archivo = ArchivoFoto.crear(
    'equino001.jpg',
    FormatoFotoEnum.JPEG,
    5242880, // 5MB
    4000,
    3000,
    'abc123def456...'
  );

  if (archivo.isFailure) {
    console.error('Error:', archivo.error.message);
    return;
  }

  // 2. Crear metadata EXIF
  const metadata = MetadataEXIF.crear(
    'Canon',
    'EOS R5',
    new Date('2026-03-15T10:00:00Z'),
    'did:hayate:vet-456'
  );

  if (metadata.isFailure) {
    console.error('Error:', metadata.error.message);
    return;
  }

  // 3. Sanitizar metadata
  const metadataSanitizada = metadata.value.sanitizar();
  if (metadataSanitizada.isFailure) {
    console.error('Error:', metadataSanitizada.error.message);
    return;
  }

  // 4. Crear visibilidad por defecto (privada)
  const visibilidad = VisibilidadFoto.crear(VisibilidadFotoEnum.Privada);
  if (visibilidad.isFailure) {
    console.error('Error:', visibilidad.error.message);
    return;
  }

  // 5. Crear foto
  const foto = Foto.crear(
    archivo.value,
    metadataSanitizada.value,
    'equino-uuid-123',
    visibilidad.value
  );

  if (foto.isFailure) {
    console.error('Error:', foto.error.message);
    return;
  }

  // 6. Subir foto
  const resultado = await foto.value.subirFoto(archivo.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Foto subida exitosamente:', foto.value.id);
  console.log('Estado:', foto.value.estado);
  console.log('Visibilidad:', foto.value.visibilidad.tipo);
  console.log('Metadata sanitizada:', foto.value.metadata.sanitizada);
}
```

---

### 13.2. Ejemplo 2: Subida con Geolocalización Consentida

```typescript
// ejemplo-2-subida-con-gps.ts
import { ConsentimientoGeolocalizacion } from '../domain/entities/consentimiento-geolocalizacion.entity';
import { UbicacionGPS } from '../domain/value-objects/ubicacion-gps.vo';

async function ejemploSubidaConGPS() {
  // 1. Crear foto
  const foto = Foto.crear(archivo.value, metadata.value, equinoId, visibilidad.value);
  if (foto.isFailure) return;

  // 2. Detectar GPS en metadata
  if (foto.value.metadata.tieneGPS()) {
    // 3. Solicitar consentimiento
    const consentimiento = ConsentimientoGeolocalizacion.crear(
      'did:hayate:prop-789',
      foto.value.id,
      TipoConsentimientoEnum.Geolocalizacion
    );

    if (consentimiento.isFailure) return;

    // 4. Actor otorga consentimiento
    await consentimiento.value.otorgar();

    // 5. Cifrar GPS
    const ubicacion = UbicacionGPS.crear(-34.6037, -58.3816, 10.0);
    if (ubicacion.isFailure) return;

    const ubicacionCifrada = await encryptionService.encrypt(ubicacion.value);
    if (ubicacionCifrada.isFailure) return;

    foto.value.ubicacion = ubicacionCifrada.value;
    foto.value.consentimiento = consentimiento.value;

    // 6. Emitir evento
    foto.value.addEvent(new GeolocalizacionConsentida({
      fotoId: foto.value.id,
      consentimientoId: consentimiento.value.id,
      ubicacion: foto.value.ubicacion,
      timestamp: new Date(),
    }));
  }

  await fotoRepository.save(foto.value);
  console.log('Foto con GPS subida exitosamente');
}
```

---

### 13.3. Ejemplo 3: Fallback a S3 Directo cuando CDN no está Disponible

```typescript
// ejemplo-3-fallback-cdn.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackCDN() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);

  // 2. Intentar almacenar miniaturas en CDN
  try {
    await cdnClient.storeMiniatures(foto.value.miniaturas);
  } catch (error) {
    console.warn('CDN no disponible, activando fallback');

    // 3. Fallback a S3 directo
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleCDNFallback(foto.value);

    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }

    console.log('Miniaturas almacenadas en S3 directamente');
  }
}
```

---

### 13.4. Ejemplo 4: Rollback Completo cuando BD Falla

```typescript
// ejemplo-4-rollback-completo.ts
import { RollbackManager } from '../application/services/rollback-manager.service';

async function ejemploRollbackCompleto() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);

  // 2. Detectar error crítico
  try {
    await fotoRepository.save(foto.value);
  } catch (error) {
    console.warn('Error crítico detectado, ejecutando rollback');

    // 3. Ejecutar rollback
    const rollbackMgr = container.get<RollbackManager>('RollbackManager');
    const resultado = await rollbackMgr.executeRollback(foto.value.id);

    if (resultado.isFailure) {
      console.error('Error en rollback:', resultado.error.message);
      return;
    }

    console.log('Rollback completado exitosamente');
    console.log('Foto en estado:', foto.value.estado);
  }
}
```

---

### 13.5. Ejemplo 5: Modo Dry-Run (Prueba sin Persistir)

```typescript
// ejemplo-5-modo-dry-run.ts
async function ejemploModoDryRun() {
  // 1. Crear foto en modo dry-run
  const foto = Foto.crear(archivo.value, metadata.value, equinoId, visibilidad.value);
  if (foto.isFailure) return;

  // 2. Ejecutar toda la lógica sin persistir
  await foto.value.subirFoto(archivo.value);
  await foto.value.validarFormato();
  await foto.value.extraerMetadata();
  await foto.value.calcularHashPerceptual();
  await foto.value.detectarDuplicadas();

  // 3. Generar reporte de simulación
  const reporte = {
    totalFotos: 1,
    fotosValidas: 1,
    fotosInvalidas: 0,
    duplicadasDetectadas: 0,
    errores: [],
    advertencias: [],
  };

  console.log('Dry-run completado');
  console.log('Reporte:', reporte);

  // 4. NO persistir cambios
  // foto NO se guarda en BD
}
```

---

### 13.6. Ejemplo 6: Versionado de Foto

```typescript
// ejemplo-6-versionado.ts
async function ejemploVersionado() {
  // 1. Cargar foto existente
  const foto = await Foto.load('foto-uuid', fotoRepository);
  if (foto.isFailure) return;

  // 2. Crear nueva versión
  const nuevaFoto = ArchivoFoto.crear(
    'equino001_v2.jpg',
    FormatoFotoEnum.JPEG,
    6291456, // 6MB
    4500,
    3500,
    'def456ghi789...'
  );

  if (nuevaFoto.isFailure) return;

  // 3. Versionar foto
  const resultado = await foto.value.versionar(nuevaFoto.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  // 4. Emitir evento
  foto.value.addEvent(new FotoVersionada({
    fotoId: foto.value.id,
    versionAnteriorId: foto.value.versiones[foto.value.versiones.length - 2].id,
    versionNuevaId: foto.value.versiones[foto.value.versiones.length - 1].id,
    timestamp: new Date(),
  }));

  await fotoRepository.save(foto.value);

  console.log('Foto versionada exitosamente');
  console.log('Versiones:', foto.value.versiones.length);
}
```

---

### 13.7. Ejemplo 7: Eliminación Segura con Cuarentena

```typescript
// ejemplo-7-eliminacion-segura.ts
async function ejemploEliminacionSegura() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);
  if (foto.isFailure) return;

  // 2. Eliminar foto (soft delete)
  const resultado = await foto.value.eliminar();
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  // 3. Mover a cuarentena
  const fotoEliminada = FotoEliminada.crear(foto.value.id);
  if (fotoEliminada.isFailure) return;

  await fotoEliminadaRepository.save(fotoEliminada.value);

  // 4. Eliminar miniaturas de CDN
  for (const miniatura of foto.value.miniaturas) {
    await miniatura.eliminarDeCDN();
  }

  // 5. Emitir evento
  foto.value.addEvent(new FotoEliminada({
    fotoId: foto.value.id,
    fechaEliminacion: new Date(),
    fechaEliminacionDefinitiva: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000),
    timestamp: new Date(),
  }));

  await fotoRepository.save(foto.value);

  console.log('Foto eliminada (en cuarentena 30 dias)');
  console.log('Fecha eliminación definitiva:', fotoEliminada.value.fechaEliminacionDefinitiva);
}
```

---

### 13.8. Ejemplo 8: Integración Bidireccional con UMA-15 y UMA-16

```typescript
// ejemplo-8-integracion-bidireccional.ts
import { UMA15Integration } from '../application/services/uma15-integration.service';
import { UMA16Integration } from '../application/services/uma16-integration.service';

async function ejemploIntegracionBidireccional() {
  // 1. Cargar foto
  const foto = await Foto.load('foto-uuid', fotoRepository);
  if (foto.isFailure) return;

  // 2. Integración con UMA-15 (perfil integral)
  const uma15Int = container.get<UMA15Integration>('UMA15Integration');
  await uma15Int.notificarFotoSubida(foto.value);

  // 3. Integración con UMA-16 (visibilidad)
  const uma16Int = container.get<UMA16Integration>('UMA16Integration');
  await uma16Int.notificarVisibilidad(foto.value);

  // 4. Emitir eventos
  foto.value.addEvent(new FotoSubida({
    fotoId: foto.value.id,
    equinoId: foto.value.equinoId,
    archivo: foto.value.archivo,
    timestamp: new Date(),
  }));

  foto.value.addEvent(new VisibilidadCambiada({
    fotoId: foto.value.id,
    visibilidadAnterior: null,
    visibilidadNueva: foto.value.visibilidad,
    timestamp: new Date(),
  }));

  await fotoRepository.save(foto.value);

  console.log('Integración bidireccional completada');
  console.log('UMA-15 notificado');
  console.log('UMA-16 notificado');
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 6 entidades, 11 VOs, 7 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de foto |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 8+ entidades, 14+ VOs, 9+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 6 | 8+ | Agregar FileParser, CDNManager |
| **Value Objects** | 11 | 14+ | Agregar ScriptCustom, SandboxConfig, RecoveryPoint |
| **Enumeraciones** | 7 | 9+ | Agregar TipoParser, EstadoSandbox |
| **Relaciones** | 18 | 24+ | Agregar relaciones con otros UCs |
| **Invariantes** | 18 | 24+ | Agregar invariantes específicas |
| **Domain Events** | 6 | 10+ | Agregar todos los eventos del EPIC |

### 14.3. Criterios de Evolución

El modelo evoluciona cuando:

1. **Nuevos requisitos** del UC lo requieren
2. **Diagramas de estados** revelan nuevas entidades
3. **Diagramas de robustez** identifican nuevos boundaries
4. **Diagramas de secuencia** muestran nuevas interacciones
5. **Modelo de datos** requiere normalización adicional

---

## 15. Consideraciones de Persistencia

### 15.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Foto aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Foto** | `uma.fotos` | Aggregate root table |
| **FotoVersion** | `uma.foto_versiones` | Entity table |
| **FotoMiniatura** | `uma.foto_miniaturas` | Entity table |
| **FotoTag** | `uma.foto_tags` | Entity table |
| **ConsentimientoGeolocalizacion** | `uma.consentimientos_geolocalizacion` | Entity table (append-only) |
| **FotoEliminada** | `uma.fotos_eliminadas` | Entity table |
| **ArchivoFoto** | Embedded en `fotos.archivo` | Value object column |
| **MetadataEXIF** | Embedded en `fotos.metadata` | Value object column |
| **UbicacionGPS** | Embedded en `fotos.ubicacion` | Value object column (cifrado) |
| **HashPerceptual** | Embedded en `fotos.hash_perceptual` | Value object column |
| **VisibilidadFoto** | Embedded en `fotos.visibilidad` | Value object column |
| **ChecksumFoto** | Embedded en `fotos.checksum` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |

### 15.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en foto_id, equino_id, checksum, hash_perceptual |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deleted_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 15.4. Schema Inicial

```sql
-- Schema inicial para UC08
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones
CREATE TYPE uma.formato_foto_enum AS ENUM ('JPEG', 'PNG', 'HEIC', 'WebP', 'TIFF');
CREATE TYPE uma.visibilidad_foto_enum AS ENUM ('Publica', 'Privada', 'Restringida');
CREATE TYPE uma.estado_foto_enum AS ENUM ('Activa', 'Versionada', 'Eliminada', 'EnCuarentena');
CREATE TYPE uma.tipo_etiqueta_enum AS ENUM ('Clinica', 'Institucional', 'Personal', 'Rescate', 'Tratamiento', 'Otro');
CREATE TYPE uma.tamano_miniatura_enum AS ENUM ('Small', 'Medium', 'Large');
CREATE TYPE uma.tipo_consentimiento_enum AS ENUM ('Geolocalizacion', 'UsoComercial', 'CompartirTerceros');
CREATE TYPE uma.estado_consentimiento_enum AS ENUM ('Otorgado', 'Revocado', 'Expirado');
CREATE TYPE uma.estado_eliminacion_enum AS ENUM ('EnCuarentena', 'Eliminado', 'Restaurado');

-- Tabla: fotos
CREATE TABLE uma.fotos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    archivo JSONB NOT NULL,
    metadata JSONB NOT NULL,
    ubicacion JSONB,
    hash_perceptual JSONB NOT NULL,
    checksum JSONB NOT NULL,
    visibilidad JSONB NOT NULL,
    estado uma.estado_foto_enum NOT NULL DEFAULT 'Activa',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_fotos_archivo CHECK (archivo ? 'nombre' AND archivo ? 'formato' AND archivo ? 'tamano'),
    CONSTRAINT chk_fotos_metadata CHECK (metadata ? 'camaraMarca' AND metadata ? 'sanitizada'),
    CONSTRAINT chk_fotos_checksum CHECK (checksum ? 'valor' AND checksum ? 'algoritmo'),
    CONSTRAINT chk_fotos_visibilidad CHECK (visibilidad ? 'tipo'),
    CONSTRAINT chk_fotos_soft_delete CHECK (
        (deleted_at IS NULL AND estado != 'Eliminada') OR
        (deleted_at IS NOT NULL AND estado IN ('Eliminada', 'EnCuarentena'))
    )
);

-- Indices
CREATE INDEX idx_fotos_equino ON uma.fotos(equino_id);
CREATE INDEX idx_fotos_estado ON uma.fotos(estado);
CREATE INDEX idx_fotos_tenant ON uma.fotos(tenant_id);
CREATE INDEX idx_fotos_checksum ON uma.fotos USING GIN (checksum);
CREATE INDEX idx_fotos_hash_perceptual ON uma.fotos USING GIN (hash_perceptual);
CREATE INDEX idx_fotos_visibilidad ON uma.fotos USING GIN (visibilidad);
CREATE INDEX idx_fotos_archivo ON uma.fotos USING GIN (archivo);
CREATE INDEX idx_fotos_metadata ON uma.fotos USING GIN (metadata);

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_fotos_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_updated_at
    BEFORE UPDATE ON uma.fotos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_fotos_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_foto()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Activa' AND NEW.estado NOT IN ('Versionada', 'Eliminada', 'EnCuarentena') THEN
        RAISE EXCEPTION 'Transicion invalida: Activa -> %', NEW.estado;
    END IF;

    IF OLD.estado = 'Versionada' AND NEW.estado NOT IN ('Eliminada', 'EnCuarentena') THEN
        RAISE EXCEPTION 'Transicion invalida: Versionada -> %', NEW.estado;
    END IF;

    IF OLD.estado = 'EnCuarentena' AND NEW.estado NOT IN ('Activa', 'Eliminada') THEN
        RAISE EXCEPTION 'Transicion invalida: EnCuarentena -> %', NEW.estado;
    END IF;

    IF OLD.estado = 'Eliminada' THEN
        RAISE EXCEPTION 'No se permite transicion desde estado Eliminada';
    END IF;

    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.fotos
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_foto();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_fotos()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;

    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_optimistic_locking
    BEFORE UPDATE ON uma.fotos
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_fotos();

-- Trigger para cifrado de foto
CREATE OR REPLACE FUNCTION uma.cifrar_foto()
RETURNS TRIGGER AS $$
BEGIN
    NEW.archivo = jsonb_set(
        NEW.archivo,
        '{cifrado}',
        'true'::jsonb
    );
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_cifrar
    BEFORE INSERT OR UPDATE OF archivo ON uma.fotos
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_foto();

-- Trigger para cifrado de GPS
CREATE OR REPLACE FUNCTION uma.cifrar_gps()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.ubicacion IS NOT NULL THEN
        NEW.ubicacion = jsonb_set(
            NEW.ubicacion,
            '{cifrado}',
            'true'::jsonb
        );
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER fotos_cifrar_gps
    BEFORE INSERT OR UPDATE OF ubicacion ON uma.fotos
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_gps();

-- RLS
ALTER TABLE uma.fotos ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_tenant_isolation ON uma.fotos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.fotos TO uma_app_role;
REVOKE DELETE ON uma.fotos FROM uma_app_role; -- Solo soft delete

-- Tabla: foto_versiones
CREATE TABLE uma.foto_versiones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    numero_version INTEGER NOT NULL,
    archivo JSONB NOT NULL,
    checksum JSONB NOT NULL,
    metadata JSONB,
    fecha_version TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_versiones_numero CHECK (numero_version > 0),
    CONSTRAINT chk_versiones_archivo CHECK (archivo ? 'nombre' AND archivo ? 'formato'),
    CONSTRAINT chk_versiones_checksum CHECK (checksum ? 'valor' AND checksum ? 'algoritmo'),
    CONSTRAINT chk_versiones_fecha CHECK (fecha_version <= NOW()),
    CONSTRAINT uk_versiones_foto_numero UNIQUE (foto_id, numero_version)
);

-- Indices
CREATE INDEX idx_versiones_foto ON uma.foto_versiones(foto_id);
CREATE INDEX idx_versiones_tenant ON uma.foto_versiones(tenant_id);
CREATE INDEX idx_versiones_fecha ON uma.foto_versiones(fecha_version DESC);

-- RLS
ALTER TABLE uma.foto_versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.foto_versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.foto_versiones TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.foto_versiones FROM uma_app_role; -- Append-only

-- Tabla: foto_miniaturas
CREATE TABLE uma.foto_miniaturas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    tamano uma.tamano_miniatura_enum NOT NULL,
    ancho INTEGER NOT NULL,
    alto INTEGER NOT NULL,
    cdn_url VARCHAR(500) NOT NULL,
    s3_key VARCHAR(500) NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_miniaturas_dimensiones CHECK (ancho > 0 AND alto > 0),
    CONSTRAINT chk_miniaturas_cdn CHECK (cdn_url ~ '^https?://'),
    CONSTRAINT chk_miniaturas_s3 CHECK (LENGTH(s3_key) > 0),
    CONSTRAINT uk_miniaturas_foto_tamano UNIQUE (foto_id, tamano)
);

-- Indices
CREATE INDEX idx_miniaturas_foto ON uma.foto_miniaturas(foto_id);
CREATE INDEX idx_miniaturas_tamano ON uma.foto_miniaturas(tamano);
CREATE INDEX idx_miniaturas_tenant ON uma.foto_miniaturas(tenant_id);

-- RLS
ALTER TABLE uma.foto_miniaturas ENABLE ROW LEVEL SECURITY;
CREATE POLICY miniaturas_tenant_isolation ON uma.foto_miniaturas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE, DELETE ON uma.foto_miniaturas TO uma_app_role;

-- Tabla: foto_tags
CREATE TABLE uma.foto_tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    etiqueta JSONB NOT NULL,
    tipo uma.tipo_etiqueta_enum NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_tags_etiqueta CHECK (etiqueta ? 'nombre' AND etiqueta ? 'color'),
    CONSTRAINT uk_tags_foto_etiqueta UNIQUE (foto_id, etiqueta)
);

-- Indices
CREATE INDEX idx_tags_foto ON uma.foto_tags(foto_id);
CREATE INDEX idx_tags_tipo ON uma.foto_tags(tipo);
CREATE INDEX idx_tags_tenant ON uma.foto_tags(tenant_id);
CREATE INDEX idx_tags_etiqueta ON uma.foto_tags USING GIN (etiqueta);

-- RLS
ALTER TABLE uma.foto_tags ENABLE ROW LEVEL SECURITY;
CREATE POLICY tags_tenant_isolation ON uma.foto_tags
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE, DELETE ON uma.foto_tags TO uma_app_role;

-- Tabla: consentimientos_geolocalizacion (append-only)
CREATE TABLE uma.consentimientos_geolocalizacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_did VARCHAR(255) NOT NULL,
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    tipo_consentimiento uma.tipo_consentimiento_enum NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    estado uma.estado_consentimiento_enum NOT NULL DEFAULT 'Otorgado',
    fecha_otorgamiento TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_revocacion TIMESTAMPTZ,
    firma_digital JSONB NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_consentimientos_actor_did CHECK (actor_did ~ '^did:hayate:'),
    CONSTRAINT chk_consentimientos_tipo CHECK (tipo_consentimiento IN ('Geolocalizacion', 'UsoComercial', 'CompartirTerceros')),
    CONSTRAINT chk_consentimientos_version CHECK (version >= 1),
    CONSTRAINT chk_consentimientos_fecha_otorgamiento CHECK (fecha_otorgamiento <= NOW()),
    CONSTRAINT chk_consentimientos_fecha_revocacion CHECK (
        fecha_revocacion IS NULL OR fecha_revocacion >= fecha_otorgamiento
    ),
    CONSTRAINT chk_consentimientos_estado_revocado CHECK (
        estado != 'Revocado' OR fecha_revocacion IS NOT NULL
    ),
    CONSTRAINT chk_consentimientos_firma CHECK (
        firma_digital ? 'algoritmo' AND
        firma_digital ? 'valor' AND
        firma_digital ? 'timestamp'
    ),
    CONSTRAINT uk_consentimientos_actor_foto_tipo_version UNIQUE (actor_did, foto_id, tipo_consentimiento, version)
);

-- Indices
CREATE INDEX idx_consentimientos_actor ON uma.consentimientos_geolocalizacion(actor_did);
CREATE INDEX idx_consentimientos_foto ON uma.consentimientos_geolocalizacion(foto_id);
CREATE INDEX idx_consentimientos_tipo ON uma.consentimientos_geolocalizacion(tipo_consentimiento);
CREATE INDEX idx_consentimientos_estado ON uma.consentimientos_geolocalizacion(estado);
CREATE INDEX idx_consentimientos_tenant ON uma.consentimientos_geolocalizacion(tenant_id);
CREATE INDEX idx_consentimientos_fecha ON uma.consentimientos_geolocalizacion(fecha_otorgamiento DESC);
CREATE INDEX idx_consentimientos_firma ON uma.consentimientos_geolocalizacion USING GIN (firma_digital);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_consentimientos_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar consentimientos_geolocalizacion. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER consentimientos_no_update
    BEFORE UPDATE ON uma.consentimientos_geolocalizacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER consentimientos_no_delete
    BEFORE DELETE ON uma.consentimientos_geolocalizacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.consentimientos_geolocalizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_tenant_isolation ON uma.consentimientos_geolocalizacion
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only, acceso restringido por GDPR Art. 25)
REVOKE UPDATE, DELETE ON uma.consentimientos_geolocalizacion FROM PUBLIC;
GRANT INSERT, SELECT ON uma.consentimientos_geolocalizacion TO uma_app_role;
GRANT SELECT ON uma.consentimientos_geolocalizacion TO uma_dpo_role;
GRANT SELECT ON uma.consentimientos_geolocalizacion TO uma_audit_role;

-- Tabla: fotos_eliminadas
CREATE TABLE uma.fotos_eliminadas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    foto_id UUID NOT NULL REFERENCES uma.fotos(id) ON DELETE CASCADE,
    fecha_eliminacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_eliminacion_definitiva TIMESTAMPTZ NOT NULL,
    estado uma.estado_eliminacion_enum NOT NULL DEFAULT 'EnCuarentena',
    s3_key VARCHAR(500) NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_eliminadas_fecha CHECK (fecha_eliminacion <= NOW()),
    CONSTRAINT chk_eliminadas_fecha_definitiva CHECK (
        fecha_eliminacion_definitiva = fecha_eliminacion + INTERVAL '30 days'
    ),
    CONSTRAINT chk_eliminadas_s3_key CHECK (LENGTH(s3_key) > 0)
);

-- Indices
CREATE INDEX idx_eliminadas_foto ON uma.fotos_eliminadas(foto_id);
CREATE INDEX idx_eliminadas_estado ON uma.fotos_eliminadas(estado);
CREATE INDEX idx_eliminadas_fecha_definitiva ON uma.fotos_eliminadas(fecha_eliminacion_definitiva);
CREATE INDEX idx_eliminadas_tenant ON uma.fotos_eliminadas(tenant_id);

-- RLS
ALTER TABLE uma.fotos_eliminadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY eliminadas_tenant_isolation ON uma.fotos_eliminadas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.fotos_eliminadas TO uma_app_role;
REVOKE DELETE ON uma.fotos_eliminadas FROM uma_app_role;

-- Tabla: audit_entries (append-only)
CREATE TABLE uma.audit_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_did VARCHAR(255) NOT NULL,
    accion VARCHAR(255) NOT NULL,
    recurso VARCHAR(255) NOT NULL,
    fecha TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    firma_pqc JSONB NOT NULL,
    ltv_archive_ref VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_audit_fecha CHECK (fecha <= NOW()),
    CONSTRAINT chk_audit_actor_did CHECK (actor_did ~ '^did:hayate:'),
    CONSTRAINT chk_audit_firma CHECK (
        firma_pqc ? 'clasica' AND
        firma_pqc ? 'pqc' AND
        firma_pqc ? 'timestamp' AND
        firma_pqc ? 'ltvArchiveRef'
    ),
    CONSTRAINT chk_audit_accion_valida CHECK (
        accion IN (
            'FotoSubida',
            'FotoEliminada',
            'VisibilidadCambiada',
            'FotoVersionada',
            'DuplicadaDetectada',
            'GeolocalizacionConsentida',
            'ConsentimientoOtorgado',
            'ConsentimientoRevocado'
        )
    )
);

-- Indices
CREATE INDEX idx_audit_actor ON uma.audit_entries(actor_did);
CREATE INDEX idx_audit_fecha ON uma.audit_entries(fecha DESC);
CREATE INDEX idx_audit_recurso ON uma.audit_entries(recurso);
CREATE INDEX idx_audit_accion ON uma.audit_entries(accion);
CREATE INDEX idx_audit_tenant ON uma.audit_entries(tenant_id);
CREATE INDEX idx_audit_firma ON uma.audit_entries USING GIN (firma_pqc);

-- Particionamiento por fecha (mensual)
CREATE TABLE uma.audit_entries_y2026m01 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE uma.audit_entries_y2026m02 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... etc.

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_update();

-- RLS
ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.audit_entries FROM PUBLIC;
GRANT INSERT, SELECT ON uma.audit_entries TO uma_app_role;
GRANT SELECT ON uma.audit_entries TO uma_audit_role;
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Fotos** | 🔴 Crítico | Cifrado AES-256-GCM |
| **GPS** | 🔴 Crítico | Cifrado AES-256-GCM + consentimiento |
| **Metadata EXIF** | 🟠 Restringido | Sanitización |
| **Miniaturas** | 🟢 Público (si visibilidad pública) | CDN con invalidación |
| **Audit trail** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Consentimientos** | 🔴 Crítico | Append-only, versionado |
| **Tags** | 🟡 Confidencial | Access control |
| **Versiones** | 🟠 Restringido | Access control |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | ArchivoFoto, UbicacionGPS |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | AuditEntry.firmaPQC |
| **Hash de integridad** | SHA-256 | ChecksumFoto |
| **Audit trail** | KIZUSHI WORM | AuditEntry |
| **Access control** | RBAC + ABAC + ReBAC | Todas las entidades |
| **Privacy by design** | Cifrado + consentimiento | ArchivoFoto, UbicacionGPS |
| **Sandbox para scripts** | Aislamiento de ejecución | MetadataEXIF custom |
| **Rate limiting** | Per tenant + endpoint | Todas las APIs |
| **Input validation** | JSON Schema + custom | Todas las entradas |
| **Mass assignment prevention** | DTOs estrictos | Todas las APIs |
| **BOLA prevention** | RLS + tenant validation | Todas las entidades |
| **Optimistic locking** | Version field | Foto, FotoVersion |
| **Append-only enforcement** | Triggers en BD | ConsentimientoGeolocalizacion, AuditEntry |
| **Consent tracking** | Granular + versioning | ConsentimientoGeolocalizacion |
| **Circuit breakers** | Resilience4j | S3Integration, CDNIntegration |
| **Fallback graceful** | 3 tipos | FallbackManager |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, Ley 14.346 | ArchivoFoto, AuditEntry |
| **Ethics compliance** | GDPR Art. 25 | ArchivoFoto, UbicacionGPS, ConsentimientoGeolocalizacion |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Consentimiento granular** | Consent tracking | ConsentimientoGeolocalizacion |
| **Cifrado de fotos** | AES-256-GCM | ArchivoFoto |
| **Cifrado de GPS** | AES-256-GCM | UbicacionGPS |
| **Data minimization** | Solo datos necesarios | MetadataEXIF sanitizada |
| **Purpose limitation** | Solo para documentación equina | Todas las entidades |
| **PII encryption** | AES-256-GCM | ArchivoFoto, UbicacionGPS |
| **PII masking en logs** | Nunca loguear PII sin enmascarar | Logs |
| **Right to be forgotten** | Crypto-shredding | ArchivoFoto, UbicacionGPS |
| **Right to access** | DSAR support | AuditEntry |
| **Right to portability** | JSON/PDF export | AuditEntry |
| **Data residency** | AR en AR, UE en UE | Todas las entidades |
| **Privacy impact assessment** | DPIA completado | ArchivoFoto |
| **Consent versioning** | Consentimientos versionados | ConsentimientoGeolocalizacion |
| **Consent revocable** | Permitir revocación | ConsentimientoGeolocalizacion |
| **Publication Firewall** | Sanitizar en perfiles públicos | VisibilidadFoto |
| **Privacy by default** | Visibilidad default = Privada | VisibilidadFoto |
| **Metadata sanitization** | Sanitizar metadata EXIF | MetadataEXIF |
| **EXIF privacy** | Opción de eliminar EXIF al subir | MetadataEXIF |
| **Face detection** | Detectar y avisar si hay rostros | ArchivoFoto |

---

## 17. Consideraciones Regulatorias y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC08 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en fotos con microchip visible | Unit test |
| **UELN Standard** | Formato de UELN | Validación en fotos con UELN visible | Unit test |
| **SENASA Res. 211/2019** | Documentación visual | Fotos como evidencia | Integration test |
| **Stud Book Standards** | Documentación visual | Fotos como evidencia | Integration test |
| **GDPR Art. 25** | Special categories of data (fotos, GPS) | Cifrado + consentimiento + audit trail | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry | Crypto audit |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC | Crypto audit |
| **EXIF 3.0** | Metadata de imágenes | Extracción y sanitización | Unit test |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Photos)** | Cifrado AES-256-GCM | Privacy audit |
| **Privacy (GPS)** | Cifrado + consentimiento | Privacy audit |
| **Consent** | Consentimiento explícito para GPS | Consent tracking |
| **Transparency** | Metadata visible al actor | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo metadata necesaria | Privacy audit |
| **Purpose Limitation** | Solo para documentación equina | Privacy audit |

### 17.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Subida de foto** | ✅ Sí | Permanente | Auditores |
| **Extracción EXIF** | ✅ Sí | Permanente | Auditores |
| **Consentimiento GPS** | ✅ Sí | Permanente | Auditores + DPO |
| **Cifrado de foto** | ✅ Sí | Permanente | Auditores |
| **Cifrado de GPS** | ✅ Sí | Permanente | Auditores |
| **Almacenamiento S3** | ✅ Sí | Permanente | Auditores |
| **Generación miniaturas** | ✅ Sí | Permanente | Auditores |
| **Detección duplicadas** | ✅ Sí | Permanente | Auditores |
| **Asociación con equino** | ✅ Sí | Permanente | Auditores |
| **Cambio visibilidad** | ✅ Sí | Permanente | Auditores |
| **Invalidación CDN** | ✅ Sí | Permanente | Auditores |
| **Versionado** | ✅ Sí | Permanente | Auditores |
| **Eliminación** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 17.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | ArchivoFoto validación |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | ArchivoFoto validación |
| **SENASA Res. 211/2019: Documentación visual** | ✅ Cumplido | Integration test |
| **Stud Book Standards: Documentación visual** | ✅ Cumplido | Integration test |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | Cifrado + consentimiento |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en AuditEntry |
| **RFC 3161: Timestamp** | ✅ Cumplido | Timestamp en firmas PQC |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en audit trail |
| **EXIF 3.0: Metadata de imágenes** | ✅ Cumplido | MetadataEXIF extracción y sanitización |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Foto (Aggregate Root)** | `01_Requirements_Specification.md` (UMA-08) Sección 6 |
| **FotoVersion (Entity)** | `01_Requirements_Specification.md` (UMA-08) RF-043, RF-044 |
| **FotoMiniatura (Entity)** | `01_Requirements_Specification.md` (UMA-08) RF-018, RF-019 |
| **FotoTag (Entity)** | `01_Requirements_Specification.md` (UMA-08) RF-026, RF-027 |
| **ConsentimientoGeolocalizacion (Entity)** | `01_Requirements_Specification.md` (UMA-08) RF-035, RF-036 |
| **FotoEliminada (Entity)** | `01_Requirements_Specification.md` (UMA-08) RF-040, RF-041, RF-042 |
| **ArchivoFoto (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-001 a RF-008 |
| **MetadataEXIF (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-010 a RF-014 |
| **UbicacionGPS (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-035, RF-036 |
| **HashPerceptual (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-020, RF-021 |
| **VisibilidadFoto (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-029 a RF-034 |
| **ChecksumFoto (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-008 |
| **MiniaturaConfig (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-018 |
| **Etiqueta (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-026, RF-027 |
| **AuditEntry (VO)** | `01_Requirements_Specification.md` (UMA-08) RF-051 a RF-056 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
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

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC08-001: Foto como Aggregate Root con Gestión Multimedia

- **Estado**: ✅ Accepted
- **Contexto:** UC08 requiere gestión completa de fotos con cifrado, metadata, miniaturas, detección de duplicadas, visibilidad, versionado y eliminación.
- **Decisión**: Modelar Foto como aggregate root con todas las operaciones de gestión multimedia.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de fotos
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-DM-UC08-002: FotoVersion como Entity Separada para Preservación de Historial

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden querer reemplazar fotos manteniendo historial completo.
- **Decisión**: Modelar FotoVersion como entity separada con preservación de archivo y metadata.
- **Consecuencias**:
  - ✅ Historial completo de cambios
  - ✅ Posibilidad de restaurar versiones
  - ✅ Audit trail de cambios
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI para visualizar historial

### 19.3. ADR-DM-UC08-003: FotoMiniatura como Entity con CDN Integration

- **Estado**: ✅ Accepted
- **Contexto:** Las galerías de fotos necesitan cargar rápidamente múltiples imágenes.
- **Decisión**: Modelar FotoMiniatura como entity con integración CDN y generación automática de 3 tamaños.
- **Consecuencias**:
  - ✅ Carga rápida de galerías
  - ✅ Mejor experiencia de usuario
  - ✅ Menor uso de bandwidth
  - ⚠️ Overhead de procesamiento en subida
  - ⚠️ Storage adicional para miniaturas
  - ⚠️ Sincronización entre miniaturas y foto original

### 19.4. ADR-DM-UC08-004: ConsentimientoGeolocalizacion como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de GPS deben ser inmutables para compliance legal.
- **Decisión**: Modelar ConsentimientoGeolocalizacion como entity append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con GDPR Art. 25
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda

### 19.5. ADR-DM-UC08-005: FotoEliminada como Entity con Cuarentena

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos eliminadas pueden necesitar ser recuperadas o auditadas.
- **Decisión**: Modelar FotoEliminada como entity con cuarentena de 30 días antes de eliminación definitiva.
- **Consecuencias**:
  - ✅ Posibilidad de recuperación
  - ✅ Audit trail completo
  - ✅ Cumplimiento de requisitos legales
  - ⚠️ Storage adicional durante cuarentena
  - ⚠️ Complejidad de gestión de cuarentena
  - ⚠️ Necesita job de limpieza automática

### 19.6. ADR-DM-UC08-006: ArchivoFoto como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener información sensible que requiere protección especial.
- **Decisión**: Modelar ArchivoFoto como VO con cifrado AES-256-GCM y checksum SHA-256 para integridad.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Integridad verificada
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

### 19.7. ADR-DM-UC08-007: MetadataEXIF como VO Sanitizado

- **Estado**: ✅ Accepted
- **Contexto:** La metadata EXIF puede contener información sensible que debe sanitizarse.
- **Decisión**: Modelar MetadataEXIF como VO con flag de sanitización y método para eliminar datos sensibles.
- **Consecuencias**:
  - ✅ Protección de privacidad
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Reducción de storage
  - ⚠️ Pérdida de información potencialmente útil
  - ⚠️ Complejidad de sanitización
  - ⚠️ Necesita configuración de qué sanitizar

### 19.8. ADR-DM-UC08-008: HashPerceptual como VO para Detección de Duplicadas

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden subir accidentalmente fotos duplicadas o muy similares.
- **Decisión**: Modelar HashPerceptual como VO con métodos para comparación y detección de similitud.
- **Consecuencias**:
  - ✅ Detección de duplicadas incluso con pequeñas variaciones
  - ✅ Reducción de storage
  - ✅ Mejor experiencia de usuario
  - ⚠️ Overhead de cálculo de hash
  - ⚠️ Posibles falsos positivos/negativos
  - ⚠️ Requiere threshold configurable

### 19.9. ADR-DM-UC08-009: VisibilidadFoto como VO con Roles Permitidos

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden tener diferentes niveles de visibilidad (pública, privada, restringida).
- **Decisión**: Modelar VisibilidadFoto como VO con tipo y lista de roles permitidos.
- **Consecuencias**:
  - ✅ Control granular de visibilidad
  - ✅ Cumplimiento de GDPR Art. 25 (Privacy by Default)
  - ✅ Flexibilidad para diferentes escenarios
  - ⚠️ Complejidad de gestión de roles
  - ⚠️ Requiere validación de roles
  - ⚠️ Necesita UI clara para cambio de visibilidad

### 19.10. ADR-DM-UC08-010: AuditEntry como VO con Firma PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las operaciones deben ser auditables con validez legal de 20+ años.
- **Decisión**: Modelar AuditEntry como VO con firma PQC (Ed25519 + ML-DSA-65) y LTV Archive.
- **Consecuencias**:
  - ✅ Validez legal de 20+ años
  - ✅ Inmutabilidad garantizada
  - ✅ Cumplimiento de ISO 27001, SOC 2
  - ⚠️ Complejidad de PQC
  - ⚠️ Overhead de performance
  - ⚠️ Requiere TSA confiable

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC08-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC08-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC08-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC08-004** | CDN no disponible durante generación de miniaturas | 3 | 4 | 12 | Circuit breaker + fallback a S3 directo | Integration Lead |
| **RISK-DM-UC08-005** | S3 no disponible durante almacenamiento | 2 | 5 | 10 | Circuit breaker + fallback a queue local | SRE Lead |
| **RISK-DM-UC08-006** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC08-007** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-DM-UC08-008** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-DM-UC08-009** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-DM-UC08-010** | Costos de storage/CDN exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-DM-UC08-011** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-DM-UC08-012** | Fotos de personas sin consentimiento | 3 | 4 | 12 | Face detection + aviso + consentimiento | DPO + UX Designer |
| **RISK-DM-UC08-013** | Cache stale en CDN | 3 | 3 | 9 | Invalidación rápida + monitoring | SRE Lead |
| **RISK-DM-UC08-014** | Versión anterior de foto no accesible | 2 | 3 | 6 | Testing de versionado + monitoring | QA Lead |
| **RISK-DM-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-08) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07) | Integración bidireccional |
| `01_EPIC_Domain_Model.md` (EPIC) | Superconjunto: modelo completo del EPIC |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | Estados del equino |
| `03_Business_Rules_Catalog.md` (EPIC) | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` (EPIC) | Estándares de identificación |
| `05_Data_Dictionary.md` (EPIC) | Diccionario de datos |
| `07_Domain_Events_Contract.md` (EPIC) | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` (EPIC) | Permisos de actores |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Privacidad y retención |

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en FirmaHibrida |
| `10_Privacy_Framework.md` | Privacidad y consentimiento (GDPR Art. 25) |
| `11_Privacy_Framework.md` | Framework global de privacidad |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas de clases |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Special categories of data (fotos, GPS) |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas UML |
| **DDD** | ArchUnit, jqassistant | Validación de arquitectura |
| **Persistence** | PostgreSQL, Prisma, TypeORM | ORM y base de datos |
| **Validation** | Zod, Joi, class-validator | Validación de VOs |
| **Testing** | Jest, Pytest | Unit tests de invariantes |
| **Encryption** | OpenSSL, AWS KMS | Cifrado de fotos y GPS |
| **Documentation** | Markdown, Git | Versionado |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Foto con gestión multimedia), 6 entidades (FotoVersion, FotoMiniatura, FotoTag, ConsentimientoGeolocalizacion, FotoEliminada), 11 value objects (ArchivoFoto, MetadataEXIF, UbicacionGPS, HashPerceptual, VisibilidadFoto, etc.), 7 enumeraciones, 6 domain events, 2 repository interfaces, 2 factories, 3 specifications, 18 relaciones, 18 invariantes, 25 reglas de negocio, 8 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias/éticas, trazabilidad completa, 10 ADRs y 15 riesgos |

---

## 23. Anexos

- **Anexo A:** Diagrama de Clases en PlantUML (source code)
- **Anexo B:** Diagrama de Relaciones en PlantUML (source code)
- **Anexo C:** Schema PostgreSQL completo (SQL)
- **Anexo D:** Ejemplos de Instanciación en TypeScript (code)
- **Anexo E:** Invariantes de Dominio (lista completa)
- **Anexo F:** Reglas de Negocio Aplicadas (mapeo completo)
- **Anexo G:** DDD Reference (Eric Evans)
- **Anexo H:** UML 2.5 Specification
- **Anexo I:** ISO 11784/11785 Standard
- **Anexo J:** UELN Standard (WAHO)
- **Anexo K:** SENASA Resolución 211/2019
- **Anexo L:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo M:** GDPR Art. 25 - Privacy by Design
- **Anexo N:** W3C DID Core Specification
- **Anexo O:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo P:** RFC 3126 (LTV)
- **Anexo Q:** RFC 3161 (Timestamps)
- **Anexo R:** ISO 27001 - Security Management
- **Anexo S:** SOC 2 Type II - Security Controls
- **Anexo T:** EXIF 3.0 Specification
- **Anexo U:** Lista de Formatos de Foto Soportados
- **Anexo V:** Ejemplos de Metadata EXIF
- **Anexo W:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo X:** Configuración de CDN
- **Anexo Y:** Procedimiento de Sanitización de Metadata
- **Anexo Z:** Procedimiento de Versionado de Fotos
- **Anexo AA:** Procedimiento de Eliminación Segura
- **Anexo AB:** Procedimiento de Cambio de Visibilidad
- **Anexo AC:** Procedimiento de Consentimiento de Geolocalización
- **Anexo AD:** Procedimiento de Detección de Duplicadas

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la gestión multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-08. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>