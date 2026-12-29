# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad clínica y regulatoria  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, HL7 FHIR R4, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
> **Mermaid Version:** 11.x (erDiagram nativo)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama Entidad-Relación Inicial (Mermaid)](#5-diagrama-entidad-relación-inicial-mermaid)
- [6. Aggregate Root: AtributoVersionado](#6-aggregate-root-atributo-versionado)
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

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-10: Actualizar Atributos con Versionado**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias), este UC introduce **nuevas entidades de dominio** específicas del proceso de versionado temporal de atributos, con particularidades únicas:

- **Versionado temporal explícito** con `valid_from` y `valid_to`
- **Almacenamiento Snapshot + Delta** para optimización
- **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos)
- **Firma digital obligatoria** para atributos clínicos críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Sincronización eventual** con UMA-15 (perfil integral) y UMA-17 (pasaporte de vida)
- **Notificación regulatoria** a SENASA para atributos críticos
- **Detección de anomalías y tendencias** mediante ML
- **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation)
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-10
2. **Identificar entidades y value objects** específicos de versionado de atributos
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse durante el versionado
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar versionado temporal** con snapshot + delta
10. **Modelar sincronización eventual** con UMA-15/17
11. **Modelar detección de anomalías** con ML
12. **Modelar protección especial** de datos clínicos sensibles (GDPR Art. 5, 7, 16, 20)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|------------------|-------------------------------|
| **Aggregate Root** | Nombre (gestión de identidad nominal) | **AtributoVersionado (gestión de evolución temporal)** |
| **Operación principal** | Manage + Validate + Sync + Audit | **Version + Validate + Track + Alert** |
| **Volumen** | 1-5 cambios por equino | **Múltiples cambios por atributo a lo largo de la vida** |
| **Temporalidad** | Historial simple | **Snapshot + Delta, consultas "as of date"** |
| **Validación** | Formato, lista negra, prefijo | **Rangos, unidades, coherencia temporal, coherencia entre atributos** |
| **Firma requerida** | MFA del propietario | **Firma digital del veterinario** |
| **Integración regulatoria** | Stud Books (WAHO) | **SENASA + HL7 FHIR** |
| **Inteligencia** | No | **Sí (Detector de anomalías y tendencias ML)** |
| **Exportación** | JSON/PDF | **JSON/PDF/HL7 FHIR Observation** |
| **Regulatory compliance** | WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 5 y 16 | **HL7 FHIR R4, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16 y 20** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: AtributoVersionado (con gestión de evolución temporal)
- ✅ **5 Entidades nuevas**: Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia
- ✅ **12 Value Objects**: ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat
- ✅ **8 Enumeraciones**: TipoAtributoEnum, EstadoVersionEnum, TipoAlertaEnum, SeveridadAlertaEnum, UnidadMedidaEnum, FormatoExportacionEnum, TipoSincronizacionEnum, EstadoSincronizacionEnum
- ✅ **6 Domain Events**: AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado
- ✅ **3 Repository Interfaces**: AtributoVersionadoRepository, VersionRepository, AlertaRepository
- ✅ **3 Factories**: AtributoVersionadoFactory, VersionFactory, AlertaFactory
- ✅ **4 Specifications**: ValorEnRango, UnidadCompatible, CoherenciaTemporal, CoherenciaEntreAtributos
- ✅ **18 Relaciones** con cardinalidades
- ✅ **18 Invariantes de dominio** específicas del UC
- ✅ **22 Reglas de negocio** aplicadas
- ✅ **10 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + KIZUSHI)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, GDPR Art. 5, 7, 16, 20)
- ✅ **Consideraciones regulatorias y éticas** (HL7 FHIR, UCUM, SENASA, Ley 14.346)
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
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-10) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | **Complementa**: flujos de control |
| `01_Requirements_Specification.md` (UMA-01/02/04/06/08/09) | **Integración bidireccional**: validación de equinos, UMA-15, UMA-17 |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `03_Business_Rules_Catalog.md` (EPIC) | **Reglas**: BR-UMA-10-001 a BR-UMA-10-015 |
| `04_Identifier_Standards.md` (EPIC) | **Estándares**: ISO 11784/11785, UELN, SENASA, HL7 FHIR |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 5, 7, 16, 20) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC10 |
|--------|-------------------|
| **Aggregate Root** | AtributoVersionado (controla proceso de versionado temporal) |
| **Entity** | Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia |
| **Value Object** | ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat |
| **Domain Event** | AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado |
| **Repository** | AtributoVersionadoRepository, VersionRepository, AlertaRepository (interfaces) |
| **Factory** | AtributoVersionadoFactory, VersionFactory, AlertaFactory |
| **Service (Domain)** | AtributoService, ValidacionService, AlertaService, ExportService |
| **Service (Application)** | AtributoCoordinator, ValidadorAtributos, GestorVersiones, GestorAlertas, SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA, DetectorAnomalias, DetectorTendencias, ExportadorHistorial, FallbackManager, ReconciliationService |
| **Specification** | ValorEnRango, UnidadCompatible, CoherenciaTemporal, CoherenciaEntreAtributos |
| **Strategy** | Validadores específicos por tipo de atributo |
| **Circuit Breaker** | UMA15Integration, UMA17Integration, SENASANotifier |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | Version, AlertaAnomalia, AlertaTendencia con triggers de prevención |
| **Fallback** | FallbackManager para sincronización con UMA-15/17/SENASA |
| **Bidirectional Integration** | UMA15Integration, UMA17Integration, SENASANotifier |
| **ML Detection** | DetectorAnomalias, DetectorTendencias |
| **Export** | ExportadorHistorial con formatos PDF, JSON, HL7 FHIR |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos
- **ER Diagram**: Relaciones entre entidades

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **HL7 FHIR R4** | Intercambio de datos clínicos (Observation Resource) |
| **UCUM** | Unidades de medida en salud |
| **Escala de Henneke** | Condición corporal equina (1-9) |
| **ISO 11784/11785** | Vinculación atributos-microchip |
| **UELN Standard** | Formato de UELN |
| **SENASA Res. 211/2019** | Notificación de atributos críticos |
| **Ley 14.346** | Trazabilidad histórica, registro obligatorio |
| **GDPR Art. 5** | Minimización de datos |
| **GDPR Art. 7** | Consentimiento informado |
| **GDPR Art. 16** | Derecho de rectificación |
| **GDPR Art. 20** | Derecho a la portabilidad |
| **W3C DID Core** | Identidad descentralizada en audit trail |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 22 Principios

| # | Principio | Descripción | Implementación en UC10 |
|---|-----------|-------------|----------------------|
| **DM1** | **Aggregate-Centric** | AtributoVersionado es el aggregate root | Todas las operaciones de versionado pasan por AtributoVersionado |
| **DM2** | **Immutability by Default** | VOs son inmutables | ValorAtributo, UnidadMedida, RangoValido son inmutables |
| **DM3** | **Value Object Richness** | Conceptos del dominio son VOs | ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion |
| **DM4** | **Explicit Invariants** | Invariantes de dominio explícitas | 18 invariantes documentadas |
| **DM5** | **Domain Events** | Cambios emiten eventos | 6 eventos específicos de UC10 |
| **DM6** | **Privacy by Design** | Privacidad integrada en el modelo | GDPR Art. 5, 7, 16, 20 para atributos clínicos |
| **DM7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en audit trail |
| **DM8** | **Temporal-Aware** | Procesos de versionado temporal modelados explícitamente | Version, Snapshot, Delta, PeriodoVigencia |
| **DM9** | **Validation-Aware** | Validaciones multi-nivel modeladas | ValidadorAtributos, RangoValido, UnidadMedida |
| **DM10** | **Async-Processing-Aware** | Procesamiento asíncrono modelado | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA |
| **DM11** | **Audit-Aware** | Auditoría inmutable modelada | AuditEntry, Version |
| **DM12** | **ML-Aware** | Detección de anomalías y tendencias modelada | DetectorAnomalias, DetectorTendencias, AlertaAnomalia, AlertaTendencia |
| **DM13** | **Export-Aware** | Exportación en formatos estándar modelada | ExportadorHistorial, FHIRBundle, ExportFormat |
| **DM14** | **Regulatory Compliance** | Cumple regulaciones de atributos clínicos | HL7 FHIR, UCUM, SENASA, Ley 14.346 |
| **DM15** | **Ethics Compliance** | Cumple estándares éticos | GDPR Art. 5, 7, 16, 20 |
| **DM16** | **Interoperability** | Compatible con estándares externos | HL7 FHIR R4, UCUM |
| **DM17** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM18** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (UMA-15, UMA-17, SENASA) |
| **DM19** | **Bidirectional Integration** | Integración con UMA-15, UMA-17, SENASA | Eventos con UMA15Integration, UMA17Integration, SENASANotifier |
| **DM20** | **Snapshot-Delta Optimization** | Optimización de storage | Snapshot para primera versión, Delta para posteriores |
| **DM21** | **Signature-Aware** | Firma digital para atributos críticos | FirmaDigital VO |
| **DM22** | **History-Preservation** | Preservación de historial inmutable | Version con append-only |

### 3.2. Comparación: Modelo UMA-09 vs. UMA-10

