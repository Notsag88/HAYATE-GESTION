# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, QA Leads, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama de Clases Inicial (UML)](#5-diagrama-de-clases-inicial-uml)
- [6. Aggregate Root: Importacion (Proceso de Importación Masiva)](#6-aggregate-root-importacion-proceso-de-importación-masiva)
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

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-07: Importación Masiva de Equinos Legacy**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD, UMA-05: detección de duplicados, UMA-06: registro de nacimiento), este UC introduce **nuevas entidades de dominio** específicas del proceso de migración masiva de datos legacy, con particularidades únicas:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Procesamiento asíncrono** con jobs en cola y dashboard de progreso
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** con scripts custom en sandbox
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Rollback transaccional** completo en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Resolución asistida** de datos inconsistentes
- **Logs detallados** con estadísticas y reportes exportables
- **Integración bidireccional** con UMA-03, UMA-04, UMA-05
- **Fallback graceful** a validación manual, notificación diferida, asignación local
- **Protección especial** de datos legacy (cifrado AES-256-GCM)
- **Checkpointing** para recovery ante fallos
- **Audit trail inmutable** con firmas PQC + LTV
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-07
2. **Identificar entidades y value objects** específicos de migración masiva
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse durante la importación
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar procesamiento asíncrono** con jobs, lotes y checkpoints
10. **Modelar rollback transaccional** como estrategia de recovery
11. **Modelar integración bidireccional** con UMA-03, UMA-04, UMA-05
12. **Modelar protección especial** de datos legacy (GDPR Art. 25)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) | UMA-05 (Detección Duplicados) | UMA-06 (Registro Nacimiento) | UMA-07 (Importación Masiva) |
|---------|---------------------|---------------------|------------------------|---------------------|------------------------------|------------------------------|------------------------------|
| **Aggregate Root** | Equino (creación) | EquinoNN (creación) | Equino (actualización + migración) | Equino (gestión CRUD) | Equino (detección + resolución) | Equino (registro de nacimiento) | **Importacion (proceso de importación)** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | Create + Validate + Certify | **Bulk Import + Transform + Validate + Async Process** |
| **Volumen** | 1 | 1 | 1 | 1 | 1 | 1 | **Miles/millones** |
| **Entidades nuevas** | — | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada | HistorialEstados, DIDMigracion, AlertaRegularizacion | HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion | DeteccionDuplicado, ColaRevisionDuplicados, RevisionManual, MergeIdentidades, Desambiguacion, MLModel, MLMetric | Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia | **Importacion, ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado** |
| **VOs nuevos** | Microchip, UELN, etc. | DIDProvisional, CodigoCasoNN | DIDDefinitivo, TransicionEstado | EstadoVerificacion, JustificacionDesvinculacion | ScoreSimilitud, Features, DecisionML, DecisionHumana, Threshold, MLMetricValue | UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA | **ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion** |
| **Domain Events** | EquinoRegistrado | EquinoNNCreado | EquinoRegularizado, DIDMigrado | IdentificadorVinculado, Verificado, Actualizado, Desvinculado | DuplicadoDetectado, DuplicadoProbableDetectado, DuplicadoResuelto, IdentidadesFusionadas, DesambiguacionCompletada, MLModelDesactivado, ThresholdAjustado | NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido | **ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, DuplicadoDetectado, IdentificadorAsignado, ProgresoActualizado, LoteProcesado, ErrorDetectado** |
| **Multi-formato** | No | No | No | No | No | No | **Sí (CSV, Excel, JSON, XML, legacy)** |
| **Async processing** | No | No | No | No | No | No | **Sí** |
| **Data transformation** | No | No | No | No | No | No | **Sí** |
| **Field mapping** | No | No | No | No | No | No | **Sí** |
| **Rollback** | No | No | No | Sí | Sí | Sí | **Sí (transaccional completo)** |
| **Real-time progress** | No | No | No | No | No | No | **Sí** |
| **Dry-run mode** | No | No | No | No | No | No | **Sí** |
| **Custom transformation** | No | No | No | No | No | No | **Sí** |
| **Asisted resolution** | No | No | No | No | No | No | **Sí** |
| **Bidirectional Integration** | No | No | No | No | Sí | Sí | **Sí (UMA-03 + UMA-04 + UMA-05)** |
| **Fallback graceful** | No | No | Sí | Sí | Sí | Sí | **Sí (3 fallbacks)** |
| **Legacy data protection** | No | No | No | No | No | No | **Sí (cifrado + audit)** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Importacion (proceso de importación masiva)
- ✅ **9 Entidades nuevas**: Importacion, ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado
- ✅ **12 Value Objects**: ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion
- ✅ **8 Enumeraciones**: FormatoArchivoEnum, EstadoImportacion, EstadoBatch, EstadoRegistro, TipoError, ModoImportacion, PrioridadError, EstadoJob
- ✅ **12 Domain Events**: ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, DuplicadoDetectado, IdentificadorAsignado, ProgresoActualizado, LoteProcesado, ErrorDetectado
- ✅ **3 Repository Interfaces**: ImportacionRepository, MapeoCamposRepository, TransformacionCustomRepository
- ✅ **22 Relaciones** con cardinalidades
- ✅ **20 Invariantes de dominio** específicas del UC
- ✅ **25 Reglas de negocio** aplicadas
- ✅ **8 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + audit trail + jobs)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, GDPR Art. 25, cifrado legacy)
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
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-07) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | **Flujos**: actividades que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | **Integración bidireccional**: validación de padres, detección duplicados, asignación IDs |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `03_Business_Rules_Catalog.md` (EPIC) | **Reglas**: BR-UMA-154 a BR-UMA-225 |
| `04_Identifier_Standards.md` (EPIC) | **Estándares**: ISO 11784/11785, UELN, SENASA |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 25) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC07 |
|--------|-------------------|
| **Aggregate Root** | Importacion (controla todo el proceso de importación) |
| **Entity** | ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado |
| **Value Object** | ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion |
| **Domain Event** | ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, DuplicadoDetectado, IdentificadorAsignado, ProgresoActualizado, LoteProcesado, ErrorDetectado |
| **Repository** | ImportacionRepository, MapeoCamposRepository, TransformacionCustomRepository (interfaces) |
| **Factory** | ImportacionFactory, MapeoCamposFactory, TransformacionCustomFactory |
| **Service (Domain)** | AsyncProcessingService, RollbackService, CheckpointService |
| **Service (Application)** | ImportacionCoordinator, FileParser, DataTransformer, DuplicateDetector, IDAssigner, ProgressTracker, ReportGenerator |
| **Specification** | ArchivoValido, MapeoCompleto, DatosTransformados, DuplicadosResueltos |
| **Strategy** | Parsers específicos por formato (CSV, Excel, JSON, XML, Legacy) |
| **Circuit Breaker** | UMA05Integration, UMA04Integration, SENASANotifier, StudBooksNotifier |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | ImportacionLog, ImportacionError con triggers de prevención |
| **Fallback** | FallbackManager para asignación local, detección local, notificación diferida |
| **Bidirectional Integration** | UMA03Integration, UMA04Integration, UMA05Integration |
| **Batch Processing** | BatchProcessor para procesamiento por lotes |
| **Checkpoint** | CheckpointManager para recovery |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **ISO 11784/11785** | Formato y validación de microchips |
| **UELN Standard (WAHO)** | Formato y validación de UELN |
| **SENASA Res. 211/2019** | Notificación oficial de importaciones |
| **Ley 14.346** | Trazabilidad histórica, registro obligatorio |
| **GDPR Art. 25** | Privacy by design para datos legacy |
| **W3C DID Core** | Identidad descentralizada en identificadores |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 18 Principios

| # | Principio | Descripción | Implementación en UC07 |
|---|-----------|-------------|----------------------|
| **DM-UC07-1** | **Aggregate-Centric** | Importacion es el aggregate root | Todas las operaciones de importación pasan por Importacion |
| **DM-UC07-2** | **Immutability by Default** | VOs son inmutables | ArchivoImportacion, FormatoArchivo, ProgresoImportacion son inmutables |
| **DM-UC07-3** | **Value Object Richness** | Conceptos del dominio son VOs | EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion |
| **DM-UC07-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 20 invariantes documentadas |
| **DM-UC07-5** | **Domain Events** | Cambios emiten eventos | 12 eventos específicos de UC07 |
| **DM-UC07-6** | **Privacy by Design** | Privacidad integrada en el modelo | GDPR Art. 25 para datos legacy |
| **DM-UC07-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en audit trail y reportes |
| **DM-UC07-8** | **Migration-Aware** | Procesos de migración modelados explícitamente | Importacion, ImportacionBatch, ImportacionRegistro |
| **DM-UC07-9** | **Bulk-Operation-Aware** | Operaciones masivas modeladas | Batch processing, checkpoints |
| **DM-UC07-10** | **Async-Processing-Aware** | Procesamiento asíncrono modelado | JobImportacion, ProgresoImportacion |
| **DM-UC07-11** | **Rollback-Aware** | Estrategias de recovery modeladas | CheckpointImportacion, ImportacionRollback event |
| **DM-UC07-12** | **Regulatory Compliance** | Cumple regulaciones de identificación | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM-UC07-13** | **Ethics Compliance** | Cumple estándares éticos | GDPR Art. 25 para datos legacy |
| **DM-UC07-14** | **Interoperability** | Compatible con estándares externos | Multi-formato, W3C DID |
| **DM-UC07-15** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM-UC07-16** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (asignación local, detección local, notificación diferida) |
| **DM-UC07-17** | **Bidirectional Integration** | Integración con otros UCs | Eventos con UMA-03, UMA-04, UMA-05 |
| **DM-UC07-18** | **Legacy Data Protection** | Protección especial de datos legacy | Cifrado AES-256-GCM, audit trail específico |

### 3.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04 vs. UMA-05 vs. UMA-06 vs. UMA-07

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Operación** | Crear | Crear | Actualizar + Migrar | CRUD completo | Detect + Resolve | Create + Validate + Certify | **Bulk Import + Transform + Validate + Async Process** |
| **Entidades** | 4 | 6 | 7 | 5 | 7 | 5 | **9** (+ Importacion, ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado) |
| **Value Objects** | 8 | 10 | 10 | 10 | 12 | 10 | **12** (+ ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion) |
| **Enumeraciones** | 5 | 6 | 6 | 9 | 12 | 11 | **8** (+ FormatoArchivoEnum, EstadoImportacion, EstadoBatch, EstadoRegistro, TipoError, ModoImportacion, PrioridadError, EstadoJob) |
| **Domain Events** | 1 | 4 | 4 | 5 | 7 | 6 | **12** (ImportacionIniciada, ImportacionCompletada, ImportacionFallida, ImportacionPausada, ImportacionReanudada, ImportacionCancelada, ImportacionRollback, DuplicadoDetectado, IdentificadorAsignado, ProgresoActualizado, LoteProcesado, ErrorDetectado) |
| **Repositories** | 1 | 1 | 1 | 2 | 2 | 2 | **3** (ImportacionRepository, MapeoCamposRepository, TransformacionCustomRepository) |
| **Factories** | 1 | 2 | 2 | 3 | 3 | 2 | **3** (ImportacionFactory, MapeoCamposFactory, TransformacionCustomFactory) |
| **Specifications** | 3 | 5 | 5 | 4 | 5 | 4 | **4** (ArchivoValido, MapeoCompleto, DatosTransformados, DuplicadosResueltos) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC07 en el Modelo del EPIC

