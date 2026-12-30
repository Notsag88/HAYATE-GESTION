# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Enterprise Architects, Product Owners, Integration Leads, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** TOGAF, ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
> **Mermaid Version:** 11.x (flowchart con subgraphs)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del UC10 en el EPIC 01](#2-contexto-del-uc10-en-el-epic-01)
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

Este documento **EPIC Context and Cross References** establece el **contexto arquitectónico y de negocio** del caso de uso **UMA-10: Actualizar Atributos con Versionado** dentro del ecosistema HAYATE. Define las **dependencias upstream y downstream**, los **puntos de contacto de integración** (APIs, eventos de dominio, flujos de datos) y las **referencias cruzadas** exhaustivas con todos los artefactos del proyecto y estándares externos aplicables.

A diferencia de los UCs operativos (UMA-01 a UMA-09), UC10 actúa como el **sistema de gestión de evolución temporal de atributos clínicos y operativos** que permite a los santuarios mantener la integridad, trazabilidad y compliance regulatorio de los atributos de los equinos a lo largo de su vida, con garantías de:

1. **No pérdida de información histórica** durante cambios de atributos
2. **Mantenimiento de la integridad referencial** (equinos, atributos, versiones, alertas)
3. **Aplicación de reglas de negocio actuales** (rangos, unidades UCUM, coherencia temporal)
4. **Protección de datos sensibles** (justificaciones, atributos clínicos) según GDPR Art. 5, 7, 16 y 20
5. **Recuperación ante fallos masivos** (rollback transaccional, reconciliación)
6. **Prevención de fraude** mediante auditoría criptográfica con PQC + LTV
7. **Detección proactiva de problemas** mediante ML (anomalías y tendencias)
8. **Interoperabilidad clínica** mediante HL7 FHIR R4

### 1.2. Propósito

1. **Situar UMA-10** en el contexto global del EPIC 01 y la arquitectura empresarial
2. **Mapear dependencias** críticas con otros UCs (UMA-01 a UMA-20)
3. **Definir contratos de integración** claros (endpoints, payloads, eventos CloudEvents)
4. **Establecer trazabilidad** bidireccional desde requisitos de negocio hasta implementación y pruebas
5. **Documentar decisiones arquitectónicas** (ADRs) que impactan el contexto y la integración
6. **Identificar y mitigar riesgos** de integración y contexto
7. **Facilitar la comunicación** entre equipos de negocio, desarrollo, datos, legal y compliance

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del UC10** en el EPIC 01 con flujo de valor
- ✅ **Mapa de dependencias** de casos de uso (upstream y downstream)
- ✅ **Puntos de contacto** de integración (APIs, eventos, datos)
- ✅ **Referencias cruzadas** con todos los documentos del EPIC 01 y 00_Global
- ✅ **Referencias cruzadas** con estándares externos (HL7 FHIR, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16, 20)
- ✅ **Matriz de artefactos** vs. requisitos
- ✅ **Trazabilidad completa** (hacia atrás y adelante)
- ✅ **10 ADRs** específicos de contexto e integración
- ✅ **15 riesgos** específicos de contexto e integración

### 1.4. No Alcance

- ❌ Detalles de implementación de código (→ repositorio)
- ❌ Configuración de infraestructura de red (→ `Integration_Guide.md`)
- ❌ Scripts de migración de datos detallados (→ `11_Import_Migration_Strategy.md`)
- ❌ Modelo de datos de KIDŌ Engine (→ documento específico de KIDŌ)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: 26 RFs + 15 RNFs + 6 REs |
| `10_UC_Specific_Data_Model.md` (UMA-10) | **Complementa**: Estructura de datos y flujos |
| `11_UC_Specific_Security_Threats.md` (UMA-10) | **Complementa**: Amenazas a integraciones |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-10) | **Complementa**: SLAs y métricas de integración |

---

## 2. Contexto del UC10 en el EPIC 01

### 2.1. Rol Estratégico de UMA-10

UMA-10 es el **sistema de gestión de evolución temporal de atributos** crítico del EPIC 01. Mientras que los UCs operativos (UMA-01 a UMA-09) gestionan el ciclo de vida diario de los equinos, UMA-10 permite la **gestión versionada, histórica y segura** de los atributos clínicos y operativos de cada equino, garantizando que:

1. **No se pierda información histórica** durante cambios de atributos
2. **Se mantenga la integridad referencial** (equinos, atributos, versiones, alertas)
3. **Se apliquen las reglas de negocio actuales** (rangos, unidades UCUM, coherencia temporal)
4. **Se protejan los datos sensibles** (justificaciones, atributos clínicos) según GDPR Art. 5, 7, 16, 20
5. **Se permita la recuperación** ante fallos masivos (rollback transaccional, reconciliación)
6. **Se detecten problemas proactivamente** mediante ML (anomalías y tendencias)
7. **Se garantice la interoperabilidad** clínica mediante HL7 FHIR R4

