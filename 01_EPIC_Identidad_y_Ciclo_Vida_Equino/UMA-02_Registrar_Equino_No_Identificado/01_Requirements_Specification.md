# 01_Requirements_Specification — Especificación de Requisitos del Caso de Uso UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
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

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-02: Registrar Equino No Identificado (NN)**. Es el contrato formal entre negocio, desarrollo, QA, seguridad y compliance para la implementación de este UC, que constituye el **punto de entrada para equinos rescatados sin identificación previa** en el ecosistema HAYATE.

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
| **RF-UMA-02-XXX** | Requisito Funcional del UC UMA-02 |
| **RNF-UMA-02-XXX** | Requisito No Funcional del UC UMA-02 |
| **RD-UMA-02-XXX** | Requisito de Datos del UC UMA-02 |
| **RI-UMA-02-XXX** | Requisito de Integración del UC UMA-02 |
| **RUI-UMA-02-XXX** | Requisito de UI/UX del UC UMA-02 |
| **RS-UMA-02-XXX** | Requisito de Seguridad del UC UMA-02 |
| **RP-UMA-02-XXX** | Requisito de Privacidad del UC UMA-02 |
| **RC-UMA-02-XXX** | Requisito de Compliance del UC UMA-02 |
| **🔴 / 🟠 / 🟡 / 🟢** | Prioridad: Crítica / Alta / Media / Baja |
| **MUST / SHOULD / MAY** | Obligatoriedad (RFC 2119) |

### 1.5. Definiciones y Acrónimos

| Término | Definición |
|---------|-----------|
| **NN** | Equino No Identificado (sin microchip/UELN al ingreso) |
| **UC** | Use Case (Caso de Uso) |
| **RF / RNF** | Requisito Funcional / No Funcional |
| **DID** | Decentralized Identifier (W3C) - versión provisional para NN |
| **PQC** | Post-Quantum Cryptography |
| **ZKP** | Zero-Knowledge Proof |
| **LTV** | Long-Term Validation (RFC 3126) |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria (AR) |
| **HGS** | Horse Grimace Scale (escala de dolor equino) |
| **QoL** | Quality of Life (calidad de vida) |
| **SLA / SLO / SLI** | Service Level Agreement / Objective / Indicator |
| **TTL** | Time To Live |
| **p50 / p95 / p99** | Percentiles de latencia |
| **MUST / SHOULD / MAY** | Obligatoriedad según RFC 2119 |
| **CRDT** | Conflict-free Replicated Data Type |
| **KIDŌ** | Motor offline-first de HAYATE |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-02: Registrar Equino No Identificado (NN)** permite que un actor autorizado (rescatista, coordinador de santuario o veterinario) registre en el sistema HAYATE un equino que **no posee identificadores verificables** (sin microchip, sin UELN, sin registro oficial) al momento del ingreso. Este es el caso típico de **equinos rescatados en campo**, abandonados, o ingresados sin documentación.

El UC es responsable de:

1. Crear una **identidad provisional** con DID temporal en formato `did:hayate:nn:{uuid}`
2. Asignar **código de caso NN** único (ej: `NN-2026-00142`)
3. Capturar **descripción física estimada** (sexo, edad aproximada, capa, señas particulares)
4. Registrar **foto de reseña gráfica** obligatoria (con EXIF sanitizado)
5. Capturar **ubicación del hallazgo** (generalizada por privacidad)
6. Asignar **equipo de rescate** responsable
7. Establecer **deadline de regularización** (90 días según BR-UMA-012)
8. Emitir el evento de dominio **`EquinoNNCreado`** para trazabilidad
9. Sellar el evento con **firma PQC + LTV** en KIZUSHI
10. Programar **alertas automáticas** de regularización pendiente
11. Retornar el perfil inicial del equino NN con su DID provisional

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Permite ingresar equinos rescatados sin documentación, cumpliendo Ley 14.346 |
| **Para el Equino** | Le otorga identidad digital provisional que lo acompañará hasta la regularización |
| **Para el Rescatista** | Registro rápido en campo, incluso offline (KIDŌ) |
| **Para el Regulador** | Trazabilidad desde el momento del hallazgo |
| **Para HAYATE** | Es la puerta de entrada del 30-40% de equinos en santuarios de rescate |

### 2.3. Diferencias Clave con UMA-01

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) |
|---------|----------------------|-------------|
| **Identificadores** | Microchip y/o UELN obligatorios | Ninguno al inicio |
| **DID** | Definitivo `did:hayate:{uuid}` | Provisional `did:hayate:nn:{uuid}` |
| **Estado vital inicial** | `Activo` | `NN` |
| **Foto de reseña** | Opcional | **Obligatoria** |
| **Ubicación hallazgo** | No aplica | **Obligatoria (generalizada)** |
| **Equipo de rescate** | No aplica | **Obligatorio** |
| **Deadline regularización** | No aplica | **90 días (BR-UMA-012)** |
| **Código de caso** | No aplica | `NN-YYYY-NNNNN` |
| **Validación SENASA** | Sí (microchip) | No aplica inicialmente |
| **Detección de duplicados** | Por microchip/UELN | Por similitud física + ML |
| **Complejidad** | Alta | Media-Alta |
| **Frecuencia** | 60% de registros | 40% de registros |

### 2.4. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Primary (core business) |
| **Complejidad** | Media-Alta |
| **Frecuencia de uso** | Alta (diaria en santuarios de rescate) |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 1-2) |
| **Actor principal** | Rescatista / Coordinador de Santuario |
| **Actores secundarios** | KIDŌ, KIZUSHI, SHUGO, HITO, NOTIFY, HOUSHI, RESCUE |

### 2.5. Resumen Visual del UC

