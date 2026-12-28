# 01_Requirements_Specification — Especificación de Requisitos del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Especificación de Requisitos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Tech Leads, Data Architects, QA Leads, Security Engineers, DPO, Legal Counsel, Compliance Officers y auditores de calidad  
> **Estándar de Referencia:** IEEE 830 / ISO/IEC/IEEE 29148 (Software Requirements Specification), ISO/IEC 25010 (Quality Models), ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, W3C DID Core, EXIF 3.0  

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

Esta **Requirements Specification** define de forma exhaustiva, medible y trazable todos los requisitos funcionales y no funcionales del caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**. Es el contrato formal entre negocio, desarrollo, QA, seguridad, legal y compliance para la implementación de este UC, que constituye el **sistema de gestión multimedia** del ecosistema HAYATE, con particularidades críticas:

- **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
- **Validación multi-formato** con verificación de integridad y autenticidad
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** para visualización eficiente
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual
- **Integración con UMA-15** (perfil integral) y **UMA-16** (visibilidad)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25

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
| **Data Architects** | Diseñar almacenamiento de fotos, metadata |
| **Desarrolladores Backend/Frontend** | Implementar funcionalidad |
| **QA Lead / Test Engineers** | Diseñar suites de test, validar aceptación |
| **Security Engineer** | Validar requisitos de seguridad y cifrado |
| **DPO** | Validar requisitos de privacidad (GDPR Art. 25) |
| **Legal Counsel** | Validar compliance regulatorio |
| **UX Designer** | Validar requisitos de interfaz |
| **Auditores** | Verificar trazabilidad y cumplimiento |

### 1.4. Convenciones del Documento

| Convención | Significado |
|------------|-------------|
| **RF-UMA-08-XXX** | Requisito Funcional del UC UMA-08 |
| **RNF-UMA-08-XXX** | Requisito No Funcional del UC UMA-08 |
| **RD-UMA-08-XXX** | Requisito de Datos del UC UMA-08 |
| **RI-UMA-08-XXX** | Requisito de Integración del UC UMA-08 |
| **RUI-UMA-08-XXX** | Requisito de UI/UX del UC UMA-08 |
| **RS-UMA-08-XXX** | Requisito de Seguridad del UC UMA-08 |
| **RP-UMA-08-XXX** | Requisito de Privacidad del UC UMA-08 |
| **RC-UMA-08-XXX** | Requisito de Compliance del UC UMA-08 |
| **🔴 / 🟠 / 🟡 / 🟢** | Prioridad: Crítica / Alta / Media / Baja |
| **MUST / SHOULD / MAY** | Obligatoriedad (RFC 2119) |

### 1.5. Definiciones y Acrónimos

| Término | Definición |
|---------|-----------|
| **UC** | Use Case (Caso de Uso) |
| **RF / RNF** | Requisito Funcional / No Funcional |
| **EXIF** | Exchangeable Image File Format (metadata de imágenes) |
| **HEIC** | High Efficiency Image Container (formato Apple) |
| **WebP** | Formato de imagen moderno de Google |
| **TIFF** | Tagged Image File Format |
| **Hash Perceptual** | Hash que mide similitud visual entre imágenes |
| **Miniatura** | Versión reducida de una imagen para visualización rápida |
| **CDN** | Content Delivery Network |
| **S3** | Amazon Simple Storage Service |
| **GDPR Art. 25** | Privacy by Design and by Default |
| **DPIA** | Data Protection Impact Assessment |

---

## 2. Visión General del Caso de Uso

### 2.1. Descripción Narrativa

**UMA-08: Reseña Gráfica** es el **sistema de gestión multimedia** del ecosistema HAYATE. Su propósito es **capturar, almacenar, organizar y servir** fotos e imágenes de equinos de forma segura, eficiente y compliant con las regulaciones de privacidad.

El UC es responsable de:

1. **Aceptación de fotos** en múltiples formatos (JPEG, PNG, HEIC, WebP, TIFF)
2. **Validación de integridad** mediante checksum SHA-256
3. **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
4. **Cifrado automático** con AES-256-GCM al reposo
5. **Generación de miniaturas** para visualización eficiente
6. **Asociación con equinos** específicos con validación de pertenencia
7. **Detección de duplicadas** mediante hash perceptual
8. **Gestión de visibilidad** por foto (pública, privada, restringida)
9. **Ordenamiento y etiquetado** de fotos
10. **Eliminación segura** con audit trail inmutable
11. **Versionado de fotos** manteniendo historial
12. **Geolocalización opcional** con consentimiento explícito
13. **Integración con UMA-15** para visualización en perfil integral
14. **Integración con UMA-16** para control de visibilidad
15. **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25

### 2.2. Valor de Negocio

| Dimensión | Valor |
|-----------|-------|
| **Para el Santuario** | Documentación visual completa de cada equino |
| **Para el Equino** | Identificación visual complementaria al microchip/UELN |
| **Para el Propietario** | Acceso a fotos de su equino con control de visibilidad |
| **Para el Veterinario** | Registro visual de evoluciones, tratamientos, lesiones |
| **Para el Regulador** | Evidencia visual de identificación y bienestar |
| **Para HAYATE** | Enriquecimiento del perfil integral del equino |

### 2.3. Tipo de UC

| Atributo | Valor |
|----------|-------|
| **Tipo** | Secondary (enriquecimiento multimedia) |
| **Complejidad** | Alta (multi-formato + cifrado + metadata + visibilidad) |
| **Frecuencia de uso** | Alta (subida frecuente de fotos) |
| **Prioridad MVP** | 🟠 Alta (Fase 2) |
| **Fase** | Fase 2: Core (Sprint 10-11) |
| **Actor principal** | Coordinador / Veterinario / Propietario |
| **Actores secundarios** | KIZUSHI, SHUGO, S3, CDN, UMA-15, UMA-16 |

### 2.4. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Propósito** | Crear ID | Crear NN | Regularizar | Gestionar IDs | Detectar duplicados | Registrar nacimiento | Importar masivamente | **Gestionar fotos** |
| **Operación principal** | Create | Create | Update + Migrate | CRUD | Detect + Resolve | Create + Validate + Certify | Bulk Import + Transform | **Upload + Validate + Encrypt + Associate** |
| **Multi-formato** | No | No | No | No | No | No | Sí | **Sí (JPEG, PNG, HEIC, WebP, TIFF)** |
| **Cifrado** | No | No | No | No | Sí | Sí | Sí | **Sí (AES-256-GCM)** |
| **Metadata extraction** | No | No | No | No | No | No | No | **Sí (EXIF)** |
| **Geolocalización** | No | No | No | No | No | No | No | **Sí (opcional)** |
| **Miniaturas** | No | No | No | No | No | No | No | **Sí (automáticas)** |
| **Hash perceptual** | No | No | No | No | Sí | No | No | **Sí (detección duplicadas)** |
| **Visibilidad configurable** | No | No | No | No | No | No | No | **Sí (por foto)** |
| **Versionado** | No | No | Sí | Sí | Sí | No | No | **Sí (fotos)** |
| **Integración UMA-15** | No | No | No | No | No | No | No | **Sí** |
| **Integración UMA-16** | No | No | No | No | No | No | No | **Sí** |

### 2.5. Resumen Visual del UC

```plantuml
@startuml UC08_Overview
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Visión General — UMA-08: Reseña Gráfica (疾風)

actor "Coordinador" as Coord
actor "Veterinario" as Vet
actor "Propietario" as Prop

rectangle "Sistema HAYATE\n(UMA-08 Engine)" as System {
    usecase "UMA-08: Reseña\nGráfica" as UC08

    usecase "Subir Fotos\n(Multi-formato)" as UC8_1
    usecase "Validar Integridad\n(SHA-256)" as UC8_2
    usecase "Extraer Metadata\nEXIF" as UC8_3
    usecase "Cifrar Fotos\n(AES-256-GCM)" as UC8_4
    usecase "Generar Miniaturas" as UC8_5
    usecase "Asociar con Equino" as UC8_6
    usecase "Detectar Duplicadas\n(Hash Perceptual)" as UC8_7
    usecase "Gestionar Visibilidad" as UC8_8
    usecase "Ordenar y Etiquetar" as UC8_9
    usecase "Eliminar con Audit" as UC8_10
    usecase "Versionar Fotos" as UC8_11
    usecase "Geolocalización\n(Consentimiento)" as UC8_12
    usecase "Integrar con UMA-15" as UC8_13
    usecase "Integrar con UMA-16" as UC8_14
}

actor "KIZUSHI" as KIZUSHI
actor "SHUGO" as SHUGO
actor "S3 WORM" as S3
actor "CDN" as CDN
actor "UMA-15" as UMA15
actor "UMA-16" as UMA16

Coord --> UC08 : "Sube fotos\nGestiona visibilidad"
Vet --> UC08 : "Sube fotos clínicas\nGestiona visibilidad"
Prop --> UC08 : "Sube fotos\nGestiona visibilidad"

UC08 ..> UC8_1 : <<include>>
UC08 ..> UC8_2 : <<include>>
UC08 ..> UC8_3 : <<include>>
UC08 ..> UC8_4 : <<include>>
UC08 ..> UC8_5 : <<include>>
UC08 ..> UC8_6 : <<include>>
UC08 ..> UC8_7 : <<include>>
UC08 ..> UC8_8 : <<include>>
UC08 ..> UC8_9 : <<include>>
UC08 ..> UC8_10 : <<include>>
UC08 ..> UC8_11 : <<include>>
UC08 ..> UC8_12 : <<include>>
UC08 ..> UC8_13 : <<include>>
UC08 ..> UC8_14 : <<include>>

UC8_4 --> KIZUSHI : "Audit + PQC"
UC8_4 --> S3 : "Storage cifrado"
UC8_5 --> CDN : "Miniaturas"
UC8_13 --> UMA15 : "Perfil integral"
UC8_14 --> UMA16 : "Visibilidad"

note right of UC08
  **Gestión Multimedia:**
  - Multi-formato
  - Cifrado AES-256-GCM
  - Metadata EXIF
  - Geolocalización opcional
  - Miniaturas automáticas
  - Hash perceptual
  - Visibilidad configurable
  - Versionado
end note

@enduml
```

---

## 3. Actores y Contexto

### 3.1. Actores Primarios

| Actor | Descripción | Autenticación | Permisos Requeridos |
|-------|-------------|---------------|---------------------|
| **Coordinador** | Responsable de gestión de fotos del santuario | OAuth 2.0 + MFA | `uma:foto:create`, `uma:foto:read`, `uma:foto:update`, `uma:foto:delete`, `uma:foto:manage_visibility` |
| **Veterinario** | Responsable de fotos clínicas (evoluciones, tratamientos) | OAuth 2.0 + MFA + KYC | `uma:foto:clinical:create`, `uma:foto:clinical:read`, `uma:foto:clinical:update` |
| **Propietario** | Dueño del equino que sube fotos personales | OAuth 2.0 + MFA | `uma:foto:personal:create`, `uma:foto:personal:read`, `uma:foto:personal:update`, `uma:foto:personal:delete` |

### 3.2. Actores Secundarios (Sistemas)

| Actor | Tipo | Interacción | Frecuencia |
|-------|------|-------------|------------|
| **KIZUSHI** | Motor interno | Audit trail + sellado PQC + LTV | Por cada operación |
| **SHUGO IAM** | Motor interno | Autenticación y autorización | Por request |
| **S3 WORM** | Storage | Almacenamiento cifrado de fotos | Por cada foto |
| **CDN** | Distribución | Servir miniaturas y fotos | Por cada visualización |
| **UMA-15** | UC interno | Perfil integral del equino | Por cada consulta |
| **UMA-16** | UC interno | Control de visibilidad | Por cada cambio de visibilidad |

### 3.3. Contexto de Uso

| Contexto | Descripción |
|----------|-------------|
| **Dispositivo** | Web (desktop) + Mobile (iOS/Android) |
| **Conectividad** | Online (subida), Offline-queue (mobile con sincronización) |
| **Ubicación** | Santuario, clínica veterinaria, hogar del propietario |
| **Horario** | 24/7 |
| **Idioma** | es-AR (primario), en-US, pt-BR |
| **Volumen esperado** | ~50 fotos/equino en Fase 2, ~200 fotos/equino en Fase 3 |
| **Tamaño de fotos** | 1MB a 50MB por foto |
| **Formatos soportados** | JPEG, PNG, HEIC, WebP, TIFF |
| **Tasa de éxito esperada** | ~98% de fotos subidas exitosamente |
| **Tasa de duplicadas** | ~5-10% de fotos detectadas como duplicadas |

---

## 4. Precondiciones y Postcondiciones

### 4.1. Precondiciones

