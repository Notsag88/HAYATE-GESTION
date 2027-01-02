# 10_UC_Specific_Data_Model — Modelo de Datos Específico del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Datos Específico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Data Architects, DBAs, Backend Developers, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad genética y regulatoria  
> **Estándar de Referencia:** SQL:2016, JSON Schema Draft 2020-12, CloudEvents 1.0.2, ISO 11179 (Metadata Registry), HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
> **Mermaid Version:** 11.x (erDiagram nativo)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Modelado de Datos](#2-principios-de-modelado-de-datos)
- [3. Modelo Lógico de Datos (ERD)](#3-modelo-lógico-de-datos-erd)
- [4. Modelo Físico de Datos (PostgreSQL)](#4-modelo-físico-de-datos-postgresql)
- [5. Modelo de Datos para APIs (JSON Schemas)](#5-modelo-de-datos-para-apis-json-schemas)
- [6. Modelo de Datos para Eventos (CloudEvents)](#6-modelo-de-datos-para-eventos-cloudevents)
- [7. Modelo de Datos para Cache (Redis)](#7-modelo-de-datos-para-cache-redis)
- [8. Modelo de Datos para Storage (S3 WORM)](#8-modelo-de-datos-para-storage-s3-worm)
- [9. Estrategias de Particionamiento y Escalabilidad](#9-estrategias-de-particionamiento-y-escalabilidad)
- [10. Data Lineage y Trazabilidad](#10-data-lineage-y-trazabilidad)
- [11. Seguridad y Privacidad de Datos](#11-seguridad-y-privacidad-de-datos)
- [12. Evolución del Esquema (Schema Migration)](#12-evolución-del-esquema-schema-migration)
- [13. ADRs de Modelo de Datos](#13-adrs-de-modelo-de-datos)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Data Model** define la **estructura de datos exacta** necesaria para implementar el caso de uso **UMA-11: Gestionar Genealogía y DNA**. A diferencia de los UCs anteriores, este UC introduce **nuevas entidades específicas** para el proceso de gestión de genealogía y certificación genética mediante DNA, con particularidades críticas:

1. **Genealogía jerárquica**: Árbol genealógico con validación de aciclicidad y niveles (padre, madre, abuelos, bisabuelos).
2. **Pruebas de DNA**: Ciclo de vida asíncrono con integración de laboratorios externos certificados ISAG.
3. **Certificados de pureza de raza**: Validación con reglas WAHO Stud Book y sellado criptográfico.
4. **Coeficiente de endogamia**: Cálculo automático con algoritmo de Wright (O(V+E)).
5. **Consentimiento explícito versionado**: Para datos genéticos sensibles (GDPR Art. 9) con crypto-shredding.
6. **Datos genéticos cifrados**: AES-256-GCM para resultados de DNA, marcadores genéticos y muestras.
7. **Registro histórico inmutable**: Con firmas PQC + LTV en KIZUSHI.
8. **Integración con laboratorios**: APIs de laboratorios certificados ISAG con fallback asíncrono.
9. **Validación regulatoria**: WAHO Stud Book Rules, ISAG 2023 Panel, SENASA Res. 211/2019.
10. **Exportación HL7 FHIR Genomics**: Recurso MolecularSequence para interoperabilidad clínica.
11. **Cumplimiento de estándares**: GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346, HL7 FHIR R4 Genomics.

### 1.2. Propósito

1. **Definir el esquema físico** de PostgreSQL para las entidades de UC11.
2. **Especificar contratos de datos** para APIs (JSON Schema) y Eventos (CloudEvents).
3. **Diseñar estructuras de cache** en Redis para performance y circuit breakers.
4. **Establecer políticas de almacenamiento** en S3 WORM para datos genéticos cifrados y LTV Archives.
5. **Garantizar integridad transaccional** mediante ACID y Unit of Work.
6. **Garantizar inmutabilidad del audit trail** mediante triggers append-only.
7. **Prevenir race conditions** mediante optimistic locking.
8. **Garantizar seguridad y privacidad** mediante RLS, encriptación y audit trail.
9. **Planificar la escalabilidad** mediante particionamiento.
10. **Servir como fuente de verdad** para DBAs y desarrolladores backend.
11. **Facilitar la trazabilidad** de datos desde el origen hasta el consumo.
12. **Cumplir compliance regulatorio y ético** (GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346).

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Operación principal** | Version + Validate + Track + Alert | **Genealogy + DNA + Certify + Prevent** |
| **Tabla principal** | `uma.atributos_versionados` | **`uma.genealogias`** |
| **Tablas nuevas** | 17 | **18** (+ genealogias, pruebas_dna, certificados_dna, consentimientos_dna, laboratorios_dna, marcadores_geneticos, coeficientes_endogamia, resultados_concordancia, paneles_isag, certificados_pureza, laboratorios_certificados, muestras_dna, firmas_digitales, justificaciones, audit_entries, configuraciones_umbrales, fhir_bundles, consentimiento_versiones) |
| **Enums** | 8 | **10** (+ tipo_prueba, estado_prueba, tipo_certificado, estado_consentimiento, tipo_marcador, nivel_endogamia, estandar_isag, tipo_muestra, resultado_validacion, nivel_pureza) |
| **Transacciones** | Version + Validate + Track + Alert atómico | **Genealogy + DNA + Certify + Prevent atómico** |
| **Audit trail** | Exhaustivo + versionado + snapshot/delta + alertas ML + sincronización | **Exhaustivo + genealogía + pruebas DNA + certificados + consentimientos + crypto-shredding** |
| **Append-only tables** | 4 | **4** (pruebas_dna, certificados_dna, consentimientos_dna, audit_entries) |
| **Optimistic locking** | Sí | **Sí** (genealogias, pruebas_dna) |
| **Soft delete** | Sí | **Sí** (genealogias) |
| **Cifrado column-level** | Sí (justificaciones, snapshots, deltas) | **Sí** (datos genéticos, consentimientos, muestras DNA) |
| **Circuit breaker state** | Sí (5 circuit breakers) | **Sí** (6 circuit breakers: Laboratorios, WAHO, ISAG, SENASA, KIZUSHI, HL7) |
| **Jobs de reintento** | Sí | **Sí** (sincronización con Laboratorios/WAHO/ISAG/SENASA) |
| **Checkpoints** | Sí | **Sí** (para recovery de sincronización) |
| **ML Detection** | Sí (anomalías y tendencias) | **Sí** (endogamia e inconsistencia de parentesco) |
| **Export FHIR** | Sí (HL7 FHIR R4) | **Sí** (HL7 FHIR R4 Genomics - MolecularSequence) |
| **Algoritmos complejos** | Coherencia entre atributos | **Algoritmo de Wright (endogamia), Detección de ciclos** |
| **Certificaciones** | No | **Sí** (Certificado de pureza de raza, certificado de DNA) |
| **Consentimiento** | Consentimiento para atributos clínicos | **Consentimiento explícito para datos genéticos (GDPR Art. 9) con crypto-shredding** |
| **Regulatory compliance** | Exhaustivo | **Exhaustivo** (GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346, HL7 FHIR R4 Genomics) |

### 1.4. Alcance

Este documento cubre:

- ✅ **Modelo Lógico (ERD)** específico para UC11 con 6 entidades principales.
- ✅ **Modelo Físico (DDL)** para PostgreSQL 15+ con 18 tablas nuevas, 10 enums, constraints, índices, RLS, triggers append-only, triggers de validación genealógica, triggers de cifrado, optimistic locking.
- ✅ **JSON Schemas** para Request/Response de API (RegistrarGenealogia, PruebaDNAResponse, CertificadoResponse, ConsentimientoResponse, ExportFile, ValidacionParentescoCommand).
- ✅ **CloudEvents Schema** para 8 eventos de dominio (GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado).
- ✅ **Redis Data Structures** para cache, circuit breakers, distributed locks, checkpoints, secuencias.
- ✅ **S3 Object Structure** para datos genéticos cifrados, muestras DNA, certificados, LTV Archives.
- ✅ **Row Level Security (RLS)** para multi-tenancy.
- ✅ **Triggers append-only** para audit trail inmutable.
- ✅ **Triggers de cifrado** para datos genéticos (AES-256-GCM).
- ✅ **Triggers de validación genealógica** para prevenir ciclos y padres duplicados.
- ✅ **Optimistic locking** con campo `version`.
- ✅ **Soft delete** con campos `deactivated_at` y `estado`.
- ✅ **Estrategias de particionamiento** y escalabilidad.
- ✅ **Data Lineage** y flujos de datos con clasificación de sensibilidad regulatoria/ética.
- ✅ **Políticas de encriptación** y privacidad.
- ✅ **Estrategia de migración** de esquema.
- ✅ **10 ADRs** de modelado de datos específicos de UC11.
- ✅ **20 riesgos** específicos.

### 1.5. No Alcance

- ❌ Modelo de datos de otros UCs (→ sus propios documentos).
- ❌ Modelo de datos global del EPIC (→ `05_Data_Dictionary.md`).
- ❌ Configuración de infraestructura de BD (→ `Integration_Guide.md`).
- ❌ Scripts de migración detallados (→ `11_Import_Migration_Strategy.md`).
- ❌ Modelo de datos de KIDŌ Engine (→ documento específico de KIDŌ).
- ❌ Implementación del algoritmo de Wright (→ repositorio de ML).

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-11) | **Fuente**: entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-11) | **Refina**: clases concretas con atributos |
| `09_Modern_Artifacts.md` (UMA-11) | **Complementa**: Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-11) | **Protege**: amenazas a datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: políticas de privacidad y retención |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: estado del equino |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |

---

## 2. Principios de Modelado de Datos

### 2.1. Los 24 Principios

| # | Principio | Descripción | Implementación en UC11 |
|---|-----------|-------------|----------------------|
| **DM1** | **Single Source of Truth** | Cada dato tiene una única fuente autorizada | `uma.genealogias` es la fuente de genealogía |
| **DM2** | **Normalization (3NF)** | Minimizar redundancia | Tablas separadas para genealogías, pruebas, certificados, consentimientos |
| **DM3** | **Immutability for Audit** | Los datos históricos no se modifican | `uma.pruebas_dna`, `uma.certificados_dna`, `uma.consentimientos_dna`, `uma.audit_entries` son append-only |
| **DM4** | **Soft Deletes** | Los datos no se borran físicamente | Columnas `deactivated_at` y `estado` en genealogias |
| **DM5** | **Multi-Tenancy Isolation** | Datos de tenants aislados | RLS (Row Level Security) por `tenant_id` |
| **DM6** | **Encryption at Rest** | Datos sensibles cifrados | AES-256-GCM para datos genéticos, consentimientos, muestras DNA |
| **DM7** | **Type Safety** | Tipos de datos estrictos | UUID, TIMESTAMPTZ, ENUMs, CHECK constraints |
| **DM8** | **Performance by Design** | Índices para queries críticos | Índices B-Tree en genealogia_id, equino_id, prueba_id, laboratorio_id |
| **DM9** | **Scalability** | Diseñado para crecer | Particionamiento por `tenant_id` y `fecha` |
| **DM10** | **Privacy by Default** | Minimización de datos expuestos | Vistas con masking para perfiles públicos |
| **DM11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado | GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346 |
| **DM12** | **Ethics Compliance by Design** | Ética en IA y datos sensibles integrada | GDPR Art. 9 para datos genéticos, consentimiento versionado |
| **DM13** | **Genetics-Aware** | Procesos genéticos modelados explícitamente | Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA |
| **DM14** | **Genealogy-Aware** | Validación de aciclicidad y jerarquía | GenealogiaSinCiclos, PadresExistentes |
| **DM15** | **Lab-Integration-Aware** | Integración asíncrona con laboratorios | Tablas de jobs_reintento, checkpoints |
| **DM16** | **Consent-Aware** | Consentimiento explícito versionado | ConsentimientoDNA con versionado |
| **DM17** | **Audit-Aware** | Auditoría inmutable modelada | AuditEntry, PruebaDNA, CertificadoDNA, ConsentimientoDNA append-only |
| **DM18** | **Algorithm-Aware** | Algoritmo de Wright para endogamia | CoeficienteEndogamia, AlgoritmoWright |
| **DM19** | **Certification-Aware** | Certificación de pureza de raza | CertificadoPureza, CertificadoDNA |
| **DM20** | **Export-Aware** | Exportación en HL7 FHIR Genomics | FHIRBundle, ExportFormat |
| **DM21** | **Crypto-Shredding-Aware** | Eliminación criptográfica de datos genéticos | GestorDatosGeneticos con key rotation |
| **DM22** | **Optimistic Locking** | Prevención de race conditions | Campo `version` en genealogias, pruebas_dna |
| **DM23** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (Laboratorios, WAHO, ISAG, SENASA) |
| **DM24** | **History-Preservation** | Preservación de historial inmutable | Pruebas, certificados, consentimientos con append-only |

### 2.2. Comparación: Modelo UMA-10 vs. UMA-11

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Tablas principales** | `atributos_versionados` | **`genealogias`** |
| **Tablas de audit** | 4 | **4** (pruebas_dna, certificados_dna, consentimientos_dna, audit_entries) |
| **Tablas de validación** | 7 | **8** (coeficientes_endogamia, resultados_concordancia, paneles_isag, certificados_pureza, laboratorios_certificados, muestras_dna, firmas_digitales, consentimiento_versiones) |
| **Tablas de procesamiento** | 4 | **4** (pruebas_dna, certificados_dna, consentimientos_dna, laboratorios_dna) |
| **Enums** | 8 | **10** |
| **Constraints CHECK** | 40+ | **45+** |
| **Triggers** | 20+ | **25+** |
| **Índices** | 45+ | **50+** |
| **Vistas** | 6 | **7** |
| **RLS Policies** | 17 | **18** |
| **Cifrado column-level** | Sí | **Sí** (datos genéticos, consentimientos, muestras DNA) |
| **Circuit breaker state** | Sí | **Sí** (6 circuit breakers) |
| **Jobs de reintento** | Sí | **Sí** |
| **Checkpoints** | Sí | **Sí** |
| **ML Detection** | Sí | **Sí** (endogamia, inconsistencia de parentesco) |
| **Export FHIR** | Sí | **Sí** (HL7 FHIR R4 Genomics) |
| **Algoritmos complejos** | Coherencia entre atributos | **Algoritmo de Wright, Detección de ciclos** |
| **Certificaciones** | No | **Sí** (Certificado de pureza de raza, certificado de DNA) |
| **Consentimiento** | Consentimiento para atributos clínicos | **Consentimiento explícito para datos genéticos (GDPR Art. 9) con crypto-shredding** |

---

## 3. Modelo Lógico de Datos (ERD)

### 3.1. Diagrama Entidad-Relación

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ GENEALOGIA : "tiene"
    GENEALOGIA ||--o{ PRUEBA_DNA : "tiene"
    GENEALOGIA ||--o{ CERTIFICADO_DNA : "tiene"
    GENEALOGIA ||--o{ CONSENTIMIENTO_DNA : "tiene"
    GENEALOGIA ||--o| COEFICIENTE_ENDOGAMIA : "calcula"
    GENEALOGIA ||--|| FIRMA_DIGITAL : "firmado por"
    GENEALOGIA ||--|| JUSTIFICACION : "contiene"
    GENEALOGIA ||--|| AUDIT_ENTRY : "registrado en"
    PRUEBA_DNA ||--o{ MARCADOR_GENETICO : "tiene"
    PRUEBA_DNA ||--|| LABORATORIO_DNA : "procesada por"
    PRUEBA_DNA ||--|| PANEL_ISAG : "cumple"
    PRUEBA_DNA ||--|| RESULTADO_CONCORDANCIA : "valida"
    PRUEBA_DNA ||--|| MUESTRA_DNA : "contiene"
    CERTIFICADO_DNA ||--|| CERTIFICADO_PUREZA : "incluye"
    CERTIFICADO_DNA ||--|| FIRMA_DIGITAL : "firmado por"
    CERTIFICADO_DNA ||--|| AUDIT_ENTRY : "registrado en"
    CONSENTIMIENTO_DNA ||--|| CONSENTIMIENTO_VERSION : "versionado"
    CONSENTIMIENTO_DNA ||--|| CONFIGURACION_UMBRALES : "configurado con"
    LABORATORIO_DNA ||--|| LABORATORIO_CERTIFICADO : "es"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    GENEALOGIA ||--o| FHIR_BUNDLE : "exporta como"

    EQUINO {
        uuid id PK
        string did_definitivo UK
        string nombre_comun
        string estado_vital
        uuid tenant_id FK
        integer version
    }

    GENEALOGIA {
        uuid id PK
        uuid equino_id FK
        uuid padre_id FK
        uuid madre_id FK
        uuid abuelo_paterno_id FK
        uuid abuela_paterna_id FK
        uuid abuelo_materno_id FK
        uuid abuela_materna_id FK
        uuid coeficiente_endogamia_id FK
        string estado
        uuid tenant_id
        integer version
        datetime deactivated_at
        datetime created_at
        datetime updated_at
    }

    PRUEBA_DNA {
        uuid id PK
        uuid genealogia_id FK
        uuid laboratorio_id FK
        string tipo_prueba
        string estado
        uuid muestra_dna_id FK
        uuid panel_isag_id FK
        uuid resultado_concordancia_id FK
        uuid veterinario_did
        uuid genetista_did
        datetime fecha_toma_muestra
        datetime fecha_recepcion_resultado
        uuid tenant_id
        datetime created_at
    }

    CERTIFICADO_DNA {
        uuid id PK
        uuid prueba_id FK
        uuid certificado_pureza_id FK
        string tipo_certificado
        string estado
        uuid firma_digital_id FK
        uuid audit_entry_id FK
        uuid tenant_id
        datetime created_at
    }

    CONSENTIMIENTO_DNA {
        uuid id PK
        uuid equino_id FK
        uuid propietario_did
        string estado_consentimiento
        integer version_consentimiento
        text texto_consentimiento
        datetime fecha_otorgamiento
        datetime fecha_expiracion
        uuid tenant_id
        datetime created_at
    }

    LABORATORIO_DNA {
        uuid id PK
        string nombre
        string codigo_certificacion
        uuid laboratorio_certificado_id FK
        string pais
        string contacto
        uuid tenant_id
        datetime created_at
    }

    MARCADOR_GENETICO {
        uuid id PK
        uuid prueba_id FK
        string tipo_marcador
        string valor_marcador
        string estandar_isag
        uuid tenant_id
        datetime created_at
    }

    COEFICIENTE_ENDOGAMIA {
        uuid id PK
        uuid genealogia_id FK
        decimal coeficiente
        string nivel_endogamia
        string algoritmo_calculo
        datetime fecha_calculo
        uuid tenant_id
    }

    RESULTADO_CONCORDANCIA {
        uuid id PK
        uuid prueba_id FK
        decimal porcentaje_concordancia
        string resultado_validacion
        integer marcadores_comparados
        datetime fecha_validacion
        uuid tenant_id
    }

    PANEL_ISAG {
        uuid id PK
        string nombre_panel
        string version_panel
        jsonb marcadores_requeridos
        string estandar_isag
        uuid tenant_id
    }

    CERTIFICADO_PUREZA {
        uuid id PK
        string raza
        string nivel_pureza
        jsonb reglas_waho_aplicadas
        datetime fecha_certificacion
        uuid tenant_id
    }

    LABORATORIO_CERTIFICADO {
        uuid id PK
        string nombre
        string codigo_certificacion
        string pais
        string organismo_certificador
        datetime fecha_certificacion
        datetime fecha_expiracion
        boolean activo
        uuid tenant_id
    }

    MUESTRA_DNA {
        uuid id PK
        string codigo_muestra
        string tipo_muestra
        decimal cantidad_muestra
        string unidad_medida
        datetime fecha_toma
        decimal calidad_muestra
        uuid veterinario_did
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
        string tipo_configuracion
        jsonb umbrales
        boolean activa
        uuid tenant_id
    }

    CONSENTIMIENTO_VERSION {
        uuid id PK
        uuid consentimiento_id FK
        integer numero_version
        text texto_version
        datetime fecha_version
        uuid propietario_did
        uuid tenant_id
    }

    FHIR_BUNDLE {
        uuid id PK
        string tipo_recurso
        jsonb contenido_fhir
        datetime fecha_generacion
        uuid tenant_id
    }
```

### 3.2. Descripción de Entidades

| Entidad | Tipo | Descripción | Cardinalidad con Genealogia | Operación en UC11 |
|---------|------|-------------|-----------------------------|-------------------|
| **equinos** | Aggregate Root (EPIC) | Datos principales del equino (lectura + versionado) | 1 | READ + UPDATE version |
| **genealogias** | Entity principal | Gestión de linaje y certificación genética | 1 | **CRUD completo + Certificación** |
| **pruebas_dna** | Entity | Pruebas genéticas realizadas | 0..* | INSERT + UPDATE |
| **certificados_dna** | Entity | Certificados oficiales de DNA | 0..* | INSERT |
| **consentimientos_dna** | Entity | Consentimientos explícitos del propietario | 0..* | INSERT + UPDATE |
| **laboratorios_dna** | Entity | Laboratorios que procesan muestras | 0..* | INSERT |
| **marcadores_geneticos** | Entity | Marcadores genéticos de pruebas | 0..* | INSERT |
| **coeficientes_endogamia** | Value Object | Coeficiente de consanguinidad calculado | 0..1 | INSERT |
| **resultados_concordancia** | Value Object | Resultado de validación de parentesco | 0..1 | INSERT |
| **paneles_isag** | Value Object | Panel de marcadores ISAG utilizado | 0..1 | INSERT |
| **certificados_pureza** | Value Object | Certificado de pureza de raza | 0..1 | INSERT |
| **laboratorios_certificados** | Value Object | Laboratorio con certificación vigente | 0..1 | INSERT |
| **muestras_dna** | Value Object | Muestra de DNA tomada | 0..1 | INSERT |
| **firmas_digitales** | Value Object | Firma digital del Veterinario/Genetista | 0..1 | INSERT |
| **justificaciones** | Value Object | Justificación cifrada de operaciones | 0..1 | INSERT |
| **audit_entries** | Value Object (append-only) | Entrada de audit trail inmutable | 0..* | INSERT (append-only) |
| **firmas_hibridas** | Value Object | Firma PQC + LTV | 0..* | INSERT |
| **configuraciones_umbrales** | Value Object | Configuración de umbrales para alertas | 0..1 | INSERT + UPDATE |
| **consentimiento_versiones** | Value Object | Versiones de consentimiento | 0..* | INSERT |
| **fhir_bundles** | Value Object | Bundle FHIR para exportación | 0..* | INSERT |

### 3.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **CoeficienteEndogamia** | genealogias | coeficiente_endogamia_id | UUID FK | Referencia a coeficiente calculado |
| **ResultadoConcordancia** | pruebas_dna | resultado_concordancia_id | UUID FK | Referencia a resultado de validación |
| **PanelISAG** | pruebas_dna | panel_isag_id | UUID FK | Referencia a panel ISAG utilizado |
| **CertificadoPureza** | certificados_dna | certificado_pureza_id | UUID FK | Referencia a certificado de pureza |
| **LaboratorioCertificado** | laboratorios_dna | laboratorio_certificado_id | UUID FK | Referencia a laboratorio certificado |
| **MuestraDNA** | pruebas_dna | muestra_dna_id | UUID FK | Referencia a muestra de DNA |
| **FirmaDigital** | certificados_dna | firma_digital_id | UUID FK | Referencia a firma digital |
| **Justificacion** | genealogias | justificacion_id | UUID FK | Referencia a justificación |
| **AuditEntry** | certificados_dna | audit_entry_id | UUID FK | Referencia a audit entry |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Firma PQC + LTV |
| **ConfiguracionUmbrales** | consentimientos_dna | configuracion_umbrales_id | UUID FK | Referencia a configuración de umbrales |
| **ConsentimientoVersion** | consentimiento_versiones | (tabla) | Tabla | Versiones de consentimiento |
| **FHIRBundle** | fhir_bundles | (tabla) | Tabla | Bundle FHIR para exportación |

---

## 4. Modelo Físico de Datos (PostgreSQL)

### 4.1. Enumeraciones Personalizadas

```sql
-- Schema creation
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones existentes (reutilizadas de UCs anteriores)
CREATE TYPE uma.sexo_enum AS ENUM ('Macho', 'Hembra', 'Capon');
CREATE TYPE uma.estado_vital_enum AS ENUM ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido', 'NoRegularizado');
CREATE TYPE uma.tipo_identificador_enum AS ENUM ('Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro');

-- NUEVAS enumeraciones para UC11
CREATE TYPE uma.tipo_prueba_enum AS ENUM (
    'Parentesco',
    'Pureza',
    'Enfermedad',
    'Identificacion'
);

CREATE TYPE uma.estado_prueba_enum AS ENUM (
    'Solicitada',
    'MuestraTomada',
    'EnProcesamiento',
    'ResultadosRecibidos',
    'Validada',
    'Certificada',
    'Rechazada',
    'Cancelada'
);

CREATE TYPE uma.tipo_certificado_enum AS ENUM (
    'DNA',
    'PurezaRaza',
    'Endogamia',
    'Genealogia'
);

CREATE TYPE uma.estado_certificado_enum AS ENUM (
    'Borrador',
    'PendienteFirma',
    'Emitido',
    'Revocado',
    'Vencido'
);

CREATE TYPE uma.estado_consentimiento_enum AS ENUM (
    'Pendiente',
    'Otorgado',
    'Renovado',
    'Revocado',
    'Expirado'
);

CREATE TYPE uma.tipo_marcador_enum AS ENUM (
    'STR',
    'SNP',
    'Microsatelite',
    'Indel'
);

CREATE TYPE uma.nivel_endogamia_enum AS ENUM (
    'Bajo',
    'Medio',
    'Alto',
    'Critico'
);

CREATE TYPE uma.estandar_isag_enum AS ENUM (
    'ISAG2023',
    'ISAG2020',
    'ISAG2017',
    'ISAGCustom'
);

CREATE TYPE uma.tipo_muestra_enum AS ENUM (
    'Sangre',
    'Pelo',
    'Saliva',
    'Tejido'
);

CREATE TYPE uma.resultado_validacion_enum AS ENUM (
    'Concordante',
    'Discordante',
    'Pendiente',
    'Invalido'
);

CREATE TYPE uma.nivel_pureza_enum AS ENUM (
    'Puro',
    'Cruzado',
    'Desconocido',
    'EnEvaluacion'
);
```

### 4.2. Tabla Principal: `uma.genealogias` (CRUD Completo + Certificación)

```sql
-- Tabla principal de genealogías
CREATE TABLE uma.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    padre_id UUID REFERENCES uma.equinos(id),
    madre_id UUID REFERENCES uma.equinos(id),
    abuelo_paterno_id UUID REFERENCES uma.equinos(id),
    abuela_paterna_id UUID REFERENCES uma.equinos(id),
    abuelo_materno_id UUID REFERENCES uma.equinos(id),
    abuela_materna_id UUID REFERENCES uma.equinos(id),
    coeficiente_endogamia_id UUID REFERENCES uma.coeficientes_endogamia(id),
    estado VARCHAR(50) NOT NULL DEFAULT 'Activo',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deactivated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de genealogía
    CONSTRAINT chk_genealogias_estado CHECK (
        estado IN ('Activo', 'Desactivado', 'PendienteValidacion')
    ),
    
    -- Constraints de soft delete
    CONSTRAINT chk_genealogias_soft_delete CHECK (
        (deactivated_at IS NULL AND estado != 'Desactivado') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    
    -- Constraints de tenant
    CONSTRAINT chk_genealogias_tenant CHECK (
        tenant_id IS NOT NULL
    ),
    
    -- Constraint de unicidad por equino
    CONSTRAINT uk_genealogias_equino UNIQUE (equino_id) WHERE deactivated_at IS NULL AND estado = 'Activo',
    
    -- Constraint de padres únicos
    CONSTRAINT chk_genealogias_padres_unicos CHECK (
        padre_id IS NULL OR madre_id IS NULL OR padre_id != madre_id
    ),
    
    -- Constraint de aciclicidad (simplificado - se valida en aplicación)
    CONSTRAINT chk_genealogias_no_ciclos CHECK (
        padre_id IS NULL OR madre_id IS NULL OR 
        (padre_id != equino_id AND madre_id != equino_id)
    )
);

-- Índices críticos para UC11
CREATE INDEX idx_genealogias_equino ON uma.genealogias(equino_id);
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_id);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_id);
CREATE INDEX idx_genealogias_abuelo_paterno ON uma.genealogias(abuelo_paterno_id);
CREATE INDEX idx_genealogias_abuela_paterna ON uma.genealogias(abuela_paterna_id);
CREATE INDEX idx_genealogias_abuelo_materno ON uma.genealogias(abuelo_materno_id);
CREATE INDEX idx_genealogias_abuela_materna ON uma.genealogias(abuela_materna_id);
CREATE INDEX idx_genealogias_coeficiente ON uma.genealogias(coeficiente_endogamia_id);
CREATE INDEX idx_genealogias_estado ON uma.genealogias(estado);
CREATE INDEX idx_genealogias_tenant ON uma.genealogias(tenant_id);
CREATE INDEX idx_genealogias_fecha ON uma.genealogias(created_at DESC);
CREATE INDEX idx_genealogias_activos ON uma.genealogias(estado) WHERE deactivated_at IS NULL AND estado = 'Activo';
CREATE INDEX idx_genealogias_desactivados ON uma.genealogias(estado) WHERE deactivated_at IS NOT NULL;

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_genealogias_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER genealogias_updated_at
    BEFORE UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_genealogias_updated_at();

-- Trigger para validar transiciones de estado
CREATE OR REPLACE FUNCTION uma.validar_transicion_estado_genealogia()
RETURNS TRIGGER AS $$
BEGIN
    -- Transiciones válidas según máquina de estados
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

CREATE TRIGGER genealogias_validar_transicion_estado
    BEFORE UPDATE OF estado ON uma.genealogias
    FOR EACH ROW
    WHEN (OLD.estado IS DISTINCT FROM NEW.estado)
    EXECUTE FUNCTION uma.validar_transicion_estado_genealogia();

-- Trigger para optimistic locking
CREATE OR REPLACE FUNCTION uma.validar_optimistic_locking_genealogias()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.version <= OLD.version THEN
        RAISE EXCEPTION 'Optimistic locking conflict: expected version > %, got %', OLD.version, NEW.version;
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER genealogias_optimistic_locking
    BEFORE UPDATE ON uma.genealogias
    FOR EACH ROW
    WHEN (OLD.version IS DISTINCT FROM NEW.version)
    EXECUTE FUNCTION uma.validar_optimistic_locking_genealogias();

-- Trigger para validar aciclicidad (simplificado)
CREATE OR REPLACE FUNCTION uma.validar_no_ciclos_genealogia()
RETURNS TRIGGER AS $$
BEGIN
    -- Validación básica: equino no puede ser su propio padre/madre
    IF NEW.padre_id = NEW.equino_id OR NEW.madre_id = NEW.equino_id THEN
        RAISE EXCEPTION 'Equino no puede ser su propio padre/madre';
    END IF;
    
    -- Validación avanzada de aciclicidad se realiza en aplicación
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER genealogias_validar_no_ciclos
    BEFORE INSERT OR UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_no_ciclos_genealogia();

-- RLS
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.genealogias TO uma_app_role;
REVOKE DELETE ON uma.genealogias FROM uma_app_role; -- Solo soft delete
```

### 4.3. Tabla Nueva: `uma.pruebas_dna` (Append-Only)

```sql
-- Tabla de pruebas de DNA (append-only)
CREATE TABLE uma.pruebas_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    genealogia_id UUID NOT NULL REFERENCES uma.genealogias(id) ON DELETE CASCADE,
    laboratorio_id UUID NOT NULL REFERENCES uma.laboratorios_dna(id),
    tipo_prueba uma.tipo_prueba_enum NOT NULL,
    estado uma.estado_prueba_enum NOT NULL DEFAULT 'Solicitada',
    muestra_dna_id UUID NOT NULL REFERENCES uma.muestras_dna(id),
    panel_isag_id UUID NOT NULL REFERENCES uma.paneles_isag(id),
    resultado_concordancia_id UUID REFERENCES uma.resultados_concordancia(id),
    veterinario_did VARCHAR(255) NOT NULL,
    genetista_did VARCHAR(255),
    fecha_toma_muestra TIMESTAMPTZ NOT NULL,
    fecha_recepcion_resultado TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de prueba
    CONSTRAINT chk_pruebas_tipo CHECK (
        tipo_prueba IN ('Parentesco', 'Pureza', 'Enfermedad', 'Identificacion')
    ),
    CONSTRAINT chk_pruebas_estado CHECK (
        estado IN ('Solicitada', 'MuestraTomada', 'EnProcesamiento', 'ResultadosRecibidos', 'Validada', 'Certificada', 'Rechazada', 'Cancelada')
    ),
    CONSTRAINT chk_pruebas_fecha_toma CHECK (
        fecha_toma_muestra <= NOW()
    ),
    CONSTRAINT chk_pruebas_fecha_recepcion CHECK (
        fecha_recepcion_resultado IS NULL OR fecha_recepcion_resultado >= fecha_toma_muestra
    ),
    CONSTRAINT chk_pruebas_veterinario_did CHECK (
        veterinario_did ~ '^did:hayate:'
    ),
    CONSTRAINT chk_pruebas_genetista_did CHECK (
        genetista_did IS NULL OR genetista_did ~ '^did:hayate:'
    )
);

-- Índices
CREATE INDEX idx_pruebas_dna_genealogia ON uma.pruebas_dna(genealogia_id);
CREATE INDEX idx_pruebas_dna_laboratorio ON uma.pruebas_dna(laboratorio_id);
CREATE INDEX idx_pruebas_dna_tipo ON uma.pruebas_dna(tipo_prueba);
CREATE INDEX idx_pruebas_dna_estado ON uma.pruebas_dna(estado);
CREATE INDEX idx_pruebas_dna_veterinario ON uma.pruebas_dna(veterinario_did);
CREATE INDEX idx_pruebas_dna_genetista ON uma.pruebas_dna(genetista_did);
CREATE INDEX idx_pruebas_dna_fecha_toma ON uma.pruebas_dna(fecha_toma_muestra DESC);
CREATE INDEX idx_pruebas_dna_fecha_recepcion ON uma.pruebas_dna(fecha_recepcion_resultado DESC);
CREATE INDEX idx_pruebas_dna_tenant ON uma.pruebas_dna(tenant_id);
CREATE INDEX idx_pruebas_dna_vigentes ON uma.pruebas_dna(estado) WHERE estado NOT IN ('Cancelada', 'Rechazada');

-- Triggers para prevenir modificaciones (append-only)
CREATE OR REPLACE FUNCTION uma.prevent_pruebas_dna_update()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'No se permite modificar pruebas_dna. Tabla es append-only.';
    RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER pruebas_dna_no_update
    BEFORE UPDATE ON uma.pruebas_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_pruebas_dna_update();

CREATE TRIGGER pruebas_dna_no_delete
    BEFORE DELETE ON uma.pruebas_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_pruebas_dna_update();

-- RLS
ALTER TABLE uma.pruebas_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY pruebas_dna_tenant_isolation ON uma.pruebas_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.pruebas_dna FROM PUBLIC;
GRANT INSERT, SELECT ON uma.pruebas_dna TO uma_app_role;
GRANT SELECT ON uma.pruebas_dna TO uma_audit_role;
```

### 4.4. Tabla Nueva: `uma.certificados_dna` (Append-Only)

```sql
-- Tabla de certificados de DNA (append-only)
CREATE TABLE uma.certificados_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prueba_id UUID NOT NULL REFERENCES uma.pruebas_dna(id) ON DELETE CASCADE,
    certificado_pureza_id UUID REFERENCES uma.certificados_pureza(id),
    tipo_certificado uma.tipo_certificado_enum NOT NULL,
    estado uma.estado_certificado_enum NOT NULL DEFAULT 'Borrador',
    firma_digital_id UUID NOT NULL REFERENCES uma.firmas_digitales(id),
    audit_entry_id UUID NOT NULL REFERENCES uma.audit_entries(id),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de certificado
    CONSTRAINT chk_certificados_tipo CHECK (
        tipo_certificado IN ('DNA', 'PurezaRaza', 'Endogamia', 'Genealogia')
    ),
    CONSTRAINT chk_certificados_estado CHECK (
        estado IN ('Borrador', 'PendienteFirma', 'Emitido', 'Revocado', 'Vencido')
    )
);

-- Índices
CREATE INDEX idx_certificados_dna_prueba ON uma.certificados_dna(prueba_id);
CREATE INDEX idx_certificados_dna_tipo ON uma.certificados_dna(tipo_certificado);
CREATE INDEX idx_certificados_dna_estado ON uma.certificados_dna(estado);
CREATE INDEX idx_certificados_dna_firma ON uma.certificados_dna(firma_digital_id);
CREATE INDEX idx_certificados_dna_audit ON uma.certificados_dna(audit_entry_id);
CREATE INDEX idx_certificados_dna_tenant ON uma.certificados_dna(tenant_id);
CREATE INDEX idx_certificados_dna_vigentes ON uma.certificados_dna(estado) WHERE estado IN ('Emitido');

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER certificados_dna_no_update
    BEFORE UPDATE ON uma.certificados_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_certificados_dna_update();

CREATE TRIGGER certificados_dna_no_delete
    BEFORE DELETE ON uma.certificados_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_certificados_dna_update();

-- RLS
ALTER TABLE uma.certificados_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_dna_tenant_isolation ON uma.certificados_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.certificados_dna FROM PUBLIC;
GRANT INSERT, SELECT ON uma.certificados_dna TO uma_app_role;
GRANT SELECT ON uma.certificados_dna TO uma_audit_role;
```

### 4.5. Tabla Nueva: `uma.consentimientos_dna` (Append-Only con Versionado)

```sql
-- Tabla de consentimientos de DNA (append-only con versionado)
CREATE TABLE uma.consentimientos_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    propietario_did VARCHAR(255) NOT NULL,
    estado_consentimiento uma.estado_consentimiento_enum NOT NULL DEFAULT 'Pendiente',
    version_consentimiento INTEGER NOT NULL DEFAULT 1,
    texto_consentimiento TEXT NOT NULL,
    fecha_otorgamiento TIMESTAMPTZ NOT NULL,
    fecha_expiracion TIMESTAMPTZ,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de consentimiento
    CONSTRAINT chk_consentimientos_estado CHECK (
        estado_consentimiento IN ('Pendiente', 'Otorgado', 'Renovado', 'Revocado', 'Expirado')
    ),
    CONSTRAINT chk_consentimientos_version CHECK (
        version_consentimiento >= 1
    ),
    CONSTRAINT chk_consentimientos_texto CHECK (
        LENGTH(texto_consentimiento) >= 50
    ),
    CONSTRAINT chk_consentimientos_fecha_otorgamiento CHECK (
        fecha_otorgamiento <= NOW()
    ),
    CONSTRAINT chk_consentimientos_fecha_expiracion CHECK (
        fecha_expiracion IS NULL OR fecha_expiracion > fecha_otorgamiento
    ),
    CONSTRAINT chk_consentimientos_propietario_did CHECK (
        propietario_did ~ '^did:hayate:'
    )
);

-- Índices
CREATE INDEX idx_consentimientos_dna_equino ON uma.consentimientos_dna(equino_id);
CREATE INDEX idx_consentimientos_dna_propietario ON uma.consentimientos_dna(propietario_did);
CREATE INDEX idx_consentimientos_dna_estado ON uma.consentimientos_dna(estado_consentimiento);
CREATE INDEX idx_consentimientos_dna_version ON uma.consentimientos_dna(version_consentimiento);
CREATE INDEX idx_consentimientos_dna_fecha_otorgamiento ON uma.consentimientos_dna(fecha_otorgamiento DESC);
CREATE INDEX idx_consentimientos_dna_fecha_expiracion ON uma.consentimientos_dna(fecha_expiracion);
CREATE INDEX idx_consentimientos_dna_tenant ON uma.consentimientos_dna(tenant_id);
CREATE INDEX idx_consentimientos_dna_vigentes ON uma.consentimientos_dna(estado_consentimiento) WHERE estado_consentimiento = 'Otorgado';

-- Triggers para prevenir modificaciones (append-only)
CREATE TRIGGER consentimientos_dna_no_update
    BEFORE UPDATE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_dna_update();

CREATE TRIGGER consentimientos_dna_no_delete
    BEFORE DELETE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_dna_update();

-- RLS
ALTER TABLE uma.consentimientos_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_dna_tenant_isolation ON uma.consentimientos_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants (append-only)
REVOKE UPDATE, DELETE ON uma.consentimientos_dna FROM PUBLIC;
GRANT INSERT, SELECT ON uma.consentimientos_dna TO uma_app_role;
GRANT SELECT ON uma.consentimientos_dna TO uma_dpo_role;
GRANT SELECT ON uma.consentimientos_dna TO uma_audit_role;
```

### 4.6. Tabla Nueva: `uma.laboratorios_dna`

```sql
-- Tabla de laboratorios de DNA
CREATE TABLE uma.laboratorios_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    codigo_certificacion VARCHAR(100) NOT NULL,
    laboratorio_certificado_id UUID NOT NULL REFERENCES uma.laboratorios_certificados(id),
    pais VARCHAR(100) NOT NULL,
    contacto VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de laboratorio
    CONSTRAINT chk_laboratorios_nombre CHECK (
        LENGTH(nombre) > 0
    ),
    CONSTRAINT chk_laboratorios_codigo CHECK (
        LENGTH(codigo_certificacion) > 0
    ),
    CONSTRAINT chk_laboratorios_pais CHECK (
        LENGTH(pais) > 0
    ),
    CONSTRAINT chk_laboratorios_contacto CHECK (
        LENGTH(contacto) > 0
    ),
    CONSTRAINT uk_laboratorios_codigo_tenant UNIQUE (codigo_certificacion, tenant_id)
);

-- Índices
CREATE INDEX idx_laboratorios_dna_certificado ON uma.laboratorios_dna(laboratorio_certificado_id);
CREATE INDEX idx_laboratorios_dna_pais ON uma.laboratorios_dna(pais);
CREATE INDEX idx_laboratorios_dna_tenant ON uma.laboratorios_dna(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER laboratorios_dna_updated_at
    BEFORE UPDATE ON uma.laboratorios_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_genealogias_updated_at();

-- RLS
ALTER TABLE uma.laboratorios_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_dna_tenant_isolation ON uma.laboratorios_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.laboratorios_dna TO uma_app_role;
REVOKE DELETE ON uma.laboratorios_dna FROM uma_app_role;
```

### 4.7. Tabla Nueva: `uma.marcadores_geneticos`

```sql
-- Tabla de marcadores genéticos
CREATE TABLE uma.marcadores_geneticos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prueba_id UUID NOT NULL REFERENCES uma.pruebas_dna(id) ON DELETE CASCADE,
    tipo_marcador uma.tipo_marcador_enum NOT NULL,
    valor_marcador TEXT NOT NULL,
    estandar_isag uma.estandar_isag_enum NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de marcador
    CONSTRAINT chk_marcadores_tipo CHECK (
        tipo_marcador IN ('STR', 'SNP', 'Microsatelite', 'Indel')
    ),
    CONSTRAINT chk_marcadores_valor CHECK (
        LENGTH(valor_marcador) > 0
    ),
    CONSTRAINT chk_marcadores_estandar CHECK (
        estandar_isag IN ('ISAG2023', 'ISAG2020', 'ISAG2017', 'ISAGCustom')
    )
);

-- Índices
CREATE INDEX idx_marcadores_geneticos_prueba ON uma.marcadores_geneticos(prueba_id);
CREATE INDEX idx_marcadores_geneticos_tipo ON uma.marcadores_geneticos(tipo_marcador);
CREATE INDEX idx_marcadores_geneticos_estandar ON uma.marcadores_geneticos(estandar_isag);
CREATE INDEX idx_marcadores_geneticos_tenant ON uma.marcadores_geneticos(tenant_id);

-- RLS
ALTER TABLE uma.marcadores_geneticos ENABLE ROW LEVEL SECURITY;
CREATE POLICY marcadores_geneticos_tenant_isolation ON uma.marcadores_geneticos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.marcadores_geneticos TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.marcadores_geneticos FROM uma_app_role;
```

### 4.8. Tabla Nueva: `uma.coeficientes_endogamia`

```sql
-- Tabla de coeficientes de endogamia
CREATE TABLE uma.coeficientes_endogamia (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    genealogia_id UUID NOT NULL REFERENCES uma.genealogias(id) ON DELETE CASCADE,
    coeficiente DECIMAL(5,4) NOT NULL,
    nivel_endogamia uma.nivel_endogamia_enum NOT NULL,
    algoritmo_calculo VARCHAR(100) NOT NULL DEFAULT 'Wright',
    fecha_calculo TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de coeficiente
    CONSTRAINT chk_coeficientes_valor CHECK (
        coeficiente >= 0 AND coeficiente <= 1
    ),
    CONSTRAINT chk_coeficientes_nivel CHECK (
        nivel_endogamia IN ('Bajo', 'Medio', 'Alto', 'Critico')
    ),
    CONSTRAINT chk_coeficientes_algoritmo CHECK (
        LENGTH(algoritmo_calculo) > 0
    ),
    CONSTRAINT chk_coeficientes_fecha CHECK (
        fecha_calculo <= NOW()
    )
);

-- Índices
CREATE INDEX idx_coeficientes_endogamia_genealogia ON uma.coeficientes_endogamia(genealogia_id);
CREATE INDEX idx_coeficientes_endogamia_nivel ON uma.coeficientes_endogamia(nivel_endogamia);
CREATE INDEX idx_coeficientes_endogamia_fecha ON uma.coeficientes_endogamia(fecha_calculo DESC);
CREATE INDEX idx_coeficientes_endogamia_tenant ON uma.coeficientes_endogamia(tenant_id);

-- RLS
ALTER TABLE uma.coeficientes_endogamia ENABLE ROW LEVEL SECURITY;
CREATE POLICY coeficientes_endogamia_tenant_isolation ON uma.coeficientes_endogamia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.coeficientes_endogamia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.coeficientes_endogamia FROM uma_app_role;
```

### 4.9. Tabla Nueva: `uma.resultados_concordancia`

```sql
-- Tabla de resultados de concordancia
CREATE TABLE uma.resultados_concordancia (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prueba_id UUID NOT NULL REFERENCES uma.pruebas_dna(id) ON DELETE CASCADE,
    porcentaje_concordancia DECIMAL(5,2) NOT NULL,
    resultado_validacion uma.resultado_validacion_enum NOT NULL,
    marcadores_comparados INTEGER NOT NULL,
    fecha_validacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de resultado
    CONSTRAINT chk_resultados_porcentaje CHECK (
        porcentaje_concordancia >= 0 AND porcentaje_concordancia <= 100
    ),
    CONSTRAINT chk_resultados_validacion CHECK (
        resultado_validacion IN ('Concordante', 'Discordante', 'Pendiente', 'Invalido')
    ),
    CONSTRAINT chk_resultados_marcadores CHECK (
        marcadores_comparados >= 0
    ),
    CONSTRAINT chk_resultados_fecha CHECK (
        fecha_validacion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_resultados_concordancia_prueba ON uma.resultados_concordancia(prueba_id);
CREATE INDEX idx_resultados_concordancia_validacion ON uma.resultados_concordancia(resultado_validacion);
CREATE INDEX idx_resultados_concordancia_fecha ON uma.resultados_concordancia(fecha_validacion DESC);
CREATE INDEX idx_resultados_concordancia_tenant ON uma.resultados_concordancia(tenant_id);

-- RLS
ALTER TABLE uma.resultados_concordancia ENABLE ROW LEVEL SECURITY;
CREATE POLICY resultados_concordancia_tenant_isolation ON uma.resultados_concordancia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.resultados_concordancia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.resultados_concordancia FROM uma_app_role;
```

### 4.10. Tabla Nueva: `uma.paneles_isag`

```sql
-- Tabla de paneles ISAG
CREATE TABLE uma.paneles_isag (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre_panel VARCHAR(255) NOT NULL,
    version_panel VARCHAR(50) NOT NULL,
    marcadores_requeridos JSONB NOT NULL,
    estandar_isag uma.estandar_isag_enum NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de panel
    CONSTRAINT chk_paneles_nombre CHECK (
        LENGTH(nombre_panel) > 0
    ),
    CONSTRAINT chk_paneles_version CHECK (
        LENGTH(version_panel) > 0
    ),
    CONSTRAINT chk_paneles_marcadores CHECK (
        jsonb_typeof(marcadores_requeridos) = 'array'
    ),
    CONSTRAINT chk_paneles_estandar CHECK (
        estandar_isag IN ('ISAG2023', 'ISAG2020', 'ISAG2017', 'ISAGCustom')
    ),
    CONSTRAINT uk_paneles_nombre_version_tenant UNIQUE (nombre_panel, version_panel, tenant_id)
);

-- Índices
CREATE INDEX idx_paneles_isag_estandar ON uma.paneles_isag(estandar_isag);
CREATE INDEX idx_paneles_isag_tenant ON uma.paneles_isag(tenant_id);
CREATE INDEX idx_paneles_isag_marcadores ON uma.paneles_isag USING GIN (marcadores_requeridos);

-- Trigger para updated_at
CREATE TRIGGER paneles_isag_updated_at
    BEFORE UPDATE ON uma.paneles_isag
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_genealogias_updated_at();

-- RLS
ALTER TABLE uma.paneles_isag ENABLE ROW LEVEL SECURITY;
CREATE POLICY paneles_isag_tenant_isolation ON uma.paneles_isag
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.paneles_isag TO uma_app_role;
REVOKE DELETE ON uma.paneles_isag FROM uma_app_role;
```

### 4.11. Tabla Nueva: `uma.certificados_pureza`

```sql
-- Tabla de certificados de pureza
CREATE TABLE uma.certificados_pureza (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    raza VARCHAR(100) NOT NULL,
    nivel_pureza uma.nivel_pureza_enum NOT NULL,
    reglas_waho_aplicadas JSONB NOT NULL,
    fecha_certificacion TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de certificado
    CONSTRAINT chk_certificados_pureza_raza CHECK (
        LENGTH(raza) > 0
    ),
    CONSTRAINT chk_certificados_pureza_nivel CHECK (
        nivel_pureza IN ('Puro', 'Cruzado', 'Desconocido', 'EnEvaluacion')
    ),
    CONSTRAINT chk_certificados_pureza_reglas CHECK (
        jsonb_typeof(reglas_waho_aplicadas) = 'array'
    ),
    CONSTRAINT chk_certificados_pureza_fecha CHECK (
        fecha_certificacion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_certificados_pureza_raza ON uma.certificados_pureza(raza);
CREATE INDEX idx_certificados_pureza_nivel ON uma.certificados_pureza(nivel_pureza);
CREATE INDEX idx_certificados_pureza_fecha ON uma.certificados_pureza(fecha_certificacion DESC);
CREATE INDEX idx_certificados_pureza_tenant ON uma.certificados_pureza(tenant_id);
CREATE INDEX idx_certificados_pureza_reglas ON uma.certificados_pureza USING GIN (reglas_waho_aplicadas);

-- RLS
ALTER TABLE uma.certificados_pureza ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_pureza_tenant_isolation ON uma.certificados_pureza
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.certificados_pureza TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.certificados_pureza FROM uma_app_role;
```

### 4.12. Tabla Nueva: `uma.laboratorios_certificados`

```sql
-- Tabla de laboratorios certificados
CREATE TABLE uma.laboratorios_certificados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    codigo_certificacion VARCHAR(100) NOT NULL,
    pais VARCHAR(100) NOT NULL,
    organismo_certificador VARCHAR(255) NOT NULL,
    fecha_certificacion TIMESTAMPTZ NOT NULL,
    fecha_expiracion TIMESTAMPTZ NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de laboratorio certificado
    CONSTRAINT chk_laboratorios_certificados_nombre CHECK (
        LENGTH(nombre) > 0
    ),
    CONSTRAINT chk_laboratorios_certificados_codigo CHECK (
        LENGTH(codigo_certificacion) > 0
    ),
    CONSTRAINT chk_laboratorios_certificados_pais CHECK (
        LENGTH(pais) > 0
    ),
    CONSTRAINT chk_laboratorios_certificados_organismo CHECK (
        LENGTH(organismo_certificador) > 0
    ),
    CONSTRAINT chk_laboratorios_certificados_fechas CHECK (
        fecha_expiracion > fecha_certificacion
    ),
    CONSTRAINT uk_laboratorios_certificados_codigo UNIQUE (codigo_certificacion)
);

-- Índices
CREATE INDEX idx_laboratorios_certificados_codigo ON uma.laboratorios_certificados(codigo_certificacion);
CREATE INDEX idx_laboratorios_certificados_activo ON uma.laboratorios_certificados(activo) WHERE activo = TRUE;
CREATE INDEX idx_laboratorios_certificados_expiracion ON uma.laboratorios_certificados(fecha_expiracion);
CREATE INDEX idx_laboratorios_certificados_tenant ON uma.laboratorios_certificados(tenant_id);

-- Trigger para updated_at
CREATE TRIGGER laboratorios_certificados_updated_at
    BEFORE UPDATE ON uma.laboratorios_certificados
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_genealogias_updated_at();

-- RLS
ALTER TABLE uma.laboratorios_certificados ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_certificados_tenant_isolation ON uma.laboratorios_certificados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT, UPDATE ON uma.laboratorios_certificados TO uma_app_role;
REVOKE DELETE ON uma.laboratorios_certificados FROM uma_app_role;
```

### 4.13. Tabla Nueva: `uma.muestras_dna`

```sql
-- Tabla de muestras de DNA
CREATE TABLE uma.muestras_dna (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codigo_muestra VARCHAR(100) NOT NULL,
    tipo_muestra uma.tipo_muestra_enum NOT NULL,
    cantidad_muestra DECIMAL(10,2) NOT NULL,
    unidad_medida VARCHAR(20) NOT NULL DEFAULT 'ml',
    fecha_toma TIMESTAMPTZ NOT NULL,
    calidad_muestra DECIMAL(5,2) NOT NULL,
    veterinario_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de muestra
    CONSTRAINT chk_muestras_codigo CHECK (
        LENGTH(codigo_muestra) > 0
    ),
    CONSTRAINT chk_muestras_tipo CHECK (
        tipo_muestra IN ('Sangre', 'Pelo', 'Saliva', 'Tejido')
    ),
    CONSTRAINT chk_muestras_cantidad CHECK (
        cantidad_muestra > 0
    ),
    CONSTRAINT chk_muestras_unidad CHECK (
        LENGTH(unidad_medida) > 0
    ),
    CONSTRAINT chk_muestras_fecha CHECK (
        fecha_toma <= NOW()
    ),
    CONSTRAINT chk_muestras_calidad CHECK (
        calidad_muestra >= 0 AND calidad_muestra <= 100
    ),
    CONSTRAINT chk_muestras_veterinario_did CHECK (
        veterinario_did ~ '^did:hayate:'
    ),
    CONSTRAINT uk_muestras_codigo UNIQUE (codigo_muestra)
);

-- Índices
CREATE INDEX idx_muestras_dna_codigo ON uma.muestras_dna(codigo_muestra);
CREATE INDEX idx_muestras_dna_tipo ON uma.muestras_dna(tipo_muestra);
CREATE INDEX idx_muestras_dna_calidad ON uma.muestras_dna(calidad_muestra);
CREATE INDEX idx_muestras_dna_veterinario ON uma.muestras_dna(veterinario_did);
CREATE INDEX idx_muestras_dna_fecha ON uma.muestras_dna(fecha_toma DESC);
CREATE INDEX idx_muestras_dna_tenant ON uma.muestras_dna(tenant_id);

-- RLS
ALTER TABLE uma.muestras_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY muestras_dna_tenant_isolation ON uma.muestras_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.muestras_dna TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.muestras_dna FROM uma_app_role;
```

### 4.14. Tabla Nueva: `uma.consentimiento_versiones`

```sql
-- Tabla de versiones de consentimiento
CREATE TABLE uma.consentimiento_versiones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    consentimiento_id UUID NOT NULL REFERENCES uma.consentimientos_dna(id) ON DELETE CASCADE,
    numero_version INTEGER NOT NULL,
    texto_version TEXT NOT NULL,
    fecha_version TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    propietario_did VARCHAR(255) NOT NULL,
    tenant_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints de versión
    CONSTRAINT chk_consentimiento_versiones_numero CHECK (
        numero_version >= 1
    ),
    CONSTRAINT chk_consentimiento_versiones_texto CHECK (
        LENGTH(texto_version) >= 50
    ),
    CONSTRAINT chk_consentimiento_versiones_fecha CHECK (
        fecha_version <= NOW()
    ),
    CONSTRAINT chk_consentimiento_versiones_propietario_did CHECK (
        propietario_did ~ '^did:hayate:'
    )
);

-- Índices
CREATE INDEX idx_consentimiento_versiones_consentimiento ON uma.consentimiento_versiones(consentimiento_id);
CREATE INDEX idx_consentimiento_versiones_numero ON uma.consentimiento_versiones(numero_version);
CREATE INDEX idx_consentimiento_versiones_propietario ON uma.consentimiento_versiones(propietario_did);
CREATE INDEX idx_consentimiento_versiones_fecha ON uma.consentimiento_versiones(fecha_version DESC);
CREATE INDEX idx_consentimiento_versiones_tenant ON uma.consentimiento_versiones(tenant_id);

-- RLS
ALTER TABLE uma.consentimiento_versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimiento_versiones_tenant_isolation ON uma.consentimiento_versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants
GRANT SELECT, INSERT ON uma.consentimiento_versiones TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.consentimiento_versiones FROM uma_app_role;
```

### 4.15. Tablas Reutilizadas de UC10

Las siguientes tablas se reutilizan de UC10 con las mismas estructuras:

- `uma.firmas_digitales` - Firmas digitales del Veterinario/Genetista
- `uma.justificaciones` - Justificaciones cifradas
- `uma.audit_entries` - Audit trail inmutable
- `uma.firmas_hibridas` - Firmas PQC + LTV
- `uma.configuraciones_umbrales` - Configuración de umbrales para alertas
- `uma.fhir_bundles` - Bundles FHIR para exportación

---

## 5. Modelo de Datos para APIs (JSON Schemas)

### 5.1. Request Schema: `RegistrarGenealogiaRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RegistrarGenealogiaRequest",
  "type": "object",
  "required": ["equino_id", "padre_id", "madre_id", "abuelos", "consentimiento_id"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino"
    },
    "padre_id": {
      "type": ["string", "null"],
      "format": "uuid",
      "description": "ID del padre (opcional)"
    },
    "madre_id": {
      "type": ["string", "null"],
      "format": "uuid",
      "description": "ID de la madre (opcional)"
    },
    "abuelos": {
      "type": "array",
      "items": {
        "type": ["string", "null"],
        "format": "uuid"
      },
      "minItems": 0,
      "maxItems": 4,
      "description": "IDs de abuelos [abuelo_paterno, abuela_paterna, abuelo_materno, abuela_materna]"
    },
    "consentimiento_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del consentimiento del propietario"
    }
  },
  "additionalProperties": false
}
```

### 5.2. Request Schema: `SolicitarPruebaDNARequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SolicitarPruebaDNARequest",
  "type": "object",
  "required": ["genealogia_id", "tipo_prueba", "laboratorio_id", "muestra", "panel_isag_id"],
  "properties": {
    "genealogia_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID de la genealogía"
    },
    "tipo_prueba": {
      "type": "string",
      "enum": ["Parentesco", "Pureza", "Enfermedad", "Identificacion"],
      "description": "Tipo de prueba de DNA"
    },
    "laboratorio_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del laboratorio certificado"
    },
    "muestra": {
      "type": "object",
      "required": ["codigo_muestra", "tipo_muestra", "cantidad_muestra", "unidad_medida", "calidad_muestra"],
      "properties": {
        "codigo_muestra": { "type": "string" },
        "tipo_muestra": { "type": "string", "enum": ["Sangre", "Pelo", "Saliva", "Tejido"] },
        "cantidad_muestra": { "type": "number", "minimum": 0 },
        "unidad_medida": { "type": "string" },
        "calidad_muestra": { "type": "number", "minimum": 0, "maximum": 100 }
      }
    },
    "panel_isag_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del panel ISAG"
    }
  },
  "additionalProperties": false
}
```

### 5.3. Request Schema: `CertificarPurezaRazaRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CertificarPurezaRazaRequest",
  "type": "object",
  "required": ["prueba_id", "raza", "reglas_waho"],
  "properties": {
    "prueba_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID de la prueba de DNA"
    },
    "raza": {
      "type": "string",
      "description": "Raza del equino"
    },
    "reglas_waho": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Reglas WAHO aplicadas"
    },
    "firma_digital": {
      "type": "object",
      "required": ["algoritmo", "valor", "certificado"],
      "properties": {
        "algoritmo": { "type": "string", "enum": ["Ed25519", "ML-DSA-65"] },
        "valor": { "type": "string" },
        "certificado": { "type": "string" }
      },
      "description": "Firma digital del Genetista"
    }
  },
  "additionalProperties": false
}
```

### 5.4. Request Schema: `GestionarConsentimientoRequest`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GestionarConsentimientoRequest",
  "type": "object",
  "required": ["equino_id", "propietario_did", "texto_consentimiento", "fecha_expiracion"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID del equino"
    },
    "propietario_did": {
      "type": "string",
      "pattern": "^did:hayate:",
      "description": "DID del propietario"
    },
    "texto_consentimiento": {
      "type": "string",
      "minLength": 50,
      "maxLength": 5000,
      "description": "Texto del consentimiento (mín. 50 caracteres)"
    },
    "fecha_expiracion": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de expiración del consentimiento"
    }
  },
  "additionalProperties": false
}
```

