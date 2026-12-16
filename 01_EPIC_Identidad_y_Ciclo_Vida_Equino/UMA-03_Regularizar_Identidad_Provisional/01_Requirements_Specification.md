# 01_Requirements_Specification — Especificación de Requisitos del Caso de Uso UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Tech Leads, QA Leads, Security Engineers, DPO, Legal Counsel y auditores de calidad  
> **Estándar de Referencia:** IEEE 830 / ISO/IEC/IEEE 29148 (Software Requirements Specification)  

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

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-03: Regularizar Identidad Provisional**. Es el contrato formal entre negocio, desarrollo, QA, seguridad, legal y compliance para la implementación de este UC, que constituye el **puente crítico entre equinos NN (no identificados) y equinos identificados** en el ecosistema HAYATE.

### 1.2. Alcance del Documento

Este documento cubre:

- ✅ Todos los **requisitos funcionales** (RF) del UC con IDs únicos
- ✅ Todos los **requisitos no funcionales** (RNF) con targets numéricos
- ✅ Requisitos de **datos, integración, UI/UX, seguridad, privacidad y compliance**
- ✅ **Precondiciones, postcondiciones** y flujos principales/alternativos/excepciones
- ✅ **Criterios de aceptación** de alto nivel (detallados en `14_Acceptance_Criteria_BDD.md`)
- ✅ **Trazabilidad** hacia requisitos de negocio, APIs, eventos, tests y compliance
- ✅ **ADRs** específicos del UC
- ✅ **Riesgos** específicos del UC
- ✅ **Estimación de esfuerzo** para planning

### 1.3. Audiencia Objetivo

| Audiencia | Uso del Documento |
|-----------|-------------------|
| **Product Owner** | Validar alcance, priorizar, aceptar entrega |
| **Tech Lead / Arquitecto** | Diseñar implementación, evaluar viabilidad |
| **Desarrolladores Backend/Frontend** | Implementar funcionalidad |
| **QA Lead / Test Engineers** | Diseñar suites de test, validar aceptación |
| **Security Engineer** | Validar requisitos de seguridad |
| **DPO** | Validar requisitos de privacidad |
| **Legal Counsel** | Validar compliance regulatorio (Ley 14.346, SENASA) |
| **SRE** | Validar NFRs de disponibilidad y performance |
| **UX Designer** | Validar requisitos de interfaz |
| **Auditores** | Verificar trazabilidad y cumplimiento |

### 1.4. Convenciones del Documento

| Convención | Significado |
|------------|-------------|
| **RF-UMA-03-XXX** | Requisito Funcional del UC UMA-03 |
| **RNF-UMA-03-XXX** | Requisito No Funcional del UC UMA-03 |
| **RD-UMA-03-XXX** | Requisito de Datos del UC UMA-03 |
| **RI-UMA-03-XXX** | Requisito de Integración del UC UMA-03 |
| **RUI-UMA-03-XXX** | Requisito de UI/UX del UC UMA-03 |
| **RS-UMA-03-XXX** | Requisito de Seguridad del UC UMA-03 |
| **RP-UMA-03-XXX** | Requisito de Privacidad del UC UMA-03 |
| **RC-UMA-03-XXX** | Requisito de Compliance del UC UMA-03 |
| **🔴 / 🟠 / 🟡 / 🟢** | Prioridad: Crítica / Alta / Media / Baja |
| **MUST / SHOULD / MAY** | Obligatoriedad (RFC 2119) |

### 1.5. Definiciones y Acrónimos

| Término | Definición |
|---------|-----------|
| **UC** | Use Case (Caso de Uso) |
| **RF / RNF** | Requisito Funcional / No Funcional |
| **DID** | Decentralized Identifier (W3C) |
| **DID Provisional** | DID temporal con prefijo "nn" (`did:hayate:nn:{uuid}`) |
| **DID Definitivo** | DID final sin prefijo (`did:hayate:{uuid}`) |
| **VC** | Verifiable Credential (W3C) |
| **PQC** | Post-Quantum Cryptography |
| **ZKP** | Zero-Knowledge Proof |
| **LTV** | Long-Term Validation (RFC 3126) |
| **UELN** | Universal Equine Life Number |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria (AR) |
| **NN** | Equino No Identificado |
| **Regularización** | Proceso de convertir NN → Identificado |
| **SLA / SLO / SLI** | Service Level Agreement / Objective / Indicator |
| **TTL** | Time To Live |
| **p50 / p95 / p99** | Percentiles de latencia |
| **MUST / SHOULD / MAY** | Obligatoriedad según RFC 2119 |
| **Legal Hold** | Retención legal de datos por orden judicial o denuncia |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-03: Regularizar Identidad Provisional** permite que un actor autorizado (coordinador de santuario, veterinario o propietario) convierta un **equino NN** (registrado previamente vía UMA-02) en un **equino identificado**, vinculándole al menos un identificador verificable (microchip ISO 11784/11785 y/o UELN).

El UC es responsable de:

1. **Validar** que el equino NN existe y está en estado `NN`
2. **Verificar** que no ha vencido el deadline de regularización (90 días)
3. **Validar** los nuevos identificadores (microchip/UELN) contra SENASA/Stud Books
4. **Verificar** que los identificadores no están asociados a otros equinos
5. **Migrar** el DID provisional (`did:hayate:nn:{uuid}`) a DID definitivo (`did:hayate:{uuid}`)
6. **Actualizar** el estado vital de `NN` a `Activo`
7. **Emitir** el evento de dominio `EquinoRegularizado` para trazabilidad
8. **Sellar** la transición con firma PQC + LTV en KIZUSHI
9. **Notificar** a stakeholders (SENASA, propietario, coordinador)
10. **Cancelar** las alertas de regularización pendientes
11. **Desactivar** Legal Hold si existía y la denuncia fue resuelta
12. **Retornar** el perfil actualizado del equino con su DID definitivo

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Cumple Ley 14.346 y SENASA, evitando sanciones |
| **Para el Equino** | Obtiene identidad digital definitiva y Pasaporte de Vida |
| **Para el Propietario** | Acceso completo a funcionalidades (adopción, venta, competiciones) |
| **Para el Regulador** | Trazabilidad completa del proceso de regularización |
| **Para HAYATE** | Cierra el ciclo de identidad NN → Identificado |

### 2.3. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Primary (core business) |
| **Complejidad** | Alta (migración de identidad + validaciones regulatorias) |
| **Frecuencia de uso** | Media (una vez por equino NN, dentro de los 90 días) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 3-4) |
| **Actor principal** | Coordinador de Santuario / Veterinario |
| **Actores secundarios** | SENASA, Stud Books, KIZUSHI, SHUGO, HITO, NOTIFY, HOUSHI |

### 2.4. Diferencias Clave con UMA-01 y UMA-02

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) |
|---------|----------------------|-------------|------------------------|
| **Estado inicial** | — | NN | NN |
| **Estado final** | Activo | NN | Activo |
| **Identificadores** | Microchip/UELN obligatorios | Ninguno | Microchip/UELN obligatorios |
| **DID** | Definitivo desde inicio | Provisional | Migración provisional → definitivo |
| **Deadline** | No aplica | 90 días | Debe estar dentro del deadline |
| **Legal Hold** | No aplica | Puede estar activo | Debe validarse/resolverse |
| **Alertas** | No aplica | 4 escalonadas | Cancelar pendientes |
| **Validación externa** | SENASA/Stud Book | Opcional | Obligatoria |
| **Evento de dominio** | EquinoRegistrado | EquinoNNCreado | EquinoRegularizado |
| **Complejidad** | Alta | Media-Alta | Muy Alta |

### 2.5. Resumen Visual del UC

