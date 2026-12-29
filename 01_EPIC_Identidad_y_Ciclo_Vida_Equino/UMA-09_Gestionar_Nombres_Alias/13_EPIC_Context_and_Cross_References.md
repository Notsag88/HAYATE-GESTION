# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Enterprise Architects, Product Owners, Integration Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** TOGAF, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (flowchart con subgraphs)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del UC09 en el EPIC 01](#2-contexto-del-uc09-en-el-epic-01)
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

Este documento **EPIC Context and Cross References** establece el **contexto arquitectónico y de negocio** del caso de uso **UMA-09: Gestionar Nombres y Alias** dentro del ecosistema HAYATE. Define las **dependencias upstream y downstream**, los **puntos de contacto de integración** (APIs, eventos de dominio, flujos de datos) y las **referencias cruzadas** exhaustivas con todos los artefactos del proyecto y estándares externos aplicables.

A diferencia de los UCs operativos (UMA-01 a UMA-08), UC09 actúa como el **sistema de gestión de identidad nominal** que permite a los santuarios mantener la integridad, trazabilidad y compliance regulatorio de los nombres y alias de los equinos a lo largo de su vida, con garantías de:

1. **No pérdida de información histórica** durante cambios de nombre
2. **Mantenimiento de la integridad referencial** (equinos, nombres, alias, historial)
3. **Aplicación de reglas de negocio actuales** (WAHO, ISO 11784/11785, UELN, SENASA)
4. **Protección de datos sensibles** (justificaciones) según GDPR Art. 5 y 16
5. **Recuperación ante fallos masivos** (rollback transaccional, reconciliación)
6. **Prevención de fraude** mediante auditoría criptográfica con PQC + LTV

### 1.2. Propósito

1. **Situar UMA-09** en el contexto global del EPIC 01 y la arquitectura empresarial
2. **Mapear dependencias** críticas con otros UCs (UMA-01 a UMA-20)
3. **Definir contratos de integración** claros (endpoints, payloads, eventos CloudEvents)
4. **Establecer trazabilidad** bidireccional desde requisitos de negocio hasta implementación y pruebas
5. **Documentar decisiones arquitectónicas** (ADRs) que impactan el contexto y la integración
6. **Identificar y mitigar riesgos** de integración y contexto
7. **Facilitar la comunicación** entre equipos de negocio, desarrollo, datos, legal y compliance

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del UC09** en el EPIC 01 con flujo de valor
- ✅ **Mapa de dependencias** de casos de uso (upstream y downstream)
- ✅ **Puntos de contacto** de integración (APIs, eventos, datos)
- ✅ **Referencias cruzadas** con todos los documentos del EPIC 01 y 00_Global
- ✅ **Referencias cruzadas** con estándares externos (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 5 y 16)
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
| `01_Requirements_Specification.md` (UMA-09) | **Fuente**: 18 RFs + 10 RNFs + 4 REs |
| `10_UC_Specific_Data_Model.md` (UMA-09) | **Complementa**: Estructura de datos y flujos |
| `11_UC_Specific_Security_Threats.md` (UMA-09) | **Complementa**: Amenazas a integraciones |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-09) | **Complementa**: SLAs y métricas de integración |

---

## 2. Contexto del UC09 en el EPIC 01

### 2.1. Rol Estratégico de UMA-09

UMA-09 es el **sistema de gestión de identidad nominal** crítico del EPIC 01. Mientras que los UCs operativos (UMA-01 a UMA-08) gestionan el ciclo de vida diario de los equinos, UMA-09 permite la **gestión dinámica, histórica y segura** de los nombres y alias de cada equino, garantizando que:

1. **No se pierda información histórica** durante cambios de nombre
2. **Se mantenga la integridad referencial** (equinos, nombres, alias, historial)
3. **Se apliquen las reglas de negocio actuales** (WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346)
4. **Se protejan los datos sensibles** (justificaciones) según GDPR Art. 5 y 16
5. **Se permita la recuperación** ante fallos masivos (rollback transaccional, reconciliación)

