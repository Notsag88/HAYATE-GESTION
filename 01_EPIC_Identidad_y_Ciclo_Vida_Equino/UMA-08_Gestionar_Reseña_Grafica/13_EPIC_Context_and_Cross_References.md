# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Enterprise Architects, Product Owners, Integration Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** TOGAF, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, W3C DID Core, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del UC08 en el EPIC 01](#2-contexto-del-uc08-en-el-epic-01)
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

Este documento **EPIC Context and Cross References** establece el **contexto arquitectónico y de negocio** del caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)** dentro del ecosistema HAYATE. Define las **dependencias upstream y downstream**, los **puntos de contacto de integración** (APIs, eventos de dominio, flujos de datos) y las **referencias cruzadas** exhaustivas con todos los artefactos del proyecto y estándares externos aplicables.

A diferencia de los UCs operativos diarios (UMA-01 a UMA-07), UC08 actúa como el **sistema de gestión multimedia** que permite a los santuarios documentar visualmente el ciclo de vida de los equinos, con garantías de integridad, transformaciones configurables, detección de duplicadas por hash perceptual, gestión de visibilidad, versionado con preservación de historial, eliminación segura con cuarentena, y protección especial de datos sensibles (GDPR Art. 25).

### 1.2. Propósito

1. **Situar UMA-08** en el contexto global del EPIC 01 y la arquitectura empresarial
2. **Mapear dependencias** críticas con otros UCs (UMA-01 a UMA-20)
3. **Definir contratos de integración** claros (endpoints, payloads, eventos CloudEvents)
4. **Establecer trazabilidad** bidireccional desde requisitos de negocio hasta implementación y pruebas
5. **Documentar decisiones arquitectónicas** (ADRs) que impactan el contexto y la integración
6. **Identificar y mitigar riesgos** de integración y contexto
7. **Facilitar la comunicación** entre equipos de negocio, desarrollo, datos, legal y compliance

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del UC08** en el EPIC 01 con flujo de valor
- ✅ **Mapa de dependencias** de casos de uso (upstream y downstream)
- ✅ **Puntos de contacto** de integración (APIs, eventos, datos)
- ✅ **Referencias cruzadas** con todos los documentos del EPIC 01 y 00_Global
- ✅ **Referencias cruzadas** con estándares externos (ISO, UELN, SENASA, GDPR, EXIF)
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
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: 77 RFs + 68 RNFs |
| `10_UC_Specific_Data_Model.md` (UMA-08) | **Complementa**: Estructura de datos y flujos |
| `11_UC_Specific_Security_Threats.md` (UMA-08) | **Complementa**: Amenazas a integraciones |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-08) | **Complementa**: SLAs y métricas de integración |

---

## 2. Contexto del UC08 en el EPIC 01

### 2.1. Rol Estratégico de UMA-08

UMA-08 es el **sistema de gestión multimedia** crítico del EPIC 01. Mientras que los UCs operativos (UMA-01 a UMA-07) gestionan el ciclo de vida diario de los equinos, UMA-08 permite la **documentación visual completa** de cada equino, garantizando que:

1. **No se pierda información histórica** durante la gestión multimedia
2. **Se mantenga la integridad referencial** (equinos, fotos, versiones, miniaturas, tags)
3. **Se apliquen las reglas de negocio actuales** (validación de formatos, tamaños, integridad)
4. **Se protejan los datos sensibles** (fotos, GPS) según GDPR Art. 25
5. **Se permita la recuperación** ante fallos masivos (rollback transaccional, cuarentena)

### 2.2. Flujo de Valor en el EPIC 01

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Fuentes["Fuentes de Datos"]
        Camara["Camara/Movil<br/>(Fotos originales)"]
        Legacy["Sistemas Legacy<br/>(Fotos historicas)"]
    end

    subgraph UC08["UMA-08: Resena Grafica"]
        Parse["Parseo Multi-formato<br/>(JPEG, PNG, HEIC, WebP, TIFF)"]
        Transform["Transformacion y Validacion"]
        Validate["Validacion y Deteccion de Duplicadas"]
        Associate["Asociacion con Equinos"]
        Async["Procesamiento Asincrono<br/>(Miniaturas, Hash)"]
        Rollback["Rollback Transaccional"]
    end

    subgraph Core["Core Identity (UMA-01 a UMA-07)"]
        note1["Identidad establecida,<br/>listo para operaciones diarias"]
    end

    subgraph Downstream["Genealogia y Pasaporte (UMA-11, UMA-15, UMA-17)"]
        note2["Fotos disponibles para<br/>perfil integral y pasaportes"]
    end

    Camara --> Parse
    Legacy --> Parse
    Parse --> Transform
    Transform --> Validate
    Validate --> Associate
    Associate --> Async
    Async --> Core
    Core --> Downstream

    Rollback -.->|Recovery ante fallos| Async

    classDef source fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef process fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef core fill:#B2945B,stroke:#7A653D,color:#fff
    classDef downstream fill:#B25B68,stroke:#7A3D45,color:#fff

    class Camara,Legacy source
    class Parse,Transform,Validate,Associate,Async,Rollback process
    class Core core
    class Downstream downstream
