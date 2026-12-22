# 01_Requirements_Specification — Especificación de Requisitos del Caso de Uso UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Tech Leads, QA Leads, Security Engineers, DPO, Legal Counsel, Compliance Officers y auditores de calidad  
> **Estándar de Referencia:** IEEE 830 / ISO/IEC/IEEE 29148 (Software Requirements Specification), ISO/IEC 25010 (Quality Models), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, W3C DID Core  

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

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-06: Registrar Nacimiento**. Es el contrato formal entre negocio, desarrollo, QA, seguridad, legal y compliance para la implementación de este UC, que constituye el **punto de entrada genealógico** del ecosistema HAYATE.

A diferencia de los UCs anteriores (UMA-01: creación con ID, UMA-02: creación NN, UMA-03: regularización, UMA-04: gestión CRUD, UMA-05: detección de duplicados), este UC se enfoca en el **registro de nacimientos** con particularidades críticas:

- **Registro de nacimiento** de nuevos equinos con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores** al nacer (microchip, UELN provisional)
- **Validación de información genealógica** con stud books
- **Verificación de parentesco** mediante DNA (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración con UMA-05** para detección de duplicados en nacimientos
- **Integración con UMA-11** para gestión de genealogía
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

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
| **UX Designer** | Validar requisitos de interfaz |
| **Auditores** | Verificar trazabilidad y cumplimiento |

### 1.4. Convenciones del Documento

| Convención | Significado |
|------------|-------------|
| **RF-UMA-06-XXX** | Requisito Funcional del UC UMA-06 |
| **RNF-UMA-06-XXX** | Requisito No Funcional del UC UMA-06 |
| **RD-UMA-06-XXX** | Requisito de Datos del UC UMA-06 |
| **RI-UMA-06-XXX** | Requisito de Integración del UC UMA-06 |
| **RUI-UMA-06-XXX** | Requisito de UI/UX del UC UMA-06 |
| **RS-UMA-06-XXX** | Requisito de Seguridad del UC UMA-06 |
| **RP-UMA-06-XXX** | Requisito de Privacidad del UC UMA-06 |
| **RC-UMA-06-XXX** | Requisito de Compliance del UC UMA-06 |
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
| **UELN** | Universal Equine Life Number |
| **DNA** | Deoxyribonucleic Acid (verificación de parentesco) |
| **Stud Book** | Registro genealógico oficial de una raza |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria (AR) |
| **SLA / SLO / SLI** | Service Level Agreement / Objective / Indicator |
| **TTL** | Time To Live |
| **p50 / p95 / p99** | Percentiles de latencia |
| **MUST / SHOULD / MAY** | Obligatoriedad según RFC 2119 |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-06: Registrar Nacimiento** es el **punto de entrada genealógico** del ecosistema HAYATE. Su propósito es **registrar el nacimiento** de nuevos equinos con información genealógica completa, vinculándolos con sus padres verificados y asignándoles identificadores únicos desde el momento del nacimiento.

El UC es responsable de:

1. **Registrar información básica** del nacimiento (fecha, lugar, sexo, raza)
2. **Vincular con padres** (madre y padre verificados en el sistema)
3. **Asignar identificadores provisionales** (UELN provisional, código de caso)
4. **Validar información genealógica** con stud books oficiales
5. **Verificar parentesco mediante DNA** (opcional pero recomendado)
6. **Emitir certificado de nacimiento** con validez legal y firma PQC
7. **Notificar a organismos regulatorios** (SENASA, stud books)
8. **Integrar con UMA-05** para detección de duplicados en nacimientos
9. **Integrar con UMA-11** para gestión de genealogía
10. **Mantener audit trail** completo del registro
11. **Emitir eventos de dominio** para trazabilidad (`NacimientoRegistrado`, `CertificadoEmitido`, `GenealogiaValidada`)
12. **Sellar cambios** con firma PQC + LTV en KIZUSHI
13. **Notificar a stakeholders** sobre el nuevo registro
14. **Cumplir estándares** ISO 11784/11785, UELN, SENASA, Ley 14.346

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Registro oficial de nacimientos con validez legal |
| **Para el Equino** | Identidad única desde el nacimiento con genealogía verificada |
| **Para el Propietario** | Certificado de nacimiento con información genealógica completa |
| **Para el Regulador** | Cumplimiento de Ley 14.346 (registro de nacimientos) |
| **Para HAYATE** | Base genealógica para Pasaporte de Vida y gestión de ciclo de vida |
| **Para Stud Books** | Información genealógica verificada para registros oficiales |

### 2.3. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Primary (core business) |
| **Complejidad** | Alta (genealogía + validación + certificación) |
| **Frecuencia de uso** | Media (según temporada de nacimientos) |
| **Prioridad MVP** | 🟠 Alta |
| **Fase** | Fase 1: Fundación (Sprint 6-7) |
| **Actor principal** | Coordinador de Santuario / Veterinario |
| **Actores secundarios** | KIZUSHI, SHUGO, NOTIFY, UMA-05, UMA-11, SENASA, Stud Books |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Propósito** | Crear ID | Crear NN | Regularizar | Gestionar IDs | Detectar duplicados | **Registrar nacimiento** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | **Create + Validate + Certify** |
| **Genealogía** | No | No | No | No | No | **Sí (core)** |
| **Certificación** | No | No | No | No | No | **Sí (certificado nacimiento)** |
| **Validación DNA** | No | No | No | No | No | **Sí (opcional)** |
| **Integración Stud Books** | No | No | Sí | Sí | Sí | **Sí (validación genealógica)** |
| **Integración UMA-05** | No | No | No | Sí | — | **Sí (detección duplicados)** |
| **Integración UMA-11** | No | No | No | No | No | **Sí (genealogía)** |
| **Complejidad** | Alta | Media-Alta | Muy Alta | Alta | Muy Alta | **Alta** |

### 2.5. Resumen Visual del UC

```plantuml
@startuml UC06_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Visión General — UMA-06: Registrar Nacimiento (疾風)

actor "Coordinador\nSantuario" as Coord
actor "Veterinario" as Vet
actor "Propietario" as Prop

rectangle "Sistema HAYATE\n(UMA-06 Engine)" as System {
    usecase "Registrar Información\nde Nacimiento" as UC1
    usecase "Vincular con Padres\nVerificados" as UC2
    usecase "Asignar Identificadores\nProvisionales" as UC3
    usecase "Validar Genealogía\ncon Stud Books" as UC4
    usecase "Verificar Parentesco\nmediante DNA" as UC5
    usecase "Emitir Certificado\nde Nacimiento" as UC6
    usecase "Notificar a Organismos\nRegulatorios" as UC7
    usecase "Detectar Duplicados\n(UMA-05)" as UC8
    usecase "Gestionar Genealogía\n(UMA-11)" as UC9
    usecase "Mantener Audit Trail" as UC10
    usecase "Emitir Eventos de\nDominio" as UC11
    usecase "Sellar con PQC + LTV" as UC12
}

actor "KIZUSHI" as KIZUSHI
actor "SHUGO" as SHUGO
actor "NOTIFY" as NOTIFY
actor "UMA-05" as UMA05
actor "UMA-11" as UMA11
actor "SENASA" as SENASA
actor "Stud Books" as StudBooks

Coord --> UC1 : "Registra nacimiento"
Coord --> UC2 : "Vincula padres"
Vet --> UC5 : "Verifica DNA"
Prop --> UC6 : "Solicita certificado"

UC1 --> UC3 : "Asigna IDs"
UC1 --> UC4 : "Valida genealogía"
UC2 --> UC4 : "Valida padres"
UC4 --> StudBooks : "Consulta stud books"
UC5 --> UC4 : "Confirma parentesco"
UC1 --> UC8 : "Detecta duplicados"
UC8 --> UMA05 : "Integración"
UC2 --> UC9 : "Gestiona genealogía"
UC9 --> UMA11 : "Integración"
UC6 --> UC10 : "Registra en audit"
UC10 --> UC11 : "Emite eventos"
UC11 --> UC12 : "Sella"
UC12 --> KIZUSHI : "WORM storage"
UC6 --> UC7 : "Notifica"
UC7 --> NOTIFY : "Envía"
UC7 --> SENASA : "Notifica"
UC7 --> StudBooks : "Notifica"

note right of UC4
  **Validación Genealógica:**
  - Consulta stud books oficiales
  - Verifica pureza de raza
  - Valida líneas de sangre
end note

note right of UC5
  **Verificación DNA:**
  - Opcional pero recomendado
  - Confirma parentesco biológico
  - Realizada por veterinario
end note

note right of UC6
  **Certificado de Nacimiento:**
  - Validez legal
  - Firma PQC + LTV
  - Información genealógica completa
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Coordinador de Santuario** | Responsable del registro de nacimientos en el santuario | OAuth 2.0 + MFA | `uma:nacimiento:register`, `uma:nacimiento:read` |
| **Veterinario** | Profesional que verifica parentesco mediante DNA | OAuth 2.0 + MFA + KYC | `uma:nacimiento:verify_dna`, `uma:nacimiento:read` |
| **Propietario** | Dueño legal del equino que solicita certificado | OAuth 2.0 + MFA | `uma:nacimiento:request_certificate`, `uma:nacimiento:read` |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **KIZUSHI** | Motor interno | Sellado de eventos con PQC + LTV, audit trail | Por cada registro |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **NOTIFY** | Motor interno | Notificaciones a stakeholders | Por registro |
| **UMA-05** | UC interno | Detección de duplicados en nacimientos | Por registro |
| **UMA-11** | UC interno | Gestión de genealogía | Por registro |
| **SENASA** | Sistema externo | Notificación de nacimiento | Por registro |
| **Stud Books** | Sistema externo | Validación genealógica | Por registro |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Web (desktop) para registro, Mobile para veterinario en campo |
| **Conectividad** | Online obligatorio (validación con stud books) |
| **Ubicación** | Santuario, clínica veterinaria, oficina del propietario |
| **Horario** | 24/7 para registro, horario laboral para validación DNA |
| **Idioma** | es-AR (primario), en-US, pt-BR (Fase 2) |
| **Volumen esperado** | ~500 nacimientos/año en Fase 1, ~5000 en Fase 3 |
| **Tasa de validación DNA** | ~30% de nacimientos con verificación DNA |
| **Tasa de validación stud book** | ~95% de nacimientos con validación exitosa |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene permisos adecuados | OPA policy evaluation |
| **PRE-03** | La madre está registrada en el sistema con estado "Activo" | Database query |
| **PRE-04** | El padre está registrado en el sistema con estado "Activo" | Database query |
| **PRE-05** | Los padres tienen identificadores verificados | Validation check |
| **PRE-06** | El sistema KIZUSHI está disponible | Health check |
| **PRE-07** | Los stud books están accesibles | Integration health check |
| **PRE-08** | SENASA API está disponible | Integration health check |
| **PRE-09** | UMA-05 está operativo para detección de duplicados | Integration health check |
| **PRE-10** | UMA-11 está operativo para gestión de genealogía | Integration health check |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | El nacimiento está registrado con información completa | Database check |
| **POST-02** | El equino nacido tiene identificadores provisionales asignados | Database check |
| **POST-03** | La genealogía está validada con stud books | Validation check |
| **POST-04** | El parentesco está verificado (si DNA fue realizado) | DNA validation |
| **POST-05** | El certificado de nacimiento está emitido y sellado | Certificate check |
| **POST-06** | Los organismos regulatorios fueron notificados | Notification log |
| **POST-07** | Los eventos de dominio fueron emitidos y sellados | Kafka + KIZUSHI check |
| **POST-08** | El audit trail está completo e inmutable | KIZUSHI WORM check |
| **POST-09** | La genealogía está registrada en UMA-11 | Database check |
| **POST-10** | No hay duplicados detectados por UMA-05 | UMA-05 validation |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | Madre no encontrada o no activa | Rollback + error message |
| **FAIL-02** | Padre no encontrado o no activo | Rollback + error message |
| **FAIL-03** | Stud book no disponible | Fallback a validación manual |
| **FAIL-04** | SENASA API no disponible | Fallback a notificación diferida |
| **FAIL-05** | KIZUSHI no disponible | Buffer local + retry + DLQ |
| **FAIL-06** | UMA-05 detecta duplicado | Bloqueo de registro + notificación |
| **FAIL-07** | DNA verification falla | Registro sin verificación DNA |
| **FAIL-08** | Certificate emission falla | Retry + fallback a certificado temporal |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal: Registro de Nacimiento Completo

**Descripción:** Secuencia ideal para registrar un nacimiento con información genealógica completa, validación de stud books, verificación DNA, emisión de certificado y notificaciones.

**Actor Principal:** Coordinador de Santuario

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-10 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Coordinador | — | Inicia proceso de registro de nacimiento |
| 2 | — | Sistema | Valida autenticación del coordinador con SHUGO |
| 3 | — | Sistema | Valida permisos de registro |
| 4 | Coordinador | — | Ingresa información básica del nacimiento: |
|   |   |   | - Fecha de nacimiento |
|   |   |   | - Lugar de nacimiento |
|   |   |   | - Sexo del potro |
|   |   |   | - Raza |
|   |   |   | - Color/capa |
|   |   |   | - Características distintivas |
| 5 | — | Sistema | Valida formato de fecha (no futura, no < 1950) |
| 6 | Coordinador | — | Selecciona madre de lista de equinos activos |
| 7 | — | Sistema | Valida que madre está activa y tiene identificadores verificados |
| 8 | Coordinador | — | Selecciona padre de lista de equinos activos |
| 9 | — | Sistema | Valida que padre está activo y tiene identificadores verificados |
| 10 | — | Sistema | Valida compatibilidad de razas (si aplica) |
| 11 | — | Sistema | Integra con UMA-05 para detectar duplicados |
| 12 | — | UMA-05 | Ejecuta detección de duplicados |
| 13 | — | Sistema | Si duplicado detectado → bloquea registro |
| 14 | — | Sistema | Asigna UELN provisional |
| 15 | — | Sistema | Asigna código de caso único |
| 16 | — | Sistema | Crea registro de nacimiento en BD |
| 17 | — | Sistema | Crea entrada en audit trail |
| 18 | — | Sistema | Integra con UMA-11 para registrar genealogía |
| 19 | — | UMA-11 | Registra relación padre-madre-hijo |
| 20 | — | Sistema | Valida genealogía con stud books |
| 21 | — | Stud Books | Retorna validación de pureza de raza |
| 22 | — | Sistema | Si validación exitosa → continúa |
| 23 | — | Sistema | Si validación falla → marca como "pendiente de validación manual" |
| 24 | Veterinario | — | (Opcional) Realiza verificación DNA |
| 25 | — | Laboratorio DNA | (Opcional) Retorna resultado de verificación |
| 26 | — | Sistema | (Opcional) Actualiza registro con verificación DNA |
| 27 | — | Sistema | Emite certificado de nacimiento |
| 28 | — | Sistema | Sella certificado con PQC + LTV |
| 29 | — | KIZUSHI | Almacena certificado en WORM |
| 30 | — | Sistema | Emite evento `NacimientoRegistrado` |
| 31 | — | Sistema | Emite evento `CertificadoEmitido` |
| 32 | — | Sistema | Emite evento `GenealogiaValidada` |
| 33 | — | Sistema | Sella eventos con PQC + LTV |
| 34 | — | Sistema | Notifica a SENASA el nacimiento |
| 35 | — | SENASA | Confirma recepción de notificación |
| 36 | — | Sistema | Notifica a stud books el nacimiento |
| 37 | — | Stud Books | Confirman recepción de notificación |
| 38 | — | Sistema | Notifica al propietario |
| 39 | — | Sistema | Notifica al coordinador |
| 40 | — | Sistema | Retorna HTTP 201 Created con certificado |
| 41 | — | Sistema | Incrementa métricas |
| 42 | — | Sistema | Loguea operación en KIZUSHI audit trail |

**Postcondiciones:** Todas las postcondiciones POST-01 a POST-10 cumplidas.

### 5.2. Flujo Alternativo 1: Registro sin Verificación DNA

**Condición:** Veterinario no realiza verificación DNA.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-23 | — | — | (Mismos pasos que flujo principal) |
| 24 | — | Sistema | Omite verificación DNA |
| 25 | — | Sistema | Marca registro como "sin verificación DNA" |
| 26-42 | — | — | (Continúa con flujo principal desde paso 27) |

**Postcondiciones:** POST-01 a POST-09 cumplidas, POST-04 no aplica.

### 5.3. Flujo Alternativo 2: Validación Genealógica Pendiente

**Condición:** Stud book no valida genealogía automáticamente.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-20 | — | — | (Mismos pasos que flujo principal) |
| 21 | — | Stud Books | Retorna "pendiente de validación manual" |
| 22 | — | Sistema | Marca registro como "genealogía pendiente" |
| 23 | — | Sistema | Crea ticket de validación manual |
| 24-42 | — | — | (Continúa con flujo principal desde paso 24) |

**Postcondiciones:** POST-01 a POST-03 (parcial), POST-04 a POST-10 cumplidas.

### 5.4. Flujo Alternativo 3: Certificado Temporal

**Condición:** Emisión de certificado permanente falla.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-26 | — | — | (Mismos pasos que flujo principal) |
| 27 | — | Sistema | Intenta emitir certificado permanente |
| 28 | — | Sistema | Falla en emisión |
| 29 | — | Sistema | Emite certificado temporal con validez de 30 días |
| 30 | — | Sistema | Crea job para reintentar emisión permanente |
| 31-42 | — | — | (Continúa con flujo principal desde paso 30) |

**Postcondiciones:** POST-01 a POST-03, POST-05 (parcial), POST-06 a POST-10 cumplidas.

### 5.5. Flujos de Excepción

#### 5.5.1. Excepción 1: Madre No Encontrada o No Activa

**Condición:** Madre seleccionada no existe o no está en estado "Activo".

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-6 | — | — | (Mismos pasos que flujo principal) |
| 7 | — | Sistema | Detecta que madre no está activa |
| 8 | — | Sistema | Retorna HTTP 400 Bad Request |
| 9 | — | Sistema | Mensaje: "La madre debe estar en estado Activo" |
| 10 | — | Sistema | Loguea intento en KIZUSHI |

**Postcondiciones:** Ninguna postcondición de éxito cumplida.

#### 5.5.2. Excepción 2: Padre No Encontrado o No Activo

**Condición:** Padre seleccionado no existe o no está en estado "Activo".

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-8 | — | — | (Mismos pasos que flujo principal) |
| 9 | — | Sistema | Detecta que padre no está activo |
| 10 | — | Sistema | Retorna HTTP 400 Bad Request |
| 11 | — | Sistema | Mensaje: "El padre debe estar en estado Activo" |
| 12 | — | Sistema | Loguea intento en KIZUSHI |

**Postcondiciones:** Ninguna postcondición de éxito cumplida.

#### 5.5.3. Excepción 3: Duplicado Detectado por UMA-05

**Condición:** UMA-05 detecta que el nacimiento ya está registrado.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-11 | — | — | (Mismos pasos que flujo principal) |
| 12 | — | UMA-05 | Detecta duplicado exacto |
| 13 | — | Sistema | Bloquea registro |
| 14 | — | Sistema | Retorna HTTP 409 Conflict |
| 15 | — | Sistema | Mensaje: "Nacimiento ya registrado" |
| 16 | — | Sistema | Notifica a coordinador |
| 17 | — | Sistema | Loguea en KIZUSHI |

**Postcondiciones:** Ninguna postcondición de éxito cumplida.

#### 5.5.4. Excepción 4: Stud Book No Disponible

**Condición:** Stud book API no responde o retorna error.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-20 | — | — | (Mismos pasos que flujo principal) |
| 21 | — | Stud Books | Timeout o error |
| 22 | — | Sistema | Circuit breaker se abre |
| 23 | — | Sistema | Activa fallback a validación manual |
| 24 | — | Sistema | Marca registro como "pendiente de validación manual" |
| 25 | — | Sistema | Crea ticket de validación manual |
| 26-42 | — | — | (Continúa con flujo principal desde paso 24) |

**Postcondiciones:** POST-01 a POST-03 (parcial), POST-04 a POST-10 cumplidas.

#### 5.5.5. Excepción 5: SENASA API No Disponible

**Condición:** SENASA API no responde o retorna error.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-33 | — | — | (Mismos pasos que flujo principal) |
| 34 | — | Sistema | Intenta notificar a SENASA |
| 35 | — | SENASA | Timeout o error |
| 36 | — | Sistema | Circuit breaker se abre |
| 37 | — | Sistema | Activa fallback a notificación diferida |
| 38 | — | Sistema | Crea job para reintentar notificación |
| 39-42 | — | — | (Continúa con flujo principal desde paso 38) |

**Postcondiciones:** POST-01 a POST-09 cumplidas, POST-06 (parcial).

#### 5.5.6. Excepción 6: KIZUSHI No Disponible

**Condición:** KIZUSHI no responde o retorna error.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-28 | — | — | (Mismos pasos que flujo principal) |
| 29 | — | Sistema | Intenta sellar certificado |
| 30 | — | KIZUSHI | Timeout o error |
| 31 | — | Sistema | Bufferiza certificado localmente |
| 32 | — | Sistema | Retry con exponential backoff (3 intentos) |
| 33 | — | Sistema | Si todos los retries fallan → envía a DLQ |
| 34 | — | Sistema | Alerta a SRE team |
| 35 | — | Sistema | Retorna HTTP 202 Accepted (certificado pendiente) |

**Postcondiciones:** POST-01 a POST-04 cumplidas, POST-05 (pendiente).

#### 5.5.7. Excepción 7: DNA Verification Falla

**Condición:** Laboratorio DNA no puede verificar parentesco.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-23 | — | — | (Mismos pasos que flujo principal) |
| 24 | Veterinario | — | Realiza verificación DNA |
| 25 | — | Laboratorio DNA | Retorna error o resultado inconcluso |
| 26 | — | Sistema | Marca registro como "DNA verification fallida" |
| 27 | — | Sistema | Notifica a veterinario |
| 28-42 | — | — | (Continúa con flujo principal desde paso 27) |

**Postcondiciones:** POST-01 a POST-03, POST-04 (fallida), POST-05 a POST-10 cumplidas.

#### 5.5.8. Excepción 8: Incompatibilidad de Razas

**Condición:** Madre y padre son de razas incompatibles.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-9 | — | — | (Mismos pasos que flujo principal) |
| 10 | — | Sistema | Detecta incompatibilidad de razas |
| 11 | — | Sistema | Retorna HTTP 400 Bad Request |
| 12 | — | Sistema | Mensaje: "Razas incompatibles para cruza" |
| 13 | — | Sistema | Loguea intento en KIZUSHI |

**Postcondiciones:** Ninguna postcondición de éxito cumplida.

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Registro de Información de Nacimiento

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-001** | Registrar fecha de nacimiento | El sistema DEBE permitir registrar la fecha de nacimiento | 🔴 MUST | BR-UMA-101 | Integration test |
| **RF-UMA-06-002** | Validar fecha de nacimiento | La fecha DEBE ser válida (no futura, no < 1950) | 🔴 MUST | BR-UMA-102 | Unit test |
| **RF-UMA-06-003** | Registrar lugar de nacimiento | El sistema DEBE permitir registrar el lugar de nacimiento | 🔴 MUST | BR-UMA-103 | Integration test |
| **RF-UMA-06-004** | Registrar sexo del potro | El sistema DEBE permitir registrar el sexo (Macho/Hembra/Capon) | 🔴 MUST | BR-UMA-104 | Integration test |
| **RF-UMA-06-005** | Registrar raza | El sistema DEBE permitir registrar la raza del potro | 🔴 MUST | BR-UMA-105 | Integration test |
| **RF-UMA-06-006** | Registrar color/capa | El sistema DEBE permitir registrar el color/capa | 🟠 SHOULD | BR-UMA-106 | Integration test |
| **RF-UMA-06-007** | Registrar características distintivas | El sistema DEBE permitir registrar características distintivas | 🟡 MAY | BR-UMA-107 | Integration test |
| **RF-UMA-06-008** | Registrar fotos del potro | El sistema DEBE permitir registrar fotos del potro | 🟠 SHOULD | BR-UMA-108 | Integration test |

### 6.2. Grupo: Vinculación con Padres

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-009** | Seleccionar madre | El sistema DEBE permitir seleccionar la madre de lista de equinos activos | 🔴 MUST | BR-UMA-109 | Integration test |
| **RF-UMA-06-010** | Validar madre activa | La madre DEBE estar en estado "Activo" | 🔴 MUST | BR-UMA-110 | Unit test |
| **RF-UMA-06-011** | Validar madre con identificadores | La madre DEBE tener identificadores verificados | 🔴 MUST | BR-UMA-111 | Unit test |
| **RF-UMA-06-012** | Seleccionar padre | El sistema DEBE permitir seleccionar el padre de lista de equinos activos | 🔴 MUST | BR-UMA-112 | Integration test |
| **RF-UMA-06-013** | Validar padre activo | El padre DEBE estar en estado "Activo" | 🔴 MUST | BR-UMA-113 | Unit test |
| **RF-UMA-06-014** | Validar padre con identificadores | El padre DEBE tener identificadores verificados | 🔴 MUST | BR-UMA-114 | Unit test |
| **RF-UMA-06-015** | Validar compatibilidad de razas | El sistema DEBE validar compatibilidad de razas entre padres | 🟠 SHOULD | BR-UMA-115 | Unit test |
| **RF-UMA-06-016** | Registrar relación genealógica | El sistema DEBE registrar la relación padre-madre-hijo | 🔴 MUST | BR-UMA-116 | Integration test |

### 6.3. Grupo: Asignación de Identificadores

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-017** | Asignar UELN provisional | El sistema DEBE asignar un UELN provisional único | 🔴 MUST | BR-UMA-117 | Unit test |
| **RF-UMA-06-018** | Asignar código de caso | El sistema DEBE asignar un código de caso único | 🔴 MUST | BR-UMA-118 | Unit test |
| **RF-UMA-06-019** | Formato UELN provisional | El UELN provisional DEBE seguir formato estándar | 🔴 MUST | BR-UMA-119 | Unit test |
| **RF-UMA-06-020** | Unicidad de identificadores | Los identificadores asignados DEBEN ser únicos globalmente | 🔴 MUST | BR-UMA-120 | Integration test |

### 6.4. Grupo: Validación Genealógica

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-021** | Validar con stud books | El sistema DEBE validar genealogía con stud books oficiales | 🔴 MUST | BR-UMA-121 | Integration test |
| **RF-UMA-06-022** | Verificar pureza de raza | El sistema DEBE verificar pureza de raza con stud books | 🔴 MUST | BR-UMA-122 | Integration test |
| **RF-UMA-06-023** | Validar líneas de sangre | El sistema DEBE validar líneas de sangre con stud books | 🟠 SHOULD | BR-UMA-123 | Integration test |
| **RF-UMA-06-024** | Marcar como pendiente | Si validación falla, marcar como "pendiente de validación manual" | 🔴 MUST | BR-UMA-124 | Unit test |
| **RF-UMA-06-025** | Crear ticket de validación | Crear ticket para validación manual si stud book no responde | 🟠 SHOULD | BR-UMA-125 | Integration test |

### 6.5. Grupo: Verificación DNA

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-026** | Verificación DNA opcional | El sistema DEBE permitir verificación DNA opcional | 🟠 SHOULD | BR-UMA-126 | Integration test |
| **RF-UMA-06-027** | Integración con laboratorio DNA | El sistema DEBE integrarse con laboratorio DNA | 🟠 SHOULD | BR-UMA-127 | Integration test |
| **RF-UMA-06-028** | Registrar resultado DNA | El sistema DEBE registrar resultado de verificación DNA | 🟠 SHOULD | BR-UMA-128 | Integration test |
| **RF-UMA-06-029** | Marcar como verificado | Si DNA confirma parentesco, marcar como "verificado" | 🟠 SHOULD | BR-UMA-129 | Unit test |
| **RF-UMA-06-030** | Marcar como fallido | Si DNA falla, marcar como "DNA verification fallida" | 🟠 SHOULD | BR-UMA-130 | Unit test |

### 6.6. Grupo: Emisión de Certificado

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-031** | Emitir certificado de nacimiento | El sistema DEBE emitir certificado de nacimiento con validez legal | 🔴 MUST | BR-UMA-131 | Integration test |
| **RF-UMA-06-032** | Incluir información genealógica | El certificado DEBE incluir información genealógica completa | 🔴 MUST | BR-UMA-132 | Unit test |
| **RF-UMA-06-033** | Incluir identificadores | El certificado DEBE incluir identificadores del potro | 🔴 MUST | BR-UMA-133 | Unit test |
| **RF-UMA-06-034** | Incluir fecha y lugar | El certificado DEBE incluir fecha y lugar de nacimiento | 🔴 MUST | BR-UMA-134 | Unit test |
| **RF-UMA-06-035** | Sellar con PQC + LTV | El certificado DEBE estar sellado con firma PQC + LTV | 🔴 MUST | BR-UMA-135 | Crypto test |
| **RF-UMA-06-036** | Almacenar en KIZUSHI WORM | El certificado DEBE almacenarse en KIZUSHI WORM | 🔴 MUST | BR-UMA-136 | Integration test |
| **RF-UMA-06-037** | Certificado temporal si falla | Si emisión permanente falla, emitir certificado temporal | 🟠 SHOULD | BR-UMA-137 | Integration test |
| **RF-UMA-06-038** | Validez de certificado temporal | Certificado temporal DEBE tener validez de 30 días | 🟠 SHOULD | BR-UMA-138 | Unit test |

### 6.7. Grupo: Notificaciones

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-039** | Notificar a SENASA | El sistema DEBE notificar a SENASA el nacimiento | 🔴 MUST | BR-UMA-139 | Integration test |
| **RF-UMA-06-040** | Notificar a stud books | El sistema DEBE notificar a stud books el nacimiento | 🔴 MUST | BR-UMA-140 | Integration test |
| **RF-UMA-06-041** | Notificar al propietario | El sistema DEBE notificar al propietario el registro | 🟠 SHOULD | BR-UMA-141 | Integration test |
| **RF-UMA-06-042** | Notificar al coordinador | El sistema DEBE notificar al coordinador el registro | 🟠 SHOULD | BR-UMA-142 | Integration test |
| **RF-UMA-06-043** | Notificación diferida si falla | Si notificación falla, crear job para reintentar | 🔴 MUST | BR-UMA-143 | Integration test |
| **RF-UMA-06-044** | Confirmación de recepción | El sistema DEBE registrar confirmación de recepción | 🟠 SHOULD | BR-UMA-144 | Integration test |

### 6.8. Grupo: Integración con Otros UCs

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-045** | Integración con UMA-05 | El sistema DEBE integrarse con UMA-05 para detección de duplicados | 🔴 MUST | BR-UMA-145 | Integration test |
| **RF-UMA-06-046** | Bloqueo si duplicado | Si UMA-05 detecta duplicado, bloquear registro | 🔴 MUST | BR-UMA-146 | Integration test |
| **RF-UMA-06-047** | Integración con UMA-11 | El sistema DEBE integrarse con UMA-11 para gestión de genealogía | 🔴 MUST | BR-UMA-147 | Integration test |
| **RF-UMA-06-048** | Registrar genealogía en UMA-11 | El sistema DEBE registrar relación genealógica en UMA-11 | 🔴 MUST | BR-UMA-148 | Integration test |

### 6.9. Grupo: Audit Trail y Trazabilidad

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-049** | Audit trail de registro | El sistema DEBE mantener audit trail inmutable del registro | 🔴 MUST | BR-UMA-149 | Integration test |
| **RF-UMA-06-050** | Audit trail de validaciones | El sistema DEBE mantener audit trail de validaciones | 🔴 MUST | BR-UMA-150 | Integration test |
| **RF-UMA-06-051** | Audit trail de notificaciones | El sistema DEBE mantener audit trail de notificaciones | 🔴 MUST | BR-UMA-151 | Integration test |
| **RF-UMA-06-052** | Consulta de audit trail | El sistema DEBE permitir consulta del audit trail | 🟠 SHOULD | BR-UMA-152 | Integration test |
| **RF-UMA-06-053** | Exportación de audit trail | El sistema DEBE permitir exportación del audit trail | 🟡 MAY | BR-UMA-153 | Integration test |

### 6.10. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-054** | Emitir evento NacimientoRegistrado | El sistema DEBE emitir evento cuando se registra nacimiento | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-06-055** | Emitir evento CertificadoEmitido | El sistema DEBE emitir evento cuando se emite certificado | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-06-056** | Emitir evento GenealogiaValidada | El sistema DEBE emitir evento cuando se valida genealogía | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-06-057** | Publicar a topic Kafka | Los eventos DEBEN publicarse en topics `uma.nacimientos.*` | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-06-058** | Generar idempotency key | El sistema DEBE generar `idempotency_key` único | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-06-059** | Incluir correlation_id | Los eventos DEBEN incluir `correlation_id` para tracing | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-06-060** | Emitir eventos asíncronos | La emisión DEBE ser asíncrona | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-06-061** | Retry con exponential backoff | Si la publicación falla, reintentar con backoff | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-06-062** | Enviar a DLQ si falla | Si tras 3 reintentos falla, enviar a DLQ | 🔴 MUST | ADR-EVT-006 | Integration test |

### 6.11. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-06-063** | Retornar HTTP 201 en éxito | En registro exitoso, retornar 201 Created | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-06-064** | Retornar HTTP 400 en error validación | Si hay error de validación, retornar 400 Bad Request | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-06-065** | Retornar HTTP 403 si sin permiso | Si el actor no tiene permiso, retornar 403 Forbidden | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-06-066** | Retornar HTTP 404 si padre/madre no existe | Si padre/madre no existe, retornar 404 Not Found | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-06-067** | Retornar HTTP 409 si duplicado | Si UMA-05 detecta duplicado, retornar 409 Conflict | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-06-068** | Retornar HTTP 503 si servicio no disponible | Si stud book/SENASA no disponible, retornar 503 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-06-069** | Incluir certificado en respuesta | La respuesta DEBE incluir certificado (o referencia) | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-06-070** | Incluir request_id en respuesta | Toda respuesta DEBE incluir `X-Request-Id` | 🔴 MUST | Observability | Integration test |

### 6.12. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| **Registro de Información** | 8 | 6 |
| **Vinculación con Padres** | 8 | 7 |
| **Asignación de Identificadores** | 4 | 4 |
| **Validación Genealógica** | 5 | 3 |
| **Verificación DNA** | 5 | 0 |
| **Emisión de Certificado** | 8 | 6 |
| **Notificaciones** | 6 | 3 |
| **Integración con Otros UCs** | 4 | 4 |
| **Audit Trail y Trazabilidad** | 5 | 3 |
| **Emisión de Eventos** | 9 | 6 |
| **Respuesta al Cliente** | 8 | 8 |
| **TOTAL** | **70** | **50** |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-06-001** | Latencia p50 de registro completo | < 2000ms | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-06-002** | Latencia p95 de registro completo | < 3500ms | APM | 🔴 MUST |
| **RNF-UMA-06-003** | Latencia p99 de registro completo | < 5000ms | APM | 🟠 SHOULD |
| **RNF-UMA-06-004** | Latencia p50 de validación stud book | < 1000ms | APM | 🔴 MUST |
| **RNF-UMA-06-005** | Latencia p95 de validación stud book | < 2000ms | APM | 🟠 SHOULD |
| **RNF-UMA-06-006** | Latencia p50 de emisión de certificado | < 500ms | APM | 🔴 MUST |
| **RNF-UMA-06-007** | Latencia p95 de emisión de certificado | < 1000ms | APM | 🟠 SHOULD |
| **RNF-UMA-06-008** | Throughput mínimo de registros | > 50 registros/hora | Load test (k6) | 🔴 MUST |
| **RNF-UMA-06-009** | Throughput pico de registros | > 200 registros/hora | Stress test | 🟠 SHOULD |
| **RNF-UMA-06-010** | Latencia p50 de detección UMA-05 | < 500ms | APM | 🔴 MUST |
| **RNF-UMA-06-011** | Latencia p95 de detección UMA-05 | < 1000ms | APM | 🟠 SHOULD |
| **RNF-UMA-06-012** | Overhead total de registro | < 3500ms | APM breakdown | 🔴 MUST |

### 7.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-06-013** | Disponibilidad del sistema de registro | 99.99% | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-06-014** | Disponibilidad de stud books | 99% | Integration monitoring | 🟠 SHOULD |
| **RNF-UMA-06-015** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-06-016** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-06-017** | Fallback a validación manual | Automático en < 5s | Integration test | 🔴 MUST |
| **RNF-UMA-06-018** | Circuit breaker en stud books | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-06-019** | Circuit breaker en SENASA | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-06-020** | Graceful degradation | Si stud book falla, continuar con validación manual | Chaos testing | 🟠 SHOULD |

### 7.3. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-06-021** | Escalar horizontalmente sin downtime | 1-10 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-06-022** | Soportar 5000 nacimientos/año en producción | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-06-023** | Soportar 100 registros simultáneos | Load test | Load test | 🟠 SHOULD |
| **RNF-UMA-06-024** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-06-025** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-06-026** | Auto-scaling basado en registros > 50/hora | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 7.4. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-06-027** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-06-028** | Cifrado en reposo | AES-256-GCM (datos sensibles) | Security scan | 🔴 MUST |
| **RNF-UMA-06-029** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-06-030** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-06-031** | Validación de input | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-06-032** | Rate limiting | 50 registros/hora por tenant | Load test | 🔴 MUST |
| **RNF-UMA-06-033** | Audit logging | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-06-034** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-06-035** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-06-036** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |

### 7.5. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|-------------|----------|-----------|
| **RNF-UMA-06-037** | Tiempo de onboarding para nuevo usuario | < 15 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-06-038** | Task completion rate (registro) | > 95% | Usability test | 🔴 MUST |
| **RNF-UMA-06-039** | Time on task (registro completo) | < 10 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-06-040** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-06-041** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-06-042** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-06-043** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-06-044** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-06-045** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-06-046** | Feedback visual en cada acción | 100% | UX review | 🔴 MUST |

### 7.6. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-06-047** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-06-048** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-06-049** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-06-050** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-06-051** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-06-052** | Metrics por operación | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-06-053** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-06-054** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |

### 7.7. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-06-055** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-06-056** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-06-057** | Ley 14.346 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-06-058** | ISO 11784/11785 compliance | 100% | SENASA audit | 🔴 MUST |
| **RNF-UMA-06-059** | UELN Standard compliance | 100% | Stud book audit | 🔴 MUST |
| **RNF-UMA-06-060** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-06-061** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-06-062** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-06-063** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-06-064** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-06-065** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |

### 7.8. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| **Performance** | 12 | 7 |
| **Disponibilidad y Resiliencia** | 8 | 6 |
| **Escalabilidad** | 6 | 3 |
| **Seguridad** | 10 | 9 |
| **Usabilidad y Accesibilidad** | 10 | 6 |
| **Mantenibilidad y Observabilidad** | 8 | 5 |
| **Compliance y Auditoría** | 11 | 8 |
| **TOTAL** | **65** | **44** |

---

## 8. Requisitos de Datos

### 8.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Equino (Potro)** | Aggregate Root | Create |
| **Equino (Madre)** | Entity | Read |
| **Equino (Padre)** | Entity | Read |
| **Nacimiento** | Entity principal | Create, Read |
| **CertificadoNacimiento** | Entity | Create, Read |
| **ValidacionGenealogica** | Entity | Create, Read |
| **VerificacionDNA** | Entity | Create, Read |
| **Genealogia** | Entity | Create, Read |
| **Identificador (UELN provisional)** | Value Object | Create |
| **Identificador (Código caso)** | Value Object | Create |
| **FechaNacimiento** | Value Object | Create |
| **LugarNacimiento** | Value Object | Create |
| **Sexo** | Value Object | Create |
| **Raza** | Value Object | Create |
| **ColorCapa** | Value Object | Create |
| **CaracteristicasDistintivas** | Value Object | Create |
| **Foto** | Value Object | Create |
| **ResultadoDNA** | Value Object | Create |
| **AuditEntry** | Value Object | Create |
| **FirmaHibrida** | Value Object | Create |

### 8.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `fecha_nacimiento` | Date | No futura, no < 1950 | "2026-03-15" |
| `lugar_nacimiento` | String | 1-255 chars | "Refugio Los Aromos, Buenos Aires" |
| `sexo` | Enum | Macho/Hembra/Capon | "Hembra" |
| `raza` | String | Catálogo de razas | "Criollo" |
| `madre_id` | UUID | Existente, estado Activo | "550e8400-..." |
| `padre_id` | UUID | Existente, estado Activo | "660e8400-..." |
| `ueln_provisional` | String | Formato estándar | "ARG-2026-000123" |
| `codigo_caso` | String | Único | "NAC-2026-000456" |
| `actor_did` | DID | Autenticado | "did:hayate:coordinador-789" |
| `tenant_id` | UUID | Mismo tenant | "tenant-123-uuid" |

### 8.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `color_capa` | String | Si se conoce |
| `caracteristicas_distintivas` | String | Si existen |
| `fotos` | JSONB | Si se adjuntan |
| `verificacion_dna` | JSONB | Si se realiza |
| `validacion_stud_book` | JSONB | Si se valida |
| `certificado_temporal` | Boolean | Si certificado permanente falla |

### 8.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-06-001** | Fecha de nacimiento válida | La fecha debe ser válida y no futura | 🔴 MUST |
| **RD-UMA-06-002** | Padres activos | Madre y padre deben estar en estado Activo | 🔴 MUST |
| **RD-UMA-06-003** | Padres con identificadores | Madre y padre deben tener identificadores verificados | 🔴 MUST |
| **RD-UMA-06-004** | UELN provisional único | El UELN provisional debe ser único globalmente | 🔴 MUST |
| **RD-UMA-06-005** | Código de caso único | El código de caso debe ser único | 🔴 MUST |
| **RD-UMA-06-006** | Tenant isolation | El nacimiento pertenece a un único tenant | 🔴 MUST |
| **RD-UMA-06-007** | Timestamps consistentes | `created_at <= updated_at` | 🔴 MUST |
| **RD-UMA-06-008** | Fotos cifradas | Fotos deben cifrarse en reposo | 🔴 MUST |
| **RD-UMA-06-009** | DNA results cifrados | Resultados DNA deben cifrarse | 🔴 MUST |
| **RD-UMA-06-010** | Audit trail firmado | Audit entries deben tener firma PQC | 🔴 MUST |

---

## 9. Requisitos de Integración

### 9.1. APIs Consumidas

| API | Sistema | Método | Timeout | Fallback |
|-----|---------|--------|---------|----------|
| **SHUGO KAGI** | Autenticación | OIDC introspection | 500ms | 401 |
| **SHUGO TORII** | RBAC | REST | 500ms | 403 |
| **SHUGO KIZUNA** | ReBAC | GraphQL | 1000ms | 403 |
| **KIZUSHI** | Audit trail + sellado | gRPC | 1000ms | Buffer + retry |
| **NOTIFY** | Notificaciones | Event | Async | Best effort |
| **UMA-05** | Detección de duplicados | Event | Async | Queue |
| **UMA-11** | Gestión de genealogía | Event | Async | Queue |
| **SENASA** | Notificación de nacimiento | REST | 2000ms | Job diferido |
| **Stud Books** | Validación genealógica | REST | 2000ms | Validación manual |
| **Laboratorio DNA** | Verificación de parentesco | REST + File upload | 5000ms | Registro sin DNA |
| **HITO** | Validación de actores | REST | 500ms | Cache local |

### 9.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Registrar Nacimiento** | POST | `/v1/nacimientos/registrar` | OpenAPI 3.0 |
| **Consultar Nacimiento** | GET | `/v1/nacimientos/{id}` | OpenAPI 3.0 |
| **Listar Nacimientos** | GET | `/v1/nacimientos` | OpenAPI 3.0 |
| **Solicitar Certificado** | POST | `/v1/nacimientos/{id}/certificado` | OpenAPI 3.0 |
| **Registrar Verificación DNA** | POST | `/v1/nacimientos/{id}/dna` | OpenAPI 3.0 |
| **Validar Genealogía** | POST | `/v1/nacimientos/{id}/validar-genealogia` | OpenAPI 3.0 |
| **Consultar Audit Trail** | GET | `/v1/nacimientos/{id}/audit-trail` | OpenAPI 3.0 |

### 9.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **NacimientoRegistrado** | `uma.nacimientos.registrados` | KIZUSHI, NOTIFY, UMA-11 |
| **CertificadoEmitido** | `uma.nacimientos.certificados` | KIZUSHI, NOTIFY |
| **GenealogiaValidada** | `uma.nacimientos.genealogias` | KIZUSHI, UMA-11 |
| **DNAVerificado** | `uma.nacimientos.dna` | KIZUSHI, UMA-11 |

### 9.4. Eventos Consumidos

| Evento | Topic | Producer | Acción |
|--------|-------|----------|--------|
| **DuplicadoDetectado** | `uma.duplicados.detectados` | UMA-05 | Bloquear registro |
| **EquinoRegistrado** | `uma.equinos.registrados` | UMA-01 | Actualizar lista de padres disponibles |

### 9.5. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-06-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests | 🔴 MUST |
| **RI-UMA-06-002** | Circuit breaker en stud books | Abrir tras 5 fallos consecutivos | 🔴 MUST |
| **RI-UMA-06-003** | Circuit breaker en SENASA | Abrir tras 5 fallos consecutivos | 🔴 MUST |
| **RI-UMA-06-004** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar | 🔴 MUST |
| **RI-UMA-06-005** | Timeouts configurables | Todos los timeouts DEBEN ser configurables | 🟠 SHOULD |
| **RI-UMA-06-006** | Correlation ID propagation | El correlation_id DEBE propagarse | 🔴 MUST |
| **RI-UMA-06-007** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-06-008** | API versioning | Todas las APIs DEBEN soportar versionado | 🔴 MUST |
| **RI-UMA-06-009** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-06-010** | Bulkhead pattern | Cada integración DEBE tener pool aislado | 🟠 SHOULD |
| **RI-UMA-06-011** | Graceful degradation | Si stud book falla, usar validación manual | 🔴 MUST |
| **RI-UMA-06-012** | Integración bidireccional con UMA-05 | UMA-06 DEBE integrarse con UMA-05 | 🔴 MUST |
| **RI-UMA-06-013** | Integración bidireccional con UMA-11 | UMA-06 DEBE integrarse con UMA-11 | 🔴 MUST |

---

## 10. Requisitos de UI/UX

### 10.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Formulario de Registro** | Formulario para registrar nacimiento | Inputs para fecha, lugar, sexo, raza, selección de padres |
| **Selección de Padres** | Pantalla para seleccionar madre y padre | Lista de equinos activos con búsqueda y filtros |
| **Validación Genealógica** | Pantalla para validar genealogía con stud books | Results de validación, opciones de acción |
| **Verificación DNA** | Pantalla para registrar verificación DNA | Upload de resultados, validación de parentesco |
| **Certificado de Nacimiento** | Pantalla para visualizar/descargar certificado | Certificado con información completa, opción de descarga |
| **Lista de Nacimientos** | Pantalla para listar nacimientos registrados | Tabla con filtros, búsqueda, exportación |
| **Detalle de Nacimiento** | Pantalla para ver detalle de nacimiento | Información completa, genealogía, audit trail |
| **Audit Trail Viewer** | Visualizador de audit trail | Timeline, filtros, export |

### 10.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-06-001** | Formulario intuitivo | El formulario DEBE ser intuitivo y fácil de completar | 🔴 MUST |
| **RUI-UMA-06-002** | Validación en tiempo real | El sistema DEBE validar campos en tiempo real | 🟠 SHOULD |
| **RUI-UMA-06-003** | Búsqueda de padres | El sistema DEBE permitir búsqueda de padres por nombre/ID | 🔴 MUST |
| **RUI-UMA-06-004** | Preview de certificado | El sistema DEBE permitir preview del certificado antes de emitir | 🟠 SHOULD |
| **RUI-UMA-06-005** | Descarga de certificado | El sistema DEBE permitir descarga del certificado en PDF | 🔴 MUST |
| **RUI-UMA-06-006** | Indicador de progreso | El sistema DEBE mostrar indicador de progreso durante registro | 🟠 SHOULD |
| **RUI-UMA-06-007** | Mensajes de error claros | Los mensajes de error DEBEN ser claros y accionables | 🔴 MUST |
| **RUI-UMA-06-008** | Confirmación de acciones críticas | El sistema DEBE pedir confirmación para acciones críticas | 🔴 MUST |
| **RUI-UMA-06-009** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-06-010** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-06-011** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-06-012** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-06-013** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-06-014** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-06-015** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-06-016** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-06-017** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |
| **RUI-UMA-06-018** | Export audit trail | Botón para exportar audit trail en JSON/PDF | 🟡 MAY |
| **RUI-UMA-06-019** | Visualización de genealogía | Vista de árbol genealógico | 🟠 SHOULD |
| **RUI-UMA-06-020** | Upload de fotos | Interfaz para upload de fotos del potro | 🟠 SHOULD |

---

## 11. Requisitos de Seguridad

### 11.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de stud book | mTLS + certificate pinning | 🔴 |
| **Tampering** | Alteración de audit trail | Append-only + PQC signatures | 🔴 |
| **Tampering** | Modificación de información genealógica | Input validation + audit trail | 🔴 |
| **Repudiation** | Negación de registro de nacimiento | PQC signature + audit trail | 🔴 |
| **Information Disclosure** | Fuga de información de padres | Encryption + access control | 🔴 |
| **Denial of Service** | Ataques de registro masivo | Rate limiting + circuit breaker | 🟠 |
| **Elevation of Privilege** | Registro sin permisos adecuados | RBAC + ABAC + ReBAC | 🔴 |

### 11.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-06-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-06-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-06-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-06-004** | RBAC check | Verificar permisos específicos de registro | 🔴 MUST |
| **RS-UMA-06-005** | ABAC check | Verificar tenant isolation | 🔴 MUST |
| **RS-UMA-06-006** | ReBAC check | Verificar relación actor-nacimiento | 🟠 SHOULD |
| **RS-UMA-06-007** | Input sanitization | Sanitizar todos los inputs | 🔴 MUST |
| **RS-UMA-06-008** | Rate limiting | 50 registros/hora por tenant | 🔴 MUST |
| **RS-UMA-06-009** | Audit logging | Loguear cada operación en KIZUSHI | 🔴 MUST |
| **RS-UMA-06-010** | Anomaly detection | Detectar patrones sospechosos en registros | 🟠 SHOULD |
| **RS-UMA-06-011** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-06-012** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-06-013** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-06-014** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-06-015** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-06-016** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-06-017** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |
| **RS-UMA-06-018** | Certificate pinning | Pinning de certificados de stud books | 🔴 MUST |
| **RS-UMA-06-019** | DNA results protection | Cifrado de resultados DNA | 🔴 MUST |
| **RS-UMA-06-020** | Photo encryption | Cifrado de fotos en reposo | 🔴 MUST |

---

## 12. Requisitos de Privacidad

### 12.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **Información de padres** | 🟠 Restringido | Consentimiento | Permanente |
| **Información de potro** | 🟠 Restringido | Consentimiento | Permanente |
| **Fotos del potro** | 🟡 Confidencial | Consentimiento | Según política |
| **Resultados DNA** | 🔴 Crítico | Consentimiento explícito | Según política |
| **Certificado de nacimiento** | 🟢 Público | Legitimate interest | Permanente |
| **Audit trail** | 🔴 Crítico | Legal obligation | Permanente |
| **Información de stud book** | 🟢 Público | Legitimate interest | Permanente |

### 12.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-06-001** | Consentimiento granular | El actor DEBE tener consentimiento explícito | 🔴 MUST |
| **RP-UMA-06-002** | ZKP para datos sensibles | Usar ZKP para proteger datos de padres | 🔴 MUST |
| **RP-UMA-06-003** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-06-004** | Purpose limitation | Datos solo para registro de nacimiento | 🔴 MUST |
| **RP-UMA-06-005** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-06-006** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-06-007** | Right to be forgotten | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-06-008** | Right to access | Soportar DSAR | 🔴 MUST |
| **RP-UMA-06-009** | Right to portability | Soportar exportación JSON/PDF | 🟠 SHOULD |
| **RP-UMA-06-010** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-06-011** | Privacy impact assessment | DPIA completado | 🔴 MUST |
| **RP-UMA-06-012** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-06-013** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-06-014** | Publication Firewall | Sanitizar PII en certificados públicos | 🔴 MUST |
| **RP-UMA-06-015** | Privacy by default | Visibilidad default = Privado | 🔴 MUST |
| **RP-UMA-06-016** | DNA data protection | Protección especial para datos DNA | 🔴 MUST |
| **RP-UMA-06-017** | Photo privacy | Control de visibilidad de fotos | 🟠 SHOULD |

---

## 13. Requisitos de Compliance

### 13.1. Matriz de Compliance

| Regulación | Artículo | Requisito | Implementación | Verificación |
|------------|----------|-----------|----------------|--------------|
| **GDPR** | Art. 5 | Principios de tratamiento | Data minimization, purpose limitation | DPO audit |
| **GDPR** | Art. 6 | Base legal | Consentimiento + contrato | Legal review |
| **GDPR** | Art. 9 | Datos sensibles | Consentimiento explícito para DNA | Consent tracking |
| **GDPR** | Art. 25 | Privacy by Design | ZKP, encryption, audit trail | Security audit |
| **GDPR** | Art. 30 | ROPA | Registro en ROPA | DPO audit |
| **GDPR** | Art. 32 | Seguridad | AES-256-GCM, TLS 1.3 | Pen test |
| **Ley 25.326** | Art. 5 | Principios | Equivalentes GDPR | Legal audit AR |
| **Ley 25.326** | Art. 14 | Derechos ARCO | DSAR implementation | DPO audit |
| **Ley 14.346** | Art. 3 | Identificación única | UELN + código caso | SENASA integration |
| **Ley 14.346** | Art. 4 | Registro de nacimientos | Registro obligatorio | Legal audit |
| **ISO 11784** | — | Formato de microchip | Validación de formato | Unit test |
| **ISO 11785** | — | Protocolo de lectura | Validación de protocolo | Integration test |
| **UELN Standard** | — | Formato de UELN | Validación de formato | Unit test |
| **SENASA Res. 211/2019** | — | Notificación de nacimientos | Notificación automática | Integration test |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **W3C DID Core** | — | Identidad descentralizada | DID management | W3C compliance |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **RFC 3161** | — | Timestamp | TSA integration | Crypto audit |

### 13.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-06-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-06-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-06-003** | Ley 14.346 compliance | Cumplir bienestar animal | 🔴 MUST |
| **RC-UMA-06-004** | ISO 11784/11785 compliance | Cumplir estándares de microchip | 🔴 MUST |
| **RC-UMA-06-005** | UELN Standard compliance | Cumplir estándar UELN | 🔴 MUST |
| **RC-UMA-06-006** | SENASA Res. 211/2019 compliance | Cumplir normativa SENASA | 🔴 MUST |
| **RC-UMA-06-007** | W3C DID compliance | DID gestionado según W3C standard | 🔴 MUST |
| **RC-UMA-06-008** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-06-009** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-06-010** | RFC 3161 timestamp compliance | Timestamp de TSA confiable | 🔴 MUST |
| **RC-UMA-06-011** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-06-012** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-06-013** | DPIA completed | DPIA aprobado por DPO | 🔴 MUST |
| **RC-UMA-06-014** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-06-015** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-06-016** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-06-017** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |
| **RC-UMA-06-018** | Stud book compliance | Cumplir requisitos de stud books | 🔴 MUST |
| **RC-UMA-06-019** | DNA testing compliance | Cumplir normativas de testing DNA | 🟠 SHOULD |

---

## 14. Restricciones y Supuestos

### 14.1. Restricciones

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
| **CON-11** | Stud books tienen APIs heterogéneas | Requiere adapters específicos |
| **CON-12** | SENASA tiene requisitos específicos de notificación | Integración compleja |
| **CON-13** | DNA testing requiere laboratorios certificados | Costo y tiempo |
| **CON-14** | Audit trail debe ser inmutable por 20 años | Costo de storage |

### 14.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | Stud books tienen APIs disponibles | Partnership agreements | Fallback a validación manual |
| **ASM-02** | SENASA API es estable | Testing con SENASA | Fallback a notificación diferida |
| **ASM-03** | Laboratorios DNA están certificados | Certification verification | Registro sin verificación DNA |
| **ASM-04** | KIZUSHI soporta alta carga de audit trail | Load testing | Buffer + DLQ |
| **ASM-05** | Los usuarios tienen consentimiento para registro de nacimientos | Consent tracking | Rechazo de registro |
| **ASM-06** | Los padres están correctamente registrados en el sistema | Data validation | Error de registro |
| **ASM-07** | Las razas son compatibles para cruza | Breed compatibility check | Rechazo de registro |
| **ASM-08** | UMA-05 puede detectar duplicados en nacimientos | Integration testing | Bloqueo de registro |
| **ASM-09** | UMA-11 puede gestionar genealogía | Integration testing | Error de registro genealógico |
| **ASM-10** | Los stud books aceptan notificaciones automáticas | Partnership agreements | Notificación manual |

---

## 15. Dependencias

### 15.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **NOTIFY (notificaciones)** | Async | 🟢 No | Best effort |
| **UMA-05 (detección duplicados)** | Integration | 🔴 Sí | Sin detección |
| **UMA-11 (gestión genealogía)** | Integration | 🔴 Sí | Sin genealogía |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |
| **S3 WORM** | Storage | 🔴 Sí | Ninguno |

### 15.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **Stud Books APIs** | External | 🔴 Crítica | Validación manual |
| **SENASA API** | External | 🔴 Crítica | Notificación diferida |
| **Laboratorios DNA** | External | 🟠 Alta | Registro sin DNA |
| **TSA Provider** | External | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | External | 🔴 Crítica | On-prem HSM |

### 15.3. Dependencias de UCs Anteriores

| UC | Dependencia | Tipo |
|----|-------------|------|
| **UMA-01** | Modelo de equino identificado | 🟠 Alta |
| **UMA-02** | Modelo de equino NN | 🟠 Alta |
| **UMA-03** | Equino regularizado | 🟠 Alta |
| **UMA-04** | Identificadores verificados | 🔴 Crítica |
| **UMA-05** | Detección de duplicados | 🔴 Crítica |
| **UMA-11** | Gestión de genealogía | 🔴 Crítica |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | El sistema registra nacimiento con información completa | Integration test |
| **AC-02** | El sistema vincula potro con padres verificados | Integration test |
| **AC-03** | El sistema asigna UELN provisional único | Unit test |
| **AC-04** | El sistema valida genealogía con stud books | Integration test |
| **AC-05** | El sistema permite verificación DNA opcional | Integration test |
| **AC-06** | El sistema emite certificado de nacimiento con validez legal | Integration test |
| **AC-07** | El sistema notifica a SENASA y stud books | Integration test |
| **AC-08** | El sistema integra con UMA-05 para detección de duplicados | Integration test |
| **AC-09** | El sistema integra con UMA-11 para gestión de genealogía | Integration test |
| **AC-10** | El audit trail es completo e inmutable | Integration test |
| **AC-11** | Los eventos se emiten y sellan con PQC + LTV | Integration test |
| **AC-12** | Los stakeholders son notificados apropiadamente | Integration test |
| **AC-13** | El sistema hace fallback a validación manual si stud book falla | Integration test |
| **AC-14** | El sistema hace fallback a notificación diferida si SENASA falla | Integration test |
| **AC-15** | El sistema bloquea registro si UMA-05 detecta duplicado | Integration test |
| **AC-16** | El sistema emite certificado temporal si permanente falla | Integration test |

### 16.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 de registro completo < 3500ms | Load test |
| **AC-NF-02** | Throughput > 50 registros/hora | Stress test |
| **AC-NF-03** | Disponibilidad > 99.99% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 95% | Usability test |
| **AC-NF-08** | NPS > 60 en beta testing | Survey |
| **AC-NF-09** | 100% de eventos sellados con PQC + LTV | Crypto audit |
| **AC-NF-10** | 100% de audit trail inmutable | Database audit |
| **AC-NF-11** | Circuit breakers funcionan correctamente | Chaos testing |
| **AC-NF-12** | Fallbacks se activan apropiadamente | Integration test |
| **AC-NF-13** | Notificaciones diferidas se ejecutan correctamente | Integration test |
| **AC-NF-14** | Certificados temporales tienen validez de 30 días | Unit test |
| **AC-NF-15** | DNA results están cifrados | Security scan |
| **AC-NF-16** | Fotos están cifradas | Security scan |
| **AC-NF-17** | Consentimientos están versionados | Database audit |
| **AC-NF-18** | DPIA está completado | DPO audit |

### 16.3. Definition of Done (DoD) del UC

Un UC UMA-06 está "Done" cuando:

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
- [ ] Legal audit aprobado (GDPR, Ley 14.346, SENASA)
- [ ] Stud book integration audit aprobado
- [ ] DNA testing compliance aprobado
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Traceability matrix actualizada
- [ ] BDD scenarios aprobados por Product Owner
- [ ] UAT con 10 santuarios beta completado
- [ ] Deploy a producción con monitoring activo
- [ ] Runbook de operación documentado
- [ ] Post-mortem process listo
- [ ] Integración con UMA-05 validada
- [ ] Integración con UMA-11 validada
- [ ] Integración con stud books validada
- [ ] Integración con SENASA validada
- [ ] Integración con laboratorios DNA validada

---

## 17. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Creación de equino padre/madre | Es UC separado | UMA-01, UMA-02 |
| Regularización de padres | Es UC separado | UMA-03 |
| Gestión de identificadores de padres | Es UC separado | UMA-04 |
| Detección de duplicados | Es UC separado | UMA-05 |
| Gestión de genealogía completa | Es UC separado | UMA-11 |
| Emisión de Pasaporte de Vida | Es UC separado | UMA-17 |
| Transiciones de estado vital | Es UC separado | UMA-18 |
| Testing DNA en campo | Requiere equipo especializado | Proceso externo |
| Validación manual de stud books | Proceso manual | Operaciones |
| Notificaciones generales | Otro motor | NOTIFY |
| Portal público | Otro motor | OMOTE |
| Gestión de denuncias | Otro motor | HOUSHI |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-004: Registro de nacimientos con genealogía |
| **Stakeholder need** | SN-006: Sistema debe registrar nacimientos con validación genealógica |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino con integridad |
| **Business Rules** | BR-UMA-101 a BR-UMA-153 |
| **UC ID** | UMA-06 (en `04_Master_UC_Registry.md`) |

### 18.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/nacimientos/registrar`, etc. (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `NacimientoRegistrado`, `CertificadoEmitido`, `GenealogiaValidada` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Nacimiento`, `CertificadoNacimiento`, `ValidacionGenealogica`, `VerificacionDNA` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-06-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR, Ley 14.346, ISO 11784/11785, UELN, SENASA |
| **ADRs** | ADR-UMA-06-001 a ADR-UMA-06-010 |
| **Riesgos** | RISK-TECH-006, RISK-SEC-006, RISK-REG-003 |

### 18.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| **RF-001** | POST /v1/nacimientos/registrar | NacimientoRegistrado | Nacimiento | UMA-06-T-I-01 | Ley 14.346 |
| **RF-009** | POST /v1/nacimientos/registrar | — | Equino (Madre) | UMA-06-T-I-02 | — |
| **RF-012** | POST /v1/nacimientos/registrar | — | Equino (Padre) | UMA-06-T-I-03 | — |
| **RF-017** | POST /v1/nacimientos/registrar | — | Identificador (UELN) | UMA-06-T-U-01 | UELN Standard |
| **RF-021** | POST /v1/nacimientos/{id}/validar-genealogia | GenealogiaValidada | ValidacionGenealogica | UMA-06-T-I-04 | Stud book compliance |
| **RF-026** | POST /v1/nacimientos/{id}/dna | DNAVerificado | VerificacionDNA | UMA-06-T-I-05 | DNA testing compliance |
| **RF-031** | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido | CertificadoNacimiento | UMA-06-T-I-06 | RFC 3126, RFC 3161 |
| **RF-039** | — | — | NOTIFY | UMA-06-T-I-07 | SENASA Res. 211/2019 |
| **RF-045** | — | — | UMA-05 | UMA-06-T-I-08 | — |
| **RF-047** | — | — | UMA-11 | UMA-06-T-I-09 | — |
| **RF-049** | GET /v1/nacimientos/{id}/audit-trail | — | AuditEntry | UMA-06-T-I-10 | ISO 27001 |
| **RF-054** | POST /v1/nacimientos/registrar | NacimientoRegistrado | — | UMA-06-T-I-11 | — |
| **RF-063** | POST /v1/nacimientos/registrar | — | — | UMA-06-T-E-01 | — |
| **RNF-001** | POST /v1/nacimientos/registrar | — | — | UMA-06-T-P-01 | SLA |
| **RNF-027** | POST /v1/nacimientos/registrar | — | — | UMA-06-T-S-01 | GDPR |

---

## 19. ADRs del UC

### 19.1. ADR-UMA-06-001: UELN Provisional con Formato Estándar

- **Estado**: ✅ Accepted
- **Contexto:** Los nacimientos requieren un identificador único antes de que el stud book asigne UELN definitivo.
- **Decisión**: Implementar UELN provisional con formato estándar (PAÍS-AÑO-SECUENCIA) que se convierte en definitivo tras validación de stud book.
- **Consecuencias**:
  - ✅ Identificación única desde el nacimiento
  - ✅ Compatible con estándar UELN
  - ✅ Fácil conversión a definitivo
  - ⚠️ Requiere coordinación con stud books
  - ⚠️ Posible conflicto si stud book asigna diferente UELN
  - ⚠️ Necesita proceso de conversión

### 19.2. ADR-UMA-06-002: Validación Genealógica con Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** La genealogía debe validarse con stud books oficiales para garantizar pureza de raza.
- **Decisión**: Implementar validación automática con stud books cuando sea posible, con fallback a validación manual cuando no lo sea.
- **Consecuencias**:
  - ✅ Validación oficial de genealogía
  - ✅ Cumplimiento de requisitos de stud books
  - ✅ Fallback graceful si stud book no disponible
  - ⚠️ Dependencia de APIs de stud books
  - ⚠️ Heterogeneidad de APIs de stud books
  - ⚠️ Costo de validación manual

### 19.3. ADR-UMA-06-003: Verificación DNA Opcional

- **Estado**: ✅ Accepted
- **Contexto:** La verificación DNA es costosa y no siempre necesaria.
- **Decisión**: Implementar verificación DNA como opcional pero recomendada, con integración con laboratorios certificados.
- **Consecuencias**:
  - ✅ Verificación científica de parentesco
  - ✅ Opcional para reducir costos
  - ✅ Integración con laboratorios certificados
  - ⚠️ Requiere coordinación con laboratorios
  - ⚠️ Tiempo de procesamiento (días/semanas)
  - ⚠️ Costo por test

### 19.4. ADR-UMA-06-004: Certificado de Nacimiento con Validez Legal

- **Estado**: ✅ Accepted
- **Contexto:** El certificado de nacimiento debe tener validez legal para trámites oficiales.
- **Decisión**: Implementar certificado con firma PQC + LTV, almacenado en KIZUSHI WORM con validez de 20+ años.
- **Consecuencias**:
  - ✅ Validez legal del certificado
  - ✅ Inmutabilidad del certificado
  - ✅ Validez a largo plazo (20+ años)
  - ⚠️ Complejidad de PQC + LTV
  - ⚠️ Costo de storage WORM
  - ⚠️ Requiere TSA confiable

### 19.5. ADR-UMA-06-005: Integración Bidireccional con UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** UMA-06 debe integrarse con UMA-05 para detectar duplicados en nacimientos.
- **Decisión**: Implementar integración bidireccional: UMA-06 llama a UMA-05 para detección, UMA-05 notifica a UMA-06 de bloqueos.
- **Consecuencias**:
  - ✅ Detección de duplicados en nacimientos
  - ✅ Prevención de registros duplicados
  - ✅ Integridad del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 19.6. ADR-UMA-06-006: Integración Bidireccional con UMA-11

- **Estado**: ✅ Accepted
- **Contexto:** UMA-06 debe integrarse con UMA-11 para gestionar genealogía.
- **Decisión**: Implementar integración bidireccional: UMA-06 registra genealogía en UMA-11, UMA-11 provee consultas genealógicas.
- **Consecuencias**:
  - ✅ Gestión centralizada de genealogía
  - ✅ Consultas genealógicas completas
  - ✅ Integridad de información genealógica
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 19.7. ADR-UMA-06-007: Fallback Graceful para Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books pueden fallar o no estar disponibles.
- **Decisión**: Implementar fallback graceful: si stud book falla, marcar como "pendiente de validación manual" y crear ticket.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de stud books
  - ✅ Registro no bloqueado
  - ⚠️ Validación diferida
  - ⚠️ Requiere proceso manual
  - ⚠️ Necesita circuit breakers

### 19.8. ADR-UMA-06-008: Notificación Diferida para SENASA

- **Estado**: ✅ Accepted
- **Contexto:** SENASA API puede fallar o no estar disponible.
- **Decisión**: Implementar notificación diferida: si SENASA falla, crear job para reintentar notificación.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de SENASA
  - ✅ Registro no bloqueado
  - ⚠️ Notificación diferida
  - ⚠️ Requiere job scheduler
  - ⚠️ Necesita circuit breakers

### 19.9. ADR-UMA-06-009: Certificado Temporal si Permanente Falla

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de certificado permanente puede fallar (KIZUSHI no disponible).
- **Decisión**: Implementar certificado temporal con validez de 30 días si permanente falla, con job para reintentar emisión permanente.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de KIZUSHI
  - ✅ Usuario tiene certificado provisional
  - ⚠️ Certificado temporal tiene validez limitada
  - ⚠️ Requiere job de reintento
  - ⚠️ Necesita buffer + DLQ

### 19.10. ADR-UMA-06-010: Protección Especial para Datos DNA

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA son altamente sensibles y requieren protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para datos DNA, con acceso restringido y audit trail específico.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

---

## 20. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA06-001** | Stud book API no disponible | 3 | 4 | 12 | Circuit breaker + fallback a validación manual | Integration Lead |
| **RISK-UMA06-002** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-UMA06-003** | Laboratorio DNA no certificado | 2 | 3 | 6 | Verificación de certificaciones | Legal Counsel |
| **RISK-UMA06-004** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-UMA06-005** | UMA-05 no detecta duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback manual | QA Lead |
| **RISK-UMA06-006** | UMA-11 no registra genealogía | 2 | 4 | 8 | Testing exhaustivo + retry | QA Lead |
| **RISK-UMA06-007** | Padres no están correctamente registrados | 3 | 4 | 12 | Validación exhaustiva de padres | QA Lead |
| **RISK-UMA06-008** | Razas incompatibles no detectadas | 2 | 4 | 8 | Catálogo de compatibilidad de razas | Domain Expert |
| **RISK-UMA06-009** | Certificado temporal no se convierte en permanente | 2 | 3 | 6 | Job de reintento + alertas | SRE Lead |
| **RISK-UMA06-010** | Datos DNA se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |
| **RISK-UMA06-011** | Fotos se filtran | 2 | 3 | 6 | Cifrado + access control | Security Lead |
| **RISK-UMA06-012** | Consentimiento no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-UMA06-013** | Stud book rechaza validación | 3 | 3 | 9 | Proceso de apelación | Integration Lead |
| **RISK-UMA06-014** | SENASA rechaza notificación | 2 | 4 | 8 | Proceso de corrección | Integration Lead |
| **RISK-UMA06-015** | UELN provisional entra en conflicto | 2 | 3 | 6 | Coordinación con stud books | Integration Lead |

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (registro + validación)** | XL (Extra Large) | 70 RFs, integración con stud books, SENASA, UMA-05, UMA-11 |
| **Frontend (formularios + certificados)** | L (Large) | UI compleja con selección de padres, validación genealógica |
| **Domain Model (entidades + VOs)** | L (Large) | 10 entidades, 10 VOs, múltiples invariantes |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM + audit trail |
| **Integration con Stud Books** | XL (Extra Large) | Múltiples stud books con APIs heterogéneas |
| **Integration con SENASA** | L (Large) | Notificación automática con fallback |
| **Integration con Laboratorios DNA** | M (Medium) | Upload de resultados + validación |
| **Integration con UMA-05** | L (Large) | Detección de duplicados en nacimientos |
| **Integration con UMA-11** | L (Large) | Gestión de genealogía |
| **Testing (unit + integration + E2E)** | XL (Extra Large) | 70 RFs + 65 RNFs + compliance testing |
| **Security (auth, encryption, audit)** | L (Large) | Reutiliza patrones de UCs anteriores |
| **Privacy (ZKP, consent, DPIA)** | L (Large) | ZKP para datos sensibles, DPIA para DNA |
| **Documentation** | M (Medium) | Plantillas existentes |
| **TOTAL** | **XXXL (Extra Extra Extra Large)** | Sprint 6-7 (8 semanas) |

### 21.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 70 | 14 stories de 5 pts promedio |
| Frontend | 40 | 8 stories |
| Integration (Stud Books) | 50 | 10 stories |
| Integration (SENASA) | 30 | 6 stories |
| Integration (DNA) | 20 | 4 stories |
| Integration (UMA-05) | 30 | 6 stories |
| Integration (UMA-11) | 30 | 6 stories |
| Testing | 50 | 10 stories |
| Security/Privacy | 30 | 6 stories |
| Documentation | 10 | 2 stories |
| **TOTAL** | **360** | ~18 sprints con equipo de 6 devs |

### 21.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + stud book integration v0.1 |
| **Sprint 2** | 2 semanas | Backend completo + stud book integration v0.5 + UMA-05 integration |
| **Sprint 3** | 2 semanas | Frontend completo + SENASA integration + UMA-11 integration |
| **Sprint 4** | 2 semanas | DNA integration + certificate emission + security/privacy |
| **TOTAL** | **8 semanas** | UC listo para producción |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01) | UC complementario (creación con ID) |
| `01_Requirements_Specification.md` (UMA-02) | UC complementario (creación NN) |
| `01_Requirements_Specification.md` (UMA-03) | UC complementario (regularización) |
| `01_Requirements_Specification.md` (UMA-04) | UC complementario (gestión CRUD) |
| `01_Requirements_Specification.md` (UMA-05) | UC complementario (detección duplicados) |
| `01_EPIC_Domain_Model.md` | Entidades usadas |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
| `03_Business_Rules_Catalog.md` | Reglas aplicadas (BR-UMA-101 a BR-UMA-153) |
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
| `09_Cryptographic_Standards.md` | PQC, LTV, ZKP |
| `11_Privacy_Framework.md` | GDPR, Ley 25.326 |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 22.3. Estándares Externos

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
| **Ley 14.346** | http://www.sai.gob.ar/ | Bienestar animal Argentina |
| **Ley 25.326** | http://www.sai.gob.ar/ | Protección de datos Argentina |
| **ISO 11784** | https://www.iso.org/standard/16416.html | Microchips de animales |
| **ISO 11785** | https://www.iso.org/standard/16417.html | Lectores de microchips |
| **UELN Standard** | https://www.ueln.net/ | Número de vida universal equino |
| **SENASA Res. 211/2019** | https://www.argentina.gob.ar/senasa | Identificación equina Argentina |
| **WCAG 2.1** | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-06 con 70 RFs, 65 RNFs, 10 RDs, 13 RIs, 20 RUIs, 20 RSs, 17 RPs, 19 RCs, pre/postcondiciones, actores, flujos principales/alternativos/excepciones, trazabilidad, 10 ADRs, 15 riesgos, estimación de esfuerzo y referencias cruzadas |

---

## 24. Anexos

- **Anexo A:** JSON Schema del Request (RegistrarNacimientoRequest)
- **Anexo B:** JSON Schema del Response (NacimientoResponse)
- **Anexo C:** CloudEvent Schema (NacimientoRegistrado)
- **Anexo D:** CloudEvent Schema (CertificadoEmitido)
- **Anexo E:** CloudEvent Schema (GenealogiaValidada)
- **Anexo F:** CloudEvent Schema (DNAVerificado)
- **Anexo G:** OPA/Rego Policy (uma:nacimiento:*)
- **Anexo H:** Wireframe de Formulario de Registro
- **Anexo I:** Wireframe de Selección de Padres
- **Anexo J:** Wireframe de Certificado de Nacimiento
- **Anexo K:** Matriz de Trazabilidad completa del UC
- **Anexo L:** Glosario de términos específicos del UC
- **Anexo M:** Referencias a estándares de stud books
- **Anexo N:** Referencias a normativas SENASA
- **Anexo O:** Referencias a normativas DNA testing
- **Anexo P:** Catálogo de razas equinas
- **Anexo Q:** Catálogo de colores/capas
- **Anexo R:** Formato de UELN provisional
- **Anexo S:** Formato de código de caso
- **Anexo T:** Template de certificado de nacimiento
- **Anexo U:** Lista de stud books oficiales
- **Anexo V:** Lista de laboratorios DNA certificados
- **Anexo W:** Proceso de validación manual de stud books
- **Anexo X:** Proceso de notificación diferida a SENASA
- **Anexo Y:** Proceso de reintento de certificado permanente

---

<div align="center">
<i>馬 — "Caballo" — El registro de nacimientos como punto de entrada genealógico del ecosistema HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-06. Acceso obligatorio para Product Owners, Tech Leads, QA Leads, Legal Counsel y auditores.</i>
</div>