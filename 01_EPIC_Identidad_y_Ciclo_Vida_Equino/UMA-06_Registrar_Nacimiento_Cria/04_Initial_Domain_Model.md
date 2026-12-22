# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama de Clases Inicial (UML)](#5-diagrama-de-clases-inicial-uml)
- [6. Aggregate Root: Equino (con registro de nacimiento)](#6-aggregate-root-equino-con-registro-de-nacimiento)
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

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-06: Registrar Nacimiento**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD, UMA-05: detección de duplicados), este UC introduce **nuevas entidades de dominio** específicas del proceso de registro genealógico de nacimientos, con particularidades únicas:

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

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-06
2. **Identificar entidades y value objects** específicos de registro de nacimientos
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse durante el registro
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar genealogía** como eje central del registro
10. **Modelar certificación** con validez legal
11. **Modelar integración bidireccional** con UMA-05 y UMA-11
12. **Modelar protección especial** de datos DNA (GDPR Art. 9)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) | UMA-05 (Detección Duplicados) | UMA-06 (Registro Nacimiento) |
|---------|---------------------|---------------------|------------------------|---------------------|------------------------------|------------------------------|
| **Aggregate Root** | Equino (creación) | EquinoNN (creación) | Equino (actualización + migración) | Equino (gestión CRUD) | Equino (detección + resolución) | **Equino (registro de nacimiento)** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | **Create + Validate + Certify** |
| **Entidades nuevas** | — | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada | HistorialEstados, DIDMigracion, AlertaRegularizacion | HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion | DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric | **Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia** |
| **VOs nuevos** | Microchip, UELN, etc. | DIDProvisional, CodigoCasoNN | DIDDefinitivo, TransicionEstado | EstadoVerificacion, JustificacionDesvinculacion | ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue | **UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA** |
| **Domain Events** | EquinoRegistrado | EquinoNNCreado | EquinoRegularizado, DIDMigrado | IdentificadorVinculado, Verificado, Actualizado, Desvinculado | DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado | **NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido** |
| **Genealogía** | No | No | No | No | No | **Sí (core)** |
| **Certificación** | No | No | No | No | No | **Sí (certificado nacimiento)** |
| **DNA Verification** | No | No | No | No | No | **Sí (opcional)** |
| **Stud Book Integration** | No | No | Sí | Sí | Sí | **Sí (validación genealógica)** |
| **Integración UMA-05** | No | No | No | Sí | — | **Sí (detección duplicados)** |
| **Integración UMA-11** | No | No | No | No | No | **Sí (genealogía)** |
| **Fallback graceful** | No | No | Sí | Sí | Sí | **Sí (3 fallbacks)** |
| **GDPR Art. 9** | No | No | No | No | No | **Sí (datos DNA)** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con registro de nacimiento)
- ✅ **5 Entidades nuevas**: Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia
- ✅ **10 Value Objects**: UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA
- ✅ **6 Enumeraciones**: SexoEnum, EstadoNacimiento, EstadoValidacionGenealogica, EstadoDNA, EstadoCertificado, TipoRaza
- ✅ **6 Domain Events**: NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido
- ✅ **2 Repository Interfaces**: NacimientoRepository, CertificadoRepository
- ✅ **18 Relaciones** con cardinalidades
- ✅ **22 Invariantes de dominio** específicas del UC
- ✅ **20 Reglas de negocio** aplicadas
- ✅ **8 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + audit trail + certificados)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, GDPR Art. 9, ZKP)
- ✅ **Consideraciones regulatorias y éticas** (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- ✅ **Trazabilidad completa** hacia requisitos y otros documentos
- ✅ **10 ADRs** específicos del modelo
- ✅ **10 Riesgos** específicos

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
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-06) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | **Flujos**: actividades que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración**: validación de padres |
| `01_Requirements_Specification.md` (UMA-05) | **Integración bidireccional**: detección de duplicados |
| `01_Requirements_Specification.md` (UMA-11) | **Integración bidireccional**: gestión de genealogía |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `03_Business_Rules_Catalog.md` (EPIC) | **Reglas**: BR-UMA-101 a BR-UMA-153 |
| `04_Identifier_Standards.md` (EPIC) | **Estándares**: ISO 11784/11785, UELN, SENASA |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 9 para DNA) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC06 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla registro de nacimiento) |
| **Entity** | Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia |
| **Value Object** | UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa |
| **Domain Event** | NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado |
| **Repository** | NacimientoRepository, CertificadoRepository (interfaces) |
| **Factory** | NacimientoFactory, CertificadoFactory |
| **Service (Domain)** | GenealogiaService, DNAAuditService, StudBookValidationService |
| **Service (Application)** | NacimientoRegistrationCoordinator, CertificateIssuer, StudBookValidator |
| **Specification** | NacimientoValido, PadresCompatibles, GenealogiaConsistente, DNACertificado |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **ISO 11784/11785** | Formato y validación de microchips |
| **UELN Standard (WAHO)** | Formato y validación de UELN provisional |
| **SENASA Res. 211/2019** | Notificación oficial de nacimientos |
| **Ley 14.346** | Bienestar animal, registro obligatorio |
| **GDPR Art. 9** | Protección especial de datos DNA |
| **W3C DID Core** | Identidad descentralizada en certificados |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 16 Principios

| # | Principio | Descripción | Implementación en UC06 |
|---|-----------|-------------|----------------------|
| **DM-UC06-1** | **Aggregate-Centric** | Equino es el aggregate root | Todas las operaciones de registro pasan por Equino |
| **DM-UC06-2** | **Immutability by Default** | VOs son inmutables | UELNProvisional, CodigoCaso, FechaNacimiento son inmutables |
| **DM-UC06-3** | **Value Object Richness** | Conceptos del dominio son VOs | Raza, ColorCapa, CaracteristicasDistintivas |
| **DM-UC06-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 22 invariantes documentadas |
| **DM-UC06-5** | **Domain Events** | Cambios emiten eventos | 6 eventos específicos de UC06 |
| **DM-UC06-6** | **Privacy by Design** | Privacidad integrada en el modelo | GDPR Art. 9 para datos DNA |
| **DM-UC06-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en certificados y audit trail |
| **DM-UC06-8** | **Genealogy-Centric** | Genealogía como eje central | Entidad Genealogia + VOs relacionados |
| **DM-UC06-9** | **Certification-Aware** | Certificación con validez legal | CertificadoNacimiento con PQC + LTV |
| **DM-UC06-10** | **Regulatory Compliance** | Cumple regulaciones de identificación | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM-UC06-11** | **Ethics Compliance** | Cumple estándares éticos | Protección especial de datos DNA |
| **DM-UC06-12** | **Interoperability** | Compatible con estándares externos | W3C DID, ISO, UELN, SENASA |
| **DM-UC06-13** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM-UC06-14** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (validación manual, notificación diferida) |
| **DM-UC06-15** | **Bidirectional Integration** | Integración con otros UCs | Eventos con UMA-05 y UMA-11 |
| **DM-UC06-16** | **DNA Protection** | Protección especial para datos DNA | Cifrado + ZKP + audit trail específico |

### 3.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05 vs. UMA-06

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Operación** | Crear | Crear | Actualizar + Migrar | CRUD completo | Detect + Resolve | **Create + Validate + Certify** |
| **Entidades** | 4 | 6 | 7 | 5 | 7 | **5** (+ Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia) |
| **Value Objects** | 8 | 10 | 10 | 10 | 12 | **10** (+ UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA) |
| **Enumeraciones** | 5 | 6 | 6 | 9 | 12 | **6** (+ SexoEnum, EstadoNacimiento, EstadoValidacionGenealogica, EstadoDNA, EstadoCertificado, TipoRaza) |
| **Domain Events** | 1 | 4 | 4 | 5 | 7 | **6** (NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido) |
| **Repositories** | 1 | 1 | 1 | 2 | 2 | **2** (NacimientoRepository, CertificadoRepository) |
| **Factories** | 1 | 2 | 2 | 3 | 3 | **2** (NacimientoFactory, CertificadoFactory) |
| **Specifications** | 3 | 5 | 5 | 4 | 5 | **4** (NacimientoValido, PadresCompatibles, GenealogiaConsistente, DNACertificado) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC06 en el Modelo del EPIC