```

### 2.3. Garantías de UMA-08

| Garantía | Descripción | Implementación |
|----------|-------------|----------------|
| **Integridad referencial** | Fotos, versiones, miniaturas, tags asociados correctamente | Foreign keys + constraints |
| **Protección de datos sensibles** | Fotos y GPS cifrados con AES-256-GCM | Triggers de cifrado automático |
| **Recuperación ante fallos** | Rollback transaccional completo | Unit of Work pattern |
| **Audit trail inmutable** | Todas las operaciones registradas con firmas PQC | Append-only tables + KIZUSHI |
| **Consentimiento explícito** | GPS solo con consentimiento versionado | ConsentValidator + GDPR Art. 25 |
| **Visibilidad configurable** | Control granular por foto | VisibilidadFoto VO + UMA-16 |
| **Versionado con historial** | Preservación completa de cambios | FotoVersion entity + snapshot |
| **Eliminación segura** | Cuarentena de 30 días antes de eliminación definitiva | Soft delete + cuarentena |
| **Detección de duplicadas** | Hash perceptual para fotos similares | HashPerceptual VO + pHash/dHash |
| **Distribución global** | Miniaturas servidas desde CDN | CDNManager + invalidación rápida |

---

## 3. Mapa de Dependencias de Casos de Uso

### 3.1. Dependencias Upstream (UMA-08 depende de)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-01** | Modelo de equino identificado | Datos | Las fotos no pueden asociarse a equinos existentes |
| **UMA-02** | Modelo de equino NN | Datos | Las fotos no pueden asociarse a equinos NN |
| **UMA-03** | Reglas de regularización de identificadores | Regla de Negocio | Las fotos no se regularizan correctamente |
| **UMA-04** | Asignación de identificadores (UELN, DID) | Integración | Fallback a asignación local o fallo del job |
| **UMA-05** | Detección de duplicados de equinos | Integración | Fallback a detección local heurística |
| **UMA-06** | Modelo de nacimiento | Datos | Las fotos de nacimiento no están disponibles |
| **UMA-07** | Importación masiva de equinos legacy | Datos | Los equinos legacy no tienen fotos asociadas |
| **SHUGO IAM** | Autenticación y autorización | Seguridad | El UC no puede ejecutarse |
| **HITO** | Validación de actores y relaciones | Datos | Las fotos no pueden asociarse a actores válidos |
| **KIZUSHI** | Audit trail y sellado PQC | Compliance | No hay compliance legal |
| **S3 WORM** | Almacenamiento inmutable | Storage | Las fotos no pueden almacenarse |
| **CDN** | Distribución global de miniaturas | Performance | Degradación de performance |

### 3.2. Dependencias Downstream (Otros UCs dependen de UMA-08)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-15** | Perfil integral con fotos | Datos | El perfil integral no muestra fotos |
| **UMA-16** | Control de visibilidad | Integración | Las políticas de visibilidad no se aplican |
| **UMA-17** | Pasaporte de Vida con fotos | Datos | No se pueden generar pasaportes con fotos |
| **SENASA** | Documentación visual | Compliance | No se puede notificar a SENASA |
| **Stud Books** | Documentación visual | Compliance | No se puede notificar a stud books |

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
        SHUGO["SHUGO IAM<br/>(Auth + AuthZ)"]
        HITO["HITO<br/>(Actores)"]
        KIZUSHI["KIZUSHI<br/>(Audit + PQC)"]
        S3["S3 WORM<br/>(Storage)"]
        CDN["CDN<br/>(Distribucion)"]
    end

    subgraph UC08["UMA-08: Resena Grafica"]
        UC08Node["Gestion Multimedia<br/>de Fotos"]
    end

    subgraph Downstream["Dependencias Downstream"]
        UMA15["UMA-15<br/>(Perfil Integral)"]
        UMA16["UMA-16<br/>(Visibilidad)"]
        UMA17["UMA-17<br/>(Pasaporte de Vida)"]
        SENASA["SENASA<br/>(Regulador)"]
        StudBook["Stud Books<br/>(Registros Genealogicos)"]
    end

    UMA01 -->|Provee modelo de equino| UC08
    UMA02 -->|Provee modelo de equino NN| UC08
    UMA03 -->|Provee reglas de regularizacion| UC08
    UMA04 -->|Provee asignacion de IDs| UC08
    UMA05 -->|Provee deteccion de duplicados| UC08
    UMA06 -->|Provee modelo de nacimiento| UC08
    UMA07 -->|Provee equinos legacy| UC08
    SHUGO -->|Autenticacion y autorizacion| UC08
    HITO -->|Validacion de actores| UC08
    KIZUSHI -->|Audit trail + sellado| UC08
    S3 -->|Almacenamiento inmutable| UC08
    CDN -->|Distribucion global| UC08

    UC08 -->|Provee fotos para perfil| UMA15
    UC08 -->|Dispara control de visibilidad| UMA16
    UC08 -->|Provee fotos para pasaporte| UMA17
    UC08 -->|Notifica fotos oficiales| SENASA
    UC08 -->|Notifica fotos genealogicas| StudBook

    classDef upstream fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef uc08 fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef downstream fill:#B25B68,stroke:#7A3D45,color:#fff

    class UMA01,UMA02,UMA03,UMA04,UMA05,UMA06,UMA07,SHUGO,HITO,KIZUSHI,S3,CDN upstream
    class UC08Node uc08
    class UMA15,UMA16,UMA17,SENASA,StudBook downstream
```