### 2.2. Flujo de Valor en el EPIC 01

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Fuentes["Fuentes de Datos"]
        Vet["Veterinario<br/>(Registra atributos<br/>clinicos)"]
        Coord["Coordinador<br/>(Gestiona atributos<br/>operativos)"]
        Prop["Propietario<br/>(Consulta y exporta<br/>historial)"]
    end

    subgraph UC10["UMA-10: Actualizar Atributos con Versionado"]
        Val["Validacion<br/>Multi-Nivel"]
        Version["Versionado<br/>Temporal"]
        Audit["Auditoria<br/>Criptografica"]
        ML["Deteccion ML<br/>(Anomalias + Tendencias)"]
        Sync["Sincronizacion<br/>UMA-15/17/SENASA"]
        Export["Exportacion<br/>HL7 FHIR"]
        Fallback["Fallback<br/>Asincrono"]
        Reconcile["Reconciliacion<br/>Periodica"]
    end

    subgraph Core["Core Identity (UMA-01 a UMA-09)"]
        note1["Identidad establecida,<br/>listo para gestion de atributos"]
    end

    subgraph Downstream["Perfil Integral y Pasaporte (UMA-15, UMA-17)"]
        note2["Atributos disponibles para<br/>perfil integral y pasaportes"]
    end

    Vet --> Val
    Coord --> Val
    Prop --> Val
    Val --> Version
    Version --> Audit
    Audit --> ML
    ML --> Sync
    Sync --> Export
    Sync --> Fallback
    Fallback --> Reconcile
    Reconcile --> Core
    Core --> Downstream

    classDef source fill:#3498db,stroke:#2980b9,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef core fill:#f39c12,stroke:#d35400,color:#fff
    classDef downstream fill:#e74c3c,stroke:#c0392b,color:#fff

    class Vet,Coord,Prop source
    class Val,Version,Audit,ML,Sync,Export,Fallback,Reconcile process
    class Core core
    class Downstream downstream
```

### 2.3. Garantías de UMA-10

| Garantía | Descripción | Implementación |
|----------|-------------|----------------|
| **Integridad referencial** | Atributos, versiones, alertas asociados correctamente | Foreign keys + constraints |
| **Protección de justificaciones** | Justificaciones cifradas con AES-256-GCM | Triggers de cifrado automático |
| **Recuperación ante fallos** | Rollback transaccional completo | Unit of Work pattern |
| **Audit trail inmutable** | Todas las operaciones registradas con firmas PQC | Append-only tables + KIZUSHI |
| **Consentimiento explícito** | Firma digital obligatoria para atributos críticos | FirmaDigitalValidator + justificación cifrada |
| **Validación multi-nivel** | Rangos, unidades, coherencia temporal, coherencia entre atributos | ValidadorAtributos con chain of responsibility |
| **Historial inmutable** | Preservación completa de versiones | Versiones append-only |
| **Sincronización con UMA-15/17** | Integración bidireccional con APIs externas | Sincronizadores con circuit breakers |
| **Notificación a SENASA** | Notificación automática de cambios críticos | NotificadorSENASA con fallback |
| **Detección ML** | Anomalías y tendencias detectadas proactivamente | DetectorAnomalias, DetectorTendencias |
| **Exportación HL7 FHIR** | Interoperabilidad clínica | FHIRConverter con validación de schema |
| **Reconciliación periódica** | Detección y resolución de inconsistencias | ReconciliationService cada 24h |
| **Fallback asíncrono** | Resiliencia ante fallos de APIs externas | FallbackManager con jobs de reintento |

---

## 3. Mapa de Dependencias de Casos de Uso

### 3.1. Dependencias Upstream (UMA-10 depende de)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-01** | Modelo de equino identificado | Datos | Los atributos no pueden asociarse a equinos existentes |
| **UMA-02** | Modelo de equino NN | Datos | Los atributos no pueden asociarse a equinos NN |
| **UMA-03** | Reglas de regularización de identificadores | Regla de Negocio | Los atributos no se regularizan correctamente |
| **UMA-04** | Asignación de identificadores (UELN, DID) | Integración | Fallback a asignación local o fallo del job |
| **UMA-05** | Detección de duplicados de equinos | Integración | Fallback a detección local heurística |
| **UMA-06** | Modelo de nacimiento | Datos | Los atributos de nacimiento no están disponibles |
| **UMA-07** | Importación masiva de equinos legacy | Datos | Los equinos legacy no tienen atributos asociados |
| **UMA-08** | Gestión multimedia de fotos | Datos | Las fotos no pueden asociarse a atributos |
| **UMA-09** | Gestión de nombres y alias | Datos | Los atributos no pueden asociarse a nombres |
| **SHUGO IAM** | Autenticación y autorización | Seguridad | El UC no puede ejecutarse |
| **HITO** | Validación de actores y relaciones | Datos | Los atributos no pueden asociarse a actores válidos |
| **KIZUSHI** | Audit trail y sellado PQC | Compliance | No hay compliance legal |
| **UMA-15** | Perfil integral | Integración | Los atributos no se sincronizan con el perfil |
| **UMA-17** | Pasaporte de vida | Integración | Los atributos críticos no se sincronizan con el pasaporte |
| **SENASA** | Notificación regulatoria | Integración | No se notifica a SENASA |
| **HL7 FHIR** | Intercambio clínico | Integración | No hay interoperabilidad clínica |

### 3.2. Dependencias Downstream (Otros UCs dependen de UMA-10)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-15** | Perfil integral con atributos | Datos | El perfil integral no muestra atributos actualizados |
| **UMA-17** | Pasaporte de vida con atributos | Datos | No se pueden generar pasaportes con atributos |
| **UMA-18** | Transiciones de estado vital | Datos | Las transiciones no pueden usar atributos actualizados |
| **SENASA** | Documentación oficial | Compliance | No se puede notificar a SENASA |
| **Sistemas Clínicos Externos** | Intercambio HL7 FHIR | Integración | No hay interoperabilidad clínica |

### 3.3. Diagrama de Dependencias

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Upstream["Dependencias Upstream"]
        UMA01["UMA-01<br/>(Equino Identificado)"]
        UMA02["UMA-02<br/>(Equino NN)"]
        UMA03["UMA-03<br/>(Regularizacion)"]
        UMA04["UMA-04<br/>(Gestion IDs)"]
        UMA05["UMA-05<br/>(Deteccion Duplicados)"]
        UMA06["UMA-06<br/>(Registro Nacimiento)"]
        UMA07["UMA-07<br/>(Importacion Masiva)"]
        UMA08["UMA-08<br/>(Resena Grafica)"]
        UMA09["UMA-09<br/>(Gestion Nombres)"]
        SHUGO["SHUGO IAM<br/>(Auth + AuthZ)"]
        HITO["HITO<br/>(Actores)"]
        KIZUSHI["KIZUSHI<br/>(Audit + PQC)"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA17["UMA-17<br/>(Pasaporte Vida)"]
        SENASA["SENASA<br/>(Regulador)"]
        HL7["HL7 FHIR<br/>(Clinico)"]
    end

    subgraph UC10["UMA-10: Actualizar Atributos con Versionado"]
        UC10Node["Gestion de Atributos<br/>Versionados"]
    end

    subgraph Downstream["Dependencias Downstream"]
        UMA15D["UMA-15<br/>(Perfil Integral)"]
        UMA17D["UMA-17<br/>(Pasaporte Vida)"]
        UMA18["UMA-18<br/>(Transiciones Estado)"]
        SENASAD["SENASA<br/>(Regulador)"]
        HL7D["HL7 FHIR<br/>(Sistemas Clinicos)"]
    end

    UMA01 -->|Provee modelo de equino| UC10
    UMA02 -->|Provee modelo de equino NN| UC10
    UMA03 -->|Provee reglas de regularizacion| UC10
    UMA04 -->|Provee asignacion de IDs| UC10
    UMA05 -->|Provee deteccion de duplicados| UC10
    UMA06 -->|Provee modelo de nacimiento| UC10
    UMA07 -->|Provee equinos legacy| UC10
    UMA08 -->|Provee modelo multimedia| UC10
    UMA09 -->|Provee modelo de nombres| UC10
    SHUGO -->|Autenticacion y autorizacion| UC10
    HITO -->|Validacion de actores| UC10
    KIZUSHI -->|Audit trail + sellado| UC10
    UMA15 -->|Sincronizacion de atributos| UC10
    UMA17 -->|Sincronizacion de atributos criticos| UC10
    SENASA -->|Notificacion de cambios criticos| UC10
    HL7 -->|Intercambio de datos clinicos| UC10

    UC10 -->|Provee atributos para perfil| UMA15D
    UC10 -->|Provee atributos para pasaporte| UMA17D
    UC10 -->|Provee atributos para transiciones| UMA18
    UC10 -->|Notifica cambios criticos| SENASAD
    UC10 -->|Exporta historial clinico| HL7D

    classDef upstream fill:#3498db,stroke:#2980b9,color:#fff
    classDef uc10 fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef downstream fill:#e74c3c,stroke:#c0392b,color:#fff

    class UMA01,UMA02,UMA03,UMA04,UMA05,UMA06,UMA07,UMA08,UMA09,SHUGO,HITO,KIZUSHI,UMA15,UMA17,SENASA,HL7 upstream
    class UC10Node uc10
    class UMA15D,UMA17D,UMA18,SENASAD,HL7D downstream
```