### 2.2. Flujo de Valor en el EPIC 01

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Fuentes["Fuentes de Datos"]
        Prop["Propietario<br/>(Solicita cambios)"]
        Coord["Coordinador<br/>(Gestiona alias)"]
    end

    subgraph UC09["UMA-09: Gestionar Nombres y Alias"]
        Val["Validacion<br/>Multi-Nivel"]
        Sync["Sincronizacion<br/>con Stud Book"]
        Audit["Auditoria<br/>Criptografica"]
        Fallback["Fallback<br/>Asincrono"]
        Reconcile["Reconciliacion<br/>Periodica"]
    end

    subgraph Core["Core Identity (UMA-01 a UMA-08)"]
        note1["Identidad establecida,<br/>listo para gestion nominal"]
    end

    subgraph Downstream["Genealogia y Pasaporte (UMA-11, UMA-15, UMA-17)"]
        note2["Nombres disponibles para<br/>perfil integral y pasaportes"]
    end

    Prop --> Val
    Coord --> Val
    Val --> Sync
    Sync --> Audit
    Audit --> Fallback
    Fallback --> Reconcile
    Reconcile --> Core
    Core --> Downstream

    classDef source fill:#3498db,stroke:#2980b9,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef core fill:#f39c12,stroke:#d35400,color:#fff
    classDef downstream fill:#e74c3c,stroke:#c0392b,color:#fff

    class Prop,Coord source
    class Val,Sync,Audit,Fallback,Reconcile process
    class Core core
    class Downstream downstream
```

### 2.3. Garantías de UMA-09

| Garantía | Descripción | Implementación |
|----------|-------------|----------------|
| **Integridad referencial** | Nombres, alias, historial asociados correctamente | Foreign keys + constraints |
| **Protección de justificaciones** | Justificaciones cifradas con AES-256-GCM | Triggers de cifrado automático |
| **Recuperación ante fallos** | Rollback transaccional completo | Unit of Work pattern |
| **Audit trail inmutable** | Todas las operaciones registradas con firmas PQC | Append-only tables + KIZUSHI |
| **Consentimiento explícito** | MFA obligatorio para cambios críticos | MFAValidator + justificación cifrada |
| **Validación multi-nivel** | Formato, lista negra, prefijo, unicidad | ValidadorNombres con chain of responsibility |
| **Historial inmutable** | Preservación completa de cambios | HistorialNombre append-only |
| **Sincronización con Stud Book** | Integración bidireccional con APIs externas | StudBookIntegration con circuit breakers |
| **Reconciliación periódica** | Detección y resolución de inconsistencias | ReconciliationService cada 24h |
| **Fallback asíncrono** | Resiliencia ante fallos de APIs externas | FallbackManager con jobs de reintento |

---

## 3. Mapa de Dependencias de Casos de Uso

### 3.1. Dependencias Upstream (UMA-09 depende de)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-01** | Modelo de equino identificado | Datos | Los nombres no pueden asociarse a equinos existentes |
| **UMA-02** | Modelo de equino NN | Datos | Los nombres no pueden asociarse a equinos NN |
| **UMA-03** | Reglas de regularización de identificadores | Regla de Negocio | Los nombres no se regularizan correctamente |
| **UMA-04** | Asignación de identificadores (UELN, DID) | Integración | Fallback a asignación local o fallo del job |
| **UMA-05** | Detección de duplicados de equinos | Integración | Fallback a detección local heurística |
| **UMA-06** | Modelo de nacimiento | Datos | Los nombres de nacimiento no están disponibles |
| **UMA-07** | Importación masiva de equinos legacy | Datos | Los equinos legacy no tienen nombres asociados |
| **UMA-08** | Gestión multimedia de fotos | Datos | Las fotos no pueden asociarse a nombres |
| **SHUGO IAM** | Autenticación y autorización | Seguridad | El UC no puede ejecutarse |
| **HITO** | Validación de actores y relaciones | Datos | Los nombres no pueden asociarse a actores válidos |
| **KIZUSHI** | Audit trail y sellado PQC | Compliance | No hay compliance legal |
| **WAHO API** | Reglas de nomenclatura | Integración | Fallback a reglas cacheadas localmente |
| **Stud Book API** | Validación externa de unicidad | Integración | Fallback asíncrono con reconciliación |
| **SENASA API** | Notificación oficial | Integración | Notificación diferida |

### 3.2. Dependencias Downstream (Otros UCs dependen de UMA-09)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-15** | Perfil integral con nombres | Datos | El perfil integral no muestra nombres |
| **UMA-16** | Control de visibilidad | Integración | Las políticas de visibilidad no se aplican |
| **UMA-17** | Pasaporte de Vida con nombres | Datos | No se pueden generar pasaportes con nombres |
| **SENASA** | Documentación oficial | Compliance | No se puede notificar a SENASA |
| **Stud Books** | Documentación genealógica | Compliance | No se puede notificar a stud books |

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
        SHUGO["SHUGO IAM<br/>(Auth + AuthZ)"]
        HITO["HITO<br/>(Actores)"]
        KIZUSHI["KIZUSHI<br/>(Audit + PQC)"]
        WAHO["WAHO API<br/>(Reglas)"]
        StudBook["Stud Book API<br/>(Validacion)"]
        SENASA["SENASA API<br/>(Notificacion)"]
    end

    subgraph UC09["UMA-09: Gestionar Nombres y Alias"]
        UC09Node["Gestion de Identidad<br/>Nominal"]
    end

    subgraph Downstream["Dependencias Downstream"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA16["UMA-16<br/>(Visibilidad)"]
        UMA17["UMA-17<br/>(Pasaporte de Vida)"]
        SENASA2["SENASA<br/>(Regulador)"]
        StudBook2["Stud Books<br/>(Registros Genealogicos)"]
    end

    UMA01 -->|Provee modelo de equino| UC09
    UMA02 -->|Provee modelo de equino NN| UC09
    UMA03 -->|Provee reglas de regularizacion| UC09
    UMA04 -->|Provee asignacion de IDs| UC09
    UMA05 -->|Provee deteccion de duplicados| UC09
    UMA06 -->|Provee modelo de nacimiento| UC09
    UMA07 -->|Provee equinos legacy| UC09
    UMA08 -->|Provee modelo multimedia| UC09
    SHUGO -->|Autenticacion y autorizacion| UC09
    HITO -->|Validacion de actores| UC09
    KIZUSHI -->|Audit trail + sellado| UC09
    WAHO -->|Provee reglas de nomenclatura| UC09
    StudBook -->|Validacion de unicidad| UC09
    SENASA -->|Notificacion oficial| UC09

    UC09 -->|Provee nombres para perfil| UMA15
    UC09 -->|Dispara control de visibilidad| UMA16
    UC09 -->|Provee nombres para pasaporte| UMA17
    UC09 -->|Notifica nombres oficiales| SENASA2
    UC09 -->|Notifica nombres genealogicos| StudBook2

    classDef upstream fill:#3498db,stroke:#2980b9,color:#fff
    classDef uc09 fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef downstream fill:#e74c3c,stroke:#c0392b,color:#fff

    class UMA01,UMA02,UMA03,UMA04,UMA05,UMA06,UMA07,UMA08,SHUGO,HITO,KIZUSHI,WAHO,StudBook,SENASA upstream
    class UC09Node uc09
    class UMA15,UMA16,UMA17,SENASA2,StudBook2 downstream
```