---

## 4. Puntos de Contacto de Integración (APIs, Eventos, Datos)

### 4.1. Integración por APIs (Síncrona)

| Sistema | Endpoint | Método | Payload | Respuesta | Timeout | Fallback |
|---------|----------|--------|---------|-----------|---------|----------|
| **UMA-04** | `/v1/identificadores/asignar-bulk` | POST | `{ equinos: [...] }` | `{ ids_asignados: [...] }` | 1000ms | Asignación local + job de reconciliación |
| **UMA-05** | `/v1/duplicados/detectar-bulk` | POST | `{ fotos: [...] }` | `{ duplicadas: [...] }` | 2000ms | Detección local heurística |
| **SHUGO KAGI** | `/oauth2/introspect` | POST | `{ token: "..." }` | `{ active: true, claims: {...} }` | 500ms | Token cache local |
| **SHUGO TORII** | `/opa/evaluate` | POST | `{ input: {...} }` | `{ result: {allow: true} }` | 500ms | Policies cache |
| **SHUGO KIZUNA** | `/graphql` | POST | `{ query: "...", variables: {...} }` | `{ data: {...} }` | 1000ms | Relaciones cache |
| **HITO** | `/v1/actores/relaciones` | GET | `actor_did, equino_id` | `{ relacion: "propietario" }` | 500ms | Relaciones cache |
| **KIZUSHI** | `/v1/audit/entries` | POST | `{ entry: {...} }` | `{ id: "..." }` | 1000ms | Buffer local + retry |
| **KIZUSHI** | `/v1/seal/events` | POST | `{ events: [...] }` | `{ ltv_archive_ref: "..." }` | 2000ms | Buffer local + retry |
| **S3 WORM** | `PUT /{bucket}/{key}` | PUT | Binary data | `{ etag: "..." }` | 5000ms | Queue local |
| **CDN** | `POST /upload` | POST | `{ miniaturas: [...] }` | `{ urls: [...] }` | 1000ms | S3 directo |
| **CDN** | `POST /invalidate` | POST | `{ foto_id: "..." }` | `{ status: "ok" }` | 500ms | Manual |

### 4.2. Integración por Eventos (Asíncrona - CloudEvents)

| Evento | Topic Kafka | Consumers | Payload Clave | Retries | DLQ |
|--------|-------------|-----------|---------------|---------|-----|
| **uma.foto.subida** | `uma.foto.subida` | UMA-15, UMA-17, Audit | `foto_id`, `equino_id`, `archivo` | 3 | Sí |
| **uma.foto.eliminada** | `uma.foto.eliminada` | UMA-15, UMA-16, Audit, CDN | `foto_id`, `fecha_eliminacion` | 3 | Sí |
| **uma.foto.visibilidad** | `uma.foto.visibilidad` | UMA-16, CDN | `foto_id`, `visibilidad_anterior`, `visibilidad_nueva` | 3 | Sí |
| **uma.foto.versionada** | `uma.foto.versionada` | UMA-15, Audit | `foto_id`, `version_anterior_id`, `version_nueva_id` | 3 | Sí |
| **uma.foto.duplicada** | `uma.foto.duplicada` | Audit, NOTIFY | `foto_id`, `foto_similar_id`, `similitud` | 3 | Sí |
| **uma.foto.geolocalizacion** | `uma.foto.geolocalizacion` | Audit | `foto_id`, `consentimiento_id`, `ubicacion` | 3 | Sí |
| **uma.consentimiento.otorgado** | `uma.consentimiento.otorgado` | Audit | `consentimiento_id`, `actor_did`, `foto_id` | 3 | Sí |
| **uma.consentimiento.revocado** | `uma.consentimiento.revocado` | Audit | `consentimiento_id`, `actor_did`, `foto_id` | 3 | Sí |
| **uma.miniatura.generada** | `uma.miniatura.generada` | Audit, CDN | `foto_id`, `miniatura_id`, `tamano`, `cdn_url` | 3 | Sí |
| **uma.hash.calculado** | `uma.hash.calculado` | Audit | `foto_id`, `hash_id`, `algoritmo`, `valor` | 3 | Sí |

