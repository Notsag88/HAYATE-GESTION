# 01_Requirements_Specification — Especificación de Requisitos del Caso de Uso UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Tech Leads, QA Leads, Security Engineers, DPO, Legal Counsel, ML Engineers, Ethics Board y auditores de calidad  
> **Estándar de Referencia:** IEEE 830 / ISO/IEC/IEEE 29148 (Software Requirements Specification), ISO/IEC 25010 (Quality Models), NIST AI RMF (AI Risk Management Framework), IEEE 7010 (Well-being Metrics for AI), GDPR Art. 22 (Automated Decision-Making), Ley 14.346, SENASA Res. 211/2019  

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
- [14. Requisitos de Ética en IA](#14-requisitos-de-ética-en-ia)
- [15. Restricciones y Supuestos](#15-restricciones-y-supuestos)
- [16. Dependencias](#16-dependencias)
- [17. Criterios de Aceptación (Alto Nivel)](#17-criterios-de-aceptación-alto-nivel)
- [18. Out of Scope](#18-out-of-scope)
- [19. Trazabilidad](#19-trazabilidad)
- [20. ADRs del UC](#20-adrs-del-uc)
- [21. Riesgos Específicos del UC](#21-riesgos-específicos-del-uc)
- [22. Estimación de Esfuerzo](#22-estimación-de-esfuerzo)
- [23. Referencias Cruzadas](#23-referencias-cruzadas)
- [24. Historial de Cambios](#24-historial-de-cambios)
- [25. Anexos](#25-anexos)

---

## 1. Introducción

### 1.1. Propósito del Documento

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-05: Detectar y Resolver Duplicados**. Es el contrato formal entre negocio, desarrollo, QA, seguridad, legal, compliance, ML engineering y ética para la implementación de este UC, que constituye el **sistema de integridad de identidad** del ecosistema HAYATE.

A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD), este UC se enfoca en la **detección proactiva y resolución de duplicados** de identidad equina, con particularidades críticas:

- **Detección exacta** de duplicados (score > 0.95) → bloqueo automático
- **Detección fuzzy** de duplicados probables (score 0.80-0.95) → revisión manual
- **Integración con ML** (modelos de similitud para microchips, UELN, nombres, fotos)
- **Resolución de duplicados** (merge de identidades, desambiguación)
- **Revisión manual** con timeout y audit trail completo
- **Thresholds configurables** por tipo de identificador
- **Integración bidireccional** con UMA-01, UMA-02, UMA-03, UMA-04
- **Cumplimiento de ética en IA** (IEEE 7010, NIST AI RMF, GDPR Art. 22)

### 1.2. Alcance del Documento

Este documento cubre:

- ✅ Todos los **requisitos funcionales** (RF) del UC con IDs únicos
- ✅ Todos los **requisitos no funcionales** (RNF) con targets numéricos
- ✅ Requisitos de **datos, integración, UI/UX, seguridad, privacidad y compliance**
- ✅ Requisitos específicos de **ética en IA** (ML fairness, transparency, accountability)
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
| **ML Engineer** | Diseñar modelos de detección, thresholds, accuracy |
| **Desarrolladores Backend/Frontend** | Implementar funcionalidad |
| **QA Lead / Test Engineers** | Diseñar suites de test, validar aceptación |
| **Security Engineer** | Validar requisitos de seguridad |
| **DPO** | Validar requisitos de privacidad |
| **Legal Counsel** | Validar compliance regulatorio |
| **Ethics Board** | Validar cumplimiento de ética en IA |
| **SRE** | Validar NFRs de disponibilidad y performance |
| **UX Designer** | Validar requisitos de interfaz |
| **Auditores** | Verificar trazabilidad y cumplimiento |

### 1.4. Convenciones del Documento

| Convención | Significado |
|------------|-------------|
| **RF-UMA-05-XXX** | Requisito Funcional del UC UMA-05 |
| **RNF-UMA-05-XXX** | Requisito No Funcional del UC UMA-05 |
| **RD-UMA-05-XXX** | Requisito de Datos del UC UMA-05 |
| **RI-UMA-05-XXX** | Requisito de Integración del UC UMA-05 |
| **RUI-UMA-05-XXX** | Requisito de UI/UX del UC UMA-05 |
| **RS-UMA-05-XXX** | Requisito de Seguridad del UC UMA-05 |
| **RP-UMA-05-XXX** | Requisito de Privacidad del UC UMA-05 |
| **RC-UMA-05-XXX** | Requisito de Compliance del UC UMA-05 |
| **RE-UMA-05-XXX** | Requisito de Ética en IA del UC UMA-05 |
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
| **ML** | Machine Learning |
| **Score de Similitud** | Valor entre 0.0 y 1.0 que indica qué tan similares son dos identificadores |
| **Duplicado Exacto** | Dos identificadores con score > 0.95 |
| **Duplicado Probable** | Dos identificadores con score entre 0.80 y 0.95 |
| **Merge de Identidades** | Proceso de combinar dos equinos duplicados en uno solo |
| **Desambiguación** | Proceso de determinar si dos identificadores similares pertenecen al mismo equino o a equinos diferentes |
| **Threshold** | Umbral configurable para clasificación de duplicados |
| **Revisión Manual** | Proceso humano de validar duplicados probables |
| **Accuracy** | Precisión del modelo ML (correctos / total) |
| **Precision** | Precisión de positivos (verdaderos positivos / positivos predichos) |
| **Recall** | Sensibilidad del modelo (verdaderos positivos / positivos reales) |
| **F1-Score** | Media armónica de precision y recall |
| **False Positive** | Falso positivo: sistema marca como duplicado cuando no lo es |
| **False Negative** | Falso negativo: sistema no detecta duplicado real |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria (AR) |
| **UELN** | Universal Equine Life Number |
| **SLA / SLO / SLI** | Service Level Agreement / Objective / Indicator |
| **TTL** | Time To Live |
| **p50 / p95 / p99** | Percentiles de latencia |
| **MUST / SHOULD / MAY** | Obligatoriedad según RFC 2119 |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-05: Detectar y Resolver Duplicados** es el sistema de integridad de identidad del ecosistema HAYATE. Su propósito es **detectar proactivamente** duplicados de identidad equina (mismos equinos con múltiples identidades, o identidades compartidas entre equinos diferentes) y **resolverlos** mediante merge de identidades o desambiguación, manteniendo la integridad del sistema.

El UC es responsable de:

1. **Detectar duplicados exactos** (score > 0.95) automáticamente
2. **Detectar duplicados probables** (score 0.80-0.95) para revisión manual
3. **Integrar modelos ML** para detección fuzzy de similitud
4. **Calcular score de similitud** entre identificadores
5. **Bloquear vinculación** cuando se detecta duplicado exacto
6. **Flaggear para revisión** cuando se detecta duplicado probable
7. **Gestionar cola de revisión** manual con asignación a revisores
8. **Resolver duplicados** mediante merge de identidades
9. **Desambiguar identidades** cuando hay falsos positivos
10. **Mantener audit trail** completo de detecciones y resoluciones
11. **Emitir eventos de dominio** para trazabilidad (`DuplicadoDetectado`, `DuplicadoResuelto`, `IdentidadesFusionadas`, `DesambiguacionCompletada`)
12. **Sellar cambios** con firma PQC + LTV en KIZUSHI
13. **Notificar a stakeholders** sobre duplicados detectados y resueltos
14. **Ajustar thresholds** dinámicamente según métricas de accuracy
15. **Integrar con UMA-01, 02, 03, 04** para detección en tiempo real

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Evita duplicación de registros, mantiene integridad de datos |
| **Para el Equino** | Garantiza identidad única y trazabilidad completa |
| **Para el Propietario** | Previene conflictos de propiedad y registros duplicados |
| **Para el Regulador** | Asegura cumplimiento de Ley 14.346 (un equino = una identidad) |
| **Para HAYATE** | Integridad del sistema, base para Pasaporte de Vida confiable |
| **Para el Sistema de IA** | Cumplimiento de ética en IA (transparencia, fairness, accountability) |

### 2.3. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Primary (core business) |
| **Complejidad** | Muy Alta (ML + revisión manual + merge + desambiguación) |
| **Frecuencia de uso** | Alta (detección continua en cada vinculación) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 5-6) |
| **Actor principal** | Revisor de Duplicados (humano) + ML System (automático) |
| **Actores secundarios** | KIZUSHI, SHUGO, NOTIFY, UMA-01/02/03/04, ML Model |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Propósito** | Crear ID | Crear NN | Regularizar | Gestionar IDs | **Detectar y resolver duplicados** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD | **Detect + Resolve** |
| **ML Integration** | No | No | No | Opcional (UMA-05) | **Sí (core)** |
| **Revisión manual** | No | No | No | Opcional | **Sí (obligatoria para fuzzy)** |
| **Merge de identidades** | No | No | No | No | **Sí** |
| **Desambiguación** | No | No | No | No | **Sí** |
| **Thresholds configurables** | No | No | No | No | **Sí** |
| **Audit trail de decisiones** | Básico | Básico | Exhaustivo | Exhaustivo | **Exhaustivo + ML decisions** |
| **Ética en IA** | No aplica | No aplica | No aplica | No aplica | **Crítico (IEEE 7010, NIST AI RMF)** |
| **Integración con UCs** | 0 | 1 (UMA-02) | 2 (UMA-02, 03) | 4 (UMA-01, 02, 03, 04) | **4 (UMA-01, 02, 03, 04)** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | Alta | **Muy Alta** |

### 2.5. Resumen Visual del UC

```plantuml
@startuml UC05_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Visión General — UMA-05: Detectar y Resolver Duplicados (疾風)

actor "Revisor\nDuplicados" as Revisor
actor "Coordinador\nSantuario" as Coord
actor "ML Engineer" as MLEngineer
actor "Ethics Board" as Ethics

rectangle "Sistema HAYATE\n(UMA-05 Engine)" as System {
    usecase "Detectar Duplicados\nExactos (score > 0.95)" as UC1
    usecase "Detectar Duplicados\nProbables (0.80-0.95)" as UC2
    usecase "Calcular Score de\nSimilitud con ML" as UC3
    usecase "Bloquear Vinculación\n(duplicado exacto)" as UC4
    usecase "Flaggear para\nRevisión Manual" as UC5
    usecase "Gestionar Cola de\nRevisión" as UC6
    usecase "Resolver Duplicados\n(Merge)" as UC7
    usecase "Desambiguar\nIdentidades" as UC8
    usecase "Mantener Audit Trail" as UC9
    usecase "Ajustar Thresholds\nDinámicamente" as UC10
    usecase "Emitir Eventos de\nDominio" as UC11
    usecase "Sellar con PQC + LTV" as UC12
    usecase "Notificar a\nStakeholders" as UC13
}

actor "KIZUSHI" as KIZUSHI
actor "SHUGO" as SHUGO
actor "NOTIFY" as NOTIFY
actor "UMA-01/02/03/04" as UMA_Others
actor "ML Model" as MLModel

Revisor --> UC6 : "Revisa duplicados probables"
Revisor --> UC7 : "Resuelve duplicados"
Revisor --> UC8 : "Desambigua identidades"
Coord --> UC1 : "Trigger detección"
Coord --> UC2 : "Trigger detección"
MLEngineer --> UC10 : "Ajusta thresholds"
Ethics --> UC10 : "Audita decisiones ML"

UC1 --> UC3 : "Calcula score"
UC2 --> UC3 : "Calcula score"
UC3 --> MLModel : "Inference"
UC1 --> UC4 : "Bloquea"
UC2 --> UC5 : "Flaggea"
UC5 --> UC6 : "Asigna a revisor"
UC6 --> UC7 : "Merge"
UC6 --> UC8 : "Desambiguación"
UC7 --> UC9 : "Registra"
UC8 --> UC9 : "Registra"
UC9 --> UC11 : "Emite eventos"
UC11 --> UC12 : "Sella"
UC12 --> KIZUSHI : "WORM storage"
UC11 --> UC13 : "Notifica"
UC13 --> NOTIFY : "Envía"

UC1 --> UMA_Others : "Bloquea vinculación"
UC2 --> UMA_Others : "Flaggea vinculación"
UC10 --> MLModel : "Ajusta parámetros"

note right of UC3
  **ML Model:**
  - Similitud de microchips
  - Similitud de UELN
  - Similitud de nombres
  - Similitud de fotos
  - Similitud de características físicas
end note

note right of UC7
  **Merge de Identidades:**
  - Combina dos equinos en uno
  - Preserva historial completo
  - Mantiene DID definitivo
  - Actualiza referencias
end note

note right of UC10
  **Thresholds Dinámicos:**
  - Exacto: > 0.95
  - Probable: 0.80 - 0.95
  - Configurable por tipo
  - Ajuste automático según accuracy
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Revisor de Duplicados** | Humano que revisa duplicados probables y decide merge o desambiguación | OAuth 2.0 + MFA + KYC | `uma:duplicado:review`, `uma:duplicado:resolve` |
| **Coordinador de Santuario** | Dispara detección de duplicados y recibe notificaciones | OAuth 2.0 + MFA | `uma:duplicado:detect`, `uma:duplicado:read` |
| **ML Engineer** | Ajusta thresholds y parámetros del modelo ML | OAuth 2.0 + MFA + Role especial | `uma:duplicado:configure_ml` |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **KIZUSHI** | Motor interno | Sellado de eventos con PQC + LTV, audit trail | Por cada detección/resolución |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **NOTIFY** | Motor interno | Notificaciones a stakeholders | Por detección/resolución |
| **ML Model** | Sistema ML | Inference para cálculo de score de similitud | Por cada detección |
| **UMA-01** | UC interno | Bloqueo de creación de duplicados | Por creación |
| **UMA-02** | UC interno | Bloqueo de creación de duplicados NN | Por creación |
| **UMA-03** | UC interno | Bloqueo de regularización de duplicados | Por regularización |
| **UMA-04** | UC interno | Bloqueo de vinculación de duplicados | Por vinculación |
| **Ethics Board** | Sistema de gobernanza | Auditoría de decisiones ML | Periódica |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Web (desktop) para revisión manual, API para detección automática |
| **Conectividad** | Online obligatorio (ML inference requiere conectividad) |
| **Ubicación** | Oficina del santuario, centro de revisión |
| **Horario** | 24/7 para detección automática, horario laboral para revisión manual |
| **Idioma** | es-AR (primario), en-US, pt-BR (Fase 2) |
| **Volumen esperado** | ~5000 detecciones/día en Fase 1, ~50000 en Fase 3 |
| **Tasa de duplicados probables** | ~5% de detecciones requieren revisión manual |
| **Tasa de duplicados exactos** | ~0.1% de detecciones son bloqueos automáticos |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene permisos adecuados | OPA policy evaluation |
| **PRE-03** | El ML Model está disponible y entrenado | Health check + model version validation |
| **PRE-04** | Los thresholds de detección están configurados | Configuration validation |
| **PRE-05** | El sistema KIZUSHI está disponible | Health check |
| **PRE-06** | Los UCs UMA-01/02/03/04 están operativos | Integration health check |
| **PRE-07** | El revisor tiene KYC validado (para revisión manual) | HITO KYC validation |
| **PRE-08** | El dataset de entrenamiento del ML está actualizado | Data freshness check |
| **PRE-09** | Las métricas de accuracy del ML están dentro de thresholds | Metrics validation |
| **PRE-10** | El Ethics Board ha aprobado el modelo ML | Compliance check |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | Los duplicados exactos son bloqueados automáticamente | Database check |
| **POST-02** | Los duplicados probables son flaggeados para revisión | Database check |
| **POST-03** | La cola de revisión tiene los duplicados probables asignados | Queue check |
| **POST-04** | Los revisores han resuelto los duplicados asignados | Resolution check |
| **POST-05** | Los merges de identidades están completos y consistentes | Database integrity check |
| **POST-06** | Las desambiguaciones están registradas en audit trail | Audit check |
| **POST-07** | Los eventos de dominio fueron emitidos y sellados | Kafka + KIZUSHI check |
| **POST-08** | Los stakeholders fueron notificados | NOTIFY delivery log |
| **POST-09** | Los thresholds fueron ajustados si accuracy cambió | Configuration check |
| **POST-10** | El audit trail es completo e inmutable | KIZUSHI WORM check |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | ML Model no disponible | Fallback a detección basada en reglas |
| **FAIL-02** | KIZUSHI no disponible | Buffer local + retry + DLQ |
| **FAIL-03** | Revisor no responde en timeout | Reasignación automática a otro revisor |
| **FAIL-04** | Merge falla por inconsistencia | Rollback completo + alerta a SRE |
| **FAIL-05** | Accuracy del ML cae por debajo de threshold | Desactivación automática + alerta a ML Engineer |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal: Detección Automática de Duplicado Exacto

**Descripción:** Secuencia ideal para detección y bloqueo automático de duplicado exacto durante vinculación en UMA-04.

**Actor Principal:** Sistema (triggered por UMA-04)

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-10 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | UMA-04 | — | Solicita detección de duplicados para nuevo identificador |
| 2 | — | Sistema | Valida autenticación del request con SHUGO |
| 3 | — | Sistema | Valida permisos de detección |
| 4 | — | Sistema | Carga ML Model desde registry |
| 5 | — | Sistema | Extrae features del nuevo identificador |
| 6 | — | Sistema | Busca identificadores similares en BD |
| 7 | — | ML Model | Calcula score de similitud con cada candidato |
| 8 | — | Sistema | Identifica duplicado exacto (score > 0.95) |
| 9 | — | Sistema | Bloquea vinculación del nuevo identificador |
| 10 | — | Sistema | Crea registro de detección en `uma.detecciones_duplicados` |
| 11 | — | Sistema | Crea entrada en audit trail |
| 12 | — | Sistema | Emite evento `DuplicadoDetectado` |
| 13 | — | Sistema | Sella evento con PQC + LTV |
| 14 | — | Sistema | Notifica a coordinador del equino existente |
| 15 | — | Sistema | Notifica a coordinador del equino nuevo |
| 16 | — | Sistema | Retorna HTTP 409 Conflict a UMA-04 |
| 17 | — | Sistema | Incrementa métricas |
| 18 | — | Sistema | Loguea operación en KIZUSHI audit trail |

**Postcondiciones:** Todas las postcondiciones POST-01, POST-07 a POST-10 cumplidas.

### 5.2. Flujo Principal: Detección de Duplicado Probable

**Descripción:** Secuencia para detección y flaggeo de duplicado probable para revisión manual.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | UMA-04 | — | Solicita detección de duplicados para nuevo identificador |
| 2-7 | — | Sistema | (Mismos pasos que detección exacta) |
| 8 | — | Sistema | Identifica duplicado probable (score 0.80-0.95) |
| 9 | — | Sistema | Permite vinculación con flag `pending_review` |
| 10 | — | Sistema | Crea registro de detección en `uma.detecciones_duplicados` |
| 11 | — | Sistema | Crea entrada en cola de revisión `uma.cola_revision_duplicados` |
| 12 | — | Sistema | Asigna a revisor disponible (round-robin o por carga) |
| 13 | — | Sistema | Notifica al revisor asignado |
| 14 | — | Sistema | Emite evento `DuplicadoProbableDetectado` |
| 15 | — | Sistema | Sella evento con PQC + LTV |
| 16 | — | Sistema | Retorna HTTP 201 Created con advertencia a UMA-04 |
| 17 | — | Sistema | Inicia timer de timeout (24h para revisión) |

### 5.3. Flujo Principal: Resolución Manual de Duplicado Probable

**Descripción:** Secuencia para revisión manual y resolución de duplicado probable.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Revisor | — | Abre cola de revisión |
| 2 | — | Sistema | Carga duplicado probable con score y features |
| 3 | — | Sistema | Muestra información de ambos identificadores |
| 4 | — | Sistema | Muestra similitudes y diferencias |
| 5 | Revisor | — | Decide: "Es duplicado" o "No es duplicado" |
| 6a | Revisor | — | Si es duplicado: solicita merge de identidades |
| 7a | — | Sistema | Valida que merge es posible |
| 8a | — | Sistema | Ejecuta merge de identidades (atómico) |
| 9a | — | Sistema | Actualiza referencias en todos los UCs |
| 10a | — | Sistema | Crea entrada en audit trail de merge |
| 11a | — | Sistema | Emite evento `IdentidadesFusionadas` |
| 12a | — | Sistema | Sella evento con PQC + LTV |
| 13a | — | Sistema | Notifica a stakeholders |
| 14a | — | Sistema | Retorna HTTP 200 OK |
| 6b | Revisor | — | Si no es duplicado: marca como "falso positivo" |
| 7b | — | Sistema | Actualiza dataset de entrenamiento (feedback) |
| 8b | — | Sistema | Crea entrada en audit trail de desambiguación |
| 9b | — | Sistema | Emite evento `DesambiguacionCompletada` |
| 10b | — | Sistema | Sella evento con PQC + LTV |
| 11b | — | Sistema | Retorna HTTP 200 OK |

### 5.4. Flujos Alternativos

#### 5.4.1. Alternativa 1: Detección Basada en Reglas (Fallback ML)

**Condición:** ML Model no disponible.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Detecta que ML Model no está disponible |
| 2 | — | Sistema | Activa fallback a detección basada en reglas |
| 3 | — | Sistema | Aplica reglas heurísticas (exact match, substring, etc.) |
| 4 | — | Sistema | Calcula score aproximado |
| 5 | — | Sistema | Continúa con flujo normal |
| 6 | — | Sistema | Loguea uso de fallback en audit trail |

#### 5.4.2. Alternativa 2: Reasignación Automática por Timeout

**Condición:** Revisor no responde en 24h.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Timer de 24h expira |
| 2 | — | Sistema | Reasigna duplicado a otro revisor |
| 3 | — | Sistema | Notifica al nuevo revisor |
| 4 | — | Sistema | Loguea reasignación en audit trail |
| 5 | — | Sistema | Si 3 reasignaciones fallan, escala a supervisor |

#### 5.4.3. Alternativa 3: Ajuste Automático de Thresholds

**Condición:** Accuracy del ML cae por debajo de threshold.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Monitorea métricas de accuracy continuamente |
| 2 | — | Sistema | Detecta caída de accuracy < 0.90 |
| 3 | — | Sistema | Ajusta thresholds automáticamente |
| 4 | — | Sistema | Notifica a ML Engineer |
| 5 | — | Sistema | Loguea ajuste en audit trail |
| 6 | — | Sistema | Si accuracy < 0.80, desactiva ML y usa fallback |

#### 5.4.4. Alternativa 4: Merge Parcial de Identidades

**Condición:** Merge completo no es posible por inconsistencias.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Revisor | — | Solicita merge de identidades |
| 2 | — | Sistema | Detecta inconsistencias (ej: diferentes fechas de nacimiento) |
| 3 | — | Sistema | Ofrece merge parcial (solo identificadores compartidos) |
| 4 | Revisor | — | Aprueba merge parcial |
| 5 | — | Sistema | Ejecuta merge parcial |
| 6 | — | Sistema | Loguea merge parcial en audit trail |

### 5.5. Flujos de Excepción

#### 5.5.1. Excepción 1: ML Model no Disponible

**Condición:** ML Model retorna error o timeout.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | ML Model retorna error |
| 2 | — | Sistema | Activa fallback a detección basada en reglas |
| 3 | — | Sistema | Loguea error en KIZUSHI |
| 4 | — | Sistema | Alerta a ML Engineer |
| 5 | — | Sistema | Continúa con flujo normal usando fallback |

#### 5.5.2. Excepción 2: Merge Falla por Inconsistencia

**Condición:** Merge no puede completarse por inconsistencias críticas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Detecta inconsistencia crítica |
| 2 | — | Sistema | Rollback completo del merge |
| 3 | — | Sistema | Retorna HTTP 500 Internal Server Error |
| 4 | — | Sistema | Notifica a SRE team |
| 5 | — | Sistema | Loguea error en KIZUSHI |

#### 5.5.3. Excepción 3: Revisor no Tiene Permisos

**Condición:** Revisor intenta resolver duplicado sin permisos adecuados.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Valida permisos del revisor |
| 2 | — | Sistema | Detecta permisos insuficientes |
| 3 | — | Sistema | Retorna HTTP 403 Forbidden |
| 4 | — | Sistema | Loguea intento en KIZUSHI |

#### 5.5.4. Excepción 4: Timeout en Revisión Manual

**Condición:** Revisor no responde en timeout configurado.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Timer expira |
| 2 | — | Sistema | Reasigna a otro revisor |
| 3 | — | Sistema | Si 3 reasignaciones fallan, escala a supervisor |
| 4 | — | Sistema | Loguea timeout en audit trail |

#### 5.5.5. Excepción 5: Accuracy del ML por Debajo de Threshold

**Condición:** Métricas de accuracy caen por debajo de threshold mínimo.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Monitorea accuracy continuamente |
| 2 | — | Sistema | Detecta accuracy < 0.80 |
| 3 | — | Sistema | Desactiva ML automáticamente |
| 4 | — | Sistema | Activa fallback basado en reglas |
| 5 | — | Sistema | Alerta a ML Engineer y Ethics Board |
| 6 | — | Sistema | Loguea desactivación en audit trail |

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Detección de Duplicados

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-001** | Detectar duplicados exactos | El sistema DEBE detectar duplicados exactos (score > 0.95) automáticamente | 🔴 MUST | BR-UMA-053 | Integration test |
| **RF-UMA-05-002** | Detectar duplicados probables | El sistema DEBE detectar duplicados probables (score 0.80-0.95) para revisión manual | 🔴 MUST | BR-UMA-054 | Integration test |
| **RF-UMA-05-003** | Calcular score de similitud | El sistema DEBE calcular score de similitud usando ML Model | 🔴 MUST | BR-UMA-055 | Unit test + Integration test |
| **RF-UMA-05-004** | Soportar múltiples tipos de similitud | El sistema DEBE soportar similitud de microchips, UELN, nombres, fotos, características físicas | 🔴 MUST | BR-UMA-056 | Unit test |
| **RF-UMA-05-005** | Bloquear vinculación en duplicado exacto | El sistema DEBE bloquear la vinculación cuando detecta duplicado exacto | 🔴 MUST | BR-UMA-055 | Integration test |
| **RF-UMA-05-006** | Flaggear vinculación en duplicado probable | El sistema DEBE permitir vinculación con flag `pending_review` cuando detecta duplicado probable | 🔴 MUST | BR-UMA-054 | Integration test |
| **RF-UMA-05-007** | Integración con UMA-01 | El sistema DEBE integrarse con UMA-01 para detectar duplicados en creación de equinos identificados | 🔴 MUST | BR-UMA-057 | Integration test |
| **RF-UMA-05-008** | Integración con UMA-02 | El sistema DEBE integrarse con UMA-02 para detectar duplicados en creación de equinos NN | 🔴 MUST | BR-UMA-057 | Integration test |
| **RF-UMA-05-009** | Integración con UMA-03 | El sistema DEBE integrarse con UMA-03 para detectar duplicados en regularización | 🔴 MUST | BR-UMA-057 | Integration test |
| **RF-UMA-05-010** | Integración con UMA-04 | El sistema DEBE integrarse con UMA-04 para detectar duplicados en vinculación de identificadores | 🔴 MUST | BR-UMA-057 | Integration test |

### 6.2. Grupo: ML Model y Similitud

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-011** | ML Model para similitud | El sistema DEBE usar ML Model para calcular similitud | 🔴 MUST | BR-UMA-058 | Unit test + Integration test |
| **RF-UMA-05-012** | Soportar múltiples modelos | El sistema DEBE soportar múltiples modelos ML (microchip, UELN, nombre, foto) | 🟠 SHOULD | BR-UMA-059 | Integration test |
| **RF-UMA-05-013** | Thresholds configurables | El sistema DEBE permitir configurar thresholds por tipo de identificador | 🔴 MUST | BR-UMA-060 | Unit test |
| **RF-UMA-05-014** | Ajuste automático de thresholds | El sistema DEBE ajustar thresholds automáticamente según métricas de accuracy | 🟠 SHOULD | BR-UMA-061 | Integration test |
| **RF-UMA-05-015** | Feedback de revisores | El sistema DEBE incorporar feedback de revisores para mejorar ML Model | 🟠 SHOULD | BR-UMA-062 | Integration test |
| **RF-UMA-05-016** | Versionado de modelos | El sistema DEBE mantener versionado de ML Models | 🔴 MUST | BR-UMA-063 | Integration test |
| **RF-UMA-05-017** | Fallback a reglas heurísticas | El sistema DEBE usar reglas heurísticas cuando ML Model no está disponible | 🔴 MUST | BR-UMA-064 | Integration test |
| **RF-UMA-05-018** | Métricas de accuracy | El sistema DEBE monitorear accuracy, precision, recall, F1-score continuamente | 🔴 MUST | BR-UMA-065 | Monitoring test |

### 6.3. Grupo: Revisión Manual

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-019** | Cola de revisión | El sistema DEBE mantener cola de revisión para duplicados probables | 🔴 MUST | BR-UMA-066 | Integration test |
| **RF-UMA-05-020** | Asignación automática | El sistema DEBE asignar duplicados a revisores automáticamente (round-robin o por carga) | 🟠 SHOULD | BR-UMA-067 | Integration test |
| **RF-UMA-05-021** | Timeout de revisión | El sistema DEBE aplicar timeout de 24h para revisión manual | 🔴 MUST | BR-UMA-068 | Integration test |
| **RF-UMA-05-022** | Reasignación automática | El sistema DEBE reasignar duplicados si revisor no responde en timeout | 🔴 MUST | BR-UMA-069 | Integration test |
| **RF-UMA-05-023** | Escalado a supervisor | El sistema DEBE escalar a supervisor tras 3 reasignaciones fallidas | 🟠 SHOULD | BR-UMA-070 | Integration test |
| **RF-UMA-05-024** | Decisión de revisor | El revisor DEBE poder decidir "Es duplicado" o "No es duplicado" | 🔴 MUST | BR-UMA-071 | Integration test |
| **RF-UMA-05-025** | Justificación obligatoria | El revisor DEBE proporcionar justificación de su decisión | 🔴 MUST | BR-UMA-072 | Unit test |
| **RF-UMA-05-026** | Información completa al revisor | El sistema DEBE mostrar información completa de ambos identificadores al revisor | 🔴 MUST | BR-UMA-073 | UX test |

### 6.4. Grupo: Resolución de Duplicados

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-027** | Merge de identidades | El sistema DEBE permitir merge de identidades cuando se confirma duplicado | 🔴 MUST | BR-UMA-074 | Integration test |
| **RF-UMA-05-028** | Merge atómico | El merge DEBE ser atómico (todo o nada) | 🔴 MUST | BR-UMA-075 | Integration test |
| **RF-UMA-05-029** | Preservar historial en merge | El merge DEBE preservar historial completo de ambos equinos | 🔴 MUST | BR-UMA-076 | Integration test |
| **RF-UMA-05-030** | Mantener DID definitivo | El merge DEBE mantener el DID definitivo del equino primario | 🔴 MUST | BR-UMA-077 | Integration test |
| **RF-UMA-05-031** | Actualizar referencias | El merge DEBE actualizar todas las referencias en otros UCs | 🔴 MUST | BR-UMA-078 | Integration test |
| **RF-UMA-05-032** | Merge parcial | El sistema DEBE permitir merge parcial cuando merge completo no es posible | 🟠 SHOULD | BR-UMA-079 | Integration test |
| **RF-UMA-05-033** | Desambiguación | El sistema DEBE permitir desambiguación cuando se confirma que no es duplicado | 🔴 MUST | BR-UMA-080 | Integration test |
| **RF-UMA-05-034** | Desambiguación atómica | La desambiguación DEBE ser atómica | 🔴 MUST | BR-UMA-081 | Integration test |
| **RF-UMA-05-035** | Feedback a ML Model | La desambiguación DEBE proporcionar feedback al ML Model | 🟠 SHOULD | BR-UMA-082 | Integration test |

### 6.5. Grupo: Audit Trail y Trazabilidad

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-036** | Audit trail de detecciones | El sistema DEBE mantener audit trail inmutable de todas las detecciones | 🔴 MUST | BR-UMA-083 | Integration test |
| **RF-UMA-05-037** | Audit trail de resoluciones | El sistema DEBE mantener audit trail inmutable de todas las resoluciones | 🔴 MUST | BR-UMA-083 | Integration test |
| **RF-UMA-05-038** | Audit trail de decisiones ML | El sistema DEBE mantener audit trail de decisiones del ML Model | 🔴 MUST | BR-UMA-084 | Integration test |
| **RF-UMA-05-039** | Audit trail de decisiones humanas | El sistema DEBE mantener audit trail de decisiones de revisores | 🔴 MUST | BR-UMA-085 | Integration test |
| **RF-UMA-05-040** | Consulta de audit trail | El sistema DEBE permitir consulta del audit trail completo | 🟠 SHOULD | BR-UMA-086 | Integration test |
| **RF-UMA-05-041** | Exportación de audit trail | El sistema DEBE permitir exportación del audit trail | 🟡 MAY | BR-UMA-087 | Integration test |
| **RF-UMA-05-042** | Sellado PQC de audit trail | El audit trail DEBE estar sellado con PQC + LTV | 🔴 MUST | BR-UMA-088 | Crypto test |

### 6.6. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-043** | Emitir evento DuplicadoDetectado | El sistema DEBE emitir evento cuando detecta duplicado exacto | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-05-044** | Emitir evento DuplicadoProbableDetectado | El sistema DEBE emitir evento cuando detecta duplicado probable | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-05-045** | Emitir evento DuplicadoResuelto | El sistema DEBE emitir evento cuando resuelve duplicado | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-05-046** | Emitir evento IdentidadesFusionadas | El sistema DEBE emitir evento cuando fusiona identidades | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-05-047** | Emitir evento DesambiguacionCompletada | El sistema DEBE emitir evento cuando completa desambiguación | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-05-048** | Publicar a topic Kafka | Los eventos DEBEN publicarse en topics `uma.duplicados.*` | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-05-049** | Generar idempotency key | El sistema DEBE generar `idempotency_key` único | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-05-050** | Incluir correlation_id | Los eventos DEBEN incluir `correlation_id` para tracing | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-05-051** | Emitir eventos asíncronos | La emisión DEBE ser asíncrona | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-05-052** | Retry con exponential backoff | Si la publicación falla, reintentar con backoff | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-05-053** | Enviar a DLQ si falla | Si tras 3 reintentos falla, enviar a DLQ | 🔴 MUST | ADR-EVT-006 | Integration test |

### 6.7. Grupo: Notificaciones

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-054** | Notificar coordinador del equino existente | El sistema DEBE notificar al coordinador cuando detecta duplicado | 🟠 SHOULD | BR-UMA-089 | Integration test |
| **RF-UMA-05-055** | Notificar coordinador del equino nuevo | El sistema DEBE notificar al coordinador del nuevo equino | 🟠 SHOULD | BR-UMA-089 | Integration test |
| **RF-UMA-05-056** | Notificar revisor asignado | El sistema DEBE notificar al revisor cuando se le asigna duplicado | 🔴 MUST | BR-UMA-090 | Integration test |
| **RF-UMA-05-057** | Notificar resolución | El sistema DEBE notificar a stakeholders cuando se resuelve duplicado | 🟠 SHOULD | BR-UMA-091 | Integration test |
| **RF-UMA-05-058** | Notificar ML Engineer en accuracy bajo | El sistema DEBE notificar a ML Engineer cuando accuracy cae | 🔴 MUST | BR-UMA-092 | Integration test |
| **RF-UMA-05-059** | Notificar Ethics Board en desactivación | El sistema DEBE notificar a Ethics Board cuando se desactiva ML | 🔴 MUST | BR-UMA-093 | Integration test |

### 6.8. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-060** | Retornar HTTP 409 en duplicado exacto | En detección de duplicado exacto, retornar 409 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-061** | Retornar HTTP 201 con advertencia en duplicado probable | En detección de duplicado probable, retornar 201 con advertencia | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-062** | Retornar HTTP 200 en resolución exitosa | En resolución exitosa, retornar 200 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-063** | Incluir score de similitud en respuesta | La respuesta DEBE incluir score de similitud | 🟠 SHOULD | API Contract | Integration test |
| **RF-UMA-05-064** | Incluir información de duplicados | La respuesta DEBE incluir información de duplicados detectados | 🟠 SHOULD | API Contract | Integration test |
| **RF-UMA-05-065** | Retornar 400 en error de validación | Si hay error de validación, retornar 400 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-066** | Retornar 403 si sin permiso | Si el actor no tiene permiso, retornar 403 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-067** | Retornar 404 si equino no existe | Si el equino no existe, retornar 404 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-068** | Retornar 409 si merge falla | Si merge falla por inconsistencia, retornar 409 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-069** | Retornar 503 si ML no disponible | Si ML Model no está disponible, retornar 503 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-05-070** | Incluir request_id en respuesta | Toda respuesta DEBE incluir `X-Request-Id` | 🔴 MUST | Observability | Integration test |

### 6.9. Grupo: Configuración y Administración

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-05-071** | Configurar thresholds por tipo | El sistema DEBE permitir configurar thresholds por tipo de identificador | 🔴 MUST | BR-UMA-094 | Admin test |
| **RF-UMA-05-072** | Configurar timeouts de revisión | El sistema DEBE permitir configurar timeouts de revisión | 🟠 SHOULD | BR-UMA-095 | Admin test |
| **RF-UMA-05-073** | Configurar asignación de revisores | El sistema DEBE permitir configurar estrategia de asignación | 🟠 SHOULD | BR-UMA-096 | Admin test |
| **RF-UMA-05-074** | Configurar notificaciones | El sistema DEBE permitir configurar notificaciones | 🟡 MAY | BR-UMA-097 | Admin test |
| **RF-UMA-05-075** | Dashboard de métricas | El sistema DEBE proveer dashboard de métricas de detección | 🟠 SHOULD | BR-UMA-098 | UX test |
| **RF-UMA-05-076** | Reportes de accuracy | El sistema DEBE generar reportes de accuracy del ML Model | 🟠 SHOULD | BR-UMA-099 | Integration test |
| **RF-UMA-05-077** | Auditoría de decisiones ML | El sistema DEBE permitir auditoría de decisiones ML | 🔴 MUST | BR-UMA-100 | Integration test |

### 6.10. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| **Detección de Duplicados** | 10 | 10 |
| **ML Model y Similitud** | 8 | 5 |
| **Revisión Manual** | 8 | 6 |
| **Resolución de Duplicados** | 9 | 7 |
| **Audit Trail y Trazabilidad** | 7 | 5 |
| **Emisión de Eventos** | 11 | 8 |
| **Notificaciones** | 6 | 3 |
| **Respuesta al Cliente** | 11 | 8 |
| **Configuración y Administración** | 7 | 2 |
| **TOTAL** | **77** | **54** |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-001** | Latencia p50 de detección de duplicados | < 500ms | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-05-002** | Latencia p95 de detección de duplicados | < 1000ms | APM | 🔴 MUST |
| **RNF-UMA-05-003** | Latencia p99 de detección de duplicados | < 1500ms | APM | 🟠 SHOULD |
| **RNF-UMA-05-004** | Latencia p50 de ML inference | < 300ms | APM | 🔴 MUST |
| **RNF-UMA-05-005** | Latencia p95 de ML inference | < 500ms | APM | 🟠 SHOULD |
| **RNF-UMA-05-006** | Throughput mínimo de detección | > 100 detecciones/s | Load test (k6) | 🔴 MUST |
| **RNF-UMA-05-007** | Throughput pico de detección | > 500 detecciones/s | Stress test | 🟠 SHOULD |
| **RNF-UMA-05-008** | Latencia p50 de merge | < 2000ms | APM | 🔴 MUST |
| **RNF-UMA-05-009** | Latencia p95 de merge | < 5000ms | APM | 🟠 SHOULD |
| **RNF-UMA-05-010** | Latencia p50 de revisión manual (UI) | < 1000ms | UX test | 🟠 SHOULD |
| **RNF-UMA-05-011** | Tiempo de carga de cola de revisión | < 2000ms | UX test | 🟠 SHOULD |
| **RNF-UMA-05-012** | Overhead total de detección | < 500ms | APM breakdown | 🔴 MUST |

### 7.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-013** | Disponibilidad del sistema de detección | 99.99% | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-05-014** | Disponibilidad del ML Model | 99.9% | ML monitoring | 🔴 MUST |
| **RNF-UMA-05-015** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-05-016** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-05-017** | Fallback a detección basada en reglas | Automático en < 5s | Integration test | 🔴 MUST |
| **RNF-UMA-05-018** | Circuit breaker en ML Model | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-05-019** | Reasignación automática de revisores | En < 1min tras timeout | Integration test | 🟠 SHOULD |
| **RNF-UMA-05-020** | Graceful degradation | Si ML falla, usar reglas heurísticas | Chaos testing | 🟠 SHOULD |

### 7.3. Calidad del ML Model

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-021** | Accuracy mínimo del ML Model | > 0.95 | ML metrics | 🔴 MUST |
| **RNF-UMA-05-022** | Precision mínimo del ML Model | > 0.90 | ML metrics | 🔴 MUST |
| **RNF-UMA-05-023** | Recall mínimo del ML Model | > 0.90 | ML metrics | 🔴 MUST |
| **RNF-UMA-05-024** | F1-Score mínimo del ML Model | > 0.90 | ML metrics | 🔴 MUST |
| **RNF-UMA-05-025** | Tasa de falsos positivos | < 5% | ML metrics | 🔴 MUST |
| **RNF-UMA-05-026** | Tasa de falsos negativos | < 5% | ML metrics | 🔴 MUST |
| **RNF-UMA-05-027** | Tiempo de reentrenamiento del modelo | < 24h | ML pipeline | 🟠 SHOULD |
| **RNF-UMA-05-028** | Tamaño del dataset de entrenamiento | > 10000 ejemplos | ML metrics | 🔴 MUST |

### 7.4. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-029** | Escalar horizontalmente sin downtime | 1-20 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-05-030** | Soportar 1M detecciones/día en producción | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-05-031** | Soportar 10000 revisores simultáneos | Load test | Load test | 🟠 SHOULD |
| **RNF-UMA-05-032** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-05-033** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-05-034** | Auto-scaling basado en detecciones > 100/s | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 7.5. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-035** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-05-036** | Cifrado en reposo | AES-256-GCM (datos sensibles) | Security scan | 🔴 MUST |
| **RNF-UMA-05-037** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-05-038** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-05-039** | Validación de input contra ML poisoning | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-05-040** | Rate limiting | 100 detecciones/min por tenant | Load test | 🔴 MUST |
| **RNF-UMA-05-041** | Audit trail de cada operación | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-05-042** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-05-043** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-05-044** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |
| **RNF-UMA-05-045** | Integridad del ML Model | Hash verification en cada carga | Security test | 🔴 MUST |
| **RNF-UMA-05-046** | Prevención de ML poisoning | Adversarial testing | Security test | 🔴 MUST |

### 7.6. Ética en IA

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-047** | Transparencia de decisiones ML | 100% de decisiones auditables | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-048** | Fairness del ML Model | Sin bias por raza, edad, ubicación | Fairness test | 🔴 MUST |
| **RNF-UMA-05-049** | Explicabilidad de decisiones ML | 100% de decisiones explicables | Explainability test | 🔴 MUST |
| **RNF-UMA-05-050** | Accountability del ML Model | Responsable humano identificado | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-051** | Consentimiento para uso de ML | 100% de usuarios informados | Consent audit | 🔴 MUST |
| **RNF-UMA-05-052** | Derecho a apelación de decisiones ML | 100% de decisiones apelables | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-053** | Revisión periódica por Ethics Board | Cada 6 meses | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-054** | Cumplimiento IEEE 7010 | 100% de well-being metrics | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-055** | Cumplimiento NIST AI RMF | 100% de risk management | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-056** | Cumplimiento GDPR Art. 22 | 100% de automated decisions | Legal audit | 🔴 MUST |

### 7.7. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|-------------|----------|-----------|
| **RNF-UMA-05-057** | Tiempo de onboarding para nuevo revisor | < 30 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-05-058** | Task completion rate (revisión) | > 95% | Usability test | 🔴 MUST |
| **RNF-UMA-05-059** | Time on task (revisión individual) | < 2 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-05-060** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-05-061** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-05-062** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-05-063** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-05-064** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-05-065** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-05-066** | Feedback visual en cada acción | 100% | UX review | 🔴 MUST |

### 7.8. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-067** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-05-068** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-05-069** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-05-070** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-05-071** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-05-072** | Metrics por operación | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-05-073** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-05-074** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |
| **RNF-UMA-05-075** | Documentación ML Model | 100% de modelos documentados | ML audit | 🔴 MUST |

### 7.9. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-05-076** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-05-077** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-05-078** | Ley 14.346 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-05-079** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-05-080** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-05-081** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-05-082** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-05-083** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-05-084** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |
| **RNF-UMA-05-085** | IEEE 7010 compliance | 100% | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-086** | NIST AI RMF compliance | 100% | Ethics audit | 🔴 MUST |
| **RNF-UMA-05-087** | GDPR Art. 22 compliance | 100% | Legal audit | 🔴 MUST |

### 7.10. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| **Performance** | 12 | 7 |
| **Disponibilidad y Resiliencia** | 8 | 6 |
| **Calidad del ML Model** | 8 | 7 |
| **Escalabilidad** | 6 | 3 |
| **Seguridad** | 12 | 10 |
| **Ética en IA** | 10 | 10 |
| **Usabilidad y Accesibilidad** | 10 | 6 |
| **Mantenibilidad y Observabilidad** | 9 | 5 |
| **Compliance y Auditoría** | 12 | 9 |
| **TOTAL** | **87** | **63** |

---

## 8. Requisitos de Datos

### 8.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Equino** | Aggregate Root | Read (comparación) |
| **Identificador** | Entity | Read (comparación) |
| **DeteccionDuplicado** | Entity principal | Create, Read, Update (resolución) |
| **ColaRevisionDuplicados** | Entity de cola | Create, Read, Update (asignación) |
| **RevisionManual** | Entity de revisión | Create, Read, Update (decisión) |
| **MergeIdentidades** | Entity de merge | Create, Read (resultado) |
| **Desambiguacion** | Entity de desambiguación | Create, Read (resultado) |
| **MLModel** | Entity de modelo | Read, Update (versionado) |
| **MLMetric** | Entity de métricas | Create, Read (monitoreo) |
| **Threshold** | Value Object | Read, Update (configuración) |
| **ScoreSimilitud** | Value Object | Create (cálculo) |
| **Features** | Value Object | Create (extracción) |
| **DecisionML** | Value Object | Create (decisión ML) |
| **DecisionHumana** | Value Object | Create (decisión revisor) |
| **AuditEntry** | Value Object | Create (audit trail) |
| **FirmaHibrida** | Value Object | Create (sellado PQC) |

### 8.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `equino_origen_id` | UUID | Existente | "550e8400-..." |
| `equino_comparado_id` | UUID | Existente, diferente | "660e8400-..." |
| `tipo_identificador` | Enum | Microchip/UELN/Nombre/Foto/Caracteristicas | "Microchip" |
| `score_similitud` | Decimal | 0.0-1.0 | 0.87 |
| `tipo_deteccion` | Enum | Exacto/Probable | "Probable" |
| `modelo_ml_id` | UUID | Existente | "model-123-uuid" |
| `modelo_ml_version` | String | Semver | "1.2.3" |
| `features_extraidas` | JSONB | Válido | `{...}` |
| `actor_did` | DID | Autenticado | "did:hayate:revisor-456" |
| `tenant_id` | UUID | Mismo tenant | "tenant-123-uuid" |

### 8.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `revisor_asignado_did` | DID | Si es duplicado probable |
| `fecha_asignacion` | DateTime | Si es duplicado probable |
| `fecha_revision` | DateTime | Si fue revisado |
| `decision_revisor` | Enum | Si fue revisado (EsDuplicado/NoEsDuplicado) |
| `justificacion_revisor` | String | Si fue revisado (mín 50 chars) |
| `merge_id` | UUID | Si se ejecutó merge |
| `desambiguacion_id` | UUID | Si se ejecutó desambiguación |
| `feedback_ml` | JSONB | Si hay feedback para ML |

### 8.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-05-001** | Score de similitud preciso | El score debe reflejar similitud real | 🔴 MUST |
| **RD-UMA-05-002** | Detección inmutable | Las detecciones no pueden modificarse | 🔴 MUST |
| **RD-UMA-05-003** | Historial completo | Todo cambio debe quedar registrado | 🔴 MUST |
| **RD-UMA-05-004** | Tenant isolation | Las detecciones pertenecen a un tenant | 🔴 MUST |
| **RD-UMA-05-005** | Timestamps consistentes | `created_at <= updated_at` | 🔴 MUST |
| **RD-UMA-05-006** | Features ML encriptadas | Features sensibles deben cifrarse | 🔴 MUST |
| **RD-UMA-05-007** | Hash de integridad ML | ML Model debe tener hash verifiable | 🔴 MUST |
| **RD-UMA-05-008** | PQC signature en eventos | Eventos críticos deben tener firma PQC | 🔴 MUST |
| **RD-UMA-05-009** | Justificación de revisor | Mínimo 50 caracteres | 🔴 MUST |
| **RD-UMA-05-010** | Feedback ML versionado | Feedback debe estar versionado | 🟠 SHOULD |
| **RD-UMA-05-011** | Thresholds configurables | Thresholds deben ser configurables | 🔴 MUST |
| **RD-UMA-05-012** | Métricas ML actualizadas | Métricas deben actualizarse continuamente | 🔴 MUST |

---

## 9. Requisitos de Integración

### 9.1. APIs Consumidas

| API | Sistema | Método | Timeout | Fallback |
|-----|---------|--------|---------|----------|
| **SHUGO KAGI** | Autenticación | OIDC introspection | 500ms | 401 |
| **SHUGO TORII** | RBAC | REST | 500ms | 403 |
| **SHUGO KIZUNA** | ReBAC | GraphQL | 1000ms | 403 |
| **ML Model Service** | ML inference | gRPC | 500ms | Reglas heurísticas |
| **KIZUSHI** | Audit trail + sellado | gRPC | 1000ms | Buffer + retry |
| **NOTIFY** | Notificaciones | Event | Async | Best effort |
| **UMA-01** | Creación equinos identificados | Event | Async | Queue |
| **UMA-02** | Creación equinos NN | Event | Async | Queue |
| **UMA-03** | Regularización | Event | Async | Queue |
| **UMA-04** | Gestión identificadores | Event | Async | Queue |
| **HITO** | Validación de revisores | REST | 500ms | 403 |
| **Ethics Board API** | Auditoría ética | REST | 2000ms | Manual audit |

### 9.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Detectar Duplicados** | POST | `/v1/duplicados/detectar` | OpenAPI 3.0 |
| **Listar Detecciones** | GET | `/v1/duplicados/detecciones` | OpenAPI 3.0 |
| **Consultar Detección** | GET | `/v1/duplicados/detecciones/{id}` | OpenAPI 3.0 |
| **Asignar Revisor** | POST | `/v1/duplicados/detecciones/{id}/asignar` | OpenAPI 3.0 |
| **Resolver Duplicado** | POST | `/v1/duplicados/detecciones/{id}/resolver` | OpenAPI 3.0 |
| **Ejecutar Merge** | POST | `/v1/duplicados/merge` | OpenAPI 3.0 |
| **Ejecutar Desambiguación** | POST | `/v1/duplicados/desambiguar` | OpenAPI 3.0 |
| **Consultar Cola de Revisión** | GET | `/v1/duplicados/cola-revision` | OpenAPI 3.0 |
| **Consultar Audit Trail** | GET | `/v1/duplicados/audit-trail` | OpenAPI 3.0 |
| **Configurar Thresholds** | PUT | `/v1/duplicados/config/thresholds` | OpenAPI 3.0 |
| **Consultar Métricas ML** | GET | `/v1/duplicados/metrics/ml` | OpenAPI 3.0 |

### 9.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **DuplicadoDetectado** | `uma.duplicados.detectados` | KIZUSHI, NOTIFY, UMA-01/02/03/04 |
| **DuplicadoProbableDetectado** | `uma.duplicados.probables` | KIZUSHI, NOTIFY, Revisores |
| **DuplicadoResuelto** | `uma.duplicados.resueltos` | KIZUSHI, NOTIFY |
| **IdentidadesFusionadas** | `uma.duplicados.fusionadas` | KIZUSHI, NOTIFY, UMA-01/02/03/04 |
| **DesambiguacionCompletada** | `uma.duplicados.desambiguadas` | KIZUSHI, NOTIFY, ML Model |
| **MLModelDesactivado** | `uma.duplicados.ml.desactivado` | KIZUSHI, NOTIFY, ML Engineer, Ethics Board |
| **ThresholdAjustado** | `uma.duplicados.threshold.ajustado` | KIZUSHI, ML Engineer |

### 9.4. Eventos Consumidos

| Evento | Topic | Producer | Acción |
|--------|-------|----------|--------|
| **EquinoRegistrado** | `uma.equinos.registrados` | UMA-01 | Trigger detección |
| **EquinoNNCreado** | `uma.equinos.nn.creados` | UMA-02 | Trigger detección |
| **EquinoRegularizado** | `uma.equinos.regularizados` | UMA-03 | Trigger detección |
| **IdentificadorVinculado** | `uma.identificadores.vinculados` | UMA-04 | Trigger detección |
| **FeedbackRevisor** | `uma.revisores.feedback` | UI Revisores | Update ML Model |

### 9.5. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-05-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests | 🔴 MUST |
| **RI-UMA-05-002** | Circuit breaker en ML Model | Abrir tras 5 fallos consecutivos | 🔴 MUST |
| **RI-UMA-05-003** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar | 🔴 MUST |
| **RI-UMA-05-004** | Timeouts configurables | Todos los timeouts DEBEN ser configurables | 🟠 SHOULD |
| **RI-UMA-05-005** | Correlation ID propagation | El correlation_id DEBE propagarse | 🔴 MUST |
| **RI-UMA-05-006** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-05-007** | API versioning | Todas las APIs DEBEN soportar versionado | 🔴 MUST |
| **RI-UMA-05-008** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-05-009** | Bulkhead pattern | Cada integración DEBE tener pool aislado | 🟠 SHOULD |
| **RI-UMA-05-010** | Graceful degradation | Si ML falla, usar reglas heurísticas | 🔴 MUST |
| **RI-UMA-05-011** | Integración bidireccional con UCs | UMA-01/02/03/04 DEBEN integrarse con UMA-05 | 🔴 MUST |
| **RI-UMA-05-012** | Feedback loop con ML Model | Revisiones DEBEN alimentar ML Model | 🟠 SHOULD |
| **RI-UMA-05-013** | Auditoría ética integrada | Ethics Board DEBE poder auditar decisiones | 🔴 MUST |

---

## 10. Requisitos de UI/UX

### 10.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Dashboard de Detecciones** | Vista general de detecciones | Stats, charts, filters |
| **Cola de Revisión** | Lista de duplicados probables pendientes | Table, assign button, priority |
| **Detalle de Detección** | Información completa de detección | Comparison view, score, features |
| **Vista Comparativa** | Comparación lado a lado de equinos | Side-by-side view, diff highlighting |
| **Formulario de Decisión** | Decisión del revisor | Radio buttons, justification textarea |
| **Formulario de Merge** | Configuración de merge | Field mapping, conflict resolution |
| **Formulario de Desambiguación** | Configuración de desambiguación | Reason, evidence |
| **Configuración de Thresholds** | Ajuste de thresholds | Sliders, inputs, save button |
| **Dashboard de Métricas ML** | Métricas del ML Model | Accuracy, precision, recall charts |
| **Audit Trail Viewer** | Visualizador de audit trail | Timeline, filters, export |

### 10.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-05-001** | Vista comparativa lado a lado | La UI DEBE mostrar ambos equinos lado a lado | 🔴 MUST |
| **RUI-UMA-05-002** | Highlight de similitudes | La UI DEBE resaltar similitudes entre equinos | 🟠 SHOULD |
| **RUI-UMA-05-003** | Highlight de diferencias | La UI DEBE resaltar diferencias entre equinos | 🟠 SHOULD |
| **RUI-UMA-05-004** | Visualización de score | La UI DEBE mostrar score de similitud claramente | 🔴 MUST |
| **RUI-UMA-05-005** | Visualización de features ML | La UI DEBE mostrar features extraídas por ML | 🟠 SHOULD |
| **RUI-UMA-05-006** | Confirmación de merge | La UI DEBE requerir confirmación explícita para merge | 🔴 MUST |
| **RUI-UMA-05-007** | Confirmación de desambiguación | La UI DEBE requerir confirmación para desambiguación | 🔴 MUST |
| **RUI-UMA-05-008** | Justificación obligatoria visual | La UI DEBE mostrar contador de caracteres | 🟠 SHOULD |
| **RUI-UMA-05-009** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-05-010** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-05-011** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-05-012** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-05-013** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-05-014** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-05-015** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-05-016** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-05-017** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |
| **RUI-UMA-05-018** | Export audit trail | Botón para exportar audit trail en JSON/PDF | 🟡 MAY |
| **RUI-UMA-05-019** | Explicación de decisión ML | La UI DEBE explicar por qué ML tomó la decisión | 🔴 MUST |
| **RUI-UMA-05-020** | Confidence score visible | La UI DEBE mostrar confidence del ML | 🟠 SHOULD |

---

## 11. Requisitos de Seguridad

### 11.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de ML Model | Hash verification + signature | 🔴 |
| **Tampering** | Alteración de audit trail | Append-only + PQC signatures | 🔴 |
| **Tampering** | ML poisoning | Adversarial testing + input validation | 🔴 |
| **Repudiation** | Revisor niega decisión | PQC signature + audit trail | 🔴 |
| **Information Disclosure** | Fuga de features ML | Encryption + access control | 🔴 |
| **Denial of Service** | Ataques de ML inference | Rate limiting + circuit breaker | 🟠 |
| **Elevation of Privilege** | Revisor sin permisos decide | RBAC + ABAC + ReBAC | 🔴 |

### 11.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-05-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-05-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-05-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-05-004** | RBAC check | Verificar permisos específicos de revisión | 🔴 MUST |
| **RS-UMA-05-005** | ABAC check | Verificar tenant isolation | 🔴 MUST |
| **RS-UMA-05-006** | ReBAC check | Verificar relación revisor-duplicado | 🟠 SHOULD |
| **RS-UMA-05-007** | Input sanitization | Sanitizar todos los inputs contra ML poisoning | 🔴 MUST |
| **RS-UMA-05-008** | Rate limiting | 100 detecciones/min por tenant | 🔴 MUST |
| **RS-UMA-05-009** | Audit logging | Loguear cada operación en KIZUSHI | 🔴 MUST |
| **RS-UMA-05-010** | Anomaly detection | Detectar patrones sospechosos en decisiones | 🟠 SHOULD |
| **RS-UMA-05-011** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-05-012** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-05-013** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-05-014** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-05-015** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-05-016** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-05-017** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |
| **RS-UMA-05-018** | ML Model integrity | Hash verification en cada carga | 🔴 MUST |
| **RS-UMA-05-019** | Adversarial testing | Testing contra ML poisoning | 🔴 MUST |
| **RS-UMA-05-020** | KYC para revisores | Revisores DEBEN tener KYC validado | 🔴 MUST |

---

## 12. Requisitos de Privacidad

### 12.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **Features ML** | 🔴 Crítico | Consentimiento explícito | Según modelo |
| **Score de similitud** | 🟠 Restringido | Consentimiento | Permanente |
| **Información de equinos comparados** | 🟠 Restringido | Consentimiento | Permanente |
| **Decisiones de revisores** | 🟡 Confidencial | Consentimiento | Permanente |
| **Justificaciones de revisores** | 🔴 Crítico | Consentimiento | Permanente |
| **Audit trail** | 🔴 Crítico | Legal obligation | Permanente |
| **Feedback ML** | 🟠 Restringido | Consentimiento | Según modelo |
| **Métricas ML** | 🟢 Público | Legitimate interest | Permanente |

### 12.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-05-001** | Consentimiento granular | El actor DEBE tener consentimiento explícito | 🔴 MUST |
| **RP-UMA-05-002** | ZKP para features ML | Usar ZKP para proteger features sensibles | 🔴 MUST |
| **RP-UMA-05-003** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-05-004** | Purpose limitation | Datos solo para detección de duplicados | 🔴 MUST |
| **RP-UMA-05-005** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-05-006** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-05-007** | Right to be forgotten | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-05-008** | Right to access | Soportar DSAR | 🔴 MUST |
| **RP-UMA-05-009** | Right to portability | Soportar exportación JSON/PDF | 🟠 SHOULD |
| **RP-UMA-05-010** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-05-011** | Privacy impact assessment | DPIA completado para ML | 🔴 MUST |
| **RP-UMA-05-012** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-05-013** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-05-014** | Publication Firewall | Sanitizar PII en perfiles públicos | 🔴 MUST |
| **RP-UMA-05-015** | Privacy by default | Visibilidad default = Privado | 🔴 MUST |
| **RP-UMA-05-016** | ML Model privacy | Proteger privacidad en entrenamiento ML | 🔴 MUST |
| **RP-UMA-05-017** | Differential privacy | Considerar differential privacy en ML | 🟠 SHOULD |

---

## 13. Requisitos de Compliance

### 13.1. Matriz de Compliance

| Regulación | Artículo | Requisito | Implementación | Verificación |
|------------|----------|-----------|----------------|--------------|
| **GDPR** | Art. 5 | Principios de tratamiento | Data minimization, purpose limitation | DPO audit |
| **GDPR** | Art. 6 | Base legal | Consentimiento + contrato | Legal review |
| **GDPR** | Art. 9 | Datos sensibles | Consentimiento explícito | Consent tracking |
| **GDPR** | Art. 22 | Automated decisions | Derecho a apelación humana | Ethics audit |
| **GDPR** | Art. 25 | Privacy by Design | ZKP, encryption, audit trail | Security audit |
| **GDPR** | Art. 30 | ROPA | Registro en ROPA | DPO audit |
| **GDPR** | Art. 32 | Seguridad | AES-256-GCM, TLS 1.3 | Pen test |
| **Ley 25.326** | Art. 5 | Principios | Equivalentes GDPR | Legal audit AR |
| **Ley 25.326** | Art. 14 | Derechos ARCO | DSAR implementation | DPO audit |
| **Ley 14.346** | Art. 3 | Identificación única | Detección de duplicados | SENASA integration |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **IEEE 7010** | — | Well-being metrics | 100% de métricas | Ethics audit |
| **NIST AI RMF** | — | AI risk management | 100% de risk management | Ethics audit |
| **W3C DID Core** | — | Identidad descentralizada | DID management | W3C compliance |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **RFC 3161** | — | Timestamp | TSA integration | Crypto audit |

### 13.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-05-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-05-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-05-003** | Ley 14.346 compliance | Cumplir bienestar animal | 🔴 MUST |
| **RC-UMA-05-004** | GDPR Art. 22 compliance | Automated decisions con apelación humana | 🔴 MUST |
| **RC-UMA-05-005** | IEEE 7010 compliance | Well-being metrics para IA | 🔴 MUST |
| **RC-UMA-05-006** | NIST AI RMF compliance | AI risk management | 🔴 MUST |
| **RC-UMA-05-007** | W3C DID compliance | DID gestionado según W3C standard | 🔴 MUST |
| **RC-UMA-05-008** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-05-009** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-05-010** | RFC 3161 timestamp compliance | Timestamp de TSA confiable | 🔴 MUST |
| **RC-UMA-05-011** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-05-012** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-05-013** | DPIA completed | DPIA aprobado por DPO + Ethics Board | 🔴 MUST |
| **RC-UMA-05-014** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-05-015** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-05-016** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-05-017** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |
| **RC-UMA-05-018** | Ethics Board approval | Aprobación del Ethics Board | 🔴 MUST |
| **RC-UMA-05-019** | AI transparency report | Reporte periódico de transparencia | 🟠 SHOULD |

---

## 14. Requisitos de Ética en IA

### 14.1. Principios de Ética en IA

| # | Principio | Descripción | Implementación en UC05 |
|---|-----------|-------------|------------------------|
| **E1** | **Transparencia** | Decisiones ML deben ser explicables | Explicación de score de similitud |
| **E2** | **Fairness** | Sin bias por raza, edad, ubicación | Testing de fairness en ML Model |
| **E3** | **Accountability** | Responsable humano identificado | Revisor humano como responsable final |
| **E4** | **Privacy** | Protección de datos personales | ZKP, encryption, data minimization |
| **E5** | **Safety** | ML Model no debe causar daño | Fallback a reglas heurísticas |
| **E6** | **Security** | Protección contra ataques | Adversarial testing, input validation |
| **E7** | **Inclusiveness** | Beneficia a todos los stakeholders | Revisión humana obligatoria |
| **E8** | **Reliability** | ML Model debe ser consistente | Métricas de accuracy monitoreadas |

### 14.2. Requisitos de Ética en IA

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RE-UMA-05-001** | Explicabilidad de decisiones ML | El sistema DEBE explicar por qué ML detectó duplicado | 🔴 MUST |
| **RE-UMA-05-002** | Transparencia de thresholds | Los thresholds DEBEN ser públicos y explicables | 🔴 MUST |
| **RE-UMA-05-003** | Fairness testing | El ML Model DEBE pasar tests de fairness | 🔴 MUST |
| **RE-UMA-05-004** | Bias detection | El sistema DEBE detectar bias en decisiones ML | 🔴 MUST |
| **RE-UMA-05-005** | Bias mitigation | El sistema DEBE mitigar bias detectado | 🔴 MUST |
| **RE-UMA-05-006** | Human oversight | Revisor humano DEBE supervisar decisiones críticas | 🔴 MUST |
| **RE-UMA-05-007** | Right to explanation | Usuarios DEBEN poder solicitar explicación | 🔴 MUST |
| **RE-UMA-05-008** | Right to appeal | Usuarios DEBEN poder apelar decisiones ML | 🔴 MUST |
| **RE-UMA-05-009** | Ethics Board review | Ethics Board DEBE revisar modelo cada 6 meses | 🔴 MUST |
| **RE-UMA-05-010** | Public transparency report | Publicar reporte de transparencia anualmente | 🟠 SHOULD |
| **RE-UMA-05-011** | Stakeholder consultation | Consultar stakeholders en cambios de modelo | 🔴 MUST |
| **RE-UMA-05-012** | Impact assessment | Evaluar impacto social del ML Model | 🔴 MUST |
| **RE-UMA-05-013** | Documentation completa | Documentar entrenamiento, datos, métricas | 🔴 MUST |
| **RE-UMA-05-014** | Versioning de modelos | Versionar ML Models con changelog | 🔴 MUST |
| **RE-UMA-05-015** | Rollback capability | Poder revertir a versión anterior de modelo | 🔴 MUST |
| **RE-UMA-05-016** | Consentimiento informado | Informar a usuarios sobre uso de ML | 🔴 MUST |
| **RE-UMA-05-017** | Opt-out mechanism | Mecanismo para optar por no usar ML | 🟠 SHOULD |
| **RE-UMA-05-018** | Data provenance | Documentar origen de datos de entrenamiento | 🔴 MUST |
| **RE-UMA-05-019** | Model cards | Publicar model cards con limitaciones | 🔴 MUST |
| **RE-UMA-05-020** | Continuous monitoring | Monitorear ML Model continuamente | 🔴 MUST |

---

## 15. Restricciones y Supuestos

### 15.1. Restricciones

| ID | Restricción | Impacto |
|----|-------------|---------|
| **CON-01** | PostgreSQL 15+ como base de datos principal | Limita opciones de NoSQL |
| **CON-02** | AWS como cloud provider principal | Vendor lock-in mitigado con multi-cloud |
| **CON-03** | Kubernetes como orquestador | Requiere expertise en K8s |
| **CON-04** | OpenTelemetry como estándar de observabilidad | Overhead de instrumentation |
| **CON-05** | PQC libraries aún en estandarización NIST | Riesgo de cambios de spec |
| **CON-06** | Budget de USD 2.5M para Fase 1 | Limita alcance |
| **CON-07** | Timeline de 18 semanas para MVP | Presión de tiempo |
| **CON-08** | Equipo de 12 personas en Fase 1 | Capacidad limitada |
| **CON-09** | Idioma español como principal | i18n necesario para expansión |
| **CON-10** | Cumplimiento GDPR + Ley 25.326 + Ley 14.346 simultáneo | Complejidad regulatoria |
| **CON-11** | ML Model requiere GPU para inference | Costo de infraestructura |
| **CON-12** | Ethics Board debe aprobar cada cambio de modelo | Tiempo de aprobación |
| **CON-13** | Revisores humanos deben tener KYC validado | Costo de validación |
| **CON-14** | Audit trail debe ser inmutable por 20 años | Costo de storage |

### 15.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | ML Model puede entrenarse con dataset suficiente | PoC + data audit | Fallback a reglas heurísticas |
| **ASM-02** | Accuracy del ML Model > 0.95 | Testing exhaustivo | Desactivación automática |
| **ASM-03** | Revisores humanos están disponibles 24/7 | Staffing plan | Reasignación automática |
| **ASM-04** | KIZUSHI soporta alta carga de audit trail | Load testing | Buffer + DLQ |
| **ASM-05** | Ethics Board responde en tiempo razonable | SLA con Ethics Board | Retraso en aprobación |
| **ASM-06** | GPU cluster está disponible para ML inference | Infrastructure planning | Fallback a CPU (lento) |
| **ASM-07** | Los usuarios aceptan decisiones ML con supervisión humana | User research | Rechazo del sistema |
| **ASM-08** | SENASA/Stud Book/FEI aceptan detección de duplicados | Partnership agreements | Integración manual |
| **ASM-09** | Dataset de entrenamiento es representativo | Data audit | Bias en ML Model |
| **ASM-10** | Thresholds configurables son suficientes | Testing | Falsos positivos/negativos |

---

## 16. Dependencias

### 16.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **NOTIFY (notificaciones)** | Async | 🟢 No | Best effort |
| **ML Model Service** | ML inference | 🔴 Sí | Reglas heurísticas |
| **UMA-01** | Creación equinos | 🟠 Parcial | Sin detección |
| **UMA-02** | Creación equinos NN | 🟠 Parcial | Sin detección |
| **UMA-03** | Regularización | 🟠 Parcial | Sin detección |
| **UMA-04** | Gestión identificadores | 🟠 Parcial | Sin detección |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |
| **S3 WORM** | Storage | 🔴 Sí | Ninguno |
| **GPU Cluster** | ML inference | 🔴 Sí | CPU fallback (lento) |
| **Ethics Board** | Governance | 🟠 Parcial | Manual audit |

### 16.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **Dataset de entrenamiento** | Data | 🔴 Crítica | Data augmentation |
| **ML frameworks (TensorFlow/PyTorch)** | Software | 🔴 Crítica | Framework alternativo |
| **TSA Provider** | Timestamp | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | Key management | 🔴 Crítica | On-prem HSM |

### 16.3. Dependencias de UCs Anteriores

| UC | Dependencia | Tipo |
|----|-------------|------|
| **UMA-01** | Modelo de equino identificado | 🟠 Alta |
| **UMA-02** | Modelo de equino NN | 🟠 Alta |
| **UMA-03** | Equino regularizado | 🟠 Alta |
| **UMA-04** | Identificadores vinculados | 🔴 Crítica |

---

## 17. Criterios de Aceptación (Alto Nivel)

### 17.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | El sistema detecta duplicados exactos (score > 0.95) automáticamente | Integration test |
| **AC-02** | El sistema detecta duplicados probables (score 0.80-0.95) para revisión manual | Integration test |
| **AC-03** | El sistema bloquea vinculación cuando detecta duplicado exacto | Integration test |
| **AC-04** | El sistema flaggea vinculación cuando detecta duplicado probable | Integration test |
| **AC-05** | El sistema asigna duplicados probables a revisores automáticamente | Integration test |
| **AC-06** | El revisor puede decidir "Es duplicado" o "No es duplicado" | UX test |
| **AC-07** | El sistema ejecuta merge de identidades cuando se confirma duplicado | Integration test |
| **AC-08** | El sistema ejecuta desambiguación cuando se confirma no duplicado | Integration test |
| **AC-09** | El audit trail es completo e inmutable | Integration test |
| **AC-10** | Los eventos se emiten y sellan con PQC + LTV | Integration test |
| **AC-11** | Los stakeholders son notificados apropiadamente | Integration test |
| **AC-12** | El ML Model tiene accuracy > 0.95 | ML test |
| **AC-13** | El sistema hace fallback a reglas heurísticas cuando ML falla | Integration test |
| **AC-14** | El sistema reasigna duplicados tras timeout de revisor | Integration test |
| **AC-15** | Los thresholds son configurables por tipo de identificador | Admin test |
| **AC-16** | El sistema detecta bias en ML Model | Fairness test |
| **AC-17** | El Ethics Board puede auditar decisiones ML | Ethics audit |
| **AC-18** | Los usuarios pueden apelar decisiones ML | UX test |

### 17.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 de detección < 1000ms | Load test |
| **AC-NF-02** | Throughput > 100 detecciones/s | Stress test |
| **AC-NF-03** | Disponibilidad > 99.99% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 95% | Usability test |
| **AC-NF-08** | NPS > 60 en beta testing | Survey |
| **AC-NF-09** | 100% de eventos sellados con PQC + LTV | Crypto audit |
| **AC-NF-10** | 100% de audit trail inmutable | Database audit |
| **AC-NF-11** | Accuracy ML > 0.95 | ML metrics |
| **AC-NF-12** | Precision ML > 0.90 | ML metrics |
| **AC-NF-13** | Recall ML > 0.90 | ML metrics |
| **AC-NF-14** | Falsos positivos < 5% | ML metrics |
| **AC-NF-15** | Falsos negativos < 5% | ML metrics |
| **AC-NF-16** | 100% de decisiones ML explicables | Explainability test |
| **AC-NF-17** | 100% de decisiones ML con supervisión humana | Ethics audit |
| **AC-NF-18** | 0 bias detectado en ML Model | Fairness test |

### 17.3. Definition of Done (DoD) del UC

Un UC UMA-05 está "Done" cuando:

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
- [ ] Legal audit aprobado (GDPR, Ley 14.346)
- [ ] **Ethics audit aprobado (IEEE 7010, NIST AI RMF, GDPR Art. 22)**
- [ ] **ML Model accuracy > 0.95**
- [ ] **ML Model fairness test aprobado**
- [ ] **ML Model explainability test aprobado**
- [ ] Documentation actualizada (OpenAPI, ADRs, model cards)
- [ ] Traceability matrix actualizada
- [ ] BDD scenarios aprobados por Product Owner
- [ ] UAT con 10 santuarios beta completado
- [ ] **UAT con Ethics Board completado**
- [ ] Deploy a producción con monitoring activo
- [ ] Runbook de operación documentado
- [ ] Post-mortem process listo
- [ ] Integración con UMA-01/02/03/04 validada
- [ ] Integración con ML Model validada
- [ ] **Integración con Ethics Board validada**

---

## 18. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Creación de equino | Es UC separado | UMA-01, UMA-02 |
| Regularización de NN | Es UC separado | UMA-03 |
| Gestión de identificadores | Es UC separado | UMA-04 |
| Entrenamiento inicial del ML Model | Es tarea de ML Engineer | ML pipeline |
| Desarrollo del ML Model | Es tarea de ML Engineer | ML pipeline |
| Auditoría ética externa | Es tarea de Ethics Board | Ethics process |
| Notificaciones generales | Otro motor | NOTIFY |
| Portal público | Otro motor | OMOTE |
| Gestión de denuncias | Otro motor | HOUSHI |

---

## 19. Trazabilidad

### 19.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-003: Integridad de identidad equina |
| **Stakeholder need** | SN-005: Sistema debe detectar y resolver duplicados |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino con integridad |
| **Business Rules** | BR-UMA-053 a BR-UMA-100 |
| **UC ID** | UMA-05 (en `04_Master_UC_Registry.md`) |

### 19.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/duplicados/detectar`, etc. (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `DuplicadoDetectado`, `IdentidadesFusionadas`, etc. (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `DeteccionDuplicado`, `ColaRevisionDuplicados`, `MergeIdentidades`, etc. (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-05-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 22, IEEE 7010, NIST AI RMF, Ley 14.346 |
| **ADRs** | ADR-UMA-05-001 a ADR-UMA-05-010 |
| **Riesgos** | RISK-TECH-005, RISK-SEC-005, RISK-ETH-001 |

### 19.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| **RF-001** | POST /v1/duplicados/detectar | DuplicadoDetectado | DeteccionDuplicado | UMA-05-T-I-01 | Ley 14.346 |
| **RF-002** | POST /v1/duplicados/detectar | DuplicadoProbableDetectado | DeteccionDuplicado | UMA-05-T-I-02 | Ley 14.346 |
| **RF-003** | POST /v1/duplicados/detectar | — | ScoreSimilitud | UMA-05-T-U-01 | — |
| **RF-011** | POST /v1/duplicados/detectar | — | MLModel | UMA-05-T-ML-01 | IEEE 7010 |
| **RF-019** | GET /v1/duplicados/cola-revision | — | ColaRevisionDuplicados | UMA-05-T-I-03 | — |
| **RF-027** | POST /v1/duplicados/merge | IdentidadesFusionadas | MergeIdentidades | UMA-05-T-I-04 | GDPR Art. 22 |
| **RF-033** | POST /v1/duplicados/desambiguar | DesambiguacionCompletada | Desambiguacion | UMA-05-T-I-05 | GDPR Art. 22 |
| **RF-036** | GET /v1/duplicados/audit-trail | — | AuditEntry | UMA-05-T-I-06 | ISO 27001 |
| **RF-043** | POST /v1/duplicados/detectar | DuplicadoDetectado | — | UMA-05-T-I-07 | — |
| **RF-054** | — | — | NOTIFY | UMA-05-T-I-08 | — |
| **RF-060** | POST /v1/duplicados/detectar | — | — | UMA-05-T-I-09 | — |
| **RF-071** | PUT /v1/duplicados/config/thresholds | ThresholdAjustado | Threshold | UMA-05-T-AD-01 | — |
| **RNF-001** | POST /v1/duplicados/detectar | — | — | UMA-05-T-P-01 | SLA |
| **RNF-021** | — | — | MLModel | UMA-05-T-ML-02 | IEEE 7010 |
| **RNF-047** | — | — | MLModel | UMA-05-T-ETH-01 | IEEE 7010 |

---

## 20. ADRs del UC

### 20.1. ADR-UMA-05-001: Detección en Dos Niveles (Exacto vs. Probable)

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados tiene diferentes niveles de certeza que requieren diferentes acciones.
- **Decisión:** Implementar detección en dos niveles: exacto (score > 0.95) con bloqueo automático, y probable (score 0.80-0.95) con revisión manual.
- **Consecuencias:**
  - ✅ Bloqueo automático de duplicados ciertos
  - ✅ Revisión humana de casos ambiguos
  - ✅ Balance entre automatización y supervisión humana
  - ⚠️ Requiere ML Model con alta accuracy
  - ⚠️ Necesita revisores humanos capacitados
  - ⚠️ Costo de revisión manual

### 20.2. ADR-UMA-05-002: ML Model con Fallback a Reglas Heurísticas

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model puede fallar o no estar disponible.
- **Decisión:** Implementar ML Model como detector principal, con fallback a reglas heurísticas cuando ML no está disponible.
- **Consecuencias:**
  - ✅ Alta accuracy con ML
  - ✅ Resiliencia ante fallos de ML
  - ✅ Continuidad del servicio
  - ⚠️ Reglas heurísticas tienen menor accuracy
  - ⚠️ Requiere mantenimiento de dos sistemas
  - ⚠️ Posible inconsistencia entre ML y reglas

### 20.3. ADR-UMA-05-003: Revisión Humana Obligatoria para Duplicados Probables

- **Estado**: ✅ Accepted
- **Contexto:** GDPR Art. 22 requiere supervisión humana para decisiones automatizadas significativas.
- **Decisión:** Implementar revisión humana obligatoria para todos los duplicados probables antes de cualquier acción.
- **Consecuencias:**
  - ✅ Cumplimiento GDPR Art. 22
  - ✅ Decisiones más precisas
  - ✅ Accountability clara
  - ⚠️ Requiere revisores humanos
  - ⚠️ Latencia en resolución
  - ⚠️ Costo de personal

### 20.4. ADR-UMA-05-004: Merge Atómico de Identidades

- **Estado**: ✅ Accepted
- **Contexto:** El merge de identidades es una operación crítica que debe ser atómica para mantener integridad.
- **Decisión:** Implementar merge como transacción atómica con rollback automático si falla.
- **Consecuencias:**
  - ✅ Integridad de datos garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 20.5. ADR-UMA-05-005: Feedback Loop para ML Model

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model necesita mejorar continuamente con feedback de revisores humanos.
- **Decisión:** Implementar feedback loop donde decisiones de revisores alimentan el entrenamiento del ML Model.
- **Consecuencias:**
  - ✅ ML Model mejora continuamente
  - ✅ Reducción de falsos positivos/negativos
  - ✅ Adaptación a casos específicos
  - ⚠️ Requiere versionado de modelos
  - ⚠️ Necesita validación de feedback
  - ⚠️ Riesgo de overfitting

### 20.6. ADR-UMA-05-006: Audit Trail Inmutable con PQC

- **Estado**: ✅ Accepted
- **Contexto:** Todas las decisiones de detección y resolución deben ser auditables e inmutables.
- **Decisión:** Implementar audit trail inmutable con firmas PQC + LTV en KIZUSHI WORM.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Storage adicional
  - ⚠️ Complejidad de PQC
  - ⚠️ Costo de WORM storage

### 20.7. ADR-UMA-05-007: Thresholds Configurables por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Diferentes tipos de identificadores tienen diferentes características y requieren diferentes thresholds.
- **Decisión:** Implementar thresholds configurables por tipo de identificador (microchip, UELN, nombre, foto, etc.).
- **Consecuencias:**
  - ✅ Optimización por tipo
  - ✅ Flexibilidad de configuración
  - ✅ Mejor accuracy
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere administración
  - ⚠️ Posible inconsistencia entre tipos

### 20.8. ADR-UMA-05-008: Ajuste Automático de Thresholds

- **Estado**: ✅ Accepted
- **Contexto:** Los thresholds pueden necesitar ajuste según métricas de accuracy del ML Model.
- **Decisión:** Implementar ajuste automático de thresholds basado en métricas de accuracy, precision, recall.
- **Consecuencias:**
  - ✅ Optimización continua
  - ✅ Adaptación a cambios
  - ✅ Mejor performance
  - ⚠️ Requiere monitoreo continuo
  - ⚠️ Posible oscilación
  - ⚠️ Necesita supervisión humana

### 20.9. ADR-UMA-05-009: Integración Bidireccional con UCs

- **Estado**: ✅ Accepted
- **Contexto:** UMA-05 debe integrarse con UMA-01, 02, 03, 04 para detección en tiempo real.
- **Decisión:** Implementar integración bidireccional: UCs llaman a UMA-05 para detección, UMA-05 notifica a UCs de bloqueos.
- **Consecuencias:**
  - ✅ Detección en tiempo real
  - ✅ Prevención de duplicados
  - ✅ Integridad del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 20.10. ADR-UMA-05-010: Ethics Board Oversight

- **Estado**: ✅ Accepted
- **Contexto:** El uso de ML para detección de duplicados requiere supervisión ética.
- **Decisión:** Implementar supervisión del Ethics Board con revisión periódica del ML Model y sus decisiones.
- **Consecuencias:**
  - ✅ Cumplimiento ético
  - ✅ Transparencia
  - ✅ Accountability
  - ⚠️ Requiere Ethics Board activo
  - ⚠️ Tiempo de aprobación
  - ⚠️ Costo de supervisión

---

## 21. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA05-001** | ML Model tiene accuracy < 0.95 | 3 | 5 | 15 | Testing exhaustivo + fallback a reglas | ML Engineer |
| **RISK-UMA05-002** | ML Model tiene bias | 2 | 5 | 10 | Fairness testing + Ethics Board review | ML Engineer + Ethics |
| **RISK-UMA05-003** | ML poisoning attack | 2 | 5 | 10 | Adversarial testing + input validation | Security Lead |
| **RISK-UMA05-004** | Falsos positivos altos | 3 | 4 | 12 | Ajuste de thresholds + revisión humana | ML Engineer |
| **RISK-UMA05-005** | Falsos negativos altos | 3 | 4 | 12 | Ajuste de thresholds + detección secundaria | ML Engineer |
| **RISK-UMA05-006** | ML Model no disponible | 3 | 4 | 12 | Fallback a reglas heurísticas | SRE Lead |
| **RISK-UMA05-007** | Revisores humanos no disponibles | 3 | 3 | 9 | Reasignación automática + escalado | Operations Lead |
| **RISK-UMA05-008** | Merge falla por inconsistencia | 2 | 5 | 10 | Rollback automático + validación previa | Architect |
| **RISK-UMA05-009** | Audit trail se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-UMA05-010** | Ethics Board no aprueba modelo | 2 | 5 | 10 | Revisión temprana + documentación completa | Ethics Lead |
| **RISK-UMA05-011** | GPU cluster no disponible | 2 | 4 | 8 | Fallback a CPU + auto-scaling | SRE Lead |
| **RISK-UMA05-012** | Dataset de entrenamiento insuficiente | 3 | 4 | 12 | Data augmentation + active learning | ML Engineer |
| **RISK-UMA05-013** | Thresholds mal configurados | 3 | 3 | 9 | Testing exhaustivo + monitoreo | ML Engineer |
| **RISK-UMA05-014** | Integración con UCs falla | 3 | 4 | 12 | Contract testing + circuit breakers | Integration Lead |
| **RISK-UMA05-015** | Usuarios rechazan decisiones ML | 3 | 3 | 9 | Transparencia + right to appeal | Product Owner |

---

## 22. Estimación de Esfuerzo

### 22.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (detección + resolución)** | XL (Extra Large) | 77 RFs, ML integration, merge, desambiguación |
| **ML Model (training + inference)** | XL (Extra Large) | Múltiples modelos, fairness testing, versioning |
| **Domain Model (entidades + VOs)** | L (Large) | 10 entidades, 6 VOs, múltiples invariantes |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM + audit trail |
| **Frontend (cola revisión + merge UI)** | L (Large) | UI compleja con comparación lado a lado |
| **Testing (unit + integration + E2E + ML)** | XL (Extra Large) | 77 RFs + 87 RNFs + ML testing + fairness testing |
| **Security (auth, encryption, audit)** | L (Large) | Reutiliza patrones de UCs anteriores |
| **Privacy (ZKP, consent, DPIA)** | L (Large) | ZKP para features, DPIA para ML |
| **Ethics (IEEE 7010, NIST AI RMF)** | XL (Extra Large) | Fairness testing, explainability, accountability |
| **Integration (UMA-01/02/03/04)** | L (Large) | 4 integraciones bidireccionales |
| **Documentation** | M (Medium) | Plantillas existentes |
| **TOTAL** | **XXXL (Extra Extra Extra Large)** | Sprint 5-6 (10 semanas) |

### 22.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 80 | 16 stories de 5 pts promedio |
| ML Model | 100 | 20 stories (training, inference, fairness) |
| Frontend | 50 | 10 stories |
| Integration | 60 | 12 stories (4 UCs + ML + Ethics) |
| Testing | 60 | 12 stories |
| Security/Privacy | 30 | 6 stories |
| Ethics | 40 | 8 stories (fairness, explainability, accountability) |
| Documentation | 15 | 3 stories |
| **TOTAL** | **435** | ~22 sprints con equipo de 6 devs + 2 ML engineers + 1 ethics specialist |

### 22.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + ML Model v0.1 |
| **Sprint 2** | 2 semanas | Backend completo + ML Model v0.5 + integration tests |
| **Sprint 3** | 2 semanas | Frontend (cola revisión + merge UI) + ML Model v1.0 |
| **Sprint 4** | 2 semanas | Integrations (UMA-01/02/03/04) + fairness testing |
| **Sprint 5** | 2 semanas | Security, privacy, ethics, performance, UAT |
| **TOTAL** | **10 semanas** | UC listo para producción |

---

## 23. Referencias Cruzadas

### 23.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (creación con ID) |
| `01_Requirements_Specification.md` (UMA-02) | UC complementario (creación NN) |
| `01_Requirements_Specification.md` (UMA-03) | UC complementario (regularización) |
| `01_Requirements_Specification.md` (UMA-04) | UC complementario (gestión CRUD) |
| `01_EPIC_Domain_Model.md` | Entidades usadas |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
| `03_Business_Rules_Catalog.md` | Reglas aplicadas (BR-UMA-053 a BR-UMA-100) |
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

### 23.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | Formato del documento |
| `02_Naming_and_ID_Conventions.md` | IDs de requisitos |
| `09_Cryptographic_Standards.md` | PQC, LTV, ZKP |
| **`10_AI_Ethics_Standards.md`** | **Crítico para UC05**: Ética en IA |
| `11_Privacy_Framework.md` | GDPR, Ley 25.326 |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 23.3. Estándares Externos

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
| **GDPR Art. 22** | https://gdpr.eu/article-22-right-not-to-be-subject-to-automated-decision-making/ | Automated decisions |
| **Ley 14.346** | http://www.sai.gob.ar/ | Bienestar animal Argentina |
| **Ley 25.326** | http://www.sai.gob.ar/ | Protección de datos Argentina |
| **SENASA Res. 211/2019** | https://www.argentina.gob.ar/senasa | Identificación equina |
| **WCAG 2.1** | https://www.w3.org/TR/WCAG21/ | Accesibilidad |
| **IEEE 7010** | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **ISO/IEC 25010** | https://www.iso.org/standard/35733.html | Quality models |
| **ISO/IEC 24029** | https://www.iso.org/standard/74286.html | ML assessment |
| **ISO/IEC 23894** | https://www.iso.org/standard/73517.html | AI risk management |

---

## 24. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-05 con 77 RFs, 87 RNFs, 12 RDs, 13 RIs, 20 RUIs, 20 RSs, 17 RPs, 19 RCs, 20 REs, pre/postcondiciones, actores, flujos principales/alternativos/excepciones, trazabilidad, 10 ADRs, 15 riesgos, estimación de esfuerzo y referencias cruzadas |

---

## 25. Anexos

- **Anexo A:** JSON Schema del Request (DetectarDuplicadosRequest)
- **Anexo B:** JSON Schema del Response (DeteccionDuplicadoResponse)
- **Anexo C:** CloudEvent Schema (DuplicadoDetectado)
- **Anexo D:** CloudEvent Schema (DuplicadoProbableDetectado)
- **Anexo E:** CloudEvent Schema (DuplicadoResuelto)
- **Anexo F:** CloudEvent Schema (IdentidadesFusionadas)
- **Anexo G:** CloudEvent Schema (DesambiguacionCompletada)
- **Anexo H:** OPA/Rego Policy (uma:duplicado:*)
- **Anexo I:** Wireframe de Cola de Revisión
- **Anexo J:** Wireframe de Vista Comparativa
- **Anexo K:** Wireframe de Formulario de Merge
- **Anexo L:** Matriz de Trazabilidad completa del UC
- **Anexo M:** Glosario de términos específicos del UC
- **Anexo N:** Referencias a estándares IEEE 7010, NIST AI RMF
- **Anexo O:** ML Model Card Template
- **Anexo P:** Fairness Testing Protocol
- **Anexo Q:** Ethics Board Review Checklist
- **Anexo R:** Dataset Requirements for ML Training
- **Anexo S:** ML Model Versioning Strategy
- **Anexo T:** Feedback Loop Design
- **Anexo U:** Threshold Configuration Guide
- **Anexo V:** Revisor Training Manual
- **Anexo W:** Merge Operation Specification
- **Anexo X:** Desambiguación Operation Specification

---

<div align="center">
<i>馬 — "Caballo" — La integridad de identidad como pilar fundamental del ecosistema HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-05. Acceso obligatorio para Product Owners, Tech Leads, QA Leads, ML Engineers, Ethics Board, Legal Counsel y auditores.</i>
</div>