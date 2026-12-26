# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Enterprise Architects, Product Owners, Integration Leads, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** TOGAF, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del UC07 en el EPIC 01](#2-contexto-del-uc07-en-el-epic-01)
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

Este documento **EPIC Context and Cross References** establece el **contexto arquitectónico y de negocio** del caso de uso **UMA-07: Importación Masiva de Equinos Legacy** dentro del ecosistema HAYATE. Define las **dependencias upstream y downstream**, los **puntos de contacto de integración** (APIs, eventos de dominio, flujos de datos) y las **referencias cruzadas** exhaustivas con todos los artefactos del proyecto y estándares externos aplicables.

A diferencia de los UCs operativos diarios, UC07 actúa como el **motor de ingestión masiva** que permite a los santuarios migrar sus bases de datos históricas (CSV, Excel, JSON, XML, sistemas legacy propietarios) al esquema HAYATE, con garantías de integridad, transformaciones configurables, detección de duplicados en bulk, asignación de IDs, procesamiento asíncrono, rollback transaccional y protección especial de datos legacy (GDPR Art. 25).

### 1.2. Propósito

1. **Situar UMA-07** en el contexto global del EPIC 01 y la arquitectura empresarial.
2. **Mapear dependencias** críticas con otros UCs (UMA-01 a UMA-20).
3. **Definir contratos de integración** claros (endpoints, payloads, eventos CloudEvents).
4. **Establecer trazabilidad** bidireccional desde requisitos de negocio hasta implementación y pruebas.
5. **Documentar decisiones arquitectónicas** (ADRs) que impactan el contexto y la integración.
6. **Identificar y mitigar riesgos** de integración y contexto.
7. **Facilitar la comunicación** entre equipos de negocio, desarrollo, datos, legal y compliance.

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del UC07** en el EPIC 01.
- ✅ **Mapa de dependencias** de casos de uso (upstream y downstream).
- ✅ **Puntos de contacto de integración** (APIs, eventos, datos).
- ✅ **Referencias cruzadas** con todos los documentos del EPIC 01 y 00_Global.
- ✅ **Referencias cruzadas** con estándares externos (ISO, UELN, SENASA, GDPR).
- ✅ **Matriz de artefactos** vs. requisitos.
- ✅ **Trazabilidad completa** (hacia atrás y hacia adelante).
- ✅ **10 ADRs** específicos de contexto e integración.
- ✅ **15 riesgos** específicos de contexto e integración.

### 1.4. No Alcance

- ❌ Detalles de implementación de código (→ repositorio).
- ❌ Configuración de infraestructura de red (→ `Integration_Guide.md`).
- ❌ Scripts de migración de datos detallados (→ `11_Import_Migration_Strategy.md`).
- ❌ Modelo de datos de KIDŌ Engine (→ documento específico de KIDŌ).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: 91 RFs + 65 RNFs |
| `10_UC_Specific_Data_Model.md` (UMA-07) | **Complementa**: Estructura de datos y flujos |
| `11_UC_Specific_Security_Threats.md` (UMA-07) | **Complementa**: Amenazas a integraciones |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-07) | **Complementa**: SLAs y métricas de integración |

---

## 2. Contexto del UC07 en el EPIC 01

### 2.1. Rol Estratégico de UMA-07

UMA-07 es el **puente de migración** crítico del EPIC 01. Mientras que los UCs operativos (UMA-01 a UMA-06) gestionan el ciclo de vida diario de los equinos, UMA-07 permite la **ingestión masiva de datos históricos** desde sistemas legacy, garantizando que:

1. **No se pierda información histórica** durante la migración.
2. **Se mantenga la integridad referencial** (padres, hijos, identificadores).
2. **Se apliquen las reglas de negocio actuales** (validación de razas, compatibilidad, unicidad) a los datos legacy.
3. **Se protejan los datos sensibles** de los archivos legacy (GDPR Art. 25).
4. **Se permita la recuperación** ante fallos masivos (rollback transaccional, checkpointing).