```plantuml
@startuml UC07_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC07 en el EPIC 01 (疾風)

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

package "🎯 UC07: Subconjunto Usado" {
    rectangle "Importacion (Aggregate Root)" as Importacion
    rectangle "ImportacionBatch" as Batch
    rectangle "ImportacionRegistro" as Registro
    rectangle "ImportacionError" as Error
    rectangle "ImportacionLog" as Log
    rectangle "ImportacionReporte" as Reporte
    rectangle "MapeoCampos" as Mapeo
    rectangle "TransformacionCustom" as Transform
    rectangle "EquinoImportado" as EquinoImp
}

package "🔗 Integración Bidireccional" {
    rectangle "UMA-01\n(Creación ID)" as UMA01
    rectangle "UMA-02\n(Creación NN)" as UMA02
    rectangle "UMA-03\n(Regularización)" as UMA03
    rectangle "UMA-04\n(Gestión IDs)" as UMA04
    rectangle "UMA-05\n(Detección Duplicados)" as UMA05
    rectangle "UMA-06\n(Registro Nacimiento)" as UMA06
}

Equino --> Importacion : "Provee datos de padres"
Importacion --> Batch : "Procesa en lotes"
Importacion --> Registro : "Registra cada equino"
Importacion --> Error : "Loguea errores"
Importacion --> Log : "Audit trail"
Importacion --> Reporte : "Genera estadísticas"
Importacion --> Mapeo : "Usa configuración"
Importacion --> Transform : "Aplica transformación"
Importacion --> EquinoImp : "Crea equinos importados"

UMA01 --> Importacion : "Provee modelo de equino identificado"
UMA02 --> Importacion : "Provee modelo de equino NN"
UMA03 --> Importacion : "Regulariza equinos importados"
UMA04 --> Importacion : "Asigna IDs a equinos importados"
UMA05 --> Importacion : "Detecta duplicados"
UMA06 --> Importacion : "Provee modelo de nacimiento"

Importacion --> UMA03 : "Dispara regularización"
Importacion --> UMA04 : "Dispara asignación de IDs"
Importacion --> UMA05 : "Dispara detección de duplicados"

note right of Importacion
  **Aggregate Root:**
  - Controla todo el proceso
  - Valida archivo y mapeo
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-03/04/05
  - Maneja rollback
  - Procesa asíncronamente
end note

note right of Batch
  **Procesamiento por Lotes:**
  - Divide importación en lotes
  - Procesa lotes en paralelo
  - Checkpointing para recovery
end note

note right of Registro
  **Registro Individual:**
  - Un equino importado
  - Estado de procesamiento
  - Datos transformados
end note

note right of EquinoImp
  **Equino Importado:**
  - Creado desde datos legacy
  - Vinculado con Importacion
  - Listo para regularización
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC07) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 9 | 12+ (+ FileParser, DataValidator, ReportExporter) |
| **Value Objects** | 12 | 16+ (+ ScriptCustom, SandboxConfig, RecoveryPoint) |
| **Enumeraciones** | 8 | 11+ (+ TipoParser, EstadoSandbox, ModoRecuperacion) |
| **Relaciones** | 22 | 30+ |
| **Invariantes** | 20 | 28+ |
| **Domain Events** | 12 | 18+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC07_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial — UC UMA-07: Importación Masiva de Equinos Legacy (疾風)

package "📦 Aggregate: Importacion" {
    class Importacion <<Aggregate Root>> {
        - id: UUID
        - archivo: ArchivoImportacion
        - mapeo: MapeoCampos
        - transformacion: TransformacionCustom?
        - configuracion: ConfiguracionImportacion
        - estado: EstadoImportacion
        - progreso: ProgresoImportacion
        - estadisticas: EstadisticasImportacion
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - batches: ImportacionBatch[]
        - registros: ImportacionRegistro[]
        - errores: ImportacionError[]
        - logs: ImportacionLog[]
        - reportes: ImportacionReporte[]
        - equinosImportados: EquinoImportado[]
        - domainEvents: DomainEvent[]
        + static load(id: UUID, repo: ImportacionRepository): Result<Importacion, Error>
        + iniciarImportacion(): Result<void, Error>
        + procesarLote(batch: ImportacionBatch): Result<void, Error>
        + pausarImportacion(): Result<void, Error>
        + reanudarImportacion(): Result<void, Error>
        + cancelarImportacion(): Result<void, Error>
        + ejecutarRollback(): Result<void, Error>
        + generarReporte(): Result<ImportacionReporte, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
}

package "📦 Entity: ImportacionBatch" {
    class ImportacionBatch <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - numeroLote: integer
        - tamañoLote: integer
        - estado: EstadoBatch
        - fechaInicio: DateTime?
        - fechaFin: DateTime?
        - checkpoint: CheckpointImportacion?
        - tenantId: UUID
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(importacionId: UUID, numeroLote: integer, tamaño: integer): Result<ImportacionBatch, Error>
        + iniciarProcesamiento(): Result<void, Error>
        + completarProcesamiento(): Result<void, Error>
        + fallarProcesamiento(error: string): Result<void, Error>
        + guardarCheckpoint(checkpoint: CheckpointImportacion): Result<void, Error>
    }
}

package "📦 Entity: ImportacionRegistro" {
    class ImportacionRegistro <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - batchId: UUID
        - numeroRegistro: integer
        - datosLegacy: RegistroLegacy
        - datosTransformados: RegistroTransformado?
        - resultadoValidacion: ResultadoValidacion?
        - estado: EstadoRegistro
        - duplicadoDetectado: DuplicadoDetectado?
        - resolucionDuplicado: ResolucionDuplicado?
        - equinoImportadoId: UUID?
        - tenantId: UUID
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(importacionId: UUID, batchId: UUID, numero: integer, datos: RegistroLegacy): Result<ImportacionRegistro, Error>
        + transformarDatos(datos: RegistroTransformado): Result<void, Error>
        + validarDatos(resultado: ResultadoValidacion): Result<void, Error>
        + marcarDuplicado(duplicado: DuplicadoDetectado): Result<void, Error>
        + resolverDuplicado(resolucion: ResolucionDuplicado): Result<void, Error>
        + completarImportacion(equinoId: UUID): Result<void, Error>
        + marcarError(error: string): Result<void, Error>
    }
}

package "📦 Entity: ImportacionError" {
    class ImportacionError <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - registroId: UUID?
        - batchId: UUID?
        - tipoError: TipoError
        - prioridad: PrioridadError
        - mensaje: string
        - detalles: JSONB
        - resuelto: boolean
        - fechaResolucion: DateTime?
        - tenantId: UUID
        - createdAt: DateTime
        + static crear(importacionId: UUID, tipo: TipoError, prioridad: PrioridadError, mensaje: string): Result<ImportacionError, Error>
        + resolver(): Result<void, Error>
        + esCritico(): boolean
    }
}

package "📦 Entity: ImportacionLog" {
    class ImportacionLog <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - actorDID: DID
        - accion: string
        - recurso: string
        - fecha: DateTime
        - firmaPQC: FirmaHibrida
        - ltvArchiveRef: string
        - tenantId: UUID
        + static crear(importacionId: UUID, actorDID: DID, accion: string, recurso: string): Result<ImportacionLog, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
    }
}

package "📦 Entity: ImportacionReporte" {
    class ImportacionReporte <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - tipo: string
        - fechaGeneracion: DateTime
        - contenido: JSONB
        - firmaPQC: FirmaHibrida?
        - ltvArchiveRef: string?
        - tenantId: UUID
        + static crear(importacionId: UUID, tipo: string, contenido: JSONB): Result<ImportacionReporte, Error>
        + sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>
        + exportar(formato: string): Result<ExportedReport, Error>
    }
}

package "📦 Entity: MapeoCampos" {
    class MapeoCampos <<Entity>> {
        - id: UUID
        - nombre: string
        - descripcion: string
        - formatoOrigen: FormatoArchivoEnum
        - mapeos: JSONB
        - validaciones: JSONB
        - activo: boolean
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(nombre: string, formato: FormatoArchivoEnum, mapeos: JSONB): Result<MapeoCampos, Error>
        + validar(): Result<void, Error>
        + activar(): Result<void, Error>
        + desactivar(): Result<void, Error>
        + esValido(): boolean
    }
}

package "📦 Entity: TransformacionCustom" {
    class TransformacionCustom <<Entity>> {
        - id: UUID
        - nombre: string
        - descripcion: string
        - script: string
        - lenguaje: string
        - sandboxConfig: JSONB
        - validado: boolean
        - fechaValidacion: DateTime?
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        + static crear(nombre: string, script: string, lenguaje: string): Result<TransformacionCustom, Error>
        + validarEnSandbox(): Result<void, Error>
        + ejecutar(datos: JSONB): Result<JSONB, Error>
        + esValido(): boolean
    }
}

package "📦 Entity: EquinoImportado" {
    class EquinoImportado <<Entity>> {
        - id: UUID
        - importacionId: UUID
        - registroId: UUID
        - equinoId: UUID
        - datosLegacy: JSONB
        - datosTransformados: JSONB
        - identificadoresAsignados: JSONB
        - regularizacionPendiente: boolean
        - tenantId: UUID
        - createdAt: DateTime
        + static crear(importacionId: UUID, registroId: UUID, equinoId: UUID): Result<EquinoImportado, Error>
        + asignarIdentificadores(ids: JSONB): Result<void, Error>
        + marcarParaRegularizacion(): Result<void, Error>
        + completarRegularizacion(): Result<void, Error>
    }
}

package "🆔 Value Objects" {
    class ArchivoImportacion <<Value Object>> {
        - nombre: string
        - formato: FormatoArchivoEnum
        - tamaño: integer
        - checksum: string
        - fechaSubida: DateTime
        - cifrado: boolean
        + static crear(nombre: string, formato: FormatoArchivoEnum, tamaño: integer, checksum: string): Result<ArchivoImportacion, Error>
        + validar(): boolean
        + esCifrado(): boolean
    }
    
    class FormatoArchivo <<Value Object>> {
        - tipo: FormatoArchivoEnum
        - version: string
        - codificacion: string
        + static crear(tipo: FormatoArchivoEnum): Result<FormatoArchivo, Error>
        + validar(): boolean
    }
    
    class ProgresoImportacion <<Value Object>> {
        - totalRegistros: integer
        - registrosProcesados: integer
        - registrosExitosos: integer
        - registrosFallidos: integer
        - registrosDuplicados: integer
        - porcentaje: decimal
        - fechaInicio: DateTime
        - fechaUltimaActualizacion: DateTime
        + static crear(total: integer): Result<ProgresoImportacion, Error>
        + actualizar(procesados: integer, exitosos: integer, fallidos: integer, duplicados: integer): Result<ProgresoImportacion, Error>
        + completar(): boolean
    }
    
    class EstadisticasImportacion <<Value Object>> {
        - totalRegistros: integer
        - registrosExitosos: integer
        - registrosFallidos: integer
        - registrosDuplicados: integer
        - registrosOmitidos: integer
        - tiempoTotal: integer
        - tiempoPromedioPorRegistro: decimal
        - erroresPorTipo: JSONB
        + static crear(): Result<EstadisticasImportacion, Error>
        + actualizar(stats: JSONB): Result<EstadisticasImportacion, Error>
        + generarReporte(): JSONB
    }
    
    class ConfiguracionImportacion <<Value Object>> {
        - modo: ModoImportacion
        - tamañoLote: integer
        - detectarDuplicados: boolean
        - asignarIDs: boolean
        - notificarSENASA: boolean
        - notificarStudBooks: boolean
        - rollbackEnErrorCritico: boolean
        - maxReintentos: integer
        + static crear(modo: ModoImportacion): Result<ConfiguracionImportacion, Error>
        + validar(): boolean
    }
    
    class ResultadoValidacion <<Value Object>> {
        - valido: boolean
        - errores: JSONB
        - advertencias: JSONB
        - fechaValidacion: DateTime
        + static crear(valido: boolean, errores: JSONB, advertencias: JSONB): Result<ResultadoValidacion, Error>
        + esValido(): boolean
        + tieneErroresCriticos(): boolean
    }
    
    class RegistroLegacy <<Value Object>> {
        - datosOriginales: JSONB
        - formato: FormatoArchivoEnum
        - numeroLinea: integer
        - cifrado: boolean
        + static crear(datos: JSONB, formato: FormatoArchivoEnum, linea: integer): Result<RegistroLegacy, Error>
        + validar(): boolean
    }
    
    class RegistroTransformado <<Value Object>> {
        - datosTransformados: JSONB
        - mapeoAplicado: UUID
        - transformacionCustom: UUID?
        - fechaTransformacion: DateTime
        + static crear(datos: JSONB, mapeoId: UUID, transformId: UUID?): Result<RegistroTransformado, Error>
        + validar(): boolean
    }
    
    class DuplicadoDetectado <<Value Object>> {
        - equinoExistenteId: UUID
        - scoreSimilitud: decimal
        - camposCoincidentes: JSONB
        - fechaDeteccion: DateTime
        + static crear(equinoId: UUID, score: decimal, campos: JSONB): Result<DuplicadoDetectado, Error>
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
    }
    
    class ResolucionDuplicado <<Value Object>> {
        - tipoResolucion: string
        - equinoMantenerId: UUID
        - equinoDescartarId: UUID?
        - justificacion: string
        - fechaResolucion: DateTime
        + static crear(tipo: string, mantenerId: UUID, descartarId: UUID?, justificacion: string): Result<ResolucionDuplicado, Error>
        + validar(): boolean
    }
    
    class JobImportacion <<Value Object>> {
        - jobId: UUID
        - tipo: string
        - estado: EstadoJob
        - fechaCreacion: DateTime
        - fechaEjecucion: DateTime?
        - fechaFinalizacion: DateTime?
        - reintentos: integer
        - maxReintentos: integer
        + static crear(tipo: string): Result<JobImportacion, Error>
        + iniciar(): Result<void, Error>
        + completar(): Result<void, Error>
        + fallar(): Result<void, Error>
        + reintentar(): Result<void, Error>
    }
    
    class CheckpointImportacion <<Value Object>> {
        - batchId: UUID
        - ultimoRegistroProcesado: integer
        - estado: JSONB
        - fechaCreacion: DateTime
        + static crear(batchId: UUID, ultimoRegistro: integer, estado: JSONB): Result<CheckpointImportacion, Error>
        + restaurar(): Result<void, Error>
    }
}

package "🎭 Enumeraciones" {
    enum FormatoArchivoEnum {
        CSV
        Excel
        JSON
        XML
        Legacy
    }
    
    enum EstadoImportacion {
        Iniciada
        EnProgreso
        Pausada
        Completada
        Fallida
        Cancelada
        Rollback
    }
    
    enum EstadoBatch {
        Pendiente
        Procesando
        Completado
        Fallido
    }
    
    enum EstadoRegistro {
        Pendiente
        Validado
        Transformado
        Duplicado
        Importado
        Error
        Omitido
    }
    
    enum TipoError {
        Formato
        Validacion
        Transformacion
        Duplicado
        Persistencia
        Integridad
    }
    
    enum ModoImportacion {
        Completo
        Incremental
        DryRun
    }
    
    enum PrioridadError {
        Critico
        Alto
        Medio
        Bajo
    }
    
    enum EstadoJob {
        Pendiente
        Ejecutando
        Completado
        Fallido
        Cancelado
    }
}

package "🎪 Domain Events" {
    class ImportacionIniciada <<Event>> {
        + importacionId: UUID
        + archivo: ArchivoImportacion
        + modo: ModoImportacion
        + timestamp: DateTime
    }
    
    class ImportacionCompletada <<Event>> {
        + importacionId: UUID
        + estadisticas: EstadisticasImportacion
        + timestamp: DateTime
    }
    
    class ImportacionFallida <<Event>> {
        + importacionId: UUID
        + error: string
        + timestamp: DateTime
    }
    
    class ImportacionPausada <<Event>> {
        + importacionId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class ImportacionReanudada <<Event>> {
        + importacionId: UUID
        + timestamp: DateTime
    }
    
    class ImportacionCancelada <<Event>> {
        + importacionId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class ImportacionRollback <<Event>> {
        + importacionId: UUID
        + razon: string
        + timestamp: DateTime
    }
    
    class DuplicadoDetectadoEvent <<Event>> {
        + importacionId: UUID
        + registroId: UUID
        + duplicado: DuplicadoDetectado
        + timestamp: DateTime
    }
    
    class IdentificadorAsignado <<Event>> {
        + importacionId: UUID
        + equinoImportadoId: UUID
        + identificadores: JSONB
        + timestamp: DateTime
    }
    
    class ProgresoActualizado <<Event>> {
        + importacionId: UUID
        + progreso: ProgresoImportacion
        + timestamp: DateTime
    }
    
    class LoteProcesado <<Event>> {
        + importacionId: UUID
        + batchId: UUID
        + estadisticas: JSONB
        + timestamp: DateTime
    }
    
    class ErrorDetectado <<Event>> {
        + importacionId: UUID
        + errorId: UUID
        + tipoError: TipoError
        + prioridad: PrioridadError
        + timestamp: DateTime
    }
}

' Relaciones
Importacion "1" *-- "0..*" ImportacionBatch : "procesa en lotes"
Importacion "1" *-- "0..*" ImportacionRegistro : "registra"
Importacion "1" *-- "0..*" ImportacionError : "logkea errores"
Importacion "1" *-- "0..*" ImportacionLog : "audit trail"
Importacion "1" *-- "0..*" ImportacionReporte : "genera reportes"
Importacion "1" *-- "0..*" EquinoImportado : "importa equinos"
Importacion "1" -- "1" ArchivoImportacion : "archivo"
Importacion "1" -- "1" MapeoCampos : "mapeo"
Importacion "0..1" -- "0..1" TransformacionCustom : "transformación"
Importacion "1" -- "1" ConfiguracionImportacion : "configuración"
Importacion "1" -- "1" ProgresoImportacion : "progreso"
Importacion "1" -- "1" EstadisticasImportacion : "estadísticas"

ImportacionBatch "1" -- "0..1" CheckpointImportacion : "checkpoint"

ImportacionRegistro "1" -- "1" RegistroLegacy : "datos legacy"
ImportacionRegistro "0..1" -- "0..1" RegistroTransformado : "datos transformados"
ImportacionRegistro "0..1" -- "0..1" ResultadoValidacion : "validación"
ImportacionRegistro "0..1" -- "0..1" DuplicadoDetectado : "duplicado"
ImportacionRegistro "0..1" -- "0..1" ResolucionDuplicado : "resolución"

ImportacionError "1" -- "1" TipoError : "tipo"
ImportacionError "1" -- "1" PrioridadError : "prioridad"

ImportacionLog "1" -- "1" FirmaHibrida : "firmado con"

ImportacionReporte "0..1" -- "0..1" FirmaHibrida : "firmado con"

MapeoCampos "1" -- "1" FormatoArchivoEnum : "formato origen"

TransformacionCustom "1" -- "1" JSONB : "sandbox config"

EquinoImportado "1" -- "1" Equino : "equino creado"

Importacion ..> ImportacionIniciada : "emite"
Importacion ..> ImportacionCompletada : "emite"
Importacion ..> ImportacionFallida : "emite"
Importacion ..> ImportacionPausada : "emite"
Importacion ..> ImportacionReanudada : "emite"
Importacion ..> ImportacionCancelada : "emite"
Importacion ..> ImportacionRollback : "emite"
Importacion ..> DuplicadoDetectadoEvent : "emite"
Importacion ..> IdentificadorAsignado : "emite"
Importacion ..> ProgresoActualizado : "emite"
Importacion ..> LoteProcesado : "emite"
Importacion ..> ErrorDetectado : "emite"

note right of Importacion
  **Aggregate Root:**
  - Controla proceso de importación
  - Valida archivo y mapeo
  - Emite eventos
  - Firma con PQC + LTV
  - Integra con UMA-03/04/05
  - Maneja rollback
  - Procesa asíncronamente
end note

note right of ImportacionBatch
  **Procesamiento por Lotes:**
  - Divide importación en lotes
  - Procesa lotes en paralelo
  - Checkpointing para recovery
end note

note right of ImportacionRegistro
  **Registro Individual:**
  - Un equino importado
  - Estado de procesamiento
  - Datos transformados
  - Detección de duplicados
end note

note right of TransformacionCustom
  **Transformación Custom:**
  - Script configurable
  - Ejecutado en sandbox
  - Validado antes de ejecución
end note

note right of EquinoImportado
  **Equino Importado:**
  - Creado desde datos legacy
  - Vinculado con Importacion
  - Listo para regularización
end note

@enduml
```

---

## 6. Aggregate Root: Importacion (Proceso de Importación Masiva)

### 6.1. Descripción

**Importacion** es el **Aggregate Root** del caso de uso UMA-07. Representa un proceso completo de importación masiva de equinos desde sistemas legacy. El aggregate controla todas las transacciones relacionadas con la importación, incluyendo validación, transformación, detección de duplicados, asignación de IDs, procesamiento asíncrono, rollback y notificaciones.

**Responsabilidades:**

1. Gestionar el ciclo de vida completo de la importación (iniciar, procesar, pausar, reanudar, cancelar, rollback)
2. Validar archivo y mapeo de campos
3. Coordinar procesamiento por lotes
4. Detectar y resolver duplicados (integración con UMA-05)
5. Asignar identificadores (integración con UMA-04)
6. Transformar datos legacy al esquema HAYATE
7. Persistir equinos importados
8. Registrar genealogía (integración con UMA-11)
9. Marcar para regularización posterior (integración con UMA-03)
10. Emitir eventos de dominio para trazabilidad
11. Mantener audit trail inmutable con firmas PQC + LTV
12. Generar reportes estadísticos
13. Controlar progreso en tiempo real
14. Manejar fallbacks graceful
15. Proteger datos legacy con cifrado

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `archivo` | ArchivoImportacion | ✅ | Archivo legacy subido | VO válido |
| `mapeo` | MapeoCampos | ✅ | Configuración de mapeo de campos | Entity válido |
| `transformacion` | TransformacionCustom? | ❌ | Script custom de transformación | Entity válido |
| `configuracion` | ConfiguracionImportacion | ✅ | Configuración de importación | VO válido |
| `estado` | EstadoImportacion | ✅ | Estado actual de la importación | Enum válido |
| `progreso` | ProgresoImportacion | ✅ | Progreso actual | VO válido |
| `estadisticas` | EstadisticasImportacion | ✅ | Estadísticas de la importación | VO válido |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime? | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado |
| `batches` | ImportacionBatch[] | ✅ | Lotes de procesamiento | Audit trail |
| `registros` | ImportacionRegistro[] | ✅ | Registros procesados | Audit trail |
| `errores` | ImportacionError[] | ✅ | Errores detectados | Audit trail |
| `logs` | ImportacionLog[] | ✅ | Logs de audit trail | Audit trail |
| `reportes` | ImportacionReporte[] | ✅ | Reportes generados | Audit trail |
| `equinosImportados` | EquinoImportado[] | ✅ | Equinos importados | Audit trail |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar importación | UUID, ImportacionRepository | Result<Importacion, Error> | ImportacionNoEncontradaError |
| `iniciarImportacion()` | Iniciar proceso de importación | — | Result<void, Error> | ArchivoInvalidoError, MapeoInvalidoError |
| `procesarLote(batch)` | Procesar un lote de registros | ImportacionBatch | Result<void, Error> | LoteInvalidoError, BatchProcesamientoError |
| `pausarImportacion()` | Pausar proceso de importación | — | Result<void, Error> | EstadoInvalidoError |
| `reanudarImportacion()` | Reanudar proceso de importación | — | Result<void, Error> | EstadoInvalidoError |
| `cancelarImportacion()` | Cancelar proceso de importación | — | Result<void, Error> | EstadoInvalidoError |
| `ejecutarRollback()` | Ejecutar rollback completo | — | Result<void, Error> | RollbackError |
| `generarReporte()` | Generar reporte estadístico | — | Result<ImportacionReporte, Error> | ReporteGeneracionError |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC07-001** | Archivo válido | El archivo debe estar en formato soportado y no corrupto | `archivo.validar()` |
| **INV-UC07-002** | Mapeo completo | El mapeo debe tener todos los campos obligatorios mapeados | `mapeo.esValido()` |
| **INV-UC07-003** | Tamaño de lote válido | El tamaño de lote debe ser > 0 y <= 10000 | `configuracion.tamañoLote > 0 AND <= 10000` |
| **INV-UC07-004** | Progreso consistente | El progreso debe ser consistente con los registros procesados | `progreso.registrosProcesados <= progreso.totalRegistros` |
| **INV-UC07-005** | Estadísticas consistentes | Las estadísticas deben ser consistentes con los registros | `estadisticas.totalRegistros == progreso.totalRegistros` |
| **INV-UC07-006** | Audit trail completo | Todas las operaciones deben estar registradas | `logs.length >= operacionesRealizadas` |
| **INV-UC07-007** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `logs.all(l => l.firmaPQC.valida())` |
| **INV-UC07-008** | Datos legacy cifrados | Los datos legacy deben estar cifrados | `archivo.esCifrado()` |
| **INV-UC07-009** | Job único por importación | Solo un job activo por importación | `jobs.filter(j => j.estado == Ejecutando).length <= 1` |
| **INV-UC07-010** | Checkpoint válido | Los checkpoints deben ser válidos | `batches.all(b => b.checkpoint == null OR b.checkpoint.validar())` |
| **INV-UC07-011** | Rollback atómico | El rollback debe ser atómico | Transacción ACID |
| **INV-UC07-012** | Tenant isolation | La importación debe estar aislada por tenant | `importaciones.all(i => i.tenantId == importacion.tenantId)` |
| **INV-UC07-013** | Detección duplicados ejecutada | Toda importación debe pasar por detección de duplicados | `configuracion.detectarDuplicados == true → registros.all(r => r.duplicadoDetectado != null)` |
| **INV-UC07-014** | IDs asignados | Toda importación debe tener IDs asignados | `configuracion.asignarIDs == true → equinosImportados.all(e => e.identificadoresAsignados != null)` |
| **INV-UC07-015** | Notificaciones enviadas | Toda importación debe notificar a organismos | `configuracion.notificarSENASA == true → notificacionesSENASA.all(n => n.estado == Confirmada)` |
| **INV-UC07-016** | Reporte generado | Toda importación completada debe tener reporte | `estado == Completada → reportes.length >= 1` |
| **INV-UC07-017** | Logs completos | Todos los logs deben estar completos | `logs.all(l => l.actorDID != null AND l.accion != null)` |
| **INV-UC07-018** | Script custom validado | Si hay transformación custom, debe estar validada | `transformacion != null → transformacion.esValido()` |
| **INV-UC07-019** | Resolución duplicados completa | Todos los duplicados deben estar resueltos | `registros.filter(r => r.duplicadoDetectado != null).all(r => r.resolucionDuplicado != null)` |
| **INV-UC07-020** | Fallbacks registrados | Todos los fallbacks deben estar registrados | `fallbacks.all(f => f.tipo != null AND f.fechaActivacion != null)` |

