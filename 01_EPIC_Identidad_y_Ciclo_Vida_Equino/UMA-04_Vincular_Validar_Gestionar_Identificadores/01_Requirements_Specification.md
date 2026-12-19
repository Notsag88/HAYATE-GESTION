# 01_Requirements_Specification — Especificación de Requisitos del Caso de Uso UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Tech Leads, QA Leads, Security Engineers, DPO, Legal Counsel y auditores de integración regulatoria  
> **Estándar de Referencia:** IEEE 830 / ISO/IEC/IEEE 29148 (Software Requirements Specification), ISO 11784/11785, UELN Standard, W3C DID Core, Ley 14.346, SENASA Res. 211/2019  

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

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**. Es el contrato formal entre negocio, desarrollo, QA, seguridad, legal y compliance para la implementación de este UC, que constituye el **módulo de gestión post-regularización** de identificadores equinos en el ecosistema HAYATE.

A diferencia de los UCs de creación (UMA-01, UMA-02) y regularización (UMA-03), este UC se enfoca en el **ciclo de vida completo de los identificadores** una vez que el equino ya está identificado: vinculación de nuevos identificadores, re-verificación con organismos externos, actualización de datos, desvinculación segura, y gestión de historial de cambios.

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
| **Desarrolladores Backend/Frontend** | Implementar funcionalidad |
| **QA Lead / Test Engineers** | Diseñar suites de test, validar aceptación |
| **Security Engineer** | Validar requisitos de seguridad |
| **DPO** | Validar requisitos de privacidad |
| **Legal Counsel** | Validar compliance regulatorio |
| **SRE** | Validar NFRs de disponibilidad y performance |
| **UX Designer** | Validar requisitos de interfaz |
| **Auditores** | Verificar trazabilidad y cumplimiento |

### 1.4. Convenciones del Documento

| Convención | Significado |
|------------|-------------|
| **RF-UMA-04-XXX** | Requisito Funcional del UC UMA-04 |
| **RNF-UMA-04-XXX** | Requisito No Funcional del UC UMA-04 |
| **RD-UMA-04-XXX** | Requisito de Datos del UC UMA-04 |
| **RI-UMA-04-XXX** | Requisito de Integración del UC UMA-04 |
| **RUI-UMA-04-XXX** | Requisito de UI/UX del UC UMA-04 |
| **RS-UMA-04-XXX** | Requisito de Seguridad del UC UMA-04 |
| **RP-UMA-04-XXX** | Requisito de Privacidad del UC UMA-04 |
| **RC-UMA-04-XXX** | Requisito de Compliance del UC UMA-04 |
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
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria (AR) |
| **UELN** | Universal Equine Life Number |
| **FEI** | Fédération Équestre Internationale |
| **Stud Book** | Registro genealógico oficial de una raza |
| **Identificador** | Cualquier medio único de identificación del equino (microchip, UELN, registro, etc.) |
| **Vinculación** | Proceso de asociar un identificador a un equino ya identificado |
| **Re-verificación** | Proceso de validar nuevamente un identificador con el organismo certificador |
| **Desvinculación** | Proceso de remover un identificador de un equino (con restricciones) |
| **Historial de Identificadores** | Registro inmutable de todos los cambios de identificadores |
| **SLA / SLO / SLI** | Service Level Agreement / Objective / Indicator |
| **TTL** | Time To Live |
| **p50 / p95 / p99** | Percentiles de latencia |
| **MUST / SHOULD / MAY** | Obligatoriedad según RFC 2119 |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-04: Vincular, Validar y Gestionar Identificadores** permite que un actor autorizado (coordinador de santuario, veterinario, propietario verificado) gestione el ciclo de vida completo de los identificadores de un equino **ya identificado** (estado vital `Activo`). Este UC opera **post-regularización** (después de UMA-03) y es fundamental para mantener la identidad del equino actualizada, verificada y compliant con organismos regulatorios.

El UC es responsable de:

1. **Vincular nuevos identificadores** a un equino ya identificado (microchip adicional, UELN, registros FEI, Stud Book, etc.)
2. **Validar formato y unicidad** de cada identificador según su tipo
3. **Verificar identificadores** con organismos externos (SENASA, Stud Books, FEI)
4. **Re-verificar periódicamente** identificadores existentes
5. **Actualizar datos** de identificadores (ej: cambio de propietario en registro)
6. **Desvincular identificadores** de forma segura (con restricciones estrictas)
7. **Mantener historial inmutable** de todos los cambios de identificadores
8. **Detectar conflictos** con otros equinos (integración con UMA-05)
9. **Emitir eventos de dominio** para trazabilidad (`IdentificadorVinculado`, `IdentificadorVerificado`, `IdentificadorActualizado`, `IdentificadorDesvinculado`)
10. **Sellar cambios** con firma PQC + LTV en KIZUSHI
11. **Notificar a organismos** externos sobre cambios relevantes
12. **Actualizar perfil público** en OMOTE con nuevos identificadores

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Mantiene identidades actualizadas y verificadas, evitando sanciones |
| **Para el Equino** | Identidad digital completa y verificada por múltiples organismos |
| **Para el Propietario** | Acceso a competiciones FEI, transferencias, seguros |
| **Para el Regulador** | Trazabilidad completa de cambios de identidad |
| **Para HAYATE** | Datos de identidad ricos y verificados, base para Pasaporte de Vida |

### 2.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) |
|---------|----------------------|----------------------|------------------------|----------------------|
| **Estado inicial del equino** | No existe | NN | NN | **Activo** |
| **Operación principal** | Crear con IDs | Crear sin IDs | Migrar DID + vincular IDs | **Gestionar IDs existentes** |
| **Identificadores** | Obligatorios al crear | Ninguno | Obligatorios al regularizar | **CRUD sobre existentes** |
| **Validación regulatoria** | Obligatoria | Opcional | Obligatoria | **Periódica + on-demand** |
| **Historial de cambios** | No aplica | No aplica | Migración DID | **Completo e inmutable** |
| **Desvinculación** | No aplica | No aplica | No aplica | **Sí, con restricciones** |
| **Re-verificación** | No aplica | No aplica | No aplica | **Sí, periódica** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | **Alta** |
| **Frecuencia** | Una vez | Una vez | Una vez | **Múltiples veces** |

### 2.4. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Primary (core business) |
| **Complejidad** | Alta (CRUD + validación regulatoria + historial inmutable) |
| **Frecuencia de uso** | Media-Alta (gestión continua post-regularización) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 4-5) |
| **Actor principal** | Coordinador de Santuario / Veterinario |
| **Actores secundarios** | KIZUSHI, SHUGO, HITO, NOTIFY, OMOTE, SENASA, Stud Books, FEI |

### 2.5. Resumen Visual del UC