### 4.3. Integración por Datos (Shared Database / Data Lake)

| Tabla/Vista | Propósito | Acceso | Retención |
|-------------|-----------|--------|-----------|
| `uma.fotos` | Estado de la foto | UMA-08 (RW), UMA-15 (R), UMA-16 (R) | Permanente (soft delete) |
| `uma.foto_versiones` | Historial de versiones | UMA-08 (RW), Audit (R) | Permanente |
| `uma.foto_miniaturas` | Miniaturas generadas | UMA-08 (RW), CDN (R) | Permanente |
| `uma.foto_tags` | Etiquetas asociadas | UMA-08 (RW) | Permanente |
| `uma.consentimientos_geolocalizacion` | Consentimientos GPS (append-only) | UMA-08 (W), Audit (R), DPO (R) | Permanente |
| `uma.fotos_eliminadas` | Fotos en cuarentena | UMA-08 (RW) | 30 días + archivado |
| `uma.archivos_foto` | Archivos de fotos cifrados | UMA-08 (RW), DPO (R) | Permanente |
| `uma.metadata_exif` | Metadata EXIF | UMA-08 (RW) | Permanente |
| `uma.ubicaciones_gps` | Ubicaciones GPS cifradas | UMA-08 (RW), DPO (R) | Permanente |
| `uma.hashes_perceptuales` | Hashes perceptuales | UMA-08 (RW) | Permanente |
| `uma.checksums_foto` | Checksums SHA-256 | UMA-08 (RW) | Permanente |
| `uma.visibilidades_foto` | Configuraciones de visibilidad | UMA-08 (RW), UMA-16 (R) | Permanente |
| `uma.etiquetas` | Etiquetas reutilizables | UMA-08 (RW) | Permanente |
| `uma.audit_entries` | Audit trail inmutable (append-only) | UMA-08 (W), Audit (R) | Permanente |

---

## 5. Referencias Cruzadas con Documentos del EPIC 01

| Documento | Secciones Relevantes | Relación con UMA-08 |
|-----------|----------------------|---------------------|
| `01_Requirements_Specification.md` | RF-001 a RF-077, RNF-001 a RNF-068 | **Fuente primaria** de requisitos funcionales y no funcionales |
| `02_Use_Case_Diagram.md` | Actores, Casos de Uso | Define los actores (Coordinador, Veterinario, Propietario) y el alcance del caso de uso |
| `03_Activity_Diagram.md` | Flujos de actividad | Define los flujos que UMA-08 debe implementar (parseo, transformación, validación, rollback) |
| `04_Initial_Domain_Model.md` | Entidades, VOs | Define las entidades (Foto, FotoVersion, FotoMiniatura, etc.) que UMA-08 manipula |
| `05_State_Machine_Diagram.md` | Estados de foto | Define la máquina de estados (Activa, Versionada, Eliminada, EnCuarentena) |
| `06_Robustness_Diagram.md` | Componentes BCE | Define los componentes (FileValidator, PhotoEncryptor, etc.) que UMA-08 utiliza |
| `07_Sequence_Diagram.md` | Interacciones | Define la secuencia temporal de las integraciones con UMA-15, UMA-16, CDN, S3 |
| `08_Final_Class_Design.md` | Clases | Define las clases concretas que implementan la lógica de UMA-08 |
| `09_Modern_Artifacts.md` | C4, Event Storming | Proporciona la visión arquitectónica y de eventos de UMA-08 |
| `10_UC_Specific_Data_Model.md` | Tablas, Índices, Triggers | Define el esquema físico de PostgreSQL para UMA-08 |
| `11_UC_Specific_Security_Threats.md` | Amenazas, Controles | Define las amenazas específicas de la gestión multimedia y sus controles |
| `12_UC_Specific_Performance_Benchmarks.md` | SLAs, Métricas | Define los targets de performance para las operaciones de UMA-08 |

---

## 6. Referencias Cruzadas con Documentos de 00_Global

