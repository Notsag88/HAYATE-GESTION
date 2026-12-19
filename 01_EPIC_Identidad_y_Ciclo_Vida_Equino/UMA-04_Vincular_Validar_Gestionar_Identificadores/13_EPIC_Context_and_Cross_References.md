# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Architects, Product Owners, Tech Leads, Integration Specialists, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148 (Requirements Engineering), C4 Model, TOGAF, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 25, Ley 14.346, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del EPIC 01 dentro de HAYATE](#2-contexto-del-epic-01-dentro-de-hayate)
- [3. Posición del UC04 dentro del EPIC 01](#3-posición-del-uc04-dentro-del-epic-01)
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

Este **EPIC Context and Cross References** establece el **contexto completo** del caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores** dentro del ecosistema HAYATE. Proporciona un **mapa de navegación exhaustivo** que conecta este UC con:

- Los otros 19 UCs del EPIC 01
- Los 17 documentos maestros del EPIC 01
- Los 61 documentos de `00_Global`
- Los 17 motores de dominio + 2 transversales
- Los sistemas externos regulatorios (SENASA, Stud Books, FEI)
- Los sistemas internos especializados (UMA-05, Job Scheduler)
- Los estándares regulatorios y técnicos específicos de UC04 (ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 25)

UMA-04 es el **UC de gestión continua** post-regularización, responsable del **CRUD completo** sobre identificadores ya existentes, con particularidades únicas que lo distinguen de los UCs de creación (UMA-01/02) y regularización (UMA-03):

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular, re-verificar, consultar historial)
- **Validación regulatoria multi-organismo** con SENASA, Stud Book y FEI en paralelo
- **Re-verificación periódica** automática cada 12 meses con Job Scheduler
- **Desvinculación segura** con restricciones estrictas y justificación obligatoria
- **Historial inmutable** (append-only) de todos los cambios con firmas PQC
- **Optimistic locking** con campo `version` para prevenir race conditions
- **Circuit breakers** con estado en Redis para APIs regulatorias
- **Fallback graceful** con flag `pending_verification` cuando APIs externas fallan
- **Integración con UMA-05** para detección de duplicados fuzzy con ML
- **6 estados de verificación** del identificador a lo largo de su ciclo de vida
- **Soft delete** en lugar de hard delete para preservación del audit trail

### 1.2. Propósito

1. **Proporcionar contexto** completo del UC04 dentro de HAYATE
2. **Mapear dependencias** con otros UCs, motores y sistemas regulatorios
3. **Facilitar navegación** entre documentos relacionados
4. **Identificar impactos** de cambios en UC04 sobre el ecosistema
5. **Servir como punto de entrada** para onboarding de nuevos desarrolladores
6. **Documentar decisiones** de contexto e integración (ADRs)
7. **Gestionar riesgos** de integración regulatoria y dependencia
8. **Establecer trazabilidad** completa end-to-end
9. **Documentar particularidades** de UC04 (CRUD, re-verificación, desvinculación, historial, optimistic locking, circuit breakers, fallback)
10. **Alinear equipos** backend, legal, compliance, integration, ML y security

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del EPIC 01** dentro de la arquitectura de HAYATE
- ✅ **Posición del UC04** dentro del EPIC 01 (prioridad, fase, dependencias)
- ✅ **Relaciones con 19 UCs** del EPIC 01 (precedentes, consecuentes, complementarios)
- ✅ **Relaciones con 19 motores** de dominio + transversales
- ✅ **Matriz de dependencias** completas (directas, indirectas, críticas, regulatorias)
- ✅ **Referencias cruzadas** con 17 documentos del EPIC 01
- ✅ **Referencias cruzadas** con 61 documentos de 00_Global
- ✅ **Referencias cruzadas** con 25+ estándares externos
- ✅ **Mapa de integración** con 10+ sistemas externos regulatorios
- ✅ **Glosario** de 80+ términos específicos (CRUD, regulatory, security, performance)
- ✅ **10 ADRs** de contexto e integración
- ✅ **12 riesgos** de integración
- ✅ **10 riesgos** de contexto
- ✅ **Roadmap de evolución** del contexto
- ✅ **Particularidades de UC04**: CRUD completo, re-verificación, desvinculación, historial, optimistic locking, circuit breakers, fallback, UMA-05 integration

### 1.4. No Alcance

- ❌ Detalles técnicos de implementación (→ documentos 01-12 de UC04)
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
| **Integration Specialists** | Mapeo de dependencias regulatorias |
| **Legal Counsel** | Contexto de compliance (ISO 11784/11785, UELN, SENASA, FEI) |
| **Compliance Officers** | Contexto de Ley 14.346, GDPR |
| **DPOs** | Contexto de privacidad y audit trail |
| **QA Leads** | Estrategia de testing de integración |
| **Auditores** | Trazabilidad y compliance |
| **SREs** | Dependencias críticas y SLAs |
| **ML Engineers** | Integración con UMA-05 para detección de duplicados |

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
| **Motores Relacionados** | KIZUSHI (audit), HITO (actores), SHUGO (IAM), NOTIFY (notificaciones), KIDŌ (offline), UMA-05 (duplicados) |
| **Fase MVP** | Fase 1: Fundación (Meses 1-4) |
| **UCs Totales** | 20 (12 críticos MVP + 7 Fase 2 + 1 Fase 3) |
| **Documentos** | 17 maestros + ~280 de UCs = ~300 documentos |
| **Inversión Estimada** | USD 5M (Fase 1) |
| **Impacto de Negocio** | Habilita trazabilidad legal, adopciones, donaciones, compliance |

### 2.3. Principios del EPIC 01

| # | Principio | Descripción | Aplicación en UC04 |
|---|-----------|-------------|-------------------|
| **EPIC01-P1** | **Identidad Soberana** | Cada equino controla su identidad digital (DID) | CRUD de identificadores mantiene identidad soberana |
| **EPIC01-P2** | **Trazabilidad Inmutable** | Todo cambio queda registrado con PQC + LTV | Historial append-only de todos los cambios CRUD |
| **EPIC01-P3** | **Interoperabilidad Global** | Compatible con W3C, ISO, FEI, SENASA | Validación multi-organismo (ISO 11784/11785, UELN, FEI) |
| **EPIC01-P4** | **Privacidad por Diseño** | ZKP, Publication Firewall, crypto-shredding | Publication firewall con masking de microchips |
| **EPIC01-P5** | **Longevidad Legal** | Validez de documentos por 20+ años | LTV Archive en cada cambio CRUD |
| **EPIC01-P6** | **Offline-First** | Operación sin conectividad (KIDŌ) | No aplica (UC04 requiere online para validación regulatoria) |
| **EPIC01-P7** | **Ética en Identidad** | Respeto por la identidad del equino | Justificación obligatoria para desvinculación |
| **EPIC01-P8** | **Bienestar Animal** | Prioridad al equino sobre burocracia | Re-verificación periódica para mantener validez |
| **EPIC01-P9** | **Transparencia Verificable** | Donantes pueden verificar uso de fondos | Audit trail inmutable en KIZUSHI |
| **EPIC01-P10** | **Compliance Regulatorio** | Cumplimiento normativo estricto | ISO 11784/11785, UELN, SENASA, FEI, GDPR |
| **EPIC01-P11** | **Resiliencia ante Fallos** | Fallback graceful ante APIs externas caídas | Circuit breakers + flag pending_verification |
| **EPIC01-P12** | **Concurrencia Segura** | Prevención de race conditions | Optimistic locking con version field |

---

## 3. Posición del UC04 dentro del EPIC 01

### 3.1. Prioridad y Fase

| Atributo | Valor |
|----------|-------|
| **UC ID** | UMA-04 |
| **Nombre** | Vincular, Validar y Gestionar Identificadores |
| **Prioridad** | 🔴 Crítica (MVP) |
| **Fase** | Fase 1: Fundación (Sprint 4-5) |
| **Dependencia** | Depende de UMA-03 (equino debe estar en estado Activo) |
| **Dependientes** | UMA-05, UMA-11, UMA-14, UMA-15, UMA-17, UMA-18, UMA-20 |
| **Actor Principal** | Coordinador de Santuario (60%), Veterinario (30%), Propietario (10%) |
| **Frecuencia** | Alta (gestión continua post-regularización) |
| **Complejidad** | Alta (CRUD completo + validación regulatoria + historial inmutable) |
| **Story Points** | ~240 SP |
| **Duración Estimada** | 10 semanas |
| **Dispositivo Principal** | Web (desktop/tablet) con fallback mobile |
| **Conectividad** | Online obligatorio (validaciones regulatorias) |