---

## 4. Puntos de Contacto de Integración (APIs, Eventos, Datos)

### 4.1. Integración por APIs (Síncrona)

| Sistema | Endpoint | Método | Payload | Respuesta | Timeout | Fallback |
|---------|----------|--------|---------|-----------|---------|----------|
| **WAHO** | `/v1/reglas/nomenclatura` | GET | `{ stud_book: "WAHO" }` | `{ reglas: {...} }` | 1000ms | Reglas cacheadas localmente |
| **Stud Book** | `/v1/nombres/disponibilidad` | GET | `{ texto, anio }` | `{ disponible: boolean }` | 2000ms | Fallback asíncrono |
| **Stud Book** | `/v1/nombres/cambiar` | POST | `{ solicitud_id, nombre_id, ... }` | `{ status: "ok" }` | 2000ms | Fallback asíncrono |
| **SENASA** | `/v1/notificaciones/cambio` | POST | `{ nombre_id, cambio: {...} }` | `{ confirmation: "..." }` | 2000ms | Notificación diferida |
| **SHUGO KAGI** | `/oauth2/introspect` | POST | `{ token: "..." }` | `{ active: true, claims: {...} }` | 500ms | Token cache local |
| **SHUGO TORII** | `/opa/evaluate` | POST | `{ input: {...} }` | `{ result: {allow: true} }` | 500ms | Policies cache |
| **SHUGO KIZUNA** | `/graphql` | POST | `{ query: "...", variables: {...} }` | `{ data: {...} }` | 1000ms | Relaciones cache |
| **HITO** | `/v1/actores/relaciones` | GET | `actor_did, equino_id` | `{ relacion: "propietario" }` | 500ms | Relaciones cache |
| **KIZUSHI** | `/v1/audit/entries` | POST | `{ entry: {...} }` | `{ id: "..." }` | 1000ms | Buffer local + retry |
| **KIZUSHI** | `/v1/seal/events` | POST | `{ events: [...] }` | `{ ltv_archive_ref: "..." }` | 2000ms | Buffer local + retry |
| **UMA-15** | `/v1/uma15/profiles/{equino_id}/nombres` | POST | `{ nombre_id, texto, ... }` | `{ status: "ok" }` | 500ms | Buffer + retry |
| **UMA-16** | `/v1/uma16/visibilidad` | POST | `{ nombre_id, visibilidad: {...} }` | `{ status: "ok" }` | 500ms | Buffer + retry |