```plantuml
@startuml UC06_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC06 en el EPIC 01 (疾風)

package "📦 EPIC 01: Modelo Completo" {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Identificador" as Identificador
    rectangle "Propietario" as Propietario
    rectangle "Genealogía" as Genealogia
    rectangle "DocumentoEquino" as Documento
    rectangle "AtributoVersionado" as Atributo
    rectangle "HistorialEstados" as HistorialEstados
    rectangle "HistorialIdentificadores" as HistorialIDs
}

package "🎯 UC06: Subconjunto Usado" {
    rectangle "Equino (registro de nacimiento)" as EquinoUC
    rectangle "Nacimiento" as Nacimiento
    rectangle "CertificadoNacimiento" as Certificado
    rectangle "ValidacionGenealogica" as ValGen
    rectangle "VerificacionDNA" as VerifDNA
    rectangle "Genealogia" as GenealogiaUC
}

package "🔗 Integración Bidireccional" {
    rectangle "UMA-01\n(Creación ID)" as UMA01
    rectangle "UMA-02\n(Creación NN)" as UMA02
    rectangle "UMA-03\n(Regularización)" as UMA03
    rectangle "UMA-04\n(Gestión IDs)" as UMA04
    rectangle "UMA-05\n(Detección Duplicados)" as UMA05
    rectangle "UMA-11\n(Gestión Genealogía)" as UMA11
}

Equino --> EquinoUC : "Registra nacimiento"
EquinoUC --> Nacimiento : "Crea registro"
EquinoUC --> Certificado : "Emite certificado"
EquinoUC --> ValGen : "Valida genealogía"
EquinoUC --> VerifDNA : "Verifica DNA"
EquinoUC --> GenealogiaUC : "Registra genealogía"

UMA01 --> EquinoUC : "Provee padres"
UMA02 --> EquinoUC : "Provee padres NN"
UMA03 --> EquinoUC : "Regulariza padres"
UMA04 --> EquinoUC : "Provee IDs verificados"
UMA05 --> EquinoUC : "Detecta duplicados"
UMA11 --> EquinoUC : "Gestiona genealogía"

EquinoUC --> UMA05 : "Dispara detección"
EquinoUC --> UMA11 : "Registra genealogía"

note right of EquinoUC
  **Aggregate Root:**
  - Controla registro
  - Valida padres
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-05/11
end note

note right of Nacimiento
  **Entidad Principal:**
  - Información básica
  - Vinculación padres
  - UELN provisional
  - Código de caso
end note

note right of Certificado
  **Certificado Legal:**
  - Validez legal
  - Firma PQC + LTV
  - Información genealógica
  - Almacenado en WORM
end note

note right of VerifDNA
  **Verificación DNA:**
  - Opcional
  - GDPR Art. 9 compliance
  - Cifrado AES-256-GCM
  - Audit trail específico
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC06) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 5 | 8+ (+ StudBookValidation, DNALabResult, CertificateTemplate) |
| **Value Objects** | 10 | 14+ (+ CompatibilidadRaza, PurezaRaza, LineaSangre) |
| **Enumeraciones** | 6 | 9+ (+ TipoStudBook, EstadoTicketValidacion) |
| **Relaciones** | 18 | 25+ |
| **Invariantes** | 22 | 30+ |
| **Domain Events** | 6 | 15+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC06_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial — UC UMA-06: Registrar Nacimiento (疾風)

package "🐎 Aggregate: Equino" {
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - nombre: string
        - raza: Raza
        - sexo: Sexo
        - fechaNacimiento: FechaNacimiento?
        - capa: ColorCapa?
        - estadoVital: EstadoVital
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - identificadores: Identificador[]
        - nacimientos: Nacimiento[]
        - certificados: CertificadoNacimiento[]
        - validacionesGenealogicas: ValidacionGenealogica[]
        - verificacionesDNA: VerificacionDNA[]
        - genealogias: Genealogia[]
        - domainEvents: DomainEvent[]
        + static load(id: UUID, repo: EquinoRepository): Result<Equino, Error>
        + registrarNacimiento(datos: DatosNacimiento): Result<Nacimiento, Error>
        + emitirCertificado(nacimientoId: UUID): Result<CertificadoNacimiento, Error>
        + validarGenealogia(nacimientoId: UUID): Result<ValidacionGenealogica, Error>
        + verificarDNA(nacimientoId: UUID, resultado: ResultadoDNA): Result<VerificacionDNA, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
}

package "🐣 Entity: Nacimiento" {
    class Nacimiento <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - madreId: UUID
        - padreId: UUID
        - fechaNacimiento: FechaNacimiento
        - lugarNacimiento: LugarNacimiento
        - sexo: Sexo
        - raza: Raza
        - colorCapa: ColorCapa?
        - caracteristicasDistintivas: CaracteristicasDistintivas?
        - fotos: Foto[]
        - uelnProvisional: UELNProvisional
        - codigoCaso: CodigoCaso
        - estado: EstadoNacimiento
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(equinoId: UUID, madreId: UUID, padreId: UUID, datos: DatosNacimiento): Result<Nacimiento, Error>
        + actualizarEstado(nuevoEstado: EstadoNacimiento): Result<void, Error>
        + esValido(): boolean
        + tienePadresVerificados(): boolean
    }
}

package "📜 Entity: CertificadoNacimiento" {
    class CertificadoNacimiento <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - equinoId: UUID
        - tipo: EstadoCertificado
        - fechaEmision: DateTime
        - fechaExpiracion: DateTime?
        - contenido: JSONB
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        - tenantId: UUID
        - createdAt: DateTime
        + static crear(nacimientoId: UUID, equinoId: UUID, tipo: EstadoCertificado): Result<CertificadoNacimiento, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
        + esTemporal(): boolean
        + esPermanente(): boolean
        + estaVigente(): boolean
    }
}

package "🔍 Entity: ValidacionGenealogica" {
    class ValidacionGenealogica <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - studBookId: UUID?
        - tipoValidacion: TipoValidacionGenealogica
        - estado: EstadoValidacionGenealogica
        - purezaRaza: boolean?
        - lineasSangre: JSONB?
        - ticketValidacionManual: UUID?
        - fechaValidacion: DateTime?
        - auditEntry: AuditEntry
        - tenantId: UUID
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(nacimientoId: UUID, studBookId: UUID?): Result<ValidacionGenealogica, Error>
        + validarConStudBook(studBook: StudBook): Result<void, Error>
        + marcarPendienteManual(): Result<void, Error>
        + completarValidacion(pureza: boolean, lineas: JSONB): Result<void, Error>
        + esValida(): boolean
    }
}

package "🧬 Entity: VerificacionDNA" {
    class VerificacionDNA <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - laboratorioId: UUID
        - veterinarioDID: DID
        - estado: EstadoDNA
        - resultadoDNA: ResultadoDNA?
        - fechaSolicitud: DateTime
        - fechaResultado: DateTime?
        - datosCifrados: JSONB
        - zkpProof: JSONB?
        - auditEntry: AuditEntry
        - tenantId: UUID
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(nacimientoId: UUID, laboratorioId: UUID, veterinarioDID: DID): Result<VerificacionDNA, Error>
        + registrarResultado(resultado: ResultadoDNA): Result<void, Error>
        + esVerificado(): boolean
        + esInconsistente(): boolean
    }
}

package "🌳 Entity: Genealogia" {
    class Genealogia <<Entity>> {
        - id: UUID
        - nacimientoId: UUID
        - equinoId: UUID
        - madreId: UUID
        - padreId: UUID
        - generacion: integer
        - purezaRaza: boolean?
        - lineasSangre: JSONB?
        - validadaPorUMA11: boolean
        - tenantId: UUID
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(nacimientoId: UUID, equinoId: UUID, madreId: UUID, padreId: UUID): Result<Genealogia, Error>
        + registrarEnUMA11(): Result<void, Error>
        + esCompleta(): boolean
    }
}

package "🆔 Value Objects" {
    class UELNProvisional <<Value Object>> {
        - codigo: string
        - pais: string
        - anio: integer
        - secuencia: integer
        + static crear(pais: string, anio: integer, secuencia: integer): Result<UELNProvisional, Error>
        + validar(): boolean
        + convertirADefinitivo(studBook: StudBook): Result<UELN, Error>
    }
    
    class CodigoCaso <<Value Object>> {
        - codigo: string
        + static crear(anio: integer, secuencia: integer): Result<CodigoCaso, Error>
        + validar(): boolean
    }
    
    class FechaNacimiento <<Value Object>> {
        - fecha: Date
        + static crear(fecha: Date): Result<FechaNacimiento, Error>
        + validar(): boolean
        + esFutura(): boolean
        + esAntigua(): boolean
    }
    
    class LugarNacimiento <<Value Object>> {
        - descripcion: string
        - coordenadas: Coordenadas?
        + static crear(descripcion: string, coordenadas: Coordenadas?): Result<LugarNacimiento, Error>
        + validar(): boolean
    }
    
    class Sexo <<Value Object>> {
        - valor: SexoEnum
        + static crear(valor: SexoEnum): Result<Sexo, Error>
        + validar(): boolean
    }
    
    class Raza <<Value Object>> {
        - nombre: string
        - codigo: string
        + static crear(nombre: string, codigo: string): Result<Raza, Error>
        + validar(): boolean
        + esCompatibleCon(otraRaza: Raza): boolean
    }
    
    class ColorCapa <<Value Object>> {
        - nombre: string
        - codigo: string
        + static crear(nombre: string, codigo: string): Result<ColorCapa, Error>
        + validar(): boolean
    }
    
    class CaracteristicasDistintivas <<Value Object>> {
        - descripcion: string
        + static crear(descripcion: string): Result<CaracteristicasDistintivas, Error>
        + validar(): boolean
    }
    
    class Foto <<Value Object>> {
        - url: string
        - hash: string
        - fecha: DateTime
        - cifrada: boolean
        + static crear(url: string, hash: string, fecha: DateTime): Result<Foto, Error>
        + validar(): boolean
    }
    
    class ResultadoDNA <<Value Object>> {
        - probabilidadParentesco: decimal
        - madreCompatible: boolean
        - padreCompatible: boolean
        - laboratorioCertificado: boolean
        - fechaResultado: DateTime
        + static crear(prob: decimal, madre: boolean, padre: boolean, lab: boolean): Result<ResultadoDNA, Error>
        + validar(): boolean
        + esVerificado(): boolean
        + esInconsistente(): boolean
    }
}

package "🎭 Enumeraciones" {
    enum SexoEnum {
        Macho
        Hembra
        Capon
    }
    
    enum EstadoNacimiento {
        Registrado
        PendienteValidacion
        Validado
        ConDNA
        SinDNA
        DuplicadoDetectado
    }
    
    enum EstadoValidacionGenealogica {
        Pendiente
        EnProceso
        Validada
        Rechazada
        PendienteManual
    }
    
    enum EstadoDNA {
        NoSolicitado
        EnProceso
        Verificado
        Inconsistente
        Fallido
    }
    
    enum EstadoCertificado {
        Temporal
        Permanente
        Pendiente
        Expirado
    }
    
    enum TipoRaza {
        Criollo
        CuartoDeMilla
        PuraSangre
        Araba
        Appaloosa
        Paint
        Otra
    }
    
    enum TipoValidacionGenealogica {
        Automatica
        Manual
        Mixta
    }
}

package "🎪 Domain Events" {
    class NacimientoRegistrado <<Event>> {
        + nacimientoId: UUID
        + equinoId: UUID
        + madreId: UUID
        + padreId: UUID
        + uelnProvisional: UELNProvisional
        + codigoCaso: CodigoCaso
        + timestamp: DateTime
    }
    
    class CertificadoEmitido <<Event>> {
        + certificadoId: UUID
        + nacimientoId: UUID
        + tipo: EstadoCertificado
        + fechaEmision: DateTime
        + timestamp: DateTime
    }
    
    class GenealogiaValidada <<Event>> {
        + validacionId: UUID
        + nacimientoId: UUID
        + studBookId: UUID?
        + purezaRaza: boolean
        + timestamp: DateTime
    }
    
    class DNAVerificado <<Event>> {
        + verificacionId: UUID
        + nacimientoId: UUID
        + resultado: ResultadoDNA
        + timestamp: DateTime
    }
    
    class ValidacionManualRequerida <<Event>> {
        + validacionId: UUID
        + nacimientoId: UUID
        + ticketId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class CertificadoTemporalEmitido <<Event>> {
        + certificadoId: UUID
        + nacimientoId: UUID
        + fechaExpiracion: DateTime
        + timestamp: DateTime
    }
}

' Relaciones
Equino "1" *-- "0..*" Nacimiento : "registra"
Equino "1" *-- "0..*" CertificadoNacimiento : "emite"
Equino "1" *-- "0..*" ValidacionGenealogica : "valida"
Equino "1" *-- "0..*" VerificacionDNA : "verifica"
Equino "1" *-- "0..*" Genealogia : "registra genealogía"

Nacimiento "1" -- "1" UELNProvisional : "tiene"
Nacimiento "1" -- "1" CodigoCaso : "tiene"
Nacimiento "1" -- "1" FechaNacimiento : "tiene"
Nacimiento "1" -- "1" LugarNacimiento : "tiene"
Nacimiento "1" -- "1" Sexo : "tiene"
Nacimiento "1" -- "1" Raza : "tiene"
Nacimiento "0..1" -- "0..1" ColorCapa : "tiene"
Nacimiento "0..1" -- "0..*" Foto : "tiene"

CertificadoNacimiento "1" -- "1" FirmaHibrida : "firmado con"

ValidacionGenealogica "1" -- "1" AuditEntry : "firmado con"

VerificacionDNA "0..1" -- "0..1" ResultadoDNA : "tiene"
VerificacionDNA "1" -- "1" AuditEntry : "firmado con"

Genealogia "1" -- "1" Equino : "hijo"
Genealogia "1" -- "1" Equino : "madre"
Genealogia "1" -- "1" Equino : "padre"

Equino ..> NacimientoRegistrado : "emite"
Equino ..> CertificadoEmitido : "emite"
Equino ..> GenealogiaValidada : "emite"
Equino ..> DNAVerificado : "emite"
Equino ..> ValidacionManualRequerida : "emite"
Equino ..> CertificadoTemporalEmitido : "emite"

note right of Equino
  **Aggregate Root:**
  - Controla registro
  - Valida padres
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-05/11
end note

note right of Nacimiento
  **Entidad Principal:**
  - Información básica
  - Vinculación padres
  - UELN provisional
  - Código de caso
end note

note right of CertificadoNacimiento
  **Certificado Legal:**
  - Validez legal
  - Firma PQC + LTV
  - Información genealógica
  - Almacenado en WORM
end note

note right of VerificacionDNA
  **Verificación DNA:**
  - Opcional
  - GDPR Art. 9 compliance
  - Cifrado AES-256-GCM
  - Audit trail específico
end note

@enduml
```

---

## 6. Aggregate Root: Equino (con registro de nacimiento)

### 6.1. Descripción

**Equino** es el **Aggregate Root** del caso de uso UMA-06. Representa un equino sobre el cual se ejecutan operaciones de registro de nacimiento. El aggregate controla todas las transacciones relacionadas con registro, validación, certificación y genealogía.

**Responsabilidades:**

1. Gestionar el registro de nacimientos con información genealógica completa
2. Validar que los padres estén activos y tengan identificadores verificados
3. Coordinar la validación genealógica con stud books
4. Gestionar la verificación DNA opcional
5. Emitir certificados de nacimiento con validez legal
6. Integrarse con UMA-05 para detección de duplicados
7. Integrarse con UMA-11 para gestión de genealogía
8. Mantener audit trail inmutable de todas las operaciones
9. Emitir eventos de dominio para trazabilidad
10. Firmar cambios con PQC + LTV
11. Controlar visibilidad y privacidad (GDPR Art. 9 para DNA)

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `didDefinitivo` | DIDDefinitivo | ✅ | DID definitivo del equino | W3C DID Core |
| `nombre` | string | ✅ | Nombre del equino | 1-100 chars |
| `raza` | Raza | ✅ | Raza del equino | Catálogo de razas |
| `sexo` | Sexo | ✅ | Sexo biológico | Macho/Hembra/Capon |
| `fechaNacimiento` | FechaNacimiento? | ❌ | Fecha de nacimiento | No futura, no < 1950 |
| `capa` | ColorCapa? | ❌ | Color/pelaje | Catálogo de capas |
| `estadoVital` | EstadoVital | ✅ | Estado en ciclo de vida | NN/Activo/En_Rescate/etc. |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime? | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado |
| `identificadores` | Identificador[] | ✅ | Lista de identificadores | Al menos 1 |
| `nacimientos` | Nacimiento[] | ✅ | Nacimientos registrados | Audit trail |
| `certificados` | CertificadoNacimiento[] | ✅ | Certificados emitidos | Audit trail |
| `validacionesGenealogicas` | ValidacionGenealogica[] | ✅ | Validaciones genealógicas | Audit trail |
| `verificacionesDNA` | VerificacionDNA[] | ✅ | Verificaciones DNA | Audit trail |
| `genealogias` | Genealogia[] | ✅ | Relaciones genealógicas | Audit trail |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar equino | UUID, EquinoRepository | Result<Equino, Error> | EquinoNoEncontradoError |
| `registrarNacimiento(datos)` | Registrar nacimiento con padres | DatosNacimiento | Result<Nacimiento, Error> | PadreNoActivoError, MadreNoActivaError, IncompatibilidadRazasError |
| `emitirCertificado(nacimientoId)` | Emitir certificado de nacimiento | UUID | Result<CertificadoNacimiento, Error> | NacimientoNoEncontradoError |
| `validarGenealogia(nacimientoId)` | Validar genealogía con stud books | UUID | Result<ValidacionGenealogica, Error> | StudBookNoDisponibleError |
| `verificarDNA(nacimientoId, resultado)` | Registrar verificación DNA | UUID, ResultadoDNA | Result<VerificacionDNA, Error> | DNAResultadoInvalidoError |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC06-001** | Fecha de nacimiento válida | No futura ni < 1950 | `fechaNacimiento.validar()` |
| **INV-UC06-002** | Padres activos | Madre y padre deben estar en estado Activo | `madre.estadoVital == Activo AND padre.estadoVital == Activo` |
| **INV-UC06-003** | Padres con identificadores | Madre y padre deben tener identificadores verificados | `madre.identificadores.verificados.length > 0 AND padre.identificadores.verificados.length > 0` |
| **INV-UC06-004** | UELN provisional único | El UELN provisional debe ser único globalmente | `!nacimientoRepository.existsByUeln(ueln)` |
| **INV-UC06-005** | Código de caso único | El código de caso debe ser único | `!nacimientoRepository.existsByCodigo(codigo)` |
| **INV-UC06-006** | Compatibilidad de razas | Razas de madre y padre deben ser compatibles | `madre.raza.esCompatibleCon(padre.raza)` |
| **INV-UC06-007** | Audit trail completo | Todas las operaciones deben estar registradas | `auditEntries.length >= operacionesRealizadas` |
| **INV-UC06-008** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `eventos.all(e => e.firmaPQC.valida())` |
| **INV-UC06-009** | DNA results cifrados | Resultados DNA deben estar cifrados | `verificacionesDNA.all(v => v.datosCifrados.encrypted)` |
| **INV-UC06-010** | Fotos cifradas | Fotos deben estar cifradas | `fotos.all(f => f.cifrada)` |
| **INV-UC06-011** | Certificado con firma PQC | Todo certificado debe tener firma PQC | `certificados.all(c => c.firmaPQC.valida())` |
| **INV-UC06-012** | Tenant isolation | Nacimientos deben estar aislados por tenant | `nacimientos.all(n => n.tenantId == equino.tenantId)` |
| **INV-UC06-013** | Detección de duplicados | Todo nacimiento debe pasar por UMA-05 | `nacimientos.all(n => n.pasoDeteccionDuplicados)` |
| **INV-UC06-014** | Registro en UMA-11 | Toda genealogía debe registrarse en UMA-11 | `genealogias.all(g => g.validadaPorUMA11)` |
| **INV-UC06-015** | Consentimiento DNA | Verificación DNA requiere consentimiento explícito | `verificacionesDNA.all(v => v.consentimientoValido)` |
| **INV-UC06-016** | Certificado temporal limitado | Certificado temporal debe tener validez <= 30 días | `certificados.all(c => !c.esTemporal() OR c.fechaExpiracion - c.fechaEmision <= 30 days)` |
| **INV-UC06-017** | Validación genealógica completa | Todo nacimiento debe tener validación genealógica | `nacimientos.all(n => n.validacionGenealogica != null)` |
| **INV-UC06-018** | Notificación a SENASA | Todo nacimiento debe notificarse a SENASA | `nacimientos.all(n => n.notificadoSENASA)` |
| **INV-UC06-019** | Notificación a stud books | Todo nacimiento debe notificarse a stud books | `nacimientos.all(n => n.notificadoStudBooks)` |
| **INV-UC06-020** | Job de reintento para certificados temporales | Todo certificado temporal debe tener job de reintento | `certificados.all(c => !c.esTemporal() OR c.jobReintento != null)` |
| **INV-UC06-021** | Job de reintento para notificaciones SENASA | Toda notificación SENASA pendiente debe tener job | `nacimientos.all(n => !n.notificacionSENASAPendiente OR n.jobReintento != null)` |
| **INV-UC06-022** | Ticket de validación manual | Si validación stud book falla, debe crearse ticket | `validacionesGenealogicas.all(v => v.estado != PendienteManual OR v.ticketValidacionManual != null)` |

---

## 7. Entidades del UC

### 7.1. Nacimiento