```plantuml
@startuml UC03_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontName Arial
skinparam defaultFontSize 10
left to right direction

title Visión General — UMA-03: Regularizar Identidad Provisional (疾風)

actor "Coordinador\nSantuario" as Coord
actor "Veterinario" as Vet
actor "Propietario" as Prop

rectangle "Sistema HAYATE\n(UMA Engine)" as System {
    usecase "Validar Equino NN\ny Deadline" as UC1
    usecase "Validar Identificadores\n(Microchip/UELN)" as UC2
    usecase "Verificar Unicidad\nGlobal" as UC3
    usecase "Migrar DID\nProvisional → Definitivo" as UC4
    usecase "Actualizar Estado\nVital NN → Activo" as UC5
    usecase "Emitir Evento\nEquinoRegularizado" as UC6
    usecase "Sellar Transición\ncon PQC + LTV" as UC7
    usecase "Cancelar Alertas\nPendientes" as UC8
    usecase "Resolver Legal Hold\n(si aplica)" as UC9
}

actor "SENASA" as SENASA
actor "Stud Book" as StudBook
actor "KIZUSHI" as KIZUSHI
actor "SHUGO IAM" as SHUGO
actor "HOUSHI" as HOUSHI

Coord --> UC1
Vet --> UC1
Prop --> UC1

UC1 --> UC2
UC2 --> UC3
UC3 --> UC4
UC4 --> UC5
UC5 --> UC6
UC6 --> UC7
UC7 --> UC8
UC8 --> UC9

UC2 --> SENASA : "validar microchip"
UC2 --> StudBook : "validar UELN"
UC7 --> KIZUSHI : "sellado PQC + LTV"
UC1 --> SHUGO : "auth + authz"
UC9 --> HOUSHI : "resolver legal hold"

note right of UC4
  **Migración DID:**
  did:hayate:nn:{uuid}
  → did:hayate:{uuid}
  Mantiene historial
end note

note right of UC9
  **Legal Hold:**
  Solo se resuelve si
  denuncia fue archivada
  por autoridad competente
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Coordinador de Santuario** | Responsable de regularizar equinos NN del santuario | OAuth 2.0 + MFA | `uma:equino:regularize` |
| **Veterinario** | Profesional que valida identificación y condición | OAuth 2.0 + MFA + KYC | `uma:equino:regularize` |
| **Propietario** | Dueño legal del equino (puede iniciar regularización) | OAuth 2.0 + MFA + Verificación propiedad | `uma:equino:regularize` (solo sus equinos) |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **SENASA** | Sistema externo | Validación de microchip | Por regularización |
| **Stud Book** | Sistema externo | Validación de UELN y genealogía | Por regularización |
| **KIZUSHI** | Motor interno | Sellado de transición con PQC + LTV | Por regularización |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **HITO** | Motor interno | Verificación de propietario | Por regularización |
| **NOTIFY** | Motor interno | Notificación de regularización exitosa | Por regularización |
| **HOUSHI** | Motor interno | Resolución de Legal Hold (si aplica) | Si hay denuncia |
| **OMOTE** | Motor interno | Actualización de perfil público | Por regularización |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Web (desktop/tablet) prioritario, Mobile secundario |
| **Conectividad** | Online (requisito: validación en tiempo real con SENASA/Stud Book) |
| **Ubicación** | Oficina del santuario, clínica veterinaria |
| **Horario** | 24/7 (pero con SLA de SENASA/Stud Book en horario hábil) |
| **Idioma** | es-AR (primario), en-US, pt-BR (Fase 2) |
| **Volumen esperado** | ~800 regularizaciones/año en Fase 1, ~20,000 en Fase 3 |
| **Ventana temporal** | Dentro de los 90 días del registro NN |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene el permiso `uma:equino:regularize` | OPA policy evaluation |
| **PRE-03** | El actor pertenece al mismo tenant del equino NN | HITO + tenant validation |
| **PRE-04** | El equino NN existe en el sistema | Database lookup |
| **PRE-05** | El equino NN está en estado vital `NN` | State machine validation |
| **PRE-06** | El equino NN tiene al menos una foto de reseña | Data validation |
| **PRE-07** | El equino NN tiene ubicación generalizada | Data validation |
| **PRE-08** | El equino NN tiene equipo de rescate asignado | Data validation |
| **PRE-09** | El deadline de regularización NO ha vencido | Date comparison (fecha_registro + 90 días > hoy) |
| **PRE-10** | Al menos un identificador (microchip o UELN) es proporcionado | Input validation |
| **PRE-11** | El identificador proporcionado es válido (formato ISO/UELN) | Format validation |
| **PRE-12** | El identificador NO está asociado a otro equino | Uniqueness check |
| **PRE-13** | Si hay Legal Hold activo, la denuncia fue resuelta por autoridad competente | HOUSHI validation |
| **PRE-14** | El sistema KIZUSHI está disponible | Health check |
| **PRE-15** | El sistema SENASA está disponible (para microchip) | Health check |
| **PRE-16** | El sistema Stud Book está disponible (para UELN) | Health check |
| **PRE-17** | El actor tiene consentimiento vigente para regularizar | HITO consent validation |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | El equino tiene un DID definitivo único (`did:hayate:{uuid}`) | DID uniqueness check |
| **POST-02** | El equino tiene al menos un identificador verificado (microchip/UELN) | Identifier validation |
| **POST-03** | El estado vital cambió de `NN` a `Activo` | State machine transition |
| **POST-04** | El evento `EquinoRegularizado` fue emitido y sellado en KIZUSHI | KIZUSHI event lookup |
| **POST-05** | El evento tiene firma PQC válida (Ed25519 + ML-DSA-65) | Signature verification |
| **POST-06** | El evento tiene LTV archive asociado | LTV archive lookup |
| **POST-07** | Las alertas de regularización pendientes fueron canceladas | Alert scheduler verification |
| **POST-08** | El Legal Hold fue resuelto (si aplicaba) | HOUSHI verification |
| **POST-09** | Se envió notificación de regularización exitosa a stakeholders | NOTIFY delivery log |
| **POST-10** | El perfil público fue actualizado con nueva identidad | OMOTE profile check |
| **POST-11** | La métrica `equinos_regularizados_total` fue incrementada | Prometheus counter |
| **POST-12** | El tenant no excede su cuota post-regularización | Quota re-check |
| **POST-13** | El historial de transiciones incluye NN → Activo | State history log |
| **POST-14** | SENASA fue notificado de la regularización (si microchip) | SENASA notification log |
| **POST-15** | Stud Book fue notificado de la regularización (si UELN) | StudBook notification log |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | Ningún dato fue modificado | Transacción rollback completa |
| **FAIL-02** | Ningún evento fue emitido | No hay side effects |
| **FAIL-03** | El actor recibe error específico con código | Error response con `code`, `message`, `details` |
| **FAIL-04** | El intento fallido es logueado en KIZUSHI | Security audit trail |
| **FAIL-05** | Si es intento de regularización fuera de deadline, se alerta | Anomaly detection |
| **FAIL-06** | Si hay Legal Hold no resuelto, se bloquea la operación | Legal Hold enforcement |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal (Main Success Scenario)

**Descripción:** Secuencia ideal de pasos que lleva a la regularización exitosa de un equino NN.

**Actor Principal:** Coordinador de Santuario (autenticado con MFA)

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-17 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Selecciona equino NN a regularizar desde el listado |
| 2 | — | Sistema | Valida autenticación con SHUGO KAGI (OAuth 2.0 + MFA) |
| 3 | — | Sistema | Valida permisos con SHUGO TORII (`uma:equino:regularize`) |
| 4 | — | Sistema | Valida que el equino NN existe y está en estado `NN` |
| 5 | — | Sistema | Valida que el deadline de regularización NO ha vencido |
| 6 | — | Sistema | Valida que no hay Legal Hold activo sin resolver |
| 7 | Coordinador | — | Ingresa identificadores: microchip y/o UELN |
| 8 | — | Sistema | Valida formato de identificadores (ISO 11784/11785, UELN) |
| 9 | — | Sistema | Verifica unicidad global de microchip y UELN |
| 10 | — | Sistema | Valida microchip con SENASA API (si aplica) |
| 11 | — | Sistema | Valida UELN con Stud Book API (si aplica) |
| 12 | Coordinador | — | Confirma la regularización |
| 13 | — | Sistema | Genera UUID v4 para DID definitivo |
| 14 | — | Sistema | Crea DID definitivo `did:hayate:{uuid}` |
| 15 | — | Sistema | Migra DID provisional a definitivo (mantiene historial) |
| 16 | — | Sistema | Vincula identificadores al equino |
| 17 | — | Sistema | Actualiza estado vital de `NN` a `Activo` |
| 18 | — | Sistema | Cancela alertas de regularización pendientes |
| 19 | — | Sistema | Resuelve Legal Hold si la denuncia fue archivada |
| 20 | — | Sistema | Emite evento `EquinoRegularizado` en formato CloudEvents 1.0 |
| 21 | — | Sistema | Publica evento en Kafka topic `uma.equinos.regularizados` |
| 22 | — | Sistema | Calcula hash SHA-512 del evento |
| 23 | — | Sistema | Firma hash con Ed25519 |
| 24 | — | Sistema | Firma hash con ML-DSA-65 |
| 25 | — | Sistema | Obtiene timestamp RFC 3161 de TSA |
| 26 | — | Sistema | Crea LTV Archive según RFC 3126 |
| 27 | — | Sistema | Almacena evento sellado en KIZUSHI WORM |
| 28 | — | Sistema | Notifica a SENASA la regularización (si microchip) |
| 29 | — | Sistema | Notifica a Stud Book la regularización (si UELN) |
| 30 | — | Sistema | Actualiza perfil público en OMOTE |
| 31 | — | Sistema | Retorna HTTP 200 OK con `EquinoRegularizadoResponse` |
| 32 | — | Sistema | Incluye header `Location: /v1/equinos/{id}` |
| 33 | — | Sistema | Incluye headers de firma PQC |
| 34 | — | Sistema | Incluye `X-Request-Id` para tracing |
| 35 | — | Sistema | Envía notificación de éxito a NOTIFY |
| 36 | — | Sistema | Incrementa métrica `equinos_regularizados_total` |
| 37 | — | Sistema | Loguea operación en KIZUSHI audit trail |

**Postcondiciones:** Todas las postcondiciones POST-01 a POST-15 cumplidas.

**Resultado:** Equino regularizado con DID definitivo, identificadores vinculados, estado vital `Activo`, alertas canceladas, evento sellado con PQC + LTV.

---

### 5.2. Flujos Alternativos

#### 5.2.1. Alternativa 7a: Regularización solo con Microchip (sin UELN)

**Condición de activación:** El equino tiene microchip válido pero no UELN.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 7a.1 | Coordinador | — | Ingresa solo microchip (UELN opcional) |
| 7a.2 | — | Sistema | Valida que al menos microchip esté presente |
| 7a.3 | — | Sistema | Omite validación con Stud Book |
| 7a.4 | — | Sistema | Continúa desde paso 9 del flujo principal |

**Resultado:** Equino regularizado solo con microchip. UELN puede agregarse posteriormente vía UMA-04.

---

#### 5.2.2. Alternativa 7b: Regularización solo con UELN (sin Microchip)

**Condición de activación:** El equino tiene UELN válido pero no microchip.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 7b.1 | Coordinador | — | Ingresa solo UELN (microchip opcional) |
| 7b.2 | — | Sistema | Valida que al menos UELN esté presente |
| 7b.3 | — | Sistema | Omite validación con SENASA |
| 7b.4 | — | Sistema | Continúa desde paso 9 del flujo principal |

**Resultado:** Equino regularizado solo con UELN. Microchip puede agregarse posteriormente vía UMA-04.

---

#### 5.2.3. Alternativa 12a: Regularización con Genealogía Completa

**Condición de activación:** El coordinador conoce padre/madre del equino y desea registrar genealogía durante la regularización.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 12a.1 | Coordinador | — | Ingresa DIDs de padre y/o madre |
| 12a.2 | — | Sistema | Valida que DIDs de padres existan en el sistema |
| 12a.3 | — | Sistema | Valida coeficiente de consanguinidad < 0.25 |
| 12a.4 | — | Sistema | Crea registro en `uma.genealogias` |
| 12a.5 | — | Sistema | Continúa desde paso 13 del flujo principal |

**Resultado:** Equino regularizado con genealogía completa desde el inicio.

---

#### 5.2.4. Alternativa 12b: Regularización con Documentos Adicionales

**Condición de activación:** El coordinador tiene documentos (certificados, fotos adicionales) para adjuntar durante la regularización.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 12b.1 | Coordinador | — | Sube documentos adicionales |
| 12b.2 | — | Sistema | Valida formato y tamaño de cada documento |
| 12b.3 | — | Sistema | Sanitiza EXIF de fotos adicionales |
| 12b.4 | — | Sistema | Almacena documentos en S3 WORM |
| 12b.5 | — | Sistema | Vincula documentos al equino |
| 12b.6 | — | Sistema | Continúa desde paso 13 del flujo principal |

**Resultado:** Equino regularizado con documentos adicionales adjuntos.

---

#### 5.2.5. Alternativa 12c: Idempotency Key (Reintento)

**Condición de activación:** El coordinador reenvía el mismo request con el mismo `Idempotency-Key` (ej: timeout de red).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 12c.1 | Coordinador | — | Reenvía request con mismo `Idempotency-Key` |
| 12c.2 | — | Sistema | Detecta idempotency key en cache Redis |
| 12c.3 | — | Sistema | Retorna respuesta original almacenada (HTTP 200) |
| 12c.4 | — | Sistema | No duplica la regularización |

**Resultado:** Misma respuesta que el request original, sin duplicación.

---

#### 5.2.6. Alternativa 12d: Modo Dry-Run

**Condición de activación:** El actor incluye header `X-Dry-Run: true` para validar sin persistir.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 12d.1 | Coordinador | — | Incluye header `X-Dry-Run: true` |
| 12d.2 | — | Sistema | Ejecuta validaciones completas (pasos 2-11) |
| 12d.3 | — | Sistema | NO persiste cambios (salta pasos 13-37) |
| 12d.4 | — | Sistema | NO emite eventos |
| 12d.5 | — | Sistema | Retorna HTTP 200 con resultado de validación |

**Resultado:** Validación completa sin efectos secundarios.

---

### 5.3. Flujos de Excepción

#### 5.3.1. Excepción 2a: Actor no Autenticado

**Condición de activación:** Request sin token JWT válido o token expirado.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 2a.1 | — | Sistema | SHUGO KAGI retorna token inválido |
| 2a.2 | — | Sistema | Retorna HTTP 401 `AUTHENTICATION_REQUIRED` |
| 2a.3 | — | Sistema | Loguea intento fallido en KIZUSHI |

**Resultado:** Request rechazado. Actor debe autenticarse.

---

#### 5.3.2. Excepción 3a: Actor sin Permisos de Regularización

**Condición de activación:** Actor autenticado pero sin permiso `uma:equino:regularize`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 3a.1 | — | Sistema | SHUGO TORII retorna permisos insuficientes |
| 3a.2 | — | Sistema | Retorna HTTP 403 `INSUFFICIENT_PERMISSIONS` |
| 3a.3 | — | Sistema | Loguea intento en KIZUSHI audit trail |

**Resultado:** Request rechazado. Actor debe solicitar permisos de regularización.

---

#### 5.3.3. Excepción 4a: Equino NN No Existe

**Condición de activación:** El ID del equino NN proporcionado no existe en el sistema.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4a.1 | — | Sistema | Database lookup retorna null |
| 4a.2 | — | Sistema | Retorna HTTP 404 `EQUINO_NN_NOT_FOUND` |
| 4a.3 | — | Sistema | Loguea intento en KIZUSHI |

**Resultado:** Request rechazado. Actor debe verificar el ID del equino.

---

#### 5.3.4. Excepción 5a: Equino No Está en Estado NN

**Condición de activación:** El equino ya fue regularizado o está en otro estado vital.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5a.1 | — | Sistema | State machine validation falla |
| 5a.2 | — | Sistema | Retorna HTTP 409 `INVALID_STATE_TRANSITION` |
| 5a.3 | — | Sistema | Mensaje: "El equino no está en estado NN" |

**Resultado:** Request rechazado. Equino ya fue regularizado o no es elegible.

---

#### 5.3.5. Excepción 5b: Deadline de Regularización Vencido

**Condición de activación:** Han pasado más de 90 días desde el registro NN.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5b.1 | — | Sistema | Date comparison: hoy > fecha_registro + 90 días |
| 5b.2 | — | Sistema | Retorna HTTP 422 `DEADLINE_EXCEEDED` |
| 5b.3 | — | Sistema | Mensaje: "El deadline de regularización ha vencido" |
| 5b.4 | — | Sistema | Notifica a SENASA automáticamente |
| 5b.5 | — | Sistema | Loguea incumplimiento en KIZUSHI |

**Resultado:** Request rechazado. Equino NN pasa a estado "No Regularizado" con consecuencias legales.

---

#### 5.3.6. Excepción 6a: Legal Hold Activo sin Resolver

**Condición de activación:** El equino NN tiene Legal Hold activo y la denuncia no fue resuelta.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 6a.1 | — | Sistema | HOUSHI validation: denuncia activa |
| 6a.2 | — | Sistema | Retorna HTTP 403 `LEGAL_HOLD_ACTIVE` |
| 6a.3 | — | Sistema | Mensaje: "Legal Hold activo. Resuelva la denuncia primero" |
| 6a.4 | — | Sistema | Loguea intento en KIZUSHI |

**Resultado:** Request bloqueado. Debe resolverse la denuncia antes de regularizar.

---

#### 5.3.7. Excepción 8a: Microchip con Formato Inválido

**Condición de activación:** Microchip no tiene 15 dígitos numéricos o falla checksum Luhn.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 8a.1 | — | Sistema | Detecta formato inválido |
| 8a.2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 8a.3 | — | Sistema | Mensaje: "El microchip debe tener 15 dígitos numéricos" |

**Resultado:** Request rechazado. Actor debe corregir microchip.

---

#### 5.3.8. Excepción 8b: UELN con Formato Inválido

**Condición de activación:** UELN no tiene formato `[País 3][Raza 3][Número 9]`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 8b.1 | — | Sistema | Detecta formato inválido |
| 8b.2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 8b.3 | — | Sistema | Mensaje: "UELN debe tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial)" |

**Resultado:** Request rechazado. Actor debe corregir UELN.

---

#### 5.3.9. Excepción 9a: Microchip Duplicado

**Condición de activación:** Ya existe equino con el mismo microchip.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 9a.1 | — | Sistema | Detecta duplicado exacto |
| 9a.2 | — | Sistema | Retorna HTTP 409 `DUPLICATE_RESOURCE` |
| 9a.3 | — | Sistema | Incluye `existing_equino_id` en response |
| 9a.4 | — | Sistema | Loguea intento de duplicado en KIZUSHI |

**Resultado:** Request rechazado. Actor debe verificar equino existente.

---

#### 5.3.10. Excepción 9b: UELN Duplicado

**Condición de activación:** Ya existe equino con el mismo UELN.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 9b.1 | — | Sistema | Detecta duplicado exacto |
| 9b.2 | — | Sistema | Retorna HTTP 409 `DUPLICATE_RESOURCE` |
| 9b.3 | — | Sistema | Incluye `existing_equino_id` en response |

**Resultado:** Request rechazado. Actor debe verificar equino existente.

---

#### 5.3.11. Excepción 10a: SENASA API no Responde

**Condición de activación:** SENASA API timeout > 2000ms o retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 10a.1 | — | Sistema | SENASA API timeout |
| 10a.2 | — | Sistema | Circuit breaker se abre tras 5 fallos consecutivos |
| 10a.3 | — | Sistema | Continúa con validación local |
| 10a.4 | — | Sistema | Flaggea microchip para verificación posterior |
| 10a.5 | — | Sistema | Loguea fallo de integración en KIZUSHI |

**Resultado:** Regularización exitosa con flag de verificación pendiente.

---

#### 5.3.12. Excepción 11a: Stud Book API no Responde

**Condición de activación:** Stud Book API timeout > 2000ms o retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 11a.1 | — | Sistema | Stud Book API timeout |
| 11a.2 | — | Sistema | Continúa con validación local |
| 11a.3 | — | Sistema | Flaggea UELN para verificación posterior |

**Resultado:** Regularización exitosa con flag de verificación pendiente.

---

#### 5.3.13. Excepción 14a: Migración de DID Falla

**Condición de activación:** Error al migrar DID provisional a definitivo (colisión UUID extremadamente rara).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 14a.1 | — | Sistema | Detecta colisión de DID definitivo |
| 14a.2 | — | Sistema | Reintenta con nuevo UUID (máx 3 veces) |
| 14a.3 | — | Sistema | Si persiste, retorna HTTP 500 `DID_MIGRATION_FAILED` |
| 14a.4 | — | Sistema | Alerta a SRE team |

**Resultado:** Regularización fallida. Requiere intervención manual.

---

#### 5.3.14. Excepción 17a: Actualización de Estado Vital Falla

**Condición de activación:** Error al cambiar estado de NN a Activo (transición inválida).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 17a.1 | — | Sistema | State machine validation falla |
| 17a.2 | — | Sistema | Retorna HTTP 422 `INVALID_STATE_TRANSITION` |
| 17a.3 | — | Sistema | Mensaje: "Transición de NN a Activo no permitida" |

**Resultado:** Regularización fallida. Requiere revisión del estado actual.

---

#### 5.3.15. Excepción 18a: Cancelación de Alertas Falla

**Condición de activación:** Error al cancelar alertas de regularización pendientes.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 18a.1 | — | Sistema | Alert scheduler retorna error |
| 18a.2 | — | Sistema | Loguea error en KIZUSHI |
| 18a.3 | — | Sistema | Continúa con regularización (alertas se cancelan en background) |

**Resultado:** Regularización exitosa, alertas se cancelan asincrónicamente.

---

#### 5.3.16. Excepción 19a: Resolución de Legal Hold Falla

**Condición de activación:** Error al resolver Legal Hold (HOUSHI no disponible).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 19a.1 | — | Sistema | HOUSHI API timeout |
| 19a.2 | — | Sistema | Circuit breaker se abre |
| 19a.3 | — | Sistema | Legal Hold permanece activo |
| 19a.4 | — | Sistema | Retorna HTTP 202 `LEGAL_HOLD_PENDING` |
| 19a.5 | — | Sistema | Notifica a Legal Counsel |

**Resultado:** Regularización exitosa, pero Legal Hold requiere resolución manual.

---

#### 5.3.17. Excepción 27a: KIZUSHI no Disponible

**Condición de activación:** KIZUSHI service retorna error o timeout > 1000ms.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 27a.1 | — | Sistema | KIZUSHI service unavailable |
| 27a.2 | — | Sistema | Bufferiza evento localmente (máx 1000 eventos) |
| 27a.3 | — | Sistema | Retry con exponential backoff (3 intentos) |
| 27a.4 | — | Sistema | Si falla tras 3 intentos, envía a Dead Letter Queue |
| 27a.5 | — | Sistema | Alerta a SRE team |
| 27a.6 | — | Sistema | Retorna HTTP 202 `EVENT_PENDING` |

**Resultado:** Regularización exitosa, evento pendiente de sellado.

---

#### 5.3.18. Excepción 27b: KIZUSHI Falla tras Retries

**Condición de activación:** KIZUSHI sigue fallando tras 3 reintentos.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 27b.1 | — | Sistema | KIZUSHI falla tras 3 retries |
| 27b.2 | — | Sistema | Evento enviado a Dead Letter Queue |
| 27b.3 | — | Sistema | Alerta crítica a SRE team (PagerDuty) |
| 27b.4 | — | Sistema | Retorna HTTP 202 `EVENT_PENDING` |

**Resultado:** Regularización exitosa, evento en DLQ para procesamiento manual.

---

#### 5.3.19. Excepción 2a-SH: SHUGO IAM no Disponible

**Condición de activación:** SHUGO KAGI o TORII retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 2a-SH.1 | — | Sistema | SHUGO service unavailable |
| 2a-SH.2 | — | Sistema | Retorna HTTP 503 `SERVICE_UNAVAILABLE` |
| 2a-SH.3 | — | Sistema | Incluye header `Retry-After: 60` |

**Resultado:** Request rechazado. Actor debe reintentar.

---

#### 5.3.20. Excepción 17a-DB: Base de Datos Falla

**Condición de activación:** PostgreSQL retorna error o timeout.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 17a-DB.1 | — | Sistema | Database error |
| 17a-DB.2 | — | Sistema | Rollback completo de transacción |
| 17a-DB.3 | — | Sistema | Retorna HTTP 500 `INTERNAL_ERROR` |
| 17a-DB.4 | — | Sistema | Alerta crítica a SRE team |

**Resultado:** Request fallido. No hay side effects.

---

#### 5.3.21. Excepción 14a-DID: Generación de DID Definitivo Falla

**Condición de activación:** Generación de UUID v4 falla o DID ya existe (colisión extremadamente rara).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 14a-DID.1 | — | Sistema | DID generation failed |
| 14a-DID.2 | — | Sistema | Retry hasta 3 veces con nuevos UUIDs |
| 14a-DID.3 | — | Sistema | Si falla tras 3 intentos, retorna HTTP 500 |

**Resultado:** Request fallido tras 3 reintentos.

---

#### 5.3.22. Excepción 17a-CONC: Conflicto Concurrente (Race Condition)

**Condición de activación:** Dos coordinadores intentan regularizar el mismo equino NN simultáneamente.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 17a-CONC.1 | — | Sistema | Concurrent regularizarion conflict |
| 17a-CONC.2 | — | Sistema | Database constraint `UNIQUE(did_definitivo)` previene duplicado |
| 17a-CONC.3 | — | Sistema | Primer request succeeds, segundo retorna HTTP 409 |

**Resultado:** Solo una regularización exitosa, la segunda es rechazada.

---

#### 5.3.23. Excepción 7a-P: Payload Demasiado Grande

**Condición de activación:** Request body > 1MB (documentos embebidos).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 7a-P.1 | — | Sistema | Payload too large |
| 7a-P.2 | — | Sistema | Retorna HTTP 413 `PAYLOAD_TOO_LARGE` |

**Resultado:** Request rechazado. Actor debe reducir payload.

---

#### 5.3.24. Excepción 7b-CT: Content-Type Incorrecto

**Condición de activación:** Content-Type ≠ `application/json`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 7b-CT.1 | — | Sistema | Unsupported media type |
| 7b-CT.2 | — | Sistema | Retorna HTTP 415 `UNSUPPORTED_MEDIA_TYPE` |

**Resultado:** Request rechazado. Actor debe usar `application/json`.

---

#### 5.3.25. Excepción 3a-T: Cross-Tenant Attempt

**Condición de activación:** Actor intenta regularizar equino NN de otro tenant.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 3a-T.1 | — | Sistema | Cross-tenant attempt detected |
| 3a-T.2 | — | Sistema | Retorna HTTP 403 `CROSS_TENANT_FORBIDDEN` |
| 3a-T.3 | — | Sistema | Alerta de seguridad a CISO |

**Resultado:** Request rechazado. Posible intento de ataque.

---

### 5.4. Diagrama de Actividad de Referencia

El diagrama de actividad completo se documenta en `03_Activity_Diagram.md`. A continuación, un resumen visual:

```plantuml
@startuml UC03_Activity_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Diagrama de Actividad — UMA-03: Regularizar Identidad Provisional (疾風)