### 2.2. Flujo de Valor en el EPIC 01

```plantuml
@startuml UC07_Value_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Valor de UMA-07 en el EPIC 01 (疾風)

rectangle "Sistemas Legacy\n(CSV, Excel, JSON, XML, Propietarios)" as Legacy {
    note right: Fuente de datos históricos\nRequiere transformación y validación
}

rectangle "UMA-07: Importación Masiva" as UMA07 {
    rectangle "Parseo Multi-formato" as Parse
    rectangle "Transformación y Mapeo" as Transform
    rectangle "Validación y Detección de Duplicados" as Validate
    rectangle "Asignación de IDs y Regularización" as Assign
    rectangle "Procesamiento Asíncrono + Checkpointing" as Async
    rectangle "Rollback Transaccional" as Rollback
}

rectangle "Core Identity (UMA-01 a UMA-06)" as Core {
    note right: Identidad establecida,\nlisto para operaciones diarias
}

rectangle "Genealogía y Pasaporte (UMA-11, UMA-17)" as Downstream {
    note right: Genealogía validada,\npasaportes de vida generados
}

Legacy --> Parse : "Archivos crudos"
Parse --> Transform : "Datos estructurados"
Transform --> Validate : "Datos transformados"
Validate --> Assign : "Datos validados y limpios"
Assign --> Async : "Jobs de procesamiento"
Async --> Core : "Equinos importados y regularizados"
Core --> Downstream : "Datos listos para genealogía y pasaportes"

Rollback ..> Async : "Recovery ante fallos masivos"

note right of UMA07
  **Garantías de UMA-07:**
  - Integridad referencial
  - Protección de datos legacy (GDPR Art. 25)
  - Rollback transaccional
  - Checkpointing para recovery
  - Sandbox isolation para scripts custom
end note

@enduml
```

---

## 3. Mapa de Dependencias de Casos de Uso

### 3.1. Dependencias Upstream (UMA-07 depende de)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-03** | Reglas de regularización de identificadores | Regla de Negocio | Los datos legacy no se regularizan correctamente. |
| **UMA-04** | Asignación de identificadores (UELN, DID) | Integración | Fallback a asignación local o fallo del job. |
| **UMA-05** | Detección de duplicados en bulk | Integración | Fallback a detección local heurística. |

### 3.2. Dependencias Downstream (Otros UCs dependen de UMA-07)

| UC | Dependencia | Tipo | Impacto si falla |
|----|-------------|------|------------------|
| **UMA-01/02** | Creación de equinos identificados/NN | Datos | Los equinos importados no aparecen en operaciones diarias. |
| **UMA-11** | Gestión de genealogía | Datos | La genealogía de los equinos importados no está disponible. |
| **UMA-17** | Generación de Pasaporte de Vida | Datos | No se pueden generar pasaportes para equinos importados. |
| **UMA-18** | Transiciones de estado vital | Datos | No se pueden registrar transiciones para equinos importados. |

### 3.3. Diagrama de Dependencias

```plantuml
@startuml UC07_Dependencies
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Mapa de Dependencias de Casos de Uso — UMA-07 (疾風)

package "EPIC 01: Identidad y Ciclo de Vida" {
    rectangle "UMA-03\n(Regularización)" as UMA03
    rectangle "UMA-04\n(Gestión IDs)" as UMA04
    rectangle "UMA-05\n(Detección Duplicados)" as UMA05
    rectangle "UMA-07\n(Importación Masiva)" as UMA07
    rectangle "UMA-11\n(Genealogía)" as UMA11
    rectangle "UMA-17\n(Pasaporte de Vida)" as UMA17
}

UMA03 ..> UMA07 : "Provee reglas de regularización"
UMA04 ..> UMA07 : "Provee asignación de IDs"
UMA05 ..> UMA07 : "Provee detección de duplicados"

UMA07 --> UMA04 : "Solicita asignación de IDs en bulk"
UMA07 --> UMA05 : "Solicita detección de duplicados en bulk"

UMA07 --> UMA11 : "Provee equinos importados con genealogía"
UMA07 --> UMA17 : "Provee equinos importados para pasaportes"

note right of UMA07
  **Nodo Central de Migración:**
  Consume reglas y servicios de UCs operativos
  para alimentar el ciclo de vida con datos legacy.
end note

@enduml
```