### 3.2. Relación con Otros UCs Críticos del MVP

```plantuml
@startuml UC04_Relationships_MVP
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones del UC04 con UCs Críticos del MVP (疾風)

rectangle "🔴 UCs Críticos MVP (12)" {
    rectangle "UMA-01\nRegistrar Equino\nIdentificado" as UC01
    rectangle "UMA-02\nRegistrar Equino NN" as UC02
    rectangle "UMA-03\nRegularizar\nIdentidad" as UC03
    rectangle "UMA-04\nGestionar\nIdentificadores" as UC04
    rectangle "UMA-05\nDetectar\nDuplicados" as UC05
    rectangle "UMA-06\nRegistrar\nNacimiento" as UC06
    rectangle "UMA-11\nGestionar\nGenealogía" as UC11
    rectangle "UMA-14\nBuscar/Listar\nEquinos" as UC14
    rectangle "UMA-15\nConsultar\nPerfil" as UC15
    rectangle "UMA-17\nGenerar\nPasaporte Vida" as UC17
    rectangle "UMA-18\nGestionar\nTransiciones" as UC18
    rectangle "UMA-20\nGestionar\nLegal Hold" as UC20
}

UC03 --> UC04 : "Habilita gestión\npost-regularización"
UC04 --> UC05 : "Detecta duplicados\nal vincular"
UC04 --> UC11 : "Genealogía vía UELN"
UC04 --> UC14 : "Búsqueda por\nidentificadores"
UC04 --> UC15 : "Consulta perfil con\nidentificadores"
UC04 --> UC17 : "Pasaporte de Vida\nrequiere IDs verificados"
UC04 --> UC18 : "Transiciones\npost-gestión"
UC04 --> UC20 : "Legal Hold\nbloquea gestión"

note right of UC04
  **UC de Gestión Continua:**
  UC04 opera sobre equinos
  ya identificados (post-UMA-03)
  CRUD completo de identificadores
  con validación regulatoria
end note

note left of UC03
  **Predecesor obligatorio:**
  Sin UC03 no hay UC04
  (equino debe estar en estado Activo)
end note

note bottom of UC05
  **Integración bidireccional:**
  UC04 usa UMA-05 para detectar
  duplicados al vincular
end note

@enduml
```

### 3.3. Dependencias de UC04

| Tipo | UCs | Descripción |
|------|-----|-------------|
| **Predecesores** | UMA-03 | Equino debe estar en estado `Activo` para gestionar identificadores |
| **Predecesores indirectos** | UMA-01, UMA-02 | Modelos de equino identificado y NN |
| **Sucesores Directos** | UMA-05, UMA-11, UMA-14, UMA-15, UMA-17, UMA-18, UMA-20 | Requieren que UC04 esté completo |
| **Complementarios** | UMA-06, UMA-07, UMA-08, UMA-09, UMA-10, UMA-12, UMA-13, UMA-16, UMA-19 | Mejoran UC04 pero no bloquean |
| **Integración Bidireccional** | UMA-05 | UC04 usa UMA-05 para detección de duplicados; UMA-05 usa datos de UC04 |

### 3.4. Particularidades Únicas de UC04

| Particularidad | Descripción | Impacto en Arquitectura |
|----------------|-------------|------------------------|
| **CRUD completo** | Vincular, verificar, actualizar, desvincular, re-verificar, consultar | 6 managers separados (Linking, Verifying, Updating, Unlinking, ReVerifying, History) |
| **Validación regulatoria multi-organismo** | SENASA + Stud Book + FEI en paralelo | 3 validators con circuit breakers independientes |
| **Re-verificación periódica** | Cada 12 meses + on-demand | Job Scheduler + distributed locks |
| **Desvinculación segura** | Justificación obligatoria + validación de único ID verificado | UnlinkingManager con restricciones estrictas |
| **Historial inmutable** | Append-only con triggers de prevención | HistorialIdentificadores entity con PQC |
| **Optimistic locking** | Campo version para prevenir race conditions | VersionManager + triggers en BD |
| **Circuit breakers** | Estado en Redis para APIs regulatorias | SENASAValidator, StudBookValidator, FEIValidator |
| **Fallback graceful** | Flag pending_verification cuando APIs fallan | RegulatoryValidator con fallback local |
| **Integración UMA-05** | Detección de duplicados fuzzy con ML | DuplicateDetector + UMA05Client |
| **6 estados de verificación** | Ciclo de vida completo del identificador | EstadoVerificacion VO con máquina de estados |
| **Soft delete** | deleted_at + activo para preservación | Identificador entity con soft delete |
| **Publication firewall** | Masking de microchips en perfiles públicos | Vista SQL con sanitización |
| **Compliance estricto** | ISO 11784/11785, UELN, SENASA, FEI | Validadores específicos por tipo |

---

## 4. Relaciones con Otros UCs del EPIC 01

### 4.1. Matriz de Relaciones entre UCs

| UC | Relación con UC04 | Tipo | Dependencia | Impacto |
|----|-------------------|------|-------------|---------|
| **UMA-01** | Complementario (identidad desde inicio) | Complementario | Baja | Medio |
| **UMA-02** | Predecesor indirecto (crea equino NN) | Predecesor indirecto | Media | Medio |
| **UMA-03** | Predecesor directo (regulariza equino NN → Activo) | Predecesor directo | 🔴 Alta | Alto |
| **UMA-04** | — | — | — | — |
| **UMA-05** | Detección de duplicados al vincular | Bidireccional | 🔴 Alta | Alto |
| **UMA-06** | Registro de nacimientos (genealogía) | Relacionado | Media | Medio |
| **UMA-07** | Importación masiva de NN legacy | Relacionado | Media | Medio |
| **UMA-08** | Actualización de reseña gráfica | Consecuente | Media | Medio |
| **UMA-09** | Gestión de nombres y alias | Consecuente | Baja | Bajo |
| **UMA-10** | Actualización de atributos post-gestión | Consecuente | Media | Medio |
| **UMA-11** | Genealogía vía UELN | Consecuente | Alta | Alto |
| **UMA-12** | Gestión de multimedia post-gestión | Consecuente | Media | Medio |
| **UMA-13** | Documentos de propiedad post-gestión | Consecuente | Media | Medio |
| **UMA-14** | Búsqueda por identificadores | Consecuente | Alta | Alto |
| **UMA-15** | Consulta de perfil integral con identificadores | Consecuente | Alta | Alto |
| **UMA-16** | Visibilidad y privacidad post-gestión | Consecuente | Media | Medio |
| **UMA-17** | Pasaporte de Vida (requiere IDs verificados) | Consecuente | 🔴 Alta | Alto |
| **UMA-18** | Transiciones de estado vital post-gestión | Consecuente | Alta | Alto |
| **UMA-19** | Archivado y restauración post-gestión | Consecuente | Baja | Bajo |
| **UMA-20** | Retención y Legal Hold (bloquea gestión) | Relacionado | Alta | Alto |

### 4.2. Flujos de Datos entre UCs

| UC Origen | UC Destino | Datos Compartidos | Frecuencia |
|-----------|------------|-------------------|------------|
| **UC03** | UC04 | Equino identificado (estado Activo) para gestión de IDs | Por gestión |
| **UC04** | UC05 | Datos de identificadores para detección de duplicados | Por vinculación |
| **UC04** | UC11 | UELN verificado para genealogía | Por registro genealógico |
| **UC04** | UC14 | Identificadores verificados para búsqueda | Por búsqueda |
| **UC04** | UC15 | Perfiles de identificadores para consulta | Por consulta |
| **UC04** | UC17 | Identificadores verificados para Pasaporte de Vida | Por generación |
| **UC04** | UC18 | Estado vital actualizado | Por transición |
| **UC04** | UC20 | Datos para Legal Hold (si aplica) | Por activación |
| **UC05** | UC04 | Score de similitud para detección de duplicados | Por vinculación |