start

:Coordinador selecciona equino NN;

:Validar autenticación (SHUGO);

if (¿Autenticado?) then (No)
    :Retornar 401;
    stop
endif

:Validar permisos (SHUGO);

if (¿Permisos?) then (No)
    :Retornar 403;
    stop
endif

:Validar equino NN existe y está en estado NN;

if (¿Equino válido?) then (No)
    :Retornar 404 o 409;
    stop
endif

:Validar deadline NO vencido;

if (¿Deadline vigente?) then (No)
    :Retornar 422;
    :Notificar a SENASA;
    stop
endif

:Validar Legal Hold resuelto;

if (¿Legal Hold resuelto?) then (No)
    :Retornar 403;
    stop
endif

:Coordinador ingresa identificadores;

:Validar formato de identificadores;

if (¿Formato válido?) then (No)
    :Retornar 400;
    stop
endif

:Verificar unicidad global;

if (¿Duplicado exacto?) then (Sí)
    :Retornar 409;
    stop
endif

:Validar con SENASA (si microchip);

:Validar con Stud Book (si UELN);

:Coordinador confirma regularización;

:Generar UUID v4;

:Migrar DID provisional → definitivo;

:Vincular identificadores;

:Actualizar estado vital NN → Activo;

:Cancelar alertas pendientes;

:Resolver Legal Hold (si aplica);

:Emitir evento EquinoRegularizado;

:Sellado PQC + LTV en KIZUSHI;

if (¿KIZUSHI disponible?) then (No)
    :Buffer + retry;
    :Retornar 202;
    stop
endif

:Notificar a SENASA/Stud Book;

:Actualizar perfil público;

:Retornar 200 OK;

:Notificar a stakeholders;

:Incrementar métricas;

stop