| ID | Precondición | Validación |
|----|--------------|------------|
| **PRE-01** | El actor está autenticado con MFA | SHUGO KAGI introspection |
| **PRE-02** | El actor tiene permisos adecuados | OPA policy evaluation |
| **PRE-03** | El equino existe y está activo | HITO validation |
| **PRE-04** | La foto está en formato soportado | File type validation |
| **PRE-05** | La foto no excede tamaño máximo (50MB) | File size validation |
| **PRE-06** | El actor tiene relación con el equino (propietario/veterinario/coord) | ReBAC check |
| **PRE-07** | El consentimiento de geolocalización está otorgado (si aplica) | Consent validation |
| **PRE-08** | S3 WORM está disponible | Health check |
| **PRE-09** | CDN está disponible | Health check |
| **PRE-10** | KIZUSHI está disponible | Health check |

### 4.2. Postcondiciones (Éxito)

| ID | Postcondición | Verificación |
|----|---------------|--------------|
| **POST-01** | La foto está cifrada y almacenada en S3 | S3 check |
| **POST-02** | La metadata EXIF está extraída y almacenada | Database check |
| **POST-03** | La miniatura está generada y en CDN | CDN check |
| **POST-04** | La foto está asociada al equino | Database check |
| **POST-05** | El hash perceptual está calculado | Database check |
| **POST-06** | La visibilidad está configurada | Database check |
| **POST-07** | El audit trail está completo | KIZUSHI WORM check |
| **POST-08** | Los eventos de dominio fueron emitidos y sellados | Kafka + KIZUSHI check |
| **POST-09** | UMA-15 fue notificado para actualización de perfil | Event check |
| **POST-10** | UMA-16 fue notificado para control de visibilidad | Event check |

### 4.3. Postcondiciones (Fallo)

| ID | Postcondición | Comportamiento |
|----|---------------|----------------|
| **FAIL-01** | Foto inválida | Rollback + error message |
| **FAIL-02** | Formato no soportado | Rechazo + sugerencia de conversión |
| **FAIL-03** | Tamaño excedido | Rechazo + sugerencia de compresión |
| **FAIL-04** | S3 no disponible | Retry + fallback a queue local |
| **FAIL-05** | CDN no disponible | Degradación a S3 directo |
| **FAIL-06** | KIZUSHI no disponible | Buffer local + retry |
| **FAIL-07** | Consentimiento revocado | Rechazo de geolocalización |
| **FAIL-08** | Foto duplicada detectada | Notificación al actor + opción de reemplazo |

---

## 5. Flujos del Caso de Uso

### 5.1. Flujo Principal: Subida Completa de Foto

**Descripción:** Secuencia ideal para subir una foto de un equino con todos los pasos de validación, cifrado, metadata, miniaturas y notificaciones.

**Actor Principal:** Coordinador / Veterinario / Propietario

**Precondiciones:** Todas las precondiciones PRE-01 a PRE-10 cumplidas.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Actor | — | Inicia proceso de subida de foto |
| 2 | — | Sistema | Valida autenticación del actor con SHUGO |
| 3 | — | Sistema | Valida permisos de subida |
| 4 | — | Sistema | Valida que el equino existe y está activo |
| 5 | — | Sistema | Valida relación actor-equino (ReBAC) |
| 6 | Actor | — | Selecciona foto desde dispositivo |
| 7 | — | Sistema | Valida formato de foto (JPEG/PNG/HEIC/WebP/TIFF) |
| 8 | — | Sistema | Valida tamaño de foto (≤ 50MB) |
| 9 | — | Sistema | Calcula checksum SHA-256 de la foto |
| 10 | — | Sistema | Verifica que no existe foto con mismo checksum |
| 11 | — | Sistema | Extrae metadata EXIF (cámara, fecha, GPS, autor) |
| 12 | — | Sistema | Valida consentimiento de geolocalización (si GPS presente) |
| 13 | — | Sistema | Cifra foto con AES-256-GCM |
| 14 | — | Sistema | Almacena foto cifrada en S3 WORM |
| 15 | — | Sistema | Genera miniaturas (small, medium, large) |
| 16 | — | Sistema | Almacena miniaturas en CDN |
| 17 | — | Sistema | Calcula hash perceptual de la foto |
| 18 | — | Sistema | Verifica si hay fotos similares (hash perceptual) |
| 19 | — | Sistema | Si hay similares → notifica al actor |
| 20 | Actor | — | Confirma subida (aunque haya similares) |
| 21 | — | Sistema | Asocia foto con equino |
| 22 | — | Sistema | Aplica visibilidad por defecto (según rol) |
| 23 | — | Sistema | Crea registro en audit trail |
| 24 | — | Sistema | Sella registro con PQC + LTV en KIZUSHI |
| 25 | — | Sistema | Emite evento FotoSubida en Kafka |
| 26 | — | UMA-15 | Consume evento para actualizar perfil |
| 27 | — | UMA-16 | Consume evento para aplicar visibilidad |
| 28 | — | Sistema | Notifica al actor sobre subida exitosa |
| 29 | — | Sistema | Retorna HTTP 201 Created con metadata de foto |
| 30 | — | Sistema | Incrementa métricas |
| 31 | — | Sistema | Loguea operación en KIZUSHI audit trail |

**Postcondiciones:** Todas las postcondiciones POST-01 a POST-10 cumplidas.

### 5.2. Flujo Alternativo 1: Subida con Geolocalización Consentida

**Condición:** Foto tiene GPS en metadata EXIF y actor otorga consentimiento explícito.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-11 | — | — | (Mismos pasos que flujo principal) |
| 12 | Actor | — | Otorga consentimiento explícito para geolocalización |
| 13 | — | Sistema | Valida consentimiento con versión y vigencia |
| 14 | — | Sistema | Almacena coordenadas GPS cifradas |
| 15 | — | Sistema | Asocia GPS con foto en BD |
| 16-31 | — | — | (Continúa con flujo principal desde paso 13) |

**Postcondiciones:** GPS almacenado cifrado, consentimiento versionado en audit trail.

### 5.3. Flujo Alternativo 2: Subida sin Geolocalización

**Condición:** Foto tiene GPS en metadata EXIF pero actor NO otorga consentimiento.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-11 | — | — | (Mismos pasos que flujo principal) |
| 12 | Actor | —
| 13 | — | Sistema | Elimina GPS de metadata EXIF |
| 14 | — | Sistema | Almacena foto sin GPS |
| 15-31 | — | — | (Continúa con flujo principal desde paso 13) |

**Postcondiciones:** GPS removido, foto almacenada sin geolocalización.

### 5.4. Flujo Alternativo 3: Reemplazo de Foto Existente (Versionado)

**Condición:** Actor quiere reemplazar una foto existente manteniendo historial.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Actor | — | Selecciona foto existente para reemplazar |
| 2 | — | Sistema | Valida permisos de actualización |
| 3 | — | Sistema | Crea versión anterior (snapshot) |
| 4 | — | Sistema | Mueve versión anterior a histórico |
| 5 | Actor | — | Sube nueva foto |
| 6-31 | — | — | (Continúa con flujo principal) |
| 32 | — | Sistema | Actualiza referencia de foto activa |
| 33 | — | Sistema | Loguea versionado en audit trail |

**Postcondiciones:** Foto reemplazada, versión anterior preservada en histórico.

### 5.5. Flujo Alternativo 4: Eliminación de Foto

**Condición:** Actor quiere eliminar una foto existente.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Actor | — | Selecciona foto para eliminar |
| 2 | — | Sistema | Valida permisos de eliminación |
| 3 | — | Sistema | Solicita confirmación |
| 4 | Actor | — | Confirma eliminación |
| 5 | — | Sistema | Marca foto como eliminada (soft delete) |
| 6 | — | Sistema | Elimina miniaturas de CDN |
| 7 | — | Sistema | Mueve foto cifrada a bucket de cuarentena |
| 8 | — | Sistema | Actualiza asociación con equino |
| 9 | — | Sistema | Emite evento FotoEliminada en Kafka |
| 10 | — | UMA-15 | Consume evento para actualizar perfil |
| 11 | — | UMA-16 | Consume evento para actualizar visibilidad |
| 12 | — | Sistema | Crea registro en audit trail |
| 13 | — | Sistema | Sella registro con PQC + LTV |
| 14 | — | Sistema | Notifica al actor sobre eliminación |
| 15 | — | Sistema | Retorna HTTP 200 OK |

**Postcondiciones:** Foto marcada como eliminada, miniaturas removidas, audit trail completo.

### 5.6. Flujo Alternativo 5: Cambio de Visibilidad

**Condición:** Actor quiere cambiar visibilidad de una foto.

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1 | Actor | — | Selecciona foto y nueva visibilidad |
| 2 | — | Sistema | Valida permisos de gestión de visibilidad |
| 3 | — | Sistema | Valida nueva visibilidad (pública/privada/restringida) |
| 4 | — | Sistema | Actualiza visibilidad en BD |
| 5 | — | Sistema | Emite evento VisibilidadCambiada en Kafka |
| 6 | — | UMA-16 | Consume evento para actualizar políticas |
| 7 | — | CDN | Invalida cache si foto pasa a privada |
| 8 | — | Sistema | Crea registro en audit trail |
| 9 | — | Sistema | Notifica al actor sobre cambio |
| 10 | — | Sistema | Retorna HTTP 200 OK |

**Postcondiciones:** Visibilidad actualizada, cache invalidado si aplica, audit trail completo.

### 5.7. Flujos de Excepción

#### 5.7.1. Excepción 1: Formato No Soportado

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-6 | — | — | (Mismos pasos que flujo principal) |
| 7 | — | Sistema | Detecta formato no soportado |
| 8 | — | Sistema | Retorna HTTP 400 Bad Request |
| 9 | — | Sistema | Mensaje: "Formato no soportado. Formatos aceptados: JPEG, PNG, HEIC, WebP, TIFF" |
| 10 | — | Sistema | Sugiere herramientas de conversión |
| 11 | — | Sistema | Loguea intento en KIZUSHI |

**Postcondiciones:** Foto no almacenada, actor informado del error.

#### 5.7.2. Excepción 2: Tamaño Excedido

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-7 | — | — | (Mismos pasos que flujo principal) |
| 8 | — | Sistema | Detecta tamaño > 50MB |
| 9 | — | Sistema | Retorna HTTP 400 Bad Request |
| 10 | — | Sistema | Mensaje: "Tamaño excede límite de 50MB" |
| 11 | — | Sistema | Sugiere compresión de foto |
| 12 | — | Sistema | Loguea intento en KIZUSHI |

#### 5.7.3. Excepción 3: Foto Duplicada Detectada

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-17 | — | — | (Mismos pasos que flujo principal) |
| 18 | — | Sistema | Detecta hash perceptual similar a foto existente |
| 19 | — | Sistema | Retorna HTTP 409 Conflict |
| 20 | — | Sistema | Mensaje: "Foto similar detectada" |
| 21 | — | Sistema | Muestra foto existente para comparación |
| 22 | Actor | — | Decide: (a) reemplazar, (b) subir como nueva, (c) cancelar |
| 23 | — | Sistema | Ejecuta decisión del actor |

#### 5.7.4. Excepción 4: S3 No Disponible

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-12 | — | — | (Mismos pasos que flujo principal) |
| 13 | — | Sistema | Intenta almacenar en S3 |
| 14 | — | S3 | Timeout o error |
| 15 | — | Sistema | Circuit breaker se abre |
| 16 | — | Sistema | Activa fallback a queue local |
| 17 | — | Sistema | Almacena foto en queue local cifrada |
| 18 | — | Sistema | Programa job de reintento |
| 19 | — | Sistema | Retorna HTTP 202 Accepted (foto pendiente) |
| 20 | — | Sistema | Notifica al actor sobre estado pendiente |

#### 5.7.5. Excepción 5: CDN No Disponible

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-14 | — | — | (Mismos pasos que flujo principal) |
| 15 | — | Sistema | Intenta almacenar miniaturas en CDN |
| 16 | — | CDN | Timeout o error |
| 17 | — | Sistema | Circuit breaker se abre |
| 18 | — | Sistema | Activa fallback a S3 directo |
| 19 | — | Sistema | Almacena miniaturas en S3 |
| 20 | — | Sistema | Programa job de sincronización con CDN |
| 21 | — | Sistema | Retorna HTTP 201 Created (miniaturas en S3 temporalmente) |

#### 5.7.6. Excepción 6: KIZUSHI No Disponible

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-22 | — | — | (Mismos pasos que flujo principal) |
| 23 | — | Sistema | Intenta sellar con KIZUSHI |
| 24 | — | KIZUSHI | Timeout o error |
| 25 | — | Sistema | Bufferiza evento localmente |
| 26 | — | Sistema | Reintenta con exponential backoff (3 intentos) |
| 27 | — | Sistema | Si todos los retries fallan → envía a DLQ |
| 28 | — | Sistema | Alerta a SRE team vía PagerDuty |
| 29 | — | Sistema | Retorna HTTP 202 Accepted (sello pendiente) |