| Documento | Secciones Relevantes | Relación con UMA-08 |
|-----------|----------------------|---------------------|
| `05_Data_Dictionary.md` | Diccionario de datos global | Alinea los nombres de campos y tipos de datos de las fotos con el esquema HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP, AES-256-GCM | Define los algoritmos usados para cifrar fotos, GPS y firmar eventos |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR Art. 25 | Define las políticas de retención para `uma.archivos_foto` y `uma.consentimientos_geolocalizacion` |
| `11_Privacy_Framework.md` | Marco de privacidad global | Define los controles de privacidad para el procesamiento de fotos y GPS |
| `Observability_Strategy.md` | Monitoreo, Alertas, Dashboards | Define los dashboards y alertas de performance para UMA-08 |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup | Define el RTO/RPO para las tablas de UMA-08 y la estrategia de checkpointing |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura | Define los costos de los recursos de UMA-08 (S3 WORM, CDN, KIZUSHI) |
| `Compliance_Framework.md` | Marco regulatorio | Alinea UMA-08 con ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25, EXIF 3.0 |

---

## 7. Referencias Cruzadas con Estándares Externos

| Estándar | Organización | URL | Aplicación en UMA-08 |
|----------|--------------|-----|----------------------|
| **TOGAF** | The Open Group | https://www.opengroup.org/togaf | Arquitectura empresarial y contexto del UC |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos y trazabilidad |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Validación de microchips visibles en fotos |
| **UELN Standard** | WAHO | https://www.waho.org/ | Validación y asignación de UELN visible en fotos |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Documentación visual de identificación equina |
| **Stud Book Standards** | WAHO | https://www.waho.org/ | Documentación visual de registros genealógicos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Trazabilidad histórica de las fotos de equinos |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos de fotos y GPS |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design para el procesamiento de fotos y GPS |
| **GDPR Art. 30** | UE | https://gdpr.eu/article-30 | ROPA para audit trail de fotos |
| **GDPR Art. 32** | UE | https://gdpr.eu/article-32 | Seguridad de fotos y GPS |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Asignación de DIDs a audit trail de fotos |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Algoritmos de firma PQC para sellado de eventos |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation de eventos de gestión |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps de eventos de gestión |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad de fotos y audit trail |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad de fotos |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad de galerías de fotos |
| **CloudEvents 1.0.2** | CNCF | https://cloudevents.io/ | Formato de eventos de dominio |

---

## 8. Matriz de Artefactos vs. Requisitos

### 8.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-077 | RNF-013 a RNF-034 | 100% |
| **C4 Containers** | RF-001 a RF-077 | RNF-001 a RNF-034 | 100% |
| **C4 Components** | RF-001 a RF-077 | RNF-001 a RNF-068 | 100% |
| **Event Storming** | RF-001 a RF-077 | RNF-017 a RNF-019, RNF-051 | 100% |
| **Data Flow** | RF-001 a RF-077 | RNF-030 a RNF-046 | 100% |
| **Dependency Map** | RF-001 a RF-077 | RNF-001 a RNF-068 | 100% |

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

| Elemento de UMA-08 | Origen |
|--------------------|--------|
| **Parseo Multi-formato** | `03_Activity_Diagram.md` (Flujo de parseo), `01_Requirements_Specification.md` (RF-001 a RF-005) |
| **Transformación y Validación** | `03_Activity_Diagram.md` (Flujo de transformación), `01_Requirements_Specification.md` (RF-010 a RF-015) |
| **Detección de Duplicadas** | `07_Sequence_Diagram.md` (Integración con Hash Perceptual), `01_Requirements_Specification.md` (RF-021) |
| **Asociación con Equino** | `07_Sequence_Diagram.md` (Integración con HITO), `01_Requirements_Specification.md` (RF-022) |
| **Procesamiento Asíncrono** | `09_Modern_Artifacts.md` (Async Processing), `01_Requirements_Specification.md` (RF-018) |
| **Rollback Transaccional** | `11_UC_Specific_Security_Threats.md` (Rollback Security), `01_Requirements_Specification.md` (RF-040 a RF-042) |
| **Protección de Fotos** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 25), `01_Requirements_Specification.md` (RF-016) |
| **Protección de GPS** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 25), `01_Requirements_Specification.md` (RF-035 a RF-038) |
| **Versionado** | `05_State_Machine_Diagram.md` (Estados de versión), `01_Requirements_Specification.md` (RF-043 a RF-044) |
| **Eliminación Segura** | `05_State_Machine_Diagram.md` (Estados de eliminación), `01_Requirements_Specification.md` (RF-040 a RF-042) |
| **Integración con UMA-15** | `07_Sequence_Diagram.md` (Notificación a UMA-15), `01_Requirements_Specification.md` (RF-046 a RF-047) |
| **Integración con UMA-16** | `07_Sequence_Diagram.md` (Notificación a UMA-16), `01_Requirements_Specification.md` (RF-049 a RF-050) |