@enduml
```

---

### 5.5. Matriz de Cobertura de Flujos

| Tipo de Flujo | Cantidad | RFs Cubiertos | RNFs Cubiertos |
|---------------|----------|---------------|----------------|
| **Flujo Principal** | 1 | 75 | 62 |
| **Flujos Alternativos** | 6 | 12 | 8 |
| **Flujos de Excepción** | 25 | 18 | 12 |
| **TOTAL** | **32** | **105** | **82** |

---

### 5.6. Trazabilidad de Flujos a Requisitos

| Flujo | RFs Relacionados | RNFs Relacionados | Tests Asociados |
|-------|------------------|-------------------|-----------------|
| **Principal** | RF-001 a RF-075 | RNF-001 a RNF-062 | UMA-03-T-E-01 |
| **7a (solo microchip)** | RF-060 | RNF-018 | UMA-03-T-I-05 |
| **7b (solo UELN)** | RF-061 | RNF-018 | UMA-03-T-I-06 |
| **12a (genealogía)** | RF-067 | RNF-022 | UMA-03-T-I-07 |
| **12b (documentos)** | RF-068 | RNF-022 | UMA-03-T-I-08 |
| **12c (idempotency)** | RF-065 | RNF-033 | UMA-03-T-I-09 |
| **12d (dry-run)** | RF-066 | RNF-018 | UMA-03-T-I-10 |
| **2a (no auth)** | RF-056 | RNF-029 | UMA-03-T-S-01 |
| **3a (sin permisos)** | RF-057 | RNF-030 | UMA-03-T-S-02 |
| **4a (equino no existe)** | RF-004 | RNF-031 | UMA-03-T-U-01 |
| **5a (estado inválido)** | RF-005 | RNF-031 | UMA-03-T-U-02 |
| **5b (deadline vencido)** | RF-006 | RNF-031 | UMA-03-T-U-03 |
| **6a (Legal Hold)** | RF-007 | RNF-034 | UMA-03-T-S-03 |
| **8a (microchip inválido)** | RF-008, RF-009 | RNF-031 | UMA-03-T-U-04 |
| **8b (UELN inválido)** | RF-010 | RNF-031 | UMA-03-T-U-05 |
| **9a (microchip duplicado)** | RF-011, RF-015 | RNF-017 | UMA-03-T-I-03 |
| **9b (UELN duplicado)** | RF-012, RF-015 | RNF-017 | UMA-03-T-I-04 |
| **10a (SENASA caído)** | RF-069 | RNF-017, RNF-018 | UMA-03-T-I-12 |
| **11a (Stud Book caído)** | RF-069 | RNF-018 | UMA-03-T-I-13 |
| **14a (DID migration)** | RF-018 | RNF-021 | UMA-03-T-U-08 |
| **17a (estado vital)** | RF-019 | RNF-031 | UMA-03-T-U-09 |
| **18a (alertas)** | RF-020 | RNF-020 | UMA-03-T-I-14 |
| **19a (Legal Hold)** | RF-021 | RNF-034 | UMA-03-T-S-04 |
| **27a (KIZUSHI caído)** | RF-022 | RNF-019 | UMA-03-T-I-15 |
| **27b (KIZUSHI falla)** | RF-022 | RNF-019 | UMA-03-T-I-16 |
| **2a-SH (SHUGO caído)** | RF-058 | RNF-016 | UMA-03-T-S-05 |
| **17a-DB (BD falla)** | RF-059 | RNF-014 | UMA-03-T-S-06 |
| **14a-DID (DID falla)** | RF-018 | RNF-021 | UMA-03-T-U-10 |
| **17a-CONC (race condition)** | RF-023 | RNF-017 | UMA-03-T-I-17 |
| **7a-P (payload grande)** | RF-024 | RNF-018 | UMA-03-T-I-18 |
| **7b-CT (content-type)** | RF-025 | RNF-018 | UMA-03-T-I-19 |
| **3a-T (cross-tenant)** | RF-026 | RNF-030 | UMA-03-T-S-07 |

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Validación de Entrada

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-001** | Validar existencia de equino NN | El sistema DEBE verificar que el equino NN existe | 🔴 MUST | BR-UMA-001 | Unit test + Integration test |
| **RF-UMA-03-002** | Validar estado vital NN | El equino DEBE estar en estado `NN` | 🔴 MUST | BR-UMA-002 | Unit test |
| **RF-UMA-03-003** | Validar deadline de regularización | El deadline NO DEBE haber vencido (90 días) | 🔴 MUST | BR-UMA-012 | Unit test |
| **RF-UMA-03-004** | Validar Legal Hold resuelto | Si hay Legal Hold, la denuncia DEBE estar resuelta | 🔴 MUST | BR-UMA-040 | Integration test |
| **RF-UMA-03-005** | Validar formato de microchip | El microchip DEBE tener 15 dígitos numéricos según ISO 11784/11785 | 🔴 MUST | BR-UMA-003 | Unit test |
| **RF-UMA-03-006** | Validar checksum Luhn del microchip | El microchip DEBE pasar el algoritmo de checksum Luhn | 🟠 SHOULD | ADR-ID-003 | Unit test |
| **RF-UMA-03-007** | Validar formato de UELN | El UELN DEBE tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial) | 🔴 MUST | BR-UMA-004 | Unit test |
| **RF-UMA-03-008** | Validar que al menos un identificador esté presente | El sistema DEBE exigir al menos microchip o UELN | 🔴 MUST | BR-UMA-005 | Unit test |
| **RF-UMA-03-009** | Validar formato de todos los campos | Todos los campos DEBE validarse según JSON Schema del DTO | 🔴 MUST | API Contract | Contract test |

### 6.2. Grupo: Unicidad y Anti-Duplicación

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-010** | Verificar unicidad de microchip | El sistema DEBE verificar que no exista otro equino con el mismo microchip | 🔴 MUST | BR-UMA-006 | Integration test |
| **RF-UMA-03-011** | Verificar unicidad de UELN | El sistema DEBE verificar que no exista otro equino con el mismo UELN | 🔴 MUST | BR-UMA-007 | Integration test |
| **RF-UMA-03-012** | Verificar unicidad de DID definitivo | El DID generado DEBE ser único en el sistema | 🔴 MUST | BR-UMA-008 | Unit test |
| **RF-UMA-03-013** | Detectar duplicados fuzzy | El sistema DEBE ejecutar detección de duplicados por similitud con confianza > 0.85 | 🟠 SHOULD | ADR-MIG-002 | Integration test |
| **RF-UMA-03-014** | Retornar conflicto en duplicado | Si se detecta duplicado exacto, el sistema DEBE retornar error 409 con `DUPLICATE_RESOURCE` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-015** | Flag para revisión manual en duplicado fuzzy | Si se detecta duplicado probable (0.80-0.95), el sistema DEBE flaggear el registro para revisión manual | 🟠 SHOULD | ADR-MIG-002 | Integration test |
| **RF-UMA-03-016** | Transacción atómica de validación | Todas las verificaciones de unicidad DEBEN ejecutarse dentro de una transacción ACID | 🔴 MUST | Data consistency | Integration test |

### 6.3. Grupo: Migración de Identidad

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-017** | Generar DID definitivo | El sistema DEBE generar un DID en formato `did:hayate:{uuid-v4}` | 🔴 MUST | ADR-ID-001 | Unit test |
| **RF-UMA-03-018** | Migrar DID provisional a definitivo | El sistema DEBE migrar el DID provisional manteniendo el historial | 🔴 MUST | BR-UMA-009 | Integration test |
| **RF-UMA-03-019** | Generar UUID v4 para ID interno | El sistema DEBE generar un UUID v4 como identificador interno | 🔴 MUST | ADR-NAME-002 | Unit test |
| **RF-UMA-03-020** | Crear DID Document W3C definitivo | El sistema DEBE crear un DID Document válido según W3C DID Core | 🔴 MUST | W3C Standard | Integration test |
| **RF-UMA-03-021** | Incluir claves de verificación en DID Document | El DID Document DEBE incluir claves Ed25519 y ML-DSA-65 | 🔴 MUST | ADR-CRYPTO-001 | Integration test |
| **RF-UMA-03-022** | Publicar DID definitivo en resolver | El sistema DEBE registrar el DID Document en el resolver `did:hayate` | 🟠 SHOULD | ADR-ID-006 | Integration test |
| **RF-UMA-03-023** | Actualizar estado vital a Activo | El sistema DEBE cambiar el estado vital de `NN` a `Activo` | 🔴 MUST | State Machine | Unit test |
| **RF-UMA-03-024** | Vincular identificadores al equino | El sistema DEBE vincular microchip y/o UELN al equino | 🔴 MUST | BR-UMA-010 | Integration test |
| **RF-UMA-03-025** | Mantener versionado | El sistema DEBE incrementar `version` para optimistic locking | 🔴 MUST | ADR-DATA-004 | Unit test |

### 6.4. Grupo: Persistencia

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-026** | Actualizar equino en base de datos | El sistema DEBE actualizar el equino en la tabla `uma.equinos` | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-03-027** | Actualizar identificadores | El sistema DEBE actualizar los identificadores en `uma.identificadores` | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-03-028** | Actualizar propietario | El sistema DEBE actualizar la relación de propiedad en `uma.propietarios` | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-03-029** | Aplicar constraints de BD | El sistema DEBE respetar todas las constraints (PK, FK, UNIQUE, CHECK) definidas | 🔴 MUST | Schema | Integration test |
| **RF-UMA-03-030** | Cifrar datos sensibles at rest | Los campos clasificados como Restringido DEBEN estar cifrados con AES-256-GCM | 🔴 MUST | ADR-PRIV-001 | Security test |
| **RF-UMA-03-031** | Aplicar soft delete pattern | El registro DEBE incluir `deleted_at` para soporte de soft delete | 🟠 SHOULD | ADR-DATA-002 | Integration test |
| **RF-UMA-03-032** | Mantener consistencia transaccional | Todas las escrituras DEBEN ser atómicas (todo o nada) | 🔴 MUST | ACID | Integration test |

### 6.5. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-033** | Emitir evento EquinoRegularizado | El sistema DEBE emitir el evento `com.hayate.uma.equino.regularizado` en formato CloudEvents 1.0 | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-03-034** | Incluir payload completo | El evento DEBE contener: equino_id, did_provisional_anterior, did_definitivo_nuevo, identificadores, estado_vital_anterior, estado_vital_nuevo, tenant_id, actor_id, timestamp | 🔴 MUST | Event Schema | Contract test |
| **RF-UMA-03-035** | Publicar a topic Kafka | El evento DEBE publicarse en el topic `uma.equinos.regularizados` con partition key = equino_id | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-03-036** | Generar idempotency key | El sistema DEBE generar un `idempotency_key` único por evento | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-03-037** | Incluir correlation_id | El evento DEBE incluir `correlation_id` para tracing end-to-end | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-03-038** | Emitir evento de forma asíncrona | La emisión DEBE ser asíncrona (no bloquear la respuesta al cliente) | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-03-039** | Retry con exponential backoff | Si la publicación falla, el sistema DEBE reintentar con backoff exponencial (máx 3 intentos) | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-03-040** | Enviar a DLQ si falla | Si tras 3 reintentos falla, el evento DEBE ir a Dead Letter Queue | 🔴 MUST | ADR-EVT-006 | Integration test |

### 6.6. Grupo: Sellado Criptográfico

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-041** | Calcular hash SHA-512 del evento | El sistema DEBE calcular el hash SHA-512 del payload del evento | 🔴 MUST | ADR-CRYPTO-006 | Unit test |
| **RF-UMA-03-042** | Firmar con Ed25519 | El sistema DEBE firmar el hash con Ed25519 (firma clásica) | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-03-043** | Firmar con ML-DSA-65 | El sistema DEBE firmar el hash con ML-DSA-65 (firma post-cuántica) | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-03-044** | Obtener timestamp RFC 3161 | El sistema DEBE obtener un timestamp de TSA confiable | 🔴 MUST | RFC 3161 | Integration test |
| **RF-UMA-03-045** | Crear LTV Archive | El sistema DEBE crear un LTV Archive según RFC 3126 | 🔴 MUST | ADR-CRYPTO-003 | Integration test |
| **RF-UMA-03-046** | Almacenar en KIZUSHI WORM | El evento sellado DEBE almacenarse en S3 Object Lock (Compliance Mode) | 🔴 MUST | ADR-CRYPTO-004 | Integration test |
| **RF-UMA-03-047** | Retornar ltv_archive_ref | La respuesta DEBE incluir la referencia al LTV Archive | 🟠 SHOULD | API Contract | Integration test |

### 6.7. Grupo: Gestión de Alertas y Legal Hold

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-048** | Cancelar alertas de regularización pendientes | El sistema DEBE cancelar todas las alertas escalonadas programadas | 🔴 MUST | BR-UMA-012 | Integration test |
| **RF-UMA-03-049** | Resolver Legal Hold si denuncia archivada | Si la denuncia fue archivada por autoridad competente, el sistema DEBE desactivar Legal Hold | 🔴 MUST | BR-UMA-040 | Integration test |
| **RF-UMA-03-050** | Notificar a HOUSHI la resolución | El sistema DEBE notificar a HOUSHI que el Legal Hold fue resuelto | 🟠 SHOULD | Business rule | Integration test |
| **RF-UMA-03-051** | Mantener Legal Hold si denuncia activa | Si la denuncia sigue activa, el Legal Hold DEBE permanecer activo | 🔴 MUST | BR-UMA-040 | Integration test |

### 6.8. Grupo: Notificaciones a Stakeholders

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-052** | Notificar a SENASA la regularización | Si hay microchip, el sistema DEBE notificar a SENASA | 🔴 MUST | SENASA Regulation | Integration test |
| **RF-UMA-03-053** | Notificar a Stud Book la regularización | Si hay UELN, el sistema DEBE notificar al Stud Book | 🟠 SHOULD | Stud Book Regulation | Integration test |
| **RF-UMA-03-054** | Notificar al propietario la regularización | El sistema DEBE notificar al propietario del equino | 🔴 MUST | Business rule | Integration test |
| **RF-UMA-03-055** | Notificar al coordinador la regularización | El sistema DEBE notificar al coordinador del santuario | 🔴 MUST | Business rule | Integration test |
| **RF-UMA-03-056** | Actualizar perfil público en OMOTE | El sistema DEBE actualizar el perfil público del equino con nueva identidad | 🟠 SHOULD | Business rule | Integration test |

### 6.9. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-03-057** | Retornar HTTP 200 OK | En éxito, el sistema DEBE retornar status 200 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-058** | Incluir header Location | La respuesta DEBE incluir header `Location: /v1/equinos/{id}` | 🔴 MUST | REST standard | Integration test |
| **RF-UMA-03-059** | Retornar EquinoRegularizadoResponse completo | El body DEBE contener el equino actualizado con DID definitivo | 🔴 MUST | API Contract | Contract test |
| **RF-UMA-03-060** | Incluir DID definitivo en respuesta | La respuesta DEBE incluir el DID definitivo migrado | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-061** | Incluir historial de transiciones | La respuesta DEBE incluir el historial de transiciones de estado | 🟠 SHOULD | API Contract | Integration test |
| **RF-UMA-03-062** | Incluir firma PQC en respuesta | La respuesta DEBE incluir headers `X-Hayate-Signature` y `X-Hayate-PQC-Signature` | 🟠 SHOULD | ADR-API-003 | Integration test |
| **RF-UMA-03-063** | Retornar 400 en error de validación | Si hay error de validación, retornar 400 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-064** | Retornar 404 si equino no existe | Si el equino NN no existe, retornar 404 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-065** | Retornar 409 si estado inválido | Si el equino no está en estado NN, retornar 409 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-066** | Retornar 422 si deadline vencido | Si el deadline venció, retornar 422 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-067** | Retornar 403 si Legal Hold activo | Si hay Legal Hold sin resolver, retornar 403 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-068** | Retornar 401 si no autenticado | Si falta token válido, retornar 401 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-069** | Retornar 403 si sin permiso | Si el actor no tiene permiso, retornar 403 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-070** | Retornar 429 si rate limit excedido | Si se excede el rate limit, retornar 429 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-03-071** | Incluir request_id en toda respuesta | Toda respuesta DEBE incluir `X-Request-Id` | 🔴 MUST | Observability | Integration test |

### 6.10. Grupo: Flujos Alternativos

| ID | Requisito | Descripción | Prioridad | Verificación |
|----|-----------|-------------|-----------|--------------|
| **RF-UMA-03-072** | Soportar regularización solo con microchip | El sistema DEBE permitir regularizar con solo microchip (UELN opcional) | 🔴 MUST | Integration test |
| **RF-UMA-03-073** | Soportar regularización solo con UELN | El sistema DEBE permitir regularizar con solo UELN (microchip opcional) | 🟠 SHOULD | Integration test |
| **RF-UMA-03-074** | Soportar regularización con genealogía | El sistema DEBE permitir incluir genealogía durante la regularización | 🟠 SHOULD | Integration test |
| **RF-UMA-03-075** | Soportar regularización con documentos | El sistema DEBE permitir adjuntar documentos durante la regularización | 🟡 MAY | Integration test |
| **RF-UMA-03-076** | Soportar idempotency key | El sistema DEBE aceptar header `Idempotency-Key` y retornar misma respuesta si se reenvía | 🔴 MUST | ADR-API-006 | Integration test |
| **RF-UMA-03-077** | Soportar dry-run mode | El sistema DEBE permitir validación sin persistencia (header `X-Dry-Run: true`) | 🟡 MAY | Integration test |

### 6.11. Grupo: Flujos de Excepción

| ID | Requisito | Descripción | Prioridad | Verificación |
|----|-----------|-------------|-----------|--------------|
| **RF-UMA-03-078** | Manejar timeout de SENASA | Si SENASA no responde en 2s, continuar con validación local y flaggear para verificación posterior | 🟠 SHOULD | Integration test |
| **RF-UMA-03-079** | Manejar timeout de Stud Book | Si Stud Book no responde en 2s, continuar con validación local y flaggear | 🟠 SHOULD | Integration test |
| **RF-UMA-03-080** | Manejar fallo de KIZUSHI | Si KIZUSHI falla, buffer local del evento + retry + alerta a SRE | 🔴 MUST | Integration test |
| **RF-UMA-03-081** | Manejar fallo de SHUGO | Si SHUGO falla, retornar 503 con `SERVICE_UNAVAILABLE` | 🔴 MUST | Integration test |
| **RF-UMA-03-082** | Manejar fallo de base de datos | Si BD falla, rollback completo + 500 con `INTERNAL_ERROR` | 🔴 MUST | Integration test |
| **RF-UMA-03-083** | Manejar fallo de generación de DID | Si generación de DID falla, retry 3 veces + fallback a método alternativo | 🔴 MUST | Unit test |
| **RF-UMA-03-084** | Manejar fallo de actualización de estado | Si actualización de estado vital falla, rollback + 422 con `INVALID_STATE_TRANSITION` | 🔴 MUST | Integration test |
| **RF-UMA-03-085** | Manejar fallo de cancelación de alertas | Si cancelación de alertas falla, continuar con regularización y cancelar en background | 🟠 SHOULD | Integration test |
| **RF-UMA-03-086** | Manejar fallo de resolución de Legal Hold | Si resolución de Legal Hold falla, retornar 202 con `LEGAL_HOLD_PENDING` | 🟠 SHOULD | Integration test |
| **RF-UMA-03-087** | Manejar concurrent regularizarion conflict | Si dos requests simultáneos intentan regularizar mismo equino, solo uno debe tener éxito | 🔴 MUST | Integration test |
| **RF-UMA-03-088** | Manejar payload demasiado grande | Si body > 1MB, retornar 413 con `PAYLOAD_TOO_LARGE` | 🟠 SHOULD | Integration test |
| **RF-UMA-03-089** | Manejar content-type incorrecto | Si Content-Type ≠ application/json, retornar 415 con `UNSUPPORTED_MEDIA_TYPE` | 🟠 SHOULD | Integration test |
| **RF-UMA-03-090** | Manejar cross-tenant attempt | Si actor intenta regularizar equino de otro tenant, retornar 403 | 🔴 MUST | Security test |

### 6.12. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| **Validación de Entrada** | 9 | 7 |
| **Unicidad y Anti-Duplicación** | 7 | 5 |
| **Migración de Identidad** | 9 | 7 |
| **Persistencia** | 7 | 5 |
| **Emisión de Eventos** | 8 | 6 |
| **Sellado Criptográfico** | 7 | 5 |
| **Gestión de Alertas y Legal Hold** | 4 | 3 |
| **Notificaciones a Stakeholders** | 5 | 3 |
| **Respuesta al Cliente** | 15 | 11 |
| **Flujos Alternativos** | 6 | 3 |
| **Flujos de Excepción** | 13 | 7 |
| **TOTAL** | **90** | **62** |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-03-001** | Latencia p50 del endpoint POST /v1/equinos/{id}/regularizar | < 150ms | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-03-002** | Latencia p95 del endpoint POST /v1/equinos/{id}/regularizar | < 300ms | APM | 🔴 MUST |
| **RNF-UMA-03-003** | Latencia p99 del endpoint POST /v1/equinos/{id}/regularizar | < 600ms | APM | 🟠 SHOULD |
| **RNF-UMA-03-004** | Throughput mínimo sostenido | > 50 req/s | Load test (k6) | 🔴 MUST |
| **RNF-UMA-03-005** | Throughput pico soportado | > 200 req/s | Stress test | 🟠 SHOULD |
| **RNF-UMA-03-006** | Tiempo de validación de identificadores | < 50ms | APM | 🔴 MUST |
| **RNF-UMA-03-007** | Tiempo de migración de DID | < 100ms | APM | 🟠 SHOULD |
| **RNF-UMA-03-008** | Tiempo de firma PQC (Ed25519 + ML-DSA-65) | < 100ms | APM | 🔴 MUST |
| **RNF-UMA-03-009** | Tiempo de cálculo de hash SHA-512 | < 10ms | APM | 🟠 SHOULD |
| **RNF-UMA-03-010** | Tiempo de publicación a Kafka (asíncrono) | < 20ms | APM | 🟠 SHOULD |
| **RNF-UMA-03-011** | Tiempo de validación con SENASA | < 2000ms (con timeout) | Integration test | 🟡 MAY |
| **RNF-UMA-03-012** | Tiempo de validación con Stud Book | < 2000ms (con timeout) | Integration test | 🟡 MAY |
| **RNF-UMA-03-013** | Overhead total de crypto operations | < 150ms | APM breakdown | 🔴 MUST |

### 7.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-03-014** | Disponibilidad del endpoint | 99.99% (4.3 min downtime/mes) | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-03-015** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-03-016** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-03-017** | Multi-region failover | Automático, sin intervención | Chaos testing | 🟠 SHOULD |
| **RNF-UMA-03-018** | Circuit breaker en SENASA | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-03-019** | Circuit breaker en Stud Book | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-03-020** | Fallback si SENASA cae | Validación local + flag | Integration test | 🟠 SHOULD |
| **RNF-UMA-03-021** | Fallback si Stud Book cae | Validación local + flag | Integration test | 🟠 SHOULD |
| **RNF-UMA-03-022** | Buffer local si KIZUSHI cae | Máx 1000 eventos en buffer + retry | Integration test | 🔴 MUST |
| **RNF-UMA-03-023** | Graceful degradation | Si feature opcional falla, UC principal sigue funcionando | Chaos testing | 🟠 SHOULD |

### 7.3. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-03-024** | Escalar horizontalmente sin downtime | 1-20 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-03-025** | Soportar 200,000 equinos regularizados en producción (año 5) | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-03-026** | Soportar 2,000 tenants simultáneos | Multi-tenancy validation | Load test | 🟠 SHOULD |
| **RNF-UMA-03-027** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-03-028** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-03-029** | Auto-scaling basado en requests > 50/s | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 7.4. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-03-030** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-03-031** | Cifrado en reposo | AES-256-GCM (campos sensibles) | Security scan | 🔴 MUST |
| **RNF-UMA-03-032** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-03-033** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-03-034** | Validación de input contra SQL injection | 100% parameterized queries | SAST + DAST | 🔴 MUST |
| **RNF-UMA-03-035** | Validación de input contra XSS | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-03-036** | Rate limiting | 50 req/min por tenant | Load test | 🔴 MUST |
| **RNF-UMA-03-037** | Audit trail de cada operación | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-03-038** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-03-039** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-03-040** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |

### 7.5. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-03-041** | Tiempo de onboarding para nuevo coordinador | < 15 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-03-042** | Task completion rate (regularización) | > 90% | Usability test | 🔴 MUST |
| **RNF-UMA-03-043** | Time on task (regularización) | < 5 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-03-044** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-03-045** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-03-046** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-03-047** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-03-048** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-03-049** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-03-050** | Feedback visual en cada acción | 100% | UX review | 🔴 MUST |

### 7.6. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-03-051** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-03-052** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-03-053** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-03-054** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-03-055** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-03-056** | Metrics por endpoint | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-03-057** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-03-058** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |
| **RNF-UMA-03-059** | JSDoc en código público | 100% | ESLint rule | 🟠 SHOULD |

### 7.7. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-03-060** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-03-061** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-03-062** | Ley 14.346 (Bienestar Animal) compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-03-063** | SENASA Res. 211/2019 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-03-064** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-03-065** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-03-066** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-03-067** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-03-068** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-03-069** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |
| **RNF-UMA-03-070** | Legal Hold enforcement | 100% respetado | Legal audit | 🔴 MUST |

### 7.8. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| **Performance** | 13 | 7 |
| **Disponibilidad y Resiliencia** | 10 | 6 |
| **Escalabilidad** | 6 | 3 |
| **Seguridad** | 11 | 9 |
| **Usabilidad y Accesibilidad** | 10 | 6 |
| **Mantenibilidad y Observabilidad** | 9 | 5 |
| **Compliance y Auditoría** | 11 | 9 |
| **TOTAL** | **70** | **45** |

---

## 8. Requisitos de Datos

### 8.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Equino** | Aggregate Root | Update (estado vital, DID, identificadores) |
| **Identificador** | Entity | Create (microchip, UELN) |
| **Propietario** | Entity | Update (verificación) |
| **Genealogía** | Entity | Create (opcional) |
| **DocumentoEquino** | Entity | Create (opcional) |
| **AlertaRegularizacion** | Entity | Delete/Cancel |
| **DenunciaAsociada** | Entity | Update (Legal Hold) |
| **DID** | Value Object | Migrate (provisional → definitivo) |
| **Microchip** | Value Object | Create |
| **UELN** | Value Object | Create |
| **EstadoVital** | Value Object | Update (NN → Activo) |
| **FirmaHibrida** | Value Object | Create (sellado) |

### 8.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `equino_nn_id` | UUID | Existente en estado NN | "550e8400-..." |
| `microchip` | string(15) | Formato ISO 11784/11785, checksum Luhn | "032123456789012" |
| `ueln` | string(15) | Formato UELN | "ARG001234567890" |
| `actor_id` | DID | Autenticado | "did:hayate:coordinador-123" |
| `tenant_id` | UUID | Mismo tenant del equino NN | "tenant-123-uuid" |
| `idempotency_key` | string | UUID | "idem-123" |

**Nota:** Al menos uno de `microchip` o `ueln` es obligatorio.

### 8.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `genealogia.padre_did` | DID | Si se conoce el padre |
| `genealogia.madre_did` | DID | Si se conoce la madre |
| `genealogia.coeficiente_consanguinidad` | decimal | Si hay genealogía |
| `documentos` | array | Documentos adicionales |
| `resolver_legal_hold` | boolean | Si la denuncia fue archivada |

### 8.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-03-001** | DID definitivo único | Cada equino regularizado tiene un DID definitivo único | 🔴 MUST |
| **RD-UMA-03-002** | Microchip único | Cada microchip es único globalmente | 🔴 MUST |
| **RD-UMA-03-003** | UELN único | Cada UELN es único globalmente | 🔴 MUST |
| **RD-UMA-03-004** | Historial de transiciones | Todas las transiciones de estado deben quedar registradas | 🔴 MUST |
| **RD-UMA-03-005** | DID provisional preservado | El DID provisional debe mantenerse en el historial | 🔴 MUST |
| **RD-UMA-03-006** | Identificadores verificados | Los identificadores deben marcarse como verificados | 🔴 MUST |
| **RD-UMA-03-007** | Alertas canceladas | Las alertas de regularización deben marcarse como canceladas | 🔴 MUST |
| **RD-UMA-03-008** | Legal Hold resuelto | Si aplica, el Legal Hold debe desactivarse | 🔴 MUST |
| **RD-UMA-03-009** | Tenant isolation | El equino regularizado pertenece al mismo tenant | 🔴 MUST |
| **RD-UMA-03-010** | Versionado incrementado | La versión del aggregate debe incrementarse | 🔴 MUST |
| **RD-UMA-03-011** | Timestamps consistentes | `updated_at` debe actualizarse | 🔴 MUST |
| **RD-UMA-03-012** | PII encryption at rest | Campos PII deben estar cifrados | 🔴 MUST |
| **RD-UMA-03-013** | Hash integrity | Cada documento debe tener hash SHA-512 | 🔴 MUST |
| **RD-UMA-03-014** | PQC signature on critical data | Datos críticos deben tener firma PQC | 🔴 MUST |

---

## 9. Requisitos de Integración

### 9.1. APIs Consumidas

| API | Sistema | Método | Timeout | Fallback |
|-----|---------|--------|---------|----------|
| **SHUGO KAGI** | Autenticación | OIDC introspection | 500ms | 401 |
| **SHUGO TORII** | RBAC | REST | 500ms | 403 |
| **SHUGO KIZUNA** | ReBAC | GraphQL | 1000ms | 403 |
| **HITO** | Validación de propietario | REST | 500ms | 403 |
| **SENASA** | Validación de microchip | REST | 2000ms | Local validation + flag |
| **Stud Book** | Validación de UELN | REST | 2000ms | Local validation + flag |
| **KIZUSHI** | Sellado de eventos | gRPC | 1000ms | Buffer + retry |
| **HOUSHI** | Resolución de Legal Hold | REST | 2000ms | Manual review |
| **NOTIFY** | Notificaciones | Event | Async | Best effort |
| **OMOTE** | Actualización de perfil público | REST | 1000ms | Skip si falla |

### 9.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Regularizar Equino NN** | POST | `/v1/equinos/nn/{id}/regularizar` | OpenAPI 3.0 |
| **Consultar Equino Regularizado** | GET | `/v1/equinos/{id}` | OpenAPI 3.0 |
| **Listar Equinos Regularizados** | GET | `/v1/equinos/regularizados` | OpenAPI 3.0 |

### 9.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **EquinoRegularizado** | `uma.equinos.regularizados` | KIZUSHI, NOTIFY, OMOTE, SENASA, Stud Book |
| **DIDMigrado** | `uma.dids.migrados` | KIZUSHI, DID Resolver |
| **LegalHoldResuelto** | `uma.legal.resueltos` | HOUSHI, KIZUSHI |
| **AlertasCanceladas** | `uma.alertas.canceladas` | NOTIFY |

### 9.4. Eventos Consumidos

| Evento | Topic | Producer | Acción |
|--------|-------|----------|--------|
| **DenunciaArchivada** | `houshi.denuncias.archivadas` | HOUSHI | Permitir regularización |
| **DenunciaActiva** | `houshi.denuncias.activas` | HOUSHI | Bloquear regularización |

### 9.5. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-03-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests de contrato | 🔴 MUST |
| **RI-UMA-03-002** | Circuit breaker en todas las integraciones | Todas las APIs externas DEBEN tener circuit breaker | 🔴 MUST |
| **RI-UMA-03-003** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar con backoff | 🔴 MUST |
| **RI-UMA-03-004** | Timeouts configurables | Todos los timeouts DEBEN ser configurables por entorno | 🟠 SHOULD |
| **RI-UMA-03-005** | Correlation ID propagation | El correlation_id DEBE propagarse en todas las llamadas | 🔴 MUST |
| **RI-UMA-03-006** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-03-007** | API versioning | Todas las APIs DEBEN soportar versionado `/v1/`, `/v2/` | 🔴 MUST |
| **RI-UMA-03-008** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-03-009** | Bulkhead pattern | Cada integración DEBE tener pool de conexión aislado | 🟠 SHOULD |
| **RI-UMA-03-010** | Graceful degradation | Si integración opcional falla, UC continúa | 🟠 SHOULD |
| **RI-UMA-03-011** | Notificación a SENASA | Si hay microchip, DEBE notificarse a SENASA | 🔴 MUST |
| **RI-UMA-03-012** | Notificación a Stud Book | Si hay UELN, DEBE notificarse al Stud Book | 🟠 SHOULD |
| **RI-UMA-03-013** | Actualización de perfil público | El perfil público DEBE actualizarse en OMOTE | 🟠 SHOULD |

---

## 10. Requisitos de UI/UX

### 10.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Lista de Equinos NN** | Listado de equinos NN elegibles para regularización | Table, filters, search |
| **Detalle de Equino NN** | Información completa del equino NN | Profile card, alerts, Legal Hold status |
| **Formulario de Regularización** | Formulario para ingresar identificadores | Form inputs, validation, file upload |
| **Revisión y Confirmación** | Resumen de datos antes de regularizar | Summary card, edit links |
| **Success Screen** | Confirmación de regularización exitosa | DID definitivo, QR code, download VC |
| **Error Screen** | Manejo de errores (deadline vencido, Legal Hold) | Error messages, next steps |

### 10.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-03-001** | Wizard de 3 pasos | El formulario DEBE usar wizard de 3 pasos (Identificadores → Revisión → Confirmación) | 🔴 MUST |
| **RUI-UMA-03-002** | Validación en tiempo real | Los campos DEBEN validarse on-blur | 🔴 MUST |
| **RUI-UMA-03-003** | Inline error messages | Los errores DEBEN mostrarse junto al campo | 🔴 MUST |
| **RUI-UMA-03-004** | Loading states | Cada acción DEBE tener feedback visual | 🔴 MUST |
| **RUI-UMA-03-005** | Skeleton screens | Durante carga, DEBEN mostrarse skeletons | 🟠 SHOULD |
| **RUI-UMA-03-006** | Undo capability | Tras éxito, DEBE haber opción de undo 30s | 🟠 SHOULD |
| **RUI-UMA-03-007** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-03-008** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-03-009** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-03-010** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-03-011** | Indicador de deadline | Mostrar días restantes para regularización | 🔴 MUST |
| **RUI-UMA-03-012** | Indicador de Legal Hold | Mostrar estado de Legal Hold si aplica | 🔴 MUST |
| **RUI-UMA-03-013** | QR code del DID definitivo | En success, mostrar QR para escaneo | 🟡 MAY |
| **RUI-UMA-03-014** | Download VC | Permitir descargar el Pasaporte de Vida | 🟠 SHOULD |
| **RUI-UMA-03-015** | Share profile | Permitir compartir perfil público | 🟡 MAY |
| **RUI-UMA-03-016** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-03-017** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-03-018** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-03-019** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-03-020** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |

---

## 11. Requisitos de Seguridad

### 11.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de identidad del actor | MFA + hardware token + device cert | 🔴 |
| **Tampering** | Alteración de identificadores durante migración | Firmas PQC + hash chains | 🔴 |
| **Repudiation** | Actor niega haber regularizado el equino | PQC signature + LTV + KIZUSHI WORM | 🔴 |
| **Information Disclosure** | Fuga de datos sensibles durante migración | Encryption + access control + audit | 🔴 |
| **Denial of Service** | Ataques de fuerza bruta al endpoint | Rate limiting + WAF + circuit breaker | 🟠 |
| **Elevation of Privilege** | Actor sin permiso intenta regularizar | RBAC + ABAC + ReBAC + OPA | 🔴 |

### 11.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-03-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-03-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-03-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-03-004** | RBAC check | Verificar permiso `uma:equino:regularize` | 🔴 MUST |
| **RS-UMA-03-005** | ABAC check | Verificar tenant isolation | 🔴 MUST |
| **RS-UMA-03-006** | ReBAC check | Verificar relación actor-equino | 🟠 SHOULD |
| **RS-UMA-03-007** | SoD check | Verificar no conflicto de deberes | 🟠 SHOULD |
| **RS-UMA-03-008** | Input sanitization | Sanitizar todos los inputs contra XSS/SQLi | 🔴 MUST |
| **RS-UMA-03-009** | Rate limiting | 50 req/min por tenant | 🔴 MUST |
| **RS-UMA-03-010** | Request signing | Verificar firma del request (si aplica) | 🟠 SHOULD |
| **RS-UMA-03-011** | Response signing | Firmar respuesta con PQC | 🟠 SHOULD |
| **RS-UMA-03-012** | Audit logging | Loguear cada request en KIZUSHI | 🔴 MUST |
| **RS-UMA-03-013** | Anomaly detection | Detectar patrones sospechosos | 🟠 SHOULD |
| **RS-UMA-03-014** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-03-015** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-03-016** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-03-017** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-03-018** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-03-019** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-03-020** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |

---

## 12. Requisitos de Privacidad

### 12.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **DID definitivo del equino** | 🟢 Público | Consentimiento | Permanente |
| **DID provisional anterior** | 🟡 Confidencial | Consentimiento | Permanente (historial) |
| **Microchip** | 🟠 Restringido | Consentimiento | Permanente |
| **UELN** | 🟢 Público | Consentimiento | Permanente |
| **Nombre del propietario** | 🟡 Confidencial | Consentimiento | Duración relación + 7 años |
| **Email del propietario** | 🟡 Confidencial | Consentimiento | Duración relación + 7 años |
| **Teléfono del propietario** | 🟡 Confidencial | Consentimiento | Duración relación + 7 años |
| **Datos de denuncia (si Legal Hold)** | 🔴 Crítico | Legal Hold | Permanente |

### 12.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-03-001** | Consentimiento granular | El actor DEBE tener consentimiento explícito por propósito | 🔴 MUST |
| **RP-UMA-03-002** | ZKP para verificación | Verificar identidad sin revelar PII | 🔴 MUST |
| **RP-UMA-03-003** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-03-004** | Purpose limitation | Datos solo para fines declarados | 🔴 MUST |
| **RP-UMA-03-005** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-03-006** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-03-007** | Right to be forgotten support | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-03-008** | Right to access support | Soportar DSAR | 🔴 MUST |
| **RP-UMA-03-009** | Right to portability support | Soportar exportación JSON/FHIR/VC | 🟠 SHOULD |
| **RP-UMA-03-010** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-03-011** | Privacy impact assessment | DPIA completado para este UC | 🔴 MUST |
| **RP-UMA-03-012** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-03-013** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-03-014** | Publication Firewall | Sanitizar PII en perfiles públicos | 🔴 MUST |
| **RP-UMA-03-015** | Privacy by default | Visibilidad default = Privado | 🔴 MUST |
| **RP-UMA-03-016** | Historial de DID preservado | El DID provisional debe mantenerse en historial | 🔴 MUST |

---

## 13. Requisitos de Compliance

### 13.1. Matriz de Compliance

| Regulación | Artículo | Requisito | Implementación | Verificación |
|------------|----------|-----------|----------------|--------------|
| **GDPR** | Art. 5 | Principios de tratamiento | Data minimization, purpose limitation | DPO audit |
| **GDPR** | Art. 6 | Base legal | Consentimiento + contrato | Legal review |
| **GDPR** | Art. 9 | Datos sensibles | Consentimiento explícito | Consent tracking |
| **GDPR** | Art. 25 | Privacy by Design | PQC, ZKP, encryption | Security audit |
| **GDPR** | Art. 30 | ROPA | Registro en ROPA | DPO audit |
| **GDPR** | Art. 32 | Seguridad | AES-256-GCM, TLS 1.3 | Pen test |
| **Ley 25.326** | Art. 5 | Principios | Equivalentes GDPR | Legal audit AR |
| **Ley 25.326** | Art. 14 | Derechos ARCO | DSAR implementation | DPO audit |
| **Ley 14.346** | Art. 3 | Identificación obligatoria | Regularización en 90 días | SENASA integration |
| **Ley 14.346** | Art. 5 | Denuncias | Legal Hold enforcement | Legal review |
| **SENASA** | Res. 211/2019 | Identificación equina | Microchip + UELN | Integration test |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **W3C DID** | Core 1.0 | Identidad descentralizada | DID generation + resolution | W3C compliance |
| **W3C VC** | 2.0 | Credenciales verificables | Pasaporte de Vida | W3C compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **ISO 11784/11785** | — | Identificación animal | Microchip 15 dígitos | ISO compliance |

### 13.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-03-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-03-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-03-003** | Ley 14.346 compliance | Cumplir bienestar animal | 🔴 MUST |
| **RC-UMA-03-004** | SENASA Res. 211/2019 compliance | Cumplir identificación equina | 🔴 MUST |
| **RC-UMA-03-005** | W3C DID compliance | DID generado según W3C standard | 🔴 MUST |
| **RC-UMA-03-006** | W3C VC compliance | VC generado según W3C standard | 🔴 MUST |
| **RC-UMA-03-007** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-03-008** | ISO 11784 compliance | Microchip según estándar ISO | 🔴 MUST |
| **RC-UMA-03-009** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-03-010** | RFC 3161 timestamp compliance | Timestamp de TSA confiable | 🔴 MUST |
| **RC-UMA-03-011** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-03-012** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-03-013** | DPIA completed | DPIA aprobado por DPO | 🔴 MUST |
| **RC-UMA-03-014** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-03-015** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-03-016** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-03-017** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |
| **RC-UMA-03-018** | Deadline regularización | 90 días según SENASA | 🔴 MUST |
| **RC-UMA-03-019** | Legal Hold enforcement | Respetar Legal Hold activo | 🔴 MUST |
| **RC-UMA-03-020** | Notificación a SENASA | Notificar regularización con microchip | 🔴 MUST |

---

## 14. Restricciones y Supuestos

### 14.1. Restricciones

| ID | Restricción | Impacto |
|----|-------------|---------|
| **CON-01** | PostgreSQL 15+ como base de datos principal | Limita opciones de NoSQL |
| **CON-02** | AWS como cloud provider principal | Vendor lock-in mitigado con multi-cloud strategy |
| **CON-03** | Kubernetes como orquestador | Requiere expertise en K8s |
| **CON-04** | OpenTelemetry como estándar de observabilidad | Overhead de instrumentation |
| **CON-05** | PQC libraries aún en estandarización NIST | Riesgo de cambios de spec |
| **CON-06** | Budget de USD 2.5M para Fase 1 | Limita alcance |
| **CON-07** | Timeline de 18 semanas para MVP | Presión de tiempo |
| **CON-08** | Equipo de 12 personas en Fase 1 | Capacidad limitada |
| **CON-09** | Idioma español como principal | i18n necesario para expansión |
| **CON-10** | Cumplimiento GDPR + Ley 25.326 + Ley 14.346 simultáneo | Complejidad regulatoria |
| **CON-11** | Deadline de 90 días es regulatorio | No se puede extender sin autorización legal |
| **CON-12** | Legal Hold debe respetarse | No se puede regularizar con Legal Hold activo sin resolver |

### 14.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | SENASA API está disponible y estable | Reunión inicial + PoC | Integración manual costosa |
| **ASM-02** | Stud Book API está disponible y estable | Reunión inicial + PoC | Integración manual costosa |
| **ASM-03** | Los propietarios aceptarán DID definitivos | User research | Adopción baja |
| **ASM-04** | El mercado aceptará pricing USD 300/mes | A/B testing | Pivot de pricing |
| **ASM-05** | PQC libraries (liboqs) son estables | PoC + audit | Fallback a classical crypto |
| **ASM-06** | El equipo tiene expertise en DDD y Event Sourcing | Hiring + training | Rediseño |
| **ASM-07** | Los reguladores aceptarán evidencia digital | Legal review | Rediseño de compliance |
| **ASM-08** | La infraestructura AWS soporta multi-region | PoC | Single-region fallback |
| **ASM-09** | HOUSHI API está disponible para Legal Hold | Reunión inicial + PoC | Legal Hold manual |
| **ASM-10** | Los equinos NN tienen foto de reseña | Data validation | Regularización bloqueada |

---

## 15. Dependencias

### 15.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **NOTIFY (notificaciones)** | Async | 🟢 No | Best effort |
| **HOUSHI (Legal Hold)** | Legal | 🟠 Parcial | Manual review |
| **OMOTE (perfil público)** | Publicación | 🟢 No | Skip si falla |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |
| **S3 WORM** | Storage | 🔴 Sí | Ninguno |

### 15.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **SENASA API** | Validación de microchip | 🔴 Crítica | Local validation + flag |
| **Stud Book API** | Validación de UELN | 🟠 Alta | Local validation + flag |
| **TSA Provider** | Timestamp | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | Key management | 🔴 Crítica | On-prem HSM |

### 15.3. Dependencias de UCs Anteriores

| UC | Dependencia | Tipo |
|----|-------------|------|
| **UMA-02** | Equino NN debe existir | 🔴 Crítica |
| **UMA-01** | Modelo de equino identificado | 🟠 Alta |
| **UMA-04** | Gestión posterior de identificadores | 🟡 Media |
| **UMA-05** | Detección de duplicados | 🟠 Alta |
| **UMA-11** | Genealogía post-regularización | 🟡 Media |
| **UMA-17** | Pasaporte de Vida post-regularización | 🟠 Alta |
| **UMA-18** | Transiciones de estado vital | 🔴 Crítica |
| **UMA-20** | Legal Hold | 🟠 Alta |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | Un coordinador autenticado puede regularizar un equino NN con microchip válido | E2E test |
| **AC-02** | Un coordinador autenticado puede regularizar un equino NN con UELN válido | E2E test |
| **AC-03** | Un coordinador autenticado puede regularizar un equino NN con ambos identificadores | E2E test |
| **AC-04** | El sistema migra el DID provisional a DID definitivo | Integration test |
| **AC-05** | El sistema actualiza el estado vital de NN a Activo | Integration test |
| **AC-06** | El sistema vincula los identificadores al equino | Integration test |
| **AC-07** | El sistema cancela las alertas de regularización pendientes | Integration test |
| **AC-08** | El sistema resuelve Legal Hold si la denuncia fue archivada | Integration test |
| **AC-09** | El sistema emite evento EquinoRegularizado sellado con PQC | Integration test |
| **AC-10** | El sistema retorna HTTP 200 con EquinoRegularizadoResponse completo | Integration test |
| **AC-11** | El sistema rechaza regularización si el deadline venció | Integration test |
| **AC-12** | El sistema rechaza regularización si hay Legal Hold activo sin resolver | Integration test |
| **AC-13** | El sistema rechaza regularización si el identificador ya existe | Integration test |
| **AC-14** | El sistema soporta idempotency (mismo key = misma respuesta) | Integration test |
| **AC-15** | El sistema soporta dry-run mode | Integration test |
| **AC-16** | El sistema notifica a SENASA si hay microchip | Integration test |
| **AC-17** | El sistema notifica a Stud Book si hay UELN | Integration test |

### 16.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 < 300ms bajo carga normal | Load test |
| **AC-NF-02** | Throughput > 50 req/s sostenido | Stress test |
| **AC-NF-03** | Disponibilidad > 99.99% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 90% | Usability test |
| **AC-NF-08** | NPS > 50 en beta testing | Survey |
| **AC-NF-09** | 100% de eventos sellados con PQC + LTV | Crypto audit |
| **AC-NF-10** | 100% de alertas canceladas post-regularización | Integration test |
| **AC-NF-11** | 100% de Legal Hold resueltos post-regularización | Legal audit |
| **AC-NF-12** | 100% de notificaciones a SENASA/Stud Book | Integration test |

### 16.3. Definition of Done (DoD) del UC

Un UC UMA-03 está "Done" cuando:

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
- [ ] Legal audit aprobado (Legal Hold enforcement)
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Traceability matrix actualizada
- [ ] BDD scenarios aprobados por Product Owner
- [ ] UAT con 10 santuarios beta completado
- [ ] Deploy a producción con monitoring activo
- [ ] Runbook de operación documentado
- [ ] Post-mortem process listo
- [ ] Integración con SENASA validada
- [ ] Integración con Stud Book validada
- [ ] Integración con HOUSHI validada

---

## 17. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Creación de equino NN | Es UC separado | UMA-02 |
| Registro de equino identificado | Es UC separado | UMA-01 |
| Gestión posterior de identificadores | Es UC separado | UMA-04 |
| Detección de duplicados | Es UC separado | UMA-05 |
| Genealogía avanzada | Es UC separado | UMA-11 |
| Pasaporte de Vida (VC completo) | Es UC separado | UMA-17 |
| Transiciones de estado posteriores | Es UC separado | UMA-18 |
| Legal Hold management | Es UC separado | UMA-20 |
| Notificaciones | Otro motor | NOTIFY |
| Portal público | Otro motor | OMOTE |
| Integración FEI/Stud Books | Otro motor | TSUNAGU |
| Gestión de denuncias | Otro motor | HOUSHI |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-001: Identidad única y verificable para cada equino |
| **Stakeholder need** | SN-003: Coordinadores necesitan regularizar equinos NN |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rules** | BR-UMA-001 a BR-UMA-012, BR-UMA-040 |
| **UC ID** | UMA-03 (en `04_Master_UC_Registry.md`) |

### 18.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos/nn/{id}/regularizar` (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `EquinoRegularizado`, `DIDMigrado`, `LegalHoldResuelto`, `AlertasCanceladas` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Equino`, `Identificador`, `Propietario`, `Genealogía`, `DocumentoEquino`, `AlertaRegularizacion`, `DenunciaAsociada` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-03-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; Ley 14.346; SENASA Res. 211/2019 |
| **ADRs** | ADR-UMA-03-001 a ADR-UMA-03-007 |
| **Riesgos** | RISK-TECH-003, RISK-SEC-003, RISK-DEP-002 |

### 18.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| **RF-001** | POST /v1/equinos/nn/{id}/regularizar | — | Equino | UMA-03-T-U-01 | — |
| **RF-010** | POST /v1/equinos/nn/{id}/regularizar | — | Identificador | UMA-03-T-I-03 | BR-UMA-006 |
| **RF-017** | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | DID | UMA-03-T-U-08 | W3C DID |
| **RF-033** | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | — | UMA-03-T-I-08 | — |
| **RF-041** | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | FirmaHibrida | UMA-03-T-I-10 | NIST FIPS 204 |
| **RF-048** | POST /v1/equinos/nn/{id}/regularizar | AlertasCanceladas | AlertaRegularizacion | UMA-03-T-I-14 | BR-UMA-012 |
| **RF-049** | POST /v1/equinos/nn/{id}/regularizar | LegalHoldResuelto | DenunciaAsociada | UMA-03-T-S-04 | BR-UMA-040 |
| **RNF-001** | POST /v1/equinos/nn/{id}/regularizar | — | — | UMA-03-T-P-01 | SLA |
| **RNF-030** | POST /v1/equinos/nn/{id}/regularizar | — | — | UMA-03-T-S-01 | SOC 2 |

---

## 19. ADRs del UC

### 19.1. ADR-UMA-03-001: Migración de DID Provisional a Definitivo con Historial

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN tienen DID provisional (`did:hayate:nn:{uuid}`) que debe migrarse a DID definitivo (`did:hayate:{uuid}`) durante la regularización, manteniendo el historial de transiciones.
- **Decisión:** Implementar migración de DID con preservación del DID provisional en el historial de transiciones, y publicación del nuevo DID Document en el resolver.
- **Consecuencias:**
  - ✅ Identidad definitiva para el equino
  - ✅ Historial completo de transiciones preservado
  - ✅ Compatibilidad con sistemas que consultan DID provisional
  - ⚠️ Complejidad de migración (debe ser atómica)
  - ⚠️ Requiere actualización de referencias en otros sistemas
  - ⚠️ Posible confusión si hay consultas durante la migración

### 19.2. ADR-UMA-03-002: Validación Obligatoria con SENASA/Stud Book

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere validación de identificadores con organismos oficiales para cumplir con Ley 14.346 y SENASA Res. 211/2019.
- **Decisión:** Hacer la validación con SENASA (para microchip) y Stud Book (para UELN) obligatoria, con fallback a validación local + flag si las APIs externas fallan.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Identificadores verificados oficialmente
  - ✅ Trazabilidad legal completa
  - ⚠️ Dependencia de APIs externas
  - ⚠️ Posibles delays si APIs están caídas
  - ⚠️ Requiere circuit breakers y fallbacks

### 19.3. ADR-UMA-03-003: Cancelación Automática de Alertas de Regularización

- **Estado**: ✅ Accepted
- **Contexto:** Una vez regularizado el equino, las alertas de regularización pendientes (30d, 7d, 0d, +7d) deben cancelarse automáticamente.
- **Decisión:** Cancelar todas las alertas pendientes como parte de la transacción de regularización, con notificación a stakeholders.
- **Consecuencias:**
  - ✅ No se envían alertas innecesarias
  - ✅ Limpieza automática del sistema
  - ✅ Mejor experiencia de usuario
  - ⚠️ Requiere integración con Alert Scheduler
  - ⚠️ Posible fallo si Alert Scheduler está caído
  - ⚠️ Necesita logging de cancelación

### 19.4. ADR-UMA-03-004: Resolución de Legal Hold con Validación de HOUSHI

- **Estado**: ✅ Accepted
- **Contexto:** Si el equino NN tiene Legal Hold activo por denuncia, la regularización solo puede proceder si la denuncia fue archivada por autoridad competente.
- **Decisión:** Validar con HOUSHI API que la denuncia fue archivada antes de permitir la regularización. Si HOUSHI no está disponible, retornar 202 con `LEGAL_HOLD_PENDING`.
- **Consecuencias:**
  - ✅ Cumplimiento legal estricto
  - ✅ Protección de evidencia
  - ✅ Trazabilidad de resoluciones
  - ⚠️ Dependencia de HOUSHI API
  - ⚠️ Posible bloqueo si HOUSHI está caído
  - ⚠️ Requiere coordinación con Legal Counsel

### 19.5. ADR-UMA-03-005: Notificación Automática a SENASA y Stud Book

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

### 19.6. ADR-UMA-03-006: Transición de Estado Vital NN → Activo como Operación Atómica

- **Estado**: ✅ Accepted
- **Contexto:** La transición de estado vital de NN a Activo debe ser atómica con la migración de DID y vinculación de identificadores para mantener consistencia.
- **Decisión:** Implementar la transición de estado como parte de la misma transacción ACID que la migración de DID y vinculación de identificadores.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Sin estados intermedios inválidos
  - ✅ Rollback automático si falla
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 19.7. ADR-UMA-03-007: Preservación de DID Provisional en Historial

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

---

## 20. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA03-001** | SENASA API cae durante regularización | 3 | 4 | 12 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-UMA03-002** | Stud Book API cae durante regularización | 3 | 3 | 9 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-UMA03-003** | Migración de DID falla y deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-UMA03-004** | Legal Hold no se resuelve correctamente | 2 | 5 | 10 | Validación con HOUSHI + fallback manual | Legal Counsel |
| **RISK-UMA03-005** | Alertas no se cancelan después de regularización | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-UMA03-006** | Deadline vencido no se detecta correctamente | 2 | 4 | 8 | Validación de fecha + testing | QA Lead |
| **RISK-UMA03-007** | Identificadores duplicados no se detectan | 2 | 5 | 10 | Uniqueness check + database constraints | DBA Lead |
| **RISK-UMA03-008** | Notificación a SENASA/Stud Book falla | 3 | 3 | 9 | Retry + DLQ + monitoring | Integration Lead |
| **RISK-UMA03-009** | Perfil público no se actualiza en OMOTE | 2 | 3 | 6 | Retry + fallback manual | Integration Lead |
| **RISK-UMA03-010** | Race condition en regularización concurrente | 2 | 4 | 8 | Database constraints + optimistic locking | Architect |

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (CRUD + validación)** | L (Large) | 90 RFs, múltiples integraciones |
| **Domain Model (Migración DID)** | L (Large) | Lógica compleja de migración |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM |
| **Frontend (wizard 3 pasos)** | M (Medium) | UI compleja pero reutilizable |
| **Testing (unit + integration + E2E)** | L (Large) | 90 RFs + 70 RNFs |
| **Security (authz, PQC, audit)** | M (Medium) | Reutiliza patrones de UMA-01/02 |
| **Privacy (Legal Hold, consent)** | M (Medium) | Reutiliza HITO + HOUSHI |
| **Integration (SENASA, Stud Book, HOUSHI)** | L (Large) | 3 integraciones externas |
| **Documentation** | S (Small) | Plantillas existentes |
| **TOTAL** | **XXL (Extra Extra Large)** | Sprint 3-4 (8 semanas) |

### 21.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 65 | 13 stories de 5 pts promedio |
| Frontend | 40 | 8 stories |
| Integration | 45 | 9 stories (SENASA, Stud Book, HOUSHI) |
| Testing | 45 | 9 stories |
| Security/Privacy | 25 | 5 stories |
| Documentation | 10 | 2 stories |
| **TOTAL** | **230** | ~11 sprints con equipo de 6 devs |

### 21.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + unit tests |
| **Sprint 2** | 2 semanas | Backend completo + integration tests |
| **Sprint 3** | 2 semanas | Frontend wizard + E2E tests |
| **Sprint 4** | 2 semanas | Integrations (SENASA, Stud Book, HOUSHI) |
| **Sprint 5** | 2 semanas | Security, privacy, performance, UAT |
| **TOTAL** | **10 semanas** | UC listo para producción |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (equino identificado) |
| `01_Requirements_Specification.md` (UMA-02) | UC precedente (equino NN) |
| `01_EPIC_Domain_Model.md` | Entidades usadas |
| `02_Equine_Lifecycle_State_Model.md` | Transición NN → Activo |
| `03_Business_Rules_Catalog.md` | Reglas aplicadas (BR-UMA-001 a BR-UMA-012, BR-UMA-040) |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | Contrato de API |
| `07_Domain_Events_Contract.md` | Eventos EquinoRegularizado, DIDMigrado, etc. |
| `08_SHUGO_Authorization_Matrix.md` | Permisos requeridos |
| `09_NFR_and_Performance_Targets.md` | SLAs y targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad, retención, Legal Hold |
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
| `10_AI_Ethics_Standards.md` | Ética en ML de duplicados |
| `11_Privacy_Framework.md` | GDPR, Ley 25.326 |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 22.3. Estándares Externos

| Estándar | URL | Aplicación |
|----------|-----|------------|
| **IEEE 830** | https://en.wikipedia.org/wiki/IEEE_830 | Formato de SRS |
| **ISO/IEC/IEEE 29148** | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **W3C DID Core** | https://www.w3.org/TR/did-core/ | Generación de DID |
| **W3C Verifiable Credentials** | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida |
| **ISO 11784/11785** | https://www.iso.org/standard/16416.html | Microchips |
| **UELN** | https://www.waho.org/ | Número de vida universal |
| **NIST PQC** | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR** | https://gdpr.eu/ | Protección de datos |
| **Ley 14.346** | http://www.sai.gob.ar/ | Bienestar animal Argentina |
| **Ley 25.326** | http://www.sai.gob.ar/ | Protección de datos Argentina |
| **SENASA Res. 211/2019** | https://www.argentina.gob.ar/senasa | Identificación equina |
| **WCAG 2.1** | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-03 con 90 RFs, 70 RNFs, 14 RDs, 13 RIs, 20 RUIs, 20 RSs, 16 RPs, 20 RCs, pre/postcondiciones, actores, 6 flujos alternativos, 25 flujos de excepción, trazabilidad, 7 ADRs, 10 riesgos, estimación de esfuerzo y referencias cruzadas |

---

## 24. Anexos

- **Anexo A:** JSON Schema del Request (RegularizarEquinoNNRequest)
- **Anexo B:** JSON Schema del Response (EquinoRegularizadoResponse)
- **Anexo C:** CloudEvent Schema (EquinoRegularizado)
- **Anexo D:** CloudEvent Schema (DIDMigrado)
- **Anexo E:** CloudEvent Schema (LegalHoldResuelto)
- **Anexo F:** CloudEvent Schema (AlertasCanceladas)
- **Anexo G:** OPA/Rego Policy (uma:equino:regularize)
- **Anexo H:** Wireframe del Wizard (3 pasos)
- **Anexo I:** Matriz de Trazabilidad completa del UC
- **Anexo J:** Glosario de términos específicos del UC
- **Anexo K:** Referencias a estándares ISO/IEC aplicables
- **Anexo L:** SENASA Integration Contract
- **Anexo M:** Stud Book Integration Contract
- **Anexo N:** HOUSHI Integration Contract
- **Anexo O:** DID Migration Algorithm Specification
- **Anexo P:** Legal Hold Resolution Workflow

---

<div align="center">
<i>馬 — "Caballo" — El puente crítico entre identidad provisional y definitiva en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-03. Acceso obligatorio para Product Owners, Tech Leads, QA Leads, Legal Counsel y auditores.</i>
</div>