#### 5.7.7. Excepción 7: Consentimiento Revocado

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-11 | — | — | (Mismos pasos que flujo principal) |
| 12 | — | Sistema | Detecta GPS en metadata |
| 13 | — | Sistema | Valida consentimiento |
| 14 | — | Sistema | Detecta consentimiento revocado |
| 15 | — | Sistema | Retorna HTTP 403 Forbidden |
| 16 | — | Sistema | Mensaje: "Consentimiento de geolocalización revocado" |
| 17 | — | Sistema | Sugiere renovar consentimiento |
| 18 | — | Sistema | Elimina GPS de metadata automáticamente |
| 19 | — | Sistema | Loguea intento en KIZUSHI |

#### 5.7.8. Excepción 8: Equino No Encontrado

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-4 | — | — | (Mismos pasos que flujo principal) |
| 5 | — | Sistema | Valida relación actor-equino |
| 6 | — | Sistema | Detecta equino no existe |
| 7 | — | Sistema | Retorna HTTP 404 Not Found |
| 8 | — | Sistema | Mensaje: "Equino no encontrado" |
| 9 | — | Sistema | Loguea intento en KIZUSHI |

#### 5.7.9. Excepción 9: Permisos Insuficientes

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-2 | — | — | (Mismos pasos que flujo principal) |
| 3 | — | Sistema | Valida permisos |
| 4 | — | Sistema | Detecta permisos insuficientes |
| 5 | — | Sistema | Retorna HTTP 403 Forbidden |
| 6 | — | Sistema | Mensaje: "Permisos insuficientes" |
| 7 | — | Sistema | Loguea intento como posible violación de seguridad |

#### 5.7.10. Excepción 10: Foto Corrupta

| Paso | Actor | Sistema | Descripción |
|------|-------|---------|-------------|
| 1-8 | — | — | (Mismos pasos que flujo principal) |
| 9 | — | Sistema | Calcula checksum SHA-256 |
| 10 | — | Sistema | Valida integridad de foto |
| 11 | — | Sistema | Detecta foto corrupta |
| 12 | — | Sistema | Retorna HTTP 400 Bad Request |
| 13 | — | Sistema | Mensaje: "Foto corrupta o ilegible" |
| 14 | — | Sistema | Sugiere re-subir foto |

---

## 6. Requisitos Funcionales (RF)

### 6.1. Grupo: Subida y Validación de Fotos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-001** | Aceptar fotos JPEG | El sistema DEBE aceptar fotos en formato JPEG | 🔴 MUST | BR-UMA-226 | Integration test |
| **RF-UMA-08-002** | Aceptar fotos PNG | El sistema DEBE aceptar fotos en formato PNG | 🔴 MUST | BR-UMA-227 | Integration test |
| **RF-UMA-08-003** | Aceptar fotos HEIC | El sistema DEBE aceptar fotos en formato HEIC | 🟠 SHOULD | BR-UMA-228 | Integration test |
| **RF-UMA-08-004** | Aceptar fotos WebP | El sistema DEBE aceptar fotos en formato WebP | 🟠 SHOULD | BR-UMA-229 | Integration test |
| **RF-UMA-08-005** | Aceptar fotos TIFF | El sistema DEBE aceptar fotos en formato TIFF | 🟡 MAY | BR-UMA-230 | Integration test |
| **RF-UMA-08-006** | Validar formato de foto | El sistema DEBE validar el formato de la foto | 🔴 MUST | BR-UMA-231 | Unit test |
| **RF-UMA-08-007** | Validar tamaño de foto | El sistema DEBE validar el tamaño (máx 50MB) | 🔴 MUST | BR-UMA-232 | Unit test |
| **RF-UMA-08-008** | Validar integridad de foto | El sistema DEBE validar la integridad (checksum SHA-256) | 🔴 MUST | BR-UMA-233 | Unit test |
| **RF-UMA-08-009** | Validar dimensiones de foto | El sistema DEBE validar dimensiones (mín 100x100, máx 10000x10000) | 🟠 SHOULD | BR-UMA-234 | Unit test |

### 6.2. Grupo: Metadata y EXIF

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-010** | Extraer metadata EXIF | El sistema DEBE extraer metadata EXIF de la foto | 🔴 MUST | BR-UMA-235 | Integration test |
| **RF-UMA-08-011** | Extraer datos de cámara | El sistema DEBE extraer datos de cámara (marca, modelo) | 🟠 SHOULD | BR-UMA-236 | Unit test |
| **RF-UMA-08-012** | Extraer fecha de toma | El sistema DEBE extraer fecha de toma de la foto | 🔴 MUST | BR-UMA-237 | Unit test |
| **RF-UMA-08-013** | Extraer GPS (si presente) | El sistema DEBE extraer GPS si está en metadata | 🟠 SHOULD | BR-UMA-238 | Unit test |
| **RF-UMA-08-014** | Extraer autor (si presente) | El sistema DEBE extraer autor si está en metadata | 🟡 MAY | BR-UMA-239 | Unit test |
| **RF-UMA-08-015** | Sanitizar metadata sensible | El sistema DEBE sanitizar metadata sensible antes de almacenamiento | 🔴 MUST | BR-UMA-240 | Security test |

### 6.3. Grupo: Cifrado y Almacenamiento

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-016** | Cifrar foto con AES-256-GCM | El sistema DEBE cifrar la foto con AES-256-GCM | 🔴 MUST | BR-UMA-241 | Crypto test |
| **RF-UMA-08-017** | Almacenar en S3 WORM | El sistema DEBE almacenar foto cifrada en S3 WORM | 🔴 MUST | BR-UMA-242 | Integration test |
| **RF-UMA-08-018** | Generar miniaturas | El sistema DEBE generar miniaturas (small, medium, large) | 🔴 MUST | BR-UMA-243 | Integration test |
| **RF-UMA-08-019** | Almacenar miniaturas en CDN | El sistema DEBE almacenar miniaturas en CDN | 🔴 MUST | BR-UMA-244 | Integration test |
| **RF-UMA-08-020** | Calcular hash perceptual | El sistema DEBE calcular hash perceptual de la foto | 🟠 SHOULD | BR-UMA-245 | Integration test |
| **RF-UMA-08-021** | Detectar duplicadas por hash | El sistema DEBE detectar fotos duplicadas por hash perceptual | 🟠 SHOULD | BR-UMA-246 | Integration test |

### 6.4. Grupo: Asociación y Organización

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-022** | Asociar foto con equino | El sistema DEBE asociar la foto con un equino específico | 🔴 MUST | BR-UMA-247 | Integration test |
| **RF-UMA-08-023** | Validar relación actor-equino | El sistema DEBE validar que el actor tiene relación con el equino | 🔴 MUST | BR-UMA-248 | Integration test |
| **RF-UMA-08-024** | Múltiples fotos por equino | El sistema DEBE permitir múltiples fotos por equino | 🔴 MUST | BR-UMA-249 | Integration test |
| **RF-UMA-08-025** | Ordenar fotos | El sistema DEBE permitir ordenar fotos (fecha, nombre, custom) | 🟠 SHOULD | BR-UMA-250 | Integration test |
| **RF-UMA-08-026** | Etiquetar fotos | El sistema DEBE permitir etiquetar fotos (tags) | 🟠 SHOULD | BR-UMA-251 | Integration test |
| **RF-UMA-08-027** | Buscar fotos por tag | El sistema DEBE permitir buscar fotos por tag | 🟠 SHOULD | BR-UMA-252 | Integration test |
| **RF-UMA-08-028** | Buscar fotos por fecha | El sistema DEBE permitir buscar fotos por fecha | 🟠 SHOULD | BR-UMA-253 | Integration test |

### 6.5. Grupo: Visibilidad y Privacidad

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-029** | Visibilidad pública | El sistema DEBE permitir visibilidad pública de fotos | 🟠 SHOULD | BR-UMA-254 | Integration test |
| **RF-UMA-08-030** | Visibilidad privada | El sistema DEBE permitir visibilidad privada de fotos | 🔴 MUST | BR-UMA-255 | Integration test |
| **RF-UMA-08-031** | Visibilidad restringida | El sistema DEBE permitir visibilidad restringida (roles específicos) | 🟠 SHOULD | BR-UMA-256 | Integration test |
| **RF-UMA-08-032** | Cambiar visibilidad | El sistema DEBE permitir cambiar visibilidad de foto | 🔴 MUST | BR-UMA-257 | Integration test |
| **RF-UMA-08-033** | Invalidar cache CDN | El sistema DEBE invalidar cache CDN al cambiar a privada | 🔴 MUST | BR-UMA-258 | Integration test |
| **RF-UMA-08-034** | Integrar con UMA-16 | El sistema DEBE integrar con UMA-16 para control de visibilidad | 🔴 MUST | BR-UMA-259 | Integration test |

### 6.6. Grupo: Geolocalización

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-035** | Consentimiento de geolocalización | El sistema DEBE requerir consentimiento explícito para geolocalización | 🔴 MUST | BR-UMA-260 | Consent test |
| **RF-UMA-08-036** | Almacenar GPS cifrado | El sistema DEBE almacenar GPS cifrado si hay consentimiento | 🟠 SHOULD | BR-UMA-261 | Crypto test |
| **RF-UMA-08-037** | Eliminar GPS sin consentimiento | El sistema DEBE eliminar GPS si no hay consentimiento | 🔴 MUST | BR-UMA-262 | Security test |
| **RF-UMA-08-038** | Revocar consentimiento | El sistema DEBE permitir revocar consentimiento de geolocalización | 🔴 MUST | BR-UMA-263 | Integration test |
| **RF-UMA-08-039** | Mostrar mapa de fotos | El sistema DEBE mostrar mapa con fotos geolocalizadas | 🟡 MAY | BR-UMA-264 | UX test |

### 6.7. Grupo: Eliminación y Versionado

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-040** | Eliminación segura | El sistema DEBE eliminar fotos de forma segura (soft delete) | 🔴 MUST | BR-UMA-265 | Integration test |
| **RF-UMA-08-041** | Eliminar miniaturas | El sistema DEBE eliminar miniaturas de CDN al eliminar foto | 🔴 MUST | BR-UMA-266 | Integration test |
| **RF-UMA-08-042** | Cuarentena de foto | El sistema DEBE mover foto a bucket de cuarentena | 🔴 MUST | BR-UMA-267 | Integration test |
| **RF-UMA-08-043** | Versionado de fotos | El sistema DEBE permitir versionado de fotos | 🟠 SHOULD | BR-UMA-268 | Integration test |
| **RF-UMA-08-044** | Preservar histórico | El sistema DEBE preservar histórico de versiones | 🟠 SHOULD | BR-UMA-269 | Integration test |
| **RF-UMA-08-045** | Restaurar versión | El sistema DEBE permitir restaurar versión anterior | 🟡 MAY | BR-UMA-270 | Integration test |

### 6.8. Grupo: Integración con Otros UCs

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-046** | Integración con UMA-15 | El sistema DEBE integrarse con UMA-15 para perfil integral | 🔴 MUST | BR-UMA-271 | Integration test |
| **RF-UMA-08-047** | Actualizar perfil en subida | El sistema DEBE actualizar perfil al subir foto | 🔴 MUST | BR-UMA-272 | Integration test |
| **RF-UMA-08-048** | Actualizar perfil en eliminación | El sistema DEBE actualizar perfil al eliminar foto | 🔴 MUST | BR-UMA-273 | Integration test |
| **RF-UMA-08-049** | Integración con UMA-16 | El sistema DEBE integrarse con UMA-16 para visibilidad | 🔴 MUST | BR-UMA-274 | Integration test |
| **RF-UMA-08-050** | Aplicar políticas de visibilidad | El sistema DEBE aplicar políticas de visibilidad de UMA-16 | 🔴 MUST | BR-UMA-275 | Integration test |

### 6.9. Grupo: Audit Trail y Trazabilidad

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-051** | Audit trail de subida | El sistema DEBE mantener audit trail de subidas | 🔴 MUST | BR-UMA-276 | Integration test |
| **RF-UMA-08-052** | Audit trail de eliminación | El sistema DEBE mantener audit trail de eliminaciones | 🔴 MUST | BR-UMA-277 | Integration test |
| **RF-UMA-08-053** | Audit trail de cambios visibilidad | El sistema DEBE mantener audit trail de cambios de visibilidad | 🔴 MUST | BR-UMA-278 | Integration test |
| **RF-UMA-08-054** | Audit trail inmutable | El audit trail DEBE ser inmutable | 🔴 MUST | BR-UMA-279 | Integration test |
| **RF-UMA-08-055** | Consulta de audit trail | El sistema DEBE permitir consulta del audit trail | 🟠 SHOULD | BR-UMA-280 | Integration test |
| **RF-UMA-08-056** | Exportación de audit trail | El sistema DEBE permitir exportación del audit trail | 🟡 MAY | BR-UMA-281 | Integration test |