### 9.2. Trazabilidad hacia Adelante (Forward Traceability)

| Elemento de UMA-08 | Destino |
|--------------------|---------|
| **Parseo Multi-formato** | `13_Test_Strategy_and_Acceptance.md` (Tests de parseo), Repositorio (Implementación de parsers) |
| **Transformación y Validación** | `13_Test_Strategy_and_Acceptance.md` (Tests de transformación), Repositorio (Implementación de transformers) |
| **Detección de Duplicadas** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con Hash Perceptual) |
| **Asociación con Equino** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con HITO) |
| **Procesamiento Asíncrono** | `13_Test_Strategy_and_Acceptance.md` (Tests de jobs y checkpoints) |
| **Rollback Transaccional** | `13_Test_Strategy_and_Acceptance.md` (Tests de rollback), `Disaster_Recovery_Plan.md` |
| **Protección de Fotos** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |
| **Protección de GPS** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |
| **Versionado** | `13_Test_Strategy_and_Acceptance.md` (Tests de versionado) |
| **Eliminación Segura** | `13_Test_Strategy_and_Acceptance.md` (Tests de eliminación) |
| **Integración con UMA-15** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración) |
| **Integración con UMA-16** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración) |

### 9.3. Diagrama de Trazabilidad

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Requisitos["Requisitos de Negocio"]
        REQ01["RF-001 a RF-077<br/>(Requisitos Funcionales)"]
        REQ02["RNF-001 a RNF-068<br/>(Requisitos No Funcionales)"]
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

    classDef req fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef design fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef impl fill:#B2945B,stroke:#7A653D,color:#fff
    classDef valid fill:#B25B68,stroke:#7A3D45,color:#fff

    class REQ01,REQ02 req
    class UC,ACT,DM,SM,RD,SD,CD,MA design
    class DB,SEC,PERF,CODE impl
    class TEST,BDD,UAT valid