### 5.5. Response Schema: `GenealogiaResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GenealogiaResponse",
  "type": "object",
  "required": ["id", "equino_id", "padre_id", "madre_id", "abuelos", "coeficiente_endogamia"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "padre_id": {
      "type": ["string", "null"],
      "format": "uuid"
    },
    "madre_id": {
      "type": ["string", "null"],
      "format": "uuid"
    },
    "abuelos": {
      "type": "object",
      "properties": {
        "abuelo_paterno_id": { "type": ["string", "null"], "format": "uuid" },
        "abuela_paterna_id": { "type": ["string", "null"], "format": "uuid" },
        "abuelo_materno_id": { "type": ["string", "null"], "format": "uuid" },
        "abuela_materna_id": { "type": ["string", "null"], "format": "uuid" }
      }
    },
    "coeficiente_endogamia": {
      "type": "object",
      "properties": {
        "valor": { "type": "number", "minimum": 0, "maximum": 1 },
        "nivel": { "type": "string", "enum": ["Bajo", "Medio", "Alto", "Critico"] }
      }
    },
    "audit_trail_ref": {
      "type": "string"
    },
    "warning": {
      "type": "string",
      "description": "Advertencia opcional (ej: 'Sincronización pendiente')"
    }
  },
  "additionalProperties": false
}
```

### 5.6. Response Schema: `PruebaDNAResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PruebaDNAResponse",
  "type": "object",
  "required": ["id", "genealogia_id", "laboratorio_id", "tipo_prueba", "estado"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "genealogia_id": {
      "type": "string",
      "format": "uuid"
    },
    "laboratorio_id": {
      "type": "string",
      "format": "uuid"
    },
    "tipo_prueba": {
      "type": "string",
      "enum": ["Parentesco", "Pureza", "Enfermedad", "Identificacion"]
    },
    "estado": {
      "type": "string",
      "enum": ["Solicitada", "MuestraTomada", "EnProcesamiento", "ResultadosRecibidos", "Validada", "Certificada", "Rechazada", "Cancelada"]
    },
    "fecha_toma_muestra": {
      "type": "string",
      "format": "date-time"
    },
    "fecha_recepcion_resultado": {
      "type": ["string", "null"],
      "format": "date-time"
    },
    "resultado_concordancia": {
      "type": ["object", "null"],
      "properties": {
        "porcentaje_concordancia": { "type": "number", "minimum": 0, "maximum": 100 },
        "resultado_validacion": { "type": "string", "enum": ["Concordante", "Discordante", "Pendiente", "Invalido"] },
        "marcadores_comparados": { "type": "integer" }
      }
    }
  },
  "additionalProperties": false
}
```

### 5.7. Response Schema: `CertificadoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CertificadoResponse",
  "type": "object",
  "required": ["id", "prueba_id", "tipo_certificado", "estado"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "prueba_id": {
      "type": "string",
      "format": "uuid"
    },
    "tipo_certificado": {
      "type": "string",
      "enum": ["DNA", "PurezaRaza", "Endogamia", "Genealogia"]
    },
    "estado": {
      "type": "string",
      "enum": ["Borrador", "PendienteFirma", "Emitido", "Revocado", "Vencido"]
    },
    "certificado_pureza": {
      "type": ["object", "null"],
      "properties": {
        "raza": { "type": "string" },
        "nivel_pureza": { "type": "string", "enum": ["Puro", "Cruzado", "Desconocido", "EnEvaluacion"] },
        "reglas_waho_aplicadas": { "type": "array", "items": { "type": "string" } }
      }
    },
    "audit_trail_ref": {
      "type": "string"
    }
  },
  "additionalProperties": false
}
```

### 5.8. Response Schema: `ConsentimientoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ConsentimientoResponse",
  "type": "object",
  "required": ["id", "equino_id", "propietario_did", "estado_consentimiento", "version_consentimiento"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "propietario_did": {
      "type": "string",
      "pattern": "^did:hayate:"
    },
    "estado_consentimiento": {
      "type": "string",
      "enum": ["Pendiente", "Otorgado", "Renovado", "Revocado", "Expirado"]
    },
    "version_consentimiento": {
      "type": "integer",
      "minimum": 1
    },
    "fecha_otorgamiento": {
      "type": "string",
      "format": "date-time"
    },
    "fecha_expiracion": {
      "type": ["string", "null"],
      "format": "date-time"
    }
  },
  "additionalProperties": false
}
```

### 5.9. Response Schema: `ExportFileResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ExportFileResponse",
  "type": "object",
  "required": ["nombre", "content_type", "download_url"],
  "properties": {
    "nombre": {
      "type": "string",
      "description": "Nombre del archivo"
    },
    "content_type": {
      "type": "string",
      "description": "Tipo MIME del archivo"
    },
    "download_url": {
      "type": "string",
      "format": "uri",
      "description": "URL de descarga del archivo"
    },
    "expires_at": {
      "type": "string",
      "format": "date-time",
      "description": "Fecha de expiración de la URL"
    }
  },
  "additionalProperties": false
}
```

### 5.10. Response Schema: `ValidacionParentescoResponse`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ValidacionParentescoResponse",
  "type": "object",
  "required": ["prueba_id", "resultado", "concordancia"],
  "properties": {
    "prueba_id": {
      "type": "string",
      "format": "uuid"
    },
    "resultado": {
      "type": "string",
      "enum": ["Concordante", "Discordante", "Pendiente", "Invalido"]
    },
    "concordancia": {
      "type": "number",
      "minimum": 0,
      "maximum": 100,
      "description": "Porcentaje de concordancia genética"
    },
    "marcadores_comparados": {
      "type": "integer"
    },
    "alerta_inconsistencia": {
      "type": ["object", "null"],
      "properties": {
        "tipo": { "type": "string" },
        "descripcion": { "type": "string" },
        "severidad": { "type": "string", "enum": ["Baja", "Media", "Alta", "Critica"] }
      }
    }
  },
  "additionalProperties": false
}
```