### 6.10. Grupo: Emisión de Eventos

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-057** | Emitir evento FotoSubida | El sistema DEBE emitir evento FotoSubida | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-08-058** | Emitir evento FotoEliminada | El sistema DEBE emitir evento FotoEliminada | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-08-059** | Emitir evento VisibilidadCambiada | El sistema DEBE emitir evento VisibilidadCambiada | 🔴 MUST | Domain Events Contract | Integration test |
| **RF-UMA-08-060** | Emitir evento FotoVersionada | El sistema DEBE emitir evento FotoVersionada | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-08-061** | Emitir evento DuplicadaDetectada | El sistema DEBE emitir evento DuplicadaDetectada | 🟠 SHOULD | Domain Events Contract | Integration test |
| **RF-UMA-08-062** | Publicar a topic Kafka | Los eventos DEBEN publicarse en `uma.fotos.*` | 🔴 MUST | ADR-EVT-003 | Integration test |
| **RF-UMA-08-063** | Generar idempotency key | El sistema DEBE generar `idempotency_key` único | 🔴 MUST | ADR-EVT-002 | Unit test |
| **RF-UMA-08-064** | Incluir correlation_id | Los eventos DEBEN incluir `correlation_id` | 🟠 SHOULD | Observability | Integration test |
| **RF-UMA-08-065** | Emitir eventos asíncronos | La emisión DEBE ser asíncrona | 🔴 MUST | ADR-PERF-005 | Performance test |
| **RF-UMA-08-066** | Retry con exponential backoff | Si la publicación falla, reintentar con backoff | 🔴 MUST | ADR-EVT-002 | Integration test |
| **RF-UMA-08-067** | Enviar a DLQ si falla | Si tras 3 reintentos falla, enviar a DLQ | 🔴 MUST | ADR-EVT-006 | Integration test |

### 6.11. Grupo: Respuesta al Cliente

| ID | Requisito | Descripción | Prioridad | Fuente | Verificación |
|----|-----------|-------------|-----------|--------|--------------|
| **RF-UMA-08-068** | Retornar HTTP 201 en éxito | En subida exitosa, retornar 201 Created | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-069** | Retornar HTTP 200 en consulta | En consulta exitosa, retornar 200 OK | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-070** | Retornar HTTP 400 en error validación | Si hay error de validación, retornar 400 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-071** | Retornar HTTP 403 si sin permiso | Si el actor no tiene permiso, retornar 403 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-072** | Retornar HTTP 404 si no encontrado | Si foto/equino no existe, retornar 404 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-073** | Retornar HTTP 409 si duplicada | Si foto duplicada detectada, retornar 409 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-074** | Retornar HTTP 500 si error interno | Si hay error interno, retornar 500 | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-075** | Incluir metadata de foto | La respuesta DEBE incluir metadata de foto | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-076** | Incluir URLs de miniaturas | La respuesta DEBE incluir URLs de miniaturas | 🔴 MUST | API Contract | Integration test |
| **RF-UMA-08-077** | Incluir request_id | Toda respuesta DEBE incluir `X-Request-Id` | 🔴 MUST | Observability | Integration test |

### 6.12. Resumen de Requisitos Funcionales

| Grupo | Cantidad | Críticos |
|-------|----------|----------|
| **Subida y Validación** | 9 | 8 |
| **Metadata y EXIF** | 6 | 4 |
| **Cifrado y Almacenamiento** | 6 | 5 |
| **Asociación y Organización** | 7 | 3 |
| **Visibilidad y Privacidad** | 6 | 4 |
| **Geolocalización** | 5 | 3 |
| **Eliminación y Versionado** | 6 | 4 |
| **Integración con Otros UCs** | 5 | 5 |
| **Audit Trail y Trazabilidad** | 6 | 4 |
| **Emisión de Eventos** | 11 | 7 |
| **Respuesta al Cliente** | 10 | 10 |
| **TOTAL** | **77** | **57** |

---

## 7. Requisitos No Funcionales (RNF)

### 7.1. Performance

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-08-001** | Latencia p50 de subida | < 2000ms por 10MB | APM (Datadog) | 🔴 MUST |
| **RNF-UMA-08-002** | Latencia p95 de subida | < 5000ms por 10MB | APM | 🔴 MUST |
| **RNF-UMA-08-003** | Latencia p50 de consulta | < 200ms | APM | 🔴 MUST |
| **RNF-UMA-08-004** | Throughput de subida | > 100 fotos/minuto | Load test (k6) | 🔴 MUST |
| **RNF-UMA-08-005** | Throughput de consulta | > 1000 fotos/minuto | Load test | 🟠 SHOULD |
| **RNF-UMA-08-006** | Latencia p50 de generación miniaturas | < 500ms por foto | APM | 🔴 MUST |
| **RNF-UMA-08-007** | Latencia p50 de cifrado | < 100ms por 10MB | APM | 🔴 MUST |
| **RNF-UMA-08-008** | Latencia p50 de hash perceptual | < 300ms por foto | APM | 🟠 SHOULD |
| **RNF-UMA-08-009** | Latencia p50 de detección duplicadas | < 500ms por foto | APM | 🟠 SHOULD |
| **RNF-UMA-08-010** | Latencia p50 de extracción EXIF | < 100ms por foto | APM | 🔴 MUST |
| **RNF-UMA-08-011** | Overhead total de subida | < 6000ms por 10MB | APM breakdown | 🔴 MUST |
| **RNF-UMA-08-012** | Tiempo de cache invalidation | < 100ms | APM | 🟠 SHOULD |

### 7.2. Disponibilidad y Resiliencia

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-08-013** | Disponibilidad del sistema de fotos | 99.9% | Uptime monitoring | 🔴 MUST |
| **RNF-UMA-08-014** | Disponibilidad de S3 | 99.99% | AWS SLA | 🔴 MUST |
| **RNF-UMA-08-015** | Disponibilidad de CDN | 99.9% | CDN SLA | 🔴 MUST |
| **RNF-UMA-08-016** | RTO (Recovery Time Objective) | < 1 hora | DR drills | 🔴 MUST |
| **RNF-UMA-08-017** | RPO (Recovery Point Objective) | < 15 minutos | Backup verification | 🔴 MUST |
| **RNF-UMA-08-018** | Fallback a queue local si S3 falla | Automático en < 5s | Integration test | 🔴 MUST |
| **RNF-UMA-08-019** | Fallback a S3 directo si CDN falla | Automático en < 5s | Integration test | 🔴 MUST |
| **RNF-UMA-08-020** | Circuit breaker en KIZUSHI | Abrir tras 5 fallos consecutivos | Integration test | 🔴 MUST |
| **RNF-UMA-08-021** | Graceful degradation | Si CDN falla, servir desde S3 | Chaos testing | 🟠 SHOULD |

### 7.3. Escalabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-08-022** | Escalar horizontalmente sin downtime | 1-10 replicas | K8s HPA | 🔴 MUST |
| **RNF-UMA-08-023** | Soportar 10 millones de fotos en producción | Capacity planning | Stress test | 🟠 SHOULD |
| **RNF-UMA-08-024** | Soportar 1000 subidas simultáneas | Load test | Load test | 🟠 SHOULD |
| **RNF-UMA-08-025** | Database partitioning por tenant | Implementado | Schema validation | 🟡 MAY |
| **RNF-UMA-08-026** | Auto-scaling basado en CPU > 70% | HPA configured | K8s metrics | 🔴 MUST |
| **RNF-UMA-08-027** | Auto-scaling basado en cola de subida > 100 | Custom metric HPA | K8s metrics | 🟠 SHOULD |

### 7.4. Seguridad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-08-028** | Cifrado en tránsito | TLS 1.3 + mTLS interno | Security scan | 🔴 MUST |
| **RNF-UMA-08-029** | Cifrado en reposo | AES-256-GCM (fotos) | Security scan | 🔴 MUST |
| **RNF-UMA-08-030** | Autenticación obligatoria | OAuth 2.0 + MFA | Auth test | 🔴 MUST |
| **RNF-UMA-08-031** | Autorización granular | RBAC + ABAC + ReBAC | Authz test | 🔴 MUST |
| **RNF-UMA-08-032** | Validación de input | 100% sanitización | SAST + DAST | 🔴 MUST |
| **RNF-UMA-08-033** | Rate limiting | 50 subidas/hora por actor | Load test | 🔴 MUST |
| **RNF-UMA-08-034** | Audit logging | 100% en KIZUSHI | Security audit | 🔴 MUST |
| **RNF-UMA-08-035** | Zero vulnerabilities críticas en producción | 0 | Snyk/SonarQube | 🔴 MUST |
| **RNF-UMA-08-036** | Secrets nunca en código | 0 hardcodeados | GitLeaks | 🔴 MUST |
| **RNF-UMA-08-037** | Key rotation anual | 100% de claves | Key management audit | 🟠 SHOULD |

### 7.5. Usabilidad y Accesibilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|-------------|----------|-----------|
| **RNF-UMA-08-038** | Tiempo de onboarding para nuevo usuario | < 15 min | Usability test | 🟠 SHOULD |
| **RNF-UMA-08-039** | Task completion rate (subida de foto) | > 95% | Usability test | 🔴 MUST |
| **RNF-UMA-08-040** | Time on task (subida simple) | < 30s | Usability test | 🟠 SHOULD |
| **RNF-UMA-08-041** | WCAG 2.1 AA compliance | 100% | axe-core | 🔴 MUST |
| **RNF-UMA-08-042** | Navegación por teclado completa | 100% | Manual test | 🔴 MUST |
| **RNF-UMA-08-043** | Compatibilidad con screen readers | 100% | NVDA/VoiceOver | 🔴 MUST |
| **RNF-UMA-08-044** | Contraste de color | ≥ 4.5:1 | axe-core | 🔴 MUST |
| **RNF-UMA-08-045** | Soporte multi-idioma (es-AR, en-US) | 100% de UI | i18n test | 🟠 SHOULD |
| **RNF-UMA-08-046** | Mobile responsive (375px+) | 100% | Responsive test | 🔴 MUST |
| **RNF-UMA-08-047** | Drag & drop de fotos | 100% funcional | UX test | 🟠 SHOULD |
| **RNF-UMA-08-048** | Preview antes de subida | 100% de fotos | UX test | 🟠 SHOULD |
| **RNF-UMA-08-049** | Progreso de subida visible | 100% de subidas | UX test | 🔴 MUST |

### 7.6. Mantenibilidad y Observabilidad

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-08-050** | Code coverage (unit tests) | > 90% | Istanbul | 🔴 MUST |
| **RNF-UMA-08-051** | Code coverage (integration tests) | > 85% | Istanbul | 🟠 SHOULD |
| **RNF-UMA-08-052** | Cyclomatic complexity | < 10 por método | SonarQube | 🟠 SHOULD |
| **RNF-UMA-08-053** | Structured logging | 100% de logs en JSON | Log audit | 🔴 MUST |
| **RNF-UMA-08-054** | Distributed tracing | 100% de requests con trace_id | OpenTelemetry | 🔴 MUST |
| **RNF-UMA-08-055** | Metrics por operación | 100% | Prometheus | 🔴 MUST |
| **RNF-UMA-08-056** | Alertas configuradas | 100% de SLIs con alertas | Grafana | 🟠 SHOULD |
| **RNF-UMA-08-057** | Documentación API (OpenAPI) | 100% de endpoints | OpenAPI validator | 🔴 MUST |

### 7.7. Compliance y Auditoría

| ID | Requisito | Target | Medición | Prioridad |
|----|-----------|--------|----------|-----------|
| **RNF-UMA-08-058** | GDPR compliance | 100% | DPO audit | 🔴 MUST |
| **RNF-UMA-08-059** | Ley 25.326 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-08-060** | Ley 14.346 compliance | 100% | Legal audit | 🔴 MUST |
| **RNF-UMA-08-061** | ISO 11784/11785 compliance | 100% | SENASA audit | 🔴 MUST |
| **RNF-UMA-08-062** | UELN Standard compliance | 100% | Stud book audit | 🔴 MUST |
| **RNF-UMA-08-063** | ISO 27001 controls | 100% aplicables | Internal audit | 🟠 SHOULD |
| **RNF-UMA-08-064** | SOC 2 Type II controls | 100% aplicables | External audit | 🟠 SHOULD |
| **RNF-UMA-08-065** | Audit trail inmutable | 100% en KIZUSHI WORM | Integrity check | 🔴 MUST |
| **RNF-UMA-08-066** | Validez legal 20+ años | 100% con PQC + LTV | LTV verification | 🔴 MUST |
| **RNF-UMA-08-067** | Data retention policies | 100% aplicadas | Retention audit | 🔴 MUST |
| **RNF-UMA-08-068** | Consent tracking | 100% granular | Consent audit | 🔴 MUST |

