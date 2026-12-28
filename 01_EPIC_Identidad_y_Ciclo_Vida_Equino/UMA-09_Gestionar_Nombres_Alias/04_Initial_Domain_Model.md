# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad regulatoria y ética  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (erDiagram nativo)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama Entidad-Relación Inicial (Mermaid)](#5-diagrama-entidad-relación-inicial-mermaid)
- [6. Aggregate Root: Nombre (Gestión de Identidad Nominal)](#6-aggregate-root-nombre-gestión-de-identidad-nominal)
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

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-09: Gestionar Nombres y Alias**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia), este UC introduce **nuevas entidades de dominio** específicas del proceso de gestión de identidad nominal, con particularidades únicas:

- **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos
- **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO)
- **Verificación externa** de unicidad con APIs de Stud Books
- **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres)
- **Autenticación fuerte** con MFA para cambios críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Fallback asíncrono** cuando APIs externas no responden
- **Integración bidireccional** con Stud Books oficiales
- **Prevención de fraude** mediante auditoría criptográfica
- **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-09
2. **Identificar entidades y value objects** específicos de gestión de identidad nominal
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse durante la gestión
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar procesamiento asíncrono** con sincronización con Stud Book
10. **Modelar versionado** de nombres con preservación de historial
11. **Modelar integración bidireccional** con Stud Books
12. **Modelar protección especial** de datos sensibles (justificaciones, datos personales)

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-07 | UMA-08 | UMA-09 |
|---------|--------|--------|--------|
| **Aggregate Root** | Importacion (proceso de importación) | Foto (gestión multimedia) | **Nombre (gestión de identidad nominal)** |
| **Operación principal** | Bulk Import + Transform | Upload + Validate + Encrypt + Associate | **Manage + Validate + Sync + Audit** |
| **Volumen** | Miles/millones | Miles de fotos | **1-5 cambios por equino** |
| **Multi-formato** | Sí | Sí (JPEG, PNG, HEIC, WebP, TIFF) | **Sí (oficial, alias, apodo)** |
| **Async processing** | Sí | Sí (miniaturas, hash perceptual) | **Sí (sincronización con Stud Book)** |
| **Cifrado** | Sí (datos legacy) | Sí (fotos + GPS) | **Sí (justificaciones)** |
| **Validación externa** | Sí (UMA-03/04/05) | Sí (CDN, S3, UMA-15/16) | **Sí (Stud Book API)** |
| **MFA obligatorio** | No | No | **Sí (cambios oficiales)** |
| **Justificación obligatoria** | No | No | **Sí (mín. 50 caracteres)** |
| **Lista negra de palabras** | No | No | **Sí (WAHO)** |
| **Historial inmutable** | Sí | Sí | **Sí (KIZUSHI)** |
| **Fallback graceful** | Sí (3 fallbacks) | Sí (3 fallbacks) | **Sí (1 fallback: Stud Book)** |
| **Bidirectional Integration** | Sí (UMA-03/04/05) | Sí (UMA-15/16) | **Sí (Stud Book API)** |
| **Regulatory compliance** | Exhaustivo | Exhaustivo | **Exhaustivo** (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 5/16) |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Nombre (con gestión de identidad nominal)
- ✅ **4 Entidades nuevas**: Nombre, Alias, HistorialNombre, SolicitudCambioNombre
- ✅ **10 Value Objects**: TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida
- ✅ **7 Enumeraciones**: TipoNombreEnum, EstadoNombreEnum, EstadoSolicitudEnum, TipoValidacionEnum, ResultadoValidacionEnum, TipoCambioEnum, FuenteValidacionEnum
- ✅ **6 Domain Events**: NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado
- ✅ **2 Repository Interfaces**: NombreRepository, SolicitudCambioRepository
- ✅ **2 Factories**: NombreFactory, SolicitudCambioFactory
- ✅ **3 Specifications**: NombreValido, JustificacionSuficiente, UnicidadGlobal
- ✅ **15 Relaciones** con cardinalidades
- ✅ **15 Invariantes de dominio** específicas del UC
- ✅ **20 Reglas de negocio** aplicadas
- ✅ **8 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + KIZUSHI)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, GDPR Art. 5 y 16)
- ✅ **Consideraciones regulatorias y éticas** (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)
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
| `01_Requirements_Specification.md` (UMA-09) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-09) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | **Complementa**: flujos de control |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07/08) | **Integración bidireccional**: validación de equinos, Stud Books |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `03_Business_Rules_Catalog.md` (EPIC) | **Reglas**: BR-UMA-09-001 a BR-UMA-09-010 |
| `04_Identifier_Standards.md` (EPIC) | **Estándares**: ISO 11784/11785, UELN, SENASA, WAHO |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 5 y 16) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC09 |
|--------|-------------------|
| **Aggregate Root** | Nombre (controla proceso de gestión de identidad nominal) |
| **Entity** | Alias, HistorialNombre, SolicitudCambioNombre |
| **Value Object** | TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida |
| **Domain Event** | NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado |
| **Repository** | NombreRepository, SolicitudCambioRepository (interfaces) |
| **Factory** | NombreFactory, SolicitudCambioFactory |
| **Service (Domain)** | NombreService, ValidacionService, HistorialService |
| **Service (Application)** | NombreCoordinator, ValidadorNombres, SincronizadorStudBook, GestorJustificaciones, GestorListaNegra, GestorHistorial, GestorSolicitudes, FallbackManager |
| **Specification** | NombreValido, JustificacionSuficiente, UnicidadGlobal |
| **Strategy** | Validadores específicos por Stud Book |
| **Circuit Breaker** | StudBookIntegration |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | HistorialNombre con triggers de prevención |
| **Fallback** | FallbackManager para sincronización con Stud Book |
| **Bidirectional Integration** | StudBookIntegration |
| **Soft Delete + Cuarentena** | AliasManager con desactivación lógica |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos
- **ER Diagram**: Relaciones entre entidades

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **WAHO Naming Rules** | Reglas de nomenclatura de nombres oficiales |
| **ISO 11784/11785** | Vinculación nombre-microchip |
| **UELN Standard** | Formato de UELN en nombres |
| **SENASA Res. 211/2019** | Documentación oficial de nombres |
| **Ley 14.346** | Trazabilidad histórica, registro obligatorio |
| **GDPR Art. 5** | Minimización de datos en justificaciones |
| **GDPR Art. 16** | Derecho de rectificación de nombres |
| **W3C DID Core** | Identidad descentralizada en audit trail |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 18 Principios

| # | Principio | Descripción | Implementación en UC09 |
|---|-----------|-------------|----------------------|
| **DM1** | **Aggregate-Centric** | Nombre es el aggregate root | Todas las operaciones de gestión nominal pasan por Nombre |
| **DM2** | **Immutability by Default** | VOs son inmutables | TextoNombre, Justificacion, ValidacionResultado son inmutables |
| **DM3** | **Value Object Richness** | Conceptos del dominio son VOs | ListaNegra, PrefijoCriadero, ReglasNomenclatura |
| **DM4** | **Explicit Invariants** | Invariantes de dominio explícitas | 15 invariantes documentadas |
| **DM5** | **Domain Events** | Cambios emiten eventos | 6 eventos específicos de UC09 |
| **DM6** | **Privacy by Design** | Privacidad integrada en el modelo | GDPR Art. 5 y 16 para justificaciones |
| **DM7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en audit trail |
| **DM8** | **Identity-Aware** | Procesos de identidad modelados explícitamente | Nombre, Alias, HistorialNombre |
| **DM9** | **Validation-Aware** | Validaciones multi-nivel modeladas | ValidadorNombres, ListaNegra, ReglasNomenclatura |
| **DM10** | **Async-Processing-Aware** | Procesamiento asíncrono modelado | SincronizacionStudBook |
| **DM11** | **Audit-Aware** | Auditoría inmutable modelada | HistorialNombre, AuditEntry |
| **DM12** | **Regulatory Compliance** | Cumple regulaciones de nomenclatura | WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **DM13** | **Ethics Compliance** | Cumple estándares éticos | GDPR Art. 5 y 16 |
| **DM14** | **Interoperability** | Compatible con estándares externos | Stud Book API, WAHO |
| **DM15** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM16** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (Stud Book) |
| **DM17** | **Bidirectional Integration** | Integración con Stud Books | Eventos con StudBookIntegration |
| **DM18** | **History Preservation** | Preservación de historial inmutable | HistorialNombre con append-only |

### 3.2. Comparación: Modelo UMA-07 vs. UMA-08 vs. UMA-09

| Aspecto | UMA-07 | UMA-08 | UMA-09 |
|---------|--------|--------|--------|
| **Operación** | Bulk Import + Transform | Upload + Validate + Encrypt + Associate | **Manage + Validate + Sync + Audit** |
| **Entidades** | 9 | 6 | **4** (+ Nombre, Alias, HistorialNombre, SolicitudCambioNombre) |
| **Value Objects** | 12 | 11 | **10** (+ TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida) |
| **Enumeraciones** | 8 | 8 | **7** (+ TipoNombreEnum, EstadoNombreEnum, EstadoSolicitudEnum, TipoValidacionEnum, ResultadoValidacionEnum, TipoCambioEnum, FuenteValidacionEnum) |
| **Domain Events** | 12 | 6 | **6** (NombreRegistrado, AliasRegistrado, SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada, NombrePrincipalCambiado) |
| **Repositories** | 3 | 2 | **2** (NombreRepository, SolicitudCambioRepository) |
| **Factories** | 3 | 2 | **2** (NombreFactory, SolicitudCambioFactory) |
| **Specifications** | 4 | 3 | **3** (NombreValido, JustificacionSuficiente, UnicidadGlobal) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC09 en el Modelo del EPIC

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

    subgraph UC09["UC09: Subconjunto Usado"]
        Nombre["Nombre<br/>(Aggregate Root)"]
        Alias["Alias"]
        HistorialNombre["HistorialNombre"]
        SolicitudCambio["SolicitudCambioNombre"]
    end

    subgraph Integration["Integracion Bidireccional"]
        UMA01["UMA-01<br/>(Creacion ID)"]
        UMA02["UMA-02<br/>(Creacion NN)"]
        UMA03["UMA-03<br/>(Regularizacion)"]
        UMA04["UMA-04<br/>(Gestion IDs)"]
        UMA05["UMA-05<br/>(Deteccion Duplicados)"]
        UMA06["UMA-06<br/>(Registro Nacimiento)"]
        UMA07["UMA-07<br/>(Importacion Masiva)"]
        UMA08["UMA-08<br/>(Resena Grafica)"]
        StudBook["Stud Book API<br/>(Externo)"]
    end

    Equino -->|"Tiene nombres asociados"| Nombre
    Nombre -->|"Tiene alias"| Alias
    Nombre -->|"Tiene historial"| HistorialNombre
    Nombre -->|"Tiene solicitudes de cambio"| SolicitudCambio

    UMA01 -->|"Provee modelo de equino"| Nombre
    UMA02 -->|"Provee modelo de equino NN"| Nombre
    UMA03 -->|"Regulariza equinos"| Nombre
    UMA04 -->|"Gestiona IDs"| Nombre
    UMA05 -->|"Detecta duplicados"| Nombre
    UMA06 -->|"Provee modelo de nacimiento"| Nombre
    UMA07 -->|"Importa equinos legacy"| Nombre
    UMA08 -->|"Provee modelo multimedia"| Nombre

    Nombre -->|"Solicita validacion externa"| StudBook
    StudBook -->|"Confirma disponibilidad"| Nombre

    classDef epic fill:#34495e,stroke:#2c3e50,color:#ecf0f1
    classDef uc09 fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef integration fill:#3498db,stroke:#2980b9,color:#fff

    class Equino,Identificador,Propietario,Genealogia,DocumentoEquino,AtributoVersionado,HistorialEstados,HistorialIdentificadores epic
    class Nombre,Alias,HistorialNombre,SolicitudCambio uc09
    class UMA01,UMA02,UMA03,UMA04,UMA05,UMA06,UMA07,UMA08,StudBook integration
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC09) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 4 | 6+ (+ GestorListaNegra, GestorPrefijos) |
| **Value Objects** | 10 | 12+ (+ SugerenciaNombre, RechazoMotivo) |
| **Enumeraciones** | 7 | 9+ (+ TipoRechazoEnum, PrioridadValidacionEnum) |
| **Relaciones** | 15 | 20+ |
| **Invariantes** | 15 | 20+ |
| **Domain Events** | 6 | 10+ |

---

## 5. Diagrama Entidad-Relación Inicial (Mermaid)

