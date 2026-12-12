# 01_Requirements_Specification — Especificación de Requisitos del Caso de Uso UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Tech Leads, QA Leads, Security Engineers, DPO y auditores de calidad  
> **Estándar de Referencia:** IEEE 830 / ISO/IEC/IEEE 29148 (Software Requirements Specification)  

---

## 📋 Tabla de Contenidos

- [1. Introducción](#1-introducción)
- [2. Visión General del Caso de Uso](#2-visión-general-del-caso-de-uso)
- [3. Actores y Contexto](#3-actores-y-contexto)
- [4. Precondiciones y Postcondiciones](#4-precondiciones-y-postcondiciones)
- [5. Flujos del Caso de Uso](#5-flujos-del-caso-de-uso)
  - [5.1. Flujo Principal](#51-flujo-principal-main-success-scenario)
  - [5.2. Flujos Alternativos](#52-flujos-alternativos)
  - [5.3. Flujos de Excepción](#53-flujos-de-excepción)
  - [5.4. Diagrama de Actividad de Referencia](#54-diagrama-de-actividad-de-referencia)
  - [5.5. Matriz de Cobertura de Flujos](#55-matriz-de-cobertura-de-flujos)
  - [5.6. Trazabilidad de Flujos a Requisitos](#56-trazabilidad-de-flujos-a-requisitos)
- [5. Requisitos Funcionales (RF)](#5-requisitos-funcionales-rf)
- [6. Requisitos No Funcionales (RNF)](#6-requisitos-no-funcionales-rnf)
- [7. Requisitos de Datos](#7-requisitos-de-datos)
- [8. Requisitos de Integración](#8-requisitos-de-integración)
- [9. Requisitos de UI/UX](#9-requisitos-de-uiux)
- [10. Requisitos de Seguridad](#10-requisitos-de-seguridad)
- [11. Requisitos de Privacidad](#11-requisitos-de-privacidad)
- [12. Requisitos de Compliance](#12-requisitos-de-compliance)
- [13. Restricciones y Supuestos](#13-restricciones-y-supuestos)
- [14. Dependencias](#14-dependencias)
- [15. Criterios de Aceptación (Alto Nivel)](#15-criterios-de-aceptación-alto-nivel)
- [16. Out of Scope](#16-out-of-scope)
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs del UC](#18-adrs-del-uc)
- [19. Riesgos Específicos del UC](#19-riesgos-específicos-del-uc)
- [20. Estimación de Esfuerzo](#20-estimación-de-esfuerzo)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción

### 1.1. Propósito del Documento

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-01: Registrar Equino Identificado**. Es el contrato formal entre negocio, desarrollo, QA, seguridad y compliance para la implementación de este UC, que constituye el punto de entrada fundacional del motor UMA y, por extensión, de todo el ecosistema HAYATE.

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
| **Legal Counsel** | Validar compliance regulatorio |
| **SRE** | Validar NFRs de disponibilidad y performance |
| **UX Designer** | Validar requisitos de interfaz |
| **Auditores** | Verificar trazabilidad y cumplimiento |

### 1.4. Convenciones del Documento

| Convención | Significado |
|------------|-------------|
| **RF-UMA-01-XXX** | Requisito Funcional del UC UMA-01 |
| **RNF-UMA-01-XXX** | Requisito No Funcional del UC UMA-01 |
| **RD-UMA-01-XXX** | Requisito de Datos del UC UMA-01 |
| **RI-UMA-01-XXX** | Requisito de Integración del UC UMA-01 |
| **RUI-UMA-01-XXX** | Requisito de UI/UX del UC UMA-01 |
| **RS-UMA-01-XXX** | Requisito de Seguridad del UC UMA-01 |
| **RP-UMA-01-XXX** | Requisito de Privacidad del UC UMA-01 |
| **RC-UMA-01-XXX** | Requisito de Compliance del UC UMA-01 |
| **🔴 / 🟠 / 🟡 / 🟢** | Prioridad: Crítica / Alta / Media / Baja |
| **MUST / SHOULD / MAY** | Obligatoriedad (RFC 2119) |

### 1.5. Definiciones y Acrónimos

| Término | Definición |
|---------|-----------|
| **UC** | Use Case (Caso de Uso) |
| **RF / RNF** | Requisito Funcional / No Funcional |
| **DID** | Decentralized Identifier (W3C) |
| **VC** | Verifiable Credential (W3C) |
| **PQC** | Post-Quantum Cryptography |
| **ZKP** | Zero-Knowledge Proof |
| **LTV** | Long-Term Validation (RFC 3126) |
| **UELN** | Universal Equine Life Number |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria (AR) |
| **FEI** | Fédération Équestre Internationale |
| **SLA / SLO / SLI** | Service Level Agreement / Objective / Indicator |
| **TTL** | Time To Live |
| **p50 / p95 / p99** | Percentiles de latencia |
| **MUST / SHOULD / MAY** | Obligatoriedad según RFC 2119 |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-01: Registrar Equino Identificado** permite que un actor autorizado (coordinador de santuario, veterinario o rescatista con permisos) registre un nuevo equino en el sistema HAYATE cuando este **ya posee al menos un identificador verificable** (microchip ISO 11784/11785, UELN, o registro oficial de SENASA/FEI/Stud Book).

El UC es responsable de:

1. Validar la unicidad global de los identificadores
2. Generar el **DID soberano** del equino (primera identidad digital)
3. Aplicar las **reglas de negocio** del dominio (formato, consistencia, genealogía inicial)
4. Emitir el evento de dominio **`EquinoRegistrado`** para trazabilidad
5. Sellar el evento con **firma PQC + LTV** en KIZUSHI
6. Retornar el perfil inicial del equino con su DID

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Digitaliza la identidad del equino desde el día 1, habilitando trazabilidad legal |
| **Para el Equino** | Le otorga una identidad soberana que lo acompañará toda su vida |
| **Para el Adoptante** | Garantiza que el equino tiene identidad verificable y no es un duplicado |
| **Para el Donante** | Asegura que sus fondos van a equinos reales, no inventados |
| **Para el Regulador** | Permite auditoría inmutable del registro |
| **Para HAYATE** | Es el punto de entrada de todo el ecosistema; sin este UC, no hay producto |

### 2.3. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Primary (core business) |
| **Complejidad** | Alta |
| **Frecuencia de uso** | Alta (diaria en santuarios) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 1-2) |
| **Actor principal** | Coordinador de Santuario / Rescatista / Veterinario |
| **Actores secundarios** | SENASA, FEI, Stud Books, KIZUSHI, SHUGO, HITO |

### 2.4. Resumen Visual del UC

```plantuml
@startuml UC01_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
left to right direction

title Visión General — UMA-01: Registrar Equino Identificado (疾風)

actor "Coordinador\nSantuario" as Coord
actor "Rescatista" as Resc
actor "Veterinario" as Vet
actor "SENASA" as SENASA
actor "Stud Book" as StudBook
actor "KIZUSHI" as KIZUSHI
actor "SHUGO IAM" as SHUGO

rectangle "Sistema HAYATE\n(UMA Engine)" as System {
    usecase "Validar\nIdentificadores" as UC1
    usecase "Generar DID\nSoberano" as UC2
    usecase "Aplicar Reglas\nde Negocio" as UC3
    usecase "Emitir Evento\nEquinoRegistrado" as UC4
    usecase "Sellar con\nPQC + LTV" as UC5
}

Coord --> UC1
Resc --> UC1
Vet --> UC1
UC1 --> UC2
UC2 --> UC3
UC3 --> UC4
UC4 --> UC5
UC5 --> KIZUSHI
UC1 --> SENASA : "verificar"
UC1 --> StudBook : "verificar"
Coord --> SHUGO : "autenticarse"

note right of System
  **Output principal:**
  Equino registrado con
  DID soberano + evento
  sellado en KIZUSHI
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Coordinador de Santuario** | Responsable de la operación diaria del santuario | OAuth 2.0 + MFA | `uma:equino:create` |
| **Rescatista** | Operador de campo que puede registrar equinos identificados | OAuth 2.0 + MFA + Device cert | `uma:equino:create` (scope limitado) |
| **Veterinario** | Profesional clínico que registra equinos en consulta | OAuth 2.0 + MFA + Verificación KYC | `uma:equino:create` |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **SENASA** | Sistema externo | Verificación de microchips | Por registro |
| **Stud Book** | Sistema externo | Verificación de UELN y genealogía | Por registro (si aplica) |
| **FEI** | Sistema externo | Verificación de identificador FEI | Opcional |
| **KIZUSHI** | Motor interno | Sellado de eventos con PQC + LTV | Por registro |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **HITO** | Motor interno | Verificación de actor humano | Por registro |
| **NOTIFY** | Motor interno | Notificación de éxito al propietario | Por registro |
| **OMOTE** | Motor interno | Publicación de perfil (si visibilidad = Público) | Opcional |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Web (desktop/tablet) y Mobile (iOS/Android) |
| **Conectividad** | Online (requisito: validación en tiempo real con SENASA) |
| **Ubicación** | Oficina del santuario, campo con conectividad, clínica veterinaria |
| **Horario** | 24/7 (con SLA de disponibilidad 99.99%) |
| **Idioma** | es-AR (primario), en-US, pt-BR (Fase 2) |
| **Volumen esperado** | ~2,000 registros/año en Fase 1, ~50,000 en Fase 3 |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene el permiso `uma:equino:create` | OPA policy evaluation |
| **PRE-03** | El actor pertenece a un tenant activo | HITO + tenant validation |
| **PRE-04** | El equino tiene al menos un identificador verificable (microchip o UELN) | Input validation |
| **PRE-05** | El identificador no está registrado en otro equino | Database uniqueness check |
| **PRE-06** | El tenant no excede su cuota de equinos | Quota check (FinOps) |
| **PRE-07** | El sistema KIZUSHI está disponible | Health check |
| **PRE-08** | El actor tiene consentimiento válido para procesar datos del propietario | HITO consent validation |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | El equino existe en la base de datos con estado `Activo` | DB query |
| **POST-02** | El equino tiene un DID soberano único en el sistema | DID uniqueness check |
| **POST-03** | El evento `EquinoRegistrado` fue emitido y sellado en KIZUSHI | KIZUSHI event lookup |
| **POST-04** | El evento tiene firma PQC válida (Ed25519 + ML-DSA-65) | Signature verification |
| **POST-05** | El evento tiene LTV archive asociado | LTV archive lookup |
| **POST-06** | El propietario actual está vinculado al equino | Relationship check |
| **POST-07** | Se envió notificación de éxito al actor | NOTIFY delivery log |
| **POST-08** | El perfil está disponible según visibilidad configurada | OMOTE profile check |
| **POST-09** | La métrica `equinos_registrados_total` fue incrementada | Prometheus counter |
| **POST-10** | El tenant no excede su cuota post-registro | Quota re-check |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | Ningún dato fue persistido | Transacción rollback completa |
| **FAIL-02** | Ningún evento fue emitido | No hay side effects |
| **FAIL-03** | El actor recibe error específico con código | Error response con `code`, `message`, `details` |
| **FAIL-04** | El intento fallido es logueado en KIZUSHI | Security audit trail |
| **FAIL-05** | Si es intento repetido de duplicado, se alerta | Anomaly detection |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal (Main Success Scenario)

**Descripción:** Secuencia ideal de pasos que lleva al registro exitoso de un equino identificado.

**Actor Principal:** Coordinador de Santuario (autenticado con MFA)

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-08 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Navega a "Registrar Equino" desde el dashboard |
| 2 | — | Sistema | Valida autenticación con SHUGO KAGI (OAuth 2.0 + MFA) |
| 3 | — | Sistema | Valida permisos con SHUGO TORII (`uma:equino:create`) |
| 4 | Coordinador | — | Ingresa datos básicos: nombre, sexo, raza (opcional), fecha nacimiento (opcional), capa (opcional) |
| 5 | — | Sistema | Valida formato de datos (RF-UMA-01-001 a RF-UMA-01-010) |
| 6 | Coordinador | — | Ingresa identificadores: microchip y/o UELN |
| 7 | — | Sistema | Valida formato de identificadores (RF-UMA-01-001 a RF-UMA-01-003) |
| 8 | — | Sistema | Verifica unicidad global de microchip y UELN (RF-UMA-01-011, RF-UMA-01-012) |
| 9 | — | Sistema | Ejecuta detección fuzzy de duplicados (RF-UMA-01-014) |
| 10 | — | Sistema | Verifica microchip con SENASA API (si aplica) |
| 11 | — | Sistema | Verifica UELN con Stud Book API (si aplica) |
| 12 | Coordinador | — | Selecciona o confirma propietario |
| 13 | — | Sistema | Valida propietario con HITO (RF-UMA-01-024) |
| 14 | Coordinador | — | Revisa resumen de datos |
| 15 | Coordinador | — | Confirma registro |
| 16 | — | Sistema | Genera UUID v4 interno (RF-UMA-01-019) |
| 17 | — | Sistema | Genera DID soberano `did:hayate:{uuid}` (RF-UMA-01-018) |
| 18 | — | Sistema | Crea DID Document W3C con claves Ed25519 + ML-DSA-65 (RF-UMA-01-020, RF-UMA-01-021) |
| 19 | — | Sistema | Publica DID Document en resolver (RF-UMA-01-022) |
| 20 | — | Sistema | Asigna estado vital `Activo` (RF-UMA-01-023) |
| 21 | — | Sistema | Inicializa versionado `version = 1` (RF-UMA-01-025) |
| 22 | — | Sistema | Persiste equino en `uma.equinos` (RF-UMA-01-026) |
| 23 | — | Sistema | Persiste identificadores en `uma.identificadores` (RF-UMA-01-027) |
| 24 | — | Sistema | Persiste propietario en `uma.propietarios` (RF-UMA-01-028) |
| 25 | — | Sistema | Aplica constraints de BD (RF-UMA-01-029) |
| 26 | — | Sistema | Cifra datos sensibles con AES-256-GCM (RF-UMA-01-030) |
| 27 | — | Sistema | Emite evento `EquinoRegistrado` en formato CloudEvents 1.0 (RF-UMA-01-033) |
| 28 | — | Sistema | Publica evento en Kafka topic `uma.equinos` con partition key = equino_id (RF-UMA-01-035) |
| 29 | — | Sistema | Calcula hash SHA-512 del evento (RF-UMA-01-041) |
| 30 | — | Sistema | Firma hash con Ed25519 (RF-UMA-01-042) |
| 31 | — | Sistema | Firma hash con ML-DSA-65 (RF-UMA-01-043) |
| 32 | — | Sistema | Obtiene timestamp RFC 3161 de TSA (RF-UMA-01-044) |
| 33 | — | Sistema | Crea LTV Archive según RFC 3126 (RF-UMA-01-045) |
| 34 | — | Sistema | Almacena evento sellado en KIZUSHI WORM (RF-UMA-01-046) |
| 35 | — | Sistema | Retorna HTTP 201 Created con `EquinoResponse` completo (RF-UMA-01-048, RF-UMA-01-050) |
| 36 | — | Sistema | Incluye header `Location: /v1/equinos/{id}` (RF-UMA-01-049) |
| 37 | — | Sistema | Incluye headers `X-Hayate-Signature` y `X-Hayate-PQC-Signature` (RF-UMA-01-052) |
| 38 | — | Sistema | Incluye `X-Request-Id` para tracing (RF-UMA-01-059) |
| 39 | — | Sistema | Envía notificación de éxito a NOTIFY (POST-07) |
| 40 | — | Sistema | Incrementa métrica `equinos_registrados_total` (POST-09) |
| 41 | — | Sistema | Loguea operación en KIZUSHI audit trail (POST-04) |

**Postcondiciones:** Todas las postcondiciones POST-01 a POST-10 cumplidas.

**Resultado:** Equino registrado con DID soberano, evento sellado con PQC + LTV, notificación enviada.

---

### 5.2. Flujos Alternativos

#### 5.2.1. Alternativa 4a: Actor registra sin UELN (solo microchip)

**Condición de activación:** El equino tiene microchip válido pero no UELN.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4a.1 | Coordinador | — | Omite campo UELN (opcional) |
| 4a.2 | — | Sistema | Valida que al menos microchip esté presente (RD-UMA-01-001) |
| 4a.3 | — | Sistema | Continúa desde paso 7 del flujo principal |

**Resultado:** Equino registrado solo con microchip. UELN puede agregarse posteriormente vía UMA-04.

---

#### 5.2.2. Alternativa 4b: Actor registra sin microchip (solo UELN)

**Condición de activación:** El equino tiene UELN válido pero no microchip.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4b.1 | Coordinador | — | Omite campo microchip (opcional) |
| 4b.2 | — | Sistema | Valida que al menos UELN esté presente (RD-UMA-01-001) |
| 4b.3 | — | Sistema | Continúa desde paso 7 del flujo principal |

**Resultado:** Equino registrado solo con UELN. Microchip puede agregarse posteriormente vía UMA-04.

---

#### 5.2.3. Alternativa 6a: Actor incluye genealogía inicial

**Condición de activación:** El actor conoce padre/madre del equino y desea registrar genealogía desde el inicio.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 6a.1 | Coordinador | — | Ingresa DID de padre y/o madre (opcional) |
| 6a.2 | — | Sistema | Valida que DIDs de padres existan en el sistema |
| 6a.3 | — | Sistema | Valida coeficiente de consanguinidad < 0.25 (BR-UMA-022) |
| 6a.4 | — | Sistema | Crea registro en `uma.genealogias` |
| 6a.5 | — | Sistema | Continúa desde paso 12 del flujo principal |

**Resultado:** Equino registrado con genealogía inicial completa.

---

#### 5.2.4. Alternativa 6b: Actor adjunta documentos iniciales

**Condición de activación:** El actor tiene documentos (fotos, certificados) para adjuntar al registro.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 6b.1 | Coordinador | — | Sube documentos (fotos, certificados) |
| 6b.2 | — | Sistema | Valida formato y tamaño (máx 50MB por archivo) |
| 6b.3 | — | Sistema | Calcula hash SHA-512 de cada documento |
| 6b.4 | — | Sistema | Almacena documentos en S3 WORM |
| 6b.5 | — | Sistema | Crea registros en `uma.documentos` |
| 6b.6 | — | Sistema | Continúa desde paso 12 del flujo principal |

**Resultado:** Equino registrado con documentos iniciales adjuntos.

---

#### 5.2.5. Alternativa 15a: Actor usa idempotency key (reintento)

**Condición de activación:** El actor reenvía el mismo request con el mismo `Idempotency-Key` (ej: timeout de red).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 15a.1 | Coordinador | — | Reenvía request con mismo `Idempotency-Key` |
| 15a.2 | — | Sistema | Detecta idempotency key en cache Redis |
| 15a.3 | — | Sistema | Retorna respuesta original almacenada (HTTP 201) |
| 15a.4 | — | Sistema | No duplica registro |

**Resultado:** Misma respuesta que el request original, sin duplicación.

---

#### 5.2.6. Alternativa 15b: Actor activa modo dry-run

**Condición de activación:** El actor incluye header `X-Dry-Run: true` para validar sin persistir.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 15b.1 | Coordinador | — | Incluye header `X-Dry-Run: true` |
| 15b.2 | — | Sistema | Ejecuta validaciones completas (pasos 5-11) |
| 15b.3 | — | Sistema | NO persiste datos (salta pasos 22-26) |
| 15b.4 | — | Sistema | NO emite eventos (salta pasos 27-34) |
| 15b.5 | — | Sistema | Retorna HTTP 200 con resultado de validación |

**Resultado:** Validación completa sin efectos secundarios.

---

### 5.3. Flujos de Excepción

#### 5.3.1. Excepción 2a: Actor no autenticado

**Condición de activación:** Request sin token JWT válido o token expirado.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 2a.1 | — | Sistema | SHUGO KAGI retorna token inválido |
| 2a.2 | — | Sistema | Retorna HTTP 401 con `AUTHENTICATION_REQUIRED` (RF-UMA-01-056) |
| 2a.3 | — | Sistema | Loguea intento fallido en KIZUSHI |

**Resultado:** Request rechazado. Actor debe autenticarse.

---

#### 5.3.2. Excepción 2b: Actor sin permisos

**Condición de activación:** Actor autenticado pero sin permiso `uma:equino:create`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 2b.1 | — | Sistema | SHUGO TORII retorna permisos insuficientes |
| 2b.2 | — | Sistema | Retorna HTTP 403 con `INSUFFICIENT_PERMISSIONS` (RF-UMA-01-057) |
| 2b.3 | — | Sistema | Loguea intento en KIZUSHI audit trail |

**Resultado:** Request rechazado. Actor debe solicitar permisos.

---

#### 5.3.3. Excepción 5a: Microchip con formato inválido

**Condición de activación:** Microchip no tiene 15 dígitos numéricos o falla checksum Luhn.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5a.1 | — | Sistema | Detecta formato inválido (RF-UMA-01-001, RF-UMA-01-002) |
| 5a.2 | — | Sistema | Retorna HTTP 400 con `VALIDATION_ERROR` (RF-UMA-01-053) |
| 5a.3 | — | Sistema | Incluye detalles: campo `microchip`, mensaje "Debe tener 15 dígitos numéricos" |

**Resultado:** Request rechazado. Actor debe corregir microchip.

---

#### 5.3.4. Excepción 5b: UELN con formato inválido

**Condición de activación:** UELN no tiene formato `[País 3][Raza 3][Número 9]`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5b.1 | — | Sistema | Detecta formato inválido (RF-UMA-01-003) |
| 5b.2 | — | Sistema | Retorna HTTP 400 con `VALIDATION_ERROR` |
| 5b.3 | — | Sistema | Incluye detalles: campo `ueln`, mensaje "Formato inválido" |

**Resultado:** Request rechazado. Actor debe corregir UELN.

---

#### 5.3.5. Excepción 8a: Microchip duplicado

**Condición de activación:** Ya existe equino con el mismo microchip.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 8a.1 | — | Sistema | Detecta duplicado exacto (RF-UMA-01-011) |
| 8a.2 | — | Sistema | Retorna HTTP 409 con `DUPLICATE_RESOURCE` (RF-UMA-01-015) |
| 8a.3 | — | Sistema | Incluye `existing_equino_id` en response |
| 8a.4 | — | Sistema | Loguea intento de duplicado en KIZUSHI |

**Resultado:** Request rechazado. Actor debe verificar equino existente.

---

#### 5.3.6. Excepción 8b: UELN duplicado

**Condición de activación:** Ya existe equino con el mismo UELN.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 8b.1 | — | Sistema | Detecta duplicado exacto (RF-UMA-01-012) |
| 8b.2 | — | Sistema | Retorna HTTP 409 con `DUPLICATE_RESOURCE` |
| 8b.3 | — | Sistema | Incluye `existing_equino_id` en response |

**Resultado:** Request rechazado. Actor debe verificar equino existente.

---

#### 5.3.7. Excepción 9a: Detección fuzzy de duplicado

**Condición de activación:** ML model detecta similitud > 0.85 con equino existente.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 9a.1 | — | Sistema | ML model retorna duplicado probable (RF-UMA-01-014) |
| 9a.2 | — | Sistema | Flaggea registro para revisión manual |
| 9a.3 | — | Sistema | Retorna HTTP 202 Accepted con `DUPLICATE_REVIEW_REQUIRED` |
| 9a.4 | — | Sistema | Notifica a coordinador para revisión |

**Resultado:** Registro pendiente de revisión manual. No se duplica automáticamente.

---

#### 5.3.8. Excepción 10a: SENASA API no responde

**Condición de activación:** SENASA API timeout > 2000ms o retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 10a.1 | — | Sistema | SENASA API timeout (RF-UMA-01-069) |
| 10a.2 | — | Sistema | Circuit breaker se abre tras 5 fallos consecutivos |
| 10a.3 | — | Sistema | Continúa con validación local |
| 10a.4 | — | Sistema | Flaggea microchip para verificación posterior |
| 10a.5 | — | Sistema | Loguea fallo de integración en KIZUSHI |

**Resultado:** Registro exitoso con flag de verificación pendiente.

---

#### 5.3.9. Excepción 10b: Stud Book API no responde

**Condición de activación:** Stud Book API timeout > 2000ms o retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 10b.1 | — | Sistema | Stud Book API timeout |
| 10b.2 | — | Sistema | Continúa con validación local |
| 10b.3 | — | Sistema | Flaggea UELN para verificación posterior |

**Resultado:** Registro exitoso con flag de verificación pendiente.

---

#### 5.3.10. Excepción 27a: KIZUSHI no disponible

**Condición de activación:** KIZUSHI service retorna error o timeout > 1000ms.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 27a.1 | — | Sistema | KIZUSHI service unavailable (RF-UMA-01-070) |
| 27a.2 | — | Sistema | Buffer local del evento (máx 1000 eventos) |
| 27a.3 | — | Sistema | Retry con exponential backoff (3 intentos) |
| 27a.4 | — | Sistema | Si falla tras 3 intentos, envía a Dead Letter Queue |
| 27a.5 | — | Sistema | Alerta a SRE team |
| 27a.6 | — | Sistema | Retorna HTTP 202 Accepted (no 201) |

**Resultado:** Registro exitoso, evento en cola para sellado posterior.

---

#### 5.3.11. Excepción 27b: KIZUSHI falla tras retries

**Condición de activación:** KIZUSHI sigue fallando tras 3 reintentos.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 27b.1 | — | Sistema | KIZUSHI falla tras 3 retries (RF-UMA-01-040) |
| 27b.2 | — | Sistema | Evento enviado a Dead Letter Queue |
| 27b.3 | — | Sistema | Alerta crítica a SRE team (PagerDuty) |
| 27b.4 | — | Sistema | Retorna HTTP 202 Accepted con `EVENT_PENDING` |

**Resultado:** Registro exitoso, evento en DLQ para procesamiento manual.

---

#### 5.3.12. Excepción 2a-SH: SHUGO IAM no disponible

**Condición de activación:** SHUGO KAGI o TORII retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 2a-SH.1 | — | Sistema | SHUGO service unavailable (RF-UMA-01-071) |
| 2a-SH.2 | — | Sistema | Retorna HTTP 503 con `SERVICE_UNAVAILABLE` |
| 2a-SH.3 | — | Sistema | Incluye header `Retry-After: 60` |

**Resultado:** Request rechazado. Actor debe reintentar.

---

#### 5.3.13. Excepción 22a: Base de datos falla

**Condición de activación:** PostgreSQL retorna error o timeout.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 22a.1 | — | Sistema | Database error (RF-UMA-01-072) |
| 22a.2 | — | Sistema | Rollback completo de transacción |
| 22a.3 | — | Sistema | Retorna HTTP 500 con `INTERNAL_ERROR` |
| 22a.4 | — | Sistema | Alerta crítica a SRE team |

**Resultado:** Request fallido. No hay side effects.

---

#### 5.3.14. Excepción 17a: Generación de DID falla

**Condición de activación:** Generación de UUID v4 falla o DID ya existe (colisión extremadamente rara).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 17a.1 | — | Sistema | DID generation failed (RF-UMA-01-073) |
| 17a.2 | — | Sistema | Retry hasta 3 veces con nuevos UUIDs |
| 17a.3 | — | Sistema | Si falla tras 3 intentos, retorna HTTP 500 |

**Resultado:** Request fallido tras 3 reintentos.

---

#### 5.3.15. Excepción 12a: Cuota de tenant excedida

**Condición de activación:** Tenant ya alcanzó límite de equinos según plan.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 12a.1 | — | Sistema | Tenant quota exceeded (RF-UMA-01-074) |
| 12a.2 | — | Sistema | Retorna HTTP 403 con `QUOTA_EXCEEDED` |
| 12a.3 | — | Sistema | Incluye mensaje: "Upgrade plan to register more equinos" |

**Resultado:** Request rechazado. Actor debe upgrade plan.

---

#### 5.3.16. Excepción 22b: Conflicto concurrente (race condition)

**Condición de activación:** Dos requests simultáneos intentan registrar mismo microchip.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 22b.1 | — | Sistema | Concurrent creation conflict (RF-UMA-01-075) |
| 22b.2 | — | Sistema | Database constraint `UNIQUE(microchip)` previene duplicado |
| 22b.3 | — | Sistema | Primer request succeeds, segundo retorna HTTP 409 |

**Resultado:** Solo un registro exitoso, el segundo es rechazado.

---

#### 5.3.17. Excepción 4a-P: Payload demasiado grande

**Condición de activación:** Request body > 1MB.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4a-P.1 | — | Sistema | Payload too large (RF-UMA-01-076) |
| 4a-P.2 | — | Sistema | Retorna HTTP 413 con `PAYLOAD_TOO_LARGE` |

**Resultado:** Request rechazado. Actor debe reducir payload.

---

#### 5.3.18. Excepción 4b-CT: Content-Type incorrecto

**Condición de activación:** Content-Type ≠ `application/json`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4b-CT.1 | — | Sistema | Unsupported media type (RF-UMA-01-077) |
| 4b-CT.2 | — | Sistema | Retorna HTTP 415 con `UNSUPPORTED_MEDIA_TYPE` |

**Resultado:** Request rechazado. Actor debe usar `application/json`.

---

#### 5.3.19. Excepción 12b-T: Tenant_id de otro tenant

**Condición de activación:** Actor intenta crear equino en tenant ajeno.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 12b-T.1 | — | Sistema | Cross-tenant attempt detected (RF-UMA-01-078) |
| 12b-T.2 | — | Sistema | Retorna HTTP 403 con `CROSS_TENANT_FORBIDDEN` |
| 12b-T.3 | — | Sistema | Alerta de seguridad a CISO |

**Resultado:** Request rechazado. Posible intento de ataque.

---

### 5.4. Diagrama de Actividad de Referencia

El diagrama de actividad completo se documenta en `03_Activity_Diagram.md`. A continuación, un resumen visual:

```plantuml
@startuml UC01_Activity_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Diagrama de Actividad — UMA-01: Registrar Equino Identificado (疾風)

start

:Actor inicia registro;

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

:Actor ingresa datos básicos;

:Validar formato datos;

if (¿Datos válidos?) then (No)
    :Retornar 400;
    stop
endif

:Actor ingresa identificadores;

:Validar formato identificadores;

if (¿Formato válido?) then (No)
    :Retornar 400;
    stop
endif

:Verificar unicidad global;

if (¿Duplicado exacto?) then (Sí)
    :Retornar 409;
    stop
endif

:Detección fuzzy ML;

if (¿Duplicado probable?) then (Sí)
    :Flag para revisión manual;
    :Retornar 202;
    stop
endif

:Verificar con SENASA (opcional);

:Verificar con Stud Book (opcional);

:Actor confirma propietario;

:Actor revisa y confirma;

:Generar UUID v4;

:Generar DID soberano;

:Crear DID Document W3C;

:Asignar estado Activo;

:Persistir en BD (transacción ACID);

:Emite evento EquinoRegistrado;

:Sellado PQC + LTV en KIZUSHI;

if (¿KIZUSHI disponible?) then (No)
    :Buffer + retry;
    :Retornar 202;
    stop
endif

:Retornar 201 Created;

:Notificar a NOTIFY;

:Incrementar métricas;

stop

@enduml
```

---

### 5.5. Matriz de Cobertura de Flujos

| Tipo de Flujo | Cantidad | RFs Cubiertos | RNFs Cubiertos |
|---------------|----------|---------------|----------------|
| **Flujo Principal** | 1 | 78 | 64 |
| **Flujos Alternativos** | 6 | 15 | 8 |
| **Flujos de Excepción** | 19 | 20 | 12 |
| **TOTAL** | **26** | **113** | **84** |

---

### 5.6. Trazabilidad de Flujos a Requisitos

| Flujo | RFs Relacionados | RNFs Relacionados | Tests Asociados |
|-------|------------------|-------------------|-----------------|
| **Principal** | RF-001 a RF-078 | RNF-001 a RNF-064 | UMA-01-T-E-01 |
| **4a (sin UELN)** | RF-060 | RNF-018 | UMA-01-T-I-05 |
| **4b (sin microchip)** | RF-061 | RNF-018 | UMA-01-T-I-06 |
| **6a (genealogía)** | RF-067 | RNF-022 | UMA-01-T-I-07 |
| **6b (documentos)** | RF-068 | RNF-022 | UMA-01-T-I-08 |
| **15a (idempotency)** | RF-065 | RNF-033 | UMA-01-T-I-09 |
| **15b (dry-run)** | RF-066 | RNF-018 | UMA-01-T-I-10 |
| **2a (no auth)** | RF-056 | RNF-029 | UMA-01-T-S-01 |
| **2b (no permisos)** | RF-057 | RNF-030 | UMA-01-T-S-02 |
| **5a (microchip inválido)** | RF-001, RF-002 | RNF-031 | UMA-01-T-U-01 |
| **5b (UELN inválido)** | RF-003 | RNF-031 | UMA-01-T-U-02 |
| **8a (microchip duplicado)** | RF-011, RF-015 | RNF-017 | UMA-01-T-I-03 |
| **8b (UELN duplicado)** | RF-012, RF-015 | RNF-017 | UMA-01-T-I-04 |
| **9a (fuzzy duplicado)** | RF-014, RF-016 | RNF-018 | UMA-01-T-I-11 |
| **10a (SENASA caído)** | RF-069 | RNF-017, RNF-018 | UMA-01-T-I-12 |
| **10b (Stud Book caído)** | RF-069 | RNF-018 | UMA-01-T-I-13 |
| **27a (KIZUSHI caído)** | RF-070 | RNF-019 | UMA-01-T-I-14 |
| **27b (KIZUSHI falla)** | RF-040 | RNF-019 | UMA-01-T-I-15 |
| **2a-SH (SHUGO caído)** | RF-071 | RNF-016 | UMA-01-T-S-03 |
| **22a (BD falla)** | RF-072 | RNF-014 | UMA-01-T-S-04 |
| **17a (DID falla)** | RF-073 | RNF-018 | UMA-01-T-U-08 |
| **12a (cuota excedida)** | RF-074 | RNF-018 | UMA-01-T-I-16 |
| **22b (race condition)** | RF-075 | RNF-017 | UMA-01-T-I-17 |
| **4a-P (payload grande)** | RF-076 | RNF-018 | UMA-01-T-I-18 |
| **4b-CT (content-type)** | RF-077 | RNF-018 | UMA-01-T-I-19 |
| **12b-T (cross-tenant)** | RF-078 | RNF-030 | UMA-01-T-S-05 |

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Validación de Entrada

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-01-001** | Validar formato de microchip | El microchip DEBE tener exactamente 15 dígitos numéricos según ISO 11784/11785 | 🔴 MUST | BR-UMA-001 | Unit test + Integration test |
| **RF-UMA-01-002** | Validar checksum Luhn del microchip | El microchip DEBE pasar el algoritmo de checksum Luhn | 🟠 SHOULD | ADR-ID-003 | Unit test |
| **RF-UMA-01-003** | Validar formato de UELN | El UELN DEBE tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial) | 🔴 MUST | BR-UMA-004 | Unit test |
| **RF-UMA-01-004** | Validar nombre del equino | El nombre DEBE tener 1-100 caracteres, solo letras, espacios, guiones y apóstrofes | 🔴 MUST | BR-UMA-008 | Unit test |
| **RF-UMA-01-005** | Validar sexo del equino | El sexo DEBE ser uno de: Macho, Hembra, Capon | 🔴 MUST | Data Dictionary | Unit test |
| **RF-UMA-01-006** | Validar fecha de nacimiento | La fecha DEBE ser válida, no futura, y no anterior a 1950 | 🟠 SHOULD | Business rule | Unit test |
| **RF-UMA-01-007** | Validar raza contra catálogo | La raza DEBE existir en el catálogo de razas (si se provee) | 🟡 MAY | Business rule | Integration test |
| **RF-UMA-01-008** | Validar capa contra catálogo | La capa DEBE existir en el catálogo de capas (si se provee) | 🟡 MAY | Business rule | Integration test |
| **RF-UMA-01-009** | Validar tenant_id | El tenant_id DEBE ser un UUID válido y existir en el sistema | 🔴 MUST | Data Dictionary | Unit test |
| **RF-UMA-01-010** | Validar formato de todos los campos | Todos los campos DEBE validarse según JSON Schema del DTO | 🔴 MUST | API Contract | Contract test |

### 5.2. Grupo: Unicidad y Anti-Duplicación

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-01-011** | Verificar unicidad de microchip | El sistema DEBE verificar que no exista otro equino con el mismo microchip | 🔴 MUST | BR-UMA-002 | Integration test |
| **RF-UMA-01-012** | Verificar unicidad de UELN | El sistema DEBE verificar que no exista otro equino con el mismo UELN | 🔴 MUST | BR-UMA-007 | Integration test |
| **RF-UMA-01-013** | Verificar unicidad de DID | El DID generado DEBE ser único en el sistema | 🔴 MUST | BR-UMA-003 | Unit test |
| **RF-UMA-01-014** | Detectar duplicados fuzzy | El sistema DEBE ejecutar detección de duplicados por similitud (nombre + fecha + raza + sexo) con confianza > 0.85 | 🟠 SHOULD | ADR-MIG-002 | Integration test |
| **RF-UMA-01-015** | Retornar conflicto en duplicado | Si se detecta duplicado exacto, el sistema DEBE retornar error 409 con `DUPLICATE_RESOURCE` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-016** | Flag para revisión manual en duplicado fuzzy | Si se detecta duplicado probable (0.80-0.95), el sistema DEBE flaggear el registro para revisión manual | 🟠 SHOULD | ADR-MIG-002 | Integration test |
| **RF-UMA-01-017** | Transacción atómica de validación | Todas las verificaciones de unicidad DEBEN ejecutarse dentro de una transacción ACID | 🔴 MUST | Data consistency | Integration test |

### 5.3. Grupo: Generación de Identidad

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-01-018** | Generar DID soberano | El sistema DEBE generar un DID en formato `did:hayate:{uuid-v4}` | 🔴 MUST | ADR-ID-001 | Unit test |
| **RF-UMA-01-019** | Generar UUID v4 para ID interno | El sistema DEBE generar un UUID v4 como identificador interno | 🔴 MUST | ADR-NAME-002 | Unit test |
| **RF-UMA-01-020** | Crear DID Document W3C | El sistema DEBE crear un DID Document válido según W3C DID Core | 🔴 MUST | W3C Standard | Integration test |
| **RF-UMA-01-021** | Incluir claves de verificación en DID Document | El DID Document DEBE incluir claves Ed25519 y ML-DSA-65 | 🔴 MUST | ADR-CRYPTO-001 | Integration test |
| **RF-UMA-01-022** | Publicar DID Document en resolver | El sistema DEBE registrar el DID Document en el resolver `did:hayate` | 🟠 SHOULD | ADR-ID-006 | Integration test |
| **RF-UMA-01-023** | Asignar estado vital inicial | El equino DEBE ser creado con estado `Activo` (si tiene identificadores) o `NN` (si no) | 🔴 MUST | State Machine | Unit test |
| **RF-UMA-01-024** | Asignar propietario inicial | El sistema DEBE vincular un propietario al equino (actor autenticado o propietario designado) | 🔴 MUST | BR-UMA-026 | Integration test |
| **RF-UMA-01-025** | Inicializar versionado | El sistema DEBE inicializar `version = 1` para optimistic locking | 🔴 MUST | ADR-DATA-004 | Unit test |

### 5.4. Grupo: Persistencia

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-01-026** | Persistir equino en base de datos | El sistema DEBE guardar el equino en la tabla `uma.equinos` | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-01-027** | Persistir identificadores | El sistema DEBE guardar los identificadores en `uma.identificadores` | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-01-028** | Persistir propietario | El sistema DEBE guardar la relación de propiedad en `uma.propietarios` | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-01-029** | Aplicar constraints de BD | El sistema DEBE respetar todas las constraints (PK, FK, UNIQUE, CHECK) definidas | 🔴 MUST | Schema | Integration test |
| **RF-UMA-01-030** | Cifrar datos sensibles at rest | Los campos clasificados como Restringido DEBEN estar cifrados con AES-256-GCM | 🔴 MUST | ADR-PRIV-001 | Security test |
| **RF-UMA-01-031** | Aplicar soft delete pattern | El registro DEBE incluir `deleted_at` para soporte de soft delete | 🟠 SHOULD | ADR-DATA-002 | Integration test |
| **RF-UMA-01-032** | Mantener consistencia transaccional | Todas las escrituras DEBEN ser atómicas (todo o nada) | 🔴 MUST | ACID | Integration test |

### 5.5. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-01-033** | Emitir evento EquinoRegistrado | El sistema DEBE emitir el evento `com.hayate.uma.equino.registrado` en formato CloudEvents 1.0 | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-01-034** | Incluir payload completo | El evento DEBE contener: equino_id, did, nombre, microchip, ueln, estado_vital, tenant_id, actor_id, timestamp | 🔴 MUST | Event Schema | Contract test |
| **RF-UMA-01-035** | Publicar a topic Kafka | El evento DEBE publicarse en el topic `uma.equinos` con partition key = equino_id | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-01-036** | Generar idempotency key | El sistema DEBE generar un `idempotency_key` único por evento | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-01-037** | Incluir correlation_id | El evento DEBE incluir `correlation_id` para tracing end-to-end | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-01-038** | Emitir evento de forma asíncrona | La emisión DEBE ser asíncrona (no bloquear la respuesta al cliente) | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-01-039** | Retry con exponential backoff | Si la publicación falla, el sistema DEBE reintentar con backoff exponencial (máx 3 intentos) | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-01-040** | Enviar a DLQ si falla | Si tras 3 reintentos falla, el evento DEBE ir a Dead Letter Queue | 🔴 MUST | ADR-EVT-006 | Integration test |

### 5.6. Grupo: Sellado Criptográfico

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-01-041** | Calcular hash SHA-512 del evento | El sistema DEBE calcular el hash SHA-512 del payload del evento | 🔴 MUST | ADR-CRYPTO-006 | Unit test |
| **RF-UMA-01-042** | Firmar con Ed25519 | El sistema DEBE firmar el hash con Ed25519 (firma clásica) | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-01-043** | Firmar con ML-DSA-65 | El sistema DEBE firmar el hash con ML-DSA-65 (firma post-cuántica) | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-01-044** | Obtener timestamp RFC 3161 | El sistema DEBE obtener un timestamp de TSA confiable | 🔴 MUST | RFC 3161 | Integration test |
| **RF-UMA-01-045** | Crear LTV Archive | El sistema DEBE crear un LTV Archive según RFC 3126 | 🔴 MUST | ADR-CRYPTO-003 | Integration test |
| **RF-UMA-01-046** | Almacenar en KIZUSHI WORM | El evento sellado DEBE almacenarse en S3 Object Lock (Compliance Mode) | 🔴 MUST | ADR-CRYPTO-004 | Integration test |
| **RF-UMA-01-047** | Retornar ltv_archive_ref | La respuesta DEBE incluir la referencia al LTV Archive | 🟠 SHOULD | API Contract | Integration test |

### 5.7. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-01-048** | Retornar HTTP 201 Created | En éxito, el sistema DEBE retornar status 201 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-049** | Incluir header Location | La respuesta DEBE incluir header `Location: /v1/equinos/{id}` | 🔴 MUST | REST standard | Integration test |
| **RF-UMA-01-050** | Retornar EquinoResponse completo | El body DEBE contener el equino completo según schema `EquinoResponse` | 🔴 MUST | API Contract | Contract test |
| **RF-UMA-01-051** | Incluir DID en respuesta | La respuesta DEBE incluir el DID generado | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-052** | Incluir firma PQC en respuesta | La respuesta DEBE incluir headers `X-Hayate-Signature` y `X-Hayate-PQC-Signature` | 🟠 SHOULD | ADR-API-003 | Integration test |
| **RF-UMA-01-053** | Retornar 400 en error de validación | Si hay error de validación, retornar 400 con `VALIDATION_ERROR` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-054** | Retornar 409 en duplicado | Si hay duplicado, retornar 409 con `DUPLICATE_RESOURCE` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-055** | Retornar 422 en regla de negocio violada | Si una regla de negocio falla, retornar 422 con `BUSINESS_RULE_VIOLATION` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-056** | Retornar 401 si no autenticado | Si falta token válido, retornar 401 con `AUTHENTICATION_REQUIRED` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-057** | Retornar 403 si sin permiso | Si el actor no tiene permiso, retornar 403 con `INSUFFICIENT_PERMISSIONS` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-058** | Retornar 429 si rate limit excedido | Si se excede el rate limit, retornar 429 con `RATE_LIMIT_EXCEEDED` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-01-059** | Incluir request_id en toda respuesta | Toda respuesta DEBE incluir `X-Request-Id` para debugging | 🔴 MUST | Observability | Integration test |

### 5.8. Grupo: Flujos Alternativos

| ID | Requisito | Descripción | Prioridad | Verificación |
|----|-----------|-------------|-----------|--------------|
| **RF-UMA-01-060** | Soportar registro sin UELN | El sistema DEBE permitir registrar equino con solo microchip (UELN opcional) | 🔴 MUST | Integration test |
| **RF-UMA-01-061** | Soportar registro sin microchip | El sistema DEBE permitir registrar equino con solo UELN (microchip opcional) | 🟠 SHOULD | Integration test |
| **RF-UMA-01-062** | Soportar múltiples identificadores | El sistema DEBE permitir registrar un equino con múltiples identificadores simultáneamente | 🔴 MUST | Integration test |
| **RF-UMA-01-063** | Soportar registro sin fecha de nacimiento | El sistema DEBE permitir registro sin `fecha_nacimiento` (equinos rescatados sin dato) | 🟠 SHOULD | Integration test |
| **RF-UMA-01-064** | Soportar registro sin capa ni raza | El sistema DEBE permitir registro sin `capa` ni `raza` | 🟡 MAY | Integration test |
| **RF-UMA-01-065** | Soportar idempotency key | El sistema DEBE aceptar header `Idempotency-Key` y retornar misma respuesta si se reenvía | 🔴 MUST | ADR-API-006 | Integration test |
| **RF-UMA-01-066** | Soportar dry-run mode | El sistema DEBE permitir validación sin persistencia (header `X-Dry-Run: true`) | 🟡 MAY | Integration test |
| **RF-UMA-01-067** | Soportar creación con genealogía inicial | El sistema DEBE permitir incluir datos de padre/madre en el registro | 🟠 SHOULD | Integration test |
| **RF-UMA-01-068** | Soportar creación con documentos iniciales | El sistema DEBE permitir adjuntar documentos (fotos, certificados) en el registro | 🟡 MAY | Integration test |

### 5.9. Grupo: Flujos de Excepción

| ID | Requisito | Descripción | Prioridad | Verificación |
|----|-----------|-------------|-----------|--------------|
| **RF-UMA-01-069** | Manejar timeout de SENASA | Si SENASA no responde en 5s, continuar con validación local y flaggear para verificación posterior | 🟠 SHOULD | Integration test |
| **RF-UMA-01-070** | Manejar fallo de KIZUSHI | Si KIZUSHI falla, buffer local del evento + retry + alerta a SRE | 🔴 MUST | Integration test |
| **RF-UMA-01-071** | Manejar fallo de SHUGO | Si SHUGO falla, retornar 503 con `SERVICE_UNAVAILABLE` | 🔴 MUST | Integration test |
| **RF-UMA-01-072** | Manejar fallo de base de datos | Si BD falla, rollback completo + 500 con `INTERNAL_ERROR` | 🔴 MUST | Integration test |
| **RF-UMA-01-073** | Manejar fallo de generación de DID | Si generación de DID falla, retry 3 veces + fallback a método alternativo | 🔴 MUST | Unit test |
| **RF-UMA-01-074** | Manejar cuota de tenant excedida | Si tenant excede cuota, retornar 403 con `QUOTA_EXCEEDED` | 🟠 SHOULD | Integration test |
| **RF-UMA-01-075** | Manejar concurrent creation conflict | Si dos requests simultáneos intentan mismo microchip, solo uno debe tener éxito | 🔴 MUST | Integration test |
| **RF-UMA-01-076** | Manejar payload demasiado grande | Si body > 1MB, retornar 413 con `PAYLOAD_TOO_LARGE` | 🟠 SHOULD | Integration test |
| **RF-UMA-01-077** | Manejar content-type incorrecto | Si Content-Type ≠ application/json, retornar 415 con `UNSUPPORTED_MEDIA_TYPE` | 🟠 SHOULD | Integration test |
| **RF-UMA-01-078** | Manejar tenant_id de otro tenant | Si actor intenta crear equino en tenant ajeno, retornar 403 | 🔴 MUST | Security test |

### 5.10. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| Validación de Entrada | 10 | 5 |
| Unicidad y Anti-Duplicación | 7 | 4 |
| Generación de Identidad | 8 | 6 |
| Persistencia | 7 | 5 |
| Emisión de Eventos | 8 | 6 |
| Sellado Criptográfico | 7 | 5 |
| Respuesta al Cliente | 12 | 9 |
| Flujos Alternativos | 9 | 3 |
| Flujos de Excepción | 10 | 5 |
| **TOTAL** | **78** | **48** |

---

## 6. Requisitos No Funcionales (RNF)

### 6.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-01-001** | Latencia p50 del endpoint POST /v1/equinos | < 100ms | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-01-002** | Latencia p95 del endpoint POST /v1/equinos | < 200ms | APM | 🔴 MUST |
| **RNF-UMA-01-003** | Latencia p99 del endpoint POST /v1/equinos | < 500ms | APM | 🟠 SHOULD |
| **RNF-UMA-01-004** | Throughput mínimo sostenido | > 100 req/s | Load test (k6) | 🔴 MUST |
| **RNF-UMA-01-005** | Throughput pico soportado | > 500 req/s | Stress test | 🟠 SHOULD |
| **RNF-UMA-01-006** | Tiempo de verificación de unicidad | < 20ms | DB profiler | 🔴 MUST |
| **RNF-UMA-01-007** | Tiempo de generación de DID | < 50ms | APM | 🟠 SHOULD |
| **RNF-UMA-01-008** | Tiempo de firma PQC (Ed25519 + ML-DSA-65) | < 100ms | APM | 🔴 MUST |
| **RNF-UMA-01-009** | Tiempo de cálculo de hash SHA-512 | < 10ms | APM | 🟠 SHOULD |
| **RNF-UMA-01-010** | Tiempo de publicación a Kafka (asíncrono) | < 20ms | APM | 🟠 SHOULD |
| **RNF-UMA-01-011** | Tiempo de verificación con SENASA | < 2000ms (con timeout) | Integration test | 🟡 MAY |
| **RNF-UMA-01-012** | Overhead total de crypto operations | < 150ms | APM breakdown | 🔴 MUST |

### 6.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-01-013** | Disponibilidad del endpoint | 99.99% (4.3 min downtime/mes) | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-01-014** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-01-015** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-01-016** | Multi-region failover | Automático, sin intervención | Chaos testing | 🟠 SHOULD |
| **RNF-UMA-01-017** | Circuit breaker en SENASA | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-01-018** | Fallback si SENASA cae | Validación local + flag para verificación posterior | Integration test | 🟠 SHOULD |
| **RNF-UMA-01-019** | Buffer local si KIZUSHI cae | Máx 1000 eventos en buffer + retry | Integration test | 🔴 MUST |
| **RNF-UMA-01-020** | Graceful degradation | Si feature opcional falla, UC principal sigue funcionando | Chaos testing | 🟠 SHOULD |

### 6.3. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-01-021** | Escalar horizontalmente sin downtime | 1-20 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-01-022** | Soportar 500,000 equinos en producción (año 5) | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-01-023** | Soportar 2,000 tenants simultáneos | Multi-tenancy validation | Load test | 🟠 SHOULD |
| **RNF-UMA-01-024** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-01-025** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-01-026** | Auto-scaling basado en requests > 100/s | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 6.4. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-01-027** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-01-028** | Cifrado en reposo | AES-256-GCM (campos sensibles) | Security scan | 🔴 MUST |
| **RNF-UMA-01-029** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-01-030** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-01-031** | Validación de input contra SQL injection | 100% parameterized queries | SAST + DAST | 🔴 MUST |
| **RNF-UMA-01-032** | Validación de input contra XSS | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-01-033** | Rate limiting | 100 req/min por tenant | Load test | 🔴 MUST |
| **RNF-UMA-01-034** | Audit trail de cada operación | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-01-035** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-01-036** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-01-037** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |

### 6.5. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-01-038** | Tiempo de onboarding para nuevo coordinador | < 15 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-01-039** | Task completion rate (registro) | > 90% | Usability test | 🔴 MUST |
| **RNF-UMA-01-040** | Time on task (registro) | < 5 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-01-041** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-01-042** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-01-043** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-01-044** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-01-045** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-01-046** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-01-047** | Feedback visual en cada acción | 100% | UX review | 🔴 MUST |

### 6.6. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-01-048** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-01-049** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-01-050** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-01-051** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-01-052** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-01-053** | Metrics por endpoint | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-01-054** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-01-055** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |
| **RNF-UMA-01-056** | JSDoc en código público | 100% | ESLint rule | 🟠 SHOULD |

### 6.7. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-01-057** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-01-058** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-01-059** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-01-060** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-01-061** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-01-062** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-01-063** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-01-064** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |

### 6.8. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| Performance | 12 | 6 |
| Disponibilidad y Resiliencia | 8 | 5 |
| Escalabilidad | 6 | 3 |
| Seguridad | 11 | 10 |
| Usabilidad y Accesibilidad | 10 | 6 |
| Mantenibilidad y Observabilidad | 9 | 5 |
| Compliance y Auditoría | 8 | 6 |
| **TOTAL** | **64** | **41** |

---

## 7. Requisitos de Datos

### 7.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Equino** | Aggregate Root | Create |
| **Identificador** | Entity | Create (1..*) |
| **Propietario** | Entity | Create (1) |
| **Genealogía** | Entity | Create (opcional, 0..1) |
| **DocumentoEquino** | Entity | Create (opcional, 0..*) |
| **AtributoVersionado** | Value Object | Create (inicial) |
| **DID** | Value Object | Create |
| **Microchip** | Value Object | Create |
| **UELN** | Value Object | Create |
| **EstadoVital** | Enumeration | Set to Activo/NN |
| **Visibilidad** | Value Object | Create (default: Privado) |
| **FirmaHibrida** | Value Object | Create (sellado) |

### 7.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `nombre` | string | 1-100 chars, regex | "Relámpago" |
| `sexo` | enum | Macho/Hembra/Capon | "Macho" |
| `tenant_id` | UUID | Existente | "550e8400-..." |
| `actor_id` | DID | Autenticado | "did:hayate:user-123" |
| `idempotency_key` | string | UUID | "idem-123" |

### 7.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `microchip` | string(15) | Opcional si hay UELN |
| `ueln` | string(15) | Opcional si hay microchip |
| `raza` | string(100) | Siempre opcional |
| `fecha_nacimiento` | date | Siempre opcional |
| `capa` | string(50) | Siempre opcional |
| `padre_did` | DID | Opcional (genealogía) |
| `madre_did` | DID | Opcional (genealogía) |
| `documentos` | array | Opcional |

### 7.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-01-001** | At least one identifier | El sistema DEBE exigir al menos un identificador (microchip o UELN) | 🔴 MUST |
| **RD-UMA-01-002** | Microchip uniqueness | Cada microchip DEBE ser único globalmente | 🔴 MUST |
| **RD-UMA-01-003** | UELN uniqueness | Cada UELN DEBE ser único globalmente | 🔴 MUST |
| **RD-UMA-01-004** | DID uniqueness | Cada DID DEBE ser único globalmente | 🔴 MUST |
| **RD-UMA-01-005** | Tenant isolation | El equino DEBE pertenecer a un único tenant | 🔴 MUST |
| **RD-UMA-01-006** | Owner uniqueness | Solo un propietario activo a la vez | 🔴 MUST |
| **RD-UMA-01-007** | Versioned attributes | Todos los atributos DEBEN ser versionados | 🟠 SHOULD |
| **RD-UMA-01-008** | Immutable created_at | El campo `created_at` DEBE ser inmutable | 🔴 MUST |
| **RD-UMA-01-009** | Auto-generated updated_at | El campo `updated_at` DEBE actualizarse automáticamente | 🔴 MUST |
| **RD-UMA-01-010** | PII encryption at rest | Campos PII DEBEN estar cifrados | 🔴 MUST |
| **RD-UMA-01-011** | Hash integrity | Cada documento DEBE tener hash SHA-512 | 🔴 MUST |
| **RD-UMA-01-012** | PQC signature on critical data | Datos críticos DEBEN tener firma PQC | 🔴 MUST |
| **RD-UMA-01-013** | Soft delete support | Todos los registros DEBEN soportar soft delete | 🟠 SHOULD |
| **RD-UMA-01-014** | JSONB for flexible metadata | Metadatos variables DEBEN usar JSONB | 🟡 MAY |

---

## 8. Requisitos de Integración

### 8.1. APIs Consumidas

| API | Sistema | Método | Timeout | Fallback |
|-----|---------|--------|---------|----------|
| **SHUGO KAGI** | Autenticación | OIDC introspection | 500ms | 401 |
| **SHUGO TORII** | RBAC | REST | 500ms | 403 |
| **SHUGO KIZUNA** | ReBAC | GraphQL | 1000ms | 403 |
| **HITO** | Actor validation | REST | 500ms | 403 |
| **SENASA** | Microchip verification | REST | 2000ms | Flag for later |
| **Stud Book** | UELN verification | REST | 2000ms | Flag for later |
| **KIZUSHI** | Event sealing | gRPC | 1000ms | Buffer + retry |
| **NOTIFY** | Success notification | Event | Async | Best effort |

### 8.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Crear Equino** | POST | `/v1/equinos` | OpenAPI 3.0 (ver `06_API_Contract_OpenAPI.md`) |

### 8.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **EquinoRegistrado** | `uma.equinos` | KIZUSHI, NOTIFY, OMOTE, VITA |

### 8.4. Eventos Consumidos

| Evento | Topic | Producer | Acción |
|--------|-------|----------|--------|
| **LegalHoldActivated** | `housi.legal` | HOUSHI | Bloquear registro si equino bajo hold |
| **ActorDeactivated** | `hito.actors` | HITO | Invalidar actor para registro |

### 8.5. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-01-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests de contrato | 🔴 MUST |
| **RI-UMA-01-002** | Circuit breaker en todas las integraciones | Todas las APIs externas DEBEN tener circuit breaker | 🔴 MUST |
| **RI-UMA-01-003** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar con backoff | 🔴 MUST |
| **RI-UMA-01-004** | Timeouts configurables | Todos los timeouts DEBEN ser configurables por entorno | 🟠 SHOULD |
| **RI-UMA-01-005** | Correlation ID propagation | El correlation_id DEBE propagarse en todas las llamadas | 🔴 MUST |
| **RI-UMA-01-006** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-01-007** | API versioning | Todas las APIs DEBEN soportar versionado `/v1/`, `/v2/` | 🔴 MUST |
| **RI-UMA-01-008** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-01-009** | Bulkhead pattern | Cada integración DEBE tener pool de conexión aislado | 🟠 SHOULD |
| **RI-UMA-01-010** | Graceful degradation | Si una integración opcional falla, el UC principal DEBE continuar | 🟠 SHOULD |

---

## 9. Requisitos de UI/UX

### 9.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Home (Dashboard)** | Punto de entrada con botón "Registrar Equino" | Quick Actions, Stats |
| **Wizard Step 1** | Datos básicos del equino | Form inputs, validation |
| **Wizard Step 2** | Identificadores (microchip, UELN) | Input, verification status |
| **Wizard Step 3** | Propietario | Select, autocomplete |
| **Wizard Step 4** | Revisión y confirmación | Summary card, edit links |
| **Success Screen** | Confirmación con DID | QR code, download VC, share |
| **Equino Profile** | Perfil del equino creado | Tabs, actions |

### 9.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-01-001** | Progressive disclosure | El formulario DEBE usar wizard de 4 pasos | 🔴 MUST |
| **RUI-UMA-01-002** | Real-time validation | Los campos DEBEN validarse on-blur | 🔴 MUST |
| **RUI-UMA-01-003** | Inline error messages | Los errores DEBEN mostrarse junto al campo | 🔴 MUST |
| **RUI-UMA-01-004** | Loading states | Cada acción DEBE tener feedback visual | 🔴 MUST |
| **RUI-UMA-01-005** | Skeleton screens | Durante carga, DEBEN mostrarse skeletons | 🟠 SHOULD |
| **RUI-UMA-01-006** | Undo capability | Tras éxito, DEBE haber opción de undo 30s | 🟠 SHOULD |
| **RUI-UMA-01-007** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-01-008** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-01-009** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-01-010** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-01-011** | Offline indicator | Si sin conexión, mostrar indicador claro | 🟠 SHOULD |
| **RUI-UMA-01-012** | Sync queue UI | Mostrar cola de sincronización pendiente | 🟠 SHOULD |
| **RUI-UMA-01-013** | QR code del DID | En success, mostrar QR para escaneo del DID | 🟡 MAY |
| **RUI-UMA-01-014** | Download VC | Permitir descargar el Pasaporte de Vida | 🟠 SHOULD |
| **RUI-UMA-01-015** | Share profile | Permitir compartir perfil público | 🟡 MAY |
| **RUI-UMA-01-016** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-01-017** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-01-018** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-01-019** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-01-020** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |

---

## 10. Requisitos de Seguridad

### 10.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de identidad del actor | MFA + hardware token + device cert | 🔴 |
| **Tampering** | Alteración del payload durante tránsito | TLS 1.3 + mTLS + signature verification | 🔴 |
| **Repudiation** | Actor niega haber registrado el equino | PQC signature + LTV + KIZUSHI WORM | 🔴 |
| **Information Disclosure** | Fuga de PII del propietario | Encryption + access control + audit | 🔴 |
| **Denial of Service** | Ataques de fuerza bruta al endpoint | Rate limiting + WAF + circuit breaker | 🟠 |
| **Elevation of Privilege** | Actor sin permiso intenta crear | RBAC + ABAC + ReBAC + OPA | 🔴 |

### 10.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-01-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-01-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-01-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-01-004** | RBAC check | Verificar permiso `uma:equino:create` | 🔴 MUST |
| **RS-UMA-01-005** | ABAC check | Verificar tenant isolation | 🔴 MUST |
| **RS-UMA-01-006** | ReBAC check | Verificar relación actor-tenant | 🟠 SHOULD |
| **RS-UMA-01-007** | SoD check | Verificar no conflicto de deberes | 🟠 SHOULD |
| **RS-UMA-01-008** | Input sanitization | Sanitizar todos los inputs contra XSS/SQLi | 🔴 MUST |
| **RS-UMA-01-009** | Rate limiting | 100 req/min por tenant | 🔴 MUST |
| **RS-UMA-01-010** | Request signing | Verificar firma del request (si aplica) | 🟠 SHOULD |
| **RS-UMA-01-011** | Response signing | Firmar respuesta con PQC | 🟠 SHOULD |
| **RS-UMA-01-012** | Audit logging | Loguear cada request en KIZUSHI | 🔴 MUST |
| **RS-UMA-01-013** | Anomaly detection | Detectar patrones sospechosos | 🟠 SHOULD |
| **RS-UMA-01-014** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-01-015** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-01-016** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-01-017** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-01-018** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-01-019** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-01-020** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |

---

## 11. Requisitos de Privacidad

### 11.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **DID del propietario** | 🟠 Restringido | Contrato + Consentimiento | Duración relación + 7 años |
| **Nombre del propietario** | 🟡 Confidencial | Consentimiento | Duración relación + 7 años |
| **Email del propietario** | 🟡 Confidencial | Consentimiento | Duración relación + 7 años |
| **Teléfono del propietario** | 🟡 Confidencial | Consentimiento | Duración relación + 7 años |
| **DNI del propietario** | 🟠 Restringido | Consentimiento explícito | 10 años (fiscal) |
| **DID del equino** | 🟢 Público | Consentimiento | Permanente |
| **Nombre del equino** | 🟢 Público | Consentimiento | Permanente |
| **Microchip** | 🟠 Restringido | Consentimiento | Permanente |
| **UELN** | 🟢 Público | Consentimiento | Permanente |

### 11.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-01-001** | Consentimiento granular | El actor DEBE tener consentimiento explícito por propósito | 🔴 MUST |
| **RP-UMA-01-002** | ZKP para verificación | Verificar identidad sin revelar PII | 🔴 MUST |
| **RP-UMA-01-003** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-01-004** | Purpose limitation | Datos solo para fines declarados | 🔴 MUST |
| **RP-UMA-01-005** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-01-006** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-01-007** | Right to be forgotten support | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-01-008** | Right to access support | Soportar DSAR | 🔴 MUST |
| **RP-UMA-01-009** | Right to portability support | Soportar exportación JSON/FHIR/VC | 🟠 SHOULD |
| **RP-UMA-01-010** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-01-011** | Privacy impact assessment | DPIA completado para este UC | 🔴 MUST |
| **RP-UMA-01-012** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-01-013** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-01-014** | Publication Firewall | Sanitizar PII en perfiles públicos | 🔴 MUST |
| **RP-UMA-01-015** | Privacy by default | Visibilidad default = Privado | 🔴 MUST |

---

## 12. Requisitos de Compliance

### 12.1. Matriz de Compliance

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
| **Ley 14.346** | Art. 3 | Bienestar animal | Identificación obligatoria | SENASA integration |
| **SENASA** | Res. 211/2019 | Identificación equina | Microchip + UELN | Integration test |
| **FEI** | Reg. 2024 | Identificación FEI | UELN + FEI ID | Integration test |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **W3C DID** | Core 1.0 | Identidad descentralizada | DID generation + resolution | W3C compliance |
| **W3C VC** | 2.0 | Credenciales verificables | Pasaporte de Vida | W3C compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **ISO 11784/11785** | — | Identificación animal | Microchip 15 dígitos | ISO compliance |

### 12.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-01-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-01-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-01-003** | SENASA integration | Validar microchips contra SENASA | 🟠 SHOULD |
| **RC-UMA-01-004** | W3C DID compliance | DID generado según W3C standard | 🔴 MUST |
| **RC-UMA-01-005** | W3C VC compliance | VC generado según W3C standard | 🔴 MUST |
| **RC-UMA-01-006** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-01-007** | ISO 11784 compliance | Microchip según estándar ISO | 🔴 MUST |
| **RC-UMA-01-008** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-01-009** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-01-010** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-01-011** | DPIA completed | DPIA aprobado por DPO | 🔴 MUST |
| **RC-UMA-01-012** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-01-013** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-01-014** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-01-015** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |

---

## 13. Restricciones y Supuestos

### 13.1. Restricciones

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
| **CON-10** | Cumplimiento GDPR + Ley 25.326 simultáneo | Complejidad regulatoria |

### 13.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | SENASA API está disponible y estable | Reunión inicial + PoC | Integración manual costosa |
| **ASM-02** | Los santuarios tienen conectividad mínima | Research con 10 santuarios | Offline-first crítico |
| **ASM-03** | Los propietarios aceptarán DIDs | User research | Adopción baja |
| **ASM-04** | El mercado aceptará pricing USD 300/mes | A/B testing | Pivot de pricing |
| **ASM-05** | PQC libraries (liboqs) son estables | PoC + audit | Fallback a classical |
| **ASM-06** | El equipo tiene expertise en DDD y Event Sourcing | Hiring + training | Rediseño |
| **ASM-07** | Los reguladores aceptarán evidencia digital | Legal review | Rediseño de compliance |
| **ASM-08** | La infraestructura AWS soporta multi-region | PoC | Single-region fallback |

---

## 14. Dependencias

### 14.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **NOTIFY (notificaciones)** | Async | 🟢 No | Best effort |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |

### 14.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **SENASA API** | Verificación | 🟠 Alta | Flag para verificación posterior |
| **Stud Book API** | Verificación | 🟡 Media | Manual entry |
| **FEI API** | Verificación | 🟢 Baja | Opcional |
| **TSA Provider** | Timestamp | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | Key management | 🔴 Crítica | On-prem HSM |

---

## 15. Criterios de Aceptación (Alto Nivel)

### 15.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | Un actor autenticado puede registrar un equino con microchip válido | E2E test |
| **AC-02** | Un actor autenticado puede registrar un equino con UELN válido | E2E test |
| **AC-03** | Un actor autenticado puede registrar un equino con ambos identificadores | E2E test |
| **AC-04** | El sistema genera un DID único para cada equino | Integration test |
| **AC-05** | El sistema rechaza microchips duplicados | Integration test |
| **AC-06** | El sistema rechaza UELN duplicados | Integration test |
| **AC-07** | El sistema emite evento EquinoRegistrado sellado con PQC | Integration test |
| **AC-08** | El sistema retorna HTTP 201 con el equino completo | Integration test |
| **AC-09** | El sistema retorna HTTP 400 con error específico en datos inválidos | Integration test |
| **AC-10** | El sistema retorna HTTP 409 en duplicado | Integration test |
| **AC-11** | El sistema soporta idempotency (mismo key = misma respuesta) | Integration test |
| **AC-12** | El sistema soporta dry-run mode | Integration test |

### 15.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 < 200ms bajo carga normal | Load test |
| **AC-NF-02** | Throughput > 100 req/s sostenido | Stress test |
| **AC-NF-03** | Disponibilidad > 99.99% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 90% | Usability test |
| **AC-NF-08** | NPS > 50 en beta testing | Survey |

### 15.3. Definition of Done (DoD) del UC

Un UC UMA-01 está "Done" cuando:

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
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Traceability matrix actualizada
- [ ] BDD scenarios aprobados por Product Owner
- [ ] UAT con 10 santuarios beta completado
- [ ] Deploy a producción con monitoring activo
- [ ] Runbook de operación documentado
- [ ] Post-mortem process listo

---

## 16. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Historia clínica del equino | Otro motor | VITA |
| Operativo de rescate | Otro motor | RESCUE |
| Proceso de adopción | Otro motor | MATCH |
| Genealogía avanzada (más allá de padre/madre) | Otro UC | UMA-11 |
| Pasaporte de Vida (VC completo) | Otro UC | UMA-17 |
| Transiciones de estado | Otro UC | UMA-18 |
| Legal Hold | Otro UC | UMA-20 |
| Notificaciones | Otro motor | NOTIFY |
| Portal público | Otro motor | OMOTE |
| Integración FEI/Stud Books | Otro motor | TSUNAGU |

---

## 17. Trazabilidad

### 17.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-001: Identidad única y verificable para cada equino |
| **Stakeholder need** | SN-001: Coordinadores de santuario necesitan registrar equinos |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rule** | BR-UMA-001 a BR-UMA-010 (identificación) |
| **UC ID** | UMA-01 (en `04_Master_UC_Registry.md`) |

### 17.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos` (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `EquinoRegistrado` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Equino`, `Identificador`, `Propietario` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-01-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; ISO 11784 |
| **ADRs** | ADR-UMA-001 a ADR-UMA-007 |
| **Riesgos** | RISK-TECH-001, RISK-SEC-002, RISK-DEP-001 |

### 17.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| RF-001 | POST /equinos | — | Microchip | UMA-01-T-U-01 | ISO 11784 |
| RF-011 | POST /equinos | — | Equino | UMA-01-T-I-03 | GDPR Art. 5 |
| RF-018 | POST /equinos | EquinoRegistrado | DID | UMA-01-T-U-08 | W3C DID |
| RF-033 | POST /equinos | EquinoRegistrado | — | UMA-01-T-I-08 | RFC 3126 |
| RF-041 | POST /equinos | EquinoRegistrado | FirmaHibrida | UMA-01-T-I-10 | NIST FIPS 204 |
| RNF-001 | POST /equinos | — | — | UMA-01-T-P-01 | SLA |
| RNF-027 | POST /equinos | — | — | UMA-01-T-S-01 | SOC 2 |

---

## 18. ADRs del UC

### 18.1. ADR-UMA-01-001: Wizard de 4 Pasos sobre Formulario Único

- **Estado**: ✅ Accepted
- **Contexto**: El registro de equino tiene 15+ campos. Un formulario único abruma al usuario.
- **Decisión**: Implementar wizard de 4 pasos (Datos Básicos → Identificadores → Propietario → Revisión).
- **Consecuencias**:
  - ✅ Menor carga cognitiva
  - ✅ Mayor completion rate (> 90%)
  - ✅ Validación progresiva
  - ⚠️ Más clicks (4 vs. 1)
  - ⚠️ Requiere state management entre pasos
  - ⚠️ Posible frustración si usuario quiere saltar pasos

### 18.2. ADR-UMA-01-002: DID Generado Síncronamente, No Asíncrono

- **Estado**: ✅ Accepted
- **Contexto**: El DID es crítico para el registro; sin él, el equino no tiene identidad.
- **Decisión**: Generar el DID síncronamente dentro de la transacción de creación.
- **Consecuencias**:
  - ✅ Consistencia garantizada (equino + DID atómicos)
  - ✅ No hay estado intermedio inválido
  - ⚠️ Latencia adicional (~50ms)
  - ⚠️ Si falla la generación, todo el registro falla

### 18.3. ADR-UMA-01-003: Evento Emitido Asíncronamente, No Síncrono

- **Estado**: ✅ Accepted
- **Contexto**: El sellado en KIZUSHI puede tardar y no debe bloquear al usuario.
- **Decisión**: Emitir el evento `EquinoRegistrado` de forma asíncrona post-transacción.
- **Consecuencias**:
  - ✅ Respuesta rápida al cliente (< 200ms)
  - ✅ Resiliencia ante fallos de KIZUSHI
  - ⚠️ Eventual consistency (evento puede tardar segundos en sellarse)
  - ⚠️ Requiere buffer + retry + DLQ

### 18.4. ADR-UMA-01-004: Verificación SENASA con Fallback a Flag

- **Estado**: ✅ Accepted
- **Contexto**: SENASA API puede fallar o ser lenta. No debemos bloquear el registro.
- **Decisión**: Si SENASA no responde en 2s, continuar con validación local y flaggear para verificación posterior.
- **Consecuencias**:
  - ✅ UX no bloqueada por dependencia externa
  - ✅ Resiliencia ante caídas de SENASA
  - ⚠️ Posible registro de microchips inválidos (mitigado con verificación posterior)
  - ⚠️ Requiere job de reconciliación

### 18.5. ADR-UMA-01-005: Idempotency Key Obligatorio

- **Estado**: ✅ Accepted
- **Contexto**: Los usuarios pueden reintentar el registro por timeouts o errores de red.
- **Decisión**: Requerir `Idempotency-Key` header en POST /v1/equinos.
- **Consecuencias**:
  - ✅ No duplicados por reintentos
  - ✅ Safe retries
  - ⚠️ Client debe generar keys
  - ⚠️ Storage overhead (24h TTL)

### 18.6. ADR-UMA-01-006: Visibilidad Default = Privado

- **Estado**: ✅ Accepted
- **Contexto**: Privacy by default es requisito GDPR.
- **Decisión**: El equino se crea con visibilidad "Privado" por default.
- **Consecuencias**:
  - ✅ Cumplimiento de privacy by default
  - ✅ Control del propietario
  - ⚠️ Menor descubrimiento en OMOTE
  - ⚠️ Requiere acción explícita del usuario para publicar

### 18.7. ADR-UMA-01-007: Detección de Duplicados con ML + Reglas

- **Estado**: ✅ Accepted
- **Contexto**: Las reglas determinísticas no detectan todos los duplicados.
- **Decisión**: Combinar reglas determinísticas (exact match) con ML (fuzzy match, confidence score).
- **Consecuencias**:
  - ✅ Mejor detección de duplicados
  - ✅ Reduce revisión manual
  - ⚠️ Falsos positivos (mitigados con manual review queue)
  - ⚠️ Requiere training data y mantenimiento del modelo

---

## 19. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA01-001** | SENASA API cae durante pico de registros | 3 | 4 | 12 | Circuit breaker + fallback + queue | Integration Lead |
| **RISK-UMA01-002** | Colisión de microchips entre tenants | 2 | 5 | 10 | Global uniqueness + conflict resolution | DBA Lead |
| **RISK-UMA01-003** | Generación de DID falla en producción | 2 | 5 | 10 | Retry + fallback + monitoring | Crypto Lead |
| **RISK-UMA01-004** | Race condition en validación de unicidad | 3 | 4 | 12 | Database constraints + transaction isolation | Tech Lead |
| **RISK-UMA01-005** | ML model de deduplicación sesgado | 3 | 3 | 9 | Bias audits + diverse training data | ML Engineer |
| **RISK-UMA01-006** | UX del wizard confunde a usuarios | 3 | 3 | 9 | Usability testing + iterative design | UX Lead |
| **RISK-UMA01-007** | PQC libraries inmaduras en producción | 2 | 5 | 10 | Hybrid signatures + crypto agility | CISO |
| **RISK-UMA01-008** | KIZUSHI buffer overflow bajo carga | 2 | 4 | 8 | Alerting + auto-scaling + DLQ | SRE Lead |

---

## 20. Estimación de Esfuerzo

### 20.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (CRUD + validación)** | L (Large) | 78 RFs, múltiples integraciones |
| **Domain Model (Equino aggregate)** | M (Medium) | Entidades y VOs ya definidos |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM |
| **Frontend (wizard 4 pasos)** | M (Medium) | UI compleja pero reutilizable |
| **Testing (unit + integration + E2E)** | L (Large) | 78 RFs + 64 RNFs |
| **Security (authz, PQC, audit)** | M (Medium) | Reutiliza patrones de 00_Global |
| **Privacy (consent, ZKP, DPIA)** | M (Medium) | Reutiliza HITO |
| **Documentation** | S (Small) | Plantillas existentes |
| **TOTAL** | **XL (Extra Large)** | Sprint 1-4 (8 semanas) |

### 20.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 55 | 11 stories de 5 pts promedio |
| Frontend | 34 | 7 stories |
| Testing | 40 | 8 stories |
| Security/Privacy | 21 | 4 stories |
| Documentation | 8 | 2 stories |
| **TOTAL** | **158** | ~8 sprints con equipo de 6 devs |

### 20.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + unit tests |
| **Sprint 2** | 2 semanas | Backend completo + integration tests |
| **Sprint 3** | 2 semanas | Frontend wizard + E2E tests |
| **Sprint 4** | 2 semanas | Security, privacy, performance, UAT |
| **TOTAL** | **8 semanas** | UC listo para producción |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_EPIC_Domain_Model.md` | Entidades usadas |
| `02_Equine_Lifecycle_State_Model.md` | Estado inicial |
| `03_Business_Rules_Catalog.md` | Reglas aplicadas (BR-UMA-001 a 010) |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | Contrato de API |
| `07_Domain_Events_Contract.md` | Evento EquinoRegistrado |
| `08_SHUGO_Authorization_Matrix.md` | Permisos requeridos |
| `09_NFR_and_Performance_Targets.md` | SLAs y targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad y retención |
| `12_UX_Flows_and_Wireframes.md` | Flujos de UI |
| `13_Test_Strategy_and_Acceptance.md` | Estrategia de testing |
| `14_Traceability_Matrix.md` | Trazabilidad |
| `15_ADR_Register.md` | ADRs del UC |
| `16_Risk_Register_and_Assumptions.md` | Riesgos del UC |

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | Formato del documento |
| `02_Naming_and_ID_Conventions.md` | IDs de requisitos |
| `09_Cryptographic_Standards.md` | PQC, LTV, ZKP |
| `11_Privacy_Framework.md` | GDPR, Ley 25.326 |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 21.3. Estándares Externos

| Estándar | URL | Aplicación |
|----------|-----|------------|
| **IEEE 830** | https://en.wikipedia.org/wiki/IEEE_830 | Formato de SRS |
| **ISO/IEC/IEEE 29148** | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **W3C DID Core** | https://www.w3.org/TR/did-core/ | Generación de DID |
| **W3C Verifiable Credentials** | https://www.w3.org/TR/vc-data-model-2.0/ | VCs |
| **ISO 11784/11785** | https://www.iso.org/standard/16416.html | Microchips |
| **NIST PQC (FIPS 203, 204, 205)** | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126 (LTV)** | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161 (Timestamp)** | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **CloudEvents** | https://cloudevents.io/ | Formato de eventos |
| **GDPR** | https://gdpr.eu/ | Protección de datos |
| **Ley 25.326** | http://www.sai.gob.ar/ | Protección de datos AR |
| **WCAG 2.1** | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-01 con 78 RFs, 64 RNFs, 14 RDs, 10 RIs, 20 RUIs, 20 RSs, 15 RPs, 15 RCs, pre/postcondiciones, actores, flujos alternativos/excepción, trazabilidad, 7 ADRs, 8 riesgos, estimación de esfuerzo y referencias cruzadas |
| 1.1 | 2026-12-10 | Gastón Ruiz | Agregada sección 5: Flujos del Caso de Uso (Main Success Scenario con 41 pasos, 6 flujos alternativos, 19 flujos de excepción). Renumeradas secciones posteriores. |

---

## 23. Anexos

- **Anexo A:** JSON Schema del Request (CrearEquinoRequest)
- **Anexo B:** JSON Schema del Response (EquinoResponse)
- **Anexo C:** CloudEvent Schema (EquinoRegistrado)
- **Anexo D:** OPA/Rego Policy (uma:equino:create)
- **Anexo E:** Wireframe del Wizard (4 pasos)
- **Anexo F:** Matriz de Trazabilidad completa del UC
- **Anexo G:** Glosario de términos específicos del UC
- **Anexo H:** Referencias a estándares ISO/IEC aplicables

---

<div align="center">
<i>馬 — "Caballo" — El primer paso para dar identidad a un equino en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-01. Acceso obligatorio para Product Owners, Tech Leads, QA Leads y auditores.</i>
</div>