### 7.8. Resumen de Requisitos No Funcionales

| Categoría | Cantidad | Críticos |
|-----------|----------|----------|
| **Performance** | 12 | 8 |
| **Disponibilidad y Resiliencia** | 9 | 7 |
| **Escalabilidad** | 6 | 3 |
| **Seguridad** | 10 | 9 |
| **Usabilidad y Accesibilidad** | 12 | 6 |
| **Mantenibilidad y Observabilidad** | 8 | 5 |
| **Compliance y Auditoría** | 11 | 8 |
| **TOTAL** | **68** | **46** |

---

## 8. Requisitos de Datos

### 8.1. Entidades Involucradas

| Entidad | Rol en el UC | Operaciones |
|---------|--------------|-------------|
| **Foto** | Entity principal | Create, Read, Update (visibilidad), Soft Delete |
| **FotoVersion** | Entity | Create, Read |
| **FotoMetadata** | Value Object | Create, Read |
| **FotoEXIF** | Value Object | Create, Read |
| **FotoUbicacion** | Value Object | Create, Read |
| **FotoHash** | Value Object | Create, Read |
| **FotoMiniatura** | Entity | Create, Read, Delete |
| **FotoTag** | Entity | Create, Read, Delete |
| **ConsentimientoGeolocalizacion** | Entity | Create, Read, Revoke |
| **AuditEntry** | Value Object | Create |
| **FirmaHibrida** | Value Object | Create |

### 8.2. Campos Obligatorios

| Campo | Tipo | Validación | Ejemplo |
|-------|------|------------|---------|
| `id` | UUID | UUID válido | "550e8400-..." |
| `equino_id` | UUID | UUID válido | "660e8400-..." |
| `actor_did` | DID | DID válido | "did:hayate:coord-789" |
| `checksum` | String | SHA-256 hash | "abc123..." |
| `formato` | Enum | JPEG/PNG/HEIC/WebP/TIFF | "JPEG" |
| `tamaño` | Integer | > 0, <= 50MB | 5242880 |
| `ancho` | Integer | >= 100, <= 10000 | 4000 |
| `alto` | Integer | >= 100, <= 10000 | 3000 |
| `s3_key` | String | S3 key válido | "tenant-123/fotos/550e8400.jpg.enc" |
| `cdn_url` | String | URL válido | "https://cdn.hayate.io/..." |
| `visibilidad` | Enum | pública/privada/restringida | "privada" |
| `tenant_id` | UUID | UUID válido | "tenant-123-uuid" |
| `version` | Integer | >= 1 | 1 |

### 8.3. Campos Opcionales

| Campo | Tipo | Condición de Obligatoriedad |
|-------|------|----------------------------|
| `metadata_exif` | JSONB | Si metadata disponible |
| `fecha_toma` | DateTime | Si EXIF disponible |
| `camara_marca` | String | Si EXIF disponible |
| `camara_modelo` | String | Si EXIF disponible |
| `autor` | String | Si EXIF disponible |
| `gps_latitud` | Decimal | Si consentimiento otorgado |
| `gps_longitud` | Decimal | Si consentimiento otorgado |
| `gps_precision` | Decimal | Si GPS disponible |
| `hash_perceptual` | String | Si calculado |
| `tags` | JSONB | Si etiquetada |
| `orden` | Integer | Si ordenada |
| `descripcion` | String | Si descrita |
| `foto_padre_id` | UUID | Si es versión |
| `fecha_eliminacion` | DateTime | Si eliminada |

### 8.4. Requisitos de Datos

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RD-UMA-08-001** | Foto válida | La foto debe estar en formato soportado | 🔴 MUST |
| **RD-UMA-08-002** | Foto íntegra | La foto no debe estar corrupta | 🔴 MUST |
| **RD-UMA-08-003** | Metadata EXIF válida | Metadata debe ser parseable | 🟠 SHOULD |
| **RD-UMA-08-004** | Tenant isolation | La foto pertenece a un único tenant | 🔴 MUST |
| **RD-UMA-08-005** | Timestamps consistentes | `fecha_toma <= fecha_subida` | 🔴 MUST |
| **RD-UMA-08-006** | Datos cifrados en reposo | Fotos y GPS deben cifrarse | 🔴 MUST |
| **RD-UMA-08-007** | Audit trail firmado | Audit entries deben tener firma PQC | 🔴 MUST |
| **RD-UMA-08-008** | Hash único | Cada foto debe tener hash único | 🔴 MUST |
| **RD-UMA-08-009** | Visibilidad consistente | Visibilidad debe aplicar a miniaturas | 🔴 MUST |
| **RD-UMA-08-010** | Consentimiento versionado | Consentimientos deben versionarse | 🔴 MUST |

---

## 9. Requisitos de Integración

### 9.1. APIs Consumidas

| API | Sistema | Método | Timeout | Fallback |
|-----|---------|--------|---------|----------|
| **SHUGO KAGI** | Autenticación | OIDC introspection | 500ms | 401 |
| **SHUGO TORII** | RBAC | REST | 500ms | 403 |
| **SHUGO KIZUNA** | ReBAC | GraphQL | 1000ms | 403 |
| **KIZUSHI** | Audit trail + sellado | gRPC | 1000ms | Buffer + retry |
| **S3 WORM** | Storage | AWS SDK | 2000ms | Queue local |
| **CDN** | Distribución | HTTP | 500ms | S3 directo |
| **UMA-15** | Perfil integral | Event | Async | Best effort |
| **UMA-16** | Visibilidad | Event | Async | Best effort |
| **HITO** | Validación de actores | REST | 500ms | Cache local |

### 9.2. APIs Expuestas

| API | Método | Endpoint | Contract |
|-----|--------|----------|----------|
| **Subir Foto** | POST | `/v1/fotos` | OpenAPI 3.0 |
| **Consultar Foto** | GET | `/v1/fotos/{id}` | OpenAPI 3.0 |
| **Listar Fotos de Equino** | GET | `/v1/equinos/{id}/fotos` | OpenAPI 3.0 |
| **Actualizar Visibilidad** | PATCH | `/v1/fotos/{id}/visibilidad` | OpenAPI 3.0 |
| **Eliminar Foto** | DELETE | `/v1/fotos/{id}` | OpenAPI 3.0 |
| **Versionar Foto** | POST | `/v1/fotos/{id}/versionar` | OpenAPI 3.0 |
| **Etiquetar Foto** | POST | `/v1/fotos/{id}/tags` | OpenAPI 3.0 |
| **Ordenar Fotos** | POST | `/v1/equinos/{id}/fotos/orden` | OpenAPI 3.0 |
| **Consultar Audit Trail** | GET | `/v1/fotos/{id}/audit-trail` | OpenAPI 3.0 |
| **Subida Masiva** | POST | `/v1/fotos/bulk` | OpenAPI 3.0 |

### 9.3. Eventos Emitidos

| Evento | Topic | Consumers |
|--------|-------|-----------|
| **FotoSubida** | `uma.fotos.subida` | KIZUSHI, UMA-15, UMA-16 |
| **FotoEliminada** | `uma.fotos.eliminada` | KIZUSHI, UMA-15, UMA-16, CDN |
| **VisibilidadCambiada** | `uma.fotos.visibilidad` | KIZUSHI, UMA-16, CDN |
| **FotoVersionada** | `uma.fotos.versionada` | KIZUSHI, UMA-15 |
| **DuplicadaDetectada** | `uma.fotos.duplicada` | KIZUSHI, NOTIFY |
| **GeolocalizacionConsentida** | `uma.fotos.geolocalizacion` | KIZUSHI |

### 9.4. Eventos Consumidos

| Evento | Topic | Producer | Acción |
|--------|-------|----------|--------|
| **EquinoEliminado** | `uma.equinos.eliminado` | UMA-01/02 | Eliminar fotos asociadas |
| **VisibilidadEquinoCambiada** | `uma.equinos.visibilidad` | UMA-16 | Aplicar a fotos |
| **ConsentimientoRevocado** | `uma.consentimientos.revocado` | Consent Manager | Eliminar GPS de fotos |

### 9.5. Requisitos de Integración

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RI-UMA-08-001** | Contract testing con Pact | Todos los contratos DEBEN tener tests | 🔴 MUST |
| **RI-UMA-08-002** | Circuit breaker en S3 | Abrir tras 5 fallos consecutivos | 🔴 MUST |
| **RI-UMA-08-003** | Circuit breaker en CDN | Abrir tras 5 fallos consecutivos | 🔴 MUST |
| **RI-UMA-08-004** | Retry con exponential backoff | Todas las integraciones DEBEN reintentar | 🔴 MUST |
| **RI-UMA-08-005** | Timeouts configurables | Todos los timeouts DEBEN ser configurables | 🟠 SHOULD |
| **RI-UMA-08-006** | Correlation ID propagation | El correlation_id DEBE propagarse | 🔴 MUST |
| **RI-UMA-08-007** | mTLS para integraciones internas | Todas las integraciones internas DEBEN usar mTLS | 🔴 MUST |
| **RI-UMA-08-008** | API versioning | Todas las APIs DEBEN soportar versionado | 🔴 MUST |
| **RI-UMA-08-009** | Health checks en dependencias | Todas las dependencias DEBEN tener health checks | 🟠 SHOULD |
| **RI-UMA-08-010** | Bulkhead pattern | Cada integración DEBE tener pool aislado | 🟠 SHOULD |
| **RI-UMA-08-011** | Graceful degradation | Si CDN falla, usar S3 | 🔴 MUST |
| **RI-UMA-08-012** | Integración bidireccional con UMA-15 | UMA-08 DEBE integrarse con UMA-15 | 🔴 MUST |
| **RI-UMA-08-013** | Integración bidireccional con UMA-16 | UMA-08 DEBE integrarse con UMA-16 | 🔴 MUST |
| **RI-UMA-08-014** | Subida masiva optimizada | Las integraciones DEBEN soportar bulk | 🔴 MUST |

---

## 10. Requisitos de UI/UX

### 10.1. Pantallas Requeridas

| Pantalla | Descripción | Componentes Clave |
|----------|-------------|-------------------|
| **Galería de Fotos** | Vista principal de fotos del equino | Grid, filtros, búsqueda, ordenamiento |
| **Subida de Foto** | Wizard para subir fotos | Drop zone, preview, metadata form, consentimiento GPS |
| **Detalle de Foto** | Vista detallada de una foto | Imagen grande, metadata, tags, acciones |
| **Comparación de Duplicadas** | Comparación visual de fotos similares | Side-by-side, decisión |
| **Gestión de Visibilidad** | Cambio de visibilidad | Toggle, confirmación, preview de impacto |
| **Historial de Versiones** | Timeline de versiones de foto | Timeline, restore, diff |
| **Mapa de Fotos** | Mapa con fotos geolocalizadas | Mapa interactivo, clusters |
| **Audit Trail Viewer** | Visualizador de audit trail | Timeline, filtros, export |

### 10.2. Requisitos de UI/UX

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RUI-UMA-08-001** | Drag & drop intuitivo | El sistema DEBE soportar drag & drop de fotos | 🔴 MUST |
| **RUI-UMA-08-002** | Preview antes de subida | El sistema DEBE mostrar preview de fotos | 🔴 MUST |
| **RUI-UMA-08-003** | Progreso de subida visible | El sistema DEBE mostrar progreso de subida | 🔴 MUST |
| **RUI-UMA-08-004** | Subida múltiple | El sistema DEBE permitir subir múltiples fotos | 🔴 MUST |
| **RUI-UMA-08-005** | Validación en tiempo real | El sistema DEBE validar en tiempo real | 🟠 SHOULD |
| **RUI-UMA-08-006** | Mensajes de error claros | Los mensajes de error DEBEN ser claros y accionables | 🔴 MUST |
| **RUI-UMA-08-007** | Confirmación de acciones críticas | El sistema DEBE pedir confirmación para eliminar | 🔴 MUST |
| **RUI-UMA-08-008** | Keyboard navigation | Todo el flujo DEBE ser navegable por teclado | 🔴 MUST |
| **RUI-UMA-08-009** | ARIA labels | Todos los elementos interactivos DEBEN tener ARIA labels | 🔴 MUST |
| **RUI-UMA-08-010** | Color contrast | Contraste ≥ 4.5:1 en todos los textos | 🔴 MUST |
| **RUI-UMA-08-011** | Mobile responsive | El flujo DEBE funcionar en pantallas 375px+ | 🔴 MUST |
| **RUI-UMA-08-012** | Multi-language | Soporte es-AR y en-US | 🔴 MUST |
| **RUI-UMA-08-013** | Empathetic microcopy | Mensajes claros y empáticos | 🟠 SHOULD |
| **RUI-UMA-08-014** | Accessibility skip link | Enlace "Saltar al contenido" | 🔴 MUST |
| **RUI-UMA-08-015** | Focus management | Foco visible en cada interacción | 🔴 MUST |
| **RUI-UMA-08-016** | Reduced motion support | Respetar `prefers-reduced-motion` | 🟠 SHOULD |
| **RUI-UMA-08-017** | Zoom hasta 200% | Soportar zoom sin romper layout | 🔴 MUST |
| **RUI-UMA-08-018** | Lazy loading de fotos | Cargar fotos bajo demanda | 🟠 SHOULD |
| **RUI-UMA-08-019** | Infinite scroll | Scroll infinito en galería | 🟠 SHOULD |
| **RUI-UMA-08-020** | Lightbox para fotos | Visualización ampliada de fotos | 🟠 SHOULD |

