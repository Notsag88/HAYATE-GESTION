# 01_Requirements_Specification — Especificación de Requisitos del Caso de Uso UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Tech Leads, Data Architects, QA Leads, Security Engineers, DPO, Legal Counsel, Compliance Officers y auditores de calidad  
> **Estándar de Referencia:** IEEE 830 / ISO/IEC/IEEE 29148 (Software Requirements Specification), ISO/IEC 25010 (Quality Models), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción](#1-introducción)
- [2. Visión General del Caso de Uso](#2-visión-general-del-caso-de-uso)
- [3. Actores y Contexto](#3-actores-y-contexto)
- [4. Precondiciones y Postcondiciones](#4-precondiciones-y-postcondiciones)
- [5. Flujos del Caso de Uso](#5-flujos-del-caso-de-uso)
- [6. Requisitos Funcionales (RF)](#6-requisitos-funcionales-rf)
- [7. Requisitos No Funcionales (RNF)](#7-requisitos-no-funcionales-rnf)
- [8. Requisitos de Datos](#8-requisitos-de-datos)
- [9. Requisitos de Integración](#9-requisitos-de-integración)
- [10. Requisitos de UI/UX](#10-requisitos-de-uiux)
- [11. Requisitos de Seguridad](#11-requisitos-de-seguridad)
- [12. Requisitos de Privacidad](#12-requisitos-de-privacidad)
- [13. Requisitos de Compliance](#13-requisitos-de-compliance)
- [14. Restricciones y Supuestos](#14-restricciones-y-supuestos)
- [15. Dependencias](#15-dependencias)
- [16. Criterios de Aceptación (Alto Nivel)](#16-criterios-de-aceptación-alto-nivel)
- [17. Out of Scope](#17-out-of-scope)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del UC](#19-adrs-del-uc)
- [20. Riesgos Específicos del UC](#20-riesgos-específicos-del-uc)
- [21. Estimación de Esfuerzo](#21-estimación-de-esfuerzo)
- [22. Referencias Cruzadas](#22-referencias-cruzadas)
- [23. Historial de Cambios](#23-historial-de-cambios)
- [24. Anexos](#24-anexos)

---

## 1. Introducción

### 1.1. Propósito del Documento

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-07: Importación Masiva de Equinos Legacy**. Es el contrato formal entre negocio, desarrollo, QA, seguridad, legal y compliance para la implementación de este UC, que constituye el **puente de migración** entre sistemas legacy y el ecosistema HAYATE.

A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD, UMA-05: detección de duplicados, UMA-06: registro de nacimiento), este UC se enfoca en la **importación masiva de datos legacy** con particularidades críticas:

- **Importación masiva** de miles de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Validación masiva** con detección de errores y advertencias
- **Transformación de datos** legacy al nuevo esquema HAYATE
- **Detección de duplicados** durante la importación (integración con UMA-05)
- **Asignación automática** de identificadores (UELN, DID provisionales)
- **Mapeo de campos** configurable por el usuario
- **Procesamiento asíncrono** para grandes volúmenes
- **Progreso en tiempo real** con dashboard interactivo
- **Rollback transaccional** en caso de errores críticos
- **Logs detallados** de importación con trazabilidad completa
- **Reportes estadísticos** post-importación
- **Integración con UMA-04** para creación de identificadores
- **Integración con UMA-03** para regularización posterior
- **Manejo de datos inconsistentes** con resolución asistida
- **Audit trail completo** de la importación
- **Sellado PQC + LTV** de la operación de importación
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Alcance del Documento

Este documento cubre:

- ✅ Todos los **requisitos funcionales** (RF) del UC con IDs únicos
- ✅ Todos los **requisitos no funcionales** (RNF) con targets numéricos
- ✅ Requisitos de **datos, integración, UI/UX, seguridad, privacidad y compliance**
- ✅ **Precondiciones, postcondiciones** y flujos principales/alternativos/excepciones
- ✅ **Criterios de aceptación** de alto nivel
- ✅ **Trazabilidad** hacia requisitos de negocio, APIs, eventos, tests y compliance
- ✅ **ADRs** específicos del UC
- ✅ **Riesgos** específicos del UC
- ✅ **Estimación de esfuerzo** para planning

### 1.3. Audiencia Objetivo

| Audiencia | Uso del Documento |
|-----------|-------------------|
| **Product Owner** | Validar alcance, priorizar, aceptar entrega |
| **Tech Lead / Arquitecto** | Diseñar implementación, evaluar viabilidad |
| **Data Architects** | Diseñar migración de datos, mapeo de campos |
| **Desarrolladores Backend/Frontend** | Implementar funcionalidad |
| **QA Lead / Test Engineers** | Diseñar suites de test, validar aceptación |
| **Security Engineer** | Validar requisitos de seguridad |
| **DPO** | Validar requisitos de privacidad |
| **Legal Counsel** | Validar compliance regulatorio |
| **UX Designer** | Validar requisitos de interfaz |
| **Auditores** | Verificar trazabilidad y cumplimiento |

### 1.4. Convenciones del Documento

| Convención | Significado |
|------------|-------------|
| **RF-UMA-07-XXX** | Requisito Funcional del UC UMA-07 |
| **RNF-UMA-07-XXX** | Requisito No Funcional del UC UMA-07 |
| **RD-UMA-07-XXX** | Requisito de Datos del UC UMA-07 |
| **RI-UMA-07-XXX** | Requisito de Integración del UC UMA-07 |
| **RUI-UMA-07-XXX** | Requisito de UI/UX del UC UMA-07 |
| **RS-UMA-07-XXX** | Requisito de Seguridad del UC UMA-07 |
| **RP-UMA-07-XXX** | Requisito de Privacidad del UC UMA-07 |
| **RC-UMA-07-XXX** | Requisito de Compliance del UC UMA-07 |
| **🔴 / 🟠 / 🟡 / 🟢** | Prioridad: Crítica / Alta / Media / Baja |
| **MUST / SHOULD / MAY** | Obligatoriedad (RFC 2119) |

### 1.5. Definiciones y Acrónimos

| Término | Definición |
|---------|-----------|
| **UC** | Use Case (Caso de Uso) |
| **RF / RNF** | Requisito Funcional / No Funcional |
| **DID** | Decentralized Identifier (W3C) |
| **PQC** | Post-Quantum Cryptography |
| **ZKP** | Zero-Knowledge Proof |
| **LTV** | Long-Term Validation (RFC 3126) |
| **UELN** | Universal Equine Life Number |
| **ETL** | Extract, Transform, Load |
| **Bulk Import** | Importación masiva de datos |
| **Rollback** | Reversión de transacción |
| **Dry-Run** | Ejecución de prueba sin persistir cambios |
| **Data Mapping** | Mapeo de campos entre formatos |
| **Validation Pipeline** | Pipeline de validación de datos |
| **Migration Job** | Trabajo de migración asíncrono |
| **Import Batch** | Lote de importación |
| **Legacy System** | Sistema antiguo a migrar |
| **SLA / SLO / SLI** | Service Level Agreement / Objective / Indicator |
| **TTL** | Time To Live |
| **p50 / p95 / p99** | Percentiles de latencia |
| **MUST / SHOULD / MAY** | Obligatoriedad según RFC 2119 |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-07: Importación Masiva de Equinos Legacy** es el **puente de migración** del ecosistema HAYATE. Su propósito es **importar masivamente** datos de equinos desde sistemas legacy (hojas de cálculo, bases de datos antiguas, sistemas propietarios) al nuevo sistema HAYATE, transformándolos al nuevo esquema y validándolos contra las reglas de negocio del EPIC 01.

El UC es responsable de:

1. **Aceptación de archivos** en múltiples formatos (CSV, Excel, JSON, XML, legacy)
2. **Parsing y validación** masiva de datos importados
3. **Transformación de datos** del formato legacy al esquema HAYATE
4. **Mapeo de campos** configurable por el usuario
5. **Detección de duplicados** durante la importación (integración con UMA-05)
6. **Asignación automática** de identificadores (UELN, DID provisionales)
7. **Procesamiento asíncrono** para grandes volúmenes (miles/millones de registros)
8. **Progreso en tiempo real** con dashboard interactivo
9. **Rollback transaccional** en caso de errores críticos
10. **Logs detallados** de importación con trazabilidad completa
11. **Reportes estadísticos** post-importación
12. **Integración con UMA-04** para creación de identificadores
13. **Integración con UMA-03** para regularización posterior
14. **Manejo de datos inconsistentes** con resolución asistida
15. **Audit trail completo** de la importación
16. **Sellado PQC + LTV** de la operación de importación
17. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA, Ley 14.346
18. **Emitir eventos de dominio** para trazabilidad (`ImportacionIniciada`, `ImportacionCompletada`, `ImportacionFallida`, `DuplicadoDetectado`, `IdentificadorAsignado`)
19. **Sellar cambios** con firma PQC + LTV en KIZUSHI
20. **Notificar a stakeholders** sobre el resultado de la importación

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Migración sin dolor desde sistemas legacy a HAYATE |
| **Para el Equino** | Preservación de historial completo desde sistemas antiguos |
| **Para el Propietario** | Continuidad de datos sin pérdida de información |
| **Para el Regulador** | Cumplimiento de Ley 14.346 (trazabilidad histórica) |
| **Para HAYATE** | Base de datos completa desde el día 1 |
| **Para el Equipo** | Reducción de trabajo manual de migración |

### 2.3. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Secondary (migración de datos) |
| **Complejidad** | Muy Alta (multi-formato + transformación + validación masiva) |
| **Frecuencia de uso** | Baja (una o pocas veces por santuario) |
| **Prioridad MVP** | 🟡 Media (Fase 2) |
| **Fase** | Fase 2: Core (Sprint 8-9) |
| **Actor principal** | Data Migration Specialist / Administrador |
| **Actores secundarios** | KIZUSHI, SHUGO, NOTIFY, UMA-03, UMA-04, UMA-05, SENASA, Stud Books |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Propósito** | Crear ID | Crear NN | Regularizar | Gestionar IDs | Detectar duplicados | Registrar nacimiento | **Importar masivamente** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | Create + Validate + Certify | **Bulk Import + Transform + Validate** |
| **Volumen** | 1 registro | 1 registro | 1 registro | 1 registro | 1 registro | 1 registro | **Miles/millones** |
| **Multi-formato** | No | No | No | No | No | No | **Sí (CSV, Excel, JSON, XML, legacy)** |
| **Procesamiento asíncrono** | No | No | No | No | No | No | **Sí** |
| **Transformación de datos** | No | No | No | No | No | No | **Sí (legacy → HAYATE)** |
| **Mapeo de campos** | No | No | No | No | No | No | **Sí (configurable)** |
| **Rollback** | No | No | No | Sí | Sí | Sí | **Sí (transaccional)** |
| **Progreso en tiempo real** | No | No | No | No | No | No | **Sí** |
| **Logs detallados** | Básico | Básico | Exhaustivo | Exhaustivo | Exhaustivo | Exhaustivo | **Exhaustivo + estadísticas** |
| **Integración UMA-05** | No | No | No | Sí | — | Sí | **Sí (detección duplicados en bulk)** |
| **Integración UMA-04** | No | No | No | — | No | No | **Sí (creación IDs en bulk)** |
| **Integración UMA-03** | No | No | — | No | No | No | **Sí (regularización posterior)** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | Alta | Muy Alta | Alta | **Muy Alta** |

### 2.5. Resumen Visual del UC

```plantuml
@startuml UC07_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Visión General — UMA-07: Importación Masiva de Equinos Legacy (疾風)

actor "Data Migration\nSpecialist" as DMS
actor "Administrador" as Admin

rectangle "Sistema HAYATE\n(UMA-07 Engine)" as System {
    usecase "Aceptar Archivos\nMulti-formato" as UC1
    usecase "Parsing y Validación\nMasiva" as UC2
    usecase "Transformación de\nDatos Legacy" as UC3
    usecase "Mapeo de Campos\nConfigurable" as UC4
    usecase "Detección de Duplicados\n(UMA-05)" as UC5
    usecase "Asignación Automática\nde IDs" as UC6
    usecase "Procesamiento\nAsíncrono" as UC7
    usecase "Progreso en\nTiempo Real" as UC8
    usecase "Rollback\nTransaccional" as UC9
    usecase "Logs Detallados" as UC10
    usecase "Reportes\nEstadísticos" as UC11
    usecase "Integración con\nUMA-04/03/05" as UC12
    usecase "Manejo de Datos\nInconsistentes" as UC13
    usecase "Audit Trail\nCompleto" as UC14
    usecase "Sellado PQC + LTV" as UC15
}

actor "KIZUSHI" as KIZUSHI
actor "SHUGO" as SHUGO
actor "NOTIFY" as NOTIFY
actor "UMA-03" as UMA03
actor "UMA-04" as UMA04
actor "UMA-05" as UMA05
actor "SENASA" as SENASA
actor "Stud Books" as StudBooks

DMS --> UC1 : "Sube archivos legacy"
DMS --> UC4 : "Configura mapeo"
Admin --> UC8 : "Monitorea progreso"
Admin --> UC11 : "Consulta reportes"

UC1 --> UC2 : "Parsea"
UC2 --> UC3 : "Transforma"
UC3 --> UC4 : "Mapea"
UC4 --> UC5 : "Detecta duplicados"
UC5 --> UMA05 : "Integración"
UC4 --> UC6 : "Asigna IDs"
UC6 --> UMA04 : "Integración"
UC6 --> UC7 : "Procesa async"
UC7 --> UC8 : "Reporta progreso"
UC7 --> UC9 : "Rollback si falla"
UC7 --> UC10 : "Loguea"
UC10 --> UC11 : "Genera reportes"
UC7 --> UC12 : "Integra con UCs"
UC12 --> UMA03 : "Regularización"
UC12 --> UMA04 : "Creación IDs"
UC12 --> UMA05 : "Detección duplicados"
UC7 --> UC13 : "Maneja inconsistencias"
UC13 --> UC10 : "Loguea"
UC7 --> UC14 : "Audit trail"
UC14 --> UC15 : "Sella"
UC15 --> KIZUSHI : "WORM storage"
UC7 --> NOTIFY : "Notifica"

note right of UC7
  **Procesamiento Asíncrono:**
  - Miles/millones de registros
  - Dashboard en tiempo real
  - Rollback transaccional
  - Logs detallados
end note

note right of UC5
  **Detección de Duplicados:**
  - Integración con UMA-05
  - Validación en bulk
  - Resolución asistida
end note

note right of UC15
  **Sellado PQC + LTV:**
  - Validez legal 20+ años
  - Firma Ed25519 + ML-DSA-65
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Data Migration Specialist** | Responsable de la migración de datos legacy | OAuth 2.0 + MFA | `uma:importacion:execute`, `uma:importacion:read`, `uma:importacion:rollback` |
| **Administrador** | Supervisor que monitorea y aprueba importaciones | OAuth 2.0 + MFA | `uma:importacion:approve`, `uma:importacion:read`, `uma:importacion:report` |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **KIZUSHI** | Motor interno | Sellado de eventos con PQC + LTV, audit trail | Por cada importación |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **NOTIFY** | Motor interno | Notificaciones a stakeholders | Por importación |
| **UMA-03** | UC interno | Regularización posterior de equinos importados | Por importación |
| **UMA-04** | UC interno | Creación de identificadores para equinos importados | Por importación |
| **UMA-05** | UC interno | Detección de duplicados durante importación | Por importación |
| **SENASA** | Sistema externo | Notificación de importación masiva | Por importación |
| **Stud Books** | Sistema externo | Notificación de importación masiva | Por importación |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Web (desktop) para configuración y monitoreo |
| **Conectividad** | Online obligatorio (procesamiento asíncrono con backend) |
| **Ubicación** | Oficina de migración de datos |
| **Horario** | 24/7 para procesamiento, horario laboral para configuración |
| **Idioma** | es-AR (primario), en-US, pt-BR (Fase 2) |
| **Volumen esperado** | ~50,000 equinos/santuario en Fase 2, ~500,000 en Fase 3 |
| **Tamaño de archivos** | 1MB a 10GB por archivo |
| **Formatos soportados** | CSV, Excel (.xlsx, .xls), JSON, XML, archivos legacy propietarios |
| **Tasa de éxito esperada** | ~95% de registros importados sin intervención manual |
| **Tasa de duplicados** | ~5-10% de registros detectados como duplicados |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene permisos adecuados | OPA policy evaluation |
| **PRE-03** | El archivo está en formato soportado | File type validation |
| **PRE-04** | El archivo no excede tamaño máximo (10GB) | File size validation |
| **PRE-05** | El mapeo de campos está configurado | Mapping configuration check |
| **PRE-06** | El sistema KIZUSHI está disponible | Health check |
| **PRE-07** | UMA-03, UMA-04, UMA-05 están operativos | Integration health check |
| **PRE-08** | SENASA API está disponible | Integration health check |
| **PRE-09** | Stud Books API está disponible | Integration health check |
| **PRE-10** | Hay espacio suficiente en BD para la importación | Storage capacity check |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | Los equinos están importados en el sistema | Database check |
| **POST-02** | Los identificadores están asignados | Database check |
| **POST-03** | La genealogía está preservada | Database check |
| **POST-04** | Los duplicados están resueltos | UMA-05 validation |
| **POST-05** | El audit trail está completo | KIZUSHI WORM check |
| **POST-06** | Los eventos de dominio fueron emitidos y sellados | Kafka + KIZUSHI check |
| **POST-07** | Los organismos regulatorios fueron notificados | Notification log |
| **POST-08** | El reporte estadístico está disponible | Report check |
| **POST-09** | Los logs detallados están disponibles | Log check |
| **POST-10** | La importación está marcada como completada | Database check |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | Archivo inválido | Rollback + error message |
| **FAIL-02** | Mapeo incorrecto | Rollback + error message |
| **FAIL-03** | KIZUSHI no disponible | Buffer local + retry + DLQ |
| **FAIL-04** | UMA-05 detecta duplicados masivos | Pausa + resolución manual |
| **FAIL-05** | Error de BD durante importación | Rollback completo |
| **FAIL-06** | SENASA API no disponible | Notificación diferida |
| **FAIL-07** | Stud Books API no disponible | Notificación diferida |
| **FAIL-08** | Timeout de procesamiento | Reintento programado |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal: Importación Masiva Completa

**Descripción:** Secuencia ideal para importar masivamente equinos desde un archivo legacy con todos los pasos de validación, transformación, detección de duplicados, asignación de IDs, procesamiento asíncrono y notificaciones.

**Actor Principal:** Data Migration Specialist

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-10 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | DMS | — | Inicia proceso de importación masiva |
| 2 | — | Sistema | Valida autenticación del DMS con SHUGO |
| 3 | — | Sistema | Valida permisos de importación |
| 4 | DMS | — | Sube archivo legacy (CSV/Excel/JSON/XML) |
| 5 | — | Sistema | Valida formato y tamaño del archivo |
| 6 | — | Sistema | Parsea archivo y extrae datos |
| 7 | DMS | — | Configura mapeo de campos (legacy → HAYATE) |
| 8 | — | Sistema | Valida mapeo de campos |
| 9 | — | Sistema | Transforma datos legacy al esquema HAYATE |
| 10 | — | Sistema | Ejecuta validación masiva de datos |
| 11 | — | Sistema | Genera reporte de validación (errores/advertencias) |
| 12 | DMS | — | Revisa reporte de validación |
| 13 | DMS | — | Corrige errores (si aplica) |
| 14 | DMS | — | Aprueba importación |
| 15 | — | Sistema | Crea job de importación asíncrono |
| 16 | — | Sistema | Retorna ID de job al DMS |
| 17 | — | Sistema | Inicia procesamiento asíncrono |
| 18 | — | Sistema | Procesa lote de registros (batch) |
| 19 | — | UMA-05 | Detecta duplicados en cada registro |
| 20 | — | Sistema | Si duplicado detectado → marca para resolución |
| 21 | — | UMA-04 | Asigna identificadores (UELN, DID) |
| 22 | — | Sistema | Crea registro de equino en BD |
| 23 | — | Sistema | Crea entrada en audit trail |
| 24 | — | Sistema | Actualiza progreso en dashboard |
| 25 | Admin | — | Monitorea progreso en tiempo real |
| 26 | — | Sistema | Continúa procesando lotes |
| 27 | — | Sistema | Si error crítico → ejecuta rollback |
| 28 | — | Sistema | Si error no crítico → loguea y continúa |
| 29 | — | Sistema | Al completar todos los lotes: |
| 30 | — | Sistema | Emite evento `ImportacionCompletada` |
| 31 | — | Sistema | Sella evento con PQC + LTV |
| 32 | — | KIZUSHI | Almacena en WORM |
| 33 | — | Sistema | Notifica a SENASA la importación |
| 34 | — | SENASA | Confirma recepción |
| 35 | — | Sistema | Notifica a stud books la importación |
| 36 | — | Stud Books | Confirman recepción |
| 37 | — | Sistema | Notifica al DMS |
| 38 | — | Sistema | Notifica al Admin |
| 39 | — | Sistema | Genera reporte estadístico final |
| 40 | — | Sistema | Retorna HTTP 200 OK con reporte |
| 41 | — | Sistema | Incrementa métricas |
| 42 | — | Sistema | Loguea operación en KIZUSHI audit trail |

**Postcondiciones:** Todas las postcondiciones POST-01 a POST-10 cumplidas.

### 5.2. Flujo Alternativo 1: Importación con Dry-Run (Prueba)

**Condición:** DMS quiere probar la importación sin persistir cambios.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-13 | — | — | (Mismos pasos que flujo principal) |
| 14 | DMS | — | Selecciona modo "Dry-Run" |
| 15 | — | Sistema | Ejecuta validación sin persistir |
| 16 | — | Sistema | Genera reporte de simulación |
| 17 | — | Sistema | Retorna HTTP 200 OK con reporte de simulación |

**Postcondiciones:** Ningún dato persistido, solo reporte de simulación.

### 5.3. Flujo Alternativo 2: Importación Parcial con Resolución Manual

**Condición:** Se detectan duplicados que requieren resolución manual.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-28 | — | — | (Mismos pasos que flujo principal) |
| 29 | — | Sistema | Detecta duplicados que requieren resolución |
| 30 | — | Sistema | Pausa importación |
| 31 | — | Sistema | Genera lista de duplicados pendientes |
| 32 | DMS | — | Revisa lista de duplicados |
| 33 | DMS | — | Resuelve duplicados manualmente |
| 34 | DMS | — | Aprueba continuar importación |
| 35 | — | Sistema | Retoma procesamiento |
| 36-42 | — | — | (Continúa con flujo principal) |

**Postcondiciones:** Importación completada con resolución manual de duplicados.

### 5.4. Flujo Alternativo 3: Rollback Completo

**Condición:** Error crítico durante importación requiere rollback.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-26 | — | — | (Mismos pasos que flujo principal) |
| 27 | — | Sistema | Detecta error crítico |
| 28 | — | Sistema | Ejecuta rollback completo |
| 29 | — | Sistema | Revierte todos los cambios |
| 30 | — | Sistema | Loguea rollback en audit trail |
| 31 | — | Sistema | Notifica al DMS del rollback |
| 32 | — | Sistema | Retorna HTTP 500 con detalles del error |

**Postcondiciones:** Sistema en estado original, sin cambios persistidos.

### 5.5. Flujo Alternativo 4: Importación Incremental

**Condición:** DMS quiere importar solo registros nuevos (no existentes).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-13 | — | — | (Mismos pasos que flujo principal) |
| 14 | DMS | — | Selecciona modo "Incremental" |
| 15 | — | Sistema | Filtra registros ya existentes |
| 16 | — | Sistema | Importa solo registros nuevos |
| 17-42 | — | — | (Continúa con flujo principal) |

**Postcondiciones:** Solo registros nuevos importados.

### 5.6. Flujo Alternativo 5: Importación con Transformación Custom

**Condición:** DMS necesita transformación custom de datos legacy.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-7 | — | — | (Mismos pasos que flujo principal) |
| 8 | DMS | — | Configura transformación custom |
| 9 | — | Sistema | Aplica transformación custom |
| 10-42 | — | — | (Continúa con flujo principal) |

**Postcondiciones:** Datos transformados con lógica custom.

### 5.7. Flujos de Excepción

#### 5.7.1. Excepción 1: Archivo Inválido

**Condición:** Archivo no está en formato soportado o está corrupto.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-4 | — | — | (Mismos pasos que flujo principal) |
| 5 | — | Sistema | Detecta archivo inválido |
| 6 | — | Sistema | Retorna HTTP 400 Bad Request |
| 7 | — | Sistema | Mensaje: "Formato de archivo no soportado" |
| 8 | — | Sistema | Loguea intento en KIZUSHI |

**Postcondiciones:** Ninguna postcondición de éxito cumplida.

#### 5.7.2. Excepción 2: Mapeo Incorrecto

**Condición:** Mapeo de campos no es válido.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-7 | — | — | (Mismos pasos que flujo principal) |
| 8 | — | Sistema | Detecta mapeo inválido |
| 9 | — | Sistema | Retorna HTTP 400 Bad Request |
| 10 | — | Sistema | Mensaje: "Mapeo de campos incorrecto" |
| 11 | — | Sistema | Loguea intento en KIZUSHI |

**Postcondiciones:** Ninguna postcondición de éxito cumplida.

#### 5.7.3. Excepción 3: KIZUSHI no Disponible

**Condición:** KIZUSHI no responde o retorna error.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-30 | — | — | (Mismos pasos que flujo principal) |
| 31 | — | Sistema | Intenta sellar evento |
| 32 | — | KIZUSHI | Timeout o error |
| 33 | — | Sistema | Bufferiza evento localmente |
| 34 | — | Sistema | Retry con exponential backoff (3 intentos) |
| 35 | — | Sistema | Si todos los retries fallan → envía a DLQ |
| 36 | — | Sistema | Alerta a SRE team |
| 37 | — | Sistema | Retorna HTTP 202 Accepted (evento pendiente) |

**Postcondiciones:** POST-01 a POST-04 cumplidas, POST-05 (pendiente).

#### 5.7.4. Excepción 4: UMA-05 Detecta Duplicados Masivos

**Condición:** UMA-05 detecta > 50% de duplicados.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-18 | — | — | (Mismos pasos que flujo principal) |
| 19 | — | UMA-05 | Detecta > 50% de duplicados |
| 20 | — | Sistema | Pausa importación |
| 21 | — | Sistema | Notifica al DMS |
| 22 | — | Sistema | Retorna HTTP 409 con lista de duplicados |
| 23 | DMS | — | Revisa lista de duplicados |
| 24 | DMS | — | Decide: continuar, cancelar o resolver |

**Postcondiciones:** Importación pausada, requiere intervención manual.

#### 5.7.5. Excepción 5: Error de BD Durante Importación

**Condición:** PostgreSQL falla durante importación.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-21 | — | — | (Mismos pasos que flujo principal) |
| 22 | — | Sistema | Intenta persistir registro |
| 23 | — | PostgreSQL | Retorna error |
| 24 | — | Sistema | Ejecuta rollback completo |
| 25 | — | Sistema | Retorna HTTP 500 Internal Server Error |
| 26 | — | Sistema | Alerta a SRE team |
| 27 | — | Sistema | Loguea error en KIZUSHI |

**Postcondiciones:** Sistema en estado original, sin cambios persistidos.

#### 5.7.6. Excepción 6: SENASA no Disponible

**Condición:** SENASA API no responde.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-32 | — | — | (Mismos pasos que flujo principal) |
| 33 | — | Sistema | Intenta notificar a SENASA |
| 34 | — | SENASA | Timeout o error |
| 35 | — | Sistema | Circuit breaker se abre |
| 36 | — | Sistema | Activa fallback a notificación diferida |
| 37 | — | Sistema | Crea job para reintentar notificación |
| 38-42 | — | — | (Continúa con flujo principal) |

**Postcondiciones:** POST-01 a POST-09 cumplidas, POST-07 (pendiente).

#### 5.7.7. Excepción 7: Stud Books no Disponible

**Condición:** Stud Books API no responde.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-34 | — | — | (Mismos pasos que flujo principal) |
| 35 | — | Sistema | Intenta notificar a stud books |
| 36 | — | Stud Books | Timeout o error |
| 37 | — | Sistema | Circuit breaker se abre |
| 38 | — | Sistema | Activa fallback a notificación diferida |
| 39 | — | Sistema | Crea job para reintentar notificación |
| 40-42 | — | — | (Continúa con flujo principal) |

**Postcondiciones:** POST-01 a POST-06, POST-08 a POST-10 cumplidas, POST-07 (pendiente).

#### 5.7.8. Excepción 8: Timeout de Procesamiento

**Condición:** Procesamiento excede tiempo máximo.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-17 | — | — | (Mismos pasos que flujo principal) |
| 18 | — | Sistema | Timeout detectado |
| 19 | — | Sistema | Pausa procesamiento |
| 20 | — | Sistema | Guarda estado actual |
| 21 | — | Sistema | Notifica al DMS |
| 22 | — | Sistema | Programa reintento |
| 23 | DMS | — | Decide: reanudar, cancelar o ajustar |

**Postcondiciones:** Procesamiento pausado, estado preservado.

#### 5.7.9. Excepción 9: UMA-03 no Disponible

**Condición:** UMA-03 no responde para regularización posterior.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-38 | — | — | (Mismos pasos que flujo principal) |
| 39 | — | Sistema | Intenta integrar con UMA-03 |
| 40 | — | UMA-03 | Timeout o error |
| 41 | — | Sistema | Bufferiza solicitud de regularización |
| 42 | — | Sistema | Crea job para reintentar |
| 43 | — | Sistema | Continúa con flujo normal (regularización pendiente) |

**Postcondiciones:** Importación completada, regularización pendiente.

#### 5.7.10. Excepción 10: UMA-04 no Disponible

**Condición:** UMA-04 no responde para asignación de IDs.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-20 | — | — | (Mismos pasos que flujo principal) |
| 21 | — | Sistema | Intenta integrar con UMA-04 |
| 22 | — | UMA-04 | Timeout o error |
| 23 | — | Sistema | Asigna IDs localmente (fallback) |
| 24 | — | Sistema | Marca para sincronización posterior con UMA-04 |
| 25-42 | — | — | (Continúa con flujo principal) |

**Postcondiciones:** Importación completada, sincronización con UMA-04 pendiente.

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Aceptación de Archivos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-001** | Aceptar archivos CSV | El sistema DEBE aceptar archivos CSV | 🔴 MUST | BR-UMA-154 | Integration test |
| **RF-UMA-07-002** | Aceptar archivos Excel | El sistema DEBE aceptar archivos Excel (.xlsx, .xls) | 🔴 MUST | BR-UMA-155 | Integration test |
| **RF-UMA-07-003** | Aceptar archivos JSON | El sistema DEBE aceptar archivos JSON | 🔴 MUST | BR-UMA-156 | Integration test |
| **RF-UMA-07-004** | Aceptar archivos XML | El sistema DEBE aceptar archivos XML | 🟠 SHOULD | BR-UMA-157 | Integration test |
| **RF-UMA-07-005** | Aceptar archivos legacy propietarios | El sistema DEBE aceptar archivos legacy propietarios | 🟡 MAY | BR-UMA-158 | Integration test |
| **RF-UMA-07-006** | Validar formato de archivo | El sistema DEBE validar el formato del archivo | 🔴 MUST | BR-UMA-159 | Unit test |
| **RF-UMA-07-007** | Validar tamaño de archivo | El sistema DEBE validar el tamaño (máx 10GB) | 🔴 MUST | BR-UMA-160 | Unit test |
| **RF-UMA-07-008** | Validar integridad de archivo | El sistema DEBE validar la integridad (checksum) | 🔴 MUST | BR-UMA-161 | Unit test |

### 6.2. Grupo: Parsing y Validación

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-009** | Parsear archivo | El sistema DEBE parsear el archivo y extraer datos | 🔴 MUST | BR-UMA-162 | Integration test |
| **RF-UMA-07-010** | Validar estructura de datos | El sistema DEBE validar la estructura de los datos | 🔴 MUST | BR-UMA-163 | Unit test |
| **RF-UMA-07-011** | Validar tipos de datos | El sistema DEBE validar los tipos de datos | 🔴 MUST | BR-UMA-164 | Unit test |
| **RF-UMA-07-012** | Validar rangos de datos | El sistema DEBE validar los rangos de datos | 🔴 MUST | BR-UMA-165 | Unit test |
| **RF-UMA-07-013** | Validar unicidad de datos | El sistema DEBE validar la unicidad de datos críticos | 🔴 MUST | BR-UMA-166 | Unit test |
| **RF-UMA-07-014** | Generar reporte de validación | El sistema DEBE generar un reporte de validación | 🔴 MUST | BR-UMA-167 | Integration test |
| **RF-UMA-07-015** | Incluir errores en reporte | El reporte DEBE incluir errores críticos | 🔴 MUST | BR-UMA-168 | Unit test |
| **RF-UMA-07-016** | Incluir advertencias en reporte | El reporte DEBE incluir advertencias | 🟠 SHOULD | BR-UMA-169 | Unit test |

### 6.3. Grupo: Transformación de Datos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-017** | Transformar datos legacy | El sistema DEBE transformar datos legacy al esquema HAYATE | 🔴 MUST | BR-UMA-170 | Integration test |
| **RF-UMA-07-018** | Mapear campos | El sistema DEBE mapear campos legacy a campos HAYATE | 🔴 MUST | BR-UMA-171 | Integration test |
| **RF-UMA-07-019** | Mapeo configurable | El mapeo DEBE ser configurable por el usuario | 🔴 MUST | BR-UMA-172 | Integration test |
| **RF-UMA-07-020** | Transformación custom | El sistema DEBE soportar transformación custom | 🟠 SHOULD | BR-UMA-173 | Integration test |
| **RF-UMA-07-021** | Preservar datos originales | El sistema DEBE preservar los datos originales | 🔴 MUST | BR-UMA-174 | Integration test |
| **RF-UMA-07-022** | Transformar fechas | El sistema DEBE transformar formatos de fecha | 🔴 MUST | BR-UMA-175 | Unit test |
| **RF-UMA-07-023** | Transformar identificadores | El sistema DEBE transformar formatos de identificadores | 🔴 MUST | BR-UMA-176 | Unit test |
| **RF-UMA-07-024** | Transformar genealogía | El sistema DEBE transformar datos genealógicos | 🔴 MUST | BR-UMA-177 | Integration test |

### 6.4. Grupo: Detección de Duplicados

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-025** | Integración con UMA-05 | El sistema DEBE integrarse con UMA-05 para detección | 🔴 MUST | BR-UMA-178 | Integration test |
| **RF-UMA-07-026** | Detección en bulk | El sistema DEBE detectar duplicados en bulk | 🔴 MUST | BR-UMA-179 | Performance test |
| **RF-UMA-07-027** | Detección de duplicados exactos | El sistema DEBE detectar duplicados exactos | 🔴 MUST | BR-UMA-180 | Integration test |
| **RF-UMA-07-028** | Detección de duplicados probables | El sistema DEBE detectar duplicados probables | 🟠 SHOULD | BR-UMA-181 | Integration test |
| **RF-UMA-07-029** | Marcar duplicados | El sistema DEBE marcar registros duplicados | 🔴 MUST | BR-UMA-182 | Unit test |
| **RF-UMA-07-030** | Resolución asistida | El sistema DEBE ofrecer resolución asistida | 🟠 SHOULD | BR-UMA-183 | Integration test |
| **RF-UMA-07-031** | Pausar importación si > 50% duplicados | Si > 50% son duplicados, el sistema DEBE pausar | 🔴 MUST | BR-UMA-184 | Integration test |

### 6.5. Grupo: Asignación de Identificadores

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-032** | Integración con UMA-04 | El sistema DEBE integrarse con UMA-04 para IDs | 🔴 MUST | BR-UMA-185 | Integration test |
| **RF-UMA-07-033** | Asignación en bulk | El sistema DEBE asignar IDs en bulk | 🔴 MUST | BR-UMA-186 | Performance test |
| **RF-UMA-07-034** | Asignar UELN | El sistema DEBE asignar UELN a cada equino | 🔴 MUST | BR-UMA-187 | Unit test |
| **RF-UMA-07-035** | Asignar DID provisional | El sistema DEBE asignar DID provisional | 🔴 MUST | BR-UMA-188 | Unit test |
| **RF-UMA-07-036** | Asignar código de caso | El sistema DEBE asignar código de caso | 🔴 MUST | BR-UMA-189 | Unit test |
| **RF-UMA-07-037** | Unicidad de IDs | Los IDs asignados DEBEN ser únicos | 🔴 MUST | BR-UMA-190 | Integration test |
| **RF-UMA-07-038** | Fallback a asignación local | Si UMA-04 falla, asignar IDs localmente | 🟠 SHOULD | BR-UMA-191 | Integration test |

### 6.6. Grupo: Procesamiento Asíncrono

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-039** | Procesamiento asíncrono | El sistema DEBE procesar asíncronamente | 🔴 MUST | BR-UMA-192 | Integration test |
| **RF-UMA-07-040** | Procesamiento por lotes | El sistema DEBE procesar por lotes (batch) | 🔴 MUST | BR-UMA-193 | Performance test |
| **RF-UMA-07-041** | Tamaño de lote configurable | El tamaño de lote DEBE ser configurable | 🟠 SHOULD | BR-UMA-194 | Integration test |
| **RF-UMA-07-042** | Progreso en tiempo real | El sistema DEBE mostrar progreso en tiempo real | 🔴 MUST | BR-UMA-195 | Integration test |
| **RF-UMA-07-043** | Dashboard interactivo | El sistema DEBE ofrecer dashboard interactivo | 🔴 MUST | BR-UMA-196 | UX test |
| **RF-UMA-07-044** | Pausar importación | El sistema DEBE permitir pausar importación | 🟠 SHOULD | BR-UMA-197 | Integration test |
| **RF-UMA-07-045** | Reanudar importación | El sistema DEBE permitir reanudar importación | 🟠 SHOULD | BR-UMA-198 | Integration test |
| **RF-UMA-07-046** | Cancelar importación | El sistema DEBE permitir cancelar importación | 🔴 MUST | BR-UMA-199 | Integration test |

### 6.7. Grupo: Rollback Transaccional

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-047** | Rollback en errores críticos | El sistema DEBE ejecutar rollback en errores críticos | 🔴 MUST | BR-UMA-200 | Integration test |
| **RF-UMA-07-048** | Rollback transaccional | El rollback DEBE ser transaccional (ACID) | 🔴 MUST | BR-UMA-201 | Integration test |
| **RF-UMA-07-049** | Rollback completo | El rollback DEBE revertir todos los cambios | 🔴 MUST | BR-UMA-202 | Integration test |
| **RF-UMA-07-050** | Rollback selectivo | El sistema DEBE permitir rollback selectivo | 🟡 MAY | BR-UMA-203 | Integration test |
| **RF-UMA-07-051** | Loguear rollback | El sistema DEBE loguear el rollback | 🔴 MUST | BR-UMA-204 | Integration test |

### 6.8. Grupo: Logs y Reportes

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-052** | Logs detallados | El sistema DEBE generar logs detallados | 🔴 MUST | BR-UMA-205 | Integration test |
| **RF-UMA-07-053** | Logs por registro | El sistema DEBE loguear cada registro procesado | 🔴 MUST | BR-UMA-206 | Integration test |
| **RF-UMA-07-054** | Logs de errores | El sistema DEBE loguear todos los errores | 🔴 MUST | BR-UMA-207 | Integration test |
| **RF-UMA-07-055** | Logs de advertencias | El sistema DEBE loguear advertencias | 🟠 SHOULD | BR-UMA-208 | Integration test |
| **RF-UMA-07-056** | Reporte estadístico | El sistema DEBE generar reporte estadístico | 🔴 MUST | BR-UMA-209 | Integration test |
| **RF-UMA-07-057** | Estadísticas de importación | El reporte DEBE incluir estadísticas de importación | 🔴 MUST | BR-UMA-210 | Unit test |
| **RF-UMA-07-058** | Estadísticas de duplicados | El reporte DEBE incluir estadísticas de duplicados | 🔴 MUST | BR-UMA-211 | Unit test |
| **RF-UMA-07-059** | Estadísticas de errores | El reporte DEBE incluir estadísticas de errores | 🔴 MUST | BR-UMA-212 | Unit test |
| **RF-UMA-07-060** | Exportar reporte | El sistema DEBE permitir exportar el reporte | 🟠 SHOULD | BR-UMA-213 | Integration test |

### 6.9. Grupo: Integración con Otros UCs

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-061** | Integración con UMA-03 | El sistema DEBE integrarse con UMA-03 | 🔴 MUST | BR-UMA-214 | Integration test |
| **RF-UMA-07-062** | Regularización posterior | El sistema DEBE permitir regularización posterior | 🟠 SHOULD | BR-UMA-215 | Integration test |
| **RF-UMA-07-063** | Integración con UMA-04 | El sistema DEBE integrarse con UMA-04 | 🔴 MUST | BR-UMA-216 | Integration test |
| **RF-UMA-07-064** | Creación de IDs | El sistema DEBE crear IDs vía UMA-04 | 🔴 MUST | BR-UMA-217 | Integration test |
| **RF-UMA-07-065** | Integración con UMA-05 | El sistema DEBE integrarse con UMA-05 | 🔴 MUST | BR-UMA-218 | Integration test |
| **RF-UMA-07-066** | Detección de duplicados | El sistema DEBE detectar duplicados vía UMA-05 | 🔴 MUST | BR-UMA-219 | Integration test |

### 6.10. Grupo: Audit Trail y Trazabilidad

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-067** | Audit trail de importación | El sistema DEBE mantener audit trail de importación | 🔴 MUST | BR-UMA-220 | Integration test |
| **RF-UMA-07-068** | Audit trail de registros | El sistema DEBE mantener audit trail de cada registro | 🔴 MUST | BR-UMA-221 | Integration test |
| **RF-UMA-07-069** | Audit trail de errores | El sistema DEBE mantener audit trail de errores | 🔴 MUST | BR-UMA-222 | Integration test |
| **RF-UMA-07-070** | Audit trail inmutable | El audit trail DEBE ser inmutable | 🔴 MUST | BR-UMA-223 | Integration test |
| **RF-UMA-07-071** | Consulta de audit trail | El sistema DEBE permitir consulta del audit trail | 🟠 SHOULD | BR-UMA-224 | Integration test |
| **RF-UMA-07-072** | Exportación de audit trail | El sistema DEBE permitir exportación del audit trail | 🟡 MAY | BR-UMA-225 | Integration test |

### 6.11. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-073** | Emitir evento ImportacionIniciada | El sistema DEBE emitir evento al iniciar | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-07-074** | Emitir evento ImportacionCompletada | El sistema DEBE emitir evento al completar | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-07-075** | Emitir evento ImportacionFallida | El sistema DEBE emitir evento al fallar | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-07-076** | Emitir evento DuplicadoDetectado | El sistema DEBE emitir evento por duplicado | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-07-077** | Emitir evento IdentificadorAsignado | El sistema DEBE emitir evento por ID asignado | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-07-078** | Publicar a topic Kafka | Los eventos DEBEN publicarse en `uma.importacion.*` | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-07-079** | Generar idempotency key | El sistema DEBE generar `idempotency_key` único | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-07-080** | Incluir correlation_id | Los eventos DEBEN incluir `correlation_id` | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-07-081** | Emitir eventos asíncronos | La emisión DEBE ser asíncrona | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-07-082** | Retry con exponential backoff | Si la publicación falla, reintentar con backoff | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-07-083** | Enviar a DLQ si falla | Si tras 3 reintentos falla, enviar a DLQ | 🔴 MUST | ADR-EVT-006 | Integration test |

### 6.12. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-07-084** | Retornar HTTP 200 en éxito | En importación exitosa, retornar 200 OK | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-07-085** | Retornar HTTP 202 en aceptación | Al aceptar job, retornar 202 Accepted | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-07-086** | Retornar HTTP 400 en error validación | Si hay error de validación, retornar 400 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-07-087** | Retornar HTTP 403 si sin permiso | Si el actor no tiene permiso, retornar 403 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-07-088** | Retornar HTTP 409 si duplicados masivos | Si > 50% duplicados, retornar 409 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-07-089** | Retornar HTTP 500 si error interno | Si hay error interno, retornar 500 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-07-090** | Incluir job_id en respuesta | La respuesta DEBE incluir `job_id` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-07-091** | Incluir request_id en respuesta | Toda respuesta DEBE incluir `X-Request-Id` | 🔴 MUST | Observability | Integration test |

### 6.13. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| **Aceptación de Archivos** | 8 | 7 |
| **Parsing y Validación** | 8 | 7 |
| **Transformación de Datos** | 8 | 7 |
| **Detección de Duplicados** | 7 | 5 |
| **Asignación de Identificadores** | 7 | 6 |
| **Procesamiento Asíncrono** | 8 | 5 |
| **Rollback Transaccional** | 5 | 4 |
| **Logs y Reportes** | 9 | 7 |
| **Integración con Otros UCs** | 6 | 5 |
| **Audit Trail y Trazabilidad** | 6 | 4 |
| **Emisión de Eventos** | 11 | 7 |
| **Respuesta al Cliente** | 8 | 8 |
| **TOTAL** | **91** | **72** |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-07-001** | Latencia p50 de parsing | < 500ms por MB | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-07-002** | Latencia p95 de parsing | < 1000ms por MB | APM | 🔴 MUST |
| **RNF-UMA-07-003** | Latencia p50 de validación | < 200ms por 1000 registros | APM | 🔴 MUST |
| **RNF-UMA-07-004** | Latencia p95 de validación | < 500ms por 1000 registros | APM | 🟠 SHOULD |
| **RNF-UMA-07-005** | Latencia p50 de transformación | < 300ms por 1000 registros | APM | 🔴 MUST |
| **RNF-UMA-07-006** | Throughput mínimo de importación | > 10,000 registros/minuto | Load test (k6) | 🔴 MUST |
| **RNF-UMA-07-007** | Throughput pico de importación | > 50,000 registros/minuto | Stress test | 🟠 SHOULD |
| **RNF-UMA-07-008** | Latencia p50 de detección duplicados | < 100ms por registro | APM | 🔴 MUST |
| **RNF-UMA-07-009** | Latencia p95 de detección duplicados | < 500ms por registro | APM | 🟠 SHOULD |
| **RNF-UMA-07-010** | Latencia p50 de asignación de IDs | < 50ms por registro | APM | 🔴 MUST |
| **RNF-UMA-07-011** | Latencia p95 de asignación de IDs | < 200ms por registro | APM | 🟠 SHOULD |
| **RNF-UMA-07-012** | Overhead total de importación | < 2000ms por 1000 registros | APM breakdown | 🔴 MUST |

### 7.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-07-013** | Disponibilidad del sistema de importación | 99.9% | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-07-014** | Disponibilidad de UMA-05 | 99.9% | Integration monitoring | 🔴 MUST |
| **RNF-UMA-07-015** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-07-016** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-07-017** | Fallback a asignación local de IDs | Automático en < 5s | Integration test | 🔴 MUST |
| **RNF-UMA-07-018** | Circuit breaker en UMA-05 | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-07-019** | Circuit breaker en UMA-04 | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-07-020** | Graceful degradation | Si UMA-05 falla, continuar sin detección | Chaos testing | 🟠 SHOULD |

### 7.3. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-07-021** | Escalar horizontalmente sin downtime | 1-10 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-07-022** | Soportar 500,000 equinos en producción | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-07-023** | Soportar 1000 importaciones simultáneas | Load test | Load test | 🟠 SHOULD |
| **RNF-UMA-07-024** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-07-025** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-07-026** | Auto-scaling basado en cola de importación > 1000 | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 7.4. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-07-027** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-07-028** | Cifrado en reposo | AES-256-GCM (datos sensibles) | Security scan | 🔴 MUST |
| **RNF-UMA-07-029** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-07-030** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-07-031** | Validación de input | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-07-032** | Rate limiting | 100 importaciones/hora por tenant | Load test | 🔴 MUST |
| **RNF-UMA-07-033** | Audit logging | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-07-034** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-07-035** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-07-036** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |

### 7.5. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|-------------|----------|-----------|
| **RNF-UMA-07-037** | Tiempo de onboarding para nuevo usuario | < 30 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-07-038** | Task completion rate (importación) | > 90% | Usability test | 🔴 MUST |
| **RNF-UMA-07-039** | Time on task (configuración) | < 15 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-07-040** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-07-041** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-07-042** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-07-043** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-07-044** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-07-045** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-07-046** | Feedback visual en cada acción | 100% | UX review | 🔴 MUST |

### 7.6. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-07-047** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-07-048** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-07-049** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-07-050** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-07-051** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-07-052** | Metrics por operación | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-07-053** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-07-054** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |

### 7.7. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-07-055** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-07-056** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-07-057** | Ley 14.346 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-07-058** | ISO 11784/11785 compliance | 100% | SENASA audit | 🔴 MUST |
| **RNF-UMA-07-059** | UELN Standard compliance | 100% | Stud book audit | 🔴 MUST |
| **RNF-UMA-07-060** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-07-061** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-07-062** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-07-063** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-07-064** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-07-065** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |

### 7.8. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| **Performance** | 12 | 7 |
| **Disponibilidad y Resiliencia** | 8 | 6 |
| **Escalabilidad** | 6 | 3 |
| **Seguridad** | 10 | 9 |
| **Usabilidad y Accesibilidad** | 10 | 6 |
| **Mantenibilidad y Observabilidad** | 8 | 5 |
| **Compliance y Auditoría** | 11 | 8 |
| **TOTAL** | **65** | **44** |

---

## 8. Requisitos de Datos

### 8.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Importacion** | Entity principal | Create, Read, Update |
| **ImportacionBatch** | Entity | Create, Read, Update |
| **ImportacionRegistro** | Entity | Create, Read |
| **ImportacionError** | Entity | Create, Read |
| **ImportacionLog** | Entity | Create, Read |
| **ImportacionReporte** | Entity | Create, Read |
| **MapeoCampos** | Entity | Create, Read, Update |
| **TransformacionCustom** | Entity | Create, Read, Update |
| **EquinoImportado** | Entity | Create, Read |
| **ArchivoImportacion** | Value Object | Create |
| **FormatoArchivo** | Value Object | Create |
| **ProgresoImportacion** | Value Object | Create, Read |
| **EstadisticasImportacion** | Value Object | Create, Read |
| **ConfiguracionImportacion** | Value Object | Create, Read, Update |
| **AuditEntry** | Value Object | Create |
| **FirmaHibrida** | Value Object | Create |

### 8.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `archivo_id` | UUID | UUID válido | "550e8400-..." |
| `archivo_nombre` | String | 1-255 chars | "equinos_legacy.csv" |
| `archivo_formato` | Enum | CSV/Excel/JSON/XML/Legacy | "CSV" |
| `archivo_tamano` | Integer | > 0, <= 10GB | 524288000 |
| `archivo_checksum` | String | SHA-256 hash | "abc123..." |
| `mapeo_id` | UUID | UUID válido | "660e8400-..." |
| `configuracion` | JSONB | JSON válido | {...} |
| `actor_did` | DID | DID válido | "did:hayate:dms-789" |
| `tenant_id` | UUID | UUID válido | "tenant-123-uuid" |

### 8.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `transformacion_custom` | JSONB | Si se usa transformación custom |
| `modo_dry_run` | Boolean | Si es prueba |
| `modo_incremental` | Boolean | Si es incremental |
| `tamaño_lote` | Integer | Si se configura tamaño de lote |
| `fecha_inicio` | DateTime | Al iniciar procesamiento |
| `fecha_fin` | DateTime | Al completar procesamiento |
| `registros_procesados` | Integer | Durante procesamiento |
| `registros_exitosos` | Integer | Al completar |
| `registros_fallidos` | Integer | Al completar |
| `registros_duplicados` | Integer | Al completar |

### 8.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-07-001** | Archivo válido | El archivo debe estar en formato soportado | 🔴 MUST |
| **RD-UMA-07-002** | Archivo íntegro | El archivo no debe estar corrupto | 🔴 MUST |
| **RD-UMA-07-003** | Mapeo válido | El mapeo de campos debe ser válido | 🔴 MUST |
| **RD-UMA-07-004** | Configuración válida | La configuración debe ser válida | 🔴 MUST |
| **RD-UMA-07-005** | Tenant isolation | La importación pertenece a un único tenant | 🔴 MUST |
| **RD-UMA-07-006** | Timestamps consistentes | `fecha_inicio <= fecha_fin` | 🔴 MUST |
| **RD-UMA-07-007** | Datos transformados cifrados | Datos sensibles deben cifrarse en reposo | 🔴 MUST |
| **RD-UMA-07-008** | Audit trail firmado | Audit entries deben tener firma PQC | 🔴 MUST |
| **RD-UMA-07-009** | Estadísticas completas | Las estadísticas deben ser completas y precisas | 🔴 MUST |
| **RD-UMA-07-010** | Logs detallados | Los logs deben ser detallados y trazables | 🔴 MUST |

---

## 9. Requisitos de Integración

### 9.1. APIs Consumidas

| API | Sistema | Método | Timeout | Fallback |
|-----|---------|--------|---------|----------|
| **SHUGO KAGI** | Autenticación | OIDC introspection | 500ms | 401 |
| **SHUGO TORII** | RBAC | REST | 500ms | 403 |
| **SHUGO KIZUNA** | ReBAC | GraphQL | 1000ms | 403 |
| **KIZUSHI** | Audit trail + sellado | gRPC | 1000ms | Buffer + retry |
| **NOTIFY** | Notificaciones | Event | Async | Best effort |
| **UMA-03** | Regularización posterior | Event | Async | Queue |
| **UMA-04** | Asignación de IDs | Event | Async | Local fallback |
| **UMA-05** | Detección de duplicados | Event + REST | 1000ms | Local fallback |
| **SENASA** | Notificación de importación | REST | 2000ms | Job diferido |
| **Stud Books** | Notificación de importación | REST | 2000ms | Job diferido |
| **HITO** | Validación de actores | REST | 500ms | Cache local |

### 9.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Iniciar Importación** | POST | `/v1/importaciones/iniciar` | OpenAPI 3.0 |
| **Consultar Importación** | GET | `/v1/importaciones/{id}` | OpenAPI 3.0 |
| **Listar Importaciones** | GET | `/v1/importaciones` | OpenAPI 3.0 |
| **Consultar Progreso** | GET | `/v1/importaciones/{id}/progreso` | OpenAPI 3.0 |
| **Pausar Importación** | POST | `/v1/importaciones/{id}/pausar` | OpenAPI 3.0 |
| **Reanudar Importación** | POST | `/v1/importaciones/{id}/reanudar` | OpenAPI 3.0 |
| **Cancelar Importación** | POST | `/v1/importaciones/{id}/cancelar` | OpenAPI 3.0 |
| **Rollback Importación** | POST | `/v1/importaciones/{id}/rollback` | OpenAPI 3.0 |
| **Consultar Logs** | GET | `/v1/importaciones/{id}/logs` | OpenAPI 3.0 |
| **Consultar Reporte** | GET | `/v1/importaciones/{id}/reporte` | OpenAPI 3.0 |
| **Exportar Reporte** | GET | `/v1/importaciones/{id}/reporte/export` | OpenAPI 3.0 |
| **Consultar Audit Trail** | GET | `/v1/importaciones/{id}/audit-trail` | OpenAPI 3.0 |
| **Configurar Mapeo** | POST | `/v1/importaciones/mapeo` | OpenAPI 3.0 |
| **Consultar Mapeo** | GET | `/v1/importaciones/mapeo/{id}` | OpenAPI 3.0 |
| **Subir Archivo** | POST | `/v1/importaciones/archivo` | OpenAPI 3.0 |

### 9.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **ImportacionIniciada** | `uma.importacion.iniciada` | KIZUSHI, NOTIFY |
| **ImportacionCompletada** | `uma.importacion.completada` | KIZUSHI, NOTIFY, UMA-03, UMA-04, UMA-05 |
| **ImportacionFallida** | `uma.importacion.fallida` | KIZUSHI, NOTIFY |
| **ImportacionPausada** | `uma.importacion.pausada` | KIZUSHI, NOTIFY |
| **ImportacionReanudada** | `uma.importacion.reanudada` | KIZUSHI, NOTIFY |
| **ImportacionCancelada** | `uma.importacion.cancelada` | KIZUSHI, NOTIFY |
| **ImportacionRollback** | `uma.importacion.rollback` | KIZUSHI, NOTIFY |
| **DuplicadoDetectado** | `uma.importacion.duplicados` | KIZUSHI, UMA-05 |
| **IdentificadorAsignado** | `uma.importacion.identificadores` | KIZUSHI, UMA-04 |
| **ProgresoActualizado** | `uma.importacion.progreso` | NOTIFY |

### 9.4. Eventos Consumidos

| Evento | Topic | Producer | Acción |
|--------|-------|----------|--------|
| **DuplicadoDetectado** | `uma.duplicados.detectados` | UMA-05 | Marcar registro como duplicado |
| **IdentificadorAsignado** | `uma.identificadores.asignados` | UMA-04 | Actualizar registro con ID |
| **EquinoRegularizado** | `uma.equinos.regularizados` | UMA-03 | Actualizar estado de importación |

### 9.5. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-07-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests | 🔴 MUST |
| **RI-UMA-07-002** | Circuit breaker en UMA-05 | Abrir tras 5 fallos consecutivos | 🔴 MUST |
| **RI-UMA-07-003** | Circuit breaker en UMA-04 | Abrir tras 5 fallos consecutivos | 🔴 MUST |
| **RI-UMA-07-004** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar | 🔴 MUST |
| **RI-UMA-07-005** | Timeouts configurables | Todos los timeouts DEBEN ser configurables | 🟠 SHOULD |
| **RI-UMA-07-006** | Correlation ID propagation | El correlation_id DEBE propagarse | 🔴 MUST |
| **RI-UMA-07-007** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-07-008** | API versioning | Todas las APIs DEBEN soportar versionado | 🔴 MUST |
| **RI-UMA-07-009** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-07-010** | Bulkhead pattern | Cada integración DEBE tener pool aislado | 🟠 SHOULD |
| **RI-UMA-07-011** | Graceful degradation | Si UMA-05 falla, usar detección local | 🔴 MUST |
| **RI-UMA-07-012** | Integración bidireccional con UMA-03 | UMA-07 DEBE integrarse con UMA-03 | 🔴 MUST |
| **RI-UMA-07-013** | Integración bidireccional con UMA-04 | UMA-07 DEBE integrarse con UMA-04 | 🔴 MUST |
| **RI-UMA-07-014** | Integración bidireccional con UMA-05 | UMA-07 DEBE integrarse con UMA-05 | 🔴 MUST |
| **RI-UMA-07-015** | Procesamiento batch | Las integraciones DEBEN soportar procesamiento batch | 🔴 MUST |

---

## 10. Requisitos de UI/UX

### 10.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Dashboard de Importación** | Panel principal de importación | Lista de importaciones, estado, progreso |
| **Wizard de Configuración** | Wizard para configurar importación | Subida de archivo, mapeo de campos, configuración |
| **Pantalla de Validación** | Pantalla para revisar validación | Lista de errores/advertencias, acciones |
| **Pantalla de Progreso** | Pantalla de progreso en tiempo real | Barra de progreso, estadísticas, logs |
| **Pantalla de Duplicados** | Pantalla para resolver duplicados | Lista de duplicados, acciones de resolución |
| **Pantalla de Reporte** | Pantalla de reporte estadístico | Estadísticas, gráficos, exportación |
| **Pantalla de Logs** | Pantalla de logs detallados | Lista de logs, filtros, búsqueda |
| **Pantalla de Audit Trail** | Visualizador de audit trail | Timeline, filtros, export |

### 10.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-07-001** | Wizard intuitivo | El wizard DEBE ser intuitivo y guiado | 🔴 MUST |
| **RUI-UMA-07-002** | Validación en tiempo real | El sistema DEBE validar en tiempo real | 🟠 SHOULD |
| **RUI-UMA-07-003** | Preview de mapeo | El sistema DEBE permitir preview del mapeo | 🔴 MUST |
| **RUI-UMA-07-004** | Drag & drop de archivos | El sistema DEBE soportar drag & drop | 🟠 SHOULD |
| **RUI-UMA-07-005** | Progreso visual | El sistema DEBE mostrar progreso visual | 🔴 MUST |
| **RUI-UMA-07-006** | Logs en tiempo real | El sistema DEBE mostrar logs en tiempo real | 🟠 SHOULD |
| **RUI-UMA-07-007** | Mensajes de error claros | Los mensajes de error DEBEN ser claros y accionables | 🔴 MUST |
| **RUI-UMA-07-008** | Confirmación de acciones críticas | El sistema DEBE pedir confirmación para acciones críticas | 🔴 MUST |
| **RUI-UMA-07-009** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-07-010** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-07-011** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-07-012** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-07-013** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-07-014** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-07-015** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-07-016** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-07-017** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |
| **RUI-UMA-07-018** | Export audit trail | Botón para exportar audit trail en JSON/PDF | 🟡 MAY |
| **RUI-UMA-07-019** | Visualización de progreso | Gráficos de progreso en tiempo real | 🟠 SHOULD |
| **RUI-UMA-07-020** | Resolución asistida de duplicados | Interfaz para resolver duplicados | 🟠 SHOULD |

---

## 11. Requisitos de Seguridad

### 11.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de archivo legacy | Checksum validation + file signature | 🔴 |
| **Tampering** | Alteración de audit trail | Append-only + PQC signatures | 🔴 |
| **Tampering** | Modificación de datos importados | Input validation + audit trail | 🔴 |
| **Repudiation** | Negación de importación | PQC signature + audit trail | 🔴 |
| **Information Disclosure** | Fuga de datos legacy | Encryption + access control | 🔴 |
| **Denial of Service** | Ataques de importación masiva | Rate limiting + circuit breaker | 🟠 |
| **Elevation of Privilege** | Importación sin permisos adecuados | RBAC + ABAC + ReBAC | 🔴 |

### 11.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-07-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-07-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-07-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-07-004** | RBAC check | Verificar permisos específicos de importación | 🔴 MUST |
| **RS-UMA-07-005** | ABAC check | Verificar tenant isolation | 🔴 MUST |
| **RS-UMA-07-006** | ReBAC check | Verificar relación actor-importación | 🟠 SHOULD |
| **RS-UMA-07-007** | Input sanitization | Sanitizar todos los inputs | 🔴 MUST |
| **RS-UMA-07-008** | Rate limiting | 100 importaciones/hora por tenant | 🔴 MUST |
| **RS-UMA-07-009** | Audit logging | Loguear cada operación en KIZUSHI | 🔴 MUST |
| **RS-UMA-07-010** | Anomaly detection | Detectar patrones sospechosos en importaciones | 🟠 SHOULD |
| **RS-UMA-07-011** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-07-012** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-07-013** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-07-014** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-07-015** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-07-016** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-07-017** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |
| **RS-UMA-07-018** | File signature validation | Validar firma de archivos legacy | 🔴 MUST |
| **RS-UMA-07-019** | Data encryption | Cifrado de datos legacy en reposo | 🔴 MUST |
| **RS-UMA-07-020** | Checksum validation | Validar checksum de archivos | 🔴 MUST |

---

## 12. Requisitos de Privacidad

### 12.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **Datos de equinos legacy** | 🟠 Restringido | Legitimate interest | Permanente |
| **Datos de propietarios legacy** | 🟠 Restringido | Consentimiento | Permanente |
| **Datos de mapeo** | 🟡 Confidencial | Legitimate interest | Según política |
| **Datos de configuración** | 🟡 Confidencial | Legitimate interest | Según política |
| **Logs de importación** | 🔴 Crítico | Legal obligation | Permanente |
| **Audit trail** | 🔴 Crítico | Legal obligation | Permanente |
| **Reportes estadísticos** | 🟢 Público | Legitimate interest | Permanente |

### 12.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-07-001** | Consentimiento granular | El actor DEBE tener consentimiento explícito | 🔴 MUST |
| **RP-UMA-07-002** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-07-003** | Purpose limitation | Datos solo para importación | 🔴 MUST |
| **RP-UMA-07-004** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-07-005** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-07-006** | Right to be forgotten | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-07-007** | Right to access | Soportar DSAR | 🔴 MUST |
| **RP-UMA-07-008** | Right to portability | Soportar exportación JSON/PDF | 🟠 SHOULD |
| **RP-UMA-07-009** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-07-010** | Privacy impact assessment | DPIA completado | 🔴 MUST |
| **RP-UMA-07-011** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-07-012** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-07-013** | Publication Firewall | Sanitizar PII en reportes públicos | 🔴 MUST |
| **RP-UMA-07-014** | Privacy by default | Visibilidad default = Privado | 🔴 MUST |
| **RP-UMA-07-015** | Legacy data protection | Protección especial de datos legacy | 🔴 MUST |
| **RP-UMA-07-016** | Mapping data privacy | Privacidad en datos de mapeo | 🟠 SHOULD |
| **RP-UMA-07-017** | Configuration privacy | Privacidad en configuración | 🟠 SHOULD |

---

## 13. Requisitos de Compliance

### 13.1. Matriz de Compliance

| Regulación | Artículo | Requisito | Implementación | Verificación |
|------------|----------|-----------|----------------|--------------|
| **GDPR** | Art. 5 | Principios de tratamiento | Data minimization, purpose limitation | DPO audit |
| **GDPR** | Art. 6 | Base legal | Consentimiento + contrato | Legal review |
| **GDPR** | Art. 25 | Privacy by Design | Encryption, audit trail | Security audit |
| **GDPR** | Art. 30 | ROPA | Registro en ROPA | DPO audit |
| **GDPR** | Art. 32 | Seguridad | AES-256-GCM, TLS 1.3 | Pen test |
| **Ley 25.326** | Art. 5 | Principios | Equivalentes GDPR | Legal audit AR |
| **Ley 25.326** | Art. 14 | Derechos ARCO | DSAR implementation | DPO audit |
| **Ley 14.346** | Art. 3 | Identificación única | UELN + código caso | SENASA integration |
| **Ley 14.346** | Art. 5 | Trazabilidad histórica | Audit trail completo | Legal audit |
| **ISO 11784** | — | Formato de microchip | Validación de formato | Unit test |
| **ISO 11785** | — | Protocolo de lectura | Validación de protocolo | Integration test |
| **UELN Standard** | — | Formato de UELN | Validación de formato | Unit test |
| **SENASA Res. 211/2019** | — | Notificación de importaciones | Notificación automática | Integration test |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **W3C DID Core** | — | Identidad descentralizada | DID management | W3C compliance |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **RFC 3161** | — | Timestamp | TSA integration | Crypto audit |

### 13.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-07-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-07-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-07-003** | Ley 14.346 compliance | Cumplir trazabilidad histórica | 🔴 MUST |
| **RC-UMA-07-004** | ISO 11784/11785 compliance | Cumplir estándares de microchip | 🔴 MUST |
| **RC-UMA-07-005** | UELN Standard compliance | Cumplir estándar UELN | 🔴 MUST |
| **RC-UMA-07-006** | SENASA Res. 211/2019 compliance | Cumplir normativa SENASA | 🔴 MUST |
| **RC-UMA-07-007** | W3C DID compliance | DID gestionado según W3C standard | 🔴 MUST |
| **RC-UMA-07-008** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-07-009** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-07-010** | RFC 3161 timestamp compliance | Timestamp de TSA confiable | 🔴 MUST |
| **RC-UMA-07-011** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-07-012** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-07-013** | DPIA completed | DPIA aprobado por DPO | 🔴 MUST |
| **RC-UMA-07-014** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-07-015** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-07-016** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-07-017** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |
| **RC-UMA-07-018** | Legacy data compliance | Cumplir con normativas de datos legacy | 🔴 MUST |
| **RC-UMA-07-019** | Migration compliance | Cumplir con procesos de migración | 🔴 MUST |

---

## 14. Restricciones y Supuestos

### 14.1. Restricciones

| ID | Restricción | Impacto |
|----|-------------|---------|
| **CON-01** | PostgreSQL 15+ como base de datos principal | Limita opciones de NoSQL |
| **CON-02** | AWS como cloud provider principal | Vendor lock-in mitigado con multi-cloud |
| **CON-03** | Kubernetes como orquestador | Requiere expertise en K8s |
| **CON-04** | OpenTelemetry como estándar de observabilidad | Overhead de instrumentation |
| **CON-05** | PQC libraries aún en estandarización NIST | Riesgo de cambios de spec |
| **CON-06** | Budget de USD 2.5M para Fase 2 | Limita alcance |
| **CON-07** | Timeline de 18 semanas para Fase 2 | Presión de tiempo |
| **CON-08** | Equipo de 12 personas en Fase 2 | Capacidad limitada |
| **CON-09** | Idioma español como principal | i18n necesario para expansión |
| **CON-10** | Cumplimiento GDPR + Ley 25.326 + Ley 14.346 simultáneo | Complejidad regulatoria |
| **CON-11** | Datos legacy pueden estar en formatos propietarios | Requiere parsers específicos |
| **CON-12** | SENASA tiene requisitos específicos de notificación | Integración compleja |
| **CON-13** | Stud books tienen APIs heterogéneas | Requiere adapters específicos |
| **CON-14** | Audit trail debe ser inmutable por 20 años | Costo de storage |
| **CON-15** | Tamaño máximo de archivo: 10GB | Limitación técnica |
| **CON-16** | Procesamiento asíncrono requerido para grandes volúmenes | Complejidad de implementación |

### 14.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | Datos legacy están en formatos conocidos | Data profiling | Requiere parsers custom |
| **ASM-02** | SENASA API es estable | Testing con SENASA | Fallback a notificación diferida |
| **ASM-03** | Stud books APIs son estables | Testing con stud books | Fallback a notificación diferida |
| **ASM-04** | KIZUSHI soporta alta carga de audit trail | Load testing | Buffer + DLQ |
| **ASM-05** | Los usuarios tienen consentimiento para importación | Consent tracking | Rechazo de importación |
| **ASM-06** | Los datos legacy son consistentes | Data validation | Rollback de importación |
| **ASM-07** | UMA-03, UMA-04, UMA-05 están operativos | Integration testing | Degradación de funcionalidad |
| **ASM-08** | Hay suficiente espacio en BD para importación | Capacity planning | Rechazo de importación |
| **ASM-09** | Los formatos legacy son documentados | Documentation review | Requiere ingeniería inversa |
| **ASM-10** | Los propietarios de datos legacy están disponibles | Stakeholder engagement | Retraso en migración |

---

## 15. Dependencias

### 15.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **NOTIFY (notificaciones)** | Async | 🟢 No | Best effort |
| **UMA-03 (regularización)** | Integration | 🟠 Parcial | Marcar para regularización posterior |
| **UMA-04 (gestión IDs)** | Integration | 🔴 Sí | Asignación local |
| **UMA-05 (detección duplicados)** | Integration | 🔴 Sí | Detección local básica |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |
| **S3 WORM** | Storage | 🔴 Sí | Ninguno |
| **Job Scheduler** | Async processing | 🔴 Sí | Procesamiento síncrono (limitado) |

### 15.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **SENASA API** | External | 🔴 Crítica | Notificación diferida |
| **Stud Books APIs** | External | 🟠 Alta | Notificación diferida |
| **TSA Provider** | External | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | External | 🔴 Crítica | On-prem HSM |
| **Sistemas Legacy** | External | 🔴 Crítica | Extracción manual |

### 15.3. Dependencias de UCs Anteriores

| UC | Dependencia | Tipo |
|----|-------------|------|
| **UMA-01** | Modelo de equino identificado | 🟠 Alta |
| **UMA-02** | Modelo de equino NN | 🟠 Alta |
| **UMA-03** | Regularización de equinos | 🔴 Crítica |
| **UMA-04** | Gestión de identificadores | 🔴 Crítica |
| **UMA-05** | Detección de duplicados | 🔴 Crítica |
| **UMA-06** | Registro de nacimiento | 🟡 Media |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | El sistema acepta archivos en múltiples formatos (CSV, Excel, JSON, XML, legacy) | Integration test |
| **AC-02** | El sistema parsea y valida archivos correctamente | Integration test |
| **AC-03** | El sistema transforma datos legacy al esquema HAYATE | Integration test |
| **AC-04** | El sistema permite mapeo configurable de campos | Integration test |
| **AC-05** | El sistema detecta duplicados durante la importación | Integration test |
| **AC-06** | El sistema asigna identificadores (UELN, DID) automáticamente | Integration test |
| **AC-07** | El sistema procesa importaciones de forma asíncrona | Integration test |
| **AC-08** | El sistema muestra progreso en tiempo real | Integration test |
| **AC-09** | El sistema permite pausar/reanudar/cancelar importaciones | Integration test |
| **AC-10** | El sistema ejecuta rollback en errores críticos | Integration test |
| **AC-11** | El sistema genera logs detallados | Integration test |
| **AC-12** | El sistema genera reportes estadísticos | Integration test |
| **AC-13** | El sistema se integra con UMA-03, UMA-04, UMA-05 | Integration test |
| **AC-14** | El audit trail es completo e inmutable | Integration test |
| **AC-15** | Los eventos se emiten y sellan con PQC + LTV | Integration test |
| **AC-16** | Los stakeholders son notificados apropiadamente | Integration test |
| **AC-17** | El sistema hace fallback a asignación local si UMA-04 falla | Integration test |
| **AC-18** | El sistema hace fallback a detección local si UMA-05 falla | Integration test |
| **AC-19** | El sistema hace fallback a notificación diferida si SENASA/stud books fallan | Integration test |
| **AC-20** | El sistema maneja datos inconsistentes con resolución asistida | Integration test |

### 16.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 de parsing < 1000ms por MB | Load test |
| **AC-NF-02** | Throughput > 10,000 registros/minuto | Stress test |
| **AC-NF-03** | Disponibilidad > 99.9% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 90% | Usability test |
| **AC-NF-08** | NPS > 60 en beta testing | Survey |
| **AC-NF-09** | 100% de eventos sellados con PQC + LTV | Crypto audit |
| **AC-NF-10** | 100% de audit trail inmutable | Database audit |
| **AC-NF-11** | Circuit breakers funcionan correctamente | Chaos testing |
| **AC-NF-12** | Fallbacks se activan apropiadamente | Integration test |
| **AC-NF-13** | Notificaciones diferidas se ejecutan correctamente | Integration test |
| **AC-NF-14** | Rollback funciona correctamente | Integration test |
| **AC-NF-15** | Datos legacy están cifrados | Security scan |
| **AC-NF-16** | Logs están enmascarados para PII | Security scan |
| **AC-NF-17** | Consentimientos están versionados | Database audit |
| **AC-NF-18** | DPIA está completado | DPO audit |
| **AC-NF-19** | Soporta archivos hasta 10GB | Load test |
| **AC-NF-20** | Soporta 500,000 equinos en producción | Stress test |

### 16.3. Definition of Done (DoD) del UC

Un UC UMA-07 está "Done" cuando:

- [ ] Todos los RF implementados y testeados
- [ ] Todos los RNF validados con métricas
- [ ] Code coverage > 90% (unit) y > 85% (integration)
- [ ] Mutation score > 80%
- [ ] 0 vulnerabilidades críticas/altas
- [ ] 100% WCAG 2.1 AA
- [ ] Performance tests pasando
- [ ] Load test validando SLAs
- [ ] Security audit aprobado
- [ ] Privacy audit aprobado (DPIA completado)
- [ ] Legal audit aprobado (GDPR, Ley 14.346, SENASA)
- [ ] Legacy data compliance audit aprobado
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Traceability matrix actualizada
- [ ] BDD scenarios aprobados por Product Owner
- [ ] UAT con 5 santuarios beta completado
- [ ] Deploy a producción con monitoring activo
- [ ] Runbook de operación documentado
- [ ] Post-mortem process listo
- [ ] Integración con UMA-03 validada
- [ ] Integración con UMA-04 validada
- [ ] Integración con UMA-05 validada
- [ ] Integración con SENASA validada
- [ ] Integración con stud books validada
- [ ] Procesamiento asíncrono validado
- [ ] Rollback transaccional validado
- [ ] Logs detallados validados
- [ ] Reportes estadísticos validados

---

## 17. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Creación de equino identificado | Es UC separado | UMA-01 |
| Creación de equino NN | Es UC separado | UMA-02 |
| Regularización de equinos | Es UC separado | UMA-03 |
| Gestión de identificadores | Es UC separado | UMA-04 |
| Detección de duplicados | Es UC separado | UMA-05 |
| Registro de nacimiento | Es UC separado | UMA-06 |
| Gestión de genealogía | Es UC separado | UMA-11 |
| Emisión de Pasaporte de Vida | Es UC separado | UMA-17 |
| Transiciones de estado vital | Es UC separado | UMA-18 |
| Archivado y restauración | Es UC separado | UMA-19 |
| Gestión de Legal Hold | Es UC separado | UMA-20 |
| Notificaciones generales | Otro motor | NOTIFY |
| Portal público | Otro motor | OMOTE |
| Gestión de denuncias | Otro motor | HOUSHI |
| Procesamiento de archivos > 10GB | Limitación técnica | Futura fase |
| Soporte para formatos legacy no documentados | Requiere ingeniería inversa | Futura fase |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-005: Migración de datos legacy |
| **Stakeholder need** | SN-007: Sistema debe permitir importación masiva de datos legacy |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino con integridad |
| **Business Rules** | BR-UMA-154 a BR-UMA-225 |
| **UC ID** | UMA-07 (en `04_Master_UC_Registry.md`) |

### 18.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/importaciones/iniciar`, etc. (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `ImportacionIniciada`, `ImportacionCompletada`, etc. (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Importacion`, `ImportacionBatch`, `ImportacionRegistro`, etc. (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-07-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR, Ley 14.346, ISO 11784/11785, UELN, SENASA |
| **ADRs** | ADR-UMA-07-001 a ADR-UMA-07-010 |
| **Riesgos** | RISK-TECH-007, RISK-SEC-007, RISK-REG-004 |

### 18.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| **RF-001** | POST /v1/importaciones/iniciar | ImportacionIniciada | Importacion | UMA-07-T-I-01 | — |
| **RF-009** | POST /v1/importaciones/iniciar | — | ArchivoImportacion | UMA-07-T-I-02 | — |
| **RF-017** | POST /v1/importaciones/iniciar | — | Importacion | UMA-07-T-I-03 | — |
| **RF-025** | POST /v1/importaciones/iniciar | DuplicadoDetectado | ImportacionRegistro | UMA-07-T-I-04 | — |
| **RF-032** | POST /v1/importaciones/iniciar | IdentificadorAsignado | ImportacionRegistro | UMA-07-T-I-05 | UELN Standard |
| **RF-039** | POST /v1/importaciones/iniciar | ImportacionCompletada | Importacion | UMA-07-T-I-06 | — |
| **RF-047** | POST /v1/importaciones/{id}/rollback | ImportacionRollback | Importacion | UMA-07-T-I-07 | — |
| **RF-052** | GET /v1/importaciones/{id}/logs | — | ImportacionLog | UMA-07-T-I-08 | ISO 27001 |
| **RF-056** | GET /v1/importaciones/{id}/reporte | — | ImportacionReporte | UMA-07-T-I-09 | — |
| **RF-061** | POST /v1/importaciones/iniciar | — | UMA-03 | UMA-07-T-I-10 | — |
| **RF-063** | POST /v1/importaciones/iniciar | — | UMA-04 | UMA-07-T-I-11 | — |
| **RF-065** | POST /v1/importaciones/iniciar | — | UMA-05 | UMA-07-T-I-12 | — |
| **RF-067** | GET /v1/importaciones/{id}/audit-trail | — | AuditEntry | UMA-07-T-I-13 | ISO 27001 |
| **RF-073** | POST /v1/importaciones/iniciar | ImportacionIniciada | — | UMA-07-T-I-14 | — |
| **RF-084** | POST /v1/importaciones/iniciar | — | — | UMA-07-T-E-01 | — |
| **RNF-001** | POST /v1/importaciones/iniciar | — | — | UMA-07-T-P-01 | SLA |
| **RNF-027** | POST /v1/importaciones/iniciar | — | — | UMA-07-T-S-01 | GDPR |

---

## 19. ADRs del UC

### 19.1. ADR-UMA-07-001: Procesamiento Asíncrono para Grandes Volúmenes

- **Estado**: ✅ Accepted
- **Contexto:** La importación masiva puede involucrar miles o millones de registros, lo que excedería los timeouts de procesamiento síncrono.
- **Decisión**: Implementar procesamiento asíncrono con jobs en cola (Kafka/Bull) y dashboard de progreso en tiempo real.
- **Consecuencias**:
  - ✅ Soporte para grandes volúmenes
  - ✅ No bloquea al usuario
  - ✅ Progreso visible
  - ⚠️ Mayor complejidad de implementación
  - ⚠️ Requiere manejo de estados (iniciado, en progreso, completado, fallido)
  - ⚠️ Necesita mecanismo de cancelación

### 19.2. ADR-UMA-07-002: Mapeo de Campos Configurable

- **Estado**: ✅ Accepted
- **Contexto:** Los formatos legacy varían entre santuarios y no hay un estándar único.
- **Decisión**: Implementar mapeo de campos configurable por el usuario, con templates predefinidos para formatos comunes.
- **Consecuencias**:
  - ✅ Flexibilidad para diferentes formatos legacy
  - ✅ Reutilización de mapeos
  - ✅ Reducción de trabajo manual
  - ⚠️ Requiere UI compleja para configuración
  - ⚠️ Necesita validación de mapeos
  - ⚠️ Posible error humano en configuración

### 19.3. ADR-UMA-07-003: Detección de Duplicados en Bulk

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados debe ejecutarse sobre miles de registros simultáneamente.
- **Decisión**: Integrar con UMA-05 para detección en bulk, con batch processing y optimización de queries.
- **Consecuencias**:
  - ✅ Detección exhaustiva de duplicados
  - ✅ Aprovecha lógica existente de UMA-05
  - ✅ Consistencia con resto del sistema
  - ⚠️ Requiere optimización de performance
  - ⚠️ Posible latencia alta en bulk
  - ⚠️ Necesita fallback a detección local

### 19.4. ADR-UMA-07-004: Rollback Transaccional Completo

- **Estado**: ✅ Accepted
- **Contexto:** Un error crítico durante la importación debe permitir revertir todos los cambios.
- **Decisión**: Implementar rollback transaccional completo usando Unit of Work pattern y savepoints de base de datos.
- **Consecuencias**:
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Recuperación ante fallos
  - ⚠️ Complejidad de implementación
  - ⚠️ Overhead de performance
  - ⚠️ Requiere manejo de transacciones distribuidas

### 19.5. ADR-UMA-07-005: Dry-Run Mode para Pruebas

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios necesitan validar la importación antes de ejecutarla realmente.
- **Decisión**: Implementar modo "Dry-Run" que ejecuta toda la lógica de importación sin persistir cambios.
- **Consecuencias**:
  - ✅ Validación previa de importación
  - ✅ Reducción de errores
  - ✅ Mayor confianza del usuario
  - ⚠️ Duplicación de lógica
  - ⚠️ Overhead de performance
  - ⚠️ Necesita UI para mostrar resultados de dry-run

### 19.6. ADR-UMA-07-006: Transformación Custom de Datos

- **Estado**: ✅ Accepted
- **Contexto:** Algunos datos legacy requieren transformación custom que no puede expresarse con mapeo simple.
- **Decisión**: Permitir transformación custom mediante scripts configurables (JavaScript/Python) ejecutados en sandbox.
- **Consecuencias**:
  - ✅ Flexibilidad para casos complejos
  - ✅ Reutilización de scripts
  - ✅ Automatización de transformaciones
  - ⚠️ Requiere sandbox seguro
  - ⚠️ Riesgo de seguridad en scripts
  - ⚠️ Necesita validación de scripts

### 19.7. ADR-UMA-07-007: Integración Bidireccional con UMA-03, UMA-04, UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** UMA-07 debe integrarse con otros UCs para funcionalidad completa.
- **Decisión**: Implementar integración bidireccional: UMA-07 llama a UMA-03/04/05 para funcionalidad específica, y estos UCs consumen eventos de UMA-07.
- **Consecuencias**:
  - ✅ Funcionalidad completa
  - ✅ Reutilización de lógica existente
  - ✅ Consistencia del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 19.8. ADR-UMA-07-008: Manejo de Datos Inconsistentes con Resolución Asistida

- **Estado**: ✅ Accepted
- **Contexto:** Los datos legacy pueden tener inconsistencias que requieren resolución manual.
- **Decisión**: Implementar interfaz de resolución asistida que sugiere correcciones basadas en reglas de negocio.
- **Consecuencias**:
  - ✅ Manejo de datos inconsistentes
  - ✅ Reducción de trabajo manual
  - ✅ Mayor calidad de datos importados
  - ⚠️ Requiere UI compleja
  - ⚠️ Necesita reglas de sugerencia
  - ⚠️ Posible error en sugerencias

### 19.9. ADR-UMA-07-009: Logs Detallados con Estadísticas

- **Estado**: ✅ Accepted
- **Contexto:** La importación masiva requiere trazabilidad completa y análisis post-mortem.
- **Decisión**: Implementar logs detallados por registro procesado, con estadísticas agregadas y reportes exportables.
- **Consecuencias**:
  - ✅ Trazabilidad completa
  - ✅ Análisis post-mortem
  - ✅ Reportes para auditores
  - ⚠️ Overhead de storage
  - ⚠️ Requiere indexación eficiente
  - ⚠️ Necesita políticas de retención

### 19.10. ADR-UMA-07-010: Protección Especial de Datos Legacy

- **Estado**: ✅ Accepted
- **Contexto:** Los datos legacy pueden contener información sensible que requiere protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para datos legacy sensibles, con access control estricto y audit trail específico.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

---

## 20. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA07-001** | Datos legacy en formatos no documentados | 4 | 4 | 16 | Data profiling + ingeniería inversa + parsers custom | Data Architect |
| **RISK-UMA07-002** | Datos legacy inconsistentes | 4 | 3 | 12 | Validación exhaustiva + resolución asistida | QA Lead |
| **RISK-UMA07-003** | Volumen de datos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-UMA07-004** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-UMA07-005** | Stud books APIs no disponibles | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-UMA07-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-UMA07-007** | UMA-05 no detecta todos los duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-UMA07-008** | UMA-04 no asigna IDs correctamente | 2 | 4 | 8 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-UMA07-009** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-UMA07-010** | Datos legacy se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-UMA07-011** | Mapeo de campos incorrecto | 3 | 3 | 9 | Validación de mapeo + preview + dry-run | QA Lead |
| **RISK-UMA07-012** | Scripts custom de transformación maliciosos | 2 | 4 | 8 | Sandbox seguro + validación de scripts | Security Lead |
| **RISK-UMA07-013** | Timeout de procesamiento asíncrono | 3 | 3 | 9 | Monitoring + alertas + reintento automático | SRE Lead |
| **RISK-UMA07-014** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-UMA07-015** | Consentimiento de propietarios no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (importación + validación)** | XL (Extra Large) | 91 RFs, integración con UMA-03/04/05, procesamiento asíncrono |
| **Frontend (wizard + dashboard + resolución)** | XL (Extra Large) | UI compleja con mapeo configurable, progreso en tiempo real, resolución asistida |
| **Domain Model (entidades + VOs)** | L (Large) | 10 entidades, 6 VOs, múltiples invariantes |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM + audit trail |
| **Integration con UMA-03** | L (Large) | Regularización posterior |
| **Integration con UMA-04** | L (Large) | Asignación de IDs en bulk |
| **Integration con UMA-05** | XL (Extra Large) | Detección de duplicados en bulk |
| **Integration con SENASA** | L (Large) | Notificación automática con fallback |
| **Integration con Stud Books** | L (Large) | Notificación automática con fallback |
| **Procesamiento Asíncrono** | XL (Extra Large) | Jobs, colas, dashboard de progreso |
| **Transformación de Datos** | L (Large) | Mapeo configurable + transformación custom |
| **Rollback Transaccional** | L (Large) | Unit of Work + savepoints |
| **Logs y Reportes** | L (Large) | Logs detallados + estadísticas + exportación |
| **Testing (unit + integration + E2E)** | XL (Extra Large) | 91 RFs + 65 RNFs + compliance testing |
| **Security (auth, encryption, audit)** | L (Large) | Reutiliza patrones de UCs anteriores |
| **Privacy (consent, encryption, DPIA)** | L (Large) | Consent tracking + cifrado legacy |
| **Documentation** | M (Medium) | Plantillas existentes |
| **TOTAL** | **XXXL (Extra Extra Extra Large)** | Sprint 8-9 (8 semanas) |

### 21.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 80 | 16 stories de 5 pts promedio |
| Frontend | 60 | 12 stories |
| Integration (UMA-03) | 20 | 4 stories |
| Integration (UMA-04) | 20 | 4 stories |
| Integration (UMA-05) | 40 | 8 stories |
| Integration (SENASA) | 20 | 4 stories |
| Integration (Stud Books) | 20 | 4 stories |
| Async Processing | 40 | 8 stories |
| Data Transformation | 30 | 6 stories |
| Rollback | 20 | 4 stories |
| Logs/Reports | 20 | 4 stories |
| Testing | 50 | 10 stories |
| Security/Privacy | 30 | 6 stories |
| Documentation | 10 | 2 stories |
| **TOTAL** | **460** | ~23 sprints con equipo de 6 devs |

### 21.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + parsers multi-formato |
| **Sprint 2** | 2 semanas | Backend completo + mapeo configurable + UMA-05 integration |
| **Sprint 3** | 2 semanas | Frontend completo + UMA-03/04 integration + SENASA/Stud Books |
| **Sprint 4** | 2 semanas | Async processing + rollback + logs/reports + security/privacy |
| **TOTAL** | **8 semanas** | UC listo para producción |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (creación con ID) |
| `01_Requirements_Specification.md` (UMA-02) | UC complementario (creación NN) |
| `01_Requirements_Specification.md` (UMA-03) | UC complementario (regularización) |
| `01_Requirements_Specification.md` (UMA-04) | UC complementario (gestión CRUD) |
| `01_Requirements_Specification.md` (UMA-05) | UC complementario (detección duplicados) |
| `01_Requirements_Specification.md` (UMA-06) | UC complementario (registro nacimiento) |
| `01_EPIC_Domain_Model.md` | Entidades usadas |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
| `03_Business_Rules_Catalog.md` | Reglas aplicadas (BR-UMA-154 a BR-UMA-225) |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | Contrato de API |
| `07_Domain_Events_Contract.md` | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | Permisos requeridos |
| `09_NFR_and_Performance_Targets.md` | SLAs y targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad y retención |
| `12_UX_Flows_and_Wireframes.md` | Flujos de UI |
| `13_Test_Strategy_and_Acceptance.md` | Estrategia de testing |
| `14_Traceability_Matrix.md` | Trazabilidad |
| `15_ADR_Register.md` | ADRs del UC |
| `16_Risk_Register_and_Assumptions.md` | Riesgos del UC |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | Formato del documento |
| `02_Naming_and_ID_Conventions.md` | IDs de requisitos |
| `09_Cryptographic_Standards.md` | PQC, LTV, ZKP |
| `11_Privacy_Framework.md` | GDPR, Ley 25.326 |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 22.3. Estándares Externos

| Estándar | URL | Aplicación |
|----------|-----|------------|
| **IEEE 830** | https://en.wikipedia.org/wiki/IEEE_830 | Formato de SRS |
| **ISO/IEC/IEEE 29148** | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **W3C DID Core** | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **NIST PQC** | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR** | https://gdpr.eu/ | Protección de datos |
| **Ley 14.346** | http://www.sai.gob.ar/ | Bienestar animal Argentina |
| **Ley 25.326** | http://www.sai.gob.ar/ | Protección de datos Argentina |
| **ISO 11784** | https://www.iso.org/standard/16416.html | Microchips de animales |
| **ISO 11785** | https://www.iso.org/standard/16417.html | Lectores de microchips |
| **UELN Standard** | https://www.ueln.net/ | Número de vida universal equino |
| **SENASA Res. 211/2019** | https://www.argentina.gob.ar/senasa | Identificación equina Argentina |
| **WCAG 2.1** | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-07 con 91 RFs, 65 RNFs, 10 RDs, 15 RIs, 20 RUIs, 20 RSs, 17 RPs, 19 RCs, pre/postcondiciones, actores, flujos principales/alternativos/excepciones, trazabilidad, 10 ADRs, 15 riesgos, estimación de esfuerzo y referencias cruzadas |

---

## 24. Anexos

- **Anexo A:** JSON Schema del Request (IniciarImportacionRequest)
- **Anexo B:** JSON Schema del Response (ImportacionResponse)
- **Anexo C:** CloudEvent Schema (ImportacionIniciada)
- **Anexo D:** CloudEvent Schema (ImportacionCompletada)
- **Anexo E:** CloudEvent Schema (ImportacionFallida)
- **Anexo F:** CloudEvent Schema (DuplicadoDetectado)
- **Anexo G:** CloudEvent Schema (IdentificadorAsignado)
- **Anexo H:** OPA/Rego Policy (uma:importacion:*)
- **Anexo I:** Wireframe de Wizard de Configuración
- **Anexo J:** Wireframe de Dashboard de Progreso
- **Anexo K:** Wireframe de Pantalla de Resolución de Duplicados
- **Anexo L:** Wireframe de Pantalla de Reporte Estadístico
- **Anexo M:** Matriz de Trazabilidad completa del UC
- **Anexo N:** Glosario de términos específicos del UC
- **Anexo O:** Referencias a formatos legacy soportados
- **Anexo P:** Lista de formatos de archivo soportados
- **Anexo Q:** Templates de mapeo de campos predefinidos
- **Anexo R:** Ejemplos de transformación custom
- **Anexo S:** Procedimiento de resolución asistida de duplicados
- **Anexo T:** Procedimiento de rollback transaccional
- **Anexo U:** Procedimiento de recuperación ante fallos
- **Anexo V:** Procedimiento de notificación diferida
- **Anexo W:** Procedimiento de dry-run
- **Anexo X:** Procedimiento de importación incremental
- **Anexo Y:** Procedimiento de validación de datos legacy
- **Anexo Z:** Procedimiento de auditoría de importación

---

<div align="center">
<i>馬 — "Caballo" — La importación masiva como puente entre el pasado legacy y el futuro digital de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-07. Acceso obligatorio para Product Owners, Tech Leads, Data Architects, QA Leads, Legal Counsel y auditores.</i>
</div>