```plantuml
@startuml UC04_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Visión General — UMA-04: Gestionar Identificadores (疾風)

actor "Coordinador" as Coord
actor "Veterinario" as Vet
actor "Propietario" as Prop

rectangle "Sistema HAYATE\n(UMA Engine)" as System {
    usecase "Vincular Nuevo\nIdentificador" as UC1
    usecase "Validar Formato\ny Unicidad" as UC2
    usecase "Verificar con\nOrganismo Externo" as UC3
    usecase "Re-verificar\nPeriódicamente" as UC4
    usecase "Actualizar Datos\nde Identificador" as UC5
    usecase "Desvincular\nIdentificador" as UC6
    usecase "Consultar Historial\nde Cambios" as UC7
    usecase "Emitir Eventos\nde Dominio" as UC8
    usecase "Sellar Cambios\ncon PQC + LTV" as UC9
    usecase "Notificar a\nOrganismos" as UC10
}

actor "KIZUSHI" as KIZUSHI
actor "SENASA" as SENASA
actor "Stud Books" as StudBook
actor "FEI" as FEI
actor "NOTIFY" as NOTIFY
actor "OMOTE" as OMOTE

Coord --> UC1 : "Vincula nuevo ID"
Vet --> UC1 : "Vincula nuevo ID"
Prop --> UC5 : "Actualiza datos"

UC1 --> UC2 : "Valida formato/unicidad"
UC2 --> UC3 : "Verifica con organismo"
UC3 --> UC8 : "Emite evento"
UC8 --> UC9 : "Sella con PQC"
UC9 --> KIZUSHI : "WORM storage"
UC3 --> SENASA : "Valida microchip"
UC3 --> StudBook : "Valida UELN"
UC3 --> FEI : "Valida registro FEI"
UC8 --> NOTIFY : "Notifica cambios"
UC8 --> OMOTE : "Actualiza perfil"

UC4 --> UC3 : "Re-verificación"
UC5 --> UC8 : "Evento actualización"
UC6 --> UC8 : "Evento desvinculación"
UC7 --> KIZUSHI : "Consulta historial"

note right of UC6
  **Desvinculación segura:**
  - No se puede desvincular
    el único ID verificado
  - Requiere justificación
  - Audit trail completo
end note

note right of UC4
  **Re-verificación periódica:**
  - Automática cada 12 meses
  - On-demand por usuario
  - Alertas si falla
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Coordinador de Santuario** | Responsable de gestionar identificadores de equinos del santuario | OAuth 2.0 + MFA | `uma:identificador:manage` |
| **Veterinario** | Profesional que valida y vincula identificadores clínicos | OAuth 2.0 + MFA + KYC | `uma:identificador:manage` + `uma:identificador:verify` |
| **Propietario Verificado** | Dueño legal del equino (puede actualizar datos propios) | OAuth 2.0 + MFA + Verificación propiedad | `uma:identificador:update` (solo sus equinos) |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **KIZUSHI** | Motor interno | Sellado de eventos con PQC + LTV, DID Resolver | Por cada cambio |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **HITO** | Motor interno | Verificación de propietario | Por actualización |
| **NOTIFY** | Motor interno | Notificaciones de cambios y re-verificaciones | Por cambio + programado |
| **OMOTE** | Motor interno | Actualización de perfil público | Por cambio |
| **SENASA** | Sistema externo | Validación/re-verificación de microchips | Por verificación |
| **Stud Books** | Sistema externo | Validación/re-verificación de UELN | Por verificación |
| **FEI** | Sistema externo | Validación de registros FEI | Por verificación |
| **UMA-05** | Motor interno | Detección de duplicados | Por vinculación |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Web (desktop/tablet) prioritario, Mobile secundario |
| **Conectividad** | Online obligatorio (validaciones externas) |
| **Ubicación** | Oficina del santuario, clínica veterinaria |
| **Horario** | 24/7 (pero con SLA de APIs externas en horario hábil) |
| **Idioma** | es-AR (primario), en-US, pt-BR (Fase 2) |
| **Volumen esperado** | ~2,000 gestiones/año en Fase 1, ~50,000 en Fase 3 |
| **Estado del equino** | Debe estar en estado `Activo` (post-regularización) |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene permisos adecuados (`uma:identificador:*`) | OPA policy evaluation |
| **PRE-03** | El actor pertenece al mismo tenant del equino | HITO + tenant validation |
| **PRE-04** | El equino existe y está en estado vital `Activo` | Database lookup + state machine |
| **PRE-05** | El equino tiene al menos un identificador verificado (para desvinculación) | Identificador validation |
| **PRE-06** | El sistema KIZUSHI está disponible | Health check |
| **PRE-07** | El organismo certificador está disponible (para verificación) | Health check + circuit breaker |
| **PRE-08** | El actor tiene consentimiento vigente para gestionar identificadores | HITO consent validation |
| **PRE-09** | No hay Legal Hold activo sobre el equino (o está resuelto) | HOUSHI validation |
| **PRE-10** | El identificador a vincular no está asociado a otro equino | Uniqueness check |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | El identificador está vinculado al equino con estado "verificado" o "pendiente" | Database check |
| **POST-02** | El historial de identificadores tiene una nueva entrada | Historial append-only |
| **POST-03** | El evento de dominio correspondiente fue emitido | Kafka topic check |
| **POST-04** | El evento fue sellado con PQC + LTV en KIZUSHI | KIZUSHI event lookup |
| **POST-05** | Se notificó a los organismos externos relevantes | NOTIFY delivery log |
| **POST-06** | Se actualizó el perfil público en OMOTE | OMOTE profile check |
| **POST-07** | La métrica correspondiente fue incrementada | Prometheus counter |
| **POST-08** | No hay duplicados de identificadores en el sistema | UMA-05 integration check |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | Ningún dato fue modificado | Transacción rollback completa |
| **FAIL-02** | Ningún evento fue emitido | No hay side effects |
| **FAIL-03** | El actor recibe error específico con código | Error response con `code`, `message`, `details` |
| **FAIL-04** | El intento fallido es logueado en KIZUSHI | Security audit trail |
| **FAIL-05** | Si es intento de desvinculación insegura, se bloquea | Safety validation |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal: Vincular Nuevo Identificador

**Descripción:** Secuencia ideal para vincular un nuevo identificador a un equino ya identificado.

**Actor Principal:** Coordinador de Santuario (autenticado con MFA)

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-10 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Selecciona equino identificado |
| 2 | — | Sistema | Valida autenticación con SHUGO |
| 3 | — | Sistema | Valida permisos `uma:identificador:manage` |
| 4 | — | Sistema | Valida que equino está en estado `Activo` |
| 5 | — | Sistema | Valida que no hay Legal Hold activo |
| 6 | Coordinador | — | Selecciona tipo de identificador (Microchip/UELN/FEI/etc.) |
| 7 | Coordinador | — | Ingresa valor del identificador |
| 8 | — | Sistema | Valida formato según tipo (ISO 11784/11785, UELN, etc.) |
| 9 | — | Sistema | Verifica unicidad global del identificador |
| 10 | — | Sistema | Verifica con organismo externo (SENASA/Stud Book/FEI) |
| 11 | Coordinador | — | Confirma vinculación |
| 12 | — | Sistema | Crea registro en `uma.identificadores` |
| 13 | — | Sistema | Crea entrada en historial de identificadores |
| 14 | — | Sistema | Emite evento `IdentificadorVinculado` |
| 15 | — | Sistema | Sella evento con PQC + LTV |
| 16 | — | Sistema | Notifica a organismo externo |
| 17 | — | Sistema | Actualiza perfil público en OMOTE |
| 18 | — | Sistema | Retorna HTTP 201 Created |
| 19 | — | Sistema | Incrementa métricas |
| 20 | — | Sistema | Loguea operación en KIZUSHI audit trail |

**Postcondiciones:** Todas las postcondiciones POST-01 a POST-08 cumplidas.

### 5.2. Flujos Alternativos

#### 5.2.1. Alternativa 1: Vinculación con Verificación Pendiente (Fallback Regulatorio)

**Condición:** El organismo externo no responde (timeout > 2000ms).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 10a.1 | — | Sistema | Organismo externo no responde |
| 10a.2 | — | Sistema | Circuit breaker se abre |
| 10a.3 | — | Sistema | Continúa con validación local de formato |
| 10a.4 | — | Sistema | Marca identificador como "pending_verification" |
| 10a.5 | — | Sistema | Programa re-verificación automática en 24h |
| 10a.6 | — | Sistema | Continúa desde paso 11 del flujo principal |

**Resultado:** Identificador vinculado con estado "pendiente de verificación".

#### 5.2.2. Alternativa 2: Re-verificación Periódica Automática

**Condición:** Job programado ejecuta re-verificación cada 12 meses.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema (Scheduler) | Job de re-verificación se ejecuta |
| 2 | — | Sistema | Selecciona identificadores con última verificación > 12 meses |
| 3 | — | Sistema | Para cada identificador, valida con organismo externo |
| 4 | — | Sistema | Si válido, actualiza `fecha_verificacion` |
| 5 | — | Sistema | Si inválido, marca como "verification_failed" |
| 6 | — | Sistema | Si organismo no responde, marca como "pending_reverification" |
| 7 | — | Sistema | Emite eventos correspondientes |
| 8 | — | Sistema | Notifica a coordinadores sobre fallos |

**Resultado:** Identificadores re-verificados o marcados para acción manual.

#### 5.2.3. Alternativa 3: Actualización de Datos de Identificador

**Condición:** El propietario solicita actualizar datos (ej: cambio de nombre en registro).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Propietario | — | Solicita actualización de datos |
| 2 | — | Sistema | Valida que el actor es propietario verificado |
| 3 | — | Sistema | Valida que los campos a actualizar son permitidos |
| 4 | — | Sistema | Crea nueva versión del identificador |
| 5 | — | Sistema | Preserva versión anterior en historial |
| 6 | — | Sistema | Emite evento `IdentificadorActualizado` |
| 7 | — | Sistema | Notifica a organismo externo si aplica |
| 8 | — | Sistema | Retorna HTTP 200 OK |

**Resultado:** Identificador actualizado con historial de versiones preservado.

#### 5.2.4. Alternativa 4: Desvinculación Segura de Identificador

**Condición:** El coordinador solicita desvincular un identificador.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Solicita desvinculación de identificador |
| 2 | — | Sistema | Valida que el equino tiene al menos otro identificador verificado |
| 3 | — | Sistema | Valida que no es el único identificador verificado |
| 4 | — | Sistema | Solicita justificación de la desvinculación |
| 5 | — | Sistema | Valida justificación (mínimo 50 caracteres) |
| 6 | — | Sistema | Marca identificador como "desvinculado" (soft delete) |
| 7 | — | Sistema | Crea entrada en historial de desvinculación |
| 8 | — | Sistema | Emite evento `IdentificadorDesvinculado` |
| 9 | — | Sistema | Notifica a organismo externo |
| 10 | — | Sistema | Retorna HTTP 200 OK |

**Resultado:** Identificador desvinculado de forma segura con audit trail completo.

#### 5.2.5. Alternativa 5: Idempotency Key (Reintento)

**Condición:** El coordinador reenvía el mismo request con el mismo `Idempotency-Key`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Reenvía request con mismo `Idempotency-Key` |
| 2 | — | Sistema | Detecta key en cache Redis (TTL 24h) |
| 3 | — | Sistema | Retorna respuesta original almacenada (HTTP 201) |
| 4 | — | Sistema | No duplica la vinculación |

**Resultado:** Misma respuesta que el request original, sin duplicación.

#### 5.2.6. Alternativa 6: Modo Dry-Run

**Condición:** El actor incluye header `X-Dry-Run: true` para validar sin persistir.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Incluye header `X-Dry-Run: true` |
| 2 | — | Sistema | Ejecuta validaciones completas (pasos 1-10) |
| 3 | — | Sistema | NO persiste datos (salta pasos 12-20) |
| 4 | — | Sistema | NO emite eventos |
| 5 | — | Sistema | Retorna HTTP 200 con resultado de validación |

**Resultado:** Validación completa sin efectos secundarios.

### 5.3. Flujos de Excepción

#### 5.3.1. Excepción 1: Actor no Autenticado

**Condición:** Request sin token JWT válido o token expirado.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | SHUGO KAGI retorna token inválido |
| 2 | — | Sistema | Retorna HTTP 401 `AUTHENTICATION_REQUIRED` |
| 3 | — | Sistema | Loguea intento fallido en KIZUSHI |

**Resultado:** Request rechazado.

#### 5.3.2. Excepción 2: Actor sin Permisos Adecuados

**Condición:** Actor autenticado pero sin permiso `uma:identificador:manage`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | SHUGO TORII retorna permisos insuficientes |
| 2 | — | Sistema | Retorna HTTP 403 `INSUFFICIENT_PERMISSIONS` |
| 3 | — | Sistema | Loguea intento en KIZUSHI audit trail |

**Resultado:** Request rechazado.

#### 5.3.3. Excepción 3: Equino No Existe o No Está en Estado Activo

**Condición:** El ID del equino no existe o está en estado diferente a `Activo`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Database lookup retorna null o estado != Activo |
| 2 | — | Sistema | Retorna HTTP 404 `EQUINO_NOT_FOUND` o 409 `INVALID_STATE` |
| 3 | — | Sistema | Loguea intento en KIZUSHI |

**Resultado:** Request rechazado.

#### 5.3.4. Excepción 4: Legal Hold Activo

**Condición:** El equino tiene Legal Hold activo sin resolver.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | HOUSHI validation retorna Legal Hold activo |
| 2 | — | Sistema | Retorna HTTP 403 `LEGAL_HOLD_ACTIVE` |
| 3 | — | Sistema | Mensaje: "Legal Hold activo. Resuelva la denuncia primero" |

**Resultado:** Request bloqueado.

#### 5.3.5. Excepción 5: Formato de Identificador Inválido

**Condición:** El identificador no cumple con el formato según su tipo.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Detecta formato inválido |
| 2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 3 | — | Sistema | Mensaje específico según tipo (ej: "Microchip debe tener 15 dígitos") |

**Resultado:** Request rechazado.

#### 5.3.6. Excepción 6: Identificador Duplicado

**Condición:** Ya existe un equino con el mismo identificador.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Detecta duplicado exacto |
| 2 | — | Sistema | Retorna HTTP 409 `DUPLICATE_RESOURCE` |
| 3 | — | Sistema | Incluye `existing_equino_id` en response |
| 4 | — | Sistema | Loguea intento de duplicado en KIZUSHI |

**Resultado:** Request rechazado.

#### 5.3.7. Excepción 7: Organismo Externo No Disponible

**Condición:** SENASA/Stud Book/FEI API timeout > 2000ms o retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | API externa timeout o error |
| 2 | — | Sistema | Circuit breaker se abre tras 5 fallos consecutivos |
| 3 | — | Sistema | Continúa con validación local |
| 4 | — | Sistema | Marca identificador como "pending_verification" |
| 5 | — | Sistema | Programa re-verificación automática |
| 6 | — | Sistema | Loguea fallo de integración en KIZUSHI |

**Resultado:** Vinculación exitosa con flag de verificación pendiente.

#### 5.3.8. Excepción 8: Desvinculación Insegura

**Condición:** Intento de desvincular el único identificador verificado.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Detecta que es el único identificador verificado |
| 2 | — | Sistema | Retorna HTTP 422 `UNSAFE_UNLINK` |
| 3 | — | Sistema | Mensaje: "No se puede desvincular el único identificador verificado" |

**Resultado:** Request rechazado por seguridad.

#### 5.3.9. Excepción 9: Justificación de Desvinculación Insuficiente

**Condición:** La justificación tiene menos de 50 caracteres.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Detecta justificación < 50 chars |
| 2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 3 | — | Sistema | Mensaje: "La justificación debe tener al menos 50 caracteres" |

**Resultado:** Request rechazado.

#### 5.3.10. Excepción 10: KIZUSHI no Disponible

**Condición:** KIZUSHI service retorna error o timeout > 1000ms.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | KIZUSHI service unavailable |
| 2 | — | Sistema | Bufferiza evento localmente (máx 1000 eventos) |
| 3 | — | Sistema | Retry con exponential backoff (3 intentos) |
| 4 | — | Sistema | Si falla tras 3 intentos, envía a Dead Letter Queue |
| 5 | — | Sistema | Alerta a SRE team |
| 6 | — | Sistema | Retorna HTTP 202 `EVENT_PENDING` |

**Resultado:** Vinculación exitosa, evento pendiente de sellado.

#### 5.3.11. Excepción 11: SHUGO IAM no Disponible

**Condición:** SHUGO KAGI o TORII retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | SHUGO service unavailable |
| 2 | — | Sistema | Retorna HTTP 503 `SERVICE_UNAVAILABLE` |
| 3 | — | Sistema | Incluye header `Retry-After: 60` |

**Resultado:** Request rechazado.

#### 5.3.12. Excepción 12: Base de Datos Falla

**Condición:** PostgreSQL retorna error o timeout.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Database error |
| 2 | — | Sistema | Rollback completo de transacción |
| 3 | — | Sistema | Retorna HTTP 500 `INTERNAL_ERROR` |
| 4 | — | Sistema | Alerta crítica a SRE team |

**Resultado:** Request fallido. No hay side effects.

#### 5.3.13. Excepción 13: Conflicto Concurrente (Race Condition)

**Condición:** Dos coordinadores intentan vincular el mismo identificador simultáneamente.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Concurrent linking conflict |
| 2 | — | Sistema | Database constraint `UNIQUE(tipo, valor)` previene duplicado |
| 3 | — | Sistema | Primer request succeeds, segundo retorna HTTP 409 |

**Resultado:** Solo una vinculación exitosa.

#### 5.3.14. Excepción 14: Payload Demasiado Grande

**Condición:** Request body > 1MB.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Payload too large |
| 2 | — | Sistema | Retorna HTTP 413 `PAYLOAD_TOO_LARGE` |

**Resultado:** Request rechazado.

#### 5.3.15. Excepción 15: Content-Type Incorrecto

**Condición:** Content-Type ≠ `application/json`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Unsupported media type |
| 2 | — | Sistema | Retorna HTTP 415 `UNSUPPORTED_MEDIA_TYPE` |

**Resultado:** Request rechazado.

#### 5.3.16. Excepción 16: Cross-Tenant Attempt

**Condición:** Actor intenta gestionar identificadores de equino de otro tenant.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | — | Sistema | Cross-tenant attempt detected |
| 2 | — | Sistema | Retorna HTTP 403 `CROSS_TENANT_FORBIDDEN` |
| 3 | — | Sistema | Alerta de seguridad a CISO |

**Resultado:** Request rechazado. Posible intento de ataque.

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Vinculación de Identificadores

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-001** | Vincular nuevo identificador | El sistema DEBE permitir vincular nuevos identificadores a un equino identificado | 🔴 MUST | BR-UMA-019 | Unit test + Integration test |
| **RF-UMA-04-002** | Tipos de identificadores soportados | El sistema DEBE soportar: Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, NombreRegistrado, Tattoo, Otro | 🔴 MUST | BR-UMA-020 | Unit test |
| **RF-UMA-04-003** | Validación de formato por tipo | El sistema DEBE validar el formato según el tipo de identificador | 🔴 MUST | BR-UMA-021 | Unit test |
| **RF-UMA-04-004** | Verificación de unicidad global | El sistema DEBE verificar que el identificador no esté asociado a otro equino | 🔴 MUST | BR-UMA-022 | Integration test |
| **RF-UMA-04-005** | Verificación con organismo externo | El sistema DEBE verificar el identificador con el organismo certificador correspondiente | 🔴 MUST | BR-UMA-023 | Integration test |
| **RF-UMA-04-006** | Estado de verificación | El sistema DEBE mantener estado de verificación: `verificado`, `pendiente`, `fallido` | 🔴 MUST | BR-UMA-024 | Unit test |
| **RF-UMA-04-007** | Múltiples identificadores por equino | El sistema DEBE permitir múltiples identificadores del mismo tipo (ej: 2 microchips) | 🟠 SHOULD | BR-UMA-025 | Integration test |
| **RF-UMA-04-008** | Identificador principal | El sistema DEBE permitir marcar un identificador como principal | 🟠 SHOULD | BR-UMA-026 | Unit test |

### 6.2. Grupo: Validación de Formatos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-009** | Formato Microchip ISO 11784/11785 | El microchip DEBE tener 15 dígitos numéricos y pasar checksum Luhn | 🔴 MUST | ISO 11784/11785 | Unit test |
| **RF-UMA-04-010** | Formato UELN | El UELN DEBE tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial) | 🔴 MUST | UELN Standard | Unit test |
| **RF-UMA-04-011** | Formato Registro SENASA | El registro SENASA DEBE tener formato `SEN-YYYY-NNNNN` | 🟠 SHOULD | SENASA Res. 211/2019 | Unit test |
| **RF-UMA-04-012** | Formato Registro FEI | El registro FEI DEBE tener formato `FEI-XXX-NNNNN` | 🟠 SHOULD | FEI Regulations | Unit test |
| **RF-UMA-04-013** | Formato Registro Stud Book | El registro Stud Book DEBE tener formato definido por el Stud Book | 🟠 SHOULD | Stud Book Standards | Unit test |
| **RF-UMA-04-014** | Formato Nombre Registrado | El nombre registrado DEBE tener 1-100 caracteres alfanuméricos | 🟡 MAY | BR-UMA-008 | Unit test |
| **RF-UMA-04-015** | Formato Tattoo | El tattoo DEBE tener formato alfanumérico definido por el organismo | 🟡 MAY | BR-UMA-027 | Unit test |

### 6.3. Grupo: Re-verificación Periódica

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-016** | Re-verificación automática cada 12 meses | El sistema DEBE re-verificar identificadores automáticamente cada 12 meses | 🔴 MUST | BR-UMA-028 | Integration test |
| **RF-UMA-04-017** | Re-verificación on-demand | El usuario DEBE poder solicitar re-verificación manual | 🟠 SHOULD | BR-UMA-029 | Integration test |
| **RF-UMA-04-018** | Alertas de re-verificación fallida | El sistema DEBE alertar si la re-verificación falla | 🟠 SHOULD | BR-UMA-030 | Integration test |
| **RF-UMA-04-019** | Historial de re-verificaciones | El sistema DEBE mantener historial de todas las re-verificaciones | 🔴 MUST | BR-UMA-031 | Integration test |

### 6.4. Grupo: Actualización de Datos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-020** | Actualizar datos de identificador | El sistema DEBE permitir actualizar campos permitidos del identificador | 🟠 SHOULD | BR-UMA-032 | Integration test |
| **RF-UMA-04-021** | Campos actualizables | Los campos actualizables SON: organismo_certificador, metadata, es_principal | 🟠 SHOULD | BR-UMA-033 | Unit test |
| **RF-UMA-04-022** | Campos NO actualizables | Los campos NO actualizables SON: tipo, valor, equino_id | 🔴 MUST | BR-UMA-034 | Unit test |
| **RF-UMA-04-023** | Historial de versiones | El sistema DEBE preservar todas las versiones anteriores | 🔴 MUST | BR-UMA-035 | Integration test |
| **RF-UMA-04-024** | Justificación de actualización | El sistema DEBE requerir justificación para actualizaciones críticas | 🟠 SHOULD | BR-UMA-036 | Unit test |

### 6.5. Grupo: Desvinculación Segura

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-025** | Desvincular identificador | El sistema DEBE permitir desvincular identificadores con restricciones | 🟠 SHOULD | BR-UMA-037 | Integration test |
| **RF-UMA-04-026** | Restricción: único identificador verificado | El sistema NO DEBE permitir desvincular el único identificador verificado | 🔴 MUST | BR-UMA-038 | Unit test |
| **RF-UMA-04-027** | Justificación obligatoria | El sistema DEBE requerir justificación de al menos 50 caracteres | 🔴 MUST | BR-UMA-039 | Unit test |
| **RF-UMA-04-028** | Soft delete | El sistema DEBE usar soft delete (no eliminación física) | 🔴 MUST | BR-UMA-040 | Integration test |
| **RF-UMA-04-029** | Historial de desvinculación | El sistema DEBE registrar la desvinculación en el historial | 🔴 MUST | BR-UMA-041 | Integration test |
| **RF-UMA-04-030** | Notificación a organismo | El sistema DEBE notificar al organismo certificador la desvinculación | 🟠 SHOULD | BR-UMA-042 | Integration test |

### 6.6. Grupo: Historial de Identificadores

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-031** | Historial inmutable | El sistema DEBE mantener historial inmutable de todos los cambios | 🔴 MUST | BR-UMA-043 | Integration test |
| **RF-UMA-04-032** | Consulta de historial | El sistema DEBE permitir consultar el historial completo | 🟠 SHOULD | BR-UMA-044 | Integration test |
| **RF-UMA-04-033** | Filtrado de historial | El sistema DEBE permitir filtrar por tipo de cambio, fecha, actor | 🟡 MAY | BR-UMA-045 | Integration test |
| **RF-UMA-04-034** | Exportación de historial | El sistema DEBE permitir exportar el historial en formato JSON/PDF | 🟡 MAY | BR-UMA-046 | Integration test |

### 6.7. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-035** | Emitir evento IdentificadorVinculado | El sistema DEBE emitir el evento `com.hayate.uma.identificador.vinculado` | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-04-036** | Emitir evento IdentificadorVerificado | El sistema DEBE emitir el evento `com.hayate.uma.identificador.verificado` | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-04-037** | Emitir evento IdentificadorActualizado | El sistema DEBE emitir el evento `com.hayate.uma.identificador.actualizado` | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-04-038** | Emitir evento IdentificadorDesvinculado | El sistema DEBE emitir el evento `com.hayate.uma.identificador.desvinculado` | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-04-039** | Publicar a topic Kafka | Los eventos DEBEN publicarse en `uma.identificadores.*` | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-04-040** | Generar idempotency key | El sistema DEBE generar `idempotency_key` único | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-04-041** | Incluir correlation_id | Los eventos DEBEN incluir `correlation_id` para tracing | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-04-042** | Emitir eventos de forma asíncrona | La emisión DEBE ser asíncrona | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-04-043** | Retry con exponential backoff | Si la publicación falla, reintentar con backoff (máx 3) | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-04-044** | Enviar a DLQ si falla | Si tras 3 reintentos falla, enviar a DLQ | 🔴 MUST | ADR-EVT-006 | Integration test |

### 6.8. Grupo: Sellado Criptográfico

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-045** | Calcular hash SHA-512 del evento | El sistema DEBE calcular hash SHA-512 | 🔴 MUST | ADR-CRYPTO-006 | Unit test |
| **RF-UMA-04-046** | Firmar con Ed25519 | El sistema DEBE firmar con Ed25519 | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-04-047** | Firmar con ML-DSA-65 | El sistema DEBE firmar con ML-DSA-65 | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-04-048** | Obtener timestamp RFC 3161 | El sistema DEBE obtener timestamp de TSA | 🔴 MUST | RFC 3161 | Integration test |
| **RF-UMA-04-049** | Crear LTV Archive | El sistema DEBE crear LTV Archive según RFC 3126 | 🔴 MUST | ADR-CRYPTO-003 | Integration test |
| **RF-UMA-04-050** | Almacenar en KIZUSHI WORM | El evento sellado DEBE almacenarse en S3 Object Lock | 🔴 MUST | ADR-CRYPTO-004 | Integration test |
| **RF-UMA-04-051** | Retornar ltv_archive_ref | La respuesta DEBE incluir referencia al LTV Archive | 🟠 SHOULD | API Contract | Integration test |

### 6.9. Grupo: Notificaciones

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-052** | Notificar vinculación a organismo | El sistema DEBE notificar al organismo certificador | 🟠 SHOULD | BR-UMA-047 | Integration test |
| **RF-UMA-04-053** | Notificar actualización a organismo | El sistema DEBE notificar cambios críticos al organismo | 🟠 SHOULD | BR-UMA-048 | Integration test |
| **RF-UMA-04-054** | Notificar desvinculación a organismo | El sistema DEBE notificar desvinculación al organismo | 🟠 SHOULD | BR-UMA-049 | Integration test |
| **RF-UMA-04-055** | Notificar al propietario | El sistema DEBE notificar al propietario los cambios | 🟡 MAY | BR-UMA-050 | Integration test |
| **RF-UMA-04-056** | Notificar al coordinador | El sistema DEBE notificar al coordinador los cambios | 🟠 SHOULD | BR-UMA-051 | Integration test |
| **RF-UMA-04-057** | Actualizar perfil público | El sistema DEBE actualizar el perfil público en OMOTE | 🟠 SHOULD | BR-UMA-052 | Integration test |

### 6.10. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-058** | Retornar HTTP 201 Created | En éxito de vinculación, retornar 201 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-059** | Retornar HTTP 200 OK | En éxito de actualización/desvinculación, retornar 200 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-060** | Incluir header Location | La respuesta DEBE incluir `Location: /v1/equinos/{id}/identificadores/{id}` | 🔴 MUST | REST standard | Integration test |
| **RF-UMA-04-061** | Retornar IdentificadorResponse completo | El body DEBE contener el identificador completo | 🔴 MUST | API Contract | Contract test |
| **RF-UMA-04-062** | Incluir firma PQC en respuesta | La respuesta DEBE incluir headers de firma PQC | 🟠 SHOULD | ADR-API-003 | Integration test |
| **RF-UMA-04-063** | Retornar 400 en error de validación | Si hay error de validación, retornar 400 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-064** | Retornar 404 si equino no existe | Si el equino no existe, retornar 404 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-065** | Retornar 409 si identificador duplicado | Si el identificador ya existe, retornar 409 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-066** | Retornar 422 si desvinculación insegura | Si la desvinculación es insegura, retornar 422 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-067** | Retornar 401 si no autenticado | Si falta token válido, retornar 401 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-068** | Retornar 403 si sin permiso | Si el actor no tiene permiso, retornar 403 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-069** | Retornar 429 si rate limit excedido | Si se excede rate limit, retornar 429 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-04-070** | Incluir request_id en toda respuesta | Toda respuesta DEBE incluir `X-Request-Id` | 🔴 MUST | Observability | Integration test |

### 6.11. Grupo: Integración con UMA-05 (Detección de Duplicados)

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-04-071** | Integración con detección de duplicados | El sistema DEBE integrar con UMA-05 para detectar duplicados fuzzy | 🟠 SHOULD | BR-UMA-053 | Integration test |
| **RF-UMA-04-072** | Alerta de duplicado probable | Si se detecta duplicado probable (0.80-0.95), flaggear para revisión | 🟠 SHOULD | BR-UMA-054 | Integration test |
| **RF-UMA-04-073** | Bloqueo de duplicado exacto | Si se detecta duplicado exacto (>0.95), bloquear vinculación | 🔴 MUST | BR-UMA-055 | Integration test |

### 6.12. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| **Vinculación de Identificadores** | 8 | 6 |
| **Validación de Formatos** | 7 | 2 |
| **Re-verificación Periódica** | 4 | 2 |
| **Actualización de Datos** | 5 | 2 |
| **Desvinculación Segura** | 6 | 4 |
| **Historial de Identificadores** | 4 | 1 |
| **Emisión de Eventos** | 10 | 7 |
| **Sellado Criptográfico** | 7 | 5 |
| **Notificaciones** | 6 | 0 |
| **Respuesta al Cliente** | 13 | 9 |
| **Integración con UMA-05** | 3 | 1 |
| **TOTAL** | **73** | **39** |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-04-001** | Latencia p50 del endpoint POST /v1/equinos/{id}/identificadores | < 200ms | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-04-002** | Latencia p95 del endpoint POST /v1/equinos/{id}/identificadores | < 500ms | APM | 🔴 MUST |
| **RNF-UMA-04-003** | Latencia p99 del endpoint POST /v1/equinos/{id}/identificadores | < 1000ms | APM | 🟠 SHOULD |
| **RNF-UMA-04-004** | Throughput mínimo sostenido | > 100 req/s | Load test (k6) | 🔴 MUST |
| **RNF-UMA-04-005** | Throughput pico soportado | > 500 req/s | Stress test | 🟠 SHOULD |
| **RNF-UMA-04-006** | Tiempo de validación de formato | < 10ms | APM | 🔴 MUST |
| **RNF-UMA-04-007** | Tiempo de verificación de unicidad | < 20ms | APM | 🔴 MUST |
| **RNF-UMA-04-008** | Tiempo de verificación con organismo externo | < 2000ms | APM | 🟠 SHOULD |
| **RNF-UMA-04-009** | Tiempo de firma PQC (Ed25519 + ML-DSA-65) | < 100ms | APM | 🔴 MUST |
| **RNF-UMA-04-010** | Tiempo de cálculo de hash SHA-512 | < 10ms | APM | 🟠 SHOULD |
| **RNF-UMA-04-011** | Tiempo de publicación a Kafka (asíncrono) | < 20ms | APM | 🟠 SHOULD |
| **RNF-UMA-04-012** | Overhead total de crypto operations | < 150ms | APM breakdown | 🔴 MUST |

### 7.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-04-013** | Disponibilidad del endpoint | 99.99% (4.3 min downtime/mes) | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-04-014** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-04-015** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-04-016** | Multi-region failover | Automático, sin intervención | Chaos testing | 🟠 SHOULD |
| **RNF-UMA-04-017** | Circuit breaker en integraciones | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-04-018** | Fallback si organismo externo cae | Validación local + flag | Integration test | 🔴 MUST |
| **RNF-UMA-04-019** | Buffer local si KIZUSHI cae | Máx 1000 eventos en buffer | Integration test | 🔴 MUST |
| **RNF-UMA-04-020** | Graceful degradation | Si feature opcional falla, UC principal sigue | Chaos testing | 🟠 SHOULD |

### 7.3. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-04-021** | Escalar horizontalmente sin downtime | 1-20 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-04-022** | Soportar 500,000 identificadores en producción (año 5) | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-04-023** | Soportar 2,000 tenants simultáneos | Multi-tenancy validation | Load test | 🟠 SHOULD |
| **RNF-UMA-04-024** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-04-025** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-04-026** | Auto-scaling basado en requests > 100/s | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 7.4. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-04-027** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-04-028** | Cifrado en reposo | AES-256-GCM (campos sensibles) | Security scan | 🔴 MUST |
| **RNF-UMA-04-029** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-04-030** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-04-031** | Validación de input contra SQL injection | 100% parameterized queries | SAST + DAST | 🔴 MUST |
| **RNF-UMA-04-032** | Validación de input contra XSS | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-04-033** | Rate limiting | 100 req/min por tenant | Load test | 🔴 MUST |
| **RNF-UMA-04-034** | Audit trail de cada operación | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-04-035** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-04-036** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-04-037** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |
| **RNF-UMA-04-038** | Prevención de mass assignment | 100% de campos protegidos | Security test | 🔴 MUST |
| **RNF-UMA-04-039** | Prevención de BOLA | 100% de recursos aislados | Security test | 🔴 MUST |
| **RNF-UMA-04-040** | Optimistic locking | 100% de actualizaciones | Integration test | 🔴 MUST |
| **RNF-UMA-04-041** | Append-only enforcement | 100% en tablas de historial | Database test | 🔴 MUST |

### 7.5. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-04-042** | Tiempo de onboarding para nuevo coordinador | < 15 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-04-043** | Task completion rate (gestión de identificadores) | > 90% | Usability test | 🔴 MUST |
| **RNF-UMA-04-044** | Time on task (vinculación) | < 2 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-04-045** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-04-046** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-04-047** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-04-048** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-04-049** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-04-050** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-04-051** | Feedback visual en cada acción | 100% | UX review | 🔴 MUST |

### 7.6. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-04-052** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-04-053** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-04-054** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-04-055** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-04-056** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-04-057** | Metrics por endpoint | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-04-058** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-04-059** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |
| **RNF-UMA-04-060** | JSDoc en código público | 100% | ESLint rule | 🟠 SHOULD |

### 7.7. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-04-061** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-04-062** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-04-063** | Ley 14.346 (Bienestar Animal) compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-04-064** | ISO 11784/11785 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-04-065** | UELN Standard compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-04-066** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-04-067** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-04-068** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-04-069** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-04-070** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-04-071** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |

### 7.8. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| **Performance** | 12 | 6 |
| **Disponibilidad y Resiliencia** | 8 | 5 |
| **Escalabilidad** | 6 | 3 |
| **Seguridad** | 15 | 12 |
| **Usabilidad y Accesibilidad** | 10 | 6 |
| **Mantenibilidad y Observabilidad** | 9 | 5 |
| **Compliance y Auditoría** | 11 | 8 |
| **TOTAL** | **71** | **45** |

---

## 8. Requisitos de Datos

### 8.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Equino** | Aggregate Root | Read (validar estado) |
| **Identificador** | Entity principal | Create, Read, Update, Soft Delete |
| **HistorialIdentificadores** | Entity de auditoría | Create (append-only) |
| **OrganismoCertificador** | Entity de referencia | Read |
| **TipoIdentificador** | Value Object | Read |
| **EstadoVerificacion** | Value Object | Read/Update |
| **FirmaHibrida** | Value Object | Create (sellado) |

### 8.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `equino_id` | UUID | Existente en estado Activo | "550e8400-..." |
| `tipo` | Enum | Microchip/UELN/RegistroSENASA/RegistroFEI/RegistroStudBook/NombreRegistrado/Tattoo/Otro | "Microchip" |
| `valor` | String | Según formato de tipo | "032123456789012" |
| `organismo_certificador` | String | Catálogo de organismos | "SENASA" |
| `fecha_vinculacion` | DateTime | No futura | "2026-12-16T14:30:00Z" |
| `actor_did` | DID | Autenticado | "did:hayate:coordinador-456" |
| `tenant_id` | UUID | Mismo tenant del equino | "tenant-123-uuid" |

### 8.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `es_principal` | Boolean | Default: false |
| `metadata` | JSONB | Datos adicionales específicos del tipo |
| `fecha_verificacion` | DateTime | Solo si verificado |
| `certificado_url` | URI | URL del certificado en S3 |
| `certificado_hash` | String | SHA-512 del certificado |
| `justificacion` | String | Obligatoria para desvinculación (mín 50 chars) |

### 8.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-04-001** | Identificador único por tipo y valor | Cada combinación (tipo, valor) debe ser única globalmente | 🔴 MUST |
| **RD-UMA-04-002** | Historial inmutable | El historial de identificadores debe ser append-only | 🔴 MUST |
| **RD-UMA-04-003** | Soft delete para desvinculación | Los identificadores desvinculados no se eliminan físicamente | 🔴 MUST |
| **RD-UMA-04-004** | Versionado de cambios | Cada cambio debe incrementar la versión del identificador | 🔴 MUST |
| **RD-UMA-04-005** | Tenant isolation | Los identificadores pertenecen a un único tenant | 🔴 MUST |
| **RD-UMA-04-006** | Timestamps consistentes | `created_at <= updated_at` | 🔴 MUST |
| **RD-UMA-04-007** | Formato de microchip | 15 dígitos numéricos con checksum Luhn | 🔴 MUST |
| **RD-UMA-04-008** | Formato de UELN | 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial) | 🔴 MUST |
| **RD-UMA-04-009** | PII encryption | Campos PII deben estar cifrados | 🔴 MUST |
| **RD-UMA-04-010** | Hash integrity | Cada certificado debe tener hash SHA-512 | 🔴 MUST |
| **RD-UMA-04-011** | PQC signature en eventos | Eventos críticos deben tener firma PQC | 🔴 MUST |
| **RD-UMA-04-012** | Justificación de desvinculación | Mínimo 50 caracteres para desvinculación | 🔴 MUST |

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
| **FEI** | Validación de registro FEI | REST | 2000ms | Local validation + flag |
| **KIZUSHI** | Sellado de eventos | gRPC | 1000ms | Buffer + retry |
| **NOTIFY** | Notificaciones | Event | Async | Best effort |
| **OMOTE** | Actualización de perfil público | REST | 1000ms | Skip si falla |
| **UMA-05** | Detección de duplicados | Event | Async | Local check |

### 9.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Vincular Identificador** | POST | `/v1/equinos/{id}/identificadores` | OpenAPI 3.0 |
| **Listar Identificadores** | GET | `/v1/equinos/{id}/identificadores` | OpenAPI 3.0 |
| **Consultar Identificador** | GET | `/v1/equinos/{id}/identificadores/{id}` | OpenAPI 3.0 |
| **Actualizar Identificador** | PATCH | `/v1/equinos/{id}/identificadores/{id}` | OpenAPI 3.0 |
| **Desvincular Identificador** | DELETE | `/v1/equinos/{id}/identificadores/{id}` | OpenAPI 3.0 |
| **Re-verificar Identificador** | POST | `/v1/equinos/{id}/identificadores/{id}/reverify` | OpenAPI 3.0 |
| **Consultar Historial** | GET | `/v1/equinos/{id}/identificadores/historial` | OpenAPI 3.0 |

### 9.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **IdentificadorVinculado** | `uma.identificadores.vinculados` | KIZUSHI, NOTIFY, OMOTE, UMA-05 |
| **IdentificadorVerificado** | `uma.identificadores.verificados` | KIZUSHI, NOTIFY |
| **IdentificadorActualizado** | `uma.identificadores.actualizados` | KIZUSHI, NOTIFY, OMOTE |
| **IdentificadorDesvinculado** | `uma.identificadores.desvinculados` | KIZUSHI, NOTIFY, OMOTE |
| **IdentificadorReVerificado** | `uma.identificadores.reverificados` | KIZUSHI, NOTIFY |

### 9.4. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-04-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests | 🔴 MUST |
| **RI-UMA-04-002** | Circuit breaker en todas las integraciones | Todas las APIs externas DEBEN tener circuit breaker | 🔴 MUST |
| **RI-UMA-04-003** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar con backoff | 🔴 MUST |
| **RI-UMA-04-004** | Timeouts configurables | Todos los timeouts DEBEN ser configurables por entorno | 🟠 SHOULD |
| **RI-UMA-04-005** | Correlation ID propagation | El correlation_id DEBE propagarse en todas las llamadas | 🔴 MUST |
| **RI-UMA-04-006** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-04-007** | API versioning | Todas las APIs DEBEN soportar versionado `/v1/`, `/v2/` | 🔴 MUST |
| **RI-UMA-04-008** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-04-009** | Bulkhead pattern | Cada integración DEBE tener pool de conexión aislado | 🟠 SHOULD |
| **RI-UMA-04-010** | Graceful degradation | Si integración opcional falla, UC continúa | 🟠 SHOULD |
| **RI-UMA-04-011** | Notificación a organismo externo | Si hay cambio, DEBE notificarse al organismo | 🟠 SHOULD |
| **RI-UMA-04-012** | Integración con UMA-05 | DEBE detectar duplicados fuzzy | 🟠 SHOULD |
| **RI-UMA-04-013** | Re-verificación programada | DEBE ejecutar job cada 12 meses | 🔴 MUST |

---

## 10. Requisitos de UI/UX

### 10.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Lista de Identificadores** | Listado de identificadores del equino | Table, filters, search, actions |
| **Formulario de Vinculación** | Formulario para vincular nuevo identificador | Form inputs, validation, organism selector |
| **Detalle de Identificador** | Información completa del identificador | Detail card, history, actions |
| **Formulario de Actualización** | Formulario para actualizar datos | Form inputs, justification field |
| **Formulario de Desvinculación** | Formulario para desvincular con justificación | Justification textarea, confirmation |
| **Historial de Cambios** | Timeline de todos los cambios | Timeline component, filters |
| **Re-verificación Manual** | Botón para solicitar re-verificación | Button, status indicator |

### 10.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-04-001** | Lista paginada de identificadores | La lista DEBE ser paginada (20 items por página) | 🔴 MUST |
| **RUI-UMA-04-002** | Filtros por tipo y estado | La lista DEBE permitir filtrar por tipo y estado de verificación | 🟠 SHOULD |
| **RUI-UMA-04-003** | Búsqueda por valor | La lista DEBE permitir buscar por valor del identificador | 🟠 SHOULD |
| **RUI-UMA-04-004** | Indicador visual de estado | Cada identificador DEBE mostrar estado (verificado/pendiente/fallido) | 🔴 MUST |
| **RUI-UMA-04-005** | Validación en tiempo real | Los campos DEBEN validarse on-blur | 🔴 MUST |
| **RUI-UMA-04-006** | Inline error messages | Los errores DEBEN mostrarse junto al campo | 🔴 MUST |
| **RUI-UMA-04-007** | Loading states | Cada acción DEBE tener feedback visual | 🔴 MUST |
| **RUI-UMA-04-008** | Skeleton screens | Durante carga, DEBEN mostrarse skeletons | 🟠 SHOULD |
| **RUI-UMA-04-009** | Confirmación para desvinculación | La desvinculación DEBE requerir confirmación explícita | 🔴 MUST |
| **RUI-UMA-04-010** | Justificación visual | El campo de justificación DEBE mostrar contador de caracteres | 🟠 SHOULD |
| **RUI-UMA-04-011** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-04-012** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-04-013** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-04-014** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-04-015** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-04-016** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-04-017** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-04-018** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-04-019** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |
| **RUI-UMA-04-020** | Export history | Botón para exportar historial en JSON/PDF | 🟡 MAY |

---

## 11. Requisitos de Seguridad

### 11.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de identidad del actor | MFA + hardware token + device cert | 🔴 |
| **Tampering** | Alteración de historial de identificadores | Append-only tables + PQC signatures | 🔴 |
| **Repudiation** | Actor niega haber vinculado/desvinculado | PQC signature + LTV + KIZUSHI WORM | 🔴 |
| **Information Disclosure** | Fuga de datos de identificadores | Encryption + access control + audit | 🔴 |
| **Denial of Service** | Ataques de fuerza bruta al endpoint | Rate limiting + WAF + circuit breaker | 🟠 |
| **Elevation of Privilege** | Actor sin permiso gestiona identificadores | RBAC + ABAC + ReBAC + OPA | 🔴 |
| **Mass Assignment** | Inyección de campos no permitidos | DTOs estrictos + @JsonIgnore | 🔴 |
| **BOLA** | Acceso a identificadores de otro tenant | RLS + tenant validation | 🔴 |
| **Race Condition** | Vinculación concurrente del mismo identificador | Optimistic locking + unique constraint | 🔴 |
| **Insecure Deserialization** | Deserialización de datos maliciosos | Input validation + sanitization | 🟠 |

### 11.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-04-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-04-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-04-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-04-004** | RBAC check | Verificar permiso `uma:identificador:*` | 🔴 MUST |
| **RS-UMA-04-005** | ABAC check | Verificar tenant isolation | 🔴 MUST |
| **RS-UMA-04-006** | ReBAC check | Verificar relación actor-equino | 🟠 SHOULD |
| **RS-UMA-04-007** | SoD check | Verificar no conflicto de deberes | 🟠 SHOULD |
| **RS-UMA-04-008** | Input sanitization | Sanitizar todos los inputs contra XSS/SQLi | 🔴 MUST |
| **RS-UMA-04-009** | Rate limiting | 100 req/min por tenant | 🔴 MUST |
| **RS-UMA-04-010** | Request signing | Verificar firma del request (si aplica) | 🟠 SHOULD |
| **RS-UMA-04-011** | Response signing | Firmar respuesta con PQC | 🟠 SHOULD |
| **RS-UMA-04-012** | Audit logging | Loguear cada request en KIZUSHI | 🔴 MUST |
| **RS-UMA-04-013** | Anomaly detection | Detectar patrones sospechosos | 🟠 SHOULD |
| **RS-UMA-04-014** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-04-015** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-04-016** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-04-017** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-04-018** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-04-019** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-04-020** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |
| **RS-UMA-04-021** | Mass assignment prevention | DTOs estrictos + @JsonIgnore | 🔴 MUST |
| **RS-UMA-04-022** | BOLA prevention | RLS + tenant validation | 🔴 MUST |
| **RS-UMA-04-023** | Optimistic locking | Campo `version` en identificador | 🔴 MUST |
| **RS-UMA-04-024** | Append-only enforcement | Triggers en tablas de historial | 🔴 MUST |

---

## 12. Requisitos de Privacidad

### 12.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **Valor del identificador** | 🟠 Restringido | Consentimiento | Permanente |
| **Organismo certificador** | 🟢 Público | Consentimiento | Permanente |
| **Fecha de vinculación** | 🟢 Público | Consentimiento | Permanente |
| **Actor DID** | 🟡 Confidencial | Consentimiento | Duración relación + 7 años |
| **Metadata del identificador** | 🟠 Restringido | Consentimiento | Según tipo |
| **Certificado URL** | 🟠 Restringido | Consentimiento | Permanente |
| **Justificación de desvinculación** | 🔴 Crítico | Legal | Permanente |
| **Historial de cambios** | 🟡 Confidencial | Consentimiento | Permanente |

### 12.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-04-001** | Consentimiento granular | El actor DEBE tener consentimiento explícito | 🔴 MUST |
| **RP-UMA-04-002** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-04-003** | Purpose limitation | Datos solo para fines declarados | 🔴 MUST |
| **RP-UMA-04-004** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-04-005** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-04-006** | Right to be forgotten support | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-04-007** | Right to access support | Soportar DSAR | 🔴 MUST |
| **RP-UMA-04-008** | Right to portability support | Soportar exportación JSON/PDF | 🟠 SHOULD |
| **RP-UMA-04-009** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-04-010** | Privacy impact assessment | DPIA completado para este UC | 🔴 MUST |
| **RP-UMA-04-011** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-04-012** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-04-013** | Publication Firewall | Sanitizar PII en perfiles públicos | 🔴 MUST |
| **RP-UMA-04-014** | Privacy by default | Visibilidad default = Privado | 🔴 MUST |
| **RP-UMA-04-015** | Justificación de desvinculación | La justificación debe protegerse especialmente | 🔴 MUST |

---

## 13. Requisitos de Compliance

### 13.1. Matriz de Compliance

| Regulación | Artículo | Requisito | Implementación | Verificación |
|------------|----------|-----------|----------------|--------------|
| **GDPR** | Art. 5 | Principios de tratamiento | Data minimization, purpose limitation | DPO audit |
| **GDPR** | Art. 6 | Base legal | Consentimiento + contrato | Legal review |
| **GDPR** | Art. 25 | Privacy by Design | Encryption, access control | Security audit |
| **GDPR** | Art. 30 | ROPA | Registro en ROPA | DPO audit |
| **GDPR** | Art. 32 | Seguridad | AES-256-GCM, TLS 1.3 | Pen test |
| **Ley 25.326** | Art. 5 | Principios | Equivalentes GDPR | Legal audit AR |
| **Ley 25.326** | Art. 14 | Derechos ARCO | DSAR implementation | DPO audit |
| **Ley 14.346** | Art. 3 | Identificación obligatoria | Gestión de identificadores | SENASA integration |
| **ISO 11784/11785** | — | Microchips | Formato y validación | ISO compliance |
| **UELN** | — | Número de vida universal | Formato y validación | UELN compliance |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **W3C DID** | Core 1.0 | Identidad descentralizada | DID management | W3C compliance |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **RFC 3161** | — | Timestamp | TSA integration | Crypto audit |

### 13.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-04-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-04-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-04-003** | Ley 14.346 compliance | Cumplir bienestar animal | 🔴 MUST |
| **RC-UMA-04-004** | ISO 11784/11785 compliance | Cumplir estándar de microchips | 🔴 MUST |
| **RC-UMA-04-005** | UELN compliance | Cumplir estándar UELN | 🔴 MUST |
| **RC-UMA-04-006** | W3C DID compliance | DID gestionado según W3C standard | 🔴 MUST |
| **RC-UMA-04-007** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-04-008** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-04-009** | RFC 3161 timestamp compliance | Timestamp de TSA confiable | 🔴 MUST |
| **RC-UMA-04-010** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-04-011** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-04-012** | DPIA completed | DPIA aprobado por DPO | 🔴 MUST |
| **RC-UMA-04-013** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-04-014** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-04-015** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-04-016** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |
| **RC-UMA-04-017** | Consent tracking | 100% granular | 🔴 MUST |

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
| **CON-11** | APIs externas de organismos con SLA variable | Riesgo de disponibilidad |
| **CON-12** | Append-only tables no permiten corrección de errores | Requiere proceso formal de enmienda |

### 14.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | SENASA API está disponible y estable | Reunión inicial + PoC | Integración manual costosa |
| **ASM-02** | Stud Book API está disponible y estable | Reunión inicial + PoC | Integración manual costosa |
| **ASM-03** | FEI API está disponible y estable | Reunión inicial + PoC | Integración manual costosa |
| **ASM-04** | Los propietarios aceptarán gestionar identificadores | User research | Adopción baja |
| **ASM-05** | PQC libraries (liboqs) son estables | PoC + audit | Fallback a classical crypto |
| **ASM-06** | El equipo tiene expertise en DDD y Event Sourcing | Hiring + training | Rediseño |
| **ASM-07** | Los reguladores aceptarán evidencia digital | Legal review | Rediseño de compliance |
| **ASM-08** | La infraestructura AWS soporta multi-region | PoC | Single-region fallback |
| **ASM-09** | KIZUSHI soporta alta carga de sellado | Load testing | Buffer + DLQ |
| **ASM-10** | Los organismos externos aceptarán notificaciones automatizadas | Partnership agreements | Proceso manual |

---

## 15. Dependencias

### 15.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **NOTIFY (notificaciones)** | Async | 🟢 No | Best effort |
| **OMOTE (perfil público)** | Publicación | 🟢 No | Skip si falla |
| **UMA-05 (detección de duplicados)** | Detección | 🟠 Parcial | Local check |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |
| **S3 WORM** | Storage | 🔴 Sí | Ninguno |

### 15.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **SENASA API** | Validación de microchip | 🔴 Crítica | Local validation + flag |
| **Stud Book API** | Validación de UELN | 🟠 Alta | Local validation + flag |
| **FEI API** | Validación de registro FEI | 🟡 Media | Local validation + flag |
| **TSA Provider** | Timestamp | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | Key management | 🔴 Crítica | On-prem HSM |

### 15.3. Dependencias de UCs Anteriores

| UC | Dependencia | Tipo |
|----|-------------|------|
| **UMA-01** | Modelo de equino identificado | 🟠 Alta |
| **UMA-02** | Equino NN debe existir para regularizar | 🔴 Crítica |
| **UMA-03** | Equino debe estar regularizado (estado Activo) | 🔴 Crítica |
| **UMA-05** | Detección de duplicados | 🟠 Alta |
| **UMA-11** | Genealogía vía UELN | 🟡 Media |
| **UMA-17** | Pasaporte de Vida requiere identificadores verificados | 🟠 Alta |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | Un coordinador autenticado puede vincular un nuevo identificador a un equino identificado | E2E test |
| **AC-02** | El sistema valida el formato del identificador según su tipo | Integration test |
| **AC-03** | El sistema verifica la unicidad global del identificador | Integration test |
| **AC-04** | El sistema verifica el identificador con el organismo externo | Integration test |
| **AC-05** | El sistema emite evento IdentificadorVinculado sellado con PQC | Integration test |
| **AC-06** | El sistema permite re-verificación on-demand y automática | Integration test |
| **AC-07** | El sistema permite actualizar datos permitidos del identificador | Integration test |
| **AC-08** | El sistema previene desvinculación insegura | Integration test |
| **AC-09** | El sistema mantiene historial inmutable de cambios | Integration test |
| **AC-10** | El sistema retorna HTTP 201/200/400/403/404/409/422 según corresponda | Integration test |
| **AC-11** | El sistema soporta idempotency (mismo key = misma respuesta) | Integration test |
| **AC-12** | El sistema soporta dry-run mode | Integration test |
| **AC-13** | El sistema notifica a organismo externo tras vinculación | Integration test |
| **AC-14** | El sistema actualiza perfil público en OMOTE | Integration test |

### 16.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 < 500ms bajo carga normal | Load test |
| **AC-NF-02** | Throughput > 100 req/s sostenido | Stress test |
| **AC-NF-03** | Disponibilidad > 99.99% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 90% | Usability test |
| **AC-NF-08** | NPS > 50 en beta testing | Survey |
| **AC-NF-09** | 100% de eventos sellados con PQC + LTV | Crypto audit |
| **AC-NF-10** | 100% de historial inmutable | Database audit |
| **AC-NF-11** | 100% de notificaciones a organismos | Integration test |
| **AC-NF-12** | 100% de re-verificaciones programadas | Scheduler test |

### 16.3. Definition of Done (DoD) del UC

Un UC UMA-04 está "Done" cuando:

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
- [ ] Legal audit aprobado (compliance regulatorio)
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Traceability matrix actualizada
- [ ] BDD scenarios aprobados por Product Owner
- [ ] UAT con 10 santuarios beta completado
- [ ] Deploy a producción con monitoring activo
- [ ] Runbook de operación documentado
- [ ] Post-mortem process listo
- [ ] Integración con SENASA validada
- [ ] Integración con Stud Books validada
- [ ] Integración con FEI validada
- [ ] Integración con UMA-05 validada
- [ ] Re-verificación automática configurada

---

## 17. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Creación de equino | Es UC separado | UMA-01, UMA-02 |
| Regularización de NN | Es UC separado | UMA-03 |
| Detección de duplicados | Es UC separado | UMA-05 |
| Genealogía avanzada | Es UC separado | UMA-11 |
| Pasaporte de Vida | Es UC separado | UMA-17 |
| Transiciones de estado vital | Es UC separado | UMA-18 |
| Legal Hold management | Es UC separado | UMA-20 |
| Notificaciones | Otro motor | NOTIFY |
| Portal público | Otro motor | OMOTE |
| Gestión de denuncias | Otro motor | HOUSHI |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-002: Gestión completa de identificadores equinos |
| **Stakeholder need** | SN-004: Coordinadores necesitan gestionar identificadores post-regularización |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rules** | BR-UMA-019 a BR-UMA-055 |
| **UC ID** | UMA-04 (en `04_Master_UC_Registry.md`) |

### 18.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos/{id}/identificadores` (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `IdentificadorVinculado`, `IdentificadorVerificado`, etc. (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Identificador`, `HistorialIdentificadores` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-04-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; Ley 14.346; ISO 11784/11785; UELN |
| **ADRs** | ADR-UMA-04-001 a ADR-UMA-04-010 |
| **Riesgos** | RISK-TECH-004, RISK-SEC-004, RISK-DEP-003 |

### 18.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| **RF-001** | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado | Identificador | UMA-04-T-I-01 | — |
| **RF-009** | POST /v1/equinos/{id}/identificadores | — | Identificador | UMA-04-T-U-01 | ISO 11784/11785 |
| **RF-010** | POST /v1/equinos/{id}/identificadores | — | Identificador | UMA-04-T-U-02 | UELN Standard |
| **RF-016** | POST /v1/equinos/{id}/identificadores/{id}/reverify | IdentificadorReVerificado | Identificador | UMA-04-T-I-02 | — |
| **RF-025** | DELETE /v1/equinos/{id}/identificadores/{id} | IdentificadorDesvinculado | Identificador | UMA-04-T-I-03 | — |
| **RF-035** | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado | — | UMA-04-T-I-04 | — |
| **RF-045** | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado | FirmaHibrida | UMA-04-T-I-05 | NIST FIPS 204 |
| **RNF-001** | POST /v1/equinos/{id}/identificadores | — | — | UMA-04-T-P-01 | SLA |
| **RNF-027** | POST /v1/equinos/{id}/identificadores | — | — | UMA-04-T-S-01 | SOC 2 |

---

## 19. ADRs del UC

### 19.1. ADR-UMA-04-001: CRUD Completo sobre Identificadores con Restricciones

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores requieren gestión completa (vincular, verificar, actualizar, desvincular) pero con restricciones estrictas para mantener integridad.
- **Decisión:** Implementar CRUD completo con restricciones: no desvincular único ID verificado, justificación obligatoria para desvinculación, soft delete en lugar de hard delete.
- **Consecuencias:**
  - ✅ Flexibilidad de gestión post-regularización
  - ✅ Integridad de datos mantenida
  - ✅ Audit trail completo
  - ⚠️ Complejidad de validaciones de seguridad
  - ⚠️ Requiere justificación para operaciones críticas
  - ⚠️ Necesita proceso formal de enmienda para correcciones

### 19.2. ADR-UMA-04-002: Validación de Formato Específica por Tipo

- **Estado**: ✅ Accepted
- **Contexto:** Cada tipo de identificador tiene un formato específico (ISO 11784/11785 para microchip, UELN standard, etc.).
- **Decisión:** Implementar validadores específicos por tipo con Strategy Pattern.
- **Consecuencias:**
  - ✅ Validación precisa por tipo
  - ✅ Fácil extensión a nuevos tipos
  - ✅ Compliance con estándares internacionales
  - ⚠️ Más código que mantener
  - ⚠️ Requiere actualización cuando cambian estándares
  - ⚠️ Necesita tests exhaustivos por tipo

### 19.3. ADR-UMA-04-003: Re-verificación Periódica Automática

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores deben re-verificarse periódicamente para mantener su validez.
- **Decisión:** Implementar job programado cada 12 meses + re-verificación on-demand.
- **Consecuencias:**
  - ✅ Identificadores siempre actualizados
  - ✅ Detección temprana de problemas
  - ✅ Compliance regulatorio
  - ⚠️ Carga adicional en APIs externas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Necesita alertas para fallos de re-verificación

### 19.4. ADR-UMA-04-004: Historial Inmutable de Identificadores

- **Estado**: ✅ Accepted
- **Contexto:** Todos los cambios de identificadores deben ser trazables e inmutables para compliance.
- **Decisión:** Implementar tabla `historial_identificadores` append-only con triggers de prevención.
- **Consecuencias:**
  - ✅ Audit trail completo e inmutable
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Trazabilidad legal
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 19.5. ADR-UMA-04-005: Desvinculación Segura con Justificación

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación de identificadores es una operación crítica que puede afectar la identidad del equino.
- **Decisión:** Requerir justificación mínima de 50 caracteres, validar que no es el único ID verificado, usar soft delete.
- **Consecuencias:**
  - ✅ Prevención de desvinculaciones accidentales
  - ✅ Audit trail de justificaciones
  - ✅ Integridad de identidad mantenida
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere validación compleja
  - ⚠️ Necesita proceso de apelación

### 19.6. ADR-UMA-04-006: Fallback Graceful para Organismos Externos

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Books y FEI pueden fallar o tener latencia alta.
- **Decisión:** Implementar fallback graceful: si la API falla, continuar con validación local + flag para verificación posterior.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Vinculación no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Posible vinculación sin verificación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 19.7. ADR-UMA-04-007: Optimistic Locking para Prevención de Race Conditions

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en `identificadores`.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 19.8. ADR-UMA-04-008: Integración con UMA-05 para Detección de Duplicados

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación de nuevos identificadores debe verificar que no existan duplicados fuzzy.
- **Decisión:** Integrar con UMA-05 para detectar duplicados exactos y probables.
- **Consecuencias:**
  - ✅ Prevención de duplicados de identidad
  - ✅ Integridad de datos mejorada
  - ✅ Compliance regulatorio
  - ⚠️ Dependencia de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 19.9. ADR-UMA-04-009: Notificación Automática a Organismos Externos

- **Estado**: ✅ Accepted
- **Contexto:** Los cambios en identificadores deben notificarse a los organismos certificadores.
- **Decisión:** Notificar automáticamente a SENASA, Stud Books y FEI según el tipo de identificador, con retry y DLQ si fallan.
- **Consecuencias:**
  - ✅ Registros oficiales actualizados
  - ✅ Compliance regulatorio
  - ✅ Trazabilidad completa
  - ⚠️ Dependencia de APIs externas
  - ⚠️ Posibles delays si APIs están lentas
  - ⚠️ Requiere circuit breakers y fallbacks

### 19.10. ADR-UMA-04-010: Mass Assignment Prevention con DTOs Estrictos

- **Estado**: ✅ Accepted
- **Contexto:** La actualización de identificadores debe prevenir inyección de campos no permitidos.
- **Decisión:** Implementar DTOs estrictos con `@JsonIgnore` en campos sensibles y validación de whitelist.
- **Consecuencias:**
  - ✅ Prevención de mass assignment attacks
  - ✅ Seguridad de datos mejorada
  - ✅ Compliance con OWASP API Security Top 10
  - ⚠️ Requiere mantenimiento de DTOs
  - ⚠️ Posible fricción si se necesitan nuevos campos
  - ⚠️ Necesita documentación clara de campos permitidos

---

## 20. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA04-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-UMA04-002** | Stud Book API no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-UMA04-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-UMA04-004** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-UMA04-005** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-UMA04-006** | Organismo externo no disponible | 3 | 4 | 12 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-UMA04-007** | Detección de duplicados falsa positiva | 3 | 3 | 9 | Threshold configurable + manual review | ML Engineer |
| **RISK-UMA04-008** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-UMA04-009** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-UMA04-010** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |
| **RISK-UMA04-011** | Race condition en vinculación concurrente | 2 | 4 | 8 | Optimistic locking + unique constraints | Architect |
| **RISK-UMA04-012** | Mass assignment vulnerability | 2 | 5 | 10 | DTOs estrictos + SAST scanning | Security Lead |

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (CRUD + validación)** | L (Large) | 73 RFs, múltiples integraciones |
| **Domain Model (Identificador + Historial)** | M (Medium) | Entidades y VOs ya definidos |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM |
| **Frontend (lista + formularios)** | L (Large) | UI compleja con validaciones |
| **Testing (unit + integration + E2E)** | L (Large) | 73 RFs + 71 RNFs |
| **Security (authz, append-only, optimistic locking)** | M (Medium) | Reutiliza patrones de UC03 |
| **Privacy (PII encryption, publication firewall)** | M (Medium) | Reutiliza HITO |
| **Integration (SENASA, Stud Book, FEI, UMA-05)** | L (Large) | 4 integraciones externas |
| **Documentation** | S (Small) | Plantillas existentes |
| **TOTAL** | **XXL (Extra Extra Large)** | Sprint 4-5 (8 semanas) |

### 21.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 65 | 13 stories de 5 pts promedio |
| Frontend | 45 | 9 stories |
| Integration | 50 | 10 stories (SENASA, Stud Book, FEI, UMA-05) |
| Testing | 45 | 9 stories |
| Security/Privacy | 25 | 5 stories |
| Documentation | 10 | 2 stories |
| **TOTAL** | **240** | ~12 sprints con equipo de 6 devs |

### 21.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + unit tests |
| **Sprint 2** | 2 semanas | Backend completo + integration tests |
| **Sprint 3** | 2 semanas | Frontend (lista + formularios) + E2E tests |
| **Sprint 4** | 2 semanas | Integrations (SENASA, Stud Book, FEI, UMA-05) |
| **Sprint 5** | 2 semanas | Security, privacy, performance, UAT |
| **TOTAL** | **10 semanas** | UC listo para producción |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (creación con IDs) |
| `01_Requirements_Specification.md` (UMA-02) | UC precedente (creación sin IDs) |
| `01_Requirements_Specification.md` (UMA-03) | UC precedente (regularización con IDs) |
| `01_EPIC_Domain_Model.md` | Entidades usadas |
| `02_Equine_Lifecycle_State_Model.md` | Estado Activo requerido |
| `03_Business_Rules_Catalog.md` | Reglas aplicadas (BR-UMA-019 a BR-055) |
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
| `09_Cryptographic_Standards.md` | PQC, LTV |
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
| **W3C DID Core** | https://www.w3.org/TR/did-core/ | Gestión de DID |
| **ISO 11784/11785** | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | https://www.waho.org/ | Número de vida universal |
| **NIST PQC** | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **GDPR** | https://gdpr.eu/ | Protección de datos |
| **Ley 14.346** | http://www.sai.gob.ar/ | Bienestar animal Argentina |
| **Ley 25.326** | http://www.sai.gob.ar/ | Protección de datos |
| **SENASA Res. 211/2019** | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | https://inside.fei.org/ | Competiciones ecuestres |
| **WCAG 2.1** | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-04 con 73 RFs, 71 RNFs, 12 RDs, 13 RIs, 20 RUIs, 24 RSs, 15 RPs, 17 RCs, pre/postcondiciones, actores, 6 flujos alternativos, 16 flujos de excepción, trazabilidad, 10 ADRs, 12 riesgos, estimación de esfuerzo y referencias cruzadas |

---

## 24. Anexos

- **Anexo A:** JSON Schema del Request (VincularIdentificadorRequest)
- **Anexo B:** JSON Schema del Response (IdentificadorResponse)
- **Anexo C:** JSON Schemas de Eventos de Dominio
- **Anexo D:** OPA/Rego Policy (uma:identificador:*)
- **Anexo E:** Wireframes de UI (lista, formularios, historial)
- **Anexo F:** Matriz de Trazabilidad completa del UC
- **Anexo G:** Glosario de términos específicos del UC
- **Anexo H:** Referencias a estándares ISO/IEC aplicables
- **Anexo I:** SENASA Integration Contract
- **Anexo J:** Stud Book Integration Contract
- **Anexo K:** FEI Integration Contract
- **Anexo L:** UMA-05 Integration Contract
- **Anexo M:** Formato de Microchip ISO 11784/11785
- **Anexo N:** Formato UELN Standard
- **Anexo O:** Algoritmo de Checksum Luhn
- **Anexo P:** Política de Re-verificación Periódica
- **Anexo Q:** Política de Desvinculación Segura
- **Anexo R:** Append-Only Table Design Guide

---

<div align="center">
<i>馬 — "Caballo" — La gestión completa de identificadores como pilar de la identidad digital equina en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-04. Acceso obligatorio para Product Owners, Tech Leads, QA Leads, Legal Counsel y auditores.</i>
</div>