---

## 11. Requisitos de Seguridad

### 11.1. Amenazas Específicas del UC (STRIDE)

| Categoría | Amenaza | Control | Prioridad |
|-----------|---------|---------|-----------|
| **Spoofing** | Suplantación de foto | Checksum + hash perceptual | 🔴 |
| **Tampering** | Alteración de foto en S3 | Cifrado + firma PQC | 🔴 |
| **Tampering** | Modificación de audit trail | Append-only + PQC signatures | 🔴 |
| **Repudiation** | Negación de subida de foto | PQC signature + audit trail | 🔴 |
| **Information Disclosure** | Fuga de fotos privadas | Visibilidad + access control | 🔴 |
| **Information Disclosure** | Fuga de GPS | Cifrado + consentimiento | 🔴 |
| **Denial of Service** | Ataques de subida masiva | Rate limiting + circuit breaker | 🟠 |
| **Elevation of Privilege** | Subida de fotos de otro equino | ReBAC + validación de relación | 🔴 |

### 11.2. Requisitos de Seguridad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RS-UMA-08-001** | Autenticación OAuth 2.0 + PKCE | Todo request DEBE estar autenticado | 🔴 MUST |
| **RS-UMA-08-002** | MFA obligatorio | Actor DEBE tener MFA verificado | 🔴 MUST |
| **RS-UMA-08-003** | JWT introspection | Validar token con SHUGO en cada request | 🔴 MUST |
| **RS-UMA-08-004** | RBAC check | Verificar permisos específicos de foto | 🔴 MUST |
| **RS-UMA-08-005** | ABAC check | Verificar relación actor-equino | 🔴 MUST |
| **RS-UMA-08-006** | ReBAC check | Verificar permisos sobre foto específica | 🟠 SHOULD |
| **RS-UMA-08-007** | Input sanitization | Sanitizar todos los inputs | 🔴 MUST |
| **RS-UMA-08-008** | Rate limiting | 50 subidas/hora por actor | 🔴 MUST |
| **RS-UMA-08-009** | Audit logging | Loguear cada operación en KIZUSHI | 🔴 MUST |
| **RS-UMA-08-010** | Anomaly detection | Detectar patrones sospechosos en subidas | 🟠 SHOULD |
| **RS-UMA-08-011** | Secret management | Claves en KMS, nunca en código | 🔴 MUST |
| **RS-UMA-08-012** | Key rotation | Rotación anual de claves maestras | 🟠 SHOULD |
| **RS-UMA-08-013** | Secure key storage | HSM/TEE para claves críticas | 🔴 MUST |
| **RS-UMA-08-014** | Penetration testing | Test anual con terceros | 🟠 SHOULD |
| **RS-UMA-08-015** | Dependency scanning | Snyk en cada PR | 🔴 MUST |
| **RS-UMA-08-016** | SAST scanning | SonarQube en cada PR | 🔴 MUST |
| **RS-UMA-08-017** | DAST scanning | OWASP ZAP en staging | 🟠 SHOULD |
| **RS-UMA-08-018** | Validación de formato de foto | Validar magic bytes + extensión | 🔴 MUST |
| **RS-UMA-08-019** | Cifrado de fotos | AES-256-GCM at rest | 🔴 MUST |
| **RS-UMA-08-020** | Cifrado de GPS | AES-256-GCM at rest | 🔴 MUST |

---

## 12. Requisitos de Privacidad

### 12.1. Datos Personales Involucrados

| Dato | Clasificación | Base Legal | Retención |
|------|---------------|------------|-----------|
| **Fotos de equinos** | 🟡 Confidencial | Legitimate interest | Permanente |
| **Fotos con personas** | 🔴 Crítico | Consentimiento explícito | Según consentimiento |
| **GPS de fotos** | 🔴 Crítico | Consentimiento explícito | Según consentimiento |
| **Metadata EXIF** | 🟠 Restringido | Legitimate interest | Permanente |
| **Audit trail** | 🔴 Crítico | Legal obligation | Permanente |
| **Consentimientos** | 🔴 Crítico | Legal obligation | Permanente |

### 12.2. Requisitos de Privacidad

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RP-UMA-08-001** | Consentimiento granular | Actor DEBE dar consentimiento explícito para GPS | 🔴 MUST |
| **RP-UMA-08-002** | Data minimization | Solo recopilar datos estrictamente necesarios | 🔴 MUST |
| **RP-UMA-08-003** | Purpose limitation | Fotos solo para identificación y documentación | 🔴 MUST |
| **RP-UMA-08-004** | PII encryption | Cifrar todos los campos PII at rest | 🔴 MUST |
| **RP-UMA-08-005** | PII masking en logs | Nunca loguear PII sin enmascarar | 🔴 MUST |
| **RP-UMA-08-006** | Right to be forgotten | Soportar crypto-shredding | 🔴 MUST |
| **RP-UMA-08-007** | Right to access | Soportar DSAR | 🔴 MUST |
| **RP-UMA-08-008** | Right to portability | Soportar exportación JSON/PDF | 🟠 SHOULD |
| **RP-UMA-08-009** | Data residency | Datos de AR en AR, UE en UE | 🔴 MUST |
| **RP-UMA-08-010** | Privacy impact assessment | DPIA completado | 🔴 MUST |
| **RP-UMA-08-011** | Consent versioning | Consentimientos versionados | 🔴 MUST |
| **RP-UMA-08-012** | Consent revocable | Permitir revocación granular | 🔴 MUST |
| **RP-UMA-08-013** | Publication Firewall | Sanitizar PII en perfiles públicos | 🔴 MUST |
| **RP-UMA-08-014** | Privacy by default | Visibilidad default = Privada | 🔴 MUST |
| **RP-UMA-08-015** | Metadata sanitization | Sanitizar metadata sensible | 🔴 MUST |
| **RP-UMA-08-016** | EXIF privacy | Opción de eliminar EXIF al subir | 🟠 SHOULD |
| **RP-UMA-08-017** | Face detection | Detectar y avisar si hay rostros | 🟡 MAY |

---

## 13. Requisitos de Compliance

### 13.1. Matriz de Compliance

| Regulación | Artículo | Requisito | Implementación | Verificación |
|------------|----------|-----------|----------------|--------------|
| **GDPR** | Art. 5 | Principios de tratamiento | Data minimization, purpose limitation | DPO audit |
| **GDPR** | Art. 6 | Base legal | Consentimiento + contrato | Legal review |
| **GDPR** | Art. 25 | Privacy by Design | Encryption, audit trail | Security audit |
| **GDPR** | Art. 30 | ROPA | Registro en ROPA | DPO audit |
| **GDPR** | Art. 32 | Seguridad | AES-256-GCM, TLS 1.3 | Pen test |
| **Ley 25.326** | Art. 5 | Principios | Equivalentes GDPR | Legal audit AR |
| **Ley 25.326** | Art. 14 | Derechos ARCO | DSAR implementation | DPO audit |
| **Ley 14.346** | Art. 3 | Identificación única | Fotos complementan microchip/UELN | SENASA integration |
| **Ley 14.346** | Art. 5 | Trazabilidad histórica | Audit trail completo | Legal audit |
| **ISO 11784** | — | Formato de microchip | Validación en fotos con microchip visible | Unit test |
| **ISO 11785** | — | Protocolo de lectura | Validación de protocolo | Integration test |
| **UELN Standard** | — | Formato de UELN | Validación de formato | Unit test |
| **SENASA Res. 211/2019** | — | Documentación visual | Fotos como evidencia | Integration test |
| **ISO 27001** | A.8 | Asset management | Classification + controls | Internal audit |
| **ISO 27001** | A.12 | Operations security | Logging + monitoring | Internal audit |
| **SOC 2** | CC6.1 | Logical access | RBAC + MFA | External audit |
| **W3C DID Core** | — | Identidad descentralizada | DID management | W3C compliance |
| **NIST PQC** | FIPS 203/204/205 | Criptografía post-cuántica | ML-DSA-65, ML-KEM-1024 | NIST compliance |
| **RFC 3126** | — | Long-Term Validation | LTV Archive | Crypto audit |
| **RFC 3161** | — | Timestamp | TSA integration | Crypto audit |
| **EXIF 3.0** | — | Metadata de imágenes | Extracción y validación | Unit test |

### 13.2. Requisitos de Compliance

| ID | Requisito | Descripción | Prioridad |
|----|-----------|-------------|-----------|
| **RC-UMA-08-001** | GDPR compliance | Cumplir todos los artículos aplicables | 🔴 MUST |
| **RC-UMA-08-002** | Ley 25.326 compliance | Cumplir normativa argentina | 🔴 MUST |
| **RC-UMA-08-003** | Ley 14.346 compliance | Cumplir trazabilidad histórica | 🔴 MUST |
| **RC-UMA-08-004** | ISO 11784/11785 compliance | Cumplir estándares de microchip | 🔴 MUST |
| **RC-UMA-08-005** | UELN Standard compliance | Cumplir estándar UELN | 🔴 MUST |
| **RC-UMA-08-006** | SENASA Res. 211/2019 compliance | Cumplir normativa SENASA | 🔴 MUST |
| **RC-UMA-08-007** | W3C DID compliance | DID gestionado según W3C standard | 🔴 MUST |
| **RC-UMA-08-008** | NIST PQC compliance | Algoritmos según FIPS 203/204/205 | 🔴 MUST |
| **RC-UMA-08-009** | RFC 3126 LTV compliance | LTV archive según RFC | 🔴 MUST |
| **RC-UMA-08-010** | RFC 3161 timestamp compliance | Timestamp de TSA confiable | 🔴 MUST |
| **RC-UMA-08-011** | ISO 27001 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-08-012** | SOC 2 controls | Implementar controles aplicables | 🟠 SHOULD |
| **RC-UMA-08-013** | DPIA completed | DPIA aprobado por DPO | 🔴 MUST |
| **RC-UMA-08-014** | ROPA entry | Registro en ROPA | 🔴 MUST |
| **RC-UMA-08-015** | Audit trail | Todo trazado en KIZUSHI | 🔴 MUST |
| **RC-UMA-08-016** | Data retention policy | Retención según política | 🔴 MUST |
| **RC-UMA-08-017** | Cross-border transfer | SCCs firmados si aplica | 🟠 SHOULD |
| **RC-UMA-08-018** | EXIF 3.0 compliance | Metadata según estándar | 🟠 SHOULD |
| **RC-UMA-08-019** | Photo integrity | Integridad de fotos garantizada | 🔴 MUST |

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
| **CON-06** | Budget de USD 2.5M para Fase 2 | Limita alcance |
| **CON-07** | Timeline de 18 semanas para Fase 2 | Presión de tiempo |
| **CON-08** | Equipo de 12 personas en Fase 2 | Capacidad limitada |
| **CON-09** | Idioma español como principal | i18n necesario para expansión |
| **CON-10** | Cumplimiento GDPR + Ley 25.326 + Ley 14.346 simultáneo | Complejidad regulatoria |
| **CON-11** | Tamaño máximo de foto: 50MB | Limitación técnica |
| **CON-12** | CDN con cobertura global | Requiere acuerdo con proveedor |
| **CON-13** | S3 WORM con retention de 20 años | Costo de storage |
| **CON-14** | Audit trail inmutable por 20 años | Costo de storage |

### 14.2. Supuestos