### 4.3. Dependencias Críticas de UC04

| Dependencia | UCs Afectados si Falla | Impacto | Mitigación |
|-------------|------------------------|---------|------------|
| **UMA-03 (Equino en estado Activo)** | UC04 | 🔴 Crítico | Validación de estado antes de gestión |
| **SENASA API** | UC04, UMA-17 | 🔴 Crítico | Circuit breaker + fallback local + flag |
| **Stud Book API** | UC04, UMA-11, UMA-17 | 🟠 Alto | Circuit breaker + fallback local + flag |
| **FEI API** | UC04 | 🟡 Media | Circuit breaker + fallback local + flag |
| **UMA-05 (Detección duplicados)** | UC04 | 🟠 Alto | Fallback a detección local de duplicados exactos |
| **Job Scheduler** | UC04 (re-verificación) | 🟠 Alto | Distributed locks + retry + alerting |
| **KIZUSHI DID Resolver** | UC04, UMA-17 | 🔴 Crítico | Buffer + retry + DLQ |
| **PostgreSQL (ACID)** | UC04, UMA-05 | 🔴 Crítico | Rollback automático |
| **Redis (Circuit Breakers)** | UC04 | 🟠 Alto | Fallback a estado por defecto |
| **Optimistic Locking** | UC04 | 🟠 Alto | Retry + rate limiting per identificador |

---

## 5. Relaciones con Otros Motores de HAYATE

### 5.1. Matriz de Relaciones con Motores

| Motor | Relación con UC04 | Tipo | Criticidad | Frecuencia |
|-------|-------------------|------|------------|------------|
| **UMA** | Motor propietario | — | 🔴 Crítica | Por gestión |
| **KIZUSHI** | Audit trail + sellado PQC + DID Resolver | Dependiente | 🔴 Crítica | Por cambio |
| **HITO** | Validación de propietario + Legal Hold | Dependiente | 🟠 Alta | Por gestión |
| **SHUGO** | Autenticación + autorización | Dependiente | 🔴 Crítica | Por request |
| **NOTIFY** | Notificaciones + alertas de re-verificación | Dependiente | 🟠 Alta | Por cambio + programado |
| **OMOTE** | Actualización de perfil público | Dependiente | 🟡 Media | Por cambio |
| **UMA-05** | Detección de duplicados fuzzy con ML | Bidireccional | 🔴 Crítica | Por vinculación |
| **Job Scheduler** | Re-verificación periódica cada 12 meses | Dependiente | 🟠 Alta | Cada 12 meses |
| **VITA** | Consulta de identidad post-gestión | Consumidor | 🟠 Alta | Por consulta |
| **RESCUE** | Consulta de identidad post-rescate | Consumidor | 🟡 Media | Por consulta |
| **KAIFUKU** | Consulta de identidad post-rehabilitación | Consumidor | 🟡 Media | Por consulta |
| **MATCH** | Consulta de identidad post-gestión | Consumidor | 🟠 Alta | Por adopción |
| **SHŪTEN** | Consulta de historial post-gestión | Consumidor | 🟡 Media | Por retiro |
| **MEMORIA** | Actualización de estado post-gestión | Consumidor | 🟠 Alta | Por fallecimiento |
| **TENPO** | Consulta de identidad post-gestión | Consumidor | 🟢 Baja | Por instalación |
| **HOUSHI** | Validación de Legal Hold | Dependiente | 🟠 Alta | Por gestión |
| **TSUNAGU** | Integraciones regulatorias externas | Dependiente | 🔴 Crítica | Por validación |
| **KIDŌ** | No aplica (UC04 requiere online) | — | 🟢 Baja | — |
| **KIZUNA** | ReBAC + relaciones | Dependiente | 🟠 Alta | Por autorización |
| **VAL** | Consulta de identidad post-gestión | Consumidor | 🟢 Baja | Por competición |

### 5.2. Diagrama de Integración con Motores

```plantuml
@startuml UC04_Motor_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Integración del UC04 con Motores de HAYATE (疾風)

rectangle "🐎 UC04: Gestionar Identificadores" as UC04

package "🔴 Dependencias Críticas" {
    rectangle "KIZUSHI\n(Audit + PQC + DID Resolver)" as KIZUSHI
    rectangle "SHUGO\n(IAM)" as SHUGO
    rectangle "TSUNAGU\n(Integraciones Regulatorias)" as TSUNAGU
    rectangle "UMA-05\n(Detección Duplicados)" as UMA05
}

package "🟠 Dependencias Altas" {
    rectangle "HITO\n(Propietario)" as HITO
    rectangle "NOTIFY\n(Alertas + Notificaciones)" as NOTIFY
    rectangle "HOUSHI\n(Legal Hold)" as HOUSHI
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "Job Scheduler\n(Re-verificación)" as Scheduler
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

UC04 --> KIZUSHI : "Sellar eventos\n+ Publicar DID\n+ LTV Archive"
UC04 --> SHUGO : "AuthN + AuthZ"
UC04 --> TSUNAGU : "Integraciones\nregulatorias"
UC04 --> UMA05 : "Detectar duplicados\nfuzzy"
UC04 --> HITO : "Validar propietario\n+ Legal Hold"
UC04 --> NOTIFY : "Notificaciones\n+ Alertas re-verificación"
UC04 --> HOUSHI : "Validar Legal Hold"
UC04 --> KIZUNA : "ReBAC checks"
UC04 --> Scheduler : "Programar\nre-verificación"
UC04 --> OMOTE : "Actualizar perfil\npúblico"

VITA --> UC04 : "Consultar identidad"
MATCH --> UC04 : "Consultar identidad"
MEMORIA --> UC04 : "Actualizar estado"
RESCUE --> UC04 : "Consultar identidad"
KAIFUKU --> UC04 : "Consultar identidad"
SHUTEN --> UC04 : "Consultar historial"
TENPO --> UC04 : "Consultar identidad"
VAL --> UC04 : "Consultar identidad"

note right of UC04
  **UC con más dependencias regulatorias:**
  UC04 tiene 9 dependencias
  críticas/altas por:
  - CRUD completo
  - Validación multi-organismo
  - Re-verificación periódica
  - Detección de duplicados
end note

note right of KIZUSHI
  **Triple rol:**
  - Audit trail (PQC + LTV)
  - DID Resolver (publicación)
  - WORM Storage
end note

note right of UMA05
  **Integración bidireccional:**
  - UC04 → UMA05: Datos para detección
  - UMA05 → UC04: Score de similitud
  - ML model con GPU
end note

note right of Scheduler
  **Job distribuido:**
  - Cada 12 meses
  - Distributed locks
  - Batch processing
  - Retry logic
end note

@enduml
```

### 5.3. Integraciones Específicas de UC04