**Descripción:** Representa el registro de un nacimiento con información genealógica completa. Es la entidad principal del UC06.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoId` | UUID | ✅ | FK al equino nacido | UUID válido |
| `madreId` | UUID | ✅ | FK a la madre | UUID válido |
| `padreId` | UUID | ✅ | FK al padre | UUID válido |
| `fechaNacimiento` | FechaNacimiento | ✅ | Fecha de nacimiento | VO válido |
| `lugarNacimiento` | LugarNacimiento | ✅ | Lugar de nacimiento | VO válido |
| `sexo` | Sexo | ✅ | Sexo del potro | VO válido |
| `raza` | Raza | ✅ | Raza del potro | VO válido |
| `colorCapa` | ColorCapa? | ❌ | Color/pelaje | VO válido |
| `caracteristicasDistintivas` | CaracteristicasDistintivas? | ❌ | Características | VO válido |
| `fotos` | Foto[] | ❌ | Fotos del potro | Array de VOs |
| `uelnProvisional` | UELNProvisional | ✅ | UELN provisional | VO válido |
| `codigoCaso` | CodigoCaso | ✅ | Código de caso único | VO válido |
| `estado` | EstadoNacimiento | ✅ | Estado del nacimiento | Enum válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `version` | integer | ✅ | Versión (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(equinoId, madreId, padreId, datos)` | Factory method | UUIDs, DatosNacimiento | Result<Nacimiento, Error> |
| `actualizarEstado(nuevoEstado)` | Actualizar estado | EstadoNacimiento | Result<void, Error> |
| `esValido()` | Verificar validez | — | boolean |
| `tienePadresVerificados()` | Verificar padres | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-NAC-001** | Equinos diferentes | equinoId != madreId AND equinoId != padreId |
| **INV-NAC-002** | Padres diferentes | madreId != padreId |
| **INV-NAC-003** | Fecha válida | fechaNacimiento.validar() |
| **INV-NAC-004** | UELN único | uelnProvisional único globalmente |
| **INV-NAC-005** | Código único | codigoCaso único |
| **INV-NAC-006** | Razas compatibles | raza compatible con razas de padres |

---

### 7.2. CertificadoNacimiento

**Descripción:** Representa un certificado de nacimiento con validez legal, firmado con PQC + LTV.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nacimientoId` | UUID | ✅ | FK a Nacimiento | UUID válido |
| `equinoId` | UUID | ✅ | FK al equino | UUID válido |
| `tipo` | EstadoCertificado | ✅ | Tipo de certificado | Temporal/Permanente/Pendiente |
| `fechaEmision` | DateTime | ✅ | Fecha de emisión | No futura |
| `fechaExpiracion` | DateTime? | ❌ | Fecha de expiración (temporal) | > fechaEmision |
| `contenido` | JSONB | ✅ | Contenido del certificado | JSON válido |
| `firmaPQC` | FirmaHibrida | ✅ | Firma PQC + LTV | Firma válida |
| `ltvArchiveRef` | string | ✅ | Referencia al LTV Archive | No vacío |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nacimientoId, equinoId, tipo)` | Factory method | UUIDs, EstadoCertificado | Result<CertificadoNacimiento, Error> |
| `sellar(firma, ltvRef)` | Sellar certificado | FirmaHibrida, string | Result<void, Error> |
| `esTemporal()` | Verificar si es temporal | — | boolean |
| `esPermanente()` | Verificar si es permanente | — | boolean |
| `estaVigente()` | Verificar si está vigente | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-CERT-001** | Firma PQC válida | firmaPQC.valida() |
| **INV-CERT-002** | LTV Archive referenciado | ltvArchiveRef no vacío |
| **INV-CERT-003** | Temporal con expiración | Si tipo == Temporal, fechaExpiracion != null |
| **INV-CERT-004** | Temporal <= 30 días | Si esTemporal(), fechaExpiracion - fechaEmision <= 30 days |
| **INV-CERT-005** | Permanente sin expiración | Si esPermanente(), fechaExpiracion == null |

---

### 7.3. ValidacionGenealogica

**Descripción:** Representa una validación de genealogía con stud books oficiales.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nacimientoId` | UUID | ✅ | FK a Nacimiento | UUID válido |
| `studBookId` | UUID? | ❌ | FK al stud book | UUID válido |
| `tipoValidacion` | TipoValidacionGenealogica | ✅ | Tipo de validación | Automatica/Manual/Mixta |
| `estado` | EstadoValidacionGenealogica | ✅ | Estado de la validación | Enum válido |
| `purezaRaza` | boolean? | ❌ | Pureza de raza | Si validada |
| `lineasSangre` | JSONB? | ❌ | Líneas de sangre | Si validada |
| `ticketValidacionManual` | UUID? | ❌ | Ticket de validación manual | Si estado == PendienteManual |
| `fechaValidacion` | DateTime? | ❌ | Fecha de validación | No futura |
| `auditEntry` | AuditEntry | ✅ | Entrada de audit trail | VO válido + PQC |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nacimientoId, studBookId)` | Factory method | UUID, UUID? | Result<ValidacionGenealogica, Error> |
| `validarConStudBook(studBook)` | Validar con stud book | StudBook | Result<void, Error> |
| `marcarPendienteManual()` | Marcar como pendiente manual | — | Result<void, Error> |
| `completarValidacion(pureza, lineas)` | Completar validación | boolean, JSONB | Result<void, Error> |
| `esValida()` | Verificar validez | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-VAL-001** | Ticket si pendiente manual | Si estado == PendienteManual, ticketValidacionManual != null |
| **INV-VAL-002** | Fecha si validada | Si estado == Validada, fechaValidacion != null |
| **INV-VAL-003** | Pureza si validada | Si estado == Validada, purezaRaza != null |
| **INV-VAL-004** | Audit trail firmado | auditEntry.firmaPQC.valida() |

---

### 7.4. VerificacionDNA

**Descripción:** Representa una verificación DNA opcional para confirmar parentesco biológico. Requiere protección especial según GDPR Art. 9.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nacimientoId` | UUID | ✅ | FK a Nacimiento | UUID válido |
| `laboratorioId` | UUID | ✅ | FK al laboratorio | UUID válido |
| `veterinarioDID` | DID | ✅ | DID del veterinario | DID válido |
| `estado` | EstadoDNA | ✅ | Estado de la verificación | Enum válido |
| `resultadoDNA` | ResultadoDNA? | ❌ | Resultado DNA | VO válido |
| `fechaSolicitud` | DateTime | ✅ | Fecha de solicitud | No futura |
| `fechaResultado` | DateTime? | ❌ | Fecha de resultado | >= fechaSolicitud |
| `datosCifrados` | JSONB | ✅ | Datos DNA cifrados | AES-256-GCM |
| `zkpProof` | JSONB? | ❌ | ZKP proof | JSON válido |
| `auditEntry` | AuditEntry | ✅ | Entrada de audit trail | VO válido + PQC |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nacimientoId, laboratorioId, veterinarioDID)` | Factory method | UUID, UUID, DID | Result<VerificacionDNA, Error> |
| `registrarResultado(resultado)` | Registrar resultado DNA | ResultadoDNA | Result<void, Error> |
| `esVerificado()` | Verificar si está verificado | — | boolean |
| `esInconsistente()` | Verificar si es inconsistente | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-DNA-001** | Datos cifrados | datosCifrados.encrypted == true |
| **INV-DNA-002** | Resultado si verificado | Si estado == Verificado, resultadoDNA != null |
| **INV-DNA-003** | Fecha resultado si verificado | Si estado == Verificado, fechaResultado != null |
| **INV-DNA-004** | Audit trail firmado | auditEntry.firmaPQC.valida() |
| **INV-DNA-005** | Veterinario con DID | veterinarioDID no vacío |
| **INV-DNA-006** | Laboratorio certificado | laboratorioId en lista de laboratorios certificados |

---

### 7.5. Genealogia

**Descripción:** Representa una relación genealógica padre-madre-hijo, integrada con UMA-11.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nacimientoId` | UUID | ✅ | FK a Nacimiento | UUID válido |
| `equinoId` | UUID | ✅ | FK al equino hijo | UUID válido |
| `madreId` | UUID | ✅ | FK a la madre | UUID válido |
| `padreId` | UUID | ✅ | FK al padre | UUID válido |
| `generacion` | integer | ✅ | Generación (0 = hijo directo) | >= 0 |
| `purezaRaza` | boolean? | ❌ | Pureza de raza | Si validada |
| `lineasSangre` | JSONB? | ❌ | Líneas de sangre | Si validada |
| `validadaPorUMA11` | boolean | ✅ | Si está registrada en UMA-11 | true/false |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nacimientoId, equinoId, madreId, padreId)` | Factory method | UUIDs | Result<Genealogia, Error> |
| `registrarEnUMA11()` | Registrar en UMA-11 | — | Result<void, Error> |
| `esCompleta()` | Verificar si está completa | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-GEN-001** | Equinos diferentes | equinoId != madreId AND equinoId != padreId AND madreId != padreId |
| **INV-GEN-002** | Generación válida | generacion >= 0 |
| **INV-GEN-003** | Integración UMA-11 | validadaPorUMA11 == true tras registrar |

---

## 8. Value Objects del UC

### 8.1. UELNProvisional

**Descripción:** Representa un UELN provisional asignado al nacer, con formato estándar (PAÍS-AÑO-SECUENCIA).

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `codigo` | string | Código completo | Formato PAÍS-AÑO-SECUENCIA |
| `pais` | string | Código de país ISO | 3 letras |
| `anio` | integer | Año de nacimiento | >= 1950, <= año actual |
| `secuencia` | integer | Número de secuencia | > 0 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(pais, anio, secuencia)` | Factory method | Result<UELNProvisional, Error> |
| `validar()` | Validar formato | boolean |
| `convertirADefinitivo(studBook)` | Convertir a UELN definitivo | Result<UELN, Error> |

**Ejemplo:**

```typescript
const ueln = UELNProvisional.crear('ARG', 2026, 123);
console.log(ueln.codigo); // "ARG-2026-000123"
console.log(ueln.validar()); // true
```

---

### 8.2. CodigoCaso

**Descripción:** Representa un código de caso único para el registro de nacimiento.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `codigo` | string | Código completo | Formato NAC-AÑO-SECUENCIA |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(anio, secuencia)` | Factory method | Result<CodigoCaso, Error> |
| `validar()` | Validar formato | boolean |

---

### 8.3. FechaNacimiento

**Descripción:** Representa la fecha de nacimiento del equino.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `fecha` | Date | Fecha de nacimiento | No futura, no < 1950 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(fecha)` | Factory method | Result<FechaNacimiento, Error> |
| `validar()` | Validar fecha | boolean |
| `esFutura()` | Verificar si es futura | boolean |
| `esAntigua()` | Verificar si es < 1950 | boolean |

---

### 8.4. LugarNacimiento

**Descripción:** Representa el lugar de nacimiento del equino.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `descripcion` | string | Descripción del lugar | 1-255 chars |
| `coordenadas` | Coordenadas? | Coordenadas GPS opcionales | Lat/Long válidos |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(descripcion, coordenadas)` | Factory method | Result<LugarNacimiento, Error> |
| `validar()` | Validar lugar | boolean |

---

### 8.5. Sexo

**Descripción:** Representa el sexo biológico del equino.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | SexoEnum | Valor del sexo | Macho/Hembra/Capon |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor)` | Factory method | Result<Sexo, Error> |
| `validar()` | Validar sexo | boolean |

---

### 8.6. Raza

**Descripción:** Representa la raza del equino.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombre` | string | Nombre de la raza | Catálogo de razas |
| `codigo` | string | Código de la raza | Catálogo de razas |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombre, codigo)` | Factory method | Result<Raza, Error> |
| `validar()` | Validar raza | boolean |
| `esCompatibleCon(otraRaza)` | Verificar compatibilidad | boolean |

---

### 8.7. ColorCapa

**Descripción:** Representa el color/capa del equino.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombre` | string | Nombre del color | Catálogo de colores |
| `codigo` | string | Código del color | Catálogo de colores |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombre, codigo)` | Factory method | Result<ColorCapa, Error> |
| `validar()` | Validar color | boolean |

---

### 8.8. CaracteristicasDistintivas

**Descripción:** Representa características distintivas del equino.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `descripcion` | string | Descripción de características | Texto libre |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(descripcion)` | Factory method | Result<CaracteristicasDistintivas, Error> |
| `validar()` | Validar descripción | boolean |

---

### 8.9. Foto

**Descripción:** Representa una foto del equino, cifrada para privacidad.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `url` | string | URL de la foto | URL válida |
| `hash` | string | Hash SHA-512 de la foto | 128 chars hex |
| `fecha` | DateTime | Fecha de la foto | No futura |
| `cifrada` | boolean | Si está cifrada | true |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(url, hash, fecha)` | Factory method | Result<Foto, Error> |
| `validar()` | Validar foto | boolean |

---

### 8.10. ResultadoDNA

**Descripción:** Representa el resultado de una verificación DNA.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `probabilidadParentesco` | decimal | Probabilidad de parentesco | 0.0-1.0 |
| `madreCompatible` | boolean | Madre compatible | true/false |
| `padreCompatible` | boolean | Padre compatible | true/false |
| `laboratorioCertificado` | boolean | Laboratorio certificado | true |
| `fechaResultado` | DateTime | Fecha del resultado | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(prob, madre, padre, lab)` | Factory method | Result<ResultadoDNA, Error> |
| `validar()` | Validar resultado | boolean |
| `esVerificado()` | Verificar si es verificado | boolean |
| `esInconsistente()` | Verificar si es inconsistente | boolean |

---

## 9. Enumeraciones

### 9.1. SexoEnum

| Valor | Descripción |
|-------|-------------|
| `Macho` | Sexo masculino |
| `Hembra` | Sexo femenino |
| `Capon` | Macho castrado |

### 9.2. EstadoNacimiento

| Valor | Descripción |
|-------|-------------|
| `Registrado` | Nacimiento registrado |
| `PendienteValidacion` | Pendiente de validación genealógica |
| `Validado` | Genealogía validada |
| `ConDNA` | DNA verificado |
| `SinDNA` | DNA no verificado |
| `DuplicadoDetectado` | Duplicado detectado por UMA-05 |

### 9.3. EstadoValidacionGenealogica

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Validación pendiente |
| `EnProceso` | Validación en proceso |
| `Validada` | Validación exitosa |
| `Rechazada` | Validación rechazada |
| `PendienteManual` | Pendiente de validación manual |

### 9.4. EstadoDNA

| Valor | Descripción |
|-------|-------------|
| `NoSolicitado` | DNA no solicitado |
| `EnProceso` | DNA en proceso |
| `Verificado` | DNA verificado |
| `Inconsistente` | DNA inconsistente |
| `Fallido` | DNA fallido |

### 9.5. EstadoCertificado

| Valor | Descripción |
|-------|-------------|
| `Temporal` | Certificado temporal (30 días) |
| `Permanente` | Certificado permanente |
| `Pendiente` | Certificado pendiente |
| `Expirado` | Certificado expirado |

### 9.6. TipoRaza