---

## 4. Puntos de Contacto de Integración (APIs, Eventos, Datos)

### 4.1. Integración por APIs (Síncrona)

| Sistema | Endpoint | Método | Payload | Respuesta | Timeout | Fallback |
|---------|----------|--------|---------|-----------|---------|----------|
| **UMA-04** | `/v1/identificadores/asignar-bulk` | POST | `{ equinos: [...] }` | `{ ids_asignados: [...] }` | 1000ms | Asignación local + job de reconciliación |
| **UMA-05** | `/v1/duplicados/detectar-bulk` | POST | `{ registros: [...] }` | `{ duplicados: [...] }` | 2000ms | Detección local heurística |

### 4.2. Integración por Eventos (Asíncrona - CloudEvents)

| Evento | Topic Kafka | Consumers | Payload Clave | Retries | DLQ |
|--------|-------------|-----------|---------------|---------|-----|
| **uma.importacion.iniciada** | `uma.importacion.iniciada` | UMA-04, UMA-05, Audit | `importacion_id`, `total_registros` | 3 | Sí |
| **uma.importacion.completada** | `uma.importacion.completada` | UMA-11, UMA-17, Dashboard | `importacion_id`, `equinos_importados` | 3 | Sí |
| **uma.importacion.fallida** | `uma.importacion.fallida` | Alerting, Dashboard | `importacion_id`, `error_details` | 3 | Sí |
| **uma.importacion.rollback** | `uma.importacion.rollback` | Audit, Alerting | `importacion_id`, `rolled_back_count` | 3 | Sí |

### 4.3. Integración por Datos (Shared Database / Data Lake)

| Tabla/Vista | Propósito | Acceso | Retención |
|-------------|-----------|--------|-----------|
| `uma.importaciones` | Estado de la importación | UMA-07 (RW), Dashboard (R) | Permanente (soft delete) |
| `uma.importacion_logs` | Logs de importación (append-only) | UMA-07 (W), Audit (R) | Permanente |
| `uma.archivos_legacy` | Archivos legacy cifrados | UMA-07 (RW), DPO (R) | 2 años + archivado |
| `uma.checkpoints_importacion` | Checkpoints para recovery | UMA-07 (RW) | 30 días |

---

## 5. Referencias Cruzadas con Documentos del EPIC 01

| Documento | Secciones Relevantes | Relación con UMA-07 |
|-----------|----------------------|---------------------|
| `01_Requirements_Specification.md` | RF-001 a RF-091, RNF-001 a RNF-065 | **Fuente primaria** de requisitos funcionales y no funcionales. |
| `02_Use_Case_Diagram.md` | Actores, Casos de Uso | Define los actores (DMS, Admin) y el alcance del caso de uso. |
| `03_Activity_Diagram.md` | Flujos de actividad | Define los flujos que UMA-07 debe implementar (parseo, transformación, validación, rollback). |
| `04_Initial_Domain_Model.md` | Entidades, VOs | Define las entidades (Importacion, ImportacionRegistro, etc.) que UMA-07 manipula. |
| `05_State_Machine_Diagram.md` | Estados de importación | Define la máquina de estados (Iniciada, EnProgreso, Completada, Fallida, Rollback). |
| `06_Robustness_Diagram.md` | Componentes BCE | Define los componentes (FileValidator, DataTransformer, RollbackManager) que UMA-07 utiliza. |
| `07_Sequence_Diagram.md` | Interacciones | Define la secuencia temporal de las integraciones con UMA-04 y UMA-05. |
| `08_Final_Class_Design.md` | Clases | Define las clases concretas que implementan la lógica de UMA-07. |
| `09_Modern_Artifacts.md` | C4, Event Storming | Proporciona la visión arquitectónica y de eventos de UMA-07. |
| `10_UC_Specific_Data_Model.md` | Tablas, Índices, Triggers | Define el esquema físico de PostgreSQL para UMA-07. |
| `11_UC_Specific_Security_Threats.md` | Amenazas, Controles | Define las amenazas específicas de la migración masiva y sus controles. |
| `12_UC_Specific_Performance_Benchmarks.md` | SLAs, Métricas | Define los targets de performance para las operaciones de UMA-07. |