### 4.2. Integración por Eventos (Asíncrona - CloudEvents)

| Evento | Topic Kafka | Consumers | Payload Clave | Retries | DLQ |
|--------|-------------|-----------|---------------|---------|-----|
| **uma.nombre.registrado** | `uma.nombre.registrado` | UMA-15, UMA-17, Audit | `nombre_id`, `equino_id`, `texto` | 3 | Sí |
| **uma.alias.registrado** | `uma.alias.registrado` | Audit | `alias_id`, `nombre_id`, `texto` | 3 | Sí |
| **uma.solicitud.cambio.creada** | `uma.solicitud.cambio.creada` | Stud Book, Audit | `solicitud_id`, `nombre_id`, `nombre_solicitado` | 3 | Sí |
| **uma.solicitud.aprobada** | `uma.solicitud.aprobada` | Stud Book, UMA-03, UMA-04, Audit | `solicitud_id`, `nombre_id`, `nombre_nuevo` | 3 | Sí |
| **uma.solicitud.rechazada** | `uma.solicitud.rechazada` | Audit, NOTIFY | `solicitud_id`, `nombre_id`, `motivo` | 3 | Sí |
| **uma.nombre.principal.cambiado** | `uma.nombre.principal.cambiado` | UMA-15, UMA-16, Audit | `nombre_id`, `equino_id` | 3 | Sí |
| **uma.alias.desactivado** | `uma.alias.desactivado` | Audit | `alias_id`, `nombre_id` | 3 | Sí |
| **uma.nombre.desactivado** | `uma.nombre.desactivado` | UMA-15, UMA-16, Audit | `nombre_id`, `equino_id` | 3 | Sí |
| **uma.nombre.reactivado** | `uma.nombre.reactivado` | UMA-15, UMA-16, Audit | `nombre_id`, `equino_id` | 3 | Sí |
| **uma.reconciliacion.completada** | `uma.reconciliacion.completada` | Audit, NOTIFY | `reconciliacion_id`, `total_nombres`, `inconsistencias` | 3 | Sí |

### 4.3. Integración por Datos (Shared Database / Data Lake)

| Tabla/Vista | Propósito | Acceso | Retención |
|-------------|-----------|--------|-----------|
| `uma.nombres` | Estado del nombre | UMA-09 (RW), UMA-15 (R), UMA-16 (R) | Permanente (soft delete) |
| `uma.alias` | Alias internos | UMA-09 (RW) | Permanente (soft delete) |
| `uma.historial_nombres` | Historial inmutable de cambios (append-only) | UMA-09 (W), Audit (R) | Permanente |
| `uma.solicitudes_cambio` | Solicitudes de cambio | UMA-09 (RW), Stud Book (R) | Permanente |
| `uma.textos_nombre` | Textos de nombres | UMA-09 (RW) | Permanente |
| `uma.justificaciones` | Justificaciones cifradas | UMA-09 (RW), DPO (R) | Permanente |
| `uma.prefijos_criadero` | Prefijos de criadero | UMA-09 (RW) | Permanente |
| `uma.validaciones_resultado` | Resultados de validación | UMA-09 (RW) | Permanente |
| `uma.lista_negra` | Palabras prohibidas | UMA-09 (RW) | Permanente |
| `uma.reglas_nomenclatura` | Reglas por Stud Book | UMA-09 (RW) | Permanente |
| `uma.stud_book_refs` | Referencias a Stud Book | UMA-09 (RW), Stud Book (R) | Permanente |
| `uma.audit_entries` | Audit trail inmutable (append-only) | UMA-09 (W), Audit (R) | Permanente |

---

## 5. Referencias Cruzadas con Documentos del EPIC 01