```plantuml
@startuml UC02_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontName Arial
skinparam defaultFontSize 10
left to right direction

title Visión General — UMA-02: Registrar Equino No Identificado (NN) (疾風)

actor "Rescatista" as Resc
actor "Coordinador\nSantuario" as Coord
actor "KIDŌ\n(Offline)" as KIDO

rectangle "Sistema HAYATE\n(UMA Engine)" as System {
    usecase "Capturar Descripción\nFísica Estimada" as UC1
    usecase "Capturar Foto\nReseña Gráfica" as UC2
    usecase "Registrar Ubicación\nGeneralizada" as UC3
    usecase "Asignar Equipo\nde Rescate" as UC4
    usecase "Generar DID\nProvisional" as UC5
    usecase "Asignar Código\nde Caso NN" as UC6
    usecase "Emitir Evento\nEquinoNNCreado" as UC7
    usecase "Programar Alertas\nRegularización" as UC8
    usecase "Sellar con\nPQC + LTV" as UC9
}

actor "KIZUSHI\n(Audit)" as KIZUSHI
actor "NOTIFY\n(Alertas)" as NOTIFY
actor "HOUSHI\n(Legal)" as HOUSHI

Resc --> UC1
Resc --> UC2
Resc --> UC3
Coord --> UC4
KIDO --> UC1 : "offline"
KIDO --> UC2 : "offline"

UC1 --> UC5
UC2 --> UC5
UC3 --> UC5
UC4 --> UC5
UC5 --> UC6
UC6 --> UC7
UC7 --> UC8
UC8 --> UC9
UC9 --> KIZUSHI
UC8 --> NOTIFY
UC3 --> HOUSHI : "si hay denuncia"

note right of UC5
  **DID Provisional:**
  did:hayate:nn:{uuid}
  Se convierte en DID
  definitivo al regularizar
  (vía UMA-03)
end note

note right of UC8
  **Alertas automáticas:**
  - 30 días antes del deadline
  - 7 días antes
  - En el deadline
  - Post-deadline (escalamiento)
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Rescatista** | Operador de campo que encuentra equinos sin identificación | OAuth 2.0 + MFA + Device cert | `uma:equino:create` (scope: rescue) |
| **Coordinador de Santuario** | Responsable de ingresar equinos al santuario | OAuth 2.0 + MFA | `uma:equino:create` |
| **Veterinario de Guardia** | Profesional que evalúa equinos ingresados | OAuth 2.0 + MFA + KYC | `uma:equino:create` |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **KIDŌ** | Motor interno | Offline-first, sync diferido | Por registro en campo |
| **KIZUSHI** | Motor interno | Sellado de eventos con PQC + LTV | Por registro |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **HITO** | Motor interno | Verificación de actor humano | Por registro |
| **NOTIFY** | Motor interno | Alertas de regularización | Programado |
| **HOUSHI** | Motor interno | Denuncias asociadas (opcional) | Si hay denuncia |
| **RESCUE** | Motor interno | Operativo de rescate asociado | Si viene de rescate |
| **OMOTE** | Motor interno | Perfil público (limitado para NN) | Opcional |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Mobile (Android rugged) prioritario, Web (tablet/desktop) secundario |
| **Conectividad** | **Offline-first** (KIDŌ) - crítico para zonas rurales |
| **Ubicación** | Campo, ruta, zona urbana, santuario |
| **Horario** | 24/7 (rescates pueden ocurrir a cualquier hora) |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Volumen esperado** | ~800 registros NN/año en Fase 1, ~20,000 en Fase 3 |
| **Condición del equino** | Variable: desde saludable hasta crítico (requiere triage RESCUE) |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene el permiso `uma:equino:create` con scope `rescue` o general | OPA policy evaluation |
| **PRE-03** | El actor pertenece a un tenant activo | HITO + tenant validation |
| **PRE-04** | El actor tiene rol de rescatista, coordinador o veterinario | SHUGO TORII |
| **PRE-05** | El sistema KIDŌ está disponible (para modo offline) o hay conectividad | Health check |
| **PRE-06** | El tenant no excede su cuota de equinos NN (límite 20% del total) | Quota check (FinOps) |
| **PRE-07** | El sistema KIZUSHI está disponible | Health check |
| **PRE-08** | Si hay denuncia asociada, HOUSHI está disponible | Health check |
| **PRE-09** | El actor tiene consentimiento para procesar datos del hallazgo | HITO consent validation |
| **PRE-10** | La cámara del dispositivo está disponible (para foto obligatoria) | Device capability check |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | El equino NN existe en la base de datos con estado `NN` | DB query |
| **POST-02** | El equino tiene un DID provisional único `did:hayate:nn:{uuid}` | DID uniqueness check |
| **POST-03** | Se asignó código de caso NN único (`NN-YYYY-NNNNN`) | Código uniqueness check |
| **POST-04** | La foto de reseña gráfica está almacenada en S3 WORM | S3 object exists |
| **POST-05** | La ubicación está generalizada (no coordenadas exactas) | Privacy check |
| **POST-06** | El evento `EquinoNNCreado` fue emitido y sellado en KIZUSHI | KIZUSHI event lookup |
| **POST-07** | El evento tiene firma PQC válida (Ed25519 + ML-DSA-65) | Signature verification |
| **POST-08** | El evento tiene LTV archive asociado | LTV archive lookup |
| **POST-09** | Se programaron alertas de regularización (30d, 7d, 0d, +7d) | Scheduler verification |
| **POST-10** | Se envió notificación de creación al actor y coordinador | NOTIFY delivery log |
| **POST-11** | El deadline de regularización está establecido (90 días) | Deadline verification |
| **POST-12** | La métrica `equinos_nn_registrados_total` fue incrementada | Prometheus counter |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | Ningún dato fue persistido | Transacción rollback completa |
| **FAIL-02** | Ningún evento fue emitido | No hay side effects |
| **FAIL-03** | El actor recibe error específico con código | Error response con `code`, `message`, `details` |
| **FAIL-04** | El intento fallido es logueado en KIZUSHI | Security audit trail |
| **FAIL-05** | Si es intento repetido de mismo equino, se alerta | Anomaly detection |
| **FAIL-06** | La foto capturada se descarta si falla el registro | Cleanup de recursos |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal (Main Success Scenario)

**Descripción:** Secuencia ideal de pasos que lleva al registro exitoso de un equino NN.

**Actor Principal:** Rescatista (autenticado con MFA)

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-10 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Rescatista | — | Inicia registro NN desde app móvil (KIDŌ) |
| 2 | — | Sistema | Valida autenticación con SHUGO KAGI (OAuth 2.0 + MFA) |
| 3 | — | Sistema | Valida permisos con SHUGO TORII (`uma:equino:create` con scope rescue) |
| 4 | Rescatista | — | Captura foto de reseña gráfica (obligatoria) |
| 5 | — | Sistema | Valida formato de foto (JPG/PNG, < 10MB) |
| 6 | — | Sistema | Sanitiza metadatos EXIF de la foto |
| 7 | Rescatista | — | Ingresa descripción física estimada: sexo, edad aproximada, capa |
| 8 | — | Sistema | Valida formato de descripción |
| 9 | Rescatista | — | Ingresa señas particulares (cicatrices, marcas, comportamiento) |
| 10 | — | Sistema | Valida longitud y formato de señas |
| 11 | Rescatista | — | Ingresa ubicación del hallazgo (generalizada: ciudad/región) |
| 12 | — | Sistema | Valida que no hay coordenadas exactas (privacy) |
| 13 | Rescatista | — | Ingresa fecha y hora estimada del hallazgo |
| 14 | — | Sistema | Valida que la fecha no es futura |
| 15 | Rescatista | — | Selecciona equipo de rescate asignado |
| 16 | — | Sistema | Valida que el equipo existe y está activo |
| 17 | Rescatista | — | Indica si hay denuncia asociada (opcional) |
| 18 | — | Sistema | Si hay denuncia, valida con HOUSHI |
| 19 | Rescatista | — | Indica condición del equino (buena/regular/mala/crítica) |
| 20 | — | Sistema | Valida condición |
| 21 | Rescatista | — | Revisa resumen de datos |
| 22 | Rescatista | — | Confirma registro |
| 23 | — | Sistema | Genera UUID v4 para ID interno |
| 24 | — | Sistema | Genera DID provisional `did:hayate:nn:{uuid}` |
| 25 | — | Sistema | Genera código de caso `NN-YYYY-NNNNN` |
| 26 | — | Sistema | Crea DID Document W3C provisional |
| 27 | — | Sistema | Asigna estado vital `NN` |
| 28 | — | Sistema | Calcula deadline de regularización (90 días) |
| 29 | — | Sistema | Inicializa versionado `version = 1` |
| 30 | — | Sistema | Persiste equino NN en `uma.equinos` |
| 31 | — | Sistema | Persiste foto en S3 WORM |
| 32 | — | Sistema | Persiste ubicación generalizada |
| 33 | — | Sistema | Asigna equipo de rescate |
| 34 | — | Sistema | Aplica constraints de BD |
| 35 | — | Sistema | Cifra datos sensibles con AES-256-GCM |
| 36 | — | Sistema | Emite evento `EquinoNNCreado` en formato CloudEvents 1.0 |
| 37 | — | Sistema | Publica evento en Kafka topic `uma.equinos.nn` |
| 38 | — | Sistema | Calcula hash SHA-512 del evento |
| 39 | — | Sistema | Firma hash con Ed25519 |
| 40 | — | Sistema | Firma hash con ML-DSA-65 |
| 41 | — | Sistema | Obtiene timestamp RFC 3161 de TSA |
| 42 | — | Sistema | Crea LTV Archive según RFC 3126 |
| 43 | — | Sistema | Almacena evento sellado en KIZUSHI WORM |
| 44 | — | Sistema | Programa alertas de regularización (30d, 7d, 0d, +7d) |
| 45 | — | Sistema | Retorna HTTP 201 Created con `EquinoNNResponse` completo |
| 46 | — | Sistema | Incluye header `Location: /v1/equinos/{id}` |
| 47 | — | Sistema | Incluye headers de firma PQC |
| 48 | — | Sistema | Incluye `X-Request-Id` para tracing |
| 49 | — | Sistema | Envía notificación de éxito a NOTIFY |
| 50 | — | Sistema | Incrementa métrica `equinos_nn_registrados_total` |
| 51 | — | Sistema | Loguea operación en KIZUSHI audit trail |

**Postcondiciones:** Todas las postcondiciones POST-01 a POST-12 cumplidas.

**Resultado:** Equino NN registrado con DID provisional, foto de reseña, código de caso, alertas programadas, evento sellado con PQC + LTV.

---

### 5.2. Flujos Alternativos

#### 5.2.1. Alternativa 4a: Registro Offline (KIDŌ)

**Condición de activación:** El rescatista está en zona sin conectividad.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4a.1 | Rescatista | — | Inicia registro en modo offline |
| 4a.2 | — | KIDŌ | Valida autenticación con token cache local |
| 4a.3 | Rescatista | — | Completa todos los campos del flujo principal |
| 4a.4 | — | KIDŌ | Guarda datos localmente con SQLCipher |
| 4a.5 | — | KIDŌ | Genera DID provisional offline |
| 4a.6 | — | KIDŌ | Genera código de caso local |
| 4a.7 | — | KIDŌ | Encola evento para sync posterior |
| 4a.8 | Rescatista | — | Recibe confirmación local |
| 4a.9 | — | KIDŌ | Cuando hay conectividad, sincroniza con UMA |
| 4a.10 | — | UMA | Valida unicidad y completa registro |
| 4a.11 | — | UMA | Emite evento y sella en KIZUSHI |
| 4a.12 | — | KIDŌ | Notifica al rescatista del sync exitoso |

**Resultado:** Equino NN registrado offline, sincronizado cuando hay conectividad.

---

#### 5.2.2. Alternativa 17a: Con Denuncia Asociada

**Condición de activación:** El rescatista indica que hay denuncia de maltrato asociada.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 17a.1 | Rescatista | — | Marca checkbox "Hay denuncia asociada" |
| 17a.2 | — | Sistema | Solicita número de denuncia o crea nueva |
| 17a.3 | Rescatista | — | Ingresa número de denuncia HOUSHI |
| 17a.4 | — | Sistema | Valida denuncia con HOUSHI API |
| 17a.5 | — | Sistema | Si válida, vincula denuncia al equino NN |
| 17a.6 | — | Sistema | Activa Legal Hold automático sobre el equino |
| 17a.7 | — | Sistema | Notifica a HOUSHI del nuevo equino vinculado |
| 17a.8 | — | Sistema | Continúa con flujo principal desde paso 19 |

**Resultado:** Equino NN registrado con denuncia vinculada y Legal Hold activado.

---

#### 5.2.3. Alternativa 19a: Condición Crítica del Equino

**Condición de activación:** El rescatista indica condición "crítica".

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 19a.1 | Rescatista | — | Selecciona condición "crítica" |
| 19a.2 | — | Sistema | Dispara alerta prioritaria a veterinario de guardia |
| 19a.3 | — | Sistema | Crea ticket de emergencia en RESCUE |
| 19a.4 | — | Sistema | Prioriza el registro (bypass de validaciones no críticas) |
| 19a.5 | — | Sistema | Notifica inmediatamente a coordinador y veterinario |
| 19a.6 | — | Sistema | Continúa con flujo principal desde paso 21 |

**Resultado:** Equino NN registrado con prioridad de emergencia y alertas disparadas.

---

#### 5.2.4. Alternativa 22a: Idempotency Key (Reintento)

**Condición de activación:** El rescatista reenvía el mismo request con el mismo `Idempotency-Key` (ej: timeout de red).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 22a.1 | Rescatista | — | Reenvía request con mismo `Idempotency-Key` |
| 22a.2 | — | Sistema | Detecta idempotency key en cache Redis |
| 22a.3 | — | Sistema | Retorna respuesta original almacenada (HTTP 201) |
| 22a.4 | — | Sistema | No duplica registro |

**Resultado:** Misma respuesta que el request original, sin duplicación.

---

#### 5.2.5. Alternativa 22b: Modo Dry-Run

**Condición de activación:** El actor incluye header `X-Dry-Run: true` para validar sin persistir.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 22b.1 | Rescatista | — | Incluye header `X-Dry-Run: true` |
| 22b.2 | — | Sistema | Ejecuta validaciones completas (pasos 2-20) |
| 22b.3 | — | Sistema | NO persiste datos (salta pasos 30-35) |
| 22b.4 | — | Sistema | NO emite eventos (salta pasos 36-43) |
| 22b.5 | — | Sistema | Retorna HTTP 200 con resultado de validación |

**Resultado:** Validación completa sin efectos secundarios.

---

#### 5.2.6. Alternativa 22c: Registro con Múltiples Fotos

**Condición de activación:** El rescatista desea subir más de una foto de reseña.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 22c.1 | Rescatista | — | Sube foto principal + fotos adicionales (máx 5) |
| 22c.2 | — | Sistema | Valida formato y tamaño de cada foto |
| 22c.3 | — | Sistema | Sanitiza EXIF de todas las fotos |
| 22c.4 | — | Sistema | Almacena todas en S3 WORM |
| 22c.5 | — | Sistema | Vincula fotos adicionales al equino NN |
| 22c.6 | — | Sistema | Continúa con flujo principal desde paso 23 |

**Resultado:** Equino NN registrado con múltiples fotos de reseña.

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

#### 5.3.2. Excepción 3a: Actor sin Permisos de Rescate

**Condición de activación:** Actor autenticado pero sin scope `rescue`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 3a.1 | — | Sistema | SHUGO TORII retorna permisos insuficientes |
| 3a.2 | — | Sistema | Retorna HTTP 403 `INSUFFICIENT_PERMISSIONS` |
| 3a.3 | — | Sistema | Loguea intento en KIZUSHI audit trail |

**Resultado:** Request rechazado. Actor debe solicitar permisos de rescate.

---

#### 5.3.3. Excepción 5a: Foto No Proporcionada

**Condición de activación:** El rescatista no adjunta foto de reseña.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5a.1 | — | Sistema | Detecta ausencia de foto obligatoria |
| 5a.2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 5a.3 | — | Sistema | Mensaje: "La foto de reseña gráfica es obligatoria para equinos NN" |

**Resultado:** Request rechazado. Rescatista debe adjuntar foto.

---

#### 5.3.4. Excepción 5b: Foto con Formato Inválido

**Condición de activación:** Foto no es JPG/PNG o excede 10MB.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5b.1 | — | Sistema | Detecta formato o tamaño inválido |
| 5b.2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 5b.3 | — | Sistema | Mensaje: "Foto debe ser JPG/PNG y menor a 10MB" |

**Resultado:** Request rechazado. Rescatista debe corregir foto.

---

#### 5.3.5. Excepción 5c: Foto con EXIF Malicioso

**Condición de activación:** Foto contiene metadatos EXIF con ubicación exacta o información sensible.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 5c.1 | — | Sistema | Detecta EXIF con datos sensibles |
| 5c.2 | — | Sistema | Sanitiza EXIF automáticamente |
| 5c.3 | — | Sistema | Continúa con flujo principal (foto sanitizada) |
| 5c.4 | — | Sistema | Loguea sanitización en KIZUSHI |

**Resultado:** Foto sanitizada, registro continúa.

---

#### 5.3.6. Excepción 7a: Descripción Física Incompleta

**Condición de activación:** Faltan campos obligatorios de descripción (sexo, edad aproximada, capa).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 7a.1 | — | Sistema | Detecta campos obligatorios faltantes |
| 7a.2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 7a.3 | — | Sistema | Lista campos faltantes en detalles |

**Resultado:** Request rechazado. Rescatista debe completar descripción.

---

#### 5.3.7. Excepción 11a: Ubicación con Coordenadas Exactas

**Condición de activación:** El rescatista ingresa coordenadas GPS exactas en lugar de ubicación generalizada.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 11a.1 | — | Sistema | Detecta coordenadas exactas (lat/lon con > 3 decimales) |
| 11a.2 | — | Sistema | Generaliza automáticamente a ciudad/región |
| 11a.3 | — | Sistema | Continúa con flujo principal (ubicación generalizada) |
| 11a.4 | — | Sistema | Loguea generalización en KIZUSHI |

**Resultado:** Ubicación generalizada automáticamente, registro continúa.

---

#### 5.3.8. Excepción 14a: Fecha de Hallazgo Futura

**Condición de activación:** El rescatista ingresa fecha de hallazgo en el futuro.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 14a.1 | — | Sistema | Detecta fecha futura |
| 14a.2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 14a.3 | — | Sistema | Mensaje: "La fecha de hallazgo no puede ser futura" |

**Resultado:** Request rechazado. Rescatista debe corregir fecha.

---

#### 5.3.9. Excepción 16a: Equipo de Rescate No Existe

**Condición de activación:** El equipo de rescate seleccionado no existe o está inactivo.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 16a.1 | — | Sistema | Valida equipo con HITO/RESCUE |
| 16a.2 | — | Sistema | Retorna HTTP 400 `VALIDATION_ERROR` |
| 16a.3 | — | Sistema | Mensaje: "El equipo de rescate no existe o está inactivo" |

**Resultado:** Request rechazado. Rescatista debe seleccionar equipo válido.

---

#### 5.3.10. Excepción 25a: Código de Caso NN Duplicado

**Condición de activación:** El código `NN-YYYY-NNNNN` generado ya existe (extremadamente raro).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 25a.1 | — | Sistema | Detecta colisión de código |
| 25a.2 | — | Sistema | Genera nuevo código con siguiente número secuencial |
| 25a.3 | — | Sistema | Continúa con flujo principal |

**Resultado:** Código único generado, registro continúa.

---

#### 5.3.11. Excepción 26a: DID Provisional Duplicado

**Condición de activación:** El DID provisional generado ya existe (extremadamente raro).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 26a.1 | — | Sistema | Detecta colisión de DID |
| 26a.2 | — | Sistema | Reintenta con nuevo UUID (máx 3 veces) |
| 26a.3 | — | Sistema | Si persiste, retorna HTTP 500 `DID_GENERATION_FAILED` |

**Resultado:** DID único generado o error crítico.

---

#### 5.3.12. Excepción 30a: Cuota de Tenant Excedida

**Condición de activación:** El tenant ya alcanzó el límite de equinos NN (20% del total).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 30a.1 | — | Sistema | Valida cuota de tenant |
| 30a.2 | — | Sistema | Retorna HTTP 403 `QUOTA_EXCEEDED` |
| 30a.3 | — | Sistema | Mensaje: "Límite de equinos NN alcanzado. Regularice equinos existentes o upgrade plan" |

**Resultado:** Request rechazado. Tenant debe regularizar equinos NN o expandir cuota.

---

#### 5.3.13. Excepción 43a: KIZUSHI no Disponible

**Condición de activación:** KIZUSHI service retorna error o timeout > 1000ms.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 43a.1 | — | Sistema | KIZUSHI service unavailable |
| 43a.2 | — | Sistema | Bufferiza evento localmente (máx 1000 eventos) |
| 43a.3 | — | Sistema | Retry con exponential backoff (3 intentos) |
| 43a.4 | — | Sistema | Si falla tras 3 intentos, envía a Dead Letter Queue |
| 43a.5 | — | Sistema | Alerta a SRE team |
| 43a.6 | — | Sistema | Retorna HTTP 202 `EVENT_PENDING` |

**Resultado:** Registro exitoso, evento pendiente de sellado.

---

#### 5.3.14. Excepción 43b: KIZUSHI Falla tras Retries

**Condición de activación:** KIZUSHI sigue fallando tras 3 reintentos.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 43b.1 | — | Sistema | KIZUSHI falla tras 3 retries |
| 43b.2 | — | Sistema | Evento enviado a Dead Letter Queue |
| 43b.3 | — | Sistema | Alerta crítica a SRE team (PagerDuty) |
| 43b.4 | — | Sistema | Retorna HTTP 202 `EVENT_PENDING` |

**Resultado:** Registro exitoso, evento en DLQ para procesamiento manual.

---

#### 5.3.15. Excepción 2a-SH: SHUGO IAM no Disponible

**Condición de activación:** SHUGO KAGI o TORII retorna error 5xx.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 2a-SH.1 | — | Sistema | SHUGO service unavailable |
| 2a-SH.2 | — | Sistema | Retorna HTTP 503 `SERVICE_UNAVAILABLE` |
| 2a-SH.3 | — | Sistema | Incluye header `Retry-After: 60` |

**Resultado:** Request rechazado. Actor debe reintentar.

---

#### 5.3.16. Excepción 30a-DB: Base de Datos Falla

**Condición de activación:** PostgreSQL retorna error o timeout.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 30a-DB.1 | — | Sistema | Database error |
| 30a-DB.2 | — | Sistema | Rollback completo de transacción |
| 30a-DB.3 | — | Sistema | Retorna HTTP 500 `INTERNAL_ERROR` |
| 30a-DB.4 | — | Sistema | Alerta crítica a SRE team |

**Resultado:** Request fallido. No hay side effects.

---

#### 5.3.17. Excepción 4a-P: Payload Demasiado Grande

**Condición de activación:** Request body > 15MB (fotos + datos).

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4a-P.1 | — | Sistema | Payload too large |
| 4a-P.2 | — | Sistema | Retorna HTTP 413 `PAYLOAD_TOO_LARGE` |

**Resultado:** Request rechazado. Rescatista debe reducir tamaño de fotos.

---

#### 5.3.18. Excepción 4b-CT: Content-Type Incorrecto

**Condición de activación:** Content-Type ≠ `multipart/form-data` o `application/json`.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 4b-CT.1 | — | Sistema | Unsupported media type |
| 4b-CT.2 | — | Sistema | Retorna HTTP 415 `UNSUPPORTED_MEDIA_TYPE` |

**Resultado:** Request rechazado. Rescatista debe usar Content-Type correcto.

---

#### 5.3.19. Excepción 30a-T: Cross-Tenant Attempt

**Condición de activación:** Actor intenta crear equino NN en tenant ajeno.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 30a-T.1 | — | Sistema | Cross-tenant attempt detected |
| 30a-T.2 | — | Sistema | Retorna HTTP 403 `CROSS_TENANT_FORBIDDEN` |
| 30a-T.3 | — | Sistema | Alerta de seguridad a CISO |

**Resultado:** Request rechazado. Posible intento de ataque.

---

### 5.4. Diagrama de Actividad de Referencia

El diagrama de actividad completo se documenta en `03_Activity_Diagram.md`. A continuación, un resumen visual:

```plantuml
@startuml UC02_Activity_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Diagrama de Actividad — UMA-02: Registrar Equino NN (疾風)