| Motor | Integración Específica | Protocolo | SLA | Fallback |
|-------|------------------------|-----------|-----|----------|
| **KIZUSHI** | Sellado de eventos + DID Resolver + LTV Archive | gRPC + REST | < 500ms | Buffer + retry + DLQ |
| **TSUNAGU** | Validación SENASA + Stud Book + FEI | REST API | < 2000ms | Circuit breaker + fallback |
| **SHUGO** | AuthN + AuthZ + ReBAC | OIDC + SCIM + GraphQL | < 50ms | Token cache |
| **HITO** | Validación de propietario + Legal Hold | REST + GraphQL | < 100ms | Cache local (15 min TTL) |
| **NOTIFY** | Notificaciones + alertas de re-verificación | Kafka + HTTPS | < 500ms async | Best effort + retry |
| **HOUSHI** | Validación/resolución de Legal Hold | REST + ZKP | < 2000ms | Fail-Closed + manual review |
| **OMA-05** | Detección de duplicados fuzzy con ML | Event-driven + REST | < 500ms | Local check (solo exactos) |
| **Job Scheduler** | Re-verificación periódica cada 12 meses | REST | Variable | Distributed locks + retry |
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
| **SENASA API** | Validación de microchip | 🔴 Crítica | 99.5% | Local validation + flag | Integration Lead |
| **Stud Book API** | Validación de UELN | 🟠 Alta | 99% | Local validation + flag | Integration Lead |
| **FEI API** | Validación de registro FEI | 🟡 Media | 99% | Local validation + flag | Integration Lead |
| **HOUSHI API** | Validación/resolución Legal Hold | 🟠 Alta | 99% | Fail-Closed + manual | Integration Lead |
| **HITO** | Validación de propietario | 🟠 Alta | 99.9% | Cache local | Integration Lead |
| **NOTIFY** | Notificaciones + alertas | 🟠 Alta | 99.5% | Best effort + retry | Integration Lead |
| **OMOTE** | Actualización de perfil público | 🟡 Media | 99% | Skip si falla | Integration Lead |
| **UMA-05** | Detección de duplicados fuzzy | 🔴 Crítica | 99.5% | Local check (exactos) | ML Engineer |
| **Job Scheduler** | Re-verificación periódica | 🟠 Alta | 99.9% | Distributed locks + retry | SRE Lead |
| **S3 WORM** | Storage de LTV Archives | 🔴 Crítica | 99.999999999% | Local buffer | SRE Lead |
| **DID Resolver** | Publicación de DID definitivo | 🔴 Crítica | 99.99% | Queue for later | Crypto Lead |
| **TSA Provider** | Timestamps RFC 3161 | 🔴 Crítica | 99.99% | Backup TSA | Crypto Lead |
| **KMS (AWS/HSM)** | Key management | 🔴 Crítica | 99.99% | On-prem HSM | Security Lead |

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
| **UMA-05 Infrastructure** | ML Service | 🟠 Alta | Sin detección fuzzy | Local exact match |
| **GPU Cluster** | ML Infrastructure | 🟠 Alta | ML lento | CPU fallback |

### 6.3. Matriz de Impacto de Cambios

| Cambio en UC04 | UCs Afectados | Motores Afectados | Impacto |
|----------------|---------------|-------------------|---------|
| **Cambiar formato de microchip (ISO 11784/11785)** | UC04, UMA-17 | TSUNAGU, SENASA | 🔴 Crítico |
| **Cambiar formato de UELN** | UC04, UMA-11, UMA-17 | TSUNAGU, Stud Books | 🔴 Crítico |
| **Cambiar máquina de estados de verificación** | UC04, UMA-17, UMA-18 | Todos los motores | 🔴 Crítico |
| **Cambiar validación SENASA** | UC04, UMA-17 | TSUNAGU, SENASA | 🟠 Alto |
| **Cambiar validación Stud Book** | UC04, UMA-11, UMA-17 | TSUNAGU, Stud Books | 🟠 Alto |
| **Cambiar validación FEI** | UC04 | TSUNAGU, FEI | 🟡 Medio |
| **Cambiar desvinculación segura** | UC04, UMA-20 | HOUSHI, KIZUSHI | 🟠 Alto |
| **Cambiar re-verificación periódica** | UC04 | Job Scheduler, NOTIFY | 🟠 Alto |
| **Cambiar Unit of Work** | UC04, UMA-05 | PostgreSQL, Redis | 🔴 Crítico |
| **Cambiar optimistic locking** | UC04, UMA-05 | PostgreSQL | 🟠 Alto |
| **Cambiar append-only tables** | UC04, UMA-17, UMA-20 | KIZUSHI, PostgreSQL | 🔴 Crítico |
| **Cambiar circuit breakers** | UC04 | Redis, TSUNAGU | 🟠 Alto |
| **Cambiar fallback regulatorio** | UC04, UMA-17 | TSUNAGU, SENASA, Stud Book, FEI | 🟠 Alto |
| **Cambiar integración UMA-05** | UC04, UMA-05 | UMA-05 ML Service | 🔴 Crítico |
| **Cambiar schema de identificadores** | UC04, UMA-05, UMA-11, UMA-14, UMA-15, UMA-17 | PostgreSQL | 🔴 Crítico |
| **Cambiar schema de historial** | UC04, UMA-17, UMA-20 | KIZUSHI, PostgreSQL | 🔴 Crítico |

---

## 7. Referencias Cruzadas con Documentos del EPIC 01

### 7.1. Documentos Maestros del EPIC 01

| # | Documento | Versión | Relación con UC04 |
|---|-----------|---------|-------------------|
| 00 | `00_README.md` | 1.0 | **Índice**: Visión y alcance del EPIC |
| 01 | `01_EPIC_Domain_Model.md` | 1.0 | **Modelo**: Entidades y VOs que UC04 gestiona (CRUD) |
| 02 | `02_Equine_Lifecycle_State_Model.md` | 1.0 | **Estados**: Estado Activo requerido + 6 estados de verificación |
| 03 | `03_Business_Rules_Catalog.md` | 1.0 | **Reglas**: BR-UMA-019 a BR-UMA-055 |
| 04 | `04_Identifier_Standards.md` | 1.0 | **Identificadores**: ISO 11784/11785, UELN, SENASA, FEI |
| 05 | `05_Data_Dictionary.md` | 1.0 | **Datos**: Estructura de tablas de gestión CRUD |
| 06 | `06_API_Contract_OpenAPI.md` | 1.0 | **APIs**: 7 endpoints CRUD |
| 07 | `07_Domain_Events_Contract.md` | 1.0 | **Eventos**: 5 eventos de dominio CRUD |
| 08 | `08_SHUGO_Authorization_Matrix.md` | 1.0 | **AuthZ**: Permisos uma:identificador:* |
| 09 | `09_NFR_and_Performance_Targets.md` | 1.0 | **Performance**: SLAs y targets |
| 10 | `10_Privacy_Retention_LegalHold.md` | 1.0 | **Privacidad**: Publication firewall, audit trail |
| 11 | `11_Import_Migration_Strategy.md` | 1.0 | **Migración**: Importación de identificadores legacy |
| 12 | `12_UX_Flows_and_Wireframes.md` | 1.0 | **UX**: Flujos CRUD de gestión |
| 13 | `13_Test_Strategy_and_Acceptance.md` | 1.0 | **Tests**: Estrategia de testing |
| 14 | `14_Traceability_Matrix.md` | 1.0 | **Trazabilidad**: Matriz completa |
| 15 | `15_ADR_Register.md` | 1.0 | **ADRs**: 98 ADRs del EPIC + 10 de UC04 |
| 16 | `16_Risk_Register_and_Assumptions.md` | 1.0 | **Riesgos**: 60+ riesgos del EPIC + 10 de UC04 |

### 7.2. Documentos Específicos del UC04

| # | Documento | Versión | Propósito |
|---|-----------|---------|-----------|
| 01 | `01_Requirements_Specification.md` | 1.0 | 73 RFs + 71 RNFs específicos de UC04 |
| 02 | `02_Use_Case_Diagram.md` | 1.0 | 13 actores + 19 UCs relacionados |
| 03 | `03_Activity_Diagram.md` | 1.0 | ~55 pasos + 12+ swimlanes |
| 04 | `04_Initial_Domain_Model.md` | 1.0 | 1 AR + 5 entidades + 10 VOs |
| 05 | `05_State_Machine_Diagram.md` | 1.0 | 18 estados + 40+ transiciones |
| 06 | `06_Robustness_Diagram.md` | 1.0 | 12 boundaries + 26 controls + 6 entities |
| 07 | `07_Sequence_Diagram.md` | 1.0 | 150+ mensajes + 30 fragmentos |
| 08 | `08_Final_Class_Design.md` | 1.0 | ~90 clases + CRUD managers |
| 09 | `09_Modern_Artifacts.md` | 1.0 | C4 + Event Storming + 3 User Journeys |
| 10 | `10_UC_Specific_Data_Model.md` | 1.0 | 5 tablas PostgreSQL + append-only |
| 11 | `11_UC_Specific_Security_Threats.md` | 1.0 | 30 amenazas STRIDE + 8 LINDDUN |
| 12 | `12_UC_Specific_Performance_Benchmarks.md` | 1.0 | Benchmarks completos + 6 operaciones CRUD |
| 13 | **`13_EPIC_Context_and_Cross_References.md`** | **1.0** | **Este documento** |
| 14 | `14_Acceptance_Criteria_BDD.md` | 1.0 | 80+ escenarios BDD específicos de UC04 |