---

## 4. Puntos de Contacto de Integración (APIs, Eventos, Datos)

### 4.1. Integración por APIs (Síncrona)

| Sistema | Endpoint | Método | Payload | Respuesta | Timeout | Fallback |
|---------|----------|--------|---------|-----------|---------|----------|
| **UMA-15** | `/v1/uma15/perfiles/{equino_id}/atributos` | POST | `{ atributo_id, version_id, valor }` | `{ status: "ok" }` | 500ms | Buffer + retry |
| **UMA-17** | `/v1/uma17/pasaportes/{equino_id}/atributos` | POST | `{ atributo_id, version_id, valor }` | `{ status: "ok" }` | 500ms | Buffer + retry |
| **SENASA** | `/v1/senasa/notificaciones/atributos` | POST | `{ equino_id, atributo_id, cambio }` | `{ confirmation: "..." }` | 2000ms | Notificación diferida |
| **HL7 FHIR** | `/fhir/R4/Observation` | POST | `{ resourceType: "Observation", ... }` | `{ status: "created" }` | 1000ms | Exportación local |
| **SHUGO KAGI** | `/oauth2/introspect` | POST | `{ token: "..." }` | `{ active: true, claims: {...} }` | 500ms | Token cache local |
| **SHUGO TORII** | `/opa/evaluate` | POST | `{ input: {...} }` | `{ result: {allow: true} }` | 500ms | Policies cache |
| **SHUGO KIZUNA** | `/graphql` | POST | `{ query: "...", variables: {...} }` | `{ data: {...} }` | 1000ms | Relaciones cache |
| **HITO** | `/v1/actores/relaciones` | GET | `actor_did, equino_id` | `{ relacion: "veterinario" }` | 500ms | Relaciones cache |
| **KIZUSHI** | `/v1/audit/entries` | POST | `{ entry: {...} }` | `{ id: "..." }` | 1000ms | Buffer local + retry |
| **KIZUSHI** | `/v1/seal/events` | POST | `{ events: [...] }` | `{ ltv_archive_ref: "..." }` | 2000ms | Buffer local + retry |
| **UMA-01** | `/v1/uma01/equinos/{id}` | GET | — | `{ equino: {...} }` | 500ms | Cache local |
| **UMA-02** | `/v1/uma02/equinos/{id}` | GET | — | `{ equino: {...} }` | 500ms | Cache local |
| **UMA-04** | `/v1/uma04/identificadores/{equino_id}` | GET | — | `{ identificadores: [...] }` | 500ms | Cache local |
| **UMA-06** | `/v1/uma06/nacimientos/{equino_id}` | GET | — | `{ nacimiento: {...} }` | 500ms | Cache local |
| **UMA-08** | `/v1/uma08/fotos/{equino_id}` | GET | — | `{ fotos: [...] }` | 500ms | Cache local |
| **UMA-09** | `/v1/uma09/nombres/{equino_id}` | GET | — | `{ nombres: [...] }` | 500ms | Cache local |

