# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de trazabilidad genética y regulatoria  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, HL7 FHIR R4 Genomics, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
> **Mermaid Version:** 11.x (erDiagram nativo)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama Entidad-Relación Inicial (Mermaid)](#5-diagrama-entidad-relación-inicial-mermaid)
- [6. Aggregate Root: Genealogia](#6-aggregate-root-genealogia)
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

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-11: Gestionar Genealogía y DNA**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias, UMA-10 de gestión de atributos versionados), este UC introduce **nuevas entidades de dominio** específicas del proceso de gestión de genealogía y certificación genética mediante DNA, con particularidades únicas:

- **Genealogía jerárquica**: Registro de padre, madre, abuelos, bisabuelos con validación de aciclicidad.
- **Pruebas de DNA**: Solicitudes, procesamiento, resultados y certificación con marcadores ISAG.
- **Certificados de pureza de raza**: Validación con reglas WAHO Stud Book.
- **Coeficiente de endogamia**: Cálculo automático con algoritmo de Wright.
- **Consentimiento explícito versionado**: Para datos genéticos sensibles (GDPR Art. 9).
- **Datos genéticos cifrados**: AES-256-GCM para resultados de DNA y marcadores genéticos.
- **Registro histórico inmutable**: Con firmas PQC + LTV en KIZUSHI.
- **Integración con laboratorios**: APIs de laboratorios certificados ISAG.
- **Validación con WAHO**: Reglas de stud book para certificación oficial.
- **Exportación HL7 FHIR Genomics**: Recurso MolecularSequence para interoperabilidad clínica.
- **Cumplimiento de estándares**: GDPR Art. 9, WAHO Stud Book Rules, ISAG 2023 Panel, SENASA Res. 211/2019, Ley 14.346, HL7 FHIR R4 Genomics.

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-11.
2. **Identificar entidades y value objects** específicos de genealogía y DNA.
3. **Establecer relaciones y cardinalidades** entre componentes del modelo.
4. **Documentar invariantes de dominio** que deben mantenerse durante la gestión de genealogía.
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`).
6. **Servir como base** para diagramas de estados, robustez y secuencia.
7. **Facilitar la trazabilidad** desde requisitos hasta implementación.
8. **Preparar el terreno** para el modelo final y el modelo de datos específico.
9. **Modelar genealogía jerárquica** con prevención de ciclos.
10. **Modelar pruebas de DNA** con integración de laboratorios.
11. **Modelar consentimiento explícito** para datos genéticos (GDPR Art. 9).
12. **Modelar protección especial** de datos genéticos sensibles.

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Aggregate Root** | AtributoVersionado (gestión de evolución temporal) | **Genealogia (gestión de linaje y certificación genética)** |
| **Operación principal** | Version + Validate + Track + Alert | **Genealogy + DNA + Certify + Prevent** |
| **Entidades** | 5 | **6** (+ PruebaDNA, CertificadoDNA, ConsentimientoDNA) |
| **Value Objects** | 12 | **14** (+ MarcadorGenetico, CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA) |
| **Enumeraciones** | 8 | **10** (+ tipo_prueba, estado_prueba, tipo_certificado, estado_consentimiento, tipo_marcador, nivel_endogamia, estandar_isag, tipo_muestra, resultado_validacion, nivel_pureza) |
| **Domain Events** | 6 | **8** (+ GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado) |
| **Repository Ports** | 3 | **4** (GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository) |
| **Factories** | 3 | **4** (GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory) |
| **Specifications** | 4 | **6** (GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente) |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Genealogia (con gestión de linaje y certificación genética).
- ✅ **6 Entidades nuevas**: Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico.
- ✅ **14 Value Objects**: MarcadorGenetico, CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle.
- ✅ **10 Enumeraciones**: TipoPruebaEnum, EstadoPruebaEnum, TipoCertificadoEnum, EstadoConsentimientoEnum, TipoMarcadorEnum, NivelEndogamiaEnum, EstandarISAGEnum, TipoMuestraEnum, ResultadoValidacionEnum, NivelPurezaEnum.
- ✅ **8 Domain Events**: GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado.
- ✅ **4 Repository Interfaces**: GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository.
- ✅ **4 Factories**: GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory.
- ✅ **6 Specifications**: GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente.
- ✅ **20 Relaciones** con cardinalidades.
- ✅ **20 Invariantes de dominio** específicas del UC.
- ✅ **30 Reglas de negocio** aplicadas.
- ✅ **10 Ejemplos de instanciación** en TypeScript.
- ✅ **Roadmap de evolución** hacia el modelo final.
- ✅ **Consideraciones de persistencia** (PostgreSQL + KIZUSHI).
- ✅ **Consideraciones de seguridad y privacidad** (PQC, GDPR Art. 9).
- ✅ **Consideraciones regulatorias y éticas** (WAHO, ISAG, SENASA, Ley 14.346, GDPR Art. 9).
- ✅ **Trazabilidad completa** hacia requisitos y otros documentos.
- ✅ **10 ADRs** específicos del modelo.
- ✅ **20 Riesgos** específicos.

### 1.5. No Alcance

- ❌ Modelo completo del EPIC (→ `01_EPIC_Domain_Model.md`).
- ❌ Máquina de estados (→ `05_State_Machine_Diagram.md`).
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`).
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`).
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`).
- ❌ Modelo de datos específico (→ `10_UC_Specific_Data_Model.md`).
- ❌ Secuenciación completa de genoma (fuera de scope, requiere proyecto específico).
- ❌ Predicción de características fenotípicas (requiere ML avanzado).

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-11) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | **Complementa**: flujos de control |
| `01_Requirements_Specification.md` (UMA-06/09/10) | **Integración bidireccional**: nacimiento, nombres, atributos |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Estados del equino** |
| `03_Business_Rules_Catalog.md` (EPIC) | **Reglas**: BR-UMA-11-001 a BR-UMA-11-030 |
| `04_Identifier_Standards.md` (EPIC) | **Estándares**: ISO 11784/11785, UELN, SENASA, WAHO, ISAG |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Rige**: privacidad (GDPR Art. 9) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC11 |
|--------|-------------------|
| **Aggregate Root** | Genealogia (controla proceso de gestión de linaje y certificación genética) |
| **Entity** | PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico |
| **Value Object** | MarcadorGenetico, CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle |
| **Domain Event** | GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado |
| **Repository** | GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository (interfaces) |
| **Factory** | GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory |
| **Service (Domain)** | GenealogiaService, ValidacionService, CalculoEndogamiaService, CertificacionService |
| **Service (Application)** | GenealogiaCoordinator, ValidadorGenealogia, GestorPruebasDNA, GestorCertificados, GestorConsentimientos, LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier, AuditTrailManager, EventPublisher, SealingManager, FirmaDigitalValidator, ExportadorDocumentacion, FallbackManager, JobScheduler, ReconciliationService, FHIRConverter, GestorDatosGeneticos, CalculadorWright |
| **Specification** | GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente |
| **Strategy** | Validadores específicos por tipo de prueba |
| **Circuit Breaker** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Observer** | Domain Events → EventPublisher |
| **Unit of Work** | PersistenceManager para transacciones ACID |
| **Optimistic Locking** | VersionManager con campo version |
| **Append-Only** | PruebaDNA, CertificadoDNA, ConsentimientoDNA, AuditEntry con triggers de prevención |
| **Fallback** | FallbackManager para integración con laboratorios, WAHO, SENASA |
| **Bidirectional Integration** | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Algorithm** | CalculadorWright para coeficiente de endogamia |
| **Export** | ExportadorDocumentacion con formatos PDF, JSON, HL7 FHIR Genomics |
| **Encryption** | GestorDatosGeneticos con AES-256-GCM |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo.
- **Object Diagram**: Ejemplos de instanciación.
- **Package Diagram**: Organización de módulos.
- **ER Diagram**: Relaciones entre entidades.

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **HL7 FHIR R4 Genomics** | Intercambio de datos genómicos (MolecularSequence) |
| **ISAG 2023 Panel** | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | Reglas de genealogía y pureza de raza |
| **GDPR Art. 9** | Protección de datos genéticos sensibles |
| **GDPR Art. 7** | Consentimiento informado |
| **GDPR Art. 16** | Derecho de rectificación |
| **GDPR Art. 17** | Derecho al olvido (crypto-shredding) |
| **GDPR Art. 20** | Derecho a la portabilidad |
| **ISO 11784/11785** | Vinculación genealogía-microchip |
| **UELN Standard** | Formato de UELN |
| **SENASA Res. 211/2019** | Certificación de DNA |
| **Ley 14.346** | Trazabilidad histórica, registro obligatorio |
| **W3C DID Core** | Identidad descentralizada en audit trail |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |
| **Wright's Coefficient** | Cálculo de endogamia |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 24 Principios

| # | Principio | Descripción | Implementación en UC11 |
|---|-----------|-------------|----------------------|
| **DM1** | **Aggregate-Centric** | Genealogia es el aggregate root | Todas las operaciones de genealogía pasan por Genealogia |
| **DM2** | **Immutability by Default** | VOs son inmutables | MarcadorGenetico, CoeficienteEndogamia, ResultadoConcordancia son inmutables |
| **DM3** | **Value Object Richness** | Conceptos del dominio son VOs | MarcadorGenetico, CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA |
| **DM4** | **Explicit Invariants** | Invariantes de dominio explícitas | 20 invariantes documentadas |
| **DM5** | **Domain Events** | Cambios emiten eventos | 8 eventos específicos de UC11 |
| **DM6** | **Privacy by Design** | Privacidad integrada en el modelo | GDPR Art. 9 para datos genéticos |
| **DM7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en audit trail |
| **DM8** | **Genealogy-Aware** | Procesos de genealogía modelados explícitamente | Genealogia, PruebaDNA, CertificadoDNA |
| **DM9** | **Validation-Aware** | Validaciones de consistencia genealógica modeladas | ValidadorGenealogia, GenealogiaSinCiclos, PadresExistentes |
| **DM10** | **Async-Processing-Aware** | Procesamiento asíncrono modelado | LaboratorioIntegration con fallback |
| **DM11** | **Audit-Aware** | Auditoría inmutable modelada | AuditEntry, PruebaDNA, CertificadoDNA |
| **DM12** | **Algorithm-Aware** | Algoritmo de Wright modelado | CalculadorWright, CoeficienteEndogamia |
| **DM13** | **Export-Aware** | Exportación en HL7 FHIR Genomics modelada | ExportadorDocumentacion, FHIRBundle |
| **DM14** | **Regulatory Compliance** | Cumple regulaciones de genealogía y DNA | WAHO, ISAG, SENASA, Ley 14.346 |
| **DM15** | **Ethics Compliance** | Cumple estándares éticos | GDPR Art. 9, consentimiento explícito |
| **DM16** | **Interoperability** | Compatible con estándares externos | HL7 FHIR R4 Genomics, ISAG 2023 |
| **DM17** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM18** | **Graceful Fallback** | Resiliencia ante fallos externos | Estados para fallbacks (Laboratorio, WAHO, SENASA) |
| **DM19** | **Bidirectional Integration** | Integración con laboratorios, WAHO, ISAG, SENASA | Eventos con LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **DM20** | **Certification-Aware** | Certificación de pureza de raza modelada | CertificadoPureza, CertificadoDNA |
| **DM21** | **Consent-Aware** | Consentimiento explícito versionado modelado | ConsentimientoDNA con versionado |
| **DM22** | **History-Preservation** | Preservación de historial inmutable | PruebaDNA, CertificadoDNA, ConsentimientoDNA con append-only |
| **DM23** | **Cycle-Prevention** | Prevención de ciclos en genealogía | GenealogiaSinCiclos specification |
| **DM24** | **Endogamia-Prevention** | Prevención de endogamia con umbrales | UmbralEndogamia specification |