---

## 7. Entidades del UC

### 7.1. ImportacionBatch

**Descripción:** Representa un lote de procesamiento dentro de una importación masiva. Permite dividir la importación en unidades manejables para procesamiento paralelo y checkpointing.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `importacionId` | UUID | ✅ | FK a Importacion | UUID válido |
| `numeroLote` | integer | ✅ | Número de lote | > 0 |
| `tamañoLote` | integer | ✅ | Tamaño del lote | > 0, <= 10000 |
| `estado` | EstadoBatch | ✅ | Estado del lote | Enum válido |
| `fechaInicio` | DateTime? | ❌ | Fecha de inicio del procesamiento | No futura |
| `fechaFin` | DateTime? | ❌ | Fecha de fin del procesamiento | >= fechaInicio |
| `checkpoint` | CheckpointImportacion? | ❌ | Checkpoint para recovery | VO válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(importacionId, numeroLote, tamaño)` | Factory method | UUID, integer, integer | Result<ImportacionBatch, Error> |
| `iniciarProcesamiento()` | Iniciar procesamiento del lote | — | Result<void, Error> |
| `completarProcesamiento()` | Completar procesamiento del lote | — | Result<void, Error> |
| `fallarProcesamiento(error)` | Marcar lote como fallido | string | Result<void, Error> |
| `guardarCheckpoint(checkpoint)` | Guardar checkpoint para recovery | CheckpointImportacion | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-BATCH-001** | Tamaño válido | tamañoLote > 0 AND <= 10000 |
| **INV-BATCH-002** | Fechas consistentes | fechaFin >= fechaInicio |
| **INV-BATCH-003** | Checkpoint si procesando | estado == Procesando → checkpoint != null |
| **INV-BATCH-004** | Fecha fin si completado | estado == Completado → fechaFin != null |

---

### 7.2. ImportacionRegistro

**Descripción:** Representa un registro individual procesado dentro de una importación. Contiene los datos legacy originales, los datos transformados, el resultado de validación, y la información de duplicados.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `importacionId` | UUID | ✅ | FK a Importacion | UUID válido |
| `batchId` | UUID | ✅ | FK a ImportacionBatch | UUID válido |
| `numeroRegistro` | integer | ✅ | Número de registro en el archivo | > 0 |
| `datosLegacy` | RegistroLegacy | ✅ | Datos originales en formato legacy | VO válido |
| `datosTransformados` | RegistroTransformado? | ❌ | Datos transformados al esquema HAYATE | VO válido |
| `resultadoValidacion` | ResultadoValidacion? | ❌ | Resultado de validación | VO válido |
| `estado` | EstadoRegistro | ✅ | Estado del registro | Enum válido |
| `duplicadoDetectado` | DuplicadoDetectado? | ❌ | Duplicado detectado | VO válido |
| `resolucionDuplicado` | ResolucionDuplicado? | ❌ | Resolución del duplicado | VO válido |
| `equinoImportadoId` | UUID? | ❌ | FK a EquinoImportado | UUID válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(importacionId, batchId, numero, datos)` | Factory method | UUIDs, integer, RegistroLegacy | Result<ImportacionRegistro, Error> |
| `transformarDatos(datos)` | Transformar datos legacy | RegistroTransformado | Result<void, Error> |
| `validarDatos(resultado)` | Validar datos transformados | ResultadoValidacion | Result<void, Error> |
| `marcarDuplicado(duplicado)` | Marcar como duplicado | DuplicadoDetectado | Result<void, Error> |
| `resolverDuplicado(resolucion)` | Resolver duplicado | ResolucionDuplicado | Result<void, Error> |
| `completarImportacion(equinoId)` | Completar importación | UUID | Result<void, Error> |
| `marcarError(error)` | Marcar como error | string | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-REG-001** | Datos legacy presentes | datosLegacy != null |
| **INV-REG-002** | Datos transformados si validado | estado in [Transformado, Duplicado, Importado] → datosTransformados != null |
| **INV-REG-003** | Resultado validación si validado | estado in [Validado, Transformado, Duplicado, Importado] → resultadoValidacion != null |
| **INV-REG-004** | Duplicado detectado si estado Duplicado | estado == Duplicado → duplicadoDetectado != null |
| **INV-REG-005** | Resolución si duplicado resuelto | duplicadoDetectado != null → resolucionDuplicado != null |
| **INV-REG-006** | Equino importado si completado | estado == Importado → equinoImportadoId != null |

---

### 7.3. ImportacionError

**Descripción:** Representa un error detectado durante la importación. Puede estar asociado a un registro específico, a un lote, o a la importación completa.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `importacionId` | UUID | ✅ | FK a Importacion | UUID válido |
| `registroId` | UUID? | ❌ | FK a ImportacionRegistro | UUID válido |
| `batchId` | UUID? | ❌ | FK a ImportacionBatch | UUID válido |
| `tipoError` | TipoError | ✅ | Tipo de error | Enum válido |
| `prioridad` | PrioridadError | ✅ | Prioridad del error | Enum válido |
| `mensaje` | string | ✅ | Mensaje de error | No vacío |
| `detalles` | JSONB | ✅ | Detalles del error | JSON válido |
| `resuelto` | boolean | ✅ | Si el error fue resuelto | true/false |
| `fechaResolucion` | DateTime? | ❌ | Fecha de resolución | >= createdAt |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(importacionId, tipo, prioridad, mensaje)` | Factory method | UUID, TipoError, PrioridadError, string | Result<ImportacionError, Error> |
| `resolver()` | Marcar error como resuelto | — | Result<void, Error> |
| `esCritico()` | Verificar si es crítico | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ERR-001** | Fecha resolución si resuelto | resuelto == true → fechaResolucion != null |
| **INV-ERR-002** | Mensaje no vacío | mensaje.length > 0 |
| **INV-ERR-003** | Detalles válidos | detalles es JSON válido |

---

### 7.4. ImportacionLog

**Descripción:** Representa una entrada de audit trail inmutable para la importación. Cada operación importante queda registrada con firma PQC + LTV.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `importacionId` | UUID | ✅ | FK a Importacion | UUID válido |
| `actorDID` | DID | ✅ | DID del actor | DID válido |
| `accion` | string | ✅ | Acción realizada | No vacío |
| `recurso` | string | ✅ | Recurso afectado | No vacío |
| `fecha` | DateTime | ✅ | Fecha de la acción | No futura |
| `firmaPQC` | FirmaHibrida | ✅ | Firma PQC + LTV | Firma válida |
| `ltvArchiveRef` | string | ✅ | Referencia al LTV Archive | No vacío |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(importacionId, actorDID, accion, recurso)` | Factory method | UUID, DID, string, string | Result<ImportacionLog, Error> |
| `sellar(firma, ltvRef)` | Sellar con PQC + LTV | FirmaHibrida, string | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-LOG-001** | Firma PQC válida | firmaPQC.valida() |
| **INV-LOG-002** | LTV Archive referenciado | ltvArchiveRef no vacío |
| **INV-LOG-003** | Append-only | No se permite UPDATE ni DELETE (trigger en BD) |

---

### 7.5. ImportacionReporte

**Descripción:** Representa un reporte estadístico generado al finalizar la importación. Puede ser sellado con PQC + LTV para validez legal.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `importacionId` | UUID | ✅ | FK a Importacion | UUID válido |
| `tipo` | string | ✅ | Tipo de reporte | No vacío |
| `fechaGeneracion` | DateTime | ✅ | Fecha de generación | No futura |
| `contenido` | JSONB | ✅ | Contenido del reporte | JSON válido |
| `firmaPQC` | FirmaHibrida? | ❌ | Firma PQC + LTV | Firma válida |
| `ltvArchiveRef` | string? | ❌ | Referencia al LTV Archive | No vacío |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(importacionId, tipo, contenido)` | Factory method | UUID, string, JSONB | Result<ImportacionReporte, Error> |
| `sellar(firma, ltvRef)` | Sellar con PQC + LTV | FirmaHibrida, string | Result<void, Error> |
| `exportar(formato)` | Exportar reporte | string | Result<ExportedReport, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-REP-001** | Firma PQC si sellado | firmaPQC != null → firmaPQC.valida() |
| **INV-REP-002** | LTV Archive si sellado | firmaPQC != null → ltvArchiveRef != null |
| **INV-REP-003** | Contenido válido | contenido es JSON válido |

---

### 7.6. MapeoCampos

**Descripción:** Representa una configuración de mapeo de campos desde el formato legacy al esquema HAYATE. Es reutilizable entre múltiples importaciones.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombre` | string | ✅ | Nombre del mapeo | 1-100 chars |
| `descripcion` | string | ✅ | Descripción del mapeo | 1-500 chars |
| `formatoOrigen` | FormatoArchivoEnum | ✅ | Formato de origen | Enum válido |
| `mapeos` | JSONB | ✅ | Configuración de mapeos | JSON válido |
| `validaciones` | JSONB | ✅ | Configuración de validaciones | JSON válido |
| `activo` | boolean | ✅ | Si el mapeo está activo | true/false |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `version` | integer | ✅ | Versión del mapeo | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombre, formato, mapeos)` | Factory method | string, FormatoArchivoEnum, JSONB | Result<MapeoCampos, Error> |
| `validar()` | Validar mapeo | — | Result<void, Error> |
| `activar()` | Activar mapeo | — | Result<void, Error> |
| `desactivar()` | Desactivar mapeo | — | Result<void, Error> |
| `esValido()` | Verificar validez | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-MAP-001** | Nombre no vacío | nombre.length > 0 |
| **INV-MAP-002** | Mapeos válidos | mapeos es JSON válido con estructura esperada |
| **INV-MAP-003** | Validaciones válidas | validaciones es JSON válido con estructura esperada |

---

### 7.7. TransformacionCustom

**Descripción:** Representa un script custom de transformación ejecutado en sandbox seguro. Permite lógica de transformación compleja que no puede expresarse con mapeo simple.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombre` | string | ✅ | Nombre del script | 1-100 chars |
| `descripcion` | string | ✅ | Descripción del script | 1-500 chars |
| `script` | string | ✅ | Código del script | No vacío |
| `lenguaje` | string | ✅ | Lenguaje del script (JavaScript, Python) | No vacío |
| `sandboxConfig` | JSONB | ✅ | Configuración de sandbox | JSON válido |
| `validado` | boolean | ✅ | Si el script fue validado | true/false |
| `fechaValidacion` | DateTime? | ❌ | Fecha de validación | No futura |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `version` | integer | ✅ | Versión del script | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombre, script, lenguaje)` | Factory method | string, string, string | Result<TransformacionCustom, Error> |
| `validarEnSandbox()` | Validar script en sandbox | — | Result<void, Error> |
| `ejecutar(datos)` | Ejecutar script | JSONB | Result<JSONB, Error> |
| `esValido()` | Verificar validez | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-TRANS-001** | Script no vacío | script.length > 0 |
| **INV-TRANS-002** | Lenguaje soportado | lenguaje in [JavaScript, Python] |
| **INV-TRANS-003** | Sandbox config válido | sandboxConfig es JSON válido |
| **INV-TRANS-004** | Fecha validación si validado | validado == true → fechaValidacion != null |

---

### 7.8. EquinoImportado

**Descripción:** Representa un equino creado desde datos legacy. Vincula el equino con la importación y el registro original, y marca si requiere regularización posterior.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `importacionId` | UUID | ✅ | FK a Importacion | UUID válido |
| `registroId` | UUID | ✅ | FK a ImportacionRegistro | UUID válido |
| `equinoId` | UUID | ✅ | FK a Equino (creado) | UUID válido |
| `datosLegacy` | JSONB | ✅ | Datos legacy originales | JSON válido |
| `datosTransformados` | JSONB | ✅ | Datos transformados | JSON válido |
| `identificadoresAsignados` | JSONB | ✅ | IDs asignados (UELN, DID, código caso) | JSON válido |
| `regularizacionPendiente` | boolean | ✅ | Si requiere regularización | true/false |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(importacionId, registroId, equinoId)` | Factory method | UUIDs | Result<EquinoImportado, Error> |
| `asignarIdentificadores(ids)` | Asignar IDs | JSONB | Result<void, Error> |
| `marcarParaRegularizacion()` | Marcar para regularización | — | Result<void, Error> |
| `completarRegularizacion()` | Completar regularización | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-EQIMP-001** | Datos legacy presentes | datosLegacy no vacío |
| **INV-EQIMP-002** | Datos transformados presentes | datosTransformados no vacío |
| **INV-EQIMP-003** | IDs asignados | identificadoresAsignados no vacío |

---

## 8. Value Objects del UC

### 8.1. ArchivoImportacion

**Descripción:** Representa un archivo legacy subido para importación, con información de formato, tamaño, checksum y cifrado.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombre` | string | Nombre del archivo | 1-255 chars |
| `formato` | FormatoArchivoEnum | Formato del archivo | Enum válido |
| `tamaño` | integer | Tamaño en bytes | > 0, <= 10GB |
| `checksum` | string | SHA-256 hash del archivo | 64 chars hex |
| `fechaSubida` | DateTime | Fecha de subida | No futura |
| `cifrado` | boolean | Si está cifrado | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombre, formato, tamaño, checksum)` | Factory method | Result<ArchivoImportacion, Error> |
| `validar()` | Validar archivo | boolean |
| `esCifrado()` | Verificar cifrado | boolean |

**Ejemplo:**

```typescript
const archivo = ArchivoImportacion.crear(
  'equinos_legacy.csv',
  FormatoArchivoEnum.CSV,
  524288000, // 500MB
  'abc123def456...'
);
console.log(archivo.nombre); // "equinos_legacy.csv"
console.log(archivo.validar()); // true
```

---

### 8.2. FormatoArchivo

**Descripción:** Representa el formato de un archivo legacy.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipo` | FormatoArchivoEnum | Tipo de formato | Enum válido |
| `version` | string | Versión del formato | No vacío |
| `codificacion` | string | Codificación del archivo | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo)` | Factory method | Result<FormatoArchivo, Error> |
| `validar()` | Validar formato | boolean |

---

### 8.3. ProgresoImportacion

**Descripción:** Representa el progreso actual de una importación.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `totalRegistros` | integer | Total de registros | > 0 |
| `registrosProcesados` | integer | Registros procesados | >= 0, <= totalRegistros |
| `registrosExitosos` | integer | Registros exitosos | >= 0 |
| `registrosFallidos` | integer | Registros fallidos | >= 0 |
| `registrosDuplicados` | integer | Registros duplicados | >= 0 |
| `porcentaje` | decimal | Porcentaje completado | 0.0-100.0 |
| `fechaInicio` | DateTime | Fecha de inicio | No futura |
| `fechaUltimaActualizacion` | DateTime | Fecha última actualización | >= fechaInicio |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(total)` | Factory method | Result<ProgresoImportacion, Error> |
| `actualizar(procesados, exitosos, fallidos, duplicados)` | Actualizar progreso | Result<ProgresoImportacion, Error> |
| `completar()` | Verificar si está completo | boolean |

---

### 8.4. EstadisticasImportacion

**Descripción:** Representa las estadísticas de una importación completada.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `totalRegistros` | integer | Total de registros | >= 0 |
| `registrosExitosos` | integer | Registros exitosos | >= 0 |
| `registrosFallidos` | integer | Registros fallidos | >= 0 |
| `registrosDuplicados` | integer | Registros duplicados | >= 0 |
| `registrosOmitidos` | integer | Registros omitidos | >= 0 |
| `tiempoTotal` | integer | Tiempo total en ms | >= 0 |
| `tiempoPromedioPorRegistro` | decimal | Tiempo promedio por registro | >= 0 |
| `erroresPorTipo` | JSONB | Errores agrupados por tipo | JSON válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear()` | Factory method | Result<EstadisticasImportacion, Error> |
| `actualizar(stats)` | Actualizar estadísticas | Result<EstadisticasImportacion, Error> |
| `generarReporte()` | Generar reporte | JSONB |

---

### 8.5. ConfiguracionImportacion