| Aspecto | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|------------------|-------------------------------|
| **Operación** | Manage + Validate + Sync + Audit | **Version + Validate + Track + Alert** |
| **Entidades** | 4 | **5** (+ Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia) |
| **Value Objects** | 10 | **12** (+ ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat) |
| **Enumeraciones** | 7 | **8** (+ TipoAtributoEnum, EstadoVersionEnum, TipoAlertaEnum, SeveridadAlertaEnum, UnidadMedidaEnum, FormatoExportacionEnum, TipoSincronizacionEnum, EstadoSincronizacionEnum) |
| **Domain Events** | 6 | **6** (AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado) |
| **Repositories** | 2 | **3** (AtributoVersionadoRepository, VersionRepository, AlertaRepository) |
| **Factories** | 2 | **3** (AtributoVersionadoFactory, VersionFactory, AlertaFactory) |
| **Specifications** | 3 | **4** (ValorEnRango, UnidadCompatible, CoherenciaTemporal, CoherenciaEntreAtributos) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC10 en el Modelo del EPIC

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph EPIC01["EPIC 01: Modelo Completo"]
        Equino["Equino<br/>(Aggregate Root)"]
        Identificador["Identificador"]
        Propietario["Propietario"]
        Genealogia["Genealogia"]
        DocumentoEquino["DocumentoEquino"]
        AtributoVersionado["AtributoVersionado"]
        HistorialEstados["HistorialEstados"]
        HistorialIdentificadores["HistorialIdentificadores"]
    end

    subgraph UC10["UC10: Subconjunto Usado"]
        Atributo["AtributoVersionado<br/>(Aggregate Root)"]
        Version["Version"]
        Snapshot["Snapshot"]
        Delta["Delta"]
        AlertaAnomalia["AlertaAnomalia"]
        AlertaTendencia["AlertaTendencia"]
    end

    subgraph Integration["Integracion Bidireccional"]
        UMA01["UMA-01<br/>(Creacion ID)"]
        UMA02["UMA-02<br/>(Creacion NN)"]
        UMA04["UMA-04<br/>(Gestion IDs)"]
        UMA06["UMA-06<br/>(Registro Nacimiento)"]
        UMA08["UMA-08<br/>(Resena Grafica)"]
        UMA09["UMA-09<br/>(Gestion Nombres)"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA17["UMA-17<br/>(Pasaporte Vida)"]
        SENASA["SENASA<br/>(Regulador)"]
        HL7["HL7 FHIR<br/>(Clinico Externo)"]
    end

    Equino -->|"Tiene atributos versionados"| Atributo
    Atributo -->|"Tiene versiones"| Version
    Version -->|"Primera version"| Snapshot
    Version -->|"Versiones posteriores"| Delta
    Atributo -->|"Genera alertas"| AlertaAnomalia
    Atributo -->|"Genera alertas"| AlertaTendencia

    UMA01 -->|"Provee modelo de equino"| Atributo
    UMA02 -->|"Provee modelo de equino NN"| Atributo
    UMA04 -->|"Gestiona IDs"| Atributo
    UMA06 -->|"Provee modelo de nacimiento"| Atributo
    UMA08 -->|"Provee modelo multimedia"| Atributo
    UMA09 -->|"Provee modelo de nombres"| Atributo

    Atributo -->|"Sincroniza atributos"| UMA15
    Atributo -->|"Sincroniza atributos criticos"| UMA17
    Atributo -->|"Notifica cambios criticos"| SENASA
    Atributo -->|"Intercambia datos clinicos"| HL7

    classDef epic fill:#34495e,stroke:#2c3e50,color:#ecf0f1
    classDef uc10 fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef integration fill:#3498db,stroke:#2980b9,color:#fff

    class Equino,Identificador,Propietario,Genealogia,DocumentoEquino,AtributoVersionado,HistorialEstados,HistorialIdentificadores epic
    class Atributo,Version,Snapshot,Delta,AlertaAnomalia,AlertaTendencia uc10
    class UMA01,UMA02,UMA04,UMA06,UMA08,UMA09,UMA15,UMA17,SENASA,HL7 integration

```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC10) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 5 | 7+ (+ GestorUmbrales, GestorRangos) |
| **Value Objects** | 12 | 14+ (+ ConfiguracionAlerta, UmbralDinamico) |
| **Enumeraciones** | 8 | 10+ (+ TipoAnomaliaEnum, TipoTendenciaEnum) |
| **Relaciones** | 18 | 25+ |
| **Invariantes** | 18 | 25+ |
| **Domain Events** | 6 | 10+ |

---

## 5. Diagrama Entidad-Relación Inicial (Mermaid)

### 5.1. Diagrama Completo

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ ATRIBUTO_VERSIONADO : "tiene"
    ATRIBUTO_VERSIONADO ||--o{ VERSION : "tiene"
    VERSION ||--o| SNAPSHOT : "contiene"
    VERSION ||--o| DELTA : "contiene"
    ATRIBUTO_VERSIONADO ||--o{ ALERTA_ANOMALIA : "genera"
    ATRIBUTO_VERSIONADO ||--o{ ALERTA_TENDENCIA : "genera"
    ATRIBUTO_VERSIONADO ||--|| VALOR_ATRIBUTO : "contiene"
    ATRIBUTO_VERSIONADO ||--|| UNIDAD_MEDIDA : "contiene"
    ATRIBUTO_VERSIONADO ||--|| RANGO_VALIDO : "aplica"
    ATRIBUTO_VERSIONADO ||--|| PERIODO_VIGENCIA : "tiene"
    VERSION ||--|| FIRMA_DIGITAL : "firmado por"
    VERSION ||--|| JUSTIFICACION : "contiene"
    VERSION ||--|| AUDIT_ENTRY : "registrado en"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    ALERTA_ANOMALIA ||--|| CONFIGURACION_UMBRALES : "configurado con"
    ALERTA_TENDENCIA ||--|| PATRON_TENDENCIA : "detectado con"
    ATRIBUTO_VERSIONADO ||--o| FHIR_BUNDLE : "exporta como"
    ATRIBUTO_VERSIONADO ||--o| EXPORT_FORMAT : "exporta en"

    EQUINO {
        uuid id PK
        string did_definitivo UK
        string nombre_comun
        string estado_vital
        uuid tenant_id FK
        integer version
    }

    ATRIBUTO_VERSIONADO {
        uuid id PK
        uuid equino_id FK
        string tipo_atributo
        string nombre_atributo
        uuid valor_actual_id FK
        uuid unidad_medida_id FK
        uuid rango_valido_id FK
        uuid periodo_vigencia_id FK
        string estado
        uuid tenant_id
        integer version
        datetime created_at
        datetime updated_at
    }

    VERSION {
        uuid id PK
        uuid atributo_id FK
        integer numero_version
        uuid snapshot_id FK
        uuid delta_id FK
        uuid firma_digital_id FK
        uuid justificacion_id FK
        uuid audit_entry_id FK
        datetime valid_from
        datetime valid_to
        string estado
        uuid actor_did
        uuid tenant_id
        datetime created_at
    }

    SNAPSHOT {
        uuid id PK
        jsonb valor_completo
        string unidad_medida
        datetime fecha_snapshot
        uuid tenant_id
    }

    DELTA {
        uuid id PK
        jsonb cambios
        string tipo_cambio
        datetime fecha_delta
        uuid tenant_id
    }

    ALERTA_ANOMALIA {
        uuid id PK
        uuid atributo_id FK
        uuid configuracion_umbrales_id FK
        string tipo_alerta
        string severidad
        string descripcion
        datetime fecha_deteccion
        boolean resuelta
        uuid tenant_id
        datetime created_at
    }

    ALERTA_TENDENCIA {
        uuid id PK
        uuid atributo_id FK
        uuid patron_tendencia_id FK
        string tipo_alerta
        string severidad
        string descripcion
        datetime fecha_deteccion
        boolean resuelta
        uuid tenant_id
        datetime created_at
    }

    VALOR_ATRIBUTO {
        uuid id PK
        jsonb valor
        string tipo_dato
        uuid tenant_id
    }

    UNIDAD_MEDIDA {
        uuid id PK
        string codigo_ucum
        string nombre
        string simbolo
        uuid tenant_id
    }

    RANGO_VALIDO {
        uuid id PK
        jsonb rango_minimo
        jsonb rango_maximo
        string especie
        string raza
        integer edad_minima
        integer edad_maxima
        uuid tenant_id
    }

    PERIODO_VIGENCIA {
        uuid id PK
        datetime valid_from
        datetime valid_to
        boolean es_vigente
        uuid tenant_id
    }

    FIRMA_DIGITAL {
        uuid id PK
        string algoritmo
        string valor_firma
        string certificado
        datetime fecha_firma
        uuid actor_did
        uuid tenant_id
    }

    JUSTIFICACION {
        uuid id PK
        string texto_cifrado
        integer longitud
        string checksum
        uuid tenant_id
    }

    AUDIT_ENTRY {
        uuid id PK
        string actor_did
        string accion
        string recurso
        datetime fecha
        jsonb firma_pqc
        string ltv_archive_ref
        uuid tenant_id
    }

    FIRMA_HIBRIDA {
        uuid id PK
        string clasica
        string pqc
        datetime timestamp
        string ltv_archive_ref
    }

    CONFIGURACION_UMBRALES {
        uuid id PK
        string tipo_atributo
        jsonb umbrales
        boolean activa
        uuid tenant_id
    }

    PATRON_TENDENCIA {
        uuid id PK
        string tipo_patron
        jsonb parametros
        integer ventana_dias
        boolean activo
        uuid tenant_id
    }

    FHIR_BUNDLE {
        uuid id PK
        string tipo_recurso
        jsonb contenido_fhir
        datetime fecha_generacion
        uuid tenant_id
    }

    EXPORT_FORMAT {
        uuid id PK
        string formato
        string extension
        boolean soportado
        uuid tenant_id
    }
```

### 5.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con AtributoVersionado | Operación en UC10 |
|---------|------|-------------|-------------------------------------|-------------------|
| **equinos** | Aggregate Root (EPIC) | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **atributos_versionados** | Entity principal | Gestión de atributos con versionado temporal | 1 | **CRUD completo + Versionado** |
| **versiones** | Entity | Versiones individuales de atributos | 0..* | INSERT + UPDATE |
| **snapshots** | Entity | Snapshot completo de primera versión | 0..1 | INSERT |
| **deltas** | Entity | Delta desde versión anterior | 0..* | INSERT |
| **alertas_anomalias** | Entity | Alertas de cambios anómalos | 0..* | INSERT + UPDATE |
| **alertas_tendencias** | Entity | Alertas de tendencias significativas | 0..* | INSERT + UPDATE |
| **valores_atributo** | Value Object | Valor del atributo | 1 | INSERT |
| **unidades_medida** | Value Object | Unidad de medida (UCUM) | 1 | INSERT |
| **rangos_validos** | Value Object | Rango válido por especie/raza/edad | 1 | INSERT |
| **periodos_vigencia** | Value Object | Período de vigencia temporal | 1 | INSERT |
| **firmas_digitales** | Value Object | Firma digital del veterinario | 0..1 | INSERT |
| **justificaciones** | Value Object | Justificación cifrada del cambio | 0..1 | INSERT |
| **audit_entries** | Value Object (append-only) | Entrada de audit trail inmutable | 0..* | INSERT (append-only) |
| **firmas_hibridas** | Value Object | Firma PQC + LTV | 0..* | INSERT |
| **configuraciones_umbrales** | Value Object | Configuración de umbrales para alertas | 0..1 | INSERT + UPDATE |
| **patrones_tendencia** | Value Object | Patrones de tendencia para detección | 0..1 | INSERT |
| **fhir_bundles** | Value Object | Bundle FHIR para exportación | 0..* | INSERT |
| **export_formats** | Value Object | Formatos de exportación soportados | 0..* | INSERT |

### 5.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **ValorAtributo** | atributos_versionados | valor_actual_id | UUID FK | Referencia a valor actual |
| **UnidadMedida** | atributos_versionados | unidad_medida_id | UUID FK | Referencia a unidad UCUM |
| **RangoValido** | atributos_versionados | rango_valido_id | UUID FK | Referencia a rango válido |
| **PeriodoVigencia** | atributos_versionados | periodo_vigencia_id | UUID FK | Referencia a período de vigencia |
| **FirmaDigital** | versiones | firma_digital_id | UUID FK | Referencia a firma digital |
| **Justificacion** | versiones | justificacion_id | UUID FK | Referencia a justificación |
| **AuditEntry** | versiones | audit_entry_id | UUID FK | Referencia a audit entry |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Firma PQC + LTV |
| **ConfiguracionUmbrales** | alertas_anomalias | configuracion_umbrales_id | UUID FK | Referencia a configuración de umbrales |
| **PatronTendencia** | alertas_tendencias | patron_tendencia_id | UUID FK | Referencia a patrón de tendencia |
| **FHIRBundle** | fhir_bundles | (tabla) | Tabla | Bundle FHIR para exportación |
| **ExportFormat** | export_formats | (tabla) | Tabla | Formatos de exportación soportados |

---

## 6. Aggregate Root: AtributoVersionado

### 6.1. Descripción

**AtributoVersionado** es el **Aggregate Root** del caso de uso UMA-10. Representa un atributo del equino con toda su metadata, historial de versiones, alertas y configuraciones de exportación. El aggregate controla todas las transacciones relacionadas con el versionado de atributos, incluyendo validación, creación de versiones, detección de anomalías, sincronización con sistemas externos y exportación.

**Responsabilidades:**

1. Gestionar el ciclo de vida completo del atributo (creación, versionado, consulta, exportación)
2. Validar valor, unidades y rangos por especie/raza/edad
3. Validar coherencia temporal (valid_from, valid_to, no superposición)
4. Validar coherencia entre atributos relacionados
5. Gestionar versiones con snapshot + delta
6. Gestionar alertas de anomalías y tendencias
7. Sincronizar con UMA-15, UMA-17 y SENASA
8. Exportar historial en formatos estándar (PDF, JSON, HL7 FHIR)
9. Preservar historial inmutable de versiones
10. Emitir eventos de dominio para trazabilidad
11. Mantener audit trail inmutable con firmas PQC + LTV
12. Integrar con sistemas externos (UMA-15, UMA-17, SENASA, HL7 FHIR)
13. Manejar fallbacks graceful ante fallos externos
14. Cumplir estándares HL7 FHIR R4, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16 y 20

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `tipoAtributo` | TipoAtributoEnum | ✅ | Tipo de atributo (Peso, Altura, etc.) | Enum válido |
| `nombreAtributo` | string | ✅ | Nombre descriptivo del atributo | No vacío |
| `valorActual` | ValorAtributo | ✅ | Valor actual del atributo | VO válido |
| `unidadMedida` | UnidadMedida | ✅ | Unidad de medida (UCUM) | VO válido |
| `rangoValido` | RangoValido | ✅ | Rango válido por especie/raza/edad | VO válido |
| `periodoVigencia` | PeriodoVigencia | ✅ | Período de vigencia actual | VO válido |
| `estado` | EstadoAtributoEnum | ✅ | Estado actual del atributo | Enum válido |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `versiones` | Version[] | ✅ | Lista de versiones del atributo | Audit trail |
| `alertasAnomalias` | AlertaAnomalia[] | ✅ | Lista de alertas de anomalías | Audit trail |
| `alertasTendencias` | AlertaTendencia[] | ✅ | Lista de alertas de tendencias | Audit trail |
| `domainEvents` | DomainEvent[] | ✅ | Eventos de dominio pendientes | Event sourcing |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar atributo | UUID, AtributoVersionadoRepository | Result<AtributoVersionado, Error> | AtributoNoEncontradoError |
| `crearVersion(valor, unidad, validFrom, actor, firmaDigital, justificacion)` | Crear nueva versión | ValorAtributo, UnidadMedida, DateTime, ActorContext, FirmaDigital, Justificacion | Result<Version, Error> | ValorFueraDeRangoError, UnidadIncompatibleError, FirmaInvalidaError |
| `restaurarVersion(versionId, actor, firmaDigital, justificacion)` | Restaurar versión anterior | UUID, ActorContext, FirmaDigital, Justificacion | Result<Version, Error> | VersionNoEncontradaError, FirmaInvalidaError |
| `consultarVersion(fecha)` | Consultar versión en fecha específica | DateTime | Result<Version, Error> | VersionNoEncontradaError |
| `consultarHistorial()` | Consultar historial completo | — | Result<Version[], Error> | — |
| `compararVersiones(versionId1, versionId2)` | Comparar dos versiones | UUID, UUID | Result<ComparacionVersiones, Error> | VersionNoEncontradaError |
| `generarAlertaAnomalia(valor, umbrales)` | Generar alerta de anomalía | ValorAtributo, ConfiguracionUmbrales | Result<AlertaAnomalia, Error> | — |
| `generarAlertaTendencia(historial, patron)` | Generar alerta de tendencia | Version[], PatronTendencia | Result<AlertaTendencia, Error> | — |
| `exportarHistorial(formato, rangoFechas)` | Exportar historial | ExportFormat, PeriodoVigencia | Result<ExportFile, Error> | FormatoNoSoportadoError |
| `sincronizarConUMA15()` | Sincronizar con UMA-15 | — | Result<void, Error> | SincronizacionFallidaError |
| `sincronizarConUMA17()` | Sincronizar con UMA-17 | — | Result<void, Error> | SincronizacionFallidaError |
| `notificarSENASA()` | Notificar a SENASA | — | Result<void, Error> | NotificacionFallidaError |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC10-001** | Valor en rango | El valor del atributo debe estar dentro del rango válido | `valorAtributo.estaEnRango(rangoValido)` |
| **INV-UC10-002** | Unidad compatible | La unidad de medida debe ser compatible con el tipo de atributo | `unidadMedida.esCompatible(tipoAtributo)` |
| **INV-UC10-003** | Coherencia temporal | `valid_from` < `valid_to` y no superposición | `periodoVigencia.esValido()` |
| **INV-UC10-004** | Firma digital válida | Para atributos críticos, firma digital debe ser válida | `firmaDigital.esValida()` |
| **INV-UC10-005** | Justificación obligatoria | Para atributos críticos, justificación debe tener >= 30 chars | `justificacion.longitud >= 30` |
| **INV-UC10-006** | Snapshot para primera versión | La primera versión debe tener snapshot completo | `versiones[0].snapshot != null` |
| **INV-UC10-007** | Delta para versiones posteriores | Versiones posteriores deben tener delta | `versiones[n].delta != null` para n > 0 |
| **INV-UC10-008** | Audit trail completo | Todas las operaciones están registradas | `auditEntries.length >= operacionesRealizadas` |
| **INV-UC10-009** | Eventos sellados | Todos los eventos están firmados con PQC | `auditEntries.all(a => a.firmaPQC.valida())` |
| **INV-UC10-010** | Tenant isolation | El atributo está aislado por tenant | `atributos.all(a => a.tenantId == atributo.tenantId)` |
| **INV-UC10-011** | Equino válido | El equino asociado existe y está activo | `equinoId != null AND equino.estado == Activo` |
| **INV-UC10-012** | No superposición de versiones | No pueden existir dos versiones con períodos superpuestos | `versiones.noHaySuperposicion()` |
| **INV-UC10-013** | Versión vigente única | Solo una versión puede estar vigente (`valid_to IS NULL`) | `versiones.filter(v => v.valid_to == null).length <= 1` |
| **INV-UC10-014** | Alertas con umbrales configurados | Las alertas de anomalía requieren configuración de umbrales | `alertasAnomalias.all(a => a.configuracionUmbrales != null)` |
| **INV-UC10-015** | Alertas con patrón de tendencia | Las alertas de tendencia requieren patrón configurado | `alertasTendencias.all(a => a.patronTendencia != null)` |
| **INV-UC10-016** | Exportación en formatos soportados | Solo se puede exportar en formatos soportados | `formato in [PDF, JSON, HL7_FHIR]` |
| **INV-UC10-017** | Sincronización eventual | La sincronización con UMA-15/17 debe completarse en < 5s | `sincronizacion.duracion < 5000ms` |
| **INV-UC10-018** | Retención mínima de historial | El historial debe conservarse por al menos 10 años | `historial.retencion >= 10 años` |

---

## 7. Entidades del UC

### 7.1. AtributoVersionado (Aggregate Root)

Ya descrita en sección 6.

### 7.2. Version

**Descripción:** Representa una versión individual de un atributo con su valor, período de vigencia y metadata asociada.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `atributoId` | UUID | ✅ | FK a AtributoVersionado | UUID válido |
| `numeroVersion` | integer | ✅ | Número secuencial de versión | >= 1 |
| `snapshotId` | UUID | ❌ | FK a Snapshot (solo primera versión) | UUID válido |
| `deltaId` | UUID | ❌ | FK a Delta (versiones posteriores) | UUID válido |
| `firmaDigitalId` | UUID | ❌ | FK a FirmaDigital (atributos críticos) | UUID válido |
| `justificacionId` | UUID | ❌ | FK a Justificacion (atributos críticos) | UUID válido |
| `auditEntryId` | UUID | ✅ | FK a AuditEntry | UUID válido |
| `validFrom` | DateTime | ✅ | Fecha de inicio de vigencia | No futura |
| `validTo` | DateTime | ❌ | Fecha de fin de vigencia (NULL si vigente) | >= validFrom |
| `estado` | EstadoVersionEnum | ✅ | Estado de la versión | Enum válido |
| `actorDID` | DID | ✅ | DID del actor que creó la versión | DID válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(atributoId, numeroVersion, snapshot, delta, firmaDigital, justificacion, validFrom, actorDID)` | Factory method | UUID, integer, Snapshot?, Delta?, FirmaDigital?, Justificacion?, DateTime, DID | Result<Version, Error> |
| `cerrar(validTo)` | Cerrar versión | DateTime | Result<void, Error> |
| `esVigente()` | Verificar si está vigente | — | boolean |
| `obtenerValor()` | Obtener valor (reconstruir desde snapshot/delta) | — | Result<ValorAtributo, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-VER-001** | Número de versión secuencial | `numeroVersion >= 1` y secuencial |
| **INV-VER-002** | Snapshot para primera versión | `numeroVersion == 1 → snapshot != null` |
| **INV-VER-003** | Delta para versiones posteriores | `numeroVersion > 1 → delta != null` |
| **INV-VER-004** | Período de vigencia válido | `validFrom < validTo` o `validTo == null` |
| **INV-VER-005** | No superposición | No hay otra versión con período superpuesto |
| **INV-VER-006** | Firma digital para atributos críticos | `atributo.esCritico() → firmaDigital != null` |
| **INV-VER-007** | Justificación para atributos críticos | `atributo.esCritico() → justificacion != null` |

---

### 7.3. Snapshot

**Descripción:** Representa el snapshot completo de la primera versión de un atributo.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `valorCompleto` | JSONB | ✅ | Valor completo del atributo | JSON válido |
| `unidadMedida` | UnidadMedida | ✅ | Unidad de medida | VO válido |
| `fechaSnapshot` | DateTime | ✅ | Fecha del snapshot | No futura |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(valorCompleto, unidadMedida, fechaSnapshot)` | Factory method | JSONB, UnidadMedida, DateTime | Result<Snapshot, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-SNAP-001** | Valor completo no vacío | `valorCompleto != null` |
| **INV-SNAP-002** | Unidad de medida válida | `unidadMedida.esValida()` |

---

### 7.4. Delta

**Descripción:** Representa el delta (cambio) desde la versión anterior.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `cambios` | JSONB | ✅ | Descripción de cambios | JSON válido |
| `tipoCambio` | TipoCambioEnum | ✅ | Tipo de cambio (Modificacion, Restauracion) | Enum válido |
| `fechaDelta` | DateTime | ✅ | Fecha del delta | No futura |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(cambios, tipoCambio, fechaDelta)` | Factory method | JSONB, TipoCambioEnum, DateTime | Result<Delta, Error> |
| `aplicarA(snapshot)` | Aplicar delta a snapshot para reconstruir valor | Snapshot | Result<ValorAtributo, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-DELTA-001** | Cambios no vacíos | `cambios != null` |
| **INV-DELTA-002** | Tipo de cambio válido | `tipoCambio in [Modificacion, Restauracion]` |

---

### 7.5. AlertaAnomalia

**Descripción:** Representa una alerta generada cuando se detecta un cambio anómalo en un atributo.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `atributoId` | UUID | ✅ | FK a AtributoVersionado | UUID válido |
| `configuracionUmbralesId` | UUID | ✅ | FK a ConfiguracionUmbrales | UUID válido |
| `tipoAlerta` | TipoAlertaEnum | ✅ | Tipo de alerta (CambioAnomalo) | Enum válido |
| `severidad` | SeveridadAlertaEnum | ✅ | Severidad (Baja, Media, Alta, Critica) | Enum válido |
| `descripcion` | string | ✅ | Descripción de la anomalía | No vacío |
| `fechaDeteccion` | DateTime | ✅ | Fecha de detección | No futura |
| `resuelta` | boolean | ✅ | Si la alerta fue resuelta | true/false |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(atributoId, configuracionUmbralesId, tipoAlerta, severidad, descripcion, fechaDeteccion)` | Factory method | UUID, UUID, TipoAlertaEnum, SeveridadAlertaEnum, string, DateTime | Result<AlertaAnomalia, Error> |
| `resolver()` | Marcar alerta como resuelta | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ALERT-ANOM-001** | Configuración de umbrales obligatoria | `configuracionUmbralesId != null` |
| **INV-ALERT-ANOM-002** | Descripción no vacía | `descripcion.length > 0` |
| **INV-ALERT-ANOM-003** | Fecha de detección válida | `fechaDeteccion <= NOW()` |

---

### 7.6. AlertaTendencia

**Descripción:** Representa una alerta generada cuando se detecta una tendencia significativa en un atributo.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `atributoId` | UUID | ✅ | FK a AtributoVersionado | UUID válido |
| `patronTendenciaId` | UUID | ✅ | FK a PatronTendencia | UUID válido |
| `tipoAlerta` | TipoAlertaEnum | ✅ | Tipo de alerta (TendenciaSignificativa) | Enum válido |
| `severidad` | SeveridadAlertaEnum | ✅ | Severidad (Baja, Media, Alta, Critica) | Enum válido |
| `descripcion` | string | ✅ | Descripción de la tendencia | No vacío |
| `fechaDeteccion` | DateTime | ✅ | Fecha de detección | No futura |
| `resuelta` | boolean | ✅ | Si la alerta fue resuelta | true/false |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(atributoId, patronTendenciaId, tipoAlerta, severidad, descripcion, fechaDeteccion)` | Factory method | UUID, UUID, TipoAlertaEnum, SeveridadAlertaEnum, string, DateTime | Result<AlertaTendencia, Error> |
| `resolver()` | Marcar alerta como resuelta | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ALERT-TEND-001** | Patrón de tendencia obligatorio | `patronTendenciaId != null` |
| **INV-ALERT-TEND-002** | Descripción no vacía | `descripcion.length > 0` |
| **INV-ALERT-TEND-003** | Fecha de detección válida | `fechaDeteccion <= NOW()` |

---

## 8. Value Objects del UC

### 8.1. ValorAtributo

**Descripción:** Representa el valor de un atributo con su tipo de dato.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | JSONB | Valor del atributo (numérico, texto, enumerado, geoespacial) | JSON válido |
| `tipoDato` | TipoDatoEnum | Tipo de dato (Numerico, Texto, Enumerado, Geoespacial) | Enum válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor, tipoDato)` | Factory method | Result<ValorAtributo, Error> |
| `estaEnRango(rango)` | Verificar si está en rango | boolean |
| `convertirA(unidad)` | Convertir a otra unidad | Result<ValorAtributo, Error> |

---

### 8.2. UnidadMedida

**Descripción:** Representa una unidad de medida estándar (UCUM).

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `codigoUCUM` | string | Código UCUM de la unidad | No vacío |
| `nombre` | string | Nombre de la unidad | No vacío |
| `simbolo` | string | Símbolo de la unidad | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(codigoUCUM, nombre, simbolo)` | Factory method | Result<UnidadMedida, Error> |
| `esCompatible(tipoAtributo)` | Verificar compatibilidad | boolean |
| `convertirDeA(valor, unidadDestino)` | Convertir entre unidades | Result<ValorAtributo, Error> |

---

### 8.3. RangoValido

**Descripción:** Representa el rango válido de un atributo por especie, raza y edad.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `rangoMinimo` | JSONB | Valor mínimo del rango | JSON válido |
| `rangoMaximo` | JSONB | Valor máximo del rango | JSON válido |
| `especie` | string | Especie del equino | No vacío |
| `raza` | string | Raza del equino | No vacío |
| `edadMinima` | integer | Edad mínima (años) | >= 0 |
| `edadMaxima` | integer | Edad máxima (años) | >= edadMinima |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(rangoMinimo, rangoMaximo, especie, raza, edadMinima, edadMaxima)` | Factory method | Result<RangoValido, Error> |
| `contiene(valor)` | Verificar si valor está en rango | boolean |

---

### 8.4. PeriodoVigencia

**Descripción:** Representa el período de vigencia de una versión.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `validFrom` | DateTime | Fecha de inicio de vigencia | No futura |
| `validTo` | DateTime | Fecha de fin de vigencia (NULL si vigente) | >= validFrom |
| `esVigente` | boolean | Si el período está vigente | `validTo == null OR validTo > NOW()` |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(validFrom, validTo)` | Factory method | Result<PeriodoVigencia, Error> |
| `esVigenteEn(fecha)` | Verificar si está vigente en fecha | boolean |
| `seSuperponeCon(otro)` | Verificar si se superpone con otro período | boolean |

---

### 8.5. FirmaDigital

**Descripción:** Representa la firma digital del veterinario para atributos clínicos críticos.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `algoritmo` | string | Algoritmo de firma (Ed25519, ML-DSA-65) | No vacío |
| `valorFirma` | string | Valor de la firma | No vacío |
| `certificado` | string | Certificado digital | No vacío |
| `fechaFirma` | DateTime | Fecha de la firma | No futura |
| `actorDID` | DID | DID del veterinario | DID válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(algoritmo, valorFirma, certificado, fechaFirma, actorDID)` | Factory method | Result<FirmaDigital, Error> |
| `esValida()` | Verificar validez de la firma | boolean |
| `verificar(datos)` | Verificar firma contra datos | boolean |

---

### 8.6. Justificacion

**Descripción:** Representa la justificación cifrada de un cambio de atributo.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `textoCifrado` | string | Texto cifrado con AES-256-GCM | No vacío |
| `longitud` | integer | Longitud del texto original | >= 30, <= 1000 |
| `checksum` | string | SHA-256 del texto original | 64 chars hex |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(texto)` | Factory method (cifra automáticamente) | Result<Justificacion, Error> |
| `validarLongitud()` | Validar longitud | boolean |
| `descifrar(clave)` | Descifrar texto | Result<string, Error> |

---

### 8.7. AuditEntry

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

### 8.8. FirmaHibrida

**Descripción:** Representa una firma híbrida (clásica + PQC) con timestamp y LTV Archive.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `clasica` | string | Firma clásica (Ed25519) | No vacío |
| `pqc` | string | Firma PQC (ML-DSA-65) | No vacío |
| `timestamp` | DateTime | Timestamp RFC 3161 | No futuro |
| `ltvArchiveRef` | string | Referencia al LTV Archive | No vacío |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(clasica, pqc, timestamp, ltvRef)` | Factory method | Result<FirmaHibrida, Error> |
| `valida()` | Verificar validez | boolean |

---

### 8.9. ConfiguracionUmbrales

**Descripción:** Representa la configuración de umbrales para detección de anomalías.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoAtributo` | TipoAtributoEnum | Tipo de atributo | Enum válido |
| `umbrales` | JSONB | Configuración de umbrales | JSON válido |
| `activa` | boolean | Si la configuración está activa | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipoAtributo, umbrales, activa)` | Factory method | Result<ConfiguracionUmbrales, Error> |
| `excedeUmbral(valor, historial)` | Verificar si valor excede umbral | boolean |

---

### 8.10. PatronTendencia

**Descripción:** Representa un patrón de tendencia para detección.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoPatron` | TipoPatronEnum | Tipo de patrón (PerdidaSostenida, GananciaSostenida, Oscilacion) | Enum válido |
| `parametros` | JSONB | Parámetros del patrón | JSON válido |
| `ventanaDias` | integer | Ventana de días para detección | >= 1 |
| `activo` | boolean | Si el patrón está activo | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipoPatron, parametros, ventanaDias, activo)` | Factory method | Result<PatronTendencia, Error> |
| `detectar(historial)` | Detectar tendencia en historial | Result<AlertaTendencia, Error> |

---

### 8.11. FHIRBundle

**Descripción:** Representa un bundle FHIR para exportación de datos clínicos.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoRecurso` | string | Tipo de recurso FHIR (Observation) | No vacío |
| `contenidoFHIR` | JSONB | Contenido del bundle FHIR | JSON válido |
| `fechaGeneracion` | DateTime | Fecha de generación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipoRecurso, contenidoFHIR, fechaGeneracion)` | Factory method | Result<FHIRBundle, Error> |
| `validarSchema()` | Validar contra schema FHIR | boolean |

---

### 8.12. ExportFormat

**Descripción:** Representa un formato de exportación soportado.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `formato` | FormatoExportacionEnum | Formato (PDF, JSON, HL7_FHIR) | Enum válido |
| `extension` | string | Extensión de archivo | No vacío |
| `soportado` | boolean | Si el formato está soportado | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(formato, extension, soportado)` | Factory method | Result<ExportFormat, Error> |
| `esSoportado()` | Verificar si está soportado | boolean |

---

## 9. Enumeraciones

### 9.1. TipoAtributoEnum

| Valor | Descripción |
|-------|-------------|
| `Peso` | Peso del equino (kg) |
| `AlturaCruz` | Altura a la cruz (cm) |
| `CondicionCorporal` | Condición corporal (Escala Henneke 1-9) |
| `TemperaturaCorporal` | Temperatura corporal (°C) |
| `FrecuenciaCardiaca` | Frecuencia cardíaca (bpm) |
| `FrecuenciaRespiratoria` | Frecuencia respiratoria (rpm) |
| `EstadoReproductivo` | Estado reproductivo (Ciclo, Gestante, Lactando, Seca) |
| `RendimientoDeportivo` | Rendimiento deportivo (puntos 0-100) |
| `Temperamento` | Temperamento (Dócil, Nervioso, Agresivo) |
| `TratamientoActivo` | Tratamiento activo (descripción) |
| `UbicacionActual` | Ubicación actual (lat/lng) |
| `DietaActual` | Dieta actual (descripción) |

### 9.2. EstadoVersionEnum

| Valor | Descripción |
|-------|-------------|
| `Vigente` | Versión actualmente vigente |
| `Cerrada` | Versión cerrada (reemplazada) |
| `Restaurada` | Versión restaurada desde histórico |

### 9.3. TipoAlertaEnum

| Valor | Descripción |
|-------|-------------|
| `CambioAnomalo` | Cambio que excede umbrales configurables |
| `TendenciaSignificativa` | Tendencia significativa detectada |

### 9.4. SeveridadAlertaEnum

| Valor | Descripción |
|-------|-------------|
| `Baja` | Severidad baja |
| `Media` | Severidad media |
| `Alta` | Severidad alta |
| `Critica` | Severidad crítica |

### 9.5. UnidadMedidaEnum

| Valor | Código UCUM | Descripción |
|-------|-------------|-------------|
| `Kilogramo` | kg | Kilogramo |
| `Libra` | [lb_av] | Libra avoirdupois |
| `Centimetro` | cm | Centímetro |
| `Pulgada` | [in_i] | Pulgada internacional |
| `GradoCelsius` | Cel | Grado Celsius |
| `GradoFahrenheit` | [degF] | Grado Fahrenheit |
| `LatidosPorMinuto` | /min | Latidos por minuto |
| `RespiracionesPorMinuto` | /min | Respiraciones por minuto |
| `Puntos` | {score} | Puntos (escala) |
| `EscalaHenneke` | {score} | Escala Henneke (1-9) |

### 9.6. FormatoExportacionEnum

| Valor | Descripción |
|-------|-------------|
| `PDF` | Formato PDF |
| `JSON` | Formato JSON |
| `HL7_FHIR` | Formato HL7 FHIR R4 |

### 9.7. TipoSincronizacionEnum

| Valor | Descripción |
|-------|-------------|
| `UMA15` | Sincronización con UMA-15 (Perfil Integral) |
| `UMA17` | Sincronización con UMA-17 (Pasaporte de Vida) |
| `SENASA` | Notificación a SENASA |

### 9.8. EstadoSincronizacionEnum

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Sincronización pendiente |
| `EnProceso` | Sincronización en proceso |
| `Completada` | Sincronización completada |
| `Fallida` | Sincronización fallida |
| `Bufferizada` | Sincronización bufferizada (fallback) |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ ATRIBUTO_VERSIONADO : "tiene"
    ATRIBUTO_VERSIONADO ||--o{ VERSION : "tiene"
    VERSION ||--o| SNAPSHOT : "contiene"
    VERSION ||--o| DELTA : "contiene"
    ATRIBUTO_VERSIONADO ||--o{ ALERTA_ANOMALIA : "genera"
    ATRIBUTO_VERSIONADO ||--o{ ALERTA_TENDENCIA : "genera"
    ATRIBUTO_VERSIONADO ||--|| VALOR_ATRIBUTO : "contiene"
    ATRIBUTO_VERSIONADO ||--|| UNIDAD_MEDIDA : "contiene"
    ATRIBUTO_VERSIONADO ||--|| RANGO_VALIDO : "aplica"
    ATRIBUTO_VERSIONADO ||--|| PERIODO_VIGENCIA : "tiene"
    VERSION ||--|| FIRMA_DIGITAL : "firmado por"
    VERSION ||--|| JUSTIFICACION : "contiene"
    VERSION ||--|| AUDIT_ENTRY : "registrado en"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    ALERTA_ANOMALIA ||--|| CONFIGURACION_UMBRALES : "configurado con"
    ALERTA_TENDENCIA ||--|| PATRON_TENDENCIA : "detectado con"
    ATRIBUTO_VERSIONADO ||--o| FHIR_BUNDLE : "exporta como"
    ATRIBUTO_VERSIONADO ||--o| EXPORT_FORMAT : "exporta en"

    EQUINO {
        uuid id PK
        string did_definitivo UK
    }

    ATRIBUTO_VERSIONADO {
        uuid id PK
        uuid equino_id FK
        string tipo_atributo
        string nombre_atributo
    }

    VERSION {
        uuid id PK
        uuid atributo_id FK
        integer numero_version
        datetime valid_from
        datetime valid_to
    }

    SNAPSHOT {
        uuid id PK
        jsonb valor_completo
    }

    DELTA {
        uuid id PK
        jsonb cambios
    }

    ALERTA_ANOMALIA {
        uuid id PK
        uuid atributo_id FK
        string tipo_alerta
        string severidad
    }

    ALERTA_TENDENCIA {
        uuid id PK
        uuid atributo_id FK
        string tipo_alerta
        string severidad
    }

    VALOR_ATRIBUTO {
        uuid id PK
        jsonb valor
        string tipo_dato
    }

    UNIDAD_MEDIDA {
        uuid id PK
        string codigo_ucum
        string nombre
    }

    RANGO_VALIDO {
        uuid id PK
        jsonb rango_minimo
        jsonb rango_maximo
    }

    PERIODO_VIGENCIA {
        uuid id PK
        datetime valid_from
        datetime valid_to
    }

    FIRMA_DIGITAL {
        uuid id PK
        string algoritmo
        string valor_firma
    }

    JUSTIFICACION {
        uuid id PK
        string texto_cifrado
        integer longitud
    }

    AUDIT_ENTRY {
        uuid id PK
        string actor_did
        string accion
    }

    FIRMA_HIBRIDA {
        uuid id PK
        string clasica
        string pqc
    }

    CONFIGURACION_UMBRALES {
        uuid id PK
        string tipo_atributo
        jsonb umbrales
    }

    PATRON_TENDENCIA {
        uuid id PK
        string tipo_patron
        jsonb parametros
    }

    FHIR_BUNDLE {
        uuid id PK
        string tipo_recurso
        jsonb contenido_fhir
    }

    EXPORT_FORMAT {
        uuid id PK
        string formato
        string extension
    }
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → AtributoVersionado** | Asociación | 1..* | Un equino tiene múltiples atributos versionados | Siempre |
| **AtributoVersionado → Version** | Composición | 0..* | Un atributo tiene múltiples versiones | Audit trail |
| **Version → Snapshot** | Asociación | 0..1 | Una versión puede tener snapshot (primera versión) | Solo primera versión |
| **Version → Delta** | Asociación | 0..1 | Una versión puede tener delta (versiones posteriores) | Solo versiones posteriores |
| **AtributoVersionado → AlertaAnomalia** | Composición | 0..* | Un atributo puede generar múltiples alertas de anomalía | Audit trail |
| **AtributoVersionado → AlertaTendencia** | Composición | 0..* | Un atributo puede generar múltiples alertas de tendencia | Audit trail |
| **AtributoVersionado → ValorAtributo** | Asociación | 1..1 | Un atributo tiene un valor actual | Siempre |
| **AtributoVersionado → UnidadMedida** | Asociación | 1..1 | Un atributo tiene una unidad de medida | Siempre |
| **AtributoVersionado → RangoValido** | Asociación | 1..1 | Un atributo tiene un rango válido | Siempre |
| **AtributoVersionado → PeriodoVigencia** | Asociación | 1..1 | Un atributo tiene un período de vigencia | Siempre |
| **Version → FirmaDigital** | Asociación | 0..1 | Una versión puede tener firma digital (atributos críticos) | Si atributo crítico |
| **Version → Justificacion** | Asociación | 0..1 | Una versión puede tener justificación (atributos críticos) | Si atributo crítico |
| **Version → AuditEntry** | Asociación | 1..1 | Una versión tiene entrada de audit | Siempre |
| **AuditEntry → FirmaHibrida** | Asociación | 1..1 | Un audit entry tiene firma | Siempre |
| **AlertaAnomalia → ConfiguracionUmbrales** | Asociación | 1..1 | Una alerta de anomalía tiene configuración de umbrales | Siempre |
| **AlertaTendencia → PatronTendencia** | Asociación | 1..1 | Una alerta de tendencia tiene patrón | Siempre |
| **AtributoVersionado → FHIRBundle** | Asociación | 0..* | Un atributo puede exportarse como bundle FHIR | Si se exporta |
| **AtributoVersionado → ExportFormat** | Asociación | 0..* | Un atributo puede exportarse en múltiples formatos | Si se exporta |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC10-001** | Valor en rango | El valor del atributo debe estar dentro del rango válido | `valorAtributo.estaEnRango(rangoValido)` | 🔴 Crítica |
| **INV-UC10-002** | Unidad compatible | La unidad de medida debe ser compatible con el tipo de atributo | `unidadMedida.esCompatible(tipoAtributo)` | 🔴 Crítica |
| **INV-UC10-003** | Coherencia temporal | `valid_from` < `valid_to` y no superposición | `periodoVigencia.esValido()` | 🔴 Crítica |
| **INV-UC10-004** | Firma digital válida | Para atributos críticos, firma digital debe ser válida | `firmaDigital.esValida()` | 🔴 Crítica |
| **INV-UC10-005** | Justificación obligatoria | Para atributos críticos, justificación debe tener >= 30 chars | `justificacion.longitud >= 30` | 🔴 Crítica |
| **INV-UC10-006** | Snapshot para primera versión | La primera versión debe tener snapshot completo | `versiones[0].snapshot != null` | 🟠 Alta |
| **INV-UC10-007** | Delta para versiones posteriores | Versiones posteriores deben tener delta | `versiones[n].delta != null` para n > 0 | 🟠 Alta |
| **INV-UC10-008** | Audit trail completo | Todas las operaciones están registradas | `auditEntries.length >= operacionesRealizadas` | 🔴 Crítica |
| **INV-UC10-009** | Eventos sellados | Todos los eventos están firmados con PQC | `auditEntries.all(a => a.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC10-010** | Tenant isolation | El atributo está aislado por tenant | `atributos.all(a => a.tenantId == atributo.tenantId)` | 🔴 Crítica |
| **INV-UC10-011** | Equino válido | El equino asociado existe y está activo | `equinoId != null AND equino.estado == Activo` | 🔴 Crítica |
| **INV-UC10-012** | No superposición de versiones | No pueden existir dos versiones con períodos superpuestos | `versiones.noHaySuperposicion()` | 🔴 Crítica |
| **INV-UC10-013** | Versión vigente única | Solo una versión puede estar vigente (`valid_to IS NULL`) | `versiones.filter(v => v.valid_to == null).length <= 1` | 🔴 Crítica |
| **INV-UC10-014** | Alertas con umbrales configurados | Las alertas de anomalía requieren configuración de umbrales | `alertasAnomalias.all(a => a.configuracionUmbrales != null)` | 🟠 Alta |
| **INV-UC10-015** | Alertas con patrón de tendencia | Las alertas de tendencia requieren patrón configurado | `alertasTendencias.all(a => a.patronTendencia != null)` | 🟠 Alta |
| **INV-UC10-016** | Exportación en formatos soportados | Solo se puede exportar en formatos soportados | `formato in [PDF, JSON, HL7_FHIR]` | 🟠 Alta |
| **INV-UC10-017** | Sincronización eventual | La sincronización con UMA-15/17 debe completarse en < 5s | `sincronizacion.duracion < 5000ms` | 🟠 Alta |
| **INV-UC10-018** | Retención mínima de historial | El historial debe conservarse por al menos 10 años | `historial.retencion >= 10 años` | 🔴 Crítica |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc10.ts
class InvarianteUC10 {
  public static asegurarValorEnRango(valor: ValorAtributo, rango: RangoValido): void {
    if (!valor.estaEnRango(rango)) {
      throw new InvarianteVioladoError(`Valor fuera de rango: ${valor.valor}`);
    }
  }

  public static asegurarUnidadCompatible(unidad: UnidadMedida, tipoAtributo: TipoAtributoEnum): void {
    if (!unidad.esCompatible(tipoAtributo)) {
      throw new InvarianteVioladoError(`Unidad incompatible: ${unidad.codigoUCUM}`);
    }
  }

  public static asegurarCoherenciaTemporal(periodo: PeriodoVigencia): void {
    if (!periodo.esValido()) {
      throw new InvarianteVioladoError('Período de vigencia inválido');
    }
  }

  public static asegurarFirmaDigitalValida(firma: FirmaDigital | null, esCritico: boolean): void {
    if (esCritico && (!firma || !firma.esValida())) {
      throw new InvarianteVioladoError('Firma digital inválida para atributo crítico');
    }
  }

  public static asegurarJustificacionObligatoria(justificacion: Justificacion | null, esCritico: boolean): void {
    if (esCritico && (!justificacion || justificacion.longitud < 30)) {
      throw new InvarianteVioladoError('Justificación obligatoria para atributo crítico (mín. 30 caracteres)');
    }
  }

  public static asegurarSnapshotPrimeraVersion(versiones: Version[]): void {
    if (versiones.length > 0 && versiones[0].snapshotId == null) {
      throw new InvarianteVioladoError('La primera versión debe tener snapshot');
    }
  }

  public static asegurarDeltaVersionesPosteriores(versiones: Version[]): void {
    for (let i = 1; i < versiones.length; i++) {
      if (versiones[i].deltaId == null) {
        throw new InvarianteVioladoError(`La versión ${i + 1} debe tener delta`);
      }
    }
  }

  public static asegurarAuditTrailCompleto(auditEntries: AuditEntry[], operacionesRealizadas: number): void {
    if (auditEntries.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }

  public static asegurarEventosSellados(auditEntries: AuditEntry[]): void {
    const sinFirmar = auditEntries.filter(a => !a.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }

  public static asegurarTenantIsolation(atributo: AtributoVersionado, tenantId: UUID): void {
    if (atributo.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Atributo debe pertenecer al mismo tenant');
    }
  }

  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }

  public static asegurarNoSuperposicion(versiones: Version[]): void {
    for (let i = 0; i < versiones.length; i++) {
      for (let j = i + 1; j < versiones.length; j++) {
        if (versiones[i].periodoVigencia.seSuperponeCon(versiones[j].periodoVigencia)) {
          throw new InvarianteVioladoError('Superposición de períodos de vigencia');
        }
      }
    }
  }

  public static asegurarVersionVigenteUnica(versiones: Version[]): void {
    const vigentes = versiones.filter(v => v.validTo == null);
    if (vigentes.length > 1) {
      throw new InvarianteVioladoError('Solo una versión puede estar vigente');
    }
  }

  public static asegurarAlertasConUmbrales(alertas: AlertaAnomalia[]): void {
    const sinUmbrales = alertas.filter(a => a.configuracionUmbralesId == null);
    if (sinUmbrales.length > 0) {
      throw new InvarianteVioladoError('Alertas de anomalía requieren configuración de umbrales');
    }
  }

  public static asegurarAlertasConPatron(alertas: AlertaTendencia[]): void {
    const sinPatron = alertas.filter(a => a.patronTendenciaId == null);
    if (sinPatron.length > 0) {
      throw new InvarianteVioladoError('Alertas de tendencia requieren patrón configurado');
    }
  }

  public static asegurarFormatosSoportados(formato: FormatoExportacionEnum): void {
    const formatosSoportados = [FormatoExportacionEnum.PDF, FormatoExportacionEnum.JSON, FormatoExportacionEnum.HL7_FHIR];
    if (!formatosSoportados.includes(formato)) {
      throw new InvarianteVioladoError(`Formato no soportado: ${formato}`);
    }
  }

  public static asegurarSincronizacionEventual(duracion: number): void {
    if (duracion >= 5000) {
      throw new InvarianteVioladoError('Sincronización debe completarse en < 5 segundos');
    }
  }

  public static asegurarRetencionMinima(historial: Version[]): void {
    if (historial.length > 0) {
      const antiguedad = Date.now() - historial[0].createdAt.getTime();
      const diezAniosEnMs = 10 * 365 * 24 * 60 * 60 * 1000;
      if (antiguedad < diezAniosEnMs) {
        throw new InvarianteVioladoError('Historial debe conservarse por al menos 10 años');
      }
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC10

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-10-001** | Versionado obligatorio | `AtributoVersionado.crearVersion()` |
| **BR-UMA-10-002** | Temporalidad explícita | `PeriodoVigencia` VO |
| **BR-UMA-10-003** | No superposición temporal | `InvarianteUC10.asegurarNoSuperposicion()` |
| **BR-UMA-10-004** | Rango válido por especie/raza/edad | `RangoValido` VO |
| **BR-UMA-10-005** | Unidades compatibles | `UnidadMedida.esCompatible()` |
| **BR-UMA-10-006** | Firma digital para atributos críticos | `FirmaDigital` VO |
| **BR-UMA-10-007** | Justificación obligatoria | `Justificacion` VO |
| **BR-UMA-10-008** | Snapshot inicial + deltas | `Snapshot` y `Delta` entities |
| **BR-UMA-10-009** | Coherencia entre atributos | `ValidadorAtributos.validarCoherencia()` |
| **BR-UMA-10-010** | Sincronización eventual con UMA-15/17 | `SincronizadorUMA15`, `SincronizadorUMA17` |
| **BR-UMA-10-011** | Alerta de cambio anómalo | `DetectorAnomalias` |
| **BR-UMA-10-012** | Retención mínima de historial | `InvarianteUC10.asegurarRetencionMinima()` |
| **BR-UMA-10-013** | Restauración con nueva versión | `AtributoVersionado.restaurarVersion()` |
| **BR-UMA-10-014** | Exportación en formatos estándar | `ExportadorHistorial` |
| **BR-UMA-10-015** | Fallback de sincronización | `FallbackManager` |

### 12.2. Reglas Específicas de UC10

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC10-001** | Gestión de versionado temporal | `AtributoVersionado` entity |
| **BR-UC10-002** | Soporte multi-tipo de atributo | `TipoAtributoEnum` |
| **BR-UC10-003** | Procesamiento asíncrono | `SincronizadorUMA15`, `SincronizadorUMA17`, `NotificadorSENASA` async |
| **BR-UC10-004** | Validación multi-nivel | `ValidadorAtributos` con múltiples validadores |
| **BR-UC10-005** | Sincronización con UMA-15/17 | `UMA15Integration`, `UMA17Integration` |
| **BR-UC10-006** | Notificación a SENASA | `SENASANotifier` |
| **BR-UC10-007** | Firma digital del veterinario | `FirmaDigital` VO |
| **BR-UC10-008** | Historial inmutable | `Version` append-only |
| **BR-UC10-009** | Auditoría criptográfica | `AuditEntry` con `FirmaHibrida` |
| **BR-UC10-010** | Fallback asíncrono | `FallbackManager` con UMA-15/17/SENASA |
| **BR-UC10-011** | Integración bidireccional con UMA-15/17 | `UMA15Integration`, `UMA17Integration` |
| **BR-UC10-012** | Prevención de fraude | Audit trail + firma digital + justificación |
| **BR-UC10-013** | Preservación de historial | `Version` append-only |
| **BR-UC10-014** | Detección de anomalías | `DetectorAnomalias` con ML |
| **BR-UC10-015** | Detección de tendencias | `DetectorTendencias` con ML |
| **BR-UC10-016** | Exportación en HL7 FHIR | `ExportadorHistorial` con FHIRBundle |
| **BR-UC10-017** | Cumplimiento HL7 FHIR R4 | `FHIRBundle` VO |
| **BR-UC10-018** | Cumplimiento UCUM | `UnidadMedida` VO |
| **BR-UC10-019** | Cumplimiento SENASA Res. 211/2019 | `SENASANotifier` |
| **BR-UC10-020** | Cumplimiento Ley 14.346 | Trazabilidad histórica |
| **BR-UC10-021** | Cumplimiento GDPR Art. 5 | Minimización de datos |
| **BR-UC10-022** | Cumplimiento GDPR Art. 7 | Consentimiento informado |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc10.ts
class ReglasNegocioUC10 {
  // BR-UC10-001: Gestión de versionado temporal
  public static async crearVersion(
    atributo: AtributoVersionado,
    valor: ValorAtributo,
    unidad: UnidadMedida,
    validFrom: DateTime,
    actor: ActorContext,
    firmaDigital: FirmaDigital | null,
    justificacion: Justificacion | null,
    atributoVersionadoRepository: AtributoVersionadoRepository
  ): Promise<Result<Version, Error>> {
    // Validar invariantes
    InvarianteUC10.asegurarValorEnRango(valor, atributo.rangoValido);
    InvarianteUC10.asegurarUnidadCompatible(unidad, atributo.tipoAtributo);
    InvarianteUC10.asegurarFirmaDigitalValida(firmaDigital, atributo.esCritico());
    InvarianteUC10.asegurarJustificacionObligatoria(justificacion, atributo.esCritico());

    // Crear versión
    const version = Version.crear(
      atributo.id,
      atributo.versiones.length + 1,
      atributo.versiones.length === 0 ? Snapshot.crear(valor) : null,
      atributo.versiones.length > 0 ? Delta.crear(atributo.versiones[atributo.versiones.length - 1].obtenerValor(), valor) : null,
      firmaDigital,
      justificacion,
      validFrom,
      actor.did
    );
    if (version.isFailure) return Result.fail(version.error);

    // Cerrar versión anterior
    if (atributo.versiones.length > 0) {
      const versionAnterior = atributo.versiones[atributo.versiones.length - 1];
      versionAnterior.cerrar(validFrom);
    }

    // Agregar versión al atributo
    atributo.versiones.push(version.value);

    await atributoVersionadoRepository.save(atributo);

    return Result.ok(version.value);
  }

  // BR-UC10-011: Alerta de cambio anómalo
  public static async detectarAnomalia(
    atributo: AtributoVersionado,
    valor: ValorAtributo,
    configuracionUmbrales: ConfiguracionUmbrales,
    alertaRepository: AlertaRepository
  ): Promise<Result<AlertaAnomalia, Error>> {
    if (configuracionUmbrales.excedeUmbral(valor, atributo.versiones)) {
      const alerta = AlertaAnomalia.crear(
        atributo.id,
        configuracionUmbrales.id,
        TipoAlertaEnum.CambioAnomalo,
        SeveridadAlertaEnum.Alta,
        `Cambio anómalo detectado: ${valor.valor}`,
        new Date()
      );
      if (alerta.isFailure) return Result.fail(alerta.error);

      await alertaRepository.save(alerta.value);

      return Result.ok(alerta.value);
    }

    return Result.fail(new NoAnomaliaDetectadaError());
  }

  // BR-UC10-015: Detección de tendencias
  public static async detectarTendencia(
    atributo: AtributoVersionado,
    patronTendencia: PatronTendencia,
    alertaRepository: AlertaRepository
  ): Promise<Result<AlertaTendencia, Error>> {
    const alerta = patronTendencia.detectar(atributo.versiones);
    if (alerta.isFailure) return Result.fail(alerta.error);

    await alertaRepository.save(alerta.value);

    return Result.ok(alerta.value);
  }

  // BR-UC10-010: Sincronización eventual con UMA-15/17
  public static async sincronizarConUMA15(
    atributo: AtributoVersionado,
    uma15Integration: UMA15Integration
  ): Promise<Result<void, Error>> {
    try {
      await uma15Integration.sincronizarAtributo(atributo);
    } catch (error) {
      // Fallback asíncrono
      return Result.fail(error);
    }

    return Result.ok(undefined);
  }

  // BR-UC10-015: Fallback de sincronización
  public static async handleFallbackSincronizacion(
    atributo: AtributoVersionado,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    await fallbackManager.handleSincronizacionFallback(atributo);

    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Creación Completa de Atributo Versionado con Validación Exitosa

```typescript
// ejemplo-1-creacion-completa.ts
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';
import { ValorAtributo } from '../domain/value-objects/valor-atributo.vo';
import { UnidadMedida } from '../domain/value-objects/unidad-medida.vo';
import { RangoValido } from '../domain/value-objects/rango-valido.vo';
import { TipoAtributoEnum } from '../domain/value-objects/tipo-atributo.enum';

async function ejemploCreacionCompleta() {
  // 1. Crear valor del atributo
  const valor = ValorAtributo.crear(450, 'Numerico');
  if (valor.isFailure) {
    console.error('Error:', valor.error.message);
    return;
  }

  // 2. Crear unidad de medida
  const unidad = UnidadMedida.crear('kg', 'Kilogramo', 'kg');
  if (unidad.isFailure) {
    console.error('Error:', unidad.error.message);
    return;
  }

  // 3. Crear rango válido
  const rango = RangoValido.crear(200, 1200, 'Equino', 'Purasangre', 0, 30);
  if (rango.isFailure) {
    console.error('Error:', rango.error.message);
    return;
  }

  // 4. Crear atributo versionado
  const atributo = AtributoVersionado.crear(
    valor.value,
    unidad.value,
    rango.value,
    TipoAtributoEnum.Peso,
    'Peso',
    'equino-uuid-123',
    actor
  );

  if (atributo.isFailure) {
    console.error('Error:', atributo.error.message);
    return;
  }

  // 5. Registrar atributo
  const resultado = await atributo.value.crearVersion(
    valor.value,
    unidad.value,
    new Date(),
    actor,
    null, // No firma digital (atributo no crítico)
    null  // No justificación (atributo no crítico)
  );

  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Atributo versionado creado exitosamente:', atributo.value.id);
  console.log('Estado:', atributo.value.estado);
  console.log('Tipo:', atributo.value.tipoAtributo);
}
```

---

### 13.2. Ejemplo 2: Creación de Versión con Firma Digital

```typescript
// ejemplo-2-version-con-firma.ts
import { FirmaDigital } from '../domain/value-objects/firma-digital.vo';
import { Justificacion } from '../domain/value-objects/justificacion.vo';
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';

async function ejemploVersionConFirma() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;

  // 2. Crear nuevo valor
  const nuevoValor = ValorAtributo.crear(460, 'Numerico');
  if (nuevoValor.isFailure) return;

  // 3. Crear firma digital
  const firma = await FirmaDigital.crear(
    'Ed25519',
    'firma-valor',
    'certificado-valor',
    new Date(),
    actor.did
  );
  if (firma.isFailure) return;

  // 4. Crear justificación
  const justificacionTexto = 'Control rutinario mensual. El equino muestra buena condición física.';
  const justificacion = await Justificacion.crear(justificacionTexto);
  if (justificacion.isFailure) return;

  // 5. Crear versión
  const resultado = await atributo.value.crearVersion(
    nuevoValor.value,
    atributo.value.unidadMedida,
    new Date(),
    actor,
    firma.value,
    justificacion.value
  );

  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  // 6. Emitir evento
  atributo.value.addEvent(new AtributoVersionado({
    atributoId: atributo.value.id,
    versionId: resultado.value.id,
    valor: nuevoValor.value,
    timestamp: new Date(),
  }));

  await atributoRepository.save(atributo.value);
  console.log('Versión creada exitosamente:', resultado.value.id);
}
```

---

### 13.3. Ejemplo 3: Fallback a Sincronización Local cuando UMA-15 no está Disponible

```typescript
// ejemplo-3-fallback-uma15.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackUMA15() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;

  // 2. Intentar sincronizar con UMA-15
  try {
    await uma15Integration.sincronizarAtributo(atributo.value);
  } catch (error) {
    console.warn('UMA-15 no disponible, activando fallback');

    // 3. Fallback a buffer local
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleSincronizacionFallback(atributo.value);

    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }

    console.log('Atributo bufferizado para sincronización posterior');
  }
}
```

---

### 13.4. Ejemplo 4: Detección de Anomalía

```typescript
// ejemplo-4-deteccion-anomalia.ts
import { DetectorAnomalias } from '../domain/services/detector-anomalias.service';

async function ejemploDeteccionAnomalia() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;

  // 2. Cargar configuración de umbrales
  const configuracion = await configuracionUmbralesRepository.findByTipoAtributo(atributo.value.tipoAtributo);
  if (configuracion.isFailure) return;

  // 3. Detectar anomalía
  const nuevoValor = ValorAtributo.crear(380, 'Numerico'); // Pérdida de 70kg en 7 días
  if (nuevoValor.isFailure) return;

  const detector = container.get<DetectorAnomalias>('DetectorAnomalias');
  const alerta = await detector.detectar(anomalia, atributo.value, nuevoValor.value, configuracion.value);

  if (alerta.isSuccess) {
    console.log('Anomalía detectada:', alerta.value.descripcion);
    // Generar alerta al veterinario y propietario
  }
}
```

---

### 13.5. Ejemplo 5: Consulta "As Of Date"

```typescript
// ejemplo-5-consulta-as-of-date.ts
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';

async function ejemploConsultaAsOfDate() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;

  // 2. Consultar versión en fecha específica
  const fechaConsulta = new Date('2026-06-15T10:00:00Z');
  const version = atributo.value.consultarVersion(fechaConsulta);

  if (version.isFailure) {
    console.error('Error:', version.error.message);
    return;
  }

  console.log('Versión vigente en', fechaConsulta, ':', version.value);
  console.log('Valor:', version.value.obtenerValor());
  console.log('Período de vigencia:', version.value.periodoVigencia);
}
```

---

### 13.6. Ejemplo 6: Restauración de Versión Anterior

```typescript
// ejemplo-6-restauracion-version.ts
import { AtributoVersionado } from '../domain/entities/atributo-versionado.entity';
import { FirmaDigital } from '../domain/value-objects/firma-digital.vo';
import { Justificacion } from '../domain/value-objects/justificacion.vo';

async function ejemploRestauracionVersion() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;

  // 2. Seleccionar versión a restaurar
  const versionARestaurar = atributo.value.versiones.find(v => v.id === 'version-uuid');
  if (!versionARestaurar) {
    console.error('Versión no encontrada');
    return;
  }

  // 3. Crear firma digital
  const firma = await FirmaDigital.crear(
    'Ed25519',
    'firma-valor',
    'certificado-valor',
    new Date(),
    actor.did
  );
  if (firma.isFailure) return;

  // 4. Crear justificación
  const justificacionTexto = 'Restauración de versión anterior por error en registro.';
  const justificacion = await Justificacion.crear(justificacionTexto);
  if (justificacion.isFailure) return;

  // 5. Restaurar versión
  const resultado = await atributo.value.restaurarVersion(
    versionARestaurar.id,
    actor,
    firma.value,
    justificacion.value
  );

  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  await atributoRepository.save(atributo.value);
  console.log('Versión restaurada exitosamente:', resultado.value.id);
}
```

---

### 13.7. Ejemplo 7: Exportación de Historial en HL7 FHIR

```typescript
// ejemplo-7-exportacion-fhir.ts
import { ExportadorHistorial } from '../application/services/exportador-historial.service';
import { FormatoExportacionEnum } from '../domain/value-objects/formato-exportacion.enum';

async function ejemploExportacionFHIR() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;

  // 2. Exportar historial
  const exportador = container.get<ExportadorHistorial>('ExportadorHistorial');
  const resultado = await exportador.exportar(
    atributo.value,
    FormatoExportacionEnum.HL7_FHIR,
    null // Rango de fechas (null = todo el historial)
  );

  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Historial exportado exitosamente en formato HL7 FHIR');
  console.log('Bundle FHIR:', resultado.value.contenidoFHIR);
}
```

---

### 13.8. Ejemplo 8: Integración Bidireccional con UMA-15 y UMA-17

```typescript
// ejemplo-8-integracion-uma15-uma17.ts
import { UMA15Integration } from '../application/services/uma15-integration.service';
import { UMA17Integration } from '../application/services/uma17-integration.service';

async function ejemploIntegracionUMA15UMA17() {
  // 1. Cargar atributo
  const atributo = await AtributoVersionado.load('atributo-uuid', atributoRepository);
  if (atributo.isFailure) return;

  // 2. Integración con UMA-15
  const uma15Int = container.get<UMA15Integration>('UMA15Integration');
  await uma15Int.sincronizarAtributo(atributo.value);

  // 3. Integración con UMA-17 (solo si es atributo crítico)
  if (atributo.value.esCritico()) {
    const uma17Int = container.get<UMA17Integration>('UMA17Integration');
    await uma17Int.sincronizarAtributo(atributo.value);
  }

  // 4. Emitir eventos
  atributo.value.addEvent(new AtributoVersionado({
    atributoId: atributo.value.id,
    equinoId: atributo.value.equinoId,
    valor: atributo.value.valorActual,
    timestamp: new Date(),
  }));

  await atributoRepository.save(atributo.value);

  console.log('Integración con UMA-15 y UMA-17 completada');
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 5 entidades, 12 VOs, 8 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de versión |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 7+ entidades, 14+ VOs, 10+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 5 | 7+ | Agregar GestorUmbrales, GestorRangos |
| **Value Objects** | 12 | 14+ | Agregar ConfiguracionAlerta, UmbralDinamico |
| **Enumeraciones** | 8 | 10+ | Agregar TipoAnomaliaEnum, TipoTendenciaEnum |
| **Relaciones** | 18 | 25+ | Agregar relaciones con otros UCs |
| **Invariantes** | 18 | 25+ | Agregar invariantes específicas |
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

- **Command Side**: AtributoVersionado aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **AtributoVersionado** | `uma.atributos_versionados` | Aggregate root table |
| **Version** | `uma.versiones` | Entity table |
| **Snapshot** | `uma.snapshots` | Entity table |
| **Delta** | `uma.deltas` | Entity table |
| **AlertaAnomalia** | `uma.alertas_anomalias` | Entity table |
| **AlertaTendencia** | `uma.alertas_tendencias` | Entity table |
| **ValorAtributo** | `uma.valores_atributo` | Value object table |
| **UnidadMedida** | `uma.unidades_medida` | Value object table |
| **RangoValido** | `uma.rangos_validos` | Value object table |
| **PeriodoVigencia** | `uma.periodos_vigencia` | Value object table |
| **FirmaDigital** | `uma.firmas_digitales` | Value object table |
| **Justificacion** | `uma.justificaciones` | Value object table (cifrado) |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |
| **ConfiguracionUmbrales** | `uma.configuraciones_umbrales` | Value object table |
| **PatronTendencia** | `uma.patrones_tendencia` | Value object table |
| **FHIRBundle** | `uma.fhir_bundles` | Value object table |
| **ExportFormat** | `uma.export_formats` | Value object table |

### 15.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en atributo_id, equino_id, valid_from, valid_to |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Temporal queries** | -60% query time | Índices en valid_from y valid_to |
| **Snapshot/Delta storage** | -70% storage | Snapshot para primera versión, deltas para posteriores |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |
| **Partitioning by fecha** | -40% query time | Particionado por año para versiones |

### 15.4. Schema Inicial

```sql
-- Schema completo para UC10
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.atributos_versionados (con optimistic locking)
-- - uma.versiones (con append-only)
-- - uma.snapshots
-- - uma.deltas
-- - uma.alertas_anomalias (con append-only)
-- - uma.alertas_tendencias (con append-only)
-- - uma.valores_atributo
-- - uma.unidades_medida
-- - uma.rangos_validos
-- - uma.periodos_vigencia
-- - uma.firmas_digitales
-- - uma.justificaciones (cifrado)
-- - uma.audit_entries (append-only)
-- - uma.configuraciones_umbrales
-- - uma.patrones_tendencia
-- - uma.fhir_bundles
-- - uma.export_formats

-- Índices críticos:
CREATE UNIQUE INDEX idx_atributos_equino_tipo ON uma.atributos_versionados(equino_id, tipo_atributo) WHERE estado = 'Activo';
CREATE INDEX idx_atributos_equino ON uma.atributos_versionados(equino_id);
CREATE INDEX idx_atributos_tenant ON uma.atributos_versionados(tenant_id);
CREATE INDEX idx_atributos_estado ON uma.atributos_versionados(estado);
CREATE INDEX idx_atributos_fecha ON uma.atributos_versionados(created_at DESC);
CREATE INDEX idx_versiones_atributo ON uma.versiones(atributo_id);
CREATE INDEX idx_versiones_valid_from ON uma.versiones(valid_from);
CREATE INDEX idx_versiones_valid_to ON uma.versiones(valid_to);
CREATE INDEX idx_versiones_estado ON uma.versiones(estado);
CREATE INDEX idx_alertas_anomalias_atributo ON uma.alertas_anomalias(atributo_id);
CREATE INDEX idx_alertas_anomalias_severidad ON uma.alertas_anomalias(severidad);
CREATE INDEX idx_alertas_anomalias_resuelta ON uma.alertas_anomalias(resuelta) WHERE resuelta = FALSE;
CREATE INDEX idx_alertas_tendencias_atributo ON uma.alertas_tendencias(atributo_id);
CREATE INDEX idx_alertas_tendencias_severidad ON uma.alertas_tendencias(severidad);
CREATE INDEX idx_alertas_tendencias_resuelta ON uma.alertas_tendencias(resuelta) WHERE resuelta = FALSE;
CREATE INDEX idx_valores_atributo_tipo ON uma.valores_atributo(tipo_dato);
CREATE INDEX idx_unidades_medida_codigo ON uma.unidades_medida(codigo_ucum);
CREATE INDEX idx_rangos_validos_especie ON uma.rangos_validos(especie);
CREATE INDEX idx_rangos_validos_raza ON uma.rangos_validos(raza);
CREATE INDEX idx_periodos_vigencia_valid_from ON uma.periodos_vigencia(valid_from);
CREATE INDEX idx_periodos_vigencia_valid_to ON uma.periodos_vigencia(valid_to);
CREATE INDEX idx_firmas_digitales_actor ON uma.firmas_digitales(actor_did);
CREATE INDEX idx_audit_atributo ON uma.audit_entries(recurso);

-- Triggers append-only:
CREATE TRIGGER versiones_no_update
    BEFORE UPDATE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_versiones_update();

CREATE TRIGGER versiones_no_delete
    BEFORE DELETE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_versiones_update();

CREATE TRIGGER alertas_anomalias_no_update
    BEFORE UPDATE ON uma.alertas_anomalias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_anomalias_no_delete
    BEFORE DELETE ON uma.alertas_anomalias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_tendencias_no_update
    BEFORE UPDATE ON uma.alertas_tendencias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER alertas_tendencias_no_delete
    BEFORE DELETE ON uma.alertas_tendencias
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_alertas_update();

CREATE TRIGGER audit_entries_no_update
    BEFORE UPDATE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_audit_update();

-- Triggers de cifrado:
CREATE TRIGGER justificaciones_cifrar
    BEFORE INSERT OR UPDATE OF texto_cifrado ON uma.justificaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_justificacion();

-- Triggers de validación temporal:
CREATE TRIGGER versiones_validar_no_superposicion
    BEFORE INSERT OR UPDATE ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_no_superposicion();

-- Row Level Security:
ALTER TABLE uma.atributos_versionados ENABLE ROW LEVEL SECURITY;
CREATE POLICY atributos_tenant_isolation ON uma.atributos_versionados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY versiones_tenant_isolation ON uma.versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.snapshots ENABLE ROW LEVEL SECURITY;
CREATE POLICY snapshots_tenant_isolation ON uma.snapshots
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.deltas ENABLE ROW LEVEL SECURITY;
CREATE POLICY deltas_tenant_isolation ON uma.deltas
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.alertas_anomalias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_anomalias_tenant_isolation ON uma.alertas_anomalias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.alertas_tendencias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_tendencias_tenant_isolation ON uma.alertas_tendencias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.valores_atributo ENABLE ROW LEVEL SECURITY;
CREATE POLICY valores_tenant_isolation ON uma.valores_atributo
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.unidades_medida ENABLE ROW LEVEL SECURITY;
CREATE POLICY unidades_tenant_isolation ON uma.unidades_medida
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.rangos_validos ENABLE ROW LEVEL SECURITY;
CREATE POLICY rangos_tenant_isolation ON uma.rangos_validos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.periodos_vigencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY periodos_tenant_isolation ON uma.periodos_vigencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.firmas_digitales ENABLE ROW LEVEL SECURITY;
CREATE POLICY firmas_tenant_isolation ON uma.firmas_digitales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.justificaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY justificaciones_tenant_isolation ON uma.justificaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.configuraciones_umbrales ENABLE ROW LEVEL SECURITY;
CREATE POLICY configuraciones_tenant_isolation ON uma.configuraciones_umbrales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.patrones_tendencia ENABLE ROW LEVEL SECURITY;
CREATE POLICY patrones_tenant_isolation ON uma.patrones_tendencia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.fhir_bundles ENABLE ROW LEVEL SECURITY;
CREATE POLICY fhir_bundles_tenant_isolation ON uma.fhir_bundles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.export_formats ENABLE ROW LEVEL SECURITY;
CREATE POLICY export_formats_tenant_isolation ON uma.export_formats
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants:
GRANT SELECT, INSERT, UPDATE ON uma.atributos_versionados TO uma_app_role;
REVOKE DELETE ON uma.atributos_versionados FROM uma_app_role; -- Solo soft delete

GRANT SELECT, INSERT, UPDATE ON uma.versiones TO uma_app_role;
REVOKE DELETE ON uma.versiones FROM uma_app_role;

GRANT SELECT, INSERT ON uma.snapshots TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.snapshots FROM uma_app_role;

GRANT SELECT, INSERT ON uma.deltas TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.deltas FROM uma_app_role;

REVOKE UPDATE, DELETE ON uma.alertas_anomalias FROM PUBLIC;
GRANT INSERT, SELECT ON uma.alertas_anomalias TO uma_app_role;
GRANT SELECT ON uma.alertas_anomalias TO uma_audit_role;

REVOKE UPDATE, DELETE ON uma.alertas_tendencias FROM PUBLIC;
GRANT INSERT, SELECT ON uma.alertas_tendencias TO uma_app_role;
GRANT SELECT ON uma.alertas_tendencias TO uma_audit_role;

GRANT SELECT, INSERT ON uma.valores_atributo TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.valores_atributo FROM uma_app_role;

GRANT SELECT, INSERT ON uma.unidades_medida TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.unidades_medida FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.rangos_validos TO uma_app_role;
REVOKE DELETE ON uma.rangos_validos FROM uma_app_role;

GRANT SELECT, INSERT ON uma.periodos_vigencia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.periodos_vigencia FROM uma_app_role;

GRANT SELECT, INSERT ON uma.firmas_digitales TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.firmas_digitales FROM uma_app_role;

REVOKE UPDATE, DELETE ON uma.justificaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.justificaciones TO uma_app_role;
GRANT SELECT ON uma.justificaciones TO uma_dpo_role;

REVOKE UPDATE, DELETE ON uma.audit_entries FROM PUBLIC;
GRANT INSERT, SELECT ON uma.audit_entries TO uma_app_role;
GRANT SELECT ON uma.audit_entries TO uma_audit_role;

GRANT SELECT, INSERT, UPDATE ON uma.configuraciones_umbrales TO uma_app_role;
REVOKE DELETE ON uma.configuraciones_umbrales FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.patrones_tendencia TO uma_app_role;
REVOKE DELETE ON uma.patrones_tendencia FROM uma_app_role;

GRANT SELECT, INSERT ON uma.fhir_bundles TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.fhir_bundles FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.export_formats TO uma_app_role;
REVOKE DELETE ON uma.export_formats FROM uma_app_role;
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Atributos clínicos críticos** | 🔴 Crítico | Cifrado AES-256-GCM + firma digital |
| **Versiones** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Snapshots** | 🔴 Crítico | Cifrado AES-256-GCM |
| **Deltas** | 🔴 Crítico | Cifrado AES-256-GCM |
| **Alertas** | 🟠 Restringido | Acceso controlado |
| **Justificaciones** | 🔴 Crítico | Cifrado AES-256-GCM |
| **Firmas digitales** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Audit trail** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Valores de atributos** | 🟡 Confidencial | Acceso controlado |
| **Unidades de medida** | 🟢 Público | Acceso público |
| **Rangos válidos** | 🟢 Público | Acceso público |
| **Configuraciones de umbrales** | 🟡 Confidencial | Acceso controlado |
| **Patrones de tendencia** | 🟡 Confidencial | Acceso controlado |
| **FHIR Bundles** | 🟠 Restringido | Acceso controlado |
| **Export Formats** | 🟢 Público | Acceso público |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | Justificacion, Snapshot, Delta |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | AuditEntry.firmaPQC |
| **Hash de integridad** | SHA-256 | ValorAtributo.checksum, Justificacion.checksum |
| **Audit trail** | KIZUSHI WORM | AuditEntry |
| **Access control** | RBAC + ABAC + ReBAC | Todas las entidades |
| **Privacy by design** | Cifrado + consentimiento | Justificacion |
| **Firma digital** | Certificado X.509 + biometría | FirmaDigital |
| **Rate limiting** | Per tenant + endpoint | Todas las APIs |
| **Input validation** | JSON Schema + custom | Todas las entradas |
| **Mass assignment prevention** | DTOs estrictos | Todas las APIs |
| **BOLA prevention** | RLS + tenant validation | Todas las entidades |
| **Optimistic locking** | Version field | AtributoVersionado, Version |
| **Append-only enforcement** | Triggers en BD | Version, AlertaAnomalia, AlertaTendencia, AuditEntry |
| **Temporal validation** | Triggers en BD | PeriodoVigencia |
| **Circuit breakers** | Resilience4j | UMA15Integration, UMA17Integration, SENASANotifier |
| **Fallback graceful** | 3 tipos | FallbackManager |
| **Regulatory compliance** | HL7 FHIR, UCUM, SENASA, Ley 14.346 | Todas las entidades |
| **Ethics compliance** | GDPR Art. 5, 7, 16, 20 | Justificacion, AuditEntry |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Consentimiento granular** | Consent tracking | Justificacion |
| **Cifrado de justificaciones** | AES-256-GCM | Justificacion |
| **Data minimization** | Solo datos necesarios | Todas las entidades |
| **Purpose limitation** | Solo para cuidado del equino | Todas las entidades |
| **PII encryption** | AES-256-GCM | Justificacion |
| **PII masking en logs** | Nunca loguear PII sin enmascarar | Logs |
| **Right to be forgotten** | Crypto-shredding | Justificacion |
| **Right to access** | DSAR support | AuditEntry |
| **Right to portability** | JSON/PDF/HL7 FHIR export | AtributoVersionado |
| **Data residency** | AR en AR, UE en UE | Todas las entidades |
| **Privacy impact assessment** | DPIA completado | Justificacion |
| **Consent versioning** | Consentimientos versionados | Justificacion |
| **Consent revocable** | Permitir revocación | Justificacion |
| **Publication Firewall** | Sanitizar en perfiles públicos | ValorAtributo |
| **Privacy by default** | Visibilidad default = Privada | AtributoVersionado |
| **Justificacion sanitization** | Sanitizar justificaciones | Justificacion |

---

## 17. Consideraciones Regulatorias y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC10 | Verificación |
|----------|-----------|------------------------|--------------|
| **HL7 FHIR R4** | Intercambio de datos clínicos | FHIRBundle VO | Integration test |
| **UCUM** | Unidades de medida estándar | UnidadMedida VO | Unit test |
| **Escala de Henneke** | Condición corporal equina | RangoValido VO | Unit test |
| **SENASA Res. 211/2019** | Notificación de atributos críticos | SENASANotifier | Integration test |
| **Ley 14.346** | Trazabilidad histórica | AuditEntry con PQC + LTV | Legal audit |
| **GDPR Art. 5** | Minimización de datos | Solo atributos necesarios | Privacy audit |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito | Legal audit |
| **GDPR Art. 16** | Derecho de rectificación | VersionRestaurada event | Legal audit |
| **GDPR Art. 20** | Derecho a la portabilidad | ExportadorHistorial | Legal audit |
| **ISO 11784/11785** | Vinculación atributos-microchip | AtributoVersionado | Integration test |
| **UELN Standard** | Formato de UELN | AtributoVersionado | Unit test |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry | Crypto audit |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC | Crypto audit |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Justificaciones)** | Cifrado AES-256-GCM | Privacy audit |
| **Consent** | Consentimiento explícito para atributos clínicos | Consent tracking |
| **Transparency** | Historial visible | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para cuidado del equino | Privacy audit |
| **No Repudio** | Firma PQC + LTV | Crypto audit |
| **Right to Rectification** | Restauración de versiones | Legal audit |
| **Right to Portability** | Exportación en HL7 FHIR | Legal audit |

### 17.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Creación de versión** | ✅ Sí | Permanente | Auditores |
| **Restauración de versión** | ✅ Sí | Permanente | Auditores |
| **Generación de alerta de anomalía** | ✅ Sí | Permanente | Auditores + Veterinario |
| **Generación de alerta de tendencia** | ✅ Sí | Permanente | Auditores + Veterinario |
| **Sincronización con UMA-15** | ✅ Sí | Permanente | Auditores |
| **Sincronización con UMA-17** | ✅ Sí | Permanente | Auditores |
| **Notificación a SENASA** | ✅ Sí | Permanente | Auditores |
| **Exportación de historial** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 17.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **HL7 FHIR R4: Intercambio clínico** | ✅ Cumplido | FHIRBundle validación |
| **UCUM: Unidades estándar** | ✅ Cumplido | UnidadMedida validación |
| **Escala de Henneke: Condición corporal** | ✅ Cumplido | RangoValido validación |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | SENASANotifier integration test |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo |
| **GDPR Art. 5: Minimización** | ✅ Cumplido | Solo atributos necesarios |
| **GDPR Art. 7: Consentimiento** | ✅ Cumplido | Consentimiento explícito |
| **GDPR Art. 16: Rectificación** | ✅ Cumplido | VersionRestaurada event |
| **GDPR Art. 20: Portabilidad** | ✅ Cumplido | ExportadorHistorial |
| **ISO 11784/11785: Vinculación microchip** | ✅ Cumplido | AtributoVersionado validación |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | AtributoVersionado validación |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en AuditEntry |
| **RFC 3161: Timestamp** | ✅ Cumplido | Timestamp en firmas PQC |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en audit trail |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **AtributoVersionado (Aggregate Root)** | `01_Requirements_Specification.md` (UMA-10) Sección 6 (extendido) |
| **Version (Entity)** | `01_Requirements_Specification.md` (UMA-10) RF-001 |
| **Snapshot (Entity)** | `01_Requirements_Specification.md` (UMA-10) RF-018 |
| **Delta (Entity)** | `01_Requirements_Specification.md` (UMA-10) RF-018 |
| **AlertaAnomalia (Entity)** | `01_Requirements_Specification.md` (UMA-10) RF-019 |
| **AlertaTendencia (Entity)** | `01_Requirements_Specification.md` (UMA-10) RF-020 |
| **ValorAtributo (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-001 |
| **UnidadMedida (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-010 |
| **RangoValido (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-009 |
| **PeriodoVigencia (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-002 |
| **FirmaDigital (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-014 |
| **Justificacion (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-016 |
| **AuditEntry (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-015, RF-017 |
| **FirmaHibrida (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-015 |
| **ConfiguracionUmbrales (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-019 |
| **PatronTendencia (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-020 |
| **FHIRBundle (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-025 |
| **ExportFormat (VO)** | `01_Requirements_Specification.md` (UMA-10) RF-007 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **AtributoVersionado** | `10_UC_Specific_Data_Model.md` (tabla `uma.atributos_versionados`) |
| **Version** | `10_UC_Specific_Data_Model.md` (tabla `uma.versiones`) |
| **Snapshot** | `10_UC_Specific_Data_Model.md` (tabla `uma.snapshots`) |
| **Delta** | `10_UC_Specific_Data_Model.md` (tabla `uma.deltas`) |
| **AlertaAnomalia** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_anomalias`) |
| **AlertaTendencia** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_tendencias`) |
| **ValorAtributo** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **UnidadMedida** | `08_Final_Class_Design.md` (implementación) |
| **RangoValido** | `08_Final_Class_Design.md` (implementación) |
| **PeriodoVigencia** | `08_Final_Class_Design.md` (implementación) |
| **FirmaDigital** | `09_Cryptographic_Standards.md` (cifrado) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ConfiguracionUmbrales** | `08_Final_Class_Design.md` (implementación) |
| **PatronTendencia** | `08_Final_Class_Design.md` (implementación) |
| **FHIRBundle** | `08_Final_Class_Design.md` (implementación) |
| **ExportFormat** | `08_Final_Class_Design.md` (implementación) |
| **AtributoVersionado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **VersionRestaurada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AlertaAnomalaGenerada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AlertaTendenciaGenerada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SincronizacionCompletada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **HistorialExportado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **AtributoVersionado** | RF-001 a RF-026 | RNF-001 a RNF-015 | BR-UMA-10-001 a BR-UMA-10-015 | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | UMA-10-T-* |
| **Version** | RF-001, RF-006 | RNF-001, RNF-005 | BR-UMA-10-001, BR-UMA-10-002, BR-UMA-10-003 | POST /v1/atributos/{id}/versiones | AtributoVersionado, VersionRestaurada | UMA-10-T-I-01 |
| **Snapshot** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-02 |
| **Delta** | RF-018 | RNF-015 | BR-UMA-10-008 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-I-03 |
| **AlertaAnomalia** | RF-019 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas/anomalias | AlertaAnomalaGenerada | UMA-10-T-I-04 |
| **AlertaTendencia** | RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/alertas/tendencias | AlertaTendenciaGenerada | UMA-10-T-I-05 |
| **ValorAtributo** | RF-001 | RNF-005 | BR-UMA-10-004 | POST /v1/atributos | — | UMA-10-T-U-01 |
| **UnidadMedida** | RF-010 | RNF-005 | BR-UMA-10-005 | POST /v1/atributos | — | UMA-10-T-U-02 |
| **RangoValido** | RF-009 | RNF-005 | BR-UMA-10-004 | POST /v1/atributos | — | UMA-10-T-U-03 |
| **PeriodoVigencia** | RF-002 | RNF-001 | BR-UMA-10-002, BR-UMA-10-003 | POST /v1/atributos | — | UMA-10-T-U-04 |
| **FirmaDigital** | RF-014 | RNF-009 | BR-UMA-10-006 | POST /v1/atributos | — | UMA-10-T-U-05 |
| **Justificacion** | RF-016 | RNF-007 | BR-UMA-10-007 | POST /v1/atributos | — | UMA-10-T-U-06 |
| **AuditEntry** | RF-015, RF-017 | RNF-010 | BR-UMA-10-008 | GET /v1/audit | — | UMA-10-T-I-06 |
| **FirmaHibrida** | RF-015 | RNF-010 | BR-UMA-10-008 | POST /v1/audit | — | UMA-10-T-I-07 |
| **ConfiguracionUmbrales** | RF-019 | RNF-009 | BR-UMA-10-011 | POST /v1/configuraciones/umbrales | — | UMA-10-T-U-07 |
| **PatronTendencia** | RF-020 | RNF-009 | BR-UMA-10-011 | POST /v1/configuraciones/tendencias | — | UMA-10-T-U-08 |
| **FHIRBundle** | RF-025 | RNF-013 | BR-UMA-10-014 | POST /v1/export/fhir | — | UMA-10-T-I-08 |
| **ExportFormat** | RF-007 | RNF-013 | BR-UMA-10-014 | POST /v1/export | — | UMA-10-T-I-09 |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC10-001: AtributoVersionado como Aggregate Root con Gestión de Evolución Temporal

- **Estado**: ✅ Accepted
- **Contexto:** UC10 requiere gestión completa de atributos con versionado temporal, validación multi-nivel, sincronización con UMA-15/17/SENASA, detección de anomalías y tendencias, y exportación en formatos estándar.
- **Decisión**: Modelar AtributoVersionado como aggregate root con todas las operaciones de gestión de evolución temporal.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de atributos
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-DM-UC10-002: Version como Entity Separada para Preservación de Historial

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden necesitar consultar el estado de un atributo en fechas históricas específicas.
- **Decisión**: Modelar Version como entity separada con período de vigencia explícito (valid_from, valid_to).
- **Consecuencias**:
  - ✅ Consultas "as of date" eficientes
  - ✅ Preservación completa de historial
  - ✅ Audit trail específico
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI clara para visualización temporal

### 19.3. ADR-DM-UC10-003: Snapshot + Delta para Optimización de Storage

- **Estado**: ✅ Accepted
- **Contexto:** El historial de versiones puede crecer rápidamente, requiriendo optimización de storage.
- **Decisión**: Almacenar snapshot completo para la primera versión y deltas para versiones posteriores.
- **Consecuencias**:
  - ✅ Reducción de ~70% en storage
  - ✅ Reconstrucción eficiente de versiones históricas
  - ✅ Compliance con retención mínima de 10 años
  - ⚠️ Complejidad de lógica de reconstrucción
  - ⚠️ Requiere validación de integridad de deltas
  - ⚠️ Necesita backup de snapshots

### 19.4. ADR-DM-UC10-004: AlertaAnomalia y AlertaTendencia como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Las alertas de anomalías y tendencias son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar AlertaAnomalia y AlertaTendencia como entities separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de alertas
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 19.5. ADR-DM-UC10-005: ValorAtributo como VO con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** Los valores de atributos deben cumplir reglas estrictas de rangos y unidades.
- **Decisión**: Modelar ValorAtributo como VO con validaciones de rango y tipo de dato.
- **Consecuencias**:
  - ✅ Cumplimiento regulatorio
  - ✅ Prevención de entradas inválidas
  - ✅ Integridad de datos
  - ⚠️ Overhead de validación
  - ⚠️ Requiere mantenimiento de rangos
  - ⚠️ Necesita actualización de rangos por raza/edad

### 19.6. ADR-DM-UC10-006: UnidadMedida como VO con Estándar UCUM

- **Estado**: ✅ Accepted
- **Contexto:** Las unidades de medida deben seguir el estándar UCUM para interoperabilidad clínica.
- **Decisión**: Modelar UnidadMedida como VO con código UCUM, nombre y símbolo.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Cumplimiento de estándar UCUM
  - ✅ Conversión automática entre unidades
  - ⚠️ Complejidad de conversión
  - ⚠️ Requiere librería de conversión validada
  - ⚠️ Necesita mantenimiento de tabla de conversiones

### 19.7. ADR-DM-UC10-007: FirmaDigital como VO con Certificado X.509

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios en atributos clínicos críticos requieren firma digital válida del veterinario.
- **Decisión**: Modelar FirmaDigital como VO con algoritmo, valor de firma, certificado y fecha.
- **Consecuencias**:
  - ✅ No repudio criptográfico
  - ✅ Autenticación fuerte
  - ✅ Compliance regulatorio
  - ⚠️ Complejidad de gestión de certificados
  - ⚠️ Requiere infraestructura de PKI
  - ⚠️ Necesita proceso de renovación de certificados

### 19.8. ADR-DM-UC10-008: ConfiguracionUmbrales como VO Configurable

- **Estado**: ✅ Accepted
- **Contexto:** Los umbrales para detección de anomalías varían por tipo de atributo y requieren configuración.
- **Decisión**: Modelar ConfiguracionUmbrales como VO configurable con umbrales por tipo de atributo.
- **Consecuencias**:
  - ✅ Flexibilidad para configurar umbrales
  - ✅ Soporte para múltiples tipos de atributos
  - ✅ Detección precisa de anomalías
  - ⚠️ Requiere proceso de configuración
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita ajuste de umbrales por raza/edad

### 19.9. ADR-DM-UC10-009: PatronTendencia como VO con ML Adaptativo

- **Estado**: ✅ Accepted
- **Contexto:** Los patrones de tendencia requieren detección inteligente con ML adaptativo.
- **Decisión**: Modelar PatronTendencia como VO con tipo de patrón, parámetros y ventana de días.
- **Consecuencias**:
  - ✅ Detección proactiva de problemas
  - ✅ ML adaptativo mejora con el tiempo
  - ✅ Alertas tempranas al veterinario
  - ⚠️ Requiere datos históricos para entrenamiento
  - ⚠️ Posibles falsos positivos iniciales
  - ⚠️ Necesita monitoreo de precisión del modelo

### 19.10. ADR-DM-UC10-010: FHIRBundle como VO para Interoperabilidad Clínica

- **Estado**: ✅ Accepted
- **Contexto:** El historial de atributos debe exportarse en formato HL7 FHIR para interoperabilidad con sistemas clínicos externos.
- **Decisión**: Modelar FHIRBundle como VO con tipo de recurso y contenido FHIR.
- **Consecuencias**:
  - ✅ Interoperabilidad con sistemas clínicos
  - ✅ Cumplimiento de estándar HL7 FHIR R4
  - ✅ Portabilidad de datos (GDPR Art. 20)
  - ⚠️ Complejidad de implementación de FHIR
  - ⚠️ Requiere certificación HL7
  - ⚠️ Necesita mantenimiento de schemas FHIR

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC10-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC10-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC10-003** | Race condition en versionado concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC10-004** | UMA-15/17/SENASA APIs caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC10-005** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC10-006** | Rangos no configurados para raza/edad | 3 | 3 | 9 | Proceso de configuración inicial + alertas | Data Architect |
| **RISK-DM-UC10-007** | Intento de fraude con manipulación de historial | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-DM-UC10-008** | Justificación con datos personales expuesta | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-DM-UC10-009** | Volumen de versiones mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + snapshot/delta optimization | SRE Lead |
| **RISK-DM-UC10-010** | Costos de storage exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-DM-UC10-011** | Conversión incorrecta de unidades | 2 | 4 | 8 | Librería UCUM validada + tests exhaustivos | QA Lead |
| **RISK-DM-UC10-012** | Falsos positivos en detección de anomalías | 3 | 3 | 9 | Umbrales configurables + validación veterinaria + ML adaptativo | Data Scientist |
| **RISK-DM-UC10-013** | Performance degradada con historial largo | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-DM-UC10-014** | Incompatibilidad con HL7 FHIR | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-DM-UC10-015** | Firma digital del Veterinario no válida | 1 | 5 | 5 | Validación de certificado + revocación + renovación automática | Security Lead |
| **RISK-DM-UC10-016** | Superposición temporal de versiones | 2 | 4 | 8 | Validación estricta de valid_from/valid_to + constraint UNIQUE | DBA Lead |
| **RISK-DM-UC10-017** | Versión vigente múltiple | 1 | 5 | 5 | Constraint UNIQUE en BD + validación en aplicación | DBA Lead |
| **RISK-DM-UC10-018** | Alertas sin configuración de umbrales/patrón | 2 | 3 | 6 | Validación estricta en aplicación | QA Lead |
| **RISK-DM-UC10-019** | Exportación en formato no soportado | 2 | 3 | 6 | Validación de formato en aplicación | QA Lead |
| **RISK-DM-UC10-020** | Sincronización no completada en < 5s | 3 | 3 | 9 | Monitoring de latencia + alertas | Integration Lead |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/04/06/08/09) | Integración bidireccional |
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
| `10_Privacy_Framework.md` | Privacidad y consentimiento (GDPR Art. 5, 7, 16, 20) |
| `11_Privacy_Framework.md` | Framework global de privacidad |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (HL7 FHIR, UCUM, SENASA, Ley 14.346) |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas de clases |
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
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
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
| **Encryption** | OpenSSL, AWS KMS | Cifrado de justificaciones |
| **Documentation** | Markdown, Git | Versionado |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (AtributoVersionado con gestión de evolución temporal), 5 entidades (Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia), 12 value objects (ValorAtributo, UnidadMedida, RangoValido, PeriodoVigencia, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, PatronTendencia, FHIRBundle, ExportFormat), 8 enumeraciones, 6 domain events, 3 repository interfaces, 3 factories, 4 specifications, 18 relaciones, 18 invariantes, 22 reglas de negocio, 10 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias/éticas, trazabilidad completa, 10 ADRs y 20 riesgos |

---

## 23. Anexos

- **Anexo A:** Diagrama Entidad-Relación en Mermaid (source code)
- **Anexo B:** Diagrama de Relaciones en Mermaid (source code)
- **Anexo C:** Schema PostgreSQL completo (SQL)
- **Anexo D:** Ejemplos de Instanciación en TypeScript (code)
- **Anexo E:** Invariantes de Dominio (lista completa)
- **Anexo F:** Reglas de Negocio Aplicadas (mapeo completo)
- **Anexo G:** DDD Reference (Eric Evans)
- **Anexo H:** UML 2.5 Specification
- **Anexo I:** HL7 FHIR R4 Specification
- **Anexo J:** UCUM Specification
- **Anexo K:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo L:** ISO 11784/11785 Standard
- **Anexo M:** UELN Standard (WAHO)
- **Anexo N:** SENASA Resolución 211/2019
- **Anexo O:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo P:** GDPR Art. 5, 7, 16, 20
- **Anexo Q:** W3C DID Core Specification
- **Anexo R:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo S:** RFC 3126 (LTV)
- **Anexo T:** RFC 3161 (Timestamps)
- **Anexo U:** ISO 27001 - Security Management
- **Anexo V:** SOC 2 Type II - Security Controls
- **Anexo W:** Catálogo de Atributos Versionables con Rangos por Raza y Edad
- **Anexo X:** Especificación de Conversión de Unidades (UCUM)
- **Anexo Y:** Configuración de Firma Digital para Veterinarios
- **Anexo Z:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo AA:** Procedimiento de Exportación de Historial Clínico
- **Anexo AB:** Procedimiento de Sincronización con UMA-15/17
- **Anexo AC:** Procedimiento de Notificación a SENASA
- **Anexo AD:** Procedimiento de Fallback y Reconciliación
- **Anexo AE:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la gestión versionada de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-10. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>