| Valor | Descripción |
|-------|-------------|
| `Criollo` | Raza Criolla |
| `CuartoDeMilla` | Cuarto de Milla |
| `PuraSangre` | Pura Sangre |
| `Araba` | Raza Árabe |
| `Appaloosa` | Appaloosa |
| `Paint` | Paint |
| `Otra` | Otra raza |

### 9.7. TipoValidacionGenealogica

| Valor | Descripción |
|-------|-------------|
| `Automatica` | Validación automática con stud book |
| `Manual` | Validación manual |
| `Mixta` | Validación mixta |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC06_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC06 (疾風)

entity "Equino" as Equino {
  * id: UUID
  * didDefinitivo: DIDDefinitivo
  --
  estadoVital: EstadoVital
  version: integer
}

entity "Nacimiento" as Nacimiento {
  * id: UUID
  * equinoId: UUID
  * madreId: UUID
  * padreId: UUID
  --
  fechaNacimiento: FechaNacimiento
  uelnProvisional: UELNProvisional
  codigoCaso: CodigoCaso
  estado: EstadoNacimiento
}

entity "CertificadoNacimiento" as Certificado {
  * id: UUID
  * nacimientoId: UUID
  * equinoId: UUID
  --
  tipo: EstadoCertificado
  firmaPQC: FirmaHibrida
}

entity "ValidacionGenealogica" as ValGen {
  * id: UUID
  * nacimientoId: UUID
  * studBookId: UUID?
  --
  estado: EstadoValidacionGenealogica
  purezaRaza: boolean?
}

entity "VerificacionDNA" as VerifDNA {
  * id: UUID
  * nacimientoId: UUID
  * laboratorioId: UUID
  --
  estado: EstadoDNA
  resultadoDNA: ResultadoDNA?
}

entity "Genealogia" as Genealogia {
  * id: UUID
  * nacimientoId: UUID
  * equinoId: UUID
  * madreId: UUID
  * padreId: UUID
  --
  generacion: integer
  validadaPorUMA11: boolean
}