### 3.2. Comparación: Modelo UMA-10 vs. UMA-11

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Operación** | Version + Validate + Track + Alert | **Genealogy + DNA + Certify + Prevent** |
| **Entidades** | 5 | **6** (+ PruebaDNA, CertificadoDNA, ConsentimientoDNA) |
| **Value Objects** | 12 | **14** (+ MarcadorGenetico, CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA) |
| **Enumeraciones** | 8 | **10** (+ tipo_prueba, estado_prueba, tipo_certificado, estado_consentimiento, tipo_marcador, nivel_endogamia, estandar_isag, tipo_muestra, resultado_validacion, nivel_pureza) |
| **Domain Events** | 6 | **8** (GenealogiaRegistrada, PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada, CertificadoGenerado, EndogamiaDetectada, InconsistenciaDetectada, ConsentimientoRegistrado) |
| **Repositories** | 3 | **4** (GenealogiaRepository, PruebaDNARepository, CertificadoRepository, ConsentimientoRepository) |
| **Factories** | 3 | **4** (GenealogiaFactory, PruebaDNAFactory, CertificadoFactory, ConsentimientoFactory) |
| **Specifications** | 4 | **6** (GenealogiaSinCiclos, PadresExistentes, ConcordanciaMinima, UmbralEndogamia, PurezaRazaWAHO, ConsentimientoVigente) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC11 en el Modelo del EPIC

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph EPIC01["EPIC 01: Modelo Completo"]
        Equino["Equino<br/>(Aggregate Root)"]
        Identificador["Identificador"]
        Propietario["Propietario"]
        GenealogiaEPIC["Genealogia"]
        DocumentoEquino["DocumentoEquino"]
        AtributoVersionado["AtributoVersionado"]
        HistorialEstados["HistorialEstados"]
        HistorialIdentificadores["HistorialIdentificadores"]
    end

    subgraph UC11["UC11: Subconjunto Usado"]
        Genealogia["Genealogia<br/>(Aggregate Root)"]
        PruebaDNA["PruebaDNA"]
        CertificadoDNA["CertificadoDNA"]
        ConsentimientoDNA["ConsentimientoDNA"]
        LaboratorioDNA["LaboratorioDNA"]
        MarcadorGenetico["MarcadorGenetico"]
    end

    subgraph Integration["Integracion Bidireccional"]
        UMA06["UMA-06<br/>(Registro Nacimiento)"]
        UMA09["UMA-09<br/>(Gestion Nombres)"]
        UMA10["UMA-10<br/>(Atributos Versionados)"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA17["UMA-17<br/>(Pasaporte Vida)"]
        WAHO["WAHO<br/>(Stud Book)"]
        ISAG["ISAG<br/>(Genetic Standards)"]
        SENASA["SENASA<br/>(Regulador)"]
        HL7["HL7 FHIR<br/>(Genomics)"]
        LabExt["Laboratorios<br/>DNA Externos"]
    end

    Equino -->|"Tiene genealogia"| Genealogia
    Genealogia -->|"Tiene pruebas"| PruebaDNA
    Genealogia -->|"Tiene certificados"| CertificadoDNA
    Genealogia -->|"Tiene consentimientos"| ConsentimientoDNA
    PruebaDNA -->|"Procesada por"| LaboratorioDNA
    PruebaDNA -->|"Tiene marcadores"| MarcadorGenetico

    UMA06 -->|"Provee datos de nacimiento"| Genealogia
    UMA09 -->|"Provee modelo de nombres"| Genealogia
    UMA10 -->|"Provee modelo de atributos"| Genealogia

    Genealogia -->|"Sincroniza genealogia"| UMA15
    Genealogia -->|"Sincroniza certificados"| UMA17
    Genealogia -->|"Valida reglas stud book"| WAHO
    Genealogia -->|"Valida estandares geneticos"| ISAG
    Genealogia -->|"Notifica certificaciones"| SENASA
    Genealogia -->|"Intercambia datos genomicos"| HL7
    PruebaDNA -->|"Envia muestras"| LabExt
    LabExt -->|"Retorna resultados"| PruebaDNA

    classDef epic fill:#34495e,stroke:#2c3e50,color:#ecf0f1
    classDef uc11 fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef integration fill:#3498db,stroke:#2980b9,color:#fff

    class Equino,Identificador,Propietario,GenealogiaEPIC,DocumentoEquino,AtributoVersionado,HistorialEstados,HistorialIdentificadores epic
    class Genealogia,PruebaDNA,CertificadoDNA,ConsentimientoDNA,LaboratorioDNA,MarcadorGenetico uc11
    class UMA06,UMA09,UMA10,UMA15,UMA17,WAHO,ISAG,SENASA,HL7,LabExt integration

```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC11) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 6 | 8+ (+ GestorUmbrales, GestorLaboratorios) |
| **Value Objects** | 14 | 16+ (+ ConfiguracionAlerta, UmbralDinamico) |
| **Enumeraciones** | 10 | 12+ (+ TipoAnomaliaEnum, TipoTendenciaEnum) |
| **Relaciones** | 20 | 28+ |
| **Invariantes** | 20 | 28+ |
| **Domain Events** | 8 | 12+ |

---

## 5. Diagrama Entidad-Relación Inicial (Mermaid)

### 5.1. Diagrama Completo

```mermaid
%%{init: {'theme': 'dark'}}%%
erDiagram
    EQUINO ||--o{ GENEALOGIA : "tiene"
    GENEALOGIA ||--o{ PRUEBA_DNA : "tiene"
    GENEALOGIA ||--o{ CERTIFICADO_DNA : "tiene"
    GENEALOGIA ||--o{ CONSENTIMIENTO_DNA : "tiene"
    GENEALOGIA ||--o{ LABORATORIO_DNA : "procesada por"
    PRUEBA_DNA ||--o{ MARCADOR_GENETICO : "tiene"
    GENEALOGIA ||--|| COEFICIENTE_ENDOGAMIA : "calcula"
    GENEALOGIA ||--|| RESULTADO_CONCORDANCIA : "valida"
    PRUEBA_DNA ||--|| PANEL_ISAG : "cumple"
    CERTIFICADO_DNA ||--|| CERTIFICADO_PUREZA : "incluye"
    LABORATORIO_DNA ||--|| LABORATORIO_CERTIFICADO : "es"
    GENEALOGIA ||--|| FIRMA_DIGITAL : "firmado por"
    GENEALOGIA ||--|| JUSTIFICACION : "contiene"
    GENEALOGIA ||--|| AUDIT_ENTRY : "registrado en"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    GENEALOGIA ||--o| FHIR_BUNDLE : "exporta como"
    CONSENTIMIENTO_DNA ||--|| CONFIGURACION_UMBRALES : "configurado con"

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
        string marcadores_comparados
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
        string reglas_waho_aplicadas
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

    FHIR_BUNDLE {
        uuid id PK
        string tipo_recurso
        jsonb contenido_fhir
        datetime fecha_generacion
        uuid tenant_id
    }
```

### 5.2. Descripción de Entidades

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
| **firmas_digitales** | Value Object | Firma digital del Veterinario/Genetista | 0..1 | INSERT |
| **justificaciones** | Value Object | Justificación cifrada de operaciones | 0..1 | INSERT |
| **audit_entries** | Value Object (append-only) | Entrada de audit trail inmutable | 0..* | INSERT (append-only) |
| **firmas_hibridas** | Value Object | Firma PQC + LTV | 0..* | INSERT |
| **configuraciones_umbrales** | Value Object | Configuración de umbrales para alertas | 0..1 | INSERT + UPDATE |
| **fhir_bundles** | Value Object | Bundle FHIR para exportación | 0..* | INSERT |

### 5.3. Value Objects (Embedded en Tablas)

| Value Object | Tabla | Columna | Tipo | Descripción |
|--------------|-------|---------|------|-------------|
| **CoeficienteEndogamia** | genealogias | coeficiente_endogamia_id | UUID FK | Referencia a coeficiente calculado |
| **ResultadoConcordancia** | pruebas_dna | resultado_concordancia_id | UUID FK | Referencia a resultado de validación |
| **PanelISAG** | pruebas_dna | panel_isag_id | UUID FK | Referencia a panel ISAG utilizado |
| **CertificadoPureza** | certificados_dna | certificado_pureza_id | UUID FK | Referencia a certificado de pureza |
| **LaboratorioCertificado** | laboratorios_dna | laboratorio_certificado_id | UUID FK | Referencia a laboratorio certificado |
| **FirmaDigital** | certificados_dna | firma_digital_id | UUID FK | Referencia a firma digital |
| **Justificacion** | genealogias | justificacion_id | UUID FK | Referencia a justificación |
| **AuditEntry** | certificados_dna | audit_entry_id | UUID FK | Referencia a audit entry |
| **FirmaHibrida** | audit_entries | firma_pqc | JSONB | Firma PQC + LTV |
| **ConfiguracionUmbrales** | consentimientos_dna | configuracion_umbrales_id | UUID FK | Referencia a configuración de umbrales |
| **FHIRBundle** | fhir_bundles | (tabla) | Tabla | Bundle FHIR para exportación |
| **MuestraDNA** | pruebas_dna | muestra_dna_id | UUID FK | Referencia a muestra de DNA |
| **MarcadorGenetico** | marcadores_geneticos | (tabla) | Tabla | Marcadores genéticos de prueba |
| **AlgoritmoWright** | coeficientes_endogamia | algoritmo_calculo | string | Algoritmo utilizado para cálculo |

---

## 6. Aggregate Root: Genealogia

### 6.1. Descripción

**Genealogia** es el **Aggregate Root** del caso de uso UMA-11. Representa la genealogía completa de un equino con toda su metadata, pruebas de DNA asociadas, certificados, consentimientos y configuraciones de exportación. El aggregate controla todas las transacciones relacionadas con la gestión de genealogía y certificación genética, incluyendo validación de consistencia, cálculo de endogamia, certificación de pureza y exportación.

**Responsabilidades:**

1. Gestionar el ciclo de vida completo de la genealogía (creación, validación, certificación).
2. Validar consistencia de linaje (aciclicidad, existencia de padres).
3. Calcular coeficiente de endogamia con algoritmo de Wright.
4. Gestionar pruebas de DNA asociadas.
5. Gestionar certificados de DNA y pureza de raza.
6. Gestionar consentimientos explícitos del propietario (GDPR Art. 9).
7. Sincronizar con UMA-06, UMA-15, UMA-17, WAHO, ISAG, SENASA.
8. Exportar documentación en formatos estándar (PDF, JSON, HL7 FHIR Genomics).
9. Preservar historial inmutable de pruebas y certificados.
10. Emitir eventos de dominio para trazabilidad.
11. Mantener audit trail inmutable con firmas PQC + LTV.
12. Integrar con laboratorios de DNA externos.
13. Manejar fallbacks graceful ante fallos externos.
14. Cumplir estándares GDPR Art. 9, WAHO Stud Book Rules, ISAG 2023, SENASA, Ley 14.346, HL7 FHIR R4 Genomics.

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `padreId` | UUID | ❌ | FK a Equino (padre) | UUID válido o NULL |
| `madreId` | UUID | ❌ | FK a Equino (madre) | UUID válido o NULL |
| `abueloPaternoId` | UUID | ❌ | FK a Equino (abuelo paterno) | UUID válido o NULL |
| `abuelaPaternaId` | UUID | ❌ | FK a Equino (abuela paterna) | UUID válido o NULL |
| `abueloMaternoId` | UUID | ❌ | FK a Equino (abuelo materno) | UUID válido o NULL |
| `abuelaMaternaId` | UUID | ❌ | FK a Equino (abuela materna) | UUID válido o NULL |
| `coeficienteEndogamia` | CoeficienteEndogamia | ✅ | Coeficiente de consanguinidad calculado | VO válido |
| `estado` | EstadoGenealogiaEnum | ✅ | Estado actual de la genealogía | Enum válido |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deactivatedAt` | DateTime | ❌ | Fecha de desactivación (soft delete) | NULL o DateTime válido |
| `pruebasDNA` | PruebaDNA[] | ✅ | Lista de pruebas de DNA asociadas | Audit trail |
| `certificadosDNA` | CertificadoDNA[] | ✅ | Lista de certificados de DNA | Audit trail |
| `consentimientosDNA` | ConsentimientoDNA[] | ✅ | Lista de consentimientos del propietario | Audit trail |
| `domainEvents` | DomainEvent[] | ✅ | Eventos de dominio pendientes | Event sourcing |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar genealogía | UUID, GenealogiaRepository | Result<Genealogia, Error> | GenealogiaNoEncontradaError |
| `registrarGenealogia(padreId, madreId, abuelos, actor)` | Registrar genealogía completa | UUID, UUID, UUID[], ActorContext | Result<Genealogia, Error> | GenealogiaConCiclosError, PadresNoExistentesError |
| `solicitarPruebaDNA(tipoPrueba, laboratorio, muestra, actor)` | Solicitar prueba de DNA | TipoPruebaEnum, LaboratorioDNA, MuestraDNA, ActorContext | Result<PruebaDNA, Error> | LaboratorioNoCertificadoError, ConsentimientoNoVigenteError |
| `validarResultadoDNA(pruebaId, resultado, actor)` | Validar resultado de prueba de DNA | UUID, ResultadoConcordancia, ActorContext | Result<PruebaDNA, Error> | ConcordanciaInsuficienteError, PanelISAGInvalidoError |
| `certificarPurezaRaza(raza, reglasWAHO, actor)` | Certificar pureza de raza | string, ReglasWAHO, ActorContext | Result<CertificadoDNA, Error> | PurezaNoConfirmadaError, ReglasWAHOInvalidasError |
| `calcularCoeficienteEndogamia()` | Calcular coeficiente de endogamia | — | Result<CoeficienteEndogamia, Error> | GenealogiaIncompletaError |
| `detectarEndogamiaAlta(umbral)` | Detectar endogamia alta | decimal | Result<AlertaEndogamia, Error> | — |
| `detectarInconsistenciaParentesco(resultadoDNA)` | Detectar inconsistencia de parentesco | ResultadoConcordancia | Result<AlertaInconsistencia, Error> | — |
| `otorgarConsentimiento(propietarioDID, texto, fechaExpiracion)` | Otorgar consentimiento explícito | DID, string, DateTime | Result<ConsentimientoDNA, Error> | ConsentimientoInvalidoError |
| `renovarConsentimiento(consentimientoId, actor)` | Renovar consentimiento | UUID, ActorContext | Result<ConsentimientoDNA, Error> | ConsentimientoNoEncontradoError |
| `revocarConsentimiento(consentimientoId, actor)` | Revocar consentimiento | UUID, ActorContext | Result<ConsentimientoDNA, Error> | ConsentimientoNoEncontradoError |
| `exportarDocumentacion(formato, rangoFechas, actor)` | Exportar documentación genética | FormatoExportacionEnum, PeriodoVigencia, ActorContext | Result<ExportFile, Error> | FormatoNoSoportadoError |
| `sincronizarConUMA06()` | Sincronizar con registro de nacimiento | — | Result<void, Error> | SincronizacionFallidaError |
| `sincronizarConUMA15()` | Sincronizar con perfil integral | — | Result<void, Error> | SincronizacionFallidaError |
| `sincronizarConUMA17()` | Sincronizar con pasaporte de vida | — | Result<void, Error> | SincronizacionFallidaError |
| `validarConWAHO()` | Validar con reglas WAHO Stud Book | — | Result<void, Error> | ValidacionWAHOFallidaError |
| `notificarSENASA()` | Notificar certificación a SENASA | — | Result<void, Error> | NotificacionFallidaError |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC11-001** | Genealogía sin ciclos | No puede existir ciclo en el árbol genealógico | `GenealogiaSinCiclosSpecification.isSatisfiedBy(genealogia)` |
| **INV-UC11-002** | Padres únicos | Cada equino tiene un único padre y una única madre biológicos | `padreId != madreId` |
| **INV-UC11-003** | Existencia de padres | Los padres declarados deben existir en el sistema | `PadresExistentesSpecification.isSatisfiedBy(genealogia)` |
| **INV-UC11-004** | Nivel de genealogía | Se registra hasta nivel de bisabuelos | `abuelos.count <= 4` |
| **INV-UC11-005** | Coeficiente de endogamia válido | El coeficiente debe estar entre 0 y 1 | `coeficienteEndogamia.valor >= 0 AND coeficienteEndogamia.valor <= 1` |
| **INV-UC11-006** | Concordancia genética válida | La concordancia debe estar entre 0 y 100 | `resultadoConcordancia.porcentaje >= 0 AND resultadoConcordancia.porcentaje <= 100` |
| **INV-UC11-007** | Consentimiento vigente para pruebas | Las pruebas de DNA requieren consentimiento explícito vigente | `ConsentimientoVigenteSpecification.isSatisfiedBy(consentimiento)` |
| **INV-UC11-008** | Laboratorio certificado | Solo laboratorios certificados pueden procesar muestras | `LaboratorioCertificadoSpecification.isSatisfiedBy(laboratorio)` |
| **INV-UC11-009** | Panel ISAG válido | Los resultados deben cumplir estándares ISAG 2023 | `PanelISAGSpecification.isSatisfiedBy(panel)` |
| **INV-UC11-010** | Audit trail completo | Todas las operaciones están registradas | `auditEntries.length >= operacionesRealizadas` |
| **INV-UC11-011** | Eventos sellados | Todos los eventos están firmados con PQC | `auditEntries.all(a => a.firmaPQC.valida())` |
| **INV-UC11-012** | Tenant isolation | La genealogía está aislada por tenant | `genealogias.all(g => g.tenantId == genealogia.tenantId)` |
| **INV-UC11-013** | Equino válido | El equino asociado existe y está activo | `equinoId != null AND equino.estado == Activo` |
| **INV-UC11-014** | Pruebas de DNA inmutables | Las pruebas de DNA no pueden modificarse una vez certificadas | `pruebasDNA.all(p => p.estado != 'Certificada' OR p.modificaciones.count == 0)` |
| **INV-UC11-015** | Certificados inmutables | Los certificados de DNA no pueden modificarse una vez emitidos | `certificadosDNA.all(c => c.modificaciones.count == 0)` |
| **INV-UC11-016** | Consentimientos versionados | Cada consentimiento tiene versión y trazabilidad | `consentimientosDNA.all(c => c.version > 0)` |
| **INV-UC11-017** | Datos genéticos cifrados | Los datos genéticos sensibles están cifrados con AES-256-GCM | `pruebasDNA.all(p => p.datosGeneticos.cifrado == true)` |
| **INV-UC11-018** | Sincronización eventual | La sincronización con sistemas externos debe completarse en < 5s | `sincronizacion.duracion < 5000ms` |
| **INV-UC11-019** | Retención mínima de historial | El historial de pruebas y certificados debe conservarse por al menos 20 años | `historial.retencion >= 20 años` |
| **INV-UC11-020** | Pureza de raza validada | La certificación de pureza requiere validación con reglas WAHO | `PurezaRazaWAHOSpecification.isSatisfiedBy(certificado)` |

---

## 7. Entidades del UC

### 7.1. Genealogia (Aggregate Root)

Ya descrita en sección 6.

### 7.2. PruebaDNA

**Descripción:** Representa una prueba de DNA realizada a un equino, incluyendo la muestra, el laboratorio que la procesó, los marcadores genéticos analizados y el resultado de concordancia.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `genealogiaId` | UUID | ✅ | FK a Genealogia | UUID válido |
| `laboratorioId` | UUID | ✅ | FK a LaboratorioDNA | UUID válido |
| `tipoPrueba` | TipoPruebaEnum | ✅ | Tipo de prueba (Parentesco, Pureza, Enfermedad) | Enum válido |
| `estado` | EstadoPruebaEnum | ✅ | Estado de la prueba | Enum válido |
| `muestraDNA` | MuestraDNA | ✅ | Muestra de DNA procesada | VO válido |
| `panelISAG` | PanelISAG | ✅ | Panel de marcadores ISAG utilizado | VO válido |
| `resultadoConcordancia` | ResultadoConcordancia | ❌ | Resultado de validación de parentesco | VO válido |
| `veterinarioDID` | DID | ✅ | DID del Veterinario que tomó la muestra | DID válido |
| `genetistaDID` | DID | ❌ | DID del Genetista que validó el resultado | DID válido |
| `fechaTomaMuestra` | DateTime | ✅ | Fecha de toma de muestra | No futura |
| `fechaRecepcionResultado` | DateTime | ❌ | Fecha de recepción de resultado | No futura |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(genealogiaId, laboratorioId, tipoPrueba, muestra, panelISAG, veterinarioDID, fechaTomaMuestra)` | Factory method | UUID, UUID, TipoPruebaEnum, MuestraDNA, PanelISAG, DID, DateTime | Result<PruebaDNA, Error> |
| `procesarResultado(resultado, genetistaDID, fechaRecepcion)` | Procesar resultado de laboratorio | ResultadoConcordancia, DID, DateTime | Result<PruebaDNA, Error> |
| `validarResultado(resultado)` | Validar resultado con estándares ISAG | ResultadoConcordancia | Result<PruebaDNA, Error> |
| `certificar()` | Certificar prueba de DNA | — | Result<PruebaDNA, Error> |
| `esVigente()` | Verificar si la prueba está vigente | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-PRUEBA-001** | Laboratorio certificado | `laboratorio.certificado == true` |
| **INV-PRUEBA-002** | Muestra válida | `muestra.calidad >= umbral_minimo` |
| **INV-PRUEBA-003** | Panel ISAG válido | `panelISAG.estandar == 'ISAG 2023'` |
| **INV-PRUEBA-004** | Resultado de concordancia válido | `resultadoConcordancia.porcentaje >= 0 AND resultadoConcordancia.porcentaje <= 100` |
| **INV-PRUEBA-005** | Fecha de toma de muestra válida | `fechaTomaMuestra <= NOW()` |
| **INV-PRUEBA-006** | Fecha de recepción resultado válida | `fechaRecepcionResultado >= fechaTomaMuestra` |
| **INV-PRUEBA-007** | Veterinario DID válido | `veterinarioDID.startsWith('did:hayate:')` |

---

### 7.3. CertificadoDNA

**Descripción:** Representa un certificado oficial de DNA emitido para un equino, incluyendo la certificación de pureza de raza y las firmas digitales correspondientes.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `pruebaId` | UUID | ✅ | FK a PruebaDNA | UUID válido |
| `certificadoPurezaId` | UUID | ❌ | FK a CertificadoPureza | UUID válido |
| `tipoCertificado` | TipoCertificadoEnum | ✅ | Tipo de certificado (DNA, PurezaRaza, Endogamia) | Enum válido |
| `estado` | EstadoCertificadoEnum | ✅ | Estado del certificado | Enum válido |
| `firmaDigitalId` | UUID | ❌ | FK a FirmaDigital | UUID válido |
| `auditEntryId` | UUID | ✅ | FK a AuditEntry | UUID válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(pruebaId, tipoCertificado, certificadoPureza, firmaDigital, auditEntry)` | Factory method | UUID, TipoCertificadoEnum, CertificadoPureza, FirmaDigital, AuditEntry | Result<CertificadoDNA, Error> |
| `emitir()` | Emitir certificado oficial | — | Result<CertificadoDNA, Error> |
| `sellarConPQC()` | Sellar certificado con PQC + LTV | — | Result<CertificadoDNA, Error> |
| `esVigente()` | Verificar si el certificado está vigente | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-CERT-001** | Prueba de DNA certificada | `prueba.estado == 'Certificada'` |
| **INV-CERT-002** | Firma digital válida | `firmaDigital.esValida() == true` |
| **INV-CERT-003** | Audit entry registrado | `auditEntry.id != null` |
| **INV-CERT-004** | Certificado inmutable | `modificaciones.count == 0` |

---

### 7.4. ConsentimientoDNA

**Descripción:** Representa el consentimiento explícito del propietario para realizar pruebas de DNA en su equino, con versionado y trazabilidad completa (GDPR Art. 9).

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `propietarioDID` | DID | ✅ | DID del propietario | DID válido |
| `estadoConsentimiento` | EstadoConsentimientoEnum | ✅ | Estado del consentimiento | Enum válido |
| `versionConsentimiento` | integer | ✅ | Versión del consentimiento | >= 1 |
| `textoConsentimiento` | string | ✅ | Texto del consentimiento | No vacío, >= 50 caracteres |
| `fechaOtorgamiento` | DateTime | ✅ | Fecha de otorgamiento | No futura |
| `fechaExpiracion` | DateTime | ❌ | Fecha de expiración | > fechaOtorgamiento |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(equinoId, propietarioDID, textoConsentimiento, fechaOtorgamiento, fechaExpiracion)` | Factory method | UUID, DID, string, DateTime, DateTime | Result<ConsentimientoDNA, Error> |
| `renovar(nuevoTexto, nuevaFechaExpiracion, actor)` | Renovar consentimiento | string, DateTime, ActorContext | Result<ConsentimientoDNA, Error> |
| `revocar(actor)` | Revocar consentimiento | ActorContext | Result<ConsentimientoDNA, Error> |
| `esVigente()` | Verificar si el consentimiento está vigente | — | boolean |
| `esValido()` | Verificar si el consentimiento es válido | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-CONSENT-001** | Texto de consentimiento no vacío | `textoConsentimiento.length >= 50` |
| **INV-CONSENT-002** | Fecha de otorgamiento válida | `fechaOtorgamiento <= NOW()` |
| **INV-CONSENT-003** | Fecha de expiración válida | `fechaExpiracion > fechaOtorgamiento` |
| **INV-CONSENT-004** | Versión secuencial | `versionConsentimiento >= 1` |
| **INV-CONSENT-005** | Propietario DID válido | `propietarioDID.startsWith('did:hayate:')` |

---

### 7.5. LaboratorioDNA

**Descripción:** Representa un laboratorio de DNA que procesa muestras genéticas, con certificación ISAG y trazabilidad completa.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombre` | string | ✅ | Nombre del laboratorio | No vacío |
| `codigoCertificacion` | string | ✅ | Código de certificación ISAG | No vacío |
| `laboratorioCertificadoId` | UUID | ✅ | FK a LaboratorioCertificado | UUID válido |
| `pais` | string | ✅ | País del laboratorio | No vacío |
| `contacto` | string | ✅ | Información de contacto | No vacío |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombre, codigoCertificacion, laboratorioCertificado, pais, contacto)` | Factory method | string, string, LaboratorioCertificado, string, string | Result<LaboratorioDNA, Error> |
| `esCertificado()` | Verificar si el laboratorio está certificado | — | boolean |
| `certificacionVigente()` | Verificar si la certificación está vigente | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-LAB-001** | Nombre no vacío | `nombre.length > 0` |
| **INV-LAB-002** | Código de certificación no vacío | `codigoCertificacion.length > 0` |
| **INV-LAB-003** | Laboratorio certificado | `laboratorioCertificado.activo == true` |
| **INV-LAB-004** | Certificación vigente | `laboratorioCertificado.fechaExpiracion > NOW()` |

---

### 7.6. MarcadorGenetico

**Descripción:** Representa un marcador genético específico analizado en una prueba de DNA, con estándar ISAG y valor genético.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `pruebaId` | UUID | ✅ | FK a PruebaDNA | UUID válido |
| `tipoMarcador` | TipoMarcadorEnum | ✅ | Tipo de marcador (STR, SNP, Microsatelite) | Enum válido |
| `valorMarcador` | string | ✅ | Valor genético del marcador | No vacío |
| `estandarISAG` | EstandarISAGEnum | ✅ | Estándar ISAG del marcador | Enum válido |
| `tenantId` | UUID | ✅ | Identificador de tenant | UUID válido |
| `createdAt` | DateTime | ✅ | Fecha de creación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(pruebaId, tipoMarcador, valorMarcador, estandarISAG)` | Factory method | UUID, TipoMarcadorEnum, string, EstandarISAGEnum | Result<MarcadorGenetico, Error> |
| `esValidoISAG()` | Verificar si el marcador cumple estándar ISAG | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-MARC-001** | Tipo de marcador válido | `tipoMarcador in [STR, SNP, Microsatelite]` |
| **INV-MARC-002** | Valor de marcador no vacío | `valorMarcador.length > 0` |
| **INV-MARC-003** | Estándar ISAG válido | `estandarISAG in [ISAG2023, ISAG2020, ISAG2017]` |

---

## 8. Value Objects del UC

### 8.1. MarcadorGenetico

**Descripción:** Representa un marcador genético específico con tipo, valor y estándar ISAG.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoMarcador` | TipoMarcadorEnum | Tipo de marcador (STR, SNP, Microsatelite) | Enum válido |
| `valorMarcador` | string | Valor genético del marcador | No vacío |
| `estandarISAG` | EstandarISAGEnum | Estándar ISAG del marcador | Enum válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipoMarcador, valorMarcador, estandarISAG)` | Factory method | Result<MarcadorGenetico, Error> |
| `esValidoISAG()` | Verificar si cumple estándar ISAG | boolean |

---

### 8.2. CoeficienteEndogamia

**Descripción:** Representa el coeficiente de consanguinidad calculado con el algoritmo de Wright.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | decimal | Coeficiente de consanguinidad (0-1) | >= 0 AND <= 1 |
| `nivelEndogamia` | NivelEndogamiaEnum | Nivel de endogamia (Bajo, Medio, Alto, Critico) | Enum válido |
| `algoritmoCalculo` | string | Algoritmo utilizado para el cálculo | No vacío |
| `fechaCalculo` | DateTime | Fecha del cálculo | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor, nivelEndogamia, algoritmoCalculo, fechaCalculo)` | Factory method | Result<CoeficienteEndogamia, Error> |
| `esAlto(umbral)` | Verificar si el coeficiente es alto | boolean |
| `esCritico(umbral)` | Verificar si el coeficiente es crítico | boolean |

---

### 8.3. ResultadoConcordancia

**Descripción:** Representa el resultado de validación de parentesco mediante comparación de marcadores genéticos.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `porcentajeConcordancia` | decimal | Porcentaje de concordancia genética (0-100) | >= 0 AND <= 100 |
| `resultadoValidacion` | ResultadoValidacionEnum | Resultado de la validación (Concordante, Discordante, Pendiente) | Enum válido |
| `marcadoresComparados` | integer | Número de marcadores comparados | >= 0 |
| `fechaValidacion` | DateTime | Fecha de la validación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(porcentajeConcordancia, resultadoValidacion, marcadoresComparados, fechaValidacion)` | Factory method | Result<ResultadoConcordancia, Error> |
| `esConcordante(umbral)` | Verificar si es concordante | boolean |
| `esDiscordante(umbral)` | Verificar si es discordante | boolean |

---

### 8.4. PanelISAG

**Descripción:** Representa un panel de marcadores genéticos según estándar ISAG.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombrePanel` | string | Nombre del panel | No vacío |
| `versionPanel` | string | Versión del panel | No vacío |
| `marcadoresRequeridos` | string[] | Lista de marcadores requeridos | No vacío |
| `estandarISAG` | EstandarISAGEnum | Estándar ISAG del panel | Enum válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombrePanel, versionPanel, marcadoresRequeridos, estandarISAG)` | Factory method | Result<PanelISAG, Error> |
| `contieneMarcador(marcador)` | Verificar si contiene marcador | boolean |
| `esValidoISAG()` | Verificar si es válido según ISAG | boolean |

---

### 8.5. CertificadoPureza

**Descripción:** Representa un certificado de pureza de raza según reglas WAHO Stud Book.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `raza` | string | Raza del equino | No vacío |
| `nivelPureza` | NivelPurezaEnum | Nivel de pureza (Puro, Cruzado, Desconocido) | Enum válido |
| `reglasWAHOAplicadas` | string[] | Reglas WAHO aplicadas | No vacío |
| `fechaCertificacion` | DateTime | Fecha de certificación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(raza, nivelPureza, reglasWAHOAplicadas, fechaCertificacion)` | Factory method | Result<CertificadoPureza, Error> |
| `esPuro()` | Verificar si es puro | boolean |
| `cumpleReglasWAHO()` | Verificar si cumple reglas WAHO | boolean |

---

### 8.6. LaboratorioCertificado

**Descripción:** Representa un laboratorio de DNA con certificación vigente.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombre` | string | Nombre del laboratorio | No vacío |
| `codigoCertificacion` | string | Código de certificación | No vacío |
| `pais` | string | País del laboratorio | No vacío |
| `organismoCertificador` | string | Organismo certificador | No vacío |
| `fechaCertificacion` | DateTime | Fecha de certificación | No futura |
| `fechaExpiracion` | DateTime | Fecha de expiración | > fechaCertificacion |
| `activo` | boolean | Si el laboratorio está activo | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombre, codigoCertificacion, pais, organismoCertificador, fechaCertificacion, fechaExpiracion)` | Factory method | Result<LaboratorioCertificado, Error> |
| `certificacionVigente()` | Verificar si la certificación está vigente | boolean |
| `esActivo()` | Verificar si está activo | boolean |

---

### 8.7. AlgoritmoWright

**Descripción:** Representa el algoritmo de Wright para cálculo de coeficiente de endogamia.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombreAlgoritmo` | string | Nombre del algoritmo | No vacío |
| `versionAlgoritmo` | string | Versión del algoritmo | No vacío |
| `parametros` | JSONB | Parámetros del algoritmo | JSON válido |
| `precision` | decimal | Precisión del cálculo | > 0 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(nombreAlgoritmo, versionAlgoritmo, parametros, precision)` | Factory method | Result<AlgoritmoWright, Error> |
| `calcular(genealogia)` | Calcular coeficiente de endogamia | Result<CoeficienteEndogamia, Error> |

---

### 8.8. MuestraDNA

**Descripción:** Representa una muestra de DNA tomada de un equino para análisis genético.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `codigoMuestra` | string | Código único de la muestra | No vacío |
| `tipoMuestra` | TipoMuestraEnum | Tipo de muestra (Sangre, Pelo, Saliva) | Enum válido |
| `cantidadMuestra` | decimal | Cantidad de muestra tomada | > 0 |
| `unidadMedida` | string | Unidad de medida de la cantidad | No vacío |
| `fechaToma` | DateTime | Fecha de toma de muestra | No futura |
| `calidadMuestra` | decimal | Calidad de la muestra (0-100) | >= 0 AND <= 100 |
| `veterinarioDID` | DID | DID del Veterinario que tomó la muestra | DID válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(codigoMuestra, tipoMuestra, cantidadMuestra, unidadMedida, fechaToma, calidadMuestra, veterinarioDID)` | Factory method | Result<MuestraDNA, Error> |
| `esCalidadAceptable(umbral)` | Verificar si la calidad es aceptable | boolean |
| `esValida()` | Verificar si la muestra es válida | boolean |

---

### 8.9. FirmaDigital

**Descripción:** Representa la firma digital del Veterinario o Genetista para operaciones críticas.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `algoritmo` | string | Algoritmo de firma (Ed25519, ML-DSA-65) | No vacío |
| `valorFirma` | string | Valor de la firma | No vacío |
| `certificado` | string | Certificado digital | No vacío |
| `fechaFirma` | DateTime | Fecha de la firma | No futura |
| `actorDID` | DID | DID del actor que firmó | DID válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(algoritmo, valorFirma, certificado, fechaFirma, actorDID)` | Factory method | Result<FirmaDigital, Error> |
| `esValida()` | Verificar validez de la firma | boolean |
| `verificar(datos)` | Verificar firma contra datos | boolean |

---

### 8.10. Justificacion

**Descripción:** Representa la justificación cifrada de operaciones críticas en la gestión de genealogía.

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

### 8.12. FirmaHibrida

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

### 8.13. ConfiguracionUmbrales

**Descripción:** Representa la configuración de umbrales para alertas de endogamia y otros eventos.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoConfiguracion` | string | Tipo de configuración (Endogamia, Concordancia, Pureza) | No vacío |
| `umbrales` | JSONB | Configuración de umbrales | JSON válido |
| `activa` | boolean | Si la configuración está activa | true/false |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipoConfiguracion, umbrales, activa)` | Factory method | Result<ConfiguracionUmbrales, Error> |
| `excedeUmbral(valor)` | Verificar si valor excede umbral | boolean |

---

### 8.14. FHIRBundle

**Descripción:** Representa un bundle FHIR para exportación de datos genómicos en formato HL7 FHIR R4 Genomics.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipoRecurso` | string | Tipo de recurso FHIR (MolecularSequence) | No vacío |
| `contenidoFHIR` | JSONB | Contenido del bundle FHIR | JSON válido |
| `fechaGeneracion` | DateTime | Fecha de generación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipoRecurso, contenidoFHIR, fechaGeneracion)` | Factory method | Result<FHIRBundle, Error> |
| `validarSchema()` | Validar contra schema FHIR | boolean |

---

## 9. Enumeraciones

### 9.1. TipoPruebaEnum

| Valor | Descripción |
|-------|-------------|
| `Parentesco` | Prueba de verificación de parentesco |
| `Pureza` | Prueba de verificación de pureza de raza |
| `Enfermedad` | Prueba de detección de enfermedades genéticas |
| `Identificacion` | Prueba de identificación genética |

### 9.2. EstadoPruebaEnum

| Valor | Descripción |
|-------|-------------|
| `Solicitada` | Prueba solicitada, pendiente de toma de muestra |
| `MuestraTomada` | Muestra tomada, pendiente de envío al laboratorio |
| `EnProcesamiento` | Muestra en procesamiento en el laboratorio |
| `ResultadosRecibidos` | Resultados recibidos del laboratorio |
| `Validada` | Resultados validados por Genetista |
| `Certificada` | Prueba certificada oficialmente |
| `Rechazada` | Prueba rechazada por inconsistencias |
| `Cancelada` | Prueba cancelada |

### 9.3. TipoCertificadoEnum

| Valor | Descripción |
|-------|-------------|
| `DNA` | Certificado de prueba de DNA |
| `PurezaRaza` | Certificado de pureza de raza |
| `Endogamia` | Certificado de coeficiente de endogamia |
| `Genealogia` | Certificado de genealogía completa |

### 9.4. EstadoConsentimientoEnum

| Valor | Descripción |
|-------|-------------|
| `Otorgado` | Consentimiento otorgado y vigente |
| `Renovado` | Consentimiento renovado |
| `Revocado` | Consentimiento revocado por el propietario |
| `Expirado` | Consentimiento expirado por fecha |
| `Pendiente` | Consentimiento pendiente de otorgamiento |

### 9.5. TipoMarcadorEnum

| Valor | Descripción |
|-------|-------------|
| `STR` | Short Tandem Repeat |
| `SNP` | Single Nucleotide Polymorphism |
| `Microsatelite` | Microsatélite |
| `Indel` | Insertion/Deletion |

### 9.6. NivelEndogamiaEnum

| Valor | Descripción | Umbral |
|-------|-------------|--------|
| `Bajo` | Endogamia baja | < 6.25% |
| `Medio` | Endogamia media | 6.25% - 12.5% |
| `Alto` | Endogamia alta | 12.5% - 25% |
| `Critico` | Endogamia crítica | > 25% |

### 9.7. EstandarISAGEnum

| Valor | Descripción |
|-------|-------------|
| `ISAG2023` | Estándar ISAG 2023 Panel |
| `ISAG2020` | Estándar ISAG 2020 Panel |
| `ISAG2017` | Estándar ISAG 2017 Panel |
| `ISAGCustom` | Estándar ISAG personalizado |

### 9.8. TipoMuestraEnum

| Valor | Descripción |
|-------|-------------|
| `Sangre` | Muestra de sangre |
| `Pelo` | Muestra de pelo con folículo |
| `Saliva` | Muestra de saliva (hisopo bucal) |
| `Tejido` | Muestra de tejido |

### 9.9. ResultadoValidacionEnum

| Valor | Descripción |
|-------|-------------|
| `Concordante` | Resultado concordante con genealogía declarada |
| `Discordante` | Resultado discordante con genealogía declarada |
| `Pendiente` | Resultado pendiente de validación |
| `Invalido` | Resultado inválido por errores técnicos |

### 9.10. NivelPurezaEnum

| Valor | Descripción |
|-------|-------------|
| `Puro` | Pureza de raza confirmada |
| `Cruzado` | Raza cruzada |
| `Desconocido` | Pureza de raza desconocida |
| `EnEvaluacion` | Pureza de raza en evaluación |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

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
    CONSENTIMIENTO_DNA ||--|| CONFIGURACION_UMBRALES : "configurado con"
    LABORATORIO_DNA ||--|| LABORATORIO_CERTIFICADO : "es"
    AUDIT_ENTRY ||--|| FIRMA_HIBRIDA : "firmado con"
    GENEALOGIA ||--o| FHIR_BUNDLE : "exporta como"

    EQUINO {
        uuid id PK
        string did_definitivo UK
    }

    GENEALOGIA {
        uuid id PK
        uuid equino_id FK
        uuid padre_id FK
        uuid madre_id FK
        uuid coeficiente_endogamia_id FK
    }

    PRUEBA_DNA {
        uuid id PK
        uuid genealogia_id FK
        uuid laboratorio_id FK
        string tipo_prueba
        string estado
    }

    CERTIFICADO_DNA {
        uuid id PK
        uuid prueba_id FK
        uuid certificado_pureza_id FK
        string tipo_certificado
    }

    CONSENTIMIENTO_DNA {
        uuid id PK
        uuid equino_id FK
        string estado_consentimiento
        integer version_consentimiento
    }

    LABORATORIO_DNA {
        uuid id PK
        string nombre
        string codigo_certificacion
    }

    MARCADOR_GENETICO {
        uuid id PK
        uuid prueba_id FK
        string tipo_marcador
        string valor_marcador
    }

    COEFICIENTE_ENDOGAMIA {
        uuid id PK
        uuid genealogia_id FK
        decimal coeficiente
        string nivel_endogamia
    }

    RESULTADO_CONCORDANCIA {
        uuid id PK
        uuid prueba_id FK
        decimal porcentaje_concordancia
        string resultado_validacion
    }

    PANEL_ISAG {
        uuid id PK
        string nombre_panel
        string version_panel
    }

    CERTIFICADO_PUREZA {
        uuid id PK
        string raza
        string nivel_pureza
    }

    LABORATORIO_CERTIFICADO {
        uuid id PK
        string nombre
        string codigo_certificacion
        boolean activo
    }

    MUESTRA_DNA {
        uuid id PK
        string codigo_muestra
        string tipo_muestra
        decimal calidad_muestra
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
        string tipo_configuracion
        jsonb umbrales
    }

    FHIR_BUNDLE {
        uuid id PK
        string tipo_recurso
        jsonb contenido_fhir
    }
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → Genealogia** | Asociación | 1..1 | Un equino tiene una genealogía | Siempre |
| **Genealogia → PruebaDNA** | Composición | 0..* | Una genealogía tiene múltiples pruebas de DNA | Audit trail |
| **Genealogia → CertificadoDNA** | Composición | 0..* | Una genealogía tiene múltiples certificados | Audit trail |
| **Genealogia → ConsentimientoDNA** | Composición | 0..* | Una genealogía tiene múltiples consentimientos | Audit trail |
| **Genealogia → CoeficienteEndogamia** | Asociación | 0..1 | Una genealogía tiene un coeficiente de endogamia | Calculado automáticamente |
| **Genealogia → FirmaDigital** | Asociación | 0..1 | Una genealogía puede tener firma digital | Si operación crítica |
| **Genealogia → Justificacion** | Asociación | 0..1 | Una genealogía puede tener justificación | Si operación crítica |
| **Genealogia → AuditEntry** | Asociación | 1..* | Una genealogía tiene entradas de audit | Siempre |
| **PruebaDNA → MarcadorGenetico** | Composición | 0..* | Una prueba tiene múltiples marcadores | Audit trail |
| **PruebaDNA → LaboratorioDNA** | Asociación | 1..1 | Una prueba es procesada por un laboratorio | Siempre |
| **PruebaDNA → PanelISAG** | Asociación | 1..1 | Una prueba cumple un panel ISAG | Siempre |
| **PruebaDNA → ResultadoConcordancia** | Asociación | 0..1 | Una prueba tiene resultado de concordancia | Si validada |
| **PruebaDNA → MuestraDNA** | Asociación | 1..1 | Una prueba contiene una muestra | Siempre |
| **CertificadoDNA → CertificadoPureza** | Asociación | 0..1 | Un certificado puede incluir pureza de raza | Si aplica |
| **CertificadoDNA → FirmaDigital** | Asociación | 1..1 | Un certificado tiene firma digital | Siempre |
| **CertificadoDNA → AuditEntry** | Asociación | 1..1 | Un certificado tiene entrada de audit | Siempre |
| **ConsentimientoDNA → ConfiguracionUmbrales** | Asociación | 0..1 | Un consentimiento tiene configuración de umbrales | Si aplica |
| **LaboratorioDNA → LaboratorioCertificado** | Asociación | 1..1 | Un laboratorio tiene certificación | Siempre |
| **AuditEntry → FirmaHibrida** | Asociación | 1..1 | Un audit entry tiene firma | Siempre |
| **Genealogia → FHIRBundle** | Asociación | 0..* | Una genealogía puede exportarse como bundle FHIR | Si se exporta |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC11-001** | Genealogía sin ciclos | No puede existir ciclo en el árbol genealógico | `GenealogiaSinCiclosSpecification.isSatisfiedBy(genealogia)` | 🔴 Crítica |
| **INV-UC11-002** | Padres únicos | Cada equino tiene un único padre y una única madre biológicos | `padreId != madreId` | 🔴 Crítica |
| **INV-UC11-003** | Existencia de padres | Los padres declarados deben existir en el sistema | `PadresExistentesSpecification.isSatisfiedBy(genealogia)` | 🔴 Crítica |
| **INV-UC11-004** | Nivel de genealogía | Se registra hasta nivel de bisabuelos | `abuelos.count <= 4` | 🟠 Alta |
| **INV-UC11-005** | Coeficiente de endogamia válido | El coeficiente debe estar entre 0 y 1 | `coeficienteEndogamia.valor >= 0 AND coeficienteEndogamia.valor <= 1` | 🔴 Crítica |
| **INV-UC11-006** | Concordancia genética válida | La concordancia debe estar entre 0 y 100 | `resultadoConcordancia.porcentaje >= 0 AND resultadoConcordancia.porcentaje <= 100` | 🔴 Crítica |
| **INV-UC11-007** | Consentimiento vigente para pruebas | Las pruebas de DNA requieren consentimiento explícito vigente | `ConsentimientoVigenteSpecification.isSatisfiedBy(consentimiento)` | 🔴 Crítica |
| **INV-UC11-008** | Laboratorio certificado | Solo laboratorios certificados pueden procesar muestras | `LaboratorioCertificadoSpecification.isSatisfiedBy(laboratorio)` | 🔴 Crítica |
| **INV-UC11-009** | Panel ISAG válido | Los resultados deben cumplir estándares ISAG 2023 | `PanelISAGSpecification.isSatisfiedBy(panel)` | 🔴 Crítica |
| **INV-UC11-010** | Audit trail completo | Todas las operaciones están registradas | `auditEntries.length >= operacionesRealizadas` | 🔴 Crítica |
| **INV-UC11-011** | Eventos sellados | Todos los eventos están firmados con PQC | `auditEntries.all(a => a.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC11-012** | Tenant isolation | La genealogía está aislada por tenant | `genealogias.all(g => g.tenantId == genealogia.tenantId)` | 🔴 Crítica |
| **INV-UC11-013** | Equino válido | El equino asociado existe y está activo | `equinoId != null AND equino.estado == Activo` | 🔴 Crítica |
| **INV-UC11-014** | Pruebas de DNA inmutables | Las pruebas de DNA no pueden modificarse una vez certificadas | `pruebasDNA.all(p => p.estado != 'Certificada' OR p.modificaciones.count == 0)` | 🔴 Crítica |
| **INV-UC11-015** | Certificados inmutables | Los certificados de DNA no pueden modificarse una vez emitidos | `certificadosDNA.all(c => c.modificaciones.count == 0)` | 🔴 Crítica |
| **INV-UC11-016** | Consentimientos versionados | Cada consentimiento tiene versión y trazabilidad | `consentimientosDNA.all(c => c.version > 0)` | 🔴 Crítica |
| **INV-UC11-017** | Datos genéticos cifrados | Los datos genéticos sensibles están cifrados con AES-256-GCM | `pruebasDNA.all(p => p.datosGeneticos.cifrado == true)` | 🔴 Crítica |
| **INV-UC11-018** | Sincronización eventual | La sincronización con sistemas externos debe completarse en < 5s | `sincronizacion.duracion < 5000ms` | 🟠 Alta |
| **INV-UC11-019** | Retención mínima de historial | El historial de pruebas y certificados debe conservarse por al menos 20 años | `historial.retencion >= 20 años` | 🔴 Crítica |
| **INV-UC11-020** | Pureza de raza validada | La certificación de pureza requiere validación con reglas WAHO | `PurezaRazaWAHOSpecification.isSatisfiedBy(certificado)` | 🟠 Alta |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc11.ts
class InvarianteUC11 {
  // INV-UC11-001: Genealogía sin ciclos
  public static asegurarGenealogiaSinCiclos(genealogia: Genealogia): void {
    const especificacion = new GenealogiaSinCiclosSpecification();
    if (!especificacion.isSatisfiedBy(genealogia)) {
      throw new InvarianteVioladoError('Genealogía contiene ciclos');
    }
  }

  // INV-UC11-002: Padres únicos
  public static asegurarPadresUnicos(genealogia: Genealogia): void {
    if (genealogia.padreId === genealogia.madreId) {
      throw new InvarianteVioladoError('Padre y madre no pueden ser el mismo equino');
    }
  }

  // INV-UC11-003: Existencia de padres
  public static asegurarExistenciaPadres(genealogia: Genealogia, equinosExistentes: Equino[]): void {
    const especificacion = new PadresExistentesSpecification(equinosExistentes);
    if (!especificacion.isSatisfiedBy(genealogia)) {
      throw new InvarianteVioladoError('Padres declarados no existen en el sistema');
    }
  }

  // INV-UC11-004: Nivel de genealogía
  public static asegurarNivelGenealogia(genealogia: Genealogia): void {
    const abuelos = [
      genealogia.abueloPaternoId,
      genealogia.abuelaPaternaId,
      genealogia.abueloMaternoId,
      genealogia.abuelaMaternaId
    ].filter(id => id !== null);
    
    if (abuelos.length > 4) {
      throw new InvarianteVioladoError('Genealogía excede nivel de bisabuelos');
    }
  }

  // INV-UC11-005: Coeficiente de endogamia válido
  public static asegurarCoeficienteEndogamiaValido(coeficiente: CoeficienteEndogamia): void {
    if (coeficiente.valor < 0 || coeficiente.valor > 1) {
      throw new InvarianteVioladoError(`Coeficiente de endogamia inválido: ${coeficiente.valor}`);
    }
  }

  // INV-UC11-006: Concordancia genética válida
  public static asegurarConcordanciaValida(resultado: ResultadoConcordancia): void {
    if (resultado.porcentajeConcordancia < 0 || resultado.porcentajeConcordancia > 100) {
      throw new InvarianteVioladoError(`Concordancia genética inválida: ${resultado.porcentajeConcordancia}%`);
    }
  }

  // INV-UC11-007: Consentimiento vigente para pruebas
  public static asegurarConsentimientoVigente(consentimiento: ConsentimientoDNA): void {
    const especificacion = new ConsentimientoVigenteSpecification();
    if (!especificacion.isSatisfiedBy(consentimiento)) {
      throw new InvarianteVioladoError('Consentimiento no vigente para prueba de DNA');
    }
  }

  // INV-UC11-008: Laboratorio certificado
  public static asegurarLaboratorioCertificado(laboratorio: LaboratorioDNA): void {
    if (!laboratorio.esCertificado()) {
      throw new InvarianteVioladoError('Laboratorio no certificado para procesar muestras de DNA');
    }
  }

  // INV-UC11-009: Panel ISAG válido
  public static asegurarPanelISAGValido(panel: PanelISAG): void {
    if (!panel.esValidoISAG()) {
      throw new InvarianteVioladoError('Panel ISAG no válido');
    }
  }

  // INV-UC11-010: Audit trail completo
  public static asegurarAuditTrailCompleto(auditEntries: AuditEntry[], operacionesRealizadas: number): void {
    if (auditEntries.length < operacionesRealizadas) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }

  // INV-UC11-011: Eventos sellados
  public static asegurarEventosSellados(auditEntries: AuditEntry[]): void {
    const sinFirmar = auditEntries.filter(a => !a.firmaPQC.valida());
    if (sinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }

  // INV-UC11-012: Tenant isolation
  public static asegurarTenantIsolation(genealogia: Genealogia, tenantId: UUID): void {
    if (genealogia.tenantId !== tenantId) {
      throw new InvarianteVioladoError('Genealogía debe pertenecer al mismo tenant');
    }
  }

  // INV-UC11-013: Equino válido
  public static asegurarEquinoValido(equinoId: UUID, equino: Equino): void {
    if (!equino || equino.estado !== 'Activo') {
      throw new InvarianteVioladoError('Equino debe existir y estar activo');
    }
  }

  // INV-UC11-014: Pruebas de DNA inmutables
  public static asegurarPruebasDNAInmutables(pruebas: PruebaDNA[]): void {
    const modificadas = pruebas.filter(p => p.estado === 'Certificada' && p.modificaciones.count > 0);
    if (modificadas.length > 0) {
      throw new InvarianteVioladoError('Pruebas de DNA certificadas no pueden modificarse');
    }
  }

  // INV-UC11-015: Certificados inmutables
  public static asegurarCertificadosInmutables(certificados: CertificadoDNA[]): void {
    const modificados = certificados.filter(c => c.modificaciones.count > 0);
    if (modificados.length > 0) {
      throw new InvarianteVioladoError('Certificados de DNA no pueden modificarse');
    }
  }

  // INV-UC11-016: Consentimientos versionados
  public static asegurarConsentimientosVersionados(consentimientos: ConsentimientoDNA[]): void {
    const sinVersion = consentimientos.filter(c => c.version <= 0);
    if (sinVersion.length > 0) {
      throw new InvarianteVioladoError('Consentimientos deben tener versión > 0');
    }
  }

  // INV-UC11-017: Datos genéticos cifrados
  public static asegurarDatosGeneticosCifrados(pruebas: PruebaDNA[]): void {
    const sinCifrar = pruebas.filter(p => !p.datosGeneticos.cifrado);
    if (sinCifrar.length > 0) {
      throw new InvarianteVioladoError('Datos genéticos deben estar cifrados con AES-256-GCM');
    }
  }

  // INV-UC11-018: Sincronización eventual
  public static asegurarSincronizacionEventual(duracion: number): void {
    if (duracion >= 5000) {
      throw new InvarianteVioladoError('Sincronización debe completarse en < 5 segundos');
    }
  }

  // INV-UC11-019: Retención mínima de historial
  public static asegurarRetencionMinima(historial: PruebaDNA[]): void {
    if (historial.length > 0) {
      const antiguedad = Date.now() - historial[0].createdAt.getTime();
      const veinteAniosEnMs = 20 * 365 * 24 * 60 * 60 * 1000;
      if (antiguedad < veinteAniosEnMs) {
        throw new InvarianteVioladoError('Historial debe conservarse por al menos 20 años');
      }
    }
  }

  // INV-UC11-020: Pureza de raza validada
  public static asegurarPurezaRazaValidada(certificado: CertificadoDNA): void {
    const especificacion = new PurezaRazaWAHOSpecification();
    if (!especificacion.isSatisfiedBy(certificado)) {
      throw new InvarianteVioladoError('Certificado de pureza no validado con reglas WAHO');
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC11

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-11-001** | Genealogía sin ciclos: un equino no puede ser su propio ancestro. | `GenealogiaSinCiclosSpecification` |
| **BR-UMA-11-002** | Padres únicos: cada equino tiene un único padre y una única madre biológicos. | `InvarianteUC11.asegurarPadresUnicos()` |
| **BR-UMA-11-003** | Existencia de padres: los padres declarados deben existir en el sistema. | `PadresExistentesSpecification` |
| **BR-UMA-11-004** | Nivel de genealogía: se registra hasta nivel de bisabuelos. | `InvarianteUC11.asegurarNivelGenealogia()` |
| **BR-UMA-11-005** | Actualización con justificación: cambios en genealogía requieren justificación. | `Justificacion` VO |
| **BR-UMA-11-006** | Solicitud formal de DNA: toda prueba requiere orden formal. | `PruebaDNA` entity |
| **BR-UMA-11-007** | Firma digital del Veterinario: toma de muestra requiere firma. | `FirmaDigital` VO |
| **BR-UMA-11-008** | Laboratorio certificado: solo laboratorios autorizados procesan muestras. | `LaboratorioCertificado` VO |
| **BR-UMA-11-009** | Estándares ISAG: resultados deben cumplir panel ISAG 2023. | `PanelISAG` VO |
| **BR-UMA-11-010** | Concordancia mínima: parentesco requiere >= 95% concordancia. | `ConcordanciaMinimaSpecification` |
| **BR-UMA-11-011** | Validación de parentesco: comparación de marcadores genéticos. | `ResultadoConcordancia` VO |
| **BR-UMA-11-012** | Alerta de inconsistencia: concordancia < 95% genera alerta. | `InconsistenciaDetectada` event |
| **BR-UMA-11-013** | Cálculo de endogamia: algoritmo de Wright automático. | `AlgoritmoWright` VO |
| **BR-UMA-11-014** | Umbral de endogamia: alerta automática si coeficiente > 6.25%. | `UmbralEndogamiaSpecification` |
| **BR-UMA-11-015** | Certificación inmutable: certificados sellados con PQC + LTV. | `CertificadoDNA` entity |
| **BR-UMA-11-016** | Validación WAHO: genealogía debe cumplir reglas de stud book. | `PurezaRazaWAHOSpecification` |
| **BR-UMA-11-017** | Consulta auditada: toda consulta de certificado se registra. | `AuditEntry` VO |
| **BR-UMA-11-018** | Historial inmutable: pruebas de DNA no pueden modificarse. | `PruebaDNA` entity |
| **BR-UMA-11-019** | Exportación estándar: documentación en PDF, JSON, HL7 FHIR. | `FHIRBundle` VO |
| **BR-UMA-11-020** | Consulta de historial: acceso completo a pruebas de DNA. | `PruebaDNA` entity |
| **BR-UMA-11-021** | Pureza de raza: certificación basada en genealogía + DNA. | `CertificadoPureza` VO |
| **BR-UMA-11-022** | Reglas WAHO: validación según stud book oficial. | `PurezaRazaWAHOSpecification` |
| **BR-UMA-11-023** | Consentimiento explícito: obligatorio para pruebas de DNA (GDPR Art. 9). | `ConsentimientoDNA` entity |
| **BR-UMA-11-024** | Versionado de consentimiento: cada consentimiento tiene versión. | `ConsentimientoDNA` entity |
| **BR-UMA-11-025** | Sincronización eventual con UMA-15/17: < 5 segundos. | `SincronizacionEventual` |
| **BR-UMA-11-026** | Fallback de sincronización: buffer + retry + reconciliación. | `FallbackManager` |
| **BR-UMA-11-027** | Cifrado de datos genéticos: AES-256-GCM obligatorio. | `GestorDatosGeneticos` |
| **BR-UMA-11-028** | Retención mínima de historial: 20 años para datos genéticos. | `InvarianteUC11.asegurarRetencionMinima()` |
| **BR-UMA-11-029** | Notificación a SENASA: certificaciones oficiales se notifican. | `SENASANotifier` |
| **BR-UMA-11-030** | Interoperabilidad HL7 FHIR: soporte para MolecularSequence. | `FHIRBundle` VO |

### 12.2. Reglas Específicas de UC11

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC11-001** | Gestión de genealogía jerárquica | `Genealogia` entity |
| **BR-UC11-002** | Prevención de ciclos en genealogía | `GenealogiaSinCiclosSpecification` |
| **BR-UC11-003** | Cálculo de endogamia con algoritmo de Wright | `AlgoritmoWright` VO |
| **BR-UC11-004** | Validación de parentesco con marcadores ISAG | `PanelISAG` VO |
| **BR-UC11-005** | Certificación de pureza de raza con reglas WAHO | `PurezaRazaWAHOSpecification` |
| **BR-UC11-006** | Consentimiento explícito versionado para DNA | `ConsentimientoDNA` entity |
| **BR-UC11-007** | Cifrado de datos genéticos con AES-256-GCM | `GestorDatosGeneticos` |
| **BR-UC11-008** | Integración con laboratorios certificados ISAG | `LaboratorioCertificado` VO |
| **BR-UC11-009** | Validación de resultados con estándares ISAG | `PanelISAG` VO |
| **BR-UC11-010** | Alertas de endogamia con umbrales configurables | `UmbralEndogamiaSpecification` |
| **BR-UC11-011** | Alertas de inconsistencia de parentesco | `InconsistenciaDetectada` event |
| **BR-UC11-012** | Sincronización eventual con UMA-06/15/17 | `SincronizadorUMA06`, `SincronizadorUMA15`, `SincronizadorUMA17` |
| **BR-UC11-013** | Notificación a SENASA de certificaciones | `SENASANotifier` |
| **BR-UC11-014** | Validación con WAHO Stud Book | `WAHOValidator` |
| **BR-UC11-015** | Exportación en HL7 FHIR Genomics | `FHIRConverter` |
| **BR-UC11-016** | Fallback asíncrono para integraciones externas | `FallbackManager` |
| **BR-UC11-017** | Reconciliación periódica con sistemas externos | `ReconciliationService` |
| **BR-UC11-018** | Prevención de fraude con auditoría criptográfica | `AuditEntry` con `FirmaHibrida` |
| **BR-UC11-019** | Preservación de historial inmutable | `PruebaDNA`, `CertificadoDNA`, `ConsentimientoDNA` append-only |
| **BR-UC11-020** | Cumplimiento GDPR Art. 9 | `ConsentimientoDNA` + cifrado + access control |
| **BR-UC11-021** | Cumplimiento WAHO Stud Book Rules | `PurezaRazaWAHOSpecification` |
| **BR-UC11-022** | Cumplimiento ISAG 2023 Panel | `PanelISAG` VO |
| **BR-UC11-023** | Cumplimiento SENASA Res. 211/2019 | `SENASANotifier` |
| **BR-UC11-024** | Cumplimiento Ley 14.346 | Trazabilidad histórica |
| **BR-UC11-025** | Cumplimiento HL7 FHIR R4 Genomics | `FHIRBundle` VO |
| **BR-UC11-026** | Cumplimiento GDPR Art. 7 | Consentimiento explícito |
| **BR-UC11-027** | Cumplimiento GDPR Art. 16 | Flujo de corrección de genealogía |
| **BR-UC11-028** | Cumplimiento GDPR Art. 17 | Crypto-shredding de datos genéticos |
| **BR-UC11-029** | Cumplimiento GDPR Art. 20 | Exportación en HL7 FHIR Genomics |
| **BR-UC11-030** | Prevención de endogamia con umbrales | `UmbralEndogamiaSpecification` |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc11.ts
class ReglasNegocioUC11 {
  // BR-UC11-001: Gestión de genealogía jerárquica
  public static async registrarGenealogia(
    equinoId: UUID,
    padreId: UUID | null,
    madreId: UUID | null,
    abuelos: UUID[],
    actor: ActorContext,
    genealogiaRepository: GenealogiaRepository
  ): Promise<Result<Genealogia, Error>> {
    // Validar invariantes
    InvarianteUC11.asegurarEquinoValido(equinoId, await equinoRepository.findEquinoById(equinoId));
    InvarianteUC11.asegurarPadresUnicos({ padreId, madreId });
    InvarianteUC11.asegurarExistenciaPadres({ padreId, madreId, abuelos }, await equinoRepository.findEquinosByIds([padreId, madreId, ...abuelos]));
    InvarianteUC11.asegurarNivelGenealogia({ abuelos });
    
    // Crear genealogía
    const genealogia = Genealogia.crear(equinoId, padreId, madreId, abuelos, actor);
    if (genealogia.isFailure) return Result.fail(genealogia.error);
    
    await genealogiaRepository.save(genealogia.value);
    
    return Result.ok(genealogia.value);
  }

  // BR-UC11-003: Cálculo de endogamia con algoritmo de Wright
  public static async calcularCoeficienteEndogamia(
    genealogia: Genealogia,
    algoritmoWright: AlgoritmoWright
  ): Promise<Result<CoeficienteEndogamia, Error>> {
    const coeficiente = algoritmoWright.calcular(genealogia);
    if (coeficiente.isFailure) return Result.fail(coeficiente.error);
    
    InvarianteUC11.asegurarCoeficienteEndogamiaValido(coeficiente.value);
    
    return Result.ok(coeficiente.value);
  }

  // BR-UC11-010: Concordancia mínima para validación de parentesco
  public static async validarParentesco(
    prueba: PruebaDNA,
    resultado: ResultadoConcordancia,
    umbralMinimo: decimal = 95
  ): Promise<Result<PruebaDNA, Error>> {
    const especificacion = new ConcordanciaMinimaSpecification(umbralMinimo);
    if (!especificacion.isSatisfiedBy(resultado)) {
      return Result.fail(new ConcordanciaInsuficienteError(resultado.porcentajeConcordancia, umbralMinimo));
    }
    
    prueba.validarResultado(resultado);
    
    return Result.ok(prueba);
  }

  // BR-UC11-014: Umbral de endogamia para alertas
  public static async detectarEndogamiaAlta(
    genealogia: Genealogia,
    coeficiente: CoeficienteEndogamia,
    umbralAlerta: decimal = 6.25,
    umbralCritico: decimal = 25
  ): Promise<Result<AlertaEndogamia, Error>> {
    const especificacion = new UmbralEndogamiaSpecification(umbralAlerta, umbralCritico);
    if (!especificacion.esAlto(coeficiente)) {
      return Result.fail(new EndogamiaNoAltaError(coeficiente.valor));
    }
    
    const alerta = AlertaEndogamia.crear(genealogia.id, coeficiente, especificacion.getNivel(coeficiente));
    if (alerta.isFailure) return Result.fail(alerta.error);
    
    return Result.ok(alerta.value);
  }

  // BR-UC11-023: Consentimiento explícito para pruebas de DNA (GDPR Art. 9)
  public static async otorgarConsentimiento(
    equinoId: UUID,
    propietarioDID: DID,
    textoConsentimiento: string,
    fechaExpiracion: DateTime,
    consentimientoRepository: ConsentimientoRepository
  ): Promise<Result<ConsentimientoDNA, Error>> {
    // Validar consentimiento
    if (textoConsentimiento.length < 50) {
      return Result.fail(new ConsentimientoInvalidoError('Texto de consentimiento debe tener al menos 50 caracteres'));
    }
    
    const consentimiento = ConsentimientoDNA.crear(equinoId, propietarioDID, textoConsentimiento, new Date(), fechaExpiracion);
    if (consentimiento.isFailure) return Result.fail(consentimiento.error);
    
    await consentimientoRepository.save(consentimiento.value);
    
    return Result.ok(consentimiento.value);
  }

  // BR-UC11-027: Cifrado de datos genéticos con AES-256-GCM
  public static async cifrarDatosGeneticos(
    datosGeneticos: any,
    gestorDatosGeneticos: GestorDatosGeneticos
  ): Promise<Result<any, Error>> {
    const datosCifrados = await gestorDatosGeneticos.cifrar(datosGeneticos);
    if (datosCifrados.isFailure) return Result.fail(datosCifrados.error);
    
    return Result.ok(datosCifrados.value);
  }

  // BR-UC11-025: Sincronización eventual con UMA-15/17
  public static async sincronizarConUMA15(
    genealogia: Genealogia,
    uma15Integration: UMA15Integration
  ): Promise<Result<void, Error>> {
    try {
      await uma15Integration.sincronizarGenealogia(genealogia);
    } catch (error) {
      // Fallback asíncrono
      return Result.fail(error);
    }
    
    return Result.ok(undefined);
  }

  // BR-UC11-026: Fallback de sincronización
  public static async handleFallbackSincronizacion(
    genealogia: Genealogia,
    fallbackManager: FallbackManager
  ): Promise<Result<void, Error>> {
    await fallbackManager.handleGenealogiaFallback(genealogia);
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Registro Completo de Genealogía con Validación Exitosa

```typescript
// ejemplo-1-registro-genealogia.ts
import { Genealogia } from '../domain/entities/genealogia.entity';
import { CoeficienteEndogamia } from '../domain/value-objects/coeficiente-endogamia.vo';
import { ResultadoConcordancia } from '../domain/value-objects/resultado-concordancia.vo';
import { PanelISAG } from '../domain/value-objects/panel-isag.vo';
import { TipoPruebaEnum } from '../domain/value-objects/tipo-prueba.enum';

async function ejemploRegistroGenealogia() {
  // 1. Crear coeficiente de endogamia
  const coeficiente = CoeficienteEndogamia.crear(0.0625, 'Medio', 'Wright', new Date());
  if (coeficiente.isFailure) {
    console.error('Error:', coeficiente.error.message);
    return;
  }

  // 2. Crear panel ISAG
  const panel = PanelISAG.crear('ISAG 2023 Equine Parentage', '2023.1', ['marker1', 'marker2', 'marker3'], 'ISAG2023');
  if (panel.isFailure) {
    console.error('Error:', panel.error.message);
    return;
  }

  // 3. Crear genealogía
  const genealogia = Genealogia.crear(
    'equino-uuid-123',
    'padre-uuid-456',
    'madre-uuid-789',
    ['abuelo-p-uuid', 'abuela-p-uuid', 'abuelo-m-uuid', 'abuela-m-uuid'],
    coeficiente.value,
    actor
  );

  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 4. Registrar genealogía
  const resultado = await genealogiaRepository.save(genealogia.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Genealogía registrada exitosamente:', genealogia.value.id);
  console.log('Coeficiente de endogamia:', genealogia.value.coeficienteEndogamia.valor);
  console.log('Nivel de endogamia:', genealogia.value.coeficienteEndogamia.nivelEndogamia);
}
```

---

### 13.2. Ejemplo 2: Solicitud de Prueba de DNA con Consentimiento

```typescript
// ejemplo-2-solicitud-prueba-dna.ts
import { PruebaDNA } from '../domain/entities/prueba-dna.entity';
import { ConsentimientoDNA } from '../domain/entities/consentimiento-dna.entity';
import { MuestraDNA } from '../domain/value-objects/muestra-dna.vo';
import { LaboratorioDNA } from '../domain/entities/laboratorio-dna.entity';
import { TipoPruebaEnum } from '../domain/value-objects/tipo-prueba.enum';

async function ejemploSolicitudPruebaDNA() {
  // 1. Crear consentimiento
  const consentimiento = ConsentimientoDNA.crear(
    'equino-uuid-123',
    'did:hayate:prop-789',
    'Yo, [nombre del propietario], otorgo mi consentimiento explícito para realizar pruebas de DNA en mi equino [nombre del equino] con el fin de verificar su genealogía y pureza de raza. Entiendo que los datos genéticos serán tratados de forma confidencial y cifrada según GDPR Art. 9.',
    new Date(),
    new Date(Date.now() + 365 * 24 * 60 * 60 * 1000) // 1 año
  );
  if (consentimiento.isFailure) {
    console.error('Error:', consentimiento.error.message);
    return;
  }

  // 2. Crear muestra de DNA
  const muestra = MuestraDNA.crear(
    'MUESTRA-2026-001',
    'Sangre',
    5.0,
    'ml',
    new Date(),
    95.5,
    'did:hayate:vet-789'
  );
  if (muestra.isFailure) {
    console.error('Error:', muestra.error.message);
    return;
  }

  // 3. Crear laboratorio
  const laboratorio = LaboratorioDNA.crear(
    'Laboratorio Genética Equina SA',
    'LAB-ISAG-2023-001',
    laboratorioCertificado,
    'Argentina',
    'contacto@labgenetica.com'
  );
  if (laboratorio.isFailure) {
    console.error('Error:', laboratorio.error.message);
    return;
  }

  // 4. Crear prueba de DNA
  const prueba = PruebaDNA.crear(
    'genealogia-uuid-123',
    laboratorio.value.id,
    TipoPruebaEnum.Parentesco,
    muestra.value,
    panelISAG,
    'did:hayate:vet-789',
    new Date()
  );
  if (prueba.isFailure) {
    console.error('Error:', prueba.error.message);
    return;
  }

  // 5. Registrar prueba
  const resultado = await pruebaDNARepository.save(prueba.value);
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Prueba de DNA solicitada exitosamente:', prueba.value.id);
  console.log('Laboratorio:', laboratorio.value.nombre);
  console.log('Consentimiento versión:', consentimiento.value.versionConsentimiento);
}
```

---

### 13.3. Ejemplo 3: Cálculo de Coeficiente de Endogamia con Algoritmo de Wright

```typescript
// ejemplo-3-calculo-endogamia.ts
import { AlgoritmoWright } from '../domain/value-objects/algoritmo-wright.vo';
import { Genealogia } from '../domain/entities/genealogia.entity';

async function ejemploCalculoEndogamia() {
  // 1. Crear algoritmo de Wright
  const algoritmo = AlgoritmoWright.crear(
    'Wright Coefficient of Inbreeding',
    '1.0',
    {
      metodo: 'path_coefficient',
      precision: 0.0001,
      max_generaciones: 10
    },
    0.0001
  );
  if (algoritmo.isFailure) {
    console.error('Error:', algoritmo.error.message);
    return;
  }

  // 2. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 3. Calcular coeficiente de endogamia
  const coeficiente = algoritmo.value.calcular(genealogia.value);
  if (coeficiente.isFailure) {
    console.error('Error:', coefente.error.message);
    return;
  }

  console.log('Coeficiente de endogamia calculado:', coeficiente.value.valor);
  console.log('Nivel de endogamia:', coeficiente.value.nivelEndogamia);
  console.log('Algoritmo utilizado:', coeficiente.value.algoritmoCalculo);
}
```

---

### 13.4. Ejemplo 4: Validación de Parentesco con Marcadores ISAG

```typescript
// ejemplo-4-validacion-parentesco.ts
import { ResultadoConcordancia } from '../domain/value-objects/resultado-concordancia.vo';
import { PruebaDNA } from '../domain/entities/prueba-dna.entity';
import { ConcordanciaMinimaSpecification } from '../domain/specifications/concordancia-minima.specification';

async function ejemploValidacionParentesco() {
  // 1. Cargar prueba de DNA
  const prueba = await PruebaDNA.load('prueba-uuid', pruebaDNARepository);
  if (prueba.isFailure) {
    console.error('Error:', prueba.error.message);
    return;
  }

  // 2. Crear resultado de concordancia
  const resultado = ResultadoConcordancia.crear(
    99.8,
    'Concordante',
    150,
    new Date()
  );
  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  // 3. Validar con especificación de concordancia mínima
  const especificacion = new ConcordanciaMinimaSpecification(95);
  if (!especificacion.isSatisfiedBy(resultado.value)) {
    console.error('Error: Concordancia insuficiente');
    return;
  }

  // 4. Validar resultado en prueba
  const validacion = prueba.value.validarResultado(resultado.value);
  if (validacion.isFailure) {
    console.error('Error:', validacion.error.message);
    return;
  }

  console.log('Parentesco validado exitosamente');
  console.log('Concordancia genética:', resultado.value.porcentajeConcordancia + '%');
  console.log('Marcadores comparados:', resultado.value.marcadoresComparados);
}
```

---

### 13.5. Ejemplo 5: Certificación de Pureza de Raza con WAHO

```typescript
// ejemplo-5-certificacion-pureza.ts
import { CertificadoPureza } from '../domain/value-objects/certificado-pureza.vo';
import { CertificadoDNA } from '../domain/entities/certificado-dna.entity';
import { PurezaRazaWAHOSpecification } from '../domain/specifications/pureza-raza-waho.specification';

async function ejemploCertificacionPureza() {
  // 1. Crear certificado de pureza
  const certificadoPureza = CertificadoPureza.crear(
    'Purasangre Inglés',
    'Puro',
    ['WAHO-001', 'WAHO-002', 'WAHO-003'],
    new Date()
  );
  if (certificadoPureza.isFailure) {
    console.error('Error:', certificadoPureza.error.message);
    return;
  }

  // 2. Validar con especificación de pureza WAHO
  const especificacion = new PurezaRazaWAHOSpecification();
  if (!especificacion.isSatisfiedBy(certificadoPureza.value)) {
    console.error('Error: No cumple reglas WAHO');
    return;
  }

  // 3. Crear certificado de DNA
  const certificado = CertificadoDNA.crear(
    'prueba-uuid-123',
    certificadoPureza.value,
    TipoCertificadoEnum.PurezaRaza,
    firmaDigital,
    auditEntry
  );
  if (certificado.isFailure) {
    console.error('Error:', certificado.error.message);
    return;
  }

  // 4. Emitir certificado
  const emision = certificado.value.emitir();
  if (emision.isFailure) {
    console.error('Error:', emision.error.message);
    return;
  }

  console.log('Certificado de pureza de raza emitido exitosamente');
  console.log('Raza:', certificadoPureza.value.raza);
  console.log('Nivel de pureza:', certificadoPureza.value.nivelPureza);
}
```

---

### 13.6. Ejemplo 6: Fallback a Laboratorio Alternativo cuando Laboratorio Principal no está Disponible

```typescript
// ejemplo-6-fallback-laboratorio.ts
import { FallbackManager } from '../application/services/fallback-manager.service';

async function ejemploFallbackLaboratorio() {
  // 1. Cargar prueba de DNA
  const prueba = await PruebaDNA.load('prueba-uuid', pruebaDNARepository);
  if (prueba.isFailure) {
    console.error('Error:', prueba.error.message);
    return;
  }

  // 2. Intentar enviar muestra a laboratorio principal
  try {
    await laboratorioIntegration.enviarMuestra(prueba.value);
  } catch (error) {
    console.warn('Laboratorio principal no disponible, activando fallback');

    // 3. Fallback a laboratorio alternativo
    const fallbackMgr = container.get<FallbackManager>('FallbackManager');
    const resultado = await fallbackMgr.handleLaboratorioFallback(prueba.value);

    if (resultado.isFailure) {
      console.error('Error en fallback:', resultado.error.message);
      return;
    }

    console.log('Muestra bufferizada para envío a laboratorio alternativo');
  }
}
```

---

### 13.7. Ejemplo 7: Exportación de Documentación en HL7 FHIR Genomics

```typescript
// ejemplo-7-exportacion-fhir.ts
import { ExportadorDocumentacion } from '../application/services/exportador-documentacion.service';
import { FormatoExportacionEnum } from '../domain/value-objects/formato-exportacion.enum';

async function ejemploExportacionFHIR() {
  // 1. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 2. Exportar documentación
  const exportador = container.get<ExportadorDocumentacion>('ExportadorDocumentacion');
  const resultado = await exportador.exportar(
    genealogia.value,
    FormatoExportacionEnum.HL7_FHIR_GENOMICS,
    null // Rango de fechas (null = toda la documentación)
  );

  if (resultado.isFailure) {
    console.error('Error:', resultado.error.message);
    return;
  }

  console.log('Documentación exportada exitosamente en formato HL7 FHIR Genomics');
  console.log('Bundle FHIR:', resultado.value.contenidoFHIR);
}
```

---

### 13.8. Ejemplo 8: Integración Bidireccional con UMA-06, UMA-15, UMA-17, WAHO, ISAG, SENASA

```typescript
// ejemplo-8-integracion-multiple.ts
import { UMA06Integration } from '../application/services/uma06-integration.service';
import { UMA15Integration } from '../application/services/uma15-integration.service';
import { UMA17Integration } from '../application/services/uma17-integration.service';
import { WAHOValidator } from '../application/services/waho-validator.service';
import { ISAGValidator } from '../application/services/isag-validator.service';
import { SENASANotifier } from '../application/services/senasa-notifier.service';

async function ejemploIntegracionMultiple() {
  // 1. Cargar genealogía
  const genealogia = await Genealogia.load('genealogia-uuid', genealogiaRepository);
  if (genealogia.isFailure) {
    console.error('Error:', genealogia.error.message);
    return;
  }

  // 2. Integración con UMA-06 (registro de nacimiento)
  const uma06Int = container.get<UMA06Integration>('UMA06Integration');
  await uma06Int.sincronizarNacimiento(genealogia.value);

  // 3. Integración con UMA-15 (perfil integral)
  const uma15Int = container.get<UMA15Integration>('UMA15Integration');
  await uma15Int.sincronizarGenealogia(genealogia.value);

  // 4. Integración con UMA-17 (pasaporte de vida)
  const uma17Int = container.get<UMA17Integration>('UMA17Integration');
  await uma17Int.sincronizarCertificados(genealogia.value);

  // 5. Validación con WAHO Stud Book
  const wahoValidator = container.get<WAHOValidator>('WAHOValidator');
  await wahoValidator.validarGenealogia(genealogia.value);

  // 6. Validación con ISAG
  const isagValidator = container.get<ISAGValidator>('ISAGValidator');
  await isagValidator.validarPruebasDNA(genealogia.value.pruebasDNA);

  // 7. Notificación a SENASA
  const senasaNotifier = container.get<SENASANotifier>('SENASANotifier');
  await senasaNotifier.notificarCertificaciones(genealogia.value.certificadosDNA);

  // 8. Emitir eventos
  genealogia.value.addEvent(new GenealogiaRegistrada({
    genealogiaId: genealogia.value.id,
    equinoId: genealogia.value.equinoId,
    timestamp: new Date(),
  }));

  await genealogiaRepository.save(genealogia.value);

  console.log('Integración múltiple completada exitosamente');
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 6 entidades, 14 VOs, 10 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de prueba DNA, certificado, consentimiento |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 8+ entidades, 16+ VOs, 12+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 6 | 8+ | Agregar GestorUmbrales, GestorLaboratorios |
| **Value Objects** | 14 | 16+ | Agregar ConfiguracionAlerta, UmbralDinamico |
| **Enumeraciones** | 10 | 12+ | Agregar TipoAnomaliaEnum, TipoTendenciaEnum |
| **Relaciones** | 20 | 28+ | Agregar relaciones con otros UCs |
| **Invariantes** | 20 | 28+ | Agregar invariantes específicas |
| **Domain Events** | 8 | 12+ | Agregar todos los eventos del EPIC |

### 14.3. Criterios de Evolución

El modelo evoluciona cuando:

1. **Nuevos requisitos** del UC lo requieren.
2. **Diagramas de estados** revelan nuevas entidades.
3. **Diagramas de robustez** identifican nuevos boundaries.
4. **Diagramas de secuencia** muestran nuevas interacciones.
5. **Modelo de datos** requiere normalización adicional.

---

## 15. Consideraciones de Persistencia

### 15.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Genealogia aggregate con event sourcing.
- **Query Side**: Read models optimizados para queries.
- **Event Store**: KIZUSHI WORM con PQC + LTV.

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Genealogia** | `uma.genealogias` | Aggregate root table |
| **PruebaDNA** | `uma.pruebas_dna` | Entity table |
| **CertificadoDNA** | `uma.certificados_dna` | Entity table |
| **ConsentimientoDNA** | `uma.consentimientos_dna` | Entity table |
| **LaboratorioDNA** | `uma.laboratorios_dna` | Entity table |
| **MarcadorGenetico** | `uma.marcadores_geneticos` | Entity table |
| **CoeficienteEndogamia** | `uma.coeficientes_endogamia` | Value object table |
| **ResultadoConcordancia** | `uma.resultados_concordancia` | Value object table |
| **PanelISAG** | `uma.paneles_isag` | Value object table |
| **CertificadoPureza** | `uma.certificados_pureza` | Value object table |
| **LaboratorioCertificado** | `uma.laboratorios_certificados` | Value object table |
| **MuestraDNA** | `uma.muestras_dna` | Value object table |
| **FirmaDigital** | `uma.firmas_digitales` | Value object table |
| **Justificacion** | `uma.justificaciones` | Value object table (cifrado) |
| **AuditEntry** | `uma.audit_entries` | Value object table (append-only) |
| **FirmaHibrida** | Embedded en `audit_entries.firma_pqc` | Value object column |
| **ConfiguracionUmbrales** | `uma.configuraciones_umbrales` | Value object table |
| **FHIRBundle** | `uma.fhir_bundles` | Value object table |

### 15.3. Optimizaciones de Performance

| Optimización | Impacto | Implementación |
|--------------|---------|----------------|
| **Connection pooling** | -50% overhead | PgBouncer con 20 conexiones |
| **Prepared statements** | -20% latencia | Queries parametrizadas |
| **Index optimization** | -80% query time | Índices B-Tree en genealogia_id, equino_id, prueba_id |
| **Batch inserts** | -40% latencia | Múltiples INSERTs en una query |
| **Optimistic locking** | -70% contention | Campo `version` con check atómico |
| **Append-only triggers** | -5% overhead | Triggers optimizados para insert-only |
| **Genealogy query optimization** | -60% query time | Índices en padre_id, madre_id, abuelos |
| **DNA test query optimization** | -50% query time | Índices en laboratorio_id, tipo_prueba, estado |
| **Partitioning by tenant** | -50% query time | Particionado por tenant_id |
| **Partitioning by fecha** | -40% query time | Particionado por año para pruebas y certificados |

### 15.4. Schema Inicial

```sql
-- Schema completo para UC11
-- Ver documento 10_UC_Specific_Data_Model.md para detalles completos

-- Tablas principales:
-- - uma.genealogias (con optimistic locking)
-- - uma.pruebas_dna (con append-only)
-- - uma.certificados_dna (con append-only)
-- - uma.consentimientos_dna (con append-only)
-- - uma.laboratorios_dna
-- - uma.marcadores_geneticos
-- - uma.coeficientes_endogamia
-- - uma.resultados_concordancia
-- - uma.paneles_isag
-- - uma.certificados_pureza
-- - uma.laboratorios_certificados
-- - uma.muestras_dna
-- - uma.firmas_digitales
-- - uma.justificaciones (cifrado)
-- - uma.audit_entries (append-only)
-- - uma.configuraciones_umbrales
-- - uma.fhir_bundles

-- Índices críticos:
CREATE UNIQUE INDEX idx_genealogias_equino ON uma.genealogias(equino_id) WHERE deactivated_at IS NULL;
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_id);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_id);
CREATE INDEX idx_genealogias_tenant ON uma.genealogias(tenant_id);
CREATE INDEX idx_genealogias_estado ON uma.genealogias(estado);
CREATE INDEX idx_genealogias_fecha ON uma.genealogias(created_at DESC);
CREATE INDEX idx_pruebas_dna_genealogia ON uma.pruebas_dna(genealogia_id);
CREATE INDEX idx_pruebas_dna_laboratorio ON uma.pruebas_dna(laboratorio_id);
CREATE INDEX idx_pruebas_dna_tipo ON uma.pruebas_dna(tipo_prueba);
CREATE INDEX idx_pruebas_dna_estado ON uma.pruebas_dna(estado);
CREATE INDEX idx_pruebas_dna_fecha ON uma.pruebas_dna(fecha_toma_muestra DESC);
CREATE INDEX idx_certificados_dna_prueba ON uma.certificados_dna(prueba_id);
CREATE INDEX idx_certificados_dna_tipo ON uma.certificados_dna(tipo_certificado);
CREATE INDEX idx_certificados_dna_estado ON uma.certificados_dna(estado);
CREATE INDEX idx_consentimientos_dna_equino ON uma.consentimientos_dna(equino_id);
CREATE INDEX idx_consentimientos_dna_estado ON uma.consentimientos_dna(estado_consentimiento);
CREATE INDEX idx_consentimientos_dna_expiracion ON uma.consentimientos_dna(fecha_expiracion);
CREATE INDEX idx_marcadores_geneticos_prueba ON uma.marcadores_geneticos(prueba_id);
CREATE INDEX idx_marcadores_geneticos_tipo ON uma.marcadores_geneticos(tipo_marcador);
CREATE INDEX idx_coeficientes_endogamia_genealogia ON uma.coeficientes_endogamia(genealogia_id);
CREATE INDEX idx_coeficientes_endogamia_nivel ON uma.coeficientes_endogamia(nivel_endogamia);
CREATE INDEX idx_resultados_concordancia_prueba ON uma.resultados_concordancia(prueba_id);
CREATE INDEX idx_resultados_concordancia_validacion ON uma.resultados_concordancia(resultado_validacion);
CREATE INDEX idx_paneles_isag_estandar ON uma.paneles_isag(estandar_isag);
CREATE INDEX idx_certificados_pureza_raza ON uma.certificados_pureza(raza);
CREATE INDEX idx_certificados_pureza_nivel ON uma.certificados_pureza(nivel_pureza);
CREATE INDEX idx_laboratorios_certificados_codigo ON uma.laboratorios_certificados(codigo_certificacion);
CREATE INDEX idx_laboratorios_certificados_activo ON uma.laboratorios_certificados(activo) WHERE activo = TRUE;
CREATE INDEX idx_muestras_dna_codigo ON uma.muestras_dna(codigo_muestra);
CREATE INDEX idx_muestras_dna_tipo ON uma.muestras_dna(tipo_muestra);
CREATE INDEX idx_firmas_digitales_actor ON uma.firmas_digitales(actor_did);
CREATE INDEX idx_audit_genealogia ON uma.audit_entries(recurso);

-- Triggers append-only:
CREATE TRIGGER pruebas_dna_no_update
    BEFORE UPDATE ON uma.pruebas_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_pruebas_dna_update();

CREATE TRIGGER pruebas_dna_no_delete
    BEFORE DELETE ON uma.pruebas_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_pruebas_dna_update();

CREATE TRIGGER certificados_dna_no_update
    BEFORE UPDATE ON uma.certificados_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_certificados_dna_update();

CREATE TRIGGER certificados_dna_no_delete
    BEFORE DELETE ON uma.certificados_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_certificados_dna_update();

CREATE TRIGGER consentimientos_dna_no_update
    BEFORE UPDATE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_dna_update();

CREATE TRIGGER consentimientos_dna_no_delete
    BEFORE DELETE ON uma.consentimientos_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.prevent_consentimientos_dna_update();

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

-- Triggers de validación genealógica:
CREATE TRIGGER genealogias_validar_no_ciclos
    BEFORE INSERT OR UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_no_ciclos_genealogia();

CREATE TRIGGER genealogias_validar_padres_unicos
    BEFORE INSERT OR UPDATE ON uma.genealogias
    FOR EACH ROW
    EXECUTE FUNCTION uma.validar_padres_unicos();

-- Row Level Security:
ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.pruebas_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY pruebas_dna_tenant_isolation ON uma.pruebas_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.certificados_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_dna_tenant_isolation ON uma.certificados_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.consentimientos_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY consentimientos_dna_tenant_isolation ON uma.consentimientos_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.laboratorios_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_dna_tenant_isolation ON uma.laboratorios_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.marcadores_geneticos ENABLE ROW LEVEL SECURITY;
CREATE POLICY marcadores_geneticos_tenant_isolation ON uma.marcadores_geneticos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.coeficientes_endogamia ENABLE ROW LEVEL SECURITY;
CREATE POLICY coeficientes_endogamia_tenant_isolation ON uma.coeficientes_endogamia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.resultados_concordancia ENABLE ROW LEVEL SECURITY;
CREATE POLICY resultados_concordancia_tenant_isolation ON uma.resultados_concordancia
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.paneles_isag ENABLE ROW LEVEL SECURITY;
CREATE POLICY paneles_isag_tenant_isolation ON uma.paneles_isag
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.certificados_pureza ENABLE ROW LEVEL SECURITY;
CREATE POLICY certificados_pureza_tenant_isolation ON uma.certificados_pureza
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.laboratorios_certificados ENABLE ROW LEVEL SECURITY;
CREATE POLICY laboratorios_certificados_tenant_isolation ON uma.laboratorios_certificados
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.muestras_dna ENABLE ROW LEVEL SECURITY;
CREATE POLICY muestras_dna_tenant_isolation ON uma.muestras_dna
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.firmas_digitales ENABLE ROW LEVEL SECURITY;
CREATE POLICY firmas_digitales_tenant_isolation ON uma.firmas_digitales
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
CREATE POLICY configuraciones_umbrales_tenant_isolation ON uma.configuraciones_umbrales
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.fhir_bundles ENABLE ROW LEVEL SECURITY;
CREATE POLICY fhir_bundles_tenant_isolation ON uma.fhir_bundles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Grants:
GRANT SELECT, INSERT, UPDATE ON uma.genealogias TO uma_app_role;
REVOKE DELETE ON uma.genealogias FROM uma_app_role; -- Solo soft delete

GRANT SELECT, INSERT, UPDATE ON uma.pruebas_dna TO uma_app_role;
REVOKE DELETE ON uma.pruebas_dna FROM uma_app_role;

GRANT SELECT, INSERT ON uma.certificados_dna TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.certificados_dna FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.consentimientos_dna TO uma_app_role;
REVOKE DELETE ON uma.consentimientos_dna FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.laboratorios_dna TO uma_app_role;
REVOKE DELETE ON uma.laboratorios_dna FROM uma_app_role;

GRANT SELECT, INSERT ON uma.marcadores_geneticos TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.marcadores_geneticos FROM uma_app_role;

GRANT SELECT, INSERT ON uma.coeficientes_endogamia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.coeficientes_endogamia FROM uma_app_role;

GRANT SELECT, INSERT ON uma.resultados_concordancia TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.resultados_concordancia FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.paneles_isag TO uma_app_role;
REVOKE DELETE ON uma.paneles_isag FROM uma_app_role;

GRANT SELECT, INSERT ON uma.certificados_pureza TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.certificados_pureza FROM uma_app_role;

GRANT SELECT, INSERT, UPDATE ON uma.laboratorios_certificados TO uma_app_role;
REVOKE DELETE ON uma.laboratorios_certificados FROM uma_app_role;

GRANT SELECT, INSERT ON uma.muestras_dna TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.muestras_dna FROM uma_app_role;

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

GRANT SELECT, INSERT ON uma.fhir_bundles TO uma_app_role;
REVOKE UPDATE, DELETE ON uma.fhir_bundles FROM uma_app_role;
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Datos genéticos (DNA)** | 🔴 Crítico | Cifrado AES-256-GCM + access control estricto + GDPR Art. 9 |
| **Genealogía** | 🟠 Alto | Access control + audit trail |
| **Resultados de DNA** | 🔴 Crítico | Cifrado AES-256-GCM + PQC + LTV |
| **Coeficiente de endogamia** | 🟠 Alto | Access control + audit trail |
| **Certificados** | 🟠 Alto | PQC + LTV + access control |
| **Consentimientos** | 🔴 Crítico | Cifrado AES-256-GCM + versionado + audit trail |
| **Firmas digitales** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Muestras de DNA** | 🔴 Crítico | Cifrado AES-256-GCM + access control |
| **Marcadores genéticos** | 🔴 Crítico | Cifrado AES-256-GCM + access control |
| **Audit trail** | 🔴 Crítico | PQC + LTV, WORM storage |
| **Laboratorios certificados** | 🟡 Confidencial | Access control |
| **Paneles ISAG** | 🟢 Público | Access control |
| **Configuraciones de umbrales** | 🟡 Confidencial | Access control |
| **FHIR Bundles** | 🟠 Restringido | Access control |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Firma digital del Veterinario/Genetista** | FirmaDigitalValidator | FirmaDigital VO |
| **Cifrado de datos genéticos** | GestorDatosGeneticos con triggers automáticos | PruebaDNA, MarcadorGenetico, MuestraDNA |
| **Audit trail inmutable** | AuditEntry con firmas PQC | AuditEntry con FirmaHibrida |
| **Historial append-only** | PruebaDNA, CertificadoDNA, ConsentimientoDNA + triggers | PruebaDNA, CertificadoDNA, ConsentimientoDNA |
| **Optimistic locking** | Campo `version` | Genealogia |
| **Circuit breakers** | Resilience4j | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Rate limiting** | API Gateway | Todas las APIs |
| **Input validation** | JSON Schema + custom | Todas las entradas |
| **Fallback asíncrono** | FallbackManager | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Reconciliation** | ReconciliationService | LaboratorioIntegration, WAHOValidator, ISAGValidator, SENASANotifier |
| **Consentimiento explícito** | ConsentimientoDNA con versionado | ConsentimientoDNA |
| **GDPR Art. 9 compliance** | Cifrado + consentimiento + access control | Todos los datos genéticos |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Consentimiento granular** | ConsentimientoDNA con versionado | ConsentimientoDNA |
| **Cifrado de datos genéticos** | AES-256-GCM | PruebaDNA, MarcadorGenetico, MuestraDNA |
| **Data minimization** | Solo datos necesarios para certificación | Todos las entidades |
| **Purpose limitation** | Solo para certificación y prevención de endogamia | Todos las entidades |
| **PII encryption** | AES-256-GCM | PruebaDNA, MarcadorGenetico, MuestraDNA |
| **PII masking en logs** | Nunca loguear PII sin enmascarar | Logs |
| **Right to be forgotten** | Crypto-shredding para datos genéticos | GestorDatosGeneticos con key rotation |
| **Right to access** | DSAR support para propietarios | AuditEntry |
| **Right to portability** | JSON/PDF/HL7 FHIR Genomics export | Genealogia con export |
| **Data residency** | AR en AR, UE en UE | Todos las entidades |
| **Privacy impact assessment** | DPIA completado | PruebaDNA, ConsentimientoDNA |
| **Consent versioning** | Consentimientos versionados | ConsentimientoDNA |
| **Consent revocable** | Permitir revocación | ConsentimientoDNA |
| **Publication Firewall** | Sanitizar en perfiles públicos | Genealogia |
| **Privacy by default** | Visibilidad default = Privada | Genealogia |
| **Genetic data sanitization** | Sanitizar datos genéticos | PruebaDNA, MarcadorGenetico |

---

## 17. Consideraciones Regulatorias y Éticas

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC11 | Verificación |
|----------|-----------|------------------------|--------------|
| **GDPR Art. 9** | Protección de datos genéticos | Cifrado + consentimiento explícito + access control | Legal audit |
| **GDPR Art. 7** | Consentimiento informado | Consentimiento explícito versionado | Legal audit |
| **GDPR Art. 16** | Derecho de rectificación | Flujo de corrección de genealogía | Legal audit |
| **GDPR Art. 17** | Derecho al olvido | Crypto-shredding de datos genéticos | Legal audit |
| **GDPR Art. 20** | Derecho a la portabilidad | Exportación en HL7 FHIR Genomics | Legal audit |
| **WAHO Stud Book Rules** | Reglas de genealogía | Validación de genealogía según reglas WAHO | Integration test |
| **ISAG 2023 Panel** | Estándares de marcadores genéticos | Validación de resultados con estándares ISAG | Integration test |
| **HL7 FHIR R4 Genomics** | Intercambio de datos genómicos | FHIRBundle VO con recurso MolecularSequence | Integration test |
| **SENASA Res. 211/2019** | Certificación de DNA | Notificación de certificaciones a SENASA | Integration test |
| **Ley 14.346** | Trazabilidad histórica | AuditEntry con PQC + LTV | Legal audit |
| **ISO 11784/11785** | Vinculación genealogía-microchip | Genealogia entity | Integration test |
| **UELN Standard** | Formato de UELN | Genealogia entity | Unit test |
| **ISO 27001 A.12** | Audit trail inmutable | AuditEntry con triggers | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | FirmaDigitalValidator, AuditEntry | External audit |
| **W3C DID Core** | Identidad descentralizada | DID en audit trail | W3C compliance |
| **RFC 3126** | Long-Term Validation | LTV Archive en AuditEntry | Crypto audit |
| **RFC 3161** | Timestamp | Timestamp en firmas PQC | Crypto audit |
| **Wright's Coefficient** | Cálculo de endogamia | AlgoritmoWright VO | Unit test |

### 17.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (Datos Genéticos)** | Cifrado AES-256-GCM + GDPR Art. 9 | Privacy audit |
| **Consent** | Consentimiento explícito para pruebas de DNA | ConsentimientoDNA entity |
| **Transparency** | Genealogía y certificados visibles | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos genéticos necesarios | Privacy audit |
| **Purpose Limitation** | Solo para certificación y prevención | Privacy audit |
| **No Repudio** | Firma PQC + LTV + Firma Digital | Crypto audit |
| **Right to Rectification** | Corrección de genealogía | Legal audit |
| **Right to Erasure** | Crypto-shredding de datos genéticos | Legal audit |
| **Right to Portability** | Exportación en HL7 FHIR Genomics | Legal audit |
| **Animal Welfare** | Prevención de endogamia | Genetista validation |
| **Scientific Integrity** | Estándares ISAG + WAHO | Integration test |

### 17.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Registro de genealogía** | ✅ Sí | Permanente | Auditores |
| **Solicitud de prueba DNA** | ✅ Sí | Permanente | Auditores |
| **Consentimiento otorgado** | ✅ Sí | Permanente | Auditores + DPO |
| **Procesamiento de muestra** | ✅ Sí | Permanente | Auditores |
| **Recepción de resultados** | ✅ Sí | Permanente | Auditores |
| **Validación de DNA** | ✅ Sí | Permanente | Auditores + Genetista |
| **Certificación de pureza** | ✅ Sí | Permanente | Auditores + WAHO |
| **Cálculo de endogamia** | ✅ Sí | Permanente | Auditores |
| **Alerta de endogamia** | ✅ Sí | Permanente | Auditores + Veterinario |
| **Alerta de inconsistencia** | ✅ Sí | Permanente | Auditores + Genetista |
| **Sincronización con UMA-06/15/17** | ✅ Sí | Permanente | Auditores |
| **Validación con WAHO** | ✅ Sí | Permanente | Auditores |
| **Notificación a SENASA** | ✅ Sí | Permanente | Auditores |
| **Exportación de documentación** | ✅ Sí | Permanente | Auditores |
| **Fallos de sincronización** | ✅ Sí | Permanente | Auditores + SRE |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 17.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **GDPR Art. 9: Protección datos genéticos** | ✅ Cumplido | Cifrado + consentimiento + access control |
| **GDPR Art. 7: Consentimiento** | ✅ Cumplido | Consentimiento explícito versionado |
| **GDPR Art. 16: Rectificación** | ✅ Cumplido | Flujo de corrección de genealogía |
| **GDPR Art. 17: Derecho al olvido** | ✅ Cumplido | Crypto-shredding de datos genéticos |
| **GDPR Art. 20: Portabilidad** | ✅ Cumplido | Exportación en HL7 FHIR Genomics |
| **WAHO Stud Book Rules: Genealogía** | ✅ Cumplido | PurezaRazaWAHOSpecification |
| **ISAG 2023 Panel: Marcadores genéticos** | ✅ Cumplido | PanelISAG VO |
| **HL7 FHIR R4 Genomics: Intercambio clínico** | ✅ Cumplido | FHIRBundle VO |
| **SENASA Res. 211/2019: Certificación** | ✅ Cumplido | SENASANotifier |
| **Ley 14.346: Trazabilidad histórica** | ✅ Cumplido | AuditEntry con PQC + LTV |
| **ISO 11784/11785: Vinculación microchip** | ✅ Cumplido | Genealogia entity |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | Genealogia entity |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive en AuditEntry |
| **RFC 3161: Timestamp** | ✅ Cumplido | Timestamp en firmas PQC |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls + audit trail |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |
| **W3C DID Core: Identidad descentralizada** | ✅ Cumplido | DID en audit trail |
| **Wright's Coefficient: Endogamia** | ✅ Cumplido | AlgoritmoWright VO |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Genealogia (Aggregate Root)** | `01_Requirements_Specification.md` (UMA-11) Sección 6 (extendido) |
| **PruebaDNA (Entity)** | `01_Requirements_Specification.md` (UMA-11) RF-006 a RF-010 |
| **CertificadoDNA (Entity)** | `01_Requirements_Specification.md` (UMA-11) RF-021, RF-022 |
| **ConsentimientoDNA (Entity)** | `01_Requirements_Specification.md` (UMA-11) RF-023, RF-024 |
| **LaboratorioDNA (Entity)** | `01_Requirements_Specification.md` (UMA-11) RF-008 |
| **MarcadorGenetico (Entity)** | `01_Requirements_Specification.md` (UMA-11) RF-009 |
| **CoeficienteEndogamia (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-013, RF-014 |
| **ResultadoConcordancia (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-011, RF-012 |
| **PanelISAG (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-009 |
| **CertificadoPureza (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-021, RF-022 |
| **LaboratorioCertificado (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-008 |
| **MuestraDNA (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-007 |
| **FirmaDigital (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-010 |
| **Justificacion (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-005 |
| **AuditEntry (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-015, RF-016 |
| **FirmaHibrida (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-015 |
| **ConfiguracionUmbrales (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-014 |
| **FHIRBundle (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-030 |
| **AlgoritmoWright (VO)** | `01_Requirements_Specification.md` (UMA-11) RF-013 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Genealogia** | `10_UC_Specific_Data_Model.md` (tabla `uma.genealogias`) |
| **PruebaDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.pruebas_dna`) |
| **CertificadoDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_dna`) |
| **ConsentimientoDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.consentimientos_dna`) |
| **LaboratorioDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.laboratorios_dna`) |
| **MarcadorGenetico** | `10_UC_Specific_Data_Model.md` (tabla `uma.marcadores_geneticos`) |
| **CoeficienteEndogamia** | `10_UC_Specific_Data_Model.md` (tabla `uma.coeficientes_endogamia`) |
| **ResultadoConcordancia** | `10_UC_Specific_Data_Model.md` (tabla `uma.resultados_concordancia`) |
| **PanelISAG** | `10_UC_Specific_Data_Model.md` (tabla `uma.paneles_isag`) |
| **CertificadoPureza** | `10_UC_Specific_Data_Model.md` (tabla `uma.certificados_pureza`) |
| **LaboratorioCertificado** | `10_UC_Specific_Data_Model.md` (tabla `uma.laboratorios_certificados`) |
| **MuestraDNA** | `10_UC_Specific_Data_Model.md` (tabla `uma.muestras_dna`) |
| **FirmaDigital** | `09_Cryptographic_Standards.md` (cifrado) |
| **Justificacion** | `08_Final_Class_Design.md` (implementación) |
| **AuditEntry** | `09_Cryptographic_Standards.md` (PQC + LTV) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (PQC) |
| **ConfiguracionUmbrales** | `08_Final_Class_Design.md` (implementación) |
| **FHIRBundle** | `08_Final_Class_Design.md` (implementación) |
| **AlgoritmoWright** | `08_Final_Class_Design.md` (implementación) |
| **GenealogiaCoordinator** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **GenealogiaController** | `06_API_Contract_OpenAPI.md` (endpoints CRUD) |
| **GenealogiaRegistrada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Solicitada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Procesada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **PruebaDNA_Validada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **CertificadoGenerado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **EndogamiaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **InconsistenciaDetectada** | `07_Domain_Events_Contract.md` (evento CloudEvents) |
| **ConsentimientoRegistrado** | `07_Domain_Events_Contract.md` (evento CloudEvents) |

### 18.3. Matriz de Trazabilidad de Clases

| Clase | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-------|-----|------|--------|------|---------|-------|
| **Genealogia** | RF-001 a RF-005, RF-013 a RF-014, RF-017, RF-025 a RF-030 | RNF-001 a RNF-015 | BR-UMA-11-001 a BR-UMA-11-005, BR-UMA-11-013 a BR-UMA-11-014, BR-UMA-11-017, BR-UMA-11-019, BR-UMA-11-025 a BR-UMA-11-030 | POST/GET/PATCH/DELETE /v1/genealogias/* | GenealogiaRegistrada, EndogamiaDetectada, InconsistenciaDetectada | UMA-11-T-* |
| **PruebaDNA** | RF-006 a RF-012, RF-015, RF-020, RF-029 | RNF-002, RNF-005, RNF-006, RNF-008 | BR-UMA-11-006 a BR-UMA-11-012, BR-UMA-11-015, BR-UMA-11-018, BR-UMA-11-027 | POST /v1/pruebas-dna | PruebaDNA_Solicitada, PruebaDNA_Procesada, PruebaDNA_Validada | UMA-11-T-I-01 |
| **CertificadoDNA** | RF-010, RF-018, RF-021, RF-022 | RNF-010, RNF-011 | BR-UMA-11-015, BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados | CertificadoGenerado | UMA-11-T-I-02 |
| **ConsentimientoDNA** | RF-023, RF-024 | RNF-007 | BR-UMA-11-023, BR-UMA-11-024 | POST /v1/consentimientos | ConsentimientoRegistrado | UMA-11-T-I-03 |
| **LaboratorioDNA** | RF-008, RF-029 | RNF-005 | BR-UMA-11-008 | POST /v1/laboratorios | — | UMA-11-T-U-01 |
| **MarcadorGenetico** | RF-009 | RNF-005 | BR-UMA-11-009 | POST /v1/marcadores | — | UMA-11-T-U-02 |
| **CoeficienteEndogamia** | RF-013, RF-014 | RNF-003 | BR-UMA-11-013, BR-UMA-11-014 | POST /v1/genealogias/{id}/endogamia | EndogamiaDetectada | UMA-11-T-U-03 |
| **ResultadoConcordancia** | RF-011, RF-012 | RNF-005 | BR-UMA-11-010, BR-UMA-11-011, BR-UMA-11-012 | POST /v1/pruebas-dna/{id}/validar | PruebaDNA_Validada | UMA-11-T-U-04 |
| **PanelISAG** | RF-009 | RNF-005 | BR-UMA-11-009 | POST /v1/paneles-isag | — | UMA-11-T-U-05 |
| **CertificadoPureza** | RF-021, RF-022 | RNF-011 | BR-UMA-11-016, BR-UMA-11-021, BR-UMA-11-022 | POST /v1/certificados-pureza | CertificadoGenerado | UMA-11-T-U-06 |
| **LaboratorioCertificado** | RF-008 | RNF-005 | BR-UMA-11-008 | POST /v1/laboratorios-certificados | — | UMA-11-T-U-07 |
| **MuestraDNA** | RF-007 | RNF-005 | BR-UMA-11-007 | POST /v1/muestras-dna | PruebaDNA_Solicitada | UMA-11-T-U-08 |
| **FirmaDigital** | RF-010 | RNF-009 | BR-UMA-11-007 | POST /v1/firmas-digitales | — | UMA-11-T-U-09 |
| **Justificacion** | RF-005 | RNF-007 | BR-UMA-11-005 | POST /v1/justificaciones | — | UMA-11-T-U-10 |
| **AuditEntry** | RF-015, RF-016 | RNF-010 | BR-UMA-11-015 | GET /v1/audit | — | UMA-11-T-I-04 |
| **FirmaHibrida** | RF-015 | RNF-010 | BR-UMA-11-015 | POST /v1/audit | — | UMA-11-T-I-05 |
| **ConfiguracionUmbrales** | RF-014 | RNF-009 | BR-UMA-11-014 | POST /v1/configuraciones-umbrales | — | UMA-11-T-U-11 |
| **FHIRBundle** | RF-030 | RNF-011 | BR-UMA-11-019, BR-UMA-11-030 | POST /v1/export/fhir | — | UMA-11-T-I-06 |
| **AlgoritmoWright** | RF-013 | RNF-003 | BR-UMA-11-013 | POST /v1/genealogias/{id}/endogamia | EndogamiaDetectada | UMA-11-T-U-12 |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC11-001: Genealogia como Aggregate Root con Gestión de Linaje y Certificación Genética

- **Estado**: ✅ Accepted
- **Contexto:** UC11 requiere gestión completa de genealogía con validación de consistencia, cálculo de endogamia, certificación de pureza de raza, integración con laboratorios de DNA, y exportación en formatos estándar.
- **Decisión**: Modelar Genealogia como aggregate root con todas las operaciones de gestión de linaje y certificación genética.
- **Consecuencias**:
  - ✅ Control centralizado del ciclo de vida de genealogía
  - ✅ Consistencia transaccional garantizada
  - ✅ Fácil evolución de funcionalidades
  - ⚠️ Aggregate puede volverse complejo
  - ⚠️ Requiere manejo cuidadoso de transacciones
  - ⚠️ Necesita monitoring de performance

### 19.2. ADR-DM-UC11-002: PruebaDNA como Entity Separada con Certificación PQC

- **Estado**: ✅ Accepted
- **Contexto:** Las pruebas de DNA son procesos independientes con ciclo de vida propio (solicitud, toma de muestra, procesamiento, resultado, certificación).
- **Decisión**: Modelar PruebaDNA como entity separada con certificación PQC + LTV.
- **Consecuencias**:
  - ✅ Trazabilidad completa de pruebas de DNA
  - ✅ Certificación inmutable con validez legal
  - ✅ Audit trail específico
  - ⚠️ Storage adicional para certificados
  - ⚠️ Complejidad de gestión de certificados
  - ⚠️ Necesita integración con laboratorios

### 19.3. ADR-DM-UC11-003: CertificadoDNA y ConsentimientoDNA como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Los certificados de DNA y los consentimientos son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar CertificadoDNA y ConsentimientoDNA como entities separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de certificados y consentimientos
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 19.4. ADR-DM-UC11-004: LaboratorioDNA y MarcadorGenetico como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** Los laboratorios de DNA y los marcadores genéticos son procesos distintos con diferentes ciclos de vida.
- **Decisión**: Modelar LaboratorioDNA y MarcadorGenetico como entities separadas.
- **Consecuencias**:
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de laboratorios y marcadores
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos entities que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita timeout handling

### 19.5. ADR-DM-UC11-005: CoeficienteEndogamia como VO con Algoritmo de Wright

- **Estado**: ✅ Accepted
- **Contexto:** El coeficiente de endogamia debe calcularse automáticamente para prevenir problemas genéticos.
- **Decisión**: Modelar CoeficienteEndogamia como VO con algoritmo de Wright para cálculo de consanguinidad.
- **Consecuencias**:
  - ✅ Cálculo preciso de endogamia
  - ✅ Prevención de problemas genéticos
  - ✅ Alertas automáticas
  - ⚠️ Complejidad de algoritmo para genealogías profundas
  - ⚠️ Requiere validación con genetistas
  - ⚠️ Necesita optimización para performance

### 19.6. ADR-DM-UC11-006: ResultadoConcordancia como VO con Validación ISAG

- **Estado**: ✅ Accepted
- **Contexto:** Los resultados de validación de parentesco deben cumplir estándares ISAG.
- **Decisión**: Modelar ResultadoConcordancia como VO con validación de estándares ISAG.
- **Consecuencias**:
  - ✅ Cumplimiento de estándares ISAG
  - ✅ Prevención de resultados inválidos
  - ✅ Integridad de datos
  - ⚠️ Overhead de validación
  - ⚠️ Requiere mantenimiento de estándares ISAG
  - ⚠️ Necesita actualización de paneles ISAG

### 19.7. ADR-DM-UC11-007: PanelISAG como VO con Estándares ISAG 2023

- **Estado**: ✅ Accepted
- **Contexto:** Los paneles de marcadores genéticos deben seguir estándares ISAG 2023.
- **Decisión**: Modelar PanelISAG como VO con estándares ISAG 2023.
- **Consecuencias**:
  - ✅ Cumplimiento de estándares ISAG 2023
  - ✅ Interoperabilidad con laboratorios certificados
  - ✅ Validación automática de resultados
  - ⚠️ Complejidad de gestión de paneles
  - ⚠️ Requiere actualización constante de estándares
  - ⚠️ Necesita validación con ISAG

### 19.8. ADR-DM-UC11-008: CertificadoPureza como VO con Reglas WAHO

- **Estado**: ✅ Accepted
- **Contexto:** Los certificados de pureza de raza deben cumplir reglas de WAHO Stud Book.
- **Decisión**: Modelar CertificadoPureza como VO con reglas WAHO Stud Book.
- **Consecuencias**:
  - ✅ Cumplimiento de reglas WAHO
  - ✅ Certificación oficial de pureza de raza
  - ✅ Interoperabilidad con stud books
  - ⚠️ Complejidad de reglas WAHO
  - ⚠️ Requiere actualización constante de reglas
  - ⚠️ Necesita validación con oficiales de stud book

### 19.9. ADR-DM-UC11-009: LaboratorioCertificado como VO con Certificación Vigente

- **Estado**: ✅ Accepted
- **Contexto:** Los laboratorios de DNA deben tener certificación vigente para procesar muestras.
- **Decisión**: Modelar LaboratorioCertificado como VO con certificación vigente.
- **Consecuencias**:
  - ✅ Calidad de resultados garantizada
  - ✅ Cumplimiento de estándares ISAG
  - ✅ Trazabilidad de laboratorios
  - ⚠️ Requiere proceso de certificación
  - ⚠️ Necesita monitoring de calidad de laboratorios
  - ⚠️ Requiere renovación periódica de certificación

### 19.10. ADR-DM-UC11-010: MuestraDNA como VO con Validación de Calidad

- **Estado**: ✅ Accepted
- **Contexto:** Las muestras de DNA deben cumplir estándares de calidad para procesamiento.
- **Decisión**: Modelar MuestraDNA como VO con validación de calidad.
- **Consecuencias**:
  - ✅ Calidad de muestras garantizada
  - ✅ Prevención de errores de procesamiento
  - ✅ Trazabilidad de muestras
  - ⚠️ Requiere validación de calidad en cada muestra
  - ⚠️ Necesita re-toma si calidad insuficiente
  - ⚠️ Requiere almacenamiento adecuado de muestras

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC11-001** | Data leakage entre tenants por fallo de RLS | 2 | 5 | 10 | Testing exhaustivo de políticas RLS + audit | Security Engineer |
| **RISK-DM-UC11-002** | Modificación de tablas append-only | 1 | 5 | 5 | Triggers de prevención + audit de BD | DBA Lead |
| **RISK-DM-UC11-003** | Race condition en registro de genealogía concurrente | 3 | 4 | 12 | Optimistic locking + testing | Architect |
| **RISK-DM-UC11-004** | Laboratorio de DNA no disponible durante procesamiento | 3 | 4 | 12 | Fallback a laboratorio alternativo + buffer local | Integration Lead |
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

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-11) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-06/09/10) | Integración bidireccional |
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
| `Compliance_Framework.md` | Marco regulatorio (WAHO, ISAG, SENASA, GDPR Art. 9) |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas de clases |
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
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas UML |
| **DDD** | ArchUnit, jqassistant | Validación de arquitectura |
| **Persistence** | PostgreSQL, Prisma, TypeORM | ORM y base de datos |
| **Validation** | Zod, Joi, class-validator | Validación de VOs |
| **Testing** | Jest, Pytest | Unit tests de invariantes |
| **Encryption** | OpenSSL, AWS KMS | Cifrado de datos genéticos |
| **Documentation** | Markdown, Git | Versionado |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Genealogia con gestión de linaje y certificación genética), 6 entidades (Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico), 14 value objects (MarcadorGenetico, CoeficienteEndogamia, ResultadoConcordancia, PanelISAG, CertificadoPureza, LaboratorioCertificado, AlgoritmoWright, MuestraDNA, FirmaDigital, Justificacion, AuditEntry, FirmaHibrida, ConfiguracionUmbrales, FHIRBundle), 10 enumeraciones, 8 domain events, 4 repository interfaces, 4 factories, 6 specifications, 20 relaciones, 20 invariantes, 30 reglas de negocio, 10 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias/éticas, trazabilidad completa, 10 ADRs y 20 riesgos |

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
- **Anexo I:** HL7 FHIR R4 Genomics Specification
- **Anexo J:** ISAG 2023 Panel Specification
- **Anexo K:** WAHO Stud Book Rules
- **Anexo L:** GDPR Art. 9 - Protección de Datos Genéticos
- **Anexo M:** GDPR Art. 7 - Consentimiento
- **Anexo N:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo O:** GDPR Art. 17 - Derecho al Olvido
- **Anexo P:** GDPR Art. 20 - Derecho a la Portabilidad
- **Anexo Q:** ISO 11784/11785 Standard
- **Anexo R:** UELN Standard (WAHO)
- **Anexo S:** SENASA Resolución 211/2019
- **Anexo T:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo U:** W3C DID Core Specification
- **Anexo V:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo W:** RFC 3126 - Long-Term Validation
- **Anexo X:** RFC 3161 - Timestamps
- **Anexo Y:** ISO 27001 - Security Management
- **Anexo Z:** SOC 2 Type II - Security Controls
- **Anexo AA:** Wright's Coefficient of Inbreeding
- **Anexo AB:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo AC:** Lista de Laboratorios de DNA Certificados
- **Anexo AD:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo AE:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo AF:** Umbrales Configurables para Alertas de Endogamia
- **Anexo AG:** Matriz de Consanguinidad Permitida por Raza
- **Anexo AH:** Procedimiento de Firma Digital para Veterinarios y Genetistas
- **Anexo AI:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo AJ:** Procedimiento de Certificación de Pureza de Raza
- **Anexo AK:** Procedimiento de Cálculo de Coeficiente de Endogamia
- **Anexo AL:** Procedimiento de Validación de Parentesco con DNA
- **Anexo AM:** Procedimiento de Sincronización con UMA-06/15/17
- **Anexo AN:** Procedimiento de Notificación a SENASA
- **Anexo AO:** Procedimiento de Validación con WAHO Stud Book
- **Anexo AP:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo AQ:** Procedimiento de Fallback y Reconciliación
- **Anexo AR:** Procedimiento de Exportación de Documentación en HL7 FHIR Genomics
- **Anexo AS:** Procedimiento de Auditoría de Integridad de Genealogía

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la gestión de genealogía y certificación genética en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-11. Acceso obligatorio para Domain Architects, Tech Leads, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y desarrolladores.</i>
</div>