| Documento | Secciones Relevantes | Relación con UMA-09 |
|-----------|----------------------|---------------------|
| `01_Requirements_Specification.md` | RF-001 a RF-018, RNF-001 a RNF-010, RE-001 a RE-004 | **Fuente primaria** de requisitos funcionales y no funcionales |
| `02_Use_Case_Diagram.md` | Actores, Casos de Uso | Define los actores (Propietario, Coordinador) y el alcance del caso de uso |
| `03_Activity_Diagram.md` | Flujos de actividad | Define los flujos que UMA-09 debe implementar (validación, sincronización, reconciliación) |
| `04_Initial_Domain_Model.md` | Entidades, VOs | Define las entidades (Nombre, Alias, HistorialNombre, SolicitudCambioNombre) que UMA-09 manipula |
| `05_State_Machine_Diagram.md` | Estados de nombre | Define la máquina de estados (Activo, PendienteValidacion, Desactivado) |
| `06_Robustness_Diagram.md` | Componentes BCE | Define los componentes (ValidadorNombres, GestorListaNegra, etc.) que UMA-09 utiliza |
| `07_Sequence_Diagram.md` | Interacciones | Define la secuencia temporal de las integraciones con Stud Book, WAHO, SENASA |
| `08_Final_Class_Design.md` | Clases | Define las clases concretas que implementan la lógica de UMA-09 |
| `09_Modern_Artifacts.md` | C4, Event Storming | Proporciona la visión arquitectónica y de eventos de UMA-09 |
| `10_UC_Specific_Data_Model.md` | Tablas, Índices, Triggers | Define el esquema físico de PostgreSQL para UMA-09 |
| `11_UC_Specific_Security_Threats.md` | Amenazas, Controles | Define las amenazas específicas de la gestión de identidad nominal y sus controles |
| `12_UC_Specific_Performance_Benchmarks.md` | SLAs, Métricas | Define los targets de performance para las operaciones de UMA-09 |

---

## 6. Referencias Cruzadas con Documentos de 00_Global

| Documento | Secciones Relevantes | Relación con UMA-09 |
|-----------|----------------------|---------------------|
| `05_Data_Dictionary.md` | Diccionario de datos global | Alinea los nombres de campos y tipos de datos de los nombres con el esquema HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP, AES-256-GCM | Define los algoritmos usados para cifrar justificaciones y firmar eventos |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR Art. 5 y 16 | Define las políticas de retención para `uma.justificaciones` y `uma.historial_nombres` |
| `11_Privacy_Framework.md` | Marco de privacidad global | Define los controles de privacidad para el procesamiento de justificaciones |
| `Observability_Strategy.md` | Monitoreo, Alertas, Dashboards | Define los dashboards y alertas de performance para UMA-09 |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup | Define el RTO/RPO para las tablas de UMA-09 y la estrategia de checkpointing |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura | Define los costos de los recursos de UMA-09 (S3 WORM, KIZUSHI) |
| `Compliance_Framework.md` | Marco regulatorio | Alinea UMA-09 con WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 5 y 16 |

---

## 7. Referencias Cruzadas con Estándares Externos

| Estándar | Organización | URL | Aplicación en UMA-09 |
|----------|--------------|-----|----------------------|
| **TOGAF** | The Open Group | https://www.opengroup.org/togaf | Arquitectura empresarial y contexto del UC |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos y trazabilidad |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura de nombres oficiales |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN Standard** | WAHO | https://www.waho.org/ | Formato de UELN en nombres |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Documentación oficial de nombres |
| **Stud Book Standards** | WAHO | https://www.waho.org/ | Documentación oficial de nombres genealógicos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Trazabilidad histórica de los nombres de equinos |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos de justificaciones |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos en justificaciones |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación de nombres |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Asignación de DIDs a audit trail de nombres |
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
| **C4 Context** | RF-001 a RF-018 | RNF-001 a RNF-003 | 100% |
| **C4 Containers** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |
| **C4 Components** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |
| **Event Storming** | RF-001 a RF-018 | RNF-004, RNF-009, RNF-010 | 100% |
| **Data Flow** | RF-001 a RF-018 | RNF-004 a RNF-006 | 100% |
| **Dependency Map** | RF-001 a RF-018 | RNF-001 a RNF-010 | 100% |

### 8.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Dependency Map** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Principal audiencia, ⚠️ = Audiencia secundaria, ❌ = No relevante

---

## 9. Trazabilidad Completa

### 9.1. Trazabilidad hacia Atrás (Backward Traceability)

| Elemento de UMA-09 | Origen |
|--------------------|--------|
| **Validación Multi-Nivel** | `03_Activity_Diagram.md` (Flujo de validación), `01_Requirements_Specification.md` (RF-007 a RF-009) |
| **Sincronización con Stud Book** | `07_Sequence_Diagram.md` (Integración con Stud Book), `01_Requirements_Specification.md` (RF-010) |
| **Justificación Cifrada** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 5 y 16), `01_Requirements_Specification.md` (RF-014) |
| **MFA Obligatorio** | `08_SHUGO_Authorization_Matrix.md` (Permisos), `01_Requirements_Specification.md` (RF-004) |
| **Historial Inmutable** | `05_State_Machine_Diagram.md` (Estados de historial), `01_Requirements_Specification.md` (RF-013, RF-015) |
| **Fallback Asíncrono** | `09_Modern_Artifacts.md` (Async Processing), `01_Requirements_Specification.md` (RF-018) |
| **Reconciliación Periódica** | `12_UC_Specific_Performance_Benchmarks.md` (Reconciliation benchmarks) |
| **Lista Negra Configurable** | `04_Initial_Domain_Model.md` (ListaNegra VO), `01_Requirements_Specification.md` (RF-009) |
| **Integración Bidireccional con Stud Books** | `07_Sequence_Diagram.md` (Notificación a Stud Book), `01_Requirements_Specification.md` (RF-016, RF-017) |
| **Prevención de Fraude** | `11_UC_Specific_Security_Threats.md` (Amenazas de fraude), `01_Requirements_Specification.md` (RF-013) |