### 4.2. Integración por Eventos (Asíncrona - CloudEvents)

| Evento | Topic Kafka | Consumers | Payload Clave | Retries | DLQ |
|--------|-------------|-----------|---------------|---------|-----|
| **uma.atributo.versionado** | `uma.atributo.versionado` | UMA-15, UMA-17, Audit | `atributo_id`, `equino_id`, `version_id` | 3 | Sí |
| **uma.version.restaurada** | `uma.version.restaurada` | Audit | `version_id`, `atributo_id`, `version_restaurada_id` | 3 | Sí |
| **uma.alerta.anomala.generada** | `uma.alerta.anomala.generada` | NOTIFY, Veterinario | `alerta_id`, `atributo_id`, `tipo_alerta` | 3 | Sí |
| **uma.alerta.tendencia.generada** | `uma.alerta.tendencia.generada` | NOTIFY, Veterinario | `alerta_id`, `atributo_id`, `tipo_alerta` | 3 | Sí |
| **uma.sincronizacion.completada** | `uma.sincronizacion.completada` | UMA-15, UMA-17, SENASA | `atributo_id`, `tipo_sincronizacion` | 3 | Sí |
| **uma.historial.exportado** | `uma.historial.exportado` | Audit, HL7 FHIR | `atributo_id`, `formato` | 3 | Sí |

### 4.3. Integración por Datos (Shared Database / Data Lake)

| Tabla/Vista | Propósito | Acceso | Retención |
|-------------|-----------|--------|-----------|
| `uma.atributos_versionados` | Estado del atributo | UMA-10 (RW), UMA-15 (R), UMA-17 (R) | Permanente (soft delete) |
| `uma.versiones` | Historial de versiones | UMA-10 (RW), Audit (R) | Permanente (append-only) |
| `uma.snapshots` | Snapshots de primera versión | UMA-10 (RW) | Permanente |
| `uma.deltas` | Deltas de versiones posteriores | UMA-10 (RW) | Permanente |
| `uma.alertas_anomalias` | Alertas de anomalías | UMA-10 (RW), Audit (R) | Permanente (append-only) |
| `uma.alertas_tendencias` | Alertas de tendencias | UMA-10 (RW), Audit (R) | Permanente (append-only) |
| `uma.valores_atributo` | Valores de atributos | UMA-10 (RW) | Permanente |
| `uma.unidades_medida` | Unidades de medida UCUM | UMA-10 (RW) | Permanente |
| `uma.rangos_validos` | Rangos válidos por especie/raza/edad | UMA-10 (RW) | Permanente |
| `uma.periodos_vigencia` | Períodos de vigencia | UMA-10 (RW) | Permanente |
| `uma.firmas_digitales` | Firmas digitales del veterinario | UMA-10 (RW) | Permanente |
| `uma.justificaciones` | Justificaciones cifradas | UMA-10 (RW), DPO (R) | Permanente |
| `uma.audit_entries` | Audit trail inmutable | UMA-10 (W), Audit (R) | Permanente (append-only) |
| `uma.configuraciones_umbrales` | Configuración de umbrales ML | UMA-10 (RW) | Permanente |
| `uma.patrones_tendencia` | Patrones de tendencia ML | UMA-10 (RW) | Permanente |
| `uma.fhir_bundles` | Bundles FHIR exportados | UMA-10 (RW), HL7 (R) | 30 días |
| `uma.export_formats` | Formatos de exportación soportados | UMA-10 (RW) | Permanente |

---

## 5. Referencias Cruzadas con Documentos del EPIC 01

