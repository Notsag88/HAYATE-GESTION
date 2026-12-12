# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Architects, Product Owners, Tech Leads, Integration Specialists y auditores de trazabilidad  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148 (Requirements Engineering), C4 Model, TOGAF  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del EPIC 01 dentro de HAYATE](#2-contexto-del-epic-01-dentro-de-hayate)
- [3. Posición del UC01 dentro del EPIC 01](#3-posición-del-uc01-dentro-del-epic-01)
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

Este **EPIC Context and Cross References** documento establece el **contexto completo** del caso de uso **UMA-01: Registrar Equino Identificado** dentro del ecosistema HAYATE. Proporciona un **mapa de navegación exhaustivo** que conecta este UC con:

- Los otros 19 UCs del EPIC 01
- Los 16 documentos maestros del EPIC 01
- Los 61 documentos de `00_Global`
- Los 17 motores de dominio + 2 transversales
- Los sistemas externos (SENASA, FEI, Stud Books)
- Los estándares regulatorios y técnicos

### 1.2. Propósito

1. **Proporcionar contexto** completo del UC01 dentro de HAYATE
2. **Mapear dependencias** con otros UCs, motores y sistemas
3. **Facilitar navegación** entre documentos relacionados
4. **Identificar impactos** de cambios en UC01 sobre el ecosistema
5. **Servir como punto de entrada** para onboarding de nuevos desarrolladores
6. **Documentar decisiones** de contexto e integración (ADRs)
7. **Gestionar riesgos** de integración y dependencia
8. **Establecer trazabilidad** completa end-to-end

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del EPIC 01** dentro de la arquitectura de HAYATE
- ✅ **Posición del UC01** dentro del EPIC 01 (prioridad, fase, dependencias)
- ✅ **Relaciones con 19 UCs** del EPIC 01 (precedentes, consecuentes, complementarios)
- ✅ **Relaciones con 17 motores** de dominio + 2 transversales
- ✅ **Matriz de dependencias** completas (directas, indirectas, críticas)
- ✅ **Referencias cruzadas** con 16 documentos del EPIC 01
- ✅ **Referencias cruzadas** con 61 documentos de 00_Global
- ✅ **Referencias cruzadas** con 15+ estándares externos
- ✅ **Mapa de integración** con sistemas externos (SENASA, FEI, Stud Books)
- ✅ **Glosario** de 50+ términos específicos
- ✅ **7 ADRs** de contexto e integración
- ✅ **5 riesgos** de integración
- ✅ **Roadmap de evolución** del contexto

### 1.4. No Alcance

- ❌ Detalles técnicos de implementación (→ documentos 01-12)
- ❌ Especificación de APIs (→ `06_API_Contract_OpenAPI.md`)
- ❌ Modelo de datos (→ `10_UC_Specific_Data_Model.md`)
- ❌ Análisis de amenazas (→ `11_UC_Specific_Security_Threats.md`)

### 1.5. Audiencia Objetivo

| Audiencia | Uso del Documento |
|-----------|-------------------|
| **Nuevos desarrolladores** | Onboarding y comprensión del contexto |
| **Architects** | Evaluación de impacto de cambios |
| **Product Owners** | Priorización y planificación |
| **Integration Specialists** | Mapeo de dependencias externas |
| **QA Leads** | Estrategia de testing de integración |
| **Auditores** | Trazabilidad y compliance |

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
| **Motores Relacionados** | KIZUSHI (audit), HITO (actores), SHUGO (IAM), NOTIFY (notificaciones) |
| **Fase MVP** | Fase 1: Fundación (Meses 1-4) |
| **UCs Totales** | 20 (12 críticos MVP + 7 Fase 2 + 1 Fase 3) |
| **Documentos** | 17 maestros + ~280 de UCs = ~300 documentos |
| **Inversión Estimada** | USD 5M (Fase 1) |
| **Impacto de Negocio** | Habilita trazabilidad legal, adopciones, donaciones, compliance |

### 2.3. Principios del EPIC 01

| # | Principio | Descripción |
|---|-----------|-------------|
| **EPIC01-P1** | **Identidad Soberana** | Cada equino controla su identidad digital (DID) |
| **EPIC01-P2** | **Trazabilidad Inmutable** | Todo cambio queda registrado con PQC + LTV |
| **EPIC01-P3** | **Interoperabilidad Global** | Compatible con W3C, ISO, FEI, SENASA |
| **EPIC01-P4** | **Privacidad por Diseño** | ZKP, Publication Firewall, crypto-shredding |
| **EPIC01-P5** | **Longevidad Legal** | Validez de documentos por 20+ años |
| **EPIC01-P6** | **Offline-First** | Operación sin conectividad (KIDŌ) |
| **EPIC01-P7** | **Ética en Identidad** | Respeto por la identidad del equino |

---

## 3. Posición del UC01 dentro del EPIC 01

### 3.1. Prioridad y Fase

| Atributo | Valor |
|----------|-------|
| **UC ID** | UMA-01 |
| **Nombre** | Registrar Equino Identificado |
| **Prioridad** | 🔴 Crítica (MVP) |
| **Fase** | Fase 1: Fundación (Sprint 1-2) |
| **Dependencia** | Ninguna (es el primer UC) |
| **Dependientes** | 19 UCs del EPIC 01 |
| **Actor Principal** | Coordinador de Santuario |
| **Frecuencia** | Alta (diaria) |
| **Complejidad** | Alta |
| **Story Points** | ~158 SP |
| **Duración Estimada** | 8 semanas |

### 3.2. Relación con Otros UCs Críticos del MVP

```plantuml
@startuml UC01_Relationships_MVP
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones del UC01 con UCs Críticos del MVP (疾風)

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

UC01 --> UC02 : "Complementa\n(NN vs Identificado)"
UC01 --> UC03 : "Habilita\n(regularización)"
UC01 --> UC04 : "Depende de\n(identificadores)"
UC01 --> UC05 : "Depende de\n(detección)"
UC01 --> UC06 : "Habilita\n(nacimiento)"
UC01 --> UC11 : "Habilita\n(genealogía)"
UC01 --> UC14 : "Habilita\n(búsqueda)"
UC01 --> UC15 : "Habilita\n(consulta)"
UC01 --> UC17 : "Habilita\n(pasaporte)"
UC01 --> UC18 : "Habilita\n(transiciones)"
UC01 --> UC20 : "Habilita\n(legal hold)"

note right of UC01
  **UC Fundacional:**
  Sin UC01, ningún otro
  UC del EPIC puede
  funcionar
end note

@enduml
```

### 3.3. Dependencias de UC01

| Tipo | UCs | Descripción |
|------|-----|-------------|
| **Predecesores** | Ninguno | UC01 es el primer UC |
| **Sucesores Directos** | UC02, UC03, UC04, UC05, UC06, UC11, UC14, UC15, UC17, UC18, UC20 | Requieren que UC01 esté completo |
| **Complementarios** | UC07, UC08, UC09, UC10, UC12, UC13, UC16, UC19 | Mejoran UC01 pero no bloquean |
| **Independientes** | Ninguno | Todos dependen de UC01 |

---

## 4. Relaciones con Otros UCs del EPIC 01

### 4.1. Matriz de Relaciones entre UCs

| UC | Relación con UC01 | Tipo | Dependencia | Impacto |
|----|-------------------|------|-------------|---------|
| **UMA-01** | — | — | — | — |
| **UMA-02** | Registro alternativo (NN) | Complementario | Baja | Medio |
| **UMA-03** | Regularización de NN | Consecuente | Alta | Alto |
| **UMA-04** | Gestión de identificadores | Dependiente | Alta | Alto |
| **UMA-05** | Detección de duplicados | Dependiente | Alta | Alto |
| **UMA-06** | Registro de nacimiento | Dependiente | Media | Medio |
| **UMA-07** | Importación masiva | Dependiente | Media | Medio |
| **UMA-08** | Reseña gráfica | Dependiente | Baja | Bajo |
| **UMA-09** | Nombres y alias | Dependiente | Baja | Bajo |
| **UMA-10** | Actualización de atributos | Dependiente | Media | Medio |
| **UMA-11** | Genealogía y DNA | Dependiente | Alta | Alto |
| **UMA-12** | Multimedia y documentos | Dependiente | Media | Medio |
| **UMA-13** | Documentos de propiedad | Dependiente | Media | Medio |
| **UMA-14** | Búsqueda y listado | Dependiente | Alta | Alto |
| **UMA-15** | Consulta de perfil | Dependiente | Alta | Alto |
| **UMA-16** | Visibilidad y privacidad | Dependiente | Media | Medio |
| **UMA-17** | Pasaporte de Vida | Dependiente | Alta | Alto |
| **UMA-18** | Transiciones de ciclo de vida | Dependiente | Alta | Alto |
| **UMA-19** | Archivado y restauración | Dependiente | Baja | Bajo |
| **UMA-20** | Retención y Legal Hold | Dependiente | Alta | Alto |

### 4.2. Flujos de Datos entre UCs

| UC Origen | UC Destino | Datos Compartidos | Frecuencia |
|-----------|------------|-------------------|------------|
| **UC01** | UC02 | Datos de equinos identificados | Por registro |
| **UC01** | UC03 | Datos de equinos NN | Por regularización |
| **UC01** | UC04 | Identificadores creados | Por gestión |
| **UC01** | UC05 | Datos para detección de duplicados | Por registro |
| **UC01** | UC11 | Datos de equinos para genealogía | Por registro |
| **UC01** | UC14 | Equinos registrados | Por búsqueda |
| **UC01** | UC15 | Perfiles de equinos | Por consulta |
| **UC01** | UC17 | Datos para Pasaporte de Vida | Por generación |
| **UC01** | UC18 | Estado vital inicial | Por transición |
| **UC01** | UC20 | Datos para Legal Hold | Por activación |

---

## 5. Relaciones con Otros Motores de HAYATE

### 5.1. Matriz de Relaciones con Motores

| Motor | Relación con UC01 | Tipo | Criticidad | Frecuencia |
|-------|-------------------|------|------------|------------|
| **UMA** | Motor propietario | — | 🔴 Crítica | Continua |
| **KIZUSHI** | Audit trail + sellado PQC | Dependiente | 🔴 Crítica | Por registro |
| **HITO** | Validación de propietario | Dependiente | 🟠 Alta | Por registro |
| **SHUGO** | Autenticación + autorización | Dependiente | 🔴 Crítica | Por request |
| **NOTIFY** | Notificaciones de éxito | Dependiente | 🟡 Media | Por registro |
| **OMOTE** | Publicación de perfil | Dependiente | 🟡 Media | Por registro |
| **VITA** | Consulta de identidad | Consumidor | 🟠 Alta | Por consulta |
| **RESCUE** | Creación de identidad NN | Consumidor | 🟠 Alta | Por rescate |
| **KAIFUKU** | Consulta de identidad | Consumidor | 🟡 Media | Por rehabilitación |
| **MATCH** | Consulta de identidad + VC | Consumidor | 🟠 Alta | Por adopción |
| **SHŪTEN** | Consulta de historial | Consumidor | 🟡 Media | Por retiro |
| **MEMORIA** | Actualización de estado | Consumidor | 🟠 Alta | Por fallecimiento |
| **TENPO** | Consulta de identidad | Consumidor | 🟢 Baja | Por instalación |
| **HOUSHI** | Consulta de identidad | Consumidor | 🟡 Media | Por legal |
| **TSUNAGU** | Integraciones externas | Dependiente | 🟠 Alta | Por validación |
| **KIDŌ** | Offline-first | Dependiente | 🟡 Media | Por sync |
| **KIZUNA** | ReBAC + relaciones | Dependiente | 🟠 Alta | Por autorización |
| **VAL** | Consulta de identidad | Consumidor | 🟢 Baja | Por competición |

### 5.2. Diagrama de Integración con Motores

```plantuml
@startuml UC01_Motor_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Integración del UC01 con Motores de HAYATE (疾風)

rectangle "🐎 UC01: Registrar Equino Identificado" as UC01

package "🔴 Dependencias Críticas" {
    rectangle "KIZUSHI\n(Audit + PQC)" as KIZUSHI
    rectangle "SHUGO\n(IAM)" as SHUGO
}

package "🟠 Dependencias Altas" {
    rectangle "HITO\n(Actores)" as HITO
    rectangle "TSUNAGU\n(Integraciones)" as TSUNAGU
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
}

package "🟡 Dependencias Medias" {
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "OMOTE\n(Portal)" as OMOTE
    rectangle "KIDŌ\n(Offline)" as KIDO
}

package "🟢 Consumidores" {
    rectangle "VITA\n(Veterinaria)" as VITA
    rectangle "RESCUE\n(Rescate)" as RESCUE
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "MEMORIA\n(Fallecimiento)" as MEMORIA
    rectangle "KAIFUKU\n(Rehab)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro)" as SHUTEN
    rectangle "HOUSHI\n(Legal)" as HOUSHI
    rectangle "TENPO\n(Instalaciones)" as TENPO
    rectangle "VAL\n(Vida Activa)" as VAL
}

UC01 --> KIZUSHI : "Sellar eventos\n(PQC + LTV)"
UC01 --> SHUGO : "AuthN + AuthZ"
UC01 --> HITO : "Validar propietario"
UC01 --> TSUNAGU : "Integraciones\nexternas"
UC01 --> KIZUNA : "ReBAC checks"
UC01 --> NOTIFY : "Notificar éxito"
UC01 --> OMOTE : "Publicar perfil"
UC01 --> KIDO : "Sync offline"

VITA --> UC01 : "Consultar identidad"
RESCUE --> UC01 : "Crear identidad NN"
MATCH --> UC01 : "Consultar + VC"
MEMORIA --> UC01 : "Actualizar estado"
KAIFUKU --> UC01 : "Consultar identidad"
SHUTEN --> UC01 : "Consultar historial"
HOUSHI --> UC01 : "Consultar identidad"
TENPO --> UC01 : "Consultar identidad"
VAL --> UC01 : "Consultar identidad"

note right of UC01
  **Motor Central:**
  Todos los motores
  consultan o actualizan
  la identidad gestionada
  por UC01
end note

@enduml
```

---

## 6. Matriz de Dependencias Completas

### 6.1. Dependencias Directas

| Dependencia | Tipo | Criticidad | SLA | Fallback | Owner |
|-------------|------|------------|-----|----------|-------|
| **PostgreSQL** | Base de datos | 🔴 Crítica | 99.99% | Read replicas | DBA Lead |
| **Redis** | Cache | 🟠 Alta | 99.9% | DB queries | SRE Lead |
| **Kafka** | Event streaming | 🔴 Crítica | 99.99% | Buffer local | SRE Lead |
| **SHUGO IAM** | Autenticación | 🔴 Crítica | 99.99% | Token cache | Security Lead |
| **KIZUSHI** | Audit trail | 🔴 Crítica | 99.99% | Buffer + retry | SRE Lead |
| **SENASA API** | Validación externa | 🟠 Alta | 99.5% | Local validation | Integration Lead |
| **Stud Book API** | Validación externa | 🟡 Media | 99% | Local validation | Integration Lead |
| **ML Service** | Detección duplicados | 🟠 Alta | 99.5% | Rule-based | ML Engineer |
| **S3 WORM** | Storage documentos | 🔴 Crítica | 99.999999999% | Local buffer | SRE Lead |

### 6.2. Dependencias Indirectas

| Dependencia | Tipo | Criticidad | Impacto | Mitigación |
|-------------|------|------------|---------|------------|
| **AWS us-east-1** | Infraestructura | 🔴 Crítica | Caída total | Multi-region failover |
| **CloudFlare CDN** | Performance | 🟡 Media | Latencia alta | Fallback a origin |
| **Datadog APM** | Monitoreo | 🟡 Media | Sin observabilidad | Prometheus + Grafana |
| **PagerDuty** | Alerting | 🟠 Alta | Sin alertas | Slack + email |
| **GitHub Actions** | CI/CD | 🟠 Alta | Sin deploys | GitLab CI backup |

### 6.3. Matriz de Impacto de Cambios

| Cambio en UC01 | UCs Afectados | Motores Afectados | Impacto |
|----------------|---------------|-------------------|---------|
| **Cambiar schema de equinos** | Todos (19 UCs) | Todos (17 motores) | 🔴 Crítico |
| **Cambiar formato de DID** | UC03, UC04, UC11, UC17 | KIZUSHI, HITO, SHUGO | 🔴 Crítico |
| **Cambiar validación de microchip** | UC02, UC04, UC05 | SENASA, TSUNAGU | 🟠 Alto |
| **Cambiar estado vital inicial** | UC18, UC20 | MATCH, MEMORIA, SHŪTEN | 🟠 Alto |
| **Cambiar permisos de registro** | UC02, UC03, UC07 | SHUGO, KIZUNA | 🟠 Alto |
| **Cambiar formato de eventos** | UC17, UC18 | KIZUSHI, NOTIFY, OMOTE | 🟡 Medio |
| **Cambiar política de retención** | UC20 | KIZUSHI, HOUSHI | 🟡 Medio |

---

## 7. Referencias Cruzadas con Documentos del EPIC 01

### 7.1. Documentos Maestros del EPIC 01

| # | Documento | Versión | Relación con UC01 |
|---|-----------|---------|-------------------|
| 00 | `00_README.md` | 1.0 | **Índice**: Visión y alcance del EPIC |
| 01 | `01_EPIC_Domain_Model.md` | 1.0 | **Modelo**: Entidades y VOs que UC01 manipula |
| 02 | `02_Equine_Lifecycle_State_Model.md` | 1.0 | **Estados**: Máquina de estados que UC01 usa |
| 03 | `03_Business_Rules_Catalog.md` | 1.0 | **Reglas**: BR-UMA-001 a BR-UMA-010 aplicadas |
| 04 | `04_Identifier_Standards.md` | 1.0 | **Identificadores**: DID, microchip, UELN |
| 05 | `05_Data_Dictionary.md` | 1.0 | **Datos**: Estructura de tablas y campos |
| 06 | `06_API_Contract_OpenAPI.md` | 1.0 | **APIs**: POST /v1/equinos |
| 07 | `07_Domain_Events_Contract.md` | 1.0 | **Eventos**: EquinoRegistrado |
| 08 | `08_SHUGO_Authorization_Matrix.md` | 1.0 | **AuthZ**: Permisos uma:equino:create |
| 09 | `09_NFR_and_Performance_Targets.md` | 1.0 | **Performance**: SLAs y targets |
| 10 | `10_Privacy_Retention_LegalHold.md` | 1.0 | **Privacidad**: Consentimiento, retención |
| 11 | `11_Import_Migration_Strategy.md` | 1.0 | **Migración**: Importación de datos legacy |
| 12 | `12_UX_Flows_and_Wireframes.md` | 1.0 | **UX**: Flujos de usuario |
| 13 | `13_Test_Strategy_and_Acceptance.md` | 1.0 | **Tests**: Estrategia de testing |
| 14 | `14_Traceability_Matrix.md` | 1.0 | **Trazabilidad**: Matriz completa |
| 15 | `15_ADR_Register.md` | 1.0 | **ADRs**: 98 ADRs del EPIC |
| 16 | `16_Risk_Register_and_Assumptions.md` | 1.0 | **Riesgos**: 60+ riesgos del EPIC |

### 7.2. Documentos Específicos del UC01

| # | Documento | Versión | Propósito |
|---|-----------|---------|-----------|
| 01 | `01_Requirements_Specification.md` | 1.0 | 78 RFs + 64 RNFs |
| 02 | `02_Use_Case_Diagram.md` | 1.0 | 10 actores + 13 UCs |
| 03 | `03_Activity_Diagram.md` | 1.0 | 41 pasos + 5 swimlanes |
| 04 | `04_Initial_Domain_Model.md` | 1.0 | 1 AR + 4 entidades + 8 VOs |
| 05 | `05_State_Machine_Diagram.md` | 1.0 | 13 estados + 28 transiciones |
| 06 | `06_Robustness_Diagram.md` | 1.0 | 9 boundaries + 10 controls |
| 07 | `07_Sequence_Diagram.md` | 1.0 | 60+ mensajes |
| 08 | `08_Final_Class_Design.md` | 1.0 | 55 clases |
| 09 | `09_Modern_Artifacts.md` | 1.0 | C4 + Event Storming + Journey |
| 10 | `10_UC_Specific_Data_Model.md` | 1.0 | Schema PostgreSQL + JSON |
| 11 | `11_UC_Specific_Security_Threats.md` | 1.0 | 24 amenazas STRIDE |
| 12 | `12_UC_Specific_Performance_Benchmarks.md` | 1.0 | Benchmarks completos |
| 13 | **`13_EPIC_Context_and_Cross_References.md`** | **1.0** | **Este documento** |
| 14 | `14_Acceptance_Criteria_BDD.md` | 1.0 | Criterios BDD |

---

## 8. Referencias Cruzadas con Documentos de 00_Global

### 8.1. Categoría A: Fundacionales

| Documento | Relación con UC01 |
|-----------|-------------------|
| `Product_Vision.md` | Visión estratégica que UC01 implementa |
| `Domain_Analysis.md` | Análisis de dominio que define entidades |
| `Stakeholder_Map.md` | Actores que interactúan con UC01 |
| `Glossary.md` | Términos específicos del dominio |
| `Business_Model_Canvas.md` | Modelo de negocio que UC01 habilita |

### 8.2. Categoría B: Arquitectura

| Documento | Relación con UC01 |
|-----------|-------------------|
| `System_Architecture_Overview.md` | Arquitectura general del sistema |
| `UMA_Engine_Architecture.md` | Arquitectura específica del motor UMA |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura del motor de audit trail |
| `HITO_Engine_Architecture.md` | Arquitectura del motor de actores |
| `SHUGO_Engine_Architecture.md` | Arquitectura del motor IAM |

### 8.3. Categoría C: Seguridad y Datos

| Documento | Relación con UC01 |
|-----------|-------------------|
| `Security_Threat_Model.md` | Modelo de amenazas global |
| `Compliance_Framework.md` | Marco de compliance (GDPR, etc.) |
| `Data_Strategy.md` | Estrategia global de datos |
| `HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración con SHUGO |
| `Privacy_Framework.md` | Marco de privacidad global |

### 8.4. Categoría D: Operaciones

| Documento | Relación con UC01 |
|-----------|-------------------|
| `Integration_Guide.md` | Guía de integración con sistemas externos |
| `Disaster_Recovery_Plan.md` | Plan de recuperación ante desastres |
| `Crisis_Management_Protocol.md` | Protocolo de gestión de crisis |
| `Offline_First_Strategy.md` | Estrategia offline-first (KIDŌ) |
| `FinOps_and_Cloud_Cost_Model.md` | Modelo de costos cloud |
| `Migration_Strategy.md` | Estrategia de migración global |
| `Monitoring_and_Observability.md` | Monitoreo y observabilidad |

### 8.5. Categoría E: Calidad y Diseño

| Documento | Relación con UC01 |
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

| Documento | Relación con UC01 |
|-----------|-------------------|
| `Business_Model_Canvas.md` | Modelo de negocio |
| `Ethical_Framework.md` | Marco ético |
| `Impact_Metrics_Framework.md` | Métricas de impacto |
| `SROI_Methodology.md` | Metodología SROI |

### 8.7. Categoría G: Gobierno Documental

| Documento | Relación con UC01 |
|-----------|-------------------|
| `01_Documentation_Standards.md` | Estándares de documentación |
| `02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| `03_Motor_Registry.md` | Registro de motores |
| `04_Master_UC_Registry.md` | Registro de UCs |
| `05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| `06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |
| `07_Documentation_Definition_of_Done.md` | DoD de documentación |
| `08_MVP_Roadmap_and_Release_Plan.md` | Roadmap MVP |
| `09_Cryptographic_Standards.md` | Estándares criptográficos |
| `10_AI_Ethics_Standards.md` | Estándares de ética en IA |
| `11_Privacy_Retention_and_Consent_Framework.md` | Framework de privacidad |

---

## 9. Referencias Cruzadas con Estándares Externos

### 9.1. Estándares Técnicos

| Estándar | Organización | URL | Aplicación en UC01 |
|----------|--------------|-----|-------------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **RFC 4122 (UUID)** | IETF | https://tools.ietf.org/html/rfc4122 | UUIDs v4 |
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

| Estándar | Organización | URL | Aplicación en UC01 |
|----------|--------------|-----|-------------------|
| **NIST PQC (FIPS 203, 204, 205)** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **ISO 27002** | ISO | https://www.iso.org/standard/27002 | Controles de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Vulnerabilidades web |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |

### 9.3. Estándares de Calidad

| Estándar | Organización | URL | Aplicación en UC01 |
|----------|--------------|-----|-------------------|
| **ISO 25010** | ISO | https://www.iso.org/standard/35733.html | Calidad de software |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **C4 Model** | Simon Brown | https://c4model.com/ | Arquitectura |

### 9.4. Estándares de Dominio Ecuestre

| Estándar | Organización | URL | Aplicación en UC01 |
|----------|--------------|-----|-------------------|
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **SENASA Regulations** | SENASA | https://www.argentina.gob.ar/senasa | Sanidad animal Argentina |
| **Stud Book Standards** | Varios | — | Registros genealógicos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |

---

## 10. Mapa de Integración con Sistemas Externos

### 10.1. Sistemas Externos Críticos

| Sistema | Propósito | Protocolo | Autenticación | SLA | Fallback |
|---------|-----------|-----------|---------------|-----|----------|
| **SENASA** | Validación de microchips | REST API | API Key + OAuth 2.0 | 99.5% | Local validation + flag |
| **Stud Books** | Validación de UELN | REST API | API Key | 99% | Local validation + flag |
| **FEI** | Consulta de competiciones | REST API | API Key | 99% | Optional feature |
| **Laboratorios DNA** | Certificados de parentesco | REST API + File upload | API Key | 95% | Manual entry |
| **Aseguradoras** | Validación de pólizas | REST API | OAuth 2.0 | 99% | Manual verification |
| **Veterinarias** | Historias clínicas | FHIR API | OAuth 2.0 + mTLS | 99.5% | Manual entry |

### 10.2. Diagrama de Integración

```plantuml
@startuml UC01_External_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Integración con Sistemas Externos — UC01 (疾風)

rectangle "🐎 HAYATE UMA (UC01)" as UMA

package "🏛️ Sistemas Gubernamentales" {
    rectangle "SENASA\n(Argentina)" as SENASA
    rectangle "FEI\n(Internacional)" as FEI
    rectangle "Stud Books\n(Varios países)" as StudBooks
}

package "🔬 Sistemas Científicos" {
    rectangle "Laboratorios DNA" as DNALabs
    rectangle "Aseguradoras" as Insurance
}

package "🏥 Sistemas de Salud" {
    rectangle "Veterinarias\n(FHIR)" as Vets
    rectangle "Clínicas\nEspecializadas" as Clinics
}

package "💰 Sistemas Financieros" {
    rectangle "Pasarelas de Pago" as Payment
    rectangle "Bancos" as Banks
}

UM --> SENASA : "Validar microchip\n(REST API)"
UM --> FEI : "Consultar competiciones\n(REST API)"
UM --> StudBooks : "Validar UELN\n(REST API)"
UM --> DNALabs : "Certificados DNA\n(REST + File upload)"
UM --> Insurance : "Validar pólizas\n(REST API)"
UM --> Vets : "Historias clínicas\n(FHIR API)"
UM --> Clinics : "Consultas especializadas\n(FHIR API)"
UM --> Payment : "Procesar pagos\n(REST API)"
UM --> Banks : "Transferencias\n(REST API)"

note right of SENASA
  **Criticidad:** Alta
  **Fallback:** Validación local
  **Timeout:** 2 segundos
end note

note right of StudBooks
  **Criticidad:** Media
  **Fallback:** Validación local
  **Timeout:** 2 segundos
end note

note right of Vets
  **Criticidad:** Media
  **Fallback:** Manual entry
  **Timeout:** 5 segundos
end note

@enduml
```

### 10.3. Contratos de Integración

| Sistema | Contrato | Versión | Last Updated | Owner |
|---------|----------|---------|--------------|-------|
| **SENASA** | `SENASA_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **Stud Books** | `StudBook_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **FEI** | `FEI_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **Veterinarias** | `FHIR_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |

---

## 11. Glosario de Términos Específicos

### 11.1. Términos de Dominio Ecuestre

| Término | Definición | Ejemplo |
|---------|-----------|---------|
| **Equino** | Animal de la especie *Equus caballus* (caballo) o *Equus asinus* (burro) | "Relámpago", criollo, 6 años |
| **Microchip** | Identificador físico ISO 11784/11785 implantado subcutáneamente | `032123456789012` |
| **UELN** | Universal Equine Life Number - identificador global único | `ARG001234567890` |
| **DID** | Decentralized Identifier - identidad digital soberana (W3C) | `did:hayate:550e8400-...` |
| **Capa** | Color del pelaje del equino | Tordillo, Alazán, Negro |
| **Raza** | Línea genética del equino | Criollo, Árabe, Pura Sangre Inglés |
| **Stud Book** | Registro genealógico oficial de una raza | Stud Book Argentino |
| **FEI** | Fédération Équestre Internationale - federación ecuestre mundial | FEI |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria (Argentina) | SENASA |
| **Haras** | Establecimiento dedicado a la cría de equinos | Haras El Paraíso |
| **Santuario** | Organización de rescate y protección de equinos | Refugio Los Aromos |
| **NN** | Equino No Identificado - sin microchip/UELN al ingreso | "Caballo marrón rescatado" |
| **QoL** | Quality of Life - calidad de vida del equino | Score 0-10 |
| **HGS** | Horse Grimace Scale - escala de dolor equino | Score 0-12 |
| **Eutanasia ética** | Procedimiento humanitario para equinos con QoL irreversible | Requiere aprobación AI Ethics Board |

### 11.2. Términos Técnicos

| Término | Definición | Aplicación en UC01 |
|---------|-----------|-------------------|
| **Aggregate Root** | Entidad principal que controla transacciones | Equino |
| **Value Object** | Objeto inmutable sin identidad propia | DID, Microchip, UELN |
| **Domain Event** | Evento que representa un cambio de estado | EquinoRegistrado |
| **Event Sourcing** | Patrón de persistencia basado en eventos | KIZUSHI WORM |
| **CQRS** | Command Query Responsibility Segregation | Read/Write separation |
| **PQC** | Post-Quantum Cryptography | ML-DSA-65, ML-KEM-1024 |
| **ZKP** | Zero-Knowledge Proof | zk-STARKs |
| **LTV** | Long-Term Validation | RFC 3126 |
| **WORM** | Write Once Read Many | S3 Object Lock |
| **DID Document** | Documento W3C que describe un DID | Publicado en resolver |
| **Verifiable Credential** | Credencial verificable W3C | Pasaporte de Vida |
| **RBAC** | Role-Based Access Control | SHUGO TORII |
| **ABAC** | Attribute-Based Access Control | SHUGO TORII |
| **ReBAC** | Relationship-Based Access Control | SHUGO KIZUNA |
| **OIDC** | OpenID Connect | SHUGO KAGI |
| **mTLS** | Mutual TLS | Integraciones internas |
| **Circuit Breaker** | Patrón de resiliencia | SENASA/Stud Book |
| **Idempotency Key** | Clave para prevenir duplicados | POST /v1/equinos |
| **Rate Limiting** | Límite de requests por tiempo | API Gateway |
| **Soft Delete** | Eliminación lógica (no física) | Columna deleted_at |
| **RLS** | Row Level Security | PostgreSQL multi-tenant |
| **CTE** | Common Table Expression | Query optimization |
| **GIN Index** | Generalized Inverted Index | JSONB queries |
| **B-Tree Index** | Balanced Tree Index | Primary keys, foreign keys |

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

---

## 12. ADRs de Contexto e Integración

### 12.1. ADR-CTX-001: UC01 como UC Fundacional del EPIC 01

- **Estado**: ✅ Accepted
- **Contexto:** El EPIC 01 tiene 20 UCs, pero UC01 es el punto de entrada para todos los demás.
- **Decisión:** Priorizar UC01 en Sprint 1-2 y bloquear otros UCs hasta que UC01 esté completo.
- **Consecuencias:**
  - ✅ Base sólida para todos los demás UCs
  - ✅ Validación temprana de arquitectura
  - ✅ Riesgo mitigado de dependencias circulares
  - ⚠️ Delay en otros UCs si UC01 se atrasa
  - ⚠️ Presión sobre equipo de UC01
  - ⚠️ Requiere definición clara de interfaces

### 12.2. ADR-CTX-002: Integración SENASA con Fallback Local

- **Estado**: ✅ Accepted
- **Contexto:** SENASA API puede fallar o ser lenta, bloqueando el registro de equinos.
- **Decisión:** Implementar circuit breaker + fallback a validación local + flag para verificación posterior.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de SENASA
  - ✅ UX no bloqueada
  - ✅ Registro continuo
  - ⚠️ Posible registro de microchips inválidos
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Complejidad de estado "pending_verification"

### 12.3. ADR-CTX-003: Multi-Tenancy con RLS en lugar de Separate Databases

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples santuarios (tenants) comparten el sistema; se necesita aislamiento de datos.
- **Decisión:** Usar Row Level Security (RLS) en PostgreSQL en lugar de bases de datos separadas por tenant.
- **Consecuencias:**
  - ✅ Menor costo de infraestructura
  - ✅ Fácil mantenimiento
  - ✅ Backups unificados
  - ⚠️ Complejidad de políticas RLS
  - ⚠️ Riesgo de fuga de datos si RLS falla
  - ⚠️ Performance overhead (~5-10%)

### 12.4. ADR-CTX-004: Event Sourcing para Audit Trail Legal

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios de identidad y estado vital tienen implicaciones legales; se necesita audit trail inmutable.
- **Decisión:** Implementar event sourcing con KIZUSHI WORM + PQC + LTV para todos los eventos críticos.
- **Consecuencias:**
  - ✅ Audit trail inmutable y verificable
  - ✅ Validez legal 20+ años
  - ✅ Time travel y replay
  - ⚠️ Complejidad de implementación
  - ⚠️ Storage adicional para eventos
  - ⚠️ Requiere snapshot strategy para performance

### 12.5. ADR-CTX-005: Offline-First con KIDŌ para Rescatistas

- **Estado**: ✅ Accepted
- **Contexto:** Los rescatistas operan en zonas rurales sin conectividad; necesitan registrar equinos offline.
- **Decisión:** Implementar KIDŌ engine con CRDTs, SQLCipher, y sync diferido cuando hay conexión.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente
  - ✅ Sync automático cuando hay conexión
  - ⚠️ Complejidad de resolución de conflictos
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere CRDTs para merge

### 12.6. ADR-CTX-006: Publicación de Perfiles con Publication Firewall

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de equinos no deben revelar PII de propietarios ni ubicación exacta.
- **Decisión:** Implementar Publication Firewall con sanitización automática de datos sensibles.
- **Consecuencias:**
  - ✅ Privacidad de propietarios protegida
  - ✅ Seguridad de equinos (no ubicación exacta)
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Complejidad de reglas de sanitización
  - ⚠️ Posible over-sanitization
  - ⚠️ Requiere mantenimiento de reglas

### 12.7. ADR-CTX-007: Integración con ML para Detección de Duplicados

- **Estado**: ✅ Accepted
- **Contexto:** Las reglas determinísticas no detectan todos los duplicados (nombres similares, fechas cercanas).
- **Decisión:** Implementar modelo de ML para detección de duplicados con confianza > 90%.
- **Consecuencias:**
  - ✅ Mejor detección de duplicados
  - ✅ Reduce revisión manual
  - ✅ Escalable a millones de registros
  - ⚠️ Requiere training data
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita mantenimiento del modelo

---

## 13. Riesgos de Integración y Contexto

### 13.1. Matriz de Riesgos de Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-INT-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-INT-002** | Stud Book no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-INT-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-INT-004** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-INT-005** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-INT-006** | PostgreSQL RLS tiene bug de seguridad | 1 | 5 | 5 | Testing exhaustivo + audit | Security Lead |
| **RISK-INT-007** | Kafka pierde eventos bajo carga | 2 | 4 | 8 | At-least-once + idempotency | SRE Lead |
| **RISK-INT-008** | Redis cache se satura | 3 | 3 | 9 | Eviction policy + monitoring | SRE Lead |
| **RISK-INT-009** | ML model tiene sesgo | 3 | 4 | 12 | Bias audits + diverse training data | ML Engineer |
| **RISK-INT-010** | S3 WORM tiene costo inesperado | 2 | 3 | 6 | Lifecycle policies + monitoring | FinOps Lead |

### 13.2. Riesgos de Contexto

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-001** | UC01 se atrasa y bloquea otros UCs | 3 | 5 | 15 | Parallel development + mock interfaces | Product Owner |
| **RISK-CTX-002** | Requisitos de UC01 cambian frecuentemente | 4 | 3 | 12 | Change control board + impact analysis | Product Owner |
| **RISK-CTX-003** | Equipo no tiene expertise en DDD | 3 | 4 | 12 | Training + pair programming + external consultant | Engineering Manager |
| **RISK-CTX-004** | Equipo no tiene expertise en PQC | 2 | 5 | 10 | Hiring + training + external audit | CTO |
| **RISK-CTX-005** | Stakeholders no entienden DID/VC | 4 | 3 | 12 | Education + demos + documentation | Product Owner |

---

## 14. Roadmap de Evolución del Contexto

### 14.1. Fases de Evolución

| Fase | Período | Cambios de Contexto | Impacto en UC01 |
|------|---------|---------------------|-----------------|
| **Fase 1: Fundación** | Meses 1-4 | UC01 completo + 11 UCs críticos MVP | UC01 estable |
| **Fase 2: Core** | Meses 5-9 | 7 UCs Fase 2 + integraciones completas | UC01 extendido |
| **Fase 3: Expansión** | Meses 10-14 | 1 UC Fase 3 + multi-región | UC01 escalado |
| **Fase 4: Escala** | Meses 15-18 | AI Platform + marketplace | UC01 optimizado |
| **Fase 5: Madurez** | Meses 19-24 | ISO 27001 + SOC 2 + B-Corp | UC01 certificado |

### 14.2. Evolución de Integraciones

| Integración | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|-------------|--------|--------|--------|--------|--------|
| **SENASA** | Manual | API v1 | API v2 + webhook | API v3 + real-time | Certified |
| **Stud Books** | Manual | API v1 | API v2 + bulk | API v3 + real-time | Certified |
| **FEI** | No | Manual | API v1 | API v2 + real-time | Certified |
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

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Secciones Relevantes |
|-----------|---------------------|
| `00_README.md` | Visión, alcance, principios |
| `01_EPIC_Domain_Model.md` | Entidades, VOs, invariantes |
| `02_Equine_Lifecycle_State_Model.md` | Estados, transiciones |
| `03_Business_Rules_Catalog.md` | Reglas de negocio |
| `04_Identifier_Standards.md` | DID, microchip, UELN |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | Endpoints, schemas |
| `07_Domain_Events_Contract.md` | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | Permisos, roles |
| `09_NFR_and_Performance_Targets.md` | SLAs, targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad, retención |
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
| `KIZUSHI_Engine_Architecture.md` | Arquitectura de KIZUSHI |
| `HITO_Engine_Architecture.md` | Arquitectura de HITO |
| `SHUGO_Engine_Architecture.md` | Arquitectura de SHUGO |
| `Security_Threat_Model.md` | Modelo de amenazas |
| `Compliance_Framework.md` | Marco de compliance |
| `Data_Strategy.md` | Estrategia de datos |
| `Privacy_Framework.md` | Marco de privacidad |
| `Integration_Guide.md` | Guía de integración |
| `Disaster_Recovery_Plan.md` | Plan de DR |
| `Crisis_Management_Protocol.md` | Protocolo de crisis |
| `Offline_First_Strategy.md` | Estrategia offline |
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
| `Ethical_Framework.md` | Marco ético |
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
| `09_Cryptographic_Standards.md` | Estándares criptográficos |
| `10_AI_Ethics_Standards.md` | Estándares de ética IA |
| `11_Privacy_Retention_and_Consent_Framework.md` | Framework de privacidad |

### 15.3. Otros UCs del EPIC 01

| UC | Relación con UC01 |
|----|-------------------|
| **UMA-02** | Registro alternativo (NN) |
| **UMA-03** | Regularización de NN |
| **UMA-04** | Gestión de identificadores |
| **UMA-05** | Detección de duplicados |
| **UMA-06** | Registro de nacimiento |
| **UMA-07** | Importación masiva |
| **UMA-08** | Reseña gráfica |
| **UMA-09** | Nombres y alias |
| **UMA-10** | Actualización de atributos |
| **UMA-11** | Genealogía y DNA |
| **UMA-12** | Multimedia y documentos |
| **UMA-13** | Documentos de propiedad |
| **UMA-14** | Búsqueda y listado |
| **UMA-15** | Consulta de perfil |
| **UMA-16** | Visibilidad y privacidad |
| **UMA-17** | Pasaporte de Vida |
| **UMA-18** | Transiciones de ciclo de vida |
| **UMA-19** | Archivado y restauración |
| **UMA-20** | Retención y Legal Hold |

### 15.4. Otros Motores

| Motor | Relación con UC01 |
|-------|-------------------|
| **UMA** | Motor propietario |
| **KIZUSHI** | Audit trail + sellado PQC |
| **HITO** | Validación de propietario |
| **SHUGO** | Autenticación + autorización |
| **NOTIFY** | Notificaciones de éxito |
| **OMOTE** | Publicación de perfil |
| **VITA** | Consulta de identidad |
| **RESCUE** | Creación de identidad NN |
| **KAIFUKU** | Consulta de identidad |
| **MATCH** | Consulta de identidad + VC |
| **SHŪTEN** | Consulta de historial |
| **MEMORIA** | Actualización de estado |
| **TENPO** | Consulta de identidad |
| **HOUSHI** | Consulta de identidad |
| **TSUNAGU** | Integraciones externas |
| **KIDŌ** | Offline-first |
| **KIZUNA** | ReBAC + relaciones |
| **VAL** | Consulta de identidad |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del documento de contexto y referencias cruzadas con contexto del EPIC 01, posición del UC01, relaciones con 19 UCs, relaciones con 17+2 motores, matriz de dependencias, referencias cruzadas con 16 documentos del EPIC, 61 documentos de 00_Global, 15+ estándares externos, mapa de integración con sistemas externos, glosario de 50+ términos, 7 ADRs de contexto, 10 riesgos de integración, 5 riesgos de contexto, roadmap de evolución y referencias cruzadas completas |

---

## 17. Anexos

- **Anexo A:** Mapa Completo de Dependencias (JSON)
- **Anexo B:** Glosario Completo de Términos (PDF)
- **Anexo C:** Lista de Contactos de Integración (CSV)
- **Anexo D:** Contratos de Integración con Sistemas Externos
- **Anexo E:** Matriz de RACI para UC01
- **Anexo F:** Lista de Stakeholders del UC01
- **Anexo G:** Calendario de Reviews y Aprobaciones
- **Anexo H:** Lista de Decisiones Pendientes
- **Anexo I:** Lista de Riesgos Abiertos
- **Anexo J:** Lista de Supuestos Validados
- **Anexo K:** Lista de Dependencias Críticas
- **Anexo L:** Lista de Integraciones Planificadas
- **Anexo M:** Lista de Estándares Aplicables
- **Anexo N:** Lista de Regulaciones Aplicables
- **Anexo O:** Lista de Certificaciones Requeridas

---

<div align="center">
<i>馬 — "Caballo" — El contexto completo como mapa de navegación del UC UMA-01 en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🗺️ Este documento contiene el contexto del EPIC y referencias cruzadas del UC UMA-01. Acceso obligatorio para Architects, Product Owners, Tech Leads y nuevos desarrolladores.</i>
</div>