### 9.2. Trazabilidad hacia Adelante (Forward Traceability)

| Elemento de UMA-09 | Destino |
|--------------------|---------|
| **Validación Multi-Nivel** | `13_Test_Strategy_and_Acceptance.md` (Tests de validación), Repositorio (Implementación de validadores) |
| **Sincronización con Stud Book** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con Stud Book) |
| **Justificación Cifrada** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |
| **MFA Obligatorio** | `13_Test_Strategy_and_Acceptance.md` (Tests de autenticación) |
| **Historial Inmutable** | `13_Test_Strategy_and_Acceptance.md` (Tests de audit trail) |
| **Fallback Asíncrono** | `13_Test_Strategy_and_Acceptance.md` (Tests de jobs y checkpoints) |
| **Reconciliación Periódica** | `13_Test_Strategy_and_Acceptance.md` (Tests de reconciliación) |
| **Lista Negra Configurable** | `13_Test_Strategy_and_Acceptance.md` (Tests de lista negra) |
| **Integración Bidireccional con Stud Books** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración) |
| **Prevención de Fraude** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de Security |

### 9.3. Diagrama de Trazabilidad

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Requisitos["Requisitos de Negocio"]
        REQ01["RF-001 a RF-018<br/>(Requisitos Funcionales)"]
        REQ02["RNF-001 a RNF-010<br/>(Requisitos No Funcionales)"]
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

### 10.1. ADR-CTX-UC09-001: Integración Event-Driven con Stud Books

- **Estado**: ✅ Accepted
- **Contexto**: La gestión de nombres requiere actualizar los Stud Books de forma consistente y escalable.
- **Decisión**: Utilizar integración event-driven (Kafka) para notificar cambios de nombre, con fallback a APIs síncronas si es necesario.
- **Consecuencias**:
  - ✅ Mejor performance y escalabilidad para volúmenes masivos
  - ✅ Desacoplamiento de los sistemas de Stud Books
  - ⚠️ Mayor complejidad en el manejo de estados (eventual consistency)
  - ⚠️ Necesidad de mecanismos de reconciliación y DLQ

### 10.2. ADR-CTX-UC09-002: Fallback Asíncrono para Validación Externa

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de Stud Books pueden ser lentas o estar inactivas, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Si la validación externa supera los 2000ms, el sistema acepta la solicitud localmente en estado "Pendiente de Validación Externa" y delega la sincronización a un job en segundo plano.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos
  - ✅ Resiliencia ante caídas de servicios externos
  - ⚠️ Requiere un mecanismo robusto de reintento y notificación de rechazo diferido
  - ⚠️ Necesita reconciliación periódica para detectar inconsistencias

### 10.3. ADR-CTX-UC09-003: Reconciliación Periódica con Stud Books

- **Estado**: ✅ Accepted
- **Contexto**: Los datos locales pueden divergir de los datos en Stud Books, requiriendo reconciliación periódica.
- **Decisión**: Implementar ReconciliationService que ejecuta reconciliación cada 24 horas con Stud Books.
- **Consecuencias**:
  - ✅ Consistencia eventual garantizada
  - ✅ Detección temprana de inconsistencias
  - ✅ Cumplimiento regulatorio
  - ⚠️ Overhead de reconciliación
  - ⚠️ Requiere scheduling periódico
  - ⚠️ Necesita monitoring de reconciliación

### 10.4. ADR-CTX-UC09-004: Lista Negra Configurable y Versionada

- **Estado**: ✅ Accepted
- **Contexto**: La lista de palabras prohibidas cambia con el tiempo y varía por Stud Book.
- **Decisión**: Mantener la lista negra en configuración externa actualizable sin redeploy, con versionado.
- **Consecuencias**:
  - ✅ Flexibilidad para actualizar lista sin cambios de código
  - ✅ Soporte para múltiples listas por Stud Book
  - ⚠️ Requiere proceso de actualización
  - ⚠️ Posibles falsos positivos que requieren revisión manual