| Documento | Secciones Relevantes | Relación con UMA-10 |
|-----------|----------------------|---------------------|
| `01_Requirements_Specification.md` (UMA-10) | RF-001 a RF-026, RNF-001 a RNF-015, RE-001 a RE-006 | **Fuente primaria** de requisitos funcionales y no funcionales |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores, Casos de Uso | Define los actores (Veterinario, Coordinador, Propietario) y el alcance del caso de uso |
| `03_Activity_Diagram.md` (UMA-10) | Flujos de actividad | Define los flujos que UMA-10 debe implementar (versionado, sincronización, reconciliación) |
| `04_Initial_Domain_Model.md` (UMA-10) | Entidades, VOs | Define las entidades (AtributoVersionado, Version, Snapshot, Delta, AlertaAnomalia, AlertaTendencia) que UMA-10 manipula |
| `05_State_Machine_Diagram.md` (UMA-10) | Estados de versión | Define la máquina de estados (Borrador, Vigente, Cerrada, Restaurada, Invalidada) |
| `06_Robustness_Diagram.md` (UMA-10) | Componentes BCE | Define los componentes (AtributoCoordinator, ValidadorAtributos, etc.) que UMA-10 utiliza |
| `07_Sequence_Diagram.md` (UMA-10) | Interacciones | Define la secuencia temporal de las integraciones con UMA-15/17/SENASA/HL7 |
| `08_Final_Class_Design.md` (UMA-10) | Clases | Define las clases concretas que implementan la lógica de UMA-10 |
| `09_Modern_Artifacts.md` (UMA-10) | C4, Event Storming | Proporciona la visión arquitectónica y de eventos de UMA-10 |
| `10_UC_Specific_Data_Model.md` (UMA-10) | Tablas, Índices, Triggers | Define el esquema físico de PostgreSQL para UMA-10 |
| `11_UC_Specific_Security_Threats.md` (UMA-10) | Amenazas, Controles | Define las amenazas específicas de la gestión de atributos versionados y sus controles |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-10) | SLAs, Métricas | Define los targets de performance para las operaciones de UMA-10 |

---

## 6. Referencias Cruzadas con Documentos de 00_Global

| Documento | Secciones Relevantes | Relación con UMA-10 |
|-----------|----------------------|---------------------|
| `05_Data_Dictionary.md` | Diccionario de datos global | Alinea los nombres de campos y tipos de datos de los atributos con el esquema HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP, AES-256-GCM | Define los algoritmos usados para cifrar justificaciones y firmar eventos |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR Art. 5, 7, 16, 20 | Define las políticas de retención para `uma.justificaciones` y `uma.versiones` |
| `11_Privacy_Framework.md` | Marco de privacidad global | Define los controles de privacidad para el procesamiento de justificaciones y atributos clínicos |
| `Observability_Strategy.md` | Monitoreo, Alertas, Dashboards | Define los dashboards y alertas de performance para UMA-10 |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup | Define el RTO/RPO para las tablas de UMA-10 y la estrategia de checkpointing |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura | Define los costos de los recursos de UMA-10 (S3 WORM, KIZUSHI, GPU para ML) |
| `Compliance_Framework.md` | Marco regulatorio | Alinea UMA-10 con HL7 FHIR, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16, 20 |

---

## 7. Referencias Cruzadas con Estándares Externos

| Estándar | Organización | URL | Aplicación en UMA-10 |
|----------|--------------|-----|----------------------|
| **TOGAF** | The Open Group | https://www.opengroup.org/togaf | Arquitectura empresarial y contexto del UC |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos y trazabilidad |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN Standard** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Stud Book Standards** | WAHO | https://www.waho.org/ | Documentación oficial de atributos genealógicos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Trazabilidad histórica de los atributos de equinos |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos de justificaciones |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos en justificaciones y atributos clínicos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento informado para atributos clínicos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación de atributos |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad de historial clínico |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Asignación de DIDs a audit trail de atributos |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Algoritmos de firma PQC para sellado de eventos |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation de eventos de gestión |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps de eventos de gestión |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad de justificaciones y audit trail |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad de justificaciones |

---

## 8. Matriz de Artefactos vs. Requisitos

### 8.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-026 | RNF-001 a RNF-006 | 100% |
| **C4 Containers** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |
| **C4 Components** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |
| **Event Storming** | RF-001 a RF-026 | RNF-004, RNF-007, RNF-008, RNF-010 | 100% |
| **Data Flow** | RF-001 a RF-026 | RNF-004 a RNF-008 | 100% |
| **Dependency Map** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |

### 8.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Veterinario | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-----------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Dependency Map** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Principal audiencia, ⚠️ = Audiencia secundaria, ❌ = No relevante

---

## 9. Trazabilidad Completa

### 9.1. Trazabilidad hacia Atrás (Backward)

| Elemento de UMA-10 | Origen |
|--------------------|--------|
| **Versionado Temporal** | `03_Activity_Diagram.md` (Flujo de versionado), `01_Requirements_Specification.md` (RF-001 a RF-008) |
| **Validación Multi-Nivel** | `03_Activity_Diagram.md` (Flujo de validación), `01_Requirements_Specification.md` (RF-009 a RF-013) |
| **Firma Digital** | `08_Final_Class_Design.md` (FirmaDigital VO), `01_Requirements_Specification.md` (RF-014) |
| **Justificación Cifrada** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 5, 7), `01_Requirements_Specification.md` (RF-016) |
| **Historial Inmutable** | `05_State_Machine_Diagram.md` (Estados de versión), `01_Requirements_Specification.md` (RF-015, RF-017) |
| **Sincronización UMA-15/17** | `07_Sequence_Diagram.md` (Integración con UMA-15/17), `01_Requirements_Specification.md` (RF-023, RF-024) |
| **Notificación SENASA** | `07_Sequence_Diagram.md` (Notificación a SENASA), `01_Requirements_Specification.md` (RF-021) |
| **Detección ML** | `09_Modern_Artifacts.md` (ML Detection), `01_Requirements_Specification.md` (RF-019, RF-020) |
| **Exportación HL7 FHIR** | `08_Final_Class_Design.md` (FHIRConverter), `01_Requirements_Specification.md` (RF-025) |
| **Fallback Asíncrono** | `09_Modern_Artifacts.md` (Async Processing), `01_Requirements_Specification.md` (RF-026) |
| **Reconciliación Periódica** | `12_UC_Specific_Performance_Benchmarks.md` (Reconciliation benchmarks) |
| **Protección de Justificaciones** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 5, 7), `01_Requirements_Specification.md` (RF-016) |
| **Integración Bidireccional** | `07_Sequence_Diagram.md` (Notificación a UMA-15/17/SENASA), `01_Requirements_Specification.md` (RF-023, RF-024, RF-021) |
| **Prevención de Fraude** | `11_UC_Specific_Security_Threats.md` (Amenazas de fraude), `01_Requirements_Specification.md` (RF-015) |