| ID | Supuesto | Validación | Riesgo si Falla |
|----|----------|-----------|-----------------|
| **ASM-01** | S3 es estable y disponible | AWS SLA 99.99% | Fallback a queue local |
| **ASM-02** | CDN es estable y disponible | CDN SLA 99.9% | Fallback a S3 directo |
| **ASM-03** | KIZUSHI soporta alta carga de audit trail | Load testing | Buffer + DLQ |
| **ASM-04** | Los usuarios tienen consentimiento para subir fotos | Consent tracking | Rechazo de subida |
| **ASM-05** | Las fotos subidas son de equinos del actor | ReBAC validation | Rechazo de subida |
| **ASM-06** | Metadata EXIF es confiable | Validación de integridad | Sanitización |
| **ASM-07** | Hash perceptual es suficientemente preciso | Testing con dataset | Fallback a revisión manual |
| **ASM-08** | UMA-15 y UMA-16 están operativos | Integration testing | Degradación de funcionalidad |
| **ASM-09** | Los formatos de foto son estándar | Validation | Rechazo de formatos no soportados |
| **ASM-10** | El almacenamiento es suficiente para el volumen esperado | Capacity planning | Rechazo de subidas |

---

## 15. Dependencias

### 15.1. Dependencias Internas

| Dependencia | Tipo | Bloqueante | Fallback |
|-------------|------|-----------|----------|
| **SHUGO IAM (KAGI, TORII, KIZUNA)** | Auth + Authz | 🔴 Sí | Ninguno (requisito) |
| **HITO (gestión de actores)** | Data | 🟠 Parcial | Cache local |
| **KIZUSHI (audit trail)** | Compliance | 🔴 Sí | Buffer + retry |
| **UMA-15 (perfil integral)** | Integration | 🟠 Parcial | Perfil básico sin fotos |
| **UMA-16 (visibilidad)** | Integration | 🟠 Parcial | Visibilidad por defecto |
| **PostgreSQL 15+** | Storage | 🔴 Sí | Ninguno |
| **Redis** | Cache | 🟢 No | Degradación performance |
| **Kafka** | Events | 🟠 Parcial | Buffer local + sync |
| **S3 WORM** | Storage | 🔴 Sí | Queue local temporal |
| **CDN** | Distribution | 🟠 Parcial | S3 directo |

### 15.2. Dependencias Externas

| Dependencia | Tipo | Criticidad | Fallback |
|-------------|------|------------|----------|
| **AWS S3** | External | 🔴 Crítica | Multi-region replication |
| **CDN Provider** | External | 🟠 Alta | Multi-CDN strategy |
| **TSA Provider** | External | 🔴 Crítica | Backup TSA |
| **KMS (AWS/HSM)** | External | 🔴 Crítica | On-prem HSM |

### 15.3. Dependencias de UCs Anteriores

| UC | Dependencia | Tipo |
|----|-------------|------|
| **UMA-01** | Modelo de equino identificado | 🟠 Alta |
| **UMA-02** | Modelo de equino NN | 🟠 Alta |
| **UMA-03** | Regularización de equinos | 🟡 Media |
| **UMA-04** | Gestión de identificadores | 🟡 Media |
| **UMA-05** | Detección de duplicados | 🟡 Media |
| **UMA-06** | Registro de nacimiento | 🟡 Media |
| **UMA-15** | Perfil integral | 🔴 Crítica |
| **UMA-16** | Visibilidad | 🔴 Crítica |

---

## 16. Criterios de Aceptación (Alto Nivel)

### 16.1. Criterios de Aceptación Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-01** | El sistema acepta fotos en múltiples formatos (JPEG, PNG, HEIC, WebP, TIFF) | Integration test |
| **AC-02** | El sistema valida integridad de fotos con checksum SHA-256 | Integration test |
| **AC-03** | El sistema extrae metadata EXIF correctamente | Integration test |
| **AC-04** | El sistema cifra fotos con AES-256-GCM | Crypto test |
| **AC-05** | El sistema almacena fotos cifradas en S3 WORM | Integration test |
| **AC-06** | El sistema genera miniaturas automáticamente | Integration test |
| **AC-07** | El sistema asocia fotos con equinos correctamente | Integration test |
| **AC-08** | El sistema detecta fotos duplicadas por hash perceptual | Integration test |
| **AC-09** | El sistema permite gestión de visibilidad por foto | Integration test |
| **AC-10** | El sistema permite etiquetado y ordenamiento de fotos | Integration test |
| **AC-11** | El sistema permite eliminación segura con audit trail | Integration test |
| **AC-12** | El sistema permite versionado de fotos | Integration test |
| **AC-13** | El sistema respeta consentimiento de geolocalización | Consent test |
| **AC-14** | El sistema se integra con UMA-15 para perfil integral | Integration test |
| **AC-15** | El sistema se integra con UMA-16 para control de visibilidad | Integration test |
| **AC-16** | El audit trail es completo e inmutable | Integration test |
| **AC-17** | Los eventos se emiten y sellan con PQC + LTV | Integration test |
| **AC-18** | Los stakeholders son notificados apropiadamente | Integration test |
| **AC-19** | El sistema hace fallback a queue local si S3 falla | Integration test |
| **AC-20** | El sistema hace fallback a S3 directo si CDN falla | Integration test |

### 16.2. Criterios de Aceptación No Funcionales

| ID | Criterio | Verificación |
|----|----------|--------------|
| **AC-NF-01** | Latencia p95 de subida < 5000ms por 10MB | Load test |
| **AC-NF-02** | Throughput > 100 fotos/minuto | Stress test |
| **AC-NF-03** | Disponibilidad > 99.9% en 30 días | Uptime monitoring |
| **AC-NF-04** | 0 vulnerabilidades críticas en SAST/DAST | Security scan |
| **AC-NF-05** | 100% WCAG 2.1 AA compliance | axe-core |
| **AC-NF-06** | > 90% code coverage | Istanbul |
| **AC-NF-07** | Task completion rate > 95% | Usability test |
| **AC-NF-08** | NPS > 60 en beta testing | Survey |
| **AC-NF-09** | 100% de eventos sellados con PQC + LTV | Crypto audit |
| **AC-NF-10** | 100% de audit trail inmutable | Database audit |
| **AC-NF-11** | Circuit breakers funcionan correctamente | Chaos testing |
| **AC-NF-12** | Fallbacks se activan apropiadamente | Integration test |
| **AC-NF-13** | Fotos cifradas correctamente | Security scan |
| **AC-NF-14** | GPS eliminado sin consentimiento | Security scan |
| **AC-NF-15** | Consentimientos versionados correctamente | Database audit |
| **AC-NF-16** | DPIA está completado | DPO audit |
| **AC-NF-17** | Soporta archivos hasta 50MB | Load test |
| **AC-NF-18** | Soporta 10 millones de fotos en producción | Stress test |
| **AC-NF-19** | Miniaturas cargan en < 200ms | Performance test |
| **AC-NF-20** | Hash perceptual detecta duplicadas con > 95% precisión | Accuracy test |

### 16.3. Definition of Done (DoD) del UC

Un UC UMA-08 está "Done" cuando:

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
- [ ] Documentation actualizada (OpenAPI, ADRs)
- [ ] Traceability matrix actualizada
- [ ] BDD scenarios aprobados por Product Owner
- [ ] UAT con 5 santuarios beta completado
- [ ] Deploy a producción con monitoring activo
- [ ] Runbook de operación documentado
- [ ] Post-mortem process listo
- [ ] Integración con UMA-15 validada
- [ ] Integración con UMA-16 validada
- [ ] Cifrado AES-256-GCM validado
- [ ] Hash perceptual validado
- [ ] Consent tracking validado
- [ ] CDN integration validada
- [ ] S3 WORM integration validada

---

## 17. Out of Scope

| Elemento | Razón | Dónde se cubre |
|----------|-------|----------------|
| Creación de equino identificado | Es UC separado | UMA-01 |
| Creación de equino NN | Es UC separado | UMA-02 |
| Regularización de equinos | Es UC separado | UMA-03 |
| Gestión de identificadores | Es UC separado | UMA-04 |
| Detección de duplicados de equinos | Es UC separado | UMA-05 |
| Registro de nacimiento | Es UC separado | UMA-06 |
| Importación masiva | Es UC separado | UMA-07 |
| Gestión de genealogía | Es UC separado | UMA-11 |
| Perfil integral | Es UC separado | UMA-15 |
| Gestión de visibilidad | Es UC separado | UMA-16 |
| Pasaporte de Vida | Es UC separado | UMA-17 |
| Transiciones de estado vital | Es UC separado | UMA-18 |
| Archivado y restauración | Es UC separado | UMA-19 |
| Gestión de Legal Hold | Es UC separado | UMA-20 |
| Subida de videos | Fuera de alcance inicial | Futura fase |
| Subida de documentos | Es UC separado | UMA-12 |
| Edición de fotos | Fuera de alcance | Futura fase |
| Procesamiento de fotos con IA | Fuera de alcance | Futura fase |
| Streaming de video en vivo | Fuera de alcance | Futura fase |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-008: Gestión de reseña gráfica |
| **Stakeholder need** | SN-008: Sistema debe permitir gestión de fotos de equinos |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino con integridad |
| **Business Rules** | BR-UMA-226 a BR-UMA-281 |
| **UC ID** | UMA-08 (en `04_Master_UC_Registry.md`) |

### 18.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/fotos`, etc. (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `FotoSubida`, `FotoEliminada`, etc. (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Foto`, `FotoVersion`, `FotoMetadata`, etc. (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-08-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR, Ley 14.346, ISO 11784/11785, UELN, SENASA |
| **ADRs** | ADR-UMA-08-001 a ADR-UMA-08-010 |
| **Riesgos** | RISK-TECH-008, RISK-SEC-008, RISK-REG-005 |

### 18.3. Matriz de Trazabilidad Resumida

| Req ID | API | Evento | Entidad | Test ID | Compliance |
|--------|-----|--------|---------|---------|------------|
| **RF-001** | POST /v1/fotos | FotoSubida | Foto | UMA-08-T-I-01 | — |
| **RF-010** | POST /v1/fotos | FotoSubida | FotoMetadata | UMA-08-T-I-02 | EXIF 3.0 |
| **RF-016** | POST /v1/fotos | FotoSubida | Foto | UMA-08-T-I-03 | GDPR Art. 32 |
| **RF-022** | POST /v1/fotos | FotoSubida | Foto | UMA-08-T-I-04 | — |
| **RF-029** | PATCH /v1/fotos/{id}/visibilidad | VisibilidadCambiada | Foto | UMA-08-T-I-05 | GDPR Art. 25 |
| **RF-035** | POST /v1/fotos | GeolocalizacionConsentida | FotoUbicacion | UMA-08-T-I-06 | GDPR Art. 25 |
| **RF-040** | DELETE /v1/fotos/{id} | FotoEliminada | Foto | UMA-08-T-I-07 | — |
| **RF-046** | POST /v1/fotos | FotoSubida | UMA-15 | UMA-08-T-I-08 | — |
| **RF-051** | POST /v1/fotos | FotoSubida | AuditEntry | UMA-08-T-I-09 | ISO 27001 |
| **RF-057** | POST /v1/fotos | FotoSubida | — | UMA-08-T-I-10 | — |
| **RF-068** | POST /v1/fotos | — | — | UMA-08-T-E-01 | — |
| **RNF-001** | POST /v1/fotos | — | — | UMA-08-T-P-01 | SLA |
| **RNF-028** | POST /v1/fotos | — | — | UMA-08-T-S-01 | GDPR |

---

## 19. ADRs del UC

### 19.1. ADR-UMA-08-001: Cifrado AES-256-GCM para Fotos en Reposo

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener información sensible (equinos valiosos, personas, ubicaciones) que requiere protección especial.
- **Decisión**: Cifrar todas las fotos con AES-256-GCM antes de almacenar en S3.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 32
  - ✅ Integridad verificada (GCM incluye autenticación)
  - ⚠️ Overhead de performance en cifrado/descifrado
  - ⚠️ Requiere gestión de claves (KMS)
  - ⚠️ Complejidad adicional en recuperación de fotos

### 19.2. ADR-UMA-08-002: Hash Perceptual para Detección de Duplicadas

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden subir accidentalmente fotos duplicadas o muy similares.
- **Decisión**: Usar hash perceptual (pHash, dHash) para detectar fotos visualmente similares.
- **Consecuencias**:
  - ✅ Detección de duplicadas incluso con pequeñas variaciones
  - ✅ Reducción de storage
  - ✅ Mejor experiencia de usuario
  - ⚠️ Overhead de cálculo de hash
  - ⚠️ Posibles falsos positivos/negativos
  - ⚠️ Requiere threshold configurable

### 19.3. ADR-UMA-08-003: Generación Automática de Miniaturas