### 10.5. ADR-CTX-UC09-005: Validación Multi-Nivel en Cadena

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples validaciones (formato, lista negra, prefijo, justificación) deben ejecutarse en un orden específico para proporcionar feedback claro.
- **Decisión**: Implementar Chain of Responsibility pattern para validaciones en orden: Formato → Lista Negra → Prefijo → Justificación.
- **Consecuencias**:
  - ✅ Feedback más claro y accionable para el usuario
  - ✅ Menor complejidad de manejo de errores
  - ⚠️ Latencia ligeramente mayor (~350ms vs ~100ms en paralelo)
  - ⚠️ Requiere orden específico de validaciones

### 10.6. ADR-CTX-UC09-006: Cifrado AES-256-GCM para Justificaciones

- **Estado**: ✅ Accepted
- **Contexto**: Las justificaciones contienen datos personales que requieren protección especial (GDPR Art. 5 y 16).
- **Decisión**: Implementar cifrado AES-256-GCM para justificaciones en reposo.
- **Consecuencias**:
  - ✅ Protección de datos personales
  - ✅ Cumplimiento de GDPR Art. 5 y 16
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 10.7. ADR-CTX-UC09-007: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de Stud Books, WAHO, SENASA y UMA-15/16 pueden fallar o tener latencia alta, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para Stud Book, WAHO, SENASA, UMA-15, UMA-16, KIZUSHI, Reconciliation y Job Scheduler.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 10.8. ADR-CTX-UC09-008: Distributed Locks para Solicitudes y Reconciliación

- **Estado**: ✅ Accepted
- **Contexto**: Las operaciones de solicitud y reconciliación podrían ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para solicitudes y 1h para reconciliación para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de colisiones de solicitud/reconciliación
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 10.9. ADR-CTX-UC09-009: MFA Obligatorio para Cambios Críticos

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios de nombre oficial son críticos y deben protegerse contra suplantación.
- **Decisión**: Requerir re-autenticación con MFA antes de procesar cambios de nombre oficial.
- **Consecuencias**:
  - ✅ Máxima seguridad para cambios críticos
  - ✅ Prevención de fraude y suplantación
  - ⚠️ Fricción adicional para el usuario
  - ⚠️ Requiere UX clara para el flujo MFA

### 10.10. ADR-CTX-UC09-010: Historial Append-Only con Firmas PQC

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios de nombre son vectores comunes de fraude en el mundo ecuestre (lavado de historial).
- **Decisión**: Cada cambio de nombre o alias debe ser sellado en KIZUSHI con PQC + LTV, haciendo imposible su alteración o eliminación sin dejar rastro.
- **Consecuencias**:
  - ✅ Prevención máxima de fraude y suplantación
  - ✅ Cumplimiento de no repudio legal
  - ⚠️ Overhead de performance mínimo por el sellado criptográfico (~500ms)
  - ⚠️ Dependencia crítica de KIZUSHI

---

## 11. Riesgos de Contexto e Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC09-001** | Fallo masivo de API de Stud Book durante gestión | 3 | 4 | 12 | Fallback a validación local + jobs de reconciliación | Integration Lead |
| **RISK-CTX-UC09-002** | Fuga de justificaciones | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-CTX-UC09-003** | Fuga de historial | 2 | 5 | 10 | Append-only + PQC + access control | Security Lead |
| **RISK-CTX-UC09-004** | Stud Book no disponible | 3 | 4 | 12 | Multi-Stud Book + fallback asíncrono | SRE Lead |
| **RISK-CTX-UC09-005** | WAHO no disponible | 3 | 3 | 9 | Reglas cacheadas + fallback local | Integration Lead |
| **RISK-CTX-UC09-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CTX-UC09-007** | Lista negra desactualizada | 3 | 3 | 9 | Proceso de actualización semestral | Legal Counsel |
| **RISK-CTX-UC09-008** | Intento de fraude con cambio de nombre | 2 | 5 | 10 | MFA obligatorio + audit inmutable + justificación | Security Lead |
| **RISK-CTX-UC09-009** | Race condition en solicitudes concurrentes | 3 | 3 | 9 | Optimistic locking + testing | Architect |
| **RISK-CTX-UC09-010** | Timeout de validación Stud Book | 4 | 3 | 12 | Timeout configurable + fallback asíncrono | Integration Lead |
| **RISK-CTX-UC09-011** | Pérdida de justificación en audit trail | 1 | 5 | 5 | Testing exhaustivo + monitoring | DBA Lead |
| **RISK-CTX-UC09-012** | Job de reintento no se ejecuta | 2 | 4 | 8 | Monitoring + alertas + manual fallback | SRE Lead |
| **RISK-CTX-UC09-013** | Inconsistencia entre nombre local y Stud Book | 3 | 4 | 12 | ReconciliationService periódico | Integration Lead |
| **RISK-CTX-UC09-014** | Bypass de MFA | 1 | 5 | 5 | Validación estricta en backend | Security Lead |
| **RISK-CTX-UC09-015** | Exposición de datos personales en justificación | 2 | 4 | 8 | Cifrado AES-256-GCM + control de acceso | DPO |

