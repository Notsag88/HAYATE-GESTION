# 13_EPIC_Context_and_Cross_References — Contexto del EPIC y Referencias Cruzadas del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contexto y Referencias Cruzadas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Architects, Product Owners, Tech Leads, Integration Specialists, Mobile Leads, Security Engineers, DPOs y auditores de trazabilidad  
> **Estándar de Referencia:** ISO/IEC/IEEE 29148 (Requirements Engineering), C4 Model, TOGAF, OWASP MASVS  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Contexto del EPIC 01 dentro de HAYATE](#2-contexto-del-epic-01-dentro-de-hayate)
- [3. Posición del UC02 dentro del EPIC 01](#3-posición-del-uc02-dentro-del-epic-01)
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

Este **EPIC Context and Cross References** documento establece el **contexto completo** del caso de uso **UMA-02: Registrar Equino No Identificado (NN)** dentro del ecosistema HAYATE. Proporciona un **mapa de navegación exhaustivo** que conecta este UC con:

- Los otros 19 UCs del EPIC 01
- Los 16 documentos maestros del EPIC 01
- Los 61 documentos de `00_Global`
- Los 17 motores de dominio + 2 transversales
- Los sistemas externos (SENASA, FEI, Stud Books, HOUSHI, RESCUE)
- Los estándares regulatorios y técnicos específicos de UC02 (GDPR Art. 25, Ley 14.346, OWASP MASVS, SQLCipher, CRDTs)

### 1.2. Propósito

1. **Proporcionar contexto** completo del UC02 dentro de HAYATE
2. **Mapear dependencias** con otros UCs, motores y sistemas
3. **Facilitar navegación** entre documentos relacionados
4. **Identificar impactos** de cambios en UC02 sobre el ecosistema
5. **Servir como punto de entrada** para onboarding de nuevos desarrolladores
6. **Documentar decisiones** de contexto e integración (ADRs)
7. **Gestionar riesgos** de integración y dependencia
8. **Establecer trazabilidad** completa end-to-end
9. **Documentar particularidades** de UC02 (offline-first, EXIF, location, ZKP, Legal Hold)
10. **Alinear equipos** móviles, backend, security y privacy

### 1.3. Alcance

Este documento cubre:

- ✅ **Contexto del EPIC 01** dentro de la arquitectura de HAYATE
- ✅ **Posición del UC02** dentro del EPIC 01 (prioridad, fase, dependencias)
- ✅ **Relaciones con 19 UCs** del EPIC 01 (precedentes, consecuentes, complementarios)
- ✅ **Relaciones con 17 motores** de dominio + 2 transversales
- ✅ **Matriz de dependencias** completas (directas, indirectas, críticas)
- ✅ **Referencias cruzadas** con 16 documentos del EPIC 01
- ✅ **Referencias cruzadas** con 61 documentos de 00_Global
- ✅ **Referencias cruzadas** con 20+ estándares externos
- ✅ **Mapa de integración** con 10+ sistemas externos
- ✅ **Glosario** de 60+ términos específicos
- ✅ **12 ADRs** de contexto e integración
- ✅ **10 riesgos** de integración
- ✅ **10 riesgos** de contexto
- ✅ **Roadmap de evolución** del contexto
- ✅ **Particularidades de UC02**: offline-first, EXIF, GPS, ZKP, Legal Hold, CRDTs, SQLCipher

### 1.4. No Alcance

- ❌ Detalles técnicos de implementación (→ documentos 01-12 de UC02)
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
| **Mobile Leads** | Contexto de KIDŌ, SQLCipher, CRDTs |
| **Security Engineers** | Contexto de EXIF, GPS, ZKP, Device Attestation |
| **DPOs** | Contexto de privacidad (GDPR Art. 25, location, denunciantes) |
| **Integration Specialists** | Mapeo de dependencias externas |
| **QA Leads** | Estrategia de testing de integración |
| **Auditores** | Trazabilidad y compliance |
| **Legal Counsel** | Contexto de Legal Hold y denuncias |

---

## 2. Contexto del EPIC 01 dentro de HAYATE

### 2.1. Posición en la Arquitectura de HAYATE

```plantuml
@startuml EPIC01_Context_In_HAYATE
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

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

| # | Principio | Descripción | Aplicación en UC02 |
|---|-----------|-------------|-------------------|
| **EPIC01-P1** | **Identidad Soberana** | Cada equino controla su identidad digital (DID) | DID provisional con prefijo "nn" |
| **EPIC01-P2** | **Trazabilidad Inmutable** | Todo cambio queda registrado con PQC + LTV | Sellado de eventos EquinoNNCreado |
| **EPIC01-P3** | **Interoperabilidad Global** | Compatible con W3C, ISO, FEI, SENASA | Integración con SENASA, Stud Books |
| **EPIC01-P4** | **Privacidad por Diseño** | ZKP, Publication Firewall, crypto-shredding | EXIF sanitization, location generalization, ZKP para denunciantes |
| **EPIC01-P5** | **Longevidad Legal** | Validez de documentos por 20+ años | LTV Archive en fotos y eventos |
| **EPIC01-P6** | **Offline-First** | Operación sin conectividad (KIDŌ) | **Core de UC02**: SQLCipher + CRDTs |
| **EPIC01-P7** | **Ética en Identidad** | Respeto por la identidad del equino | Protección de denunciantes, Legal Hold |
| **EPIC01-P8** | **Bienestar Animal** | Prioridad al equino sobre burocracia | Condición crítica → alertas de emergencia |
| **EPIC01-P9** | **Transparencia Verificable** | Donantes pueden verificar uso de fondos | Audit trail inmutable en KIZUSHI |

---

## 3. Posición del UC02 dentro del EPIC 01

### 3.1. Prioridad y Fase

| Atributo | Valor |
|----------|-------|
| **UC ID** | UMA-02 |
| **Nombre** | Registrar Equino No Identificado (NN) |
| **Prioridad** | 🔴 Crítica (MVP) |
| **Fase** | Fase 1: Fundación (Sprint 1-2) |
| **Dependencia** | Depende de UMA-01 (modelo base) |
| **Dependientes** | UMA-03, UMA-04, UMA-05, UMA-08, UMA-10, UMA-14, UMA-15, UMA-17, UMA-18, UMA-20 |
| **Actor Principal** | Rescatista (70%), Coordinador (25%), Veterinario (5%) |
| **Frecuencia** | Alta (40% de todos los registros) |
| **Complejidad** | Media-Alta (offline-first, EXIF, GPS, ZKP) |
| **Story Points** | ~225 SP |
| **Duración Estimada** | 10 semanas |
| **Dispositivo Principal** | Mobile (Android rugged) con KIDŌ |
| **Conectividad** | Offline-first con sync diferido |

### 3.2. Relación con Otros UCs Críticos del MVP

```plantuml
@startuml UC02_Relationships_MVP
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones del UC02 con UCs Críticos del MVP (疾風)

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

UC02 --> UC01 : "Complementa\n(NN vs Identificado)"
UC02 --> UC03 : "Habilita\n(regularización)"
UC02 --> UC04 : "Depende de\n(identificadores post-regularización)"
UC02 --> UC05 : "Depende de\n(detección de duplicados)"
UC02 --> UC06 : "Relacionado\n(nacimiento vs rescate)"
UC02 --> UC11 : "Habilita\n(genealogía post-regularización)"
UC02 --> UC14 : "Habilita\n(búsqueda de NN)"
UC02 --> UC15 : "Habilita\n(consulta de perfil NN)"
UC02 --> UC17 : "Habilita\n(pasaporte post-regularización)"
UC02 --> UC18 : "Habilita\n(transiciones NN→Activo)"
UC02 --> UC20 : "Habilita\n(Legal Hold por denuncia)"

note right of UC02
  **UC Complementario:**
  UC02 es la puerta de
  entrada para el 40%
  de equinos en santuarios
  de rescate (sin identificación)
end note

note left of UC01
  **UC Primario:**
  UC01 es para el 60%
  de equinos (con microchip/UELN)
end note

@enduml
```

### 3.3. Dependencias de UC02

| Tipo | UCs | Descripción |
|------|-----|-------------|
| **Predecesores** | UMA-01 | Modelo base de Equino (herencia) |
| **Sucesores Directos** | UMA-03, UMA-04, UMA-05, UMA-08, UMA-10, UMA-14, UMA-15, UMA-17, UMA-18, UMA-20 | Requieren que UC02 esté completo |
| **Complementarios** | UMA-06, UMA-07, UMA-09, UMA-11, UMA-12, UMA-13, UMA-16, UMA-19 | Mejoran UC02 pero no bloquean |
| **Independientes** | Ninguno | Todos dependen de UC01 o UC02 |

### 3.4. Particularidades Únicas de UC02

| Particularidad | Descripción | Impacto en Arquitectura |
|----------------|-------------|------------------------|
| **Offline-first** | 40% de registros en zonas sin conectividad | KIDŌ Engine, SQLCipher, CRDTs |
| **Foto obligatoria** | Identificación visual crítica | EXIF sanitization, S3 WORM, firma PQC |
| **Ubicación generalizada** | Privacy by design (GDPR Art. 25) | Location Generalizer, nunca coords exactas |
| **DID provisional** | Identidad temporal hasta regularización | Prefijo "nn", migración en UMA-03 |
| **Código de caso NN** | Seguimiento manual y regulatorio | Secuencia distribuida, reset anual |
| **Deadline 90 días** | Cumplimiento Ley 14.346 y SENASA | 4 alertas escalonadas, escalamiento |
| **Denuncia opcional** | Vinculación con HOUSHI | ZKP para anonimato, Legal Hold automático |
| **Condición crítica** | Alertas de emergencia | Integración con RESCUE, bypass validaciones |
| **Mobile-first** | Rescatistas en campo | React Native, device attestation, biometric auth |
| **Múltiples fotos** | Hasta 5 fotos por equino | Multipart upload, progressive loading |

---

## 4. Relaciones con Otros UCs del EPIC 01

### 4.1. Matriz de Relaciones entre UCs

| UC | Relación con UC02 | Tipo | Dependencia | Impacto |
|----|-------------------|------|-------------|---------|
| **UMA-01** | Registro alternativo (identificado) | Complementario | Baja | Medio |
| **UMA-02** | — | — | — | — |
| **UMA-03** | Regularización de NN a identificado | Consecuente | Alta | Alto |
| **UMA-04** | Gestión de identificadores post-regularización | Dependiente | Alta | Alto |
| **UMA-05** | Detección de duplicados NN | Dependiente | Alta | Alto |
| **UMA-06** | Registro de nacimientos (contraste con rescate) | Relacionado | Media | Medio |
| **UMA-07** | Importación masiva de NN legacy | Dependiente | Media | Medio |
| **UMA-08** | Actualización de reseña gráfica | Dependiente | Media | Medio |
| **UMA-09** | Gestión de nombres y alias | Dependiente | Baja | Bajo |
| **UMA-10** | Actualización de atributos (condición, ubicación) | Dependiente | Media | Medio |
| **UMA-11** | Genealogía post-regularización | Dependiente | Alta | Alto |
| **UMA-12** | Gestión de multimedia (fotos adicionales) | Dependiente | Media | Medio |
| **UMA-13** | Documentos de propiedad post-regularización | Dependiente | Media | Medio |
| **UMA-14** | Búsqueda de equinos NN | Dependiente | Alta | Alto |
| **UMA-15** | Consulta de perfil integral NN | Dependiente | Alta | Alto |
| **UMA-16** | Visibilidad y privacidad de NN | Dependiente | Media | Medio |
| **UMA-17** | Pasaporte de Vida post-regularización | Dependiente | Alta | Alto |
| **UMA-18** | Transiciones de estado vital (NN→Activo) | Dependiente | Alta | Alto |
| **UMA-19** | Archivado y restauración de NN | Dependiente | Baja | Bajo |
| **UMA-20** | Retención y Legal Hold (denuncias) | Dependiente | Alta | Alto |

### 4.2. Flujos de Datos entre UCs

| UC Origen | UC Destino | Datos Compartidos | Frecuencia |
|-----------|------------|-------------------|------------|
| **UC02** | UC03 | Equino NN completo para regularización | Por regularización |
| **UC02** | UC04 | Identificadores post-regularización | Por gestión |
| **UC02** | UC05 | Datos para detección de duplicados NN | Por registro |
| **UC02** | UC08 | Foto de reseña inicial | Por actualización |
| **UC02** | UC10 | Atributos actualizables (condición, ubicación) | Por actualización |
| **UC02** | UC11 | Datos de equino para genealogía | Por registro genealógico |
| **UC02** | UC14 | Equinos NN registrados | Por búsqueda |
| **UC02** | UC15 | Perfiles de equinos NN | Por consulta |
| **UC02** | UC17 | Datos para Pasaporte de Vida post-regularización | Por generación |
| **UC02** | UC18 | Estado vital NN inicial | Por transición |
| **UC02** | UC20 | Datos para Legal Hold por denuncia | Por activación |

### 4.3. Dependencias Críticas de UC02

| Dependencia | UCs Afectados si Falla | Impacto | Mitigación |
|-------------|------------------------|---------|------------|
| **KIDŌ Engine (offline)** | UC02, UC03, UC05 | 🔴 Crítico | Fallback a online-only |
| **EXIF Sanitizer** | UC02, UC08, UC12 | 🔴 Crítico | Fallback a descripción textual |
| **Location Generalizer** | UC02, UC14, UC15 | 🔴 Crítico | Input manual de ubicación |
| **SQLCipher** | UC02 (offline) | 🔴 Crítico | Sin offline = sin registro en campo |
| **CRDTs** | UC02 (sync) | 🟠 Alto | Last-write-wins fallback |
| **Device Attestation** | UC02 (offline) | 🟠 Alto | Fallback a validación manual |
| **ZKP Library** | UC02 (denuncias) | 🟠 Alto | Anonimización manual fallback |
| **Geocoding API** | UC02 (ubicación) | 🟡 Medio | Fallback a OSM → manual |

---

## 5. Relaciones con Otros Motores de HAYATE

### 5.1. Matriz de Relaciones con Motores

| Motor | Relación con UC02 | Tipo | Criticidad | Frecuencia |
|-------|-------------------|------|------------|------------|
| **UMA** | Motor propietario | — | 🔴 Crítica | Continua |
| **KIDŌ** | Offline-first engine | Dependiente | 🔴 Crítica | Por registro offline |
| **KIZUSHI** | Audit trail + sellado PQC | Dependiente | 🔴 Crítica | Por registro |
| **HITO** | Validación de equipo de rescate | Dependiente | 🟠 Alta | Por registro |
| **SHUGO** | Autenticación + autorización + device attestation | Dependiente | 🔴 Crítica | Por request |
| **NOTIFY** | Alertas de regularización (4 escalonadas) | Dependiente | 🟠 Alta | Por registro + programadas |
| **OMOTE** | Publicación de perfil NN (limitado) | Dependiente | 🟡 Media | Por registro |
| **VITA** | Consulta de identidad NN | Consumidor | 🟠 Alta | Por consulta |
| **RESCUE** | Creación de identidad NN + tickets de emergencia | Consumidor + Dependiente | 🟠 Alta | Por rescate + condición crítica |
| **KAIFUKU** | Consulta de identidad NN | Consumidor | 🟡 Media | Por rehabilitación |
| **MATCH** | Consulta de identidad NN + VC post-regularización | Consumidor | 🟠 Alta | Por adopción |
| **SHŪTEN** | Consulta de historial NN | Consumidor | 🟡 Media | Por retiro |
| **MEMORIA** | Actualización de estado NN→Fallecido | Consumidor | 🟠 Alta | Por fallecimiento |
| **TENPO** | Consulta de identidad NN | Consumidor | 🟢 Baja | Por instalación |
| **HOUSHI** | Vinculación de denuncias + Legal Hold | Dependiente | 🟠 Alta | Por denuncia |
| **TSUNAGU** | Integraciones externas (SENASA, Stud Books) | Dependiente | 🟠 Alta | Por validación |
| **KIZUNA** | ReBAC + relaciones | Dependiente | 🟠 Alta | Por autorización |
| **VAL** | Consulta de identidad NN | Consumidor | 🟢 Baja | Por competición |

### 5.2. Diagrama de Integración con Motores

```plantuml
@startuml UC02_Motor_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Integración del UC02 con Motores de HAYATE (疾風)

rectangle "🐎 UC02: Registrar Equino NN" as UC02

package "🔴 Dependencias Críticas" {
    rectangle "KIDŌ\n(Offline Engine)" as KIDO
    rectangle "KIZUSHI\n(Audit + PQC)" as KIZUSHI
    rectangle "SHUGO\n(IAM + Device Attestation)" as SHUGO
}

package "🟠 Dependencias Altas" {
    rectangle "HITO\n(Actores/Equipos)" as HITO
    rectangle "TSUNAGU\n(Integraciones)" as TSUNAGU
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "NOTIFY\n(Alertas escalonadas)" as NOTIFY
    rectangle "HOUSHI\n(Legal/Denuncias)" as HOUSHI
}

package "🟡 Dependencias Medias" {
    rectangle "OMOTE\n(Portal)" as OMOTE
    rectangle "RESCUE\n(Emergencias)" as RESCUE
}

package "🟢 Consumidores" {
    rectangle "VITA\n(Veterinaria)" as VITA
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "MEMORIA\n(Fallecimiento)" as MEMORIA
    rectangle "KAIFUKU\n(Rehab)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro)" as SHUTEN
    rectangle "TENPO\n(Instalaciones)" as TENPO
    rectangle "VAL\n(Vida Activa)" as VAL
}

UC02 --> KIDO : "Offline sync\n(CRDTs + SQLCipher)"
UC02 --> KIZUSHI : "Sellar eventos\n(PQC + LTV)"
UC02 --> SHUGO : "AuthN + AuthZ\n+ Device Attestation"
UC02 --> HITO : "Validar equipo\nde rescate"
UC02 --> TSUNAGU : "Integraciones\nexternas"
UC02 --> KIZUNA : "ReBAC checks"
UC02 --> NOTIFY : "4 alertas\nescalonadas"
UC02 --> HOUSHI : "Vincular denuncia\n+ Legal Hold"
UC02 --> OMOTE : "Publicar perfil\n(sanitizado)"
UC02 --> RESCUE : "Ticket emergencia\n(condición crítica)"

VITA --> UC02 : "Consultar identidad NN"
MATCH --> UC02 : "Consultar + VC\npost-regularización"
MEMORIA --> UC02 : "Actualizar estado\nNN→Fallecido"
KAIFUKU --> UC02 : "Consultar identidad NN"
SHUTEN --> UC02 : "Consultar historial NN"
TENPO --> UC02 : "Consultar identidad NN"
VAL --> UC02 : "Consultar identidad NN"

note right of UC02
  **Motor con más dependencias:**
  UC02 tiene 10 dependencias
  directas (vs 7 de UC01)
  por offline-first + EXIF + GPS + ZKP
end note

note right of KIDO
  **Offline-First:**
  - SQLCipher AES-256
  - CRDTs (Yjs/Automerge)
  - Sync queue FIFO
  - Device certificate
end note

note right of HOUSHI
  **Legal Hold:**
  - Activación automática
  - ZKP para anonimato
  - Bloquea eliminación
end note

@enduml
```

### 5.3. Integraciones Específicas de UC02

| Motor | Integración Específica | Protocolo | SLA | Fallback |
|-------|------------------------|-----------|-----|----------|
| **KIDŌ** | Sync offline→online | CRDTs + mTLS | < 2000ms por sync | Manual trigger |
| **KIZUSHI** | Sellado de eventos + DID provisional | gRPC + REST | < 500ms | Buffer + retry + DLQ |
| **SHUGO** | Device attestation (SafetyNet/DeviceCheck) | HTTPS + JWT | < 100ms | Fallback a validación manual |
| **HITO** | Validación de equipos de rescate | REST + GraphQL | < 100ms | Cache local (15 min TTL) |
| **NOTIFY** | 4 alertas escalonadas (30d, 7d, 0d, +7d) | Kafka + HTTPS | < 500ms async | Best effort + retry |
| **HOUSHI** | Vinculación de denuncias + ZKP | REST + ZKP API | < 3000ms | Anonimización manual |
| **RESCUE** | Tickets de emergencia (condición crítica) | Kafka + REST | < 500ms async | Best effort |
| **TSUNAGU** | Validación de ubicación con SENASA | REST API | < 2000ms | Local validation + flag |
| **OMOTE** | Publicación de perfil NN sanitizado | REST API | < 200ms | Skip si falla |
| **Geocoding** | Google Maps / OSM reverse geocode | REST API | < 500ms | OSM → Manual input |

---

## 6. Matriz de Dependencias Completas

### 6.1. Dependencias Directas

| Dependencia | Tipo | Criticidad | SLA | Fallback | Owner |
|-------------|------|------------|-----|----------|-------|
| **PostgreSQL** | Base de datos | 🔴 Crítica | 99.99% | Read replicas | DBA Lead |
| **Redis** | Cache | 🟠 Alta | 99.9% | DB queries | SRE Lead |
| **Kafka** | Event streaming | 🔴 Crítica | 99.99% | Buffer local | SRE Lead |
| **SHUGO IAM** | Autenticación + device attestation | 🔴 Crítica | 99.99% | Token cache | Security Lead |
| **KIDŌ Engine** | Offline-first | 🔴 Crítica | 99.9% | Online-only mode | Mobile Lead |
| **SQLCipher** | Encriptación local | 🔴 Crítica | 100% (local) | Sin offline | Mobile Lead |
| **CRDTs (Yjs)** | Conflict resolution | 🔴 Crítica | 100% (local) | Last-write-wins | Mobile Lead |
| **KIZUSHI** | Audit trail + sellado PQC | 🔴 Crítica | 99.99% | Buffer + retry | SRE Lead |
| **EXIF Sanitizer** | Procesamiento de imagen | 🔴 Crítica | 99.9% | Fallback a descripción textual | Security Engineer |
| **Location Generalizer** | Geocoding inverso | 🟠 Alta | 99.5% | Manual input | Integration Lead |
| **SENASA API** | Validación de ubicación | 🟠 Alta | 99.5% | Local validation | Integration Lead |
| **Stud Book API** | Validación de UELN | 🟡 Media | 99% | Local validation | Integration Lead |
| **HOUSHI API** | Vinculación de denuncias | 🟠 Alta | 99% | Manual review | Integration Lead |
| **RESCUE API** | Tickets de emergencia | 🟡 Media | 99% | Manual ticket | Integration Lead |
| **Geocoding API** | Google Maps / OSM | 🟠 Alta | 99.9% | OSM → Manual | Integration Lead |
| **ML Service** | Detección de duplicados | 🟠 Alta | 99.5% | Rule-based | ML Engineer |
| **S3 WORM** | Storage de fotos | 🔴 Crítica | 99.999999999% | Local buffer | SRE Lead |
| **ZKP Library** | Anonimato de denunciantes | 🟠 Alta | 99% | Manual anonymization | Crypto Lead |
| **Device Attestation** | SafetyNet/DeviceCheck | 🟠 Alta | 99% | Manual review | Mobile Lead |
| **Biometric Auth** | FaceID/TouchID | 🟡 Media | 95% | PIN fallback | Mobile Lead |

### 6.2. Dependencias Indirectas

| Dependencia | Tipo | Criticidad | Impacto | Mitigación |
|-------------|------|------------|---------|------------|
| **AWS us-east-1** | Infraestructura | 🔴 Crítica | Caída total | Multi-region failover |
| **CloudFlare CDN** | Performance | 🟡 Media | Latencia alta | Fallback a origin |
| **Datadog APM** | Monitoreo | 🟡 Media | Sin observabilidad | Prometheus + Grafana |
| **PagerDuty** | Alerting | 🟠 Alta | Sin alertas | Slack + email |
| **GitHub Actions** | CI/CD | 🟠 Alta | Sin deploys | GitLab CI backup |
| **Google Maps API** | Geocoding | 🟠 Alta | Sin geocoding automático | OSM fallback |
| **OpenStreetMap** | Geocoding fallback | 🟡 Media | Sin fallback geocoding | Manual input |
| **Apple DeviceCheck** | iOS attestation | 🟡 Media | Sin attestation iOS | Manual review |
| **Google SafetyNet** | Android attestation | 🟡 Media | Sin attestation Android | Manual review |

### 6.3. Matriz de Impacto de Cambios

| Cambio en UC02 | UCs Afectados | Motores Afectados | Impacto |
|----------------|---------------|-------------------|---------|
| **Cambiar schema de equinos_nn** | Todos (19 UCs) | Todos (17 motores) | 🔴 Crítico |
| **Cambiar formato de DID provisional** | UC03, UC04, UC11, UC17 | KIZUSHI, HITO, SHUGO | 🔴 Crítico |
| **Cambiar algoritmo de EXIF sanitization** | UC08, UC12 | Security, Privacy | 🟠 Alto |
| **Cambiar algoritmo de location generalization** | UC14, UC15 | Privacy, OMOTE | 🟠 Alto |
| **Cambiar formato de código de caso NN** | UC03, UC05, UC14 | Reporting, SENASA | 🟠 Alto |
| **Cambiar deadline de regularización** | UC03, UC20 | NOTIFY, SENASA | 🟠 Alto |
| **Cambiar estrategia de alertas escalonadas** | UC20 | NOTIFY | 🟡 Medio |
| **Cambiar formato de eventos NN** | UC17, UC18, UC20 | KIZUSHI, NOTIFY, OMOTE | 🟡 Medio |
| **Cambiar política de retención de fotos** | UC08, UC12 | KIZUSHI, S3 | 🟡 Medio |
| **Cambiar estrategia de CRDTs** | UC03, UC05 | KIDŌ | 🟠 Alto |
| **Cambiar esquema SQLCipher** | UC03, UC05 | KIDŌ, Mobile | 🔴 Crítico |
| **Cambiar integración con HOUSHI** | UC20 | HOUSHI, Legal | 🟠 Alto |
| **Cambiar integración con RESCUE** | UC18 | RESCUE | 🟡 Medio |
| **Cambiar ZKP implementation** | UC20 | HOUSHI, Crypto | 🟠 Alto |
| **Cambiar device attestation** | UC02 (offline) | SHUGO, Mobile | 🟠 Alto |

---

## 7. Referencias Cruzadas con Documentos del EPIC 01

### 7.1. Documentos Maestros del EPIC 01

| # | Documento | Versión | Relación con UC02 |
|---|-----------|---------|-------------------|
| 00 | `00_README.md` | 1.0 | **Índice**: Visión y alcance del EPIC |
| 01 | `01_EPIC_Domain_Model.md` | 1.0 | **Modelo**: Entidades y VOs base (Equino herencia) |
| 02 | `02_Equine_Lifecycle_State_Model.md` | 1.0 | **Estados**: Estado NN y transiciones |
| 03 | `03_Business_Rules_Catalog.md` | 1.0 | **Reglas**: BR-UMA-008, 012, 034, 036, 040 |
| 04 | `04_Identifier_Standards.md` | 1.0 | **Identificadores**: DID provisional |
| 05 | `05_Data_Dictionary.md` | 1.0 | **Datos**: Estructura de tablas NN |
| 06 | `06_API_Contract_OpenAPI.md` | 1.0 | **APIs**: POST /v1/equinos/nn |
| 07 | `07_Domain_Events_Contract.md` | 1.0 | **Eventos**: EquinoNNCreado, FotoReseñaAdjuntada, etc. |
| 08 | `08_SHUGO_Authorization_Matrix.md` | 1.0 | **AuthZ**: Permisos uma:equino:create con scope rescue |
| 09 | `09_NFR_and_Performance_Targets.md` | 1.0 | **Performance**: SLAs y targets |
| 10 | `10_Privacy_Retention_LegalHold.md` | 1.0 | **Privacidad**: EXIF, location, denunciantes, Legal Hold |
| 11 | `11_Import_Migration_Strategy.md` | 1.0 | **Migración**: Importación de NN legacy |
| 12 | `12_UX_Flows_and_Wireframes.md` | 1.0 | **UX**: Flujos offline-first, cámara, GPS |
| 13 | `13_Test_Strategy_and_Acceptance.md` | 1.0 | **Tests**: Estrategia de testing |
| 14 | `14_Traceability_Matrix.md` | 1.0 | **Trazabilidad**: Matriz completa |
| 15 | `15_ADR_Register.md` | 1.0 | **ADRs**: 98 ADRs del EPIC + 12 de UC02 |
| 16 | `16_Risk_Register_and_Assumptions.md` | 1.0 | **Riesgos**: 60+ riesgos del EPIC + 10 de UC02 |

### 7.2. Documentos Específicos del UC02

| # | Documento | Versión | Propósito |
|---|-----------|---------|-----------|
| 01 | `01_Requirements_Specification.md` | 1.0 | 80 RFs + 71 RNFs específicos de UC02 |
| 02 | `02_Use_Case_Diagram.md` | 1.0 | 13 actores + 14 UCs relacionados |
| 03 | `03_Activity_Diagram.md` | 1.0 | ~55 pasos + 10+ swimlanes + offline flows |
| 04 | `04_Initial_Domain_Model.md` | 1.0 | 1 AR + 6 entidades + 10 VOs |
| 05 | `05_State_Machine_Diagram.md` | 1.0 | 15 estados + 32 transiciones + offline states |
| 06 | `06_Robustness_Diagram.md` | 1.0 | 13 boundaries + 18 controls + 7 entities |
| 07 | `07_Sequence_Diagram.md` | 1.0 | 98+ mensajes + 20 fragmentos |
| 08 | `08_Final_Class_Design.md` | 1.0 | 73 clases + offline-first + privacy |
| 09 | `09_Modern_Artifacts.md` | 1.0 | C4 + Event Storming + 3 User Journeys |
| 10 | `10_UC_Specific_Data_Model.md` | 1.0 | 8 tablas PostgreSQL + SQLCipher schema |
| 11 | `11_UC_Specific_Security_Threats.md` | 1.0 | 30 amenazas STRIDE + 7 LINDDUN |
| 12 | `12_UC_Specific_Performance_Benchmarks.md` | 1.0 | Benchmarks completos + mobile + offline |
| 13 | **`13_EPIC_Context_and_Cross_References.md`** | **1.0** | **Este documento** |
| 14 | `14_Acceptance_Criteria_BDD.md` | 1.0 | 50+ escenarios BDD específicos de UC02 |

---

## 8. Referencias Cruzadas con Documentos de 00_Global

### 8.1. Categoría A: Fundacionales

| Documento | Relación con UC02 |
|-----------|-------------------|
| `Product_Vision.md` | Visión estratégica que UC02 implementa (40% de registros son NN) |
| `Domain_Analysis.md` | Análisis de dominio que define entidades NN |
| `Stakeholder_Map.md` | Actores: rescatistas, coordinadores, veterinarios, denunciantes |
| `Glossary.md` | Términos específicos: NN, DID provisional, Legal Hold, KIDŌ |
| `Business_Model_Canvas.md` | Modelo de negocio que UC02 habilita |

### 8.2. Categoría B: Arquitectura

| Documento | Relación con UC02 |
|-----------|-------------------|
| `System_Architecture_Overview.md` | Arquitectura general del sistema |
| `UMA_Engine_Architecture.md` | Arquitectura específica del motor UMA |
| `KIDŌ_Engine_Architecture.md` | **Crítico para UC02**: offline-first, SQLCipher, CRDTs |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura del motor de audit trail |
| `HITO_Engine_Architecture.md` | Arquitectura del motor de actores (equipos de rescate) |
| `SHUGO_Engine_Architecture.md` | Arquitectura del motor IAM + device attestation |
| `HOUSHI_Engine_Architecture.md` | Arquitectura del motor legal (denuncias, Legal Hold) |
| `RESCUE_Engine_Architecture.md` | Arquitectura del motor de emergencias |

### 8.3. Categoría C: Seguridad y Datos

| Documento | Relación con UC02 |
|-----------|-------------------|
| `Security_Threat_Model.md` | Modelo de amenazas global |
| `Compliance_Framework.md` | Marco de compliance (GDPR, Ley 14.346) |
| `Data_Strategy.md` | Estrategia global de datos |
| `HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración con SHUGO (device attestation) |
| `Privacy_Framework.md` | **Crítico para UC02**: marco de privacidad (EXIF, location, ZKP) |

### 8.4. Categoría D: Operaciones

| Documento | Relación con UC02 |
|-----------|-------------------|
| `Integration_Guide.md` | Guía de integración con sistemas externos |
| `Disaster_Recovery_Plan.md` | Plan de recuperación ante desastres |
| `Crisis_Management_Protocol.md` | Protocolo de gestión de crisis |
| `Offline_First_Strategy.md` | **Crítico para UC02**: estrategia offline-first |
| `FinOps_and_Cloud_Cost_Model.md` | Modelo de costos cloud |
| `Migration_Strategy.md` | Estrategia de migración global |
| `Monitoring_and_Observability.md` | Monitoreo y observabilidad |

### 8.5. Categoría E: Calidad y Diseño

| Documento | Relación con UC02 |
|-----------|-------------------|
| `API_Design_Standards.md` | Estándares de diseño de APIs |
| `Coding_Standards.md` | Estándares de código |
| `Testing_Strategy.md` | Estrategia global de testing |
| `Code_Review_Guidelines.md` | Guías de code review |
| `Dependency_Management.md` | Gestión de dependencias |
| `UX_UI_Design_Guidelines.md` | **Crítico para UC02**: guías de diseño UX/UI mobile |
| `Mobile_Performance_Guidelines.md` | **Crítico para UC02**: performance móvil |
| `Documentation_Standards.md` | Estándares de documentación |
| `Definition_of_Done.md` | Definición de "terminado" |

### 8.6. Categoría F: Negocio y Ética

| Documento | Relación con UC02 |
|-----------|-------------------|
| `Business_Model_Canvas.md` | Modelo de negocio |
| `Ethical_Framework.md` | **Crítico para UC02**: marco ético (bienestar animal, denunciantes) |
| `Impact_Metrics_Framework.md` | Métricas de impacto |
| `SROI_Methodology.md` | Metodología SROI |

### 8.7. Categoría G: Gobierno Documental

| Documento | Relación con UC02 |
|-----------|-------------------|
| `01_Documentation_Standards.md` | Estándares de documentación |
| `02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| `03_Motor_Registry.md` | Registro de motores |
| `04_Master_UC_Registry.md` | Registro de UCs |
| `05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| `06_Master_Traceability_Matrix.md` | Matriz de trazabilidad |
| `07_Documentation_Definition_of_Done.md` | DoD de documentación |
| `08_MVP_Roadmap_and_Release_Plan.md` | Roadmap MVP |
| `09_Cryptographic_Standards.md` | **Crítico para UC02**: estándares criptográficos (PQC, ZKP, SQLCipher) |
| `10_AI_Ethics_Standards.md` | Estándares de ética en IA (ML duplicate detection) |
| `11_Privacy_Retention_and_Consent_Framework.md` | **Crítico para UC02**: framework de privacidad |

---

## 9. Referencias Cruzadas con Estándares Externos

### 9.1. Estándares Técnicos

| Estándar | Organización | URL | Aplicación en UC02 |
|----------|--------------|-----|-------------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | DID provisional con prefijo "nn" |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | VC post-regularización |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | No aplica directamente (sin microchip inicial) |
| **UELN** | WAHO | https://www.waho.org/ | No aplica directamente (sin UELN inicial) |
| **RFC 4122 (UUID)** | IETF | https://tools.ietf.org/html/rfc4122 | UUIDs v4 para IDs internos |
| **RFC 3161 (Timestamp)** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps TSA |
| **RFC 3126 (LTV)** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **CloudEvents 1.0** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI | https://www.openapis.org/ | Documentación de APIs |
| **JSON Schema** | IETF | https://json-schema.org/ | Validación de JSON |
| **OAuth 2.0** | IETF | https://oauth.net/2/ | Autenticación |
| **OIDC** | OpenID Foundation | https://openid.net/connect/ | Autenticación |
| **mTLS** | IETF | https://tools.ietf.org/ | Device attestation |
| **FHIR R4** | HL7 | http://hl7.org/fhir/R4/ | Interoperabilidad sanitaria |
| **SNOMED-CT** | SNOMED International | https://www.snomed.org/ | Terminología clínica |
| **LOINC** | Regenstrief Institute | https://loinc.org/ | Identificadores de laboratorio |

### 9.2. Estándares de Seguridad

| Estándar | Organización | URL | Aplicación en UC02 |
|----------|--------------|-----|-------------------|
| **NIST PQC (FIPS 203, 204, 205)** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **ISO 27002** | ISO | https://www.iso.org/standard/27002 | Controles de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | **Crítico**: Privacy by design (EXIF, location) |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Vulnerabilidades web |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **OWASP Mobile Top 10** | OWASP | https://owasp.org/www-project-mobile-top-10/ | **Crítico**: Vulnerabilidades móviles |
| **OWASP MASVS** | OWASP | https://owasp.org/www-project-mobile-app-security/ | **Crítico**: Mobile App Security Verification |

### 9.3. Estándares de Calidad

| Estándar | Organización | URL | Aplicación en UC02 |
|----------|--------------|-----|-------------------|
| **ISO 25010** | ISO | https://www.iso.org/standard/35733.html | Calidad de software |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Ingeniería de requisitos |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **C4 Model** | Simon Brown | https://c4model.com/ | Arquitectura |
| **RAIL Model** | Google | https://web.dev/rail/ | **Crítico**: Mobile UX performance |

### 9.4. Estándares de Dominio Ecuestre

| Estándar | Organización | URL | Aplicación en UC02 |
|----------|--------------|-----|-------------------|
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **SENASA Regulations** | SENASA | https://www.argentina.gob.ar/senasa | Sanidad animal Argentina |
| **Stud Book Standards** | Varios | — | Registros genealógicos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | **Crítico**: Bienestar animal, regularización 90 días |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |

### 9.5. Estándares de Offline-First y Mobile

| Estándar | Organización | URL | Aplicación en UC02 |
|----------|--------------|-----|-------------------|
| **CRDTs Specification** | Various | https://crdt.tech/ | **Crítico**: Conflict resolution |
| **Yjs** | Yjs | https://yjs.dev/ | CRDTs implementation |
| **Automerge** | Automerge | https://automerge.org/ | CRDTs implementation |
| **SQLCipher** | Zetetic | https://www.zetetic.net/sqlcipher/ | **Crítico**: Local encryption |
| **React Native** | Meta | https://reactnative.dev/ | Mobile framework |
| **Android SafetyNet** | Google | https://developer.android.com/training/safetynet/attestation | Device attestation |
| **iOS DeviceCheck** | Apple | https://developer.apple.com/documentation/devicecheck | Device attestation |
| **EXIF Specification** | JEITA | https://www.exif.org/ | **Crítico**: Metadata stripping |
| **Geocoding APIs** | Google/OSM | https://developers.google.com/maps | Location generalization |

---

## 10. Mapa de Integración con Sistemas Externos

### 10.1. Sistemas Externos Críticos

| Sistema | Propósito | Protocolo | Autenticación | SLA | Fallback |
|---------|-----------|-----------|---------------|-----|----------|
| **SENASA** | Validación de ubicación | REST API | API Key + OAuth 2.0 | 99.5% | Local validation + flag |
| **Stud Books** | Validación de UELN post-regularización | REST API | API Key | 99% | Local validation + flag |
| **FEI** | Consulta de competiciones post-regularización | REST API | API Key | 99% | Optional feature |
| **Google Maps API** | Reverse geocoding | REST API | API Key | 99.9% | OSM fallback |
| **OpenStreetMap** | Reverse geocoding fallback | REST API | None (open) | 99% | Manual input |
| **HOUSHI** | Vinculación de denuncias + Legal Hold | REST API + ZKP | OAuth 2.0 + mTLS | 99% | Manual review |
| **RESCUE** | Tickets de emergencia | REST API + Kafka | OAuth 2.0 + mTLS | 99.5% | Manual ticket |
| **Laboratorios DNA** | Certificados de parentesco post-regularización | REST API + File upload | API Key | 95% | Manual entry |
| **Aseguradoras** | Validación de pólizas post-regularización | REST API | OAuth 2.0 | 99% | Manual verification |
| **Veterinarias** | Historias clínicas post-regularización | FHIR API | OAuth 2.0 + mTLS | 99.5% | Manual entry |
| **TSA Provider** | Timestamps RFC 3161 | REST API | API Key + mTLS | 99.99% | Backup TSA |
| **KMS (AWS/HSM)** | Key management | REST API | IAM Roles | 99.99% | On-prem HSM |

### 10.2. Diagrama de Integración

```plantuml
@startuml UC02_External_Integrations
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Integración con Sistemas Externos — UC02 (疾風)

rectangle "🐎 HAYATE UMA (UC02)" as UMA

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

package "⚖️ Sistemas Legales" {
    rectangle "HOUSHI\n(Denuncias)" as HOUSHI
    rectangle "Fiscalías" as Fiscalias
}

package "🚨 Sistemas de Emergencia" {
    rectangle "RESCUE\n(Operativos)" as RESCUE
    rectangle "Bomberos/Policía" as Emergency
}

package "🗺️ Sistemas de Geocoding" {
    rectangle "Google Maps API" as GoogleMaps
    rectangle "OpenStreetMap" as OSM
}

package "🔐 Sistemas Criptográficos" {
    rectangle "TSA Provider\n(RFC 3161)" as TSA
    rectangle "KMS/HSM" as KMS
}

UM --> SENASA : "Validar ubicación\n(REST API)"
UM --> FEI : "Consultar competiciones\n(REST API)"
UM --> StudBooks : "Validar UELN\n(REST API)"
UM --> DNALabs : "Certificados DNA\n(REST + File upload)"
UM --> Insurance : "Validar pólizas\n(REST API)"
UM --> Vets : "Historias clínicas\n(FHIR API)"
UM --> Clinics : "Consultas especializadas\n(FHIR API)"
UM --> HOUSHI : "Vincular denuncias\n(REST + ZKP)"
UM --> RESCUE : "Tickets emergencia\n(Kafka + REST)"
UM --> GoogleMaps : "Reverse geocoding\n(REST API)"
UM --> OSM : "Fallback geocoding\n(REST API)"
UM --> TSA : "Timestamps RFC 3161\n(REST API)"
UM --> KMS : "Key management\n(REST API)"

note right of HOUSHI
  **Criticidad:** Alta
  **ZKP:** Anonimato denunciante
  **Legal Hold:** Automático
end note

note right of GoogleMaps
  **Criticidad:** Alta
  **Fallback:** OSM → Manual
  **Cache:** 24h TTL
end note

note right of RESCUE
  **Criticidad:** Media
  **Trigger:** Condición crítica
  **SLA:** < 500ms
end note

@enduml
```

### 10.3. Contratos de Integración

| Sistema | Contrato | Versión | Last Updated | Owner |
|---------|----------|---------|--------------|-------|
| **SENASA** | `SENASA_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **Stud Books** | `StudBook_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **FEI** | `FEI_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **HOUSHI** | `HOUSHI_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead + Legal |
| **RESCUE** | `RESCUE_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **Google Maps** | `Geocoding_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **Veterinarias** | `FHIR_Integration_Contract.md` | 1.0 | 2026-12-10 | Integration Lead |
| **TSA Provider** | `TSA_Integration_Contract.md` | 1.0 | 2026-12-10 | Crypto Lead |

---

## 11. Glosario de Términos Específicos

### 11.1. Términos de Dominio Ecuestre

| Término | Definición | Ejemplo |
|---------|-----------|---------|
| **Equino NN** | Equino No Identificado - sin microchip/UELN al ingreso | "Caballo marrón rescatado en ruta 5" |
| **DID Provisional** | Identificador descentralizado temporal con prefijo "nn" | `did:hayate:nn:550e8400-...` |
| **Código de Caso NN** | Código único secuencial por año | `NN-2026-00142` |
| **Foto de Reseña** | Foto obligatoria para identificación visual | JPG/PNG < 10MB con EXIF sanitizado |
| **Ubicación Generalizada** | Ciudad/región/país (nunca coordenadas exactas) | "Buenos Aires, Argentina" |
| **Condición del Equino** | Estado físico al ingreso | Buena/Regular/Mala/Crítica |
| **Equipo de Rescate** | Grupo de rescatistas asignado | "Equipo Alpha - Zona Norte" |
| **Deadline de Regularización** | Plazo de 90 días para identificar el equino | 2027-03-10 |
| **Alertas Escalonadas** | 4 alertas programadas (30d, 7d, 0d, +7d) | Email + push + SMS |
| **Legal Hold** | Retención legal de datos por denuncia | Bloquea eliminación/modificación |
| **Denuncia Asociada** | Reporte de maltrato vinculado al equino | HOUSHI-2026-00789 |
| **ZKP Proof** | Zero-Knowledge Proof para anonimato de denunciante | zk-STARKs |
| **Regularización** | Proceso de convertir NN a identificado (UMA-03) | Agregar microchip/UELN |
| **Escalamiento a SENASA** | Notificación automática tras deadline vencido | API call a SENASA |

### 11.2. Términos Técnicos

| Término | Definición | Aplicación en UC02 |
|---------|-----------|-------------------|
| **Offline-first** | Operación completa sin conectividad | KIDŌ Engine |
| **KIDŌ** | Motor offline-first de HAYATE | Sync diferido con CRDTs |
| **SQLCipher** | SQLite encriptado con AES-256 | Almacenamiento local |
| **CRDTs** | Conflict-free Replicated Data Types | Resolución de conflictos de sync |
| **Yjs** | Implementación de CRDTs | Sync engine |
| **Automerge** | Implementación alternativa de CRDTs | Fallback sync engine |
| **Device Attestation** | Verificación de integridad del dispositivo | SafetyNet (Android), DeviceCheck (iOS) |
| **EXIF** | Exchangeable Image File Format | Metadatos de fotos (GPS, dispositivo, fecha) |
| **EXIF Sanitization** | Eliminación de metadatos sensibles | Privacy by design |
| **Location Generalization** | Conversión de coordenadas a ciudad/región | Privacy by design |
| **Reverse Geocoding** | Conversión de coords a dirección legible | Google Maps / OSM API |
| **ZKP** | Zero-Knowledge Proof | Anonimato de denunciantes |
| **zk-STARKs** | ZKP sin trusted setup | Implementación de ZKP |
| **Legal Hold** | Retención legal de datos | Bloqueo de eliminación |
| **WORM** | Write Once Read Many | S3 Object Lock |
| **PQC** | Post-Quantum Cryptography | ML-DSA-65, ML-KEM-1024 |
| **LTV** | Long-Term Validation | RFC 3126 |
| **TSA** | Timestamp Authority | RFC 3161 |
| **mTLS** | Mutual TLS | Device to API authentication |
| **RAIL Model** | Response, Animation, Idle, Load | Mobile UX performance |
| **PBKDF2** | Password-Based Key Derivation Function 2 | SQLCipher key derivation |
| **AES-256-CBC** | Advanced Encryption Standard | SQLCipher encryption |
| **B-Tree Index** | Balanced Tree Index | Primary keys, foreign keys |
| **GIN Index** | Generalized Inverted Index | JSONB queries |
| **RLS** | Row Level Security | PostgreSQL multi-tenant |
| **CTE** | Common Table Expression | Query optimization |
| **Circuit Breaker** | Patrón de resiliencia | SENASA/StudBook/Geocoding |
| **Idempotency Key** | Clave para prevenir duplicados | POST /v1/equinos/nn |
| **Rate Limiting** | Límite de requests por tiempo | API Gateway |
| **Soft Delete** | Eliminación lógica (no física) | Columna deleted_at |
| **Sync Queue** | Cola de operaciones pendientes | KIDŌ Engine |
| **Vector Clock** | Reloj lógico para ordenamiento | CRDTs conflict resolution |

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
| **Photo Compliance Rate** | % de registros con foto válida | Target: 95% |
| **EXIF Sanitization Rate** | % de fotos con EXIF sanitizado | Target: 100% |
| **Location Generalization Rate** | % de ubicaciones generalizadas | Target: 100% |
| **Offline Sync Success Rate** | % de syncs exitosos | Target: 99% |
| **Legal Hold Activation Rate** | % de denuncias con Legal Hold | Target: 100% |
| **Alert Delivery Rate** | % de alertas entregadas | Target: 99.5% |
| **ZKP Verification Rate** | % de denuncias con ZKP válido | Target: 100% |
| **Device Attestation Pass Rate** | % de dispositivos attestados | Target: 95% |

---

## 12. ADRs de Contexto e Integración

### 12.1. ADR-CTX-UC02-001: UC02 como UC Complementario Fundacional

- **Estado**: ✅ Accepted
- **Contexto:** El EPIC 01 tiene 20 UCs, pero UC02 es complementario a UC01 y cubre el 40% de los casos de registro (equinos sin identificación).
- **Decisión:** Priorizar UC02 en Sprint 1-2 junto con UC01, con dependencias claras entre ambos.
- **Consecuencias:**
  - ✅ Cobertura completa de casos de registro (identificados + NN)
  - ✅ Validación temprana de arquitectura offline-first
  - ✅ Riesgo mitigado de dependencias circulares
  - ⚠️ Mayor complejidad de Sprint 1-2
  - ⚠️ Requiere coordinación estrecha entre equipos mobile y backend
  - ⚠️ Presión sobre equipo de UC02

### 12.2. ADR-CTX-UC02-002: KIDŌ Engine como Dependencia Crítica

- **Estado**: ✅ Accepted
- **Contexto:** El 40% de los registros NN ocurren en zonas sin conectividad; offline-first no es opcional.
- **Decisión:** Modelar KIDŌ Engine como dependencia crítica con SLA de 99.9%, con fallback a online-only mode.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente (SQLCipher)
  - ✅ Sync automático cuando hay conexión
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo (500MB)
  - ⚠️ Requiere KIDŌ engine maduro

### 12.3. ADR-CTX-UC02-003: EXIF Sanitization Obligatoria con Fallback

- **Estado**: ✅ Accepted
- **Contexto:** Los metadatos EXIF pueden contener ubicación exacta y otros datos sensibles; no es opcional.
- **Decisión:** Hacer EXIF sanitization obligatoria con fallback a descripción textual si la cámara falla.
- **Consecuencias:**
  - ✅ Privacidad máxima de fotos
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Prevención de Information Disclosure
  - ⚠️ Overhead de procesamiento (~100ms)
  - ⚠️ Requiere librería de EXIF processing
  - ⚠️ Posible pérdida de información útil (fecha exacta)

### 12.4. ADR-CTX-UC02-004: Location Generalization con Multi-Provider Fallback

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Implementar fallback chain: Google Maps → OSM → Manual input, con generalización automática.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Alta disponibilidad (99.99%)
  - ⚠️ Complejidad de fallback logic
  - ⚠️ Costo de Google Maps API
  - ⚠️ OSM puede ser menos preciso

### 12.5. ADR-CTX-UC02-005: ZKP para Anonimato de Denunciantes con Fallback Manual

- **Estado**: ✅ Accepted
- **Contexto:** La identidad de denunciantes de maltrato debe protegerse criptográficamente, pero ZKP puede fallar.
- **Decisión:** Implementar ZKP (zk-STARKs) como primary, con fallback a anonimización manual.
- **Consecuencias:**
  - ✅ Privacidad máxima de denunciantes
  - ✅ Cumplimiento de Ley 14.346 (protección de denunciantes)
  - ✅ Resiliencia ante fallos de ZKP
  - ⚠️ Complejidad de mantener dos sistemas
  - ⚠️ Proceso manual puede ser más lento
  - ⚠️ Requiere entrenamiento de equipo legal

### 12.6. ADR-CTX-UC02-006: Legal Hold Automático con Denuncia

- **Estado**: ✅ Accepted
- **Contexto:** Algunos equinos NN vienen de operativos de rescate con denuncias de maltrato asociadas.
- **Decisión:** Activar Legal Hold automáticamente cuando se vincula una denuncia, con trigger en BD.
- **Consecuencias:**
  - ✅ Trazabilidad legal completa
  - ✅ Protección de evidencia
  - ✅ Cumplimiento regulatorio
  - ⚠️ Legal Hold puede bloquear operaciones legítimas
  - ⚠️ Requiere coordinación con HOUSHI
  - ⚠️ Necesita proceso de revisión manual para liberar

### 12.7. ADR-CTX-UC02-007: Deadline de Regularización con Alertas Escalonadas y Escalamiento

- **Estado**: ✅ Accepted
- **Contexto:** La Ley 14.346 y SENASA requieren identificación de equinos; los NN deben regularizarse en plazo razonable.
- **Decisión:** Establecer deadline de 90 días con 4 alertas escalonadas (30d, 7d, 0d, +7d) y escalamiento automático a SENASA.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ✅ Escalamiento automático a autoridades
  - ⚠️ Posible sobrecarga de alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Escalamiento a SENASA puede ser sensible políticamente

### 12.8. ADR-CTX-UC02-008: Condición Crítica con Alertas de Emergencia Automáticas

- **Estado**: ✅ Accepted
- **Contexto:** Equinos NN en condición crítica requieren atención inmediata y alertas de emergencia.
- **Decisión:** Disparar alertas automáticas a RESCUE y NOTIFY cuando condición es "Crítica", con bypass de validaciones no críticas.
- **Consecuencias:**
  - ✅ Respuesta rápida a emergencias
  - ✅ Notificación inmediata a veterinario
  - ✅ Creación automática de ticket en RESCUE
  - ⚠️ Posibles falsos positivos
  - ⚠️ Requiere validación veterinaria
  - ⚠️ Puede generar alertas innecesarias

### 12.9. ADR-CTX-UC02-009: Device Attestation Obligatoria para Modo Offline

- **Estado**: ✅ Accepted
- **Contexto:** El modo offline (KIDŌ) permite registrar datos sin validación server-side inmediata, aumentando el riesgo de inyección de datos falsos.
- **Decisión:** Implementar Device Attestation (SafetyNet en Android, DeviceCheck en iOS) como requisito obligatorio para activar modo offline.
- **Consecuencias:**
  - ✅ Prevención de registros desde dispositivos comprometidos
  - ✅ Mayor confianza en datos sincronizados
  - ✅ Mitigación de amenazas de spoofing
  - ⚠️ Requiere conexión a internet inicial para attestation
  - ⚠️ Posible exclusión de dispositivos muy antiguos
  - ⚠️ Overhead de performance en startup (~200ms)

### 12.10. ADR-CTX-UC02-010: CRDTs con Firma Criptográfica para Sync Integrity

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones CRDT se generan en dispositivos no confiables (offline) y se sincronizan con el servidor.
- **Decisión:** Firmar cada operación CRDT con la clave privada del dispositivo (Secure Enclave/Keystore) antes de enviarla al servidor.
- **Consecuencias:**
  - ✅ Integridad garantizada de operaciones CRDT
  - ✅ Prevención de CRDT poisoning
  - ✅ Trazabilidad de operaciones por dispositivo
  - ⚠️ Overhead de firma criptográfica (~5ms por operación)
  - ⚠️ Requiere gestión de claves en dispositivo
  - ⚠️ Complejidad de rotación de claves

### 12.11. ADR-CTX-UC02-011: SQLCipher con Key Derivation Robusta

- **Estado**: ✅ Accepted
- **Contexto:** Los datos offline deben estar protegidos incluso si el dispositivo es robado y rooteado.
- **Decisión:** Usar SQLCipher con AES-256-CBC, PBKDF2-HMAC-SHA512 (256,000 iterations), y key storage en Android Keystore/iOS Keychain.
- **Consecuencias:**
  - ✅ Protección de datos en dispositivo perdido
  - ✅ Compliance con GDPR Art. 32
  - ✅ Resistencia a ataques de fuerza bruta
  - ⚠️ Overhead de key derivation (~80ms en open)
  - ⚠️ Requiere biometric auth para acceder a key
  - ⚠️ Complejidad de key management

### 12.12. ADR-CTX-UC02-012: Sync Priority Queue con Condición Crítica como Máxima Prioridad

- **Estado**: ✅ Accepted
- **Contexto:** No todos los datos offline tienen la misma prioridad; equinos en condición crítica deben syncarse primero.
- **Decisión:** Implementar priority queue para sync offline, con condición crítica como máxima prioridad.
- **Consecuencias:**
  - ✅ Equinos críticos sincronizados primero
  - ✅ Mejor respuesta a emergencias
  - ✅ UX optimizada para casos urgentes
  - ⚠️ Complejidad de priority queue
  - ⚠️ Requiere clasificación de prioridad
  - ⚠️ Posible starvation de baja prioridad

---

## 13. Riesgos de Integración y Contexto

### 13.1. Matriz de Riesgos de Integración

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-INT-UC02-001** | KIDŌ Engine no maduro para producción | 3 | 5 | 15 | PoC en Sprint 1 + fallback online-only | Mobile Lead |
| **RISK-INT-UC02-002** | CRDTs no resuelven todos los conflictos | 3 | 4 | 12 | Testing exhaustivo + fallback a manual | Mobile Lead |
| **RISK-INT-UC02-003** | SQLCipher performance pobre en dispositivos antiguos | 3 | 3 | 9 | Hardware acceleration + fallback | Mobile Lead |
| **RISK-INT-UC02-004** | EXIF sanitization no elimina todos los metadatos | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-INT-UC02-005** | Location generalization demasiado agresiva | 3 | 3 | 9 | Algoritmo configurable + review manual | Product Owner |
| **RISK-INT-UC02-006** | Google Maps API rate limit exceeded | 3 | 4 | 12 | Multi-level cache + OSM fallback | Integration Lead |
| **RISK-INT-UC02-007** | HOUSHI API no disponible | 2 | 4 | 8 | Circuit breaker + fallback manual | Integration Lead |
| **RISK-INT-UC02-008** | ZKP library inmadura | 2 | 5 | 10 | Fallback a anonimización manual | Crypto Lead |
| **RISK-INT-UC02-009** | Device attestation falla en dispositivos antiguos | 3 | 3 | 9 | Fallback a validación manual | Mobile Lead |
| **RISK-INT-UC02-010** | RESCUE API no disponible | 2 | 4 | 8 | Circuit breaker + fallback manual | Integration Lead |
| **RISK-INT-UC02-011** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-INT-UC02-012** | TSA Provider no disponible | 2 | 5 | 10 | Backup TSA + caching | Crypto Lead |

### 13.2. Riesgos de Contexto

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-CTX-UC02-001** | UC02 se atrasa y bloquea UC03 (regularización) | 3 | 5 | 15 | Parallel development + mock interfaces | Product Owner |
| **RISK-CTX-UC02-002** | Requisitos de privacidad cambian (GDPR updates) | 2 | 4 | 8 | Regulatory monitoring + flexible architecture | Legal Counsel |
| **RISK-CTX-UC02-003** | Equipo no tiene expertise en CRDTs | 3 | 4 | 12 | Training + external consultant + PoC | Engineering Manager |
| **RISK-CTX-UC02-004** | Equipo no tiene expertise en ZKP | 2 | 5 | 10 | Hiring + training + external audit | CTO |
| **RISK-CTX-UC02-005** | Rescatistas resisten MFA hardware | 3 | 3 | 9 | Fallback a TOTP + training | Security Lead |
| **RISK-CTX-UC02-006** | Dispositivos móviles no soportan SQLCipher | 2 | 4 | 8 | Fallback a online-only mode | Mobile Lead |
| **RISK-CTX-UC02-007** | Stakeholders no entienden DID provisional | 4 | 3 | 12 | Education + demos + documentation | Product Owner |
| **RISK-CTX-UC02-008** | Ley 14.346 cambia requisitos de regularización | 2 | 5 | 10 | Legal monitoring + flexible deadline config | Legal Counsel |
| **RISK-CTX-UC02-009** | SENASA no acepta DID provisional como identidad válida | 3 | 4 | 12 | Dual identity (DID + código caso) | Partnerships Lead |
| **RISK-CTX-UC02-010** | Denunciantes no confían en ZKP para anonimato | 3 | 4 | 12 | Education + fallback manual + legal guarantees | Legal Counsel + Product Owner |

---

## 14. Roadmap de Evolución del Contexto

### 14.1. Fases de Evolución

| Fase | Período | Cambios de Contexto | Impacto en UC02 |
|------|---------|---------------------|-----------------|
| **Fase 1: Fundación** | Meses 1-4 | UC01 + UC02 completos + 10 UCs críticos MVP | UC02 estable |
| **Fase 2: Core** | Meses 5-9 | 7 UCs Fase 2 + integraciones completas | UC02 extendido |
| **Fase 3: Expansión** | Meses 10-14 | 1 UC Fase 3 + multi-región | UC02 escalado |
| **Fase 4: Escala** | Meses 15-18 | AI Platform + marketplace | UC02 optimizado |
| **Fase 5: Madurez** | Meses 19-24 | ISO 27001 + SOC 2 + B-Corp | UC02 certificado |

### 14.2. Evolución de Integraciones

| Integración | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|-------------|--------|--------|--------|--------|--------|
| **SENASA** | Manual | API v1 | API v2 + webhook | API v3 + real-time | Certified |
| **Stud Books** | Manual | API v1 | API v2 + bulk | API v3 + real-time | Certified |
| **FEI** | No | Manual | API v1 | API v2 + real-time | Certified |
| **HOUSHI** | Manual | API v1 + ZKP | API v2 + real-time | API v3 + AI | Certified |
| **RESCUE** | Manual | API v1 | API v2 + real-time | API v3 + AI | Certified |
| **Google Maps** | API v1 | API v2 + cache | API v3 + ML | API v4 + AI | Certified |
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
| **KIDŌ** | MVP | Stable | Multi-platform | AI-powered | Certified |
| **SQLCipher** | v4.5 | v5.0 | Hardware accel | Quantum-safe | Certified |
| **CRDTs** | Yjs | Yjs + Automerge | Custom CRDTs | AI merge | Certified |
| **ZKP** | zk-STARKs | zk-STARKs v2 | zk-SNARKs | Quantum-safe | Certified |
| **Geocoding** | Google + OSM | Multi-provider | AI geocoding | Predictive | Certified |

### 14.4. Evolución de Particularidades de UC02

| Particularidad | Fase 1 | Fase 2 | Fase 3 | Fase 4 | Fase 5 |
|----------------|--------|--------|--------|--------|--------|
| **Offline-first** | KIDŌ MVP | Stable | Multi-platform | AI sync | Certified |
| **EXIF sanitization** | Basic | Advanced | AI-based | Quantum-safe | Certified |
| **Location generalization** | City/Region | Neighborhood | AI-based | Predictive | Certified |
| **DID provisional** | Basic | Stable | Multi-format | Quantum-safe | Certified |
| **Código de caso** | Sequential | Distributed | AI-generated | Predictive | Certified |
| **Deadline alerts** | 4 alerts | Smart alerts | AI alerts | Predictive | Certified |
| **Denuncia linking** | Manual | ZKP | AI verification | Quantum-safe | Certified |
| **Legal Hold** | Auto | Smart | AI-based | Predictive | Certified |
| **Condición crítica** | Manual | AI detection | Predictive | Preventive | Certified |
| **Device attestation** | Basic | Advanced | AI-based | Quantum-safe | Certified |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Secciones Relevantes |
|-----------|---------------------|
| `00_README.md` | Visión, alcance, principios |
| `01_EPIC_Domain_Model.md` | Entidades, VOs, invariantes |
| `02_Equine_Lifecycle_State_Model.md` | Estados, transiciones |
| `03_Business_Rules_Catalog.md` | Reglas de negocio |
| `04_Identifier_Standards.md` | DID provisional, código caso |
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
| `KIDŌ_Engine_Architecture.md` | **Crítico**: Arquitectura de KIDŌ |
| `KIZUSHI_Engine_Architecture.md` | Arquitectura de KIZUSHI |
| `HITO_Engine_Architecture.md` | Arquitectura de HITO |
| `SHUGO_Engine_Architecture.md` | Arquitectura de SHUGO |
| `HOUSHI_Engine_Architecture.md` | **Crítico**: Arquitectura de HOUSHI |
| `RESCUE_Engine_Architecture.md` | **Crítico**: Arquitectura de RESCUE |
| `Security_Threat_Model.md` | Modelo de amenazas |
| `Compliance_Framework.md` | Marco de compliance |
| `Data_Strategy.md` | Estrategia de datos |
| `Privacy_Framework.md` | **Crítico**: Marco de privacidad |
| `Integration_Guide.md` | Guía de integración |
| `Disaster_Recovery_Plan.md` | Plan de DR |
| `Crisis_Management_Protocol.md` | Protocolo de crisis |
| `Offline_First_Strategy.md` | **Crítico**: Estrategia offline |
| `FinOps_and_Cloud_Cost_Model.md` | Modelo de costos |
| `Migration_Strategy.md` | Estrategia de migración |
| `Monitoring_and_Observability.md` | Monitoreo |
| `API_Design_Standards.md` | Estándares de APIs |
| `Coding_Standards.md` | Estándares de código |
| `Testing_Strategy.md` | Estrategia de testing |
| `Code_Review_Guidelines.md` | Guías de review |
| `Dependency_Management.md` | Gestión de dependencias |
| `UX_UI_Design_Guidelines.md` | **Crítico**: Guías de UX/UI |
| `Mobile_Performance_Guidelines.md` | **Crítico**: Performance móvil |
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
| `09_Cryptographic_Standards.md` | **Crítico**: Estándares criptográficos |
| `10_AI_Ethics_Standards.md` | Estándares de ética IA |
| `11_Privacy_Retention_and_Consent_Framework.md` | **Crítico**: Framework de privacidad |

### 15.3. Otros UCs del EPIC 01

| UC | Relación con UC02 |
|----|-------------------|
| **UMA-01** | Registro alternativo (identificado vs NN) |
| **UMA-03** | Regularización de NN a identificado |
| **UMA-04** | Gestión de identificadores post-regularización |
| **UMA-05** | Detección de duplicados NN |
| **UMA-06** | Registro de nacimientos (contraste con rescate) |
| **UMA-07** | Importación masiva de NN legacy |
| **UMA-08** | Actualización de reseña gráfica |
| **UMA-09** | Gestión de nombres y alias |
| **UMA-10** | Actualización de atributos (condición, ubicación) |
| **UMA-11** | Gestión de genealogía post-regularización |
| **UMA-12** | Gestión de multimedia y documentos |
| **UMA-13** | Gestión de documentos de propiedad |
| **UMA-14** | Búsqueda de equinos NN |
| **UMA-15** | Consulta de perfil integral NN |
| **UMA-16** | Visibilidad y privacidad de NN |
| **UMA-17** | Generación de Pasaporte de Vida post-regularización |
| **UMA-18** | Transiciones de estado vital (NN→Activo) |
| **UMA-19** | Archivado y restauración de NN |
| **UMA-20** | Retención y Legal Hold por denuncia |

### 15.4. Otros Motores

| Motor | Relación con UC02 |
|-------|-------------------|
| **UMA** | Motor propietario |
| **KIDŌ** | **Crítico**: Offline-first engine |
| **KIZUSHI** | Audit trail + sellado PQC |
| **HITO** | Validación de equipos de rescate |
| **SHUGO** | Autenticación + autorización + device attestation |
| **NOTIFY** | Alertas escalonadas de regularización |
| **OMOTE** | Publicación de perfil NN sanitizado |
| **VITA** | Consulta de identidad NN |
| **RESCUE** | **Crítico**: Creación de identidad NN + tickets de emergencia |
| **KAIFUKU** | Consulta de identidad NN |
| **MATCH** | Consulta de identidad NN + VC post-regularización |
| **SHŪTEN** | Consulta de historial NN |
| **MEMORIA** | Actualización de estado NN→Fallecido |
| **TENPO** | Consulta de identidad NN |
| **HOUSHI** | **Crítico**: Vinculación de denuncias + Legal Hold |
| **TSUNAGU** | Integraciones externas (SENASA, Stud Books, Geocoding) |
| **KIZUNA** | ReBAC + relaciones |
| **VAL** | Consulta de identidad NN |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del documento de contexto y referencias cruzadas con contexto del EPIC 01, posición del UC02, relaciones con 19 UCs, relaciones con 17+2 motores, matriz de dependencias, referencias cruzadas con 16 documentos del EPIC, 61 documentos de 00_Global, 20+ estándares externos, mapa de integración con 12+ sistemas externos, glosario de 60+ términos, 12 ADRs de contexto, 22 riesgos (12 integración + 10 contexto), roadmap de evolución y referencias cruzadas completas |

---

## 17. Anexos

- **Anexo A:** Mapa Completo de Dependencias (JSON)
- **Anexo B:** Glosario Completo de Términos (PDF)
- **Anexo C:** Lista de Contactos de Integración (CSV)
- **Anexo D:** Contratos de Integración con Sistemas Externos
- **Anexo E:** Matriz de RACI para UC02
- **Anexo F:** Lista de Stakeholders del UC02
- **Anexo G:** Calendario de Reviews y Aprobaciones
- **Anexo H:** Lista de Decisiones Pendientes
- **Anexo I:** Lista de Riesgos Abiertos
- **Anexo J:** Lista de Supuestos Validados
- **Anexo K:** Lista de Dependencias Críticas
- **Anexo L:** Lista de Integraciones Planificadas
- **Anexo M:** Lista de Estándares Aplicables
- **Anexo N:** Lista de Regulaciones Aplicables
- **Anexo O:** Lista de Certificaciones Requeridas
- **Anexo P:** KIDŌ Engine Documentation
- **Anexo Q:** SQLCipher Security Guide
- **Anexo R:** CRDTs Specification (Yjs/Automerge)
- **Anexo S:** EXIF Specification and Sanitization Guide
- **Anexo T:** Geocoding APIs Documentation (Google Maps, OSM)
- **Anexo U:** ZKP Implementation Guide (zk-STARKs)
- **Anexo V:** Device Attestation Guide (SafetyNet, DeviceCheck)
- **Anexo W:** OWASP MASVS Checklist for UC02
- **Anexo X:** GDPR Art. 25 Compliance Checklist
- **Anexo Y:** Ley 14.346 Compliance Checklist
- **Anexo Z:** SENASA Res. 211/2019 Compliance Checklist

---

<div align="center">
<i>馬 — "Caballo" — El contexto completo como mapa de navegación del UC UMA-02 en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🗺️ Este documento contiene el contexto del EPIC y referencias cruzadas del UC UMA-02. Acceso obligatorio para Architects, Product Owners, Tech Leads, Mobile Leads, Security Engineers, DPOs y nuevos desarrolladores.</i>
</div>