- **Estado**: ✅ Accepted
- **Contexto:** Las galerías de fotos necesitan cargar rápidamente múltiples imágenes.
- **Decisión**: Generar automáticamente 3 tamaños de miniaturas (small: 150px, medium: 500px, large: 1000px) al subir foto.
- **Consecuencias**:
  - ✅ Carga rápida de galerías
  - ✅ Mejor experiencia de usuario
  - ✅ Menor uso de bandwidth
  - ⚠️ Overhead de procesamiento en subida
  - ⚠️ Storage adicional para miniaturas
  - ⚠️ Sincronización entre miniaturas y foto original

### 19.4. ADR-UMA-08-004: Visibilidad por Defecto Privada

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener información sensible que no debe ser pública por defecto.
- **Decisión**: Establecer visibilidad por defecto como "privada" (solo actor y propietarios del equino).
- **Consecuencias**:
  - ✅ Protección de privacidad
  - ✅ Cumplimiento de GDPR Art. 25 (Privacy by Default)
  - ✅ Control granular por el actor
  - ⚠️ Requiere acción explícita para hacer pública
  - ⚠️ Posible frustración de usuarios que quieren compartir
  - ⚠️ Necesita UI clara para cambio de visibilidad

### 19.5. ADR-UMA-08-005: Consentimiento Explícito para Geolocalización

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos pueden contener GPS en metadata EXIF, lo que revela ubicación del actor/equino.
- **Decisión**: Requerir consentimiento explícito para almacenar GPS, con opción de eliminarlo automáticamente.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Protección de privacidad
  - ✅ Control granular del actor
  - ⚠️ Fricción adicional en flujo de subida
  - ⚠️ Requiere UI clara para consentimiento
  - ⚠️ Necesita versionado de consentimientos

### 19.6. ADR-UMA-08-006: CDN con Invalidación Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos deben servirse rápidamente a usuarios en todo el mundo.
- **Decisión**: Usar CDN con invalidación rápida (< 100ms) al cambiar visibilidad.
- **Consecuencias**:
  - ✅ Performance global
  - ✅ Mejor experiencia de usuario
  - ✅ Reducción de carga en S3
  - ⚠️ Costo adicional de CDN
  - ⚠️ Complejidad de invalidación
  - ⚠️ Posible cache stale si invalidación falla

### 19.7. ADR-UMA-08-007: Soft Delete con Cuarentena

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos eliminadas pueden necesitar ser recuperadas o auditadas.
- **Decisión**: Implementar soft delete con movimiento a bucket de cuarentena (30 días) antes de eliminación definitiva.
- **Consecuencias**:
  - ✅ Posibilidad de recuperación
  - ✅ Audit trail completo
  - ✅ Cumplimiento de requisitos legales
  - ⚠️ Storage adicional durante cuarentena
  - ⚠️ Complejidad de gestión de cuarentena
  - ⚠️ Necesita job de limpieza automática

### 19.8. ADR-UMA-08-008: Versionado de Fotos

- **Estado**: ✅ Accepted
- **Contexto:** Los usuarios pueden querer reemplazar fotos manteniendo historial.
- **Decisión**: Implementar versionado de fotos con preservación de versiones anteriores.
- **Consecuencias**:
  - ✅ Historial completo de cambios
  - ✅ Posibilidad de restaurar versiones
  - ✅ Audit trail de cambios
  - ⚠️ Storage adicional para versiones
  - ⚠️ Complejidad de gestión de versiones
  - ⚠️ Necesita UI para visualizar historial

### 19.9. ADR-UMA-08-009: Integración Event-Driven con UMA-15 y UMA-16

- **Estado**: ✅ Accepted
- **Contexto:** UMA-08 debe integrarse con UMA-15 (perfil integral) y UMA-16 (visibilidad) sin acoplamiento fuerte.
- **Decisión**: Usar integración event-driven vía Kafka para notificar cambios de fotos.
- **Consecuencias**:
  - ✅ Desacoplamiento entre UCs
  - ✅ Escalabilidad
  - ✅ Resiliencia (eventos pueden reintentarse)
  - ⚠️ Eventual consistency
  - ⚠️ Complejidad de manejo de eventos
  - ⚠️ Necesita DLQ para eventos fallidos

### 19.10. ADR-UMA-08-010: Sanitización de Metadata EXIF

- **Estado**: ✅ Accepted
- **Contexto:** La metadata EXIF puede contener información sensible (ubicación de casa, modelo de cámara, etc.).
- **Decisión**: Sanitizar metadata EXIF antes de almacenamiento, manteniendo solo información relevante (fecha, dimensiones).
- **Consecuencias**:
  - ✅ Protección de privacidad
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Reducción de storage
  - ⚠️ Pérdida de información potencialmente útil
  - ⚠️ Complejidad de sanitización
  - ⚠️ Necesita configuración de qué sanitizar

---

## 20. Riesgos Específicos del UC

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UMA08-001** | Fotos con contenido inapropiado | 3 | 4 | 12 | Moderación manual + detección automática | Content Moderator |
| **RISK-UMA08-002** | Fuga de fotos privadas | 2 | 5 | 10 | Cifrado + access control + audit | Security Lead |
| **RISK-UMA08-003** | Fuga de GPS | 2 | 5 | 10 | Cifrado + consentimiento + sanitización | DPO |
| **RISK-UMA08-004** | S3 no disponible | 2 | 5 | 10 | Multi-region + fallback a queue local | SRE Lead |
| **RISK-UMA08-005** | CDN no disponible | 3 | 4 | 12 | Multi-CDN + fallback a S3 directo | SRE Lead |
| **RISK-UMA08-006** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ | SRE Lead |
| **RISK-UMA08-007** | Hash perceptual con falsos positivos | 3 | 3 | 9 | Threshold configurable + revisión manual | QA Lead |
| **RISK-UMA08-008** | Metadata EXIF corrupta | 3 | 3 | 9 | Validación robusta + fallback | Data Architect |
| **RISK-UMA08-009** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling | SRE Lead |
| **RISK-UMA08-010** | Costos de storage/CDN exceden budget | 3 | 3 | 9 | FinOps monitoring + optimización | FinOps Lead |
| **RISK-UMA08-011** | Consentimiento de geolocalización no válido | 2 | 4 | 8 | Consent tracking + versioning | Legal Counsel |
| **RISK-UMA08-012** | Fotos de personas sin consentimiento | 3 | 4 | 12 | Face detection + aviso + consentimiento | DPO + UX Designer |
| **RISK-UMA08-013** | Cache stale en CDN | 3 | 3 | 9 | Invalidación rápida + monitoring | SRE Lead |
| **RISK-UMA08-014** | Versión anterior de foto no accesible | 2 | 3 | 6 | Testing de versionado + monitoring | QA Lead |
| **RISK-UMA08-015** | Integración con UMA-15/16 falla | 2 | 4 | 8 | Event retry + DLQ + monitoring | Integration Lead |

---

## 21. Estimación de Esfuerzo

### 21.1. Estimación por Componente (T-shirt Sizing)

| Componente | Estimación | Justificación |
|------------|------------|---------------|
| **Backend API (subida + consulta)** | XL (Extra Large) | 77 RFs, multi-formato, cifrado, metadata |
| **Frontend (galería + subida)** | XL (Extra Large) | UI compleja con drag & drop, preview, progress |
| **Domain Model (entidades + VOs)** | L (Large) | 11 entidades, 10 VOs, múltiples invariantes |
| **Event Sourcing + KIZUSHI integration** | L (Large) | PQC + LTV + WORM + audit trail |
| **Integration con UMA-15** | M (Medium) | Perfil integral |
| **Integration con UMA-16** | M (Medium) | Visibilidad |
| **S3 WORM integration** | L (Large) | Cifrado + storage + retrieval |
| **CDN integration** | L (Large) | Miniaturas + invalidation |
| **Hash Perceptual** | XL (Extra Large) | Algoritmo complejo + threshold tuning |
| **Metadata EXIF extraction** | M (Medium) | Librerías existentes + sanitización |
| **Consent Management** | L (Large) | Versioning + tracking + revocation |
| **Versionado de Fotos** | L (Large) | Snapshot + historical + restore |
| **Testing (unit + integration + E2E)** | XL (Extra Large) | 77 RFs + 68 RNFs + compliance testing |
| **Security (auth, encryption, audit)** | L (Large) | Reutiliza patrones de UCs anteriores |
| **Privacy (consent, encryption, DPIA)** | L (Large) | Consent tracking + cifrado GPS |
| **Documentation** | M (Medium) | Plantillas existentes |
| **TOTAL** | **XXXL (Extra Extra Extra Large)** | Sprint 10-11 (6 semanas) |

### 21.2. Story Points Estimados

| Épica | Story Points | Notas |
|-------|--------------|-------|
| Backend | 60 | 12 stories de 5 pts promedio |
| Frontend | 50 | 10 stories |
| Integration (UMA-15) | 15 | 3 stories |
| Integration (UMA-16) | 15 | 3 stories |
| S3 WORM | 20 | 4 stories |
| CDN | 20 | 4 stories |
| Hash Perceptual | 25 | 5 stories |
| Metadata EXIF | 15 | 3 stories |
| Consent Management | 20 | 4 stories |
| Versionado | 20 | 4 stories |
| Testing | 40 | 8 stories |
| Security/Privacy | 25 | 5 stories |
| Documentation | 10 | 2 stories |
| **TOTAL** | **355** | ~18 sprints con equipo de 6 devs |

### 21.3. Timeline Estimado

| Fase | Duración | Entregable |
|------|----------|------------|
| **Sprint 1** | 2 semanas | Domain model + API skeleton + parsers multi-formato |
| **Sprint 2** | 2 semanas | Backend completo + S3 integration + cifrado |
| **Sprint 3** | 2 semanas | Frontend completo + CDN integration + miniaturas |
| **TOTAL** | **6 semanas** | UC listo para producción |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-01 a UMA-07) | UCs complementarios |
| `01_EPIC_Domain_Model.md` | Entidades compartidas |
| `02_Equine_Lifecycle_State_Model.md` | Estados del equino |
| `03_Business_Rules_Catalog.md` | Reglas de negocio (BR-UMA-226 a BR-UMA-281) |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Diccionario de datos |
| `06_API_Contract_OpenAPI.md` | Contrato de API |
| `07_Domain_Events_Contract.md` | Eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores |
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
| `09_Cryptographic_Standards.md` | PQC, LTV, AES-256-GCM |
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
| **EXIF 3.0** | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de la Requirements Specification del UC UMA-08 con 77 RFs, 68 RNFs, 10 RDs, 14 RIs, 20 RUIs, 20 RSs, 17 RPs, 19 RCs, pre/postcondiciones, actores, flujos principales/alternativos/excepciones, trazabilidad, 10 ADRs, 15 riesgos, estimación de esfuerzo y referencias cruzadas |

---

## 24. Anexos

- **Anexo A:** JSON Schema del Request (SubirFotoRequest)
- **Anexo B:** JSON Schema del Response (FotoResponse)
- **Anexo C:** CloudEvent Schema (FotoSubida)
- **Anexo D:** CloudEvent Schema (FotoEliminada)
- **Anexo E:** CloudEvent Schema (VisibilidadCambiada)
- **Anexo F:** CloudEvent Schema (FotoVersionada)
- **Anexo G:** CloudEvent Schema (DuplicadaDetectada)
- **Anexo H:** OPA/Rego Policy (uma:foto:*)
- **Anexo I:** Wireframe de Galería de Fotos
- **Anexo J:** Wireframe de Subida de Foto
- **Anexo K:** Wireframe de Detalle de Foto
- **Anexo L:** Wireframe de Comparación de Duplicadas
- **Anexo M:** Matriz de Trazabilidad completa del UC
- **Anexo N:** Glosario de términos específicos del UC
- **Anexo O:** Referencias a formatos de foto soportados
- **Anexo P:** Ejemplos de metadata EXIF
- **Anexo Q:** Algoritmos de hash perceptual (pHash, dHash)
- **Anexo R:** Configuración de CDN
- **Anexo S:** Procedimiento de sanitización de metadata
- **Anexo T:** Procedimiento de versionado de fotos
- **Anexo U:** Procedimiento de eliminación segura
- **Anexo V:** Procedimiento de cambio de visibilidad
- **Anexo W:** Procedimiento de consentimiento de geolocalización
- **Anexo X:** Procedimiento de detección de duplicadas
- **Anexo Y:** Procedimiento de auditoría de fotos
- **Anexo Z:** Procedimiento de recuperación de fotos eliminadas

---

<div align="center">
<i>馬 — "Caballo" — La reseña gráfica como complemento visual de la identidad equina en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene la especificación de requisitos del UC UMA-08. Acceso obligatorio para Product Owners, Tech Leads, Data Architects, QA Leads, Legal Counsel y auditores.</i>
</div>