**Descripción:** Representa la configuración de una importación.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `modo` | ModoImportacion | Modo de importación | Enum válido |
| `tamañoLote` | integer | Tamaño de lote | > 0, <= 10000 |
| `detectarDuplicados` | boolean | Si detectar duplicados | true/false |
| `asignarIDs` | boolean | Si asignar IDs | true/false |
| `notificarSENASA` | boolean | Si notificar a SENASA | true/false |
| `notificarStudBooks` | boolean | Si notificar a stud books | true/false |
| `rollbackEnErrorCritico` | boolean | Si hacer rollback en error crítico | true/false |
| `maxReintentos` | integer | Máximo de reintentos | >= 0, <= 10 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(modo)` | Factory method | Result<ConfiguracionImportacion, Error> |
| `validar()` | Validar configuración | boolean |

---

### 8.6. ResultadoValidacion

**Descripción:** Representa el resultado de una validación de datos.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valido` | boolean | Si es válido | true/false |
| `errores` | JSONB | Lista de errores | JSON válido |
| `advertencias` | JSONB | Lista de advertencias | JSON válido |
| `fechaValidacion` | DateTime | Fecha de validación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valido, errores, advertencias)` | Factory method | Result<ResultadoValidacion, Error> |
| `esValido()` | Verificar validez | boolean |
| `tieneErroresCriticos()` | Verificar errores críticos | boolean |

---

### 8.7. RegistroLegacy

**Descripción:** Representa un registro en formato legacy.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `datosOriginales` | JSONB | Datos originales | JSON válido |
| `formato` | FormatoArchivoEnum | Formato del registro | Enum válido |
| `numeroLinea` | integer | Número de línea en archivo | > 0 |
| `cifrado` | boolean | Si está cifrado | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(datos, formato, linea)` | Factory method | Result<RegistroLegacy, Error> |
| `validar()` | Validar registro | boolean |

---

### 8.8. RegistroTransformado

**Descripción:** Representa un registro transformado al esquema HAYATE.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `datosTransformados` | JSONB | Datos transformados | JSON válido |
| `mapeoAplicado` | UUID | ID del mapeo aplicado | UUID válido |
| `transformacionCustom` | UUID? | ID de transformación custom | UUID válido |
| `fechaTransformacion` | DateTime | Fecha de transformación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(datos, mapeoId, transformId)` | Factory method | Result<RegistroTransformado, Error> |
| `validar()` | Validar registro | boolean |

---

### 8.9. DuplicadoDetectado

**Descripción:** Representa un duplicado detectado durante la importación.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `equinoExistenteId` | UUID | ID del equino existente | UUID válido |
| `scoreSimilitud` | decimal | Score de similitud | 0.0-1.0 |
| `camposCoincidentes` | JSONB | Campos que coinciden | JSON válido |
| `fechaDeteccion` | DateTime | Fecha de detección | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(equinoId, score, campos)` | Factory method | Result<DuplicadoDetectado, Error> |
| `esDuplicadoExacto()` | Verificar si es duplicado exacto | boolean |
| `esDuplicadoProbable()` | Verificar si es duplicado probable | boolean |

---

### 8.10. ResolucionDuplicado

**Descripción:** Representa la resolución de un duplicado detectado.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoResolucion` | string | Tipo de resolución | No vacío |
| `equinoMantenerId` | UUID | ID del equino a mantener | UUID válido |
| `equinoDescartarId` | UUID? | ID del equino a descartar | UUID válido |
| `justificacion` | string | Justificación de la resolución | >= 50 chars |
| `fechaResolucion` | DateTime | Fecha de resolución | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo, mantenerId, descartarId, justificacion)` | Factory method | Result<ResolucionDuplicado, Error> |
| `validar()` | Validar resolución | boolean |

---

### 8.11. JobImportacion

**Descripción:** Representa un job asíncrono de importación.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `jobId` | UUID | ID del job | UUID válido |
| `tipo` | string | Tipo de job | No vacío |
| `estado` | EstadoJob | Estado del job | Enum válido |
| `fechaCreacion` | DateTime | Fecha de creación | No futura |
| `fechaEjecucion` | DateTime? | Fecha de ejecución | >= fechaCreacion |
| `fechaFinalizacion` | DateTime? | Fecha de finalización | >= fechaEjecucion |
| `reintentos` | integer | Número de reintentos | >= 0 |
| `maxReintentos` | integer | Máximo de reintentos | >= 0 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo)` | Factory method | Result<JobImportacion, Error> |
| `iniciar()` | Iniciar job | Result<void, Error> |
| `completar()` | Completar job | Result<void, Error> |
| `fallar()` | Marcar job como fallido | Result<void, Error> |
| `reintentar()` | Reintentar job | Result<void, Error> |

---

### 8.12. CheckpointImportacion

**Descripción:** Representa un checkpoint para recovery de un lote de importación.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `batchId` | UUID | ID del lote | UUID válido |
| `ultimoRegistroProcesado` | integer | Último registro procesado | >= 0 |
| `estado` | JSONB | Estado del checkpoint | JSON válido |
| `fechaCreacion` | DateTime | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(batchId, ultimoRegistro, estado)` | Factory method | Result<CheckpointImportacion, Error> |
| `restaurar()` | Restaurar desde checkpoint | Result<void, Error> |

---

## 9. Enumeraciones

### 9.1. FormatoArchivoEnum

| Valor | Descripción |
|-------|-------------|
| `CSV` | Archivo CSV (Comma-Separated Values) |
| `Excel` | Archivo Excel (.xlsx, .xls) |
| `JSON` | Archivo JSON |
| `XML` | Archivo XML |
| `Legacy` | Archivo legacy propietario |

### 9.2. EstadoImportacion

| Valor | Descripción |
|-------|-------------|
| `Iniciada` | Importación iniciada |
| `EnProgreso` | Importación en progreso |
| `Pausada` | Importación pausada |
| `Completada` | Importación completada |
| `Fallida` | Importación fallida |
| `Cancelada` | Importación cancelada |
| `Rollback` | Importación en rollback |

### 9.3. EstadoBatch

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Lote pendiente de procesamiento |
| `Procesando` | Lote en procesamiento |
| `Completado` | Lote completado |
| `Fallido` | Lote fallido |

### 9.4. EstadoRegistro

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Registro pendiente de procesamiento |
| `Validado` | Registro validado |
| `Transformado` | Registro transformado |
| `Duplicado` | Registro detectado como duplicado |
| `Importado` | Registro importado exitosamente |
| `Error` | Registro con error |
| `Omitido` | Registro omitido |

### 9.5. TipoError

| Valor | Descripción |
|-------|-------------|
| `Formato` | Error de formato de archivo |
| `Validacion` | Error de validación de datos |
| `Transformacion` | Error de transformación de datos |
| `Duplicado` | Error de duplicado detectado |
| `Persistencia` | Error de persistencia en BD |
| `Integridad` | Error de integridad de datos |

### 9.6. ModoImportacion

| Valor | Descripción |
|-------|-------------|
| `Completo` | Importación completa |
| `Incremental` | Importación incremental (solo nuevos) |
| `DryRun` | Importación de prueba (sin persistir) |

### 9.7. PrioridadError

| Valor | Descripción |
|-------|-------------|
| `Critico` | Error crítico (requiere intervención inmediata) |
| `Alto` | Error alto (requiere intervención pronto) |
| `Medio` | Error medio (puede esperar) |
| `Bajo` | Error bajo (puede ignorarse) |

### 9.8. EstadoJob

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Job pendiente de ejecución |
| `Ejecutando` | Job en ejecución |
| `Completado` | Job completado |
| `Fallido` | Job fallido |
| `Cancelado` | Job cancelado |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC07_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC07 (疾風)

entity "Importacion" as Importacion {
  * id: UUID
  * archivo: ArchivoImportacion
  * mapeo: MapeoCampos
  --
  estado: EstadoImportacion
  version: integer
}

entity "ImportacionBatch" as Batch {
  * id: UUID
  * importacionId: UUID
  * numeroLote: integer
  --
  estado: EstadoBatch
}

entity "ImportacionRegistro" as Registro {
  * id: UUID
  * importacionId: UUID
  * batchId: UUID
  * numeroRegistro: integer
  --
  estado: EstadoRegistro
}

entity "ImportacionError" as Error {
  * id: UUID
  * importacionId: UUID
  * registroId: UUID?
  * batchId: UUID?
  --
  tipoError: TipoError
  prioridad: PrioridadError
}

entity "ImportacionLog" as Log {
  * id: UUID
  * importacionId: UUID
  * actorDID: DID
  --
  accion: string
}

entity "ImportacionReporte" as Reporte {
  * id: UUID
  * importacionId: UUID
  * tipo: string
}

entity "MapeoCampos" as Mapeo {
  * id: UUID
  * nombre: string
  * formatoOrigen: FormatoArchivoEnum
}

entity "TransformacionCustom" as Transform {
  * id: UUID
  * nombre: string
  * script: string
}

entity "EquinoImportado" as EquinoImp {
  * id: UUID
  * importacionId: UUID
  * registroId: UUID
  * equinoId: UUID
}

entity "Equino" as Equino {
  * id: UUID
  * didDefinitivo: DIDDefinitivo
}