---

## 8. Referencias Cruzadas con Documentos de 00_Global

### 8.1. Categoría A: Fundacionales

| Documento | Relación con UC04 |
|-----------|-------------------|
| `Product_Vision.md` | Visión estratégica que UC04 implementa (gestión continua de identidad) |
| `Domain_Analysis.md` | Análisis de dominio que define entidades de gestión CRUD |
| `Stakeholder_Map.md` | Actores: coordinadores, veterinarios, propietarios, SENASA, Stud Books, FEI |
| `Glossary.md` | Términos específicos: CRUD, optimistic locking, append-only, circuit breaker |
| `Business_Model_Canvas.md` | Modelo de negocio que UC04 habilita |

### 8.2. Categoría B: Arquitectura

| Documento | Relación con UC04 |
|-----------|-------------------|
| `System_Architecture_Overview.md` | Arquitectura general del sistema |
| `UMA_Engine_Architecture.md` | Arquitectura específica del motor UMA |
| **`Regulatory_Services_Architecture.md`** | **Crítico para UC04**: SENASA, Stud Book, FEI |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura del motor de audit trail + DID Resolver |
| `HITO_Engine_Architecture.md` | Arquitectura del motor de actores (propietarios) |
| `SHUGO_Engine_Architecture.md` | Arquitectura del motor IAM |
| `HOUSHI_Engine_Architecture.md` | **Crítico para UC04**: Legal Hold resolution |
| `NOTIFY_Engine_Architecture.md` | Arquitectura de notificaciones + alertas de re-verificación |
| `OMOTE_Engine_Architecture.md` | Arquitectura de actualización de perfil público |
| **`UMA05_Engine_Architecture.md`** | **Crítico para UC04**: ML duplicate detection |
| **`Job_Scheduler_Architecture.md`** | **Crítico para UC04**: Re-verificación periódica |

### 8.3. Categoría C: Seguridad y Datos

| Documento | Relación con UC04 |
|-----------|-------------------|
| `Security_Threat_Model.md` | Modelo de amenazas global |
| `Compliance_Framework.md` | **Crítico para UC04**: ISO 11784/11785, UELN, SENASA, FEI, GDPR |
| `Data_Strategy.md` | Estrategia global de datos |
| `HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración con SHUGO |
| `Privacy_Framework.md` | **Crítico para UC04**: marco de privacidad (publication firewall, audit trail) |
| `Cryptographic_Standards.md` | **Crítico para UC04**: PQC, LTV, ZKP |

### 8.4. Categoría D: Operaciones

| Documento | Relación con UC04 |
|-----------|-------------------|
| `Integration_Guide.md` | Guía de integración con sistemas regulatorios |
| `Disaster_Recovery_Plan.md` | Plan de recuperación ante desastres |
| `Crisis_Management_Protocol.md` | Protocolo de gestión de crisis |
| `FinOps_and_Cloud_Cost_Model.md` | Modelo de costos cloud |
| `Migration_Strategy.md` | Estrategia de migración global |
| `Monitoring_and_Observability.md` | Monitoreo y observabilidad |

### 8.5. Categoría E: Calidad y Diseño

| Documento | Relación con UC04 |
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

| Documento | Relación con UC04 |
|-----------|-------------------|
| `Business_Model_Canvas.md` | Modelo de negocio |
| `Ethical_Framework.md` | **Crítico para UC04**: marco ético (bienestar animal, justificación desvinculación) |
| `Impact_Metrics_Framework.md` | Métricas de impacto |
| `SROI_Methodology.md` | Metodología SROI |

### 8.7. Categoría G: Gobierno Documental

| Documento | Relación con UC04 |
|-----------|-------------------|
| `01_Documentation_Standards.md` | Estándares de documentación |
| `02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| `03_Motor_Registry.md` | Registro de motores |
| `04_Master_UC_Registry.md` | Registro de UCs |
| `05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| `06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |
| `07_Documentation_Definition_of_Done.md` | DoD de documentación |
| `08_MVP_Roadmap_and_Release_Plan.md` | Roadmap MVP |
| `09_Cryptographic_Standards.md` | **Crítico para UC04**: estándares criptográficos (PQC, ZKP) |
| `10_AI_Ethics_Standards.md` | **Crítico para UC04**: ética en ML (UMA-05 duplicate detection) |
| `11_Privacy_Retention_and_Consent_Framework.md` | **Crítico para UC04**: framework de privacidad |

---

## 9. Referencias Cruzadas con Estándares Externos

### 9.1. Estándares Técnicos

| Estándar | Organización | URL | Aplicación en UC04 |
|----------|--------------|-----|-------------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Gestión de DID definitivo |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida post-gestión |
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

| Estándar | Organización | URL | Aplicación en UC04 |
|----------|--------------|-----|-------------------|
| **NIST PQC (FIPS 203, 204, 205)** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **ISO 27002** | ISO | https://www.iso.org/standard/27002 | Controles de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | **Crítico**: Privacy by design (audit trail) |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Vulnerabilidades web |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |

### 9.3. Estándares de Calidad

| Estándar | Organización | URL | Aplicación en UC04 |
|----------|--------------|-----|-------------------|
| **ISO 25010** | ISO | https://www.iso.org/standard/35733.html | Calidad de software |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **C4 Model** | Simon Brown | https://c4model.com/ | Arquitectura |

### 9.4. Estándares Regulatorios Específicos de UC04

| Estándar | Organización | URL | Aplicación en UC04 |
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

| Estándar | Organización | URL | Aplicación en UC04 |
|----------|--------------|-----|-------------------|
| **zk-STARKs** | StarkWare | https://starkware.co/ | ZKP para audit trail |
| **Circom** | 0xProject | https://circom.io/ | Circuitos ZKP |
| **SnarkJS** | 0xProject | https://github.com/iden3/snarkjs | ZKP en JavaScript |
| **liboqs** | Open Quantum Safe | https://openquantumsafe.org/ | PQC (ML-DSA-65, ML-KEM-1024) |
| **RFC 6962 (CT)** | IETF | https://tools.ietf.org/html/rfc6962 | Certificate Transparency (referencia) |

---

## 10. Mapa de Integración con Sistemas Externos

### 10.1. Sistemas Externos Críticos

| Sistema | Propósito | Protocolo | Autenticación | SLA | Fallback |
|---------|-----------|-----------|---------------|-----|----------|
| **SENASA** | Validación de microchip + notificación | REST API | API Key + OAuth 2.0 + mTLS | 99.5% | Local validation + flag |
| **Stud Books** | Validación de UELN + notificación | REST API | API Key + mTLS | 99% | Local validation + flag |
| **FEI** | Validación de registros FEI + notificación | REST API | API Key + OAuth 2.0 | 99% | Local validation + flag |
| **UMA-05** | Detección de duplicados fuzzy con ML | Event-driven + REST | mTLS + JWT | 99.5% | Local exact match |
| **Job Scheduler** | Re-verificación periódica cada 12 meses | REST interno | JWT + mTLS | 99.9% | Manual fallback |
| **Laboratorios DNA** | Certificados de parentesco post-gestión | REST API + File upload | API Key | 95% | Manual entry |
| **Aseguradoras** | Validación de pólizas post-gestión | REST API | OAuth 2.0 | 99% | Manual verification |
| **Veterinarias** | Historias clínicas post-gestión | FHIR API | OAuth 2.0 + mTLS | 99.5% | Manual entry |
| **TSA Provider** | Timestamps RFC 3161 | REST API | API Key + mTLS | 99.99% | Backup TSA |
| **KMS (AWS/HSM)** | Key management | REST API | IAM Roles | 99.99% | On-prem HSM |
| **DID Resolver (KIZUSHI)** | Publicación de DID definitivo | gRPC + REST | mTLS + JWT | 99.99% | Buffer + retry |

### 10.2. Diagrama de Integración