### 5.1. Diagrama Completo

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ NOMBRE : "tiene"
    NOMBRE ||--o{ ALIAS : "tiene"
    NOMBRE ||--o{ HISTORIAL_NOMBRE : "registra"
    NOMBRE ||--o{ SOLICITUD_CAMBIO : "genera"
    NOMBRE ||--|| TEXTO_NOMBRE : "contiene"
    NOMBRE ||--|| PREFIJO_CRIADERO : "puede tener"
    NOMBRE ||--|| VALIDACION_RESULTADO : "sometido a"
    ALIAS ||--|| TEXTO_NOMBRE : "contiene"
    HISTORIAL_NOMBRE ||--|| AUDIT_ENTRY : "registrado en"
    SOLICITUD_CAMBIO ||--|| JUSTIFICACION : "contiene"
    SOLICITUD_CAMBIO ||--|| VALIDACION_RESULTADO : "sometido a"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    VALIDACION_RESULTADO ||--o{ LISTA_NEGRA : "valida contra"
    VALIDACION_RESULTADO ||--|| REGLAS_NOMENCLATURA : "aplica"
    SOLICITUD_CAMBIO ||--o| STUD_BOOK_REF : "sincroniza con"

    EQUINO {
        uuid id PK
        string did_definitivo UK
        string nombre_comun
        string estado_vital
        uuid tenant_id FK
        integer version
    }

    NOMBRE {
        uuid id PK
        uuid equino_id FK
        uuid texto_nombre_id FK
        uuid prefijo_criadero_id FK
        uuid validacion_resultado_id FK
        string tipo_nombre
        string estado
        boolean es_principal
        uuid tenant_id
        integer version
        datetime created_at
        datetime updated_at
        datetime deactivated_at
    }

    ALIAS {
        uuid id PK
        uuid nombre_id FK
        uuid texto_nombre_id FK
        string estado
        uuid tenant_id
        datetime created_at
        datetime deactivated_at
    }

    HISTORIAL_NOMBRE {
        uuid id PK
        uuid nombre_id FK
        uuid audit_entry_id FK
        string tipo_cambio
        string nombre_anterior
        string nombre_nuevo
        datetime fecha_cambio
        uuid actor_did
        uuid tenant_id
    }

    SOLICITUD_CAMBIO {
        uuid id PK
        uuid nombre_id FK
        uuid justificacion_id FK
        uuid validacion_resultado_id FK
        uuid stud_book_ref_id FK
        string estado
        string nombre_solicitado
        datetime fecha_solicitud
        datetime fecha_resolucion
        uuid actor_did
        uuid tenant_id
        integer version
    }

    TEXTO_NOMBRE {
        uuid id PK
        string texto
        integer longitud
        string checksum
        boolean es_oficial
        uuid tenant_id
    }

    JUSTIFICACION {
        uuid id PK
        string texto_cifrado
        integer longitud
        string checksum
        uuid tenant_id
    }

    PREFIJO_CRIADERO {
        uuid id PK
        string prefijo
        string criadero_nombre
        uuid criadero_id
        uuid tenant_id
    }

    VALIDACION_RESULTADO {
        uuid id PK
        string resultado
        string tipo_validacion
        string fuente_validacion
        json detalles
        datetime fecha_validacion
        uuid tenant_id
    }

    LISTA_NEGRA {
        uuid id PK
        string palabra
        string categoria
        boolean activa
        datetime fecha_actualizacion
        uuid tenant_id
    }

    REGLAS_NOMENCLATURA {
        uuid id PK
        string stud_book
        integer longitud_minima
        integer longitud_maxima
        string caracteres_permitidos
        json palabras_reservadas
        uuid tenant_id
    }

    ANIO_NACIMIENTO {
        uuid id PK
        integer anio
        uuid equino_id FK
        uuid tenant_id
    }

    STUD_BOOK_REF {
        uuid id PK
        string stud_book_id
        string referencia_externa
        string estado_sincronizacion
        datetime fecha_sincronizacion
        uuid tenant_id
    }

    AUDIT_ENTRY {
        uuid id PK
        string actor_did
        string accion
        string recurso
        datetime fecha
        json firma_pqc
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
```

### 5.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Nombre | Operación en UC09 |
|---------|------|-------------|------------------------|-------------------|
| **equinos** | Aggregate Root (EPIC) | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **nombres** | Entity principal | Gestión de nombres oficiales y alias | 1 | **CRUD completo** |
| **alias** | Entity | Alias internos de un nombre | 0..* | INSERT + UPDATE |
| **historial_nombres** | Entity (append-only) | Registro histórico inmutable de cambios | 0..* | INSERT (append-only) |
| **solicitudes_cambio** | Entity | Solicitudes de cambio de nombre oficial | 0..* | INSERT + UPDATE |
| **textos_nombre** | Value Object | Texto del nombre con validaciones | 1 | INSERT |
| **justificaciones** | Value Object | Justificación cifrada del cambio | 0..1 | INSERT |
| **prefijos_criadero** | Value Object | Prefijo de criadero del nombre | 0..1 | INSERT |
| **validaciones_resultado** | Value Object | Resultado de validación | 0..* | INSERT |
| **lista_negra** | Value Object | Palabras prohibidas | 0..* | INSERT + UPDATE |
| **reglas_nomenclatura** | Value Object | Reglas por Stud Book | 0..* | INSERT |
| **anios_nacimiento** | Value Object | Año de nacimiento del equino | 0..1 | INSERT |
| **stud_book_refs** | Value Object | Referencia externa en Stud Book | 0..1 | INSERT + UPDATE |
| **audit_entries** | Value Object (append-only) | Entrada de audit trail inmutable | 0..* | INSERT (append-only) |
| **firmas_hibridas** | Value Object | Firma PQC + LTV | 0..* | INSERT |

### 5.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **TextoNombre** | nombres | texto_nombre_id | UUID FK | Referencia a texto del nombre |
| **Justificacion** | solicitudes_cambio | justificacion_id | UUID FK | Referencia a justificación |
| **PrefijoCriadero** | nombres | prefijo_criadero_id | UUID FK | Referencia a prefijo |
| **ValidacionResultado** | nombres | validacion_resultado_id | UUID FK | Referencia a resultado |
| **ListaNegra** | lista_negra | (tabla) | Tabla | Palabras prohibidas |
| **ReglasNomenclatura** | reglas_nomenclatura | (tabla) | Tabla | Reglas por Stud Book |
| **AnioNacimiento** | anios_nacimiento | (tabla) | Tabla | Año de nacimiento |
| **StudBookRef** | stud_book_refs | (tabla) | Tabla | Referencia externa |
| **AuditEntry** | audit_entries | (tabla) | Tabla | Entrada de audit |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Firma PQC + LTV |

---

## 6. Aggregate Root: Nombre (Gestión de Identidad Nominal)

### 6.1. Descripción

**Nombre** es el **Aggregate Root** del caso de uso UMA-09. Representa un nombre oficial o alias de un equino con toda su metadata, historial, solicitudes de cambio y validaciones. El aggregate controla todas las transacciones relacionadas con la gestión de identidad nominal, incluyendo validación, sincronización con Stud Book, auditoría y preservación de historial.

**Responsabilidades:**

1. Gestionar el ciclo de vida completo del nombre (registro, cambio, desactivación)
2. Validar formato, longitud y caracteres permitidos
3. Validar contra lista negra de palabras prohibidas
4. Validar prefijo de criadero si aplica
5. Verificar unicidad local (tenant) y externa (Stud Book)
6. Gestionar solicitudes de cambio con justificación obligatoria
7. Gestionar alias internos con límites
8. Preservar historial inmutable de cambios
9. Sincronizar con Stud Book externo (con fallback asíncrono)
10. Emitir eventos de dominio para trazabilidad
11. Mantener audit trail inmutable con firmas PQC + LTV
12. Integrar con Stud Books para validación externa
13. Manejar fallbacks graceful ante fallos externos
14. Cumplir estándares WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `textoNombre` | TextoNombre | ✅ | Texto del nombre | VO válido |
| `prefijoCriadero` | PrefijoCriadero | ❌ | Prefijo de criadero | VO válido |
| `validacionResultado` | ValidacionResultado | ✅ | Resultado de validación | VO válido |
| `tipoNombre` | TipoNombreEnum | ✅ | Tipo de nombre (oficial, alias, apodo) | Enum válido |
| `estado` | EstadoNombreEnum | ✅ | Estado actual del nombre | Enum válido |
| `esPrincipal` | boolean | ✅ | Si es el nombre principal visible | true/false |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deactivatedAt` | DateTime | ❌ | Fecha de desactivación | Null si activo |
| `alias` | Alias[] | ✅ | Lista de alias asociados | Audit trail |
| `historial` | HistorialNombre[] | ✅ | Historial de cambios | Audit trail |
| `solicitudesCambio` | SolicitudCambioNombre[] | ✅ | Solicitudes de cambio | Audit trail |
| `domainEvents` | DomainEvent[] | ✅ | Eventos de dominio pendientes | Event sourcing |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar nombre | UUID, NombreRepository | Result<Nombre, Error> | NombreNoEncontradoError |
| `registrarNombre(texto, tipo)` | Registrar nuevo nombre | TextoNombre, TipoNombreEnum | Result<void, Error> | NombreInvalidoError |
| `solicitarCambio(nuevoNombre, justificacion)` | Solicitar cambio de nombre | TextoNombre, Justificacion | Result<SolicitudCambioNombre, Error> | JustificacionInsuficienteError |
| `aprobarCambio(solicitudId)` | Aprobar solicitud de cambio | UUID | Result<void, Error> | SolicitudNoEncontradaError |
| `rechazarCambio(solicitudId, motivo)` | Rechazar solicitud de cambio | UUID, string | Result<void, Error> | SolicitudNoEncontradaError |
| `agregarAlias(texto)` | Agregar alias al nombre | TextoNombre | Result<void, Error> | LimiteAliasExcedidoError |
| `desactivarAlias(aliasId)` | Desactivar alias | UUID | Result<void, Error> | AliasNoEncontradoError |
| `establecerPrincipal()` | Establecer como nombre principal | — | Result<void, Error> | NombreNoElegibleError |
| `desactivar()` | Desactivar nombre | — | Result<void, Error> | NombreYaDesactivadoError |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC09-001** | Texto válido | El texto del nombre debe cumplir reglas de nomenclatura | `textoNombre.validar()` |
| **INV-UC09-002** | Longitud correcta | Longitud entre 2 y 50 caracteres | `textoNombre.longitud >= 2 AND <= 50` |
| **INV-UC09-003** | Caracteres permitidos | Solo letras, números, espacios y guiones | `textoNombre.soloCaracteresPermitidos()` |
| **INV-UC09-004** | No es número puro | No puede consistir solo en números | `!textoNombre.esNumeroPuro()` |
| **INV-UC09-005** | No contiene palabra prohibida | No contiene palabras de lista negra | `!textoNombre.contienePalabraProhibida()` |
| **INV-UC09-006** | Prefijo válido | Si tiene criadero, prefijo es correcto | `prefijoCriadero == null OR prefijoCriadero.validar()` |
| **INV-UC09-007** | Unicidad local | No hay otro nombre igual en el tenant | `nombres.all(n => n.texto != nombre.texto OR n.id == nombre.id)` |
| **INV-UC09-008** | Unicidad global | No hay otro nombre igual en Stud Book para ese año | `studBook.verificarUnicidad()` |
| **INV-UC09-009** | Audit trail completo | Todas las operaciones están registradas | `historial.length >= operacionesRealizadas` |
| **INV-UC09-010** | Eventos sellados | Todos los eventos están firmados con PQC | `historial.all(h => h.auditEntry.firmaPQC.valida())` |
| **INV-UC09-011** | Tenant isolation | El nombre está aislado por tenant | `nombres.all(n => n.tenantId == nombre.tenantId)` |
| **INV-UC09-012** | Equino válido | El equino asociado existe y está activo | `equinoId != null AND equino.estado == Activo` |
| **INV-UC09-013** | Alias límite | Máximo 5 alias activos | `alias.filter(a => a.estado == Activo).length <= 5` |
| **INV-UC09-014** | Alias únicos | Los alias son únicos por tenant | `alias.allUnique(a => a.textoNombre.texto)` |
| **INV-UC09-015** | Nombre principal único | Solo un nombre principal por equino | `equino.nombres.filter(n => n.esPrincipal).length <= 1` |

---

## 7. Entidades del UC

### 7.1. Nombre (Aggregate Root)

Ya descrita en sección 6.

### 7.2. Alias

**Descripción:** Representa un alias interno de un nombre. Permite identificación operativa sin afectar el nombre oficial.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombreId` | UUID | ✅ | FK a Nombre | UUID válido |
| `textoNombre` | TextoNombre | ✅ | Texto del alias | VO válido |
| `estado` | EstadoNombreEnum | ✅ | Estado del alias | Enum válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |
| `deactivatedAt` | DateTime | ❌ | Fecha de desactivación | >= createdAt |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombreId, texto)` | Factory method | UUID, TextoNombre | Result<Alias, Error> |
| `desactivar()` | Desactivar alias | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ALIAS-001** | Texto válido | El texto del alias debe cumplir reglas |
| **INV-ALIAS-002** | Longitud correcta | Longitud entre 2 y 50 caracteres |
| **INV-ALIAS-003** | Unicidad en tenant | No hay otro alias igual en el tenant |
| **INV-ALIAS-004** | Fecha desactivación consistente | deactivatedAt >= createdAt |

---

### 7.3. HistorialNombre

**Descripción:** Representa un registro histórico inmutable de un cambio de nombre. Append-only para garantizar trazabilidad completa.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombreId` | UUID | ✅ | FK a Nombre | UUID válido |
| `auditEntryId` | UUID | ✅ | FK a AuditEntry | UUID válido |
| `tipoCambio` | TipoCambioEnum | ✅ | Tipo de cambio | Enum válido |
| `nombreAnterior` | string | ❌ | Nombre anterior | Nullable |
| `nombreNuevo` | string | ✅ | Nombre nuevo | No vacío |
| `fechaCambio` | DateTime | ✅ | Fecha del cambio | No futura |
| `actorDID` | DID | ✅ | DID del actor | DID válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombreId, auditEntryId, tipoCambio, nombreAnterior, nombreNuevo, actorDID)` | Factory method | UUID, UUID, TipoCambioEnum, string?, string, DID | Result<HistorialNombre, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-HIST-001** | Append-only | No se permite UPDATE ni DELETE |
| **INV-HIST-002** | Nombre nuevo no vacío | nombreNuevo no vacío |
| **INV-HIST-003** | Fecha válida | fechaCambio <= NOW() |
| **INV-HIST-004** | Actor DID válido | actorDID ~ '^did:hayate:' |
| **INV-HIST-005** | Audit entry vinculado | auditEntryId != null |

**Nota:** Esta entidad es append-only. Los triggers de BD previenen UPDATE y DELETE.

---

### 7.4. SolicitudCambioNombre

**Descripción:** Representa una solicitud de cambio de nombre oficial, con justificación obligatoria y estado de aprobación.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombreId` | UUID | ✅ | FK a Nombre | UUID válido |
| `justificacionId` | UUID | ✅ | FK a Justificacion | UUID válido |
| `validacionResultadoId` | UUID | ✅ | FK a ValidacionResultado | UUID válido |
| `studBookRefId` | UUID | ❌ | FK a StudBookRef | UUID válido |
| `estado` | EstadoSolicitudEnum | ✅ | Estado de la solicitud | Enum válido |
| `nombreSolicitado` | string | ✅ | Nombre solicitado | No vacío |
| `fechaSolicitud` | DateTime | ✅ | Fecha de solicitud | No futura |
| `fechaResolucion` | DateTime | ❌ | Fecha de resolución | >= fechaSolicitud |
| `actorDID` | DID | ✅ | DID del actor | DID válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `version` | integer | ✅ | Versión (optimistic locking) | >= 0 |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombreId, justificacionId, validacionResultadoId, nombreSolicitado, actorDID)` | Factory method | UUID, UUID, UUID, string, DID | Result<SolicitudCambioNombre, Error> |
| `aprobar()` | Aprobar solicitud | — | Result<void, Error> |
| `rechazar(motivo)` | Rechazar solicitud | string | Result<void, Error> |
| `marcarPendienteValidacionExterna()` | Marcar como pendiente de validación externa | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-SOL-001** | Justificación obligatoria | justificacionId != null |
| **INV-SOL-002** | Nombre solicitado no vacío | nombreSolicitado no vacío |
| **INV-SOL-003** | Fecha solicitud válida | fechaSolicitud <= NOW() |
| **INV-SOL-004** | Fecha resolución consistente | fechaResolucion == null OR fechaResolucion >= fechaSolicitud |
| **INV-SOL-005** | Estado aprobado implica fecha | estado == Aprobado → fechaResolucion != null |
| **INV-SOL-006** | Estado rechazado implica fecha | estado == Rechazado → fechaResolucion != null |
| **INV-SOL-007** | Actor DID válido | actorDID ~ '^did:hayate:' |

---

## 8. Value Objects del UC

### 8.1. TextoNombre

**Descripción:** Representa el texto de un nombre con validaciones de formato, longitud y caracteres.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `texto` | string | Texto del nombre | 1-50 chars |
| `longitud` | integer | Longitud del texto | >= 2, <= 50 |
| `checksum` | string | SHA-256 del texto | 64 chars hex |
| `esOficial` | boolean | Si es nombre oficial | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(texto, esOficial)` | Factory method | Result<TextoNombre, Error> |
| `validar()` | Validar texto | boolean |
| `contienePalabraProhibida(listaNegra)` | Verificar lista negra | boolean |
| `esNumeroPuro()` | Verificar si es número puro | boolean |
| `soloCaracteresPermitidos()` | Verificar caracteres | boolean |

**Ejemplo:**

```typescript
const texto = TextoNombre.crear('HF Esperanza', true);
console.log(texto.texto); // "HF Esperanza"
console.log(texto.validar()); // true
console.log(texto.contienePalabraProhibida(listaNegra)); // false
```

---

### 8.2. Justificacion

**Descripción:** Representa la justificación cifrada de un cambio de nombre.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `textoCifrado` | string | Texto cifrado con AES-256-GCM | No vacío |
| `longitud` | integer | Longitud del texto original | >= 50, <= 1000 |
| `checksum` | string | SHA-256 del texto original | 64 chars hex |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(texto)` | Factory method (cifra automáticamente) | Result<Justificacion, Error> |
| `validarLongitud()` | Validar longitud | boolean |
| `descifrar(clave)` | Descifrar texto | Result<string, Error> |

---

### 8.3. ValidacionResultado

**Descripción:** Representa el resultado de una validación de nombre.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `resultado` | ResultadoValidacionEnum | Resultado (Válido, Inválido, Pendiente) | Enum válido |
| `tipoValidacion` | TipoValidacionEnum | Tipo (Formato, ListaNegra, UnicidadLocal, UnicidadGlobal, Prefijo) | Enum válido |
| `fuenteValidacion` | FuenteValidacionEnum | Fuente (Local, StudBook) | Enum válido |
| `detalles` | JSONB | Detalles de la validación | JSON válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(resultado, tipo, fuente, detalles)` | Factory method | Result<ValidacionResultado, Error> |
| `esValido()` | Verificar si es válido | boolean |
| `esPendiente()` | Verificar si está pendiente | boolean |

---

### 8.4. ListaNegra

**Descripción:** Representa una palabra prohibida en la lista negra.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `palabra` | string | Palabra prohibida | No vacío |
| `categoria` | string | Categoría (Reservada, Ofensiva, Marca, etc.) | No vacío |
| `activa` | boolean | Si está activa | true/false |
| `fechaActualizacion` | DateTime | Fecha de última actualización | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(palabra, categoria)` | Factory method | Result<ListaNegra, Error> |
| `desactivar()` | Desactivar palabra | Result<void, Error> |

---

### 8.5. PrefijoCriadero

**Descripción:** Representa el prefijo de criadero de un nombre.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `prefijo` | string | Prefijo (ej. "HF") | 1-10 chars |
| `criaderoNombre` | string | Nombre del criadero | No vacío |
| `criaderoId` | UUID | ID del criadero | UUID válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(prefijo, criaderoNombre, criaderoId)` | Factory method | Result<PrefijoCriadero, Error> |
| `validar()` | Validar prefijo | boolean |

---

### 8.6. ReglasNomenclatura

**Descripción:** Representa las reglas de nomenclatura de un Stud Book específico.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `studBook` | string | Stud Book (WAHO, JockeyClub, etc.) | No vacío |
| `longitudMinima` | integer | Longitud mínima | >= 2 |
| `longitudMaxima` | integer | Longitud máxima | <= 50 |
| `caracteresPermitidos` | string | Regex de caracteres permitidos | Regex válido |
| `palabrasReservadas` | JSONB | Lista de palabras reservadas | JSON válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(studBook, longitudMinima, longitudMaxima, caracteresPermitidos, palabrasReservadas)` | Factory method | Result<ReglasNomenclatura, Error> |
| `validar(texto)` | Validar texto contra reglas | Result<ValidacionResultado, Error> |

---

### 8.7. AnioNacimiento

**Descripción:** Representa el año de nacimiento de un equino, usado para verificación de unicidad global.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `anio` | integer | Año de nacimiento | >= 1950, <= año actual |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(anio)` | Factory method | Result<AnioNacimiento, Error> |
| `validar()` | Validar año | boolean |

---

### 8.8. StudBookRef

**Descripción:** Representa la referencia externa en un Stud Book.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `studBookId` | string | ID del Stud Book | No vacío |
| `referenciaExterna` | string | Referencia externa | No vacío |
| `estadoSincronizacion` | string | Estado (Sincronizado, Pendiente, Fallido) | Enum válido |
| `fechaSincronizacion` | DateTime | Fecha de sincronización | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(studBookId, referenciaExterna)` | Factory method | Result<StudBookRef, Error> |
| `marcarSincronizado()` | Marcar como sincronizado | Result<void, Error> |
| `marcarPendiente()` | Marcar como pendiente | Result<void, Error> |
| `marcarFallido()` | Marcar como fallido | Result<void, Error> |

---

### 8.9. AuditEntry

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

### 8.10. FirmaHibrida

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

## 9. Enumeraciones

### 9.1. TipoNombreEnum

| Valor | Descripción |
|-------|-------------|
| `Oficial` | Nombre oficial registrado en Stud Book |
| `Alias` | Alias interno del santuario |
| `Apodo` | Apodo informal |

### 9.2. EstadoNombreEnum

| Valor | Descripción |
|-------|-------------|
| `Activo` | Nombre activo |
| `Desactivado` | Nombre desactivado |
| `PendienteValidacion` | Pendiente de validación externa |

### 9.3. EstadoSolicitudEnum

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Solicitud pendiente de revisión |
| `Aprobado` | Solicitud aprobada |
| `Rechazado` | Solicitud rechazada |
| `PendienteValidacionExterna` | Pendiente de validación de Stud Book |

### 9.4. TipoValidacionEnum

| Valor | Descripción |
|-------|-------------|
| `Formato` | Validación de formato |
| `ListaNegra` | Validación contra lista negra |
| `UnicidadLocal` | Validación de unicidad en tenant |
| `UnicidadGlobal` | Validación de unicidad en Stud Book |
| `Prefijo` | Validación de prefijo de criadero |

### 9.5. ResultadoValidacionEnum

| Valor | Descripción |
|-------|-------------|
| `Valido` | Validación exitosa |
| `Invalido` | Validación fallida |
| `Pendiente` | Validación pendiente |

### 9.6. TipoCambioEnum

| Valor | Descripción |
|-------|-------------|
| `Registro` | Registro inicial |
| `Cambio` | Cambio de nombre |
| `AliasAgregado` | Alias agregado |
| `AliasDesactivado` | Alias desactivado |
| `PrincipalEstablecido` | Nombre principal establecido |
| `Desactivacion` | Desactivación de nombre |

### 9.7. FuenteValidacionEnum

| Valor | Descripción |
|-------|-------------|
| `Local` | Validación local |
| `StudBook` | Validación de Stud Book |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ NOMBRE : "tiene"
    NOMBRE ||--o{ ALIAS : "tiene"
    NOMBRE ||--o{ HISTORIAL_NOMBRE : "registra"
    NOMBRE ||--o{ SOLICITUD_CAMBIO : "genera"
    NOMBRE ||--|| TEXTO_NOMBRE : "contiene"
    NOMBRE ||--o| PREFIJO_CRIADERO : "puede tener"
    NOMBRE ||--|| VALIDACION_RESULTADO : "sometido a"
    ALIAS ||--|| TEXTO_NOMBRE : "contiene"
    HISTORIAL_NOMBRE ||--|| AUDIT_ENTRY : "registrado en"
    SOLICITUD_CAMBIO ||--|| JUSTIFICACION : "contiene"
    SOLICITUD_CAMBIO ||--|| VALIDACION_RESULTADO : "sometido a"
    SOLICITUD_CAMBIO ||--o| STUD_BOOK_REF : "sincroniza con"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    VALIDACION_RESULTADO ||--o{ LISTA_NEGRA : "valida contra"
    VALIDACION_RESULTADO ||--|| REGLAS_NOMENCLATURA : "aplica"

    EQUINO {
        uuid id PK
        string did_definitivo UK
    }

    NOMBRE {
        uuid id PK
        uuid equino_id FK
        string tipo_nombre
        string estado
        boolean es_principal
    }

    ALIAS {
        uuid id PK
        uuid nombre_id FK
        string estado
    }

    HISTORIAL_NOMBRE {
        uuid id PK
        uuid nombre_id FK
        string tipo_cambio
    }

    SOLICITUD_CAMBIO {
        uuid id PK
        uuid nombre_id FK
        string estado
        string nombre_solicitado
    }

    TEXTO_NOMBRE {
        uuid id PK
        string texto
        integer longitud
    }

    JUSTIFICACION {
        uuid id PK
        string texto_cifrado
        integer longitud
    }

    PREFIJO_CRIADERO {
        uuid id PK
        string prefijo
    }

    VALIDACION_RESULTADO {
        uuid id PK
        string resultado
        string tipo_validacion
    }

    LISTA_NEGRA {
        uuid id PK
        string palabra
        string categoria
    }

    REGLAS_NOMENCLATURA {
        uuid id PK
        string stud_book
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

    STUD_BOOK_REF {
        uuid id PK
        string stud_book_id
        string estado_sincronizacion
    }
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → Nombre** | Asociación | 1..* | Un equino tiene múltiples nombres | Siempre |
| **Nombre → Alias** | Composición | 0..* | Un nombre tiene múltiples alias | Audit trail |
| **Nombre → HistorialNombre** | Composición | 0..* | Un nombre tiene historial de cambios | Audit trail |
| **Nombre → SolicitudCambio** | Composición | 0..* | Un nombre tiene solicitudes de cambio | Audit trail |
| **Nombre → TextoNombre** | Asociación | 1..1 | Un nombre tiene un texto | Siempre |
| **Nombre → PrefijoCriadero** | Asociación | 0..1 | Un nombre puede tener prefijo | Si criadero |
| **Nombre → ValidacionResultado** | Asociación | 1..1 | Un nombre tiene resultado de validación | Siempre |
| **Alias → TextoNombre** | Asociación | 1..1 | Un alias tiene un texto | Siempre |
| **HistorialNombre → AuditEntry** | Asociación | 1..1 | Un historial tiene audit entry | Siempre |
| **SolicitudCambio → Justificacion** | Asociación | 1..1 | Una solicitud tiene justificación | Siempre |
| **SolicitudCambio → ValidacionResultado** | Asociación | 1..1 | Una solicitud tiene resultado | Siempre |
| **SolicitudCambio → StudBookRef** | Asociación | 0..1 | Una solicitud puede tener ref Stud Book | Si sincronizada |
| **AuditEntry → FirmaHibrida** | Asociación | 1..1 | Un audit entry tiene firma | Siempre |
| **ValidacionResultado → ListaNegra** | Asociación | 0..* | Una validación consulta lista negra | Si aplica |
| **ValidacionResultado → ReglasNomenclatura** | Asociación | 1..1 | Una validación aplica reglas | Siempre |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC09-001** | Texto válido | El texto del nombre debe cumplir reglas de nomenclatura | `textoNombre.validar()` | 🔴 Crítica |
| **INV-UC09-002** | Longitud correcta | Longitud entre 2 y 50 caracteres | `textoNombre.longitud >= 2 AND <= 50` | 🔴 Crítica |
| **INV-UC09-003** | Caracteres permitidos | Solo letras, números, espacios y guiones | `textoNombre.soloCaracteresPermitidos()` | 🔴 Crítica |
| **INV-UC09-004** | No es número puro | No puede consistir solo en números | `!textoNombre.esNumeroPuro()` | 🟠 Alta |
| **INV-UC09-005** | No contiene palabra prohibida | No contiene palabras de lista negra | `!textoNombre.contienePalabraProhibida()` | 🔴 Crítica |
| **INV-UC09-006** | Prefijo válido | Si tiene criadero, prefijo es correcto | `prefijoCriadero == null OR prefijoCriadero.validar()` | 🟠 Alta |
| **INV-UC09-007** | Unicidad local | No hay otro nombre igual en el tenant | `nombres.all(n => n.texto != nombre.texto OR n.id == nombre.id)` | 🔴 Crítica |
| **INV-UC09-008** | Unicidad global | No hay otro nombre igual en Stud Book para ese año | `studBook.verificarUnicidad()` | 🔴 Crítica |
| **INV-UC09-009** | Audit trail completo | Todas las operaciones están registradas | `historial.length >= operacionesRealizadas` | 🔴 Crítica |
| **INV-UC09-010** | Eventos sellados | Todos los eventos están firmados con PQC | `historial.all(h => h.auditEntry.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC09-011** | Tenant isolation | El nombre está aislado por tenant | `nombres.all(n => n.tenantId == nombre.tenantId)` | 🔴 Crítica |
| **INV-UC09-012** | Equino válido | El equino asociado existe y está activo | `equinoId != null AND equino.estado == Activo` | 🔴 Crítica |
| **INV-UC09-013** | Alias límite | Máximo 5 alias activos | `alias.filter(a => a.estado == Activo).length <= 5` | 🟠 Alta |
| **INV-UC09-014** | Alias únicos | Los alias son únicos por tenant | `alias.allUnique(a => a.textoNombre.texto)` | 🟠 Alta |
| **INV-UC09-015** | Nombre principal único | Solo un nombre principal por equino | `equino.nombres.filter(n => n.esPrincipal).length <= 1` | 🟠 Alta |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc09.ts
class InvarianteUC09 {
  public static asegurarTextoValido(texto: TextoNombre): void {
    if (!texto.validar()) {
      throw new InvarianteVioladoError(`Texto invalido: ${texto.texto}`);
    }
  }

  public static asegurarLongitudCorrecta(texto: TextoNombre): void {
    if (texto.longitud < 2 || texto.longitud > 50) {
      throw new InvarianteVioladoError(`Longitud fuera de rango: ${texto.longitud}`);
    }
  }

  public static asegurarCaracteresPermitidos(texto: TextoNombre): void {
    if (!texto.soloCaracteresPermitidos()) {
      throw new InvarianteVioladoError('Caracteres no permitidos en el nombre');
    }
  }

  public static asegurarNoNumeroPuro(texto: TextoNombre): void {
    if (texto.esNumeroPuro()) {
      throw new InvarianteVioladoError('El nombre no puede ser solo números');
    }
  }

  public static asegurarSinPalabraProhibida(texto: TextoNombre, listaNegra: ListaNegra[]): void {
    if (texto.contienePalabraProhibida(listaNegra)) {
      throw new InvarianteVioladoError('El nombre contiene una palabra prohibida');
    }
  }

  public static asegurarPrefijoValido(prefijo: PrefijoCriadero | null): void {
    if (prefijo && !prefijo.validar()) {
      throw new InvarianteVioladoError('Prefijo de criadero inválido');
    }
  }

  public static asegurarUnicidadLocal(nombre: Nombre, nombres: Nombre[]): void {
    const duplicado = nombres.find(n => 
      n.textoNombre.texto === nombre.textoNombre.texto && 
      n.tenantId === nombre.tenantId && 
      n.id !== nombre.id
    );
    if (duplicado) {
      throw new InvarianteVioladoError('Nombre duplicado en el tenant');
    }
  }

  public static asegurarUnicidadGlobal(nombre: Nombre, studBook: StudBookAPI): void {
    if (!studBook.verificarUnicidad(nombre.textoNombre.texto, nombre.anioNacimiento)) {
      throw new InvarianteVioladoError('Nombre duplicado en el Stud Book');
    }
  }

  public static asegurarAuditTrailCompleto(historial: HistorialNombre[], operacionesRealizadas: number): void {
    if (historial.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }

  public static asegurarEventosSellados(historial: HistorialNombre[]): void {
    const sinFirmar = historial.filter(h => !h.auditEntry.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }

  public static asegurarTenantIsolation(nombre: Nombre, tenantId: UUID): void {
    if (nombre.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Nombre debe pertenecer al mismo tenant');
    }
  }

  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }

  public static asegurarLimiteAlias(alias: Alias[]): void {
    const activos = alias.filter(a => a.estado === EstadoNombreEnum.Activo);
    if (activos.length > 5) {
      throw new InvarianteVioladoError('Máximo 5 alias activos permitidos');
    }
  }

  public static asegurarAliasUnicos(alias: Alias[]): void {
    const textos = alias.map(a => a.textoNombre.texto);
    const unicos = new Set(textos);
    if (unicos.size !== textos.length) {
      throw new InvarianteVioladoError('Los alias deben ser únicos por tenant');
    }
  }

  public static asegurarNombrePrincipalUnico(nombres: Nombre[]): void {
    const principales = nombres.filter(n => n.esPrincipal);
    if (principales.length > 1) {
      throw new InvarianteVioladoError('Solo un nombre principal por equino');
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC09

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-09-001** | Longitud mínima y máxima | `TextoNombre.longitud >= 2 AND <= 50` |
| **BR-UMA-09-002** | Caracteres permitidos | `TextoNombre.soloCaracteresPermitidos()` |
| **BR-UMA-09-003** | Prohibición de números puros | `!TextoNombre.esNumeroPuro()` |
| **BR-UMA-09-004** | Lista negra de palabras | `ListaNegra` entity + `TextoNombre.contienePalabraProhibida()` |
| **BR-UMA-09-005** | Unicidad en año de nacimiento | `StudBookAPI.verificarUnicidad()` |
| **BR-UMA-09-006** | Prefijo de criadero | `PrefijoCriadero` entity + validación |
| **BR-UMA-09-007** | Justificación de cambio | `Justificacion.longitud >= 50` |
| **BR-UMA-09-008** | Límite de alias | `Alias[].length <= 5` activos |
| **BR-UMA-09-009** | Unicidad de alias interno | `Alias[].allUnique(a => a.textoNombre.texto)` |
| **BR-UMA-09-010** | Fallback de validación externa | `SolicitudCambio.estado = PendienteValidacionExterna` si timeout |

### 12.2. Reglas Específicas de UC09

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC09-001** | Gestión de identidad nominal | `Nombre` entity |
| **BR-UC09-002** | Soporte multi-tipo (oficial, alias, apodo) | `TipoNombreEnum` |
| **BR-UC09-003** | Procesamiento asíncrono | `SincronizadorStudBook` async |
| **BR-UC09-004** | Validación multi-nivel | `ValidadorNombres` con múltiples validadores |
| **BR-UC09-005** | Verificación externa con Stud Book | `StudBookIntegration` |
| **BR-UC09-006** | Justificación obligatoria | `Justificacion` entity con longitud mínima |
| **BR-UC09-007** | MFA para cambios oficiales | `SHUGO.MFA` en `SolicitudCambio` |
| **BR-UC09-008** | Historial inmutable | `HistorialNombre` append-only |
| **BR-UC09-009** | Auditoría criptográfica | `AuditEntry` con `FirmaHibrida` |
| **BR-UC09-010** | Fallback asíncrono | `FallbackManager` con Stud Book |
| **BR-UC09-011** | Integración bidireccional con Stud Book | `StudBookIntegration` |
| **BR-UC09-012** | Prevención de fraude | Audit trail + MFA + justificación |
| **BR-UC09-013** | Preservación de historial | `HistorialNombre` append-only |
| **BR-UC09-014** | Desactivación lógica | `Alias.estado = Desactivado` (soft delete) |
| **BR-UC09-015** | Nombre principal único | `Nombre.esPrincipal` con constraint |
| **BR-UC09-016** | Cumplimiento WAHO | `ReglasNomenclatura.studBook = WAHO` |
| **BR-UC09-017** | Cumplimiento ISO 11784/11785 | Vinculación nombre-microchip |
| **BR-UC09-018** | Cumplimiento UELN | Formato de UELN en nombres |
| **BR-UC09-019** | Cumplimiento SENASA Res. 211/2019 | Documentación oficial |
| **BR-UC09-020** | Cumplimiento Ley 14.346 | Trazabilidad histórica |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc09.ts
class ReglasNegocioUC09 {
  // BR-UC09-001: Gestión de identidad nominal
  public static async registrarNombre(
    texto: TextoNombre,
    tipo: TipoNombreEnum,
    equinoId: UUID,
    actor: ActorContext,
    nombreRepository: NombreRepository
  ): Promise<Result<Nombre, Error>> {
    // Validar invariantes
    InvarianteUC09.asegurarTextoValido(texto);
    InvarianteUC09.asegurarLongitudCorrecta(texto);
    InvarianteUC09.asegurarCaracteresPermitidos(texto);
    InvarianteUC09.asegurarNoNumeroPuro(texto);
    InvarianteUC09.asegurarEquinoValido(equinoId, await equinoRepository.findById(equinoId));

    // Crear nombre
    const nombre = Nombre.crear(texto, tipo, equinoId, actor);
    if (nombre.isFailure) return Result.fail(nombre.error);

    await nombreRepository.save(nombre.value);

    return Result.ok(nombre.value);
  }

  // BR-UC09-005: Verificación externa con Stud Book
  public static async verificarDisponibilidadStudBook(
    texto: TextoNombre,
    anioNacimiento: AnioNacimiento,
    studBookAPI: StudBookAPI
  ): Promise<Result<ValidacionResultado, Error>> {
    try {
      const disponible = await studBookAPI.verificarUnicidad(texto.texto, anioNacimiento.anio);
      
      if (disponible) {
        return Result.ok(ValidacionResultado.crear(
          ResultadoValidacionEnum.Valido,
          TipoValidacionEnum.UnicidadGlobal,
          FuenteValidacionEnum.StudBook,
          { disponible: true }
        ));
      } else {
        return Result.ok(ValidacionResultado.crear(
          ResultadoValidacionEnum.Invalido,
          TipoValidacionEnum.UnicidadGlobal,
          FuenteValidacionEnum.StudBook,
          { disponible: false, motivo: 'Nombre ya registrado' }
        ));
      }
    } catch (error) {
      // Fallback a pendiente de validación externa
      return Result.ok(ValidacionResultado.crear(
        ResultadoValidacionEnum.Pendiente,
        TipoValidacionEnum.UnicidadGlobal,
        FuenteValidacionEnum.StudBook,
        { error: error.message }
      ));
    }
  }

  // BR-UC09-006: Justificación obligatoria
  public static async solicitarCambioNombre(
    nombre: Nombre,
    nuevoTexto: TextoNombre,
    justificacionTexto: string,
    actor: ActorContext
  ): Promise<Result<SolicitudCambioNombre, Error>> {
    // Validar justificación
    if (justificacionTexto.length < 50) {
      return Result.fail(new JustificacionInsuficienteError(justificacionTexto.length));
    }

    // Cifrar justificación
    const justificacion = await Justificacion.crear(justificacionTexto);
    if (justificacion.isFailure) return Result.fail(justificacion.error);

    // Crear solicitud
    const solicitud = SolicitudCambioNombre.crear(
      nombre.id,
      justificacion.value.id,
      nuevoTexto.texto,
      actor.did
    );
    if (solicitud.isFailure) return Result.fail(solicitud.error);

    return Result.ok(solicitud.value);
  }

  // BR-UC09-010: Fallback asíncrono
  public static async handleFallbackStudBook(
    solicitud: SolicitudCambioNombre,
    studBookAPI: StudBookAPI,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    try {
      await studBookAPI.sincronizar(solicitud);
    } catch (error) {
      await fallbackManager.handleStudBookFallback(solicitud);
    }

    return Result.ok(undefined);
  }

  // BR-UC09-012: Prevención de fraude
  public static async prevenirFraude(
    nombre: Nombre,
    actor: ActorContext,
    auditTrailManager: AuditTrailManager
  ): Promise<Result<void, Error>> {
    // Registrar en audit trail
    await auditTrailManager.logAuditEntry(
      actor.did,
      'CambioNombreSolicitado',
      nombre.id
    );

    // Verificar MFA
    if (!actor.mfaVerified) {
      return Result.fail(new MFARequeridoError());
    }

    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Registro Completo de Nombre con Validación Exitosa

```typescript
// ejemplo-1-registro-completo.ts
import { Nombre } from '../domain/entities/nombre.entity';
import { TextoNombre } from '../domain/value-objects/texto-nombre.vo';
import { TipoNombreEnum } from '../domain/value-objects/tipo-nombre.enum';

async function ejemploRegistroCompleto() {
  // 1. Crear texto del nombre
  const texto = TextoNombre.crear('HF Esperanza', true);
  if (texto.isFailure) {
    console.error('Error:', texto.error.message);
    return;
  }

  // 2. Validar texto
  if (!texto.value.validar()) {
    console.error('Texto inválido');
    return;
  }

  // 3. Crear nombre
  const nombre = Nombre.crear(
    texto.value,
    TipoNombreEnum.Oficial,
    'equino-uuid-123',
    actor
  );

  if (nombre.isFailure) {
    console.error('Error:', nombre.error.message);
    return;
  }

  // 4. Registrar nombre
  const resultado = await nombre.value.registrarNombre(texto.value, TipoNombreEnum.Oficial);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Nombre registrado exitosamente:', nombre.value.id);
  console.log('Estado:', nombre.value.estado);
  console.log('Tipo:', nombre.value.tipoNombre);
}
```

---

### 13.2. Ejemplo 2: Solicitud de Cambio con Justificación

```typescript
// ejemplo-2-solicitud-cambio.ts
import { Justificacion } from '../domain/value-objects/justificacion.vo';
import { SolicitudCambioNombre } from '../domain/entities/solicitud-cambio-nombre.entity';

async function ejemploSolicitudCambio() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;

  // 2. Crear nuevo texto
  const nuevoTexto = TextoNombre.crear('HF Nueva Esperanza', true);
  if (nuevoTexto.isFailure) return;

  // 3. Crear justificación
  const justificacionTexto = 'El cambio se debe a que el nombre anterior contenía un error tipográfico en el registro original del criadero, y se requiere corregir para mantener la consistencia con los documentos oficiales del Stud Book.';
  
  const justificacion = await Justificacion.crear(justificacionTexto);
  if (justificacion.isFailure) return;

  // 4. Solicitar cambio
  const solicitud = await nombre.value.solicitarCambio(nuevoTexto.value, justificacion.value);
  if (solicitud.isFailure) {
    console.error('Error:', solicitud.error.message);
    return;
  }

  // 5. Emitir evento
  nombre.value.addEvent(new SolicitudCambioCreada({
    nombreId: nombre.value.id,
    solicitudId: solicitud.value.id,
    nombreSolicitado: nuevoTexto.value.texto,
    timestamp: new Date(),
  }));

  await nombreRepository.save(nombre.value);
  console.log('Solicitud de cambio creada:', solicitud.value.id);
}
```

---

### 13.3. Ejemplo 3: Fallback a Validación Local cuando Stud Book no está Disponible

```typescript
// ejemplo-3-fallback-studbook.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackStudBook() {
  // 1. Cargar solicitud
  const solicitud = await SolicitudCambioNombre.load('solicitud-uuid', solicitudRepository);
  if (solicitud.isFailure) return;

  // 2. Intentar sincronizar con Stud Book
  try {
    await studBookAPI.sincronizar(solicitud.value);
  } catch (error) {
    console.warn('Stud Book no disponible, activando fallback');

    // 3. Fallback a validación local
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleStudBookFallback(solicitud.value);

    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }

    console.log('Solicitud marcada como pendiente de validación externa');
  }
}
```

---

### 13.4. Ejemplo 4: Validación de Lista Negra

```typescript
// ejemplo-4-validacion-lista-negra.ts
import { ListaNegra } from '../domain/value-objects/lista-negra.vo';

async function ejemploValidacionListaNegra() {
  // 1. Cargar lista negra
  const listaNegra = await listaNegraRepository.findAll();

  // 2. Crear texto a validar
  const texto = TextoNombre.crear('SOLD TEST', true);
  if (texto.isFailure) return;

  // 3. Validar contra lista negra
  if (texto.value.contienePalabraProhibida(listaNegra)) {
    console.error('Nombre contiene palabra prohibida');
    return;
  }

  console.log('Nombre válido');
}
```

---

### 13.5. Ejemplo 5: Agregado de Alias con Límite

```typescript
// ejemplo-5-agregar-alias.ts
async function ejemploAgregarAlias() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;

  // 2. Verificar límite de alias
  if (nombre.value.alias.length >= 5) {
    console.error('Límite de alias alcanzado');
    return;
  }

  // 3. Crear alias
  const textoAlias = TextoNombre.crear('Esperanza', false);
  if (textoAlias.isFailure) return;

  // 4. Agregar alias
  const resultado = await nombre.value.agregarAlias(textoAlias.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  await nombreRepository.save(nombre.value);
  console.log('Alias agregado exitosamente');
}
```

---

### 13.6. Ejemplo 6: Desactivación de Alias

```typescript
// ejemplo-6-desactivar-alias.ts
async function ejemploDesactivarAlias() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;

  // 2. Buscar alias
  const alias = nombre.value.alias.find(a => a.id === 'alias-uuid');
  if (!alias) {
    console.error('Alias no encontrado');
    return;
  }

  // 3. Desactivar alias
  const resultado = await alias.desactivar();
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  // 4. Emitir evento
  nombre.value.addEvent(new AliasDesactivado({
    nombreId: nombre.value.id,
    aliasId: alias.id,
    timestamp: new Date(),
  }));

  await nombreRepository.save(nombre.value);
  console.log('Alias desactivado exitosamente');
}
```

---

### 13.7. Ejemplo 7: Establecer Nombre Principal

```typescript
// ejemplo-7-establecer-principal.ts
async function ejemploEstablecerPrincipal() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;

  // 2. Establecer como principal
  const resultado = await nombre.value.establecerPrincipal();
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  // 3. Desactivar otros nombres principales del equino
  const otrosNombres = await nombreRepository.findByEquinoId(nombre.value.equinoId);
  for (const otro of otrosNombres.value) {
    if (otro.id !== nombre.value.id && otro.esPrincipal) {
      otro.esPrincipal = false;
      await nombreRepository.save(otro);
    }
  }

  // 4. Emitir evento
  nombre.value.addEvent(new NombrePrincipalCambiado({
    nombreId: nombre.value.id,
    equinoId: nombre.value.equinoId,
    timestamp: new Date(),
  }));

  await nombreRepository.save(nombre.value);
  console.log('Nombre principal establecido exitosamente');
}
```

---

### 13.8. Ejemplo 8: Integración Bidireccional con Stud Book

```typescript
// ejemplo-8-integracion-studbook.ts
import { StudBookIntegration } from '../application/services/stud-book-integration.service';

async function ejemploIntegracionStudBook() {
  // 1. Cargar nombre
  const nombre = await Nombre.load('nombre-uuid', nombreRepository);
  if (nombre.isFailure) return;

  // 2. Integración con Stud Book
  const studBookInt = container.get<StudBookIntegration>('StudBookIntegration');
  await studBookInt.solicitarValidacion(nombre.value);

  // 3. Emitir eventos
  nombre.value.addEvent(new NombreRegistrado({
    nombreId: nombre.value.id,
    equinoId: nombre.value.equinoId,
    texto: nombre.value.textoNombre.texto,
    timestamp: new Date(),
  }));

  await nombreRepository.save(nombre.value);

  console.log('Integración con Stud Book completada');
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 4 entidades, 10 VOs, 7 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de nombre |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 6+ entidades, 12+ VOs, 9+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 4 | 6+ | Agregar GestorListaNegra, GestorPrefijos |
| **Value Objects** | 10 | 12+ | Agregar SugerenciaNombre, RechazoMotivo |
| **Enumeraciones** | 7 | 9+ | Agregar TipoRechazoEnum, PrioridadValidacionEnum |
| **Relaciones** | 15 | 20+ | Agregar relaciones con otros UCs |
| **Invariantes** | 15 | 20+ | Agregar invariantes específicas |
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

- **Command Side**: Nombre aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Nombre** | `uma.nombres` | Aggregate root table |
| **Alias** | `uma.alias` | Entity table |
| **HistorialNombre** | `uma.historial_nombres` | Entity table (append-only) |
| **SolicitudCambioNombre** | `uma.solicitudes_cambio` | Entity table |
| **TextoNombre** | `uma.textos_nombre` | Value object table |
| **Justificacion** | `uma.justificaciones` | Value object table (cifrado) |
| **PrefijoCriadero** | `uma.prefijos_criadero` | Value object table |
| **ValidacionResultado** | `uma.validaciones_resultado` | Value object table |
| **ListaNegra** | `uma.lista_negra` | Value object table |
| **ReglasNomenclatura** | `uma.reglas_nomenclatura` | Value object table |
| **AnioNacimiento** | `uma.anios_nacimiento` | Value object table |
| **StudBookRef** | `uma.stud_book_refs` | Value object table |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |

### 15.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en nombre_id, equino_id, checksum |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Soft delete filtering** | -30% query time | Partial index `WHERE deactivated_at IS NULL` |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |

### 15.4. Schema Inicial

```sql
-- Schema inicial para UC09
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones
CREATE TYPE uma.tipo_nombre_enum AS ENUM ('Oficial', 'Alias', 'Apodo');
CREATE TYPE uma.estado_nombre_enum AS ENUM ('Activo', 'Desactivado', 'PendienteValidacion');
CREATE TYPE uma.estado_solicitud_enum AS ENUM ('Pendiente', 'Aprobado', 'Rechazado', 'PendienteValidacionExterna');
CREATE TYPE uma.tipo_validacion_enum AS ENUM ('Formato', 'ListaNegra', 'UnicidadLocal', 'UnicidadGlobal', 'Prefijo');
CREATE TYPE uma.resultado_validacion_enum AS ENUM ('Valido', 'Invalido', 'Pendiente');
CREATE TYPE uma.tipo_cambio_enum AS ENUM ('Registro', 'Cambio', 'AliasAgregado', 'AliasDesactivado', 'PrincipalEstablecido', 'Desactivacion');
CREATE TYPE uma.fuente_validacion_enum AS ENUM ('Local', 'StudBook');

-- Tabla: nombres
CREATE TABLE uma.nombres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    texto_nombre_id UUID NOT NULL REFERENCES uma.textos_nombre(id),
    prefijo_criadero_id UUID REFERENCES uma.prefijos_criadero(id),
    validacion_resultado_id UUID NOT NULL REFERENCES uma.validaciones_resultado(id),
    tipo_nombre uma.tipo_nombre_enum NOT NULL,
    estado uma.estado_nombre_enum NOT NULL DEFAULT 'Activo',
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deactivated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_nombres_estado CHECK (
        estado IN ('Activo', 'Desactivado', 'PendienteValidacion')
    ),
    CONSTRAINT chk_nombres_soft_delete CHECK (
        (deactivated_at IS NULL AND estado != 'Desactivado') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    CONSTRAINT chk_nombres_principal_unico UNIQUE (equino_id) WHERE es_principal = TRUE
);

-- Indices
CREATE INDEX idx_nombres_equino ON uma.nombres(equino_id);
CREATE INDEX idx_nombres_texto ON uma.nombres(texto_nombre_id);
CREATE INDEX idx_nombres_estado ON uma.nombres(estado);
CREATE INDEX idx_nombres_tenant ON uma.nombres(tenant_id);
CREATE INDEX idx_nombres_tipo ON uma.nombres(tipo_nombre);
CREATE INDEX idx_nombres_principal ON uma.nombres(es_principal) WHERE es_principal = TRUE;
CREATE INDEX idx_nombres_fecha ON uma.nombres(created_at DESC);

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_nombres_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nombres_updated_at
    BEFORE UPDATE ON uma.nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_nombres_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_nombre()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.estado = 'Activo' AND NEW.estado NOT IN ('Desactivado', 'PendienteValidacion') THEN
        RAISE EXCEPTION 'Transicion invalida: Activo → %', NEW.estado;
    END IF;

    IF OLD.estado = 'PendienteValidacion' AND NEW.estado NOT IN ('Activo', 'Desactivado') THEN
        RAISE EXCEPTION 'Transicion invalida: PendienteValidacion → %', NEW.estado;
    END IF;

    IF OLD.estado = 'Desactivado' THEN
        RAISE EXCEPTION 'No se permite transicion desde estado Desactivado';
    END IF;

    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nombres_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.nombres
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_nombre();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_nombres()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;

    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER nombres_optimistic_locking
    BEFORE UPDATE ON uma.nombres
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nombres();

-- RLS
ALTER TABLE uma.nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY nombres_tenant_isolation ON uma.nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.nombres TO uma_app_role;
REVOKE DELETE ON uma.nombres FROM uma_app_role; -- Solo soft delete

-- Tabla: alias
CREATE TABLE uma.alias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_id UUID NOT NULL REFERENCES uma.nombres(id) ON DELETE CASCADE,
    texto_nombre_id UUID NOT NULL REFERENCES uma.textos_nombre(id),
    estado uma.estado_nombre_enum NOT NULL DEFAULT 'Activo',
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deactivated_at TIMESTAMPTZ,

    CONSTRAINT chk_alias_estado CHECK (
        estado IN ('Activo', 'Desactivado')
    ),
    CONSTRAINT uk_alias_texto_tenant UNIQUE (texto_nombre_id, tenant_id)
);

-- Indices
CREATE INDEX idx_alias_nombre ON uma.alias(nombre_id);
CREATE INDEX idx_alias_texto ON uma.alias(texto_nombre_id);
CREATE INDEX idx_alias_estado ON uma.alias(estado);
CREATE INDEX idx_alias_tenant ON uma.alias(tenant_id);

-- RLS
ALTER TABLE uma.alias ENABLE ROW LEVEL SECURITY;
CREATE POLICY alias_tenant_isolation ON uma.alias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.alias TO uma_app_role;
REVOKE DELETE ON uma.alias FROM uma_app_role;

-- Tabla: historial_nombres (append-only)
CREATE TABLE uma.historial_nombres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_id UUID NOT NULL REFERENCES uma.nombres(id) ON DELETE CASCADE,
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tipo_cambio uma.tipo_cambio_enum NOT NULL,
    nombre_anterior VARCHAR(50),
    nombre_nuevo VARCHAR(50) NOT NULL,
    fecha_cambio TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    actor_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_historial_tipo CHECK (
        tipo_cambio IN ('Registro', 'Cambio', 'AliasAgregado', 'AliasDesactivado', 'PrincipalEstablecido', 'Desactivacion')
    ),
    CONSTRAINT chk_historial_nombre_nuevo CHECK (LENGTH(nombre_nuevo) > 0),
    CONSTRAINT chk_historial_fecha CHECK (fecha_cambio <= NOW()),
    CONSTRAINT chk_historial_actor_did CHECK (actor_did ~ '^did:hayate:')
);

-- Indices
CREATE INDEX idx_historial_nombre ON uma.historial_nombres(nombre_id);
CREATE INDEX idx_historial_tipo ON uma.historial_nombres(tipo_cambio);
CREATE INDEX idx_historial_fecha ON uma.historial_nombres(fecha_cambio DESC);
CREATE INDEX idx_historial_actor ON uma.historial_nombres(actor_did);
CREATE INDEX idx_historial_tenant ON uma.historial_nombres(tenant_id);

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_historial_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar historial_nombres. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER historial_no_update
    BEFORE UPDATE ON uma.historial_nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_no_delete
    BEFORE DELETE ON uma.historial_nombres
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

-- RLS
ALTER TABLE uma.historial_nombres ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_tenant_isolation ON uma.historial_nombres
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.historial_nombres FROM PUBLIC;
GRANT INSERT, SELECT ON uma.historial_nombres TO uma_app_role;
GRANT SELECT ON uma.historial_nombres TO uma_audit_role;

-- Tabla: solicitudes_cambio
CREATE TABLE uma.solicitudes_cambio (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_id UUID NOT NULL REFERENCES uma.nombres(id) ON DELETE CASCADE,
    justificacion_id UUID NOT NULL REFERENCES uma.justificaciones(id),
    validacion_resultado_id UUID NOT NULL REFERENCES uma.validaciones_resultado(id),
    stud_book_ref_id UUID REFERENCES uma.stud_book_refs(id),
    estado uma.estado_solicitud_enum NOT NULL DEFAULT 'Pendiente',
    nombre_solicitado VARCHAR(50) NOT NULL,
    fecha_solicitud TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    fecha_resolucion TIMESTAMPTZ,
    actor_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,

    CONSTRAINT chk_solicitudes_estado CHECK (
        estado IN ('Pendiente', 'Aprobado', 'Rechazado', 'PendienteValidacionExterna')
    ),
    CONSTRAINT chk_solicitudes_nombre_solicitado CHECK (LENGTH(nombre_solicitado) > 0),
    CONSTRAINT chk_solicitudes_fecha_solicitud CHECK (fecha_solicitud <= NOW()),
    CONSTRAINT chk_solicitudes_fecha_resolucion CHECK (
        fecha_resolucion IS NULL OR fecha_resolucion >= fecha_solicitud
    ),
    CONSTRAINT chk_solicitudes_estado_aprobado CHECK (
        estado != 'Aprobado' OR fecha_resolucion IS NOT NULL
    ),
    CONSTRAINT chk_solicitudes_estado_rechazado CHECK (
        estado != 'Rechazado' OR fecha_resolucion IS NOT NULL
    ),
    CONSTRAINT chk_solicitudes_actor_did CHECK (actor_did ~ '^did:hayate:')
);

-- Indices
CREATE INDEX idx_solicitudes_nombre ON uma.solicitudes_cambio(nombre_id);
CREATE INDEX idx_solicitudes_estado ON uma.solicitudes_cambio(estado);
CREATE INDEX idx_solicitudes_fecha ON uma.solicitudes_cambio(fecha_solicitud DESC);
CREATE INDEX idx_solicitudes_actor ON uma.solicitudes_cambio(actor_did);
CREATE INDEX idx_solicitudes_tenant ON uma.solicitudes_cambio(tenant_id);

-- Trigger para optimistic locking
CREATE TRIGGER solicitudes_optimistic_locking
    BEFORE UPDATE ON uma.solicitudes_cambio
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_nombres();

-- RLS
ALTER TABLE uma.solicitudes_cambio ENABLE ROW LEVEL SECURITY;
CREATE POLICY solicitudes_tenant_isolation ON uma.solicitudes_cambio
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.solicitudes_cambio TO uma_app_role;
REVOKE DELETE ON uma.solicitudes_cambio FROM uma_app_role;

-- Tabla: textos_nombre
CREATE TABLE uma.textos_nombre (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    texto VARCHAR(50) NOT NULL,
    longitud INTEGER NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    es_oficial BOOLEAN NOT NULL DEFAULT FALSE,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_textos_longitud CHECK (longitud >= 2 AND longitud <= 50),
    CONSTRAINT chk_textos_checksum CHECK (LENGTH(checksum) = 64),
    CONSTRAINT uk_textos_checksum_tenant UNIQUE (checksum, tenant_id)
);

-- Indices
CREATE INDEX idx_textos_checksum ON uma.textos_nombre(checksum);
CREATE INDEX idx_textos_tenant ON uma.textos_nombre(tenant_id);

-- RLS
ALTER TABLE uma.textos_nombre ENABLE ROW LEVEL SECURITY;
CREATE POLICY textos_tenant_isolation ON uma.textos_nombre
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.textos_nombre TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.textos_nombre FROM uma_app_role;

-- Tabla: justificaciones (cifrado)
CREATE TABLE uma.justificaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    texto_cifrado JSONB NOT NULL,
    longitud INTEGER NOT NULL,
    checksum VARCHAR(64) NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_justificaciones_longitud CHECK (longitud >= 50 AND longitud <= 1000),
    CONSTRAINT chk_justificaciones_checksum CHECK (LENGTH(checksum) = 64),
    CONSTRAINT chk_justificaciones_texto_cifrado CHECK (
        texto_cifrado ? 'encrypted' AND (texto_cifrado->>'encrypted')::BOOLEAN = TRUE
    )
);

-- Indices
CREATE INDEX idx_justificaciones_tenant ON uma.justificaciones(tenant_id);

-- Trigger para cifrado automático
CREATE OR REPLACE FUNCTION uma.cifrar_justificacion()
RETURNS TRIGGER AS $$
BEGIN
    NEW.texto_cifrado = jsonb_build_object(
        'encrypted', TRUE,
        'algorithm', 'AES-256-GCM',
        'data', pgp_sym_encrypt(NEW.texto_cifrado->>'data', current_setting('app.justificacion_encryption_key')),
        'iv', encode(gen_random_bytes(12), 'hex'),
        'timestamp', NOW()
    );
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER justificaciones_cifrar
    BEFORE INSERT OR UPDATE OF texto_cifrado ON uma.justificaciones
    FOR EACH ROW
    EXECUTE FUNCTION uma.cifrar_justificacion();

-- RLS
ALTER TABLE uma.justificaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY justificaciones_tenant_isolation ON uma.justificaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (acceso restringido por GDPR Art. 5)
REVOKE UPDATE, DELETE ON uma.justificaciones FROM PUBLIC;
GRANT INSERT, SELECT ON uma.justificaciones TO uma_app_role;
GRANT SELECT ON uma.justificaciones TO uma_dpo_role;

-- Tabla: prefijos_criadero
CREATE TABLE uma.prefijos_criadero (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prefijo VARCHAR(10) NOT NULL,
    criadero_nombre VARCHAR(100) NOT NULL,
    criadero_id UUID NOT NULL,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_prefijos_longitud CHECK (LENGTH(prefijo) >= 1 AND LENGTH(prefijo) <= 10),
    CONSTRAINT uk_prefijos_tenant UNIQUE (prefijo, tenant_id)
);

-- Indices
CREATE INDEX idx_prefijos_tenant ON uma.prefijos_criadero(tenant_id);

-- RLS
ALTER TABLE uma.prefijos_criadero ENABLE ROW LEVEL SECURITY;
CREATE POLICY prefijos_tenant_isolation ON uma.prefijos_criadero
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.prefijos_criadero TO uma_app_role;
REVOKE DELETE ON uma.prefijos_criadero FROM uma_app_role;

-- Tabla: validaciones_resultado
CREATE TABLE uma.validaciones_resultado (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resultado uma.resultado_validacion_enum NOT NULL,
    tipo_validacion uma.tipo_validacion_enum NOT NULL,
    fuente_validacion uma.fuente_validacion_enum NOT NULL,
    detalles JSONB NOT NULL,
    fecha_validacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_validaciones_resultado CHECK (
        resultado IN ('Valido', 'Invalido', 'Pendiente')
    ),
    CONSTRAINT chk_validaciones_tipo CHECK (
        tipo_validacion IN ('Formato', 'ListaNegra', 'UnicidadLocal', 'UnicidadGlobal', 'Prefijo')
    ),
    CONSTRAINT chk_validaciones_fuente CHECK (
        fuente_validacion IN ('Local', 'StudBook')
    ),
    CONSTRAINT chk_validaciones_fecha CHECK (fecha_validacion <= NOW()),
    CONSTRAINT chk_validaciones_detalles CHECK (jsonb_typeof(detalles) = 'object')
);

-- Indices
CREATE INDEX idx_validaciones_resultado ON uma.validaciones_resultado(resultado);
CREATE INDEX idx_validaciones_tipo ON uma.validaciones_resultado(tipo_validacion);
CREATE INDEX idx_validaciones_fuente ON uma.validaciones_resultado(fuente_validacion);
CREATE INDEX idx_validaciones_fecha ON uma.validaciones_resultado(fecha_validacion DESC);
CREATE INDEX idx_validaciones_tenant ON uma.validaciones_resultado(tenant_id);
CREATE INDEX idx_validaciones_detalles ON uma.validaciones_resultado USING GIN (detalles);

-- RLS
ALTER TABLE uma.validaciones_resultado ENABLE ROW LEVEL SECURITY;
CREATE POLICY validaciones_tenant_isolation ON uma.validaciones_resultado
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.validaciones_resultado TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.validaciones_resultado FROM uma_app_role;

-- Tabla: lista_negra
CREATE TABLE uma.lista_negra (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    palabra VARCHAR(50) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    activa BOOLEAN NOT NULL DEFAULT TRUE,
    fecha_actualizacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_lista_negra_palabra CHECK (LENGTH(palabra) > 0),
    CONSTRAINT chk_lista_negra_categoria CHECK (LENGTH(categoria) > 0),
    CONSTRAINT chk_lista_negra_fecha CHECK (fecha_actualizacion <= NOW()),
    CONSTRAINT uk_lista_negra_palabra_tenant UNIQUE (palabra, tenant_id)
);

-- Indices
CREATE INDEX idx_lista_negra_categoria ON uma.lista_negra(categoria);
CREATE INDEX idx_lista_negra_activa ON uma.lista_negra(activa) WHERE activa = TRUE;
CREATE INDEX idx_lista_negra_tenant ON uma.lista_negra(tenant_id);

-- RLS
ALTER TABLE uma.lista_negra ENABLE ROW LEVEL SECURITY;
CREATE POLICY lista_negra_tenant_isolation ON uma.lista_negra
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.lista_negra TO uma_app_role;
REVOKE DELETE ON uma.lista_negra FROM uma_app_role;

-- Tabla: reglas_nomenclatura
CREATE TABLE uma.reglas_nomenclatura (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stud_book VARCHAR(50) NOT NULL,
    longitud_minima INTEGER NOT NULL DEFAULT 2,
    longitud_maxima INTEGER NOT NULL DEFAULT 50,
    caracteres_permitidos VARCHAR(100) NOT NULL DEFAULT 'A-Za-z0-9 -',
    palabras_reservadas JSONB NOT NULL DEFAULT '[]'::jsonb,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_reglas_stud_book CHECK (LENGTH(stud_book) > 0),
    CONSTRAINT chk_reglas_longitud_min CHECK (longitud_minima >= 1),
    CONSTRAINT chk_reglas_longitud_max CHECK (longitud_maxima >= longitud_minima),
    CONSTRAINT uk_reglas_stud_book_tenant UNIQUE (stud_book, tenant_id)
);

-- Indices
CREATE INDEX idx_reglas_stud_book ON uma.reglas_nomenclatura(stud_book);
CREATE INDEX idx_reglas_tenant ON uma.reglas_nomenclatura(tenant_id);
CREATE INDEX idx_reglas_palabras ON uma.reglas_nomenclatura USING GIN (palabras_reservadas);

-- RLS
ALTER TABLE uma.reglas_nomenclatura ENABLE ROW LEVEL SECURITY;
CREATE POLICY reglas_tenant_isolation ON uma.reglas_nomenclatura
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.reglas_nomenclatura TO uma_app_role;
REVOKE DELETE ON uma.reglas_nomenclatura FROM uma_app_role;

-- Tabla: stud_book_refs
CREATE TABLE uma.stud_book_refs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stud_book_id VARCHAR(100) NOT NULL,
    referencia_externa VARCHAR(255) NOT NULL,
    estado_sincronizacion VARCHAR(50) NOT NULL DEFAULT 'Pendiente',
    fecha_sincronizacion TIMESTAMPTZ,
    tenant_id UUID NOT NULL,

    CONSTRAINT chk_stud_book_id CHECK (LENGTH(stud_book_id) > 0),
    CONSTRAINT chk_stud_book_ref CHECK (LENGTH(referencia_externa) > 0),
    CONSTRAINT chk_stud_book_estado CHECK (
        estado_sincronizacion IN ('Sincronizado', 'Pendiente', 'Fallido')
    ),
    CONSTRAINT chk_stud_book_fecha CHECK (
        fecha_sincronizacion IS NULL OR fecha_sincronizacion <= NOW()
    )
);

-- Indices
CREATE INDEX idx_stud_book_refs_stud_book ON uma.stud_book_refs(stud_book_id);
CREATE INDEX idx_stud_book_refs_estado ON uma.stud_book_refs(estado_sincronizacion);
CREATE INDEX idx_stud_book_refs_tenant ON uma.stud_book_refs(tenant_id);

-- RLS
ALTER TABLE uma.stud_book_refs ENABLE ROW LEVEL SECURITY;
CREATE POLICY stud_book_refs_tenant_isolation ON uma.stud_book_refs
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.stud_book_refs TO uma_app_role;
REVOKE DELETE ON uma.stud_book_refs FROM uma_app_role;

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
            'NombreRegistrado',
            'AliasRegistrado',
            'SolicitudCambioCreada',
            'SolicitudAprobada',
            'SolicitudRechazada',
            'NombrePrincipalCambiado',
            'AliasDesactivado'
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
    EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER audit_entries_no_delete
    BEFORE DELETE ON uma.audit_entries
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_historial_update();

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
| **Nombres** | 🟡 Confidencial | Acceso controlado |
| **Alias** | 🟢 Público (si visibilidad pública) | Acceso público |
| **Justificaciones** | 🔴 Crítico | Cifrado AES-256-GCM |
| **Historial** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Audit trail** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Lista negra** | 🟡 Confidencial | Acceso controlado |
| **Reglas nomenclatura** | 🟢 Público | Acceso público |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | Justificacion |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | AuditEntry.firmaPQC |
| **Hash de integridad** | SHA-256 | TextoNombre.checksum, Justificacion.checksum |
| **Audit trail** | KIZUSHI WORM | AuditEntry |
| **Access control** | RBAC + ABAC + ReBAC | Todas las entidades |
| **Privacy by design** | Cifrado + consentimiento | Justificacion |
| **MFA** | OAuth 2.0 + MFA | SolicitudCambioNombre |
| **Rate limiting** | Per tenant + endpoint | Todas las APIs |
| **Input validation** | JSON Schema + custom | Todas las entradas |
| **Mass assignment prevention** | DTOs estrictos | Todas las APIs |
| **BOLA prevention** | RLS + tenant validation | Todas las entidades |
| **Optimistic locking** | Version field | Nombre, SolicitudCambioNombre |
| **Append-only enforcement** | Triggers en BD | HistorialNombre, AuditEntry |
| **Consent tracking** | Granular + versioning | Justificacion |
| **Circuit breakers** | Resilience4j | StudBookIntegration |
| **Fallback graceful** | 1 tipo | FallbackManager |
| **Regulatory compliance** | WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346 | TextoNombre, AuditEntry |
| **Ethics compliance** | GDPR Art. 5 y 16 | Justificacion |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Consentimiento granular** | Consent tracking | Justificacion |
| **Cifrado de justificaciones** | AES-256-GCM | Justificacion |
| **Data minimization** | Solo datos necesarios | Todas las entidades |
| **Purpose limitation** | Solo para gestión de identidad nominal | Todas las entidades |
| **PII encryption** | AES-256-GCM | Justificacion |
| **PII masking en logs** | Nunca loguear PII sin enmascarar | Logs |
| **Right to be forgotten** | Crypto-shredding | Justificacion |
| **Right to access** | DSAR support | AuditEntry |
| **Right to portability** | JSON/PDF export | AuditEntry |
| **Data residency** | AR en AR, UE en UE | Todas las entidades |
| **Privacy impact assessment** | DPIA completado | Justificacion |
| **Consent versioning** | Consentimientos versionados | Justificacion |
| **Consent revocable** | Permitir revocación | Justificacion |
| **Publication Firewall** | Sanitizar en perfiles públicos | Alias |
| **Privacy by default** | Visibilidad default = Privada | Nombre |
| **Justificacion sanitization** | Sanitizar justificaciones | Justificacion |

---

## 17. Consideraciones Regulatorias y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC09 | Verificación |
|----------|-----------|------------------------|--------------|
| **WAHO Naming Rules** | Reglas de nomenclatura | Validación en TextoNombre | Unit test |
| **ISO 11784/11785** | Vinculación nombre-microchip | Validación en Nombre | Integration test |
| **UELN Standard** | Formato de UELN | Validación en TextoNombre | Unit test |
| **SENASA Res. 211/2019** | Documentación oficial | Nombre como evidencia | Integration test |
| **Stud Book Standards** | Documentación oficial | Nombre como evidencia | Integration test |
| **GDPR Art. 5** | Minimización de datos | Solo datos necesarios | Privacy audit |
| **GDPR Art. 16** | Derecho de rectificación | SolicitudCambioNombre | Legal audit |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo | Legal audit |
| **Ley 25.326** | Protección de datos | Cifrado + consentimiento | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry | Crypto audit |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC | Crypto audit |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Justificaciones)** | Cifrado AES-256-GCM | Privacy audit |
| **Consent** | Consentimiento explícito para cambios | Consent tracking |
| **Transparency** | Historial visible al actor | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para gestión de identidad | Privacy audit |
| **No Repudio** | Firma PQC + LTV | Crypto audit |

### 17.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Registro de nombre** | ✅ Sí | Permanente | Auditores |
| **Registro de alias** | ✅ Sí | Permanente | Auditores |
| **Solicitud de cambio** | ✅ Sí | Permanente | Auditores |
| **Aprobación de cambio** | ✅ Sí | Permanente | Auditores |
| **Rechazo de cambio** | ✅ Sí | Permanente | Auditores |
| **Desactivación de alias** | ✅ Sí | Permanente | Auditores |
| **Cambio de nombre principal** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 17.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **WAHO: Reglas de nomenclatura** | ✅ Cumplido | TextoNombre validación |
| **ISO 11784/11785: Vinculación nombre-microchip** | ✅ Cumplido | Nombre validación |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | TextoNombre validación |
| **SENASA Res. 211/2019: Documentación oficial** | ✅ Cumplido | Integration test |
| **Stud Book Standards: Documentación oficial** | ✅ Cumplido | Integration test |
| **Trazabilidad completa** | ✅ Cumplido | Audit trail inmutable |
| **GDPR Art. 5: Minimización** | ✅ Cumplido | Solo datos necesarios |
| **GDPR Art. 16: Rectificación** | ✅ Cumplido | SolicitudCambioNombre |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | Audit trail completo |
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
| **Nombre (Aggregate Root)** | `01_Requirements_Specification.md` (UMA-09) Sección 6 |
| **Alias (Entity)** | `01_Requirements_Specification.md` (UMA-09) RF-002, RF-005 |
| **HistorialNombre (Entity)** | `01_Requirements_Specification.md` (UMA-09) RF-013, RF-014, RF-015 |
| **SolicitudCambioNombre (Entity)** | `01_Requirements_Specification.md` (UMA-09) RF-004, RF-016 |
| **TextoNombre (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-001, RF-007 a RF-009 |
| **Justificacion (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-014 |
| **PrefijoCriadero (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-012 |
| **ValidacionResultado (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-007 a RF-012 |
| **ListaNegra (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-009 |
| **ReglasNomenclatura (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-007 a RF-009 |
| **AnioNacimiento (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-010 |
| **StudBookRef (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-016, RF-017, RF-018 |
| **AuditEntry (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-013, RF-014, RF-015 |
| **FirmaHibrida (VO)** | `01_Requirements_Specification.md` (UMA-09) RF-013 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Nombre** | `10_UC_Specific_Data_Model.md` (tabla `uma.nombres`) |
| **Alias** | `10_UC_Specific_Data_Model.md` (tabla `uma.alias`) |
| **HistorialNombre** | `10_UC_Specific_Data_Model.md` (tabla `uma.historial_nombres`) |
| **SolicitudCambioNombre** | `10_UC_Specific_Data_Model.md` (tabla `uma.solicitudes_cambio`) |
| **TextoNombre** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **PrefijoCriadero** | `09_Cryptographic_Standards.md` (cifrado) |
| **ValidacionResultado** | `08_Final_Class_Design.md` (implementación) |
| **ListaNegra** | `08_Final_Class_Design.md` (implementación) |
| **ReglasNomenclatura** | `08_Final_Class_Design.md` (implementación) |
| **AnioNacimiento** | `08_Final_Class_Design.md` (implementación) |
| **StudBookRef** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **NombreRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **AliasRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SolicitudCambioCreada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SolicitudAprobada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **SolicitudRechazada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **NombrePrincipalCambiado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Nombre** | RF-001 a RF-018 | RNF-001 a RNF-010 | BR-UMA-09-001 a BR-UMA-09-010 | POST/GET/PATCH/DELETE /v1/nombres/* | Todos | UMA-09-T-* |
| **Alias** | RF-002, RF-005 | RNF-004 | BR-UMA-09-008, BR-UMA-09-009 | POST/DELETE /v1/alias/* | AliasRegistrado, AliasDesactivado | UMA-09-T-I-01 |
| **HistorialNombre** | RF-013, RF-014, RF-015 | RNF-004 | BR-UMA-09-007 | GET /v1/nombres/{id}/historial | — | UMA-09-T-I-02 |
| **SolicitudCambioNombre** | RF-004, RF-016 | RNF-002, RNF-004 | BR-UMA-09-007, BR-UMA-09-010 | POST /v1/solicitudes | SolicitudCambioCreada, SolicitudAprobada, SolicitudRechazada | UMA-09-T-I-03 |
| **TextoNombre** | RF-001, RF-007 a RF-009 | RNF-001, RNF-005 | BR-UMA-09-001 a BR-UMA-09-004 | POST /v1/nombres | — | UMA-09-T-U-01 |
| **Justificacion** | RF-014 | RNF-006 | BR-UMA-09-007 | POST /v1/solicitudes | — | UMA-09-T-U-02 |
| **PrefijoCriadero** | RF-012 | RNF-001 | BR-UMA-09-006 | POST /v1/nombres | — | UMA-09-T-U-03 |
| **ValidacionResultado** | RF-007 a RF-012 | RNF-001, RNF-002 | BR-UMA-09-001 a BR-UMA-09-006 | POST /v1/nombres | — | UMA-09-T-U-04 |
| **ListaNegra** | RF-009 | RNF-005, RNF-010 | BR-UMA-09-004 | POST /v1/lista-negra | — | UMA-09-T-U-05 |
| **ReglasNomenclatura** | RF-007 a RF-009 | RNF-001, RNF-009 | BR-UMA-09-001 a BR-UMA-09-004 | POST /v1/reglas | — | UMA-09-T-U-06 |
| **AnioNacimiento** | RF-010 | RNF-002 | BR-UMA-09-005 | POST /v1/nombres | — | UMA-09-T-U-07 |
| **StudBookRef** | RF-016, RF-017, RF-018 | RNF-002 | BR-UMA-09-010 | POST /v1/solicitudes | SolicitudAprobada, SolicitudRechazada | UMA-09-T-I-04 |
| **AuditEntry** | RF-013, RF-014, RF-015 | RNF-004 | BR-UMA-09-007 | GET /v1/audit | — | UMA-09-T-I-05 |
| **FirmaHibrida** | RF-013 | RNF-004 | BR-UMA-09-007 | POST /v1/audit | — | UMA-09-T-I-06 |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC09-001: Nombre como Aggregate Root con Gestión de Identidad Nominal

- **Estado**: ✅ Accepted
- **Contexto:** UC09 requiere gestión completa de nombres con validación multi-nivel, sincronización con Stud Book, auditoría y preservación de historial.
- **Decisión**: Modelar Nombre como aggregate root con todas las operaciones de gestión de identidad nominal.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de nombres
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-DM-UC09-002: Alias como Entity Separada para Identificación Operativa

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden necesitar múltiples alias para identificación operativa sin afectar el nombre oficial.
- **Decisión**: Modelar Alias como entity separada con límite de 5 alias activos.
- **Consecuencias**:
  - ✅ Flexibilidad operativa
  - ✅ Preservación de nombre oficial
  - ✅ Audit trail específico
  - ⚠️ Storage adicional para alias
  - ⚠️ Complejidad de gestión de alias
  - ⚠️ Necesita UI clara para diferenciar

### 19.3. ADR-DM-UC09-003: HistorialNombre como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios de nombre deben ser inmutables para compliance legal y prevención de fraude.
- **Decisión**: Modelar HistorialNombre como entity append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda

### 19.4. ADR-DM-UC09-004: SolicitudCambioNombre como Entity con Justificación Obligatoria

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios de nombre oficial requieren justificación escrita para trazabilidad y prevención de fraude.
- **Decisión**: Modelar SolicitudCambioNombre como entity con justificación obligatoria (mínimo 50 caracteres) cifrada con AES-256-GCM.
- **Consecuencias**:
  - ✅ Trazabilidad completa de motivos
  - ✅ Prevención de cambios frívolos
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ⚠️ Fricción adicional para el usuario
  - ⚠️ Requiere UI con contador de caracteres
  - ⚠️ Necesita validación de longitud

### 19.5. ADR-DM-UC09-005: TextoNombre como VO con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** Los nombres deben cumplir reglas estrictas de nomenclatura (WAHO, ISO 11784/11785, UELN, SENASA).
- **Decisión**: Modelar TextoNombre como VO con validaciones de formato, longitud, caracteres y lista negra.
- **Consecuencias**:
  - ✅ Cumplimiento regulatorio
  - ✅ Prevención de entradas inválidas
  - ✅ Integridad de datos
  - ⚠️ Overhead de validación
  - ⚠️ Requiere mantenimiento de reglas
  - ⚠️ Necesita actualización de lista negra

### 19.6. ADR-DM-UC09-006: Justificacion como VO Cifrado

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen datos personales que requieren protección especial (GDPR Art. 5 y 16).
- **Decisión**: Modelar Justificacion como VO con cifrado AES-256-GCM y checksum SHA-256 para integridad.
- **Consecuencias**:
  - ✅ Protección de datos personales
  - ✅ Integridad verificada
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de checksum

### 19.7. ADR-DM-UC09-007: ListaNegra como VO Configurable

- **Estado**: ✅ Accepted
- **Contexto:** La lista de palabras prohibidas cambia con el tiempo y varía por Stud Book.
- **Decisión**: Modelar ListaNegra como VO configurable con categorías (Reservada, Ofensiva, Marca, etc.).
- **Consecuencias**:
  - ✅ Flexibilidad para actualizar lista
  - ✅ Soporte para múltiples Stud Books
  - ✅ Categorización de palabras
  - ⚠️ Requiere proceso de actualización
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita mantenimiento periódico

### 19.8. ADR-DM-UC09-008: StudBookRef como VO para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto:** Las solicitudes de cambio deben sincronizarse con Stud Books externos.
- **Decisión**: Modelar StudBookRef como VO con estado de sincronización (Sincronizado, Pendiente, Fallido).
- **Consecuencias**:
  - ✅ Trazabilidad de sincronización
  - ✅ Manejo de estados intermedios
  - ✅ Reintentos automáticos
  - ⚠️ Complejidad de manejo de estados
  - ⚠️ Requiere monitoring de sincronización
  - ⚠️ Necesita reconciliación periódica

### 19.9. ADR-DM-UC09-009: AuditEntry como VO con Firma PQC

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

### 19.10. ADR-DM-UC09-010: ValidacionResultado como VO con Múltiples Fuentes

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones pueden venir de fuentes locales o externas (Stud Book).
- **Decisión**: Modelar ValidacionResultado como VO con tipo de validación y fuente.
- **Consecuencias**:
  - ✅ Trazabilidad de fuente de validación
  - ✅ Manejo de múltiples tipos de validación
  - ✅ Fallback a validación local
  - ⚠️ Complejidad de manejo de fuentes
  - ⚠️ Requiere reconciliación entre fuentes
  - ⚠️ Necesita monitoring de consistencia

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC09-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC09-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC09-003** | Race condition en gestión concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC09-004** | Stud Book API no disponible durante sincronización | 3 | 4 | 12 | Circuit breaker + fallback asíncrono | Integration Lead |
| **RISK-DM-UC09-005** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC09-006** | Lista negra desactualizada | 3 | 3 | 9 | Proceso de actualización semestral | Legal Counsel |
| **RISK-DM-UC09-007** | Intento de fraude con cambio de nombre | 2 | 5 | 10 | MFA obligatorio + audit inmutable + justificación | Security Lead |
| **RISK-DM-UC09-008** | Justificación con datos personales expuesta | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-DM-UC09-009** | Volumen de nombres mayor al esperado | 3 | 3 | 9 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-DM-UC09-010** | Costos de storage exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-DM-UC09-011** | Colisión de nombres no detectada | 3 | 4 | 12 | Validación dual (local + Stud Book) | QA Lead |
| **RISK-DM-UC09-012** | Alias duplicado en tenant | 3 | 3 | 9 | Database constraint UNIQUE | DBA Lead |
| **RISK-DM-UC09-013** | Exceso de alias activos (>5) | 3 | 2 | 6 | Validación estricta en backend | QA Lead |
| **RISK-DM-UC09-014** | Nombre principal duplicado | 2 | 3 | 6 | Database constraint UNIQUE | DBA Lead |
| **RISK-DM-UC09-015** | Integración con Stud Book falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-09) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-09) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/06/07/08) | Integración bidireccional |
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
| `10_Privacy_Framework.md` | Privacidad y consentimiento (GDPR Art. 5 y 16) |
| `11_Privacy_Framework.md` | Framework global de privacidad |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346) |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas de clases |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Nombre con gestión de identidad nominal), 4 entidades (Alias, HistorialNombre, SolicitudCambioNombre), 10 value objects (TextoNombre, Justificacion, ValidacionResultado, ListaNegra, PrefijoCriadero, ReglasNomenclatura, AnioNacimiento, StudBookRef, AuditEntry, FirmaHibrida), 7 enumeraciones, 6 domain events, 2 repository interfaces, 2 factories, 3 specifications, 15 relaciones, 15 invariantes, 20 reglas de negocio, 8 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias/éticas, trazabilidad completa, 10 ADRs y 15 riesgos |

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
- **Anexo I:** WAHO Naming Rules
- **Anexo J:** ISO 11784/11785 Standard
- **Anexo K:** UELN Standard (WAHO)
- **Anexo L:** SENASA Resolución 211/2019
- **Anexo M:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo N:** GDPR Art. 5 - Principios de Tratamiento
- **Anexo O:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo P:** W3C DID Core Specification
- **Anexo Q:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo R:** RFC 3126 (LTV)
- **Anexo S:** RFC 3161 (Timestamps)
- **Anexo T:** ISO 27001 - Security Management
- **Anexo U:** SOC 2 Type II - Security Controls
- **Anexo V:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo W:** Reglas de Nomenclatura de Stud Books
- **Anexo X:** Configuración de MFA
- **Anexo Y:** Procedimiento de Justificación de Cambio
- **Anexo Z:** Procedimiento de Fallback Asíncrono
- **Anexo AA:** Procedimiento de Reconciliación con Stud Book
- **Anexo AB:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la gestión de identidad nominal en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-09. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>