Importacion ||--o{ Batch : "procesa en lotes 0..*"
Importacion ||--o{ Registro : "registra 0..*"
Importacion ||--o{ Error : "logkea errores 0..*"
Importacion ||--o{ Log : "audit trail 0..*"
Importacion ||--o{ Reporte : "genera reportes 0..*"
Importacion ||--o{ EquinoImp : "importa equinos 0..*"

Importacion }o--|| Mapeo : "usa mapeo 1"
Importacion }o--o| Transform : "usa transformación 0..1"

Batch ||--o{ Registro : "contiene registros 0..*"
Batch ||--o{ Error : "contiene errores 0..*"

Registro }o--|| EquinoImp : "crea equino 0..1"
Registro }o--o| Error : "tiene error 0..1"

EquinoImp }o--|| Equino : "referencia equino 1"

note right of Importacion
  **Aggregate Root**
  - Controla proceso completo
  - Valida archivo y mapeo
  - Emite eventos
  - Firma con PQC + LTV
end note

note right of Batch
  **Procesamiento por Lotes:**
  - Divide importación
  - Checkpointing
  - Procesamiento paralelo
end note

note right of Registro
  **Registro Individual:**
  - Un equino importado
  - Estado de procesamiento
  - Datos transformados
end note

note right of EquinoImp
  **Equino Importado:**
  - Creado desde datos legacy
  - Vinculado con Equino
  - Listo para regularización
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Importacion → ImportacionBatch** | Composición | 0..* | Una importación tiene múltiples lotes | Audit trail |
| **Importacion → ImportacionRegistro** | Composición | 0..* | Una importación tiene múltiples registros | Audit trail |
| **Importacion → ImportacionError** | Composición | 0..* | Una importación tiene múltiples errores | Audit trail |
| **Importacion → ImportacionLog** | Composición | 0..* | Una importación tiene múltiples logs | Audit trail |
| **Importacion → ImportacionReporte** | Composición | 0..* | Una importación tiene múltiples reportes | Audit trail |
| **Importacion → EquinoImportado** | Composición | 0..* | Una importación importa múltiples equinos | Audit trail |
| **Importacion → MapeoCampos** | Asociación | 1..1 | Una importación usa un mapeo | Siempre |
| **Importacion → TransformacionCustom** | Asociación | 0..1 | Una importación puede usar transformación custom | Opcional |
| **ImportacionBatch → ImportacionRegistro** | Composición | 0..* | Un lote contiene múltiples registros | Audit trail |
| **ImportacionBatch → ImportacionError** | Composición | 0..* | Un lote puede tener múltiples errores | Audit trail |
| **ImportacionRegistro → EquinoImportado** | Asociación | 0..1 | Un registro puede crear un equino importado | Si estado == Importado |
| **ImportacionRegistro → ImportacionError** | Asociación | 0..1 | Un registro puede tener un error | Si estado == Error |
| **EquinoImportado → Equino** | Asociación | 1..1 | Un equino importado referencia un equino | Siempre |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC07-001** | Archivo válido | El archivo debe estar en formato soportado y no corrupto | `archivo.validar()` | 🔴 Crítica |
| **INV-UC07-002** | Mapeo completo | El mapeo debe tener todos los campos obligatorios mapeados | `mapeo.esValido()` | 🔴 Crítica |
| **INV-UC07-003** | Tamaño de lote válido | El tamaño de lote debe ser > 0 y <= 10000 | `configuracion.tamañoLote > 0 AND <= 10000` | 🔴 Crítica |
| **INV-UC07-004** | Progreso consistente | El progreso debe ser consistente con los registros procesados | `progreso.registrosProcesados <= progreso.totalRegistros` | 🔴 Crítica |
| **INV-UC07-005** | Estadísticas consistentes | Las estadísticas deben ser consistentes con los registros | `estadisticas.totalRegistros == progreso.totalRegistros` | 🔴 Crítica |
| **INV-UC07-006** | Audit trail completo | Todas las operaciones deben estar registradas | `logs.length >= operacionesRealizadas` | 🔴 Crítica |
| **INV-UC07-007** | Eventos sellados | Todos los eventos deben estar firmados con PQC | `logs.all(l => l.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC07-008** | Datos legacy cifrados | Los datos legacy deben estar cifrados | `archivo.esCifrado()` | 🔴 Crítica |
| **INV-UC07-009** | Job único por importación | Solo un job activo por importación | `jobs.filter(j => j.estado == Ejecutando).length <= 1` | 🟠 Alta |
| **INV-UC07-010** | Checkpoint válido | Los checkpoints deben ser válidos | `batches.all(b => b.checkpoint == null OR b.checkpoint.validar())` | 🟠 Alta |
| **INV-UC07-011** | Rollback atómico | El rollback debe ser atómico | Transacción ACID | 🔴 Crítica |
| **INV-UC07-012** | Tenant isolation | La importación debe estar aislada por tenant | `importaciones.all(i => i.tenantId == importacion.tenantId)` | 🔴 Crítica |
| **INV-UC07-013** | Detección duplicados ejecutada | Toda importación debe pasar por detección de duplicados | `configuracion.detectarDuplicados == true → registros.all(r => r.duplicadoDetectado != null)` | 🔴 Crítica |
| **INV-UC07-014** | IDs asignados | Toda importación debe tener IDs asignados | `configuracion.asignarIDs == true → equinosImportados.all(e => e.identificadoresAsignados != null)` | 🔴 Crítica |
| **INV-UC07-015** | Notificaciones enviadas | Toda importación debe notificar a organismos | `configuracion.notificarSENASA == true → notificacionesSENASA.all(n => n.estado == Confirmada)` | 🟠 Alta |
| **INV-UC07-016** | Reporte generado | Toda importación completada debe tener reporte | `estado == Completada → reportes.length >= 1` | 🟠 Alta |
| **INV-UC07-017** | Logs completos | Todos los logs deben estar completos | `logs.all(l => l.actorDID != null AND l.accion != null)` | 🔴 Crítica |
| **INV-UC07-018** | Script custom validado | Si hay transformación custom, debe estar validada | `transformacion != null → transformacion.esValido()` | 🔴 Crítica |
| **INV-UC07-019** | Resolución duplicados completa | Todos los duplicados deben estar resueltos | `registros.filter(r => r.duplicadoDetectado != null).all(r => r.resolucionDuplicado != null)` | 🔴 Crítica |
| **INV-UC07-020** | Fallbacks registrados | Todos los fallbacks deben estar registrados | `fallbacks.all(f => f.tipo != null AND f.fechaActivacion != null)` | 🟠 Alta |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc07.ts
class InvarianteUC07 {
  public static asegurarArchivoValido(archivo: ArchivoImportacion): void {
    if (!archivo.validar()) {
      throw new InvarianteVioladoError(`Archivo inválido: ${archivo.nombre}`);
    }
  }
  
  public static asegurarMapeoCompleto(mapeo: MapeoCampos): void {
    if (!mapeo.esValido()) {
      throw new InvarianteVioladoError('Mapeo incompleto o inválido');
    }
  }
  
  public static asegurarTamañoLoteValido(configuracion: ConfiguracionImportacion): void {
    if (configuracion.tamañoLote <= 0 || configuracion.tamañoLote > 10000) {
      throw new InvarianteVioladoError(`Tamaño de lote inválido: ${configuracion.tamañoLote}`);
    }
  }
  
  public static asegurarProgresoConsistente(progreso: ProgresoImportacion): void {
    if (progreso.registrosProcesados > progreso.totalRegistros) {
      throw new InvarianteVioladoError('Progreso inconsistente: procesados > total');
    }
  }
  
  public static asegurarEstadisticasConsistentes(estadisticas: EstadisticasImportacion, progreso: ProgresoImportacion): void {
    if (estadisticas.totalRegistros !== progreso.totalRegistros) {
      throw new InvarianteVioladoError('Estadísticas inconsistentes con progreso');
    }
  }
  
  public static asegurarAuditTrailCompleto(logs: ImportacionLog[], operacionesRealizadas: number): void {
    if (logs.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  public static asegurarEventosSellados(logs: ImportacionLog[]): void {
    const sinFirmar = logs.filter(l => !l.firmaPQC || !l.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los logs deben estar sellados con PQC');
    }
  }
  
  public static asegurarDatosLegacyCifrados(archivo: ArchivoImportacion): void {
    if (!archivo.esCifrado()) {
      throw new InvarianteVioladoError('Datos legacy deben estar cifrados');
    }
  }
  
  public static asegurarJobUnico(jobs: JobImportacion[]): void {
    const ejecutando = jobs.filter(j => j.estado === EstadoJob.Ejecutando);
    if (ejecutando.length > 1) {
      throw new InvarianteVioladoError('Solo un job puede estar ejecutándose a la vez');
    }
  }
  
  public static asegurarCheckpointValido(batches: ImportacionBatch[]): void {
    const invalidos = batches.filter(b => b.checkpoint && !b.checkpoint.validar());
    if (invalidos.length > 0) {
      throw new InvarianteVioladoError('Checkpoints inválidos detectados');
    }
  }
  
  public static asegurarTenantIsolation(importacion: Importacion, tenantId: UUID): void {
    if (importacion.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Importación debe pertenecer al mismo tenant');
    }
  }
  
  public static asegurarDeteccionDuplicadosEjecutada(configuracion: ConfiguracionImportacion, registros: ImportacionRegistro[]): void {
    if (configuracion.detectarDuplicados) {
      const sinDeteccion = registros.filter(r => r.duplicadoDetectado === null && r.estado !== EstadoRegistro.Error);
      if (sinDeteccion.length > 0) {
        throw new InvarianteVioladoError('Todos los registros deben pasar por detección de duplicados');
      }
    }
  }
  
  public static asegurarIDsAsignados(configuracion: ConfiguracionImportacion, equinosImportados: EquinoImportado[]): void {
    if (configuracion.asignarIDs) {
      const sinIDs = equinosImportados.filter(e => !e.identificadoresAsignados || Object.keys(e.identificadoresAsignados).length === 0);
      if (sinIDs.length > 0) {
        throw new InvarianteVioladoError('Todos los equinos importados deben tener IDs asignados');
      }
    }
  }
  
  public static asegurarScriptCustomValidado(transformacion: TransformacionCustom | null): void {
    if (transformacion && !transformacion.esValido()) {
      throw new InvarianteVioladoError('Script custom debe estar validado');
    }
  }
  
  public static asegurarResolucionDuplicadosCompleta(registros: ImportacionRegistro[]): void {
    const conDuplicadoSinResolver = registros.filter(r => r.duplicadoDetectado !== null && r.resolucionDuplicado === null);
    if (conDuplicadoSinResolver.length > 0) {
      throw new InvarianteVioladoError('Todos los duplicados deben estar resueltos');
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC07

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-154** | Aceptar archivos CSV | `ArchivoImportacion.formato = CSV` |
| **BR-UMA-155** | Aceptar archivos Excel | `ArchivoImportacion.formato = Excel` |
| **BR-UMA-156** | Aceptar archivos JSON | `ArchivoImportacion.formato = JSON` |
| **BR-UMA-157** | Aceptar archivos XML | `ArchivoImportacion.formato = XML` |
| **BR-UMA-158** | Aceptar archivos legacy propietarios | `ArchivoImportacion.formato = Legacy` |
| **BR-UMA-159** | Validar formato de archivo | `ArchivoImportacion.validar()` |
| **BR-UMA-160** | Validar tamaño de archivo | `ArchivoImportacion.tamaño <= 10GB` |
| **BR-UMA-161** | Validar integridad de archivo | `ArchivoImportacion.checksum` |
| **BR-UMA-162** | Parsear archivo | `ImportacionRegistro.datosLegacy` |
| **BR-UMA-163** | Validar estructura de datos | `ResultadoValidacion` |
| **BR-UMA-164** | Validar tipos de datos | `ResultadoValidacion` |
| **BR-UMA-165** | Validar rangos de datos | `ResultadoValidacion` |
| **BR-UMA-166** | Validar unicidad de datos | `ResultadoValidacion` |
| **BR-UMA-167** | Generar reporte de validación | `ImportacionReporte` |
| **BR-UMA-168** | Incluir errores en reporte | `ImportacionError` |
| **BR-UMA-169** | Incluir advertencias en reporte | `ImportacionError` |
| **BR-UMA-170** | Transformar datos legacy | `RegistroTransformado` |
| **BR-UMA-171** | Mapear campos | `MapeoCampos.mapeos` |
| **BR-UMA-172** | Mapeo configurable | `MapeoCampos` |
| **BR-UMA-173** | Transformación custom | `TransformacionCustom` |
| **BR-UMA-174** | Preservar datos originales | `RegistroLegacy.datosOriginales` |
| **BR-UMA-175** | Transformar fechas | `RegistroTransformado` |
| **BR-UMA-176** | Transformar identificadores | `RegistroTransformado` |
| **BR-UMA-177** | Transformar genealogía | `RegistroTransformado` |
| **BR-UMA-178** | Integración con UMA-05 | `Importacion → UMA-05` |
| **BR-UMA-179** | Detección en bulk | `ImportacionRegistro.duplicadoDetectado` |
| **BR-UMA-180** | Detección de duplicados exactos | `DuplicadoDetectado.esDuplicadoExacto()` |
| **BR-UMA-181** | Detección de duplicados probables | `DuplicadoDetectado.esDuplicadoProbable()` |
| **BR-UMA-182** | Marcar duplicados | `ImportacionRegistro.marcarDuplicado()` |
| **BR-UMA-183** | Resolución asistida | `ResolucionDuplicado` |
| **BR-UMA-184** | Pausar importación si > 50% duplicados | `Importacion.pausarImportacion()` |
| **BR-UMA-185** | Integración con UMA-04 | `Importacion → UMA-04` |
| **BR-UMA-186** | Asignación en bulk | `EquinoImportado.asignarIdentificadores()` |
| **BR-UMA-187** | Asignar UELN | `EquinoImportado.identificadoresAsignados` |
| **BR-UMA-188** | Asignar DID provisional | `EquinoImportado.identificadoresAsignados` |
| **BR-UMA-189** | Asignar código de caso | `EquinoImportado.identificadoresAsignados` |
| **BR-UMA-190** | Unicidad de IDs | `EquinoImportado.identificadoresAsignados` |
| **BR-UMA-191** | Fallback a asignación local | `EquinoImportado.asignarIdentificadores()` |
| **BR-UMA-192** | Procesamiento asíncrono | `JobImportacion` |
| **BR-UMA-193** | Procesamiento por lotes | `ImportacionBatch` |
| **BR-UMA-194** | Tamaño de lote configurable | `ConfiguracionImportacion.tamañoLote` |
| **BR-UMA-195** | Progreso en tiempo real | `ProgresoImportacion` |
| **BR-UMA-196** | Dashboard interactivo | `ProgresoImportacion` |
| **BR-UMA-197** | Pausar importación | `Importacion.pausarImportacion()` |
| **BR-UMA-198** | Reanudar importación | `Importacion.reanudarImportacion()` |
| **BR-UMA-199** | Cancelar importación | `Importacion.cancelarImportacion()` |
| **BR-UMA-200** | Rollback en errores críticos | `Importacion.ejecutarRollback()` |
| **BR-UMA-201** | Rollback transaccional | `Importacion.ejecutarRollback()` |
| **BR-UMA-202** | Rollback completo | `Importacion.ejecutarRollback()` |
| **BR-UMA-203** | Rollback selectivo | `Importacion.ejecutarRollback()` |
| **BR-UMA-204** | Loguear rollback | `ImportacionLog` |
| **BR-UMA-205** | Logs detallados | `ImportacionLog` |
| **BR-UMA-206** | Logs por registro | `ImportacionLog` |
| **BR-UMA-207** | Logs de errores | `ImportacionError` |
| **BR-UMA-208** | Logs de advertencias | `ImportacionError` |
| **BR-UMA-209** | Reporte estadístico | `ImportacionReporte` |
| **BR-UMA-210** | Estadísticas de importación | `EstadisticasImportacion` |
| **BR-UMA-211** | Estadísticas de duplicados | `EstadisticasImportacion` |
| **BR-UMA-212** | Estadísticas de errores | `EstadisticasImportacion` |
| **BR-UMA-213** | Exportar reporte | `ImportacionReporte.exportar()` |
| **BR-UMA-214** | Integración con UMA-03 | `Importacion → UMA-03` |
| **BR-UMA-215** | Regularización posterior | `EquinoImportado.marcarParaRegularizacion()` |
| **BR-UMA-216** | Integración con UMA-04 | `Importacion → UMA-04` |
| **BR-UMA-217** | Creación de IDs | `EquinoImportado.asignarIdentificadores()` |
| **BR-UMA-218** | Integración con UMA-05 | `Importacion → UMA-05` |
| **BR-UMA-219** | Detección de duplicados | `ImportacionRegistro.duplicadoDetectado` |
| **BR-UMA-220** | Audit trail de importación | `ImportacionLog` |
| **BR-UMA-221** | Audit trail de registros | `ImportacionLog` |
| **BR-UMA-222** | Audit trail de errores | `ImportacionError` |
| **BR-UMA-223** | Audit trail inmutable | `ImportacionLog` (append-only) |
| **BR-UMA-224** | Consulta de audit trail | `ImportacionLog` |
| **BR-UMA-225** | Exportación de audit trail | `ImportacionLog` |

### 12.2. Reglas Específicas de UC07

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC07-001** | Importación masiva de equinos legacy | `Importacion` entity |
| **BR-UC07-002** | Soporte multi-formato | `FormatoArchivoEnum` |
| **BR-UC07-003** | Procesamiento asíncrono | `JobImportacion` |
| **BR-UC07-004** | Mapeo configurable de campos | `MapeoCampos` |
| **BR-UC07-005** | Transformación de datos legacy | `RegistroTransformado` |
| **BR-UC07-006** | Detección de duplicados en bulk | `DuplicadoDetectado` |
| **BR-UC07-007** | Asignación automática de IDs en bulk | `EquinoImportado.identificadoresAsignados` |
| **BR-UC07-008** | Fallback graceful | `Importacion.ejecutarRollback()` |
| **BR-UC07-009** | Modo dry-run | `ModoImportacion.DryRun` |
| **BR-UC07-010** | Transformación custom | `TransformacionCustom` |
| **BR-UC07-011** | Resolución asistida de inconsistencias | `ResolucionDuplicado` |
| **BR-UC07-012** | Logs detallados con estadísticas | `ImportacionLog` + `EstadisticasImportacion` |
| **BR-UC07-013** | Integración bidireccional con UMA-03/04/05 | `Importacion → UMA-03/04/05` |
| **BR-UC07-014** | Protección especial de datos legacy | `ArchivoImportacion.cifrado` |
| **BR-UC07-015** | Checkpointing para recovery | `CheckpointImportacion` |
| **BR-UC07-016** | Rollback transaccional completo | `Importacion.ejecutarRollback()` |
| **BR-UC07-017** | Dashboard de progreso en tiempo real | `ProgresoImportacion` |
| **BR-UC07-018** | Reportes estadísticos exportables | `ImportacionReporte.exportar()` |
| **BR-UC07-019** | Circuit breakers para APIs externas | `Importacion → UMA-05/04` |
| **BR-UC07-020** | Notificaciones a organismos regulatorios | `Importacion → SENASA/StudBooks` |
| **BR-UC07-021** | Audit trail inmutable con firmas PQC | `ImportacionLog` + `FirmaHibrida` |
| **BR-UC07-022** | Cumplimiento de ISO 11784/11785 | `EquinoImportado.identificadoresAsignados` |
| **BR-UC07-023** | Cumplimiento de UELN Standard | `EquinoImportado.identificadoresAsignados` |
| **BR-UC07-024** | Cumplimiento de SENASA Res. 211/2019 | `Importacion → SENASA` |
| **BR-UC07-025** | Cumplimiento de Ley 14.346 | `ImportacionLog` |
| **BR-UC07-026** | Cumplimiento de GDPR Art. 25 | `ArchivoImportacion.cifrado` |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc07.ts
class ReglasNegocioUC07 {
  // BR-UC07-001: Importación masiva de equinos legacy
  public static async iniciarImportacionMasiva(
    archivo: ArchivoImportacion,
    mapeo: MapeoCampos,
    configuracion: ConfiguracionImportacion,
    importacionRepository: ImportacionRepository
  ): Promise<Result<Importacion, Error>> {
    // Validar invariantes
    InvarianteUC07.asegurarArchivoValido(archivo);
    InvarianteUC07.asegurarMapeoCompleto(mapeo);
    InvarianteUC07.asegurarTamañoLoteValido(configuracion);
    
    // Crear importación
    const importacion = Importacion.crear(archivo, mapeo, configuracion);
    if (importacion.isFailure) return Result.fail(importacion.error);
    
    await importacionRepository.save(importacion.value);
    
    return Result.ok(importacion.value);
  }
  
  // BR-UC07-006: Detección de duplicados en bulk
  public static async detectarDuplicadosBulk(
    importacion: Importacion,
    uma05Client: UMA05Client
  ): Promise<Result<DuplicadoDetectado[], Error>> {
    const duplicados: DuplicadoDetectado[] = [];
    
    for (const registro of importacion.registros) {
      const resultado = await uma05Client.detectarDuplicados(registro.datosTransformados);
      
      if (resultado.isFailure) {
        // Fallback a detección local
        const duplicadoLocal = await deteccionLocalService.detectar(registro.datosTransformados);
        if (duplicadoLocal.value) {
          duplicados.push(duplicadoLocal.value);
          await registro.marcarDuplicado(duplicadoLocal.value);
        }
      } else if (resultado.value.duplicadoDetectado) {
        duplicados.push(resultado.value.duplicado);
        await registro.marcarDuplicado(resultado.value.duplicado);
      }
    }
    
    // BR-UC07-019: Pausar si > 50% duplicados
    const porcentajeDuplicados = (duplicados.length / importacion.registros.length) * 100;
    if (porcentajeDuplicados > 50) {
      await importacion.pausarImportacion();
    }
    
    return Result.ok(duplicados);
  }
  
  // BR-UC07-007: Asignación automática de IDs en bulk
  public static async asignarIDsBulk(
    importacion: Importacion,
    uma04Client: UMA04Client
  ): Promise<Result<EquinoImportado[], Error>> {
    const equinosImportados: EquinoImportado[] = [];
    
    for (const registro of importacion.registros) {
      if (registro.estado !== EstadoRegistro.Transformado) continue;
      
      try {
        const resultado = await uma04Client.asignarIDs(registro.datosTransformados);
        
        if (resultado.isFailure) {
          // BR-UC07-016: Fallback a asignación local
          const idsLocales = await asignacionLocalService.asignar(registro.datosTransformados);
          const equinoImportado = await EquinoImportado.crear(
            importacion.id,
            registro.id,
            idsLocales.equinoId
          );
          if (equinoImportado.isFailure) continue;
          
          await equinoImportado.value.asignarIdentificadores(idsLocales.identificadores);
          equinosImportados.push(equinoImportado.value);
        } else {
          const equinoImportado = await EquinoImportado.crear(
            importacion.id,
            registro.id,
            resultado.value.equinoId
          );
          if (equinoImportado.isFailure) continue;
          
          await equinoImportado.value.asignarIdentificadores(resultado.value.identificadores);
          equinosImportados.push(equinoImportado.value);
        }
      } catch (error) {
        // Log error y continuar
        await importacion.logError(new ImportacionError(
          importacion.id,
          registro.id,
          null,
          TipoError.Persistencia,
          PrioridadError.Alto,
          error.message,
          {}
        ));
      }
    }
    
    return Result.ok(equinosImportados);
  }
  
  // BR-UC07-008: Rollback transaccional completo
  public static async ejecutarRollback(
    importacion: Importacion,
    importacionRepository: ImportacionRepository
  ): Promise<Result<void, Error>> {
    return importacionRepository.executeTransaction(async (tx) => {
      // Rollback de equinos importados
      for (const equino of importacion.equinosImportados) {
        await equinoRepository.softDelete(equino.equinoId, tx);
      }
      
      // Rollback de registros
      for (const registro of importacion.registros) {
        registro.estado = EstadoRegistro.Omitido;
        await importacionRepository.saveRegistro(registro, tx);
      }
      
      // Rollback de lotes
      for (const batch of importacion.batches) {
        batch.estado = EstadoBatch.Fallido;
        await importacionRepository.saveBatch(batch, tx);
      }
      
      // Actualizar estado de importación
      importacion.estado = EstadoImportacion.Rollback;
      await importacionRepository.save(importacion, tx);
      
      // Log rollback
      const log = ImportacionLog.crear(
        importacion.id,
        'did:hayate:system',
        'RollbackEjecutado',
        importacion.id
      );
      if (log.isFailure) return Result.fail(log.error);
      
      await importacionRepository.saveLog(log.value, tx);
      
      return Result.ok(undefined);
    });
  }
  
  // BR-UC07-010: Transformación custom en sandbox
  public static async aplicarTransformacionCustom(
    registro: ImportacionRegistro,
    transformacion: TransformacionCustom
  ): Promise<Result<RegistroTransformado, Error>> {
    // Validar script en sandbox
    const validacion = await transformacion.validarEnSandbox();
    if (validacion.isFailure) return Result.fail(validacion.error);
    
    // Ejecutar script
    const resultado = await transformacion.ejecutar(registro.datosLegacy.datosOriginales);
    if (resultado.isFailure) return Result.fail(resultado.error);
    
    // Crear registro transformado
    const registroTransformado = RegistroTransformado.crear(
      resultado.value,
      registro.datosLegacy.formato,
      transformacion.id
    );
    
    return Result.ok(registroTransformado);
  }
  
  // BR-UC07-011: Resolución asistida de inconsistencias
  public static async resolverInconsistenciasAsistidas(
    registro: ImportacionRegistro,
    sugerencias: SugerenciaResolucion[]
  ): Promise<Result<ResolucionDuplicado, Error>> {
    // Aplicar sugerencia con mayor score
    const mejorSugerencia = sugerencias.sort((a, b) => b.score - a.score)[0];
    
    if (!mejorSugerencia) {
      return Result.fail(new SugerenciaNoEncontradaError());
    }
    
    // Crear resolución
    const resolucion = ResolucionDuplicado.crear(
      mejorSugerencia.tipo,
      mejorSugerencia.equinoMantenerId,
      mejorSugerencia.equinoDescartarId,
      mejorSugerencia.justificacion
    );
    
    if (resolucion.isFailure) return Result.fail(resolucion.error);
    
    // Aplicar resolución
    await registro.resolverDuplicado(resolucion.value);
    
    return Result.ok(resolucion.value);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Importación Completa desde CSV

```typescript
// ejemplo-1-importacion-completa-csv.ts
import { Importacion } from '../domain/entities/importacion.entity';
import { ArchivoImportacion } from '../domain/value-objects/archivo-importacion.vo';
import { MapeoCampos } from '../domain/entities/mapeo-campos.entity';
import { ConfiguracionImportacion } from '../domain/value-objects/configuracion-importacion.vo';

async function ejemploImportacionCompletaCSV() {
  // 1. Crear archivo importación
  const archivo = ArchivoImportacion.crear(
    'equinos_legacy.csv',
    FormatoArchivoEnum.CSV,
    524288000, // 500MB
    'abc123def456...'
  );
  
  if (archivo.isFailure) {
    console.error('Error:', archivo.error.message);
    return;
  }
  
  // 2. Crear mapeo de campos
  const mapeo = MapeoCampos.crear(
    'Mapeo CSV Legacy',
    FormatoArchivoEnum.CSV,
    {
      nombre: 'name',
      fecha_nacimiento: 'birth_date',
      sexo: 'gender',
      raza: 'breed',
      microchip: 'chip_number',
      ueln: 'ueln',
      madre: 'dam_name',
      padre: 'sire_name',
    }
  );
  
  if (mapeo.isFailure) {
    console.error('Error:', mapeo.error.message);
    return;
  }
  
  // 3. Crear configuración
  const configuracion = ConfiguracionImportacion.crear(ModoImportacion.Completo);
  if (configuracion.isFailure) {
    console.error('Error:', configuracion.error.message);
    return;
  }
  
  configuracion.value.tamañoLote = 1000;
  configuracion.value.detectarDuplicados = true;
  configuracion.value.asignarIDs = true;
  configuracion.value.notificarSENASA = true;
  configuracion.value.notificarStudBooks = true;
  configuracion.value.rollbackEnErrorCritico = true;
  configuracion.value.maxReintentos = 3;
  
  // 4. Crear importación
  const importacion = Importacion.crear(
    archivo.value,
    mapeo.value,
    null, // Sin transformación custom
    configuracion.value
  );
  
  if (importacion.isFailure) {
    console.error('Error:', importacion.error.message);
    return;
  }
  
  // 5. Iniciar importación
  const resultado = await importacion.value.iniciarImportacion();
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  // 6. Procesar lotes
  for (const batch of importacion.value.batches) {
    await importacion.value.procesarLote(batch);
  }
  
  // 7. Generar reporte
  const reporte = await importacion.value.generarReporte();
  if (reporte.isFailure) {
    console.error('Error:', reporte.error.message);
    return;
  }
  
  console.log('Importación completada:', importacion.value.id);
  console.log('Total registros:', importacion.value.progreso.totalRegistros);
  console.log('Exitosos:', importacion.value.estadisticas.registrosExitosos);
  console.log('Fallidos:', importacion.value.estadisticas.registrosFallidos);
  console.log('Duplicados:', importacion.value.estadisticas.registrosDuplicados);
  console.log('Reporte:', reporte.value.id);
}
```

---

### 13.2. Ejemplo 2: Importación con Transformación Custom

```typescript
// ejemplo-2-importacion-transformacion-custom.ts
import { TransformacionCustom } from '../domain/entities/transformacion-custom.entity';

async function ejemploImportacionTransformacionCustom() {
  // 1. Crear script custom
  const script = `
    function transform(data) {
      // Convertir fecha de formato legacy a ISO
      data.fecha_nacimiento = convertirFecha(data.birth_date);
      
      // Normalizar nombre de raza
      data.raza = normalizarRaza(data.breed);
      
      // Calcular edad
      data.edad = calcularEdad(data.fecha_nacimiento);
      
      return data;
    }
  `;
  
  const transformacion = TransformacionCustom.crear(
    'Transformación Legacy a HAYATE',
    script,
    'JavaScript'
  );
  
  if (transformacion.isFailure) {
    console.error('Error:', transformacion.error.message);
    return;
  }
  
  // 2. Validar en sandbox
  const validacion = await transformacion.value.validarEnSandbox();
  if (validacion.isFailure) {
    console.error('Error de validación:', validacion.error.message);
    return;
  }
  
  // 3. Aplicar transformación a registro
  const registro = ImportacionRegistro.crear(
    'importacion-uuid',
    'batch-uuid',
    1,
    RegistroLegacy.crear(
      { name: 'Esperanza', birth_date: '15/03/2020', breed: 'Criolla' },
      FormatoArchivoEnum.CSV,
      1
    ).value
  );
  
  if (registro.isFailure) {
    console.error('Error:', registro.error.message);
    return;
  }
  
  const resultado = await transformacion.value.ejecutar(registro.value.datosLegacy.datosOriginales);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  console.log('Datos transformados:', resultado.value);
}
```

---

### 13.3. Ejemplo 3: Fallback a Validación Manual cuando UMA-05 no está Disponible

```typescript
// ejemplo-3-fallback-validacion-manual.ts
import { UMA05Client } from '../infrastructure/clients/uma05.client';

async function ejemploFallbackValidacionManual() {
  // 1. Cargar importación
  const importacion = await Importacion.load('importacion-uuid', importacionRepository);
  
  // 2. Intentar detectar duplicados con UMA-05
  const uma05Client = container.get<UMA05Client>('UMA05Client');
  
  try {
    const resultado = await uma05Client.detectarDuplicadosBulk(importacion.value);
    
    if (resultado.isFailure) {
      console.warn('UMA-05 no disponible, activando fallback');
      
      // 3. Fallback a detección local
      const duplicadosLocales = await deteccionLocalService.detectarBulk(importacion.value);
      
      for (const duplicado of duplicadosLocales) {
        const registro = importacion.value.registros.find(r => r.id === duplicado.registroId);
        if (registro) {
          await registro.marcarDuplicado(duplicado);
        }
      }
      
      console.log('Detección local completada:', duplicadosLocales.length, 'duplicados encontrados');
    } else {
      console.log('Detección con UMA-05 completada:', resultado.value.length, 'duplicados encontrados');
    }
  } catch (error) {
    console.error('Error en detección de duplicados:', error);
  }
}
```

---

### 13.4. Ejemplo 4: Rollback Transaccional Completo

```typescript
// ejemplo-4-rollback-transaccional.ts
async function ejemploRollbackTransaccional() {
  // 1. Cargar importación
  const importacion = await Importacion.load('importacion-uuid', importacionRepository);
  
  // 2. Detectar error crítico
  const errorCritico = importacion.value.errores.find(e => e.esCritico());
  
  if (errorCritico && importacion.value.configuracion.rollbackEnErrorCritico) {
    console.warn('Error crítico detectado, ejecutando rollback');
    
    // 3. Ejecutar rollback
    const resultado = await importacion.value.ejecutarRollback();
    
    if (resultado.isFailure) {
      console.error('Error en rollback:', resultado.error.message);
      return;
    }
    
    console.log('Rollback completado exitosamente');
    console.log('Importación en estado:', importacion.value.estado);
  }
}
```

---

### 13.5. Ejemplo 5: Modo Dry-Run (Prueba sin Persistir)

```typescript
// ejemplo-5-modo-dry-run.ts
async function ejemploModoDryRun() {
  // 1. Crear importación en modo dry-run
  const configuracion = ConfiguracionImportacion.crear(ModoImportacion.DryRun);
  if (configuracion.isFailure) {
    console.error('Error:', configuracion.error.message);
    return;
  }
  
  const importacion = Importacion.crear(
    archivo.value,
    mapeo.value,
    null,
    configuracion.value
  );
  
  if (importacion.isFailure) {
    console.error('Error:', importacion.error.message);
    return;
  }
  
  // 2. Iniciar importación (sin persistir)
  const resultado = await importacion.value.iniciarImportacion();
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  // 3. Procesar lotes (sin persistir)
  for (const batch of importacion.value.batches) {
    await importacion.value.procesarLote(batch);
  }
  
  // 4. Generar reporte de simulación
  const reporte = await importacion.value.generarReporte();
  if (reporte.isFailure) {
    console.error('Error:', reporte.error.message);
    return;
  }
  
  console.log('Dry-run completado');
  console.log('Total registros:', importacion.value.progreso.totalRegistros);
  console.log('Exitosos simulados:', importacion.value.estadisticas.registrosExitosos);
  console.log('Fallidos simulados:', importacion.value.estadisticas.registrosFallidos);
  console.log('Duplicados simulados:', importacion.value.estadisticas.registrosDuplicados);
  console.log('Reporte de simulación:', reporte.value.id);
  
  // 5. NO persistir cambios
  // importacion.value no se guarda en BD
}
```

---

### 13.6. Ejemplo 6: Importación Incremental

```typescript
// ejemplo-6-importacion-incremental.ts
async function ejemploImportacionIncremental() {
  // 1. Crear importación en modo incremental
  const configuracion = ConfiguracionImportacion.crear(ModoImportacion.Incremental);
  if (configuracion.isFailure) {
    console.error('Error:', configuracion.error.message);
    return;
  }
  
  configuracion.value.marcaTiempo = new Date('2026-01-01'); // Solo registros posteriores a esta fecha
  
  const importacion = Importacion.crear(
    archivo.value,
    mapeo.value,
    null,
    configuracion.value
  );
  
  if (importacion.isFailure) {
    console.error('Error:', importacion.error.message);
    return;
  }
  
  // 2. Filtrar registros existentes
  const registrosNuevos = importacion.value.registros.filter(r => 
    r.datosLegacy.datosOriginales.fecha > configuracion.value.marcaTiempo
  );
  
  console.log('Registros nuevos:', registrosNuevos.length);
  console.log('Registros omitidos:', importacion.value.registros.length - registrosNuevos.length);
  
  // 3. Procesar solo registros nuevos
  importacion.value.registros = registrosNuevos;
  
  // 4. Iniciar importación
  const resultado = await importacion.value.iniciarImportacion();
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }
  
  // 5. Procesar lotes
  for (const batch of importacion.value.batches) {
    await importacion.value.procesarLote(batch);
  }
  
  console.log('Importación incremental completada');
}
```

---

### 13.7. Ejemplo 7: Integración Bidireccional con UMA-03, UMA-04, UMA-05

```typescript
// ejemplo-7-integracion-bidireccional.ts
async function ejemploIntegracionBidireccional() {
  // 1. Cargar importación
  const importacion = await Importacion.load('importacion-uuid', importacionRepository);
  
  // 2. Integración con UMA-05 (detección de duplicados)
  const uma05Client = container.get<UMA05Client>('UMA05Client');
  const duplicados = await uma05Client.detectarDuplicadosBulk(importacion.value);
  
  if (duplicados.isFailure) {
    console.error('Error en UMA-05:', duplicados.error.message);
  } else {
    console.log('Duplicados detectados:', duplicados.value.length);
  }
  
  // 3. Integración con UMA-04 (asignación de IDs)
  const uma04Client = container.get<UMA04Client>('UMA04Client');
  const equinosImportados = await uma04Client.asignarIDsBulk(importacion.value);
  
  if (equinosImportados.isFailure) {
    console.error('Error en UMA-04:', equinosImportados.error.message);
  } else {
    console.log('Equinos importados:', equinosImportados.value.length);
  }
  
  // 4. Integración con UMA-03 (regularización posterior)
  const uma03Client = container.get<UMA03Client>('UMA03Client');
  for (const equino of equinosImportados.value) {
    await equino.marcarParaRegularizacion();
    await uma03Client.regularizarPosterior(equino);
  }
  
  console.log('Regularización posterior programada');
  
  // 5. Emitir eventos para otros UCs
  importacion.value.addEvent(new ImportacionCompletada({
    importacionId: importacion.value.id,
    estadisticas: importacion.value.estadisticas,
    timestamp: new Date(),
  }));
  
  await importacionRepository.save(importacion.value);
}
```

---

### 13.8. Ejemplo 8: Protección Especial de Datos Legacy (GDPR Art. 25)

```typescript
// ejemplo-8-proteccion-datos-legacy.ts
import { EncryptionService } from '../application/services/encryption.service';

async function ejemploProteccionDatosLegacy() {
  // 1. Cargar archivo importación
  const archivo = await ArchivoImportacion.load('archivo-uuid', archivoRepository);
  
  // 2. Cifrar datos legacy con AES-256-GCM
  const encryptionService = container.get<EncryptionService>('EncryptionService');
  const datosCifrados = await encryptionService.encrypt(archivo.value.datos);
  
  if (datosCifrados.isFailure) {
    console.error('Error cifrando datos:', datosCifrados.error.message);
    return;
  }
  
  archivo.value.datos = datosCifrados.value;
  archivo.value.cifrado = true;
  
  // 3. Guardar archivo cifrado
  await archivoRepository.save(archivo.value);
  
  // 4. Crear audit entry específico para datos legacy
  const auditEntry = ImportacionLog.crear(
    archivo.value.importacionId,
    'did:hayate:dms-789',
    'DatosLegacyCifrados',
    archivo.value.id
  );
  
  if (auditEntry.isFailure) {
    console.error('Error:', auditEntry.error.message);
    return;
  }
  
  // 5. Firmar audit entry con PQC
  auditEntry.value.firmaPQC = await kizushiClient.signWithPQC(auditEntry.value);
  
  // 6. Guardar audit entry
  await auditRepository.save(auditEntry.value);
  
  console.log('Datos legacy protegidos:', archivo.value.id);
  console.log('Cifrado: AES-256-GCM');
  console.log('Audit entry firmado con PQC');
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 9 entidades, 12 VOs, 8 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de importación/progreso |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 12+ entidades, 16+ VOs, 11+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 9 | 12+ | Agregar FileParser, DataValidator, ReportExporter |
| **Value Objects** | 12 | 16+ | Agregar ScriptCustom, SandboxConfig, RecoveryPoint |
| **Enumeraciones** | 8 | 11+ | Agregar TipoParser, EstadoSandbox, ModoRecuperacion |
| **Relaciones** | 22 | 30+ | Agregar relaciones con otros UCs |
| **Invariantes** | 20 | 28+ | Agregar invariantes específicas |
| **Domain Events** | 12 | 18+ | Agregar todos los eventos del EPIC |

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

- **Command Side**: Importacion aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Importacion** | `uma.importaciones` | Aggregate root table |
| **ImportacionBatch** | `uma.importacion_batches` | Entity table |
| **ImportacionRegistro** | `uma.importacion_registros` | Entity table |
| **ImportacionError** | `uma.importacion_errores` | Entity table |
| **ImportacionLog** | `uma.importacion_logs` | Entity table (append-only) |
| **ImportacionReporte** | `uma.importacion_reportes` | Entity table |
| **MapeoCampos** | `uma.mapeo_campos` | Entity table |
| **TransformacionCustom** | `uma.transformaciones_custom` | Entity table |
| **EquinoImportado** | `uma.equinos_importados` | Entity table |
| **ArchivoImportacion** | Embedded en `importaciones.archivo` | Value object column |
| **FormatoArchivo** | Embedded en `importaciones.archivo_formato` | Value object column |
| **ProgresoImportacion** | Embedded en `importaciones.progreso` | Value object column |
| **EstadisticasImportacion** | Embedded en `importaciones.estadisticas` | Value object column |
| **ConfiguracionImportacion** | Embedded en `importaciones.configuracion` | Value object column |
| **ResultadoValidacion** | Embedded en `importacion_registros.resultado_validacion` | Value object column |
| **RegistroLegacy** | Embedded en `importacion_registros.datos_legacy` | Value object column |
| **RegistroTransformado** | Embedded en `importacion_registros.datos_transformados` | Value object column |
| **DuplicadoDetectado** | Embedded en `importacion_registros.duplicado_detectado` | Value object column |
| **ResolucionDuplicado** | Embedded en `importacion_registros.resolucion_duplicado` | Value object column |
| **JobImportacion** | Embedded en `importaciones.job` | Value object column |
| **CheckpointImportacion** | Embedded en `importacion_batches.checkpoint` | Value object column |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `importacion_logs.firma_pqc` | Value object column |

### 15.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en importacion_id, batch_id, registro_id |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deleted_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 15.4. Schema Inicial

```sql
-- Schema inicial para UC07
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones
CREATE TYPE uma.formato_archivo_enum AS ENUM ('CSV', 'Excel', 'JSON', 'XML', 'Legacy');
CREATE TYPE uma.estado_importacion_enum AS ENUM ('Iniciada', 'EnProgreso', 'Pausada', 'Completada', 'Fallida', 'Cancelada', 'Rollback');
CREATE TYPE uma.estado_batch_enum AS ENUM ('Pendiente', 'Procesando', 'Completado', 'Fallido');
CREATE TYPE uma.estado_registro_enum AS ENUM ('Pendiente', 'Validado', 'Transformado', 'Duplicado', 'Importado', 'Error', 'Omitido');
CREATE TYPE uma.tipo_error_enum AS ENUM ('Formato', 'Validacion', 'Transformacion', 'Duplicado', 'Persistencia', 'Integridad');
CREATE TYPE uma.modo_importacion_enum AS ENUM ('Completo', 'Incremental', 'DryRun');
CREATE TYPE uma.prioridad_error_enum AS ENUM ('Critico', 'Alto', 'Medio', 'Bajo');
CREATE TYPE uma.estado_job_enum AS ENUM ('Pendiente', 'Ejecutando', 'Completado', 'Fallido', 'Cancelado');

-- Tabla: importaciones
CREATE TABLE uma.importaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    archivo JSONB NOT NULL,
    mapeo_id UUID NOT NULL REFERENCES uma.mapeo_campos(id),
    transformacion_id UUID REFERENCES uma.transformaciones_custom(id),
    configuracion JSONB NOT NULL,
    estado uma.estado_importacion_enum NOT NULL DEFAULT 'Iniciada',
    progreso JSONB NOT NULL,
    estadisticas JSONB NOT NULL,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_importaciones_archivo CHECK (archivo ? 'nombre' AND archivo ? 'formato' AND archivo ? 'tamaño' AND archivo ? 'checksum'),
    CONSTRAINT chk_importaciones_progreso CHECK (progreso ? 'totalRegistros' AND progreso ? 'registrosProcesados'),
    CONSTRAINT chk_importaciones_estadisticas CHECK (estadisticas ? 'totalRegistros' AND estadisticas ? 'registrosExitosos')
);

-- Índices
CREATE INDEX idx_importaciones_tenant ON uma.importaciones(tenant_id);
CREATE INDEX idx_importaciones_estado ON uma.importaciones(estado);
CREATE INDEX idx_importaciones_fecha ON uma.importaciones(created_at DESC);

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_importaciones_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER importaciones_updated_at
    BEFORE UPDATE ON uma.importaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_importacion()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Iniciada' AND NEW.estado NOT IN ('EnProgreso', 'Fallida', 'Cancelada') THEN
        RAISE EXCEPTION 'Transición inválida: Iniciada → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'EnProgreso' AND NEW.estado NOT IN ('Pausada', 'Completada', 'Fallida', 'Cancelada', 'Rollback') THEN
        RAISE EXCEPTION 'Transición inválida: EnProgreso → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Pausada' AND NEW.estado NOT IN ('EnProgreso', 'Cancelada') THEN
        RAISE EXCEPTION 'Transición inválida: Pausada → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Completada', 'Fallida', 'Cancelada', 'Rollback') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER importaciones_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.importaciones
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_importacion();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_importaciones()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER importaciones_optimistic_locking
    BEFORE UPDATE ON uma.importaciones
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_importaciones();

-- Tabla: importacion_batches
CREATE TABLE uma.importacion_batches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    numero_lote INTEGER NOT NULL,
    tamaño_lote INTEGER NOT NULL,
    estado uma.estado_batch_enum NOT NULL DEFAULT 'Pendiente',
    fecha_inicio TIMESTAMPTZ,
    fecha_fin TIMESTAMPTZ,
    checkpoint JSONB,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_batches_tamaño CHECK (tamaño_lote > 0 AND tamaño_lote <= 10000),
    CONSTRAINT chk_batches_fechas CHECK (fecha_fin IS NULL OR fecha_fin >= fecha_inicio),
    CONSTRAINT chk_batches_checkpoint CHECK (estado != 'Procesando' OR checkpoint IS NOT NULL),
    CONSTRAINT uk_batches_numero UNIQUE (importacion_id, numero_lote)
);

-- Índices
CREATE INDEX idx_batches_importacion ON uma.importacion_batches(importacion_id);
CREATE INDEX idx_batches_estado ON uma.importacion_batches(estado);
CREATE INDEX idx_batches_tenant ON uma.importacion_batches(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER batches_updated_at
    BEFORE UPDATE ON uma.importacion_batches
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_batch()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('Procesando', 'Fallido') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Procesando' AND NEW.estado NOT IN ('Completado', 'Fallido') THEN
        RAISE EXCEPTION 'Transición inválida: Procesando → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Completado', 'Fallido') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER batches_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.importacion_batches
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_batch();

-- Tabla: importacion_registros
CREATE TABLE uma.importacion_registros (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    batch_id UUID NOT NULL REFERENCES uma.importacion_batches(id) ON DELETE CASCADE,
    numero_registro INTEGER NOT NULL,
    datos_legacy JSONB NOT NULL,
    datos_transformados JSONB,
    resultado_validacion JSONB,
    estado uma.estado_registro_enum NOT NULL DEFAULT 'Pendiente',
    duplicado_detectado JSONB,
    resolucion_duplicado JSONB,
    equino_importado_id UUID REFERENCES uma.equinos_importados(id),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_registros_numero CHECK (numero_registro > 0),
    CONSTRAINT chk_registros_datos_legacy CHECK (datos_legacy ? 'datosOriginales' AND datos_legacy ? 'formato'),
    CONSTRAINT chk_registros_datos_transformados CHECK (estado NOT IN ('Transformado', 'Duplicado', 'Importado') OR datos_transformados IS NOT NULL),
    CONSTRAINT chk_registros_validacion CHECK (estado NOT IN ('Validado', 'Transformado', 'Duplicado', 'Importado') OR resultado_validacion IS NOT NULL),
    CONSTRAINT chk_registros_duplicado CHECK (estado != 'Duplicado' OR duplicado_detectado IS NOT NULL),
    CONSTRAINT chk_registros_resolucion CHECK (duplicado_detectado IS NULL OR resolucion_duplicado IS NOT NULL),
    CONSTRAINT chk_registros_equino CHECK (estado != 'Importado' OR equino_importado_id IS NOT NULL),
    CONSTRAINT uk_registros_numero UNIQUE (importacion_id, numero_registro)
);

-- Índices
CREATE INDEX idx_registros_importacion ON uma.importacion_registros(importacion_id);
CREATE INDEX idx_registros_batch ON uma.importacion_registros(batch_id);
CREATE INDEX idx_registros_estado ON uma.importacion_registros(estado);
CREATE INDEX idx_registros_tenant ON uma.importacion_registros(tenant_id);
CREATE INDEX idx_registros_datos_legacy ON uma.importacion_registros USING GIN (datos_legacy);
CREATE INDEX idx_registros_datos_transformados ON uma.importacion_registros USING GIN (datos_transformados) WHERE datos_transformados IS NOT NULL;

-- Trigger para updated_at
CREATE TRIGGER registros_updated_at
    BEFORE UPDATE ON uma.importacion_registros
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_registro()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Pendiente' AND NEW.estado NOT IN ('Validado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Pendiente → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Validado' AND NEW.estado NOT IN ('Transformado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Validado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Transformado' AND NEW.estado NOT IN ('Duplicado', 'Importado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Transformado → %', NEW.estado;
    END IF;
    
    IF OLD.estado = 'Duplicado' AND NEW.estado NOT IN ('Importado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'Transición inválida: Duplicado → %', NEW.estado;
    END IF;
    
    IF OLD.estado IN ('Importado', 'Error', 'Omitido') THEN
        RAISE EXCEPTION 'No se permite transición desde estado %', OLD.estado;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER registros_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.importacion_registros
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_registro();

-- Tabla: importacion_errores
CREATE TABLE uma.importacion_errores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    registro_id UUID REFERENCES uma.importacion_registros(id),
    batch_id UUID REFERENCES uma.importacion_batches(id),
    tipo_error uma.tipo_error_enum NOT NULL,
    prioridad uma.prioridad_error_enum NOT NULL,
    mensaje TEXT NOT NULL,
    detalles JSONB NOT NULL,
    resuelto BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_resolucion TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_errores_mensaje CHECK (LENGTH(TRIM(mensaje)) > 0),
    CONSTRAINT chk_errores_fecha_resolucion CHECK (fecha_resolucion IS NULL OR fecha_resolucion >= created_at),
    CONSTRAINT chk_errores_resuelto CHECK (resuelto = FALSE OR fecha_resolucion IS NOT NULL)
);

-- Índices
CREATE INDEX idx_errores_importacion ON uma.importacion_errores(importacion_id);
CREATE INDEX idx_errores_registro ON uma.importacion_errores(registro_id);
CREATE INDEX idx_errores_batch ON uma.importacion_errores(batch_id);
CREATE INDEX idx_errores_tipo ON uma.importacion_errores(tipo_error);
CREATE INDEX idx_errores_prioridad ON uma.importacion_errores(prioridad);
CREATE INDEX idx_errores_resuelto ON uma.importacion_errores(resuelto) WHERE resuelto = FALSE;
CREATE INDEX idx_errores_tenant ON uma.importacion_errores(tenant_id);

-- Tabla: importacion_logs (append-only)
CREATE TABLE uma.importacion_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    actor_did VARCHAR(255) NOT NULL,
    accion VARCHAR(255) NOT NULL,
    recurso VARCHAR(255) NOT NULL,
    fecha TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    firma_pqc JSONB NOT NULL,
    ltv_archive_ref VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    
    CONSTRAINT chk_logs_fecha CHECK (fecha <= NOW()),
    CONSTRAINT chk_logs_firma CHECK (firma_pqc ? 'clasica' AND firma_pqc ? 'pqc' AND firma_pqc ? 'timestamp' AND firma_pqc ? 'ltvArchiveRef')
);

-- Índices
CREATE INDEX idx_logs_importacion ON uma.importacion_logs(importacion_id);
CREATE INDEX idx_logs_actor ON uma.importacion_logs(actor_did);
CREATE INDEX idx_logs_fecha ON uma.importacion_logs(fecha DESC);
CREATE INDEX idx_logs_recurso ON uma.importacion_logs(recurso);
CREATE INDEX idx_logs_accion ON uma.importacion_logs(accion);
CREATE INDEX idx_logs_tenant ON uma.importacion_logs(tenant_id);
CREATE INDEX idx_logs_firma ON uma.importacion_logs USING GIN (firma_pqc);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_importacion_logs_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar importacion_logs. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER importacion_logs_no_update
    BEFORE UPDATE ON uma.importacion_logs
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_importacion_logs_update();

CREATE TRIGGER importacion_logs_no_delete
    BEFORE DELETE ON uma.importacion_logs
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_importacion_logs_update();

-- Tabla: importacion_reportes
CREATE TABLE uma.importacion_reportes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    tipo VARCHAR(100) NOT NULL,
    fecha_generacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    contenido JSONB NOT NULL,
    firma_pqc JSONB,
    ltv_archive_ref VARCHAR(255),
    tenant_id UUID NOT NULL,
    
    CONSTRAINT chk_reportes_fecha CHECK (fecha_generacion <= NOW()),
    CONSTRAINT chk_reportes_contenido CHECK (jsonb_typeof(contenido) = 'object'),
    CONSTRAINT chk_reportes_firma CHECK (firma_pqc IS NULL OR (firma_pqc ? 'clasica' AND firma_pqc ? 'pqc')),
    CONSTRAINT chk_reportes_ltv CHECK (firma_pqc IS NULL OR ltv_archive_ref IS NOT NULL)
);

-- Índices
CREATE INDEX idx_reportes_importacion ON uma.importacion_reportes(importacion_id);
CREATE INDEX idx_reportes_tipo ON uma.importacion_reportes(tipo);
CREATE INDEX idx_reportes_fecha ON uma.importacion_reportes(fecha_generacion DESC);
CREATE INDEX idx_reportes_tenant ON uma.importacion_reportes(tenant_id);
CREATE INDEX idx_reportes_contenido ON uma.importacion_reportes USING GIN (contenido);

-- Tabla: mapeo_campos
CREATE TABLE uma.mapeo_campos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT NOT NULL,
    formato_origen uma.formato_archivo_enum NOT NULL,
    mapeos JSONB NOT NULL,
    validaciones JSONB NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_mapeo_nombre CHECK (LENGTH(TRIM(nombre)) > 0),
    CONSTRAINT chk_mapeo_descripcion CHECK (LENGTH(TRIM(descripcion)) > 0),
    CONSTRAINT chk_mapeo_mapeos CHECK (jsonb_typeof(mapeos) = 'object'),
    CONSTRAINT chk_mapeo_validaciones CHECK (jsonb_typeof(validaciones) = 'object'),
    CONSTRAINT uk_mapeo_nombre_tenant UNIQUE (nombre, tenant_id)
);

-- Índices
CREATE INDEX idx_mapeo_formato ON uma.mapeo_campos(formato_origen);
CREATE INDEX idx_mapeo_activo ON uma.mapeo_campos(activo) WHERE activo = TRUE;
CREATE INDEX idx_mapeo_tenant ON uma.mapeo_campos(tenant_id);
CREATE INDEX idx_mapeo_mapeos ON uma.mapeo_campos USING GIN (mapeos);
CREATE INDEX idx_mapeo_validaciones ON uma.mapeo_campos USING GIN (validaciones);

-- Trigger para updated_at
CREATE TRIGGER mapeo_updated_at
    BEFORE UPDATE ON uma.mapeo_campos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Tabla: transformaciones_custom
CREATE TABLE uma.transformaciones_custom (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT NOT NULL,
    script TEXT NOT NULL,
    lenguaje VARCHAR(50) NOT NULL,
    sandbox_config JSONB NOT NULL,
    validado BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_validacion TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_transformacion_nombre CHECK (LENGTH(TRIM(nombre)) > 0),
    CONSTRAINT chk_transformacion_script CHECK (LENGTH(TRIM(script)) > 0),
    CONSTRAINT chk_transformacion_lenguaje CHECK (lenguaje IN ('JavaScript', 'Python')),
    CONSTRAINT chk_transformacion_sandbox CHECK (jsonb_typeof(sandbox_config) = 'object'),
    CONSTRAINT chk_transformacion_fecha CHECK (fecha_validacion IS NULL OR fecha_validacion <= NOW()),
    CONSTRAINT chk_transformacion_validado CHECK (validado = FALSE OR fecha_validacion IS NOT NULL),
    CONSTRAINT uk_transformacion_nombre_tenant UNIQUE (nombre, tenant_id)
);

-- Índices
CREATE INDEX idx_transformacion_lenguaje ON uma.transformaciones_custom(lenguaje);
CREATE INDEX idx_transformacion_validado ON uma.transformaciones_custom(validado) WHERE validado = TRUE;
CREATE INDEX idx_transformacion_tenant ON uma.transformaciones_custom(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER transformacion_updated_at
    BEFORE UPDATE ON uma.transformaciones_custom
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_importaciones_updated_at();

-- Tabla: equinos_importados
CREATE TABLE uma.equinos_importados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    importacion_id UUID NOT NULL REFERENCES uma.importaciones(id) ON DELETE CASCADE,
    registro_id UUID NOT NULL REFERENCES uma.importacion_registros(id) ON DELETE CASCADE,
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    datos_legacy JSONB NOT NULL,
    datos_transformados JSONB NOT NULL,
    identificadores_asignados JSONB NOT NULL,
    regularizacion_pendiente BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_equinos_importados_datos_legacy CHECK (jsonb_typeof(datos_legacy) = 'object'),
    CONSTRAINT chk_equinos_importados_datos_transformados CHECK (jsonb_typeof(datos_transformados) = 'object'),
    CONSTRAINT chk_equinos_importados_ids CHECK (jsonb_typeof(identificadores_asignados) = 'object'),
    CONSTRAINT uk_equinos_importados_equino UNIQUE (equino_id)
);

-- Índices
CREATE INDEX idx_equinos_importados_importacion ON uma.equinos_importados(importacion_id);
CREATE INDEX idx_equinos_importados_registro ON uma.equinos_importados(registro_id);
CREATE INDEX idx_equinos_importados_regularizacion ON uma.equinos_importados(regularizacion_pendiente) WHERE regularizacion_pendiente = TRUE;
CREATE INDEX idx_equinos_importados_tenant ON uma.equinos_importados(tenant_id);
CREATE INDEX idx_equinos_importados_datos_legacy ON uma.equinos_importados USING GIN (datos_legacy);
CREATE INDEX idx_equinos_importados_datos_transformados ON uma.equinos_importados USING GIN (datos_transformados);
CREATE INDEX idx_equinos_importados_ids ON uma.equinos_importados USING GIN (identificadores_asignados);

-- RLS
ALTER TABLE uma.importaciones ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_batches ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_registros ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_errores ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.importacion_reportes ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.mapeo_campos ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.transformaciones_custom ENABLE ROW LEVEL SECURITY;
ALTER TABLE uma.equinos_importados ENABLE ROW LEVEL SECURITY;

CREATE POLICY importaciones_tenant_isolation ON uma.importaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY batches_tenant_isolation ON uma.importacion_batches
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY registros_tenant_isolation ON uma.importacion_registros
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY errores_tenant_isolation ON uma.importacion_errores
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY logs_tenant_isolation ON uma.importacion_logs
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY reportes_tenant_isolation ON uma.importacion_reportes
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY mapeo_tenant_isolation ON uma.mapeo_campos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY transformacion_tenant_isolation ON uma.transformaciones_custom
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY equinos_importados_tenant_isolation ON uma.equinos_importados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.importaciones TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.importacion_batches TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.importacion_registros TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.importacion_errores TO uma_app_role;
GRANT SELECT, INSERT ON uma.importacion_logs TO uma_app_role;
GRANT SELECT, INSERT ON uma.importacion_reportes TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.mapeo_campos TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.transformaciones_custom TO uma_app_role;
GRANT SELECT, INSERT, UPDATE ON uma.equinos_importados TO uma_app_role;

REVOKE DELETE ON uma.importaciones FROM uma_app_role; -- Solo soft delete
REVOKE DELETE ON uma.importacion_logs FROM uma_app_role; -- Append-only
REVOKE DELETE ON uma.importacion_reportes FROM uma_app_role; -- Append-only
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Datos legacy** | 🔴 Crítico | Cifrado AES-256-GCM |
| **Datos transformados** | 🟠 Restringido | Cifrado at rest |
| **Resultados DNA** | 🔴 Crítico | Cifrado AES-256-GCM + ZKP |
| **Certificados** | 🟢 Público | Publication Firewall |
| **Audit trail** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Mapeos de campos** | 🟡 Confidencial | Access control |
| **Scripts custom** | 🟡 Confidencial | Sandbox + access control |
| **Reportes estadísticos** | 🟢 Público | Publication Firewall |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | ArchivoImportacion, RegistroLegacy, EquinoImportado |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | ImportacionLog.firmaPQC, ImportacionReporte.firmaPQC |
| **Hash de integridad** | SHA-512 | ArchivoImportacion.checksum |
| **Audit trail** | KIZUSHI WORM | ImportacionLog |
| **Access control** | RBAC + ABAC + ReBAC | Todas las entidades |
| **Privacy by design** | Cifrado + ZKP | ArchivoImportacion, RegistroLegacy |
| **Sandbox para scripts** | Aislamiento de ejecución | TransformacionCustom |
| **Rate limiting** | Per tenant + endpoint | Todas las APIs |
| **Input validation** | JSON Schema + custom | Todas las entradas |
| **Mass assignment prevention** | DTOs estrictos | Todas las APIs |
| **BOLA prevention** | RLS + tenant validation | Todas las entidades |
| **Optimistic locking** | Version field | Importacion, MapeoCampos, TransformacionCustom |
| **Append-only enforcement** | Triggers en BD | ImportacionLog, ImportacionReporte |
| **Consent tracking** | Granular + versioning | Importacion |
| **Circuit breakers** | Resilience4j | UMA05Integration, UMA04Integration |
| **Fallback graceful** | 3 tipos | FallbackManager |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, Ley 14.346 | EquinoImportado |
| **Ethics compliance** | GDPR Art. 25 | ArchivoImportacion, RegistroLegacy |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Consentimiento granular** | Consent tracking | Importacion |
| **Cifrado de datos legacy** | AES-256-GCM | ArchivoImportacion, RegistroLegacy |
| **Data minimization** | Solo datos necesarios | Todas las entidades |
| **Purpose limitation** | Solo para importación | Todas las entidades |
| **PII encryption** | AES-256-GCM | ArchivoImportacion, RegistroLegacy |
| **PII masking en logs** | Nunca loguear PII sin enmascarar | Logs |
| **Right to be forgotten** | Crypto-shredding | ArchivoImportacion, RegistroLegacy |
| **Right to access** | DSAR support | ImportacionLog |
| **Right to portability** | JSON/PDF export | ImportacionReporte |
| **Data residency** | AR en AR, UE en UE | Todas las entidades |
| **Privacy impact assessment** | DPIA completado | ArchivoImportacion |
| **Consent versioning** | Consentimientos versionados | Importacion |
| **Consent revocable** | Permitir revocación | Importacion |
| **Publication Firewall** | Sanitizar en perfiles públicos | ImportacionReporte |
| **Privacy by default** | Visibilidad default = Privado | Todas las entidades |
| **Legacy data protection** | Protección especial | ArchivoImportacion, RegistroLegacy |

---

## 17. Consideraciones Regulatorias y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC07 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en EquinoImportado | Unit test |
| **UELN Standard** | Formato de UELN | Validación en EquinoImportado | Unit test |
| **SENASA Res. 211/2019** | Notificación de importaciones | Importacion → SENASA | Integration test |
| **Stud Book Standards** | Notificación de importaciones | Importacion → Stud Books | Integration test |
| **GDPR Art. 25** | Privacy by design | Cifrado + audit trail | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Trazabilidad histórica | ImportacionLog | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en identificadores | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en ImportacionLog | Crypto audit |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC | Crypto audit |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Legacy Data)** | Cifrado AES-256-GCM | Privacy audit |
| **Consent** | Consentimiento explícito para importación | Consent tracking |
| **Transparency** | Reporte con información completa | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para importación | Privacy audit |

### 17.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Inicio de importación** | ✅ Sí | Permanente | Auditores |
| **Validación de archivo** | ✅ Sí | Permanente | Auditores |
| **Transformación de datos** | ✅ Sí | Permanente | Auditores |
| **Detección de duplicados** | ✅ Sí | Permanente | Auditores |
| **Asignación de IDs** | ✅ Sí | Permanente | Auditores |
| **Persistencia en BD** | ✅ Sí | Permanente | Auditores |
| **Notificaciones** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Rollbacks** | ✅ Sí | Permanente | Auditores |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 17.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | EquinoImportado |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | EquinoImportado |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | Importacion → SENASA |
| **Stud Book Standards: Notificación** | ✅ Cumplido | Importacion → Stud Books |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | Cifrado + audit trail |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail inmutable |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | ImportacionLog |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en ImportacionLog |
| **RFC 3161: Timestamp** | ✅ Cumplido | Timestamp en firmas PQC |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en identificadores |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Importacion (Aggregate Root)** | `01_Requirements_Specification.md` (UMA-07) Sección 6 |
| **ImportacionBatch (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-040 |
| **ImportacionRegistro (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-009 a RF-013 |
| **ImportacionError (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-015, RF-016 |
| **ImportacionLog (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-052 a RF-055 |
| **ImportacionReporte (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-056 a RF-060 |
| **MapeoCampos (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-018, RF-019 |
| **TransformacionCustom (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-020 |
| **EquinoImportado (Entity)** | `01_Requirements_Specification.md` (UMA-07) RF-032 a RF-038 |
| **ArchivoImportacion (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-001 a RF-008 |
| **FormatoArchivo (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-001 a RF-005 |
| **ProgresoImportacion (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-042, RF-043 |
| **EstadisticasImportacion (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-057 a RF-059 |
| **ConfiguracionImportacion (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-041 |
| **ResultadoValidacion (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-010 a RF-013 |
| **RegistroLegacy (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-009 |
| **RegistroTransformado (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-017 |
| **DuplicadoDetectado (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-025 a RF-031 |
| **ResolucionDuplicado (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-030 |
| **JobImportacion (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-039 |
| **CheckpointImportacion (VO)** | `01_Requirements_Specification.md` (UMA-07) RF-047 a RF-051 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Importacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.importaciones`) |
| **ImportacionBatch** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_batches`) |
| **ImportacionRegistro** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_registros`) |
| **ImportacionError** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_errores`) |
| **ImportacionLog** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_logs`) |
| **ImportacionReporte** | `10_UC_Specific_Data_Model.md` (tabla `uma.importacion_reportes`) |
| **MapeoCampos** | `10_UC_Specific_Data_Model.md` (tabla `uma.mapeo_campos`) |
| **TransformacionCustom** | `10_UC_Specific_Data_Model.md` (tabla `uma.transformaciones_custom`) |
| **EquinoImportado** | `10_UC_Specific_Data_Model.md` (tabla `uma.equinos_importados`) |
| **ArchivoImportacion** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **FormatoArchivo** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **ProgresoImportacion** | `08_Final_Class_Design.md` (implementación) |
| **EstadisticasImportacion** | `08_Final_Class_Design.md` (implementación) |
| **ConfiguracionImportacion** | `08_Final_Class_Design.md` (implementación) |
| **ResultadoValidacion** | `08_Final_Class_Design.md` (implementación) |
| **RegistroLegacy** | `09_Cryptographic_Standards.md` (cifrado) |
| **RegistroTransformado** | `08_Final_Class_Design.md` (implementación) |
| **DuplicadoDetectado** | `10_Privacy_Retention_LegalHold.md` (privacidad) |
| **ResolucionDuplicado** | `08_Final_Class_Design.md` (implementación) |
| **JobImportacion** | `08_Final_Class_Design.md` (implementación) |
| **CheckpointImportacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ImportacionIniciada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionCompletada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionFallida** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionPausada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionReanudada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionCancelada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ImportacionRollback** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **DuplicadoDetectadoEvent** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **IdentificadorAsignado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ProgresoActualizado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **LoteProcesado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ErrorDetectado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Importacion** | RF-001 a RF-091 | RNF-001 a RNF-065 | BR-UMA-154 a BR-UMA-225 | POST/GET/PATCH/DELETE /v1/importaciones/* | Todos | UMA-07-T-* |
| **ImportacionBatch** | RF-039 a RF-046 | RNF-001, RNF-014 | BR-UMA-192 a BR-199 | — | LoteProcesado | UMA-07-T-I-01 |
| **ImportacionRegistro** | RF-009 a RF-013, RF-017, RF-025 a RF-031 | RNF-005, RNF-008, RNF-010 | BR-UMA-162 a BR-UMA-166, BR-UMA-170, BR-UMA-178 a BR-UMA-184 | POST /v1/importaciones/{id}/registros | DuplicadoDetectado, IdentificadorAsignado | UMA-07-T-I-02 |
| **ImportacionError** | RF-015, RF-016, RF-052 a RF-055 | RNF-001, RNF-062 | BR-UMA-167 a BR-UMA-169, BR-UMA-205 a BR-208 | GET /v1/importaciones/{id}/errores | ErrorDetectado | UMA-07-T-I-03 |
| **ImportacionLog** | RF-052 a RF-055, RF-067 a RF-072 | RNF-041, RNF-062 | BR-UMA-205 a BR-UMA-213, BR-UMA-220 a BR-UMA-225 | GET /v1/importaciones/{id}/logs | — | UMA-07-T-I-04 |
| **ImportacionReporte** | RF-056 a RF-060 | RNF-001, RNF-062, RNF-063 | BR-UMA-209 a BR-UMA-213 | GET /v1/importaciones/{id}/reporte | ImportacionCompletada | UMA-07-T-I-05 |
| **MapeoCampos** | RF-018, RF-019 | RNF-031 | BR-UMA-171, BR-UMA-172 | POST/GET/PATCH /v1/importaciones/mapeo | — | UMA-07-T-U-01 |
| **TransformacionCustom** | RF-020 | RNF-031, RNF-036 | BR-UMA-173 | POST/GET/PATCH /v1/importaciones/transformaciones | — | UMA-07-T-U-02 |
| **EquinoImportado** | RF-032 a RF-038, RF-061 a RF-066 | RNF-008, RNF-010 | BR-UMA-185 a BR-UMA-191, BR-UMA-214 a BR-UMA-219 | POST /v1/importaciones/{id}/equinos | IdentificadorAsignado | UMA-07-T-I-06 |
| **ArchivoImportacion** | RF-001 a RF-008 | RNF-031, RNF-036 | BR-UMA-154 a BR-UMA-161 | POST /v1/importaciones/archivo | — | UMA-07-T-U-03 |
| **FormatoArchivo** | RF-001 a RF-005 | RNF-031 | BR-UMA-154 a BR-UMA-158 | POST /v1/importaciones/archivo | — | UMA-07-T-U-04 |
| **ProgresoImportacion** | RF-042, RF-043 | RNF-001 | BR-UMA-195, BR-UMA-196 | GET /v1/importaciones/{id}/progreso | ProgresoActualizado | UMA-07-T-I-07 |
| **EstadisticasImportacion** | RF-057 a RF-059 | RNF-001 | BR-UMA-210 a BR-UMA-212 | GET /v1/importaciones/{id}/estadisticas | — | UMA-07-T-I-08 |
| **ConfiguracionImportacion** | RF-041 | RNF-031 | BR-UMA-194 | POST/GET/PATCH /v1/importaciones/configuracion | — | UMA-07-T-U-05 |
| **ResultadoValidacion** | RF-010 a RF-013 | RNF-031 | BR-UMA-163 a BR-UMA-166 | POST /v1/importaciones/{id}/validar | — | UMA-07-T-U-06 |
| **RegistroLegacy** | RF-009 | RNF-036 | BR-UMA-162 | POST /v1/importaciones/archivo | — | UMA-07-T-U-07 |
| **RegistroTransformado** | RF-017 | RNF-005 | BR-UMA-170 | POST /v1/importaciones/{id}/transformar | — | UMA-07-T-U-08 |
| **DuplicadoDetectado** | RF-025 a RF-031 | RNF-008, RNF-010 | BR-UMA-178 a BR-UMA-184 | POST /v1/importaciones/{id}/duplicados | DuplicadoDetectadoEvent | UMA-07-T-I-09 |
| **ResolucionDuplicado** | RF-030 | RNF-008 | BR-UMA-183 | POST /v1/importaciones/{id}/duplicados/resolver | — | UMA-07-T-I-10 |
| **JobImportacion** | RF-039 | RNF-001, RNF-019 | BR-UMA-192 | POST /v1/importaciones/{id}/jobs | — | UMA-07-T-I-11 |
| **CheckpointImportacion** | RF-047 a RF-051 | RNF-014 | BR-UMA-200 a BR-UMA-204 | POST /v1/importaciones/{id}/checkpoints | — | UMA-07-T-I-12 |
| **AuditEntry** | RF-067 a RF-072 | RNF-041, RNF-062 | BR-UMA-220 a BR-UMA-225 | GET /v1/importaciones/{id}/audit-trail | — | UMA-07-T-I-13 |
| **FirmaHibrida** | RF-075 | RNF-062, RNF-063 | BR-UMA-135 | POST /v1/importaciones/{id}/sell | EventSealed | UMA-07-T-I-14 |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC07-001: Importacion como Aggregate Root con Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC07 requiere procesamiento asíncrono de miles/millones de registros con dashboard de progreso en tiempo real.
- **Decisión**: Modelar Importacion como aggregate root con procesamiento asíncrono vía jobs en cola.
- **Consecuencias**:
  - ✅ Soporte para grandes volúmenes
  - ✅ No bloquea al usuario
  - ✅ Progreso visible
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de estados (iniciado, en progreso, completado, fallido)
  - ⚠️ Necesita mecanismo de cancelación

### 19.2. ADR-DM-UC07-002: ImportacionBatch como Entity para Procesamiento por Lotes

- **Estado**: ✅ Accepted
- **Contexto:** Procesar miles/millones de registros de una vez puede causar problemas de memoria y performance.
- **Decisión**: Modelar ImportacionBatch como entity para dividir la importación en lotes manejables.
- **Consecuencias**:
  - ✅ Control de uso de memoria
  - ✅ Mejor performance
  - ✅ Progreso incremental
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de lotes fallidos
  - ⚠️ Necesita checkpointing para recovery

### 19.3. ADR-DM-UC07-003: ImportacionRegistro como Entity para Registro Individual

- **Estado**: ✅ Accepted
- **Contexto:** Cada registro importado requiere trazabilidad individual con estado, datos legacy, datos transformados, validación, duplicados y resolución.
- **Decisión**: Modelar ImportacionRegistro como entity con todos los atributos necesarios para trazabilidad completa.
- **Consecuencias**:
  - ✅ Trazabilidad individual de cada registro
  - ✅ Estados claros de procesamiento
  - ✅ Manejo de duplicados y resolución
  - ⚠️ Mayor storage requerido
  - ⚠️ Queries más complejas
  - ⚠️ Necesita índices optimizados

### 19.4. ADR-DM-UC07-004: ImportacionError como Entity Separada

- **Estado**: ✅ Accepted
- **Contexto:** Los errores de importación pueden estar asociados a registros, lotes o la importación completa, y requieren trazabilidad individual.
- **Decisión**: Modelar ImportacionError como entity separada con tipo, prioridad, mensaje y detalles.
- **Consecuencias**:
  - ✅ Separación clara de errores
  - ✅ Fácil consulta y análisis
  - ✅ Audit trail específico
  - ⚠️ Mayor storage requerido
  - ⚠️ Queries más complejas
  - ⚠️ Necesita índices optimizados

### 19.5. ADR-DM-UC07-005: ImportacionLog como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Todas las operaciones de importación deben ser auditables e inmutables para compliance regulatorio y ético.
- **Decisión**: Modelar ImportacionLog como entity append-only con firma PQC + LTV en KIZUSHI WORM.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 19.6. ADR-DM-UC07-006: ImportacionReporte como Entity con Validez Legal

- **Estado**: ✅ Accepted
- **Contexto:** Los reportes estadísticos de importación deben tener validez legal para trámites oficiales.
- **Decisión**: Modelar ImportacionReporte como entity con firma PQC + LTV, almacenado en KIZUSHI WORM con validez de 20+ años.
- **Consecuencias**:
  - ✅ Validez legal del reporte
  - ✅ Inmutabilidad del reporte
  - ✅ Validez a largo plazo (20+ años)
  - ⚠️ Complejidad de PQC + LTV
  - ⚠️ Costo de storage WORM
  - ⚠️ Requiere TSA confiable

### 19.7. ADR-DM-UC07-007: MapeoCampos como Entity Reutilizable

- **Estado**: ✅ Accepted
- **Contexto:** Los mapeos de campos pueden reutilizarse entre múltiples importaciones del mismo formato.
- **Decisión**: Modelar MapeoCampos como entity reutilizable con versionado.
- **Consecuencias**:
  - ✅ Reutilización de mapeos
  - ✅ Reducción de trabajo manual
  - ✅ Versionado de mapeos
  - ⚠️ Requiere gestión de versiones
  - ⚠️ Posible conflicto entre versiones
  - ⚠️ Necesita documentación clara

### 19.8. ADR-DM-UC07-008: TransformacionCustom como Entity con Sandbox

- **Estado**: ✅ Accepted
- **Contexto:** Algunos datos legacy requieren transformación custom que no puede expresarse con mapeo simple.
- **Decisión**: Modelar TransformacionCustom como entity con script ejecutado en sandbox seguro.
- **Consecuencias**:
  - ✅ Flexibilidad para casos complejos
  - ✅ Reutilización de scripts
  - ✅ Automatización de transformaciones
  - ⚠️ Requiere sandbox seguro
  - ⚠️ Riesgo de seguridad en scripts
  - ⚠️ Necesita validación de scripts

### 19.9. ADR-DM-UC07-009: EquinoImportado como Entity con Regularización Posterior

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos importados pueden requerir regularización posterior (UMA-03) para completar su información.
- **Decisión**: Modelar EquinoImportado como entity con flag de regularización pendiente.
- **Consecuencias**:
  - ✅ Trazabilidad de equinos importados
  - ✅ Regularización posterior facilitada
  - ✅ Integración con UMA-03
  - ⚠️ Requiere proceso de regularización
  - ⚠️ Posible inconsistencia temporal
  - ⚠️ Necesita monitoreo de regularización

### 19.10. ADR-DM-UC07-010: ArchivoImportacion como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Los archivos legacy pueden contener información sensible que requiere protección especial.
- **Decisión**: Modelar ArchivoImportacion como VO con cifrado AES-256-GCM y checksum SHA-512 para integridad.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Integridad verificada
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC07-001** | Datos legacy en formatos no documentados | 4 | 4 | 16 | Data profiling + ingeniería inversa + parsers custom | Data Architect |
| **RISK-DM-UC07-002** | Datos legacy inconsistentes | 4 | 3 | 12 | Validación exhaustiva + resolución asistida | QA Lead |
| **RISK-DM-UC07-003** | Volumen de datos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-DM-UC07-004** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC07-005** | Stud books APIs no disponibles | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-DM-UC07-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC07-007** | UMA-05 no detecta todos los duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-DM-UC07-008** | UMA-04 no asigna IDs correctamente | 2 | 4 | 8 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-DM-UC07-009** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-DM-UC07-010** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-DM-UC07-011** | Mapeo de campos incorrecto | 3 | 3 | 9 | Validación de mapeo + preview + dry-run | QA Lead |
| **RISK-DM-UC07-012** | Scripts custom de transformación maliciosos | 2 | 4 | 8 | Sandbox seguro + validación de scripts | Security Lead |
| **RISK-DM-UC07-013** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-DM-UC07-014** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-DM-UC07-015** | Consentimiento de propietarios no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-07) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-07) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06) | Integración bidireccional |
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
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design |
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
| **Encryption** | OpenSSL, AWS KMS | Cifrado de datos legacy |
| **Documentation** | Markdown, Git | Versionado |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Importacion con procesamiento asíncrono), 9 entidades (ImportacionBatch, ImportacionRegistro, ImportacionError, ImportacionLog, ImportacionReporte, MapeoCampos, TransformacionCustom, EquinoImportado), 12 value objects (ArchivoImportacion, FormatoArchivo, ProgresoImportacion, EstadisticasImportacion, ConfiguracionImportacion, ResultadoValidacion, RegistroLegacy, RegistroTransformado, DuplicadoDetectado, ResolucionDuplicado, JobImportacion, CheckpointImportacion), 8 enumeraciones, 12 domain events, 3 repository interfaces, 3 factories, 4 specifications, 22 relaciones, 20 invariantes, 25 reglas de negocio, 8 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias/éticas, trazabilidad completa, 10 ADRs y 15 riesgos |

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
- **Anexo T:** Lista de Formatos Legacy Soportados
- **Anexo U:** Templates de Mapeo de Campos Predefinidos
- **Anexo V:** Ejemplos de Transformación Custom
- **Anexo W:** Procedimiento de Resolución Asistida de Duplicados
- **Anexo X:** Procedimiento de Rollback Transaccional
- **Anexo Y:** Procedimiento de Recuperación ante Fallos
- **Anexo Z:** Procedimiento de Notificación Diferida

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-07. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>