---

## 6. Referencias Cruzadas con Documentos de 00_Global

| Documento | Secciones Relevantes | Relación con UMA-07 |
|-----------|----------------------|---------------------|
| `05_Data_Dictionary.md` | Diccionario de datos global | Alinea los nombres de campos y tipos de datos de los archivos legacy con el esquema HAYATE. |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP, AES-256-GCM | Define los algoritmos usados para cifrar archivos legacy, firmar eventos y generar ZKP. |
| `10_Privacy_Retention_LegalHold.md` | Políticas de retención, GDPR Art. 25 | Define las políticas de retención para `uma.archivos_legacy` y `uma.importacion_logs`. |
| `11_Privacy_Framework.md` | Marco de privacidad global | Define los controles de privacidad para el procesamiento de datos legacy. |
| `Observability_Strategy.md` | Monitoreo, Alertas, Dashboards | Define los dashboards y alertas de performance para UMA-07. |
| `Disaster_Recovery_Plan.md` | RTO, RPO, Backup | Define el RTO/RPO para las tablas de UMA-07 y la estrategia de checkpointing. |
| `FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura | Define los costos de los recursos de UMA-07 (Sandbox, S3 WORM, Kafka). |
| `Compliance_Framework.md` | Marco regulatorio | Alinea UMA-07 con ISO 11784/11785, UELN, SENASA, Ley 14.346. |

---

## 7. Referencias Cruzadas con Estándares Externos

| Estándar | Organización | URL | Aplicación en UMA-07 |
|----------|--------------|-----|----------------------|
| **TOGAF** | The Open Group | https://www.opengroup.org/togaf | Arquitectura empresarial y contexto del UC. |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos y trazabilidad. |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Validación de microchips en archivos legacy. |
| **UELN Standard** | WAHO | https://www.waho.org/ | Validación y asignación de UELN durante la importación. |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Validación de datos de identificación equina argentina. |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Trazabilidad histórica de los equinos importados. |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Privacy by design para el procesamiento de datos legacy. |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Asignación de DIDs a los equinos importados. |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation de los eventos de importación. |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps de los eventos de importación. |

---

## 8. Matriz de Artefactos vs. Requisitos

### 8.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-091 | RNF-013 a RNF-034 | 100% |
| **C4 Containers** | RF-001 a RF-091 | RNF-001 a RNF-034 | 100% |
| **C4 Components** | RF-001 a RF-091 | RNF-001 a RNF-065 | 100% |
| **Event Storming** | RF-001 a RF-091 | RNF-017 a RNF-019, RNF-051 | 100% |
| **Data Flow** | RF-001 a RF-091 | RNF-030 a RNF-046 | 100% |
| **Dependency Map** | RF-001 a RF-091 | RNF-001 a RNF-065 | 100% |

### 8.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Dependency Map** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Principal audiencia, ⚠️ = Audiencia secundaria, ❌ = No relevante.

---

## 9. Trazabilidad Completa

### 9.1. Trazabilidad hacia Atrás (Backward Traceability)

| Elemento de UMA-07 | Origen |
|--------------------|--------|
| **Parseo Multi-formato** | `03_Activity_Diagram.md` (Flujo de parseo), `01_Requirements_Specification.md` (RF-009) |
| **Transformación y Mapeo** | `03_Activity_Diagram.md` (Flujo de transformación), `01_Requirements_Specification.md` (RF-017, RF-018) |
| **Detección de Duplicados** | `07_Sequence_Diagram.md` (Integración con UMA-05), `01_Requirements_Specification.md` (RF-025) |
| **Asignación de IDs** | `07_Sequence_Diagram.md` (Integración con UMA-04), `01_Requirements_Specification.md` (RF-032) |
| **Procesamiento Asíncrono** | `09_Modern_Artifacts.md` (Async Processing), `01_Requirements_Specification.md` (RF-039) |
| **Rollback Transaccional** | `11_UC_Specific_Security_Threats.md` (Rollback Security), `01_Requirements_Specification.md` (RF-047) |
| **Protección de Datos Legacy** | `10_Privacy_Retention_LegalHold.md` (GDPR Art. 25), `01_Requirements_Specification.md` (RF-007) |

### 9.2. Trazabilidad hacia Adelante (Forward Traceability)

| Elemento de UMA-07 | Destino |
|--------------------|---------|
| **Parseo Multi-formato** | `13_Test_Strategy_and_Acceptance.md` (Tests de parseo), Repositorio (Implementación de parsers) |
| **Transformación y Mapeo** | `13_Test_Strategy_and_Acceptance.md` (Tests de transformación), Repositorio (Implementación de transformers) |
| **Detección de Duplicados** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con UMA-05) |
| **Asignación de IDs** | `13_Test_Strategy_and_Acceptance.md` (Tests de integración con UMA-04) |
| **Procesamiento Asíncrono** | `13_Test_Strategy_and_Acceptance.md` (Tests de jobs y checkpoints) |
| **Rollback Transaccional** | `13_Test_Strategy_and_Acceptance.md` (Tests de rollback), `Disaster_Recovery_Plan.md` |
| **Protección de Datos Legacy** | `13_Test_Strategy_and_Acceptance.md` (Tests de seguridad), Auditorías de DPO |

---

## 10. ADRs de Contexto e Integración

### 10.1. ADR-CTX-UC07-001: Integración Event-Driven con UMA-04 y UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** La importación masiva requiere detectar duplicados (UMA-05) y asignar IDs (UMA-04) para miles de registros. Las llamadas síncronas individuales serían demasiado lentas.
- **Decisión**: Utilizar integración event-driven (Kafka) para solicitar detección de duplicados y asignación de IDs en bulk, con fallback a APIs síncronas si es necesario.
- **Consecuencias**:
  - ✅ Mejor performance y escalabilidad para volúmenes masivos.
  - ✅ Desacoplamiento de los sistemas de identidad.
  - ⚠️ Mayor complejidad en el manejo de estados (eventual consistency).
  - ⚠️ Necesidad de mecanismos de reconciliación y DLQ.

### 10.2. ADR-CTX-UC07-002: Fallback Graceful para Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Books y UMA-03/04/05 pueden fallar o tener latencia alta durante la importación masiva, lo que no debe bloquear todo el proceso.
- **Decisión**: Implementar fallbacks graceful: validación manual para stud books, notificación diferida para SENASA, y asignación/detección local para UMA-04/05, con jobs de reconciliación posteriores.
- **Consecuencias**:
  - ✅ Continuidad del proceso de importación.
  - ✅ Resiliencia ante fallos de sistemas externos.
  - ⚠️ Requiere procesos manuales o jobs de reconciliación para completar la importación.
  - ⚠️ Mayor complejidad en el monitoreo de estados "pendientes".

### 10.3. ADR-CTX-UC07-003: Sandbox Isolation para Scripts Custom

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden proporcionar scripts custom para transformar datos legacy, lo que representa un riesgo de seguridad significativo (ejecución de código malicioso).
- **Decisión**: Ejecutar todos los scripts custom en un entorno de sandbox aislado (VM2 para JavaScript, procesos aislados para Python) con límites estrictos de tiempo, memoria y módulos permitidos.
- **Consecuencias**:
  - ✅ Prevención de escapes de sandbox y ejecución de código malicioso.
  - ✅ Control de recursos (CPU, memoria) por script.
  - ⚠️ Overhead de performance por la creación y ejecución en sandbox.
  - ⚠️ Limitaciones en las librerías que los usuarios pueden utilizar.

### 10.4. ADR-CTX-UC07-004: Checkpointing para Recovery de Importaciones Masivas

- **Estado**: ✅ Accepted
- **Contexto:** Las importaciones masivas pueden fallar a mitad de camino (ej. timeout de BD, fallo de red), y reiniciar desde cero sería inaceptable en términos de tiempo y recursos.
- **Decisión**: Implementar checkpointing periódico (por lote o por N registros) para permitir la reanudación de la importación desde el último punto exitoso.
- **Consecuencias**:
  - ✅ Reducción drástica del tiempo de recovery ante fallos.
  - ✅ Mejor experiencia de usuario y uso de recursos.
  - ⚠️ Overhead de escritura en BD/Redis por cada checkpoint.
  - ⚠️ Complejidad en la lógica de reanudación (idempotencia).

### 10.5. ADR-CTX-UC07-005: Rollback Transaccional Completo

- **Estado**: ✅ Accepted
- **Contexto:** Si una importación masiva falla de manera crítica (ej. corrupción de datos, fallo de validación masiva), es necesario revertir todos los cambios para mantener la integridad del sistema.
- **Decisión**: Implementar rollback transaccional completo a nivel de importación, utilizando Unit of Work y snapshots de estado, con la capacidad de revertir todos los equinos, identificadores y logs asociados.
- **Consecuencias**:
  - ✅ Garantía de integridad referencial y consistencia del sistema.
  - ✅ Capacidad de "deshacer" importaciones fallidas.
  - ⚠️ Alto costo de rendimiento y recursos para importaciones muy grandes.
  - ⚠️ Complejidad en la implementación del rollback (especialmente con integraciones externas).

---

## 11. Riesgos de Contexto e Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC07-001** | Fallo masivo de API de UMA-04/05 durante importación | 3 | 4 | 12 | Fallback a asignación/detección local + jobs de reconciliación | Integration Lead |
| **RISK-CTX-UC07-002** | Ejecución de script malicioso en sandbox | 2 | 5 | 10 | Sandbox isolation estricto, límites de recursos, allowlist de módulos | Security Lead |
| **RISK-CTX-UC07-003** | Pérdida de progreso por falta de checkpoints | 3 | 4 | 12 | Checkpointing obligatorio cada N registros o por lote | SRE Lead |
| **RISK-CTX-UC07-004** | Rollback incompleto o fallido | 2 | 5 | 10 | Unit of Work, snapshots de estado, pruebas exhaustivas de rollback | DBA Lead |
| **RISK-CTX-UC07-005** | Corrupción de datos durante transformación legacy | 3 | 4 | 12 | Validación estricta post-transformación, dry-run mode | Data Architect |
| **RISK-CTX-UC07-006** | Fuga de datos sensibles de archivos legacy | 2 | 5 | 10 | Cifrado AES-256-GCM, RLS, acceso restringido a DPO | DPO + Security |
| **RISK-CTX-UC07-007** | Inconsistencia eventual por integración event-driven | 3 | 3 | 9 | DLQ, mecanismos de reconciliación, idempotencia | Architect |
| **RISK-CTX-UC07-008** | Agotamiento de recursos (CPU/Memoria) por parsing masivo | 3 | 4 | 12 | Streaming parsing, límites de concurrencia, auto-scaling | SRE Lead |
| **RISK-CTX-UC07-009** | Fallbacks no ejecutados o olvidados | 3 | 3 | 9 | Alertas de jobs pendientes, dashboard de estado de importación | Product Owner |
| **RISK-CTX-UC07-010** | Incompatibilidad de formatos legacy no soportados | 4 | 3 | 12 | Análisis previo de archivos, parsers extensibles | Data Architect |
| **RISK-CTX-UC07-011** | Violación de GDPR Art. 25 durante migración | 2 | 5 | 10 | Privacy by design, audit trail de acceso a datos legacy | DPO |
| **RISK-CTX-UC07-012** | Dependencia de sistemas externos (SENASA/Stud Books) | 4 | 3 | 12 | Circuit breakers, fallbacks, caching | Integration Lead |
| **RISK-CTX-UC07-013** | Deadlocks en base de datos durante importación masiva | 2 | 4 | 8 | Optimistic locking, batch processing ordenado | DBA Lead |
| **RISK-CTX-UC07-014** | Pérdida de mensajes en Kafka durante importación | 2 | 4 | 8 | Acknowledgments, retries, DLQ | SRE Lead |
| **RISK-CTX-UC07-015** | Costos de infraestructura (S3 WORM, Sandbox) fuera de control | 3 | 3 | 9 | FinOps monitoring, límites de cuota, limpieza automática | FinOps Lead |

---

## 12. Referencias Cruzadas de Herramientas

### 12.1. Herramientas de Desarrollo y Testing

| Categoría | Herramienta | Uso en UMA-07 |
|-----------|-------------|---------------|
| **Load Testing** | k6, Artillery | Pruebas de carga de endpoints de importación y procesamiento. |
| **Database Benchmarking** | pgbench | Pruebas de performance de queries de importación y rollback. |
| **Sandbox Testing** | Custom tools | Pruebas de aislamiento y límites de recursos de scripts custom. |
| **Observability** | OpenTelemetry, Prometheus, Grafana | Monitoreo de métricas de importación, checkpoints y fallbacks. |

### 12.2. Herramientas de Documentación y Modelado

| Categoría | Herramienta | Uso en UMA-07 |
|-----------|-------------|---------------|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Diagramas de contexto, dependencias y flujos de valor. |
| **Documentation** | Markdown, Git | Versionado de este documento y artefactos relacionados. |
| **API Documentation** | OpenAPI/Swagger | Documentación de endpoints de integración con UMA-04/05. |

---

## 13. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del documento de Contexto y Referencias Cruzadas para UMA-07, incluyendo mapa de dependencias, puntos de contacto de integración, referencias cruzadas con EPIC 01, 00_Global y estándares externos, matriz de artefactos, trazabilidad, 5 ADRs de contexto/integración y 15 riesgos. |

---

## 14. Anexos

- **Anexo A:** Diagrama de Flujo de Valor en PlantUML (source code).
- **Anexo B:** Mapa de Dependencias de Casos de Uso en PlantUML (source code).
- **Anexo C:** Especificación de Eventos CloudEvents para UMA-07.
- **Anexo D:** OpenAPI Specification para endpoints de integración con UMA-04/05.
- **Anexo E:** Lista de Formatos Legacy Soportados y Parsers Asociados.
- **Anexo F:** Lista de Módulos Permitidos en Sandbox (JavaScript/Python).
- **Anexo G:** Procedimiento de Reconciliación de Jobs Fallidos (DLQ).
- **Anexo H:** Procedimiento de Rollback Transaccional de Importación.
- **Anexo I:** ISO/IEC/IEEE 29148 - Systems and software engineering.
- **Anexo J:** TOGAF Architecture Framework.
- **Anexo K:** ISO 11784/11785 - Microchips de Animales.
- **Anexo L:** UELN Standard (WAHO).
- **Anexo M:** SENASA Resolución 211/2019 - Identificación Equina.
- **Anexo N:** Ley 14.346 - Bienestar Animal Argentina.
- **Anexo O:** GDPR Art. 25 - Data protection by design and by default.
- **Anexo P:** W3C DID Core Specification.
- **Anexo Q:** RFC 3126 - Long-Term Validation.
- **Anexo R:** RFC 3161 - Timestamps.

---

<div align="center">
<i>馬 — "Caballo" — Contexto e integración como pilares de la migración legacy exitosa en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene el contexto del EPIC y las referencias cruzadas del UC UMA-07. Acceso obligatorio para Enterprise Architects, Product Owners, Integration Leads, Data Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>