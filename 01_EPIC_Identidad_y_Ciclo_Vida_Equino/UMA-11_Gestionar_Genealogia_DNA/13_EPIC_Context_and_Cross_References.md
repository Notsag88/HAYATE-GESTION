# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Enterprise Architects, Product Owners, Integration Leads, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de trazabilidad genética  
> **Estándar de Referencia:** TOGAF, ISO/IEC/IEEE 29148, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
> **Mermaid Version:** 11.x (flowchart con subgraphs)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del UC11 en el EPIC 01](#2-contexto-del-uc11-en-el-epic-01)
- [3. Mapa de Dependencias de Casos de Uso](#3-mapa-de-dependencias-de-casos-de-uso)
- [4. Puntos de Contacto de Integración (APIs, Eventos, Datos)](#4-puntos-de-contacto-de-integración-apis-eventos-datos)
- [5. Referencias Cruzadas con Documentos del EPIC 01](#5-referencias-cruzadas-con-documentos-del-epic-01)
- [6. Referencias Cruzadas con Documentos de 00_Global](#6-referencias-cruzadas-con-documentos-de-00_global)
- [7. Referencias Cruzadas con Estándares Externos](#7-referencias-cruzadas-con-estándares-externos)
- [8. Matriz de Artefactos vs. Requisitos](#8-matriz-de-artefactos-vs-requisitos)
- [9. Trazabilidad Completa](#9-trazabilidad-completa)
- [10. ADRs de Contexto e Integración](#10-adrs-de-contexto-e-integración)
- [11. Riesgos de Contexto e Integración](#11-riesgos-de-contexto-e-integración)
- [12. Referencias Cruzadas de Herramientas](#12-referencias-cruzadas-de-herramientas)
- [13. Historial de Cambios](#13-historial-de-cambios)
- [14. Anexos](#14-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento **EPIC Context and Cross References** establece el **contexto arquitectónico y de negocio** del caso de uso **UMA-11: Gestionar Genealogía y DNA** dentro del ecosistema HAYATE. Define las **dependencias upstream y downstream**, los **puntos de contacto de integración** (APIs, eventos de dominio, flujos de datos) y las **referencias cruzadas** exhaustivas con todos los artefactos del proyecto y estándares externos aplicables.

A diferencia de los UCs operativos (UMA-01 a UMA-10), UC11 actúa como el **sistema de gestión de linaje y certificación genética** crítico del EPIC 01 que permite a los santuarios mantener la integridad genealógica, la certificación de pureza de raza y la prevención de endogamia de los equinos, con garantías de:

1. **Integridad genealógica**: Registro jerárquico de padre, madre, abuelos y bisabuelos con validación de aciclicidad.
2. **Certificación criptográfica**: Pruebas de DNA y certificados de pureza sellados con PQC + LTV en KIZUSHI.
3. **Prevención de endogamia**: Cálculo automático del coeficiente de consanguinidad con el algoritmo de Wright.
4. **Protección de datos genéticos**: Cumplimiento estricto de GDPR Art. 9 con consentimiento explícito versionado y crypto-shredding.
5. **Interoperabilidad clínica**: Soporte para HL7 FHIR R4 Genomics (recurso MolecularSequence).
6. **Cumplimiento regulatorio**: Validación con WAHO Stud Book Rules, ISAG 2023 Panel y SENASA Res. 211/2019.
7. **Integración con laboratorios**: Procesamiento asíncrono de muestras con fallback graceful.
8. **Trazabilidad inmutable**: Audit trail completo con firmas PQC + LTV para 20+ años de validez legal.

### 1.2. Propósito

1. **Situar UMA-11** en el contexto global del EPIC 01 y la arquitectura empresarial.
2. **Mapear dependencias** críticas con otros UCs (UMA-01 a UMA-20).
3. **Definir contratos de integración** claros (endpoints, payloads, eventos CloudEvents).
4. **Establecer trazabilidad** bidireccional desde requisitos de negocio hasta implementación y pruebas.
5. **Documentar decisiones arquitectónicas** (ADRs) que impactan el contexto y la integración.
6. **Identificar y mitigar riesgos** de integración y contexto.
7. **Facilitar la comunicación** entre equipos de negocio, desarrollo, datos, legal, compliance y genética.

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del UC11** en el EPIC 01 con flujo de valor.
- ✅ **Mapa de dependencias** de casos de uso (upstream y downstream).
- ✅ **Puntos de contacto** de integración (APIs, eventos, datos).
- ✅ **Referencias cruzadas** con todos los documentos del EPIC 01 y 00_Global.
- ✅ **Referencias cruzadas** con estándares externos (GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346, HL7 FHIR R4 Genomics).
- ✅ **Matriz de artefactos** vs. requisitos.
- ✅ **Trazabilidad completa** (hacia atrás y adelante).
- ✅ **10 ADRs** específicos de contexto e integración.
- ✅ **20 riesgos** específicos de contexto e integración.

### 1.4. No Alcance

- ❌ Detalles de implementación de código (→ repositorio).
- ❌ Configuración de infraestructura de red (→ `Integration_Guide.md`).
- ❌ Scripts de migración de datos detallados (→ `11_Import_Migration_Strategy.md`).
- ❌ Modelo de datos de KIDŌ Engine (→ documento específico de KIDŌ).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: 30 RFs + 15 RNFs + 4 REs |
| `10_UC_Specific_Data_Model.md` (UMA-11) | **Complementa**: Estructura de datos y flujos |
| `11_UC_Specific_Security_Threats.md` (UMA-11) | **Complementa**: Amenazas a integraciones |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-11) | **Complementa**: SLAs y métricas de integración |

---

## 2. Contexto del UC11 en el EPIC 01

### 2.1. Rol Estratégico de UMA-11

UMA-11 es el **sistema de gestión de linaje y certificación genética** crítico del EPIC 01. Mientras que los UCs operativos (UMA-01 a UMA-10) gestionan el ciclo de vida diario de los equinos, UMA-11 permite la **gestión jerárquica, histórica y segura** de la genealogía y los datos genéticos de cada equino, garantizando que:

1. **Se preserve la integridad genealógica** mediante validación de aciclicidad y existencia de padres.
2. **Se certifiquen las pruebas de DNA** con laboratorios externos autorizados ISAG.
3. **Se validen los certificados de pureza** según reglas WAHO Stud Book.
4. **Se prevenga la endogamia** mediante cálculo automático del coeficiente de Wright.
5. **Se protejan los datos genéticos** según GDPR Art. 9 con consentimiento explícito versionado.
6. **Se permita la interoperabilidad clínica** mediante HL7 FHIR R4 Genomics.
7. **Se notifiquen las certificaciones oficiales** a SENASA para cumplimiento regulatorio.
8. **Se preserve el historial inmutable** con firmas PQC + LTV para validez legal de 20+ años.

### 2.2. Flujo de Valor en el EPIC 01

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Fuentes["Fuentes de Datos"]
        Vet["Veterinario<br/>(Registra genealogia<br/>clinica)"]
        Gen["Genetista<br/>(Certifica pureza<br/>de raza)"]
        Coord["Coordinador<br/>(Gestiona genealogia<br/>operativa)"]
        Prop["Propietario<br/>(Consiente pruebas<br/>DNA)"]
    end

    subgraph UC11["UMA-11: Gestionar Genealogia y DNA"]
        Val["Validacion<br/>Multi-Nivel"]
        Genealogia["Registro<br/>Genealogico"]
        DNA["Pruebas<br/>DNA"]
        Cert["Certificacion<br/>Pureza"]
        Wright["Calculo<br/>Endogamia"]
        Consent["Consentimiento<br/>GDPR Art. 9"]
        Lab["Integracion<br/>Laboratorios"]
        WAHO["Validacion<br/>WAHO"]
        ISAG["Validacion<br/>ISAG"]
        Export["Exportacion<br/>HL7 FHIR"]
        Fallback["Fallback<br/>Asincrono"]
        Reconcile["Reconciliacion<br/>Periodica"]
    end

    subgraph Core["Core Identity (UMA-01 a UMA-10)"]
        note1["Identidad establecida,<br/>listo para gestion<br/>de genealogia"]
    end

    subgraph Downstream["Perfil Integral y Pasaporte (UMA-15, UMA-17)"]
        note2["Genealogia y DNA<br/>disponibles para perfil<br/>integral y pasaportes"]
    end

    Vet --> Val
    Gen --> Cert
    Coord --> Genealogia
    Prop --> Consent
    Consent --> DNA
    DNA --> Lab
    Lab --> ISAG
    ISAG --> Val
    Val --> Genealogia
    Genealogia --> Wright
    Wright --> Cert
    Cert --> WAHO
    WAHO --> Export
    Export --> Fallback
    Fallback --> Reconcile
    Reconcile --> Core
    Core --> Downstream

    classDef source fill:#3498db,stroke:#2980b9,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef core fill:#f39c12,stroke:#d35400,color:#fff
    classDef downstream fill:#e74c3c,stroke:#c0392b,color:#fff

    class Vet,Gen,Coord,Prop source
    class Val,Genealogia,DNA,Cert,Wright,Consent,Lab,WAHO,ISAG,Export,Fallback,Reconcile process
    class Core core
    class Downstream downstream
```

### 2.3. Garantías de UMA-11

| Garantía | Descripción | Implementación |
|----------|-------------|----------------|
| **Integridad genealógica** | Genealogía sin ciclos, padres únicos y existentes | ValidadorGenealogia + triggers BD |
| **Protección de datos genéticos** | Datos genéticos cifrados con AES-256-GCM | GestorDatosGeneticos |
| **Recuperación ante fallos** | Rollback transaccional completo | Unit of Work pattern |
| **Audit trail inmutable** | Todas las operaciones registradas con firmas PQC | Append-only tables + KIZUSHI |
| **Consentimiento explícito** | Firma digital obligatoria para pruebas DNA | ConsentimientoDNA + versionado |
| **Validación multi-nivel** | Aciclicidad, padres, concordancia ISAG, pureza WAHO | Validadores especializados |
| **Historial inmutable** | Preservación completa de pruebas y certificados | Append-only triggers |
| **Sincronización con laboratorios** | Integración asíncrona con fallback | LaboratorioIntegration + circuit breaker |
| **Notificación a SENASA** | Notificación automática de certificaciones | SENASANotifier |
| **Detección de endogamia** | Cálculo automático con algoritmo de Wright | CalculadorWright |
| **Detección de inconsistencias** | Validación de concordancia genética | ISAGValidator |
| **Exportación HL7 FHIR Genomics** | Interoperabilidad clínica | FHIRConverter con MolecularSequence |
| **Reconciliación periódica** | Detección y resolución de inconsistencias | ReconciliationService cada 24h |
| **Fallback asíncrono** | Resiliencia ante fallos de APIs externas | FallbackManager con jobs de reintento |
| **Crypto-shredding** | Eliminación criptográfica de datos genéticos | GestorDatosGeneticos con key rotation |

---

## 3. Mapa de Dependencias de Casos de Uso

### 3.1. Dependencias Upstream (UMA-11 depende de)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-01** | Modelo de equino identificado | Datos | La genealogía no puede asociarse a equinos existentes |
| **UMA-02** | Modelo de equino NN | Datos | La genealogía no puede asociarse a equinos NN |
| **UMA-04** | Asignación de identificadores (UELN, DID) | Integración | Fallback a asignación local o fallo del job |
| **UMA-06** | Modelo de nacimiento | Datos | Los datos de nacimiento no están disponibles |
| **UMA-09** | Gestión de nombres y alias | Datos | La genealogía no puede asociarse a nombres |
| **UMA-10** | Gestión de atributos versionados | Datos | Los atributos genéticos no pueden versionarse |
| **SHUGO IAM** | Autenticación y autorización | Seguridad | El UC no puede ejecutarse |
| **HITO** | Validación de actores y relaciones | Datos | La genealogía no puede asociarse a actores válidos |
| **KIZUSHI** | Audit trail y sellado PQC | Compliance | No hay compliance legal |
| **Laboratorios DNA** | Procesamiento de muestras | Integración | No hay procesamiento de DNA |
| **WAHO** | Validación de reglas stud book | Integración | No hay validación de pureza de raza |
| **ISAG** | Estándares de marcadores genéticos | Integración | No hay estándares de DNA |
| **SENASA** | Notificación regulatoria | Integración | No se notifica a SENASA |
| **HL7 FHIR** | Intercambio clínico | Integración | No hay interoperabilidad clínica |

### 3.2. Dependencias Downstream (Otros UCs dependen de UMA-11)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-15** | Perfil integral con genealogía | Datos | El perfil integral no muestra genealogía |
| **UMA-17** | Pasaporte de vida con certificaciones | Datos | No se pueden generar pasaportes con certificaciones |
| **UMA-18** | Transiciones de estado vital | Datos | Las transiciones no pueden usar datos genéticos |
| **WAHO Stud Book** | Documentación oficial | Compliance | No se puede validar genealogía |
| **SENASA** | Certificaciones oficiales | Compliance | No se puede notificar certificaciones |
| **Sistemas de Venta** | Certificación de pureza | Comercial | No se puede certificar pureza para venta |

### 3.3. Diagrama de Dependencias

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Upstream["Dependencias Upstream"]
        UMA01["UMA-01<br/>(Equino Identificado)"]
        UMA02["UMA-02<br/>(Equino NN)"]
        UMA04["UMA-04<br/>(Gestion IDs)"]
        UMA06["UMA-06<br/>(Registro Nacimiento)"]
        UMA09["UMA-09<br/>(Gestion Nombres)"]
        UMA10["UMA-10<br/>(Atributos Versionados)"]
        SHUGO["SHUGO IAM<br/>(Auth + AuthZ)"]
        HITO["HITO<br/>(Actores)"]
        KIZUSHI["KIZUSHI<br/>(Audit + PQC)"]
        Lab["Laboratorios DNA<br/>(Procesamiento)"]
        WAHO["WAHO<br/>(Stud Book)"]
        ISAG["ISAG<br/>(Genetic Standards)"]
        SENASA["SENASA<br/>(Regulador)"]
        HL7["HL7 FHIR<br/>(Clinico)"]
    end

    subgraph UC11["UMA-11: Gestionar Genealogia y DNA"]
        UC11Node["Gestion de Genealogia<br/>y Certificacion DNA"]
    end

    subgraph Downstream["Dependencias Downstream"]
        UMA15D["UMA-15<br/>(Perfil Integral)"]
        UMA17D["UMA-17<br/>(Pasaporte Vida)"]
        UMA18["UMA-18<br/>(Transiciones Estado)"]
        WAHOD["WAHO<br/>(Stud Book)"]
        SENASAD["SENASA<br/>(Regulador)"]
        Ventas["Sistemas de Venta<br/>(Certificacion Pureza)"]
    end

    UMA01 -->|Provee modelo de equino| UC11
    UMA02 -->|Provee modelo de equino NN| UC11
    UMA04 -->|Provee asignacion de IDs| UC11
    UMA06 -->|Provee modelo de nacimiento| UC11
    UMA09 -->|Provee modelo de nombres| UC11
    UMA10 -->|Provee modelo de atributos| UC11
    SHUGO -->|Autenticacion y autorizacion| UC11
    HITO -->|Validacion de actores| UC11
    KIZUSHI -->|Audit trail + sellado| UC11
    Lab -->|Procesa muestras DNA| UC11
    WAHO -->|Valida reglas stud book| UC11
    ISAG -->|Provee estandares geneticos| UC11
    SENASA -->|Notificacion regulatoria| UC11
    HL7 -->|Intercambio de datos clinicos| UC11

    UC11 -->|Provee genealogia para perfil| UMA15D
    UC11 -->|Provee certificaciones para pasaporte| UMA17D
    UC11 -->|Provee datos geneticos para transiciones| UMA18
    UC11 -->|Valida genealogia con stud book| WAHOD
    UC11 -->|Notifica certificaciones oficiales| SENASAD
    UC11 -->|Certifica pureza para venta| Ventas

    classDef upstream fill:#3498db,stroke:#2980b9,color:#fff
    classDef uc11 fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef downstream fill:#e74c3c,stroke:#c0392b,color:#fff

    class UMA01,UMA02,UMA04,UMA06,UMA09,UMA10,SHUGO,HITO,KIZUSHI,Lab,WAHO,ISAG,SENASA,HL7 upstream
    class UC11Node uc11
    class UMA15D,UMA17D,UMA18,WAHOD,SENASAD,Ventas downstream
```

---

## 4. Puntos de Contacto de Integración (APIs, Eventos, Datos)

### 4.1. Integración por APIs (Síncrona)

| Sistema | Endpoint | Método | Payload | Respuesta | Timeout | Fallback |
|---------|----------|--------|---------|-----------|---------|----------|
| **Laboratorio DNA** | `/v1/laboratorio/muestras` | POST | `{ prueba_id, muestra, panel_isag }` | `{ status: "recibida", trackingId }` | 5000ms | Buffer + retry |
| **Laboratorio DNA** | `/v1/laboratorio/resultados/{prueba_id}` | GET | — | `{ concordancia, marcadores }` | 5000ms | Buffer + retry |
| **WAHO** | `/v1/waho/studbook/validate` | POST | `{ genealogia, raza }` | `{ valido: boolean, reglasCumplidas }` | 1000ms | Validación local |
| **ISAG** | `/v1/isag/validate` | POST | `{ resultado, panel }` | `{ valido: boolean, marcadoresValidos }` | 500ms | Validación local |
| **SENASA** | `/v1/senasa/notificaciones/dna` | POST | `{ certificacion }` | `{ confirmation }` | 2000ms | Notificación diferida |
| **HL7 FHIR** | `/fhir/R4/MolecularSequence` | POST | `{ resourceType: "MolecularSequence", ... }` | `{ status: "created" }` | 1000ms | Exportación local |
| **SHUGO KAGI** | `/oauth2/introspect` | POST | `{ token }` | `{ active: true, claims }` | 500ms | Token cache local |
| **SHUGO TORII** | `/opa/evaluate` | POST | `{ input }` | `{ result: {allow: true} }` | 500ms | Policies cache |
| **SHUGO KIZUNA** | `/graphql` | POST | `{ query, variables }` | `{ data }` | 1000ms | Relaciones cache |
| **HITO** | `/v1/actores/relaciones` | GET | `actor_did, equino_id` | `{ relacion }` | 500ms | Relaciones cache |
| **KIZUSHI** | `/v1/audit/entries` | POST | `{ entry }` | `{ id }` | 1000ms | Buffer local + retry |
| **KIZUSHI** | `/v1/seal/events` | POST | `{ events }` | `{ ltv_archive_ref }` | 2000ms | Buffer local + retry |
| **UMA-06** | `/v1/uma06/nacimientos/{equino_id}` | GET | — | `{ nacimiento }` | 500ms | Cache local |
| **UMA-15** | `/v1/uma15/perfiles/{equino_id}/genealogia` | POST | `{ genealogia }` | `{ status: "ok" }` | 500ms | Buffer + retry |
| **UMA-17** | `/v1/uma17/pasaportes/{equino_id}/certificados` | POST | `{ certificado }` | `{ status: "ok" }` | 500ms | Buffer + retry |

### 4.2. Integración por Eventos (Asíncrona - CloudEvents)

| Evento | Topic Kafka | Consumers | Payload Clave | Retries | DLQ |
|--------|-------------|-----------|---------------|---------|-----|
| **uma.genealogia.registrada** | `uma.genealogia.registrada` | UMA-15, UMA-17, Audit | `genealogia_id`, `equino_id` | 3 | Sí |
| **uma.prueba-dna.solicitada** | `uma.prueba-dna.solicitada` | Laboratorio | `prueba_id`, `genealogia_id` | 3 | Sí |
| **uma.prueba-dna.procesada** | `uma.prueba-dna.procesada` | UMA-15, UMA-17, Audit | `prueba_id`, `resultado` | 3 | Sí |
| **uma.prueba-dna.validada** | `uma.prueba-dna.validada` | UMA-15, UMA-17, Audit | `prueba_id`, `validacion` | 3 | Sí |
| **uma.certificado.generado** | `uma.certificado.generado` | SENASA, WAHO, Audit | `certificado_id`, `prueba_id` | 3 | Sí |
| **uma.endogamia.detectada** | `uma.endogamia.detectada` | NOTIFY, Veterinario, Genetista | `genealogia_id`, `coeficiente` | 3 | Sí |
| **uma.inconsistencia.detectada** | `uma.inconsistencia.detectada` | NOTIFY, Veterinario, Genetista | `prueba_id`, `genealogia_id` | 3 | Sí |
| **uma.consentimiento.registrado** | `uma.consentimiento.registrado` | Audit, DPO | `consentimiento_id`, `equino_id` | 3 | Sí |

### 4.3. Integración por Datos (Shared Database / Data Lake)

| Tabla/Vista | Propósito | Acceso | Retención |
|-------------|-----------|--------|-----------|
| `uma.genealogias` | Estado de la genealogía | UMA-11 (RW), UMA-15 (R), UMA-17 (R) | Permanente (soft delete) |
| `uma.pruebas_dna` | Historial de pruebas DNA | UMA-11 (RW), Audit (R) | Permanente (append-only) |
| `uma.certificados_dna` | Certificados oficiales | UMA-11 (RW), Audit (R), WAHO (R) | Permanente (append-only) |
| `uma.consentimientos_dna` | Consentimientos GDPR Art. 9 | UMA-11 (RW), DPO (R) | Permanente |
| `uma.consentimiento_versiones` | Historial de versiones de consentimiento | UMA-11 (RW), DPO (R) | Permanente |
| `uma.laboratorios_dna` | Laboratorios de procesamiento | UMA-11 (RW) | Permanente |
| `uma.marcadores_geneticos` | Marcadores genéticos ISAG | UMA-11 (RW), Audit (R) | Permanente |
| `uma.coeficientes_endogamia` | Coeficientes calculados | UMA-11 (RW) | Permanente |
| `uma.resultados_concordancia` | Resultados de validación | UMA-11 (RW) | Permanente |
| `uma.paneles_isag` | Paneles ISAG utilizados | UMA-11 (RW) | Permanente |
| `uma.certificados_pureza` | Certificados de pureza | UMA-11 (RW), WAHO (R) | Permanente |
| `uma.laboratorios_certificados` | Laboratorios con certificación | UMA-11 (RW) | Permanente |
| `uma.muestras_dna` | Muestras procesadas | UMA-11 (RW) | Permanente |
| `uma.audit_entries` | Audit trail inmutable | UMA-11 (W), Audit (R) | Permanente (append-only) |
| `uma.fhir_bundles` | Bundles FHIR exportados | UMA-11 (RW), HL7 (R) | 30 días |

---

## 5. Referencias Cruzadas con Documentos del EPIC 01

| Documento | Secciones Relevantes | Relación con UMA-11 |
|-----------|----------------------|---------------------|
| `01_Requirements_Specification.md` (UMA-11) | RF-001 a RF-030, RNF-001 a RNF-015, RE-001 a RE-004 | **Fuente primaria** de requisitos funcionales y no funcionales |
| `02_Use_Case_Diagram.md` (UMA-11) | Actores, Casos de Uso | Define los actores (Veterinario, Genetista, Coordinador, Propietario, Laboratorio) y el alcance del caso de uso |
| `03_Activity_Diagram.md` (UMA-11) | Flujos de actividad | Define los flujos que UMA-11 debe implementar (registro, validación, certificación, reconciliación) |
| `04_Initial_Domain_Model.md` (UMA-11) | Entidades, VOs | Define las entidades (Genealogia, PruebaDNA, CertificadoDNA, ConsentimientoDNA, LaboratorioDNA, MarcadorGenetico) que UMA-11 manipula |
| `05_State_Machine_Diagram.md` (UMA-11) | Estados de prueba DNA, certificado, consentimiento | Define la máquina de estados (8 estados PruebaDNA, 5 estados CertificadoDNA, 5 estados ConsentimientoDNA) |
| `06_Robustness_Diagram.md` (UMA-11) | Componentes BCE | Define los componentes (GenealogiaCoordinator, CalculadorWright, LaboratorioIntegration, etc.) que UMA-11 utiliza |
| `07_Sequence_Diagram.md` (UMA-11) | Interacciones | Define la secuencia temporal de las integraciones con Laboratorios/WAHO/ISAG/SENASA/HL7 |
| `08_Final_Class_Design.md` (UMA-11) | Clases | Define las clases concretas que implementan la lógica de UMA-11 |
| `09_Modern_Artifacts.md` (UMA-11) | C4, Event Storming | Proporciona la visión arquitectónica y de eventos de UMA-11 |
| `10_UC_Specific_Data_Model.md` (UMA-11) | Tablas, Índices, Triggers | Define el esquema físico de PostgreSQL para UMA-11 |
| `11_UC_Specific_Security_Threats.md` (UMA-11) | Amenazas, Controles | Define las amenazas específicas de la gestión de genealogía y DNA y sus controles |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-11) | SLAs, Métricas | Define los targets de performance para las operaciones de UMA-11 |

---

## 6. Referencias Cruzadas con Documentos de 00_Global

| Documento | Secciones Relevantes | Relación con UMA-11 |
|-----------|----------------------|---------------------|
| `05_Data_Dictionary.md` | Diccionario de datos global | Alinea los nombres de campos y tipos de datos de la genealogía con el esquema HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP, AES-256-GCM | Define los algoritmos usados para cifrar datos genéticos y firmar eventos |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR Art. 9 | Define las políticas de retención para `uma.consentimientos_dna` y `uma.pruebas_dna` |
| `11_Privacy_Framework.md` | Marco de privacidad global | Define los controles de privacidad para el procesamiento de datos genéticos |
| `Observability_Strategy.md` | Monitoreo, Alertas, Dashboards | Define los dashboards y alertas de performance para UMA-11 |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup | Define el  RTO/RPO para las  las tablas de UMA-11 y la estrategia de checkpointing |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura | Define los costos de los recursos de UMA-11 (S3 WORM, KIZUSHI, GPU para ML) |
| `Compliance_Framework.md` | Marco regulatorio | Alinea UMA-11 con GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346 |

---

## 7. Referencias Cruzadas con Estándares Externos

| Estándar | Organización | URL | Aplicación en UMA-11 |
|----------|--------------|-----|----------------------|
| **TOGAF** | The Open Group | https://www.opengroup.org/togaf | Arquitectura empresarial y contexto del UC |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos y trazabilidad |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento informado |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido (crypto-shredding) |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación genealogía-microchip |
| **UELN Standard** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Trazabilidad histórica de genealogía |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos genéticos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Asignación de DIDs a audit trail |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Algoritmos de firma PQC para sellado |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation de eventos |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps de eventos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad de audit trail |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad de audit trail |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

---

## 8. Matriz de Artefactos vs. Requisitos

### 8.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-030 | RNF-001 a RNF-006 | 100% |
| **C4 Containers** | RF-001 a RF-030 | RNF-001 a RNF-015 | 100% |
| **C4 Components** | RF-001 a RF-030 | RNF-001 a RNF-015 | 100% |
| **Event Storming** | RF-001 a RF-030 | RNF-004, RNF-007, RNF-008, RNF-010 | 100% |
| **Data Flow** | RF-001 a RF-030 | RNF-004 a RNF-008 | 100% |
| **Dependency Map** | RF-001 a RF-030 | RNF-001 a RNF-015 | 100% |

### 8.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Veterinario | Genetista | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-----------:|:---------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ❌ | ❌ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ | ❌ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Dependency Map** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Principal audiencia, ⚠️ = Audiencia secundaria, ❌ = No relevante

---

## 9. Trazabilidad Completa

### 9.1. Trazabilidad hacia Atrás (Backward)

| Elemento de UMA-11 | Origen |
|--------------------|--------|
| **Registro de Genealogía** | `03_Activity_Diagram.md` (Flujo de registro), `01_Requirements_Specification.md` (RF-001 a RF-005) |
| **Pruebas de DNA** | `03_Activity_Diagram.md` (Flujo de solicitud), `01_Requirements_Specification.md` (RF-006 a RF-012) |
| **Validación Multi-Nivel** | `03_Activity_Diagram.md` (Flujo de validación), `01_Requirements_Specification.md` (RF-002, RF-009, RF-011, RF-012) |
| **Cálculo de Endogamia** | `03_Activity_Diagram.md` (Flujo de cálculo), `01_Requirements_Specification.md` (RF-013, RF-014) |
| **Certificación de Pureza** | `03_Activity_Diagram.md` (Flujo de certificación), `01_Requirements_Specification.md` (RF-021, RF-022) |
| **Consentimiento Explícito** | `03_Activity_Diagram.md` (Flujo de consentimiento), `01_Requirements_Specification.md` (RF-023, RF-024) |
| **Cifrado de Datos Genéticos** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 9), `01_Requirements_Specification.md` (RF-027) |
| **Historial Inmutable** | `05_State_Machine_Diagram.md` (Estados de prueba/certificado), `01_Requirements_Specification.md` (RF-015, RF-017, RF-018) |
| **Sincronización con Laboratorios** | `07_Sequence_Diagram.md` (Integración con laboratorios), `01_Requirements_Specification.md` (RF-008, RF-029) |
| **Validación con WAHO/ISAG** | `07_Sequence_Diagram.md` (Validación regulatoria), `01_Requirements_Specification.md` (RF-009, RF-021, RF-027) |
| **Notificación a SENASA** | `07_Sequence_Diagram.md` (Notificación regulatoria), `01_Requirements_Specification.md` (RF-028) |
| **Exportación HL7 FHIR Genomics** | `08_Final_Class_Design.md` (FHIRConverter), `01_Requirements_Specification.md` (RF-030) |
| **Crypto-Shredding** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 17), `01_Requirements_Specification.md` (RF-023, RF-024) |
| **Fallback Asíncrono** | `09_Modern_Artifacts.md` (Async Processing), `01_Requirements_Specification.md` (RF-026) |
| **Reconciliación Periódica** | `12_UC_Specific_Performance_Benchmarks.md` (Reconciliation benchmarks) |
| **Prevención de Fraude** | `11_UC_Specific_Security_Threats.md` (Amenazas de fraude), `01_Requirements_Specification.md` (RF-015) |
| **Integración Bidireccional** | `07_Sequence_Diagram.md` (Notificación a Laboratorios/WAHO/ISAG/SENASA), `01_Requirements_Specification.md` (RF-025, RF-026, RF-028) |

### 9.2. Trazabilidad hacia Adelante (Forward)

| Elemento de UMA-11 | Destino |
|--------------------|---------|
| **Registro de Genealogía** | `13_Test_Strategy_and_Acceptance.md` (Tests de registro), Repositorio (Implementación de registro) |
| **Pruebas de DNA** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con laboratorios) |
| **Validación Multi-Nivel** | `13_Test_Strategy_and_Acceptance.md` (Tests de validación), Repositorio (Implementación de validadores) |
| **Cálculo de Endogamia** | `13_Test_Strategy_and_Acceptance.md` (Tests de algoritmo de Wright) |
| **Certificación de Pureza** | `13_Test_Strategy_and_Acceptance.md` (Tests de certificación WAHO) |
| **Consentimiento Explícito** | `13_Test_Strategy_and_Acceptance.md` (Tests de consentimiento GDPR Art. 9) |
| **Cifrado de Datos Genéticos** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |
| **Historial Inmutable** | `13_Test_Strategy_and_Acceptance.md` (Tests de audit trail) |
| **Sincronización con Laboratorios** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con laboratorios) |
| **Validación con WAHO/ISAG** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración regulatoria) |
| **Notificación a SENASA** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con SENASA) |
| **Exportación HL7 FHIR Genomics** | `13_Test_Strategy_and_Acceptance.md` (Tests de interoperabilidad), Certificación HL7 |
| **Crypto-Shredding** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |
| **Fallback Asíncrono** | `13_Test_Strategy_and_Acceptance.md` (Tests de jobs y checkpoints) |
| **Reconciliación Periódica** | `13_Test_Strategy_and_Acceptance.md` (Tests de reconciliación) |
| **Prevención de Fraude** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de Security |
| **Integración Bidireccional** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración) |

### 9.3. Diagrama de Trazabilidad

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Requisitos["Requisitos de Negocio"]
        REQ01["RF-001 a RF-030<br/>(Requisitos Funcionales)"]
        REQ02["RNF-001 a RNF-015<br/>(Requisitos No Funcionales)"]
        REQ03["RE-001 a RE-004<br/>(Requisitos Eticos)"]
    end

    subgraph Diseno["Diseño"]
        UC["02_Use_Case_Diagram.md"]
        ACT["03_Activity_Diagram.md"]
        DM["04_Initial_Domain_Model.md"]
        SM["05_State_Machine_Diagram.md"]
        RD["06_Robustness_Diagram.md"]
        SD["07_Sequence_Diagram.md"]
        CD["08_Final_Class_Design.md"]
        MA["09_Modern_Artifacts.md"]
    end

    subgraph Implementacion["Implementación"]
        DB["10_UC_Specific_Data_Model.md"]
        SEC["11_UC_Specific_Security_Threats.md"]
        PERF["12_UC_Specific_Performance_Benchmarks.md"]
        CODE["Repositorio de Código"]
    end

    subgraph Validacion["Validación"]
        TEST["13_Test_Strategy_and_Acceptance.md"]
        BDD["14_Acceptance_Criteria_BDD.md"]
        UAT["User Acceptance Testing"]
    end

    REQ01 --> UC
    REQ01 --> ACT
    REQ01 --> DM
    REQ02 --> SM
    REQ02 --> RD
    REQ02 --> SD
    REQ03 --> MA

    UC --> RD
    ACT --> SD
    DM --> CD
    SM --> CD
    RD --> SD
    SD --> CD
    CD --> MA

    MA --> DB
    MA --> SEC
    MA --> PERF
    CD --> CODE

    DB --> TEST
    SEC --> TEST
    PERF --> TEST
    CODE --> TEST
    TEST --> BDD
    BDD --> UAT

    classDef req fill:#3498db,stroke:#2980b9,color:#fff
    classDef design fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef impl fill:#f39c12,stroke:#d35400,color:#fff
    classDef valid fill:#e74c3c,stroke:#c0392b,color:#fff

    class REQ01,REQ02,REQ03 req
    class UC,ACT,DM,SM,RD,SD,CD,MA design
    class DB,SEC,PERF,CODE impl
    class TEST,BDD,UAT valid
```

---

## 10. ADRs de Contexto e Integración

### 10.1. ADR-CTX-UC11-001: Integración Event-Driven con Laboratorios/WAHO/ISAG/SENASA

- **Estado**: ✅ Accepted
- **Contexto**: La gestión de genealogía y DNA requiere actualizar Laboratorios, WAHO, ISAG y SENASA de forma consistente y escalable.
- **Decisión**: Utilizar integración event-driven (Kafka) para notificar cambios de genealogía, con fallback a APIs síncronas si es necesario.
- **Consecuencias**:
  - ✅ Mejor performance y escalabilidad para volúmenes masivos
  - ✅ Desacoplamiento de los sistemas de Laboratorios/WAHO/ISAG/SENASA
  - ⚠️ Mayor complejidad en el manejo de estados (eventual consistency)
  - ⚠️ Necesidad de mecanismos de reconciliación y DLQ

### 10.2. ADR-CTX-UC11-002: Fallback Asíncrono para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de Laboratorios, WAHO, ISAG y SENASA pueden ser lentas o estar inactivas, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Si la sincronización supera los 5000ms (Laboratorio), 1000ms (WAHO), 500ms (ISAG) o 2000ms (SENASA), el sistema acepta la operación localmente y delega la sincronización a un job en segundo plano con reintentos.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de servicios externos
  - ⚠️ Requiere un mecanismo robusto de reintento y reconciliación
  - ⚠️ Posible estado intermedio de "pendiente" que debe gestionarse

### 10.3. ADR-CTX-UC11-003: Reconciliación Periódica con Sistemas Externos

- **Estado**: ✅ Accepted
- **Contexto**: Los datos locales pueden divergir de los datos en Laboratorios, WAHO, ISAG y SENASA, requiriendo reconciliación periódica.
- **Decisión**: Implementar ReconciliationService que ejecuta reconciliación cada 24 horas con Laboratorios, WAHO, ISAG y SENASA.
- **Consecuencias**:
  - ✅ Consistencia eventual garantizada
  - ✅ Detección temprana de inconsistencias
  - ✅ Cumplimiento regulatorio
  - ⚠️ Overhead de reconciliación
  - ⚠️ Requiere scheduling periódico
  - ⚠️ Necesita monitoring de reconciliación

### 10.4. ADR-CTX-UC11-004: Umbrales y Paneles Configurables y Versionados

- **Estado**: ✅ Accepted
- **Contexto**: Los umbrales de endogamia y los paneles ISAG cambian con el tiempo y varían por raza.
- **Decisión**: Mantener umbrales y paneles en configuración externa actualizable sin redeploy, con versionado.
- **Consecuencias**:
  - ✅ Flexibilidad para actualizar umbrales y paneles sin cambios de código
  - ✅ Soporte para múltiples configuraciones por raza
  - ⚠️ Requiere proceso de actualización
  - ⚠️ Posibles falsos positivos que requieren revisión manual

### 10.5. ADR-CTX-UC11-005: Validación Multi-Nivel en Cadena

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples validaciones (aciclicidad, existencia padres, concordancia ISAG, pureza WAHO) deben ejecutarse en un orden específico para proporcionar feedback claro.
- **Decisión**: Implementar Chain of Responsibility pattern para validaciones en orden: Aciclicidad → Existencia Padres → Concordancia ISAG → Pureza WAHO.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ⚠️ Latencia ligeramente mayor (~500ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones

### 10.6. ADR-CTX-UC11-006: Cifrado AES-256-GCM para Datos Genéticos, Consentimientos y Muestras DNA

- **Estado**: ✅ Accepted
- **Contexto**: Los datos genéticos, consentimientos y muestras DNA son sensibles (GDPR Art. 9) y requieren protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para datos genéticos, consentimientos y muestras DNA en reposo.
- **Consecuencias**:
  - ✅ Protección de datos genéticos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management estricto

### 10.7. ADR-CTX-UC11-007: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de Laboratorios, WAHO, ISAG, SENASA, HL7 FHIR y UMA-06/15/17 pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para Laboratorio, WAHO, ISAG, SENASA, HL7, KIZUSHI, Reconciliation y Job Scheduler.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 10.8. ADR-CTX-UC11-008: Distributed Locks para Certificaciones y Reconciliación

- **Estado**: ✅ Accepted
- **Contexto**: Las operaciones de certificación y reconciliación podrían ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para certificaciones y 1h para reconciliación para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de colisiones de certificación/reconciliación
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 10.9. ADR-CTX-UC11-009: Firma Digital Obligatoria para Veterinario y Genetista

- **Estado**: ✅ Accepted
- **Contexto**: Las operaciones críticas de toma de muestra y certificación de pureza son sensibles y deben protegerse contra suplantación.
- **Decisión**: Requerir firma digital válida del Veterinario (toma de muestra) y del Genetista (certificación de pureza) antes de procesar operaciones críticas.
- **Consecuencias**:
  - ✅ Máxima seguridad para operaciones críticas
  - ✅ Prevención de fraude y suplantación
  - ⚠️ Fricción adicional para el Veterinario y Genetista
  - ⚠️ Requiere UX clara para el flujo de firma

### 10.10. ADR-CTX-UC11-010: Historial Append-Only con Firmas PQC

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios de genealogía y las certificaciones son vectores comunes de fraude en el mundo ecuestre (manipulación de historial, falsificación de pureza).
- **Decisión**: Cada cambio de genealogía y certificación debe ser sellado en KIZUSHI con PQC + LTV, haciendo imposible su alteración o eliminación sin dejar rastro.
- **Consecuencias**:
  - ✅ Prevención máxima de fraude y suplantación
  - ✅ Cumplimiento de no repudio legal
  - ⚠️ Overhead de performance mínimo por el sellado criptográfico (~500ms)
  - ⚠️ Dependencia crítica de KIZUSHI

---

## 11. Riesgos de Contexto e Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC11-001** | Fallo masivo de APIs Laboratorios/WAHO/ISAG/SENASA durante sincronización | 3 | 4 | 12 | Fallback a validación local + jobs de reconciliación | Integration Lead |
| **RISK-CTX-UC11-002** | Fuga de datos genéticos | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-CTX-UC11-003** | Fuga de historial de pruebas DNA | 2 | 5 | 10 | Append-only + PQC + access control | Security Lead |
| **RISK-CTX-UC11-004** | Laboratorios/WAHO/ISAG/SENASA no disponible | 3 | 4 | 12 | Multi-API + fallback asíncrono | SRE Lead |
| **RISK-CTX-UC11-005** | HL7 FHIR no disponible | 3 | 3 | 9 | Exportación local + fallback | Integration Lead |
| **RISK-CTX-UC11-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CTX-UC11-007** | Paneles ISAG desactualizados | 3 | 3 | 9 | Proceso de actualización periódica + alertas | Data Architect |
| **RISK-CTX-UC11-008** | Intento de fraude con manipulación de genealogía | 1 | 5 | 5 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-CTX-UC11-009** | Race condition en registro de genealogía concurrente | 3 | 4 | 12 | Optimistic locking + distributed locks | Architect |
| **RISK-CTX-UC11-010** | Timeout de integración con laboratorios | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-CTX-UC11-011** | Pérdida de prueba DNA en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-CTX-UC11-012** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-CTX-UC11-013** | Inconsistencia entre genealogía y resultados de DNA | 3 | 4 | 12 | Validación de consistencia + alertas | QA Lead |
| **RISK-CTX-UC11-014** | Bypass de firma digital | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-CTX-UC11-015** | Exposición de datos genéticos en consentimiento | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-CTX-UC11-016** | Modelos ML envenenados | 2 | 4 | 8 | Validación de datos de entrenamiento + monitoring | Data Scientist |
| **RISK-CTX-UC11-017** | Falsos positivos en detección de endogamia | 3 | 3 | 9 | Umbrales configurables + validación genetista | Data Scientist |
| **RISK-CTX-UC11-018** | Incompatibilidad con HL7 FHIR Genomics | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-CTX-UC11-019** | Performance degradada con genealogías profundas | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-CTX-UC11-020** | Reglas de WAHO cambian sin aviso | 3 | 3 | 9 | Monitoreo de cambios + actualización de reglas | Integration Lead |

---

## 12. Referencias Cruzadas de Herramientas

### 12.1. Herramientas de Desarrollo y Testing

| Categoría | Herramienta | Uso en UMA-11 |
|-----------|-------------|---------------|
| **Load Testing** | k6, Artillery | Pruebas de carga de endpoints de genealogía y procesamiento |
| **Database Benchmarking** | pgbench | Pruebas de performance de queries de genealogía y reconciliación |
| **Sandbox Testing** | Custom tools | Pruebas de aislamiento y límites de recursos de certificaciones |
| **Observability** | OpenTelemetry, Prometheus, Grafana | Monitoreo de métricas de genealogía, checkpoints y fallbacks |

### 12.2. Herramientas de Documentación y Modelado

| Categoría | Herramienta | Uso en UMA-11 |
|-----------|-------------|---------------|
| **Diagramming** | Mermaid, Lucidchart, draw.io | Diagramas de contexto, dependencias y flujos de valor |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

### 12.3. Herramientas de Integración

| Categoría | Herramienta | Uso en UMA-11 |
|-----------|-------------|---------------|
| **API Gateway** | Kong, AWS API Gateway | Routing, rate limiting, WAF |
| **Event Streaming** | Apache Kafka | Publicación y consumo de eventos de dominio |
| **Cache** | Redis | Circuit breakers, distributed locks, checkpoints |
| **Storage** | AWS S3 | Almacenamiento inmutable de datos genéticos, muestras, certificados y LTV Archives |
| **Cryptography** | AWS KMS, HashiCorp Vault | Gestión de claves de cifrado |
| **ML Platform** | TensorFlow, PyTorch | Detección de endogamia e inconsistencia |
| **FHIR Server** | HAPI FHIR, Microsoft FHIR Server | Intercambio de datos genómicos |

---

## 13. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del documento de Contexto y Referencias Cruzadas para UMA-11, incluyendo mapa de dependencias, puntos de contacto de integración, referencias cruzadas con EPIC 01, 00_Global y estándares externos, matriz de artefactos, trazabilidad, 10 ADRs de contexto/integración y 20 riesgos |

---

## 14. Anexos

- **Anexo A:** Diagrama de Flujo de Valor en Mermaid (source code)
- **Anexo B:** Mapa de Dependencias de Casos de Uso en Mermaid (source code)
- **Anexo C:** Especificación de Eventos CloudEvents para UMA-11
- **Anexo D:** OpenAPI Specification para endpoints de integración con Laboratorios/WAHO/ISAG/SENASA/HL7
- **Anexo E:** Lista de Laboratorios DNA Certificados
- **Anexo F:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo G:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo H:** Lista de Umbrales Configurables para Alertas de Endogamia
- **Anexo I:** Lista de Paneles ISAG Soportados
- **Anexo J:** Matriz de Consanguinidad Permitida por Raza
- **Anexo K:** Procedimiento de Reconciliación con Laboratorios/WAHO/ISAG/SENASA
- **Anexo L:** Procedimiento de Fallback Asíncrono
- **Anexo M:** Procedimiento de Rollback Transaccional de Certificación
- **Anexo N:** TOGAF Architecture Framework
- **Anexo O:** ISO/IEC/IEEE 29148 - Systems and software engineering
- **Anexo P:** HL7 FHIR R4 Genomics Specification
- **Anexo Q:** ISAG 2023 Panel Specification
- **Anexo R:** WAHO Stud Book Rules
- **Anexo S:** GDPR Art. 5, 7, 9, 16, 17, 20
- **Anexo T:** ISO 11784/11785 Standard
- **Anexo U:** UELN Standard (WAHO)
- **Anexo V:** SENASA Resolución 211/2019
- **Anexo W:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo X:** W3C DID Core Specification
- **Anexo Y:** RFC 3126 - Long-Term Validation
- **Anexo Z:** RFC 3161 - Timestamps
- **Anexo AA:** ISO 27001 - Security Management
- **Anexo AB:** SOC 2 Type II - Security Controls
- **Anexo AC:** Wright's Coefficient of Inbreeding
- **Anexo AD:** Lista de Laboratorios DNA Oficiales
- **Anexo AE:** Lista de WAHO Stud Book Officials
- **Anexo AF:** Lista de ISAG Standards
- **Anexo AG:** Configuración de Firma Digital para Veterinarios y Genetistas
- **Anexo AH:** Plantilla de Consentimiento para Pruebas de DNA
- **Anexo AI:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AJ:** Procedimiento de Auditoría de Integridad de Genealogía
- **Anexo AK:** Procedimiento de Recovery de Certificados
- **Anexo AL:** Procedimiento de Notificación de Breach de Datos Genéticos
- **Anexo AM:** Procedimiento de Notificación de Breach de Consentimientos
- **Anexo AN:** Procedimiento de Validación de Modelos ML
- **Anexo AO:** Procedimiento de Testing Adversarial de Modelos ML
- **Anexo AP:** Procedimiento de Crypto-Shredding

---

<div align="center">
<i>馬 — "Caballo" — Contexto e integración como pilares de la gestión de genealogía y certificación genética exitosa en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene el contexto del EPIC y las referencias cruzadas del UC UMA-11. Acceso obligatorio para Enterprise Architects, Product Owners, Integration Leads, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>