---

## 6. Modelo de Datos para Eventos (CloudEvents)

### 6.1. Schema: `GenealogiaRegistrada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GenealogiaRegistrada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.genealogia.registrada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "tenantid": { "type": "string", "format": "uuid" },
    "actorid": { "type": "string", "pattern": "^did:hayate:" },
    "data": {
      "type": "object",
      "required": ["genealogia_id", "equino_id", "timestamp"],
      "properties": {
        "genealogia_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "padre_id": { "type": ["string", "null"], "format": "uuid" },
        "madre_id": { "type": ["string", "null"], "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.2. Schema: `PruebaDNA_Solicitada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PruebaDNA_Solicitada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.prueba-dna.solicitada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["prueba_id", "genealogia_id", "timestamp"],
      "properties": {
        "prueba_id": { "type": "string", "format": "uuid" },
        "genealogia_id": { "type": "string", "format": "uuid" },
        "tipo_prueba": { "type": "string" },
        "laboratorio_id": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.3. Schema: `PruebaDNA_Procesada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PruebaDNA_Procesada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.prueba-dna.procesada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["prueba_id", "genealogia_id", "timestamp"],
      "properties": {
        "prueba_id": { "type": "string", "format": "uuid" },
        "genealogia_id": { "type": "string", "format": "uuid" },
        "resultado": {
          "type": "object",
          "properties": {
            "concordancia": { "type": "number" },
            "marcadores": { "type": "array" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.4. Schema: `PruebaDNA_Validada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PruebaDNA_Validada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.prueba-dna.validada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["prueba_id", "genealogia_id", "timestamp"],
      "properties": {
        "prueba_id": { "type": "string", "format": "uuid" },
        "genealogia_id": { "type": "string", "format": "uuid" },
        "validacion": {
          "type": "object",
          "properties": {
            "concordancia": { "type": "number" },
            "resultado": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.5. Schema: `CertificadoGenerado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CertificadoGenerado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.certificado.generado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["certificado_id", "prueba_id", "timestamp"],
      "properties": {
        "certificado_id": { "type": "string", "format": "uuid" },
        "prueba_id": { "type": "string", "format": "uuid" },
        "tipo_certificado": { "type": "string" },
        "ltv_archive_ref": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.6. Schema: `EndogamiaDetectada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EndogamiaDetectada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.endogamia.detectada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["genealogia_id", "coeficiente", "timestamp"],
      "properties": {
        "genealogia_id": { "type": "string", "format": "uuid" },
        "coeficiente": {
          "type": "object",
          "properties": {
            "valor": { "type": "number" },
            "nivel": { "type": "string" }
          }
        },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.7. Schema: `InconsistenciaDetectada`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "InconsistenciaDetectada",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.inconsistencia.detectada" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["prueba_id", "genealogia_id", "timestamp"],
      "properties": {
        "prueba_id": { "type": "string", "format": "uuid" },
        "genealogia_id": { "type": "string", "format": "uuid" },
        "tipo_inconsistencia": { "type": "string" },
        "descripcion": { "type": "string" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 6.8. Schema: `ConsentimientoRegistrado`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ConsentimientoRegistrado",
  "type": "object",
  "required": ["specversion", "type", "source", "id", "time", "datacontenttype", "data"],
  "properties": {
    "specversion": { "type": "string", "const": "1.0" },
    "type": { "type": "string", "const": "com.hayate.uma.consentimiento.registrado" },
    "source": { "type": "string", "format": "uri-reference" },
    "id": { "type": "string", "format": "uuid" },
    "time": { "type": "string", "format": "date-time" },
    "datacontenttype": { "type": "string", "const": "application/json" },
    "data": {
      "type": "object",
      "required": ["consentimiento_id", "equino_id", "timestamp"],
      "properties": {
        "consentimiento_id": { "type": "string", "format": "uuid" },
        "equino_id": { "type": "string", "format": "uuid" },
        "estado": { "type": "string" },
        "version": { "type": "integer" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

---

## 7. Modelo de Datos para Cache (Redis)

### 7.1. Estructuras de Cache

| Key Pattern | Tipo | TTL | Descripción | Ejemplo |
|-------------|------|-----|-------------|---------|
| `genealogia:{id}` | String (JSON) | 300s | Cache de genealogía completa | `genealogia:550e8400-...` |
| `genealogia:equino:{equino_id}` | String (JSON) | 3600s | Cache de genealogía por equino | `genealogia:equino:660e8400-...` |
| `prueba_dna:{id}` | String (JSON) | 300s | Cache de prueba de DNA | `prueba_dna:550e8400-...` |
| `prueba_dna:genealogia:{genealogia_id}` | Set | 3600s | Cache de pruebas por genealogía | `prueba_dna:genealogia:550e8400-...` |
| `certificado:{id}` | String (JSON) | 300s | Cache de certificado | `certificado:550e8400-...` |
| `certificado:prueba:{prueba_id}` | String (JSON) | 3600s | Cache de certificado por prueba | `certificado:prueba:550e8400-...` |
| `consentimiento:{id}` | String (JSON) | 300s | Cache de consentimiento | `consentimiento:550e8400-...` |
| `consentimiento:equino:{equino_id}` | Set | 3600s | Cache de consentimientos por equino | `consentimiento:equino:660e8400-...` |
| `laboratorio:{id}` | String (JSON) | 86400s | Cache de laboratorio certificado | `laboratorio:550e8400-...` |
| `panel_isag:{version}` | String (JSON) | 86400s | Cache de panel ISAG | `panel_isag:ISAG2023` |
| `reglas_waho:{raza}` | String (JSON) | 86400s | Cache de reglas WAHO por raza | `reglas_waho:Purasangre` |
| `circuit_breaker:{servicio}` | String (JSON) | 60s | Estado de circuit breaker | `circuit_breaker:Laboratorio` |
| `lock:genealogia:{id}` | String | 30s | Lock distribuido para genealogía | `lock:genealogia:550e8400-...` |
| `lock:prueba:{id}` | String | 30s | Lock distribuido para prueba | `lock:prueba:550e8400-...` |
| `rate_limit:{tenant}:genealogias` | String (Integer) | 60s | Rate limiting counter | `rate_limit:tenant-123:genealogias` |
| `coeficiente_endogamia:{genealogia_id}` | String (JSON) | 3600s | Cache de coeficiente calculado | `coeficiente_endogamia:550e8400-...` |
| `checkpoint_sincronizacion:{prueba_id}` | String (JSON) | 3600s | Cache de checkpoint de sincronización | `checkpoint_sincronizacion:550e8400-...` |
| `sincronizacion_pendiente:{prueba_id}` | String (JSON) | 3600s | Cache de sincronización pendiente | `sincronizacion_pendiente:550e8400-...` |

### 7.2. Ejemplo de Estructura JSON en Cache

```json
{
  "key": "genealogia:550e8400-e29b-41d4-a716-446655440000",
  "value": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "equino_id": "660e8400-e29b-41d4-a716-446655440001",
    "padre_id": "770e8400-e29b-41d4-a716-446655440002",
    "madre_id": "880e8400-e29b-41d4-a716-446655440003",
    "abuelo_paterno_id": "990e8400-e29b-41d4-a716-446655440004",
    "abuela_paterna_id": "aa0e8400-e29b-41d4-a716-446655440005",
    "abuelo_materno_id": "bb0e8400-e29b-41d4-a716-446655440006",
    "abuela_materna_id": "cc0e8400-e29b-41d4-a716-446655440007",
    "coeficiente_endogamia_id": "dd0e8400-e29b-41d4-a716-446655440008",
    "estado": "Activo",
    "tenant_id": "tenant-123-uuid",
    "version": 3,
    "deactivated_at": null,
    "created_at": "2026-12-30T10:00:00Z",
    "updated_at": "2026-12-30T10:30:00Z"
  },
  "ttl": 300
}
```

### 7.3. Estrategia de Invalidación de Cache

| Evento | Keys a Invalidar | Trigger |
|--------|------------------|---------|
| **Genealogía creada** | `genealogia:{id}`, `genealogia:equino:{equino_id}` | POST /v1/genealogias |
| **Genealogía actualizada** | `genealogia:{id}`, `genealogia:equino:{equino_id}`, `coeficiente_endogamia:{genealogia_id}` | PATCH /v1/genealogias/{id} |
| **Prueba DNA creada** | `prueba_dna:{id}`, `prueba_dna:genealogia:{genealogia_id}` | POST /v1/pruebas-dna |
| **Prueba DNA actualizada** | `prueba_dna:{id}`, `prueba_dna:genealogia:{genealogia_id}` | PATCH /v1/pruebas-dna/{id} |
| **Certificado creado** | `certificado:{id}`, `certificado:prueba:{prueba_id}` | POST /v1/certificados |
| **Consentimiento creado** | `consentimiento:{id}`, `consentimiento:equino:{equino_id}` | POST /v1/consentimientos |
| **Laboratorio actualizado** | `laboratorio:{id}` | PUT /v1/laboratorios |
| **Panel ISAG actualizado** | `panel_isag:{version}` | PUT /v1/paneles-isag |
| **Reglas WAHO actualizadas** | `reglas_waho:{raza}` | PUT /v1/reglas-waho |
| **Circuit breaker activado** | `circuit_breaker:{servicio}` | Automático por fallos |
| **Coeficiente recalculado** | `coeficiente_endogamia:{genealogia_id}` | Automático |
| **Checkpoint guardado** | `checkpoint_sincronizacion:{prueba_id}` | Automático |
| **Sincronización completada** | `sincronizacion_pendiente:{prueba_id}` | Sincronización exitosa |
| **Genealogía desactivada** | `genealogia:{id}`, `genealogia:equino:{equino_id}` | DELETE /v1/genealogias/{id} |
| **Genealogía reactivada** | `genealogia:{id}`, `genealogia:equino:{equino_id}` | PATCH /v1/genealogias/{id}/reactivar |

### 7.4. Circuit Breaker State en Redis

```json
{
  "key": "circuit_breaker:Laboratorio",
  "value": {
    "state": "OPEN",
    "failure_count": 7,
    "last_failure": "2026-12-30T14:30:00Z",
    "opened_at": "2026-12-30T14:30:05Z",
    "threshold": 5,
    "timeout_ms": 30000,
    "reset_timeout_ms": 60000,
    "fallback_activated": true,
    "fallback_type": "LaboratorioAlternativo"
  },
  "ttl": 60
}
```

---

## 8. Modelo de Datos para Storage (S3 WORM)

### 8.1. Estructura de Buckets y Objetos

**Bucket Principal:** `hayate-worm-uma-genealogia`

**Estructura de Keys:**

```
s3://hayate-worm-uma-genealogia/
├── {tenant_id}/
│   └── genealogias/
│       └── {genealogia_id}/
│           ├── datos_geneticos/
│           │   └── {fecha_creacion}_{actor_did}.json (cifrado)
│           ├── pruebas/
│           │   └── {prueba_id}/
│           │       ├── muestra.json (cifrado)
│           │       ├── marcadores.json (cifrado)
│           │       ├── resultado.json (cifrado)
│           │       └── audit_entry.json
│           ├── certificados/
│           │   └── {certificado_id}/
│           │       ├── certificado.json
│           │       ├── firma_digital.json
│           │       └── ltv_archive.json
│           ├── consentimientos/
│           │   └── {consentimiento_id}/
│           │       ├── version_{n}.json (cifrado)
│           │       └── audit_entry.json
│           ├── sincronizacion/
│           │   ├── laboratorios/
│           │   │   └── {fecha_sincronizacion}.json
│           │   ├── waho/
│           │   │   └── {fecha_validacion}.json
│           │   ├── isag/
│           │   │   └── {fecha_validacion}.json
│           │   └── senasa/
│           │       └── {fecha_notificacion}.json
│           ├── exportaciones/
│           │   └── {fecha_exportacion}_{formato}.json
│           └── audit/
│               └── {fecha_audit}_{actor_did}.json
├── {tenant_id}/
│   └── audit/
│       └── export/
│           ├── {fecha_export}_json.json
│           └── {fecha_export}_pdf.pdf
├── _ltv_archives/
│   └── {year}/
│       └── {month}/
│           └── {ltv_archive_id}.json
└── _system/
    └── {config, logs, etc.}
```

### 8.2. Metadata de Objetos S3

| Metadata Key | Descripción | Ejemplo |
|--------------|-------------|---------|
| `x-amz-meta-genealogia-id` | ID de la genealogía | `550e8400-e29b-41d4-a716-446655440000` |
| `x-amz-meta-equino-id` | ID del equino | `660e8400-e29b-41d4-a716-446655440001` |
| `x-amz-meta-prueba-id` | ID de la prueba | `770e8400-e29b-41d4-a716-446655440002` |
| `x-amz-meta-certificado-id` | ID del certificado | `880e8400-e29b-41d4-a716-446655440003` |
| `x-amz-meta-consentimiento-id` | ID del consentimiento | `990e8400-e29b-41d4-a716-446655440004` |
| `x-amz-meta-tenant-id` | ID del tenant | `tenant-123-uuid` |
| `x-amz-meta-actor-did` | DID del actor | `did:hayate:vet-789` |
| `x-amz-meta-tipo-documento` | Tipo de documento | `datos_geneticos`, `muestra`, `certificado`, `consentimiento` |
| `x-amz-meta-checksum` | Checksum SHA-256 | `abc123def456...` |
| `x-amz-meta-encrypted` | Si está cifrado | `true` |
| `x-amz-meta-ltv-archive-ref` | Referencia al LTV Archive | `ltv-archive-ref-123` |
| `x-amz-retention-mode` | Modo de retención | `COMPLIANCE` |
| `x-amz-retention-date` | Fecha de retención | `2046-12-30T14:30:00Z` |

### 8.3. Bucket Policies

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonHTTPS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::hayate-worm-uma-genealogia",
        "arn:aws:s3:::hayate-worm-uma-genealogia/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Sid": "RequireObjectLock",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-genealogia/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-object-lock-mode": "COMPLIANCE"
        }
      }
    },
    {
      "Sid": "RequireRetentionDate",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-genealogia/*",
      "Condition": {
        "DateLessThan": {
          "s3:x-amz-object-lock-retain-until-date": "2046-12-31T23:59:59Z"
        }
      }
    },
    {
      "Sid": "RequireEncryptionForGeneticData",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-genealogia/*/datos_geneticos/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-meta-encrypted": "true"
        }
      }
    },
    {
      "Sid": "DenyAccessToGeneticDataWithoutDPORole",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hayate-worm-uma-genealogia/*/datos_geneticos/*",
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalTag/role": ["uma_dpo_role", "uma_audit_role"]
        }
      }
    }
  ]
}
```

---

## 9. Estrategias de Particionamiento y Escalabilidad

### 9.1. Particionamiento de Tablas

**Estrategia:** Particionamiento por `tenant_id` para aislamiento de datos y performance.

```sql
-- Ejemplo de particionamiento para uma.genealogias
CREATE TABLE uma.genealogias (
    -- ... columnas ...
) PARTITION BY LIST (tenant_id);

-- Particiones automáticas basadas en tenant_id
-- (Se crea una partición por cada tenant)

-- Particionamiento por fecha para audit trail
CREATE TABLE uma.audit_entries (
    -- ... columnas ...
) PARTITION BY RANGE (fecha);

-- Particiones mensuales para audit trail
CREATE TABLE uma.audit_entries_y2026m01 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE uma.audit_entries_y2026m02 PARTITION OF uma.audit_entries
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... etc.

-- Particionamiento por estado para pruebas DNA
CREATE TABLE uma.pruebas_dna (
    -- ... columnas ...
) PARTITION BY LIST (estado);

CREATE TABLE uma.pruebas_dna_solicitada PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('Solicitada');
CREATE TABLE uma.pruebas_dna_muestratomada PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('MuestraTomada');
CREATE TABLE uma.pruebas_dna_enprocesamiento PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('EnProcesamiento');
CREATE TABLE uma.pruebas_dna_resultadosrecibidos PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('ResultadosRecibidos');
CREATE TABLE uma.pruebas_dna_validada PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('Validada');
CREATE TABLE uma.pruebas_dna_certificada PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('Certificada');
CREATE TABLE uma.pruebas_dna_rechazada PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('Rechazada');
CREATE TABLE uma.pruebas_dna_cancelada PARTITION OF uma.pruebas_dna
    FOR VALUES IN ('Cancelada');

-- Particionamiento por tipo para certificados
CREATE TABLE uma.certificados_dna (
    -- ... columnas ...
) PARTITION BY LIST (tipo_certificado);

CREATE TABLE uma.certificados_dna_dna PARTITION OF uma.certificados_dna
    FOR VALUES IN ('DNA');
CREATE TABLE uma.certificados_dna_purezaraza PARTITION OF uma.certificados_dna
    FOR VALUES IN ('PurezaRaza');
CREATE TABLE uma.certificados_dna_endogamia PARTITION OF uma.certificados_dna
    FOR VALUES IN ('Endogamia');
CREATE TABLE uma.certificados_dna_genealogia PARTITION OF uma.certificados_dna
    FOR VALUES IN ('Genealogia');

-- Particionamiento por estado para consentimientos
CREATE TABLE uma.consentimientos_dna (
    -- ... columnas ...
) PARTITION BY LIST (estado_consentimiento);

CREATE TABLE uma.consentimientos_dna_pendiente PARTITION OF uma.consentimientos_dna
    FOR VALUES IN ('Pendiente');
CREATE TABLE uma.consentimientos_dna_otorgado PARTITION OF uma.consentimientos_dna
    FOR VALUES IN ('Otorgado');
CREATE TABLE uma.consentimientos_dna_renovado PARTITION OF uma.consentimientos_dna
    FOR VALUES IN ('Renovado');
CREATE TABLE uma.consentimientos_dna_revocado PARTITION OF uma.consentimientos_dna
    FOR VALUES IN ('Revocado');
CREATE TABLE uma.consentimientos_dna_expirado PARTITION OF uma.consentimientos_dna
    FOR VALUES IN ('Expirado');
```

### 9.2. Estrategias de Escalabilidad

| Estrategia | Descripción | Aplicación en UC11 |
|------------|-------------|-------------------|
| **Read Replicas** | Réplicas de lectura para queries | Consultas de audit trail y reportes |
| **Connection Pooling** | PgBouncer para manejar conexiones | API Gateway → PostgreSQL |
| **Sharding** | Particionamiento horizontal por tenant | Multi-tenant architecture |
| **Caching** | Redis para datos frecuentes | Genealogías, pruebas, certificados, consentimientos, laboratorios, paneles ISAG, reglas WAHO |
| **Archiving** | Mover datos antiguos a cold storage | Audit trail > 2 años |
| **Event Sourcing** | Event Store para audit trail | KIZUSHI WORM |
| **Batch Processing** | Procesamiento batch para reconciliación | ReconciliationService |
| **GPU Scaling** | Escalado de GPU para cálculo de endogamia | CalculadorWright |

### 9.3. Estrategia de Archiving

| Tipo de Dato | Retención Activa | Archivado | Eliminación |
|--------------|------------------|-----------|-------------|
| **Genealogías activas** | Permanente | N/A | Nunca (soft delete) |
| **Genealogías desactivadas** | 2 años | 20 años | Auto |
| **Pruebas de DNA** | Permanente | N/A | Nunca (append-only) |
| **Certificados emitidos** | Permanente | N/A | Nunca (append-only) |
| **Certificados revocados** | 1 año | 20 años | Auto |
| **Consentimientos vigentes** | Permanente | N/A | Nunca |
| **Consentimientos revocados** | 1 año | 20 años | Auto (crypto-shredding) |
| **Datos genéticos** | Permanente | N/A | Nunca (cifrado) |
| **Muestras DNA** | Permanente | N/A | Nunca |
| **Marcadores genéticos** | Permanente | N/A | Nunca |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) |
| **LTV Archives** | Permanente | N/A | Nunca |
| **FHIR Bundles** | 30 días | 20 años | Auto |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) |

---

## 10. Data Lineage y Trazabilidad

### 10.1. Flujo de Datos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Fuentes["Fuentes de Datos"]
        Vet["Veterinario<br/>(WebForm)"]
        Coord["Coordinador<br/>(WebForm)"]
        Prop["Propietario<br/>(WebForm)"]
        Lab["Laboratorio DNA<br/>(API)"]
    end

    subgraph Procesamiento["Procesamiento"]
        API["API Gateway<br/>(Validacion)"]
        UMA["UMA Engine<br/>(Gestion + Validacion)"]
        ValGenealogia["Validador Genealogia<br/>(Aciclicidad + Padres)"]
        CalculadorW["Calculador Wright<br/>(Endogamia)"]
        LabInt["Laboratorio Integration<br/>(Async Processing)"]
        WAHOVal["WAHO Validator<br/>(Pureza Raza)"]
        ISAGVal["ISAG Validator<br/>(Marcadores)"]
        Jobs["Job Services<br/>(Async Processing)"]
        Reconciliation["Reconciliation Service<br/>(Periodico)"]
        FallbackMgr["Fallback Manager<br/>(6 fallbacks)"]
    end

    subgraph Almacenamiento["Almacenamiento"]
        PG["PostgreSQL<br/>(Datos Maestros)"]
        Redis["Redis<br/>(Cache + Circuit Breakers + Locks + Checkpoints)"]
        S3["S3 WORM<br/>(Datos Genéticos Cifrados + Muestras + Certificados + LTV)"]
        Kafka["Kafka<br/>(Eventos)"]
        KIZUSHI["KIZUSHI<br/>(Audit Trail)"]
    end

    subgraph Consumidores["Consumidores"]
        OMOTE["OMOTE<br/>(Portal Publico)"]
        NOTIFY["NOTIFY<br/>(Notificaciones)"]
        UMA06["UMA-06<br/>(Registro Nacimiento)"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA17["UMA-17<br/>(Pasaporte Vida)"]
        SENASA["SENASA<br/>(Notificacion oficial)"]
        HL7["HL7 FHIR<br/>(Sistema Clinico)"]
        WAHO["WAHO<br/>(Stud Book)"]
        ISAG["ISAG<br/>(Genetic Standards)"]
    end

    Vet --> API
    Coord --> API
    Prop --> API
    Lab --> API
    API --> UMA
    UMA --> ValGenealogia
    UMA --> CalculadorW
    UMA --> LabInt
    UMA --> WAHOVal
    UMA --> ISAGVal
    UMA --> Jobs
    UMA --> Reconciliation
    UMA --> FallbackMgr
    ValGenealogia --> API
    CalculadorW --> API
    LabInt --> API
    WAHOVal --> API
    ISAGVal --> API
    Jobs --> Redis
    Reconciliation --> Redis
    UMA --> PG
    UMA --> Redis
    UMA --> Kafka
    Kafka --> KIZUSHI
    Kafka --> OMOTE
    Kafka --> NOTIFY
    UMA --> S3
    UMA --> UMA06
    UMA --> UMA15
    UMA --> UMA17
    UMA --> SENASA
    UMA --> HL7
    UMA --> WAHO
    UMA --> ISAG
    UMA06 --> UMA
    UMA15 --> UMA
    UMA17 --> UMA
    SENASA --> UMA
    HL7 --> UMA
    WAHO --> UMA
    ISAG --> UMA

    classDef source fill:#3498db,stroke:#2980b9,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef storage fill:#f39c12,stroke:#d35400,color:#fff
    classDef consumer fill:#e74c3c,stroke:#c0392b,color:#fff

    class Vet,Coord,Prop,Lab source
    class API,UMA,ValGenealogia,CalculadorW,LabInt,WAHOVal,ISAGVal,Jobs,Reconciliation,FallbackMgr process
    class PG,Redis,S3,Kafka,KIZUSHI storage
    class OMOTE,NOTIFY,UMA06,UMA15,UMA17,SENASA,HL7,WAHO,ISAG consumer
```

### 10.2. Matriz de Data Lineage

| Dato | Origen | Transformación | Destino | Retención | Sensibilidad |
|------|--------|----------------|---------|-----------|--------------|
| **Genealogía** | Veterinario/Coordinador | Validación de aciclicidad | PostgreSQL | Permanente | 🟠 Alta |
| **Datos genéticos** | Laboratorio | Cifrado AES-256-GCM | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Muestras DNA** | Veterinario | Validación de calidad | PostgreSQL + S3 | Permanente | 🔴 Crítico |
| **Marcadores genéticos** | Laboratorio | Validación ISAG | PostgreSQL | Permanente | 🔴 Crítico |
| **Resultados de concordancia** | Laboratorio | Cálculo de porcentaje | PostgreSQL | Permanente | 🟠 Alta |
| **Coeficiente de endogamia** | Sistema | Algoritmo de Wright | PostgreSQL | Permanente | 🟠 Alta |
| **Certificados de pureza** | Genetista | Validación WAHO | PostgreSQL + S3 | Permanente | 🟠 Alta |
| **Consentimientos** | Propietario | Versionado + cifrado | PostgreSQL | Permanente | 🔴 Crítico |
| **Firmas digitales** | Veterinario/Genetista | Validación de certificado | PostgreSQL | Permanente | 🔴 Crítico |
| **Audit trail** | Todos los componentes | Append-only + PQC | PostgreSQL + KIZUSHI | Permanente | 🔴 Crítico |
| **LTV Archives** | KIZUSHI | PQC + LTV | S3 WORM | Permanente | 🔴 Crítico |
| **Circuit breaker state** | Sistema | Monitoreo + state management | Redis | 60s (TTL) | 🟢 Público |
| **Eventos de dominio** | Todos los componentes | CloudEvents | Kafka, KIZUSHI | 30 días (Kafka), Permanente (KIZUSHI) | 🟠 Restringido |
| **FHIR Bundles** | Sistema | Conversión a HL7 FHIR | PostgreSQL | 30 días | 🟠 Restringido |
| **Notificaciones Laboratorios** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🟠 Restringido |
| **Notificaciones WAHO** | Sistema | Envío + confirmación | PostgreSQL | 2 años | 🟠 Restringido |
| **Notificaciones ISAG** | Sistema | Envío + confirmación | PostgreSQL | 2 años | 🟠 Restringido |
| **Notificaciones SENASA** | Sistema | Envío + confirmación | PostgreSQL (append-only) | 2 años | 🔴 Crítico |

### 10.3. Consideraciones de Privacidad en Data Lineage

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **Genealogía → PostgreSQL** | Datos de parentesco | 🟠 Alta | RLS, access control |
| **Datos genéticos → PostgreSQL + S3** | Datos genéticos | 🔴 Crítico | Cifrado AES-256-GCM, RLS, GDPR Art. 9 |
| **Muestras DNA → PostgreSQL + S3** | Datos de muestras | 🔴 Crítico | Cifrado AES-256-GCM, access control |
| **Marcadores genéticos → PostgreSQL** | Datos genéticos | 🔴 Crítico | Cifrado AES-256-GCM, access control |
| **Consentimientos → PostgreSQL** | Consentimientos | 🔴 Crítico | Cifrado AES-256-GCM, versionado, GDPR Art. 9 |
| **Firmas digitales → PostgreSQL** | Firmas del Veterinario/Genetista | 🔴 Crítico | Access control estricto |
| **Pruebas DNA → PostgreSQL** | Pruebas completas | 🔴 Crítico | Append-only, PQC, access control |
| **Certificados → PostgreSQL** | Certificados | 🟠 Alta | Append-only, PQC, access control |
| **Audit trail → PostgreSQL** | Todos los cambios | 🔴 Crítico | Append-only, PQC + LTV |
| **Eventos → Kafka** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **LTV Archives → S3 WORM** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |

---

## 11. Seguridad y Privacidad de Datos

### 11.1. Row Level Security (RLS)

**Políticas implementadas:**

```sql
-- RLS para genealogías
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para pruebas DNA
ALTER TABLE uma.pruebas_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY pruebas_dna_tenant_isolation ON uma.pruebas_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para certificados DNA
ALTER TABLE uma.certificados_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_dna_tenant_isolation ON uma.certificados_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para consentimientos DNA (acceso restringido por GDPR Art. 9)
ALTER TABLE uma.consentimientos_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_dna_tenant_isolation ON uma.consentimientos_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY consentimientos_dna_dpo_access ON uma.consentimientos_dna
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para laboratorios DNA
ALTER TABLE uma.laboratorios_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_dna_tenant_isolation ON uma.laboratorios_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para marcadores genéticos (acceso restringido por GDPR Art. 9)
ALTER TABLE uma.marcadores_geneticos ENABLE ROW LEVEL SECURITY;
CREATE POLICY marcadores_geneticos_tenant_isolation ON uma.marcadores_geneticos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY marcadores_geneticos_dpo_access ON uma.marcadores_geneticos
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para coeficientes de endogamia
ALTER TABLE uma.coeficientes_endogamia ENABLE ROW LEVEL SECURITY;
CREATE POLICY coeficientes_endogamia_tenant_isolation ON uma.coeficientes_endogamia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para resultados de concordancia
ALTER TABLE uma.resultados_concordancia ENABLE ROW LEVEL SECURITY;
CREATE POLICY resultados_concordancia_tenant_isolation ON uma.resultados_concordancia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para paneles ISAG
ALTER TABLE uma.paneles_isag ENABLE ROW LEVEL SECURITY;
CREATE POLICY paneles_isag_tenant_isolation ON uma.paneles_isag
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para certificados de pureza
ALTER TABLE uma.certificados_pureza ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_pureza_tenant_isolation ON uma.certificados_pureza
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para laboratorios certificados
ALTER TABLE uma.laboratorios_certificados ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_certificados_tenant_isolation ON uma.laboratorios_certificados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para muestras DNA (acceso restringido por GDPR Art. 9)
ALTER TABLE uma.muestras_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY muestras_dna_tenant_isolation ON uma.muestras_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY muestras_dna_dpo_access ON uma.muestras_dna
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para firmas digitales
ALTER TABLE uma.firmas_digitales ENABLE ROW LEVEL SECURITY;
CREATE POLICY firmas_digitales_tenant_isolation ON uma.firmas_digitales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para justificaciones (acceso restringido por GDPR Art. 9)
ALTER TABLE uma.justificaciones ENABLE ROW LEVEL SECURITY;
CREATE POLICY justificaciones_tenant_isolation ON uma.justificaciones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY justificaciones_dpo_access ON uma.justificaciones
    FOR SELECT
    TO uma_dpo_role
    USING (TRUE);

-- RLS para audit entries
ALTER TABLE uma.audit_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY audit_entries_tenant_isolation ON uma.audit_entries
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

CREATE POLICY audit_entries_audit_access ON uma.audit_entries
    FOR SELECT
    TO uma_audit_role
    USING (TRUE);

-- RLS para configuraciones de umbrales
ALTER TABLE uma.configuraciones_umbrales ENABLE ROW LEVEL SECURITY;
CREATE POLICY configuraciones_umbrales_tenant_isolation ON uma.configuraciones_umbrales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para consentimiento versiones
ALTER TABLE uma.consentimiento_versiones ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimiento_versiones_tenant_isolation ON uma.consentimiento_versiones
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- RLS para FHIR bundles
ALTER TABLE uma.fhir_bundles ENABLE ROW LEVEL SECURITY;
CREATE POLICY fhir_bundles_tenant_isolation ON uma.fhir_bundles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Aplicar RLS forzado
ALTER TABLE uma.genealogias FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.pruebas_dna FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.certificados_dna FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.consentimientos_dna FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.laboratorios_dna FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.marcadores_geneticos FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.coeficientes_endogamia FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.resultados_concordancia FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.paneles_isag FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.certificados_pureza FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.laboratorios_certificados FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.muestras_dna FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.firmas_digitales FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.justificaciones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.audit_entries FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.configuraciones_umbrales FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.consentimiento_versiones FORCE ROW LEVEL SECURITY;
ALTER TABLE uma.fhir_bundles FORCE ROW LEVEL SECURITY;
```

### 11.2. Encriptación de Datos

| Tipo de Dato | Método de Encriptación | Clave | Ubicación |
|--------------|----------------------|-------|-----------|
| **Datos genéticos en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Datos genéticos en S3** | SSE-S3 + ZKP | AWS managed key + ZKP | S3 WORM |
| **Consentimientos en PostgreSQL** | AES-256-GCM (column-level) | KMS managed key | Server-side |
| **Consentimientos en S3** | SSE-S3 | AWS managed key | S3 WORM |
| **Muestras DNA en S3** | SSE-S3 | AWS managed key | S3 WORM |
| **LTV Archives en S3** | PQC signatures + LTV | HSM managed key | S3 WORM |
| **Datos en tránsito** | TLS 1.3 | Certificate managed | Network |
| **Cache en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Backups** | AES-256 | KMS managed key | S3 Glacier |
| **Checkpoints en Redis** | No encriptado (red privada) | — | Redis cluster |
| **Jobs en Redis** | No encriptado (red privada) | — | Redis cluster |

### 11.3. Data Masking para Perfiles Públicos

**Vista con masking:**

```sql
-- Vista publica de genealogías (sin datos sensibles)
CREATE VIEW uma.genealogias_public_profile AS
SELECT 
    g.id,
    g.equino_id,
    g.padre_id,
    g.madre_id,
    g.abuelo_paterno_id,
    g.abuela_paterna_id,
    g.abuelo_materno_id,
    g.abuela_materna_id,
    g.estado,
    g.created_at,
    c.coeficiente,
    c.nivel_endogamia,
    (SELECT COUNT(*) FROM uma.pruebas_dna p WHERE p.genealogia_id = g.id) AS total_pruebas,
    (SELECT COUNT(*) FROM uma.certificados_dna cd WHERE cd.prueba_id IN (SELECT id FROM uma.pruebas_dna WHERE genealogia_id = g.id)) AS total_certificados,
    (SELECT COUNT(*) FROM uma.consentimientos_dna cd WHERE cd.equino_id = g.equino_id AND cd.estado_consentimiento = 'Otorgado') AS consentimientos_vigentes
FROM uma.genealogias g
LEFT JOIN uma.coeficientes_endogamia c ON g.coeficiente_endogamia_id = c.id
WHERE g.deactivated_at IS NULL
  AND g.estado = 'Activo';

-- Vista de auditoria para genealogías (con todos los detalles)
CREATE VIEW uma.genealogias_audit_view AS
SELECT 
    g.*,
    (SELECT COUNT(*) FROM uma.pruebas_dna p WHERE p.genealogia_id = g.id) AS total_pruebas,
    (SELECT COUNT(*) FROM uma.certificados_dna cd WHERE cd.prueba_id IN (SELECT id FROM uma.pruebas_dna WHERE genealogia_id = g.id)) AS total_certificados,
    (SELECT COUNT(*) FROM uma.consentimientos_dna cd WHERE cd.equino_id = g.equino_id) AS total_consentimientos,
    (SELECT COUNT(*) FROM uma.audit_entries ae WHERE ae.recurso = g.id::TEXT) AS total_audit_entries
FROM uma.genealogias g;

-- Vista de pruebas DNA vigentes
CREATE VIEW uma.pruebas_dna_vigentes AS
SELECT 
    p.*,
    l.nombre AS laboratorio_nombre,
    l.codigo_certificacion AS laboratorio_certificacion,
    CASE 
        WHEN p.estado = 'Solicitada' THEN 'Solicitada'
        WHEN p.estado = 'MuestraTomada' THEN 'Muestra Tomada'
        WHEN p.estado = 'EnProcesamiento' THEN 'En Procesamiento'
        WHEN p.estado = 'ResultadosRecibidos' THEN 'Resultados Recibidos'
        WHEN p.estado = 'Validada' THEN 'Validada'
        WHEN p.estado = 'Certificada' THEN 'Certificada'
        WHEN p.estado = 'Rechazada' THEN 'Rechazada'
        WHEN p.estado = 'Cancelada' THEN 'Cancelada'
        ELSE 'Desconocido'
    END AS estado_descripcion
FROM uma.pruebas_dna p
LEFT JOIN uma.laboratorios_dna l ON p.laboratorio_id = l.id
WHERE p.estado NOT IN ('Cancelada', 'Rechazada');

-- Vista de audit trail completo
CREATE VIEW uma.audit_trail_completo AS
SELECT 
    a.*,
    CASE 
        WHEN a.accion LIKE '%Genealogia%' THEN 'genealogias'
        WHEN a.accion LIKE '%PruebaDNA%' THEN 'pruebas_dna'
        WHEN a.accion LIKE '%Certificado%' THEN 'certificados'
        WHEN a.accion LIKE '%Consentimiento%' THEN 'consentimientos'
        WHEN a.accion LIKE '%Endogamia%' THEN 'endogamia'
        WHEN a.accion LIKE '%Inconsistencia%' THEN 'inconsistencias'
        ELSE 'otros'
    END AS tipo_recurso
FROM uma.audit_entries a;

-- Vista de consentimientos con masking (sin datos cifrados)
CREATE VIEW uma.consentimientos_public AS
SELECT 
    c.id,
    c.equino_id,
    c.propietario_did,
    c.estado_consentimiento,
    c.version_consentimiento,
    -- No exponer texto_consentimiento
    TRUE AS tiene_datos_cifrados,
    c.fecha_otorgamiento,
    c.fecha_expiracion
FROM uma.consentimientos_dna c;

-- Grants
GRANT SELECT ON uma.genealogias_public_profile TO PUBLIC;
GRANT SELECT ON uma.genealogias_audit_view TO uma_audit_role;
GRANT SELECT ON uma.pruebas_dna_vigentes TO PUBLIC;
GRANT SELECT ON uma.audit_trail_completo TO uma_audit_role;
GRANT SELECT ON uma.consentimientos_public TO PUBLIC;

REVOKE ALL ON uma.genealogias FROM PUBLIC;
REVOKE ALL ON uma.pruebas_dna FROM PUBLIC;
REVOKE ALL ON uma.certificados_dna FROM PUBLIC;
REVOKE ALL ON uma.consentimientos_dna FROM PUBLIC;
REVOKE ALL ON uma.laboratorios_dna FROM PUBLIC;
REVOKE ALL ON uma.marcadores_geneticos FROM PUBLIC;
REVOKE ALL ON uma.coeficientes_endogamia FROM PUBLIC;
REVOKE ALL ON uma.resultados_concordancia FROM PUBLIC;
REVOKE ALL ON uma.paneles_isag FROM PUBLIC;
REVOKE ALL ON uma.certificados_pureza FROM PUBLIC;
REVOKE ALL ON uma.laboratorios_certificados FROM PUBLIC;
REVOKE ALL ON uma.muestras_dna FROM PUBLIC;
REVOKE ALL ON uma.firmas_digitales FROM PUBLIC;
REVOKE ALL ON uma.justificaciones FROM PUBLIC;
REVOKE ALL ON uma.audit_entries FROM PUBLIC;
REVOKE ALL ON uma.configuraciones_umbrales FROM PUBLIC;
REVOKE ALL ON uma.consentimiento_versiones FROM PUBLIC;
REVOKE ALL ON uma.fhir_bundles FROM PUBLIC;
```

### 11.4. Políticas de Retención de Datos

| Tipo de Dato | Retención Activa | Archivado | Eliminación | Base Legal |
|--------------|------------------|-----------|-------------|------------|
| **Genealogías activas** | Permanente | N/A | Nunca (soft delete) | WAHO, SENASA |
| **Genealogías desactivadas** | 2 años | 20 años | Auto | Ley 14.346 |
| **Pruebas de DNA** | Permanente | N/A | Nunca (append-only) | WAHO, ISAG, SENASA |
| **Certificados emitidos** | Permanente | N/A | Nunca | WAHO, SENASA |
| **Certificados revocados** | 1 año | 20 años | Auto | Ley 14.346 |
| **Consentimientos vigentes** | Permanente | N/A | Nunca | GDPR Art. 9 |
| **Consentimientos revocados** | 1 año | 20 años | Auto (crypto-shredding) | GDPR Art. 17 |
| **Datos genéticos** | Permanente | N/A | Nunca (cifrado) | GDPR Art. 9 |
| **Muestras DNA** | Permanente | N/A | Nunca | ISAG |
| **Marcadores genéticos** | Permanente | N/A | Nunca | ISAG |
| **Audit trail** | 2 años | Permanente | Nunca (append-only) | ISO 27001, SOC 2 |
| **LTV Archives** | Permanente | N/A | Nunca | RFC 3126 |
| **FHIR Bundles** | 30 días | 20 años | Auto | HL7 FHIR |
| **Circuit breaker state** | 60s (TTL) | N/A | Auto (TTL) | Performance |
| **Cache Redis** | 5 minutos | N/A | Auto (TTL) | Performance |
| **Eventos Kafka** | 30 días | N/A | Auto (retention policy) | Performance |

### 11.5. Controles de Privacidad Específicos de UC11

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | ConsentimientoDNA con versioning | `consentimientos_dna`, `consentimiento_versiones` |
| **Cifrado AES-256-GCM** | Triggers automáticos para datos genéticos | `pruebas_dna.resultado`, `marcadores_geneticos.valor_marcador`, `muestras_dna.*`, `consentimientos_dna.texto_consentimiento` |
| **Access Control Estricto** | RLS + roles específicos (uma_app_role, uma_dpo_role, uma_audit_role) | `pruebas_dna`, `certificados_dna`, `consentimientos_dna`, `marcadores_geneticos`, `muestras_dna`, `justificaciones`, `audit_entries` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Genealogia", "PruebaDNA", "Certificado", "Consentimiento" |
| **Data Minimization** | Solo datos necesarios para certificación | Todos los campos opcionales |
| **Purpose Limitation** | Solo para certificación y prevención | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `consentimientos_dna` revocados |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para datos genéticos | GestorDatosGeneticos con key rotation |
| **Right to Portability** | JSON/PDF/HL7 FHIR Genomics export de genealogía | Genealogia con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

---

## 12. Evolución del Esquema (Schema Migration)

### 12.1. Estrategia de Migración

**Herramienta:** Flyway o Liquibase

**Convención de nombres:**

```
V{version}__{description}.sql
```

**Ejemplo:**

```
V1__create_uma_schema.sql (existente)
V134__create_genealogias_table.sql
V135__create_pruebas_dna_table.sql
V136__create_certificados_dna_table.sql
V137__create_consentimientos_dna_table.sql
V138__create_laboratorios_dna_table.sql
V139__create_marcadores_geneticos_table.sql
V140__create_coeficientes_endogamia_table.sql
V141__create_resultados_concordancia_table.sql
V142__create_paneles_isag_table.sql
V143__create_certificados_pureza_table.sql
V144__create_laboratorios_certificados_table.sql
V145__create_muestras_dna_table.sql
V146__create_consentimiento_versiones_table.sql
V147__add_rls_policies_uc11.sql
V148__add_append_only_triggers.sql
V149__add_optimistic_locking_triggers.sql
V150__add_genealogy_validation_triggers.sql
V151__add_encryption_triggers.sql
V152__create_public_views_uc11.sql
V153__insert_initial_data.sql
```

### 12.2. Ejemplo de Migration Script

```sql
-- V134__create_genealogias_table.sql

-- Crear tabla principal de genealogías
CREATE TABLE uma.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL REFERENCES uma.equinos(id),
    padre_id UUID REFERENCES uma.equinos(id),
    madre_id UUID REFERENCES uma.equinos(id),
    abuelo_paterno_id UUID REFERENCES uma.equinos(id),
    abuela_paterna_id UUID REFERENCES uma.equinos(id),
    abuelo_materno_id UUID REFERENCES uma.equinos(id),
    abuela_materna_id UUID REFERENCES uma.equinos(id),
    coeficiente_endogamia_id UUID REFERENCES uma.coeficientes_endogamia(id),
    estado VARCHAR(50) NOT NULL DEFAULT 'Activo',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    deactivated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_genealogias_estado CHECK (
        estado IN ('Activo', 'Desactivado', 'PendienteValidacion')
    ),
    CONSTRAINT chk_genealogias_soft_delete CHECK (
        (deactivated_at IS NULL AND estado != 'Desactivado') OR
        (deactivated_at IS NOT NULL AND estado = 'Desactivado')
    ),
    CONSTRAINT uk_genealogias_equino UNIQUE (equino_id) WHERE estado = 'Activo',
    CONSTRAINT chk_genealogias_padres_unicos CHECK (
        padre_id IS NULL OR madre_id IS NULL OR padre_id != madre_id
    ),
    CONSTRAINT chk_genealogias_no_ciclos CHECK (
        padre_id IS NULL OR madre_id IS NULL OR 
        (padre_id != equino_id AND madre_id != equino_id)
    )
);

-- Índices
CREATE INDEX idx_genealogias_equino ON uma.genealogias(equino_id);
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_id);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_id);
CREATE INDEX idx_genealogias_abuelo_paterno ON uma.genealogias(abuelo_paterno_id);
CREATE INDEX idx_genealogias_abuela_paterna ON uma.genealogias(abuela_paterna_id);
CREATE INDEX idx_genealogias_abuelo_materno ON uma.genealogias(abuelo_materno_id);
CREATE INDEX idx_genealogias_abuela_materna ON uma.genealogias(abuela_materna_id);
CREATE INDEX idx_genealogias_coeficiente ON uma.genealogias(coeficiente_endogamia_id);
CREATE INDEX idx_genealogias_estado ON uma.genealogias(estado);
CREATE INDEX idx_genealogias_tenant ON uma.genealogias(tenant_id);
CREATE INDEX idx_genealogias_fecha ON uma.genealogias(created_at DESC);

-- RLS
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Trigger para updated_at
CREATE TRIGGER genealogias_updated_at
    BEFORE UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_genealogias_updated_at();

-- Comentario
COMMENT ON TABLE uma.genealogias IS 'Gestion de genealogia y certificacion genetica (UC11 - GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346)';
```

### 12.3. Expand/Contract Pattern

Para cambios breaking (ej: agregar columna obligatoria):

1. **Expand:** Agregar nueva columna `nullable`
2. **Migrate:** Copiar datos de columna antigua si aplica
3. **Update Code:** Usar nueva columna en la aplicación
4. **Contract:** Hacer columna `NOT NULL` y eliminar antigua

### 12.4. Versionado de Esquema

| Versión | Fecha | Cambios | Migración Requerida |
|---------|-------|---------|---------------------|
| **1.0** | 2026-09-01 | Schema inicial (UMA-01, UMA-02) | — |
| **...** | ... | ... (versiones anteriores) | ... |
| **134.0** | 2026-12-30 | Crear tabla `genealogias` | Sí (nueva tabla) |
| **135.0** | 2026-12-30 | Crear tabla `pruebas_dna` | Sí (nueva tabla append-only) |
| **136.0** | 2026-12-30 | Crear tabla `certificados_dna` | Sí (nueva tabla append-only) |
| **137.0** | 2026-12-30 | Crear tabla `consentimientos_dna` | Sí (nueva tabla append-only) |
| **138.0** | 2026-12-30 | Crear tabla `laboratorios_dna` | Sí (nueva tabla) |
| **139.0** | 2026-12-30 | Crear tabla `marcadores_geneticos` | Sí (nueva tabla) |
| **140.0** | 2026-12-30 | Crear tabla `coeficientes_endogamia` | Sí (nueva tabla) |
| **141.0** | 2026-12-30 | Crear tabla `resultados_concordancia` | Sí (nueva tabla) |
| **142.0** | 2026-12-30 | Crear tabla `paneles_isag` | Sí (nueva tabla) |
| **143.0** | 2026-12-30 | Crear tabla `certificados_pureza` | Sí (nueva tabla) |
| **144.0** | 2026-12-30 | Crear tabla `laboratorios_certificados` | Sí (nueva tabla) |
| **145.0** | 2026-12-30 | Crear tabla `muestras_dna` | Sí (nueva tabla) |
| **146.0** | 2026-12-30 | Crear tabla `consentimiento_versiones` | Sí (nueva tabla) |
| **147.0** | 2026-12-30 | Agregar RLS policies UC11 | Sí (security) |
| **148.0** | 2026-12-30 | Agregar triggers cifrado datos genéticos | Sí (GDPR Art. 9) |
| **149.0** | 2026-12-30 | Agregar triggers validación genealógica | Sí (validación) |
| **150.0** | 2026-12-30 | Crear vistas públicas UC11 | Sí (views) |
| **151.0** | 2026-12-30 | Insertar datos iniciales | Sí (data) |

---

## 13. ADRs de Modelo de Datos

### 13.1. ADR-DM-UC11-001: Tabla `genealogias` como Tabla Principal con Optimistic Locking

- **Estado**: ✅ Accepted
- **Contexto:** UC11 requiere gestión de genealogía con validación de aciclicidad, y múltiples actores pueden intentar modificar la misma genealogía simultáneamente.
- **Decisión**: Crear tabla `uma.genealogias` como tabla principal con campo `version` para optimistic locking.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per genealogía

### 13.2. ADR-DM-UC11-002: Tablas `pruebas_dna`, `certificados_dna`, `consentimientos_dna` Separadas y Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Las pruebas de DNA, certificados y consentimientos son procesos distintos con diferentes ciclos de vida y requieren inmutabilidad para compliance.
- **Decisión**: Modelar `pruebas_dna`, `certificados_dna`, `consentimientos_dna` como tablas separadas con triggers append-only.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Inmutabilidad garantizada para compliance
  - ✅ Audit trail separado para cada proceso
  - ⚠️ Tres tablas que mantener
  - ⚠️ Requiere coordinación entre ellas
  - ⚠️ Necesita timeout handling

### 13.3. ADR-DM-UC11-003: Tabla `consentimientos_dna` con Versionado y Crypto-Shredding

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para datos genéticos son sensibles (GDPR Art. 9) y requieren versionado completo con capacidad de crypto-shredding.
- **Decisión**: Crear tabla `uma.consentimientos_dna` con versionado explícito y tabla relacionada `uma.consentimiento_versiones` para historial.
- **Consecuencias**:
  - ✅ Trazabilidad completa de cambios de consentimiento
  - ✅ Capacidad de crypto-shredding cuando se revoca
  - ✅ Cumplimiento de GDPR Art. 9 y Art. 17
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI clara para visualización de versiones

### 13.4. ADR-DM-UC11-004: Tabla `coeficientes_endogamia` con Algoritmo de Wright

- **Estado**: ✅ Accepted
- **Contexto:** El coeficiente de endogamia debe calcularse automáticamente para prevenir problemas genéticos.
- **Decisión**: Crear tabla `uma.coeficientes_endogamia` separada con algoritmo de Wright implementado en aplicación.
- **Consecuencias**:
  - ✅ Cálculo preciso de endogamia
  - ✅ Prevención de problemas genéticos
  - ✅ Alertas automáticas
  - ⚠️ Complejidad de algoritmo para genealogías profundas
  - ⚠️ Requiere validación con genetistas
  - ⚠️ Necesita optimización para performance

### 13.5. ADR-DM-UC11-005: Tablas Append-Only para Pruebas, Certificados, Consentimientos y Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** Las pruebas de DNA, certificados, consentimientos y audit trail deben ser inmutables para compliance legal.
- **Decisión**: Crear tablas `uma.pruebas_dna`, `uma.certificados_dna`, `uma.consentimientos_dna` y `uma.audit_entries` como append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias**:
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 9
  - ✅ Trazabilidad legal completa
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de queries
  - ⚠️ Imposibilidad de corregir errores sin proceso formal de enmienda (insertar nueva fila correctiva)

### 13.6. ADR-DM-UC11-006: Tabla `laboratorios_certificados` con Validación de Certificación Vigente

- **Estado**: ✅ Accepted
- **Contexto:** Solo laboratorios certificados y con certificación vigente pueden procesar muestras de DNA.
- **Decisión**: Crear tabla `uma.laboratorios_certificados` con fechas de certificación y expiración, y validación en aplicación.
- **Consecuencias**:
  - ✅ Calidad de resultados garantizada
  - ✅ Cumplimiento de estándares ISAG
  - ✅ Trazabilidad de laboratorios
  - ⚠️ Requiere proceso de certificación
  - ⚠️ Necesita monitoring de calidad de laboratorios
  - ⚠️ Requiere renovación periódica de certificación

### 13.7. ADR-DM-UC11-007: Tabla `paneles_isag` con Versionado de Estándares

- **Estado**: ✅ Accepted
- **Contexto:** Los paneles de marcadores genéticos ISAG cambian con el tiempo y requieren versionado.
- **Decisión**: Crear tabla `uma.paneles_isag` con versionado explícito y validación en aplicación.
- **Consecuencias**:
  - ✅ Trazabilidad completa de cambios de estándares
  - ✅ Posibilidad de usar paneles históricos
  - ✅ Audit trail específico
  - ⚠️ Requiere gestión de versiones
  - ⚠️ Posible conflicto entre versiones
  - ⚠️ Necesita documentación clara de versiones

### 13.8. ADR-DM-UC11-008: Cifrado Automático de Datos Genéticos con Triggers

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos son sensibles (GDPR Art. 9) y requieren cifrado automático en reposo.
- **Decisión**: Implementar triggers de cifrado automático para columnas de datos genéticos en `pruebas_dna`, `marcadores_geneticos`, `muestras_dna`, `consentimientos_dna`.
- **Consecuencias**:
  - ✅ Protección automática de datos genéticos
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.9. ADR-DM-UC11-009: Metadata JSONB para Datos Específicos de Validación

- **Estado**: ✅ Accepted
- **Contexto:** Los datos de validación requieren datos específicos que varían por tipo (ISAG, WAHO, etc.).
- **Decisión**: Usar columnas `marcadores_requeridos`, `reglas_waho_aplicadas`, `umbrales` JSONB para almacenar datos específicos.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes tipos de datos
  - ✅ Sin necesidad de múltiples tablas
  - ✅ Fácil extensión a nuevos tipos
  - ⚠️ Requiere validación de schema a nivel de aplicación
  - ⚠️ Queries sobre JSONB pueden ser lentas
  - ⚠️ Necesita documentación clara de schema por tipo

### 13.10. ADR-DM-UC11-010: Circuit Breaker State en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los APIs de Laboratorios, WAHO, ISAG, SENASA, HL7 y KIZUSHI pueden fallar y necesitan circuit breakers.
- **Decisión**: Almacenar estado de circuit breakers en Redis con TTL de 60 segundos.
- **Consecuencias**:
  - ✅ Estado compartido entre instancias
  - ✅ Rápida lectura/escritura
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 13.11. ADR-DM-UC11-011: Vistas Públicas con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de genealogías no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Publication Firewall efectivo
  - ⚠️ Complejidad de mantenimiento de vistas
  - ⚠️ Requiere documentación clara de masking
  - ⚠️ Necesita testing de vistas

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC11-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC11-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC11-003** | Race condition en registro de genealogía concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC11-004** | APIs de Laboratorios/WAHO/ISAG/SENASA caen durante sincronización | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC11-005** | KIZUSHI no disponible para sellado | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-DM-UC11-006** | Panel ISAG desactualizado | 3 | 3 | 9 | Proceso de actualización periódica + alertas | Data Architect |
| **RISK-DM-UC11-007** | Intento de fraude con manipulación de genealogía | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-DM-UC11-008** | Datos genéticos expuestos | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-DM-UC11-009** | Volumen de pruebas de DNA mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-DM-UC11-010** | Costos de storage exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-DM-UC11-011** | Error en cálculo de coeficiente de endogamia | 2 | 4 | 8 | Validación con genetistas + algoritmo de Wright | Data Scientist |
| **RISK-DM-UC11-012** | Falsos positivos en detección de endogamia | 3 | 3 | 9 | Umbrales configurables + validación genetista | Data Scientist |
| **RISK-DM-UC11-013** | Performance degradada con genealogías profundas | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-DM-UC11-014** | Incompatibilidad con HL7 FHIR Genomics | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-DM-UC11-015** | Firma digital del Veterinario/Genetista no válida | 1 | 5 | 5 | Validación de certificado + revocación + renovación automática | Security Lead |
| **RISK-DM-UC11-016** | Genealogía con ciclos | 2 | 4 | 8 | Validación de aciclicidad + constraint UNIQUE | DBA Lead |
| **RISK-DM-UC11-017** | Padres duplicados en genealogía | 1 | 5 | 5 | Constraint UNIQUE en BD + validación en aplicación | DBA Lead |
| **RISK-DM-UC11-018** | Consentimiento no válido para prueba de DNA | 3 | 4 | 12 | Consentimiento explícito versionado + validación | Legal Counsel |
| **RISK-DM-UC11-019** | Laboratorio no certificado procesa muestra | 2 | 4 | 8 | Validación de certificación de laboratorio | QA Lead |
| **RISK-DM-UC11-020** | Sincronización no completada en < 5s | 3 | 3 | 9 | Monitoring de latencia + alertas | Integration Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `04_Initial_Domain_Model.md` (UMA-11) | Entidades y VOs que se mapean a tablas |
| `08_Final_Class_Design.md` (UMA-11) | Clases que implementan el modelo |
| `09_Modern_Artifacts.md` (UMA-11) | Data Flow Diagrams |
| `11_UC_Specific_Security_Threats.md` (UMA-11) | Amenazas a datos |
| `13_Test_Strategy_and_Acceptance.md` (UMA-11) | Tests de modelo de datos |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `09_Cryptographic_Standards.md` | Encriptación de datos |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | Políticas de retención |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Observability_Strategy.md` | Monitoreo y alertas |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| `Compliance_Framework.md` | Marco regulatorio |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **SQL:2016** | ISO/IEC | https://www.iso.org/standard/63555.html | Lenguaje de base de datos |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN Standard** | WAHO | https://www.waho.org/ | Número de vida universal equino |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Database** | PostgreSQL 15+ | Base de datos principal |
| **Migration** | Flyway, Liquibase | Schema migrations |
| **ORM** | Prisma, TypeORM, Sequelize | Object-relational mapping |
| **Validation** | Zod, Joi, Yup | JSON validation |
| **Cache** | Redis 7+ | Caching layer |
| **Storage** | AWS S3 | Document storage |
| **Monitoring** | pg_stat_statements, Datadog | Database monitoring |
| **Security** | AWS KMS, HashiCorp Vault | Key management |
| **Regulatory** | UMA-06, UMA-15, UMA-17, WAHO, ISAG, SENASA, HL7 APIs | Validación regulatoria |
| **Circuit Breaker** | Cockatiel, Opossum | Resilience |
| **Job Scheduler** | Bull, Agenda | Periodic tasks |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del modelo de datos específico con 18 tablas nuevas (genealogias, pruebas_dna, certificados_dna, consentimientos_dna, laboratorios_dna, marcadores_geneticos, coeficientes_endogamia, resultados_concordancia, paneles_isag, certificados_pureza, laboratorios_certificados, muestras_dna, firmas_digitales, justificaciones, audit_entries, configuraciones_umbrales, consentimiento_versiones, fhir_bundles), 10 enums, ERD, schema PostgreSQL completo con constraints/índices/RLS/triggers append-only/triggers de validación genealógica/triggers de cifrado/optimistic locking, JSON Schemas para APIs, 8 CloudEvents Schemas, Redis cache structures, S3 WORM structure, RLS policies, data masking views, retention policies, data lineage, seguridad/privacidad, migración, 11 ADRs y 20 riesgos |

---

## 17. Anexos

- **Anexo A:** Schema PostgreSQL completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/schema-uc11.sql`)
- **Anexo B:** JSON Schemas para APIs (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/json-schemas-uc11/`)
- **Anexo C:** CloudEvents Schemas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/cloudevents-schemas-uc11/`)
- **Anexo D:** Redis Data Structures (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/redis-structures-uc11.md`)
- **Anexo E:** S3 Bucket Policy (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/s3-policy-uc11.json`)
- **Anexo F:** RLS Policies (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/rls-policies-uc11.sql`)
- **Anexo G:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations-uc11/`)
- **Anexo H:** Append-Only Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/append-only-triggers-uc11.sql`)
- **Anexo I:** Optimistic Locking Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/optimistic-locking-triggers-uc11.sql`)
- **Anexo J:** Genealogy Validation Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/genealogy-validation-triggers-uc11.sql`)
- **Anexo K:** Encryption Triggers (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/encryption-triggers-uc11.sql`)
- **Anexo L:** Public Views (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/public-views-uc11.sql`)
- **Anexo M:** Data Dictionary Global (`00_Global/G_Gobierno_Documental/05_Data_Dictionary.md`)
- **Anexo N:** PostgreSQL Documentation (`https://www.postgresql.org/docs/`)
- **Anexo O:** JSON Schema Specification (`https://json-schema.org/`)
- **Anexo P:** CloudEvents Specification (`https://cloudevents.io/`)
- **Anexo Q:** HL7 FHIR R4 Genomics Specification (`https://www.hl7.org/fhir/moleculargenetics.html`)
- **Anexo R:** ISAG 2023 Panel Specification (`https://www.isag.us/`)
- **Anexo S:** WAHO Stud Book Rules (`https://www.waho.org/`)
- **Anexo T:** GDPR Art. 9 - Protección de Datos Genéticos (`https://gdpr.eu/article-9/`)
- **Anexo U:** GDPR Art. 7 - Consentimiento (`https://gdpr.eu/article-7/`)
- **Anexo V:** GDPR Art. 16 - Derecho de Rectificación (`https://gdpr.eu/article-16/`)
- **Anexo W:** GDPR Art. 17 - Derecho al Olvido (`https://gdpr.eu/article-17/`)
- **Anexo X:** GDPR Art. 20 - Derecho a la Portabilidad (`https://gdpr.eu/article-20/`)
- **Anexo Y:** Ley 14.346 - Bienestar Animal (`http://www.sai.gob.ar/`)
- **Anexo Z:** SENASA Resolución 211/2019 (`https://www.argentina.gob.ar/senasa`)
- **Anexo AA:** ISO 11784/11785 - Microchips (`https://www.iso.org/standard/16416.html`)
- **Anexo AB:** UELN Standard (WAHO) (`https://www.waho.org/`)
- **Anexo AC:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo AD:** NIST PQC Standards (FIPS 203, 204, 205) (`https://csrc.nist.gov/pqc`)
- **Anexo AE:** RFC 3126 (LTV) (`https://tools.ietf.org/html/rfc3126`)
- **Anexo AF:** RFC 3161 (Timestamps) (`https://tools.ietf.org/html/rfc3161`)
- **Anexo AG:** ISO 27001 - Security Management (`https://www.iso.org/standard/27001`)
- **Anexo AH:** SOC 2 Type II - Security Controls (`https://www.aicpa.org/`)
- **Anexo AI:** Wright's Coefficient of Inbreeding
- **Anexo AJ:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo AK:** Lista de Laboratorios de DNA Certificados
- **Anexo AL:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo AM:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo AN:** Umbrales Configurables para Alertas de Endogamia
- **Anexo AO:** Matriz de Consanguinidad Permitida por Raza
- **Anexo AP:** Configuración de Firma Digital para Veterinarios y Genetistas
- **Anexo AQ:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo AR:** Procedimiento de Certificación de Pureza de Raza
- **Anexo AS:** Procedimiento de Cálculo de Coeficiente de Endogamia
- **Anexo AT:** Procedimiento de Validación de Parentesco con DNA
- **Anexo AU:** Procedimiento de Sincronización con UMA-06/15/17
- **Anexo AV:** Procedimiento de Notificación a SENASA
- **Anexo AW:** Procedimiento de Validación con WAHO Stud Book
- **Anexo AX:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo AY:** Procedimiento de Fallback y Reconciliación
- **Anexo AZ:** Procedimiento de Exportación de Documentación en HL7 FHIR Genomics
- **Anexo BA:** Procedimiento de Recuperación ante Fallos
- **Anexo BB:** Procedimiento de Auditoría de Integridad de Genealogía

---

<div align="center">
<i>馬 — "Caballo" — El modelo de datos como fundamento del sistema de gestión de genealogía y certificación genética en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene el modelo de datos específico del UC UMA-11. Acceso obligatorio para Data Architects, DBAs, Backend Developers, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores.</i>
</div>