```plantuml
@startuml UC04_External_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Integración con Sistemas Externos — UC04 (疾風)

rectangle "🐎 HAYATE UMA (UC04)" as UMA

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
    rectangle "UMA-05\n(Detección Duplicados)" as UMA05
    rectangle "Job Scheduler\n(Re-verificación)" as Scheduler
}

UMA --> SENASA : "Validar microchip\n+ Notificar cambios"
UMA --> StudBooks : "Validar UELN\n+ Notificar cambios"
UMA --> FEI : "Validar registro FEI\n+ Notificar cambios"
UMA --> HOUSHI : "Validar/resolver\nLegal Hold"
UMA --> UMA05 : "Detectar duplicados\nfuzzy (ML)"
UMA --> Scheduler : "Programar re-verificación\n(cada 12 meses)"
UMA --> DNALabs : "Certificados DNA"
UMA --> Insurance : "Validar pólizas"
UMA --> Vets : "Historias clínicas"
UMA --> Clinics : "Consultas especializadas"
UMA --> TSA : "Timestamps RFC 3161"
UMA --> KMS : "Key management"
UMA --> DIDRes : "Publicar DID definitivo"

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

note right of UMA05
  **Criticidad:** 🔴 Crítica
  **SLA:** 99.5%
  **Fallback:** Local exact match
  **Technology:** ML with GPU
end note

note right of Scheduler
  **Criticidad:** 🟠 Alta
  **SLA:** 99.9%
  **Fallback:** Manual execution
  **Frequency:** Every 12 months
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
| **UMA-05** | `UMA05_Integration_Contract.md` | 1.0 | 2026-12-16 | ML Lead + Integration Lead |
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
| **CRUD** | Operaciones Create, Read, Update, Delete sobre identificadores | "CRUD completo de identificadores" |
| **Vinculación** | Proceso de asociar un identificador a un equino identificado | "Vincular microchip 032123456789012" |
| **Verificación** | Proceso de validar un identificador con organismo externo | "Verificar microchip con SENASA" |
| **Re-verificación** | Proceso de validar nuevamente un identificador ya verificado | "Re-verificar cada 12 meses" |
| **Desvinculación** | Proceso de remover un identificador de un equino (con restricciones) | "Desvincular con justificación" |
| **Soft Delete** | Eliminación lógica (no física) preservando audit trail | "deleted_at + activo = false" |
| **Historial Append-Only** | Registro inmutable de todos los cambios | "historial_identificadores append-only" |
| **Optimistic Locking** | Mecanismo de control de concurrencia con versión | "Campo version en identificadores" |
| **Circuit Breaker** | Patrón de resiliencia para APIs externas | "Circuit breaker para SENASA" |
| **Fallback Graceful** | Continuar con funcionalidad reducida ante fallo | "Flag pending_verification" |
| **Duplicado Fuzzy** | Identificador similar pero no idéntico detectado por ML | "Score 0.87 con UMA-05" |
| **Estado de Verificación** | Estado del identificador en su ciclo de vida | "Pendiente, Verificado, Fallido, etc." |
| **Justificación** | Texto obligatorio (mín 50 chars) para desvinculación/actualización | "Justificación de desvinculación" |
| **Batch Processing** | Procesamiento de múltiples identificadores en lote | "Re-verificación batch de 50 IDs" |
| **Distributed Lock** | Mecanismo de exclusión mutua distribuido | "Lock para Job Scheduler" |
| **Publication Firewall** | Sanitización de PII en perfiles públicos | "Masking de microchip" |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria | "Validar microchip con SENASA" |
| **Stud Book** | Registro genealógico oficial de una raza | "Validar UELN con Stud Book" |
| **FEI** | Fédération Équestre Internationale | "Validar registro FEI" |
| **HOUSHI** | Motor de gestión de denuncias y Legal Hold | "Validar denuncia con HOUSHI" |
| **UELN** | Universal Equine Life Number | "ARG001234567890" |
| **Microchip ISO 11784/11785** | Identificador físico de animal | "032123456789012" |
| **Checksum Luhn** | Algoritmo de validación de números | "Validar microchip con Luhn" |

### 11.2. Términos Técnicos

| Término | Definición | Aplicación en UC04 |
|---------|-----------|-------------------|
| **Aggregate Root** | Entidad principal que controla transacciones | Equino (con gestión CRUD) |
| **Entity** | Objeto con identidad única | Identificador, HistorialIdentificadores |
| **Value Object** | Objeto inmutable sin identidad propia | TipoIdentificador, EstadoVerificacion |
| **Domain Event** | Evento que representa un cambio de estado | IdentificadorVinculado, Verificado, etc. |
| **Unit of Work** | Patrón para agrupar operaciones atómicas | Transacción ACID de 6 operaciones |
| **Optimistic Locking** | Control de concurrencia sin bloqueos | Campo `version` en Identificador |
| **Append-Only** | Tabla inmutable (solo INSERT) | `historial_identificadores` |
| **Circuit Breaker** | Patrón de resiliencia | SENASAValidator, StudBookValidator, FEIValidator |
| **Fallback Graceful** | Continuar con funcionalidad reducida | Flag `pending_verification` |
| **Fail-Closed** | Bloquear ante fallo | Legal Hold validation |
| **Fail-Open** | Permitir ante fallo (con flag) | Regulatory validation |
| **Idempotency Key** | Clave para prevenir duplicados | POST /v1/equinos/{id}/identificadores |
| **Rate Limiting** | Límite de requests por tiempo | API Gateway |
| **Soft Delete** | Eliminación lógica (no física) | Columna `deleted_at` |
| **RLS** | Row Level Security | PostgreSQL multi-tenant |
| **CTE** | Common Table Expression | Query optimization |
| **GIN Index** | Generalized Inverted Index | JSONB queries |
| **B-Tree Index** | Balanced Tree Index | Primary keys, foreign keys |
| **mTLS** | Mutual TLS | Integraciones regulatorias |
| **ZKP** | Zero-Knowledge Proof | Audit trail sin revelar PII |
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
| **Vinculación Rate** | % de identificadores vinculados | Target: 95% |
| **Verificación Rate** | % de identificadores verificados | Target: 90% |
| **Re-verificación Rate** | % de re-verificaciones exitosas | Target: 95% |
| **Desvinculación Rate** | % de desvinculaciones con justificación | Target: 100% |
| **Historial Integrity Rate** | % de historial sin modificaciones | Target: 100% |
| **Unit of Work Success Rate** | % de transacciones ACID exitosas | Target: 99.99% |
| **Append-Only Integrity Rate** | % de tablas append-only sin modificaciones | Target: 100% |
| **Optimistic Locking Conflict Rate** | % de conflictos de version | Target: < 1% |
| **Circuit Breaker Activation Rate** | % de activaciones de circuit breaker | Target: < 5% |
| **Fallback Activation Rate** | % de activaciones de fallback | Target: < 10% |
| **UMA-05 Detection Rate** | % de duplicados detectados | Target: 95% |
| **Job Scheduler Success Rate** | % de re-verificaciones ejecutadas | Target: 99% |

---

## 12. ADRs de Contexto e Integración

### 12.1. ADR-CTX-UC04-001: UC04 como UC de Gestión Continua Post-Regularización

- **Estado**: ✅ Accepted
- **Contexto:** UC04 es el único UC que opera sobre equinos ya identificados (estado `Activo`) para gestionar el ciclo de vida completo de sus identificadores mediante CRUD.
- **Decisión**: Modelar UC04 como UC de gestión continua con dependencias críticas de UC03 (predecesor) y UMA-05 (detección de duplicados).
- **Consecuencias:**
  - ✅ Cobertura completa del ciclo de vida de identificadores
  - ✅ Validación temprana de arquitectura CRUD
  - ✅ Riesgo mitigado de dependencias circulares
  - ⚠️ Mayor complejidad de Sprint 4-5
  - ⚠️ Requiere coordinación estrecha entre equipos de UC03 y UMA-05
  - ⚠️ Presión sobre equipo de UC04

### 12.2. ADR-CTX-UC04-002: CRUD Completo con Managers Separados por Operación

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones CRUD (vincular, verificar, actualizar, desvincular, re-verificar, consultar historial) tienen responsabilidades y validaciones distintas.
- **Decisión**: Modelar cada operación CRUD como un Manager separado (LinkingManager, VerifyingManager, UpdatingManager, UnlinkingManager, ReVerifyingManager, HistoryManager).
- **Consecuencias:**
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 12.3. ADR-CTX-UC04-003: Validación Regulatoria Multi-Organismo en Paralelo

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA, Stud Book y FEI son independientes y pueden ejecutarse en paralelo para reducir latencia.
- **Decisión**: Usar `Promise.all()` para ejecutar validaciones regulatorias en paralelo con circuit breakers independientes.
- **Consecuencias:**
  - ✅ Latencia reducida de 6000ms a 2000ms (-67%)
  - ✅ Mejor uso de recursos
  - ⚠️ Manejo de fallos parciales más complejo
  - ⚠️ Requiere circuit breakers independientes
  - ⚠️ Posible overload de APIs externas

### 12.4. ADR-CTX-UC04-004: Re-verificación Periódica con Job Scheduler Distribuido

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores verificados deben re-verificarse periódicamente cada 12 meses para mantener su validez.
- **Decisión**: Implementar Job Scheduler distribuido con distributed locks en Redis para evitar ejecución duplicada.
- **Consecuencias:**
  - ✅ Identificadores siempre actualizados
  - ✅ Detección temprana de problemas
  - ✅ Compliance regulatorio
  - ⚠️ Carga adicional en APIs externas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita alertas para fallos de re-verificación

### 12.5. ADR-CTX-UC04-005: Historial Append-Only con Triggers de Prevención

- **Estado**: ✅ Accepted
- **Contexto:** Todos los cambios de identificadores deben ser trazables e inmutables para compliance regulatorio (ISO 27001, SOC 2).
- **Decisión**: Implementar tabla `historial_identificadores` append-only con triggers que prevengan UPDATE y DELETE.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Trazabilidad legal
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 12.6. ADR-CTX-UC04-006: Desvinculación Segura con Validaciones Estrictas

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación de identificadores es una operación crítica que puede afectar la identidad del equino.
- **Decisión**: Implementar desvinculación con validaciones estrictas: no único ID verificado, justificación obligatoria (mín 50 chars), soft delete.
- **Consecuencias:**
  - ✅ Prevención de desvinculaciones accidentales
  - ✅ Audit trail de justificaciones
  - ✅ Integridad de identidad mantenida
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere validación compleja
  - ⚠️ Necesita proceso de apelación

### 12.7. ADR-CTX-UC04-007: Fallback Graceful para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI pueden fallar o tener latencia alta.
- **Decisión**: Implementar fallback graceful: si la API falla, continuar con validación local + flag `pending_verification`.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ⚠️ Posible gestión sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 12.8. ADR-CTX-UC04-008: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión**: Implementar optimistic locking con campo `version` en `identificadores`.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 12.9. ADR-CTX-UC04-009: Integración con UMA-05 para Detección de Duplicados Fuzzy

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación de nuevos identificadores debe verificar que no existan duplicados fuzzy.
- **Decisión**: Integrar con UMA-05 para detectar duplicados exactos y probables, con threshold configurable.
- **Consecuencias:**
  - ✅ Prevención de duplicados de identidad
  - ✅ Integridad de datos mejorada
  - ✅ Compliance regulatorio
  - ⚠️ Dependencia de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 12.10. ADR-CTX-UC04-010: Circuit Breakers con Estado en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias pueden fallar repetidamente, causando cascading failures.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para SENASA, Stud Book y FEI.
- **Consecuencias:**
  - ✅ Prevención de cascading failures
  - ✅ Estado compartido entre instancias
  - ✅ Auto-expiración con TTL
  - ⚠️ Requiere Redis disponible
  - ⚠️ Posible pérdida de estado si Redis cae
  - ⚠️ Necesita fallback a estado por defecto

---

## 13. Riesgos de Integración y Contexto

### 13.1. Matriz de Riesgos de Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-INT-UC04-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-INT-UC04-002** | Stud Book no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-INT-UC04-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-INT-UC04-004** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-INT-UC04-005** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-INT-UC04-006** | UMA-05 ML service no disponible | 2 | 4 | 8 | Fallback a detección local + alerting | ML Engineer |
| **RISK-INT-UC04-007** | Job Scheduler no ejecuta re-verificación | 2 | 4 | 8 | Monitoring + alerting + manual fallback | SRE Lead |
| **RISK-INT-UC04-008** | DID Resolver tiene latency alta | 3 | 4 | 12 | Caching + async publication | Crypto Lead |
| **RISK-INT-UC04-009** | TSA Provider no disponible | 2 | 5 | 10 | Backup TSA + caching | Crypto Lead |
| **RISK-INT-UC04-010** | Redis cache se satura | 3 | 3 | 9 | Eviction policy + monitoring | SRE Lead |
| **RISK-INT-UC04-011** | Kafka pierde eventos bajo carga | 2 | 4 | 8 | At-least-once + idempotency | SRE Lead |
| **RISK-INT-UC04-012** | PostgreSQL RLS tiene bug de seguridad | 1 | 5 | 5 | Testing exhaustivo + audit | Security Lead |

### 13.2. Riesgos de Contexto

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC04-001** | UC04 se atrasa y bloquea UCs posteriores | 3 | 5 | 15 | Parallel development + mock interfaces | Product Owner |
| **RISK-CTX-UC04-002** | Requisitos regulatorios cambian frecuentemente | 4 | 3 | 12 | Change control board + impact analysis | Legal Counsel |
| **RISK-CTX-UC04-003** | Equipo no tiene expertise en circuit breakers | 3 | 4 | 12 | Hiring + training + external audit | CTO |
| **RISK-CTX-UC04-004** | Equipo no tiene expertise en optimistic locking | 2 | 4 | 8 | Training + pair programming | Tech Lead |
| **RISK-CTX-UC04-005** | Stakeholders no entienden CRUD lifecycle | 4 | 3 | 12 | Education + demos + documentation | Product Owner |
| **RISK-CTX-UC04-006** | SENASA no acepta DID definitivo como identidad válida | 3 | 4 | 12 | Dual identity (DID + código caso) | Partnerships Lead |
| **RISK-CTX-UC04-007** | ISO 11784/11785 cambia requisitos de microchip | 2 | 5 | 10 | Legal monitoring + flexible config | Legal Counsel |
| **RISK-CTX-UC04-008** | UELN standard cambia formato | 2 | 4 | 8 | Versioned validation + backward compatibility | Integration Lead |
| **RISK-CTX-UC04-009** | FEI no tiene API estandarizada | 3 | 3 | 9 | Adapter pattern + manual entry fallback | Integration Lead |
| **RISK-CTX-UC04-010** | Stud Books no tienen API estandarizada | 3 | 3 | 9 | Adapter pattern + manual entry fallback | Integration Lead |

---

## 14. Roadmap de Evolución del Contexto

### 14.1. Fases de Evolución

| Fase | Período | Cambios de Contexto | Impacto en UC04 |
|------|---------|---------------------|-----------------|
| **Fase 1: Fundación** | Meses 1-4 | UC01 + UC02 + UC03 + UC04 completos + 8 UCs críticos MVP | UC04 estable |
| **Fase 2: Core** | Meses 5-9 | 7 UCs Fase 2 + integraciones regulatorias completas | UC04 extendido |
| **Fase 3: Expansión** | Meses 10-14 | 1 UC Fase 3 + multi-región | UC04 escalado |
| **Fase 4: Escala** | Meses 15-18 | AI Platform + marketplace | UC04 optimizado |
| **Fase 5: Madurez** | Meses 19-24 | ISO 27001 + SOC 2 + B-Corp | UC04 certificado |

### 14.2. Evolución de Integraciones Regulatorias

| Integración | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|-------------|--------|--------|--------|--------|--------|
| **SENASA** | API v1 + fallback | API v2 + webhook | API v3 + real-time | API v4 + AI validation | Certified |
| **Stud Books** | API v1 + fallback | API v2 + bulk | API v3 + real-time | API v4 + AI validation | Certified |
| **FEI** | No | Manual | API v1 | API v2 + real-time | Certified |
| **HOUSHI** | Manual + ZKP | API v1 + ZKP | API v2 + real-time | API v3 + AI | Certified |
| **UMA-05** | ML básico | ML avanzado | Multi-model | Quantum-safe | Certified |
| **Job Scheduler** | Single instance | Distributed | Multi-region | Multi-cloud | Certified |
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
| **UMA-05** | ML básico | ML avanzado | Multi-model | Quantum-safe | Certified |
| **Job Scheduler** | Single | Distributed | Multi-region | Multi-cloud | Certified |
| **Circuit Breakers** | Redis state | Multi-Redis | Multi-region | Multi-cloud | Certified |

### 14.4. Evolución de Particularidades de UC04

| Particularidad | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|----------------|--------|--------|--------|--------|--------|
| **CRUD operations** | 6 básicas | 8 extendidas | 10 avanzadas | 12 AI-powered | Certified |
| **Validación regulatoria** | SENASA + Stud Book | + FEI | Multi-country | AI validation | Certified |
| **Re-verificación** | 12 meses manual | 12 meses auto | 6 meses auto | 3 meses auto | Certified |
| **Desvinculación** | Básica | Con ZKP | Multi-level | AI-assisted | Certified |
| **Historial append-only** | 3 tablas | 5 tablas | 7 tablas | 10 tablas | Certified |
| **Optimistic locking** | Básico | Avanzado | AI-based | Predictive | Certified |
| **Circuit breakers** | 3 organismos | 5 organismos | 10 organismos | 15 organismos | Certified |
| **Fallback regulatorio** | Local + flag | ML fallback | Predictive | Auto-recovery | Certified |
| **UMA-05 integration** | Exact match | Fuzzy match | ML-based | Quantum-safe | Certified |
| **Publication firewall** | Básico | Avanzado | Multi-level | AI-powered | Certified |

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
| **`UMA05_Engine_Architecture.md`** | **Crítico**: ML duplicate detection |
| **`Job_Scheduler_Architecture.md`** | **Crítico**: Re-verificación periódica |
| `Security_Threat_Model.md` | Modelo de amenazas |
| `Compliance_Framework.md` | **Crítico**: ISO 11784/11785, UELN, SENASA, FEI |
| `Data_Strategy.md` | Estrategia de datos |
| `Privacy_Framework.md` | **Crítico**: Marco de privacidad |
| `Integration_Guide.md` | Guía de integración |
| `Disaster_Recovery_Plan.md` | Plan de DR |
| `Crisis_Management_Protocol.md` | Protocolo de crisis |
| `FinOps_and_Cloud_Cost_Model.md` | Modelo de costos |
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
| `Ethical_Framework.md` | **Crítico**: Marco ético |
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
| `09_Cryptographic_Standards.md` | **Crítico**: PQC, ZKP |
| `10_AI_Ethics_Standards.md` | **Crítico**: Ética en ML (UMA-05) |
| `11_Privacy_Retention_and_Consent_Framework.md` | **Crítico**: Framework de privacidad |

### 15.3. Otros UCs del EPIC 01

| UC | Relación con UC04 |
|----|-------------------|
| **UMA-01** | Complementario (identidad desde inicio) |
| **UMA-02** | Predecesor indirecto (crea equino NN) |
| **UMA-03** | Predecesor directo (regulariza NN → Activo) |
| **UMA-04** | — |
| **UMA-05** | Bidireccional (detección de duplicados) |
| **UMA-06** | Relacionado (registro de nacimientos) |
| **UMA-07** | Relacionado (importación masiva de NN legacy) |
| **UMA-08** | Consecuente (actualización de reseña gráfica) |
| **UMA-09** | Consecuente (gestión de nombres y alias) |
| **UMA-10** | Consecuente (actualización de atributos post-gestión) |
| **UMA-11** | Consecuente (genealogía vía UELN) |
| **UMA-12** | Consecuente (gestión de multimedia post-gestión) |
| **UMA-13** | Consecuente (documentos de propiedad post-gestión) |
| **UMA-14** | Consecuente (búsqueda por identificadores) |
| **UMA-15** | Consecuente (consulta de perfil integral post-gestión) |
| **UMA-16** | Consecuente (visibilidad y privacidad post-gestión) |
| **UMA-17** | Consecuente (Pasaporte de Vida requiere IDs verificados) |
| **UMA-18** | Consecuente (transiciones de estado vital post-gestión) |
| **UMA-19** | Consecuente (archivado y restauración post-gestión) |
| **UMA-20** | Relacionado (Legal Hold bloquea gestión) |

### 15.4. Otros Motores

| Motor | Relación con UC04 |
|-------|-------------------|
| **UMA** | Motor propietario |
| **KIZUSHI** | Audit trail + sellado PQC + DID Resolver |
| **HITO** | Validación de propietario |
| **SHUGO** | Autenticación + autorización |
| **NOTIFY** | Notificaciones + alertas de re-verificación |
| **OMOTE** | Actualización de perfil público |
| **UMA-05** | **Crítico**: Detección de duplicados fuzzy con ML |
| **Job Scheduler** | **Crítico**: Re-verificación periódica cada 12 meses |
| **VITA** | Consulta de identidad post-gestión |
| **RESCUE** | Consulta de identidad post-rescate |
| **KAIFUKU** | Consulta de identidad post-rehabilitación |
| **MATCH** | Consulta de identidad post-gestión |
| **SHŪTEN** | Consulta de historial post-gestión |
| **MEMORIA** | Actualización de estado post-gestión |
| **TENPO** | Consulta de identidad post-gestión |
| **HOUSHI** | **Crítico**: Validación/resolución de Legal Hold |
| **TSUNAGU** | **Crítico**: Integraciones regulatorias externas |
| **KIDŌ** | No aplica (UC04 requiere online) |
| **KIZUNA** | ReBAC + relaciones |
| **VAL** | Consulta de identidad post-gestión |

---

## 16. Historial de Cambios

| Versión | Fecha | | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del documento de contexto y referencias cruzadas con contexto del EPIC 01, posición del UC04, relaciones con 19 UCs, relaciones con 19 motores, matriz de dependencias, referencias cruzadas con 17 documentos del EPIC, 61 documentos de 00_Global, 25+ estándares externos, mapa de integración con 11 sistemas externos regulatorios, glosario de 80+ términos, 10 ADRs de contexto, 22 riesgos (12 integración + 10 contexto), roadmap de evolución y referencias cruzadas completas |

---

## 17. Anexos

- **Anexo A:** Mapa Completo de Dependencias (JSON)
- **Anexo B:** Glosario Completo de Términos (PDF)
- **Anexo C:** Lista de Contactos de Integración Regulatoria (CSV)
- **Anexo D:** Contratos de Integración con Sistemas Regulatorios
- **Anexo E:** Matriz RACI para UC04
- **Anexo F:** Lista de Stakeholders del UC04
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
- **Anexo Q:** CRUD Lifecycle Documentation
- **Anexo R:** Optimistic Locking Strategy Document
- **Anexo S:** Circuit Breaker Configuration Guide
- **Anexo T:** Append-Only Table Design Guide
- **Anexo U:** Fallback Regulatorio Policy Document
- **Anexo V:** UMA-05 Integration Contract
- **Anexo W:** Job Scheduler Integration Contract
- **Anexo X:** ISO 11784/11785 Compliance Checklist
- **Anexo Y:** UELN Standard Compliance Checklist
- **Anexo Z:** SENASA Res. 211/2019 Compliance Checklist
- **Anexo AA:** FEI Regulations Compliance Checklist
- **Anexo AB:** GDPR Art. 25 Compliance Checklist
- **Anexo AC:** Ley 14.346 Compliance Checklist
- **Anexo AD:** ISO 27001 Compliance Checklist
- **Anexo AE:** SOC 2 Type II Compliance Checklist
- **Anexo AF:** W3C DID Core Compliance Checklist

---

<div align="center">
<i>馬 — "Caballo" — El contexto completo como mapa de navegación del UC UMA-04 en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🗺️ Este documento contiene el contexto del EPIC y referencias cruzadas del UC UMA-04. Acceso obligatorio para Architects, Product Owners, Tech Leads, Integration Specialists, Legal Counsel, Compliance Officers, DPOs y nuevos desarrolladores.</i>
</div>