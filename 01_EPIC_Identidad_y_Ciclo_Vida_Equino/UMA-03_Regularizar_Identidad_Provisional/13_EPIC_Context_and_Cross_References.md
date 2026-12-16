# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Architects, Product Owners, Tech Leads, Integration Specialists, Legal Counsel, Compliance Officers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148 (Requirements Engineering), C4 Model, TOGAF, Ley 14.346, SENASA Res. 211/2019, GDPR Art. 25, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del EPIC 01 dentro de HAYATE](#2-contexto-del-epic-01-dentro-de-hayate)
- [3. Posición del UC03 dentro del EPIC 01](#3-posición-del-uc03-dentro-del-epic-01)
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

Este **EPIC Context and Cross References** documento establece el **contexto completo** del caso de uso **UMA-03: Regularizar Identidad Provisional** dentro del ecosistema HAYATE. Proporciona un **mapa de navegación exhaustivo** que conecta este UC con:

- Los otros 19 UCs del EPIC 01
- Los 17 documentos maestros del EPIC 01
- Los 61 documentos de `00_Global`
- Los 17 motores de dominio + 2 transversales
- Los sistemas externos regulatorios (SENASA, Stud Books, HOUSHI, FEI)
- Los estándares regulatorios y técnicos específicos de UC03 (Ley 14.346, SENASA Res. 211/2019, W3C DID Core, GDPR Art. 25)

UMA-03 es el **puente crítico** entre la identidad provisional (NN) y la identidad definitiva (Activo), con implicaciones regulatorias, legales y de trazabilidad que lo distinguen de los UCs de creación.

### 1.2. Propósito

1. **Proporcionar contexto** completo del UC03 dentro de HAYATE
2. **Mapear dependencias** con otros UCs, motores y sistemas regulatorios
3. **Facilitar navegación** entre documentos relacionados
4. **Identificar impactos** de cambios en UC03 sobre el ecosistema
5. **Servir como punto de entrada** para onboarding de nuevos desarrolladores
6. **Documentar decisiones** de contexto e integración (ADRs)
7. **Gestionar riesgos** de integración regulatoria y dependencia
8. **Establecer trazabilidad** completa end-to-end
9. **Documentar particularidades** de UC03 (migración DID, transición estado, Legal Hold, alertas, regulatorio)
10. **Alinear equipos** backend, legal, compliance, integration y security

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del EPIC 01** dentro de la arquitectura de HAYATE
- ✅ **Posición del UC03** dentro del EPIC 01 (prioridad, fase, dependencias)
- ✅ **Relaciones con 19 UCs** del EPIC 01 (precedentes, consecuentes, complementarios)
- ✅ **Relaciones con 17 motores** de dominio + 2 transversales
- ✅ **Matriz de dependencias** completas (directas, indirectas, críticas, regulatorias)
- ✅ **Referencias cruzadas** con 17 documentos del EPIC 01
- ✅ **Referencias cruzadas** con 61 documentos de 00_Global
- ✅ **Referencias cruzadas** con 20+ estándares externos
- ✅ **Mapa de integración** con 8+ sistemas externos regulatorios
- ✅ **Glosario** de 60+ términos específicos
- ✅ **10 ADRs** de contexto e integración
- ✅ **10 riesgos** de integración
- ✅ **10 riesgos** de contexto
- ✅ **Roadmap de evolución** del contexto
- ✅ **Particularidades de UC03**: migración DID, transición estado, Legal Hold, alertas, regulatorio

### 1.4. No Alcance

- ❌ Detalles técnicos de implementación (→ documentos 01-12 de UC03)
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
| **Legal Counsel** | Contexto de Legal Hold y compliance |
| **Compliance Officers** | Contexto de Ley 14.346 y SENASA |
| **DPOs** | Contexto de privacidad y migración de identidad |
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
| **Motores Relacionados** | KIZUSHI (audit), HITO (actores), SHUGO (IAM), NOTIFY (notificaciones), KIDŌ (offline) |
| **Fase MVP** | Fase 1: Fundación (Meses 1-4) |
| **UCs Totales** | 20 (12 críticos MVP + 7 Fase 2 + 1 Fase 3) |
| **Documentos** | 17 maestros + ~280 de UCs = ~300 documentos |
| **Inversión Estimada** | USD 5M (Fase 1) |
| **Impacto de Negocio** | Habilita trazabilidad legal, adopciones, donaciones, compliance |

### 2.3. Principios del EPIC 01

| # | Principio | Descripción | Aplicación en UC03 |
|---|-----------|-------------|-------------------|
| **EPIC01-P1** | **Identidad Soberana** | Cada equino controla su identidad digital (DID) | Migración DID provisional → definitivo |
| **EPIC01-P2** | **Trazabilidad Inmutable** | Todo cambio queda registrado con PQC + LTV | Historial de estados append-only |
| **EPIC01-P3** | **Interoperabilidad Global** | Compatible con W3C, ISO, FEI, SENASA | Validación SENASA + Stud Book |
| **EPIC01-P4** | **Privacidad por Diseño** | ZKP, Publication Firewall, crypto-shredding | ZKP para denunciante en Legal Hold |
| **EPIC01-P5** | **Longevidad Legal** | Validez de documentos por 20+ años | LTV Archive en migración DID |
| **EPIC01-P6** | **Offline-First** | Operación sin conectividad (KIDŌ) | No aplica (UC03 requiere online) |
| **EPIC01-P7** | **Ética en Identidad** | Respeto por la identidad del equino | Preservación de DID provisional |
| **EPIC01-P8** | **Bienestar Animal** | Prioridad al equino sobre burocracia | Deadline 90 días, escalamiento SENASA |
| **EPIC01-P9** | **Transparencia Verificable** | Donantes pueden verificar uso de fondos | Audit trail inmutable en KIZUSHI |
| **EPIC01-P10** | **Compliance Regulatorio** | Cumplimiento normativo estricto | Ley 14.346, SENASA Res. 211/2019 |

---

## 3. Posición del UC03 dentro del EPIC 01

### 3.1. Prioridad y Fase

| Atributo | Valor |
|----------|-------|
| **UC ID** | UMA-03 |
| **Nombre** | Regularizar Identidad Provisional |
| **Prioridad** | 🔴 Crítica (MVP) |
| **Fase** | Fase 1: Fundación (Sprint 3-4) |
| **Dependencia** | Depende de UMA-02 (equino NN debe existir) |
| **Dependientes** | UMA-04, UMA-05, UMA-11, UMA-14, UMA-15, UMA-17, UMA-18, UMA-20 |
| **Actor Principal** | Coordinador de Santuario (70%), Veterinario (20%), Propietario (10%) |
| **Frecuencia** | Media (una vez por equino NN, dentro de los 90 días) |
| **Complejidad** | Muy Alta (migración identidad + regulatorio + Legal Hold) |
| **Story Points** | ~230 SP |
| **Duración Estimada** | 10 semanas |
| **Dispositivo Principal** | Web (desktop/tablet) con fallback mobile |
| **Conectividad** | Online obligatorio (validaciones regulatorias) |

### 3.2. Relación con Otros UCs Críticos del MVP

```plantuml
@startuml UC03_Relationships_MVP
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones del UC03 con UCs Críticos del MVP (疾風)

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

UC02 --> UC03 : "Habilita\n(regularización)"
UC03 --> UC01 : "Convierte a\nidentificado"
UC03 --> UC04 : "Habilita\n(gestión IDs)"
UC03 --> UC05 : "Habilita\n(detección duplicados)"
UC03 --> UC11 : "Habilita\n(genealogía)"
UC03 --> UC14 : "Habilita\n(búsqueda)"
UC03 --> UC15 : "Habilita\n(consulta perfil)"
UC03 --> UC17 : "Habilita\n(Pasaporte Vida)"
UC03 --> UC18 : "Habilita\n(transiciones)"
UC03 --> UC20 : "Habilita\n(Legal Hold)"

note right of UC03
  **UC Puente Crítico:**
  UC03 conecta el flujo
  NN (UC02) con el flujo
  identificado (UC01)
  Es el punto de no retorno
  de la identidad provisional
end note

note left of UC02
  **Predecesor obligatorio:**
  Sin UC02 no hay UC03
  (debe existir equino NN)
end note

@enduml
```

### 3.3. Dependencias de UC03

| Tipo | UCs | Descripción |
|------|-----|-------------|
| **Predecesores** | UMA-02 | Equino NN debe existir con DID provisional |
| **Sucesores Directos** | UMA-04, UMA-05, UMA-11, UMA-14, UMA-15, UMA-17, UMA-18, UMA-20 | Requieren que UC03 esté completo |
| **Complementarios** | UMA-01, UMA-06, UMA-07, UMA-08, UMA-09, UMA-10, UMA-12, UMA-13, UMA-16, UMA-19 | Mejoran UC03 pero no bloquean |
| **Independientes** | Ninguno | Todos dependen de UC01 o UC02 o UC03 |

### 3.4. Particularidades Únicas de UC03

| Particularidad | Descripción | Impacto en Arquitectura |
|----------------|-------------|------------------------|
| **Migración de identidad** | DID provisional → definitivo | Preservación de historial, publicación en resolver |
| **Transición de estado vital** | NN → Activo | Máquina de estados, validación de transición |
| **Validación regulatoria obligatoria** | SENASA + Stud Book | APIs externas con circuit breakers |
| **Resolución de Legal Hold** | Con validación HOUSHI | ZKP para anonimato, fail-closed |
| **Cancelación de alertas** | 4 alertas escalonadas | Integración con Alert Scheduler |
| **Notificaciones regulatorias** | SENASA + Stud Book | APIs externas con retry + DLQ |
| **Unit of Work complejo** | 6 operaciones ACID | Transacción atómica, optimistic locking |
| **Append-only audit trail** | Historial inmutable | Triggers de prevención, WORM storage |
| **Compliance estricto** | Ley 14.346, SENASA, GDPR | Audit trail, retention policies |
| **Fail-Closed para Legal Hold** | Si HOUSHI falla, se bloquea | Seguridad legal sobre disponibilidad |

---

## 4. Relaciones con Otros UCs del EPIC 01

### 4.1. Matriz de Relaciones entre UCs

| UC | Relación con UC03 | Tipo | Dependencia | Impacto |
|----|-------------------|------|-------------|---------|
| **UMA-01** | Complementario (identidad desde inicio) | Complementario | Baja | Medio |
| **UMA-02** | Predecesor (crea equino NN) | Predecesor | 🔴 Alta | Alto |
| **UMA-03** | — | — | — | — |
| **UMA-04** | Gestión de identificadores post-regularización | Consecuente | Alta | Alto |
| **UMA-05** | Detección de duplicados post-regularización | Consecuente | Alta | Alto |
| **UMA-06** | Registro de nacimientos (contraste) | Relacionado | Media | Medio |
| **UMA-07** | Importación masiva de NN legacy | Relacionado | Media | Medio |
| **UMA-08** | Actualización de reseña gráfica | Consecuente | Media | Medio |
| **UMA-09** | Gestión de nombres y alias | Consecuente | Baja | Bajo |
| **UMA-10** | Actualización de atributos post-regularización | Consecuente | Media | Medio |
| **UMA-11** | Genealogía post-regularización | Consecuente | Alta | Alto |
| **UMA-12** | Gestión de multimedia post-regularización | Consecuente | Media | Medio |
| **UMA-13** | Documentos de propiedad post-regularización | Consecuente | Media | Medio |
| **UMA-14** | Búsqueda de equinos regularizados | Consecuente | Alta | Alto |
| **UMA-15** | Consulta de perfil integral post-regularización | Consecuente | Alta | Alto |
| **UMA-16** | Visibilidad y privacidad post-regularización | Consecuente | Media | Medio |
| **UMA-17** | Pasaporte de Vida post-regularización | Consecuente | Alta | Alto |
| **UMA-18** | Transiciones de estado vital post-regularización | Consecuente | Alta | Alto |
| **UMA-19** | Archivado y restauración post-regularización | Consecuente | Baja | Bajo |
| **UMA-20** | Retención y Legal Hold post-regularización | Consecuente | Alta | Alto |

### 4.2. Flujos de Datos entre UCs

| UC Origen | UC Destino | Datos Compartidos | Frecuencia |
|-----------|------------|-------------------|------------|
| **UC02** | UC03 | Equino NN completo para regularización | Por regularización |
| **UC03** | UC01 | Equino regularizado (convierte NN en identificado) | Por regularización |
| **UC03** | UC04 | Identificadores vinculados post-regularización | Por gestión |
| **UC03** | UC05 | Datos para detección de duplicados post-regularización | Por registro |
| **UC03** | UC08 | Foto de reseña inicial (ya existe de UC02) | Por actualización |
| **UC03** | UC10 | Atributos actualizables post-regularización | Por actualización |
| **UC03** | UC11 | Datos de equino para genealogía | Por registro genealógico |
| **UC03** | UC14 | Equinos regularizados | Por búsqueda |
| **UC03** | UC15 | Perfiles de equinos regularizados | Por consulta |
| **UC03** | UC17 | Datos para Pasaporte de Vida | Por generación |
| **UC03** | UC18 | Estado vital Activo inicial | Por transición |
| **UC03** | UC20 | Datos para Legal Hold post-regularización | Por activación |

### 4.3. Dependencias Críticas de UC03

| Dependencia | UCs Afectados si Falla | Impacto | Mitigación |
|-------------|------------------------|---------|------------|
| **UMA-02 (Equino NN)** | UC03, UC04, UC05 | 🔴 Crítico | Fallback a UC01 (identidad directa) |
| **SENASA API** | UC03, UC04, UC17 | 🔴 Crítico | Circuit breaker + fallback local |
| **Stud Book API** | UC03, UC04, UC11 | 🟠 Alto | Circuit breaker + fallback local |
| **HOUSHI API** | UC03, UC20 | 🟠 Alto | Fail-Closed + manual review |
| **KIZUSHI DID Resolver** | UC03, UC17 | 🔴 Crítico | Buffer + retry + DLQ |
| **Alert Scheduler** | UC03 | 🟡 Medio | Async cancellation + retry |
| **PostgreSQL (ACID)** | UC03, UC04, UC05 | 🔴 Crítico | Rollback automático |
| **Optimistic Locking** | UC03 | 🟠 Alto | Retry + rate limiting |

---

## 5. Relaciones con Otros Motores de HAYATE

### 5.1. Matriz de Relaciones con Motores

| Motor | Relación con UC03 | Tipo | Criticidad | Frecuencia |
|-------|-------------------|------|------------|------------|
| **UMA** | Motor propietario | — | 🔴 Crítica | Por regularización |
| **KIZUSHI** | Audit trail + sellado PQC + DID Resolver | Dependiente | 🔴 Crítica | Por regularización |
| **HITO** | Validación de propietario | Dependiente | 🟠 Alta | Por regularización |
| **SHUGO** | Autenticación + autorización | Dependiente | 🔴 Crítica | Por request |
| **NOTIFY** | Cancelación de alertas + notificaciones | Dependiente | 🟠 Alta | Por regularización |
| **OMOTE** | Actualización de perfil público | Dependiente | 🟡 Media | Por regularización |
| **VITA** | Consulta de identidad post-regularización | Consumidor | 🟠 Alta | Por consulta |
| **RESCUE** | Consulta de identidad post-rescate | Consumidor | 🟡 Media | Por consulta |
| **KAIFUKU** | Consulta de identidad post-rehabilitación | Consumidor | 🟡 Media | Por consulta |
| **MATCH** | Consulta de identidad post-regularización | Consumidor | 🟠 Alta | Por adopción |
| **SHŪTEN** | Consulta de historial post-regularización | Consumidor | 🟡 Media | Por retiro |
| **MEMORIA** | Actualización de estado post-regularización | Consumidor | 🟠 Alta | Por fallecimiento |
| **TENPO** | Consulta de identidad post-regularización | Consumidor | 🟢 Baja | Por instalación |
| **HOUSHI** | Validación/resolución de Legal Hold | Dependiente | 🟠 Alta | Por denuncia |
| **TSUNAGU** | Integraciones regulatorias externas | Dependiente | 🔴 Crítica | Por validación |
| **KIDŌ** | No aplica (UC03 requiere online) | — | 🟢 Baja | — |
| **KIZUNA** | ReBAC + relaciones | Dependiente | 🟠 Alta | Por autorización |
| **VAL** | Consulta de identidad post-regularización | Consumidor | 🟢 Baja | Por competición |

### 5.2. Diagrama de Integración con Motores

```plantuml
@startuml UC03_Motor_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Integración del UC03 con Motores de HAYATE (疾風)

rectangle "🐎 UC03: Regularizar Identidad Provisional" as UC03

package "🔴 Dependencias Críticas" {
    rectangle "KIZUSHI\n(Audit + PQC + DID Resolver)" as KIZUSHI
    rectangle "SHUGO\n(IAM)" as SHUGO
    rectangle "TSUNAGU\n(Integraciones Regulatorias)" as TSUNAGU
}

package "🟠 Dependencias Altas" {
    rectangle "HITO\n(Propietario)" as HITO
    rectangle "NOTIFY\n(Alertas + Notificaciones)" as NOTIFY
    rectangle "HOUSHI\n(Legal Hold)" as HOUSHI
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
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

UC03 --> KIZUSHI : "Sellar eventos\n+ Publicar DID\n+ LTV Archive"
UC03 --> SHUGO : "AuthN + AuthZ"
UC03 --> TSUNAGU : "Integraciones\nregulatorias"
UC03 --> HITO : "Validar propietario"
UC03 --> NOTIFY : "Cancelar alertas\n+ Notificar"
UC03 --> HOUSHI : "Validar/resolver\nLegal Hold"
UC03 --> KIZUNA : "ReBAC checks"
UC03 --> OMOTE : "Actualizar perfil\npúblico"

VITA --> UC03 : "Consultar identidad"
MATCH --> UC03 : "Consultar identidad"
MEMORIA --> UC03 : "Actualizar estado"
RESCUE --> UC03 : "Consultar identidad"
KAIFUKU --> UC03 : "Consultar identidad"
SHUTEN --> UC03 : "Consultar historial"
TENPO --> UC03 : "Consultar identidad"
VAL --> UC03 : "Consultar identidad"

note right of UC03
  **UC con más dependencias regulatorias:**
  UC03 tiene 8 dependencias
  críticas/altas (vs 7 de UC02)
  por migración DID + Legal Hold
  + validación regulatoria
end note

note right of KIZUSHI
  **Triple rol:**
  - Audit trail (PQC + LTV)
  - DID Resolver (publicación)
  - WORM Storage
end note

note right of HOUSHI
  **Fail-Closed:**
  Si HOUSHI no responde,
  se bloquea la regularización
  (seguridad legal > disponibilidad)
end note

@enduml
```

### 5.3. Integraciones Específicas de UC03

| Motor | Integración Específica | Protocolo | SLA | Fallback |
|-------|------------------------|-----------|-----|----------|
| **KIZUSHI** | Sellado de eventos + DID Resolver + LTV Archive | gRPC + REST | < 500ms | Buffer + retry + DLQ |
| **TSUNAGU** | Validación SENASA + Stud Book + HOUSHI | REST API | < 2000ms | Circuit breaker + fallback |
| **SHUGO** | AuthN + AuthZ + ReBAC | OIDC + SCIM + GraphQL | < 50ms | Token cache |
| **HITO** | Validación de propietario | REST + GraphQL | < 100ms | Cache local (15 min TTL) |
| **NOTIFY** | Cancelación de 4 alertas + notificaciones | Kafka + HTTPS | < 500ms async | Best effort + retry |
| **HOUSHI** | Validación/resolución de Legal Hold | REST + ZKP | < 2000ms | Fail-Closed + manual review |
| **OMOTE** | Actualización de perfil público | REST API | < 500ms | Skip si falla |

---

## 6. Matriz de Dependencias Completas

### 6.1. Dependencias Directas

| Dependencia | Tipo | Criticidad | SLA | Fallback | Owner |
|-------------|------|------------|-----|----------|-------|
| **PostgreSQL** | Base de datos | 🔴 Crítica | 99.99% | Read replicas | DBA Lead |
| **Redis** | Cache | 🟠 Alta | 99.9% | DB queries | SRE Lead |
| **Kafka** | Event streaming | 🔴 Crítica | 99.99% | Buffer local | SRE Lead |
| **SHUGO IAM** | Autenticación + autorización | 🔴 Crítica | 99.99% | Token cache | Security Lead |
| **KIZUSHI** | Audit trail + DID Resolver + PQC | 🔴 Crítica | 99.99% | Buffer + retry | SRE Lead |
| **SENASA API** | Validación de microchip | 🔴 Crítica | 99.5% | Local validation + flag | Integration Lead |
| **Stud Book API** | Validación de UELN | 🟠 Alta | 99% | Local validation + flag | Integration Lead |
| **HOUSHI API** | Validación/resolución Legal Hold | 🟠 Alta | 99% | Fail-Closed + manual | Integration Lead |
| **HITO** | Validación de propietario | 🟠 Alta | 99.9% | Cache local | Integration Lead |
| **NOTIFY** | Cancelación de alertas + notificaciones | 🟠 Alta | 99.5% | Best effort + retry | Integration Lead |
| **OMOTE** | Actualización de perfil público | 🟡 Media | 99% | Skip si falla | Integration Lead |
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
| **HOUSHI Infrastructure** | Externo legal | 🟠 Alta | Sin resolución Legal Hold | Fail-Closed + manual |

### 6.3. Matriz de Impacto de Cambios

| Cambio en UC03 | UCs Afectados | Motores Afectados | Impacto |
|----------------|---------------|-------------------|---------|
| **Cambiar formato de DID definitivo** | UC04, UC11, UC14, UC15, UC17 | KIZUSHI, HITO, SHUGO, OMOTE | 🔴 Crítico |
| **Cambiar máquina de estados (NN→Activo)** | UC01, UC04, UC18, UC20 | Todos los motores | 🔴 Crítico |
| **Cambiar validación SENASA** | UC04, UC17 | TSUNAGU, SENASA | 🟠 Alto |
| **Cambiar validación Stud Book** | UC04, UC11, UC17 | TSUNAGU, Stud Book | 🟠 Alto |
| **Cambiar resolución de Legal Hold** | UC20 | HOUSHI, KIZUSHI | 🟠 Alto |
| **Cambiar cancelación de alertas** | UC02 (futuras) | NOTIFY | 🟡 Medio |
| **Cambiar Unit of Work** | UC04, UC05, UC11 | PostgreSQL, Redis | 🔴 Crítico |
| **Cambiar optimistic locking** | UC04, UC05, UC18 | PostgreSQL | 🟠 Alto |
| **Cambiar append-only tables** | UC17, UC20 | KIZUSHI, PostgreSQL | 🔴 Crítico |
| **Cambiar notificaciones regulatorias** | UC04, UC17 | NOTIFY, SENASA, Stud Book | 🟠 Alto |
| **Cambiar ZKP para Legal Hold** | UC20 | HOUSHI, KIZUSHI | 🟠 Alto |
| **Cambiar schema de regularizaciones** | UC04, UC05, UC14, UC15, UC17 | PostgreSQL | 🔴 Crítico |

---

## 7. Referencias Cruzadas con Documentos del EPIC 01

### 7.1. Documentos Maestros del EPIC 01

| # | Documento | Versión | Relación con UC03 |
|---|-----------|---------|-------------------|
| 00 | `00_README.md` | 1.0 | **Índice**: Visión y alcance del EPIC |
| 01 | `01_EPIC_Domain_Model.md` | 1.0 | **Modelo**: Entidades y VOs que UC03 migra/actualiza |
| 02 | `02_Equine_Lifecycle_State_Model.md` | 1.0 | **Estados**: Transición NN → Activo |
| 03 | `03_Business_Rules_Catalog.md` | 1.0 | **Reglas**: BR-UMA-001 a BR-UMA-018 |
| 04 | `04_Identifier_Standards.md` | 1.0 | **Identificadores**: DID definitivo, microchip, UELN |
| 05 | `05_Data_Dictionary.md` | 1.0 | **Datos**: Estructura de tablas de regularización |
| 06 | `06_API_Contract_OpenAPI.md` | 1.0 | **APIs**: POST /v1/equinos/nn/{id}/regularizar |
| 07 | `07_Domain_Events_Contract.md` | 1.0 | **Eventos**: EquinoRegularizado, DIDMigrado, etc. |
| 08 | `08_SHUGO_Authorization_Matrix.md` | 1.0 | **AuthZ**: Permisos uma:equino:regularize |
| 09 | `09_NFR_and_Performance_Targets.md` | 1.0 | **Performance**: SLAs y targets |
| 10 | `10_Privacy_Retention_LegalHold.md` | 1.0 | **Privacidad**: Legal Hold, retención, DID migration |
| 11 | `11_Import_Migration_Strategy.md` | 1.0 | **Migración**: Importación de NN legacy |
| 12 | `12_UX_Flows_and_Wireframes.md` | 1.0 | **UX**: Flujos de regularización |
| 13 | `13_Test_Strategy_and_Acceptance.md` | 1.0 | **Tests**: Estrategia de testing |
| 14 | `14_Traceability_Matrix.md` | 1.0 | **Trazabilidad**: Matriz completa |
| 15 | `15_ADR_Register.md` | 1.0 | **ADRs**: 98 ADRs del EPIC + 10 de UC03 |
| 16 | `16_Risk_Register_and_Assumptions.md` | 1.0 | **Riesgos**: 60+ riesgos del EPIC + 10 de UC03 |

### 7.2. Documentos Específicos del UC03

| # | Documento | Versión | Propósito |
|---|-----------|---------|-----------|
| 01 | `01_Requirements_Specification.md` | 1.0 | 90 RFs + 70 RNFs específicos de UC03 |
| 02 | `02_Use_Case_Diagram.md` | 1.0 | 11 actores + 20 UCs relacionados |
| 03 | `03_Activity_Diagram.md` | 1.0 | ~45 pasos + 12+ swimlanes |
| 04 | `04_Initial_Domain_Model.md` | 1.0 | 1 AR + 9 entidades + 12 VOs |
| 05 | `05_State_Machine_Diagram.md` | 1.0 | 17 estados + 38 transiciones |
| 06 | `06_Robustness_Diagram.md` | 1.0 | 12 boundaries + 20 controls + 9 entities |
| 07 | `07_Sequence_Diagram.md` | 1.0 | 124+ mensajes + 25 fragmentos |
| 08 | `08_Final_Class_Design.md` | 1.0 | 73 clases + Unit of Work + regulatory |
| 09 | `09_Modern_Artifacts.md` | 1.0 | C4 + Event Storming + 3 User Journeys |
| 10 | `10_UC_Specific_Data_Model.md` | 1.0 | 9 tablas PostgreSQL + append-only |
| 11 | `11_UC_Specific_Security_Threats.md` | 1.0 | 28 amenazas STRIDE + 7 LINDDUN |
| 12 | `12_UC_Specific_Performance_Benchmarks.md` | 1.0 | Benchmarks completos + regulatory |
| 13 | **`13_EPIC_Context_and_Cross_References.md`** | **1.0** | **Este documento** |
| 14 | `14_Acceptance_Criteria_BDD.md` | 1.0 | 75+ escenarios BDD específicos de UC03 |

---

## 8. Referencias Cruzadas con Documentos de 00_Global

### 8.1. Categoría A: Fundacionales

| Documento | Relación con UC03 |
|-----------|-------------------|
| `Product_Vision.md` | Visión estratégica que UC03 implementa (puente NN→Activo) |
| `Domain_Analysis.md` | Análisis de dominio que define entidades de regularización |
| `Stakeholder_Map.md` | Actores: coordinadores, veterinarios, propietarios, SENASA |
| `Glossary.md` | Términos específicos: DID definitivo, Legal Hold, regularización |
| `Business_Model_Canvas.md` | Modelo de negocio que UC03 habilita |

### 8.2. Categoría B: Arquitectura

| Documento | Relación con UC03 |
|-----------|-------------------|
| `System_Architecture_Overview.md` | Arquitectura general del sistema |
| `UMA_Engine_Architecture.md` | Arquitectura específica del motor UMA |
| **`Regulatory_Services_Architecture.md`** | **Crítico para UC03**: SENASA, Stud Book, HOUSHI |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura del motor de audit trail + DID Resolver |
| `HITO_Engine_Architecture.md` | Arquitectura del motor de actores (propietarios) |
| `SHUGO_Engine_Architecture.md` | Arquitectura del motor IAM |
| `HOUSHI_Engine_Architecture.md` | **Crítico para UC03**: Legal Hold resolution |
| `NOTIFY_Engine_Architecture.md` | Arquitectura de cancelación de alertas |
| `OMOTE_Engine_Architecture.md` | Arquitectura de actualización de perfil público |

### 8.3. Categoría C: Seguridad y Datos

| Documento | Relación con UC03 |
|-----------|-------------------|
| `Security_Threat_Model.md` | Modelo de amenazas global |
| `Compliance_Framework.md` | **Crítico para UC03**: Ley 14.346, SENASA, GDPR |
| `Data_Strategy.md` | Estrategia global de datos |
| `HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración con SHUGO |
| `Privacy_Framework.md` | **Crítico para UC03**: marco de privacidad (DID migration, Legal Hold) |
| `Cryptographic_Standards.md` | **Crítico para UC03**: PQC, LTV, ZKP, DID |

### 8.4. Categoría D: Operaciones

| Documento | Relación con UC03 |
|-----------|-------------------|
| `Integration_Guide.md` | Guía de integración con sistemas regulatorios |
| `Disaster_Recovery_Plan.md` | Plan de recuperación ante desastres |
| `Crisis_Management_Protocol.md` | Protocolo de gestión de crisis |
| `FinOps_and_Cloud_Cost_Model.md` | Modelo de costos cloud |
| `Migration_Strategy.md` | Estrategia de migración global |
| `Monitoring_and_Observability.md` | Monitoreo y observabilidad |

### 8.5. Categoría E: Calidad y Diseño

| Documento | Relación con UC03 |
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

| Documento | Relación con UC03 |
|-----------|-------------------|
| `Business_Model_Canvas.md` | Modelo de negocio |
| `Ethical_Framework.md` | **Crítico para UC03**: marco ético (bienestar animal, Legal Hold) |
| `Impact_Metrics_Framework.md` | Métricas de impacto |
| `SROI_Methodology.md` | Metodología SROI |

### 8.7. Categoría G: Gobierno Documental

| Documento | Relación con UC03 |
|-----------|-------------------|
| `01_Documentation_Standards.md` | Estándares de documentación |
| `02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| `03_Motor_Registry.md` | Registro de motores |
| `04_Master_UC_Registry.md` | Registro de UCs |
| `05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| `06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |
| `07_Documentation_Definition_of_Done.md` | DoD de documentación |
| `08_MVP_Roadmap_and_Release_Plan.md` | Roadmap MVP |
| `09_Cryptographic_Standards.md` | **Crítico para UC03**: estándares criptográficos (PQC, ZKP, DID) |
| `10_AI_Ethics_Standards.md` | Estándares de ética en IA |
| `11_Privacy_Retention_and_Consent_Framework.md` | **Crítico para UC03**: framework de privacidad |

---

## 9. Referencias Cruzadas con Estándares Externos

### 9.1. Estándares Técnicos

| Estándar | Organización | URL | Aplicación en UC03 |
|----------|--------------|-----|-------------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | **Crítico**: Migración DID provisional → definitivo |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida post-regularización |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | **Crítico**: Formato de microchip |
| **UELN** | WAHO | https://www.waho.org/ | **Crítico**: Formato de número de vida universal |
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

| Estándar | Organización | URL | Aplicación en UC03 |
|----------|--------------|-----|-------------------|
| **NIST PQC (FIPS 203, 204, 205)** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **ISO 27002** | ISO | https://www.iso.org/standard/27002 | Controles de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | **Crítico**: Privacy by design (DID migration) |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Vulnerabilidades web |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |

### 9.3. Estándares de Calidad

| Estándar | Organización | URL | Aplicación en UC03 |
|----------|--------------|-----|-------------------|
| **ISO 25010** | ISO | https://www.iso.org/standard/35733.html | Calidad de software |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **C4 Model** | Simon Brown | https://c4model.com/ | Arquitectura |

### 9.4. Estándares Regulatorios Específicos de UC03

| Estándar | Organización | URL | Aplicación en UC03 |
|----------|--------------|-----|-------------------|
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | **Crítico**: Bienestar animal, regularización 90 días |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | **Crítico**: Identificación equina, microchip |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres post-regularización |
| **Stud Book Standards** | Varios | — | **Crítico**: Registros genealógicos, UELN |
| **ISO 11784** | ISO | https://www.iso.org/standard/16416.html | **Crítico**: Microchips de animales |
| **ISO 11785** | ISO | https://www.iso.org/standard/16417.html | **Crítico**: Lectores de microchips |
| **W3C DID Resolution** | W3C | https://w3c-ccg.github.io/did-resolution/ | Resolución de DID definitivo |

### 9.5. Estándares de Criptografía y ZKP

| Estándar | Organización | URL | Aplicación en UC03 |
|----------|--------------|-----|-------------------|
| **zk-STARKs** | StarkWare | https://starkware.co/ | ZKP para anonimato de denunciantes |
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
| **HOUSHI** | Validación/resolución de Legal Hold + ZKP | REST API + ZKP | OAuth 2.0 + mTLS | 99% | Fail-Closed + manual review |
| **FEI** | Consulta de competiciones post-regularización | REST API | API Key | 99% | Optional feature |
| **Laboratorios DNA** | Certificados de parentesco post-regularización | REST API + File upload | API Key | 95% | Manual entry |
| **Aseguradoras** | Validación de pólizas post-regularización | REST API | OAuth 2.0 | 99% | Manual verification |
| **Veterinarias** | Historias clínicas post-regularización | FHIR API | OAuth 2.0 + mTLS | 99.5% | Manual entry |
| **TSA Provider** | Timestamps RFC 3161 | REST API | API Key + mTLS | 99.99% | Backup TSA |
| **KMS (AWS/HSM)** | Key management | REST API | IAM Roles | 99.99% | On-prem HSM |
| **DID Resolver (KIZUSHI)** | Publicación de DID definitivo | gRPC + REST | mTLS + JWT | 99.99% | Buffer + retry |

### 10.2. Diagrama de Integración

```plantuml
@startuml UC03_External_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Integración con Sistemas Externos — UC03 (疾風)

rectangle "🐎 HAYATE UMA (UC03)" as UMA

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

UM --> SENASA : "Validar microchip\n+ Notificar regularización"
UM --> StudBooks : "Validar UELN\n+ Notificar regularización"
UM --> HOUSHI : "Validar/resolver\nLegal Hold + ZKP"
UM --> FEI : "Consultar competiciones"
UM --> DNALabs : "Certificados DNA"
UM --> Insurance : "Validar pólizas"
UM --> Vets : "Historias clínicas"
UM --> Clinics : "Consultas especializadas"
UM --> TSA : "Timestamps RFC 3161"
UM --> KMS : "Key management"
UM --> DIDRes : "Publicar DID definitivo"

note right of SENASA
  **Criticidad:** 🔴 Crítica
  **SLA:** 99.5%
  **Fallback:** Local + flag
  **Regulatory:** Ley 14.346
end note

note right of HOUSHI
  **Criticidad:** 🟠 Alta
  **SLA:** 99%
  **Fallback:** Fail-Closed
  **Regulatory:** Ley 14.346 Art. 5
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
| **DID Resolver** | `DID_Resolver_Integration_Contract.md` | 1.0 | 2026-12-16 | Crypto Lead |
| **TSA Provider** | `TSA_Integration_Contract.md` | 1.0 | 2026-12-16 | Crypto Lead |
| **Veterinarias** | `FHIR_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead |
| **Laboratorios DNA** | `DNA_Lab_Integration_Contract.md` | 1.0 | 2026-12-16 | Integration Lead |

---

## 11. Glosario de Términos Específicos

### 11.1. Términos de Dominio Ecuestre

| Término | Definición | Ejemplo |
|---------|-----------|---------|
| **Regularización** | Proceso de convertir equino NN en identificado | "Regularizar NN-2026-00142 a Activo" |
| **DID Provisional** | Identificador descentralizado temporal con prefijo "nn" | `did:hayate:nn:550e8400-...` |
| **DID Definitivo** | Identificador descentralizado final sin prefijo | `did:hayate:550e8400-...` |
| **Migración de DID** | Proceso de cambiar DID provisional a definitivo | "Migrar did:hayate:nn:X a did:hayate:X" |
| **Transición de Estado** | Cambio de estado vital (NN → Activo) | "Transicionar de NN a Activo" |
| **Unit of Work** | Transacción ACID que agrupa múltiples operaciones | "Unit of Work de regularización" |
| **Append-Only Table** | Tabla inmutable que solo permite INSERT | `historial_estados`, `did_migracion` |
| **Optimistic Locking** | Mecanismo de control de concurrencia con versión | "Campo version en equinos" |
| **Legal Hold** | Retención legal de datos por denuncia | "Legal Hold activo en equino NN" |
| **Resolución de Legal Hold** | Desactivación de Legal Hold tras archivar denuncia | "Resolver Legal Hold con HOUSHI" |
| **Fail-Closed** | Política de seguridad que bloquea ante fallo | "HOUSHI fail-closed para Legal Hold" |
| **Fail-Open con Flag** | Política que permite continuar marcando pendiente | "SENASA fail-open con flag pending_verification" |
| **Circuit Breaker** | Patrón de resiliencia para APIs externas | "Circuit breaker para SENASA API" |
| **ZKP (Zero-Knowledge Proof)** | Prueba criptográfica sin revelar información | "ZKP para anonimato de denunciante" |
| **zk-STARKs** | Tipo de ZKP sin trusted setup | "zk-STARKs para Legal Hold" |
| **PQC (Post-Quantum Cryptography)** | Criptografía resistente a computación cuántica | "ML-DSA-65 para firmas" |
| **LTV (Long-Term Validation)** | Validación a largo plazo de firmas | "LTV Archive para eventos" |
| **WORM (Write Once Read Many)** | Storage inmutable | "S3 WORM para LTV Archives" |
| **DID Resolver** | Servicio que resuelve DID a DID Document | "KIZUSHI DID Resolver" |
| **DID Document** | Documento W3C que describe un DID | "Publicar DID Document en resolver" |
| **Pasaporte de Vida** | Verifiable Credential consolidado | "Generar Pasaporte de Vida post-regularización" |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria | "Validar microchip con SENASA" |
| **Stud Book** | Registro genealógico oficial de una raza | "Validar UELN con Stud Book" |
| **HOUSHI** | Motor de gestión de denuncias y Legal Hold | "Validar denuncia con HOUSHI" |
| **UELN** | Universal Equine Life Number | "ARG001234567890" |
| **Microchip ISO 11784/11785** | Identificador físico de animal | "032123456789012" |
| **Checksum Luhn** | Algoritmo de validación de números | "Validar microchip con Luhn" |
| **Coeficiente de Consanguinidad** | Medida de parentesco genético | "0.0625 (primo hermano)" |

### 11.2. Términos Técnicos

| Término | Definición | Aplicación en UC03 |
|---------|-----------|-------------------|
| **Aggregate Root** | Entidad principal que controla transacciones | Equino (con migración) |
| **Value Object** | Objeto inmutable sin identidad propia | DIDProvisional, DIDDefinitivo, TransicionEstado |
| **Domain Event** | Evento que representa un cambio de estado | EquinoRegularizado, DIDMigrado |
| **Unit of Work** | Patrón para agrupar operaciones atómicas | RegularizationCoordinator |
| **Optimistic Locking** | Control de concurrencia sin bloqueos | Campo `version` en Equino |
| **Append-Only** | Tabla inmutable (solo INSERT) | `historial_estados`, `did_migracion` |
| **Circuit Breaker** | Patrón de resiliencia | SENASA, Stud Book, HOUSHI |
| **Fallback Graceful** | Continuar con funcionalidad reducida | Validación local + flag |
| **Fail-Closed** | Bloquear ante fallo | Legal Hold validation |
| **Fail-Open** | Permitir ante fallo (con flag) | Regulatory validation |
| **Idempotency Key** | Clave para prevenir duplicados | POST /v1/equinos/nn/{id}/regularizar |
| **Rate Limiting** | Límite de requests por tiempo | API Gateway |
| **Soft Delete** | Eliminación lógica (no física) | Columna deleted_at |
| **RLS** | Row Level Security | PostgreSQL multi-tenant |
| **CTE** | Common Table Expression | Query optimization |
| **GIN Index** | Generalized Inverted Index | JSONB queries |
| **B-Tree Index** | Balanced Tree Index | Primary keys, foreign keys |
| **mTLS** | Mutual TLS | Integraciones regulatorias |
| **ZKP** | Zero-Knowledge Proof | Anonimato de denunciantes |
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
| **Regularization Rate** | % de NN regularizados en 90 días | Target: 90% |
| **DID Migration Success Rate** | % de migraciones exitosas | Target: 99.9% |
| **Regulatory Validation Rate** | % de validaciones regulatorias exitosas | Target: 95% |
| **Legal Hold Resolution Rate** | % de Legal Holds resueltos | Target: 100% |
| **Alert Cancellation Rate** | % de alertas canceladas post-regularización | Target: 100% |
| **Unit of Work Success Rate** | % de transacciones ACID exitosas | Target: 99.99% |
| **Append-Only Integrity Rate** | % de tablas append-only sin modificaciones | Target: 100% |
| **Optimistic Locking Conflict Rate** | % de conflictos de version | Target: < 1% |
| **ZKP Verification Rate** | % de ZKP proofs válidos | Target: 100% |

---

## 12. ADRs de Contexto e Integración

### 12.1. ADR-CTX-UC03-001: UC03 como UC Puente entre NN e Identificado

- **Estado**: ✅ Accepted
- **Contexto:** UC03 es el único UC que conecta el flujo de equinos NN (UC02) con el flujo de equinos identificados (UC01 y posteriores).
- **Decisión:** Modelar UC03 como UC puente con dependencias críticas tanto de UC02 (predecesor) como de UC01 (complementario).
- **Consecuencias:**
  - ✅ Cobertura completa del ciclo de vida de identidad
  - ✅ Validación temprana de arquitectura de migración
  - ✅ Riesgo mitigado de dependencias circulares
  - ⚠️ Mayor complejidad de Sprint 3-4
  - ⚠️ Requiere coordinación estrecha entre equipos de UC02 y UC01
  - ⚠️ Presión sobre equipo de UC03

### 12.2. ADR-CTX-UC03-002: Migración de DID como Operación Atómica

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID provisional a definitivo debe ser atómica con la actualización de estado vital para mantener consistencia.
- **Decisión:** Implementar migración de DID y actualización de estado vital en la misma transacción ACID (Unit of Work).
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 12.3. ADR-CTX-UC03-003: Validación Regulatoria Obligatoria con Fallback Graceful

- **Estado**: ✅ Accepted
- **Contexto:** SENASA y Stud Book son validaciones regulatorias obligatorias, pero las APIs externas pueden fallar.
- **Decisión:** Hacer validaciones obligatorias con fallback graceful: si la API falla, continuar con validación local + flag para verificación posterior.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Regularización no bloqueada
  - ⚠️ Posible regularización sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 12.4. ADR-CTX-UC03-004: Legal Hold con Fail-Closed

- **Estado**: ✅ Accepted
- **Contexto:** El Legal Hold debe resolverse antes de regularizar; si HOUSHI no responde, no se puede permitir la regularización (riesgo legal).
- **Decisión:** Implementar política Fail-Closed para Legal Hold: si HOUSHI falla, bloquear la regularización.
- **Consecuencias:**
  - ✅ Protección legal máxima
  - ✅ Cumplimiento de Ley 14.346 Art. 5
  - ✅ Prevención de regularizaciones ilegales
  - ⚠️ Posible bloqueo de regularizaciones legítimas
  - ⚠️ Requiere proceso manual de resolución
  - ⚠️ Necesita SLA de resolución manual

### 12.5. ADR-CTX-UC03-005: Append-Only Tables para Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** El historial de estados, migraciones de DID y regularizaciones deben ser inmutables para compliance.
- **Decisión:** Implementar tablas append-only con triggers que prevengan UPDATE y DELETE en `historial_estados`, `did_migracion`, `regularizaciones`.
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada a nivel de BD
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Prevención de modificaciones maliciosas
  - ⚠️ Imposibilidad de corregir errores de datos
  - ⚠️ Requiere proceso formal de enmiendas
  - ⚠️ Necesita documentación clara de inmutabilidad

### 12.6. ADR-CTX-UC03-006: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar regularizar el mismo equino simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en `equinos`.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per equino

### 12.7. ADR-CTX-UC03-007: ZKP para Anonimato de Denunciante en Legal Hold

- **Estado**: ✅ Accepted
- **Contexto:** La identidad de denunciantes debe protegerse criptográficamente durante la resolución de Legal Hold.
- **Decisión:** Implementar ZKP (zk-STARKs) para la verificación de denuncias archivadas, con fallback a anonimización manual.
- **Consecuencias:**
  - ✅ Privacidad máxima de denunciantes
  - ✅ Cumplimiento de Ley 14.346 (protección de denunciantes)
  - ✅ Resiliencia ante fallos de ZKP
  - ⚠️ Complejidad de mantener dos sistemas
  - ⚠️ Proceso manual puede ser más lento
  - ⚠️ Requiere entrenamiento de equipo legal

### 12.8. ADR-CTX-UC03-008: Notificación Automática a SENASA y Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** La regularización de un equino NN debe notificarse a los organismos oficiales para mantener registros actualizados.
- **Decisión:** Notificar automáticamente a SENASA (si hay microchip) y Stud Book (si hay UELN) como parte del flujo de regularización, con retry y DLQ si fallan.
- **Consecuencias:**
  - ✅ Registros oficiales actualizados
  - ✅ Cumplimiento regulatorio
  - ✅ Trazabilidad completa
  - ⚠️ Dependencia de APIs externas
  - ⚠️ Posibles delays si APIs están lentas
  - ⚠️ Requiere circuit breakers y fallbacks

### 12.9. ADR-CTX-UC03-009: Preservación de DID Provisional en Historial

- **Estado**: ✅ Accepted
- **Contexto:** El DID provisional debe preservarse en el historial de transiciones para trazabilidad completa, incluso después de la migración a DID definitivo.
- **Decisión:** Almacenar el DID provisional en el campo `did_provisional_anterior` del historial de transiciones, y mantener referencia en el DID Document definitivo.
- **Consecuencias:**
  - ✅ Trazabilidad completa de identidad
  - ✅ Compatibilidad con sistemas que consultan DID provisional
  - ✅ Audit trail inmutable
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere documentación clara de migración

### 12.10. ADR-CTX-UC03-010: Cancelación Automática de Alertas como Parte de la Transacción

- **Estado**: ✅ Accepted
- **Contexto:** Las alertas de regularización deben cancelarse automáticamente cuando el equino se regulariza.
- **Decisión:** Incluir cancelación de alertas como parte de la transacción ACID de regularización, con notificación a stakeholders.
- **Consecuencias:**
  - ✅ No se envían alertas innecesarias
  - ✅ Limpieza automática del sistema
  - ✅ Consistencia con estado del equino
  - ⚠️ Requiere integración con Alert Scheduler
  - ⚠️ Posible fallo si Alert Scheduler está caído
  - ⚠️ Necesita logging de cancelación

---

## 13. Riesgos de Integración y Contexto

### 13.1. Matriz de Riesgos de Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-INT-UC03-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-INT-UC03-002** | Stud Book no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-INT-UC03-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-INT-UC03-004** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-INT-UC03-005** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-INT-UC03-006** | HOUSHI API no disponible | 3 | 5 | 15 | Fail-Closed + manual review + SLA | Integration Lead + Legal |
| **RISK-INT-UC03-007** | DID Resolver tiene latency alta | 3 | 4 | 12 | Caching + async publication | Crypto Lead |
| **RISK-INT-UC03-008** | TSA Provider no disponible | 2 | 5 | 10 | Backup TSA + caching | Crypto Lead |
| **RISK-INT-UC03-009** | ZKP library tiene bugs | 2 | 5 | 10 | External audit + fallback manual | Crypto Lead |
| **RISK-INT-UC03-010** | PostgreSQL RLS tiene bug de seguridad | 1 | 5 | 5 | Testing exhaustivo + audit | Security Lead |
| **RISK-INT-UC03-011** | Kafka pierde eventos bajo carga | 2 | 4 | 8 | At-least-once + idempotency | SRE Lead |
| **RISK-INT-UC03-012** | Redis cache se satura | 3 | 3 | 9 | Eviction policy + monitoring | SRE Lead |

### 13.2. Riesgos de Contexto

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC03-001** | UC03 se atrasa y bloquea UCs posteriores | 3 | 5 | 15 | Parallel development + mock interfaces | Product Owner |
| **RISK-CTX-UC03-002** | Requisitos regulatorios cambian frecuentemente | 4 | 3 | 12 | Change control board + impact analysis | Legal Counsel |
| **RISK-CTX-UC03-003** | Equipo no tiene expertise en ZKP | 3 | 5 | 15 | Hiring + training + external audit | CTO |
| **RISK-CTX-UC03-004** | Equipo no tiene expertise en Unit of Work | 2 | 4 | 8 | Training + pair programming | Tech Lead |
| **RISK-CTX-UC03-005** | Stakeholders no entienden DID migration | 4 | 3 | 12 | Education + demos + documentation | Product Owner |
| **RISK-CTX-UC03-006** | SENASA no acepta DID definitivo como identidad válida | 3 | 4 | 12 | Dual identity (DID + código caso) | Partnerships Lead |
| **RISK-CTX-UC03-007** | Ley 14.346 cambia requisitos de regularización | 2 | 5 | 10 | Legal monitoring + flexible deadline config | Legal Counsel |
| **RISK-CTX-UC03-008** | Denunciantes no confían en ZKP para anonimato | 3 | 4 | 12 | Education + fallback manual + legal guarantees | Legal Counsel + Product Owner |
| **RISK-CTX-UC03-009** | Stud Books no tienen API estandarizada | 3 | 3 | 9 | Adapter pattern + manual entry fallback | Integration Lead |
| **RISK-CTX-UC03-010** | HOUSHI no tiene API para Legal Hold | 2 | 5 | 10 | Manual process + SLA de resolución | Legal Counsel + Integration Lead |

---

## 14. Roadmap de Evolución del Contexto

### 14.1. Fases de Evolución

| Fase | Período | Cambios de Contexto | Impacto en UC03 |
|------|---------|---------------------|-----------------|
| **Fase 1: Fundación** | Meses 1-4 | UC01 + UC02 + UC03 completos + 9 UCs críticos MVP | UC03 estable |
| **Fase 2: Core** | Meses 5-9 | 7 UCs Fase 2 + integraciones regulatorias completas | UC03 extendido |
| **Fase 3: Expansión** | Meses 10-14 | 1 UC Fase 3 + multi-región | UC03 escalado |
| **Fase 4: Escala** | Meses 15-18 | AI Platform + marketplace | UC03 optimizado |
| **Fase 5: Madurez** | Meses 19-24 | ISO 27001 + SOC 2 + B-Corp | UC03 certificado |

### 14.2. Evolución de Integraciones Regulatorias

| Integración | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|-------------|--------|--------|--------|--------|--------|
| **SENASA** | API v1 + fallback | API v2 + webhook | API v3 + real-time | API v4 + AI validation | Certified |
| **Stud Books** | API v1 + fallback | API v2 + bulk | API v3 + real-time | API v4 + AI validation | Certified |
| **FEI** | No | Manual | API v1 | API v2 + real-time | Certified |
| **HOUSHI** | Manual + ZKP | API v1 + ZKP | API v2 + real-time | API v3 + AI | Certified |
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
| **ZKP** | zk-STARKs | zk-STARKs v2 | zk-SNARKs | Quantum-safe | Certified |
| **DID Resolver** | KIZUSHI | Multi-resolver | Universal | Decentralized | Certified |

### 14.4. Evolución de Particularidades de UC03

| Particularidad | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|----------------|--------|--------|--------|--------|--------|
| **Migración DID** | Básica | Stable | Multi-format | Universal | Certified |
| **Transición estado** | NN→Activo | Multi-state | AI-predicted | Automated | Certified |
| **Validación regulatoria** | SENASA + Stud Book | Multi-country | AI validation | Predictive | Certified |
| **Legal Hold resolution** | Manual + ZKP | Automated ZKP | AI resolution | Predictive | Certified |
| **Alert cancellation** | 4 alerts | Smart alerts | AI alerts | Predictive | Certified |
| **Unit of Work** | 6 ops | 8 ops | 10 ops | 12 ops | Certified |
| **Append-only tables** | 3 tables | 5 tables | 7 tables | 10 tables | Certified |
| **Optimistic locking** | Basic | Advanced | AI-based | Predictive | Certified |
| **Notificaciones regulatorias** | SENASA + Stud Book | Multi-country | AI-based | Predictive | Certified |
| **ZKP proofs** | Basic | Advanced | AI-based | Quantum-safe | Certified |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Secciones Relevantes |
|-----------|---------------------|
| `00_README.md` | Visión, alcance, principios |
| `01_EPIC_Domain_Model.md` | Entidades, VOs, invariantes |
| `02_Equine_Lifecycle_State_Model.md` | Estados, transiciones |
| `03_Business_Rules_Catalog.md` | Reglas de negocio |
| `04_Identifier_Standards.md` | DID definitivo, microchip, UELN |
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
| `Regulatory_Services_Architecture.md` | **Crítico**: SENASA, Stud Book, HOUSHI |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura de KIZUSHI + DID Resolver |
| `HITO_Engine_Architecture.md` | Arquitectura de HITO |
| `SHUGO_Engine_Architecture.md` | Arquitectura de SHUGO |
| `HOUSHI_Engine_Architecture.md` | **Crítico**: Legal Hold resolution |
| `NOTIFY_Engine_Architecture.md` | Arquitectura de cancelación de alertas |
| `OMOTE_Engine_Architecture.md` | Arquitectura de perfil público |
| `Security_Threat_Model.md` | Modelo de amenazas |
| `Compliance_Framework.md` | **Crítico**: Ley 14.346, SENASA |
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
| `09_Cryptographic_Standards.md` | **Crítico**: PQC, ZKP, DID |
| `10_AI_Ethics_Standards.md` | Estándares de ética IA |
| `11_Privacy_Retention_and_Consent_Framework.md` | **Crítico**: Framework de privacidad |

### 15.3. Otros UCs del EPIC 01

| UC | Relación con UC03 |
|----|-------------------|
| **UMA-01** | Complementario (identidad desde inicio) |
| **UMA-02** | Predecesor (crea equino NN) |
| **UMA-04** | Consecuente (gestión de identificadores post-regularización) |
| **UMA-05** | Consecuente (detección de duplicados post-regularización) |
| **UMA-06** | Relacionado (registro de nacimientos) |
| **UMA-07** | Relacionado (importación masiva de NN legacy) |
| **UMA-08** | Consecuente (actualización de reseña gráfica) |
| **UMA-09** | Consecuente (gestión de nombres y alias) |
| **UMA-10** | Consecuente (actualización de atributos post-regularización) |
| **UMA-11** | Consecuente (gestión de genealogía post-regularización) |
| **UMA-12** | Consecuente (gestión de multimedia post-regularización) |
| **UMA-13** | Consecuente (gestión de documentos de propiedad) |
| **UMA-14** | Consecuente (búsqueda de equinos regularizados) |
| **UMA-15** | Consecuente (consulta de perfil integral post-regularización) |
| **UMA-16** | Consecuente (visibilidad y privacidad post-regularización) |
| **UMA-17** | Consecuente (generación de Pasaporte de Vida post-regularización) |
| **UMA-18** | Consecuente (transiciones de estado vital post-regularización) |
| **UMA-19** | Consecuente (archivado y restauración post-regularización) |
| **UMA-20** | Consecuente (retención y Legal Hold post-regularización) |

### 15.4. Otros Motores

| Motor | Relación con UC03 |
|-------|-------------------|
| **UMA** | Motor propietario |
| **KIZUSHI** | Audit trail + sellado PQC + DID Resolver |
| **HITO** | Validación de propietario |
| **SHUGO** | Autenticación + autorización |
| **NOTIFY** | Cancelación de alertas + notificaciones |
| **OMOTE** | Actualización de perfil público |
| **VITA** | Consulta de identidad post-regularización |
| **RESCUE** | Consulta de identidad post-rescate |
| **KAIFUKU** | Consulta de identidad post-rehabilitación |
| **MATCH** | Consulta de identidad post-regularización |
| **SHŪTEN** | Consulta de historial post-regularización |
| **MEMORIA** | Actualización de estado post-regularización |
| **TENPO** | Consulta de identidad post-regularización |
| **HOUSHI** | **Crítico**: Validación/resolución de Legal Hold |
| **TSUNAGU** | **Crítico**: Integraciones regulatorias externas |
| **KIDŌ** | No aplica (UC03 requiere online) |
| **KIZUNA** | ReBAC + relaciones |
| **VAL** | Consulta de identidad post-regularización |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del documento de contexto y referencias cruzadas con contexto del EPIC 01, posición del UC03, relaciones con 19 UCs, relaciones con 17+2 motores, matriz de dependencias, referencias cruzadas con 17 documentos del EPIC, 61 documentos de 00_Global, 20+ estándares externos, mapa de integración con 10+ sistemas externos regulatorios, glosario de 60+ términos, 10 ADRs de contexto, 22 riesgos (12 integración + 10 contexto), roadmap de evolución y referencias cruzadas completas |

---

## 17. Anexos

- **Anexo A:** Mapa Completo de Dependencias (JSON)
- **Anexo B:** Glosario Completo de Términos (PDF)
- **Anexo C:** Lista de Contactos de Integración Regulatoria (CSV)
- **Anexo D:** Contratos de Integración con Sistemas Regulatorios
- **Anexo E:** Matriz de RACI para UC03
- **Anexo F:** Lista de Stakeholders del UC03
- **Anexo G:** Calendario de Reviews y Aprobaciones Regulatorias
- **Anexo H:** Lista de Decisiones Pendientes
- **Anexo I:** Lista de Riesgos Abiertos
- **Anexo J:** Lista de Supuestos Validados
- **Anexo K:** Lista de Dependencias Críticas Regulatorias
- **Anexo L:** Lista de Integraciones Regulatorias Planificadas
- **Anexo M:** Lista de Estándares Regulatorios Aplicables
- **Anexo N:** Lista de Regulaciones Aplicables (Ley 14.346, SENASA, GDPR)
- **Anexo O:** Lista de Certificaciones Requeridas
- **Anexo P:** Regulatory Services Architecture Documentation
- **Anexo Q:** DID Migration Algorithm Specification
- **Anexo R:** ZKP Implementation Guide (zk-STARKs)
- **Anexo S:** Unit of Work Pattern Documentation
- **Anexo T:** Append-Only Table Design Guide
- **Anexo U:** Optimistic Locking Strategy Document
- **Anexo V:** Circuit Breaker Configuration Guide
- **Anexo W:** Fail-Closed vs Fail-Open Policy Document
- **Anexo X:** Ley 14.346 Compliance Checklist
- **Anexo Y:** SENASA Res. 211/2019 Compliance Checklist
- **Anexo Z:** GDPR Art. 25 Compliance Checklist
- **Anexo AA:** W3C DID Core Compliance Checklist
- **Anexo BB:** ISO 11784/11785 Compliance Checklist
- **Anexo CC:** UELN Standard Compliance Checklist
- **Anexo DD:** SOC 2 Type II Compliance Checklist
- **Anexo EE:** ISO 27001 Compliance Checklist

---

<div align="center">
<i>馬 — "Caballo" — El contexto completo como mapa de navegación del UC UMA-03 en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🗺️ Este documento contiene el contexto del EPIC y referencias cruzadas del UC UMA-03. Acceso obligatorio para Architects, Product Owners, Tech Leads, Integration Specialists, Legal Counsel, Compliance Officers, DPOs y nuevos desarrolladores.</i>
</div>