```

---

## 10. ADRs de Contexto e Integración

### 10.1. ADR-CTX-UC08-001: Integración Event-Driven con UMA-15 y UMA-16

- **Estado**: ✅ Accepted
- **Contexto:** La gestión de fotos requiere actualizar el perfil integral (UMA-15) y aplicar políticas de visibilidad (UMA-16) de forma consistente y escalable.
- **Decisión**: Utilizar integración event-driven (Kafka) para notificar cambios de fotos, con fallback a APIs síncronas si es necesario.
- **Consecuencias**:
  - ✅ Mejor performance y escalabilidad para volúmenes masivos
  - ✅ Desacoplamiento de los sistemas de perfil y visibilidad
  - ⚠️ Mayor complejidad en el manejo de estados (eventual consistency)
  - ⚠️ Necesidad de mecanismos de reconciliación y DLQ

### 10.2. ADR-CTX-UC08-002: Fallback Graceful para Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de CDN, S3, SENASA, Stud Books y UMA-15/16 pueden fallar o tener latencia alta durante la gestión multimedia, lo que no debe bloquear todo el proceso.
- **Decisión**: Implementar fallbacks graceful: S3 directo si CDN falla, queue local si S3 falla, validación manual si hash falla, notificación diferida si SENASA/Stud Books fallan, buffer + retry si UMA-15/16 fallan.
- **Consecuencias**:
  - ✅ Continuidad del proceso de gestión
  - ✅ Resiliencia ante fallos de sistemas externos
  - ⚠️ Requiere procesos manuales o jobs de reconciliación para completar la gestión
  - ⚠️ Mayor complejidad en el monitoreo de estados "pendientes"

### 10.3. ADR-CTX-UC08-003: CDN con Invalidación Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos deben servirse rápidamente a usuarios en todo el mundo, pero la invalidación de cache puede ser lenta.
- **Decisión**: Usar CDN con invalidación rápida (< 100ms) al cambiar visibilidad.
- **Consecuencias**:
  - ✅ Performance global
  - ✅ Mejor experiencia de usuario
  - ✅ Reducción de carga en S3
  - ⚠️ Costo adicional de CDN
  - ⚠️ Complejidad de invalidación
  - ⚠️ Posible cache stale si invalidación falla

### 10.4. ADR-CTX-UC08-004: S3 WORM con Retention de 20 Años

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos y LTV Archives deben almacenarse de forma inmutable con retención de 20+ años para cumplimiento legal.
- **Decisión**: Usar S3 WORM con Object Lock y retention policies de 20 años.
- **Consecuencias**:
  - ✅ Cumplimiento de requisitos legales
  - ✅ Inmutabilidad garantizada
  - ✅ Durabilidad de 99.999999999%
  - ⚠️ Costo de storage
  - ⚠️ Complejidad de gestión de retention
  - ⚠️ Imposibilidad de eliminar antes de 20 años

### 10.5. ADR-CTX-UC08-005: Circuit Breakers en Redis para APIs Externas

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de CDN, S3, SENASA, Stud Books, UMA-15 y UMA-16 pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para CDN, S3, SENASA, Stud Books, UMA-15, UMA-16, KIZUSHI y Hash Perceptual Service.
- **Consecuencias**:
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

### 10.6. ADR-CTX-UC08-006: Distributed Locks para Versionado y Eliminación

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de versionado y eliminación deben ser únicas globalmente, incluso en entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para versionado y 1h para eliminación para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de colisiones de versionado/eliminación
  - ✅ Coordinación entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de lock si Redis cae
  - ⚠️ Necesita monitoring de locks

### 10.7. ADR-CTX-UC08-007: Checkpointing para Recovery de Generación de Miniaturas

- **Estado**: ✅ Accepted
- **Contexto:** La generación de miniaturas puede fallar a mitad de camino (ej. timeout de CDN, fallo de red), y reiniciar desde cero sería inaceptable en términos de tiempo y recursos.
- **Decisión**: Implementar checkpointing periódico (por miniatura o por N miniaturas) para permitir la reanudación de la generación desde el último punto exitoso.
- **Consecuencias**:
  - ✅ Reducción drástica del tiempo de recovery ante fallos
  - ✅ Mejor experiencia de usuario y uso de recursos
  - ⚠️ Overhead de escritura en BD/Redis por cada checkpoint
  - ⚠️ Complejidad en la lógica de reanudación (idempotencia)

### 10.8. ADR-CTX-UC08-008: Jobs de Reintento con Exponential Backoff

- **Estado**: ✅ Accepted
- **Contexto:** Las notificaciones a SENASA, Stud Books, UMA-15, UMA-16 y la sincronización con CDN pueden fallar temporalmente, requiriendo reintentos.
- **Decisión**: Implementar jobs de reintento con exponential backoff (1min, 5min, 15min, 1h, 6h) y máximo de 5 reintentos.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos transitorios
  - ✅ Reducción de carga en APIs externas
  - ✅ Audit trail de reintentos
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere monitoring de jobs
  - ⚠️ Necesita intervención manual tras 5 fallos

### 10.9. ADR-CTX-UC08-009: Batch Processing para Operaciones Masivas

- **Estado**: ✅ Accepted
- **Contexto:** La generación de miniaturas, cálculo de hashes perceptuales y detección de duplicadas pueden involucrar miles de fotos simultáneamente.
- **Decisión**: Implementar batch processing con tamaño de lote configurable (default 100 fotos) y procesamiento paralelo de lotes.
- **Consecuencias**:
  - ✅ Mejor uso de recursos
  - ✅ Mayor throughput
  - ✅ Control de uso de memoria
  - ⚠️ Complejidad de manejo de lotes fallidos
  - ⚠️ Necesita monitoring de progreso
  - ⚠️ Requiere checkpointing para recovery

### 10.10. ADR-CTX-UC08-010: Bidirectional Integration con UMA-15 y UMA-16

- **Estado**: ✅ Accepted
- **Contexto:** UMA-08 debe integrarse bidireccionalmente con UMA-15 (perfil integral) y UMA-16 (visibilidad) para mantener consistencia.
- **Decisión**: Implementar integración bidireccional mediante eventos de dominio (Kafka) y APIs síncronas para casos críticos.
- **Consecuencias**:
  - ✅ Consistencia entre sistemas
  - ✅ Desacoplamiento mediante eventos
  - ✅ Escalabilidad
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Necesita reconciliación periódica
  - ⚠️ Requiere monitoring de integraciones

---

## 11. Riesgos de Contexto e Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC08-001** | Fallo masivo de API de CDN/S3 durante gestión | 3 | 4 | 12 | Fallback a S3 directo/queue local + jobs de reconciliación | Integration Lead |
| **RISK-CTX-UC08-002** | Fuga de fotos privadas | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-CTX-UC08-003** | Fuga de GPS | 2 | 5 | 10 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-CTX-UC08-004** | CDN no disponible | 3 | 4 | 12 | Multi-CDN + fallback a S3 directo | SRE Lead |
| **RISK-CTX-UC08-005** | S3 no disponible | 2 | 5 | 10 | Multi-region + fallback a queue local | SRE Lead |
| **RISK-CTX-UC08-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-CTX-UC08-007** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-CTX-UC08-008** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-CTX-UC08-009** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-CTX-UC08-010** | Costos de storage/CDN exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-CTX-UC08-011** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-CTX-UC08-012** | Fotos de personas sin consentimiento | 3 | 4 | 12 | Face detection + aviso + consentimiento | DPO + UX Designer |
| **RISK-CTX-UC08-013** | Cache stale en CDN | 3 | 3 | 9 | Invalidación rápida + monitoring | SRE Lead |
| **RISK-CTX-UC08-014** | Versión anterior de foto no accesible | 2 | 3 | 6 | Testing de versionado + monitoring | QA Lead |
| **RISK-CTX-UC08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 12. Referencias Cruzadas de Herramientas

### 12.1. Herramientas de Desarrollo y Testing

| Categoría | Herramienta | Uso en UMA-08 |
|-----------|-------------|---------------|
| **Load Testing** | k6, Artillery | Pruebas de carga de endpoints de gestión y procesamiento |
| **Database Benchmarking** | pgbench | Pruebas de performance de queries de gestión y rollback |
| **Sandbox Testing** | Custom tools | Pruebas de aislamiento y límites de recursos de miniaturas |
| **Observability** | OpenTelemetry, Prometheus, Grafana | Monitoreo de métricas de gestión, checkpoints y fallbacks |

### 12.2. Herramientas de Documentación y Modelado

| Categoría | Herramienta | Uso en UMA-08 |
|-----------|-------------|---------------|
| **Diagramming** | Mermaid, Lucidchart, draw.io | Diagramas de contexto, dependencias y flujos de valor |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

### 12.3. Herramientas de Integración

| Categoría | Herramienta | Uso en UMA-08 |
|-----------|-------------|---------------|
| **API Gateway** | Kong, AWS API Gateway | Routing, rate limiting, WAF |
| **Event Streaming** | Apache Kafka | Publicación y consumo de eventos de dominio |
| **Cache** | Redis | Circuit breakers, distributed locks, checkpoints |
| **Storage** | AWS S3 | Almacenamiento inmutable de fotos y LTV Archives |
| **CDN** | CloudFront, Cloudflare | Distribución global de miniaturas |
| **Cryptography** | AWS KMS, HashiCorp Vault | Gestión de claves de cifrado |

---

## 13. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del documento de Contexto y Referencias Cruzadas para UMA-08, incluyendo mapa de dependencias, puntos de contacto de integración, referencias cruzadas con EPIC 01, 00_Global y estándares externos, matriz de artefactos, trazabilidad, 10 ADRs de contexto/integración y 15 riesgos |

---

## 14. Anexos

- **Anexo A:** Diagrama de Flujo de Valor en Mermaid (source code)
- **Anexo B:** Mapa de Dependencias de Casos de Uso en Mermaid (source code)
- **Anexo C:** Especificación de Eventos CloudEvents para UMA-08
- **Anexo D:** OpenAPI Specification para endpoints de integración con UMA-15/16
- **Anexo E:** Lista de Formatos de Foto Soportados y Parsers Asociados
- **Anexo F:** Lista de Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo G:** Procedimiento de Reconciliación de Jobs Fallidos (DLQ)
- **Anexo H:** Procedimiento de Rollback Transaccional de Gestión
- **Anexo I:** TOGAF Architecture Framework
- **Anexo J:** ISO/IEC/IEEE 29148 - Systems and software engineering
- **Anexo K:** ISO 11784/11785 - Microchips de Animales
- **Anexo L:** UELN Standard (WAHO)
- **Anexo M:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo N:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo O:** GDPR Art. 25 - Data protection by design and by default
- **Anexo P:** W3C DID Core Specification
- **Anexo Q:** RFC 3126 - Long-Term Validation
- **Anexo R:** RFC 3161 - Timestamps
- **Anexo S:** EXIF 3.0 Specification
- **Anexo T:** CloudEvents 1.0.2 Specification
- **Anexo U:** WCAG 2.1 Guidelines
- **Anexo V:** Lista de Stud Books Oficiales
- **Anexo W:** Lista de Formatos de Foto Soportados
- **Anexo X:** Lista de Algoritmos de Hash Perceptual
- **Anexo Y:** Lista de Configuraciones de CDN
- **Anexo Z:** Lista de Configuraciones de S3 WORM
- **Anexo AA:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AB:** Procedimiento de Auditoría de Miniaturas
- **Anexo AC:** Procedimiento de Recovery de Checkpoints
- **Anexo AD:** Procedimiento de Notificación de Breach de Fotos
- **Anexo AE:** Procedimiento de Notificación de Breach de GPS

---

<div align="center">
<i>馬 — "Caballo" — Contexto e integración como pilares de la gestión multimedia exitosa en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene el contexto del EPIC y las referencias cruzadas del UC UMA-08. Acceso obligatorio para Enterprise Architects, Product Owners, Integration Leads, Data Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>