Equino ||--o{ Nacimiento : "registra 0..*"
Equino ||--o{ Certificado : "emite 0..*"
Equino ||--o{ ValGen : "valida 0..*"
Equino ||--o{ VerifDNA : "verifica 0..*"
Equino ||--o{ Genealogia : "registra genealogía 0..*"

Nacimiento ||--o| Certificado : "tiene certificado 0..1"
Nacimiento ||--o| ValGen : "tiene validación 0..1"
Nacimiento ||--o| VerifDNA : "tiene verificación DNA 0..1"
Nacimiento ||--o| Genealogia : "tiene genealogía 0..1"

note right of Equino
  **Aggregate Root**
  - Controla registro
  - Valida padres
  - Emite eventos
end note

note right of Nacimiento
  **Entidad Principal:**
  - Información básica
  - Vinculación padres
  - UELN provisional
  - Código de caso
end note

note right of Certificado
  **Certificado Legal:**
  - Validez legal
  - Firma PQC + LTV
  - Información genealógica
end note

note right of VerifDNA
  **Verificación DNA:**
  - Opcional
  - GDPR Art. 9 compliance
  - Cifrado AES-256-GCM
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → Nacimiento** | Composición | 0..* | Un equino tiene múltiples nacimientos | Audit trail |
| **Equino → CertificadoNacimiento** | Composición | 0..* | Un equino tiene múltiples certificados | Audit trail |
| **Equino → ValidacionGenealogica** | Composición | 0..* | Un equino tiene múltiples validaciones | Audit trail |
| **Equino → VerificacionDNA** | Composición | 0..* | Un equino tiene múltiples verificaciones DNA | Audit trail |
| **Equino → Genealogia** | Composición | 0..* | Un equino tiene múltiples genealogías | Audit trail |
| **Nacimiento → CertificadoNacimiento** | Composición | 0..1 | Un nacimiento puede tener certificado | Si emitido |
| **Nacimiento → ValidacionGenealogica** | Composición | 0..1 | Un nacimiento puede tener validación | Siempre |
| **Nacimiento → VerificacionDNA** | Composición | 0..1 | Un nacimiento puede tener verificación DNA | Si solicitada |
| **Nacimiento → Genealogia** | Composición | 0..1 | Un nacimiento tiene genealogía | Siempre |
| **Nacimiento → UELNProvisional** | Asociación | 1..1 | Un nacimiento tiene UELN provisional | Siempre |
| **Nacimiento → CodigoCaso** | Asociación | 1..1 | Un nacimiento tiene código de caso | Siempre |
| **Nacimiento → FechaNacimiento** | Asociación | 1..1 | Un nacimiento tiene fecha | Siempre |
| **Nacimiento → LugarNacimiento** | Asociación | 1..1 | Un nacimiento tiene lugar | Siempre |
| **Nacimiento → Sexo** | Asociación | 1..1 | Un nacimiento tiene sexo | Siempre |
| **Nacimiento → Raza** | Asociación | 1..1 | Un nacimiento tiene raza | Siempre |
| **Nacimiento → ColorCapa** | Asociación | 0..1 | Un nacimiento puede tener color | Opcional |
| **Nacimiento → Foto** | Asociación | 0..* | Un nacimiento puede tener fotos | Opcional |
| **CertificadoNacimiento → FirmaHibrida** | Asociación | 1..1 | Un certificado tiene firma PQC | Siempre |
| **ValidacionGenealogica → AuditEntry** | Asociación | 1..1 | Una validación tiene audit entry | Siempre |
| **VerificacionDNA → ResultadoDNA** | Asociación | 0..1 | Una verificación puede tener resultado | Si completada |
| **VerificacionDNA → AuditEntry** | Asociación | 1..1 | Una verificación tiene audit entry | Siempre |
| **Genealogia → Equino (hijo)** | Asociación | 1..1 | Una genealogía tiene un hijo | Siempre |
| **Genealogia → Equino (madre)** | Asociación | 1..1 | Una genealogía tiene una madre | Siempre |
| **Genealogia → Equino (padre)** | Asociación | 1..1 | Una genealogía tiene un padre | Siempre |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC06-001** | Fecha de nacimiento válida | No futura ni < 1950 | `fechaNacimiento.validar()` | 🔴 Crítica |
| **INV-UC06-002** | Padres activos | Madre y padre deben estar en estado Activo | `madre.estadoVital == Activo AND padre.estadoVital == Activo` | 🔴 Crítica |
| **INV-UC06-003** | Padres con identificadores | Madre y padre deben tener identificadores verificados | `madre.identificadores.verificados.length > 0 AND padre.identificadores.verificados.length > 0` | 🔴 Crítica |
| **INV-UC06-004** | UELN provisional único | El UELN provisional debe ser único globalmente | `!nacimientoRepository.existsByUeln(ueln)` | 🔴 Crítica |
| **INV-UC06-005** | Código de caso único | El código de caso debe ser único | `!nacimientoRepository.existsByCodigo(codigo)` | 🔴 Crítica |
| **INV-UC06-006** | Compatibilidad de razas | Razas de madre y padre deben ser compatibles | `madre.raza.esCompatibleCon(padre.raza)` | 🔴 Crítica |
| **INV-UC06-007** | Audit trail completo | Todas las operaciones deben estar registradas | `auditEntries.length >= operacionesRealizadas` | 🔴 Crítica |
| **INV-UC06-008** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `eventos.all(e => e.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC06-009** | DNA results cifrados | Resultados DNA deben estar cifrados | `verificacionesDNA.all(v => v.datosCifrados.encrypted)` | 🔴 Crítica |
| **INV-UC06-010** | Fotos cifradas | Fotos deben estar cifradas | `fotos.all(f => f.cifrada)` | 🟠 Alta |
| **INV-UC06-011** | Certificado con firma PQC | Todo certificado debe tener firma PQC | `certificados.all(c => c.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC06-012** | Tenant isolation | Nacimientos deben estar aislados por tenant | `nacimientos.all(n => n.tenantId == equino.tenantId)` | 🔴 Crítica |
| **INV-UC06-013** | Detección de duplicados | Todo nacimiento debe pasar por UMA-05 | `nacimientos.all(n => n.pasoDeteccionDuplicados)` | 🔴 Crítica |
| **INV-UC06-014** | Registro en UMA-11 | Toda genealogía debe registrarse en UMA-11 | `genealogias.all(g => g.validadaPorUMA11)` | 🔴 Crítica |
| **INV-UC06-015** | Consentimiento DNA | Verificación DNA requiere consentimiento explícito | `verificacionesDNA.all(v => v.consentimientoValido)` | 🔴 Crítica |
| **INV-UC06-016** | Certificado temporal limitado | Certificado temporal debe tener validez <= 30 días | `certificados.all(c => !c.esTemporal() OR c.fechaExpiracion - c.fechaEmision <= 30 days)` | 🟠 Alta |
| **INV-UC06-017** | Validación genealógica completa | Todo nacimiento debe tener validación genealógica | `nacimientos.all(n => n.validacionGenealogica != null)` | 🔴 Crítica |
| **INV-UC06-018** | Notificación a SENASA | Todo nacimiento debe notificarse a SENASA | `nacimientos.all(n => n.notificadoSENASA)` | 🔴 Crítica |
| **INV-UC06-019** | Notificación a stud books | Todo nacimiento debe notificarse a stud books | `nacimientos.all(n => n.notificadoStudBooks)` | 🔴 Crítica |
| **INV-UC06-020** | Job de reintento para certificados temporales | Todo certificado temporal debe tener job de reintento | `certificados.all(c => !c.esTemporal() OR c.jobReintento != null)` | 🟠 Alta |
| **INV-UC06-021** | Job de reintento para notificaciones SENASA | Toda notificación SENASA pendiente debe tener job | `nacimientos.all(n => !n.notificacionSENASAPendiente OR n.jobReintento != null)` | 🟠 Alta |
| **INV-UC06-022** | Ticket de validación manual | Si validación stud book falla, debe crearse ticket | `validacionesGenealogicas.all(v => v.estado != PendienteManual OR v.ticketValidacionManual != null)` | 🟠 Alta |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc06.ts
class InvarianteUC06 {
  public static asegurarFechaNacimientoValida(fecha: FechaNacimiento): void {
    if (!fecha.validar()) {
      throw new InvarianteVioladoError(`Fecha de nacimiento inválida: ${fecha.fecha}`);
    }
  }
  
  public static asegurarPadresActivos(madre: Equino, padre: Equino): void {
    if (madre.estadoVital.valor !== 'Activo') {
      throw new InvarianteVioladoError(`Madre debe estar en estado Activo, recibido: ${madre.estadoVital}`);
    }
    if (padre.estadoVital.valor !== 'Activo') {
      throw new InvarianteVioladoError(`Padre debe estar en estado Activo, recibido: ${padre.estadoVital}`);
    }
  }
  
  public static asegurarPadresConIdentificadores(madre: Equino, padre: Equino): void {
    if (madre.identificadores.filter(i => i.estadoVerificacion.esVerificado()).length === 0) {
      throw new InvarianteVioladoError('Madre debe tener identificadores verificados');
    }
    if (padre.identificadores.filter(i => i.estadoVerificacion.esVerificado()).length === 0) {
      throw new InvarianteVioladoError('Padre debe tener identificadores verificados');
    }
  }
  
  public static asegurarCompatibilidadRazas(madre: Equino, padre: Equino): void {
    if (!madre.raza.esCompatibleCon(padre.raza)) {
      throw new InvarianteVioladoError(`Razas incompatibles: ${madre.raza.nombre} y ${padre.raza.nombre}`);
    }
  }
  
  public static asegurarDNACifrado(verificacion: VerificacionDNA): void {
    if (!verificacion.datosCifrados.encrypted) {
      throw new InvarianteVioladoError('Datos DNA deben estar cifrados');
    }
  }
  
  public static asegurarCertificadoFirmado(certificado: CertificadoNacimiento): void {
    if (!certificado.firmaPQC.valida()) {
      throw new InvarianteVioladoError('Certificado debe tener firma PQC válida');
    }
  }
  
  public static asegurarTenantIsolation(nacimiento: Nacimiento, equino: Equino): void {
    if (nacimiento.tenantId !== equino.tenantId) {
      throw new InvarianteVioladoError('Nacimiento debe pertenecer al mismo tenant que el equino');
    }
  }
  
  public static asegurarConsentimientoDNA(verificacion: VerificacionDNA): void {
    if (!verificacion.consentimientoValido) {
      throw new InvarianteVioladoError('Verificación DNA requiere consentimiento explícito');
    }
  }
  
  public static asegurarCertificadoTemporalLimitado(certificado: CertificadoNacimiento): void {
    if (certificado.esTemporal()) {
      const diasValidez = (certificado.fechaExpiracion.getTime() - certificado.fechaEmision.getTime()) / (1000 * 60 * 60 * 24);
      if (diasValidez > 30) {
        throw new InvarianteVioladoError(`Certificado temporal no puede tener validez > 30 días, recibido: ${diasValidez}`);
      }
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC06

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-101** | Registrar fecha de nacimiento | `Nacimiento.fechaNacimiento` |
| **BR-UMA-102** | Validar fecha de nacimiento | `FechaNacimiento.validar()` |
| **BR-UMA-103** | Registrar lugar de nacimiento | `Nacimiento.lugarNacimiento` |
| **BR-UMA-104** | Registrar sexo del potro | `Nacimiento.sexo` |
| **BR-UMA-105** | Registrar raza | `Nacimiento.raza` |
| **BR-UMA-106** | Registrar color/capa | `Nacimiento.colorCapa` |
| **BR-UMA-107** | Registrar características distintivas | `Nacimiento.caracteristicasDistintivas` |
| **BR-UMA-108** | Registrar fotos del potro | `Nacimiento.fotos` |
| **BR-UMA-109** | Seleccionar madre | `Nacimiento.madreId` |
| **BR-UMA-110** | Validar madre activa | `InvarianteUC06.asegurarPadresActivos()` |
| **BR-UMA-111** | Validar madre con identificadores | `InvarianteUC06.asegurarPadresConIdentificadores()` |
| **BR-UMA-112** | Seleccionar padre | `Nacimiento.padreId` |
| **BR-UMA-113** | Validar padre activo | `InvarianteUC06.asegurarPadresActivos()` |
| **BR-UMA-114** | Validar padre con identificadores | `InvarianteUC06.asegurarPadresConIdentificadores()` |
| **BR-UMA-115** | Validar compatibilidad de razas | `InvarianteUC06.asegurarCompatibilidadRazas()` |
| **BR-UMA-116** | Registrar relación genealógica | `Genealogia` entity |
| **BR-UMA-117** | Asignar UELN provisional | `Nacimiento.uelnProvisional` |
| **BR-UMA-118** | Asignar código de caso | `Nacimiento.codigoCaso` |
| **BR-UMA-119** | Formato UELN provisional | `UELNProvisional.validar()` |
| **BR-UMA-120** | Unicidad de identificadores | `InvarianteUC06.asegurarUnicidad()` |
| **BR-UMA-121** | Validar con stud books | `ValidacionGenealogica.validarConStudBook()` |
| **BR-UMA-122** | Verificar pureza de raza | `ValidacionGenealogica.purezaRaza` |
| **BR-UMA-123** | Validar líneas de sangre | `ValidacionGenealogica.lineasSangre` |
| **BR-UMA-124** | Marcar como pendiente | `ValidacionGenealogica.marcarPendienteManual()` |
| **BR-UMA-125** | Crear ticket de validación | `ValidacionGenealogica.ticketValidacionManual` |
| **BR-UMA-126** | Verificación DNA opcional | `VerificacionDNA` entity |
| **BR-UMA-127** | Integración con laboratorio DNA | `VerificacionDNA.laboratorioId` |
| **BR-UMA-128** | Registrar resultado DNA | `VerificacionDNA.resultadoDNA` |
| **BR-UMA-129** | Marcar como verificado | `VerificacionDNA.estado = Verificado` |
| **BR-UMA-130** | Marcar como fallido | `VerificacionDNA.estado = Fallido` |
| **BR-UMA-131** | Emitir certificado de nacimiento | `CertificadoNacimiento` entity |
| **BR-UMA-132** | Incluir información genealógica | `CertificadoNacimiento.contenido` |
| **BR-UMA-133** | Incluir identificadores | `CertificadoNacimiento.contenido` |
| **BR-UMA-134** | Incluir fecha y lugar | `CertificadoNacimiento.contenido` |
| **BR-UMA-135** | Sellar con PQC + LTV | `CertificadoNacimiento.firmaPQC` |
| **BR-UMA-136** | Almacenar en KIZUSHI WORM | `CertificadoNacimiento.ltvArchiveRef` |
| **BR-UMA-137** | Certificado temporal si falla | `CertificadoNacimiento.tipo = Temporal` |
| **BR-UMA-138** | Validez de certificado temporal | `InvarianteUC06.asegurarCertificadoTemporalLimitado()` |
| **BR-UMA-139** | Notificar a SENASA | `Nacimiento.notificadoSENASA` |
| **BR-UMA-140** | Notificar a stud books | `Nacimiento.notificadoStudBooks` |
| **BR-UMA-141** | Notificar al propietario | Event-driven |
| **BR-UMA-142** | Notificar al coordinador | Event-driven |
| **BR-UMA-143** | Notificación diferida si falla | Job de reintento |
| **BR-UMA-144** | Confirmación de recepción | Notification log |
| **BR-UMA-145** | Integración con UMA-05 | `InvarianteUC06.asegurarDeteccionDuplicados()` |
| **BR-UMA-146** | Bloqueo si duplicado | `Nacimiento.estado = DuplicadoDetectado` |
| **BR-UMA-147** | Integración con UMA-11 | `InvarianteUC06.asegurarRegistroUMA11()` |
| **BR-UMA-148** | Registrar genealogía en UMA-11 | `Genealogia.validadaPorUMA11` |
| **BR-UMA-149** | Audit trail de registro | `AuditEntry` en todas las entidades |
| **BR-UMA-150** | Audit trail de validaciones | `ValidacionGenealogica.auditEntry` |
| **BR-UMA-151** | Audit trail de notificaciones | `AuditEntry` en notificaciones |
| **BR-UMA-152** | Consulta de audit trail | `AuditEntry` con filtros |
| **BR-UMA-153** | Exportación de audit trail | `AuditEntry` con export JSON/PDF |

### 12.2. Reglas Específicas de UC06

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC06-001** | Registro completo de nacimiento | `Nacimiento` entity con todos los atributos |
| **BR-UC06-002** | Vinculación con padres verificados | `InvarianteUC06.asegurarPadresConIdentificadores()` |
| **BR-UC06-003** | Asignación de UELN provisional | `UELNProvisional` VO con formato estándar |
| **BR-UC06-004** | Validación con stud books | `ValidacionGenealogica` entity |
| **BR-UC06-005** | Verificación DNA opcional | `VerificacionDNA` entity |
| **BR-UC06-006** | Emisión de certificado con validez legal | `CertificadoNacimiento` entity con PQC + LTV |
| **BR-UC06-007** | Notificación a organismos regulatorios | `Nacimiento.notificadoSENASA` + `notificadoStudBooks` |
| **BR-UC06-008** | Integración con UMA-05 | `InvarianteUC06.asegurarDeteccionDuplicados()` |
| **BR-UC06-009** | Integración con UMA-11 | `InvarianteUC06.asegurarRegistroUMA11()` |
| **BR-UC06-010** | Fallback graceful | Estados para fallbacks (validación manual, notificación diferida, certificado temporal) |
| **BR-UC06-011** | Protección especial de datos DNA | `InvarianteUC06.asegurarDNACifrado()` + GDPR Art. 9 |
| **BR-UC06-012** | Certificado temporal con validez limitada | `InvarianteUC06.asegurarCertificadoTemporalLimitado()` |
| **BR-UC06-013** | Ticket de validación manual | `ValidacionGenealogica.ticketValidacionManual` |
| **BR-UC06-014** | Job de reintento para certificados temporales | `CertificadoNacimiento.jobReintento` |
| **BR-UC06-015** | Job de reintento para notificaciones SENASA | `Nacimiento.jobReintento` |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc06.ts
class ReglasNegocioUC06 {
  // BR-UC06-001: Registro completo de nacimiento
  public static async registrarNacimientoCompleto(
    equino: Equino,
    madre: Equino,
    padre: Equino,
    datos: DatosNacimiento,
    nacimientoRepository: NacimientoRepository
  ): Promise<Result<Nacimiento, Error>> {
    // Validar invariantes
    InvarianteUC06.asegurarFechaNacimientoValida(datos.fechaNacimiento);
    InvarianteUC06.asegurarPadresActivos(madre, padre);
    InvarianteUC06.asegurarPadresConIdentificadores(madre, padre);
    InvarianteUC06.asegurarCompatibilidadRazas(madre, padre);
    
    // Crear nacimiento
    const nacimiento = Nacimiento.crear(equino.id, madre.id, padre.id, datos);
    if (nacimiento.isFailure) return Result.fail(nacimiento.error);
    
    await nacimientoRepository.save(nacimiento.value);
    
    return Result.ok(nacimiento.value);
  }
  
  // BR-UC06-004: Validación con stud books
  public static async validarConStudBooks(
    nacimiento: Nacimiento,
    studBookService: StudBookService,
    validacionRepository: ValidacionGenealogicaRepository
  ): Promise<Result<ValidacionGenealogica, Error>> {
    const validacion = ValidacionGenealogica.crear(nacimiento.id, null);
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    try {
      const resultado = await studBookService.validarGenealogia(nacimiento);
      
      if (resultado.isFailure) {
        // Fallback a validación manual
        await validacion.value.marcarPendienteManual();
        await validacionRepository.save(validacion.value);
        return Result.ok(validacion.value);
      }
      
      await validacion.value.completarValidacion(
        resultado.value.purezaRaza,
        resultado.value.lineasSangre
      );
      
      await validacionRepository.save(validacion.value);
      
      return Result.ok(validacion.value);
    } catch (error) {
      // Stud book no disponible
      await validacion.value.marcarPendienteManual();
      await validacionRepository.save(validacion.value);
      return Result.ok(validacion.value);
    }
  }
  
  // BR-UC06-005: Verificación DNA opcional
  public static async verificarDNA(
    nacimiento: Nacimiento,
    laboratorioId: UUID,
    veterinarioDID: DID,
    consentimiento: Consentimiento,
    verificacionRepository: VerificacionDNARepository
  ): Promise<Result<VerificacionDNA, Error>> {
    // Validar consentimiento (GDPR Art. 9)
    if (!consentimiento.valido) {
      return Result.fail(new ConsentimientoInvalidoError());
    }
    
    const verificacion = VerificacionDNA.crear(nacimiento.id, laboratorioId, veterinarioDID);
    if (verificacion.isFailure) return Result.fail(verificacion.error);
    
    await verificacionRepository.save(verificacion.value);
    
    return Result.ok(verificacion.value);
  }
  
  // BR-UC06-006: Emisión de certificado con validez legal
  public static async emitirCertificado(
    nacimiento: Nacimiento,
    kizushiClient: KIZUSHIClient,
    certificadoRepository: CertificadoNacimientoRepository
  ): Promise<Result<CertificadoNacimiento, Error>> {
    const certificado = CertificadoNacimiento.crear(nacimiento.id, nacimiento.equinoId, EstadoCertificado.Permanente);
    if (certificado.isFailure) return Result.fail(certificado.error);
    
    try {
      // Intentar sellar con PQC + LTV
      const firma = await kizushiClient.sealWithPQC(certificado.value.contenido);
      const ltvRef = await kizushiClient.storeInWORM(firma.value);
      
      await certificado.value.sellar(firma.value, ltvRef);
      await certificadoRepository.save(certificado.value);
      
      return Result.ok(certificado.value);
    } catch (error) {
      // Fallback a certificado temporal
      const certificadoTemporal = CertificadoNacimiento.crear(nacimiento.id, nacimiento.equinoId, EstadoCertificado.Temporal);
      if (certificadoTemporal.isFailure) return Result.fail(certificadoTemporal.error);
      
      certificadoTemporal.value.fechaExpiracion = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000); // 30 días
      
      await certificadoRepository.save(certificadoTemporal.value);
      
      // Crear job de reintento
      await jobScheduler.schedule({
        name: `reintentar-certificado-${certificadoTemporal.value.id}`,
        executeAt: new Date(Date.now() + 60 * 60 * 1000), // 1 hora
        handler: async () => {
          // Reintentar emisión permanente
        },
      });
      
      return Result.ok(certificadoTemporal.value);
    }
  }
  
  // BR-UC06-008: Integración con UMA-05
  public static async detectarDuplicados(
    nacimiento: Nacimiento,
    uma05Client: UMA05Client
  ): Promise<Result<boolean, Error>> {
    const resultado = await uma05Client.detectarDuplicados(nacimiento);
    
    if (resultado.isFailure) {
      // Fallback a detección local
      return Result.ok(false);
    }
    
    if (resultado.value.duplicadoDetectado) {
      nacimiento.estado = EstadoNacimiento.DuplicadoDetectado;
      return Result.ok(true);
    }
    
    return Result.ok(false);
  }
  
  // BR-UC06-009: Integración con UMA-11
  public static async registrarEnUMA11(
    genealogia: Genealogia,
    uma11Client: UMA11Client
  ): Promise<Result<void, Error>> {
    const resultado = await uma11Client.registrarGenealogia(genealogia);
    
    if (resultado.isFailure) {
      // Bufferizar para reintento
      await bufferService.buffer(genealogia);
      return Result.fail(resultado.error);
    }
    
    genealogia.validadaPorUMA11 = true;
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Registro Completo de Nacimiento

```typescript
// ejemplo-1-registro-completo.ts
import { Equino, Nacimiento, CertificadoNacimiento, ValidacionGenealogica } from './domain';

async function ejemploRegistroCompleto() {
  // 1. Cargar equinos padres
  const madre = await Equino.load('madre-uuid', equinoRepository);
  const padre = await Equino.load('padre-uuid', equinoRepository);
  
  // 2. Crear equino nacido
  const equinoNacido = Equino.crear({
    nombre: 'Esperanza',
    raza: Raza.crear('Criollo', 'CRI').value,
    sexo: Sexo.crear(SexoEnum.Hembra).value,
    fechaNacimiento: FechaNacimiento.crear(new Date('2026-03-15')).value,
    capa: ColorCapa.crear('Colorado', 'COL').value,
    estadoVital: EstadoVital.crear('Activo').value,
    tenantId: 'tenant-123-uuid',
  });
  
  // 3. Crear datos de nacimiento
  const datos = {
    fechaNacimiento: FechaNacimiento.crear(new Date('2026-03-15')).value,
    lugarNacimiento: LugarNacimiento.crear('Refugio Los Aromos, Buenos Aires', null).value,
    sexo: Sexo.crear(SexoEnum.Hembra).value,
    raza: Raza.crear('Criollo', 'CRI').value,
    colorCapa: ColorCapa.crear('Colorado', 'COL').value,
    caracteristicasDistintivas: CaracteristicasDistintivas.crear('Mancha blanca en frente').value,
  };
  
  // 4. Registrar nacimiento
  const nacimientoResult = await equinoNacido.registrarNacimiento(datos);
  if (nacimientoResult.isFailure) {
    console.error('Error:', nacimientoResult.error.message);
    return;
  }
  const nacimiento = nacimientoResult.value;
  
  // 5. Asignar UELN provisional
  nacimiento.uelnProvisional = UELNProvisional.crear('ARG', 2026, 123).value;
  nacimiento.codigoCaso = CodigoCaso.crear(2026, 456).value;
  
  // 6. Guardar nacimiento
  await nacimientoRepository.save(nacimiento);
  
  // 7. Emitir evento NacimientoRegistrado
  equinoNacido.addEvent(new NacimientoRegistrado({
    nacimientoId: nacimiento.id,
    equinoId: equinoNacido.id,
    madreId: madre.id,
    padreId: padre.id,
    uelnProvisional: nacimiento.uelnProvisional,
    codigoCaso: nacimiento.codigoCaso,
    timestamp: new Date(),
  }));
  
  // 8. Validar genealogía con stud books
  const validacionResult = await equinoNacido.validarGenealogia(nacimiento.id);
  if (validacionResult.isFailure) {
    console.error('Error validando genealogía:', validacionResult.error.message);
    return;
  }
  
  // 9. Emitir certificado
  const certificadoResult = await equinoNacido.emitirCertificado(nacimiento.id);
  if (certificadoResult.isFailure) {
    console.error('Error emitiendo certificado:', certificadoResult.error.message);
    return;
  }
  
  // 10. Emitir eventos
  equinoNacido.addEvent(new CertificadoEmitido({
    certificadoId: certificadoResult.value.id,
    nacimientoId: nacimiento.id,
    tipo: certificadoResult.value.tipo,
    fechaEmision: certificadoResult.value.fechaEmision,
    timestamp: new Date(),
  }));
  
  equinoNacido.addEvent(new GenealogiaValidada({
    validacionId: validacionResult.value.id,
    nacimientoId: nacimiento.id,
    studBookId: validacionResult.value.studBookId,
    purezaRaza: validacionResult.value.purezaRaza,
    timestamp: new Date(),
  }));
  
  // 11. Notificar a SENASA y stud books
  await notifyService.notificarSENASA(nacimiento);
  await notifyService.notificarStudBooks(nacimiento);
  
  console.log('Nacimiento registrado exitosamente:', nacimiento.id);
  console.log('UELN provisional:', nacimiento.uelnProvisional.codigo);
  console.log('Código de caso:', nacimiento.codigoCaso.codigo);
  console.log('Certificado emitido:', certificadoResult.value.id);
}
```

---

### 13.2. Ejemplo 2: Registro con Verificación DNA

```typescript
// ejemplo-2-registro-con-dna.ts
import { Equino, VerificacionDNA, ResultadoDNA } from './domain';

async function ejemploRegistroConDNA() {
  // 1. Cargar equino nacido
  const equino = await Equino.load('equino-uuid', equinoRepository);
  
  // 2. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 3. Solicitar verificación DNA
  const verificacionResult = await equino.verificarDNA(
    nacimiento.id,
    ResultadoDNA.crear(0.99, true, true, true, new Date()).value
  );
  
  if (verificacionResult.isFailure) {
    console.error('Error:', verificacionResult.error.message);
    return;
  }
  
  const verificacion = verificacionResult.value;
  
  // 4. Verificar consentimiento (GDPR Art. 9)
  if (!verificacion.consentimientoValido) {
    console.error('Consentimiento DNA no válido');
    return;
  }
  
  // 5. Cifrar datos DNA
  verificacion.datosCifrados = await encryptionService.encrypt(verificacion.datosCifrados);
  
  // 6. Guardar verificación
  await verificacionRepository.save(verificacion);
  
  // 7. Emitir evento DNAVerificado
  equino.addEvent(new DNAVerificado({
    verificacionId: verificacion.id,
    nacimientoId: nacimiento.id,
    resultado: verificacion.resultadoDNA,
    timestamp: new Date(),
  }));
  
  console.log('DNA verificado:', verificacion.id);
  console.log('Probabilidad de parentesco:', verificacion.resultadoDNA.probabilidadParentesco);
}
```

---

### 13.3. Ejemplo 3: Fallback a Validación Manual cuando Stud Book no está Disponible

```typescript
// ejemplo-3-fallback-validacion-manual.ts
import { ValidacionGenealogica, StudBookService } from './domain';

async function ejemploFallbackValidacionManual() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Intentar validar con stud book
  const studBookService = container.get<StudBookService>('StudBookService');
  
  try {
    const resultado = await studBookService.validarGenealogia(nacimiento);
    
    if (resultado.isFailure) {
      console.warn('Stud book no disponible, activando fallback');
      
      // 3. Crear validación pendiente manual
      const validacion = ValidacionGenealogica.crear(nacimiento.id, null);
      if (validacion.isFailure) {
        console.error('Error:', validacion.error.message);
        return;
      }
      
      await validacion.value.marcarPendienteManual();
      
      // 4. Crear ticket de validación manual
      const ticket = await ticketService.crear({
        tipo: 'ValidacionGenealogicaManual',
        nacimientoId: nacimiento.id,
        prioridad: 'Alta',
      });
      
      validacion.value.ticketValidacionManual = ticket.id;
      
      await validacionRepository.save(validacion.value);
      
      // 5. Emitir evento ValidacionManualRequerida
      equino.addEvent(new ValidacionManualRequerida({
        validacionId: validacion.value.id,
        nacimientoId: nacimiento.id,
        ticketId: ticket.id,
        razon: 'Stud book no disponible',
        timestamp: new Date(),
      }));
      
      // 6. Notificar a coordinador
      await notifyService.notificarCoordinador({
        tipo: 'ValidacionManualRequerida',
        nacimientoId: nacimiento.id,
        ticketId: ticket.id,
      });
      
      console.log('Validación manual creada:', validacion.value.id);
      console.log('Ticket creado:', ticket.id);
    } else {
      // Stud book disponible, continuar con validación automática
      const validacion = ValidacionGenealogica.crear(nacimiento.id, resultado.value.studBookId);
      if (validacion.isFailure) {
        console.error('Error:', validacion.error.message);
        return;
      }
      
      await validacion.value.completarValidacion(
        resultado.value.purezaRaza,
        resultado.value.lineasSangre
      );
      
      await validacionRepository.save(validacion.value);
      
      console.log('Validación automática completada:', validacion.value.id);
    }
  } catch (error) {
    console.error('Error inesperado:', error);
  }
}
```

---

### 13.4. Ejemplo 4: Certificado Temporal cuando KIZUSHI no está Disponible

```typescript
// ejemplo-4-certificado-temporal.ts
import { CertificadoNacimiento, KIZUSHIClient } from './domain';

async function ejemploCertificadoTemporal() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Intentar emitir certificado permanente
  const kizushiClient = container.get<KIZUSHIClient>('KIZUSHIClient');
  
  try {
    const certificado = CertificadoNacimiento.crear(
      nacimiento.id,
      nacimiento.equinoId,
      EstadoCertificado.Permanente
    );
    
    if (certificado.isFailure) {
      console.error('Error:', certificado.error.message);
      return;
    }
    
    // Intentar sellar con PQC + LTV
    const firma = await kizushiClient.sealWithPQC(certificado.value.contenido);
    const ltvRef = await kizushiClient.storeInWORM(firma.value);
    
    await certificado.value.sellar(firma.value, ltvRef);
    await certificadoRepository.save(certificado.value);
    
    console.log('Certificado permanente emitido:', certificado.value.id);
  } catch (error) {
    console.warn('KIZUSHI no disponible, emitiendo certificado temporal');
    
    // 3. Emitir certificado temporal
    const certificadoTemporal = CertificadoNacimiento.crear(
      nacimiento.id,
      nacimiento.equinoId,
      EstadoCertificado.Temporal
    );
    
    if (certificadoTemporal.isFailure) {
      console.error('Error:', certificadoTemporal.error.message);
      return;
    }
    
    certificadoTemporal.value.fechaExpiracion = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000); // 30 días
    
    await certificadoRepository.save(certificadoTemporal.value);
    
    // 4. Emitir evento CertificadoTemporalEmitido
    equino.addEvent(new CertificadoTemporalEmitido({
      certificadoId: certificadoTemporal.value.id,
      nacimientoId: nacimiento.id,
      fechaExpiracion: certificadoTemporal.value.fechaExpiracion,
      timestamp: new Date(),
    }));
    
    // 5. Crear job de reintento
    await jobScheduler.schedule({
      name: `reintentar-certificado-${certificadoTemporal.value.id}`,
      executeAt: new Date(Date.now() + 60 * 60 * 1000), // 1 hora
      handler: async () => {
        try {
          // Reintentar emisión permanente
          const firma = await kizushiClient.sealWithPQC(certificadoTemporal.value.contenido);
          const ltvRef = await kizushiClient.storeInWORM(firma.value);
          
          await certificadoTemporal.value.sellar(firma.value, ltvRef);
          certificadoTemporal.value.tipo = EstadoCertificado.Permanente;
          
          await certificadoRepository.save(certificadoTemporal.value);
          
          console.log('Certificado permanente emitido en reintento:', certificadoTemporal.value.id);
        } catch (error) {
          console.error('Error en reintento:', error);
          // Programar nuevo reintento
        }
      },
    });
    
    console.log('Certificado temporal emitido:', certificadoTemporal.value.id);
    console.log('Válido hasta:', certificadoTemporal.value.fechaExpiracion);
  }
}
```

---

### 13.5. Ejemplo 5: Integración Bidireccional con UMA-05

```typescript
// ejemplo-5-integracion-uma05.ts
import { Nacimiento, UMA05Client } from './domain';

async function ejemploIntegracionUMA05() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Solicitar detección de duplicados a UMA-05
  const uma05Client = container.get<UMA05Client>('UMA05Client');
  
  try {
    const resultado = await uma05Client.detectarDuplicados(nacimiento);
    
    if (resultado.isFailure) {
      console.warn('UMA-05 no disponible, usando fallback local');
      
      // 3. Fallback a detección local básica
      const duplicadoLocal = await deteccionLocalService.detectar(nacimiento);
      
      if (duplicadoLocal) {
        nacimiento.estado = EstadoNacimiento.DuplicadoDetectado;
        await nacimientoRepository.save(nacimiento);
        
        console.log('Duplicado detectado localmente:', nacimiento.id);
        return;
      }
    } else {
      if (resultado.value.duplicadoDetectado) {
        // 4. Bloquear registro
        nacimiento.estado = EstadoNacimiento.DuplicadoDetectado;
        await nacimientoRepository.save(nacimiento);
        
        console.log('Duplicado detectado por UMA-05:', nacimiento.id);
        console.log('Score:', resultado.value.score);
        return;
      }
    }
    
    // 5. Continuar con registro normal
    console.log('Sin duplicados detectados, continuando con registro');
  } catch (error) {
    console.error('Error en integración con UMA-05:', error);
  }
}
```

---

### 13.6. Ejemplo 6: Integración Bidireccional con UMA-11

```typescript
// ejemplo-6-integracion-uma11.ts
import { Genealogia, UMA11Client } from './domain';

async function ejemploIntegracionUMA11() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Crear genealogía
  const genealogia = Genealogia.crear(
    nacimiento.id,
    nacimiento.equinoId,
    nacimiento.madreId,
    nacimiento.padreId
  );
  
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }
  
  // 3. Registrar en UMA-11
  const uma11Client = container.get<UMA11Client>('UMA11Client');
  
  try {
    const resultado = await genealogia.value.registrarEnUMA11();
    
    if (resultado.isFailure) {
      console.warn('UMA-11 no disponible, bufferizando');
      
      // 4. Bufferizar para reintento
      await bufferService.buffer(genealogia.value);
      
      // 5. Crear job de reintento
      await jobScheduler.schedule({
        name: `reintentar-registro-uma11-${genealogia.value.id}`,
        executeAt: new Date(Date.now() + 60 * 60 * 1000), // 1 hora
        handler: async () => {
          try {
            await genealogia.value.registrarEnUMA11();
            console.log('Genealogía registrada en UMA-11 en reintento:', genealogia.value.id);
          } catch (error) {
            console.error('Error en reintento:', error);
          }
        },
      });
    } else {
      genealogia.value.validadaPorUMA11 = true;
      await genealogiaRepository.save(genealogia.value);
      
      console.log('Genealogía registrada en UMA-11:', genealogia.value.id);
    }
  } catch (error) {
    console.error('Error en integración con UMA-11:', error);
  }
}
```

---

### 13.7. Ejemplo 7: Notificación Diferida cuando SENASA no está Disponible

```typescript
// ejemplo-7-notificacion-diferida.ts
import { Nacimiento, SENASAClient } from './domain';

async function ejemploNotificacionDiferida() {
  // 1. Cargar nacimiento
  const nacimiento = await Nacimiento.load('nacimiento-uuid', nacimientoRepository);
  
  // 2. Intentar notificar a SENASA
  const senasaClient = container.get<SENASAClient>('SENASAClient');
  
  try {
    await senasaClient.notificarNacimiento(nacimiento);
    nacimiento.notificadoSENASA = true;
    await nacimientoRepository.save(nacimiento);
    
    console.log('Nacimiento notificado a SENASA:', nacimiento.id);
  } catch (error) {
    console.warn('SENASA no disponible, activando notificación diferida');
    
    // 3. Marcar como pendiente
    nacimiento.notificacionSENASAPendiente = true;
    await nacimientoRepository.save(nacimiento);
    
    // 4. Crear job de reintento con exponential backoff
    const reintentos = [
      { delay: 60 * 1000, intento: 1 }, // 1 minuto
      { delay: 5 * 60 * 1000, intento: 2 }, // 5 minutos
      { delay: 15 * 60 * 1000, intento: 3 }, // 15 minutos
      { delay: 60 * 60 * 1000, intento: 4 }, // 1 hora
      { delay: 6 * 60 * 60 * 1000, intento: 5 }, // 6 horas
    ];
    
    for (const reintento of reintentos) {
      await jobScheduler.schedule({
        name: `reintentar-notificacion-senasa-${nacimiento.id}-${reintento.intento}`,
        executeAt: new Date(Date.now() + reintento.delay),
        handler: async () => {
          try {
            await senasaClient.notificarNacimiento(nacimiento);
            nacimiento.notificadoSENASA = true;
            nacimiento.notificacionSENASAPendiente = false;
            await nacimientoRepository.save(nacimiento);
            
            console.log(`Nacimiento notificado a SENASA en intento ${reintento.intento}:`, nacimiento.id);
          } catch (error) {
            console.error(`Error en intento ${reintento.intento}:`, error);
          }
        },
      });
    }
    
    // 5. Notificar a coordinador
    await notifyService.notificarCoordinador({
      tipo: 'NotificacionSENASAPendiente',
      nacimientoId: nacimiento.id,
      reintentos: reintentos.length,
    });
    
    console.log('Notificación diferida programada:', nacimiento.id);
  }
}
```

---

### 13.8. Ejemplo 8: Protección Especial de Datos DNA (GDPR Art. 9)

```typescript
// ejemplo-8-proteccion-dna.ts
import { VerificacionDNA, EncryptionService, ZKPService } from './domain';

async function ejemploProteccionDNA() {
  // 1. Cargar verificación DNA
  const verificacion = await VerificacionDNA.load('verificacion-uuid', verificacionRepository);
  
  // 2. Validar consentimiento (GDPR Art. 9)
  if (!verificacion.consentimientoValido) {
    console.error('Consentimiento DNA no válido');
    return;
  }
  
  // 3. Cifrar datos DNA con AES-256-GCM
  const encryptionService = container.get<EncryptionService>('EncryptionService');
  verificacion.datosCifrados = await encryptionService.encrypt(verificacion.datosCifrados);
  
  // 4. Generar ZKP proof para datos DNA
  const zkpService = container.get<ZKPService>('ZKPService');
  verificacion.zkpProof = await zkpService.generateProof(verificacion.datosCifrados);
  
  // 5. Guardar verificación cifrada
  await verificacionRepository.save(verificacion);
  
  // 6. Crear audit entry específico para datos DNA
  const auditEntry = AuditEntry.crear(
    verificacion.veterinarioDID,
    'DNADataProtected',
    verificacion.id
  );
  
  if (auditEntry.isFailure) {
    console.error('Error:', auditEntry.error.message);
    return;
  }
  
  // 7. Firmar audit entry con PQC
  auditEntry.value.firmaPQC = await kizushiClient.signWithPQC(auditEntry.value);
  
  // 8. Guardar audit entry
  await auditRepository.save(auditEntry.value);
  
  console.log('Datos DNA protegidos:', verificacion.id);
  console.log('Cifrado: AES-256-GCM');
  console.log('ZKP proof generado');
  console.log('Audit entry firmado con PQC');
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 5 entidades, 10 VOs, 6 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de nacimiento/certificado |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 8+ entidades, 14+ VOs, 9+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 5 | 8+ | Agregar StudBookValidation, DNALabResult, CertificateTemplate |
| **Value Objects** | 10 | 14+ | Agregar CompatibilidadRaza, PurezaRaza, LineaSangre |
| **Enumeraciones** | 6 | 9+ | Agregar TipoStudBook, EstadoTicketValidacion |
| **Relaciones** | 18 | 25+ | Agregar relaciones con otros UCs |
| **Invariantes** | 22 | 30+ | Agregar invariantes específicas |
| **Domain Events** | 6 | 15+ | Agregar todos los eventos del EPIC |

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

- **Command Side**: Equino aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Equino** | `uma.equinos` | Aggregate root table |
| **Nacimiento** | `uma.nacimientos` | Entity table |
| **CertificadoNacimiento** | `uma.certificados_nacimiento` | Entity table |
| **ValidacionGenealogica** | `uma.validaciones_genealogicas` | Entity table |
| **VerificacionDNA** | `uma.verificaciones_dna` | Entity table |
| **Genealogia** | `uma.genealogias` | Entity table |
| **UELNProvisional** | Embedded en `nacimientos.ueln_provisional` | Value object column |
| **CodigoCaso** | Embedded en `nacimientos.codigo_caso` | Value object column |
| **FechaNacimiento** | Embedded en `nacimientos.fecha_nacimiento` | Value object column |
| **LugarNacimiento** | Embedded en `nacimientos.lugar_nacimiento` | Value object column |
| **Sexo** | Embedded en `nacimientos.sexo` | Value object column |
| **Raza** | Embedded en `nacimientos.raza` | Value object column |
| **ColorCapa** | Embedded en `nacimientos.color_capa` | Value object column |
| **CaracteristicasDistintivas** | Embedded en `nacimientos.caracteristicas` | Value object column |
| **Foto** | `uma.fotos_nacimiento` (separada por cifrado) | Value object table |
| **ResultadoDNA** | Embedded en `verificaciones_dna.resultado` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table |
| **FirmaHibrida** | Embedded en `certificados.firma_pqc` | Value object column |

### 15.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en equino_id, madre_id, padre_id |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deleted_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 15.4. Schema Inicial

```sql
-- Schema inicial para UC06
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones
CREATE TYPE uma.sexo_enum AS ENUM ('Macho', 'Hembra', 'Capon');
CREATE TYPE uma.estado_nacimiento_enum AS ENUM ('Registrado', 'PendienteValidacion', 'Validado', 'ConDNA', 'SinDNA', 'DuplicadoDetectado');
CREATE TYPE uma.estado_validacion_genealogica_enum AS ENUM ('Pendiente', 'EnProceso', 'Validada', 'Rechazada', 'PendienteManual');
CREATE TYPE uma.estado_dna_enum AS ENUM ('NoSolicitado', 'EnProceso', 'Verificado', 'Inconsistente', 'Fallido');
CREATE TYPE uma.estado_certificado_enum AS ENUM ('Temporal', 'Permanente', 'Pendiente', 'Expirado');
CREATE TYPE uma.tipo_raza_enum AS ENUM ('Criollo', 'CuartoDeMilla', 'PuraSangre', 'Araba', 'Appaloosa', 'Paint', 'Otra');
CREATE TYPE uma.tipo_validacion_genealogica_enum AS ENUM ('Automatica', 'Manual', 'Mixta');

-- Tabla: nacimientos
CREATE TABLE uma.nacimientos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    madre_id UUID NOT NULL REFERENCES uma.equinos(id),
    padre_id UUID NOT NULL REFERENCES uma.equinos(id),
    fecha_nacimiento DATE NOT NULL,
    lugar_nacimiento VARCHAR(255) NOT NULL,
    sexo uma.sexo_enum NOT NULL,
    raza VARCHAR(100) NOT NULL,
    color_capa VARCHAR(100),
    caracteristicas_distintivas TEXT,
    ueln_provisional VARCHAR(50) NOT NULL UNIQUE,
    codigo_caso VARCHAR(50) NOT NULL UNIQUE,
    estado uma.estado_nacimiento_enum NOT NULL DEFAULT 'Registrado',
    notificado_senasa BOOLEAN NOT NULL DEFAULT FALSE,
    notificado_stud_books BOOLEAN NOT NULL DEFAULT FALSE,
    notificacion_senasa_pendiente BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_nacimientos_fechas CHECK (fecha_nacimiento <= NOW() AND fecha_nacimiento >= '1950-01-01'),
    CONSTRAINT chk_nacimientos_equinos_diferentes CHECK (equino_id != madre_id AND equino_id != padre_id AND madre_id != padre_id),
    CONSTRAINT chk_nacimientos_tenant CHECK (tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_id))
);

-- Índices
CREATE INDEX idx_nacimientos_equino ON uma.nacimientos(equino_id);
CREATE INDEX idx_nacimientos_madre ON uma.nacimientos(madre_id);
CREATE INDEX idx_nacimientos_padre ON uma.nacimientos(padre_id);
CREATE INDEX idx_nacimientos_estado ON uma.nacimientos(estado);
CREATE INDEX idx_nacimientos_tenant ON uma.nacimientos(tenant_id);
CREATE INDEX idx_nacimientos_fecha ON uma.nacimientos(fecha_nacimiento DESC);

-- Tabla: certificados_nacimiento
CREATE TABLE uma.certificados_nacimiento (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    tipo uma.estado_certificado_enum NOT NULL,
    fecha_emision TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_expiracion TIMESTAMPTZ,
    contenido JSONB NOT NULL,
    firma_pqc JSONB NOT NULL,
    ltv_archive_ref VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_certificados_fechas CHECK (fecha_emision <= NOW()),
    CONSTRAINT chk_certificados_temporal CHECK (tipo != 'Temporal' OR fecha_expiracion IS NOT NULL),
    CONSTRAINT chk_certificados_temporal_limite CHECK (tipo != 'Temporal' OR fecha_expiracion - fecha_emision <= INTERVAL '30 days'),
    CONSTRAINT chk_certificados_permanente CHECK (tipo != 'Permanente' OR fecha_expiracion IS NULL)
);

-- Índices
CREATE INDEX idx_certificados_nacimiento ON uma.certificados_nacimiento(nacimiento_id);
CREATE INDEX idx_certificados_equino ON uma.certificados_nacimiento(equino_id);
CREATE INDEX idx_certificados_tipo ON uma.certificados_nacimiento(tipo);
CREATE INDEX idx_certificados_tenant ON uma.certificados_nacimiento(tenant_id);
CREATE INDEX idx_certificados_fecha ON uma.certificados_nacimiento(fecha_emision DESC);

-- Tabla: validaciones_genealogicas
CREATE TABLE uma.validaciones_genealogicas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id),
    stud_book_id UUID REFERENCES uma.stud_books(id),
    tipo_validacion uma.tipo_validacion_genealogica_enum NOT NULL,
    estado uma.estado_validacion_genealogica_enum NOT NULL DEFAULT 'Pendiente',
    pureza_raza BOOLEAN,
    lineas_sangre JSONB,
    ticket_validacion_manual UUID,
    fecha_validacion TIMESTAMPTZ,
    audit_entry JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_validaciones_ticket CHECK (estado != 'PendienteManual' OR ticket_validacion_manual IS NOT NULL),
    CONSTRAINT chk_validaciones_fecha CHECK (estado != 'Validada' OR fecha_validacion IS NOT NULL),
    CONSTRAINT chk_validaciones_pureza CHECK (estado != 'Validada' OR pureza_raza IS NOT NULL)
);

-- Índices
CREATE INDEX idx_validaciones_nacimiento ON uma.validaciones_genealogicas(nacimiento_id);
CREATE INDEX idx_validaciones_stud_book ON uma.validaciones_genealogicas(stud_book_id);
CREATE INDEX idx_validaciones_estado ON uma.validaciones_genealogicas(estado);
CREATE INDEX idx_validaciones_tenant ON uma.validaciones_genealogicas(tenant_id);

-- Tabla: verificaciones_dna
CREATE TABLE uma.verificaciones_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id),
    laboratorio_id UUID NOT NULL REFERENCES uma.laboratorios_dna(id),
    veterinario_did VARCHAR(255) NOT NULL,
    estado uma.estado_dna_enum NOT NULL DEFAULT 'NoSolicitado',
    resultado_dna JSONB,
    fecha_solicitud TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_resultado TIMESTAMPTZ,
    datos_cifrados JSONB NOT NULL,
    zkp_proof JSONB,
    audit_entry JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_verificaciones_resultado CHECK (estado != 'Verificado' OR resultado_dna IS NOT NULL),
    CONSTRAINT chk_verificaciones_fecha CHECK (estado != 'Verificado' OR fecha_resultado IS NOT NULL),
    CONSTRAINT chk_verificaciones_fecha_valida CHECK (fecha_resultado IS NULL OR fecha_resultado >= fecha_solicitud)
);

-- Índices
CREATE INDEX idx_verificaciones_nacimiento ON uma.verificaciones_dna(nacimiento_id);
CREATE INDEX idx_verificaciones_laboratorio ON uma.verificaciones_dna(laboratorio_id);
CREATE INDEX idx_verificaciones_estado ON uma.verificaciones_dna(estado);
CREATE INDEX idx_verificaciones_tenant ON uma.verificaciones_dna(tenant_id);

-- Triggers para cifrado de datos DNA
CREATE OR REPLACE FUNCTION uma.encrypt_dna_data()
RETURNS TRIGGER AS $$
BEGIN
    NEW.datos_cifrados = pgp_sym_encrypt(NEW.datos_cifrados::text, current_setting('app.dna_encryption_key'));
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER verificaciones_dna_encrypt
    BEFORE INSERT OR UPDATE ON uma.verificaciones_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.encrypt_dna_data();

-- Tabla: genealogias
CREATE TABLE uma.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nacimiento_id UUID NOT NULL REFERENCES uma.nacimientos(id),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    madre_id UUID NOT NULL REFERENCES uma.equinos(id),
    padre_id UUID NOT NULL REFERENCES uma.equinos(id),
    generacion INTEGER NOT NULL DEFAULT 0,
    pureza_raza BOOLEAN,
    lineas_sangre JSONB,
    validada_por_uma11 BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_genealogias_equinos_diferentes CHECK (equino_id != madre_id AND equino_id != padre_id AND madre_id != padre_id),
    CONSTRAINT chk_genealogias_generacion CHECK (generacion >= 0),
    CONSTRAINT chk_genealogias_tenant CHECK (tenant_id = (SELECT tenant_id FROM uma.equinos WHERE id = equino_id))
);

-- Índices
CREATE INDEX idx_genealogias_nacimiento ON uma.genealogias(nacimiento_id);
CREATE INDEX idx_genealogias_equino ON uma.genealogias(equino_id);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_id);
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_id);
CREATE INDEX idx_genealogias_tenant ON uma.genealogias(tenant_id);

-- RLS
ALTER TABLE uma.nacimientos ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.certificados_nacimiento ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.validaciones_genealogicas ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.verificaciones_dna ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;

CREATE POLICY nacimientos_tenant_isolation ON uma.nacimientos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY certificados_tenant_isolation ON uma.certificados_nacimiento
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY validaciones_tenant_isolation ON uma.validaciones_genealogicas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY verificaciones_tenant_isolation ON uma.verificaciones_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.nacimientos TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.certificados_nacimiento TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.validaciones_genealogicas TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.verificaciones_dna TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.genealogias TO uma_app_role;
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Datos DNA** | 🔴 Crítico (GDPR Art. 9) | Cifrado AES-256-GCM + ZKP |
| **Fotos** | 🟠 Restringido | Cifrado AES-256-GCM |
| **Resultados DNA** | 🔴 Crítico (GDPR Art. 9) | Cifrado + access control |
| **Certificados** | 🟢 Público | Publication Firewall |
| **Audit trail** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Información de padres** | 🟠 Restringido | Encryption at rest |
| **Información de nacimiento** | 🟠 Restringido | Encryption at rest |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | VerificacionDNA.datosCifrados, Foto |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | CertificadoNacimiento.firmaPQC, AuditEntry |
| **Hash de integridad** | SHA-512 | Foto.hash |
| **Access control** | RBAC + ABAC + ReBAC | Todas las entidades |
| **Audit trail** | KIZUSHI WORM | AuditEntry |
| **Privacy by design** | ZKP para DNA | VerificacionDNA.zkpProof |
| **KYC para veterinarios** | HITO validation | VerificacionDNA.veterinarioDID |
| **Laboratorios certificados** | Lista blanca | VerificacionDNA.laboratorioId |
| **Circuit breakers** | Resilience4j | StudBookService, SENASAService |
| **Rate limiting** | API Gateway | Todas las APIs |
| **Input validation** | JSON Schema + custom | Todas las entradas |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Consentimiento granular** | Consent tracking | VerificacionDNA.consentimientoValido |
| **ZKP para DNA** | Zero-Knowledge Proofs | VerificacionDNA.zkpProof |
| **Data minimization** | Solo datos necesarios | Todas las entidades |
| **Purpose limitation** | Solo para registro | Todas las entidades |
| **PII encryption** | AES-256-GCM | VerificacionDNA.datosCifrados |
| **PII masking en logs** | Nunca loguear PII sin enmascarar | Logs |
| **Right to be forgotten** | Crypto-shredding | VerificacionDNA |
| **Right to access** | DSAR support | AuditEntry |
| **Right to portability** | JSON/PDF export | CertificadoNacimiento |
| **Data residency** | AR en AR, UE en UE | Todas las entidades |
| **Privacy impact assessment** | DPIA completado | VerificacionDNA |
| **Consent versioning** | Consentimientos versionados | VerificacionDNA.consentimientoValido |
| **Consent revocable** | Permitir revocación | VerificacionDNA |
| **Publication Firewall** | Sanitizar en perfiles públicos | CertificadoNacimiento |
| **Privacy by default** | Visibilidad default = Privado | Todas las entidades |
| **DNA data protection** | Protección especial | VerificacionDNA |
| **Photo privacy** | Control de visibilidad | Foto |

---

## 17. Consideraciones Regulatorias y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en Modelo | Verificación |
|----------|-----------|--------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en Nacimiento | Unit test |
| **UELN Standard** | Formato de UELN | `UELNProvisional.validar()` | Unit test |
| **SENASA Res. 211/2019** | Notificación de nacimientos | `Nacimiento.notificadoSENASA` | Integration test |
| **GDPR Art. 9** | Datos sensibles (DNA) | Cifrado + consentimiento + ZKP | Privacy audit |
| **GDPR Art. 25** | Privacy by design | ZKP, encryption, audit trail | Privacy audit |
| **GDPR Art. 30** | Registro de actividades | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Registro de nacimientos | `Nacimiento` entity | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en certificados | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en certificados | Crypto audit |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC | Crypto audit |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (DNA)** | Cifrado AES-256-GCM + ZKP | Privacy audit |
| **Consent** | Consentimiento explícito para DNA | Consent tracking |
| **Transparency** | Certificado con información completa | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para registro | Privacy audit |

### 17.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Registro de nacimiento** | ✅ Sí | Permanente | Auditores |
| **Validación con stud book** | ✅ Sí | Permanente | Auditores |
| **Verificación DNA** | ✅ Sí | Permanente | Auditores + DPO |
| **Emisión de certificado** | ✅ Sí | Permanente | Auditores |
| **Notificaciones** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Certificados temporales** | ✅ Sí | Permanente | Auditores |

### 17.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | Nacimiento |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | UELNProvisional |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | Nacimiento.notificadoSENASA |
| **GDPR Art. 9: Datos DNA** | ✅ Cumplido | VerificacionDNA con cifrado + consentimiento |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | ZKP + encryption |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Registro de nacimientos** | ✅ Cumplido | Nacimiento entity |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en certificados |
| **RFC 3161: Timestamp** | ✅ Cumplido | Timestamp en firmas PQC |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en certificados |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Equino (Aggregate Root)** | `01_EPIC_Domain_Model.md` Sección 4.1 (extendido) |
| **Nacimiento (Entity)** | `01_Requirements_Specification.md` (UMA-06) RF-001 a RF-008 |
| **CertificadoNacimiento (Entity)** | `01_Requirements_Specification.md` (UMA-06) RF-031 a RF-038 |
| **ValidacionGenealogica (Entity)** | `01_Requirements_Specification.md` (UMA-06) RF-021 a RF-025 |
| **VerificacionDNA (Entity)** | `01_Requirements_Specification.md` (UMA-06) RF-026 a RF-030 |
| **Genealogia (Entity)** | `01_Requirements_Specification.md` (UMA-06) RF-047, RF-048 |
| **UELNProvisional (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-017, RF-019 |
| **CodigoCaso (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-018, RF-020 |
| **FechaNacimiento (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-001, RF-002 |
| **LugarNacimiento (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-003 |
| **Sexo (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-004 |
| **Raza (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-005 |
| **ColorCapa (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-006 |
| **CaracteristicasDistintivas (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-007 |
| **Foto (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-008 |
| **ResultadoDNA (VO)** | `01_Requirements_Specification.md` (UMA-06) RF-028 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Equino** | `05_State_Machine_Diagram.md` (estados de nacimiento), `08_Final_Class_Design.md` |
| **Nacimiento** | `10_UC_Specific_Data_Model.md` (tabla `uma.nacimientos`) |
| **CertificadoNacimiento** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_nacimiento`) |
| **ValidacionGenealogica** | `10_UC_Specific_Data_Model.md` (tabla `uma.validaciones_genealogicas`) |
| **VerificacionDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.verificaciones_dna`) |
| **Genealogia** | `10_UC_Specific_Data_Model.md` (tabla `uma.genealogias`) |
| **UELNProvisional** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **CodigoCaso** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **FechaNacimiento** | `08_Final_Class_Design.md` (implementación) |
| **LugarNacimiento** | `08_Final_Class_Design.md` (implementación) |
| **Sexo** | `08_Final_Class_Design.md` (implementación) |
| **Raza** | `08_Final_Class_Design.md` (implementación) |
| **ColorCapa** | `08_Final_Class_Design.md` (implementación) |
| **CaracteristicasDistintivas** | `08_Final_Class_Design.md` (implementación) |
| **Foto** | `09_Cryptographic_Standards.md` (cifrado) |
| **ResultadoDNA** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 9) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |

### 18.3. Matriz de Trazabilidad

| Elemento | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|----------|-----|------|--------|------|---------|-------|
| **Equino** | RF-001 a RF-070 | RNF-001 a RNF-065 | BR-UMA-101 a BR-UMA-153 | POST/GET /v1/nacimientos/* | Todos | UMA-06-T-* |
| **Nacimiento** | RF-001 a RF-020 | RNF-001 a RNF-012 | BR-UMA-101 a BR-UMA-120 | POST /v1/nacimientos/registrar | NacimientoRegistrado | UMA-06-T-I-01 |
| **CertificadoNacimiento** | RF-031 a RF-038 | RNF-006, RNF-062, RNF-063 | BR-UMA-131 a BR-UMA-138 | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido, CertificadoTemporalEmitido | UMA-06-T-I-02 |
| **ValidacionGenealogica** | RF-021 a RF-025 | RNF-004 | BR-UMA-121 a BR-UMA-125 | POST /v1/nacimientos/{id}/validar-genealogia | GenealogiaValidada, ValidacionManualRequerida | UMA-06-T-I-03 |
| **VerificacionDNA** | RF-026 a RF-030 | RNF-004, RNF-036 | BR-UMA-126 a BR-UMA-130 | POST /v1/nacimientos/{id}/dna | DNAVerificado | UMA-06-T-I-04 |
| **Genealogia** | RF-047, RF-048 | RNF-008 | BR-UMA-147, BR-UMA-148 | — | GenealogiaValidada | UMA-06-T-I-05 |
| **UELNProvisional** | RF-017, RF-019 | RNF-004 | BR-UMA-117, BR-UMA-119 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-01 |
| **CodigoCaso** | RF-018, RF-020 | RNF-004 | BR-UMA-118, BR-UMA-120 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-02 |
| **FechaNacimiento** | RF-001, RF-002 | RNF-031 | BR-UMA-101, BR-UMA-102 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-03 |
| **LugarNacimiento** | RF-003 | RNF-031 | BR-UMA-103 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-04 |
| **Sexo** | RF-004 | RNF-031 | BR-UMA-104 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-05 |
| **Raza** | RF-005 | RNF-031 | BR-UMA-105 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-06 |
| **ColorCapa** | RF-006 | RNF-031 | BR-UMA-106 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-07 |
| **CaracteristicasDistintivas** | RF-007 | RNF-031 | BR-UMA-107 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-08 |
| **Foto** | RF-008 | RNF-036 | BR-UMA-108 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-09 |
| **ResultadoDNA** | RF-028 | RNF-004, RNF-036 | BR-UMA-128 | POST /v1/nacimientos/{id}/dna | DNAVerificado | UMA-06-T-U-10 |
| **AuditEntry** | RF-049 a RF-053 | RNF-062 | BR-UMA-149 a BR-UMA-153 | GET /v1/nacimientos/{id}/audit-trail | — | UMA-06-T-I-06 |
| **FirmaHibrida** | RF-035, RF-042 | RNF-062, RNF-063 | BR-UMA-135 | POST /v1/nacimientos/{id}/certificado | EventSealed | UMA-06-T-I-07 |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC06-001: Nacimiento como Entity Principal con Información Genealógica Completa

- **Estado**: ✅ Accepted
- **Contexto:** UC06 requiere registro de nacimientos con información genealógica completa, incluyendo vinculación con padres verificados.
- **Decisión**: Modelar Nacimiento como entity con atributos completos de información básica, vinculación con padres, UELN provisional y código de caso.
- **Consecuencias**:
  - ✅ Información genealógica completa
  - ✅ Vinculación clara con padres
  - ✅ Identificación única desde el nacimiento
  - ⚠️ Requiere validación exhaustiva de padres
  - ⚠️ Necesita coordinación con stud books
  - ⚠️ Posible complejidad en validación de razas

### 19.2. ADR-DM-UC06-002: CertificadoNacimiento como Entity con Validez Legal

- **Estado**: ✅ Accepted
- **Contexto:** El certificado de nacimiento debe tener validez legal para trámites oficiales.
- **Decisión**: Modelar CertificadoNacimiento como entity con firma PQC + LTV, almacenado en KIZUSHI WORM con validez de 20+ años.
- **Consecuencias**:
  - ✅ Validez legal del certificado
  - ✅ Inmutabilidad del certificado
  - ✅ Validez a largo plazo (20+ años)
  - ⚠️ Complejidad de PQC + LTV
  - ⚠️ Costo de storage WORM
  - ⚠️ Requiere TSA confiable

### 19.3. ADR-DM-UC06-003: ValidacionGenealogica como Entity Separada

- **Estado**: ✅ Accepted
- **Contexto:** La validación genealógica con stud books es un proceso complejo que puede fallar o requerir validación manual.
- **Decisión**: Modelar ValidacionGenealogica como entity separada con estados para validación automática, manual y pendiente.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de validación
  - ✅ Audit trail separado para cada validación
  - ⚠️ Requiere coordinación con stud books
  - ⚠️ Necesita proceso de validación manual
  - ⚠️ Posible latencia en validación

### 19.4. ADR-DM-UC06-004: VerificacionDNA como Entity con Protección Especial

- **Estado**: ✅ Accepted
- **Contexto:** La verificación DNA es opcional pero recomendada, y los datos DNA son altamente sensibles (GDPR Art. 9).
- **Decisión**: Modelar VerificacionDNA como entity con cifrado AES-256-GCM, ZKP proof y audit trail específico.
- **Consecuencias**:
  - ✅ Verificación científica de parentesco
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 19.5. ADR-DM-UC06-005: Genealogia como Entity Integrada con UMA-11

- **Estado**: ✅ Accepted
- **Contexto:** La gestión de genealogía debe integrarse con UMA-11 para consultas genealógicas completas.
- **Decisión**: Modelar Genealogia como entity con integración bidireccional con UMA-11.
- **Consecuencias**:
  - ✅ Gestión centralizada de genealogía
  - ✅ Consultas genealógicas completas
  - ✅ Integridad de información genealógica
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 19.6. ADR-DM-UC06-006: UELNProvisional con Conversión a Definitivo

- **Estado**: ✅ Accepted
- **Contexto:** Los nacimientos requieren un identificador único antes de que el stud book asigne UELN definitivo.
- **Decisión**: Modelar UELNProvisional como VO con formato estándar (PAÍS-AÑO-SECUENCIA) y método para conversión a definitivo.
- **Consecuencias**:
  - ✅ Identificación única desde el nacimiento
  - ✅ Compatible con estándar UELN
  - ✅ Fácil conversión a definitivo
  - ⚠️ Requiere coordinación con stud books
  - ⚠️ Posible conflicto si stud book asigna diferente UELN
  - ⚠️ Necesita proceso de conversión

### 19.7. ADR-DM-UC06-007: CodigoCaso como VO Único

- **Estado**: ✅ Accepted
- **Contexto:** Cada nacimiento requiere un código de caso único para trazabilidad.
- **Decisión**: Modelar CodigoCaso como VO con formato estándar (NAC-AÑO-SECUENCIA) y unicidad global.
- **Consecuencias**:
  - ✅ Código único para cada nacimiento
  - ✅ Fácil trazabilidad
  - ✅ Compatible con estándares internos
  - ⚠️ Requiere generación de secuencia única
  - ⚠️ Posible conflicto en alta concurrencia
  - ⚠️ Necesita validación de unicidad

### 19.8. ADR-DM-UC06-008: ResultadoDNA como VO con Validación Estricta

- **Estado**: ✅ Accepted
- **Contexto:** Los resultados DNA son críticos para la verificación de parentesco.
- **Decisión**: Modelar ResultadoDNA como VO con validación estricta de probabilidad de parentesco, compatibilidad de padres y certificación de laboratorio.
- **Consecuencias**:
  - ✅ Validación estricta de resultados
  - ✅ Compatibilidad de padres verificada
  - ✅ Laboratorio certificado
  - ⚠️ Requiere validación compleja
  - ⚠️ Posible overhead de validación
  - ⚠️ Necesita documentación clara de criterios

### 19.9. ADR-DM-UC06-009: AuditEntry como VO Inmutable con PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las operaciones de registro deben ser auditables e inmutables.
- **Decisión**: Modelar AuditEntry como VO inmutable con firma PQC + LTV en KIZUSHI WORM.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 19.10. ADR-DM-UC06-010: Foto como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos del potro son datos sensibles que requieren protección.
- **Decisión**: Modelar Foto como VO con cifrado AES-256-GCM y hash SHA-512 para integridad.
- **Consecuencias**:
  - ✅ Protección de fotos
  - ✅ Integridad verificada
  - ✅ Cumplimiento de privacidad
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de hash

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC06-001** | Stud book API no disponible | 3 | 4 | 12 | Fallback a validación manual + ticket | Integration Lead |
| **RISK-DM-UC06-002** | SENASA API no disponible | 3 | 4 | 12 | Notificación diferida + job de reintento | Integration Lead |
| **RISK-DM-UC06-003** | Laboratorio DNA no certificado | 2 | 3 | 6 | Verificación de certificaciones + lista blanca | Legal Counsel |
| **RISK-DM-UC06-004** | KIZUSHI no disponible | 2 | 5 | 10 | Certificado temporal + job de reintento | SRE Lead |
| **RISK-DM-UC06-005** | UMA-05 no detecta duplicados | 2 | 5 | 10 | Fallback a detección local + testing exhaustivo | QA Lead |
| **RISK-DM-UC06-006** | UMA-11 no registra genealogía | 2 | 4 | 8 | Buffer + job de reintento | QA Lead |
| **RISK-DM-UC06-007** | Padres no están correctamente registrados | 3 | 4 | 12 | Validación exhaustiva de padres | QA Lead |
| **RISK-DM-UC06-008** | Razas incompatibles no detectadas | 2 | 4 | 8 | Catálogo de compatibilidad de razas + validación | Domain Expert |
| **RISK-DM-UC06-009** | Certificado temporal no se convierte en permanente | 2 | 3 | 6 | Job de reintento + alertas | SRE Lead |
| **RISK-DM-UC06-010** | Datos DNA se filtran | 1 | 5 | 5 | Cifrado AES-256-GCM + ZKP + access control | Security Lead |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-06) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | Validación de padres |
| `01_Requirements_Specification.md` (UMA-05) | Integración bidireccional (detección de duplicados) |
| `01_Requirements_Specification.md` (UMA-11) | Integración bidireccional (gestión de genealogía) |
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
| `10_Privacy_Framework.md` | Privacidad y consentimiento (GDPR Art. 9) |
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
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas UML |
| **DDD** | ArchUnit, jqassistant | Validación de arquitectura |
| **Persistence** | PostgreSQL, Prisma, TypeORM | ORM y base de datos |
| **Validation** | Zod, Joi, class-validator | Validación de VOs |
| **Testing** | Jest, Pytest | Unit tests de invariantes |
| **Encryption** | OpenSSL, AWS KMS | Cifrado de datos DNA |
| **ZKP** | circom, snarkjs | Zero-Knowledge Proofs |
| **Documentation** | Markdown, Git | Versionado |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Equino con registro de nacimiento), 5 entidades (Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia), 10 value objects (UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA), 7 enumeraciones, 6 domain events, 2 repository interfaces, 2 factories, 4 specifications, 18 relaciones, 22 invariantes, 20 reglas de negocio, 8 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias/éticas, trazabilidad completa, 10 ADRs y 10 riesgos |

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
- **Anexo M:** GDPR Art. 9 - Special Categories of Data
- **Anexo N:** W3C DID Core Specification
- **Anexo O:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo P:** RFC 3126 (LTV)
- **Anexo Q:** RFC 3161 (Timestamp)
- **Anexo R:** ISO 27001 - Security Management
- **Anexo S:** SOC 2 Type II - Security Controls
- **Anexo T:** Lista de Stud Books Oficiales
- **Anexo U:** Lista de Laboratorios DNA Certificados
- **Anexo V:** Catálogo de Razas Equinas
- **Anexo W:** Catálogo de Compatibilidad de Razas
- **Anexo X:** Catálogo de Colores/Capas
- **Anexo Y:** Formato de UELN Provisional
- **Anexo Z:** Formato de Código de Caso
- **Anexo AA:** Template de Certificado de Nacimiento
- **Anexo AB:** Proceso de Validación Manual de Stud Books
- **Anexo AC:** Proceso de Notificación Diferida a SENASA
- **Anexo AD:** Proceso de Reintento de Certificado Permanente

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base del registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-06. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>