# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Architects, Product Owners, Tech Leads, ML Engineers, Ethics Board, Integration Specialists, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148 (Requirements Engineering), C4 Model, TOGAF, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, FEI Regulations, Ley 14.346, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del EPIC 01 dentro de HAYATE](#2-contexto-del-epic-01-dentro-de-hayate)
- [3. Posición del UC05 dentro del EPIC 01](#3-posición-del-uc05-dentro-del-epic-01)
- [4. Relaciones con Otros UCs del EPIC 01](#4-relaciones-con-otros-ucs-del-epic-01)
- [5. Relaciones con Otros Motores de HAYATE](#5-relaciones-con-otros-motores-de-hayate)
- [6. Matriz de Dependencias Completas](#6-matriz-de-dependencias-completas)
- [7. Referencias Cruzadas con Documentos del EPIC 01](#7-referencias-cruzadas-con-documentos-del-epic-01)
- [8. Referencias Cruzadas con Documentos de 00_Global](#8-referencias-cruzadas-con-documentos-de-00_global)
- [9. Referencias Cruzadas con Estándares Externos](#9-referencias-cruzadas-con-estándares-externos)
- [10. Mapa de Integración con Sistemas Externos](#10-mapa-de-integración-con-sistemas-externos)
- [11. Glosario de Términos Específicos](#11-glosario-de-términos-específicos)
- [12. ADRs de Contexto e Integración](#12-adrs-de-contexto-e-integración)
- [13. Riesgos de Integración y Contexto](#13-riesgos-de-integración-y-contexto)
- [14. Roadmap de Evolución del Contexto](#14-roadmap-de-evolución-del-contexto)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **EPIC Context and Cross References** establece el **contexto completo** del caso de uso **UMA-05: Detectar y Resolver Duplicados** dentro del ecosistema HAYATE. Proporciona un **mapa de navegación exhaustivo** que conecta este UC con:

- Los otros 19 UCs del EPIC 01
- Los 17 documentos maestros del EPIC 01
- Los 61 documentos de `00_Global`
- Los 17 motores de dominio + 2 transversales
- Los sistemas externos regulatorios (SENASA, Stud Books, FEI)
- Los sistemas internos especializados (ML Model Service, GPU Cluster, Ethics Board API)
- Los estándares regulatorios, éticos y técnicos específicos de UC05 (IEEE 7010, NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, Ley 14.346)

UMA-05 es el **sistema de integridad** del ecosistema HAYATE, responsable de garantizar que cada equino tenga una identidad única y verificable. A diferencia de los UCs de creación (UMA-01/02), regularización (UMA-03) y gestión CRUD (UMA-04), este UC tiene particularidades únicas:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model** como componente central con inference, feedback loop y versionado
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** por tipo de identificador con ajuste automático
- **Circuit breakers** para ML Model, GPU Cluster y APIs regulatorias
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board con auditoría periódica
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV
- **Zero-Knowledge Proofs (ZKP)** para features ML
- **Differential Privacy** para training dataset

### 1.2. Propósito

1. **Proporcionar contexto** completo del UC05 dentro de HAYATE
2. **Mapear dependencias** con otros UCs, motores y sistemas regulatorios/éticos
3. **Facilitar navegación** entre documentos relacionados
4. **Identificar impactos** de cambios en UC05 sobre el ecosistema
5. **Servir como punto de entrada** para onboarding de nuevos desarrolladores, ML engineers, miembros del Ethics Board
6. **Documentar decisiones** de contexto e integración (ADRs)
7. **Gestionar riesgos** de integración regulatoria, ética y de ML
8. **Establecer trazabilidad** completa end-to-end
9. **Documentar particularidades** de UC05 (detección dos niveles, ML lifecycle, ethics oversight, human-in-the-loop, feedback loop, ZKP, differential privacy)
10. **Alinear equipos** backend, ML engineering, legal, compliance, ethics y security

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del EPIC 01** dentro de la arquitectura de HAYATE
- ✅ **Posición del UC05** dentro del EPIC 01 (prioridad, fase, dependencias)
- ✅ **Relaciones con 19 UCs** del EPIC 01 (precedentes, consecuentes, complementarios)
- ✅ **Relaciones con 19 motores** de dominio + transversales
- ✅ **Matriz de dependencias** completas (directas, indirectas, críticas, regulatorias, éticas)
- ✅ **Referencias cruzadas** con 17 documentos del EPIC 01
- ✅ **Referencias cruzadas** con 61 documentos de 00_Global
- ✅ **Referencias cruzadas** con 30+ estándares externos (incluyendo IEEE 7010, NIST AI RMF, GDPR Art. 22)
- ✅ **Mapa de integración** con 14+ sistemas externos (regulatorios, ML, ética)
- ✅ **Glosario** de 90+ términos específicos (CRUD, ML, ethics, regulatory, security)
- ✅ **10 ADRs** de contexto e integración
- ✅ **12 riesgos** de integración
- ✅ **10 riesgos** de contexto
- ✅ **Roadmap de evolución** del contexto
- ✅ **Particularidades de UC05**: Detección dos niveles, ML lifecycle, ethics oversight, human-in-the-loop, feedback loop, ZKP, differential privacy, circuit breakers, fallback, integración bidireccional

### 1.4. No Alcance

- ❌ Detalles técnicos de implementación (→ documentos 01-12 de UC05)
- ❌ Especificación de APIs (→ `06_API_Contract_OpenAPI.md`)
- ❌ Modelo de datos (→ `10_UC_Specific_Data_Model.md`)
- ❌ Análisis de amenazas (→ `11_UC_Specific_Security_Threats.md`)
- ❌ Benchmarks de performance (→ `12_UC_Specific_Performance_Benchmarks.md`)

### 1.5. Audiencia Objetivo

| Audiencia | Uso del Documento |
|-----------|-------------------|
| **Nuevos desarrolladores** | Onboarding y comprensión del contexto |
| **Architects** | Evaluación de impacto de cambios |
| **Product Owners** | Priorización y planificación |
| **ML Engineers** | Integración de ML lifecycle |
| **Ethics Board** | Supervisión ética y auditoría |
| **Integration Specialists** | Mapeo de dependencias regulatorias/éticas |
| **Legal Counsel** | Contexto de compliance (GDPR Art. 22, IEEE 7010, NIST AI RMF) |
| **Compliance Officers** | Contexto de ISO 11784/11785, UELN, SENASA, FEI, Ley 14.346 |
| **DPOs** | Contexto de privacidad, ZKP, differential privacy |
| **QA Leads** | Estrategia de testing de integración |
| **Auditores** | Trazabilidad y compliance |
| **SREs** | Dependencias críticas y SLAs |

---

## 2. Contexto del EPIC 01 dentro de HAYATE

### 2.1. Posición en la Arquitectura de HAYATE

```plantuml
@startuml EPIC01_Context_In_HAYATE
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Contexto del EPIC 01 en la Arquitectura HAYATE (疾風)

package "📚 00_Global (61 documentos)" {
    rectangle "A_Fundacionales\n(5 docs)" as A
    rectangle "B_Arquitectura\n(20 docs)" as B
    rectangle "C_Seguridad_Datos\n(5 docs)" as C
    rectangle "D_Operaciones\n(7 docs)" as D
    rectangle "E_Calidad_Diseño\n(8 docs)" as E
    rectangle "F_Negocio_Etica\n(4 docs)" as F
    rectangle "G_Gobierno_Documental\n(12 docs)" as G
}

package "🎬 15 EPICs" {
    rectangle "EPIC 01: Identidad y\nCiclo de Vida Equino\n(UMA - 馬)" as EPIC01
    rectangle "EPIC 02: Vida Activa\ny Rendimiento (VAL)" as EPIC02
    rectangle "EPIC 03: Rescate e\nIngreso Emergencia (RESCUE)" as EPIC03
    rectangle "EPIC 04: Rehabilitación\ny Bienestar (KAIFUKU)" as EPIC04
    rectangle "EPIC 05: Transición\ny Retiro (SHŪTEN)" as EPIC05
    rectangle "EPIC 06: Adopción\ny Apadrinamiento (MATCH)" as EPIC06
    rectangle "EPIC 07: Gestión\nVeterinaria (VITA)" as EPIC07
    rectangle "EPIC 08: Fallecimiento\ny Post-Mortem (MEMORIA)" as EPIC08
    rectangle "EPICs 09-15\n(TENPO, HITO, HOUSHI,\nKIZUSHI, OMOTE, TSUNAGU, KIDŌ)" as OtherEPICs
}

A --> EPIC01 : "Rige"
B --> EPIC01 : "Arquitectura"
C --> EPIC01 : "Seguridad"
D --> EPIC01 : "Operaciones"
E --> EPIC01 : "Calidad"
F --> EPIC01 : "Negocio/Ética"
G --> EPIC01 : "Gobierno"

EPIC01 --> EPIC02 : "Identidad → Rendimiento"
EPIC01 --> EPIC03 : "Identidad → Rescate"
EPIC01 --> EPIC04 : "Identidad → Rehabilitación"
EPIC01 --> EPIC05 : "Identidad → Retiro"
EPIC01 --> EPIC06 : "Identidad → Adopción"
EPIC01 --> EPIC07 : "Identidad → Veterinaria"
EPIC01 --> EPIC08 : "Identidad → Fallecimiento"
EPIC01 --> OtherEPICs : "Identidad → Otros"

note right of EPIC01
  **EPIC Fundacional:**
  - 20 UCs
  - 17 documentos maestros
  - ~300 documentos totales
  - Motor UMA (馬)
  - Fase 1: Fundación (MVP)
  - UC05 = Sistema de Integridad
end note

@enduml
```

### 2.2. Rol del EPIC 01 en HAYATE

| Dimensión | Descripción |
|-----------|-------------|
| **Propósito** | Gestionar la identidad única y el ciclo de vida completo de cada equino |
| **Importancia** | **Crítica** - Es el EPIC fundacional; sin identidad no hay sistema |
| **Dependencias** | Todos los demás EPICs dependen de UMA para identidad |
| **Motor Principal** | UMA (馬) - Identidad Equina |
| **Motores Relacionados** | KIZUSHI (audit), HITO (actores), SHUGO (IAM), NOTIFY (notificaciones), KIDŌ (offline), UMA-05 (duplicados), ML Model Service, Ethics Board |
| **Fase MVP** | Fase 1: Fundación (Meses 1-4) |
| **UCs Totales** | 20 (12 críticos MVP + 7 Fase 2 + 1 Fase 3) |
| **Documentos** | 17 maestros + ~280 de UCs = ~300 documentos |
| **Inversión Estimada** | USD 5M (Fase 1) |
| **Impacto de Negocio** | Habilita trazabilidad legal, adopciones, donaciones, compliance |

### 2.3. Principios del EPIC 01

| # | Principio | Descripción | Aplicación en UC05 |
|---|-----------|-------------|-------------------|
| **EPIC01-P1** | **Identidad Soberana** | Cada equino controla su identidad digital (DID) | Detección de duplicados protege identidad soberana |
| **EPIC01-P2** | **Trazabilidad Inmutable** | Todo cambio queda registrado con PQC + LTV | Audit trail inmutable de detecciones, merges, desambiguaciones |
| **EPIC01-P3** | **Interoperabilidad Global** | Compatible con W3C, ISO, FEI, SENASA | Validación multi-organismo (ISO 11784/11785, UELN, FEI) |
| **EPIC01-P4** | **Privacidad por Diseño** | ZKP, Publication Firewall, crypto-shredding | ZKP para features ML, differential privacy |
| **EPIC01-P5** | **Longevidad Legal** | Validez de documentos por 20+ años | LTV Archive en cada detección/resolución |
| **EPIC01-P6** | **Offline-First** | Operación sin conectividad (KIDŌ) | No aplica (UC05 requiere online para ML inference) |
| **EPIC01-P7** | **Ética en Identidad** | Respeto por la identidad del equino | Supervisión ética obligatoria del ML Model |
| **EPIC01-P8** | **Bienestar Animal** | Prioridad al equino sobre burocracia | Revisión humana obligatoria para casos críticos |
| **EPIC01-P9** | **Transparencia Verificable** | Donantes pueden verificar uso de fondos | Transparency reports del ML Model |
| **EPIC01-P10** | **Compliance Regulatorio** | Cumplimiento normativo estricto | ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22, IEEE 7010, NIST AI RMF |
| **EPIC01-P11** | **Resiliencia ante Fallos** | Fallback graceful ante APIs externas caídas | Circuit breakers + fallback a reglas heurísticas |
| **EPIC01-P12** | **Concurrencia Segura** | Prevención de race conditions | Optimistic locking con version field |
| **EPIC01-P13** | **ML Lifecycle** | Ciclo de vida completo de ML gestionado | Training → Validation → Deployment → Monitoring → Feedback → Retraining |
| **EPIC01-P14** | **Feedback Loop** | Aprendizaje continuo del ML Model | Feedback de revisores alimenta reentrenamiento |
| **EPIC01-P15** | **Human-in-the-Loop** | Supervisión humana para decisiones críticas | Revisión manual obligatoria para duplicados probables |
| **EPIC01-P16** | **Two-Level Detection** | Detección exacta + probable con diferentes acciones | Bloqueo automático vs. revisión manual |
| **EPIC01-P17** | **Bidirectional Integration** | Integración en ambas direcciones con otros UCs | UC05 detecta en UMA-01/02/03/04, UC05 bloquea/permite |

---

## 3. Posición del UC05 dentro del EPIC 01

### 3.1. Prioridad y Fase

| Atributo | Valor |
|----------|-------|
| **UC ID** | UMA-05 |
| **Nombre** | Detectar y Resolver Duplicados |
| **Prioridad** | 🔴 Crítica (MVP) |
| **Fase** | Fase 1: Fundación (Sprint 5-6) |
| **Dependencia** | Depende de UMA-01/02/03/04 (disparan detección) |
| **Dependientes** | UMA-01/02/03/04 (reciben bloqueos/permisos) |
| **Actor Principal** | Revisor de Duplicados (humano) + ML System (automático) |
| **Actores Secundarios** | Coordinador, ML Engineer, Ethics Board, KIZUSHI, SHUGO, HITO, NOTIFY, UMA-01/02/03/04, ML Model Service, GPU Cluster, Ethics Board API, SENASA, Stud Book, FEI |
| **Frecuencia** | Alta (detección continua en cada operación de otros UCs) |
| **Complejidad** | Muy Alta (ML + revisión manual + merge + ética + feedback loop) |
| **Story Points** | ~435 SP |
| **Duración Estimada** | 10 semanas |
| **Dispositivo Principal** | Web (desktop) para revisión manual, API para detección automática |
| **Conectividad** | Online obligatorio (ML inference requiere conectividad) |

### 3.2. Relación con Otros UCs Críticos del MVP

```plantuml
@startuml UC05_Relationships_MVP
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones del UC05 con UCs Críticos del MVP (疾風)

rectangle "🔴 UCs Críticos MVP (12)" {
    rectangle "UMA-01\nRegistrar Equino\nIdentificado" as UC01
    rectangle "UMA-02\nRegistrar Equino NN" as UC02
    rectangle "UMA-03\nRegularizar\nIdentidad" as UC03
    rectangle "UMA-04\nGestionar\nIdentificadores" as UC04
    rectangle "UMA-05\nDetectar y\nResolver Duplicados" as UC05
    rectangle "UMA-06\nRegistrar\nNacimiento" as UC06
    rectangle "UMA-11\nGestionar\nGenealogía" as UC11
    rectangle "UMA-14\nBuscar/Listar\nEquinos" as UC14
    rectangle "UMA-15\nConsultar\nPerfil" as UC15
    rectangle "UMA-17\nGenerar\nPasaporte Vida" as UC17
    rectangle "UMA-18\nGestionar\nTransiciones" as UC18
    rectangle "UMA-20\nGestionar\nLegal Hold" as UC20
}

UC01 --> UC05 : "Dispara detección\nal crear"
UC02 --> UC05 : "Dispara detección\nal crear NN"
UC03 --> UC05 : "Dispara detección\nal regularizar"
UC04 --> UC05 : "Dispara detección\nal vincular ID"

UC05 --> UC01 : "Bloquea creación\nsi duplicado exacto"
UC05 --> UC02 : "Bloquea creación NN\nsi duplicado exacto"
UC05 --> UC03 : "Bloquea regularización\nsi duplicado exacto"
UC05 --> UC04 : "Bloquea vinculación\nsi duplicado exacto"

UC05 --> UC11 : "Habilita genealogía\ntras resolver duplicados"
UC05 --> UC14 : "Habilita búsqueda\ntras resolver duplicados"
UC05 --> UC15 : "Habilita consulta perfil\ntras resolver duplicados"
UC05 --> UC17 : "Habilita Pasaporte Vida\ntras resolver duplicados"
UC05 --> UC18 : "Habilita transiciones\ntras resolver duplicados"
UC05 --> UC20 : "Habilita Legal Hold\ntras resolver duplicados"

note right of UC05
  **Sistema de Integridad:**
  UC05 es el guardián
  de la identidad única
  en todo el ecosistema
  Integración bidireccional
  con todos los UCs
end note

note left of UC01
  **Predecesor crítico:**
  UC01 crea equinos identificados
  UC05 detecta duplicados
  durante la creación
end note

note bottom of UC04
  **Integración continua:**
  UC04 gestiona IDs
  UC05 detecta duplicados
  en cada vinculación
end note

@enduml
```

### 3.3. Dependencias de UC05

| Tipo | UCs | Descripción |
|------|-----|-------------|
| **Predecesores** | UMA-01, UMA-02, UMA-03, UMA-04 | Disparan detección en cada operación |
| **Sucesores Directos** | UMA-01, UMA-02, UMA-03, UMA-04 | Reciben bloqueos/permisos |
| **Sucesores Indirectos** | UMA-06, UMA-11, UMA-14, UMA-15, UMA-17, UMA-18, UMA-20 | Habilitados tras resolución |
| **Integración Bidireccional** | UMA-01, UMA-02, UMA-03, UMA-04 | Detección + bloqueo en tiempo real |

### 3.4. Particularidades Únicas de UC05

| Particularidad | Descripción | Impacto en Arquitectura |
|----------------|-------------|------------------------|
| **Detección en dos niveles** | Exacto (>0.95) con bloqueo + Probable (0.80-0.95) con revisión | Dos flujos distintos con diferentes acciones |
| **ML Model como componente central** | Inference, feedback loop, versionado | ML Model Service, GPU Cluster, circuit breakers |
| **Revisión humana obligatoria** | GDPR Art. 22 compliance | RevisionCoordinator, KYC validation |
| **Merge atómico** | Combina dos equinos preservando historial | MergeCoordinator con transacción ACID |
| **Desambiguación con feedback** | Determina no duplicado, envía feedback al ML | DesambiguacionCoordinator + FeedbackProcessor |
| **Thresholds configurables** | Por tipo de identificador con ajuste automático | ThresholdManager + MLMetricsMonitor |
| **Circuit breakers** | Para ML Model, GPU Cluster y APIs regulatorias | CircuitBreakerML + HeuristicRulesService |
| **Fallback graceful** | A reglas heurísticas cuando ML falla | HeuristicRulesService |
| **Supervisión ética** | Ethics Board con auditoría periódica | EthicsAuditor + Ethics Board API |
| **Integración bidireccional** | Con UMA-01, 02, 03, 04 | Event-driven + REST APIs |
| **Audit trail inmutable** | Con firmas PQC + LTV | AuditTrailManager + KIZUSHI WORM |
| **ZKP para features ML** | Zero-Knowledge Proofs | Features VO con ZKP |
| **Differential Privacy** | Para training dataset | MLTrainingService con DP-SGD |
| **Feedback loop** | Aprendizaje continuo del ML | FeedbackProcessor + MLTrainingService |
| **7 estados del ML Model** | Entrenando → Validando → PendienteAprobacionEthics → Activo → Desactivado → Fallback → Obsoleto | MLModel entity con máquina de estados |

---

## 4. Relaciones con Otros UCs del EPIC 01

### 4.1. Matriz de Relaciones entre UCs

| UC | Relación con UC05 | Tipo | Dependencia | Impacto |
|----|-------------------|------|-------------|---------|
| **UMA-01** | Bidireccional (creación → detección) | Bidireccional | 🔴 Alta | Alto |
| **UMA-02** | Bidireccional (creación NN → detección) | Bidireccional | 🔴 Alta | Alto |
| **UMA-03** | Bidireccional (regularización → detección) | Bidireccional | 🔴 Alta | Alto |
| **UMA-04** | Bidireccional (gestión IDs → detección) | Bidireccional | 🔴 Alta | Alto |
| **UMA-05** | — | — | — | — |
| **UMA-06** | Consecuente (registro nacimientos post-resolución) | Consecuente | Media | Medio |
| **UMA-07** | Relacionado (importación masiva NN legacy) | Relacionado | Media | Medio |
| **UMA-08** | Consecuente (actualización de reseña gráfica post-resolución) | Consecuente | Media | Medio |
| **UMA-09** | Consecuente (gestión de nombres y alias post-resolución) | Consecuente | Baja | Bajo |
| **UMA-10** | Consecuente (actualización de atributos post-resolución) | Consecuente | Media | Medio |
| **UMA-11** | Consecuente (genealogía vía UELN post-resolución) | Consecuente | Alta | Alto |
| **UMA-12** | Consecuente (gestión de multimedia post-resolución) | Consecuente | Media | Medio |
| **UMA-13** | Consecuente (documentos de propiedad post-resolución) | Consecuente | Media | Medio |
| **UMA-14** | Consecuente (búsqueda por identificadores post-resolución) | Consecuente | Alta | Alto |
| **UMA-15** | Consecuente (consulta de perfil integral post-resolución) | Consecuente | Alta | Alto |
| **UMA-16** | Consecuente (visibilidad y privacidad post-resolución) | Consecuente | Media | Medio |
| **UMA-17** | Consecuente (Pasaporte de Vida requires IDs verificados post-resolución) | Consecuente | 🔴 Alta | Alto |
| **UMA-18** | Consecuente (transiciones de estado vital post-resolución) | Consecuente | Alta | Alto |
| **UMA-19** | Consecuente (archivado y restauración post-resolución) | Consecuente | Baja | Bajo |
| **UMA-20** | Relacionado (retención y Legal Hold bloquea gestión) | Relacionado | Alta | Alto |

### 4.2. Flujos de Datos entre UCs

| UC Origen | UC Destino | Datos Compartidos | Frecuencia |
|-----------|------------|-------------------|------------|
| **UC01** | UC05 | Datos de equino identificado para detección | Por creación |
| **UC02** | UC05 | Datos de equino NN para detección | Por creación |
| **UC03** | UC05 | Datos de equino regularizado para detección | Por regularización |
| **UC04** | UC05 | Datos de identificador vinculado para detección | Por vinculación |
| **UC05** | UC01 | Bloqueo si duplicado exacto detectado | Por detección |
| **UC05** | UC02 | Bloqueo si duplicado exacto detectado | Por detección |
| **UC05** | UC03 | Bloqueo si duplicado exacto detectado | Por detección |
| **UC05** | UC04 | Bloqueo si duplicado exacto detectado | Por detección |
| **UC05** | UC11 | UELN verificado para genealogía | Por resolución |
| **UC05** | UC14 | Identificadores verificados para búsqueda | Por resolución |
| **UC05** | UC15 | Perfiles de identificadores para consulta | Por resolución |
| **UC05** | UC17 | Identificadores verificados para Pasaporte de Vida | Por resolución |
| **UC05** | UC18 | Estado vital actualizado | Por resolución |
| **UC05** | UC20 | Datos para Legal Hold (si aplica) | Por activación |

### 4.3. Dependencias Críticas de UC05

| Dependencia | UCs Afectados si Falla | Impacto | Mitigación |
|-------------|------------------------|---------|------------|
| **UMA-01/02/03/04 operativos** | UC05 | 🔴 Crítico | Validación de operación antes de detección |
| **ML Model Service** | UC05, UMA-17 | 🔴 Crítico | Circuit breaker + fallback a reglas heurísticas |
| **GPU Cluster** | UC05 | 🟠 Alto | Fallback a CPU (más lento) |
| **Ethics Board API** | UC05, UMA-17 | 🟠 Alto | Auditoría manual como fallback |
| **SENASA API** | UC04, UMA-17 | 🔴 Crítico | Circuit breaker + fallback local + flag |
| **Stud Book API** | UC04, UMA-11, UMA-17 | 🟠 Alto | Circuit breaker + fallback local + flag |
| **FEI API** | UC04 | 🟡 Media | Circuit breaker + fallback local + flag |
| **KIZUSHI DID Resolver** | UC04, UMA-17 | 🔴 Crítico | Buffer + retry + DLQ |
| **PostgreSQL (ACID)** | UC04, UMA-05 | 🔴 Crítico | Rollback automático |
| **Redis (Circuit Breakers)** | UC04, UC05 | 🟠 Alto | Fallback a estado por defecto |
| **Optimistic Locking** | UC04, UC05 | 🟠 Alto | Retry + rate limiting per detección |
| **Feedback Loop** | UC05 | 🟠 Alto | Buffer + DLQ + retry |

---

## 5. Relaciones con Otros Motores de HAYATE

### 5.1. Matriz de Relaciones con Motores

| Motor | Relación con UC05 | Tipo | Criticidad | Frecuencia |
|-------|-------------------|------|------------|------------|
| **UMA** | Motor propietario | — | 🔴 Crítica | Por detección |
| **KIZUSHI** | Audit trail + sellado PQC + DID Resolver | Dependiente | 🔴 Crítica | Por detección/resolución |
| **HITO** | Validación de propietario + KYC | Dependiente | 🟠 Alta | Por detección/revisión |
| **SHUGO** | Autenticación + autorización | Dependiente | 🔴 Crítica | Por request |
| **NOTIFY** | Notificaciones + alertas | Dependiente | 🟠 Alta | Por detección/resolución |
| **OMOTE** | Actualización de perfil público | Dependiente | 🟡 Media | Por resolución |
| **ML Model Service** | Inference de ML para detección | Dependiente | 🔴 Crítica | Por detección |
| **GPU Cluster** | Compute para ML inference | Dependiente | 🟠 Alta | Por detección |
| **Ethics Board API** | Auditoría ética de decisiones ML | Dependiente | 🔴 Crítica | Por auditoría |
| **Job Scheduler** | Reasignación automática + ajuste de thresholds | Dependiente | 🟠 Alta | Cada hora |
| **VITA** | Consulta de identidad post-resolución | Consumidor | 🟠 Alta | Por consulta |
| **RESCUE** | Consulta de identidad post-rescate | Consumidor | 🟡 Media | Por consulta |
| **KAIFUKU** | Consulta de identidad post-rehabilitación | Consumidor | 🟡 Media | Por consulta |
| **MATCH** | Consulta de identidad post-resosolución | Consumidor | 🟠 Alta | Por adopción |
| **SHŪTEN** | Consulta de historial post-resolución | Consumidor | 🟡 Media | Por retiro |
| **MEMORIA** | Actualización de estado post-resolución | Consumidor | 🟠 Alta | Por fallecimiento |
| **TENPO** | Consulta de identidad post-resolución | Consumidor | 🟢 Baja | Por instalación |
| **HOUSHI** | Validación de Legal Hold | Dependiente | 🟠 Alta | Por detección |
| **TSUNAGU** | Integraciones regulatorias externas | Dependiente | 🔴 Crítica | Por validación |
| **KIDŌ** | No aplica (UC05 requiere online) | — | 🟢 Baja | — |
| **KIZUNA** | ReBAC + relaciones | Dependiente | 🟠 Alta | Por autorización |
| **VAL** | Consulta de identidad post-resolución | Consumidor | 🟢 Baja | Por competición |

### 5.2. Diagrama de Integración con Motores

```plantuml
@startuml UC05_Motor_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Integración del UC05 con Motores de HAYATE (疾風)

rectangle "🐎 UC05: Detectar y Resolver Duplicados" as UC05

package "🔴 Dependencias Críticas" {
    rectangle "KIZUSHI\n(Audit + PQC + DID Resolver)" as KIZUSHI
    rectangle "SHUGO\n(IAM)" as SHUGO
    rectangle "TSUNAGU\n(Integraciones Regulatorias)" as TSUNAGU
    rectangle "ML Model Service\n(Inference)" as MLService
    rectangle "Ethics Board API\n(Auditoría)" as EthicsAPI
}

package "🟠 Dependencias Altas" {
    rectangle "HITO\n(Propietario + KYC)" as HITO
    rectangle "NOTIFY\n(Alertas + Notificaciones)" as NOTIFY
    rectangle "HOUSHI\n(Legal Hold)" as HOUSHI
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "Job Scheduler\n(Reasignación + Thresholds)" as Scheduler
    rectangle "GPU Cluster\n(ML Compute)" as GPU
}

package "🟡 Dependencias Medias" {
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "VITA\n(Veterinaria)" as VITA
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "MEMORIA\n(Fallecimiento)" as MEMORIA
    rectangle "RESCUE\n(Rescate)" as RESCUE
    rectangle "KAIFUKU\n(Rehab)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro)" as SHUTEN
}

package "🟢 Dependencias Bajas" {
    rectangle "TENPO\n(Instalaciones)" as TENPO
    rectangle "VAL\n(Vida Activa)" as VAL
}

UC05 --> KIZUSHI : "Sellar eventos\n+ Publicar DID\n+ LTV Archive"
UC05 --> SHUGO : "AuthN + AuthZ"
UC05 --> TSUNAGU : "Integraciones\nregulatorias"
UC05 --> MLService : "Inference ML"
UC05 --> EthicsAPI : "Auditoría ética"
UC05 --> HITO : "Validar propietario\n+ KYC revisores"
UC05 --> NOTIFY : "Notificaciones\n+ Alertas"
UC05 --> HOUSHI : "Validar Legal Hold"
UC05 --> KIZUNA : "ReBAC checks"
UC05 --> Scheduler : "Programar reasignación\n+ ajuste thresholds"
UC05 --> GPU : "Compute ML"
UC05 --> OMOTE : "Actualizar perfil\npúblico"

MLService --> GPU : "Compute inference"

VITA --> UC05 : "Consultar identidad"
MATCH --> UC05 : "Consultar identidad"
MEMORIA --> UC05 : "Actualizar estado"
RESCUE --> UC05 : "Consultar identidad"
KAIFUKU --> UC05 : "Consultar identidad"
SHUTEN --> UC05 : "Consultar historial"
TENPO --> UC05 : "Consultar identidad"
VAL --> UC05 : "Consultar identidad"

note right of UC05
  **UC con más dependencias:**
  - 5 dependencias críticas
  - 6 dependencias altas
  - 7 dependencias medias
  - 2 dependencias bajas
  Total: 20 dependencias
end note

note right of MLService
  **ML Model Service:**
  - Inference con GPU
  - Circuit breaker
  - Fallback a heurísticas
  - Ethics Board approval
end note

note right of EthicsAPI
  **Ethics Board API:**
  - Auditoría periódica
  - Multi-signature approval
  - Transparency reports
  - IEEE 7010 compliance
end note

note right of GPU
  **GPU Cluster:**
  - NVIDIA V100
  - Inference + training
  - Circuit breaker
  - Auto-scaling
end note

@enduml
```

### 5.3. Integraciones Específicas de UC05

| Motor | Integración Específica | Protocolo | SLA | Fallback |
|-------|------------------------|-----------|-----|----------|
| **KIZUSHI** | Sellado de eventos + DID Resolver + LTV Archive | gRPC + REST | < 500ms | Buffer + retry + DLQ |
| **TSUNAGU** | Validación SENASA + Stud Book + FEI | REST API | < 2000ms | Circuit breaker + fallback |
| **SHUGO** | AuthN + AuthZ + ReBAC | OIDC + SCIM + GraphQL | < 50ms | Token cache |
| **HITO** | Validación de propietario + KYC de revisores | REST + GraphQL | < 100ms | Cache local (15 min TTL) |
| **NOTIFY** | Notificaciones + alertas | Kafka + HTTPS | < 500ms async | Best effort + retry |
| **HOUSHI** | Validación/resolución de Legal Hold | REST + ZKP | < 2000ms | Fail-Closed + manual review |
| **ML Model Service** | Inference de ML para detección | gRPC | < 300ms | Fallback a reglas heurísticas |
| **GPU Cluster** | Compute para ML inference | CUDA/gRPC | < 100ms | Fallback a CPU |
| **Ethics Board API** | Auditoría ética + aprobación | REST | < 2000ms | Auditoría manual |
| **Job Scheduler** | Reasignación automática + ajuste de thresholds | REST | Variable | Distributed locks + retry |
| **OMOTE** | Actualización de perfil público | REST API | < 500ms | Skip si falla |

---

## 6. Matriz de Dependencias Completas

### 6.1. Dependencias Directas

| Dependencia | Tipo | Criticidad | SLA | Fallback | Owner |
|-------------|------|------------|-----|----------|-------|
| **PostgreSQL** | Base de datos | 🔴 Crítica | 99.99% | Read replicas | DBA Lead |
| **Redis** | Cache + circuit breakers + locks | 🟠 Alta | 99.9% | DB queries | SRE Lead |
| **Kafka** | Event streaming | 🔴 Crítica | 99.99% | Buffer local | SRE Lead |
| **SHUGO IAM** | Autenticación + autorización | 🔴 Crítica | 99.99% | Token cache | Security Lead |
| **KIZUSHI** | Audit trail + DID Resolver + PQC | 🔴 Crítica | 99.99% | Buffer + retry | SRE Lead |
| **ML Model Service** | Inference de ML | 🔴 Crítica | 99.9% | Reglas heurísticas | ML Engineer |
| **GPU Cluster** | Compute para ML | 🟠 Alta | 99.5% | CPU fallback | SRE Lead |
| **Ethics Board API** | Auditoría ética | 🔴 Crítica | 99% | Auditoría manual | Ethics Lead |
| **SENASA API** | Validación de microchip | 🔴 Crítica | 99.5% | Local validation + flag | Integration Lead |
| **Stud Book API** | Validación de UELN | 🟠 Alta | 99% | Local validation + flag | Integration Lead |
| **FEI API** | Validación de registro FEI | 🟡 Media | 99% | Local validation + flag | Integration Lead |
| **HOUSHI API** | Validación/resolución Legal Hold | 🟠 Alta | 99% | Fail-Closed + manual | Integration Lead |
| **HITO** | Validación de propietario + KYC | 🟠 Alta | 99.9% | Cache local | Integration Lead |
| **NOTIFY** | Notificaciones + alertas | 🟠 Alta | 99.5% | Best effort + retry | Integration Lead |
| **OMOTE** | Actualización de perfil público | 🟡 Media | 99% | Skip si falla | Integration Lead |
| **Job Scheduler** | Reasignación + ajuste thresholds | 🟠 Alta | 99.9% | Distributed locks + retry | SRE Lead |
| **S3 WORM** | Storage de LTV Archives | 🔴 Crítica | 99.999999999% | Local buffer | SRE Lead |
| **DID Resolver** | Publicación de DID definitivo | 🔴 Crítica | 99.99% | Queue for later | Crypto Lead |
| **TSA Provider** | Timestamps RFC 3161 | 🔴 Crítica | 99.99% | Backup TSA | Crypto Lead |
| **KMS (AWS/HSM)** | Key management | 🔴 Crítica | 99.99% | On-prem HSM | Security Lead |
| **UMA-01/02/03/04** | Integración bidireccional | 🔴 Crítica | 99.9% | Sin detección (degradación) | Integration Lead |

### 6.2. Dependencias Indirectas

| Dependencia | Tipo | Criticidad | Impacto | Mitigación |
|-------------|------|------------|---------|------------|
| **AWS us-east-1** | Infraestructura | 🔴 Crítica | Caída total | Multi-region failover |
| **CloudFlare CDN** | Performance | 🟡 Media | Latencia alta | Fallback a origin |
| **Datadog APM** | Monitoreo | 🟡 Media | Sin observabilidad | Prometheus + Grafana |
| **PagerDuty** | Alerting | 🟠 Alta | Sin alertas | Slack + email |
| **GitHub Actions** | CI/CD | 🟠 Alta | Sin deploys | GitLab CI backup |
| **SENASA Infrastructure** | Externo regulatorio | 🔴 Crítica | Sin validación oficial | Fallback local + flag |
| **Stud Book Infrastructure** | Externo regulatorio | 🟠 Alta | Sin validación oficial | Fallback local + flag |
| **FEI Infrastructure** | Externo regulatorio | 🟡 Media | Sin validación oficial | Fallback local + flag |
| **ML Model Registry** | ML Infrastructure | 🟠 Alta | Sin modelos disponibles | Fallback a versión anterior |
| **GPU Cluster Infrastructure** | ML Infrastructure | 🟠 Alta | ML lento | CPU fallback |
| **Ethics Board Members** | Gobernanza | 🟠 Alta | Sin aprobación | Backup approvers |

### 6.3. Matriz de Impacto de Cambios

| Cambio en UC05 | UCs Afectados | Motores Afectados | Impacto |
|----------------|---------------|-------------------|---------|
| **Cambiar formato de microchip (ISO 11784/11785)** | UC04, UMA-17 | TSUNAGU, SENASA | 🔴 Crítico |
| **Cambiar formato de UELN** | UC04, UMA-11, UMA-17 | TSUNAGU, Stud Books | 🔴 Crítico |
| **Cambiar máquina de estados de ML Model** | UC05, UMA-17, UMA-18 | ML Model Service, Ethics Board | 🔴 Crítico |
| **Cambiar validación SENASA** | UC04, UMA-17 | TSUNAGU, SENASA | 🟠 Alto |
| **Cambiar validación Stud Book** | UC04, UMA-11, UMA-17 | TSUNAGU, Stud Books | 🟠 Alto |
| **Cambiar validación FEI** | UC04 | TSUNAGU, FEI | 🟡 Medio |
| **Cambiar thresholds** | UC05 | ML Model Service, Ethics Board | 🟠 Alto |
| **Cambiar ML Model** | UC05, UMA-17 | ML Model Service, GPU Cluster | 🔴 Crítico |
| **Cambiar feedback loop** | UC05 | MLTrainingService | 🟠 Alto |
| **Cambiar Ethics Board approval** | UC05 | Ethics Board API | 🔴 Crítico |
| **Cambiar Unit of Work** | UC04, UC05 | PostgreSQL, Redis | 🔴 Crítico |
| **Cambiar optimistic locking** | UC04, UC05 | PostgreSQL | 🟠 Alto |
| **Cambiar append-only tables** | UC04, UC05, UMA-17, UMA-20 | KIZUSHI, PostgreSQL | 🔴 Crítico |
| **Cambiar circuit breakers** | UC04, UC05 | Redis, TSUNAGU, ML Model Service | 🟠 Alto |
| **Cambiar fallback regulatorio** | UC04, UC05, UMA-17 | TSUNAGU, SENASA, Stud Book, FEI | 🟠 Alto |
| **Cambiar ZKP para features ML** | UC05 | KIZUSHI, ML Model Service | 🔴 Crítico |
| **Cambiar differential privacy** | UC05 | MLTrainingService | 🟠 Alto |
| **Cambiar schema de detecciones** | UC05, UMA-01/02/03/04 | PostgreSQL | 🔴 Crítico |
| **Cambiar schema de audit trail** | UC05, UMA-17, UMA-20 | KIZUSHI, PostgreSQL | 🔴 Crítico |
| **Cambiar schema de ML models** | UC05 | ML Model Service, PostgreSQL | 🔴 Crítico |

---

## 7. Referencias Cruzadas con Documentos del EPIC 01

### 7.1. Documentos Maestros del EPIC 01

| # | Documento | Versión | Relación con UC05 |
|---|-----------|---------|-------------------|
| 00 | `00_README.md` | 1.0 | **Índice**: Visión y alcance del EPIC |
| 01 | `01_EPIC_Domain_Model.md` | 1.0 | **Modelo**: Entidades y VOs que UC05 gestiona (detección + resolución) |
| 02 | `02_Equine_Lifecycle_State_Model.md` | 1.0 | **Estados**: Estados del equino + 7 estados del ML Model |
| 03 | `03_Business_Rules_Catalog.md` | 1.0 | **Reglas**: BR-UMA-053 a BR-UMA-100 |
| 04 | `04_Identifier_Standards.md` | 1.0 | **Identificadores**: ISO 11784/11785, UELN, SENASA, FEI |
| 05 | `05_Data_Dictionary.md` | 1.0 | **Datos**: Estructura de tablas de detección/resolución |
| 06 | `06_API_Contract_OpenAPI.md` | 1.0 | **APIs**: 11 endpoints CRUD+ML |
| 07 | `07_Domain_Events_Contract.md` | 1.0 | **Eventos**: 7 eventos de dominio |
| 08 | `08_SHUGO_Authorization_Matrix.md` | 1.0 | **AuthZ**: Permisos uma:duplicado:* |
| 09 | `09_NFR_and_Performance_Targets.md` | 1.0 | **Performance**: SLAs y targets |
| 10 | `10_Privacy_Retention_LegalHold.md` | 1.0 | **Privacidad**: ZKP, differential privacy, audit trail |
| **10AI** | **`10_AI_Ethics_Standards.md`** | **1.0** | **🔴 Crítico para UC05**: IEEE 7010, NIST AI RMF, GDPR Art. 22 |
| 11 | `11_Import_Migration_Strategy.md` | 1.0 | **Migración**: Importación de identificadores legacy |
| 12 | `12_UX_Flows_and_Wireframes.md` | 1.0 | **UX**: Flujos CRUD+ML de gestión |
| 13 | `13_Test_Strategy_and_Acceptance.md` | 1.0 | **Tests**: Estrategia de testing |
| 14 | `14_Traceability_Matrix.md` | 1.0 | **Trazabilidad**: Matriz completa |
| 15 | `15_ADR_Register.md` | 1.0 | **ADRs**: 98 ADRs del EPIC + 10 de UC05 |
| 16 | `16_Risk_Register_and_Assumptions.md` | 1.0 | **Riesgos**: 60+ riesgos del EPIC + 12 de UC05 |

### 7.2. Documentos Específicos del UC05

| # | Documento | Versión | Propósito |
|---|-----------|---------|-----------|
| 01 | `01_Requirements_Specification.md` | 1.0 | 77 RFs + 87 RNFs + 20 REs específicos de UC05 |
| 02 | `02_Use_Case_Diagram.md` | 1.0 | 14 actores + 22 UCs relacionados |
| 03 | `03_Activity_Diagram.md` | 1.0 | ~60 pasos + 14+ swimlanes |
| 04 | `04_Initial_Domain_Model.md` | 1.0 | 1 AR + 7 entidades + 12 VOs |
| 05 | `05_State_Machine_Diagram.md` | 1.0 | 22 estados proceso + 12 estados detección + 7 estados ML Model |
| 06 | `06_Robustness_Diagram.md` | 1.0 | 14 boundaries + 28 controls + 8 entities |
| 07 | `07_Sequence_Diagram.md` | 1.0 | 180+ mensajes + 35 fragmentos |
| 08 | `08_Final_Class_Design.md` | 1.0 | ~100 clases + CRUD+ML managers |
| 09 | `09_Modern_Artifacts.md` | 1.0 | C4 + Event Storming + 3 User Journeys |
| 10 | `10_UC_Specific_Data_Model.md` | 1.0 | 11 tablas PostgreSQL + append-only |
| 11 | `11_UC_Specific_Security_Threats.md` | 1.0 | 35 amenazas STRIDE + 10 OWASP ML + 10 LINDDUN |
| 12 | `12_UC_Specific_Performance_Benchmarks.md` | 1.0 | Benchmarks completos + 6 operaciones CRUD+ML |
| 13 | **`13_EPIC_Context_and_Cross_References.md`** | **1.0** | **Este documento** |
| 14 | `14_Acceptance_Criteria_BDD.md` | 1.0 | 90+ escenarios BDD específicos de UC05 |

---

## 8. Referencias Cruzadas con Documentos de 00_Global

### 8.1. Categoría A: Fundacionales

| Documento | Relación con UC05 |
|-----------|-------------------|
| `Product_Vision.md` | Visión estratégica que UC05 implementa (integridad de identidad) |
| `Domain_Analysis.md` | Análisis de dominio que define entidades de detección/resolución |
| `Stakeholder_Map.md` | Actores: revisores, coordinadores, ML Engineers, Ethics Board, SENASA, Stud Books, FEI |
| `Glossary.md` | Términos específicos: detección, revisión, merge, desambiguación, feedback, threshold, circuit breaker |
| `Business_Model_Canvas.md` | Modelo de negocio que UC05 habilita |

### 8.2. Categoría B: Arquitectura

| Documento | Relación con UC05 |
|-----------|-------------------|
| `System_Architecture_Overview.md` | Arquitectura general del sistema |
| `UMA_Engine_Architecture.md` | Arquitectura específica del motor UMA |
| **`Regulatory_Services_Architecture.md`** | **Crítico para UC05**: SENASA, Stud Book, FEI |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura del motor de audit trail + DID Resolver |
| `HITO_Engine_Architecture.md` | Arquitectura del motor de actores (propietarios + KYC) |
| `SHUGO_Engine_Architecture.md` | Arquitectura del motor IAM |
| `HOUSHI_Engine_Architecture.md` | **Crítico para UC05**: Legal Hold resolution |
| `NOTIFY_Engine_Architecture.md` | Arquitectura de notificaciones + alertas |
| `OMOTE_Engine_Architecture.md` | Arquitectura de actualización de perfil público |
| **`ML_Services_Architecture.md`** | **Crítico para UC05**: ML Model Service, GPU Cluster, feedback loop |
| **`Ethics_Oversight_Architecture.md`** | **Crítico para UC05**: Ethics Board API, auditoría, aprobación |
| `Job_Scheduler_Architecture.md` | Arquitectura de reasignación automática + ajuste de thresholds |

### 8.3. Categoría C: Seguridad y Datos

| Documento | Relación con UC05 |
|-----------|-------------------|
| `Security_Threat_Model.md` | Modelo de amenazas global |
| **`Compliance_Framework.md`** | **Crítico para UC05**: ISO 11784/11785, UELN, SENASA, FEI, IEEE 7010, NIST AI RMF, GDPR Art. 22 |
| `Data_Strategy.md` | Estrategia global de datos |
| `HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración con SHUGO |
| **`Privacy_Framework.md`** | **Crítico para UC05**: ZKP, differential privacy, audit trail |
| **`Cryptographic_Standards.md`** | **Crítico para UC05**: PQC, LTV, ZKP |

### 8.4. Categoría D: Operaciones

| Documento | Relación con UC05 |
|-----------|-------------------|
| `Integration_Guide.md` | Guía de integración con sistemas regulatorios + ML + ética |
| `Disaster_Recovery_Plan.md` | Plan de recuperación ante desastres |
| `Crisis_Management_Protocol.md` | Protocolo de gestión de crisis |
| `FinOps_and_Cloud_Cost_Model.md` | Modelo de costos cloud |
| `Migration_Strategy.md` | Estrategia de migración global |
| `Monitoring_and_Observability.md` | Monitoreo y observabilidad |

### 8.5. Categoría E: Calidad y Diseño

| Documento | Relación con UC05 |
|-----------|-------------------|
| `API_Design_Standards.md` | Estándares de diseño de APIs |
| `Coding_Standards.md` | Estándares de código |
| `Testing_Strategy.md` | Estrategia global de testing |
| `Code_Review_Guidelines.md` | Guías de code review |
| `Dependency_Management.md` | Gestión de dependencias |
| `UX_UI_Design_Guidelines.md` | Guías de diseño UX/UI |
| `Documentation_Standards.md` | Estándares de documentación |
| `Definition_of_Done.md` | Definición de "terminado" |

### 8.6. Categoría F: Negocio y Ética

| Documento | Relación con UC05 |
|-----------|-------------------|
| `Business_Model_Canvas.md` | Modelo de negocio |
| **`Ethical_Framework.md`** | **Crítico para UC05**: marco ético (IEEE 7010, NIST AI RMF) |
| `Impact_Metrics_Framework.md` | Métricas de impacto |
| `SROI_Methodology.md` | Metodología SROI |

### 8.7. Categoría G: Gobierno Documental

| Documento | Relación con UC05 |
|-----------|-------------------|
| `01_Documentation_Standards.md` | Estándares de documentación |
| `02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| `03_Motor_Registry.md` | Registro de motores |
| `04_Master_UC_Registry.md` | Registro de UCs |
| `05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| `06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |
| `07_Documentation_Definition_of_Done.md` | DoD de documentación |
| `08_MVP_Roadmap_and_Release_Plan.md` | Roadmap MVP |
| **`09_Cryptographic_Standards.md`** | **Crítico para UC05**: estándares criptográficos (PQC, ZKP) |
| **`10_AI_Ethics_Standards.md`** | **Crítico para UC05**: ética en IA (IEEE 7010, NIST AI RMF) |
| **`11_Privacy_Retention_and_Consent_Framework.md`** | **Crítico para UC05**: framework de privacidad |

---

## 9. Referencias Cruzadas con Estándares Externos

### 9.1. Estándares Técnicos

| Estándar | Organización | URL | Aplicación en UC05 |
|----------|--------------|-----|-------------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Gestión de DID definitivo |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida post-resolución |
| **ISO 11784** | ISO | https://www.iso.org/standard/16416.html | **Crítico**: Formato de microchip (RFID) |
| **ISO 11785** | ISO | https://www.iso.org/standard/16417.html | **Crítico**: Protocolo de lectura de microchip |
| **UELN** | WAHO | https://www.waho.org/ | **Crítico**: Número de vida universal |
| **RFC 4122 (UUID)** | IETF | https://tools.ietf.org/html/rfc4122 | UUIDs v4 para IDs internos |
| **RFC 3161 (Timestamp)** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps TSA |
| **RFC 3126 (LTV)** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **CloudEvents 1.0** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | Documentación de APIs |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **OAuth 2.0** | IETF | https://oauth.net/2/ | Autenticación |
| **OIDC** | OpenID Foundation | https://openid.net/connect/ | Autenticación |
| **FHIR R4** | HL7 | http://hl7.org/fhir/R4/ | Interoperabilidad sanitaria |
| **SNOMED-CT** | SNOMED International | https://www.snomed.org/ | Terminología clínica |
| **LOINC** | Regenstrief Institute | https://loinc.org/ | Identificadores de laboratorio |

### 9.2. Estándares de Seguridad

| Estándar | Organización | URL | Aplicación en UC05 |
|----------|--------------|-----|-------------------|
| **NIST PQC (FIPS 203, 204, 205)** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **ISO 27002** | ISO | https://www.iso.org/standard/27002 | Controles de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22-right-not-to-be-subject-to-automated-decision-making/ | **Crítico**: Automated decisions (revisión humana obligatoria) |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25-data-protection-by-design-and-by-default/ | **Crítico**: Privacy by design (ZKP, differential privacy) |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Vulnerabilidades web |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **OWASP ML Security Top 10** | OWASP | https://owasp.org/www-project-machine-learning-security-top-10/ | **Crítico para UC05**: Vulnerabilidades de ML |

### 9.3. Estándares de Calidad

| Estándar | Organización | URL | Aplicación en UC05 |
|----------|--------------|-----|-------------------|
| **ISO 25010** | ISO | https://www.iso.org/standard/35733.html | Calidad de software |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **C4 Model** | Simon Brown | https://c4model.com/ | Arquitectura |

### 9.4. Estándares Regulatorios Específicos de UC05

| Estándar | Organización | URL | Aplicación en UC05 |
|----------|--------------|-----|-------------------|
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | **Crítico**: Bienestar animal, audit trail |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | **Crítico**: Identificación equina, microchip |
| **FEI Regulations** | FEI | https://inside.fei.org/ | **Crítico**: Competiciones ecuestres, registros |
| **Stud Book Standards** | Varios | — | **Crítico**: Registros genealógicos, UELN |
| **ISO 11784** | ISO | https://www.iso.org/standard/16416.html | **Crítico**: Microchips de animales |
| **ISO 11785** | ISO | https://www.iso.org/standard/16417.html | **Crítico**: Lectores de microchips |
| **W3C DID Resolution** | W3C | https://w3c-ccg.github.io/did-resolution/ | Resolución de DID definitivo |

### 9.5. Estándares de Criptografía y ZKP

| Estándar | Organización | URL | Aplicación en UC05 |
|----------|--------------|-----|-------------------|
| **zk-SNARKs** | StarkWare | https://starkware.co/ | ZKP para features ML |
| **zk-STARKs** | StarkWare | https://starkware.co/ | ZKP para features ML |
| **Circom** | 0xProject | https://circom.io/ | Circuitos ZKP |
| **SnarkJS** | 0xProject | https://github.com/iden3/snarkjs | ZKP en JavaScript |
| **liboqs** | Open Quantum Safe | https://openquantumsafe.org/ | PQC (ML-DSA-65, ML-KEM-1024) |
| **RFC 6962 (CT)** | IETF | https://tools.ietf.org/html/rfc6962 | Certificate Transparency (referencia) |

### 9.6. Estándares de Ética en IA

| Estándar | Organización | URL | Aplicación en UC05 |
|----------|--------------|-----|-------------------|
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | **Crítico**: Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | **Crítico**: AI risk management |
| **ISO/IEC 24029** | ISO | https://www.iso.org/standard/74286.html | ML assessment |
| **ISO/IEC 23894** | ISO | https://www.iso.org/standard/73517.html | AI risk management |
| **EU AI Act** | UE | https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai | AI regulation |
| **OECD AI Principles** | OECD | https://www.oecd.org/ai/principles/ | AI principles |
| **Montreal Declaration** | UdeM | https://montrealdeclaration-responsibleai.com/ | Responsible AI |
| **Asilomar AI Principles** | Future of Life | https://futureoflife.org/ai-principles/ | AI principles |

---

## 10. Mapa de Integración con Sistemas Externos

### 10.1. Sistemas Externos Críticos

| Sistema | Propósito | Protocolo | Autenticación | SLA | Fallback |
|---------|-----------|-----------|---------------|-----|----------|
| **SENASA** | Validación de microchip + notificación | REST API | API Key + OAuth 2.0 + mTLS | 99.5% | Local validation + flag |
| **Stud Books** | Validación de UELN + notificación | REST API | API Key + mTLS | 99% | Local validation + flag |
| **FEI** | Validación de registros FEI + notificación | REST API | API Key + OAuth 2.0 | 99% | Local validation + flag |
| **ML Model Service** | Inference de ML para detección | gRPC | mTLS + JWT | 99.9% | Reglas heurísticas |
| **GPU Cluster** | Compute para ML inference | CUDA/gRPC | mTLS | 99.5% | CPU fallback |
| **Ethics Board API** | Auditoría ética + aprobación | REST API | mTLS + Approval Tokens | 99% | Auditoría manual |
| **UMA-01/02/03/04** | Integración bidireccional | Event-driven + REST | mTLS + JWT | 99.9% | Sin detección |
| **Job Scheduler** | Reasignación + ajuste thresholds | REST interno | JWT + mTLS | 99.9% | Manual fallback |
| **Laboratorios DNA** | Certificados de parentesco post-resolución | REST API + File upload | API Key | 95% | Manual entry |
| **Aseguradoras** | Validación de pólizas post-resolución | REST API | OAuth 2.0 | 99% | Manual verification |
| **Veterinarias** | Historias clínicas post-resolución | FHIR API | OAuth 2.0 + mTLS | 99.5% | Manual entry |
| **TSA Provider** | Timestamps RFC 3161 | REST API | API Key + mTLS | 99.99% | Backup TSA |
| **KMS (AWS/HSM)** | Key management | REST API | IAM Roles | 99.99% | On-prem HSM |
| **DID Resolver (KIZUSHI)** | Publicación de DID definitivo | gRPC + REST | mTLS + JWT | 99.99% | Buffer + retry |

### 10.2. Diagrama de Integración

```plantuml
@startuml UC05_External_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Integración con Sistemas Externos — UC05 (疾風)

rectangle "🐎 HAYATE UMA (UC05)" as UMA

package "🏛️ Sistemas Gubernamentales Regulatorios" {
    rectangle "SENASA\n(Argentina)" as SENASA
    rectangle "FEI\n(Internacional)" as FEI
    rectangle "Stud Books\n(Varios países)" as StudBooks
}

package "⚖️ Sistemas Legales" {
    rectangle "HOUSHI\n(Denuncias + Legal Hold)" as HOUSHI
    rectangle "Fiscalías" as Fiscalias
    rectangle "Tribunales" as Tribunales
}

package "🔬 Sistemas Científicos" {
    rectangle "Laboratorios DNA" as DNALabs
    rectangle "Aseguradoras" as Insurance
}

package "🏥 Sistemas de Salud" {
    rectangle "Veterinarias\n(FHIR)" as Vets
    rectangle "Clínicas\nEspecializadas" as Clinics
}

package "🔐 Sistemas Criptográficos" {
    rectangle "TSA Provider\n(RFC 3161)" as TSA
    rectangle "KMS/HSM" as KMS
    rectangle "DID Resolver\n(KIZUSHI)" as DIDRes
}

package "🤖 Sistemas de ML" {
    rectangle "ML Model Service\n(Inference)" as MLService
    rectangle "GPU Cluster\n(Compute)" as GPU
}

package "⚖️ Sistemas Éticos" {
    rectangle "Ethics Board API\n(Auditoría + Aprobación)" as EthicsAPI
}

package "🔄 Sistemas Internos HAYATE" {
    rectangle "UMA-01/02/03/04\n(Integración Bidireccional)" as UMA_Others
    rectangle "Job Scheduler\n(Reasignación + Thresholds)" as Scheduler
}

UMA --> SENASA : "Validar microchip\n+ Notificar cambios"
UMA --> StudBooks : "Validar UELN\n+ Notificar cambios"
UMA --> FEI : "Validar registro FEI\n+ Notificar cambios"
UMA --> HOUSHI : "Validar/resolver\nLegal Hold"
UMA --> MLService : "Inference ML\n+ Feedback loop"
UMA --> GPU : "Compute ML"
UMA --> EthicsAPI : "Auditoría ética\n+ Aprobación"
UMA --> Scheduler : "Programar reasignación\n+ ajuste thresholds"
UMA --> DNALabs : "Certificados DNA"
UMA --> Insurance : "Validar pólizas"
UMA --> Vets : "Historias clínicas"
UMA --> Clinics : "Consultas especializadas"
UMA --> TSA : "Timestamps RFC 3161"
UMA --> KMS : "Key management"
UMA --> DIDRes : "Publicar DID definitivo"
UMA --> UMA_Others : "Integración bidireccional"

note right of SENASA
  **Criticidad:** 🔴 Crítica
  **SLA:** 99.5%
  **Fallback:** Local + flag
  **Regulatory:** SENASA Res. 211/2019
end note

note right of StudBooks
  **Criticidad:** 🟠 Alta
  **SLA:** 99%
  **Fallback:** Local + flag
  **Standard:** UELN (WAHO)
end note

note right of FEI
  **Criticidad:** 🟡 Media
  **SLA:** 99%
  **Fallback:** Local + flag
  **Regulatory:** FEI Regulations
end note

note right of MLService
  **Criticidad:** 🔴 Crítica
  **SLA:** 99.9%
  **Fallback:** Reglas heurísticas
  **Technology:** ML inference
end note

note right of GPU
  **Criticidad:** 🟠 Alta
  **SLA:** 99.5%
  **Fallback:** CPU (más lento)
  **Technology:** NVIDIA V100
end note

note right of EthicsAPI
  **Criticidad:** 🔴 Crítica
  **SLA:** 99%
  **Fallback:** Auditoría manual
  **Standard:** IEEE 7010, NIST AI RMF
end note

note right of UMA_Others
  **Criticidad:** 🔴 Crítica
  **SLA:** 99.9%
  **Fallback:** Sin detección
  **Integration:** Bidireccional
end note

note right of DIDRes
  **Criticidad:** 🔴 Crítica
  **SLA:** 99.99%
  **Fallback:** Buffer + retry
  **Standard:** W3C DID Core
end note

@enduml
```

### 10.3. Contratos de Integración

| Sistema | Contrato | Versión | Last Updated | Owner |
|---------|----------|---------|--------------|-------|
| **SENASA** | `SENASA_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead + Legal |
| **Stud Books** | `StudBook_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead |
| **FEI** | `FEI_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead |
| **HOUSHI** | `HOUSHI_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead + Legal |
| **ML Model Service** | `MLModelService_Integration_Contract.md` | 1.0 | 2026-12-16 | ML Lead + Integration Lead |
| **GPU Cluster** | `GPU_Cluster_Integration_Contract.md` | 1.0 | 2026-12-16 | SRE Lead + ML Lead |
| **Ethics Board API** | `EthicsBoard_Integration_Contract.md` | 1.0 | 2026-12-16 | Ethics Lead + Integration Lead |
| **UMA-01/02/03/04** | `UMA_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead |
| **Job Scheduler** | `JobScheduler_Integration_Contract.md` | 1.0 | 2026-12-16 | SRE Lead |
| **DID Resolver** | `DID_Resolver_Integration_Contract.md` | 1.0 | 2026-12-16 | Crypto Lead |
| **TSA Provider** | `TSA_Integration_Contract.md` | 1.0 | 2026-12-16 | Crypto Lead |
| **Veterinarias** | `FHIR_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead |
| **Laboratorios DNA** | `DNA_Lab_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead |

---

## 11. Glosario de Términos Específicos

### 11.1. Términos de Dominio Ecuestre

| Término | Definición | Ejemplo |
|---------|-----------|---------|
| **Detección** | Proceso de identificar posibles duplicados de identidad | "Detección de duplicado con score 0.87" |
| **Resolución** | Proceso de determinar si es duplicado y ejecutar merge o desambiguación | "Resolución de duplicado probable" |
| **Merge** | Fusión atómica de dos identidades de equinos | "Merge de equino primario y secundario" |
| **Desambiguación** | Determinación de que dos identificadores similares NO pertenecen al mismo equino | "Desambiguación con feedback al ML" |
| **Score de Similitud** | Valor entre 0.0 y 1.0 que indica qué tan similares son dos identificadores | "Score de 0.87 indica duplicado probable" |
| **Features ML** | Características extraídas de identificadores para ML inference | "Features de microchip, UELN, nombre, foto" |
| **Duplicado Exacto** | Dos identificadores con score > 0.95 | "Duplicado exacto bloquea vinculación" |
| **Duplicado Probable** | Dos identificadores con score 0.80-0.95 | "Duplicado probable requiere revisión manual" |
| **Threshold** | Umbral configurable para clasificación de duplicados | "Threshold exacto: 0.95, probable: 0.80" |
| **Feedback Loop** | Mecanismo de mejora continua del ML Model con feedback de revisores | "Feedback de revisores alimenta reentrenamiento" |
| **Circuit Breaker** | Patrón de resiliencia para APIs externas | "Circuit breaker para ML Model Service" |
| **Fallback Graceful** | Continuar con funcionalidad reducida ante fallo | "Fallback a reglas heurísticas si ML falla" |
| **Revisión Humana** | Proceso de revisión manual por humano con KYC validado | "Revisión humana obligatoria para duplicados probables" |
| **KYC** | Know Your Customer - validación de identidad del revisor | "Revisor debe tener KYC validado" |
| **Audit Trail** | Registro inmutable de todas las acciones | "Audit trail con firmas PQC + LTV" |
| **Supervisión Ética** | Auditoría periódica del ML Model por Ethics Board | "Supervisión ética cada 6 meses" |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria | "Validar microchip con SENASA" |
| **Stud Book** | Registro genealógico oficial de una raza | "Validar UELN con Stud Book" |
| **FEI** | Fédération Équestre Internationale | "Validar registro FEI" |
| **HOUSHI** | Motor de gestión de denuncias y Legal Hold | "Validar denuncia con HOUSHI" |
| **UELN** | Universal Equine Life Number | "ARG001234567890" |
| **Microchip ISO 11784/11785** | Identificador físico de animal | "032123456789012" |
| **Checksum Luhn** | Algoritmo de validación de números | "Validar microchip con Luhn" |
| **DID Definitivo** | Decentralized Identifier del equino | "did:hayate:550e8400-..." |
| **ZKP** | Zero-Knowledge Proof | "ZKP para features ML" |
| **Differential Privacy** | Técnica de privacidad para ML training | "DP-SGD con epsilon 1.0" |
| **PQC** | Post-Quantum Cryptography | "Firma ML-DSA-65" |
| **LTV** | Long-Term Validation | "LTV Archive en KIZUSHI WORM" |
| **WORM** | Write Once Read Many | "S3 Object Lock" |

### 11.2. Términos Técnicos

| Término | Definición | Aplicación en UC05 |
|---------|-----------|-------------------|
| **Aggregate Root** | Entidad principal que controla transacciones | Equino (con detección + resolución) |
| **Entity** | Objeto con identidad única | DeteccionDuplicado, MLModel |
| **Value Object** | Objeto inmutable sin identidad propia | ScoreSimilitud, Features, Threshold |
| **Domain Event** | Evento que representa un cambio de estado | DuplicadoDetectado, IdentidadesFusionadas |
| **Unit of Work** | Patrón para agrupar operaciones atómicas | Transacción ACID de merge |
| **Optimistic Locking** | Control de concurrencia sin bloqueos | Campo `version` en detecciones |
| **Append-Only** | Tabla inmutable (solo INSERT) | `audit_entries`, `ml_metrics` |
| **Circuit Breaker** | Patrón de resiliencia | MLInferenceService, SENASAValidator |
| **Fallback Graceful** | Continuar con funcionalidad reducida | HeuristicRulesService |
| **Fail-Closed** | Bloquear ante fallo | Legal Hold validation |
| **Fail-Open** | Permitir ante fallo (con flag) | Regulatory validation |
| **Idempotency Key** | Clave para prevenir duplicados | POST /v1/duplicados/detectar |
| **Rate Limiting** | Límite de requests por tiempo | API Gateway |
| **Soft Delete** | Eliminación lógica (no física) | Columna `deleted_at` |
| **RLS** | Row Level Security | PostgreSQL multi-tenant |
| **CTE** | Common Table Expression | Query optimization |
| **GIN Index** | Generalized Inverted Index | JSONB queries |
| **B-Tree Index** | Balanced Tree Index | Primary keys, foreign keys |
| **mTLS** | Mutual TLS | Integraciones regulatorias + ML |
| **ZKP** | Zero-Knowledge Proof | Features ML |
| **PQC** | Post-Quantum Cryptography | ML-DSA-65, ML-KEM-1024 |
| **LTV** | Long-Term Validation | RFC 3126 |
| **WORM** | Write Once Read Many | S3 Object Lock |
| **DID** | Decentralized Identifier | W3C standard |
| **VC** | Verifiable Credential | Pasaporte de Vida |
| **CloudEvents** | Formato estándar de eventos | CNCF standard |
| **OpenAPI** | Documentación de APIs | 3.0 specification |
| **JSON Schema** | Validación de JSON | Draft 2020-12 |
| **OAuth 2.0** | Autenticación | IETF standard |
| **OIDC** | OpenID Connect | Autenticación |
| **SCIM** | System for Cross-domain Identity Management | HITO integration |
| **OPA** | Open Policy Agent | Authorization policies |
| **ReBAC** | Relationship-Based Access Control | SHUGO KIZUNA |
| **RBAC** | Role-Based Access Control | SHUGO TORII |
| **ABAC** | Attribute-Based Access Control | SHUGO TORII |
| **Event Sourcing** | Patrón de persistencia basado en eventos | KIZUSHI WORM |
| **CQRS** | Command Query Responsibility Segregation | Read/Write separation |
| **Saga Pattern** | Transacciones distribuidas | Unit of Work |
| **Outbox Pattern** | Publicación confiable de eventos | Kafka integration |
| **Dead Letter Queue** | Cola de mensajes fallidos | Event publishing |
| **Exponential Backoff** | Reintentos con espera creciente | Retry logic |
| **Bulkhead Pattern** | Aislamiento de fallos | Connection pooling |
| **Retry Pattern** | Reintentos automáticos | External APIs |
| **Cache-Aside** | Patrón de caching | Redis integration |
| **Write-Through** | Escritura simultánea cache + DB | Redis + PostgreSQL |
| **DP-SGD** | Differentially Private Stochastic Gradient Descent | ML training |
| **Adversarial Training** | Entrenamiento con ejemplos adversarios | ML robustez |
| **Model Quantization** | Reducción de precisión del modelo | INT8 para inference |
| **TensorRT** | Optimizador de NVIDIA para inference | GPU acceleration |
| **Multi-Signature** | Múltiples firmas para aprobación | Ethics Board |
| **Consensus Mechanism** | Mecanismo de consenso entre múltiples partes | Feedback validation |
| **Anomaly Detection** | Detección de valores atípicos | Feedback anomalies |
| **Bias Detection** | Detección de sesgos en ML | Fairness testing |
| **Transparency Report** | Reporte público de decisiones ML | Ethics oversight |

### 11.3. Términos de Negocio

| Término | Definición | Métrica |
|---------|-----------|---------|
| **MVP** | Minimum Viable Product | 162 UCs (64.5% del total) |
| **SROI** | Social Return on Investment | 45.8:1 (año 5) |
| **MRR** | Monthly Recurring Revenue | USD 150K (año 5) |
| **CAC** | Customer Acquisition Cost | USD 1,000 (santuario) |
| **LTV** | Lifetime Value | USD 10,000 (santuario) |
| **NPS** | Net Promoter Score | > 65 (año 3) |
| **Churn Rate** | Tasa de cancelación | < 5% anual |
| **Break-even** | Punto de equilibrio | Mes 30 (426 santuarios) |
| **Moat** | Ventaja competitiva sostenible | 4 moats (crypto, data, network, regulatory) |
| **Detección Rate** | % de duplicados detectados | Target: 95% |
| **Resolución Rate** | % de duplicados resueltos | Target: 95% |
| **ML Accuracy** | Precisión del ML Model | Target: > 0.95 |
| **ML Fairness** | Ausencia de bias en ML | Target: > 0.90 |
| **Feedback Rate** | % de feedback recibido | Target: > 80% |
| **Ethics Approval Rate** | % de modelos aprobados | Target: 100% |
| **Audit Trail Integrity** | % de audit trail inmutable | Target: 100% |
| **Unit of Work Success Rate** | % de transacciones ACID exitosas | Target: 99.99% |
| **Append-Only Integrity Rate** | % de tablas append-only sin modificaciones | Target: 100% |
| **Optimistic Locking Conflict Rate** | % de conflictos de version | Target: < 1% |
| **Circuit Breaker Activation Rate** | % de activaciones de circuit breaker | Target: < 5% |
| **Fallback Activation Rate** | % de activaciones de fallback | Target: < 10% |
| **UMA-05 Detection Rate** | % de duplicados detectados | Target: 95% |
| **Job Scheduler Success Rate** | % de reasignaciones/ajustes ejecutados | Target: 99% |

---

## 12. ADRs de Contexto e Integración

### 12.1. ADR-CTX-UC05-001: UC05 como Sistema de Integridad del EPIC

- **Estado**: ✅ Accepted
- **Contexto:** UC05 es el sistema de integridad de identidad del ecosistema HAYATE, responsable de garantizar que cada equino tenga una identidad única y verificable.
- **Decisión**: Modelar UC05 como sistema de integridad con integración bidireccional con todos los UCs de creación/gestión de identidad (UMA-01, 02, 03, 04).
- **Consecuencias:**
  - ✅ Cobertura completa del ciclo de vida de identidad
  - ✅ Validación temprana de arquitectura de integridad
  - ✅ Riesgo mitigado de dependencias circulares
  - ⚠️ Mayor complejidad de Sprint 5-6
  - ⚠️ Requiere coordinación estrecha entre equipos de UC01/02/03/04 y UC05
  - ⚠️ Presión sobre equipo de UC05

### 12.2. ADR-CTX-UC05-002: Detección en Dos Niveles (Exacto vs. Probable)

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados tiene diferentes niveles de certeza que requieren diferentes acciones.
- **Decisión**: Implementar detección en dos niveles: exacto (score > 0.95) con bloqueo automático, y probable (score 0.80-0.95) con revisión manual.
- **Consecuencias:**
  - ✅ Bloqueo automático de duplicados ciertos
  - ✅ Revisión humana de casos ambiguos
  - ✅ Balance entre automatización y supervisión humana
  - ⚠️ Requiere ML Model con alta accuracy
  - ⚠️ Necesita revisores humanos capacitados
  - ⚠️ Costo de revisión manual

### 12.3. ADR-CTX-UC05-003: ML Model como Componente Central con Fallback

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model es el componente central para detección de duplicados, pero puede fallar.
- **Decisión**: Implementar ML Model como detector principal, con fallback a reglas heurísticas cuando ML no está disponible.
- **Consecuencias:**
  - ✅ Alta accuracy con ML
  - ✅ Resiliencia ante fallos de ML
  - ✅ Continuidad del servicio
  - ⚠️ Reglas heurísticas tienen menor accuracy
  - ⚠️ Requiere mantenimiento de dos sistemas
  - ⚠️ Posible inconsistencia entre ML y reglas

### 12.4. ADR-CTX-UC05-004: Revisión Humana Obligatoria para Duplicados Probables

- **Estado**: ✅ Accepted
- **Contexto:** GDPR Art. 22 requiere supervisión humana para decisiones automatizadas significativas.
- **Decisión**: Implementar revisión humana obligatoria para todos los duplicados probables antes de cualquier acción.
- **Consecuencias:**
  - ✅ Cumplimiento GDPR Art. 22
  - ✅ Decisiones más precisas
  - ✅ Accountability clara
  - ⚠️ Requiere revisores humanos
  - ⚠️ Latencia en resolución
  - ⚠️ Costo de personal

### 12.5. ADR-CTX-UC05-005: Merge Atómico de Identidades

- **Estado**: ✅ Accepted
- **Contexto:** El merge de identidades es una operación crítica que debe ser atómica para mantener integridad.
- **Decisión**: Implementar merge como transacción atómica con rollback automático si falla.
- **Consecuencias:**
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 12.6. ADR-CTX-UC05-006: Feedback Loop para ML Model

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model necesita mejorar continuamente con feedback de revisores humanos.
- **Decisión**: Implementar feedback loop donde decisiones de revisores alimentan el entrenamiento del ML Model.
- **Consecuencias:**
  - ✅ ML Model mejora continuamente
  - ✅ Reducción de falsos positivos/negativos
  - ✅ Adaptación a casos específicos
  - ⚠️ Requiere versionado de modelos
  - ⚠️ Necesita validación de feedback
  - ⚠️ Riesgo de overfitting

### 12.7. ADR-CTX-UC05-007: Audit Trail Inmutable con PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser auditables e inmutables.
- **Decisión**: Implementar audit trail inmutable con firmas PQC + LTV en KIZUSHI WORM.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 12.8. ADR-CTX-UC05-008: Thresholds Configurables por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Diferentes tipos de identificadores tienen diferentes características y requieren diferentes thresholds.
- **Decisión**: Implementar thresholds configurables por tipo de identificador (microchip, UELN, nombre, foto, etc.).
- **Consecuencias:**
  - ✅ Optimización por tipo
  - ✅ Flexibilidad de configuración
  - ✅ Mejor accuracy
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere administración
  - ⚠️ Posible inconsistencia entre tipos

### 12.9. ADR-CTX-UC05-009: Supervisión Ética por Ethics Board

- **Estado**: ✅ Accepted
- **Contexto:** El uso de ML para detección de duplicados requiere supervisión ética.
- **Decisión**: Implementar supervisión del Ethics Board con revisión periódica del ML Model y sus decisiones.
- **Consecuencias:**
  - ✅ Cumplimiento ético
  - ✅ Transparencia
  - ✅ Accountability
  - ⚠️ Requiere Ethics Board activo
  - ⚠️ Tiempo de aprobación
  - ⚠️ Costo de supervisión

### 12.10. ADR-CTX-UC05-010: Integración Bidireccional con UCs

- **Estado**: ✅ Accepted
- **Contexto:** UC05 debe integrarse con UMA-01, 02, 03, 04 para detección en tiempo real.
- **Decisión**: Implementar integración bidireccional: UCs llaman a UC05 para detección, UC05 notifica a UCs de bloqueos.
- **Consecuencias:**
  - ✅ Detección en tiempo real
  - ✅ Prevención de duplicados
  - ✅ Integridad del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

---

## 13. Riesgos de Integración y Contexto

### 13.1. Matriz de Riesgos de Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-INT-UC05-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-INT-UC05-002** | Stud Book no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-INT-UC05-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-INT-UC05-004** | ML Model Service no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | ML Lead |
| **RISK-INT-UC05-005** | GPU Cluster tiene downtime | 2 | 4 | 8 | Multi-GPU + CPU fallback | SRE Lead |
| **RISK-INT-UC05-006** | Ethics Board API tiene downtime | 2 | 5 | 10 | Multi-region + auditoría manual | Ethics Lead |
| **RISK-INT-UC05-007** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-INT-UC05-008** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-INT-UC05-009** | DID Resolver tiene latency alta | 3 | 4 | 12 | Caching + async publication | Crypto Lead |
| **RISK-INT-UC05-010** | TSA Provider no disponible | 2 | 5 | 10 | Backup TSA + caching | Crypto Lead |
| **RISK-INT-UC05-011** | Redis cache se satura | 3 | 3 | 9 | Eviction policy + monitoring | SRE Lead |
| **RISK-INT-UC05-012** | Kafka pierde eventos bajo carga | 2 | 4 | 8 | At-least-once + idempotency | SRE Lead |

### 13.2. Riesgos de Contexto

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC05-001** | UC05 se atrasa y bloquea UCs posteriores | 3 | 5 | 15 | Parallel development + mock interfaces | Product Owner |
| **RISK-CTX-UC05-002** | Requisitos regulatorios cambian frecuentemente | 4 | 3 | 12 | Change control board + impact analysis | Legal Counsel |
| **RISK-CTX-UC05-003** | Requisitos éticos cambian frecuentemente | 3 | 4 | 12 | Ethics Board review + flexible architecture | Ethics Lead |
| **RISK-CTX-UC05-004** | Equipo no tiene expertise en ML | 3 | 4 | 12 | Hiring + training + external audit | CTO |
| **RISK-CTX-UC05-005** | Equipo no tiene expertise en circuit breakers | 2 | 4 | 8 | Training + pair programming | Tech Lead |
| **RISK-CTX-UC05-006** | Equipo no tiene expertise en ZKP | 2 | 5 | 10 | Training + external consultant | Crypto Lead |
| **RISK-CTX-UC05-007** | Stakeholders no entienden ML lifecycle | 4 | 3 | 12 | Education + demos + documentation | Product Owner |
| **RISK-CTX-UC05-008** | SENASA no acepta DID definitivo como identidad válida | 3 | 4 | 12 | Dual identity (DID + código caso) | Partnerships Lead |
| **RISK-CTX-UC05-009** | ISO 11784/11785 cambia requisitos de microchip | 2 | 5 | 10 | Legal monitoring + flexible config | Legal Counsel |
| **RISK-CTX-UC05-010** | UELN standard cambia formato | 2 | 4 | 8 | Versioned validation + backward compatibility | Integration Lead |

### 13.3. Riesgos Específicos de ML

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-ML-UC05-001** | ML Model tiene accuracy < 0.95 | 3 | 5 | 15 | Testing exhaustivo + fallback a reglas | ML Engineer |
| **RISK-ML-UC05-002** | ML Model tiene bias | 2 | 5 | 10 | Fairness testing + Ethics Board review | ML Engineer + Ethics |
| **RISK-ML-UC05-003** | ML poisoning attack | 2 | 5 | 10 | Adversarial testing + input validation | Security Lead |
| **RISK-ML-UC05-004** | Falsos positivos altos | 3 | 3 | 9 | Ajuste de thresholds + revisión humana | ML Engineer |
| **RISK-ML-UC05-005** | Falsos negativos altos | 3 | 3 | 9 | Ajuste de thresholds + detección secundaria | ML Engineer |
| **RISK-ML-UC05-006** | ML Model no disponible | 3 | 4 | 12 | Fallback a reglas heurísticas | SRE Lead |
| **RISK-ML-UC05-007** | GPU Cluster no disponible | 2 | 4 | 8 | Fallback a CPU (más lento) | SRE Lead |
| **RISK-ML-UC05-008** | Feedback loop no mejora ML Model | 3 | 4 | 12 | Monitoring + alerting + manual retraining | ML Engineer |
| **RISK-ML-UC05-009** | Dataset de entrenamiento insuficiente | 3 | 4 | 12 | Data augmentation + active learning | ML Engineer |
| **RISK-ML-UC05-010** | Differential privacy degrada accuracy | 3 | 3 | 9 | Ajuste de epsilon/delta + más datos | ML Engineer |

---

## 14. Roadmap de Evolución del Contexto

### 14.1. Fases de Evolución

| Fase | Período | Cambios de Contexto | Impacto en UC05 |
|------|---------|---------------------|-----------------|
| **Fase 1: Fundación** | Meses 1-4 | UC01 + UC02 + UC03 + UC04 + UC05 completos + 8 UCs críticos MVP | UC05 estable |
| **Fase 2: Core** | Meses 5-9 | 7 UCs Fase 2 + integraciones regulatorias completas | UC05 extendido |
| **Fase 3: Expansión** | Meses 10-14 | 1 UC Fase 3 + multi-región | UC05 escalado |
| **Fase 4: Escala** | Meses 15-18 | AI Platform + marketplace | UC05 optimizado |
| **Fase 5: Madurez** | Meses 19-24 | ISO 27001 + SOC 2 + B-Corp | UC05 certificado |

### 14.2. Evolución de Integraciones Regulatorias

| Integración | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|-------------|--------|--------|--------|--------|--------|
| **SENASA** | API v1 + fallback | API v2 + webhook | API v3 + real-time | API v4 + AI validation | Certified |
| **Stud Books** | API v1 + fallback | API v2 + bulk | API v3 + real-time | API v4 + AI validation | Certified |
| **FEI** | No | Manual | API v1 | API v2 + real-time | Certified |
| **HOUSHI** | Manual + ZKP | API v1 + ZKP | API v2 + real-time | API v3 + AI | Certified |
| **ML Model Service** | ML básico | ML avanzado | Multi-model | Quantum-safe | Certified |
| **GPU Cluster** | Single GPU | Multi-GPU | Multi-region | Multi-cloud | Certified |
| **Ethics Board API** | MVP | Stable | Multi-platform | AI-powered | Certified |
| **DID Resolver** | KIZUSHI basic | KIZUSHI v2 | Multi-resolver | Universal resolver | Certified |
| **TSA Provider** | Single provider | Multi-provider | AI timestamp | Quantum-safe | Certified |
| **Veterinarias** | No | Manual | FHIR v1 | FHIR v2 + real-time | Certified |
| **Laboratorios DNA** | No | Manual | API v1 | API v2 + real-time | Certified |

### 14.3. Evolución de Dependencias

| Dependencia | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|-------------|--------|--------|--------|--------|--------|
| **PostgreSQL** | Single instance | Primary + replica | Multi-region | Sharded | Certified |
| **Redis** | Single instance | Cluster | Multi-region | Sharded | Certified |
| **Kafka** | Single cluster | Multi-cluster | Multi-region | Multi-cloud | Certified |
| **KIZUSHI** | Single instance | Cluster | Multi-region | Multi-cloud | Certified |
| **SHUGO** | Single instance | Cluster | Multi-region | Multi-cloud | Certified |
| **HOUSHI** | MVP | Stable | Multi-platform | AI-powered | Certified |
| **SENASA API** | v1 | v2 | v3 | v4 | Certified |
| **Stud Book API** | v1 | v2 | v3 | v4 | Certified |
| **FEI API** | No | Manual | v1 | v2 | Certified |
| **ML Model Service** | ML básico | ML avanzado | Multi-model | Quantum-safe | Certified |
| **GPU Cluster** | Single | Distributed | Multi-region | Multi-cloud | Certified |
| **Circuit Breakers** | Redis state | Multi-Redis | Multi-region | Multi-cloud | Certified |

### 14.4. Evolución de Particularidades de UC05

| Particularidad | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|----------------|--------|--------|--------|--------|--------|
| **Detección dos niveles** | Básico | Avanzado | Multi-nivel | AI-powered | Certified |
| **Validación regulatoria** | SENASA + Stud Book | + FEI | Multi-country | AI validation | Certified |
| **Revisión humana** | Básica | Con ZKP | Multi-level | AI-assisted | Certified |
| **Merge atómico** | Básico | Con validación | Multi-step | AI-optimized | Certified |
| **Desambiguación** | Básica | Con feedback | Multi-step | AI-assisted | Certified |
| **Feedback loop** | Básico | Avanzado | Multi-source | Quantum-safe | Certified |
| **Thresholds** | Fijos | Configurables | Auto-ajustables | AI-optimized | Certified |
| **Circuit breakers** | 3 organismos | 5 organismos | 10 organismos | 15 organismos | Certified |
| **Fallback regulatorio** | Local + flag | ML fallback | Predictive | Auto-recovery | Certified |
| **ML Model integration** | Exact match | Fuzzy match | ML-based | Quantum-safe | Certified |
| **Publication firewall** | Básico | Avanzado | Multi-level | AI-powered | Certified |
| **ZKP para features** | No | Básico | Avanzado | Multi-proof | Certified |
| **Differential Privacy** | No | Básico | Avanzado | Multi-mechanism | Certified |
| **Ethics oversight** | No | Básico | Avanzado | AI-assisted | Certified |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Secciones Relevantes |
|-----------|---------------------|
| `00_README.md` | Visión, alcance, principios |
| `01_EPIC_Domain_Model.md` | Entidades, VOs, invariantes |
| `02_Equine_Lifecycle_State_Model.md` | Estados, transiciones |
| `03_Business_Rules_Catalog.md` | Reglas de negocio |
| `04_Identifier_Standards.md` | ISO 11784/11785, UELN, SENASA, FEI |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | Endpoints, schemas |
| `07_Domain_Events_Contract.md` | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | Permisos, roles |
| `09_NFR_and_Performance_Targets.md` | SLAs, targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad, retención, Legal Hold |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF, GDPR Art. 22 |
| `11_Import_Migration_Strategy.md` | Migración de datos |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Estrategia de testing |
| `14_Traceability_Matrix.md` | Trazabilidad |
| `15_ADR_Register.md` | ADRs del EPIC |
| `16_Risk_Register_and_Assumptions.md` | Riesgos del EPIC |

### 15.2. Documentos de 00_Global

| Documento | Secciones Relevantes |
|-----------|---------------------|
| `Product_Vision.md` | Visión estratégica |
| `Domain_Analysis.md` | Análisis de dominio |
| `Stakeholder_Map.md` | Actores y necesidades |
| `Glossary.md` | Términos globales |
| `System_Architecture_Overview.md` | Arquitectura general |
| `UMA_Engine_Architecture.md` | Arquitectura de UMA |
| **`Regulatory_Services_Architecture.md`** | **Crítico**: SENASA, Stud Book, FEI |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura de KIZUSHI + DID Resolver |
| `HITO_Engine_Architecture.md` | Arquitectura de HITO |
| `SHUGO_Engine_Architecture.md` | Arquitectura de SHUGO |
| `HOUSHI_Engine_Architecture.md` | **Crítico**: Legal Hold resolution |
| `NOTIFY_Engine_Architecture.md` | Arquitectura de notificaciones |
| `OMOTE_Engine_Architecture.md` | Arquitectura de perfil público |
| **`ML_Services_Architecture.md`** | **Crítico**: ML Model Service, GPU Cluster |
| **`Ethics_Oversight_Architecture.md`** | **Crítico**: Ethics Board API, auditoría |
| `Job_Scheduler_Architecture.md` | Arquitectura de reasignación + ajuste thresholds |
| `Security_Threat_Model.md` | Modelo de amenazas |
| **`Compliance_Framework.md`** | **Crítico**: ISO 11784/11785, UELN, SENASA, FEI, IEEE 7010, NIST AI RMF |
| `Data_Strategy.md` | Estrategia de datos |
| **`Privacy_Framework.md`** | **Crítico**: Marco de privacidad |
| `Integration_Guide.md` | Guía de integración |
| `Disaster_Recovery_Plan.md` | Plan de DR |
| `Crisis_Management_Protocol.md` | Protocolo de crisis |
| `FinOps_and_Cloud_Cost_Model.md` | Modeloo de costos |
| `Migration_Strategy.md` | Estrategia de migración |
| `Monitoring_and_Observability.md` | Monitoreo |
| `API_Design_Standards.md` | Estándares de APIs |
| `Coding_Standards.md` | Estándares de código |
| `Testing_Strategy.md` | Estrategia de testing |
| `Code_Review_Guidelines.md` | Guías de review |
| `Dependency_Management.md` | Gestión de dependencias |
| `UX_UI_Design_Guidelines.md` | Guías de UX/UI |
| `Documentation_Standards.md` | Estándares de documentación |
| `Definition_of_Done.md` | DoD |
| `Business_Model_Canvas.md` | Modelo de negocio |
| **`Ethical_Framework.md`** | **Crítico**: Marco ético |
| `Impact_Metrics_Framework.md` | Métricas de impacto |
| `SROI_Methodology.md` | Metodología SROI |
| `01_Documentation_Standards.md` | Estándares de docs |
| `02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| `03_Motor_Registry.md` | Registro de motores |
| `04_Master_UC_Registry.md` | Registro de UCs |
| `05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| `06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |
| `07_Documentation_Definition_of_Done.md` | DoD de docs |
| `08_MVP_Roadmap_and_Release_Plan.md` | Roadmap MVP |
| **`09_Cryptographic_Standards.md`** | **Crítico**: PQC, ZKP |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| **`11_Privacy_Retention_and_Consent_Framework.md`** | **Crítico**: Framework de privacidad |

### 15.3. Otros UCs del EPIC 01

| UC | Relación con UC05 |
|----|-------------------|
| **UMA-01** | Bidireccional (detección en creación) |
| **UMA-02** | Bidireccional (detección en creación NN) |
| **UMA-03** | Bidireccional (detección en regularización) |
| **UMA-04** | Bidireccional (detección en vinculación) |
| **UMA-05** | — |
| **UMA-06** | Consecuente (registro de nacimientos) |
| **UMA-07** | Relacionado (importación masiva de NN legacy) |
| **UMA-08** | Consecuente (actualización de reseña gráfica) |
| **UMA-09** | Consecuente (gestión de nombres y alias) |
| **UMA-10** | Consecuente (actualización de atributos) |
| **UMA-11** | Consecuente (genealogía vía UELN) |
| **UMA-12** | Consecuente (gestión de multimedia) |
| **UMA-13** | Consecuente (documentos de propiedad) |
| **UMA-14** | Consecuente (búsqueda por identificadores) |
| **UMA-15** | Consecuente (consulta de perfil integral) |
| **UMA-16** | Consecuente (visibilidad y privacidad) |
| **UMA-17** | Consecuente (Pasaporte de Vida requiere IDs verificados) |
| **UMA-18** | Consecuente (transiciones de estado vital) |
| **UMA-19** | Consecuente (archivado y restauración) |
| **UMA-20** | Relacionado (Legal Hold bloquea gestión) |

### 15.4. Otros Motores

| Motor | Relación con UC05 |
|-------|-------------------|
| **UMA** | Motor propietario |
| **KIZUSHI** | Audit trail + sellado PQC + DID Resolver |
| **HITO** | Validación de propietario + KYC |
| **SHUGO** | Autenticación + autorización |
| **NOTIFY** | Notificaciones + alertas |
| **OMOTE** | Actualización de perfil público |
| **ML Model Service** | **Crítico**: Inference de ML |
| **GPU Cluster** | **Crítico**: Compute para ML |
| **Ethics Board API** | **Crítico**: Auditoría ética |
| **Job Scheduler** | **Crítico**: Reasignación + ajuste thresholds |
| **VITA** | Consulta de identidad post-resolución |
| **RESCUE** | Consulta de identidad post-rescate |
| **KAIFUKU** | Consulta de identidad post-rehabilitación |
| **MATCH** | Consulta de identidad post-resolución |
| **SHŪTEN** | Consulta de historial post-resolución |
| **MEMORIA** | Actualización de estado post-resolución |
| **TENPO** | Consulta de identidad post-resolución |
| **HOUSHI** | **Crítico**: Validación/resolución de Legal Hold |
| **TSUNAGU** | **Crítico**: Integraciones regulatorias externas |
| **KIDŌ** | No aplica (UC05 requiere online) |
| **KIZUNA** | ReBAC + relaciones |
| **VAL** | Consulta de identidad post-resolución |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del documento de contexto y referencias cruzadas con contexto del EPIC 01, posición del UC05, relaciones con 19 UCs, relaciones con 19 motores, matriz de dependencias, referencias cruzadas con 17 documentos del EPIC, 61 documentos de 00_Global, 30+ estándares externos, mapa de integración con 14+ sistemas externos regulatorios/ML/éticos, glosario de 90+ términos, 10 ADRs de contexto, 22 riesgos (12 integración + 10 contexto), roadmap de evolución y referencias cruzadas completas |

---

## 17. Anexos

- **Anexo A:** Mapa Completo de Dependencias (JSON)
- **Anexo B:** Glosario Completo de Términos (PDF)
- **Anexo C:** Lista de Contactos de Integración Regulatoria (CSV)
- **Anexo D:** Contratos de Integración con Sistemas Regulatorios
- **Anexo E:** Matriz RACI para UC05
- **Anexo F:** Lista de Stakeholders del UC05
- **Anexo G:** Calendario de Reviews y Aprobaciones Regulatorias
- **Anexo H:** Lista de Decisiones Pendientes
- **Anexo I:** Lista de Riesgos Abiertos
- **Anexo J:** Lista de Supuestos Validados
- **Anexo K:** Lista de Dependencias Críticas Regulatorias
- **Anexo L:** Lista de Integraciones Regulatorias Planificadas
- **Anexo M:** Lista de Estándares Regulatorios Aplicables
- **Anexo N:** Lista de Regulaciones Aplicables (Ley 14.346, SENASA, FEI, ISO 11784/11785, UELN)
- **Anexo O:** Lista de Certificaciones Requeridas
- **Anexo P:** Regulatory Services Architecture Documentation
- **Anexo Q:** ML Lifecycle Documentation
- **Anexo R:** Ethics Oversight Documentation
- **Anexo S:** Feedback Loop Design Document
- **Anexo T:** Circuit Breaker Configuration Guide
- **Anexo U:** Fallback Regulatorio Policy Document
- **Anexo V:** ZKP Implementation Guide
- **Anexo W:** Differential Privacy Configuration Guide
- **Anexo X:** ISO 11784/11785 Compliance Checklist
- **Anexo Y:** UELN Standard Compliance Checklist
- **Anexo Z:** SENASA Res. 211/2019 Compliance Checklist
- **Anexo AA:** FEI Regulations Compliance Checklist
- **Anexo AB:** GDPR Art. 22 Compliance Checklist
- **Anexo AC:** IEEE 7010 Compliance Checklist
- **Anexo AD:** NIST AI RMF Compliance Checklist
- **Anexo AE:** Ley 14.346 Compliance Checklist
- **Anexo AF:** ISO 27001 Compliance Checklist
- **Anexo AG:** SOC 2 Type II Compliance Checklist
- **Anexo AH:** W3C DID Core Compliance Checklist

---

<div align="center">
<i>馬 — "Caballo" — El contexto completo como mapa de navegación del sistema de integridad de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🗺️ Este documento contiene el contexto del EPIC y referencias cruzadas del UC UMA-05. Acceso obligatorio para Architects, Product Owners, Tech Leads, ML Engineers, Ethics Board, Integration Specialists, Legal Counsel, Compliance Officers, DPOs y nuevos desarrolladores.</i>
</div>