start

:Rescatista inicia registro NN\n(KIDŌ mobile app);

:Validar autenticación (SHUGO);

if (¿Autenticado?) then (No)
    :Retornar 401;
    stop
endif

:Validar permisos\n(scope: rescue);

if (¿Permisos?) then (No)
    :Retornar 403;
    stop
endif

:Capturar foto de reseña\n(obligatoria);

:Sanitizar EXIF;

:Ingresar descripción física\n(sexo, edad, capa, señas);

:Ingresar ubicación generalizada;

:Seleccionar equipo de rescate;

:Indicar condición del equino;

:Revisar resumen y confirmar;

:Generar UUID v4;

:Generar DID provisional\n(did:hayate:nn:{uuid});

:Generar código de caso\n(NN-YYYY-NNNNN);

:Asignar estado NN;

:Calcular deadline 90 días;

:Persistir en BD\n(transacción ACID);

:Almacenar foto en S3 WORM;

:Emitir evento EquinoNNCreado;

:Sellado PQC + LTV\nen KIZUSHI;

if (¿KIZUSHI disponible?) then (No)
    :Buffer + retry;
    :Retornar 202;
    stop
endif

:Programar alertas\nregularización;

:Notificar a coordinador;

:Retornar 201 Created;

stop

@enduml
```

---

### 5.5. Matriz de Cobertura de Flujos

| Tipo de Flujo | Cantidad | RFs Cubiertos | RNFs Cubiertos |
|---------------|----------|---------------|----------------|
| **Flujo Principal** | 1 | 72 | 60 |
| **Flujos Alternativos** | 6 | 12 | 6 |
| **Flujos de Excepción** | 19 | 18 | 10 |
| **TOTAL** | **26** | **102** | **76** |

---

### 5.6. Trazabilidad de Flujos a Requisitos

| Flujo | RFs Relacionados | RNFs Relacionados | Tests Asociados |
|-------|------------------|-------------------|-----------------|
| **Principal** | RF-001 a RF-072 | RNF-001 a RNF-060 | UMA-02-T-E-01 |
| **4a (Offline KIDŌ)** | RF-073 | RNF-004, RNF-005 | UMA-02-T-I-05 |
| **17a (Denuncia)** | RF-074 | RNF-018 | UMA-02-T-I-06 |
| **19a (Condición crítica)** | RF-075 | RNF-019 | UMA-02-T-I-07 |
| **22a (Idempotency)** | RF-076 | RNF-033 | UMA-02-T-I-08 |
| **22b (Dry-run)** | RF-077 | RNF-018 | UMA-02-T-I-09 |
| **22c (Múltiples fotos)** | RF-078 | RNF-022 | UMA-02-T-I-10 |
| **2a (No auth)** | RF-056 | RNF-029 | UMA-02-T-S-01 |
| **3a (Sin permisos)** | RF-057 | RNF-030 | UMA-02-T-S-02 |
| **5a (Sin foto)** | RF-004 | RNF-031 | UMA-02-T-U-01 |
| **5b (Foto inválida)** | RF-005 | RNF-031 | UMA-02-T-U-02 |
| **5c (EXIF malicioso)** | RF-006 | RNF-034 | UMA-02-T-S-03 |
| **7a (Descripción incompleta)** | RF-007 a RF-010 | RNF-031 | UMA-02-T-U-03 |
| **11a (Ubicación exacta)** | RF-011 | RNF-034 | UMA-02-T-S-04 |
| **14a (Fecha futura)** | RF-014 | RNF-031 | UMA-02-T-U-04 |
| **16a (Equipo inválido)** | RF-016 | RNF-031 | UMA-02-T-U-05 |
| **25a (Código duplicado)** | RF-025 | RNF-017 | UMA-02-T-I-03 |
| **26a (DID duplicado)** | RF-026 | RNF-021 | UMA-02-T-U-06 |
| **30a (Cuota excedida)** | RF-030 | RNF-018 | UMA-02-T-I-11 |
| **43a (KIZUSHI caído)** | RF-043 | RNF-019 | UMA-02-T-I-12 |
| **43b (KIZUSHI falla)** | RF-043 | RNF-019 | UMA-02-T-I-13 |
| **2a-SH (SHUGO caído)** | RF-058 | RNF-016 | UMA-02-T-S-05 |
| **30a-DB (BD falla)** | RF-059 | RNF-014 | UMA-02-T-S-06 |
| **4a-P (Payload grande)** | RF-060 | RNF-018 | UMA-02-T-I-14 |
| **4b-CT (Content-Type)** | RF-061 | RNF-018 | UMA-02-T-I-15 |
| **30a-T (Cross-tenant)** | RF-062 | RNF-030 | UMA-02-T-S-07 |

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Captura de Foto de Reseña

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-001** | Captura de foto obligatoria | El sistema DEBE exigir al menos una foto de reseña gráfica | 🔴 MUST | BR-UMA-008 | Unit test + Integration test |
| **RF-UMA-02-002** | Formato de foto válido | La foto DEBE ser JPG o PNG | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-003** | Tamaño máximo de foto | La foto NO DEBE exceder 10MB | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-004** | Sanitización de EXIF | El sistema DEBE eliminar metadatos EXIF de la foto | 🔴 MUST | BR-UMA-034 | Security test |
| **RF-UMA-02-005** | Múltiples fotos opcionales | El sistema DEBE permitir hasta 5 fotos adicionales | 🟡 MAY | Business rule | Integration test |
| **RF-UMA-02-006** | Almacenamiento en S3 WORM | La foto DEBE almacenarse en S3 con Object Lock | 🔴 MUST | BR-UMA-035 | Integration test |
| **RF-UMA-02-007** | Hash SHA-512 de foto | El sistema DEBE calcular hash SHA-512 de la foto | 🔴 MUST | BR-UMA-033 | Unit test |
| **RF-UMA-02-008** | Firma PQC de foto | La foto DEBE tener firma PQC para validez legal | 🔴 MUST | BR-UMA-031 | Integration test |

### 6.2. Grupo: Descripción Física Estimada

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-009** | Sexo estimado obligatorio | El sexo DEBE ser registrado (Macho/Hembra/Desconocido) | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-010** | Edad aproximada | La edad DEBE registrarse como rango (0-2, 3-5, 6-10, 11-15, 16-20, 20+) | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-011** | Capa/color obligatorio | La capa DEBE registrarse (Tordillo, Alazán, Negro, Overo, etc.) | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-012** | Señas particulares | El sistema DEBE permitir registrar señas particulares (cicatrices, marcas) | 🟠 SHOULD | Business rule | Integration test |
| **RF-UMA-02-013** | Condición del equino | La condición DEBE registrarse (Buena/Regular/Mala/Crítica) | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-014** | Peso estimado opcional | El sistema DEBE permitir registrar peso estimado | 🟡 MAY | Business rule | Integration test |
| **RF-UMA-02-015** | Comportamiento estimado | El sistema DEBE permitir registrar comportamiento (manso, nervioso, agresivo) | 🟡 MAY | Business rule | Integration test |

### 6.3. Grupo: Ubicación del Hallazgo

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-016** | Ubicación generalizada obligatoria | La ubicación DEBE registrarse como ciudad/región (no coordenadas exactas) | 🔴 MUST | BR-UMA-036 | Unit test + Privacy test |
| **RF-UMA-02-017** | Generalización automática | Si se ingresan coordenadas exactas, el sistema DEBE generalizar automáticamente | 🔴 MUST | BR-UMA-036 | Integration test |
| **RF-UMA-02-018** | Fecha de hallazgo | La fecha de hallazgo DEBE registrarse | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-019** | Fecha no futura | La fecha de hallazgo NO DEBE ser futura | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-020** | Descripción del lugar | El sistema DEBE permitir descripción textual del lugar | 🟠 SHOULD | Business rule | Integration test |

### 6.4. Grupo: Equipo de Rescate

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-021** | Equipo de rescate obligatorio | El sistema DEBE exigir asignación de equipo de rescate | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-022** | Validación de equipo | El equipo DEBE existir y estar activo en HITO | 🔴 MUST | Business rule | Integration test |
| **RF-UMA-02-023** | Miembros del equipo | El sistema DEBE registrar miembros del equipo asignados | 🟠 SHOULD | Business rule | Integration test |
| **RF-UMA-02-024** | Vehículo utilizado | El sistema DEBE permitir registrar vehículo utilizado | 🟡 MAY | Business rule | Integration test |

### 6.5. Grupo: Generación de Identidad Provisional

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-025** | Generar DID provisional | El sistema DEBE generar DID en formato `did:hayate:nn:{uuid-v4}` | 🔴 MUST | ADR-ID-001 | Unit test |
| **RF-UMA-02-026** | Generar código de caso NN | El sistema DEBE generar código único `NN-YYYY-NNNNN` | 🔴 MUST | Business rule | Unit test |
| **RF-UMA-02-027** | Unicidad de código NN | El código DEBE ser único en el sistema | 🔴 MUST | Business rule | Integration test |
| **RF-UMA-02-028** | Crear DID Document provisional | El sistema DEBE crear DID Document W3C provisional | 🔴 MUST | W3C DID Core | Integration test |
| **RF-UMA-02-029** | Incluir claves de verificación | El DID Document DEBE incluir claves Ed25519 + ML-DSA-65 | 🔴 MUST | ADR-CRYPTO-001 | Integration test |
| **RF-UMA-02-030** | Publicar DID provisional | El sistema DEBE registrar DID en resolver `did:hayate` | 🟠 SHOULD | ADR-ID-006 | Integration test |
| **RF-UMA-02-031** | Asignar estado vital NN | El equino DEBE ser creado con estado `NN` | 🔴 MUST | State Machine | Unit test |
| **RF-UMA-02-032** | Calcular deadline de regularización | El sistema DEBE calcular deadline (90 días desde registro) | 🔴 MUST | BR-UMA-012 | Unit test |
| **RF-UMA-02-033** | Inicializar versionado | El sistema DEBE inicializar `version = 1` | 🔴 MUST | ADR-DATA-004 | Unit test |

### 6.6. Grupo: Persistencia

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-034** | Persistir equino NN en BD | El sistema DEBE guardar el equino en `uma.equinos` | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-02-035** | Persistir foto en S3 | El sistema DEBE guardar la foto en S3 WORM | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-02-036** | Persistir ubicación generalizada | El sistema DEBE guardar ubicación generalizada | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-02-037** | Persistir equipo de rescate | El sistema DEBE guardar relación con equipo | 🔴 MUST | Data Dictionary | Integration test |
| **RF-UMA-02-038** | Aplicar constraints de BD | El sistema DEBE respetar todas las constraints | 🔴 MUST | Schema | Integration test |
| **RF-UMA-02-039** | Cifrar datos sensibles | Los campos clasificados como Restringido DEBEN estar cifrados | 🔴 MUST | ADR-PRIV-001 | Security test |
| **RF-UMA-02-040** | Aplicar soft delete | El registro DEBE incluir `deleted_at` para soft delete | 🟠 SHOULD | ADR-DATA-002 | Integration test |
| **RF-UMA-02-041** | Mantener consistencia transaccional | Todas las escrituras DEBEN ser atómicas | 🔴 MUST | ACID | Integration test |

### 6.7. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-042** | Emitir evento EquinoNNCreado | El sistema DEBE emitir el evento `com.hayate.uma.equino.nn.creado` | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-02-043** | Incluir payload completo | El evento DEBE contener: equino_id, did_provisional, codigo_caso, descripcion_fisica, ubicacion_generalizada, equipo_rescate, deadline_regularizacion | 🔴 MUST | Event Schema | Contract test |
| **RF-UMA-02-044** | Publicar a topic Kafka | El evento DEBE publicarse en `uma.equinos.nn` | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-02-045** | Generar idempotency key | El sistema DEBE generar `idempotency_key` único | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-02-046** | Incluir correlation_id | El evento DEBE incluir `correlation_id` para tracing | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-02-047** | Emitir evento de forma asíncrona | La emisión DEBE ser asíncrona | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-02-048** | Retry con exponential backoff | Si la publicación falla, reintentar con backoff (máx 3) | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-02-049** | Enviar a DLQ si falla | Si tras 3 reintentos falla, enviar a DLQ | 🔴 MUST | ADR-EVT-006 | Integration test |

### 6.8. Grupo: Sellado Criptográfico

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-050** | Calcular hash SHA-512 del evento | El sistema DEBE calcular hash SHA-512 | 🔴 MUST | ADR-CRYPTO-006 | Unit test |
| **RF-UMA-02-051** | Firmar con Ed25519 | El sistema DEBE firmar con Ed25519 | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-02-052** | Firmar con ML-DSA-65 | El sistema DEBE firmar con ML-DSA-65 | 🔴 MUST | ADR-CRYPTO-001 | Unit test |
| **RF-UMA-02-053** | Obtener timestamp RFC 3161 | El sistema DEBE obtener timestamp de TSA | 🔴 MUST | RFC 3161 | Integration test |
| **RF-UMA-02-054** | Crear LTV Archive | El sistema DEBE crear LTV Archive según RFC 3126 | 🔴 MUST | ADR-CRYPTO-003 | Integration test |
| **RF-UMA-02-055** | Almacenar en KIZUSHI WORM | El evento sellado DEBE almacenarse en S3 Object Lock | 🔴 MUST | ADR-CRYPTO-004 | Integration test |
| **RF-UMA-02-056** | Retornar ltv_archive_ref | La respuesta DEBE incluir referencia al LTV Archive | 🟠 SHOULD | API Contract | Integration test |

### 6.9. Grupo: Programación de Alertas

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-057** | Programar alerta a 30 días | El sistema DEBE programar alerta 30 días antes del deadline | 🔴 MUST | BR-UMA-012 | Integration test |
| **RF-UMA-02-058** | Programar alerta a 7 días | El sistema DEBE programar alerta 7 días antes del deadline | 🔴 MUST | BR-UMA-012 | Integration test |
| **RF-UMA-02-059** | Programar alerta en deadline | El sistema DEBE programar alerta en el día del deadline | 🔴 MUST | BR-UMA-012 | Integration test |
| **RF-UMA-02-060** | Programar alerta post-deadline | El sistema DEBE programar alerta 7 días después del deadline | 🔴 MUST | BR-UMA-012 | Integration test |
| **RF-UMA-02-061** | Notificar a coordinador | Las alertas DEBEN notificarse al coordinador del tenant | 🔴 MUST | Business rule | Integration test |
| **RF-UMA-02-062** | Notificar a rescatista | Las alertas DEBEN notificarse al rescatista original | 🟠 SHOULD | Business rule | Integration test |
| **RF-UMA-02-063** | Escalar a autoridades si no regulariza | Si pasan 90 días sin regularización, escalar a SENASA | 🟠 SHOULD | BR-UMA-012 | Integration test |

### 6.10. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-064** | Retornar HTTP 201 Created | En éxito, retornar status 201 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-065** | Incluir header Location | La respuesta DEBE incluir `Location: /v1/equinos/{id}` | 🔴 MUST | REST standard | Integration test |
| **RF-UMA-02-066** | Retornar EquinoNNResponse completo | El body DEBE contener el equino NN completo | 🔴 MUST | API Contract | Contract test |
| **RF-UMA-02-067** | Incluir DID provisional en respuesta | La respuesta DEBE incluir el DID provisional | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-068** | Incluir código de caso NN | La respuesta DEBE incluir código `NN-YYYY-NNNNN` | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-069** | Incluir deadline de regularización | La respuesta DEBE incluir fecha de deadline | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-070** | Incluir firma PQC en respuesta | La respuesta DEBE incluir headers de firma PQC | 🟠 SHOULD | ADR-API-003 | Integration test |
| **RF-UMA-02-071** | Retornar 400 en error de validación | Si hay error de validación, retornar 400 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-072** | Retornar 401 si no autenticado | Si falta token válido, retornar 401 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-073** | Retornar 403 si sin permiso | Si el actor no tiene permiso, retornar 403 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-074** | Retornar 429 si rate limit excedido | Si se excede rate limit, retornar 429 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-02-075** | Incluir request_id en toda respuesta | Toda respuesta DEBE incluir `X-Request-Id` | 🔴 MUST | Observability | Integration test |

### 6.11. Grupo: Integración con Denuncias (Opcional)

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-02-076** | Vincular denuncia existente | El sistema DEBE permitir vincular número de denuncia HOUSHI | 🟠 SHOULD | Business rule | Integration test |
| **RF-UMA-02-077** | Crear denuncia nueva | El sistema DEBE permitir crear nueva denuncia desde el registro | 🟡 MAY | Business rule | Integration test |
| **RF-UMA-02-078** | Activar Legal Hold automático | Si hay denuncia, DEBE activarse Legal Hold sobre el equino | 🟠 SHOULD | BR-UMA-012 | Integration test |
| **RF-UMA-02-079** | Notificar a HOUSHI | Si hay denuncia, DEBE notificarse a HOUSHI del nuevo equino | 🟠 SHOULD | Business rule | Integration test |
| **RF-UMA-02-080** | Proteger identidad de denunciante | La identidad del denunciante DEBE protegerse con ZKP | 🔴 MUST | BR-UMA-040 | Security test |

### 6.12. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| **Captura de Foto de Reseña** | 8 | 6 |
| **Descripción Física Estimada** | 7 | 4 |
| **Ubicación del Hallazgo** | 5 | 4 |
| **Equipo de Rescate** | 4 | 2 |
| **Generación de Identidad Provisional** | 9 | 7 |
| **Persistencia** | 8 | 6 |
| **Emisión de Eventos** | 8 | 6 |
| **Sellado Criptográfico** | 7 | 5 |
| **Programación de Alertas** | 7 | 5 |
| **Respuesta al Cliente** | 12 | 9 |
| **Integración con Denuncias** | 5 | 2 |
| **TOTAL** | **80** | **56** |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-02-001** | Latencia p50 del endpoint POST /v1/equinos/nn | < 150ms | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-02-002** | Latencia p95 del endpoint POST /v1/equinos/nn | < 300ms | APM | 🔴 MUST |
| **RNF-UMA-02-003** | Latencia p99 del endpoint POST /v1/equinos/nn | < 600ms | APM | 🟠 SHOULD |
| **RNF-UMA-02-004** | Throughput mínimo sostenido | > 80 req/s | Load test (k6) | 🔴 MUST |
| **RNF-UMA-02-005** | Throughput pico soportado | > 400 req/s | Stress test | 🟠 SHOULD |
| **RNF-UMA-02-006** | Tiempo de procesamiento de foto | < 500ms | APM | 🔴 MUST |
| **RNF-UMA-02-007** | Tiempo de sanitización EXIF | < 100ms | APM | 🟠 SHOULD |
| **RNF-UMA-02-008** | Tiempo de generación de DID provisional | < 50ms | APM | 🟠 SHOULD |
| **RNF-UMA-02-009** | Tiempo de firma PQC (Ed25519 + ML-DSA-65) | < 100ms | APM | 🔴 MUST |
| **RNF-UMA-02-010** | Tiempo de cálculo de hash SHA-512 | < 10ms | APM | 🟠 SHOULD |
| **RNF-UMA-02-011** | Tiempo de publicación a Kafka (asíncrono) | < 20ms | APM | 🟠 SHOULD |
| **RNF-UMA-02-012** | Overhead total de crypto operations | < 150ms | APM breakdown | 🔴 MUST |

### 7.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-02-013** | Disponibilidad del endpoint | 99.99% (4.3 min downtime/mes) | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-02-014** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-02-015** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-02-016** | Multi-region failover | Automático, sin intervención | Chaos testing | 🟠 SHOULD |
| **RNF-UMA-02-017** | Circuit breaker en integraciones | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-02-018** | Fallback si KIZUSHI cae | Buffer local + retry | Integration test | 🔴 MUST |
| **RNF-UMA-02-019** | Buffer local si KIZUSHI cae | Máx 1000 eventos en buffer | Integration test | 🔴 MUST |
| **RNF-UMA-02-020** | Graceful degradation | Si feature opcional falla, UC principal sigue | Chaos testing | 🟠 SHOULD |
| **RNF-UMA-02-021** | Offline-first (KIDŌ) | Operación completa sin conectividad | Integration test | 🔴 MUST |
| **RNF-UMA-02-022** | Sync diferido | Sincronización automática cuando hay conexión | Integration test | 🔴 MUST |

### 7.3. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-02-023** | Escalar horizontalmente sin downtime | 1-20 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-02-024** | Soportar 200,000 equinos NN en producción (año 5) | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-02-025** | Soportar 2,000 tenants simultáneos | Multi-tenancy validation | Load test | 🟠 SHOULD |
| **RNF-UMA-02-026** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-02-027** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-02-028** | Auto-scaling basado en requests > 80/s | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 7.4. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-02-029** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-02-030** | Cifrado en reposo | AES-256-GCM (campos sensibles) | Security scan | 🔴 MUST |
| **RNF-UMA-02-031** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-02-032** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-02-033** | Validación de input contra SQL injection | 100% parameterized queries | SAST + DAST | 🔴 MUST |
| **RNF-UMA-02-034** | Validación de input contra XSS | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-02-035** | Rate limiting | 80 req/min por tenant | Load test | 🔴 MUST |
| **RNF-UMA-02-036** | Audit trail de cada operación | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-02-037** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-02-038** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-02-039** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |
| **RNF-UMA-02-040** | Sanitización EXIF automática | 100% de fotos | Security test | 🔴 MUST |
| **RNF-UMA-02-041** | Generalización de ubicación | 100% de ubicaciones | Privacy test | 🔴 MUST |

### 7.5. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-02-042** | Tiempo de onboarding para nuevo rescatista | < 10 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-02-043** | Task completion rate (registro NN) | > 90% | Usability test | 🔴 MUST |
| **RNF-UMA-02-044** | Time on task (registro NN) | < 3 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-02-045** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-02-046** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-02-047** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-02-048** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-02-049** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-02-050** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-02-051** | Feedback visual en cada acción | 100% | UX review | 🔴 MUST |
| **RNF-UMA-02-052** | Funcionamiento offline (KIDŌ) | 100% de operaciones críticas | Offline test | 🔴 MUST |

### 7.6. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-02-053** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-02-054** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-02-055** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-02-056** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-02-057** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-02-058** | Metrics por endpoint | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-02-059** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-02-060** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |
| **RNF-UMA-02-061** | JSDoc en código público | 100% | ESLint rule | 🟠 SHOULD |

### 7.7. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-02-062** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-02-063** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-02-064** | Ley 14.346 (Bienestar Animal) compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-02-065** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-02-066** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-02-067** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-02-068** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-02-069** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-02-070** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |
| **RNF-UMA-02-071** | Deadline de regularización respetado | 100% | Scheduler audit | 🔴 MUST |

### 7.8. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| **Performance** | 12 | 6 |
| **Disponibilidad y Resiliencia** | 10 | 8 |
| **Escalabilidad** | 6 | 3 |
| **Seguridad** | 13 | 11 |
| **Usabilidad y Accesibilidad** | 11 | 7 |
| **Mantenibilidad y Observabilidad** | 9 | 5 |
| **Compliance y Auditoría** | 10 | 8 |
| **TOTAL** | **71** | **48** |

---

## 8. Requisitos de Datos

### 8.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Equino (NN)** | Aggregate Root | Create |
| **FotoReseña** | Entity | Create |
| **UbicacionGeneralizada** | Value Object | Create |
| **EquipoRescate** | Entity (referencia) | Read |
| **DID (Provisional)** | Value Object | Create |
| **CodigoCasoNN** | Value Object | Create |
| **EstadoVital** | Value Object | Set to NN |
| **Visibilidad** | Value Object | Create (default: Restringido) |
| **FirmaHibrida** | Value Object | Create (sellado) |
| **DeadlineRegularizacion** | Value Object | Create |

### 8.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `codigo_caso` | string | `NN-YYYY-NNNNN` | "NN-2026-00142" |
| `did_provisional` | string | `did:hayate:nn:{uuid}` | "did:hayate:nn:550e8400-..." |
| `sexo` | enum | Macho/Hembra/Desconocido | "Desconocido" |
| `edad_aproximada` | string | Rango predefinido | "3-5" |
| `capa` | string | Catálogo de capas | "Tordillo" |
| `condicion` | enum | Buena/Regular/Mala/Crítica | "Regular" |
| `ubicacion_generalizada` | string | Ciudad/Región | "Buenos Aires, Argentina" |
| `fecha_hallazgo` | date | No futura | "2026-12-10" |
| `equipo_rescate_id` | UUID | Existente en HITO | "team-123-uuid" |
| `foto_reseña_url` | URI | S3 WORM URL | "s3://hayate-worm/..." |
| `foto_reseña_hash` | string | SHA-512 (128 chars hex) | "a1b2c3..." |
| `tenant_id` | UUID | Existente | "tenant-123-uuid" |
| `actor_id` | DID | Autenticado | "did:hayate:rescatista-456" |
| `deadline_regularizacion` | date | +90 días desde registro | "2027-03-10" |

### 8.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `senas_particulares` | string | Siempre opcional |
| `peso_estimado` | number | Siempre opcional |
| `comportamiento` | string | Siempre opcional |
| `descripcion_lugar` | string | Siempre opcional |
| `denuncia_asociada_id` | UUID | Si hay denuncia |
| `fotos_adicionales` | array | Hasta 5 fotos |
| `vehiculo_utilizado` | string | Siempre opcional |
| `miembros_equipo` | array | Siempre opcional |

### 8.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-02-001** | DID provisional único | Cada equino NN tiene un DID provisional único | 🔴 MUST |
| **RD-UMA-02-002** | Código de caso único | Cada código NN-YYYY-NNNNN es único | 🔴 MUST |
| **RD-UMA-02-003** | Foto obligatoria | Todo equino NN debe tener al menos una foto | 🔴 MUST |
| **RD-UMA-02-004** | Ubicación generalizada | Nunca almacenar coordenadas exactas | 🔴 MUST |
| **RD-UMA-02-005** | Deadline calculado | Deadline = fecha_registro + 90 días | 🔴 MUST |
| **RD-UMA-02-006** | Estado vital NN | Estado inicial siempre es "NN" | 🔴 MUST |
| **RD-UMA-02-007** | Visibilidad restringida | Visibilidad default es "Restringido" | 🔴 MUST |
| **RD-UMA-02-008** | Tenant isolation | Equino NN pertenece a un único tenant | 🔴 MUST |
| **RD-UMA-02-009** | Equipo de rescate válido | Equipo debe existir y estar activo | 🔴 MUST |
| **RD-UMA-02-010** | Foto con hash SHA-512 | Cada foto debe tener hash de integridad | 🔴 MUST |
| **RD-UMA-02-011** | Foto con firma PQC | Foto debe tener firma PQC para validez legal | 🔴 MUST |
| **RD-UMA-02-012** | EXIF sanitizado | Metadatos EXIF deben eliminarse | 🔴 MUST |
| **RD-UMA-02-013** | Versionado inicial | version = 1 al crear | 🔴 MUST |
| **RD-UMA-02-014** | created_at inmutable | Fecha de creación no se modifica | 🔴 MUST |

---

## 9. Requisitos de Integración

### 9.1. APIs Consumidas

| API | Sistema | Método | Timeout | Fallback |
|-----|---------|--------|---------|----------|
| **SHUGO KAGI** | Autenticación | OIDC introspection | 500ms | 401 |
| **SHUGO TORII** | RBAC | REST | 500ms | 403 |
| **SHUGO KIZUNA** | ReBAC | GraphQL | 1000ms | 403 |
| **HITO** | Validación de equipo | REST | 500ms | 403 |
| **KIDŌ** | Offline sync | CRDTs | Async | Local storage |
| **KIZUSHI** | Sellado de eventos | gRPC | 1000ms | Buffer + retry |
| **NOTIFY** | Alertas de regularización | Event | Async | Best effort |
| **HOUSHI** | Validación de denuncias | REST | 2000ms | Skip si falla |
| **RESCUE** | Creación de ticket de emergencia | Event | Async | Best effort |

### 9.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Crear Equino NN** | POST | `/v1/equinos/nn` | OpenAPI 3.0 |
| **Consultar Equino NN** | GET | `/v1/equinos/nn/{id}` | OpenAPI 3.0 |
| **Listar Equinos NN** | GET | `/v1/equinos/nn` | OpenAPI 3.0 |
| **Regularizar Equino NN** | PATCH | `/v1/equinos/nn/{id}/regularizar` | OpenAPI 3.0 (UMA-03) |

### 9.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **EquinoNNCreado** | `uma.equinos.nn` | KIZUSHI, NOTIFY, RESCUE, HOUSHI |
| **AlertaRegularizacionPendiente** | `uma.alertas.regularizacion` | NOTIFY, HITO |
| **DeadlineRegularizacionVencido** | `uma.alertas.deadline` | NOTIFY, HITO, SENASA |

### 9.4. Eventos Consumidos

| Evento | Topic | Producer | Acción |
|--------|-------|----------|--------|
| **DenunciaCreada** | `houshi.denuncias` | HOUSHI | Vincular denuncia al equino NN |
| **EquipoRescateAsignado** | `rescue.equipos` | RESCUE | Actualizar equipo asignado |

### 9.5. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-02-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests | 🔴 MUST |
| **RI-UMA-02-002** | Circuit breaker en todas las integraciones | Todas las APIs externas DEBEN tener circuit breaker | 🔴 MUST |
| **RI-UMA-02-003** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar | 🔴 MUST |
| **RI-UMA-02-004** | Timeouts configurables | Todos los timeouts DEBEN ser configurables | 🟠 SHOULD |
| **RI-UMA-02-005** | Correlation ID propagation | El correlation_id DEBE propagarse | 🔴 MUST |
| **RI-UMA-02-006** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-02-007** | API versioning | Todas las APIs DEBEN soportar versionado | 🔴 MUST |
| **RI-UMA-02-008** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-02-009** | Bulkhead pattern | Cada integración DEBE tener pool aislado | 🟠 SHOULD |
| **RI-UMA-02-010** | Graceful degradation | Si integración opcional falla, UC continúa | 🟠 SHOULD |
| **RI-UMA-02-011** | Offline-first (KIDŌ) | Registro DEBE funcionar sin conectividad | 🔴 MUST |
| **RI-UMA-02-012** | Sync diferido | Datos DEBEN sincronizarse cuando hay conexión | 🔴 MUST |
| **RI-UMA-02-013** | Conflict resolution (CRDTs) | Conflictos DEBEN resolverse automáticamente | 🔴 MUST |
| **RI-UMA-02-014** | Local storage cifrado | Datos locales DEBEN cifrarse con SQLCipher | 🔴 MUST |

---

## 10. Requisitos de UI/UX

### 10.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Home Rescatista** | Punto de entrada con botón "Registro NN Rápido" | Quick Actions, Stats |
| **Cámara Reseña** | Captura de foto con guía de encuadre | Camera, guidelines |
| **Formulario Paso 1** | Descripción física (sexo, edad, capa) | Form inputs, validation |
| **Formulario Paso 2** | Ubicación generalizada + fecha | Location picker (generalized), date |
| **Formulario Paso 3** | Equipo de rescate + condición | Select, dropdown |
| **Formulario Paso 4** | Señas particulares + denuncia (opcional) | Textarea, checkbox |
| **Revisión** | Resumen de todos los datos | Summary card, edit links |
| **Success Screen** | Confirmación con código de caso | QR code, DID provisional |
| **Offline Queue** | Cola de sincronización pendiente | Queue list, sync button |

### 10.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-02-001** | Wizard de 4 pasos | El formulario DEBE usar wizard de 4 pasos | 🔴 MUST |
| **RUI-UMA-02-002** | Captura de foto nativa | La app DEBE usar cámara nativa del dispositivo | 🔴 MUST |
| **RUI-UMA-02-003** | Guía de encuadre | La cámara DEBE mostrar guía de encuadre | 🟠 SHOULD |
| **RUI-UMA-02-004** | Validación en tiempo real | Los campos DEBEN validarse on-blur | 🔴 MUST |
| **RUI-UMA-02-005** | Inline error messages | Los errores DEBEN mostrarse junto al campo | 🔴 MUST |
| **RUI-UMA-02-006** | Loading states | Cada acción DEBE tener feedback visual | 🔴 MUST |
| **RUI-UMA-02-007** | Skeleton screens | Durante carga, DEBEN mostrarse skeletons | 🟠 SHOULD |
| **RUI-UMA-02-008** | Undo capability | Tras éxito, DEBE haber opción de undo 30s | 🟠 SHOULD |
| **RUI-UMA-02-009** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-02-010** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-02-011** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-02-012** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-02-013** | Offline indicator | Si sin conexión, mostrar indicador claro | 🔴 MUST |
| **RUI-UMA-02-014** | Sync queue UI | Mostrar cola de sincronización pendiente | 🔴 MUST |
| **RUI-UMA-02-015** | QR code del DID | En success, mostrar QR para escaneo | 🟡 MAY |
| **RUI-UMA-02-016** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-02-017** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-02-018** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-02-019** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-02-020** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |
| **RUI-UMA-02-021** | Dark mode | Soporte para modo oscuro | 🟡 MAY |
| **RUI-UMA-02-022** | Haptic feedback | Vibración en acciones críticas (mobile) | 🟡 MAY |
| **RUI-UMA-02-023** | Voice input | Entrada por voz para señas particulares | 🟢 LOW |
| **RUI-UMA-02-024** | Auto-save | Guardado automático de borradores | 🟠 SHOULD |

---

## 11. Requisitos de Seguridad

### 11.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de identidad del rescatista | MFA + hardware token + device cert | 🔴 |
| **Tampering** | Alteración de foto de reseña | Hash SHA-512 + firma PQC | 🔴 |
| **Repudiation** | Rescatista niega haber registrado el equino | PQC signature + LTV + KIZUSHI WORM | 🔴 |
| **Information Disclosure** | Fuga de ubicación exacta del hallazgo | Generalización automática + EXIF stripping | 🔴 |
| **Denial of Service** | Ataques de fuerza bruta al endpoint | Rate limiting + WAF + circuit breaker | 🟠 |
| **Elevation of Privilege** | Actor sin permiso de rescate intenta registrar | RBAC + ABAC + ReBAC + OPA | 🔴 |

### 11.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-02-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-02-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-02-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-02-004** | RBAC check | Verificar permiso `uma:equino:create` con scope `rescue` | 🔴 MUST |
| **RS-UMA-02-005** | ABAC check | Verificar tenant isolation | 🔴 MUST |
| **RS-UMA-02-006** | ReBAC check | Verificar relación actor-equipo de rescate | 🟠 SHOULD |
| **RS-UMA-02-007** | SoD check | Verificar no conflicto de deberes | 🟠 SHOULD |
| **RS-UMA-02-008** | Input sanitization | Sanitizar todos los inputs contra XSS/SQLi | 🔴 MUST |
| **RS-UMA-02-009** | Rate limiting | 80 req/min por tenant | 🔴 MUST |
| **RS-UMA-02-010** | Request signing | Verificar firma del request (si aplica) | 🟠 SHOULD |
| **RS-UMA-02-011** | Response signing | Firmar respuesta con PQC | 🟠 SHOULD |
| **RS-UMA-02-012** | Audit logging | Loguear cada request en KIZUSHI | 🔴 MUST |
| **RS-UMA-02-013** | Anomaly detection | Detectar patrones sospechosos | 🟠 SHOULD |
| **RS-UMA-02-014** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-02-015** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-02-016** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-02-017** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-02-018** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-02-019** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-02-020** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |
| **RS-UMA-02-021** | EXIF sanitization | Eliminar metadatos EXIF de fotos | 🔴 MUST |
| **RS-UMA-02-022** | Location generalization | Nunca almacenar coordenadas exactas | 🔴 MUST |
| **RS-UMA-02-023** | Photo integrity | Hash SHA-512 + firma PQC en fotos | 🔴 MUST |
| **RS-UMA-02-024** | Device attestation | Verificar integridad del dispositivo (mobile) | 🟠 SHOULD |

---

## 12. Requisitos de Privacidad

### 12.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **DID provisional del equino** | 🟢 Público | Consentimiento | Permanente |
| **Código de caso NN** | 🟢 Público | Consentimiento | Permanente |
| **Foto de reseña** | 🟡 Confidencial | Consentimiento | 10 años |
| **Ubicación generalizada** | 🟡 Confidencial | Consentimiento | 5 años |
| **Descripción física** | 🟢 Público | Consentimiento | Permanente |
| **Equipo de rescate** | 🟡 Confidencial | Contrato | Duración relación + 7 años |
| **Denuncia asociada** | 🔴 Crítico | Legal Hold | Permanente |
| **Identidad de denunciante** | 🔴 Crítico | ZKP anonymity | Permanente (anonimizada) |

### 12.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-02-001** | Consentimiento granular | El actor DEBE tener consentimiento explícito | 🔴 MUST |
| **RP-UMA-02-002** | ZKP para anonimato de denunciante | Identidad de denunciante protegida con ZKP | 🔴 MUST |
| **RP-UMA-02-003** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-02-004** | Purpose limitation | Datos solo para fines declarados | 🔴 MUST |
| **RP-UMA-02-005** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-02-006** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-02-007** | Right to be forgotten support | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-02-008** | Right to access support | Soportar DSAR | 🔴 MUST |
| **RP-UMA-02-009** | Right to portability support | Soportar exportación JSON/FHIR/VC | 🟠 SHOULD |
| **RP-UMA-02-010** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-02-011** | Privacy impact assessment | DPIA completado para este UC | 🔴 MUST |
| **RP-UMA-02-012** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-02-013** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-02-014** | Publication Firewall | Sanitizar PII en perfiles públicos | 🔴 MUST |
| **RP-UMA-02-015** | Privacy by default | Visibilidad default = Restringido | 🔴 MUST |
| **RP-UMA-02-016** | EXIF sanitization | Eliminar metadatos EXIF de fotos | 🔴 MUST |
| **RP-UMA-02-017** | Location generalization | Nunca almacenar coordenadas exactas | 🔴 MUST |
| **RP-UMA-02-018** | Denunciante anonymity | Proteger identidad de denunciante | 🔴 MUST |

---

## 13. Requisitos de Compliance

### 13.1. Matriz de Compliance

| Regulación | Artículo | Requisito | Implementación | Verificación |
|------------|----------|-----------|----------------|--------------|
| **GDPR** | Art. 5 | Principios de tratamiento | Data minimization, purpose limitation | DPO audit |
| **GDPR** | Art. 6 | Base legal | Consentimiento + contrato | Legal review |
| **GDPR** | Art. 9 | Datos sensibles | Consentimiento explícito | Consent tracking |
| **GDPR** | Art. 25 | Privacy by Design | EXIF stripping, location generalization | Security audit |
| **GDPR** | Art. 30 | ROPA | Registro en ROPA | DPO audit |
| **GDPR** | Art. 32 | Seguridad | AES-256-GCM, TLS 1.3 | Pen test |
| **Ley 25.326** | Art. 5 | Principios | Equivalentes GDPR | Legal audit AR |
| **Ley 25.326** | Art. 14 | Derechos ARCO | DSAR implementation | DPO audit |
| **Ley 14.346** | Art. 3 | Bienestar animal | Identificación obligatoria | SENASA integration |
| **Ley 14.346** | Art. 5 | Denuncias | Vinculación con HOUSHI | Legal review |
| **SENASA** | Res. 211/2019 | Identificación equina | Regularización en 90 días | Integration test |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **W3C DID** | Core 1.0 | Identidad descentralizada | DID generation + resolution | W3C compliance |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **RFC 3161** | — | Timestamp | TSA integration | Crypto audit |

### 13.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-02-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-02-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-02-003** | Ley 14.346 compliance | Cumplir bienestar animal | 🔴 MUST |
| **RC-UMA-02-004** | W3C DID compliance | DID generado según W3C standard | 🔴 MUST |
| **RC-UMA-02-005** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-02-006** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-02-007** | RFC 3161 timestamp compliance | Timestamp de TSA confiable | 🔴 MUST |
| **RC-UMA-02-008** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-02-009** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-02-010** | DPIA completed | DPIA aprobado por DPO | 🔴 MUST |
| **RC-UMA-02-011** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-02-012** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-02-013** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-02-014** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |
| **RC-UMA-02-015** | Deadline regularización | 90 días según SENASA | 🔴 MUST |
| **RC-UMA-02-016** | Denunciante protection | Anonimato con ZKP | 🔴 MUST |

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
| **CON-11** | Foto obligatoria para equinos NN | Requiere cámara en dispositivo |
| **CON-12** | Offline-first obligatorio | Requiere KIDŌ engine |

### 14.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | Rescatistas tienen dispositivos con cámara | Research con 10 santuarios | Fallback a descripción textual |
| **ASM-02** | Los santuarios aceptarán regularizar en 90 días | User research | Sanciones de SENASA |
| **ASM-03** | KIDŌ soporta operación offline completa | PoC en sprint 1 | Rediseño de sync strategy |
| **ASM-04** | CRDTs resuelven conflictos de sync | PoC en sprint 2 | Fallback a last-write-wins |
| **ASM-05** | PQC libraries (liboqs) son estables | Audit de código + testing | Fallback a classical crypto |
| **ASM-06** | El equipo tiene expertise en DDD y Event Sourcing | Hiring + training | Rediseño |
| **ASM-07** | Los reguladores aceptarán evidencia digital | Legal review | Rediseño de compliance |
| **ASM-08** | La infraestructura AWS soporta multi-region | PoC | Single-region fallback |
| **ASM-09** | Los rescatistas aceptarán MFA hardware | User research | Fallback a TOTP |
| **ASM-10** | Las fotos de reseña son suficientes para identificación | ML model validation | Requerir más fotos |

---

## 15. Dependencias

### 15.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **KIDŌ (offline-first)** | Sync | 🔴 Sí | Online-only mode |
| **NOTIFY (alertas)** | Async | 🟢 No | Best effort |
| **HOUSHI (denuncias)** | Legal | 🟡 No | Skip si falla |
| **RESCUE (operativos)** | Operaciones | 🟡 No | Crear ticket manual |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |
| **S3 WORM** | Storage | 🔴 Sí | Ninguno |

### 15.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **SENASA** | Regularización | 🟠 Alta | Flag para verificación posterior |
| **TSA Provider** | Timestamp | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | Key management | 🔴 Crítica | On-prem HSM |
| **Camera API (mobile)** | Foto | 🔴 Crítica | Descripción textual |
| **GPS API (mobile)** | Ubicación | 🟠 Alta | Ingreso manual |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | Un rescatista autenticado puede registrar un equino NN con foto obligatoria | E2E test |
| **AC-02** | El sistema genera un DID provisional único para cada equino NN | Integration test |
| **AC-03** | El sistema genera un código de caso NN único (`NN-YYYY-NNNNN`) | Integration test |
| **AC-04** | El sistema sanitiza EXIF de la foto automáticamente | Security test |
| **AC-05** | El sistema generaliza la ubicación (nunca coordenadas exactas) | Privacy test |
| **AC-06** | El sistema asigna estado vital `NN` al equino | Integration test |
| **AC-07** | El sistema calcula deadline de regularización (90 días) | Integration test |
| **AC-08** | El sistema emite evento `EquinoNNCreado` sellado con PQC | Integration test |
| **AC-09** | El sistema programa alertas de regularización (30d, 7d, 0d, +7d) | Integration test |
| **AC-10** | El sistema retorna HTTP 201 con `EquinoNNResponse` completo | Integration test |
| **AC-11** | El sistema soporta registro offline (KIDŌ) | Integration test |
| **AC-12** | El sistema soporta vinculación con denuncia HOUSHI | Integration test |
| **AC-13** | El sistema rechaza fotos con formato inválido | Integration test |
| **AC-14** | El sistema rechaza descripciones físicas incompletas | Integration test |
| **AC-15** | El sistema soporta idempotency (mismo key = misma respuesta) | Integration test |
| **AC-16** | El sistema soporta dry-run mode | Integration test |

### 16.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 < 300ms bajo carga normal | Load test |
| **AC-NF-02** | Throughput > 80 req/s sostenido | Stress test |
| **AC-NF-03** | Disponibilidad > 99.99% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 90% | Usability test |
| **AC-NF-08** | NPS > 50 en beta testing | Survey |
| **AC-NF-09** | 100% de fotos con EXIF sanitizado | Security test |
| **AC-NF-10** | 100% de ubicaciones generalizadas | Privacy test |
| **AC-NF-11** | Funcionamiento offline completo | Offline test |
| **AC-NF-12** | Sync automático cuando hay conexión | Integration test |

### 16.3. Definition of Done (DoD) del UC

Un UC UMA-02 está "Done" cuando:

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
- [ ] Offline-first validado con KIDŌ
- [ ] EXIF sanitization validado
- [ ] Location generalization validado

---

## 17. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Regularización de NN a identificado | Es UC separado | UMA-03 |
| Historia clínica del equino | Otro motor | VITA |
| Operativo de rescate completo | Otro motor | RESCUE |
| Proceso de adopción | Otro motor | MATCH |
| Genealogía avanzada | Otro UC | UMA-11 |
| Pasaporte de Vida (VC completo) | Otro UC | UMA-17 |
| Transiciones de estado | Otro UC | UMA-18 |
| Legal Hold | Otro UC | UMA-20 |
| Notificaciones | Otro motor | NOTIFY |
| Portal público | Otro motor | OMOTE |
| Integración SENASA/Stud Books | Otro motor | TSUNAGU |
| Gestión de equipos de rescate | Otro motor | RESCUE |
| Gestión de denuncias | Otro motor | HOUSHI |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-001: Identidad única y verificable para cada equino |
| **Stakeholder need** | SN-002: Rescatistas necesitan registrar equinos sin identificación |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rules** | BR-UMA-008, BR-UMA-012, BR-UMA-034, BR-UMA-036, BR-UMA-040 |
| **UC ID** | UMA-02 (en `04_Master_UC_Registry.md`) |

### 18.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos/nn` (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `EquinoNNCreado` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Equino` (estado NN), `FotoReseña`, `UbicacionGeneralizada` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-02-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; Ley 14.346; SENASA Res. 211/2019 |
| **ADRs** | ADR-UMA-02-001 a ADR-UMA-02-007 |
| **Riesgos** | RISK-TECH-002, RISK-SEC-002, RISK-DEP-001 |

### 18.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| **RF-001** | POST /v1/equinos/nn | — | FotoReseña | UMA-02-T-U-01 | — |
| **RF-025** | POST /v1/equinos/nn | EquinoNNCreado | DID (provisional) | UMA-02-T-U-08 | W3C DID |
| **RF-042** | POST /v1/equinos/nn | EquinoNNCreado | — | UMA-02-T-I-08 | — |
| **RF-050** | POST /v1/equinos/nn | EquinoNNCreado | FirmaHibrida | UMA-02-T-I-10 | NIST FIPS 204 |
| **RF-057** | POST /v1/equinos/nn | AlertaRegularizacionPendiente | — | UMA-02-T-I-12 | BR-UMA-012 |
| **RNF-001** | POST /v1/equinos/nn | — | — | UMA-02-T-P-01 | SLA |
| **RNF-029** | POST /v1/equinos/nn | — | — | UMA-02-T-S-01 | SOC 2 |

---

## 19. ADRs del UC

### 19.1. ADR-UMA-02-001: DID Provisional con Prefijo "nn"

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN necesitan identidad digital desde el registro, pero su DID debe distinguirse de los equinos identificados hasta la regularización.
- **Decisión:** Usar formato `did:hayate:nn:{uuid-v4}` para DIDs provisionales, que se convierten en `did:hayate:{uuid}` al regularizar (UMA-03).
- **Consecuencias:**
  - ✅ Identidad digital desde el día 1
  - ✅ Distinción clara entre NN e identificados
  - ✅ Transición suave a DID definitivo
  - ⚠️ Requiere migración de DID en regularización
  - ⚠️ Sistemas externos deben manejar ambos formatos
  - ⚠️ Complejidad de resolución de DIDs

### 19.2. ADR-UMA-02-002: Foto de Reseña Obligatoria con EXIF Sanitization

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN no tienen identificadores oficiales; la foto es la principal forma de identificación visual.
- **Decisión:** Hacer la foto obligatoria y sanitizar automáticamente todos los metadatos EXIF.
- **Consecuencias:**
  - ✅ Identificación visual confiable
  - ✅ Privacidad protegida (sin ubicación exacta)
  - ✅ Cumplimiento de privacy by design
  - ⚠️ Requiere cámara en dispositivo
  - ⚠️ Overhead de procesamiento de EXIF
  - ⚠️ Posible resistencia de rescatistas

### 19.3. ADR-UMA-02-003: Ubicación Generalizada Automáticamente

- **Estado**: ✅ Accepted
- **Contexto:** La ubicación exacta del hallazgo puede poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Generalizar automáticamente a ciudad/región, nunca almacenar coordenadas exactas.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización
  - ⚠️ Posible frustración de rescatistas

### 19.4. ADR-UMA-02-004: Deadline de Regularización de 90 Días con Alertas Escalonadas

- **Estado**: ✅ Accepted
- **Contexto:** La Ley 14.346 y SENASA requieren identificación de equinos; los NN deben regularizarse en plazo razonable.
- **Decisión:** Establecer deadline de 90 días con alertas escalonadas (30d, 7d, 0d, +7d) y escalamiento a autoridades.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Posible sobrecarga de alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Escalamiento a autoridades puede ser sensible

### 19.5. ADR-UMA-02-005: Offline-First con KIDŌ para Rescatistas

- **Estado**: ✅ Accepted
- **Contexto:** Los rescatistas operan en zonas rurales sin conectividad; necesitan registrar equinos NN inmediatamente.
- **Decisión:** Implementar registro offline-first con KIDŌ, sync diferido cuando hay conexión.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente (SQLCipher)
  - ✅ Sync automático cuando hay conexión
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere KIDŌ engine

### 19.6. ADR-UMA-02-006: Código de Caso NN con Formato Secuencial

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN necesitan un código de caso legible para seguimiento manual y regulatorio.
- **Decisión:** Usar formato `NN-YYYY-NNNNN` con número secuencial por año.
- **Consecuencias:**
  - ✅ Legible para humanos
  - ✅ Fácil seguimiento manual
  - ✅ Compatible con sistemas legacy
  - ⚠️ Requiere generador de secuencias
  - ⚠️ Posibles colisiones en multi-region
  - ⚠️ Necesita reset anual

### 19.7. ADR-UMA-02-007: Vinculación Opcional con Denuncias HOUSHI

- **Estado**: ✅ Accepted
- **Contexto:** Algunos equinos NN vienen de operativos de rescate con denuncias de maltrato asociadas.
- **Decisión:** Hacer la vinculación con denuncias opcional, pero activar Legal Hold automático si se vincula.
- **Consecuencias:**
  - ✅ Trazabilidad legal completa
  - ✅ Protección de evidencia
  - ✅ Integración con HOUSHI
  - ⚠️ Complejidad de integración
  - ⚠️ Legal Hold puede bloquear operaciones
  - ⚠️ Requiere coordinación con HOUSHI

---

## 20. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA02-001** | Rescatistas no toman foto de calidad | 4 | 3 | 12 | Guía de encuadre + validación de calidad | UX Lead |
| **RISK-UMA02-002** | EXIF sanitization falla y filtra ubicación | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-UMA02-003** | Generalización de ubicación demasiado agresiva | 3 | 3 | 9 | Algoritmo configurable + review manual | Product Owner |
| **RISK-UMA02-004** | Deadline de regularización no se respeta | 4 | 4 | 16 | Alertas escalonadas + escalamiento a SENASA | Product Owner |
| **RISK-UMA02-005** | Sync offline falla y se pierden datos | 2 | 5 | 10 | CRDTs + local backup + retry logic | KIDŌ Lead |
| **RISK-UMA02-006** | Código de caso NN tiene colisiones | 2 | 4 | 8 | Secuencia distribuida + validación | DBA Lead |
| **RISK-UMA02-007** | Rescatistas resisten MFA hardware | 3 | 3 | 9 | Fallback a TOTP + training | Security Lead |
| **RISK-UMA02-008** | Foto obligatoria bloquea registros en campo | 3 | 4 | 12 | Fallback a descripción textual + foto posterior | Product Owner |
| **RISK-UMA02-009** | Legal Hold activa bloquea operaciones legítimas | 2 | 4 | 8 | Review manual + SLA de resolución | Legal Counsel |
| **RISK-UMA02-010** | CRDTs no resuelven conflictos correctamente | 3 | 4 | 12 | Testing exhaustivo + fallback a manual | KIDŌ Lead |

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (CRUD + validación)** | L (Large) | 80 RFs, múltiples integraciones |
| **Domain Model (Equino NN)** | M (Medium) | Entidades y VOs ya definidos |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM |
| **Frontend (wizard 4 pasos + cámara)** | L (Large) | UI compleja con captura de foto |
| **Offline-first (KIDŌ integration)** | XL (Extra Large) | CRDTs + SQLCipher + sync |
| **Testing (unit + integration + E2E)** | L (Large) | 80 RFs + 71 RNFs |
| **Security (EXIF, location, PQC)** | M (Medium) | Reutiliza patrones de UMA-01 |
| **Privacy (generalization, anonymization)** | M (Medium) | Reutiliza HITO |
| **Documentation** | S (Small) | Plantillas existentes |
| **TOTAL** | **XXL (Extra Extra Large)** | Sprint 1-4 (8 semanas) |

### 21.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 60 | 12 stories de 5 pts promedio |
| Frontend | 45 | 9 stories (incluye cámara) |
| Offline-first (KIDŌ) | 40 | 8 stories |
| Testing | 45 | 9 stories |
| Security/Privacy | 25 | 5 stories |
| Documentation | 10 | 2 stories |
| **TOTAL** | **225** | ~11 sprints con equipo de 6 devs |

### 21.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + unit tests |
| **Sprint 2** | 2 semanas | Backend completo + integration tests |
| **Sprint 3** | 2 semanas | Frontend wizard + cámara + E2E tests |
| **Sprint 4** | 2 semanas | Offline-first (KIDŌ) + sync |
| **Sprint 5** | 2 semanas | Security, privacy, performance, UAT |
| **TOTAL** | **10 semanas** | UC listo para producción |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (equino identificado) |
| `01_EPIC_Domain_Model.md` | Entidades usadas |
| `02_Equine_Lifecycle_State_Model.md` | Estado NN |
| `03_Business_Rules_Catalog.md` | Reglas aplicadas (BR-UMA-008, 012, 034, 036, 040) |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | Contrato de API |
| `07_Domain_Events_Contract.md` | Evento EquinoNNCreado |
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
| **Ley 14.346** | http://www.sai.gob.ar/ | Bienestar animal Argentina |
| **SENASA Res. 211/2019** | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR** | https://gdpr.eu/ | Protección de datos |
| **WCAG 2.1** | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-02 con 80 RFs, 71 RNFs, 14 RDs, 14 RIs, 24 RUIs, 24 RSs, 18 RPs, 16 RCs, pre/postcondiciones, actores, 6 flujos alternativos, 19 flujos de excepción, trazabilidad, 7 ADRs, 10 riesgos, estimación de esfuerzo y referencias cruzadas |

---

## 24. Anexos

- **Anexo A:** JSON Schema del Request (CrearEquinoNNRequest)
- **Anexo B:** JSON Schema del Response (EquinoNNResponse)
- **Anexo C:** CloudEvent Schema (EquinoNNCreado)
- **Anexo D:** OPA/Rego Policy (uma:equino:create con scope rescue)
- **Anexo E:** Wireframe del Wizard (4 pasos + cámara)
- **Anexo F:** Matriz de Trazabilidad completa del UC
- **Anexo G:** Glosario de términos específicos del UC
- **Anexo H:** Referencias a estándares ISO/IEC aplicables
- **Anexo I:** Guía de Encuadre para Foto de Reseña
- **Anexo J:** Algoritmo de Generalización de Ubicación
- **Anexo K:** Política de Alertas de Regularización
- **Anexo L:** Protocolo de Sync Offline (KIDŌ)

---

<div align="center">
<i>馬 — "Caballo" — El primer paso para dar identidad a un equino rescatado en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-02. Acceso obligatorio para Product Owners, Tech Leads, QA Leads y auditores.</i>
</div>