---

## 12. Referencias Cruzadas de Herramientas

### 12.1. Herramientas de Desarrollo y Testing

| Categoría | Herramienta | Uso en UMA-09 |
|-----------|-------------|---------------|
| **Load Testing** | k6, Artillery | Pruebas de carga de endpoints de gestión y procesamiento |
| **Database Benchmarking** | pgbench | Pruebas de performance de queries de gestión y rollback |
| **Sandbox Testing** | Custom tools | Pruebas de aislamiento y límites de recursos de solicitudes |
| **Observability** | OpenTelemetry, Prometheus, Grafana | Monitoreo de métricas de gestión, checkpoints y fallbacks |

### 12.2. Herramientas de Documentación y Modelado

| Categoría | Herramienta | Uso en UMA-09 |
|-----------|-------------|---------------|
| **Diagramming** | Mermaid, Lucidchart, draw.io | Diagramas de contexto, dependencias y flujos de valor |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

### 12.3. Herramientas de Integración

| Categoría | Herramienta | Uso en UMA-09 |
|-----------|-------------|---------------|
| **API Gateway** | Kong, AWS API Gateway | Routing, rate limiting, WAF |
| **Event Streaming** | Apache Kafka | Publicación y consumo de eventos de dominio |
| **Cache** | Redis | Circuit breakers, distributed locks, checkpoints |
| **Storage** | AWS S3 | Almacenamiento inmutable de justificaciones y LTV Archives |
| **Cryptography** | AWS KMS, HashiCorp Vault | Gestión de claves de cifrado |

---

## 13. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del documento de Contexto y Referencias Cruzadas para UMA-09, incluyendo mapa de dependencias, puntos de contacto de integración, referencias cruzadas con EPIC 01, 00_Global y estándares externos, matriz de artefactos, trazabilidad, 10 ADRs de contexto/integración y 15 riesgos |

---

## 14. Anexos

- **Anexo A:** Diagrama de Flujo de Valor en Mermaid (source code)
- **Anexo B:** Mapa de Dependencias de Casos de Uso en Mermaid (source code)
- **Anexo C:** Especificación de Eventos CloudEvents para UMA-09
- **Anexo D:** OpenAPI Specification para endpoints de integración con Stud Books
- **Anexo E:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo F:** Lista de Reglas de Nomenclatura de Stud Books
- **Anexo G:** Procedimiento de Reconciliación con Stud Book
- **Anexo H:** Procedimiento de Fallback Asíncrono
- **Anexo I:** Procedimiento de Rollback Transaccional de Gestión
- **Anexo J:** TOGAF Architecture Framework
- **Anexo K:** ISO/IEC/IEEE 29148 - Systems and software engineering
- **Anexo L:** WAHO Naming Rules
- **Anexo M:** ISO 11784/11785 Standard
- **Anexo N:** UELN Standard (WAHO)
- **Anexo O:** SENASA Resolución 211/2019
- **Anexo P:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Q:** GDPR Art. 5 - Principios de Tratamiento
- **Anexo R:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo S:** W3C DID Core Specification
- **Anexo T:** RFC 3126 - Long-Term Validation
- **Anexo U:** RFC 3161 - Timestamps
- **Anexo V:** ISO 27001 - Security Management
- **Anexo W:** SOC 2 Type II - Security Controls
- **Anexo X:** Lista de Stud Books Oficiales
- **Anexo Y:** Lista de Palabras Prohibidas
- **Anexo Z:** Lista de Reglas de Nomenclatura
- **Anexo AA:** Configuración de MFA
- **Anexo AB:** Plantilla de Justificación para Cambio de Nombre
- **Anexo AC:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AD:** Procedimiento de Auditoría de Solicitudes
- **Anexo AE:** Procedimiento de Recovery de Checkpoints
- **Anexo AF:** Procedimiento de Notificación de Breach de Justificaciones
- **Anexo AG:** Procedimiento de Notificación de Breach de Historial

---

<div align="center">
<i>馬 — "Caballo" — Contexto e integración como pilares de la gestión de identidad nominal exitosa en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene el contexto del EPIC y las referencias cruzadas del UC UMA-09. Acceso obligatorio para Enterprise Architects, Product Owners, Integration Leads, Data Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>