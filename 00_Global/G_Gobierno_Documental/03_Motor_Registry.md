# 03_Motor_Registry — Registro Canónico de Motores HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Registro Canónico — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Architect, CTO, Tech Leads y auditores de arquitectura  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Registro](#2-principios-de-registro)
- [3. Tabla Maestra de Motores](#3-tabla-maestra-de-motores)
- [4. Motores de Dominio](#4-motores-de-dominio)
- [5. Motores Transversales](#5-motores-transversales)
- [6. Motor Legacy](#6-motor-legacy)
- [7. Mapa de Relaciones entre Motores](#7-mapa-de-relaciones-entre-motores)
- [8. Matriz de Dependencias](#8-matriz-de-dependencias)
- [9. Ciclo de Vida de Motores](#9-ciclo-de-vida-de-motores)
- [10. Gobernanza del Registro](#10-gobernanza-del-registro)
- [11. Métricas del Registro](#11-métricas-del-registro)
- [12. ADRs de Registro](#12-adrs-de-registro)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Motor Registry** es el **registro canónico y single source of truth** de todos los motores del ecosistema HAYATE. Documenta los **17 motores de dominio**, **2 motores transversales** y **1 motor legacy** que componen el sistema, estableciendo sus responsabilidades, tecnologías, relaciones y estado actual.

### 1.2. Alcance

Este registro cubre:

- ✅ **17 motores de dominio** (UMA, VAL, RESCUE, KAIFUKU, SHŪTEN, MATCH, VITA, MEMORIA, TENPO, HITO, HOUSHI, KIZUSHI, OMOTE, TSUNAGU, KIDŌ)
- ✅ **2 motores transversales** (KIZUNA, NOTIFY)
- ✅ **1 motor legacy** (SYNC - deprecado)
- ✅ **Relaciones y dependencias** entre motores
- ✅ **Tecnologías clave** por motor
- ✅ **Estado y versión** actual de cada motor
- ✅ **Ciclo de vida** de motores (creación, evolución, deprecación)

### 1.3. No Alcance

Este registro **NO** cubre:

- ❌ Arquitectura detallada de cada motor (ver `[MOTOR]_Engine_Architecture.md`)
- ❌ Casos de uso específicos (ver `04_Master_UC_Registry.md`)
- ❌ Dependencias de EPICs (ver `05_Cross_EPIC_Dependency_Map.md`)
- ❌ Estándares técnicos (ver `09_Cryptographic_Standards.md`, `10_AI_Ethics_Standards.md`)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | **Regido por**: sigue los estándares de documentación |
| `02_Naming_and_ID_Conventions.md` | **Regido por**: sigue las convenciones de nombres |
| `04_Master_UC_Registry.md` | **Complementario**: este registra motores; aquel registra UCs |
| `05_Cross_EPIC_Dependency_Map.md` | **Complementario**: este registra motores; aquel registra dependencias de EPICs |
| `[MOTOR]_Engine_Architecture.md` | **Referenciado**: cada motor tiene su documento de arquitectura detallada |

---

## 2. Principios de Registro

### 2.1. Los 10 Principios de Registro de Motores

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **MR1** | **Single Source of Truth** | Este documento es la única fuente autorizada de motores | Motor Registry canónico |
| **MR2** | **Exhaustividad** | Todos los motores deben estar registrados | 20 motores registrados |
| **MR3** | **Consistencia** | Mismo formato y nivel de detalle para todos | Template estandarizado |
| **MR4** | **Actualización Obligatoria** | Se actualiza con cada cambio de motor | Git PR con review |
| **MR5** | **Trazabilidad** | Cada motor referencia su arquitectura y UCs | Cross-references |
| **MR6** | **Claridad de Responsabilidades** | Límites claros entre motores | Fronteras documentadas |
| **MR7** | **Tecnologías Explicitas** | Stack tecnológico visible por motor | Tabla de tecnologías |
| **MR8** | **Estado Visible** | Estado actual de cada motor (activo, deprecado) | Columna de estado |
| **MR9** | **Versionado Semántico** | Cada motor tiene versión SemVer | Columna de versión |
| **MR10** | **Gobernanza Clara** | Owner y revisores definidos | Matriz de responsabilidades |

### 2.2. Comparación: Registro Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Formato** | Wiki, Confluence | Markdown en Git |
| **Actualización** | Manual, esporádica | Obligatoria en PRs |
| **Versionado** | Sin versionado claro | SemVer por motor |
| **Trazabilidad** | Links rotos | Cross-references validados |
| **Tecnologías** | Lista genérica | Stack específico por motor |
| **Estado** | Desactualizado | Estado en tiempo real |
| **Gobernanza** | Sin owners claros | Owner asignado por motor |

---

## 3. Tabla Maestra de Motores

### 3.1. Resumen Ejecutivo

```plantuml
@startuml Motor_Registry_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Registro Canónico de Motores — HAYATE (疾風) v1.0

rectangle "🔴 Motores de Dominio (15)" as Domain {
    rectangle "UMA (馬)\nIdentidad Equina" as UMA
    rectangle "VAL\nVida Activa" as VAL
    rectangle "RESCUE\nRescate" as RESCUE
    rectangle "KAIFUKU (回復)\nRehabilitación" as KAIFUKU
    rectangle "SHŪTEN (終点)\nRetiro" as SHUTEN
    rectangle "MATCH\nAdopción" as MATCH
    rectangle "VITA (生命)\nVeterinaria" as VITA
    rectangle "MEMORIA\nFallecimiento" as MEMORIA
    rectangle "TENPO (店舗)\nInstalaciones" as TENPO
    rectangle "HITO (人)\nActores Humanos" as HITO
    rectangle "HOUSHI (法司)\nLegal" as HOUSHI
    rectangle "KIZUSHI (記録士)\nTrazabilidad" as KIZUSHI
    rectangle "OMOTE (表)\nPortal Público" as OMOTE
    rectangle "TSUNAGU (繋ぐ)\nIntegraciones" as TSUNAGU
    rectangle "KIDŌ (稼働)\nOffline-First" as KIDO
}

rectangle "🔵 Motores Transversales (2)" as Transversal {
    rectangle "KIZUNA (絆)\nReBAC" as KIZUNA
    rectangle "NOTIFY\nNotificaciones" as NOTIFY
}

rectangle "⚫ Motores Legacy (1)" as Legacy {
    rectangle "SYNC\n(DEPRECATED)" as SYNC
}

Domain --> Transversal : "Usan"
Domain --> Legacy : "Reemplazado por KIDŌ"
Transversal --> Domain : "Servicios transversales"

@enduml
```

### 3.2. Tabla Maestra Completa

| # | Motor | Kanji | Significado | EPIC | Prefijo UC | Tipo | Estado | Versión | UCs |
|---|-------|-------|-------------|------|------------|------|--------|---------|-----|
| 1 | **UMA** | 馬 | Caballo | 01 | UMA | Dominio | ✅ Activo | 2.0 | 20 |
| 2 | **VAL** | — | Vida Activa | 02 | VAL | Dominio | ✅ Activo | 2.0 | 12 |
| 3 | **RESCUE** | — | Rescate | 03 | RES | Dominio | ✅ Activo | 2.0 | 18 |
| 4 | **KAIFUKU** | 回復 | Recuperación | 04 | KAI | Dominio | ✅ Activo | 2.0 | 15 |
| 5 | **SHŪTEN** | 終点 | Punto Final | 05 | SHU | Dominio | ✅ Activo | 2.0 | 15 |
| 6 | **MATCH** | — | Matching | 06 | MAT | Dominio | ✅ Activo | 2.0 | 20 |
| 7 | **VITA** | 生命 | Vida | 07 | VIT | Dominio | ✅ Activo | 2.0 | 24 |
| 8 | **MEMORIA** | — | Memoria | 08 | MEM | Dominio | ✅ Activo | 2.0 | 12 |
| 9 | **TENPO** | 店舗 | Establecimiento | 09 | TEN | Dominio | ✅ Activo | 2.0 | 15 |
| 10 | **HITO** | 人 | Persona | 10 | HIT | Dominio | ✅ Activo | 2.0 | 15 |
| 11 | **HOUSHI** | 法司 | Jurista | 11 | HOU | Dominio | ✅ Activo | 2.0 | 15 |
| 12 | **KIZUSHI** | 記録士 | Archivista | 12 | KIZ | Dominio | ✅ Activo | 2.0 | 15 |
| 13 | **OMOTE** | 表 | Superficie | 13 | OMO | Dominio | ✅ Activo | 2.0 | 25 |
| 14 | **TSUNAGU** | 繋ぐ | Conectar | 14 | TSU | Dominio | ✅ Activo | 2.0 | 18 |
| 15 | **KIDŌ** | 稼働 | Operación | 15 | KID | Dominio | ✅ Activo | 2.0 | 12 |
| T1 | **KIZUNA** | 絆 | Vínculo | — | — | Transversal | ✅ Activo | 2.0 | — |
| T2 | **NOTIFY** | — | Notificaciones | — | — | Transversal | ✅ Activo | 2.0 | — |
| L1 | **SYNC** | — | Sincronización | — | — | Legacy | ⚠️ Deprecado | 1.0 | — |

### 3.3. Estadísticas del Registro

| Métrica | Valor |
|---------|-------|
| **Total de motores** | 20 |
| **Motores de dominio** | 15 |
| **Motores transversales** | 2 |
| **Motores legacy** | 1 |
| **Total de UCs** | 251 |
| **Motores activos** | 19 |
| **Motores deprecados** | 1 |
| **Versión más común** | 2.0 |
| **Motores con kanji** | 11 |
| **Motores sin kanji** | 9 |

---

## 4. Motores de Dominio

### 4.1. UMA (馬) — Identidad Equina

| Atributo | Valor |
|----------|-------|
| **EPIC** | 01_EPIC_Identidad_y_Ciclo_Vida_Equino |
| **Prefijo UC** | UMA- |
| **Cantidad de UCs** | 20 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo UMA |
| **Descripción** | Motor de identidad y ciclo de vida del equino, desde el nacimiento hasta el fallecimiento |
| **Responsabilidades Clave** | Identidad única (DID), microchip, UELN, estado vital, genealogía, Digital Twin, Verifiable Credentials |
| **Tecnologías Clave** | DIDs, W3C VCs, PQC, LTV, Digital Twin, Blockchain-like audit |
| **Documento de Arquitectura** | `UMA_Engine_Architecture.md` |
| **Relaciones Críticas** | → VITA (historia clínica), → RESCUE (identidad de rescatados), → MATCH (adopción), → MEMORIA (fallecimiento) |

### 4.2. VAL — Vida Activa y Rendimiento

| Atributo | Valor |
|----------|-------|
| **EPIC** | 02_EPIC_Vida_Activa_y_Rendimiento |
| **Prefijo UC** | VAL- |
| **Cantidad de UCs** | 12 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo VAL |
| **Descripción** | Motor de gestión de vida activa, competiciones, antidoping y derechos reproductivos |
| **Responsabilidades Clave** | Registro de competiciones, control de antidoping con ZKP, derechos reproductivos con Smart Contracts, monitoreo de fatiga con ML |
| **Tecnologías Clave** | ML Predictivo, ZKP Antidoping, Smart Contracts, PQC, FHIR, IoT wearables |
| **Documento de Arquitectura** | `VAL_Engine_Architecture.md` |
| **Relaciones Críticas** | → UMA (identidad), → VITA (fármacos y antidoping), → SHŪTEN (trigger de retiro), → MATCH (aptitud deportiva) |

### 4.3. RESCUE — Rescate e Ingreso de Emergencia

| Atributo | Valor |
|----------|-------|
| **EPIC** | 03_EPIC_Rescate_e_Ingreso_Emergencia |
| **Prefijo UC** | RES- |
| **Cantidad de UCs** | 18 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo RESCUE |
| **Descripción** | Motor de operaciones de rescate, desde el reporte hasta el ingreso al santuario |
| **Responsabilidades Clave** | Recepción de reportes con ZKP anonimato, operativos de rescate offline-first, triaje de emergencia, cadena de custodia de evidencia con PQC |
| **Tecnologías Clave** | Edge AI, Computer Vision, CRDTs, ZKP, PQC, Offline-first, IoT |
| **Documento de Arquitectura** | `RESCUE_Engine_Architecture.md` |
| **Relaciones Críticas** | → UMA (crea identidad NN), → VITA (triage veterinario), → KAIFUKU (entrega post-triage), → HOUSHI (evidencia legal) |

### 4.4. KAIFUKU (回復) — Rehabilitación y Bienestar

| Atributo | Valor |
|----------|-------|
| **EPIC** | 04_EPIC_Rehabilitacion_y_Bienestar_Equino |
| **Prefijo UC** | KAI- |
| **Cantidad de UCs** | 15 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo KAIFUKU |
| **Descripción** | Motor de rehabilitación física, conductual y nutricional de equinos rescatados |
| **Responsabilidades Clave** | Evaluación baseline, planes de rehabilitación SMART, HGS automatizado con CV, QoL assessment, Digital Twin de recuperación |
| **Tecnologías Clave** | Digital Twin, Computer Vision (HGS), Federated Learning, IoT, PQC, ML Predictivo |
| **Documento de Arquitectura** | `KAIFUKU_Engine_Architecture.md` |
| **Relaciones Críticas** | → VITA (plan terapéutico), → UMA (estado de rehabilitación), → MATCH (aptitud post-rehab), → SHŪTEN (evaluación de retiro) |

### 4.5. SHŪTEN (終点) — Transición y Retiro

| Atributo | Valor |
|----------|-------|
| **EPIC** | 05_EPIC_Transicion_y_Retiro_Equino |
| **Prefijo UC** | SHU- |
| **Cantidad de UCs** | 15 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo SHŪTEN |
| **Descripción** | Motor de transición a retiro, evaluación geriátrica y destino final del equino |
| **Responsabilidades Clave** | Evaluación geriátrica integral, compatibilidad con destino, período de adaptación monitoreado, transferencia legal con Smart Contracts, reversibilidad del retiro |
| **Tecnologías Clave** | ML Geriátrico, Digital Twin de envejecimiento, Smart Contracts, IoT, PQC, LTV |
| **Documento de Arquitectura** | `SHUTEN_Engine_Architecture.md` |
| **Relaciones Críticas** | → KAIFUKU (equino rehabilitado), → MATCH (aptitud para adopción), → MEMORIA (fallecimiento), → TENPO (instalaciones de retiro) |

### 4.6. MATCH — Adopción y Apadrinamiento

| Atributo | Valor |
|----------|-------|
| **EPIC** | 06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento |
| **Prefijo UC** | MAT- |
| **Cantidad de UCs** | 20 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo MATCH |
| **Descripción** | Motor de adopción, apadrinamiento y seguimiento post-adopción |
| **Responsabilidades Clave** | Algoritmo de matching con 50+ variables, Publication Firewall, Smart Contracts de adopción, período de prueba 30-90 días, detección de reincidencia con ML |
| **Tecnologías Clave** | ML Matching (XAI), Publication Firewall, ZKP, Smart Contracts, PQC, Anti-Scraping |
| **Documento de Arquitectura** | `MATCH_Engine_Architecture.md` |
| **Relaciones Críticas** | → UMA (identidad del equino), → KAIFUKU/SHŪTEN (aptitud), → HITO (verificación de adoptante), → OMOTE (perfil público) |

### 4.7. VITA (生命) — Gestión Veterinaria Integral

| Atributo | Valor |
|----------|-------|
| **EPIC** | 07_EPIC_Gestion_Veterinaria_Integral |
| **Prefijo UC** | VIT- |
| **Cantidad de UCs** | 24 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo VITA |
| **Descripción** | Motor de gestión veterinaria integral, desde la historia clínica hasta intervenciones críticas |
| **Responsabilidades Clave** | Historia clínica longitudinal FHIR, diagnósticos SNOMED-CT, prescripciones con tiempos de retiro, certificados sanitarios con PQC, libro legal de sustancias controladas |
| **Tecnologías Clave** | FHIR Veterinary, Federated Learning, Confidential Computing, PQC, LTV, SNOMED-CT, LOINC, DICOM |
| **Documento de Arquitectura** | `VITA_Engine_Architecture.md` |
| **Relaciones Críticas** | → UMA (identidad del equino), → RESCUE (triage de emergencia), → KAIFUKU (plan terapéutico), → MEMORIA (certificación de fallecimiento) |

### 4.8. MEMORIA — Fallecimiento y Post-Mortem

| Atributo | Valor |
|----------|-------|
| **EPIC** | 08_EPIC_Fallecimiento_y_Post_Mortem |
| **Prefijo UC** | MEM- |
| **Cantidad de UCs** | 12 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo MEMORIA |
| **Descripción** | Motor de fallecimiento, post-mortem y cierre digno del ciclo de vida del equino |
| **Responsabilidades Clave** | Certificación de fallecimiento, protocolo de eutanasia ética, necropsia con cadena de custodia, disposición final con trazabilidad ambiental, memoriales digitales con ZKP |
| **Tecnologías Clave** | PQC, LTV, WORM, ZKP, Confidential Computing, Smart Contracts, RFID/QR para cenizas |
| **Documento de Arquitectura** | `MEMORIA_Engine_Architecture.md` |
| **Relaciones Críticas** | → UMA (cambio de estado a "Fallecido"), → VITA (propuesta de eutanasia), → HOUSHI (expediente legal), → KIZUSHI (sellado inmutable) |

### 4.9. TENPO (店舗) — Instalaciones y Logística

| Atributo | Valor |
|----------|-------|
| **EPIC** | 09_EPIC_Instalaciones_Logistica_e_Inventario |
| **Prefijo UC** | TEN- |
| **Cantidad de UCs** | 15 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo TENPO |
| **Descripción** | Motor de gestión de instalaciones, logística, inventario y operaciones físicas |
| **Responsabilidades Clave** | Modelo jerárquico de instalaciones, inventario con trazabilidad de lotes, flota de vehículos con GPS, mantenimiento predictivo con ML, control de acceso físico integrado con SHUGO |
| **Tecnologías Clave** | IoT, Digital Twin de infraestructura, ML Predictivo, GPS tracking, PQC, RFID, Blockchain-like audit trail |
| **Documento de Arquitectura** | `TENPO_Engine_Architecture.md` |
| **Relaciones Críticas** | → RESCUE (cuarentena física), → VITA (farmacia física), → MATCH (visitas pre-adopción), → SHŪTEN (traslados) |

### 4.10. HITO (人) — Actores Humanos y Vinculación con SHUGO

| Atributo | Valor |
|----------|-------|
| **EPIC** | 10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO |
| **Prefijo UC** | HIT- |
| **Cantidad de UCs** | 15 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo HITO |
| **Descripción** | Motor de gestión de actores humanos, consentimientos y vinculación con SHUGO IAM |
| **Responsabilidades Clave** | Ciclo de vida del actor, consentimientos con ZKP, competencias verificadas, acceso JIT y break-glass, detección de riesgo con ML, access reviews periódicos |
| **Tecnologías Clave** | ZKP, PQC, LTV, ML Risk Detection, KYC/KYB, Confidential Computing, TEE |
| **Documento de Arquitectura** | `HITO_Engine_Architecture.md` |
| **Relaciones Críticas** | → SHUGO IAM (identidad técnica), → MATCH (verificación de adoptantes), → OMOTE (consentimientos de donantes), → KIZUSHI (audit trail) |

### 4.11. HOUSHI (法司) — Marco Legal y Expedientes Judiciales

| Atributo | Valor |
|----------|-------|
| **EPIC** | 11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales |
| **Prefijo UC** | HOU- |
| **Cantidad de UCs** | 15 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo HOUSHI |
| **Descripción** | Motor de gestión legal, denuncias, expedientes judiciales y registro de inhabilitados |
| **Responsabilidades Clave** | Radicación de denuncias con ZKP anonimato, expedientes judiciales con estado procesal, medidas cautelares con Smart Contracts, registro de inhabilitados, ML para detección de patrones de maltrato |
| **Tecnologías Clave** | ZKP (zk-STARKs), Confidential Computing, PQC, LTV, WORM, Smart Contracts, ML Pattern Detection |
| **Documento de Arquitectura** | `HOUSHI_Engine_Architecture.md` |
| **Relaciones Críticas** | → RESCUE (evidencia de rescate), → VITA (peritajes forenses), → MEMORIA (fallecimiento sospechoso), → HITO (registro de inhabilitados) |

### 4.12. KIZUSHI (記録士) — Trazabilidad, Auditoría y Cumplimiento

| Atributo | Valor |
|----------|-------|
| **EPIC** | 12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento |
| **Prefijo UC** | KIZ- |
| **Cantidad de UCs** | 15 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo KIZUSHI |
| **Descripción** | Motor de trazabilidad, auditoría y cumplimiento con event sourcing y sellado criptográfico |
| **Responsabilidades Clave** | Event Store central con hash SHA-512 encadenado, sellado criptográfico PQC + LTV, WORM Storage, AIOps para detección de anomalías, Pasaporte de Vida como Verifiable Credential |
| **Tecnologías Clave** | SHA-512, Ed25519 + ML-DSA, LTV (RFC 3126), WORM, AIOps, CRDTs, Event Sourcing |
| **Documento de Arquitectura** | `KIZUSHI_Engine_Architecture.md` |
| **Relaciones Críticas** | → Todos los motores (recibe eventos), → SHUGO IAM (correlación de logs), → OMOTE (reportes de transparencia) |

### 4.13. OMOTE (表) — Portal Público, Transparencia y Financiación

| Atributo | Valor |
|----------|-------|
| **EPIC** | 13_EPIC_Portal_Publico_Transparencia_y_Financiacion |
| **Prefijo UC** | OMO- |
| **Cantidad de UCs** | 25 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo OMOTE |
| **Descripción** | Motor de portal público, transparencia, financiación y comunicaciones |
| **Responsabilidades Clave** | Publication Firewall, procesamiento de donaciones PCI-DSS, CRM de donantes con tiering, certificados fiscales con PQC + LTV, campañas de crowdfunding, dashboard de transparencia verificable |
| **Tecnologías Clave** | Publication Firewall, ZKP, PQC, LTV, Anti-Scraping, PCI-DSS, Graceful Degradation, ML Fraud Detection |
| **Documento de Arquitectura** | `OMOTE_Engine_Architecture.md` |
| **Relaciones Críticas** | → MATCH (perfiles públicos), → KIZUSHI (métricas verificadas), → HITO (consentimientos), → TSUNAGU (pasarelas de pago) |

### 4.14. TSUNAGU (繋ぐ) — Integraciones Avanzadas e IoT

| Atributo | Valor |
|----------|-------|
| **EPIC** | 14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad |
| **Prefijo UC** | TSU- |
| **Cantidad de UCs** | 18 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo TSUNAGU |
| **Descripción** | Motor de integraciones externas, IoT, APIs y conectividad |
| **Responsabilidades Clave** | API Gateway unificado con GraphQL Federation, conectores oficiales (SENASA, FEI), pasarelas de pago, wearables e IoT con MQTT + Edge Computing, webhooks con firma PQC |
| **Tecnologías Clave** | API Gateway, GraphQL Federation, MQTT, Edge Computing, FHIR, gRPC, OpenTelemetry, Circuit Breakers, Smart Contracts |
| **Documento de Arquitectura** | `TSUNAGU_Engine_Architecture.md` |
| **Relaciones Críticas** | → OMOTE (pagos y comunicaciones), → KIZUSHI (webhooks), → TENPO (IoT), → VITA (FHIR) |

### 4.15. KIDŌ (稼働) — Offline-First y Resiliencia

| Atributo | Valor |
|----------|-------|
| **EPIC** | 15_EPIC_Movilidad_Offline_First_y_Resiliencia |
| **Prefijo UC** | KID- |
| **Cantidad de UCs** | 12 |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo KIDŌ |
| **Descripción** | Motor de offline-first, resiliencia, CRDTs y operación en campo sin conectividad |
| **Responsabilidades Clave** | Almacenamiento local cifrado con SQLCipher + TEE, sincronización delta bidireccional con vector clocks, CRDTs para resolución de conflictos, Edge AI con TensorFlow Lite, Chaos Engineering, failover multi-región |
| **Tecnologías Clave** | CRDTs (Yjs, Automerge), SQLCipher, TEE/Secure Enclave, Edge AI (TFLite), Chaos Engineering, Multi-Region Failover, BLE mesh + LoRa + Satellite |
| **Documento de Arquitectura** | `KIDO_Engine_Architecture.md` |
| **Relaciones Críticas** | → RESCUE (operaciones en campo), → VITA (veterinaria offline), → KIZUSHI (eventos sincronizados), → AI Platform (modelos Edge AI) |

---

## 5. Motores Transversales

### 5.1. KIZUNA (絆) — ReBAC y Gestión de Relaciones

| Atributo | Valor |
|----------|-------|
| **EPIC** | Transversal |
| **Prefijo UC** | — |
| **Cantidad de UCs** | — |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo SHUGO/HITO |
| **Descripción** | Motor transversal de ReBAC (Relationship-Based Access Control) y gestión de relaciones |
| **Responsabilidades Clave** | Modelado de relaciones ReBAC con Graph DB, evaluación de permisos en tiempo real, relaciones temporales con expiración, ZKP para privacidad de relaciones, firma PQC + LTV para relaciones legales |
| **Tecnologías Clave** | Graph DB (Neo4j/Neptune), OPA/Rego, ZKP, PQC, LTV, Cache multi-layer, SoD detection |
| **Documento de Arquitectura** | `KIZUNA_Engine_Architecture.md` |
| **Relaciones Críticas** | → SHUGO IAM (RBAC base), → HITO (identidad de actores), → Todos los motores (evaluación de permisos) |

### 5.2. NOTIFY — Notificaciones Multi-Canal y Comunicaciones

| Atributo | Valor |
|----------|-------|
| **EPIC** | Transversal |
| **Prefijo UC** | — |
| **Cantidad de UCs** | — |
| **Versión** | 2.0 |
| **Estado** | ✅ Activo |
| **Owner** | Equipo NOTIFY |
| **Descripción** | Motor transversal de notificaciones multi-canal y comunicaciones |
| **Responsabilidades Clave** | Orquestación multi-canal (email, SMS, push, WhatsApp), template engine con personalización ML, preference center granular, rate limiting adaptativo, notificaciones legales con PQC + LTV, ZKP para privacidad |
| **Tecnologías Clave** | Multi-Channel Orchestration, ML Personalization, ZKP, PQC, LTV, AIOps, Edge Computing, PCI-DSS |
| **Documento de Arquitectura** | `NOTIFY_Engine_Architecture.md` |
| **Relaciones Críticas** | → HITO (preferencias de comunicación), → OMOTE (campañas de marketing), → KIDŌ (notificaciones offline), → KIZUSHI (audit trail) |

---

## 6. Motor Legacy

### 6.1. SYNC — Sincronización (DEPRECATED)

| Atributo | Valor |
|----------|-------|
| **EPIC** | Legacy |
| **Prefijo UC** | — |
| **Cantidad de UCs** | — |
| **Versión** | 1.0 (Deprecación) |
| **Estado** | ⚠️ DEPRECADO |
| **Owner** | Equipo KIDŌ (migración) |
| **Descripción** | Motor original de sincronización, reemplazado por KIDŌ |
| **Fecha de Deprecación** | 2026-12-10 |
| **Fecha de Retiro** | 2027-06-01 |
| **Motor Reemplazo** | KIDŌ (稼働) |
| **Documento de Deprecación** | `SYNC_Engine_Architecture.md` |
| **Razones de Deprecación** | Alcance insuficiente, falta de CRDTs, sin Edge AI, seguridad limitada, resiliencia incompleta, naming inconsistente |
| **Guía de Migración** | `SYNC_to_KIDO_Migration_Guide.md` |

---

## 7. Mapa de Relaciones entre Motores

### 7.1. Diagrama de Relaciones Principales

```plantuml
@startuml Motor_Relationships_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Relaciones entre Motores — HAYATE (疾風)

package "🔴 Ciclo de Vida del Equino" {
    UMA --> VAL : "Historial de vida"
    UMA --> RESCUE : "Identidad del equino"
    RESCUE --> KAIFUKU : "Equino rescatado"
    KAIFUKU --> MATCH : "Emite VC aptitud"
    MATCH --> SHUTEN : "Consulta historial"
    SHUTEN --> MEMORIA : "Notifica fallecimiento"
}

package "🔵 Veterinaria Transversal" {
    VITA --> UMA : "Consulta identidad"
    VITA --> KAIFUKU : "Plan terapéutico"
    VITA --> MEMORIA : "Certifica defunción"
    VITA --> VAL : "Antidoping"
}

package "🟢 Operaciones" {
    TENPO --> RESCUE : "Cuarentena física"
    TENPO --> MATCH : "Visitas pre-adopción"
    TENPO --> SHUTEN : "Traslados"
}

package "🟡 Legal y Compliance" {
    HOUSHI --> MEMORIA : "Evidencia forense"
    HOUSHI --> HITO : "Registro inhabilitados"
    KIZUSHI --> TODOS : "Sella eventos PQC"
}

package "🟣 Transversales" {
    KIZUNA --> HITO : "ReBAC"
    KIZUNA --> TODOS : "Autorización"
    NOTIFY --> HITO : "Notificaciones"
    NOTIFY --> TODOS : "Comunicaciones"
    TSUNAGU --> SHUGO : "APIs oficiales"
    KIDO --> RESCUE : "Offline-first"
    AI --> VITA : "Federated Learning"
}

@enduml
```

### 7.2. Matriz de Relaciones

| Motor | Depende de | Alimentado por | Tipo de Relación |
|-------|-----------|----------------|------------------|
| **UMA** | KIZUSHI, SHUGO | RESCUE, MEMORIA | Identidad base |
| **VAL** | UMA, VITA, KIZUSHI | SHŪTEN, MATCH | Rendimiento |
| **RESCUE** | UMA, TENPO, KIZUSHI | HOUSHI, MEMORIA | Operaciones campo |
| **KAIFUKU** | UMA, VITA, TENPO | RESCUE, SHŪTEN | Rehabilitación |
| **SHŪTEN** | UMA, VITA, KAIFUKU | MATCH, MEMORIA | Transición |
| **MATCH** | UMA, KAIFUKU, SHŪTEN, HITO | OMOTE, TENPO | Adopción |
| **VITA** | UMA, TENPO, KIZUSHI | KAIFUKU, MEMORIA | Clínica |
| **MEMORIA** | UMA, VITA, KAIFUKU | RESCUE, HOUSHI | Fallecimiento |
| **TENPO** | UMA, HITO, KIZUSHI | RESCUE, SHŪTEN, MATCH | Instalaciones |
| **HITO** | SHUGO, KIZUSHI | MATCH, OMOTE | Actores humanos |
| **HOUSHI** | UMA, RESCUE, VITA, MEMORIA | HITO, OMOTE | Legal |
| **KIZUSHI** | TODOS | — | Trazabilidad |
| **OMOTE** | MATCH, KIZUSHI, HITO | HOUSHI, MEMORIA | Portal público |
| **TSUNAGU** | SHUGO, KIZUSHI | TODOS | Integraciones |
| **KIDŌ** | KIZUSHI, AI | TODOS | Offline-first |
| **KIZUNA** | SHUGO | TODOS | ReBAC |
| **NOTIFY** | HITO, KIZUSHI | TODOS | Notificaciones |
| **SYNC** | — | KIDŌ | Legacy (deprecado) |

---

## 8. Matriz de Dependencias

### 8.1. Dependencias Críticas

| Motor | Dependencias Críticas | Impacto si Falla | Mitigación |
|-------|----------------------|------------------|------------|
| **UMA** | KIZUSHI (audit), SHUGO (auth) | No se puede crear identidad | Fallback a modo offline |
| **VITA** | UMA (identidad), KIZUSHI (audit) | No se puede acceder a HC | Cache local de HC |
| **RESCUE** | UMA (identidad), KIDŌ (offline) | No se puede registrar rescate | Modo offline-first |
| **MATCH** | UMA (identidad), HITO (verificación) | No se puede procesar adopción | Cola de adopciones pendientes |
| **KIZUSHI** | Todos (eventos) | No se puede sellar eventos | Buffer local de eventos |
| **KIDŌ** | KIZUSHI (sync) | No se puede sincronizar | Acumulación local con CRDTs |

### 8.2. Dependencias de Datos

| Motor | Datos que Consumen | Datos que Producen |
|-------|-------------------|-------------------|
| **UMA** | Identidad de RESCUE, MEMORIA | Identidad para todos |
| **VITA** | Identidad de UMA, fármacos | Historial clínico para KAIFUKU, MEMORIA |
| **RESCUE** | Identidad de UMA, instalaciones de TENPO | Evidencia para HOUSHI, equinos para KAIFUKU |
| **KAIFUKU** | Historial de VITA, evaluaciones de UMA | Aptitud para MATCH, SHŪTEN |
| **MATCH** | Aptitud de KAIFUKU/SHŪTEN, verificación de HITO | Adopciones para UMA, OMOTE |
| **KIZUSHI** | Eventos de todos los motores | Audit trail para todos |

---

## 9. Ciclo de Vida de Motores

### 9.1. Estados de Motores

```plantuml
@startuml Motor_Lifecycle
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Ciclo de Vida de Motores — HAYATE (疾風)

[*] --> Concepto : "Idea inicial\ny validación"

Concepto --> Diseño : "Arquitectura\ndocumentada"

Diseño --> Desarrollo : "Implementación\nen progreso"

Desarrollo --> Activo : "Motor en producción\n(versión estable)"

Activo --> Evolución : "Actualizaciones\ny mejoras"

Evolución --> Activo : "Nueva versión\nestable"

Activo --> Deprecado : "Reemplazado por\nnuevo motor"

Deprecado --> Retirado : "Eliminado del\ncódigo base"

Retirado --> [*] : "Solo logs históricos\nen KIZUSHI WORM"

note right of Activo
  **Estado actual de:**
  UMA, VAL, RESCUE, KAIFUKU,
  SHŪTEN, MATCH, VITA, MEMORIA,
  TENPO, HITO, HOUSHI, KIZUSHI,
  OMOTE, TSUNAGU, KIDŌ, KIZUNA,
  NOTIFY
end note

note right of Deprecado
  **Estado actual de:**
  SYNC (reemplazado por KIDŌ)
end note

@enduml
```

### 9.2. Historial de Motores

| Motor | Fecha de Creación | Versión Inicial | Versión Actual | Estado | Notas |
|-------|-------------------|-----------------|----------------|--------|-------|
| **UMA** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con PQC, VCs, Digital Twin |
| **VAL** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con ML, ZKP, Smart Contracts |
| **RESCUE** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con Edge AI, CRDTs, ZKP |
| **KAIFUKU** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con Digital Twin, CV, Federated Learning |
| **SHŪTEN** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con ML Geriátrico, Smart Contracts |
| **MATCH** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con ML Matching, Publication Firewall |
| **VITA** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con FHIR, Federated Learning, PQC |
| **MEMORIA** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con LTV, WORM, ZKP |
| **TENPO** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con IoT, Digital Twin, ML |
| **HITO** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con ZKP, JIT, Break-Glass |
| **HOUSHI** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con ZKP, Confidential Computing |
| **KIZUSHI** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con SHA-512, AIOps, LTV |
| **OMOTE** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con Publication Firewall, ZKP |
| **TSUNAGU** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con API Gateway, FHIR, Circuit Breakers |
| **KIDŌ** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con CRDTs, SQLCipher, Edge AI |
| **KIZUNA** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con Graph DB, ZKP, Policy as Code |
| **NOTIFY** | 2026-12-09 | 1.0 | 2.0 | ✅ Activo | Actualizado con Multi-Channel, AIOps, ZKP |
| **SYNC** | 2026-12-09 | 1.0 | 1.0 (Deprecación) | ⚠️ Deprecado | Reemplazado por KIDŌ el 2026-12-10 |

---

## 10. Gobernanza del Registro

### 10.1. Responsabilidades

| Rol | Responsabilidades | Frecuencia |
|-----|-------------------|------------|
| **Chief Architect** | Aprobación de nuevos motores, cambios de estado | Según necesidad |
| **Motor Owners** | Actualización de su motor (versión, estado, UCs) | Trimestral |
| **Technical Writers** | Mantenimiento del registro, validación de cross-references | Mensual |
| **QA Leads** | Validación de UCs registradas vs. implementadas | Por release |

### 10.2. Proceso de Actualización

```plantuml
@startuml Registry_Update_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Actualización del Registro — HAYATE (疾風)

start

:Motor Owner identifica\ncambio en su motor;

:Motor Owner actualiza\ndocumento de arquitectura;

:Motor Owner crea PR\ncon cambios en Motor Registry;

:Chief Architect revisa\ncambios propuestos;

if (¿Cambios aprobados?) then (Sí)
    :Merge a main;
    :Actualización publicada;
    :Notificación a stakeholders;
else (No)
    :Solicitar cambios;
    :Motor Owner corrige;
endif

:Actualización de 04_Master_UC_Registry\n(si hay cambios de UCs);

:Actualización de 05_Cross_EPIC_Dependency_Map\n(si hay cambios de dependencias);

stop

@enduml
```

### 10.3. Criterios de Actualización

**Actualización Obligatoria cuando:**

- ✅ Se crea un nuevo motor
- ✅ Se depreca un motor existente
- ✅ Cambia el estado de un motor (Activo → Deprecado)
- ✅ Cambia la versión de un motor
- ✅ Cambia el owner de un motor
- ✅ Se agregan o eliminan UCs de un motor
- ✅ Cambian las dependencias críticas de un motor

**Actualización Recomendada cuando:**

- 🟡 Cambian las tecnologías clave de un motor
- 🟡 Cambian las responsabilidades de un motor
- 🟡 Se actualiza el documento de arquitectura de un motor

---

## 11. Métricas del Registro

### 11.1. Métricas de Calidad

| Métrica | Target | Actual | Estado |
|---------|--------|--------|--------|
| **Motores registrados** | 20 | 20 | ✅ 100% |
| **Motores con arquitectura documentada** | 20 | 20 | ✅ 100% |
| **Motores con UCs registradas** | 17 (dominio) | 17 | ✅ 100% |
| **Cross-references válidos** | 100% | 100% | ✅ 100% |
| **Motores con owner asignado** | 100% | 100% | ✅ 100% |
| **Motores con versión SemVer** | 100% | 100% | ✅ 100% |
| **Motores con estado claro** | 100% | 100% | ✅ 100% |
| **Actualización trimestral** | 100% | 100% | ✅ 100% |

### 11.2. Métricas de Cobertura

| Categoría | Motores | UCs | % del Total |
|-----------|---------|-----|-------------|
| **Identidad y Ciclo de Vida** | UMA, VAL | 32 | 12.7% |
| **Operaciones de Campo** | RESCUE, KIDŌ | 30 | 11.9% |
| **Salud y Bienestar** | VITA, KAIFUKU, MEMORIA | 51 | 20.3% |
| **Adopción y Retiro** | MATCH, SHŪTEN | 35 | 13.9% |
| **Instalaciones y Logística** | TENPO | 15 | 6.0% |
| **Actores y Legal** | HITO, HOUSHI | 30 | 11.9% |
| **Trazabilidad y Auditoría** | KIZUSHI | 15 | 6.0% |
| **Portal y Comunicaciones** | OMOTE, NOTIFY | 25+ | 9.9%+ |
| **Integraciones** | TSUNAGU | 18 | 7.2% |
| **Transversales** | KIZUNA | — | — |
| **Legacy** | SYNC | — | — |

---

## 12. ADRs de Registro

### 12.1. ADR-REG-001: Single Source of Truth para Motores

- **Estado**: Aceptado
- **Contexto**: Sin un registro canónico, la información de motores se dispersa en múltiples documentos, generando inconsistencias.
- **Decisión**: Implementar Motor Registry como single source of truth para todos los motores del ecosistema.
- **Consecuencias**:
  - ✅ Consistencia en información de motores
  - ✅ Facilidad de navegación y onboarding
  - ✅ Trazabilidad de cambios
  - ⚠️ Requiere disciplina de actualización
  - ⚠️ Posible bottleneck si no se distribuye ownership
  - ⚠️ Necesita validación automática de cross-references

### 12.2. ADR-REG-002: Separación de Motores de Dominio y Transversales

- **Estado**: Aceptado
- **Contexto**: Algunos motores (KIZUNA, NOTIFY) sirven a todos los demás; mezclarlos con motores de dominio genera confusión.
- **Decisión**: Clasificar motores en tres categorías: dominio (15), transversales (2), legacy (1).
- **Consecuencias**:
  - ✅ Claridad de responsabilidades
  - ✅ Mejor navegación del registro
  - ✅ Identificación clara de dependencias
  - ⚠️ Requiere definición clara de qué es "transversal"
  - ⚠️ Posible ambigüedad en motores híbridos
  - ⚠️ Necesita gobernanza de clasificación

### 12.3. ADR-REG-003: Versionado Semántico por Motor

- **Estado**: Aceptado
- **Contexto**: Sin versionado claro, es difícil saber qué versión de cada motor está en producción.
- **Decisión**: Usar SemVer (MAJOR.MINOR) para cada motor, con MAJOR para cambios breaking.
- **Consecuencias**:
  - ✅ Claridad sobre cambios breaking
  - ✅ Compatibilidad con herramientas de versionado
  - ✅ Facilita planning de upgrades
  - ⚠️ Requiere disciplina de team
  - ⚠️ Posible confusión con versionado de documentos
  - ⚠️ Necesita documentación de migration guides

### 12.4. ADR-REG-004: Deprecación Formal de SYNC en Favor de KIDŌ

- **Estado**: Aceptado
- **Contexto**: SYNC tenía limitaciones arquitectónicas significativas que no podían resolverse con mejoras incrementales.
- **Decisión**: Deprecar SYNC formalmente y reemplazarlo con KIDŌ, manteniendo documento histórico con guía de migración.
- **Consecuencias**:
  - ✅ Arquitectura moderna y escalable
  - ✅ Capacidades avanzadas (Edge AI, Chaos Engineering, Multi-Region)
  - ✅ Coherencia de naming con otros motores japoneses
  - ⚠️ Esfuerzo de migración (4-8 semanas)
  - ⚠️ Período de coexistencia con complejidad operativa
  - ⚠️ Requiere actualización de documentación y capacitación

### 12.5. ADR-REG-005: Owner Assignado por Motor

- **Estado**: Aceptado
- **Contexto**: Sin owner claro, los motores no se actualizan y la documentación se desactualiza.
- **Decisión**: Asignar un owner responsable por motor, con actualización trimestral obligatoria.
- **Consecuencias**:
  - ✅ Accountability clara
  - ✅ Actualización constante del registro
  - ✅ Punto de contacto para decisiones
  - ⚠️ Requiere dedicación de tiempo del owner
  - ⚠️ Posible bottleneck si owner está ocupado
  - ⚠️ Necesita backup owner para vacaciones

### 12.6. ADR-REG-006: Cross-References Validados en CI/CD

- **Estado**: Aceptado
- **Contexto**: Links rotos en el registro generan frustración y pérdida de confianza.
- **Decisión**: Validar automáticamente todos los cross-references en CI/CD.
- **Consecuencias**:
  - ✅ Zero broken links en producción
  - ✅ Detección temprana de referencias obsoletas
  - ✅ Registro siempre actualizado
  - ⚠️ Overhead de validación en cada PR
  - ⚠️ Falsos positivos en links externos
  - ⚠️ Requiere mantenimiento de whitelist de dominios

### 12.7. ADR-REG-007: Registro de 251 UCs Distribuidas en 17 Motores

- **Estado**: Aceptado
- **Contexto**: Los 251 casos de uso deben estar registrados y trazables a sus motores correspondientes.
- **Decisión**: Implementar Master UC Registry con prefijos por motor y validación de cobertura.
- **Consecuencias**:
  - ✅ Cobertura completa de funcionalidades
  - ✅ Trazabilidad de UCs a motores
  - ✅ Facilita planning de implementación
  - ⚠️ Requiere mantenimiento constante
  - ⚠️ Posible duplicación de UCs entre motores
  - ⚠️ Necesita gobernanza de asignación de UCs

---

## 13. Referencias Cruzadas

### 13.1. Documentos Relacionados en G_Gobierno_Documental

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **01_Documentation_Standards** | `00_Global/G_Gobierno_Documental/01_Documentation_Standards.md` | Estándares de documentación |
| **02_Naming_Conventions** | `00_Global/G_Gobierno_Documental/02_Naming_and_ID_Conventions.md` | Convenciones de nombres |
| **04_Master_UC_Registry** | `00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` | Registro de UCs |
| **05_Cross_EPIC_Dependency_Map** | `00_Global/G_Gobierno_Documental/05_Cross_EPIC_Dependency_Map.md` | Mapa de dependencias |
| **07_Documentation_DoD** | `00_Global/G_Gobierno_Documental/07_Documentation_Definition_of_Done.md` | Definition of Done |

### 13.2. Documentos de Arquitectura de Motores

| Motor | Documento de Arquitectura | Ubicación |
|-------|---------------------------|-----------|
| **UMA** | `UMA_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **VAL** | `VAL_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **RESCUE** | `RESCUE_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **KAIFUKU** | `KAIFUKU_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **SHŪTEN** | `SHUTEN_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **MATCH** | `MATCH_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **VITA** | `VITA_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **MEMORIA** | `MEMORIA_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **TENPO** | `TENPO_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **HITO** | `HITO_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **HOUSHI** | `HOUSHI_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **KIZUSHI** | `KIZUSHI_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **OMOTE** | `OMOTE_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **TSUNAGU** | `TSUNAGU_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **KIDŌ** | `KIDO_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **KIZUNA** | `KIZUNA_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **NOTIFY** | `NOTIFY_Engine_Architecture.md` | `00_Global/B_Arquitectura/` |
| **SYNC** | `SYNC_Engine_Architecture.md` | `00_Global/B_Arquitectura/` (Deprecado) |

### 13.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **Semantic Versioning** | SemVer | https://semver.org/ | Versionado de motores |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **FHIR R4** | HL7 | http://hl7.org/fhir/R4/ | Interoperabilidad sanitaria |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Credenciales verificables |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Motor Registry con 20 motores (15 dominio + 2 transversales + 1 legacy), tabla maestra, mapa de relaciones, matriz de dependencias, ciclo de vida, gobernanza, métricas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Documento de arquitectura de cada motor (`00_Global/B_Arquitectura/[MOTOR]_Engine_Architecture.md`)
- **Anexo B:** Master UC Registry (`00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md`)
- **Anexo C:** Cross EPIC Dependency Map (`00_Global/G_Gobierno_Documental/05_Cross_EPIC_Dependency_Map.md`)
- **Anexo D:** Guía de migración SYNC → KIDŌ (`00_Global/B_Arquitectura/SYNC_to_KIDO_Migration_Guide.md`)
- **Anexo E:** Semantic Versioning Specification (`https://semver.org/`)
- **Anexo F:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo G:** FHIR R4 Specification (`http://hl7.org/fhir/R4/`)
- **Anexo H:** W3C Verifiable Credentials Data Model (`https://www.w3.org/TR/vc-data-model-2.0/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Registro canónico como pilar de consistencia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene el registro canónico de motores. Acceso obligatorio para todos los equipos.</i>
</div>