### 9.2. Trazabilidad hacia Adelante (Forward)

| Elemento de UMA-10 | Destino |
|--------------------|---------|
| **Versionado Temporal** | `13_Test_Strategy_and_Acceptance.md` (Tests de versionado), Repositorio (Implementación de versionado) |
| **Validación Multi-Nivel** | `13_Test_Strategy_and_Acceptance.md` (Tests de validación), Repositorio (Implementación de validadores) |
| **Firma Digital** | `13_Test_Strategy_and_Acceptance.md` (Tests de autenticación), Auditorías de Security |
| **Justificación Cifrada** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |
| **Historial Inmutable** | `13_Test_Strategy_and_Acceptance.md` (Tests de audit trail) |
| **Sincronización UMA-15/17** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con UMA-15/17) |
| **Notificación SENASA** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con SENASA) |
| **Detección ML** | `13_Test_Strategy_and_Acceptance.md` (Tests de ML), Data Scientist (Model training) |
| **Exportación HL7 FHIR** | `13_Test_Strategy_and_Acceptance.md` (Tests de interoperabilidad), Certificación HL7 |
| **Fallback Asíncrono** | `13_Test_Strategy_and_Acceptance.md` (Tests de jobs y checkpoints) |
| **Reconciliación Periódica** | `13_Test_Strategy_and_Acceptance.md` (Tests de reconciliación) |
| **Protección de Justificaciones** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |
| **Integración Bidireccional** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración) |
| **Prevención de Fraude** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de Security |

### 9.3. Diagrama de Trazabilidad

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Requisitos["Requisitos de Negocio"]
        REQ01["RF-001 a RF-026<br/>(Requisitos Funcionales)"]
        REQ02["RNF-001 a RNF-015<br/>(Requisitos No Funcionales)"]
        REQ03["RE-001 a RE-006<br/>(Requisitos Eticos)"]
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

### 10.1. ADR-CTX-UC10-001: Integración Event-Driven con UMA-15/17/SENASA

- **Estado**: ✅ Accepted
- **Contexto**: La gestión de atributos requiere actualizar UMA-15, UMA-17 y SENASA de forma consistente y escalable.
- **Decisión**: Utilizar integración event-driven (Kafka) para notificar cambios de atributos, con fallback a APIs síncronas si es necesario.
- **Consecuencias**:
  - ✅ Mejor performance y escalabilidad para volúmenes masivos
  - ✅ Desacoplamiento de los sistemas de UMA-15/17/SENASA
  - ⚠️ Mayor complejidad en el manejo de estados (eventual consistency)
  - ⚠️ Necesidad de mecanismos de reconciliación y DLQ

### 10.2. ADR-CTX-UC10-002: Fallback Asíncrono para Sincronización Externa

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de UMA-15, UMA-17 y SENASA pueden ser lentas o estar inactivas, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Si la sincronización supera los 500ms (UMA-15/17) o 2000ms (SENASA), el sistema acepta la operación localmente y delega la sincronización a un job en segundo plano con reintentos.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de servicios externos
  - ⚠️ Requiere un mecanismo robusto de reintento y reconciliación
  - ⚠️ Posible estado intermedio de "pendiente" que debe gestionarse

### 10.3. ADR-CTX-UC10-003: Reconciliación Periódica con Sistemas Externos

- **Estado**: ✅ Accepted
- **Contexto**: Los datos locales pueden divergir de los datos en UMA-15, UMA-17 y SENASA, requiriendo reconciliación periódica.
- **Decisión**: Implementar ReconciliationService que ejecuta reconciliación cada 24 horas con UMA-15, UMA-17 y SENASA.
- **Consecuencias**:
  - ✅ Consistencia eventual garantizada
  - ✅ Detección temprana de inconsistencias
  - ✅ Cumplimiento regulatorio
  - ⚠️ Overhead de reconciliación
  - ⚠️ Requiere scheduling periódico
  - ⚠️ Necesita monitoring de reconciliación

### 10.4. ADR-CTX-UC10-004: Rangos y Umbrales Configurables y Versionados

- **Estado**: ✅ Accepted
- **Contexto**: Los rangos válidos y umbrales de detección ML cambian con el tiempo y varían por especie/raza/edad.
- **Decisión**: Mantener rangos y umbrales en configuración externa actualizable sin redeploy, con versionado.
- **Consecuencias**:
  - ✅ Flexibilidad para actualizar rangos y umbrales sin cambios de código
  - ✅ Soporte para múltiples configuraciones por especie/raza/edad
  - ⚠️ Requiere proceso de actualización
  - ⚠️ Posibles falsos positivos que requieren revisión manual

