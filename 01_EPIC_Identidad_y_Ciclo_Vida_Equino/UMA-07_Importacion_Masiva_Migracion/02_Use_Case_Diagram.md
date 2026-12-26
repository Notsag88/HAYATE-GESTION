# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Caso de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Data Architects, Tech Leads, Legal Counsel, Compliance Officers y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Cockburn Use Case Model, ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Actores del Sistema](#3-actores-del-sistema)
- [4. Diagrama de Caso de Uso UML](#4-diagrama-de-caso-de-uso-uml)
- [5. Descripción Detallada de Actores](#5-descripción-detallada-de-actores)
- [6. Descripción Detallada de Casos de Uso](#6-descripción-detallada-de-casos-de-uso)
- [7. Relaciones entre Casos de Uso](#7-relaciones-entre-casos-de-uso)
- [8. Matriz de Actores vs. Casos de Uso](#8-matriz-de-actores-vs-casos-de-uso)
- [9. Escenarios de Uso](#9-escenarios-de-uso)
- [10. Casos de Uso Relacionados (EPIC 01)](#10-casos-de-uso-relacionados-epic-01)
- [11. Trazabilidad](#11-trazabilidad)
- [12. Consideraciones de Seguridad, Privacidad y Compliance](#12-consideraciones-de-seguridad-privacidad-y-compliance)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos del Diagrama](#14-riesgos-específicos-del-diagrama)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-07: Importación Masiva de Equinos Legacy**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño, con énfasis en las particularidades únicas de este UC:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Procesamiento asíncrono** con dashboard de progreso en tiempo real
- **Rollback transaccional** completo en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Logs detallados** con estadísticas y reportes exportables
- **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
- **Fallback graceful** a asignación local, detección local, notificación diferida
- **Protección especial** de datos legacy (cifrado AES-256-GCM)
- **Audit trail completo** con firmas PQC + LTV
- **Notificaciones regulatorias** a SENASA y stud books
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, UX, desarrollo, legal y compliance
5. **Facilitar la trazabilidad** hacia requisitos, APIs y tests
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-07
8. **Servir de base** para los diagramas de actividad, secuencia y robustez
9. **Documentar compliance** regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346)
10. **Modelar integración** con sistemas legacy, SENASA, stud books
11. **Modelar procesamiento masivo** con bulk operations
12. **Modelar procesamiento asíncrono** con dashboard de progreso
13. **Modelar rollback transaccional** como estrategia de recovery
14. **Modelar protección especial** de datos legacy

### 1.3. Alcance

Este documento cubre:

- ✅ **13 actores** (2 primarios, 8 secundarios internos, 3 secundarios externos) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-07) con 20 sub-casos include y 10 extend
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **8 escenarios de uso** (happy path + alternativos + excepciones)
- ✅ **Casos de uso relacionados** del EPIC 01
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad, privacidad y compliance**
- ✅ **10 ADRs** específicos del diagrama
- ✅ **15 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Casos de uso de otros EPICs

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente de requisitos**: este diagrama los visualiza |
| `01_Requirements_Specification.md` (UMA-01) | **Integración**: modelo de equino identificado |
| `01_Requirements_Specification.md` (UMA-02) | **Integración**: modelo de equino NN |
| `01_Requirements_Specification.md` (UMA-03) | **Integración bidireccional**: regularización posterior |
| `01_Requirements_Specification.md` (UMA-04) | **Integración bidireccional**: asignación de IDs |
| `01_Requirements_Specification.md` (UMA-05) | **Integración bidireccional**: detección de duplicados |
| `01_Requirements_Specification.md` (UMA-06) | **Integración**: modelo de nacimiento |
| `01_EPIC_Domain_Model.md` | **Complementa**: modelo de dominio compartido |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades y VOs |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints relacionados |
| `07_Domain_Events_Contract.md` | **Emite**: eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos de actores |
| `10_Privacy_Retention_LegalHold.md` | **Aplica**: privacidad y retención |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en este documento |
|----------|----------|----------------------|
| **Actor** | Stick figure | Representa roles que interactúan con el sistema |
| **Use Case** | Elipse | Representa funcionalidad observable |
| **System Boundary** | Rectángulo | Delimita el sistema UMA |
| **Association** | Línea sólida | Relación actor-caso de uso |
| **Include** | Línea punteada con `<<include>>` | Comportamiento obligatorio |
| **Extend** | Línea punteada con `<<extend>>` | Comportamiento opcional |
| **Generalization** | Línea sólida con triángulo | Herencia entre actores o casos de uso |

### 2.2. Modelo de Cockburn

**Niveles de caso de uso aplicados:**

| Nivel | Descripción | Aplicación en UMA-07 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-07 |
| **Fish Level (Subfunction)** | Sub-función reutilizable | ✅ Casos de uso `<<include>>` |
| **Clam Level (Summary)** | Resumen de alto nivel | ✅ Casos de uso `<<extend>>` |
| **Cloud Level (Enterprise)** | Objetivo empresarial | ✅ Migración completa de datos legacy |

### 2.3. Principios de Diseño del Diagrama

| # | Principio | Descripción |
|---|-----------|-------------|
| **UCD1** | **Actor-Centric** | Cada actor tiene un propósito claro |
| **UCD2** | **Goal-Oriented** | Cada caso de uso representa un objetivo |
| **UCD3** | **Minimal Coupling** | Casos de uso independientes cuando es posible |
| **UCD4** | **Maximal Cohesion** | Cada caso de uso hace una sola cosa |
| **UCD5** | **Boundary Clarity** | Límites del sistema bien definidos |
| **UCD6** | **Traceability** | Cada elemento es trazable a requisitos |
| **UCD7** | **Completeness** | Todos los actores y casos de uso documentados |
| **UCD8** | **Consistency** | Notación UML estándar en todo el diagrama |
| **UCD9** | **Migration-Aware** | Procesos de migración legacy modelados explícitamente |
| **UCD10** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con procesamiento asíncrono |
| **UCD11** | **Async-Processing-Aware** | Dashboard de progreso y cancelación modelados |
| **UCD12** | **Rollback-Aware** | Estrategias de recovery modeladas |
| **UCD13** | **Regulatory-Aware** | Cumplimiento con SENASA, stud books, ISO 11784/11785 |
| **UCD14** | **Privacy-Aware** | Protección especial de datos legacy |
| **UCD15** | **Graceful Fallback** | Fallbacks a asignación local, detección local, notificación diferida |
| **UCD16** | **Bidirectional Integration** | Integración con UMA-03, UMA-04, UMA-05 |
| **UCD17** | **Dry-Run Support** | Modo de prueba sin persistir cambios |
| **UCD18** | **Custom Transformation** | Scripts configurables en sandbox |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Actor principal** | Coordinador | Rescatista | Coordinador/Veterinario/Propietario | Coordinador/Veterinario/Propietario | Revisor + ML Engineer + Ethics | Coordinador + Veterinario + Propietario | **Data Migration Specialist + Administrador** |
| **Propósito** | Crear identidad | Crear identidad provisional | Regularizar identidad | Gestionar IDs | Detectar y resolver duplicados | Registrar nacimiento con genealogía | **Importar masivamente datos legacy** |
| **Operación** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | Create + Validate + Certify | **Bulk Import + Transform + Validate + Async Process** |
| **Volumen** | 1 | 1 | 1 | 1 | 1 | 1 | **Miles/millones** |
| **Multi-formato** | No | No | No | No | No | No | **Sí (CSV, Excel, JSON, XML, legacy)** |
| **Async processing** | No | No | No | No | No | No | **Sí** |
| **Sub-casos include** | 10 | 13 | 15 | 14 | 16 | 16 | **20** |
| **Sub-casos extend** | 2 | 1 | 4 | 4 | 5 | 5 | **10** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | Alta | Muy Alta | Alta | **Muy Alta** |
| **Actores únicos** | 3 primarios | 3 primarios | 3 primarios | 3 primarios | 4 primarios | 3 primarios + Veterinario DNA | **2 primarios + Data Migration Specialist** |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Data Migration Specialist, Administrador | Inician la importación masiva para lograr un objetivo |
| **Secundarios (Internos)** | KIZUSHI, SHUGO IAM, HITO, NOTIFY, UMA-03, UMA-04, UMA-05, Job Scheduler | Sistemas internos que asisten al caso de uso |
| **Secundarios (Externos)** | SENASA, Stud Books, Sistemas Legacy | Sistemas externos que proveen o reciben datos |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Data Migration Specialist | Primario | Baja (por migración) | 🔴 Crítica |
| **ACT-02** | Administrador | Primario | Media (monitoreo) | 🟠 Alta |
| **ACT-03** | KIZUSHI | Secundario Interno | Alta (por importación) | 🔴 Crítica |
| **ACT-04** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-05** | HITO | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-06** | NOTIFY | Secundario Interno | Media (por importación) | 🟠 Alta |
| **ACT-07** | UMA-03 | Secundario Interno | Media (por importación) | 🟠 Alta |
| **ACT-08** | UMA-04 | Secundario Interno | Alta (por importación) | 🔴 Crítica |
| **ACT-09** | UMA-05 | Secundario Interno | Alta (por importación) | 🔴 Crítica |
| **ACT-10** | Job Scheduler | Secundario Interno | Alta (procesamiento async) | 🔴 Crítica |
| **ACT-11** | SENASA | Secundario Externo | Media (por importación) | 🔴 Crítica |
| **ACT-12** | Stud Books | Secundario Externo | Media (por importación) | 🔴 Crítica |
| **ACT-13** | Sistemas Legacy | Secundario Externo | Baja (fuente de datos) | 🟠 Alta |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC07_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

title Diagrama de Caso de Uso — UMA-07: Importación Masiva de Equinos Legacy (疾風)

left to right direction

' ============================================
' ACTORES PRIMARIOS
' ============================================
actor "Data Migration\nSpecialist" as DMS #1976D2
actor "Administrador" as Admin #1976D2

' ============================================
' ACTORES SECUNDARIOS INTERNOS
' ============================================
actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "UMA-03\n(Regularización)" as UMA03 #757575
actor "UMA-04\n(Gestión IDs)" as UMA04 #757575
actor "UMA-05\n(Detección Duplicados)" as UMA05 #757575
actor "Job Scheduler\n(Procesamiento Async)" as Scheduler #757575

' ============================================
' ACTORES SECUNDARIOS EXTERNOS
' ============================================
actor "SENASA\n(Regulador)" as SENASA #795548
actor "Stud Books\n(Registros Genealógicos)" as StudBooks #795548
actor "Sistemas Legacy\n(Fuente de Datos)" as Legacy #795548

' ============================================
' USUARIOS AUTORIZADOS (Generalización)
' ============================================
actor "Usuario Autorizado\n(uma:importacion:execute)" as UserAuth1 #4CAF50
actor "Usuario Autorizado\n(uma:importacion:approve)" as UserAuth2 #4CAF50
actor "Usuario Autorizado\n(uma:importacion:rollback)" as UserAuth3 #4CAF50

' ============================================
' SISTEMA UMA
' ============================================
package "Sistema HAYATE\n(UMA-07 Engine)" {
    usecase "UMA-07: Importación\nMasiva de Equinos\nLegacy" as UC07 #4CAF50
    
    usecase "Aceptar Archivo\nLegacy" as UC07_1
    usecase "Validar Formato\ny Tamaño" as UC07_2
    usecase "Parsear Archivo" as UC07_3
    usecase "Configurar Mapeo\nde Campos" as UC07_4
    usecase "Validar Mapeo" as UC07_5
    usecase "Transformar Datos\nLegacy" as UC07_6
    usecase "Validar Datos\nTransformados" as UC07_7
    usecase "Detectar Duplicados\n(UMA-05)" as UC07_8
    usecase "Resolver Duplicados" as UC07_9
    usecase "Asignar Identificadores\n(UMA-04)" as UC07_10
    usecase "Procesar Asíncronamente" as UC07_11
    usecase "Mostrar Progreso\nen Tiempo Real" as UC07_12
    usecase "Persistir en BD" as UC07_13
    usecase "Emitir Eventos\nde Dominio" as UC07_14
    usecase "Sellar con PQC + LTV" as UC07_15
    usecase "Notificar a SENASA" as UC07_16
    usecase "Notificar a Stud Books" as UC07_17
    usecase "Generar Logs\nDetallados" as UC07_18
    usecase "Integrar con UMA-03\n(Regularización)" as UC07_19
    usecase "Generar Reporte\nEstadístico" as UC07_20
}

' ============================================
' SUB-UCs EXTEND (OPCIONALES)
' ============================================
usecase "Dry-Run\n(Prueba sin Persistir)" as UC07_21
usecase "Importación\nIncremental" as UC07_22
usecase "Transformación\nCustom" as UC07_23
usecase "Rollback\nTransaccional" as UC07_24
usecase "Pausar/Reanudar\nImportación" as UC07_25
usecase "Cancelar\nImportación" as UC07_26
usecase "Resolución Manual\nde Inconsistencias" as UC07_27
usecase "Exportar Reporte" as UC07_28
usecase "Consultar Audit\nTrail" as UC07_29
usecase "Fallback a Asignación\nLocal de IDs" as UC07_30

' ============================================
' RELACIONES ACTOR -> UC PRINCIPAL
' ============================================
DMS --> UC07 : "Sube archivo legacy\nConfigura mapeo\nAprueba importación\nMonitorea progreso"
Admin --> UC07 : "Supervisa importación\nAprueba rollback\nConsulta reportes"
Legacy --> UC07 : "Provee datos legacy"

' ============================================
' GENERALIZACIÓN DE ACTORES PRIMARIOS
' ============================================
DMS -up-|> UserAuth1
DMS -up-|> UserAuth2
DMS -up-|> UserAuth3
Admin -up-|> UserAuth1
Admin -up-|> UserAuth2

UserAuth1 --> UC07
UserAuth2 --> UC07
UserAuth3 --> UC07

' ============================================
' RELACIONES UC PRINCIPAL -> SUB-UCs (INCLUDE)
' ============================================
UC07 ..> UC07_1 : <<include>>
UC07 ..> UC07_2 : <<include>>
UC07 ..> UC07_3 : <<include>>
UC07 ..> UC07_4 : <<include>>
UC07 ..> UC07_5 : <<include>>
UC07 ..> UC07_6 : <<include>>
UC07 ..> UC07_7 : <<include>>
UC07 ..> UC07_8 : <<include>>
UC07 ..> UC07_9 : <<include>>
UC07 ..> UC07_10 : <<include>>
UC07 ..> UC07_11 : <<include>>
UC07 ..> UC07_12 : <<include>>
UC07 ..> UC07_13 : <<include>>
UC07 ..> UC07_14 : <<include>>
UC07 ..> UC07_15 : <<include>>
UC07 ..> UC07_16 : <<include>>
UC07 ..> UC07_17 : <<include>>
UC07 ..> UC07_18 : <<include>>
UC07 ..> UC07_19 : <<include>>
UC07 ..> UC07_20 : <<include>>

' ============================================
' RELACIONES UC PRINCIPAL -> SUB-UCs (EXTEND)
' ============================================
UC07_21 .> UC07_1 : <<extend>>
UC07_22 .> UC07_13 : <<extend>>
UC07_23 .> UC07_6 : <<extend>>
UC07_24 .> UC07_13 : <<extend>>
UC07_25 .> UC07_11 : <<extend>>
UC07_26 .> UC07_11 : <<extend>>
UC07_27 .> UC07_9 : <<extend>>
UC07_28 .> UC07_20 : <<extend>>
UC07_29 .> UC07_18 : <<extend>>
UC07_30 .> UC07_10 : <<extend>>

' ============================================
' RELACIONES SUB-UCs -> ACTORES SECUNDARIOS
' ============================================
UC07_2 --> Legacy : "Lee archivo legacy"
UC07_3 --> Legacy : "Parsea formatos"
UC07_4 --> DMS : "Configura mapeo"
UC07_8 --> UMA05 : "Detecta duplicados"
UC07_9 --> DMS : "Resuelve duplicados"
UC07_10 --> UMA04 : "Asigna IDs"
UC07_11 --> Scheduler : "Programa jobs"
UC07_12 --> Admin : "Muestra progreso"
UC07_13 --> KIZUSHI : "Persiste"
UC07_14 --> KIZUSHI : "Emite eventos"
UC07_15 --> KIZUSHI : "Sella con PQC"
UC07_16 --> SENASA : "Notifica"
UC07_17 --> StudBooks : "Notifica"
UC07_18 --> KIZUSHI : "Loguea"
UC07_19 --> UMA03 : "Regulariza"
UC07_20 --> Admin : "Genera reporte"

note right of UC07
  **Caso de Uso Principal:**
  - ID: UMA-07
  - Prioridad: 🟡 Media (Fase 2)
  - Fase: Sprint 8-9
  - Complejidad: Muy Alta
  - Volumen: Miles/millones
  - Multi-formato: Sí
  - Async: Sí
  - Rollback: Sí
end note

note right of UC07_8
  **Detección de Duplicados:**
  - Integración con UMA-05
  - Procesamiento en bulk
  - Fallback a detección local
end note

note right of UC07_10
  **Asignación de IDs:**
  - Integración con UMA-04
  - Procesamiento en bulk
  - Fallback a asignación local
end note

note right of UC07_11
  **Procesamiento Asíncrono:**
  - Jobs en cola (Kafka/Bull)
  - Dashboard de progreso
  - Pausar/reanudar/cancelar
end note

note right of UC07_15
  **Sellado PQC + LTV:**
  - Firma Ed25519 + ML-DSA-65
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  - Almacenado en KIZUSHI WORM
end note

note right of UC07_21
  **Dry-Run Mode:**
  Ejecuta toda la lógica
  sin persistir cambios
  para validación previa
end note

note right of UC07_24
  **Rollback Transaccional:**
  Revierte todos los cambios
  en caso de error crítico
  usando Unit of Work
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC07_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas — UMA-07 (疾風)

package "Actores Primarios" {
    actor "Data Migration\nSpecialist" as DMS
    actor "Administrador" as Admin
}

package "Usuarios Autorizados (Generalización)" {
    actor "Usuario Autorizado\n(uma:importacion:*)" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC07.1: Aceptar Archivo" as UC1
    usecase "UC07.2: Validar Formato" as UC2
    usecase "UC07.3: Parsear Archivo" as UC3
    usecase "UC07.4: Configurar Mapeo" as UC4
    usecase "UC07.5: Validar Mapeo" as UC5
    usecase "UC07.6: Transformar Datos" as UC6
    usecase "UC07.7: Validar Datos" as UC7
    usecase "UC07.8: Detectar Duplicados" as UC8
    usecase "UC07.9: Resolver Duplicados" as UC9
    usecase "UC07.10: Asignar IDs" as UC10
    usecase "UC07.11: Procesar Async" as UC11
    usecase "UC07.12: Mostrar Progreso" as UC12
    usecase "UC07.13: Persistir en BD" as UC13
    usecase "UC07.14: Emitir Eventos" as UC14
    usecase "UC07.15: Sellar con PQC" as UC15
    usecase "UC07.16: Notificar SENASA" as UC16
    usecase "UC07.17: Notificar Stud Books" as UC17
    usecase "UC07.18: Generar Logs" as UC18
    usecase "UC07.19: Integrar UMA-03" as UC19
    usecase "UC07.20: Generar Reporte" as UC20
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC07.21: Dry-Run" as UC21
    usecase "UC07.22: Import Incremental" as UC22
    usecase "UC07.23: Transformación Custom" as UC23
    usecase "UC07.24: Rollback" as UC24
    usecase "UC07.25: Pausar/Reanudar" as UC25
    usecase "UC07.26: Cancelar" as UC26
    usecase "UC07.27: Resolución Manual" as UC27
    usecase "UC07.28: Exportar Reporte" as UC28
    usecase "UC07.29: Consultar Audit" as UC29
    usecase "UC07.30: Fallback Asignación" as UC30
}

UserAuth --> DMS : <<generalize>>
UserAuth --> Admin : <<generalize>>

UC1 ..> UC07_Main : <<include>>
UC2 ..> UC07_Main : <<include>>
UC3 ..> UC07_Main : <<include>>
UC4 ..> UC07_Main : <<include>>
UC5 ..> UC07_Main : <<include>>
UC6 ..> UC07_Main : <<include>>
UC7 ..> UC07_Main : <<include>>
UC8 ..> UC07_Main : <<include>>
UC9 ..> UC07_Main : <<include>>
UC10 ..> UC07_Main : <<include>>
UC11 ..> UC07_Main : <<include>>
UC12 ..> UC07_Main : <<include>>
UC13 ..> UC07_Main : <<include>>
UC14 ..> UC07_Main : <<include>>
UC15 ..> UC07_Main : <<include>>
UC16 ..> UC07_Main : <<include>>
UC17 ..> UC07_Main : <<include>>
UC18 ..> UC07_Main : <<include>>
UC19 ..> UC07_Main : <<include>>
UC20 ..> UC07_Main : <<include>>

UC21 .> UC1 : <<extend>>
UC22 .> UC13 : <<extend>>
UC23 .> UC6 : <<extend>>
UC24 .> UC13 : <<extend>>
UC25 .> UC11 : <<extend>>
UC26 .> UC11 : <<extend>>
UC27 .> UC9 : <<extend>>
UC28 .> UC20 : <<extend>>
UC29 .> UC18 : <<extend>>
UC30 .> UC10 : <<extend>>

note right of UC8
  **Detección de Duplicados:**
  Integración con UMA-05
  para validar unicidad
  en bulk
end note

note right of UC11
  **Procesamiento Asíncrono:**
  Jobs en cola con
  dashboard de progreso
  en tiempo real
end note

note right of UC15
  **Sellado PQC + LTV:**
  Firma criptográfica
  con validez legal
  de 20+ años
end note

note right of UC24
  **Rollback Transaccional:**
  Reversión completa
  en caso de error
  crítico
end note

@enduml
```

---

## 5. Descripción Detallada de Actores

### 5.1. Actores Primarios

#### **ACT-01: Data Migration Specialist**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Responsable de la migración de datos legacy al sistema HAYATE, configura mapeos, aprueba importaciones y monitorea progreso |
| **Objetivo Principal** | Importar masivamente datos legacy con integridad y trazabilidad completa |
| **Frecuencia de Uso** | Baja (una o pocas veces por santuario durante la migración) |
| **Nivel de Autoridad** | Alto: puede ejecutar, aprobar y hacer rollback de importaciones |
| **Autenticación** | OAuth 2.0 + MFA |
| **Permisos Requeridos** | `uma:importacion:execute`, `uma:importacion:read`, `uma:importacion:rollback`, `uma:importacion:configure` |
| **Dispositivos** | Web (desktop) |
| **Conectividad** | Online |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Alta (conocimiento de formatos legacy, ETL, BD) |
| **Pain Points** | Manejo de formatos legacy heterogéneos, validación masiva, resolución de inconsistencias |
| **Relación con UC** | Actor principal en 90% de las operaciones |

**Escenario Típico:**
> "María, Data Migration Specialist del Refugio Los Aromos, recibe un archivo Excel con 15,000 equinos legacy del sistema anterior. Abre el wizard de importación, sube el archivo, configura el mapeo de campos (nombre, fecha_nacimiento, microchip, etc.), ejecuta un dry-run para validar, revisa el reporte de errores, corrige algunos datos, aprueba la importación, monitorea el progreso en el dashboard, resuelve algunos duplicados detectados por UMA-05, y finalmente recibe el reporte estadístico con los 15,000 equinos importados exitosamente."

---

#### **ACT-02: Administrador**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Supervisor que monitorea importaciones, aprueba rollbacks críticos y consulta reportes estadísticos |
| **Objetivo Principal** | Supervisar el proceso de migración y garantizar la integridad de los datos importados |
| **Frecuencia de Uso** | Media (monitoreo continuo durante la migración) |
| **Nivel de Autoridad** | Alto: puede aprobar rollbacks, cancelar importaciones, consultar audit trail |
| **Autenticación** | OAuth 2.0 + MFA |
| **Permisos Requeridos** | `uma:importacion:approve`, `uma:importacion:read`, `uma:importacion:report`, `uma:importacion:audit` |
| **Dispositivos** | Web (desktop) |
| **Conectividad** | Online |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media-Alta |
| **Pain Points** | Monitoreo de importaciones largas, toma de decisiones sobre rollbacks |
| **Relación con UC** | Actor principal en supervisión y aprobación |

**Escenario Típico:**
> "Carlos, Administrador del sistema HAYATE, monitorea el dashboard de importaciones activas. Detecta que una importación de 50,000 equinos está mostrando alta tasa de errores. Decide pausar la importación, revisar los logs detallados, identificar un problema de mapeo, y autoriza un rollback transaccional. Luego, el Data Migration Specialist corrige el mapeo y Carlos aprueba la reanudación."

---

### 5.2. Actores Secundarios Internos

#### **ACT-03: KIZUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage |
| **Interacción con UC07** | Persistir audit trail, sellar eventos de importación, almacenar certificados |
| **Protocolo** | gRPC + REST |
| **SLA** | 99.99% disponibilidad, < 500ms latency |
| **Fallback** | Buffer local + retry + DLQ |
| **Criticalidad** | 🔴 Sin KIZUSHI, no hay compliance legal |

---

#### **ACT-04: SHUGO IAM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Responsabilidad** | Autenticación, autorización y gestión de relaciones |
| **Interacción con UC07** | Validar autenticación y permisos de importación |
| **Protocolo** | OIDC + SCIM 2.0 + GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-05: HITO**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Validación de actores (propietarios legacy, DMS, Admin) |
| **Interacción con UC07** | Validar que los propietarios de equinos legacy existen y están activos |
| **Protocolo** | REST + GraphQL |
| **SLA** | 99.9% disponibilidad, < 100ms latency |
| **Fallback** | Cache local de actores validados |
| **Criticalidad** | 🟠 Alta |

---

#### **ACT-06: NOTIFY**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Notificaciones multi-canal a stakeholders |
| **Interacción con UC07** | Notificar progreso, completación, errores, rollbacks |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.5% delivery rate |
| **Fallback** | Best effort, retry con backoff |
| **Criticalidad** | 🟠 Alta para notificaciones |

---

#### **ACT-07: UMA-03**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema UC) |
| **Responsabilidad** | Regularización posterior de equinos importados |
| **Interacción con UC07** | Recibir equinos importados para regularización |
| **Protocolo** | Event-driven + REST |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Marcar para regularización posterior |
| **Criticalidad** | 🟠 Alta |

---

#### **ACT-08: UMA-04**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema UC) |
| **Responsabilidad** | Asignación de identificadores en bulk |
| **Interacción con UC07** | Asignar UELN, DID, códigos de caso a equinos importados |
| **Protocolo** | Event-driven + REST |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Asignación local |
| **Criticalidad** | 🔴 Integración crítica |

---

#### **ACT-09: UMA-05**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema UC) |
| **Responsabilidad** | Detección de duplicados en bulk |
| **Interacción con UC07** | Detectar duplicados durante importación |
| **Protocolo** | Event-driven + REST |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Detección local básica |
| **Criticalidad** | 🔴 Integración crítica |

---

#### **ACT-10: Job Scheduler**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Procesamiento asíncrono de importaciones masivas |
| **Interacción con UC07** | Ejecutar jobs de importación, reintentos, rollback |
| **Protocolo** | REST + Kafka |
| **SLA** | 99.9% disponibilidad |
| **Fallback** | Distributed locks + retry |
| **Criticalidad** | 🔴 Crítica para async processing |

---

### 5.3. Actores Secundarios Externos

#### **ACT-11: SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Notificación oficial de importaciones masivas |
| **Interacción con UC07** | Recibir notificación de importación completada |
| **Protocolo** | REST API |
| **SLA** | 99.5% (externo, no controlado) |
| **Fallback** | Notificación diferida con job |
| **Criticalidad** | 🔴 Crítica para compliance |

---

#### **ACT-12: Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Notificación oficial de importaciones masivas |
| **Interacción con UC07** | Recibir notificación de importación completada |
| **Protocolo** | REST API |
| **SLA** | 99% (externo, no controlado) |
| **Fallback** | Notificación diferida con job |
| **Criticalidad** | 🔴 Crítica para compliance |

---

#### **ACT-13: Sistemas Legacy**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Fuente de datos legacy a migrar |
| **Interacción con UC07** | Proveer archivos legacy en múltiples formatos |
| **Protocolo** | File upload (CSV, Excel, JSON, XML, propietario) |
| **SLA** | Variable (depende del sistema legacy) |
| **Fallback** | Extracción manual |
| **Criticalidad** | 🟠 Alta (fuente de datos) |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-07

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-07 |
| **Nombre** | Importación Masiva de Equinos Legacy |
| **Actor Principal** | Data Migration Specialist (ejecución) + Administrador (supervisión) |
| **Actores Secundarios** | KIZUSHI, SHUGO IAM, HITO, NOTIFY, UMA-03, UMA-04, UMA-05, Job Scheduler, SENASA, Stud Books, Sistemas Legacy |
| **Descripción** | Permite importar masivamente equinos desde sistemas legacy, transformando datos, validando genealogía, detectando duplicados, asignando identificadores, y notificando a organismos regulatorios |
| **Precondiciones** | Archivo legacy disponible en formato soportado, mapeo configurado, KIZUSHI disponible, UMA-03/04/05 operativos |
| **Postcondiciones (Éxito)** | Equinos importados, identificadores asignados, duplicados resueltos, audit trail completo, eventos emitidos y sellados, organismos notificados, reporte estadístico disponible |
| **Postcondiciones (Fallo)** | Ningún dato modificado, error específico retornado, intento logueado |
| **Flujo Principal** | 42 pasos (ver `01_Requirements_Specification.md` sección 5) |
| **Flujos Alternativos** | 10 (dry-run, incremental, custom transform, rollback, pausar/reanudar, cancelar, resolución manual, exportar reporte, consultar audit, fallback asignación local) |
| **Flujos de Excepción** | 10 (archivo inválido, mapeo incorrecto, KIZUSHI no disponible, UMA-05 no disponible, UMA-04 no disponible, UMA-03 no disponible, SENASA no disponible, Stud Books no disponible, BD falla, timeout procesamiento) |
| **Frecuencia** | Baja (una o pocas veces por santuario) |
| **Complejidad** | Muy Alta (multi-formato + transformación + validación masiva + async + rollback) |
| **Prioridad MVP** | 🟡 Media (Fase 2) |
| **Fase** | Fase 2: Core (Sprint 8-9) |
| **Estimación** | 460 Story Points, 8 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC07.1: Aceptar Archivo Legacy**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Sistemas Legacy |
| **Descripción** | Aceptar archivo legacy en múltiples formatos (CSV, Excel, JSON, XML, propietario) |
| **Entrada** | Archivo legacy (hasta 10GB) |
| **Salida** | Archivo aceptado y validado |
| **Errores** | Formato no soportado, tamaño excedido, archivo corrupto |
| **SLA** | < 1000ms |

---

#### **UC07.2: Validar Formato y Tamaño**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar que el archivo está en formato soportado y no excede tamaño máximo |
| **Entrada** | Archivo legacy |
| **Salida** | Validación exitosa o error específico |
| **Errores** | Formato inválido, tamaño > 10GB, checksum incorrecto |
| **SLA** | < 100ms |

---

#### **UC07.3: Parsear Archivo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Sistemas Legacy |
| **Descripción** | Parsear archivo y extraer datos en formato estructurado |
| **Entrada** | Archivo validado |
| **Salida** | Datos estructurados |
| **Errores** | Error de parsing, datos malformados |
| **SLA** | < 500ms por MB |

---

#### **UC07.4: Configurar Mapeo de Campos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Data Migration Specialist |
| **Descripción** | Configurar mapeo de campos legacy a campos HAYATE |
| **Entrada** | Datos parseados + configuración de mapeo |
| **Salida** | Mapeo validado |
| **Errores** | Mapeo inválido, campos obligatorios no mapeados |
| **SLA** | < 100ms |

---

#### **UC07.5: Validar Mapeo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar que el mapeo de campos es correcto y completo |
| **Entrada** | Mapeo configurado |
| **Salida** | Validación exitosa o error específico |
| **Errores** | Mapeo incompleto, tipos incompatibles |
| **SLA** | < 100ms |

---

#### **UC07.6: Transformar Datos Legacy**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Transformar datos legacy al esquema HAYATE aplicando mapeo y reglas de transformación |
| **Entrada** | Datos parseados + mapeo validado |
| **Salida** | Datos transformados |
| **Errores** | Error de transformación, datos inconsistentes |
| **SLA** | < 300ms por 1000 registros |

---

#### **UC07.7: Validar Datos Transformados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar que los datos transformados cumplen todas las reglas de negocio |
| **Entrada** | Datos transformados |
| **Salida** | Validación exitosa o lista de errores/advertencias |
| **Errores** | Datos inválidos, reglas de negocio violadas |
| **SLA** | < 200ms por 1000 registros |

---

#### **UC07.8: Detectar Duplicados (UMA-05)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-05 |
| **Descripción** | Detectar duplicados en bulk usando integración con UMA-05 |
| **Entrada** | Datos validados |
| **Salida** | Lista de duplicados detectados |
| **Errores** | UMA-05 no disponible, timeout |
| **SLA** | < 100ms por registro |

---

#### **UC07.9: Resolver Duplicados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Data Migration Specialist |
| **Descripción** | Resolver duplicados detectados mediante resolución asistida o manual |
| **Entrada** | Lista de duplicados |
| **Salida** | Duplicados resueltos |
| **Errores** | Resolución fallida, duplicados no resolvibles |
| **SLA** | Variable (depende de la intervención manual) |

---

#### **UC07.10: Asignar Identificadores (UMA-04)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-04 |
| **Descripción** | Asignar identificadores únicos (UELN, DID, código de caso) en bulk usando UMA-04 |
| **Entrada** | Datos sin duplicados |
| **Salida** | Datos con identificadores asignados |
| **Errores** | UMA-04 no disponible, colisión de IDs |
| **SLA** | < 50ms por registro |

---

#### **UC07.11: Procesar Asíncronamente**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Job Scheduler |
| **Descripción** | Procesar importación de forma asíncrona con jobs en cola |
| **Entrada** | Datos con identificadores |
| **Salida** | Job programado + ID de job |
| **Errores** | Job Scheduler no disponible, cola llena |
| **SLA** | < 100ms (solo programación) |

---

#### **UC07.12: Mostrar Progreso en Tiempo Real**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Administrador |
| **Descripción** | Mostrar progreso de importación en dashboard interactivo |
| **Entrada** | Estado del job |
| **Salida** | Dashboard actualizado |
| **Errores** | Dashboard no disponible |
| **SLA** | < 500ms de latencia de actualización |

---

#### **UC07.13: Persistir en BD**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | PostgreSQL |
| **Descripción** | Persistir datos transformados en base de datos con transacción ACID |
| **Entrada** | Datos con identificadores |
| **Salida** | Datos persistidos |
| **Errores** | Error de BD, violación de constraints |
| **SLA** | < 10ms por registro |

---

#### **UC07.14: Emitir Eventos de Dominio**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emitir eventos de dominio (ImportacionIniciada, ImportacionCompletada, DuplicadoDetectado, IdentificadorAsignado, etc.) |
| **Entrada** | Estado de importación |
| **Salida** | Eventos publicados en Kafka |
| **Errores** | Kafka no disponible |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC07.15: Sellar con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Sellar eventos y datos con firma PQC (Ed25519 + ML-DSA-65) + LTV Archive |
| **Entrada** | Eventos y datos |
| **Salida** | Eventos sellados con ltv_archive_ref |
| **Errores** | KIZUSHI no disponible |
| **SLA** | < 500ms |

---

#### **UC07.16: Notificar a SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SENASA |
| **Descripción** | Notificar a SENASA la importación masiva completada |
| **Entrada** | Datos de importación |
| **Salida** | Notificación enviada |
| **Errores** | SENASA no disponible |
| **SLA** | < 2000ms |

---

#### **UC07.17: Notificar a Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Stud Books |
| **Descripción** | Notificar a stud books la importación masiva completada |
| **Entrada** | Datos de importación |
| **Salida** | Notificación enviada |
| **Errores** | Stud Books no disponibles |
| **SLA** | < 2000ms |

---

#### **UC07.18: Generar Logs Detallados**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Generar logs detallados de cada operación de importación |
| **Entrada** | Operaciones de importación |
| **Salida** | Logs detallados en KIZUSHI |
| **Errores** | KIZUSHI no disponible |
| **SLA** | < 200ms |

---

#### **UC07.19: Integrar con UMA-03 (Regularización)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | UMA-03 |
| **Descripción** | Integrar con UMA-03 para regularización posterior de equinos importados |
| **Entrada** | Equinos importados |
| **Salida** | Equinos marcados para regularización |
| **Errores** | UMA-03 no disponible |
| **SLA** | < 500ms |

---

#### **UC07.20: Generar Reporte Estadístico**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Administrador |
| **Descripción** | Generar reporte estadístico de la importación completada |
| **Entrada** | Datos de importación |
| **Salida** | Reporte estadístico |
| **Errores** | Error de generación |
| **SLA** | < 1000ms |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC07.21: Dry-Run (Prueba sin Persistir)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Data Migration Specialist |
| **Condición de Extensión** | Si se solicita modo dry-run |
| **Descripción** | Ejecutar toda la lógica de importación sin persistir cambios |
| **Entrada** | Archivo legacy + configuración |
| **Salida** | Reporte de simulación |
| **Errores** | Error de simulación |
| **SLA** | < 2000ms |

---

#### **UC07.22: Importación Incremental**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Data Migration Specialist |
| **Condición de Extensión** | Si se solicita modo incremental |
| **Descripción** | Importar solo registros nuevos (no existentes) |
| **Entrada** | Archivo legacy + marca de tiempo |
| **Salida** | Solo registros nuevos importados |
| **Errores** | Error de filtrado |
| **SLA** | < 1000ms |

---

#### **UC07.23: Transformación Custom**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Data Migration Specialist |
| **Condición de Extensión** | Si se requiere transformación custom |
| **Descripción** | Aplicar transformación custom mediante scripts configurables en sandbox |
| **Entrada** | Datos transformados + script custom |
| **Salida** | Datos transformados con lógica custom |
| **Errores** | Error de script, sandbox violado |
| **SLA** | < 500ms por 1000 registros |

---

#### **UC07.24: Rollback Transaccional**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Administrador |
| **Condición de Extensión** | Si se detecta error crítico |
| **Descripción** | Revertir todos los cambios de la importación |
| **Entrada** | ID de importación |
| **Salida** | Sistema en estado original |
| **Errores** | Rollback falla |
| **SLA** | < 5000ms |

---

#### **UC07.25: Pausar/Reanudar Importación**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Administrador |
| **Condición de Extensión** | Si se solicita pausar/reanudar |
| **Descripción** | Pausar o reanudar el procesamiento asíncrono |
| **Entrada** | ID de importación + acción |
| **Salida** | Estado actualizado |
| **Errores** | Error de estado |
| **SLA** | < 100ms |

---

#### **UC07.26: Cancelar Importación**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Administrador |
| **Condición de Extensión** | Si se solicita cancelar |
| **Descripción** | Cancelar completamente la importación |
| **Entrada** | ID de importación |
| **Salida** | Importación cancelada |
| **Errores** | Error de cancelación |
| **SLA** | < 100ms |

---

#### **UC07.27: Resolución Manual de Inconsistencias**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Data Migration Specialist |
| **Condición de Extensión** | Si se detectan inconsistencias no resolvibles automáticamente |
| **Descripción** | Resolver manualmente inconsistencias de datos |
| **Entrada** | Lista de inconsistencias |
| **Salida** | Inconsistencias resueltas |
| **Errores** | Resolución fallida |
| **SLA** | Variable (depende de la intervención manual) |

---

#### **UC07.28: Exportar Reporte**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Administrador |
| **Condición de Extensión** | Si se solicita exportar |
| **Descripción** | Exportar reporte estadístico en formato JSON/PDF |
| **Entrada** | ID de importación + formato |
| **Salida** | Archivo exportado |
| **Errores** | Error de exportación |
| **SLA** | < 2000ms |

---

#### **UC07.29: Consultar Audit Trail**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Administrador |
| **Condición de Extensión** | Si se solicita consultar audit trail |
| **Descripción** | Consultar audit trail completo de la importación |
| **Entrada** | ID de importación + filtros |
| **Salida** | Audit trail filtrado |
| **Errores** | Error de consulta |
| **SLA** | < 500ms |

---

#### **UC07.30: Fallback a Asignación Local de IDs**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | — (interno) |
| **Condición de Extensión** | Si UMA-04 no está disponible |
| **Descripción** | Asignar identificadores localmente cuando UMA-04 falla |
| **Entrada** | Datos sin IDs |
| **Salida** | Datos con IDs locales |
| **Errores** | Error de asignación local |
| **SLA** | < 100ms por registro |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC07 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC07 incluye UC07.1 a UC07.20 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC07.21 a UC07.30 extienden UC07 o sub-UCs |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | DMS, Admin generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC07 (Principal)** | UC07.1 a UC07.20 | UC07.21, UC07.22, UC07.24, UC07.25, UC07.26 | — |
| **UC07.1 (Aceptar Archivo)** | — | UC07.21 | — |
| **UC07.6 (Transformar Datos)** | — | UC07.23 | — |
| **UC07.9 (Resolver Duplicados)** | — | UC07.27 | — |
| **UC07.10 (Asignar IDs)** | — | UC07.30 | — |
| **UC07.11 (Procesar Async)** | — | UC07.25, UC07.26 | — |
| **UC07.13 (Persistir en BD)** | — | UC07.22, UC07.24 | — |
| **UC07.18 (Generar Logs)** | — | UC07.29 | — |
| **UC07.20 (Generar Reporte)** | — | UC07.28 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC07_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones — UMA-07 (疾風)

rectangle "UC07: Importación Masiva\nLegacy" as UC07

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC07.1: Aceptar Archivo" as UC1
    rectangle "UC07.2: Validar Formato" as UC2
    rectangle "UC07.3: Parsear Archivo" as UC3
    rectangle "UC07.4: Configurar Mapeo" as UC4
    rectangle "UC07.5: Validar Mapeo" as UC5
    rectangle "UC07.6: Transformar Datos" as UC6
    rectangle "UC07.7: Validar Datos" as UC7
    rectangle "UC07.8: Detectar Duplicados" as UC8
    rectangle "UC07.9: Resolver Duplicados" as UC9
    rectangle "UC07.10: Asignar IDs" as UC10
    rectangle "UC07.11: Procesar Async" as UC11
    rectangle "UC07.12: Mostrar Progreso" as UC12
    rectangle "UC07.13: Persistir en BD" as UC13
    rectangle "UC07.14: Emitir Eventos" as UC14
    rectangle "UC07.15: Sellar con PQC" as UC15
    rectangle "UC07.16: Notificar SENASA" as UC16
    rectangle "UC07.17: Notificar Stud Books" as UC17
    rectangle "UC07.18: Generar Logs" as UC18
    rectangle "UC07.19: Integrar UMA-03" as UC19
    rectangle "UC07.20: Generar Reporte" as UC20
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC07.21: Dry-Run" as UC21
    rectangle "UC07.22: Import Incremental" as UC22
    rectangle "UC07.23: Transformación Custom" as UC23
    rectangle "UC07.24: Rollback" as UC24
    rectangle "UC07.25: Pausar/Reanudar" as UC25
    rectangle "UC07.26: Cancelar" as UC26
    rectangle "UC07.27: Resolución Manual" as UC27
    rectangle "UC07.28: Exportar Reporte" as UC28
    rectangle "UC07.29: Consultar Audit" as UC29
    rectangle "UC07.30: Fallback Asignación" as UC30
}

UC07 ..> UC1 : <<include>>
UC07 ..> UC2 : <<include>>
UC07 ..> UC3 : <<include>>
UC07 ..> UC4 : <<include>>
UC07 ..> UC5 : <<include>>
UC07 ..> UC6 : <<include>>
UC07 ..> UC7 : <<include>>
UC07 ..> UC8 : <<include>>
UC07 ..> UC9 : <<include>>
UC07 ..> UC10 : <<include>>
UC07 ..> UC11 : <<include>>
UC07 ..> UC12 : <<include>>
UC07 ..> UC13 : <<include>>
UC07 ..> UC14 : <<include>>
UC07 ..> UC15 : <<include>>
UC07 ..> UC16 : <<include>>
UC07 ..> UC17 : <<include>>
UC07 ..> UC18 : <<include>>
UC07 ..> UC19 : <<include>>
UC07 ..> UC20 : <<include>>

UC21 .> UC1 : <<extend>>
UC22 .> UC13 : <<extend>>
UC23 .> UC6 : <<extend>>
UC24 .> UC13 : <<extend>>
UC25 .> UC11 : <<extend>>
UC26 .> UC11 : <<extend>>
UC27 .> UC9 : <<extend>>
UC28 .> UC20 : <<extend>>
UC29 .> UC18 : <<extend>>
UC30 .> UC10 : <<extend>>

note right of Include
  **20 sub-casos obligatorios:**
  Aceptar + Validar + Parsear +
  Mapear + Transformar + Detectar +
  Resolver + Asignar + Procesar +
  Mostrar + Persistir + Emitir +
  Sellar + Notificar + Loguear +
  Integrar + Reportar
end note

note right of Extend
  **10 sub-casos opcionales:**
  Dry-run + Incremental + Custom +
  Rollback + Pausar + Cancelar +
  Resolución manual + Exportar +
  Consultar audit + Fallback asignación
end note

note bottom of UC21
  **Dry-Run Mode:**
  Ejecuta toda la lógica
  sin persistir cambios
  para validación previa
end note

note bottom of UC24
  **Rollback Transaccional:**
  Reversión completa
  en caso de error crítico
  usando Unit of Work
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC07 | UC07.1 | UC07.2 | UC07.3 | UC07.4 | UC07.5 | UC07.6 | UC07.7 | UC07.8 | UC07.9 | UC07.10 | UC07.11 | UC07.12 | UC07.13 | UC07.14 | UC07.15 | UC07.16 | UC07.17 | UC07.18 | UC07.19 | UC07.20 | UC07.21 | UC07.22 | UC07.23 | UC07.24 | UC07.25 | UC07.26 | UC07.27 | UC07.28 | UC07.29 | UC07.30 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **DMS** | ✅ I | ✅ I | — | — | ✅ I | — | — | — | — | ✅ I | — | — | — | — | — | — | — | — | — | — | — | ✅ E | ✅ E | ✅ E | — | — | — | ✅ E | — | — | — |
| **Admin** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | ✅ I | — | — | — | — | — | — | — | ✅ I | — | — | — | ✅ E | ✅ E | ✅ E | — | ✅ E | ✅ E | — |
| **KIZUSHI** | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | ✅ S | ✅ S | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-03** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-04** | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-05** | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Job Scheduler** | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **SENASA** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Stud Books** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Sistemas Legacy** | — | ✅ S | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 2 (DMS, Admin) |
| **Actores Secundarios Internos** | 8 (KIZUSHI, SHUGO, HITO, NOTIFY, UMA-03, UMA-04, UMA-05, Job Scheduler) |
| **Actores Secundarios Externos** | 3 (SENASA, Stud Books, Sistemas Legacy) |
| **Total de Actores** | 13 |
| **Casos de Uso Include** | 20 |
| **Casos de Uso Extend** | 10 |
| **Total de Casos de Uso** | 31 (1 principal + 20 include + 10 extend) |
| **Complejidad de Interacción** | Muy Alta (13 actores × 31 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Importación Masiva Completa)

**Actor:** Data Migration Specialist  
**Contexto:** Migración de 15,000 equinos desde Excel legacy

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | DMS inicia proceso de importación masiva | Wizard de configuración abierto |
| 2 | DMS sube archivo Excel con 15,000 equinos | Archivo aceptado y validado |
| 3 | Sistema parsea archivo y extrae datos | 15,000 registros parseados |
| 4 | DMS configura mapeo de campos | Mapeo validado |
| 5 | Sistema transforma datos legacy al esquema HAYATE | 15,000 registros transformados |
| 6 | Sistema valida datos transformados | Validación exitosa |
| 7 | Sistema solicita detección de duplicados a UMA-05 | 50 duplicados detectados |
| 8 | DMS resuelve duplicados manualmente | 50 duplicados resueltos |
| 9 | Sistema solicita asignación de IDs a UMA-04 | 15,000 IDs asignados |
| 10 | Sistema programa job de importación asíncrona | Job ID retornado |
| 11 | DMS monitorea progreso en dashboard | Progreso actualizado en tiempo real |
| 12 | Sistema persiste datos en BD (batch de 1000) | 15,000 registros persistidos |
| 13 | Sistema emite eventos de dominio | Eventos publicados en Kafka |
| 14 | Sistema sella eventos con PQC + LTV | Eventos sellados en KIZUSHI |
| 15 | Sistema notifica a SENASA | Notificación enviada |
| 16 | Sistema notifica a stud books | Notificación enviada |
| 17 | Sistema integra con UMA-03 para regularización | Equinos marcados para regularización |
| 18 | Sistema genera reporte estadístico | Reporte disponible |
| 19 | Sistema retorna HTTP 200 OK con reporte | Respuesta enviada |
| 20 | DMS recibe confirmación con reporte | Importación completada exitosamente |

**Resultado:** 15,000 equinos importados exitosamente con trazabilidad completa.

---

### 9.2. Escenario 2: Importación con Dry-Run

**Actor:** Data Migration Specialist  
**Contexto:** Validación previa de importación sin persistir cambios

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-6 | (Mismos que escenario 1) | — |
| 7 | DMS selecciona modo "Dry-Run" | Modo dry-run activado |
| 8 | Sistema ejecuta toda la lógica sin persistir | Simulación completada |
| 9 | Sistema genera reporte de simulación | Reporte con errores/advertencias |
| 10 | DMS revisa reporte de simulación | Errores identificados |
| 11 | DMS corrige errores en archivo legacy | Archivo corregido |
| 12 | DMS re-ejecuta dry-run | Nueva simulación |
| 13 | Sistema retorna HTTP 200 OK con reporte de simulación | Respuesta enviada |

**Resultado:** Importación validada sin cambios persistidos.

---

### 9.3. Escenario 3: Fallback a Validación Manual cuando Stud Book no está Disponible

**Actor:** Data Migration Specialist  
**Contexto:** Stud book API no disponible durante validación genealógica

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-10 | (Mismos que escenario 1) | — |
| 11 | Sistema intenta validar con stud book | Stud book no responde |
| 12 | Circuit breaker de stud book se abre | Fallback activado |
| 13 | Sistema marca validación como "pendiente manual" | Registro marcado |
| 14 | Sistema crea ticket de validación manual | Ticket creado |
| 15 | Sistema notifica al DMS sobre validación pendiente | Notificación enviada |
| 16-20 | (Continúa con escenario 1 desde paso 12) | — |

**Resultado:** Importación completada con validación genealógica pendiente de validación manual.

---

### 9.4. Escenario 4: Rollback Completo cuando BD Falla

**Actor:** Administrador  
**Contexto:** Error crítico de base de datos durante persistencia

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-12 | (Mismos que escenario 1) | — |
| 13 | Sistema intenta persistir en BD | BD falla |
| 14 | Sistema ejecuta rollback completo | Todos los cambios revertidos |
| 15 | Sistema retorna HTTP 500 Internal Server Error | Respuesta enviada |
| 16 | Sistema alerta a SRE team | Alerta enviada |
| 17 | Sistema loguea error en KIZUSHI | Log creado |
| 18 | Admin revisa logs y decide reintentar | Decisión tomada |

**Resultado:** Sistema en estado original, sin cambios persistidos.

---

### 9.5. Escenario 5: Bloqueo por Duplicado Masivo Detectado

**Actor:** Data Migration Specialist  
**Contexto:** UMA-05 detecta > 50% de duplicados

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-6 | (Mismos que escenario 1) | — |
| 7 | Sistema solicita detección de duplicados a UMA-05 | UMA-05 analiza |
| 8 | UMA-05 detecta > 50% de duplicados | Duplicados detectados |
| 9 | Sistema bloquea importación | Importación bloqueada |
| 10 | Sistema retorna HTTP 409 Conflict con lista de duplicados | Respuesta enviada |
| 11 | Sistema notifica al DMS | Notificación enviada |
| 12 | Sistema loguea en audit trail | Log creado |
| 13 | DMS revisa lista de duplicados | Lista revisada |
| 14 | DMS decide: continuar, cancelar o resolver | Decisión tomada |

**Resultado:** Importación bloqueada, requiere intervención manual.

---

### 9.6. Escenario 6: Transformación Custom con Script

**Actor:** Data Migration Specialist  
**Contexto:** Datos legacy requieren transformación custom

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-5 | (Mismos que escenario 1) | — |
| 6 | DMS configura script custom de transformación | Script configurado |
| 7 | Sistema valida script en sandbox | Script validado |
| 8 | Sistema aplica transformación custom | Datos transformados |
| 9-20 | (Continúa con escenario 1 desde paso 7) | — |

**Resultado:** Importación completada con transformación custom aplicada.

---

### 9.7. Escenario 7: Notificación Diferida cuando SENASA no está Disponible

**Actor:** Sistema  
**Contexto:** SENASA API no disponible durante notificación

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-17 | (Mismos que escenario 1) | — |
| 18 | Sistema intenta notificar a SENASA | SENASA no responde |
| 19 | Circuit breaker de SENASA se abre | Fallback activado |
| 20 | Sistema crea job de notificación diferida | Job creado |
| 21 | Sistema bufferiza notificación en cola persistente | Notificación bufferizada |
| 22 | Sistema continúa con flujo normal | Flujo continúa |
| 23 | Job de reintento ejecutado cada hora | Reintentos programados |
| 24 | En segundo reintento, SENASA está disponible | Notificación enviada |
| 25 | SENASA confirma recepción | Confirmación recibida |

**Resultado:** Notificación diferida ejecutada exitosamente.

---

### 9.8. Escenario 8: Integración Bidireccional con UMA-03, UMA-04, UMA-05

**Actor:** Sistema  
**Contexto:** Integración completa con otros UCs

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-6 | (Mismos que escenario 1) | — |
| 7 | Sistema solicita detección de duplicados a UMA-05 | UMA-05 analiza |
| 8 | UMA-05 retorna "sin duplicados" | Duplicados validados |
| 9 | Sistema solicita asignación de IDs a UMA-04 | UMA-04 asigna |
| 10 | UMA-04 retorna IDs asignados | IDs recibidos |
| 11-17 | (Continúa con escenario 1) | — |
| 18 | Sistema solicita regularización a UMA-03 | UMA-03 marca |
| 19 | UMA-03 retorna confirmación | Regularización programada |
| 20 | (Continúa con escenario 1 desde paso 18) | — |

**Resultado:** Integración bidireccional completada con todos los UCs.

---

## 10. Casos de Uso Relacionados (EPIC 01)

### 10.1. Mapa de Casos de Uso del EPIC 01

```plantuml
@startuml EPIC01_UC_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Casos de Uso — EPIC 01 UMA (疾風)

package "🔴 MVP Crítico (12 UCs)" {
    rectangle "UMA-01: Registrar\nEquino Identificado" as UC01
    rectangle "UMA-02: Registrar\nEquino NN" as UC02
    rectangle "UMA-03: Regularizar\nIdentidad" as UC03
    rectangle "UMA-04: Gestionar\nIdentificadores" as UC04
    rectangle "UMA-05: Detectar\nDuplicados" as UC05
    rectangle "UMA-06: Registrar\nNacimiento" as UC06
    rectangle "UMA-07: Importación\nMasiva Legacy" as UC07
    rectangle "UMA-11: Gestionar\nGenealogía" as UC11
    rectangle "UMA-14: Buscar\nEquinos" as UC14
    rectangle "UMA-15: Consultar\nPerfil" as UC15
    rectangle "UMA-17: Generar\nPasaporte Vida" as UC17
    rectangle "UMA-18: Gestionar\nTransiciones" as UC18
    rectangle "UMA-20: Gestionar\nLegal Hold" as UC20
}

package "🟡 Fase 2 (7 UCs)" {
    rectangle "UMA-08: Reseña\nGráfica" as UC08
    rectangle "UMA-09: Nombres\nAlias" as UC09
    rectangle "UMA-10: Actualizar\nAtributos" as UC10
    rectangle "UMA-12: Multimedia\nDocumentos" as UC12
    rectangle "UMA-13: Documentos\nPropiedad" as UC13
    rectangle "UMA-16: Visibilidad\nPrivacidad" as UC16
    rectangle "UMA-19: Archivar\nRestaurar" as UC19
}

UC01 --> UC07 : "Provee modelo\nde equino identificado"
UC02 --> UC07 : "Provee modelo\nde equino NN"
UC03 --> UC07 : "Regulariza equinos\nimportados"
UC04 --> UC07 : "Asigna IDs a\nequinos importados"
UC05 --> UC07 : "Detecta duplicados\ndurante importación"
UC06 --> UC07 : "Provee modelo\nde nacimiento"
UC07 --> UC11 : "Habilita gestión\nde genealogía"
UC07 --> UC17 : "Habilita Pasaporte\nde Vida"
UC07 --> UC18 : "Habilita transiciones\nde estado vital"

note right of UC07
  **Puente de Migración:**
  UC07 es el puente entre
  sistemas legacy y HAYATE
  Integra con UCs anteriores
  para validar datos
  Integra con UCs posteriores
  para habilitar funcionalidades
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-01** | Predecesor | Provee modelo de equino identificado |
| **UMA-02** | Predecesor | Provee modelo de equino NN |
| **UMA-03** | Bidireccional | UC07 solicita regularización; UC03 consume eventos de importación |
| **UMA-04** | Bidireccional | UC07 solicita asignación de IDs; UC04 consume eventos de importación |
| **UMA-05** | Bidireccional | UC07 solicita detección de duplicados; UC05 retorna resultados |
| **UMA-06** | Predecesor | Provee modelo de nacimiento |
| **UMA-07** | — | Este caso de uso |
| **UMA-08** | Consecuente | Actualización de reseña gráfica post-importación |
| **UMA-09** | Consecuente | Gestión de nombres y alias post-importación |
| **UMA-10** | Consecuente | Actualización de atributos post-importación |
| **UMA-11** | Consecuente | Gestión de genealogía post-importación |
| **UMA-12** | Consecuente | Gestión de multimedia post-importación |
| **UMA-13** | Consecuente | Documentos de propiedad post-importación |
| **UMA-14** | Consecuente | Búsqueda de equinos post-importación |
| **UMA-15** | Consecuente | Consulta de perfil integral post-importación |
| **UMA-16** | Consecuente | Visibilidad y privacidad post-importación |
| **UMA-17** | Consecuente | Pasaporte de Vida requiere importación previa |
| **UMA-18** | Consecuente | Transiciones de estado vital post-importación |
| **UMA-19** | Consecuente | Archivado y restauración post-importación |
| **UMA-20** | Relacionado | Legal Hold puede bloquear importación |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-005: Migración de datos legacy |
| **Stakeholder need** | SN-007: Sistema debe permitir importación masiva de datos legacy |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino con integridad |
| **Business Rules** | BR-UMA-154 a BR-UMA-225 |
| **UC ID** | UMA-07 (en `04_Master_UC_Registry.md`) |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/importaciones/iniciar`, etc. (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `ImportacionIniciada`, `ImportacionCompletada`, `DuplicadoDetectado`, `IdentificadorAsignado`, etc. (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Importacion`, `ImportacionBatch`, `ImportacionRegistro`, `ImportacionError`, `ImportacionLog`, `ImportacionReporte`, `MapeoCampos`, `TransformacionCustom`, `EquinoImportado` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-07-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR |
| **ADRs** | ADR-UMA-07-001 a ADR-UMA-07-010 |
| **Riesgos** | RISK-TECH-007, RISK-SEC-007, RISK-REG-004 |

### 11.3. Matriz de Trazabilidad

| Actor | UC07 | UC07.1 | UC07.2 | UC07.3 | UC07.4 | UC07.5 | UC07.6 | UC07.7 | UC07.8 | UC07.9 | UC07.10 | UC07.11 | UC07.12 | UC07.13 | UC07.14 | UC07.15 | UC07.16 | UC07.17 | UC07.18 | UC07.19 | UC07.20 | UC07.21 | UC07.22 | UC07.23 | UC07.24 | UC07.25 | UC07.26 | UC07.27 | UC07.28 | UC07.29 | UC07.30 |
|-------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| **DMS** | I | I | — | — | I | — | — | — | — | I | — | — | — | — | — | — | — | — | — | — | — | E | E | E | — | — | — | E | — | — | — |
| **Admin** | I | — | — | — | — | — | — | — | — | — | — | — | I | — | — | — | — | — | — | — | I | — | — | — | E | E | E | — | E | E | — |
| **KIZUSHI** | — | — | — | — | — | — | — | — | — | — | — | — | — | S | S | S | — | — | S | — | — | — | — | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-03** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-04** | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **UMA-05** | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Job Scheduler** | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **SENASA** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Stud Books** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | S | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Sistemas Legacy** | — | S | S | S | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

---

## 12. Consideraciones de Seguridad, Privacidad y Compliance

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **DMS** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Admin** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **HITO** | mTLS + JWT | Internal | Internal logs |
| **NOTIFY** | mTLS + JWT | Internal | Internal logs |
| **UMA-03** | mTLS + JWT | Internal | Internal logs |
| **UMA-04** | mTLS + JWT | Internal | Internal logs |
| **UMA-05** | mTLS + JWT | Internal | Internal logs |
| **Job Scheduler** | mTLS + JWT | Internal | Internal logs |
| **SENASA** | API Key + OAuth 2.0 + mTLS | API scope | External logs |
| **Stud Books** | API Key + mTLS | API scope | External logs |
| **Sistemas Legacy** | File upload | File validation | External logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **DMS** | Datos legacy completos | 🔴 Crítico | ✅ Sí |
| **Admin** | Datos legacy + audit trail | 🔴 Crítico | ✅ Sí |
| **KIZUSHI** | Audit trail, eventos sellados | 🔴 Crítico | ✅ Sí |
| **SHUGO IAM** | Actor metadata | 🟡 Confidencial | ✅ Sí |
| **HITO** | Actor metadata | 🟡 Confidencial | ✅ Sí |
| **NOTIFY** | Email, teléfono | 🟡 Confidencial | ✅ Sí |
| **UMA-03** | Datos de equinos importados | 🟠 Restringido | ✅ Sí |
| **UMA-04** | Datos de IDs asignados | 🟠 Restringido | ✅ Sí |
| **UMA-05** | Datos de duplicados detectados | 🟠 Restringido | ✅ Sí |
| **Job Scheduler** | Datos de jobs | 🟡 Confidencial | ✅ Sí |
| **SENASA** | Datos de equinos importados | 🟠 Restringido | ✅ Sí |
| **Stud Books** | Datos genealógicos | 🟢 Público | ✅ Sí |
| **Sistemas Legacy** | Datos legacy completos | 🔴 Crítico | ✅ Sí |

### 12.3. Compliance Regulatorio

| Regulación | Requisito | Implementación en UC07 | Verificación |
|------------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en UC07.2 | Unit test |
| **UELN Standard** | Formato de UELN | Validación en UC07.10 | Unit test |
| **SENASA Res. 211/2019** | Notificación de importaciones | UC07.16 + UC07.30 fallback | Integration test |
| **Stud Book Standards** | Notificación de importaciones | UC07.17 + UC07.30 fallback | Integration test |
| **GDPR Art. 25** | Privacy by design | Cifrado + audit trail | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Trazabilidad histórica | Audit trail completo | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |
| **Legacy Data Regulations** | Cumplir con normativas de datos legacy | Validación + transformación | Legal audit |

### 12.4. Controles de Seguridad Específicos

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Autenticación** | OAuth 2.0 + MFA | UC07 (general) |
| **Autorización** | RBAC + ABAC + ReBAC | UC07.1, UC07.4, UC07.9 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | UC07.13, UC07.23 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | UC07.15 |
| **Hash de integridad** | SHA-512 | UC07.2, UC07.15 |
| **Audit trail** | KIZUSHI WORM | UC07.18 |
| **Privacy by design** | Cifrado + audit trail | UC07.23 |
| **Rate limiting** | 100 importaciones/hora por tenant | UC07.1 |
| **Input validation** | JSON Schema + custom | UC07.1, UC07.4 |
| **Output sanitization** | PII masking | UC07.20, UC07.28 |
| **Secret management** | KMS + HSM | UC07.15 |
| **Mass assignment prevention** | DTOs estrictos | UC07.1 |
| **BOLA prevention** | RLS + tenant validation | UC07.1, UC07.4 |
| **Optimistic locking** | Version field | UC07.13 |
| **Append-only enforcement** | Triggers en BD | UC07.18 |
| **Consent tracking** | Granular + versionado | UC07.23 |
| **Circuit breakers** | Resilience4j | UC07.8, UC07.10, UC07.16, UC07.17 |
| **Fallback graceful** | Asignación local, detección local, notificación diferida | UC07.30, UC07.8 fallback, UC07.16 fallback |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, Ley 14.346 | UC07.10, UC07.16, UC07.17 |
| **Legacy data protection** | Cifrado + access control | UC07.1, UC07.13 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-UC07-001: Procesamiento Asíncrono para Grandes Volúmenes

- **Estado**: ✅ Accepted
- **Contexto:** La importación masiva puede involucrar miles o millones de registros, lo que excedería los timeouts de procesamiento síncrono.
- **Decisión**: Modelar procesamiento asíncrono con jobs en cola (UC07.11) y dashboard de progreso en tiempo real (UC07.12).
- **Consecuencias**:
  - ✅ Soporte para grandes volúmenes
  - ✅ No bloquea al usuario
  - ✅ Progreso visible
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de estados (iniciado, en progreso, completado, fallido)
  - ⚠️ Necesita mecanismo de cancelación

### 13.2. ADR-UCD-UC07-002: Mapeo de Campos Configurable

- **Estado**: ✅ Accepted
- **Contexto:** Los formatos legacy varían entre santuarios y no hay un estándar único.
- **Decisión**: Modelar mapeo de campos configurable por el usuario (UC07.4, UC07.5), con templates predefinidos para formatos comunes.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes formatos legacy
  - ✅ Reutilización de mapeos
  - ✅ Reducción de trabajo manual
  - ⚠️ Requiere UI compleja para configuración
  - ⚠️ Necesita validación de mapeos
  - ⚠️ Posible error humano en configuración

### 13.3. ADR-UCD-UC07-003: Detección de Duplicados en Bulk

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados debe ejecutarse sobre miles de registros simultáneamente.
- **Decisión**: Modelar detección en bulk con integración UMA-05 (UC07.8) y resolución (UC07.9).
- **Consecuencias**:
  - ✅ Detección exhaustiva de duplicados
  - ✅ Aprovecha lógica existente de UMA-05
  - ✅ Consistencia con resto del sistema
  - ⚠️ Requiere optimización de performance
  - ⚠️ Posible latencia alta en bulk
  - ⚠️ Necesita fallback a detección local

### 13.4. ADR-UCD-UC07-004: Rollback Transaccional Completo

- **Estado**: ✅ Accepted
- **Contexto:** Un error crítico durante la importación debe permitir revertir todos los cambios.
- **Decisión**: Modelar rollback transaccional completo (UC07.24) usando Unit of Work pattern.
- **Consecuencias**:
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Recuperación ante fallos
  - ⚠️ Complejidad de implementación
  - ⚠️ Overhead de performance
  - ⚠️ Requiere manejo de transacciones distribuidas

### 13.5. ADR-UCD-UC07-005: Dry-Run Mode para Pruebas

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios necesitan validar la importación antes de ejecutarla realmente.
- **Decisión**: Modelar modo "Dry-Run" (UC07.21) que ejecuta toda la lógica de importación sin persistir cambios.
- **Consecuencias**:
  - ✅ Validación previa de importación
  - ✅ Reducción de errores
  - ✅ Mayor confianza del usuario
  - ⚠️ Duplicación de lógica
  - ⚠️ Overhead de performance
  - ⚠️ Necesita UI para mostrar resultados de dry-run

### 13.6. ADR-UCD-UC07-006: Transformación Custom con Scripts

- **Estado**: ✅ Accepted
- **Contexto:** Algunos datos legacy requieren transformación custom que no puede expresarse con mapeo simple.
- **Decisión**: Modelar transformación custom (UC07.23) mediante scripts configurables ejecutados en sandbox.
- **Consecuencias**:
  - ✅ Flexibilidad para casos complejos
  - ✅ Reutilización de scripts
  - ✅ Automatización de transformaciones
  - ⚠️ Requiere sandbox seguro
  - ⚠️ Riesgo de seguridad en scripts
  - ⚠️ Necesita validación de scripts

### 13.7. ADR-UCD-UC07-007: Integración Bidireccional con UMA-03, UMA-04, UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** UC07 debe integrarse con otros UCs para funcionalidad completa.
- **Decisión**: Modelar integración bidireccional: UC07 llama a UC03/04/05 para funcionalidad específica, y estos UCs consumen eventos de UC07.
- **Consecuencias**:
  - ✅ Funcionalidad completa
  - ✅ Reutilización de lógica existente
  - ✅ Consistencia del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 13.8. ADR-UCD-UC07-008: Resolución Asistida de Datos Inconsistentes

- **Estado**: ✅ Accepted
- **Contexto:** Los datos legacy pueden tener inconsistencias que requieren resolución manual.
- **Decisión**: Modelar resolución asistida (UC07.27) que sugiere correcciones basadas en reglas de negocio.
- **Consecuencias**:
  - ✅ Manejo de datos inconsistentes
  - ✅ Reducción de trabajo manual
  - ✅ Mayor calidad de datos importados
  - ⚠️ Requiere UI compleja
  - ⚠️ Necesita reglas de sugerencia
  - ⚠️ Posible error en sugerencias

### 13.9. ADR-UCD-UC07-009: Logs Detallados con Estadísticas

- **Estado**: ✅ Accepted
- **Contexto:** La importación masiva requiere trazabilidad completa y análisis post-mortem.
- **Decisión**: Modelar logs detallados (UC07.18) por registro procesado, con estadísticas agregadas y reportes exportables (UC07.20, UC07.28).
- **Consecuencias**:
  - ✅ Trazabilidad completa
  - ✅ Análisis post-mortem
  - ✅ Reportes para auditores
  - ⚠️ Overhead de storage
  - ⚠️ Requiere indexación eficiente
  - ⚠️ Necesita políticas de retención

### 13.10. ADR-UCD-UC07-010: Protección Especial de Datos Legacy

- **Estado**: ✅ Accepted
- **Contexto:** Los datos legacy pueden contener información sensible que requiere protección especial.
- **Decisión**: Modelar protección especial con cifrado AES-256-GCM, access control estricto y audit trail específico.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

---

## 14. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UCD-UC07-001** | Datos legacy en formatos no documentados | 4 | 4 | 16 | Data profiling + ingeniería inversa + parsers custom | Data Architect |
| **RISK-UCD-UC07-002** | Datos legacy inconsistentes | 4 | 3 | 12 | Validación exhaustiva + resolución asistida (UC07.27) | QA Lead |
| **RISK-UCD-UC07-003** | Volumen de datos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-UCD-UC07-004** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + fallback a notificación diferida (UC07.30) | Integration Lead |
| **RISK-UCD-UC07-005** | Stud books APIs no disponibles | 3 | 4 | 12 | Circuit breaker + fallback a notificación diferida | Integration Lead |
| **RISK-UCD-UC07-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-UCD-UC07-007** | UMA-05 no detecta todos los duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-UCD-UC07-008** | UMA-04 no asigna IDs correctamente | 2 | 4 | 8 | Testing exhaustivo + fallback local (UC07.30) | QA Lead |
| **RISK-UCD-UC07-009** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback (UC07.24) + monitoring | DBA Lead |
| **RISK-UCD-UC07-010** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-UCD-UC07-011** | Mapeo de campos incorrecto | 3 | 3 | 9 | Validación de mapeo (UC07.5) + preview + dry-run (UC07.21) | QA Lead |
| **RISK-UCD-UC07-012** | Scripts custom de transformación maliciosos | 2 | 4 | 8 | Sandbox seguro + validación de scripts (UC07.23) | Security Lead |
| **RISK-UCD-UC07-013** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-UCD-UC07-014** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-UCD-UC07-015** | Consentimiento de propietarios no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-07) | Requisitos que este diagrama visualiza |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (creación con ID) |
| `01_Requirements_Specification.md` (UMA-02) | UC complementario (creación NN) |
| `01_Requirements_Specification.md` (UMA-03) | UC complementario (regularización) |
| `01_Requirements_Specification.md` (UMA-04) | UC complementario (gestión IDs) |
| `01_Requirements_Specification.md` (UMA-05) | UC complementario (detección duplicados) |
| `01_Requirements_Specification.md` (UMA-06) | UC complementario (registro nacimiento) |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades y VOs) |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Diccionario de datos |
| `06_API_Contract_OpenAPI.md` | APIs expuestas |
| `07_Domain_Events_Contract.md` | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores |
| `09_NFR_and_Performance_Targets.md` | SLAs y targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad y retención |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Testing de UC |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV para sellado |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Use Case Model** | Cockburn | https://alistair.cockburn.us/ | Modelo de casos de uso |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del Use Case Diagram con 13 actores, 31 casos de uso (1 principal + 20 include + 10 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, 8 escenarios, casos de uso relacionados, trazabilidad, consideraciones de seguridad/privacidad/compliance y 10 ADRs |

---

## 17. Anexos

- **Anexo A:** Diagrama UML en PlantUML (source code)
- **Anexo B:** Matriz de Actores vs. Casos de Uso (CSV)
- **Anexo C:** Glosario de Términos UML
- **Anexo D:** Referencia UML 2.5 (https://www.omg.org/spec/UML/)
- **Anexo E:** Use Case Model de Cockburn (https://alistair.cockburn.us/)
- **Anexo F:** IEEE 830 Standard (https://en.wikipedia.org/wiki/IEEE_830)
- **Anexo G:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo H:** W3C DID Core Specification (https://www.w3.org/TR/did-core/)
- **Anexo I:** GDPR (https://gdpr.eu/)
- **Anexo J:** ISO 11784/11785 Standard
- **Anexo K:** UELN Standard (WAHO)
- **Anexo L:** SENASA Resolución 211/2019
- **Anexo M:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo N:** Ley 25.326 - Protección de Datos Argentina
- **Anexo O:** WCAG 2.1 Guidelines (https://www.w3.org/TR/WCAG21/)
- **Anexo P:** Lista de Formatos Legacy Soportados
- **Anexo Q:** Templates de Mapeo de Campos Predefinidos
- **Anexo R:** Ejemplos de Transformación Custom
- **Anexo S:** Procedimiento de Resolución Asistida
- **Anexo T:** Procedimiento de Rollback Transaccional
- **Anexo U:** Procedimiento de Recuperación ante Fallos
- **Anexo V:** Procedimiento de Notificación Diferida
- **Anexo W:** Procedimiento de Dry-Run
- **Anexo X:** Procedimiento de Importación Incremental
- **Anexo Y:** Procedimiento de Validación de Datos Legacy
- **Anexo Z:** Procedimiento de Auditoría de Importación

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción para la migración legacy en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-07. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Data Architects, Tech Leads, Legal Counsel y auditores.</i>
</div>