### 10.5. ADR-CTX-UC10-005: Validación Multi-Nivel en Cadena

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples validaciones (rangos, unidades, coherencia temporal, coherencia entre atributos) deben ejecutarse en un orden específico para proporcionar feedback claro.
- **Decisión**: Implementar Chain of Responsibility pattern para validaciones en orden: Rangos → Unidades → Coherencia Temporal → Coherencia entre Atributos.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ⚠️ Latencia ligeramente mayor (~450ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones

### 10.6. ADR-CTX-UC10-006: Cifrado AES-256-GCM para Justificaciones, Snapshots y Deltas

- **Estado**: ✅ Accepted
- **Contexto**: Las justificaciones, snapshots y deltas contienen datos personales que requieren protección especial (GDPR Art. 5, 7).
- **Decisión**: Implementar cifrado AES-256-GCM para justificaciones, snapshots y deltas en reposo.
- **Consecuencias**:
  - ✅ Protección de datos personales
  - ✅ Cumplimiento de GDPR Art. 5, 7
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 10.7. ADR-CTX-UC10-007: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de UMA-15, UMA-17, SENASA, HL7 FHIR y UMA-01/02/04/06/08/09 pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para UMA-15, UMA-17, SENASA, HL7, KIZUSHI, Reconciliation y Job Scheduler.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 10.8. ADR-CTX-UC10-008: Distributed Locks para Versiones y Reconciliación

- **Estado**: ✅ Accepted
- **Contexto**: Las operaciones de versión y reconciliación podrían ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para versiones y 1h para reconciliación para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de colisiones de versión/reconciliación
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 10.9. ADR-CTX-UC10-009: Firma Digital Obligatoria para Atributos Críticos

- **Estado**: ✅ Accepted
- **Contexto**: Los atributos clínicos críticos son sensibles y deben protegerse contra suplantación.
- **Decisión**: Requerir firma digital válida del veterinario antes de procesar cambios en atributos críticos.
- **Consecuencias**:
  - ✅ Máxima seguridad para cambios críticos
  - ✅ Prevención de fraude y suplantación
  - ⚠️ Fricción adicional para el veterinario
  - ⚠️ Requiere UX clara para el flujo de firma

### 10.10. ADR-CTX-UC10-010: Historial Append-Only con Firmas PQC

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios de atributos son vectores comunes de fraude en el mundo ecuestre (manipulación de historial clínico).
- **Decisión**: Cada cambio de atributo debe ser sellado en KIZUSHI con PQC + LTV, haciendo imposible su alteración o eliminación sin dejar rastro.
- **Consecuencias**:
  - ✅ Prevención máxima de fraude y suplantación
  - ✅ Cumplimiento de no repudio legal
  - ⚠️ Overhead de performance mínimo por el sellado criptográfico (~500ms)
  - ⚠️ Dependencia crítica de KIZUSHI

---

## 11. Riesgos de Contexto e Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC10-001** | Fallo masivo de APIs UMA-15/17/SENASA durante sincronización | 3 | 4 | 12 | Fallback a validación local + jobs de reconciliación | Integration Lead |
| **RISK-CTX-UC10-002** | Fuga de justificaciones | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-CTX-UC10-003** | Fuga de historial de versiones | 2 | 5 | 10 | Append-only + PQC + access control | Security Lead |
| **RISK-CTX-UC10-004** | UMA-15/17/SENASA no disponible | 3 | 4 | 12 | Multi-API + fallback asíncrono | SRE Lead |
| **RISK-CTX-UC10-005** | HL7 FHIR no disponible | 3 | 3 | 9 | Exportación local + fallback | Integration Lead |
| **RISK-CTX-UC10-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CTX-UC10-007** | Rangos/umbrales desactualizados | 3 | 3 | 9 | Proceso de actualización semestral | Data Architect |
| **RISK-CTX-UC10-008** | Intento de fraude con manipulación de historial | 2 | 5 | 10 | Audit inmutable + firmas PQC + triggers append-only | Security Lead |
| **RISK-CTX-UC10-009** | Race condition en actualizaciones concurrentes | 3 | 4 | 12 | Optimistic locking + distributed locks | Architect |
| **RISK-CTX-UC10-010** | Timeout de sincronización con UMA-15/17/SENASA | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-CTX-UC10-011** | Pérdida de versión en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-CTX-UC10-012** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-CTX-UC10-013** | Inconsistencia entre atributos relacionados | 3 | 4 | 12 | Validación de coherencia + alertas | QA Lead |
| **RISK-CTX-UC10-014** | Bypass de firma digital | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-CTX-UC10-015** | Exposición de datos personales en justificación | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |
| **RISK-CTX-UC10-016** | Modelos ML envenenados | 2 | 4 | 8 | Validación de datos de entrenamiento + monitoring | Data Scientist |
| **RISK-CTX-UC10-017** | Falsos positivos en detección ML | 3 | 3 | 9 | Umbrales configurables + validación veterinaria | Data Scientist |
| **RISK-CTX-UC10-018** | Incompatibilidad con HL7 FHIR | 2 | 4 | 8 | Validación de schemas FHIR + tests de interoperabilidad | Integration Lead |
| **RISK-CTX-UC10-019** | Performance degradada con historial largo | 3 | 3 | 9 | Indexación + particionamiento + caching | DBA Lead |
| **RISK-CTX-UC10-020** | Storage excesivo por snapshots completos | 3 | 3 | 9 | Snapshot inicial + deltas + compresión | DBA Lead |

---

## 12. Referencias Cruzadas de Herramientas

### 12.1. Herramientas de Desarrollo y Testing

| Categoría | Herramienta | Uso en UMA-10 |
|-----------|-------------|---------------|
| **Load Testing** | k6, Artillery | Pruebas de carga de endpoints de versionado y procesamiento |
| **Database Benchmarking** | pgbench | Pruebas de performance de queries de versionado y rollback |
| **Sandbox Testing** | Custom tools | Pruebas de aislamiento y límites de recursos de versiones |
| **Observability** | OpenTelemetry, Prometheus, Grafana | Monitoreo de métricas de versionado, checkpoints y fallbacks |

### 12.2. Herramientas de Documentación y Modelado

| Categoría | Herramienta | Uso en UMA-10 |
|-----------|-------------|---------------|
| **Diagramming** | Mermaid, Lucidchart, draw.io | Diagramas de contexto, dependencias y flujos de valor |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

### 12.3. Herramientas de Integración

| Categoría | Herramienta | Uso en UMA-10 |
|-----------|-------------|---------------|
| **API Gateway** | Kong, AWS API Gateway | Routing, rate limiting, WAF |
| **Event Streaming** | Apache Kafka | Publicación y consumo de eventos de dominio |
| **Cache** | Redis | Circuit breakers, distributed locks, checkpoints |
| **Storage** | AWS S3 | Almacenamiento inmutable de justificaciones, snapshots, deltas y LTV Archives |
| **Cryptography** | AWS KMS, HashiCorp Vault | Gestión de claves de cifrado |
| **ML Platform** | TensorFlow, PyTorch | Detección de anomalías y tendencias |
| **FHIR Server** | HAPI FHIR, Microsoft FHIR Server | Intercambio de datos clínicos |

---

## 13. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del documento de Contexto y Referencias Cruzadas para UMA-10, incluyendo mapa de dependencias, puntos de contacto de integración, referencias cruzadas con EPIC 01, 00_Global y estándares externos, matriz de artefactos, trazabilidad, 10 ADRs de contexto/integración y 20 riesgos |

---

## 14. Anexos

- **Anexo A:** Diagrama de Flujo de Valor en Mermaid (source code)
- **Anexo B:** Mapa de Dependencias de Casos de Uso en Mermaid (source code)
- **Anexo C:** Especificación de Eventos CloudEvents para UMA-10
- **Anexo D:** OpenAPI Specification para endpoints de integración con UMA-15/17/SENASA/HL7
- **Anexo E:** Lista de Atributos Críticos para Notificación SENASA
- **Anexo F:** Lista de Rangos Válidos por Raza y Edad
- **Anexo G:** Lista de Unidades UCUM Soportadas
- **Anexo H:** Lista de Umbrales Configurables para Alertas
- **Anexo I:** Lista de Patrones de Tendencia
- **Anexo J:** Procedimiento de Reconciliación con UMA-15/17/SENASA
- **Anexo K:** Procedimiento de Fallback Asíncrono
- **Anexo L:** Procedimiento de Rollback Transaccional de Versionado
- **Anexo M:** TOGAF Architecture Framework
- **Anexo N:** ISO/IEC/IEEE 29148 - Systems and software engineering
- **Anexo O:** HL7 FHIR R4 Specification
- **Anexo P:** UCUM Specification
- **Anexo Q:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo R:** ISO 11784/11785 Standard
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019
- **Anexo U:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo V:** GDPR Art. 5, 7, 16, 20
- **Anexo W:** W3C DID Core Specification
- **Anexo X:** RFC 3126 - Long-Term Validation
- **Anexo Y:** RFC 3161 - Timestamps
- **Anexo Z:** ISO 27001 - Security Management
- **Anexo AA:** SOC 2 Type II - Security Controls
- **Anexo AB:** Lista de UMA-15/17/SENASA Oficiales
- **Anexo AC:** Lista de Atributos Críticos
- **Anexo AD:** Lista de Rangos Válidos
- **Anexo AE:** Lista de Unidades UCUM
- **Anexo AF:** Lista de Umbrales Configurables
- **Anexo AG:** Lista de Patrones de Tendencia
- **Anexo AH:** Configuración de Firma Digital para Veterinarios
- **Anexo AI:** Plantilla de Justificación para Cambio de Atributo
- **Anexo AJ:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AK:** Procedimiento de Auditoría de Versiones
- **Anexo AL:** Procedimiento de Recovery de Snapshots
- **Anexo AM:** Procedimiento de Notificación de Breach de Justificaciones
- **Anexo AN:** Procedimiento de Notificación de Breach de Historial de Versiones

---

<div align="center">
<i>馬 — "Caballo" — Contexto e integración como pilares de la gestión versionada de atributos exitosa en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene el contexto del EPIC y las referencias cruzadas del UC UMA-10. Acceso obligatorio para Enterprise Architects, Product Owners, Integration Leads, Data Architects, Veterinarios, Legal Counsel, Compliance Officers y DPOs.</i>
</div>